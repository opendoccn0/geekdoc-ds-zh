

# 面向商学院学生的R与Python学习指南

Yuxing Yan

# 面向商学院学生的R与Python学习指南

作者
Yuxing Yan

剑桥
学者
出版社

![](img/0652452c78b72830466692f6bfd32d0d_3_0.png)

# 面向商学院学生的R与Python学习指南

作者：Yuxing Yan

本书首次出版于2023年

剑桥学者出版社

英国泰恩河畔纽卡斯尔NE6 2PA，Lady Stephenson图书馆

英国图书馆编目出版数据
本书的编目记录可从英国图书馆获取

版权所有 © 2023 Yuxing Yan

保留本书所有权利。未经版权所有者事先许可，不得以任何形式或任何方式（电子、机械、影印、录音或其他方式）复制、存储于检索系统或传播本书的任何部分。

ISBN (10): 1-5275-9018-6
ISBN (13): 978-1-5275-9018-2

谨以此书献给：Rene De La Pedraja 和 Lee-Hsien Pan
（我两位优秀的同事）

# 目录

- 致谢 ........................................................................ ix
- 前言 ............................................................................................. x
- 第1章 .......................................................................................... 1
  R的安装与基础
- 第2章 .......................................................................................... 31
  使用R编写简单函数
- 第3章 .......................................................................................... 64
  开源数据
- 第4章 .......................................................................................... 93
  使用R进行数据输入
- 第5章 .......................................................................................... 130
  使用R进行简单数据操作
- 第6章 .......................................................................................... 165
  使用R进行数据输出
- 第7章 .......................................................................................... 193
  使用R进行循环与条件判断
- 第8章 .......................................................................................... 227
  使用R绘制简单图表与图形
- 第9章 .......................................................................................... 253
  日期变量、数据框与列表
- 第10章 ......................................................................................... 280
  矩阵操作
- 第11章 ......................................................................................... 304
  使用R进行字符串操作
- 第12章 ......................................................................................... 336
  R包简介
- 第13章 ......................................................................................... 362
  Python、SAS、Zip数据与Google Drive
- 第14章 ......................................................................................... 387
  Python基础
- 第15章 ......................................................................................... 419
  Python模块
- 第16章 ......................................................................................... 444
  使用Python进行数据输入
- 第17章 ......................................................................................... 470
  数据框与数据输出
- 第18章 ......................................................................................... 494
  Python循环与条件判断
- 第19章 ......................................................................................... 515
  使用Python进行简单数据操作
- 第20章 ......................................................................................... 550
  使用Python绘制简单图表与图形
- 第21章 ......................................................................................... 575
  使用Python进行简单字符串操作
- 第22章 ......................................................................................... 600
  项目：I类与II类
- 第23章 ......................................................................................... 619
  项目：SEC文件
- 第24章 ......................................................................................... 644
  项目：人口普查数据

# 致谢

由于本书基于我的《数据分析编程》课程讲义，我谨此感谢Christian Shin（在我将我的三本书《Python金融编程》、《R语言金融建模》和《Anaconda数据科学实践》（与James Yan合著）赠予他后，推荐我教授此课程），以及Mary Ellen Zuckerman和Delbert Brown指派我教授此课程。

我要感谢Ben Amoako-Adu、Brian Smith（他教授了我最初的两门金融课程，并在我毕业后多年给予坚定不移的支持）、George Athanassakos（他的一项作业“迫使”我学习C语言）以及Jin-Chun Duan。我还要感谢Wei-Hung Mao、Jerome Detemple、Bill Sealey、Chris Jacobs、Mo Chaudhury、Summon Mazumdar（我在麦吉尔大学时的教授）以及Lawrence Kryzanowski（他出色的教学激励我专注于实证金融，并且逐字逐句地编辑了我的博士论文，尽管他并非我的导师！）；Kee Chung、Cristian Tiu、Sudhir Suchak、Yoon Shin、Lisa Fairchild、Karyl Leggio、Shuo Chen、Lei Gao、Ken Pan、Rafiqul Bhuyan、James Early、Qian Sun、Shaojun Zhang、Paul Sauer、Edward J. Garrity、James Goldstein、Mark P. Zaporowski、Jinsook Lee、K.G. Viswanathan、Liang Hsu、Vadim S. Balashov、Xiaodi Zhu和Christopher Armstrong。此外，我还要感谢Anthony Gu、Shaobo Ji、Tong Yu、Shaoming Huang和Xing Zhang。我感谢Eric Ulm、Premal Vora、Ronald Crowe、Dehong Wang、Andreas Chouliaras、Andy Kim、Sheng Xiao、Cong Xie、Mesut Ozdag、Lulu Zeng、Daniel Folkins和James Nordlund采用我的R或Python书籍作为他们的教材。

毫无疑问，我在沃顿商学院的经历塑造了我的思维方式并提升了我的技能。我感谢Chris Schull和Michael Boldin为我提供这份工作；感谢Mark Keintz、Dong Xu、Steven Crispi和Dave Robinson，我以前的同事，他们在沃顿的头两年里给予了我极大的帮助；以及Eric Zhu、Paul Ratnaraj、Premal Vora、Shuguang Zhang、Michelle Duan、Nicholle Mcneiece、Russ Ney、Robin Nussbaum-Gold和Mireia Gine给予的所有帮助。

特别感谢我的妻子给予的坚定支持，以及James Yan对整份手稿的校对和代码检查。

## 前言

同时教授商学院学生R和Python简直是疯了！这是我在2020年被要求教授这样一门课程时的最初想法。然而，在与我的学生们一起经历了三个学期的艰苦努力后，我发现这样一门课程不仅是可能的，而且是可取的。在最近的一篇论文中，我将相关的教学经验总结为几个方面：1）编写自己的讲义；2）使用适合商学院学生的概念和公式；3）大量的课堂练习；4）多次使用相同的公式、数据集甚至相同的练习；5）每章至少一个视频；6）超过1000个小程序；7）许多实用函数；8）在R上花费更多时间，然后不断将Python与R进行比较。

本书是我两年努力的成果。在纽约州立大学杰纳西奥分校，这本书在2021年和2022年的三个学期中被近200名学生使用。由于这门课程对杰纳西奥的所有学生开放，我的学生中80%来自商学院，其余来自其他学院。许多学生主修会计、市场营销或工商管理。在第一节课上，我总是给学生一份调查问卷，询问他们的专业、年级、任何与编程相关的知识、Excel水平以及职业规划（最后一项是可选的）。由于大多数学生对编程一无所知，本书旨在为他们服务。

## 不仅仅是一本教科书

本书的主要特点之一是它不仅仅是一本书或一本教科书。有许多配套材料，例如用R和Python编写的超过1000个程序，以及CSV、RData、sas7bdat和pickle（Python数据集）格式的200个数据集。另一方面，R被用来帮助读者和学生学习，并提供了许多实用函数。在十几个实用函数中，一个名为`.searchwebs()`的函数可用于搜索各种网页和数据集。这个函数使得处理某些数据集变得高效，只需几行R或Python代码即可。我们将在接下来的章节或页面中详细阐述这些特性。

## 从零开始

通过本书，读者学习与R和Python相关的基本概念和编程技能，然后将其应用于金融、会计、市场营销和其他商业领域。这是一本入门书籍。换句话说，我们不假设读者有任何关于R或Python的先验知识或技能。另一方面，如果读者具备非常基础的商业知识，例如理解给定未来值的现值公式、年金现值等，那将是非常好的。由于本书使用的公式并不复杂，一年级商科学生可以轻松学会。

## 先学R，再学Python

如果本书被用作教材并有优秀的讲师指导，读者或学生可以在一个学期内同时学习R和Python。另一方面，如果学习者自学这两种语言，最好花两个学期，即以较慢的进度学习。本书分为三个部分：R、Python以及R和Python的应用。如果本书被采纳为教材，前两个部分对于一个学期来说绰绰有余。前13章以R为中心。从第14章“Python基础”开始，我们将重点转向Python。本书后半部分的一个重要特点是，我们不断将Python与R进行比较。这种比较有两个目的。首先，学习者/学生可以复习关于R知识和相关函数的记忆。其次，使用不同的语言来应用相同的概念要容易得多。例如，在学生学习了如何使用R应用双重循环下载从1993年第一季度到2021年第二季度的所有SEC季度zip文件后，使用Python做同样的事情就很容易了。

## 使用熟悉的概念和公式

由于本书的目标读者是商学院学生，我们使用了许多他们学过的概念和公式，例如货币的时间价值、给定未来值的现值公式、永续年金现值公式、年金现值、给定现值的未来值、年金未来值、净现值公式等。此外，许多公式被反复使用。其根本原因将在下面提及。例如，以下公式用于计算给定未来现金流的现值。PV=FV/(1+R)ⁿ,

其中，PV代表现值，FV代表终值，R代表折现率，n代表期数。

## 重复相同的概念、公式和练习

一个假设是，读者/学生没有关于R和Python的先验知识。对于初学者来说，重复相同的概念、公式甚至相同的练习是一个好主意。这种策略背后有几个原因。首先，重复将加强学生对相同概念和过程的理解。例如，让我们以一个给定终值的现值为例。我们多次使用它：在编写一行R程序、两行Python程序、输入值和添加多行注释时。另一个例子是SEC季度索引文件，包括zip和文本文件。在学生学会了如何使用R编写双重循环来下载从1993年第一季度到2021年第二季度的所有zip文件后，他们在学习如何使用Python实现相同目标时会更有信心。对于这种策略，我们将其标记为：“重复，重复，再重复”。例如，公式PV=FV/(1+R)ⁿ至少被使用了6次，如下所示。

- 1) 用于一行R代码。
- 2) 在讨论使用R输入变量的三种方式时使用。
- 3) 在讨论如何在R中添加多行注释时使用。
- 4) 用于两行Python代码。
- 5) 在解释Python输入数据的两种方式时使用。
- 6) 在讨论如何为Python添加多行注释时使用。

一个与数据集相关的例子叫做ff3Monthly，即Fama-French月度数据集。其用法如下所示。

- 1) 用于R的原始F-F_Research_Data_Factors_CSV.zip
- 2) 用于R的read.csv()函数的ff3monthly.csv
- 3) 用于R的load()、get()和url()函数的ff3Monthly.RData
- 4) 用于Python的pandas.read_csv()的ff3Monthly.csv
- 5) 用于Python的pandas.read_pickle()的ff3Monthly.Pickle
- 6) 用于Python的原始F-F_Research_Data_Factors_CSV.zip

.searchwebs()函数可以使用，如下所示。

```
> .searchwebs("ff3m")
ID    NAME
412 ff3 monthly (no annual) txt
413 ff3 monthly raw txt
416 ff3 monthly raw csv
417 ff3 monthly (no annual) csv
638 4/18 ff3 monthly TXT
639 4/18 ff3 monthly CSV
501 Fama-French monthly 3 factors
507 Fama-French monthly 3 factors
508 Fama-French monthly 3 factors pickle
WEBSITE
http://datayyy.com/data_txt/F-F_Research_Data_Factors2.txt
http://datayyy.com/data_txt/F-F_Research_Data_Factors.txt
http://datayyy.com/data_csv/F-F_Research_Data_Factors.CSV
http://datayyy.com/data_csv/F-F_Research_Data_Factors2.CSV
http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/F-F_Research_Data_Factors_TXT.zip
http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/F-F_Research_Data_Factors_CSV.zip
http://datayyy.com/data_txt/ff3monthly.txt
http://datayyy.com/data_R/ff3monthly.rdata
http://datayyy.com/data_pickle/ff3monthly.pickle
>
```

## 超过1000个用R和Python编写的小程序

为了帮助使用本书或参加相关课程的读者和学生，我们已经生成了超过1000个用R和Python编写的小程序。为了帮助用户搜索、显示和下载这些程序，我们设计了三个相关的实用函数：.searchCode()、.showCode()和.downloadCode()。如果我们有1123个程序，那么它们的ID将从1到1123。读者可以使用.searchCode()函数通过输入章节号或关键字来查找程序ID。

```
> .searchcode(1)
CODE_ID    NAME
1    1 c01_1_assignment.R.txt
2    2 c01_10_scan_function.R.txt
3    3 c01_11_read_table_from_clipboard.R.txt
4    4 c01_12_from_clipboard_with_header.R.txt
5    5 c01_13_some_existing_functions.R.txt
6    6 c01_14_finding_help.R.txt
7    7 c01_15_apropos_function.R.txt
8    8 c01_16_nLetterFunctions.R.txt
9    9 c01_17_precision.R.txt
10    10 c01_18_matrix.R.txt
11    11 c01_19_rename_all_files.R.txt
12    12 c01_2_comments.R.txt
13    13 c01_20_comparison_R_Python.txt
14    14 c01_3_caseSensitive.R.txt
15    15 c01_4_semi_colon.R.txt
16    16 c01_5_using_c.R.txt
17    17 c01_6_from_1_to_50.R.txt
18    18 c01_7_ls_rm_functions.R.txt
19    19 c01_8_print_cat_functions.R.txt
20    20 c01_9_seq_function.R.txt
>
```

在上图中，.R.txt是R程序的扩展名。由于R是首先教授的，并且上图是针对第1章的，因此没有发现Python程序并不奇怪。.searchCode()函数的缩写是.sc()。除了为每章提供程序列表外，用户还可以使用关键短语搜索程序，如下所示。

```
> .searchCode("ff3m")
CODE_ID NAME
1 39 c02_26_read.delim_ff3Monthly.R.txt
2 90 c04_12_ff3Monthly.R.txt
3 156 c05_71_showff3Monthly.R.txt
4 166 c06_05_read_ff3monthly_RData.R.txt
5 439 c12_14_ff3monthly.R.txt
6 599 c16_24_read_pickle_ff3Monthly_pickle.py.txt
7 618 c16_75_generate_ff3Monthly_pickle.py.txt
8 640 c17_27_generate_ff3Monthly_pickle_from_txt.py.txt
9 651 c17_29_generate_ff3Monthly_pickle_from_csv.py.txt
10 652 c17_30_generate_ff3Monthly_pickle_from_csv.py.txt
11 653 c17_31_generate_ff3Monthly2.py.txt
12 656 c17_34_ff3Monthly_pickle.py.txt
13 659 c17_37_ff3Monthly_pickle.py.txt
14 665 c17_44_show_ff3Monthly_ff3Monthly2.py.txt
15 758 c19_24_ff3Monthly_pickle.py.txt
16 781 c19_49_ff3Monthly_pickle.py.txt
17 890 c21_26_get_ff3Monthly_from_text_file.py.txt
18 903 c21_27_ff3Monthly_text.py.txt
19 918 c21_42_get_ff3Monthly_from_raw_data_set.py.txt
20 1006 c23_15_ff3Monthly_text.py.txt
21 1008 c23_16_ff3Monthly_text.py.txt
22 1010 c23_21_generate_ff3Monthly_from_text_file.py.txt
23 1016 c23_26_ff3monthly_sas7bdat_to_python_pickle.py.txt
```

.showCode()函数将为给定的代码ID在我们的屏幕上显示一个程序。此功能使课堂练习更高效。

```
> .showCode(652)
# -*- coding: utf-8 -*-
"""
Created on Sat Apr 10 20:30:52 2021

@author: pyan
"""
import pandas as pd
import numpy as np
path="http://datayyy.com/data_csv/"
myfile="ff3Monthly.csv"
infile=path+myfile
df=pd.read_csv(infile,skiprows=3)
df.columns=["DATE","MKT_RF","SMB","HML","RF"]
#
n=np.shape(df)[0]
dd=[]
for i in range(0,n):
    a=df['DATE'][i]*100+1
    dd.append(pd.to_datetime(a, format='%Y%m%d').date())
#
df['DATE']=dd
df.iloc[:,1:]=df.iloc[:,1:]/100
#df.to_pickle("c://temp/ff3Monthly.pkl")
>
```

显然，.downloadCode()用于下载给定代码ID的程序。例如，对于一个ID为653的程序，我们得到以下结果。

```
> setwd('c://temp')
> .downloadCode(653)
# The program's name is c17_31_generate_ff3Monthly2.py.txt
# located under the directory: c:/temp
>
```

## 许多课堂练习

学习编程语言的最佳方式是通过实践。为此，我们开发了近100个课堂练习。在教授“数据分析编程”课程时，学生每节课至少要做其中2个。要访问所有课堂练习的列表，学生输入.inClassEx或.ice。请注意，有15周的15个列表，见下面显示的第一个。

```
> .ice
function(i){
" i chap Description
_ --- ------------------------------
1 1 videos to install R
2 1 Estimate present values
3 2 write an R function for the growing annuity
4 2 Add comments (help)
5 2 PVIF (Present value interest factor) table

Example 1:>.ice # show all exercises
Example 2:>.ice(1) # see the first one
```

下面是一个基于ABDC（澳大利亚商学院院长委员会）期刊列表生成R数据集的课堂练习。

xvi

## 前言

```
> .ice(72)
Download SEC zip files from datayyy.com
//////////////////////////////////////////////////

Step 1: manual download one zip file
        http://datayyy.com/sec/

        infile='http://datayyy.com/sec/y1993/QTR1/company.zip'
        > .is404(infile)
        [1] 200

Step 2: write a Python program to download
        from download import download
        infile='http://datayyy.com/sec/y1993/QTR1/company.zip'
        outfile='index1993q1.zip'
        download(infile,outfile)

Step 3: generate two variable called y and q
        y=1993
        q=2
        from download import download
        infile='http://datayyy.com/sec/y'+y+'/QTR'+q+'/company.zip'
        outfile='index'+y+'g'+q+'.zip'
        download(infile,outfile)

        # note str() function

Step 4: one loop

Step 5: double loops
```

French教授维护着一个数据平台，用户/研究人员可以在其中下载许多有用的数据集。这些数据集的格式是zip文件。一个相关的课堂练习是为所有这些zip文件生成R数据集，如下所示。

```
>
> .ice(52)
Generate an R data set for all the zip files for French's Data Library
//////////////////////////////////////////////////
Manually check the website
-------------------------
1) Go to Fench's Data Library at
   http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
2) Right-click your mouse
   View Page Source

infile<-'http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html'
x<-readLines(infile)

hint: path<-'http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/'

//////////////////////////////////////////////////
>
```

## 代码图像

在进行课堂练习时，讲师决定是否向学生提供一些示例代码。通过提供一些好的示例程序，大多数学生可以学得更快。另一方面，一些学生对这些示例代码采用复制粘贴的策略。从长远来看，这不是学习编程的好策略，因为实践至关重要。为了解决这个困境，学生可以应用一个名为.codeImage的函数。此函数有两个特点：它搜索特定程序的ID并在我们的屏幕上显示其图像。在搜索特定程序时，一个关键词被用作输入。或者，我们也可以显示与特定章节相关的所有代码。要查找与Fama-French三因子模型相关的所有程序，可以使用“ff3”作为我们的输入字符串，如下所示。

```
> .codeImage('ff3')
ID NAME
126 c12_14_ff3monthly.R
286 c16_24_read_pickle_ff3Monthly_pickle.py
305 c16_75_generate_ff3Monthly_pickle.py
336 c17_27_generate_ff3Monthly_pickle_from.py
338 c17_28_generate_ff3Monthly_pickle_from_csv.py
339 c17_29_generate_ff3Monthly_pickle_from_csv.py
340 c17_31_generate_ff3Monthly2.py
343 c17_34_ff3Monthly_pickle.py
346 c17_37_ff3Monthly_pickle.py
352 c17_44_show_ff3Monthly_ff3Monthly2.py
419 c19_10_ff3Monthly_pickle.py
468 c21_49_ff3Monthly_pickle.py
494 c2_26_read.delim_ff3Monthly.R
562 c20_56_download_ff3daily.py
615 c21_21_generate_ff3Monthly_from_text_file.py
621 c21_27_ff3Monthly_text.py
683 c22_25_ff3Monthly_from_raw_data_set.py
724 c23_15_ff3Monthly_text.py
726 c23_16_ff3Monthly_text.py
728 c23_21_generate_ff3Monthly_from_text_file.py
733 c23_26_ff3Monthly_sas7bdat_to_Python_pickle.py
813 c5_10_showff3Monthly.R
908 c5_71_showff3Monthly.R
918 c6_05_read_ff3monthly_RData.R
>
```

输出显示两列：代码ID和这些程序的名称。要查找与第1章相关的所有代码，我们使用“c1_”作为输入，如下所示。

```
> .codeImage('c1_')
ID NAME
1 c1_1_assignment.R
2 c1_10_scan_function.R
3 c1_11_read_table_from_clipboard.R
4 c1_12_from_clipboard_with_header.R
5 c1_13_name_existing_functions.R
6 c1_14_finding_help.R
7 c1_15_apropos_function.R
8 c1_16_nLetterFunctions.R
9 c1_17_precision.R
10 c1_18_matrix.R
11 c1_19_rename_all_files.R
12 c1_2_comments.R
13 c1_20_comparison_R_Python
14 c1_3_caseSensitive.R
15 c1_4_semi_colon.R
16 c1_5_using_c.R
17 c1_6_from_1_to_50.R
18 c1_7_ls_rm_functions.R
19 c1_8_print_cat_functions.R
20 c1_9_seq_function.R
>
```

通过上述两种方法，我们可以找到一个或多个相关的代码ID。例如，第一个条目c1_1_assignment.R的ID是1。要显示其图像，我们使用1作为输入值，如下所示。

```
> .codeImage(1)
    x<-10       # 将10赋值给x
    y=20        # 将20赋值给y
    30 ->z      # 将30赋值给z
```

在上面的代码中，.ci()是.codeImage()函数的缩写。现在，学生可以根据右侧显示的图像在R控制台中输入自己的代码。

## 许多实用的工具函数

我们的工具函数使学习R和Python更加高效。总共有15个列表，请参见下面显示的最后一个列表（第15周）。

```
> .uu
function(){
" 
*---------------------------------------*
*  工具函数              快捷方式       *
*---------------------------------------*
*  .allChapters         # .all          *
*  .calendar            # .cal          *
new->*  .code                # .cc           *
*  .codeImage           # .ci           *
*  .dictionary          # .dict         *
new->*  .extraCredit         # .ec           *
new->*  .fun                # .f            *
*  .f404                                *
*  .getdata             # .gd           *
*  .homework            # .hw           *
*  .inClassEx           # .ice          *
*  .macUsers            # .mac          *
*  .officeHours         # .oh           *
new->*  .pinyin              # .pf           *
*  .preMidTerm          # .pmt          *
*  .searchwebs          # .sw           *
*  .showVideo           # .v2           *
*  .videos              # .v            *
*  .virtualLab          # .vl           *
*  .zoom                # .z            *
*---------------------------------------*
* >.ice   # 查看ice列表                 *
* >.uu    # 返回此工具菜单               *
* >.rpy   # 返回主菜单                   *
*---------------------------------------*"
```

## 用于搜索命令的 .dictionary() 函数

为了帮助读者/学生为给定的R函数查找对应的Python函数，反之亦然，我们设计了一个名为.dictionary()的函数，其缩写为.dict()。学生和教师都频繁使用此函数。例如，由于R是在Python之前教授的，我们可以输入'ls'来查找对应的Python函数，如下所示。

```
> .dict("ls")
Name R
1 从Excel获取数据 >library(xlsx);read.excel()
2 移除所有变量/函数 >rm(list=ls())
3 显示变量/我们的函数 >ls()
4 列出所有函数 >ls()
Python
1 >>>pandas.read_excel()
2
3 >>>dir()
4 >>>print(dir())
>
```

下面是另一个与R的download.file()函数和Python的download()函数相关的示例。

```
> .dict("download")
Name R Python
1 download >download.file(infile,outfile) >>>download.download(infile,outfile)
>
```

在上面的代码中，可以理解Python代码中的第一个download是一个模块，而第二个是一个函数。

## 便捷的 .searchwebs() 函数

对于本书/课程，我们已经生成了数百个小型数据集，格式包括CSV、RData、sas7bdat和Pickle。为了更高效地访问这些数据集，我们设计了一个名为.searchwebs()的函数。通过这个函数，学生和教师可以在几秒钟内通过编写R或Python程序来访问给定的数据集。例如，我们对名称中包含co2shares的数据集感兴趣，如下所示。

```
> .searchwebs("co2sh")
ID NAME WEBSITE
218 co2 shares csv http://datayyy.com/data_csv/co2shares.csv
219 co2 shares RData http://datayyy.com/data_R/co2shares.RData
220 co2 shares pickle http://datayyy.com/data_pickle/co2shares.pickle
>
```

这是基于每个国家从1960年到2020年的二氧化碳排放数据。对于Fama-French三因子或四因子模型，我们有以下结果。

xx

前言

```
> .searchwebs("fama-french mon")
ID NAME
501 Fama-French monthly 3 factors
502 Fama-French monthly 5 factors
503 Fama-French-carhart monthly 4 factors
507 Fama-French monthly 3 factors
508 Fama-French monthly 3 factors pickle
509 Fama-French monthly 5 factors
510 Fama-French-carhart monthly 4 factors
WEBSITE
http://datayyy.com/data_csv/ff3Monthly.csv
http://datayyy.com/data_csv/ff5Monthly.csv
http://datayyy.com/data_csv/ffc4Monthly.csv
http://datayyy.com/data_R/ff3Monthly.RData
http://datayyy.com/data_pickle/ff3Monthly.pickle
http://datayyy.com/data_R/ff5Monthly.RData
http://datayyy.com/data_R/ffc4Monthly.RData
>
```

## 每章至少有一个视频

对于与R和Python相关的许多主题，都存在精彩的YouTube视频。对于某些学生来说，通过观看这类视频学习效果比坐在教室里听枯燥的讲座更好。对于编程，动手练习非常重要。另一方面，对于许多学生来说，在完成一些课堂练习后，他们更喜欢观看相关视频。对于这些学生，我们制作了视频（见下方列表）。

| 标题 | YouTube链接 |
|---|---|
| R基础 | https://www.youtube.com/watch?v=xP6PTpcuciU |
| 使用R的简单函数 | https://youtu.be/uHNgz5QULc |
| 打开数据 | https://youtu.be/Z_90FL9lWrA |
| 使用R输入数据 | https://youtu.be/q5Xohtni6l4 |
| 使用R进行数据操作 | https://youtu.be/2n8_sxbygHE |
| 使用R输入数据 | https://youtu.be/MVwum0j-OoM |
| R循环和条件 | https://youtu.be/7YPTuKIN9b8 |
| R循环和条件 (2) | https://youtu.be/CRpyC7aNDG8 |
| 绘图、图形和动态GIF | https://youtu.be/xhcUzYMrLZU |
| 日期、data.frame()、list | https://youtu.be/hDH9oqUgDdw |
| 简单矩阵操作 | https://youtu.be/hm8G5xAJPCw |
| 使用R进行字符串操作 | https://youtu.be/A2z4f9hUTLc |
| R包简介 | https://youtu.be/OPgCJ_dCcro |
| Zip、SAS、Pickle、Google Drive | https://youtu.be/hlSKCEl2nCE |
| Python基础 | https://youtu.be/hvU2HjOlZ0 |
| Python模块简介 | https://youtu.be/Ye5sc3ChuvQ |
| 使用Python输入数据 | https://youtu.be/GdfQ1ipyJKM |
| 真实日期变量、数据框 | https://youtu.be/B42AWwQPveM |
| Python循环、条件 | https://youtu.be/z4WkZwMCkQ |
| 使用Python进行数据操作 | https://youtu.be/ILEIGApAtIQ |
| 图形、绘图、可视化 | https://youtu.be/3sxpUngDCZQ |
| Python字符串操作 | https://youtu.be/O-8wYqfIIwo |
| 项目：类型I和II | https://youtu.be/dlxUk02d7yk<br>https://youtu.be/0Zq-OA-XT8s |
| R与Python比较 | https://youtu.be/VV0gsypdBwA |

这些视频总共被观看了超过2000次，大约是我们学生人数的10倍。我们制作了一个名为.videos的函数，其缩写为.v，如下所示。

```
> .videos
function(i){
" i   描述                                         视频数量
--- -------------------------------------------- -----------
  1 第1章：R基础                                    4
  2 第2章：编写简单的R函数                          4  <-
  3 第3章：打开数据                                 1
  4 第4章：数据输入                                 3
  5 第5章：简单的数据操作                           1
  6 第6章：数据输出                                 3
  7 第7章：循环和条件                               4
  8 第8章：绘图、图形和动态GIF                      1
  9 第9章：日期变量、data.frame()、list             1
 10 第10章：数据操作                                1
 11 第11章：简单的字符串操作                        1
 12 第12章：R包简介                                 3
 13 第13章：Zip、SAS、Pickle、Google Drive          1
 14 第14章：Python基础                              4
 15 第15章：Python模块简介                          3
 16 第16章：使用Python输入数据                      1
 17 第17章：使用Python输出数据                      1
 18 第18章：Python循环、条件                        1
 19 第19章：使用Python进行数据操作                  1
 20 第20章：使用Python进行图形和绘图                0
 21 第21章：使用Python进行字符串操作                1
 22 第22章：简单项目：类型I和II                     1
--- -------------------------------------------- -----------
 23 R与Python之间的比较                             1

示例 #1:> .v  # 获取上述列表
示例 #2:> .v(1) # 查看第一个解释
```

## 使用R本身帮助学生学习

相关课程“数据分析编程”完全基于R设计。这被称为R辅助学习环境。下表显示了15周的材料。

## 面向商学院学生的R与Python学习

xxiii

2021年秋季
期末作业课程安排
本周所有课程均需按指定日期/时间进行授课或考试

| 时间 | 12月15日 星期三 | 12月16日 星期四 | 12月17日 星期五 | 12月20日 星期一 | 12月21日 星期二 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 8:00-10:30am (3)<br>8:00-11:20am (4) | MWF<br>8:30-10:20<br>MW/MF/WF<br>8:30-10:45 | TR<br>10:11-11:15<br>10:30-12:10 (4) | TR<br>8:30-10:20<br>MW/MF/WF<br>8:30-10:15 | TR<br>10:30-12:15 | TR<br>10:30-12:15 |
| 12:00-2:30pm (3)<br>12:00-3:20pm (4) | MWF<br>8:30-10:20 | TR<br>2:30-4:45<br>2:30-4:10 (4) | TR<br>11:30-12:45<br>12:25-2:10 (4) | M<br>2:30-4:45<br>2:30-4:10 (4) | TR<br>8:30-9:45<br>8:30-10:10 (4) |
| 3:30-6:00pm (3)<br>3:30-6:50pm (4) | MWF<br>3:30-4:50<br>MW/MF/WF<br>3:30-5:10 (4)<br>MW<br>5:00-6:15 | TR<br>4:00-5:15<br>4:30-6:10 (4) | TR<br>5:00-6:15 | M<br>4:00-5:15<br>4:30-6:10 (4) | MWF<br>10:30-11:20<br>MW/MF/WF<br>10:30-12:10 (4) |
| 7:00-9:30pm (3)<br>7:00-10:20pm (4) | M<br>5:00-6:45<br>8:00-9:15<br>7:00-8:15 | M<br>4:00-6:30<br>8:00-9:30<br>& SOE研究生课程<br>(M & MW晚间) | T<br>4:00-6:30<br>8:00-9:30<br>5:30-6:45<br>8:00-9:15<br>6:30-8:10 (4)<br>& SOE研究生课程<br>(仅T晚间) | W<br>4:00-6:30<br>8:00-9:30<br>& SOE研究生课程<br>(仅W晚间) | R<br>4:00-6:30<br>8:00-9:30<br>& SOE研究生课程<br>(TR & R晚间) |

| 周次 | 单行R代码 |
|---|---|
| 1 | > source("http://datayyy.com/rpy/week1.txt") |
| 2 | > source("http://datayyy.com/rpy/week2.txt") |
| | > # 更多内容在此 |
| 14 | > source("http://datayyy.com/rpy/week14.txt") |
| 15 | > source("http://datayyy.com/rpy/week15.txt") |

第一周的菜单如下所示。

```
*-------------------------------------------------------*
* 数据分析编程          2022 by Yan    *
*-------------------------------------------------------*
* .c1 R安装、基础、赋值           *
* .c2 编写简单的R函数                        *
*-------------------------------------------------------*
* >.c1       # 跳转到第1章 (c1前有一个点)   *
* >.uu       # 跳转到实用工具菜单                   *
* >.rpy      # 返回此主菜单                   *
*-------------------------------------------------------*
```

以下是最后一周的菜单：

```
> .rpy()

*-------------------------------------------------------*
* 数据分析编程          2022 by Yan    *
*-------------------------------------------------------*
* .c1 R基础                    .c14 Python基础     *
* .c2 简单的R函数          .c15 Python模块    *
* .c3 打开数据                   .c16 Python数据输入 *
* .c4 数据输入                  .c17 Python数据输出*
* .c5 简单的数据操作    .c18 Python循环、条件*
* .c6 数据输出                 .c19 数据操作 *
* .c7 循环、if else、逻辑或、与.c20 图形与绘图  *
* .c8 条形图、饼图和动态GIF .c21 Python字符串操作*
* .c9 日期变量、数据框和列表 --- 以下是可选内容 ---*
* .c10 矩阵操作        .c22 项目 I         *
* .c11 字符串操作                               *
* .c12 R包简介                        *
* .c13 Zip、SAS、Pickle、Google Drive                       *
*-------------------------------------------------------*
* >.c20       # 跳转到第20章                        *
* >.uu        # 跳转到实用工具菜单                  *
* >.rpy       # 返回此菜单                       *
*-------------------------------------------------------*
```

## 与学生相关的数据集和函数

在教授本课程时，我们生成了一些与学生直接相关的数据集。例如，下图显示了2021年秋季期末考试的时间表。

基于上述表格，我们设计了两个相关的课堂练习：1) 生成一个R数据集，以及2) 编写一个R函数来搜索此数据集。一个示例如下所示。输入是课程的星期和时间。

```
> .exam("mw2:30")
  DATE                TIME                COURSE
1 Monday, May. 16 12:00-2:30pm(3)12:00-3:20pm(4) MwF12:30-1:20
2 Monday, May. 16 12:00-2:30pm(3)12:00-3:20pm(4) Mw/MF/wF12:30-2:10 (4)
3 Wednesday, May. 18 3:30-6:00pm(3)3:30-6:50pm(4) Mw2:30-3:45
4 Wednesday, May. 18 3:30-6:00pm(3)3:30-6:50pm(4) Mw2:30-4:10(4)
>
```

第二个示例与下学期的课程列表有关。基于注册办公室提供的Excel文件，我们生成了一个R数据集和一个相关的R函数，名为`.schedule2022s()`。一个示例如下所示。

```
> .schedule2022s("fnce311")
  DEPT  CRN  SUBJ_CRS  TITLE  CrHr  DAYS  TIMES  BLDG  RM
1 SBUS 57348 FNCE311_1 Managerial Finance  3  TR 08:30am-09:45am SOUTH 338
2 SBUS 57349 FNCE311_2 Managerial Finance  3  TR 10:00am-11:15am SOUTH 338
3 SBUS 57350 FNCE311_3 Managerial Finance  3  MW 04:00pm-05:15pm SOUTH 338
  INSM  PRIMARY_INST  CAP  PART_OF_TERM
1 Face-to-Face (1)  Pan, Ken  35  Full Semester
2 Face-to-Face (1)  Pan, Ken  35  Full Semester
3 Face-to-Face (1)  Yan, Paul  35  Full Semester
>
```

学生可以使用多种方式进行搜索，例如科目、教师姓名、学分、院系甚至学校名称。由于这些数据集与学生的生活直接相关，他们对R的强大功能印象深刻。

## 潜在项目

进行一个学期项目来检验学习者对R或/和Python知识与技能的掌握程度是一个很好的主意。对于我们的教学，这部分被视为额外学分，因为在一个学期内同时学习R和Python已经是一项繁重的任务。输入`.project`后，将弹出以下列表。

```
> .project
function(){
"一系列潜在的有趣项目"
"它们都可以用作额外学分"
1 项目示例
1 -----------------------
1 项目
1 名称
1 -----------------------
1 三种类型的项目
2 os.system() 函数
3 类型 I：文本转语音
(原始代码)
4 语音转文本(语音转文本)
5 语音转文本(SpeechRecognition)
6 类型 II：示例 Scholarly模块
7 类型 II：示例：获取HTTP状态
8 类型 II：示例：文本转语音代码
9 类型 II：示例：文本转语音
(原始代码)
10 类型 II：示例：获取HTTP状态
11 类型 II：示例：文本转语音代码
12 类型 II：示例：文本转语音
(原始代码)
13 类型 II：示例：文本转语音
(原始代码)
14 类型 II：示例：文本转语音
(原始代码)
15 类型 II：示例：文本转语音
(原始代码)
16 类型 II：示例：文本转语音
(原始代码)
17 类型 II：示例：正弦游戏
18 类型 II：示例：文本转语音
(原始代码)
19 类型 II：示例：JPEG转PNG图像
20 类型 II：示例：数字时钟
21 导入cv2的问题
22 类型 II：示例 #1：ASCII艺术
23 类型 II：示例 #2：文本转语音
(原始代码)
24 语音转文本 (良好)
25 语音转文本 (SpeechRecognition)
26 sys.argv 解释
27 类型 III：示例：Google Scholar
(更完整的代码) 10
28 每4秒截图一次
29 类型 II：示例：正弦游戏
30 查找给定图像中的主色
(原始代码)
31 密码生成器
(原始代码)
32 moviepy：安装
33 :生成一个png
34 :旋转90度
35 :旋转180度
36 :从视频生成GIF
41 合并2个视频 [3行]
42 图像转视频 [5行]
43 GIF转图像 [5行]
44 从JPG图像生成GIF [5行]
45 制作短视频
46 生成正弦视频
47 合并视频、图像、文本和声音
48 从图像中提取文本
50 从图像中提取文本
.pp # 快捷方式
```

许多示例非常简单，只需几行代码。下面是一个示例。

```
>
> .project(3)
示例 #1：文本转语音
/////////////////////////////////////

from gtts import gTTS
string ="Prof. Yan is teaching Programming for Data Analytics"
x = gTTS(text=string, lang='en', slow=False)
x.save("test.mp3")

/////////////////////////////////////
>
```

感兴趣的学习者/学生可以将其扩展为完整的语音。

## 趣味程序

在教授本课程时，由于时间限制和学生水平参差不齐，这部分是可选的。然而，至少包含几个来自此部分的示例绝对会给许多学生留下深刻印象，对于更高级的学生尤其如此。实际上，许多示例非常简单。换句话说，对于大多数此类趣味程序，读者和学生可以采用复制粘贴的方法。下表显示了一些示例。

| # | 用途 | 语言 | 代码行数 |
|---|------|------|----------|
| 1 | 生成 RQ 码 | R | 2 |
| 2 | 从视频生成 Gif | Python | 2 |
| 3 | 将一句话转换为语音 | Python | 4 |
| 4 | 分析一句话的情感 | Python | 4 |
| 5 | 旋转你的视频 | Python | 4 |
| 6 | 将长视频剪辑为短视频 | Python | 4 |
| 7 | 将视频压缩为 PNG 文件 | Python | 5 |
| 8 | 在视频中添加文字 | Python | 9 |
| 9 | 将 PDF 转换为文本 | Python | 11 |

## 个性化考试

本部分面向潜在的讲师。我们使用 R 设计了个性化考试。例如，学生可以使用名为 `.getFinal()` 的函数，通过输入自己的名字和学号的最后两位数字来获取期末试卷。

```
> .getFinal()

Input your first name
john

Input the last two digits of your student ID
89
```

按下回车键后，John 将获得他的期末试卷。下一节将提供更多信息。

## 无纸化考试

本部分面向潜在的讲师。为了使编程更具吸引力，我们使用 R 设计了无纸化考试。菜单如下所示。

xxvi

前言

```
*-----------------------------------------------------------------------*
* 个性化考试               2021 by Yan paulyxy@gmail.com               *
*-----------------------------------------------------------------------*
* 函数                     快捷键 函数                     快捷键      *
*-----------------------------------------------------------------------*
* .readme               .rm     .upload2remoteDirs      .s12           *
* .setup                .s1     .backupPlans            .b             *
* .downloadInputFiles   .s2     .solution2gradingDir    .s13           *
* .fromInput7           .s3     .getVersionSolution     .s14           *
* .generateGetExamRData .s4     .idSolutionTxtRData     .s15           *
* .generate_f888txt     .s5     .checkInput1            .cl            *
* .generate35emptyTxt   .s6     .showVersions           .sv            *
* .generate35emptyRData .s7     .showVersionSolution    .svs           *
* .generateSolutionRemote .s8   .gradeMC                .mc            *
* .generate35testXK     .s9     .showID                 .si            *
* .generate35testRData  .s10    .showExam               .se            *
* .generate35done       .s11    .start                  .st            *
* .runAllStep3to11      .ra     .ind                    .ind           *
*-----------------------------------------------------------------------*
* >.readme               # readme (函数名前有一个点)                    *
* >.setup                # 查看函数的用法                               *
* >.ind                  # 返回此菜单                                   *
*-----------------------------------------------------------------------*
```

任何学生和学习者也可以设计自己的考试。

## 研究项目

如果本教材仅用于一个学期，本部分为可选内容。对于已完成前22章的商学院学生或专业人士来说，一个显而易见的问题是如何将所学知识应用到其工作和专业领域。为了帮助这些读者、学生和专业人士，我们安排了最后三章。第一个示例是解析美国证券交易委员会（SEC）财务报表数据集，该数据集包含从2009年至今的数据。第二个示例是解析2020年人口普查数据。

## 本书涵盖的内容

*第1章：R 基础* 解释了如何安装 R、其基础知识和值赋值。这些是学习计算机语言最基本的概念。在本书后续内容中，我们将反复使用这些概念。因此，如果新用户对这些新概念感到不知所措，应该保持一定的信心。

*第2章：使用 R 编写简单函数* 讨论了如何编写单行 R 函数。然后，我们将解释如何将其扩展为多行函数。此外，我们还解释了如何添加注释以使我们的函数更具可读性。这意味着我们提供了函数的目标、输入变量的定义、任何默认值以及一些示例。由于这些额外的注释，我们的函数变得不言自明。

*第3章：开放数据* 展示了许多与商业教育相关的开源数据，例如 SEC 文件、SEC 财务报表数据集、人口普查数据（2010年）、MCDC（密苏里人口普查数据中心）数据平台、French 教授的数据库以及 FRED（美联储经济数据）库。

*第4章：使用 R 进行数据输入* 解释了几种检索不同类型数据的方法，例如 CSV（逗号分隔值）、文本和 Excel 文件。相关的 R 函数包括 `read.csv()`、`read.table()`、`load()`、`read(url())`、`readRDS()`、`read_excel()` 等。

*第5章：使用 R 进行简单数据操作* 讨论了与数据处理相关的问题。首先，我们将介绍一些基本概念，如标量、向量和矩阵。然后，我们展示如何将向量转换为矩阵，以及如何从矩阵中获取子集。相关的 R 函数包括 `matrix()`、`as.matrix()`、`c()`、`cbind()`、`rbind()`、`data.frame()`、`nrow()`、`dim()`、`ncol()`、`colnames()` 和 `rownames()`。

*第6章：使用 R 进行数据输出* 解释了输出数据和结果的各种方式。对于文本文件和 CSV 格式，最常用的两个 R 函数是 `write.csv()` 和 `write.table()`。要保存 R 数据集，我们可以使用 `save()` 和 `saveRDS()` 函数。此外，我们还讨论了其他格式，例如写入剪贴板。要保存所有 R 对象，可以使用 `save.image()` 函数。

*第7章：循环与条件* 介绍了 for 循环和 while 循环。之后，我们将讨论双重循环。例如，我们正在处理一家公司的数据。当我们对程序满意后，我们将程序放入循环中。这样，处理500家公司就等同于处理一家公司的数据。这就是循环的力量。此外，我们讨论了各种条件：if、if-else、if、else if 和 else。这些条件用于控制程序的流程。为了模拟 Excel 函数 `if()`，我们有等效的 R `ifelse()` 函数。

*第8章：使用 R 绘制简单图表和图形* 生成各种图表和图形。这对于可视化表示非常重要，我们的数据集也是如此。相关的 R 函数包括 `plot()` 和 `hist()`。为了更好的视觉呈现，我们提到了一些相关的 R 包，如 `png`、`ggplot2` 和 `ggridges`。作为可选部分，我们介绍了如何生成动态 gif。

*第9章：真正的日期变量、R 数据框和列表* 讨论了为什么我们需要一个真正的日期变量以及如何定义它。然后，我们将展示如何使用这个真正的日期变量来切割数据以及合并两个或三个数据集。接着，我们讨论了 `data.frame()` 和 `list()` 函数的应用。使用 `data.frame()` 函数，我们可以包含不同类型的数据，例如字符串和数值变量。此外，我们将学习如何使用各种 R 函数（如 `as.matrix()`、`matrix()` 和 `delist()`）将列表转换为矩阵。

*第10章：矩阵操作* 展示了如何定义矩阵以及矩阵的应用。更重要的是，我们将解释几个最广泛使用的 R 函数，如 `matrix()` 和 `as.matrix()`，以及如何使用矩阵来操作数据以简化我们的代码。例如，使用矩阵乘法来估计投资组合收益的代码要简单得多。

*第11章：使用 R 进行简单字符串操作* 讨论了许多与字符串操作相关的函数，例如使用 `paste()` 和 `paste0()` 合并两个字符串，以及使用 `sub()` 和 `gsub()` 函数替换不同的短语。其他函数包括 `length()`、`nchar()`、`grep()`、`abbreviate()` 和一些内置变量，如 `letters` 和 `LETTERS`。

*第12章：R 包简介* 首先解释了为什么与 R 包相关的知识很重要。然后，我们展示了如何安装一个包、查找当今所有可用 R 包的列表，以及如何查找特定包的手册。

*第13章：Zip、Pickle、SAS 数据和 Google Drive* 首先解释了用户为什么要压缩数据集，然后讨论了如何使用 R zip 包中的 `zip()` 和 `unzip()` 函数来压缩和解压我们的数据。由于许多可用数据集是 SAS 和 pickle（Python 数据集）格式，我们讨论了检索这些类型数据的函数。毫无疑问，Google Drive 被广泛用于存储或共享数据，因此我们解释了相关的 R 函数，用于在获得许可的情况下从他人的 Google Drive 检索数据。

*第14章：Python 基础* 将话题从 R 转向 Python。首先，我们将解释为什么与 Python 相关的知识很重要。然后，我们展示了安装 Python 的几种方法，以及一些基本概念，例如如何为新变量赋值、Python 是否区分大小写，以及如何编写简单的 Python 函数。为了使学习 Python 稍微容易一些，我们将不断将其与 R 进行比较。

*第15章：Python 模块简介* 首先讨论了 Python 模块的重要性。更具体地说，我们将讨论如何找到一些相关的 Python 模块，以及如何安装/更新单个Python模块。为了便于理解，我们将重点介绍三个最常用的模块：numPy、pandas和matplotlib。在*第19章：通过Python进行数据处理*中，我们将深入讲解pandas；而在*第24章：通过Python绘制简单图表*中，则会重点介绍matplotlib。*第16章：使用Python进行数据输入*讨论了多种数据输入方式，例如CSV（逗号分隔值）、文本、pickle及其他格式。为实现这一目标，我们将聚焦于pandas Python模块。数据输入方面，我们将使用`pd.read_csv()`、`pd.read_excel()`、`pd.read_pickle()`、`pd.read_sas()`和`pd.read_table()`等函数；数据输出则会用到`pd.to_pickle()`、`pd.to_csv()`等函数。这里的pd是pandas Python模块的通用简称。

*第17章：使用Python处理真实日期变量与数据输出*包含三部分内容。首先，我们讨论如何生成真实的日期变量，例如如何赋值日期变量、为日期变量增加n天、计算两个日期变量之间的差值，以及从日期变量中提取年、月、日。其次，我们介绍Python数据框（Data Frame），并将其与R中的数据框进行比较。最后，我们展示如何将数据导出为CSV、文本或pickle数据集，并讨论`df.to_csv()`和`df.to_pickle()`等函数。此外，我们还提供了几个示例，例如如何生成ff3Monthly.pickle、titanic.pickle和covid19.pickle。

*第18章：Python循环与条件语句*讨论了各种循环结构，如for循环和while循环。此外，我们还将解释如何使用各种条件语句来引导和重定向程序的执行流程。

*第19章：使用Python进行简单数据处理*将讨论许多基础的数据处理技巧，例如如何生成pandas.DataFrame、如何修改列名、添加和删除列。之后，我们将解释如何通过输入pandas.DataFrame的名称后加一个点（.）并按Tab键，来获取该DataFrame所有可用的附加函数列表。pandas.DataFrame拥有许多附加函数，如sum、min、max、median、sd、sort_values和groupby。最后，我们将解释四种合并方式：内连接（inner）、左连接（left）、右连接（right）和外连接（outer）。

*第20章：使用Python绘制简单图表*将讨论如何使用matplotlib Python模块生成各种类型的图表，例如绘制正态分布图、直线图、直方图以及给定股票的波动率图。

*第21章：使用Python进行简单字符串处理*将讨论与字符串处理相关的许多概念和问题，例如如何用新子串替换旧子串、搜索固定子串、将数字转换为字符串（反之亦然）。其他函数包括s.replace()、s.index()、s.rindex()、s.join()、s.split()和s.strip()。此外，我们还将介绍正则表达式的概念。

*第22章：项目：类型I和类型II*将讨论学生可以作为学期项目的三种项目类型。本章重点介绍前两种类型：类型I：通过搜索http://r-project.org和http://pypi.org来研究和解释一个R或Python包；类型II：在https://github.com或在线搜索以完成一个简单项目。本章提供了超过20个此类简单项目。

*第23章：项目类型III：SEC文件与财务报表分析*首先展示如何下载SEC季度索引的zip和文本文件。SEC文件是一座金矿，对于商学院学生尤其如此。另一个好的项目是下载SEC财务报表数据集，并将其处理生成带有RData和pickle（Python数据）扩展名的资产负债表和利润表数据集。至于第二部分（与第一部分无关），我们将讨论如何从各种来源下载数据集，例如SEC（美国证券交易委员会）、人口普查局、French教授的数据库以及其他来源。

*第24章：项目类型III：人口普查数据*展示如何从2010年和2020年人口普查数据库下载数据。这是一个很好的练习，因为数据集相对较大。此外，用于合并不同数据集的程序也更为复杂。

## 第一章

## R的安装与基础¹

### 引言

本章将对R进行简要介绍。首先，我们将论述为何任何商学院学生都应掌握至少一门计算机语言。对于商业分析、数据分析和数据科学项目的学生，他们应该掌握两门。为支持这一论点，我们将讨论一个重要概念：开源（Open-Source）。商业教育的未来是什么？有三个领域：领域知识、编程和数据。然后，我们将解释为何R和Python是商学院学生编程语言的首选。之后，我们将说明如何安装R软件、如何启动和退出R、R是否区分大小写，以及如何为变量赋值。在某种意义上，我们假设任何读者，尤其是商科专业的学生，对这个出色的软件一无所知。本书/课程的后半部分将从*第14章：Python基础*开始专注于Python。在本章中，我们将涵盖以下内容：

- 学生应掌握至少一门编程语言
- R、Python、Matlab和SAS的比较
- 开源的概念
- 下载和安装R的五个步骤，如何启动和退出R
- R基础及一些内置函数
- 为变量赋值的三种方式
- 选择有意义的变量名
- 数值变量与字符串变量
- 通过`scan()`输入数据
- 查找内置的n字母函数
- 三种计算机类型：Windows、Mac和Chromebook
- 所有章节列表
- 查找帮助、隐藏变量
- `rm(list=ls())`与`rm(list=ls(all=TRUE))`
- RStudio

> ¹ 配套R代码：source("http://datayyy.com/rpy/week1.txt")

### 1.1 请给我一门编程语言

我们的社会已进入所谓的大数据时代。这意味着我们可以利用大数据解决许多问题，例如选择更好的方法开发良药，以及通过分析海量数据来优化我们的运营。以金融为例，对于一个名为财务报表分析的主题，传统上，投资者或金融分析师只分析少数几家公司。那么，是否有可能分析所有可用的公司呢？另一个例子是将本福特定律（也称为第一数字定律）应用于几十家公司。由于SEC（美国证券交易委员会）已公开了2009年以来的所有财务报表，我们能否将本福特定律应用于所有在2021年第二季度提交了资产负债表、利润表和现金流量表的上市公司？顺便提一下，在2021年第二季度，有73,662家（唯一CIK）公司提交了各类报告/报表。

以SEC季度索引为例，我们的学生首先能否处理这些文件？有一个研究领域叫做市场微观结构，该领域使用的数据库称为TAQ（交易与报价）数据库。它们的数据量巨大，仅一天的数据就约有几GB。第三个例子与人口普查数据有关。我们能否利用2010年和2020年人口普查数据中的人口统计数据来预测私立学校的成功或失败？要完成上述所有任务，研究人员/学生需要一门编程语言。我们预测，在5年内，所有商学院学生都将被要求学习一门编程语言。在本书后续部分，我们将展示如何处理相对较大的数据集，如SEC文件、人口普查调查数据和纽约证券交易所高频数据。

### 1.2 开源的概念

开源被定义为免费且可供所有人使用。我们以YouTube为例。我们许多人都看过大量有趣、有教育意义或搞笑的视频。为了编辑这些视频，个人制作者可以使用免费软件来完成。排名前三的开源视频编辑软件是Shotcut、Davinci Resolve 17和Lightworks。在开源软件组件方面，我们有R、Python、Perl、Octave和Julia，它们都是免费的。关于开放数据，我们将用一整章来介绍：*第3章：开源数据*。开放代码意味着研究人员用户与其他潜在用户分享他们的代码（程序）。一个典型的例子是GitHub；其目标如下：

> 数百万开发者和公司在GitHub上构建、发布和维护他们的软件——这是全球最大、最先进的开发平台。

对于本课程/书籍，我们专注于R和Python，以及与商业相关的开源数据。我们已经生成了超过1,000个用R和Python编写的程序。此外，我们还生成了三个实用函数，用于搜索、显示和下载这些程序。我们将在后续章节中解释这三个函数。

## 1.3 商业教育的未来：3个领域

就未来5到10年大学/学院层面的商业教育而言，我们可以总结如下：领域知识、编程和数据技能。以金融为例，这被称为OSF（开源金融），Kane和Masters（2009）。其三字总结是金融、编程和数据。这三个领域对于下一阶段的发展至关重要。第一个词代表我们当前的状况/设计。

第一个词：金融
学生将学习相关课程，如公司金融、投资、投资组合理论、金融建模、期权理论、计量经济学、固定收益和商业统计。

第二个词：编程
如前一节所述，商学院学生应至少掌握一种编程语言。对于各种商业分析、数据分析或数据科学项目的学生，他们应至少理解两种计算机语言。在众多优秀的开源软件中，R和Python是首选的两个。

第三个词：数据
学生将接受培训，通过编写各种程序来使用他们的编程技能处理大数据集。以下是几个典型示例：下载从1993年第一季度到2022年第二季度的所有SEC季度索引文件，并生成相关的R和Python（Pickle）数据集（参见https://www.sec.gov/Archives/edgar/full-index/上的数据集）。从https://ftp.nyse.com/Historical%20Data%20Samples/下载一到两天的高频数据，然后使用买入价和卖出价估算股票价差。下载并处理2020年人口普查摘要文件#1及其数据集，地址为https://www.census.gov/data/datasets/2010/dec/summary-file-1.html。对于研究型学校的学生，他们应了解CRSP（证券价格研究中心，由芝加哥大学维护的金融数据库）、Compustat（由标准普尔维护的会计数据库）和TAQ（交易与报价，由纽约证券交易所维护的高频数据库）数据库。关于CRSP数据库，请参阅我们题为“用于教学的CRSP”的论文，Yan（2018）。

## 1.4 数据、信息与决策

根据韦氏词典，数据可以定义为：用于计算、分析或规划某事的事实或信息。数据可分为两大类：数值数据和非数值数据。例如，美国2020年的GDP增长率为-3.49%，比2019年下降了5.65%。一个典型的数据集是二维数据集。从雅虎财经，我们可以找到IBM（国际商业机器公司）的历史数据。上部如下所示。

```
> .show_ibmMonthly(5)
  Date       Open     High      Low     Close Adj.Close    Volume
1 2/1/1962 6.978967 7.151052 6.781389 6.845124 1.589991  6087720
2 3/1/1962 6.870618 7.087317 6.759082 6.790950 1.577623  5687625
3 4/1/1962 6.787763 6.787763 5.736138 5.787126 1.344423 13516935
4 5/1/1962 5.787126 6.242830 5.525175 5.003187 1.162903 51659325
5 6/1/1962 4.984066 4.984066 3.824092 4.324410 1.004773 71679765
>
```

稍后，我们将解释.show_ibmMonthly()函数。非数值数据的一个典型例子是文本，如演讲。Anand等人（2021）研究了财务披露可读性对未来股东行动主义的影响，以股东发起的代理提案表示。他们发现，10-K文件中MD&A（管理层讨论与分析）部分的语义复杂性显著预测了未来的股东提案。MD&A是上市公司年度报告或季度文件中的一个部分，管理层在此讨论公司的业绩。10-K是提交给SEC的年度财务报表。

## 1.5 为什么选择R？

在前面的章节中，我们提到了几种语言：R、Python、Octave、Perl和Julia。对于许多量化金融、商业分析和数据科学的硕士项目，R和Python是首选的两个。Matlabhelp.com（2021）对Matlab、R和Python进行了以下比较。

表1.1 Matlab、R和Python的比较

| Matlab | R | Python |
| :--- | :--- | :--- |
| MATLAB是一个商业工具，因此不是开源的。 | R不是商业工具或编程语言，因此是开放和免费的源代码。 | Python不是商业工具或编程语言，因此是开放和免费的源代码。 |
| MATLAB的速度不比R快。 | R的速度不比Python快。 | Python的速度远高于R和MATLAB。 |
| MATLAB用于许多应用，包括语音识别、图像处理等。 | R仅用于统计分析。 | Python与MATLAB用途相同，但其主要应用或基本用途是网页设计或编程。 | 
| MATLAB比R和Python更容易使用。 | R在理解和编写代码方面比MATLAB和Python稍难。 | Python比R和MATLAB难度低。 |
| MATLAB有各种函数库。 | 与MATLAB一样，R也有广泛的库。 | 与MATLAB和R一样，Python也有庞大的库。 |
| MATLAB是一种高级语言。 | R不是高级或低级语言，它是一种解释型语言。 | 与MATLAB和R一样，Python也有庞大的库。 |

Hayes（2019）展示了以下图片。从中我们可以看到，Python和R分别排名第一和第三。

![](img/0652452c78b72830466692f6bfd32d0d_35_0.png)

基于我们多年的教学经验，我们有以下表格。SAS和Matlab是两款昂贵的软件；然而，它们被金融行业广泛使用。对于SAS，它被银行业广泛使用。由于它们是付费软件，支持将是最好的。在下表中，5是最佳等级，1是最差。

表1.2 R、Python、Matlab和SAS的比较。

| | R | Python | SAS | Matlab |
|---|---|---|---|---|
| 成本 | 5 | 5 | 2 | 2 |
| 易学性 | 5 | 4 | 2 | 2 |
| 数据处理 | 4 | 4 | 5 | 2 |
| 大数据处理 | 2 | 2 | 5 | 2 |
| 当前就业 | 4 | 4 | 5 | 5 |
| 未来趋势 | 5 | 5 | 3 | 4 |
| 支持 | 2 | 2 | 5 | 5 |

在上表中，有两个条目与数据相关：数据处理和大数据处理。这里定义的大数据大小为几个GB。例如，就本书/课程而言，每日TAQ（交易与报价）数据可被视为大数据。基于我们多年向金融专业学生教授编程语言的经验，R是最好的入门选择。这背后有几个原因。首先，与Python相比，R相对容易学习。其次，R在许多领域被广泛使用，如量化金融、计量经济学和投资组合优化。第三，许多R包可用，截至2022年10月17日有18,743个，可以极大地帮助新学习者。

## 1.6 相关课程材料

为了帮助潜在学生在线学习本课程，我们生成了许多各种形式的数据集，如csv、RData、pickle（Python数据）和sas7bdat（SAS数据格式）。更多详情，请参阅*第3章：开源数据*。由于我们预计每节课至少有两个课堂练习，我们生成了许多课堂练习。输入`.inClassEx`，读者将看到一个列表。对于第一周（第1章和第2章），我们有以下结果。

```
> .inClassEx
function(i){
" i  chap Description
-  ---- ------------------------------------------
1  1  videos to install R
2  1  Estimate present values
3  2  Write an R function for the growing annuity
4  2  Add comments (help)
5  2  PVIF (Present value interest factor) table

Example 1:>.ice     # show all exercises
Example 2:>.ice(1)  # see the first one
```

动手实践是学习计算机语言最重要的方面。在Yan（2017）的论文《向金融学生教授编程技能：如何设计和教授一门优秀的课程》中，他总结了使编程课程成功的7个关键因素。这7个因素是：强烈的动机、一本好的教科书、一个动手学习的环境、数据密集型、一个具有挑战性的学期项目、多个支持性的R数据集，以及一个下载这些R数据集的简便方法。在本书中，我们将针对这些目标。此外，我们为每一章制作了至少一个视频。

## 1.7 所有章节

整个课程/书籍，即所有章节的列表如下所示。

```
> .allChapters
function(){
" 
*-----------------------------------------------------------------------*
* Programming for Data Analytics                     2022 by Yan        *
*-----------------------------------------------------------------------*
* R (1st half semester)              Python (2nd half semester)          *
*-----------------------------------------------------------------------*
* .c1 R basics                       .c14 Python basics                  *
* .c2 Simple R functions             .c15 Python modules                 *
* .c3 Open data                      .c16 Python data input              *
* .c4 Data input                     .c17 Python data output             *
* .c5 Simple data manipulation       .c18 Python loops, cond             *
* .c6 Data output                    .c19 Data manipulation              *
* .c7 Loops, if, else, logic or, and .c20 Data and plot                  *
* .c8 For, if graph and moving GIF   .c21 Python string manipulations    *
* .c9 Date var, data.frame and list  --- below is optional ---           *
* .c10 Matrix manipulation           .c22 Project types I and II         *
* .c11 String manipulation           .c23 Project type III               *
* .c12 Introduction to R packages    .c24 Term Projects                  *
* .c13 Zip,SAS,Pickle,Google Drive   *                                   *
*-----------------------------------------------------------------------*"
```

整本书分为三个部分。第一部分是关于R的，从第1章到第13章；第二部分是关于Python的，从第14章到第21章。第三部分展示了一些优秀的项目。对于数据分析和商业分析的学生，这本书可以用作教科书（一学期）。每周，学生应学习2

## 1.8 如何下载和安装 R

安装 R 需要以下 5 个步骤。

-   步骤 1：访问 http://www.r-project.org
-   步骤 2：点击“Download”下的“CRAN”
-   步骤 3：选择一个镜像地址
-   步骤 4：选择合适的软件（PC 或 Mac）
-   步骤 5：点击“base” [Windows 用户]

完成后，您的桌面上会出现一个 R 图标。

## 1.9 如何启动和退出 R

要启动 R，请双击桌面上的图标。

![](img/0652452c78b72830466692f6bfd32d0d_38_0.png)

要退出，只需在 R 提示符（>）后输入 `q()`。

```
> q() # 第一种退出方式
```

`#` 之后的任何内容都是注释。

```
# 这是一行注释
# > 是 R 提示符
```

退出时，程序会询问您是否“保存工作空间映像？”，即是否保留所有变量或函数以供将来使用。此时，只需回答“否”。

![](img/0652452c78b72830466692f6bfd32d0d_38_1.png)

另一种退出方式见下文。

```
# [点击] 菜单栏上的“文件” - - > “退出”
```

要不保存退出 R，我们使用 `q("no")` 命令。

```
> q("no")  # 不保存退出 R
> q("yes") # 退出 R 并保留变量和函数
```

## 1.10 幂函数：^ 或 **

对于幂函数，我们可以使用 `^` 或 `**`，如下所示。

```
>2^3
[1] 8
> 10**2
[1] 100
```

对于第一个 `2^3`，它等同于 2³，即 2*2*2=8。

## 1.11 将值赋给变量的 3 种方式

将值赋给变量的第一种方式是使用 `<-`。

```
> x<-10
```

要显示变量的值，只需输入其名称。

```
> x
[1] 10
```

将值赋给变量的第二种和第三种方式是使用 `=` 和 `->`。

```
> y=2
> 10->x
```

`->` 赋值可以使我们的调试工作更容易。假设我们想测试一个程序，该程序估算以 8% 的年贴现率计算，两年后收到的 100 美元的现值。相关公式如下所示。

> pv=fv/(1+R)ⁿ , (1)

其中 pv 是现值，fv 是未来值，R 是期间利率，n 是期数。我们可以输入以下代码来获得结果。

```
> 100/(1+0.08)^2
[1] 85.73388
```

之后，我们改变了主意。现在，我们尝试将结果赋给一个变量，例如 `pv`。为了节省时间，我们只需使用向上箭头键调出上一个命令。然后在上述命令末尾添加“->pv”。

```
> 100/(1+0.08)^2->pv
> pv
[1] 85.73388
```

要赋值一组值，我们使用 `c(1,2.6,4.3,5.25)`，其中“c”代表连接（concatenate）。

```
> x<-c(1,2,4,6)   # 赋值一个向量（列值）
```

要赋值一组连续的整数，我们可以使用 `n1:n2`，例如 `1:10`。

```
> y<-1:50
> x<-c(1:5,8:12)
> x
[1] 1 2 3 4 5 8 9 10 11 12
```

我们也可以从高到低输入数据，即反转顺序。

```
> y<-5:1
```

`rev()` 函数可用于反转输入的数据集。

```
> x<-5:1
> x<-rev(1:5)   # 与上面相同
```

如果我们的数字中有一个不是整数会发生什么？尝试以下代码并打印 `x` 以查看结果。

```
> x<-1.5:10
```

## 1.12 大小写敏感性，以及将多个命令放在一行

在 R 中，我们不需要在使用变量之前定义它。

```
# 变量在赋值前未定义
> fv<-100
```

R 是大小写敏感的，这意味着大写 `X` 和小写 `x` 是不同的变量。

```
> x<-10       # 小写 x
> X           # x 的大写字母
Error: object 'X' not found
```

要将多个 R 命令放在一行，使用分号。

```
> fv<-10; pv<-100; n<-10; rate<-0.05
```

## 1.13 ls() 和 rm() 函数

有时，我们需要检查所有现有的变量（对象）。为此，我们使用 `ls()` 函数。

```
> ls()
```

当一个变量不再需要时，我们可以将其从内存中移除。

```
> rm(x) # 移除名为 x 的变量
```

要同时移除多个变量（对象），我们使用逗号分隔它们。

```
> rm(x,y,pv)     # 移除 x, y 和 pv
```

要移除所有变量（对象），我们有以下代码。

```
> rm(list=ls())  # 移除所有变量（对象）
```

移除所有对象（变量）的第二种方式如下所示。

```
# [点击] “Misc” - - > “Remove all objects ... ”
```

要在屏幕上打印一个字符变量（即字符串），我们可以使用 `cat()` 或 `print()` 函数。请记住用双引号或单引号将我们的句子括起来。

```
> cat("hello, world!\n\n\n") #\n 代表换行
hello, world!

>
```

在上面的输出中，有两个空行。也可以使用 `print()` 函数。

```
> print('hello R!')
[1] "hello R!"
```

请注意，`\n` 对 `print()` 函数不起作用。

```
> print('hello world\n')
[1] "hello world\n"
```

我们也可以打印一个已定义的变量。

```
> x<-'this is great'
> print(x)
[1] "this is great"
```

## 1.14 换行符（+），返回 R 提示符

当一个命令占据多行时，符号 `+` 将出现。假设我们打算将 `x` 赋值为从 1 到 10 的值。

```
> x<-1:10
```

由于某种原因，我们在完成整个命令之前按下了回车键，如下所示。换句话说，我们使用多行来完成命令。

```
> x<-1:
+ 10
> x
[1] 1 2 3 4 5 6 7 8 9 10
```

通常，尤其是对于初学者，我们会按错几个键，例如一个没有匹配的双引号或单引号。有时，我们根本不想找出问题所在，因为这可能太耗时。相反，我们只想返回 R 提示符并重新输入命令。在这些情况下，我们按键盘左上角的“Esc”键，返回到 R 提示符（>）。

```
> x<-‘9"(999asdfklj
+ > # 使用 ‘Esc’ 返回到 R 提示符
```

## 1.15 seq() 函数

`seq()` 函数用于生成一组值。

```
> x<-seq(1, 19, by = 2)
> x
[1] 1 3 5 7 9 11 13 15 17 19
```

以下命令使用 `pi` 作为增量值。

```
> x<-5:1
> x<-seq(1, 11, by = pi)
> x
[1] 1.000000 4.141593 7.283185 10.424778
```

完整的命令具有以下格式。

```
>seq(from=1,to=3, by =0.5)
[1] 1.0 1.5 2.0 2.5 3.0
```

## 1.16 rep() 和 length() 函数

`rep()` 函数用于将相同的值重复 n 次，如下所示。

```
> x=rep(0,100)
> head(x)
[1] 0 0 0 0 0 0
```

要查找向量的值（观测值）数量，我们应用 `length()` 函数，如下所示。

```
> length(x)
[1] 100
```

## 1.17 使用有意义的变量名

为了清晰起见，生成有意义的变量始终是一个好主意，例如 `pv` 代表现值，`fv` 代表未来值，`pv_f` 代表现值函数，`pv_annuity_f` 代表年金现值函数。通过使用这些名称，我们和其他用户可以更容易地理解程序。

## 1.18 位置和关键字方法

有两种输入数据的方式：位置和关键字。对于 `seq()` 函数，其格式为 `seq(from,to,by)`。在下面的单行代码中，我们使用位置变量方法。换句话说，输入变量的含义取决于其在输入变量集中的位置。

```
> x<-seq(1,3,0.5)    # 位置变量方法
```

对于关键字方法，我们在每个输入值前添加一个关键字，例如 `from=1`。关键字方法的一个优点是输入变量的顺序不起作用；因此，以下三个语句是等效的。

```
> seq(from=1,to=3,by=0.5) # 它们是等效的
> seq(to=3,from=1,by=0.5)
> seq(by=0.5,to=3,from=1)
```

在下一章中，当我们讨论如何编写自己的函数时，我们将回到这两种输入方法。

## 1.19 通过 scan() 输入数据

从键盘输入数据的另一种简单方法是使用 `scan()` 函数。

```
> x<-scan()
1: 1
2: 3
3: 4
4: 2.5
5: 5
6:
Read 5 items
> x
 [1] 1.0 3.0 4.0 2.5 5.0
```

要输入多列，我们可以先使用一个向量，然后使用 `matrix()` 函数将其转换。所需的输入格式（两列）在下面的右侧面板中给出。

```
> x<-scan()
1: 1 3 3 6 5 6 7 8
9:
Read 8 items
> y<-matrix(x,4,2,byrow=T)
> y
     [,1] [,2]
[1,]    1    3
[2,]    3    6
[3,]    5    6
[4,]    7    8
```

在上面的例子中，我们按行转换向量。另一方面，如果我们按列转换向量，必须稍微修改一下代码。

```
> x<-scan()
1: 1 3 5 7 3 6 6 8
9:
Read 8 items
> y<-matrix(x,4,2,byrow=F)
# 或使用默认值 y<-matrix(x,4,2)
```

## 1.20 从剪贴板获取数据

这里我们讨论一种从 Excel 获取数据的非常简单的方法；此方法适用于小型数据集。假设我们有以下 Excel 电子表格。

|   | A | B |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 3 | 4 |
| 3 | 5 | 6 |

我们可以高亮并复制数据，然后执行以下命令（适用于 Windows 用户）。

```
> x<-read.table("clipboard")
> x
  V1 V2
1  1  2
2  3  4
3  5  6
```

对于 Mac 用户，他们使用以下命令从剪贴板读取数据。

```
d<-read.table(pipe("pbpaste"))
d<-read.table(pipe("pbpaste"),header=T)
d<-read.table(pipe("pbpaste"),sep="\t",header=T)
```

请注意，`pipe("pbpaste")` 是在 Mac OS X 中访问剪贴板的正确方式，而在 Windows 中则是 'clipboard'，这在上一节中已讨论过。符号 '\t' 代表制表符。假设我们的数据可能包含标题（即列名），如下所示。

|   | A | B |
|---|---|---|
| 1 | date | ret |
| 2 | 19990102 | 0.0034 |
| 3 | 19990202 | 0.0451 |
| 4 | 19990204 | -0.0023 |

对于这种情况，我们只需添加 "header=T"，如下所示。这里的字母 T 代表 TRUE。

```
> x<-read.table("clipboard", header=T)
> x
      date    ret
1 19990102 0.0034
2 19990202 0.0451
3 19990204 -0.0023
```

当我们从记事本或 MS-word 文件复制数据时，上述操作是正确的。我们应该注意最后一行。下面展示了最后一行结束的两种不同方式。

![](img/0652452c78b72830466692f6bfd32d0d_46_0.png)

对于上面左侧面板所示的格式，当我们执行命令 `x<-read.table("clipboard")` 时，会收到以下警告信息。幸运的是，变量将取其应有的值。

```
> x<-read.table("clipboard")
warning message:
In read.table("clipboard") :
  incomplete final line found by readTableHeader on 'clipboard'
```

## 1.21 将 R 用作计算器

R 可以用作计算器，因为调用各种内置的 R 函数非常直接。例如，`mean()` 函数用于计算平均值。

```
> x<-1:50
> mean(x)
[1] 25.5
```

其他内置函数也存在，例如 `max()`、`min()`、`median()`、`sd()` 和 `var()`。

```
> x<-1:50
> max(x)
[1] 50
> min(x)
[1] 1
> median(x)
[1] 25.5
> sd(x)
[1] 14.57738
```

下表总结了一组最常用的函数。

### 表 1.3：一些基本函数列表

| 函数 | 含义 | 示例 |
| :--- | :--- | :--- |
| mean() | 均值 | x<-1:10;mean(x) # 5.5 |
| median() | 中位数 | x<-1:10;median(x) # 5.5 |
| min() | 最小值 | x<-1:10;min(x) # 1 |
| max() | 最大值 | x<-1:10;max(x) # 10 |
| var() | 方差 | x<-1:10;var(x) # .166667 |
| sd() | 标准差 | x<-1:10;sd(x) # 3.027650 |
| exp() | 指数函数 | exp(2.3) # 9.974182 |
| log() | 自然对数函数 | log(4.5) # 1.504077 |
| log10() | 以10为底的对数 | log10(4.3) # 0.6334685 |
| sum() | 求和 | x<-1:10;sum(x) # 55 |
| sort() | 升序排序 | x<-c(6,-1,3);sort(x)#-1 3 6 |
| range() | 变量的范围 | x<-1.5:10;range(x) # 1.5 9.5 |
| diff() | 向量的差分 | x<-c(1,2.3,4.5);diff(x)#1.3 2.2 |
| ceiling() | 大于 x 的最小整数 | x<-9.5; ceiling(x) # 10 |
| floor() | 小于 x 的最大整数 | x<-9.5; floor(x) # 9 |
| as.integer() | 取整数值 | x<-9.5;as.integer(x)# 9 |
| prod() | 获取向量的乘积 | x<-1:3;prod(x) # 6 |
| quantile() | 向量的分位数 | x<-1:100; quantile(x) 0% 25% 50% 75% 100% 1.00 25.75 50.50 75.25 100.00 |

有时，为了方便，我们需要更改目录。相关步骤如下。

```
# 更改目录
# [点击] 文件 --> "更改工作目录..." [选择]
```

## 1.22 使用上、下箭头键

我们可以使用上、下箭头键来调用上一个命令并进行修改。

```
> x<-1:500
> y<-10:510
```

执行一组命令行后，我们可以使用上、下箭头键来回移动，以调用和更正“旧”命令。这对于检查和修改我们的代码极其方便，因为我们可以用新的输入或微小的修改来调用上一个命令。

## 1.23 寻求帮助

有几种方法可以查找特定 R 函数的信息。如果我们对 `mean` 函数感兴趣，可以执行 `?mean`、`help(mean)` 或 `example(mean)`。

```
>?mean
```

命令 `help(mean)` 与 `?mean` 达到相同的目的。

```
>help(mean)
```

要获取特定函数的示例，我们可以使用 `example()` 函数。

```
>example(mean)
```

我们也可以使用菜单栏上的“帮助”。

```
> # [点击] "帮助" - -> "R 常见问题解答"
```

下图显示了点击菜单栏上的“帮助”图标后的所有条目。

![](img/0652452c78b72830466692f6bfd32d0d_49_0.png)

当不确定所讨论函数的拼写时，我们可以使用 `apropos()` 函数。

```
> apropos("mea")
[1] ".colMeans"
[2] ".rowMeans"
[3] "colMeans"
[4] "influence.measures"
[5] "kmeans"
[6] "mean"
[7] "mean.Date"
[8] "mean.default"
[9] "mean.difftime"
[10] "mean.POSIXct"
[11] "mean.POSIXlt"
[12] "rowMeans"
[13] "weighted.mean"
```

另一种选择是使用 `find()` 函数，它也能达到相同的目的。

## 1.24 .nLetterFunctions 函数

为了帮助读者/学生收集所有 n 个字母的内置函数，我们生成了一个名为 `.nLetterFunctions()` 的函数。例如，要获取所有 4 个字母的函数，我们执行 `.nLetterFunctions(4)`，如下所示。

```
> .nLetterFunctions(4)
 [1] "%in%" "[[<-" "acos" "add1" "args" "as<-" "asin" "asS3" "asS4" "atan"
 [11] "attr" "axis" "Axis" "beta" "body" "call" "cars" "chol" "cite" "clip"
 [21] "coef" "Conj" "cosh" "data" "date" "demo" "dexp" "dget" "diag" "diff"
 [31] "dist" "dput" "drop" "dump" "ecdf" "edit" "e1<-" "euro" "eval" "fifo"
 [41] "file" "find" "Find" "get0" "grDevices" "grep" "grey" "grid" "gsub" "head"
 [51] "help" "hist" "Iris" "is.R" "jpeg" "line" "list" "load" "logb" "lower.tri"
 [61] "logb" "Lty" "Machine" "menu" "menu" "merge" "next" "nchar" "NCOL" "nargs"
 [71] "nchar" "Nline" "nobs" "norm" "nrow" "NROW" "open" "paste" "page" "Pair"
 [81] "pexp" "pico" "pipe" "plot" "plot" "pmax" "pmin" "poly" "prod" "proj"
 [91] "qexp" "gr.Q" "qr.R" "qr.X" "quit" "rank" "rect" "rexp" "rock" "save"
[101] "scan" "seek" "show" "sign" "sinh" "sink" "slot" "sort" "sqrt" "stem"
[111] "step" "stop" "tail" "tanh" "text" "tiff" "time" "vcov" "view" "with"
[121] "xfig"
>
```

请注意，nLetterFunctions 前面有一个点。对于每个函数，我们只需输入其名称即可获取有关其用法的更多信息。

## 1.25 隐藏变量和函数

如果我们想定义一个隐藏变量，我们可以以点开头命名变量，如下所示。

```
> x<-10
> .x<-100
```

对于上面的代码，`x` 和 `.x` 是不同的变量。我们可以使用 `ls()` 来查看 `x` 的存在。

```
> ls()
 [1] "x"
```

要查看所有隐藏变量和/或函数，我们必须指定 `all=TRUE`，如下所示。

```
> ls(all=TRUE)
 [1] ".x" "x"
```

要删除我们定义的所有变量或函数，我们可以使用 `rm(list=ls())`。但是，如果我们想删除所有对象（包括隐藏的），我们需要指定 `all=TRUE`。

```
> ls(all=TRUE)
 [1] ".x"
> rm(list=ls(all=TRUE)) # 删除所有对象
                        # 包括隐藏的
> ls(all=TRUE)
character(0)
```

另一种删除所有对象（包括隐藏对象）的方法是点击菜单栏上的“杂项”，然后点击“删除所有对象”。除了一个点，我们还可以在变量或函数名前使用多个点，如下所示。

```
> ..path<-"http://datayyy.com/"
> ...path<-"http://datayyy.com/"
> ....path<-"http://datayyy.com/"
> ls(all=T)
[1] "....path" "...path" "..path" ".m" ".mean" "a"
```

## 1.26 RStudio

值得一提的是一个名为 RStudio 的平台，它可以作为 R 控制台的替代品。感兴趣的读者/学生可以在 https://rstudio.com/products/rstudio/download/ 下载并安装它。首次启动 RStudio 后，我们将看到以下三个面板。

![](img/0652452c78b72830466692f6bfd32d0d_51_0.png)

左侧面板非常像我们普通的 R 控制台；我们可以在那里输入代码。在左侧面板输入命令后，这些值将显示在右上角的面板中，如下所示。

| 左侧面板 | 右上方面板显示 |
| --- | --- |
| > pv=10
> r=0.1
> n=2
> fv=pv*(1+r)^n
> fv
[1] 12.1 | 环境  历史记录  连接  教程
导入数据集
全局环境
数值
fv  12.1
n  2
pv  10
r  0.1 |

要编写一个可保存的程序，请点击“文件”，然后点击“新建”。我们将看到第4号面板弹出，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_52_0.png)

使用RStudio有几个优点。首先，我们有多个面板可供操作。其次，它色彩丰富，这将减少输入错误的机会。第三，在输入时，一些符号可能会自动弹出。根据Barr (2013)的说法，我们应该使用RStudio有6个原因。另一个优点是RStudio的结构类似于Python编辑器Spyder。一个缺点是RStudio比R控制台更复杂。偶尔，与R控制台相比，一些代码在RStudio上可能无法正常工作。

## 1.27 关于帮助的更多信息

在R控制台上点击菜单栏的“帮助”后，我们将看到关于R的常见问题解答、关于Windows版R的常见问题解答、手册（PDF格式）等，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_53_0.png)

另一方面，RStudio右下角的面板是一个帮助窗口，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_53_1.png)

## 1.28 Windows、Mac和Chromebook

在学习编程语言时，读者/学生需要一台个人电脑来编写代码和运行程序。我们有两种类型的电脑：PC（Windows）和Mac。对于大多数功能，它们之间没有区别。另一方面，存在一些细微的差别，例如如何定义路径，以及在哪里找到我们下载的数据集或程序。为了帮助Mac用户，我们生成了一个帮助菜单。通过输入`.macusers`（或简写为`.mac`），将弹出以下菜单。

```
> .macUsers
function(i){
"Objective: help Mac users

 i   Explanation
---  --------------
1    How to install R
2    Use TextEdit On Mac
3    Change your working directory (Mac)
4    video: change your working directory (Mac)
5    TextEdit
6    clipboard read:  [more detailed explanation]
7    .readClipboardMac : read from a clipboad for Mac users
8    clipboard write: [more detailed explanation]
9    .writeClipboardMac : write to a clipboad for Mac users
10   .writeClipWindowsMac : for both Windows and Mac
11   .readClipWindowsMac : for both Windows and Mac
12   library(clipr):read_clip_tbl()
13   library(clipr):write_clip_tbl()
14   clear your R console
15   Virtual Lab
16   Chromebook PC and Mac
17   Notability app install for macOS users
18   Using Python on a Mac
19   Install pip on a Mac
20   How To Correctly Install Python Modules On Mac!
21   Save as as test.R or test.txt
```

少数学生可能会使用Chromebook。Chromebook本质上是一台运行Google Chrome OS（操作系统）的笔记本电脑，而不是Windows或MacOS。Dube (2020)讨论了使用Chromebook的5个优缺点。为了帮助Chromebook用户，我们生成了一个帮助菜单。通过输入`.chromebook`（或简写为`.cb`），将弹出以下菜单。

```
>
> .chromebook
function(i){
"Objective: help for Chromebook users

 i   Explanation
---  --------------
1    What is a Chromebook?
2    Enabling Linux on Chrome OS
3    Installing R and RStudio on a Chromebook
4    R installation on Linux
```

对于Mac和Chrome用户，一个替代方案是使用下一节讨论的所谓虚拟实验室。

## 1.29 虚拟实验室

本节对于能够在自己电脑上运行R和Python的学生/读者是可选的。对于Geneseo以外的学生/读者，本节内容有所不同。对于纽约州立大学Geneseo分校的读者/学生，只需访问网站 http://go.geneseo.edu/publicvirtuallab，如下所示。

# R安装与基础

![](img/0652452c78b72830466692f6bfd32d0d_55_0.png)

点击“Public Lab”后，我们将看到以下图像。

![](img/0652452c78b72830466692f6bfd32d0d_55_1.png)

勾选“File transfer”框，然后点击“Allow”。输入您的用户名和密码，然后点击“Submit”，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_55_2.png)

我们将看到以下桌面。

![](img/0652452c78b72830466692f6bfd32d0d_55_3.png)

点击R图标后，我们可以启动R（此处为节省空间未显示）。要退出此虚拟实验室，请点击右上角的相应图标，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_56_0.png)

在本书后面，我们将解释如何将我们的数据和文件上传到此虚拟实验室，以及如何将我们的结果或数据集输出到OneDrive和其他个人设备。在*第14章：Python基础*中，我们将解释如何使用此虚拟实验室启动Python。

## 1.30 总结

在本章中，我们讨论了如何安装R、其基础知识和值赋值。这些是学习计算机语言最基本的概念。在本书/课程的后面，我们将反复使用这些概念。因此，如果新用户对这些新概念感到不知所措，他/她应该有一定的信心。

在下一章，*第2章：使用R的简单函数*，我们将讨论如何编写单行R函数，并解释如何将其扩展为多行函数。此外，我们解释如何添加注释以使我们的函数更具可读性。例如，我们可以添加程序的目标、函数使用的公式、输入变量的定义、任何默认值以及一些具体的例子。由于这些额外的注释或帮助，我们的函数变得不言自明。

## 参考文献

Anand, Abhinav, Xing Huan, and Jalaj Pathak, 2021, Does financial disclosure readability predict shareholder activism? https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3991459

Barr, Andrew, 2013, Top 6 reasons you need to be using RStudio, https://www.r-bloggers.com/2013/02/top-6-reasons-you-need-to-be-using-rstudio/

Blackmagic, Davici Resolve 17, 2021, https://www.blackmagicdesign.com/products/davinciresolve/

Dube, Kat, 2020, 5 Pros And Cons Of Using A Chromebook, http://datayyy.com/webs/chromebook.html

Github, 2021, http://github.com

Hayes, Bob, 2019, Programming Languages Most Used and Recommended by Data Scientists, https://businessoverbroadway.com/2019/01/13/programming-languages-most-used-and-recommended-by-data-scientists/

Kane, David and Joseph D. Masters, 2009, Open Source Finance, Investing, https://joi.pm-research.com/content/18/1/92

Lightworks, 14, https://www.lwks.com

Matlabhelp.com, Comparison of R, MATLAB and Python: https://www.matlabhelp.com/comparison-of-r-matlab-and-python/

Merriam-Webster, data's definition, https://www.merriam-webster.com/dictionary/data

Shotcut, 2021, http://shotcut.com

Video #1: DANL100 Chapter 1: R basics, https://www.youtube.com/watch?v=xP6PTpcuciU

Video #2, How to download and install R (6m39s) [for windows) https://www.youtube.com/watch?v=ZoPJGmpYJzw

Video #3, Programming in R - Getting Started - Installing R and RStudio on a Mac (5m59s), https://www.youtube.com/watch?v=Ywj6yNfc5nM

Yan, Yuxing, 2018, CRSP for Teaching, SSRN working papers, https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3303504

Yan, Yuxing, 2016, Teaching programming skills to finance students: how to design and teach a great course, https://link.springer.com/article/10.1186/s40854-017-0081-x

# 附录A

将以下行复制并粘贴到R窗口。

```
source("http://datayyy.com/rpy/week1.txt")
```

```
*------------------------------------------------------------*
* Programming for Data Analytics          2022 by Yan         *
*------------------------------------------------------------*
* .c1  R installation,basics, value assignment                *
* .c2  writing simple R functions                             *
*------------------------------------------------------------*
* >.c1      # go to chapter 1 (a dot in front of c1)          *
* >.uu      # go to the utility menu                          *
* >.rpy     # back to this main menu                          *
*------------------------------------------------------------*
```

# 附录B：查找第1章的内容。

要查看第1章的内容，我们输入`.c1`。注意c1前面有一个点。

```
> .c1
function(i){
" i  Chapter 1: R basics
-  ----------------------------------------
0  Survey results
1  Download and install R
2  Launch/quit R, one line for this course
3  Clear console, 2 types of comments
4  3 ways to assign a value/values & how to show its value
5  Use up and down arrow keys to recall the previous commands
6  R is case sensitive
7  Normal operations: +, -, /, ^ (power)
8  listing function ls()
9  remove a variable or several variables
10 remove all variables
11 use meaningful variable names
12 current working directory
13 head() and tail() functions
14 mean() for calculating mean and sd() for standard deviation
15 put several commands on one line
16 Using .nLetterFunctions() to show all n-letter functions
17 help(), and example() functionss
18 File transfer betweem your computer and the virtual lab
19 YouTube
20 Links

Example #1:>.c1   # see the above list
Example #2:>.c1(1) # see the first explanation
```

## 附录 C：实用函数

输入 `.uu` 可查看与实用函数相关的菜单，如下所示。

```
> .uu
function(){
""
*--------------------------------------------------*
* 实用工具              -- 快捷方式 --            *
*--------------------------------------------------*
* .allchapters           # .all                     *
* .calendar              # .cal                     *
* .officeHours           # .oh                      *
* .videos                # .v                       *
* .macUsers              # .mac                     *
* .chromebook            # #cb                      *
* .virtualLab            # .vl # 字母 l 或 1       *
* .inClassEx             # .ice                     *
*--------------------------------------------------*
* >.ice                   # 查看 ice 列表          *
* >.uu                    # 返回实用工具           *
* >.rpy                   # 返回主菜单             *
*--------------------------------------------------*
```

## 练习题

- 1.1 使用 R 有哪些优势？
- 1.2 “开源”是什么意思？
- 1.3 请列举几个开源软件的例子。
- 1.4 计算机有哪三种类型？
- 1.5 比较 R 与 Python 和 SAS。它们各有什么优缺点？
- 1.6 R 的主页是什么？
- 1.7 如何为新变量赋值？
- 1.8 为新变量赋值有几种方法？
- 1.9 `ls()` 和 `rm()` 有什么区别？
- 1.10 生成一个从 2 到 15 的向量，再生成一个从 20 到 40 的向量。估算它们的均值、标准差和中位数。
- 1.11 使用 R 可能有哪些缺点？
- 1.12 R 是否区分大小写？
- 1.13 R 是免费的吗？
- 1.14 如何获取 R 的帮助？
- 1.15 如何添加注释？
- 1.16 安装 R 困难吗？
- 1.17 R 软件会编译注释行吗？
- 1.18 空格在 R 命令中起作用吗？
- 1.19 如何下载与 R 相关的手册？
- 1.20 输入 x 的值，范围从 1 到 100，以及从 202 到 300。
- 1.21 反转上一练习中的输入值。
- 1.22 R 中有多少个 5 个字母长的内置函数？
- 1.23 如何查找所有章节的标题？
- 1.24 使用 R 时如何获得支持？
- 1.25 什么是 RStudio？从哪里可以下载和安装它？
- 1.26 使用 RStudio 有哪些优势？
- 1.27 彩色代码如何帮助程序员？
- 1.28 以下代码是什么意思？
    >q("no")
- 1.29 从哪里可以找到学习 R 的帮助？
- 1.30 根据 Barr (2013)，使用 RStudio 有哪些优势？
- 1.31 上下箭头键有什么用途？
- 1.32 在什么场景下使用符号 "<--" 来赋值？
- 1.33 为什么我们称之为“tab 键的神奇用法”？
- 1.34 函数 `seq()` 和 `rep()` 有什么区别？
- 1.35 R 中有多少个 6 个字母长的内置函数？
- 1.36 `seq()` 函数的用途是什么？请举例说明。
- 1.37 `rep()` 函数的用途是什么？请举例说明。
- 1.38 判断正误：R 和 Python 都是开源语言？
- 1.39 调试以下代码。
    >q("Yes")

## 第 2 章

## 使用 R 的简单函数

### 引言

R 中进行的大多数计算都涉及各种函数。在本章中，我们将重点介绍如何在 R 中编写简单函数。在熟悉了基本结构之后，我们将讨论如何输入值，以及添加注释（帮助）以使我们的函数具有自解释性。在本章结束时，学生/读者应具备足够的知识和技能来构建一个用 R 编写的金融计算器。我们将涵盖以下主题：

- 最简单的函数
- R 函数的结构
- 几个单行程序
- 多行程序
- 三种输入值的方法以及输入参数的默认值
- 添加注释使我们的函数具有自解释性
- 良好缩进的程序更具可读性
- 列出文件，`dir()` 与 `ls()`
- 如何保存我们的函数
- R 程序的扩展名并不关键，隐藏函数

## 2.1 最简单的函数

最简单的函数只需要一行。下面生成了一个名为 'triple' 的函数。这个函数会将任何输入值乘以三。

```
> triple<-function(x)x*3
```

用户定义函数的结构如下：一个函数名，例如上面的 triple（读者可以使用其他名称），后跟 <-function()。我们在括号中插入输入变量，而最后一部分将是函数体。在上面的例子中，x*3 将是我们的计算，同时也是我们的输出值。要调用或使用该函数，只需像使用任何内置 R 函数（如 `min()`）一样对待它即可。

```
> triple(2)
[1] 6
> triple(2.45)
[1] 7.35
```

我们也可以在设计函数时使用 "=" 代替 "<-"，如下所示。

```
> double_f=function(x)x*2
```

## 2.2 单行函数

在本节中，我们将讨论几个单行函数，从相对简单的开始，然后转向更复杂的。第一个是计算矩形的面积。使用以下公式计算其面积。

A=W*H, (1)

其中 A 是面积，w 是宽度，H 是高度。单行 R 程序如下所示。

```
> areaRectangle<-function(w,h)w*h
> areaRectangle(2,10)
[1] 20
> areaRectangle(2.5,2.31)
[1] 5.775
```

正方形的周长定义为一边长度乘以 4：

周长= 4×L, (2)

其中周长是正方形的总长度，L 是正方形一边的长度。通常，我们使用小写字母作为变量。由于小写字母 l（字母）与数字 1 几乎相同，我们在此情况下使用大写字母 L。

```
> perimeterSquare<-function(L)4*L
> perimeterSquare(2)
[1] 8
> perimeterSquare(3.12)
[1] 12.48
```

在上面的代码中，我们使用了一个相对较长的名称，因为仅从其名称就可以清楚地了解其用途。接下来，我们展示如何编写一个名为 `pv_f` 的函数，用于计算现值，给定未来值、贴现率和期数。使用的公式如下所示。

pv=fv/(1+R)^n

其中 pv 是现值，fv 是未来值，R 是周期贴现率，n 是期数。单行程序如下所示。

```
> pv_f<-function(fv,r,n)fv/(1+r)^n
```

`pv_f` 是我们的函数名，`function` 是关键字。在一对括号内，有三个输入变量：`fv`、`r` 和 `n`。最后一部分 `fv/(1+r)^n` 是我们的计算，它也作为我们的输出。插入符号 `^` 用于幂函数。例如，2^3=2*2*2=8。此外，双乘号 `**` 等同于 `^` 用于幂函数，如下所示。

```
> 2^3          # 2^3=2*2*2
[1] 8
> 5**2         # 5**2=5*5
[1] 25
```

要调用或执行该函数，我们按照顺序输入三个值。两年后收到的 100 美元，年贴现率为 8%，其现值是多少？结果如下所示。

```
> pv_f(100,0.08,2)
[1] 85.73388
```

两年后收到的 100 美元的现值是今天的 86.73 美元。下面，我们有五个与金融相关的公式：一个现值的未来值、年金的现值、永续年金的现值、增长永续年金的现值以及年金的未来值。

fv=pv(1+R)^n

pv(年金)=c/R*(1-1/(1+R)^n)

pv(永续年金)=c/R

pv(增长永续年金) = c/(R-g)

fv(年金)=c/R*((1+R)^n-1)

其中 fv 是未来值，pv 是现值，R 是周期贴现率，n 是期数，c 是周期现金流，g 是恒定增长率。

年金定义为在 n 个时期内以相同间隔发生的相同现金流。对于公式 (5) 到 (8)，有一个额外要求：第一次现金流发生在第一期期末。更详细的解释，请参见第 26、27 和 28 节。

永续年金定义为以相同间隔永远发生的相同现金流。同样，公式 (6) 有另一个条件：第一次现金流发生在第一期期末。

增长年金是指一系列定期付款，其金额随每次付款而增加。对于公式 (7)，第一次现金流 `c` 发生在第一期期末，且增长率恒定。这五个公式的单行程序如下所示。

```
> fv_f<-function(pv,r,n)pv*(1+r)^n
> pv_annuity<-function(c,r,n)1/r*(1-1/((1+r)^n))
> pv_perpetuity<-function(c,r)c/r
> pv_growing_perpetuity<-function(c,r,g)c/(r-g)
> fv_annuity<-function(c,r,n)c/r*((1+r)^n-1)
```

如果给定公司金融课程的 40 个这样的公式，你能为每个公式编写一个单行函数吗？希望到目前为止，你的答案应该是一个明确的“是”。

## 2.3 三种输入值的方法

要调用或执行至少需要一个输入值的函数，有三种输入值的方法：位置参数、关键字参数或混合参数。假设我们有一个名为 `pv_f` 的函数，代码如下。

```
> pv_f<-function(fv,r,n)fv/(1+r)^n
```

输入三个输入值 100、0.08 和 1 后，我们将得到以下结果。

```
> pv_f(100,0.08,1)
[1] 92.59259
```

自然地，我们将第一个输入视为 `fv`，第二个输入视为 `r`，最后一个视为 `n`。这种输入方法基于这些输入变量的顺序，如下所述。

## 方法一：“位置参数”法：

输入变量的含义取决于其在输入变量（值）集合中的位置。在折现率为8%的情况下，两年后100美元的现值是多少？根据`pv_f()`的结构，输入顺序为：1) 未来值，2) 有效期间（折现）利率，3) 期数。

```r
> pv_f(100,0.08,2)
[1] 96.11688
```

如果我们按以下顺序输入`pv_f(2,100,0.08)`，那么第一个输入值2将成为未来值，利率为10000%（对应值100），期数为0.08。结果将是1.38美元，而非96.12美元。因此，使用方法一时，我们必须注意输入变量的顺序。

```r
> pv_f(2,100,0.08)
[1] 1.382561
> 2/(1+100)^0.08 # 手动计算该值
[1] 1.382561
```

## 方法二：“关键字法”：在每个输入值前指定一个关键字，例如`fv=100`。

```r
> pv_f(fv=100,n=1,r=0.08)
[1] 92.5926
```

这种“关键字法”的优点在于，输入变量的顺序不再重要。当多位程序员共同参与一个项目时，此方法尤其有益；他们无需记住每个函数的顺序，只需知道具有正确变量名的输入变量数量即可。以下三种输入值的方式将得到相同的结果。

```r
> pv_f(fv=100,n=2,r=0.1)
[1] 82.64463
> pv_f(n=2,fv=100,r=0.1)
[1] 82.64463
> pv_f(r=0.1,fv=100,n=2)
[1] 82.64463
```

## 方法三：“混合方法”

关于前两种方法的讨论知识应该已经足够；因此，学生和读者可以跳过方法三。为完整起见，我们在此介绍。方法三遵循以下步骤或规则。

规则1：精确匹配：从输入变量中匹配与函数指定的关键字完全相同的关键字。
规则2：部分匹配：在规则1之后，进行部分关键字匹配。
规则3：位置匹配：在规则1和规则2之后，剩余部分将根据每个输入变量的位置进行匹配。

假设我们有一个如下形式的函数。

```r
my_f<-function(x,y,aa,aabb){
    cat("x=",x,"\n")
}
```

对于案例1，我们得到以下结果。

```r
# 案例1
> my_f(aa=1,2,3,4) # 基于规则1：aa=1
    # 基于规则3：x=2, y=3, aabb=4
```

以下是案例2。

```r
> # 案例2
> my_f(aabb=1,a=2,3,4)  # 基于规则1：aabb=1
    # 规则2：aa=2
    # 规则3：x=3, y=4
```

我们可以使用以下代码来验证结果。

```r
# 使用此函数进行验证
function(x,y,aa,aabb) {
    cat("x=",x,"\n")
    cat("y=",y,"\n")
    cat("aa=",aa,"\n")
    cat("aabb=",aabb,"\n")
}
```

## 2.4 输入的默认值

当未指定默认值时，调用`pv_f`函数而不提供任何输入值将导致错误消息。

```r
> pv_f<-function(fv,r,n) fv*(1+r)^(-n)
> pv_f()
Error in fv * (1 + r)^(-n) : 'fv' is missing
```

另一方面，我们可以为部分或全部输入参数设置默认值。

```r
> pv_f<-function(fv=100,r=0.05,n=1) fv*(1+r)^(-n)
```

下面，我们展示如何调用此函数。

```r
> pv_f()       # 使用所有默认值
[1] 95.2381
> pv_f(fv=150) # 使用两个默认值
[1] 142.8571
```

为各种输入变量设置默认值的优点之一是减少上述错误消息的出现。缺点是用户，甚至程序员自己，可能不知道他们正在使用什么样的默认输入值。一个解决方案是，在调用函数时未输入任何值（即使用默认输入值）时，生成提醒或警告消息。在*第7章：使用R进行循环和条件判断*中，我们将展示如何使用`if()`条件来实现此目标。

## 2.5 无输入的函数

有时，用户可能希望创建一个没有任何输入变量的函数。例如，我们只想在控制台打印`Hello`。

```r
> hello<-function() print("Hello!")
> hello()
[1] "Hello!"
>
```

这是另一个例子。我们知道`q()`函数可用于退出R。那么`exit()`呢？

```r
> exit()
Error in exit() : could not find function "exit"
```

错误消息表明我们没有名为`exit()`的函数，因此我们设计了一个等同于内置`q()`函数的函数。

```r
exit<-function()q()
```

在本书后面，我们将展示如何创建一个没有任何输入的主程序。运行此程序时，10个子程序将按顺序运行。此类函数的结构如下所示。

```r
run10subPrograms<-function(){
runStep1()    # 注释1
runStep2()    # 注释2
runStep3()    # 等等
......
runStep9()
runStep10()
}
```

## 2.6 输入变量中的向量

对于一个计算永续年金现值的程序，我们有两个输入：恒定现金流和折现率。相关公式如下。

pv(perpetuity)=c/R

通常，我们为恒定现金流输入一个值（例如100），为折现率输入一个值（例如0.05）。换句话说，两个输入都是标量。标量只有一个值，而向量有一组值，例如一列或一行。在函数的多个输入变量中，其中一个可以是向量，如下所示。

```r
pv_perpetuity<-function(c,r)c/r
r<-c(0.01,0.02,0.04,0.05)    # 4个折现率
pv_perpetuity(c=10,r=r)
[1] 1000  500  250  200    # 4个现值
```

上述示例展示了在4个折现率下，10美元恒定现金流的4个现值。以下是另一个计算具有3个增长率的增长型永续年金现值的示例。

```r
> pv_growing_perpetuity<-function(c,r,g)c/(r-g)
> g<-c(0.01,0.05,0.08)    # 三个增长率
> r<-0.1
> c<-100
> pv_growing_perpetuity(c,r,g)
[1] 1111.111 2000.000 5000.000
```

如果对于一组输入变量，我们输入两个向量而不是一个会怎样？你可以尝试一下。

## 2.7 多行函数

上述单行函数是最简单的。另一方面，在许多情况下，学生和读者必须编写多行函数。为了向初学者清楚地解释这个主题，我们将把一个单行函数扩展为多行函数。所使用的函数是给定未来现金流、周期折现率和期数的现值函数，如下所示。

```r
> pv_f<-function(fv,r,n)fv/(1+r)^n
```

将单行函数转换为多行函数的第一步，可以添加一对花括号`{ }`来包围最后一部分（从右括号之后到代码末尾），如下所示。

```r
> pv_f<-function(fv,r,n) {fv/(1+r)^n }
```

到目前为止，上述两行之间没有实质性变化。由于空格在R中不起作用，上述一行可以重新组织成以下格式。

```r
pv_f<-function(fv,r,n) {
    fv/(1+r)^n
}
```

现在，我们有三行而不是一行。以下代码是错误的，因为函数`fv/(1+r)^n`位于错误的位置。它应该放在左花括号`{`之后，而不是之前。

```r
pv_f<-function(fv,r,n)fv/(1+r)^n{

}
```

上述错误格式在新学习者中经常出现。同样，对于多行函数，使用一对花括号`{`和`}`来包围这些行。接下来，我们定义一个名为PVIF（现值利息因子）的新变量，如下所示。

```r
pv_f<-function(fv,r,n) {
    PVIF<-(1+r)^n
    fv/PVIF
}
```

通常，多行函数具有以下通用格式。

```r
my_function<-function(x,y,z){
    # 第1行
    # 第2行
    # 第3行
    # 更多
}
```

## 2.8 为函数添加注释/帮助

为了使我们的函数具有自解释性，一个好的策略包含两个部分：有意义的名称和良好的解释。在第1章中，我们解释了为什么有意义的名称很重要。良好的解释/注释可以包括程序的目标、输入变量的定义，以及一两个如何应用该函数的示例。在R中，有两种添加注释的方式。井号（`#`）表示其后的任何内容都将是注释。唯一的例外是当`#`是字符串的一部分时，例如`x<-"the # of observations is 100"`。对于多行注释，应用多个井号很麻烦，因为我们必须在每个注释行前添加一个。在这些情况下，使用一对双引号`"`和`"`来包围所有这些注释行。顺便说一句，R软件在编译和运行程序时会忽略注释。下面，我们以前一节讨论的函数为例。

```r
pv_f<-function(fv,r,n) {
"目标：估计给定未来值的现值
fv : 未来值
r : 利率
n : 期数
公式： pv  fv
          -------
          (1+r)^n
示例 1> pv_f(100,0.06,1)
[1] 94.33962
示例 2> pv_f(r=0.06,fv=100,n=1)
[1] 94.33962
> pv_f(n=1,fv=100,r=0.06)
[1] 94.33962
示例 3> r<-c(0.01,0.02,0.04,0.05)
> pv_f(100,r,1)
[1] 99.00990 98.03922 96.15385 95.23810
"
PVIF<-(1+r)^n
fv/PVIF
}
```

在上述代码中，我们定义了输入变量、用于估算给定未来值现值的公式，以及三个示例。通过这三个示例，读者/用户将学习到不同的输入值方式。添加这些注释的好处在于，在输入函数名（本例中为 `pv_f`）后，我们就能看到它们。因此，潜在用户能更好地理解这个非标准函数，如下所示。

```
> pv_f
function(fv,r,n) {
    "Objective: estimate the present value of a given future value
        fv : future value
        r  : interest rate
        n  : the number of periods
                    fv
        formula: pv  ------
                   (1+r)^n
    Example 1> pv_f(100,0.06,1)
        [1] 94.33962

    Example 2> pv_f(r=0.06,fv=100,n=1)
        [1] 94.33962
        > pv_f(n=1,fv=100,r=0.06)
        [1] 94.33962

    Example 3> r<-c(0.01,0.02,0.04,0.05)
        > pv_f(100,r,1)
        [1] 99.00990 98.03922 96.15385 95.23810
    "
    PVIF<-(1+r)^n
    fv/PVIF
}
```

因此，通过有意义的命名和良好的解释，我们的函数将具有自解释性。

## 2.9 为我们的函数添加 return()

对于许多简单函数，返回值很容易识别。然而，使用 `return()` 来明确哪个值将作为结果返回是一个好主意，如下所示。

```
pv_f<-function(fv,r,n) {
    PVIF<-(1+r)^n   # PVIF: present value
                    # interest factor
    pv<-fv/PVIF
    return(pv)
}
```

在上面的函数中，我们定义了两个新变量：PVIF（现值利息因子）和 `pv`（现值）。通过使用 `return()` 函数，我们确切地知道哪个值（本例中为 `pv`）被返回。此外，使用 `return()` 也可以避免一些奇怪的结果。下面是一个例子。

```
pv_f<-function(fv,r,n) {
    PVIF<-(1+r)^n  # PVIF: present value
                   # interest factor
    pv<-fv/PVIF
}
```

看起来没有错误。然而，当调用该函数时，它不返回任何内容，如下所示。

```
> pv_f(10,0.1,1)
>
```

在将 `pv` 添加为最后一行后，我们将获得正确的输出。

```
pv_f<-function(fv,r,n) {
    PVIF<-(1+r)^n  # PVIF: present value
                   # interest factor
    pv<-fv/PFIF
    pv
}
```

显然，`return(pv)` 比仅仅 `pv` 要好得多。包含 `return()` 函数的行通常位于最后一行，即最后一个右花括号 `}` 之前。原因是 `return()` 之后的任何内容都将被忽略。在下面的代码中，最后三个 `cat()` 语句将被忽略。

```
add3values<-function(a,b,c) {
    d<-a+b+c
    return(d)
    cat('input a is ',a,'\n')
    cat('input b is ',b,'\n')
    cat('input c is ',c,'\n')
}
```

由于 `return()` 行之后的任何内容都会被软件忽略，我们可以将 `return()` 函数放置在程序的不同位置以进行调试。下面我们复制上述代码。

```
pv_f<-function(fv,r,n) {
    PVIF<-(1+r)^n  # PVIF: present value
                   # interest factor
    pv<-fv/PVIF
}
```

对于上述代码，我们有以下两种方式来获取输出。

```
> print(pv_f(100,0.1,1))
 [1] 90.90909
> a<-pv_f(100,0.1,1)
> a
 [1] 90.90909
```

## 2.10 局部变量与全局变量

函数内的任何变量都是局部变量。换句话说，它只在函数内部取值。在下面的代码中，我们在函数内部生成了两个名为 `PVIF` 和 `pv` 的变量。

```
pv_f<-function(fv,r,n) {
    PVIF<-(1+r)^n  # PVIF: present value
                   # interest factor
    pv<-fv/PVIF
    return(pv)
}
> pv_f(100,0.1,2)
 [1] 82.64463
```

在我们完成调用或执行函数后，`PVIF` 和 `pv` 都会消失，即未被定义或赋值。如果我们尝试获取它们的值，我们将看到两条错误消息，如下所示。

```
> PVIF
Error: object 'PVIF' not found
> pv
Error: object 'pv' not found
```

偶尔，我们有兴趣生成一个全局变量，它在调用函数后仍然可用。在这种情况下，我们使用 `<<-` 赋值，如下所示。

```
pv_f<-function(fv,r,n) {
    PVIF<-(1+r)^n  # making PVIF a global
                   # variable <<-
    pv<-fv/PVIF
    return(pv)
}
> pv_f(100,0.1,2)
 [1] 82.64463
> PVIF
[1] 1.21
```

在上述情况下，全局变量 `PVIF` 没有特定意义，因为它依赖于 `r`（利率或贴现率）和 `n`（期数）；这里纯粹用作说明。在本书后面，我们将展示许多这样的案例。

## 2.11 缩进增强可读性

以下两个程序本质上是相同的，只是缩进不同。显然，第一个更容易阅读。

```
pv_perpetuity_due<-function(c,r){
"Objective: estimate the present value
    of a perpetuity due
    c: cash flow
    r: effective period discount rate
    note that the first cash
    flow happens today
    e.g.,
    > pv_perpetuity(10,0.08)
    [1] 135
";return(c/r*(1+r))
}
```

下面的第二个程序具有相同的代码。

```
pv_perpetuity_due<-function(c,r){
" Objective: estimate the present value
    of a perpetuity due
c: cash flow
r: effective period discount rate
note that the first cash flow happens today
e.g.,
> pv_perpetuity(10,0.08)
[1] 135
"
return(c/r*(1+r))
}
```

对于像上面示例这样的简单函数，良好缩进的效果不太明显。然而，对于复杂的程序，例如包含多个循环和块的程序，适当的缩进将变得更加重要。

## 2.12 编辑程序的几种方法

要编辑 R 程序，下表显示了几种方法及其相关特性。

表 2.1 可用于编辑 R 程序的方法

| # | 方法 | 一些特性 |
|---|---|---|
| 1 | 记事本 | 易于打开 |
| 2 | R 编辑器 | 随 R 控制台附带 |
| 3 | RStudio | 彩色显示，打字错误机会少，有帮助功能等 |
| 4 | Word | 方便（不推荐） |
| 5 | TextEdit | Mac 编辑器 |

在下一节中，我们将简要讨论这些方法中的每一种。

## 2.13 使用记事本作为文本编辑器

有几种方法可以启动记事本。

```
# 方法 1：[点击] "开始" -> [点击] notepad
# 方法 2：[点击] "开始" -> 输入 "notepad"
```

另一种让我们的生活稍微轻松一点的方法是将记事本放在桌面上。或者，我们可以使用 R 中包含的编辑器来生成新程序或修改现有程序。

```
# 对于新文件，"文件" --> "新建脚本"
# 要编辑，点击 "文件" --> "打开脚本"
```

相关图片如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_75_0.png)

此外，学生/用户可以使用写字板、MS Word 或其他文字处理器来编写或编辑程序。然而，不推荐这些方法；我们需要记住在保存程序时应用文本格式。当将程序保存为 Word docx 文件时，我们无法使用 `source()` 函数来运行它；对于 PDF 文件也是如此。

| 写字板 | MS Word |
| :--- | :--- |
| 文件名：test.R | 文件名：test.R.docx |
| 保存类型：Rich Text Format (RTF) | 保存类型：Word Document (*.docx) |
| Rich Text Format (RTF) | Web Page (*.htm; *.html) |
| Text Document | Web Page, Filtered (*.htm; *.html) |
| Text Document - MS-DOS Format | Rich Text Format (*.rtf) |
| Unicode Text Document | Plain Text (*.txt) |

对于有经验的学习者或程序员，他们可能更喜欢使用 RStudio。一些相关优势包括：1) 多个可用面板的便利性，2) 彩色文本减少了潜在的拼写错误，以及 3) 程序员能够执行长程序的几行代码（用于调试目的）。

## 2.14 程序的扩展名并不关键

编写 R 程序时，其扩展名并不重要。例如，我们可以将其命名为 `test.txt`、`test.R` 或者干脆不加扩展名，即完全忽略扩展名。`.txt` 扩展名的优点是，当点击它时，计算机会自动启动记事本来打开程序。类似地，如果我们打算使用 R 编辑器打开我们的程序，采用 `.R` 扩展名是个好主意。使用 `.R` 作为扩展名的优点是将我们的程序与其他文件（例如扩展名为 `.txt` 或 `.dat` 的输入、输出或数据文件）区分开来。

即使我们的 R 程序的扩展名在功能或执行方面并不关键，但拥有适当的扩展名（即我们的 R 程序使用 `.R`）是一个好习惯。对于本书后面讨论的 Python 程序也是如此；我们应该使用 `.py` 作为 Python 程序的正确扩展名。

## 2.15 Windows 和 Mac 用户的路径

对于 Windows 用户，他们可以点击“此电脑”来找到所有“起始”路径。下面显示了一个示例。

## 2.16 如何运行R程序

假设我们的程序包含以下7行代码和三个函数。

```
pv<-50
fv<-100
r<-0.02
n<-3
pv_f<-function(fv,r,n)fv/(1+r)^n
fv_f<-function(pv,r,n) pv*(1+r)^n
pv_perpetuity<-function(c,r)c/r
```

**方法一：“复制粘贴”**
首先，我们可以使用记事本生成这7行代码。然后，将它们复制并粘贴到R控制台中。细心的读者会发现，这个过程等同于在R控制台上直接输入这三行代码。对于简短的程序，这种方法非常方便。此方法也可用于调试R程序，因为我们可以轻松地只复制粘贴几行代码，而不是运行整个程序。使用记事本的另一个额外优势是，讲师可以轻松更改字体。因此，学生在进行课堂练习时能更清晰地看到这些程序。

**方法二：使用source()函数**
假设我们已经使用编辑器（如记事本）生成了上述七行代码，并将其保存在`c:/temp/test.R`。然后，我们可以使用`source()`函数来运行程序，如下所示。

```
> source("c:/temp/test.R")
```

如果我们不知道上述保存程序的确切位置，可以使用`file.choose()`函数来查找它，如下所示。

```
> infile<-file.choose()  # 选择你的文件
> source(infile)
```

为了检查所有三个函数以及其他变量是否确实可用，我们使用`ls()`函数。

```
> ls()
[1] "fv_f" "pv_f" "pv_perpetuity" "r", "pv"
"fv" "n"
```

使用`source()`的第二种方法是点击R菜单栏上的“File”，然后选择“Source R codes...”，并定位到程序文件。下面，我们生成以下多行程序并将其保存到名为`c:/temp/test02.R`的文件中。

```
pv_f<-function(fv,r,n) {
"
Objective: estimate present value
  fv : future value
  r  : discount rate
  n  : number of periods
  e.g.,
  > pv_f(100,0.1,1)
  [1] 90.90909

";return(fv*(1+r)^(-n))}
```

以下是调用预先编写的R程序的一般步骤。

```
# 运行R程序的2个步骤
# "file"->"change dir"->[选择你的
#                     工作目录]
# "file"->"Source R code"->[选择你的
#                     R程序]
```

如果我们不想更改工作目录，只需在代码中包含路径即可，即使用绝对路径法。

```
> source("c:/temp/w1_03.R")
    # 运行R程序的第2种方法
> source("c:\temp\w1_03.R")
    # 运行R程序的第3种方法
```

要在使用`source()`函数时查看每一步，我们添加`"echo=T"`。

```
> source("c/temp/w1_03.R", echo=T)
    # echo=T: 打印每一步
```

## 方法三：使用Rstudio

要使用Rstudio编辑和运行我们的程序，点击“File”，然后“Open File”来加载我们的程序。要运行已加载的程序，我们选择该程序，点击菜单栏上的“Code”，然后选择所需的操作，如下所示。

学生/读者也可以使用快捷键。例如，我们可以使用`Ctrl+Alt+R`来运行整个程序。

## 2.17 目录与工作目录

为一个特定项目创建一个目录来包含所有数据、程序和其他相关材料总是一个好主意。要创建一个目录，我们可以使用`dir.create()`函数。要检查一个目录是否存在，我们使用`dir.exists()`函数，如下所示。

```
> file.exists("c://temp/tt")
[1] FALSE # FALSE表示没有此目录
> file.create("c://temp/tt") # 创建一个目录
[1] TRUE
> file.exists("c://temp/tt") # 检查它
[1] TRUE # TRUE确认它存在
```

要获取当前工作目录，我们使用`getwd()`函数。

```
> getwd()
[1] "C:/Users/pyan/Documents"
```

启动R后，通常我们希望R的工作目录与特定目录关联。有两种方法设置我们的工作目录。
方法一：使用`setwd()`函数。

```
> setwd("c:/temp/") # 更改工作目录
> getwd() # 检查它
[1] "c:/temp/"
```

方法二：点击菜单栏上的“File”。

```
> #[点击] "File" --> "Change dir . . ."
```

## 2.18 列出目录下的文件，dir()

`dir()`函数用于列出当前工作目录下的所有程序、数据集和其他文件。

```
> dir() # 显示当前工作目录中的所有程序
```

有时，我们只想挑选几个文件。在这些情况下，我们通过使用`pattern='my_pattern'`来指定一个模式。

```
> dir(pattern="ratio") # 列出名称中包含"ratio"的文件
```

要检查另一个目录下的文件，我们添加`"path="`。这同样被称为绝对路径法。

```
> dir(path="c:/temp/",pattern='.R')
```

## 2.19 dir()与ls()的比较

学生和读者不应混淆`dir()`和`ls()`。前者`dir()`列出当前工作目录下的文件（或使用绝对路径法时列出其他目录下的文件），而`ls()`函数列出当前工作空间（内存）中的所有对象。

```
> ls() # 列出所有对象
```

R对象包括变量、列表、数据框、向量、矩阵、数组和函数。现在，学生/读者不清楚列表、数据框、矩阵或数组的含义也没关系。我们将在后面的章节中讨论这些。

```
> ls(pattern='test') # 显示包含'test'的对象
```

另一种显示所有对象的方法是使用`objects()`函数。

```
> objects() # 显示所有对象的第二种方法
```

`rm()`函数可用于从内存中移除不必要的变量和函数（对象）。

```
> rm(x) # 仅移除x
> rm(x,y) # 同时移除x和y
```

有几种方法可以移除所有对象。命令`rm(list=ls())`会移除函数和变量，但以点开头的（即“不可见的”）函数和变量除外。

```
# rm(list=ls())
```

如果我们打算移除所有对象，包括隐藏的对象，我们添加`all=TRUE`，如下所示。

```
# rm(list=ls((all=TRUE)))# 移除所有对象
#                          （方法1）
# 下面是方法2
# [点击] "Misc" --> "Remove all objects"
```

另一方面，如果我们要从工作目录中删除一个文件，必须手动删除它或从R提示符发出以下命令。

```
> file.remove('test.R') # 相对路径法
> file.remove('c:/temp/test2.R') # 绝对路径法
```

## 2.20 将函数分组

假设我们围绕一个主题有许多小程序或函数。有时，将它们放入一个程序（即一个文件）中是个好主意。然后，我们可以发出一行R代码来“激活”这些函数。然而，这里有几个问题。首先，每个单独的程序都应该是无错误的。否则，同时调试多个程序会非常耗时。其次，每个程序都应该是自注释的。第三，这些程序需要按逻辑顺序排列。最后，添加一个漂亮的标题可以解释我们这一组程序的目的。

## 2.21 将R用作金融计算器

本节是可选的。假设你至少修过一门金融课程，如公司金融。到本章为止，你已经具备了足够的知识和技能，可以在R中编写一个金融计算器，其中包含公司金融或投资中最重要的函数。让我们看一个用C++编写的此类计算器。首先，在http://datayy.com/exe/fincal.exe下载它。下载后，我们可以通过点击它来运行它。不幸的是，这个`fincal.exe`仅适用于Windows。

## 使用 R 编写简单函数

例如，在输入 1（选项 #1）、100、0.08 和 4（分别代表终值、折现率和期数）之后，我们将看到以下结果。

我们可以将所有用 R 编写的金融函数放入一个简单的程序中，并将其命名为 fin_101.R。然后，我们通过使用 `source("path/fin_101.R")` 来激活它，其中 "path" 是你的具体路径，例如 c:/temp。学生和读者也可以按照以下步骤生成自己的函数并运行程序。

表 2.2 运行 fin_101.R 的步骤

| 步骤 | 描述 |
| :--- | :--- |
| 1 | 将所有程序（函数）放入一个文本文件中，例如，将其命名为 fin_101.txt，并将文件保存到特定位置，例如 c:\test_R\fin_101.R。 |
| 2 | 启动 R |
| 3 | [在 R 中点击] 文件 -> 更改工作目录 -> c:\test_R\ |
| 4 | [点击] 文件 -> 运行 R 脚本 ... -> fin_101.R |

现在你就可以调用 fin_101.R 中包含的函数，并将 R 用作金融计算器了。记得使用 `ls()` 函数列出所有函数，并输入 `pv_f` 来查看其用法。对于步骤 4，等效的命令是：

```
> source('fin_101.R')
```

如果你不想更改工作目录，可以通过执行以下命令将步骤 3 和 4 合并。

```
> source("c:/test_R/fin_101.R")
# 或
> source('c:\test_R\fin_101.R')
```

## 2.22 文件相关函数

要查找以单词 file 开头的函数，我们可以使用 `^file` 和 `apropos()` 函数，如下所示，其中 `^` 表示名称的前缀。

```
> apropos("^file.")
[1] "file.access"    "file.append"    "file.choose"
[4] "file.copy"      "file.create"    "file.edit"
[7] "file.exists"    "file.info"      "file.link"
[10] "file.mode"     "file.mtime"     "file.path"
[13] "file.remove"   "file.rename"    "file.show"
[16] "file.size"     "file.symlink"   "file_test"
[19] "fileSnapshot"
```

假设我们下载了一个数据集并将其保存在下载目录中。我们可以使用 `file.choose()` 函数来定位它，如下所示。

```
infile<-file.choose()
```

在后面的章节中，我们将解释其他函数。

## 2.23 错误处理

假设我们不允许负利率（这意味着你不是从银行获得存款利息，而是向银行支付利息）。

```
> pv_f(fv=100,r=0.1,n=1)
[1] 90.90909
> pv_f(fv=100,r=-0.1,n=1) # 负利率
[1] 111.1111
```

在这些情况下，我们可以使用 `if()` 和 `stop()` 函数，如下所示。

```
pv_f<-function(fv,r,n){
    if(r<0)stop("r should be positive")
    pv<- fv/(1+r)^n
    return(pv)
}
```

## 2.24 不可见函数

当一个函数以点开头时，它是隐藏的。下面，`.plus2()` 是一个简单的函数，它将输入值加 2。

```
>x<-10
>.plus2<-function(x)x+2
>ls()
    [1] "x"
>ls(all=T)
    [1] ".plus2" "x"
```

## 2.25 巧妙使用 Tab 键

假设我们已经定义了几个较长的有意义的名称。根据我们之前的讨论，我们知道可以输入一个变量名来显示其值。例如，如果我们输入 `pvAnnuity`，我们将得到 100。

```
> pvAnnuity<-100
> pvPerpetuity<-200
> fvAnnuityDue=300
> pvAnnuity
    [1] 100
```

显然，输入这些长名称很容易出错。为了解决这个问题，尝试输入 `pvA`（三个字母），然后按 Tab 键，如下所示。

```
> pvA   # 现在按 Tab 键看看神奇的效果！
```

按下 Tab 键后，完整的名称 `pvAnnuity` 就会弹出。规则是，我们只需要输入足够的字母来将此变量与其他变量区分开，然后按 Tab 键。当我们输入 `source()` 命令时也是如此。假设我们有一个名为 `pv_f.R` 的程序位于 `c:/yan/teaching/rpy/` 下。

我们可以多次按 Tab 键以节省时间和精力，或者只是为了给别人留下深刻印象。

```
> source("c:/yan/te          # 现在按 Tab 键
> source("c:/yan/teaching/ # 我们会看到这个
> source("c:/yan/teaching/rp # 输入 2 个整数，按 Tab 键
> source("c:/yan/teaching/rpy/ # 看到这个
```

## 2.26 永续年金现值

永续年金有三个组成部分：
1) 相同的现金流，
2) 相同的时间间隔，
3) 永远持续。

下面，我们有两个例子。例 1：第一笔现金流发生在第一期期末。

```
          c       c       c       c       -> infinity
|---------|-------|-------|-------|       ... |
0         1       2       3               -> infinity
```

例 2：第一笔现金流发生在第三期期末。

```
                              c       c       -> infinity
|---------|-------|-------|       ... |
0         1       2       3               -> infinity
```

当第一笔现金流发生在第一期期末时，我们有以下公式：

```
PV(perpetuity)=c/(1+r)+c/(1+r)^2 + c/(1+r)^3 + ... = c/r
```

其中 c 是恒定的现金流，r 是折现率。详细的推导过程，请参见附录 A。假设 John Doe 10 年前毕业于 SUNY Geneseo 商学院。在几次愉快而精彩的聚会之后，他决定赞助未来所有的聚会午餐。再假设成本是 2,000 美元。现金流如下所示。

```
          2,000   2,000   2,000   -> infinity
|---------|-------|-------|       ... |
0         1       2       3               -> infinity
```

当折现率为 10% 且第一笔现金流发生在第一年年末时，今天的现值是多少？答案是 20,000 美元，即 c/r=2000/0.1。

## 2.27 增长型永续年金现值

（普通）永续年金和增长型永续年金之间的唯一区别在于，增长型永续年金的现金流享有恒定的增长率 (g)。假设第一笔现金流是 c，发生在第一期期末。时间线如下所示。

```
          c       c(1+g)  c(1+g)^2 c(1+g)^3 ...  -> infinity
|---------|-------|-------|-------|       ... |
0         1       2       3       4       ... -> infinity
```

当第一笔现金流发生在第一期期末时，我们有以下公式。

```
PV(growing perpetuity)=c/(1+r) + c(1+g)/(1+g)² + c(1+r)²/(1+r)³ + ...
=c/(r-g)
```

显然，当增长率为零时，普通永续年金是增长型永续年金的一个特例。沿用上一节讨论的案例（关于 John Doe 赞助未来所有聚会午餐）。如果我们考虑通货膨胀的影响，2,000 美元可能不足以支付 10 年后的费用。假设预期的年通货膨胀率为 3.5%，第一年的成本为 2,000 美元。在考虑了通货膨胀（3.5%）的影响后，第二年的成本将是 2070，即 2000*(1+0.035)。John Doe 今天应该捐赠多少？现金流是 2,000 美元，年折现率为 10%，恒定增长率（通货膨胀率）为 3.5%。因此，我们得到以下结果。

```
pv=2000/(0.1-0.035)=30769.23
```

## 2.28 年金现值

年金的定义类似于永续年金。它有三个组成部分：

1) 相同的现金流，
2) 相同的时间间隔，
3) 持续 n 期。

下面，我们有两个例子。例 1：第一笔现金流发生在第一期期末。

```
        c           c           c
|---------|---------|---------|
0         1         2         3
```

例 2：第一笔现金流发生在第三期期末。

```
                c           c           c
|---------|---------|---------|    ...    |
0         1         2         3           n
```

当第一笔现金流发生在第一期期末时，我们有以下公式

```
pv(annuity)=c/(1+r) + c/(1+r)²+...+c/(1+r)ⁿ=c/r*(1-1/(1+r)ⁿ)
```

当折现率为 10% 且第一笔现金流发生在第一年年末时，答案是 851.36 美元，即 100/0.1*(1-1/(1+0.1)^20)。

## 2.29 年金终值

当第一笔现金流发生在第一期期末时，我们有以下公式。

FV(annuity)=c(1+r)^{n-1}+c(1+r)^{n-2}+...+ c=c/r[(1+r)^n-1]

其中 c 是恒定的现金流，r 是折现率，n 是期数。例如，假设我们每年年末存入 100 美元，持续 20 年。20 年后的终值是多少？假设折现率为 10%，第一笔现金流发生在第一年年末。答案是 5727.5 美元，即 100/0.1*((1+0.1)^20-1)。另一方面，我们可以应用以下公式。

FV(annuity) = PV(annuity)*(1+r)^n

回想一下，现值是 851.36 美元，所以 851.36*(1+0.1)^20 得到 5727.524。

## 2.30 总结

在本章中，我们首先讨论了如何编写最简单的单行 R 函数。然后，我们解释了如何将一个简单的单行函数扩展为多行函数。通过添加注释，可以使我们的函数更具可读性。换句话说，对于一个特定的函数，我们提到了该函数的用法、输入变量的定义以及它们是否有默认值，外加几个例子。由于这些额外的注释，我们的函数变得不言自明。

在下一章，*第 3 章：开源数据*，我们将讨论许多与商业教育相关的开源数据，例如 SEC 文件、SEC 财务报表数据集、人口普查数据（2010）、MCDC（密苏里人口普查数据中心）数据平台、Professor's French Data Library 和 FRED（联邦储备经济数据）平台。

## 参考文献

数学公式，https://www.andlearning.org/math-formula/
Sanchez, Gaston, 格式化文本和数字，https://www.gastonsanchez.com/r4strings/formatting.html

## 附录A：永续年金现值公式 PV(perpetuity) 的推导

根据永续年金现值的定义，我们有以下等式。等式右侧特意留出了一些空格。

PV = c/(1+r) + c/(1+r)² + c/(1+r)³ + ... (1)

将等式 (1) 两边同时乘以 (1+r)，如下所示。

PV*(1+r) = c + c/(1+r) + c/(1+r)² + c/(1+r)³ + ... (2)

当我们将等式 (1) 减去等式 (2) 时，得到以下结果。

PV(1+r) – PV = c

整理各项后，我们得到以下公式。

PV = c/r

## 附录B：对于第1周，请运行以下R代码。

```
>source('http://datayyy.com/rpy/week1.txt')
```

```
*------------------------------------------------------------*
* Programming for Data Analytics          2022 by Yan         *
*------------------------------------------------------------*
* .c1  R installation,basics, value assignment                *
* .c2  Writing simple R functions                             *
*------------------------------------------------------------*
* >.c1     # go to chapter 1 (a dot in front of c1)           *
* >.uu     # go to the utility menu                           *
* >.rpy    # back to this main menu                           *
*------------------------------------------------------------*
```

## 附录C：通过输入 .c2 查找第2章的内容。

```
> .c2
function(i){
" i  Chapter 2: Writing a function in R
 -  ---------------------------------------
 1  The simplest function
 2  Area of a rectangular: s= w * h, Area of a circle
 3  Save to OneDrive
 4  volume of a ball
 5  Body Mass Index (BMI)
 6  PV function for one given future flow
 7  Three ways to input values
 8  Two ways to add comments
 9  Future value formulae
10  How to write an R function(s)
11  Magic use of the tab key
12  Showing/changing our working directory
13  Definition of NPV (Net Present Value) and NPV rul.
14  List files under the current working directory
15  Function with no input value
16  Default input value(s)
17  demo() function/good indentation
18  tibble format
19  Youtube
20  Links
21  Don't use the name of an existing function
22  future value of one present value

Example #1:> .c2    # get the above list
Example #2:> .c2(1) # see the first explanation
```

## 练习题

- 2.1 R函数的关键组成部分是什么？
- 2.2 输入变量的顺序重要吗？请解释。
- 2.3 解释关键字输入法。
- 2.4 如何添加注释？为什么添加注释很重要？
- 2.5 哪种输入方法更好：基于关键字还是基于顺序？
- 2.6 如何为不了解你函数的读者提供帮助？
- 2.7 如何为函数添加默认值？
- 2.8 编写一个R函数，使其输入值加倍。
- 2.9 添加默认值的优点和缺点是什么？
- 2.10 编写一个名为 `std()` 的R函数，使其与内置的R函数 `sd()` 功能相同。顺便说一下，`sd()` 函数用于估计输入变量（向量或矩阵）的标准差。
- 2.11. 解释以下函数。
  > echo<-function(x) print(x)
- 2.12 编写一个R函数来估计永续年金的现值，如下所示。
  PV(perpetuity)= c/R ,
  其中 c 是恒定现金流，R 是折现率。注意，第一笔现金流发生在第一期期末。
- 2.13 一个项目在第一年末产生5,000美元的现金流入，在第二年末产生8,000美元的现金流入。初始成本为3,000美元。第一年和第二年的适当折现率分别为10%和12%。该项目的现值是多少？
- 2.14 计算球体体积的公式如下。
  Volume(ball) = 4/3 * π*r³ (1)
  其中 π 是 3.1415926，r 是球体的半径。编写一个名为 `volumeGivenRadius` 的R函数，用于在给定半径时计算球体的体积。
- 2.15 类似于2.14，现在假设给定的是直径而不是半径的值。
- 2.16 编写一个R函数来估计以下求和。
  S=a₁+a₁q+a₁q² + ... + a₁qⁿ+a₁qⁿ⁺¹+...
  S=a₁/(1-q) q<1
- 2.17 立方体的体积由以下公式给出。
  V(cube)=S³ (2)
  编写相关的R函数。
- 2.18 修改与2.16相关的代码，以禁止 q>=1 的情况。
- 2.19 编写一个R程序来计算增长型永续年金的现值。公式如下。
  PV(growing perpetuity)=c1/(R-g),
  其中 c1 是从今天起一个周期后发生的第一笔现金流，R 是折现率，g 是恒定增长率。
- 2.20 修改上述程序以计算增长型期初永续年金的现值。公式如下。
  PV(growing perpetuity due)=c1/(R-g)*(1+R)
- 2.21 如果一家公司的每股收益在七年内从1美元增长到2美元，年增长率是多少？
- 2.22 编写一个R函数来计算BMI（身体质量指数），其定义为体重（公斤）除以身高（米）的平方。
  BMI=W/H²=kg/m²
  有两种输入类型：1) 直接输入公斤和米，以及 2) 输入英尺（或英寸）和磅。
- 2.23 在本章中，我们展示了用于估计年金现值的函数R代码，如下所示。
  pv(annuity)=c/R*(1-1/(1+R)^n) (3)
  其中 pv 是年金的现值，c 是重复现金流，R 是周期利率，n 是期数。注意，第一笔现金流发生在第一期期末；单行R代码如下所示。

  ```
  > pv_annuity<-function(c,r,n)1/r*(1-1/((1+r)^n))
  ```

  显然，这行代码不够清晰。编写一个多行程序使上述函数更清晰。此外，添加注释以帮助读者顺利使用该函数。
- 2.24 年金定义为在n个时期内以相同间隔发生的相同现金流。假设第一期期末的现金流为 c。如果现金流保持恒定的增长率，则称为具有恒定增长率的增长型年金。其相关函数如下所示。
  pv(growing annuity)=c/(R-g)(1-1/(1+R)^n) (4)
  其中 pv 是增长型年金的现值，c 是第一期期末发生的第一笔现金流，R 是周期利率，n 是期数。编写一个函数来计算给定增长型年金的现值。
- 2.25 假设我们有一个函数的三个输入变量。从本章我们知道一个输入变量可以是一个向量。我们是否可能有两个向量作为输入？请使用本章学过的一个函数来证明你的结论。
- 2.26 [可选问题] 输入以下命令后，符号 `^` 代表名称的前缀。

  ```
  > apropos("^file.")
  ```

  输出如下。选择两个函数，例如 `file.exists()` 和 `file.rename()`，并展示如何使用它们。

  ```
  > apropos("^file")
  [1] "file"          "file.access"   "file.append"   "file.choose"   "file.copy"
  [6] "file.create"   "file.edit"     "file.exists"   "file.info"     "file.link"
  [11] "file.mode"     "file.mtime"    "file.path"     "file.remove"   "file.rename"
  [16] "file.show"     "file.size"     "file.symlink"  "file_test"     "fileSnapshot"
  ```
- 2.27 从本章中，我们了解到 `pattern=ourkeyword` 可以在 `dir()` 函数中使用，以列出当前目录或指定目录下具有特定模式的程序、数据集和其他文件，如下所示。

  ```
  > dir(pattern="ratio")
  ```

  如果我们不小心输入了以下代码，也会得到相同的结果。

  ```
  > dir(patt="ratio")
  ```

  基于以上观察，这是否意味着 "patt" 是关键字 `pattern` 的快捷方式？

## 第3章

## 开源数据

### 引言

在本章中，我们将讨论许多开放和免费的数据来源，用于金融、经济学、会计和商业领域的教学甚至研究。开源数据有时也称为开放数据。这里的开放数据指的是公开可用且成本极低或免费的数据。对于教学目的，这类数据绰绰有余。以下是三个例子。对于财务报表分析，目前的方法是讲师先解释基本概念，然后向学生展示如何下载一家公司最近几年的资产负债表和利润表，并进行一些分析，例如比率分析。然而，据我们所知，没有教授向学生展示如何对2020年向美国证券交易委员会（SEC）提交财务报表的所有上市公司进行比率分析。完成本章后，读者应该知道在哪里可以找到此类数据。完成本章及其他相关章节后，读者将能够进行此类分析。第二个例子是关于2010年人口普查数据。我们能否下载所有50个州加上华盛顿特区的所有SF1（2010年摘要文件1）文件？在本章中，我们将展示如何做到这一点。纽约证券交易所（NYSE）的样本TAQ（交易和报价）高频交易数据将是我们的第三个例子。我们将涵盖以下主题：

- 为什么开放数据很重要？
- 本书/课程使用的有用数据来源列表
- SEC文件和UCI机器学习库简介
- Yahoo!Finance和Google finance简介
- 人口普查数据和French教授的数据库简介
- 高频数据：纽约证券交易所（NYSE）样本数据和TORQ（交易、订单、报告和报价）数据库简介

## 3.1 开放数据的来源

在互联网时代，我们不断被海量数据所淹没。因此，商学院的教师应关注相对较大的数据集，并教授学生如何下载和处理这类数据。目前，很少有学校提供此类培训。例如，很少有金融专业的学生知道如何估算2014年财富500强股票的β系数、夏普比率以及其他各种指标。会计专业的学生能否计算2020年所有提交年度财务报表的美国上市公司的资产回报率（ROA）？商学院的学生能否获取2021年所有上市公司的邮寄地址？

如果我们不利用公开可用的财务数据进行教学、研究和/或投资，那将是一种遗憾。本章将重点介绍如何获取此类数据。例如，雅虎财经提供了丰富的信息，如历史交易价格、当前价格、债券数据和期权数据。这些公开数据可用于估算β（市场风险）、波动率（总风险）、夏普比率、詹森阿尔法、特雷诺比率、流动性以及交易成本，并可进行财务报表分析（比率分析）和业绩评估。下表列出了一些公共数据源。

表3.1：开放数据源列表
| 名称 | 网页 | 数据类型 |
|---|---|---|
| UCI ML | https://archive.ics.uci.edu/ml/index.php | 各类数据集 |
| SEC filing | http://www.sec.gov/edgar.shtml | 资产负债表、利润表 |
| SEC quarterly index | https://www.sec.gov/Archives/edgar/full-index/ | 季度索引文件 |
| Financial Statements | https://www.sec.gov/dera/data/financial-statement-data-sets.html | SEC提供的财务报表数据 |
| Prof. French Data Library | http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html | Fama-French因子等 |
| Marketwatch | http://www.marketwatch.com | 财务报表 |
| Yahoo Finance | http://finance.yahoo.com | 当前/历史定价数据 |
| Google Finance | http://www.google.com/finance | 当前、历史交易价格 |
| Federal Reserve | https://www.federalreserve.gov/datadownload/Choose.aspx?rel=H15 | 利率、AAA级债券利率 |
| Census Bureau | http://www.census.gov/ http://www.census.gov/compendia/stat_ab/hist_stats.html | 人口普查数据 |
| Dept. Treasury | http://www.treas.gov | 美国国债收益率 |
| FINRA* | http://cxa.marketwatch.com/finra/BondCenter/Default.aspx | 债券价格和收益率 |
| Bureau of Labor Statistics | http://www.bls.gov/ http://download.bls.gov/ | 通胀、就业等 |
| BEA (Bureau of Economic Analysis) | http://www.bea.gov/ | GDP等 |
| Bureau of Eco Research | http://www.nber.org/ | 商业周期、重要统计数据 |
| NYSE Sample TAQ | ftp://ftp.nyxdata.com/ | 报价、交易价格、NBBO |
| Quandl | http://quandl.com | 多种数据集 |
| Pew Research Center | https://www.pewresearch.org/download-datasets/ | 美国政治与政策 |
| MCDC | https://mcdc.missouri.edu/data/sf12010/Datasets.html | 人口普查数据 |

*请注意，FINRA（金融业监管局）是美国所有从事证券业务的公司的最大独立监管机构。

## 3.2 雅虎财经简介

处理相对较大的数据集（如500只股票）时，从特定网站手动下载数据并不可行。然而，通过使用某些网站，我们可以了解其基本数据结构。下载一个小数据集后，我们可以启动一个良好的项目，在解决所有问题后，我们寻找一种获取大量数据（如2000只股票）的好方法。

雅虎财经的网站是 http://finance.yahoo.com，它提供历史市场数据、近年来的财务报表、当前报价、分析师建议、期权数据等。历史报价数据包括每日、每周、每月和定期股息；而历史数据包括开盘价、最高价、最低价、交易量、收盘价（未根据拆股和股息进行调整）以及调整后的收盘价。历史报价通常不会早于1970年。下面，我们展示如何手动下载IBM的月度历史数据。

步骤1：访问 http://finance.yahoo.com。在搜索框中输入IBM，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_97_0.png)

步骤2：选择中间的“Historical Data”。

![](img/0652452c78b72830466692f6bfd32d0d_97_1.png)

点击“Historical Data”后，我们可以看到以下图像。

![](img/0652452c78b72830466692f6bfd32d0d_97_2.png)

对于“Time Period”，我们通常选择“Max”，然后将“Frequency”设置为Monthly。首先点击“Apply”，然后点击“Download”。前几行如下所示。

```
> x<-read.csv("c://temp/IBM.csv")
> head(x,3)
  Date       Open     High      Low    Close Adj.Close   Volume
1 1985-01-01 30.59375 34.40625 29.75000 34.09375 14.12439 130434000
2 1985-02-01 33.90625 34.56250 32.68750 33.50000 13.87841  91922000
3 1985-03-01 33.62500 34.18750 31.03125 31.75000 13.26029 102980400
```

在上面的代码中，我们假设下载的IBM月度数据保存在c:/temp/IBM.csv下。或者，我们可以使用以下代码读取类似文件。

```
>path<-"http://datayyy.com/data_csv/"
>infile<-paste(path, "ibmMonthly.csv")
>x<-read.csv(infile)
> head(x,3)
  Date       Open     High      Low     Close Adj.Close  Volume
1 1962-02-01 6.978967 7.151052 6.781389 6.845124 1.589992 6087720
2 1962-03-01 6.870618 7.087317 6.759082 6.790950 1.577623 5687625
3 1962-04-01 6.787763 6.787763 5.736138 5.787126 1.344422 13516935
>
```

## 3.3 Marketwatch简介

MarketWatch平台（https://marketwatch.com）提供了大量公开信息，如新闻、期权链、相关公司等。假设我们打算下载沃尔玛几年的资产负债表。首先，点击右上角的搜索圆圈。然后输入“WMT”，即沃尔玛的股票代码。按下回车键后，我们看到以下图像。

![](img/0652452c78b72830466692f6bfd32d0d_98_0.png)

点击上图中间的“FINANCIALS”后，我们可以访问该公司的财务报表。

| 项目 | 2017 | 2018 | 2019 | 2020 | 2021 | 5年趋势 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 销售/收入 | 485.14B | 499.91B | 514.41B | 523.96B | 559.15B | 📈 |
| 销售增长率 | - | 3.04% | 2.90% | 1.86% | 6.72% | 📈 |
| 销售成本（COGS）含折旧摊销 | 361.26B | 373.4B | 385.3B | 394.61B | 420.32B | 📈 |
| COGS增长率 | - | 3.36% | 3.19% | 2.41% | 6.52% | 📈 |
| 不含折旧摊销的COGS | 351.18B | 362.87B | 374.62B | 383.62B | 409.16B | 📈 |
| 折旧与摊销费用 | 10.08B | 10.53B | 10.68B | 10.99B | 11.15B | 📈 |
| 折旧 | 10.08B | 10.53B | 10.68B | 10.99B | 11.15B | 📈 |

## 3.4 Google Finance简介

与雅虎财经提供的平台类似，Google Finance（https://finance.google.com/finance）也提供了大量公开信息，如新闻、期权链、相关公司（适用于竞争对手和行业分析）、历史价格以及财务报表（利润表、资产负债表和现金流量表）。以下是沃尔玛的一个简单示例。

![](img/0652452c78b72830466692f6bfd32d0d_99_0.png)

## 3.5 French教授数据图书馆简介

达特茅斯大学的French教授有一个数据图书馆，其中包含每日、每周和每月的Fama-French因子以及其他有用的数据集。任何感兴趣的读者只需在谷歌上搜索“French Data Library”即可找到相关网站；他的网页位于 http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html。下载频率最高的数据是Fama-French月度三因子时间序列，如下所示。

## 3.6 美国证券交易委员会文件

根据美国法规，所有美国上市公司必须向美国证券交易委员会提交其财务报表。美国证券交易委员会使用名为EDGAR的服务来收集和存储其文件；这些文件包含大量有用信息（参见网页 http://www.sec.gov/edgar.shtml）。在熟悉了与美国证券交易委员会文件相关的基本概念后，一个好的起点是查看其季度索引文件。其网页是 https://www.sec.gov/Archives/edgar/full-index/。顶部部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_101_0.png)

起始年份是1993年。我们可以简单地下载一个季度索引文件。让我们尝试2021年第二季度，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_101_1.png)

我们也可以下载一个company.idx文件。company.idx的格式是文本文件；因此，一个更好且合适的文件名应该是company.txt。前几行如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_101_2.png)

我们可以编写一个非常简单的R函数来下载上述zip文件，如下所示。

```
>inFile<-'https://www.sec.gov/Archives/edgar/full-index/2021/QTR2/company.idx'
>outFile<-'index2021q2.txt'
>download.file(inFile,outFile)
```

在下一章中，我们将解释上述代码中的download.file()函数。在学习了R循环之后，我们可以编写两个for循环来下载从1993年到2020年的所有季度索引文件。在 https://www.sec.gov/dera/data/financial-statement-data-sets.html，学生/读者可以下载美国证券交易委员会提供的财务报表数据集。顶部部分如下所示。

# 财务报表数据集

2009年1月 - 2020年6月

![](img/0652452c78b72830466692f6bfd32d0d_102_0.png)

以下财务报表数据集提供了所有财务报表表内财务数据的数字信息。这些数据是从使用可扩展商业报告语言向委员会提交的公司财务报告的附录中提取的。与提供所有财务报表及其附注的数字和叙述性披露的更全面的财务报表和附注数据集相比，财务报表数据集更为紧凑。

基于这些数据集，我们已经生成了许多二次数据。这里有一个与所有按季度频率提交的资产负债表相关的示例（2017年第一季度）。

```
> path<- "http://datayyy.com/sec/y2012/"
> infile<-paste0(path,"bs2012q1.RData")
>a<-load(url(infile))
>a
 [0] .x
>dim(.x)
[1] 100734      10
```

总共有100,734行。使用head()函数，我们可以查看前几行。

```
> head(.x)
  TICKER CIK    DDATE    PERIOD
1    AIR 1750 20120229 20120229
2    AIR 1750 20120229 20120229
3    AIR 1750 20120229 20120229
4    AIR 1750 20110531 20120229
5    AIR 1750 20120229 20120229
6    AIR 1750 20110531 20120229
                                                                 TAG
1                          AccumulatedOtherComprehensiveIncomeLossNetOfTax
2                                                         AssetsCurrent
3 AccumulatedDepreciationDepletionAndAmortizationPropertyPlantAndEquipment
4                          AccumulatedOtherComprehensiveIncomeLossNetOfTax
5                                                    AccountsReceivableNetCurrent
6                                                         AssetsCurrent
                                                                 PLABEL
1                          Accumulated other comprehensive loss
2                                                         Total current assets
3 Property, plant and equipment, accumulated depreciation (in dollars)
4                          Accumulated other comprehensive loss
5 Accounts receivable, less allowances of $6,840 and $5,719, respectively
6                                                         Total current assets
       VALUE REPORT LINE       NAME
1 -17436000.0000        2  41 AAR CORP
2 1065389000.0000       12 AAR CORP
3  284385000.0000        3   2 AAR CORP
4  -18645000.0000       41 AAR CORP
5  331478000.0000        6   6 AAR CORP
6  915985000.0000       11 AAR CORP
```

第一个变量是TICKER。使用length()和unique()，我们可以找出此数据集中唯一股票代码的数量。

```
> length(unique(.x$TICKER))
[1] 5351
```

从某种意义上说，本书或本课程的读者和学生应该学习如何处理数千只股票，而不仅仅是少数几只。

## 3.7 美联储数据图书馆

美联储在许多不同领域拥有大量优质数据集，例如国内和国际数据。例如，他们有与利率相关的数据，例如欧洲美元存款利率。有几种方法可以检索此类利率数据。首先，我们可以手动下载数据。以下是手动检索数据的步骤。

步骤1：访问 https://www.federalreserve.gov/data.htm

![](img/0652452c78b72830466692f6bfd32d0d_103_0.png)

步骤2：选择您感兴趣的数据，如下图左侧所示。

![](img/0652452c78b72830466692f6bfd32d0d_103_1.png)

步骤3：点击“转到下载”，如上图右侧所示。根据上述说明，我们可以下载数据。

74 第3章

![](img/0652452c78b72830466692f6bfd32d0d_104_0.png)

然后，点击“格式包”。选择较长的日期范围很重要。

![](img/0652452c78b72830466692f6bfd32d0d_104_1.png)

前几行如下所示。

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 1 | 系列描述 | 12个月国库券拍卖高利率 - 贴现基础 | | | | |
| 2 | 单位： | 百分比_每年 | | | | |
| 3 | 乘数： | 1 | | | | |
| 4 | 货币： | NA | | | | |
| 5 | 唯一标识符： | H15/discontinued/H0.RIFSGFPAY01_N.B | | | | |
| 6 | 时间段 | H0.RIFSGFPAY01_N.B | | | | |
| 7 | 1/2/1980 | 11.04 | | | | |
| 8 | 1/3/1980 | ND | | | | |
| 9 | 1/4/1980 | ND | | | | |

## 3.8 UCI机器学习库

UCI机器学习库是数据库、领域理论和数据生成器的集合；它们被机器学习社区用于机器学习算法的经验分析。该档案库由David Aha和加州大学欧文分校的研究生同学于1987年作为ftp档案库创建。相关链接是 https://archive.ics.uci.edu/ml/index.php。以下是网页的一部分。

## 开源数据

最流行的数据集是鸢尾花数据集，如下所示。

以下代码可用于获取数据。

```
path<-'https://archive.ics.uci.edu/ml/machine-learning-databases/iris/'
data<-'iris.data'
inFile<-paste0(path,data)
x<-read.csv(inFile,header=F)
> head(x,2)
  V1 V2 V3 V4          V5
1 5.1 3.5 1.4 0.2 Iris-setosa
2 4.9 3.0 1.4 0.2 Iris-setosa
```

我们总共有5个变量：花萼长度、花萼宽度、花瓣长度、花瓣宽度（均以厘米为单位）以及类别。对于最后一个变量“类别”，它有三个组：山鸢尾、变色鸢尾和维吉尼亚鸢尾。对于机器学习任务，我们将数据分为两部分：训练数据集和测试数据集。对于训练数据集，我们尝试构建一个模型，使用数值参数来预测最后一个分类变量。然后我们使用第二部分来评估我们构建的模型的性能。

## 3.9 paste() 和 paste0()

在接下来的几节中，我们将展示如何编写循环从SEC平台下载所有季度指数文件。要将两个字符串连接在一起，我们可以使用`paste()`或`paste0()`函数。

```
> a<-"I love"
> b<-"dogs"
> d<-paste(a,b)
> d
[1] "I love dogs"
```

我们也可以使用分隔符，例如逗号。

```
> paste(a,b,sep=", ")
[1] "I love,dogs"
```

显然，`sep`的默认值是空格。如果我们不希望它们之间有任何内容，我们指定`sep=""`，如下所示。

```
years<-2010:2021
paste("year",years,sep="")
[1] "year2010" "year2011" "year2012" "year2013"
[5] "year2014" "year2015" "year2016" "year2017"
[9] "year2018" "year2019" "year2020" "year2021"
```

对于上述情况，另一种选择是使用`paste0()`函数，如下所示。

```
> paste0("abc","dd")
[1] "abcdd"
>
```

## 3.10 人口普查数据

处理2010年人口普查数据是学习R或Python的一个很好的练习，因为其数据量对于所有50个州加上华盛顿特区来说相对较大。主要网站位于 https://www2.census.gov/census_2010/。

对于SF1（摘要文件#1），链接位于 https://www2.census.gov/census_2010/04-Summary_File_1/。

```
path<-'https://www2.census.gov/census_2010/04-Summary_File_1/'
state<-'Alabama'
file<-'al2010.sf1.zip'
inFile<-paste0(path,state,'/',file)
outFile<-paste0('c://temp/',file)
download.file(inFile,outFile,mode ="wb",method = "libcurl")
```

在第22章：项目#1：转储大数据中，我们将更详细地解释如何转储所有2010年人口普查数据。

## 3.11 Quandl平台

Quandl平台为投资专业人士提供金融、经济和另类数据集；其网站是 http://quandl.com。该平台提供一个免费版本，但数据集有限。要从平台检索数据，我们需要使用一个名为‘quandl’的R包，如下所示。要从OPEC获取石油价格，我们有以下代码。

```
# install.packages('Quandl')
>library(Quandl)
>x= Quandl("OPEC/ORB")
dim(x)
[1] 4536    2
> head(x,3)
        Date Value
1 2020-08-03 44.02
2 2020-07-31 43.02
3 2020-07-30 42.99
> tail(x,2)
Date Value
4535 2003-01-03 30.83
4536 2003-01-02 30.05
```

下一个示例是获取GDP（国内生产总值）。

```
> x= Quandl("FRED/GDP")
> head(x,3)
Date Value
1 2020-04-01 19408.76
2 2020-01-01 21561.14
3 2019-10-01 21747.39
> tail(x,2)
Date Value
293 1947-04-01 245.968
294 1947-01-01 243.164
```

在代码中，FRED代表联邦储备经济数据。使用Quandl包从平台检索数据是免费的。如果用户计划每天调用超过50次，他们必须创建一个免费的Quandl账户并设置一个API密钥（参见附录D）。否则，用户将收到以下错误消息。EOD代表“每日收盘”。

```
> a= Quandl("EOD/AAPL")
Error: { "quandl_error": { "code": "QLEx01",
"message": "You have exceeded the anonymous user
limit of 50 calls per day. To make more calls today,
please register for a free Quandl account and then
include your API key with your requests." } }
```

获得API_KEY后，我们可以使用以下代码。

```
library(Quandl)
Quandl.api_key("YOUR_API_KEY_HERE")
a= Quandl("EOD/AAPL")
```

## 3.12 TORQ数据库

TORQ代表交易、订单、报告和报价数据库，由Hasbrouck生成。该数据库包含1990年11月至1991年1月三个月内144只纽约证券交易所上市股票的交易、报价、订单处理数据和审计跟踪数据，Hasbrouck (1992)。我们可以使用以下代码下载交易数据。下面，CT代表综合交易。

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path, "ctTORQ.RData")
x<-get(load(url(infile)))
dim(x)
[1] 728849       9
>
> head(x)
  SYMBOL      DATE     TIME PRICE SIZ G127 COND TSEQ EX
1     AC 19901101 10:39:06    13 100    0         1587  N
2     AC 19901101 10:39:36    13 100    0              0  M
3     AC 19901101 10:39:38    13 100    0              0  M
4     AC 19901101 10:39:41    13 100    0              0  M
5     AC 19901101 10:41:38    13 300    0         1591  N
6     AC 19901101 11:52:07    13 200    0         1592  N
>
```

从上面的代码我们知道，对于交易数据，我们有728,849个观测值。对于报价数据，相应的数据集是cqTORQ.RData，其中CQ代表综合报价。

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path, "cqTORQ.RData")
>y<-get(load(url(infile)))
dim(y)
[1] 1111225      10
>
> head(y,3)
  SYMBOL      DATE     TIME    BID    OFR BIDSIZ OFRSIZ MODE QSEQ EX
1     AC 19901101 9:30:44 12.875 13.125     32      5   10 1586  N
2     AC 19901101 9:30:47 12.750 13.250      1      1   12    0  M
3     AC 19901101 9:30:51 12.750 13.250      1      1   12    0  B
> tail(y,3)
  SYMBOL      DATE     TIME    BID    OFR BIDSIZ OFRSIZ MODE QSEQ EX
1111223  ZNT 19910131 16:08:44 12.500 12.750      1      1    3 237893  N
1111224  ZNT 19910131 16:08:49 12.375 12.875      1      1   12    0  X
1111225  ZNT 19910131 16:16:54 12.375 12.875      1      1    3    0  X
>
```

为节省篇幅，我们将不解释这些符号的含义。如果您对此数据库感兴趣，请参阅Hasbrouck (1992)以获取更多详细信息。

## 3.13 NYSE样本TAQ数据

TAQ代表交易和报价，包含逐秒或逐毫秒的高频数据。数据由纽约证券交易所收集和维护。这些样本数据集的ftp位置是 https://ftp.nyse.com/Historical%20Data%20Samples/。网站的顶部部分如下所示。

从上图可以看出，一些数据集的大小相当大。例如，对于2019年10月7日，NBBO（全国最佳买卖报价）为2.7GB。显然，我们可以手动下载这些数据集，但更有效的方法是编写一个R程序来完成。

```
temp1<-'https://ftp.nyse.com/Historical'
temp2<-'%20Data%20Samples/DAILY%20TAQ/'
file<-'EQY_US_ALL_ADMIN_CTS_20110712.zip'
inF<-paste0(temp1,temp2,file)
outF<-paste0('c://temp/',file)
download.file(inF,outF,mode="wb",method="libcurl")
```

结果如下图所示。

```
> temp1<-'https://ftp.nyse.com/Historical'
> temp2<-'%20Data%20Samples/DAILY%20TAQ/'
> file<-'EQY_US_ALL_ADMIN_CTS_20110712.zip'
> infile<-paste0(temp1,temp2,file)
> outFile<-paste0('c://temp/',file)
> download.file(infile,outFile,mode ="wb",method = "libcurl")
trying URL 'https://ftp.nyse.com/Historical%20Data%20Samples/DAILY%20TAQ/EQY_US_ALL_ADMIN_CTS_20110712.zip'
Content length 27906 bytes (27 KB)
downloaded 27 KB

>
```

市场指数，如标准普尔500指数，可用于衡量经济或股市的表现。

## 3.14 市场指数数据

代码与检索个股数据相同，只是市场指数不同。例如，标准普尔500指数在雅虎财经的代码是“^GSPC”。下表列出了最常用的市场指数。

表3.2 几个市场指数的雅虎代码

| 代码 | 描述 | 类别 |
|---|---|---|
| ^DJI | 道琼斯工业平均指数 | DJI |
| ^GSPC | 标准普尔500指数.RTH | SNP |
| ^NSEI | S&P CNX Nifty | NSE |
| ^NYA | 纽约证券交易所综合指数（新方法） | NYSE |
| ^VIX | 标准普尔500波动率指数 | 芝加哥期权交易所 |
| ^TNX | CBOE 10年期国债利率 | 芝加哥期权交易所 |
| ^FTSE | 富时100指数 | 伦敦 |
| ^JKSE | 综合指数 | 雅加达 |
| ^HSI | 恒生指数 | 香港 |
| ^N225 | 日经225指数 | 大阪证券交易所 |
| ^STI | 海峡时报指数 | 新加坡 |

根据上表，我们可以从雅虎财经手动下载历史标准普尔500数据。或者，一个简单的方法是使用R下载，如下所示。

```
a<-'http://datayyy.com/data_R/sp500Monthly.RData'
x<-get(load(url(a)))
```

## 3.15 收益率估计

对于金融领域，收益率估计至关重要。下面，我们将展示如何估计月度收益率。首先，我们下载IBM的月度数据。

```
>path<-"http://datayyy.com/data_csv/"
>infile<-paste0(path,"ibmMonthly.csv")
>x<-read.csv(infile)
> head(x,2)
  Date     Open     High      Low    Close Adj.Close  Volume
1 1962-01-01 7.713333 7.713333 7.003334 7.226666 0.577981 8760000
2 1962-02-01 7.300000 7.480000 7.093333 7.160000 0.572649 5737600
```

接下来，我们生成一个名为 p 的数据集，代表价格。

```
p<-x$Adj.Close
n<-length(p)
n
ret<-p[2:n]/p[1:(n-1)]-1
head(ret)
[1] -0.009225217 -0.007779635 -0.147817471
[4] -0.135463285 -0.135530908  0.140749092
```

编写一个名为 return_f() 的 R 程序留作练习。

## 3.16 R 包中包含的数据集

对于 R 编程，使用 R 数据集非常方便，这些数据集通常具有 RData 扩展名。使用 R 数据集的主要原因是效率，因为应用 R 数据集比其他格式快得多。此外，R 数据集的大小远小于文本或 CSV 文件。最后，加载非常容易；只需使用 `load()` 函数，或者组合使用 `load()` 和 `url()` 函数来检索远程 R 数据集。例如，我们可以用一行 R 代码加载 Fama-French 的月度三因子数据。

```
>path<-'http://datayyy.com/data_R/'
>infile<-paste0(path, "ff3Monthly.RData")
>load(url(infile))
> head(.x,3)
        DATE  MKT_RF    SMB    HML     RF
1 1926-07-01  0.0296 -0.0230 -0.0287 0.0022
2 1926-08-01  0.0264 -0.0140  0.0419 0.0025
3 1926-09-01  0.0036 -0.0132  0.0001 0.0023
```

从上面的代码可以看出，数据集是 .x（x 前面有一个点）。在本书中，我们将使用多种类型的 R 数据集。下表提供了一些我们可以在本书中使用的 R 数据集。

表 3.3 与金融相关的 RData 列表

| 名称 | 描述 | 位置/包 |
| :--- | :--- | :--- |
| BondsData | 经济与金融数据 | fEcofin |
| CIAFactbook | 经济与金融数据集 | fEcofin |
| PerformanceAnalyticsData | 经济与金融数据集 | fEcofin |
| PortfolioData | 经济与金融数据集 | fEcofin |
| TimeSeriesData | 经济与金融数据集 | fEcofin |
| WFEStatistics | 经济与金融数据集 | fEcofin |
| | Rmetrics - 极端金融市场数据 | fExtremes |
| retDIBM | 日收益率、无风险利率和来自标普500的市场收益率 | http://datayyy.com/data_R/ |
| prcDIBM | 日开盘价、最高价、最低价、交易量、收盘价和调整后收盘价 | [同上] |
| retD50 | 50只股票的收益率数据 | [同上] |
| prc50 | 50只股票的日开盘价、最高价、最低价、收盘价、交易量、调整后收盘价 | [同上] |
| retM | 月度收益率数据 | [同上] |
| euro_Dollar | 欧元美元存款利率 | [同上] |
| is50 | 50家公司的年度利润表 | [同上] |
| bs50 | 50家公司的年度资产负债表 | [同上] |
| cf50 | 50家公司的年度现金流量表 | [同上] |

## 3.17 生成日期变量

构建日期变量的方法有很多。在本章中，我们讨论最佳方法：`as.Date()`。有关其他方法，请参阅第9章：日期变量、数据框和列表。

```
> x<-as.Date("1990-01-31", "%Y-%m-%d")
> x+1
[1] "1990-02-01"
```

如果输入字符串变量具有其他格式，我们相应地修改代码。

```
> x<-as.Date("1990/01/31", "%Y/%m/%d")
> y<-as.Date("01/31/1990", "%m/%d/%Y")
```

当输入变量具有标准格式时，我们可以省略第二部分。

```
> as.Date("1990-01-31")+1
[1] "1990-02-01"
> as.Date("1990/01/31")+2
[1] "1990-02-02"
```

对于非标准格式，省略格式会导致错误。

```
> x<-as.Date("1990\01\31")
Error in charToDate(x) :
  character string is not in a standard unambiguous format
```

下面，我们将新的日期变量与收盘价结合起来。

```
> infile<-'http://datayyy.com/data_csv/ibmDaily.csv'
> x<-read.table(infile,sep=',',header=T)
> dd<-as.Date(x$Date)
> m<-ncol(x)
> ibm<-data.frame(dd,x[,2:m])
> colnames(ibm)<-toupper(colnames(x))
> head(ibm,3)
  DATE       OPEN     HIGH      LOW      CLOSE ADJ.CLOSE VOLUME
1 1962-01-02 7.374124 7.374124 7.291268 7.291268 1.693623 407940
2 1962-01-03 7.291268 7.355003 7.291268 7.355003 1.708427 305955
3 1962-01-04 7.355003 7.355003 7.278521 7.281708 1.691402 274575
>
```

## 3.18 API 的概念

API 代表应用程序编程接口。借助此功能，我们可以编写 R 程序，轻松地从某些平台检索数据。许多免费数据平台，例如 FRED（美联储经济数据，本章稍后讨论），以及一些付费数据平台，例如 Quandl（本章稍后也会讨论），希望控制数据下载。为此，它们需要特定的 API 密钥来访问其数据。下面是一个典型的程序。

```
library(fredr)
fredr_set_key('your_API_key')
> x<-fredr(series_id ='OILPRICE')
> head(x,2)
# A tibble: 6 x 3
  date       series_id value
  <date>     <chr>     <dbl>
1 1946-01-01 OILPRICE  1.17
2 1946-02-01 OILPRICE  1.17
> tail(x,2)
# A tibble: 2 x 3
  date       series_id value
  <date>     <chr>     <dbl>
1 2013-06-01 OILPRICE   95.8
2 2013-07-01 OILPRICE  105.
```

在第一行，我们使用 `library()` 函数加载一个名为“fredr”的 R 包。下一行激活我们的 API_KEY。最后一行下载石油价格数据并将其分配给名为 x 的变量。第二个示例与 Quandl 数据平台相关，本章稍后介绍。

要从 FRED 平台获取数据，更好的方法是编写 R 程序来检索数据（有关如何注册账户和获取 API 密钥，请参见附录 C）。假设我们已经获得了 API 密钥，其值包含在一个名为 .myKey 的变量中。

```
library(fredr)
.myKey<-'xxxxxxxxxxxxxxxx'    #  你的 API_key
fredr_set_key(.myKey)
dataItem<-'OILPRICE'
x<-fredr(series_id =dataItem)
> head(x,3)
# A tibble: 3 x 3
  date       series_id value
  <date>     <chr>     <dbl>
1 1946-01-01 OILPRICE   1.17
2 1946-02-01 OILPRICE   1.17
3 1946-03-01 OILPRICE   1.17
> tail(x,2)
# A tibble: 2 x 3
  date       series_id value
  <date>     <chr>     <dbl>
1 2013-06-01 OILPRICE   95.8
2 2013-07-01 OILPRICE  105.
```

要查找给定时间序列的数据 ID，我们可以使用 `fred_series_search()` 函数。

```
library(fredr)
term<-'gross'
a<-
fredr_series_search_text(search_text=term,order_by="popularity",limit=10)
head(a)
```

相关输出如下所示。

```
> head(a)
# A tibble: 6 x 16
  id    realtime_start realtime_end title observation_sta- observation_end
  <chr> <chr>          <chr>        <chr> <chr>            <chr>           
1 GDP   2022-05-16     2022-05-16    Gros- 1947-01-01       2022-01-01      
2 GDPCL 2022-05-16     2022-05-16    Real- 1947-01-01       2022-01-01      
3 GFDEGDQ188S 2022-05-16 2022-05-16  Fede- 1966-01-01       2021-10-01      
4 PAYEMS 2022-05-16    2022-05-16    All ~ 1939-01-01       2022-04-01      
5 CES0500000003 2022-05-16 2022-05-16 Aver- 2006-03-01       2022-04-01      
6 A939RX0Q048SBEA 2022-05-16 2022-05-16 Real- 1947-01-01       2022-01-01     
# ... with 10 more variables: frequency <chr>, frequency_short <chr>,
#   units <chr>, units_short <chr>, seasonal_adjustment <chr>,
#   seasonal_adjustment_short <chr>, last_updated <chr>, popularity <int>,
#   group_popularity <int>, notes <chr>
```

假设我们关心汇率。那么，关键词“exchange”用作我们的搜索词。

```
> term<-'exchange'
> a<-fredr_series_search_text
> x<-a(search_text=term,order_by="popularity")
> dim(x)
[1] 1000   16
> colnames(x)
 [1] "id"                    "realtime_start"        "realtime_end"          
 [4] "title"                 "observation_start"     "observation_end"       
 [7] "frequency"             "frequency_short"       "units"                 
[10] "units_short"           "seasonal_adjustment"   "seasonal_adjustment_short"
[13] "last_updated"          "popularity"            "group_popularity"      

b<-data.frame(x$id,x$title)
> print(head(b,20),right=F)
   x.id                  x.title
 1 FEDFUNDS              Federal Funds Effective Rate
 2 M2SL                  Velocity of M2 Money Stock
 3 FEDFUNDS              Federal Funds Effective Rate
 4 VIXCLS                CBOE Volatility Index: VIX
 5 DTWEXBGS              Nominal Broad U.S. Dollar Index
 6 M1V                   Velocity of M1 Money Stock
 7 DEXUSEU               U.S. Dollars to Euro Spot Exchange Rate
 8 NASDAQCOM             NASDAQ Composite Index
 9 DEXJPUS               Japanese Yen to U.S. Dollar Spot Exchange Rate
10 DEXCHUS               Chinese Yuan to U.S. Dollar Spot Exchange Rate
11 DEXKOUS               South Korean Won to U.S. Dollar Spot Exchange Rate
12 MKTGDPNA646NWDB       Gross Domestic Product for China
13 FF                    Federal Funds Effective Rate
14 DEXUSUK               U.S. Dollars to U.K. Pound Sterling Spot Exchange Rate
15 EXJPUS               Japanese Yen to U.S. Dollar Spot Exchange Rate
16 DTWEXAFEGS            Nominal Advanced Foreign Economies U.S. Dollar Index
17 GVZCLS                CBOE Gold ETF Volatility Index
18 CLVMEURSCAB1GQDE      Real Gross Domestic Product for Germany
19 RBUSBIS               Real Broad Effective Exchange Rate for United States
20 NIKKEI225             Nikkei Stock Average, Nikkei 225
```

## 3.19 总结

本文中，我们讨论了许多有用的公共数据或开放数据来源。这些优秀的开放数据源包括美国证券交易委员会（SEC）文件、雅虎财经、谷歌财经、弗伦奇教授的数据库、美联储数据库、人口普查数据以及加州大学欧文分校（UCI）机器学习数据库。

在下一章，*第4章：数据输入*，我们将展示如何检索不同格式的数据，例如CSV文件、文本文件、RData文件等。更重要的是，我们将解释几个最常用的R函数，如 `read.csv()`、`read.table()`、`load()`、`load(url())` 和 `readRDS()`。

## 参考文献

Boysel, Sam, 2020, Getting started with fredr, http://sboyser.github.io/fredr/articles/fredr.html
Census, 2010 data, https://www.census.gov/data/developers/data-sets/decennial-census.html
Federal Research Bank’s Data Library, http://www.federalreserve.gov/releases/h15/data.htm
fredR manual, https://www.rdocumentation.org/packages/fredr/versions/1.0.0
FRED, API Key Request website, https://research.stlouisfed.org/docs/api/api_key.html
French’s data library, http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
Google Finance, http://www.google.com/finance
Hasbrouck, Joel, 1992, Using the TORQ Database, http://people.stern.nyu.edu/jhasbrou/Research/Working%20Papers/TORQDOC3.PDF
The original binary files plus related manual (Hasbrouck, 1992) could be downloaded at http://people.stern.nyu.edu/jhasbrou/Research/Working%20Papers/.
Kane, David, Open Source Finance, 2019, (Date Written: November 2006, Harvard University), https://papers.ssrn.com/sol3/papers.cfm?abstract_id=966354
Market Watch, http://www.marketwatch.com
NYSE Daily TAQ, https://www.nyse.com/market-data/historical/daily-taq
NYSE data ftp location, ftp://ftp.nyxdata.com/
Quantmod manual, https://cran.r-project.org/web/packages/quantmod/quantmod.pdf
Quandl, data organization, https://docs.quandl.com/docs/data-organization
Quandl data platform, https://www.quandl.com
Quandl documentation, https://docs.quandl.com/#
Quandl, R tools, https://www.quandl.com/tools/r
TORQ database, http://people.stern.nyu.edu/jhasbrou/Research/Working%20Papers/
UCI (University of California at Irwin) Machine Learning Repository, https://archive.ics.uci.edu/ml/index.php
US. Department of Treasury, http://www.treas.gov
Yahoo!Finance, http://finance.yahoo.com

## 附录 A：第2周，请输入以下代码。

source('http://datayyy.com/rpy/week2.txt')

```
*------------------------------------------------------------*
* Programming for Data Analytics          2022 by Yan        *
*------------------------------------------------------------*
* .c1  R installation,basics, value assignment               *
* .c2  Writing simple R functions                            *
* .c3  Open data [self-study]                                *
* .c4  Data input                                            *
*------------------------------------------------------------*
* >.c4      # go to chapter 4 (a dot in front of c4)         *
* >.uu      # go to the utility menu                         *
* >.rpy     # back to this main menu                         *
*------------------------------------------------------------*
```

## 附录 B：第3章的辅助材料

输入 .c3 后，我们将看到以下菜单。

```
> .c3
function(i){
" i Chapter 3: Sources of open data
- ------------------------------------
1 what does it mean 'open data'?
2 R package: datasets
3 Data sets for Machine Learning (UCI)
4 FRED (Fed's Federal Reserve Economic Data Library)
5 SEC filings data (1994- to today)
6 French Data Library,Yahoo!Finance and Google finance
7 Data Science Central
8 Census data, Bureau of Labor Statistics
9 Big data make simple (data sets)
10 AWS Public Datasets
11 Bureau of Economic Analysis
12 Wall Street Journal, Quandl
13 Option data
14 Free TORQ database
15 NYSE daily TAQ (Trade and Quote) sample data
16 NYSE Bond data (high frequency data) sample data
17 Open Data Inception - 2600+ Open Data Portals Around the world
18 Social network data sets/US Government Web Services and XML Data Sources
7 public data sets you can analyze for free right now
19 Videos
20 A list of open data resources

Example #1:> .c3    # see the above list
Example #2:> .c3(1)  # see the first explanation
```

## 附录 C：获取 FRED 的 API 密钥

我们的目标是编写R程序，从FRED（美联储经济数据库）高效地检索数据。
步骤1：在 https://research.stlouisfed.org/ 注册一个FRED账户。
步骤2：在 https://research.stlouisfed.org/docs/api/api_key.html，通过下面的按钮申请一个API密钥。

![](img/0652452c78b72830466692f6bfd32d0d_120_0.png)

步骤3：使用以下两种方法之一安装名为 fredr 的R包。

```
install.packages("fredr")
# or
install.packages("devtools")
library(devtools)
devtools::install_github("sboysel/fredr")
```

现在，可以编写使用FRED的程序来检索数据。更多细节请参见 Boysel (2020)。

## 练习

- 3.1 我们可以从哪里下载历史每日股价？
- 3.2 从雅虎财经下载IBM的历史每日价格。
- 3.3 从雅虎财经（http://finance.yahoo.com）下载月度市场数据（标普500指数，代码为 ^GSPC）。
- 3.4 从弗伦奇教授的数据库下载历史收益数据。
- 3.5 API_KEY 的含义是什么？
- 3.6 从FRED（美联储经济数据）获取你的API_KEY，然后编写一个R程序来检索几个数据集。
- 3.7 从Quandl获取你的API_KEY，然后编写一个R程序来检索几个数据集。
- 3.8 如何通过R下载历史月度数据？
- 3.9 我们可以直接下载股票收益数据吗？
- 3.10 手动下载花旗集团的月度和每日价格数据。
- 3.11 下载沃尔玛的每日价格数据，然后将每日价格转换为每日收益率。
- 3.12 使用公共股票数据与私人股票数据（即来自某些金融数据库）相比，有哪些优缺点？
- 3.13 从雅虎财经下载IBM的月度数据，然后估算其2000年至2004年的收益率和标准差。
- 3.14 2006年至2010年间，IBM和戴尔之间的相关性是多少？
- 3.15 解释“如果我们不对数据排序，应使用以下代码来计算收益率。”
- 3.16 美国股市（标普500）与香港市场（恒生指数）之间的相关系数是多少？

```
>ibm<-data.frame(d[1:(n-1),1],d[1:(n-1),2],(d[1:(n-1),2]-d[2:n,2])/d[2:n,2])
```

- 3.17 新加坡股票市场与日本股票市场的相关性是否强于与美国股票市场的相关性？
- 3.18 编写一个名为 return_f() 的函数，用于从价格估算收益率。以下是从本章复制的几行代码供你参考。

```
path<-"http://datayyy.com/data_csv/ "
infile<-paste0(path,"ibmMonthly.csv")
x<-read.csv(infile)
p<-x$Adj.Close
n<-length(p)
ret<-p[2:n]/p[1:(n-1)]-1
head(ret)
[1] -0.009225217 -0.007779635 -0.147817471
[4] -0.135463285 -0.135530908  0.140749092
```

- 3.19 为FRED数据集生成一个R数据集，包含尽可能多的数据集。你可以使用以下几行代码作为起点。

```
library(fredr)
.myKey<-'xxxxxxxxxxxxxxxx'  #  your API_key
fredr_set_key(.myKey)
term<-'exchange'
x<-fredr_series_search_text(search_text=term)
> dim(x)
[1] 1000    16
> head(x)
# A tibble: 6 x 16
  id       realtime_start realtime_end title          observation_sta~ observation_end
  <chr>    <chr>          <chr>        <chr>          <chr>            <chr>          
1 DEXUSEU  2022-05-16     2022-05-16   U.S. Do~      1999-01-04       2022-05-13     
2 EXUSEU   2022-05-16     2022-05-16   U.S. Do~      1999-01-01       2022-04-01     
3 AEXUSEU  2022-05-16     2022-05-16   U.S. Do~      1999-01-01       2021-01-01     
4 DEXJPUS  2022-05-16     2022-05-16   Japanes~      1971-01-04       2022-05-13     
5 DEXCHUS  2022-05-16     2022-05-16   Chinese~      1981-01-02       2022-05-13     
6 DTWEXBGS 2022-05-16     2022-05-16   Nominal~      2006-01-02       2022-05-13     
# ... with 10 more variables: frequency <chr>, frequency_short <chr>,
#   units <chr>, units_short <chr>, seasonal_adjustment <chr>,
#   seasonal_adjustment_short <chr>, last_updated <chr>, popularity <int>,
#   group_popularity <int>, notes <chr>
```

## 第四章

## 使用R进行数据输入

### 引言

将数据导入R，应作为我们接下来具有挑战性的数据处理之旅的第一步。许多潜在有用的数据集通常以不同的格式保存，例如CSV（逗号分隔值）、文本、Excel、R数据集（具有RData、rds或rda扩展名）、二进制（具有bin扩展名）、SAS（具有sas7bdat扩展名）、Python数据（具有pickle、pkl或p扩展名）甚至是zip（具有zip或Z扩展名）。此外，许多有用的数据集包含在各种R包中。在本章中，我们将解释除从zip文件、pickle或SAS数据集读取之外的大多数格式。在第13章：Zip、SAS、pickle数据和Google Drive中，我们将解释如何检索和转换SAS、pickle、Python数据以及zip文件中包含的数据集。我们将首先介绍如何从键盘生成数据集，即不使用外部数据文件。然后，我们将解释如何从外部文件或数据集检索数据。总之，我们将涵盖以下主题：

- 生成数据的最简单方式：x<-1:100 和 c() 函数
- seq()、rep() 和 scan() 函数
- 随机数和随机种子
- runif() 和 rnorm() 函数生成随机值
- download.file()：下载远程/互联网文件
- read.csv()、read.table()、read.delim() 和 read.fwf() 函数
- read.xlsx2()：从Excel文件读取
- load() 本地R数据集
- readline()：交互模式
- 使用 load()、url() 和 get() 获取互联网R数据集
- 临时文件，outfile<-tempfile()
- 内置R数据集

### 4.1 最简单的数据赋值：x<-1:100

由于此方法在第1章中已讨论过，此处可视为复习。生成从n1到n2、增量为1的一组值的最简单方法是使用赋值符号，<-、= 或 ->，以及 n1:n2，例如 x<-1:100，如下所示。

```
>x<-1:100
> mean(x)
 [1] 50.5
> sd(x)
 [1] 29.01149
>
```

要反转顺序，即从最大值到最小值，我们使用 n2:n1（假设 n2>n1）。

```
> x<-10:-3
> x
 [1] 10  9  8  7  6  5  4  3  2  1  0 -1 -2 -3
```

### 4.2 c(10,2.5,3.2,1:5)

另一种同样简单的赋值一组值的方法是使用 c() 函数，如下所示。字母 c 代表连接（concatenation）。

```
> x<-c(10,2.5,3.2,1:5)
> x
 [1] 10.0  2.5  3.2  1.0  2.0  3.0  4.0  5.0
```

与第一种 n1:n2 方法相比，这种方法更灵活，因为我们可以输入任意选择的一组值。

### 4.3 seq() 函数

seq() 函数常用于测试基本概念或函数，因为它可以轻松用于生成简单数据集。以下是几个示例。

```
>a<-1:10
>b<-seq(1,10)
>b  # [1]  1  2  3  4  5  6  7  8  9 10
```

前两行在生成的值方面是等效的。然而，对于 seq() 函数，我们可以通过使用 by=interval 来指定任意间隔，如下所示。换句话说，间隔可以是1以外的其他值。在下面的程序中，我们知道起始值是1，结束值是5，增量值为0.23。

```
> a<-seq(1,5,by=0.23)
> a
[1] 1.00 1.23 1.46 1.69 1.92 2.15 2.38 2.61 2.84
[10] 3.07 3.30 3.53 3.76 3.99 4.22 4.45 4.68
4.91
```

在上述情况下，我们可能不知道最终有多少个数据点。在这种情况下，可以使用 length() 函数。

```
> length(a)
[1] 18
```

seq() 函数的基本格式如下所示。

```
seq(from = 1, to = 1, by = ((to - from)/(length.out - 1)),
    length.out = NULL, along.with = NULL, ...)
```

### 4.4 scan()：从键盘输入数据

由于此函数在第1章中已讨论过，我们将快速提及。

```
> x<-scan()
1: 1 2
3: 3 4 5 6.2
7:
Read 6 items
```

在上面的例子中，当我们按两次回车键时，我们将结束输入模式。

### 4.5 标量、向量和矩阵

标量只是一个值，例如 year=2021。year 变量也是一个标量，其值为2021。在下面的代码中，计数变量 n 也是一个标量变量。

```
> year<-2021
> x<-1:20
> n<-length(x)
> d<-c(1:10,4,5)
```

向量是一维数据集。在上面的例子中，x 和 d 都是向量。对于向量，我们可以使用 length() 函数来查找数据项的数量。矩阵是二维格式的数据项集合。矩阵是R和许多其他编程语言中最常用的数据格式之一。

```
> e<-matrix(1:10,2,5)
> e
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    3    5    7    9
[2,]    2    4    6    8   10
```

在上面的代码中，`matrix()` 函数用于将向量转换为矩阵。请注意函数如何安排输出：按列（通过发出 `help(matrix)` 查看输出）。在上面的输出中，`byrow=FALSE`，因此 `byrow` 的默认值为 `false`。因此，上述输出（矩阵）是根据函数的基本格式按列排列的。

```
matrix(data = NA, nrow = 1, ncol = 1, byrow = FALSE,
       dimnames = NULL)
```

假设我们有以下矩阵。

![](img/0652452c78b72830466692f6bfd32d0d_126_0.png)

以下单行代码用于生成上述矩阵。

```
> x<-matrix(c(1, 3, 2, 4, 5, 1),2,3,byrow=T)
> x
     [,1] [,2] [,3]
[1,]    1    3    2
[2,]    4    5    1
```

### 4.6 随机数

让我们看一个简单的例子。假设一个班级有30名学生，老师要求每位学生提供一个1到100之间的整数。由于这些值彼此无关，我们得到30个1到100之间的随机数。从某种意义上说，每个值被选中的概率相同，都是1/100；这被称为均匀分布。另一个重要的分布是正态分布。当均值为0且标准差为1时，标准正态分布的密度如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_127_0.png)

在*第8章：使用R绘制简单图表和图形*中，我们将解释如何创建上述图形。

### 4.7 随机种子的概念

当从特定分布生成一组随机数时，学生和读者不太关心这组数是否与下一组相同，因为两组数都将满足我们对随机值的要求。我们将使用30名学生选择1到100之间的整数（在上一节中讨论过）来说明随机种子的概念。如果我们再次要求学生选择，第二组30个整数将与第一组30个整数具有相同的目的。然而，在进行课堂练习时，学生希望他们能得到与老师相同的随机数集。那么，在讨论 mean() 和 sd() 函数时，我们将得到与第一组相同的均值和标准差。对于这些情况，我们对随机种子使用相同的值。换句话说，使用随机种子的目的是保证不同的用户如果应用相同的随机种子，将获得相同的随机值集。示例将在下一节中提供。

### 4.8 生成随机值

这是生成测试数据集最常用的方法之一。例如，用户可能希望生成100个从0到1的均匀分布中抽取的随机数。对于这些情况，可以使用 runif() 函数。在下一个例子中，我们生成100个这样的随机值。

```
> set.seed(12345)    # random seed is 12345
> x<-runif(100)
> head(x)
[1] 0.7209039 0.8757732 0.7609823 0.8861246
[5] 0.4564810 0.1663718
```

第一个命令 set.seed(12345) 用于设置特定的随机种子。在这种情况下，它是12345。当使用相同的种子值时，不同的用户将获得相同的随机数集。如果范围是1到100，那么我们在调用 runif() 函数时指定它们的输入值。

```
> x<-runif(200,1,100)
> head(x)
[1] 30.15207 62.10811 97.45314 62.20299 52.61555 90.34788
```

对于正态分布，我们应用 rnorm() 函数。

```
>set.seed(333)
>x<-rnorm(100)
> head(x)
[1] -0.08281164  1.93468099 -2.05128979
[4]  0.27773897 -1.52596060 -0.26916362
```

在上述情况下，这些值是从标准正态分布中抽取的。对于非标准正态分布，我们必须指定均值和标准差，如下所示。

```
> set.seed(123)
> mean<-1
> std<-2
> x<-rnorm(100,mean,std) # mean is 1/std is 2
> head(x)
[1] -0.1209513  0.5396450  4.1174166  1.1410168
[5]  1.2585755  4.4301300
```

### 4.9 文本文件与二进制文件

我们可以将程序和数据集分为两大类：文本文件和二进制文件。我们可以使用记事本（Windows用户）、MS Word、TextEdit（Mac用户）打开文本文件，其扩展名为TXT或CSV。具有RData和rds（用于R）、pickle（用于Python）和sas7bdat（用于SAS）扩展名的数据集是二进制文件。使用文本编辑器（如记事本），我们无法简单地打开二进制文件来查看其内容。另一方面，我们的程序通常写在文本文件中。因此，我们可以使用 source() 函数来激活或运行它们。下表列出了这两类。

## 4.10 本地文件与远程文件

表 4.1 两种文件类型：文本文件和二进制文件

| 扩展名 | 类别 | 扩展名 | 类别 |
| :--- | :--- | :--- | :--- |
| .R, .py | 文本 | .RData, .rds, .pickle | 二进制 |
| .txt, .dat | 文本 | sas7bdat, .bin | 二进制 |
| .sas, .m, .pl | 文本 | .xls, .xlsx | 二进制 |

请注意，`.sas` 扩展名用于 SAS 程序，`.m` 用于 Octave 和 Matlab 程序，`.pl` 用于 Perl 程序。

`readLines()` 函数对于查看给定的文本文件非常有用。如果你无法使用 `readLines()` 函数来检索或读取文件，那么它很可能不是一个文本文件。本章稍后将更详细地解释此函数。

在本书中，本地文件定义为位于你自己计算机上特定目录中的文件或数据集，例如 `c://temp/ff3Monthly.csv`，而远程文件位于互联网上，例如 `http://datayyy.com/data_csv/ff3Monthly.csv`。我们可以使用许多 R 函数来检索外部文件；但是，有些函数仅适用于本地文件。下表总结了它们在处理本地或远程文件时的特性。

表 4.2：用于本地与远程文件的函数

| R 函数名 | 访问本地文件 | 访问远程文件 | R 函数名 | 访问本地文件 | 访问远程文件 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| read.csv() | 是 | 是 | load() | 是 | 否 |
| read.table() | 是 | 是 | load(url( )) | 否 | 是 |
| read.delim() | 是 | 是 | get(load(url())) | 否 | 是 |
| readLines() | 是 | 是 | readRDS() | 是 | 否 |
| read.fwf() | 是 | 是 | readRDS(url( )) | 否 | 是 |
| read.excel2() | 是 | 否 | | | |

本章稍后将解释上述每个函数。如果一个函数无法读取远程数据集，我们将先下载它，然后编写程序来读取它。`download.file()` 函数将在下一节中讨论。

## 4.11 download.file()

在上一节中，我们手动下载了一些 Excel 文件。对于给定的网页链接，我们可以应用 `download.file()` 函数。

```
>path<-"http://datayyy.com/"
>infile<-paste0(path,"imbDaily.csv")
>outfile<-'ibmD.csv'
>download.file(infile, outfile)
trying URL
'http://datayyy.com/data_csv/ibmDaily.csv'
Content type 'text/csv' length 1046139 bytes (1021 KB)
downloaded 1021 KB
```

如果需要，我们可以添加 `quiet=T` 来抑制消息。

```
>download.file(infile,outfile,quiet=T)
```

我们可以使用 `getwd()` 检查当前工作目录的位置，并使用 `dir()` 检查已下载的文件。

```
> getwd()
[1] "C:/temp"
```

有时，要下载二进制文件，我们必须指定 `mode="wb"`。

```
path<-"http://datayyy.com/data_excel/"
infile<-paste0(path,"ibmMonthly.xlsx"
outfile<-'c://temp/ibmM.xlsx'
download.file(infile, outfile,mode="wb")
```

你可以尝试使用以下行来下载 Excel 文件，然后尝试打开下载的 Excel 文件，而不是使用最后一行。

```
download.file(infile, outfile)
```

## 4.12 权限问题

当下载远程数据集时，有时我们可能会看到以下错误消息。

```
> download.file(infile,"text.txt")
Error in download.file(infile, "test.txt") :
  cannot open destfile 'test.txt', reason
'Permission denied'
```

这是一个权限问题，用户没有权限写入该目录或该特定文件。

```
> getwd()
[1] "C:/users"
```

使用 `getwd()` 检查当前工作目录的位置，从上面的输出我们知道我们无法将任何文件保存到该目录。

## 4.13 mode="wb"

下载 Excel 文件时，我们必须添加 `mode="wb"`。

```
inF<-"http://datayyy.com/data_excel/ibm.xlsx"
out1<-"ibmBad.xlsx"
out2<-"ibmGood.xlsx"
download.file(inF,destfile=out1,quiet=T)
download.file(inF,destfile=out2,mode="wb",quiet=T)
```

在 `mode="wb"` 中，`wb` 代表写入二进制文件。打开 "ibmBad.xlsx" 时，我们将看到以下错误消息。

![](img/0652452c78b72830466692f6bfd32d0d_131_0.png)

## 4.14 read.csv()

对于外部文本文件，最常用的函数之一是 `read.csv()`。这里，CSV 代表逗号分隔值。下面是一个典型的 CSV 文件示例。网页链接是 http://datayyy.com/data_csv/ibmMonthly.csv。前几行如下所列。

```
Date,Open,High,Low,Close,Adj Close,Volume
1962-01-01,7.713333,7.713333,7.003334,7.226666,0.570511,8760000
1962-02-01,7.300000,7.480000,7.093333,7.160000,0.565248,5737600
```

无论 csv 文件是位于用户本地机器上还是远程网站上，该函数都是相同的。使用上面的示例，我们可以使用以下行来检索数据集。

```
>path<-"http://datayyy.com/data_csv/"
>infile<-paste0(path,"ibmMonthly.csv")
>x<-read.csv(infile)
> head(x,2)
          Date     Open     High      Low    Close Adj.Close   Volume
1 1962-01-01 7.713333 7.713333 7.003334 7.226666 0.570511 8760000
2 1962-02-01 7.300000 7.480000 7.093333 7.160000 0.565248 5737600
> tail(x,2)
          Date   Open   High    Low  Close Adj.Close    Volume
703 2020-07-01 120.27 132.17 115.20 122.94  121.3511 114191200
704 2020-08-01 123.50 130.47 122.15 126.70  125.0625 30234900
```

从雅虎财经，学生和读者可以使用他们的股票代码手动下载历史数据集。首先，访问 http://finance.yahoo.com/。然后在“获取报价”框中输入 IBM。点击中间的“历史数据”。然后，点击“下载”。下面是 Fama-French 三因子时间序列的另一个示例。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ff3Daily.csv")
> x<-read.csv(infile)
> head(x,2)
        DATE  MKT_RF     SMB     HML      RF
1 1926-07-01  0.0010 -0.0024 -0.0028 9e-05
2 1926-07-02  0.0045 -0.0032 -0.0008 9e-05
```

这些数据集相当标准，因为它们没有像前几行那样复杂的解释或其他特征。相反，它们只有一行用于变量名称。在执行 `help(read.csv)` 后，学生和读者会看到 `read.table`、`read.csv` 等的几种格式。对于 `read.csv()` 函数，我们有以下说明。

```
read.csv(file, header = TRUE, sep = ",", quote = """,
    dec = ".", fill = TRUE, comment.char = "", ...)
```

与 `read.table()` 函数相关的基本格式如下所示。

```
read.table(file, header = FALSE, sep = "", quote
= """, dec = ".", numerals =
c("allow.loss", "warn.loss", "no.loss"),
row.names, col.names, as.is =
!stringsAsFactors, na.strings = "NA", colClasses =
NA, nrows = -1, skip = 0, check.names = TRUE, fill =
!blank.lines.skip, strip.white = FALSE,
blank.lines.skip = TRUE, comment.char = "#",
allowEscapes = FALSE, flush = FALSE, stringsAsFactors
= default.stringsAsFactors(),
fileEncoding="", encoding = "unknown", text,
skipNul = FALSE)
```

最常用的功能之一是 `header=T` 或 `header=F`，以及 `skip=0` 或 `skip=n`，其中 `n` 是你想要跳过的行数。我们将在下一节讨论 `sep`（分隔符）功能。

## 4.15 来自文本文件的数据，read.table()

假设我们有一个存储在 `c:\temp` 下的文本文件。该文件包含以下四行：一个标题和三个观测值，包含两个变量，如下所示。这里，标题指的是两个变量的名称。

```
var1  var2
29161 19761020
15763 19841229
10093 19830215
```

在下面的代码中，`header=T` 将第一行视为变量（列）名称。

```
> infile<-"c:/temp/test.txt"
> data<-read.table(infile)
> data
  var1     var2
1 29161 19761020
2 15763 19841229
3 10093 19830215
```

在上面的代码中，单个正斜杠（/）可以替换为双反斜杠（\）。

```
> data<- read.table("c:\test.txt",header=T)
```

如果输入文件顶部有一些额外的行，例如注释，我们必须跳过这些行，因为它们不是数据集的一部分。

文件名是 test.txt
生成于 11/10/2010
29161 19761020
15763 19841229
10093 19830215

通常，人们将这种类型的注释称为标题。由于 `header=T` 指的是变量名称，我们不使用“标题”一词来指代这种解释性注释，以避免潜在的混淆。

```
> # 跳过前两行
> x<-read.table("c:/temp/test2.txt",skip=2)
```

在上一节中，我们使用 `read.csv()` 检索了一个名为 `ibmMonthly.csv` 的数据集。或者，我们可以通过指定逗号作为分隔符来使用 `read.table()` 函数。

```
>path<-"http://datayyy.com/data_csv/"
>infile<-paste0(path,"ibmMonthly.csv")
>x<-read.table(infile,header=T,sep=',')
>head(x,2)
```

Date Open High Low Close Adj.Close Volume
1 1962-01-01 7.713333 7.713333 7.003334 7.226666 0.570511 8760000
2 1962-02-01 7.300000 7.480000 7.093333 7.160000 0.565248 5737600

与 `read.table()` 相比，`read.csv()` 更好，因为在处理 CSV 文件时我们可以稍微简化代码。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ibmMonthly.csv")
> x<-read.csv(infile)
> head(x,3)
```

Date Open High Low Close Adj.Close Volume
1 1962-02-01 6.978967 7.151052 6.781389 6.845124 1.589992 6087720
2 1962-03-01 6.870618 7.087317 6.759082 6.790950 1.577623 5687625
3 1962-04-01 6.787763 6.787763 5.736138 5.787126 1.344422 13516935

>

从某种意义上说，`read.csv()` 和 `read.table()` 是可以互换的。

## 4.16 读取n行数据

有时，我们对一个新数据集一无所知。因此，我们希望在处理数据之前先对其进行探索。另一方面，当面对一个大型数据集时，我们可能只想输入10条观测值。在这些情况下，我们使用`nrows=n`功能，其中`n`是一个整数，例如`nrow=10`。对于以下代码，我们只需读取并打印前10行。

```
>path<-"http://datayyy.com/data_csv/"
>infile<-paste0(path,"ff3Daily.csv")
>a<-read.csv(infile,nrows=10)
>dim(a)
 [1] 10  5
```

由于我们的输出数据集（上述案例中的`a`）是一个R数据框，我们使用`dim()`函数来找出其维度，即行数和列数。根据上述输出，该数据集有10行和5列。如果我们打算跳过前20行并输入接下来的30行，我们使用以下代码。

```
>path<-"http://datayyy.com/data_csv/"
>infile<-paste0(path,"ff3Daily.csv")
>b<- read.table(infile,skip=20,nrows=30)
```

## 4.17 readLines()函数

`readLines()`函数将原始输入文本文件中的每一行视为一条记录，即仅一个变量。当文本数据集相当大时，我们可以简单地输入几行，如下所示。

```
path1<-"https://www.sec.gov/Archives/"
path2<-"edgar/full-index/"
file<-"2021/QTR1/company.idx"
infile<-paste0(path1,path2,file)
z<-readLines(infile,100)
head(z,20)
```

106 第4章

```
> head(z
```

使用R进行数据输入

107

```
> head(x,10)
[1] "This file was created by CMPT_ME_BEME_RETS using the 202103 CRSP database."
[2] "The 1-month TBill return is from Ibbotson and Associates, Inc."
[3] ""
[4] ""    Mkt-RF    SMB    HML    RF"
[5] "192607  2.96  -2.30  -2.87  0.22"
[6] "192608  2.64  -1.40   4.19  0.25"
[7] "192609  0.36  -1.32   0.01  0.23"
[8] "192610 -3.24   0.04   0.51  0.32"
[9] "192611  2.53  -0.20  -0.35  0.31"
[10] "192612  2.62  -0.04  -0.02  0.28"
>
> tail(x)
[1] " 2017  21.51  -4.96  -13.84  0.80"
[2] " 2018  -6.93  -3.15   -9.34  1.81"
[3] " 2019  28.28  -6.26  -10.68  2.14"
[4] " 2020  23.67  13.07  -47.20  0.44"
[5] ""
[6] "Copyright 2021 Kenneth R. French"
>
```

上述输出表明前三行是说明文字，第4行可以被视为表头。这里，表头可以定义为包含数据集变量名的一行（行）。从第4行开始，显然缺少‘Date’名称。数据从第5行开始。总共，我们有5个变量，或5个由逗号分隔的列。第二个示例与一个名为`winequality-read.csv`的文件相关，如下所示。

```
p1<-"https://archive.ics.uci.edu/ml/"
p2<-"machine-learning-databases/"
p3<-"wine-quality/"
infile<-paste0(p1,p2,p3,"winequality-red.csv")
y<-readLines(infile)
head(y)
tail(y)
```

上面使用了`paste0()`函数来组合两个字符串，中间没有任何空格。相关输出如下所示。

```
> head(y)
[1] ""fixed acidity";"volatile acidity";"citric acid";"residual sugar";"chlorides";"free sulfur dioxide";"total sulfur dioxide";"density";"pH";"sulphates";"alcohol";"quality""
[2] "7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5"
[3] "7.8;0.88;0;2.6;0.098;25;67;0.9968;3.2;0.68;9.8;5"
[4] "7.8;0.76;0.04;2.3;0.092;15;54;0.997;3.26;0.65;9.8;5"
[5] "11.2;0.28;0.56;1.9;0.075;17;60;0.998;3.16;0.58;9.8;6"
[6] "7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5"
>
> tail(y)
[1] "6.8;0.62;0.08;1.9;0.068;28;38;0.99651;3.42;0.82;9.5;6"
[2] "6.2;0.6;0.08;2;0.09;32;44;0.9949;3.45;0.58;10.5;5"
[3] "5.9;0.55;0.1;2.2;0.062;39;51;0.99512;3.52;0.76;11.2;6"
[4] "6.3;0.51;0.13;2.3;0.076;29;40;0.99574;3.42;0.75;11;6"
[5] "5.9;0.645;0.12;2;0.075;32;44;0.99547;3.57;0.71;10.2;5"
[6] "6;0.31;0.47;3.6;0.067;18;42;0.99449;3.39;0.66;11;6"
>
```

为了便于查看，顶部行未完全显示。从上述输出中，我们知道使用了分号作为分隔符。

## 4.18 添加colnames()和col.names()

如果输入数据集没有列名，或者我们想更改现有名称，我们使用`colnames()`函数。

```
> x<-read.table("c:/test.txt")
> colnames(x)<-c("ID", "date")
```

为了使我们的代码更简洁，我们将`col.names()`函数放入`read.table()`函数中。

```
x<-read.table("c:/test.txt",col.names=c("ID", "date"))
```

请注意，`colnames()`和`col.names()`函数用于不同的情况。

## 4.19 从剪贴板读取

由于我们在第1章中已经讨论过此技术，这里仅简要提及。首先，从记事本、Excel电子表格或Word中复制我们的数据，然后为PC用户发出以下代码。

```
>x<-read.table('clipboard')  # for a PC user
```

对于Mac用户，我们有以下类似代码。

```
>y<- read.table(pipe("pbpaste"))
>y<- read.table(pipe("pbpaste"), header=T)
>y<- read.table(pipe("pbpaste"), sep="\t", header=T)
```

## 4.20 load()、url()和get()函数

在本节中，我们将讨论三个函数：`load()`、`url()`和`get()`。`load()`函数可用于上传本地R数据集。本地文件定义为我们自己计算机上的文件。下面，我们首先下载数据集。

```
path<-"http://datayyy.com/"
infile<-paste0(path,"ff3Monthly.RData"
outfile<-"ff3Monthly.RData"
download.file(infile,outfile)
```

根据上述代码，数据集被下载到当前工作目录下。现在，我们可以应用`load()`函数来上传这样的本地数据集。

```
> a<-load(outfile)
> a
[1] ".x"
> head(.x)
  DATE MKT_RF    SMB    HML    RF
1 1926-07-01 0.0296 -0.0230 -0.0287 0.0022
2 1926-08-01 0.0264 -0.0140  0.0419 0.0025
3 1926-09-01 0.0036 -0.0132  0.0001 0.0023
4 1926-10-01 -0.0324  0.0004  0.0051 0.0032
5 1926-11-01 0.0253 -0.0020 -0.0035 0.0031
6 1926-12-01 0.0262 -0.0004 -0.0002 0.0028
```

在上述程序中，变量`a`包含嵌入数据集`.x`的名称。如果我们想拥有自己的新名称，我们可以同时使用`get()`和`load()`，即通过调用`get(load(infile))`。

```
> x<-get(load(outfile))
> head(x,2)
  DATE MKT_RF    SMB    HML    RF
1 1926-07-01 0.0296 -0.023 -0.0287 0.0022
2 1926-08-01 0.0264 -0.014  0.0419 0.0025
```

然而，`get(load())`有一个限制：加载的数据仅包含一个数据集。在本节后面，我们将解释当加载的RData数据集包含多个数据集时，结果可能是什么。要远程加载R数据集，我们同时应用`load()`和`url()`函数，如下所示。

```
path<-"http://datayyy.com/data_R/"
infile<-paste0(path,"ff3Monthly.RData")
a<-load(url(infile))
> a
[1] ".x"
```

或者，我们可以使用三个函数的组合。

```
path<-"http://datayyy.com/data_R/"
infile<-paste0(path,"ff3Monthly.RData")
x<-get(load(url(infile)))
```

下面是另一个例子。

```
>infile<-"http://datayyy.com/data_R/iris.RData"
> load(url(infile))
> dim(.x)
[1] 150   5
> head(.x)
  sepal_length sepal_width petal_length petal_width      class
1          5.1         3.5          1.4         0.2 Iris-setosa
2          4.9         3.0          1.4         0.2 Iris-setosa
3          4.7         3.2          1.3         0.2 Iris-setosa
4          4.6         3.1          1.5         0.2 Iris-setosa
5          5.0         3.6          1.4         0.2 Iris-setosa
6          5.4         3.9          1.7         0.4 Iris-setosa
>
```

在上述解释中，我们了解到`get(load(url()))`组合可用于分配新的变量名。一个问题是，一个R数据集可能包含多个数据集，如下所示。

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"sets3.RData")
> names<-load(url(infile))
> names
[1] "a" "b" "d"
```

上述输出表明此R数据集包含三个数据集：`a`、`b`和`d`。`head()`函数可用于查看每个数据集的前几条观测值。

```
> head(a)
[1] 1 2 3 4 5 6
> head(b)
[1] -0.56047565 -0.23017749  1.55870831  0.07050839
[5]  0.12928774  1.71506499
> head(d)
[1] 0.2387260 0.9623589 0.6013657 0.5150297 0.4025733
[6] 0.8802465
```

现在，让我们看看基于这三个函数组合的结果。

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"sets3.RData")
> x<-get(load(url(infile)))
> head(x)
[1] 1 2 3 4 5 6
```

## 4.21 readRDS()

R 数据集有两种类型，扩展名分别为 `.RData` 和 `.rds`。在*第6章：使用R进行数据输出*中，我们将解释如何生成这两种类型的 R 数据集。要加载扩展名为 `.rds` 的 R 数据集，需使用 `readRDS()` 函数。一个重要的特性是，我们可以更改数据集的名称。这意味着，如果我们打算使用变量 `x` 作为变量名，可以使用 `x<-readRDS()`，如下所示。

```
> infile<-"http://datayyy.com/data_R/ff3Monthly.rds"
> a<-readRDS(url(infile))
> head(a,2)
  DATE MKT_RF     SMB     HML     RF
1 1926-07-01 0.0296 -0.023 -0.0287 0.0022
2 1926-08-01 0.0264 -0.014  0.0419 0.0025
```

## 4.22 从 Excel 读取

首先，让我们下载一个名为 `ibm.xlsx` 的 Excel 文件，如下所示。

```
> path<-"http://datayyy.com/data_excel/"
> infile<-paste0(path,"ibm.xlsx")
> outfile<-"ibm.xlsx"
> download.file(infile,outfile,mode="wb")
```

下面，使用 `read.xlsx()` 函数读取数据。此函数内置于一个名为 `xlsx` 的 R 包中。因此，在调用此函数之前，我们必须使用 `library()` 函数加载该包。

```
> library(xlsx)
Error in library(xlsx) : there is no package called ‘xlsx’
```

上述错误消息告诉我们，此 R 包未预装。要安装该包，我们使用以下命令。

```
> install.packages("xlsx")
```

在*第12章：R包简介*中，我们将讨论与 R 包相关的所有概念、特性和功能。以下是完整代码。

```
> library(xlsx)
> infile<-"http://datayyy.com/data_excel/ibm.xlsx"
> outfile<-"ibm.xlsx"
> download.file(infile,outfile,mode="wb")
> ibmM<-read.xlsx2(outfile,sheetName="monthly")
> head(ibmM)
  Date     Open     High      Low    Close Adj.Close   Volume
1 22678 6.978967 7.151052 6.781389 6.845124 1.609145  6087720
2 22706 6.870618 7.087317 6.759082 6.79095 1.596626  5687625
3 22737 6.787763 6.787763 5.736138 5.787126 1.360616 13516935
4 22767 5.787126 6.24283 4.525175 5.003187 1.176303 51659325
5 22798 4.984066 4.984066 3.824092 4.32441 1.016877 71679765
6 22828 4.32441 5.015934 4.31485 4.933078 1.160004 43014135
>
```

日期列不是正确的日期变量。在下一节中，我们将展示如何修正它。

## 4.23 真正的日期变量

一个真正的日期变量的行为类似于日历日期。在下面的代码中，格式取决于输入字符串变量的结构。

```
> today<-as.Date("5/12/2022",format="%m/%d/%Y")
> today+40
[1] "2022-06-21"
> today+365
[1] "2023-05-12"
```

对于不同的输入结构，我们相应地修改第二部分。下面显示一个示例。

```
> a<-as.Date("23/1/2022",format="%d/%m/%Y")
> a+50
[1] "2022-03-14"
```

对于少数特殊情况，可以省略第二部分。

```
> b<-as.Date("2022-1-23")
> b+50
[1] "2022-03-14"
```

另一种默认格式是 `"%Y/%m/%d"`，如下所示。

```
> d<-as.Date("2022/1/23")
> d+60
[1] "2022-03-24"
```

`sys.Date()` 用于获取今天的日期。结果取决于你调用此函数的时间。

```
> a<-Sys.Date()
> a
[1] "2022-05-19"
```

当第一个输入是日期的整数形式，例如 `20220520` 时，我们可以先将其转换为字符串，然后应用 `as.Date()` 函数，如下所示。

```
> a<-20220520
> a2<-as.Date(toString(a),format="%Y%m%d")
> a2
[1] "2022-05-20"
> a2+365
[1] "2023-05-20"
```

另一方面，整数 `2022520` 将给我们一个错误的结果，如下所示。

```
> a<-2022520
> a2<-as.Date(toString(a),format="%Y%m%d")
> a2
[1] NA
```

对于 Excel，日期等同于一个整数。例如，我们在 A1 和 B1 单元格中都输入 `5/20/2022`。将 B1 重新格式化为整数后，我们看到整数 `44701`。类似地，我们在 A2 和 B2 单元格中都输入 `1`。将 A2 重新格式化为日期后，出现 `1/1/1900`。显然，数字 `1` 对应于 1900 年 1 月 1 日。

|   | A | B |
|---|---|---|
| 1 | 5/20/2022 | 44701 |
| 2 | 1/1/1900 | 1 |

与 Excel 类似，一个真正的日期也有一个等效的整数。

```
> a<-Sys.Date()
> a
[1] "2022-05-19"
> b<-as.integer(a)
> b
[1] 19131
> d<-as.Date(b,origin = "1970-1-1")
> d
[1] "2022-05-19"
```

与 Excel 以 `1/1/1900` 作为第一天不同，R 使用 `1/1/1970` 作为其起始日期。

## 4.24 tempfile()

在前面的章节中，我们了解到无法直接检索远程 Excel 文件。一个解决方案是使用 `download()` 函数将其保存到本地目录，例如 `c://temp/temp.xlsx`。然后，我们在本地检索数据。然而，另一个解决方案是应用 `tempfile()` 函数生成一个临时文件，如下所示。

```
library(xlsx)
path<-'http://datayyy.com/data_excel/'
infile<-paste0(path,'benford.xlsx')
outfile<-tempfile()
download.file(infile, destfile=outfile,mode='wb')
x<-read.xlsx2(outfile,1,startRow=3)
```

下载到真实文件和临时文件的主要区别在于，临时文件在我们的程序结束后会消失。

## 4.25 内置 R 数据

为了帮助学生和用户轻松加载数据，R 有一些内置数据集。下面，以一个名为 `mtcars` 的数据集为例进行说明。使用 `data()` 函数加载数据。

```
> data(mtcars)
> dim(mtcars)
 [1] 32 11
> head(mtcars)
                  mpg cyl disp  hp drat    wt  qsec vs am gear carb
Mazda RX4         21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
Mazda RX4 Wag     21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
Datsun 710        22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
Hornet 4 Drive    21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
Valiant           18.1   6  225 105 2.76 3.460 20.22  1  0    3    1
>
```

要查找所有内置数据集，我们输入 `data()`，如下所示。

```
> data()
```

以下图像显示了顶部和底部部分。

```
Data sets in package 'datasets':

AirPassengers          Monthly Airline Passenger Numbers 1949-1960
BJsales                Sales Data with Leading Indicator
BJsales.lead (BJsales) Sales Data with Leading Indicator
BOD                    Biochemical Oxygen Demand
CO2                    Carbon Dioxide Uptake in Grass Plants
Chickweight            Weight versus age of chicks on different diets
DNase                  Elisa assay of DNase
EuStockMarkets         Daily Closing Prices of Major European Stock
                       Indices, 1991-1998
```

底部部分如下所示。

```
uspop                 Populations Recorded by the US Census
volcano               Topographic Information on Auckland's Maunga
                      Whau Volcano
warpbreaks            The Number of Breaks in Yarn during Weaving
women                 Average Heights and Weights for American women

Data sets in package 'fredr':

fredr_endpoints       List of available FRED API endpoints.
Use 'data(package = .packages(all.available = TRUE))'
to list the data sets in all *available* packages.
```

例如，从上面的图像中，我们看到一个名为 `warpbreaks` 的内置数据集，因此我们可以使用 `data()` 函数加载它。

```
> data(warpbreaks)
> dim(warpbreaks)
 [1] 54  3
> head(warpbreaks)
  breaks wool tension
1     26    A       L
2     30    A       L
3     54    A       L
4     25    A       L
5     70    A       L
6     52    A       L
>
```

为了使检索更高效，我们生成了一个名为 `builtInRData.RData` 的 R 数据集。在下面的程序中，我们加载该数据集。

```
> path<-'http://datayyy.com/data_R/'
> infile<-paste0(path,'builtInRData.RData')
> load(url(infile))
> dim(.x)
 [1] 104   2
> print(head(.x),right=F)
ITEM              TITLE
1 AirPassengers    Monthly Airline Passenger Numbers 1949-1960
2 BJsales          Sales Data with Leading Indicator
3 BJsales.lead (BJsales) Sales Data with Leading Indicator
4 BOD              Biochemical Oxygen Demand
5 CO2              Carbon Dioxide Uptake in Grass Plants
6 Chickweight      Weight versus age of chicks on different diets
> print(tail(.x),right=F)
ITEM              TITLE
99 treering        Yearly Treering Data, -6000-1979
100 trees         Diameter, Height and Volume for Black Cherry Trees
101 uspop          Populations Recorded by the US Census
102 volcano        Topographic Information on Auckland's Maunga whau Volcano
103 warpbreaks     The Number of Breaks in Yarn during Weaving
104 women          Average Heights and Weights for American Women
>
```

在上面的代码中，`right=F` 使列名和内容都左对齐。总共，我们有 104 个内置 R 数据集。要加载特定的数据集，我们使用 `ITEM` 下的数据集名称。例如，在 `women` 数据集中，我们使用 `data()` 加载它。

```
> data(women)
> dim(women)
[1] 15  2
> head(women,3)
  height weight
1     58    115
2     59    117
3     60    120
```

## 4.26 SEC 2020q1 指数中的公司数量

在本章开头，我们声称在 2020 年第一季度，有 73,124 家公司向 SEC 提交了各种表格。以下是确认此数字的代码。

```
> path<-"http://datayyy.com/sec/y2020/QTR1/"
> infile<-paste0(path, "index2020q1.RData")
> load(url(infile))
> head(.x)
```

## 4.27 从分隔符文件读取，read.delim()

当检索具有特定分隔符的文件时，我们可以使用 `read.delim()` 函数。假设我们的分隔符是 *; 那么我们可以使用以下代码行来读取输入文件。

```
> x<-infile<-"c:/temp/test2.txt"
> x<-read.delim(infile",sep="*",header=T)
```

我们也可以使用 `read.delim()` 函数远程读取 CSV 文件。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ff3Monthly.csv")
> x<-read.delim(infile,sep=",")
> head(x,3)
  DATE Mkt.RF    SMB    HML    RF
1 192607 0.0296 -0.0230 -0.0287 0.0022
2 192608 0.0264 -0.0140  0.0419 0.0025
3 192609 0.0036 -0.0132  0.0001 0.0023
```

对于 `read.delim()`，`header` 输入变量的默认设置为 `TRUE`。在第一个示例中，我们可以通过指定 `sep="*"` 来使用 `read.table()` 函数。

```
>inF<-"c:/test2.txt"
>y<-read.table(inF,sep="*")  # sep for separator
```

与 `read.delim()` 函数（其 `header` 默认设置为 `TRUE`）不同，`read.table()` 的默认设置是 `header=FALSE`，如下所示。

```
>path<-"http://datayyy.com/data_csv/"
>infile<-paste0(path, "ff3Monthly.csv")
>x<-read.table(infile,sep=",")
>head(x,2)
     V1      V2    V3    V4    V5
1  DATE Mkt-RF   SMB   HML    RF
2 192607 0.0296 -0.023 -0.0287 0.0022
```

## 4.28 读取固定宽度文件，read.fwf()

假设我们有以下输入文件。
123456
987654

输入格式取决于我们如何对这些值进行分组。假设每条记录有三个不同的数据项，长度分别为 1、2 和 3。因此，对于第一条记录，我们有 data1=1, data2=23 和 data3=456。因此，我们可以使用 `widths=c(1,2,3)`。

```
> infile<-"c:/temp/test.txt"
> read.fwf(file=infile,widths=c(1,2,3))
  V1 V2 V3
1 1 23 456
2 9 87 654
```

要跳过某些数字，可以使用负数。对于以下代码，由于第二个是负数，我们最终只得到两个数据项。

```
>path<-"http://datayyy.com/rpy/code/"
>infile<-paste0(path,"c04_32_fwf_input.txt")
>d<- c(1,-2,3)
>x<-read.fwf(file=infile, widths=d)
>x
  V1  V2
1  1 456
2  9 654
```

## 4.29 用于交互模式的 readline()

对于交互模式，我们可以为输入变量提供提示或为每一步提供说明。一个典型的例子是 fincal.exe，可从 http://datayyy.com/exe/fincal.exe 下载。点击可执行文件后，将弹出以下菜单。请注意，该文件只能在 Windows 机器上运行。

![](img/0652452c78b72830466692f6bfd32d0d_149_0.png)

输入 1 后，我们可以看到以下图像。

![](img/0652452c78b72830466692f6bfd32d0d_149_1.png)

根据上图，我们了解了所使用的公式、三个输入变量的含义以及一个示例的结果。使用 `readline()` 函数，我们可以实现相同的结果。首先，让我们看看该函数是如何工作的。假设我们计划为 fv（未来值）输入 10.23。

```
> pv<-readline()
10.23
> pv
[1] "10.23"
> typeof(pv)
[1] "character"
```

由于 fv 是一个字符，我们不能将其视为数字。幸运的是，可以使用 `as.numeric()` 函数将字符转换为数值。

```
> pv+2
Error in pv + 2 : non-numeric argument to binary operator
> as.numeric(pv)+2
[1] 12.23
```

模拟上述给定未来现金流现值的代码如下所示。

```
pv_f2<-function(){
"
    add your help/comments here
"
cat("Input fv:\n");fv0<-readline();fv<-as.numeric(fv0)
cat("Input R:\n");R0<-readline();R<-as.numeric(R0)
cat("Input n:\n");n0<-readline();n<-as.numeric(n0)
pv<-fv/(1+R)^n
return(pv)
}
```

将多行 R 代码放在同一行并用分号分隔通常不是一个好主意。然而，对于当前情况，这样写更好，因为我们可以轻松检查我们的代码。此外，我们可以通过合并相关的两行来进一步简化这些代码。一个示例如下所示。

```
R<-as.numeric(readline())
```

## 4.30 R 包中包含的数据集

除了上一节讨论的内置数据集外，还可以使用各种 R 包中包含的许多数据集。R 包可以被视为围绕一个特定主题的程序集合。下面，我们以 MASS 包为例。首先，我们必须在上传之前安装它。

```
>install.packages("MASS") # install the package
>library(MASS)             # load the package
```

假设我们知道 MASS 包有一个名为 "Animal" 的数据集。我们可以使用 `data()` 函数来加载它。

```
> library(MASS)
> data(Animals)
> dim(Animals)
[1] 28  2
> head(Animals)
            body brain
Mountain beaver  1.35   8.1
Cow            465.00 423.0
Grey wolf       36.33 119.5
Goat            27.66 115.0
Guinea pig       1.04   5.5
Dipliodocus  11700.00  50.0
```

要找出您机器上所有预装的 R 包，我们发出以下命令。

```
.packages(all.available = TRUE)
```

请注意，命令行开头有一个点。换句话说，它是 `.packages()` 而不是 `packages()`。要找出预装 R 包中包含的所有数据集，您可以发出以下 R 命令。

```
data(package = .packages(all.available = TRUE))
```

出于学习目的，我们生成了一个名为 dataRpackages.RData 的 R 数据集。

```
path<-"http://datayyy.com/data_R/"
infile<-paste0(path,"dataRpackages.RData")
load(url(infile))
dim(.x)
[1] 484   3
> head(.x)
PACKAGE NAME
1 datasets AirPassengers
2 datasets BJsales
3 datasets BJsales.lead (BJsales)
4 datasets BOD
5 datasets CO2
6 datasets Chickweight
TITLE
1 Monthly Airline Passenger Numbers 1949-1960
2 Sales Data with Leading Indicator
3 Sales Data with Leading Indicator
4 Biochemical Oxygen Demand
5 Carbon Dioxide Uptake in Grass Plants
6 weight versus age of chicks on different diets
> tail(.x)
PACKAGE NAME TITLE
479 survival udca Data from a trial of usrodeoxycholic acid
480 survival udca1 (udca) Data from a trial of usrodeoxycholic acid
481 survival udca2 (udca) Data from a trial of usrodeoxycholic acid
482 survival uspop Projected US Population
483 survival valveSeat (reliability) Reliability data sets
484 survival veteran Veterans' Administration Lung Cancer study
>
```

请注意，这只是各种 R 包中包含的所有可用 R 数据集中非常小的一部分。

## 4.31 R 包中的数据抓取函数

到目前为止，我们还没有讨论如何使用许多 R 包中包含的各种函数，原因如下。首先，我们已经涵盖了足够的信息，再多就太多了。其次，我们需要一些关于 R 包的基础知识，这将在 *第 12 章：R 包简介* 中讨论。此类函数的汇总表如下所示。

表 4.3：可用于检索公开可用数据的函数

| 包 | 函数 | 描述 |
| :--- | :--- | :--- |
| fImport | fredSeries | 从 Fred 导入市场数据 |
| | oandaSeries | 从 OANDA 导入外汇市场数据 |
| | yahooSeries | 从 chart.yahoo.com 导入数据。 |
| | providerListings | 提供商符号和描述列表 |
| | yahooBriefing | 从 Yahoo 导入简报 |
| | yahooKeystats | 从 Yahoo 导入关键统计数据 |
| Quantmod | getDividends | 加载金融股息数据 |
| | getFX | 下载汇率 |
| | getFinancials | 下载并查看财务报表 |
| | getMetals | 下载每日金属价格 |
| | getOptionChain | 下载期权链 |
| | getQuote | 下载当前股票报价 |

| | | |
|---|---|---|
| | getSplits | 加载财务拆分数据 |
| | getSymbols | 从多个来源加载和管理数据 |
| | getSymbols.FRED | 下载美联储经济数据 - FRED(R) |
| | getSymbols.MySQL | 从 MySQL 数据库检索数据 |
| | getSymbols.SQLite | 从 SQLite 数据库检索数据 |
| | getSymbols.csv | 从 csv 文件加载数据 |
| | getSymbols.google | 从 Google Finance 下载 OHLC 数据 |
| | getSymbols.oanda | 从 Oanda.com 下载货币和金属数据 |
| | getSymbols.rda | 从 R 二进制文件加载数据 |
| | getSymbols.yahoo | 从 Yahoo Finance 下载 OHLC 数据 |
| XML | readHTMLTable | 从一个或多个 HTML 表格中读取数据 |

## 4.32 help 函数

`help()` 函数可用于查找特定函数的相关信息。

```
> help(read.table)
> help(read.csv)
> help(read.delim)
> help(read.fwf)
> help(package=datasets)
```

## 4.33 总结

在本章中，我们讨论了如何检索各种类型的数据，例如 CSV（逗号分隔值）、文本和 Excel 文件。相关的 R 函数包括 `read.csv()`、`read.table()`、`load()`、`read(url())`、`readRDS()`、`read_excel()` 等。

在下一章，第 5 章：简单的数据操作中，我们将讨论与数据处理相关的问题。首先，我们将介绍一些基本概念，例如标量、向量和矩阵。然后，我们将展示如何将向量转换为矩阵以及如何从矩阵中获取子集。相关的 R 函数包括 `matrix()`、`as.matrix()`、`c()`、`cbind()`、`rbind()`、`data.frame()`、`nrow()`、`dim()`、`ncol()`、`colnames()` 和 `rownames()`。

## 参考文献

R 手册，数据导入/导出，2020，
https://cran.r-project.org/doc/manuals/r-release/R-data.pdf
R 内置数据集，http://www.sthda.com/english/wiki/r-built-in-data-sets#list-of-pre-loaded-data
Rubba, Christian, 2020, 使用 htmltab 轻松处理 HTML 表格，
https://cran.r-project.org/web/packages/htmltab/vignettes/htmltab.html

## 附录 A：对于第 2 周，只需执行以下单行 R 代码

```
source('http://datayyy.com/rpy/week2.txt')
```

```
*------------------------------------------------------------*
* 数据分析编程          2022 by Yan         *
*------------------------------------------------------------*
* .c1  R 安装、基础、值赋值               *
* .c2  编写简单的 R 函数                            *
* .c3  开放数据 [自学]                                *
* .c4  数据输入                                            *
*------------------------------------------------------------*
* >.c4      # 转到第 4 章 (c4 前有一个点)         *
* >.uu      # 转到实用菜单                         *
* >.rpy     # 返回此主菜单                         *
*------------------------------------------------------------*
```

## 附录 B：要查看第 4 章的内容，我们输入 .c4。

```
> .c4
function(i){
" 1  第 4 章：数据输入
 - -------------------------------
 1  x=n1:n2，使用 c() 函数
 2  使用 seq() 函数
 3  scan() 函数
 4  rinfo() 和 rnorm() 用于生成随机值
 5  read.csv() 和 read.csv2() 函数
 6  read.table() 函数
 7  read.delim() 和 read.delim2() 函数
 8  read.fwf() 用于固定宽度输入文件
 9  colnames 和 col.names (rownames, row.names)
10  download.file() 函数
11  load(), get(load(), load(url()), 和 get(load(url())))
12  从 Excel 文件读取
13  输入不规则格式的数据
14  tempfile()
15  内置数据集
16  嵌入在名为 'MASS' 的 R 包中的数据集
17  嵌入在您预装的 R 包中的数据集，help()
18  attach() 函数
19  视频
20  链接

示例 #1:>.c4    # 查看上面的列表
示例 #2:>.c4(1) # 查看第 1 个解释
```

## 练习

4.1 从键盘生成数据的简单方法有哪些？请举几个例子。

4.2 标量、向量和矩阵之间有什么区别？

4.3 `length()` 和 `dim()` 函数有什么区别？

4.4 csv 文件的定义是什么？

4.5 文本文件的定义是什么？

4.6 `.RData` 和 `.rds` 扩展名之间有什么区别？

4.7 CSV 文件也是文本文件吗？

4.8 我们有多少种方式可以输入外部文件？

4.9 临时文件的用途是什么？

4.10 使用记事本生成一个包含以下数据的文本文件，并将其输入到 R 中。
-8.086741 10.011198 4.560525 -14.342503 -2.653048
6.417692 -4.150210 -4.595757 -7.924940 -11.585391

4.11 启动 Excel 生成一个文件，并将其保存为 CSV 格式。然后将该文件输入到 R 中。

4.12 生成 500 个从 1 到 500 的值，然后估计它们的均值和标准差。

4.13 使用 `c()` 函数生成一个包含值 1, 4, 5.2, 3, 100 以及从 1 到 23 的数据集。然后估计它们的最大值、最小值、均值、中位数和标准差。

4.14 使用 `rnorm()` 函数生成 300 个均值为 3，标准差为 2.5 的值。

4.15 使用 `help()` 函数查找有关 `rnorm()` 函数的更多信息。

4.16 使用 `help()` 函数查找与 `rt()` 函数相关的更多信息。这里，r 代表随机数，t 代表学生 t 分布。生成 500 个自由度为 24 的学生 t 分布的值。

4.17 就 `header` 特性而言，`read.csv()` 和 `read.table()` 之间有什么区别？

4.18 我们能否声称 `read.table()` 是 `read.csv()` 的通用版本？

4.19 使用 `scan()` 函数输入以下数据集。
12, 34, 33, 45, 55, 100, -1 和 10

4.20 前往雅虎财经 (http://finance.yahoo.com) 下载沃尔玛的历史价格数据并将其输入到 R 中。

4.21 我们生成了一个名为 ff.Rdata 的 R 数据集，其中包含两个数据集（分别名为 ff_monthly_factors 和 ff_daily_factors）。请在 http://datayyy.com/data_Ra/ff.Rdata 下载它，然后上传并探索其内容。

4.22 从 Fama-French 数据库下载动量因子。文件名为 F-F_momentum_Factor.zip。编写一个 R 程序来检索动量因子并将其保存为 R 数据集。

4.23 我们如何使用 `readLines()` 函数来查看未知的输入数据集？

4.24 在 http://datayyy.com/data_excel/benford.xlsx 下载 Excel 文件。假设该文件保存在 c://temp/ 下。执行以下几行代码后，我们得到一条错误消息。

```
>library(xlsx)
>infile<-'c://temp/benford.xlsx'
> x<-read.xlsx2(infile,1)
Error in read.xlsx2(infile, 1) :
Row with index startRow is EMPTY!Specify a different startRow value.
```

请解释原因。

4.25 `download.file()` 函数的用途是什么？

4.26 将 `download.file()` 函数应用于 Fama-French 3 因子 zip 文件，地址为 https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/F-F_Research_Data_Factors_TXT.zip

4.27 从 UCL 机器学习库下载名为 adult.data 的数据集。网站地址为 https://archive.ics.uci.edu/ml/machine-learning-databases/adult/。编写一个 R 程序来检索该数据。前几行如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_156_0.png)

4.28 在 http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html（Fama-French 教授的数据库）下载月度 Fama-French 3 因子时间序列，如下所示。

使用 R 进行数据输入

127

# Fama/French 3 因子 TXT CSV 详情

# Fama/French 3 因子 [周度] TXT CSV 详情

# Fama/French 3 因子 [日度] TXT CSV 详情

同时下载月度（上图中的第一行）和日度数据，然后编写一个 R 程序来检索下载的文本和 CSV 格式的数据。文本文件的前几行如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_157_0.png)

4.29 前往 SEC（美国证券交易委员会）网站 https://www.sec.gov/Archives/edgar/full-index/。顶部部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_157_1.png)

下载 2020 年第一季度的索引文件，可以是 company.idx 或 company.zip。编写一个 R 程序来处理该数据。顶部部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_157_2.png)

## 4.30 编写一个R程序，下载并处理名为crx.data的数据集，该数据集位于 https://archive.ics.uci.edu/ml/machine-learning-databases/credit-screening/。前几行数据如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_158_0.png)

下图显示了该数据集的名称。

![](img/0652452c78b72830466692f6bfd32d0d_158_1.png)

## 4.31* 编写一个R程序，使用关键词搜索内置数据集的名称。预期结果如下所示。

```
>searchBuiltInRData('sale')
ITEM
TITLE
2 BJsales Sales Data with Leading Indicator
3 BJsales.lead (BJsales) Sales Data with Leading Indicator
```

注意：* 表示难题。学生可以跳过这些问题，在阅读更多章节后再回来解决。

## 4.32* 与上一题（4.31）类似，基于位于 http://datayyy.com/data_R/dataRpackages.RData 的数据集，编写一个R程序，通过关键词进行搜索。

## 4.33 下载加拿大与美国之间的汇率，数据来自 https://fred.stlouisfed.org/series/EXCAUS。如果美国是本国，原始数据采用间接标价法（1美元兑换等值加元）。将其转换为直接标价法（1加元兑换等值美元）。

直接标价法 = 1 / 间接标价法

## 4.34 从下面所示的网站，我们可以找到以下表格。
http://christianrubba.com/cran/htmltab/vignette/Demography%20of%20the%20United%20Kingdom%20-%20Wikipedia.html,
以下是根据2014年和2015年英国国家统计局（ONS）估计数据得出的英国60个最大的外国出生群体。

| 出生国家 | 2014年估计人口[38] | 2015年估计人口[39] |
| :--- | :--- | :--- |
| 英国 | 54,786,000 | 55,642,000 |
| 波兰 | 790,000 | 831,000 |
| 印度 | 793,000 | 795,000 |
| 巴基斯坦 | 523,000 | 503,000 |
| 爱尔兰共和国 | 383,000 | 382,000 |

下载该表格并编写一个R程序来检索它。

## 4.35 假设我们有以下数据。
1,2
3,4
以下代码有什么问题？

```
> x<-read.csv("clipboard")
> x
  X1 X2
1  3  4
```

## 4.36 对于一个输入文件，我们有5行用于解释数据集；例如它何时生成、数据来源以及几个数据项的定义。这部分通常称为表头。这个表头与 `read.csv()` 和 `read.table()` 函数中的 `header` 变量有什么关系？

## 4.37 以下代码有什么问题？

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"ff3Monthly.RData")
> a<-readRDS(url(infile))
Error in readRDS(url(infile)) : unknown input format
```

## 第5章

# 使用R进行简单数据操作

### 引言

在本章中，我们将讨论使用R操作数据的几种方法。首先，我们给出标量、向量和矩阵的定义。然后，我们展示如何查看数据集的前几行和后几行，如何选择列和行，如何按升序或降序对数据排序，如何按两个变量排序，如何使用公共变量合并两个数据集等。本章将涵盖以下主题：

- 标量、向量（行和列）以及矩阵的定义
- 使用 `head()` 和 `tail()` 函数查看前几行和后几行
- `sort()` 与 `x[order(x[,1]),]` 的比较
- 按两列（变量）对数据集排序
- `summary()` 和 `typeof()` 函数
- `dim()`、`nrow()` 和 `ncol()` 函数
- `rbind()` 与 `cbind()` 函数，以及回收规则
- `data.frame()`、`rownames()` 和 `colnames()` 函数
- `as.matrix()` 和 `is.matrix()` 函数
- `matrix()` 与 `data.frame()` 函数的比较
- 从列表到数据框
- `merge()` 和 `apply()` 函数

## 5.1 标量、向量和矩阵

标量只有一个数据点，例如 `x<-10`。向量是一行或一列值，而矩阵是二维的，有n行和m列。以下是几个例子。

```
> a<-10          # a 是一个标量
> b<-1:20        # b 是一个向量
> d<-c(1:10,4,5)       # d 是一个向量
> e<-matrix(1:10,2,5)  # e 是一个矩阵：
                       #  2行5列
```

在上面的例子中，变量a是标量，b和d都是向量，而e是矩阵。

```
> d
 [1]  1  2  3  4  5  6  7  8  9 10  4  5
> e
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    3    5    7    9
[2,]    2    4    6    8   10
```

## 5.2 变量的类型

要查找变量或数据集的类型，我们使用 `typeof()` 函数。

```
> x<-1:5
> typeof(x)
[1] "integer"
> x<-'I love apples'
> typeof(x)
[1] "character"
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"ff3Monthly.RData")
> a<-load(url(infile))
> a
[1] ".x"
> typeof(.x)
[1] "list"
```

在上面的代码中，从a的值我们知道底层数据是 `.x`。要查看前几行和后几行，我们使用 `head()` 和 `tail()` 函数。

```
> head(.x,2)
          DATE MKT_RF    SMB    HML     RF
1 1926-07-01  0.0296 -0.0230 -0.0287 0.0022
2 1926-08-01  0.0264 -0.0140  0.0419 0.0025
> tail(.x,2)
            DATE MKT_RF    SMB    HML     RF
1127 2020-05-01  0.0558  0.0247 -0.0495 0.0001
1128 2020-06-01  0.0245  0.0256 -0.0203 0.0001
```

要获取其维度，我们可以应用 `dim()`、`nrow()` 和 `ncol()` 函数。

```
> dim(.x)
[1] 1128    5
> nrow(.x)
[1] 1128
> ncol(.x)
[1] 5
```

`dim()` 函数显示两个维度，`nrow()` 显示行数，而 `ncol()` 显示列数。请注意，加载上述数据集时，行数可能与上面的1128不同，因为我们持续更新此数据集。下表列出了不同类型的变量及其定义和几个示例。

表5.1 变量的类型

| 名称 | 示例 | 维度 |
| --- | --- | --- |
| 标量 | >x<-10 | > x<-10
> length(x)
[1] 1 |
| 向量 | >y<-c(0.1,0.34,0.98)
>x<-1:20
>t<-seq(1,10,by=0.5) | > x<-seq(1,50,2.34)
> length(x)
[1] 21 |
| 矩阵 | > x<-1:100
> y<-matrix(x,2,50) | > x<-matrix(0,3,2)
> dim(x)
[1] 3 2 |
| 列表 | > x<-list(c(1,2,3),1:20,4) | > x<-list(c(1,2,3),1:20,4)
> length(x)
[1] 3 |
| 因子 | > x<-c(1,2,4,1,1,1,2)
> y<-as.factor(x)
> y
[1] 1 2 4 1 1 1 2
Levels: 1 2 4 | > length(x)
[1] 7
> levels(y)
[1] "1" "2" "4" |

## 5.3 get(load(url(infile))) 的组合

由于这个主题之前已经讨论过，我们通过一个简单的例子将其作为简单的复习。

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path,"ff3Monthly.RData")
>data<-get(load(url(infile)))
> head(data,3)
```

| DATE | MKT_RF | SMB | HML | RF |
|---|---|---|---|---|
| 1 1926-07-01 | 0.0296 | -0.0230 | -0.0287 | 0.0022 |
| 2 1926-08-01 | 0.0264 | -0.0140 | 0.0419 | 0.0025 |
| 3 1926-09-01 | 0.0036 | -0.0132 | 0.0001 | 0.0023 |

## 5.4 head() 和 tail() 函数

当一个数据集有很多行（或观测值）时，查看前几行和后几行是一个好主意。在这些情况下，我们可以应用 `head()` 和 `tail()` 函数。首先，让我们看一个名为 titanic.RData 的数据集。代码和相关输出如下所示。

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path,"titanic.RData")
>a<-load(url(infile))
>a
 [1] .x
```

R代码表明 titanic.RData 数据集中包含的变量名是 `.x`（x前面有一个点）。

```
> head(.x)
  CLASS   AGE GENDER SURVIVED
1 First Adult   Male      Yes
2 First Adult   Male      Yes
3 First Adult   Male      Yes
4 First Adult   Male      Yes
5 First Adult   Male      Yes
6 First Adult   Male      Yes
```

对于 `head()` 函数，我们可以输入第二个值来表示条目数量，如下所示。

```
> head(.x,2)
  CLASS   AGE GENDER SURVIVED
1 First Adult   Male      Yes
2 First Adult   Male      Yes
```

`tail()` 函数也是如此。

```
> tail(.x,2)
      CLASS   AGE GENDER SURVIVED
2200   Crew Adult Female       No
2201   Crew Adult Female       No
```

另一方面，如果目标数据集位于您的个人计算机本地，例如在 c:/temp/ 目录下，我们就不使用 `url()` 函数。为了说明这一点，我们首先从 http://datayyy.com/data_R/titanic.RData 下载上述数据集。假设数据集保存在 c://temp/ 下。然后，我们发出以下代码来加载它。

```
> load("c://temp/titanic.RData")
```

## 5.5 is.vector() 和其他类似函数

`is.vector()` 函数和其他类似函数可用于识别变量是向量、矩阵、整数还是其他指定类型。

```
> x<-1:10
> is.vector(x)
[1] TRUE
> is.matrix(x)
[1] FALSE
> is.integer(x)
[1] TRUE
> is.list(x)
[1] FALSE
> is.real(x)
[1] FALSE
```

再看几个例子。

```
> is.character(2)
[1] FALSE
> is.numeric("Hi")
[1] FALSE
> x<-c(1,2,4,1,1,1,2)
> y<-as.factor(x)
> is.factor(y)
[1] TRUE
```

要找出所有以 "is." 开头的内置函数，我们可以应用 `apropos()` 函数，例如：`apropos('^is\.')`。在这种情况下，脱字符 `^` 表示字符串的前缀。双反斜杠和点表示一个真正的点字符，因为在R中，单个点（.）表示任何符号。在第11章：简单字符串操作中，我们将在讨论字符串变量处理时更详细地解释输入。相关输出如下所示。

> apropos('^is\.')

[1] "is.array"          "is.atomic"         "is.call"
[4] "is.character"      "is.complex"        "is.data.frame"
[7] "is.double"         "is.element"        "is.empty.model"
[10] "is.environment"    "is.expression"     "is.factor"
[13] "is.finite"         "is.fractions"      "is.function"
[16] "is.infinite"       "is.integer"        "is.language"
[19] "is.leaf"           "is.list"           "is.loaded"
[22] "is.logical"        "is.matrix"         "is.mts"
[25] "is.na"             "is.na.data.frame"  "is.na.numeric_version"
[28] "is.na.POSIXlt"     "is.na<-"           "is.na<-.default"
[31] "is.na<-.factor"    "is.na<-.numeric_version" "is.name"
[34] "is.nan"            "is.null"           "is.numeric"
[37] "is.numeric.Date"   "is.numeric.difftime" "is.numeric.POSIXt"
[40] "is.numeric_version" "is.object"        "is.ordered"
[43] "is.package_version" "is.pairlist"      "is.primitive"
[46] "is.qr"             "is.R"              "is.raster"
[49] "is.raw"            "is.recursive"      "is.relistable"
[52] "is.single"         "is.stepfun"        "is.symbol"
[55] "is.table"          "is.ts"             "is.tskernel"
[58] "is.unsorted"       "is.vector"

下面，当点号前的两个反斜杠被省略时，输出结果如下所示。

> apropos('^is.')

[1] "is.array"          "is.atomic"         "is.call"
[4] "is.character"      "is.complex"        "is.data.frame"
[7] "is.double"         "is.element"        "is.empty.model"
[10] "is.environment"    "is.expression"     "is.factor"
[13] "is.finite"         "is.fractions"      "is.function"
[16] "is.infinite"       "is.integer"        "is.language"
[19] "is.leaf"           "is.list"           "is.loaded"
[22] "is.logical"        "is.matrix"         "is.mts"
[25] "is.na"             "is.na.data.frame"  "is.na.numeric_version"
[28] "is.na.POSIXlt"     "is.na<-"           "is.na<-.default"
[31] "is.na<-.factor"    "is.na<-.numeric_version" "is.name"
[34] "is.nan"            "is.null"           "is.numeric"
[37] "is.numeric.Date"   "is.numeric.difftime" "is.numeric.POSIXt"
[40] "is.numeric_version" "is.object"        "is.ordered"
[43] "is.package_version" "is.pairlist"      "is.primitive"
[46] "is.qr"             "is.R"              "is.raster"
[49] "is.raw"            "is.recursive"      "is.relistable"
[52] "is.single"         "is.stepfun"        "is.symbol"
[55] "is.table"          "is.ts"             "is.tskernel"
[58] "is.unsorted"       "is.vector"         "isa"
[61] "isatty"            "isBaseNamespace"   "isClass"
[64] "isClassDef"        "isClassUnion"      "isDebugged"
[67] "isGeneric"         "isGroup"           "isGrammarSymbol"
[70] "isGroup"           "isIncomplete"      "islands"
[73] "isNamespace"       "isNamespaceLoaded" "ISOdate"
[76] "ISOdatetime"       "isODBC"            "isOpen"
[79] "isoreg"            "isR"               "isRestart"
[82] "isRMethod"         "isRstdGeneric"     "isSealed"
[85] "isSealedClass"     "isSymmetric"       "isSeekable"
[88] "isSymmetric.matrix" "isTRUE"           "isTRUE"
[91] "isVirtualClass"    "isXS3Class"

例如，上面列表中名为 `isTrue` 的函数不会出现在第一个列表中，因为其名称中缺少一个点号。

## 5.6 summary() 函数

要获取关于数据集的更多信息，可以使用 `summary()` 函数。

```
> x<-1:500
> summary(x)
  Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  1.0   125.8   250.5   250.5   375.2   500.0
```

从上面的输出中，我们知道了数据集的最小值、最大值、中位数以及第一/第三四分位数。下面的案例使用了 Covid19 数据集。

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"covid19.RData")
> x<-get(load(url(infile)))
> summary(x)
```

```
> summary(x)
       ISO3           COUNTRY           DATE      
 CHN  : 132   China          : 132   Min.   :2020-01-11  
 THA  : 130   Thailand       : 130   1st Qu.:2020-03-24  
 JPN  : 129   Japan          : 129   Median :2020-04-13  
 KOR  : 124   Republic of Korea: 124   Mean   :2020-04-10  
 USA  : 123   United States of America: 123   3rd Qu.:2020-05-02  
 NPL  : 120   Nepal          : 120   Max.   :2020-05-21  
 (Other):15784 (Other)        :15784                      
    NEWCASE          CUMCASE          NEWDEATH         CUMDEATH   
 Min.   :-2461.0   Min.   :      1   Min.   :-1696.00   Min.   :    0.0  
 1st Qu.:    0.0   1st Qu.:     16   1st Qu.:    0.00   1st Qu.:    0.0  
 Median :    4.0   Median :    147   Median :    0.00   Median :    3.0  
 Mean   :  295.8   Mean   :   9265   Mean   :   19.54   Mean   :  606.8  
 3rd Qu.:   54.0   3rd Qu.:   1421   3rd Qu.:    1.00   3rd Qu.:   30.0  
 Max.   :45194.0   Max.   :1501876   Max.   : 5475.00   Max.   :90203.0
```

`unique()` 函数可用于找出所有唯一的3字母国家代码（即 ISO3）。

```
> countries<-unique(x$ISO3)
> length(countries)
[1] 216
```

```
> countries
 [1] AFG ALB DZA AND AGO AIA ATG ARG ARM ABW AUT AZE BHS BHR BGD BRB BLR
 [19] BEL BLZ BEN BMU BTN BOL BES BIH BWA BRA VGB BRN BGR BFA BDI CPV KHM CMR
 [37] CAN CYM CAF TCD CHL CHN COL COM COG CRI CIV HRV CUB CUW CYP CZE COD DNK
 [55] DJI DMA DOM ECU EGY SLV GNQ ERI EST SWZ ETH FLK FRO FJI FIN FRA GUF PYF
 [73] GAB GMB GEO DEU GHA GIB GRC GRL GRD GLP GUM GTM GGY GIN GNB GUY HTI VAT
 [91] HND HKG HUN ISL IND IDN IRN IRQ IRL IMN ISR ITA JAM JPN JOR KAZ KEN KIR
 [109] XKW KWT KGZ LAO LVA LBN LSO LBR LIE LTU LUX MDG MWI MYS MDV MLI MLT
 [127] MTQ MRT MUS MYT MEX MCO MNG MNE MSR MAR MOZ MMR NAM NPL NLD NCL NZL NIC
 [145] NER NGA MKD MNP NOR PSE OMN PAK PAN PNG PRY PER PHL POL PRT PRI QAT KOR
 [163] MDA REU ROU RUS RWA BLM KNA LCA MAF SPM VCT SMR STP SAU SEN SRB SYC SYE
 [181] SGP SVK SVN SOM ZAF SSD ESP LKA SDN SUR SWE CHE SYR TJK THA GBR TLS
 [199] TGO TTO TUN TUR TCA UGA UKR ARE TZA USA VIR URY UZB VEN VNM YEM ZMB ZWE
 216 Levels:  ABW AFG AGO AIA ALB AND ARE ARG ARM ATG AUS AUT AZE BDI BEL ... ZWE
 >
```

从上面的输出可以看出，总共有216个国家的数据。这个数据集可以用于一些很好的学期项目，例如 Balashov, Yan 和 Zhu (2020)。

## 5.7 ls() 与 ls(pattern="my_patter")

正如我们在前面章节中提到的，`ls()` 函数用于列出所有对象。有时，我们有太多的函数和对象。假设我们有包含 'my' 的函数和/或变量。因此，我们可以将 'my' 指定为关键词，例如 `ls(pattern="my")` 来列出这些对象。

```
> x<-1:5
> my_triple<-function(x)3*x
> my_pv<-function(fv,r,n)fv/(1+r)^n
> ls(pattern='my')
 [1] "my_triple" "my_pv"
```

如有必要，我们可以指定关键词是位于这些对象的开头还是结尾。让我们为此案例生成几个变量。

```
> myY<-10
> Xmy<-2
> Ymy<-20
> ls(pattern="my")
 [1] "myX" "myY" "Xmy" "Ymy"
```

对于名称的前缀，我们使用 `^my`。

```
> ls(pattern="^my")
 [1] "myX" "myY"
```

对于名称的后缀，我们使用 `my$`。

```
> ls(pattern="my$")
 [1] "Xmy" "Ymy"
```

在*第11章：使用R进行简单的字符串操作*中，我们将介绍更多与字符串操作相关的概念和技术。

## 5.8 length() 与 dim()

对于向量，我们使用 `length()` 函数来找出其值的数量（长度），而使用 `dim()` 函数来找出矩阵的维度。

```
> x<--11:8   # negative eleven -11
> length(x)
[1] 20       # there are 20 values
> y<-matrix(x,4,5)
> dim(y)
[1] 4 5      # dimensions of y are 4 by 5
```

对向量应用 `dim()` 的输出是 NULL，而对矩阵应用 `length()` 函数的结果是行数和列数的乘积，如下所示。

```
> x<-1:20
> dim(x)
NULL
> y<-matrix(x,4,5)
> length(y)
[1] 20
```

## 5.9 cbind() 函数

我们可以使用 `cbind()` 函数将两个向量（列）组合成一个矩阵。请看下面的示例。

```
> x<-1:7
> y<-2:8
> a<-cbind(x,y)
> a
  x y
[1,] 1 2
[2,] 2 3
[3,] 3 4
[4,] 4 5
[5,] 5 6
```

添加一个常量变量很简单。

```
> x<-1:5
> cbind(20,x)
     x
[1,] 20 1
[2,] 20 2
[3,] 20 3
[4,] 20 4
[5,] 20 5
```

矩阵的所有值只包含一种数据类型，因此当我们使用 `cbind()` 函数且其中一列是字符型时，所有其他列都将被转换为字符型变量。

```
> x<-1:5
> cbind("ibm",x)
     x
[1,] "ibm" "1"
[2,] "ibm" "2"
[3,] "ibm" "3"
[4,] "ibm" "4"
[5,] "ibm" "5"
```

`rbind()` 函数也具有这种只包含单一数据类型的特性。要组合不同的数据类型并保留其原始类型，一个好的解决方案是使用 `data.frame()` 函数，这将在本章后面讨论。

## 5.10 回收规则

当一个向量比另一个向量短时，底层软件会回收较短向量的值。

```
> x<-1:5
> y<-c(0.2,0.3)
> cbind(x,y)
  x   y
[1,] 1 0.2
[2,] 2 0.3
[3,] 3 0.2    # 第二次回收
[4,] 4 0.3    # 第二次回收
[5,] 5 0.2    # 第三次回收
Warning message:
In cbind(x, y) :
  number of rows of result is not a multiple of vector length(arg 2)
```

在上面的例子中，我们看到了一条警告信息。然而，当长向量的长度恰好是短向量长度的 n（整数）倍时，警告信息就会消失。

```
> y<-1:6
> x<-2:3
> data.frame(x,y)
  x y
1 2 1
2 3 2
3 2 3
4 3 4
5 2 5
6 3 6
```

这种特性应被视为此类操作的一个缺陷，因此我们设计了一个章末问题，要求学生设计一个更好的函数。你可以将其命名为 `cbind2()`。

## 5.11 将向量转换为矩阵

下面，我们首先生成一个向量，然后将其转换为矩阵。

```
> x<-1:100
> y<-matrix(x,5,20) # 50：行数，20：列数
```

我们应该注意这些值是按列还是按行优先填充矩阵的。由于 x 的值从 1, 2, 3 一直到 100，我们可以通过打印前几行来查看矩阵的排列方式。

```
> x<-1:100
> y<-matrix(x,50,5)
> dim(y)
[1] 20 5
> head(y)
     [,1] [,2] [,3] [,4] [,5]
[1,]    1   21   41   61   81
[2,]    2   22   42   62   82
[3,]    3   23   43   63   83
[4,]    4   24   44   64   84
[5,]    5   25   45   65   85
[6,]    6   26   46   66   86
```

显然，默认设置是按列优先，即我们“填充”第一列、第二列，依此类推，直到最后一列。要按行填充值，我们通过 `byrow=T` 指定输入，其中 T 代表 TRUE。“按行”意味着我们填充第一行、第二行，依此类推，直到最后一行。这证实了默认设置是 `byrow=F`。

```
> y<-matrix(x,20,5,byrow=T)
> head(y)
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    2    3    4    5
[2,]    6    7    8    9   10
[3,]   11   12   13   14   15
[4,]   16   17   18   19   20
[5,]   21   22   23   24   25
[6,]   26   27   28   29   30
```

要生成一个所有元素为零的矩阵（n 行 m 列），我们使用以下代码。

```
> x<-matrix(0,5,3)
> x
     [,1] [,2] [,3]
[1,]    0    0    0
[2,]    0    0    0
[3,]    0    0    0
[4,]    0    0    0
[5,]    0    0    0
```

## 5.12 通过 `colnames()` 添加列名

给列赋予有意义的名称是一种良好的编程实践。这种做法使我们的数据操作更加方便。当我们有多个列时，这一点尤其重要。

```
> x<-1:5
> y<-rnorm(5)       # 假设这些是收益率
> z<-cbind(x,y)
> z
     x          y
[1,] 1  0.7108900
[2,] 2  1.2676018
[3,] 3 -0.1431511
[4,] 4 -0.5150289
[5,] 5  1.4828912
> colnames(z)<-c("date","ret")
> z
  date        ret
[1,]    1  0.7108900
[2,]    2  1.2676018
[3,]    3 -0.1431511
[4,]    4 -0.5150289
[5,]    5  1.4828912
```

输入一组带名称的变量（`header=T`）后，我们可以使用美元符号（`$`）来引用特定的列。假设我们有以下三行。

```
date time
1    2
3    4
```

我们复制上面的三行，并执行以下单行代码。

```
> k<-read.table('clipboard', header=T)
> k
  date time
1    1    2
2    3    4
```

要调用名为“date”的列，我们可以使用以下方法。

```
> k$date
[1] 1 3
```

## 5.13 从矩阵中获取行/列

假设 x 是一个矩阵。首先使用 `head()`、`tail()`、`summary()`、`length()` 或 `dim()` 函数来了解变量的结构，以获取有关此特定数据集的基本知识，这是一个好主意。要获取特定的列，我们可以通过切片数据集来指定它们。

```
> y1<-x[,1]       # 获取第1列
> y2<-x[,3:5]     # 获取第3到第5列
```

类似地，我们也可以选择特定的行。

```
> y3<-x[1:100,3:5] # 第1到第100行
                    # 第3到第5列
```

## 5.14 检索值的子集

下面，我们首先生成20个随机数。`set.seed()` 函数用于确保不同的用户/学生在使用相同的种子时获得相同的随机数集。

```
> set.seed(12345)
> x<-rnorm(20)
> x
 [1]  0.5855288  0.7094660 -0.1093033
 [4] -0.4534972  0.6058875 -1.8179560
 [7]  0.6300986 -0.2761841 -0.2841597
[10] -0.9193220 -0.1162478  1.8173120
[13]  0.3706279  0.5202165 -0.7505320
[16]  0.8168998 -0.8863575 -0.3315776
[19]  1.1207127  0.2987237
>
```

如果我们计划选择所有非负值，我们使用以下代码。

```
> y<-x[x>0]
> y
 [1] 0.5855288 0.7094660 0.6058875
 [4] 0.6300986 1.8173120 0.3706279
 [7] 0.5202165 0.8168998 1.1207127
[10] 0.2987237
>
```

上面的代码可以看作两个步骤：

```
>b<-x>0
> b
 [1]  TRUE  TRUE FALSE FALSE  TRUE
 [6] FALSE  TRUE FALSE FALSE FALSE
[11] FALSE  TRUE  TRUE  TRUE FALSE
[16]  TRUE FALSE FALSE  TRUE  TRUE
> x[b]
[1] 0.5855288 0.7094660 0.6058875
[4] 0.6300986 1.8173120 0.3706279
[7] 0.5202165 0.8168998 1.1207127
[10] 0.2987237
>
```

## 5.15 行名

通常，我们只关心列名。偶尔，我们可以使用行名来检索数据。在下面的例子中，我们使用行名来分隔不同公司的数据。或者，我们可以添加一个名为“firm”的额外列来完成相同的任务。

```
> x<-c(1,2,3,4)
> y<-c(0.23,0.14,-0.11,0.55)
> z<-cbind(x,y)
> z
     x    y
[1,] 1  0.23
[2,] 2  0.14
[3,] 3 -0.11
[4,] 4  0.55
> rownames(z)<-c('firm1','firm2','firm3','firm4')
> z
       x    y
firm1 1  0.23
firm2 2  0.14
firm3 3 -0.11
firm4 4  0.55
```

## 5.16 将列表转换为矩阵

在下面的例子中，我们首先下载 Fama-French 历史月度三因子数据。然后我们将其转换为矩阵。

```
>path<-'http://datayyy.com/data_csv/'
>infile<-paste0(path,'ff3Monthly.csv')
>a<-read.csv(infile)
>typeof(a)
[1] "list"
>b<-as.matrix(a)
>typeof(b)
[1] "double"
>is.matrix(b)
[1] TRUE
```

## 5.17 `sort()` 函数

`sort()` 函数可用于对数据集进行排序。最简单的例子如下所示。

```
> x<-c(1,2,-5,0,10,-2)
> sort(x)
[1] -5 -2  0  1  2 10
```

默认顺序是升序，即从最小值到最大值。要降序排列，我们指定 `decreasing = T` 作为输入。

```
> b<-sort(x, decreasing = T)
> b
[1] 10  2  1  0 -2 -5
```

或者，我们可以使用 `rev()` 函数，如下所示。

```
> d<-sort(x)
> rev(d)
[1] 10  2  1  0 -2 -5
```

## 5.18 `order()` 函数

下面，我们首先使用 `rnorm()` 函数生成一个数据集。`set.seed()` 函数用于确保如果使用相同的随机种子，我们的结果可以被复制。在下面的例子中，使用了 111。

```
> set.seed(111)
> x<-matrix(rnorm(100),20,5)
> head(x)
         [,1]       [,2]       [,3]       [,4]       [,5]
[1,]  0.5996197  0.6889255  0.67444669  0.3616466 -1.29349098
[2,] -1.1603295  2.3537165  0.63592054 -0.4729606 -0.04689771
[3,]  0.4390934 -1.0150977 -0.61297039  0.9448937 -0.63499627
[4,]  0.2048537  0.2909775  0.41489135  0.9064022 -0.21770227
[5,] -0.6991813  1.5653261  0.87734337  0.4717737 -1.57484166
[6,] -0.9266257 -0.8471184  0.02115758  0.3894999 -0.27750315
>
```

如果我们计划通过第一列对名为 x 的数据集进行排序，我们可以应用 `order()` 函数，如下所示。

```
> y<-x[order(x[,1]),]
```

## 5.19 按两个变量排序

假设我们有以下数据集，并计划先按第一列排序，再按第二列排序。

```
2 6 10
2 2 6
1 2 7
1 3 8
4 5 9
3 1 5
```

我们首先打开记事本并输入上述数据，然后使用 `read.table('clipboard')` 命令将其读入变量 `x`。

```
> x<-read.table('clipboard')
> x
  V1 V2 V3
1  2  6 10
2  2  2  6
3  1  2  7
4  1  3  8
5  4  5  9
6  3  1  5
```

按两列对数据框进行排序的通用格式如下。

```
df[order(df$v1, df$v2), ]
```

其中 `v1` 和 `v2` 是两个列名。假设我们有一个名为 `x` 的数据集，它有两个名为 `a` 和 `b` 的列。

```
y<-x[order(x$a, x$b), ]
```

以下是完整的代码。

```
> x[order(x$v1,x$v2), ]
```

```
  V1 V2 V3
3  1  2  7
4  1  3  8
2  2  2  6
1  2  6 10
6  3  1  5
5  4  5  9
```

对于上述输出，行名 3、4、2、1、6 和 5 是基于原始顺序的，对于一个新的排序数据集来说看起来有些奇怪。因此，我们可以将数据的行名赋值为 `NULL`。

```
> y<-x[order(x$V1,x$V2),]
> rownames(y)<-NULL
> y
  V1 V2 V3
1  1  2  7
2  1  3  8
3  2  2  6
4  2  6 10
5  3  1  5
6  4  5  9
```

## 5.20 使用 rbind() 按行合并两个矩阵

下面的例子展示了如何使用 `rbind()` 函数按行合并两个数据集。

```
> a<-c(1,2,3,4,5,6)
> b<-c(2,3.3,3.5,4.2,5.5,6.4)
> a
[1] 1 2 3 4 5 6
> b
[1] 2.0 3.3 3.5 4.2 5.5 6.4
> d<-rbind(a,b)
> d
     [,1] [,2] [,3] [,4] [,5] [,6]
a    1    2.0  3.0  4.0  5.0  6.0
b    2    3.3  3.5  4.2  5.5  6.4
```

## 5.21 data.frame() 函数

数据框是 R 中最常用的数据类型之一，它是一种更通用的类型，称为“列表”的一部分。假设我们有以下输入。

```
ticker year return
    ibm 1990 0.01
    ibm 1991 0.04
```

由于这三列具有不同的类型（字符型、整数型和实数型），我们不能将这三列合并成一个矩阵，因为这会“强制”所有列具有相同的格式类型，即字符型。在这种情况下，数据框是更好的选择。

```
> x<-c(1990,0.01,1991,0.04)
> y<-matrix(x,2,2,byrow=T)
> z<-data.frame("ibm",y)
> colnames(z)<-c("ticker","year","ret")
> z
  ticker year  ret
1    ibm 1990 0.01
2    ibm 1991 0.04
```

一个列表可以由数值向量、逻辑向量、矩阵、复数向量、字符数组或函数组成；因此，其组成部分不必是相同的模式或类型。不同组成部分的长度可以不同。以下两行代码是等价的。

```
> x<-matrix(1:10,5,2)        # 默认按列填充
> x<-matrix(1:10,5,2,byrow=T) # 按行填充
```

要将上述矩阵转换为数据框（并添加一个额外的 ticker 列），我们有以下 R 代码。

```
> x<-matrix(1:10,5,2,byrow=T)
> ibm<-data.frame('ibm',x) # 将一个字符串与一个矩阵合并
> ibm
  X.ibm. X1 X2
1    ibm  1  2
2    ibm  3  4
3    ibm  5  6
4    ibm  7  8
5    ibm  9 10
```

## 5.22 添加列名：colnames()

我们可以使用 `colnames()` 函数为列添加名称，并使用 `var$colName` 来引用单个列。

```
> y<-data.frame('ibm',matrix(0:9,5,2))
> colnames(y)<-c("ticker","year","ret")
> y$ticker
[1] ibm ibm ibm ibm ibm
Levels: ibm
```

## 5.23 合并两个数据框

使用 `rbind()` 函数，我们可以按行合并两个数据集，即一个放在另一个之上。成功操作的关键是两个数据集具有相同的列名和格式。

```
> x<-matrix(1:10,5,2,byrow=T)
> ibm<-data.frame('ibm',x) # 将其转换为数据框
> ibm
  X.ibm. X1 X2
1    ibm  1  2
2    ibm  3  4
3    ibm  5  6
4    ibm  7  8
5    ibm  9 10
> y<-matrix(11:20,5,2,byrow=T)
> wmt<-data.frame('wmt',y)
> final<-rbind(ibm,wmt)
Error in match.names(clabs, names(xi)) :
  names do not match previous names
```

上述错误消息告诉我们这两个数据集的列名不匹配。以下两行代码证实了这种不一致性。

```
> head(ibm,1)
  X.ibm. X1 X2
1    ibm  1  2
> head(wmt,1)
  X.wmt. X1 X2
1    wmt 11 12
```

因此，我们只需使用 `colnames()` 函数为这两个数据集分配相同的列名，如下所示。

```
> colnames(ibm)<-c("Firm","V1","V2")
> colnames(wmt)<-c("Firm","V1","V2")
> final<-rbind(ibm,wmt)
> final
   Firm V1 V2
1   ibm  1  2
2   ibm  3  4
3   ibm  5  6
4   ibm  7  8
5   ibm  9 10
6   wmt 11 12
7   wmt 13 14
8   wmt 15 16
9   wmt 17 18
10  wmt 19 20
```

## 5.24 Combine 与 merge

这里，我们简要解释在本书（课程）背景下 *combine* 和 *merge* 的主要区别。假设我们有两个数据集：A 有 n1 行和 m1 列（n1 乘 m1），而 B 有 n2 行和 m2 列。我们使用以下情况来展示差异。

情况 #1：当按列合并两个数据集时，我们最终得到 m1+m2 列。
情况 #2：当按第一列合并两个数据集时，我们最终得到 m1+m2-1 列，因为原始数据集的第一列是相同的。当基于两列合并两个数据集时，我们最终得到 m1+m2-2 列。
情况 #3：当按行合并两个数据集时，我们最终得到 n1+n2 行。
情况 #4：我们很少按行合并两个数据集，因此我们将不详细讨论这种情况。

在接下来的几节中，我们将更详细地说明这些情况。

## 5.25 四种合并类型

合并两个数据集时，我们有四种类型：内连接、左连接、右连接和外连接。假设我们有两个名为 A 和 B 的数据集。数据集 A 有 n1 个观测值，B 有 n2 个观测值，它们共享 n3 个观测值（n3<=n1 且 n3<=n2）。基于 A 和 B，下表显示了这四种类型的定义。

表 5.2：四种合并类型

| 合并类型 | 说明 | 合并后数据集中的条目数 |
| :--- | :--- | :--- |
| 内连接 | 如果在 A 和 B 中 | n3 |
| 左连接 | 如果在 A 中 | n1 |
| 右连接 | 如果在 B 中 | n2 |
| 外连接 | 如果在 A 或 B 中 | n1+n2-n3 |

这里有一个非常简单的例子。John Doe 教授正在教授两门课程：DANL100（数据分析编程）和 FNCE316（国际金融）。DANL100 有 100 名学生，而 FNCE316 有 30 名学生。在这些学生中，有 10 名学生同时注册了这两门课。假设 DANL100 是第一个数据集。当合并这两个数据集时，我们有以下 4 种结果。

表 5.3：两门课程：DANL100 和 FNCE316

| 合并类型 | 条件 | 学生人数 |
| :--- | :--- | :--- |
| 内连接 | 如果在两门课中 | 10 |
| 左连接 | 如果在 DANL100 中 | 100 |
| 右连接 | 如果在 FNCE316 中 | 30 |
| 外连接 | 如果在任一课程中 | 120 |

## 5.26 merge() 函数

要合并两个数据集，可以应用 `merge()` 函数。使用此函数的最简单形式是当两个数据集共享一个唯一变量时。首先，让我们生成两个名为 `a` 和 `b` 的数据集，如下所示。

```
> path<-"http://datayyy.com/data_csv/"
> infile1<-paste0(path,"merge1.csv.txt")
> a<-read.csv(infile1)
> infile2<-paste0(path,"merge2.csv.txt")
> b<-read.csv(infile2)
> a
  ID data1
1  1    20
2  2    10
3  3    30
> b
  ID data2
1  2   0.2
2  3   0.4
3  4   0.5
4  5   0.6
```

基于以上两节，我们可以手动推断出四种合并情况。

```
> merge(a,b)          # 情况 #1：在 a 和 b 中
  ID data1 data2
1  2    10   0.2
2  3    30   0.4
> merge(a,b,all.x=T)  # 情况 #2：基于第一个数据集
  ID data1 data2
1  1    20    NA
2  2    10   0.2
3  3    30   0.4
> merge(a,b,all.y=T)  # 情况 #3：基于第二个数据集
  ID data1 data2
1  2    10   0.2
2  3    30   0.4
3  4    NA   0.5
4  5    NA   0.6
> merge(a,b,all=T)    # 情况 #4：在 a 或 b 中
  ID data1 data2
1  1    20    NA
2  2    10   0.2
3  3    30   0.4
4  4    NA   0.5
5  5    NA   0.6
```

对于情况 #1，由于 ID 为 2 和 3 的观测值都存在于这两个数据集中，因此它们的观测值将出现在合并后的数据集中。对于情况 #2，它是基于第一个数据集的。由于 ID=1 在第二个数据集中缺失，因此 data2 将有一个缺失值 NA。当使用 `help(merge)` 时，学生/读者可以获取主要的输入参数及其相关的默认值。

```
> help(merge)
```

## 5.27 R中的缺失值

R中的缺失值用NA表示。在下面的赋值代码中，我们将NA作为最后一个输入值。当应用`mean()`函数时，我们得到一个NA，这表明由于数据包含缺失值，我们无法计算出平均值。

```r
x <- c(1, 2, 3, NA)
> mean(x)
[1] NA
```

在下面的例子中，我们合并两个长度不同的数据集。如果我们不指定任何条件，我们将得到x和y的交集。

```r
> day1 <- 1:10
> day2 <- 5:20
> n1 <- length(day1)
> n2 <- length(day2)
> n1
[1] 10
> n2
[1] 16
> set.seed(123)
> data1 <- data.frame(day1, rnorm(n1))
> data2 <- data.frame(day2, rnorm(n2))
> colnames(data1) <- c("DATE", "DATA1")
> colnames(data2) <- c("DATE", "DATA2")
> merge(data1, data2)
  DATE      DATA1      DATA2
1    5  0.1292877  0.8377870
2    6  1.7150650  0.1533731
3    7  0.4609162 -1.1381369
4    8 -1.2650612  1.2538149
5    9 -0.6868529  0.4264642
6   10 -0.4456620 -0.2950715
```

然而，如果我们希望将x数据集与y进行左连接（即保留x的所有值），我们指定`all.x=T`，如下所示。在这种情况下，我们会看到添加了几个NA。

```r
> merge(data1, data2, all.x=T)
  DATE      DATA1      DATA2
1    1 -0.56047565         NA
2    2 -0.23017749         NA
3    3  1.55870831         NA
4    4  0.07050839         NA
5    5  0.12928774  0.8377870
6    6  1.71506499  0.1533731
7    7  0.46091621 -1.1381369
8    8 -1.26506123  1.2538149
9    9 -0.68685285  0.4264642
10  10 -0.44566197 -0.2950715
```

相反，要保留y的所有值进行右连接，如下所示。

```r
> merge(data1, data2, all.y=T)
  DATE      DATA1      DATA2
1    5  0.1292877  0.83778704
2    6  1.7150650  0.15337312
3    7  0.4609162 -1.13813694
4    8 -1.2650612  1.25381492
5    9 -0.6868529  0.42646422
6   10 -0.4456620 -0.29507148
7   11         NA  0.89512566
8   12         NA  0.87813349
9   13         NA  0.82158108
10  14         NA  0.68864025
11  15         NA  0.55391765
12  16         NA -0.06191171
13  17         NA -0.30596266
14  18         NA -0.38047100
15  19         NA -0.69470698
16  20         NA -0.20791728
```

那么，如何同时保留x和y的记录呢？我们可以使用`help(merge)`来查找。

## 5.28 na.omit()函数

我们的数据中包含缺失数据（如NA）是很常见的。删除这些缺失记录的一种方法是使用`na.omit()`函数。

```r
> x <- c(1, 2, 3, NA)
> length(x)
[1] 4
> mean(x)
[1] NA
> y <- na.omit(x)
> mean(y)
[1] 2
> length(y)
[1] 3
```

## 5.29 apply()函数

对于一个二维矩阵，我们可能需要按行或按列计算总和。对于这些场景，可以使用下面的`apply()`函数。该函数的第一个输入是数据集，第二个输入是条件。1用于行，2用于列。最后一个输入是函数名，例如`sum`（求和）和`sd`（标准差）。第一个例子如下所示。

```r
> x <- matrix(1:4, 2, 3)
> x
     [,1] [,2] [,3]
[1,]    1    3    1
[2,]    2    4    2
> apply(x, 1, sum)    # 1 for rows
[1] 5 8
> apply(x, 2, sum)    # 2 for columns
[1] 3 7 3
```

对于`apply(x, 1, sum)`，我们可以手动计算1、3和1的总和。下面是第二个应用。

```r
> data(occupationalStatus)
> x <- occupationalStatus
> x
```

| origin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| 1 | 50 | 19 | 26 | 8 | 7 | 11 | 6 | 2 |
| 2 | 16 | 40 | 34 | 18 | 11 | 20 | 8 | 3 |
| 3 | 12 | 35 | 65 | 66 | 35 | 88 | 23 | 21 |
| 4 | 11 | 20 | 58 | 110 | 40 | 183 | 64 | 32 |
| 5 | 2 | 8 | 12 | 23 | 25 | 46 | 28 | 12 |
| 6 | 12 | 28 | 102 | 162 | 90 | 554 | 230 | 177 |
| 7 | 0 | 6 | 19 | 40 | 21 | 158 | 143 | 71 |
| 8 | 0 | 3 | 14 | 32 | 15 | 126 | 91 | 106 |

使用1作为第二个输入，我们打算计算每一行的总和。

```r
> apply(x, 1, sum)
  1   2   3   4   5    6   7   8
129 150 345 518 156 1355 458 387
```

使用2作为第二个输入，我们打算计算每一列的总和。

```r
> apply(x, 2, sum)
  1   2   3   4   5    6   7   8
103 159 330 459 244 1186 593 424
```

## 5.30 attach()：使列可直接访问

从之前的描述中，我们知道可以使用`varName$columnName`来引用特定的列。然而，当需要引用多个列时，使用多个`var$`有时会非常繁琐。为了使我们的任务更方便，我们可以使用`attach()`函数使所有列都可直接访问。以下代码提供了一个示例。

```r
> path <- "http://datayyy.com/data_R/"
> infile <- paste0(path, "ff3Monthly.RData")
> load(url(infile))
> head(.x, 2)
        DATE MKT_RF    SMB    HML    RF
1 1926-07-01  0.0296 -0.0230 -0.287 0.0022
2 1926-08-01  0.0264 -0.0140  0.0419 0.0025
```

假设我们对DATE列感兴趣，我们使用以下代码来获取它。

```r
> dd <- .x$DATE
> head(dd)
[1] "1926-07-01" "1926-08-01" "1926-09-01" "1926-10-01" "1926-11-01" "1926-12-01"
```

`attach()`函数使这些列变量可用。

```r
> attach(.x)
The following objects are masked from .x (pos = 3):
    DATE, HML, MKT_RF, RF, SMB
```

由于DATE变量现在可用，我们可以直接使用它，如下所示。

```r
> head(DATE)
[1] "1926-07-01" "1926-08-01" "1926-09-01" "1926-10-01" "1926-11-01" "1926-12-01"
```

下面是另一个例子。

```r
> y <- data.frame('ibm', matrix(0:9, 5, 2))
> colnames(y) <- c("ticker", "year", "ret")
> ticker                       # not available
Error: object 'ticker' not found
> attach(y)
> ticker
[1] ibm ibm ibm ibm ibm
Levels: ibm
```

`attach()`函数的明显优势在于我们可以节省输入工作；因此，我们可以直接使用变量DATE，而不是`.x$DATE`。然而，这样做也有一些缺点：首先，其他程序员可能会困惑这个DATE变量来自哪里。换句话说，即使是程序员自己也很难记住这个DATE源自哪个数据集。其次，当不同数据集中存在同名变量时，就无法使用此函数。

`attach()`函数的反面是`detach()`函数，它将使这些变量不可直接访问。一个例子如下所示。

```r
> path <- "http://datayyy.com/data_R/"
> infile <- paste0(path, "ff3Monthly.RData")
> load(url(infile))
> attach(.x)
> head(DATE)
[1] "1926-07-01" "1926-08-01" "1926-09-01" "1926-10-01"
[5] "1926-11-01" "1926-12-01"
> detach(.x)
> head(DATE)
Error in head(DATE) : object 'DATE' not found
```

## 5.31 IBM的风险

在金融学中，我们有以下三种风险之间的关系：总风险、市场风险和公司特有风险。

总风险 = 市场风险 + 公司特有风险 (1)

对于总风险，我们使用收益率的标准差来衡量。下面，我们使用Excel和R基于IBM的历史月度数据来估计其总风险。步骤如下：

- 步骤1：在 https://finance.yahoo.com 下载IBM的月度数据
- 步骤2：估计其月度收益率
- 步骤3：使用`sd()`函数估计标准差
- 步骤4：使用以下公式将其年化：

σ_annual = sqrt(12) * σ_monthly (2)

下图显示了使用Excel得到的结果。

![](img/0652452c78b72830466692f6bfd32d0d_188_0.png)

基于月度收益率的标准差为0.06937，年化标准差为0.24031。R代码如下所示。

```r
> path <- "http://datayyy.com/data_csv/"
> infile <- paste0(path, "ibmMonthly.csv")
> x <- read.csv(infile)
> head(x, 2)
```

## 5.32 总结

在本章中，我们首先介绍了标量、向量和矩阵的定义，以及如何为这些类型的变量赋值。接着，我们讨论了使用R操作数据的方法，例如如何查看数据集的前几行和后几行，如何选择列/行，如何按升序或降序对数据排序，如何按两个变量排序，以及如何使用一个公共变量或不同的变量名合并两个数据集。

在下一章，*第6章：R循环、if else和if else if条件*，我们将首先讨论三种最常用的循环：for()循环、do()循环和while()循环。然后，我们将提及一些隐式循环。之后，我们将解释几种逻辑条件，如if、if else if等。

## 参考文献

Balashov, Vadim S., Xiaodi Zhu, and Yuxing Yan, 2020, Who Manipulates Data During Pandemics? Evidence from Newcomb-Benford Law", 工作论文。
Hayes, Bob, 2019, Programming Languages Most Used and Recommended by Data Scientists, https://businessoverbroadway.com/2019/01/13/programming-languages-/most-used-and-recommended-by-data-scientists/
How to Deal with Missing Values in R, 2017, https://datascienceplus.com/missing-values-in-r/
R factors, https://www.datamentor.io/r-programming/factor/

# 附录A：对于第3周（第5章），请运行以下R代码

```
source('http://datayyy.com/rpy/week4.txt')
*------------------------------------------------------------*
* Programming for Data Analytics       2022 by Yan           *
*------------------------------------------------------------*
* .c1   R basics                                            *
* .c2   Simple R functions                                  *
* .c3   Open data                                           *
* .c4   Data input                                          *
* .c5   Simple data manipulation                            *
*------------------------------------------------------------*
* >.c5      # go to chapter 5                               *
* >.uu      # go to the utility sub-menu                    *
* >.rpy     # back to this menu                             *
*------------------------------------------------------------*
```

# 附录B：要查看第5章的内容，请输入 .c5

```
> .c5
function(i){
" 1  Chapter 5: Simple data manipulation
  ----------------------------------------
 1  head() tail(),
 2  summary()
 3  ls(pattern='myPattern'),
 4  typeof()
 5  is.numeric(), is.matrix(), is.vector, etc.
 6  All functions starting with is.*
 7  All functions starting with is*
 8  length() for scalars, dim() for matrices
 9  cbind(), rbind()
10  missing codes
11  data frame and adding column and row names
12  merge() function
13  sort() and order()
14  Sorted by two variables
15  Converting vectors to matrix
16  t(matrix)
17  Getting data from a matrix
18  Converting a list to a matrix, combining two matrices by row
19  Videos
20  Links

Example #1:>.c5    # find out the above list
Example #2:>.c5(1) # find the 1st explanation
```

## 练习题

5.1  标量、向量和矩阵的定义是什么？
5.2  我们如何找到数据集的类型，例如 x=10？
5.3  我们如何找到一个向量的数据条目数量？
5.4  我们如何找到一个矩阵的维度？
5.5  假设我们有一个包含 n 行和 m 列的数据集。我们如何检索前两列的子集？
5.6  我们能否认为向量是矩阵的特例？解释原因。
5.7  我们能否认为列向量也是一个矩阵？举例“支持”和/或“反驳”这一说法。
5.8  对于数据类型，矩阵能否包含不同类型？举几个例子，例如整数、实数值，以及将一个字符串值向量与一个整数向量组合。
5.9  数据框能否包含不同的数据类型，例如同时包含字符串变量和实数？提供几个例子。
5.10  我们何时可以应用 head() 或 tail() 函数？
5.11  假设 x 是一个矩阵；我们如何查看其前20行？假设 y 是一个向量；我们如何查看前16条数据记录？
5.12  我们如何确定给定的数据集（变量）是一个矩阵？
5.13  我们如何知道一个变量的类型？
5.14  假设一个矩阵格式的数据集中有3列，这三列是否可能具有不同的类型？
5.15  为变量 x 和 y 生成随机数，这些随机数来自均匀分布，以形成一个20行2列的矩阵。相关的随机数函数是 `runif()`。
5.16  生成1,000个连续整数，从-20开始；然后将它们转换成一个500行2列的矩阵。我们有多少种方法可以形成这样的矩阵？
5.17  我们如何为矩阵添加列名？如何添加行名？行名的重要性是什么？
5.18  列名的重要性是什么？
5.19  矩阵和数据框都可以容纳不同类型的数据。这个说法正确吗？
5.20  从雅虎财经下载IBM、微软和沃尔玛的所有月度历史价格数据，然后将它们合并成一个数据集。按股票代码和日期对合并后的数据集进行排序，然后将其输出为名为 `stocks3.RData` 的RData文件。
5.21  我们如何将矩阵转换为数据框？
5.22  使用数据框相对于使用矩阵有哪些优势？
5.23  解释以下函数：`is.na()` 和 `is.nan()`。
5.24  我们如何找到所有与“nan”关键字相关的内置函数？
5.25  我们如何使用R函数 `na.omit()`？
5.26  使用 `attach()` 函数有哪些优点和缺点？
5.27  假设我们计划按日期合并两个数据集。如果这两个数据集的日期定义不同，例如“DATE”、“myDate”，我们应该怎么做？
5.28  编写一个R程序以防止应用回收规则。
5.29  编写一个R程序来合并三个数据集。例如，你可以调用函数 `merge3datasets`。
5.30  从 http://datayyy.com/data_R/ff3Monthly.RData 下载与Fama-French三因子时间序列相关的R数据集，并从雅虎财经 http://finance.yahoo.com 下载IBM的月度历史数据。然后按日期合并这两个数据集。
5.31  从雅虎财经 http://finance.yahoo.com 下载IBM和沃尔玛过去10年的历史日数据。然后按日期合并它们，并将结果输出到csv文件。
5.32  从上一章我们知道R有一些内置数据集。运行 `data()` 后，我们可以看到所有这些内置数据集。编写一个R程序来生成一个名为buildinRData的数据集。其结构如下所示。

```
>path<-'http://datayyy.com/data_R/'
>infile<-paste0(path,'builtInRData.RData')
> load(url(infile))

> print(head(.x,3),right=F)
     ITEM      TITLE
1 AirPassengers  Monthly Airline Passenger Numbers 1949-1960
2 BJsales       Sales Data with Leading Indicator
3 BJsales.lead (BJsales) Sales Data with Leading Indicator
>
```

5.33  要查找已安装R包中嵌入的所有数据集，我们运行以下命令。

```
data(package = .packages(all.available = TRUE))
```

编写一个程序来生成一个R数据集。示例数据集如下所示。

```
path<-"http://datayyy.com/data_R/"
infile<-paste0(path,"dataRpackages.RData")
load(url(infile))
print(head(.x),right=F)

> print(head(.x),right=F)
  PACKAGE NAME      TITLE
1 datasets AirPassengers  Monthly Airline Passenger Numbers 1949-1960
2 datasets BJsales       Sales Data with Leading Indicator
3 datasets BJsales.lead (BJsales) Sales Data with Leading Indicator
4 datasets BOD           Biochemical Oxygen Demand
5 datasets CO2           Carbon Dioxide Uptake in Grass Plants
6 datasets ChickWeight   Weight versus age of chicks on different diets
>
```

5.34  从本章我们知道，如果我们有以下数据并使用 sort() 函数，它将按升序排序。

```
> x<-c(1,2,-5,0,10,-2)
> sort(x)
[1] -5 -2  0  1  2 10
```

降序变量的默认设置是什么？
5.35  以下结果有什么问题？

```
>x<-matrix(1:10,5,2,byrow=T)
> data.frame('ibm',x)
  X.ibm. X1 X2
```

## 第5章

| 1 | ibm | 1 | 6 |
| 2 | ibm | 2 | 7 |
| 3 | ibm | 3 | 8 |
| 4 | ibm | 4 | 9 |
| 5 | ibm | 5 | 10 |

## 第6章

## 使用R进行数据输出

### 引言

我们需要将数据导出到外部文件的原因有很多。首先，我们可能需要对数据进行进一步处理。因此，我们可以将原始数据或中间数据集以适合其他软件的格式导出。最常用的格式包括CSV、文本文件和R数据集。其次，将原始数据、二次数据和最终分析数据集保存在特定目录中是一个好主意；这对于数据复杂或包含许多中间数据集的大型项目尤其重要。第三，我们可能需要合并来自不同来源的数据。例如，研究人员和用户可以获取一组公司的会计数据、交易数据和金融分析师评论。通常，研究人员会清理来自这3个来源的原始数据，并生成不同的数据集。之后，他们编写程序将它们合并。最后但同样重要的是，专业人士和研究人员需要以用户友好的格式输出结果。为此，文本格式通常比CSV文件或R数据集更好。我们将涵盖以下主题：

- 各种输出格式的列表
- `write.csv()`：写入csv文件
- `write.table()`：写入文本文件
- 移除不必要的双引号：`quote=F`
- 移除行名，`row.names=F`
- 输出文件的扩展名并不重要
- 追加到文本或CSV文件
- 写入剪贴板
- 保存R数据集：`save()`和`saveRDS()`函数
- 同时保存多个数据集
- `sink()`和`unsink()`函数对
- 保存我们的工作空间：`save.image()`
- 通过`apropos()`查找更多内置函数
- 两个文本文件：.RData和.Rhistory

### 6.1 输出格式列表

在本章中，我们将解释几个广泛使用的R函数，用于输出我们的数据或结果。对于商业分析或数据分析，csv（逗号分隔值）格式可能是最受欢迎的。相关函数是`write.csv()`。对于使用不同分隔符（如制表符、分号或逗号）的文本格式，使用`write.table()`函数。通常，上传R数据集比上传其他格式的数据集更高效。要生成R数据集，我们可以使用`save()`或`saveRDS()`函数。各种输出格式的列表如下所示。

表6.1 输出格式列表

| 格式 | R函数 | 备注 |
| :--- | :--- | :--- |
| CSV | `write.csv()`<br>`write.table()` | `write.csv()`可以看作是`write.table()`的一个特例 |
| 文本 | `write.table()`<br>`write.csv()` | `write.table()`比`write.csv()`函数更通用 |
| | `sink()` | 保存到文本文件 |
| R数据集 | `save()` | 扩展名为.RData |
| | `saveRDS()` | `save()`和`saveRDS()`生成的数据集有所不同 |
| | `save.image()` | 保存所有R对象 |
| 剪贴板 | `write.csv('clipboard')`,<br>`write.table('clipboard')` | 我们可以启动Excel并粘贴，或使用记事本或Microsoft Word粘贴 |
| | `clip<-pipe("pbcopy","w")`<br>`write.table(x,file=clip)`<br>`close(clip)` | 适用于Mac用户 |
| 2个文件 | .Rhistory和.RData | 启动目录下的2个特殊文件 |

### 6.2 当前工作目录

由于此主题在前一章中已讨论过，我们将简要提及。启动R后，工作目录将是我们的“起始”目录。这里可以使用`getwd()`函数。对于Windows用户，我们可以使用以下代码更改工作目录。这里，我们假设c://temp存在。

```
> setwd("c://temp/")
> getwd()
[1] "c:/temp"
```

以下代码可同时用于Mac和Windows用户。

```
>a<-getwd()
>b<-paste0(a,"/temp")
>dir.create(b)
>setwd(b)
```

第一行获取当前工作目录。例如，它可能是/Users/pyan/。第二行将当前工作目录a与“/temp”组合。`dir.create()`函数用于生成新目录，最后一行设置该目录。此外，我们可以使用`choose.dir()`和`file.choose()`函数分别选择特定目录和文件。

```
>myDir<-choose.dir()
>infile<-file.choose()
```

### 6.3 将数据写入文本文件

与本章后面讨论的R数据集相比，将结果保存到文本文件有许多优点。首先，它易于阅读，因为我们可以使用记事本、Microsoft Word、Vi（UNIX文本编辑器）或TextEdit（Mac）打开此类文件。其次，我们可以使用其他软件（如Matlab或SAS）访问并进一步处理数据。第三，我们可以轻松地与其他非R用户交换数据结果。要写入文本文件，我们可以简单地使用本章后面解释的`write.table()`、`write.csv()`、`write()`或`cat()`函数。最后，文本文件的扩展名可以是.txt、CSV或其他格式。

### 6.4 write.csv()函数

CSV代表逗号分隔值。这意味着对于每一行（观测值），数据项由逗号分隔，如下所示。该数据集是标普500指数的月度历史数据。

```
Date,Open,High,Low,Close,Adj Close,Volume
1927-12-30,17.660000,17.660000,17.660000,17.660000,17.660000,0
1928-01-03,17.760000,17.760000,17.760000,17.760000,17.760000,0
1928-01-04,17.719999,17.719999,17.719999,17.719999,17.719999,0
1928-01-05,17.549999,17.549999,17.549999,17.549999,17.549999,0
```

要生成这样的csv文件，我们可以使用`write.csv()`或`write.table()`。前者更方便，因为我们不必指定逗号作为分隔符。在下面的示例中，我们生成一列数据。

```
> x<-1:100
> write.csv(x, 'c:/temp/test.dat')
```

相关输出如下所示。

```
"","x"
"1",1
"2",2
"99",99
"100",100
```

对于上述输出，请注意双引号和第一列（即行名）。通常，行名和双引号是多余的，即不是我们数据的一部分。在下面的代码中，我们指定`quote=F`和`row.names=F`来省略它们。这里，F代表FALSE。

```
> write.csv(x, 'test.dat', quote=F, row.names=F)
```

这是一个更复杂的例子。

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path, "ff3Monthly.RData")
>load(url(infile))
>head(.x, 3)
    DATE  MKT_RF    SMB    HML    RF
1 1926-07-01  0.0296 -0.0230 -0.0287  0.0022
2 1926-08-01  0.0264 -0.0140  0.0419  0.0025
3 1926-09-01  0.0036 -0.0132  0.0001  0.0023
>outF<-"ffMonthly.csv"
>write.csv(.x, file=outF, quote=F, row.names=F)
```

相关输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_199_0.png)

如果我们有一个矩阵（多列数据），最好展示结果。

```
> x<-1:10
> y<-11:2
> z<-cbind(x,y)
> write.csv(z, 'test.txt')
"", "x", "y"
"1", 1, 11
"2", 2, 10
"3", 3, 9
```

同样，双引号和行名对于我们的文件通常是不必要或多余的。

```
>x<-1:10
> y<-rev(x)
> z<-cbind(x,y)
> write.csv(z,"t.csv",quote=F,row.names=F)
```

相关输出如下所示。

```
x,y
1,10
2,9
3,8
4,7
5,6
6,5
7,4
8,3
9,2
10,1
```

### 6.5 write.table()函数

`write.table()`函数是另一个广泛使用的生成文本文件的函数。最简单的例子如下所示。

```
> x<-1:10
>outfile<-"c://temp/test.txt" # 绝对地址
> write.table(x,file=outfile)# 用于输出
```

对于代码的第二行，我们使用输出文件的绝对地址。要将数据保存在同一工作目录中，我们可以简化第二行。

```
> write.table(x,file="test.txt") # 相对地址
# 用于输出，即保存在当前
# 工作目录下
```

输出如下所示。第一列是包含在双引号中的行号。通常，我们不需要这一列，因为我们知道数据只是从1到10。

```
"x"
"1" 1
"2" 2
"3" 3
"4" 4
"5" 5
"6" 6
"7" 7
"8" 8
"9" 9
"10" 10
```

要摆脱双引号和行名，我们有以下代码。

```
> x<-1:20
> outF<-"test2.txt"
>write.table(x,file=outF,quote=F,row.names=F)
```

接下来，我们尝试保存一个包含多列的数据集。

```
> x<-1:100
> y<-matrix(x,25,4) # 25行4列
> head(y)
     [,1] [,2] [,3] [,4]
[1,]    1   26   51   76
```

## 6.6 行名和列名

假设我们有以下输入，保存为文本文件，位于 `c:/temp` 目录下，例如 “c:/temp/test.txt”。

IBM 19900101 0.1
IBM 19990102 0.2

以下程序用于检索并保存数据。

```
x<-read.table("c:/temp/test.txt")
> x
  V1       V2   V3
1 IBM 19900101 0.1
2 IBM 19990102 0.2
> colnames(x)<-c("ticker","date","ret")
> write.table("c:/temp/test2.txt")
```

输出结果如下所示。

```
"ticker" "date" "ret"
"1" "IBM" 19900101 0.1
"2" "IBM" 19990102 0.2
```

如果我们不希望有双引号，可以指定 `quote=F`。另一方面，行号似乎显得多余。为了不保存行号，我们使用 `row.names=F`。

```
> outfile<-"c:/temp/test1.txt")
> write.table(x,outfile,quote=F,row.names=F)
```

输出结果如下所示。

```
ticker date ret
IBM 19900101 0.1
IBM 19990102 0.2
```

由于这种输出样式，即使用 `quote=F` 和 `row.names=F`，是我们最常用的输出格式之一，我们可以将其设为默认值。首先，让我们看看 `write.table()` 函数的输入结构。输入 `help(write.table)` 或 `??write.table()` 后，我们将获得以下信息。

```
write.table(x, file = "", append = FALSE, quote =
TRUE, sep = " ",eol = "\n", na = "NA", dec = ".",
row.names = TRUE,col.names = TRUE, qmethod =
c("escape", "double"),fileEncoding = "")
```

从上述结构中，我们知道 `quote` 的默认值是 `True`（`quote=TRUE`），行名的默认值也是 `true`（`row.names=TRUE`）。因此，我们只需定义另一个函数，并将它们默认设为 `false`。

```
write.table2<-function(x, file = "", append = FALSE,
quote =F, sep = " ", eol = "\n", na = "NA", dec =
".", row.names = F,col.names = TRUE, qmethod =
c("escape", "double"),fileEncoding = ""){

#
write.table(x, file, append, quote, sep,eol,na,
dec,row.names,col.names, qmethod,fileEncoding)
#
}
```

## 6.7 写入剪贴板

众所周知，我们可以从 Excel 电子表格、Microsoft Word 或记事本中高亮并复制一个小数据集或某些内容。这样做时，我们实际上是将高亮的内容复制到了一个隐藏的剪贴板中。R 中的类似功能也是如此。实现相同结果的第一种方法是使用 `write.csv()` 或 `write.table()` 函数。

```
> x<-1:10
> y<-rev(x)
> z<-cbind(x,y)
> write.csv(z,"clipboard")
# 下一步：将数据集粘贴到 MS Word 或 Excel
```

粘贴到文本编辑器或 Excel 后，相关输出如下所示。

```
"", "x", "y"
"1", 1, 10
"2", 2, 9
"3", 3, 8
"4", 4, 7
"5", 5, 6
"6", 6, 5
"7", 7, 4
"8", 8, 3
"9", 9, 2
"10", 10, 1
```

同样，为了去掉行名和双引号，我们使用以下代码。

```
>write.csv(z,"clipboard",quote=F,row.names=F)
```

前几行输出如下。

```
x, y
1, 10
2, 9
3, 8
4, 7
```

要间接写入 Excel 文件，我们可以先将数据写入剪贴板。

```
>x<-1:10
> y<-rev(x)
> z<-cbind(x,y)
> write.csv(z,"clipboard",quote=F,row.names=F)
```

然后，启动 Excel 并将数据粘贴到其中。

![](img/0652452c78b72830466692f6bfd32d0d_204_0.png)

如果数据集只有一列，我们首先高亮输出（即该列），然后点击“数据”，再点击“分列”。接下来，选择“分隔符号”，然后选择“逗号”。似乎有一个名为 `writeClipboard()` 的函数可用。然而，我们认为这不是一个好用的函数。

```
> x<-1:10
> writeClipboard(x)
Error in writeClipboard(x) :
  argument must be a character vector or a raw vector
```

错误信息表明数据必须是字符串。

```
> x<-paste0("year",1:10)
> x
[1] "year1" "year2" "year3" "year4" "year5"
[6] "year6" "year7" "year8" "year9" "year10"
> writeClipboard(x)
```

## 6.8 将数据追加到现有文本文件

通常，我们需要将数据追加到现有的文本文件中。在以下代码中，我们首先下载一个 CSV 文件；然后使用 `head()` 和 `tail()` 函数生成两个名为 `a` 和 `b` 的数据集。之后，我们将 `a` 和 `b` 都写入同一个输出文件。

```
>path<-'http://datayyy.com/data_csv/'
> infile<-paste0(path,'ibmMonthly.csv')
> x<-read.csv(infile)
> a<-head(x)
> a
  Date       Open     High      Low     Close Adj.Close  Volume
1 1962-02-01 6.978967 7.151052 6.781389 6.845124 1.589992 6087720
2 1962-03-01 6.870618 7.087317 6.759082 6.790950 1.577623 5687625
3 1962-04-01 6.787763 6.787763 5.736138 5.787126 1.344422 13516935
4 1962-05-01 5.787126 6.242830 4.525175 5.003187 1.162304 51659325
5 1962-06-01 4.984066 4.984066 3.824092 4.324410 1.004773 71679765
6 1962-07-01 4.324410 5.015934 4.314850 4.933078 1.146196 43014135
> b<-tail(x)
> b
  Date       Open     High      Low     Close Adj.Close  Volume
716 2021-09-01 133.8241 134.3881 126.9407 132.8203 129.5112 80160627
717 2021-10-01 134.7992 139.5793 119.1396 119.5985 116.6188 150725359
718 2021-11-01 119.5507 124.7800 114.5600 117.1000 114.1826 120097299
719 2021-12-01 118.2500 134.9900 116.5600 133.6600 132.0692 113966400
720 2022-01-01 134.0700 142.2000 124.1900 133.5700 131.9802 146973500
721 2022-02-01 133.7500 138.8200 132.5000 133.5200 131.9308 41108600
>
> write.table(a,"test.txt")
> write.table(b,"test.txt",append=TRUE)
```

相关输出如下所示。

```
"Date" "Open" "High" "Low" "Close" "Adj.Close" "Volume"
"1" "1962-02-01" 6.978967 7.151052 6.781389 6.845124 1.589992 6087720
"2" "1962-03-01" 6.870618 7.087317 6.759082 6.79095 1.577623 5687625
"3" "1962-04-01" 6.787763 6.787763 5.736138 5.787126 1.344422 13516935
"4" "1962-05-01" 5.787126 6.24283 4.525175 5.003187 1.162304 51659325
"5" "1962-06-01" 4.984066 4.984066 3.824092 4.32441 1.004773 71679765
"6" "1962-07-01" 4.32441 5.015934 4.31485 4.933078 1.146196 43014135
"Date" "Open" "High" "Low" "Close" "Adj.Close" "Volume"
"716" "2021-09-01" 133.824097 134.388138 126.940727 132.820267 129.5112 80160627
"717" "2021-10-01" 134.79924 139.579346 119.13958 119.598473 116.618813 150725359
"718" "2021-11-01" 119.550667 124.779999 114.559998 117.099998 114.182579 120097299
"719" "2021-12-01" 118.25 134.990005 116.559998 133.660004 132.06918 113966400
"720" "2022-01-01" 134.070007 142.199997 124.190002 133.570007 131.98024 146973500
"721" "2022-02-01" 133.759995 138.820007 132.5 133.520004 131.930832 41108600
```

在上面的代码中，行号是特意保留的。还要注意，表头（列名）出现了两次。以下代码修正了这两个问题。

```
> outFile<-"test.txt"
> write.table(a,outFile,quote=F,row.names=F)
>
write.table(b,outFile,append=TRUE,quote=F,row.names=F,col.names=F)
```

输出结果如下所示。

```
Date Open High Low Close Adj.Close Volume
1962-02-01 6.978967 7.151052 6.781389 6.845124 1.589992 6087720
1962-03-01 6.870618 7.087317 6.759082 6.79095 1.577623 5687625
1962-04-01 6.877763 6.877763 5.736138 5.787126 1.344422 13516935
1962-05-01 5.787126 6.24283 4.525175 5.003187 1.162304 51659325
1962-06-01 4.984066 4.984066 3.824092 4.32441 1.004773 71679765
1962-07-01 4.32441 5.015934 4.31485 4.933078 1.146196 43014135
2021-09-01 133.824097 134.388138 126.940727 132.820267 129.5112 80160627
2021-10-01 134.79924 139.579346 119.13958 119.598473 116.618813 150725359
2021-11-01 119.550667 124.779999 114.559998 117.099998 114.182579 120097299
2021-12-01 118.25 134.990005 116.559998 133.660004 132.069168 113966400
2022-01-01 134.070007 142.199997 124.190002 133.570007 131.98024 146973500
2022-02-01 133.759995 138.820007 132.5 133.520004 131.930832 41108600
```

由于某种原因，`append=T` 对 `write.csv()` 函数不起作用。因此，感兴趣的读者可以尝试以下代码。

```
>write.csv(a,file="t.csv",quote=F,row.names=F)
>write.csv(b,file="t.csv",quote=F,row.names=F,append=T)
```

针对这种情况，我们设计了一个章末习题。

## 6.9 save()：保存 R 数据集

要保存一个 RData 数据集，我们使用 `save()` 函数。

```
> x<-1:1000
> save(x,file="test.RData")
```

要检索一个 R 数据集，我们使用 `load()` 函数。

```
> load("test.RData")
```

R 数据集的扩展名并不关键。为了说明这一点，读者可以尝试以下代码。

```
> set.seed(123)
> n<-100
> x<-rnorm(n)
> head(x)
[1] -0.56047565 -0.23017749  1.55870831
[4]  0.07050839  0.12928774  1.71506499
> save(x,file="test")  # 无扩展名
> rm(x)
> load("test")
> head(x)
[1] -0.56047565 -0.23017749  1.55870831
[4]  0.07050839  0.12928774  1.71506499
```

## 6.10 使用 save() 保存多个数据集

要查找关于 `save()` 函数的更多信息，只需输入 `help(save)`，如下所示。

```
save(..., list = character(),
    file = stop("'file' must be specified"),
    ascii = FALSE, version = NULL, envir =
    parent.frame(),compress = isTRUE(!ascii),
    compression_level,eval.promises = TRUE, precheck =
    TRUE)
```

与 `write.csv()` 和 `write.table()` 函数相比，使用 `save()` 的一个优势在于能够同时保存多个数据集。

```
> set.seed(333)
> y<-rnorm(100)
> save(x,y,file="dataset2.RData")
```

`save()` 函数的一个重要特性是我们可以保存多个数据集。一个明显的优势是，我们可以将几个相关的数据集放在一起。

```
>path<-"http://datayyy.com/data_csv/"
>infile1<-paste0(path,"ibmDaily.csv")
>infile2<-paste0(path,"sp500Daily.csv")
>infile3<-paste0(path,"ff3Daily.csv")
#
>ibm<-read.csv(infile1)
>sp500<-read.csv(infile2)
>ff3<-read.csv(infile2)
>save(ibm,sp500,ff3,file="data3.RData")
>rm(ibm,sp500,ff3)
>a<-load("data3.RData")
>a
 [1] "ibmDaily" "sp500"    "ff3"
>
```

在第4章：使用 R 进行数据输入中，我们已经讨论过 `get()` 和 `load()` 函数可以结合使用，以输入嵌入在 RData 数据集中的数据。如果 R 数据中只包含一个单独的数据集，这种组合可以完美运行。请注意，当同时应用 `get()` 和 `load()` 函数时，我们应该小心处理包含多个数据集的 R 数据集。

## 6.11 saveRDS()

与 `save()` 函数类似，`saveRDS()` 函数可用于导出 R 数据集。

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"ffc4Monthly.RData")
> x<-load(url(infile))
> x
[1] ".x"
> saveRDS(.x,file="c://temp/ffc4Monthly.rds")
```

正如我们在上一章讨论的，我们可以使用 `readRDS()` 函数更改此数据集的名称，如下所示。

```
> a<-readRDS("c://temp/ffc4Monthly.rds")
> head(a)
  DATE MKT_RF    SMB    HML    MOM     RF
1 1927-01-31 -0.0006 -0.0056  0.0483  0.0044  0.0025
2 1927-02-28  0.0418 -0.0010  0.0317 -0.0201  0.0026
3 1927-03-31  0.0013 -0.0160 -0.0267  0.0359  0.0030
4 1927-04-30  0.0046  0.0043  0.0060  0.0419  0.0025
5 1927-05-31  0.0544  0.0141  0.0493  0.0301  0.0030
6 1927-06-30 -0.0234  0.0047 -0.0153  0.0051  0.0026
```

与 `save()` 函数不同，`saveRDS()` 不能保存多个数据集。

```
>x<-1:10
>y<-rnorm(20)
>save(x,y,file="d2.RData")
>saveRDS(x,y,file="d2_2.rds")
Error in saveRDS(x,y,file="d2_2.rds") :'ascii'
must be logical
```

## 6.12 输出文件的扩展名并不关键

例如，我们生成一个 R 数据集，将其删除，然后将其检索到 R 控制台。

```
> x<-c(1:100,20,45)
> head(x)
[1] 1 2 3 4 5 6
> save(x,file="c:/temp/temp")
>rm(list=ls(all=TRUE))
> load("c://temp/temp")
> head(x)
[1] 1 2 3 4 5 6
```

即使扩展名不重要，使用适当的扩展名也是一个好主意，因为读者可以确切地知道他们拥有什么样的数据。

## 6.13 将数据写入 Excel 文件

有时我们需要将数据结果导出到 Excel 文件，扩展名为 .xlsx。一个明显的原因是我们的同事可能更喜欢这种格式。另一个原因是我们将一个小数据集输出到 Excel 以验证我们的复杂操作。要将数据写入 Excel 文件，我们通常使用来自 R 包的函数。下面，我们展示如何使用名为“xlsx”的 R 包。`library()` 函数用于加载该包。

```
> library(xlsx)
Error in library(xlsx) : there is no package called
‘xlsx’
>
```

上述错误消息告诉我们相关的 R 包尚未安装。因此，我们需要先安装它，然后才能使用 `library()` 函数加载它。要安装它，需要执行一行 R 代码 `install.packages("xlsx")`。在此阶段，我们将不再讨论更多与 R 包相关的内容，因为我们将在第12章：R 包简介中专门用一整章来讨论所有相关问题。下面，我们首先安装 R 包，然后使用 `library()` 函数加载它。接下来，我们下载 Fama-French 3 因子时间序列，然后将数据保存到当前工作目录下名为 ff3Monthly.xlsx 的 Excel 文件中。工作表名称为‘ff3’。

```
>library("xlsx")
>path<-'http://datayyy.com/data_csv/'
>infile<-paste0(path,'ff3Monthly.csv')
>x<-read.csv(infile)
>outFile<-'ff3Monthly.xlsx'

>write.xlsx(x, outFile, sheetName = "ff3",
col.names = TRUE,row.names = F,append=FALSE)
```

输出的前几行如下所示。

| | A | B | C | D | E |
|---|---|---|---|---|---|
| 1 | DATE | Mkt.RF | SMB | HML | RF |
| 2 | 192607 | 0.0296 | -0.023 | -0.0287 | 0.0022 |
| 3 | 192608 | 0.0264 | -0.014 | 0.0419 | 0.0025 |
| 4 | 192609 | 0.0036 | -0.0132 | 0.0001 | 0.0023 |
| 5 | 192610 | -0.0324 | 0.0004 | 0.0051 | 0.0032 |
| 6 | 192611 | 0.0253 | -0.002 | -0.0035 | 0.0031 |
| 7 | 192612 | 0.0262 | -0.0004 | -0.0002 | 0.0028 |

## 6.14 使用 save.image() 保存所有内容

`save.image()` 函数可用于保存我们生成的所有内容，包括我们生成的函数、数据变量和其他 R 对象。输出文件的类型也是一个 R 数据集，例如 temp.RData。假设我们有三个函数、两个数据集和 5 个变量，如下所示。

```
pv_f<-function(fv,r,n) fv/(1+r)^n
fv_f<-function(pv,r,n) pv*(1+r)^n
pv_perp<-function(c,r) c/r
x<-1:100
y<-c(10,20,1:34)
path<-'http://datayyy.com/data_R/'
infile<-paste0(path,'ff3monthly.RData')
ff3<-get(load(url(infile)))
save.image("c://temp/temp.RData")
```

要加载这些函数、变量和数据集，我们使用 `load()` 函数。为了清晰起见，我们首先使用 `rm()` 函数删除这些 R 对象。

```
>rm(list=ls(all=TRUE))
>load("c://temp/temp.RData")
>pv_f
function(fv,r,n) fv/(1+r)^n
>head(ff3,2)
  DATE MKT_RF    SMB    HML    RF
1 1926-07-01 0.0296 -0.0230 -0.0287 0.0022
2 1926-08-01 0.0264 -0.0140  0.0419 0.0025
```

## 6.15 通过 cat() 函数保存

这是将数据保存到文本文件的另一种方法。下面是一个示例。

```
> cat("1 3 4 5", "7 17 6 1",file="c:/temp/test.txt",seq="\n")
```

在上面的代码中，我们将两行值保存到 c:/temp/test.txt 下的输出文件中。`seq="\n"` 命令表示添加一个换行符。这样，我们就可以只保存为单行输出。

```
x<-matrix(1:100,50,2)
> cat(x,file="c://temp/test3.txt",sep=",")
```

要生成一个两行文件，我们可以使用以下命令。

```
>outfile<-"c://temp/test4.txt"
>cat(file=outfile,"123456","987654",sep="\n")
```

结果如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_211_0.png)

## 6.16 临时文件：tempfile()

临时文件可以被视为一个占位符。例如，我们下载一个 csv 文件并将其保存到 c:/temp，然后我们检索它以进行进一步分析。如果我们不需要保存在 c:/temp 下的 csv 文件，我们必须编写一行 R 代码来删除它。对于这种情况，我们可以使用临时文件代替。一个明显的优势是，当我们退出 R 后，临时文件将自动消失。另一个优势是我们不必关注临时文件的位置。下面是一个例子。首先，让我们看一个正常情况，即将我们的数据保存在 c:/temp 下。数据集是 http://datayyy.com/data_csv/ffc4Monthly.csv。

```
path<-"http://datayyy.com/data_csv/"
url<-paste0(path,"ffc4Monthly.csv")

outFile<-'c://temp/ffc4Monthly.csv'
download.file(url,outFile, mode = "w")
```

如果我们觉得下载时的说明信息很烦人，我们可以添加 `quiet=F`，如下所示。

```
download.file(url,outFile, mode = "w",quiet=T)
```

对于这种情况，我们可以使用临时文件，如下所示。

```
path<-"http://datayyy.com/data_csv/"
url<-paste0(path,"ffc4Monthly.csv")
ff<-tempfile()
download.file(url,ff, mode = "w",quiet=T)
x<-read.csv(ff)
```

```
> head(x)
  DATE MKT_RF    SMB    HML    MOM    RF
1 1927-01-31 -0.0006 -0.0056  0.0483  0.0044 0.0025
2 1927-02-28  0.0418 -0.0010  0.0317 -0.0201 0.0026
3 1927-03-31  0.0013 -0.0160 -0.0267  0.0359 0.0030
4 1927-04-30  0.0046  0.0043  0.0060  0.0419 0.0025
5 1927-05-31  0.0544  0.0141  0.0493  0.0301 0.0030
6 1927-06-30 -0.0234  0.0047 -0.0153  0.0051 0.0026
```

如果我们想查看临时文件的位置，只需输入其名称即可。

```
> ff
[1] "C:\Users\pyan\AppData\Local\Temp\RtmpcpIWVT\file627c430b1a9c"
```

同样，不同的用户会得到不同的结果。根据上述信息，我们可以使用记事本打开临时文件。临时文件的顶部部分如下所示。请注意图像顶部和记事本图标右侧的文本文件名称。

![](img/0652452c78b72830466692f6bfd32d0d_212_0.png)

## 6.17 使用 write() 写入文本文件

下面，我们生成两个向量，将它们组合起来，并使用 `write()` 函数保存结果。

```
> x<-1:5
```

## 6.18 sink() 和 unsink() 函数对

以下是该函数的几个特点。首先，我们应该成对使用 sink() 函数：`sink("output_file_name")` 用于启动操作，`unsink()` 用于结束操作。下面是一个示例。

```
> x<-1:100
> sink("test.txt") # 将后续的打印输出保存到文件
> x                 # 屏幕上不显示任何内容
> print(x)          # 同样不显示任何内容
> sink()            # 结束 sink 操作
> unsink("test.txt")
```

最后的 `unsink()` 将完成此操作。另一个特点是报告当前用于错误消息的连接编号，如下所示。

```
sink.number(type = "message")
[1] 2
```

## 6.19 apropos() 和 help()

首先，我们可以使用 `apropos()` 函数找出所有包含关键字 "write" 的内置函数。

```
> apropos("write")
[1] ".write_clip"              ".zwrite_clip_"
[3] "aspell_write_personal_dictionary_file" "RtangleWritedoc"
[5] "RweaveLatexWritedoc"     "write"
[7] "write.csv"               "write.csv2"
[9] "write.dcf"               "write.ftable"
[11] "write.socket"            "write.table"
[13] "writeBin"                "writeChar"
[15] "writeClipboard"          "writeLines"
```

然后，可以使用 `help()` 函数查找特定函数的用法。让我们看看一个名为 `write.dcf` 的函数。

```
    从/向 Debian 控制文件格式的文件中读取或写入 R 对象。
    用法
    read.dcf(file, fields = NULL, all = FALSE,
    keep.white = NULL)
    write.dcf(x, file = "", append = FALSE,
    useBytes = FALSE, indent = 0.1 * getOption("width"),
    width = 0.9 * getOption("width"),
    keep.white = NULL)
```

同样，我们也可以使用 `apropos()` 函数找出所有包含关键字 "save" 的函数名称。

```
> apropos('save')
[1] "save"          "save.image"
[3] "savehistory"   "savePlot"
[5] "saveRDS"       "sys.save.image"
```

## 6.20 .RData 和 .Rhistory

R 数据集 `.RData` 位于你的起始工作目录下，它会在退出时回答“是”后保存工作区镜像。

![](img/0652452c78b72830466692f6bfd32d0d_215_0.png)

要查找你的工作目录位置，请使用 `getwd()` 函数，如下所示。

```
> getwd()
[1] "C:/Users/pyan/Documents"
```

请注意，不同的用户会得到不同的结果。当使用 `dir()` 函数时，我们不会找到 `.RData` 文件，因为它是一个隐藏文件（文件名前有一个点），如下所示。

```
> dir()
[1] "Audacity"                "Blackmagic Design"
[3] "Custom Office Templates" "Default.rdp"
[5] "desktop.ini"             "Edgar filings_full text"
[7] "ibm.xlsx"                "index.html"
[9] "My Kindle Content"       "My Music"
[11] "My Pictures"             "My SAS Files"
[13] "My Videos"               "myplot.png"
[15] "OneNote Notebooks"       "Python Scripts"
[17] "R"                       "Screencast-O-Matic"
[19] "t.txt"                   "Visual Studio 2019"
[21] "WindowsPowerShell"       "Zoom"
>
```

在这种情况下，我们必须通过 `dir(all=T)` 函数添加 `all=T` 来显示所有文件，包括隐藏文件。

```
> dir(all=T)
[1] "."                       ".."
[3] ".Rhistory"                "Audacity"
[5] "Blackmagic Design"       "Custom Office Templates"
[7] "Default.rdp"             "desktop.ini"
[9] "Edgar filings_full text" "ibm.xlsx"
[11] "index.html"              "index2020Q2.zip"
[13] "My Kindle Content"       "My Music"
[15] "My Pictures"             "My SAS Files"
[17] "My Videos"               "myplot.png"
[19] "OneNote Notebooks"       "Python Scripts"
[21] "R"                       "Screencast-O-Matic"
[23] "t.txt"                   "Visual Studio 2019"
[25] "WindowsPowerShell"       "Zoom"
```

根据我们的经验，`.Rhistory` 文件很少被使用。启动 R 后，我们通过使用 `getwd()` 函数找到当前工作目录。

```
> getwd()
[1] "C:/Users/pyan/Documents"
```

假设我们执行了以下操作。

```
> x<-10
> r
Error: object 'r' not found
> y<-1:10
> x
[1] 10
> y
 [1]  1  2  3  4  5  6  7  8  9 10
>q()
```

在输入 `q()` 并回答“是”后，上述一系列命令将被保存到一个名为 `.Rhistory` 的文件中，该文件位于上述起始工作目录下。使用记事本打开该文件。

![](img/0652452c78b72830466692f6bfd32d0d_217_0.png)

## 6.21 总结

在本章中，我们讨论了输出数据和结果的各种方式。对于文本文件和 CSV 格式，两个最常用的 R 函数是 `write.csv()` 和 `write.table()`。要保存 R 数据集，我们使用 `save()` 和 `saveRDS()` 函数。此外，我们还讨论了其他格式，例如写入剪贴板。要保存我们所有的 R 对象，我们可以应用 `save.image()` 函数。

在下一章，*第 7 章：循环、if 和 else if 条件*，我们将介绍 for 循环和 while 循环。之后，我们将讨论双重循环。例如，我们正在处理一家公司的数据。当我们对程序满意后，我们将程序包含在一个循环中。这样，处理 500 家公司的数据就等同于处理一家公司的数据；这就是循环的力量。此外，我们将讨论各种条件：if、if-else 和 if-else if-else。这些条件用于控制程序的流程。为了模拟 Excel 函数 `if()`，我们有等效的 R 函数 `ifelse()`。

## 参考文献

R 手册, https://cran.r-project.org/manuals.html
R 数据导入/导出 (2020年10月10日), https://cran.r-project.org/doc/manuals/r-release/R-data.pdf
readRDS, https://www.rdocumentation.org/packages/base/versions/3.6.2/topics/readRDS
将数据从 R 写入 Excel 文件 (xls|xlsx), http://www.sthda.com/english/wiki/writing-data-from-r-to-excel-files-xls-xlsx
视频: DANL100 (数据分析编程) 第 6 章: 使用 R 进行数据输出, https://youtu.be/MVwum0j-QoM

## 附录 A: 第 3 周，请执行以下单行 R 代码

```
source('http://datayyy.com/rpy/week5.txt')
```

```
*------------------------------------------------------------*
* 数据分析编程                       2022 by Yan         *
*------------------------------------------------------------*
* .c1  R 基础                                              *
* .c2  简单的 R 函数                                        *
* .c3  开放数据                                             *
* .c4  数据输入                                            *
* .c5  简单的数据处理                              *
* .c6  数据输出                                           *
* .c7  循环,if else, 逻辑或, 与                          *
*------------------------------------------------------------*
* >.c7      # 转到第 7 章                                *
* >.uu      # 转到实用程序菜单                         *
* >.rpy     # 返回此菜单                              *
*------------------------------------------------------------*
```

## 附录 B：第 6 章的辅助材料。输入 .c6 后，将弹出以下菜单

```
> .c6
function(i){
" i  第 6 章：使用 R 进行数据输出
-  ------------------------------------
1  可能的输出格式列表
2  write.csv()
3  write.table()
4  help(write.table) : 完整格式
5  获取数据的有效方法
6  quote=F 解决双引号问题
7  row.names=F
8  row.names=F 或 T
9  col.names=F 或 T
10 save() 和一个 R 数据集
11 saveRDS() 和 readRDS() 函数
12 RData, rds 扩展名数据集
13 扩展名类型并不关键
14 将数据写入剪贴板
15 sink('t.txt') 和 sink() 配对
16 save.image()
17 tempfile()
18 apropos('write')
19 视频
20 链接

示例 #1:>.c6    # 查看上述列表
示例 #2:>.c6(1) # 查看第 1 项的解释
```

## 练习

- 6.1 CSV 文件是什么意思？
- 6.2 什么是文本文件？
- 6.3 什么是二进制文件？举几个例子。
- 6.4 我们如何找到所有包含关键字 write 的内置函数？
- 6.5 我们可以使用哪些 R 函数来保存 csv 文件？
- 6.6 为什么我们可以说 write.csv() 是 write.table() 的一个特例？
- 6.7 我们可以使用 write.table() 函数来保存 csv 文件吗？
- 6.8 与保存 csv 文件或文本文件相比，保存 .RData 文件有哪些优势？
- 6.9 访问雅虎财经，http://finance.yahoo.com，下载 IBM 的月度价格数据并将其保存到 csv 文件。
- 6.10 访问雅虎财经 http://finance.yahoo.com，下载沃尔玛的每日价格数据并将其保存到文本文件。沃尔玛的股票代码是 WMT。
- 6.11 生成一个 10 行 4 列的矩阵并将其保存到 RData 文件。
- 6.12 从标准正态分布中生成 100 个随机数，并使用 write.table() 函数将它们保存到文本文件。第一行如下所示。

```
> x<-rnorm(100)
```

- 6.13 编写一个 R 函数，为以下输入文件保存一个 R 数据集。http://datayyy.com/data_csv/ff3Monthly.csv
- 6.14 使用临时文件的目的是什么？
- 6.15 我们如何保存临时文件？临时文件在你的计算机上的什么位置？
- 6.16 通过阅读本章，我们知道我们可以编写一个 write.table2() 函数，将 quote=F 和 row.names=F 作为两个默认输入值。

```
>path<-"http://datayyy.com/code_R/"
>infile<-paste0(path,"write.table2.txt"
source(infile)
```

为 write.csv() 函数编写一个类似的函数。

- 6.17 在 https://www.sec.gov/Archives/edgar/full-index/2020/QTR1/，下载 2020 年第一季度的 SEC 季度索引文件。文件名为 company.idx。请注意，即使文件的扩展名是 .idx，它也是一个文本文件。（或者，你可以下载名为 company.zip 的 zip 文件。解压下载的 zip 文件后，你将得到名为 company.idx 的文件。）编写一个 R 程序来检索该文件并从中生成一个 R 数据集。前几行如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_220_0.png)

| 公司名称 | 表格类型 | CIK | 提交日期 | 文件名 |
| :--- | :--- | :--- | :--- | :--- |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 1800963 | 2020-01-27 | edgar/data/1800963/0001800963-20-000001.txt |
| RIVEST Domestic Fund II LP | D | 18

http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html。月度数据集位于第一行，如下所示。

- **Fama/French 三因子** [TXT](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [CSV](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [详情](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
- **Fama/French 三因子 [周度]** [TXT](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [CSV](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [详情](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
- **Fama/French 三因子 [日度]** [TXT](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [CSV](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [详情](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

下载TXT和CSV两种格式的数据，并将其输入到你的R程序中。或者，为了清晰起见，你也可以简单地编写两个程序。

6.19 从French教授的数据库中，你可以下载多少个zip文件？

6.20 编写一个简单的R函数，从SF2（2010年人口普查）下载一个或两个州的数据。网站地址为 https://www2.census.gov/census_2010/05-Summary_File_2/

6.21 编写一个R程序，从UCL网站 https://archive.ics.uci.edu/ml/index.php 下载使用量排名前10的数据集。

6.22 下载月度Fama-French五因子时间序列数据，并生成相应的R数据集，命名为ff5Monthly.RData。由于输入文件有两种类型（TXT和CSV），请相应地修改你的程序。

- **Fama/French 五因子 (2x3)** [TXT](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [CSV](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [详情](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
- **Fama/French 五因子 (2x3) [日度]** [TXT](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [CSV](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) [详情](http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

6.23 从 https://archive.ics.uci.edu/ml/datasets/Wine+Quality 下载一个名为wineQuality的csv文件。然后，生成相应的R数据集。前几行数据如下所示。

```
"fixed acidity";"volatile acidity";"citric acid";"re
7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5
7.8;0.88;0;2.6;0.098;25;67;0.9968;3.2;0.68;9.8;5
7.8;0.76;0.04;2.3;0.092;15;54;0.997;3.26;0.65;9.8;5
11.2;0.28;0.56;1.9;0.075;17;60;0.998;3.16;0.58;9.8;6
7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5
7.4;0.66;0;1.8;0.075;13;40;0.9978;3.51;0.56;9.4;5
7.9;0.6;0.06;1.6;0.069;15;59;0.9964;3.3;0.46;9.4;5
7.3;0.65;0;1.2;0.065;15;21;0.9946;3.39;0.47;10;7
7.8;0.58;0.02;2;0.073;9;18;0.9968;3.36;0.57;9.5;7
```

请注意，有两个csv文件；使用其中任何一个都可以。

6.24 从 https://archive.ics.uci.edu/ml/datasets/Taiwanese+Bankruptcy+Prediction 下载一个名为“台湾企业破产预测数据集”的数据集。然后，生成R数据集。

6.25 从 https://archive.ics.uci.edu/ml/datasets/HCV+data 下载数据，并生成rds格式的R数据集。

6.26 查找更多关于savePlot()函数的信息。

```
> apropos('save')
[1] "save"          "save.image"
[3] "savehistory"   "savePlot"
[5] "saveRDS"       "sys.save.image"
```

6.27 查找更多关于savehistory()函数的信息。

6.28* 从 https://www.sec.gov/dera/data/financial-statement-data-sets.html 下载SEC一年的财务报表数据。数据集从2009年开始，频率为季度。下载2019年第三季度的数据，并编写4个R程序来处理这四个数据集。

6.29 在本章中，我们了解到无法使用write.csv()函数来追加CSV文件。因此，以下代码将无法工作。

```
>path<-'http://datayyy.com/data_csv/'
>infile<-paste0(path,'ibmMonthly.csv')
>x<-read.csv(infile)
>a<-head(x)
>b<-tail(x)
>write.csv(a,file="t.csv",quote=F,row.names=F)
>write.csv(b,file="t.csv",quote=F,row.names=F,append=T)
```

编写一个名为write.csv2()的函数来解决这个问题。

## 第7章

## 使用R进行循环和条件判断

### 引言

循环在任何编程语言中都非常重要，因为用户可以应用各种循环来重复相同的计算、过程或操作。例如，我们编写一个程序来计算给定公司的风险。在调试程序之后，可以使用一个循环来计算所有公司的风险，比如5,000家公司。另一方面，各种条件，如if()、if() else()、if() else if() else()或while()函数，可以用来重定向我们程序的流程，以处理数据、获取子集和合并不同的数据集。例如，如果给定的利率为负，我们的程序将停止或提供警告信息。我们将涵盖以下主题：

- for()、while()和repeat()循环
- if()条件，if()和stop()的组合
- 多重if() else if() else()条件
- 模拟Excel的if()函数：ifelse()
- 如何调试循环、双重循环或三重循环
- 示例：计算永续年金的现值
- 示例：NPV（净现值）估算
- 示例：IRR（内部收益率）估算
- 逻辑“或”，逻辑“与”
- 通过length()、nrow()、ncol()和dim()函数获取观测值数量

### 7.1 使用循环的示例

对于涉及许多相似或相同个体单元的复杂任务，我们有一个包含两个步骤的通用框架。步骤1：编写一个R程序来执行一个操作。例如，我们可以使用一家公司的财务报表来估算几个比率，如流动比率和盈利能力比率。步骤2：编写一个循环来多次重复相同的操作。基于步骤1中开发的程序，我们分析5,000家公司。这里是另一个例子：假设我们打算估算一只拥有50年日数据的股票的年度风险，即50年的50个风险值。通常，我们随机选择一年，根据一年的数据找出其风险。之后，我们编写一个循环，从第1年到第50年重复此操作。

最广泛使用的循环是for()和while()循环。另一方面，各种if()条件可以用来引导或重定向我们程序的流程，以处理数据、获取子集和合并不同的数据集。在理解了循环的基本结构之后，我们将讨论几个具体的例子（见下表）。

表7.1 使用循环的几个示例

| 名称 | 解释 |
| :--- | :--- |
| 年度风险计算 | 步骤1：估算给定年份的年度风险<br>步骤2：编写一个循环来计算每年的风险，例如50年 |
| NPV（净现值）计算 | 步骤1：估算一组给定未来现金流（例如一家公司的）的现值<br>步骤2：编写一个循环来计算许多（例如3,000组）未来现金流的现值 |
| 下载SEC季度索引文件 | 步骤1：下载一个给定季度（如2020年第一季度）的zip文件<br>步骤2：编写一个双重循环来下载从1993年第一季度到2021年第二季度的所有季度索引文件 |
| 下载人口普查SF1数据集 | 步骤1：下载一个州的数据，例如纽约州<br>步骤2：编写一个循环来下载所有州的数据加上华盛顿特区，参见章末问题之一 |

### 7.2 for循环

for循环可以被视为最广泛使用的循环之一。其简单性是其流行的原因之一。以下是其基本格式。

```
for(i in 1:n){
    #
    # some values depend on i
    # your code here
    #
}
```

在上面的代码中，n是一个整数，i可以被视为一个中间变量。如果n大于1，那么它将依次取1、2、3，直到n的值，每次取一个值。在程序的主体部分，由一对花括号包含，至少一个变量通常依赖于i。下面，我们简单地打印这个中间变量。

```
> for(i in 1:3) print(i)
[1] 1
[1] 2
[1] 3
```

“i in 1:3”意味着中间变量i将依次从1到3取一个值。上面的单行代码等价于以下两行。

```
> n<-1:3
>for(i in n) print(i)
```

下面是一个类似的例子，但我们使用字符向量代替。向量是一个列（维度为n乘1）或行（维度为1乘n），其中n是数据点（即数据项）的数量。有时，我们不知道给定数据集中确切存在多少数据项；因此，我们必须首先获取此信息。length()函数用于向量，而dim()、nrow()和ncol()函数用于矩阵。在下面的程序中，变量i（一个标量变量）将依次从1到n取一个值，其中n是x（x本身是一个向量变量）的总观测值数量。

```
> x<-seq(-3,3,0.123)
> head(x)
[1] -3.000 -2.877 -2.754 -2.631 -2.508 -2.385
> n<-length(x)            # get the number of
observations for x
> for(i in 1:n) print(x[i])# print each item from x
```

对于多行程序，我们使用一对花括号“{”和“}”来包围这些命令行。这意味着块内的所有行将在每一轮中一起执行。

```
for(i in 1:10){
    #
    # your code here
    #
    print(i)
}
```

R语言中有一些预定义的数据集。一个名为“LETTERS”的字符数据集包含26个大写字母，而名为“letters”的数据集则包含26个小写字母。

```
> letters
 [1] "a" "b" "c" "d" "e" "f" "g" "h" "i" "j" "k"
[12] "l" "m" "n" "o" "p" "q" "r" "s" "t" "u" "v"
[23] "w" "x" "y" "z"
> typeof(letters) # [1] "character"
> length(letters) # [1] 26
```

以下代码展示了如何从“letters”变量（数据集）中打印每个字母。

```
> for(letter in letters) print(letter)
[1] "a"
[1] "b"
...
[1] "y"
[1] "z"
```

为节省空间，此处仅显示首尾各2个字母。除了使用`print()`函数，也可以使用`cat()`函数来依次打印所有26个字母。

```
> for(letter in letters) cat(letter)
abcdefghijklmnopqrstuvwxyz>
```

若要每行打印一个字母，可以添加换行符“\n”。为节省空间，下方仅显示前3个字母。

```
> for(letter in letters) cat(letter,"\n")
a
b
c
```

以下程序打印名为`tickers`的字符向量中的每个股票代码。

```
> tickers<-c("DELL", "IBM", "C", "MSFT")
> for(ticker in tickers) print(ticker)
[1] "DELL"
[1] "IBM"
[1] "C"
[1] "MSFT"
```

## 7.3 净现值估算

净现值（NPV）定义为所有收益（当前和未来）的现值减去所有成本（当前和未来）的现值。基于上述定义，其概念公式如下所示。

NPV=PV(所有收益) – PV(所有成本) (1)

在评估投资项目时，可以应用著名的NPV法则。

- 如果 NPV > 0，则接受该项目
- 如果 NPV < 0，则拒绝该项目

其逻辑易于理解：如果收益大于成本，我们就做；否则，就不做。如果我们定义现金流入（流出）为正（负）值，则公式(1)可以简化为以下公式。

NPV=PV (所有现金流) (2)

给定未来值的现值根据以下公式计算。

PV=FV/(1+R)^n, (3)

其中PV是现值，FV是未来值，R是期间利率，n是期数。例如，假设未来值为100美元，年贴现率为5%，年数为6。等效现值为100/(1+0.05)^6=74.62。使用上述现值公式，我们得到以下操作公式：

NPV=PV₀ + FV₁/(1+R) + FV₂/(1+R)²+... + FVn/(1+R)^n, (4)

其中n是所有现金流的数量，FVi是第i个未来现金流，R是贴现率。FV₀是现值，通常是今天的投资。为了与未来现金流保持相同的符号，我们使用FV₀而不是PV。这里有一个简单的例子：假设我们今天刚投资了100美元，并且在未来5年有30美元、40美元、40美元、20美元和10美元的正现金流。如果项目生命周期内的年贴现率为5%，那么NPV是多少？显然，对于上述NPV问题，我们只需将公式(4)应用六次，即估算六次现值。例如，对于第一年末的30美元现金流，其现值计算如下。

```
> pv_f<-function(fv,r,n)fv/(1+r)^n
> pv_f(30,0.05,1)
[1] 28.57143
```

对于少量现金流，我们可以手动将它们相加。然而，更好的解决方案是编写一个循环，如下所示。

```
pv_f<-function(fv,r,n)fv/(1+r)^n
cashFlows<-c(-100,30,40,40,20,10)
n<-length(cashFlows)
rate<-0.05
npv<-0
#
for(i in 1:n){
    fv<-cashFlows[i]
    pv<-pv_f(fv,rate,(i-1))
    npv<-npv+pv        # 将pv加到旧的npv上
}
cat("NPV=",npv,"\n")
```

输出结果为NPV= 23.69542。在上面的代码中，第一个现金流被假定发生在时间零点，即今天或今年年初。这就是为什么幂次从0开始，即(i-1)。这个假设与Excel的NPV函数有很大不同（参见章末问题之一）。

## 7.4 格式化输出：取模函数

有时，我们希望以更易读的格式打印部分数据。对于这些情况，我们可以应用取模函数`%%`。它给出n除以m的余数，即`n%%m`。例如，`11%%10`的结果是1，`23%%10`的结果是3。要在每5个字母后添加一个换行符“\n”，我们有以下代码。

```
n<-length(letters)
for(i in 1:n){
    cat(letters[i])
    if(i%%5==0) cat("\n")
}
```

输出如下所示。

```
abcde
fghij
klmno
pqrst
uvwxy
z
```

## 7.5 双重循环

在许多情况下，我们需要双重循环。例如，我们有500只股票，对于每只股票，我们估算其年度风险。假设我们有10年的数据。对于每只股票，我们将有一个从第1年到第10年的循环。另一方面，我们还有另一个从第1只股票到第500只股票的循环。对于第二个例子，我们想估算400家公司每年在4年期间的流动比率。流动比率公式如下所示。

流动比率 (i,j)= 流动资产(i,j) /流动负债(i,j) (5)

流动资产（CA）定义为现金、短期证券、应收账款和存货。流动负债（CL）包括短期债务、应收账款等。对于每家公司，我们估算其m年的流动比率，即第一个循环。对于n家公司，我们将有第二个循环。对于双重循环，通常我们使用[i,j]来指代这两个循环。同样，适当缩进的程序更具可读性。对于500家公司10年的情况，我们可以使用以下双重循环来估算它们的年度风险。

```
nYears<- 10
nFirms<- 500
for(i in 1:nFirms) {
    for(j in 1:nYears){
        #
        # 在此处编写你的代码
        #
    }
}
```

假设我们打算给一个方阵的主对角线变量y[i,i]（其中i=1,2,..., 5）加上5。方阵的主对角线是从西北到东南。首先，我们生成一个方阵。

```
> x<-1:49                    # x是一个向量
> y<-matrix(x,7,7,byrow=T)  # y是一个7x7的矩阵
> y
     [,1] [,2] [,3] [,4] [,5] [,6] [,7]
[1,]    1    2    3    4    5    6    7
[2,]    8    9   10   11   12   13   14
[3,]   15   16   17   18   19   20   21
[4,]   22   23   24   25   26   27   28
[5,]   29   30   31   32   33   34   35
[6,]   36   37   38   39   40   41   42
[7,]   43   44   45   46   47   48   49
```

要给主对角线上的数据项加上5，我们有以下代码。

```
n1<-nrow(y)
n2<-ncol(y)
for(i in 1:n1) {
    for(j in 1:n2){
        if(i==j) y[i,j]=y[i,j]+5
    }
}
```

为了再次确认我们确实给那些值加上了5，我们输入y。

```
> y
     [,1] [,2] [,3] [,4] [,5] [,6] [,7]
[1,]    6    2    3    4    5    6    7
[2,]    8   14   10   11   12   13   14
[3,]   15   16   22   18   19   20   21
[4,]   22   23   24   30   26   27   28
[5,]   29   30   31   32   38   34   35
[6,]   36   37   38   39   40   46   42
[7,]   43   44   45   46   47   48   54
```

## 7.6 while循环

while循环的一般格式如下所示。

```
while(条件){
    #
    # 当条件为真时执行此部分
    #
}
```

对于while循环，要记住的最重要的规则是，我们必须有一些条件不为真的情况。下面是一个while循环的例子。

```
i <- 0                # i的初始值
while(i<15) {
    i <- i+2 # 每次加2
    print(i)
}
```

在上面的例子中，我们有条件`i<15`。这意味着当这个条件满足时，程序将执行包含的操作，即给i加2并打印它。`i<-i+2`这一行非常重要。如果省略这一行，我们可能会得到一个无限循环，因为条件`i<15`将永远满足。有时，用户可能更喜欢在while循环中使用TRUE或FALSE作为条件，如下所示。原因之一是通用概念清晰：当为真时，循环将继续。

```
continue <- TRUE
while(continue) {
    #
    # 在此处编写你的代码
    #
    if(条件){ # 例如 if(i>100)
        continue <- FALSE
    }
}
```

在上面的程序中，当if条件满足时，我们将FALSE赋值给continue变量，然后循环将停止。

## 7.7 示例：永续年金的现值

在金融学中，永续年金被定义为“永远以相同间隔发生的相同现金流”，例如每年40美元。另一个例子是每月10美元，永远持续。如果第一次现金流发生在第一期末，我们有以下公式。

PV(永续年金) = c/(1+R) + c/(1+R)² + c/(1+R)³ + ..., (6)

其中c是恒定现金流，R是贴现率。这些现值等价于以下简单公式：

PV(永续年金) = c/R (7)

假设我们每年年末收到100美元，永远持续。如果贴现率为10%，且第一次现金流发生在第一年末，现值是多少？根据上述方程，我们可以快速得到答案：100/0.1=1,000。作为使用循环的一个很好的练习，我们可以通过反复应用以下现值函数来使用循环。

PV=FV/(1+R)^n

显然，我们无法计算无限期的现金流，因此必须假设一个有限的时间范围，例如1,000或5,000期未来现金流。对于这个问题，我们可以认为，当一笔新现金流的现值小于一个微小值（例如1美分，或$0.01）时，我们就停止计算。代码如下。

```r
pv_f<-function(fv,r,n)fv/(1+r)^n
c<-100       # 一个恒定的现金流
r<-0.1       # 折现率
tiny<-0.01   # 1美分
total<-0     # 总和的初始值
i<-1         # i的初始值
#
pv<-pv_f(c,r,i)
while(pv>tiny){
    pv<-pv_f(c,r,i)
    total<-total+pv
    i<-i+1
    print(pv)
}
```

在上面的代码中，条件是pv>tiny。如果这个条件不满足，程序就会停止。

## 7.8 示例：内部收益率

内部收益率被定义为使净现值等于零的折现率。从某种意义上说，它是使所有收益的现值等于所有成本的现值的折现率。让我们用Excel来说明它的用法。假设我们今年（即时间0）投资$100。未来三年的现金流分别为$40、$50和$60。这项投资的内部收益率是多少？根据Excel的IRR函数，我们得到的值是21.648%，如下所示。

| | A | B | C | D |
|---|---|---|---|---|
| 1 | 0 | -100 | 21.648% | =IRR(B1:B4) |
| 2 | 1 | 40 | | |
| 3 | 2 | 50 | | |
| 4 | 3 | 60 | | |

我们可以很容易地验证0.21648使净现值为零，如下所示。

```r
pv_f<-function(fv,r,n)fv/(1+r)^n
> irr<-0.21648
> -100+pv_f(40,irr,1)+pv_f(50,irr,2)+pv_f(60,irr,3)
[1] -0.0003535816
```

对于这种情况，我们可以编写一个程序来搜索所有可能的利率，从0%到100%。然后我们选择净现值最小的折现率。我们定义一个myNPV函数，它只有一个输入变量：r，如下所示。

```r
pv_f<-function(fv,r,n)fv/(1+r)^n
cashFlows<-c(-100,40,50,60)
myNPV<-function(r){
    n<-length(cashFlows)
    npv<-0
    for(i in 1:n){
        fv<-cashFlows[i]
        pv<-pv_f(fv,r,(i-1))
        npv<-npv+pv
    }
    return(npv)
}
```

逻辑如下：我们将计算所有可能折现率（例如10,000个或一百万个）的净现值。净现值最小（即最接近零）的利率就是我们的解。

- 步骤1：定义一个名为small的变量，并给它一个任意大的值。
- 步骤2：使用第一个折现率计算净现值。
- 步骤3A：如果这个净现值小于small中的值，我们
    - a) 用这个净现值替换它，并且
    - b) 用当前折现率替换irr。
    - 转到步骤4。
- 步骤3B：如果这个净现值大于small中的值，转到步骤4。
- 步骤4：使用下一个折现率，重复步骤2和3（3A或3B）。
- 步骤5：循环结束后，irr的最终值就是我们的解。

在下面的代码中，我们将多次调用myNPV函数（见下面的代码）。

```r
small<-10000
r<-0
irr<--9
while(r<1){
    npv<-abs(myNPV(r))
    if(npv<small){
        small<-npv
        cat('small=',small,"\n")
        irr<-r
    }
    r<-r+0.00001  # 给折现率增加一个微小值
}
```

请注意，输出与Excel的输出完全相同。

```r
> irr  #  [1] 0.21648
```

## 7.9 无限循环及其停止方法

在上一节中，我们了解到，如果程序员在使用while循环时遗漏了增量值，我们最终会陷入无限循环。要停止这样的无限循环，我们可以点击R顶部工具栏上的红色停止图标。

![](img/0652452c78b72830466692f6bfd32d0d_234_0.png)

为什么下面的代码有问题？

```r
i <- 20
while(i>15) {
    i<-i+1
    print(i)
}
```

要停止当前计算，我们可以点击菜单栏上的“Misc”，然后选择“Stop current computation”，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_234_1.png)

## 7.10 while循环中的相等条件

假设我们试图基于一个函数寻找一个解，而结束循环的条件是误差等于零。因此，我们的运行条件是diff!=0，其中!=表示不等于，如下所示。

```r
target <- 10
ourValue<-20
diff<-ourValue-target
while(diff!=0) {
    #
    # 我们的代码在这里
    #
}
```

在上面的代码中，假设我们的值从20向10逼近目标。当diff==0时，这个程序将终止。

```r
target <- 10
x<-20
diff<-x-target
while(diff!=0) {
    x<-x-1
    diff<-x-target
    print(diff)
}
```

然而，很有可能我们会陷入无限循环。

```r
target <- 10
x<-20
diff<-x-target
while(diff!=0) {
    x<-x-1.1
    diff<-x-target
    print(diff)
}
```

原因是条件可能永远无法满足。因此，我们应该小心使用相等（==）和不相等（!=）条件。

## 7.11 检测到错误后停止

设置断点会使我们的调试工作更有效率。

```r
# 当发生错误时添加一个断点
dd<-function(n){
    if (is.numeric(n)==FALSE) stop("Input should be numeric!")
    return(2*n)
}
```

我们可以通过以下两种情况来测试它：输入一个整数和输入一个字符。

```r
> dd(2)
[1] 4
> dd('live')
Error in double("live") : Input should be numeric!
```

## 7.12 repeat{}和break

另一种实现循环的方法是使用repeat语法。基本格式如下。

```r
repeat{
    #
    # 你的代码在这里
    #
    if(condition){
        break
    }
}
```

下面的例子在i小于或等于12时打印i。

```r
i<-1
repeat{
    print(i)
    i<-i+1
    if(i>12)break
}
```

在上面的代码中，当i大于12时，循环将停止，即中断循环。

## 7.13 向量的长度与矩阵的维度

如前所述，我们的程序可能需要处理n个项目，即一维的观测集。对于这些情况，我们可以使用向量（定义为列变量），然后使用length()函数获取其观测数量。

```r
> x<-c(1,2,4.5,7,9)
> x
[1] 1.0 2.0 4.5 7.0 9.0
> length(x)
[1] 5
```

矩阵是二维的数据集或变量。我们可以使用cbind()函数将两个向量连接成一个矩阵，例如cbind(vector1, vector2)。

```r
> x<-c(1,2,4.5,7,9)
> y<-c(0.3,0.2,0,4,5)
> z<-cbind(x,y)
> z
     x    y
[1,] 1.0  0.3
[2,] 2.0  0.2
[3,] 4.5  0.0
[4,] 7.0  4.0
[5,] 9.0  5.0
```

在上面的例子中，x和y都是向量，而z是一个矩阵。有时，我们需要知道一个向量包含多少个数据点（值），即向量的长度。在这些情况下，使用length()函数。

```r
> x<-c(1:20,4:22,9)
> n<-length(x)
> n  # [1] 40
```

对于矩阵，我们使用nrow()函数获取行数，使用ncol()函数获取列数。

```r
> x<-matrix(0,3,4)
> x
     [,1] [,2] [,3] [,4]
[1,]    0    0    0    0
[2,]    0    0    0    0
[3,]    0    0    0    0
> nrow(x)  # [1] 3
> ncol(x)  # [1] 4
```

或者，我们可以使用dim()函数代替。

```r
> dim(x)
[1] 3 4
> n<-dim(x)
> n[1]    # [1] 3
> n[2]    # [1] 4
```

下面是一个简单的if()条件。

```r
> x<-10
> if(x>0) print(" x>0")
```

假设我们有以下简单的数据集，只有两列。

```r
> x
> year<-c(1991,1992,1993,1994)
> ret<-c(0.01,0.02,0.03,0.034)
> data<-cbind(year,ret)
> data
      year    ret
[1,]  1991  0.010
[2,]  1992  0.020
[3,]  1993  0.030
[4,]  1994  0.034
```

这里，我们想要获取数据的一个子集，例如1992年之后的年份。

```r
> x<-subset(data,year>1992)
> x
      year    ret
[1,]  1993  0.030
[2,]  1994  0.034
```

## 7.14 使用条件来引导流程

条件，如if()、if else()、else()函数，通常用于操作数据和/或重定向我们程序的流程。假设我们有一个R数据集，包含数千只股票多年来的每日回报数据，但我们可能只对某一年的几只股票感兴趣。要选择2010年的IBM，我们可以发出类似于以下的命令following code: if(ticker == "IBM" & year==2010), where "&" is the logic and.

## 7.15 if() 函数/条件

在以下代码中，我们为名为 `decision` 的变量设置了一个默认值：当项目的净现值（NPV）为正时，我们接受该项目。否则，根据净现值规则，我们拒绝该项目。

```
>decision<-"reject the project"
>if(npv>0) decision<-"accept the project"
>print(decision)
```

## 7.16 if-else 函数

If-else 是另一种广泛使用的结构（参见以下示例）。

```
x<-10
if(x>0){
    print("x>0")
    # your code here
} else {
    print("x<=0")
    # your other code here
}
```

在上面的代码中，我们将 x 值分为两组。

## 7.17 ifelse 函数/条件

如果你熟悉 Excel 的 `if()` 函数，那么理解这个函数将非常简单。首先，让我们看看 Excel `if()` 函数的结构。假设单元格 A1 中有一个数字 10。单元格 A2 中的公式是 `=if(A1>0, "Positive", "negative or zero")`，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_239_0.png)

Excel `if()` 函数的结构是：如果条件满足，则显示第一个值，否则显示第二个值。R 的 `ifelse` 函数行为方式相同。

```
> a<-10
> ifelse(a>0,"positive","negative or zero")
[1] "positive"
```

## 7.18 if()-else if()-else() 组合

对于多组分类，我们可以将一个 `if()` 条件与多个 `else if()` 条件组合。下面，我们生成一个函数，将百分制成绩转换为对应的字母等级。

```
letter_grade<-function(grade){
    if(grade>=90){
        final<-"A"
    } else if(grade>=85){
        final<-"B+"
    } else if(grade>=80){
        final<-"B"
    } else if (grade>=70){
        final<-"C"
    } else if (grade>=60){
        final<-"D"
    } else{
        final<-"Fail"
    }
    return(final)
}
```

调用该函数很简单。

```
> letter_grade(90)   # [1] "A"
> letter_grade(89)   # [1] "B+"
> letter_grade(79)   # [1] "C"
> letter_grade(50)   # [1] "Fail"
```

## 7.19 if() 和 stop() 组合

在我们的终值函数中，利率不应为负。在这种情况下，我们使用 `if()` 和 `stop()` 组合。

```
fv_f<-function(pv,r,n){
    if(r<0)stop("interest rate is negative")
    return(pv*(1+r)^n)
}
```

我们可以通过输入负利率来测试这个组合。

```
> fv_f(100,0.1,1)
[1] 110
> fv_f(100,-0.1,1)
Error in fv_f(100, -0.1, 1) : interest rate is negative
```

## 7.20 逻辑“或”

逻辑 OR 意味着如果给定的任何一个条件满足，我们就进入下一步。

```
> x<-1
> y<-3
> if(x>0 | y>0) cat("at least one is positive \n")
at least one is positive
```

在以下代码中，我们选择市值大于 2000 或小于 50 的股票。

```
>path<-"http://datayyy.com/data_R/"
>file<-"marketCap.RData"
>infile<-paste0(path,file)
>x<-get(load(url(infile)))
>b<-subset(x,MARKETCAP>20000 | MARKETCAP <=5)
>head(x)
>head(b)
```

相关的两个输出如下所示。

```
> head(x)
  SYMBOL                                NAME MARKETCAP EXCHANGE
1      A Agilent Technologies, Inc.   12852.3     NYSE
2     AA                          Alcoa Inc.   28234.5     NYSE
3   AA-P                          Alcoa Inc.      43.6     AMEX
4    AAC                  Ableauctions.Com Inc      4.3     AMEX
5    AAI              AirTran Holdings, Inc.     156.9     NYSE
6    AAP              Advance Auto Parts Inc    3507.4     NYSE
> head(b)
  SYMBOL                                NAME MARKETCAP EXCHANGE
2     AA                          Alcoa Inc.   28234.5     NYSE
4    AAC                  Ableauctions.Com Inc      4.3     AMEX
20 ABK-PZ Ambac Financial Group, Inc.       0.0     NYSE
28    ABT                  Abbott Laboratories   87088.2     NYSE
32    ABX              Barrick Gold Corporation   42807.1     NYSE
39    ACL                          ALCON INC   49575.8     NYSE
```

## 7.21 逻辑“与”

在 R 中，我们使用与号“&”来表示逻辑 AND。

```
> x<-1
> y <- -3
> if(x>0 & y>0) print("both positive")
```

在以下代码中，我们选择所有市值大于 1000 的纽约证券交易所（NYSE）股票。

```
>path<-"http://datayyy.com/data_R/"
>file<-"marketCap.RData"
>infile<-paste0(path,file)
>x<-get(load(url(infile)))
>a<-subset(x,MARKETCAP>1000 & EXCHANGE=="NYSE")
>head(x)
>head(a)
```

两个输出如下所示。

```
> head(x)
  SYMBOL                                    NAME MARKETCAP EXCHANGE
1      A                    Agilent Technologies, Inc.  12852.3     NYSE
2     AA                              Alcoa Inc.  28234.5     NYSE
3   AA-P                              Alcoa Inc.     43.6     AMEX
4    AAC                    Ableauctions.Com Inc      4.3     AMEX
5    AAI                    AirTran Holdings, Inc.    156.9     NYSE
6    AAP                    Advance Auto Parts Inc   3507.4     NYSE
> head(a)
  SYMBOL                                    NAME MARKETCAP EXCHANGE
1      A                    Agilent Technologies, Inc.  12852.3     NYSE
2     AA                              Alcoa Inc.  28234.5     NYSE
6    AAP                    Advance Auto Parts Inc   3507.4     NYSE
9    AAV                    ADVANTAGE ENERGY INCOME FUND   1674.4     NYSE
11    AB Alliance Capital Management Holding L.P.   4031.7     NYSE
13   ABB                              ABB LTD   8102.7     NYSE
```

## 7.22 各种条件的组合

当我们有不同类型的组合时，我们应该测试我们的代码。例如，我们有两个变量 x 和 y，我们的条件是：如果至少有一个变量为正，并且 x 是偶数，那么我们打印“pass”。

```
> x<-7
> y<-9
> if((x>0 | y>0) & x%%2==1) print("pass ")
```

在上面的代码中，我们有一对括号来组合 `x>0` 和 `y>0`。下面是逻辑流程。

步骤 1：为每个条件命名：condition1、condition 2 和 condition 3
步骤 2：if((condition1 | condition 2) & condition3)
步骤 3：根据优先级，简化我们的条件：condition4 = condition1 | condition2。现在我们有 if(condition4 & condition3)

由于我们有三个条件，每个条件都有两种状态：True 和 False，我们最终得到 8 种情况，如下表所示。

表 7.2 基于三个条件的各种情况

| 情况 | cond1 | cond2 | cond3 | cond4 | 结果 |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 |
| 2 | 1 | 1 | 0 | 1 | 0 |
| 3 | 1 | 0 | 1 | 1 | 1 |
| 4 | 1 | 0 | 0 | 1 | 0 |
| 5 | 0 | 1 | 1 | 1 | 1 |
| 6 | 0 | 1 | 0 | 1 | 0 |
| 7 | 0 | 0 | 1 | 0 | 0 |
| 8 | 0 | 0 | 0 | 0 | 0 |

在上表中，cond1、cond2 和 cond3 下的三列是关键。cond4 下的列基于 cond1 和 cond2 之间的逻辑或。例如，根据情况 #1，由于两个条件都为 True，condition 4 将为 True。最后一列基于 cond3 和 cond4。下面的代码呢？

```
> if(x>0 | y>0 & x%%2==1) print("pass ")
```

## 7.23 paste() 和 paste0()

在接下来的几节中，我们将展示如何编写一个循环来从 SEC 平台下载所有季度指数文件。要将两个字符串连接在一起，我们可以使用 `paste()` 或 `paste0()`。

```
> a<-"I love"
> b<-"dogs"
> d<-paste(a,b)
> d
[1] "I love dogs"
```

我们可以使用分隔符，例如逗号。

```
> paste(a,b,sep=",")
[1] "I love,dogs"
```

显然，`sep` 的默认值是空格/空格。如果我们不希望中间有任何内容，我们可以指定 `sep=""`，如下所示。

```
years<-2010:2021
paste("year",years,sep="")
[1] "year2010" "year2011" "year2012" "year2013"
[5] "year2014" "year2015" "year2016" "year2017"
[9] "year2018" "year2019" "year2020" "year2021"
```

对于上述情况，另一种选择是使用 `paste0()` 函数，如下所示。

```
> paste0("abc","dd")
[1] "abcdd"
```

## 7.24 转储 SEC 指数文件：步骤 1

在接下来的几节中，我们将展示如何使用双重循环从 SEC 网站 https://www.sec.gov/Archives/edgar/full-index/ 下载所有季度指数文件。下表显示了此过程。本节是步骤 1。

表 7.3 下载所有 SEC 季度指数 zip 文件的步骤

| 步骤 | 操作 |
|---|---|
| 1 | 手动下载一个季度指数文件（zip 文件） |
| 2 | 编写一个 3 行的 R 程序来下载相同的 zip 文件 |
| 3 | 生成两个名为 `year` 和 `quarter` 的变量来下载相同的 zip 文件，即在你的三行程序中嵌入这两个变量 |
| 4 | 随机选择一个年份，例如 `year=2020`，为 4 个季度编写一个循环，例如 `for(quarter in 1:4)` |
| 5 | 编写一个双重循环：`year` 从 1993 到 2020，`quarter` 从 1 到 4 |

https://www.sec.gov/Archives/edgar/full-index/ 的顶部部分如下图左侧所示。

![](img/0652452c78b72830466692f6bfd32d0d_244_0.png)

起始年份是1993年。我们可以手动下载一个季度的索引文件。让我们尝试2020年的第二季度，如上图右侧所示。我们可以先下载company.zip文件，然后解压它。压缩包中包含的company.idx是一个文本文件。索引文件的前几行如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_245_0.png)

![](img/0652452c78b72830466692f6bfd32d0d_245_1.png)

文件的顶部是标题部分，包括描述、日期（文件生成时间）、电子邮件地址和ftp位置。虚线下的主要数据包含5个数据项：公司名称、表格类型、CIK（中央索引密钥，SEC使用的公司标识符）、归档日期和文本文件的位置。为什么我们将最后一个数据项称为位置？让我们以第一条记录的最后一个数据项为例。

```
edgar/data/1795031/0001795031-20-000001.txt
```

回想一下，索引文件的网站如下。

```
https://www.sec.gov/Archives/edgar/full-index/2020/QTR2/
```

将这两行组合起来，我们最终得到以下链接：https://www.sec.gov/Archives/edgar/data/1795031/0001795031-20-000001.txt。使用网页浏览器，当我们复制并粘贴上述链接时，我们将看到以下文件。

![](img/0652452c78b72830466692f6bfd32d0d_246_0.png)

## 7.25 转储SEC索引文件：步骤2

我们可以编写一个简单的程序，仅需3行代码，来下载上述zip文件。在此之前，我们必须验证2020年第二季度的链接：https://www.sec.gov/Archives/edgar/full-index/2020/QTR2/company.zip。我们可以手动下载以双重确认。使用R语言，我们有以下三行代码。

```
>path1<-'https://www.sec.gov/Archives/edgar/'
>path2<-'full-index/2020/QTR2/'
>infile<-paste0(path1,path2,'company.zip')
>outfile<-'index2020Q2.zip'
>download.file(infile,outfile)
```

在上面的代码中，“wb”表示二进制文件。运行上述三行代码后，我们将得到以下结果。

```
trying URL 'https://www.sec.gov/Archives/edgar/full-index/2020/QTR2/company.zip'
Content type 'application/zip' length 3469949 bytes (3.3 MB)
downloaded 3.3 MB
```

第三条命令后的消息表明我们已成功下载了zip文件。

## 7.26 转储SEC索引文件：步骤3

在上面的两个部分中，我们有两个变量：year和quarter。我们可以将2020和2分别赋值给名为year和quarter的这两个变量。从某种意义上说，我们的输入和输出文件取决于这两个变量，如下所示。

```
path<-"https://www.sec.gov/Archives/edgar/full-index/"
year<-2020
quarter<-2
inFile<-
paste0(path,year,"/QTR",quarter,"/company.zip")
outFile<-paste0("index",year,"Q",quarter,".zip")
download.file(inFile,outFile)
```

为了避免上述消息，我们可以使用quiet=T。

```
download.file(inFile,outFile,quiet=T)
```

## 7.27 转储SEC索引文件：步骤4

对于给定的年份，例如2020年，我们使用一个循环下载4个季度的索引文件。

```
path1<-"https://www.sec.gov/Archives/"
path2<-"edgar/full-index/"
year<-2020
for(quarter in 1:4){
    temp<-paste0("/QTR",quarter,"/company.zip")
    infile<-paste0(path1,path2,year,temp)
    outfile<-paste0("index",year,"Q",quarter,".zip")
    download.file(infile,outfile,quiet=T)
}
```

由此，我们最终得到一个包含两个循环的完整程序：

```
path1<-"https://www.sec.gov/Archives/"
path2<-"edgar/full-index/"
for(year in 2000:2002){
    for(quarter in 1:4){
        temp<-paste0("/QTR",quarter,"/company.zip")
        infile<-paste0(path1,path2,year,temp)
        outF<-paste0("index",year,"Q",quarter,".zip")
        download.file(infile,outF,quiet=T)
    }
}
```

## 7.28 捕获错误：tryCatch()函数

本节是可选的。当远程数据集不存在时，我们会收到错误消息。对于这些情况，我们的程序会停止。有时，程序员更倾向于捕获错误并继续运行程序。假设我们计划下载500个位于远程的数据集；我们可以编写一个循环来实现这个目标。然而，如果某些数据文件不存在，我们的程序将被多次中断。假设我们使用一个从1到500的for()循环。当第45个文件不存在时，我们必须将循环设置为for(i in 46:500)。如果我们必须多次重置循环，这将极其烦人，因此我们可以使用tryCatch()函数。首先，让我们看一个简单的例子。

```
> sqrt(3)
[1] 1.732051
> sqrt('abc')
Error in sqrt("abc") : non-numeric argument to mathematical function
```

使用以下代码，我们可以生成自己的错误消息。

```
a<-'ABC'
tryCatch(sqrt(a),
error = function(e)
print("You can't calculate the square root of a character"))
```

对于上面讨论的远程数据集，我们有以下代码。

```
path<-"http://datayyy.com/data_csv/"
infile<-paste0(path,"abc.csv")
tryCatch({
    x<-read.csv(infile)
},
error = function(e){
    cat("  Error message: no such link\n")
})
```

输出是我们的错误消息。

Error message: no such link

tryCatch()函数的总体语法如下。

```
result = tryCatch({
expression
}, warning = function(w) {
  warning-handler-code
}, error = function(e) {
  error-handler-code
}, finally = {
  cleanup-code
})
```

## 7.29 转储SEC索引文件：备用方案

许多数据平台允许用户手动下载其数据集。另一方面，它们不喜欢用户通过编写程序来转储其数据集。这种情况经常发生，突然间，我们的学生无法使用R或Python下载数据。出于使用双重循环转储SEC company.zip文件的实际目的，我们有一个备用位置：http://datayyy.com/sec/，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_249_0.png)

该网站没有包含所有与SEC季度索引文件相关的信息。然而，出于实际目的，它已经足够好了，因为学生/学习者可以通过R或Python编写双重循环来下载几年的SEC季度索引文件。

## 7.30 总结

在本章中，我们讨论了几个重要的概念和相关函数，例如for循环和while循环。最常用的循环是for()循环；其简单性可能是主要原因。之后，我们解释了各种条件，如if、if-else-if和else函数。用户可以应用这些条件来管理其程序的流程。

在下一章，*第8章：简单绘图和图形*，我们将解释如何使用R生成各种绘图和图形，如散点图、折线、曲线和直方图。然后，我们将讨论如何添加标题、副标题、y轴和x轴标签，甚至希腊字母。作为可选部分，我们将展示如何生成动态GIF（图形交换格式）、添加音乐，甚至添加你自己的声音到这样的动态GIF中。

## 参考文献

The R Manuals, 2020, https://cran.r-project.org/manuals.html

## 附录A：对于第4周（第7章），运行以下代码

```
source("http://datayyy.com/rpy/week5.txt")
```

```
*------------------------------------------------------------*
* Programming for Data Analytics          2022 by Yan         *
*------------------------------------------------------------*
* .c1  R basics                                              *
* .c2  Simple R functions                                    *
* .c3  Open data                                             *
* .c4  Data input                                            *
* .c5  Simple data manipulation                              *
* .c6  Data output                                           *
* .c7  Loops,if else, logic or, and                          *
*------------------------------------------------------------*
* >.c7       # go to chapter 7                               *
* >.uu       # go to the utility menu                        *
* >.rpy      # back to this menu                             *
*------------------------------------------------------------*
```

## 附录B：要查看第7章的内容，我们输入 .c7

```
> .c7
function(i){
" i  Chapter 7:Loops and conditions
-  ----------------------------------------
1  What is a loop?
2  Why loops are important?
3  For loops
4  While loops
5  An infinite loop
6  stop on the menu bar
7  break command
8  repeat() loops
9  embedded loops
10 double loops
11 if() condition
12 if() stop() condition
13 if() else if(), else()
14 logic: TRUE and FALSE
15 logic 'or', logic 'and' and logic 'not'
16 stopifnot() function
17 implied logic 'and' and 'or'
18 use next in a loop
19 Videos
20 Links

Example #1:> .c7    # get the above list
Example #2:> .c7(1) # see the first explanation
```

## 练习

7.1  为什么我们首先需要循环？提供3个需要循环的例子。
7.2  通常存在多少种类型的循环？
7.3  假设我们有一个包含500只股票的数据集。我们如何从中随机选择50只股票？我们如何将这个过程重复20次？
7.4  for()循环的格式是什么？给出3个例子。
7.5  while()循环的一般格式是什么？如果条件永远无法满足，这重要吗？提供3个例子。
7.6  for循环和while循环之间有什么区别？
7.7  while循环和repeat循环之间有什么区别？
7.8  以下代码可能存在什么潜在问题？

```
tiny<-1e-5
while(diff>tiny) {
#
```

# 我们的代码在此
diff <- ourvalue - target
}

```
> head(.x)
  DATE       MKT_RF      SMB        HML        RF
1 1926-07-01  0.0296 -0.0230 -0.0287  0.0022
2 1926-08-01  0.0264 -0.0140  0.0419  0.0025
3 1926-09-01  0.0036 -0.0132  0.0001  0.0023
4 1926-10-01 -0.0324  0.0004  0.0051  0.0032
5 1926-11-01  0.0253 -0.0020 -0.0035  0.0031
6 1926-12-01  0.0262 -0.0004 -0.0002  0.0028
```

7.9 什么是隐式循环？请给出3个例子。

7.10 在 http://datayyy.com/data_R/ff3Monthly.RData 下载数据集。前几行如下所示。

```
> head(.x)
  DATE       MKT_RF      SMB        HML        RF
1 1926-07-01  0.0296 -0.0230 -0.0287  0.0022
2 1926-08-01  0.0264 -0.0140  0.0419  0.0025
3 1926-09-01  0.0036 -0.0132  0.0001  0.0023
4 1926-10-01 -0.0324  0.0004  0.0051  0.0032
5 1926-11-01  0.0253 -0.0020 -0.0035  0.0031
6 1926-12-01  0.0262 -0.0004 -0.0002  0.0028
```

编写一个简单的程序来估计 MKT_RF、SMB、HML 和 RF 的均值和标准差。对年度数据进行同样的操作。

7.11 为什么我们要关心 `if()` 条件？请给出3个例子。

7.12 `if() else()` 和 `ifelse()` 条件有什么区别？

7.13 以下代码有什么问题？
`If(x=0) print("x is zero")`

7.14 解释以下代码第二行的含义。
> y=0
> while(y <5){ print( y<-y+1) }

7.15 解释以下代码的目的。

```
df <- data.frame(X=c(), R=c())
x0<-10
x <- x0
continue <- TRUE
while(continue) {
  xi <- (11 * x) %% 16
  df <- rbind(df, data.frame(X=x, R=xi))
  x <- xi
  if(xi == x0){
    continue <- FALSE
  }
}
```

7.15 使用以下命令下载一个包含1000个流行男孩名字的R数据集。

```
> path <- "http://datayyy.com/data_R/"
> infile <- paste0(path, "top1000boyNames.RData")
> load(infile)
> boyNames <- .x
> head(boyNames)
      NAME
1     Liam
2     Noah
3  William
4    James
5    Logan
6 Benjamin
```

现在，编写一个R程序随机选择50个名字，然后重复此过程50次。

7.16 对女孩名字重复上述练习。R数据集的名称是 `top1000girlNames.RData`。

7.17 调试以下程序。目标是生成一个变量 Y，其值为 `2*i+5`（i 是从1到10的中间变量），并为给定的 i 打印它。中间变量 i 的取值范围是1到10。

```
for(I in 1:10)
Y<-2*i+5
print(y)
```

7.18 在本章中，我们讨论了如何为给定的一组现金流（包括当前和未来的现金流）和折现率估算项目的净现值（NPV）。编写相应的 `NPV_f(cashFlows,discountRate)` 函数。

7.19 请注意，Excel 的 NPV 函数实际上是一个现值（PV）函数。编写一个R函数来模拟 Excel 的 NPV 函数。

7.20 编写一个R函数来计算BMI（身体质量指数），定义为体重（公斤）除以身高（米）的平方。
BMI=W/H²=kg/m²

有两种输入类型：1) 直接输入公斤和米，以及 2) 输入英尺（或英寸）和磅。修改程序以包含以下信息：在提供BMI值后，根据其对应的范围显示以下文本。

| BMI | 描述 |
|---|---|
| <18.5 | 体重过轻 |
| 18.5 到 25 | 正常 |
| 25 到 30 | 超重 |
| >30 | 肥胖 |

7.21 以下代码可能存在什么问题？

```
c<-100       # 一个恒定的现金流
r<-0.1       # 折现率
             # 验证公式 =c/r
tiny<-0.01   # 1分钱
```

```
total<-0       # 初始值
i<-1           # 初始值
#
while(pv>tiny){
    pv<-pv_f(c,r,i)
    total<-total+pv
    i<-i+1
    print(total)
}
```

7.22 在金融中，年金被定义为“在接下来的n个时期内，发生在相同时期的相同现金流”。一个例子是未来5年每年10美元。如果第一次现金流发生在第一期期末，我们有以下公式。
PV(年金) = C/(1+R) + c/(1+R)² + ... + c/(1+R)ⁿ, (1)
其中 c 是恒定现金流，R 是折现率，n 是期数。这些现值等同于以下简单的公式。
PV(年金)=c/R * (1 – c/(1+R)ⁿ) (2)
假设我们在未来5年的每年年底收到100美元。如果折现率是2.43%，现值是多少？使用两种方法，即应用公式(1)和(2)。

7.23 在本章中，我们展示了三行代码来获取一个特定的备案文件。索引是2020年第二季度。
path<-"https://www.sec.gov/Archives/"
file<-"edgar/data/1795031/0001795031-20-000001.txt"
download.file(infile,'c://temp/test.txt')
编写一个R程序来下载2020年第二季度的所有备案文件。

7.24 密苏里州人口普查数据中心提供许多与2010年人口普查相关的SAS数据集。他们收集的详细表格称为摘要文件1，来自2010年十年一次的人口普查，可以在 https://mcdc.missouri.edu/cgi-bin/uexlore?/pub/data/sf12010 下载。数据集的顶部部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_254_0.png)

首先，手动下载一两个SAS数据集。然后编写一个R程序来完成此操作。在解决所有错误后，编写一个循环将所有数据集下载到您的计算机。

7.25 通过搜索短语“SEC financial statement data sets”后，我们会找到以下网页链接：https://www.sec.gov/dera/data/financial-statement-data-sets.html。与数据下载相关的顶部部分如下所示。

## 数据下载

| 文件 | 格式 | 大小 |
|---|---|---|
| 2020 Q4 | ZIP | 40.24 MB |
| 2020 Q3 | ZIP | 39.64 MB |

底部部分如下所示。

| 文件 | 格式 | 大小 |
|---|---|---|
| 2009 Q2 | ZIP | 159.68 KB |
| 2009 Q1 | ZIP | 13.34 KB |

1) 编写一个R循环来下载从2009年第一季度到2020年第四季度的所有zip文件。
2) 这些zip文件的总大小是多少？
3) 2020年第四季度的压缩比是多少？压缩比是未压缩文件的大小除以zip文件的大小。例如，2020年第三季度的压缩大小为39.64 MB。
4) 每个zip文件中包含多少个文件？

7.26 年金被定义为在n个时期内以相同间隔发生的相同现金流。下面显示了几个例子。

示例 #1：第一次现金流从第3年开始，最后一次在第20年。

```
        C       C       C       C
|-----|-----|-----|-----|... |-----|
0     1     2     3     4    19    20
```

示例 #2：第一次现金流从第1年开始，最后一次在第n年。

```
    C       C       C       C       C
|-----|-----|-----|... |-----|
0     1     2     3    n-1    n
```

示例 #3：一个通用的例子：第一次现金流从k开始，最后一次在k+n-1。

```
            C       C       C       C
|-----|-----|-----|... |-----|... |-----|
0     1     2     3     k    k+1   k+n-2  k+n-1
```

假设所有这些现金流都发生在每期期末，并且第一次现金流发生在第一期期末（示例 #2）。那么我们有以下公式来估算未来值。
FV(年金)=c/R * ((1+R)^n -1) (3)
如果一个人在40年里每年年底存500美元，未来值是多少？假设年折现率为5%，并且第一次现金流发生在第一年年底。

1) 为上述方程编写一个R函数。

2) 使用至少两种类型的循环来计算未来值。

3) 如果第一次现金流发生在第5年年底，未来值是多少？

7.27 调试以下代码。

```
> inFile <- 'https://www.sec.gov/Archives/edgar/full-index/2021/QTR2company.zip'
> outFile <- '2021Q2.zip'
> download.file(inFile, outFile)
```

## 第8章

## 使用R绘制简单图表和图形

### 引言

一图胜千言。在本章中，我们将讨论如何使用R生成各种图表或图形，例如折线图、曲线图、散点图、饼图、直方图和阴影区域。作为可选部分，我们将展示一些动画示例，例如移动的GIF（图形交换格式）并为其添加音乐，甚至是我们自己的声音到这些移动的GIF中。同样，这部分不是本课程所要求的，这里提供纯粹是为了乐趣。特别是，我们将涵盖以下主题：

- 绘制简单图形和标准正态分布
- 添加标题、副标题以及x轴和y轴的标签
- 绘制阴影区域
- 添加希腊字母并输出PDF文件
- png R包
- 使用截图工具保存我们的图形
- 使用R导出图形
- 可选：将多个图形组合在一起

## 8.1 最简单的图形

在本节中，我们将讨论简单的绘图。第一个只有一行代码。

```
> plot(sin,-pi,pi)
```

`plot` 是函数名，`pi` 是保留变量名，其值为3.141593。

```
> pi
[1] 3.141593
```

相关的输出如下所示。

## 第8章

通常，图表表示两个变量 x 和 y 之间的关系。接下来是一个展示两者之间线性关系的例子。

```r
> x<-1:30
> y<-2*x+5
> plot(x,y)
```

对应的图形如下所示。

在上图中，每个小圆圈代表一个数据点。

```r
> x<-seq(-3,3,by=0.25)
> y<-4+2*x^2
> plot(x,y,type='l')    # 小写字母 L
```

输出结果如下所示。

### 8.2 绘制更粗的线条

很多时候，我们的图形不够引人注目。原因之一是线条不够粗。让我们通过以下代码看一个简单的图形。

```r
plot(sin,-4,4)
```

输出结果如下所示。

要控制线条的粗细，我们为 `lwd` 参数（变量）赋予一个相对较大的值。其默认值为 1。

```r
plot(sin,-4,4,lwd=4)
```

新的图形如下所示。

### 8.3 添加标题以及 x 轴和 y 轴标签

为我们的图形添加标题以及 x 轴和 y 轴标签是一个好主意。下面，我们生成一条简单的直线。

```r
x<-1:10
y<-3+2*x
myTitle<-"our example"
xTitle<-"x-value"
yTitle<-"y-value"
plot(x,y,xlab=xTitle,ylab=yTitle,main=myTitle)
```

图形如下所示。

### 8.4 散点图

散点图显示了两个变量 x 和 y 之间的数据点。下面，我们为 x 和 y 值生成两组介于 0 和 1 之间的随机值。

```r
> set.seed(12345)
> x<-runif(100)
> y<-runif(100)
> plot(x,y)
```

图形如下所示。x 和 y 的范围都是从 0 到 1。

例如，第一对数据将是：

```r
> x[1]
[1] 0.7209039
> y[1]
[1] 0.2944654
```

从前 5 对数据中，我们可以轻松地在下图中找到第一对数据的位置。

```r
> plot(x[1:5],y[1:5],lwd=4)
```

### 8.5 直方图

通过使用直方图，我们可以看到数据集的分布情况。例如，我们可以找到出现频率最高的区域，以及任何关于分布偏斜（是否不对称）的线索。

```r
> set.seed(123)
> x<-rnorm(100)
> hist(x)
```

在上面的代码中，`set.seed()` 函数用于帮助读者在使用相同种子（本例中为 123）时获得相同的随机数序列。`rnorm(n)` 函数将从标准正态分布中抽取 n 个随机数。如果我们打算从标准正态分布中抽取随机数，可以使用 `rnorm(n, mean, std)`，其中 `mean` 和 `std` 是正态分布的均值和标准差。显然，它们的默认值分别为 0 和 1。输出结果如下所示。

我们的下一个例子展示了对数市值的分布。

```r
> path<-"http://datayyy.com/data_R/"
> file<-'marketCap.RData'
> infile<-paste0(path,file)
> x<-get(load(url(infile)))
> head(x,2)
  SYMBOL NAME MARKETCAP EXCHANGE
1      A Agilent Technologies, Inc. 12852.3 NYSE
2     AA Alcoa Inc. 28234.5 NYSE
>mktcap<-x$MARKETCAP
>mktcap2<-na.omit(mktcap) # 移除 NA
> mean(mktcap2) # [1] 3153.735
> sd(mktcap2) # [1] 13903.65
> logmktcap<-log(mktcap2)
> hist(logmktcap)
```

图形如下所示。

上图的中心点在 8 附近。

```r
> log(mean(mktcap2))
[1] 8.056343
```

### 8.6 plot() 函数的基本结构

输入 `help(plot)` 后，你将获得关于 `plot()` 函数的更多信息。

```r
## 默认 S3 方法：
plot(x, y = NULL, type = "p", xlim = NULL, ylim = NULL,log = "", main = NULL, sub = NULL, xlab = NULL, ylab = NULL,ann = par("ann"), axes = TRUE, frame.plot = axes,panel.first = NULL, panel.last = NULL, asp = NA,xgap.axis = NA, ygap.axis = NA, ...)
```

### 8.7 饼图

饼图可以生动地显示几个组之间的百分比差异。让我们看一个最简单的例子：我们有三个值，分别是 20、30 和 50。

```r
> p<-c(20,30,50)
> pie(p)
```

对应的饼图如下所示。

显然，第三部分占整个饼图的 50%，而另外两部分分别占 20% 和 30%。我们也可以轻松地为这三个部分添加名称和一个标题。

```r
>p<-c(20,30,50)
> names<-c("MD", "PA", "NY")
> pie(p,labels=names,main="Students from 3 states")
```

假设有 9、10、14、16 和 8 名学生分别获得了 A、A-、B+、B 和 C 的成绩。我们可以绘制一个饼图来比较它们。

```r
grades<-c("A","A-","B+","B","C")
nstudents <- c(9,10,14, 16,8)
#
percent<-round(nStudents/sum(nStudents)*100)
names<-paste0(grades,"(",percent)
names2<-paste0(names, "%)")
title<-"Pie chart of leter grades"
pie(nStudents, labels=names2,main=title)
```

在上面的代码中，生成了一个名为 `percent` 的新变量来表示百分比值。饼图如下所示。

### 8.8 保存我们的图形

用户经常需要保存他们的图形。最简单的方法是使用本章后面讨论的截图工具。此外，我们也可以直接将图形保存为 PDF 文件，这将在下一节中提到。下表显示了几种最常用的图形格式及其相关的生成或编辑软件。

表 8.1 各种图形格式

| 类型 | 扩展名 | 生成软件 | 编辑软件 |
| :--- | :--- | :--- | :--- |
| 图片 | .pdf | R, MS Word, Excel | PDF 编辑器, |
| | .png | 截图工具, | 画图, Adobe Photo |
| | .gif | R, 截图工具 | 画图, Adobe Photo |
| | .jpeg | 截图工具 | 画图 |
| | metafile | R | 画图, Adobe Photo |
| | postcript | R, MS Word | 画图, Adobe Photo |
| 音频与视频 | .mp3 | Screencast-O-Matic Audacity | Audacity, shotcut, Davinci Resolve 16 |
| | .wav | Audacity, Shotcut | Audacity, Shotcut |
| | .aup | Audacity | Audacity, Shotcut |
| | .mp4 | Screencast-O-Matic | Shotcut, Davinci Resolve 16 |
| | .mlt | Shotcut | Shotcut |

在上表中，我们看到了不同的软件和图形格式。然而，对于本课程，只需要掌握与 R 相关的实体。

### 8.9 截图工具

保存我们图形最简单的方法可能是使用截图工具软件。要下载此软件，我们使用网站 http://snipping.com/。

创建图形后，我们启动截图工具，然后单击“新建”并高亮显示要复制的区域。此软件的输出格式为 PNG（便携式网络图形文件）、GIF 文件、JPEG 和单个 HTML（HTM）。

### 8.10 保存为 PDF 文件

在前面的章节中，我们学习了可以使用 `plot()` 函数生成图形或曲线。在下面的程序中，我们将新生成的图形保存为 PDF 文件。

```r
> pdf("c:/temp/t.pdf")
> plot(sin,-pi,pi,lwd=5)
> dev.off()
null device
        1
```

第一行使用 `pdf()` 函数打开一个 pdf 文件。最后一个命令 `dev.off()` 关闭指定的（默认是当前的）图形设备。如果当前设备被关闭，并且有其他设备处于打开状态，则下一个打开的设备将成为当前设备。请注意，如果我们尝试关闭设备 1，会发生错误。执行上述三行代码后，我们将看到 `null device 1`。

输出的 PDF 文件如上所示。

### 8.11 图元文件和 Postscript

使用 R 生成图形并点击鼠标左键后，我们可以看到以下下拉菜单。

从上面的菜单中，我们可以将图形保存为图元文件或 Postscript 文件。

### 8.12 在图像上添加字母

下面，我们以 SUNY Geneseo 2022 年春季学期的期末考试时间表为例。下图可从 http://datayyy.com/images/exam2022s.png 下载。

# 使用 R 绘制简单图表

237

2022年春季
期末周课程安排
本周所有课程（教学或考试）均按指定日期/时间/教室进行

| 时间 | 5月16日 星期一 | 5月17日 星期二 | 5月18日 星期三 | 5月19日 星期四 | 5月20日 星期五 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 8:00-10:30am (3)<br>8:00-11:20am (4) | MWF<br>10:30-11:20<br>MW/MF/WF<br>11:30-12:15<br>10:30-12:10 (4) | TR<br>8:30-9:45<br>8:30-10:10 (4) | MWF<br>8:30-9:20<br>MW/MF/WF<br>9:30-10:15<br>8:30-10:10 (4) | TR<br>11:30-12:45<br>12:30-2:10 (4) | MWF<br>9:30-10:20 |
| 12:00-2:30pm (3)<br>12:00-3:20pm (4) | MWF<br>11:30-12:20<br>MW/MF/WF<br>12:30-2:10 (4) | TR<br>10:00-11:15<br>10:30-12:10 (4) | MWF<br>11:30-12:20<br>MW/MF/WF<br>1:00-2:15 | TR<br>1:00-2:15 | MWF<br>11:30-12:20<br>MW/MF/WF<br>11:30-12:45 |
| 3:30-6:00pm (3)<br>3:30-6:50pm (4) | TR<br>2:30-3:45<br>2:30-4:10 (4) | TR<br>5:00-6:15 | MF<br>2:30-3:45<br>2:30-4:10 (4) | TR<br>4:00-5:15<br>4:30-6:10 (4) | MWF<br>3:30-4:50<br>MW/MF/WF<br>4:00-5:15<br>MW<br>5:30-6:10 (4)<br>5:00-6:15 |
| 7:00-9:30pm (3)<br>7:00-10:20pm (4) | M<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>MW<br>5:30-6:45<br>6:00-8:30<br>6:30-8:10 (4)<br>7:00-9:30<br>& SOE 研究生课程<br>（仅限周一晚上） | T<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>TR<br>5:30-6:45<br>6:00-8:30<br>6:30-8:10 (4)<br>7:00-9:30<br>& SOE 研究生课程<br>（仅限周二晚上） | W<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>& SOE 研究生课程<br>（周三及周一/周三晚上） | R<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>& SOE 研究生课程<br>（周二/周四及周四晚上） | |

第三行第三列（不包括第一列时间列）中的 MF 日期应为 MW。因此，我们可以使用以下代码添加注释。

```
library(magick)
text<-" ^ MF should be MW"
path<-"http://datayyy.com/images/"
infile<-paste0(path,"exam2022s.png")
outfile<-"exam2022s2.png"
loc<-"+500+330"  # x from left, and y from top
x<-image_read(infile)
x2<-
image_annotate(x,text,size=10,color='red',boxcolor='white',degrees=0,location=loc)
image_write(x2,path=outfile,format="png")
```

相关图片如下所示。

| | 5月16日 星期一 | 5月17日 星期二 | 5月18日 星期三 | 5月19日 星期四 | 5月20日 星期五 |
|---|---|---|---|---|---|
| 8:00-10:30am (3)<br>8:00-11:20am (4) | MWF<br>10:30-11:20<br>MW/MF/WF<br>10:00-11:15<br>10:00-12:10 (4) | TR<br>8:30-9:45<br>8:30-10:10 (4) | MWF<br>8:30-9:20<br>MW/MF/WF<br>8:30-9:45<br>8:30-10:10 (4) | TR<br>11:30-12:45<br>12:30-2:10 (4) | MWF<br>9:30-10:20 |
| 12:00-2:30pm (3)<br>12:00-3:20pm (4) | MWF<br>12:30-1:20<br>MW/MF/WF<br>12:30-2:10 (4) | TR<br>10:00-11:15<br>10:30-12:10 (4) | MWF<br>1:30-2:20<br>MW/MF/WF<br>1:00-2:15 | TR<br>1:00-2:15 | MWF<br>11:30-12:20<br>MW/MF/WF<br>11:30-12:45 |
| 3:30-6:00pm (3)<br>3:30-6:50pm (4) | TR<br>2:30-3:45<br>2:30-4:10 (4) | TR<br>5:00-6:15 | MF<br>2:30-3:45<br>2:30-4:10 (4)<br>* MF 应为 MW | TR<br>4:00-5:15<br>4:30-6:10 (4) | MWF<br>4:00-4:50<br>MW/MF/WF<br>4:00-5:15<br>MW<br>4:30-6:10 (4)<br>5:00-6:15 |
| 7:00-9:30pm (3)<br>7:00-10:20pm (4) | M<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>MW/MF/WF<br>5:30-6:45<br>6:00-7:15<br>6:30-8:10 (4)<br>7:00-8:15<br>& SOE 研究生课程<br>（仅限周一晚上） | T<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>TR<br>5:30-6:45<br>6:00-7:15<br>6:30-8:10 (4)<br>7:00-8:15<br>& SOE 研究生课程<br>（仅限周二晚上） | W<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>& SOE 研究生课程<br>（周三及周一/周三晚上） | R<br>4:00-6:30<br>5:30-8:00<br>6:00-8:30<br>& SOE 研究生课程<br>（周二/周四及周四晚上） | |

## 8.13 添加希腊字母

从本节开始，本章剩余部分为可选内容。有时，我们可能需要在输出中添加希腊字母。在这种情况下，我们可以应用 `expression()` 函数。

```
a<-expression(alpha[i])
b<-expression(delta[j])
plot(sin,-3,3,xlab=a,ylab=b,main=a)
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_268_0.png)

## 8.14 生成阴影区域

本节为可选内容。为了更好地展示我们的想法，我们可以为图表的一部分添加阴影。下面，我们首先绘制一个正态分布。

```
x<-seq(-3.5,3.5,length=200)
y<-dnorm(x,mean=0,sd=1)
plot(x,y,type='l',lwd=2,col='blue')
```

![](img/0652452c78b72830466692f6bfd32d0d_269_0.png)

要为从 -4 到 -2.33 的左尾添加阴影，我们有以下代码。

```
x<-seq(-4,-2.33,length=200)
y<-dnorm(x,mean=0,sd=1)
polygon(c(-4,x,-2.33),c(0,y,0),col='red')
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_269_1.png)

## 8.15 将多个图表组合在一起

本节为可选内容。我们可以将多个图表组合在一起，使输出更高效或更清晰，因为我们可以直接比较它们。以下代码借用自网站 https://www.statmethods.net/advgraphs/layout.html。

```
attach(mtcars)
par(mfrow=c(2,2))
plot(wt,mpg, main="Scatterplot of wt vs. mpg")
plot(wt,disp, main="Scatterplot of wt vs disp")
hist(wt, main="Histogram of wt")
boxplot(wt, main="Boxplot of wt")
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_270_0.png)

## 8.16 png R 包

本节为可选内容。png R 包对于在计算机屏幕上显示 PNG 文件非常有用。首先，我们使用 `install.packages()` 函数安装该包，如下所示。

```
#install.packages("png")
plot(sin,-pi,pi,lwd=7)
dev.copy(png,'myplot.png')
dev.off()
```

但是，如果 png 文件位于本地计算机上，代码就非常简单。首先，我们在工作目录下生成一个 png 文件。

```
plot(sin,-pi,pi,lwd=7)
dev.copy(png,'sin.png')
dev.off()
```

我们可以使用以下代码在屏幕上显示它。为节省空间，此处不显示两个图形。

```
library(png)
graphics.off()
img<-png::readPNG('sin.png')
grid::grid.raster(img)
```

如果 png 文件位于远程位置，我们必须先下载它。

```
library(png)
path<-'http://datayyy.com/images/'
remote<-paste0(path,'fun.png')
myDir=tempdir()
tempFile = tempfile(tmpdir=myDir, fileext=".png")
download.file(remote,destfile=tempFile,mode='wb')
graphics.off()
img<-png::readPNG(tempFile)
grid::grid.raster(img)
```

以下图形（或图像）将弹出在我们的屏幕上。

![](img/0652452c78b72830466692f6bfd32d0d_271_0.png)

## 8.17 图表相关的 R 包

本节为可选内容。有许多与不同类型图表和绘图相关的 R 包。如前所述，可以使用名为 `.searchRpackages()` 的函数。

```
> a<-.searchRpackages("graph")
> dim(a)
[1] 501    3
```

似乎有太多的选择可用。

```
> head(a)
        DATE PACKAGE
1 2021-03-09     CTD
2 2021-03-09 gastempt
3 2021-03-09  magick
4 2021-03-07 echarts4r
5 2021-03-07   hergm
6 2021-03-07 kuniezu

                          TITLE
1 A Method for 'Connecting The Dots' in Weighted Graphs
2 Analyzing Gastric Emptying from MRI or 'Scintigraphy'
3 Advanced Graphics and Image-Processing in R
4 Create Interactive Graphs with 'Echarts JavaScript' Version 5
5 Hierarchical Exponential-Family Random Graph Models
6 Assistance on the National Geography of Japan
```

最重要的绘图 R 包之一是下一节将介绍的 ggplot2。

## 8.18 ggplot2 R 包

本节为可选内容。名为 ggplot2 的 R 包在绘制各种图表和绘图方面非常流行。下面第一行用于安装该包。

```
#install.packages("ggplot2")
library(ggplot2)
ggplot(diamonds,aes(carat)) +
  geom_density()
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_272_0.png)

下一个示例相当花哨。

```
library(ggplot2)
m <- ggplot(mpg, aes(displ, 1 / hwy)) + geom_point()
m + geom_quantile()
m + geom_quantile(quantiles = 0.5)
q10 <- seq(0.05, 0.95, by = 0.05)
m + geom_quantile(quantiles = q10)
```

相关图形如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_272_1.png)

## 8.19 ggridges R 包

本节为可选内容。在以下示例中，我们展示了 3 个物种在 Sepal.Length 方面的三个分布差异。换句话说，我们使用 Sepal.Length 作为 x 变量，三个不同的物种作为 y 变量。使用的数据集是著名的 iris。首先，让我们查看数据集的前几个观测值。

```
# install.packages("ggridges")
>library(ggridges)
>data(iris)
> head(iris)
  Sepal.Length Sepal.Width Petal.Length Petal.Width Species
1          5.1         3.5          1.4         0.2  setosa
2          4.9         3.0          1.4         0.2  setosa
3          4.7         3.2          1.3         0.2  setosa
4          4.6         3.1          1.5         0.2  setosa
5          5.0         3.6          1.4         0.2  setosa
6          5.4         3.9          1.7         0.4  setosa
```

最后一个变量称为物种。

```
> unique(iris$Species)
[1] setosa     versicolor virginica
Levels: setosa versicolor virginica
```

在以下示例中，我们展示了三个物种（setosa、versicolor 和 virginica）分布之间的差异。

```
library(ggridges)
library(ggplot2)
myColors<-c("#00AFBB", "#E7B800", "#FC4E07")
ggplot(iris, aes(x = Sepal.Length, y = Species)) +
  geom_density_ridges(aes(fill = Species)) +
  scale_fill_manual(values =myColors)
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_273_0.png)

在上图中，最上方的红色曲线代表山鸢尾，中间的代表变色鸢尾，最下方的代表维吉尼亚鸢尾。在上面的代码中，`myColors<-c("#00AFBB", "#E7B800", "#FC4E07")` 命令指定了三种颜色。下表列出了更多颜色及其相关代码。

## 表 8.1 RGB 颜色表

RGB 颜色表
基本颜色：

| 颜色 | HTML / CSS 名称 | 十六进制代码 #RRGGBB | 十进制代码 (R,G,B) |
|---|---|---|---|
| 黑色 | Black | #000000 | (0,0,0) |
| 白色 | White | #FFFFFF | (255,255,255) |
| 红色 | Red | #FF0000 | (255,0,0) |
| 酸橙绿 | Lime | #00FF00 | (0,255,0) |
| 蓝色 | Blue | #0000FF | (0,0,255) |
| 黄色 | Yellow | #FFFF00 | (255,255,0) |
| 青色 / 水绿色 | Cyan / Aqua | #00FFFF | (0,255,255) |
| 品红色 / 紫红色 | Magenta / Fuchsia | #FF00FF | (255,0,255) |
| 银色 | Silver | #C0C0C0 | (192,192,192) |
| 灰色 | Gray | #808080 | (128,128,128) |
| 栗色 | Maroon | #800000 | (128,0,0) |
| 橄榄绿 | Olive | #808000 | (128,128,0) |
| 绿色 | Green | #008000 | (0,128,0) |
| 紫色 | Purple | #800080 | (128,0,128) |
| 水鸭蓝 | Teal | #008080 | (0,128,128) |
| 海军蓝 | Navy | #000080 | (0,0,128) |

请注意，上表仅包含完整表格的顶部部分；如需完整的颜色表，感兴趣的读者可以访问 https://www.rapidtables.com/web/color/RGB_Color.html。例如，我们将第二种颜色替换为黄色，其代码为 "#FFFF00"。

```r
library(ggridges)
library(ggplot2)
myColors<-c("#00AFBB", "#FFFF00", "#FC4E07")
ggplot(iris, aes(x = Sepal.Length, y = Species)) +
  geom_density_ridges(aes(fill = Species)) +
  scale_fill_manual(values =myColors)
```

对应的图形如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_275_0.png)

## 8.20 纽约州人口变化

本节为可选内容。下一个示例展示了纽约州的人口变化。首先，我们下载数据。

```r
path<-'http://datayyy.com/data_R/'
infile<-paste0(path,'newYorkPop.RData')
x<-get(load(url(infile)))
```

数据集如下所示。

```
> x
  YEAR ALL_AGES  Y0-17  Y18-24  Y25-44  Y45-64   Y>65
1 2010 19.39988 4.319802 1.983446 5.269491 5.198261 2.628878
2 2011 19.49924 4.296117 1.991248 5.280203 5.259654 2.672019
3 2012 19.57293 4.265208 1.989698 5.293962 5.256463 2.767601
4 2013 19.62445 4.236806 1.974749 5.307314 5.260647 2.844931
5 2014 19.65105 4.206551 1.949190 5.310927 5.260653 2.923728
6 2015 19.65467 4.181910 1.903274 5.308145 5.262924 2.998413
7 2016 19.63343 4.150467 1.861308 5.302413 5.245928 3.073312
8 2017 19.58957 4.113612 1.826017 5.296806 5.204593 3.148544
9 2018 19.53035 4.070693 1.794875 5.299630 5.143328 3.221825
10 2019 19.45356 4.028299 1.762544 5.297612 5.068960 3.296146
```

以下代码生成了纽约州人口变化的图形。

```r
year<-x$YEAR
pop<-x[,2:7]
title<-"New York: Population from 2010 to 2019"
title2<-"Data source:https://mcdc.missouri.edu/applications/population/by-age/"
plot(year,pop[,1],type='b',col="black",main=title,ylab="",lwd=3)
mtext("Total population in millions",side=2,line=2.5)
box()
par(new=TRUE)
myMax<-max(pop[,2])+1
plot(Year,pop[,2],pch=15,xlab="",ylab="",ylim=c(0,myMax),axes=FALSE,type="b",col="red",lwd=4,sub=title2)
mtext("from 0 to 17 years",side=4,col="red",line=4)
axis(4, ylim=c(0,myMax),
col="red",col.axis="red",las=1)
## 绘制时间轴
axis(1,pretty(range(year),10))
mtext("In millions",side=4,col="black",line=2.5)
## 添加图例
legend("topleft",legend=c("All ages","0-17 years"),text.col=c("black","red"),
pch=c(16,15),col=c("black","red"))
```

![](img/0652452c78b72830466692f6bfd32d0d_276_0.png)

## 8.21 R 动画包

本节为可选内容。animation 包是一个有趣的 R 包。

```r
library(animation)
setwd("c://temp")
saveGIF({
  for (i in 1:10) plot(runif(10), ylim = 0:1)
})
```

动画 gif 文件将保存在 c://temp/animation.gif，可从 http://datayyy.com/images/animation.gif 下载。

## 8.22 词云

本节为可选内容。词云的目标是根据词语的频率来呈现它们，即词语的频率越高，其显示的尺寸就越大。词云是文本分析的一部分。对于以下程序，我们使用奥巴马 2008 年的演讲。文本文件可从 http://datayyy.com/doc_txt/obama2008.txt 下载。

```r
# install.packages("wordcloud")
library(wordcloud)
path='http://datayyy.com/doc_txt/'
infile=paste0(path,'obama2008.txt')
a<-readLines(infile)
wordcloud(a,max.words=30) #显示前30个词
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_277_0.png)

他演讲中最常用的词是“Black”和“White”。另一个 R 包叫做 wordcloud2。下面展示了一些示例。

```r
library(wordcloud2)
wordcloud2(data = demoFreq)
```

![](img/0652452c78b72830466692f6bfd32d0d_277_1.png)

我们也可以使用不同的形状。下面是一个星形词云的示例。

```r
library(wordcloud2)
wordcloud2(demoFreq, size = 0.7, shape = 'star')
```

![](img/0652452c78b72830466692f6bfd32d0d_278_0.png)

## 8.23 总结

生成各种图形和图表对于直观地呈现我们的数据非常重要。相关的 R 函数包括 `plot()` 和 `hist()`。为了获得更好的视觉呈现，我们提到了一些相关的 R 包，如 `png`、`ggplot2` 和 `ggridges`。作为可选部分，我们介绍了如何生成动态 gif。

在下一章，*第 9 章：日期、数据框和列表*，我们将讨论为什么需要真正的日期变量以及如何定义它。然后，我们将展示如何使用这个真正的日期变量来切割和合并我们的数据。接着，我们将讨论 `data.frame()` 和 `list()` 函数的应用。使用 `data.frame()` 函数，我们可以包含不同类型的数据，例如字符串变量和数值变量。此外，我们将学习如何使用各种 R 函数（如 `as.matrix()`、`matrix()` 和 `delist()`）将列表转换为矩阵。

## 参考文献

- Audacity，免费语音录制和编辑软件，https://www.audacityteam.org/download/
- Bhalla, Deepanshu，在 R 中创建动画：通过示例学习，https://www.listendata.com/2019/05/create-animation-in-r-learn-with.html
- Boysel, Sam, 2020, fredr 入门，http://sboysel.github.io/fredr/articles/fredr.html
- Challoner, Jack, 2009, 改变世界的 1001 项发明。
- Datacamp, quick-R, 组合图形，https://www.statmethods.net/advgraphs/layout.html
- Datanovia, Ggplot 示例最佳参考，https://www.datanovia.com/en/blog/ggplot-examples-best-reference/
- DaVinci Resolve 17，免费视频编辑器，下载站点，https://www.blackmagicdesign.com/
- 美联储银行，GDP 数据，https://fred.stlouisfed.org/series/GDP/
- Pixabay，免费音乐，https://pixabay.com/music/
- R 中的绘图与颜色，https://bookdown.org/rdpeng/exdata/plotting-and-color-in-r.html
- r4stats.com, 图形, ggplot2, 2019, http://r4stats.com/examples/graphics-ggplot2/
- RGB 颜色代码表，https://www.rapidtables.com/web/color/RGB_Color.html
- Shotcut，免费视频编辑器，http://shotcut.com/
- Screencast-O-Matic，（提供免费和付费版本），下载网站，https://screencast-o-matic.com/
- Spector, Phil, 在 R 中保存图形，https://www.stat.berkeley.edu/~s133/saving.html
- Xie, Yihui, https://yihui.org/animation/example/price-ani/
- WordCloud2 库，https://www.r-graph-gallery.com/196-the-wordcloud2-library.html
- Wordcloud2, https://cran.r-project.org/web/packages/wordcloud2/vignettes/word cloud.html

## 附录 A：第 6 周，请运行以下 R 代码

```r
source('http://datayyy.com/rpy/week6.txt')
*------------------------------------------------------------*
* Programming for Data Analytics          2022 by Yan         *
*------------------------------------------------------------*
* .c1  R basics                                               *
* .c2  Simple R functions                                     *
* .c3  Open data                                              *
* .c4  Data input                                             *
* .c5  Simple data manipulation                               *
* .c6  Data output                                            *
* .c7  Loops,if else, logic or, and                           *
* .c8  Plots, and graphs                                      *
* .c9  Date var, data.frame and list                          *
*------------------------------------------------------------*
* >.c9      # 转到第 9 章                                     *
* >.uu      # 转到实用菜单                                     *
* >.rpy     # 返回此菜单                                       *
*------------------------------------------------------------*
```

## 附录 B：输入 .c8 后，将弹出以下菜单

```
> .c8
function(i){
" i  第 8 章：绘图、图表、动态 GIF
-  -----------------------------------------
1  plot(sin,-pi:pi)
2  plot(x,y) 点、曲线、点与曲线
3  添加标题、x 轴和 y 轴标签
4  hist() 函数
5  pie()
6  barplot()
7  apropos('plot')
8  添加希腊字母，绘制阴影区域
9  输出图像的三种方式
10  保存为 pdf 文件
11  （可选）动态 GIF
12  （可选）使用曲面图展示数据
13  （可选）添加网格
14  （可选）在图中添加文本
15  （可选）添加符号
16  （可选）library(visNetwork)
17  （可选）R 包 'igraph' [这个很好]
18  （可选）geo_violin() 函数
19  YouTube
20  链接
21  （可选）使用 .aa 替代 geom_violin() 函数
22  （可选）通过 R 包 lattice 绘制火山图

示例 #1:> .c8    # 获取上述列表
示例 #2:> .c8(1) # 查看第一个解释
```

## 练习题

- 8.1 我们可以使用哪个函数来绘制一条直线？
- 8.2 什么是直方图？它的用途是什么？
- 8.3 使用来自正态分布的 500 个随机数绘制一个直方图。
- 8.4 访问雅虎财经 http://finance.yahoo.com 并下载沃尔玛的月度历史数据。然后生成一个真实的日期变量，并将其与以下 R 数据集合并。http://datayyy.com/data_R/ff3Monthly.RData
- 8.5 从雅虎财经下载 IBM 和沃尔玛过去 10 年的月度历史数据。估算它们的月度收益率，并按日期合并这些时间序列。然后使用 corr() 函数估算它们的相关系数。
- 8.6 在雅虎财经下载过去 5 年的月度市场指数 S&P500。S&P500 的代码是 ^GSPC。绘制图表显示其价格波动。
- 8.7 对于沃尔玛，在 http://finance.yahoo.com 下载过去 5 年的月度数据。沃尔玛的代码是 WMT。绘制图表显示其价格波动，并与 S&P500 进行比较。
- 8.8 对于 Gamestop，查看其过去两年的价格和收益率波动。解释其趋势。
- 8.9 编写一个 R 程序来显示以下图像：http://datayyy.com/data_images/look.PNG
- 8.10 调试以下程序。

```
x<-1:10
y<-3+2*x
title<-'Our example'
yTitle<-'y-value'
xTitle<-'x-value'
plot(x,y,xlab=xTitle,ylab=yTitle,main=title)
```

- 8.11 调试以下代码。为什么合并后的数据集不包含任何数据？

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path,"ff3Monthly.RData")
>a<-load(url(infile))
> a
[1] ".x"
> ff<-.x
> infile2<-paste0(path,"ibmMonthly.RData")
>b<-load(url(infile2))
> b
[1] ".x"
> ibm<-.x
> head(ff,2)
  DATE MKT_RF    SMB    HML    RF
1 1926-07-01 0.0296 -0.023 -0.0287 0.0022
2 1926-08-01 0.0264 -0.014  0.0419 0.0025
> head(ibm,2)
  DATE     OPEN    HIGH     LOW    CLOSE ADJ.CLOSE  VOLUME
1 1962-01-01 7.713333 7.713333 7.003334 7.226666 0.570511 8760000
2 1962-02-01 7.300000 7.480000 7.093333 7.160000 0.565248 5737600
> final<-merge(ff,ibm)
> dim(final)
[1] 0 11
```

- 8.12 调试以下代码。为什么它不工作？

```
library(png)
loc<-'http://datayyy.com/images/fun.png'
graphics.off()
img <- readPNG(loc)
grid::grid.raster(img)
```

## 第 9 章：日期变量、数据框和列表

### 引言

在本章中，我们将讨论所谓的“真实”日期变量。原因是许多金融、会计、经济和商业相关的数据都是时间序列，通常具有年度、月度或日度频率。因此，我们需要一个良好的日期变量来处理。另一个原因是我们经常按日期合并不同的时间序列。数据框是 R 中最常用的数据类型之一，它是一种更通用类型“列表”的一部分。当使用 typeof() 函数时，数据框的类型是 list，这可能会令人困惑。本章将涵盖以下主题：

- 为什么真实的日期变量很重要
- as.Date() 和 Sys.Date() 函数
- 一组日期值以及按日期选择子集
- 将一列转换为真实的日期变量
- 按日期变量合并
- read.csv() 函数的输出
- class()、data.frame() 和 typeof() 函数
- 列表和 list() 函数
- 将列表转换为 data.frame
- is.list() 和 as.list() 函数
- as.matrix() 和 matrix() 函数

### 9.1 真实的日期变量

第一个问题是什么是真实的日期变量，以及我们为什么关心它。这里有一个简单的定义：真实的日期变量是遵循日历的变量。例如，假设 x 的值是 2021 年 1 月 31 日。加 1 后，x 将是 2021 年 2 月 1 日。为此，我们可以使用 as.Date() 函数。

```
> a<-as.Date("2/28/2021",format="%m/%d/%Y")
> a+1
[1] "2021-03-01"
> a+41
[1] "2021-04-10"
```

第一个输入是一个包含月、日、年部分的字符串变量。这三个数字由反斜杠“/”分隔。第二个输入是格式，取决于第一个输入变量中使用的分隔符。在下一个示例中，分隔符是“-”。

```
> b<-as.Date("2-28-2021",format="%m-%d-%Y")
> b+1
[1] "2021-03-01"
```

在前面的两个示例中，这三个值的顺序是月、日、年。如果顺序是日、月、年，那么我们必须使用适当的顺序，如下所示。

```
> d<-as.Date("28-2-2021",format="%d-%m-%Y")
> d+1
[1] "2021-03-01"
```

%Y（大写 Y）表示四位数年份，而 %y（小写 y）表示两位数年份。

```
> as.Date("28-2-21",format="%d-%m-%y")
[1] "2021-02-28"
```

有时对于某些特殊情况，我们可以忽略第二个输入变量。第一个问题是如何找到这些特殊情况。输入 help(as.Date) 后，我们将获得以下信息。

```
as.Date(x, format, tryFormats = c("%Y-%m-%d",
"%Y/%m/%d"),optional = FALSE, ...)
```

从上面的结果我们知道，有两个这样的特殊情况："%Y-%m-%d" 和 "%Y/%m/%d"，如下所示。

```
> as.Date("2021/3/31")+1
[1] "2021-04-01"
> as.Date("2021-3-31")+1
[1] "2021-04-01"
```

### 9.2 今天的日期

要获取今天的日期，我们可以使用 Sys.Date() 函数。

```
> today<-Sys.Date()
> today
[1] "2021-02-05"
> today+40
[1] "2021-03-17"
```

### 9.3 一组日期值

要生成一组日期值，可以使用 seq() 函数。为确保所有值都是真实的日期变量，我们必须确保起始和结束日期是真实的日期变量。

```
> a<-as.Date("2021/1/1")
> b<-as.Date("2021/12/31")
> days<-seq(from=a,to=b,length.out=365)
> length(days)
[1] 365
> head(days)
[1] "2021-01-01" "2021-01-02" "2021-01-03"
[4] "2021-01-04" "2021-01-05" "2021-01-06"
> tail(days)
[1] "2021-12-26" "2021-12-27" "2021-12-28"
[4] "2021-12-29" "2021-12-30" "2021-12-31"
```

我们可以使用 seq() 函数为真实的日期变量生成一组值。下面第一行是获取今天的日期。当给这个日期变量加 40 时，它将是该日期之后的 40 天，如下所示。

```
> a<-Sys.Date()
> a
[1] "2020-09-15"
> a+40
[1] "2020-10-25"
```

下面一行将生成一年的数据。

```
> x<-seq(a,by=1,length.out=365)
> head(x)
[1] "2020-09-15" "2020-09-16" "2020-09-17" "2020-09-18"
[5] "2020-09-19" "2020-09-20"
> length(x)
[1] 365
```

### 9.4 生成真实的日期变量

生成日期变量最重要的用途之一是按此变量合并不同的数据集。下面以 IBM 的月度历史数据为例。首先，我们下载其数据。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ibmMonthly.csv")
> a<-read.csv(infile)
> head(a)
```

| Date | Open | High | Low | Close | Adj.Close | Volume |
|---|---|---|---|---|---|---|
| 1 1962-02-01 | 6.978967 | 7.151052 | 6.781389 | 6.845124 | 1.589992 | 6087720 |
| 2 1962-03-01 | 6.870618 | 7.087317 | 6.759082 | 6.790950 | 1.577623 | 5687625 |
| 3 1962-04-01 | 6.787763 | 6.787763 | 5.736138 | 5.787126 | 1.344422 | 13516935 |
| 4 1962-05-01 | 5.787126 | 6.242830 | 4.525175 | 5.003187 | 1.162304 | 51659325 |
| 5 1962-06-01 | 4.984066 | 4.984066 | 3.824092 | 4.324410 | 1.004773 | 71679765 |
| 6 1962-07-01 | 4.324410 | 5.015934 | 4.314850 | 4.933078 | 1.146196 | 43014135 |

第一列是一个日期变量。然而，它不是一个真实的日期变量，如下所示。

```
> a[1,1]
[1] "1962-01-01"
> a[1,1]+1
Error in a[1, 1] + 1 : non-numeric argument to
binary operator
```

显然，第一列不是真实的日期变量。

```
> m<-ncol(a)
> m
[1] 7
```

为了解决这个问题，我们可以生成一个名为 dd 的真实日期变量，如下所示。

```
> dd<-as.Date(a[,1])    # 使用第一列
> dd[1]
[1] "1962-01-01"
> dd[1]+40
[1] "1962-02-10"
```

然后，我们将 dd 列与数据集的其余部分合并。即使我们知道有 7 列，最好使用 ncol() 函数来估算它。这将使我们的程序更具通用性。

```
> m<-ncol(a)
> x<-data.frame(dd,a[,2:m])
```

## 9.5 提取年、月或日值

一个真正的日期变量的妙处在于，我们可以轻松地提取年、月和日变量。为此，我们使用 `format()` 函数。

```
> a<-as.Date("2021-2-5")
> b<-format(a,"%Y")
> b
[1] "2021"
```

由于输出是一个字符变量，可以使用 `as.numeric()` 函数将其转换为数值。

```
> y<-as.numeric(format(a,"%Y"))
> y
[1] 2021
> y+2
[1] 2023
```

对于月和日变量，我们有以下代码。

```
> m<-as.numeric(format(a, "%m"))
> m
[1] 2
> m+0
[1] 2
> d<-as.numeric(format(a, "%d"))
> d
[1] 5
> d+1
[1] 6
```

## 9.6 按日期选择子集

在下面的例子中，我们可以选择特定年份的数据。

```
> year<-2010
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"ff3Monthly.RData")
> x<-get(load(url(infile)))
> head(x,2)
  DATE MKT_RF    SMB    HML    RF
1 1926-07-01 0.0296 -0.023 -0.0287 0.0022
2 1926-08-01 0.0264 -0.014  0.0419 0.0025
```

首先，我们想确认 DATE 变量确实是一个真正的日期变量。

```
> x[1,1]+1
[1] "1926-07-02"
```

假设我们想获取 2010 年的数据。首先，我们定义一个等于 2010 的年份变量。

```
> year<-2010
> '2021'==2021
[1] TRUE
> '2021.1'==2021
[1] FALSE
```

上面的代码表明，当我们比较一个字符串和一个数值时，数值在比较前会变成字符串。

```
> b<-format(x$DATE,"%Y")==year
> head(b)
[1] FALSE FALSE FALSE FALSE FALSE FALSE
```

基于 b 变量，我们可以获取数据的一个子集。

```
> x2<-x[b,]       # retrieve a subset
> dim(x2)
[1] 12  5       # one year, 12 months
```

最终数据集的前三行如下所示。

```
> head(x2,3)
  DATE MKT_RF   SMB   HML    RF
1003 2010-01-01 -0.0336 0.0038 0.0030 0e+00
1004 2010-02-01  0.0340 0.0121 0.0316 0e+00
1005 2010-03-01  0.0631 0.0143 0.0211 1e-04
```

选择给定数据集一部分的另一种方法是在两个日期之间，如下所示。

```
> date1<-as.Date("2020-1-1")   # using a standard default format
> date2<-as.Date("2020-4-1")
> x[x$DATE>=date1 & x$DATE<=date2,]
  DATE MKT_RF    SMB    HML    RF
1123 2020-01-01 -0.0011 -0.0311 -0.0627 0.0013
1124 2020-02-01 -0.0813  0.0096 -0.0401 0.0012
1125 2020-03-01 -0.1339 -0.0516 -0.1412 0.0012
1126 2020-04-01  0.1365  0.0278 -0.0127 0.0000
```

## 9.7 年度风险估计

在金融领域，我们有许多定义风险的方法，例如总风险、市场风险、公司特定风险或风险价值（VaR）。对于总风险，它被定义为股票回报率的标准差。因此，对于 IBM 在 2020 年的年度风险，我们可以下载其 2020 年的历史价格数据，计算回报率，然后估计标准差。由于我们可以使用月度或日度数据，我们使用以下公式将标准差年化。

σ_annual=sqrt(252)*σ_daily (1)
σ_annual=sqrt(12)*σ_monthly (2)

日标准差乘以 252 的平方根，将成为年度标准差。类似地，对于月度数据，我们将月标准差乘以 12 的平方根。下面，我们下载 IBM 的日度数据并估计其年度风险。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ibmDaily.csv")
> x<-read.csv(infile)
> head(x,2)
  Date       Open     High      Low    Close Adj.Close Volume
1 1962-01-02 7.374124 7.374124 7.291268 7.291268 1.693623 407940
2 1962-01-03 7.291268 7.355003 7.291268 7.355003 1.708427 305955
```

接下来，我们测试日期变量是否是一个真正的日期变量，如下所示。

```
> x[1,1]
[1] "1962-01-02"
> x[1,1]+1
Error in x[1, 1] + 1 : non-numeric argument to binary operator
```

通过以下代码，我们可以获得一个真正的日期变量加上回报率。

```
> dd<-as.Date(x[,1])
> dd[1]
[1] "1962-01-02"
> dd[1]+40
[1] "1962-02-11"
```

假设我们只有两个值：p1（我们的投资）和 p2（我们的最终财富）。那么回报率（一个标量）将是 ret=(p2-p1)/p1 或 ret=p2/p1-1。基于相同的逻辑，对于一个价格向量，我们将有 ret=p[2:n]/p[1:(n-1)]-1，其中 p 是价格向量，n 是 p 向量中包含的总价格数。

```
> n<-nrow(x)
> ret<-x$Adj.Close[2:n]/x$Adj.Close[1:(n-1)]-1
> head(ret)
[1]  0.008739572 -0.009962937 -0.019693996 -0.018751124  0.011829082  0.001799240
```

为了检查正确性，手动验证几个回报率是个好主意。

```
> head(ret)
[1]  0.008739572 -0.009962937 -0.019693996 -0.018751124
[5]  0.011829082  0.001799240
> head(x,2)
  Date       Open     High      Low    Close Adj.Close Volume
1 1962-01-02 7.713333 7.713333 7.626667 7.626667 0.602089 387200
2 1962-01-03 7.626667 7.693333 7.626667 7.693333 0.607351 288000
```

让我们验证第一个回报率。以下结果表明我们的回报率估计是正确的。

```
> 0.607351/0.602089-1
[1]  0.008739572
```

现在我们可以构建最终的数据集，只包含三列：日期、调整后收盘价和回报率。

```
> final<-data.frame(dd[2:n],x$Adj.Close[2:n],ret)
> head(final)
  dd.2.n. x.Adj.Close.2.n. ret
1 1962-01-03 0.607351 0.008739572
2 1962-01-04 0.601300 -0.009962937
3 1962-01-05 0.589458 -0.019693996
4 1962-01-08 0.578405 -0.018751124
5 1962-01-09 0.585247 0.011829082
6 1962-01-10 0.586300 0.001799240
```

为了添加适当的列名，我们使用 `colnames()` 函数。

```
> colnames(final)<-c("DATE","ADJ_CLOSE","RET")
> head(final,2)
  DATE ADJ_CLOSE RET
1 1962-01-03 0.607351 0.008739572
2 1962-01-04 0.601300 -0.009962937
```

根据前面章节中关于如何提取年、月和日变量的相关说明，我们使用 `format(x,"%Y")` 功能来提取年份。

```
> years<-unique(format(dd,"%Y"))
> years
[1] "1962" "1963" "1964" "1965" "1966" "1967"
[7] "1968" "1969" "1970" "1971" "1972" "1973"
[13] "1974" "1975" "1976" "1977" "1978" "1979"
[19] "1980" "1981" "1982" "1983" "1984" "1985"
[25] "1986" "1987" "1988" "1989" "1990" "1991"
[31] "1992" "1993" "1994" "1995" "1996" "1997"
[37] "1998" "1999" "2000" "2001" "2002" "2003"
[43] "2004" "2005" "2006" "2007" "2008" "2009"
[49] "2010" "2011" "2012" "2013" "2014" "2015"
[55] "2016" "2017" "2018" "2019" "2020" "2021"
[61] "2022"
```

我们可以随机选择一年来估计 IBM 的年度标准差（即总风险）。

```
> year<-years[1]
> year
[1] "1962"
> a<-final[format(final$DATE,"%Y")==year,]
> dim(a)
[1] 251   3
> head(a,2)
        DATE ADJ_CLOSE         RET
1 1962-01-03  0.607351  0.008739572
2 1962-01-04  0.601300 -0.009962937
> tail(a,2)
           DATE ADJ_CLOSE         RET
250 1962-12-28  0.413437  0.003838720
251 1962-12-31  0.410803 -0.006370983
> stdDaily<-sd(a$RET)
> stdDaily
[1] 0.02069507
> stdAnnual<-sqrt(252)*stdDaily
> stdAnnual
[1] 0.328524
```

从上面的结果我们知道，IBM 在 1962 年的年度风险是 32.85%。由此，我们可以编写一个循环来获取所有年份的年化标准差或总风险。

```
stdAnnual<-NULL
i<-1
for(year in years){
    a<-final[format(final$DATE,"%Y")==year,]
    stdDaily<-sd(a$RET)
    stdAnnual[i]<-sqrt(252)*stdDaily
    i<-i+1
}
```

## 日期变量、数据框与列表

```
> stdAnnual
[1] 0.3285264 0.1551998 0.1598485 0.1391540 0.2183581
[6] 0.1859076 0.2131589 0.1794314 0.2648298 0.1922227
[11] 0.1556250 0.2639775 0.3065793 0.2705956 0.1631964
[16] 0.1300512 0.1958001 0.1781577 0.2864108 0.2172005
[21] 0.2614704 0.2055929 0.1890451 0.1646020 0.2068381
[26] 0.3768398 0.2151621 0.1701848 0.2009258 0.2397923
[31] 0.2725884 0.3002667 0.3013598 0.2328543 0.3407839
[36] 0.3541963 0.3034120 0.4188597 0.4799103 0.3769639
[41] 0.4262425 0.2339623 0.1481040 0.1769791 0.1418401
[46] 0.2046350 0.3604251 0.2787424 0.1777463 0.2237867
[51] 0.1614577 0.1868487 0.1716697 0.2116930 0.1975928
[56] 0.1569227 0.2461028 0.2057443 0.4086327 0.2287013
[61] 0.2436226
```

为了将返回结果限制为仅保留两位小数，我们应用了 `round()` 函数。

```
final2<-data.frame(years,round(stdAnnual,2))
colnames(final2)<-c("YEAR","RISK")
> head(final2,4)
  YEAR RISK
1 1962 0.33
2 1963 0.16
3 1964 0.16
4 1965 0.14
```

为了展示图表，我们可以使用 `plot()` 函数，如下所示。

```
title<-"IBM's annual risk from 1962 to 2020"
xTitle<-"Year"
yTitle<-"annualized standard deviation (risk)"
plot(years,stdAnnual,type='b',lwd=4,main=title,xlab=xTitle,ylab=yTitle)
```

![](img/0652452c78b72830466692f6bfd32d0d_293_0.png)

## 9.8 按日期合并

生成日期变量最重要的用途之一是通过该变量合并不同的数据集。首先，让我们看一个简单的例子：当两个数据集具有相同的 `DATE` 变量时。

```
>path<-'http://datayyy.com/data_R/'
>infile<-paste0(path,'ibmDaily2.RData')
>ibm<-get(load(url(infile)))
> head(ibm)
  Date       Open     High      Low     Close Adj.Close Volume
1 1962-01-02 7.374124 7.374124 7.291268 7.291268 1.693622 407940
2 1962-01-03 7.291268 7.355003 7.291268 7.355003 1.708427 305955
3 1962-01-04 7.355003 7.355003 7.278521 7.281708 1.691401 274575
4 1962-01-05 7.272148 7.272148 7.125558 7.138305 1.658093 384405
5 1962-01-08 7.131931 7.131931 6.947100 7.004461 1.627004 572685
6 1962-01-09 7.036329 7.176546 7.036329 7.087317 1.646250 517770
> ibm$DATE[1]+20
[1] "1962-01-22"
>
> class(ibm$DATE)
[1] "Date"
> infile2<-paste0(path,'ff3Daily.RData')
> ff<-get(load(url(infile2)))
> head(ff)
        DATE MKT_RF     SMB     HML      RF
1 1926-07-01 0.0010 -0.0024 -0.0028 9e-05
2 1926-07-02 0.0045 -0.0032 -0.0008 9e-05
3 1926-07-06 0.0017  0.0027 -0.0035 9e-05
4 1926-07-07 0.0009 -0.0059  0.0003 9e-05
5 1926-07-08 0.0021 -0.0036  0.0015 9e-05
6 1926-07-09 -0.0071  0.0044  0.0056 9e-05
```

下面，我们尝试按日期合并这两个数据集。

```
> final<-merge(ibm,ff)
Error: cannot allocate vector of size 2.8 Gb
```

错误信息表明我们合并后的数据集太大了。原因是我们没有一个共同的变量。

```
> head(ibm,1)
  Date      Open     High      Low    Close Adj.Close Volume
1 1962-01-02 7.374124 7.374124 7.291268 7.291268 1.693622 407940
> head(ff,1)
  DATE MKT_RF    SMB    HML     RF
1 1926-07-01 0.001 -0.0024 -0.0028 9e-05
```

上述输出表明两个日期变量的名称拼写不同。在这种情况下，我们可以指定它们的名称，如下所示。

```
> final<-merge(ibm,ff,by.x="Date",by.y="DATE")
> head(final)
  Date      Open     High      Low    Close Adj.Close Volume  MKT_RF
1 1962-01-02 7.374124 7.374124 7.291268 7.291268 1.693622 407940 -0.0080
2 1962-01-03 7.291268 7.355003 7.291268 7.355003 1.708427 305955  0.0024
3 1962-01-04 7.355003 7.355003 7.278521 7.281708 1.691401 274575 -0.0083
4 1962-01-05 7.272148 7.272148 7.125558 7.138305 1.658093 384405 -0.0134
5 1962-01-08 7.131931 7.131931 6.947100 7.004461 1.627004 572685 -0.0075
6 1962-01-09 7.036329 7.176546 7.036329 7.087317 1.646250 517770  0.0002
  SMB    HML     RF
1 0.0088 0.0057 0.00011
2 0.0022 0.0097 0.00011
```

## 9.9 与日期变量相关的包

在本课程/本书的开头，我们提到在学习了足够的 R 基础概念后，与 R 包相关的知识至关重要。我们生成了一个包含所有 R 包的 R 数据集。

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"Rpackages.RData")
> x<-get(load(url(infile)))
> head(x)
```

```
> head(x)
  DATE PACKAGE TITLE
1 2021-03-12 ER Effect + Residual Modelling
2 2021-03-12 MABOUST Multi-Armed Bayesian Ordinal Utility-Based Sequential Trial
3 2021-03-12 treasuryTR Generate Treasury Total Returns from Yield Data
4 2021-03-11 apisensr Interface to 'episensr' for Sensitivity Analysis of Epidemiological Results
5 2021-03-11 bayeslincom Linear Combinations of Bayesian Posterior Samples
6 2021-03-11 castor Efficient Phylogenetics on Large Trees
```

为了使搜索相关 R 包更高效，基于此数据集，我们生成了一个名为 `.searchRpackages()` 的 R 函数。

```
> a<-.searchRpackages("^date")
> print(a,right=F)
```

该函数将在 R 包名称和标题中搜索输入的短语。脱字符 `^` 表示包名或标题的前缀。输出如下所示。

```
> print(a,right=F)
DATE PACKAGE TITLE
1 2019-01-22 simtimer Datetimes as Integers for Discrete-Event Simulations
2 2018-06-08 LSAmitR Daten, Beispiele und Funktionen zu 'Large-Scale Assessment mit R'
3 2016-07-22 TimeWarp Date Calculations and Manipulation
4 2016-07-01 rccdates Date Functions for Swedish Cancer Data
5 2015-12-16 rebus.datetimes Date and Time Extensions for the 'rebus' Package
6 2020-03-25 datetimeutils Utilities for Dates and Times
7 2020-03-20 daterangepicker Create a Shiny Date-Range Input
8 2020-02-05 date Functions for Handling Dates
9 2018-12-13 datetime Nominal Dates, Times, and Durations
```

## 9.10 数据框与矩阵

数据框和矩阵的结构看起来非常相似。两者都是具有 n 行和 m 列的二维数据集。主要区别在于，矩阵只有一种数据类型，而数据框可以容纳不同的数据类型。数据框是 R 中最常用的数据类型之一，它是一种更通用类型“列表”的一部分。假设我们有以下输入。

```
ticker year return
ibm 1990 0.01
ibm 1991 0.04
```

由于这 3 列具有不同的类型（字符型、整数型和实数型），我们不能将这三列组合成一个矩阵，因为这会“强制”所有列具有相同的格式，即字符型。在这种情况下，数据框是更好的选择。

```
a<-"ibm"
b<-c(1990,1991)
d<-c(0.01,0.04)
z<-data.frame(a,b,d)
colnames(z)<-c("ticker","year","ret")
z
ticker year ret
1 ibm 1990 0.01
2 ibm 1991 0.04
```

一个列表可以由一个数值向量、一个逻辑向量、一个矩阵、一个复数向量、一个字符数组或一个函数组成；换句话说，其组成部分不需要是相同的模式或类型。不同组成部分的长度也可以不同。

## 9.11 class() 函数

`class()` 函数可能的类型结果包括 `numeric`、`logical`、`character`、`list`、`matrix`、`array`、`factor` 和 `data.frame`。下面，我们下载 IBM 日线数据并将其赋值给 `x`。使用 `class()` 和 `typeof()` 函数来查看 `x` 的属性。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ibmDaily.csv")
> x<-read.csv(infile)
> class(x)
[1] "data.frame"
> typeof(x)
[1] "list"
```

## 9.12 data.frame() 函数

数据框兼具矩阵和列表的特性，并且被大多数 R 包用作基本数据结构。

```
> x<-matrix(1:10,5,2) # 生成一个 5 x 2 的矩阵
> x                     # 默认设置是按列填充
     [,1] [,2]          # 即 byrow=F
[1,]    1    6
[2,]    2    7
[3,]    3    8
[4,]    4    9
[5,]    5   10
```

以下两行代码是等效的。

```
> x<-matrix(1:10,5,2) # 默认按列填充
> x<-matrix(1:10,5,2,byrow=F)
```

要将上述矩阵转换为一个带有额外 `ticker` 列的数据框，我们有以下 R 代码。

```
> data.frame('ibm',x) # 将其转换为数据框
  x.ibm. X1 X2
1    ibm  1  6
2    ibm  2  7
3    ibm  3  8
```

## 9.13 回收规则

当两个向量长度不同时，回收规则就会生效：换句话说，短向量的元素会被重复利用。当长向量的长度恰好是短向量的n倍时，我们不会看到警告信息。下面是一个简单的例子。

```
> x<-1:6
> y<-2:3
> d<-data.frame(x,y)
> d
  x y
1 1 2
2 2 3
3 3 2
4 4 3
5 5 2
6 6 3
```

从上面的输出中，我们知道短向量y被重复利用了三次。由于没有警告信息，这对于`data.frame()`函数来说不是一个好的特性。为了解决这个问题，我们设计了一个章末习题。另一方面，当长向量的长度不是短向量的整数倍时，会出现错误信息。

```
> x<-2:5          # 5-2+1 = 4
> y<-1:6          # 6-1+1 = 6
> data.frame(x,y)
Error in data.frame(x, y) :
  arguments imply differing number of rows: 4, 6
```

## 9.14 添加列名：colnames()

我们可以使用`colnames()`函数为每一列添加名称，并使用`var$colname`来引用各个列。

```
> y<-data.frame('ibm',matrix(0:9,5,2))
> colnames(y)<-c("ticker","year","ret")
> y$ticker
[1] ibm ibm ibm ibm ibm
Levels: ibm
```

第一列的名称是`ticker`。引用第一列的另一种方式是`y[,1]`。

## 9.15 直接访问列：attach()

`attach()`函数使得数据集中的列可以直接被访问。

```
> y<-data.frame('ibm',matrix(0:9,5,2))
> colnames(y)<-c("ticker","year","ret")
> ticker
Error: object 'ticker' not found
> attach(y)
> ticker
[1] ibm ibm ibm ibm ibm
Levels: ibm
```

要使变量中的列不再直接可用，我们使用`detach()`函数。换句话说，`detach()`函数是`attach()`函数的反操作。

```
> detach(y)
> ticker
Error: object 'ticker' not found
> a<- c(2.0, 0.3, 2.5)
> b<- c("ticker", "date", "ret")
> c<- c(T, T,FALSE)
> x<-data.frame(a, b,c)
> x
  a      b     c
1 2.0 ticker  TRUE
2 0.3   date  TRUE
3 2.5    ret FALSE
```

## 9.16 数据框的数据类型是列表

再次强调，数据框的数据类型是`list`。

```
> x<-matrix(1:10,5,2)
> y<-data.frame('ibm',x)
> typeof(y) #将矩阵转换为数据框
[1] "list"
```

## 9.17 从输入文件读取数据

对于IBM的月度历史数据，我们可以使用以下代码来获取它。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ibmMonthly.csv")
> x<-read.csv(infile)
> typeof(x)
[1] "list"
> head(x)
```

| Date | Open | High | Low | Close | Adj.Close | Volume |
|---|---|---|---|---|---|---|
| 1962-02-01 | 6.978967 | 7.151052 | 6.781389 | 6.845124 | 1.589992 | 6087720 |
| 1962-03-01 | 6.870618 | 7.087317 | 6.759082 | 6.790950 | 1.577623 | 5687625 |
| 1962-04-01 | 6.787763 | 6.787763 | 5.736138 | 5.787126 | 1.344422 | 13516935 |
| 1962-05-01 | 5.787126 | 6.242830 | 4.525175 | 5.003187 | 1.162304 | 51659325 |
| 1962-06-01 | 4.984066 | 4.984066 | 3.824092 | 4.324410 | 1.004773 | 71679765 |
| 1962-07-01 | 4.324410 | 5.015934 | 4.314850 | 4.933078 | 1.146196 | 43014135 |

我们也可以向上述数据集中添加一个股票代码"IBM"。

```
> y<-data.frame("ibm",x)
> names<-colnames(x)
> colnames(y)<-c("Ticker",names)
> head(y)
```

| Ticker | Date | Open | High | Low | Close | Adj.Close | Volume |
|---|---|---|---|---|---|---|---|
| ibm | 1962-02-01 | 6.978967 | 7.151052 | 6.781389 | 6.845124 | 1.589992 | 6087720 |
| ibm | 1962-03-01 | 6.870618 | 7.087317 | 6.759082 | 6.790950 | 1.577623 | 5687625 |
| ibm | 1962-04-01 | 6.787763 | 6.787763 | 5.736138 | 5.787126 | 1.344422 | 13516935 |
| ibm | 1962-05-01 | 5.787126 | 6.242830 | 4.525175 | 5.003187 | 1.162304 | 51659325 |
| ibm | 1962-06-01 | 4.984066 | 4.984066 | 3.824092 | 4.324410 | 1.004773 | 71679765 |
| ibm | 1962-07-01 | 4.324410 | 5.015934 | 4.314850 | 4.933078 | 1.146196 | 43014135 |

下面是一个与`data.frame()`函数相关的例子。

```
> x <- data.frame(cbind(x=1, y=1:10))
> x
```

| | x | y |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 1 | 2 |
| 3 | 1 | 3 |
| 4 | 1 | 4 |
| 5 | 1 | 5 |
| 6 | 1 | 6 |
| 7 | 1 | 7 |
| 8 | 1 | 8 |
| 9 | 1 | 9 |
| 10 | 1 | 10 |

执行`help(data.frame)`后，我们将看到它的用法。

```
data.frame(..., row.names = NULL, check.rows =
FALSE,check.names = TRUE, stringsAsFactors =
default.stringsAsFactors())
```

## 9.18 将数据框转换为矩阵

下面，我们首先生成一个数据框，然后将其转换为数据矩阵。`data.matrix()`函数可用于将数据框转换为矩阵。

```
> x <- data.frame(a=1:3, b=letters[10:12],
    c=seq(as.Date("2004-01-01"), by = "week", len =
    3), stringsAsFactors = TRUE)
> x
  a b          c
1 1 j 2004-01-01
2 2 k 2004-01-08
3 3 l 2004-01-15
> data.matrix(x)
  a b     c
[1,] 1 1 12418
[2,] 2 2 12425
[3,] 3 3 12432
```

“xts”包代表可扩展时间序列。它通过扩展zoo（另一个R包）来统一处理R的不同基于时间的数据类，最大化原生格式信息的保留，并允许用户级别的自定义和扩展，同时简化了跨类互操作性。该包包含几个数据集；其中之一是`sample_matrix`。

```
> library(xts)              # 加载包
> data(sample_matrix)        # 加载数据集
> typeof(sample_matrix)
[1] "double"
> x<- data.frame(sample_matrix)
> typeof(x)
[1] "list"
```

## 9.19 生成列表

这是一个生成列表类型变量的例子。

```
> x<- list(name="John",spouse="Mary",no.children=2,child.ages=c(14,9))
> class(x)
 [1] "list"
```

要显示内容，只需输入其名称。

```
> x
$name
 [1] "John"
$spouse
 [1] "Mary"
$no.children
 [1] 2
$child.ages
 [1] 14  9
```

## 9.20 列表的长度和大小

列表的长度给出了最高级别的项目数量。在上面的例子中，长度将是4，即name、wife、number of children和ages。

```
> length(x)
[1] 4
```

要获取单个股票的市值，定义为流通股数乘以相应价格，我们有以下代码。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"amexCap.csv")
> x<-read.csv(infile)
> head(x)
  Symbol                                Name MarketCap Exchange
1  AA-P                          Alcoa Inc.    $43.6     AMEX
2   AAC              Ableauctions.Com Inc      $4.3     AMEX
3   AAU        Almaden Minerals; Ltd.    $89.4     AMEX
4   ABL            American Biltirite Inc.    $19.1     AMEX
5   ABP      Abraxas Petroleum Corporation   $219.0     AMEX
6   ACU      Acme United Corporation.    $46.9     AMEX
```

第一列Symbol是股票代码，市值的单位是百万。对于后一个值，我们可以快速验证。从http://finance.yahoo.com，对于AAU，我们可以找到其当前市值，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_303_0.png)

最后一列Exchange是股票交易所，AMEX代表美国证券交易所。`typeof()`函数用于检查其类型。

```
> typeof(x)
[1] "list"
> length(x)
[1] 4
> head(x[[1]])
[1] "AA-P" "AAC"  "AAU"  "ABL"  "ABP"  "ACU"
> head(x[[5]])
Error in .subset2(x, i, exact = exact) : subscript out of bounds
> head(x[[2]],10)
[1] "Alcoa Inc."
[2] "Ableauctions.Com Inc"
[3] "Almaden Minerals; Ltd."
[4] "American Biltirite Inc."
[5] "Abraxas Petroleum Corporation"
[6] "Acme United Corporation."
[7] "AeroCentury Corp."
[8] "Allied Defense Group (The)"
[9] "Adherex Technologies Inc"
[10] "Morgan Stanley"
```

## 9.21 调用列表的元素

要引用列表中的每个项目，我们使用`[[ ]]`，例如`x[[1]]`表示第一个项目。

```
> x<-list(name="John",spouse="Mary",no.children=2,child.ages=c(14,9))
> x[[1]]
[1] "John"
> x[[4]]
[1] 14 9
```

调用列表元素的第二种方式是使用`x$name`或`x[[name]]`。

```
> x$name
[1] "John"
> x[["name"]]
[1] "John"
```

## 9.22 x[1] 与 x[[1]] 的区别

区分`x[[1]]`和`x[1]`至关重要。`[[...]]`用于选择单个元素，而`[...]`是一个通用的下标运算符。因此，前者`x[[1]]`是列表`x`中的第一个对象。后者`x[1]`是列表`x`的一个子列表，仅包含第一个条目。如果是一个命名列表，名称会被传递到子列表。注意`x[[1]]`和`x[1]`之间的区别。

```
> x[[1]]
[1] "John"
> x[1]
$name
[1] "John"
> typeof(x[[1]])
[1] "character"
> typeof(x[1])
[1] "list"
```

我们知道第4个数据项包含两个数据点：14和9。

```
> x[[4]]
[1] 14  9
```

要进入下一层级，我们使用[[]]结构。要获取第一个项目，即14，我们使用x[[4]][1]。

```
> x[[4]][1]
[1] 14
```

## 9.23 向现有列表添加更多数据

向现有列表添加更多数据很容易。

```
> x <- list(name="John", spouse="Mary", no.children=2, child.ages=c(14,9))
> x[[1]][2] <- "Paul"
```

## 9.24 长名称及其最少可区分字母数

对于一个长名称，我们只需要足够的字母来识别它。我们使用相同的例子来说明。我们有4个变量名：name、spouse、no.children和child.ages。

```
> x <- list(name="John", spouse="Mary", no.children=2, child.ages=c(14,9))
```

我们可以使用$name来指定第一个项目。

```
> x$name
[1] "John"
```

由于有两个名称以字母n开头，我们需要更多的字母来区分它们。在这种情况下，两个字母就足够了。

```
> x$na                  # same as x$name
[1] "John"
```

由于只有一个名称以字母s开头，即spouse，我们只需要一个字母。

```
> x$s
[1] "Mary"
> typeof(x[[1]])
[1] "character"
```

## 9.25 为顶层添加数据

例如，在上面的例子中，x的长度为4。如果我们想添加家庭地址，只需使用x[[5]]。

```
> x[[5]] <- list(home.address="123, Board St, Philadelphia, PA 12245")
```

## 9.26 连接列表

我们可以将一个列表与另一个列表组合起来。

```
> list.x <- list(name="John", spouse="Mary", no.children=2, child.ages=c(14,9))
> list.y <- list(name="Peter")
> list.z <- list(name="Paul", spouse="Jen")
> k <- c(list.x, list.y, list.z)
> length(k)
[1] 7
```

## 9.27 总结

在本章中，我们首先讨论了为什么需要一个真正的日期变量以及如何生成它。然后，我们展示了如何使用这个真正的日期变量来切片数据以及合并两个或三个数据集。我们还讨论了data.frame()和list()函数的应用。使用data.frame()函数，我们可以包含不同类型的数据，例如字符串变量和数值变量。此外，我们学习了如何将列表转换为矩阵。

在下一章，*第10章：矩阵操作*，我们将展示如何定义一个矩阵并展示矩阵的应用。更重要的是，我们将解释几个最常用的R函数，如matrix()和as.matrix()，以及如何使用矩阵来操作数据和简化我们的代码。例如，使用矩阵乘法来估计投资组合收益的代码要简单得多。

## 参考文献

Quick-R, Date variable, https://www.statmethods.net/input/dates.html

## 附录A：对于第6周，请执行以下代码

```
source("http://datayyy.com/rpy/week6.txt")
```

```
*------------------------------------------------------------*
* Programming for Data Analytics          2022 by Yan         *
*------------------------------------------------------------*
* .c1  R basics                                              *
* .c2  Simple R functions                                    *
* .c3  Open data                                             *
* .c4  Data input                                            *
* .c5  Simple data manipulation                              *
* .c6  Data output                                           *
* .c7  Loops,if else, logic or, and                          *
* .c8  Plots, and graphs                                     *
* .c9  Date var, data.frame and list                         *
*------------------------------------------------------------*
* >.c9    # go to chapter 9                                  *
* >.uu    # go to the utility menu                           *
* >.rpy   # back to this menu                                *
*------------------------------------------------------------*
```

## 附录B：对于与第9章相关的内容，请执行.c9，如下所示。

```
> .c9
function(i){
" i  Chapter 9: True date var, data.frame and list
------------------------------------------------------------
 1  What is a true date variable? Sys.Date() for today
 2  as.Date() function
 3  get year, month and day, as integer
 4  seq() of dates
 5  Converting an integer to a true date variable
 6  timeDate package/holiday  and weekdays() function
 7  Get RData without knowing  its name : Method I
 8  Get RData without knowing  its name : Method II .load()
 9  Get RData locally or remotely: .load()
10  subset: between date1 and date2
11  subset: a specific year
12  data.frame
13  recycling rule
14  colnames() and rownames()
15  attach() function
16  output from read.csv(): list
17  data frame to matrix
18  libary(xts) # eXtensible Time Series
19  Videos
20  Links
21  One example of 'list'
22  x[] vs. x[[]] x[[[]]]

Example #1:>.c9    # find out the above list
Example #2:>.c9(1) # find the 1st explanation
```

## 练习

9.1 真正的日期变量的定义是什么？

9.2 给出几种生成真正日期变量的方法。

9.3 我们如何从一个真正的日期变量中提取年、月和日？

9.4 生成2021年的所有日期。

9.5 data.frame()函数的用途是什么？

9.6 对于一个矩阵，它能否同时容纳不同的数据类型，例如字符串和数值变量？

9.7 下载苹果、IBM和微软的月度历史价格数据，并将它们合并成一个单一的数据集。注意，日期必须是一个真正的日期变量。

9.8 我们如何将矩阵转换为数据框？

9.9 使用数据框相对于矩阵有什么优势？

9.10 编写一个R函数来防止回收规则，如下所示。

```
> y <- 1:6
> x <- 2:3
> data.frame(x, y)
  x y
1 2 1
2 3 2
3 2 3
4 3 4
5 2 5
6 3 6
```

9.11 当使用cbind()函数组合一个字符向量和一个数值向量时，我们的最终输出是什么？如果我们使用data.frame()类型代替，我们的最终输出是什么？

9.12 我们如何找到数据框的维度？

9.13 行名是什么？

9.14 编写CSV文件时，我们如何移除数据集的行名？

9.15 attach()函数的用途是什么？

9.16 attach()函数的反函数是什么？

9.17 从雅虎财经(http://finance.yahoo.com)下载国际商业机器公司(IBM)的月度历史价格数据。通过read.csv()函数读取后，数据的格式是什么？

9.18 数据文件位于http://datayyy.com/data_R/ff3Monthly.RData。前几行如下所示。

| DATE | MKT_RF | SMB | HML | RF |
|---|---|---|---|---|
| 1 1926-07-01 | 0.0296 | -0.0230 | -0.0287 | 0.0022 |
| 2 1926-08-01 | 0.0264 | -0.0140 | 0.0419 | 0.0025 |
| 3 1926-09-01 | 0.0036 | -0.0132 | 0.0001 | 0.0023 |

9.19 一个名为p4f_code1.zip的zip文件包含许多python程序。使用以下代码，我们可以生成这样一个列表(myList)。

```
path <- "http://datayyy.com/data_zip/ "
infile <- paste0(path, "p4f_code1.zip")
outfile <- tempfile()
download.file(infile, outfile)
library(zip) # install.packages('zip')
myList <- zip_list(outfile)
```

a) 我们如何显示单个程序，例如第3个？
b) 我们如何生成n，即p4f_code1.zip中包含的Python程序数量？

9.20 在https://www.fool.com/retirement/2021/07/14/37-states-that-dont-tax-social-security-benefits/，我们可以找到哪些州会对社会保障福利征税或不征税。编写一个R程序，仅使用前13个会对社会保障福利征税的州来生成R数据集：

1. 科罗拉多州
2. 康涅狄格州
3. 堪萨斯州
4. 明尼苏达州
5. 密苏里州
6. 蒙大拿州
7. 内布拉斯加州
8. 新墨西哥州
9. 北达科他州
10. 罗德岛州
11. 犹他州
12. 佛蒙特州
13. 西弗吉尼亚州

# 第10章

## 矩阵操作

### 引言

矩阵及其相关操作的知识将在多个领域帮助读者/学生。首先，对于某些公式，用矩阵表达会更清晰。一个典型的例子是求解线性回归。其次，对于某些数据操作，使用矩阵操作可以节省时间并减少编程错误的可能性。另一个例子与收益计算有关。在金融中，许多指标依赖于收益，例如总风险和市场风险计算。我们将涵盖以下主题：

- 标量、向量和矩阵
- `matrix()`函数，`byrow=FALSE`
- `length()`与`dim()`函数
- 矩阵与数据框
- 矩阵的一种数据类型
- 单位矩阵
- `colnames()`和`rownames()`
- 回收规则
- `matrix()`和`as.matrix()`
- `is.matrix()`和`is.data.frame()`函数
- `rbind()`和`cbind()`函数
- 转置：`t()`

## 10.1 标量、向量和矩阵

在*第5章：使用R进行简单数据操作*中，我们已经讨论了这些概念。这里，它作为复习。标量只有一个值，例如`year=2021`。`year`变量是一个标量，其值为2021。在下面的代码中，计数变量`n`也是一个标量变量。

```
> year <- 2021
> x <- 1:20
```

## 10.2 零矩阵、单位矩阵等

下面是一个生成一个3行2列全零矩阵的示例。

```
> x<-matrix(0,3,2)    # 3 by 2 with all zeros
> x
     [,1] [,2]
[1,]    0    0
[2,]    0    0
[3,]    0    0
```

单位矩阵是一个方阵，其主对角线上的元素为1，其余元素为0。主对角线是从西北（左上）到东南（右下）的连线。生成这种单位矩阵最简单的方法是使用`diag()`函数。

```
> x<-diag(5)
> x
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    0    0    0    0
[2,]    0    1    0    0    0
[3,]    0    0    1    0    0
[4,]    0    0    0    1    0
[5,]    0    0    0    0    1
```

第二种方法是先创建一个全零方阵，然后将主对角线上的单元格填充为1，如下所示。

```
x <- matrix(0, 5, 5)
diag(x) <- 1
```

## 10.3 将向量组合成矩阵：cbind()

我们可以使用`cbind()`函数将两个或多个向量组合成一个矩阵。

```
> x<-c(1,2,3)
> y<-c(100,123,717)
> z<-cbind(x,y)
> z
  x   y
[1,] 1 100
[2,] 2 123
[3,] 3 717
> is.matrix(z)
[1] TRUE
```

## 10.4 回收规则

当两个或多个长度不同的向量被组合成一个矩阵时，会应用回收规则；换句话说，短向量中的数据项将被循环使用。

```
> a<-1:10    # length is 10  (10-1+1)
> b<-100:105    # length is  6  (105-100+1)
> z<-cbind(a,b)
```

以下输出显示了较短向量中的元素是如何被循环使用的。

```
> z
       a   b
 [1,]  1 100
 [2,]  2 101
 [3,]  3 102
 [4,]  4 103
 [5,]  5 104
 [6,]  6 105
 [7,]  7 100
 [8,]  8 101
 [9,]  9 102
[10,] 10 103
```

下面给出了另一个包含10个值（从1到10）的示例。命令`matrix(x,3,5)`要求15个值（因为3乘以5等于15）。因此，前5个值（1到5）被循环使用。

```
> x<-1:10
> matrix(x,3,5)
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    4    7   10    3
[2,]    2    5    8    1    4
[3,]    3    6    9    2    5
Warning message:
In matrix(x, 3, 5) :
  data length [10] is not a sub-multiple or multiple of the number of rows [3]
```

## 10.5 矩阵中的单一数据类型

正如我们在前面章节中提到的，矩阵的一个关键特性是它们只存储一种类型的数据，例如数值或字符串。这与数据框（data frame）有很大不同，数据框可以存储不同类型的数据。当其中一个向量是字符型时，最终的矩阵将变成字符矩阵；换句话说，所有非字符向量都将被转换为字符向量。

```
> a<-c("a","b","c")
> b<-c(1,2,5)
> c<-cbind(a,b)
> c
  a b
[1,] "a" "1"
[2,] "b" "2"
[3,] "c" "5"
```

## 10.6 从向量转换为矩阵

生成矩阵的另一种简单方法是将向量转换为矩阵。下面我们生成一个取值从1到10的向量。显然，它的长度为10。我们将其转换为一个5行2列的矩阵。

```
> x<-1:10
> y<-matrix(x,5,2)
```

有两种方式可以将这10个值排列在矩阵中：按行或按列。默认是按列排列，即先填充第一列，然后是第二列，依此类推。

```
> x<-1:10
> y<-matrix(x,5,2)
> y
     [,1] [,2]
[1,]    1    6
[2,]    2    7
[3,]    3    8
[4,]    4    9
[5,]    5   10
```

要按行排列这些值，我们需要指定`"byrow=TRUE"`或`"byrow=T"`。

```
> y<-matrix(x,5,2,byrow=T)
> y
     [,1] [,2]
[1,]    1    2
[2,]    3    4
[3,]    5    6
[4,]    7    8
[5,]    9   10
```

要显示矩阵的维度，我们使用`dim()`函数。

```
> dim(y) # to show the dimension of a matrix
[1] 5 2
```

或者，也可以使用`nrow()`和`ncol()`函数来获取矩阵的维度。

```
> nrow(y)
[1] 5
> ncol(y)
[1] 2
```

## 10.7 矩阵的双重循环

矩阵的一个用途是编写双重循环来获取其每个数据项。下面展示了一个示例：假设我们有一个名为`y`的矩阵。

```
n_row<-nrow(y)
n_col<-ncol(y)
for(i in 1:n_row){
    for(j in 1:n_col){
        #
        # your codes here
        #
    }
}
```

当然，我们可以简化上述代码，无需定义`n`和`m`变量。

```
for(i in 1:nrow(y)){
    for(j in 1:ncol(y)){
        # your codes here
    }
}
```

在下面的代码中，我们计划生成一个2行3列的矩阵。请注意输入`"byrow=TRUE"`。

```
> x <- matrix(c(1,2,3,9,2,3), nrow = 2, ncol=3,
+ byrow=TRUE)
> x
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]    9    2    3
```

也请尝试以下代码（注意：`byrow=FALSE`）。矩阵将按列填充。

```
> x <- matrix(c(1,2,3,9,2,3), nrow = 2, ncol=3,
  byrow=FALSE)
```

`byrow`变量的默认值是`FALSE`。

```
> x<-matrix(c(1,2,3,9,2,3), nrow = 2, ncol=3)
  # the default setting is byrow=F
```

## 10.8 从列表到矩阵：as.matrix() 和 is.matrix()

`as.matrix()`函数可用于将列表格式的数据集转换为矩阵。假设我们有以下数据集。

1 2
3 4

在下面的程序中，`read.table()`函数用于从剪贴板获取数据集。

```
> x<-read.table("clipboard")    # for windows users
> x<- read.table(pipe("pbpaste"))# for Mac users
> typeof(x)
  [1] "list"
> y<-as.matrix(x)
> is.matrix(y)
  [1] TRUE
```

## 10.9 矩阵的子集

假设`x`是一个矩阵。要获取第一列或第一行，我们使用以下代码。

```
> x[,1]    # get the first column
> x[1,]    # get the first row
```

类似地，要获取第1到10行和第2到4列，我们有以下代码。

```
> x[1:10,2:4]    # rows 1:10 and columns 2:4
```

基于以下代码，我们可以通过打印其值来查看矩阵。

```
x<-matrix(rnorm(20),4,5)
for(i in 1:nrow(x))
    for(j in 1:ncol(x))
        print(x[i,j])
```

负数表示“排除”。例如，我们在以下代码中排除第2列。

```
> x<-matrix(1:12,3,4)
> x
     [,1] [,2] [,3] [,4]
[1,]    1    4    7   10
[2,]    2    5    8   11
[3,]    3    6    9   12
> y<-x[,-2]           # remove the second column
> y
     [,1] [,2] [,3]
[1,]    1    7   10
[2,]    2    8   11
[3,]    3    9   12
```

## 10.10 为矩阵添加列名

此例中使用`colnames()`函数。

```
> x<-matrix(1:9,3,3)
> colnames(x)<-c("col1","col2","col3")
> x
     col1 col2 col3
[1,]    1    4    7
[2,]    2    5    8
[3,]    3    6    9
```

## 10.11 使用列名

当引用特定列时，我们可以使用变量名、美元符号和列名。下面展示了一个示例。

```
> x<-matrix(1:12,3,4)
> y<-data.frame(x)
> colnames(y)<-c("aa","bb","cc","dd")
> y$aa
[1] 1 2 3
```

为了使`a`、`b`、`c`列可以直接使用而无需引用变量名，我们可以使用`attach()`函数。

```
> attach(y)
> aa
[1] 1 2 3
```

`attach()`的反向操作是`detach()`。

```
> detach(y)
> aa
Error: object 'aa' not found
```

## 10.12 求解线性方程组

假设我们有以下方程组。要在R中求解线性逆模型，用户可以使用一个名为`limSolve`的包。

$$\begin{cases} 3x_1 + 2x_2 - x_3 = 0 \\ 3x_1 - x_2 + x_3 = 1 \\ -x_1 + 4x_2 + 0.5x_3 = -1 \end{cases} \quad (2)$$

根据上述方程，我们可以如下定义A和b。

$$A = \begin{bmatrix} 3 & 2 & -1 \\ 3 & -1 & 1 \\ -1 & 4 & 0.5 \end{bmatrix}$$

$$x = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}$$

$$b = \begin{bmatrix} 0 \\ 1 \\ -1 \end{bmatrix}$$

$$A * x = b$$

由此，我们赋值变量A和b，并仔细检查它们的值。

```
a<-c(3,2,-1,3,-1,1,-1,4,0.5)
A<-matrix(a,3,3)
> A
     [,1] [,2] [,3]
[1,]    3    3 -1.0
[2,]    2   -1  4.0
```

## 10.13 apply() 函数

在估计向量的均值、最大值、最小值、标准差时，我们可以直接应用这些函数，如下所示。

```
> x<-1:10
> mean(x)
[1] 5.5
> max(x)
[1] 10
> sd(x)
[1] 3.02765
> min(x)
[1] 1
```

由于矩阵有两个维度，我们可能需要基于列或行来估计某些值，例如求和。对于这些情况，我们可以使用 `apply()` 函数。

```
> x<-matrix(1:10,5,2)
> x
     [,1] [,2]
[1,]    1    6
[2,]    2    7
[3,]    3    8
[4,]    4    9
[5,]    5   10
```

例如，我们计划分别按行和列估计最大值。

```
> x<-matrix(1:10,5,2)
> x
     [,1] [,2]
[1,]    1    6
[2,]    2    7
[3,]    3    8
[4,]    4    9
[5,]    5   10
> apply(x,1,max)        # 1 代表行
[1]  6  7  8  9 10
> apply(x,2,max)        # 2 代表列
[1]  5 10
```

## 10.14 转置：t()

假设一个矩阵的维度是 n 行 m 列。该矩阵的转置将是 m 行 n 列。换句话说，旧矩阵的第一列将成为新矩阵的第一行。相关函数是 `t()`，只有一个字母。以下代码首先生成一个 5 行 2 列的矩阵，然后通过应用 `t()` 函数将其转置为 2 行 5 列的矩阵。

```
> x<-matrix(1:10,5,2)
> x
     [,1] [,2]
[1,]    1    6
[2,]    2    7
[3,]    3    8
[4,]    4    9
[5,]    5   10
> t(x)
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    2    3    4    5
[2,]    6    7    8    9   10
```

## 10.15 矩阵的逆

如果 x 是一个非零标量，那么 x 的逆将是 y=1/x。换句话说，x*y=x*1/x=1。对于矩阵的逆，我们首先定义一个单位矩阵。单位矩阵是一个方阵，其主对角线（从西北到东南）上的元素为 1，所有其他数据项为 0。下面是一个 3x3 的单位矩阵。

![](img/0652452c78b72830466692f6bfd32d0d_321_0.png)

假设 A 是一个方阵，我们使用 `solve(A)` 函数来获取其逆矩阵。

```
> solve(A)    # 获取 A 的逆矩阵
```

A 的逆矩阵与 A 的乘积 `inverse(A)*A` 是一个单位矩阵。

```
> A<-matrix(c(3,2,-1,3,-1,1,-1,4,0.5),3,3)
> inv_A<-solve(A)
> inv_A%*%A
          [,1]        [,2]        [,3]
[1,]  1.000000e+00 -5.551115e-17 -5.551115e-17
[2,] -1.110223e-16  1.000000e+00  2.775558e-17
[3,] -5.551115e-17  5.551115e-17  1.000000e+00
```

## 10.16 矩阵运算：加法和减法

两个矩阵相加的唯一要求是它们必须具有相同的维度，即都是 n 行 m 列。假设我们有两个矩阵：A 和 B。A 的数据项是 $a_{i,j}$，其中 i 是行号，j 是列号，而 B 的类似数据项是 $b_{i,j}$。以下公式显示了当 C=A+B 或 C=A-B 时的结果。

$$c_{i,j}=a_{i,j}+b_{i,j}, \quad i=1,2,...,n; j=1,2,...,m \quad (3A)$$
或
$$c_{i,j}=a_{i,j}-b_{i,j}, \quad i=1,2,...,n; j=1,2,...,m \quad (3B)$$

其中 $c_{i,j}$ 是矩阵 C 中第 i 行、第 j 列的数据项，$a_{i,j}$（$b_{i,j}$）是矩阵 A（B）中第 i 行、第 j 列的数据项。在以下代码中，矩阵 a 和 b 都是 5 行 2 列的维度。

```
> set.seed(123)
> a<-matrix(1:10,5,2)
> b<-matrix(rnorm(10),5,2)
> a
     [,1] [,2]
[1,]    1    6
[2,]    2    7
[3,]    3    8
[4,]    4    9
[5,]    5   10
> b
         [,1]        [,2]
[1,] -0.56047565  1.7150650
[2,] -0.23017749  0.4609162
[3,]  1.55870831 -1.2650612
[4,]  0.07050839 -0.6868529
[5,]  0.12928774 -0.4456620
> dim(a)
[1] 5 2
> dim(b)
[1] 5 2
> a+b
         [,1]     [,2]
[1,] 0.4395244 7.715065
[2,] 1.7698225 7.460916
[3,] 4.5587083 6.734939
[4,] 4.0705084 8.313147
[5,] 5.1292877 9.554338
```

对于矩阵 a，它的第一个数字是 1，而矩阵 b 的第一个值是 -0.56047565。因此，它们的和将是 0.4395244（1 + (-0.56047565)）。如果它们的维度不同会发生什么？以下代码显示我们会得到一个错误信息。

```
> x<-matrix(1:10,5,2)
> y<-matrix(1:10,2,5)
> x+y
Error in x + y : non-conformable arrays
```

## 10.17 矩阵运算：乘法

在本章中，我们介绍两种类型的矩阵乘法。接下来的两行展示了它们的操作。

```
> C<-A%*%B    # 类型 I
> C<-A*B        # 类型 II
```

第一种类型可能是最广泛使用的。我们将在这里讨论第一种类型，并在下一节讨论第二种类型。假设我们有一个维度为 n 行 k 列的矩阵 A 和一个维度为 k 行 m 列的矩阵 B。它们的乘积 A%*%B 的维度将是 n 行 m 列。

C(n 行 m 列) = A(n 行 k 列) * B(k 行 m 列) (4)

对于单个数据点（项），我们有以下公式。

C(i,j) = sum [a(i,t)*b(t,j)], t=1,2,...,k (5)

下面，让我们看一个简单的例子。上述运算的运算符是 `%*%`，如下所示。

```
> A<-matrix(1:6,3,2)
> A
     [,1] [,2]
[1,]    1    4
[2,]    2    5
[3,]    3    6
> B<-matrix(2:7,2,3)
> B
     [,1] [,2] [,3]
[1,]    2    4    6
[2,]    3    5    7
> C<-A%*%B
> C
     [,1] [,2] [,3]
[1,]   14   24   34
[2,]   19   33   47
[3,]   24   42   60
```

对于乘积的第一个数字，我们取矩阵 A 的第一行乘以矩阵 B 的第一列，即 1*2+4*3=14。如果我们使用 `a*b` 而不是 `a%*%b`，我们将得到一个错误信息，如下所示。

```
> A*B
Error in A * B : non-conformable arrays
```

那么，当 a 和 b 都是矩阵时，`a*b` 的条件是什么？下一节将提供解释。

## 10.18 矩阵运算：乘法 a*b

矩阵乘法的第二种方式如下所示。假设矩阵 A 和 B 都具有相同的维度，n 行 m 列。最终的乘积 C 将具有相同的维度，即 n 行 m 列。对于最终矩阵的每个数据项，我们有以下公式。

c(i,j) = a(i,j)*b(i,j) (6)

显然，一个矩阵与自身相乘将是一个很好的例子。

```
> a<-matrix(1:10,5,2)
> a
     [,1] [,2]
[1,]    1    6
[2,]    2    7
[3,]    3    8
[4,]    4    9
[5,]    5   10
> a*a
     [,1] [,2]
[1,]    1   36
[2,]    4   49
[3,]    9   64
[4,]   16   81
[5,]   25  100
```

## 10.19 检查不同的数据类型

要检查不同的数据类型，我们有一组以 `is.` 开头的函数。（注意 `is` 后面的点）。

```
> is.numeric(x)
> is.character(x)
> is.vector(x)
> is.matrix(x)
> is.data.frame(x)
```

另一方面，要转换为特定的数据类型，我们有一组以 “as.” 开头的 R 函数，如下所示。

```
> as.numeric(x)
> as.character(x)
> as.vector(x)
> as.matrix(x)
> as.data.frame(x)
```

## 10.20 收益率估计

在金融学中，我们研究风险与回报之间的权衡。定义风险的方法有很多，例如收益率的标准差（用于总风险）或线性回归的斜率（市场风险）。因此，估计收益率非常重要。一个定义是关于百分比收益率的，定义如下：

$R(t) = [ P(t) - P(t-1) ] / P(t-1)$ , (7)

其中 R(t) 是 t 期的收益率，P(t) 是 t 时刻的价格。假设我们对 IBM 的月度收益率感兴趣。从 http://finance.yahoo.com，我们可以下载其月度历史价格数据。或者，我们可以使用以下代码来检索其数据。

```
> path<-"http://datayyy.com/data_csv/"
> infile<-paste0(path,"ibmMonthly.csv")
> x<-read.csv(infile)
> head(x)
```

| 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 | 调整后收盘价 | 成交量 |
|---|---|---|---|---|---|---|
| 1 1962-02-01 | 6.978967 | 7.151052 | 6.781389 | 6.845124 | 1.589992 | 6087720 |
| 2 1962-03-01 | 6.870618 | 7.087317 | 6.759082 | 6.790950 | 1.577623 | 5687625 |
| 3 1962-04-01 | 6.787763 | 6.787763 | 5.736138 | 5.787126 | 1.344422 | 13516935 |
| 4 1962-05-01 | 5.787126 | 6.242830 | 4.525175 | 5.003187 | 1.162304 | 51659325 |
| 5 1962-06-01 | 4.984066 | 4.984066 | 3.824092 | 4.324410 | 1.004773 | 71679765 |
| 6 1962-07-01 | 4.324410 | 5.015934 | 4.314850 | 4.933078 | 1.146196 | 43014135 |

为了估计月度收益率，我们使用月度调整后收盘价，基于以下公式。

$R(t) = [P(t) - P(t-1)] / P(t-1) = P(t) / P(t-1) - 1$ (8)

其中 $R_t$ 是 t 期的收益率，$P_t$ 是 t 时刻的调整后收盘价。例如，对于 1962 年 2 月，其月度收益率为 -0.009225 或 -0.9225%。

```
> n<-nrow(x)
> (0.565248-0.570511)/0.570511
 [1] -0.009225063
> 0.565248/0.570511-1
 [1] -0.009225063
```

为了估计所有收益率，我们可以编写一个循环。中间变量 i 的起始值是 2 而不是 1。在估计收益率时，我们将损失一个观测值：两个价格对应一个收益率，三个价格对应两个收益率。

```
returns<-NULL
for(i in 2:n){
    p2<-x$Adj.Close[i]
    p1<-x$Adj.Close[i-1]
    returns[i-1]<-p2/p1-1
```

## 10.21 trueMatrixMultiplication() 函数

本节为可选内容。我们可以编写一个函数来模拟 `%*%` 运算符。下面，我们将其称为 `trueMatrixMultiplication()`。

```r
> trueMatrixMulplication <- function(x, y) x %*% y
> x <- matrix(1:6, 3:2)
> x
     [,1] [,2]
[1,]    1    4
[2,]    2    5
[3,]    3    6
> y <- matrix(2:7, 2:3)
> y
     [,1] [,2] [,3]
[1,]    2    4    6
[2,]    3    5    7
> dim(x)
[1] 3 2
> dim(y)
[1] 2 3
> trueMatrixMulplication(x, y)
     [,1] [,2] [,3]
[1,]   14   24   34
[2,]   19   33   47
[3,]   24   42   60
```

让我们看看第一个值 14。由于其下标是 1,1，我们使用 `x` 的第一行和 `y` 的第一列，即 [1, 4] 和 [2, 3]。然后我们有 1*2 + 4*3=14。

## 10.22 投资组合收益估计

本节为可选内容。在金融领域，我们可能需要估计投资组合的收益。计算投资组合收益最常用的方法是等权重法或市值加权法。假设我们有一个包含 n 只股票的投资组合。对于等权重投资组合收益，我们有以下公式。

R_t=1/n*sum(R_i), I =1, 2, 3, ..., n (8)

其中 Rt 是时间 t 的投资组合收益，n 是股票数量，R_i 是时间 t 股票 i 的收益。假设我们有三只股票：Ra、Rb 和 Rc。那么它们的等权重投资组合收益将是。

Rt=(Ra + Rb + Rc)/3

对于加权投资组合收益，我们有以下公式。

Rt=1/n*sum(wi*Ri), I=1, 2, 3, ..., n, (9)

其中 wi 是股票 i 的权重。对于三个收益 Ra、Rb 和 Rc，加权投资组合收益将是。

Rt=Wa*Ra + Wb*Rb + Wc*Rc

下面，我们使用一个名为 SnP500Returns 的数据集，该数据集包含在 R 的 PortRisk 包中。该数据集包含 2013 年标普 500 指数成分股中 500 只股票为期一年的每日收益率，即构成 2013 年标普 500 指数的 500 只股票。接下来，我们展示如何根据给定的 5 只股票生成投资组合加权收益。

```r
> library(PortRisk)
> data(SnP500Returns)
> a <- SnP500Returns
> tickers <- colnames(a)
```

为了展示前 10 个每日收益率（行）的 10 只股票，我们有以下代码和结果。

```r
> a[1:5, 1:10]
          A        AA      AAPL      ABBV       ABC
2013-01-02  0.022692202  0.035452541  0.031184775        NA  0.007264238
2013-01-03  0.003612286  0.007834399 -0.012703328 -0.008390819 -0.002103542
2013-01-04  0.019519782  0.020960503 -0.028238561 -0.012719735  0.006529874
2013-01-07 -0.007097262 -0.017621601 -0.005896404  0.002131223  0.003249017
2013-01-08 -0.008104931  0.000000000  0.002680967 -0.022141126 -0.001391143
          ABT       ACE       ACN       ACT      ADBE
2013-01-02  0.0196432012  0.024558882  0.037780256 -0.021033617  0.017364288
2013-01-03  0.0372441732  0.005335331 -0.003565596  0.020102952 -0.015508262
2013-01-04 -0.0058542765  0.001236706  0.005491665 -0.007242176  0.010015898
2013-01-07  0.0080025050 -0.012311291 -0.004301720  0.004211518 -0.004995409
2013-01-08  0.0003065134 -0.016400014  0.005780791  0.011837204  0.005257636
```

假设我们对 5 只股票感兴趣：IBM、AAPL、WMT、JNJ 和 AA。在给定权重的情况下，它们在 2013 年的加权每日收益率是多少？

```r
> x <- data.frame(a$IBM, a$AAPL, a$WMT, a$JNJ, a$AA)
> head(x)
          a.IBM    a.AAPL     a.WMT     a.JNJ      a.AA
2013-01-02  0.024757513 0.031184775 0.014757665 0.0105279522 0.035452541
2013-01-03 -0.005518548 -0.012703328 -0.006383158 -0.0014556043 0.007834399
2013-01-04 -0.0037240797 -0.028238561  0.003716095  0.0114419381 0.020960503
2013-01-07 -0.004423854 -0.005896404 -0.009540919 -0.0020181642 -0.017621601
2013-01-08 -0.001373264  0.002680967  0.002841973  0.0001442897  0.000000000
2013-01-09 -0.002858203 -0.015760983 -0.000298775  0.0044626865 -0.002224695
```

这 5 只股票的权重之和应为 1，如下所示。

```r
> w <- c(0.26, 0.17, 0.14, 0.20, 0.23)  # 5 个权重
> sum(w)                                # 检查它们的总和
[1] 1
```

首先，我们展示一种繁琐的方法来计算加权投资组合收益。我们有两个循环：一个用于 2013 年的每一天，另一个用于单个股票。双重循环如下所示。

```r
library(PortRisk)
data(SnP500Returns)
a <- SnP500Returns
w <- c(0.26, 0.17, 0.14, 0.20, 0.23)
days <- rownames(a)
x <- data.frame(a$IBM, a$AAPL, a$WMT, a$JNJ, a$AA)
#
ret <- NULL
for(day in days){
    total <- 0
    b <- x[grep(day, rownames(x)), ]
    for(i in 1:5){
        total <- total + w[i] * b[i]
    }
    ret[day] <- as.numeric(total)
}
```

为了查看一些结果，我们使用 `head()` 函数。

```r
> head(ret)
2013-01-02  2013-01-03  2013-01-04  2013-01-07  2013-01-08  2013-01-09
0.024064113 -0.002977239  0.001126756 -0.007944920  0.000525450 -0.003083471
```

另一方面，通过矩阵运算，我们可以大大简化代码。

```r
> x2 <- as.matrix(x)
> returns <- x2 %*% w
> head(returns)
            [,1]
2013-01-02  0.024064113
2013-01-03 -0.002977239
2013-01-04  0.001126756
2013-01-07 -0.007944920
2013-01-08  0.000525450
2013-01-09 -0.003083471
```

完整代码如下。

```r
library(PortRisk)
data(SnP500Returns)
a <- SnP500Returns
w <- c(0.26, 0.17, 0.14, 0.20, 0.23)
days <- rownames(a)
x <- as.matrix(data.frame(a$IBM, a$AAPL, a$WMT,
a$JNJ, a$AA))
returns <- x %*% w
```

## 10.23 方差-协方差矩阵

本节为可选内容。在金融领域，许多情况下用户会计算方差-协方差矩阵。下面是一个例子。

```r
library(PortRisk)
data(SnP500Returns)
n <- 5
base <-
data.frame(rownames(SnP500Returns), SnP500Returns[, 1:n])
names <- colnames(base)
colnames(base) <- c("DATE", names[2:n])
rownames(base) <- NULL
head(base, 2)
base2 <- na.omit(base)
> cov(base2[, 2:n])
```

| | A | AA | AAPL | ABBV |
|---|---|---|---|---|
| A | 1.901283e-04 | 5.555116e-05 | 8.946271e-06 | 5.131498e-05 |
| AA | 5.555116e-05 | 2.289971e-04 | 4.202145e-05 | 3.315804e-05 |
| AAPL | 8.946271e-06 | 4.202145e-05 | 3.293066e-04 | 1.017466e-05 |
| ABBV | 5.131498e-05 | 3.315804e-05 | 1.017466e-05 | 2.455843e-04 |

## 10.24 总结

在本章中，我们讨论了如何定义矩阵以及矩阵的应用。更重要的是，我们解释了几个最常用的 R 函数，例如 `matrix()` 和 `as.matrix()`。此外，我们还讨论了如何使用矩阵运算来简化我们的代码。

在下一章，*第 11 章：字符串操作*，我们将首先讨论字符串操作的重要性，以及几个最常用的函数，例如 `paste()`、`paste0()`、`sub()`、`gsub()`、`length()`、`dim()`、`ncol()`、`nrow()`、`nchar()` 和 `string()`。此外，我们将介绍逻辑“或” `[ ]`、逻辑“与” `( )` 和逻辑“非” `^`（与字符串操作相关）、点号 `.` 的含义，以及重复指示符：`?`、`+` 和 `*`。最后但同样重要的是，我们将简要介绍正则表达式。

## 参考文献

Math warehouse,
https://www.mathwarehouse.com/algebra/matrix/multiply-matrix.php
MathWorks, Basic matrix manipulation,
https://www.mathworks.com/help/matlab/math/basic-matrix-operations.html;jessionid=3ab326d9f2591ef58f1331efc097

## 附录 A：对于第 7 周，我们发布以下代码行

```r
source('http://datayyy.com/rpy/week7.txt')
```

```
*------------------------------------------------------------*
* Programming for Data Analytics      2022 by Yan            *
*------------------------------------------------------------*
* .c1  R basics                                              *
* .c2  Simple R functions                                    *
* .c3  Open data                                             *
* .c4  Data input                                            *
* .c5  Simple data manipulation                              *
* .c6  Data output                                           *
* .c7  Loops,if else, logic or, and                          *
* .c8  Plot, graph and moving GIF                            *
* .c9  Date var, data.frame and list                         *
* .c10 Matrix manipulation [optional]                        *
* .c11 String manipulation                                   *
*------------------------------------------------------------*
* >.c12    # go to chapter 12                                *
* >.uu     # go to the utility menu                          *
* >.rpy    # back to this menu                               *
*------------------------------------------------------------*
```

## 附录 B：要查看第 10 章的内容，我们输入 .c10

```
> .c10
function(i){
" i  第 10 章：矩阵操作
-----------------------------------------------
1  什么是矩阵？
2  行、列与矩阵
3  矩阵操作的维度要求
4  t() 转置函数
5  cbind() 函数
6  长度不相等时的回收规则
7  使用回收规则
8  cbind()、matrix() 等：一种数据类型
9  rbind() 函数
10 矩阵乘法解释
11 dim()、nrow()、ncol() 函数
12 x %*% y
13 当 x 是向量时的 x %*% x
14 is.matrix()、as.matrix() 函数
15 一行乘以其自身的转置
16 一列乘以其自身的转置
17 一列乘以另一列的转置
18 * 用于逐元素乘法
19 所有运算符/函数列表
20 Youtube
21 链接
22 示例 #1：求解多个方程
23 示例 #2：返回估计值
24 示例 #3：投资组合收益。

示例 #1:>c10    # 查看上述列表
示例 #2:>c10(1) # 查看第 1 个解释
```

## 练习

- 10.1 列举几种生成矩阵的方法。
- 10.2 我们如何判断一个给定的 R 对象是否是矩阵？
- 10.3 我们如何找到矩阵的维度？相关的函数有哪些？
- 10.4 矩阵可以只有一列或一行吗？
- 10.5 什么是单位矩阵？我们如何生成一个 10x10 的单位矩阵？
- 10.6 矩阵可以包含不同类型的数据吗？
- 10.7 当我们将一个矩阵与另一个矩阵相加或相减时，有什么要求？
- 10.8 对于矩阵乘法，a*b 在矩阵维度方面有什么要求？a%*%b 呢？
- 10.9 如果我们组合两个长度分别为 10 和 6 的向量，最终矩阵的维度应该是多少？数据排列方式如何？
- 10.10 如果我们组合三个长度分别为 10、5 和 6 的向量，最终矩阵会是什么样子？
- 10.11 如果一个向量的长度是 20，而我们最终矩阵的维度是 6x4，最终矩阵会是什么样子？
- 10.12 我们如何确定矩阵的维度？
- 10.13 我们如何运行一个循环来遍历矩阵中的每个数据项？
- 10.14 对于矩阵乘法，a*b 和 a%*%b 有什么区别？
- 10.15 解释以下代码。

```
a <- matrix(1:12, 3, 4)
nrow(a)
col(a)
```

- 10.16 解释如何将向量转换为矩阵，并给出一个例子。
- 10.17 解释如何将两个向量合并为一个矩阵，并给出一个例子。
- 10.18 向量和矩阵有什么区别？
- 10.19 我们如何判断一个变量是否是矩阵？
- 10.20 求解以下线性方程组。

$$
\begin{cases}
x_1 + x_2 - 2x_3 = 0.5 \\
1.5x_1 + 2x_2 - x_3 = 1.2 \\
-2x_1 - 3x_2 + 0.5x_3 = 2
\end{cases}
$$

- 10.21 A*solve(A,b) 和 A%*%solve(A,b) 有什么区别？
- 10.22 对于 R 包 PortRisk 中的 SnP500Returns 数据集，随机选择 20 只股票并估计其每日加权收益。

```
> library(PortRisk)
> data(SnP500Returns)
> dim(SnP500Returns)
[1] 252 500
```

- 10.23 在本章中，我们学习了两种投资组合收益估计方法。对于等权重投资组合收益，我们有以下公式。

$$R_t = 1/n * \sum(R_i), \quad i = 1, 2, 3, ..., n \qquad (1)$$

其中 Rt 是时间 t 的投资组合收益，n 是股票数量，Ri 是时间 t 股票 i 的收益。对于加权投资组合收益，我们有以下公式。

$$R_t = 1/n * \sum(w_i * R_i), \quad i = 1, 2, 3, ..., n \qquad (2)$$

## 第 11 章：使用 R 进行字符串操作

### 引言

理解如何操作字符串非常重要。这里有一个简单的例子。我们可以编写一个 R 函数，从人口普查网站下载一个州的 zip 文件。由于它只针对一个州，我们可以手动编写程序。现在的问题是：我们如何下载所有 50 个州的数据加上华盛顿特区的数据？一个好办法是编写一个循环来完成。主要的命令行将是公共路径（网站）加上一个表示给定州的字符串变量，例如纽约；也就是说，我们将一个公共位置与给定州的名称组合 50 次，再加上华盛顿特区的名称作为我们的位置。换句话说，在处理完一个州的数据后，我们编写一个有 51 轮的循环来下载所有需要的数据集。本章末尾的一个问题与此示例相关。本章将涵盖以下主题：

- 字符串变量的定义
- 字符串操作的重要性
- 合并两个字符串变量：paste() 和 paste0()
- 替换：sub() 和 gsub() 函数
- length() 和 nchar() 的区别
- 字符串转数字，反之亦然，substring() 函数
- 逻辑“或”：[ ]，逻辑“与”：( )，逻辑“非”：^
- 重复指示符：点 (.)、?、+ 和 *
- 移除前导和尾随空格
- 简短名称函数：abbreviate()、letters 和 LETTERS
- 移除前导和尾随空格
- 正则表达式
- 示例：从 1993 年第一季度到 2021 年第一季度下载所有 SEC 季度索引文件。
- 示例：检索 2009 年至 2020 年所有公司的资产负债表。

### 11.1 字符串操作的一个例子

操作字符串变量非常重要。例如，在上一章中，我们学习了如何使用名为 download.file() 的 R 函数来检索远程数据集。如果我们只有几个数据集，我们可以手动将链接嵌入到代码中。下面显示了一个这样的例子。

```
> path1 <- "https://www.sec.gov/Archives/edgar/"
> path2 <- "full-index/2021/QTR2/"
> infile <- paste0(path1, path2, "company.zip")
> outfile <- 'index2021q2.zip'
> download.file(infile, outfile)
```

使用上述代码，我们可以下载 2021 年第二季度的 SEC 季度索引。索引数据的范围从 1993 年到今天（2021 年 8 月 18 日），因此目前有 106 个 zip 数据集。编写一个 R 函数，使用字符串操作来下载所有这些数据集是一个好主意。字符串操作的另一个重要应用是从文本文件中检索数据，例如各种演讲、小说、报告以及首席执行官（CEO）的年度报告文本格式。

数据通常分为两类：结构化数据和非结构化数据。例如，股票月度价格、CPI（消费者价格指数）和财务报表是结构化数据，而文字形式的财务报告、评论等是非结构化数据。与字符串操作相关的技能可用于从演讲和其他文本数据中收集有用信息。

### 11.2 赋值字符串变量

我们可以使用一对双引号将字符串或字符赋值给变量。

```
> x <- "this is"
> x
[1] "this is"
```

在上面的代码中，使用了一对双引号。另一方面，我们可以使用一对单引号代替双引号。

```
> y <- 'good morning!'
> y
[1] "good morning!"
```

在上面的简单例子中，我们使用一对双引号（或单引号）将字符串赋值给变量。在本章后面，我们将展示在某些情况下它们是不同的。当我们的原始句子包含双引号或单引号时，尤其如此。

### 11.3 is.character() 和 typeof() 函数

is.character() 和 typeof() 函数用于检查变量是否是字符串变量。在本章中，“字符串变量”和“字符变量”这两个短语可以互换使用。

```
> is.character(1)
[1] FALSE
> is.character("Hello ")
[1] TRUE
> a <- "this"
> typeof(a)
[1] "character"
```

### 11.4 向量/矩阵的列名是字符串

请注意，列名和行名是字符串。

```
> path <- 'http://datayyy.com/data_R/'
> infile <- paste0(path, 'ff3monthly.RData')
> a <- load(url(infile))
> a
[1] .x
> head(.x)
  DATE MKT_RF SMB HML RF
1 1926-07-01 0.0296 -0.0230 -0.0287 0.0022
2 1926-08-01 0.0264 -0.0140 0.0419 0.0025
3 1926-09-01 0.0036 -0.0132 0.0001 0.0023
4 1926-10-01 -0.0324 0.0004 0.0051 0.0032
5 1926-11-01 0.0253 -0.0020 -0.0035 0.0031
6 1926-12-01 0.0262 -0.0004 -0.0002 0.0028
> names <- colnames(.x)
> typeof(names)
[1] "character"
> d <- rownames(.x)
> typeof(d)
[1] "character"
```

## 11.5 toupper() 和 tolower() 函数

请记住，R 语言是区分大小写的。在本章后续内容中，匹配字符串时使用全大写或全小写字母至关重要。为此，可以使用 `toupper()` 和 `tolower()` 函数将变量转换为不同的大小写形式。

```
> tolower("very good ")
[1] "very good "
> toupper("International Business ")
[1] "INTERNATIONAL BUSINESS"
```

这类操作之所以非常重要，有几个原因。例如，当使用名为‘date’的公共变量匹配两个数据集时，我们必须确保它们的拼写完全相同。通常，将两个列名都转换为大写是个好主意。另一个例子是通过匹配公司名称来合并数据。第三个例子是从包含 2,766 个期刊名称的列表中搜索特定的期刊名称，这留作章末练习。

## 11.6 连接字符串：paste() 和 paste0()

要连接两个字符串，我们可以使用 `paste()` 函数并设置 `sep='pattern'`，其中 `sep` 代表分隔符。

```
> # 用逗号分隔
> paste("I love", " dogs", sep=",")
[1] "I love, dogs"
```

如果省略 `sep=""`，则会插入一个空格。这表明输入变量 `sep` 的默认值是一个空格。

```
> a<-"I love"
> b<-"dogs"
> paste(a,b)
[1] "I love dogs"
```

如果我们不希望字符串之间有任何内容，可以使用 `paste0()` 函数，或者使用 `paste()` 函数并将分隔符设为空，即 `sep=""`，如下所示。

```
> paste0("year","2020") # 方法一
[1] "year2020"
> paste("year","2020",sep="") # 方法二
[1] "year2020"
```

我们也可以将数字与字符串连接起来。

```
> x<- 2000
> paste0("year",x)
[1] "year2000"
```

上述结果表明，当将数字与字符串连接时，数值将被转换为字符串。当变量是一个向量时，我们会将该向量中的每个数据项与第二个字符串连接起来。

```
> x<-2000:2003
> y<-paste("year",x,sep="")
> y
[1] "year2000" "year2001" "year2002" "year2003"
```

上述代码与以下代码等效。

```
> x<-as.character(2000:2003)
> x
[1] "2000" "2001" "2002" "2003"
> paste("year",x,sep="")
[1] "year2000" "year2001" "year2002" "year2003"
```

同样，当省略 `sep` 的输入时，其默认值是一个空格。

```
> x<-2000:2003
> paste("year",x,sep="")
[1] "year2000" "year2001" "year2002" "year2003"
```

当然，我们也可以使用 `paste0()` 代替 `paste()` 函数。

## 11.7 数字转字符：as.character()

我们可以使用 `as.character()` 函数将数字转换为字符串。

```
> x<-1:10
> y<- as.character(x)
> y
[1] "1" "2" "3" "4" "5" "6" "7" "8"
[9] "9" "10"
```

或者，我们也可以使用 `paste()` 函数来改变其类型。当我们连接一个值与一个字符串时，这个特性已经有所体现。

```
> x<-2000:2003
> paste(x)
[1] "2000" "2001" "2002" "2003"
```

另一种将值转换为字符串的方法是应用 `toString()` 函数。

```
> toString(1)
[1] "1"
```

## 11.8 字符串转整数：stroi()

`stroi()` 函数用于将字符串转换为整数。

```
> x<-"9"
> x+1
Error in x + 1 : non-numeric argument to binary operator
> stroi(x)+1
[1] 10
```

“二元运算符”是一种对两个操作数进行操作并处理它们以获得结果的运算符。最常用的二元运算符包括加号 (+)、减号 (-)、乘号 (*)、除号 (/)、大于 (>)、小于 (<)、等于 (=)、大于等于 (>=) 和小于等于 (<=)。当输入的字符串变量包含非整数时，`stroi()` 函数将不起作用。

```
> x<-"9.9"
> stroi(x)
[1] NA
> stroi("year2001")
[1] NA
> stroi("2001.")
[1] NA
```

对于字符串“year2001”，我们可以在应用 `stroi()` 函数之前移除前缀“year”。在本章后续内容中，我们将展示如何移除所有字母并仅保留数值。对于字符串“-9.9”，我们也可以使用本章后面讨论的某些技术仅保留整数部分。

## 11.9 字符串转数字

要将字符串变量转换为数值变量，我们可以应用名为 `as.numeric()` 的函数。

```
# 下面的 x 被定义为字符变量
> x<-'1990'
> as.numeric(x)+1
[1] 1991
> x<-'10.25'
> as.numeric(x)+3
[1] 13.25
```

## 11.10 nchar()：字符数量

首先，学习者/读者应理解两个函数之间的区别：`length()` 函数用于检查向量中有多少个数据项，而 `nchar()` 函数用于显示给定字符串的字符数。下面是一个简单的例子。

```
> a<-c('This is', "A", "good")
> length(a)
[1] 3
```

显然，变量 `a` 有 3 个数据项，最后一项是 'good'，有 4 个字母，即 4 个字符长，如下所示。

```
> a[3]        # 第3个数据项
[1] "good"
> nchar(a[3]) # 字符数量
[1] 4
```

下面是另一个例子。

```
> nchar("International Business ")
[1] 22
```

## 11.11 替换：sub() 和 gsub()

`sub()` 函数是最常用的函数之一，其格式为 `sub(olddone,newOne,ourString)`，它将输入字符串 `ourString` 中名为 `oldOne` 的子字符串替换为名为 `newOne` 的新子字符串。

```
> x<-"I love reading"
> x
[1] "I love reading"
> sub("reading","jogging",x)
[1] "I love jogging"
```

下面是另一个例子。在这个例子中，我们特意有两个 a。

```
> # 只替换一次 'a' 为 '9'
> sub("a","9","aacd")
[1] "9acd"
```

根据上述结果，我们知道第一个‘a’被替换了。如果我们计划进行全局替换，即替换每个短语，我们使用 `gsub()` 函数。

```
> # 将所有 'a' 替换为 '9'
> gsub("a","9","aacd")
[1] "99cd"
```

## 11.12 逻辑“或”：[ ]

要将 a 或 b 替换为“9”，我们可以使用一对方括号 `[]` 来包含这两个字母。组合 `[ab]` 简单地表示字母 a 或 b。

```
> gsub("[ad] ","9","abcd")
[1] "9bc9"
```

对于四个字母：a、b、c 或 d，我们使用 `[a-d]`，如下所示。

```
> gsub("[a-d]","","abcd9")
[1] "9"
```

类似地，从 a、b、...、直到 z，使用符号 `[a-z]`。在以下代码中，我们移除所有字母。

```
> gsub("[a-z]", "","abcdz9")
[1] "9"
```

`as.integer()` 函数可用于将上述输出转换为整数，如下所示。

```
> y<-gsub("[a-z]", "","abcdz9")
> y
[1] "9"
> y2<-as.integer(y)
> y2
[1] 9
> y2+10
[1] 19
```

## 11.13 逻辑“与”：( )

对于 a 或 b，我们使用 `[ab]`。另一方面，对于 a 和 b，我们使用一对圆括号：`(ab)`。在以下代码中，只有 ad 会被替换为 9。

```
> gsub("(ad)", "9", "abcdad")
[1] "abcd9"
```

作为对比，我们有以下使用逻辑或 `[ad]` 而不是 `(ad)` 的代码。

```
> gsub("[ad]", "9", "abcdad")
[1] "9bc999"
```

## 11.14 逻辑“非”：^

对于逻辑“非”，在字符列表前使用脱字符 `^`。要将所有从 a 到 d 的字母替换为“9”，我们使用以下命令。

```
> gsub("[a-d]", "", "abcd9z")
[1] "9z"
```

对于相反的情况，即只保留从 a 到 d 的字母，我们使用逻辑“非”。

```
> gsub("[^a-d]", "", "abcd9z")
[1] "abcd"
```

保留所有字母等同于移除所有非字母字符。

```
> gsub("[^a-z]", "", "abcd9")
[1] "abcd"
```

## 11.15 替换所有数字

要移除所有非数值，我们使用以下 R 代码。命令 `[12]` 表示 1 或 2。同理，`[0-9]` 表示 0、1、2、...、直到 9。脱字符 `^` 是逻辑“非”。

```
> gsub("[0-9]", "", "abcd2349")    # 方法一
[1] "abcd"
> gsub("[^a-z]", "", "abcd2349")    # 方法二
[1] "abcd"
```

如果我们只有字母和数字，上述两行是等效的。然而，如果我们的字符串包含其他符号，例如 +，那么上述两行就不等效了。我们设计了一个与此问题相关的章末问题。

## 11.16 替换所有字母

要移除所有非数值，我们使用以下 R 代码。

```
> gsub("[a-zA-Z]", "", "abcd2349")    # 方法一
[1] "2349"
> gsub("[^0-9]", "", "abcd2349")    # 方法二
[1] "2349"
```

同样，上述行等效的隐含假设是我们的字符串只包含字母和数字，这在章末问题之一中有所涉及。

## 11.17 substr() 和 substring() 函数

假设我们有一个字符串并计划检索其子字符串。对于这些情况，我们可以使用 `substr()` 或 `substring()` 函数。`substr()` 函数的格式为 `substr(ourString, startingPoint, endingPoint)`。

```
> x<- "I love apples "
> substring(x,1,5)    # 从1开始，到5结束
[1] "I lov "
> substr(x,5,5)
[1] "v "
```

从特定位置到字符串末尾，我们忽略第 3 个参数。

```
> x<- "I love apples "
> substring(x,3,)
[1] "love apples "
```

R 函数 `date()` 将给出我们今天的日期和时间。输出是一个字符串变量。

```
> today<-date()
> today
[1] "Thu Aug 19 10:49:14 2021"
> typeof(today)
[1] "character"
```

要从变量 `today` 中获取年份 2021，我们使用以下代码。

```
> n<-nchar(today)
> n
[1] 24
> n-3
[1] 21
> year<-substr(today,(n-3),n)
> year
[1] "2021"
```

我们也可以使用 `paste()` 函数在前面添加一些文字。

```
> paste("Today is",today)
[1] "Today is Thu Aug 19 10:49:14 2021"
```

## 11.18 grep()：模式的存在性

`grep()` 函数的目标是告诉我们给定的模式是否存在。对于 `grep()` 函数，其格式为 `grep("pattern","our string")`。如果模式存在，函数返回值为 1，否则返回 0。

```
> grep("Inter","Machine")
integer(0)
> grep("Inter","International Business")
[1] 1
```

下面是一个例子：对于商学院来说，做研究是常规教师的三大任务之一。对于终身教职轨道和终身教职教师尤其如此。一个关键问题是如何衡量出版物的质量。为了回答这个问题，澳大利亚商学院院长委员会通过以下链接生成了一个优秀的列表。

https://abdc.edu.au/research/abdc-journal-list/

此外，还生成了一个相关的 R 数据集。可以使用以下 R 代码访问该数据集。

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path,"journals.RData")
>x<-get(load(url(infile)))
> dim(x)
[1] 2773    7
```

```
> colnames(x)
[1] "Title"            "Publisher"        "Field.of.Research"
[4] "Rating"           "ISSN"             "ISSN.Online"
[7] "Website"
```

总共有 2773 个期刊和 7 列。要查看前几行，我们应用 `head()` 函数，如下所示。

```
> head(x,3)
                          Title
1 40R: Quarterly Journal of Operations Research
2   A St A - Advances in Statistical Analysis
3          AACE International Transactions
  Publisher Field.of.Research Rating    ISSN
1 Springer International Publishing   1503      B 1619-4500
2 Springer International Publishing    104      C 1863-8171
3          AACE International   1503      B 1528-7106
  ISSN.Online                          Website
1  1614-2411 http://www.springerlink.com/
2  1863-818X http://www.springerlink.com/
3  1528-7106      http://www.aacei.org/
```

为了使我们的解释更清晰，我们生成另一个只有两列的变量。

```
> a<-data.frame(x$Title,x$Rating)
> colnames(a)<-c("TITLE","RATING")
> head(a)
```

为了使我们的展示更清晰，我们使用图片代替输出。

```
> head(a)
                                          TITLE RATING
1 40R: Quarterly Journal of Operations Research      B
2   A St A - Advances in Statistical Analysis      C
3          AACE International Transactions      B
4 Abacus: a journal of accounting, finance and business studies      A
5                          Academia Economic Papers      C
6                    Academy of Management Annals     A*
```

现在，我们可以使用 `grep()` 函数搜索数据集。

```
> b<-grep('FINANCE',toupper(a$TITLE))
> length(b)
[1] 121
```

我们找到了 121 个包含关键词 'finance' 的期刊。

```
> head(b)
[1]  4 19 22 65 74 75
> d<-a[grep('FINANCE',toupper(a$TITLE)),]
```

```
> dim(d)
[1] 121 2
> head(d)
TITLE
4 Abacus: a journal of accounting, finance and business studies
19 Accounting and Finance Research
22 Accounting Commerce and Finance: The Islamic Perspective Journal
65 Advances in Quantitative Analysis of Finance and Accounting
74 African Journal of Accounting, Auditing and Finance
75 African Journal of Accounting, Economics, Finance and Banking Research
RATING
4 A
19 C
22 C
65 B
74 C
75 C
```

在上面的代码中，变量 `b` 包含数据集中满足条件的数字。

## 11.19 重复指示符：.（点）、?、+ 和 *

下表显示了这些所谓重复指示符的含义。

表 11.1 重复指示符的定义

| 符号 | 描述 |
|---|---|
| .（点） | 任何字符重复 1 次 |
| ? | 在一个字符之后，重复 0 或 1 次 |
| + | 在一个字符之后，重复 1、2、...、任意次 |
| * | 在一个字符之后，重复 0、1、2、...、任意次 |
| {n} | 恰好重复 n 次 |

我们可以通过指定上述指示符之一来尝试不同的方法。如果我们想从一个固定短语中删除所有内容，我们使用 `"^(phrase).*"`，这意味着我们选定的短语之后的任何符号以及重复任意次数（包括零次）的符号。

```
> x<-"You have successfully logged off from Inside Loyola."
> gsub("(logged off).*", "", x)
[1] "You have successfully "
```

要替换点本身，我们必须使用一些特殊的方法。下面介绍了三种方法。

```
> gsub('\.', '-', "2020.12.31")  # 方法 I
[1] "2020-12-31"
> gsub('[.]', '-', "2020.12.31")  # 方法 II
[1] "2020-12-31"
> gsub('.', '-', "2020.12.31", fixed=TRUE) # 方法 III
[1] "2020-12-31"
```

对于最后一个例子，使用 `fixed = TRUE` 指示函数不使用正则表达式，而是直接搜索字符。假设我们有以下行。

```
> x<-"hahaha  hahahahaha"
```

我们的意图是将第二个 'hahahahaha' 替换为 9。我们注意到这个短语等同于 'ha' 重复 5 次。使用以下代码，我们可以替换第二个而不影响第一个。

```
> gsub("(ha){5}","9",x)
[1] "hahaha  9"
```

如果我们想用其他东西（比如空格）替换每一个标点符号怎么办？在处理来自社交媒体或评论的文本时，我们经常会在单词之间遇到很多点或其他标点符号，因为用户通常在句子结束后忘记使用空格，因此我们可以使用 `gsub("[[:punct:]]", " ", x)`。下面是一个例子。

```
> x<-"this is a test,;;+"
> gsub("[[:punct:]]", " ", x)
[1] "this is a test    "
```

## 11.20 移除前导/尾随空格

对于以下字符串，我们打算移除所有前导和尾随空格。

```
> x<-'   this is a try   '
> x
[1] "   this is a try   "
```

要移除一个前导空格，我们使用 `"^"`，其中 `"^"` 表示字符串的前缀。

```
> nchar(x)
[1] 19
> y<-gsub("^ ","",x)
> nchar(y)
[1] 18
```

要移除所有前导空格，我们使用 `"^ *"`，其中 `"*"` 表示一个或多个空格。注意星号前有一个空格。

```
> y2<-gsub("^ *","",x)
> nchar(y2)
[1] 16
> y2
[1] "this is a try   "
```

要移除所有尾随空格，我们使用以下代码，其中 `"$"` 表示字符串的末尾。

```
> gsub(" *$","",x)
[1] "   this is a try"
```

要移除所有空格，使用以下代码。顺便说一句，我们可能不喜欢这个结果。

```
> gsub("","",x)
[1] "thisisatry"
```

## 11.21 内置变量：letters 和 LETTERS

有两个保留或预定义的变量，称为 `letters`（包含 26 个小写字母）和 `LETTERS`（包含 26 个大写字母）。

```
> letters
[1] "a" "b" "c" "d" "e" "f" "g" "h" "i" "j"
[11] "k" "l" "m" "n" "o" "p" "q" "r" "s" "t"
[21] "u" "v" "w" "x" "y" "z"
> LETTERS
[1] "A" "B" "C" "D" "E" "F" "G" "H" "I" "J"
[11] "K" "L" "M" "N" "O" "P" "Q" "R" "S" "T"
[21] "U" "V" "W" "X" "Y" "Z"
```

要打印所有 26 个字母，我们可以发出以下命令。

```
> for(letter in letters) print(letter)
[1] "a"
[1] "b"
...
[1] "z"
```

或者，我们可以使用 `cat()` 函数代替 `print()` 函数。

```
> for(letter in letters) cat(letter)
```

输出如下所示。

```
abcdefghijklmnopqrstuvwxyz>
```

要打印特定的字母，我们可以使用 `if()` 函数，如下所示。

```
for(letter in letters) {
    if(letter=="z")
        print(letter)
}
[1] "z"
```

请注意，名为 `state.name` 的数据集（变量）是一个预定义的字符串向量。

```
> typeof(state.name)
[1] "character"
> length(state.name)
[1] 50
> head(state.name,20)
[1] "Alabama"    "Alaska"     "Arizona"    "Arkansas"  
[5] "California" "Colorado"   "Connecticut" "Delaware" 
[9] "Florida"    "Georgia"    "Hawaii"     "Idaho"     
[13] "Illinois"   "Indiana"    "Iowa"       "Kansas"    
[17] "Kentucky"   "Louisiana"  "Maine"      "Maryland"
```

## 11.22 转储 SEC 季度索引文件

在第 7 章：使用 R 的循环和条件中，我们展示了如何转储从 1993 年到 2020 年的所有 SEC 季度索引 zip 文件。使用以下 R 代码，我们可以下载 2021 年第一季度的季度索引文件。

```
>temp1<-"https://www.sec.gov/Archives/edgar/"
>temp2<-"full-index/2021/QTR1/"
>infile=paste0(temp1,temp2,"company.zip")
>outfile= paste("index2021Q1.zip")
>download.file(infile,outfile)
```

我们可以轻松地定义两个名为 `y` 和 `q` 的变量，如下所示。

## 11.23 字符串匹配

首先，我们从 http://datayyy.com/data_R/retD50.RData 下载一个名为 retD50.rdata 的 R 数据集。在下面的代码中，我们选择名称等于 'IBM' 的股票。我们使用双等号 (==) 表示相等条件。

```r
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"retD50.RData")
> a<-load(url(infile))
> a
 [1] "EDM1"    "retD50"  "sp500"
```

从上面的输出中，我们知道 retD50.RData 中包含三个数据集：EDM1、retD50 和 sp500。可以使用 head() 函数来查看前几个观测值。

```r
> head(retD50)
    ticker       date        ret
1883624    IBM 1962-01-02 -99.000000
1883625    IBM 1962-01-03  0.007663
1883626    IBM 1962-01-04 -0.011407
1883627    IBM 1962-01-05 -0.019231
1883628    IBM 1962-01-08 -0.019608
1883629    IBM 1962-01-09  0.012000
```

使用以下代码，我们可以找出收益数据集中包含多少个唯一的股票代码。

```r
> tickers<-unique(retD50$ticker)
> length(tickers)
[1] 50
> tail(tickers)
[1] C CA CAGC CAT CB CBB
760 Levels: ^AORD ^ATX ^BFX ^BSESN ^BVSP ... ZUMZ
```

要获取特定股票代码的数据，我们可以使用以下命令。

```r
> a<-subset(retD50,retD50$ticker=="CA")
> head(a)
  ticker       date       ret
229799    CA 1984-09-07 -99.000000
229800    CA 1984-09-10  -0.017241
229801    CA 1984-09-11   0.017544
229802    CA 1984-09-12  -0.034483
229803    CA 1984-09-13   0.035714
229804    CA 1984-09-14   0.017241
```

## 11.24 通过 abbreviate() 使用短名称

有时，我们想用一个短名称来代替一个长名称。在这种情况下，我们可以使用名为 abbreviate() 的函数。

```r
> a<-state.name
> head(a)
[1] "Alabama"   "Alaska"    "Arizona"  
[4] "Arkansas"  "California" "Colorado"
```

如果我们查看 3 个字母的缩写，我们有以下代码。

```r
> b<-abbreviate(state.name,3)
> head(b)
Alabama  Alaska  Arizona Arkansas California Colorado 
 "Alb"   "Als"   "Arz"    "Ark"     "Clf"     "Clr"
```

## 11.25 资产负债表示例

首先，我们检索一个名为 bs2009q1 的 R 数据集（2019 年第一季度的资产负债表）。

```r
> path<-"http://datayyy.com/sec/y2019/"
> infile<-paste0(path,"bs2019q1.RData")
> x<-get(load(url(infile)))
> dim(x)
[1] 177834      10
```

该数据集总共有超过 177,000 个观测值和 10 个变量。

```r
> head(x)
  TICKER CIK    DDATE    PERIOD
1 AIR 1750 20190228 20190228
2 AIR 1750 20180531 20190228
3 AIR 1750 20180531 20190228
4 AIR 1750 20180531 20190228
5 AIR 1750 20190228 20190228
6 AIR 1750 20190228 20190228
                                                                 TAG
1                                                        AssetsCurrent
2                              EquipmentOnOrAvailableForShortTermLease
3                                  ContractWithCustomerAssetNetCurrent
4                              CashAndCashEquivalentsAtCarryingValue
5 AssetsOfDisposalGroupIncludingDiscontinuedOperation
6 AssetsNoncurrentExcludingPropertyPlantAndEquipment
  PLABEL VALUE REPORT LINE NAME
1 Total current assets 993400000.0000 2 11 AAR CORP
2 Rotable assets and equipment on or available for short-term lease 872000000.0000 2 8 AAR CORP
3 Contract assets 496000000.0000 2 6 AAR CORP
4 Cash and cash equivalents 311000000.0000 2 3 AAR CORP
5 Assets of discontinued operations 282000000.0000 2 9 AAR CORP
6 Total other assets 4187000000.0000 2 18 AAR CORP
```

第一列是股票代码，代表一家公司。CIK 是美国证券交易委员会（SEC）用于识别申报公司的中央索引密钥。TAG 是我们将要搜索的变量，例如总资产和总负债。对于这个数据集，我们有两个章末练习。

## 11.26 重命名所有文件的名称

首先，我们生成 100 个文本文件，然后使用 gsub() 和 file.rename() 函数重命名它们。

```r
x<-1:10
for(i in 1:100){
  outfile<-paste0('fun',i,'.txt')
  write(x,outfile)
}
> a<-dir(pattern="^fun")
> head(a)
[1] "fun1.txt"   "fun10.txt"  "fun100.txt"
[4] "fun11.txt"  "fun12.txt"  "fun13.txt"
```

接下来，我们使用 gsub() 函数将 fun 替换为 c12_，如下所示。

```r
> b<-gsub("fun","c12_",a)
> head(b)
[1] "c12_1.txt"  "c12_10.txt" "c12_100.txt"
[4] "c12_11.txt" "c12_12.txt" "c12_13.txt"
> file.rename(a,b)
```

## 11.27 获取所有 zip 文件的名称

在前面的章节中，我们展示了如何从 French 教授的数据库下载 zip 文件。例如，对于月度 Fama-French 三因子时间序列，我们可以先访问以下网页：http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html。然后，我们搜索关键词 'factor'。下面第一行是关于月度 Fama-French 三因子时间序列的。

Fama/French 3 Factors TXT CSV Details
Fama/French 3 Factors [Weekly] TXT CSV Details
Fama/French 3 Factors [Daily] TXT CSV Details

点击第一行的 TXT 图标后，将下载一个名为 *F-F_Research_Data_Factors_TXT.zip* 的 zip 文件。或者，可以使用以下 R 代码下载此 zip 文件。

```r
temp1<-"http://mba.tuck.dartmouth.edu/pages/"
temp2<-"faculty/ken.french/ftp/"
file<-"F-F_Research_Data_Factors_TXT.zip"
infile<-paste0(temp1,temp2,file)
download.file(infile,file)
```

要找出真实的链接，前两行至关重要。我们可以先访问该网页，右键单击并选择“查看页面源代码”。之后，我们通过试错法找出合适的路径。现在的问题是如何生成一个包含所有 zip 文件的数据集。下面是一个通用步骤。

- 步骤 1：使用 readLines() 函数检索网站
- 步骤 2：使用 grep() 函数保留包含关键词 “.zip” 的行
- 步骤 3：使用 gsub() 函数删除名称前不必要的内容
- 步骤 4：使用 gsub() 函数删除 .zip 后不必要的内容
- 步骤 5：将我们的最终数据集保存到外部文件

首先，让我们使用 readLines() 函数检索网页。

```r
> t1<-"http://mba.tuck.dartmouth.edu/pages/"
> t2<-"faculty/ken.french/data_library.html"
> infile<-paste0(t1,t2)
> x<-readLines(infile)
```

下面显示了几行。为了便于展示，只显示了输出的左侧部分。

324 第 11 章

```r
> head(x)
[1] "<html>"
[2] "\thead"
[3] "\t\t<title>Kenneth R. French - Data Library</title>"
[4] "\t\t<meta name="keywords" content="Fama/French, Benchmark, Factors, Portfolios, Returns,"
[5] "\t\t<meta name="description" content="The Data Library contains current benchmark returns"
[6] "\t\t<!"
```

接下来，我们选择包含关键词 “.zip” 的行。

```r
> a<-grep(".zip",x)
> head(a)
[1] 548 549 553 554 558 559
> length(a)
[1] 622
> b<-x[grep(".zip",x)]
```

总共有 622 个潜在的 zip 数据集。这里，我们需要展示 b 的几行，以查看 zip 文件名前后的内容。首先，让我们看看 zip 文件之前的部分，如下所示。

```r
> head(b)
[1] "F-F_Research_Data_Factors_TXT.zip"
[2] "F-F_Research_Data_Factors_CSV.zip"
[3] "F-F_Research_Data_Factors_weekly_TXT.zip"
[4] "F-F_Research_Data_Factors_weekly_CSV.zip"
[5] "F-F_Research_Data_Factors_daily_TXT.zip"
[6] "F-F_Research_Data_Factors_daily_CSV.zip"
```

## 11.28 首字母大写

本节是可选的。通过关键词搜索时，我们可以将关键词和文本设为小写或大写。完成后，有时我们需要将首字母大写。例如，我们有名字 Emily，如下所示。

```r
> #install.packages("stringi")
> library(stringi)
> word<-"Emily"
> word2<-tolower(word)
> word2
[1] "emily"
> stri_trans_totitle(word2)
[1] "Emily"
> word3<-toupper(word)
> word3
[1] "EMILY"
> stri_trans_totitle(word3)
[1] "Emily"
```

但是，请记住，此函数会将句子中每个单词的首字母大写。

```r
> a
[1] "this is a great book"
> stri_trans_totitle(a)
[1] "This Is A Great Book"
```

## 11.29 奇怪的字符

本节是可选的。通常，我们的输入文件可能包含许多奇怪的字符，或非 ASCII 字符。ASCII 代表美国信息交换标准代码。它是一种用于电子通信的字符编码标准。首先，让我们打印所有 ASCII 字符。

## 11.30 总结

本章我们讨论了许多与字符串操作相关的函数，例如使用 `paste()` 和 `paste0()` 函数合并两个字符串，以及使用 `sub()` 和 `gsub()` 函数替换不同的短语。其他函数包括 `length()`、`nchar()`、`grep()`、`abbreviate()` 以及一些内置变量，如 `letters` 和 `LETTERS`。

在下一章，*第12章：R包简介*，我们将首先解释为什么与R包相关的知识非常重要。然后，我们将展示如何安装一个包、查找所有可用R包的列表、如何找到特定包的手册。之后，我们将解释任务视图的含义，以及如何仅用三行R代码安装与特定任务视图相关的数百个包。

## 参考文献

- R中的ASCII表，https://www.r-bloggers.com/2011/03/ascii-code-table-in-r/
- Keloharju, Matti, 2007, What's New in Finance? https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1053261
- Sanchez, Gaston, 2020, Handling Strings with R, Sanchez, Gaston, zipped code, 2020, https://github.com/gastonstat/r4strings
- Sanchez, Gaston, 主页，https://www.gastonsanchez.com/
- R编程中十大字符串操作函数，https://techvidvan.com/tutorials/r-string-manipulation/

# 附录A：对于第6周，请执行以下R代码

```r
source("http://datayyy.com/rpy/week6.txt")
```

```
*------------------------------------------------------------*
* Programming for Data Analytics      2022 by Yan            *
*------------------------------------------------------------*
* .c1  R basics                                              *
* .c2  Simple R functions                                    *
* .c3  Open data                                             *
* .c4  Data input                                            *
* .c5  Simple data manipulation                              *
* .c6  Data output                                           *
* .c7  Loops,if else, logic or, and                          *
* .c8  Plot, graph and moving GIF                            *
* .c9  Date var, data.frame and list                         *
* .c10 Matrix manipulation [optional]                        *
* .c11 String manipulation                                   *
*------------------------------------------------------------*
* >.c12    # go to chapter 12                                *
* >.uu     # go to the utility menu                          *
* >.rpy    # back to this menu                               *
*------------------------------------------------------------*
```

# 附录B：输入 .c11 后，我们将看到以下菜单

```r
> .c11
function(i){
" i  第11章：简单的字符串操作
-  -----------------------------------------------
1  将字符串赋值给变量
2  paste() 和 paste0() 函数
3  toString(),nchar(),toupper() 和 tolower()
4  is.character(), typeof()
5  letters 和 LETTERS
6  grep()
7  sub(), gsub()
8  去除前导和尾随空格
9  substr(),substring, strtrim()
10 as.character()
11 apropos('str')
12 apropos('char')
13 strsplit()
14 正则表达式
15 R包 'stringr'：用于常见字符串操作
16 R包 'stringr' 函数
17 R包 'stringi'
18 R包 'stringi' 函数
19 YouTube
20 链接

示例 #1:>.c11    # 查看列表
示例 #2:>.c11(1) # 查看第一个解释
```

## 练习

11.1  'character' 是什么意思？x="12" 是一个字符变量吗？
11.2  我们如何将整数转换为字符？
11.3  使用一对双引号和一对单引号定义字符变量有什么区别吗？
11.4  字符变量有哪些用途？
11.5  我们如何生成一组从 'year1940' 到 'year2020' 的字符串值？
11.6  对于一个字符串向量，length() 和 nchar() 函数有什么区别？
11.7  为什么以下结果给出了错误的答案？
```r
> is.character("1")
[1] TRUE
```
11.8 解释以下结果。
```r
> sub("g?", "%", "abcdefggggg")
[1] "%abcdefggggg"
```
11.9 nchar() 和 length() 函数有什么区别？
```r
>x<-'this is a try'
```
11.10 当我们从 http://marketWatch.com 下载财务报表时，我们看到以下值：32B 和 19.3M。我们如何将它们转换为数值，例如 32*10^9 和 19.3*10^6？

11.11 以下3行R代码下载了IBM几年的损益表。
```r
> path<-'http://datayyy.com/data_R/'
> infile<-paste0(path,'ibmIncome.RData')
> load(url(infile))
```
数据集的前几行观察值如下所示。
```r
> head(.x)
```

| Breakdown | TTM | 12/31/2019 | 12/31/2018 | 12/31/2017 | 12/31/2016 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Total Revenue | 17096 | 14874 | 49868 | 39508 | 30691 |
| Operating Expense | 120082 | 156812 | 196023 | 190910 | 129903 |
| Operating Income | -102986 | -141938 | -146155 | -151402 | -99212 |
| Net Non Operating Interest Income Expense | 1527 | 4740 | 5792 | 2978 | 2467 |
| Other Income Expense | -4 | -4 | -84 | -94 | - |
| Pretax Income | -101463 | -137202 | -140447 | -148518 | -96745 |

所有名称如下所示，使用第一列。
```r
> .x$Breakdown
[1] "Total Revenue" "Operating Expense"
[3] "Operating Income" "Net Non Operating Interest Income Expense"
[5] "Other Income Expense" "Pretax Income"
[7] "Tax Provision" "Net Income Common Stockholders"
[9] "Diluted NI Available to Com Stockholders" "Basic EPS"
[11] "Basic Average Shares" "Diluted Average Shares"
[13] "Total Operating Income as Reported" "Total Expenses"
[15] "Net Income from Continuing & Discontinued Operation" "Net Income"
[17] "Interest Income" "Interest Expense"
[19] "Net Interest Income" "EBITDA"
[21] "Reconciled Depreciation" "EBITDA"
[23] "Net Income from Continuing Operation Net Minority Interest" "Total Unusual Items Excluding Goodwill"
[25] "Normalized EBITDA" "Total Unusual Items"
[27] "Tax Rate for Calc" "Tax Effect of Unusual Items"
[29]
```

编写一个R函数来提取任何数据项，例如 'Total Revenue'。

11.12 解释以下两行代码的区别，即使它们对于这个特定字符串给出了相同的输出。
```r
> myString<-"abcd2349"
> gsub("[^0-9]", "", myString)
> gsub("[a-zA-Z]", "", myString)
```
11.13 从本章中，我们学习了如何下载文件 company.zip，这是一个按公司名称排序的SEC季度索引文件。对于2020年第一季度，我们可以手动下载它，地址为 https://www.sec.gov/Archives/edgar/full-

## 使用R进行字符串操作

index/2020/QTR1/company.zip。或者，我们可以应用以下R代码。

```
>t1<-"https://www.sec.gov/Archives/edgar/"
>t2<-"full-index/2020/QTR1/"
> inFile=paste0(t1,t2,"company.zip")
> outFile= paste("c://temp/index2020Q1.zip")
> download.file(inFile,outFile)
```

编写一个双重循环来下载多年的索引文件。

11.14 2010年人口普查的网站位于 https://www2.census.gov/census_2010/04-Summary_File_1/。其顶部部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_361_0.png)

点击阿拉巴马州后，我们将看到以下图像。

![](img/0652452c78b72830466692f6bfd32d0d_361_1.png)

最后一个zip文件是我们感兴趣的数据文件。编写一个R程序来下载所有51个zip文件，包括50个州和华盛顿特区。

11.15 通过链接 https://www.sec.gov/dera/data/financial-statement-data-sets.html，我们可以访问SEC财务报表数据集。

数据下载

| 文件 | 格式 | 大小 |
|---|---|---|
| 2020 Q3 | ZIP | 39.18 MB |
| 2020 Q2 | ZIP | 38.99 MB |

编写一个R程序来下载所有zip文件。起始年份是2009年。

11.16 [由于这是一个具有挑战性的任务，学生可以跳过它]。通过French教授的数据库 https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html，研究人员和专业人士可以手动下载他们需要的zip文件。例如，我们可以下载Fama-French三因子时间序列，如下所示。

- Fama/French 3 Factors TXT CSV 详情
- Fama/French 3 Factors [每周] TXT CSV 详情
- Fama/French 3 Factors [每日] TXT CSV 详情

第一个任务：编写一个R程序来下载此网页上的所有zip文件。一个示例如下。
http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/F-F_Research_Data_Factors_TXT.zip
你可以使用列表文件 http://datayyy.com/data_R/
http://datayyy.com/data_R/ffListZipFiles.RData
下一个任务很困难：生成名为 ffListZipFiles.RData 的R数据集。

11.17 编写一个R程序来处理一个给定的资产负债表数据集，名为 bs2012q1。以下程序用于检索该数据集。

```
> path<-'http://datayyy.com/sec/'
> infile<-paste0(path,'y2012/bs2012q1.RData')
> load(url(infile))
> dim(.x)
[1] 100734      10
```

前几行如下所示。

```
> head(.x,3)
  TICKER CIK    ODATE   PERIOD TAG
1 AIR 1750 20120229 20120229 AccumulatedOtherComprehensiveIncomeLossNetOfTax
2 AIR 1750 20120229 20120229 AssetsCurrent
3 AIR 1750 20120229 20120229 AccumulatedDepreciationDepletionAndAmortizationPropertyPlantAndEquipment
  LABEL VALUE REPORT LINE NAME
1 Accumulated other comprehensive loss -17436000.0000 2 41 AAR CORP
2 Total current assets 1065389000.0000 2 11 AAR CORP
3 Property, plant and equipment, accumulated depreciation (in dollars) 284385000.0000 3 2 AAR CORP
```

总的来说，这个数据集有5,351个唯一的股票代码和5,387个唯一的CIK（SEC用于公司ID的中央索引键），如下所示。

```
> length(unique(.x$TICKER))
[1] 5351
> length(unique(.x$CIK))
[1] 5387
```

11.18 编写一个R程序来生成一个R数据集，用于ABDC（澳大利亚商学院院长委员会）编制的期刊列表。来源在 https://abdc.edu.au/research/abdc-journal-list/。

11.19 你可以使用你自己的数据集（由前面的练习生成），通过以下代码来检索它。

```
> path<-'http://datayyy.com/data_R/'
> infile<-paste0(path,'journals.RData')
> x<-get(load(url(infile)))
```

> head(x)

| | 标题 | 出版商 |
|---|---|---|
| 1 | 4OR: Quarterly Journal of Operations Research | Springer International Publishing |
| 2 | A St A - Advances in Statistical Analysis | Springer International Publishing |
| 3 | AACE International Transactions | AACE International |
| 4 | Abacus: a journal of accounting, finance and business studies | John Wiley & Sons, Inc. |
| 5 | Academia Economic Papers | American Economic Association |
| 6 | Academy of Management Annals | Taylor & Francis Online |

| 研究领域 | 评级 | ISSN | ISSN在线 |
|---|---|---|---|
| 1 | 1503 | B | 1619-4500 | 1619-4500 |
| 2 | 104 | C | 1863-8171 | 1863-817X |
| 3 | 1503 | B | 1528-7106 | 1528-7106 |
| 4 | 1501 | A | 0001-3072 | 1467-6281 |
| 5 | 1402 | C | 1018-161X | |
| 6 | 1503 | A* | 1941-6520 | 1941-6067 |

| | 网站 |
|---|---|
| 1 | http://www.springerlink.com/ |
| 2 | http://www.springerlink.com/ |
| 3 | http://www.aacei.org/ |
| 4 | http://onlinelibrary.wiley.com/journal/10.1111/(ISSN)1467-6281 |
| 5 | http://www.sinica.edu.tw/econ/english/publication/aep.htm |
| 6 | http://www.tandfonline.com/loi/rama20#.V4guB1wfwc8 |

编写一个R程序来搜索数据集：1) 根据给定的关键词，2) 根据给定的短语（例如，两个关键词），以及 3) 根据排名（评级）。

11.20 编写一个R程序来计算所有公司的以下比率。

- a) 资产负债率：总负债除以总资产
- b) 流动比率：流动资产除以流动负债
- c) 速动比率：流动资产（不包括存货）除以流动负债
- d) 现金比率：现金除以流动负债

```
>path<-"http://datayyy.com/sec/y2019/"
>infile<-paste0(path,"bs2019q1.RData")
>load(url(infile))
```

> head(.x,3)

| TICKER | CIK | ODATE | PERIOD | TAG |
|---|---|---|---|---|
| 1 | AIR | 1750 | 20190228 | 20190228 | AssetsCurrent |
| 2 | AIR | 1750 | 20180531 | 20190228 | EquipmentOnOrAvailableForShortTermLease |
| 3 | AIR | 1750 | 20180531 | 20190228 | ContractWithCustomerAssetNetCurrent |

| | PLABEL | VALUE | REPORT | LINE | NAME |
|---|---|---|---|---|---|
| 1 | Total current assets | 993400000.0000 | 2 | 11 | AAR CORP |
| 2 | Rotable assets and equipment on or available for short-term lease | 87200000.0000 | 2 | 8 | AAR CORP |
| 3 | Contract assets | 49600000.0000 | 2 | 6 | AAR CORP |

11.21 当加载本地R数据集（扩展名为RData）时，我们使用load()函数。然而，对于远程R数据集，我们同时使用load()和url()函数（见下面的示例）。

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path,"titanic.RData")
>load(url(infile))
> head(.x)
```

| | CLASS | AGE | GENDER | SURVIVED |
|---|---|---|---|---|
| 1 | First | Adult | Male | Yes |
| 2 | First | Adult | Male | Yes |
| 3 | First | Adult | Male | Yes |
| 4 | First | Adult | Male | Yes |
| 5 | First | Adult | Male | Yes |
| 6 | First | Adult | Male | Yes |

```
path<-"https://www.sec.gov/Archives/edgar/full-index/"
> y<-2021
> q<-1
> inFile=paste0(path,y,"/QTR",q,"/company.zip")
path<-"https://www.sec.gov/Archives/edgar/full-index/"
```

编写一个R函数来处理这两种情况。

11.22 调试以下代码。

```
path<-"https://www.sec.gov/Archives/edgar/full-index/"
y<-2021
q<-1
inFile=paste0(path,y,"/QTR",q,"/company.zip")
outFile= paste("index",y,"Q",q,".zip")
download.file(inFile,outFile,mode ="wb",method = "libcurl")
```

11.23 在 https://www.treasurydirect.gov/govt/reports/pd/histdebt/histdebt_histo1.htm，我们可以收集1790年至1849年的美国国债，如下所示（仅顶部部分）。

**历史未偿债务 - 年度 1790 - 1849**

美国政府的第一个财政年度始于1789年1月1日。国会于1842年将财政年度的开始从1月1日改为7月1日，最终于1977年从7月10日改为10月1日，并沿用至今。

要查找更多历史信息，请访问公共债务历史信息档案。

| 日期 | 美元金额 |
|---|---|
| 07/01/1849 | 63,061,858.69 |
| 07/01/1848 | 47,044,862.23 |

编写一个R程序来生成一个R数据集，包含DATE和NATIONAL_DEBT两列。

11.24 基于上述问题（程序），编写一个从1到5的循环，以收集1790年至2020年的美国国债。相关的五个链接是：
https://www.treasurydirect.gov/govt/reports/pd/histdebt/histdebt_histo1.htm,
https://www.treasurydirect.gov/govt/reports/pd/histdebt/histdebt_histo2.htm
https://www.treasurydirect.gov/govt/reports/pd/histdebt/histdebt_histo3.htm,
https://www.treasurydirect.gov/govt/reports/pd/histdebt/histdebt_histo4.htm
https://www.treasurydirect.gov/govt/reports/pd/histdebt/histdebt_histo5.htm,
[提示：仔细检查每个链接]

11.25 在 https://www.angio.net/pi/digits/pi1000000.txt，编写一个R程序来下载π的前100万位数字，并生成一个相关的R数据集。然后编写一个函数来搜索一个数字的位置。值741776（对应于7/4/1776）的位置是什么？

11.26 Keloharju (2007) 展示了如何利用300篇文章对各类金融期刊进行排名（见表1：被引用最多的300篇金融文章）。以下列出了排名前10的期刊。

| 排名 | 引用次数 | 年均引用 | 作者 | 标题 | 月份-年份 | 期刊 |
|---|---|---|---|---|---|---|
| 1 | 1082 | 161.1 | S Bekaert, CR Harvey, CT Lundblad | 金融自由化是否刺激增长？ | 7-2005 | JFE |
| 2 | 1094 | 161.1 | R La Porta, F Lopez-De-Silanes, A Shleifer, RW Vishny | 投资者保护与公司治理 | 10/11-2000 | JFE |
| 3 | 238 | 158.7 | R La Porta, F Lopez-De-Silanes, A Shleifer | 证券法中哪些有效？ | 2-2006 | JF |
| 4 | 780 | 151.0 | R La Porta, F Lopez-de-Silanes, A Shleifer, RW Vishny | 投资者保护与公司估值 | 6-2002 | JF |
| 5 | 628 | 140.8 | S Djankov, R La Porta, F Lopez-de-Silanes, A Shleifer | 法院：Lex Mundi项目 | 3-2003 | QJE |
| 6 | 453 | 135.9 | A Dyck, L Zingales | 控制权的私人收益：国际比较 | 4-2004 | JF |
| 7 | 328 | 134.9 | R Portes, H Rey | 跨境股权流动的决定因素 | 3-2005 | JE |
| 8 | 892 | 134.6 | WL Megginson, JM Netter | 从国有到市场：私有化实证研究综述 | 6-2001 | JEL |
| 9 | 127 | 133.7 | E Fama, M French | 检验权衡理论与啄食顺序理论的预测 | 5-2005 | FE |
| 10 | 774 | 114.0 | S Claessens, S Djankov, LHP Lang | 东亚公司所有权与控制权的分离 | 10/11-2000 | JFE |

使用复制粘贴方法复制该表格。然后，编写一个R程序来生成一个R数据集。表格来源：Keloharju, Matti, 2007, What's New in Finance? https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1053261 或 http://datayyy.com/doc_pdf/top300.pdf

## 第12章

## R包简介

### 引言

R包是一组由专家、专业团队甚至普通用户编写的R程序或函数，旨在服务于特定目的。使用R包的主要优势在于，用户（尤其是新手）可以快速访问许多有用的R函数和程序。因此，与R包相关的知识可以加速我们完成各种项目的进程；这对于我们在许多领域的成功至关重要。本章将涵盖以下主题：

- 如何找到所有R包的列表
- 安装R包的三种方式
- 已加载的R包与预安装的R包
- 检查某个R包是否可用
- 查找特定R包的手册
- 查找与特定R包相关的帮助信息
- 查找所有已加载的R包
- 任务视图的概念
- 金融、机器学习和经济学的任务视图
- 如何安装任务视图中的所有R包
- 一个包含所有R包的可搜索R数据集
- R包之间的依赖关系
- 示例：qrcode、edgar、foptions、BenfordAnalysis和rattle

### 12.1 项目的良好起点

基于我们多年将R应用于金融教学的经验，我们将学习R分为两个不同的阶段：学习基本技术，以及使用与R包相关的知识。前者包括迄今为止讨论的所有内容，例如如何为变量赋值、如何编写函数以及如何合并不同的数据集。在学习了这些基本概念和技能之后，我们转向R包。R包是围绕某个主题组织的一组R程序（或函数）。截至2022年6月4日，已有18,637个R包可用；这确实是一个金矿。要开始一个新的研究项目，我们有一个高效的策略，如下表所示。

表12.1 启动和完成新项目的流程

| 步骤 | 任务 | 网站/链接 |
| :--- | :--- | :--- |
| 1 | 文献综述：阅读论文，调查专业人士以找到潜在主题 | 互联网搜索 |
| 2 | 工具：确定哪种语言（如R、Python或其他）可用作我们的计算工具 | http://r-project.org |
| 3 | 从R平台和Github搜索优秀的R包、任务视图和有用的程序 | http://r-project.org http://github.org |
| 4 | 下载并测试几个相关的R包 | |
| 5 | 修改和扩展现有程序以服务于我们的特定目的 | |
| 6 | 如有必要，返回步骤3 | |
| 7 | 经过几轮后，总结我们的项目 | |

### 12.2 一些简单的例子

假设我们想为给定的网站生成一个二维码。假设一个名为‘qrcode’的R包已预安装。本章稍后将解释如何安装包。我们可以使用以下两行代码生成一个二维码。

```
>library(qrcode)
>qrcode_gen("https://www.r-project.org/")
```

第一行加载名为qrcode的R包，第二行命令生成以下二维码。

![](img/0652452c78b72830466692f6bfd32d0d_367_0.png)

我们的第二个例子与显示图像有关。

```
>library(png)
>path<-"http://datayyy.com/images/"
>infile<-paste0(path,"fun.png")
>td = tempdir()    # 一个临时目录
>tf = tempfile(tmpdir=td,fileext=".png")
                    # 一个占位文件
>download.file(name,tf, quiet=TRUE,mode='wb')
>graphics.off()
>img <- readPNG(tf)
>grid::grid.raster(img)
```

相关图像将显示在我们的屏幕上。

![](img/0652452c78b72830466692f6bfd32d0d_368_0.png)

第三个例子是关于著名的Black-Scholes期权模型。著名的公式如下。

$$\begin{cases} d_1 = \frac{\ln(\frac{s}{x})+(r+0.5\sigma^2)T}{\sigma\sqrt{T}} \\ d_2 = d_1 - \sigma\sqrt{T} \\ c = sN(d_1) - xe^{-RfT}N(d_2) \end{cases}$$ (1)

无需费力编写函数，我们可以加载一个名为fOptions的R包并调用其内置函数。

```
>library(fOptions)
>GBSOption(TypeFlag="c",S=60,X=65,Time=1/4,r=0.08,b=0,sigma=0.20)
```

为节省篇幅，我们省略了输出。最后一个例子是关于名为“animation”的R包。下面的例子展示了如何找到多项式的根。

```
>library(animation)    # 加载包
>f<-function(x) 5*x^3-7*x^2-40*x+100  # 一个函数
>x<-seq(-6,6,0.25)
>y<-f(x)
>plot(x,y,type='l')
>abline(h = 0, col = "gray60")
```

图形如下左图所示。从中我们可以看到，解（根）在-4和-2之间，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_369_0.png)

要找到解，我们可以使用所谓的牛顿-拉弗森方法。以下代码动画展示了其背后的逻辑。

```
>library(animation)
>f<-function(x) 5*x^3-7*x^2-40*x+100
>newton.method(f, 7.15,c(-6.2, 7.1))
```

结果如下所示。这是一个动态图像。

![](img/0652452c78b72830466692f6bfd32d0d_369_1.png)

### 12.3 学习R包的五个目标

下表列出了学习R包的五项任务。

表12.1：学习R包的五项任务

| 任务 | 解释 |
|---|---|
| 1 | 我们从哪里可以找到可用R包的列表？ |
| 2 | 我们如何安装一个R包？ |
| 3 | 我们如何加载一个预安装的R包？ |
| 4 | 我们如何列出已加载R包中嵌入的所有函数？ |
| 5 | 我们如何找到与已加载R包中某个特定函数相关的信息？ |

### 12.4 查找所有R包的列表

要找到所有可用包的列表，我们访问 http://r-project.org，点击左侧的‘CRAN’，并选择一个靠近您的镜像位置。然后点击“Packages”。我们会看到两个列表，如下所示。

```
Available Packages
Currently, the CRAN package repository features 18630 available packages.

Table of available packages, sorted by date of publication

Table of available packages, sorted by name
```

顾名思义，第一个列表按包更新或生成的日期排序，第二个列表按名称排序。要找到有用的包，两个列表都可以。第一个列表的前几项如下所示。

```
Date        Package          Title
2022-06-01  aplot             Decorate a 'ggplot' with Associated Information
2022-06-01  backbone          Extracts the Backbone from Graphs
2022-06-01  bgmm              Bayesian Model Selection Approach, Parsimonious Gaussian Mixture Models
2022-06-01  campsis           Generic PK/PD Simulation Platform CAMPSIS
2022-06-01  CERFIT            Causal Effect Random Forest of Interaction Trees
2022-06-01  cohortBuilder     Data Source Agnostic Filtering Tools
2022-06-01  CPC               Implementation of Cluster-Polarization Coefficient
2022-06-01  curephEM          NPMLE for Logistic-Cox Cure-Rate Model
```

根据日期，这张图片显然是在2021年8月19日创建的。本章稍后我们将讨论一个包含所有R包名称的可搜索R数据集。基于这个R数据集，我们已经生成了两个函数来搜索它。这使得我们寻找有用R包的工作更加高效。

## 12.5 安装包的三种方法

方法一：可以使用 `install.packages()` 函数。例如，金融专业的学生可能想安装一个名为“quantmod”的R包，即量化金融建模包。

```
> install.packages("quantmod")
Installing package into ‘C:/Users/pyan/Documents/R/win-library/4.1’
(as ‘lib’ is unspecified)
trying URL ‘https://cran.microsoft.com/bin/windows/contrib/4.1/quantmod_0.4.20.zip’
Content type ‘application/zip’ length 1037215 bytes (1012 KB)
downloaded 1012 KB

package ‘quantmod’ successfully unpacked and MD5 sums checked
The downloaded binary packages are in
	C:\Users\pyan\AppData\Local\Temp\RtmpYZ22QE\downloaded_packages
```

选择一个位置（上图中的“CRAN镜像”）后，R包将被安装。上半部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_371_0.png)

顺便提一下，如果我们同时安装多个包，只需选择一次位置即可。

方法二：第二种方法涉及使用菜单栏。
步骤1：点击菜单栏上的“Packages”
步骤2：选择一个镜像位置
步骤3：点击所需的包进行安装

方法三：第三种方法基于本地保存的zip文件。显然，我们需要先下载一个zip文件。下面，如果我们计划从本地保存的zip文件安装“quantmod”包，给出了几个步骤。

步骤1：访问 http://www.r-project.org/。
步骤2：选择一个镜像服务器。
步骤3：点击左侧的“packages”。
步骤4：使用ctrl-f搜索“quantmod”。
步骤5：将其下载到我们的电脑。
步骤6：点击菜单栏上的“Packages”，然后点击“Install package(s) from local files...”（如下所示的最后一项）。

![](img/0652452c78b72830466692f6bfd32d0d_372_0.png)

步骤7：从我们本地保存的zip文件安装该包。

## 12.6 查找手册

要查找并下载“fImport”的手册，我们有以下步骤。

- 步骤1：访问 http://www.r-project.org/。
- 步骤2：点击“CRAN”。
- 步骤3：选择一个“镜像”[服务器位置]。
- 步骤4：点击左侧的“packages”（在软件下）。
- 步骤5：使用Ctrl-f搜索特定的包。
- 步骤6：将PDF格式的手册下载到您的电脑。

部分图像如下所示。

文档：
参考手册：fImport.pdf

还有其他方法可以查找关于特定包的信息。例如，我们可以使用 help() 函数，如下所示。

```
help(package=fImport)
```

## 12.7 加载包的三种方法

加载一个预装包有三种方法。下面以qrcode包为例。

```
>library(qrcode) # 方法一
>require(qrcode) # 方法二
# 点击菜单栏上的“Packages”，“Load packages”
# 从列表中点击‘qrcode’ # 方法三
```

## 12.8 错误与警告消息

成功加载R包时，我们不会看到任何消息。另一方面，我们可能会收到错误消息或警告消息。假设我们执行以下行来上传一个名为aaa的R包。

```
> library(aaa)
Error in library(aaa) : there is no package called ‘aaa’
```

上述错误消息表明该包未预装。如果该包存在，那么我们可以安装它。否则，我们无法安装它。有时，我们可能会收到警告消息。以下警告消息表明可能存在版本不匹配。

```
> library(qrcode)
Warning message:
package ‘qrcode’ was built under R version 4.0.3
```

大多数时候，我们可以简单地忽略警告消息，因为我们仍然可以毫无问题地使用该包。有关更多信息，请参阅与包依赖性相关的部分。

## 12.9 已加载包与预装包

在加载R包之前，我们必须先安装它。要找出所有已加载的包，请使用 search() 函数。

```
> search()
[1] ".GlobalEnv"        "package:stats"    
[3] "package:graphics"  "package:grDevices"
[5] "package:utils"     "package:datasets" 
[7] "package:methods"   "Autoloads"        
[9] "package:base"
```

这9个包在我们启动R时会自动上传。要找出所有预装的包，我们使用 library() 函数。

```
> library()  # 显示所有已安装的包
```

已加载包和预装包的区别在于，如果一个包已加载，您就可以使用其相关函数。如果一个包未加载但已预装，我们可以使用 library() 函数来加载它。如果一个包未预装，我们必须先安装它才能加载。

## 12.10 查找特定包的帮助

搜索潜在的包之后，我们会安装并加载一个R包。一个自然的步骤是运行一些函数，看看这个包是否是我们想要的。一个快速的方法是加载该包，然后执行以下命令。

```
>library(qrcode)
>help(package=qrcode)
```

下图显示了可用的函数。

```
Documentation for package ‘qrcode’ version 0.1.3
DESCRIPTION file.
Help Pages
DataStringBinary    Function to convert input data string to binary polynomial
ECgenerator         Error correction code generator Generate error correction
code based on the input polynomial.
formatPolyGen       Function to calculate and generate format polynomial
generate_svg        Generate the QR code as an svg file
polynomialGenerator Function to generate polynomial
```

例如，对于链接 qrcode_gen，我们可以找到关于如何使用此函数的信息。上半部分如下所示。

```
qrcode_gen {qrcode}                     R Documentation

QRcode generator

Description
Create QRcode in R. Capable to generate all variant of QRcode, version 1 to 40 and Error correct level of "L","M","Q" and " H". Not all reader in market can support all QRcode version, qrcode_gen has a software limit to version 10 which is tested working in most reader.

Usage
qrcode_gen(dataString, ErrorCorrectionLevel = "L", dataOutput = FALSE,
    plotQRCode = TRUE, wColor = "White", bColor = "black", mask = 1,
    softLimitFlag = TRUE)
```

显然，特定包的手册（在相关部分讨论过）是信息的重要来源。

## 12.11 任务视图

对于某些主题，任务视图提供了关于CRAN上哪些包相关的指导。这些任务视图简要概述了包含的包，这些包可以使用ctv包中的install.views()函数自动安装。这些视图旨在具有明确的重点，以便清楚地知道应该包含（或排除）哪些包。首先，访问 http://r-project.org，点击“CRAN”，选择一个位置，然后点击左侧的“Task Views”。截至2022年6月4日，总共有37个任务视图。前几个如下所示。

| 主题 | 描述 |
|---|---|
| Bayesian | 贝叶斯推断 |
| ChemPhys | 化学计量学与计算物理 |
| ClinicalTrials | 临床试验设计、监测与分析 |
| Cluster | 聚类分析与有限混合模型 |
| Databases | 使用R连接数据库 |
| DifferentialEquations | 微分方程 |
| Distributions | 概率分布 |

点击“Finance”后，我们将看到以下消息（仅上半部分）。

```
CRAN Task View:Empirical Finance
Maintainer: Dirk Eddelbuettel
Contact: Dirk.Eddelbuettel at R-project.org
Version: 2022-05-20
URL: https://CRAN.R-project.org/view=Finance
Source: https://github.com/cran-task-views/Finance/
Contributions: Suggestions and improvements for this task view are very welcome
and can be made through issues or pull requests on Github or via
e-mail to the maintainer address. For further details see the Contributing guide.
Citation: Dirk Eddelbuettel (2022). CRAN Task View: Empirical Finance. Version 2022-05-20.
URL https://CRAN.R-project.org/view=Finance.
```

## 12.12 安装任务视图中的所有包

有一种有效的方法可以安装特定任务视图中包含的所有R包。下面以计量经济学任务视图为例。总共，我们只需要三行R代码。

```
>install.packages("ctv")
>library(ctv)
>ctv::install.views("Econometrics")
#ctv::update.views("Econometrics")
```

第一行安装一个名为ctv的R包。第二行加载这个已安装的R包。第三行和第四行安装和更新

## 12.13 包管理命令

R 包是 R 最重要的“工具”。通常我们会列出所有可用的包，然后挑选可能需要的包。然而，对于新用户，以下方法可能更合适：首先，查找所有已加载的包。其次，查找已加载包的内容。第三，搜索与特定函数用法和示例相关的更多信息。下表列出了与包相关的最常用命令。

表 12.2：获取预装/已加载包的信息

| 描述 | R 命令 |
| :--- | :--- |
| 所有已加载的包 | >search() |
| 查找特定包是否已加载 | > "package:XML" %in% search() [1] TRUE |
| 查找所有预装包 | >library() >.packages(all.available=T) |
| 查找特定包是否预装 | > "XML" %in% .packages(all.available=T) [1] TRUE |
| 加载预装包 | >library("fImport") > require(financial) |
| 卸载包 | > detach(package:fImport) >detach("package:fImport",unload=TRUE) |
| 卸载 R 包 | > remove.packages("rattle") |
| 获取包信息 | >help(package="timeDate") >library(help="timeDate") |
| 查看所有可用包 | 步骤1：http://www.r-project.org/ 步骤2：点击“CRAN” 步骤3：选择一个位置 步骤4：点击“packages” |
| 查找特定包的位置 | > path.package("quantmod") # 示例 |
| 获取帮助 | >help(package=quantmod) >vignette(all=True) # 所有相关 >vignette(all=False) # 已安装 |

## 12.14 R 包之间的依赖关系

为了更快地生成新的 R 包，其编写者/贡献者会使用一个或多个现有 R 包中包含的许多已开发函数。这意味着新开发的 R 包可能依赖于其他 R 包。这种依赖关系的优势是显而易见的：新的 R 包生成器或生产者可以避免重复造轮子，而专注于新的功能或特性。下面是一个例子：当加载一个名为‘koRpus’的 R 包时，我们被告知该包依赖于另一个名为‘sylly’的包。

```
> library(koRpus)
Loading required package: sylly
For information on available language packages for 'koRpus', run

available.koRpus.lang()

and see ?install.koRpus.lang()
```

另一方面，也存在一些缺点。假设包 A 刚刚更新。然而，A 所依赖的那些包却没有更新。大多数时候，这对初学者来说不是问题。

## 12.15 可搜索的数据集

在本章开头，我们展示了如何找到包含所有 R 包的两个列表。鼓励读者访问 http://r-project.org 来找到这两个列表（一个按相应的更新日期排序，第二个按名称排序）。为了帮助读者，我们生成了一个包含所有 R 包名称的 R 数据集，包含三列：更新日期、包名称和标题（描述）。该数据集可在 http://datayyy.com/data_R/Rpackages.RData 下载。使用以下代码，我们可以下载它并显示前几个和后几个 R 包。

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"Rpackages.RData")
> x<-get(load(url(infile)))
> dim(x)
[1] 17295     3
```

```
> head(x)
        DATE      PACKAGE
1 2021-03-12           ER
2 2021-03-12      MABOUST
3 2021-03-12   treasuryTR
4 2021-03-11     apisensr
5 2021-03-11 bayeslincom
5 2021-03-11       castor

                                          TITLE
1                          Effect + Residual Modelling
2  Multi-Armed Bayesian Ordinal Utility-Based Sequential Trial
3              Generate Treasury Total Returns from Yield Data
4 Interface to 'episensr' for Sensitivity Analysis of Epidemiological Results
5               Linear Combinations of Bayesian Posterior Samples
5                       Efficient Phylogenetics on Large Trees
```

截至 2021 年 3 月 12 日，总共有 17,295 个可用的 R 包。基于此数据集，我们生成了一个名为 .searchRpackages() 的函数，用于根据给定关键字搜索 R 包。在第一个示例中，使用“finance”作为关键字。

```
> a<-.searchRpackages("finance")
> dim(a)
[1] 15  3
```

```
> head(a)
        DATE      PACKAGE
1 2021-03-04      campfin
2 2021-01-19         NMOF
3 2020-12-04       tseries
4 2020-11-10 statnipokladna
5 2020-10-01          JFE
6 2020-06-09   quantdates

                                          TITLE
1                          Wrangle Campaign Finance Data
2              Numerical Methods and Optimization in Finance
3              Time Series Analysis and Computational Finance
4 Use Data from the Czech Public Finance Database
5 Tools and GUI for Analyzing Time Series Data of Just Finance and Econometrics
6                          Manipulate Dates for Finance
```

显然，我们可以使用关键字“financial”代替“finance”。或者，我们可以简单地使用“finan”来同时包含“finance”和“financial”这两个词。搜索结果如下所示。

```
> a<-.searchRpackages("financial")
> dim(a)
[1] 44 3
> a<-.searchRpackages("finan")
> dim(a)
[1] 57 3
```

我们也可以通过包名来搜索数据集；参见下面显示的两个示例。

```
> .searchRpackages("fincal")
  DATE       PACKAGE TITLE
1 2016-07-29 fincal  Time Value of Money,Time Series Analysis and Computational Finance
> .searchRpackages("quantmod")
  DATE       PACKAGE TITLE
1 2020-12-05 quantmod Quantitative Financial Modelling Framework
```

## 12.16 已安装包的位置

为什么我们应该关心已安装 R 包的位置？原因在于，成功安装一个包后，我们本地计算机上也会下载一些有用的文件，例如自述文件、数据集、示例等。使用的 R 函数是 path.package()。下面是一个示例。

```
> library(qrcode)
> path.package("qrcode")
[1] "C:/Users/pyan/documents/R/win-library/4.0/qrcode"
```

定位到上述目录后，我们将看到以下文档和子目录。

| 名称 | 修改日期 | 类型 | 大小 |
| :--- | :--- | :--- | :--- |
| help | 2021/10/13 下午4:55 | 文件夹 | |
| html | 2021/10/13 下午4:55 | 文件夹 | |
| Meta | 2021/10/13 下午4:55 | 文件夹 | |
| R | 2021/10/13 下午4:55 | 文件夹 | |
| DESCRIPTION | 2021/10/13 下午4:55 | 文件 | 2 KB |
| INDEX | 2021/10/13 下午4:55 | 文件 | 2 KB |
| MD5 | 2021/10/13 下午4:55 | 文件 | 2 KB |
| NAMESPACE | 2021/10/13 下午4:55 | 文件 | 1 KB |
| NEWS | 2021/10/13 下午4:55 | MD 文件 | 1 KB |

## 12.17 vignette() 函数

我们可以使用 vignette() 函数来查找有用的帮助文档。

```
>a<-vignette(all=TRUE)
>length(a)
[1] 5
>a
Vignettes in package ‘xml2’:
modification Node Modification (source, html)

Vignettes in package ‘xtable’:
xtableGallery xtable Gallery (source, pdf)
listOfTablesGallery xtable List of Tables Gallery (source,pdf)
margintable xtable margintable (source, pdf)
OtherPackagesGallery xtable Other Packages Gallery (source,pdf)

Vignettes in package ‘xts’:
xts-faq xts FAQ (source, pdf)
xts xts: Extensible Time Series (source,pdf)

Vignettes in package ‘zoo’:
zoo-read Reading Data in zoo (source, pdf)
zoo-design zoo Design (source, pdf)
zoo-faq zoo FAQ (source, pdf)
zoo-quickref zoo Quick Reference (source, pdf)
zoo zoo: An S3 Class and Methods for Indexed
Totally Ordered Observations
(source, pdf)
```

从上面最后一个与 zoo 相关的条目，我们只需输入：

```
> vignette("zoo")
```

相关的 PDF 文件将出现在我们的屏幕上。与标题和作者相关的顶部部分如下所示。

zoo: An S3 Class and Methods for Indexed Totally Ordered Observations

Achim Zeileis
Universität Innsbruck

Gabor Grothendieck
GKX Associates Inc.

## 12.18 .libPaths()

注意 libPaths 前面有一个点。当在一台我们没有安装权限的计算机上安装新的 R 包时，我们会看到一条错误消息，告诉我们没有管理员权限。避免此问题的一种方法是使用 .libPaths() 函数将任何新包安装到我们的外部驱动器，例如我们的内存棒。例如，假设我们内存棒的驱动器是“e:\”。那么，在发出以下 R 命令后，我们就可以将新的 R 包 XML 安装到它上面。

## 12.19 被遮蔽的函数

在前面的章节中，我们讨论了各种R包之间的依赖关系。因此，某些函数可能同时存在于主R包及其依赖的R包中。为了避免在调用包含在多个包中的函数时产生混淆，来自其他包的同名函数将被遮蔽。下面是一个这样的例子。

```r
> library(dplyr)
Attaching package: ‘dplyr’
The following objects are masked from ‘package:stats’:

    filter, lag

The following objects are masked from ‘package:base’:

    intersect, setdiff, setequal, union
```

从上面的输出中，我们知道来自`stats`包的`filter()`和`lag()`函数将被遮蔽。

## 12.20 不同包中的同名函数

有时，不同的R包具有相同的函数名。例如，有两对`zip()`和`unzip()`函数。第一对包含在`utils`包中，第二对包含在`zip`包中。

```r
> library(quantmod)
Loading required package: xts
Loading required package: zoo
Attaching package: ‘zoo’
The following objects are masked from ‘package:base’:

    as.Date, as.Date.numeric

Attaching package: ‘xts’
The following objects are masked from ‘package:dplyr’:

    first, last

Loading required package: TTR
Registered S3 method overwritten by ‘quantmod’:
  method    from
  as.zoo.data.frame zoo
```

如果我们想使用`base`包中的`as.Date()`函数，可以使用`base::as.Date()`。

```r
> a <- as.Date("2021-8-19") # 来自 quantmod
> a + 40
[1] "2021-09-28"
> b <- base::as.Date("2021-8-19") # 来自 base
> b + 40
[1] "2021-09-28"
```

## 12.21 示例 #1：词云

本节为可选内容。我们通常将数据分为两大类：数值型和非数值型。例如，IBM今天的股价是124.20美元（2020年11月26日）。这个124.20是一个数值。其他值如收入、流动资产、回报率等也是如此。另一方面，文本是一种非数值数据或信息。首先，让我们看一个名为`wordcloud`的R包。这个包有一个名为`wordcloud()`的函数，它将展示独特的单词，其大小与其频率成正比。第一个例子是2008年奥巴马的演讲。

```r
> library(wordcloud)
> inFile = 'http://datayyy.com/doc_txt/obama2008.txt'
> a <- readLines(inFile)
> wordcloud(a, max.words = 30)
```

在最后一行中，`max.words=30`表示我们关注频率最高的30个单词，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_382_0.png)

根据上图，我们看到“black”和“white”是使用频率最高的单词。运行最后一行时，即使单词顺序保持不变，你也会得到一个略有不同的图像。要获得上面显示的相同图像，你可以使用`set.seed(123)`。我们还可以为词云添加颜色。在下面的代码中，名为`myColors`的变量包含了从频率最低的单词到频率最高的单词的几种颜色。

```r
> library(wordcloud)
> path <- 'http://datayyy.com/doc_txt/'
> inFile <- paste0(path, 'reagan1964.txt')
> x <- readLines(inFile)
> myColors <- c("black", "orange", "blue", "purple", "red")
> wordcloud(x, colors = myColors, max.words = 30)
```

输出如下所示。要获得完全相同的图像，你可以使用随机种子数333。

![](img/0652452c78b72830466692f6bfd32d0d_383_0.png)

## 12.22 示例 2：美国人口普查2010 R包

本节为可选内容。当使用基于关键词“us census”的`.searchRpackages()`函数时，我们将得到以下输出。

```r
> .searchRpackages("us census")
  DATE       PACKAGE
1 2021-01-20 tidycensus
2 2019-02-19 acs
3 2018-04-15 idbr
4 2014-08-10 UScancer
5 2012-10-29 UScensus2000cdp
6 2012-10-29 UScensus2000tract
7 2012-07-12 UScensus2010

  TITLE
1 Load US Census Boundary and Attribute Data as 'tidyverse' and 'sf'-Ready Data Frames
2 Download, Manipulate, Present American Community Survey, Decennial Data from the US Census
3 R Interface to the US Census Bureau International Data Base API
4 Create US cancer datasets from SEER, IARC, and US Census data
5 US Census 2000 Designated Places Shapefiles and Additional Demographic Data
6 US Census 2000 Tract Level Shapefiles and Additional Demographic Data
7 US Census 2010 Suite of R Packages
```

第一个R包名为“tidycensus”。要获取其数据，你需要在https://api.census.gov/data/key_signup.html获取一个API密钥。我们可以使用以下R代码下载纽约州的数据。这里使用了一个虚构的API密钥作为示例。

```r
> library(tidycensus)
> .key <- '018de3f63136b1b54d02ae9eb335306118fbcac1'
> census_api_key(.key, install = TRUE)
> a <- get_pums(variables = 'AGEP', state = 'NY')
Getting data from the 2016-2020 5-year ACS Public Use Microdata Sample
Using FIPS code '36' for state 'NY'
> dim(a)
[1] 952402      6
> head(a)
# A tibble: 6 x 6
  SERIALNO   SPORDER WGTP PWGTP  AGEP ST   
  <chr>        <dbl> <dbl> <dbl> <dbl> <chr>
1 2016000000017     1    10    10    73 36   
2 2016000000017     2    10    19    74 36   
3 2016000000017     3    10    15    46 36   
4 2016000000017     4    10    17    50 36   
5 2016000000028     1    13    13    72 36   
6 2016000000030     1     8     8    70 36
```

## 12.23 示例 #3：本福特定律

本节为可选内容。本福特定律也称为纽科姆-本福德定律或首位数字定律。该定律声称，首位数字1、2、3、...、9的频率分布不是1/9，即所有9个数字具有相等的频率。相反，每个数字从1、2、...、9，根据以下公式有其自己的频率。

P(i) = log10[(i+1)/i] (2)

下面的代码显示了它们的频率。

```r
> for(i in 1:9) print(log10((i+1)/i))
[1] 0.30103
[1] 0.1760913
[1] 0.1249387
[1] 0.09691001
[1] 0.07918125
[1] 0.06694679
[1] 0.05799195
[1] 0.05115252
[1] 0.04575749
```

该定律指出，在许多自然发生的数字集合中，首位数字具有不同的频率：数字1作为首位数字出现的频率约为30%，而数字9的频率则低于5%。要找到相关的R包，我们可以使用“Benford”作为关键词，如下所示。

```r
> .searchRpackages("benford")
  DATE       PACKAGE
1 2021-02-07 benford
2 2020-07-24 BeyondBenford
3 2018-12-21 benford.analysis
4 2015-08-04 BenfordTests

  TITLE
1 Benford's Analysis on Large Data Sets
2 Compare the Goodness of Fit of Benford's/Blondeau Da Silva's Digit Distributions
3 Benford Analysis for Data Validation and Forensic Analytics
4 Statistical Tests for Evaluating Conformity to Benford's Law
```

在下面的代码中，我们首先生成一个满足本福特定律的数据集。然后，我们使用卡方（$\chi^2$）检验统计量进行检验。

```r
> library(BenfordTests)
> set.seed(123)
> x <- rbenf(n = 20) # 随机数
# 满足本福特定律
> # 使用默认设置对样本的
> # 首位数字进行卡方检验，
> # 但通过模拟确定p值
> chisq.benftest(x, pvalmethod = "simulate")
Chi-Square Test for Benford Distribution
data: x
chisq = 6.6681, p-value = 0.5728
```

根据p值，我们未能拒绝原假设。换句话说，该数据集遵循本福特定律。另一方面，我们知道均匀分布的首位数字不会满足本福特定律。

```r
> set.seed(222)
> y <- runif(100) * 1000
> head(y, 3)
[1] 931.59252 66.36149 499.24525
> chisq.benftest(y, pvalmethod = "simulate")
Chi-Square Test for Benford Distribution
data: y
chisq = 59.054, p-value < 2.2e-16
```

由于p值接近于零，我们拒绝原假设。换句话说，该数据集不遵循本福特定律。

## 12.24 示例 4：rattle包

本节为可选内容。R的rattle包非常适合读者/专业人士学习机器学习相关主题。

```r
# install.packages("rattle")
> library(rattle)
Loading required package: tibble
Loading required package: bitops
Rattle: A free graphical interface for data science with R.
Version 5.4.0 Copyright (c) 2006-2020 Togaware Pty Ltd.
Type 'rattle()' to shake, rattle, and roll your data.
```

根据上述说明，我们只需输入`rattle()`即可启动这个出色的包，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_386_0.png)

由于这个包相当复杂，我们将进一步解释它。

## 12.25 旧版本的问题

正如我们之前多次提到的，许多R包依赖于其他R包。这被称为包之间的“依赖关系”。一个经常发生的问题是，当我们的R软件更新了，而一个依赖的包却没有更新。一个解决方案是，我们可以启动一个旧的R版本来加载相关的R包。幸运的是，不同的R版本可以共存而不会出现任何问题。要下载旧版本，我们有以下步骤。

```
# 步骤 1：访问 http://r-project.org
# 步骤 2：点击左侧的 ‘CRAN’
# 步骤 3：选择一个镜像
# 步骤 4：选择 Mac 或 Windows
# 假设我们选择 Windows
# 步骤 5：选择 ‘base’
# 步骤 6：选择 ‘previous release’
```

顶部部分如下所示。

```
Windows 版 R 的历史版本
此目录包含 Windows 版 R 的历史二进制版本。

当前版本以及开发快照的链接可在此处获取。
这些版本及其他版本的源代码可通过 CRAN 主页面获取。
在此目录中：

R 4.2.0（2022 年 4 月）
R 4.1.3（2022 年 3 月）
R 4.1.2（2021 年 11 月）
R 4.1.1（2021 年 8 月）
R 4.1.0（2021 年 5 月）
R 4.0.5（2021 年 3 月）
R 4.0.4（2021 年 2 月）
R 4.0.3（2020 年 10 月）
R 4.0.2（2020 年 6 月）
```

对于 Mac 用户，我们有以下步骤。

```
# 步骤 4：选择 Mac 或 Windows
# 假设我们选择 Mac
# 步骤 5：选择 ‘old’
```

同样，顶部部分如下所示。

```
/cran/bin/macosx/old/ 的索引
名称    最后修改时间：  大小：  类型：
../     -               -      目录
index-old.html  2008-Jun-23 14:49:08  20.8K  text/html
Mac-GUI-1.14.tar.gz  2006-Jan-04 19:24:48  1.1M  application/octet-stream
Mac-GUI-1.15.tar.gz  2006-Apr-26 14:54:26  1.9M  application/octet-stream
Mac-GUI-1.16.tar.gz  2006-Jun-02 12:39:32  1.0M  application/octet-stream
Mac-GUI-1.17.tar.gz  2006-Oct-05 11:43:12  1.1M  application/octet-stream
Mac-GUI-1.19.tar.gz  2007-Apr-26 01:03:47  1.1M  application/octet-stream
Mac-GUI-1.20.tar.gz  2007-Nov-26 13:32:59  1.1M  application/octet-stream
```

## 12.26 总结

在本章中，我们讨论了与 R 包相关的最重要概念、函数和流程。主题包括如何安装 R 包、如何上传一个包以及如何查找其相关手册。任务视图与特定主题相关联，例如金融和经济学。

在下一章，*第 13 章：SAS、pickle 数据、zip 和 Google Drive*，我们将首先展示如何下载 SAS（扩展名为 sas7bdat）和 pickle 数据（扩展名为 RData 和 rds），然后解释为什么用户经常压缩他们的数据集。之后，我们将讨论如何使用 `zip()` 和 `unzip()` 函数来压缩我们的数据集以及解压他人的数据。由于 Google Drive 被广泛用于存储或共享数据，我们将讨论相关的 R 函数，以在获得许可的情况下从他人的 Google Drive 中检索数据。

## 参考文献

- Census API request, https://api.census.gov/data/key_signup.html
- EDGAR Application Programming Interfaces (API), https://www.sec.gov/edgar/sec-api-documentation
- EDGAR, https://rdrr.io/cran/edgar/api/
- Lucas, and Jantee, 2009. Comparison of data analysis packages: R, Matlab, SciPy, Excel, SAS, SPSS, Stata, https://brenocon.com/blog/2009/02/comparison-of-data-analysis-packages-r-matlab-scipy-excel-sas-spss-stata/
- RStudio, R packages, https://rstudio.com/products/rpackages/
- SEC, Accessing EDGAR data, https://www.sec.gov/os/accessing-edgar-data

## 附录 A: source("http://datayyy.com/rpy/week7.txt")

```
-----------------------------------------------------------------------
* 数据分析编程          2022 by Yan                  *
-----------------------------------------------------------------------
* .c1   R 基础                                                     *
* .c2   简单的 R 函数                                           *
* .c3   开放数据                                                    *
* .c4   数据输入                                                   *
* .c5   简单的数据操作                                     *
* .c6   数据输出                                                  *
* .c7   if 循环, if else, 逻辑或, 与                             *
* .c8   绘图, 图表和动态 GIF                                   *
* .c9   日期向量, data.frame 和 list                                *
* .c10  矩阵操作                                          *
* .c11  字符串操作                                          *
* .c12  R 包简介                                   *
* .c13  Zip,SAS,Pickle,Google Drive  [可选]                      *
-----------------------------------------------------------------------
* >.c12      # 转到第 12 章                                      *
* >.uu       # 转到实用程序菜单                                *
* >.rpy      # 返回此菜单                                     *
-----------------------------------------------------------------------
* >.c14      # 转到第 14 章                                      *
* >.uu       # 转到实用程序菜单                                *
* >.rpy      # 返回此菜单                                     *
-----------------------------------------------------------------------
```

## 附录 B: 要查看第 12 章的内容，我们输入 .c12

```
> .c12
function(i){
" i  第 12 章：R 包简介
-------------------------------------------
1  什么是 R 包？
2  两个简单的例子：qrcode_gen() 函数
3  sessionInfo()
4  如何搜索相关主题？
5  下载包的 PDF 手册
6  任务视图
7  任务视图安装
8  所有已加载的包/某个包是否已加载
9  列出所有预装包
10 某个特定包是否预装？
11 安装 R 包的三种方式
12 加载 R 包的三种方式
13 已加载与预装的 R 包
14 查找与 R 包相关的帮助
15 包的依赖关系
16 被遮蔽（重复）的函数
17 授权问题及解决方案：.libPaths()
18 搜索已安装和所有 R 包
19 YouTube
20 链接
21 与 R 包相关的常用命令
22 CRAN 上所有可用的包
23 独立加载一个 R 包

示例 #1:>.c12    # 查看列表
示例 #2:>.c12(1) # 查看第一个解释
```

## 练习

- 12.1 目前有多少个 R 包可用？
- 12.2 已加载的包和预装的包有什么区别？
- 12.3 我们如何加载一个 R 包？
- 12.4 我们如何找到所有已加载的 R 包？
- 12.5 我们如何找到所有预装的 R 包？
- 12.6 我们如何安装一个 R 包？
- 12.7 我们如何找到特定 R 包的手册？
- 12.8 今天有多少个 R 包可用？
- 12.9 安装 R 包有多少种方式？
- 12.10 我们如何找到一个包含所有 R 包名称的可搜索 R 数据集？
- 12.11 “quantmod” 包有多少个函数可用？
- 12.12 下载 IBM、DELL 和 MSFT 的分析师推荐。
- 12.13 分析上述问题的结果。
- 12.14 编写一个 R 程序将 4 个汇率并排放置。[例如，你可以使用 USD/GBP、USD/DEM、USD/FRF 和 USD/CNY]。估计它们之间的相关性有多强。
- 12.15 下载最优惠利率和 USD/GBP。它们之间的相关性是多少？
- 12.16 最优惠利率和 S&P500 之间的相关系数是多少（注意：使用 ^GSPC 从 Yahoo Finance 获取 S&P500 的每日数据）。
- 12.17 编写一个 R 程序来检索给定股票代码（Symbol）的市值。
- 12.18 使用以下程序，我们可以访问所有 R 包的列表。

```
> library(fImport)
> a<-amexListing
> head(a)
  Symbol                    Name MarketCap Exchange
1  AA-P              Alcoa Inc.    $43.6     AMEX
2   AAC     Ableauctions.Com Inc     $4.3     AMEX
3   AAU  Almaden Minerals, Ltd.    $89.4     AMEX
4   ABL  American Biltrite Inc.    $19.1     AMEX
5   ABP Abraxas Petroleum Corporation $219.0     AMEX
6   ACU  Acme United Corporation.    $46.9     AMEX
```

```
>path<-"http://datayyy.com/data_R/"
>infile<-paste0(path,"allRPackages.RData")
>x<-get(load(url(infile)))
> dim(x)
[1] 15323     3
```

## R 包简介

```
> head(x)
         DATE PACKAGE
1 2020-01-18  CensMFM
2 2020-01-17 bitsqueezr
3 2020-01-17  bnspatial
4 2020-01-17   caTools
5 2020-01-17     cobs
6 2020-01-17 Copula.Markov
```

| 标题 |
|---|
| 多元删失/缺失数据的有限混合模型 |
| 量化浮点数以提高可压缩性 |
| 贝叶斯网络和映射的空间实现 |
| 工具：移动窗口统计；GIF；Base64；ROC AUC；等 |
| 约束 B 样条（基于稀疏矩阵） |
| 基于 Copula 的序列相关时间序列估计和统计过程控制 |

DATE 变量表示 R 包何时更新。由于原始列表是按日期排序的（从最新到最旧），它间接表明名为 Rpackages.RData 的 R 包是在当天生成的。编写一个 R 包来更新这个 R 数据集。

- 12.19 fPortfolio 包中包含多少个数据集？
- 12.20 为什么我们关心名为 .libPaths() 的函数？我们什么时候需要它？
- 12.21 有多少个 R 包的标题包含单词 “finance”？
- 12.22 有多少个 R 包的标题包含关键词 “machine learning”？
- 12.23 找到一个与 “Reinforcement Learning” 相关的 R 包并测试几个函数。
- 12.24 找到所有使用关键词 “animation” 的 R 包。
- 12.25 R “rattle” 包是什么？
- 12.26 安装与 “Finance” 相关的任务视图中包含的所有 R 包。它们有多少个？生成一个列表。
- 12.27 安装与 “Machine Learning” 相关的任务视图中包含的所有 R 包。它们有多少个？生成一个列表。
- 12.28 有多少个 R 包的标题包含关键词 “Machine Learning”？
- 12.29 R “rattle” 包的用途是什么？我们如何安装和启动它？
- 12.30 提供几个使用 rattle 的例子。
- 12.31 在运行 R rattle 包中包含的函数后，我们如何保存我们的 R 代码？

## 第13章

## PYTHON、SAS、ZIP数据与谷歌云端硬盘

### 引言

如今，R和Python是数据分析与商业分析领域用户使用的两大顶级开源软件。Python用户通常以其自有格式保存数据。因此，R用户需要了解如何使用pickle、pkl（或仅字母p）作为Python数据的扩展名来检索Python数据集。SAS（软件）能够处理相对较大的数据集。由于许多免费的SAS数据集是公开可用的，R用户可以使用一些函数来检索以sas7bdat为扩展名的SAS数据。为了节省空间，用户通常会将相对较大的数据集压缩成zip（压缩）文件。因此，读者/学生应该知道如何解压zip文件，以及如何将所有小文件压缩成一个zip文件。如今，谷歌云端硬盘在存储和共享数据方面非常流行。因此，了解如何通过R从谷歌云端硬盘检索共享数据是很有用的。以下主题将被涵盖：

- SAS和pickle数据集的来源
- 如何读取SAS和Pickle数据集
- 压缩比，以及zip()和unzip()函数
- 处理zip文件中包含的文件
- 将数据上传到我们的谷歌云端硬盘
- 共享属性：读取、修改、上传等
- R包googledrive
- drive_auth()和drive_find()函数
- 云端硬盘ID和手动下载数据/文件

### 13.1 Python及其他数据集

Python和R是用于数据分析的强大开源编程语言。此外，SAS在处理相对较大的数据集方面功能强大。对于不同的编程语言，它们有各自独特的数据格式，例如：R使用RData和rds扩展名；Python使用pickle、pkl和p扩展名；SAS使用sas7bdat扩展名。因此，使用R来检索Python和SAS数据集是一个好主意；对于Python来说也是如此。有许多免费公开可用的SAS数据集。例如，sas7bdat R包包含了232个免费SAS数据集的位置信息。

如今，我们许多人必须处理海量数据，尤其是金融、会计、经济学和商业领域的学生和研究人员，这已成为常态。因此，压缩数据集以节省空间是常见的做法。本章稍后将解释的压缩比通常在10左右，即用户可以节省90%的空间。通过发送或通过电子邮件发送我们的压缩文件而不是许多小文件来与他人交流也非常方便。

如今，研究人员和专业人士经常使用谷歌云端硬盘和Dropbox来共享他们的数据。当他们的数据集相对较大且数量众多时尤其如此。因此，我们将讨论如何从共享的谷歌云端硬盘中检索数据。然后，我们将解释如何与合著者、同事和其他学生共享我们自己的谷歌云端硬盘。

### 13.2 SAS数据集的来源

有许多SAS数据集可以公开免费下载。例如，在 https://statisticalhorizons.com/resources/data-sets，我们可以下载许多SAS数据集。其顶部部分如下所示。

数据集

> 以下数据集用于Paul Allison的书籍和研讨会。其中大多数以三种不同格式出现：文本（.dat文件）、Stata（.dta文件）和SAS（.sas7bdat）。

如果您在SAS数据集方面遇到任何问题，请使用Chrome浏览器下载，或者将文件保存为html扩展名，然后将扩展名更改为sas7bdat。

arrests数据集有两种格式：dta（用于Stata软件）和sas7bdat（用于SAS）。在下一节中，我们将解释如何检索这两种类型的数据集。sas7bdat包中还包含了另一个包含232个SAS数据集的列表。

```r
# install.packages('sas7bdat')
library(sas7bdat)
data(sas7bdat.sources)
dim(sas7bdat.sources)
```

```
[1] 232  16
```

```r
head(sas7bdat.sources, 3)
```

```
  filename accessed uncompressed gzip bzip2 xz
1 depress.sas7bdat 2014-04-20 18:27:53 17408 2905 2384 2156
2 drugprob.sas7bdat 2014-04-20 18:27:58 705536 237464 204523 183124
3 drugtest.sas7bdat 2014-04-20 18:28:06 975872 59149 23365 35832
  url PKGversion message SASrelease
1 http://wps.ablongman.com/wps/media/objects/1108/1135330/depress.sas7bdat 0.5 OK 7.0000M0
2 http://wps.ablongman.com/wps/media/objects/1108/1135330/drugprob.sas7bdat 0.5 OK 7.0000M0
3 http://wps.ablongman.com/wps/media/objects/1108/1135330/drugtest.sas7bdat 0.5 OK 7.0000M0
  SAShost OSversion OSmaker OSname winunix endianness
1 WIN_NT WIN little windows
2 WIN_NT WIN little windows
3 WIN_NT WIN little windows
```

从上图中，我们知道网络链接，即以url为列名的链接，至关重要，如下所示。

```r
head(sas7bdat.sources$url, 10)
```

```
[1] "http://wps.ablongman.com/wps/media/objects/1108/1135330/depress.sas7bdat"
[2] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugprob.sas7bdat"
[3] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugtest.sas7bdat"
[4] "http://wps.ablongman.com/wps/media/objects/1108/1135330/environ.sas7bdat"
[5] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event1.sas7bdat"
[6] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event2.sas7bdat"
[7] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event3.sas7bdat"
[8] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event4.sas7bdat"
[9] "http://wps.ablongman.com/wps/media/objects/1108/1135330/firstsex.sas7bdat"
[10] "http://wps.ablongman.com/wps/media/objects/1108/1135330/gpa.sas7bdat"
```

在下一节中，我们将展示如何检索这些SAS数据集。作为章末问题之一，要求学生和读者编写一个R程序，为 https://statisticalhorizons.com/resources/data-sets 上所有可用的SAS数据集生成一个列表。

### 13.3 检索SAS数据集

要读取各种SAS数据集，可以使用sas7bdat包中包含的read.sas7bdat()函数。

```r
library(sas7bdat)
t1 <- 'https://statisticalhorizons.com/'
t2 <- 'wp-content/uploads/'
file <- 'arrests.sas7bdat'
infile <- paste0(t1, t2, file)
x <- read.sas7bdat(infile)
dim(x)
```

```
[1] 1466 78
```

由于很难看到所有78列，我们将只展示几列。

```r
head(x[, 1:10])
```

```
   id  age race sex mar ed prvarrst curcrim crime yrsent
1 10 34.3    1   1   2   5     NaN      71     72    0.5
2 10 34.3    1   1   2   5     NaN      71     72    0.5
3 11 44.2    1   1   2   6     NaN     NaN      52    0.5
4 19 22.1    2   1   1   8       4     NaN    1302    3.0
5 19 22.1    2   1   1   8       4     NaN    1302    3.0
6 19 22.1    2   1   1   8       4     NaN    1302    3.0
```

要获取sas7bdat包中包含的嵌入链接的数据，我们的代码要简单得多，因为可以使用read.sas7bdat()函数。

```r
library(sas7bdat)
data(sas7bdat.sources)
x <- sas7bdat.sources
head(x$url, 10)
head(x$url, 5)
```

```
[1] "http://wps.ablongman.com/wps/media/objects/1108/1135330/depress.sas7bdat"
[2] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugprob.sas7bdat"
[3] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugtest.sas7bdat"
[4] "http://wps.ablongman.com/wps/media/objects/1108/1135330/environ.sas7bdat"
[5] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event1.sas7bdat"
```

```r
infile <- x$url[1]
infile
```

```
[1] "http://wps.ablongman.com/wps/media/objects/1108/1135330/depress.sas7bdat"
```

```r
data <- read.sas7bdat(infile)
dim(data)
```

```
[1] 118  14
```

```r
head(data)
```

```
  ID AGE IQ ANXIETY DEPRESS SLEEP SEX LIFESAT WEIGHT SATLIFE GENDER SLEEP1 NEWIQ NEWAGE
1  1 39 94       2       2     2   2       2    4.9       0      0      0  2.21  1.5424
2  2 41 89       2       2     2   2       2    2.2       0      0      0 -2.79  3.5424
3  3 42 83       3       3     2   2       2    4.0       0      0      0 -8.79  4.5424
4  4 30 99       2       2     2   2       2   -2.6       0      0      0  7.21 -7.4576
5  5 35 94       2       1     1   2       1   -0.3       1      0      1  2.21 -2.4576
6  6 44 90     NaN       1     2   1       1    0.9       1      1      0 -1.79  6.5424
```

### 13.4 pickle（Python）数据集的来源

Python数据集的扩展名是pickle、pkl或简单的字母p。我们已经生成了许多pickle数据集。使用以下代码，我们可以获取所有pickle（Python）数据集的列表。

## 13.5 从R中读取Python数据集

首先，我们需要安装`reticulate`包。在 http://datayyy.com/data_pickle/ff3Monthly.pickle 处，我们有一个与Fama-French三因子相关的pickle数据集。通过以下代码，我们可以将其读取到R的数据框中。

```r
#install.packages('reticulate')
library('reticulate')
pd<- import("pandas")
path<-"http://datayyy.com/data_pickle/"
infile<-paste0(path,"ff3Monthly.pickle")
df<- pd$read_pickle(infile)
```

在上面的程序中，`pandas`是一个Python模块（包）。数据的前几行和后几行如下所示。

```r
> head(df,2)
          DATE MKT_RF    SMB    HML    RF
2 <environment: 0x000000005c3ede38> 0.0296 -0.023 -0.0287 0.0022
3 <environment: 0x000000005c3e6030> 0.0264 -0.014  0.0419 0.0025
> tail(df,2)
          DATE MKT_RF    SMB    HML    RF
1123 <environment: 0x0000000017b17980>  0.0277  0.0068  0.0183 0.0014
1124 <environment: 0x0000000017b08040> -0.0011 -0.0311 -0.0626 0.0013
```

现在，问题是如何获取一个真正的日期变量，即第一列。首先，让我们只看一个日期值，如下所示。

```r
> a<-df$DATE[1]
> a
[[1]]
1926-07-01
> a[[1]]
1926-07-01
> as.Date(as.character(a[[1]]))
[1] "1926-07-01"
> as.Date(as.character(a[[1]]))+1
[1] "1926-07-02"
```

上面的代码向我们展示了如何将一个日期值转换为真正的日期。基于上述过程，我们可以放心地编写一个for循环来转换第一列。

```r
myDim<-dim(df)
dd<- Sys.Date()
for(i in 1:myDim[1]){
    a<-df$DATE[i][[1]]
    b<-as.Date(as.character(a))
    dd[i]<-as.Date(b)
}
#
df2<-data.frame(dd,df[,2:myDim[2]])
colnames(df2)<-colnames(df)
```

`df2`数据集的前3行如下所示。

```r
> head(df2,3)
  DATE MKT_RF     SMB     HML    RF
2 1926-07-01 0.0296 -0.023 -0.0287 0.0022
3 1926-08-01 0.0264 -0.014  0.0419 0.0025
4 1926-09-01 0.0036 -0.0132 1e-04 0.0023
```

## 13.6 压缩数据与未压缩数据

在生成各种数据集时，用户可能会选择压缩它们以节省空间。压缩比定义为：

> 压缩比 = (未压缩数据的大小) / (压缩后数据的大小)

让我们看几个例子。第一个例子与2020年SEC季度索引文件有关。首先，让我们按照以下步骤手动计算2022年第一季度（Q1）一个季度索引的压缩比。

- 步骤1：访问 https://www.sec.gov/Archives/edgar/full-index/
- 步骤2：选择2022年
- 步骤3：选择QTR1

顶部部分如下所示。

| NAME | SIZE | LAST MODIFIED |
|---|---|---|
| file concompany.gz | 4864 KB | 03/31/2022 10:11:24 PM |
| file concompany.idx | 51954 KB | 03/31/2022 10:10:01 PM |
| file concompany.Z | 8766 KB | 03/31/2022 10:11:21 PM |
| file concompany.zip | 4436 KB | 03/31/2022 10:11:30 PM |
| file concrawler.idx | 63652 KB | 03/31/2022 10:09:58 PM |

根据上图，文本文件的大小为51,954 KB（company.idx），而zip文件（company.zip）为4,436 KB。因此，压缩比为11.71（51954/4436）。顺便说一下，company.gz和company.z也都是压缩文件。对于以下链接，我们可以下载一个zip文件：https://www.sec.gov/Archives/edgar/full-index/2020/QTR1/company.zip。然而，使用以下代码，我们会发现一个403（禁止访问错误代码）。

```r
t1<-"https://www.sec.gov/Archives/edgar/"
t2<-"full-index/2020/QTR1/company.zip"
inF<-paste0(t1,t2)
outF<-"index2020q1.zip"
download.file(inF,outF,mode ="wb",method="libcurl")
```

HTTP 403 Forbidden响应状态码表示服务器理解了请求但拒绝授权。此状态类似于401，但对于403，重新认证没有区别。为了让学生学习，我们有一个备用计划，如下所示。

```r
t1<-"http://datayyy.com/sec/y"
t2<-"/company.zip"
year<-2003
d<-download.file
for(quarter in 1:4){
    inF<-paste0(t1,year,"/QTR",quarter,t2)
    outF<-paste0("index",year,"Q",quarter,".zip")
    d(inF,outF,mode ="wb",method="libcurl",quiet=T)
}
>a<-dir(pattern="index2003.*.zip")
>a2<-file.info(a)
> a2

size isdir mode mtime
index2003Q1.zip 2697806 FALSE 666 2022-06-02 15:38:10
index2003Q2.zip 2504001 FALSE 666 2022-06-02 15:38:18
index2003Q3.zip 3030565 FALSE 666 2022-06-02 15:38:19
index2003Q4.zip 3189918 FALSE 666 2022-06-02 15:38:29

ctime atime exe
index2003Q1.zip 2022-06-02 15:38:09 2022-06-02 15:38:10 no
index2003Q2.zip 2022-06-02 15:38:10 2022-06-02 15:38:19 no
index2003Q3.zip 2022-06-02 15:38:18 2022-06-02 15:38:20 no
index2003Q4.zip 2022-06-02 15:38:19 2022-06-02 15:38:30 no
```

使用类似的R代码，我们然后下载4个文本文件。

```r
t2<-"/company.idx"
for(quarter in 1:4){
    inF<-paste0(t1,year,"/QTR",quarter,t2)
    outF<-paste0("index",year,"Q",quarter,".txt")
    d(inF,outF,mode ="wb",method="libcurl",quiet=T)
}
```

```r
> b<-dir(pattern="index2003.*.txt")
> b2<-file.info(b)
> b2

size isdir mode mtime
index2003Q1.txt 27906915 FALSE 666 2022-06-02 15:18:04
index2003Q2.txt 25402562 FALSE 666 2022-06-02 15:18:34
index2003Q3.txt 32263695 FALSE 666 2022-06-02 15:18:47
index2003Q4.txt 34626078 FALSE 666 2022-06-02 15:19:25

ctime atime exe
index2003Q1.txt 2022-06-02 11:40:15 2022-06-02 15:18:08 no
index2003Q2.txt 2022-06-02 11:40:37 2022-06-02 15:18:38 no
index2003Q3.txt 2022-06-02 11:40:48 2022-06-02 15:18:50 no
index2003Q4.txt 2022-06-02 15:18:47 2022-06-02 15:19:30 no
```

下面，我们计算各个压缩比和一个总的压缩比。

```r
> sizeZip<-a2$size
> sizeTxt<-b2$size
> sizeTxt/sizeZip
[1] 10.34430 10.14479 10.64610 10.85485
> sum(sizeTxt)/sum(sizeZip)
[1] 10.52322
```

从上面的结果看，总压缩比为10.5。

## 13.7 压缩数据集的来源

许多公开可用的数据集以zip格式存在。对于从1993年至今的SEC季度索引文件，网站位于 https://www.sec.gov/Archives/edgar/full-index/。另一个例子是2010年人口普查调查数据，位于 https://www2.census.gov/census_2010/。

```
[DIR] Parent Directory -
[DIR] 01-Redistricting_File--PL_94-171/ 14-Jan-2019 15:21 -
[DIR] 02-Advance_Group_Quarters/ 20-Apr-2011 13:14 -
[DIR] 03-Demographic_Profile/ 11-Jul-2011 12:41 -
[DIR] 03-Demographic_Profile_with_SF1geos/ 25-Aug-2011 00:01 -
[DIR] 04-Summary_File_1/ 02-Apr-2013 15:10 -
```

点击“03-Demographic Profile”后，我们可以看到以下条目。同样，为了节省空间，只显示前两个州。

```
[DIR] Parent Directory -
[ ] 0FILE_STRUCTURE.doc 25-Aug-2011 00:01 586K
[ ] 0README_DPSFwSF1geos.doc 25-Aug-2011 00:01 41K
[ ] 0README_DPSFwSF1geos.pdf 25-Aug-2011 00:01 48K
[DIR] Alabama/ 25-Aug-2011 00:01 -
[DIR] Alaska/ 25-Aug-2011 00:01 -
[DIR] Arizona/ 25-Aug-2011 00:01 -
[DIR] Arkansas/ 25-Aug-2011 00:01 -
[DIR] California/ 25-Aug-2011 00:01 -
```

对于阿拉巴马州，我们可以下载一个名为al20101.dp.zip的zip文件，如下所示。

```
[DIR] Parent Directory -
[ ] al20101.dp.zip 25-Aug-2011 00:01 1.0M
```

在本章后面，我们将展示如何编写一个R程序来下载所有50个州的这50个zip文件。在*第24章：项目：人口普查数据*中，我们将展示如何处理这些文件。第三个例子是SEC的财务报表数据集，位于 https://www.sec.gov/dera/data/financial-statement-data-sets.html。点击嵌入的链接后，我们将看到以下图像（仅显示顶部部分）。

## 数据下载

| 文件 | 格式 | 大小 |
|---|---|---|
| 2022 Q1 | ZIP | 52.61 MB |
| 2021 Q4 | ZIP | 46.45 MB |
| 2021 Q3 | ZIP | 45.13 MB |
| 2021 Q2 | ZIP | 45.05 MB |

在本章后续部分，我们将展示如何从这样的zip文件中检索数据。弗伦奇教授的数据库是最后一个示例：我们可以下载一个名为F-F_Research_Data_Factors_CSV.zip的zip文件，地址为https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html。请参见下方第一行。

- Fama/French 3因子 TXT CSV 详情
- Fama/French 3因子 [周度] TXT CSV 详情
- Fama/French 3因子 [日度] TXT CSV 详情
- Fama/French 5因子 (2x3) TXT CSV 详情
- Fama/French 5因子 (2x3)[日度] TXT CSV 详情

我们已经生成了一个R数据集，其中包含了弗伦奇教授数据库中的所有zip文件。

```r
> path <- "http://datayyy.com/data_R/"
> infile <- paste0(path, "ffListZipFiles.RData")
> x <- get(load(url(infile)))
> length(x)
[1] 612
> head(x)
[1] "F-F_Research_Data_Factors_TXT"
[2] "F-F_Research_Data_Factors_CSV"
[3] "F-F_Research_Data_Factors_weekly_TXT"
[4] "F-F_Research_Data_Factors_weekly_CSV"
[5] "F-F_Research_Data_Factors_daily_TXT"
[6] "F-F_Research_Data_Factors_daily_CSV"
```

总共可以从弗伦奇教授的数据库下载612个zip数据集。为节省空间，每个文件名都省略了.zip后缀。例如，第一个条目F-F_Research_Data_Factors_TXT对应的是F-F_Research_Data_Factors_TXT.zip。在*第12章：使用R进行字符串处理*中，我们讨论了如何生成ffListZip.RData（参见章末习题之一）。

```r
> path <- "http://datayyy.com/data_R/"
> infile <- paste0(path, "ffListZipFiles.RData")
> x <- get(load(url(infile)))
> file <- x[1]
> p1 <- "https://mba.tuck.dartmouth.edu/"
> p2 <- "pages/faculty/ken.french/ftp/"
> infile2 <- paste0(p1, p2, file, ".zip")
> download.file(infile2, file)
```

```
trying URL 'https://mba.tuck.dartmouth.edu/pages/faculty/
ken.french/ftp/F-F_Research_Data_Factors_TXT.zip'
Content type 'application/x-zip-compressed' length
12415 bytes (12 KB)
downloaded 12 KB
```

## 13.8 两对zip和unzip函数

简而言之，`zip()`函数用于压缩一个文件或一组文件，而`unzip()`函数用于解压缩一个压缩（或zip）文件。有两对`zip()`和`unzip()`函数。第一对内置于`utils`包中。启动我们的R程序时，`utils`包会自动加载。第二对`zip()`和`unzip()`函数包含在`zip`包中。由于第二对性能更好，我们将忽略第一对以避免混淆。

```r
# install.packages("zip")
> library(zip)
Attaching package: ‘zip’
The following objects are masked from
    ‘package:utils’: unzip, zip
```

上述消息表明，来自`utils`包的原始两个函数被屏蔽了，即不可用。相反，我们将使用来自`zip`包的这两个函数。首先，让我们检查当前目录下是否有任何文件名包含'fun'的文件，如下所示。

```r
> dir(pattern='fun')
character(0)
```

接下来，我们生成100个小文本文件，每个文件只包含一个名为x的数据集。

```r
x <- 1:20
for(i in 1:100){
    outfile <- paste0('fun', i, 't.txt')
    write(x, outfile)
}
```

我们可以使用`dir()`函数和以下代码来检查这100个小文本数据集是否存在。

```r
> a <- dir(pattern='fun')
> head(a, 20)
[1] "fun100t.txt" "fun10t.txt" "fun11t.txt"
[4] "fun12t.txt" "fun13t.txt" "fun14t.txt"
[7] "fun15t.txt" "fun16t.txt" "fun17t.txt"
[10] "fun18t.txt" "fun19t.txt" "fun1t.txt"
[13] "fun20t.txt" "fun21t.txt" "fun22t.txt"
[16] "fun23t.txt" "fun24t.txt" "fun25t.txt"
[19] "fun26t.txt" "fun27t.txt"
```

下面，我们想要生成一个名为test.zip的压缩文件，其中包含上述生成的100个小文本文件。

```r
> a <- dir(pattern="fun") # 100个文件名
> zip("test.zip", a) # 压缩它们
```

请注意，执行上述代码后，这些文本文件仍然存在。要删除它们，我们使用`file.remove()`函数，如下所示。

```r
> b <- dir(pattern='fun')
> head(b)
[1] "fun100t.txt" "fun10t.txt" "fun11t.txt"
[4] "fun12t.txt" "fun13t.txt" "fun14t.txt"
> file.remove(b)
> d <- dir(pattern='fun')
> d
character(0)
```

`zip_list`函数显示zip文件中包含的所有文件（本例中为test.zip）。

```r
> b <- zip_list('test.zip')
> dim(b)
[1] 100 5
> head(b, 3)
```

| filename | compressed_size | uncompressed_size | timestamp | permissions | crc32 | offset |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| fun100t.txt | 43 | 55 | 2022-06-02 21:34:14 | 600 | 7ce9e105 | 0 |
| fun10t.txt | 43 | 55 | 2022-06-02 21:34:14 | 600 | 7ce9e105 | 100 |
| fun11t.txt | 43 | 55 | 2022-06-02 21:34:14 | 600 | 7ce9e105 | 199 |
| fun12t.txt | 43 | 55 | 2022-06-02 21:34:14 | 600 | 7ce9e105 | 298 |
| fun13t.txt | 43 | 55 | 2022-06-02 21:34:14 | 600 | 7ce9e105 | 397 |
| fun14t.txt | 43 | 55 | 2022-06-02 21:34:14 | 600 | 7ce9e105 | 496 |

要解压缩一个压缩或zip文件，我们使用`unzip()`函数。

```r
> unzip("test.zip")
```

## 13.9 示例 #1：SEC季度索引文件

在本练习中，我们首先使用双重循环从SEC网站下载所有zip文件，如下所示。

```r
path <- "http://datayyy.com/sec/y1993/"
a <- download.file
for(quarter in 1:4){
    inF <- paste0(path, "/QTR", quarter, "/company.zip")
    outF <- paste0("index1993", "Q", quarter, ".zip")
    a(inF, outF, mode="wb", method="libcurl")
}
```

我们可以使用`dir()`函数轻松检查下载结果，如下所示。

```r
> a <- dir(pattern="index1993.*zip")
> a
[1] "index1993Q1.zip" "index1993Q2.zip"
[3] "index1993Q3.zip" "index1993Q4.zip"
```

然后，我们生成一个文本文件，其中包含从这些zip文件中包含的所有文本文件中检索到的所有头部信息。显然，这样一个只包含每个company.idx头部信息的文件没有实际意义，它只是一个纯粹的练习，用于展示过程和代码。在本书后续部分，我们将展示如何使用相同的过程检索关于单个公司或一组公司的有用信息。作为第一步，我们解压缩一个zip文件并输出其头部信息。下面我们随机选择2020年第一季度作为示例。

```r
> library(zip)
> b <- zip_list("index1993q2.zip")
> b
  filename compressed_size uncompressed_size timestamp permissions crc32 offset
1 company.idx 391 1082 2016-05-14 05:00:08 600 63b9ff00 0
```

在上述代码中，我们的目的是查找zip文件中包含的文件名。现在，我们解压缩它并输出头部信息。index1993q2.zip中包含的company.idx的前几行如下所示。

```r
library(zip)
unzip("index1993q2.zip")
x <- readLines("company.idx")
```

```r
> head(x, 15)
[1] "Description:          Master Index of EDGAR Dissemination Feed by Company Name"
[2] "Last Data Received:    June 30, 1993"
[3] "Comments:              webmaster@sec.gov"
[4] "Anonymous FTP:         ftp://ftp.sec.gov/edgar/"
[5] " "
[6] " "
[7] " "
[8] " "
[9] "Company Name"         "Form Type"  "CIK"       "Date Filed" "File Name"
[10] "--------------------------------------------------------------------------------------------------------------------"
[11] " "
[12] "MERRILL LYNCH LIFE VARIABLE ANNUITY SEPARATE ACCOUNT B"  "POS AM"  "880794"  "1993-04-28"  "edgar/data/880794/0000999997-93-0050424.txt"
[13] "BRS PARTNERS L P /CT"  "13PCOND"  "860585"  "1993-05-12"  "edgar/data/860585/0000999997-93-040268.txt"
[14] "SMITH THOMAS W"  "13F-HR"  "926688"  "1993-05-14"  "edgar/data/926688/0000999997-93-015657.txt"
[15] "SMITH THOMAS W"  "13FCOND"  "926688"  "1993-05-14"  "edgar/data/926688/0000999997-93-015662.txt"
```

## 13.10 示例 #2：《基督山伯爵》

我们的第二个示例与一个包含许多小文本文件的zip文件有关。第一步，我们自己生成1000个这样的小文本文件。然后，我们将它们压缩成一个zip（压缩）文件。最后一步，我们通过一次读取一个文件并将其追加到最终输出文件中来打开这个zip文件。所选小说是亚历山大·仲马的《基督山伯爵》，来自http://gutenberg.org/。下面我们展示几个具体步骤。

步骤1：下载文本文件。然后，找到行数，并将其除以1000。

```r
> path <- "http://gutenberg.org/files/"
> infile <- paste0(path, "1184/1184-0.txt")
> novel <- readLines(infile)
```

前10行如下所示。

```r
> head(novel)
[1] "ï»¿The Project Gutenberg eBook of The Count of Monte Cristo, by Alexandre Dumas, pÃ¨re"
[2] ""
[3] "This eBook is for the use of anyone anywhere in the United States and"
[4] "most other parts of the world at no cost and with almost no restrictions"
[5] "whatsoever. You may copy it, give it away or re-use it under the terms"
[6] "of the Project Gutenberg License included with this eBook or online at"
```

接下来，我们通过将行数除以1000来计算前999个小文本文件的行数。

```r
> n <- length(novel)
> n
[1] 61692
> n2 <- as.integer(n/1000)
```

步骤 2：基于上述计算，每个输出文件将包含 61 行。现在，我们计算起始行和结束行的行号。

```
> start<-(i-1)*n2+1
> end<-start+n2-1
```

下面，我们测试上述代码的正确性。

```
> i<-1
> start<-(i-1)*n2+1
> end<-start+n2-1
> start
[1] 1
> end
[1] 61
> i<-2
> start<-(i-1)*n2+1
> end<-start+n2-1
> start
[1] 62
> end
[1] 122
```

步骤 3：生成 1,000 个输出文件。先生成少量输出文件来检查代码质量是个好主意。下面，我们生成 10 个文件。

```
for(i in 1:10){
  outF<-paste0("part",i,".txt")
  start<-(i-1)*n2+1
  end<-start+n2-1
  write(novel[start:end],outF)
}
```

为了检查这些输出文件是否存在，我们应用 `dir()` 函数。

```
> dir(pattern='part')
[1] "part1.txt" "part10.txt" "part2.txt"
"part3.txt" "part4.txt"
[6] "part5.txt" "part6.txt" "part7.txt"
"part8.txt" "part9.txt"
>
```

我们还可以检查是否正确地分割了整本书。

```
x<- readLines('part1.txt')
y<- readLines('part2.txt')
> tail(x,3)
 [1] "Chapter 5. The Marriage Feast"
 [2] "Chapter 6. The Deputy Procureur du Roi"
 [3] "Chapter 7. The Examination"     # part1.txt 的结尾
> head(y,3)
 [1] "Chapter 8.The Château d'If" # part2.txt 的开头
 [2] "Chapter 9. The Evening of the Betrothal"
 [3] "Chapter 10. The King's Closet at the Tuileries"
```

检查输出后，我们将 `i` 从 `1:10` 改为 `1:1000`。还有一个问题是，对于最后一个输出文件，即 `part1000.txt`，我们需要输出剩余的行。

```
n<-length(novel) # 重复以强调
for(i in 1:1000){
    outF<-paste0("part",i,".txt")
    start<-(i-1)*n2+1
    end<-start+n2-1
    if(i==1000){ # 对于最后一个输出文件
        end=n   # 导出剩余的行
    }
    write(novel[start:end],outF)
}
```

我们可以再次检查这一点。

```
> a<-dir(pattern="part")
> length(a)
 [1] 1000
> zip("novel.zip",a)
```

使用 `file.remove()` 函数，我们可以删除所有以 'part' 开头的文本文件。

```
> a<-dir(pattern='part')
> file.remove(a)
> b<-zip_list('novel.zip')
> d<-as.matrix(b[1][[1]])
> length(d)
[1] 1000
```

关于如何将这 1,000 个小文本文件合并在一起，读者应该有足够的知识来完成（参见章末的一个问题）。

## 13.11 使用 Google Drive 的一个示例

从本节开始，本章剩余部分是可选的。由于这个主题相当复杂，我们从最简单的概念开始。对于以下链接 https://drive.google.com/uc?id=1OZlRLayMPGTKX4xxQB6mDkFZBrZQGOwq&export=download，我们可以下载下面的图片。

![](img/0652452c78b72830466692f6bfd32d0d_408_0.png)

在链接中，关键是 ID，或 Google ID：“1OZlRLayMPGTKX4xxQB6mDkFZBrZQGOwq”。总共有三个部分：Google ID 之前的部分、Google ID 和 Google ID 之后的部分。使用以下代码，当给定其 ID 时，我们可以下载上述图片。

```
id<-"1OZlRLayMPGTKX4xxQB6mDkFZBrZQGOwq"
t1<-"https://drive.google.com/uc?id="
t3<-"&export=download"
inF<-paste0(t1,id,t3)
outF<-"fun.png"
d<-download.file
d(inF,outF,mode="wb",method= "libcurl")
```

从上面的代码中，我们知道关键是 Google ID。在接下来的几节中，我们将提供更详细的讨论。

## 13.12 Google Drive 的文件列表

本节是可选的。我们已经为上传的 Google 文件列表生成了一个 R 数据集。

```
path<-"http://datayyy.com/data_R/"
file<-"driveData.RData"
infile<-paste0(path,file)
x<-get(load(url(infile)))
> head(x)
```

| DATA_ID | NAME | ID |
|---|---|---|
| 1 | fun.png | 1OZlRLayMPGTKX4xxQB6mDkFZBrZQGOwq |
| 2 | images | 1m2sXVnJ4h0GLvMK9_f17DAgnWnh12q7R |
| 3 | chicken | 1ThjkGSz6JP4Vy4XNaYzzagHAjy1yC8QNe3YfPc2bwoU |
| 4 | chicken-sheet-upload | 1ur4AeIaIa1SdLYbsfvZ6TL05o1HE3nVaMEYDVxZhy5gLX |
| 5 | chicken-upload.csv | 16nfkrYX4aVcjdurYn3DHTU0HEH52zOM |
| 6 | ibaMonthly.csv | 1HEm2rDEuoRgkumQ1U5UKw5CuFds5vyJ |

基于上一节，我们可以轻松下载这些文件。在本章后面，我们将展示如何通过 Google Drive 使我们的数据可用。

## 13.13 Google Drive

本节是可选的。对于 Google Drive，根据我们的需要，我们可以创建各种目录并将我们的数据上传到特定目录。下面显示了一个示例。首先，转到 https://drive.google.com/drive/u/1/my-drive。点击“共享云端硬盘”后，我们发现有四个共享文件夹。点击其中一个，例如 code100，会出现几个条目，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_409_0.png)

通过点击第一个条目“管理成员”，我们管理谁可以访问这个名为 code100 的特定文件夹。我们还可以添加可以访问此文件夹的个别用户。

![](img/0652452c78b72830466692f6bfd32d0d_409_1.png)

## 13.14 从他人的 Google Drive 下载

作为第一步，让我们看看如何从我们的 Google Drive 下载各种数据集。首先，我们使用由我们生成的 `.searchDrive()` 函数来查找一些存储的数据集。该函数有两个输入变量：`n`，要显示的观测数量，以及一个值为 0 或非零的虚拟变量。如果第一个值是正值，例如 6，程序将显示前 6 行。否则，如果给定一个负值，例如 -3，将显示最后 3 个观测值。

```
> .searchDrive(6)
  DATA_ID          NAME
1       1       fun.png
2       2       images
3       3       chicken
4       4 chicken-sheet-upload
5       5   chicken-upload.csv
6       6   ibmMonthly.csv
```

如果我们想查看 ID 列，我们为第二个输入变量输入一个非零值，如下所示。显然，第二个输入的默认值是零。

```
> .searchDrive(6,1)
  DATA_ID          NAME          ID
1       1       fun.png 1OZlRLayMPGTKX4xxQB6mDkFZBrZQGOwq
2       2       images 1m2sXVnJ4h0GLvMK9_fT7DAgnWnh12q7R
3       3       chicken 1ThjkGSz6JP4Vy4XNaYz2aqHAjy1yC8QNeJXYfPc2bwoU
4       4 chicken-sheet-upload lur4AeIalSdLYbsfvZ6TL05oIH3ZnVAMEYDVxThy5gLY
5       5   chicken-upload.csv 16nfkrYX4aVcjdurYn3DHTU0HEH52zOM
6       6   ibmMonthly.csv 1HEm2rDEuoRgkum7QlUSUkWStuFds5vyJ
```

对于 `fun.png`，我们有其对应的 ID。使用以下代码，我们可以找到其相关的网络链接。

```
x<-.searchDrive(6,1)
a<-"https://drive.google.com/uc?id="
b<-"&export=download"
id<-x$ID[1]
paste0(a,id,b)
[1]
"https://drive.google.com/uc?id=1OZlRLayMPGTKX4xxQB6mDkFZBrZQGOwq&export=download"
```

正如我们之前解释的，我们可以手动下载此文件（图片）。

## 13.15 R 的 googledrive 包

要连接到 Google Drive，我们可以使用 `googledrive` 包。第一步是使用 `drive_auth()` 函数。

```
# install.packages("googledrive")
library(googledrive)
drive_auth()
```

按下回车键后，软件会要求你链接到你的 Google Drive。下面的图片显示了一个示例。

![](img/0652452c78b72830466692f6bfd32d0d_411_0.png)

以下是几个示例，展示一些有用的功能。首先，让我们将一个文件下载到我们的本地目录。

```
> a<-drive_find(n=100)
> dim(a)
[1] 99 3
```

```
> head(a,10)
# A dribble: 10 x 3
name id drive_resource
<chr> <chr> <list>
1 week7.txt 13nT5EhDeKFhtUNk7yfZJuh6IUsR92ot <named list [41]>
2 Yan Provost Letter & Memo.pdf 18jpFjkS84BjQ6McCP-BOdVnN1KOY4EnK <named list [38]>
3 Paul Yan Recommendations 1Q1mLU0R7Bs3NiX7oKu54HuMGUYxzg8iXP <named list [31]>
4 Paul Yan 2022 Term Renewal Review 13k-leTrZrU12mn-gmY8_7RjxWM2YiZa <named list [32]>
5 ExcelCert.mp4 1ng07X-Wu2aIwCexXIF7-q9RJHqaFnrvj <named list [39]>
6 readme.txt 1huI2kpmoKU0Qt5vbjsq_q9Q37Mj3n1rG <named list [40]>
7 fun.R 10xqMkPaXvA1111111111111111111111111 <named list [31]>
8 fun.png 10211111111111111111111111111111111 <named list [31]>
9 DJI_0215.JPG 1KGGZSjpPISsxOSfbdFVPADcSxa83tole <named list [39]>
10 test100.txt 1He4XwBGqW2d3oOLKn6oaCWL8Vu_4oPDt <named list [40]>
```

要下载一个文件，我们可以使用 `drive_download()` 函数。第八个文件是一个图片，如下所示。

```
> drive_download(a$name[8],path="fun.png")
File downloaded:
```

* fun.png
本地保存为：
* fun.png

如果存在同名文件，我们必须使用 `overwrite=T`。

```
> drive_download(a$name[8],path="fun.png")
Error: Path exists and overwrite is FALSE:
* fun.png
>
```

我们必须指定 `overwrite=T`，如下所示。

```
drive_download(a$name[6],path="fun.pdf",overwrite=T)
```

## 13.16 共享我们的 Google Drive

要查找相关用户，我们可以使用一个名为 `drive_user()` 的函数。

```
>library(googledrive)
> drive_user()
Logged in as:
* displayName: Paul Yan
* emailAddress: paulyxy@gmail.com
```

## 13.17 总结

在本章中，我们讨论了如何读取 pickle（Python）和 SAS 数据。原因是许多公开可用的数据集采用 SAS 和 pickle 格式。然后，我们解释了用户为何压缩其数据集，接着讨论了如何使用 `zip()` 和 `unzip()` 函数来压缩我们的数据集以及解压缩下载的 zip（压缩）文件。毫无疑问，Google Drive 被广泛用于存储或共享数据，因此我们展示了相关的 R 函数，用于从拥有有效权限的他人的 Google Drive 中检索数据。

在下一章，*第 14 章：Python 基础*，我们将从 R 转向 Python。首先，我们将解释为什么与 Python 相关的知识很重要。然后，我们将展示几种安装 Python 的方法，以及一些基本概念，例如如何为新变量赋值、Python 是否区分大小写，以及如何编写简单的 Python 函数。为了使学习 Python 稍微容易一些，我们将不断将其与 R 进行比较。

## 参考文献

The SASEFRED Interface Engine,
https://documentation.sas.com/?cdcId=pgmsascdc&cdcVersion=9.4_3.4&docsetId=etsug&docsetTarget=etsug_sasefred_details01.htm&locale=en

Census data,
https://www.census.gov/about/policies/open-gov/open-data.html and https://www2.census.gov/

SAS manual, help SAS data sets,
https://support.sas.com/documentation/ondocdoc/stat/132/sashelp.pdf

CDC, SAS data sets,
https://www.cdc.gov/nchs/ahcd/datasets_documentation_related.htm

Example of a zipped file,
https://www2.census.gov/census_2010/03-Demographic_Profile/

R package of googledrive manual,
https://www.rdocumentation.org/packages/googledrive/versions/1.0.1

## 附录 A：要查看第 13 章的内容，我们输入 .c13

```
> .c13
function(i){
" i Chapter 13: zip,SAS,Python,Google drive
 - --------------------------------------------------
 1 Why zip files? Sources of zip files
 2 zip R package
 3 Example: zip_list() and unzip() functions
 4 Example: zip() function
 5 R: read pickle (Python) data
 6 Python: reading pickles data sets
 7 SAS : sources of SAS data sets
 8 SAS : read.sas7bdat() function
 9 API
10 Google drive: one example:
11 Google drive: shared drive
12 Google drive: .searchDrive() function
13 Google drive: download a csv file
14 Google drive: download a pdf file
15 Google drive: show labeling for an image
16 Google drive: show an image on your screen
17 Google drive: 'googledrive' R package
18 Google drive: authorization
19 Videos
20 Links
21 Google drive: share your data/files
23 path

Example #1:>.c13    # see the above list
Example #2:>.c13(1) # see the 1st explanation
```

## 附录 B：生成未压缩 SAS 数据集的 SAS 代码

对于 R 的 sas7bdat 包，它仅适用于未压缩的 SAS 数据集。一个解决方案是使用 SAS 将压缩的 SAS 数据集转换为未压缩的。为了使程序清晰，SAS 数据输出将比原始名称多一个 “yan”。

```
options compress=no;
%let var=nypcos;
libname myh '.';
data temp;
    set myh.&var;
run;
data myh.&var.yan;
    set temp;
run;
```

## 附录 C：SAS 导出数据集

在以上部分中，我们讨论了如何处理扩展名为 sas7bdat 的 SAS 数据集。另一种类型的 SAS 数据集具有 xpt 扩展名。对于这类数据集，我们可以使用两个 R 包。

```
library(Hmisc)
mydata <- sasxport.get("c:/mydata.xpt")
```

此外，我们可以使用 foreign R 包。

```
library(foreign)
a<-read.xport("test.xpt")
```

## 练习

- 13.1 zip 文件和压缩文件之间有什么区别？
- 13.2 压缩文件和未压缩文件之间有什么区别？
- 13.3 什么是压缩比？
- 13.4 在本章中，讨论了 R 的 zip 包。更具体地说，详细解释了 `zip()` 和 `unzip()` 函数。我们能否使用 `help(unzip)` 来获取更多相关信息？
- 13.5 编写一个 R 程序，从链接 https://www.sec.gov/Archives/edgar/full-index/ 下载 2 年（2018-2019）的索引文本文件（form.idx）。然后，将它们压缩并计算压缩比。
- 13.6 我们从哪里获取压缩数据集？列出 3 个来源。
- 13.7 为什么我们应该关心在 R 中从 zip 文件检索数据？
- 13.8 SAS 数据集的扩展名是什么？
- 13.9 Python 数据集的扩展名是什么？
- 13.10 为什么我们关心非 R 数据集，如 SAS 和 Pickle 数据集？
- 13.11 从解压缩文件检索数据与从压缩文件检索数据有什么区别？
- 13.12 为什么我们应该注意如何从压缩文件中检索数据？
- 13.13 编写一个 R 程序，从 Yahoo!Finance 下载 10 只股票的每日价格数据，并将它们保存为 10 个单独的输出文件。将它们压缩成一个名为 stock10.zip 的文件。
- 13.14 编写一个 R 程序，从上述压缩文件中检索数据；然后将它们合并并保存为名为 stock10.RData 的 R 数据集。
- 13.15 http://datayyy.com/data_zip/p4f_code1.zip 处的 zip 文件包含许多 Python 程序。编写一个 R 程序来完成以下任务。
    a) 生成 n，即 zip 文件中包含的 Python 程序数量。
    b) 在屏幕上显示各个程序，例如第三个程序。
- 13.16 sas7bdat R 包中包含的 `read.sas7bdat()` 函数是否只能应用于其自身的 232 个 SAS 数据集？
- 13.17 前往 French 教授的数据库并下载一个名为 F-F_Research_Data_Factors 的 zip 文件。编写一个 R 程序来检索该数据集。French 教授数据库的相关网页如下：http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
- 13.18 从 French 教授的数据库下载 5_industry_portfolios.zip。然后，编写一个 R 程序来处理它。
- 13.19 首先，运行以下代码生成 1,000 个小文本文件。

```
path<-"http://gutenberg.org/files/"
infile<-paste0(path,"1184/1184-0.txt")
novel<-readLines(infile)
n<-length(novel)
n2<-as.integer(n/1000)
for(i in 1:1000){
outF<-paste0("part",i,".txt")
start<-(i-1)*n2+1
end<-start+n2-1
if(i==1000)
    end=n
write(novel[start:end],outF)
}
```

生成包含这 1,000 个文件的 zip 文件后，删除所有文本文件。然后，编写一个 R 程序从每个文本文件中读取数据，将它们合并，并将整部小说导出为 novel2.txt。

- 13.20 在 https://statisticalhorizons.com/our-instructors/paul-allison/data-sets，感兴趣的读者可以下载许多 SAS 数据集。编写一个 R 程序来生成一个包含所有可下载 SAS 数据集的 R 数据集。
- 13.21 在 http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html，French 教授提供了许多 zip 文件。编写一个 R 程序来生成一个包含所有可下载 zip 文件的 R 数据集。
- 13.22 证明或反驳以下陈述。

> 当启动我们的 R 程序时，utils R 包将自动加载。

# 第 14 章：PYTHON 基础

### 引言

从本章开始，我们将从 R 转向 Python。为了帮助读者/学生更好地理解这两种语言，我们将不断进行比较。例如，Python 和 R 语言都区分大小写。对齐对 R 来说不重要，但对 Python 至关重要。在学会一种编程语言后，学习第二种语言会容易得多。这背后有几个原因。首先，许多逻辑非常相似。例如，我们需要一个循环来处理许多小的输入文件。对于 R 和 Python，循环的结构非常相似。其次，整数的基本定义、如何生成字符串变量、字符串变量的长度、从 CSV（逗号分隔值）文件输入以及输出到文本文件等，对于这两种语言来说都非常相似。一些学习者甚至认为，我们只需要一半的时间就能学会第二种编程语言。在本章中，将涵盖以下主题：

- 为什么选择 Python？R 和 Python 的一般比较
- 安装和启动 Python 的三种方法
- 使用 Spyder 启动 Python
- 通过 Anaconda 使用 Jupyter 的原因
- 为变量赋值
- Python 区分大小写
- 向量的起始计数是 0 而不是 1（对于 R）
- 两种类型的注释
- 基本数学运算：+、-、/ 和 *
- 如何编写我们自己的函数

## 14.1 为什么选择 Python？

与 R 一样，Python 是一种开源编程语言。与 R 相比，Python 通常是一种更好的通用语言，特别是当你考虑其功能与面向对象编程语言的融合。结合Scipy/Numpy、Matplotlib和Statsmodel，它将提供一个强大的工具。NumPy和SciPy与数学估算、公式、矩阵及其操作、数据格式和数据操作相关。Matplotlib用于图形和其他可视化呈现，而pandas模块则用于数据操作。多年来，Python的受欢迎程度不断提升；下表展示了2020-2021年几种顶级语言的排名。

表14.1 编程语言排名

| 排名 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | JavaScript | JavaScript | Python | Python | SQL |
| 2 | Python | Python | JavaScript | JavaScript | Java |
| 3 | Dart for Flutter | C/C++ | Java | Java | Python |
| 4 | Java | Java | C# | C# | JavaScript |
| 5 | Swift | R | C | C | C# |
| 6 | Go | Kotlin | C++ | C++ | C++ |
| 7 | C# | C# | Go | PHP | XML |
| 8 | NA | PHP | R | Swift | HTML5 |
| 9 | NA | Go | Swift | Go | Ruby |
| 10 | NA | Scala | PHP | Ruby | Perl |

根据上表，Python位列前三。根据2020年的招聘信息（参考文献#5），我们有以下图片。

![](img/0652452c78b72830466692f6bfd32d0d_418_0.png)

为了学习本书的剩余部分，我们假设读者已经学习了前11章，并理解许多基本概念，例如“for循环”如何工作、整数的定义、如何为字符串变量赋值、如何测量字符变量的长度等等。基于这一假设，我们将减少讨论这些操作背后逻辑的时间。对于许多场景，我们直接呈现正确的格式。对于某些情况，我们先呈现R的格式，然后呈现Python的类似或不同格式。希望读者能在短短一个学期内同时学好R和Python。R和Python的主要区别见下表，Guru99(2020)。

表14.2 R与Python的区别

| 领域 | R | Python |
|---|---|---|
| 目标 | 数据分析和统计 | 部署和生产 |
| 主要用户 | 学者和研发人员 | 程序员和开发人员 |
| 灵活性 | 易于使用现有库 | 易于从头构建新模型。例如，矩阵计算和优化 |
| 学习曲线 | 起初困难 | 线性且平滑 |
| 普及度（%变化） | 2018年增长4.23% | 2018年增长21.69% |
| 平均薪资 | $99.00 | $100.00 |
| 集成性 | 本地运行 | 与应用程序良好集成 |
| 任务 | 易于获得初步结果 | 适合部署算法 |
| 数据库大小 | 处理海量数据 | 处理海量数据 |
| IDE | Rstudio | Spyder, Ipython Notebook |
| 重要包/库 | tidyverse, ggplot2, caret, zoo | pandas, scipy, scikit-learn, TensorFlow, caret |
| 缺点 | 速度慢，学习曲线陡峭，库之间存在依赖关系 | 库不如R多 |
| 优点 | 图表旨在传达信息。R使其美观<br>数据分析目录庞大<br>GitHub界面 | Jupyter notebook：笔记本有助于与同事共享数据<br>数学计算<br>部署 |

我们同意上表中显示的许多条目。然而，对于“学习曲线”，我们认为R比Python更容易学习，至少对于商学院学生来说是这样。这是我们在本书前半部分开始涵盖R的主要原因。这里有一个例子：假设一群金融专业的学生对R一无所知。在半小时内，我们可以教他们如何安装R、如何启动和退出R，以及如何编写函数。他们可以学习如何为他们在“公司金融”课程中学到的所有公式编写R函数。

## 14.2 Anaconda安装

在本书的剩余部分，我们通过Anaconda包中包含的Spyder启动Python。在https://www.anaconda.com/products/individual，我们可以下载并安装Anaconda。第一步是选择合适的软件，如下图左侧所示。

![](img/0652452c78b72830466692f6bfd32d0d_420_0.png)

从上面的菜单中，我们选择合适的系统。当前版本是Python 3.8。在“Anaconda3(64-bit)”标题下，我们有几个条目，例如Anaconda Navigator、Anaconda Powershell Prompt、Anaconda Prompt、Jupyter Notebook、Reset Spyder Settings和Spyder。我们将在后面的章节中讨论它们。

![](img/0652452c78b72830466692f6bfd32d0d_420_1.png)

## 14.3 通过Spyder启动Python

点击Spyder图标后，我们将看到以下三个面板。

![](img/0652452c78b72830466692f6bfd32d0d_421_0.png)

在左侧面板，我们可以编写程序。右下角面板是Python控制台，我们可以在其中输入命令，即非交互模式。在本章后面，我们将展示一个编写示例Python函数的例子。右上角用于帮助、绘图、文件和代码分析。该面板可视为起辅助作用。对于正常使用，我们在左侧输入程序，运行并调试它。我们可以轻松地保存和打开程序。

## 14.4 为变量赋值

回顾一下，对于R，我们有三种方式为变量赋值：=、<-或->。对于Python，我们使用等号，如下所示。

```
>>>pv=10
>>>x=[1,2,6,4]
```

要显示变量的值，我们只需输入其变量名。

```
>>>x
[1, 2, 6, 4]
```

对于上面的例子，如果我们使用圆括号( )而不是方括号[ ]，它将具有不同的数据类型。我们很快会讨论这种数据类型。

```
>>>x=(1,2,6, 4)
>>>x
(1, 2, 6, 4)
```

## 14.5 Python区分大小写

与R一样，Python区分大小写，如下所示。首先，我们定义一个变量pv，其中字母p和v都是小写字母，然后我们调用PV，这次全部大写。

```
>>> pv=100
>>> PV
Traceback (most recent call last):
  File "<pyshell#1>", line 1, in <module>
    PV
NameError: name 'PV' is not defined
```

错误信息表明，大写的PV，而不是小写的pv，未定义或尚未赋值。

## 14.6 关键的缩进

对于R，我们知道空格和缩进并不重要。相反，缩进对于Python至关重要。假设我们计划将10赋值给名为pv（现值）的变量。如果我们在pv=10前面放一个空格，我们将得到一个错误信息，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_422_0.png)

上面的错误信息非常清楚：缩进错误。在本章后面，我们将展示缩进用于表示函数的“块”。

## 14.7 基本数学运算适用：+、-、*和/

对于Python，加号(+)、减号(-)、乘法(*)和除法(/)具有其传统含义，如下所示。

```
>>> 2+4*5/2
12.0
>>> 4-3
1
```

## 14.8 dir()函数

dir()函数可用于查找已赋值的变量和我们自己的函数。这是一个非常有用的函数。

```
>>>pv=10
>>>r=0.1
>>>n=2
>>>dir()
['__annotations__', '__builtins__', '__doc__',
'__loader__', '__name__', '__package__', '__spec__',
'n', 'pv', 'r']
```

在上面的输出中，n、pv和r是我们自己定义的三个变量。

## 14.9 内置函数

从上一节中，在输入dir()后的输出中，有一个名为__builtins__的目标函数。builtins前后各有两个下划线。其中包含的都是内置或嵌入式函数，如下所示。

```
>>>a=dir(__builtins__)
>>>print(a)
['__class__', '__class_getitem__', '__contains__', '__delattr__',
'__delitem__', '__dir__', '__doc__', '__eq__', '__format__',
'__ge__', '__getattribute__', '__getitem__', '__gt__', '__hash__',
'__init__', '__init_subclass__', '__ior__', '__iter__', '__le__',
'__len__', '__lt__', '__ne__', '__new__', '__or__', '__reduce__',
'__reduce_ex__', '__repr__', '__reversed__', '__ror__', '__setattr__',
'__setitem__', '__sizeof__', '__str__', '__subclasshook__', 'clear',
'copy', 'fromkeys', 'get', 'items', 'keys', 'pop', 'popitem',
'setdefault', 'update', 'values']
```

要查找特定函数的用法，我们可以使用help()函数。在上一节中，我们知道**可以用作幂函数。或者，我们可以使用真正的pow()函数，如下所示。

```
>>> help(pow)
Help on built-in function pow in module builtins:
pow(base, exp, mod=None)
    Equivalent to base**exp with 2 arguments or
    base**exp % mod with 3 arguments
    Some types, such as ints, are able to use a more
    efficient algorithm when
    invoked using the three argument form.
```

## 14.10 错误信息

对于R语言，我们知道符号 `^` 和 `**` 都可以用作幂函数。然而，对于Python，类似的函数是 `**`。如果我们仍然使用 `^`，就会出现错误信息。

```
>>> PV
>>> pv=100
>>> r=0.1
>>> n=2
>>> pv*(1+r)^n
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for ^:
'float' and 'int'
```

错误信息的最后一行告诉我们，底层软件不理解操作符 `^`。下面是另一个例子。

```
>>>sqrt(5)
Traceback (most recent call last):
  File "<ipython-input-1-ef2dc5896f23>", line 1, in <module>
    sqrt(5)
NameError: name 'sqrt' is not defined
```

上述错误信息表明，`sqrt()` 函数不是一个我们可以直接调用的函数。换句话说，它不是一个内置函数。它包含在一个名为 `math` 的Python包中。

## 14.11 编写一个简单函数

回想一下，在R语言中，我们最简单的函数是将给定输入的值加倍。在这里，我们将编写相同的内容，如下所示。

```
def dd(x):
    return(2*x)
```

在上面的2行程序中，`def` 是函数关键字，它等同于R语言中的关键字 `function`。`dd` 是函数名，`x` 包含在一对括号中，是输入变量，冒号 (`:`) 用于结束该行。编写我们自己的程序意味着我们可以保存代码并再次运行它。假设我们启动了Python。点击“文件”，“新建文件”，然后在右侧输入上述两行。然后点击“文件”并将其保存到指定位置（目录）。

## 14.12 特殊字符冒号 (`:`)

在Python中使用冒号有几种方式。首先，冒号用于在 `def`（在上述情况下）、`if`、`while`、`for` 和 `class` 语句中为一组语句开始缩进。

```
if condition:
    statement
>>>
while condition:
    statement1
    statement2
>>>
for x in sequence:
    statement1
    statement2
>>>
a=[9,2,4,5,20,30]
b=a[0:2]
```

第二种方式是根据我们的需要对数据进行切片。

```
>>> a=[9,2,4,5,20,30]
>>> b=a[0:2]
>>> b
[9, 2]
```

## 14.13 两种类型的注释

在编程时，添加足够的注释会使我们的程序更具可读性。第一种类型的注释是使用井号 `#`；`#` 之后的任何内容都将被视为注释。这对于简短的单行注释很有用。

```
>>># step #1: input area-------
>>>pv=100
>>>r=0.08
```

第二种类型的注释是使用一对三重双引号，即 `"""` 和 `"""`，如下一节所示。

## 14.14 第二种类型的注释

对于我们自己的函数，我们可以使用一对三重引号来添加注释。对于以下公式，我们将编写一个简单的Python函数。

pv=fv/(1+R)^n ,

其中 `pv` 是现值，`fv` 是终值，`R` 是期间利率，`n` 是期数。主代码实际上只有两行，如下所示。

```
def pv_f(fv,r,n):
    return fv/(1+r)**n
```

为了使我们的函数具有自解释性，我们使用一对三重引号 `"""` 来添加注释。

```
def pv_f(fv,r,n):
    """Objective: calculate present value
               of one future value
        fv  : future value
        r   : period rate
        n   : the number of periods
               fv
    Formula     pv= ------
               (1+r)^n
    Example #1 >>> pv_f(100,0.1,1)
                   90.9090909090909
    Example #2:  pv_f(r=0.1,n=1,fv=100)
                   90.9090909090909
    """
    return fv/(1+r)**n
```

程序激活后，我们可以使用 `help()` 函数来阅读注释，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_426_0.png)

## 14.15 Spyder：F9键运行选定行

使用Spyder时，我们使用F9键来运行选定的行。此功能使调试变得稍微容易一些。下面就是一个这样的例子。首先，我们上传一个名为 `read_ffMonthly_data.py` 的Python程序。

![](img/0652452c78b72830466692f6bfd32d0d_427_0.png)

我们高亮显示前两行，然后按F9键。在底部面板中，我们将看到以下结果。

![](img/0652452c78b72830466692f6bfd32d0d_427_1.png)

由于没有错误信息，这表明这些行已顺利执行。

## 14.16 向量的起始计数

假设变量 `x` 有10个项目，`x=[2,1,-4,4,5,6,7,8,9,10]`。假设我们计划选择前3个项目。对于R语言，索引值从1开始到10。

```
> x=c(2,1,-3,4,5,6,7,8,9,10)    # for R code
> x[1]
[1] 2
> x[3]
[1] -3
```

然而，对于Python，它从0开始到9，如下所示。

```
>>>x=[2,1,-3,4,5,6,7,8,9,10]    # Python code
>>> x[0]
2
>>>x[3]
4
```

## 14.17 e、pi、log和log10

值 `e` (2.71828) 和 `pi` (3.14159265) 是两个常用的值。这两个值可以在 `math` 模块中找到，如下所示。

```
>>> import math
>>> math.e
2.718281828459045
>>> math.pi
3.141592653589793
```

另外两对函数：`log()` 与 `exp()`，以及 `log10()` 与 `10**n`，如下所示。

```
>>> a=math.log(5)
>>> a
1.6094379124341003
>>> exp(a)
4.999999999999999
```

第二对是 `log10()` 与 `10**n`。

```
>>> n=2.9
>>> x=10**n
>>> x
794.3282347242813
>>> log10(x)
2.9
```

## 14.18 print()和type()函数

`print()` 函数可用于打印我们的值或其他对象。一个例子如下所示。

```
>>> import math
>>> print("e=",math.e)
e= 2.718281828459045
```

回想一下，在R语言中，我们有一个名为 `typeof()` 的函数，可用于查找变量或对象的类型。对于Python，我们有一个名为 `type()` 的函数，如下所示。

```
>>> x=10
>>> type(x)
<class 'int'>
>>> r=0.123
>>> type(r)
<class 'float'>
>>> name="John"
>>> type(name)
<class 'str'>
```

## 14.19 下划线 (`_`)：上一个表达式

下划线 `_` 用于表示上一个对象，如下所示。

```
>>>
>>> 10
10
>>> _
10
```

## 14.20 字符串变量及其连接

与R语言类似，一对双引号和单引号都可以用来定义字符串变量，如下所示。

```
>>> x="I love "
>>> y='apple'
>>> x+y
'I love apple'
```

## 14.21 .upper()和.lower()函数

回想一下，在R语言中，我们有一对 `toupper()` 和 `tolower()` 函数。即使我们在Python中有一对类似的函数，我们使用它们的方式也大不相同。假设我们有一个字符串变量 `s`。`s.upper()` 函数会将所有字符转换为大写字母。`s.lower()` 函数则相反。

```
>>> x='Mary'
>>> x.upper()
'MARY'
>>> x.lower()
'mary'
```

另一种方法是，我们可以直接使用 `'Mary'.lower()`，如下所示。

```
>>> 'Mary'.upper()
'MARY'
>>> 'Mary'.lower()
'mary'
```

`strip()` 函数可用于删除前导和尾随空格。

```
>>> " excellent ".strip()
'excellent'
```

## 14.22 字符串相关函数

要找出所有字符串相关函数，我们使用 `dir('')` 或 `dir("")`。

```
>>>print(dir(""))
['__add__', '__class__', '__contains__', '__delattr__', '__dir__',
'__doc__', '__eq__', '__format__', '__ge__', '__getattribute__',
'__getitem__', '__getnewargs__', '__gt__', '__hash__', '__init__',
'__init_subclass__', '__iter__', '__le__', '__len__', '__lt__',
'__mod__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__',
'__repr__', '__rmul__', '__rmod__', '__setattr__', '__sizeof__',
'__str__', '__subclasshook__', 'capitalize', 'casefold', 'center',
'count', 'encode', 'endswith', 'expandtabs', 'find', 'format',
'format_map', 'index', 'isalnum', 'isalpha', 'isascii', 'isdecimal',
'isdigit', 'isidentifier', 'islower', 'isnumeric', 'isprintable',
'isspace', 'istitle', 'isupper', 'join', 'ljust', 'lower', 'lstrip',
'maketrans', 'partition', 'removeprefix', 'removesuffix', 'replace',
'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip', 'split',
'splitlines', 'startswith', 'strip', 'swapcase', 'title', 'translate',
'upper', 'zfill']
```

在上面的输出中，有一个名为 `translate` 的函数。`help()` 函数可用于查找其相关用法。然而，以下代码将生成错误信息。

```
>>> help(.translate)
  File "<stdin>", line 1
    help(.translate)
          ^
SyntaxError: invalid syntax
```

问题在于，我们必须在给定函数前使用双引号或单引号，例如本例中的 `"".translate` 或 `''.translate`。

```
>>> help(''.translate)
Help on built-in function translate:

translate(table, /) method of builtins.str instance
    Replace each character in the string using the
    given translation table.
```

## 14.23 字符串变量的长度

要查找字符串变量的长度，我们应用 `len()` 函数，如下所示。

```
>>> x='this is great'
>>> len(x)
13
>>>
```

## 14.24 一种特殊的数据类型：元组

对于 Python，元组是一种数据类型或对象。一个元组可以包含多种数据类型，如整数、浮点数、字符串，甚至另一个元组。所有数据项都包含在一对圆括号中：

```
>>> a=('Tom',18)
>>> a[0]
'Tom'
>>> type(a)
<class 'tuple'>
```

一个特殊之处在于，我们无法更改元组的值，如下所示。

```
>>> a[0]='Mary'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
>>>
```

作为对比，我们可以使用一对方括号，如下所示。

```
>>> b=['Tom',18]
>>> type(b)
<class 'list'>
>>> b[0]
'Tom'
>>> b[0]='Mary'
>>> b
['Mary', 18]
>>>
```

## 14.25 help() 函数

对于 R，我们了解到可以使用 `help("mean")` 来查找与特定函数（此处为 mean）相关的更多信息。对于 Python，我们可以使用 `help()` 函数，如下所示。

```
>>> help('max')
Help on built-in function max in module builtins:

max(...)
    max(iterable, *[, default=obj, key=func]) -> value
    max(arg1, arg2, *args, *[, key=func]) -> value

    With a single iterable argument, return its biggest item. The
    default keyword-only argument specifies an object to return if
    the provided iterable is empty.
    With two or more arguments, return the largest argument.
```

`max` 函数是一个内置函数。这里是另一个例子：获取有关 Python `numpy_financial` 模块中包含的 `pv` 函数的更多信息。

```
>>> import numpy_financial as npf
>>> help(npf.pv)
```

`import numpy_financial as npf` 这一行使用短名称 `npf` 加载 Python 模块。在下一章中，我们将用一整章来解释基本概念，例如如何安装 Python 模块以及模型的其他主题。

```
import numpy_financial as npf

help(npf.pv)
Help on function pv in module numpy_financial._financial:

pv(rate, nper, pmt, fv=0, when='end')
    Compute the present value.

    Given:
      * a future value, `fv`
      * an interest `rate` compounded once per period, of which
        there are
      * `nper` total
      * a (fixed) payment, `pmt`, paid either
      * at the beginning ( when = ['begin', 1]) or the end
        ( when = ['end', 0]) of each period
```

第二种方法是使用所谓的帮助子菜单，如下所示。

```
>>> help()

Welcome to Python 3.9's help utility!

If this is your first time using Python, you should definitely check out
the tutorial on the Internet at https://docs.python.org/3.9/tutorial/.

Enter the name of any module, keyword, or topic to get help on writing
Python programs and using Python modules.  To quit this help utility and
return to the interpreter, just type "quit".

To get a list of available modules, keywords, symbols, or topics, type
"modules", "keywords", "symbols", or "topics".  Each module also comes
with a one-line summary of what it does; to list the modules whose name
or summary contain a given string such as "spam", type "modules spam".
```

输入关键词后，我们将看到一个列表。

```
help> keywords

Here is a list of the Python keywords. Enter any keyword to get more help.

False    break      for        not
None     class      from       or
True     continue   global     pass
__peg_parser__ def    if         raise
and      del        import     return
as       in         try
assert   is         while
async    lambda     with
await    finally    nonlocal   yield
```

要退出此帮助模式，我们输入 `quit` 或者在帮助模式下直接按回车键。

```
help> quit

You are now leaving help and returning to the Python interpreter. If you want to ask for help on a particular object directly from the interpreter, you can type "help(object)". Executing "help('string')" has the same effect as typing a particular string at the help> prompt.
```

## 14.26 round() 函数

当输入 `dir()` 时，我们会看到一个名为 `round` 的函数，它可以用来控制数字的精度。

```
>>> round(52.12345)
52
>>> round(52.12345, 3) # keep 3 decimal places
52.123
```

## 14.27 显示多列

当我们的数据集有很多列时，Spyder 只会显示几列。例如，以下数据集的维度为 20,308 列。我们无法在屏幕上完整显示它。使用 `df.head()` 函数打印其前 10 条观测值，我们将得到以下结果。

```
import pandas as pd
path="https://mcdc.missouri.edu/data/sf12010/"
infile=path+"akbgs090.sas7bdat"
x= pd.read_sas(infile, chunksize = 10000000)
#
y = []
for chunk in x:
    y.append(chunk)
#
df= pd.concat(y)
df.head()
```

输出如下所示。

```
df.head()
Out[32]:
   LogRecno  ...  GeoCode  ...  H17Ii20  H17Ii21
0      59.0  ...  b'02013-01598-01090-0001.00-1-R'  ...      0.0      0.0
1      77.0  ...  b'02013-01598-16530-0001.00-1-R'  ...      0.0      0.0
2     153.0  ...  b'02013-01598-24660-0001.00-1-R'  ...      1.0      0.0
3     199.0  ...  b'02013-01598-39410-0001.00-2-R'  ...      0.0      0.0
4     222.0  ...  b'02013-01598-52940-0001.00-2-R'  ...      0.0      0.0

[5 rows x 3420 columns]
```

要查看所有列，我们可以设置选项。

```
import pandas as pd
pd.set_option('display.max_columns', None)
pd.set_option('max_columns', None)
df.head(1)    # just show one line of data
```

底部部分如下所示。

```
   H17Hi10  H17Hi11  H17Hi12  H17Hi13  H17Hi14  H17Hi15  H17Hi16  H17Hi17  \
0      0.0      0.0      0.0      0.0      0.0      0.0      0.0      0.0

   H17Hi18  H17Hi19  H17Hi20  H17Hi21  H17Ii1  H17Ii2  H17Ii3  H17Ii4  H17Ii5  \
0      0.0      0.0      0.0      0.0     2.0     0.0     0.0     0.0     0.0

   H17Ii6  H17Ii7  H17Ii8  H17Ii9  H17Ii10  H17Ii11  H17Ii12  H17Ii13  \
0     0.0     0.0     0.0     0.0      0.0      0.0      2.0      0.0

   H17Ii14  H17Ii15  H17Ii16  H17Ii17  H17Ii18  H17Ii19  H17Ii20  H17Ii21
0      0.0      0.0      0.0      1.0      1.0      0.0      0.0      0.0
```

要恢复默认设置，我们有以下一行 Python 代码。

```
pd.reset_option("max_columns")
```

我们还可以指定行数。

```
import pandas as pd
pd.set_option('display.max_rows', 500)
pd.set_option('display.max_columns', 500)
pd.set_option('display.width', 1000)
```

现在图形默认在“绘图”面板中渲染。要使它们也出现在控制台中，请取消选中“绘图”窗格选项菜单下的“静音内联绘图”。

## 14.28 导入模块的位置

有时，用户可能想知道已加载 Python 模块的位置。一个明显的原因是，他们可能从特定位置直接获取更多有用信息。为此，我们可以使用名为 `sys` 的 Python 模块，如下所示。

```
import sys
for p in sys.path:
    print(p)
```

我们的输出如下所示。不同的用户会得到不同的结果。以下输出是一个示例。

```
C:\Users\pyan\Anaconda3\python39.zip
C:\Users\pyan\Anaconda3\DLLs
C:\Users\pyan\Anaconda3\lib
C:\Users\pyan\Anaconda3
C:\Users\pyan\Anaconda3\lib\site-packages
C:\Users\pyan\Anaconda3\lib\site-packages\locket-0.2.1-py3.9.egg
C:\Users\pyan\Anaconda3\lib\site-packages\win32
C:\Users\pyan\Anaconda3\lib\site-packages\win32\lib
C:\Users\pyan\Anaconda3\lib\site-packages\Pythonwin
C:\Users\pyan\Anaconda3\lib\site-packages\IPython\extensions
C:\Users\pyan\.ipython
```

## 14.29 安装 Python 的第二种方法

本节是可选的。在 http://www.python.org/download，我们将看到以下图像。

![](img/0652452c78b72830466692f6bfd32d0d_436_0.png)

从上图中，我们知道可以选择合适的操作系统。或者，我们只需下载 Python 3.10.4 并安装它。

## 14.30 另一种启动 Python 的方式

本节为可选内容。此处我们假设启动 Python 的第一种方式是通过 Anaconda。从与 Anaconda 相关的章节中，我们看到几个与 Python 3.10 相关的条目。要启动 Python，请点击 Python 3.10 模块。

现在，我们可以在那里输入 Python 代码，如下所示。

```
>>> x=10
>>> x*2+2.5
22.5
```

## 14.31 IDLE 与命令行（控制台）

本节为可选内容。通常，我们有两种启动 Python 的方式：IDLE（IDE (Python 3.9 64-bit)）和命令行 Python 3.9 (64-bit)，如下所示。

对于命令行方式，我们可以在 Microsoft 提供的面向文本行的控制台窗口中运行 Python 交互式程序。该控制台处理按键、鼠标移动和点击。当你按下回车键时，控制台将该行文本发送给正在 `sys.stdin` 上等待输入的 Python。当 Python 处理该行时，它将输出发送到 `sys.stdout` 或 `sys.stderr`。这包括 `>>> ` 和 `... ` 提示符。控制台为你显示这些文本。在 IDLE 和命令行两种情况下，除了 Python 解释器本身之外，还有一些软件处理你与 Python 之间的交互。主要区别如下表所示。

表 14.3 Python IDLE 与 Python 命令行的区别

| 功能 | IDLE | 命令行/控制台 |
| :--- | :--- | :--- |
| 剪切、复制和粘贴 | 正常工作 | 否 |
| 颜色 | 是 | 否 |
| 所有 Unicode BMP（前 64k） | 是 | 受代码页限制 |
| 输入、编辑、发送和检索完整语句 | 是 | 限于物理行 |
| 写入文件 | 是 | 否 |

一个示例如下所示。

## 14.32 通过 Jupyter notebook 启动 Python

本节为可选内容。安装 Anaconda 后，我们在左侧有以下条目。

点击“Jupyter Notebook (Anaconda3)”后，我们得到右侧的上图。根据上述说明，我们将链接复制到浏览器中，如下所示。

假设我们没有任何现有程序需要上传。通过点击 New 并输入以下命令，我们得到下图。

点击运行图标后，我们将得到以下结果。

在本章后面，我们将展示如何加载一个扩展名为 `.ipynb` 的 Jupyter 程序，并将其转换为扩展名为 `.py` 的普通 Python 程序。

## 14.33 为什么有多种方式？

本节为可选内容。似乎如果我们知道一种运行 Python 程序的方式就足够了。在以上章节中，我们介绍了至少四种运行 Python 程序的方式。对于 Python 程序的扩展名，有两种类型：`.py` 或 `.ipynb`。读者和学生应该理解这两种类型有几个原因。我们在 *第 13 章：R 包简介* 中讨论了主要原因：在启动一个新项目之前，最好在 Github 或互联网上搜索一些相关的 R 包或 Python 模块，以及其他相关的 R 或 Python 程序。结果是，我们很有可能会找到两种类型：Python 脚本（扩展名为 `.py`）和/或 Jupyter notebooks（扩展名为 `.ipynb`）。在下一节中，我们将展示如何从一种类型转换为另一种类型。

## 14.34 将 .ipynb 转换为 .py

本节为可选内容。首先，让我们下载一些用 Jupyter notebook 编写的 Python 程序。我们可以在 GitHub 平台 http://github.com 上使用各种关键词搜索，找到一两个用 Jupyter notebook 编写的 Python 程序。例如，如果我们使用关键词“momentum strategy python”，我们可以在 https://github.com/vivianyiny/AITND-Project1-Trading-with-Momentum 找到一个示例。对于 Python 代码，有两种类型：扩展名为 `.py` 或 `.ipynb`。例如，对于 `project_1_starter.IPYNB`，如果我们使用 Spyder 打开它，前几行如下所示。

下面，让我们将 `project_1_starter.IPYNB` 转换为扩展名为 `.py` 的 Python 程序。让我们启动“Anaconda”，如下所示。

点击“Jupyter”后，我们将得到下图。

在上图右侧，点击“Upload”以在 Jupyter Notebook 中加载下载的代码。

点击“File”、“Download As”、Python (.py)，并为其命名。现在，我们可以使用 Spyder 打开它，如下所示。

如果你在下载上述 Jupyter notebook 时遇到困难，你可以在 R 中输入 `.code`，如下所示。

```
> .code
function(){
"
*---------------------------------------*
* .code          functions    short-cut  *
*---------------------------------------*
*                --> .searchCode    .sc   *
*                --> .showCode    .showC  *
*                --> .downloadCode  .dc   *
*---------------------------------------*
* > .code       # back to this menu      *
* > .rpy        # same as the above      *
*---------------------------------------*"
```

然后，我们使用 `.searchCode()` 函数查找代码 ID，并使用 `.downloadCode()` 函数下载它，如下所示。

```
> .searchCode("project")
CODE_ID                     NAME
1  475 c16_26_project_1_starter.ipynb
> setwd("c://temp")
>.downloadCode(475)
# The program's name is
c16_26_project_1_starter.ipynb
# located under the directory: c:/temp
```

## 14.35 R 与 Python 的比较

关于术语，下表显示了 R 和 Python 之间的异同。此表与第 1 章中显示的表格非常相似。

表 14.4 R 与 Python 的异同

| # | R | Python | 相同？ |
|---|---|---|---|
| 1 | 区分大小写 | 区分大小写 | 是 |
| 2 | 通常，空格不起作用 | 很多时候，空格起作用 | 否 |
| 3 | 对齐不重要 | 对齐至关重要 | 否 |
| 5 | +, -, * 和 / 具有其正常含义 | +, -, *, / 具有其正常含义 | 是 |
| 6 | 幂运算：^ 或 ***, 例如 2^3, 和 2***3 | 幂运算：**, 例如 2**3 = 8 | 否 |
| 7 | # 第一种注释 | # 第一种注释 | 是 |
| 8 | “ 第二种注释：一对双引号 “ | 第二种注释：一对三重双引号 “”” 和 “”” | 否 |
| 9 | toupper() 和 tolower() | .upper() 和 .lower() | 否 |
| 10 | 传统概念，如 toupper(“this”) | 点概念，如 “this”.upper() | 否 |
| 11 | 获取有关特定内置函数的更多信息，例如 mean help(‘mean’) 或 ??mean | help() 用于实用功能 | 否 |
| 12 | apropos(‘mean’) | help(“max”) | 否 |
| 13 | 帮助函数，如 help(pv_f) | 例如 help(pv_f) | 是 |

## 14.36 总结

在本章中，我们讨论了三种安装 Python 的方式和三种启动 Python 的方式。此外，我们还讨论了许多基本概念，如赋值、幂函数、所有内置函数以及如何查找有关特定内置函数的更多信息。与 R 一样，Python 区分大小写。另一方面，空格和对齐非常重要。最后，我们展示了如何在 Python 中编写一个简单的函数。

在下一章 *第 15 章：Python 模块* 中，我们将讨论与模块相关的许多基本概念，例如如何导入特定模块、查找所有可用模块、如何列出特定模块中的所有内置函数，以及如何查找有关包和特定函数的相关帮助。我们将展示几种安装各种Python模块和模型依赖。然后，我们将花一些时间讨论几个最常用的Python模块，例如SciPy和NumPy。我们还将讨论如何使用这两个Python模块中嵌入的一些函数。

## 参考文献

- Anaconda个人教程，https://www.anaconda.com/individual-tutorial
- Guru99，2020，https://www.guru99.com/r-vs-python.html
- Python 3.9.0文档，https://docs.python.org/3.9/index.html
- Python括号入门，https://lerner.co.il/2018/06/08/python-parentheses-primer/
- Python教程 — Python 3.9.0文档，https://docs.python.org/3.9/tutorial/index.html
- 参考文献 #1：https://fossbytes.com/best-programming-languages/
- 参考文献 #2：https://www.geeksforgeeks.org/top-10-programming-languages-that-will-rule-in-2021/
- 参考文献 #3：https://www.northeastern.edu/graduate/blog/most-popular-programming-languages/
- 参考文献 #4：https://towardsdatascience.com/top-10-in-demand-programming-languages-to-learn-in-2020-4462eb7d8d3e
- 参考文献 #5：https://insights.dice.com/2021/01/07/top-10-programming-languages-of-2020-included-python-sql/
- Spyder，安装指南，https://docs.spyder-ide.org/current/installation.html
- 50个顶级Python模块列表，https://catswhocode.com/python-modules-list/
- 2021年将主导的10大编程语言，https://www.geeksforgeeks.org/top-10-programming-languages-that-will-rule-in-2021/
- 在Windows上使用Python，https://docs.python.org/3.9/using/windows.html
- 视频（9分44秒），ProgrammingKnowledge2，2020，如何在Windows 10上安装Python 3.8.2，https://www.youtube.com/watch?v=UvcQlPZ8ecA&t=3s
- 视频（24分37秒），CS Dojo，2020，Python初学者教程 #1 - 什么是变量？https://www.youtube.com/watch?v=ZlYd7upQsXY
- 视频（1小时5秒），Mosh，2020，Python教程 - Python初学者，https://www.youtube.com/watch?v=kqtD5dpn9C8
- 视频（v1.8m, s874k, t13m42s），Clever Programmer，2020，2020年无需大学学位即可学习的5大编程语言 https://www.youtube.com/watch?v=tCAt8cEKPDc

## 附录A：第9周，我们执行以下命令行

```
source('http://datayyy.com/rpy/week9.txt')
```

```
*------------------------------------------------------------*
* 数据分析编程          2022 by Yan        *
*------------------------------------------------------------*
* .c1 R基础                       .c14 Python基础       *
* .c2 简单的R函数             .c15 Python模块      *
* .c3 开放数据                                                 *
* .c4 数据输入                                                *
* .c5 简单的数据操作                                  *
* .c6 数据输出                                               *
* .c7 循环，if else，逻辑或，与                              *
* .c8 绘图，图表和动态GIF                                *
* .c9 日期变量，数据框和列表                             *
* .c10 矩阵操作                                      *
* .c11 字符串操作                                      *
* .c12 R包简介                               *
* .c13 Zip，SAS，Pickle，Google Drive                              *
*------------------------------------------------------------*
* >.c15       # 转到第15章                                *
* >.uu        # 转到实用菜单                          *
* >.rpy       # 返回此菜单                               *
*------------------------------------------------------------*
```

## 附录B：第14章内容

```
> .c14
function(i){
" i  第14章：Python基础
-  ----------------------------------------
1  为什么选择Anaconda，其安装和Python安装
2  R、Python和SAS之间的比较
3  如何启动和退出Python？
4  基本规则：对齐等，赋值，从0开始计数
5  [1,2,5] 与 (1,2,5)
6  import math
7  最简单的函数dd()以及如何运行它？
8  从Anaconda安装R并测试它
9  dir()函数和列出嵌入函数
10  两种类型的注释
11  e，pi和log10
12  字符串变量和.upper()与.lower()
13  打印所有列
14  from math import sqrt
15  键盘快捷键
16  IDLE（Python GUI）
17  无法启动Spyder
18  无法启动Spyder（2）
19  视频
20  链接
21  R与Python的比较

示例 #1:>.c14    # 查看上述列表
示例 #2:>.c14(1) # 查看第1个解释
```

## 练习

- 14.1  我们可以从哪里下载Python？
- 14.2  我们有多少种方式可以下载和安装Python？
- 14.3  我们有多少种方式可以启动Python？
- 14.4  Python区分大小写吗？
- 14.5  Spyder有多少个窗口（面板）？
- 14.6  我们如何找到Python的版本？
- 14.7  我们如何启动不同版本的Python？
- 14.8  对齐对R重要吗？Python呢？
- 14.9  空格在R和Python中起作用吗？
- 14.10  假设我们有以下一行Python代码。x是一个元组吗？
    >>>x=(1)
- 14.11  Python的版本重要吗？
- 14.12  Python的主页是什么？
- 14.13  编写一个函数来估算圆的面积。公式如下，其中r是半径。然后使用该函数估算直径为5（d=2*r）的圆的面积。
    S=π*r²
- 14.14  你如何找到与特定Python函数相关的示例？
- 14.15  你如何启动Python的帮助函数？
- 14.16  如何在你的电脑上找到Python的位置？
- 14.17  我们如何定义一个元组？是否可以更改元组的值？
- 14.18  pow()是一个内置函数吗？我们如何使用它？
- 14.19  我们如何找到所有内置函数？有多少个内置函数？
- 14.20  当我们估算三的平方根时，应该使用哪个Python函数？
- 14.21  我们如何找到计算机的分辨率？
- 14.22  upper()函数是内置函数吗？你如何找到它的用法？
- 14.23  我们如何调试Python程序？
- 14.24  输入变量的默认值是什么？使用默认输入值有哪些优点和缺点？
- 14.25  为什么我们应该为代码使用注释？有多少种类型的注释？
- 14.26  __builtins__是什么意思？注意builtins前后各有两个下划线。
    - a) __builtins__中包含多少个项目？
    - b) 解释int()函数并展示2个示例。
    - c) 解释pow()函数并展示2个示例。
- 14.27  你如何找到与特定函数（如round）相关的有用信息和一些示例？
- 14.28  我们可以使用哪个Python函数来估算7的平方根？
- 14.29  我们如何使用Python连接两个字符串？
- 14.30  对于我们自己添加了注释的函数，当应用help()函数时，它们有区别吗？
- 14.31  我们如何使用help()函数来获取Python numpy_financial模块中嵌入的npv函数的帮助？
- 14.32  假设数据集x有许多列。如果我们输入x.head()，我们会看到什么？我们如何显示x的所有列？

### ---- R与Python的比较 ----------------

- 14.33  R和Python有多少种类型的注释？
- 14.34  像R一样，我们可以在Python中使用<-、=和->将10赋值给x吗？
- 14.35  对于R，我们可以将一个值（例如10）赋给一个新变量。对于Python，我们可以做同样的事情吗？
- 14.36  R有一个名为`toupper()`的函数。类似地，Python有一个点函数`.upper()`。为什么我们称它为点upper()函数？这两个函数的用法有什么区别？
- 14.37  在缺失值（缺失代码）方面，R和Python有什么区别？
- 14.38  在检查变量是否有缺失值时，R和Python使用的函数是什么？
- 14.39  假设我们有一个10行的程序。R和Python之间有什么区别，使得底层软件知道这10行属于这个函数？

## 第15章

## PYTHON模块

### 引言

对于本书/课程中与R相关的前半部分，我们解释了许多基本概念，例如如何为新变量赋值、如何输入和操作数据以及输出结果。然后，我们解释了与R包相关的所有概念和功能。对于Python，我们将颠倒这个顺序，并在非常早期的阶段讨论Python模块，这些模块等同于R包。我们采用不同策略有两个原因。首先，在学习R之后，我们已经具备了足够的编程知识，例如循环、逻辑条件和其他问题。这些概念和逻辑在R和Python中非常相似。第二个原因是我们刚刚完成了*第12章：R包简介*。希望读者和学生对许多相关概念仍然记忆犹新；即，读者和学生可以将这两章放在一起进行比较。

在本章中，我们将讨论几种安装Python模块的方法、查找Python模块中嵌入的所有函数、如何查找我们计算机上安装的所有Python模块，以及查找特定函数（例如`numpy_financial`模块中包含的`pv`函数）的详细输入列表。特别是，将涵盖以下主题：

- 什么是Python模块？
- 安装Python模块的几种方法
- `numpy`、`pandas`和`matplotlib`模块简介
- 列出Python模块中包含的函数
- 查找函数的帮助
- 如何查找所有可用的Python模块
- 模块之间的依赖关系
- 列出已安装的Python模块

## 15.1 简介

Python 模块与 R 包非常相似。模块允许用户围绕一个主题来逻辑地组织他们的 Python 程序。从某种意义上说，将相关的程序分组到一个模块中，可以使代码更易于理解和应用。对于与 R 相关的章节，我们解释过，在积累了足够的 R 知识后，我们应该专注于 R 包；对于 Python 也是如此。未来，在确定了一个好的研究课题后，我们应该寻找一些合适的 R 包、Python 模块、GitHub 上的合适程序，以及用 R 和/或 Python 编写的相关程序。

## 15.2 学习 Python 模块的五个目标

与 R 一样，学习 Python 模块的五项任务列在下表中。请注意，相同的表格已在第 12 章：R 包简介中呈现。

表 15.1：学习 Python 模块的五项任务

| 任务 | 说明 |
| :--- | :--- |
| 1 | 我们从哪里可以找到可用的 Python 模块列表？ |
| 2 | 如何安装 Python 模块？ |
| 3 | 如何加载一个预装的 Python 模块？ |
| 4 | 如何列出已加载 Python 模块中包含的所有函数？ |
| 5 | 如何查找已加载 Python 模块中某个特定函数的相关信息？ |

## 15.3 import 函数

假设我们对数学函数感兴趣。因此，我们可以使用一个名为 `math` 的 Python 模块。在下面的代码中，我们首先加载该模块，然后使用其包含的 `sqrt()` 函数计算 5 的平方根。

```
>>>import math
>>>math.sqrt(5)
2.23606797749979
```

在上面的例子中，我们在数学函数前使用 `math` 作为前导词。要加载 `math` 模块，我们可以使用更简单的形式，例如只用字母 `m`，如下所示。

```
>>>import math as m
>>>m.sqrt(5)
2.23606797749979
```

要查找 `math` 模块中包含的所有内置函数，我们使用 `dir()` 函数。

```
>>>import math
>>>a=dir(math)
>>>print(a)
['__doc__', '__loader__', '__name__', '__package__', '__spec__',
'acos', 'acosh', 'asin', 'asinh', 'atan', 'atan2', 'atanh',
'ceil', 'comb', 'copysign', 'cos', 'cosh', 'degrees', 'dist',
'e', 'erf', 'erfc', 'exp', 'expm1', 'fabs', 'factorial',
'floor', 'fmod', 'frexp', 'fsum', 'gamma', 'gcd', 'hypot',
'inf', 'isclose', 'isfinite', 'isinf', 'isnan', 'isqrt',
'lcm', 'ldexp', 'lgamma', 'log', 'log10', 'log1p', 'log2',
'modf', 'nan', 'nextafter', 'perm', 'pi', 'pow', 'prod',
'radians', 'remainder', 'sin', 'sinh', 'sqrt', 'tan',
'tanh', 'tau', 'trunc', 'ulp']
```

要查找与 `log10()` 相关的信息，我们使用 `help()` 函数，如下所示。

```
>>>import math
>>>help(math.log10)
Help on built-in function log in module math:
log(...)
    log(x, [base=math.e])
    Return the logarithm of x to the given base.
    If the base not specified, returns the natural
    logarithm (base e) of x.
```

根据上述解释，我们可以轻松地应用该函数。

```
>>>import math as m
>>>m.log10(5)
Out[14]: 0.6989700043360189
```

## 15.4 "import math" 与 "from math import *"

为了让我们的程序更简单一些，初学者可以使用 `from math import *` 来使所有内置函数直接可用。让我们以 `sqrt()` 函数为例：当使用 `import math` 时，我们必须使用 `math.sqrt(5)`。另一方面，如果我们使用 `from math import *` 使所有函数可用，我们只需使用 `sqrt(5)`，如下所示。

```
>>> from math import *
>>> sqrt(5)
2.23606797749979
```

要列出所有函数，我们可以应用 `dir()` 函数。

```
>>>from math import *
>>>x=dir()
>>> print(x)
['__builtins__', '__doc__', '__file__', '__loader__', '__name__',
'__nonzero__', '__package__', '__spec__', 'acos', 'acosh', 'asin',
'asinh', 'atan', 'atan2', 'atanh', 'ceil', 'comb', 'copysign',
'cos', 'cosh', 'degrees', 'dist', 'e', 'erf', 'erfc', 'exp',
'expm1', 'fabs', 'factorial', 'floor', 'fmod', 'frexp', 'fsum',
'gamma', 'gcd', 'hypot', 'inf', 'isclose', 'isfinite', 'isinf',
'isnan', 'isqrt', 'lcm', 'ldexp', 'lgamma', 'log', 'log10',
'log1p', 'log2', 'modf', 'nan', 'nextafter', 'perm', 'pi', 'pow',
'prod', 'radians', 'remainder', 'sin', 'sinh', 'sqrt', 'tan',
'tanh', 'tau', 'trunc', 'ulp']
```

现在，我们可以直接调用这些函数或常量值，例如 `pi` 和 `e`。

```
>>>e
Out[15] 2.718281828459045
>>> pi
Out[16]: 3.141592653589793
```

另一方面，如果我们只执行了 `from math import *`，那么 `math.e` 是未定义的。由于我们没有定义 `math`，所以它不可用，如下所示。

```
>>>math.e
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'math' is not defined
```

这里是另一个例子：调用 `remainder` 函数。

```
>>>help(remainder)
Help on built-in function remainder in module math:
remainder(x, y, /)
    Difference between x and the closest integer
    multiple of y.

    Return x - n*y where n*y is the closest integer
    multiple of y.
```

在 `x` 恰好位于两个 `y` 的倍数中间的情况下，将使用最接近的偶数值 `n`。结果总是精确的。

```
>>>remainder(10,5)
Out[105]: 0.0
>>>remainder(11,5)
Out[106]: 1.0
```

需要提醒的是：这种方法，`from math import *`，只适合初学者。换句话说，对于有经验的用户来说，使用 `from math import *` 并不是一个好主意，原因有几个。首先，如果直接使用某些函数，其他潜在用户可能不知道使用了哪个 Python 模块或你的函数来自哪里。其次，与他人共享代码很困难。第三，为一些最常用的 Python 模块使用约定的缩写是一个很好的主意，例如 `np` 代表 numpy，`sp` 代表 scipy，`npf` 代表 numpy_financial，`yf` 代表 yfinance (Yahoo!Finance)，`pd` 代表 pandas。

## 15.5 显示所有已安装的模块

要显示我们计算机上所有已安装的 Python 模块，我们可以使用 `help()` 函数。

```
>>>help("modules")
```

Crypto conda_package_handling nbclassic sortedcollections
Cython conda_token nbclient sortedcontainers
IPython conda_verify nbconvert soupsieve
OpenSSL configparser nbformat speech_recognition
PIL contextlib nest_asyncio sphinx
PyPDF2 contextlib2 netbios sphinx_rtd_theme
PyQt5 contextvars netrc sphinxcontrib
PySimpleGUI cookiecutter networkx spyder
TBB copy nltk spyder_kernels
__future__ copyreg nntplib sqlalchemy
_aix_support crypt nose sqlite3
_ast csv notebook sre_compile
_asyncio ctypes nt sre_constants
_bisect curl ntpath sre_parse
ntsecuritycon ssl

为节省空间，上面只显示了前几行。最后几行如下所示。

424 第 15 章

```
conda multitasking snowballstemmer zoneinfo
conda_build munkres socket zope
conda_content_trust mypy_extensions socketserver
conda_env nacl socks
conda_pack navigator_updater sockshandler
```

输入任何模块名称以获取更多帮助。或者，输入 "modules spam" 来搜索名称或摘要中包含字符串 "spam" 的模块。

## 15.6 Anaconda 命令行

安装 Anaconda 后，以下条目将可用。

![](img/0652452c78b72830466692f6bfd32d0d_454_0.png)

带有 "Prompt" 字样的条目是命令行，类似于 DOS 窗口。当我们计划安装各种 Python 模块时，它们很有用。例如，点击 "Anaconda Prompt (Anaconda3)" 后，我们将看到以下窗口。

![](img/0652452c78b72830466692f6bfd32d0d_454_1.png)

## 15.7 安装 Python 模块的第一种方法

要安装各种 Python 模块，第一种方法是使用 `pip` 函数。首先，我们启动 Anaconda 命令行。然后我们可以使用 `pip` 函数来安装各种 Python 模块。例如，要安装 `numpy_financial`，我们使用 `pip install numpy_financial`。

```
>pip install numpy_financial
```

相关图片如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_455_0.png)

下表列出了许多相关函数。

表 15.2 一些 pip 命令列表

| 命令 | 描述 |
|---|---|
| pip install pandas | Pandas：Python 模块 |
| pip install numpy | 安装 numpy 模块 |
| pip install numpy_financial | numpy_financial 用于金融 |
| pip update numpy | 更新 numpy 模块 |

要查找与 `pip` 函数相关的所有函数，我们使用以下命令。

```
>pip help
```

输出的顶部部分如下所示。

```
(base) C:\Users\pyan>pip help
Usage:
  pip <command> [options]
Commands:
  install    Install packages.
  download   Download packages.
  uninstall  Uninstall packages.
  freeze     Output installed packages in requirements format.
  list       List installed packages.
  show       Show information about installed packages.
  check      Verify installed packages have compatible dependencies.
  config     Manage local and global configuration.
  search     Search PyPI for packages.
  cache      Inspect and manage pip's wheel cache.
  index      Inspect information available from package indexes.
  wheel      Build wheels from your requirements.
  hash       Compute hashes of package archives.
  completion A helper command used for command completion.
  debug      Show information useful for debugging.
  help       Show help for commands.
```

## 15.8 安装 Python 模块的第二种方法

要安装各种 Python 模块，第二种方法是使用名为 `conda()` 的函数。首先，我们启动 Anaconda Prompt 命令行。例如，要安装 Python 的 pandas 模块，我们使用以下命令。

```
>conda install pandas
```

相关图片如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_456_0.png)

下表列出了许多相关命令。

表 15.3 几个 conda 命令列表

| 命令 | 描述 |
| :--- | :--- |
| conda install scipy | 安装 scipy 模块 |
| conda update python | 更新 python |
| conda update conda | 更新 conda 本身 |
| conda list | 列出活动环境中的包 |
| conda update scipy | 更新 scipy 模块 |
| conda search scipy --info | 获取更多信息 |
| conda remove numpy | 移除特定模块 |

要查找与 conda 功能相关的帮助，我们执行以下命令行。

```
>conda -h

(base) C:\Users\pyan>conda -h
usage: conda-script.py [-h] [-V] command ...
conda is a tool for managing and deploying applications,environments/packages.
Options:
positional arguments:
  command
  clean     Remove unused packages and caches.
  compare   Compare packages between conda environments.
  config    Modify configuration values in .condarc. This is modeled
            after the git config command. Writes to the
            user .condarc file (C:\Users\pyan\.condarc) by default.
  create    Create a new conda environment from a list of specified packages.
  help      Displays a list of available conda commands and their help strings.
  info      Display information about current conda install.
  init      Initialize conda for shell interaction. [Experimental]
  install   Installs a list of packages into a specified conda environment.
  list      List linked packages in a conda environment.
  package   Low-level conda package utility. (EXPERIMENTAL)
  remove    Remove a list of packages from a specified conda environment.
  uninstall Alias for conda remove.
  run       Run an executable in a conda environment. [Experimental]
  search    Search for packages and display associated information.
            The input is a MatchSpec, a query language
            for conda packages. See examples below.
  update    Updates conda packages to the latest compatible version.
  upgrade   Alias for conda update.
```

要列出 Anaconda.com 上所有可用的 Python 包，我们使用以下命令。

conda list

## 15.9 安装 Python 模块的第三种方法

本节是可选的。第三种方法是使用 DOS 窗口。首先，我们启动一个 DOS 窗口，然后执行以下命令行。

```
>python -m pip install -U pip numpy
```

如果我们看到以下错误消息，则表明 python.exe 无法访问。

![](img/0652452c78b72830466692f6bfd32d0d_457_0.png)

有两种方法可以解决此问题。第一种方法，我们找到 python.exe 的位置。

![](img/0652452c78b72830466692f6bfd32d0d_457_1.png)

根据上图（黑框上方的行），我们知道 python.exe 位于 c:\Users\pyan\Anaconda3\ 下。以下命令将有效。

```
C:\Users\pyan\Anaconda3>python -m pip install -U pip numpy
```

显然，如果我们能从任何目录访问文件 python.exe，将会非常方便。第二种方法是将我们的路径 c:\Users\pyan\Anaconda3\ 添加到现有的 PATH 中。对于 Windows，我们输入 'cmd' 启动 DOS 命令，然后输入 path，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_457_2.png)

请注意，不同的用户肯定会得到不同的输出。要将我们的路径添加到路径文件中，我们执行以下命令。

```
set PATH=%PATH%;C:\your\path\here\
```

%PATH% 部分扩展了 PATH 的当前值，然后 ;C:\your\path\here\ 被连接到它。这两部分将成为新的 PATH。由于我们的路径如上所示是 c:\Users\pyan\Anaconda3\，我们可以执行以下命令。

```
set PATH=%PATH%; c:\Users\pyan\Anaconda3\
```

执行上述命令后的效果如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_458_0.png)

现在，我们可以从任何 DOS 目录安装 Python 模块。

## 15.10 Mac 用户：安装 Python 模块

本节仅适用于 Mac 用户。对于 Mac 用户，与终端相关的知识对于安装各种 Python 模块非常有帮助。要启动终端，即命令行，请选择“终端图像”，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_458_1.png)

或者，我们转到实用程序文件夹以查找终端图标。要安装 Python 模块，我们有以下三个步骤。

- 步骤 1：启动终端
- 步骤 2：安装 pip 功能
- 步骤 3：输入：pip install numpy_financial

对于步骤 2，如果 pip 功能尚未预装，我们将其安装。下面每个命令行前面的美元符号 $ 是终端的提示符。它非常类似于 R 的 > 和 Python 的 >>>。

```
$sudo easy_install pip
```

之后，我们可以安装各种 Python 模块。下面以 numpy Python 模块为例。

```
$pip install numpy
```

## 15.11 numpy 简介

最重要的 Python 模块之一是 numpy。要使用它，我们必须先导入它（参见下面显示的第一行）。为了使用简短的名称，我们使用 np，尽管也可以使用不同的名称。对于许多最常用的模块，使用约定名称是一个好主意，例如 numpy 使用 np，scipy 使用 sp。

```
>>>import numpy as np
>>>x=dir(np)
>>>len(x)
613
```

在上面的命令中，我们知道 numpy 模块中包含 613 个函数。或者，我们可以使用 numpy.shape() 函数。

```
>>>np.shape(x)
Out[7]: (613,)
```

由于我们有 613 个函数，如果全部打印出来会很难查看。相反，我们可以只查看所有函数的一小部分。例如，我们可以使用 x[0:40] 查看前 41 个函数。回想一下，Python 的计数从 0 开始。为了使我们的输出更具可读性，我们可以使用 numpy.transpose() 函数，如下所示。

```
np.transpose(x[0:40])
Out[11]:
array(['ALLOW_THREADS', 'AxisError', 'BUFSIZE', 'Bytes0', 'CLIP',
       'ComplexWarning', 'DataSource', 'Datetime64', 'ERR_CALL',
       'ERR_DEFAULT', 'ERR_IGNORE', 'ERR_LOG', 'ERR_PRINT', 'ERR_RAISE',
       'ERR_WARN', 'FLOATING_POINT_SUPPORT', 'FPE_DIVIDEBYZERO',
       'FPE_INVALID', 'FPE_OVERFLOW', 'FPE_UNDERFLOW', 'False_', 'Inf',
       'Infinity', 'MAXDIMS', 'MAY_SHARE_BOUNDS', 'MAY_SHARE_EXACT',
       'MachAr', 'ModuleDeprecationWarning', 'NAN', 'NINF', 'NZERO',
       'NaN', 'PINF', 'PZERO', 'RAISE', 'RankWarning',
       'SHIFT_DIVIDEBYZERO', 'SHIFT_INVALID', 'SHIFT_OVERFLOW',
       'SHIFT_UNDERFLOW'], dtype='<U24')
```

## 15.12 numpy_financial 简介

我们可以使用以下命令安装 numpy_financial Python 模块。

430 第 15 章

```
>pip install numpy_financial  # Anaconda Shell
>conda install numpy_financial #
$pip install numpy_financial  # Mac terminal
```

下面，我们加载模块并打印模块中包含的所有函数。

```
>>>import numpy_financial as npf
>>>x=dir(npf)
>>>print(x)
['__builtins__', '__cached__', '__doc__', '__file__',
'__loader__', '__name__', '__package__', '__path__',
'__spec__', '__version__', '_financial', 'fv', 'ipmt',
'irr', 'mirr', 'nper', 'npv', 'pmt', 'ppmt', 'pv',
'rate']
```

这些函数，例如 fv()、irr()、nper()、npv()、pmt()、pv() 和 rate() 函数，模拟了相应的 Excel 函数。如果年贴现率为 5%，5 年后收到的 200 美元的现值是多少？根据 Excel，我们得到以下结果。

![](img/0652452c78b72830466692f6bfd32d0d_460_0.png)

上图表明单元格 D1 有一个红色的值 $78.35，并且在一对括号内。根据 Excel 的惯例，红色值或括号内的值表示负值。调用 pv() 函数后，正（负）未来值将导致负（正）现值。对于 Python，可以使用 numpy_financial.pv() 函数计算给定未来值和贴现率的现值，如下所示。

```
>>>fv=100
>>>rate=0.05
>>>n=5
>>>import numpy_financial as npf
>>>npf.pv(rate,n,0,fv)
Out[12]: -78.35261664684589
```

numpy_financial.pv() 函数模拟了 Excel 的 pv() 函数。这就是为什么我们得到一个负值，因为 fv 是正的（fv=100）。

## 15.13 pandas 简介

pandas Python 模块对于数据操作非常有用。在*第 19 章，使用 Python 进行数据操作*中，我们将更详细地讨论这个出色的模块。下面，我们仅通过使用该模块展示几个示例。第一个示例中，我们读取一个远程 pickle（Python）数据集，如下所示。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_pickle/ "
>>>infile=path+"ff3Monthly.pickle"
>>>x=pd.read_pickle(infile)
>>>x.head()
Out[13]:
```

| DATE | MKT_RF | SMB | HML | RF |
|---|---|---|---|---|
| 1926-07-01 | 0.0296 | -0.023 | -0.0287 | 0.0022 |
| 1926-08-01 | 0.0264 | -0.014 | 0.0419 | 0.0025 |
| 1926-09-01 | 0.0036 | -0.0132 | 0.0001 | 0.0023 |
| 1926-10-01 | -0.0324 | 0.0004 | 0.0051 | 0.0032 |
| 1926-11-01 | 0.0253 | -0.002 | -0.0035 | 0.0031 |

第二个示例中，我们读取一个远程 SAS 数据集。下面，我们读取美国人口普查 2010 SAS 数据集。位置在 https://mcdc.missouri.edu/data/sf12010/。

```python
>>>import pandas as pd
>>>path="https://mcdc.missouri.edu/data/sf12010/"
>>>file="nybgs090.sas7bdat"
>>>infile=path+file
>>>x=pd.read_sas(infile)
>>>x.head()
Out[4]:
```

| LogRecno | GeoCode | ... | H17Ii20 | H17Ii21 |
|---|---|---|---|---|
| 0 | 59.0 | b'36001-01000-01000-0001.00-1-U' | ... | 4.0 | 0.0 |
| 1 | 122.0 | b'36001-01000-01000-0001.00-2-U' | ... | 5.0 | 2.0 |
| 2 | 137.0 | b'36001-01000-01000-0002.00-1-U' | ... | 2.0 | 0.0 |
| 3 | 190.0 | b'36001-01000-01000-0002.00-2-U' | ... | 4.0 | 1.0 |
| 4 | 202.0 | b'36001-01000-01000-0002.00-3-U' | ... | 0.0 | 0.0 |

[5 行 x 3420 列]

## 15.14 matplotlib 简介

matplotlib Python 模块用于生成各种类型的图形和图表。目前，下面仅给出一个简单的示例。在*第 20 章：使用 Python 绘制简单图形和图表*中，我们将提供更多解释。

```python
>>>import matplotlib.pyplot as plt
>>>plt.plot([1,2,3,10])
>>>plt.xlabel("x- axis")        # 添加 x 轴标签
>>>plt.ylabel("values")        # 添加 y 轴标签
>>>plt.title("Graph")          # 添加标题
>>>plt.show()
```

相关图形如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_462_0.png)

## 15.15 已弃用的函数

Python 是一门不断发展的语言。因此，许多模块和函数可能会被修改、更名、更改属性，甚至从一个模块移动到另一个模块。让我们以 `pv()` 函数为例。

```python
>>>import numpy as np
>>>help('np.pv')

help(np.pv)
Help on function _expired in module numpy:
_expired(*args, **kwds)

C:\Users\pyan\AppData\Local\Temp\ipykernel_10244/2941998440.py:1:
DeprecationWarning: In accordance with NEP 32, the function pv
was removed from NumPy version 1.20. A replacement for this
function is available in the numpy_financial library:
https://pypi.org/project/numpy-financial
help(np.pv)
```

上述语句告诉我们，将来我们应该使用 `numpy_financial.pv()` 代替。根据上述信息，我们有以下代码。

```python
>>>import numpy_financial as npf
>>>help(npf.pv)       # 仅显示几行
Help on function pv in module
numpy_financial._financial:
pv(rate, nper, pmt, fv=0, when='end')
    Compute the present value.
>>> npf.pv(0.1,1,0,100)
Out[12]: -90.9090909090909
```

## 15.16 Python 模块的文档

如前一章所述，对于安装 Python 的方法 I，我们可以使用“Python”搜索相关条目。点击 Python 3.10 Module Docs 后，我们将看到以下图像。为节省空间，仅显示顶部部分。

![](img/0652452c78b72830466692f6bfd32d0d_463_0.png)

例如，我们对 Python math 模块感兴趣。点击它后，我们将看到以下图像（同样，下面仅显示顶部部分）。

434

第 15 章

```
Python 3.10.4 [tags/v3.10.4:9d38120, MSC v.1929 64 bit (AMD64)]
Windows-10
Module Index : Topics : Keywords

math            index (built-in)
This module provides access to the mathematical functions
defined by the C standard.

Functions
acos(x, /)
    Return the arc cosine (measured in radians) of x.
    The result is between 0 and pi.
acosh(x, /)
    Return the inverse hyperbolic cosine of x.
asin(x, /)
    Return the arc sine (measured in radians) of x.
    The result is between -pi/2 and pi/2.
```

## 15.17 将帮助内容保存到文本文件

本节是可选的。当使用 `help()` 函数后屏幕上显示太多行时，将它们保存到输出文件是一个好主意。为此，我们有以下 Python 程序。

```python
def help2file(outFile, helpPhrase):
    """objective: output help to a file
        Example1:help2file("re.txt","re")
        Example2:input2="modules pandas"
                help2file("pandas.txt",input2)
    """
    import sys
    import pydoc
    f = open(outFile, 'w')
    sys.stdout = f
    pydoc.help(helpPhrase)
    f.close()
    sys.stdout = sys.__stdout__
    return
```

对于示例 `help("modules")`，我们可以应用上述函数。

```python
>>>help2file("c://temp/modules.txt","modules")
```

输出文件 `modules.txt` 的前几行如下所示。

Please wait a moment while I gather a list of all available modules...

+   Crypto
conda_token
nbclient
soupsieve
Cython
conda_verify
nbconvert
speech_recognition
IPython
conf
nbformat
sphinx
OpenSSL
configparser
nest_asyncio
sphinx_rtd_theme
PIL
contextlib
netbios
sphinxcontrib
PyPDF2
contextlib2
netrc
sphinxify
PyQt5
contextvars
networkx
sphinxthread
PySimpleGUI
cookiecutter
nltk
spyder

另一个示例是查找所有包含短语“pandas”的函数，如下所示。

```python
>>>help2file("pandas.txt","pandas")
```

输出文件的顶部部分如下所示。

```
Help on package pandas:

NAME
    pandas

DESCRIPTION
    pandas - a powerful data analysis and manipulation library for Python
    ================================================================

    **pandas** is a Python package providing fast, flexible, and expressive data
    structures designed to make working with "relational" or "labeled" data both
    easy and intuitive. It aims to be the fundamental high-level building block for
    doing practical, **real world** data analysis in Python. Additionally, it has
    the broader goal of becoming **the most powerful and flexible open source data
    analysis / manipulation tool available in any language**. It is already well on
    its way toward this goal.
```

## 15.18 我们机器上的模块位置

对于 Anaconda，我们可以找到 Python 模块在我们机器上的位置。例如，在我们的案例中，位置是 `C:\Users\pyan\Anaconda3\Lib\site-packages`。前几个模块如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_465_0.png)

从这些目录和子目录中，我们可以找到许多有用的信息。

## 15.19 更新 Spyder

要更新 Spyder，我们执行以下代码。

```bash
>conda update spyder
```

相关图像如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_466_0.png)

## 15.20 .searchPythonModules()

如前所述，在确定具体研究主题后，搜索一些合适的 R 包、Python 模块以及 GitHub 平台上用 R 和/或 Python 编写的程序是一个好主意。为此，我们生成了两个搜索函数，称为 `.searchRpackages()` 和 `.searchPythonModules()`。我们在本书前半部分讨论了前者。搜索 Python 模块的一个示例如下所示。

```python
> .searchPythonModules("data")
 PACKAGE NAME
1 dataclasses Generate special methods on user-defined classes.
2 unicodedata Access the Unicode Database.
```

## 15.21 模型依赖

一个新的 Python 模块可能会使用其他包/模块中包含的一些现有函数或过程。这样做的目的是节省时间和精力（即，不重复造轮子）。这称为包或模块依赖。简而言之，这个模型依赖于其他模块。对于大多数用户来说，这不是一个重要问题；当更新一个模块时，其他相关模块通常会同时更新。要查找 Python 模块 `numpy` 的依赖项，我们使用以下命令。

conda search numpy --info

根据下方显示的输出，我们知道该模块的版本是1.9.3，并且它依赖于4个模块。此外，某些模块存在版本问题。例如，对于`icc_rt`模块，其版本应大于或等于13.1.6，且Python版本应在2.7到2.8之间。

```
(base) C:\Users\pyan>conda search numpy --info
Loading channels: done
numpy 1.9.3 py27he0c0ee4_6
-------------------------
file name   : numpy-1.9.3-py27he0c0ee4_6.conda
name        : numpy
version     : 1.9.3
build       : py27he0c0ee4_6
build number: 6
size        : 110 KB
license     : BSD 3-Clause
subdir      : win-64
url         : https://repo.anaconda.com/pkgs/main/win-64/numpy-1.9.3-py27he0c0ee4_6.conda
md5         : 92c2114215d9db0e814d15fc1052f
timestamp   : 2018-06-30 17:40:54 UTC
dependencies:
  - icc_rt >=13.1.6
  - mkl-service 1.9.3 py27h0bb1d87_6
  - python >=2.7,<2.8.0a0
  - vc 9.*
```

以下是同一输出的另一部分。

```
numpy 1.9.3 py35h0e52b17_2
-------------------------
file name   : numpy-1.9.3-py35h0e52b17_2.conda
name        : numpy
version     : 1.9.3
build       : py35h0e52b17_2
build number: 2
size        : 2.5 MB
license     : BSD 3-Clause
subdir      : win-64
url         : https://repo.anaconda.com/pkgs/main/win-64/numpy-1.9.3-py35h0e52b17_2.conda
md5         : f26fa6d3ba50a3291a438fa862bf3484
timestamp   : 2017-09-19 23:21:22 UTC
dependencies:
  - icc_rt >=16.0.4
  - mkl 2018.0.3 2018.0.4
  - python >=3.5,<3.6.0a0
  - vc 14.*
  - blas * mkl
```

以下是Spyder依赖项的另一个示例。启动Spyder，点击菜单栏上的“帮助”，然后点击“依赖项...”，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_467_0.png)

## 15.22 导出某一章节的所有程序

为了帮助学生学习本书/课程，我们编写了超过1000个程序。为了便于搜索和下载，我们开发了两个名为`.searchCode()`和`.downloadCode()`的函数。前者用于查找`CODE_ID`，后者用于下载给定`CODE_ID`的代码。下面是一个示例。

```
> .searchCode(1)
CODE_ID NAME
1 1 c01_1_assignment.R.txt
2 2 c01_10_scan_function.R.txt
3 3 c01_11_read_table_from_clipboard.R.txt
4 4 c01_12_from_clipboard_with_header.R.txt
5 5 c01_13_some_creating_functions.R.txt
6 6 c01_14_finding_help.R.txt
7 7 c01_15_apropos_function.R.txt
8 8 c01_16_nLetterFunctions.R.txt
9 9 c01_17_precision.R.txt
10 10 c01_18_matrix.R.txt
11 11 c01_19_rename_all_files.R.txt
12 12 c01_2_comments.R.txt
13 13 c01_20_comparison_R_Python.txt
14 14 c01_3_caseSensitive.R.txt
15 15 c01_4_semi_colon.R.txt
16 16 c01_5_finding_R.R.txt
17 17 c01_6_fractions.R.txt
18 18 c01_7_ls_rm_functions.R.txt
19 19 c01_8_print_cat_functions.R.txt
20 20 c01_9_seq_function.R.txt
```

为节省空间，仅显示了前2条和后2条记录。要下载特定代码，我们使用第二个函数。

```
> setwd("c://temp")
> .downloadCode(11)
# The program's name is
c01_19_rename_all_files.R.txt
# located under the directory: c:/temp
```

要下载第1章的所有程序，我们编写一个循环。为节省空间，此处不显示输出。

```
>for(i in 1:20).downloadCode(i)
```

## 15.23 R与Python的比较

在R和Python的包/模块方面，有许多相似之处。为了进行良好的比较，我们有下表。

表15.3 R与Python的比较

| 含义 | R | Python |
| :--- | :--- | :--- |
| 加载包或模块 | library(qrcode)
require(qrcode) | import math
from math import log10 |
| 获取包的帮助 | help(package=qrcode) | 从Spyder帮助窗口，
输入 numpy |
| 获取函数的帮助 | help(log10) | import math
help(math.log10) |
| 依赖关系 | 一个包可能依赖其他包 | 一个模块可能依赖其他模块 |
| 搜索包/模块 | http://r-project.com
.searchRpackages() | https://docs.python.org/3/py-modindex.html
.searchPythonModules() |
| 卸载模块 | | pip uninstall numpy |

## 15.24 总结

在本章中，我们讨论了Python模块的重要性。更具体地说，我们讨论了如何查找一些相关的Python模块，以及如何安装/更新单个Python模块。为了使我们的介绍易于理解，我们花了一些时间介绍四个最常用的模块，如NumPy、pandas和matplotlib。对于第19章：使用Python进行数据操作，我们将花更多时间在pandas上；而对于第20章：使用Python绘制简单图形，我们将花更多时间在matplotlib上。

在下一章，第18章：数据输入与输出中，我们将讨论各种数据输入方式，如CSV（逗号分隔值）、文本、pickle和其他类型。为了实现这一目标，我们将重点关注pandas Python模块。对于数据输入，我们将使用`pd.read_csv()`、`pd.read_excel()`、`pd.read_pickle()`、`pd.read_sas()`和`pd.read_table()`。对于输出，我们将使用`pd.to_pickle()`、`pd.to_csv()`等。正如我们在本章中讨论的，`pd`是pandas Python模块的简称。

## 参考文献

- Conda, 管理包, https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-pkgs.html#searching-for-packages
- 管理包, https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-pkgs.html
- Python模块列表, https://docs.python.org/3/py-modindex.html
- Python括号入门, https://lerner.co.il/2018/06/08/python-parentheses-primer/
- 50个顶级Python模块列表, https://catswhocode.com/python-modules-list/
- 视频: Aspect, 2021, 如何在Mac上正确安装Python模块, https://www.youtube.com/watch?v=bUQml8Rn9eY

## 附录A：执行以下代码。

```
source("http://datayyy.com/rpy/week9.txt")
```

```
*********************************************************************************
* Programming for Data Analytics                       2022 by Yan              *
*********************************************************************************
* .c1 R basics                       .c14 Python basics                         *
* .c2 Simple R functions             .c15 Python modules                        *
* .c3 Open data                                                            *
* .c4 Import data                                                        *
* .c5 Simple data manipulation                                           *
* .c6 Data output                                                        *
* .c7 Loops,if else, logic or, and                                       *
* .c8 Animation, and moving GIF                                          *
* .c9 Date var, data.frame and list                                       *
* .c10 Matrix manipulation                                                *
* .c11 String manipulation                                                *
* .c12 Install R and R packages                                           *
* .c13 Zip,SAS,Pickle,Google Drive                                        *
*********************************************************************************
* > .c15    # go to chapter 15                                            *
* > .menu   # go to the utility menu                                      *
* > .rpy    # back to this menu                                           *
*********************************************************************************
```

## 附录B：查找第15章的内容。

```
> .c15
function(i){
" i  Chapter 15: Introduction to Python modules
 -  -------------------
1  What is the Python modules/packages?
2  import math, import math as m, from math import *
3  Several ways to install Python modules
4  installed modules and conda list
5  pip install numpy
6  conda [find its all usages]
7  conda install numpy
8  conda install from anadonda org
9  conda search, scipy info
10 conda upload packages, remove a module
11 danl100 Python module
12 install a specific module
13 find dependencies of a module
14 sys.path, find location of numpy, add your path
15 numpy.array([])
16 Spyder5 outside Anaconda
17 outputHelp2file()
18 Bad magic number (optional part)
19 videos
20 links
21 Comparisons between R and Python

Example #1: > .C15    # get the above list
Example #2: > .C15(1) # see the first explanation
```

## 附录 C：输入 .showCode(15) 查看所有相关 Python 代码，如下所示

```
> .searchCode(15)
CODE_ID NAME
1 533 c15_01_import_math.py.txt
2 534 c15_02_import_math_as_m.py.txt
3 535 c15_03_from_math_import.py.txt
4 536 c15_04_installed_modules.py.txt
5 537 c15_05_find_python_install_dir.py.txt
6 538 c15_06_install_numpy.py.txt
7 539 c15_07_conda_list.txt
8 540 c15_08_conda_install_numpy.txt
9 541 c15_09_conda_update_python.txt
10 542 c15_10_conda_update_conda.txt
11 543 c15_11_install_scipy_from_anaconda_org.txt
12 544 c15_12_pip_install.txt
13 545 c15_13_conda_search_scipy_info.txt
14 546 c15_14_conda_remove_scipy.txt
15 547 c15_15_remove_multiple_modules.txt
16 548 c15_16_install_a_specific_module.txt
17 549 c15_17_uninstall_dependency_module.txt
18 550 c15_18_import_regex.py.txt
19 551 c15_18_many_useful_commands.py.txt
20 552 c15_19_regular_expression.txt
21 553 c15_20_re_search.py.txt
22 554 c15_21_dir_numpy.py.txt
23 555 c15_22_importmodule_scipy.py.txt
24 556 c15_23_graph.py.txt
25 557 c15_23_numpy_pv.py.txt
26 558 c15_24_graph.py.txt
27 559 c15_25_add_title.py.txt
28 560 c15_26_regular_expression.txt
29 561 c15_26_import_help.py.txt
30 562 c15_27_path_module.R.txt
31 563 c15_28_path_of_python_module.py.txt
32 564 c15_29_py_available.txt
33 565 c15_30_import_pandas.R.txt
34 566 c15_31_call_python_os_01.txt
35 567 c15_32_call_python_from_R.txt
36 568 c15_33_import_builtin.R.txt
37 569 c15_34_call_python_os_02.txt
38 570 c15_35_call_python_from_R.txt
39 571 c15_36_import_os_listdir.R.txt
40 572 c15_37_reticulate_pd_read_pickle.R.txt
41 573 c15_38_reticulate_pd_read_pickle_date_issue.R.txt
42 574 c15_71_txt_py.txt
43 575 c15_72_generate_condaList.R.txt
```

## 练习题

- 15.1 为什么我们应该关注 Python 模块？
- 15.2 如何查找所有可用的 Python 模块？目前有多少个可用模块？
- 15.3 安装 Python 模块有多少种方法？
- 15.4 如何查找特定模块的版本？
- 15.5 如何安装特定模块？
- 15.6 什么是模块依赖？
- 15.7 如何将 help() 函数的输出保存到外部文本文件？
- 15.8 假设我们有以下一行 Python 代码。
    ```
    >>> import math as m
    ```
    这是否意味着 math 和 m 是等价的？请解释。
- 15.9 安装 Anaconda 后，我们是否需要单独安装 numpy？
- 15.10 如何查找 scipy 中包含的所有函数？
- 15.11 导入 scipy 中包含的特定函数有多少种方法？
- 15.12 以下操作有什么问题？
    ```
    >>> x=[3,4,0]
    >>> x.sum()
    ```
- 15.13 我们计划查看 numpy 中包含的前 200 个函数。以下程序是否正确？
    ```
    >>> import numpy as np
    >>> a=dir(np)
    >>> n=200
    >>> np.transpose(a[1:n])
    ```
- 15.14 以下几行代码有什么问题？
    ```
    >>> import np
    >>> x=np.array([True,false,true,false],bool)
    ```
- 15.15 算术平均数和几何平均数有什么区别？
- 15.16 调试以下几行代码，这些代码用于估计给定收益率集的几何平均数：
    ```
    >>> import scipy as sp
    >>> ret=np.array([0.05,0.11,-0.03])
    >>> pow(np.prod(ret+1),1/len(ret))-1
    ```
- 15.17 编写一个 Python 程序来估计给定收益率集的算术平均数和几何平均数。
- 15.18 stats 子模块（scipy）中包含的 zscore() 函数是什么意思？提供几个简单的例子。
- 15.19 stats 子模块（scipy）中包含的 skewtest 函数是什么意思？提供三个使用该函数的例子。
- 15.20 如何打印给定数组的所有数据项？
- 15.21 保存调用 help("numpy") 的输出。
- 15.22 对于 pandas Python 模块，它依赖哪些模块？这些模块的版本是什么？

## R 与 Python 的比较

- 15.23 对于 Python，我们可以使用 from math import * 来使所有内置函数可用。对于 R，我们是否有类似的函数？
- 15.25 对于一个具有三个输入变量的函数，我们能否使用一个向量作为一个输入变量？例如，我们有函数 pv=fv/(1+r)^n。对于 R 和 Python，我们能否为名为 r 的输入变量使用三个利率？
- 15.26 要查找 R 中特定包（或 Python 中模块）的信息，我们希望使用 help() 函数。调用这些函数的方式有什么不同吗？
- 15.27 对于 R，我们有一个名为 Rpackages.RData 的 R 数据集，用于查找 R 中特定包的信息。我们可以使用以下几行代码来加载它。
    ```
    path<-"http://datayyy.com/data_R/"
    infile<-paste0(path,'Rpackages.RData')
    x<-read(load(url(infile)))
    > head(x)
      DATE       PACKAGE
    1 2021-03-12 ER
    2 2021-03-12 MABOUST
    3 2021-03-12 treasuryTR
    4 2021-03-11 apisensr
    5 2021-03-11 bayeslincom
    6 2021-03-11 castor

    TITLE
    1 Effect + Residual Modelling
    2 Multi-Armed Bayesian Ordinal Utility-Based Sequential Trial
    3 Generate Treasury Total Returns from Yield Data
    4 Interface to 'episensr' for Sensitivity Analysis of Epidemiological Results
    5 Linear Computations of Bayesian Statistics for Samples
    6 Efficient Phylogenetics on Large Trees
    ```
    模仿上述数据集，编写一个 R 程序，为所有 Python 模块生成一个类似的 R 数据集。
- 15.28 基于名为 Rpackages.RData 的 R 数据集，我们有一个名为 .searchRData() 的搜索函数。模仿此函数，并使用在 15.27 中生成的 R 数据集，编写一个名为 .searchPythonModules() 的函数。

## 第 16 章：使用 Python 进行数据输入

### 引言

学习 R 和 Python 的主要目标之一是处理海量数据。为此，数据输入是第一步，本章我们将专门介绍通过 Python 进行数据输入。在 *第 17 章：使用 Python 进行数据输出* 中，我们将解释如何以各种格式导出数据。数据格式多种多样，例如 CSV（逗号分隔值）、文本、固定长度和 pickle（Python 数据）。由于许多公共 SAS 数据集可以免费获取，我们将讨论如何检索 SAS 数据集，并扩展到 sas7bdat 格式。为此，我们将讨论 pandas Python 模块中包含的几个有用函数。本章将涵盖以下主题：

- pandas 模块中包含的内置函数
- range()、pd.series() 和 pd.date_range() 函数
- np.random 子模块
- np.random.seed()、np.random.rand() 和 np.random.randn() 函数
- pd.DataFrame() 函数
- pd.read_csv() 与 pd.read_table()
- pd.read_pickle()：输入 pickle 数据集
- pd.read_excel()：输入 Excel 文件
- pd.read_sas()：输入 SAS 数据集
- R 与 Python 的比较

### 16.1 一个例子

处理各种类型数据的能力对于主修商业分析、数据分析或数据科学的学生至关重要。下面，让我们展示几个例子。第一个例子与 SEC（美国证券交易委员会）文件有关。在美国，所有上市公司必须向 SEC 提交各种报表或表格，例如季度/年度损益表和资产负债表。因此，所有这些表格都是公开可用的。因此，我们可以基于这些公开可用的文件进行财务报表分析。在 *第 23 章：项目 #1：SEC 文件* 中，我们将通过使用公开可用的 SEC 文件详细解释几个项目。

```
>>> import pandas as pd
>>> path="http://datayyy.com/data_pickle/"
>>> infile=path+"index2018q4.pkl"
>>> x=pd.read_pickle(infile)
>>> x.head()
Out[4]:
   LogRecno                          GeoCode  ...  H17Ii20  H17Ii21
0     59.0  b'36001-01000-01000-0001.00-1-U'  ...      4.0      0.0
1    122.0  b'36001-01000-01000-0001.00-2-U'  ...      5.0      2.0
2    137.0  b'36001-01000-01000-0002.00-1-U'  ...      2.0      0.0
3    190.0  b'36001-01000-01000-0002.00-2-U'  ...      4.0      1.0
4    202.0  b'36001-01000-01000-0002.00-3-U'  ...      0.0      0.0

[5 rows x 3420 columns]
```

第二个例子与人口普查数据有关。从人口普查网站，我们可以下载与 50 个州加上华盛顿特区相关的原始数据集。一个替代方案是从 MCDC（密苏里人口普查数据中心）平台下载 SF1（摘要文件类型 1）数据的 SAS 数据集。

```
>>> import pandas as pd
>>> path="https://mcdc.missouri.edu/data/sf12010/"
>>> infile=path+"nybgs090.sas7bdat"
>>> x= pd.read_sas(infile)

>>> x.head()
Out[6]:
   LogRecno                          GeoCode  ...  H17Ii20  H17Ii21
0     59.0  b'36001-01000-01000-0001.00-1-U'  ...      4.0      0.0
1    122.0  b'36001-01000-01000-0001.00-2-U'  ...      5.0      2.0
2    137.0  b'36001-01000-01000-0002.00-1-U'  ...      2.0      0.0
3    190.0  b'36001-01000-01000-0002.00-2-U'  ...      4.0      1.0
4    202.0  b'36001-01000-01000-0002.00-3-U'  ...      0.0      0.0

[5 rows x 3420 columns]
```

在 *第 24 章：项目 #2：人口普查数据* 中，我们将通过使用 2010 年人口普查数据详细解释几个项目。由于 2020 年人口普查数据即将发布，学生和读者可以使用相同的方法和代码来分析最新数据集。第三个例子是与动量交易策略相关，该策略将在后续章节中更详细地讨论。

我们将本章分为两部分。首先，我们将解释如何在没有输入文件的情况下生成自己的数据。然后，我们将讨论 pandas 模块中包含的各种函数，用于检索各种类型的数据，如 CSV、pickle、文本和 SAS 数据集。为此，我们将解释各种 Python 函数，例如 `pd.read_table()`、`pd.read_csv()`、`pd.read_excel()` 和 `pd.read_sas()`。这些函数中的前缀 `pd` 来自命令行 `import pandas as pd`。

## 16.2 open() 函数

通过使用 `open()` 函数，我们可以轻松地检索文本文件。这可以被视为一种标准格式。

```
>>>f=open("text1.txt","r")
>>>x=f.read()
>>>f.close()    # close the file or link
```

第一行中，`"text1.txt"` 是一个输入文件，而第二个输入 `"r"` 表示读取模式。下面是使用 `open()` 的另一种方式。

```
with open('c://temp/readme.txt') as f:
    lines = f.readlines()
```

## 16.3 range() 函数

在 R 中，使用 `x=1:10`，我们将这 10 个值赋给 `x`。对于 Python，我们可以使用 `range()` 函数。

```
>>>import pandas as pd
>>>x=range(1,11)
>>>print(list(x))
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

请注意，最后一个值是 10 而不是 11。

## 16.4 Python pandas 模块

用于数据操作的最常用且最有用的 Python 模块之一是 pandas。下面我们展示这个优秀模块中包含的所有函数和子模块。

```
>>>import pandas as pd
>>>x=dir(pd)
>>>print(x)
['BooleanDtype', 'Categorical', 'CategoricalDtype', 'CategoricalIndex',
'DataFrame', 'DateOffset', 'DatetimeIndex', 'DatetimeTZDtype', 'ExcelFile',
'ExcelWriter', 'Flags', 'Float32Dtype', 'Float64Dtype', 'Float64Index',
'Grouper', 'HDFStore', 'Index', 'IndexSlice', 'Int16Dtype', 'Int32Dtype',
'Int64Dtype', 'Int64Index', 'Int8Dtype', 'MultiIndex', 'NaT', 'NamedAgg',
'Period', 'PeriodDtype', 'PeriodIndex', 'RangeIndex', 'Series', 'SparseDtype',
'StringDtype', 'Timedelta', 'TimedeltaIndex', 'Timestamp', 'UInt16Dtype',
'UInt32Dtype', 'UInt64Dtype', 'UInt64Index', 'Uint8Dtype', '__builtins__',
'__cached__', '__doc__', '__docformat__', '__file__', '__getattr__',
'__git_version__', '__loader__', '__name__', '__package__', '__path__',
'__spec__', '__version__', '_config', '_hashtable', '_is_numpy_dev',
'_libs', '_libs', '_np_version_under1p18', 'testing', '_tslib', '_typing',
'_version_meson', 'api', 'array', 'arrays', 'concat',
'core', 'crosstab', 'cut', 'date_range', 'describe_option', 'errors',
'eval', 'factorize', 'get_dummies', 'get_option', 'infer_freq', 'interval_range',
'io', 'isna', 'isnull', 'json_normalize', 'lreshape', 'melt', 'merge',
'merge_asof', 'merge_ordered', 'notna', 'notnull', 'offsets', 'option_context',
'options', 'period_range', 'pivot', 'pivot_table', 'plotting',
'qcut', 'read_clipboard', 'read_csv', 'read_excel', 'read_feather',
'read_fwf', 'read_gbq', 'read_hdf', 'read_html', 'read_json', 'read_orc',
'read_parquet', 'read_pickle', 'read_sas', 'read_spss', 'read_sql',
'read_sql_query', 'read_sql_table', 'read_stata', 'read_table', 'read_xml',
'read_of_excel', 'set_option', 'test', 'testing', 'timedelta_range',
'to_datetime', 'to_numeric', 'to_pickle', 'to_timedelta', 'tseries', 'unique', 'util', 'value_counts',
'wide_to_long']
```

在上图中，我们可以看到一些以关键字 “read” 开头的函数，例如 `read_csv()`、`read_table()`、`read_pickle()`、`read_sas()`、`read_stata()` 等。在本章后面，我们将解释并展示如何使用它们的示例。

## 16.5 pandas.Series() 函数

在 R 中，我们知道可以使用 `c(4,6,8,NA)` 来赋值一组值。Python 中的等效函数是 `pandas.Series()` 函数，如下所示。

```
>>>import pandas as pd
>>>import numpy as np
>>>x=pd.Series([4,6,8,np.nan])
```

在上面的代码中，`np.nan` 是 numpy 的缺失值。与 R 不同，在 R 中我们必须先移除所有缺失值才能进行诸如 `mean()` 和 `sd()` 函数之类的计算，我们可以直接应用 `np.mean()` 函数。

```
>>>print(np.mean(x))
6.0
```

## 16.6 pandas.date_range() 函数

`pd.date_range()` 函数提供日期范围，因此我们可以将其视为日期向量。这个函数使得真正的日期变量生成变得非常容易。

```
>>>import pandas as pd
>>>dates = pd.date_range("20210120", periods=40)
>>>dates
Out[10]:
DatetimeIndex(['2021-01-20', '2021-01-21', '2021-01-22', '2021-01-23',
               '2021-01-24', '2021-01-25', '2021-01-26', '2021-01-27',
               '2021-01-28', '2021-01-29', '2021-01-30', '2021-01-31',
               '2021-02-01', '2021-02-02', '2021-02-03', '2021-02-04',
               '2021-02-05', '2021-02-06', '2021-02-07', '2021-02-08',
               '2021-02-09', '2021-02-10', '2021-02-11', '2021-02-12',
               '2021-02-13', '2021-02-14', '2021-02-15', '2021-02-16',
               '2021-02-17', '2021-02-18', '2021-02-19', '2021-02-20',
               '2021-02-21', '2021-02-22', '2021-02-23', '2021-02-24',
               '2021-02-25', '2021-02-26', '2021-02-27', '2021-02-28'],
              dtype='datetime64[ns]', freq='D')
```

接下来，让我们看看两个日期之间的差异。

```
>>>dates[0]
    Out[26]: Timestamp('2021-01-20 00:00:00',
    freq='D')
>>>x=20210410
>>>x2=str(x)    #str():integer to character
>>>date2=pd.date_range(x2,periods=1)
>>>diff=date2-dates[0]
```

我们可以打印出差异，如下所示。

```
>>>print(diff)
    TimedeltaIndex(['80 days'],
    dtype='timedelta64[ns]', freq=None)
```

要获取两个日期之间的天数差异，我们有以下代码。

```
>>>import datetime
>>>date1 = "2021-1-01"
>>>date2 = "2021-10-05"
>>>date1true=datetime.datetime.strptime(date1, "%Y-%m-%d").date()
>>>date2true= datetime.datetime.strptime(date2, "%Y-%m-%d").date()
>>>diff=  (date2true - date1true).days
>>>diff
Out[34]: 277
>>>diff+10
Out[36]: 287
```

## 16.7 pd.DataFrame() 函数

与 R 类似，我们有一个名为 `data.frame()` 的函数。同样，pandas 模块有一个名为 `pd.DataFrame()` 的函数。下面，我们有几个示例。

```
>>>import pandas as pd, numpy as np
>>>n=10
>>>m=4
>>>dd= pd.date_range("20130101", periods=n)
>>>data=np.random.randn(n,m)
>>>x=pd.DataFrame(data, index=dd,
    columns=list("XYZA"))
>>>print(x)
```

| | X | Y | Z | A |
|---|---|---|---|---|
| 2013-01-01 | -0.677372 | -0.179295 | -0.616528 | -0.946350 |
| 2013-01-02 | 0.317545 | 1.193421 | 0.620991 | -0.819431 |
| 2013-01-03 | 0.132137 | -0.210199 | -0.468658 | 1.337248 |
| 2013-01-04 | -0.193238 | -0.344549 | -0.658764 | 1.347777 |
| 2013-01-05 | -1.480317 | 1.031800 | 0.331898 | -1.397596 |
| 2013-01-06 | 1.764177 | 0.086171 | 0.609161 | 0.167236 |
| 2013-01-07 | 0.901020 | -0.542476 | -0.232511 | -1.232432 |
| 2013-01-08 | -0.034694 | 0.163146 | 0.513069 | 0.740356 |
| 2013-01-09 | -0.661036 | -2.213585 | 0.089759 | 0.238780 |
| 2013-01-10 | -1.185044 | -0.223947 | -0.368737 | 0.246699 |

下面是第二个示例。

```
>>>import pandas as pd
>>>import numpy as np
>>>n=5
>>>y = pd.DataFrame(
    { "ID": 1.0,
      "Date": pd.Timestamp("20200120"),
      "C": pd.Series(1,index=list(range(n)),
            dtype="float32"),
      "D": np.array([3] * n, dtype="int32"),
      "E": pd.Categorical(["cat1", "cat2", "cat3",
            "cat4","cat5"]),
      "F": "Good",
      })
```

输出如下所示。

```
>>>y
Out[13]:
    ID        Date  C  D     E      F
0  1.0  2020-01-20  1.0  3  cat1   Good
1  1.0  2020-01-20  1.0  3  cat2   Good
2  1.0  2020-01-20  1.0  3  cat3   Good
3  1.0  2020-01-20  1.0  3  cat4   Good
4  1.0  2020-01-20  1.0  3  cat5   Good
```

## 16.8 更改列名、顺序或选择部分列

假设我们有以下 Python 数据框。

```
>>>import pandas as pd
>>>df = pd.DataFrame(
    [[2,3,4],
     [3,8,4],
     [2,4,5],
     [5,0,9]],
    columns=['a', 'b', 'c'])
>>>df
Out[235]:
   a  b  c
0  2  3  4
1  3  8  4
2  2  4  5
3  5  0  9
```

要更改列名，我们使用以下方法。

```
df.columns =['x', 'y', 'z']
```

要重新排列数据框的列，我们有以下三种方法。

```
df2=df.reindex(columns=['y','x','z'])# 方法一
df3= df[['z', 'x', 'y']]             # 方法二
df4=pd.DataFrame(df,columns=['z','x','y'])# 方法三
```

要仅选择两列，我们有以下相应代码。

```
df5 = df.reindex(columns=['z', 'x'])  # 方法一
df6=df[['z','x']]                     # 方法二
df7=pd.DataFrame(df,columns=['z','x'])# 方法三
```

## 16.9 随机子模块

有时，使用特定函数生成自己的数据而不依赖外部数据文件是个好主意。最便捷的方法是从某些分布（如均匀分布或正态分布）生成一些随机数。这样做有几个优点。首先，它非常方便。其次，我们可以生成相同的随机值集合来完成某些任务。第一步，我们使用以下代码查找一个名为 `random` 的随机子模块。

```
>>>import numpy as np
>>>x=dir(np)
>>>print(x)
```

由于我们已经展示了输出，这里省略了。我们将要使用的子模块叫做 `random`（见上面高亮的单词）。使用相同的方法，我们可以找到 `numpy.random` 子模块中包含的所有函数。

```
>>>import numpy as np
>>>y=dir(np.random)    # for the sub-module
>>>print(y)
['BitGenerator', 'Generator', 'MT19937', 'PCG64', 'PCG64DXSM', 'Philox',
 'RandomState', 'SFC64', 'SeedSequence', '_RandomState_ctor', '_all__',
 '__builtins__', '_cached_', '_doc_', '_file_', '_loader_',
 '_name_', '_package_', '_path_', '_spec_', '_bounded_integers',
 '_common_', '_generator_', '_mt19937', '_pcg64', '_philox', '_pickle',
 '_sfc64', '_beta', '_binomial', '_bit_generator', '_bytes', '_chisquare',
 '_choice', '_default_rng', '_dirichlet', '_exponential', '_f', '_gamma',
 '_geometric', '_get_state', '_gumbel', '_hypergeometric', '_laplace',
 '_logistic', '_lognormal', '_logseries', '_mtrand', '_multinomial',
 '_multivariate_normal', '_negative_binomial', '_noncentral_chisquare',
 '_noncentral_f', '_normal', '_pareto', '_permutation', '_poisson',
 '_power', '_rand', '_randint', '_random', '_random_integers',
 '_random_sample', '_ranf', '_rayleigh', '_sample', '_seed', '_set_state',
 '_shuffle', '_standard_cauchy', '_standard_exponential',
 '_standard_gamma', '_standard_normal', '_standard_t', '_test',
 '_triangular', '_uniform', '_vonmises', '_wald', '_weibull', '_zipf']
```

第二步，我们想知道 `np.random.rand()` 函数是否可用。下面是一个例子。

```
>>>import numpy as np
>>>np.random.seed(123) # like set.seed() in R
>>>a=np.random.rand(10)
>>>import numpy as np
>>>np.random.seed(123) # like set.seed() in R
>>>a=np.random.rand(10)
```

使用上述代码，任何人都可以得到相同的随机数集合。

## 16.10 文本文件与二进制文件

我们可以将程序和数据集分为两类：文本文件和二进制文件。我们可以使用记事本（Windows 用户）、MS Word 或 TextEdit（Mac 用户）打开扩展名为 TXT 或 CSV 的文本文件。扩展名为 RData、rds（用于 R）、pickle（用于 Python）和 sas7bdat（用于 SAS）的数据集是二进制文件。我们不能简单地打开二进制文件来查看其内容。对于编程，我们的代码通常写在文本文件中。因此，我们可以使用 `source()` 函数来激活或运行它们。使用 `readLines()` 函数查看给定的文本文件也是一个好主意。第一个输入文件是一个 CSV 文件，如下所示。

```
>path<-'http://datayyy.com/data_csv/'
>infile<-paste0(path,'ff3Monthly.csv')
>x<-readLines(infile)
> head(x)
[1] "This file was created by CMPT_ME_BEME_RETS using the 202006 CRSP database."
[2] "The 1-month TBill return is from Ibbotson and Associates, Inc."
[3] ""
[4] ".Mkt-RF,SMB,HML,RF"
[5] "192607,  2.96,  -2.30,  -2.87,   0.22"
[6] "192608,  2.64,  -1.40,   4.19,   0.25"
> tail(x)
[1] "202001,  -0.11,  -3.11,  -6.27,   0.13"
[2] "202002,  -8.13,   0.96,  -4.01,   0.12"
[3] "202003, -13.39,  -5.16, -14.12,   0.12"
[4] "202004,  13.65,   2.78,  -1.27,   0.00"
[5] "202005,   5.58,   2.47,  -4.95,   0.01"
[6] "202006,   2.45,   2.56,  -2.03,   0.01"
```

上述输出表明前三行是标题。数据从第5行开始，有5列，用逗号分隔（即使用逗号作为分隔符）。第二个示例与一个名为 `winequality-read.csv` 的文件有关，如下所示。

```
>p1<-'https://archive.ics.uci.edu/ml/'
>p2<-'machine-learning-databases/wine-quality/'
>infile<-paste0(p1,p2,'winequality-red.csv')
>y<-readLines(infile)
> head(y)
[1] ""fixed acidity":"volatile acidity":"citric acid":"residual sugar":"chlorides":"free sulfur dioxide":"total sulfur dioxide":"density":"pH":"sulphates":"alcohol":"quality""
[2] "7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5"
[3] "7.8;0.88;0;2.6;0.098;25;67;0.9968;3.2;0.68;9.8;5"
[4] "7.8;0.76;0.04;2.3;0.092;15;54;0.997;3.26;0.65;9.8;5"
[5] "11.2;0.28;0.56;1.9;0.075;17;60;0.998;3.16;0.58;9.8;6"
[6] "7.4;0.7;0;1.9;0.076;11;34;0.9978;3.51;0.56;9.4;5"

> tail(y)
[1] "6.8;0.62;0.08;1.9;0.068;28;38;0.99651;3.42;0.82;9.5;6"
[2] "6.2;0.6;0.08;2;0.093;24;44;0.9949;3.45;0.58;10.5;5"
[3] "5.9;0.55;0.1;2.2;0.062;39;51;0.99512;3.52;0.76;11.2;6"
[4] "6.3;0.51;0.13;2.3;0.076;29;40;0.99574;3.42;0.75;11.1;6"
[5] "5.9;0.645;0.12;2;0.075;32;44;0.99547;3.57;0.71;10.2;5"
[6] "6;0.31;0.47;3.6;0.067;18;42;0.99549;3.39;0.66;11.2;6"
```

顶部的行占了几行。从上面的输出我们知道，使用分号作为分隔符。当文本数据集相当大时，我们可以简单地输入几行数据，如下所示。

```
>p1<-"https://www.sec.gov/Archives/"
>p2<-"edgar/full-index/"
>file<-"2021/QTR1/company.idx"
>infile3<-paste0(p1,p2,file)
>z<-readLines(infile3,100)
```

![](img/0652452c78b72830466692f6bfd32d0d_483_0.png)

从上图我们知道，数据观测值从第11行开始。在下一节中，我们将提供更多关于 `readLines()` 函数的信息。

## 16.11 下载远程文件/数据

对于某些 Python 函数，我们可以检索本地和远程数据集。然而，有些函数只能检索本地数据集。要使用这些函数访问远程数据集，我们首先需要下载这些文件。在 R 中，可以使用 `download.file()` 函数下载远程数据集。对于 Python，我们有几个类似的函数。第一个与 R 函数非常相似。

```
>>>from download import download
>>>infile= "http://datayyy.com/images/fun.png"
>>>outfile="fun.png"
>>>download(infile, outfile)
>>>#download(infile, outfile,replace=True)
```

第二个包含在 Python 的 `wget` 模块中。

```
>>>from wget import download
>>>infile= "http://datayyy.com/images/fun.png"
>>>outfile="fun.png"
>>>download(infile, outfile)
```

第三种方法是使用 Python 的 `requests` 模块。

```
import requests
path='http://datayyy.com/data_csv/'
infile =path+'ff3Monthly.csv'
outfile="ff3Monthly2.csv"
r=requests.get(infile)
with open(outfile, 'wb') as f:
    f.write(r.content)
print("done!")
```

## 16.12 `.readlines()` 函数

假设我们计划读取 2021 年第一季度的 SEC 公司索引（company.idx）。使用以下代码，我们将收到一条错误消息。

```
path="http://datayyy.com/rec/"
myFile="y2021/QTR1/company.idx"
infile=path+myFile
file=open(infile,"r")
```

在这种情况下，我们可以先下载它。

```
from download import download
path="http://datayyy.com/sec/"
myFile="y2021/QTR1/company.idx"
infile=path+myFile
outfile='company.txt'
download(infile, outfile)
```

现在，我们可以使用以下代码导入它。字母 `r` 是 `open()` 函数的第二个输入变量，代表读取（read）。

```
>>>file=open(outfile,"r")
>>>data=file.readlines()
>>>type(data)  # list
>>>data[1:14]
```

![](img/0652452c78b72830466692f6bfd32d0d_485_0.png)

## 16.13 从 CSV 文件输入

CSV（逗号分隔值）是最常用的数据存储格式之一。CSV 文件的优点是与其他文本文件格式相比，数据更紧凑。第二个优点是这种文件对人眼可读。下一个程序展示了如何检索远程文件。

```
>>>import pandas as pd
>>>path='http://datayyy.com/data_csv/'
>>>infile=path+'ibmDaily.csv'
>>>x=pd.read_csv(infile)
>>>x.head()
Out[34]:
```

| | Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|---|
| 0 | 1962-01-02 | 7.374124 | 7.374124 | 7.291268 | 7.291268 | 1.693623 | 407940 |
| 1 | 1962-01-03 | 7.291268 | 7.355003 | 7.291268 | 7.355003 | 1.708427 | 305955 |
| 2 | 1962-01-04 | 7.355003 | 7.355003 | 7.278521 | 7.281708 | 1.691402 | 274575 |
| 3 | 1962-01-05 | 7.272148 | 7.272148 | 7.125558 | 7.138305 | 1.658094 | 384405 |
| 4 | 1962-01-08 | 7.131931 | 7.131931 | 6.947100 | 7.004461 | 1.627002 | 572685 |

要显示最后几行，我们使用 `x.tail()`。

```
>>>x.tail()
Out[35]:
```

| | Date | Open | High | ... | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|---|
| 15128 | 2022-02-04 | 137.860001 | 138.820007 | ... | 137.149994 | 135.517609 | 4140200 |
| 15129 | 2022-02-07 | 137.449997 | 137.820007 | ... | 137.240005 | 135.606552 | 3759000 |
| 15130 | 2022-02-08 | 137.229996 | 137.520004 | ... | 137.020004 | 135.389175 | 4181800 |
| 15131 | 2022-02-09 | 137.839996 | 138.350006 | ... | 137.789993 | 136.149994 | 5393500 |
| 15132 | 2022-02-10 | 135.470001 | 136.559998 | ... | 133.520004 | 133.520004 | 5969700 |

上述数据集的索引范围是从0到15,132。`pd.read_csv()`函数有一个名为`index_col`的输入变量，其默认值为`None`（即`index_col=None`）。假设我们想将`Date`设置为索引列。在这种情况下，我们可以将其指定为`index_col=0`。为什么是0而不是1？请记住，Python中的第一列是从0开始的。

```python
>>>import pandas as pd
>>>path='http://datayyy.com/data_csv/'
>>>infile=path+'ibmDaily.csv'
>>>df=pd.read_csv(infile, index_col=0)
>>>df.head()
Out[37]:
            Open      High       Low     Close  Adj Close    Volume
Date                                                                
1962-01-02  7.374124  7.374124  7.291268  7.291268  1.693623    407940
1962-01-03  7.291268  7.355003  7.291268  7.355003  1.708427    305955
1962-01-04  7.355003  7.355003  7.278521  7.281708  1.691402    274575
1962-01-05  7.272148  7.272148  7.125558  7.138305  1.658094    384405
1962-01-08  7.131931  7.131931  6.947100  7.004461  1.627002    572685
```

通过输入`df.index`，我们可以查看其前几个和后几个值，如下所示。

```python
>>>df.index
Out[38]:
Index(['1962-01-02', '1962-01-03', '1962-01-04', '1962-01-05', '1962-01-08',
       '1962-01-09', '1962-01-10', '1962-01-11', '1962-01-12', '1962-01-15',
       ...,
       '2022-01-28', '2022-01-31', '2022-02-01', '2022-02-02', '2022-02-03',
       '2022-02-04', '2022-02-07', '2022-02-08', '2022-02-09', '2022-02-10'],
      dtype='object', name='Date', length=15133)
```

与`df.index`相对的是`df.values`，如下所示。

```python
>>>df.values
Out[39]:
array([[7.37412400e+00, 7.37412400e+00, 7.29126800e+00, 7.29126800e+00,
        1.69362300e+00, 4.07940000e+05],
       [7.29126800e+00, 7.35500300e+00, 7.29126800e+00, 7.35500300e+00,
        1.70842700e+00, 3.05955000e+05],
       [7.35500300e+00, 7.35500300e+00, 7.27852100e+00, 7.28170800e+00,
        1.69140200e+00, 2.74575000e+05],
       ...,
       [1.37229996e+02, 1.37520004e+02, 1.35779999e+02, 1.37020004e+02,
        1.35389175e+02, 4.10180000e+06],
       [1.37839996e+02, 1.38350006e+02, 1.36830002e+02, 1.37789993e+02,
        1.36149994e+02, 5.39350000e+06],
       [1.35470001e+02, 1.36659998e+02, 1.33169998e+02, 1.33520004e+02,
        1.33520004e+02, 5.96970000e+06]])
```

成为索引列的条件之一是其所有值都必须是唯一的。

## 16.14 从文本文件输入

类似于R的`read.table()`函数，pandas有一个名为`pd.read_table()`的函数。

```python
>>>import pandas as pd
>>>path='http://datayyy.com/data_txt/'
>>>infile=path+'ibmDaily.txt'
>>>x=pd.read_table(infile)
>>>x.head()
```

Out[41]:

| | Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|---|
| 0 | 1962-01-02 | 7.713333 | 7.713333 | 7.626667 | 7.626667 | 0.609973 | 387200 |
| 1 | 1962-01-03 | 7.626667 | 7.693333 | 7.626667 | 7.693333 | 0.615304 | 288000 |
| 2 | 1962-01-04 | 7.693333 | 7.693333 | 7.613333 | 7.616667 | 0.609173 | 256000 |
| 3 | 1962-01-05 | 7.606667 | 7.606667 | 7.453333 | 7.466667 | 0.597176 | 363200 |
| 4 | 1962-01-08 | 7.460000 | 7.460000 | 7.266667 | 7.326667 | 0.585979 | 544000 |

通过使用`help(pd.read_table)`，我们可以发现`sep`的默认值是制表符，即`sep="\t"`。与R类似，我们可以同时使用`read.csv()`和`read.table()`来读取csv或文本文件，我们也可以使用`pd.read_csv()`来读取CSV文件，使用`pd.read_table()`来读取文本文件。

```python
>>>import pandas as pd
>>>path='http://datayyy.com/data_csv/'
>>>infile=path+'ibmDaily.csv'
>>>x=pd.read_table(infile,sep=',')
>>>df.head(8)
```

Out[45]:

| | Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|---|
| 0 | 1962-01-02 | 7.374124 | 7.374124 | 7.291268 | 7.291268 | 1.693623 | 407940 |
| 1 | 1962-01-03 | 7.291268 | 7.355003 | 7.291268 | 7.355003 | 1.708427 | 305955 |
| 2 | 1962-01-04 | 7.355003 | 7.355003 | 7.278521 | 7.281708 | 1.691402 | 274575 |
| 3 | 1962-01-05 | 7.272148 | 7.272148 | 7.125558 | 7.138305 | 1.658094 | 384405 |
| 4 | 1962-01-08 | 7.131931 | 7.131931 | 6.947100 | 7.004461 | 1.627002 | 572685 |
| 5 | 1962-01-09 | 7.036329 | 7.176546 | 7.036329 | 7.087317 | 1.646249 | 517770 |
| 6 | 1962-01-10 | 7.100064 | 7.131931 | 7.100064 | 7.100064 | 1.649210 | 313800 |
| 7 | 1962-01-11 | 7.119184 | 7.176546 | 7.119184 | 7.176546 | 1.666975 | 337335 |

在上一章中，我们知道可以使用以下命令使`read_csv()`和`read_table()`函数在pandas模块外部可用。

```python
from pandas import read_csv,read_table
```

## 16.15 pd.read_fwf()：固定宽度文件

回想一下，在R中，我们有`read.fwf()`函数来读取固定宽度文件。使用以下R代码，我们可以查看一个具有固定宽度格式的文件。

```r
>path<-'http://datayyy.com/sec/'
>infile<-paste0(path,'y2021/QTR1/company.idx')
>x<-readLines(infile,n=20)
```

![](img/0652452c78b72830466692f6bfd32d0d_488_0.png)

回想一下，我们可以使用`.ruler()`函数来查找每个数据项的宽度，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_488_1.png)

基于上图，我们有以下Python代码。

```python
>>>import pandas as pd
>>>path='http://datayyy.com/data_txt/'
>>>infile=path+'ibmDaily.txt'
>>>w=[60,11,15,10,43]
>>>x=pd.read_fwf(infile, widths_list=w)
>>>df.head()
```

![](img/0652452c78b72830466692f6bfd32d0d_488_2.png)

## 16.16 pd.read_pickle()函数

对于Python程序员来说，有一种格式是Pickle：即扩展名为pickle、pkl或仅字母p的文件。使用这种格式有几个优点。首先，它的大小比相应的文本文件小。其次，检索pickle文件比检索文本文件更高效。第三，检索此类数据集时出错的可能性较小。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_pickle/"
>>>infile=path+"ff3Monthly.pickle"
>>>x=pd.read_pickle(infile)
>>>print(x[0:10])
```

| | DATE | MKT_RF | SMB | HML | RF |
|---|---|---|---|---|---|
| 1 | 1926-07-01 | 0.0296 | -0.023 | -0.0287 | 0.0022 |
| 2 | 1926-08-01 | 0.0264 | -0.014 | 0.0419 | 0.0025 |
| 3 | 1926-09-01 | 0.0036 | -0.0132 | 0.0001 | 0.0023 |
| 4 | 1926-10-01 | -0.0324 | 0.0004 | 0.0051 | 0.0032 |
| 5 | 1926-11-01 | 0.0253 | -0.002 | -0.0035 | 0.0031 |
| 6 | 1926-12-01 | 0.0262 | -0.0004 | -0.0002 | 0.0028 |
| 7 | 1927-01-01 | -0.0006 | -0.0056 | 0.0483 | 0.0025 |
| 8 | 1927-02-01 | 0.0418 | -0.001 | 0.0317 | 0.0026 |
| 9 | 1927-03-01 | 0.0013 | -0.016 | -0.0267 | 0.003 |
| 10 | 1927-04-01 | 0.0046 | 0.0043 | 0.006 | 0.0025 |

## 16.17 df.head() 和 df.tail()

在使用pandas模块时，我们可以使用`df.head()`和`df.tail()`函数来查看前几行和后几行，其中`df`是pandas数据框格式的数据集。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_pickle/"
>>>infile=path+"TORQct.pkl"
>>>df=pd.read_pickle(infile)
```

类似于R中使用`head()`和`tail()`函数来查看前几行和后几行，我们使用`df.head()`和`df.tail()`，如下所示。

```python
df.head()
Out[50]:
  SYMBOL        DATE  TIME  PRICE  SIZ  G127  COND  TSEQ  EX
0     AC  1990-11-01  38346  13.0   100     0           1587   N
1     AC  1990-11-01  38376  13.0   100     0              0   M
2     AC  1990-11-01  38378  13.0   100     0              0   M
3     AC  1990-11-01  38381  13.0   100     0              0   M
4     AC  1990-11-01  38498  13.0   300     0           1591   N
```

```python
df.tail()
Out[51]:
  SYMBOL        DATE  TIME  PRICE    SIZ  G127  COND  TSEQ  EX
728844  ZNT  1991-01-31  39811  12.375   1000     0           237884   N
728845  ZNT  1991-01-31  46041  12.5     6800     0           237887   N
728846  ZNT  1991-01-31  47819  12.5    10000     0           237889   N
728847  ZNT  1991-01-31  53512  12.5      100     0           237891   N
728848  ZNT  1991-01-31  53547  12.5     3600     0  Z              0   T
```

## 16.18 pandas.read_excel()函数

要从给定的Excel文件中检索数据，可以应用`pandas.read_excel()`函数，其中`pandas`是Python模块。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_excel/"
>>>infile=path+"ff3Monthly.xlsx"
>>>x=pd.read_excel(infile)
```

正如我们在上一节中讨论的，可以使用`df.head()`和`df.tail()`函数来查看前几个和后几个观测值。

```python
>>>x.head()
Out[68]:
     Date  Mkt-RF    SMB    HML    RF
0  192607    2.96  -2.30  -2.87  0.22
1  192608    2.64  -1.40   4.19  0.25
2  192609    0.36  -1.32   0.01  0.23
3  192610   -3.24   0.04   0.51  0.32
4  192611    2.53  -0.20  -0.35  0.31
```

```python
>>>x.tail()
Out[69]:
      Date  Mkt-RF    SMB    HML    RF
1098  201801    5.58  -3.06  -1.41  0.11
1099  201802   -3.65   0.28  -1.20  0.11
1100  201803   -2.35   3.95  -0.08  0.12
1101  201804    0.29   1.08   0.50  0.14
1102  201805    2.65   5.26  -3.12  0.14
```

下面是第二个示例。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_excel/"
```

>>>infile=path+"amexCap.xlsx"
>>>df=pd.read_excel(infile)

该Excel文件包含美国证券交易所所有股票的市值。以下展示了前几行和后几行数据。

```
>>>df.head()
Out[54]:
  Symbol                    Name  MarketCap Exchange
0  AA-P              Alcoa Inc.       43.6     AMEX
1   AAC     Ableauctions.Com Inc        4.3     AMEX
2   AAU  Almaden Minerals; Ltd.       89.4     AMEX
3   ABL  American Biltrite Inc.       19.1     AMEX
4   ABP  Abraxas Petroleum Corporation  219.0     AMEX

>>>df.tail()
Out[55]:
  Symbol                    Name  MarketCap Exchange
1548  ZBB  ZBB Energy Corporation       42.6     AMEX
1549   ZN      ZION OIL & GAS INC       60.7     AMEX
1550  ZTM  Z-Trim Holdings; Inc.       14.3     AMEX
1551  ZXX          SM Listed Test 3       NaN     AMEX
1552 ZXX-PF         SM Listed Test 3       NaN     AMEX
```

## 16.19 输入SAS数据集

SAS数据集的扩展名是sas7bdat。密苏里人口普查数据中心（MCMC）通过 https://mcdc.missouri.edu/data/sf12010/ 持有与2010年人口普查相关的SAS数据集。下图显示了该链接的顶部部分。

```
[PARENTDIR] Parent Directory
[DIR] Tools/                    2021-05-27 12:41    -
[DIR] Varlabs/                  2012-11-08 11:57    -
[DIR] xxgeos/                   2018-09-21 16:30    -
[    ] akbgs090.sas7bdat        2017-12-22 09:07  4.8M
[    ] akbgs150.sas7bdat        2017-12-22 09:07  3.6M
[    ] akblocks.sas7bdat        2017-12-22 09:07   34M
[    ] akcds1dspumas2012.sas7bdat 2017-12-22 09:07  2.3M
[    ] akhierarchal.sas7bdat    2017-12-22 09:07   41M
```

通过使用以下Python程序，我们将下载第一个SAS数据集。

```
>>>import pandas as pd
>>>path="https://mcdc.missouri.edu/data/ "
>>>infile=path+"sf12010/akbgs090.sas7bdat"
>>>x= pd.read_sas(infile,chunksize=10000000)
>>>y = []
>>>for chunk in x:
    y.append(chunk)
>>>df= pd.concat(y)
```

要显示前几行，我们可以使用`df.head()`函数，如下所示。

```
>>>df.head(3)
Out[59]:
   LogRecno  GeoCode ... H17Ii20 H17Ii21
0      59.0  b'02013-01598-01090-0001.00-1-R' ...     0.0     0.0
1      77.0  b'02013-01598-16530-0001.00-1-R' ...     0.0     0.0
2     153.0  b'02013-01598-24660-0001.00-1-R' ...     1.0     0.0
[3 rows x 3420 columns]

>>>df.tail(3)
Out[60]:
   LogRecno  GeoCode ... H17Ii20 H17Ii21
1128  50475.0  b'02290-86690-82420-0001.00-1-R' ...     0.0     0.0
1129  50518.0  b'02290-86690-99999-0001.00-1-R' ...     0.0     0.0
1130  50714.0  b'02290-86690-99999-0001.00-2-R' ...     0.0     0.0
[3 rows x 3420 columns]
```

## 16.20 显示所有列

当打印数据集的一部分时，例如`df.head()`，我们只能看到少数几列。让我们看一个例子。

```
>>>import pandas as pd
>>>import numpy as np
>>>path='http://datayyy.com/data_txt/'
>>>file='ibmOptionsToday19mar2021.txt'
>>>infile=path+file
>>>df=pd.read_table(infile,skiprows=1)
>>>print(df.head())
>>>print(np.shape(df))
```

```
Contract Name  Last Trade Date ... Open Interest Implied Volatility
0  IBM210326C00100000  2021-02-22 1:11PM EDT ...  5  163.97%
1  IBM210326C00105000  2021-03-04 1:27PM EDT ...  2  66.80%
2  IBM210326C00110000  2021-03-08 11:41AM EDT ...  54  61.52%
3  IBM210326C00112000  2021-02-22 4:20PM EDT ...  1  55.66%
4  IBM210326C00114000  2021-02-05 2:50PM EDT ...  1  0.00%

[5 rows x 11 columns]
(66, 11)
```

从上图可知，我们应该看到11列。要显示所有列，我们设置以下选项。

```
>>>pd.set_option('display.max_rows', None)
>>>pd.set_option('display.max_columns', None)
>>>pd.set_option('display.width', None)
>>>pd.set_option('display.max_colwidth', None)
```

现在，使用相同的命令，我们将看到列完整的数据集。

```
>>>df.head()
Out[65]:
  Contract Name      Last Trade Date  Strike Last Price  Bid  Ask Change % Change Volume Open Interest Implied Volatility
0  IBM210326C00100000  2021-02-22 1:11PM EDT  100.00      20.47  26.50  30.60  0.00       -      -             5             163.97%
1  IBM210326C00105000  2021-03-04 1:27PM EDT  105.00      16.00  22.90  25.00  0.00       -      -             2              66.80%
2  IBM210326C00110000  2021-03-08 11:41AM EDT  110.00      19.40  18.45  19.60  0.00       -      -            54              61.52%
3  IBM210326C00112000  2021-02-22 4:20PM EDT  112.00       9.85  16.15  17.90  0.00       -      -             1              55.66%
4  IBM210326C00114000  2021-02-05 2:50PM EDT  114.00       8.00   9.30   9.70  0.00       -      -             1               0.00%
```

我们也可以设置显示的列数。

```
>>>pd.set_option('display.max_columns',4)
>>>print(x.head())
>>>df.head()
Out[68]:
  Contract Name      Last Trade Date  ... Open Interest  Implied Volatility
0  IBM210326C00100000  2021-02-22 1:11PM EDT  ...             5             163.97%
1  IBM210326C00105000  2021-03-04 1:27PM EDT  ...             2              66.80%
2  IBM210326C00110000  2021-03-08 11:41AM EDT  ...            54              61.52%
3  IBM210326C00112000  2021-02-22 4:20PM EDT  ...             1              55.66%
4  IBM210326C00114000  2021-02-05 2:50PM EDT  ...             1               0.00%

[5 rows x 11 columns]
```

## 16.21 我们的模块：danl100

我们已经生成了一个名为danl100的Python模块。假设我们使用Python 3.9版本；可执行文件将是danl100_39.pyc。然而，网络服务器会阻止下载此类文件。我们的解决方案是分两步进行：首先下载zip文件，然后解压它。使用以下代码，我们可以将其下载到当前工作目录。

```
from download import download
path="http://datayyy.com/code_py/"
zipfile="danl100_39.zip"
infile=path+zipfile
download(infile, zipfile,replace=True)
```

`os.listdir()`函数可用于显示其存在。zip文件中包含的文件是danl100.pyc。解压文件后，我们可以使用import函数加载它。

```
>>>import danl100
>>>a=dir(danl100)
>>>print(a)
['CND', 'IRR_f', 'IRRs_f', 'NPER', 'PMT', 'PYTHON_MAGIC', 'R_dir', 'Rc_f',
 'Rm_f', '_4keys', '_RPython1', '_RPython2', '_RPython3', '_RPython4',
 '_RPython5', '_RPython6', '_RPython7', '_RPython8', '__builtins__',
 '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__',
 '__spec__', 'danl100', 'danl1200', 'danl1210', 'danl1300', 'danl1310',
 'hw1', 'hw2', 'hw3', 'hw4', 'hw5', 'hw6', 'hw7', '_keys1', '_keys2',
 '_keys3', '_keys4', '_keys5', 'addMatrix', 'bondPrice', 'bsCall',
 'compareR_Python', 'courses4DA', 'courses4DataAnalytics', 'dir2', 'dirMimicR',
 'dirPatternMinicR', 'duration', 'exp', 'finMajor', 'fvAnnuity', 'fvAnnuityDue',
 'fv_f', 'getCik', 'get_historical_prices', 'getwd', 'grep', 'helpZip', 'homework',
 'hw', 'keys2learnPythonModule', 'log', 'ls', 'magicWord2version', 'mean',
 'modified duration', 'mostUsedCommands', 'mostUsedCommands2', 'n_annuity',
 'npv_f', 'payback', 'payback_period', 'pi', 'pvAnnuity', 'pvAnnuityDue',
 'pvAnnuity_k_period_from_today', 'pvGrowingAnnuity', 'pvGrowingPerpetuity',
 'pvPerpetuity', 'pvPerpetuityDue', 'pv_excel', 'pv_f', 'r_continuous',
 'rateYan', 're', 'readLines', 'saveHelp', 'setwd', 'sign', 'sqrt', 'test',
 'tt', 'unzipRemoteZip']
```

要获取有关特定函数的更多信息，我们可以使用`help()`函数，如下所示。

```
>>>help(danl100.rateYan)
Help on function rateYan in module danl100:

rateYan(APR, type)
    Objective: from one APR to another effective rate and APR2
    APR : value of the given Annual Percentage Rate
    type : Converting method, e.g., 's2a', 's2q', 's2c'
           's2a' means from semi-annual to annual
           a for annual
           s for semi-annual
           q for quarterly
           m for monthly
           d for daily
           c for continuously

Example #1>>>rateYan(0.1,'s2a')
    [0.10250000000000004, 0.10250000000000004]

Example #2>>>rateYan(0.1,'q2c')
    0.098770450361485657
```

请注意，对于danl100模块，其他版本将是danl100_38.zip和danl100_37.zip，位于http://datayyy.com/code_py/下。

## 16.22 R与Python的比较

由于我们先学习了R，比较它们的相似函数是一个好主意。

## 16.23 try: 与 except: 的组合

本节为可选内容。在编写函数时，我们尝试预测可能出现的错误类型。其明显优势在于，程序员可以向未来的用户提供清晰的提示信息。当从远程位置下载数据时，我们的目标文件或数据可能不存在，或以不同格式存在。假设我们使用了错误的路径，将会出现错误信息。

```python
>>>import pandas as pd
>>>#path="http://datayyy.com/data_pickle/"#correct
>>>path="http://datayyy.com/data_csv/"    #wrong
>>>infile=path+"ff3Monthly.pickle"
>>>df=pd.read_pickle(infile)
```

错误信息的底部显示如下。

```
File "C:\Users\pyyan\Anaconda3\lib\urllib\request.py", line 494, in _call_chain
    result = func(*args)

File "C:\Users\pyyan\Anaconda3\lib\urllib\request.py", line 641, in http_error_default
    raise HTTPError(req.full_url, code, msg, hdrs, fp)

HTTPError: Not Found
```

为避免此类错误信息，可以使用 try: 和 except: 的组合，如下所示。

```python
def test(_infile):
    import pandas as pd
    try:
        df=pd.read_pickle(_infile)
        print("Good!")
        return(df)
    except:
        print("Bad")
        return(-1)
```

## 16.24 总结

在本章中，我们讨论了检索外部数据文件的各种方法。特别地，我们重点介绍了 `pd.read_csv()`、`pd.read_table()`、`pd.read_pickle()`、`pd.read_sas` 和 `pd.read_excel()`，其中 `pd` 是命令行中 Python 模块 pandas 的缩写：`import pandas as pd`。
在下一章，*第17章：数据输出*，我们将讨论导出数据和测试结果的各种方法。我们将重点介绍函数 `df.to_csv()`、`df.to_table()` 和 `df.to_pickle()`。

## 参考资料

- Python 3.9.0 文档，https://docs.python.org/3.9/index.html
- Python 括号入门，https://lerner.co.il/2018/06/08/python-parentheses-primer/
- Python 教程 — Python 3.9.0 文档，https://docs.python.org/3.9/tutorial/index.html
- *Pandas 设置选项*，https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.set_option.html
- Python read_fwf 示例，https://www.programcreek.com/python/example/101362/pandas.read_fwf
- 50大终极Python模块列表，https://catswhocode.com/python-modules-list/
- 在Windows上使用Python，https://docs.python.org/3.9/using/windows.html

## 附录A：执行以下R代码

```r
source('http://datayyy.com/rpy/week10.txt')
```

```
-----------------------------------------------------------------------
* Programming for Data Analytics          2022 by Yan              *
-----------------------------------------------------------------------
* .c1 R basics                    .c14 Python basics              *
* .c2 Simple R functions          .c15 Python modules             *
* .c3 Open data                   .c16 Python data input          *
* .c4 Data input                  .c17 Python data output         *
* .c5 Simple data manipulation                                  *
* .c6 Data output                                                *
* .c7 Loops,if else, logic or, and                               *
* .c8 Plot, graph and moving GIF                                 *
* .c9 Data, list, data.frame and list                            *
* .c10 Matrix manipulation                                       *
* .c11 String manipulation                                       *
* .c12 Introduction to R packages                                *
* .c13 Zip,SAS,Pickle,Google Drive [optional]                    *
-----------------------------------------------------------------------
* >.c17       # go to chapter 17                                 *
* >.uu        # go to the utility menu                           *
* >.rpy       # back to this menu                                *
-----------------------------------------------------------------------
```

## 附录B：要查看第16章的内容，我们输入 .c16

```r
> .c16
function(i)
{
* 1 Chapter 16: Data input
-----------------------------------------------------------------------
1  range() vs. np.arange() functions
2  np.random.choice(),np.random.seed(),np.random.rand()
3  pandas module
4  pd.read_excel() function
5  pd.date_range() function
6  pd.DataFrame() function
7  pd.read_csv() function   all input variables
8  pd.read_csv(), pd.read_sas()
9  show all columns
10  pd.read_excel() function
11  add an index column
12  pd.read_csv() example 2
13  pd.to_pickle(), pandas.read_pickle()
14  try: and except: combination
15  ff3Monthly.pkl with a different index
16  pd.read_pickle()
17  import yfinance as yf [not working anymore!!!]
18  Read an R data from Python
19  Summary
20  Links
21  Comparisons between R and Python

Example #1:>.c16   # see the above list
Example #2:>.c16(1) # see the 1st explanation
}
```

## 附录C：一个存放本课程/书籍pickle数据的网站

网页链接位于 http://datayyy.com/data_pickle/list.txt。

![](img/0652452c78b72830466692f6bfd32d0d_498_0.png)

## 练习

- 16.1 文本文件和二进制文件有什么区别？
- 16.2 我们能查看二进制文件吗？文本文件呢？
- 16.3 以下文件是文本文件吗？
  https://www.sec.gov/Archives/edgar/full-index/2021/QTR1/company.idx
- 16.4 什么是CSV文件？
- 16.5 编写一个Python程序，使用 `file.readlines()` 函数检索鸢尾花数据集。输入数据集的位置在 https://archive.ics.uci.edu/ml/machine-learning-databases/iris/。
- 16.6 完成与上述相同的操作，但同时使用 `pd.read_csv()` 和 `pd.read_table()` 函数。
- 16.7 我们如何显示pandas模块中所有内置函数？
- 16.8 try: 和 except: 组合的用途是什么？
- 16.9 pickle扩展名的数据集是什么格式？
- 16.10 pickle、pkl 或 p 扩展名的数据集之间有什么区别吗？
- 16.11 为什么我们应该关注pickle数据集？
- 16.12 查找 `pd.read_fwf()` 函数的用法。
- 16.13 与R函数 `set.seed()` 等效的Python函数是什么？
- 16.14 在R中，我们使用 `x=1:100` 来获取从1, 2, 3一直到100的一组值。Python中的等效函数是什么？
- 16.15 用于读取CSV文件的Python函数称为 `pd.read_csv()`。为什么它前面有一个名为 `pd` 的前缀？是否可以使用 `read_csv` 代替？
- 16.16 我们能使用 `pd.read_csv()` 来输入文本文件吗？
- 16.17 我们如何找到更多关于 `pd.read_table()` 的信息？
- 16.18 我们能使用 `pd.read_table()` 函数来导入CSV文件吗？
- 16.19 编写一个Python程序，从 http://gutenberg.org/files/1184/1184-0.txt 检索小说《基督山伯爵（大仲马）》。这部小说有多少行？
- 16.20 编写一个双重循环来下载所有SEC索引文件。位置在 https://www.sec.gov/Archives/edgar/full-index/。
- 16.21 从 `sas7bdat` R包中，我们有一个包含322个SAS数据集的列表。使用以下R代码，我们可以获取该列表。

```r
> library(sas7bdat)
> data(sas7bdat.sources)
> dim(sas7bdat.sources)
[1] 232  16
> head(sas7bdat.sources$url)
[1] "http://wps.ablongman.com/wps/media/objects/1108/1135330/depress.sas7bdat"
[2] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugprob.sas7bdat"
[3] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugtest.sas7bdat"
[4] "http://wps.ablongman.com/wps/media/objects/1108/1135330/environ.sas7bdat"
[5] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event1.sas7bdat"
[6] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event2.sas7bdat"
```

编写一个R程序来导出该列表。然后编写一个Python循环来下载所有SAS数据集。

### R与Python的比较

- 16.22 在R中，我们有一个名为 `read.csv()` 的函数。Python中的等效函数是什么？
- 16.23 对于R，我们知道它有一个名为 `read.csv()` 的函数。我们能设计另一个同名的 `read.csv()` 函数吗？
- 16.24 对于R，我们知道两个名为 `read.csv()` 和 `read.table()` 的函数可以互换使用。Python呢？
- 16.25 对于R，我们可以使用名为 `summary()` 的函数来检查数据集。Python有类似的函数吗？
- 16.26 对于R，我们可以使用 `readLines()` 函数来查看新数据集的结构。Python的类似函数是 `file.readlines()` 函数。这两个函数之间有什么主要区别？

## 第17章

## 数据框与数据输出

### 引言

由于许多金融、会计和经济数据都是时间序列数据，因此设计一个真正的日期变量非常重要。真正的日期变量可以定义如下：假设x是四月的最后一天，将其加1，我们将得到五月的第一天。在学习R语言时，我们知道数据框在数据处理方面扮演着重要角色；Python中也是如此。因此，我们将在本章中讲解Python的数据框。与R类似，我们有多种方式输出中间/处理后的数据或结果，例如`df.to_csv()`和`df.to_pickle()`，其中df是Python数据框，pickle是Python的一种扩展格式。此外，本章还提供了几个示例，例如如何生成`ff3Monthly.pickle`、`depress.pickle`和`titanic.pickle`。本章将涵盖以下主题：

- Python pandas模块包含的函数
- 如何生成真正的日期变量
- 增加40天以及两个日期之间的差值
- 从日期变量中获取年、月、日
- 如何使用Python生成数据框
- 显示Python数据框中的一列
- 显示前10行和后15行
- 显示从n1到n2行，以及从m1到m2列
- Python数据框的索引和值
- 输出为CSV、文本和pickle格式
- 生成`ff3Monthly.pickle`、`titanic.pickle`、`covid19.pickle`和`depress.pickle`
- R与Python的比较

### 17.1 Python pandas模块

首先，我们展示Python pandas模块包含的所有函数和子模块。

```python
>>>import pandas as pd
>>>a=dir(pd)
>>>print(dir(pd))
['BooleanDtype', 'Categorical', 'CategoricalDtype', 'CategoricalIndex', 'DataFrame', 'DateOffset', 'DatetimeIndex', 'DatetimeTZDtype', 'ExcelFile', 'ExcelWriter', 'Flags', 'Float32Dtype', 'Float64Dtype', 'Float64Index', 'Grouper', 'HDFStore', 'Index', 'IndexSlice', 'Int16Dtype', 'Int32Dtype', 'Int64Dtype', 'Int64Index', 'Int8Dtype', 'Interval', 'IntervalDtype', 'IntervalIndex', 'MultiIndex', 'NA', 'NaT', 'NamedAgg', 'Period', 'PeriodDtype', 'PeriodIndex', 'RangeIndex', 'Series', 'SparseDtype', 'StringDtype', 'Timedelta', 'TimedeltaIndex', 'Timestamp', 'UInt16Dtype', 'UInt32Dtype', 'UInt64Dtype', 'UInt64Index', 'UInt8Dtype', '__builtins__', '__cached__', '__doc__', '__docformat__', '__file__', '__getattr__', '__git_version__', '__loader__', '__name__', '__package__', '__path__', '__spec__', '__version__', '_config', 'hashtable', '_is_numpy_dev', '_libs', '_np_version_underlying1p18', '_testing', '_tslib', '_typing', '_version_meson', 'api', 'array', 'arrays', 'compat', 'concat', 'core', 'io', 'json_normalize', 'lreshape', 'melt', 'merge', 'merge_asof', 'merge_ordered', 'notna', 'notnull', 'offsets', 'option_context', 'options', 'pandas', 'period_range', 'pivot', 'pivot_table', 'plotting', 'qcut', 'read_clipboard', 'read_csv', 'read_excel', 'read_feather', 'read_fwf', 'read_gbq', 'read_hdf', 'read_html', 'read_json', 'orc', 'read_parquet', 'read_pickle', 'read_sas', 'read_spss', 'read_sql', 'read_sql_query', 'read_sql_table', 'read_stata', 'read_table', 'read_xml', 'reset_option', 'set_eng_float_format', 'set_option', 'show_versions', 'test', 'testing', 'timedelta_range', 'to_datetime', 'to_numeric', 'to_pickle', 'to_timedelta', 'tseries', 'unique', 'util', 'value_counts', 'wide_to_long']
```

在上图中，我们可以看到`to_pickle`（或`df.to_pickle`）函数，它用于导出pickle数据集。本章稍后将讨论此函数的用法。

### 17.2 使用pandas创建真正的日期变量

通过以下代码，我们使用Python pandas模块将整数转换为真正的日期变量。首先，让我们看看如何将一个整数（表示日期）转换为时间戳。

```python
>>>import pandas as pd
>>>a=20210413            # 一个整数
>>>a2=pd.to_datetime(a,format='%Y%m%d')
>>>a2.
```

对于最后一行，输入`a2.`后按Tab键，我们将看到与这个新定义的日期变量`a2`相关的所有函数。上半部分如下所示。

或者，我们可以应用`dir()`函数。

```python
>>>a3=dir(a2)
>>>print(a3)
['__add__', '__array_priority__', '__class__', '__delattr__', '__dict__', '__dir__',
'__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__',
'__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__',
'__pyx_vtable__', '__radd__', '__reduce__', '__reduce_ex__', '__repr__',
'__setattr__', '__setstate__', '__sizeof__', '__str__', '__sub__', '__subclasshook__',
'__weakref__', '_date_repr', '_freq', '_freqstr', '_repr_base', '_round', '_set_freq',
'_short_repr', '_time_repr', 'asm8', 'asobject', 'ceil', 'combine', 'ctime', 'date',
'day', 'day_name', 'day_of_week', 'day_of_year', 'dayofweek', 'dayofyear',
'days_in_month', 'daysinmonth', 'dst', 'floor', 'fold', 'freq', 'freqstr',
'fromisoformat', 'fromordinal', 'fromtimestamp', 'hour', 'is_leap_year',
'is_month_end', 'is_month_start', 'is_quarter_end', 'is_quarter_start',
'is_year_end', 'is_year_start', 'isocalendar', 'isoformat', 'isoweekday', 'max',
'microsecond', 'min', 'minute', 'month', 'month_name', 'nanosecond', 'normalize',
'now', 'quarter', 'replace', 'resolution', 'round', 'second', 'strftime',
'strptime', 'time', 'timestamp', 'timetuple', 'timetz', 'to_datetime64',
'to_julian_date', 'to_numpy', 'to_period', 'to_pydatetime', 'today', 'toordinal',
'tz', 'tz_convert', 'tz_localize', 'tzinfo', 'tzname', 'utctimetuple', 'utcnow',
'utcffset', 'value', 'week', 'weekday', 'weekofyear', 'year']
```

从上图中，我们可以找到一些相关函数，例如`date`、`year`、`month`等。

```python
>>>import pandas as pd
>>>a=20210413
>>>a2=pd.to_datetime(a, format='%Y%m%d')
>>>a2.year
Out[35]: 2021
>>>a2.month
Out[36]: 4
>>>a2.day
Out[37]: 13
>>>a2.date()
Out[38]: datetime.date(2021, 4, 13)
```

或者，我们可以用以下方式定义一个日期。

```python
>>>import pandas as pd
>>>a=20210413
>>>a3=pd.to_datetime(a, format='%Y%m%d').date()
>>>b='2021/04/13'
>>>b2=pd.to_datetime(b, format='%Y/%m/%d').date()
```

此外，我们可以使用`pd.date_range()`函数，如下所示。

```python
>>>import pandas as pd
>>>dates = pd.date_range("20200120", periods=40)
>>>dates
```

以下示例展示了`np.datetime64()`函数的用法。

```python
>>>import numpy as np
>>>a="2021-04-13"
>>>date1=np.datetime64(a)
```

### 17.3 使用datetime()创建真正的日期变量

存在一个Python datetime模块。首先，让我们看看这个模块包含哪些类型的函数。

```python
>>>import datetime
>>>x=dir(datetime)
>>>print(x)
['MAXYEAR', 'MINYEAR', '__builtins__', '__cached__',
'__doc__', '__file__', '__loader__', '__name__',
'__package__', '__spec__', 'date', 'datetime',
'datetime_CAPI', 'sys', 'time', 'timedelta',
'timezone', 'tzinfo']
```

让我们也看看`datetime()`函数。

```python
>>>import datetime
>>>x=datetime.datetime(2021,4,13)
```

现在，我们打印`x`和`x.date()`的值。

```python
>>>print(x)
2021-04-13 00:00:00
>>>print(x.date())
2021-04-13
```

两个日期值之间的差值具有`timedelta()`格式。

```python
>>>import datetime
>>>date1=datetime.datetime(2021,4,13)
>>>date2=datetime.datetime(2021,5,20)
>>>diff=date2-date1
>>>print(diff)
37 days, 0:00:00
```

请注意，我们不能简单地给`diff`加上10天，因为它不是一个整数。相关的错误信息如下所示。

```python
>>>diff+10
Traceback (most recent call last):
  Input In [78] in <cell line: 1>
    diff+10
TypeError: unsupported operand type(s) for +:
    'datetime.timedelta' and 'int'
```

相反，我们使用`diff.days`。

```python
>>>diff.days
Out[3]: 37
>>>diff.days+10
Out[4]: 47
```

有一个名为`date`的子模块。我们可以使用类似的代码来展示它包含的函数。

```python
>>>import datetime
>>>y=dir(datetime.date)
>>>print(y)
['__add__', '__class__', '__delattr__', '__dir__', '__doc__',
 '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__',
 '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__',
 '__ne__', '__new__', '__radd__', '__reduce__', '__reduce_ex__',
 '__repr__', '__rsub__', '__setattr__', '__sizeof__', '__str__',
 '__sub__', '__subclasshook__', 'ctime', 'day', 'fromisocalendar',
 'fromisoformat', 'fromordinal', 'fromtimestamp', 'isocalendar',
 'isoformat', 'isoweekday', 'max', 'min', 'month', 'replace',
 'resolution', 'strftime', 'timetuple', 'today', 'toordinal',
 'weekday', 'year']
```

以下是应用`datetime.date.today()`函数并从其输出中检索年、月、日变量的结果。

```python
>>>import datetime
>>>dd=datetime.date.today()
```

要获取所有关联的函数，我们使用`dir()`函数，如下所示。

## 17.4 pd.timestamp() 和 pd.dateoffset()

通常，我们不需要时间戳来记录小时、分钟、秒甚至毫秒。但是，我们可以使用 `ts.date()` 来获取所需的日期。这里，`ts` 代表时间戳。

```python
>>>import pandas as pd
>>>ts1 = pd.Timestamp('2021-04-13 08:30:00')
>>>print(ts1)
2021-04-13 08:30:00
>>>print(ts1.date())
2021-04-13
>>>ts2=ts1+pd.DateOffset(months=3)# move forward
>>>print(ts2)
2021-07-13 08:30:00
>>>print(ts2.date())
2021-07-13
>>>ts3=ts1+pd.DateOffset(months=-6)#move backward
>>>print(ts3)
2020-10-13 08:30:00
>>>print(ts3.date())
2020-10-13
```

当我们没有输入小时、分钟和秒的值时，它们的默认值都是零，如下所示。

```python
>>>ts= pd.Timestamp('2021-04-13')
>>>ts
Out[136]: Timestamp('2021-04-13 00:00:00')
```

## 17.5 Python 的数据框

在学习 R 时，我们知道数据框格式扮演着重要角色；对于 Python 也是如此。下面，我们将使用 pandas 模块中内置的 `pandas.DataFrame()` 函数来生成一个数据框。

```python
>>>import pandas as pd
>>>a=[1,2,3,4,9]
>>>x=pd.DataFrame(a)
>>>type(x)
Out[50]: pandas.core.frame.DataFrame
```

本章稍后将提供更多关于此数据类型的信息。此外，使用 `pandas.read_csv()` 或 `pandas.read_table()` 函数的输出也是数据框，如下所示。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_csv/"
>>>myfile='ibmMonthly.csv'
>>>infile=path+myfile
>>>df=pd.read_csv(infile)
>>>type(df)
Out[50]: pandas.core.frame.DataFrame
```

以下是使用 `pandas.read_table()` 函数的一个示例。

```python
>>>p1="https://archive.ics.uci.edu/ml/"
>>>p2="machine-learning-databases/"
>>>myfile="wine/wine.data"
>>>infile=p1+p2+myfile
>>>df2=pd.read_table(infile,sep=",")
>>>type(df2)
Out[51]: pandas.core.frame.DataFrame
```

下面，我们将以 `ff3Monthly.pickle` 数据集为例。本章稍后将展示如何从从 French 教授数据库下载的原始 CSV 文件生成这样的 pickle 数据。pickle 是 Python 数据格式的一种扩展名。

```python
>>>import pandas as pd
>>>import numpy as np
>>>path="http://datayyy.com/data_pickle/"
>>>myfile='ff3Monthly.pickle'
>>>infile=path+myfile
>>>df=pd.read_pickle(infile)
```

以下代码展示了数据的维度、头部、尾部，以及如何检索第一列和从 n1 到 n2 的行。

```python
>>>df.head(2)
Out[6]:
   DATE  MKT_RF    SMB    HML     RF
1  1926-07-01  0.0296 -0.023 -0.0287  0.0022
2  1926-08-01  0.0264 -0.014  0.0419  0.0025
>>>df.tail(2)
Out[7]:
      DATE  MKT_RF    SMB    HML     RF
1122  2019-12-01  0.0277  0.0068  0.0183  0.0014
1123  2020-01-01 -0.0011 -0.0311 -0.0626  0.0013
```

要获取列名，我们使用 `df.columns`，其中 `df` 是一个数据框，如下所示。

```python
>>>names=df.columns
>>>names
Out[13]: Index(['DATE', 'MKT_RF', 'SMB', 'HML', 'RF'], dtype='object')
```

要测试 DATE 列是否确实是真正的日期变量，我们可以通过 `type()` 函数打印其中一个观测值。

```python
>>>type(df)
Out[47]: pandas.core.frame.DataFrame
>>>type(df['DATE'])
Out[48]: pandas.core.series.Series
>>>a=df.iloc[0,0]
>>>a
Out[49]: datetime.date(1926, 7, 1)
```

## 17.6 数据框的索引

假设 `df` 是一个数据框。对于 R，我们使用 `dataframe()` 函数来获取数据框。Python 的索引与 R 中的行名非常相似。通过以下代码，我们可以检索 `ff3Monthly.pickle` 数据。

```python
>>>import pandas as pd
>>>import numpy as np
>>>path="http://datayyy.com/data_pickle/"
>>>myfile='ff3Monthly.pickle'
>>>infile=path+myfile
>>>df=pd.read_pickle(infile)
```

我们可以使用 `df.head()` 和 `df.index()` 函数来查看前几行和索引范围。

```python
>>>df.head(2)
Out[97]:
   DATE  MKT_RF   SMB    HML    RF
1  1926-07-01  0.0296  -0.023  -0.0287  0.0022
2  1926-08-01  0.0264  -0.014   0.0419  0.0025
>>>df.index
Out[98]: RangeIndex(start=1, stop=1124, step=1)
```

从上述结果可知，索引从 1 开始，到 1124 结束。本章稍后将展示如何生成 `ff3Monthly.pickle`。

## 17.7 df.to_csv()：保存为 csv 文件

在上面的标题中，`df` 被假定为一个 Python 数据框。首先，让我们通过一个使用随机数生成函数的例子来展示。

```python
>>>import pandas as pd
>>>import numpy as np
>>>x=pd.Series([4,6,8,2,np.nan,9,0])
>>>x2=pd.DataFrame(x,columns=['data'])
>>>x2.to_csv("test.csv")
```

完整的格式如下所示。

```python
df.to_csv(path_or_buf:
Optional[FilePathOrBuffer]=None, sep:
    str=",", na_rep: str="", float_format:
    Optional[str]=None, columns:
    Optional[Sequence[Label]]=None, header:
    Union[bool_t,
    List[str]]=True, index: bool_t=True,
    index_label:
Optional[Union[bool_t, str,
Sequence[Label]]]=None,
    mode: str="w", encoding: Optional[str]=None,
    compression: Optional[Union[str, Mapping[str,
    str]]]="infer", quoting: Optional[int]=None,
    quotechar: str='"', line_terminator:
    Optional[str]=None, chunksize:
    Optional[int]=None,
    date_format: Optional[str]=None, doublequote:
    bool_t=True, escapechar: Optional[str]=None,
    decimal:
    Optional[str]=".", errors: str="strict") ->
    Optional[str]
```

接下来，我们检索一个 Pickle 数据集，然后将其保存为 CSV 文件。

```python
>>>import pandas as pd
>>>path='http://datayyy.com/data_pickle/';
>>>myfile="ff3Monthly.pickle"
>>>infile=path+myfile
>>>outfile="ff3monthly.csv"
>>>df=pd.read_pickle(infile)
>>>df.head(2)
Out[92]:
          DATE  MKT_RF     SMB     HML      RF
1  1926-07-01  0.0296 -0.023 -0.0287  0.0022
2  1926-08-01  0.0264 -0.014  0.0419  0.0025
>>>df.to_csv(outfile)
```

## 17.8 from download import download

在 R 中，我们可以使用 `download.file()` 函数来下载远程数据集或文件。类似地，在 Python 中，我们可以使用 Python download 模块中的 `download()` 函数来完成同样的事情。

```python
>>>from download import download
>>>p1="http://mba.tuck.dartmouth.edu/pages/"
>>>p2="faculty/ken.french/ftp/"
>>>myfile="F-F_Research_Data_Factors_TXT.zip"
>>>infile=p1+p2+myfile
>>>download(infile,myfile)
```

运行最后一行后，我们将看到以下图像。

Downloading data from
http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp/F-F_Research_Data_Factors_TXT.zip (12 kB)

file_sizes: 100% |████████████████████████████████████████████████████████████| 12.4k/12.4k [00:00<00:00, 12.5MB/s]
Successfully downloaded file to F-F_Research_Data_Factors_TXT.zip

我们可以使用 `os.listdir()` 函数来仔细检查文件是否确实下载到了当前工作目录下。

```python
>>>import os
>>>a=os.listdir()
>>>print(a)
```

## 17.9 R readLines() 与 Python file.readlines()

回想一下，在 R 中，我们可以使用 `readLines()` 函数来读取文本文件，而无需考虑其分隔符，如逗号、制表符或其他分隔符。因此，我们可以使用此函数来探索新数据集甚至程序的结构。下面，我们有一个使用 R 的典型示例。

```r
>p1<-"https://www.sec.gov/Archives/"
>p2<-"edgar/full-index/"
>myfile<-"2021/QTR1/company.idx"
>infile<-paste0(p1,p2,myfile)
>x<-readLines(infile,n=50)
```

首先，让我们测试是否可以使用 `open()` 函数重新打开上述远程文件。

```python
>>>p1="https://www.sec.gov/Archives/"
>>>p2="edgar/full-index/"
>>>myfile="2021/QTR1/company.idx"
>>>infile=p1+p2+myfile
>>>file=open(infile,"r")  # see an error message
```

由于`open()`函数无法打开远程文件，我们首先使用`wget.download()`函数将数据文件下载到当前工作目录。之后，我们通过应用`file.readlines()`函数来检索数据，如下所示。

```python
import pandas as pd, numpy as np
from pprint import pprint
from download import download
path="http://datayyy.com/sec/y2000/QTR1/"
myfile="company.idx"
infile=path+myfile
outfile="company.txt"
download(infile, outfile)
#
file=open(outfile,"r")
df=file.readlines(1000)
pprint(df)
```

## 17.10 保存为文本文件

与R不同，Python数据框没有`df.to_table`属性。幸运的是，我们仍然可以使用`df.to_csv()`并指定合适的分隔符。在下面的代码中，使用制表符（"\t"）作为分隔符。

```python
>>>import pandas as pd
>>>path='http://datayyy.com/data_pickle/'
>>>myfile='sasList232.pickle'
>>>infile=path+myfile
>>>df=pd.read_pickle(infile)
>>>print(df.head())
>>>df.to_csv("sasList232.txt",sep='\t')
```

## 17.11 df.to_pickle()：保存为pickle文件

在下面的示例中，我们展示如何使用一个简单的数据集生成Pickle文件。

```python
>>>import numpy as np
>>>import pandas as pd
>>>np.random.seed(1234)  # 设置随机种子
>>>x=np.random.rand(10)
>>>y=np.random.randn(10)
>>>z=[x,y]              # 将它们组合在一起
>>>z2=np.mat(z)            # z2是一个矩阵
>>>df=pd.DataFrame(z2.T,columns=['x','y']) # z2.T用于转置
>>>df.to_pickle("test.pickle")
```

## 17.12 zipfile Python模块

通过使用上一节所示的代码，我们可以从French教授的数据库下载F-F_Research_Data_Factors_TXT.zip文件。与R的zip包类似，我们可以使用zipfile Python模块。第一个函数是`df.namelist()`，如下所示。

```python
>>>import zipfile
>>>x=zipfile.zipFile("ff3Monthly.zip")
>>>name=x.namelist()
>>>print(names)
>>>Out[174]: ['F-F_Research_Data_Factors.txt']
```

第二个函数是`df.read()`。

```python
>>>data=x.read(name[0])
```

在*第19章：简单数据操作*中，我们将进一步讨论这一点。

## 17.13 生成titanic.pickle

在https://github.com/datasciencedojo/datasets/blob/master/titanic.csv，我们可以查看数据集的结构。点击“Raw”后（https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv），我们将看到数据集（下面显示了顶部部分）。

```
PassengerId,Survived,Pclass,Name,Sex,Age,SibSp,Parch,Ticket,Fare,Cabin,Embarked
1,0,3,"Braund, Mr. Owen Harris",male,22,1,0,A/5 21171,7.25,,S
2,1,1,"Cumings, Mrs. John Bradley (Florence Briggs Thayer)",female,38,1,0,PC 17599,71.2833,C85,C
3,1,3,"Heikkinen, Miss. Laina",female,26,0,0,STON/O2. 3101282,7.925,,S
4,1,1,"Futrelle, Mrs. Jacques Heath (Lily May Peel)",female,35,1,0,113803,53.1,C123,S
5,0,3,"Allen, Mr. William Henry",male,35,0,0,373450,8.05,,S
6,0,3,"Moran, Mr. James",male,,0,0,330877,8.4583,,Q
7,0,1,"McCarthy, Mr. Timothy J",male,54,0,0,17463,51.8625,E46,S
8,0,3,"Palsson, Master. Gosta Leonard",male,2,3,1,349909,21.075,,S
9,1,3,"Johnson, Mrs. Oscar W (Elisabeth Vilhelmina Berg)",female,27,0,2,347742,11.1333,,S
10,1,2,"Nasser, Mrs. Nicholas (Adele Achem)",female,14,1,0,237736,30.0708,,C
11,1,3,"Sandstrom, Miss. Marguerite Rut",female,4,1,1,PP 9549,16.7,G6,S
12,1,1,"Bonnell, Miss. Elizabeth",female,58,0,0,113783,26.55,C103,S
13,0,3,"Saundercock, Mr. William Henry",male,20,0,0,A/5. 2151,8.05,,S
14,0,3,"Andersson, Mr. Anders Johan",male,39,1,5,347082,31.275,,S
```

下面，我们检索上述数据集并将其保存为pickle数据集。

```python
>>>import pandas as pd
>>>p1="https://raw.githubusercontent.com/"
>>>p2="datasciencedojo/datasets/master/"
>>>infile=p1+p2+"titanic.csv"
>>>df=pd.read_csv(infile)
>>>df.head()
```

```
Out[34]:
   PassengerId  Survived  Pclass  ...      Fare Cabin  Embarked
0            1         0       3  ...    7.2500   NaN         S
1            2         1       1  ...   71.2833   C85         C
2            3         1       3  ...    7.9250   NaN         S
3            4         1       1  ...   53.1000  C123         S
4            5         0       3  ...    8.0500   NaN         S

[5 rows x 12 columns]
```

要查看所有列，我们需要设置相关选项。

```python
>>>pd.set_option('max_columns', None)
>>>df.head()
Out[37]:
   PassengerId  Survived  Pclass
0            1         0       3
1            2         1       1
2            3         1       3
3            4         1       1
4            5         0       3

                                          Name     Sex   Age  SibSp
0                      Braund, Mr. Owen Harris    male  22.0      1
1  Cumings, Mrs. John Bradley (Florence Briggs Th...  female  38.0      1
2                         Heikkinen, Miss. Laina  female  26.0      0
3       Futrelle, Mrs. Jacques Heath (Lily May Peel)  female  35.0      1
4                           Allen, Mr. William Henry    male  35.0      0

   Parch            Ticket     Fare Cabin Embarked
0      0         A/5 21171   7.2500   NaN        S
1      0          PC 17599  71.2833   C85        C
2      0  STON/O2. 3101282   7.9250   NaN        S
3      0            113803  53.1000  C123        S
4      0            373450   8.0500   NaN        S
```

最后一步，我们将其保存为pickle数据集。

```python
>>>x.to_pickle("titanic.pickle")
```

## 17.14 从SAS生成depress.csv

在*第13章：R包简介*中，我们知道通过R的sas7bdat包可以获取323个SAS数据集的列表。下面，使用R我们可以获取一个链接。

```r
> library(sas7bdat)
> data(sas7bdat.sources)
> head(sas7bdat.sources$url)
[1] "http://wps.ablongman.com/wps/media/objects/1108/1135330/depress.sas7bdat"
[2] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugprob.sas7bdat"
[3] "http://wps.ablongman.com/wps/media/objects/1108/1135330/drugtest.sas7bdat"
[4] "http://wps.ablongman.com/wps/media/objects/1108/1135330/environ.sas7bdat"
[5] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event1.sas7bdat"
[6] "http://wps.ablongman.com/wps/media/objects/1108/1135330/event2.sas7bdat"
```

第一个数据集是depress.sas7bdat数据集。通过将链接复制到Python中，我们可以生成相关的Pickle数据集。

```python
>>>import pandas as pd
>>>p1="http://wps.ablongman.com/wps/media/"
>>>p2="objects/1108/1135330/"
>>>myfile="depress"
>>>infile=p1+p2+myfile+".sas7bdat"
>>>outfile=myfile+".csv"
>>>df=pd.read_sas(infile)

>>>df.head()
Out[40]:
   ID   AGE    IQ  ANXIETY  DEPRESS  SLEEP  SEX  LIFESAT  WEIGHT  SATLIFE
0  1.0  39.0  94.0      2.0      2.0    2.0  2.0      2.0     4.9      0.0
1  2.0  41.0  89.0      3.0      2.0    2.0  2.0      2.0     2.2      0.0
2  3.0  42.0  83.0      2.0      3.0    2.0  2.0      2.0     4.0      0.0
3  4.0  30.0  99.0      2.0      2.0    2.0  2.0      2.0    -2.6      0.0
4  5.0  35.0  94.0      2.0      1.0    1.0  2.0      1.0    -0.3      1.0

   GENDER  SLEEP1  NEWIQ  NEWAGE
0     0.0     0.0   2.21  1.5424
1     0.0     0.0  -2.79  3.5424
2     0.0     0.0  -8.79  4.5424
3     0.0     0.0   7.21 -7.4576
4     0.0     1.0   2.21 -2.4576
```

要将数据保存为CSV文件，我们有以下代码。

```python
>>>df.to_csv(outfile, index=None)
```

请注意，在上面的代码中，`index=None`类似于R中`write.csv()`函数的`row.names=F`。目的是避免在索引列没有特殊意义时写入额外的索引列。本章后面我们将展示索引有时具有特殊含义。

```python
>>>df.to_pickle(outfile, index=None)
```

## 17.15 生成ff3monthly.pickle

Fama-French三因子模型在金融领域被广泛使用。要运行三因子模型，我们需要这三个因子的时间序列数据。为此，我们生成了一个名为ff3Monthly.pickle的pickle数据集。让我们看看它的结构。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_pickle/"
>>>ff="ff3Monthly.pickle"
>>>infile=path+ff
>>>df=pd.read_pickle(infile)
```

现在，让我们打印前几行。

```python
>>>df.head(2)
Out[162]:
          DATE  MKT_RF     SMB     HML      RF
1  1926-07-01  0.0296  -0.023  -0.0287  0.0022
2  1926-08-01  0.0264  -0.014   0.0419  0.0025
```

然后，我们想确认日期列确实是真正的日期格式。

```python
>>>d=x['DATE'].loc[1]
>>>d
Out[166]: datetime.date(1926, 7, 1)
```

以下代码将从CSV文件读取，然后生成这样的pickle数据集。

```python
import pandas as pd
import numpy as np
path="http://datayyy.com/data_csv/"
myfile="ff3Monthly.csv"
infile=path+myfile
df=pd.read_csv(infile,skiprows=3) # 跳过3行
df.columns=["DATE","MKT_RF","SMB","HML","RF"]
dd=[]
n=np.shape(df)[0] # 行数
a='%Y%m%d'
for i in range(0,n):
    a=df['DATE'][i]*100+1
    dd.append(pd.to_datetime(a,format=a).date())
#
df['DATE']=dd
df['MKT_RF']=df["MKT_RF"]/100
df['SMB']=df["SMB"]/100
df['HML']=df["HML"]/100
df['RF']=df["RF"]/100
df.to_pickle("ff3Monthly.pkl")
```

## 17.16 生成 ff3monhtly2.pkl

本节内容与前一节非常相似，但有两处修改：首先，将四行代码合并为一行；其次，我们使用日期变量作为索引列。

```python
import numpy as np
path="http://datayyy.com/data_csv/"
myfile="ff3Monthly.csv"
infile=path+myfile
df=pd.read_csv(infile,skiprows=3)
df.columns=["DATE","MKT_RF","SMB","HML","RF"]
n=np.shape(df)[0]
dd=[]
a='%y%m%d'
for i in range(0,n):
    a=df['DATE'][i]*100+1
    dd.append(pd.to_datetime(a,format=a).date())
#
df['DATE']=dd
df.iloc[:,1:]=df.iloc[:,1:]/100  # 第一处修改
df2=pd.DataFrame(data=df.iloc[:,1:],dtype=float)
df3=df2.set_index(df['DATE']) # 第二处修改
df3.to_pickle("ff3Monthly2.pkl")
```

df3 的前几行如下所示。

```
>>>df3.head(2)
out[93]:

          MKT_RF    SMB    HML    RF
DATE
1926-07-01  0.0296 -0.0230 -0.0287  0.0022
1926-08-01  0.0264 -0.0140  0.0419  0.0025
```

感兴趣的学生和读者可以在 http://datayyy.com/data_pickle/ff3Monthly2.pkl 下载该数据集。

## 17.17 生成 covid19.pickle

在 https://github.com 上使用关键词“covid19”进行搜索，我们会找到大量链接。顶部部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_517_0.png)

排名第一的仓库位于 https://github.com/pomber/covid19。我们首先下载 zip 文件，然后解压。其中一个 CSV 文件名为 `time_series_covid19_confirmed_global.csv`。其前几行（包含几列）如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_517_1.png)

使用以下代码，我们可以生成一个 pickle 数据集。

```python
import pandas as pd
path="http://datayyy.com/data_csv/"
myfile="time_series_covid19_confirmed_global.csv"
infile=path+myfile
df=pd.read_csv(infile)
print(df.head())
df.to_pickle("covid19.pickle")
```

## 17.18 R 与 Python 的比较

为了比较 R 和 Python，我们针对日期变量、数据框和数据输出提供了以下三个表格。

### 表 17.1 真实的日期变量：R 与 Python 的比较

| 内容 | R | Python |
| :--- | :--- | :--- |
| 定义一个日期 | dd=as.Date("2021-4-13") | import datetime<br>dd=datetime.datetime(2021,4,13) |
| 增加 40 天 | dd<-as.Date("2021-4-13")<br>dd+40<br>[1] "2021-05-23" | import datetime<br>date1=datetime.datetime(2021,4,13)<br>date2=date1+datetime.timedelta(40) |
| 一组值 | as.Date("4/13/2021",format="%m/%d/%Y")<br>seq(date1,by=1,length.out=40) | import pandas as pd<br>dates=pd.date_range("20210313", periods=40) |
| 今天 | > today<-Sys.Date()<br>> today<br>[1] "2021-04-11" | import datetime<br>today=datetime.datetime.today()<br>today.date() |
| 两个日期之间的差值 | d1<-as.Date("2021-04-13")<br>d2int<-20210520<br>d2<-as.Date(as.character(date2int),format="%Y%m%d")<br>diff=d2-d1<br>as.integer(diff)+10 | import datetime<br>date1=datetime.datetime(2021,4,13)<br>date2=datetime.datetime(2021,5,20)<br>diff=date2-date1<br>print(diff)<br>diff.days+10 |
| 获取年、月、日 | today<-Sys.Date()<br>today<br>[1] "2021-04-12"<br>year <-format(today,"%Y")<br>month<-format(today,"%m")<br>day <-format(today,"%d")<br>as.integer(year) #[1] 2021<br>as.integer(month) #[1] 4<br>as.integer(day) #[1] 12 | import datetime<br>today=datetime.date.today()<br>year=today.strftime("%Y")<br>month=today.strftime("%m")<br>day=today.strftime("%d") |
| 整数转换为日期变量 | a<-20210413<br>b<-toString(a)<br>as.Date(b,"%Y%m%d")<br>[1] "2021-04-13"<br>> as.Date(b,"%Y%m%d")+40<br>[1] "2021-05-23" | import pandas as pd<br>a=20210413<br>a2=pd.to_datetime(a, format='%Y%m%d').date() |

接下来，我们比较 R 和 Python 的数据框。在下表中，df 代表数据框。

### 表 17.2 R 与 Python 数据框的比较

| 内容 | R | Python |
| :--- | :--- | :--- |
| 列名 | colnames(df) | df.columns |
| 行名（索引） | rownames(df) | df.index |
| 获取一列 | df$MKT_RF<br>df[,1] | df['MKT_RF']<br>df.iloc[:,1] |
| 应用 head() 函数 | head(df)<br>head(df,20) | df.head()<br>df.head(20) |
| 应用 tail() 函数 | tail(df)<br>tail(df,20) | df.tail()<br>df.tail(20) |
| 获取前 10 行 | head(df,10)<br>df[1:10,] | df.head(10)<br>df.iloc[0:9,:] |
| 维度 | dim(df) | np.shape(df) |
| 行数 | nrow(df)<br>dim(df)[1] | len(df)<br>np.shape(df)[0] |
| 列数 | ncol(df)<br>dim(df)[2] | np.shape(df)<br>np.shape(df)[1] |
| 从第 n1 行到第 n2 行 | df[n1:n2,] | df.iloc[(n1-1):(n2-1),:] |
| 从第 m1 列到第 m2 列 | df[,m1:m2] | df.iloc[:,n1:n2] |

下表比较了 R 和 Python 在数据输出方面的差异。

### 表 17.3 R 与 Python 数据输出的比较

| 内容 | R | Python |
| :--- | :--- | :--- |
| 将数据输出到 CSV 文件 | write.csv()<br>write.table() | import pandas as pd<br>df.to_csv() |
| 将数据输出到文本文件 | write.table() | import pandas as pd<br>df.to_table() |
| 将数据输出到 RData (pickle) | save()<br>saveRDS() | import pandas as pd<br>df.to_pickle() |

## 17.19 总结

在本章中，我们讨论了三个部分。首先，我们讨论了如何生成一个真实的日期变量，例如如何赋值日期变量、给日期变量增加 n 天、计算两个日期变量之间的差值，以及从日期变量中获取年、月、日。其次，我们讨论了 Python 数据框，并将其与 R 中的数据框进行了比较。最后，我们展示了如何将数据导出为 CSV、文本或 pickle 数据集。我们讨论了 df.to_csv() 和 df.to_pickle() 函数。最后，我们提供了一些示例，例如如何生成 ff3monthly.pickle、titanic.pickle 和 covid19.pickle。

在下一章，*第 18 章：Python 循环与条件*，我们将讨论各种循环，例如 for 循环和 while 循环。此外，我们将解释如何使用各种条件来引导和重定向程序的流程。

## 参考文献

- Python 3.9.0 documentation, https://docs.python.org/3.9/index.html
- Python parentheses primer, https://lerner.co.il/2018/06/08/python-parentheses-primer/
- Python Tutorial — Python 3.9.0 documentation, https://docs.python.org/3.9/tutorial/index.html
- Python, pd.DatetimeIndex, https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DatetimeIndex.html
- Python zipfile module, https://docs.python.org/3/library/zipfile.html
- Sergi's Blog, Tips on Working with Datetime Index in pandas, http://sergilehkyi.com/tips-on-working-with-datetime-index-in-pandas/#:~:text=By%20default%20pandas%20will%20use%20the%20first%20column,it%20can%20preprocess%20your%20datetime%20data%20during%20import.
- SEC filing, https://pypi.org/project/sec-edgar-downloader/

## 附录 A：要查看第 17 章的内容，我们输入 .c17

```r
> .c17
function(i){
" i  第 17 章：Python 数据输出
- -----------------------------------------------
1  pandas 模块
2  datetime 模块
3  赋值一个日期
4  获取年、月、日
5  date1 = date1 + 40
6  pd.date_range() 函数
7  两个日期之间的差值
8  pd.DataFrame() 函数
9  获取列名
10 获取索引（行名）
11 df.head() 和 df.tail()
12 前 n 行和后 n 行
13 选择一列
14 选择从第 n1 行到第 n2 行
15 选择从第 m1 列到第 m2 列
16 保存为 CSV 或文本文件
17 保存为 pickle (Python) 文件
18 生成 ff3Monthly.pickle 数据集
19 视频
20 链接
21 R 与 Python 的比较

示例 #1:>.c17  # 查看上面的列表
示例 #2:>.c17(1) # 查看第 1 项的解释
```

## 练习

17.1 真实的日期变量的定义是什么？
17.2 为什么我们需要关心真实的日期变量？
17.3 生成 2021 年的 365 天。
17.4 假设今天是 4/14/2021。我们如何生成从今天起三周后的另一天？四周前的今天？
17.5 我们可以使用 pd.Timestamp() 函数来定义日期变量吗？
17.6 np.datetime64() 函数的用途是什么？
17.7 以下两行与 wget.download() 函数相关的 Python 代码有什么区别？
name1=wget.download(infile)
name1=wget.download(infile,outfile)
17.8 将文件或数据集下载到当前目录后，我们如何再次确认其存在？
17.9 编写一个 Python 程序，从以下六个 SAS 数据集生成对应的 CSV 文件。
> library(sas7bdat)
> data(sas7bdat.sources)

## 数据框与数据输出

493

![](img/0652452c78b72830466692f6bfd32d0d_523_0.png)

所有变量定义均可在 student.txt 文件中找到。

17.17 首先，生成一个包含2022年所有日期的向量（我们称之为 dd）。然后，生成两个具有相同观测数量的列（我们称之为 data1 和 data2）。data1 包含从均匀分布中抽取的随机数，而 data2 包含从标准正态分布中抽取的随机值。基于此，通过组合 data1 和 data2，并使用 dd 作为它们的索引，生成一个 Python 数据框。为确保获得相同的随机数集合，请使用种子 12345。

17.18 编写一个 Python 函数，使用 https://github.com/pomber/covid19 处的数据集来更新我们的 covid19.pickle 数据集。

----------R 与 Python 的比较 ----------------------

17.19 对于 R，read.csv() 和 read.table() 函数是否可以互换使用？请展示一些示例，例如使用 read.table() 读取 CSV 文件，或使用 read.csv() 读取文本文件。

17.20 对于 Python，df.to_csv() 是否可以替代 R 中的 read.csv() 和 read.table()？

## 第 18 章

## PYTHON 循环与条件

### 简介

与 R 类似，循环和条件对于 Python 也很重要。对于 R，我们已经了解到有两种类型的循环：for 循环和 while 循环。Python 也是如此；例如，我们可以使用双重 for 循环来下载所有 SEC 索引文件。Python 还使用各种类型的条件，如 if()、if-else 和 if-elif-else，在处理数据和调用各种函数时引导我们的逻辑流程。逻辑运算符 'and'、'or' 和 'not' 在我们设置条件时被广泛使用。因此，我们将讨论它们的应用。本章将涵盖以下主题：

- for 循环
- 使用 for 循环设计更好的 NPV 函数
- 值的递增：i=i+1 与 i+=1
- while 循环
- 嵌套循环
- if() 条件
- if-else 与 if-elif，以及 if-elif-else 组合
- 嵌套条件
- 逻辑运算符 'and'、'or' 和 'not'

### 18.1 for 循环

与 R 类似，for 循环可能是最常用的循环；其简单性可能是其受欢迎的主要原因。最简单的形式如下所示。我们的任务是逐个打印 x 中包含的所有值。代码的第一行定义了一个名为 x 的变量。

```
x= [1, 5, -2,10]
for i in x:
    print(i)
```

5
-2
10

在上面的代码中，我们没有指定起始下标。相反，在下面的代码中，我们尝试指定起始和结束计数。

```
x= [1, 5, -2,10]
n=len(x)
for i in range(0,n):
    print(x[i])
```

由于输出相同，此处省略以节省空间。在上面的代码中，请注意 range() 函数。类似地，我们可以将 x 定义为元组。

```
x=(1, 5, -2,10)
for(i in x):
    print(i)
```

### 18.2 搜索 IRR

IRR（内部收益率）被定义为使项目 NPV（净现值）等于零的折现率。因此，我们可以使用循环来计算不同折现率下的多个 NPV。然后，我们将所有 NPV 从高到低排序。对应于最小 NPV 的折现率将是我们估计的 IRR。在下面的代码中，我们假设第一个利率是我们的 IRR。如果绝对值低于当前 NPV，我们就用下一个利率替换旧的 IRR。我们继续这个过程，直到估计完最后一个 NPV。

```
import numpy_financial as npf
cashflows=[-155_000,50_000,35_000,50_100,34_234]
n=100000
#
initial=cashflows[0]
cashflows[0]=0
rate=0.1
npv_old=abs(npf.npv(0.1,cashflows)+initial)
#
IRR=rate
tiny=0.00001
for i in range(0,n):
    rate=i*tiny
    npv_new=abs(npf.npv(rate,cashflows)+initial)
    if npv_new<npv_old:
        irr=rate
        npv_old=npv_new
#
print("irr=",irr)
0.03783
```

我们可以使用以下代码来验证此 IRR 是否导致零 NPV。

```
print(npf.npv(irr,cashflows)+initial)
```

### 18.3 使用 for 循环设计更好的 NPV 函数

NPV（净现值）定义为所有现金流入（收益）的现值减去所有现金流出（成本）的现值。

NPV=pv(所有收益) – pv(所有成本) (1)

如果我们定义现金流入（流出）为正（负）值，那么 NPV 可以简化为所有折现现金流的总和。

NPV=pv(所有现金流) (2)

假设我们有 n 个现金流，包括我们的初始投资。那么，我们有以下公式：

NPV = sum (FV_i/(1+R)^i), i=0, 1, 2,..., n, (3)

其中 FV_i 是第 i 期末的未来值（当 i=0 时，FV_0 就是现值本身，它通常是我们的初始投资），R 是折现率，n 是现金流的数量。假设我们有以下折现率和现金流。

```
>>> rate=0.05
>>> cashflows=[-100_000,30_000,40_000,50_000,20_000]
```

在上面的代码中，我们分配了两个由逗号分隔的值。此外，30_000 与 30,000 相同。从前面的章节中，我们了解到可以应用 numpy_financial.npv() 函数。

```
import numpy_financial as npf
rate,cashflows=0.05,[-100_000,30_000,40_000,50_000,20_000]
#
initial_cashflow = cashflows[0]
cashflows[0] = 0
npv=npf.npv(rate, cashflows) + initial_cashflow
#
print(round(npv,2))
24498.54
```

从上面的代码可以看出，获取初始值并将第一个现金流赋值为零相当繁琐。原因是 numpy_financial.npv() 实际上是一个现值函数，它假设第一个现金流发生在时间 1。因此，我们必须将第一个现金流赋值给一个名为 initial_cashflow 的新变量，并将零赋值给 cashflows[0]。显然，这不是一个好的设计。因此，我们可以使用 for 循环设计一个更好的 NPV 函数，如下所示。

```
def npv_f(rate, cashflows):
    total = 0.0
    for i in range(0,len(cashflows)):
        total += cashflows[i] / (1 + rate)**i
    return total
```

在上面的代码中，我们应用了 range() 函数。回想一下，对于 range(0,n)，我们将得到从 0, 1, 2, 直到 n-1 的值。调用我们的 npv_f() 函数很简单，如下所示。

```
rate=0.05
cflows=[-100_000,30_000,40_000,50_000,20_000]
npv=npv_f(rate,cflows)
round(npv,2)
out[47]: 24498.54
```

### 18.4 双重循环

与 R 类似，Python 中也可以有双重 for 循环。

```
# 双重 for 循环
for i in range(0,5):
    for j in range(2,8):
        n=2*i + j
        print(n)
        # 此处有更多代码
```

让我们看另一个例子：从1993年第一季度到2021年第一季度；换句话说，我们有两个循环：年份变量从1993年到2021年，季度变量从1（代表第一季度）到4（代表第四季度）。

```python
# 双重for循环
for year in range(1993,2021):
    for quarter in range(1,5):
        x=str(year)+"Q"+str(quarter)
        print(x)
```

前几行和后几行如下所示。

```
1993Q1
1993Q2
1993Q3
1993Q4

2020Q1
2020Q2
2020Q3
2020Q4
```

在上面的代码中，`str()`函数被应用于年份和季度，将它们转换为字符串。

## 18.5 模拟R语言的readLines()函数

对于R语言，我们有`readLines()`函数。这个函数在读取文本文件并探索其数据结构时非常方便。例如，使用以下代码，我们可以获取2021年第一季度的SEC季度索引文件并查看其结构。

```r
>p1="https://www.sec.gov/Archives/"
> p2="edgar/full-index/"
> file="2021/QTR1/company.idx"
> infile=paste0(p1,p1,file)
> #x=readLines(infile)
> x2=readLines(infile,20)
```

以下代码通过使用`readlines()`函数在Python中定义了一个`readLines()`函数。由于我们不能使用`readlines()`函数访问远程数据，我们必须先下载数据集。

```python
def readLines(infile):
    import wget
    a=wget.download(infile)
    file=open(a,"r")
    x=file.readlines()
    return(x)
```

基于上述代码，我们可以尝试以下示例。

```python
>>>p1="https://www.sec.gov/Archives/"
>>>p2="edgar/full-index/"
>>>file="2021/QTR1/company.idx"
>>>>infile=p1+p2+file
>>>>x=readLines(infile)
```

上述函数仍然缺少一个功能：输入前n行的数字n。对于readLines2()函数，我们添加了这个功能。n的默认值为20，如下所示。

```python
def readLines2(infile,n=20):
    import wget
    outfile='tt.txt'
    a=wget.download(infile,outfile)
    with open(outfile, "r") as f:
        counter = 0
        x=[]
        for line in f:
            #print(line)
            x.append(line)
            counter += 1
            if counter==n:
                break
    return(x)
```

## 18.6 获取所有SEC索引的表头

假设我们对2021年第一季度感兴趣。我们可以手动下载其季度索引文本文件。首先，访问 https://www.sec.gov/Archives/edgar/full-index/，进入2021年，然后进入QTR1。名为company.idx的文件就是我们的目标文本文件。

```python
# 假设上述readLines2()函数可用
# import os
# os.remove("tt.txt")
```

```python
p1="https://www.sec.gov/Archives/"
p2="edgar/full-index/"
file="2021/QTR1/company.idx"
infile=p1+p2+file
x=readLines2(infile,n=4)
```

df的内容如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_530_0.png)

现在，我们可以编写一个双重循环来获取所有表头，即每个季度索引文件的前10行。

```python
def readLines3(infile,n=20):
    import os
    import wget
    outfile='tt.txt'
    if(os.path.isfile("tt.txt")==True):
        os.remove(outfile)
    a=wget.download(infile,outfile)
    with open(outfile, "r") as f:
        counter = 0
        x=[]
        for line in f:
            #print(line)
            x.append(line)
            counter += 1
            if counter==n:
                break
    return(x)
```

在上面的代码中，请注意以下两行。有一个章节末尾的问题与这两行相关。

```python
if(os.path.isfile("tt.txt")==True):
    os.remove(outfile)
```

接下来，我们尝试下载这些文件。

```python
path="http://datayyy.com/sec/y"
for year in range(2000, 2001):
    for quarter in range(1,5):
        p2=str(year)+"/QTR"+str(quarter)
        infile=path+p2+"/company.idx"
        print(infile)
        x=readLines3(infile,5)
        print(x)
```

## 18.7 值的递增：i=i+2 vs. i+=2

对于R语言，如果我们打算在循环中将一个中间变量增加2，我们有以下代码：

```r
i=1            # 初始值
while(i<20){
    i=i+2      # 每轮增加2
}
```

这对于while循环（将在下一节讨论）非常有用。对于Python，我们可以用以下方式编写相同的代码：

```python
i=1
while(i<20):
    i+=2
```

这对于减法、乘法和除法也适用。它们的典型格式如下所示。

```python
a-=1.5    # 等同于 a=a-1.5
b*=12.5   #               b=b*12.5
c/=3.5    #               c=c/3.5
```

## 18.8 Python的while循环

在本书的前半部分，我们已经学习了R语言的while循环。Python的逻辑是相同的：我们通常有一个初始值、一个中断循环的条件，以及一行用于递增i变量值的代码。

```python
i=1
while(i<10):
    print(i)
    i+=1
```

请注意，最后一行中的i+=1等同于i=i+1。

## 18.9 break命令

与R语言一样，Python也有一个break命令，如下所示。

```python
i=1
while(2==2):
    print(i)
    i+=1
    if(i>10):
        break
```

## 18.10 通过while循环估算增长型永续年金

假设我们的初始现金流是100美元（在第一年末）。在第一次支付后，现金流将以每年1%的恒定增长率永远增长。当折现率为每年4.5%时，现值是多少？根据金融学，我们有以下公式。

PV(增长型永续年金)=c1/(R-g), (4)

其中c1是第一期末的现金流，R是折现率，g是恒定增长率。在上述情况下，其现值为100/(0.05-0.01)=2500。我们可以使用以下代码（它说明了while循环的用法）。停止标准是当当前现值（未来现金流的现值）小于预定的微小值时。

```python
c1=100
g=0.01
R=0.05
tiny=0.001
def pv_f(fv,R,n):
    pv=fv/(1+R)**n
   return(pv)
#
i=1
pv=pv_f(c1,R,i)
total=pv
while(pv>tiny):
    i+=1
    fv=c1*(1+g)**(i-1)
    pv=pv_f(fv,R,i)
    total+=pv
#
print(total)
2499.975556342014
```

## 18.11 示例：导出所有SAS数据集

首先，我们获取一个名为sasList232.pickle的pickle数据集。使用以下代码，我们可以将其赋值给x。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_pickle/"
>>>file="sasList232.pickle"
>>>infile=path+file
>>>df=pd.read_pickle(infile)
>>>df.head()
```

```
Out[103]:
  filename accessed ... winunix endianness
0 depress.sas7bdat 2014-04-20 18:27:53 ... little windows
1 drugprob.sas7bdat 2014-04-20 18:27:58 ... little windows
2 drugtest.sas7bdat 2014-04-20 18:28:06 ... little windows
3 environ.sas7bdat 2014-04-20 18:28:07 ... little windows
4 event1.sas7bdat 2014-04-20 18:28:08 ... little windows
```

由此，我们必须更改选项以查看所有列。

```python
>>>pd.set_option('display.max_columns',None)
>>>df.head(3)
```

```
Out[106]:
  filename accessed uncompressed gzip \n0 depress.sas7bdat 2014-04-20 18:27:53 1740800.0000% 290500.0000%
1 drugprob.sas7bdat 2014-04-20 18:27:58 70553600.0000% 23746400.0000%
2 drugtest.sas7bdat 2014-04-20 18:28:06 97587200.0000% 5914900.0000%

  bzip2 xz \n0 238400.0000% 215600.0000%
1 20452300.0000% 18312400.0000%
2 2336500.0000% 3583200.0000%

  url PKGversion message \n0 http://wps.ablongman.com/wps/media/objects/110... 50.0000% OK
1 http://wps.ablongman.com/wps/media/objects/110... 50.0000% OK
2 http://wps.ablongman.com/wps/media/objects/110... 50.0000% OK

  SASrelease SAShost OSversion OSmaker OSname winunix endianness
0 7.0000M0 WIN_NT NaN WIN NaN little windows
1 7.0000M0 WIN_NT NaN WIN NaN little windows
2 7.0000M0 WIN_NT NaN WIN NaN little windows
```

对于R语言，我们使用colnames()函数获取所有列名。对于Python，我们使用等效的df.columns，如下所示。

```python
>>>df.columns
```

```
Out[107]:
Index(['filename', 'accessed', 'uncompressed', 'gzip', 'bzip2',
       'xz', 'url','PKGversion', 'message', 'SASrelease',
       'SAShost', 'OSversion','OSmaker', 'OSname', 'winunix',
       'endianness'], dtype='object')
```

从上图中，我们对url变量感兴趣。对于Python，我们获取一行。

```python
>>>names=df['filename']
>>>links=df['url']
>>>pd.set_option('display.max_colwidth',None)
>>>links.head(10)
Out[118]:
0    http://wps.ablongman.com/wps/media/objects/1108/1135330/depress.sas7bdat
1    http://wps.ablongman.com/wps/media/objects/1108/1135330/drugprob.sas7bdat
2    http://wps.ablongman.com/wps/media/objects/1108/1135330/drugtest.sas7bdat
3    http://wps.ablongman.com/wps/media/objects/1108/1135330/environ.sas7bdat
4    http://wps.ablongman.com/wps/media/objects/1108/1135330/event1.sas7bdat
5    http://wps.ablongman.com/wps/media/objects/1108/1135330/event2.sas7bdat
6    http://wps.ablongman.com/wps/media/objects/1108/1135330/event3.sas7bdat
7    http://wps.ablongman.com/wps/media/objects/1108/1135330/event4.sas7bdat
8    http://wps.ablongman.com/wps/media/objects/1108/1135330/firstsex.sas7bdat
9        http://wps.ablongman.com/wps/media/objects/1108/1135330/gpa.sas7bdat
Name: url, dtype: object
```

使用以下代码，我们可以检索并保存所有SAS数据集，然后将它们保存为pickle数据集。

```python
names=df['filename']
links=df['url']
n=len(names)
for i in range(0,5):
    outfile=names[i]
    print(outfile)
    x=pd.read_sas(links[i])
    print(x.head())
    t.to_pickle(outfile)
```

## 18.12 生成100个小文本文件

使用以下代码，我们可以在当前工作目录下生成100个小文本文件。

```python
import pandas as pd
n=100
x=pd.Series([1,2,5,6])
#
for i in range(0,n):
    outfile="text"+str(i)+".txt"
    x.to_csv(outfile,sep='\t')
#
```

同样，我们可以使用os.listdir()函数来确认这些文件确实已经生成。

## 18.13 从多个文件中收集数据

从上一节生成的100个文件中，我们将收集这些文件中的数据，然后将它们保存到一个输出文件中，即将所有数据追加到一个输出文件中。

```python
import pandas as pd
outfile="all.txt"
#
final=pd.DataFrame()
for i in range(0,n):
    infile="text"+str(i)+".txt"
    x=pd.read_table(infile)
    final=final.append(x)
#
final.to_csv(outfile,'\t')
```

## 18.14 if、if-else 和 if-elif-else 条件

如果输入的利率为负数，我们会打印一条警告信息。对于这种情况，我们可以使用 `if()` 条件，如下所示。

```python
r=-0.05
if(r<0):
    print("interest rate is less than zero")
```

另一种条件是 if-else 组合。在下面的代码中，我们打算检查负现金流。如果发现一个，我们只需打印一条警告信息。

```python
import numpy as np
cashFlows=np.array([-100,50,-40,30])
n=len(cashFlows)
for i in range(0,n):
    cash=cashFlows[i]
    if cash >0:
        print ("i=",i,"negative")
    else:
        print('just fine')
```

`elif` 条件意味着“否则如果”，即下一个条件。下面，我们使用多个 `elif` 条件将数字成绩转换为字母成绩，因为我们有几个成绩类别。

```python
grade=77
if grade>=90:
    print('A')
elif grade >=85:
    print('A-')
elif grade >=80:
    print('B+')
elif grade >=75:
    print('B')
elif grade >=70:
    print('B-')
elif grade>=65:
    print('C+')
else:
    print('D')
```

## 18.15 嵌套条件

有时，条件并不明确。在下面的程序中，条件是如果变量为 TRUE，那么我们将无限期地运行循环。

```python
while(a):
    print(a)
    # more code
    # a condition
    if(conditionTRUE):
        a=0
```

## 18.16 逻辑“与”和逻辑“或”

回想一下，在 R 中，我们使用 `&`（表示逻辑“与”）和 `|`（表示逻辑“或”）。幸运的是，在 Python 中，我们只需使用单词 `and`（表示逻辑“与”）和 `or`（表示逻辑“或”）。

```python
a=9
b=-8
if(a>0 and b>0):
    print("both positive")
#
if(a>0 or b>0):
    print("at least one is positive")
```

## 18.17 逻辑“非”

下面，我们将 10 赋值给变量 `a`。然后我们测试 `a` 是否等于 10。在 Python 中，逻辑“非”是通过添加感叹号 `!` 来实现的（即 `!=` 表示不等于）。

```python
a=10
a==10
Out[63]: True
a!=10
Out[64]: False
```

## 18.18 估算 IRR 的另一种方法

之前我们了解到，IRR 是使 NPV 为零的折现率。因此，当 NPV 随利率单调变化（单调递增或递减）时，我们可以关注其对应 NPV 符号发生变化的两个利率。在下面的代码中，应用了 `if` 条件和 `np.sign()` 函数。

```python
import numpy as np
import numpy_financial as npf
cashflows=[-155_000,50_000,35_000,50_100,34_234]
n=1000
n_cashflow=len(cashflows)
epsilon=np.abs(np.mean(cashflows))*0.01
irr=[-99.00]
lag_sign=np.sign(npf.npv(0,cashflows))
i=1
j=1
while(i<=n):
    interest=i*0.001
    s=np.sign(npf.npv(interest,cashflows))
    i=i+1
    if s*lag_sign<0:
        lag_sign=s
        if j==1:
            irr=[interest]
            j=2
        else:
            irr.append(interest)
```

结果如下所示。

```python
print(irr)
[0.038]
```

## 18.19 二分查找

本节是可选的。让我们看一个简单的搜索示例。假设我们有 5,000 个数字，从 1, 2 到 5000。我们甚至可以有 5,000 个其他值，因此假设值为 1, 2, ... 5000 更容易理解。我们将这 5000 个值从最低到最高排序。对于 1 到 5000 之间的给定值，我们计划搜索它。假设我们使用顺序搜索方案，即从 1 到 5,000 的循环。如果给定的数字是 100，我们需要 100 轮才能找到匹配项。如果目标值是 4809，我们需要 4809 轮才能找到解决方案。平均而言，我们需要 2,500 轮才能找到匹配项。

对于二分查找，让我们看看第一轮。对于给定的目标值，我们将其与 2,500（(1+5000)/2，搜索范围的平均值）进行比较。如果我们的目标值小于 2,500，我们忽略从 2500 到 5000 的值。对于第二轮，我们计算第二个平均值 (1+2500)/2，并将我们的目标值与之比较。仅仅两轮之后，我们就得到了原始值的四分之一。我们继续这个过程，直到找到匹配项。在下面的代码中，我们可以应用这种方法。

```python
def binary_search(x, target, my_min=1, my_max=None):
    if my_max is None:
        my_max = len(x) - 1
    while my_min <= my_max:
        mid = (my_min + my_max)//2
        midval = x[mid]
        if midval < target:
            my_min = my_mid + 1
        elif midval > target:
            my_max = mid - 1
        else:
            return mid
    raise ValueError
```

## 18.20 R 与 Python 的比较

下表列出了 R 和 Python 在循环和各种条件（如逻辑“与”、“或”和“非”）方面的比较。

| 内容 | R | Python |
| :--- | :--- | :--- |
| For 循环 | for(i in 1:10)<br>Print(i) | for in in range(1,11):<br>Print(i) |
| 双重 for 循环 | for(i in 1:10){<br>for(j in 9:20){<br>k=2*i + j<br>print(k)<br>}<br>} | for i in range(1,11):<br>for j in range(9,21):<br>k=2*i + j<br>print(k) |
| 递增值 | i<-i+2 # 每次加 2 | i+=2 |
| While 循环 | i<-1<br>while(i<10){<br>print(i)<br>i<-i+1<br>} | i=1<br>while i<10:<br>print(i)<br>i+=1 |
| break | i<-1<br>while(2==2){<br>i<--i+1<br>if(i>10) break<br>} | i<-1<br>while(2==2):<br>i+=1<br>if(i>10):<br>break |
| If | a<-10<br>if(a>0)print("positive") | a=10<br>if a>0:<br>Print("positive") |
| If-else | if(a>0){<br># your code here<br>}else{<br># your code here<br>} | if a>0:<br># your code here<br>else:<br># your code here |
| If, else if 和 else | if(a>0){<br># your code here<br>}else if(a<10){<br># your code here<br>} | if a>0:<br># your code here<br>elif a<10:<br># your code here |
| 逻辑“与” | if(a>0 & b>0)<br>print("both positive") | if a>0 and b>0:<br>print("both positive") |
| 逻辑“或” | if(a>0 | b>0)<br>print("at least one>0") | if a>0 or b>0:<br>print("at least one>0") |
| 逻辑“非” | if(a!=0)<br>print("a is not zero") | if a!=0:<br>print("a is not zero") |

## 18.21 总结

在本章中，我们讨论了两种类型的循环：for 循环和 while 循环。我们使用了几个例子来解释它们的应用。使用 for 循环，我们可以编写一个比之前的 `numpy_financial.npv()` 函数更好的 `NPV_f()` 函数。此外，我们可以使用循环为给定项目找到 IRR（内部收益率）。之后，我们解释了各种条件的用法，如 if、if-else 和 if-elif-else 组合。

在下一章，*第 19 章：简单的数据操作*，我们将讨论如何操作数据，例如清理混乱的输入数据、合并不同的数据集、选择特定列、计算回报率以及使用 50 年的日数据计算年度风险。相关的 Python 函数是 `df.shift()`、`df.groupby()` 和 `pd.pivot_table()`。

## 参考文献

10 minutes to Pandas, https://pandas.pydata.org/docs/user_guide/10min.html#min
Pandas' website, https://pandas.pydata.org/
Pandas' user guide, https://pandas.pydata.org/docs/user_guide/index.html
Python parentheses primer, https://lerner.co.il/2018/06/08/python-parentheses-primer/
pandas.pivot_table, https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.pivot_table.html

附录 A：要查看第 18 章的内容，我们输入 `.c18`。

```
> .c18
function(i){
" i  第 18 章：Python 循环和条件
-  -----------------------------------------------
1  for 循环
2  NPV 示例
3  双重循环
4  while 循环
5  break
6  双重 while 循环
7  if()
8  if(), else()
9  if(),elif(),elif(), else()
10 逻辑“与”、“或”、“非”
11 下载 SEC 季度索引文件
12 SEC 季度索引文件的双重循环
13 SEC 季度索引文件
14 逻辑“与”和逻辑“或”
15 下载 SEC 财务报表数据集
16 下载人口普查数据集
17 解压 Fama-French 数据 zip 文件
18 嵌套循环
19 视频
20 链接
21 R 与 Python 的比较

示例 #1:>.c18    # 查看上面的列表
示例 #2:>.c18(1) # 查看第 1 个解释
```

## 练习

18.1 为什么我们应该关注 Python 循环？

18.2 什么是双重循环？

18.3 哪种循环更好，for 循环还是 while 循环？

18.4 与 while 循环相比，for 循环有哪些优点和缺点？

18.5 什么是隐式循环？下面展示了一个例子。

```
while(a):
    # your code here
```

18.6 对于以下代码，我们如何中断循环？

```
while(a):
    # your code here
```

18.7 循环的主要类型有哪些？

18.8 对于 while() 循环，初始值（例如下面示例中的 i）的用途是什么？

```
i=1
while(i<10):
    print(i)
    # more code here
    i+=1
```

18.9 以下两段代码有什么区别？

```
# code #1
i=1
while(i<10):
    i=i+1
    print(i)
#
# code #2
i=1
while(i<10):
    i+=1
    print(i)
```

18.10 我们可以有多少个 elif() 子句？

18.11 对于 if{}-elif{}-elif{} 条件，始终包含一个 else{} 部分有什么优势？

18.12 在本章中，我们有三个函数来模拟名为 readLines() 的 R 函数。在 readLines3() 函数中，以下两行代码的用途是什么？

```
if(os.path.isfile("tt.txt")==True):
    os.remove(outfile)
```

18.13 假设 df 是一个 Pandas DataFrame。我们可以使用 df.to_csv() 函数将 df 保存到文本文件吗？

18.14 编写一个 Python 函数来计算 BMI（身体质量指数），定义为体重（以公斤为单位）除以身高（以米为单位）的平方。
BMI=w/H² = kg/m²
有两种输入类型：1) 直接输入公斤和米，以及 2) 英尺（或英寸）和磅。进一步修改程序以包含以下信息：在提供 BMI 值后，根据其对应的范围显示以下文本。

| BMI | 描述 |
|---|---|
| <18.5 | 体重过轻 |
| 18.5 到 25 | 正常 |
| 25 到 30 | 超重 |
| >30 | 肥胖 |

18.15 在金融中，年金定义为在接下来的 n 个时期内，在相同时间段发生的相同现金流。假设我们在每年年底收到 20 笔等值的 50 美元现金流。第一笔现金流发生在第 7 年年底。当折现率为每年 1.34% 时，现值是多少？

18.16 编写一个 Python 程序，从 SEC 季度索引网站 https://www.sec.gov/Archives/edgar/full-index/ 下载所有季度 zip 文件。

18.17 密苏里州人口普查数据中心提供了许多与 2010 年人口普查数据相关的 SAS 数据集。他们收集的详细表格（称为 2010 年十年一度人口普查的摘要文件 1）可以在 https://mcdc.missouri.edu/cgi-bin/uexplore?/pub/data/sf12010 下载。部分数据集如下所示。

```
akbgs090.sas7bdat
akbgs150.sas7bdat
akblocks.sas7bdat
akcds1dspumas2012.sas7bdat
```

首先，手动下载一两个 SAS 数据集。然后编写一个 Python 程序来完成此操作。在排除所有错误后，编写一个循环将所有数据集下载到您的计算机。

18.18 在互联网上搜索“SEC 财务报表数据集”后，我们将在 https://www.sec.gov/dera/data/financial-statement-data-sets.html 找到以下网页链接。顶部部分如下所示。

```
File        Format    Size
2022 Q1     ZIP       52.61 MB
2021 Q4     ZIP       46.45 MB
2021 Q3     ZIP       45.13 MB
2021 Q2     ZIP       45.05 MB
```

1) 编写一个 Python 循环，下载从 2009 年第一季度到 2020 年第四季度的所有 zip 文件。
2) 这些 zip 文件的总大小是多少？
3) 2020 年第四季度的压缩比是多少？压缩比是未压缩文件的大小除以压缩文件的大小。例如，2020 年第三季度的压缩大小为 39.64 MB。
4) 每个 zip 文件中包含多少个文件？

18.19 使用以下代码，我们可以收集 232 个 SAS 数据集的位置。

```
import numpy as np
import pandas as pd
path="http://datayyy.com/data_pickle/"
file="sasList232.pickle"
infile=path+file
df=pd.read_pickle(infile)
>>>np.shape(df)
Out[125]: (235, 16)

>>>df.head()
Out[126]:
  filename          accessed  ... winunix endianness
0  depress.sas7bdat 2014-04-20 18:27:53  ...  little  windows
1  drugprob.sas7bdat 2014-04-20 18:27:58  ...  little  windows
2  drugtest.sas7bdat 2014-04-20 18:28:06  ...  little  windows
3  environ.sas7bdat 2014-04-20 18:28:07  ...  little  windows
4  event1.sas7bdat 2014-04-20 18:28:08  ...  little  windows

[5 rows x 16 columns]
```

编写一个 Python 程序来下载所有 SAS 数据集。

18.20 在 https://www.sec.gov/dera/data/financial-statement-data-sets.html，我们可以找到 SEC 财务报表数据集。编写一个 Python 程序来下载所有 zip 文件。

18.21 使用以下 Pickle 数据集，我们可以获取 French 教授数据库中所有数据集的名称。编写一个 Python 程序来下载所有 zip 文件。我们唯一知道的 R 数据集位于 http://datayyy.com/data_R/ffListZipFiles.RData。请注意，这是一个 R 数据集。

18.22 处理 2010 年人口普查数据是学习 R/Python 的一个很好的练习，因为其数据对于 50 个州加上华盛顿特区来说相对较大。主要网站位于 https://www2.census.gov/census_2010/。编写一个 Python 程序来下载所有 zip 文件。

## R 与 Python 的比较

18.23 R 和 Python 中的逻辑“或”和逻辑“与”是什么？
18.24 R 和 Python 中的逻辑“非”有什么区别？
18.25 以下两段代码有什么区别？

```
>i=i+1       # R code
>>>i+=1       # Python code
```

18.26 对于逻辑“非”，R 和 Python 具有相同的结构。这个说法是真还是假？

18.27 调试以下 Python 代码。

```
I<-1
while(i<10){
    print(i)
}
```

# 第 19 章

## 使用 Python 进行简单数据操作

### 简介

数据操作是一个非常重要但不幸的是繁琐的过程；在许多项目中至少占用 80% 的时间。因此，我们应该掌握与数据操作相关的技能，例如排序、估计某些变量的均值、方差和标准差、删除缺失值（numpy.nan）或用零、组均值或任何特定给定值替换它们。在本章中，我们讨论一些基本技能，例如如何使用 pandas.DataFrame.groupby()、pandas.DataFrame.pivot_table() 等。在本章中，将涵盖以下主题：

- 生成我们自己的 pandas.DataFrame
- 三对：(),{},[] 和一个冒号 (:)
- pandas.DataFrame 点，然后按 Tab 键
- 向现有的 pandas.DataFrame 添加新列
- 更改列名
- 收益率估计：df.shift(1) 用于滞后 1
- 内连接、左连接、右连接和外连接的概念
- pandas.DataFrame.merge()
- pandas.DataFrame.sort_values()
- Excel 数据透视表示例
- pandas.DataFrame.pivot_table 示例
- 用均值替换 numpy.nan
- 使用 pandas.melt 进行数据重构

### 19.1 三对：( ),{ },[ ] 和一个冒号 :

要生成我们自己的 pandas.DataFrame，只需记住三对：({[ ]}) 和一个冒号 :。最简单的例子如下所示。

```
import pandas as pd
df=pd.DataFrame({"x":[1,2,3,4,9]})
```

在上面代码的第二行中，“x”是列名。方括号 [ ] 内的数据项是该列的数据。

```
df
   x
0  1
1  2
2  3
3  4
4  9
```

理解上述结构后，我们可以轻松添加第二列，如下所示。为了使思路更清晰，应用了适当的对齐。

```
import pandas as pd
df=pd.DataFrame({"x":[1,2,3,4,9],
                 "y":[2.1,3.2,0.33,-2.1,-0.19]
                })
```

相应的输出如下所示。

```
df
   x     y
0  1  2.10
1  2  3.20
2  3  0.33
3  4 -2.10
4  9 -0.19
```

或者，我们可以应用 pandas.read_clipboard() 函数。启动 Excel 后，我们输入以下值。

|   | A | B |
|---|---|---|
| 1 | x | y |
| 2 | 1 | 2.1 |
| 3 | 2 | 3.2 |
| 4 | 3 | 0.33 |
| 5 | 4 | -2.1 |
| 6 | 9 | -0.19 |

复制数据后，我们执行以下代码。

```
import pandas as pd
df=pd.read_clipboard()
```

## 19.2 R 中 cbind() 的等效函数

对于 R 语言，`cbind()` 函数可用于合并两列。首先，让我们看看它在 R 中是如何工作的。

```r
>set.seed(12345)
>x=rnorm(10)
>y=rnorm(10)
>z=cbind(x,y)
>dim(z)           # [1] 10  2
>z
                  x          y
 [1,]  0.5855288 -0.1162478
 [2,]  0.7094660  1.8173120
 [3,] -0.1093033  0.3706279
 [4,] -0.4534972  0.5202165
 [5,]  0.6058875 -0.7505320
 [6,] -1.8179560  0.8168998
 [7,]  0.6300986 -0.8863575
 [8,] -0.2761841 -0.3315776
 [9,] -0.2841597  1.1207127
[10,] -0.9193220  0.2987237
```

在上面的代码中，Python 中可以使用 `data.frame()` 来替代 `cbind()`，如下所示。

```r
> z2<-data.frame(x,y)
> z2
                   x          y
1  0.5855288 -0.1162478
2  0.7094660  1.8173120
3 -0.1093033  0.3706279
4 -0.4534972  0.5202165
5  0.6058875 -0.7505320
6 -1.8179560  0.8168998
7  0.6300986 -0.8863575
8 -0.2761841 -0.3315776
9 -0.2841597  1.1207127
10 -0.9193220  0.2987237
```

接下来，让我们看看以下无法正常工作的代码。

案例 #1：此方法无效。

```python
>>>import numpy as np
>>>import pandas as pd
>>>np.random.seed(12345)
>>>x=np.random.randn(10)
>>>y=np.random.randn(10)
>>>df=pd.DataFrame(x,y)    # Case #1
TypeError: unhashable type: 'numpy.ndarray'
```

最后一行显示了错误信息。

案例 #2：此方法有效，但输出维度为 2x10。

```python
>>>x=tuple(np.random.randn(10))
>>>y=tuple(np.random.randn(10))
>>>df=pd.DataFrame({x,y})
>>>np.shape(df)    # (2,10)
```

案例 #3：此方法更好，因为它生成 10x2 的输出。

```python
>>>x=tuple(np.random.randn(10))
>>>y=tuple(np.random.randn(10))
>>>df=pd.DataFrame({"x":x,"y":y})
>>>np.shape(df)    # (10,2)
```

案例 #4：使用 `np.mat` 和转置

```python
z=[x,y]
z2=np.mat(z)    # np.mat() 用于创建矩阵
df=pd.DataFrame(z2.T,columns=['x','y'])
# z2.T 用于转置
```

`df` 的内容如下所示。

df

| | x | y |
|---|---|---|
| 0 | -0.204708 | 1.007189 |
| 1 | 0.478943 | -1.296221 |
| 2 | -0.519439 | 0.274992 |
| 3 | -0.555730 | 0.228913 |
| 4 | 1.965781 | 1.352917 |
| 5 | 1.393406 | 0.886429 |
| 6 | 0.092908 | -2.001637 |
| 7 | 0.281746 | -0.371843 |
| 8 | 0.769023 | 1.669025 |
| 9 | 1.246435 | -0.438570 |

## 19.3 更改列名

首先，让我们生成一个 `pandas.DataFrame`。

```python
import pandas as pd
df=pd.DataFrame({'x':[1,2,3,9]})
```

由此，我们可以使用 `df.columns=` 来重命名列名，如下所示。

```python
df.columns=["Name"]
```

如果我们有多个列，那么新名称的数量应该与列的数量相同。

```python
import pandas as pd
df=pd.DataFrame({'x':[1,2,3,9],"y":[2.3,3.3,4.5,6.6]})
df.columns=["data1","data2"]
df
```

| | data1 | data2 |
|---|---|---|
| 0 | 1 | 2.3 |
| 1 | 2 | 3.3 |
| 2 | 3 | 4.5 |
| 3 | 9 | 6.6 |

## 19.4 添加和删除列

假设我们的初始数据框有两列，如下所示。

```python
import pandas as pd
df=pd.DataFrame({'x':[1,2,3,9],"y":[2.3,3.3,4.5,6.6]})
```

我们计划添加 `z` 列，其值为 `[1.1, 2.2, 3.3, 4.4]`，如下所示。

```python
df['z']=[1.1,2.2,3.3,4.4]
df
```

| | x | y | z |
|---|---|---|---|
| 0 | 1 | 2.3 | 1.1 |
| 1 | 2 | 3.3 | 2.2 |
| 2 | 3 | 4.5 | 3.3 |
| 3 | 9 | 6.6 | 4.4 |

要从 `pandas.DataFrame` 中删除特定列，可以使用 `del` 函数，如下所示。

```python
del df['z']
```

## 19.5 pandas.dataframe 和 dir()

首先，让我们生成一个 `pandas.DataFrame`。

```python
import pandas as pd
df=pd.DataFrame({"x":[5,2,4,10,-3,-2]})
```

要查找相关函数，我们可以使用 `dir()` 函数。下图显示了除以下划线开头的项目之外的结果。

```python
>>>print(dir(df))
[
 'abs', 'add', 'add_prefix', 'add_suffix', 'agg', 'aggregate', 'align', 'all', 'any', 'append',
 'apply', 'applymap', 'asfreq', 'asof', 'assign', 'astype', 'at', 'at_time', 'attrs', 'axes',
 'backfill', 'between_time', 'bool', 'boxplot', 'clip', 'columns', 'combine', 'combine_first',
 'compare', 'convert_dtypes', 'copy', 'corr', 'corrwith', 'count', 'cov', 'cummax', 'cummin', 'cumprod',
 'cumsum', 'describe', 'diff', 'div', 'divide', 'dot', 'drop', 'drop_duplicates', 'droplevel', 'dropna',
 'dtypes', 'duplicated', 'empty', 'eq', 'equals', 'eval', 'ewm', 'expanding', 'explode', 'ffill', 'fillna',
 'filter', 'first', 'first_valid_index', 'flags', 'floordiv', 'from_dict', 'from_records', 'ge', 'get',
 'groupby', 'gt', 'head', 'hist', 'iat', 'idxmax', 'idxmin', 'iloc', 'index', 'infer_objects', 'info',
 'insert', 'interpolate', 'isin', 'isna', 'isnull', 'items', 'iteritems', 'iterrows', 'itertuples', 'join',
 'keys', 'kurt', 'kurtosis', 'last', 'last_valid_index', 'le', 'loc', 'lookup', 'lt', 'mad', 'mask', 'max',
 'mean', 'median', 'melt', 'memory_usage', 'merge', 'min', 'mod', 'mode', 'mul', 'multiply', 'ndim', 'ne',
 'nlargest', 'notna', 'notnull', 'nsmallest', 'nunique', 'pad', 'pct_change', 'pipe', 'pivot', 'pivot_table',
 'plot', 'pop', 'pow', 'prod', 'product', 'quantile', 'query', 'radd', 'rank', 'rdiv', 'reindex', 'reindex_like',
 'rename', 'rename_axis', 'reorder_levels', 'replace', 'resample', 'reset_index', 'rfloordiv', 'rmod', 'rmul',
 'rolling', 'round', 'rpow', 'rsub', 'rtruediv', 'sample', 'select_dtypes', 'sem', 'set_axis', 'set_flags',
 'set_index', 'shape', 'shift', 'size', 'skew', 'slice_shift', 'sort_index', 'sort_values', 'squeeze', 'stack',
 'std', 'style', 'sub', 'subtract', 'sum', 'swapaxes', 'swaplevel', 'tail', 'take', 'to_clipboard', 'to_csv',
 'to_dict', 'to_excel', 'to_feather', 'to_gbq', 'to_hdf', 'to_html', 'to_json', 'to_latex', 'to_markdown',
 'to_numpy', 'to_parquet', 'to_period', 'to_pickle', 'to_records', 'to_sql', 'to_stata', 'to_string', 'to_timestamp',
 'to_xarray', 'transform', 'transpose', 'truediv', 'truncate', 'tz_convert', 'tz_localize', 'unstack',
 'update', 'value_counts', 'values', 'var', 'where', 'xs']
```

或者，我们可以使用 Tab 键。在输入 `df.`（注意数据框变量名后有一个点，因为我们可能使用 `X` 而不是 `df` 作为变量名）之后，我们按下 Tab 键。之后，我们将看到附加到数据框的函数列表（顶部部分如下图所示）。

![](img/0652452c78b72830466692f6bfd32d0d_550_0.png)

有许多可能的函数“附加”到 `pandas.DataFrame`。例如，包括 `max`、`min`、`mean`、`median`、`std`、`var`（方差）和 `sort_values`。

```python
df.min()    # Out[37]: x   -3 dtype: int64
df.max()    # Out[38]: x   10 dtype: int64
df.median() # Out[39]: x   3.0 dtype: float64
df['x'].sort_values()
4   -3
5   -2
1    2
2    4
0    5
3   10
Name: x, dtype: int64
```

## 19.6 随机选择 20 只股票

假设研究人员或专业人士声称他们已经开发了一个很好的模型来选择有前景的股票，以组成一个包含 20 只股票的投资组合：许多著名的股票，如 IBM、Google、Walmart 和 Johnson & Johnson 都在他们的选择之列。反对他们主张的一个论点是，他们投资组合的良好表现是特定于数据的。为了测试他们模型的表现，我们可以随机选择 20 只股票并计算其投资组合回报。然后，我们只需将此过程重复 300 次。如果最终平均值优于市场，我们就确认他们的模型。然而，如果这 300 个 20 只股票的投资组合的表现无法击败市场，例如标普 500 指数，我们就拒绝他们的模型。下面，我们从 500 只可用股票中随机选择 20 只。

```python
import numpy as np
nTotal=500
n=20
np.random.seed(125)
x=np.random.uniform(low=1,high=nTotal,size=n)
y=[]
for i in range(n_stocks):
    y.append(int(x[i]))
#print y
final=np.unique(y)
print(final)
print(len(final))
```

对于下一个程序，我们从 `marketCap.pickle` 数据集中随机选择 20 只股票。

```python
import numpy as np
import pandas as pd
path="http://datayyy.com/data_pickle/"
file="marketCap.pickle"
stocks=pd.read_pickle(path+file)
a=np.shape(stocks) # Out[30]: (4940, 4)
nTotal=a[0]
nStocks=20
np.random.seed(125)
x=np.random.uniform(low=1,high=nTotal,size=nStocks)
y=[]
for i in range(nStocks):
    y.append(int(x[i]))
#print y
final=np.unique(y)
print(final)
print(len(final))
chosen=stocks.iloc[final,]
print(chosen)
```

输出如下所示。

```
[ 285  427  648  655  696  786 1472 1660 2039 2412 2503 2616 2718 2855
 3100 3895 4186 4191 4403]
19
  SYMBOL              NAME  MARKETCAP EXCHANGE
  285    AVR Aventine Renewable Energy Holdings Inc.  19730.0000%     NYSE
  427  BGE-PB    Baltimore Gas & Electric Company  19800.0000%     NYSE
  648    CAA  Capital Alliance Income Trust Ltd.    170.0000%     AMEX
  655    CAJ              Canon, Inc.  33280.0000%     NYSE
  696    CCE          Cameco Corporation  13940.0000%     NYSE
  786  CIT-PA       CIT Group Inc (DEL)  18060.0000%     NYSE
  1472    FCO  Aberdeen Global Income Fund, Inc.  10800.0000%     AMEX
  1660    FYR      Sapphire Industrials Corp.   94000.0000%     AMEX
  2039    HNT      Health Net, Inc.  245930.0000%     NYSE
  2412    KFT      Kraft Foods Corporation           NaN       NaN
  2503    KVU      Lehman ABS Corporation           NaN     NYSE
  2616  LXP-PB      LEXINGTON REALTY TRUST   5850.0000%     NYSE
  2718    MFG      Mizuho Financial Group, Inc.  65840.0000%     NYSE
  2855    MSC  Material Sciences Corporation  10020.0000%     NYSE
  3100    MWD  Morgan Stanley Dean Witter  10900.0000%     NYSE
  3895    RSU      Rydex ETF Trust    740.0000%     AMEX
  4186    SSS  Sovran Self Storage, Inc.  86200.0000%     NYSE
  4191  STD-PA  Banco Santander, S.A.      0.0000%     NYSE
  4403    TOD      Todd Shipyards Corporation   8020.0000%     NYSE
```

## 19.7 df.groupby() 函数

下面，我们使用一个简单的数据集来展示如何使用 `df.groupby()` 函数。本练习中使用的数据集名为 `car.data`，位于 https://archive.ics.uci.edu/ml/machine-learning-databases/。

```python
import pandas as pd
p1="https://archive.ics.uci.edu/ml/"
```

## 19.8 pandas.dataframe.groupby：两个变量

对于以下示例，我们希望计算每位学生两个学期的考试平均分。首先，让我们输入一些数值。读者可以轻松生成自己的数据集。

```python
import pandas as pd
path="http://datayyy.com/data_csv/"
file="c19_40_grades.csv"
infile=path+file
df=pd.read_csv(infile)
```

我们的数据如下所示。

```
df
Out[145]:
  Name Semester Subject Exam
0 John89 Semester 1 DANL100 82
1 Bobby10 Semester 1 DANL100 74
2 Cathrine12 Semester 1 DANL100 75
3 John89 Semester 1 FNCE316 74
4 Bobby10 Semester 1 FNCE316 60
5 Cathrine12 Semester 1 FNCE316 71
6 John89 Semester 2 DANL200 85
7 Bobby10 Semester 2 DANL200 63
8 Cathrine12 Semester 2 DANL200 68
9 Alisa34 Semester 2 FNCE415 77
10 Bobby10 Semester 2 FNCE415 89
11 Cathrine12 Semester 2 FNCE415 91
```

假设我们想按姓名和学期查看平均分。在 `df.groupby()` 函数中，我们使用 `[df['Name'], df['Semester']]`。单行 Python 代码及其结果如下所示。

```python
a=df['Exam'].groupby([df['Name'],df['Semester']]).mean()
a
Out[4]:
Name Semester
Alisa34 Semester 2 77.0
Bobby10 Semester 1 67.0
Semester 2 76.0
Cathrine12 Semester 1 76.0
Semester 2 79.5
John89 Semester 1 78.0
Semester 2 85.0
Name: Exam, dtype: float64
```

## 19.9 df.shift(1) 用于滞后 1 期

`df.shift(n)` 将数据向前移动 n 个值。最常用的 n 值是 1，即滞后一期。因此，记住 `df.shift(1)` 是滞后一期是个好主意。

```python
import pandas as pd
p=[1,1.1,0.9,1.05]
p2=pd.DataFrame({'Price':p})
```

下表显示了当 n 取值为 1、2 和 -1 时的结果。

表 19.1：df.shift(1)、df.shift(2)、df.shift(-1) 的结果

| p2 | p2.shift(1) | p2.shift(2) | p2.shift(-1) |
| :--- | :--- | :--- | :--- |
| Price | Price | Price | Price |
| 0 1.00 | 0 NaN | 0 NaN | 0 1.10 # 向前 |
| 1 1.10 | 1 1.0 # 滞后 | 1 NaN | 1 0.90 |
| 2 0.90 | 2 1.1 | 2 1.0 # 滞后2期 | 2 1.05 |
| 3 1.05 | 3 0.9 | 3 1.1 | 3 NaN |

## 19.10 收益率估算

下面，我们以 IBM 的每日历史 CSV 数据集为例。使用的点函数是 `.pct_change()`。

```python
import pandas as pd
path="http://datayyy.com/data_csv/"
infile=path+"ibmDaily.csv"
df=pd.read_csv(infile)
df['ret']=df['Adj Close'].pct_change()
```

下图显示了前几行数据。

```
df.head()
Out[6]:
          Date      Open      High  ...  Adj Close  Volume       ret
0  1962-01-02  7.374124  7.374124  ...   1.693623  407940       NaN
1  1962-01-03  7.291268  7.355003  ...   1.708427  305955  0.008741
2  1962-01-04  7.355003  7.355003  ...   1.691402  274575 -0.009965
3  1962-01-05  7.272148  7.272148  ...   1.658094  384405 -0.019693
4  1962-01-08  7.131931  7.131931  ...   1.627002  572685 -0.018752

[5 rows x 8 columns]
```

## 19.11 Excel 数据透视表

在讨论 `pandas.DataFrame.pivot_table()` 函数之前，先讨论一下 Excel 的数据透视表是个好主意。数据透视表的关键是以下 2x2 的面板。

| 筛选器 | 列 |
| :--- | :--- |
| 行 | Σ 值 |

关键是行、列和值这三个条目。例如，我们可能得到以下结果。

| A | B | C | D |
|---|---|---|---|
| 年份 | 交易日数 | 日收益率标准差 | 年化标准差 |
| 1962 | 252 | 0.0207 | 0.3285 |
| 1963 | 251 | 0.0098 | 0.1549 |
| 1964 | 253 | 0.0101 | 0.1602 |
| 1965 | 252 | 0.0088 | 0.1392 |
| 1966 | 252 | 0.0138 | 0.2184 |
| 1967 | 251 | 0.0117 | 0.1855 |

第一列是年份，每一行代表一年。其他列 B、C 和 D 是我们期望的值：每年的交易日数、日收益率的标准差以及年化标准差。输入数据是 IBM 的每日历史价格数据。从这个表格中，我们知道 1962 年的年化风险（年化标准差）是 32.85%。稍后，我们将展示如何使用 Excel 和 Python 的数据透视表来生成上述结果。

## 19.12 Excel 数据透视表（2）：交易日数和年化风险水平

在这个示例中，我们打算使用 Excel 的数据透视表来展示 IBM 在 50 年间的交易日数和年化风险水平。下面，整个过程分为几个步骤。

步骤 1：获取数据。有两种方法可以检索数据。第一种方法来自 http://finance.yahoo.com。第二种方法是使用 `.show_ibmDaily(0)`。

```
> .show_ibmDaily(0)
启动 Excel 并粘贴
```

数据集的前几行如下所示。

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| DATE | OPEN | HIGH | LOW | CLOSE | ADJ.CLOSE | VOLUME |
| 1/2/1962 | 7.713333 | 7.713333 | 7.626667 | 7.626667 | 1.858243 | 390000 |
| 1/3/1962 | 7.626667 | 7.693333 | 7.626667 | 7.693333 | 1.874485 | 292500 |
| 1/4/1962 | 7.693333 | 7.693333 | 7.613333 | 7.616667 | 1.855805 | 262500 |
| 1/5/1962 | 7.606667 | 7.606667 | 7.453333 | 7.466667 | 1.819257 | 367500 |

步骤 2：我们生成两列：年份和收益率。要生成年份列，我们应用 `=year()` 函数。对于收益率，我们使用 `p1/p0-1` 或 `(p1-p0)/p0`，如下所示。使用调整后收盘价（ADJ.CLOSE）来计算收益率，因为调整后收盘价已根据股票拆分、股息和其他分配进行了调整。

## 使用 Python 进行简单数据操作

| A | E | F | H | I | J |
|---|---|---|---|---|---|
| DATE | CLOSE | ADJ.CLOSE | year | ret | |
| 1/2/1962 | 7.626667 | 1.858243 | 1962 | | =YEAR(A2) |
| 1/3/1962 | 7.693333 | 1.874485 | 1962 | 0.008741 | =F3/F2-1 |
| 1/4/1962 | 7.616667 | 1.855805 | 1962 | -0.00997 | |
| 1/5/1962 | 7.466667 | 1.819257 | 1962 | -0.01969 | |

步骤 3：突出显示所有数据列，然后单击“插入”，并选择“数据透视表”。之后，我们将在左侧看到如下所示的结果。然后，我们将年份变量拖到行区域，并将收盘价和收益率变量都拖到值区域，如下右侧所示。

对于收盘价变量，我们在“值字段设置”下选择“计数”，对于“收益率”，我们在“值字段设置”下选择“标准差”，如上右侧所示。结果如下所示（仅显示顶部部分）。

| A | B | C |
|---|---|---|
| 行标签 | 收盘价计数 | 收益率标准差 |
| 1962 | 252 | 0.020695156 |
| 1963 | 251 | 0.009776678 |
| 1964 | 253 | 0.0100695 |
| 1965 | 252 | 0.008765913 |
| 1966 | 252 | 0.013755281 |

我们将上述结果复制粘贴到新位置或新工作表中。由于标准差是基于日收益率的，我们可以使用以下公式将这些标准差年化，其中 252 是一年中的交易日数。

$\sigma_{annual} = \text{sqrt}(252) * \sigma_{daily}$ (3)

$\sigma_{annual} = \text{sqrt}(12) * \sigma_{monthly}$ (4)

结果如下所示。

| A | B | C | D |
|---|---|---|---|
| 年份 | 交易日数 | 日收益率标准差 | 年化标准差 |
| 1962 | 252 | 0.0207 | 0.3285 |
| 1963 | 251 | 0.0098 | 0.1549 |

对于 1963 年，交易日数为 251，基于日收益率的标准差为 0.98%，年化标准差为 15.4%。

## 19.13 使用 df.groupby() 计算年均价格和风险

下面，我们计算 IBM 的年均价格和年化风险（定义为收益率的年化标准差）。

```python
import math as m
import pandas as pd
path="http://datayyy.com/data_csv/"
infile=path+"ibmDaily.csv"
df=pd.read_csv(infile)
df['Ret']=df['Adj close'].pct_change()
df['Date2']=pd.to_datetime(df.Date,format="%Y-%m-%d")
df['Year']=df.Date2.dt.year
risk=df.Ret.groupby(df.Year).std()*m.sqrt(252)
```

前几行如下所示。

```
risk.head(3)
Year
1962    0.328525
1963    0.155201
1964    0.159848
Name: Ret, dtype: float64
```

## 19.14 pandas.dataframe.groupby() 函数

`pandas.DataFrame.groupby()` 可以简写为 `df.groupby()`，其中 `df` 代表 Pandas DataFrame。下一个示例展示了如何基于月度数据计算开盘价的年均值。我们以 IBM 的历史数据为例进行说明。首先，我们检索其月度价格数据。

```python
import pandas as pd
path="http://datayyy.com/data_csv/"
```

file="ibmMonthly.csv"
infile=path+file
df=pd.read_csv(infile)

前几行数据如下所示。

```
df.head()
Out[8]:
  Date        Open      High       Low      Close  Adj Close  Volume
0 1962-02-01  6.978967  7.151052  6.781389  6.845124  1.589992  6087720
1 1962-03-01  6.870618  7.087317  6.759082  6.790950  1.577623  5687625
2 1962-04-01  6.787763  6.787763  5.736138  5.787126  1.344422  13516935
3 1962-05-01  5.787126  6.242830  4.525175  5.003187  1.162304  51659325
4 1962-06-01  4.984066  4.984066  3.824092  4.324410  1.004773  71679765
```

为了按年份处理我们的数据，我们需要生成一个年份变量。首先，我们检查日期列是字符串还是真正的日期变量。然后我们选择第一个值。

```
df['Date2']=pd.to_datetime(df.Date,format="%Y-%m-%d")
df['Year']=df.Date2.dt.year
```

现在，我们可以使用以下代码行来估算开盘价的年度均值。

```
mean=df['Open'].groupby(df['Year']).mean()
```

在上面的代码中，关键部分是 `df.groupby()` 内的内容，即 `df['Year']`。我们可以通过使用 `df.head()` 和 `df.tail()` 来检查结果。

```
mean.head(3)
Out[14]:
Year
1962    5.422678
1963    5.657133
1964    7.115201
Name: Open, dtype: float64

mean.tail(3)
Out[15]:
Year
2020    118.683875
2021    128.011433
2022    133.915001
Name: Open, dtype: float64
```

## 19.15 pandas.dataframe.pivot_table()：示例 #2

对于给定的 SEC 季度索引文件，有多少家公司向 SEC 提交了各种财务报表？提交了多少种不同的表格？从 SEC 网站，我们可以下载从 1993Q1 到 2021Q1 的季度索引文件。下面，我们使用以下代码下载 2021Q1 的索引文本文件。

```
from wget import download
path="http://datayyy.com/sec/y2021/"
file="QTR1/company.idx"
infile=path+file
download(infile)
```

下载的文件是 `company.idx`；可以使用 `os.listdir()` 函数来确认。首先，我们将使用 Excel 打开这个固定宽度文件。如果你的 Excel 是较新版本，请先尝试以下两个步骤。

步骤 1：点击菜单栏上的“文件”，“选项”，“数据”，勾选“文本（旧版）”，然后点击“确定”。

步骤 2：启动 Excel，点击“数据”，“获取数据”，“旧版向导”，然后点击“来自文本（旧版）”。打开我们刚刚下载的 `company.idx` 文件，选择“固定宽度”，然后点击“确定”，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_560_0.png)

点击“确定”后，我们将看到以下窗口。

![](img/0652452c78b72830466692f6bfd32d0d_560_1.png)

由于顶部是标题，我们将光标移动到真正的数据部分，即标题下方的行。之后，我们根据数据结构合并几行，如下所示。总共有五个部分：公司名称、表格、CIK、提交日期和位置。

## 使用 Python 进行简单数据操作

![](img/0652452c78b72830466692f6bfd32d0d_561_0.png)

对于有 5 个数据项的情况，我们期望有 4 条垂直线来分隔它们，如上所示。点击“下一步”或“完成后”，我们输入数据。最终 Excel 文件的顶部如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_561_1.png)

CIK 代表中央索引密钥，是 SEC 使用的公司 ID。让我们看看有多少个唯一的 CIK 以及每家公司提交了多少份表格，即每个 CIK 的频率。为此，我们复制 CIK 列并将其粘贴到新工作表的 A1 单元格，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_561_2.png)

高亮显示整列，点击“插入”，然后点击“数据透视表”。然后，我们将 CIK 拖到行和值面板。对于“值字段设置...”，选择“计数”。

![](img/0652452c78b72830466692f6bfd32d0d_561_3.png)

结果的顶部部分如下左图所示。如果我们按频率（计数）降序对结果进行排序，结果如下右图所示。例如，CIK 为 1114446 的公司在 2021 年第一季度向 SEC 提交了 3,608 份报表。总共有 81,563 家公司向 SEC 提交了报表。

532 第 19 章

| A | B | | A | B | C | D |
|---|---|---|---|---|---|---|
| 行标签 | CIK 计数 | | 行标签 | CIK 计数 | | |
| 63 | 1 | | 1114446 | 3608 | 81563 | =COUNT(A:A) |
| 1750 | 19 | | 19617 | 3047 | | |
| 1800 | 67 | | 1364742 | 2881 | | |
| 1904 | 1 | | 1665650 | 2782 | | |
| 1961 | 1 | | | | | |

我们可以根据频率对 CIK 进行排序，如上右图所示。

```
from download import download
path="http://datayyy.com/sec/y2021/"
file="QTR1/company.idx"
infile=path+file
outfile="c://temp/company.txt"
download(infile,outfile)
```

接下来，我们检索下载的数据集。

```
import numpy as np
import pandas as pd
inF="company.txt"
widthsList = [60,10,16,10,43]
names=['NAME','FORM','CIK','DATE_FILED','LOC']
df=pd.read_fwf(inF,widths=widthsList,columns=names)
df.columns=names
```

前 15 行如下所示。

```
df.head(15)
Out[39]:
   NAME ...
0  Last Data Received: March 31, 2021 ...
1  Comments: webmaster@sec.gov ...
2  Anonymous FTP: ftp://ftp.sec.gov/edgar/ ...
3  Company Name ...
4  ...
5  01 Advisors 02, L.P. ... edgar/data/1841862/0001841862-21-000001.t
6  01 Carbon Capture, LP ... edgar/data/1844686/0001844686-21-000002.t
7  OX Fund I, a series of Kings County Ventures, LP ... edgar/data/1084213/0001084213-21-000002.t
8  1 800 FLOWERS COM INC ... edgar/data/1084869/0001084869-21-000093.t
9  1 800 FLOWERS COM INC ... edgar/data/1084869/0001084869-21-000093.t
10 1 800 FLOWERS COM INC ... edgar/data/1084869/0001084869-21-000830.t
11 1 800 FLOWERS COM INC ... edgar/data/1084869/0001084869-21-000870.t
12 1 800 FLOWERS COM INC ... edgar/data/1084869/0001084869-21-001015.t
13 1 800 FLOWERS COM INC ... edgar/data/1084869/0001084869-21-001992.t
14 1 800 FLOWERS COM INC ... edgar/data/1084869/0001084869-21-002123.t
```

从上图可知，前 8 行属于标题。

```
df2=df.loc[9:,:]
np.shape(df) # Out[59]: (357747, 5)
count = df2['CIK'].value_counts()
count2=count.sort_values
```

`count2` 的结果如下所示。

```
count2
Out[93]:
<bound method Series.sort_values of 1114446    3607
19617      3047
1364742    2881
1665650    2782
102909     2295

1812720       1
1833661       1
1684789       1
Name: CIK, Length: 82269, dtype: int64>
```

## 19.16 pandas.dataframe.pivot_table()：年度最高收盘价

本节是可选的。第一步，我们下载 `ibmDaily2.pickle` 数据集。

```
import numpy as np
import pandas as pd
path="http://datayyy.com/data_pickle/"
file="ibmDaily2.pickle"
infile=path+file
df=pd.read_pickle(infile)
df.head()
```

Out[41]:

| Date | Open | High | Low | Close | Adj Close | Volume |
|---|---|---|---|---|---|---|
| 1962-01-02 | 7.374124 | 7.374124 | 7.291268 | 7.291268 | 1.714022 | 407940 |
| 1962-01-03 | 7.291268 | 7.355003 | 7.291268 | 7.355003 | 1.729006 | 305955 |
| 1962-01-04 | 7.355003 | 7.355003 | 7.278521 | 7.281708 | 1.711776 | 274575 |
| 1962-01-05 | 7.272148 | 7.272148 | 7.125558 | 7.138305 | 1.678064 | 384405 |
| 1962-01-08 | 7.131931 | 7.131931 | 6.947100 | 7.004461 | 1.646603 | 572685 |

`ibmDaily2.pickle` 的索引（如下所示）具有真正的日期格式。

```
df['Year']=df.index.year
a=pd.pivot_table(df,values='Close',index='Year',aggfunc='max')
a.head()
Out[49]:
         Close
Year          
1962  7.355003
1963  6.462715
1964  7.823454
1965  8.699809
1966  9.153920
```

## 19.17 pd.melt()：使用我们的数据进行重构

本节是可选的。使用以下代码，我们可以检索一个名为 `democracy.pickle` 的 pickle 数据集。

```
import pandas as pd
path="http://datayyy.com/data_pickle/"
file="democracyIndex.pickle"
infile=path+file
df=pd.read_pickle(infile)
df.head()
Out[73]:
```

| | Country | 2006 | 2007 | ... | 2017 | 2018 | 2019 |
|---|---|---|---|---|---|---|---|
| 0 | Afghanistan | 3060.0000% | 3040.0000% | ... | 2550.0000% | 2970.0000% | 2850.0000% |
| 1 | Albania | 5910.0000% | 5910.0000% | ... | 5980.0000% | 5980.0000% | 5890.0000% |
| 2 | Algeria | 3170.0000% | 3245.0000% | ... | 3560.0000% | 3500.0000% | 4010.0000% |
| 3 | Angola | 2410.0000% | 2880.0000% | ... | 3620.0000% | 3620.0000% | 3720.0000% |
| 4 | Argentina | 6630.0000% | 6630.0000% | ... | 6960.0000% | 7020.0000% | 7020.0000% |

[5 行 x 15 列]

我们的意图是将上述数据转换为只有三列的新格式：国家、年份和民主指数。此外，最终数据应按国家和年份排序。首先，我们使用 `pandas.DataFrame.melt()` 函数。

```
df2=df.melt(id_vars=['Country'],var_name="Year",value_name="democracyIndex")
```

前几行如下所示。

```
df2.head()
```

| | Country | Year | democracyIndex |
|---|---|---|---|
| 0 | Afghanistan | 2006 | 30.6 |
| 1 | Albania | 2006 | 59.1 |
| 2 | Algeria | 2006 | 31.7 |
| 3 | Angola | 2006 | 24.1 |
| 4 | Argentina | 2006 | 66.3 |

显然，这个数据集没有按国家和年份排序。最后一步，我们按这些变量对上述数据集进行排序。

```
df3=df2.sort_values(by=['Country','Year'])
```

df3.head()
Out[305]:
  Country  Year  democracyIndex
0  Afghanistan  2006  30.6
167  Afghanistan  2007  30.4
334  Afghanistan  2008  30.2
501  Afghanistan  2009  27.5
668  Afghanistan  2010  24.8

## 19.18 内连接、左连接、右连接和外连接

合并两个数据集时，有四种合并类型：内连接、左连接、右连接和外连接。假设我们根据某些条件合并数据集A（第一个数据集）和数据集B（第二个数据集）。下表展示了它们的特性。

表 19.2：四种合并类型

| # | 类型 | 说明 |
|---|---|---|
| 1 | 内连接 | 收集同时存在于A和B中的任何观测值 |
| 2 | 左连接 | 收集存在于A中的任何观测值 |
| 3 | 右连接 | 收集存在于B中的任何观测值 |
| 4 | 外连接 | 收集存在于A或B中的任何观测值 |

让我们看一个简单的例子。

表 19.3 两个数据集。

| 数据集 1 | 数据集 2 |
|---|---|
| Month data1 | Month data2 |
| Jan 1 | Feb 5.1 |
| Feb 2 | Mar 4.6 |
| Mar 3 | Apr 2.7 |
| Apr 5 | May 3.8 |
| | Jun 9.1 |

从上面的两个数据集可知，它们共享三个月的数据，仅限于二月、三月和四月。

表 19.4 四种合并类型

| 内连接 | 右连接 |
|---|---|
| Month data1 data2 | Month data1 data2 |
| Feb 2 5.1 | Feb 2 5.1 |
| Mar 3 4.6 | Mar 3 4.6 |
| Apr 5 2.7 | Apr 5 2.7 |
| | May NA 3.8 |
| | Jun NA 9.1 |
| 左连接 | 外连接 |
| Month data1 data2 | Month data1 data2 |
| Jan 1 NA | Jan 1 NA |
| Feb 2 5.1 | Feb 2 5.1 |
| Mar 3 4.6 | Mar 3 4.6 |
| Apr 5 2.7 | Apr 5 2.7 |
| | May NA 3.8 |
| | Jun NA 9.1 |

韦恩图可用于解释这四种连接类型（见下表）。

表 19.5 内连接、左连接、右连接和外连接的韦恩图

| A 内连接 B | A 左连接 B | A 右连接 B | A 外连接 B |
|---|---|---|---|
| [图片：显示A和B交集的韦恩图] | [图片：显示A和部分B的韦恩图] | [图片：显示部分A和B的韦恩图] | [图片：显示A和B并集的韦恩图] |

请注意，在*第20章：图表、绘图和可视化*中，我们将解释用于生成上述四个韦恩图的相关Python程序。

## 19.19 df.merge()

首先，让我们看以下简单的数据集。我们计划根据月份合并这两个数据集。

```
import pandas as pd
df1=pd.DataFrame({'Month':['Jan','Feb','Mar',
'Apr'],
'data1': [1, 2, 3, 5]})
df2=pd.DataFrame({'Month':['Feb','Mar','Apr',
'May','Jun'],
'data2': [5.1, 4.6, 2.7, 3.8,9.1]})
```

```
print(df1)
print(df2)
```

让我们看看它们的值。对于第一个数据集，我们有从一月到四月共4个月的数据；对于第二个数据集，我们有从二月到六月的数据。

| df1 | | | df2 | |
|---|---|---|---|---|
| | Month | data1 | | Month | data2 |
| 0 | Jan | 1 | 0 | Feb | 5.1 |
| 1 | Feb | 2 | 1 | Mar | 4.6 |
| 2 | Mar | 3 | 2 | Apr | 2.7 |
| 3 | Apr | 5 | 3 | May | 3.8 |
| | | | 4 | Jun | 9.1 |

对于内连接和外连接，我们有以下代码和结果。

```
>>>df1.merge(df2,how="inner")
Out[76]:
  Month  data1    data2
0   Feb      2  5.1
1   Mar      3  4.6
2   Apr      5  2.7

>>>df1.merge(df2,how="outer")
Out[79]:
  Month    data1    data2
0   Jan  1.0      NaN
1   Feb  2.0  5.1
2   Mar  3.0  4.6
3   Apr  5.0  2.7
4   May        NaN  3.8
5   Jun        NaN  9.1
```

对于左连接和右连接，我们有以下代码和结果。

```
>>>df1.merge(df2,how="left")
Out[77]:
  Month  data1    data2
0   Jan      1      NaN
1   Feb      2  5.1
2   Mar      3  4.6
3   Apr      5  2.7

>>>df1.merge(df2,how="right")
Out[78]:
  Month    data1    data2
0   Feb  2.0  5.1
1   Mar  3.0  4.6
2   Apr  5.0  2.7
3   May        NaN  3.8
4   Jun        NaN  9.1
```

请注意，默认设置是`how="inner"`。换句话说，以下两行是等效的。

```
df1.merge(df2,how="inner")
df1.merge(df2)
```

对于R语言，如果公共变量名拼写不同，例如'Month'和'M'，我们使用`merge(df1,df2,by.x="Month", by.y="M")`。对于Python，我们有类似的结构。

```
df1.merge(df2,how="inner",left_on="Month",right_on="M")
```

## 19.20 使用国家GDP数据计算世界GDP

本节为可选内容。在github.org上搜索关键词GDP（国内生产总值）时，我们会找到以下链接：https://github.com/datasets/gdp。从下载的zip文件中，您会找到一个名为gdp.csv的CSV文件，其中包含按国家划分的GDP数据。前几行如下所示。

| A | B | C | D |
|---|---|---|---|
| Country Name | Country Code | Year | Value |
| Arab World | ARB | 1968 | 2.58E+10 |
| Arab World | ARB | 1969 | 2.84E+10 |
| Arab World | ARB | 1970 | 3.14E+10 |
| Arab World | ARB | 1971 | 3.64E+10 |
| Arab World | ARB | 1972 | 4.33E+10 |

CSV文件可在http://datayyy.com/data_csv/gdp.csv获取，pickle数据集位于http://datayyy.com/data_pickle/gdp.pickle。数据涵盖每个国家从1968年到2018年。我们的目标是计算每年的世界GDP，即按年汇总GDP。

```
import pandas as pd
path="http://datayyy.com/data_csv/"
file='gdp.csv'
infile=path+file
df=pd.read_csv(infile)
```

前几行和后几行如下所示。

df.head()
Out[82]:
   Country Name Country Code  Year         Value
0    Arab World          ARB  1968  2576068304108.5703
1    Arab World          ARB  1969  2843420361548.2900
2    Arab World          ARB  1970  3138549966406.7197
3    Arab World          ARB  1971  3642690988839.2798
4    Arab World          ARB  1972  4331605661545.6201

df.tail()
Out[83]:
      Country Name Country Code  Year         Value
11502     Zimbabwe          ZWE  2012  1424249025242.8899
11503     Zimbabwe          ZWE  2013  1545176865854.6899
11504     Zimbabwe          ZWE  2014  1589104923599.0801
11505     Zimbabwe          ZWE  2015  1630466780706.5701
11506     Zimbabwe          ZWE  2016  1661996040190.3799

要获取国家名称列表，可以应用`numpy.unique()`函数。

```
import numpy as np
a=np.unique(df['Country Name'])
len(a)
Out[84]: 256
np.min(np.unique(df['Year']))
Out[87]: 1960
np.max(np.unique(df['Year']))
Out[88]: 2016
```

总共，我们有256个国家名称，时间跨度从1960年到2016年。以下代码按年汇总所有国家的GDP。

```
worldGDP=df['Value'].groupby(df['Year']).sum()
```

前几行和后几行如下所示。

```
worldGDP.head()
Year
1960    9.936119e+12
1961    1.024753e+13
1962    1.101555e+13
1963    1.187346e+13
1964    1.305057e+13
Name: Value, dtype: float64
worldGDP.tail(3)
Year
2012    6.160833e+14
2013    6.383888e+14
2014    6.568305e+14
Name: Value, dtype: float64
```

使用万亿美元（10^12, 1e12）作为单位是个好主意。

```
world2=worldGDP/1e12
world2.tail(2)
Year
2015    617.782393
2016    624.549464
Name: Value, dtype: float64
```

## 19.21 SEC财务报表数据集

本节为可选内容。在*第3章：开放数据*中，我们提到了SEC财务报表数据集。网站位于https://www.sec.gov/dera/data/financial-statement-data-sets.html。我们可以下载从2009Q1到2021Q1的季度zip文件。顶部部分如下所示。

| 文件 | 格式 | 大小 |
|---|---|---|
| 2022 Q1 | ZIP | 52.61 MB |
| 2021 Q4 | ZIP | 46.45 MB |
| 2021 Q3 | ZIP | 45.13 MB |

我们已经生成了一些pickle数据集。使用以下代码，我们可以检索bs2019q4.pickle数据集，其中**bs**代表资产负债表。

```
import pandas as pd
path="http://datayyy.com/sec/y1994/QTR4/"
file="bs2019q4.pickle"
infile=path+file
df=pd.read_pickle(infile)
```

```
df.head()
Out[93]:
   CIK    DDATE    PERIOD  \n0  1750  20191130  20191130   
1  1750  20191130  20191130   
2  1750  20190531  20191130   
3  1750  20190531  20191130   
4  1750  20190531  20191130   

                                          TAG  \n0          EquipmentOnOrAvailableForShortTermLease   
1  AssetsNoncurrentExcludingPropertyPlantAndEquip...   
2  AssetsNoncurrentExcludingPropertyPlantAndEquip...   
3          EquipmentOnOrAvailableForShortTermLease   
4                  EquipmentOnLongTermLease   

                                              PLABEL    VALUE  \n0  Rotable assets and equipment on or available f...  6910000000.00000   
1                          Total other assets 54840000000.00000   
2                          Total other assets 43190000000.00000   
3  Rotable assets and equipment on or available f...  6830000000.00000   
4  Rotable assets supporting long-term programs 7160000000.00000   

   REPORT  LINE       NAME  
0       2     0  AAR CORP   
1       2    19  AAR CORP   
2       2    19  AAR CORP   
3       2     0  AAR CORP   
4       2    17  AAR CORP
```

在*第23章：项目：SEC文件与财务报表数据集*中，我们将解释如何实际生成这些pickle数据集。对于此数据集，我们可以使用CIK（中央索引键）和名称（公司名称）进行搜索。然而，同时使用两者并不十分方便。使用CIK时，用户很难知道IBM的股票代码。另一方面，使用名称时，容易出现拼写错误。为了解决这些问题，更好的方法是添加一个名为ticker的列。在接下来的两节中，我们将解释如何操作。

## 19.22 CIK-ticker映射

本节为可选内容。在GitHub.org上，我们可以使用CIK ticker作为关键词搜索CIK-TICKER映射。其中一个仓库位于 https://github.com/janlukasschroeder/cik-mapping。zip文件中包含一个名为cik_ticker.csv的CSV文件。我们可以使用以下代码下载它。

```python
import wget
p1="https://github.com/janlukasschroeder/"
p2="cik-mapping/archive/refs/heads/"
myfile="master.zip"
infile=p1+p2+myfile
wget.download(infile)
```

为了让读者/程序员的生活更轻松一些，CSV数据集可在 http://datayyy.com/data_csv/cik_ticker.csv 获取，相关的pickle数据集可在 http://datayyy.com/data_pickle/cik_ticker.pickle 获取。首先，我们可以使用记事本检查输入CSV文件的结构，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_571_0.png)

分隔符是竖线，即“|”。因此，我们可以使用以下代码检索数据集。

```python
import pandas as pd
path="http://datayyy.com/data_csv/"
file="cik_ticker.csv"
infile=path+file
df=pd.read_table(infile,sep="|")
pd.set_option('display.max_columns',None)
df.head()
```

Out[98]:
   CIK Ticker                          Name Exchange       SIC
0  1090872      A  Agilent Technologies Inc    NYSE  382500.0
1     4281     AA              Alcoa Inc    NYSE  335000.0
2  1332552  AAACU  Asia Automotive Acquisition Corp     NaN  677000.0
3  1287145   AABB       Asia Broadband Inc     OTC  820000.0
4  1024015   AABC  Access Anytime Bancorp Inc     NaN  603500.0

  Business Incorporated       IRS
0                    CA  77051877200.0
1                    PA  25031782000.0
2                    DE  20302252200.0
3                    NV  72156912600.0
4                    DE  85044459700.0

## 19.23 将ticker添加到SEC财务报表数据集

本节为可选内容。接下来，我们尝试将SEC财务报表数据集与CIK-ticker数据集合并。

```python
import pandas as pd
path="http://datayyy.com/sec/y2019/QTR4/"
file="bs2019q4.pickle"
infile=path+file
df=pd.read_pickle(infile)
path2="http://datayyy.com/data_pickle/"
file2="cik_ticker.pickle"
infile2=path2+file2
df2=pd.read_pickle(infile2)
df2.head()
```

Out[106]:
   CIK Ticker                          Name Exchange       SIC
0  1090872      A  Agilent Technologies Inc    NYSE  382500.0
1     4281     AA              Alcoa Inc    NYSE  335000.0
2  1332552  AAACU  Asia Automotive Acquisition Corp     NaN  677000.0
3  1287145   AABB       Asia Broadband Inc     OTC  820000.0
4  1024015   AABC  Access Anytime Bancorp Inc     NaN  603500.0

  Business Incorporated       IRS
0                    CA  77051877200.0
1                    PA  25031782000.0
2                    DE  20302252200.0
3                    NV  72156912600.0
4                    DE  85044459700.0

一个好主意是只选择两个数据项：CIK和Ticker，如下所示。

```python
df3=df2[['CIK','Ticker']]
df3.head()
```

| | CIK | Ticker |
|---|---|---|
| 0 | 1090872 | A |
| 1 | 4281 | AA |
| 2 | 1332552 | AAACU |
| 3 | 1287145 | AABB |
| 4 | 1024015 | AABC |

由于df和df3都有一个共同的变量CIK，我们的代码将非常简单。

```python
df4=df.merge(df3)
```

前几行如下所示。

```python
df4.head()
```

Out[115]:
   CIK    DATE    PERIOD
0  1750  20191130  20191130
1  1750  20191130  20191130
2  1750  20190531  20191130
3  1750  20190531  20191130
4  1750  20190531  20191130

                          TAG
0  EquipmentOnOrAvailableForShortTermLease
1  AssetsNoncurrentExcludingPropertyPlantAndEquip...
2  AssetsNoncurrentExcludingPropertyPlantAndEquip...
3  EquipmentOnOrAvailableForShortTermLease
4              EquipmentOnLongTermLease

                                              PLABEL    VALUE
0  Rotable assets and equipment on or available f...  69100000000.0000%
1                                  Total other assets  54100000000.0000%
2                                  Total other assets  54100000000.0000%
3  Rotable assets and equipment on or available f...  65300000000.0000%
4  Rotable assets supporting long-term programs 21600000000.0000%

   REPORT  LINE    NAME Ticker
0       2     8  AAR CORP    AIR
1       2    19  AAR CORP    AIR
2       2    19  AAR CORP    AIR
3       2     8  AAR CORP    AIR
4       2    17  AAR CORP    AIR

如果我们没有相同的列名，可以使用以下代码。这里我们假设df有一个名为“Date”的列，而df3有一个名为“ourDATE”的列。

```python
df4=df.merge(df3,left_on="Date",right_on="ourDATE")
```

## 19.24 pandas.dataframe.sort_values()

使用IBM的月度数据，我们展示如何对数据进行排序。

```python
import pandas as pd
path="http://datayyy.com/data_csv/"
file="ibmMonthly.csv"
infile=path+file
df=pd.read_csv(infile)
```

原始输入数据按日期从旧到新排序，如下所示。

```python
df.head(3)
```

Out[117]:
          Date      Open      High       Low     Close  Adj Close    Volume
0  1962-02-01  697.8967%  715.1052%  678.1389%  684.5124%  158.9992%  6087720
1  1962-03-01  687.0618%  708.7317%  675.9082%  679.0950%  157.7623%  5687625
2  1962-04-01  678.7763%  678.7763%  573.6138%  578.7126%  134.4422% 13516935

假设我们计划按日期降序排列上述数据：即从最新到最旧。

```python
df2=df.sort_values(by=['Date'],ascending=False)
```

```python
df2.head(3)
```

Out[118]:
          Date      Open      High       Low     Close  Adj Close
720  2022-02-01 13375.9995% 13882.0007% 13250.0000% 13352.0004% 13193.0832%
719  2022-01-01 13407.0007% 14219.9997% 12419.0002% 13357.0007% 13198.0240%
718  2021-12-01 11825.0000% 13499.0005% 11655.9998% 13366.0004% 13206.9168%

          Volume
720  41108600
719  146973500
718  113966400

## 19.25 处理numpy.nan

numpy.nan代表“非数字”，它被用作Python的缺失值。首先，我们生成一个包含几个np.nan值的pandas.DataFrame。

```python
import numpy as np
import pandas as pd
x0=[1,3,5,np.nan,4,np.nan,9]
df=pd.DataFrame({'x':x0})
```

对于R，我们知道如果数据包含哪怕一个NA值，我们就无法进行某些操作，例如计算平均值，如下所示。

```r
> x<-c(1,2,3,NA,5)
> mean(x)
[1] NA
```

然而，如果我们一开始就计划忽略缺失值，那么对于某些估计来说，缺失值并不重要。

```python
mean=df['x'].mean()
mean
```

Out[325]: 4.4

要用平均值替换所有缺失值，我们有以下代码。

```python
df.update(df['x'].fillna(value=mean, inplace=True))
df
```

    x
0  1.0
1  3.0
2  5.0
3  4.4
4  4.0
5  4.4
6  9.0

## 19.26 缺失值的前向填充

以下代码展示了如何为缺失数字填充值。

```python
import pandas as pd
df = pd.DataFrame({
    'A': [1, None, None, None],
    'B': [3, 2, None, None],
    'C': [4, None, 3, None],
    'D': [18, None, None, 20]})
```

假设我们计划将缺失值填充到最后一个有效值。此操作在lambda函数中由last_valid_index指定，如下所示。

```python
df
```

Out[154]:
    A    B    C     D
0  1.0  3.0  4.0  18.0
1  NaN  2.0  NaN   NaN
2  NaN  NaN  3.0   NaN
3  NaN  NaN  NaN  20.0

```python
a=df.apply(lambda series:
series.loc[:series.last_valid_index()].ffill())
a
```

Out[156]:
    A    B    C     D
0  1.0  3.0  4.0  18.0
1  NaN  2.0  4.0  18.0
2  NaN  NaN  3.0  18.0
3  NaN  NaN  NaN  20.0

## 19.27 总结

在本章中，我们讨论了许多数据操作的基本技术，例如如何生成一个 `pandas.DataFrame`，如何更改列名，以及添加和删除列。之后，我们解释了如何通过输入 `pandas.DataFrame` 的名称后跟一个点（.），然后按 Tab 键，来获取 `pandas.DataFrame` 所有可能附加函数的列表。或者，我们也可以使用 `dir()` 函数。一个 `pandas.DataFrame` 有许多附加函数，例如 `sum`、`min`、`max`、`median`、`std`、`sort_values` 和 `groupby`。之后，我们展示了 4 种合并类型：内连接、左连接、右连接和外连接。

在下一章，第 20 章：图表、绘图和可视化，我们将讨论如何使用 `matplotlib` Python 模块来生成各种类型的图表，例如正态分布图、绘制直线、直方图以及给定股票的波动率图。

## 参考文献

- 3 Examples Using Pivot Table in Pandas, https://cmdlinetips.com/2018/12/pivot-table-in-python-pandas/
- CIK ticker mapping, https://github.com/janlukasschroeder/cik-mapping
- GDP by country, https://github.com/datasets/gdp
- http://datayyy.com/data_R/gdp.RData
- http://datayyy.com/data_pickle/gdp.pickle
- http://datayyy.com/data_R/GDPbyCountry.RData
- http://datayyy.com/data_pickle/GDPbyCountry.pickle
- Pandas, pandas.DataFrame.merge, https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.merge.html
- Professor Excel, 2017, Text Import Wizard Gone? How to Import CSV and Text Files in Excel, https://professor-excel.com/import-csv-text-files-excel/
- Pandas.dataFram.sort_values, https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.sort_values.html
- S&P500 historical constituents, https://github.com/fja05680/sp500

## 附录 A：要查看第 19 章的内容，我们输入 .c19

```
> .c19
function(i){
" i  Chapter 19: Simple Data Manipulations
_  ------------------------------------------
1  Simple dataFrame
2  Two columns
3  Randomly choose 20 stocks from 500
4  2 methods to add a true date variable
5  df.shift(1) => lag 1
6  Return estimation
7  Download one SEC index file
8  Excel data retrieval
9  Excel Pivot Table: SEC index file (company.idx)
10 Excel Pivot Table: example 1 (IBM daily data)
11 pandas pivot table: Example 1: annual max close price
12 pandas pivot table: Example 2: annual risk
13 SEC index example
14 4 types of merges:inner-,left-,right-,and outer-merges
15 group_by: example 2
16 pandas.DataFrame.merge()
17 Merging IBM with S&P500 data
18 Merging ticker and CIK
19 Videos
20 Links
21 Comparisons between R and Python

Example #1:>.c19    # see the above list
Example #2:>.c19(1) # see the 1st explanation
```

## 练习

- 19.1 要生成我们自己的 `pandas.DataFrame`，为什么三对 `()`、`{}` 和 `[]` 以及一个冒号（:）很重要？
- 19.2 说出一种 Python 缺失值的类型。
- 19.3 我们如何找到给定 `pandas.DataFrame` 的索引？
- 19.4 我们如何找到给定 `pandas.DataFrame` 的值？
- 19.5 如果我们的数据包含 `numpy.nan` 值，它们是否会影响我们的计算，例如均值和中位数？
- 19.6 我们如何找到给定 `pandas.DataFrame` 的所有潜在函数（特性）？
- 19.7 我们如何生成一个 NaN 缺失值？
- 19.8 如果我们有一些缺失值，例如 `numpy.nan`，我们还能计算数据的总和吗？
- 19.9 在合并两个 Pandas 数据框时，外连接比其他连接（内连接、左连接和右连接）更好，因为我们会得到更多数据。这个说法正确吗？
- 19.10 以下两段代码之间有什么区别吗？
    ```python
    >>>df1.merge(df2,how='inner')
    >>>df1.merge(df2)
    ```
- 19.11 为什么以下代码不起作用？
    ```python
    import numpy as np
    import pandas as pd
    np.random.seed(12345)
    x=np.random.randn(10)
    y=np.random.randn(10)
    df=pd.DataFrame(x,y)
    ```
- 19.12 从 https://finance.yahoo.com 下载 IBM 和 S&P500 的历史月度价格数据，估算它们的收益率，然后按日期合并它们。
- 19.13 下载 IBM 的月度数据，并将其与 `ff3Monthly.pickle` pickle 数据集合并。要下载此 pickle 数据集，请使用以下代码。
    ```python
    import pandas as pd
    path="http://datayyy.com/data_pickle/"
    file="ff3Monthly.pickle"
    infile=path+file
    df=pd.read_pickle(infile)
    df.head()
    Out[103] :
    ```
    | DATE | MKT_RF | SMB | HML | RF |
    |---|---|---|---|---|
    | 1926-07-01 | 2.9600% | -2.3000% | -2.8700% | 0.2200% |
    | 1926-08-01 | 2.6400% | -1.4000% | 4.1900% | 0.2500% |
    | 1926-09-01 | 0.3600% | -1.3200% | 0.0100% | 0.2300% |
    | 1926-10-01 | -3.2400% | 0.0400% | 0.5100% | 0.3200% |
    | 1926-11-01 | 2.5300% | -0.2000% | -0.3500% | 0.3100% |
- 19.14 从 Yahoo!Finance 下载沃尔玛的历史月度数据。然后估算其平均收益率，并计算年化风险（以收益率的标准差衡量）。以下公式展示了如何根据月度数据将标准差年化。
    σ_annual=sqrt(12)*σ_monthly
- 19.15 在 2020 年，沃尔玛（股票代码为 WMT）、IBM（股票代码为 IBM）或强生公司（股票代码为 JNJ）这三只股票中，哪只股票的风险最高？
- 19.16 从位于 http://datayyy.com/data_R/marketCap.RData 的 R 数据集，生成对应的 pickle 数据集。
- 19.17 市值定义为流通股数乘以相应的股票价格。根据位于 http://datayyy.com/data_pickle/marketCap.pickle 的以下 Python pickle 数据集，编写一个 Python 程序来回答以下问题：1) 有多少只股票可用？2) 所有市值的平均值是多少？3) 有多少只股票的市值大于 100？4) 第 3) 问中股票的平均值是多少？
- 19.18 从位于 https://github.com/fja05680/sp500 的代码库下载与 S&P500 成分股相关的数据，并编写一个 Python 程序来生成对应的 Pickle 数据集。

```
# ---------- Comparison between R and Python ---------------- #
```

- 19.19 与 R 类似，当使用 Python 基于两个数据集共享的一个公共变量合并两个数据集时，我们不必在代码中指定它。这个说法正确吗？
- 19.20 对于 R，我们使用 `set.seed(123)` 来设置随机种子。如果我们使用相同的随机种子，例如 123，我们应该得到相同的随机数集吗？
- 19.21 对于 R，我们有 `cbind()` 函数来组合两列。等效的 Python 方法是什么？
- 19.22 对于 R，我们使用 `set.seed()` 函数来确保每个人都会得到相同的随机值集。Python 的等效函数是什么？
- 19.23 对于 R，我们使用 `cbind()` 来组合两个向量。Python 的等效函数是什么？
- 19.24 对于 R，我们使用 `rbind()` 通过堆叠来组合两个数据集。Python 的等效函数是什么？
- 19.25 当向数据框添加额外一列时，R 和 Python 之间有什么区别吗？请提供两个例子。
- 19.26 对于 R 和 Python，我们如何从给定的数据框中删除一列？

## 第 20 章：使用 Python 进行简单绘图和图表

### 简介

绘图和图表是任何编程语言不可或缺的一部分，Python 也不例外。例如，我们可以通过绘制图表轻松检查 x 和 y 是否具有线性关系。另一个例子是查看一只股票在过去几个月或几年的价格走势，以可视化其波动甚至趋势。在 *第 19 章：简单数据操作* 中，使用了几个维恩图来展示内连接、左连接、右连接和外连接的概念。在本章中，我们介绍了绘制这些维恩图的相关程序。对于给定的数据集，我们可以在进行详细分析之前使用直方图查看其基本分布。本章将涵盖以下主题：

- matplotlib.pyplot 模块简介
- 绘制直方图
- 绘制直线和二次曲线
- 股票价格走势图
- 添加标题、x 轴和 y 轴标签
- 绘制正态分布图
- 绘制聚类图和散点图
- 向图表添加文本
- 添加带文本的箭头
- 在屏幕上显示图表
- 保存绘图和图表的三种方式
- 内连接、左连接、右连接和外连接的维恩图
- 货币的时间价值：可视化展示
- 投资组合分散化效应：可视化展示
- 一个包含大量示例的优秀网站

## 20.1 matplotlib.pyplot 子模块

要绘制各种图表和图形，我们使用 Python 的 matplotlib 模块。该模块包含一个名为 matplotlib.pyplot 的子模块。在下面的代码中，我们使用 `import` 命令加载该模块。如前所述，我们可以使用自定义的缩写名称，但对于一些最流行的 Python 模块，遵循惯例是一个好主意。例如，对于 numPy 模块，我们使用 `np` 作为其缩写；对于 pandas 模块，我们使用 `pd` 作为其缩写；而对于 matplotlib.pyplot 模块，按照惯例，使用 `plt` 作为其缩写。下面，让我们看一个最简单的例子：绘制一条线连接四个点。

```python
>>>import matplotlib.pyplot as plt
>>>plt.plot([1,3,0,10])
>>>plt.show()
```

第一行以缩写 `plt` 加载 matplotlib.pyplot 子模块。第二行用 4 个值绘制一条线，最后一行结束程序。输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_581_0.png)

正如我们在*第 15 章：Python 模块简介*中提到的，我们可以使用以下方法来简化我们的代码。

```python
>>>from matplotlib.pyplot import *
>>>plot([1,2,3,10])
>>>show()
```

然而，这种方法只适用于初学者。在掌握了足够的 Python 相关知识后，不推荐使用这种方法。

## 20.2 没有图形

假设在运行一个 Python 程序生成图表后，我们除了以下消息外什么也看不到。
图形现在默认在“Plots”窗格中渲染。要使它们也内联显示在控制台中，请取消选中“Plots”窗格选项菜单下的“Mute Inline Plotting”。
在这种情况下，我们有两种方法来查看图表或图形。
方法一：点击右上角面板底部的“Plots”，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_582_0.png)

方法二：首先点击“Plots”，然后从菜单中取消选中“Mute Inline Plotting”。

## 20.3 股票价格走势

用图片展示价格走势是一个好主意。使用以下代码，我们展示花旗集团（股票代码为 C）的每日价格走势。

```python
import pandas as pd
import matplotlib.pyplot as plt
path="http://datayyy.com/data_csv/"
infile=path+"ibmMonthly.csv"
df=pd.read_csv(infile)
df.head()
Out[136]:
        Date      Open      High       Low     Close  Adj Close    Volume
0 1962-02-01  697.8967  715.1052  678.1389  684.5124  158.9992   6087720
1 1962-03-01  687.0618  708.7317  675.9082  679.0950  157.7623   5687625
2 1962-04-01  678.7763  678.7763  573.6138  578.7126  134.4422   13516935
3 1962-05-01  578.7126  624.2830  452.5175  500.3187  116.2304   51659325
4 1962-06-01  498.4066  498.4066  382.4092  432.4410  100.4773   71679765

plt.plot(df.Date,df.Close)
plt.show()
```

花旗集团价格波动的相关图片如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_583_0.png)

或者，我们可以使用 yfinance 模块中包含的 `yfinance.download()` 函数来检索数据。

```python
import yfinance as yf
date1="2020-1-1"
date2="2020-12-31"
df2=yf.download("ibm",start=date1,end=date2)
df2.head()
Out[134]:
```

| Date | Open | High | Low | Close | Adj Close |
|---|---|---|---|---|---|
| 2020-01-02 | 12906.3095% | 12994.2642% | 12884.3216% | 12946.4630% | 11433.9600% |
| 2020-01-03 | 12769.5984% | 12892.9260% | 12768.6424% | 12843.2129% | 11342.7734% |
| 2020-01-06 | 12755.2582% | 12833.6517% | 12734.2255% | 12820.2682% | 11322.5090% |
| 2020-01-07 | 12781.0707% | 12902.4857% | 12753.3463% | 12828.8712% | 11330.1086% |
| 2020-01-08 | 12859.4650% | 12988.5284% | 12803.0594% | 12935.9467% | 11424.6735% |

| Date | Volume |
|---|---|
| 2020-01-02 | 3293436 |
| 2020-01-03 | 2482890 |
| 2020-01-06 | 2537073 |
| 2020-01-07 | 3232977 |
| 2020-01-08 | 4545916 |

由于 Date 是 df2 的索引，我们有以下代码来生成图形。

![](img/0652452c78b72830466692f6bfd32d0d_583_1.png)

## 20.4 添加标题和标签

为我们的图表和图形添加标题、x 轴和 y 轴标签很容易。三个相关的函数是 `plt.title()`、`plt.xlabel()` 和 `plt.ylabel()`。

```python
import matplotlib.pyplot as plt
plt.plot([1,3,0,10])
plt.xlabel("x- axis")
plt.ylabel("values")
plt.title("Graph for 4 points")
plt.show()
```

相关图形如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_584_0.png)

## 20.5 绘制饼图

饼图可以用一个圆形（或一个“派”）来显示不同组成部分的相对份额。由于饼图非常引人注目且易于理解，它被广泛用于说明相对份额。假设我们有三个数字：10、7 和 3。由于总数是 20，10 将占 50% 的份额。以下程序显示了这三个数字的相对份额。

```python
import matplotlib.pyplot as plt
plt.pie([10,7,3])
plt.show()
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_584_1.png)

添加一些说明是一个很好的主意。

```python
import matplotlib.pyplot as plt
x = [15, 40, 25, 5]  # counter-clockwise
names='Great','Good','Average','Low'
whereExplode = (0, 0.1, 0, 0)#explode the 2nd slice
fig1, ax1 = plt.subplots()
ax1.pie(x, explode=whereExplode,labels=names,
autopct='%1.1f%%',shadow=True, startangle=90)
ax1.axis('equal')
plt.show()
```

更新后的输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_585_0.png)

在代码 `whereExplode = (0, 0.1, 0, 0)` 中，`0.1` 定义了空白条带的宽度。读者可以修改其值（例如，从 0.1 改为 0.3），以查看效果。

## 20.6 绘制散点图

从输出 `print(dir(plt))` 中，我们可以找到 `scatter()` 函数。在下面的代码中，我们首先生成两组从 0 到 1 的随机数。一组用作 x（水平值），第二组用作 y（垂直值）。然后，我们绘制一个散点图。

```python
import numpy as np
import matplotlib.pyplot as plt
np.random.seed(123)
n = 100
x = np.random.normal(0,1,n)  # mean, std and number of points
y = np.random.normal(0,1,n) # mean, std and number of points
plt.scatter(x,y)
plt.show()
```

输出如下。

![](img/0652452c78b72830466692f6bfd32d0d_586_0.png)

我们可以轻松地添加标题、x 轴和 y 轴标签。

## 20.7 绘制直方图

直方图可用于手动检查给定数据集的形状或分布。下面，我们首先检索一组从正态分布中抽取的随机数，其均值为 0.11，标准差为 0.15，然后绘制直方图。

```python
import numpy as np
import matplotlib.pyplot as plt
title="Histogram (random numbers from a normal distribution)"
np.random.seed(123)          # get the same values
x=np.random.normal(0.11,0.15,1000)#mean, std, n
plt.hist(x,15)               # number of bins is 15
plt.title(title)
plt.xlabel("mean="+str(mean)+",std="+str(std))
plt.show()
```

在上面的代码中，`np.random.seed(123)` 用于保证在使用相同的种子（本例中为 123）时，得到相同的随机数集。`np.random.normal()` 函数是一个随机数生成器，有三个输入：均值、标准差和我们需要的随机数数量。相关输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_586_1.png)

## 20.8 线性与二次关系

当 y 和 x 满足以下公式时，我们称它们具有线性关系。

y=α+βx, (1)

其中 y 是因变量，x 是自变量，α 是截距，β 是系数或斜率。以下程序和代码展示了这种线性模式。

```python
import numpy as np
import matplotlib.pyplot as plt
x = np.linspace(0, 5,10)
y=2*x-5
plt.title("A linear relationship y=a+bx")
plt.plot(x, y)
```

输出图形如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_587_0.png)

对于二次函数，我们有以下公式。

y=α+βx² (1)

关键是自变量的幂是 2。相关代码和图形如下所示。

```python
import numpy as np
import matplotlib.pyplot as plt
x = np.linspace(-5, 5,20, endpoint=True)
y=2*x**2+5
plt.plot(x, y, 'o')
```

![](img/0652452c78b72830466692f6bfd32d0d_587_1.png)

## 20.9 为图形添加文本

为了让我们的图表更具说明性，我们可以添加一些文本。要向图表中添加简单的文本，我们使用 `plt.text(x,y,string)`，其中 `x` 和 `y` 用于指定位置；`x` 和 `y` 的值非常重要。一个好方法是采用两步法：首先，绘制不带文本的图表。在检查了 x 轴和 y 轴的范围后，我们为 `plt.text()` 函数选择合适的 x 和 y 值。以下程序展示了其应用。

```python
import numpy as np
import matplotlib.pyplot as plt
x=np.linspace(-5,6,20)
y=2*x**2+4
plt.plot(x,y)
plt.text(0,60, 'our graph')
plt.show()
```

图形如下图左侧所示。

![](img/0652452c78b72830466692f6bfd32d0d_588_0.png)

为了使字体更大，我们可以为 `fontsize` 变量添加一个输入。代码如下所示，输出结果如上图右侧所示。

```python
plt.text(-2,60, 'Our graph (big font)',fontsize=20)
plt.show()
```

## 20.10 添加带文本的箭头

为了让我们的图表更清晰，有时我们会在箭头末端添加一个简短的短语。在下面的例子中，我们绘制一个正态分布，然后添加一个箭头和解释。

```python
import numpy as np
from scipy.stats import norm
import matplotlib.pyplot as plt
x = np.arange(1,10,0.01)
y= norm.pdf(x,loc=5.3,scale = 1 )
plt.plot(x,y)
name="Norma distribution"
end=(3,0.1)       # for the arrow
start=(1.5,0.25)  # start point with a text
plt.annotate(name,xy=end,xytext=start,arrowprops=dict(facecolor='black',shrink=2))
plt.show()
```

在上面的代码中，加载了来自 `scipy.stats` 子模块的 `norm` 函数。`norm.pdf()` 函数是正态分布的概率密度函数。`xy=` 输入变量用于箭头的末端，`xytext=` 用于箭头的起始点。输出结果如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_589_0.png)

## 20.11 将两个图形组合在一起

使用以下代码，我们可以将两个图形组合在一起。

```python
import matplotlib.pyplot as plt
x1=[1,2,4,10]
y1=[2,3,4,5]
x2=[2,2,3,21]
y2=[1,4,7,18]
plt.plot(x1, y1, x2, y2)
```

输出结果如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_589_1.png)

## 20.12 在屏幕上显示图像

有时，我们需要在屏幕上显示图像。下面，我们首先下载一个名为 `fun.png` 的 PNG 文件，并将其保存在当前工作目录下。

```python
from download import download
x="http://datayyy.com/images/fun.png"
download(x,"fun.png")
```

接下来，我们使用以下代码来显示它。第一行从 `PIL` Python 模块加载一个名为 `Image` 的函数。第二行使用变量 `x` 打开它。最后一行等同于之前使用的 `plt.show()`。

```python
from PIL import Image
x= Image.open('fun.png')
x.show()
```

图像如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_590_0.png)

或者，我们可以使用以下代码来显示本地保存的 PNG 文件。

```python
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
x= mpimg.imread('fun.png')
imgplot = plt.imshow(x)
plt.show()
```

## 20.13 保存我们的图形

有时，我们需要出于各种目的保存我们的图表或图形。这里，我们介绍三种实现此目标的方法。第一种方法是直接保存生成的图像；第二种方法是使用截图工具；第三种方法是在程序中编写一段代码。截图工具软件可以在 http://snipping.com/ 下载。

要生成几个图形，方法 I 和 II 是首选。但是，如果我们计划生成许多图表，例如 500 个，前两种方法就不可行了。因此，我们必须使用方法 III。

方法 I：生成图像后，将鼠标光标移到图像上，单击鼠标右键，然后选择“将图像另存为...”，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_591_0.png)

如果我们选择“复制图像”，可以将其粘贴到 Word 文档中。另一方面，如果我们选择“将图像另存为...”，可以将其保存为 PNG 文件。

方法 II：我们可以使用截图工具，通过高亮显示区域，然后保存它。

方法 III：可以使用 `plt.savefig()` 函数。

```python
import yfinance as yf
import matplotlib.pyplot as plt
date1="2021-01-01"
date2="2021-04-30"
df=yf.download("C",start=date1,end=date2)
plt.plot(df.index,df.close)
plt.savefig("Citigroup")
```

运行上述程序后，我们将保存一个名为 `citigroup.png` 的 PNG 文件，因为 PNG 是默认扩展名。请注意，如果我们在最后一行 `plt.savefig("Citigroup")` 之前添加一行 `plt.show()`，我们将保存一个空白图像。

## 20.14 matplotlib.pyplot 中的函数

列出 `matplotlib.pyplot` 子模块中包含的所有函数是一个好主意。从 *第 15 章：Python 模块简介* 中，我们了解到 `dir()` 函数可用于列出模块中包含的所有函数。为了更好地展示，我们使用 `print(dir())` 组合。

```python
import matplotlib.pyplot as plt
print(dir(plt))
```

['Annotation', 'Arrow', 'Artist', 'AutoLocator', 'Axes', 'Button', 'Circle', 'Figure', 'FigureCanvasBase', 'FixedFormatter', 'FixedLocator', 'FormatStrFormatter', 'Formatter', 'FuncFormatter', 'GridSpec', 'IndexLocator', 'Line2D', 'LinearLocator', 'Locator', 'LogFormatter', 'LogFormatterExponent', 'LogFormatterMathtext', 'LogLocator', 'MaxLocator', 'MomentumLocator', 'MultipleLocator', 'Normalize', 'NullFormatter', 'NullLocator', 'Number', 'PolarAxes', 'Polygon', 'Rectangle', 'ScalarFormatter', 'Slider', 'Subplot', 'SubplotTool', 'Text', 'TickHelper', 'Widget', '_INSTALL_FIG_OBSERVERS', '_IP_REGISTERED', 'doc', '_copy_docstring_and_deprecators', '_get_required_interactive_framework', '_interactive_bk', 'log', 'pylab_helpers', 'setup_pyplot_info_docstrings', 'warn_if_gui_out_of_main_thread', 'xkcd', 'acorr', 'angle_spectrum', 'annotate', 'arrow', 'autoscale', 'autumn', 'axes', 'axhline', 'axhspan', 'axis', 'axvline', 'axvspan', 'bar', 'barbs', 'barh', 'bone', 'box', 'boxplot', 'broken_barh', 'cbook', 'cla', 'clabel', 'clf', 'clim', 'close', 'cm', 'cohere', 'colorbar', 'colormaps', 'connect', 'contour', 'contourf', 'cool', 'copper', 'csd', 'cycler', 'delaxes', 'disconnect', 'draw', 'draw_if_interactive', 'errorbar', 'eventplot', 'figimage', 'figlegend', 'fignum_exists', 'figtext', 'figure', 'fill', 'fill_between', 'fill_betweenx', 'findobj', 'flag', 'font_manager', 'gca', 'gcf', 'get_backend', 'get_cmap', 'get_current_fig_manager', 'get_figlabels', 'get_fignums', 'get_plot_commands', 'get_scale_docs', 'getp', 'ginput', 'gray', 'grid', 'hexbin', 'hist', 'hist2d', 'hold', 'hot', 'hsv', 'imread', 'imsave', 'imshow', 'inferno', 'inspect', 'install_repl_displayhook', 'interactive', 'ioff', 'ion', 'isinteractive', 'jet', 'legend', 'locator_params', 'loglog', 'logging', 'magma', 'magnitude_spectrum', 'margins', 'matplotlib', 'matshow', 'minorticks_off', 'minorticks_on', 'mlab', 'new_figure_manager', 'nipy_spectral', 'np', 'numpy', 'ocean', 'pink', 'plasma', 'plot', 'plot_date', 'plotting', 'polar', 'prism', 'psd', 'quiver', 'quiverkey', 'rc', 'rcParams', 'rcParamsDefault', 'rcParamsOrig', 'rc_context', 'rcdefaults', 'register_cmap', 'rgrids', 'savefig', 'sca', 'scatter', 'sci', 'semilogx', 'semilogy', 'set_cmap', 'setp', 'show', 'specgram', 'spring', 'spy', 'stackplot', 'stem', 'step', 'streamplot', 'style', 'subplot', 'subplot2grid', 'subplot_mosaic', 'subplot_tool', 'subplots', 'subplots_adjust', 'summer', 'suptitle', 'switch_backend', 'sys', 'table', 'text', 'thetagrids', 'threading', 'tick_params', 'ticklabel_format', 'tight_layout', 'time', 'title', 'tricontour', 'tricontourf', 'tripcolor', 'triplot', 'triplot', 'uninstall_repl_displayhook', 'violin', 'violinplot', 'vlines', 'waitforbuttonpress', 'winter', 'xcorr', 'xkcd', 'xlabel', 'xlim', 'xscale', 'xticks', 'ylabel', 'ylim', 'yscale', 'yticks']

我们可以使用 `help()` 函数获取上面显示的任何特定函数的信息。假设我们对名为 `contour` 的函数一无所知；我们可以执行以下代码来查找有关它的信息。

```python
import matplotlib.pyplot as plt
help(plt.contour)
```

然后，我们将示例复制并粘贴到我们的 Python 控制台中，如下所示。

```python
import numpy as np
import matplotlib.pyplot as plt
x = np.arange(1, 10)
y = x.reshape(-1, 1)
h = x * y
cs = plt.contourf(h, levels=[10, 30, 50],
                  colors=['#808080', '#A0A0A0', '#C0C0C0'],
                  extend='both')
cs.cmap.set_over('red')
cs.cmap.set_under('blue')
cs.changed()
```

输出结果如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_592_0.png)

这仅作为示例说明。对于本章内容，无需理解 `plt.contour` 函数。

## 20.15 四种合并类型的韦恩图

本节为可选内容。在*第19章：简单数据操作*中，我们使用了多个韦恩图来展示内连接、左连接、右连接和外连接的概念。对于两个数据集的内连接，最终数据集包含同时存在于两个数据集中的观测值。以下代码绘制了此类图表。

```python
from matplotlib import pyplot as plt
from matplotlib_venn import venn2_unweighted
venn2_unweighted(subsets=("A", "B", "Inner join"),
                 set_labels=('Data set A','Data set B'),
                 set_colors=("green","yellow"),alpha=0.7)
plt.show()
```

在下图中，重叠部分即为内连接。

![](img/0652452c78b72830466692f6bfd32d0d_593_0.png)

对于左连接，我们关注第一个数据集。使用以下程序绘制韦恩图。

```python
from matplotlib import pyplot as plt
from matplotlib_venn import venn2_unweighted
venn2_unweighted(subsets = ("A (this part)","B","plus this part as well"),set_labels = ('Data sets A left-join B',''),
                   set_colors=("blue","white"),alpha=0.7)
plt.show()
```

相关图表如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_594_0.png)

数据集 A 左连接 B

我们将右连接和外连接留作章末练习。

## 20.16 货币的时间价值：可视化

本节为可选内容。众所周知，今天的100美元比5年后的100美元更有价值。原因在于我们可以将100美元存入银行以赚取利息。这被称为货币的时间价值。以下代码展示了在不同年份收到10美元的价值比较。圆圈的大小代表价值：价值越高，圆圈越大。

```python
import matplotlib.pyplot as plt
fig1 = plt.figure(facecolor='white')
plt.ax1 =plt.axes(frameon=False)
plt.ax1.set_frame_on(False)
plt.ax1.get_xaxis().tick_bottom()
plt.ax1.axes.get_yaxis().set_visible(False)
x=range(0,11,2)
x1=range(len(x),0,-1)
y = [0]*len(x);
name="Today's value of $10"
plt.annotate(name,xy=(0,0),xytext=(2,0.03),arrowprops=dict(facecolor='black',shrink=2))
s = [50*2.5**n for n in x1];
plt.title("Time value of money ")
plt.xlabel("Number of years of future cash flows")
plt.scatter(x,y,s=s);
plt.show()
```

图表如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_595_0.png)

## 20.17 股票数量与投资组合风险

本节为可选内容。“不要把所有鸡蛋放在一个篮子里”是分散投资组合持仓的著名比喻。对于投资，如果我们以一种简单的方式随机增加投资组合中的股票数量，可以降低市场风险，即对几乎所有公司/股票产生直接影响的风险。对于以下代码，我们获取一个名为 `nStockvsportrisk.pickle` 的Pickle数据集。

```python
import pandas as pd
path="http://datayyy.com/data_pickle/"
myfile="nStocksVSportRisk.pickle"
df=pd.read_pickle(path+myfile)
```

数据的前几行如下所示。对于1只股票的投资组合，平均投资组合风险为49%。对于2只股票的投资组合，其平均值为37%，远低于单只股票投资组合的平均值。

```python
df.head()
Out[564]:
   nStocks  portRisk
0        1  0.49236
1        2  0.37358
2        4  0.29687
3        6  0.26643
4        8  0.24983
```

对于8只股票的投资组合，其市场风险降低了41%（0.49 对比 0.25）。我们可以使用以下代码绘制图表。为完整起见，我们重复了上面显示的几行代码。

```python
import pandas as pd
import matplotlib.pyplot as plt
path="http://datayyy.com/data_pickle/"
myfile="nStocksVSportRisk.pickle"
df=pd.read_pickle(path+myfile)
n=df.nStocks
risk=df.portRisk
plt.plot(n,risk)
plt.show()
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_596_0.png)

从上图可以看出，在达到一定数量的股票后，向投资组合中添加更多股票将不再降低市场风险。一些研究论文认为，在大约50只股票之后，市场风险将趋于稳定，即任何额外添加的股票影响将微乎其微。如果我们选择前18个观测值，最后一个观测值对应于一个75只股票的投资组合，如下所示。

```python
df.iloc[17,]
Out[599]:
nStocks    75.0000
portRisk    0.1986
Name: 17, dtype: float64
```

以下是完整代码。

```python
import pandas as pd
import matplotlib.pyplot as plt
path="http://datayyy.com/data_pickle/"
myfile="nStocksVSportRisk.pickle"
df=pd.read_pickle(path+myfile)
n=df.nStocks
risk=df.portRisk
words='Total portfolio risk'
plt.xlim(0,50)
plt.ylim(0.1,0.5)
plt.hlines(0.19217, 0, 50, colors='r', linestyles='dashed')
plt.annotate('', xy=(5, 0.19),xycoords='data',xytext = (5, 0.28),textcoords='data',arrowprops={'arrowstyle':'<->'})
plt.annotate('', xy=(30,0.19),xycoords='data',xytext = (30,0.1),textcoords='data',arrowprops={'arrowstyle':'<->'})
plt.annotate(words,
xy=(5,0.3),xytext=(25,0.35),arrowprops=dict(facecolor='black',shrink=0.02))
plt.figtext(0.15,0.4,"Diversifiable risk")
plt.figtext(0.65,0.25,"Nondiversifiable risk")
plt.title("Relationship between n and the portfolio risk")
plt.xlabel("Number of stocks in a portfolio")
plt.ylabel("Ratio of Portfolio std to std of one stock")
plt.plot(n[0:17],risk[0:17])
plt.show()
```

输出如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_597_0.png)

## 20.18 matplotlib.pyplot 的图像集合

本节为可选内容。我们可以在 https://matplotlib.org/2.0.2/examples/index.html 找到许多与 `matplotlib.pyplot` 模块相关的有用示例。该网站的顶部如下所示。读者和学生可以采用一种名为“复制粘贴”的策略。

![](img/0652452c78b72830466692f6bfd32d0d_598_0.png)

针对这种所谓的复制粘贴策略，我们设计了一些章末问题。

## 20.19 R 与 Python 的比较

在*第8章：使用R进行简单绘图、图形和动态GIF*中，我们讨论了许多相似/相同的概念或方法。下表展示了R和Python在图形方面的比较。

表 20.1 R 与 Python 在图形方面的比较

| 领域 | R | Python |
| :--- | :--- | :--- |
| 折线图 | plot(x,y) | plt.plot(x,y);plt.show() |
| 添加标题 | plot(,main=title) | plt.title() |
| 标签 | plot(, xlab=,ylab=) | plt.xlabel();plt.ylabel() |
| 饼图 | pie(c(10,50,40)) | plt.pie([10,50,40]) |
| 文本 | library(graphics)<br>text() | plt.text() |
| 保存方法一 | 右键单击图像<br>a) 另存为元文件 ...<br>b) 另存为PostScript | 右键单击鼠标，然后<br>选择“将图像另存为” |
| 方法二 | 使用截图工具<br>使用 Ctrl-shift-print | 使用截图工具<br>使用 Ctrl-shift-print |
| 方法三 | pdf(‘t.pdf’);plot()<br>dev.off() | plt.savefig() |
| 显示PNG图片 | Library(png)<br>graphics.off()<br>a<- readPNG(loc)<br>grid::grid.raster(a) | import<br>matplotlib.pyplot as<br>plt<br>plt.show() |

## 20.20 总结

在本章中，我们讨论了许多与绘图和图形相关的基本技术，例如如何绘制散点图、线性图、二次曲线，以及添加标题、x轴和y轴标签。由于直方图显示了给定数据集的集中程度，因此介绍了 `df.hist()` 函数。本章还重点介绍了Python的 `matplotlib.pyplot` 子模块。此外，我们展示了如何绘制韦恩图来演示四种类型的合并：内连接、左连接、右连接和外连接。

在下一章，*第21章：简单字符串操作*，我们将讨论如何进行简单的字符串操作，例如如何将两个字符串连接在一起、用另一个子字符串替换一个子字符串、获取子字符串、从给定字符串中搜索关键字、将数值转换为字符串变量，反之亦然。之后，我们将讨论正则表达式，例如如何处理相对复杂的字符串。

## 参考文献

- 如何在R中创建韦恩图（8个示例），https://statisticsglobe.com/venn-diagram-in-r
- https://pyx-project.org/index.html
- Matplotlib：使用Python进行可视化，https://matplotlib.org/
- Matplotlib示例：https://matplotlib.org/2.0.2/examples/index.html
- 截图工具软件网站，http://snipping.com/.

## 附录 A：要查看第 20 章的内容，我们输入 .c20

```
> .c20
function(i){
" i  第 20 章：简单的绘图与图表
  ----------------------------------------
1  matplotlib.pyplot
2  绘制简单图形
3  IBM 股价走势
4  绘制直线和二次曲线
5  散点图
6  绘制饼图：plt.pie()
7  添加标题、x 轴和 y 轴标签
8  添加网格
9  添加文本和箭头
10 绘制直方图
11 保存图形的 3 种方法
12 在屏幕上显示图形
13 韦恩图：内连接
14 韦恩图：左连接
15 韦恩图：右连接
16 韦恩图：外连接
17 可视化展示：货币的时间价值
18 可视化展示：股票数量与投资组合风险
19 视频
20 链接
21 R 与 Python 的比较

示例 #1:>.c20   # 查看上面的列表
示例 #2:>.c20(1) # 查看第 1 项的解释
```

## 练习

20.1 根据以下代码，pyplot 是一个函数还是一个子模块？
import matplotlib.pyplot as plt

20.2 为什么下面代码的第一行比第二行更好？
import matplotlib.pyplot as plt
from matplotlib.pyplot import *

20.3 编写一个 Python 程序，下载位于 http://datayyy.com/data_pickle/ff3Monthly.pickle 的数据集，并绘制 SMB 和 HML 的图形。

20.4 本章提到了三种保存绘图和图形的方法。它们各自的优缺点是什么？

20.5 我们可以从哪里下载截图工具？

20.6 我们如何找出 plt 中包含的所有函数？
import matplotlib.pyplot as plt

20.7 使用 Python yfinance 模块下载沃尔玛的股价，并绘制最近 6 个月的收盘价。

20.8 以下两行代码是否等价？
import matplotlib.pyplot as plt
from matplotlib import pyplot as plt

20.9 编写一个 Python 程序，在屏幕上显示以下图像。http://datayyy.com/images/sas2.png。

20.10 我们如何保存生成的图形或图像？

20.11 假设我们有一个 40 名学生的班级。其中，10 名学生获得 A，12 名获得 B+，5 名获得 B，其余获得 C。绘制一个饼图来展示这些结果。添加标题和一些说明（标签）。

20.12 使用 Python yfinance 模块下载强生公司（股票代码 JNJ）在过去一年（例如 2020 年 5 月 1 日至 2021 年 5 月 1 日）的每日价格。首先估算每日收益率，然后绘制其随时间（日期）变化的图形。

20.13 根据上述问题，对标准普尔 500 指数执行相同操作。数据来源为 http://finance.yahoo.com，标准普尔 500 指数的股票代码是 ^GSPC。市场指数（标准普尔 500）是否比强生公司的股票波动更大？

20.14 调试以下程序。

```
import yfinance as yf
import matplotlib.pyplot as plt
date1="3/24/1999"
date2="1999/7/21"
df=yf.download("WMT",start=date1,end=date2)
plt.plot(df.index,df.Close)
plt.show()
plt.savefig("wmt.png")
```

20.15 下载 IBM（股票代码 IBM）和标准普尔 500（雅虎财经股票代码 ^GSPC）过去 3 年的月度价格数据。估算它们的收益率。将 IBM 的收益率作为 y，标准普尔 500 的收益率作为 x，绘制它们之间的关系图。它看起来像线性关系吗？

20.16 调试以下程序。

```
import numpy as np
import matplotlib.pyplot as plt
x=np.linspace(-5,6,20)
y=2*x**2+4
plot(x,y)
text(10,-6, 'our graph')
```

20.17 假设我们的投资组合中有 4 只股票，持股比例分别为 24%、50%、15%、11%。绘制一个饼图来展示这些数值。

20.18 在本章中，我们使用了 matplotlib.pyplot 子模块中包含的函数。matplotlib 模块中包含哪些函数？

20.19 在金融学中，一个主要假设是股票收益率服从正态分布。使用 yfinance 模块下载 IBM 的每日价格数据。计算其每日收益率，并绘制直方图以查看其分布。

20.20 在 https://archive.ics.uci.edu/ml/machine-learning-databases/iris/ 下载名为 iris.data 的数据集，并编写一个 Python 程序来回答以下问题。

- 1) 有多少个观测值？
- 2) 有多少个物种？
- 3) 它们的百分比是多少？
- 4) 绘制一个饼图来展示它们的份额。

20.21 在 https://archive.ics.uci.edu/ml/machine-learning-databases/car/ 下载名为 car.data 的数据集。其前几行如下所示。

```
vhigh,vhigh,2,2,small,low,unacc
vhigh,vhigh,2,2,small,med,unacc
vhigh,vhigh,2,2,small,high,unacc
vhigh,vhigh,2,2,med,low,unacc
vhigh,vhigh,2,2,med,med,unacc
```

从另一个名为 car.names 的文件中，我们可以找到关于这 6 列定义的以下信息。

| 列名 | 取值 |
|---|---|
| buying | v-high, high, med, low |
| maint | v-high, high, med, low |
| doors | 2, 3, 4, 5-more |
| persons | 2, 4, more |
| lug_boot | small, med, big |
| safety | low, med, high |

编写一个 Python 程序来完成以下任务：

- 1) 生成一个名为 car.pickle 的 pickle 数据集。
- 2) 每一列的每个类别有多少个计数？
   例如，对于第一列“buying”，有 4 个类别：v-high、high、med 和 low。
- 3) 使用饼图来展示它们的份额。

------------------- 复制粘贴 -------------------

20.22 在 https://matplotlib.org/2.0.2/examples/api/joinstyle.html，复制粘贴 joinstyles.py 的代码。

20.23 在 http://datayyy.com/data_pickle/marketCap.pkl，我们可以下载一个表示许多股票市场份额的 Pickle 数据集。其前几行如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_602_0.png)

编写一个 Python 程序来回答以下问题。

- 1) 有多少只股票可用？
- 2) 纽约证券交易所（NYSE）和美国证券交易所（AMEX）各有多少只股票？
- 3) 根据这些交易所绘制一个饼图。

20.24* 首先，使以下代码更具可读性。

```
from matplotlib import pyplot as plt
from matplotlib_venn import venn2_unweighted
venn2_unweighted(subsets = ("A", "B", "Inner join"),
    set_labels = ('Data set A', 'Data set B'),
    set_colors=("green", "yellow"), alpha=0.7)
plt.show()
```

然后，编写用于右连接和外连接的 Python 代码。

20.25 根据统计数据，16 至 24 岁的驾驶员占所有交通死亡人数的 21%。按人均计算，25 岁以下的驾驶员在任何年龄段中涉及致命碰撞的比例最高，具体如下：

- 15 岁及以下占 5%
- 16 至 24 岁占 21%
- 25 至 54 岁占 47%
- 55 岁及以上占 27%

根据以上统计数据，编写一个 Python 程序来绘制饼图。一个示例如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_603_0.png)

-------- R 与 Python 的比较 -----------------------

20.26 对于 R，我们如何对 x、y 图应用 plot() 函数？Python 中 plt.plot() 的 plt 前缀是什么？R 中的 plot() 和 Python 中的 plt.plot() 具有相同的属性吗？

20.27 在 R 和 Python 中，我们如何为图形添加标题？

20.28 在 R 和 Python 中，我们如何为图形添加 x 轴和 y 轴标签？

20.29 保存生成的绘图或图形时，R 和 Python 都可以应用哪些方法？

20.30 在本章中，使用了 np.random.normal() 函数。R 中的等效函数是什么？

20.31 编写一个 R 程序，找出 https://matplotlib.org/2.0.2/examples/api/joinstyle.html 上有多少个示例？

20.32 为什么使用截图工具来保存图形？使用 R 或 Python 生成的图形有什么区别吗？

20.33 在 http://datayyy.com/data_R/marketCap.RData，我们可以下载一个关于市值的 R 数据集。前几行如下所示。

> head(x)

| SYMBOL | NAME | MARKETCAP | EXCHANGE |
| :--- | :--- | :--- | :--- |
| 1 | A Agilent Technologies, Inc. | 12852.3 | NYSE |
| 2 | AA Alcoa Inc. | 28234.5 | NYSE |
| 3 | AA-P Alcoa Inc. | 43.6 | AMEX |
| 4 | AAC Ableauctions.Com Inc | 4.3 | AMEX |
| 5 | AAI AirTran Holdings, Inc. | 156.9 | NYSE |
| 6 | AAP Advance Auto Parts Inc | 3507.4 | NYSE |

下载上述数据集，然后编写一个 Python 程序来生成相应的 Pickle 数据集。同时展示 R 和 Python 程序。

## 第21章

## 使用Python进行简单的字符串操作

### 引言

在*第18章：Python循环与条件*中，有一个示例向我们展示了如何使用双重循环下载所有SEC季度索引zip文件。这个练习的关键是设计两个变量，分别称为y（代表年份）和q（代表季度）。为了将它们与SEC的路径和其他短语拼接起来，我们使用了加号（+）。此外，为了将整数（如2021）转换为字符串，我们使用了`str()`函数。在处理文本数据时，我们必须掌握与字符串操作相关的基本技能。本章将涵盖以下主题：

- 如何将字符串赋值给变量？
- 将两个或多个字符串拼接在一起
- 转换为大写/小写
- 将数字转换为字符串，反之亦然
- 显示所有内置的字符串相关函数：`dir('')`
- 查找特定函数（如`string.replace()`）的信息
- `string.replace()`：用新字符串替换旧字符串
- `string.index()`：查找第一次出现的起始位置
- `string.rindex()`：查找最后一次出现的起始位置
- `string.join()`：使用一个字符串连接一组字符串
- `string.split()`：根据给定的分隔符分割字符串
- `string.strip()`：移除前导/尾随空格（空白）
- 正则表达式和Python模块`re`
- 示例 #1：从文本输入生成`ff3Monthly.pickle`
- 示例 #2：SEC财务报表数据集的应用

## 21.1 赋值字符串变量

从*第11章：使用R进行简单的字符串操作*中，我们已经了解到一对双引号或单引号可以用来将字符串赋值给变量，如下所示。

```
> a<-"I love"
> b<-'dogs'
> is.character(a)
[1] TRUE
```

在最后一行，`is.character()`函数用于测试该变量是否为字符串。与R类似，一对双引号或单引号可以用来定义字符串。

```
>>>a="This is great"
>>>a.isnumeric()
Out[2]: False
>>>type(a)
Out[3]: str
```

本章稍后，我们将展示如何将数值转换为字符串。

## 21.2 将两个字符串拼接在一起

从*第11章：使用R进行简单的字符串操作*中，我们了解到`paste()`或`paste0()`函数可以用来将多个字符串组合在一起，如下所示。

```
> a<-"I love"
> b<-"dogs"
> paste(a,b) # sep的默认值是一个空格
[1] "I love dogs"
> paste(a,b,sep="") # a和b之间没有空格
[1] "I lovedogs"
> paste0(a,b) # sep的默认值是空
[1] "I lovedogs"
```

对于Python，这要简单得多，因为我们使用加号（+）来组合两个或多个字符串。

```
>>> a="I love"
>>> b="dogs"
>>>a+b     # 与R的paste0()函数相同
Out[4]: 'I lovedogs'
>>>a+" "+b  # 在两个字符串之间添加一个空格
Out[5]: 'I love dogs'
```

## 21.3 转换为大写和小写

对于R，要将字符串转换为全大写或全小写，我们有两个函数：`toupper()`和`tolower()`。

```
> toupper('Mary')
[1] "MARY"
> tolower('John')
[1] "john"
```

对于Python，我们使用`string.upper()`和`string.lower()`。

```
>>>a="This is a GREAT idea."
>>> a.upper()
Out[22]: 'THIS IS A GREAT IDEA.'
>>> a.lower()
Out[23]: 'this is a great idea.'
```

## 21.4 所有内置的字符串相关函数：`dir("")`

使用`dir()`函数可以很容易地找到所有内置的字符串相关函数。输入是一个字符串或简单的空字符串，例如一对双引号`dir("")`或一对单引号`dir('')`。

```
>>>print(dir(''))
['__add__', '__class__', '__contains__', '__delattr__', '__dir__', '__doc__', '__eq__',
'__format__', '__ge__', '__getattribute__', '__getitem__', '__getnewargs__', '__gt__',
'__hash__', '__init__', '__init_subclass__', '__iter__', '__le__', '__len__', '__lt__',
'__mod__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__',
'__rmod__', '__rmul__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__',
'capitalize', 'casefold', 'center', 'count', 'encode', 'endswith', 'expandtabs', 'find',
'format', 'format_map', 'index', 'isalnum', 'isalpha', 'isascii', 'isdecimal', 'isdigit',
'isidentifier', 'islower', 'isnumeric', 'isprintable', 'isspace', 'istitle', 'isupper',
'join', 'ljust', 'lower', 'lstrip', 'maketrans', 'partition', 'removeprefix', 'removesuffix',
'replace', 'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip', 'split', 'splitlines',
'startswith', 'strip', 'swapcase', 'title', 'translate', 'upper', 'zfill']
```

## 21.5 查找字符串相关函数的信息

要查找名为`replace`的函数的信息，我们使用`help("".replace)`，如下所示。

```
>>>help(''.replace)
Help on built-in function replace:
replace(old, new, count=-1, /) method of builtins.str instance
    Return a copy with all occurrences of substring old replaced
    by new.

    Count: Maximum number of occurrences to replace.
    -1 (the default value) means replace all occurrences.

    If the optional argument count is given, only
    the first count occurrences are replaced.
```

根据上述说明，我们有以下示例。

```
>>> 'aaa bbb ccc 99'.replace("a","5") # 所有'a'
Out[4]: '555 bbb ccc 99'
```

对于上述代码，我们没有第三个输入，因为它是可选的。这意味着它取其默认值-1，并表示所有情况都将被替换。这个默认设置与R的`gsub()`函数非常相似，即进行全局替换。

```
>>> 'aaa Abb ccc 99'.replace("a","5",2) # 2个a
Out[5]: '55a Abb ccc 99'
>>> 'Aaa bbb ccc 99'.replace("a","5") # 区分大小写
Out[6]: 'A55 bbb ccc 99'
```

## 21.6 移除前导和尾随空格

对于以下字符串，它有一些前导和尾随空格。当将此字符串与其他字符串组合时，通常必须移除这些空格。例如，在https://www.sec.gov/Archives/edgar/full-index/2021/QTR1/，我们可以下载2021年第一季度的SEC索引文件。如果我们的年份字符串是" 2020 "，那么在将其与其他部分拼接之前，我们必须移除第一个和最后一个空白。要移除这些前导和尾随空白，我们可以使用`S.strip()`来移除它们。

```
>>>a=' this is a great job   '
>>>len(a)
Out[4]: 23
>>>b=a.strip()
>>>b
Out[5]: 'this is a great job'
>>>len(b)
Out[6]: 19
```

## 21.7 首字母大写

有时，我们需要将字符串变量的首字母大写。对于这些情况，我们使用`s.capitalize()`函数，其中`s`是一个字符串变量。

```
>>>a='john helps this task.'
>>>a.capitalize()
Out[11]: 'John helps this task.'
```

另一个函数`s.swapcase()`交换字符串中的大写和小写字母，如下所示。

```
>>>a="This is great"
>>>a.swapcase()
Out[45]: 'tHIS IS GREAT'
```

## 21.8 数字与字符串的相互转换

在下载SEC季度索引数据文件时，我们使用`str()`函数将`y`（代表年份）这个整数值转换为字符串。

```
>>>str(2020)
Out[1]: '2020'
>>>float('35.2')
Out[2]: 35.2
>>>int("24")
Out[3]: 24
```

当我们的字符串包含小数点时，我们会得到错误消息。

```
>>>int("24.")
Traceback (most recent call last):
  File "<ipython-input-14-27b2909026c6>", line 1, in <module>
    int("24.")
ValueError: invalid literal for int() with base 10:
'24.'
```

当我们看到“ValueError”时，这相当烦人，因为当它出现时，我们的程序将停止运行。在本章末尾，我们将展示一种测试此类错误的方法。这是一个可选部分。

## 21.9 `string.replace()`函数

此函数的基本格式是`('old', 'new', ourString)`。参见下面的简单示例。

```
>>>a="I love dogs"
>>>a.replace('dogs','cats')
Out[76]: 'I love cats'
```

第三个输入是`count`，表示旧字符串将被替换的次数。如果取值为2，则只有前两次出现会被替换。此输入值的默认值为-1，这意味着替换所有出现。此默认值等同于R的`gsub()`函数，其中`g`代表全局“替换”。

```
>>> a="aaa bbb ccc 999"
>>>a.replace('a','3')
Out[84]: '333 bbb ccc 999'
>>> a.replace('a','3',2)
Out[85]: '33a bbb ccc 999'
```

## 21.10 `string.split()`函数

有时，一行或字符串有几个部分由某些字符分隔，例如逗号（CSV文件）、制表符、分号、星号等。对于这些行或数据，我们需要一个工具在第一步将它们分开，然后才能进一步处理。对于以下情况，我们计划从给定字符串“5/4/2021”中分离出月份、日期和年份。对于这个字符串，我们知道正斜杠被用作分隔符。

```
>>>a="5/4/2021"
>>>b=a.split("/")
>>>b
Out[61]: ['5', '4', '2021']
>>>len(b)
Out[62]: 3
```

从前面的章节中，我们了解到可以从CSV输入数据集生成ff3Monthly.pickle。在处理文本文件时，我们可以应用s.split()函数。这将在本章后面进行讨论。

## 21.11 string.join()函数

如果我们想用同一个字符串来连接一组字符串，可以使用s.join()函数。我们可以将其理解为使用s来连接其他字符串集合。下面展示了一个例子，其中使用格式斜杠'/'来连接2000、5和4。

```
>>>b="/"
>>>b.join(["2020","5", "4"])
Out[3]: '2020/5/4'
```

从某种意义上说，a="/".join(["2020","5", "4"])与下面所示的a.split("/")是相反的操作。

```
>>>a="/".join(["2020","5", "4"])
>>> a
Out[4]: '2020/5/4'
>>>a.split("/")
Out[5]: ['2020', '5', '4']
```

## 21.12 string.index()函数

此函数返回子字符串的起始位置。

```
>>>a="this is "
>>>a.index("this")
Out[618]: 1    # 起始位置是1
>>>b="abc this is "
>>>b.index("this")
Out[619]: 4    # 起始位置是4
```

从某种意义上说，这个函数可以看作类似于R语言的grep()函数。

```
> a<-"this is a great job"
> grep("job",a)
[1] 1
> grep("task",a)
integer(0)
```

## 21.13 首次与末次出现

s.index()和s.rindex()函数的区别在于，前者返回第一个匹配项（出现）的起始位置，而后者返回最后一个匹配项（出现）的起始位置。字母'r'代表'rear'（后部）。以下字符串故意包含了三次单词'great'。

```
>>> text = "this is a great great great idea."
>>>a=text.rindex("great")
>>>print(a)
    22  # 最后一个'great'的起始位置
>>>b=text.index("great")
>>>print(b)
    10  # 第一个'great'的起始位置
```

## 21.14 string.count()函数

string.count()函数计算输入子字符串的出现次数。对于以下示例，'this'在第一行出现一次，在第二行出现三次。

```
>>>"this is a good idea".count("this")
    Out[620]: 1
>>>"this this this is a good idea".count("this")
    Out[621]: 3
```

## 21.15 重复指示符：?、+、*和.（点）

在第11章：使用R进行简单字符串操作中，我们展示了下表，提供了这些所谓重复指示符的定义。

表21.1 几个重复指示符的定义

| 符号 | 描述 |
| :--- | :--- |
| .（点） | 任意字符重复一次 |
| ? | 在一个字符之后，重复0次或1次 |
| + | 在一个字符之后，重复1次、2次、...或n次 |
| * | 在一个字符之后，重复0次、1次、2次、...或n次 |
| {n} | 恰好重复n次 |

我们可以通过指定上述指示符之一来尝试不同的方法。如果我们想从一个固定短语开始删除所有内容，可以使用"(phrase).*"，这意味着固定短语之后的任何符号，并重复任意次数（包括零次）。在本章后面，我们将展示上述重复指示符的一些应用。

## 21.16 Python re模块

re模块是为正则表达式设计的。dir()函数可用于显示模块内所有内置函数，如下所示。

```
>>>import re
>>>print(dir(re))
['A', 'ASCII', 'DEBUG', 'DOTALL', 'I', 'IGNORECASE', 'L', 'LOCALE', 'M',
'MULTILINE', 'Match', 'Pattern', 'RegexFlag', 'S', 'Scanner', 'T',
'TEMPLATE', 'U', 'UNICODE', 'VERBOSE', 'X', '_MAXCACHE', '__all__',
'__builtins__', '__cached__', '__doc__', '__file__', '__loader__',
'__name__', '__package__', '__spec__', '__version__', '_cache',
'_compile', '_compile_repl', '_expand', '_locale', '_pickle',
'_special_chars_map', '_subx', 'compile', 'copyreg', 'enum',
'error', 'escape', 'findall', 'finditer', 'fullmatch', 'functools',
'match', 'purge', 'search', 'split', 'sre_compile', 'sre_parse',
'sub', 'subn', 'template']
```

正如我们在*第11章：Python模块简介*中提到的，help()函数可用于获取给定函数的更多信息，例如help(re.sub)，其中re.sub()是一个用于替换的函数。

## 21.17 使用re的示例

在本节中，我们提供几个使用Python re模块进行正则表达式操作的示例。对于第一个示例，我们计划搜索短语“we.....analysis”，其中'we'是第一个单词，'analysis'是最后一个单词。为此，我们使用短语“^we.*analysis$”。

```
>>>import re
>>>string="We plan to use the Python re module for text analysis"
>>>= re.search("^we.*analysis$",string)
>>>if (a):
    print("we found a match!")
    else:
    print("Sorry, no match found")
```

在上面的代码中，脱字符^表示字符串的开头，而美元符号$表示字符串的结尾。点号和星号的组合.*表示中间的任何内容。.*的组合在字符串操作中使用非常频繁。在下一个示例中，我们将展示如何使用re.findall()函数。

```
>>>import re
>>>x="Continue learning is part of continuous improvement"
>>>a = re.findall("in",x)
>>>print(a)
['in', 'in', 'in']
```

## 21.18 特殊字符

在R中，假设我们想用字母'z'替换所有数字；我们有以下代码。

```
> gsub("[1-90]","z","12345abc")
[1] "zzzzzabc"
>
```

在上面的代码中，[1-90]代表从1到9的数字加上零，[]表示“或”组合，gsub()用于全局替换。对于Python，让我们看一个简单的例子。对于以下字符串，我们计划用字母'z'替换所有数字1。

```
>>>import re
>>>a="12345 abcd323"
>>>re.sub("1","z",a)   # 替换数字1
    out[56]: 'z2345 abcd323'
```

接下来，我们将1或2替换为'z'

```
>>>re.sub("1|2","z",a) # 替换数字1和2
Out[57]: 'zz345 abcd3z3'
>>>re.sub("[1|2]","z",a) # 替换数字1和2
Out[58]: 'zz345 abcd3z3'
```

像R一样，替换从1到9的所有数字加上0。

```
>>>re.sub("[1-90]","z",a) # 替换所有数字
Out[59]: 'zzzzz abcdzzz'
```

对于Python，我们有一个表示所有数字的快捷方式\d，如下所示。

```
>>>import re
>>>a="12345 abcd323"
>>>re.sub("\d","z",a) # 替换所有数字
Out[60]: 'zzzzz abcdzzz'
```

下表列出了所有这些快捷方式。

表21.2 正则表达式的更多组合

| | 解释 | 示例 |
|---|---|---|
| \d | 所有数字值 | re.sub("\d","",S) # 移除所有数字 |
| \D | 与\d相反<br>所有非数字 | re.sub("\D","",S) # 保留所有数字 |
| \s | 空白字符 | re.sub("\s","",S) # 移除所有<br># 空白字符 |
| \S | 与\s相反 | re.sub("\S","",S) # 保留所有<br># 空白字符 |
| \w | 单词字符 | re.count("\w",S) # 计数单词 |
| \W | 与\w相反 | re.sub("\W",S) # 移除非单词字符 |

在上表中，\s代表空白字符。Python使用空白字符做两件事：换行符用于终止逻辑行，缩进变化用于分隔代码块。这两种行为在某种程度上是上下文相关的。Python区分物理行和逻辑行。物理行是实际的文本行：一串字符，以换行符结尾。注意\w（小写w）表示任何单词字符（字符可以是a到Z的字母、0-9的数字和下划线(_)）。

## 21.19 位置相关的特殊字符

在许多场景中，我们关心字符串的位置。例如，我们计划在单词“I”出现在句子开头时将其替换为“we”。下表显示了一些这样的特殊字符。

表21.3 位置相关的特殊字符

| | 解释 | 示例 |
|---|---|---|
| \A | 在字符串开头 | re.sub("\Awe", "They", String) |
| \Z | 在字符串结尾 | re.sub("\Zmethod", "analysis", S) |
| \b | 'b'代表both，即在开头或结尾 | re.sub("\bgood", "bad", string) |
| \B | 与\b相反 | re.sub("\Bgood", "bad", string) |

以下是几个例子。在以下字符串中，有两个we。但是，我们打算替换句子最开头的We，即\Awe。

```
>>>import re
>>>s="we plan to do this. we will learn Python"
>>>s2=re.sub("\Awe", "They",s)
>>>s2
Out[84]: 'They plan to do this. We will learn Python'
```

这里\Awe等同于^we，如下所示。

```
>>>s3=re.sub("^we", "They",s)
>>>s3
Out[86]: 'They plan to do this. We will learn Python'
```

## 21.20 示例 #1：生成 ff3monthly.pickle

在*第16章：数据输入*中，我们了解了如何通过输入CSV文件来生成ff3Monthly.pickle。这里，我们的输入是一个文本文件。首先，我们访问French教授的数据库 http://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html，然后搜索3个因子，如下所示。

```
Fama/French 3 Factors          TXT  CSV  Details
Fama/French 3 Factors [Weekly] TXT  CSV  Details
Fama/French 3 Factors [Daily]  TXT  CSV  Details
```

我们下载zip文件，即上面第一行的TXT文件。zip文件的名称是*F-F_Research_Data_Factors.CSV*。解压文件后，我们将得到两个数据集：月度数据集和年度数据集。我们制作了月度数据集可在 http://datayyy.com/data_txt/ff3Monthly.txt 获取。第一步，我们将其下载到当前工作目录。

```python
from download import download
path="http://datayyy.com/data_txt/"
myfile="ff3Monthly.txt"
download(path+myfile,myfile)
```

接下来，我们编写一个Python程序来生成pickle数据集。下面，我们假设使用上述代码下载的ff3Monthly.txt位于当前工作目录下。

```python
import numpy as np
import pandas as pd
x=open("ff3Monthly.txt","r") # 'r' 表示读取
data=x.readlines()
f=[]
myIndex=[]
for i in range(4,np.size(data)):
    t=data[i].split()    # S.split() 函数
    d=int(t[0])*100+1
    d2=pd.to_datetime(d,format="%Y%m%d").date()
    myIndex.append(d2)
    for j in range(1,5):
        k=float(t[j])
        f.append(k/100)
#
n=len(f)
m=int(n/4)
f1=np.reshape(f,[m,4])
names=['MKT_RF','SMB','HML','RF']
df=pd.DataFrame(f1,index=myIndex,columns=names)
df.to_pickle("ff3Monthly.pkl")
```

在上面的代码中，我们应用了s.split()和np.reshape()函数。对于上述程序，我们手动从月度数据中移除了年度数据。这不是很方便。问题是：为什么要编写程序来移除那些年度数据？一个观察是，月度数据和年度数据之间有一条空行，如下所示。

202102 2.78 2.11 7.08 0.00
202103 3.09 -2.48 7.40 0.00

年度因子：一月至十二月
Mkt-RF SMB HML RF
1927 29.47 -2.46 -3.75 3.12
1928 35.39 4.41 -5.83 3.56

空行的长度非常短，例如1。以下代码利用这一特性来移除年度观测值。

```python
import numpy as np
x=open("c://temp/F-F_Research_Data_Factors.txt","r")
data=x.readlines()
n=np.size(data)
for i in range(10,n):
    x=data[i]
    n0=len(x)
    if n0<3:
        print(i)
        break
#
data2=data[0:i]
np.shape(data)
    out[108]: (1240,)
np.shape(data2)
    out[109]: (1141,)
```

读者可以在 http://datayyy.com/data_txt/F-F_Research_Data_Factors.txt 下载输入数据集。或者，也可以从French教授的数据库下载zip文件。

## 21.21 R与Python的比较

在简单的字符串操作方面，下表展示了R与Python的比较。

表21.3 R与Python的比较

| 领域 | R | Python |
|---|---|---|
| 赋值 | "" 或 '' | "" 或 '' |
| 连接两个字符串 | paste(string1,string2) paste0(string1,string2) | String1+" "+string2 string1+string2 |
| 转换为大写 | toupper(string) | string.upper() |
| 转换为小写 | tolower(string) | string.lower() |
| 值转换为字符串 | as.character() toString() | str() |
| 字符串转换为值 | as.numeric() | float() int() |
| 替换 | sub(old,new,string) | String.replace(old,new,count=2) |
| 全局替换 | gsub(old,new,string) | string.replace(old,new) |
| 去除前导空格 | sub("^ ","",string) | S.strip() # 移除前导/尾随空格 |
| 去除尾随空格 | sub(" $","",string) | * |
| 字符串长度 | length() | len() |
| 分割字符串 | strplit() | string.split() |
| 移除前导空格 | gsub("^ *","",string) | string.strip() |
| 移除尾随空格 | gsub(" *$","",string) | string.strip() |
| 首字母大写 | library(stringi) stri_trans_totitle() | string.capitalize() |

## 21.22 下载和处理zip文件

本节是可选的。在上一节中，我们从French教授的数据库下载了一个zip格式的月度三因子文件，解压它，然后移除了年度数据。一种更好的方法是编写一个程序来完成以下任务：1) 下载zip文件，2) 打开文本文件，3) 处理它并生成pickle数据集。以下代码完成了前两个任务。

```python
import pandas as pd
from io import BytesIO
from zipfile import ZipFile
from download import download
p1="http://mba.tuck.dartmouth.edu/pages/"
p2="faculty/ken.french/ftp/"
myfile="F-F_Research_Data_Factors_CSV.zip"
infile=p1+p2+myfile
download(infile,"t.zip",replace=True)
#
a=ZipFile("t.zip")
name=a.namelist()[0]
f = a.open(name)
x=f.read()
df = pd.read_table(BytesIO(x))
#np.shape(df) # Out[136]: (1236, 1)
```

## 21.23 ValueError处理

本节是可选的。在上一节中，当将字符串转换为整数时，我们可能会看到如下所示的错误消息。当此错误发生时，我们的程序将停止。

```python
>>>s='24.'
>>>final=int(s)
Traceback (most recent call last):
  File "<ipython-input-234-1bc476ee9e7b>", line 2, in <module>
    final=int(s)
ValueError: invalid literal for int() with base 10: '24.'
```

这里是另一个与平方根相关的例子。

```python
>>>import math as m
>>>m.sqrt(-20)
Traceback (most recent call last):
  File "<ipython-input-239-eba4a97149b4>", line 1, in <module>
    m.sqrt(-20)
ValueError: math domain error
```

使用以下代码，我们可以避免程序被中断。

```python
s='24.'
try:
    final=int(s)
except ValueError as ve:
    final=-9
```

在上面的代码中，如果s='24'，名为final的变量将具有整数值24。另一方面，如果s='24.'，多了一个小数点，名为final的变量将具有值-9。换句话说，如果final不等于-9，我们程序的其余部分将顺利运行。如果等于-9，我们将打印一条警告消息，然后退出程序。

## 21.24 示例 #2：SEC财务报表数据集

本节是可选的。在 https://www.sec.gov/dera/data/financial-statement-data-sets.html，我们可以下载SEC财务报表数据集。顶部部分如下所示。

# 财务报表数据集

2009年1月 - 2022年3月

![](img/0652452c78b72830466692f6bfd32d0d_621_0.png)

其中指出“以下财务报表数据集提供来自所有财务报表表面财务数据的数值信息。这些数据是从使用可扩展商业报告语言（XBRL）向委员会提交的公司财务报告的附录中提取的。与更全面的财务报表和附注数据集（提供所有财务报表及其附注的数值和叙述性披露）相比，财务报表数据集更为紧凑。”使用以下代码，我们可以访问一个pickle数据集。

```python
>>>import pandas as pd
>>>path="http://datayyy.com/data_pickle/"
>>>myfile="bs2019q4.pickle"
>>>df=pd.read_pickle(path+myfile)
>>>df.head()
```

前几行如下所示。

```python
>>>df.head()
Out[179]:
   CIK    DDATE    PERIOD  ...  REPORT  LINE      NAME
0  1750  20191130  20191130  ...       2     8  AAR CORP
1  1750  20191130  20191130  ...       2    19  AAR CORP
2  1750  20190531  20191130  ...       2    19  AAR CORP
3  1750  20190531  20191130  ...       2     8  AAR CORP
4  1750  20190531  20191130  ...       2    17  AAR CORP

[5 rows x 9 columns]
```

我们需要重置选项以查看更多列。

```python
>>>pd.set_option('display.max_columns',None)
>>>df.head()
```

现在，更新后更清晰的输出如下所示。

## 第21章

```python
>>>df.head()
Out[181]:
   CIK    DDATE    PERIOD  \n0  1750  20191130  20191130   
1  1750  20191130  20191130   
2  1750  20190531  20191130   
3  1750  20190531  20191130   
4  1750  20190531  20191130   

                          TAG  \n0  EquipmentOnOrAvailableForShortTermLease   
1  AssetsNoncurrentExcludingPropertyPlantAndEquip...   
2  AssetsNoncurrentExcludingPropertyPlantAndEquip...   
3  EquipmentOnOrAvailableForShortTermLease   
4              EquipmentOnLongTermLease   

                                              PLABEL          VALUE  \n0  Rotable assets and equipment on or available f...  6910000000.0000%   
1                                  Total other assets  5484000000.0000%   
2                                  Total other assets  4319000000.0000%   
3  Rotable assets and equipment on or available f...  6530000000.0000%   
4      Rotable assets supporting long-term programs  2160000000.0000%   

   REPORT  LINE        NAME  
0       2     8  AAR CORP   
1       2    19  AAR CORP   
2       2    19  AAR CORP   
3       2     8  AAR CORP   
4       2    17  AAR CORP
```

CIK是SEC用于代表公司的中央识别密钥，DDATE是备案日期，Period是财政年度结束月份。最重要的三列是TAG、PLABEL和Value。下面，我们删除几列以使我们的数据集更易于管理。

```python
import numpy as np
import pandas as pd
path="http://datayyy.com/data_pickle/"
myfile="bs2019q4.pickle"
df=pd.read_pickle(path+myfile)
x=[df.CIK,df.PERIOD,df.TAG,df.PLABEL,df.VALUE]
x2=np.mat(x).T
df2=pd.DataFrame(x2)
names=["CIK","PERIOD","TAG","LABEL","VALUE"]
df2.columns=names
df2.head()
```

输出如下所示。

```python
>>>df2.head()
Out[193]:
   CIK    PERIOD  \n0  1750  20191130   
1  1750  20191130   
2  1750  20191130   
3  1750  20191130   
4  1750  20191130   

                          TAG  \n0  EquipmentOnOrAvailableForShortTermLease   
1  AssetsNoncurrentExcludingPropertyPlantAndEquip...   
2  AssetsNoncurrentExcludingPropertyPlantAndEquip...   
3  EquipmentOnOrAvailableForShortTermLease   
4              EquipmentOnLongTermLease   

                                              LABEL          VALUE  
0  Rotable assets and equipment on or available f...  6910000000.0000%   
1                                  Total other assets  5484000000.0000%   
2                                  Total other assets  4319000000.0000%   
3  Rotable assets and equipment on or available f...  6530000000.0000%   
4      Rotable assets supporting long-term programs  2160000000.0000%
```

## 21.25 模拟 R 语言的 grep() 函数

本节为可选内容。在 R 语言中，我们有一个名为 `grep()` 的函数。下面，我们首先获取一个与 2019 年第四季度资产负债表相关的 R 数据集。该数据集来源于 SEC 财务报表数据集，网址为 https://www.sec.gov/dera/data/financial-statement-data-sets.html。在 *第 23 章：项目 #2：SEC 财务报表数据集* 中，我们将解释如何生成此数据集。

```r
>path<-'http://datayyy.com/data_R/'
>infile<-paste0(path,'bs2019q4.RData')
>x=get(load(url(infile)))
> head(x)
TICKER CIK DDATE PERIOD TAG
1 AIR 1750 20191130 20191130 EquipmentOnOrAvailableForShortTermLease
2 AIR 1750 20191130 20191130 AssetsNoncurrentExcludingPropertyPlantAndEquipment
3 AIR 1750 20191130 20191130 AssetsNoncurrentExcludingPropertyPlantAndEquipment
4 AIR 1750 20190531 20191130 EquipmentOnOrAvailableForShortTermLease
5 AIR 1750 20190531 20191130 EquipmentOnLongTermLease
6 AIR 1750 20191130 20191130 EquipmentOnLongTermLease
PLABEL VALUE REPORT LINE NAME
1 Rotable assets and equipment on or available for short-term lease 69100000.0000 2 8 AAR CORP
2 Total other assets 548400000.0000 2 19 AAR CORP
3 Total other assets 431900000.0000 2 19 AAR CORP
4 Rotable assets and equipment on or available for short-term lease 65300000.0000 2 8 AAR CORP
5 Rotable assets supporting long-term programs 216000000.0000 2 17 AAR CORP
6 Rotable assets supporting long-term programs 225600000.0000 2 17 AAR CORP
```

主要的公司标识符是 TICKER 和 CIK。此外，我们还有公司名称。TAG 和 PLABEL 用于表示数据项。在下面的代码中，`grep()` 函数被多次使用。

```r
>x2=x[,-c(2,3,5,8,9)]
>a=x2[grep("current",tolower(x2$PLABEL)),]
>b=a[grep("assets",tolower(a$PLABEL)),]
>d=b[grep("total",tolower(b$PLABEL)),]
> dim(x2)   # [1] 43467  5
> dim(a)     # [1]  4822  5
> dim(b)     # [1]  1790  5
> dim(d)     # [1]   868  5
```

前几行如下所示。

```r
> head(d)
  TICKER    PERIOD    PLABEL    VALUE    NAME
43  WDDD 20190930 Total Current Assets 1932708.0000    WORLDS INC
49  WDDD 20190930 Total Current Assets 3846120.0000    WORLDS INC
67  SWKS 20190930 Total current assets 2262200000.0000    SKYWORKS SOLUTIONS INC
83  SWKS 20190930 Total current assets 2234600000.0000    SKYWORKS SOLUTIONS INC
234  APOG 20190831 Total current assets 371898000.0000    APOGEE ENTERPRISES, INC.
244  APOG 20190831 Total current assets 391334000.0000    APOGEE ENTERPRISES, INC.
```

我们应用相同的方法来收集流动负债总额。之后，我们可以根据股票代码和期间计算流动比率。同样，我们生成了一个 pickle 数据集，如下所示。在 *第 23 章：项目 #2：SEC 财务报表数据集* 中，我们将解释如何生成此数据集。

```python
import re
import pandas as pd
path="http://datayyy.com/data_pickle/"
infile=path+"bs2019q4.pickle"
df=pd.read_pickle(infile)
del df['DDATE']
del df['LINE']
del df['REPORT']
del df['TAG']
```

前几行如下所示。

```python
df.head()
Out[201]:
  CIK    PERIOD    PLABEL
0  1750 20191130  Rotable assets and equipment on or available f...
1  1750 20191130  Total other assets
2  1750 20191130  Total other assets
3  1750 20191130  Rotable assets and equipment on or available f...
4  1750 20191130  Rotable assets supporting long-term programs

  VALUE    NAME
0  6910000000.0000  AAR CORP
1  54840000000.0000  AAR CORP
2  43190000000.0000  AAR CORP
3  6530000000.0000  AAR CORP
4  21600000000.0000  AAR CORP
```

新定义的函数 `grep()` 如下所示。

```python
def grep(word,df,loc='TAG'):
    import re
    import numpy as np
    import pandas as pd
    myTag=word.lower()
    d2=[]
    n=np.shape(df)[0]
    for i in range(0,n):
        a=re.findall(myTag,df[loc][i].lower())
        if len(a)>0:
            d=df.iloc[i,:]
            d2.append(d)
    d3=pd.DataFrame(d2)
    n2=np.shape(d3)[0]
    d3.index=range(0,n2)
    return(d3)
```

## 21.26 总结

在本章中，我们讨论了许多与字符串操作相关的概念和问题，例如如何用新子字符串替换旧子字符串、搜索固定子字符串、将数字转换为字符串以及反向转换。特别是，我们讨论了 `s.replace()`、`s.index()`、`s.rindex()`、`s.join()`、`s.split()` 和 `s.strip()`。此外，我们还介绍了正则表达式。

在下一章，*第 22 章：项目：类型 I 和 II*，我们将首先讨论启动一个好项目的过程。首先，假设我们对某个项目有一些好的想法。然后我们尝试以下来源获取程序或数据：1) 在 http://r-project.org 搜索相关的 R 包，2) 在 http://pypi.org 搜索相关的 Python 模块，3) 在 https://github.com 搜索 GitHub。至于第二部分（与第一部分无关），我们将讨论如何从各种来源下载许多数据集，例如 SEC（美国证券交易委员会）、人口普查局、French 教授的数据库和其他来源。

## 参考资料

- Python 正则表达式入门指南，https://www.makeuseof.com/regular-expressions-python/
- Re-正则表达式操作，https://docs.python.org/3/library/re.html
- Python RegEx，https://www.programiz.com/python-programming/regex#:~:text=Python%20has%20a%20module%20named%20re%20to%20work,a%20match%20object%20if%20the%20search%20is%20successful.

## 附录 A：要查看第 21 章的内容，我们输入 .c21

```r
> .c21
function(i){
" i  第 21 章：简单的字符串操作
-------------------------------------------
 1  赋值字符串变量
 2  拼接两个或多个字符串
 3  首字母大写或小写，swapcase()
 4  列出所有与字符串相关的内置函数
 5  string.replace()   这里的 string 是一个字符串变量
 6  查找与 s.replace() 相关的帮助
 7  string.index()  与 string.rindex()
 8  string.join()   与 string.split()
 9  string.strip() # 移除前导和尾随空格
10  将数字转换为字符串以及反向转换
11  Python re 模块
12  正则表达式
13  元字符和重复指示符
14  逻辑或与逻辑与
15  特殊字符（用于各种位置）
16  处理 ValueError
17  示例：从文本输入生成 ff3Monthly.pickle
18  示例：使用 SEC 财务报表数据集
19  视频
20  链接
21  R 与 Python 的比较

示例 #1:>.c21    # 查看上面的列表
示例 #2:>.c21(1) # 查看第 1 项的解释
```

## 练习

- 21.1 我们如何将字符串赋值给变量，例如 x？
- 21.2 在 Python 中，我们如何检查 x 是否是一个字符串？
- 21.3 我们如何将两个字符串组合在一起？
- 21.4 当使用 R 的 `paste()` 函数组合两个字符串时，默认分隔符是空格。Python 中也是如此吗？
- 21.5 我们如何找出所有与字符串操作相关的内置函数？它们有多少个？
- 21.6 “正则表达式”是什么意思？相关的 Python 模块是什么？
- 21.7 我们如何计算子字符串出现的次数？
- 21.8 哪个函数可以用来将字符串的首字母大写？
- 21.9 为什么以下代码不起作用？
      help("").replace
- 21.10 为什么以下结果会给我们一个错误信息？
      >>>int('2021.1')
      Traceback (most recent call last):
        File "<ipython-input-32-718122562092>", line 1, in <module>
          int('2021.1')
      ValueError: invalid literal for int() with base 10: '2021.1'
- 21.11 解释以下结果。
      >>>import re
      >>>re.sub("g", "%", "abcdefggggg")
      Out[36]: 'abcdef%%%%%'
      >>>re.sub("g?$", "%", "abcdefggggg")
      Out[34]: 'abcdefgggg%'
      >>>re.sub("^g?", "%", "abcdefggggg")
      Out[35]: '%abcdefggggg'
- 21.12 `np.shape()` 和 `len()` 函数有什么区别？
      import numpy as np
      x=["this is a try","That is an experiment","good try"]
- 21.13 给出几个必须移除给定字符串前导或尾随空格的例子。
- 21.14 假设我们有一组包含嵌入年份变量的字符串，例如 'year1940' 和 'year2020'。编写一个 Python 程序来检索这些整数。
- 21.15 对于字符串操作，我们可以在字符串开头放置 "\A" 或 ^ 来表示子字符串位于字符串的开头。这个说法正确吗？
- 21.16 对于字符串操作，"\z" 和 $ 可以互换吗？
- 21.17 当我们从 http://marketWatch.com 下载财务报表时，我们观察到以下值：32B 和 19.3M。我们如何将它们转换为数值，例如 32*10^9 和 19.3*10^6？编写一个 Python 程序来完成此操作。
- 21.18 我们如何找到给定的嵌入字符串相关函数的信息？
- 21.19 首先，下载名为 titanic.RData 的数据，然后将其导出为 CSV 文件。编写一个 Python 程序来检索它。生成 CLASS、AGE、GENDER 和 SURVIVED 的频率，并将数据集保存为 pickle 数据集。你可以使用以下代码来检索数据。
      > path="http://datayy.com/data_R/"
      >infile=paste0(path, "titanic.RData")
      >x=get(load(url(infile)))
      > head(x)
      CLASS AGE GENDER SURVIVED

## 21.19 编写一个Python程序，计算所有公司的以下比率。

- a) 资产负债率：总负债除以总资产
- b) 流动比率：流动资产除以流动负债
- c) 速动比率：流动资产（不包括存货）除以流动负债
- d) 现金比率：现金除以流动负债

```python
>>> import pandas as pd
>>> path = "http://datayyy.com/data_pickle/"
>>> infile = path + "bs2019q4.pickle"
>>> df = pd.read_pickle(infile)
```

前几行如下所示。

```python
>>> df.head()
Out[203]:
   CIK    DDATE    PERIOD  \
0 1750 20191130 20191130   
1 1750 20191130 20191130   
2 1750 20190531 20191130   
3 1750 20190531 20191130   
4 1750 20190531 20191130   

                       TAG  \
0  EquipmentOnOrAvailableForShortTermLease   
1 AssetsNoncurrentExcludingPropertyPlantAndEquip...   
2 AssetsNoncurrentExcludingPropertyPlantAndEquip...   
3  EquipmentOnOrAvailableForShortTermLease   
4  EquipmentOnLongTermLease   

                                              PLABEL        VALUE  \
0  Rotable assets and equipment on or available f...  69100000000.0000%   
1                          Total other assets  54840000000.0000%   
2                          Total other assets  43190000000.0000%   
3  Rotable assets and equipment on or available f...  65300000000.0000%   
4  Rotable assets supporting long-term programs  21600000000.0000%   

   REPORT  LINE        NAME  
0       2     8  AAR CORP   
1       2    19  AAR CORP   
2       2    19  AAR CORP   
3       2     8  AAR CORP   
4       2    17  AAR CORP
```

---------- R与Python的比较 ----------------

21.20 将字符串赋值给变量时，R和Python可以使用相同的方法，例如一对双引号或单引号。这个说法正确吗？

21.21 要连接两个字符串，R和Python中分别存在哪些函数？

21.22 要测量字符串的长度，R和Python中的函数分别是什么？

21.23 对于R，`sub()`和`gsub()`函数有什么区别？在Python中，与这两个函数等效的函数是什么？

21.24 在 https://matplotlib.org/2.0.2/examples/api/joinstyle.html 网站上，用R和Python编写两个程序，找出有多少个示例？注意，该网站链接是用于输入文本文件的。

## 第22章

## 项目：类型I和类型II

### 引言

要衡量学习者/学生的R和Python技能，做一个项目是个好主意。另一方面，在一个学期内同时学习R和Python的课程中，做一个复杂或深入的项目是不现实的。因此，我们设计了从易到难的三种类型的项目。在本章中，我们重点介绍前两种，相对而言较简单的项目。本章将涵盖以下主题：

- 为什么我们应该做一个项目来应用R/Python技能？
- 三种类型的项目
- 示例 #1：谷歌学术：Python scholarly模块
- 示例 #2：文本转语音
- 示例 #3：语音转文本
- 示例 #4：单句情感评分
- 示例 #5：每4秒截一次图
- 如何搜索好的R包和Python模块
- 如何搜索GitHub
- 示例 #6：文本转摩尔斯电码
- 示例 #7：合并两个PDF文件
- 示例 #8：PDF转文本
- 示例 #9：拼写检查器
- 示例 #10：Python moviepy模块
- 移动GIF文件（按国家/地区划分的人均GDP随时间变化）
- 将移动GIF文件转换为mp4文件
- 为视频（移动GIF）添加音乐
- 将带有你自己声音的视频转换为mp4文件（移动GIF）

### 22.1 为什么要做学期项目？

对于本书（课程）的读者/学生来说，完成至少一个好的学期项目是一个很好的实践。这个说法或建议背后有几个原因。首先，通过完成几个好的项目，商学院的学生可以通过将R和Python应用于金融、会计、营销和其他商业领域来增强他们的信心。其次，这对个人简历有好处。想象一下，在面试时，你可以谈论R和Python，以及你为某个特定项目做了什么。第三，通过完成几个项目，学习者将掌握整个流程，例如如何选择一个好的主题、从哪里下载数据、如何处理数据以及其他相关问题。这无疑将使他们未来的探索受益。第四，读者/学生将学会如何使他们的能力加倍或三倍，这将在下一节中解释。最后，读者和学生将来可以将代码应用于其他类似的主题。从本章开始，我们将在接下来的三章中分别讨论几个项目。

### 22.2 三种类型的项目

由于学生的时间有限，围绕一个好主题进行深入分析是非常困难的。因此，我们设计了三种类型的项目。

- 类型I：分析一个好的R包或Python模块
- 类型II：完成一个代码少于20行的展示项目
- 类型III：完成一个更全面的学期项目

在本章中，我们重点介绍前两种类型的项目，每种类型有5个示例。为了使我们的观点非常清晰，我们的示例相对简单直接。在本书的其余部分，我们将讨论类型III。下面，我们将展示大约24个简单的示例。

### 22.3 示例 #1：文本转语音

以下Python代码可以被视为一个将单词（句子）转换为MP3文件的简单程序。

```python
>>> from gtts import gTTS
>>> gTTS(text="Hi, I am John.", lang='en', slow=False).save("a.mp3")
```

在命令行中，`lang`代表语言，`'en'`代表英语，`slow`变量用于控制语音速度。上述代码中使用的声音是女声。在本章后面，我们将展示如何生成法语、西班牙语和中文的声音。上述程序只有两行代码。可以从下面的程序中看出。

```python
>>> from gtts import gTTS
>>> myText = "Hi, I am John."
>>> outfile = "a.mp3"
>>> x = gTTS(text=myText, lang='en', slow=False)
>>> x.save(outfile)
```

第二个程序的优点是，虽然行数更多，但更容易理解。如何将多行代码缩减为几行代码，这将展示学习者的技能。在本章后面，我们将展示如何简化或缩短一个较长的程序。下面是另一个示例。

```python
from gtts import gTTS
string = "Prof. Yan is teaching Programming for Data Analytics"
x = gTTS(text=string, lang='en', slow=False)
x.save("test.mp3")
```

此外，使用`os.system()`函数来启动相关软件也是一个好主意，如下所示。

```python
import os
os.system("test.mp3")
```

### 22.4 示例 #2：文本转语音

在上面的示例中，声音来自女性。此外，我们如何输入一段演讲而不仅仅是一个句子？在下面的示例中，我们假设一个名为`en.txt`的演讲稿位于当前工作目录下。示例文件可以从 http://datayyy.com/data_txt/en.txt 下载。

```python
from download import download
path = 'http://datayyy.com/data_txt/'
file = 'en.txt'
download(path + file, file)

def voice_output(ans):
    import pyttsx3
    import time
    eng = pyttsx3.init()
    eng.say(ans)
    eng.runAndWait()

data = open("en.txt", "r").read()
voice_output(data)
```

默认声音是男声。下一节提供了三种类型的声音。

### 22.5 三种不同的声音

下面，我们展示不同类型的声音。

```python
import pyttsx3
i = 2   # 0, 1 or 2
try:
    tts_engine = pyttsx3.init()
    voices = tts_engine.getProperty('voices')
    for voice in voices:
        print(voice.name)
    print(voices)
    tts_engine.setProperty('voice', voices[i].id)
    tts_engine.say('This is just a test.')
    tts_engine.runAndWait()
    input('Press enter to exit.')
except:
    print('error')
```

在上面的代码中，0代表David（男声，默认），1代表Zira（第一个女声），2代表HuiHui（第二个女声）。一些读者/学习者可能更喜欢下面这个较长的程序。

### 22.6 示例：Python scholarly模块

谷歌学术提供了一种简单的方法，可以广泛搜索各种学科和来源的学术文献：文章、论文、书籍、摘要和法院意见。此外，谷歌学术生成两个索引：h指数和i10指数，可用于衡量个别研究人员的影响力。

```python
from scholarly import scholarly
x = scholarly.search_author('Paul Yan, Geneseo')
scholarly.pprint(next(x))
```

相关输出如下所示。在接下来的几章中，我们将展示一个与谷歌学术指标和引用相关的更深入的研究主题。

```
b"{'affiliation': 'SUNY at Geneseo',\n 'citedby': 644,\n 'email_domain': 'geneseo.edu',\n 'filled': False,\n 'interests': ['Quantitative Finance', 'Data Analytics', 'Big Data in Finance'],\n 'name': 'Paul Yan',\n 'scholar_id': 'GREt-NOAAAj',\n 'source': 'SEARCH_AUTHOR_SNIPPETS',\n 'url_picture': 'https://scholar.google.com/citations?view_op=medium_photo&user=GREt-NOAAAj'}"
```

学生可以输入其导师的姓名和所属机构来查找其发表记录。这个包的一个缺点是如何导出信息。另一个问题是我们需要6个值，而不是一个。这6个值分别是：发表记录、h指数和i10指数（包括全部时间和2016年之后，即3*2=6）。在下一章中，我们将解释如何编写R和Python代码来下载数据。

## 22.7 示例：语音转文本

这与上一节“文本转语音”相反。首先，我们下载一段短语音。顺便说一下，mp3和wav的扩展名用于语音，mp4用于视频。

```
from_download_import_download
infile="http://datayyy.com/sound/sob1.wav"
outfile="sob1.way"
download(infile,outfile)
```

下载声音后，我们可以使用`os.system()`函数来收听。

```
import speech_recognition as sr
infile="sob1.wav"
r = sr.Recognizer()
with sr.AudioFile(infile) as source:
    audio_data = r.record(source)
    text = r.recognize_google(audio_data)
    print(text)
```

相应的文本输出如下所示。

> 欢迎来到纽约州立大学杰纳苏分校商学院，位于凯亚的南楼，我是大三经济学专业学生。让我们来看看我们的设施，从社会大厅中庭开始，这是一个学生学习和团队会面的好地方。就我个人而言，我喜欢这个地方是因为所有的自然光。继续前往南楼最新的设施之一，爱德华·佩蒂内拉培训室。这个最先进的设施是一个应用学习空间，通过创新技术为商科学生提供实时交易体验，包括多个彭博终端。学生使用培训室进行各种与金融和管理相关的项目，例如我们从大一开始就参与的学生管理投资基金和组织。

你可以将上述文本与语音进行比较。另一种方法是先录制自己的声音，然后应用上述程序。Audacity是最好的免费声音/语音/音乐录制和编辑软件之一。其链接在 https://www.audacityteam.org/download/。

## 22.8 示例：情感得分

所谓文本分析的一个应用是衡量情感。相关的Python模块称为textblob，如下所示。

```
from textblob import TextBlob
text ="this is a sad story"  # -0.5
x = TextBlob(str(text))
print(x.sentiment.polarity)
```

上述句子的得分是-0.5。另一方面，“I am very happy today”的得分是正1，即+1。这个程序可以作为更深入分析的起点（更多细节请参见下一章）。

## 22.9 每4秒截屏一次

假设我们有兴趣每n秒截取一次屏幕截图。对于这些情况，我们可以应用以下Python代码。一个例子是远程考试。讲师可以每60秒或其他时间间隔截取一次Zoom会议的屏幕截图。

```
import os,time,argparse,pyautogui
    # click the red icon to stop !!
skipSeconds=4. # change this value
try:
    while True:
        t = time.localtime()
        current_time=time.strftime("%H_%M_%S", t)
        file = "t"+current_time+".jpg"
        a= pyautogui.screenshot
        image =a(os.path.join(file))
        print(f"{file} saved successfully.\n")
        time.sleep(skipSeconds)
except KeyboardInterrupt:
    print("End of program by user interrupt")
```

要停止程序，请点击红色图标，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_636_0.png)

另一个问题是用户应该为保存的图像（即屏幕截图）选择一个合适的位置。

## 22.10 示例 #6：文本转摩尔斯电码

众所周知，SOS的摩尔斯电码是...---...，即三个短点声、三个长声再加上三个短声。这被称为摩尔斯电码。在接下来的几行中，我们知道字母S与三个点相关联，而O与三个连字符相关联。

```
symbols = {
    "a": ".-",      "b": "-...",   "c": "-.-.",
    "d": "-..",     "e": ".",      "f": "..-.",
    "g": "--.",     "h": "....",   "i": "..",
    "j": ".---",    "k": "-.-",    "l": ".-..",
    "m": "--",      "n": "-.",     "o": "---",
    "p": ".--.",    "q": "--.-",   "r": ".-.",
    "s": "...",     "t": "-",      "u": "..-",
    "v": "...-",    "w": ".--",    "x": "-..-",
    "y": "-.--",    "z": "--..",
}
#the user has to type a word
ask = input("type: ")
length = len(ask)
output = ""
for i in range(length):
    if ask[i] in symbols.keys():
        output = output + " " + symbols.get(ask[i])
#
print(output)
```

如果我们输入SAS，我们可以得到以下结果。

```
type: sos
--- ... ---
```

## 22.11：PDF转文本

有时，我们需要将PDF文件转换为文本文件。使用Python，我们有以下代码。

```
import os
import PyPDF2
infile="test.pdf"
outfile="t.txt"
pdfobj=open(infile, 'rb')
pdfread=PyPDF2.PdfFileReader(pdfobj)
x=pdfread.numPages
for i in range(x):
    pageObj=pdfread.getPage(i)
    with open(outfile,'a+') as f:
        f.write((pageObj.extractText()))
    print(pageObj.extractText()) # print text
pdfobj.close()
```

## 22.12 拼写检查

要检查拼写，我们有以下Python代码。

```
from textblob import TextBlob
t = 1
while t:
    a = input("Enter the word to be checked:- ")
    print("original text: "+str(a))# original
    b = TextBlob(a)  #correcting the text
    # prints the corrected spelling
    print("corrected text: "+str(b.correct()))
    t = int(input("Try Again? 1 : 0 "))
```

## 22.13 Python moviepy模块

这是另一个很棒的模块，因为我们可以生成自己的PDF文件、将PDF添加到电影脚本等。与上面讨论的其他Python模块相比，这个模块需要更多时间来安装，因为它涉及其他软件。通常，我们使用以下命令行来安装它。

```
>pip install moviepy
```

让我们运行以下简单程序。

```
from moviepy.editor import *
x="Python is awesome!"
c1="green"
c2="white"
a= TextClip   # short-name
text=a(txt=x,fontsize=60,color=c1,bg_color=c2)
text.save_frame("t.png")
```

运行上述程序时，很有可能会出现以下错误消息。

> MoviePy Error: creation of None failed because of the following error:
[WinError 2] The system cannot find the file specified.

此错误可能是由于您的计算机上未安装ImageMagick，或者（对于Windows用户）您未在conf.py文件中指定ImageMagick二进制文件的路径，或者您指定的路径不正确。

下表显示了修复上述错误的步骤。

表 22.1 修复错误消息的步骤

| 原因 | 解释 |
|---|---|
| 错误消息 | OSError: MoviePy Error: 如上所示 |
| 安装imageMagic | https://imagemagick.org/ |
| magic.exe的位置 | 示例：C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\magick.exe |
| config_defaults.py的位置 | 示例：C:\Users\pyan\Anaconda3\Lib\site-packages\moviepy c://Users/pauly/anaconda3/lib/site-packages/moviepy/config_defaults.py |
| 修改最后一行 | #IMAGEMAGICK_BINARY=os.getenv('IMAGEMAGICK_BINARY', 'auto-detect') IMAGEMAGICK_BINARY=r"C:\Program Files\ImageMagick-7.1.0-Q16\magick.exe" |

```
import imp
imp.find_module("moviepy")
'C:\Users\pyan\Anaconda3\lib\site-packages\moviepy'
```

或者等效地，我们可以使用以下位置：
C:/Users/pyan/Anaconda3/lib/site-packages/moviepy

找到一个名为config_defaults.py的文件。在我们的例子中，链接在
c://Users/pauly/anaconda3/lib/site-packages/moviepy/config_defaults.py

使用记事本打开此文件。然后注释掉最后一行并添加额外的行“C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\magick.exe”，如下所示。

```
FFMPEG_BINARY = os.getenv('FFMPEG_BINARY', 'ffmpeg-imageio')
#IMAGEMAGICK_BINARY = os.getenv('IMAGEMAGICK_BINARY', 'auto-detect')
IMAGEMAGICK_BINARY = r"C:\Program Files\ImageMagick-7.1.0-Q16-HDRI\magick.exe"
```

## 22.14 使用R生成动态GIF

本节是可选的。GIF代表“图形交换格式”。它是一种图像文件格式，通常用于各种网站上的图像。以下代码基于Bhalla (2020)的代码。由于程序相当长，此处未包含以节省空间。代码可在 http://datayyy.com/code_R/gdp.R.txt 下载。总的来说，该程序使用了以下7个R包。以下是创建动态GIF的几个步骤。

步骤1：通过运行以下两行安装7个R包。

```
a<-c('reshape2','dplyr','ggplot2','gganimate')
b<-c(a,'extrafont','grid','png')
install.packages(b)
```

步骤2：加载这些R包。

```
library(reshape2);library(dplyr)
library(ggplot2);library(gganimate);library(gifski)
library(extrafont);library(grid);library(png)
```

步骤3：发出以下一行R代码以激活名为movingGIF.txt的函数。

```
source("http://datayyy.com/code_R/movingGIF.txt")
```

当输入函数名.movingGIF时，您将看到相关的说明和示例，如下所示。

## 第22章

```r
> .movingGIF
function(data,dataSource,gifName,title,subTitle,duration=40){
"Objective : generate a moving GIF
Original code: Bhalla, Deepanshu, Create Animation In R:Learn By Examples,
https://www.listendata.com/2019/05/create-animation-in-r-learn-with.html
Step 0: Our program needs the following 7 R packages
library(reshape2) ; library(dplyr); library(ggplot2)
library(gganimate); library(extrafont); library(grid)
library(png)
# you can use the following 2 lines to install them
a<-c('reshape2','dplyr','ggplot2','gganimate','extrafont','grid','png')
install.packages(a)
```

```r
示例1：人均GDP，将以下代码行复制到你的R控制台
a<-'http://datayyy.com/data_R/GDPperCapita.RData'
b<-load(url(a))
b # .x 是数据的名称
dataSource<-'https://data.worldbank.org/indicator/NY.GDP.PCAP.CD'
title<-' 各国人均GDP [ Geneseo]'
subTitle<-'(单位：美元)'
gifName<-'GDPperCapita.gif'
.movingGIF(.x,dataSource,gifName,title,subTitle)
```

```r
示例 #2：GDP数据
GDPdata<-'http://datayyy.com/data_R/GDPbyCountry.RData'
a<-load(url(GDPdata))
a # .x 是数据的名称
dataSource<-'来源：国际货币基金组织世界经济展望数据库'
title<-' 各国GDP (PPP) [ Geneseo]'
subTitle<-'(单位：十亿国际元)'
gifName<-'gdp.gif'
.movingGIF(.x,dataSource,gifName,title,subTitle)
```

步骤4：将示例1的代码行复制并粘贴到你的R控制台。

```r
path<-'http://datayyy.com/data_R/'
GDPdata<-paste0(path, 'GDPbyCountry.RData')
x<-get(load(url(GDPdata)))
dataSource<-'来源：国际货币基金组织世界经济展望数据库'
title<-' 各国GDP (PPP) [ Geneseo]'
subTitle<-'(单位：十亿国际元)'
gifName<-'gdp.gif'
.movingGIF(x,dataSource,gifName,title,subTitle)
```

这应该需要不到5分钟。完成后，我们期望看到以下消息。

```
Frame 1000 (100%)
Finalizing encoding... done!
Your image is saved under:
c:/temp/GDPanimation.gif
```

如果你想使用自己的数据，最好先理解人均GDP数据和所使用的图片。该数据集与各国随时间变化的人均GDP有关。使用以下代码，我们可以检索数据。

项目：类型 I 和 II

```r
path<-"http://datayyy.com/data_R/"
infile<-paste0(path,"GDPperCapita.RData")
x<-get(load(url(infile)))
```

```r
> head(x,3)
  Country 1960 1961 1962 1963 1964 1965 1966 1967 1968 1969 1970 1971 1972 1973 1974 1975 1976
1  Aruba   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA
2  Afghanistan 60 60 58 79 82 101 138 161 129 129 157 160 135 143 174 187 197
3  Angola   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA
  1977 1978 1979 1980 1981 1982 1983 1984 1985 1986 1987 1988 1989 1990 1991 1992 1993 1994
1   NA   NA   NA   NA   NA   NA   NA   NA 6473 7886 9765 11392 12307 13496 14047 14937 16241
2  224  247  276  273  264   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA
3   NA   NA  712  642  610  632  750  685  756   NA   NA   NA   NA   891   921   866  1043   329
  1995 1996 1997 1998 1999 2000 2001 2002 2003 2004 2005 2006 2007 2008 2009 2010
1 16439 16986 17928 19078 19356 20621 20669 20437 20834 22570 23300 24045 25835 27085 24639 23513
2   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA   NA
3  397   523   514   424   388   557   527   872   983  1256  1902  2600  3122  4081  3123  3588
  2011 2012 2013 2014 2015 2016 2017 2018 2019 2020
1 24986 24714 26189 26648 27981 28281 29008   NA   NA   NA
2  591   642   637   614   576   509   520   494   507   NA
3 4615   5100  5255  5408  4167  3506  4096  3290  2791   NA
```

该数据集的结构并不复杂。第一列是国家名称。每个国家有一行数据，包含从1960年到2019年的人均GDP。2020年没有数据。另一方面，动态GIF中使用的图片可以从 http://datayyy.com/data_images/look.PNG 下载，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_641_0.png)

最终结果可以从 http://datayyy.com/videos/gdpPerCapita.gif 下载。动态GIF的快照如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_641_1.png)

第二个示例基于各国的GDP。感兴趣的读者可以查看示例2。基于此函数，我们设计了一些章末问题。关键是如何生成你自己的数据集。

## 22.15 将动态GIF转换为视频

本节是可选的。动态GIF无法直接导入下一节讨论的视频编辑器。因此，我们必须将其转换为mp4视频。简单的方法是使用屏幕录制软件进行录制。Screencast-O-Matic就是这样的软件，有付费和免费版本。可以从 https://screencast-o-matic.com/ 下载。作为输入的动态GIF（在上一节生成）可以从 http://datayyy.com/videos/gdpPerCapita.gif 下载，最终的mp4文件（即使用Screencast-O-Matic屏幕录制软件的输出）可以从 http://datayyy.com/videos/gdpPerCapitaNoSound.mp4 下载。

## 22.16 为动态GIF添加音乐

本节是可选的。为了趣味，我们可以为动态GIF添加音乐。为此，我们需要一个视频编辑器。我们可以下载一个名为shotcut的软件编辑器，地址是 http://shotcut.com。下面，我们使用以下两个文件。

- 1) 一个动态GIF，地址是 http://datayyy.com/images/GDPanimation.mp4
- 2) 音乐，地址是 https://pixabay.com/music/modern-classical-5the-escape-2315/

假设这两个文件保存在 c://temp 下。以下是操作步骤。

- 步骤1：启动shotcut。
- 步骤2：生成一个新文件 [项目名称]，然后点击‘开始’。
- 步骤3：点击菜单栏上的“播放列表”，将2个文件拖到此面板。
- 步骤4：点击GIF文件将其上传到主播放窗口。
- 步骤5：你可以无声播放它。
- 步骤6：将其拖到时间线。
- 步骤7：点击左侧的“主轨道”并添加一个“音频轨道”。
- 步骤8：将音乐文件拖到主播放窗口。
- 步骤9：将其拖到你新添加的“音频轨道”。
- 步骤10：现在使用Ctrl-C剪切和Del键删除来剪辑你的音频以匹配视频。
- 步骤11：点击“文件”，“导出视频...”，“YouTube”，“导出文件”，然后输入一个名称。

感兴趣的读者可以从 http://datayyy.com/videos/gdpPerCapita.mp4 下载最终成品。

## 22.17 添加你自己的声音

本节是可选的。为了趣味，你可以为动态GIF文件添加你自己的声音。本节与上一节的唯一区别是你使用自己的声音文件代替音乐文件。因此，我们将重点放在生成你自己的声音上。首先，从 https://www.audacityteam.org/download/ 下载Audacity软件。以下是简单的步骤。

- 步骤1：启动Audacity。
- 步骤2：运行你的动态GIF并点击红色按钮开始录音。
- 步骤3：要停止，点击停止按钮。
- 步骤4：点击“文件”，然后给文件命名保存。
- 步骤5：点击“文件”，“导出”，然后选择“导出为WAV”。

这个扩展名为.wav的文件就是我们将用于代替上一节中音乐的文件。再次说明，本节是可选的，仅供娱乐。

## 22.18 搜索好的R包

选择一个主题后，搜索现有的R包和Python模块以找到相关的是个好主意。这样做有几个原因。下面，我们以R为例。首先，通常可能已经有一些针对我们主题的现有R包。因此，如果已经有一些好的程序，从头开始我们的项目就是浪费时间。其次，各种R包中包含的他人的程序可能比我们的程序更好。当我们是初学者时尤其如此。最后，新用户可以从他人的程序中学到很多。下面介绍了三种寻找潜在有用R包的方法。

方法I：在任务视图中搜索（此主题在*第12章，R包简介*中讨论）。访问 http://r-project.org，点击左侧的“CRAN”，选择一个靠近你的镜像（位置），然后点击左侧的“任务视图”。截至2021年5月28日，有22个任务视图可用。为节省篇幅，我们不再进一步解释。

方法II：从列表中，使用关键词搜索潜在的R包。访问 http://r-project.org/，点击“CRAN”在左侧，选择一个靠近你的镜像（位置），然后在左侧选择“Packages”，接着从两个列表中选择一个。按下 Ctrl-F，然后输入你选择的关键词。

方法三：使用我们的 `.searchRpackages()` 函数。假设我们对“文本分析”感兴趣，如下所示。

```
> .searchRpackages("text analysis")
DATE PACKAGE TITLE
1 2021-03-08 LSA Model for Semisupervised Text Analysis Based on Word Embeddings
2 2021-02-05 textools Functions for Text Cleansing and Text Analysis
3 2021-02-02 koRpus Text Analysis with Emphasis on POS Tagging, Readability, and Lexical Diversity
4 2021-01-28 quanteda Text Analysis in R
5 2020-11-26 MediaNews Media Name Extraction for Text Analysis
6 2020-09-20 sylly Hyphenation and Syllable Counting for Text Analysis
7 2019-09-16 fedregs Text Analysis of the US Code of Federal Regulations
8 2019-06-28 PersianStemmer Persian Stemmer for Text Analysis
9 2019-06-28 textmineR Topic Modeling and Text Analysis
10 2018-02-11 textir Inverse Regression for Text Analysis
11 2017-10-24 lexiconPT Lexicons for Portuguese Text Analysis
12 2017-02-07 arabicStemR Arabic Stemmer for Text Analysis
>
```

相关的 R 数据集可以通过以下代码访问。

```
> path<-"http://datayyy.com/data_R/"
> infile<-paste0(path,"Rpackages.RData")
> x<-get(load(url(infile)))
> head(x)
DATE PACKAGE TITLE
1 2021-03-12 ER Effect + Residual Modelling
2 2021-03-12 MABOUST Multi-Armed Bayesian Ordinal Utility-Based Sequential Trial
3 2021-03-12 treasuryYR Generate Treasury Total Returns from Yield Data
4 2021-03-11 episensr Interface to 'episensr' for Sensitivity Analysis of Epidemiological Results
5 2021-03-11 bayeslincom Linear Combinations of Bayesian Posterior Samples
6 2021-03-11 castor Efficient Phylogenetics on Large Trees
>
```

从上面的输出中，我们知道该数据集的更新日期是 2021 年 3 月 12 日。截至当天，总共有 17,295 个 R 包可用。一个章末问题要求读者/学生更新这个 R 数据集。

## 22.19 搜索 Python 模块

选择一个主题后，通过 https://pypi.org 网站搜索有用的 Python 模块也是一个好主意。Pypi 代表 Python 包索引。

![](img/0652452c78b72830466692f6bfd32d0d_645_0.png)

根据上图，截至 2022 年 6 月 13 日，共有 381,464 个项目可用。例如，如果我们对文本分析感兴趣，可以在上面的搜索框中输入短语/关键词。搜索结果的顶部部分如下所示。

```
10,000+ projects for "text analysis"          Order by
                                                Relevance
stacked text_analysis 0.1                       Mar 23, 2017
post text analyzer

text-analysis-helpers 0.3.0                    Sep 27, 2020
Collection of classes and functions for text analysis

liwc-text-analysis 1.0.2                       Sep 3, 2019
A python package for the Linguistic Inquiry and Word Count (LIWC) dictionary.
```

我们可以按“相关性”、“最后更新日期”或“趋势”对输出进行排序，如上图右上角所示。在下一章中，我们将展示如何使用此网站查找与 SEC 文件相关的有用 Python 模块。

## 22.20 搜索 GitHub

GitHub 是研究人员和专业人士发布和分享其代码和项目的绝佳平台。其相关网站位于 http://github.com。该网站称“*数百万的开发者和公司在 GitHub 上构建、发布和维护他们的软件——这是世界上最大、最先进的开发平台*”。例如，让我们使用短语“Python Project”，如下所示。

```
233,632 repository results

Python-World/python-mini-projects Public archive
A collection of simple python mini projects to enhance your python skills

python opensource tools projects learn-to-code stuff automate miniprojects
10.7k  Python  MIT license  Updated 19 days ago
```

点击最受欢迎的链接后，我们可以下载包含超过 136 个迷你项目的 zip 文件。本章中展示的许多示例都来自这些 zip 文件。为了帮助读者，特别是初学者，我们选择了不太复杂的项目。此外，我们尽力简化这些项目。

## 22.21 总结

在本章中，我们首先讨论了如何利用我们在过去 21 章中已经学到的关于 R 和 Python 的知识。为了说明我们的观点，使用了几个例子，例如如何在 20 分钟内“学习”Excel VBA 和 Excel 宏。然后，我们解释了几种根据选定主题搜索有用的 R 包和 Python 模块的方法。对于潜在有用的项目和模块，读者/学生可以在 http://pypi.com 搜索。GitHub 是我们查找有用的共享代码和项目的另一个绝佳平台。此外，我们展示了如何转储 SEC 季度索引文件、SEC SF1 文件和其他相对较大的数据集。之后，我们解释了如何设计个性化的考试，以降低远程参加考试或测验时作弊的风险。

在下一章，*第 23 章：项目：SEC 文件和财务报表数据集*，我们将解释处理 SEC 财务数据集并生成相关 RData 和 Pickle 数据集的 R 和 Python 程序。我们将展示如何解析几种类型的文件，例如解析 SEC 索引文本文件、10-K、10-Q、13-f 等。对于 SEC 财务报表数据集中的每个 zip 文件，都有 4 个数据集。我们将展示如何首先合并它们，然后生成与资产负债表和损益表相关的几个 R 和 Pickle 数据集。

## 参考文献

- Audacity（语音编辑软件），https://www.audacityteam.org/download/
- Bhat, Natesh M, 2021, pyttsx3 文档，https://pyttsx3.readthedocs.io/en/latest/pdf/
- Pawar, Saurav, 2021, 使用 Python 构建你自己的 AI 语音助手指南！！，https://medium.com/analytics-vidhya/a-guide-to-your-own-a-i-voice-assistant-using-python-17f79c94704
- pyttsx3 2.90，https://pypi.org/project/pyttsx3/
- pyttsx3 - 跨平台文本转语音，https://pyttsx3.readthedocs.io/en/latest/
- Python 包索引，https://pypi.org
- R 包的 R 数据集，http://datayyy.com/data_R/Rpackages.RData
- R 包的 R 主页，https://r-project.org

## 附录 A：要查看第 22 章的内容，我们输入 .c22

```
> .c22
function(i){
" i  第 22 章：项目 (I)
- -----------------------------------------------
1  三种类型的“项目”
2  额外学分
3  前两种类型的网站和工具
4  搜索有用的 Python 模块：方法 I、II 和 III
5  搜索 GitHub 并将 Jupyter Notebook 转换为 Python 程序
6  类型 I：示例 #1：R 包：scholar [Google Scholar]
7  类型 I：示例 #2：词云
8  类型 II：示例 #1：文本转语音
9  类型 II：示例 #2（合并两个 pdf 文件）
10 类型 II：示例 #3（文本转语音）
11 类型 II：示例 #4（blob 语言）
12
- -----------------------------------------------
13 你可以选择的 R 包列表
14 你可以选择的 Python 包列表
15 金融主题列表
16 会计主题列表
17 文本分析主题列表
18 其他主题列表
19 视频
20 链接

示例 #1:>.c22    # 查看上面的列表
示例 #2:>.c22(1) # 查看第 1 个解释
```

## 练习

- 22.1 你如何选择一个好的学期项目？
- 22.2 在学期项目的情况下，支持材料的潜在来源可能是什么？
- 22.3 什么是任务视图？它与 R 还是 Python 相关？
- 22.4 目前，有多少个任务视图可用？
- 22.5 所谓的“复制粘贴”策略是什么？
- 22.6 我们从哪里搜索有用的 R 包？
- 22.7 展示一两种搜索所有可用 R 包的简单方法。
- 22.8 搜索 Python 模块/项目的网页是什么？
- 22.9 是否有搜索所有可用 Python 模块的快捷方式？
- 22.10 GitHub 的用途是什么？
- 22.11 安装与特定任务视图相关的所有 R 包的代码是什么？你可以以计量经济学任务视图为例。
- 22.12 目前有多少个 R 包可用？
- 22.13 我们如何搜索有用的 Python 模块？

## 第22章

22.14 安装任务视图中包含的所有包需要哪三行命令？

22.15 更新名为Rpackages.RData的R数据集。

```
>path<-"http://datayy.com/data_R/"
>infile<-paste0(path,"Rpackages.RData")
>x<-get(load(url(infile)))
>head(x)
>tail(x)
```

以下是显示的前几条和后几条观测值。

```
> head(x)
  DATE       PACKAGE TITLE
1 2021-03-12 ER      Effect + Residual Modelling
2 2021-03-12 MABOUST Multi-Armed Bayesian Ordinal Utility-Based Sequential Testing
3 2021-03-12 treasuryTR Generate Treasury Total Returns from Yield Data
4 2021-03-11 apisensr Interface to 'episensor' for Sensitivity Analysis of Epidemiological Results
5 2021-03-11 bayeslincom Linear Combinations of Bayesian Posterior Samples
6 2021-03-11 castor   Efficient Phylogenetics on Large Trees
```

```
> tail(x)
  DATE       PACKAGE TITLE
17290 2008-06-23 SASPECT Significant AnalySiS of Peptide CounTs
17291 2008-06-23 poliq Poisson lognormal and bivariate Poisson lognormal distributions
17292 2007-10-14 fuzzyreg Exact calculation of fuzzy decision rules for multiple testing
17293 2006-05-24 allelic A fast, unbiased and exact allelic exact test
17294 2006-03-30 BayesValidate BayesValidate Package
17295 2006-03-15 coxrobust Robust Estimation in Cox Model
```

22.16 使用按国家划分的人口数据生成一个动态GIF。

22.17 我们知道，从`.movingGIF`函数的示例#2中，我们可以基于人均GDP数据生成一个动态GIF。请生成这样一个数据集。

22.18 使用Challoner (2009)的《改变世界的1001项发明》生成一个动态GIF。

22.19 使用按国家划分的诺贝尔奖获得者数量生成一个动态GIF。

## 第23章

## 项目：SEC文件

### 简介

SEC代表美国证券交易委员会。根据法律规定，美国所有上市公司必须定期（如季度和年度财务报表）以及必要时不定期（如内部人士买卖自家公司股票时的Form 4）向SEC提交各种类型的财务报表。根据1934年《证券交易法》第12条注册的任何一类股权证券的每位董事、高级管理人员或持有超过10%的股东，必须向SEC提交关于该证券的所有权声明。为了使监管更加有效和高效，SEC从1993年起将所有备案文件公开。

这个公开可访问的平台称为EDGAR（电子数据收集、分析和检索）平台。在该平台上，用户可以下载从1993年第一季度至今的SEC索引文件、10-K、10-Q、13-F和其他表格。对于商学院的教授和学生来说，这确实是一个真正的金矿。我们确实认为所有商学院，尤其是美国的商学院，都应该充分挖掘这个金矿。在本章中，我们将涵盖以下主题：

- CIK（中央索引密钥）和股票代码链接
- 通过`read.fwf()`和`pandas.read_fwf()`解析SEC季度文本文件
- R edgar包简介
- 10-K（年度）、10-Q（季度）和8-K备案文件
- 通过R/Python解析SEC财务报表数据集

### 23.1 简要说明

SEC文件是商业教育非常重要的数据来源；在美国尤其如此。相关平台称为EDGAR（电子数据收集、分析和检索）。在前几章中，我们讨论了如何下载SEC索引文件（包括zip和文本格式）以及SEC财务报表数据集。在本章中，我们将进一步解析这些下载的文件，例如SEC季度索引文件、10-K、10-Q、13-F，并合并这些SEC财务报表数据集。此外，我们将展示如何生成带有`.RData`扩展名的各种R数据集和带有`.pickle`扩展名的Python数据集。完成一两个相关的SEC文件主题将使读者/学生受益匪浅。这也可以作为一个很好的指标，表明他们已经掌握了这两种出色的编程语言，即R和Python。

### 23.2 CIK-股票代码链接（I）

CIK代表中央索引密钥，SEC用它作为公司ID。在https://www.sec.gov/edgar/searchedgar/cik.htm，用户可以手动查找给定公司名称的CIK，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_650_0.png)

例如，输入“international business”后，读者会发现国际商业机器公司的CIK是51143。

![](img/0652452c78b72830466692f6bfd32d0d_650_1.png)

### 23.3 CIK-股票代码链接（II）

为了更容易获取给定股票代码的CIK，我们创建了两个函数：R的`.getCIK()`和Python的`getCIK()`。为了使它们略有不同，R的`getCIK()`前面有一个点。R函数基于http://datayy.com/data_R/cikTicker.RData处的关联R数据集。`.getCIK()` R函数如下所示。

```
.getCIK<-function(ticker){
    path1<-"http://datayyy.com/data_R/"
    infile<-paste0(path1,"cikTicker.RData")
    .cikTicker<-get(load(url(infile)))
    ticker<-toupper(ticker)
    a<-grep(ticker,.cikTicker$TICKER)
    n<-length(a)
    if(n==1){   # when having a single match
        cik<-.cikTicker[a,]
    }else{      # when having multiple matches
        b<-.cikTicker[a,]
        cik<-b[nchar(ticker)==nchar(b$TICKER),]
    }
    rownames(cik)<-NULL
    return(cik)
}
```

以下是两个示例。

```
> .getCIK("ibm")
  TICKER   CIK
1    IBM 51143
> .getCIK("wmt")
  TICKER   CIK
1    WMT 104169
```

在http://datayyy.com/data_pickle/cikTick.pickle，我们可以下载一个Python数据集。因此，我们可以使用以下Python程序来搜索给定股票代码对应的CIK。

```
def getCIK(ticker):
    import pandas as pd
    tt="http://datayyy.com/data_pickle/"
    df=pd.read_pickle(tt+"cikTicker.pickle")
    try:
        cik=int(df.loc[ticker.lower(), 1])
        return(cik)
    except:
        return(-1)
```

以下是几个示例。

```
getCIK("wmt")   # Out[67]: 104169
getCIK("ibm")   # Out[68]: 51143
getCIK("msft")  # Out[69]: 789019
```

原始数据集来自https://github.com/punitarani/getCIK（参见章末问题之一）。

### 23.4 CIK-股票代码链接（III）

在上一节中，我们展示了如何手动查找给定股票代码的CIK。以下Python程序使用https://www.sec.gov/include/ticker.txt处的txt文件，参见下面文件的顶部部分。

```
aapl    320193
msft    789019
googl   1652044
amzn    1018724
tsla    1318605
```

我们可以使用以下Python程序在文件中搜索给定的股票代码。

```
def getCIK2(ticker):
    import pandas as pd
    path="https://www.sec.gov/include/"
    infile=path+"ticker.txt"
    a=pd.read_table
    names=['ticker','CIK']
    df=a(infile,sep="\t",header=None,names=names)
    b=pd.DataFrame
    t2=b([ticker.lower()],columns=['ticker'])
    final=t2.merge(df)
    return(final)
```

顺便说一下，getCIK2()函数包含在danl100 Python模块中，如下所示。

```
>>>import danl100 as da
>>>da.getCIK2("aapl")
  ticker     CIK
0   aapl  320193
```

### 23.5 查看company.idx

从前几章我们知道company.idx是一个文本文件。众所周知，R的`readLines()`函数可用于查看其前几行。

```
> path<-"http://datayyy.com/sec/y2021/QTR1/"
> file<-'company.idx'
> inFile<-paste0(path,file)
> x<-readLines(inFile,n=25)
```

输出内容如下所示。

```
> x
 [1] "Description:          Master Index of EDGAR Dissemination Feed by Company Name"
 [2] "Last Data Received:    March 31, 2021"
 [3] "Comments:              http://www.sec.gov/"
 [4] "Anonymous FTP:         http://ftp.sec.gov/edgar/"
 [5] "*"
 [6] "*"
 [7] "*"
 [8] "*"
 [9] "Company Name          Form Type  CIK      Date Filed  File Name"
    --------------------------------------------------------------------------------
[10] "*"
[11] "01 Advisors 02, L.P.  D          1841862  2021-02-12  edgar/data/1841862/0001841862-21-000001.txt"
[12] "01 Carbon Capture, LP D          1844686  2021-02-08  edgar/data/1844686/0001844686-21-000001.txt"
[13] "01 Partners, LP       D          1844686  2021-02-08  edgar/data/1844686/0001844686-21-000001.txt"
[14] "01 Partners, LP       10-Q       1844686  2021-02-05  edgar/data/1844686/0001844686-21-000001.txt"
[15] "* 800 FLOWERS COM INC  4          1084689  2021-01-05  edgar/data/1084689/0001084689-21-000003.txt"
[16] "* 800 FLOWERS COM INC  4          1084689  2021-01-05  edgar/data/1084689/0001084689-21-000003.txt"
[17] "* 800 FLOWERS COM INC  4          1084689  2021-02-01  edgar/data/1084689/0001084689-21-001670.txt"
[18] "* 800 FLOWERS COM INC  4          1084689  2021-02-01  edgar/data/1084689/0001084689-21-001670.txt"
[19] "* 800 FLOWERS COM INC  4          1084689  2021-02-04  edgar/data/1084689/0001084689-21-001592.txt"
[20] "* 800 FLOWERS COM INC  4          1084689  2021-02-05  edgar/data/1084689/0001084689-21-002123.txt"
[21] "* 800 FLOWERS COM INC  4          1084689  2021-02-12  edgar/data/1084689/0001084689-21-002689.txt"
[22] "* 800 FLOWERS COM INC  4          1084689  2021-03-01  edgar/data/1084689/0001084689-21-004489.txt"
[23] "* 800 FLOWERS COM INC  4          1084689  2021-03-03  edgar/data/1084689/0001084689-21-004786.txt"
[24] "* 800 FLOWERS COM INC  4          1084689  2021-03-29  edgar/data/1084689/0001084689-21-007379.txt"
[25] "* 800 FLOWERS COM INC  4          1084689  2021-03-29  edgar/data/1084689/0001084689-21-007379.txt"
```

上述输出显示了5列，即5个变量。要使用R的`read.fwf()`和Python的`pandas.read_fwf()`函数，我们需要知道这些变量的分隔点。为了标记行中的位置，我们创建了一个名为`.ruler()`的函数。由于实际数据从第11行开始，我们标记第9到12行的位置。相关输出如下所示。

```
> .ruler(x[9:12])
[1] "---5----10----15----20----25----30----35----40----45----50----55----60----65----70----75----80----85----90----95----100---05----10----15----20----25----30----35----40----45----50"
[2] "Company Name          Form Type  CIK      Date Filed  File Name"
[3] "--------------------------------------------------------------------------------"
[4] "01 Advisors 02, L.P.  D          1841862  2021-02-12  edgar/data/1841862/0001841862-21-000001.txt"
[5] "01 Carbon Capture, LP D          1844686  2021-02-08  edgar/data/1844686/0001844686-21-000001.txt"
[6] "---5----10----15----20----25----30----35----40----45----50----55----60----65----70----75----80----85----90----95----100---05----10----15----20----25----30----35----40----45----50"
```

此结果可在接下来的两节中用于解析上述名为company.idx的文本文件。通过以下代码，读者可以访问`.ruler()`函数。

```
source("http://datayyy.com/code_R/ruler.txt")
```

### 23.6 使用read.fwf()解析company.idx

本节假设读者已阅读上一节。在以下程序中，我们使用R的`read.fwf()`函数解析2021年第一季度的company.idx。

```
path<-"http://datayyy.com/sec/y2021/QTR1/"
file<-"company.idx"
infile<-paste0(path,file)
x<-readLines(infile)
```

x2<-gsub("#","!",x)    # 少量#号会导致问题
write.table(x2,file="t.txt",quote=F,row.names=F)
mywidths<-c(62, 9, 10, 15, 45)
x3<-read.fwf('t.txt',mywidths,skip=11)# 跳过标题行
names<-c("NAME","FORM","CIK","DATEFILED","LOCATION")
colnames(x3)<-names
a<-gsub(".*/","",x3$LOCATION)  # 移除 edgar/data/
b<-gsub(".txt","",a)           # 移除 .txt
name<-gsub("!","#",x3$NAME)    # 将#号还原
.x<-data.frame(name,x3[,2:4],b)
colnames(.x)<-colnames(x3)
save(.x,file="index2021Q1.RData")

在上述代码中，`mywidths<-c(62, 9, 10, 15, 45)` 是一个非常重要的部分。我们可以使用 `.ruler()` 函数（在上一节中解释过）通过试错法来获取这组值。

```
> head(.x)
                NAME FORM      CIK  DATEFILED              LOCATION
1 O1 Advisors 02, L.P.    D 1841862 2021-02-12 0001841862-21-000001
2 O1 Carbon Capture, LP    D 1844686 2021-02-08 0001844686-21-000001
3 QX Fund I, a series of Kings County Ventures, LP    D 1843213 2021-01-29 0001843213-21-000002
4 1 800 FLOWERS COM INC  10-Q 1084869 2021-02-05 0001437749-21-002077
5 1 800 FLOWERS COM INC    4 1084869 2021-01-05 0001437749-21-000093
6 1 800 FLOWERS COM INC    4 1084869 2021-01-19 0001437749-21-000830
>
```

至于命令 `x2<-gsub("#","!",x)`，其中 `#` 被替换为 `!`。原因是 `read.fwf()` 函数会将 `#` 之后的所有内容视为注释。因此，一行的长度将小于 97，即 `mywidths` 前 4 个变量长度之和加 1。我们设计了一个章末问题来探讨这个数值 97 背后的原因。

```
path<-"http://datayyy.com/sec/y/"
mywidths<-c(62, 9, 10, 15, 45)
file="/company.idx"
name<-c("NAME", "FORM", "CIK", "DATEFILED", "LOCATION")
for(y in 2020:2021){
    for(q in 1:4){
        infile<-paste0(path,y,"/QTR",q,file)
        outfile<-paste0('index',y,'Q',q,'.RData')
        x<-readLines(infile)
        x2<-gsub("#","!",x)
        a<-write.table
        a=(x2,file="t.txt",quote=F,row.names=F)
        x3<-read.fwf('t.txt',mywidths,skip=11)
        colnames(x3)<-names
        a<-gsub(".*/","",x3$LOCATION)
        b<-gsub(".txt","",a)
        name<-gsub("!","#",x3$NAME)
        .x<-data.frame(name,x3[,2:4],b)
        colnames(.x)<-colnames(x3)
        save(.x,file=outfile)
    }
}
```

## 23.7 通过 `pd.read_fwf()` 解析 company.idx

本节与上一节几乎相同，但我们使用 Python 而不是 R。以 2021 年第一季度为例。在下面的程序中，导入了三个 Python 模块：`re`、`np` 和 `pandas`。

```
import re
import numpy as np
import pandas as pd
path="http://datayyy.com/sec/y2021/QTR1/"
mywidths=[62, 9, 10, 15, 45]
infile=path+"company.idx"
ns=['COMPANY','FORM','CIK','DATE_FILED','LOC']
df=pd.read_fwf(infile,widths=mywidths)
#pd.set_option('display.max_columns',None)
df.columns=ns
#
df2=df.drop([0,1,2,3,4,5,6,7,8],axis=0)
n=np.shape(df2)[0]
df2.index=list(range(n))
loc=[]
for i in range(0,n):
    # print(i)
    a=df2.LOC[i]
    b=re.sub(".*/","",a)    # 移除 edgar/data/
    loc.append(re.sub(".txt","",b))#移除 .txt
#
df2.LOC=loc
df2.to_pickle("index2021q1.pickle")
```

最终数据集的顶部和底部部分如下所示。

```
df2.head()
Out[84]:
   COMPANY FORM      CIK  DATE_FILED          LOC
0  1 800 FLOWERS COM INC  4  1084869  2021-01-05  0001437749-21-000093
1  1 800 FLOWERS COM INC  4  1084869  2021-01-19  0001437749-21-000830
2  1 800 FLOWERS COM INC  4  1084869  2021-02-01  0001437749-21-001670
3  1 800 FLOWERS COM INC  4  1084869  2021-02-04  0001437749-21-001967
4  1 800 FLOWERS COM INC  4  1084869  2021-02-04  0001437749-21-001992
```

```
df2.tail()
Out[85]:
       COMPANY FORM ...  DATE_FILED          LOC
262132  Pertz Douglas A  4  ...  2021-03-02  0001209191-21-016527
262133  Peruvemba Sriram Krishnamurthy  4  ...  2021-02-26  0001104659-21-000293
262134  Pervalle Global Macro Fund, LP  D  ...  2021-01-29  0001833028-21-000001
262135  Pesgens Suzanna  4  ...  2021-02-25  0001321646-21-000025
262136  Pesgens Suzanna  4  ...  2021-03-03  0001321646-21-000065.t

[5 rows x 5 columns]
```

## 23.8 通过 edgar 获取 SEC 季度索引文件

获取 SEC 季度索引文件 `company.idx` 的一个简便方法是通过 R 的 `edgar` 包。首先，让我们获取一年的数据。

```
> library(edgar)
> useragent="Paul Yan paulyxy@gmail.com"
> getMasterIndex(2010,useragent)
Downloading Master Indexes from SEC server for 2010
...
Master Index for quarter 1
Master Index for quarter 2
Master Index for quarter 3
Master Index for quarter 4
```

在当前工作目录下，上述程序将生成一个名为 "Master Indices" 的子目录，其中包含以下五个文件。

## 23.9 示例：流动比率估算

基于 `bs2019q1.RData` 数据集，我们可以计算所有公司的流动比率，其中 `bs` 代表资产负债表。流动比率定义如下：

> 流动比率 = 流动资产 / 流动负债 (1)

流动资产包括现金及现金等价物、存货和应收账款，而流动负债包括应付账款和短期债务。

```
>path<-'http://datayyy.com/data_R/'
>infile<-paste0(path,'bs2019q1.RData')
>x<-get(load(url(infile)))
>head(x)
```

前几行如下所示。

```
> head(x)
  TICKER CIK DDATE PERIOD TAG
1 AIR 1750 20190228 20190228 AssetsCurrent
2 AIR 1750 20190228 20190228 EquipmentOnOrAvailableForShortTermUse
3 AIR 1750 20180531 20190228 ContractWithCustomerAssetNetCurrent
4 AIR 1750 20180531 20190228 CashAndCashEquivalentsAtCarryingValue
5 AIR 1750 20190228 20190228 AssetsOfDisposalGroupIncludingDiscontinuedOperation
6 AIR 1750 20190228 20190228 AssetsNoncurrentExcludingPropertyPlantAndEquipment
  PLABEL VALUE REPORT LINE NAME
1 Total current assets 993400000.0000 2 11 AAR CORP
2 Rotable assets and equipment on or available for short-term use 87200000.0000 2 8 AAR CORP
3 Contract assets 49600000.0000 2 2 AAR CORP
4 Cash and cash equivalents 311000000.0000 2 3 AAR CORP
5 Assets of discontinued operations 28200000.0000 2 9 AAR CORP
6 Total other assets 418700000.0000 2 18 AAR CORP
```

使用以下代码，我们可以计算数据集中所有公司的流动比率。

```
path<-'http://datayyy.com/data_R/'
infile<-paste0(path,'bs2019q1.RData')
x<-get(load(url(infile)))
CA<-'assets current'
CL<-'liabilities current'
data_CL<-.matchTag(CL,x,2)
data_CA<-.matchTag(CA,x,2)
final<-merge(data_CA,data_CL)
ratio<- final$ASSETSCURRENT/final$LIABILITIESCURRENT
final2<-data.frame(final,ratio)
```

```
> head(final2)
  TICKER NAME DDATE PERIOD ASSETSCURRENT LIABILITIESCURRENT ratio
1 ABG ABG ASBURY AUTOMOTIVE GROUP INC 20171231 20181231 125562 87739 1.4310854
2 ABG ABG ASBURY AUTOMOTIVE GROUP INC 20181231 20181231 157598 125712 1.2536432
3 ACLS AXCELIS TECHNOLOGIES INC 20171231 20181231 298617 452743 0.6595729
4 ACLS AXCELIS TECHNOLOGIES INC 20181231 20181231 326619 465654 0.7014199
5 ACM AECOM 20180930 20181231 433377 406408 1.0673049
6 ACM AECOM 20181231 20181231 436408 403356 1.0819425
> tail(final2)
  TICKER NAME DDATE PERIOD ASSETSCURRENT LIABILITIESCURRENT ratio
772 XTEX ENLINK MIDSTREAM PARTNERS, LP 20171231 20181231 456015 84918 5.3700629
773 XTEX ENLINK MIDSTREAM PARTNERS, LP 20181231 20181231 83759 122164 0.6856275
774 YRCW YRC WORLDWIDE INC. 20171231 20181231 430146 384117 1.1198307
775 YRCW YRC WORLDWIDE INC. 20181231 20181231 444202 399674 1.1114108
776 ZIMCF ZIM CORP 20180331 20181231 429161 472807 0.9076875
777 ZIMCF ZIM CORP 20181231 20181231 419627 107124 3.9172081
```

基于 R 数据集，总共有 777 个流动比率，如下所示。

```
>dim(final2)
[1] 777 6
```

## 23.10 财务报表数据 #1：下载

使用以下代码，我们下载与 2009 年及以后的 SEC 财务报表数据集相关的所有 zip 文件。

```
setwd("c://temp")
p1<-"https://www.sec.gov/files/dera/data/"
p2<-"financial-statement-data-sets/"
for(y in 2009:2020){
    for(q in 1:4){
        inF<-paste0(p1,p2,y,"q",q,".zip")
        outF<-paste0("index",y,"Q",q,".zip")
        a=download.file
        a(inF,outF,mode ="wb",method = "libcurl")
    }
}
```

如果上述代码有任何问题，你可以尝试以下代码。此程序依赖于我们的备份计划（位置）。

```
setwd("c://temp")
path<-"http://datayyy.com/sec/y"
a=download.file
for(y in 2009:2010){
    for(q in 1:4){
        inF<-paste0(path,y,"/finS",y,"Q",q,".zip")
        outF<-paste0("finS",y,"Q",q,".zip")
        a(inF,outF,mode ="wb",method = "libcurl")
    }
}
```

我们可以使用 `dir()` 函数来显示结果。

```
> dir(pattern="finS.*.zip")
[1] "finS2009Q1.zip" "finS2009Q2.zip" "finS2009Q3.zip"
[4] "finS2009Q4.zip" "finS2010Q1.zip" "finS2010Q2.zip"
[7] "finS2010Q3.zip" "finS2010Q4.zip"
>
```

## 23.11 生成 bs2021q1.Rdata

`BS` 代表资产负债表。因此，`bs2021q1.RData` 是 2021 年第一季度的资产负债表。

```
#--------------------------------------------------
```

在以下代码中，我们假设存在一个名为 `fins2021q1.zip` 的压缩文件。

```r
# 步骤 0：下载 fins2021q1.zip
#--------------------------------------------------
path<-"http://datayyy.com/sec/y2021/"
infile<-paste0(path,"fins2021q1.zip")
outfile<-"fins2021q1.zip"
download.file(infile,outfile)
```

```r
#--------------------------------------------------
# 步骤 1：解压 fins2021q1.zip 文件
#--------------------------------------------------
library(zip)
zipFile<-"fins2021q1.zip"
unzip(zipFile,file=c("num.txt","pre.txt"))
outRData<-paste0("bs2021q1.RData")
```

```r
#--------------------------------------------------
# 步骤 2：处理 num.txt
#--------------------------------------------------
num<-read.table("num.txt",sep="\t",header=T)
num2<-data.frame(num$adsh,num$tag,num$ddate,num$value)
colnames(num2)<-c("adsh","tag","ddate","value")
```

```r
#--------------------------------------------------
# 步骤 3：处理 pre.txt（列报文件）
#--------------------------------------------------
pre<-read.delim("pre.txt")
pre2<-pre[order(pre$adsh),]
```

```r
#--------------------------------------------------
# 步骤 4：仅获取资产负债表（BS）
#--------------------------------------------------
bs<-pre2[pre2$stmt=="BS",]
bs2<-data.frame(bs$adsh,bs$tag,bs$plabel)
colnames(bs2)<-c("adsh","tag","plabel")
```

```r
#--------------------------------------------------
# 步骤 5：按 'adsh' 和 'tag' 合并并保存
#--------------------------------------------------
.x<-merge(num2,bs2,by=c("adsh","tag"))
save(.x,file=outRData)
```

以下是数据的前几行和后几行。

```r
> head(x)

adsh tag ddate value plabel

1 000002178-21-000034 AccountsPayableCurrent 20191231 147851000.0 Accounts payable

2 000002178-21-000034 AccountsPayableCurrent 20201231 155912000.0 Accounts payable

3 000002178-21-000034 CommonStockParValuePerShare 20191231 0.1 Common stock - par value (in dollars per share)

4 000002178-21-000034 CommonStockParValuePerShare 20201231 0.1 Common stock - par value (in dollars per share)

5 000002178-21-000034 CommonStockSharesAuthorized 20191231 7500000.0 Common stock - shares authorized (in shares)

6 000002178-21-000034 CommonStockSharesAuthorized 20201231 7500000.0 Common stock - shares authorized (in shares)

> tail(x)

adsh tag ddate value plabel

124412 0001838862-21-000009 TreasuryStockShares 20200430 35731376 Treasury stock, shares (in shares)

124413 0001838862-21-000009 TreasuryStockShares 20200731 35732946 Treasury stock, shares (in shares)

124414 0001838862-21-000009 TreasuryStockShares 20201031 35732946 Treasury stock, shares (in shares)

124415 0001838862-21-000009 TreasuryStockValue 20200131 498042000 Less treasury shares, at cost, of 35,225,825, 35,732,666 and 35,731,376

124616 0001838862-21-000009 TreasuryStockValue 20200430 498017000 Less treasury shares, at cost, of 35,225,825, 35,732,666 and 35,731,376

124617 0001838862-21-000009 TreasuryStockValue 20201031 497051000 Less treasury shares, at cost, of 35,225,825, 35,732,666 and 35,731,376
```

## 23.12 Python 的 zipfile 模块

与 R 类似，我们需要在 Python 中使用一个模块来解压我们的 zip 数据集。假设在 `c://temp/` 目录下有一个名为 `fins2019q1.zip` 的压缩文件。使用以下代码，我们可以提取 `num.txt` 和 `pre.txt`。

```python
from zipfile import ZipFile
myZip=ZipFile('c://temp/fins2019q1.zip', 'r')
myZip.extract("num.txt")
myZip.extract("pre.txt")
```

要删除这两个文件，我们可以使用 `os.remove()` 或 `os.unlink()` 函数，如下所示。

```python
import os
os.remove("num.txt")
os.unlink("pre.txt")
```

## 23.13 生成 bs2021q1.pickle

从上一节生成的 `fins2021q1.zip` 中，我们得到两个文件：`num.txt` 和 `pre.txt`。假设这两个文件都位于当前工作目录下。以下 Python 程序生成 `bs2021q1.pickle` 文件，其中 `bs` 代表资产负债表（Balance Sheet）。

```python
import pandas as pd
num=pd.read_table('num.txt') # 数据集 1
drop1=['version','coreg','qtrs','uom','footnote']
num2=num.drop(drop1,axis=1) # axis=1 表示按列操作
pre=pd.read_table('pre.txt') # 数据集 2
pre2=pre[pre.stmt=="BS"] # 选择资产负债表
drop2=['report','line','stmt','inpth','rfile','version','negating']
pre3=pre2.drop(drop2,axis=1)
```

```python
two=['adsh', 'tag']
df=pd.merge(num2,pre3,left_on=two, right_on=two)
df.to_pickle('bs2021q1.pickle')
```

以下是前 3 条和后 2 条观测数据。

```python
df.head(3)
Out[95]:
          adsh       tag \n0  0000034088-21-000012  AccountsPayableAndAccruedLiabilitiesCurrent
1  0000034088-21-000012  AccountsPayableAndAccruedLiabilitiesCurrent
2  0000356037-21-000004  AccountsPayableAndAccruedLiabilitiesCurrent

       ddate       value      plabel
0  20201231  3.522100e+10  Accounts payable and accrued liabilities
1  20191231  4.183100e+10  Accounts payable and accrued liabilities
2  20201231  8.868000e+06  Accounts payable and accrued expenses
```

```python
df.tail(2)
Out[96]:
          adsh       tag \n491842  0001411059-21-000008  TenantOriginationAndAbsorptionCostsGross
491843  0001411059-21-000008  TotalRealEstate

       ddate       value      plabel
491842  20191231  28025000.0  Tenant origination and absorption costs
491843  20191231  866731000.0  Total real estate, net
```

显然，我们可以修改上述程序以处理其他报表，例如利润表。`stmt` 变量的唯一值如下所示。

```python
>>>pd.unique(pre.stmt)
array(['CI', 'CP', 'UN', 'IS', 'BS', 'EQ', 'CF'],
dtype=object)
```

## 23.14 生成 is2021q1.rdata 和 is2021q1.pickle

IS 代表利润表（Income Statement）。本节是前两节的简单变体。第一部分是 R 程序。

```r
library(zip)
y<-2021
q<-1
zipFile<-paste0("fins",y,"q",q,".zip")
unzip(zipFile,file=c("num.txt","pre.txt"))
outRData<-paste0("is",y,"q",q,".RData")
num<-read.table("num.txt",sep="\t",header=T)
num2<-data.frame(num$adsh,num$tag,num$ddate,num$value)
colnames(num2)<-c("adsh","tag","ddate","value")
pre<-read.delim("pre.txt")
```

```r
pre2<-pre[order(pre$adsh),]
bs<-pre2[pre2$stmt=="IS",]
bs2<-data.frame(bs$adsh,bs$tag,bs$plabel)
colnames(bs2)<-c("adsh","tag","plabel")
.x<-merge(num2,bs2,by=c("adsh","tag"))
save(.x,file=outRData)
```

以下是前 3 条和后 3 条观测数据。

```r
> head(.x,3)
  adsh                tag      ddate value plabel
1 000002178-21-000034 OperatingIncomeLoss 20181231 1408000 Operating (losses) earnings
2 000002178-21-000034 OperatingIncomeLoss 20191231 7800000 Operating (losses) earnings
3 000002178-21-000034 OperatingIncomeLoss 20201231 -5747000 Operating (losses) earnings
> tail(.x,3)
  adsh                tag      ddate value plabel
110184 0001838862-21-00009 SellingGeneralAndAdministrativeExpense 2020131 209288000 Selling, general and administrative
110185 0001838862-21-00009 SellingGeneralAndAdministrativeExpense 20210131 191488000 Selling, general and administrative
110186 0001838862-21-00009 SellingGeneralAndAdministrativeExpense 20210131 461368000 Selling, general and administrative
>
```

下一部分是相关的 Python 程序。

```python
import pandas as pd
num=pd.read_table('c://temp/tt/num.txt')
drop1=['version','coreg','qtrs','uom','footnote']
num2=num.drop(drop1,axis=1)
#
pre=pd.read_table('c://temp/tt/pre.txt')
pre2=pre[pre.stmt=="IS"]
drop2=['report','line','stmt','inpth','rfile','version','negating']
pre3=pre2.drop(drop2,axis=1)
final=pd.merge(num2,pre3,left_on=['adsh','tag'],right_on=['adsh','tag'])
final.to_pickle('c://temp/tt/is2021q1.pickle')
pd.set_option('display.max_columns',None)
print(final.head(3))
print(final.tail(3))
```

以下是前 3 行和后 3 行数据。

项目：SEC 文件

633

```python
final.head(3)
Out[92]:
      adsh          tag      ddate      value  \n0  0001762359-21-000018  AssetImpairmentCharges  20201231  188023000.0   
1  0001762359-21-000018  AssetImpairmentCharges  20191231  134630000.0   
2  0001762359-21-000018  AssetImpairmentCharges  20181231       0.0   

   plabel
0  Loss on impairments
1  Loss on impairments
2  Loss on impairments

final.tail(3)
Out[93]:
      adsh          tag      ddate      value  \n476248  0001411059-21-000008  GainLossOnSaleOfRealEstate  20201231  19350000.0   
476249  0001411059-21-000008  GainLossOnSaleOfRealEstate  20191231  307520000.0   
476250  0001411059-21-000008  GainLossOnSaleOfRealEstate  20181231  248840000.0   

   value      plabel
476248  19350000.0  Gain on sales of real estate, net
476249  307520000.0  Gain on sales of real estate, net
476250  248840000.0  Gain on sales of real estate, net
```

## 23.15 10-K 和 10-Q

10-K 用于年度财务报表，而 10-Q 用于季度财务报表。使用 R 的 `edgar` 包，我们可以下载 10-K、10-Q 和其他表格。

```r
library(edgar)
myCIK= c(1000180, 38079)
types=c('10-K','10-Q')
myQs<-c(1,2,3)
year=2006
a<-getFilings
x<-a(myCIK,types,year,myQs,downl.permit ="n")
```

你可能会收到以下消息。
请提供有效的用户代理。
访问 https://www.sec.gov/os/accessing-edgar-data 获取更多信息>

以下是使用“用户代理”的一个示例。

```r
library("edgar")
useragent = "Paul Yan paulyxy@gmail.com"
q=c(1,2,3,4)
f='933691'
a=getFilingInfo
x=a(f,2021,quarter=q,form.type='ALL',useragent)
```

## 第23章

```r
> dim(x)
[1] 924 6
> head(x,2)
  cik company.name form.type date.filed quarter filing.year
1 933691 JNL SERIES TRUST 24F-2NT 2021-03-26 1 2021
2 933691 JNL SERIES TRUST 40-17G 2021-02-03 1 2021
> tail(x,2)
  cik company.name form.type date.filed quarter filing.year
923 933691 JNL SERIES TRUST NPORT-P 2021-11-24 4 2021
924 933691 JNL SERIES TRUST RW 2021-12-16 4 2021
>
```

我们可以相应地修改代码，如下所示。

```r
library(edgar)
useragent = "Paul Yan paulyxy@gmail.com"
cik= c(1000180, 38079)
types=c('10-K','10-Q')
myQs<-c(1,2,3)
y=2006
a<-getFilings
x<-a(cik,types,y,myQs,downl.permit="n",useragent)
> head(x)
  cik company.name form.type date.filed quarter filing.year accession.number status
1 1000180 SANDISK CORP 10-K 2006-03-15 1 2006 0000891618-06-000116 Download success
2 1000180 SANDISK CORP 10-Q 2006-05-08 2 2006 0000891618-06-000190 Download success
3 1000180 SANDISK CORP 10-Q 2006-08-10 3 2006 0000950134-06-015727 Download success
4 38079 FOREST OIL CORP 10-K 2006-03-16 1 2006 0001047469-06-003499 Download success
5 38079 FOREST OIL CORP 10-Q 2006-05-10 2 2006 0001104659-06-033149 Download success
6 38079 FOREST OIL CORP 10-Q 2006-08-09 3 2006 0001104659-06-053129 Download success
>
```

## 23.16 8-K 文件

根据法律规定，除了提交年度报告（10-K）和季度报告（10-Q）外，上市公司还必须就某些重大变更（公司事件）进行更及时的报告。这被称为8-K；换句话说，这是公司必须向美国证券交易委员会（SEC）提交的“当前报告”，用于宣布股东应知晓的重大事件，详情请参阅 https://www.sec.gov/fast-answers/answersform8khtm.html。例如，如果我们对一家名为Forest Oil Corp（CIK为38079）的公司在2005年提交的所有事件感兴趣，我们可以使用以下代码。

```r
library(edgar)
useragent = "Paul Yan paulyxy@gmail.com"
y=2005
c=38079
x<-get8KItems(cik.no=c,filing.year=y,useragent)
```

```r
> head(x,3)
  cik company.name form.type date.filed
1 38079 FOREST OIL CORP 8-K 2005-01-04
2 38079 FOREST OIL CORP 8-K 2005-01-04
3 38079 FOREST OIL CORP 8-K 2005-02-17

1 Entry into a Material Definitive Agreement
2 Departure of Directors or Principal Officers; Election of Directors; Appointment of Principal Officers
3 Results of Operations and Financial Condition

> tail(x,3)
  cik company.name form.type date.filed event.info
38 38079 FOREST OIL CORP 8-K 2005-11-10 Financial Statements and Exhibits
39 38079 FOREST OIL CORP 8-K 2005-12-22 Regulation FD Disclosure
40 38079 FOREST OIL CORP 8-K 2005-12-27 Entry into a Material Definitive Agreement
```

对于多家公司和多年份的情况，我们有以下代码。

```r
library(edgar)
ciks<- c(1000180,38079)
years<-2005:2006
x<- get8kItems(cik.no =ciks, filing.year=years)
```

## 23.17 Python pysec 模块

首先，让我们通过命令行安装该包。

```
pip install -U sec-edgar-downloader
pip install python-sec
```

要使用Python模块，我们有以下代码。

```python
from edgar.client import EdgarClient
print(dir(edgarclient))
['__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__',
 '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__',
 '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__',
 '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__',
 '__str__', '__subclasshook__', '__weakref__', 'archives', 'companies',
 'current_events', 'datasets', 'filings', 'issuers', 'mutual_funds',
 'ownership_filings', 'series', 'submissions', 'variable_insurance_products',
 'xbrl']
```

## 23.18 13-F（金融机构持仓）

根据1934年《证券交易法》，机构投资管理人在其业务过程中使用美国邮政（或其他用于州际商务的工具），并且对超过1亿美元的第13(f)条证券行使投资自由裁量权的，必须提交13F表格以报告其证券持仓。据此，我们生成了一个名为f13_2019q1.RData的R数据集。

```r
>path<-'http://datayyy.com/data_R/'
>infile<-paste0(path,'f13_2020q1.RData')
>outfile<-'f13_2020q1.RData'
>download.file(infile,outfile)
#
```

```r
> x<-get(load(outfile))
```

```r
> head(x)
FIN COMPANY FORM_TYPE DATE_FILED NAME_OF_ISSUER TITLE_OF_CLASS CUSIP VALUE SSH PRN AMT
1 CITY HOLDING CO 13F-HR 2020-01-10 ACCENTURE PLC IRELAND SHS CLASS A COMMON STOCK G1151C101 819 3890
2 CITY HOLDING CO 13F-HR 2020-01-10 EATON CORP PLC SHS FOREIGN EQUITIES 268183103 33 350
3 CITY HOLDING CO 13F-HR 2020-01-10 JANUS HENDERSON GROUP PLC ORD SHS COMMON STOCK G447742114 98 98
4 CITY HOLDING CO 13F-HR 2020-01-10 INGERSOLL-RAND PLC SHS COMMON STOCK G47791101 2901 21825
5 CITY HOLDING CO 13F-HR 2020-01-10 LINDE PLC COM FOREIGN EQUITIES 549431103 68 319
6 CITY HOLDING CO 13F-HR 2020-01-10 MEDTRONIC PLC SHS COMMON STOCK G5960L103 3611 31828
SSH PRN AMT_TYPE VOTING_AUTHORITY_SOLE VOTING_AUTHORITY_SHARED VOTING_AUTHORITY_NONE CIK FID
1 SH 3890 0 0 726854 0000726854-20-000005
2 SH 350 0 0 726854 0000726854-20-000005
3 SH 98 0 0 726854 0000726854-20-000005
4 SH 21694 0 131 726854 0000726854-20-000005
5 SH 319 0 0 726854 0000726854-20-000005
6 SH 31688 100 40 726854 0000726854-20-000005
```

第一个变量FIN_COMPANY是提交13F表格的金融机构。最后一个变量FID是这些文件的位置，如下所示。

```r
> path<-"https://www.sec.gov/Archives/edgar/data/"
> cik<-x$CIK[1]
> loc<-x$FID[1]
> infile2<-paste0(path,cik,"/",loc,".txt")
> infile2
"https://www.sec.gov/Archives/edgar/data/726854/0000726854-20-000005.txt"
```

将上述行复制并粘贴到网络浏览器后，将出现以下信息（显示顶部部分）。

```
<SEC-DOCUMENT>0000726854-20-000005.txt : 20200110
<SEC-HEADER>0000726854-20-000005.hdr.sgml : 20200110
<ACCEPTANCE-DATETIME>20200110150513
ACCESSION NUMBER: 0000726854-20-000005
CONFORMED SUBMISSION TYPE: 13F-HR
PUBLIC DOCUMENT COUNT: 2
CONFORMED PERIOD OF REPORT: 20191231
FILED AS OF DATE: 20200110
DATE AS OF CHANGE: 20200110
EFFECTIVENESS DATE: 20200110
FILER:
COMPANY DATA:
COMPANY CONFORMED NAME: CITY HOLDING CO
CENTRAL INDEX KEY: 0000726854
STANDARD INDUSTRIAL CLASSIFICATION: NATIONAL COMMERCIAL BANKS [6021]
IRS NUMBER: 550619957
STATE OF INCORPORATION: WV
FISCAL YEAR END: 1231
FILING VALUES:
FORM TYPE: 13F-HR
SEC ACT: 1934 Act
SEC FILE NUMBER: 028-15676
FILM NUMBER: 20520806
```

对于这些R和Python数据集，有两个章末问题。

## 23.19 高盛的持仓

假设我们对高盛在2020年第一季度的持仓感兴趣。基于名为f13_2020q1.RData的R数据集，我们搜索包含“GOLDMAN”的FIN_COMPANY。

```r
path<-'http://datayyy.com/data_R/'
infile<-paste0(path,'f13_2020q1.RData')
x<-get(load(url(infile)))
#head(x)
temp1<-data.frame(x$FIN_COMPANY,x$DATE_FILED)
temp2<-data.frame(x$NAME_OF_ISSUER,x$CUSIP,x$VALUE)
x2<-data.frame(temp1,temp2)
colnames(x2)<-gsub("x.","",colnames(x2))
a<-x2[grep("GOLDMAN",x2$FIN_COMPANY),]
rownames(a)<-NULL
> head(a)
```

| FIN_COMPANY | DATE_FILED | NAME_OF_ISSUER | CUSIP | VALUE |
|---|---|---|---|---|
| 1 GOLDMAN SACHS GROUP INC | 2020-02-14 | 10X GENOMICS INC | 88025U109 | 7576 |
| 2 GOLDMAN SACHS GROUP INC | 2020-02-14 | 1ST SOURCE CORP | 336901103 | 1302 |
| 3 GOLDMAN SACHS GROUP INC | 2020-02-14 | 1ST SOURCE CORP | 336901103 | 11915 |
| 4 GOLDMAN SACHS GROUP INC | 2020-02-14 | 21VIANET GROUP INC | 90138A103 | 1977 |
| 5 GOLDMAN SACHS GROUP INC | 2020-02-14 | 22ND CENTY GROUP INC | 90137F103 | 82 |
| 6 GOLDMAN SACHS GROUP INC | 2020-02-14 | 2U INC | 90214J101 | 9489 |

为确保数据集a仅包含一家投资银行，即高盛，我们有以下代码。

```r
> unique(a$FIN_COMPANY)
[1] "GOLDMAN SACHS GROUP INC"
```

类似地，unique()函数可用于根据唯一的CUSIP查找持股情况。

```r
> length(unique(a$CUSIP))
[1] 4270
```

## 23.20 R edgarwebR 包

另一个有用的R包叫做edgarwebR。下面是一个示例。

```r
>library(edgarwebR)
>x<-cik_search("goldman sachs")
```

dim(x)
[1] 100 3
> head(x)
cik company_href company_name
1 0000042352 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=42352 GOLDMAN SACHS & CO /BD
2 0000734700 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=734700 GOLDMAN SACHS & CO /PA
3 0000734700 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=734700 GOLDMAN SACHS & CO /PA
4 0001098457 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1098457 GOLDMAN SACHS & CO BANK
5 0000769993 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=769993 GOLDMAN SACHS & CO BY AL
6 0001031766 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1031766 GOLDMAN SACHS & CO OHG

在运行此软件包中包含的不同函数时，你可能会遇到以下错误消息。

```
No encoding supplied: defaulting to UTF-8.
Error in check_result(res) :
  EDGAR request blocked from Undeclared Automated Tool.
Please visit https://www.sec.gov/developer for best practices.
See https://mwaldstein.github.io/edgarWebR/index.html#ethical-use--fair-access
for your responsibilities
Consider also setting the environment variable 'EDGARWEBR_USER_AGENT'
```

另一个有用的函数是 `company.details()`，它将提供公司的详细信息，例如公司名称、CIK、财年结束月份、申报日期、表格类型、邮政编码、邮寄地址、申报URL等，如下所示。

```
library(edgarWebR)
.key<-'xxxxxxxxxxxx'
census_api_key(.key,install=TRUE)
ticker<-'aapl'
myDate<-'20220614'
a<- company_details
x<-a(ticker,before=myDate,count=2000)
x2<-data.frame(x)
dim(x2) # [1] 100 30
```

前几行如下所示。

```
> head(x2,3)
FIN_COMPANY FORM_TYPE DATE_FILED NAME_OF_ISSUER TITLE_OF_CLASS
1 CITY HOLDING CO 13F-HR 2020-01-10 ACCENTURE PLC IRELAND SHS CLASS A COMMON STOCK
2 CITY HOLDING CO 13F-HR 2020-01-10 EATON CORP PLC SHS FOREIGN EQUITIES
3 CITY HOLDING CO 13F-HR 2020-01-10 JANUS HENDERSON GROUP PLC ORD SHS COMMON STOCK
CUSIP VALUE SSH_PRN_AMT SSH_PRN_AMT_TYPE VOTING_AUTHORITY_SOLE VOTING_AUTHORITY_SHARED
1 G1151C101 819 3890 SH 3890 0
2 G29183103 33 350 SH 350 0
3 G4474Y214 2 98 SH 98 0
VOTING_AUTHORITY_NONE SILON FID
1 0 726854 0000726854-20-000005
2 0 726854 0000726854-20-000005
3 0 726854 0000726854-20-000005
```

## 23.21 最新申报：current_events

`edgarwebR` 软件包中包含的 `current_events()` 函数基于当前或最新的申报文件。它有两个输入变量：`day`（距今多少天）和 `form`（你感兴趣的SEC申报表格，例如10-K）。在下面的代码中，第一个输入变量为零表示今天。例如，'2' 返回2个工作日之前的表格。

```
>library(edgarWebR)
>x<-current_events(0, "10-K")
>dim(x)  # [1] 4 6
>x
  type     href cik
1 10-K https://www.sec.gov/Archives/edgar/data/1568385/0001493152-22-016601-index.html 1568385
2 10-K https://www.sec.gov/Archives/edgar/data/1857910/0001599916-22-000152-index.html 1857910
3 10-K https://www.sec.gov/Archives/edgar/data/1771951/0001410578-22-001868-index.html 1771951
4 10-K/A https://www.sec.gov/Archives/edgar/data/1829322/0001213900-22-032302-index.html 1829322
  company_href company_name filing_date
1 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1568385 Bright Mountain Media, Inc. 2022-06-13
2 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1857910 Dr. Foods, Inc. 2022-06-13
3 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1771951 Dynamic Shares Trust 2022-06-13
4 https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1829322 Sizzle Acquisition Corp. 2022-06-13
```

从上图可以看出，最后一个变量 `filing_date` 是 6/13/2022，与我们执行上述代码的日期相同。将第一个输入变量设为5，我们得到以下结果。

```
>y<-current_events(5, "10-Q")
>dim(y)
[1] 16  6
```

## 23.22 总结

在本章中，我们讨论了为什么探索SEC申报文件对商学院学生很重要，尤其是对美国的学生。然后，我们解释了如何使用R的 `read.fwf()` 和Python的 `pandas.read_fwf()` 函数来解析 `company.idx`，这是一个用于SEC季度索引文件的文本文件。此外，我们展示了如何使用R和Python从SEC财务报表数据集中下载和合并数据集。最后但同样重要的是，我们解释了如何为特定季度的所有公司（数百家）计算流动比率。

在下一章，*第24章：项目：人口普查数据*，我们首先解释为什么解析人口普查数据是学习R和Python的一个好练习。2010年人口普查是大量信息的绝佳数据来源。对于正在学习R和Python的学生来说，这确实是一个很好的项目主题。此外，在学习了下一章之后，读者/学生将在2020年人口普查数据可用时做好准备，因为我们可以将所学知识应用于这些新数据集。

## 参考文献

- 13f数据集, https://sites.google.com/view/sec-form-13f-data-sets/
- 13f解析, 2017, https://github.com/tzw5099/13f-crawler
- 人口普查网站, https://www.census.gov/
- cikTicker.pickle, http://datayyy.com/data_pickle/cikTicker.pickle
- EDGAR R软件包, 2020, https://cran.r-project.org/web//packages/edgar/edgar.pdf
- edgarWebR网站, https://mwaldstein.github.io/edgarWebR/index.html#ethical-use--fair-access
- MDA（管理层讨论与分析）, https://github.com/rflugum/10K-MDA-Section
- Michael, CIK ticker Python代码, https://gist.github.com/dougvk/8499335
- Morris, Micah, 2017, https://gist.github.com/dougvk/8499335
- Python模块, pyedgar, https://pypi.org/project/pyedgar/
- Python zipfile模块文档, https://docs.python.org/3/library/zipfile.html
- .ruler()函数, source("http://datayyy.com/code_R/ruler.txt")
- SEC, 表格8-K, https://www.sec.gov/fast-answers/answersform8khtm.html
- SEC, 关于表格13F的常见问题, https://www.sec.gov/divisions/investment/13faq.htm
- SEC网站隐私和安全政策, https://www.sec.gov/privacy.htm#security
- 圣母大学, 会计与金融软件库, https://sraf.nd.edu/textual-analysis/resources/

## 附录A：要查看第23章的内容，我们输入 .c23

```
> .c23
function(i){
* i 第23章：项目：SEC申报文件
- ----------------------------------------
1 Ticker-CIK链接 tickerCIK.RData
2 生成上述数据集的R程序
3 library(edgar) 相关函数
4 library(edgar, 8-1)
5 转储SEC财务报表，与 .c22(10) 相同
6 SEC财务报表的自述文件：finsreadme.pdf
7 bs2019q1.RData
8 下载 finS2021q1.zip
9 双重循环下载所有fins zip文件
10 生成 is2020q1.RData
11 生成 is2020q1.RData
12 生成 bs2020q1.pickle, is2020q1.pickle
13 使用 read.fwf()/pandas.read_fwf() 函数解析 company.idx
14 10K-MDA-Section
15 cik 转换为 data.frame（效果不佳）
16 Python模块：pysec
17 getCIKs() Python函数（来自 Morris (2017)）
18 f13_2020q1.RData, f13_2020q1.pickle
19 视频
20 链接
21 GPA计算器（R或Python）

示例 #1:>.c23    # 查看上述列表
示例 #2:>.c23(1) # 查看第1项说明
```

## 练习

- 23.1 SEC代表什么？
- 23.2 MDA是什么意思（就财务报表而言）？
- 23.3 CIK代表什么？
- 23.4 我们可以从哪里手动搜索给定公司名称的CIK？
- 23.5 ‘EDGAR’代表什么，它是如何工作的？
- 23.6 IBM、WMT、AAPL和MOSFT的CIK是什么？
- 23.7 我们可以从EDGAR平台下载SEC数据的最早年份是哪一年？
- 23.8 我们如何使用R的edgar软件包？我们如何找到该软件包中包含的所有嵌入函数？
- 23.9 我们如何使用R edgar软件包中的getFilings()函数？
- 23.10 对于SEC财务报表数据集，起始年份是什么时候？
- 23.11 2020年第一季度SEC季度索引文件的前几行如下所示。

```
> dir("Master Indexes/",pattern="2020")
[1] "2020master.Rda" "2020QTR1master.gz"
[3] "2020QTR2master.gz" "2020QTR3master.gz"
[5] "2020QTR4master.gz"
```

你可以使用以下两行代码下载R数据集。

```
library(edgar)
me<-'your name and email here'
getMasterIndex(2020,useragent=me)
```

该数据集有三个冗余数据项：1) 'edgar/data/'，2) 所有观测值末尾的.txt，3) CIK出现两次。编写一个R程序来移除这三个冗余部分。节省的空间（大小）百分比是多少？

- 23.12 为什么2009年第一季度的zip文件是空的？（通过 https://www.sec.gov/dera/data/financial-statement-data-sets.html）
- 23.13 在本章中，我们展示了如何编写R程序来生成 bs2021q1.RData，即2021年第一季度的资产负债表。编写一个R程序来生成所有R数据集，即从 bs2009q1.RData 到 bs2021q1.RData。
- 23.14 编写一个R程序来生成 is2021q1.RData，其中 'is' 代表利润表，输入zip文件为 finS2021q1.zip。
- 23.15 编写一个R程序来生成所有R数据集，即从 is2009q1.RData 到 is2021q1.RData。
- 23.16 从链接 (http://datayyy.com/data_R/tickerCIK.RData) 获取20个股票代码，然后通过运行名为 getCIKs() 的Python程序找到它们的CIK。比较这两个结果。
- 23.17 在 https://github.com/punithani/getCIK，下载一个 cik.csv 文件并生成一个pickle数据集。前几行如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_672_0.png)

- 23.18 在 https://sites.google.com/view/sec-form-13f-data-sets/，你会找到4个与13F相关的CSV文件数据集。编写一个R程序来下载它们并生成相关的RData集。
- 23.19 从上一个问题（23.18）生成pickle数据集。
- 23.20 基于以下数据集http://datayyy.com/data_R/f13_2020q1.RData，存在多少家独特的金融投资公司？

23.21 基于上一题（23.20）的数据集，计算所有金融投资公司的持股总价值。按规模打印前10名和后10名的公司。

23.22 R的edgarwebR包中包含多少个函数？

23.23 截至今天，10-Q存在多少个当前事件（文件）？

23.24 是否可以找到所有最新的文件和事件，例如最近两天的？

23.25 在本章中，我们有以下陈述
*对于命令 `x2<-gsub("#","!",x)`，`#` 被替换为 `!`。原因是 `read.fwf()` 会将 `#` 之后的所有内容视为注释。因此，一行的长度将小于97，即 `myWidths` 前4个变量的长度之和加1。*
为什么长度不是所有五个变量的长度之和144？

```
> mywidths=c(62, 9, 10, 15, 45)
> sum(mywidths)
[1] 141
```

23.26 根据链接 http://datayyy.com/data_R/f13_2020q1.RData，存在多少家独特的金融机构？哪家金融机构的股票数量最多，哪家最少？

23.27 在 http://rankandfiled.com/#/data/tickers/cik_ticker.csv，我们可以找到与股票代码、CIK、公司名称等信息相关的内容。编写一个Python程序来下载该文件并生成相关的pickle数据集。

## 第24章

## 项目：人口普查数据

### 引言

多年来，美国政府进行了许多调查，例如十年一次的人口普查和美国社区调查（ACS）。例如，对于十年一次的调查，我们有1990年、2000年、2010年和2020年的调查。截至2021年6月30日，2020年人口普查数据仍未公开。对于ACS数据，有两种频率：五年期和年度数据。由于许多这些相对较大的数据集是公开可用的，基于人口普查数据进行一两个项目对于我们的商学院学生来说是一个很好的练习。在本章中，我们将涵盖以下主题：

- 示例 #1：1990年至2019年的各州人口
- 手动查找变量的含义
- 通过 `.searchSF1var()`、`.searchCensusvar()` 和 `.searchACSvar()` 进行搜索
- 示例 #2：1990年至2019年的年龄组
- 示例 #3：根据给定姓名预测种族
- 示例 #4：基于种族的人口
- 示例 #5：州/县家庭收入/房地产价格
- MCDC（密苏里人口普查数据中心）简介
- 复习：使用R和Python检索SAS数据集
- 从MCDC获取SAS数据
- 示例 #6：通过MCDC获取SF1 SAS数据集
- 人口普查API（应用程序编程接口）
- 通过人口普查API获取可用数据

### 24.1 简要说明

与SEC文件一样，美国人口普查数据是各商学院教授和学生的另一个金矿。对于美国的教授和学生尤其如此。基于这些公开数据，教授和学生可以设计一些好的学期项目。通过完成一两个这样的项目，学生可以实现几个目标。首先，他们将了解人口普查数据的结构。其次，学生和读者将学习如何处理各种数据集并将其合并。第三，学生可以理解人口普查API（应用程序编程接口）的用法。第四，学生将了解MCDC平台在检索人口普查数据方面所扮演的角色。

第五，他们学习如何使用R和Python读取SAS数据集。这可以被视为一种复习，因为在前两章中，这些概念/过程/代码已经被详细讨论过。最后，他们可以测试一些有趣的假设或理论。在介绍了一些基本概念和程序之后，我们可以下载所需的数据。然后，我们将讨论一些有趣的话题，例如各州之间的迁移，以及基于邮政编码预测房地产价格。在接下来的几节中，我们将展示几个示例。

### 24.2 示例 #1：各州人口变化

假设我们对美国各州的人口变化感兴趣。使用以下代码，我们可以检索这些值。

```
path<-"http://datayyy.com/data_R/"
file<-"statePopChange.RData"
infile<-paste0(path,file)
x<-get(load(url(infile)))
```

```
> head(x,3)
  STATE YEAR STARTING.POPULATION ENDING.POPULATION CHANGE PERCENT.CHANGE NATURAL.INCREASE NET.MIGRATION
1 ALABAMA 2000-2001 4452173 4467634 15461 0.0035 17195 -1734
2 ALABAMA 2001-2002 4467634 4480089 12455 0.0028 13774 -1319
3 ALABAMA 2002-2003 4480089 4503491 23402 0.0052 12689 10713
> tail(x,3)
  STATE YEAR STARTING.POPULATION ENDING.POPULATION CHANGE PERCENT.CHANGE NATURAL.INCREASE NET.MIGRATION
967 WYOMING 2016-2017 584910 578934 -5976 -0.0102 2529 -8505
968 WYOMING 2017-2018 578934 577601 -1333 -0.0023 1982 -3315
969 WYOMING 2018-2019 577601 578759 1158 0.0020 1630 -472
```

在我们的8个变量中，前6个变量是：STATE、YEAR、STARTING.POPULATION、ENDING.POPULATION、CHANGE和PERCENT.CHANGE；它们的含义不言自明。例如，CHANGE的第一个值15,461是ENDING.POPULATION和STARTING.POPULATION之间的差值（4,467,634 – 4,452,173）。NATURAL.INCREASE定义为出生人数减去死亡人数。因此，NET.MIGRATION等于CHANGE（实际人口增长）减去NATURAL.INCREASE（自然人口增长）。NET.MIGRATION的第一个值是-1,734（15,461-17,195）。负值表示人们已迁出该州（本例中为阿拉巴马州）。对于STATE变量，我们有51个值，而对于YEAR，有19个值，如下所示。

```
> length(unique(x$STATE))
[1] 51
> length(unique(x$YEAR))
[1] 19
```

要获得整个期间美国总人口的百分比变化，我们可以使用sum()函数，如下所示。

```
> a<-x[x$YEAR=="2000-2001",]  # 第一个时期
> b<-x[x$YEAR=="2018-2019",]  # 最后一个时期
> begPop<-sum(a$STARTING.POPULATION)#期初总人口
> endPop<-sum(b$ENDING.POPULATION) #期末总人口
> begPop   # [1] 282162411
> endPop   # [1] 328239523
> endPop/begPop-1          # 百分比变化
[1] 0.1633
```

上述结果表明，在整个期间，从2000年到2019年，美国人口增长了16%。数据来源是MCDC（密苏里人口普查数据中心）。一个章末问题要求读者/学生生成这样的R数据集（http://datayyy.com/data_R/statePopChange.RData）。

### 24.3 示例 #2：预测种族

使用的R包名为predictrace。首先，让我们看一个名为surnames_race的数据集，如下所示。

```
library(predictrace)
x<- surnames_race
> dim(x)
[1] 167408       8
```

从上面的输出中，我们知道有167,408个姓名。为了使我们接下来的展示更美观一些，单词'probability'将被字母'p'替换，如下所示。

```
names<-colnames(x)
names2<-gsub("probability","p",names) # 使用p
x2<-x
colnames(x2)<-names2
```

```
> head(x2)
  name likely_race p_american_indian p_asian p_black p_hispanic p_white p_2races
1 smith white 0.0087 0.0045 0.2267 0.0199 0.7211 0.0191
2 johnson white 0.0093 0.0048 0.3422 0.0204 0.6023 0.0220
3 williams black 0.0069 0.0035 0.4781 0.0209 0.4703 0.0202
4 brown white 0.0085 0.0046 0.3508 0.0209 0.5930 0.0221
5 jones white 0.0097 0.0040 0.3811 0.0187 0.5641 0.0224
6 miller white 0.0065 0.0048 0.1059 0.0181 0.8495 0.0154
> tail(x2)
  name likely_race p_american_indian p_asian p_black p_hispanic p_white p_2races
167403 ziyadeh white 0 0 0 0.00 0.98 0.00
167404 zomaya white 0 0 0 0.07 0.87 0.00
167405 zorb white 0 0 0 0.00 0.94 0.05
167406 zuby white 0 0 0 0.00 0.95 0.00
167407 zunega hispanic 0 0 0 1.00 0.00 0.00
167408 zweibel white 0 0 0 0.00 0.97 0.00
```

总共有8个变量。6个变量的总和为1，即100%。对于给定的姓名，我们可以轻松找到不同种族的概率。

```
>library(predictrace)
>a<-predict_race("franklin")
>names<-colnames(a)
>colnames(a)<-gsub("probability_",'p_',names)

> a
  name match_name likely_race p_american_indian p_asian p_black p_hispanic p_white p_2races
1 franklin franklin white 0.0085 0.005 0.3828 0.0222 0.5577 0.0238
```

根据上述输出，姓名Franklin为白人的概率是55.77%，在6个类别中最高。因此，Franklin被标记为（最有可能是）白人。

### 24.4 示例 #3：年龄组

基于MCDC（密苏里人口普查数据中心，将在下一节介绍），我们已经生成了一个关于美国分组人口的R数据集。使用以下代码，我们可以下载该数据集。

```
> path<-"http://datayyy.com/data_R/"
> file<-"age1990_2019.RData"
> infile<-paste0(path,file)
> x<-get(load(url(infile)))
```

```
> head(x,2)
  AREA FIPS YEAR AGE_GROUP TOTAL MALE FEMALE WHITE BLACK A_INDIAN ALASKA ASIANPACIFICISLANDER WHITE_NONH
1 Alabama 1000 1990 All ages 1515300 721056 794244 1035358 16224 21069 2967680
2 Alabama 1000 1990 17 1050041 537084 512957 698533 341814 5493 6179 49022
  BLACK_NONH A_INDIANNONH ASIANPACIFICISLAND_NONH HISPANIC NON_HISPANIC
1 150684 1150 21069 40588
2 340684 5391 6001 7742 1042299
> tail(x,2)
  AREA FIPS YEAR AGE_GROUP TOTAL MALE FEMALE WHITE BLACK A_INDIAN ALASKA ASIANPACIFICISLANDER WHITE_NONH BLACK_NONH
9209 <NA> <NA> 2018 65+ <NA> NA NA NA NA NA NA NA NA
9210 <NA> <NA> 2019 65+ <NA> NA NA NA NA NA NA NA NA
  A_INDIANNONH ASIANPACIFICISLAND_NONH HISPANIC NON_HISPANIC
9209 NA NA NA NA
9210 NA NA NA NA
```

假设我们关注的是历年高中毕业生的数量。为此，我们计划检索0至17岁的年龄组。

```
> unique(x$AGE_GROUP)
[1] "All ages" "0 to 17" "18 to 24" "25 to 44" "45 to 64" "65+"
> a<-unique(x$AGE_GROUP)
> a[2]
[1] "0 to 17"
> y<-x[x$AGE_GROUP==a[2],1:5]
> head(y)
  AREA FIPS YEAR AGE_GROUP   TOTAL
2 Alabama 1000 1990  0 to 17 1050041
8 Alabama 1000 1991  0 to 17 1060794
14 Alabama 1000 1992  0 to 17 1072874
20 Alabama 1000 1993  0 to 17 1085606
26 Alabama 1000 1994  0 to 17 1097181
32 Alabama 1000 1995  0 to 17 1110555
```

两个章节末尾的问题要求读者/学生生成这样一个数据集，http://datayyy.com/data_R/age1990_2019.RData。

## 24.5 MCDC平台简介

MCDC代表密苏里人口普查数据中心，网址为 https://mcdc.missouri.edu/。该中心是密苏里州各机构与美国人口普查局之间的合作项目，旨在提高公众对公共数据的认知和访问能力，特别是人口普查局的产品。MCDC数据档案库是美国访问人口普查及其他公共、机器可读的人口统计和地理数据的首要网站之一。数据可以直接通过公共机器可读数据档案库访问，也可以使用其中一个定制应用程序。本章广泛使用其平台的一个原因是，他们的许多数据集都采用了SAS格式。一旦我们知道了如何检索SAS数据集并将其转换为R和Python数据集，数据检索问题就不再那么令人头疼了。要找到许多链接，我们可以使用网站 https://mcdc.missouri.edu/applications/uxplore.html，如下所示。

MCDC公共数据档案库
帮助：什么是Uexplore/Dexter？ | 教程 | 关于档案库的10件事

美国社区调查数据：ACS（通用） | 2020 | 2019 | 2018 | 2017 | 2016 | 2015及更早
十年一度的人口普查数据：2020 | 2010 | 2000 | 1990 | 1980
其他数据：人口估计 | 就业 | 经济指标 | 地理/地理信息系统 | 其他
2020年十年一度的人口普查
由于与COVID相关的延迟，2020年十年一度人口普查的数据比计划晚了大约两年。我们将在数据发布时提供新数据。另请参阅MCDC人口普查2020概览页面和人口普查局的2020年人口普查数据产品页面。

p1942020 – 来自2020年人口普查的重新划分选区数据

在下一节中，我们将回顾如何使用R和Python检索一个SAS数据集。

## 24.6 SF1的SAS数据集列表

人口普查SF1（摘要文件#1）包含从对所有人和每个住房单元的调查中汇编的数据。人口项目包括性别、年龄、种族、西班牙裔或拉丁裔出身、家庭关系、家庭类型、家庭规模、家庭类型、家庭规模和集体宿舍。住房项目包括占用状况、空置状况和产权（住房单元是自住还是出租）。使用以下代码，我们可以下载与2010年人口普查SF1相关的所有SAS数据集的列表。

```
>path<-"http://datayyy.com/data_R/"
>file<-"sasListSF1.RData"
>infile=paste0(path,file)
>x<-get(load(url(infile)))
>head(x)
[1] "akbgs090"        "akbgs150"
[3] "akblocks"        "akcdsldspumas2012"
[5] "akhierarchal"    "akinventory"
> tail(x)
[1] "wyblocks"        "wycdsldspumas2012"
[3] "wyhierarchal"    "wyinventory"
[5] "wypcos"          "wyphctr"
```

## 24.7 回顾：检索SAS数据集

下面，我们使用R haven包中的read_sas()函数来检索位于 http://datayyy.com/data_sas/ff3Monthly.sas7bdat 的SAS数据集。使用以下代码，我们可以用R读取它。

```
>library(haven)
>path<-'http://datayyy.com/data_sas/'
>infile<-paste0(path,"ff3Monthly.sas7bdat")
>x<-read_sas(infile)
>x2<-data.frame(x)
>head(x2,2)
  MKT_RF    SMB     HML     RF    DATE
1 0.0296 -0.0230 -0.0287 0.0022 1926-07-01
2 0.0264 -0.0140  0.0419 0.0025 1926-08-01
```

使用以下代码，我们可以用Python做类似的事情。

```
import pandas as pd
path="http://www.principlesofeconometrics.com/sas/"
file="airline.sas7bdat"
infile=path+file
df = pd.read_sas(infile)
df.head(3)
  YEAR     Y     W      R     L     K
0 1948.0 1.214 0.243 0.1454 1.415 0.612
1 1949.0 1.354 0.260 0.2181 1.384 0.559
2 1950.0 1.569 0.278 0.3157 1.388 0.573
```

## 24.8 示例 #5：州/县收入

在 https://mcdc.missouri.edu/cgi-bin/uexplore?/data/acs2019 ，即MCDC的ACS2019数据，我们可以看到以下部分（仅顶部部分）。

![](img/0652452c78b72830466692f6bfd32d0d_680_0.png)

通过点击第二个和第三个链接，我们可以手动下载两个Excel CSV文件，https://mcdc.missouri.edu/cgi-bin/uexplore?/data/acs2019/base_tables_1yr 和 https://mcdc.missouri.edu/cgi-bin/uexplore?/data/acs2019/base_tables_5yr。在上图中，有一个名为 uszcats5year.sas7bdat 的文件。使用以下R程序，我们可以从MCDC网站检索它。

```
library(haven)
path<-"https://mcdc.missouri.edu/data/acs2019/"
file<-"uszcats5yr.sas7bdat"
infile<-paste0(path,file)
x<-read_sas(infile)
dim(x)  # [1] 32989  1089
```

同样，由于有超过1000列，不可能只显示几行。

```
x2<-data.frame(x)
a<-data.frame(x2$ZIPName,x2$AltZIPs,x2$LandSQMI,x2$TotPopsf1)
> head(a)
  x2.ZIPName x2.AltZIPs x2.LandSQMI x2.TotPopsf1
1 Agawam Town, MA          11.4423194        16769
2 Amherst Center, MA 01004 01059 55.0413214        29049
3 Amherst Center, MA          0.7113485        10372
4 Barre, MA          44.2422525         5079
5 Belchertown, MA          52.6434868        14649
6 Blandford, MA          53.7961825         1263
```

## 24.9 示例 #6：人口普查sf1

使用以下代码，我们可以下载一个SAS数据集并将其转换为R数据集。从上一节我们知道存在“akbgs090”这个SAS数据集。

```
>library(haven)
>path<-"https://mcdc.missouri.edu/data/sf12010/"
>infile<-paste0(path,"akbgs090",".sas7bdat")
>x<-read_sas(infile)
>dim(x)  # [1] 1131 3420
```

由于有3420个变量/列，即使显示几行也很困难。下面，我们使用head()只打印前几行的前6列。

```
> head(x[,1:6])
# A tibble: 6 x 6
  LogRecno GeoCode          esriid          SumLev GeoComp AreaName
      <dbl> <chr>            <chr>           <chr>  <chr>   <chr>   
1        59 02013-01598-01090-0001.00-1-R 0201301598010900001001R 090    00      Rural 
2        77 02013-01598-16530-0001.00-1-R 0201301598165300001001R 090    00      Rural 
3       153 02013-01598-24660-0001.00-1-R 0201301598246600001001R 090    00      Rural 
4       199 02013-01598-39410-0001.00-2-R 0201301598394100001002R 090    00      Rural 
5       222 02013-01598-52940-0001.00-2-R 0201301598529400001002R 090    00      Rural 
6       262 02013-01598-67020-0001.00-3-R 0201301598670200001003R 090    00      Rural
```

下面，我们尝试理解列名。前30个和后30个名称如下所示。

```
>names<-colnames(x)
> head(names,30)
[1] "LogRecno" "GeoCode" "esriid" "SumLev" "GeoComp" "AreaName" "State"
[8] "Stab" "County" "Tract" "Region" "Division" "Cnty" "CntyCC"
[15] "CntySC" "CouSubFP" "CouSubCC" "CouSubSC" "PlaceFP" "PlaceCC" "PlaceSC"
[22] "BG" "Block" "ConCit" "aiannh" "aiannhhfp" "aiannhcc" "aihtl1"
[29] "aitsce" "aits"
> tail(names,30)
[1] "H17Hi13" "H17Hi14" "H17Hi15" "H17Hi16" "H17Hi17" "H17Hi18" "H17Hi19"
[8] "H17Hi20" "H17Hi21" "H17Ii1" "H17Ii2" "H17Ii3" "H17Ii4" "H17Ii5"
[15] "H17Ii6" "H17Ii7" "H17Ii8" "H17Ii9" "H17Ii10" "H17Ii11" "H17Ii12"
[22] "H17Ii13" "H17Ii14" "H17Ii15" "H17Ii16" "H17Ii17" "H17Ii18" "H17Ii19"
[29] "H17Ii20" "H17Ii21"
```

前74个变量与其余变量非常不同。在第74个之后，我们有3,346（3,429 -74）个变量。在这3,346个变量中，我们有两种类型：以“H”或“P”开头的名称。接下来的2709个变量以“P”开头，如下所示。

```
>names2<-names[grep("^P[1-90].*",names)]
> length(names2)
[1] 2709
> head(names2)
[1] "P1i1" "P2i1" "P2i2" "P2i3" "P2i4" "P2i5"
> tail(names2)
[1] "P39Ii15" "P39Ii16" "P39Ii17" "P39Ii18"
"P39Ii19" "P39Ii20"
```

接下来的637个以字母‘H’开头的变量也是如此，如下所示。

```
> length(names3)
[1] 637
> head(names3)
[1] "H1i1" "H2i1" "H2i2" "H2i3" "H2i4" "H2i5"
> tail(names3)
[1] "H17Ii16" "H17Ii17" "H17Ii18" "H17Ii19"
"H17Ii20" "H17Ii21"
```

在下一节中，我们将解释这些变量的含义以及读者/学生可以在哪里找到它们的相关定义。

## 24.10 人口普查SF1的变量含义

人口普查SF1指的是人口普查摘要文件#1。理解变量的含义非常重要。在 https://api.census.gov/data/2010/dec/sf1/variables.html，我们可以找到所有变量的定义。

| 名称 | 标签 | 概念 | 是否必需 | 属性 | 限制 | 谓词类型 | 组 |
|---|---|---|---|---|---|---|---|
| AIANHH | 美洲印第安人地区/阿拉斯加原住民地区/夏威夷家园土地 | | 非必需 | | 0 | （非谓词） | N/A |
| AIHHTLI | 美洲印第安人地区（保留地外信托土地）夏威夷家园土地 | | 非必需 | | 0 | （非谓词） | N/A |
| AITSCE | 美洲印第安人部落分区（人口普查） | | 非必需 | | 0 | （非谓词） | N/A |
| ANRC | 阿拉斯加原住民地区公司 | | 非必需 | | 0 | （非谓词） | N/A |

或者，在 https://mcdc.missouri.edu/data/sf12010/Varlabs/，我们可以找到4个相关的文本文件，如下所示。

```
Parent Directory
[ ] Contents 2012-11-08 11:57 351
[ ] PCOlabels.txt 2011-11-07 07:35 14K
[ ] PHCTlabels.txt 2011-11-07 07:35 58K
[ ] PHCTRlabels.txt 2011-11-07 07:35 157K
[ ] PH1labels.txt 2011-11-07 07:35 175K
```

点击这些文本文件后，我们可以找到SF1数据集的定义。下表显示了其顶部部分。

表24.1 SF1变量定义的四个文本文件的顶部部分
链接1: https://mcdc.missouri.edu/data/sf12010/Varlabs/PCOlabels.txt
链接2: https://mcdc.missouri.edu/data/sf12010/Varlabs/PHCTlabels.txt
链接3: https://mcdc.missouri.edu/data/sf12010/Varlabs/PHCTRlabels.txt
链接4: https://mcdc.missouri.edu/data/sf12010/Varlabs/PH1labels.txt

```
/* PCO1.GROUP QUARTERS POPULATION BY SEX BY */
/* Universe: Population in group quarters */
PCO1i1=" Total:"
PCO1i2=" Male:"
PCO1i3=" Under 5 years"
PCO1i4=" 5 to 9 years"
PCO1i5=" 10 to 14 years"
PCO1i6=" 15 to 19 years"
PCO1i7=" 20 to 24 years"

/* PCT1.AMERICAN INDIAN AND ALASKA NATIVE ALONE WITH TRIBE REPORTED FOR SELECTED TRIBES [54] */
/* Universe: People who are American Indian and Alaska native tribes tallied for people with one tribe or with no tribe reported */
PCT1i1=" Total tribes tallied (300, A01-M38, M41-R5)"
PCT1i2=" American Indian tribes, specified (A01-M)"
PCT1i3=" Apache (A09-A23)"
PCT1i4=" Arapaho (A24-A33)"
PCT1i5=" Blackfeet (A45-A50)"
PCT1i6=" Canadian and French American Indian (T
```

```
/* PCT12A.SEX BY AGE (WHITE ALONE
/* Universe:  People who are Whit
PCT12Ai1="    Total:"
PCT12Ai2="      Male:"
PCT12Ai3="        Under 1 year"
PCT12Ai4="        1 year"
PCT12Ai5="        2 years"
PCT12Ai6="        3 years"
PCT12Ai7="        4 years"

/* P1.TOTAL POPULATION [1] */
/* Universe:  Total population */
P1i1="    Total"

/* P2.URBAN AND RURAL [6](Urban/Rural Upd
/* Universe:  Total population */
P2i1="    Total:"
P2i2="      Urban:"
P2i3="        Inside urbanized areas"
P2i4="        Inside urban clusters"
P2i5="      Rural"
P2i6="      Not defined for this file"
```

对于链接 https://mcdc.missouri.edu/data/sf12010/Varlabs/PCOlabels.txt，我们有下表。

## 表24.2 集体宿舍人口（~），2by = 按性别按年龄 [39]

| 类别 | 含义 | 解释 |
| --- | --- | --- |
| PCO1.GROUP | 集体宿舍人口 | ~ 按性别按年龄 [39] |
| PCO2.GROUP | 机构化人口 | ~ 在机构设施中 2by |
| PCO3.GROUP | 成人惩教设施中的人口 | ~ 在成人惩教设施中 2by |
| PCO4.GROUP | 青少年设施中的人口 | ~ 在青少年设施中 2by |
| PCO5.GROUP | 护理设施/专业护理设施中的人口 | ~ 在护理设施/专业护理设施中 2by |
| PCO6.GROUP | 其他机构设施中的人口 | ~ 在其他机构设施中 2by |
| PCO7.GROUP | 非机构化人口 | ~ 在非机构设施中 2by |
| PCO8.GROUP | 大学/学院学生宿舍中的人口 | ~ 在大学/学院学生宿舍中 2by |
| PCO9.GROUP | 军事宿舍中的人口 | ~ 在军事宿舍中 2by |
| PCO10.GROUP | 其他非机构设施中的人口 | ~ 在其他非机构设施中 2by |

在下一节中，我们将展示如何基于上述网站生成一个R数据集。

## 24.11 pcolabels.txt的R数据集

在 https://mcdc.missouri.edu/data/sf12010/Varlabs/PCOlabels.txt，我们将找到其变量的定义。顶部部分如下所示。

```
Label

/* PCO1.GROUP QUARTERS POPULATION BY SEX BY AGE [39] */
/* Universe:  Population in group quarters */
PCO1i1="  Total:"
PCO1i2="    Male:"
PCO1i3="      Under 5 years"
PCO1i4="      5 to 9 years"
PCO1i5="      10 to 14 years"
```

使用以下R程序，我们可以生成一个包含两列的数据集：变量和含义。

```
P1<-"https://mcdc.missouri.edu/data/"
P2<-"sf12010/Varlabs/"
file<-"PCOlabels.txt"
infile<-paste0(p1,p1,file)
x<-readLines(infile)
y<-x[grep("PCO",x)]
z<-a[grep("=",y)]
n<-length(z)
#
variable<-NULL
meaning<- NULL
for(i in 1:n){
  a<-z[i]
  b<-strsplit(a,"=")
  variable[i]<-gsub("^ *","",b[[1]][1])
  d<-gsub('\'"',"",b[[1]][2])
  meaning[i]<-gsub(" *","",d)
}
.x<-data.frame(variable,meaning)
```

数据集的前几行如下所示。

```
> head(.x)
  variable     meaning
1   PCO1i1      Total:
2   PCO1i2       Male:
3   PCO1i3 Under5years
4   PCO1i4   5to9years
5   PCO1i5 10to14years
6   PCO1i6 15to19years
```

我们设计了三个章末问题，涉及基于以下三个链接为SF1变量生成三个R数据集。

https://mcdc.missouri.edu/data/sf12010/Varlabs/PHCTLabels.txt
https://mcdc.missouri.edu/data/sf12010/Varlabs/PHCTRLabels.txt
https://mcdc.missouri.edu/data/sf12010/Varlabs/PHLabels.txt

## 24.12 变量搜索：load_variables()

从上面的例子中，我们知道找到给定变量的含义很重要，例如P001001（代表人口）。为此，可以使用R tidycensus包中嵌入的load_variables()函数。下面是一个示例。

```
>library(tidycensus)
>vars<-load_variables(2010, 'sf1')
>View(vars)
```

在上面的代码中，2010是SF1（人口普查摘要文件#1）的年份。顶部和底部部分如下所示。

顶部部分：

![](img/0652452c78b72830466692f6bfd32d0d_686_0.png)

底部部分：

![](img/0652452c78b72830466692f6bfd32d0d_686_1.png)

函数load_variables(year,dataset,cache =FALSE)有3个输入变量。dataset变量可以取以下值之一："sf1"、"sf3"、"acs1"、"acs3"、"acs5"、"acs1/profile"、"acs3/profile"、"acs5/profile"、"acs1/subject"、"acs3/subject"或"acs5/subject"。第二个year变量取十年人口普查或ACS样本的年份或结束年份。5年ACS数据从2009年到2018年可用，而1年ACS数据从2005年到2019年可用。如果我们希望缓存数据集以供将来访问，或从现有缓存加载数据集，我们将最后一个变量设置为cache=TRUE。其默认值为FALSE。

```
>library(tidycensus)
>x<-load_variables(2005,"acs1")
>view(x)
```

顶部部分如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_687_0.png)

以下是相关的底部几行。

![](img/0652452c78b72830466692f6bfd32d0d_687_1.png)

基于上述信息，我们知道当考虑第一个和第二个输入文件时，有超过30种不同的组合。例如，对于acs1，我们有15个数据集（2019-2005+1）。对于acs5，我们有10个（2018-2009+1）。有一个好的程序来搜索我们需要的变量是个好主意。在接下来的两节中，我们将讨论这样一个函数和相关的R数据集。

## 24.13 censusvars.Rdata数据集

在上一节中，我们了解到load_variables()函数可用于显示11个数据集中包含的各种变量的含义："sf1"、"sf3"、"acs1"、"acs3"、"acs5"、"acs1/profile"、"acs3/profile"、"acs5/profile"、"acs1/subject"、"acs3/subject"或"acs5/subject"。为方便起见，我们生成了一个包含所有这些变量的R数据集，如下所示。

```
> path<-"http://datayyy.com/data_R/"
```

## 24.14 `.searchcensusvar()` 函数

在上一节中，我们展示了如何访问与所有人口普查变量相关的 R 数据。在第一个示例中，使用 `P001001` 来获取总人口。为了搜索人口普查变量，我们开发了 `.searchCensusVar()` 函数。使用此函数有几种方式。第一种方式是使用变量名，例如 `P001001`，如下所示。

```
> .searchCensusVar("P001001")
  name label concept
1 P001001 Total TOTAL POPULATION
```

第二种方式是收集与以下数据集之一相关的所有变量："sf1"、"sf3"、"acs1"、"acs3"、"acs5"、"acs1/profile"、"acs3/profile"、"acs5/profile"、"acs1/subject"、"acs3/subject" 或 "acs5/subject"。假设我们对与 `sf1` 相关的所有变量感兴趣。

```
> a<-.searchCensusvar('sf1')
> dim(a)
[1] 8959    4
> head(a)
```

总共，我们有超过 8000 个变量用于 SF1 数据集。前 3 行和后 3 行如下所示。

```
> head(a,3)
  DATA    NAME      LABEL          CONCEPT
1 sf1 H001001    Total HOUSING UNITS
2 sf1 H002001    Total URBAN AND RURAL
3 sf1 H002002 Total!!Urban URBAN AND RURAL

> tail(a,3)
      DATA    NAME      LABEL
8957 sf1 PCT024021          Total!!In group quarters
8958 sf1 PCT024022  Total!!In group quarters!!Institutionalized population
8959 sf1 PCT024023 Total!!In group quarters!!Noninstitutionalized population
      CONCEPT
8957 HOUSEHOLD TYPE BY RELATIONSHIP FOR THE POPULATION 65 YEARS AND OVER
8958 HOUSEHOLD TYPE BY RELATIONSHIP FOR THE POPULATION 65 YEARS AND OVER
8959 HOUSEHOLD TYPE BY RELATIONSHIP FOR THE POPULATION 65 YEARS AND OVER
```

第三种方式，我们可以使用上述中间数据集进行进一步搜索，如下所示。

```
> .searchCensusvar("p001",a)
  DATA    NAME LABEL          CONCEPT
1 sf1 P001001 Total TOTAL POPULATION
```

## 24.15 通过 `.searchsf1var()` 搜索 SF1 变量

在 https://mcdc.missouri.edu/data/sf12010/Varlabs/，我们可以获取由 MCDC（密苏里州人口普查数据中心）提供的 SF1 变量的多个列表。相应的 R 数据集可在 http://datayyy.com/data_R/data_R/sf1Vars.RData 下载。以下程序基于此数据集。

```
> .searchSF1var(4)
  VARIABLE      MEANING      GROUP
1      P1i1 Total PCO1.GROUP QUARTERS POPULATION BY SEX BY AGE [39]
2      P2i1  Total: PCO1.GROUP QUARTERS POPULATION BY SEX BY AGE [39]
3      P2i2  Urban: PCO1.GROUP QUARTERS POPULATION BY SEX BY AGE [39]
4      P2i3 Insideurbanizedareas PCO1.GROUP QUARTERS POPULATION BY SEX BY AGE [39]

> .searchSF1var(-4)
  VARIABLE      MEANING      GROUP
10901 H1iF1i Populationinooccupiedhousingunits: P1.TOTAL POPULATION [1]
10902 H1iG1i Populationinooccupiedhousingunits: P1.TOTAL POPULATION [1]
10903 H1iH1i Populationinooccupiedhousingunits: P1.TOTAL POPULATION [1]
10904 H1iI1i Populationinooccupiedhousingunits: P1.TOTAL POPULATION [1]
```

## 24.16 `censusdata` Python 模块

存在一个名为 `censusdata` 的 Python 模块。通过它，我们可以做一些事情。首先，我们需要了解其包含的函数。

```
>>>import censusdata as cd
>>>print(dir(cd))
['OrderedDict', '__builtins__', '__cached__', '__doc__', '__file__',
 '__loader__', '__name__', '__package__', '__path__', '__spec__',
 '__version__', '_download', 'absolute_import', 'censusgeo', 'censustable',
 'censusvar', 'division', 'download', 'export', 'exportcsv', 'geographies',
 'json', 'os', 'pd', 'print_function', 'printtable', 're', 'requests',
 'search', 'unicode_literals', 'variable_info']
```

`search` 函数可用于搜索不同变量的含义。

```
import re
import numpy as np
import censusdata as cd
from pprint import pprint
#print(dir(cd))
a=cd.search('acs5',2015,'concept','unweighted sample')
len(a)
Out[108]: 3
```

接下来的代码展示了如何查找地理位置。

```
import pandas as pd
import censusdata as cd
pd.set_option('display.max_column',None)
vars=['B01001_001E', 'B01002_001E', 'B19013_001E']
geos=cd.censusgeo([('state', '06'), ('place', '53000')])
a=cd.download('acs5', 2015, geos, vars)
a
B01001_001E  B01002_001E  \nOakland city, california: Summary level: 160, s...
408073           36.3
B19013_001E
Oakland city, california: Summary level: 160, s...
54618
```

## 24.17 ACS：美国社区调查

在以下代码中，我们检索每个州的收入。对应的变量是 `B19013_001`。第一步，让我们找出这个变量的含义。为此，我们开发了一个名为 `.searchCensusVar()` 的函数，如下所示。

```
> a<-.searchCensusvar("B19013_001")  # income
> dim(x)
[1] 32  4
> head(x)
  DATA NAME                                    LABEL
1 acs1 B19013_001 Estimate!Median household income in the past 12 months (in 2005 inflation-adjusted dollars)
2 acs1 B19013_001 Estimate!Median household income in the past 12 months (in 2006 inflation-adjusted dollars)
3 acs1 B19013_001 Estimate!Median household income in the past 12 months (in 2007 inflation-adjusted dollars)
4 acs1 B19013_001 Estimate!Median household income in the past 12 months (in 2008 inflation-adjusted dollars)
5 acs1 B19013_001 Estimate!Median household income in the past 12 months (in 2009 inflation-adjusted dollars)
6 acs1 B19013_001 Estimate!Median household income in the past 12 months (in 2010 inflation-adjusted dollars)
  CONCEPT
1 MEDIAN HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2005 INFLATION-ADJUSTED DOLLARS)
2 MEDIAN HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2006 INFLATION-ADJUSTED DOLLARS)
3 MEDIAN HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2007 INFLATION-ADJUSTED DOLLARS)
4 MEDIAN HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2008 INFLATION-ADJUSTED DOLLARS)
5 MEDIAN HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2009 INFLATION-ADJUSTED DOLLARS)
6 <NA>
```

使用以下程序，我们可以下载此变量的数据。

```
>library(tidycensus)
>var<-'B19013_001'
>census_api_key(myKkey,install=TRUE,overwrite=TRUE)
>x<-get_acs(geography='state',variable=var)
# Getting state income from 2015-2019
 > head(x,3)
# A tibble: 3 × 5
  GEOID NAME      variable  estimate   moe
  <chr> <chr>     <chr>        <dbl> <dbl>
1 01    Alabama   B19013_001   52035   377
2 02    Alaska    B19013_001   77790  1134
3 04    Arizona   B19013_001   61529   286
> tail(x,3)
# A tibble: 3 × 5
  GEOID NAME          variable  estimate   moe
  <chr> <chr>         <chr>        <dbl> <dbl>
1 55    Wisconsin     B19013_001   63293   303
2 56    Wyoming       B19013_001   65304  1056
3 72    Puerto Rico   B19013_001   21058   186
```

在输出中，变量 `moe` 代表误差范围，具有 90% 的置信区间。公式如下：

Moe=abs(t_critical)*σ/sqrt(n), (1)

其中 `moe` 是误差范围，`t_critical` 是 T 分布临界值，`σ` 是标准差，`n` 是观测数量。T 的临界值取决于置信区间和自由度。

```
> df<-50 # degree of freedom
> confidence<-0.9 # confidence interval 90%
> qt(confidence,df) # critical value(the right-tail)
[1] 1.298714
> qt(1-confidence,df)#critical value (left-tail)
[1] -1.298714
```

## 24.18 人口普查地理区域

要从 MCDC 数据档案中提取数据，我们有一个示例如下。相关网站位于 https://mcdc.missouri.edu/cgi-bin/uexplore?/data/acs2019/base_tables_1yr。顶部部分如下所示。

点击上面显示的 CSV 文件后，我们可以下载它。或者，我们可以使用以下代码访问它。

```
path<-"https://mcdc.missouri.edu/data/"
subDir<-"acs2019/base_tables_1yr/"
file<-"ACS_1yr_Seq_Table_Number_Lookup.csv"
infile<-paste0(path,subDir,file)
x<-read.csv(infile)
dim(x) # [1] 38477 9
```

前 3 个和后 3 个观测值如下所示。

项目：人口普查数据

663

```
> head(x,3)
File.ID Table.ID Sequence.Number Line.Number Start.Position Total.Cells.in.Table
1  ACSSF  B01001            1          NA              NA              49 CELLS
2  ACSSF  B01001            1          NA              NA
3  ACSSF  B01001            1          NA              NA
Total.Cells.in.Sequence          Table.Title Subject.Area
1                                NA          SEX BY AGE  Age-Sex
2                                NA Universe: Total population
3                                NA          Total:
> tail(x,3)
File.ID Table.ID Sequence.Number Line.Number Start.Position Total.Cells.in.Table
30475  ACSSF  B99283          183            3              NA
30476  ACSSF  B99283          183            4              NA
30477  ACSSF  B99283          183            5              NA
Total.Cells.in.Sequence
30475                    NA
30476                    NA
30477                    NA
Table.Title Subject.Area
30475 Broadband such as cable, fiberoptic, or DSL, satellite, and other service
30476              Cellular data plan
30477              Not allocated
```

在上图中，我们可以看到一个名为 `ustab00_07.sas7bdat` 的 SAS 数据集。使用以下代码，我们可以检索并将其转换为 R 数据集。

```
> library(haven)
> path<-"https://mcdc.missouri.edu/data/"
> subDir<-"acs2019/base_tables_1yr/"
> file<-"ustabs00_07.sas7bdat"
> infile<-paste0(path,subDir,file)
> x<-read_sas(infile)
> dim(x) # [1] 7952 5066
```

使用以下代码，我们可以为网站 https://mcdc.missouri.edu/cgi-bin/uexplore?/data/acs2019/base_tables_1yr 上的 18 个 SAS 数据集生成一个列表。

```
path<-"https://mcdc.missouri.edu/cgi-
bin/uexplore?/data/acs2019/"
file<-"base_tables_1yr"
infile<-paste0(path,file)
x<-readLines(infile)
a<-x[grep("sas7bdat",x)]
b<-gsub("^.*">", "",a)
.x<-gsub(".sas7bdat.*", "",b)
```

这 18 个 SAS 数据集的名称如下所示。

```
> .x
 [1] "ustabs00_07"      "ustabs00_07_moes" "ustabs08"
 [4] "ustabs08_moes"    "ustabs09_16"      "ustabs09_16_moes"
 [7] "ustabs17_20"      "ustabs17_20_moes" "ustabs21_24"
[10] "ustabs21_24_moes" "ustabs25_28"      "ustabs25_28_moes"
[13] "variables00_07"   "variables08"      "variables09_16"
[16] "variables17_20"   "variables21_24"   "variables25_28"
```

## 24.19 人口普查地理区域

通过 https://jtleider.github.io/censusdata/geographies.html，我们了解到人口普查地理区域存在于一个层级结构中。该层级结构中的每一级都与一个三位数的汇总级别代码相关联。例如，县隶属于州，并被分配了汇总级别代码 050。上部内容如下所示。

| 汇总级别 | 汇总级别代码 |
|---|---|
| us | 010 |
| region | 020 |
| division | 030 |
| state | 040 |
| state> county | 050 |
| state> county> county subdivision | 060 |
| state> county> county subdivision> subminor civil division | 067 |
| state> county> county subdivision> place/remainder (or part) | 070 |
| state> county> county subdivision> place > tract (or part) | 080 |

## 24.20 人口普查 API

API 代表应用程序编程接口。通过此功能，用户可以编写 R 和 Python 程序，轻松地从人口普查平台检索数据。在 https://api.census.gov/data/key_signup.html，读者、教授和学生可以申请人口普查 API。要加载我们的 API，我们有以下代码。

```
library(tidycensus)
census_api_key("Your API key")
```

为方便起见，用户可以通过指定 `install=TRUE` 使其密钥可供将来使用，如下所示。

```
library(tidycensus)
census_api_key("Your key here", install=TRUE)
```

## 24.21 通过 API 获取各州人口

假设我们对美国各州的总人口感兴趣。使用以下代码，我们可以获取这些值。

```
>library(tidycensus)
>census_api_key("YOUR KEY GOES HERE")
>a<- get_decennial
>x<-a(geography="state",variables="P001001")
>y=a(geography="state",variable="P001001",year=2010)
```

在上面的代码中，`geography` 变量有两个值：`state` 和 `county`。`P001001` 是人口，`year` 的默认值为 2010。截至 2021 年 6 月 21 日，有三年的数据可用：1990、2000 和 2010。换句话说，上面的最后两行是等效的。第一个和最后一个值如下所示。

```
> head(x,2)
# A tibble: 2 × 4
  GEOID NAME      variable  value
  <chr> <chr>     <chr>     <dbl>
1 01    Alabama   P001001 4779736
2 02    Alaska    P001001  710231
> tail(x,3)
# A tibble: 3 × 4
  GEOID NAME        variable  value
  <chr> <chr>       <chr>     <dbl>
1 55    Wisconsin   P001001 5686986
2 56    Wyoming     P001001  563626
3 72    Puerto Rico P001001 3725789
```

要从 2000 年的人口普查数据中获取人口值，我们指定 `year` 的值。

```
>a<-get_decennial
>v<-'P001001'
> y<-a(geography="state",variable=v,year=2000)
> y2<-data.frame(x)
> head(y2,2)
  GEOID NAME      variable  value
1    01 Alabama   P001001 4779736
2    02 Alaska    P001001  710231
> tail(y2,2)
  GEOID NAME        variable  value
51    56 Wyoming     P001001  563626
52    72 Puerto Rico P001001 3725789
```

要计算 2000 年至 2010 年美国总人口的百分比变化，我们有以下代码。

```
> new<-sum(x$value)/1e6
> new
[1] 312.4713
> old<-sum(y$value)/1e6
> old
[1] 285.2305
> (new-old)/old
[1] 0.09550455
```

从 2000 年到 2010 年，美国总人口增长了 9.55%。

## 24.22 通过人口普查 API 获取可用数据

通过人口普查 API，读者可以访问许多人口普查数据集。使用 API 查询变量的最流行的汇总数据集在下表中给出。

表 24.1 人口普查 API：/data/2010 及其子目录中的数据集

| 名称 | 描述 |
|---|---|
| 美国社区调查 (ACS)： | ACS 1 年期、ACS 5 年期、ACS 补充数据、ACS 迁移流 |
| 经济指标 | 时间序列 |
| 十年一次的人口普查 | 每 10 年一次的人口普查调查，1990、2000 和 2010 年 |
| 经济普查 | |
| 县商业模式和非雇主统计数据 | |
| 人口估计和预测 | |
| 国际贸易 | |

来源：https://api.census.gov/data/2010.html

## 24.23 小区域收入/贫困估计

从 MCDC 平台，我们可以检索与 **saipe**（小区域收入和贫困估计）相关的 SAS 数据。

```
library(haven)
path<-"https://mcdc.missouri.edu/data/saipe/"
file<-"mostcnty2019.sas7bdat"
infile<-paste0(path,file)
x<-read_sas(infile)
x2<-data.frame(x)
head(x2,2)
> head(x2,2)
  Year SumLev State Stab County Geocode      Areaname  Poor PctPoor Poor0_17 PctPoor_0_17
1 2019    040    29   MO      29      29      Missouri 766238 12.89999   227828     17.00000
2 2019    050    29   MO   29001   29001 Adair County   4308 19.20000      828     18.89999
  PoorRelChild5_17 PctPoorRelChild5_17 MedianHHInc CIWPoor CIWPctPoor CIWPoor0_17 CIWPctPoor_0_17
1           154869            15.89999       57375   16801   0.300000        8439      0.5999999
2              560            18.00000       43044     970   4.299999         277      6.2999992
  CIWPoorRelChild5_17 CIWPctPoorRelChild5_17 CIWMedianHHInc PoorUnder5 PctPoorUnder5 CIWPoorUnder5
1                7415              0.7999997           634      65688          18.5          3848
2                 208              6.6999969           3977         NA            NA           NA
  CIWPctPoorUnder5 ReleaseDate UnivPoor UnivPoor0_17 UnivPoorRelChild5_17 UnivPoorUnder5
1        1.099999    16NOV2020  5939829      1340165               974019        355070
2              NA    16NOV2020    22438         4381                 3111            NA
```

对于 Python，我们有以下代码。

```
import pandas as pd
path="https://mcdc.missouri.edu/data/saipe/"
file="mostcnty2019.sas7bdat"
df=pd.read_sas(path+file)
df.head()
```

```
Out[118]:
   Year SumLev State ... UnivPoor0_17 UnivPoorRelChild5_17 UnivPoorUnder5
0 b'2019' b'040' b'29' ... 1340165.0 974019.0 355070.0
1 b'2019' b'050' b'29' ... 4381.0 3111.0 NaN
2 b'2019' b'050' b'29' ... 3982.0 2972.0 NaN
3 b'2019' b'050' b'29' ... 1023.0 776.0 NaN
4 b'2019' b'050' b'29' ... 5464.0 3786.0 NaN

[5 rows x 30 columns]
```

## 24.24 总结

在本章中，我们讨论了如何探索人口普查数据，例如 SF1（汇总文件 #1）和 ACS（美国社区调查数据），这可以成为商学院学生的优秀期末项目。MCDC（密苏里人口普查数据中心）平台是读者/教授/学生下载人口普查相关数据的绝佳地点，例如十年一次的人口普查调查（1990、2000、2010）和 ACS（美国社区调查）。要从 MCDC 平台检索 SAS 数据集，应用了 R `haven` 包中的 `read_sas()` 函数和 Python `pandas` 模块中的 `read_sas()` 函数。

## 参考文献

- 美国社区调查 1 年期数据 (2005-2019), https://www.census.gov/data/developers/data-sets/acs-1year.html
- 人口普查，2010 年邮政编码制表区 (ZCTA) 关系文件记录布局, https://www.census.gov/programs-surveys/geography/technical-documentation/records-layout/2010-zcta-record-layout.html
- 人口普查，美国社区调查 (ACS) 汇总文件，汇总文件文档, https://www.census.gov/programs-surveys/acs/technical-documentation/summary-file-documentation.html
- 人口普查 API 用户指南, https://www.census.gov/data/developers/guidance/api-user-guide.html
- 人口普查 API：/data/2010 及其子目录中的数据集, https://api.census.gov/data/2010.html
- 人口普查 API 发现工具,

## 附录 A：要查看第 24 章的内容，我们输入 .c24，如下所示

```
> .c24
function(i){
" 1  Chapter 24: Project: Census data
---------------------------------------
 1  tidycensus R package
 2  fips_code
 3  census_api_key() function
 4  Example #1: States' population
 5  Example #2: surname_race data set
 6  Example #3: Census SF1
 7  Example #4:
 8  Example #5:
 9  load_variables() function
10  censusVars.RData
11  .seachCensusVar() function
12  .searchSF1var() function
13  Python censusdata module
14  ACS: American Community Survey
15  MCNC SAS data sets
16  SAS tools
17  SF1: all
18  ACS: all
19  Videos
20  Links

Example #1:>.c24    # see the above list
Example #2:>.c24(1) # see the 1st explanation
```

## 练习

- 24.1 什么是 2010 年人口普查数据？
- 24.2 用户可以在哪些人口普查平台下载数据？
- 24.3 人口普查人口调查数据的频率是多少？
- 24.4 人口普查人口调查数据的最新年份是什么时候？
- 24.5 API 代表什么？人口普查 API 的用途是什么？我们可以从哪里获取人口普查 API？它是免费的吗？
- 24.6 使用人口普查数据，确定一两个好的主题。
- 24.7 ACS（与人口普查数据相关）是什么意思？
- 24.8 在 https://mcdc.missouri.edu/data/sf12010/Tools/，有许多 SAS 程序，如下所示。

| [PARENTDIR] 上级目录 | | | |
| :--- | :--- | :--- | :--- |
| [   ] agg_sf2010.sas | 2021-05-27 12:41 | 6.1K | |
| [   ] agg_sf2010_mocdslds2012.sas | 2021-05-27 12:41 | 7.0K | |
| [   ] agg_sf2010_uscdslds2012.sas | 2021-05-27 12:41 | 7.0K | |
| [   ] agg_sf2010_uscdsldspumas2012.sas | 2021-05-27 12:41 | 8.7K | |
| [   ] aggsf1_mocoregns.sas | 2021-05-27 12:41 | 6.1K | |

编写一个循环，分别用 R 和 Python 下载所有 SAS 程序。

- 24.9 基于 2000 年和 2010 年的人口普查数据，计算美国所有州的人口百分比变化。
- 24.10 使用以下 R 代码，我们可以访问一个 R 数据集。

```
> path<-"http://datayyy.com/data_R/"
> file<-"censusVars.RData"
> infile<-paste0(path,file)
> x<-get(load(url(infile)))
> dim(x)
[1] 523349       4
```

编写一个 R 程序来生成这样一个 R 数据集。[提示：使用 `load_variables()` 函数。]

- 24.11 查找 Python `censusdata` 模块中 `censusdata.exportcsv()` 函数的用法。
- 24.12 编写 R 和 Python 程序，生成对应的 R 和 Pickle 数据集。在 https://mcdc.missouri.edu/data/sf12010/Varlabs/PHCTLabels.txt，你可以获取输入文件（顶部部分如下所示）。

```
/* PCT1.AMERICAN INDIAN AND ALASKA NATIVE ALONE WITH ONE
   TRIBE REPORTED FOR SELECTED TRIBES [54] */
/* Universe: People who are American Indian and Alaska Native alone -
   total tribes tallied for people with one tribe only, and people
   with no tribe reported */
PCT1i1="   Total tribes tallied (300, A01-M38, M41-R98, S01-Z99):"
PCT1i2="   American Indian tribes, specified (A01-M38, T01-Z99):"
PCT1i3="      Apache (A09-A23)"
PCT1i4="      Arapaho (A24-A33)"
PCT1i5="      Blackfeet (A45-A50)"
PCT1i6="      Canadian and French American Indian (T01-V23)"
```

- 24.13 编写 R 和 Python 程序，生成对应的 R 和 Pickle 数据集。在 https://mcdc.missouri.edu/data/sf12010/Varlabs/PHCTRLabels.txt，你可以获取输入文件（顶部部分如下所示）。

```
/* PCT12A.SEX BY AGE (WHITE ALONE) [209] */
/* Universe:  People who are White alone */
PCT12Ai1="   Total:"
PCT12Ai2="      Male:"
PCT12Ai3="         Under 1 year"
PCT12Ai4="         1 year"
PCT12Ai5="         2 years"
PCT12Ai6="         3 years"
PCT12Ai7="         4 years"
```

- 24.14 编写 R 和 Python 程序，生成对应的 R 和 Pickle 数据集。对应的输入文本位于 https://mcdc.missouri.edu/data/sf12010/Varlabs/PHlabels.txt。顶部部分如下所示。

```
/* P1.TOTAL POPULATION [1] */
/* Universe:  Total population */
P1i1="    Total"

/* P2.URBAN AND RURAL [6](Urban/Rural Update only) */
/* Universe:  Total population */
P2i1="    Total:"
P2i2="      Urban:"
P2i3="        Inside urbanized areas"
P2i4="        Inside urban clusters"
P2i5="      Rural"
P2i6="        Not defined for this file"
```

- 24.15 在本章中，我们知道可以使用以下代码生成一个包含 18 个 SAS 数据集的列表。

```
path<-"https://mcdc.missouri.edu/cgi-bin/uexplore?/data/acs2019/"
file<-"base_tables_1yr"
infile<-paste0(path,file)
x<-readLines(infile)
a<-x[grep("sas7bdat",x)]
b<-gsub("^.*"","",a)
.x<-gsub(".sas7bdat.*","",b)
```

编写一个 R 程序来检索这 18 个 SAS 数据集，并将它们转换为对应的 R 数据集。

- 24.16 生成美国按年龄划分的人口的 R 和 Python 数据集。
步骤 1：访问 https://mcdc.missouri.edu/applications/population/by-age/。
步骤 2：选择一个年份，例如 2019 年。
步骤 3：选择所有州。
步骤 4：选择所有人口统计类别，如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_701_0.png)

步骤 5：点击“获取数据”
步骤 6：点击“导出数据到 Excel”

2019 年数据的顶部部分（28 列中的 14 列）如下所示。

![](img/0652452c78b72830466692f6bfd32d0d_702_0.png)

请注意，有些列名缺失。要添加它们，请参见步骤 4。

- 24.17 使用与上述问题相同的程序，生成从 1990 年到 2019 年的所有相关 R 数据集。然后生成两个合并的 R 和 Pickle 数据集。同样，数据源位于 https://mcdc.missouri.edu/applications/population/change/
- 24.18 编写 R 和 Python 程序，下载所有小区域财产指数。相关数据集的来源位于以下网站：https://mcdc.missouri.edu/data/saipe/。

## 链接

- 人口普查 API，SF1 变量列表，https://api.census.gov/data/2010/dec/sf1/variables.html
- 人口普查开发者数据集，https://www.census.gov/data/developers/data-sets.html
- 人口普查，2000 年人口普查中频繁出现的姓氏，https://www.census.gov/topics/population/genealogy/data/2000_surnames.html
- 人口普查，NAICS，https://www.census.gov/naics/?48967
- 人口普查网站，https://www.census.gov/
- CensusData 1.13 文档，https://jtleider.github.io/censusdata/
- 人口普查 SF1，https://www.census.gov/data/datasets/2010/dec/summary-file-1.html
- 人口普查，使用美国社区调查摘要文件：数据用户需要了解的内容，https://www.census.gov/programs-surveys/acs/guidance/handbooks/summary-file.html
- IPUMS NHGIS，隐私保护的 2010 年人口普查演示数据，https://www.nhgis.org/privacy-protected-demonstration-data
- MCDC，关于人口普查中收入衡量标准的一切，https://mcdc.missouri.edu/help/measures-of-income/
- MCDC 数据存档，https://mcdc.missouri.edu/data/
- MCDC 公共数据存档，https://mcdc.missouri.edu/applications/uexplore.html
- MCDC，人口普查 SF1 数据集，https://mcdc.missouri.edu/data/sf12010/Datasets.html
- MCDC，人口普查 SF1 变量列表，https://mcdc.missouri.edu/data/sf12010/Varlabs/
- 关于 ACS API 变量格式的说明，https://www.census.gov/data/developers/data-sets/acs-1year/notes-on-acs-api-variable-formats.html
- Python 模块，CensusData，从美国人口普查 API 下载数据，https://pypi.org/project/CensusData/
- 美国商务部，技术文档，摘要文件 1 2010 年 9 月发布 SF1/10-4 (RV) 2010 年人口普查，https://www.census.gov/prod/cen2010/doc/sf1.pdf