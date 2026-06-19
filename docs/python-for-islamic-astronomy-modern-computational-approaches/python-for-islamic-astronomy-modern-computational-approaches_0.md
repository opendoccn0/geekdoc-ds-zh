
![](img/cover.jpg)

![封面：《Python 与伊斯兰天文学》，由 Muhamad Syazwan Faid、Muhammad Syaoqi Nahwandi、Shahrin Ahmad 和 Mohd Saiful Anwar Mohd Nawawi 编辑，CRC Press 出版，CRC Press 是 Taylor & Francis Group, LLC 的旗下品牌](img/cover.jpg)iv

封面设计图片：Shutterstock

第一版于 2026 年出版

由 CRC Press 出版

地址：2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

以及由 CRC Press 出版

地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press 是 Taylor & Francis Group, LLC 的旗下品牌*

© 2026 Muhamad Syazwan Faid, Muhammad Syaoqi Nahwandi, Shahrin Ahmad, and Mohd Saiful Anwar Mohd Nawawi

我们已尽合理努力确保所发布数据和信息的可靠性，但作者和出版商无法对所有材料的有效性或其使用后果承担责任。作者和出版商已尽力追溯本出版物中所有复制材料的版权持有者，如果未获得以本形式出版的许可，我们向版权持有者致歉。如有任何版权材料未被确认，请来信告知，以便我们在未来的任何重印中予以更正。

除非美国版权法允许，否则本书的任何部分不得以任何形式（无论是电子、机械或其他方式，无论是现在已知或未来发明的，包括影印、缩微拍摄和录音）或任何信息存储或检索系统进行重印、复制、传播或利用，除非获得出版商的书面许可。

如需影印或以电子方式使用本作品的材料，请访问[www.copyright.com](http://www.copyright.com)或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923，电话：978-750-8400。对于 CCC 上未提供的作品，请联系[mpkbookspermissions@tandf.co.uk](http://mpkbookspermissions@tandf.co.uk)

*商标声明*：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

ISBN: 978-1-041-08261-3 (精装)

ISBN: 978-1-041-09243-8 (平装)

ISBN: 978-1-003-64912-0 (电子书)

DOI: [10.1201/9781003649120](http://doi.org/10.1201/9781003649120)

使用 Times 字体排版

由 Deanta Global Publishing Services, Chennai, India 制作

x

# 致谢

一切赞颂，全归真主，我们赞美祂的恩典，并蒙祂许可，我们得以成功完成此书。同样，蒙祂许可，我们获得了在旅途中经受考验和磨难所需的热情和精神力量。我们还要向在我们编写本书期间给予巨大帮助和支持的各方表示衷心的感谢。没有他们的帮助、合作和支持，我们可能无法走到这一步。最后，向所有直接或间接参与并为本研究做出贡献的各方，我们祈求真主赐福你们，并赐予你们最好的回报。感谢一切。

本研究得到了马来西亚敦胡先翁大学（UTHM）通过第一层级拨款（Q989）的支持。

1

# 1 伊斯兰天文学在穆斯林中的应用

DOI: [10.1201/9781003649120-1](https://doi.org/10.1201/9781003649120-1)

本书附有一个托管在 Google Colab 仓库中的交互式编码网站。读者可以探索用于伊斯兰天文学计算和演算的代码，观察其在 Colab 环境中的实现方式，并根据自己的变量和实际情况调整演示的代码。用户无需手动从本书重写代码；相反，他们可以直接从 Google Colab 仓库复制。重写代码常常导致错误，而错误越多，练习的乐趣就越少；相信我，我有亲身经历。该网站包含 6 个超链接，将用户引导至相应的章节。该网站可通过`bit.ly/pythonforislamicastronomy`访问，或使用图 1.1 中给出的二维码。

![](img/fig1.1.jpg)

**图 1.1** Google Colab 网站的二维码。返回正文。⏎

通过此链接，用户可以编辑代码。编辑后的代码将保存在用户自己的 Google Colab 副本中，不会影响原始代码。

伊斯兰天文学，也称为*‘ilm al-hay’ah*，指的是在伊斯兰世界内发展和实践的科学分支，主要研究天体及其运动，用于宗教、历法和导航目的（Ilyas, 1997）。这一研究领域将观测天文学与伊斯兰原则相结合，使其成为穆斯林至关重要的研究领域。伊斯兰天文学在历史上对多个领域做出了贡献，从计时和历法制定到导航和理解天象（Yusuf, 2010）。其重要性体现在它精确地影响着穆斯林的宗教义务和更广泛的科学知识。

伊斯兰天文学最实际的应用之一是确定每日五次礼拜（*Salah*）的确切时间，这依赖于太阳在天空中的位置。这确保了穆斯林每天在正确的时间进行礼拜（Abas et al., 2022）。在马来西亚，马来西亚伊斯兰发展部（JAKIM）每两年发布详细的礼拜时间表，使用天文算法计算并通过观测验证。像 JAKIM 的《天文年历》这样的工具允许用户参考特定区域的礼拜时间（Huda et al., 2014）。麦加的乌姆尔·库拉历法结合了天文数据和历史传统来设定礼拜时间和官方日程，这对于数百万朝觐和副朝的朝圣者尤为重要（Rubin, 2017）。英国穆斯林理事会为不同城市提供详细的礼拜时间表，针对爱丁堡等高纬度地区进行了调整，因为那里的日照模式使标准计算变得复杂（Ali, 2015）。

希吉来历是一种阴历，每个月份始于新月（*hilal*）的观测。这一确定对于确立斋月、开斋节和朝觐等关键伊斯兰事件的日期至关重要（Ilyas, 1984）。在穆斯林占多数的国家定期举行观月活动。例如，在印度尼西亚，宗教事务部协调全国范围的*rukyah*观测，例如在 Pelabuhan Ratu 天文台进行的观测，以验证斋月和其他重要月份的开始（Wahidi et al., 2019）。国家穆夫提办公室管理从 Bukit Agok 天文台等地进行的官方新月观测，并对斋月和开斋节的公告进行全国直播（Mohd Nawawi et al., 2024）。摩洛哥以使用*hisab*（天文计算）和*rukyah*相结合来确定伊斯兰月份而闻名，这常常导致其斋月开始日期与邻国不同（Lairgi, 2025）。



穆斯林在礼拜时必须面向麦加的克尔白。伊斯兰天文学提供了从地球上任何地点精确测定朝向（Qibla）方向的方法。历史上，人们使用星盘等仪器进行测定，而如今则借助数字罗盘和卫星技术（Faid, Nahwandi, 等，2022）。近年来，研究人员开展了一项针对清真寺礼拜空间的测量项目，以确保其根据最新的天文和地理空间数据准确朝向克尔白（Yildirim 等，2024）。作为伊斯兰世界最古老的大学之一，爱资哈尔清真寺在 1992 年根据新的天文勘测结果，纠正了可追溯至几个世纪前的朝向误差，重新校准了其朝向（Rabbat, 1996）。穆斯林社区经常使用智能手机应用程序（例如 Muslim Pro）和谷歌地球朝向服务，这些工具运用天文算法，可以从全国任何地方精确定位克尔白的方向（Schumm, 2020）。

伊斯兰教义强调观察和应对日食、月食等天象，这些是举行特殊礼拜的时机。伊斯兰天文学家能够精确计算和预测这些事件，使社区能够妥善进行礼拜（King, 1993）。在 2018 年 7 月 27 日的月全食期间，包括沙特阿拉伯和印度尼西亚在内的全球穆斯林社区举行了*月食礼拜*（Salat al-Khusuf）并组织了观测活动。印度尼西亚的 Bosscha 天文台等机构对事件进行了直播，将科学普及与宗教活动相结合（Izzuddin 等，2022）。在 2019 年的日环食期间，王国各地的清真寺举行了*日食礼拜*（Salat al-Kusuf），天文台则提供了直播报道，并解释了宗教实践与天文现象之间的联系（Elmhamdi 等，2024）。

在现代导航工具出现之前，伊斯兰天文学家基于天体发展出了复杂的导航技术。这对于穿越沙漠和海洋进行长途旅行的旅行者、朝圣者和海上商人尤为重要。在非洲、阿拉伯半岛和东南亚之间航行印度洋的穆斯林水手和商人，使用*卡马尔*（Kamal）等仪器（一种测量恒星高度的简单装置）来确定其位置和方向。几个世纪以来，这些知识对于促进贸易路线和朝圣之旅至关重要（Niri 等，2023）。穿越撒哈拉沙漠前往麦加的北非商队依赖天文观测，特别是北极星（Polaris），来在沙漠中保持路线。在奥斯曼帝国时期，海上探险家和舰队使用基于伊斯兰天文学的图表以及星盘和象限仪等仪器，在地中海和红海进行高效导航（Faid, Nawawi, 等，2022）。

# 2 为什么 Python 在伊斯兰天文学中很重要

DOI: [10.1201/9781003649120-2](https://doi.org/10.1201/9781003649120-2)

Python 是一种广泛使用的、解释型的、面向对象的、具有动态语义的高级编程语言，专为通用编程而设计。它无处不在，许多人每天都在使用由 Python 驱动的设备，无论他们是否意识到。Python 由 Guido van Rossum 创建，于 1991 年 2 月 20 日首次发布。虽然你可能知道 python 是一种大蛇，但 Python 编程语言的名字实际上源自一个名为“蒙提·派森的飞行马戏团”（Monty Python's Flying Circus）的 BBC 老电视喜剧小品系列（Mehare 等，2023）。Python 的一个伟大之处在于它真正是一个人的作品。通常，新的编程语言是由雇佣了许多专业人士的大型公司开发和发布的，并且由于版权法规，很难提及参与此类项目的任何个人。Python 是个例外（Faid, Mohd Nawawi, 等，2024）。

当然，Guido van Rossum 并没有独自开发和扩展 Python 的所有组件。Python 在全球范围内的迅速传播是成千上万（通常是匿名的）程序员、测试员、用户（其中大多数不是 IT 专家）和爱好者持续工作的结果，但必须指出的是，最初的构想（Python 萌芽的种子）来自一个人——Guido（Ozgur 等，2021）。Python 由 Python 软件基金会维护，这是一个致力于开发、改进、扩展和普及 Python 语言及其环境的组织和社区。有数十亿行用 Python 编写的代码，这意味着几乎无限的代码重用和从精心设计的示例中学习的机会。此外，还有一个庞大且高度活跃的 Python 社区，总是乐于提供帮助（Faid, Nawawi, Saadon, 等，2023）。

有几个因素使 Python 非常适合学习：

*   它易于学习——学习 Python 所需的时间比许多其他语言短，这意味着你可以更快地开始真正的编程。

*   它易于用于编写新软件——通常，使用 Python 编写代码会更快。

*   它易于获取、安装和使用——Python 是免费的、开源的、跨平台的；并非所有语言都能做到这一点。

编程技能为你在几乎任何行业的职业生涯做好准备，如果你想追求更高级、更高薪的软件开发和工程职位，编程技能是必不可少的。Python 是一门比其他语言更能打开更多大门的编程语言。拥有扎实的 Python 知识，你可以在各种工作和行业中工作。而且，你对 Python 理解得越深，在 21 世纪你能做的事情就越多。即使你工作不需要它，你也会发现了解它很有用（Blank & Deb, 2020）。

Python 是一门非常适合科学的语言，尤其是在天文学领域。各种包如`NumPy`、`SciPy`、`Scikit-Image`和`Astropy`（仅举几例）都是 Python 适用于天文学的绝佳例证，并且有许多用例。[NumPy、Astropy 和 SciPy 是 NumFOCUS 财政赞助的项目；Scikit-Image 是一个附属项目。]这些工具使得在各种天文项目中使用 Python 变得更加容易。

例如，运营甚大望远镜（VLT）的欧洲南方天文台（ESO）在其网站上提供数据下载。你可以访问[www.eso.org/UserPortal](http://www.eso.org/UserPortal)并为其门户创建用户名。如果你正在寻找 SPHERE 仪器的数据，你可以下载任何具有系外行星或原行星盘的近邻恒星的完整数据集。对于任何 Python 爱好者来说，处理这些数据并从噪声中让隐藏的行星或盘显现出来，都是一个极好且引人入胜的项目（Rhodes, 2011）。

通过结合使用`NumPy`、`SciPy`、`Astropy`、`Scikit-Image`等提供的工具，加上一点耐心和毅力，就有可能分析大量可用的天文数据，产生一些令人惊叹的结果。Python 在伊斯兰天文学中扮演着重要角色，特别是在确定礼拜时间、朝向（Qibla）方向以及希吉拉历月份的开始方面。这些方面是伊斯兰天文学的核心讨论内容。

## 礼拜时间计算



礼拜时间的确定涉及以太阳位置为参考，来测量每次礼拜的开始和结束时间。太阳过中天后的位置用于确定祖赫尔（Zuhr）礼拜，太阳的影子用于确定阿苏尔（Asr）礼拜，日出和日落用于确定麦格里布（Maghrib）和舒鲁克（Syuruk）礼拜，而地平线以下的太阳光线则用于确定法吉尔（Fajr）和伊沙（Isha）礼拜（Faid 等人，2019）。Python 及其 NumPy、SciPy 和 Astropy 等库可用于精确计算太阳位置，这对于确定准确的礼拜时间至关重要（Faid 等人，2021）。

## 朝向（Qibla）方向的确定

朝向方向的确定需要精确的纬度和经度读数。历史上，伊斯兰学者利用太阳位置和日食来确定这些坐标（Faid, Husien 等人，2016）。如今，GPS 提供了纬度和经度，但测量员和天文学家仍然需要太阳位置数据来获取方位角方向。Python 可用于精确计算方位角，综合考虑纬度、经度和太阳位置，这对于确保朝向方向的正确性至关重要（Amin, 2018）。

## 希吉来历（Hijri）月份的开始

伊斯兰月份的开始取决于新月的可见性（Shariff 等人，2016）。月亮的可见性取决于其相对于太阳的位置，由于月亮运动更快且更动态，受到太阳和地球引力的影响，其相关计算比太阳的计算更为复杂。Python 通过使用 Astropy 等库，可以精确计算月亮的位置，这对于确定新月以及希吉来历月份的开始至关重要（Muztaba 等人，2023）。

# 3 计算精确性的重要性

DOI: [10.1201/9781003649120-3](https://doi.org/10.1201/9781003649120-3)

计算太阳和月亮位置的精确度直接影响礼拜时间、朝向方向以及新月可见性的确定。如果这些计算不准确，可能导致礼拜时间、朝向方向或伊斯兰月份的开始出现错误。因此，权威机构使用精确的计算至关重要。马来西亚的 JAKIM、JUPEM 和各州穆夫提局等公共机构负责提供公众所依赖的准确数据（Shariff 等人，2017）。例如，清真寺和祈祷室的朝向必须经过官方测量员和穆夫提局的认证，以确保当地穆斯林社区使用的方向是准确的。同样，礼拜时间表和年度希吉来历日历的发布涉及精确计算，通常在发布前会经过州天文学委员会的审核（Faid, Shariff 等人，2016）。

作为公众，我们无需自行承担进行这些精确计算的负担。相反，我们被鼓励依赖权威来源获取准确信息。然而，提高公众对伊斯兰天文学计算的认识和理解，可以增进对这一知识的欣赏，并减少困惑和错误信息的传播（Faid 等人，2018）。通过在伊斯兰天文学中使用 Python，我们可以利用其强大功能进行精确高效的计算，确保与时间和方向相关的伊斯兰实践得到正确和一致的遵守（Faid 等人，2025）。伊斯兰天文学的精确性是一个极其关键的方面，特别是在确定新的希吉来历月份时（Syazwan Faid 等人，2025）。这是由于几个因素直接影响穆斯林的宗教实践，以及更广泛的社会和经济影响（Wahyuni 等人，2022）。

## 宗教实践的准确确定

新希吉来历月份的确定至关重要，因为它设定了伊斯兰历法中关键事件的日期，如斋月的开始、开斋节和古尔邦节。确定希吉来历月份的精确性确保了斋戒和节日礼拜等实践在正确的日子进行。即使月亮位置出现小至 0.5 度的偏差，也可能导致日期确定的差异，从而可能在社区内引起混乱（Adegoke, 2013, 2017）。

### 社会和经济影响

确定希吉来历月份的错误可能导致穆斯林之间的误解，特别是在宗教日期在社会和经济规划中扮演重要角色的社会中。例如，开斋节日期的变动会影响假期规划、节日准备以及相关经济活动等多个方面（Mohd Nawawi 等人，2024）。

## 现代技术和计算的重要性

使用现代技术，如 Python 编程和先进的天文工具，可以在确定希吉来历月份时进行更精确和一致的计算。这些计算涉及各种天文因素，如月亮、太阳和地球的位置，以及其他可能影响新月可见性的因素，如天气条件和地形（Junaidi, 2022）。通过采用先进的算法和精确的数学计算，确定希吉来历月份时出错的可能性大大降低。这种精确性对于确保全球穆斯林能够充满信心地实践他们的信仰，确信他们所遵循的日期是正确和有效的至关重要（Gharaybeh, 2025）。

## 计算的复杂性

计算新希吉来历月份的过程非常复杂，涉及数百个数学公式和数千个变量。必须仔细计算每一个方面，以确保结果的准确性。例如，月亮的高度角、月亮与太阳之间的距离、日落和月落的时间等因素都在这些计算中起着关键作用。这些计算中的任何错误都可能导致日期确定错误，这不仅影响宗教实践，还可能在穆斯林中引起混乱和分裂（Faid, Shariff 等人，2024; Meeus, 1991）。因此，伊斯兰天文学的精确性不仅对于维护宗教实践和仪式的正确性是必要的，而且对于确保社区内的社会和谐与稳定也是必要的（Faid, Nawawi 等人，2024）。通过利用技术和精确的科学方法，穆斯林可以更有信心地实践他们的宗教活动，并与他们的信仰教义保持一致。随着技术的进步，天文计算软件和编程算法的使用极大地促进了这一过程，确保每次计算都准确高效地完成。然而，即使有技术的帮助，仍然需要专业知识和对伊斯兰天文学的深入了解，以确保确定新希吉来历月份的准确性（Rasyid 等人，2024）。

Python 可以用于以高效和精确的方式建模和可视化天文数据。以下是 Python 在伊斯兰天文学（Falak）领域的一些具体应用。

## 新月位置的计算与可视化



Python 可用于精确计算每晚月亮的位置。通过应用精确的天文公式，可以确定新月可见的时间和地点。Python 还允许我们以图形或地图的形式绘制月亮的运动轨迹，使天文学家更容易预测和确认新月的可见性。这对于确定希吉拉历月份的开始以及斋月和开斋节等伊斯兰节日至关重要（Rasyid 等人，2023）。10

## 礼拜时间的计算与可视化

Python 可用于根据太阳位置计算礼拜时间。通过输入地理位置数据，Python 可以计算日出、太阳正午、日落以及其他确定礼拜时间所需的关键时刻。此外，Python 可以绘制一天中太阳的位置和天空亮度变化。这有助于天文学家和公众了解全年礼拜时间的变化，包括因季节变化和地理位置不同而产生的差异（Razzak, 2024）。

## 朝向（Qibla）的计算

Python 可用于计算太阳影子的轨迹以确定朝向。通过计算特定时间的太阳位置，我们可以确定影子的方向，从而指示准确的朝向。这对于确保礼拜方向正确特别有用，尤其是在可能没有视觉指引的地方。Python 可以生成显示世界各地不同地点朝向的地图或图表（Asrin 等人，2018）。通过使用 Python，我们可以简化并加速那些如果手动完成将需要大量时间和精力的计算过程。Python 不仅简化了计算过程，还确保了结果的准确性和可靠性。这使得 Python 成为伊斯兰天文学（Falak）乃至整个伊斯兰天文学领域中不可或缺的工具（Al-Rajab 等人，2023；Loucif 等人，2024）。

# 4 为天文计算设置 Python

DOI: [10.1201/9781003649120-4](https://doi.org/10.1201/9781003649120-4)

## Python 入门

Google Colaboratory，通常称为 Google Colab，是 Google 提供的一项免费云平台，允许用户通过浏览器编写和执行 Python 代码。它因其简洁性、强大功能以及与 Google Drive 的无缝集成而深受数据科学家、教育工作者和研究人员的欢迎。无需安装，只需一个 Google 账户即可。

使用 Google Colab，你可以：

*   即时编写和运行 Python 代码。

*   使用预装的科学库，如 NumPy、Pandas、Matplotlib 等。

*   与他人实时协作。

*   通过 Google Drive 轻松保存和共享笔记本。

这使其成为使用 Python 计算伊斯兰天文学相关事项等项目的便捷工具。12

## 在 Google Colab 中使用 Python 进行礼拜时间计算

你可以使用 Google Colab 运行基于天文数据和地理坐标计算礼拜时间的 Python 脚本。以下是入门方法：

*   **步骤 1：访问 Google Colab**

*   前往 [`colab.research.google.com`](https://colab.research.google.com)。你需要使用你的 Google 账户登录。

*   **步骤 2：创建新笔记本**

    *   点击 **“文件” > “新建笔记本”**。

    *   一个带有 Python 环境的新笔记本将在你的浏览器中打开。

*   **步骤 3：安装依赖项或库并开始编码！**

## Python 操作基础

Python 可以像科学计算器一样处理基本算术。以下是关键操作：

### 加法

```
a = 10
b = 5
result = a + b
print(result) # 输出：15
```

### 减法

```
a = 10
b = 5
result = a − b
print(result) # 输出：513
```

### 乘法

```
a = 10
b = 5
result = a * b
print(result) # 输出：50
```

### 除法

```
a = 10
b = 5
result = a / b
print(result) # 输出：2.0
```

### 整数除法

```
a = 10
b = 3
result = a // b
print(result) # 输出：3
```

### 取模

```
a = 10
b = 3
result = a % b
print(result) # 输出：1
```

### 幂运算

```
a = 2
b = 3
result = a ** b
print(result) # 输出：8
```

要使用三角函数，我们需要导入 `math` 模块。Python 的 `math` 函数以**弧度**为单位工作，而不是度数。14

### 导入 Math 模块

```
import math
```

### 将度数转换为弧度

```
degrees = 90
radians = math.radians(degrees)
print(radians) # 输出：1.5707963267948966
```

### 三角函数

#### 正弦 (sin)

```
angle = 30
result = math.sin(math.radians(angle))
print(result) # 输出：0.49999999999999994
```

#### 余弦 (cos)

```
angle = 60
result = math.cos(math.radians(angle))
print(result) # 输出：0.5000000000000001
```

#### 正切 (tan)

```
angle = 45
result = math.tan(math.radians(angle))
print(result) # 输出：0.9999999999999999
```

### 反正切 (Arctangent/atan)

`atan()` 函数返回其正切值为给定数字的角度（以**弧度**为单位）。要将其转换为度数，请使用 `math.degrees()`：

```
x = 1 # tan(angle) = 1
angle_rad = math.atan(x)
angle_deg = math.degrees(angle_rad)
print(angle_rad) # 输出：0.7853981633974483 (弧度)
print(angle_deg) # 输出：45.0 (度数)15
```

这在三角形计算、天文学和物理学中根据已知边比确定角度时特别有用。

## Python 中的基本条件语句

条件语句允许你的程序根据特定条件做出决策。这在几乎所有实际应用中都很有用。

### if 语句

`if` 语句仅在指定条件为真时执行代码块。

```
temperature = 30
if temperature > 25:
    print("It's a hot day.")
```

### else 语句

当 `if` 条件为假时，`else` 代码块运行。

```
temperature = 20
if temperature > 25:
    print("It's a hot day.")
else:
    print("It's a nice day.")
```

### 在条件中使用 or

`or` 关键字检查多个条件中**至少有一个**为真。

```
day = "Sunday"
is_holiday = True
```

```
if day == "Sunday" or is_holiday:
    print("You can rest today.")
else:
    print("It's a working day.")16
```

### 综合示例

这是一个实际风格的示例：

```
score = 80
if score >= 90:
    print("Excellent")
elif score >= 70:
    print("Good job")
else:
    print("Keep trying")
```

#### 解释

*   如果分数大于或等于 90 → 打印 **“Excellent”**

*   如果分数大于或等于 70（但小于 90） → 打印 **“Good job”**

*   如果分数小于 70 → 打印 **“Keep trying”**

#### 输出

```
Good job
```

#### 另一个使用 or 的示例

```
score = 60
if score < 70 or score > 100:
    print("Score needs review")
else:
    print("Score is acceptable")
```

#### 输出

```
Score needs review
```

这些基本控制结构使你的 Python 程序能够做出决策并对不同的输入做出反应。这展示了 Python 如何按顺序检查条件。它在第一个为 `True` 的条件处停止。这些 `if`、`else` 和 `or` 语句赋予你的 Python 程序逻辑，使其能够根据输入或条件表现出不同的行为。这在自动化、数据过滤、模拟等方面至关重要。17

### Python 中的 print()

`print()` 函数用于在屏幕上显示信息或输出。它是 Python 编程中最基本和最常用的函数之一。

```
print("Welcome to the world of Python!")
```

#### 输出

```
Welcome to the world of Python!
```

你也可以打印数字或计算结果：

```
print(5 + 3)
```

#### 输出

```
8
```



# Python 基础与实用工具

## 格式化字符串 (f-strings)

`print()` 函数对于检查值、调试和与用户交互至关重要。有时，你希望打印包含变量值的句子，例如一个人的姓名或年龄。在 Python 中，使用格式化字符串（也称为 f-strings）可以更轻松、更简洁地实现这一点。

```python
name = "Aminah"
age = 18
print(f"My name is {name} and I am {age} years old.")
```

#### 输出

```
My name is Aminah and I am 18 years old.
```

在这个例子中，引号前的 `f` 告诉 Python 将该字符串视为**格式化字符串**。在花括号 `{}` 内，Python 将插入变量的值。你甚至可以包含计算：

```python
length = 5
width = 3
print(f"The area is {length * width} square units.")
```

#### 输出

```
The area is 15 square units.
```

格式化字符串使你的代码更短、更清晰、更易于理解，尤其是在组合文本和值时。有时你希望控制显示的小数位数。你可以使用格式说明符，如 `:.2f` 来四舍五入到 2 位小数。

```python
azimuth_kiblat = 292.347182
print(f"Azimuth Kiblat: {azimuth_kiblat:.2f}")
```

#### 输出

```
Azimuth Kiblat: 292.35
```

在 `{azimuth_kiblat:.2f}` 中：

*   `:` 开始格式化
*   `.2f` 表示**浮点格式**下的**2 位小数**

这在数学、地理和科学应用中非常有用。

## 将十进制度转换为度、分、秒

在许多领域，如地理、测量和导航中，角度通常不仅以十进制度（例如 292.35°）表示，还以更传统的格式表示：度、分、秒（DMS）。虽然十进制度更易于计算，但 DMS 格式更易读，通常用于 GPS 坐标、导航系统和官方土地记录。

给定一个十进制度值：

1.  **度**：十进制度的整数部分
2.  **分**：将小数部分乘以 60，然后取整数部分
3.  **秒**：将剩余的小数部分再次乘以 60

### 示例：将 292.35° 转换为 DMS

1.  **度** = 292
2.  **小数部分** = 0.35
3.  **分** = 0.35 × 60 = 21.0 → **21 分**
4.  **秒** = 0.0 × 60 = 0 → **0 秒**

#### 最终答案

292.35° = 292° 21′ 0″

以下是一个执行此转换的 Python 脚本：

```python
decimal_degree = 292.35

# 步骤 1：获取整数度
degrees = int(decimal_degree)
# 步骤 2：获取小数部分并转换为分
decimal_part = decimal_degree - degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)

# 步骤 3：将分的小数部分转换为秒
seconds = round((minutes_total - minutes) * 60)

print(f"{decimal_degree}° = {degrees}° {minutes}′ {seconds}″")
```

#### 输出

```
292.35° = 292° 21′ 0″
```

此方法对于以标准化、人类友好的格式显示位置和角度非常有用。

## 使用 pip 安装 Python 包

当你开始编写 Python 程序时，你经常需要使用 Python 默认未包含的额外工具、库或框架。这些工具称为包。Python 提供了一个强大的命令行工具 `pip`，帮助你轻松安装和管理这些包。

### 什么是 pip？

`pip` 代表 “Pip Installs Packages”。它是 Python 的官方包安装程序。

使用 `pip`，你可以：

*   安装新的 Python 库（如 `numpy`、`matplotlib`、`flask`）
*   升级包
*   卸载包
*   检查已安装的包

### 使用 pip 安装包

你可以使用以下简单命令从互联网安装 Python 包：

```bash
pip install package_name
```

### 示例

要安装用于 HTTP 的流行包 `requests`：

```bash
pip install requests
```

### 列出已安装的包

要查看当前安装的所有包：

```bash
pip list
```

这将显示每个包的名称和版本。`pip` 是一个用于安装和管理 Python 包的工具。你可以使用简单的命令轻松安装、升级和删除包。`pip` 连接到 Python 包索引（PyPI）以从互联网下载包。学习使用 `pip` 对于处理实际的 Python 项目至关重要。

## 使用 Python 的 datetime 模块处理日期和时间

在许多实际程序中，特别是涉及日志、日志记录、天文事件或调度的程序，你需要处理日期和时间。Python 通过一个名为 `datetime` 的内置模块使这变得容易。

`datetime` 模块允许你：

*   创建和操作日期和时间
*   提取日、月、年、小时、分钟等
*   执行日期算术（例如，添加天数、减去日期）
*   将日期格式化为可读的字符串

### 导入 datetime 模块

要使用 `datetime` 功能，你首先需要**导入它**：

```python
from datetime import datetime
```

此行从 `datetime` 模块导入 `datetime` 类。

### 创建特定日期

你可以使用 `datetime()` 构造函数定义日期和时间：

```python
date = datetime(2024, 1, 14)
```

这创建了一个表示以下内容的 `datetime` 对象：

*   **年**：2024
*   **月**：一月（1）
*   **日**：14

如果未指定，默认情况下时间设置为午夜（00:00:00）。

你也可以包含时间：

```python
date = datetime(2024, 1, 14, 15, 30)
```

这意味着 2024 年 1 月 14 日，下午 3:30。

### 访问日期组件

创建 `datetime` 对象后，你可以访问它的部分：

```python
print(date.year)  # 2024
print(date.month)  # 1
print(date.day)  # 14
```

你也可以获取**星期几**或**一年中的第几天**：

```python
print(date.weekday())  # 6（星期日；星期一是 0）
print(date.timetuple().tm_yday)  # 14（一年中的第 14 天）
```

### 为什么这很有用？

准确处理日期和时间在以下方面至关重要：

*   天文计算（如 Qibla 方向）
*   在应用程序中记录时间戳
*   调度任务或发送提醒
*   管理日历事件

### 循环

编程中的**循环**用于在**某个条件为真**时重复一组指令。当我们想要以下操作时，循环很有用：

*   重复任务多次
*   搜索值
*   模拟连续或基于时间的过程

Python 提供两种主要类型的循环：

*   `for` 循环 – 当你知道想要重复多少次时使用
*   `while` 循环 – 当你想要重复**直到**满足条件时使用

`while` 循环在条件为真时**持续执行**其内部的代码。

```python
while condition:
    # 做一些事情
# 如果条件变为假，循环停止。
```

### 示例 1：简单计数器

```python
count = 0
while count < 5:
    print("Counting:", count)
    count += 1
```

输出：
```
Counting: 0
Counting: 1
Counting: 2
Counting: 3
Counting: 4
```

### 为什么使用 while？

在以下情况下使用 `while`：

*   你不知道循环应该运行多少次。
*   你正在等待条件变为真。

### 示例

编写一个循环，打印数字直到该数字的平方大于 100。

```python
n = 1
while True:
    print(n)
    if n * n > 100:
        break
    n += 1
```

#### 总结

*   `while` 循环非常适合**未知重复次数**的条件。
*   始终确保有办法**退出循环**。
*   它们对于模拟、天文计算和基于搜索的问题很有用。

## 使用 Skyfield



Skyfield 是一个 Python 库，旨在计算恒星、行星和绕地球运行的卫星的位置。其计算结果预计与美国海军天文台及其《天文年历》生成的位置在 0.0005 角秒（半毫角秒，或 mas）内保持一致。Skyfield 完全用纯 Python 编写，无需任何编译即可安装，使其适用于各种 Python 环境。它支持 Python 2.6、2.7 和 3 版本，NumPy 是其唯一的二进制依赖项。NumPy 是 Python 科学计算的基础包，其向量运算使 Skyfield 高效运行。在 Skyfield 开发之前，使用的是一个名为 PyEphem 的旧版本。Skyfield 建立在 PyEphem 的功能之上，提供了更精确和现代的天文计算（Faid, Mohd Nawawi, et al., 2023; Faid, Nawawi, & Saadon, 2023; Faid, Nawawi, Wahab, et al., 2023）。

PyEphem 使用源自 Jean Meeus 的 *天文算法* 的流行天文计算技术，例如 IAU 1980 地球章动模型和 VSOP87 行星理论。这些技术仍被世界各地的各种权威机构采用（Holwerda et al., 2016）。PyEphem 提供高达 1 角秒的精度，足以计算月球和太阳数据。然而，对于新项目，应优先考虑 Skyfield 库而非 PyEphem。其现代设计鼓励更好的 Python 编码实践，并利用 NumPy 加速计算。PyEphem 对 C 库的依赖常常导致令人沮丧的安装问题。如果 Python 包索引（PyPI）没有为你的系统提供 wheel 文件，你需要一个 C 编译器和 Python 开发环境来安装 PyEphem。

PyEphem 的另一个缺点是其角度单位的处理方式，这可能会令人困惑。该库试图通过将字符串输入（如 '1.23'）解释为赤纬度数（或在设置赤经时解释为小时）来显得聪明，但浮点输入（如 1.23）则被假定为弧度。PyEphem 返回的角度增加了这种困惑：打印时，它们以度为单位显示，但对它们进行算术运算时，会发现它们是以弧度为单位的。这导致了显著的混淆，并使代码更难阅读，但修复它会破坏依赖 PyEphem 的现有程序。此外，PyEphem 的 `compute()` 方法就地修改其对象，而不是返回结果。虽然这反映了底层 C 库的运作方式，但它使得在列表推导式中使用 `compute()` 变得困难，最终你会得到一个 `None` 对象的列表。因此，在这种情况下，将使用 Skyfield 来计算月球和太阳数据。Skyfield 的优势，如现代设计、与 Python 的更好集成以及易用性，使其成为当代项目中进行天文计算的更优选择。Skyfield 是一个现代 Python 库，它使得使用来自美国宇航局喷气推进实验室（JPL）的高精度数据计算行星和其他天体的位置变得容易。本指南解释了如何安装和使用 **DE440s 星历表**，其中包含太阳系的位置数据。

### 步骤 1：安装 Skyfield 库

首先，在 Google Colab 或 Jupyter Notebook 中安装 Skyfield 库。在一个新单元格中，输入以下内容并按 **Shift + Enter**：

```
!pip install skyfield
```

这将安装核心 Skyfield 库，这是进行天文计算所必需的。

### 步骤 2：了解什么是星历表

**星历表** 是一个表格或数据集，它提供天体在固定时间间隔的位置。Skyfield 使用 NASA JPL 发布的星历表来计算行星和月球的精确位置。在本例中，我们将使用 **DE440s**，这是一个紧凑但高精度的星历表，适用于许多应用。

### 步骤 3：加载星历表 DE440s

接下来，我们将使用 Skyfield 加载 DE440s 星历表。在一个新单元格中输入以下代码：

```
from skyfield.api import load
# 加载时间尺度
ts = load.timescale()
# 从互联网加载星历表数据 (DE440s)
planets = load('de440s.bsp')
```

`load.timescale()` 准备计算中使用的时间系统。`load('de440s.bsp')` 下载并加载 DE440s 星历表文件。此文件将在你第一次运行代码时从互联网下载。请确保你的网络连接稳定。

### 步骤 4：验证加载成功

星历表文件下载后，Skyfield 会将其存储在本地（或在 Colab 会话中临时存储）。如果成功，将不会显示错误，你现在可以像这样访问行星位置：

```
earth = planets['earth']
mars = planets['mars']
```

# 5 使用 Python 计算朝向（Qiblah）

DOI: [10.1201/9781003649120-5](https://doi.org/10.1201/9781003649120-5)

朝向（Qibla）方向的计算基于三个位置点。第一个是克尔白（Kaaba）的位置，位于北纬 21.4225，东经 39.8262。第二个位置是观测者的计算位置。第三个点是北极，它作为克尔白与计算位置之间角度的轴。因此，从计算位置指向克尔白的朝向方向公式为，

*Δ**λ* = (*λ*[*L**o**c**a**t**i**o**n*] − *λ*[*K**a**a**b**a**h*])公式 5.1

∆λ 是计算从克尔白经度到位于东经的地点经度的距离的公式，可以通过计算两个经度值的差值得出。然后，

A = sin *Δ**λ*公式 5.2

B=cos (*φ*[*L**o**c**a**t**i**o**n*]) × tan (*φ*[*K**a**a**b**a**h*])公式 5.3

C=sin *φ*[*L**o**c**a**t**i**o**n*] × cos *Δ**λ*公式 5.4

$$\text{D} = \frac{A}{\left( {B - C} \right)}$$公式 5.5

然后使用以下公式计算朝向方向（*θ*），

*θ* = *T**a**n*^(−1)(*D*)公式 5.6

上述朝向计算公式仅适用于东南亚地区。这是因为计算 (∆λ) 的公式仅考虑了地点位于东经且其值大于克尔白经度的情况。为了使朝向方向的计算公式能够用于所有东经和西经地点，从克尔白经度到地点经度的距离 (∆λ) 使用以下公式计算：

*d**e**v* = *a**b**s* (*λ*[*L**o**c**a**t**i**o**n*] − *λ*[*K**a**a**b**a**h*])公式 5.7

$$\text{Distance}\,\text{between}\,\text{Longitude,}\,\Delta\lambda = \left\{ \begin{matrix} {360 - dev,\, if\, dev > 180} \\ {dev,\, if\, dev \leq 180} \end{matrix} \right.$$公式 5.8

公式中地点经度的值，如果地点在东经则为正，如果地点在西经则为负。

在通用朝向方向计算中，朝向方向（*θ*）的参考值并不总是从北向西。然而，它可能根据朝向方向值（*θ*）和地点经度（*λ*[*l**o**c**a**t**i**o**n*]）而变化。要确定朝向方向的参考，请使用以下规定：



## 朝向计算

### 练习 1

确定槟城的朝向方向，其地理纬度为北纬 5.2632 度，东经 100.4846 度。克尔白的地理纬度为北纬 21.4225 度，东经 39.8262 度。首先，确定变量，用 Python 表示为：

```python
φ_Location = 5.2632
λ_Location = 100.4846
φ_Kaabah = 21.4225
λ_Kaabah = 39.8262
Difference_Longitude = (λ_Location−λ_Kaabah )
```

其次，执行计算。使用上述公式，计算可以用 Python 写成

在 Python 中，表示为

```python
import math
A = math.sin(math.radians(abs(Difference_Longitude)))
```

要确认 `A` 的结果，在 Python 中写为

```python
print(A)
0.8717137230643722
```

接下来，计算 `B` 到 `D`，在 Python 中表示为：

```python
B = math.cos(math.radians(φ_Location))*math.tan(math.radians(φ_Kaabah))30
print(B)
0.3906945822201198
C = math.sin(math.radians(φ_Location))*math.cos(math.radians(Difference_Longitude))
print(C)
0.0449496276198435
D = A/((B−C))
print(D)
2.5212623104570837
```

朝向方向 `θ` 在 Python 中计算为

```python
θ = math.degrees(math.atan(D))
print(θ)
68.36540021170762
```

朝向方向并不一定直接对应基于磁罗盘的朝向方位角。我们的手机基于磁罗盘的参考来确定方位角。因此，需要增加一个小的计算来确定朝向的方位角。首先，根据公式 5.8 修正经度差，在 Python 中表示为：

```python
#Determine the Azimuth of the Qibla
if Difference_Longitude > 180:
    delta_λ = 360 − Difference_Longitude
else:
    delta_λ = Difference_Longitude
print(delta_λ )
60.6584
```

然后，确定以克尔白为中心的象限，用户地理坐标所在的象限，在 Python 中：

```python
if θ > 0:
    if λ_Location > λ_Kaabah:
        quadrant = “UB” # Utara Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = “UT” # Utara Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = “UB”
        else:
            quadrant = “UT”31
elif θ < 0:
    if λ_Location > λ_Kaabah:
        quadrant = “SB” # Selatan Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = “ST” # Selatan Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = “SB”
        else:
            quadrant = “ST”
print(quadrant)
UB
```

如果象限是 `UB`，在马来语中意为 Utara-Barat，或英语中的 Northwest。这意味着朝向的方位角位于计算位置的西北方向。要将朝向方向转换为朝向方位角，在 Python 中写为

```python
if quadrant == “UB”:
    azimuth_kiblat = 360 − θ
elif quadrant == “SB”:
    azimuth_kiblat = 180 − θ
elif quadrant == “UT”:
    azimuth_kiblat = θ
elif quadrant == “ST”:
    azimuth_kiblat = 180 + θ
print(azimuth_kiblat)
291.63459978829235
```

因此，朝向的方位角为 291.63 度。要将结果转换为度分秒格式，

```python
# To Convert in Degree Form
degrees = int(azimuth_kiblat)
decimal_part = azimuth_kiblat − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
# Step 3: Convert the decimal part of minutes to seconds
seconds = round((minutes_total − minutes) * 60)
print(f”{azimuth_kiblat}° = {degrees}° {minutes}′ {seconds}″”)
291.63459978829235° = 291° 38′ 5″32
```

最后，以文本形式打印结果

```python
print(f’The azimuth of the Qibla for Location with coordinates {φ_Location} N Latitude, {λ_Location} Longitude, is {azimuth_kiblat:0.2f}’)
The azimuth of the Qibla for Location with coordinates 5.2632 Latitude, 100.4846 Longitude, is 291.63
```

### 练习 2

确定一个地理纬度为南纬 1.21 度，东经 108.411 度的地点的朝向方向。使用 Google Colab 网站上的代码生成方位角。

### 练习 3

确定爱丁堡市的朝向方向，其地理纬度为北纬 55.9533°，西经 3.1883°。此练习在 Google Colab 网站上不可用，这意味着你需要根据提供的示例自行编写代码。

### 练习 4

计算萨摩亚阿皮亚市的朝向方位角，其地理纬度为南纬 13.833 度，地理经度为西经 171.75 度。

### 练习 5

计算美国华盛顿特区的朝向方位角，其地理纬度为北纬 38.904722 度，地理经度为西经 77.016389 度。

33

# 6 Istiwa’ A’zam 与 Rashdul Qibla

DOI: [10.1201/9781003649120-6](https://doi.org/10.1201/9781003649120-6)

Istiwa’ A‘zam 指的是太阳直射麦加克尔白上方的天文事件。在此时刻，地球上任何地方的任何垂直物体的影子都直接指向远离克尔白的方向，这使其成为确定朝向（礼拜方向）最准确的方法之一。与基于罗盘的朝向方法不同，此现象不受地球磁场影响，因此尤其可靠。

Istiwa’ A‘zam 每年发生两次，当太阳的视路径精确穿过克尔白所在的纬度时，大约在 5 月 28 日和 7 月 15 日。在这些日期，太阳直接经过克尔白正上方，时间约为沙特时间中午 12:16。

在 Istiwa’ A‘zam 时刻：太阳直射克尔白上方。一根垂直的棍子或物体会投下影子，该影子正好指向朝向的相反方向。这种方法不受磁干扰影响，不像罗盘。因此，在这些日期，影子提供了一种自然、准确的朝向方向，尤其适用于没有现代工具的清真寺或住宅。

然而，由于 Istiwa’ A‘zam 每年只发生两次，对于日常或长期的朝向对齐并不总是实用。因此，穆斯林使用 Rashdul Qibla，它指的是使用太阳影子进行朝向方向的一般计算。Rashdul Qibla 指的是利用太阳位置及其影子方向来确定朝向方向。当太阳的方位角与朝向的方位角匹配时，任何直立物体的影子将直接指向克尔白的相反方向，从而有效地给出准确的朝向方向。这个时刻可以为世界上的任何地点计算，而不仅仅是在 Istiwa’ A‘zam（太阳直射克尔白上方）的特殊事件期间。因此，Rashdul Qibla 可以在一年中的许多日期使用。



现代工具如手机指南针常受磁干扰影响，导致显著误差，某些情况下偏差可达 20°。这可能导致朝拜方向偏离天房超过 1000 公里。相比之下，太阳位置可通过天文算法和星历数据精确计算。这使得 Rashdul Qibla 具有以下优势：

*   不受磁误差影响。
*   全球适用。
*   可通过自然观测简单验证。

虽然 Istiwa’ A‘zam 每年仅发生两次（约在 5 月 28 日和 7 月 15 日），但 Rashdul Qibla 可通过计算太阳方位角等于给定位置朝拜方位角的时间来确定。由于天文学家的持续观测和天文测量研究者对星历计算的改进，太阳位置可被精确计算。计算太阳影子朝向朝拜方向的时间步骤如下：第一步，使用以下公式计算第一个辅助角以获得太阳时角值：

$$\text{U} = \tan^{- 1}\left( \frac{1}{\tan - \theta\text{x}\,\text{sin}\varphi_{Location}} \right)$$
公式 6.1

然后使用以下公式计算第二个辅助角

$$\text{T} - \text{U} = \cos^{- 1}\left( \frac{\tan\delta x\,\cos U}{\tan\varphi_{Location}} \right)$$
公式 6.2

获得两个辅助角后，使用以下规定计算太阳时角：

$$\left. t\_ HMS \right) = \left( \left\{ \begin{matrix} {- \left( {T - U} \right) + U,\, if\, U > 0} \\ {\left| {T - U} \right| + U,\, if\, U \leq 0} \end{matrix} \right. \right)/15$$
公式 6.3

将太阳时角（以小时计）加上 12 点，得到 Rashdul Qibla 的太阳时：

*R* = 12 + *t*_*H**M**S*
公式 6.4

最后，可使用以下公式获得根据地方平均时的 Rashdul Qibla 时间：

$$Rashd\operatorname{}alQibla\, Mean\operatorname{}time = \left\{ \begin{matrix} {R - EoT + \frac{TZ \times 15 - \lambda_{location}}{15},\, if\, TZ > 0} \\ {R - EoT - \frac{\left| {TZ \times 15} \right| - \left| \lambda_{location} \right|}{15},\, if\, TZ \leq 0} \end{matrix} \right.$$
公式 6.5

其中*θ*是朝拜方向，如前一章所计算。`TZ`是位置的时区。*δ*是太阳赤纬。*E**o**T*是时差方程。时差方程的公式复杂且耗时。

### 时差方程

时差方程解释了以下两者之间的差异：

*   太阳时——基于太阳在天空中实际位置的时间（日晷显示的时间）
*   钟表时——普通时钟显示的时间（平均时）

这种差异可达±16 分钟。它在一年中的每一天都在变化。

*   太阳正午（太阳位于最高点时）并不总是在下午 12:00 整。
*   时差方程有助于解释为什么太阳有时会提前或推迟出现。

## 差异的两个原因

1.  地球轨道是椭圆形的
    *   地球在靠近太阳时（一月）移动更快
    *   地球在远离太阳时（七月）移动更慢
2.  地球轴是倾斜的
    *   倾斜（23.44°）改变了太阳在一年中穿越天空的路径

## 为什么这很重要？

*   天文学——校正太阳位置
*   日晷——调整以适应真实太阳时
*   伊斯兰祈祷时间——计算准确的 Zuhur 和其他基于太阳的时间
*   导航——对齐地图和太阳角度

## 简单定义

时差方程等于太阳时减去钟表时。如果`EoT`为正，太阳落后于时钟。如果`EoT`为负，太阳超前于时钟。

## 计算时差方程

有几个 Python 库能够计算时差方程。一个例子是`pvlib`。`pvlib`需要通过`pip`安装。

```
pip install pvlib
```

安装后，`pvlib`只需要一年中的日期信息。例如，计算 2024 年 1 月 14 日的时差方程。

```python
import pvlib
from datetime import datetime
import math
# define the date
date = datetime(2024, 1, 14)
# calculate the day of the year
day_of_year = date.timetuple().tm_yday
```

然后，确定时差方程的结果，

```python
EoT = pvlib.solarposition.equation_of_time_pvcdrom(day_of_year) / 60
print(f"Equation of Time on date {date} is {EoT}")
Equation of Time on date 2024–01–14 00:00:00 is −0.14995874998914036
```

此时差方程是十进制格式，需要转换为小时、分钟、秒。

```python
# To Convert in Degree Form
degrees = int(EoT)
decimal_part = EoT − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
# Step 3: Convert the decimal part of minutes to seconds
seconds = round((minutes_total − minutes) * 60)
print(f"{EoT}° = {degrees}° {minutes}′ {seconds}″")
−0.14995874998914036° = 0° −8′ −60″
```

结果是负 8 分钟 60 秒。这意味着太阳位置超前于时钟。

### 练习 1

确定 2025 年 5 月 26 日的时差方程。

安装所需的库。

```
pip install pvlib
```

将日期输入 Python 变量。

```python
Year = 2025
Month = 5
Day = 26
```

将日期输入`pvlib`库

```python
import pvlib
from datetime import datetime
import math
# define the date
date = datetime(Year, Month, Day)
# calculate the day of the year
day_of_year = date.timetuple().tm_yday
```

输入计算`EoT`。

```python
EoT = pvlib.solarposition.equation_of_time_pvcdrom(day_of_year) / 60
print(f"Equation of Time on date {date} is {EoT}")
Equation of Time on date 2025–05–26 00:00:00 is 0.05194889980865643
```

转换为小时。

```python
# To Convert in Degree Form
degrees = int(EoT)
decimal_part = EoT − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
# Step 3: Convert the decimal part of minutes to seconds
seconds = round((minutes_total − minutes) * 60)
print(f"{EoT}° = {degrees}° {minutes}′ {seconds}″")
0.05194889980865643° = 0° 3′ 7″
```

2025 年 5 月 26 日的时差方程为正 3 分钟 7 秒。

## 太阳赤纬

太阳赤纬可以使用`Skyfield`库计算。首先，需要安装`Skyfield`库。

```
pip install skyfield
```

`Skyfield`需要一些信息来运行；它需要导入用户想要使用的`Skyfield`函数；星历、观测对象、用户位置。首先，导入`Skyfield`函数。在本例中，我们想使用`load`函数来加载星历数据，使用`N`、`S`、`W`、`E`来加载地理方向数据，使用`wgs84`来加载地球地理位置数据。在 Python 中写作，

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
```

接下来，从`load`函数中，确定要使用的星历和目标。在本例中，使用星历`de440s`，因为它体积小且精度高。观测目标是地球和太阳，因为此计算仅涉及这两个对象。在 Python 中写作

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

然后，`Skyfield`需要位置输入来计算太阳位置。假设我们从马来西亚吉隆坡的位置计算，坐标为北纬 3.1319°，东经 101.6841°，日期为 2025 年 10 月 14 日。

```python
name_city = "Kuala Lumpur"
lat_location = 3.1319
long_location = 101.6841
year = 2025
month = 10
day = 14
```

接下来是向`Skyfield`提供用户位置信息。在本例中，用户来自地球，计算在`lat_location`和`long_location`坐标上进行。

```python
kuala_lumpur = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
```



然后，输入计算观测的日期，从计算位置到目标位置。计算位置是 `kuala_lumpur`，而目标位置是 `sun`。代码以 Python 编写如下：

```python
astro = kuala_lumpur.at(ts.utc(year, month, day)).observe(sun)
```

`astro` 表示输入的是太阳的天体测量位置。要转换为在 `kuala_lumpur` 处观测者看到的视位置，需执行：

```python
app = astro.apparent()
```

从这个 `app` 数据中，我们可以计算从地球上观测到的太阳的赤经、赤纬和距离。使用 Skyfield 确定太阳的赤纬。

```python
app = astro.apparent()
ra_dec, dec_app, d_app = app.radec()
print(dec_app)
−08deg 01’ 18.7”
```

2025 年 10 月 14 日吉隆坡的太阳赤纬为 −08° 01’ 18.7”。40

### 练习 2

确定 2025 年 5 月 26 日南非开普敦的太阳赤纬，该地时区为 UTC/GMT +2 小时。

安装 `skyfield` 库

```bash
pip install skyfield
```

导入必要函数

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
```

加载星历数据和行星对象

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

插入变量

```python
#insert the variable
name_city = "Cape Town"
lat_location = −33.9221
long_location = 18.4231
year = 2025
month = 5
day = 26
tz = 2
```

确定太阳赤纬

```python
kuala_lumpur = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
astro = kuala_lumpur.at(ts.utc(year, month, day)).observe(sun)
app = astro.apparent()
app = astro.apparent()
ra_dec, dec_app, d_app = app.radec()
print(dec_app)
+21deg 04’ 00.3”
```

2025 年 5 月 26 日南非开普敦的太阳赤纬为 +21° 04’ 00.3’’.41

## Rashdul Kiblat 的计算

Rashdul Kiblat 的计算涉及计算时差和太阳赤纬，以及公式 9 至 13。使用前面的例子，2025 年 5 月 26 日在开普敦，时差为 0° 3′ 7″，太阳赤纬为 +21° 04’ 00.3”，我们可以确定太阳阴影朝向朝拜方向的时间。

首先，根据前一章的代码确定朝拜方向。

朝拜方向代码

```python
# Qibla Direction Calculation
φ_Location = −33.9221
λ_Location = 18.4231
φ_Kaabah = 21.4225
λ_Kaabah = 39.8262
Difference_Longitude = abs(λ_Location−λ_Kaabah )
```

```python
#Calculation of Qibla Direction
import math
A = math.sin(math.radians(abs(Difference_Longitude)))
B = math.cos(math.radians(φ_Location))*math.tan(math.radians(φ_Kaabah))
C = math.sin(math.radians(φ_Location)) * math.cos(math.radians(Difference_Longitude))
D = A/(B−C)
θ = math.degrees(math.atan(D))
```

```python
#Determine the Azimuth of the Qibla
if Difference_Longitude > 180:
    delta_λ = 360 − Difference_Longitude
else:
    delta_λ = Difference_Longitude
```

```python
if θ > 0:
    if λ_Location > λ_Kaabah:
        quadrant = "UB" # Utara Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = "UT" # Utara Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "UB"
        else:
            quadrant = "UT"
elif θ < 0:
    if λ_Location > λ_Kaabah:
        quadrant = "SB" # Selatan Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = "ST" # Selatan Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "SB"
        else:
            quadrant = "ST"
```

```python
if quadrant == "UB":
    azimuth_kiblat = 360 − θ
elif quadrant == "SB":
    azimuth_kiblat = 180 − θ
elif quadrant == "UT":
    azimuth_kiblat = θ
elif quadrant == "ST":
    azimuth_kiblat = 180 + θ
print(azimuth_kiblat)
23.354225930229862
```

42

开普敦的朝拜方位角为 23.354225930229862。

要计算 Rashdul Qibla，根据公式 9，使用 Python 代码确定 `U` 如下：

```python
U = math.degrees(math.atan(1 / (math.tan(math.radians(-azimuth_kiblat)) * math.sin(math.radians(φ_Location)))))
print(U)
76.45187800936165
```

太阳赤纬，从前一代码中提取自变量 `dec_app`。这是度数格式，不能直接用于计算。要将太阳赤纬表示为十进制格式并使其可计算，代码如下：

```python
dec_app.degrees
```

接下来，可以使用公式 6.2 根据太阳赤纬和 `U` 变量计算 `T_U` 的值。在 Python 中写作：

```python
T_U = math.degrees(math.acos(math.tan(math.radians(dec_app.degrees)) * math.cos(math.radians(U)) / math.tan(math.radians(lat_location))))
print(T_U)
97.71100015734693
```

43

获得 `T_U` 值后，使用公式 6.3 和 Python 计算太阳时角 (`t_HMS`)；

```python
if U > 0:
    t_HMS = (-abs(T_U) + U) / 15
else:
    t_HMS = (abs(T_U) + U) / 15
print(t_HMS)
−1.4172748098656853
```

Rashdul Qibla 时间 `R`（以太阳时表示）使用公式 6.4 获得，在 Python 中表示为：

```python
R = 12 + t_HMS
print(R)
10.582725190134315
```

`R` 的值是太阳时。要将朝拜方向的太阳时转换为当地时间，使用公式 6.5。公式 6.5 需要时区数据 `tz` 和时差 `EoT`。在 Python 中写作：

```python
if tz > 0:
    Rashdul_Kiblat = R − EoT + (tz * 15 − long_location) / 15
else:
    Rashdul_Kiblat = R − EoT + (abs(tz * 15) − abs(long_location)) / 15
    print(Rashdul_Kiblat)
    11.302569623658991
```

答案是十进制数。要转换为时分格式：

```python
# To Convert in Degree Form
degrees = int(Rashdul_Kiblat)
decimal_part = Rashdul_Kiblat − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
# Step 3: Convert the decimal part of minutes to seconds
seconds = round((minutes_total − minutes) * 60)
print(f"{degrees}° {minutes}′ {seconds}″")
11° 18′ 9″
```

Rashdul Kiblat 将发生，或者说太阳的阴影将在 2025 年 5 月 25 日上午 11:18 指向朝拜方向。地点是南非开普敦。44

### 练习 3

确定 2025 年 7 月 30 日挪威奥斯陆的 Rashdul Kiblat 时间，该地地理纬度为北纬 59.913333，东经 10.738889，时区为 UTC+1。天房地理纬度为北纬 21.4225，东经 39.8262。

确定朝拜方向

```python
# Qibla Direction Calculation
φ_Location = 59.913333
λ_Location = 10.738889
φ_Kaabah = 21.4225
λ_Kaabah = 39.8262
Difference_Longitude = abs(λ_Location−λ_Kaabah )
```

```python
#Calculation of Qibla Direction
import math
```

```python
A = math.sin(math.radians(abs(Difference_Longitude)))
B = math.cos(math.radians(φ_Location))*math.tan(math.radians(φ_Kaabah))
C = math.sin(math.radians(φ_Location)) * math.cos(math.radians(Difference_Longitude))
D = A/(B−C)
θ = math.degrees(math.atan(D))
```

```python
#Determine the Azimuth of the Qibla
if Difference_Longitude > 180:
    delta_λ = 360 − Difference_Longitude
else:
    delta_λ = Difference_Longitude
```

```python
if θ > 0:
    if λ_Location > λ_Kaabah:
        quadrant = "UB" # Utara Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = "UT" # Utara Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "UB"
        else:
            quadrant = "UT"
elif θ < 0:
    if λ_Location > λ_Kaabah:
        quadrant = "SB" # Selatan Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = "ST" # Selatan Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "SB"
        else:
            quadrant = "ST"
```

```python
if quadrant == "UB":
    azimuth_kiblat = 360 − θ
elif quadrant == "SB":
    azimuth_kiblat = 180 − θ
elif quadrant == "UT":
    azimuth_kiblat = θ
elif quadrant == "ST":
    azimuth_kiblat = 180 + θ
print(azimuth_kiblat)
139.01065227776655
```

45



朝向（qibla）方向为 139.01 度。接下来，确定时差方程。首先安装 pvlib。

```
pip install pvlib
```

然后运行代码，

```
import pvlib
from datetime import datetime
import math
```

```
Year = 2025
Month = 7
Day = 30
```

```
# 定义日期
date = datetime(Year, Month, Day)
```

```
# 计算一年中的第几天
day_of_year = date.timetuple().tm_yday
EoT = pvlib.solarposition.equation_of_time_pvcdrom(day_of_year) / 60
```

```
print(f"Equation of Time on date {date} is {EoT}")
Equation of Time on date 2025–07–30 00:00:00 is −0.10191142861300423
```

时差方程为−0.1019，接下来确定太阳赤纬。首先安装 skyfield。

```
pip install skyfield
```

然后运行代码计算太阳赤纬

```
# 确定太阳赤纬
# 导入必要函数
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
# 加载星历数据和行星对象
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

```
# 插入变量
name_city = "Oslo "
lat_location = 59.913333
long_location = 10.738889
year = 2025
month = 7
day = 30
tz = 1
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
astro = location.at(ts.utc(year, month, day)).observe(sun)
app = astro.apparent()
app = astro.apparent()
ra_dec,dec_app,d_app = app.radec()
print(dec_app)
+18deg 34’ 49.6”
```

确定 Rashdul Kiblat 的时间

```
# Rashdul Qiblat 计算
U = math.degrees(math.atan(1 / (math.tan(math.radians(−azimuth_kiblat)) * math.sin(math.radians(φ_Location)))))
T_U = math.degrees(math.acos(math.tan(math.radians(dec_app.degrees)) * math.cos(math.radians(U)) / math.tan(math.radians(lat_location))))
if U > 0:
        t_HMS = (−abs(T_U) + U) / 15
else:
        t_HMS = (abs(T_U) + U) / 15
R=12+t_HMS
if tz > 0:
        Rashdul_Kiblat = R − EoT + (tz * 15 − long_location) / 15
else:
        Rashdul_Kiblat = R − EoT + (abs(tz * 15) − abs(long_location)) / 15
# 转换为度分秒格式
degrees = int(Rashdul_Kiblat)
decimal_part = Rashdul_Kiblat − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
# 步骤 3：将分钟的小数部分转换为秒
seconds = round((minutes_total − minutes) * 60)
print(f"{degrees}° {minutes}′ {seconds}″")
10° 22′ 17″
```

Rashdul Qiblat 发生在 2025 年 7 月 30 日奥斯陆的 10:22:17。

### 练习 4

使用你编写的 Python 程序，计算美国华盛顿特区（地理纬度为北纬 38.904722，地理经度为西经 77.016389）在 2025 年 3 月 25 日（时区为 UTC-5）的 Rashdul Qibla。

### 练习 5

使用你编写的 Python 程序，计算南非约翰内斯堡（地理纬度为南纬 26.204444，地理经度为东经 28.045556）在 2025 年 11 月 3 日（时区为 UTC+2）的 Rashdul Qibla。

# 7 礼拜时间计算

DOI: [10.1201/9781003649120-7](https://doi.org/10.1201/9781003649120-7)

礼拜时间的计算基于太阳的位置。每个国家都有不同的礼拜时间计算方法。在马来西亚，礼拜时间是基于太阳位置、时角和时差方程的表格外推法计算的。

表格外推法意味着计算需要手动进行，无法自动化进行年度确定。因此，本书中的礼拜时间计算不使用表格外推法；而是使用 Skyfield 库直接从太阳位置提取。

## 晌礼（Zuhur）

晌礼的最早开始时间是在太阳正午之后，当太阳经过当地子午线并达到天空中的最高点时。它基于先知的圣训：

> *晌礼的时间是从太阳过中天后开始，直到一个人的影子与其身高相等*。

> 《穆斯林圣训实录》（612）

晌礼（Zuhr）的最早开始时间是在太阳经过其天顶（称为太阳中天）之后不久。为确保太阳已完全越过子午线并开始下降，会应用一个等于太阳视直径一半的偏移量。这大约对应于 1 分 4 秒。

使用 Python 中的 Skyfield 库，可以根据太阳的实际位置精确计算太阳每日中天时间。此方法不需要时差方程，因为 Skyfield 已经考虑了太阳的视运动和地球的轨道变化。要计算晌礼时间。首先，我们需要对应的地点和日期。在本例中，我们使用伦敦的坐标，即北纬 51.5072 度，西经 0.1276 度，时区为 GMT+1，日期为 2025 年 5 月 28 日。然后，我们需要导入计算所需的函数。

```
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
```

导入 `almanac` 是因为查找太阳中天的函数位于 `almanac` 函数下。

将输入放入变量

```
latitude = 51.5072
longitude = −0.1276
timezone = 1
day = 28
month = 5
year = 2025
```

加载星历。

```
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

输入用户位置信息

```
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
```

Skyfield 需要计算日期的范围。如果我们想定位 2025 年 5 月 29 日至 2025 年 5 月 30 日之间的中天时间，可以这样写；

```
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

然后，查找太阳中天的时间

```
t = almanac.find_transits(location, sun, t0, t1)
print(t)
        <Time tt=[2460823.99928731]>
```

结果是以儒略日表示的。从以下代码提取太阳中天的小时、分钟和秒

```
hour_solar_transit = t.utc.hour
minutes_solar_transit = t.utc.minute
second_solar_transit = t.utc.second
```

```
print(hour_solar_transit)
print(minutes_solar_transit )
print(second_solar_transit)
[11.]
[57.]
[49.23954726]
```

这意味着太阳中天将发生在 11:57:49。然而，这尚未进行时区校正。此外，晌礼将发生在太阳中天后 1 分 4 秒，即 0.017778 小时。因此，根据实际晌礼时间进行校正。

```
zuhur_time = hour_solar_transit + (minutes_solar_transit / 60) + (second_solar_transit / 3600 ) + timezone + 0.017778
print(zuhur_time)
[12.98145565]
```

这意味着在时区和 1 分 4 秒校正后，晌礼时间为 [12.98145565]。这不是时间格式；要转换为时间格式：

```
# 转换为度分秒格式
degrees = int(zuhur_time )
decimal_part = float(zuhur_time) − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
```

```
seconds = round((minutes_total − minutes) * 60)
```

```
sun_astro = location.at(ts.utc(year, month, day, hour_solar_transit, minutes_solar_transit, second_solar_transit)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
```

```
# 检查晌礼时间太阳是否在地平线上
if sun_alt.degrees <= 0:
    zuhur = "Zuhur Does Not Occur"
else:
    zuhur = f"Zuhur Occurs at {degrees}° {minutes}′ {seconds}″"
```

```
print(zuhur)
Zuhur Occurs at 12° 58′ 53″
```

这意味着在北纬 51.5072 度，西经 0.1276 度，时区为 GMT+1，日期为 2025 年 5 月 28 日，晌礼时间发生在 12:58:53。上述代码包含了在靠近北极或南极的地点计算晌礼时的应对措施。

### 练习 1

确定尼日利亚阿布贾（位于北纬 9.0563 度，东经 7.4985 度，时区为 GMT+1）在 2014 年 1 月 1 日的晌礼时间。




# 安装 skyfield

```
pip install skyfield
```

# 导入必要函数

```
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
```

# 加载星历数据和行星对象

```
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

# 输入变量

```
lat_location = 9.0563
long_location = 7.4985
timezone = 1
day = 1
month = 1
year = 2014
```

# 将信息输入位置变量

```
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
```

# 确定数据范围

```
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

# 查找中天时间

```
t = almanac.find_transits(location, sun, t0, t1)
```

# 提取小时、分钟、秒

```
hour_solar_transit = t.utc.hour
minutes_solar_transit = t.utc.minute
second_solar_transit = t.utc.second
print(hour_solar_transit)
print(minutes_solar_transit )
print(second_solar_transit)
```

# 十进制形式的祖赫尔时间

```
zuhur_time = hour_solar_transit + (minutes_solar_transit / 60) + (second_solar_transit / 3600 ) + timezone + 0.017778
print(zuhur_time)
```

# 时间格式的祖赫尔时间

```
degrees = int(zuhur_time )
decimal_part = zuhur_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
```

```
seconds = round((minutes_total − minutes) * 60)
```

```
sun_astro = location.at(ts.utc(year, month, day, hour_solar_transit, minutes_solar_transit, second_solar_transit)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
# 检查在祖赫尔时间太阳是否在地平线以上
```

```
if sun_alt.degrees <= 0:
    zuhur = "Zuhur Does Not Occur"
else:
    zuhur = f"Zuhur Occurs at {degrees}° {minutes}′ {seconds}″"
```

```
print(zuhur)
Zuhur occurs at 12° 34′ 37″
```

这意味着，在肯尼亚阿布贾坐标（北纬`9.0563`，东经`7.4985`，时区为 GMT+1），2014 年 1 月 1 日的祖赫尔祈祷时间将在 13:05:08 发生。

### 练习 2

确定阿根廷布宜诺斯艾利斯的祖赫尔祈祷时间，其坐标为南纬`34.6037°`，西经`58.3816°`，时区为 GMT−3，日期为 2023 年 11 月 5 日。

### 练习 3

确定加拿大温哥华的祖赫尔祈祷时间，其坐标为北纬`49.2827°`，西经`123.1207°`，时区为 GMT−8，日期为 2020 年 9 月 10 日。

# 阿萨尔

阿萨尔祈祷时间的开始基于太阳影子的长度。这基于先知的圣训：

> *……然后他在万物的影子与其自身长度相似时祈祷了阿萨尔……*

> *……然后他在万物的影子长度约为其自身两倍时祈祷了阿萨尔……*

对于阿萨尔祈祷时间开始的实际影子长度，有几种解释。首先，根据伊斯兰思想的沙菲仪学派，阿萨尔祈祷时间的太阳影子长度为

*阿萨尔影子（沙菲仪）* = 1 × *棍子高度* 公式 7.1

或用 Python 表示为

```
sun_shadow_asar = 1
```

因为我们假设棍子高度为 1，无论单位如何。对于伊斯兰思想的哈纳菲学派，阿萨尔祈祷时间的太阳影子长度为

*阿萨尔影子（哈纳菲）* = 2 × *棍子高度* 公式 7.2

或用 Python 表示为

```
sun_shadow_asar = 2
```

其他观点，如马来西亚所采用的，阿萨尔祈祷时间的太阳影子长度为

*阿萨尔影子（其他）* = *太阳中天时的影子* + 1 × *棍子高度* 公式 7.3

或用 Python 表示为

```
sun_shadow_asar = 1 + sun_shadow_transit
```

要计算阿萨尔的祈祷时间，我们需要在从太阳中天到阿萨尔祈祷时间规定的太阳影子长度之间的时间循环中计算太阳影子的长度。例如，对于伦敦坐标（北纬`51.5072`，西经`0.1276°`，时区为 GMT+1），在 2025 年 5 月 28 日，其中阿萨尔太阳影子为公式 7.3。首先，我们需要导入计算所需的函数。

```
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

将输入放入变量

```
lat_location = 51.5072
long_location = −0.1276
timezone = 1
day = 28
month = 5
year = 2025
```

加载星历。

```
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

输入用户位置信息

```
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
```

Skyfield 需要计算日期的范围。如果我们想定位 2025 年 5 月 29 日至 2025 年 5 月 30 日之间的中天时间，写作：

```
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

然后，查找太阳中天时间

```
t = almanac.find_transits(location, sun, t0, t1)
```

找到太阳中天后，确定太阳中天时的太阳高度角位置

```
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
sun_astro = location.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
```

在上面的代码中，`sun_astro`是太阳的天体测量位置。天体测量位置需要转换为视位置以确定太阳的高度角。因此，代码`sun_app = sun_astro.apparent()`将天体测量位置转换为视位置。然后，为了确定太阳的高度角，`sun_alt, sun_az, distance = sun_app.altaz()`，其中`sun_alt`是太阳高度角，`sun_az`是太阳方位角。`distance`是太阳与地球之间的视距离。

```
print(sun_alt)
60deg 02’ 14.0”
```

从上面的代码中，我们知道太阳的高度角是`60° 02’ 14.0”`。然后，确定太阳中天时的太阳影子长度，写作

```
sun_shadow_transit = 1/ (math.tan(math.radians(sun_alt.degrees)))
print(sun_shadow_transit)
0.576484553268423
```

结果是`0.5764`，表示在太阳中天时，太阳影子的长度大约是棍子高度的 57.64%，假设棍子高度为 1。然后确定太阳影子是否已达到公式 7.3 的长度。

```
sun_shadow_asar = 1 + sun_shadow_transit
print(sun_shadow_asar)
1.5764845532684229
```

在太阳中天时，太阳影子的长度约为`0.5764`，意味着它仅为棍子高度的 57.64%。然而，对于阿萨尔祈祷，所需的影子长度是`1.5764`，或棍子高度的 157.64%。这表明太阳必须在天空中进一步下降，阿萨尔时间才会开始。为了准确确定阿萨尔祈祷的时间，从太阳中天时刻开始实施基于时间的循环。该循环检查每个时间点的影子长度，直到达到所需的阿萨尔长度。为了使过程更高效，该循环分为三个阶段：小时循环、分钟循环和秒循环，允许程序逐步且精确地识别满足条件的确切时间。为了开发小时时间循环，循环规则是太阳影子不超过阿萨尔太阳影子的长度，

```
# 从小时开始
test = 1
while True:
```




# 计算影子长度

```python
sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz() # Get the altitude of the sun
sun_shadow= 1 / math.tan(math.radians(sun_alt.degrees))
if sun_alt.degrees <= 0:
    break
if test > 24:
    break
if sun_shadow >= sun_shadow_asar:
    break # Exit the loop if the shadow length matches or exceeds the desired length
h += 1
test +=1
print(f'Sun Altitude {sun_alt.degrees}, Sun_Shadow {sun_shadow} at hour {h}')
```

```
Sun Altitude [58.06080941], Sun_Shadow 0.6233945983146184 at hour [12.]
Sun Altitude [60.03162483], Sun_Shadow 0.5766145603035456 at hour [13.]
Sun Altitude [57.62354596], Sun_Shadow 0.6340429848026038 at hour [14.]
Sun Altitude [51.70606881], Sun_Shadow 0.7895804424162487 at hour [15.]
Sun Altitude [43.7299877], Sun_Shadow 1.0453443161558726 at hour [16.]
Sun Altitude [34.76344347], Sun_Shadow 1.4407721100751296 at hour [17.]
```

从上面的打印输出中，我们可以看到在 17 点时，太阳的影子超过了所需的 Asar 影子长度。因此，我们回退一个小时，并进行分钟级的时间循环，以更精确地确定首次达到所需影子长度的确切分钟。

# 一旦满足小时条件，转到分钟

```python
h_asar = h − 1
test=1
while True:
    # Calculate the shadow length
    sun_astro = location.at(ts.utc(year, month, day, h_asar, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # Get the altitude of the sun
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
```

```python
    if sun_alt.degrees <= 0:
        break
    if test > 1440:
        break
```

```python
    if sun_shadow >= sun_shadow_asar:
        break # Exit the loop if the shadow length matches or exceeds the desired length
    m += 1
    test +=1
    print(f'Sun Altitude {sun_alt.degrees}, Sun_Shadow {sun_shadow} at minute {m}')
```

```python
    # Increment time in minutes
m_asar = m − 1
```

```
Sun Altitude [34.76344347], Sun_Shadow 1.4407721100751296 at minute 2
Sun Altitude [34.60973771], Sun_Shadow 1.449055572925344 at minute 3
Sun Altitude [34.45594556], Sun_Shadow 1.4574083986033666 at minute 4
Sun Altitude [34.30206933], Sun_Shadow 1.4658314538010262 at minute 5
Sun Altitude [34.14811128], Sun_Shadow 1.4743256209720872 at minute 6
Sun Altitude [33.99407369], Sun_Shadow 1.4828917986639925 at minute 7
Sun Altitude [33.8399588], Sun_Shadow 1.4915309018584026 at minute 8
Sun Altitude [33.68576885], Sun_Shadow 1.50024386232121 at minute 9
Sun Altitude [33.53150605], Sun_Shadow 1.5090316289614694 at minute 10
Sun Altitude [33.37717262], Sun_Shadow 1.517895168199992 at minute 11
Sun Altitude [33.22277074], Sun_Shadow 1.5268354643482442 at minute 12
Sun Altitude [33.06830259], Sun_Shadow 1.5358535199970826 at minute 13
Sun Altitude [32.91377034], Sun_Shadow 1.544950356416044 at minute 14
Sun Altitude [32.75917614], Sun_Shadow 1.554127013963914 at minute 15
Sun Altitude [32.60452212], Sun_Shadow 1.5633845525101653 at minute 16
Sun Altitude [32.44981041], Sun_Shadow 1.5727240518677097 at minute 17
```

从上面的打印输出中，我们可以看到在 23 分钟时，太阳的影子超过了所需的 Asar 影子长度。因此，我们回退一分钟，并进行秒级的时间循环，以更精确地确定首次达到所需影子长度的确切秒数。

# 一旦满足分钟条件，转到秒

```python
test=1
while True:
    # Calculate the shadow length
    sun_astro = location.at(ts.utc(year, month, day, h_asar, m_asar, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # Get the altitude of the sun
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
```

```python
    if sun_alt.degrees <= 0:
        break
    if test > 86400:
        break
    if sun_shadow >= sun_shadow_asar:
        break # Exit the loop if the shadow length matches or exceeds the desired length
    s += 1
    test +=1
    print(f'Sun Altitude {sun_alt.degrees}, Sun_Shadow {sun_shadow} at second {s}')
```

```python
    # Increment time in seconds
```

```python
s_asar = s
```

```
Sun Altitude [32.44981041], Sun_Shadow 1.5727240518677097 at second 2
Sun Altitude [32.44723141], Sun_Shadow 1.5728804108174916 at second 3
Sun Altitude [32.44465239], Sun_Shadow 1.573036792844485 at second 4
Sun Altitude [32.44207335], Sun_Shadow 1.5731931979536897 at second 5
Sun Altitude [32.4394943], Sun_Shadow 1.573349626150443 at second 6
Sun Altitude [32.43691523], Sun_Shadow 1.5735060774396996 at second 7
Sun Altitude [32.43433615], Sun_Shadow 1.573662551826798 at second 8
Sun Altitude [32.43175705], Sun_Shadow 1.5738190493167965 at second 9
Sun Altitude [32.42917794], Sun_Shadow 1.573975569914748 at second 10
Sun Altitude [32.42659881], Sun_Shadow 1.5741321136259998 at second 11
Sun Altitude [32.42401967], Sun_Shadow 1.5742886804555098 at second 12
Sun Altitude [32.42144051], Sun_Shadow 1.5744452704086311 at second 13
Sun Altitude [32.41886133], Sun_Shadow 1.5746018834903772 at second 14
Sun Altitude [32.41628214], Sun_Shadow 1.5747585197059564 at second 15
Sun Altitude [32.41370294], Sun_Shadow 1.5749151790605282 at second 16
Sun Altitude [32.41112372], Sun_Shadow 1.5750718615593058 at second 17
Sun Altitude [32.40854448], Sun_Shadow 1.5752285672074033 at second 18
Sun Altitude [32.40596523], Sun_Shadow 1.5753852960098962 at second 19
Sun Altitude [32.40338597], Sun_Shadow 1.5755420479721345 at second 20
Sun Altitude [32.40080668], Sun_Shadow 1.5756988230991047 at second 21
Sun Altitude [32.39822739], Sun_Shadow 1.5758556213961656 at second 22
Sun Altitude [32.39564808], Sun_Shadow 1.5760124428683018 at second 23
Sun Altitude [32.39306875], Sun_Shadow 1.5761692875208748 at second 24
Sun Altitude [32.39048941], Sun_Shadow 1.5763261553589674 at second 25
Sun Altitude [32.38791005], Sun_Shadow 1.5764830463876598 at second 26
```

从上面的打印输出中，我们可以看到在 26 秒时，太阳的影子超过了所需的 Asar 影子长度。因此，我们回退一秒。经过时间循环并考虑时区校正后，Asar 时间为

```python
asar_time = (h_asar + (m_asar) / 60 + s_asar / 3600) + timezone
print(asar_time)
[17.27388889]
```

这是以十进制形式表示的。要转换为时间格式。

```python
asar_time = float(asar_time)
degrees = int(asar_time)
decimal_part = asar_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
```

```python
seconds = round((minutes_total − minutes) * 60)
```

```python
if sun_alt.degrees <= 0 or test >86400:
    asar = "Asar Does Not Occur"
else:
    asar = f"Asar Occurs at {degrees}° {minutes}′ {seconds}″"
```

```python
print(asar)
Asar Occurs at 17° 16′ 26″
```

因此，根据公式 7.3，2025 年 5 月 28 日伦敦的 Asar 祈祷时间发生在 17:16:26。第二部分是针对计算位置靠近北极或南极时的应对措施。现在，使用相同的伦敦坐标（北纬 51.5072°，西经 0.1276°，时区为 GMT+1），日期为 2025 年 5 月 28 日。确定 Asar 的祈祷时间，其中 Asar 太阳影子由公式 7.1 给出。首先，我们需要导入计算所需的函数。

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

将输入放入变量

```python
lat_location = 51.5072
long_location = −0.1276
timezone = 1
day = 28
month = 5
year = 2025
```

加载星历表。

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

输入用户位置信息

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
```

Skyfield 需要计算日期的范围，这可以写成；



### 计算太阳正午时的太阳高度角

首先，定义时间范围：

```python
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

然后，查找太阳正午的时间：

```python
t = almanac.find_transits(location, sun, t0, t1)
```

找到太阳正午后，确定该时刻的太阳高度角：

```python
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
sun_astro = observer.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
print(sun_alt)
# 输出: 60deg 02’ 14.0”
```

接着，计算太阳正午时的影子长度：

```python
sun_shadow_transit = 1 / (math.tan(math.radians(sun_alt.degrees)))
print(sun_shadow_transit)
# 输出: 0.576484553268423
```

然后，确定达到方程 7.1 所需影子长度的时刻：

```python
sun_shadow_asar = 1
```

在太阳正午时，太阳影子的长度约为 0.57，即仅为杆高的 57%。然而，对于 Asar 祈祷，所需的影子长度是杆高的 1 或 100%。这表明太阳必须在天空中进一步下降，Asar 时间才会开始。编写小时级时间循环，循环规则是太阳影子不超过 Asar 太阳影子的长度：

```python
# 从小时开始
test = 1
while True:
```

```python
    # 计算影子长度
    sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz()  # 获取太阳高度角
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
```

```python
    if sun_alt.degrees <= 0:
        break
    if test > 24:
        break
```

```python
    if sun_shadow >= sun_shadow_asar:
        break  # 如果影子长度达到或超过所需长度，则退出循环
    h += 1
    print(f'Sun Altitude {sun_alt.degrees}, Sun_Shadow {sun_shadow} at hour {h}')
```

接下来，进行分钟级时间循环，以更精确地确定首次达到所需影子长度的确切分钟。

```python
# 小时条件满足后，进入分钟循环
h_asar = h - 1
test = 1
```

```python
while True:
    # 计算影子长度
    sun_astro = location.at(ts.utc(year, month, day, h_asar, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz()  # 获取太阳高度角
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
```

```python
    if sun_alt.degrees <= 0:
        break
    if test > 1440:
        break
    if sun_shadow >= sun_shadow_asar:
        break  # 如果影子长度达到或超过所需长度，则退出循环
    m += 1
    print(f'Sun Altitude {sun_alt.degrees}, Sun_Shadow {sun_shadow} at minute {m}')
    # 按分钟递增时间
m_asar = m - 1
```

64

接下来，进行秒级时间循环，以更精确地确定首次达到所需影子长度的确切秒。

```python
# 分钟条件满足后，进入秒循环
test = 1
while True:
    # 计算影子长度
    sun_astro = location.at(ts.utc(year, month, day, h_asar, m_asar, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz()  # 获取太阳高度角
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
    if sun_alt.degrees <= 0:
        break
    if test > 86400:
        break
```

```python
    if sun_shadow >= sun_shadow_asar:
        break  # 如果影子长度达到或超过所需长度，则退出循环
    s += 1
    print(f'Sun Altitude {sun_alt.degrees}, Sun_Shadow {sun_shadow} at second {s}')
```

```python
    # 按秒递增时间
```

```python
s_asar = s
```

65

经过时间循环后，考虑时区校正的 Asar 时间为：

```python
asar_time = (h_asar + (m_asar) / 60 + s_asar / 3600) + timezone
print(asar_time)
```

这是以小数形式观察到的。要转换为时间格式：

```python
asar_time = float(asar_time)
degrees = int(asar_time)
decimal_part = asar_time - degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
```

```python
seconds = round((minutes_total - minutes) * 60)
if sun_alt.degrees <= 0 or test > 86400:
    asar = "Asar Does Not Occur"
else:
    asar = f"Asar Occurs at {degrees}° {minutes}′ {seconds}″"
```

```python
print(asar)
# 输出: Asar Occurs at 15° 52′ 6″
```

因此，根据方程 7.1，2025 年 5 月 28 日伦敦的 Asar 祈祷时间为 15:52:06。最后，使用相同的伦敦坐标（北纬 51.5072°，西经 0.1276°，时区 GMT+1），日期为 2025 年 5 月 28 日，确定 Asar 祈祷时间，其中 Asar 太阳影子为方程 7.2。根据上述代码，更改方程 7.2，其中：

```python
sun_shadow_asar = 2
```

小时级时间循环，循环规则是太阳影子不超过 Asar 太阳影子的长度 66：

```python
# 从小时开始
test = 1
while True:
```

```python
    # 计算影子长度
    sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz()  # 获取太阳高度角
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
    if sun_alt.degrees <= 0:
        break
    if test > 24:
        break
    if sun_shadow >= sun_shadow_asar:
        break  # 如果影子长度达到或超过所需长度，则退出循环
    h += 1
    # 小时条件满足后，进入分钟循环
    h_asar = h - 1
    test = 1
    while True:
        # 计算影子长度
        sun_astro = location.at(ts.utc(year, month, day, h_asar, m, s)).observe(sun)
        sun_alt, _, _ = sun_astro.apparent().altaz()  # 获取太阳高度角
        sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
        if sun_alt.degrees <= 0:
            break
        if test > 1440:
            break
        if sun_shadow >= sun_shadow_asar:
            break  # 如果影子长度达到或超过所需长度，则退出循环
        m += 1
        # 按分钟递增时间
    m_asar = m - 1
    test = 1
    # 分钟条件满足后，进入秒循环
    while True:
        # 计算影子长度
        sun_astro = location.at(ts.utc(year, month, day, h_asar, m_asar, s)).observe(sun)
        sun_alt, _, _ = sun_astro.apparent().altaz()  # 获取太阳高度角
        sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
        if sun_alt.degrees <= 0:
            break
        if test > 86400:
            break
        if sun_shadow >= sun_shadow_asar:
            break  # 如果影子长度达到或超过所需长度，则退出循环
        s += 1
        # 按秒递增时间
    s_asar = s
```

67

经过时间循环后，考虑时区校正的 Asar 时间为：

```python
asar_time = (h_asar + (m_asar) / 60 + s_asar / 3600) + timezone
print(asar_time)
```

这是以小数形式观察到的。要转换为时间格式：

```python
asar_time = float(asar_time)
degrees = int(asar_time)
decimal_part = asar_time - degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total - minutes) * 60)
print(f"{degrees}° {minutes}′ {seconds}″")
# 输出: 17° 53′ 55″
```

因此，根据方程 7.2，2025 年 5 月 28 日伦敦的 Asar 祈祷时间为 17:53:55。

### 练习 1

使用开罗的坐标（北纬 30.0444°，东经 31.2357°）和时区 GMT+2，确定 2025 年 3 月 10 日的 Asar 祈祷时间。

68 使用方程 14 计算 Asar 所需的影子长度。

### 练习 2

使用吉隆坡的坐标（北纬 3.1390°，东经 101.6869°）和时区 GMT+8，确定 2025 年 9 月 21 日的 Asar 祈祷时间。

应用方程 15 评估 Asar 所需的影子长度。

### 练习 3

使用纽约市的坐标（北纬 40.7128°，西经 74.0060°）和时区 GMT-4，确定 2025 年 8 月 5 日的 Asar 祈祷时间。

使用方程 16 找出影子长度满足 Asar 要求的时间。

### Maghrib

Maghrib 祈祷的开始时间基于日落的位置。这基于先知的圣训：

> *……然后他在太阳落山、斋戒者开斋时祈祷了 Maghrib。……*



# 晷礼时间计算

太阳必须完全位于地平线以下，才能标志着晷礼的开始。这意味着太阳的上缘必须完全消失。然而，大气折射和观测者海拔高度等因素会影响日落时太阳的视位置。在计算精确的晷礼时间时，必须仔细考虑这些变量。晷礼时间的确定基于 `find_settings` 函数。Skyfield 使用美国海军天文台的日出日落官方定义，即太阳中心位于地平线以下 50 角分的时刻，这考虑了平均太阳半径 16 角分以及地平线处约 34 角分的大气折射。为了确定晷礼时间，假设用户位于悉尼塔眼，南纬 33.8688°，东经 151.2093°，日期为 2025 年 3 月 23 日，时区为 GMT + 11，海拔 350 米。首先，我们需要导入计算所需的函数。

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

将输入值赋给变量

```python
lat_location = -33.8688
long_location = 151.2093
timezone = 11
day = 23
month = 3
year = 2025
ele = 350
```

加载星历表。

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

输入用户位置信息

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
```

Skyfield 需要计算日期的范围，写法如下：

```python
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

然后，包含折射和位置海拔的变量

```python
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=-arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
```

然后，确定日落时间

```python
t, y = almanac.find_settings(location, sun, t0, t1, horizon_degrees=-r + h.degrees - solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
print(h,m,s)
[8.] [5.] [28.44139129]
```

日落时间为 UTC 时间 8:05:28.44。要转换为 GMT + 11 的当地时间。

```python
maghrib_time = float(h + m / 60 + s / 3600 + timezone)
print(maghrib_time)
19.09123372
```

在计算日落附近的礼拜时间时，有时计算出的时间可能会超过 24 小时。这通常是由于将本地时区偏移量加到基础时间（通常是 UTC 时间）上造成的。为了纠正这一点并确保结果的礼拜时间保持在 24 小时格式内，使用以下代码来规范化时间

```python
maghrib_time %= 24 # 确保 24 小时制格式
print(maghrib_time)
```

从这个时刻起，我们可以将其转换为时间格式，

```python
maghrib_time = float(maghrib_time)
degrees = int(maghrib_time)
decimal_part = maghrib_time - degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total - minutes) * 60)
sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
if sun_alt.degrees >= 0:
    maghrib = "Maghrib Does Not Occur"
else:
    maghrib = f"Maghrib Occurs at {degrees}° {minutes}′ {seconds}″"
print(maghrib)
Maghrib Occurs at 19° 5′ 28″
```

这意味着，在悉尼塔眼，南纬 33.8688°，东经 151.2093°，2025 年 3 月 23 日，时区 GMT + 11，海拔 350 米，晷礼发生在 19:5:28。

### 练习 1

确定 2025 年 7 月 15 日，位于马来西亚吉隆坡塔的用户的晷礼时间，详情如下：

*   纬度：北纬 3.1579°
*   经度：东经 101.7123°
*   海拔：300 米
*   时区：GMT +8

### 练习 2

计算 2025 年 10 月 10 日，埃及开罗的晷礼时间，坐标如下：

*   纬度：北纬 30.0444°
*   经度：东经 31.2357°
*   海拔：75 米
*   时区：GMT +2

### 练习 3

2025 年 1 月 1 日，确定位于美国纽约帝国大厦的用户的晷礼时间：

*   纬度：北纬 40.7484°
*   经度：西经 73.9857°
*   海拔：381 米
*   时区：GMT −5（标准时间，无夏令时）

### 练习 4

计算 2025 年 5 月 28 日，沙特阿拉伯麦加某地的晷礼时间：

*   纬度：北纬 21.4225°
*   经度：东经 39.8262°
*   海拔：277 米
*   时区：GMT +3

# 宵礼

宵礼的开始时间基于日落后天空的状况。这基于圣训：

> *……然后他在暮光消失后祈祷了宵礼……*

暮光从天空中消失是由于日落后太阳继续向地平线以下下降。在某个角度，即太阳俯角，太阳光线不再以照亮夜空的方式被大气折射。当达到这个临界角度时，天空变得完全黑暗，标志着宵礼时间的开始。然而，伊斯兰学者对于标志着宵礼开始的确切太阳俯角意见不一。虽然许多人采用地平线以下 15°到 18°之间的角度，但并没有一致的共识，不同地区根据教法推理和观测研究应用不同的标准。为了确定宵礼时间，在曼谷，北纬 13.7563°，东经 100.5018°，时区 GMT+7，海拔 150 米，日期为 2025 年 6 月 16 日，宵礼时太阳俯角为 18 度。首先，我们需要导入计算所需的函数。

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

将输入值赋给变量

```python
lat_location = 13.7563
long_location = 100.5018
timezone = 7
day = 16
month = 6
year = 2025
ele = 150
```

加载星历表。

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

输入用户位置信息

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
```

Skyfield 需要计算日期的范围，写法如下：

```python
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

然后，包含折射和位置海拔的变量

```python
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=-arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
```

然后，确定日落时间

```python
t, y = almanac.find_settings(location, sun, t0, t1, horizon_degrees=-r + h.degrees - solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
print(h,m,s)
[11.] [48.] [36.56323494]
```

由于宵礼发生在日落之后，因此需要从日落时刻开始进行基于时间的循环，直到太阳高度达到 18 度的太阳俯角。时间循环操作与之前的晡礼时间循环操作类似。首先确定太阳高度，



# 计算伊莎时间

## 基本太阳位置计算

```python
sun_astro = location.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
print(sun_alt)
−01deg 06’ 01.2”
```

## 小时级时间循环

为了开发小时时间循环，循环规则是太阳高度角不低于 –18 度。

```python
# Start with hour
test=1
while True:
    # Calculate the Solar Altitude
    sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # Get the altitude of the sun
    isha_angle = 18
    elevation_correction = 0.0293 * math.sqrt(ele)
    isha_angle_actual = −isha_angle − elevation_correction
    if sun_alt.degrees >= 0:
        break
    if test > 24:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # Exit the loop if the solar altitude located below −18 degree
    print(f’Sun Altitude {sun_alt.degrees}, at hour {h}’)
    h += 1
    test += 1
Sun Altitude [−1.23504713], at hour [11.]
Sun Altitude [−14.26400679], at hour [12.]
```

在上面的代码中，`if sun_alt.degrees <= isha_angle_actual:` 用于判断太阳高度角是否已低于 18 度的俯角。在此示例中，考虑了高海拔地点的海拔因素。在计算祈祷时间时，特别是伊莎和法吉尔，太阳在地平线以下的位置至关重要。通常，伊莎使用的角度是太阳在地平线以下 18 度。然而，这个标准角度是基于海平面观测的。

在高海拔地区，由于地球的几何形状和观测者的地平线，情况会发生变化。当一个人位于山上或高海拔地点时，他们的天空视野更广，并且物理上位于部分大气层之上。因此，与海平面的人相比，太阳看起来落得更快，黑暗也来得更早。为了准确反映这种更早的夜晚开始，伊莎角度必须稍微向下调整，这意味着更大的俯角。这就是为什么我们在计算中包含一个 *海拔校正因子*。校正通常使用以下公式计算：

$${elevation}\,{correction} = 0.0293 \times \left. \sqrt{}\left( {{elevation}\,{in}\,{meters}} \right) \right.$$Equation 7.4

该值从标准伊莎角度（例如 −18°）中减去，为高海拔地点提供稍微更陡的实际角度。例如，在 4000 米海拔处，校正可能约为 1.85 度，因此调整后的角度变为大约 −19.85 度。此调整确保计算的伊莎时间与该海拔处真实可观察的黑暗相匹配。如果不应用此校正，祈祷时间将不准确地延迟，尤其是在山区。从输出中，太阳高度角在 12 点时低于 −18 度。然后进行分钟级时间循环，以更精确地确定太阳高度角首次达到所需俯角的确切分钟。

## 分钟级时间循环

```python
# Once the condition is met for hours, move to minutes
h_isya = h − 1
test=1
while True:
    # Calculate the Solar Altitude
    sun_astro = location.at(ts.utc(year, month, day, h_isya, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # Get the altitude of the sun
    if sun_alt.degrees >= 0:
        break
    if test > 1440:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # Exit the loop if the solar altitude located below −18 degree
    m += 1
    print(f’Sun Altitude {sun_alt.degrees}, at minute {m}’)
    # Increment time in minutes
    m_isya = m – 1
Sun Altitude [−14.26400679], at minute [49.]
Sun Altitude [−14.47642833], at minute [50.]
Sun Altitude [−14.68866518], at minute [51.]
Sun Altitude [−14.90071568], at minute [52.]
Sun Altitude [−15.11257813], at minute [53.]
Sun Altitude [−15.32425085], at minute [54.]
Sun Altitude [−15.53573212], at minute [55.]
Sun Altitude [−15.74702021], at minute [56.]
Sun Altitude [−15.95811338], at minute [57.]
Sun Altitude [−16.16900984], at minute [58.]
Sun Altitude [−16.37970783], at minute [59.]
Sun Altitude [−16.59020554], at minute [60.]
Sun Altitude [−16.80050114], at minute [61.]
Sun Altitude [−17.0105928], at minute [62.]
Sun Altitude [−17.22047865], at minute [63.]
Sun Altitude [−17.43015683], at minute [64.]
Sun Altitude [−17.63962543], at minute [65.]
Sun Altitude [−17.84888254], at minute [66.]
Sun Altitude [−18.05792617], at minute [67.]
Sun Altitude [−18.26675447], at minute [68.]
```

从上面的打印输出中，我们可以看到太阳高度角在 68 分钟时低于所需的伊莎俯角。因此，我们回退一分钟，并进行秒级时间循环，以更精确地确定太阳高度角首次达到所需伊莎俯角的确切分钟。

## 秒级时间循环

```python
# Once the condition is met for minutes, move to seconds
test = 1
while True:
    # Calculate the Solar Altitude
    sun_astro = location.at(ts.utc(year, month, day, h_isya, m_isya, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # Get the altitude of the sun
    if sun_alt.degrees >= 0:
        break
    if test > 86400:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # Exit the loop if the solar altitude located below −18 degree
    s += 1
    print(f’Sun Altitude {sun_alt.degrees}, at second {s}’)
    # Increment time in seconds
    s_isya = s
Sun Altitude [−18.26675447], at second [37.56323494]
Sun Altitude [−18.2702331], at second [38.56323494]
Sun Altitude [−18.27371168], at second [39.56323494]
Sun Altitude [−18.27719019], at second [40.56323494]
Sun Altitude [−18.28066865], at second [41.56323494]
Sun Altitude [−18.28414704], at second [42.56323494]
Sun Altitude [−18.28762538], at second [43.56323494]
Sun Altitude [−18.29110365], at second [44.56323494]
Sun Altitude [−18.29458186], at second [45.56323494]
Sun Altitude [−18.29806001], at second [46.56323494]
Sun Altitude [−18.30153811], at second [47.56323494]
Sun Altitude [−18.30501614], at second [48.56323494]
Sun Altitude [−18.30849411], at second [49.56323494]
Sun Altitude [−18.31197202], at second [50.56323494]
Sun Altitude [−18.31544987], at second [51.56323494]
Sun Altitude [−18.31892766], at second [52.56323494]
Sun Altitude [−18.32240539], at second [53.56323494]
Sun Altitude [−18.32588306], at second [54.56323494]
Sun Altitude [−18.32936066], at second [55.56323494]
Sun Altitude [−18.33283821], at second [56.56323494]
Sun Altitude [−18.3363157], at second [57.56323494]
Sun Altitude [−18.33979312], at second [58.56323494]
Sun Altitude [−18.34327049], at second [59.56323494]
Sun Altitude [−18.34674779], at second [60.56323494]
Sun Altitude [−18.35022504], at second [61.56323494]
Sun Altitude [−18.35370222], at second [62.56323494]
Sun Altitude [−18.35717935], at second [63.56323494]
```

从上面的打印输出中，我们可以看到太阳高度角在 63 秒时超过了所需的伊莎太阳俯角。因此，我们回退一秒。经过时间循环并进行时区校正后的伊莎时间是

```python
isya_time = (h_isya + (m_isya) / 60 + s_isya / 3600)+timezone
print(isya_time)
[20.13444444]
```

为了校正这一点并确保结果祈祷时间保持在 24 小时格式内，

```python
isya_time %= 24 # Ensure 24-hour clock format
print(isya_time)
```

为了转换为时间格式，

```python
isya_time = float(isya_time)
degrees = int(isya_time)
decimal_part = isya_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
if sun_alt.degrees >= 0 or test >86400:
    isya = “Isya’ Does Not Occur”
else:
    isya = f”Isya’ Occurs at {degrees}° {minutes}′ {seconds}″”
print(isya)
Isya’ Occurs at 20° 8′ 4″
```



2025 年 6 月 16 日，在曼谷（北纬 13.7563°，东经 100.5018°，时区 GMT+7，海拔 150 米），当太阳高度角低于地平线 18 度时，宵礼（Isya）时间为 20:08:04。

### 练习 1

确定印度尼西亚雅加达的宵礼时间，其坐标为：南纬 6.2088°，东经 106.8456°，时区 GMT+7，海拔 50 米，日期为 2025 年 7 月 21 日。假设宵礼开始于太阳高度角低于地平线 17 度时。

首先，我们需要导入计算所需的函数。

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

将输入值赋给变量。

```python
lat_location = −6.2088
long_location = 106.8456
timezone = 7
day = 21
month = 7
year = 2025
ele = 50
```

加载星历表。

```python
ts = load.timescale()
eph = load(‘de440s.bsp’)
planets = load(‘de440s.bsp’)
earth = planets[‘earth’]
sun = planets[‘sun’]
```

输入用户位置信息。

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
```

Skyfield 需要计算日期的范围，写法如下：

```python
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

然后，引入折射和位置海拔的变量。

```python
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=−arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
```

80

然后，确定日落时间。

```python
t, y = almanac.find_settings(location, sun, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
print(h,m,s)
[10.] [54.] [23.66874027]
```

由于宵礼发生在日落之后，因此需要从日落时刻开始进行基于时间的循环，直到太阳高度角达到低于地平线 18 度。时间循环操作与之前的晡礼时间循环操作类似。首先确定太阳高度角。

```python
sun_astro = location.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
print(sun_alt)
−00deg 58’ 37.5”
```

为了进行小时级的时间循环，循环规则是太阳高度角不低于-17 度。

```python
# 从小时开始
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h+1, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    isha_angle = 17
    elevation_correction = 0.0293 * math.sqrt(ele)
    isha_angle_actual = −isha_angle − elevation_correction
    if sun_alt.degrees >= 0:
        break
    if test > 24:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # 如果太阳高度角低于-18 度，则退出循环
    h = h + 1
```

81

然后进行分钟级的时间循环，以更精确地确定太阳高度角首次达到要求时的确切分钟。

```python
# 一旦满足小时条件，进入分钟循环
h_isya = h − 1
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_isya, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 1440:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # 如果太阳高度角低于-18 度，则退出循环
    m += 1
    # 分钟递增
    m_isya = m − 1
```

进行秒级的时间循环，以更精确地确定首次达到所需宵礼太阳高度角的确切秒数。

```python
# 一旦满足分钟条件，进入秒循环
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_isya, m_isya, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 86400:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # 如果太阳高度角低于-18 度，则退出循环
    s += 1
    print(f’Sun Altitude {sun_alt.degrees}, {isha_angle_actual} at second {s}’)
    # 秒递增
    s_isya = s
```

82

然后，我们回退一秒。经过时间循环并进行时区校正后的宵礼时间为：

```python
isya_time = (h_isya + (m_isya) / 60 + s_isya / 3600)+timezone
print(isya_time)
[19.05666667]
```

为了校正此值并确保结果保持在 24 小时制内：

```python
isya_time %= 24 # 确保 24 小时制格式
print(isya_time)
[19.05666667]
```

转换为时间格式：

```python
isya_time = float(isya_time)
degrees = int(isya_time)
decimal_part = isya_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
if sun_alt.degrees >= 0 or test >86400:
    isya = “宵礼不发生”
else:
    isya = f”宵礼发生于 {degrees}° {minutes}′ {seconds}″”
print(isya)
宵礼发生于 19° 3′ 25″
```

83

印度尼西亚雅加达的宵礼时间，坐标为：南纬 6.2088°，东经 106.8456°，时区 GMT+7，海拔 50 米，日期为 2025 年 7 月 21 日，假设宵礼开始于太阳高度角低于地平线 17 度时，时间为 19:3:24。

### 练习 2

确定土耳其伊斯坦布尔的宵礼时间，其坐标为：北纬 41.0082°，东经 28.9784°，时区 GMT+3，海拔 40 米，日期为 2025 年 8 月 15 日。使用太阳高度角低于地平线 16 度作为宵礼开始的标志。

### 练习 3

确定日本东京的宵礼时间，详细信息如下：北纬 35.6762°，东经 139.6503°，海拔 40 米，时区 GMT+9，日期为 2025 年 6 月 16 日。假设当太阳高度角低于地平线 20 度时，宵礼开始。

## 晨礼结束时间（Syuruk）

晨礼结束时间（Syuruk）是晨礼（Subh）时间的结束。它基于日出时间。这源于圣训：

> *……晨礼的时间始于晨礼开始之时，终于太阳升起之时。*

晨礼结束时间的日出是指太阳上边缘首次可见。这意味着太阳上边缘必须完全可见。同样，也需要考虑折射和海拔因素。为了确定晨礼结束时间，假设用户位于悉尼塔眼（Sydney Tower Eye），坐标为南纬 33.8688°，东经 151.2093°，日期为 2025 年 3 月 23 日，时区为 GMT+11，海拔 350 米。首先，我们需要导入计算所需的函数。

84

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

将输入值赋给变量。

```python
lat_location = −33.8688
long_location = 151.2093
timezone = 11
day = 23
month = 3
year = 2025
ele = 350
```

加载星历表。

```python
ts = load.timescale()
eph = load(‘de440s.bsp’)
planets = load(‘de440s.bsp’)
earth = planets[‘earth’]
sun = planets[‘sun’]
```

输入用户位置信息。

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
```

Skyfield 需要计算日期的范围，写法如下：

```python
t0 = ts.utc(year, month, day-1)
t1 = ts.utc(year, month, day)
```

由于晨礼结束时间发生在早晨，我们假设从前一天开始计算。然后，引入折射和位置海拔的变量。



```
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=−arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
```

85

然后，确定日出时间

```
t, y = almanac.find_risings(location, sun, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
print(h,m,s)
[19.] [57.] [29.52933632]
```

日落时间为 19:57:29，这是 UTC 时间。要转换为 GMT + 11 的当地时间。

```
syuruk_time = float(h + m / 60 + s / 3600 + timezone)
print(syuruk_time)
30.958202593423238
```

在计算日出附近的时间时，计算出的时间可能会超过 24 小时；上述示例就是这种情况。为了纠正这一点并确保最终的祈祷时间保持在 24 小时格式内，使用以下代码来规范化时间

```
syuruk_time %= 24 # 确保 24 小时制格式
print(syuruk_time)
6.958202593423238
```

从这个时刻起，我们可以将其转换为时间格式，

```
syuruk_time = float(syuruk_time)
degrees = int(syuruk_time)
decimal_part = syuruk_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
sun_alt, _, _ = sun_astro.apparent().altaz()
if sun_alt.degrees >= 0:
syuruk = “Syuruk Does Not Occur”
else:
syuruk = f”Syuruk Occurs at {degrees}° {minutes}′ {seconds}”
print(syuruk)
Syuruk Occurs at 6° 57′ 30
```

86

这意味着，在 2025 年 3 月 23 日，位于南纬 33.8688°、东经 151.2093°、海拔 350 米、时区为 GMT + 11 的悉尼塔眼，Syuruk（日出结束）发生在 06:57:30。

### 练习 1

确定 2025 年 7 月 15 日，位于日本东京市中心的用户的 Syuruk（日出结束）时间，位置详情如下：

*   纬度：北纬 35.6762°

*   经度：东经 139.6503°

*   海拔：40 米

*   时区：GMT +9

### 练习 2

计算 2025 年 10 月 10 日南非开普敦的 Syuruk 时间。

使用以下坐标：

*   纬度：南纬 33.9249°

*   经度：东经 18.4241°

*   海拔：15 米

*   时区：GMT +2

### 练习 3

在 2025 年 1 月 1 日，确定位于巴西里约热内卢的用户的 Syuruk 祈祷时间：

*   纬度：南纬 22.9068°

*   经度：西经 43.1729°

*   海拔：5 米

*   时区：GMT −3

### 练习 4

87

使用以下详细信息计算 2025 年 5 月 28 日德国柏林的 Syuruk 时间：

*   纬度：北纬 52.5200°

*   经度：东经 13.4050°

*   海拔：34 米

*   时区：GMT +2（夏令时生效）

## Subh

Subh 祈祷时间的开始基于日出前天空的状况。这基于先知的圣训。

> *……然后他在黎明（Fajr）开始时祈祷了 Fajr……*

> 

> *……然后他在大地发光时祈祷了 Subh*

天空中出现的晨曦是由于太阳在日出前持续在地平线下方上升造成的。在某个角度，即太阳俯角，太阳光线开始被大气折射，从而照亮夜空。当达到这个临界角度时，第一道微弱的光线水平地出现在天空中，标志着 Subh 祈祷时间的开始。然而，伊斯兰学者对于标志着 Subh 开始的确切太阳俯角意见不一。虽然许多人采用地平线下 15° 到 20° 之间的角度，但并没有一致的共识，不同地区根据教法推理和观测研究采用不同的标准。为了确定 2025 年 6 月 16 日，位于北纬 13.7563°、东经 100.5018°、时区 GMT+7、海拔 150 米的曼谷的 Subh 祈祷时间（Subh 期间太阳俯角为 18 度），我们需要导入计算所需的函数。

```
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

88

将输入放入变量

```
lat_location = 13.7563
long_location = 100.5018
timezone = 7
day = 16
month = 6
year = 2025
ele = 150
```

加载星历表。

```
ts = load.timescale()
eph = load(‘de440s.bsp’)
planets = load(‘de440s.bsp’)
earth = planets[‘earth’]
sun = planets[‘sun’]
```

输入用户位置信息

```
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
```

Skyfield 需要计算日期的范围，写法如下：

```
t0 = ts.utc(year, month, day−1)
t1 = ts.utc(year, month, day)
```

然后，包含折射和位置海拔的变量

```
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=−arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
```

89

然后，确定日出时间

```
t, y = almanac.find_risings(location, sun, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
print(h,m,s)
[22.] [48.] [48.62638382]
```

由于 Subh 祈祷发生在日出之前，因此需要从日出时刻开始进行基于时间的循环，回溯直到太阳高度达到 18 度的太阳俯角。时间循环操作与之前的 Asar 祈祷时间循环操作类似。首先确定太阳高度，

```
sun_astro = location.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
print(sun_alt)
−01deg 27’ 11.4”
```

为了进行小时级的时间循环，循环规则是太阳角度不超过 – 18 度的高度。

```
# 从小时开始
test = 1
while True:
# 计算太阳高度
sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度
subh_angle = 18
elevation_correction = 0.0293 * math.sqrt(ele)
subh_angle_actual = −subh_angle − elevation_correction
if sun_alt.degrees >= 0:
break
if test > 24:
break
if sun_alt.degrees <= subh_angle_actual:
break # 如果太阳高度低于 −18 度则退出循环
h −= 1
print(f’Sun Altitude {sun_alt.degrees}, at hour {h}’)
Sun Altitude [−1.27408764], at hour [21.]
Sun Altitude [−14.3007989], at hour [20.]
```

90

在上面的代码中，使用 `sun_alt.degrees <= subh_angle_actual` 来判断太阳高度是否已达到低于 18 度的俯角。从输出来看，太阳高度在 20 点时达到了低于 −18 度的角度。然后进行分钟级的时间循环，以更精确地确定太阳高度首次达到该角度的确切分钟。



# 一旦满足小时条件，便进入分钟级循环

```python
h_subh = h + 1
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_subh, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 1440:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于目标值，则退出循环
    m -= 1
    print(f'Sun Altitude {sun_alt.degrees}, at minute {m}')
    # 以分钟为单位递增时间
    m_subh = m + 1
```

```
Sun Altitude [-14.3007989], at minute [47.]
Sun Altitude [-14.51317791], at minute [46.]
Sun Altitude [-14.72537202], at minute [45.]
Sun Altitude [-14.93737954], at minute [44.]
Sun Altitude [-15.14919881], at minute [43.]
Sun Altitude [-15.36082811], at minute [42.]
Sun Altitude [-15.57226573], at minute [41.]
Sun Altitude [-15.78350995], at minute [40.]
Sun Altitude [-15.994559], at minute [39.]
Sun Altitude [-16.20541111], at minute [38.]
Sun Altitude [-16.41606451], at minute [37.]
Sun Altitude [-16.62651737], at minute [36.]
Sun Altitude [-16.83676789], at minute [35.]
Sun Altitude [-17.04681421], at minute [34.]
Sun Altitude [-17.25665447], at minute [33.]
Sun Altitude [-17.4662868], at minute [32.]
Sun Altitude [-17.67570929], at minute [31.]
Sun Altitude [-17.88492002], at minute [30.]
Sun Altitude [-18.09391709], at minute [29.]
Sun Altitude [-18.30269847], at minute [28.]
```

从上面的打印输出可以看出，在第 28 分钟时，太阳高度角已低于所需的晨礼（Subh）太阳俯角。因此，我们回退一分钟，并进行第二级时间循环，以更精确地确定首次达到所需晨礼太阳俯角的确切分钟。

# 一旦满足分钟条件，便进入秒级循环

```python
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_subh, m_subh, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 86400:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于目标值，则退出循环
    s -= 1
    print(f'Sun Altitude {sun_alt.degrees}, at second {s}')
    # 以秒为单位递增时间
    s_subh = s +1
```

```
Sun Altitude [-18.30269847], at second [47.62638382]
Sun Altitude [-18.30617632], at second [46.62638382]
Sun Altitude [-18.30965412], at second [45.62638382]
Sun Altitude [-18.31313185], at second [44.62638382]
Sun Altitude [-18.31660952], at second [43.62638382]
Sun Altitude [-18.32008713], at second [42.62638382]
Sun Altitude [-18.32356467], at second [41.62638382]
Sun Altitude [-18.32704216], at second [40.62638382]
Sun Altitude [-18.33051959], at second [39.62638382]
Sun Altitude [-18.33399696], at second [38.62638382]
Sun Altitude [-18.33747427], at second [37.62638382]
Sun Altitude [-18.34095151], at second [36.62638382]
Sun Altitude [-18.3444287], at second [35.62638382]
Sun Altitude [-18.34790582], at second [34.62638382]
Sun Altitude [-18.35138289], at second [33.62638382]
Sun Altitude [-18.35485989], at second [32.62638382]
Sun Altitude [-18.35833683], at second [31.62638382]
```

从上面的打印输出可以看出，在第 31 秒时，太阳高度角已超过所需的宵礼（Isya'）太阳俯角。因此，我们回退一秒。经过时间循环并进行时区校正后的宵礼时间是：

```python
subh_time = (h_subh + (m_subh) / 60 + s_subh / 3600)+timezone
print(subh_time)
```

```
[28.4925]
```

为了修正此结果并确保最终的祈祷时间保持在 24 小时制内，

```python
subh_time %= 24 # 确保 24 小时制格式
print(subh_time)
```

```
[4.4925]
```

转换为时间格式，

```python
subh_time = float(subh_time)
degrees = int(subh_time)
decimal_part = subh_time - degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total - minutes) * 60)
if sun_alt.degrees >= 0 or test >86400:
    subh = "Subuh Does Not Occur"
else:
    subh = f"Subuh Occurs at {degrees}° {minutes}′ {seconds}″"
print(subh)
```

```
Subuh Occurs at 4° 29′ 33″
```

在曼谷（北纬 13.7563°，东经 100.5018°，时区 GMT+7，海拔 150 米），2025 年 6 月 16 日，太阳俯角为 18 度时的晨礼时间是 04:31:16。

### 练习 1

确定印度尼西亚雅加达的晨礼时间，坐标为：南纬 6.2088°，东经 106.8456°，时区：GMT+7，海拔：50 米，日期：2025 年 7 月 21 日，假设晨礼开始于太阳俯角为−17°时。首先，我们需要导入计算所需的函数。

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

将输入值赋给变量

```python
lat_location = -6.2088
long_location = 106.8456
timezone = 7
day = 21
month = 7
year = 2025
ele = 50
```

加载星历表。

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

输入用户位置信息

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
```

Skyfield 需要计算日期的范围，写法如下：

```python
t0 = ts.utc(year, month, day-1)
t1 = ts.utc(year, month, day)
```

然后，包含折射和位置海拔的变量

```python
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=-arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
```

然后，确定日出时间

```python
t, y = almanac.find_risings(location, sun, t0, t1, horizon_degrees=-r + h.degrees - solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
```

由于晨礼发生在日出之前，因此有必要从日出时刻开始执行基于时间的循环，并回溯直到太阳高度角达到 17 度的太阳俯角。时间循环操作与之前的晡礼（Asar）时间循环操作类似。首先确定太阳高度角，

```python
sun_astro = location.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
```

开发小时级时间循环，循环规则是太阳度数不超过–17 度的高度角。

```python
# 从小时开始
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    subh_angle = 17
    elevation_correction = 0.0293 * math.sqrt(ele)
    subh_angle_actual = -subh_angle - elevation_correction
    if sun_alt.degrees >= 0:
        break
    if test > 24:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于−18 度，则退出循环
    h -= 1
```

在上面的代码中，`if sun_alt.degrees <= subh_angle_actual:` 用于判断太阳高度角是否已低于目标值，然后进行分钟级时间循环，以更精确地确定太阳高度角首次达到目标值的确切分钟。



# 一旦满足小时条件，转为分钟
```python
h_subh = h + 1
test =1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_subh, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 1440:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于−18 度，则退出循环
    m −= 1
    # 以分钟为单位递增时间
    m_subh = m + 1
```

然后进行秒级时间循环，以更精确地确定首次达到所需晨礼（Subh）俯角的确切分钟。

# 一旦满足分钟条件，转为秒
```python
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_subh, m_subh, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 86400:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于−18 度，则退出循环
    s −= 1
    # 以秒为单位递增时间
    s_subh = s +1
```

经过时间循环并进行时区校正后，宵礼（Isya’）时间为

```python
subh_time = (h_subh + (m_subh) / 60 + s_subh / 3600)+timezone
print(subh_time)
[28.91295064]
```

为修正此结果并确保最终的祈祷时间保持在 24 小时制内，

```python
subh_time %= 24 # 确保 24 小时制格式
print(subh_time)
4.91295064
```

转换为时间格式，

```python
subh_time = float(subh_time)
degrees = int(subh_time)
decimal_part = subh_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
if sun_alt.degrees >= 0 or test >86400:
    subh = “Subuh Does Not Occur”
else:
    subh = f”Subuh Occurs at {degrees}° {minutes}′ {seconds}″”
print(subh)
Subuh Occurs at 4° 54′ 47″
```

在印度尼西亚雅加达（纬度：南纬 6.2088°，经度：东经 106.8456°，时区：GMT+7，海拔：50 米），日期为 2025 年 7 月 21 日，假设晨礼开始于太阳俯角−17°时，时间为 04:54:47。

### 练习 2

确定 2025 年 7 月 21 日苏丹喀土穆的晨礼（Fajr）祈祷时间，假设晨礼开始于太阳位于地平线以下−15°时。地点详情：

*   纬度：北纬 15.5007°

*   经度：东经 32.5599°

*   海拔：380 米

*   时区：GMT+2

### 练习 3

计算 2025 年 7 月 21 日菲律宾马尼拉的晨礼祈祷时间，使用−19°的太阳俯角。地点详情：

*   纬度：北纬 14.5995°

*   经度：东经 120.9842°

*   海拔：16 米

*   时区：GMT+8

### 练习 4

计算 2025 年 7 月 21 日萨尔瓦多圣萨尔瓦多的晨礼祈祷时间，基于−20°的太阳俯角。地点详情：

*   纬度：北纬 13.6929°

*   经度：西经−89.2182°

*   海拔：658 米

*   时区：GMT−6

# 8 月相观测数据计算

DOI: [10.1201/9781003649120-8](https://doi.org/10.1201/9781003649120-8)

新希吉拉历月份的确定基于希吉拉历月第 29 天的月球位置（Mustapha 等人，2024）。无论是通过月相观测、天文计算还是月牙可见性标准来确定新希吉拉历月；了解月球的几何位置都至关重要。过去，计算希吉拉历月第 29 天月球位置是一项艰巨的任务，只有特定人员才能执行。如今，由于 Python 编程语言和广泛库的发明，计算月球位置的任务可以用几行代码完成。在这种情况下，可以使用 Skyfield 计算月球位置。

假设用户观测点为卢旺达基加利，纬度南纬 1.9577°，经度东经 30.1127°，海拔 1,567 米，时区 GMT+2。确定 2025 年 5 月 27 日希吉拉历月观测期间月球的几何位置。首先，安装 skyfield 及相关库。

```bash
pip install skyfield numpy tabulate
```

导入相关函数

```python
from skyfield import almanac
from skyfield.api import Topos,load
from skyfield import api
import numpy as np
from skyfield.api import N, S, E, W, load, wgs84
from skyfield.api import Topos, load, Angle,GREGORIAN_START
import math
from scipy.ndimage import rotate
import calendar
from tabulate import tabulate
from matplotlib.patches import Arc
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap
import matplotlib.image as mpimg
from matplotlib.offsetbox import OffsetImage, AnnotationBbox
```

加载星历表和函数

```python
planets = load(‘de440s.bsp’)
earth = planets[‘earth’]
sun = planets[‘sun’]
moon = planets[‘moon’]
h_maghrib = 0
m_maghrib = 0
ts = load.timescale()
eph = api.load(‘de440s.bsp’)
```

由于我们计算月球位置，因此加载了月球。声明 `h_maghrib = 0` 和 `m_maghrib = 0` 是为了缓解后续可能出现的一些问题。然后，输入相关变量。

```python
lat_location = −1.9577
long_location = 30.1127
timezone = 8
year = 2025
month = 3
day = 30
ele = 100
```

输入位置信息以及折射和海拔参数。

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=−arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
```

确定日落时间。

```python
t, y = almanac.find_settings(location, sun, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h_sunset, m_sunset, s_sunset = t.utc.hour, t.utc.minute, t.utc.second
```

在月相计算中，日落时间使用变量 `h_sunset`、`m_sunset`、`s_sunset` 存储。这样做的目的是为了与稍后计算的月落时间明确区分。然后将日落时间转换为时间格式

```python
sunset_time = float(h_sunset + m_sunset / 60 + s_sunset / 3600 + timezone)
sunset_time %= 24 # 确保 24 小时制格式
sunset_time = float(sunset_time)
degrees = int(sunset_time)
decimal_part = sunset_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
sunset = f”{degrees}° {minutes}′ {seconds}″”
print(sunset)
18° 7′ 58″
```

我们可以使用 f-string 将结果组合到一个变量中，如上所示。在此示例中，结果存储在 `sunset` 变量中，并以度-分-秒（DMS）格式打印。这对应于 18:07:58，表示日落时间。一旦确定了日落时间，我们就可以继续计算月落时间，其方法类似。

```python
t, y = almanac.find_settings(location, moon, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h_moonset, m_moonset, s_moonset = t.utc.hour, t.utc.minute, t.utc.second
```

注意与之前的代码相比，`sun` 变成了 `moon`。这是因为之前的代码用于计算太阳位置，而此代码用于计算月球位置。然后将月落时间转换为时间格式



```
moonset_time = float(h_moonset + m_moonset / 60 + s_moonset / 3600 + timezone)
moonset_time %= 24 # 确保使用 24 小时制格式
moonset_time = float(moonset_time)
degrees = int(moonset_time)
decimal_part = moonset_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
moonset = f"{degrees}° {minutes}′ {seconds}″"
print(moonset)
19° 4′ 59″
```

因此，月落发生在 19:04:59。然后可以提取滞后时间的值，即月落与日落之间的时间差。

```
lag_time = abs(moonset_time − sunset_time)
print(lag_time)
0.9504272807035683
```

要计算滞后时间，需用`moonset_time`减去`sunset_time`。然后确保结果始终为正；在减法运算中使用`abs()`函数。结果为十进制格式；要转换为时间格式，

```
degrees = int(lag_time)
decimal_part = lag_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
lagtime= f"{degrees}° {minutes}′ {seconds}″"
print(lagtime)
0° 57′ 2″
```

月落与日落之间的滞后时间为 57 分 2 秒。接下来是确定月球的几何位置。月球的几何位置使用地心参考系计算。这意味着月球的位置是根据用户在地球表面的位置来计算的。计算基于日落时月球的位置进行。要执行计算，首先我们计算日落时月球的高度角。

```
moon_astro = location.at(ts.utc(year, month, day, h_sunset, m_sunset)).observe(moon)
moon_app = moon_astro.apparent()
moon_alt, moon_az, distance = moon_app.altaz()
print(moon_alt)
12deg 27’ 16.3”
```

103

用于计算月落的代码结构类似于计算祈祷时间（如日落）的代码。唯一的区别在于观测的天体不同，祈祷时间观测的是太阳，而观测新月观测的是月球。在这种情况下，可以重用与`h_sunset`和`sunset_time`相同的变量来确定日落时月球的位置。日落时月球的高度角为 12 度 27 分 16.3 秒。这种格式对人类可读，但不适合数值计算。要进行进一步计算，例如确定月球可见性，我们需要以十进制度为单位的高度角。为此，只需访问`moon_alt`变量的`.degrees`属性：

```
print(moon_alt.degrees)
[12.4545324]
```

观测新月的下一个重要参数是视弧。视弧是太阳高度角与月球高度角之间的高度差。首先，确定日落时太阳的高度角。

```
sun_astro = location.at(ts.utc(year, month, day, h_sunset, m_sunset)).observe(moon)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
print(sun_alt.degrees)
[−0.92325118]
```

接下来，计算日月高度差或视弧，

```
arc_of_vision = abs(moon_alt.degrees − sun_alt.degrees)
print(arc_of_vision)
[13.37778358]
```

视弧为 13.3778358。接下来是光弧。光弧是太阳与月球之间的角距，或称距角。光弧可以通过代码确定，

```
arc_of_light = sun_app.separation_from(moon_app)
print(arc_of_light.degrees)
[16.57460685]
```

104

光弧为 13.3778358。接下来是方位角差。方位角差是太阳方位角与月球方位角之间的差值。确定方位角差的代码如下

```
difference_azimuth = abs(moon_az.degrees-sun_az.degrees)
print(difference_azimuth)
[9.85833904]
```

太阳与月球之间的方位角差为 9.85833904°。需要考虑的最后一个参数是月龄，它指的是从合朔（新月）时刻到观测地点日落时刻之间经过的时间。这个月龄是评估新月可见可能性的关键因素。要确定月龄，首先确定日落时间的儒略日，

```
t, y = almanac.find_settings(location, moon, t0, t1, horizon_degrees=−r + h.degrees - solar_radius_degrees)
jd_sunset = t.tt
jd_sunset= jd_sunset[0]
print(jd_sunset)
2460760.037716627
```

该代码与查找日落的代码类似，但输出改为`t.tt`，因为它是儒略日格式。接下来，使用天文年历函数确定月球合朔时间，

```
t0 = ts.utc((year), (month), (day-5))
t1 = ts.utc((year), (month), (day+5))
f = almanac.oppositions_conjunctions(eph, eph['Moon'])
t, y = almanac.find_discrete(t0, t1, f)
for ti, yi in zip(t, y):
if yi == 1:
jd_moon_conjuction = format(ti.tt)
else:
None
jd_moon_conjuction= float(jd_moon_conjuction)
```

月球合朔时间使用`almanac.oppositions_conjunctions`函数计算。该函数可以确定合朔 105 或冲的时刻，其中`yi == 1`表示合朔，`yi == 0`表示月球冲或满月。在`t0`和`t1`处分别取−5 和+5，因为合朔通常发生在月球观测前 0 到几天。然后，月龄计算为日落与月球合朔之间的儒略日差。

```
moonage = (jd_sunset -jd_moon_conjuction)*24
print(moonage)
```

好了！我们得到了观测期间月球的几何位置。

### 练习 1

一位位于土耳其伊斯坦布尔的观测者，坐标为北纬 41.0082°，东经 28.9784°，海拔 39 米，时区为 GMT+3，打算观测将标志沙瓦尔月开始的新月。观测定于 2025 年 3 月 29 日进行，该日期对应伊斯兰历 1446 年斋月的第 29 天。确定该日期和时间月球的几何位置。

### 练习 2

在南非开普敦，一位观测者位于南纬 33.9249°，东经 18.4241°，海拔 15 米，时区为 GMT+2，将于 2025 年 6 月 6 日尝试观测新月。该日期对应伊斯兰历 1446 年都尔喀尔德月的第 29 天，对于确定都尔黑吉月的开始至关重要。计算该地点和日期月球的几何位置。

### 练习 3

假设一位在印度尼西亚雅加达的用户，坐标为南纬 6.2088°，东经 106.8456°，从海拔 50 米处观测月球。当地时区为 GMT+7。观测计划于 2025 年 3 月 29 日进行，对应伊斯兰历 1446 年斋月的第 29 天。任务是确定该日期傍晚观测沙瓦尔新月时月球的几何位置。

### 练习 4

106 在美国洛杉矶，一位观测者位于北纬 34.0522°，西经 118.2437°，海拔 71 米，时区为 GMT−7，打算于 2025 年 6 月 6 日观测月球。该日期对应伊斯兰历 1446 年都尔喀尔德月的第 29 天。确定该地点日落时月球的几何位置，以评估都尔黑吉新月观测的可能性。

107

# 9 朝向麦加方向指示器可视化

DOI: [10.1201/9781003649120-9](https://doi.org/10.1201/9781003649120-9)



Rashdul Kiblat 的确定方法适用于一年中的所有日子。但在某些特定日期或时间，Rashdul Kiblat 方法可能不适用，这是由太阳位置决定的。因此，另一种确定朝向（Qibla）的替代方法是基于太阳方位角的度数。所以，要创建朝向罗盘的可视化，必须基于太阳方位角的度数。太阳方位角的度数可以使用 Skyfield 计算，而朝向方向可以使用之前的公式计算；因此，太阳方位角度数与朝向方向度数之间的夹角，可以通过两者相减来确定。这个相减得到的角度可以被可视化。

太阳方位角与朝向方向之间的夹角可视化，可以使用 `matplotlib` 的极坐标绘图功能来确定。`Matplotlib` 是一个内置于 Python 的可视化函数库。`Matplotlib` 可用于创建条形图、折线图以及更多其他类型的图表。`Matplotlib` 可以使用极坐标图来可视化太阳方位角与朝向方向之间的角度差。极坐标图是在极坐标系中绘制幅值 `|G(jω)H(jω)|` 相对于相角 `∠(G(jω)H(jω))` 的图，其中频率值 `ω` 从 0 变化到 ∞。在极坐标图中，传递函数的幅值绘制为到原点的距离，相角则从正实轴 x 轴开始绘制。极坐标图用于奈奎斯特图，以根据开环频率响应确定闭环控制系统的稳定性。极坐标图的角度刻度从 0 度到 360 度。这对于根据太阳方位角的位置确定朝向方向来说是完美的。108

## 极坐标图上的朝向方向可视化

在 Python 中使用极坐标图进行朝向方向可视化的说明如下：

```python
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
```

其中
`fig`：图形对象，是绘图的整体容器。
`ax`：坐标轴对象，代表极坐标子图。
`subplot_kw={'projection': 'polar'}`：将坐标轴配置为极坐标投影。该代码的输出为

```python
import matplotlib.pyplot as plt
# 创建极坐标图
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
```

此代码将输出如 图 9.1 所示。

![一个通用的极坐标图，具有同心圆，半径以 0.2 为间隔标记，从中心延伸到 1.0，并被垂直线分为四个象限。](img/fig9.1.jpg)

**图 9.1** 通用极坐标图。返回正文。⏎

请注意，0 度的方向从罗盘的右侧开始。为了重新排列极坐标图，使 0 度位于罗盘的前方/顶部，代码如下：

```python
import matplotlib.pyplot as plt
# 创建极坐标图
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
ax.set_theta_direction(−1) # 设置顺时针方向
ax.set_theta_zero_location('N') # 将 0° 设置在顶部（北方）
```

其中 `ax.set_theta_zero_location('N')` 将顶部设置为罗盘的起始位置，即**北方**。而 `ax.set_theta_direction(−1)` 将罗盘的方向设置为顺时针方向，遵循实际罗盘的方向。

朝向方向遵循之前的朝向方程；假设朝向方向为 291 度。在代码中，这可以表示为

```python
qibla_direction_deg = 291
```

109

极坐标图中的朝向方向以弧度形式读取；因此，要转换为弧度形式，代码表示为

```python
qibla_direction_rad = np.deg2rad(qibla_direction_deg)
```

这将把角度度数转换为弧度形式。之后，要在极坐标图中可视化朝向方向，代码如下：

```python
ax.plot([0, qibla_direction_rad], [0, 1], label='Qibla Direction', color='blue', linewidth=2)
```

其中，

```python
ax.plot:
```

110

这是一种在指定坐标轴（`ax`）上绘制数据的方法，在本例中，是之前创建的极坐标轴。

```python
参数：[0, qibla_direction_rad] 和 [0, 1]：
```

*   `[0, qibla_direction_rad]`：这是以弧度为单位的径向角度数据。线条从 0 弧度（中心）开始，延伸到 `qibla_direction_rad`，代表极坐标系中的朝向方向。

*   `[0, 1]`：这是半径数据。线条从半径 0（中心）开始，向外延伸到半径 1。

```python
label='Qibla Direction'：
```

*   这为线条提供了一个标签，如果添加到图中，可以在图例中显示。

```python
color='blue'：
```

*   将线条颜色设置为蓝色。

```python
linewidth=2：
```

*   指定线条的粗细为 2 个单位。

此代码的输出如 图 9.2 所示。

![该图描绘了一个极坐标图，同心圆代表不同的半径，虚线表示朝向方向。图的周长上标记了从 0 到 360 度。](img/fig9.2.jpg)

**图 9.2** 带有朝向位置的极坐标图。返回正文。⏎

### 练习 1：使用北纬 39.12 度、东经 80.11 度的位置可视化朝向方向

首先，确定朝向方向。为此，我们首先插入计算所需的变量。

```python
φ_Location = 39.12
λ_Location = 80.11
φ_Kaabah = 21.4225
λ_Kaabah = 39.8262
Difference_Longitude = abs(λ_Location−λ_Kaabah)
```

111

然后，我们执行计算。

```python
#朝向方向的计算
import math
A = math.sin(math.radians(abs(Difference_Longitude)))
B = math.cos(math.radians(φ_Location))*math.tan(math.radians(φ_Kaabah))
C = math.sin(math.radians(φ_Location)) * math.cos(math.radians(Difference_Longitude))
D = A/(B−C)
θ = math.degrees(math.atan(D))
#确定朝向的方位角
if Difference_Longitude > 180:
    delta_λ = 360 − Difference_Longitude112
else:
    delta_λ = Difference_Longitude
if θ > 0:
    if λ_Location > λ_Kaabah:
        quadrant = "UB" # Utara Barat (西北)
    elif λ_Location <= λ_Kaabah:
        quadrant = "UT" # Utara Timur (东北)
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "UB"
        else:
            quadrant = "UT"
elif θ < 0:
    if λ_Location > λ_Kaabah:
        quadrant = "SB" # Selatan Barat (西南)
    elif λ_Location <= λ_Kaabah:
        quadrant = "ST" # Selatan Timur (东南)
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "SB"
        else:
            quadrant = "ST"
if quadrant == "UB":
    azimuth_kiblat = 360 − θ
elif quadrant == "SB":
    azimuth_kiblat = 180 − θ
elif quadrant == "UT":
    azimuth_kiblat = θ
elif quadrant == "ST":
    azimuth_kiblat = 180 + θ
# 转换为度分秒形式
degrees = int(azimuth_kiblat)
decimal_part = azimuth_kiblat − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
print(f'坐标为北纬 {φ_Location} 度、东经 {λ_Location} 度的位置，其朝向方位角为 {degrees}° {minutes}′ {seconds}″')
坐标为北纬 39.12 度、东经 80.11 度的位置，其朝向方位角为 254° 41′ 48″
```

113

给定位置的朝向方向为 254° 41′ 48″。接下来是创建极坐标图。首先，创建一个空的极坐标图。

```python
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
```

上述代码将生成一个空的极坐标图。然后，将极坐标图的顶部对齐为北方，即 0 度。

```python
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
ax.set_theta_direction(−1) # 设置顺时针旋转
ax.set_theta_zero_location('N') # 将 0°（北方）设置在顶部
```



好的，现在，极坐标图的顶部是 0 度，这与我们通常在磁罗盘上看到的方位一致。接下来，根据之前计算出的朝向（Qibla）方向，在图上进行标注。

```python
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
ax.set_theta_direction(-1) # Set clockwise rotation
ax.set_theta_zero_location('N') # Set 0° (North) at the top
# Convert Qibla direction to radians for plotting
qibla_direction_rad = np.deg2rad(azimuth_kiblat)
ax.plot([0, qibla_direction_rad], [0, 1], label= f'Qibla: {azimuth_kiblat:.2f}°', color='blue', linewidth=2)
```

这将标注出朝向方向（图 9.3）。

![一张极坐标图，描绘了朝向方向，图中有同心圆和标有度数的径向线。一条虚线指示了朝向方向。](img/fig9.3.jpg)

**图 9.3** 带有朝向方向的极坐标图。返回正文。⏎

## 太阳方位角在极坐标图上的可视化

在极坐标图上计算并可视化朝向方向之后，现在进行太阳方位角的计算。太阳方位角的计算可以使用 Skyfield 库来完成。计算任意给定时间和地点的太阳方位角，步骤如下：

```python
from skyfield.api import load
from skyfield.api import N,S,E,W, wgs84
location = earth + wgs84.latlon(location_latitud * N, location_longitud * E, elevation_m=0)
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
astro = location.at(ts.utc(year, month, day, hour-timezone,minute)).observe(sun)
sun_app = astro.apparent()
sun_alt, sun_az, = sun_app.altaz()
```

### 逐行解释

```python
from skyfield.api import load:
```

*   从 `skyfield.api` 模块导入 `load` 函数。

*   `load` 函数用于获取天文计算所需的数据文件（例如，时间尺度、星历表文件）。

```python
from skyfield.api import N, S, E, W, wgs84:
```

*   从 `skyfield.api` 模块导入常量 `N`、`S`、`E`、`W`（代表基本方位：北、南、东、西）和 `wgs84` 对象。

*   `wgs84` 是一个大地测量模型，用于与地球相关的计算，例如将经纬度转换为三维坐标。

```python
ts = load.timescale():
```

*   加载一个时间尺度对象，用于在 Skyfield 中处理时间。

*   该时间尺度对象提供了定义和操作时间（例如，UTC、TT）的方法。

```python
eph = load('de421.bsp'):
```

*   加载 JPL（喷气推进实验室）**DE421 星历表文件**。该文件包含太阳系内天体的精确位置和速度。

*   `'de421.bsp'` 是一个二进制文件，Skyfield 使用它来计算行星和其他天体的位置。

```python
planets = load('de421.bsp'):
```

*   这一行是多余的（重复加载了 `'de421.bsp'`），但本质上是将相同的星历数据赋给了一个新变量 `planet`。

*   这样做通常是为了提高代码的可读性（例如，区分同一数据文件的不同用途）。

```python
earth = planets['earth']:
```

*   从星历数据中提取地球对象。该对象允许进行涉及地球位置的计算，包括观测者位置。

```python
sun = planets['sun']:
```

*   从星历数据中提取太阳对象。该对象可用于计算太阳相对于地球或其他天体的位置。

```python
location = earth + wgs84.latlon(location_latitud * N, location_longitud * E, elevation_m=0)
```

```python
Earth:
```

*   代表加载的星历表（`de421.bsp`）中定义的太阳系中的地球。

*   该对象用作观测者位置的基础参考。

```python
wgs84.latlon(location_latitud * N, location_longitud * E, elevation_m=0):
```

*   一个表示地球形状（纬度、经度、海拔）的大地测量模型。

*   将地理坐标转换为相对于地心的空间三维位置。

```python
location_latitud * N:
```

*   将纬度值（`location_latitud`）乘以 `N`（北），确保其被解释为北半球坐标。如果在南半球，则应使用 `S`。

```python
location_longitud * E:
```

*   将经度值（`location_longitud`）乘以 `E`（东）。如果在西半球，则应使用 `W`。

```python
elevation_m=0:
```

*   指定位置的海拔高度（以米为单位）。这里设置为 0，对应于海平面。

```python
earth + ...:
```

*   将地球在太阳系中的位置与观测者在地球上的位置结合起来。生成的 `location` 对象代表地球在太空中移动时的一个特定点。

```python
astro = location.at(ts.utc(year, month, day, hour,minute)).observe(sun)
```

```python
location.at(ts.utc(year, month, day, hour, minute)):
```

*   计算指定位置在给定 **UTC 时间** 的地球上的位置。

*   `ts.utc(year, month, day, hour, minute)`：以协调世界时（UTC）定义时间。

*   此步骤确定了那一刻地球（以及观测者）在太空中的位置。

```python
.observe(sun):
```

*   计算从指定位置在指定时间看到的太阳的**视位置**。

*   考虑了观测者、地球和太阳的相对位置。

```python
sun_app = astro.apparent()
```

```python
astro.apparent():
```

*   将太阳的**几何位置**（由 `astro` 计算得出）转换为其**视位置**，方法是：

    1.  考虑**光行时延迟**：太阳的观测位置包含了光从太阳传播到观测者所需的时间。

    2.  包含**光行差**：调整观测太阳时地球的运动。

```python
sun_app:
```

*   此变量现在包含了观测者看到的太阳的**视位置**，已考虑这些效应。

```python
sun_alt, sun_az, sun_distance = sun_app.altaz()
```

**输出解释：**

```python
sun_alt (高度角):
```

*   太阳在地平线上方或下方的角高度（以度为单位）。

*   正值：太阳在地平线上方。

*   零：太阳在地平线上（日出或日落）。

*   负值：太阳在地平线下方（夜晚）。

```python
sun_az (方位角):
```

*   指向太阳的罗盘方向（以度为单位）。

*   从正北顺时针测量：

    *   0° = 正北

    *   90° = 正东

    *   180° = 正南

    *   270° = 正西

```python
sun_distance (距离):
```

从观测者位置到太阳的距离，以天文单位（AU）为单位。

1 AU ≈ 1.496 亿公里，这是地球到太阳的平均距离。

### 练习 2：计算北纬 39.12 度、东经 80.11 度、时区为 +6、2024 年 4 月 13 日 15:34 的太阳方位角

首先，确定太阳方位角。第一步是输入所需的变量。

```python
import math
from skyfield.api import load, N, E, wgs84 # Skyfield for astronomical calculations
import calendar # For handling dates and times
lat_location = 39.12
long_location = 80.11
timezone = 6
year = 2025
month = 4
day = 13
ele = 100
```

其思想是，用户可以利用太阳的位置来确定朝向方向，而无需计时“Rashdul Qibla”。我们可以在一天中太阳位于地平线上方的任何时间使用。在这个例子中，我们使用 15:34 的太阳方位角位置。要输入小时和分钟的变量，

```python
hour = 15
minute = 34
```

然后，确定太阳方位角



# 加载行星星历表数据（精确天文位置）
```python
eph = load('de440s.bsp')
planets = load('de440s.bsp')
# 从星历表中获取地球和太阳对象
earth = planets['earth']
sun = planets['sun']
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
# 创建时间尺度对象并设置观测时间
ts = load.timescale()
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
sun_astro = location.at(ts.utc(year, month, day, hour-timezone, minute)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
print(sun_az.degrees)
```

120

根据太阳方位角，我们可以使用极坐标图来可视化太阳方位角。

```python
import matplotlib.pyplot as plt
import numpy as np
# 创建极坐标图（罗盘式可视化）
fig, ax = plt.subplots(
    subplot_kw={'projection': 'polar'}, # 极坐标系
    figsize=(8, 8) # 8x8 英寸的图形
)
# 配置极坐标图：
ax.set_theta_direction(−1) # 顺时针旋转（罗盘方位的标准）
ax.set_theta_zero_location('N') # 0°在顶部（北方）
# 将太阳方向从度转换为弧度以便绘图
sun_direction_rad = np.deg2rad(sun_az.degrees)
# 从中心(0,0)到边缘(1)沿太阳方向绘制一条线
ax.plot(
    [0, sun_direction_rad], # 弧度表示的角度
    [0, 1], # 距离中心的距离
    label=f'Sun Az: {sun_az.degrees:.2f}°', # 图例标签
    color='orange', # 线条颜色
    linewidth=2 # 线条粗细
)
# 显示图形
plt.show()
```

结果如图 9.4 所示。121

![一张极坐标图，描绘了太阳方位角方向，一条虚线从中心延伸至 315 度标记处。图中包含表示不同半径的同心圆，并在圆周上标注了方位角度数。](img/fig9.4.jpg)

**图 9.4** 带有太阳方位角方向的极坐标图。返回正文。⏎

## 极坐标图上的太阳方位角与朝向（Qibla）方向可视化

现在，让我们将朝向方向和太阳方位角的极坐标图结合起来。

### 练习 3：在 2024 年 4 月 13 日 15:34，使用北纬 39.12 度、东经 80.11 度的位置，可视化朝向方向和太阳方位角

当两个可视化代码在同一个命令控制台中运行时，太阳方位角和朝向方向的可视化可以结合在一起。首先，运行朝向方向计算代码。122

```python
φ_Location = 39.12
λ_Location = 80.11
φ_Kaabah = 21.4225
λ_Kaabah = 39.8262
Difference_Longitude = abs(λ_Location−λ_Kaabah)
#计算朝向方向
import math
A = math.sin(math.radians(abs(Difference_Longitude)))
B = math.cos(math.radians(φ_Location))*math.tan(math.radians(φ_Kaabah))
C = math.sin(math.radians(φ_Location)) * math.cos(math.radians(Difference_Longitude))
D = A/(B−C)
θ = math.degrees(math.atan(D))
#确定朝向的方位角
if Difference_Longitude > 180:
    delta_λ = 360 − Difference_Longitude
else:
    delta_λ = Difference_Longitude
if θ > 0:
    if λ_Location > λ_Kaabah:
        quadrant = "UB" # Utara Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = "UT" # Utara Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "UB"
        else:
            quadrant = "UT"
elif θ < 0:
    if λ_Location > λ_Kaabah:
        quadrant = "SB" # Selatan Barat
    elif λ_Location <= λ_Kaabah:
        quadrant = "ST" # Selatan Timur
    elif λ_Location < 0:
        if c >= 180:
            quadrant = "SB"
        else:
            quadrant = "ST"
if quadrant == "UB":
    azimuth_kiblat = 360 − θ
elif quadrant == "SB":
    azimuth_kiblat = 180 − θ
elif quadrant == "UT":
    azimuth_kiblat = θ
elif quadrant == "ST":
    azimuth_kiblat = 180 + θ
# 转换为度分秒形式
degrees = int(azimuth_kiblat)
decimal_part = azimuth_kiblat − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
print(f'The azimuth of the Qibla for Location with coordinate {φ_Location} Latitude, {λ_Location} Longitude, is {degrees}° {minutes}′ {seconds}″')
```

123 然后运行太阳方位角代码

```python
# 导入所需库
import math
from skyfield.api import load, N, E, wgs84 # Skyfield 用于天文计算
import calendar # 用于处理日期和时间
lat_location = 39.12
long_location = 80.11
timezone = 6
year = 2025
month = 4
day = 13
ele = 100
hour = 15
minute = 34
# 加载行星星历表数据（精确天文位置）
eph = load('de440s.bsp')
planets = load('de440s.bsp')
# 从星历表中获取地球和太阳对象
earth = planets['earth']
sun = planets['sun']
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
# 创建时间尺度对象并设置观测时间
ts = load.timescale()
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
sun_astro = location.at(ts.utc(year, month, day, hour-timezone, minute)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
print(sun_az.degrees)
```

124 然后运行组合可视化代码。组合代码需要两个重要变量：太阳方位角 `sun_az.degrees` 和朝向方向 `azimuth_kiblat`。

```python
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
ax.set_theta_direction(−1)
ax.set_theta_zero_location('N')
# 绘制朝向方向（蓝色线）
qibla_direction_rad = np.deg2rad(azimuth_kiblat)
ax.plot([0, qibla_direction_rad], [0, 1], label= f'Qibla: {azimuth_kiblat:.2f}°', color='blue', linewidth=2)
# 绘制太阳方位角（橙色线）
sun_direction_rad = np.deg2rad(sun_az.degrees)
# 从中心(0,0)到边缘(1)沿太阳方向绘制一条线
ax.plot(
    [0, sun_direction_rad], # 弧度表示的角度
    [0, 1], # 距离中心的距离
    label=f'Sun Az: {sun_az.degrees:.2f}°', # 图例标签
    color='orange', # 线条颜色
    linewidth=2 # 线条粗细
)
```

125 生成的代码会生成一个罗盘，同时显示太阳方位角和朝向方向。然而，它目前缺少标签来帮助用户解读可视化结果。为了增强其可用性，应使用清晰、描述性的标签更新可视化输出。

```python
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}, figsize=(8, 8))
ax.set_theta_direction(−1)
ax.set_theta_zero_location('N')
# 绘制朝向方向（蓝色线）
qibla_direction_rad = np.deg2rad(azimuth_kiblat)
ax.plot([0, qibla_direction_rad], [0, 1], label= f'Qibla: {azimuth_kiblat:.2f}°', color='blue', linewidth=2)
# 绘制太阳方位角（橙色线）
sun_direction_rad = np.deg2rad(sun_az.degrees)
# 从中心(0,0)到边缘(1)沿太阳方向绘制一条线
ax.plot(
    [0, sun_direction_rad],[0, 1],label=f'Sun Az: {sun_az.degrees:.2f}°', color='orange',linewidth=2
)
plt.title(f'朝向与太阳方位角可视化\n 纬度: {lat_location}° | 经度: {long_location}° \n{year}年{month}月{day}日, {hour}:{minute} 当地时间\n', pad=20)
plt.legend(loc='upper right')
plt.show()
```

图 9.5 展示了一个极坐标图；它就像一个罗盘，显示了两个重要方向：朝向的方向（由虚线标出）和特定时间太阳的位置（由点划线标出）。在图的正上方，你会看到它所依据的确切位置，包括纬度和经度，以及当地的日期和时间。这些信息很重要，因为朝向和太阳的方向会根据你所在的位置和时间而变化。



现在，如果你环顾这个圆圈，你会注意到像 0°、90°、180°和 270°这样的数字。这些代表方向：0°是北，90°是东，180°是南，270°是西。所以，可以想象你正站在一个指南针内部，每个度数告诉你你正朝向哪个方向。

要使用它，首先关注蓝线；那是你所在位置的朝拜方向（Qibla）。它告诉你为了朝向麦加的克尔白（Kaaba）祈祷，你需要精确面对的角度。如果你有一个指南针或手机上的指南针应用，只需旋转自己，直到你与那个度数对齐。那就是你的朝拜方向。

现在，这里变得更有用的地方，注意到橙色线了吗？它显示了在给定时间太阳的位置。如果你在户外并且能看到太阳，你可以利用它的位置来帮助你找到朝拜方向，而无需指南针。一个简单的方法是使用像水瓶或任何直立的物体。把它放在一个平坦的表面上，观察它的影子落在哪里。影子会直接指向太阳方向的反方向。

现在，再次看图表并找到橙色线；那是太阳的方位角。然后将其与显示朝拜方向的蓝线进行比较。这两条线之间的角度告诉你，你需要从太阳的位置旋转多少才能面向朝拜方向。例如，如果朝拜方向在图表上太阳位置的左侧，你需要从影子的方向向左旋转相同的角度。这样，影子就成了你的向导，只需一个瓶子和这张图表，即使没有技术手段，你也能找出朝拜方向。非常方便，对吧？

所以，简而言之，这张图表帮助你同时看到朝拜方向和特定时间太阳的位置，这很有用，特别是当你没有数字指南针但能看到太阳的时候。

### 练习 4

可视化 2025 年 8 月 17 日当地时间 14:40，位于南纬 36.74°、西经 71.06°（智利奇延附近）地点的朝拜方向和太阳方位角。该地点海拔 150 米，当地时区为 UTC-4（智利标准时间）。使用此信息生成一个极坐标图，显示该时刻的朝拜方向和太阳方位角。

### 练习 5

可视化 2025 年 8 月 31 日当地时间 09:23，位于北纬 48.85°、东经 2.35°（法国巴黎）地点的朝拜方向和太阳方位角。该地点海拔 35 米，当地时区为 UTC+2（中欧夏令时）。生成一个极坐标图来可视化该特定时刻的朝拜方向和太阳位置。

### 练习 6

可视化 2025 年 10 月 10 日当地时间 16:10，位于北纬 1.29°、东经 103.85°（新加坡）地点的朝拜方向和太阳方位角。该地点海拔 15 米，当地时区为 UTC+8（新加坡标准时间）。生成一张图表，显示太阳方位角和朝拜方向。

### 练习 7

可视化 2025 年 12 月 5 日当地时间 07:00，位于北纬 40.71°、西经 74.01°（美国纽约市）地点的朝拜方向和太阳方位角。该地点海拔 10 米，当地时区为 UTC-5（美国东部标准时间）。创建一个可视化图表，比较日出时段太阳位置与朝拜方向。

# 10 祈祷时间期间的太阳位置可视化

DOI: [10.1201/9781003649120-10](https://doi.org/10.1201/9781003649120-10)

## 可视化太阳位置

祈祷时间由太阳相对于观察者的位置决定。每个祈祷时间对应一个特定的太阳事件：

1.  晌礼（Zuhur）在太阳到达天空最高点（天顶）时开始，即正上方于观察者位置（太阳正午）。
2.  晡礼（Asr）在物体影子的长度等于其实际高度（或两倍高度，取决于教法学派）时开始。
3.  昏礼（Maghrib）在日落时开始，当太阳完全消失在地平线以下。
4.  宵礼（Isha）和晨礼（Fajr）取决于太阳在地平线以下折射引起的大气暮光。
    *   宵礼在天空完全变暗（天文暮光结束）时开始。
    *   晨礼在黎明第一缕光线出现（天文暮光开始）时开始。
5.  日出标志着晨礼的结束和白天的开始。

此可视化有助于说明这些关键的太阳位置，使理解伊斯兰祈祷时间的天文学基础变得更容易。在深入代码之前，让我们先了解目标和预期输出：

### A. 目标

我们想创建一个简单的可视化，显示：

1.  观察者（火柴人）在某个位置的位置。
2.  太阳在特定高度角时在天空中的位置。
3.  作为参考的地平线（0°）。

### B. 预期输出

一个包含以下元素的图表：

1.  绿线：地平线（地面水平）。
2.  简单的人形：观察者的表示。
3.  橙色圆圈：处于一定高度的太阳。
4.  虚线：从观察者到太阳的视线。

要根据观察者可视化太阳的位置，步骤如下：

1.  导入库：使用 `matplotlib` 进行绘图，使用 `numpy` 进行数学计算。
2.  设置位置：
    *   观察者坐标（`observer_x`, `observer_y`）。
    *   太阳的高度角（`altitude_angle`）。
3.  根据角度计算太阳位置（`sun_x`, `sun_y`）。
4.  绘制可视化：
    *   将地平线绘制为一条直线。
    *   将太阳表示为一个橙色点。
    *   绘制一个火柴人（如果有图像可用）。

以下是带有内联解释的完整代码，但首先，安装相关库。

### 导入库

```python
import matplotlib.pyplot as plt
import numpy as np
from PIL import Image
import requests
import io # Import io to handle the image data in memory
```

### 设置观察者和太阳位置

```python
observer_x, observer_y = 5, 0 # Observer’s position on the horizon
altitude_angle = 40 # Angle in degrees (negative for below horizon)
distance_to_sun = 3 # Arbitrary horizontal distance to the Sun
```

### 根据角度计算太阳位置

```python
sun_x = observer_x - distance_to_sun # Place the Sun to the left of the observer
sun_y = observer_y + np.tan(np.radians(altitude_angle)) * distance_to_sun # Calculate vertical position
```

### 绘制可视化



```
fig, ax = plt.subplots(figsize=(10, 6))
# 绘制地平线（直线）
ax.plot([0, 10], [0, 0], color="green", linewidth=2, label="Horizon")
# 使用 Google Drive 直接下载链接将火柴人添加到绘图中
image_url = "https://drive.google.com/uc?export=download&id=1T7pLZNW6dF9PKxdOZ9UXZDbA84teRSdx"
# 从 URL 下载图像内容
response = requests.get(image_url)
response.raise_for_status() # 对于错误状态码引发异常 132
# 从下载的内容中打开图像
stick_figure = Image.open(io.BytesIO(response.content))
# 设置火柴人的位置（在地平线上）
stick_x, stick_y = 5, 0
ax.imshow(stick_figure, extent=(stick_x − 0.3, stick_x + 0.3, stick_y, stick_y + 1))
# 将太阳添加为橙色圆点
ax.plot(sun_x, sun_y, marker="o", color="orange", markersize=10, label="Sun")
# 绘制视线（虚线）
ax.plot([observer_x, sun_x], [observer_y + 0.8, sun_y], color="black", linestyle="--", linewidth=1, label="Line of Sight")
# 添加高度刻度
ax.axhline(0, color="black", linestyle="−", linewidth=1)
ax.text(−0.5, 0, "Horizon (0°)", va="center", ha="right", fontsize=10, color="green")
ax.text(−0.5, sun_y, f"Sun Position ({altitude_angle}°)", va="center", ha="right", fontsize=10, color="orange")
# 调整绘图
ax.set_xlim(0, 10)
ax.set_ylim(−1.5, 5)
# 添加标签和图例
ax.axis("off")
ax.legend(loc="upper right")
ax.set_title("Sun's Altitude Visualization", fontsize=14)
plt.show()
```

上述代码实现的结果如图 10.1 所示。

![一张图表可视化了太阳在地平线上方 40 度的位置，一条视线连接观察者和太阳。](img/fig10.1.jpg)

**图 10.1**  相对于观察者的太阳位置可视化。返回正文。⏎

此可视化演示了如何从观察者的视角，以几何方式表示太阳高度角（例如用于确定祈祷时间）。133

### 练习 1：计算祈祷时间的太阳高度角

使用 Python 的 `skyfield` 库计算给定坐标和日期在特定祈祷时间（例如，晡礼）的太阳高度角。

例如，如果 2024 年 11 月 13 日，纬度 3，经度 101，时区 8 的晡礼时间是 4:32，太阳高度角的确定如下：

#### Skyfield 安装

```
!pip install skyfield
# 2\. 库导入
from skyfield.api import load, wgs84
from skyfield.almanac import find_transits,find_settings, find_risings
from datetime import datetime, timedelta
import math
# 3\. 加载天文数据
ts = load.timescale()
eph = load(‘de440s.bsp’)
sun = eph[‘Sun’]134
# 4\. 定义观察者位置
latitude=3
longitude = 101
timezone = 8
# 5\. 定义日期和时间
day = 13
month = 11
year = 2024
hour = 16
minute = 32
month_name = calendar.month_name[month]
# 6\. 初始化观察者位置
observer = eph[‘Earth’] + wgs84.latlon(latitude, longitude)
# 7\. 计算太阳的视位置
sun_astro = observer.at(ts.utc(year, month, day, hour, minute)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
# 8\. 输出太阳高度角
print(f’the Altitude of Sun at Asr prayer time on {day} {month_name} {year}, at coordinate lat: {latitude}, long: {longitude}, tz: {timezone}, at {hour}:{minute} Local Time is {sun_alt.degrees}’)
```

这段 Python 代码使用 **Skyfield 库** 计算在特定位置、日期和时间的**太阳高度角**（以度为单位）。以下是代码的工作原理：

#### 库导入

*   `skyfield.api`：提供加载天文数据和计算天体位置的工具。

*   `skyfield.almanac`：包含计算天文事件的函数，尽管此处未直接使用。

*   `datetime, timedelta`：处理日期和时间操作。

*   `math`：在此代码片段中未使用，但可用于需要时的四舍五入操作。135

#### 加载天文数据

```
ts = load.timescale()
eph = load(‘de440s.bsp’)
sun = eph[‘Sun’]
```

*   `ts = load.timescale()`：初始化一个时间尺度对象，用于处理与时间相关的计算。

*   `eph = load(‘de440s.bsp’)`：加载 DE440s 星历文件，其中包含天体的精确位置数据。

*   `sun = eph[‘Sun’]`：加载太阳的位置数据。

### 定义观察者位置

```
latitude = 3
longitude = 101
timezone = 8
```

*   `latitude` 和 `longitude`：指定观察者的地理坐标。这些坐标对应于马来西亚的一个位置。

*   `timezone`：相对于 UTC 的本地时区偏移量（马来西亚 = +8）。

### 定义日期和时间

```
day = 13
month = 6
year = 2024
hour = 16
minute = 32
```

*   指定计算太阳高度角的精确**日期**（2024 年 6 月 13 日）和**时间**（当地时间 16:32）。

### 初始化观察者位置

```
observer = eph[‘Earth’] + wgs84.latlon(latitude, longitude)
```

*   使用 **WGS84 大地坐标系** 将地球的位置与观察者的位置结合起来。136

### 计算太阳的视位置

```
sun_astro = observer.at(ts.utc(year, month, day, hour − timezone, minute)).observe(sun)
sun_app = sun_astro.apparent()
```

*   `ts.utc(year, month, day, hour − timezone, minute)`：通过减去时区偏移量将本地时间转换为 UTC（当地时间 16:32 → UTC 08:32）。

*   `observer.at()`：指定观察者在给定 UTC 时间的位置。

*   `observe(sun)`：计算从观察者位置看到的太阳在天空中的相对位置。

*   `apparent()`：考虑大气效应（例如，折射）以提供太阳的视位置。

### 计算太阳高度角

```
sun_alt, sun_az, distance = sun_app.altaz()
```

*   `altaz()`：计算太阳相对于观察者的**高度角**、**方位角**和**距离**。

    *   `sun_alt`：太阳的高度角，以度为单位（地平线以上的角度）。

    *   `sun_az`：太阳的方位角，以度为单位（从正北顺时针测量的角度）。

    *   `distance`：观察者与太阳之间的距离（此处未使用）。

### 输出太阳高度角

`print(f’the Altitude of Sun during Asr prayer time on {day} {month_name} {year}, at coordinate lat: {latitude}, long: {longitude}, tz: {timezone}, at {hour}:{minute} Local Time is {sun_alt.degrees}’)`

*   `sun_alt.degrees`：将高度角从弧度（Skyfield 默认单位）转换为度并打印。

*   该值表示太阳在地平线以上的角高度：137

the Altitude of sun during Asr prayer time on 13 November 2024, at coordinate lat: 3, long: 101, tz: 8, at 16:32 Local Time is 33.77219002658052

## 昝礼时间太阳位置的可视化

### 练习 2：可视化给定位置和日期在昝礼时间的太阳高度角

创建一个可视化，显示在 2024 年 12 月 19 日，给定坐标（纬度：39.9°N，经度：116.4°E，时区：UTC+8），海拔 100 米处，昝礼时间太阳在天空中的位置。

首先，使用给定位置确定昝礼时间。



# 导入必要函数
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac

# 加载星历数据和行星对象
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']

# 变量输入
lat_location = 39.9
long_location = 116.4
timezone = 8
day = 19
month = 12
year = 2024
ele = 100

# 输入到 138
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)

# 数据范围
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)

# 太阳中天时间
t = almanac.find_transits(location, sun, t0, t1)
hour_solar_transit = t.utc.hour
minutes_solar_transit = t.utc.minute
second_solar_transit = t.utc.second
zuhur_time = hour_solar_transit + (minutes_solar_transit / 60) + (second_solar_transit / 3600 ) + timezone + 0.017778
zuhur_time = float(zuhur_time)
degrees = int(zuhur_time )
decimal_part = zuhur_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
sun_astro = location.at(ts.utc(year, month, day, hour_solar_transit, minutes_solar_transit, second_solar_transit)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()

# 检查在祖赫尔时间太阳是否在地平线以上
if sun_alt.degrees <= 0:
    zuhur = "祖赫尔未发生"
else:
    zuhur = f"祖赫尔发生于 {degrees}° {minutes}′ {seconds}″"
print(zuhur)
```
祖赫尔发生于 12° 12′ 36″
```

为指定地点计算的祖赫尔祈祷时间是 12:12:36。此结果源自存储在变量中的值：`degrees` = 12，`minutes` = 12，`seconds` = 36。这些值代表太阳刚刚经过每日天顶的时间。需要注意的是，此计算假设基于当地时间（LTC）使用适当的时区偏移进行转换。然而，如果我们打算将这些值用于进一步的天文计算，例如确定太阳位置，我们必须确保计算基于 UTC（协调世界时）。这一点至关重要，因为天文算法（例如用于确定太阳高度角或方位角的算法）通常依赖于像 UTC 这样的标准化时间参考，以在不同地点和日期之间保持准确性和一致性。

根据给定的时间，确定太阳的位置。

```python
# 当地时间值
h = degrees
m = minutes
s = seconds

# 将当地时间调整为 UTC
h_utc = h − timezone

# 使用 Skyfield 计算观测时间
sun_astro = location.at(ts.utc(year, month, day, h_utc, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
print(sun_alt)
```
```
26deg 40’ 41.6”
```

现在我们得到太阳的位置是 26 度 40 分 41.6 秒的太阳高度角。我们可以使用这个值来可视化太阳的位置。太阳的可视化可以使用`matplotlib`来实现。代码可能有点复杂，但重要的是变量。

```python
# 1. 导入库
import matplotlib.pyplot as plt
import numpy as np
from PIL import Image
import requests
import io # 导入 io 以处理内存中的图像数据

# 2. 设置观测者和太阳位置
observer_x, observer_y = 5, 0 # 观测者在地平线上的位置
altitude_angle = sun_alt.degrees[0] # 角度（度）（负值表示在地平线以下）
distance_to_sun = 3 # 到太阳的任意水平距离

# 3. 根据角度计算太阳位置
sun_x = observer_x − distance_to_sun # 将太阳放置在观测者左侧
sun_y = observer_y + np.tan(np.radians(altitude_angle)) * distance_to_sun # 计算垂直位置

# 4. 绘制可视化图
fig, ax = plt.subplots(figsize=(10, 6))

# 绘制地平线（直线）
ax.plot([0, 10], [0, 0], color="green", linewidth=2, label="地平线")

# 使用 Google Drive 直接下载链接在图中添加简笔画人物
image_url = "https://drive.google.com/uc?export=download&id=1T7pLZNW6dF9PKxdOZ9UXZDbA84teRSdx"
# 从 URL 下载图像内容
response = requests.get(image_url)
response.raise_for_status() # 对于错误状态码引发异常
# 从下载的内容中打开图像
stick_figure = Image.open(io.BytesIO(response.content))
stick_x, stick_y = 5, 0 # 简笔画人物的位置（在地平线上）
ax.imshow(stick_figure, extent=(stick_x − 0.3, stick_x + 0.3, stick_y, stick_y + 1))

# 添加太阳作为橙色点
ax.plot(sun_x, sun_y, marker="o", color="orange", markersize=10, label="太阳")

# 添加天空渐变（蓝色）
sky_gradient = np.linspace(1, 0, 256).reshape(1, −1)
sky_gradient = np.vstack((sky_gradient, sky_gradient))
ax.imshow(sky_gradient, extent=[0, 10, −1.5, 5], cmap='Blues', alpha=0.3, aspect='auto')

# 添加地面（绿色）
ground = plt.Rectangle((0, −1.5), 10, 1.5, color='darkgreen', alpha=0.3)
ax.add_patch(ground)

# 绘制视线（虚线）
ax.plot([observer_x, sun_x], [observer_y + 0.8, sun_y], color="black", linestyle="--", linewidth=1, label="视线")

# 添加高度角刻度
ax.axhline(0, color="black", linestyle="-", linewidth=1)
ax.text(−0.5, 0, "地平线 (0°)", va="center", ha="right", fontsize=10, color="green")
ax.text(−0.5, sun_y, f"太阳位置 ({altitude_angle:.4f}°)", va="center", ha="right", fontsize=10, color="orange")

# 调整图表
ax.set_xlim(0, 10)
ax.set_ylim(−1.5, 5)

# 添加标签和图例
ax.axis("off")
ax.legend(loc="upper right")
ax.set_title(f"祖赫尔祈祷时间的太阳高度角可视化\n 纬度: {lat_location}° N 经度: {long_location}° E 时区: {timezone}\n {day} {month_name} {year} {degrees}: {minutes}: {seconds}", fontsize=14)
plt.show()
```

在上面的代码中，最重要的变量是`sun_alt.degrees`，它表示在指定时刻太阳的高度角（度）。这个值对于确定太阳是否满足特定祈祷时间的条件至关重要。其余代码主要作为模板，提供观测和可视化的结构，并不直接影响太阳高度角计算的结果。此外，在可视化不同的祈祷时间（例如，晨礼、祖赫尔、晡礼等）时，请确保通过修改以下行来相应地更新图表标题：

```python
ax.set_title(f"祖赫尔祈祷时间的太阳高度角可视化\n 纬度: {lat_location}° N 经度: {long_location}° E 时区: {timezone}\n {day} {month_name} {year} {degrees}: {minutes}: {seconds}", fontsize=14)
```

以反映正在分析的特定祈祷时间。编码可视化的结果如图 10.2 所示。

![该图显示了在祖赫尔祈祷时间，太阳位于地平线上方 16.78 度的位置，从一个人物到太阳的视线表示了在特定坐标和时间的太阳高度角和方位角。](img/fig10.2.jpg)

**图 10.2** 祖赫尔祈祷时间的太阳位置可视化。返回正文。⏎

## 晡礼祈祷时间的太阳位置可视化

### 练习 3：为给定地点和日期可视化晡礼祈祷时间的太阳高度角

创建一个可视化，显示 2024 年 12 月 19 日，在给定坐标（纬度：39.9°N，经度：116.4°E，时区：UTC+8）下，晡礼祈祷时间太阳在天空中的位置。在练习 3 中，给定的数据仅包括地点坐标和日期。因此，我们需要按照第 7 章中的说明计算晡礼时的太阳高度角。之后，我们就可以创建晡礼时间太阳高度角的可视化。首先，计算晡礼祈祷时间



# 计算阿萨尔祈祷时间与太阳高度角

## 1. 导入必要函数

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
import calendar143
```

## 2. 定义观测者位置

```python
lat_location = 39.9
long_location = 116.4
timezone = 8
```

## 3. 定义日期

```python
day = 19
month = 12
year = 2024
month_name = calendar.month_name[month]
```

## 4. 加载天文数据

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

## 6. 初始化观测者位置

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
```

## 7. 设置用于计算太阳中天的日期范围

```python
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

## 8. 计算太阳中天时间

```python
t = almanac.find_transits(location, sun, t0, t1)
```

## 9. 太阳中天时的太阳高度角位置

```python
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
sun_astro = location.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
```

## 10. 计算中天时的太阳影长

```python
sun_shadow_transit = 1/(math.tan(math.radians(sun_alt.degrees)))
```

## 11. 计算阿萨尔祈祷时间的太阳影长

```python
sun_shadow_asar = 1 + sun_shadow_transit144
```

## 12. 循环计算直到太阳影长达到阿萨尔影长

```python
# 从小时开始
test = 1
while True:
    # 计算影长
    sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    sun_shadow= 1 / math.tan(math.radians(sun_alt.degrees))
    if sun_alt.degrees <= 0:
        break
    if test > 24:
        break
    if sun_shadow >= sun_shadow_asar:
        break # 如果影长达到或超过目标长度，则退出循环
    h += 1

# 一旦满足小时条件，转到分钟
h_asar = h − 1
test=1
while True:
    # 计算影长
    sun_astro = location.at(ts.utc(year, month, day, h_asar, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
    if sun_alt.degrees <= 0:
        break
    if test > 1440:
        break
    if sun_shadow >= sun_shadow_asar:
        break # 如果影长达到或超过目标长度，则退出循环
    m += 1

# 以分钟为单位递增时间 145
m_asar = m − 1
test = 1

# 一旦满足分钟条件，转到秒
while True:
    # 计算影长
    sun_astro = location.at(ts.utc(year, month, day, h_asar, m_asar, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    sun_shadow = 1 / math.tan(math.radians(sun_alt.degrees))
    if sun_alt.degrees <= 0:
        break
    if test > 86400:
        break
    if sun_shadow >= sun_shadow_asar:
        break # 如果影长达到或超过目标长度，则退出循环
    s += 1

# 以秒为单位递增时间
s_asar = s
asar_time = (h_asar + (m_asar) / 60 + s_asar / 3600) + timezone
asar_time = float(asar_time)
degrees = int(asar_time)
decimal_part = asar_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)

if sun_alt.degrees <= 0 or test >86400:
    asar = "阿萨尔祈祷时间未发生"
else:
    asar = f"阿萨尔祈祷时间为 {degrees}° {minutes}′ {seconds}″"
print(asar)
```

阿萨尔祈祷时间为 14° 34′ 7″

146

其次，太阳高度角可视化，

```python
# 1. 导入库
import matplotlib.pyplot as plt
import numpy as np
from PIL import Image
import requests
import io # 导入 io 以处理内存中的图像数据

# 2. 设置观测者和太阳位置
observer_x, observer_y = 5, 0 # 观测者在地平线上的位置
altitude_angle = sun_alt.degrees[0] # 角度（度）（地平线以下为负值）
distance_to_sun = 3 # 到太阳的任意水平距离

# 3. 根据角度计算太阳位置
sun_x = observer_x − distance_to_sun # 将太阳置于观测者左侧
sun_y = observer_y + np.tan(np.radians(altitude_angle)) * distance_to_sun # 计算垂直位置

# 4. 绘制可视化图
fig, ax = plt.subplots(figsize=(10, 6))

# 绘制地平线（直线）
ax.plot([0, 10], [0, 0], color="green", linewidth=2, label="地平线")

# 使用 Google Drive 直接下载链接将火柴人添加到图中
image_url = "https://drive.google.com/uc?export=download&id=1T7pLZNW6dF9PKxdOZ9UXZDbA84teRSdx"
# 从 URL 下载图像内容
response = requests.get(image_url)
response.raise_for_status() # 对于错误状态码引发异常
# 从下载的内容中打开图像
stick_figure = Image.open(io.BytesIO(response.content))
stick_x, stick_y = 5, 0 # 火柴人的位置（在地平线上）147
ax.imshow(stick_figure, extent=(stick_x − 0.3, stick_x + 0.3, stick_y, stick_y + 1))

# 将太阳添加为橙色圆点
ax.plot(sun_x, sun_y, marker="o", color="orange", markersize=10, label="太阳")

# 添加天空渐变（蓝色）
sky_gradient = np.linspace(1, 0, 256).reshape(1, −1)
sky_gradient = np.vstack((sky_gradient, sky_gradient))
ax.imshow(sky_gradient, extent=[0, 10, −1.5, 5], cmap='Blues', alpha=0.3, aspect='auto')

# 添加地面（绿色）
ground = plt.Rectangle((0, −1.5), 10, 1.5, color='darkgreen', alpha=0.3)
ax.add_patch(ground)

# 绘制视线（虚线）
ax.plot([observer_x, sun_x], [observer_y + 0.8, sun_y], color="black", linestyle="--", linewidth=1, label="视线")

# 添加高度角刻度
ax.axhline(0, color="black", linestyle="-", linewidth=1)
ax.text(−0.5, 0, "地平线 (0°)", va="center", ha="right", fontsize=10, color="green")
ax.text(−0.5, sun_y, f"太阳位置 ({altitude_angle:.4f}°)", va="center", ha="right", fontsize=10, color="orange")

# 调整图表
ax.set_xlim(0, 10)
ax.set_ylim(−1.5, 5)

# 添加标签和图例
ax.axis("off")
ax.legend(loc="upper right")
ax.set_title(f"阿萨尔祈祷时间的太阳高度角可视化\n 纬度: {lat_location}° N 经度: {long_location}° E 时区: {timezone}\n {day} {month_name} {year} {degrees}: {minutes}: {seconds}", fontsize=14)
plt.show()
```

148 上述代码实现的结果如图 10.3 所示。

![阿萨尔祈祷时间太阳位置的图形表示，描绘了站在地平线上的人的太阳高度角和视线。](img/fig10.3.jpg)

**图 10.3** 阿萨尔祈祷时间的太阳位置可视化。返回正文。⏎

## 马格里布祈祷时间的太阳位置可视化

### 练习 4：为给定位置和日期可视化马格里布祈祷时间的太阳高度角

创建一个可视化，显示 2024 年 12 月 19 日，给定坐标（纬度：39.9°N，经度：116.4°E，时区：UTC+8），海拔 100 米处，马格里布祈祷时间的太阳在天空中的位置。首先，确定马格里布祈祷时间。149



# 导入必要函数

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
```

# 加载星历数据与行星对象

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

# 变量输入

```python
lat_location = 39.9
long_location = 116.4
timezone = 8
day = 19
month = 12
year = 2024
ele = 100
```

# 输入至

```python
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=0)
```

# 数据范围

```python
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=−arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
t, y = almanac.find_settings(location, sun, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
maghrib_time = float(h + m / 60 + s / 3600 + timezone)
maghrib_time %= 24 # 确保 24 小时制格式
maghrib_time = float(maghrib_time)
degrees = int(maghrib_time)
decimal_part = maghrib_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
if sun_alt.degrees >= 0:
    maghrib = "Maghrib Does Not Occur"
else:
    maghrib = f"Maghrib Occurs at {degrees}° {minutes}′ {seconds}″"
print(maghrib)
```

```
Maghrib Occurs at 16° 53′ 43″
```

150 首先，确定太阳高度角。

```python
# 本地时间值
h = degrees
m = minutes
s = seconds
# 将本地时间调整为 UTC
h_utc = h − timezone
# 使用 Skyfield 计算观测时间
sun_astro = location.at(ts.utc(year, month, day, h_utc, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
print(sun_alt)
```

```
−01deg 09’ 42.5”
```

然后可视化太阳位置

```python
# 1. 导入库
import matplotlib.pyplot as plt
import numpy as np
from PIL import Image
import requests
import io # 导入 io 以处理内存中的图像数据 151
# 2. 设置观测者和太阳位置
observer_x, observer_y = 5, 0 # 观测者在地平线上的位置
altitude_angle = sun_alt.degrees # 角度（度），地平线以下为负值
distance_to_sun = # 到太阳的任意水平距离
# 3. 根据角度计算太阳位置
sun_x = observer_x − distance_to_sun # 将太阳置于观测者左侧
sun_y = observer_y + np.tan(np.radians(altitude_angle)) * distance_to_sun # 计算垂直位置
# 4. 绘制可视化图
fig, ax = plt.subplots(figsize=(10, 6))
# 绘制地平线（直线）
ax.plot([0, 10], [0, 0], color="green", linewidth=2, label="Horizon")
# 使用 Google Drive 直接下载链接在图中添加简笔人物
image_url = "https://drive.google.com/uc?export=download&id=1T7pLZNW6dF9PKxdOZ9UXZDbA84teRSdx"
# 从 URL 下载图像内容
response = requests.get(image_url)
response.raise_for_status() # 对错误状态码抛出异常
# 从下载的内容中打开图像
stick_figure = Image.open(io.BytesIO(response.content))
stick_x, stick_y = 5, 0 # 简笔人物位置（在地平线上）
ax.imshow(stick_figure, extent=(stick_x − 0.3, stick_x + 0.3, stick_y, stick_y + 1))
# 添加太阳作为橙色圆点
ax.plot(sun_x, sun_y, marker="o", color="orange", markersize=10, label="Sun")
# 添加天空渐变（蓝色）152
sky_gradient = np.linspace(1, 0, 256).reshape(1, −1)
sky_gradient = np.vstack((sky_gradient, sky_gradient))
ax.imshow(sky_gradient, extent=[0, 10, −1.5, 5], cmap='Blues', alpha=0.3, aspect='auto')
# 添加地面（绿色）
ground = plt.Rectangle((0, −1.5), 10, 1.5, color='darkgreen', alpha=0.3)
ax.add_patch(ground)
# 绘制视线（虚线）
ax.plot([observer_x, sun_x], [observer_y + 0.8, sun_y], color="black", linestyle="--", linewidth=1, label="Line of Sight")
# 添加高度角刻度
ax.axhline(0, color="black", linestyle="-", linewidth=1)
ax.text(−0.5, 0, "Horizon (0°)", va="center", ha="right", fontsize=10, color="green")
ax.text(−0.5, sun_y−1, f"Sun Position ({altitude_angle:.4f}°)", va="center", ha="right", fontsize=10, color="orange")
# 调整绘图
ax.set_xlim(0, 10)
ax.set_ylim(−1.5, 5)
# 添加标签和图例
ax.axis("off")
ax.legend(loc="upper right")
ax.set_title(f"Sun’s Altitude Visualization at Maghrib Prayer Time\n Lat: {lat_location}° N Long: {long_location}° E TZ: {timezone}\n {day} {month} {year} {degrees}: {minutes}: {seconds}", fontsize=14)
```

```python
plt.show()
```

![一张图表描绘了在昏礼时间太阳的位置，图中一个人在地平线附近观察太阳，线条标示了太阳的高度角和视线。](img/fig10.4.jpg)

**图 10.4** 昏礼时间太阳位置的可视化。返回正文。⏎

153 上述代码实现的结果如图 10.4 所示。

## 宵礼时间太阳位置的可视化

### 练习 5：为给定地点和日期可视化宵礼时间的太阳高度角

创建一个可视化图表，显示 2024 年 12 月 19 日，对于给定坐标（纬度：39.9°N，经度：116.4°E，时区：UTC+8），在太阳俯角为 16 度时，宵礼时间太阳在天空中的位置。首先，确定宵礼时间



# 计算 Isya'祈祷时间

# 导入必要函数

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

# 加载星历数据和行星对象

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

# 变量输入

```python
lat_location = 39.9
long_location = 116.4154
timezone = 8
day = 19
month = 12
year = 2024
ele = 100
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

# 计算日落时间

```python
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction

altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=−arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
t, y = almanac.find_settings(location, sun, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
```

### 计算 Isya'时间

```python
m=1
s=1
h=h+1
sun_astro = location.at(ts.utc(year, month, day, h, m)).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, distance = sun_app.altaz()
```

### 开始小时计算

```python
isya_angle = 16
elevation_correction = 0.0293 * math.sqrt(ele)
isha_angle_actual = −isya_angle −elevation_correction
```

### 开始小时循环

```python
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h+1, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 24:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # 如果太阳高度角低于−18 度则退出循环
    h =h+ 1
```

### 一旦满足小时条件，进入分钟计算

```python
h_isya = h − 1
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_isya, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 1440:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # 如果太阳高度角低于−18 度则退出循环
    m += 1
```

### 一旦满足分钟条件，进入秒计算

```python
m_isya = m − 1156
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_isya, m_isya, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 86400:
        break
    if sun_alt.degrees <= isha_angle_actual:
        break # 如果太阳高度角低于−18 度则退出循环
    s += 1
```

### 计算 Isya'时间

```python
s_isya = s
isya_time = float(h_isyak + m_isyak / 60 + s_isyak / 3600 + timezone)
isya_time %= 24 # 确保 24 小时制格式
isya_time = float(isya_time)
degrees = int(isya_time)
decimal_part = isya_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
if sun_alt.degrees >= 0 or test >86400:
    isya = "Isya' Does Not Occur"
else:
    isya = f"Isya' Occurs at {degrees}° {minutes}′ {seconds}″"
print(isya)
```

输出结果：
```
Isya' Occurs at 18° 19′ 59″
```

## 确定 Isya'祈祷时间的太阳高度角

```python
# 本地时间值
h = degrees
m = minutes
s = seconds
# 将本地时间调整为 UTC
h_utc = h − timezone
# 使用 Skyfield 计算观测时间
sun_astro = location.at(ts.utc(year, month, day, h_utc, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
print(sun_alt)
```

输出结果：
```
−16deg 17’ 40.3”
```

## 可视化 Isya'祈祷时间的太阳位置

```python
# 1. 导入库
import matplotlib.pyplot as plt
import numpy as np
from PIL import Image
import requests
import io # 导入 io 以处理内存中的图像数据

# 2. 设置观测者和太阳位置
observer_x, observer_y = 5, 0 # 观测者在地平线上的位置
altitude_angle = sun_alt.degrees # 角度（度）（负值表示在地平线以下）
distance_to_sun = # 到太阳的任意水平距离

# 3. 根据角度计算太阳位置
sun_x = observer_x − distance_to_sun # 将太阳放置在观测者左侧
sun_y = observer_y + np.tan(np.radians(altitude_angle)) * distance_to_sun # 计算垂直位置

# 4. 绘制可视化
fig, ax = plt.subplots(figsize=(10, 6))
# 绘制地平线（直线）
ax.plot([0, 10], [0, 0], color="green", linewidth=2, label="Horizon")
# 使用 Google Drive 直接下载链接添加火柴人图形
image_url = "https://drive.google.com/uc?export=download&id=1T7pLZNW6dF9PKxdOZ9UXZDbA84teRSdx"
# 从 URL 下载图像内容
response = requests.get(image_url)
response.raise_for_status() # 对于错误状态码抛出异常
# 从下载的内容中打开图像
stick_figure = Image.open(io.BytesIO(response.content))
stick_x, stick_y = 5, 0 # 火柴人位置（在地平线上）
ax.imshow(stick_figure, extent=(stick_x − 0.3, stick_x + 0.3, stick_y, stick_y + 1))
# 添加太阳作为橙色点
ax.plot(sun_x, sun_y, marker="o", color="orange", markersize=10, label="Sun")
# 添加天空渐变（蓝色）
sky_gradient = np.linspace(1, 0, 256).reshape(1, −1)
sky_gradient = np.vstack((sky_gradient, sky_gradient))
ax.imshow(sky_gradient, extent=[0, 10, −1.5, 5], cmap='Blues', alpha=0.3, aspect='auto')
# 添加地面（绿色）
ground = plt.Rectangle((0, −1.5), 10, 1.5, color='darkgreen', alpha=0.3)
ax.add_patch(ground)
# 绘制视线（虚线）
ax.plot([observer_x, sun_x], [observer_y + 0.8, sun_y], color="black", linestyle="--", linewidth=1, label="Line of Sight")
# 添加高度刻度
ax.axhline(0, color="black", linestyle="-", linewidth=1)
ax.text(−0.5, 0, "Horizon (0°)", va="center", ha="right", fontsize=10, color="green")
ax.text(−0.5, sun_y−1, f"Sun Position ({altitude_angle:.4f}°)", va="center", ha="right", fontsize=10, color="orange")
# 调整绘图
ax.set_xlim(0, 10)
ax.set_ylim(−1.5, 5)
# 添加标签和图例
ax.axis("off")
ax.legend(loc="upper right")
ax.set_title(f"Sun's Altitude Visualization at Isya' Prayer Time\n Lat: {lat_location}° N Long: {long_location}° E TZ: {timezone}\n {day} {month} {year} {degrees}: {minutes}: {seconds}", fontsize=14)
plt.show()
```

上述代码实现的结果如图 10.5 所示。

## Subh 祈祷时间的太阳位置可视化

### 练习 6：为给定位置和日期可视化 Subh 祈祷时间的太阳高度角

创建一个可视化，显示 2024 年 12 月 19 日，给定坐标（纬度：39.9°N，经度：116.4°E，时区：UTC+8）在 Subh 祈祷时间的太阳在天空中的位置，太阳凹陷度为 15 度。首先，确定 Subh 祈祷时间。



# 导入必要函数

```python
from skyfield.api import load
from skyfield.api import N, S, E, W, wgs84
from skyfield import almanac
import math
```

# 加载星历数据和行星对象

```python
ts = load.timescale()
eph = load('de440s.bsp')
planets = load('de440s.bsp')
earth = planets['earth']
sun = planets['sun']
```

# 变量输入

```python
lat_location = 39.9
long_location = 116.4
timezone = 8
day = 19
month = 12
year = 2024
ele = 100
location = earth + wgs84.latlon(lat_location, long_location, elevation_m=ele)
t0 = ts.utc(year, month, day)
t1 = ts.utc(year, month, day + 1)
```

```python
from skyfield.units import Angle
from numpy import arccos
from skyfield.earthlib import refraction
altitude_m = ele
earth_radius_m = 6378136.6
side_over_hypotenuse = earth_radius_m / (earth_radius_m + altitude_m)
h = Angle(radians=−arccos(side_over_hypotenuse))
solar_radius_degrees = 16 / 60
r = refraction(0.0, temperature_C=15.0, pressure_mbar=1030.0)
t, y = almanac.find_risings(location, sun, t0, t1, horizon_degrees=−r + h.degrees − solar_radius_degrees)
h, m, s = t.utc.hour, t.utc.minute, t.utc.second
subh_angle = 16
elevation_correction = 0.0293 * math.sqrt(ele)
subh_angle_actual = −subh_angle − elevation_correction
```

# 从小时开始

```python
test = 1162
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 24:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于−18 度，则退出循环
    h −= 1
```

# 一旦满足小时条件，转到分钟

```python
h_subh = h + 1
test =1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_subh, m, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 1440:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于−18 度，则退出循环
    m −= 1
```

# 以分钟为单位递增时间

```python
m_subh = m + 1
```

# 一旦满足分钟条件，转到秒

```python
test = 1
while True:
    # 计算太阳高度角
    sun_astro = location.at(ts.utc(year, month, day, h_subh, m_subh, s)).observe(sun)
    sun_alt, _, _ = sun_astro.apparent().altaz() # 获取太阳高度角
    if sun_alt.degrees >= 0:
        break
    if test > 86400:
        break
    if sun_alt.degrees <= subh_angle_actual:
        break # 如果太阳高度角低于−18 度，则退出循环
    s −= 1
```

# 以秒为单位递增时间

```python
s_subh = s +1
subh_time = float(h_subh + (m_subh) / 60 + s_subh / 3600 + timezone)
subh_time %= 24 # 确保 24 小时制格式
subh_time = float(subh_time)
degrees = int(subh_time)
decimal_part = subh_time − degrees
minutes_total = decimal_part * 60
minutes = int(minutes_total)
seconds = round((minutes_total − minutes) * 60)
if sun_alt.degrees >= 0 or test >86400:
    subh = "Subuh Does Not Occur"
else:
    subh = f"Subuh Occurs at {degrees}° {minutes}′ {seconds}″"
print(subh)
```

# 确定 Subh 的太阳高度角

```python
# 本地时间值
h = degrees
m = minutes
s = seconds
# 将本地时间调整为 UTC
h_utc = h − timezone
# 使用 Skyfield 计算观测时间
sun_astro = location.at(ts.utc(year, month, day, h_utc, m, s)).observe(sun)
sun_alt, _, _ = sun_astro.apparent().altaz()
print(sun_alt)
```

输出结果为：`−16deg 11’ 25.1”`

# 确定并可视化 Subh 祈祷时间的太阳位置。

```python
# 1. 导入库
import matplotlib.pyplot as plt
import numpy as np
from PIL import Image
import requests
import io # 导入 io 以处理内存中的图像数据

# 2. 设置观测者和太阳位置
observer_x, observer_y = 5, 0 # 观测者在地平线上的位置
altitude_angle = sun_alt.degrees # 角度（度）（负值表示在地平线以下）
distance_to_sun = 3 # 到太阳的任意水平距离

# 3. 根据角度计算太阳位置
sun_x = observer_x − distance_to_sun # 将太阳放置在观测者左侧
sun_y = observer_y + np.tan(np.radians(altitude_angle)) * distance_to_sun # 计算垂直位置

# 4. 绘制可视化图
fig, ax = plt.subplots(figsize=(10, 6))

# 绘制地平线（直线）
ax.plot([0, 10], [0, 0], color="green", linewidth=2, label="Horizon")

# 使用 Google Drive 的直接下载链接将火柴人添加到图中
image_url = "https://drive.google.com/uc?export=download&id=1T7pLZNW6dF9PKxdOZ9UXZDbA84teRSdx"
# 从 URL 下载图像内容
response = requests.get(image_url)
response.raise_for_status() # 对于错误状态码引发异常
# 从下载的内容中打开图像
stick_figure = Image.open(io.BytesIO(response.content))
stick_x, stick_y = 5, 0 # 火柴人的位置（在地平线上）
ax.imshow(stick_figure, extent=(stick_x − 0.3, stick_x + 0.3, stick_y, stick_y + 1))

# 将太阳添加为橙色点
ax.plot(sun_x, sun_y, marker="o", color="orange", markersize=10, label="Sun")

# 添加天空渐变（蓝色）
sky_gradient = np.linspace(1, 0, 256).reshape(1, −1)
sky_gradient = np.vstack((sky_gradient, sky_gradient))
ax.imshow(sky_gradient, extent=[0, 10, −1.5, 5], cmap='Blues', alpha=0.3, aspect='auto')

# 添加地面（绿色）
ground = plt.Rectangle((0, −1.5), 10, 1.5, color='darkgreen', alpha=0.3)
ax.add_patch(ground)

# 绘制视线（虚线）
ax.plot([observer_x, sun_x], [observer_y + 0.8, sun_y], color="black", linestyle="--", linewidth=1, label="Line of Sight")

# 添加高度刻度
ax.axhline(0, color="black", linestyle="-", linewidth=1)
ax.text(−0.5, 0, "Horizon (0°)", va="center", ha="right", fontsize=10, color="green")
ax.text(−0.5, sun_y−1, f"Sun Position ({altitude_angle:.4f}°)", va="center", ha="right", fontsize=10, color="orange")

# 调整图表
ax.set_xlim(0, 10)
ax.set_ylim(−1.5, 5)

# 添加标签和图例
ax.axis("off")
ax.legend(loc="upper right")
ax.set_title(f"Sun’s Altitude Visualization at Subh Prayer Time\n Lat: {lat_location}° N Long: {long_location}° E TZ: {timezone}\n {day} {month} {year} {degrees}: {minutes}: {seconds}", fontsize=14)
plt.show()
```

上述代码实现的结果如图 10.6 所示。

## 练习 1：Subh

使用东京的坐标（北纬 35.6894°，东经 139.6916°，海拔 100 米，时区为 GMT+9），计算 2025 年 12 月 27 日的 Subuh（Fajr）祈祷时间，使用太阳俯角−18 度，并可视化日出前太阳达到此角度时的高度角。

## 练习 2：Syuruk

使用东京的坐标（北纬 35.6894°，东经 139.6916°，海拔 100 米，时区为 GMT+9），计算 2025 年 12 月 27 日的 Syuruk（日出）时间，并可视化日出前后的太阳高度角曲线。

## 练习 3：Zuhur

使用东京的坐标（北纬 35.6894°，东经 139.6916°，海拔 100 米，时区为 GMT+9），计算 2025 年 12 月 27 日的 Zuhur（祈祷时间），并可视化当天太阳最高点的高度角。

## 练习 4：Asar

使用东京的坐标（北纬 35.6894°，东经 139.6916°，海拔 100 米，时区为 GMT+9），使用标准影长比（1×）和哈乃斐方法（2×）计算 2025 年 12 月 27 日的 Asar 祈祷时间，并可视化每个 Asar 时间的太阳高度角。

## 练习 5：Maghrib

使用东京的坐标（北纬 35.6894°，东经 139.6916°，海拔 100 米，时区为 GMT+9），根据日落时间计算 2025 年 12 月 27 日的 Maghrib 祈祷时间，并可视化太阳越过地平线时的高度角。

## 练习 6：Isya’



# 11 农历新月观测数据可视化

DOI: [10.1201/9781003649120-11](https://doi.org/10.1201/9781003649120-11)

Matplotlib 是一个用于 Python 编程语言及其数值数学扩展 NumPy 的绘图库。它提供了一个面向对象的 API，用于将绘图嵌入到使用通用 GUI 工具包（如 Tkinter、wxPython、Qt 或 GTK）的应用程序中。还有一个基于状态机（类似 OpenGL）的过程式“pylab”接口，旨在与 MATLAB 非常相似，但其使用不被推荐。SciPy 使用 Matplotlib。Matplotlib 最初由 John D. Hunter 编写。此后，它发展了一个活跃的社区，并在 BSD 风格的许可证下分发。Michael Droettboom 在 John Hunter 于 2012 年 8 月去世前不久被任命为 Matplotlib 的首席开发人员，后来 Thomas Caswell 也加入了进来。Matplotlib 可用于创建地图、绘制各种类型的图表，并且高度灵活，可进行自定义。因此，在本课程中，我们将学习如何使用 Matplotlib 生成新月（*hilal*）数据的可视化。

## 第一次实践：马来西亚槟城

### A. 地平线生成

地平线生成必须覆盖方位角 360 度和高度角 180 度。这确保了生成的地平线可以可视化不同地点和日期的新月（*hilal*）可见性数据。地平线生成的确定如下：

```python
import matplotlib.pyplot as plt
import numpy as np
fig, ax = plt.subplots(figsize=(20,10))
horizon_angles = np.linspace(0, 360, 720)
horizon_altitudes = np.zeros_like(horizon_angles)
ax.plot(horizon_angles, horizon_altitudes, color='black', linestyle='-', linewidth=1)
```

上述编程的结果如图 11.1 所示。

![一条代表视觉环境中观测者地平线的水平线。](img/fig11.1.jpg)

**图 11.1**  观测者地平线。返回正文。⏎

生成的线代表观测者的地平线。

### B. 太阳位置可视化与图表标注

为了显示太阳的位置（以黄色表示），实现了以下编程步骤：

```python
# 太阳位置确定
sun_az = 287
sun_alt = −1
moon_az = 283
moon_alt = 12.00474
daz = abs(sun_az-moon_az)
arcl = 13.03075
Location = "Penang, Malaysia"
day = 12
month = 1
year = 2024
month_name = calendar.month_name[month]
图表使用这些关键方法进行标注：
ax.set_xlabel('Azimuth (degrees)')
ax.set_ylabel('Altitude (degrees)')
ax.set_title(' The Position of the Moon and Sun During Observation ')
```

这样，高度角和方位角已被标注，以便于解读。通常，我们观察到太阳和中心参考线在中点对齐。为了确保黑色地平线和太阳居中，进行了以下调整（图 11.2）：

![该图表示 2024 年 1 月 12 日在马来西亚槟城对新月的观测，描绘了太阳相对于水平轴方位角和垂直轴高度角的位置。太阳被描绘为一个橙色圆圈，位于特定的方位角和高度角。](img/fig11.2.jpg)

**图 11.2**  带有太阳的观测者地平线。返回正文。⏎

```python
xlim_max = max(sun_az − (daz * 2), sun_az + (daz * 2))
xlim_min = min(sun_az − (daz * 2), sun_az + (daz * 2))
ax.set_xlim((xlim_min, xlim_max))
ax.set_ylim((sun_alt − 2), (moon_alt + 5))
```

### C. 月球位置显示

接下来是显示月球的位置。月球的形状使用新月图像。请从 Google 图片搜索下载具有透明背景的新月位置文件。将新月图像上传到具有公共访问权限的 Google Drive。确定新月位置的编程如下：

```python
from PIL import Image
import requests
import io # 导入 io 以处理内存中的图像数据
from matplotlib.offsetbox import OffsetImage, AnnotationBbox
# 添加新月图像作为标记
opposite = moon_alt − sun_alt
adjacent = (moon_az − sun_az)
# 使用正切函数计算角度 (TOA)
angle_rad = math.atan2(opposite, adjacent)
# 将角度转换为度
angle_degrees = (math.degrees(angle_rad))
# 加载新月图像
# 修改了 Google Drive URL 以获取直接下载链接
image_url = "https://drive.google.com/uc?export=download&id=1ZFbJ5pWYv3ZE4SY50Rme7w8iejzKRik4"
# 从 URL 下载图像内容
response = requests.get(image_url)
response.raise_for_status() # 对于错误状态码引发异常
# 从下载的内容中打开图像
crescent_img = Image.open(io.BytesIO(response.content))
# 根据计算出的角度旋转新月图像
rotated_img = crescent_img.rotate(angle_degrees)
# 添加新月图像作为标记
imagebox = OffsetImage(rotated_img, zoom=0.03) # 根据需要调整缩放
# 使用正确的月球位置变量 moon_az 和 moon_alt
ab = AnnotationBbox(imagebox, (moon_az, moon_alt), frameon=False)
ax.add_artist(ab)
plt.show() # 添加此行以显示绘图
```

因此，可以清楚地说明新月相对于太阳的位置（图 11.3）。

![该图表示 2024 年 1 月 12 日从马来西亚槟城观测新月和太阳的位置，水平轴绘制方位角（度），垂直轴绘制高度角（度）。新月被描绘在更高的高度角，并位于太阳的左侧。](img/fig11.3.jpg)

**图 11.3**  带有太阳和月球的观测者地平线。返回正文。⏎

### D. 天空背景生成

下一步涉及创建天空背景。实现需要以下步骤：

```python
from matplotlib.colors import LinearSegmentedColormap # 导入 LinearSegmentedColormap
```

```python
# 天空背景生成
sky = LinearSegmentedColormap.from_list('sky', ['blue','white', 'yellow', 'orange'])
extent = ax.get_xlim() + ax.get_ylim() # 调整为使用当前 xlim 和 ylim
ax.imshow([[0, 0], [1, 1]], cmap=sky, interpolation='bicubic', extent=extent)
```

### E. MABIMS 标准可视化

接下来是在可视化中显示 MABIMS 标准。首先，我们将可视化距角标准。在此图上，距角表示为从太阳中心出发的径向距离。实现代码如下（图 11.4）：

![该插图描绘了 2024 年 1 月 12 日从马来西亚槟城观测新月，月球位于从蓝色到黄色的渐变天空中，轴上标有高度角和方位角。](img/fig11.4.jpg)

**图 11.4**  观测者地平线与太阳和月球位置的可视化。返回正文。⏎



```
from matplotlib.patches import Arc # 导入 Arc 类
# 可视化伸长标准
sun_az_degrees = sun_az
sun_alt_degrees = sun_alt
moon_az_degrees = moon_az
moon_alt_degrees = moon_alt
kriteria_elongasi = 6.4
circle_radius = kriteria_elongasi
# 太阳中心坐标
sun_center_x = sun_az
sun_center_y = sun_alt173
# 半圆参数
radius = kriteria_elongasi
x1 = sun_az−kriteria_elongasi
x2 = sun_az+kriteria_elongasi
# 计算半圆的起始和结束角度
arccos_value_start_angle = np.arccos(((x1 − sun_center_x) / radius))
arccos_value_end_angle = np.arccos(((x2 − sun_center_x) / radius))174
if np.isnan(np.arccos((arccos_value_start_angle))):
    start_angle = 0.000001
else:
    start_angle = 180 − np.degrees(arccos_value_start_angle)
if np.isnan(np.arccos((arccos_value_end_angle))):
    end_angle = 180+0.000001
else:
    end_angle = 180 − np.degrees(arccos_value_end_angle)
print(start_angle,end_angle)
# 创建半圆图形
semicircle_patch = Arc((sun_center_x, sun_center_y), 2 * radius, 2 * radius, theta1=start_angle, theta2=end_angle,
                       fill=False, color=‘blue’, linestyle=‘--’)
# 将半圆图形添加到绘图中
ax.add_patch(semicircle_patch)
```

1.  F. 接下来是高度标准的可视化。高度标准是相对于地平线（0°高度）计算的。实现效果将如图 11.5–11.8 所示：

![该图描绘了 2024 年 1 月 12 日从马来西亚槟城观测新月的情景，展示了月亮在地平线上方渐变天空中的位置，并标注了高度和方位角。](img/fig11.5.jpg)

**图 11.5**  带有太阳和月亮位置及伸长标准的观测者地平线可视化。返回正文。⏎

![该图展示了 2024 年 1 月 12 日从马来西亚槟城观测新月的高度和方位角，描绘了月亮在渐变天空背景下的位置。](img/fig11.6.jpg)

**图 11.6**  带有太阳和月亮位置及伸长和高度标准的观测者地平线可视化。

```
# 可视化高度标准
kriteria_altitude = 3
horizontal_line_y = kriteria_altitude
x1 = 0
x2 = sun_az-kriteria_elongasi
ax.hlines(y=horizontal_line_y,xmin=x1, xmax=x2,color=‘red’, linestyle=‘--’)
x11 = sun_az+kriteria_elongasi
x22 = 360
ax.hlines(y=horizontal_line_y,xmin=x11, xmax=x22,color=‘red’, linestyle=‘--’)
```

1.  G. 添加标志

```
# 加载标志
# 修改了 Google Drive URL 以获取直接下载链接
logo_url = “https://drive.google.com/uc?export=download&id=1_HEq0C3bv33i54HlbrJKD4Zmdxap8Q8a”175
# 从 URL 下载图像内容
response = requests.get(logo_url)
response.raise_for_status() # 对于错误状态码抛出异常
# 从下载的内容中打开图像
logo_img = Image.open(io.BytesIO(response.content))
# 将标志添加到绘图中（右下角）
logo_box = OffsetImage(logo_img, zoom=0.1) # 根据需要调整缩放比例 176
logo_ab = AnnotationBbox(logo_box, (xlim_max – 2.5, sun_alt − 1), frameon=False) # 根据绘图限制调整位置
ax.add_artist(logo_ab)
```

1.  H. 绘制月亮高度线和伸长线

```
# 高度线
ax.vlines(x=moon_az, ymin=0, ymax=moon_alt, color=‘blue’, linestyle=‘--’)177
ax.text(moon_az+0.3, moon_alt/2, f’月亮高度 : {moon_alt:.2f}’, color=‘blue’, fontsize=10, ha=‘left’)
# 伸长线
ax.plot([moon_az, sun_az], [moon_alt, sun_alt], color=‘green’, linestyle=‘--’)
ax.text(sun_az-2, arcl/2-1, f’伸长: {arcl:.2f}’, color =‘green’, fontsize=10, ha=‘left’)
plt.show() # 添加此行以显示绘图
```

178

## 第二个实践：印度尼西亚班达亚齐

### 练习 1

可视化 2025 年 5 月 27 日的新月观测数据，观测地点：印度尼西亚班达亚齐，纬度：5.548290 N，经度：95.323753 East，UTC+7。179



# 安装所需库
!pip install skyfield # 天文计算
!pip install numpy # 数值运算
!pip install scipy # 科学计算
!pip install matplotlib # 绘图库
!pip install tabulate # 美化打印表格

# 导入必要模块
from skyfield import almanac
from skyfield.api import Topos, load
from skyfield import api
import numpy as np
from skyfield.api import N, S, E, W, load, wgs84
from skyfield.api import Topos, load, Angle, GREGORIAN_START
import math
from scipy.ndimage import rotate
import calendar
from tabulate import tabulate
from matplotlib.patches import Arc
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap
import matplotlib.image as mpimg
from matplotlib.offsetbox import OffsetImage, AnnotationBbox
from PIL import Image
import requests
import io # 导入 io 以处理内存中的图像数据

# 加载行星星历数据
planets = load('de421.bsp')
earth = planets['earth']
sun = planets['sun']
moon = planets['moon']
h_maghrib = 0 # 日落小时
m_maghrib = 0 # 日落分钟

# 初始化时间尺度和星历
ts = load.timescale()
eph = api.load('de421.bsp')

# 设置观测地点和时间参数
Lokasi = "印度尼西亚班达亚齐"
lat_titik1 = 5.548290 # 观测点 1 纬度
lon_titik1 = 95.323753 # 观测点经度
tz = 7 # 时区偏移量 (UTC+7)
year = 2025 # 观测年份
month = 5 # 观测月份
day = 27 # 观测日期

# 创建观测者位置对象
location_titik1 = wgs84.latlon(lat_titik1 * N, lon_titik1 * E)
observer_titik1 = eph['Earth'] + location_titik1
print(observer_titik1)

def settime(year, month, day, observer_titik, x):
    """计算天体的落下时间并进行时区调整"""
    # 设置搜索时间范围（当天到次日）
    t0 = ts.utc(year, month, day)
    t1 = ts.utc(year, month, day + 1)
    # 查找天体 x 的落下时间
    t, y = almanac.find_settings(observer_titik, x, t0, t1)
    # 提取 UTC 时间分量
    h_set_transit_notz, m_set_transit_notz, s_set_transit_notz = (int(t.utc.hour)), (int(t.utc.minute)), (int(t.utc.second))
    # 转换为十进制小时并加上时区偏移
    time_set = (h_set_transit_notz + ((m_set_transit_notz) / 60 + s_set_transit_notz / 3600)) + tz
    # 转换回小时、分钟、秒
    h_set, d = divmod(time_set, 1)
    h_set = int(h_set)
    m_set, s = divmod(d * 60, 1)
    m_set = int(m_set + 1 + 4 / 60) # 添加微小调整
    s_set = int(s * 60)
    # 处理秒的溢出
    if s_set >= 60:
        m_set += s_set // 60
        s_set = s_set % 60
    # 处理分钟的溢出
    if m_set >= 60:
        h_set += m_set // 60
        m_set = m_set % 60
    # 确保小时在 24 小时制内循环
    h_set = h_set % 24
    waktu_terbenam = f"{h_set}:{m_set:02}:{s_set:02}"
    return waktu_terbenam

# 计算日落时间
Objek = '太阳'
sun_set = settime(year, month, day, observer_titik1, sun)

# 计算月落时间
Objek = '月亮'
moon_set = settime(year, month, day, observer_titik1, moon)

# 为历史日期设置儒略历截止点
ts.julian_calendar_cutoff = GREGORIAN_START
location = Topos(latitude_degrees=lat_titik1, longitude_degrees=lon_titik1, elevation_m=1)

def settime(year, month, day, observer_titik, x):
    """返回小时和分钟的替代版本"""
    # 与前一个函数类似，但返回数值
    t0 = ts.utc(year, month, day)
    t1 = ts.utc(year, month, day + 1)
    t, y = almanac.find_settings(observer_titik, x, t0, t1)
    h_set_transit_notz, m_set_transit_notz, s_set_transit_notz = (int(t.utc.hour)), (int(t.utc.minute)), (int(t.utc.second))
    time_set = (h_set_transit_notz + ((m_set_transit_notz) / 60 + s_set_transit_notz / 3600))
    h_set, d = divmod(time_set, 1)
    h_set = int(h_set)
    m_set, s = divmod(d * 60, 1)
    m_set = int(m_set + 1 + 4 / 60)
    s_set = int(s * 60)
    if s_set >= 60:
        m_set += s_set // 60
        s_set = s_set % 60
    if m_set >= 60:
        h_set += m_set // 60
        m_set = m_set % 60
    h_set = h_set % 24
    waktu_terbenam = f"{h_set}:{m_set:02}:{s_set:02}"
    return h_set, m_set

# 获取数值格式的日落时间
hsunset, msunset = settime(year, month, day, observer_titik1, sun)

# 创建观测位置对象
boston = earth + Topos(latitude_degrees=lat_titik1, longitude_degrees=lon_titik1, elevation_m=0)

# 计算日落时的太阳位置
sun_astro = boston.at(ts.utc((year), (month), (day), (hsunset), (msunset))).observe(sun)
sun_app = sun_astro.apparent()
sun_alt, sun_az, sun_distance = sun_app.altaz()

# 计算日落时的月亮位置
moon_astro = boston.at(ts.utc((year), (month), (day), (hsunset), (msunset))).observe(moon)
moon_app = moon_astro.apparent()
moon_alt, moon_az, moon_distance = moon_app.altaz()

# 计算月亮和太阳位置之间的差异
beza_altitud_bulan_matahari = abs(moon_alt.degrees - sun_alt.degrees)
daz = abs(moon_az.degrees - sun_az.degrees)
str_date = f'{day}/{month}/{year}'

# 存储观测数据
altitud_bulan = moon_alt.degrees
elongasi = sun_app.separation_from(moon_app).degrees

# 准备表格显示数据
data = [["日期", str_date],
["地点", Lokasi],
["日落时间", sun_set],
["月落时间", moon_set],
["月亮高度", altitud_bulan],
["距角", elongasi],
]
col_names = ["月-日数据", "数值"]

# 创建格式化表格
data_table = (tabulate(data, headers=col_names))

# 创建可视化图表
fig, ax = plt.subplots(figsize=(20, 10))

# 绘制地平线
horizon_angles = np.linspace(0, 360, 720)
horizon_altitudes = np.zeros_like(horizon_angles)
ax.plot(horizon_angles, horizon_altitudes, color='black', linestyle='-', linewidth=1)

# 获取太阳和月亮位置（度）
sun_az = sun_az.degrees
sun_alt = sun_alt.degrees
moon_az = moon_az.degrees
moon_alt = moon_alt.degrees
arcl = elongasi
Location = Lokasi
month_name = calendar.month_name[month]

# 绘制太阳位置
ax.scatter(sun_az, sun_alt, color='orange', label='Sun', zorder=10, s=900)
ax.set_xlabel('方位角 (度)')
ax.set_ylabel('高度角 (度)')
ax.set_title(f'{year}年{month_name} {day}日新月观测数据\n 观测地点: {Location}')

# 根据日月位置设置绘图范围
xlim_max = max(sun_az - (daz * 2), sun_az + (daz * 2))
xlim_min = min(sun_az - (daz * 2), sun_az + (daz * 2))
ax.set_xlim((xlim_min, xlim_max))
ax.set_ylim((sun_alt - 2), (moon_alt + 5))

# 计算月牙朝向角度
opposite = moon_alt - sun_alt
adjacent = (moon_az - sun_az)
angle_rad = math.atan2(opposite, adjacent)
angle_degrees = (math.degrees(angle_rad))

# 加载并旋转月牙图像
image_url = "https://drive.google.com/uc?export=download&id=1ZFbJ5pWYv3ZE4SY50Rme7w8iejzKRik4"
response = requests.get(image_url)
response.raise_for_status()
crescent_img = Image.open(io.BytesIO(response.content))
rotated_img = crescent_img.rotate(angle_degrees)

# 将旋转后的月亮图像添加到绘图中
imagebox = OffsetImage(rotated_img, zoom=0.03)
ab = AnnotationBbox(imagebox, (moon_az, moon_alt), frameon=False)
ax.add_artist(ab)

# 创建天空背景渐变
sky = LinearSegmentedColormap.from_list('sky', ['blue', 'white', 'yellow', 'orange'])
extent = ax.get_xlim() + ax.get_ylim()
ax.imshow([[0, 0], [1, 1]], cmap=sky, interpolation='bicubic', extent=extent)

# 可视化距角标准（6.4°半圆）
kriteria_elongasi = 6.4
circle_radius = kriteria_elongasi
sun_center_x = sun_az
sun_center_y = sun_alt
radius = kriteria_elongasi
x1 = sun_az - kriteria_elongasi
x2 = sun_az + kriteria_elongasi

# 计算半圆的角度
arccos_value_start_angle = np.arccos(((x1 - sun_center_x) / radius))
arccos_value_end_angle = np.arccos(((x2 - sun_center_x) / radius))
if np.isnan(np.arccos((arccos_value_start_angle))):
    start_angle = 0.000001
else:
    start_angle = 180 - np.degrees(arccos_value_start_angle)
if np.isnan(np.arccos((arccos_value_end_angle))):
    end_angle = 180 + 0.000001
else:
    end_angle = 180 - np.degrees(arccos_value_end_angle)

# 在太阳位置周围绘制半圆
semicircle_patch = Arc((sun_center_x, sun_center_y), 2 * radius, 2 * radius,
                       theta1=start_angle, theta2=end_angle, fill=False, color='blue', linestyle='--')
ax.add_patch(semicircle_patch)

# 可视化高度角标准（3°线）
kriteria_altitude = 3
horizontal_line_y = kriteria_altitude
x1 = 0
x2 = sun_az - kriteria_elongasi
ax.hlines(y=horizontal_line_y, xmin=x1, xmax=x2, color='red', linestyle='--')
x11 = sun_az + kriteria_elongasi
x22 = 360
ax.hlines(y=horizontal_line_y, xmin=x11, xmax=x22, color='red', linestyle='--')

# 加载并添加标志
logo_url = "https://drive.google.com/uc?export=download&id=1_HEq0C3bv33i54HlbrJKD4Zmdxap8Q8a"
response = requests.get(logo_url)
response.raise_for_status()
logo_img = Image.open(io.BytesIO(response.content))
logo_box = OffsetImage(logo_img, zoom=0.1)
logo_ab = AnnotationBbox(logo_box, (xlim_max - 2.5, sun_alt - 1), frameon=False)
ax.add_artist(logo_ab)

# 绘制月亮高度线和标签
ax.vlines(x=moon_az, ymin=0, ymax=moon_alt, color='blue', linestyle='--')
ax.text(moon_az + 0.3, moon_alt / 2, f'月亮高度: {moon_alt:.2f}°', color='blue', fontsize=10, ha='left')

# 绘制距角线和标签
ax.plot([moon_az, sun_az], [moon_alt, sun_alt], color='green', linestyle='--')
ax.text(sun_az + 2, arcl / 2 - 1, f'月亮距角: {arcl:.2f}°', color='green', fontsize=10, ha='left')

# 根据 MABIMS 标准确定可见性
if moon_alt >= kriteria_altitude and arcl >= kriteria_elongasi:
    kenampakan = "可见"
    nama_kriteria = "符合 MABIMS 标准"
else:
    kenampakan = "不可见"
    nama_kriteria = "不符合 MABIMS 标准"

# 添加信息框
info_text = (f'月亮数据:\n'
             f'高度角: {moon_alt:.2f}°\n'
             f'距角: {arcl:.2f}°\n'
             f'可见性: {kenampakan}\n'
             f'标准: {nama_kriteria}')
ax.text(xlim_max - 7, moon_alt + 3.5, info_text,
        fontsize=12, ha='left', va='top',
        bbox=dict(facecolor='white', alpha=0.8))

# 添加地平线和标准标签
ax.text(xlim_min + 1, 0.1, "地平线", fontsize=10, ha='left')
ax.text(xlim_min + 1, kriteria_altitude + 0.1, "MABIMS 2021 标准", fontsize=10, ha='left')
plt.show()

# 打印数据表格
print('\n')
print(data_table)



上述代码的结果如图 11.9 所示。

![一张展示印度尼西亚班达亚齐太阳路径的图表，水平轴为太阳方位角（度），垂直轴为高度角（度）。图表颜色从地平线的黄色过渡到蓝色，表示随着太阳移动天空外观的变化。](img/fig11.9.jpg)

**图 11.9**  印度尼西亚班达亚齐太阳位置的可视化。返回正文。⏎

### 练习 2

可视化 2025 年 6 月 25 日的新月观测数据，观测地点：新加坡，纬度：1.290270 N，经度：103.851959 E，时区：UTC+8。

### 练习 3

可视化 2025 年 9 月 22 日的新月观测数据，观测地点：马来西亚吉隆坡，纬度：3.140853 N，经度：101.693207 E，时区：UTC+8。

### 练习 4

可视化 2025 年 10 月 21 日的新月观测数据，观测地点：文莱斯里巴加湾市，纬度：4.890278 N，经度：114.942222 E，时区：UTC+8。

### 练习 5

可视化 2025 年 12 月 20 日的新月观测数据，观测地点：缅甸内比都，纬度：19.7475 N，经度：96.115 E，时区：UTC+6.5。

# 结论

DOI: [10.1201/9781003649120-12](https://doi.org/10.1201/9781003649120-12)

本书所呈现的 Python 编程与伊斯兰天文学的融合，不仅仅是科学与信仰的交汇；它反映了伊斯兰教长期以来重视精确、观测和知识的传统。伊斯兰天文学（Ilmu Falak）在历史上一直是确定礼拜时间、朝向（Qibla）和伊斯兰历（Hijri calendar）等宗教活动的关键领域。在现代，使用 Python 等计算工具增强了这些确定的准确性、可重复性和清晰度。

在本书中，我们系统地探讨了如何利用 Python 来建模和计算与伊斯兰实践相关的关键天文现象。从基础的编程技能开始，我们逐步深入到包括太阳中天、影长分析和新月可见性预测在内的高级计算。我们介绍了`Skyfield`库作为核心工具，强调了其直接与天文数据接口并高精度模拟天体运动的能力。

在第 5 章至第 7 章中，我们演示了如何计算朝向（Qibla）的方向，并确定诸如祖赫尔（Zuhur）、阿萨尔（Asar）、麦格里布（Maghrib）、尔沙（Isya’）、晨曦（Syuruk）和法吉尔（Subh）等礼拜时间。这些计算基于真实的天文参数，如太阳高度角、时差方程和观测者位置。我们强调了考虑海拔、大气折射和太阳赤纬的重要性，这些因素在手动估算中常被忽略。我们还提供了可视化，以帮助学习者理解太阳相对于地球表面的底层逻辑和运动。

在第 8 章中，我们转向了观月（moonsighting），这是一个在穆斯林世界兼具科学和社会学意义的主题。在这里，读者了解了确定月亮高度、月龄、距角和方位角的方法，这些对于验证新月（hilal）的可见性都起着至关重要的作用。通过案例研究和实际示例，读者学习了如何提取有助于新月可见性报告和伊斯兰历制定的有意义数据。

第 9 章和第 10 章重点介绍了支持理解和教授天文学（Falak）的可视化技术。借助 Python 的图形功能，学习者可以绘制朝向方向、太阳方位角以及不同礼拜时间的太阳位置。这些可视化输出不仅服务于教学目的，还有助于有效验证和传达数据，特别是在官方或社区层面的天文学判定中。

最后，在第 11 章中，我们利用来自马来西亚和印度尼西亚的真实观测场景，探讨了新月观测数据的可视化。这些实际示例将数据、可见性和伊斯兰历准确性等主题联系在一起，表明观测与计算必须相辅相成。

通过将现代计算技能与经典的伊斯兰天文学知识相结合，本教材旨在培养新一代的穆斯林学者、学生和专业人士，使他们能够自信地将科学方法应用于宗教义务。这种跨学科技能不仅加深了对伊斯兰仪式的理解，还促进了更广泛的科学素养和批判性思维。

我们希望本书能成为更多穆斯林，特别是高等教育和宗教机构的学生，探索伊斯兰天文学作为学术和精神追求的门户。当我们拥抱现代科学的工具时，我们延续了伟大的穆斯林天文学家如比鲁尼（Al-Biruni）、花拉子密（Al-Khwarizmi）和图西（Al-Tusi）的遗产，他们体现了理性、启示与观测之间的和谐。

愿本书激发对知识更深的热爱，对礼拜精确性的重新承诺，以及技术在服务我们的信仰和社区方面更强大的整合。

**真主至知（Wallāhu a‘lam）**

# 参考文献

1.  Abas, A.-M., Safiai, M. H., Hasan, S. A., Azam, A. I., & Hussaini, R. (2022). Penentuan Waktu Ibadah Solat dan Puasa di Bangunan Pencakar Langit [确定摩天大楼中的礼拜和斋戒时间]. BITARA International Journal of Civilizational Studies and Human Sciences, *6*(1), 53–59.返回正文。⏎

2.  Adegoke, K. A. (2013). Ikhtilaf on moon sighting among Nigerian Muslims within the framework of Shari'ah. Journal of Arabic and Islamic Studies, *7*(2), 140–156.返回正文。⏎

3.  Adegoke, K. A. (2017). Ādam al-Ilūrī and neo-ijtihād: An examination of his legal views on Ramadān fasting in Nigeria. Journal of Arabic And Islamic Studies, *20*(1), 11–25.返回正文。⏎

4.  Ali, M. (2015). Is the British weather anti-Islamic? Prayer times, the ulama and application of the shari’a. Contemporary Islam, *9*(2), 171–187\. [`doi.org/10.1007/s11562-014-0318-7`](https://doi.org/10.1007/s11562-014-0318-7)返回正文。⏎

5.  Al-Rajab, M., Loucif, S., & Al Risheh, Y. (2023). Predicting new crescent moon visibility applying machine learning algorithms. Scientific Reports, *13*(1), 6674\. [`doi.org/10.1038/s41598-023-32807-x`](https://doi.org/10.1038/s41598-023-32807-x)返回正文。⏎

6.  Amin, M. F. (2018). Global Rasdhul Qibla: The probability of four times in a year study. Jurnal Penelitian, 15(2) 175–188.返回正文。⏎

7.  Asrin, A., Hapsari, G. I., & Mutiara, G. A. (2018). Development of Qibla direction cane for blind using interactive voice command. 2018 *6th International Conference on Information and Communication Technology (ICoICT)*, 216–221\. [`doi.org/10.1109/ICoICT.2018.8528769`](https://doi.org/10.1109/ICoICT.2018.8528769)返回正文。⏎

8.  Blank, J., & Deb, K. (2020). Pymoo: Multi-objective optimization in Python. IEEE Access, *8*(*1*), 89497–89509\. [`doi.org/10.1109/ACCESS.2020.2990567`](https://doi.org/10.1109/ACCESS.2020.2990567)返回正文。⏎

9.  Elmhamdi, A., Roman, M. T., Peñaloza-Murillo, M. A., Pasachoff, J. M., Liu, Y., Al-Mostafa, Z. A., Maghrabi, A. H., Oloketuyi, J., & Al-Trabulsy, H. A. (2024). Impact of the eclipsed sun on terrestrial atmospheric parameters in desert locations: A comprehensive overview and two events case study in Saudi Arabia. Atmosphere, *15*(1), 62\. [`doi.org/10.3390/atmos15010062`](https://doi.org/10.3390/atmos15010062)返回正文。⏎



10. Faid, M. S., Husien, N., Shariff, N. N. M., Ali, M. O., Hamidi, Z. S., Zainol, N. H., & Sabri, S. N. U. (2016). 使用天空质量计监测马来西亚选定区域的光污染水平及其对天体肉眼可见范围的影响。2016 年工业工程、管理科学与应用国际会议 (ICIMSA), 1–6\. [`doi.org/10.1109/ICIMSA.2016.7504020`](https://doi.org/10.1109/ICIMSA.2016.7504020)返回正文。⏎

11. Faid, M. S., Md Shariff, N. N., & Hamidi, Z. S. (2019). 光污染对可持续性的风险。ASM 科学杂志, *12*(特刊 2), 134–142.返回正文。⏎

12. Faid, M. S., Mohd Nawawi, M. S. A., & Mohd Saadon, M. H. (2023). HilalPy：月牙可见性标准分析工具。ascl:2307.031-ascl:2307.031.返回正文。⏎

13. Faid, M. S., Mohd Nawawi, M. S. A., & Mohd Saadon, M. H. (2024). 使用 Python 设计、开发和分析月牙可见性标准。CRC 出版社。192 返回正文。⏎

14. Faid, M. S., Mohd Nawawi, M. S. A., & Norman, M. P. (2021). 从 Maqasid Shariah 视角看光污染的可持续性问题。教法管理与研究杂志, *26*(2), 1–9\. [`doi.org/10.33102/jfatwa.vol26no2.390`](https://doi.org/10.33102/jfatwa.vol26no2.390)返回正文。⏎

15. Faid, M. S., Nawawi, M. M., & Saadon, M. M. (2023). 基于集成月牙数据库的月牙可见性标准分析工具。天文学与计算, *45*(*1*), 100752.

16. Faid, M. S., Nawawi, M. S. A. M., Wahab, R. A., & Ahmad, N. (2023). HilalPy：分析月牙观测标准的软件。软件影响, *18*, 100593.返回正文。⏎

17. Faid, M. S., Mohd Nawawi, M. S. A., Mohd Saadon, M. H., Wahid, K., & Norman, P. (2025). 确定新希吉拉月的方法：从伊斯兰教法学视角的主题综述。马来西亚教法与法律杂志, *13*(1), 75–99\. [`doi.org/10.33102/mjsl.vol13no1.687`](https://doi.org/10.33102/mjsl.vol13no1.687)返回正文。⏎

18. Faid, M. S., Nahwandi, M. S., Nawawi, M. S. A. B. M., Zaki, N. B. A., & Saadon, M. H. M. (2022). 使用太阳阴影开发朝向判定器。伊斯兰研究在线杂志, *9*(1), 89–102.返回正文。⏎

19. Faid, M. S., Nawawi, M. S. A. M., Saadon, M. H. M., Ahmad, N., & Ali @ Mat Zin, A. (2022). 中世纪月牙可见性标准的伊斯兰历史回顾。Al-Tamaddun 杂志, *17*(1). [`doi.org/10.22452/JAT.vol17no1.9`](https://doi.org/10.22452/JAT.vol17no1.9)返回正文。⏎

20. Faid, M. S., Shariff, N. N. M., Hamidi, Z. S., Kadir, N., Ahmad, N., & Wahab, R. A. (2018). 受光污染的暮光天空亮度的半经验建模。马来西亚物理杂志, *39*(2), 30059–30067.返回正文。⏎

21. Faid, M. S., Shariff, N. N. M., Hamidi, Z. S., Sabri, S. N. U., Zainol, N. H., Husien, N. H., & Ali, M. O. (2016). 使用天空质量计监测马来西亚选定区域的光污染水平及其对天体肉眼可见范围的影响。工业工程与管理科学杂志, *2016*(1), 1–18\. [`doi.org/10.13052/jiems2446-1822.2016.007`](https://doi.org/10.13052/jiems2446-1822.2016.007)返回正文。⏎

22. Faid, M. S., Shariff, N. N. M., Hamidi, Z. S., Wahab, R. A., Ahmad, N., Mohd Nawawi, M. S. A., & Nahwandi, M. S. (2024). 光污染对暮光天空亮度剖面的改变。科学报告, *14*(1), 26682.返回正文。⏎

23. Faid, M. S., Nawawi, M. S. A. M., Saadon, M. H. M., Wahab, R. A., Ahmad, N., Nahwandi, M. S., Ahmed, I., & Mohamed, I. (2024). 现代月牙可见性标准的评估与回顾。伊卡洛斯, *412*, 115970.返回正文。⏎

24. Faid, M. S., Nawawi, M. S. A. M., Saadon, M. H. M., Nahwandi, M. S., Shariff, N. N. M., Hamidi, Z. S., Wahab, R. A., Norman, M. P., & Ahmad, N. (2023). 月牙观测报告的确认方法。新天文学, *103*, 102063–102063\. [`doi.org/10.1016/j.newast.2023.102063`](https://doi.org/10.1016/j.newast.2023.102063)返回正文。⏎

25. Gharaybeh, M. (2025). 在确定希吉拉月开始时对天文计算的教法依赖。载于 H. M. K. Al Naimiy, H. M. Elmehdi, & I. A. Shehadi (编), 第 14 届阿拉伯天文学与空间科学联盟阿拉伯会议论文集 (第 420 卷, 第 160–177 页)。Springer Nature Singapore. [`doi.org/10.1007/978-981-96-3276-3_13`](https://doi.org/10.1007/978-981-96-3276-3_13)返回正文。⏎

26. Holwerda, B. W., Trenti, M., Clarkson, W., Sahu, K., Bradley, L., Stiavelli, M., Pirzkal, N., Marchi, G. D., Andersen, M., Bouwens, R., Ryan, R., Vledder, I. V., & Vlugt, D. V. D. (2016). 勘误：“银河系红矮星在 BoRG 调查中；银河系标高与 WFC3 成像中矮星分布” (2014, ApJ, 788, 77)。天体物理学杂志, 825(1), 82\. [`doi.org/10.3847/0004-637X/825/1/82`](https://doi.org/10.3847/0004-637X/825/1/82)193 返回正文。⏎

27. Huda, N., Zaki, A., Ali, A. K., Wahab, R. A., & Niri, M. A. (2014). 使用 Rubu‘ Mujayyab 确定马来西亚的晨礼时间：The determination of Subuh prayer time by using Rubu‘ Mujayyab in Malaysia。教法学杂志, *11*(11), 97–118.返回正文。⏎

28. Ilyas, M. (1984). 伊斯兰历法、时间和朝向天文计算的现代指南。载于 伊斯兰历法天文计算的现代指南。 [`ui.adsabs.harvard.edu/abs/1984mgta.book.....I`](https://ui.adsabs.harvard.edu/abs/1984mgta.book.....I)返回正文。⏎

29. Ilyas, M. (1997). 伊斯兰历法天文学 (第 1 版)。A. S. Nordeen.返回正文。⏎

30. Izzuddin, A., Imroni, M. A., Imron, A., & Mahsun, M. (2022). 中爪哇村庄的日食文化神话：伊斯兰认同与地方传统之间。HTS 神学研究 / 神学研究, *78*(4). [`doi.org/10.4102/hts.v78i4.7282`](https://doi.org/10.4102/hts.v78i4.7282)返回正文。⏎

31. Junaidi, A. (2022). 使用天文数字成像的 Syahadah Rukyatulhilal：从主观到客观。De Jure: 法律与教法杂志, *14*(1), 58–74\. [`doi.org/10.18860/j-fsh.v14i1.15062`](https://doi.org/10.18860/j-fsh.v14i1.15062)返回正文。⏎

32. King, D. A. (1993). 服务于伊斯兰的天文学。Routledge.返回正文。⏎

33. Lairgi, Y. (2025). 当天文学遇见人工智能：摩洛哥的 Manazel 月牙可见性预测。arXiv. [`doi.org/10.48550/ARXIV.2503.21634`](https://doi.org/10.48550/ARXIV.2503.21634)返回正文。⏎

34. Loucif, S., Al-Rajab, M., Abu Zitar, R., & Rezk, M. (2024). 迈向全球月历：一种机器学习驱动的月牙可见性预测方法。大数据杂志, *11*(1), 114\. [`doi.org/10.1186/s40537-024-00979-6`](https://doi.org/10.1186/s40537-024-00979-6)返回正文。⏎

35. Meeus, J. (1991). 天文算法。Willmann-Bell.返回正文。⏎



36.  Mehare, H. B., Anilkumar, J. P., & Usmani, N. A. (2023). Python 编程语言。收录于 M. “Sufian” Badar (编), *生物学家应用机器学习指南* (第 27–60 页). Springer International Publishing. [`doi.org/10.1007/978-3-031-22206-1_2`](https://doi.org/10.1007/978-3-031-22206-1_2)返回正文。⏎

37.  Mohd Nawawi, M. S. A., Faid, M. S., Saadon, M. H. M., Wahab, R. A., & Ahmad, N. (2024). 东南亚希吉拉月份的确定：宗教、科学与文化背景之间的例证。*Heliyon*, *10*(20). Scopus. [`doi.org/10.1016/j.heliyon.2024.e38668`](https://doi.org/10.1016/j.heliyon.2024.e38668)返回正文。⏎

38.  Mustapha, A. S., Zainol, N. Z. N., Mohammad, C. A., Khalim, M. A., Muhammed, N. K. W., & Faid, M. S. (2024). Al-Fatani 关于伊斯兰家庭法的观点：来自《Hidayah Al-Muta’allim Wa’Umdah Al-Muta’alim》的见解。Journal of Islamic Thought and Civilization, *14*(1), 247–265\. [`doi.org/10.32350/jitc.141.15`](https://doi.org/10.32350/jitc.141.15)返回正文。⏎

39.  Muztaba, R., Malasan, H. L., & Djamal, M. (2023). 用于新月检测与识别的深度学习：在机器人月球望远镜系统收集的观测月球数据集上实现 Mask R-CNN。Astronomy and Computing, *45*, 100757\. [`doi.org/10.1016/j.ascom.2023.100757`](https://doi.org/10.1016/j.ascom.2023.100757)返回正文。⏎

40.  Niri, M. A., Jamaludin, M. H., Nawawi, M. S. A. M., Zaki, N. A., & Wahab, R. A. (2023). 从伊斯兰史学角度看自古代至伊斯兰文明的天文学发展。Journal of Al-Tamaddun, *18*(1), 169–177\. Scopus. [`doi.org/10.22452/JAT.vol18no1.14`](https://doi.org/10.22452/JAT.vol18no1.14)返回正文。⏎

41.  Ozgur, C., Colliau, T., Rogers, G., & Hughes, Z. (2021). MatLab 对比 Python 对比 R。Journal of Data Science, *15*(3), 355–372\. [`doi.org/10.6339/JDS.201707_15(3).0001`](https://doi.org/10.6339/JDS.201707_15(3).0001)194 返回正文。⏎

42.  Rabbat, N. (1996). 爱资哈尔清真寺：开罗历史的建筑编年史。Muqarnas, *13*, 45\. [`doi.org/10.2307/1523251`](https://doi.org/10.2307/1523251)返回正文。⏎

43.  Rasyid, M., Aseri, M., Izzuddin, A., Faid, M. S., Aseri, A. F., & Sukarni, S. (2024). 印度尼西亚乌里玛委员会法特瓦研究。Journal of Law and Governance, *7*(1), 45–62.返回正文。⏎

44.  Rasyid, M., Aseri, M., Sukarni, Akh. Fauzi Aseri, & Faid, M. S. (2023). 科学及其在伊斯兰法律思想变革中的作用（基于印度尼西亚乌里玛委员会法特瓦因近期科学发现而变化的分析）。*Syariah:* *Jurnal Hukum Dan Pemikiran*, *23*(2), 120–137.返回正文。⏎

45.  Razzak, A. (2024). 通过 Python 程序进行地球物理分析以预测日出、日落和礼拜时间。Jurnal Fizik Malaysia, *45*(1), 10019–10027.返回正文。⏎

46.  Rhodes, B. C. (2011). PyEphem：Python 的天文星历表。*Astrophysics Source Code Library, record* Ascl:1112.014.返回正文。⏎

47.  Rubin, U. (2017). 早期伊斯兰教中的晨礼与昏礼。收录于 G. Hawting (编), 伊斯兰仪式的发展 (第 1 版, 第 105–129 页). Routledge. [`doi.org/10.4324/9781315240312-9`](https://doi.org/10.4324/9781315240312-9)返回正文。⏎

48.  Schumm, W. R. (2020). 早期（公元 622-900 年）穆斯林确定礼拜方向（朝向）的准确度如何？*Religions*, *11*(3), 102\. [`doi.org/10.3390/rel11030102`](https://doi.org/10.3390/rel11030102)返回正文。⏎

49.  Shariff, N. N. M., Faid, M. S., & Hamidi, Z. S. (2016). 伊斯兰新月软件：现状。收录于 K. J. Kim & N. Joukov (编), 信息科学与应用 (ICISA) *2016* (第 376 卷, 第 1069–1079 页). Springer Singapore. [`doi.org/10.1007/978-981-10-0557-2_102`](https://doi.org/10.1007/978-981-10-0557-2_102)返回正文。⏎

50.  Shariff, N. N. M., Hamidi, Z. S., & Faid, M. S. (2017). 光污染对伊斯兰新月（hilal）观测的影响。International Journal of Sustainable Lighting, *19*(1), 10–14\. [`doi.org/10.26607/ijsl.v19i1.61`](https://doi.org/10.26607/ijsl.v19i1.61)返回正文。⏎

51.  Syazwan Faid, M., Mohd Nawawi, M. S. A., Saadon, M. H. M., & Ahmad, N. (2025). 现代新月可见性标准综述。Malaysian Journal of Science, *44*(1), 101–120\. [`doi.org/10.22452/mjs.vol44no1.12`](https://doi.org/10.22452/mjs.vol44no1.12)返回正文。⏎

52.  Wahidi, A., Yasin, N., & Kadarisman, A. (2019). 印度尼西亚和马来西亚伊斯兰月份开始的确定：程序与社会状况。ULUL ALBAB Jurnal Studi Islam, *20*(2), 322–345\. [`doi.org/10.18860/ua.v20i2.5913`](https://doi.org/10.18860/ua.v20i2.5913)返回正文。⏎

53.  Wahyuni, S., Samsuddin, S., & Hamzah, E. (2022). 基于天文学（Google Earth）的朝向准确性分析，伊斯兰法视角。Journal of Islam and Science, *9*(1), 39–45\. [`doi.org/10.24252/jis.v9i1.30111`](https://doi.org/10.24252/jis.v9i1.30111)返回正文。⏎

54.  Yildirim, F., Kadi, F., & Sahin, S. L. (2024). 基于 MATLAB GUI 开发朝向应用的新界面。*Survey Review*, 1–15\. [`doi.org/10.1080/00396265.2024.2411186`](https://doi.org/10.1080/00396265.2024.2411186)返回正文。⏎

55.  Yusuf, H. (2010). 剖腹产月亮分娩：计算、月相观测与先知之道。Zaytuna Institute.返回正文。⏎

195

# 索引

*   A

*   爱资哈尔清真寺, 3

*   昏礼, 6, 53–68, 142–148, 166

*   Astropy, 6

*   B

*   希吉拉月份的开始, 6

*   C

*   天体事件, 2, 3

*   Python 中的条件语句

    *   基本控制结构, 16

    *   else 语句, 15

    *   if 语句, 15

    *   `print()`函数, 17

    *   在条件中使用'or', 15

*   D

*   Datetime 模块, 21–22

*   DE440s 星历表, 24–25

*   度、分、秒 (DMS), 18, 101

*   马来西亚伊斯兰发展部 (JAKIM), 1, 2

*   DMS, *参见* 度、分、秒

*   E

*   开斋节, 2, 8

*   星历表, 24, 34

*   时差方程, 35

    *   计算, 36–38

    *   定义, 36

    *   太阳时 *对比* 钟表时, 35

*   ESO, *参见* 欧洲南方天文台

*   欧洲南方天文台 (ESO), 5

*   F

*   每日五次礼拜 *(Salah),* 1

*   G

*   Google Colab 仓库 (Google Colab), 1, 11, 32

    *   礼拜时间计算, 12

    *   二维码, 1, 2

*   Google Earth 朝向服务, 3

*   H

*   朝觐, 2

*   希吉拉历, 2, 7, 188

*   *Hisab* (天文计算), 2

*   I




# IAU 1980 模型
24

# 伊斯兰历
8, 189

# Istiwa’ A‘zam
33, 34

### Isya’
6, 72–83, 153–159, 167

# J
## JAKIM
*参见* 马来西亚伊斯兰发展部

## 喷气推进实验室 (JPL)
25

## JPL
*参见* 喷气推进实验室

# K
## 天房
2, 3, 27, 28, 33

## *Kamal*
3

# L
### 循环
22–23

## 新月观测
168
### 使用 Matplotlib 进行可视化
168
#### 印度尼西亚班达亚齐
178–187
#### 马来西亚槟城
168–175

# M
### Maghrib
6, 68–72, 148–153, 167

## 麦加
2, 3, 33, 72, 126

## Matplotlib
107, 168

### 月相观测
99, 106, 188
#### 方位角差异
104
#### 月球的几何位置
99–101, 103, 105
#### 滞后时间
102
#### 月球合
104
#### 月落时间
101–102
#### 日落时间
101

## 清真寺祈祷空间
2

## 英国穆斯林理事会
2

# N
## 新月 (hilal)
2, 6, 7, 9, 105, 168, 170

## 新希吉拉历月份的确定
7, 99
### 开始
6
#### 计算
8
#### 复杂性
9
#### 新月位置
9
#### 祈祷时间
10
## 朝向方向
10
### 现代技术
8
### 月相观测
99
#### 方位角差异
104
#### 月球的几何位置
99–101, 103, 105
#### 滞后时间
102
#### 月球合
104
#### 月落时间
101–102
#### 日落时间
101
### 社会和经济影响
8

## NumPy
5, 6, 24, 130, 168

# P
## PIP
*参见* Pip Installs Packages

### Pip Installs Packages (PIP)
19–20, 36

### 极坐标图
107
#### 通用极坐标图
108, 109
#### 带朝向方向
113, 114
#### 朝向方向与太阳方位角
121–128
#### 带朝向位置
110, 111
#### 太阳方位角计算
114–118, 121

## 北极星 (Polaris)
3

## 祈祷时间计算
6, 10, 48
### Asar
53–68
### Isya’
72–83
### Maghrib
68–72
## Subh’
87–98
## 祈祷时间的太阳位置
*参见* 祈祷时间的太阳位置
### Syuruk
83–87
### Zuhr (Dhuhr)
48–53

## 祈祷时间表
7

## PyEphem
24

## PyPI
*参见* Python Package Index

## Python
4
### datetime 模块
21–22
### 循环
#### 'for' 循环
22
#### 'while' 循环
23
### Pip Installs Packages (PIP)
19–20
### Skyfield
24–26

## Python 基本操作
### 加法
12
### 将度转换为弧度
14
### 除法
13
### 指数运算
13
### 导入 math 模块
14
### 整数除法
13
### 取模
13
### 乘法
13
### 减法
12
### 三角函数
14

## Python Package Index (PyPI)
20, 24

## Python 软件基金会
4

# Q
## 朝向方向
2, 3, 5, 7, 107
#### 计算
10
### 确定
6

## 朝向计算
27
### 槟城的方向
29–32
### 公式
27–29
## Rashdul Qibla
*参见* Rashdul Qibla
### 位置的三个点
27

## 朝向罗盘可视化
107
### 极坐标图
107
#### 通用极坐标图
108, 109 197
#### 带朝向方向
113, 114
#### 朝向方向与太阳方位角
121–128
#### 带朝向位置
110, 111
#### 太阳方位角计算
114–118, 121

# R
## 斋月
2, 8, 9, 105

### Rashdul Kiblat
41–47, 107

## Rashdul Qibla
33
### 时差方程
35
#### 计算
36–38
#### 定义
36
#### 太阳时 *与* 时钟时间
35
### 太阳位置
34
### Rashdul Kiblat
41–47
## 太阳赤纬
38–40

## *Rukyah*
2

# S
## *Salat al-Khusuf* (日食祈祷)
3

## Skyfield Python 库
24–26, 99

## 太阳俯角
72, 80, 87

## 太阳中天
48, 56, 62

## 州法拉克委员会
7

## Subh
6, 160–166

## Subh’
87–98

## 太阳赤纬
38–40

## 祈祷时间的太阳位置
129
### Asar 祈祷时间
142–148, 166
### Isya’ 祈祷时间
153–159, 167




*   昏礼时间，148–153，167
*   晨礼时间，160–166
*   太阳高度角计算，133–137
*   可视化，129–133
*   晌礼时间，137–142，166
*   日出，83–87
*   U
*   乌姆·库拉历，2
*   副朝，2
*   美国海军天文台，68
*   协调世界时 (UTC)，139
*   全球朝向（基布拉）方向计算，28
*   UTC，*参见* 协调世界时
*   V
*   甚大望远镜 (VLT)，5
*   VLT，*参见* 甚大望远镜
*   VSOP87 行星理论，24
*   Z
*   晌礼 (Dhuhr)，6，48–53，137–142，166
