

# R 和 Python 数据可视化

### 前言

这本手册的构想源于我注意到的一件让我驻足反思的事情。我看到的是，当我向一个对数据可视化略知一二的人提及*数据可视化*时，或许还会补充说它涉及用*图形*（有时甚至是*交互式图形*）来表示数据和数据分析结果，对方的反应往往是好奇中带着一丝困惑——这个名字听起来不错，但它到底是什么呢？毕竟，如果我们有一个数据表并想生成一个图表，难道在菜单中搜索、选择想要创建的图表样式化图形并点击一下还不够吗？真的有那么多内容需要讲，足以填满一整本书吗？当我进一步补充说，我所谈论的图形工具与办公自动化中的图形工具完全不同，而且说实话，它甚至不止于图形（即使是交互式的），还有*仪表板*，即数据可视化的最新演进形式，此时会创建真正的动态Web应用程序，那么对话者的表情通常会掠过一丝忧虑。在那一刻，我通常会亮出王牌，说数据可视化中还包括地图，地理地图——为什么不呢？——那些也是数据，是空间数据、地理数据，而地图是通过缩放、标记、彩色区域以及制图地图来制作的，你可以处理纽约、东京、巴黎、罗马、新德里等任何地方的地图。

到那时，对话者通常会显得困惑不解，他们从日常经验中获得的参照已经失效，真的不知道数据可视化到底是怎么回事，只知道似乎确实有很多内容可讲，足以填满一整本书。

如果有人在这位对话者身上看到了自己的影子，请放心，你有很多同伴。这里的“好”是字面意思而非比喻，因为数据可视化是数据科学的灰姑娘，许多人钦佩它却总是保持一定距离，它总是最后登场，并且在关键时刻被迫退让，因为没有足够的时间去教授、学习或实践它。然而，经常发生的情况是，那些有机会学习和实践它的人，感觉到它可能非常有趣，肯定能证明在无数领域中都有用且适用。这是由于数据可视化具有一个在数据分析或代码开发中所缺乏的特性：*它能激发视觉创造力与逻辑思维*。即使是统计学家和程序员也使用创造力，否认这一点的人从未真正成为过这两者中的任何一种，但那是逻辑创造力。在数据可视化中，数据科学中另一个常被忽视的维度开始发挥作用，*视觉语言与计算逻辑相结合*，这意味着数据以一种不再仅仅是逻辑和符号化的、同时也是感知和感官的形式来呈现，形状与色彩开始发挥作用，曾经被动的观察者开始互动，或者地理区域的投影突然变成了可用于视觉交流的工具。数据可视化传达了不同的知识和逻辑，其表达形式始终具有双重性：对于提供数据的计算性，以及对于与观察者交流所使用的语言的视觉性和有时的交互性。这里的内容足以填满不止一本书，事实上，本书所包含的只是关于数据可视化论述的一部分，即更偏向实践和操作的部分，其他出版物则从互补的角度探讨数据可视化，例如图形的美学构成、视觉交流背后的故事叙述，以及视觉语言的句法和语义，连同感官感知和心理学，每个主题都有很多内容可讲。所有这些对于全面理解数据可视化的目标和范围都至关重要，但它们加在一起无法塞进一本手册，除非以非常肤浅的方式呈现，因此几乎每一本关于数据可视化的书都更明确地聚焦于其中几个方面。本书致力于更偏向操作和计算的问题，因为你需要了解现代数据可视化工具背后的底层逻辑，你需要了解并实践这些工具，它们并非都一样，“随便挑一个最容易用的就行了”绝对不是一个好建议，而且考虑到专有数据可视化工具市场的活跃，很容易忘记开源工具，而它们实际上可以与专有工具相媲美，甚至常常超越后者；可能需要多一点初始努力，但不会太多。

总而言之，数据可视化可能值得在教育项目中得到更好的重视，并被认可为一门连贯且不断发展的学科。学习和实践它可能会非常有趣，它也可能让你驻足反思用视觉语言交流数据科学成果的工具，它包含了来自不同学科的许多不同方面，既有理论也有实践，所有这些都汇聚并交织成一个连贯的知识体系。这些都是好奇之人所欣赏的良好特质。数据可视化的灰姑娘角色可以通过承认其教育和专业价值，以及同样重要的创造性激励来克服。

2024年10月8日

马可·克雷莫尼尼
米兰大学

### 引言

当你向一个不了解*数据可视化*的人提及它时，或许会补充说它涉及数据和数据分析的结果，并以*图形*呈现，有时甚至是*交互式*的。你观察到的反应往往是，对方看起来很感兴趣，但并不确切知道它具体包含什么。毕竟，如果我们有一个数据表并想生成一个图表，难道不是打开常用的应用程序，进入某个下拉菜单，选择你想要创建的图表的样式化图形，然后点击一下就够了吗？难道有那么多内容需要讲，足以填满一整本书吗？在那一刻，当你察觉到对话者想到的是那个著名的电子表格产品时，你可能会补充说，书中描述的图形工具与办公自动化软件中的工具完全不同。而且，说实话，我们甚至不止步于图形，即使是交互式的，还有*仪表板*，即数据可视化的最新演进形态——当它转化为动态Web应用程序时。要获得仪表板，仅仅点击菜单是不够的，你必须深入探究其内在逻辑和机制。这时，对话者的表情通常会掠过一丝担忧，而你可以打出你的王牌，说数据可视化中还有*地图*，地理地图，当然，这些也是由数据制成的：空间数据和地理数据。地图可以使用许多可用的部件来制作，例如缩放、标记和彩色区域；我们甚至超越了简单的地图，因为还有具有制图质量图层的制图地图，例如罗马、威尼斯、纽约、最著名的以及不那么著名的城市和地方的地图，可能包含非常详细的地理信息。

到那时，对话者很可能已经失去了从通常使用办公自动化产品经验中获得的参照，真的不知道这数据可视化是什么了，只知道似乎有很多内容可讲，足以填满一整本书。如果有人在这个想象的对话者身上看到了自己的影子（老实说，这想象在某种程度上是真实的），要知道你并不孤单。这里的“好”是字面意思而非比喻，因为数据可视化有点像数据科学的灰姑娘，许多人从远处钦佩它，它在项目中最后才出现，有时没有得到应有的关注。然而，许多人一旦有机会学习和实践它，就会感觉到它可能既有趣又令人愉快，它肯定能被证明是有用的，并且可以应用于无数的领域、情境和成果。这归功于数据可视化拥有的一种特性，而这种特性在传统的数据分析或代码开发中是缺失的：*它同时激发视觉创造力和逻辑思维*。即使是统计学家和程序员也使用创造力，否认这一点的人从未真正实践过这些学科中的任何一种，但那是逻辑创造力。在数据可视化中，数据科学的另一个通常被忽视的维度开始发挥作用，*视觉语言与计算逻辑相结合*，以一种不再仅仅是逻辑和形式化的，而且是感知和感官的表达形式来呈现数据，通过形状、颜色、空间的使用和投影发挥作用，并且总是伴随着发起者希望传达的意义，而观察者会进行解读，通常是主观的。数据可视化传达不同的知识和逻辑，其表达形式始终具有双重灵魂：对于提供数据的计算部分是计算性的，对于与观察者交流所使用的语言是视觉的，有时是交互性的。数据可视化始终具有双重性质：就其方法、技术和工具而言，它是数据科学的关键组成部分；它也是讲故事；从数据中产生视觉表现的人讲述一个故事，这个故事可能有不同的形式，并可能产生不同的反应。这足以填满不止一本书。

### 作品组织：基础与高级内容

本文分为四个部分，已在前面的引言中提及。*第一部分*介绍了使用Python和R进行数据可视化的*基础*，这两种语言和环境是数据科学的参考标准，用于创建*静态图表*，作为先前数据整理（导入、转换）和分析活动的直接结果。第一部分的参考库是Python的*Seaborn*和R的*ggplot2*。它们都是现代的开源图形库，并且在不断发展，都由*核心开发者*制作，并得到各自*社区*的贡献，这些社区规模庞大且活跃，致力于持续创新。*Seaborn*是两者中较新的一个，部分代表了Python传统*matplotlib图形库*的演进接口，使其功能更强大，并丰富了现代数据可视化中流行的特性和图表类型。*Ggplot2*是R的传统图形库，被一致认为是有史以来最好的图形库之一，无论是在开源还是专有领域。Ggplot充满了高级功能，并且在不断发展，它接收来自各个科学和应用领域的研究人员和开发者的贡献。对于任何接触数据可视化的人来说，这是一个绝对无法避免的工具。两者有不同的设置，Seaborn更传统，有一系列函数和选项用于支持不同类型的图表。而ggplot则通过叠加图形层次来组织，根据一种被称为*图形语法*的设置，这种设置被一些最流行的数字图形工具所共享，并且由于其允许的极端灵活性，适用于开发甚至非常规类型的图形。第一部分涵盖了大约三分之一的内容。

**第二部分**介绍了*Altair*，一个能够生成HTML和JSON格式交互式图形的Python库，以及位图（PNG和JPG）和矢量（SVG）格式的静态版本。Altair是一个年轻但稳固的图形库，因为它在各方面都代表了*Vega-Lite*的现代接口，后者是一个在Web应用程序中具有悠久传统的图形库，这得益于其JSON格式的声明式语法。Altair为典型的数据科学用例提供了与Vega-Lite相同的面向Web的功能，其语法支持定义叠加的图形图层和美学组合，易于使用且与类似工具通用。第二部分的难度比第一部分高，但对于已经掌握了第一部分提供的基础知识的人来说，肯定是可以达到的。第一部分和第二部分大约涵盖了作品的一半。

第三和第四部分代表了**高级**数据可视化内容。难度增加，所需的投入也相应增加。另一方面，我们面对的是两个真实的世界：*Web仪表板*的世界，以及*空间数据和地图*的世界。术语*仪表板*对许多人来说可能很新，但仪表板本身并不新。每当你访问Web上的环境，这些环境显示菜单和根据用户选择及内容（数据或图表形式）配置的图形对象时，你使用的很可能就是一个仪表板。如果你访问大型机构的开放数据，例如经济合作与发展组织（OECD）或联合国，或者甚至是一个显示图表和统计数据的公司内部应用程序，你很可能正在使用仪表板。有许多使用不同技术创建仪表板的系统和产品，这是一个广阔的市场。在Python和R的数据科学环境中，有两个强大的工具，分别是*Plotly/Dash*和*Shiny*。它们是专业工具，使用它们的相关组织名单很长。它们也是学习仪表板逻辑和基本机制的不可替代的教学工具，仪表板的最终形式是一个Web应用程序，因此与页面和网站的典型技术集成。然而，Dash或Shiny仪表板也是其他东西，它是一个*管道*的终点，该管道始于数据科学的基础、数据导入、数据整理、数据分析，然后是静态和动态图表。仪表板是最终的终点，一切都集中并整合于此：逻辑、机制、需求和创造力。从技术上讲，它们具有挑战性，因为存在响应式逻辑，这使得它们能够动态且交互性强，这得益于各种组件的集成。文本讨论并开发了中等复杂度的示例，提供了不同的解决方案，从网络抓取在线内容到集成Altair交互式图形。

第二个开启的世界，即*地理地图*的世界，无疑是迷人的。*空间数据*、分级*地图*——最简单的那些带有彩色区域的地图（例如根据赢得选举的政党或按省、地区或国家划分的失业率进行区域着色的地图），但也有基于*制图数据*的*地图*——是数据科学对一个根基非常古老、至今仍几乎独立存在的领域（由高分辨率地图和地理信息系统（GIS）组成，拥有其专业和技能）的演绎。直到几年前，数据科学工具甚至无法触及那个世界，但如今它们已惊人地接近。这要归功于开源系统和工具的非凡进步，Python，但尤其是R，它现在提供了强大的工具，能够使用来自技术制图的shape文件以及符合国际标准的地理坐标系统。在展示的示例中，使用了来自威尼斯、罗马和纽约的地理和制图文件，旨在展示Python和R工具所提供的惊人潜力。

### 目标读者是谁？

明确本文的目标读者很简单：它面向所有人。任何觉得数据可视化有趣，并认为图像对其工作、学习和正在构建的技能有用的人，都会找到一条从基础开始，一直延伸到制图和网络应用的学习路径。当然，说“面向所有人”很简单，然后读者可能会产生疑问，“但我也是那些*所有人*中的一员吗？”试图列出这个“所有人”中包含的成员，不可避免地会遗漏一些人，但我们当然可以提到社会科学、政治学和经济学的学生、研究人员和教师。除了许多通用数据外，他们可能还有空间数据需要表示（例如人员和货物的流动、全球供应链、物流、空间或民族志分析）。接下来是市场营销、传播、公共关系、新闻学、媒体和广告的学生、研究人员和教师，对他们而言，通过网络的交互式表示和一般的图形作为产品和技能都很重要。此外，科学和医学学科的学生、研究人员和教师也可能感兴趣，他们经常处理复杂的图形表示，例如在生物学或流行病学中，不要忘记基因组学和分子生物学界的图形贡献是数量最多的之一。工程学、管理学或生物工程学的学生、研究人员和教师，例如，将数据科学工具和可视化作为其分析不可或缺的一部分。历史学家、考古学家和古生物学家制作高质量的图形表示，因此本文对他们也可能有用。好吧，这个名单已经很长了，我肯定遗漏了本应提及的人。

总的来说，本科生和研究生、教师、研究人员和博士生将找到许多示例和解释，帮助他们以图形方式呈现内容和组织练习。同样，专业人士和公司，为了其企业和机构的沟通与培训，可能会喜欢文中呈现的材料。

我想说的是，数据可视化，就像整个数据科学一样，并不是一门需要特定背景（如统计学家、计算机科学家、工程师或平面设计师）的专门学科。完全不需要，事实上需要的是相反的情况，即数据可视化和数据科学应尽可能具有跨学科性，被所有那些在其特定领域（从经济学到古生物学，从心理学到分子生物学）因自身培养和工作兴趣而需要处理数据（无论是数值、文本还是空间数据）的人学习和使用，并发现从这些数据中获得高质量的视觉表示（可能是交互式的或组织在仪表板中）是有用的。

### 所需知识与学习内容

要跟随和学习本文的内容，需要具备使用Python和R进行数据科学的基础知识，即涉及数据集的导入和读取操作以及典型的数据整理操作（排序、聚合、形状和类型转换、选择等）。文中提供了许多包含数据整理部分的示例（较长的案例可在补充材料中找到），因此要复制一个可视化，所有必要的代码都已提供，从读取开放数据开始。因此，不需要独立完成数据操作的初步部分，但需要能够解释所执行的逻辑和操作。因此需要了解基础知识，同时也具备对示例进行变体的能力。

另一个可能显得棘手的方面是同时掌握Python和R数据科学的基础知识，因为通常人们只了解其中一种环境和语言。对此，我想让任何处于这种情况的人放心。如果你了解使用R或Python的数据整理操作，解释使用另一种语言执行的操作逻辑所需的努力很小，最多在语法细节上需要一些特别的关注和学习努力。但这里需要考虑第二点：同时掌握Python和R在现代数据科学中特别有用，那些只了解其中一种的人可能只需要一个好的机会来学习第二种，并发现学习曲线比想象的要平缓得多，努力也肯定是合理的。其优势将是巨大的，因为将获得新的功能和工具。

分为几个部分也暗示了学习和教学的进展与划分。*第一部分*也适合那些刚刚学习数据科学基础的人，可以与基础学习并行进行。大多数静态图表需要基本的数据整理操作，生成图表可以成为演示数据整理操作逻辑和用途的绝佳教育工具。不同类型静态图表的呈现遵循复杂度递增的顺序，从第一个直观且易于修改为无限变体的图表，到最后需要了解统计分析一些重要属性的图表。代码难度通常较低。*第二部分*是第一部分的自然延续。Altair库具有线性和清晰的语法，因此交互功能引入的更大难度，特别是在计算逻辑方面，对于任何学习了第一部分包含的基础知识的人来说都是完全可及的。结果将是令人鼓舞的，Altair交互式图形质量卓越，允许多种配置和替代解决方案。

在这两部分与随后的*第三*和*第四部分*之间，在所需知识和学习内容方面存在差距，因此在最初的介绍部分，将最后两部分呈现为*高级内容*。需要已经对基础知识有了良好的熟悉度，有信心在库文档中搜索信息，并知道如何耐心且有条理地处理错误。换句话说，需要在基础部分完成相当数量的练习。

对于*关于仪表板的第三部分*，需要具备HTML、CSS以及传统网页构成方式的基本知识。这些概念并不难，但可能需要一些时间来掌握。不需要更高级的知识，如JavaScript或网络应用框架。还需要在Python和R中编写脚本方面获得一些信心。在这两种情况下，你都将学习管理交互性的基本响应式机制，这是一种与传统逻辑不同的逻辑。

对于*关于地图的第四部分*，需要学习地理坐标系统的基本概念、地理数据的形式（通常以几何体组织）以及经常需要的坐标转换。使用的工具部分已知，R的*ggplot*和Python的*pandas*，但也会遇到许多新工具，因为无论如何，不仅在制图世界中，在数据科学世界中，处理空间数据的逻辑、方法和工具都有其独特性。如最初所述，有一些初始困难需要克服，并且需要深入了解形状的

### 排除的内容

一如既往，或者几乎总是如此，一本书的内容中总有许多被排除在外，有时仅仅是因为需要不超过一定的页数，有时纯粹是出于遗忘，而更多时候则是出于作者的刻意选择。这三种动机在本书中也都存在。对于第一种，这仅仅是出版商的工作方式；对于第二种，除了道歉我无话可说，因为那些是我已经遗忘的事情；但对于第三种，却有值得评论的地方，哪怕只是为了对选择性排除的动机给出一些解释。

第一个明显的排除是专有技术和工具的缺失。在数据可视化领域，有许多专有解决方案，从小公司生产的非常专业化的工具到大公司生产的通用工具。数据可视化软件的制造商会说他们的工具比本书中介绍的更好。在某些方面，这可能是真的，但几乎总是错误的，而且总的来说，要定义自己比Python和R的开源工具更好，需要进行一些很少被呈现的区分和澄清。主要原因之一是专有工具的图形界面易于使用，而开源工具则需要底层编程。这是一个古老、陈旧且现在已过时的问题，或许正在慢慢被克服。显然，学习点击一系列按钮和菜单或拖动图形图标，最初比用编程语言编写代码要简单。在两种情况下，初始学习曲线是不同的。然而，关键在于那个形容词，“初始”。接下来会发生什么？学习使用这些工具的目的是什么？如果目的是教育性的，教授和学习数据可视化的基础和高级内容，那么实际上别无选择，只有那些展示底层细节的环境和工具才是教学工具。其他工具则不是。它们适用于针对特定工具的专业培训课程，但不适用于基础教学或学习。这足以将任何专有工具排除在本文之外。值得注意的是一些最现代的专有工具（或者可能是由聪明的制造商制造的）正在将Python和R的开源技术集成到他们的框架中，旨在提供两种可能性。

然后，在基础图表类型中有一个特定且可能令人惊讶的排除，而且不是那种很少有人使用的奇特类型，恰恰相反，是最广泛、非常广泛使用的类型。被排除的是*饼图*，原因很简单，它在数据科学中数据可视化的真正意义上*没有用*。这个说法似乎令人惊讶，饼图无处不在，被使用了数百万次，在什么意义上没有用？我将简要解释原因，这也是许多从事数据可视化工作的人所认同的。图表是为了直观地表示某些数据中包含的信息而制作的，这种表示基于至少两个条件：（1）视觉表示清晰且可以明确解释，（2）通过图表，数据中包含的信息比表格形式更容易理解（或者至少难度相当）。饼图两个条件都不满足。它们是模糊的，因为切片的相对大小通常不清楚，最重要的是，它们使数据的解释比等效的表格更困难。换句话说，如果呈现的是带有数值的表格而不是饼图，读者获得的信息会更容易、更清晰、更容易理解。相反，条形图是基本图表类型之一，尽管饼图只是条形图的极坐标表示。那么为什么会有这种差异，为什么饼图如此普遍？差异的原因在于，视觉上评估角度比比较线性高度要困难得多。饼图之所以被广泛使用，主要是因为它们只是给原本单调的文本增添了一点色彩，而不是因为它们的信息内容。那么评估切片比例的难度呢？嗯，数值通常被添加到切片上，也就是说，实际上是在图形上重写了数据表。

总之，数据可视化在教育项目中值得更多的空间，并作为一门连贯且不断发展的学科和知识体系得到更清晰的认可。数据科学的灰姑娘角色可以通过认识到其教育价值以及同样重要的创造性激励来克服。

### 关于配套网站

本书附带一个配套网站：

https://www.wiley.com/go/Cremonini/DataVisualization1e

该网站包括：

- 代码
- 图表
- 数据集

### 第一部分

### 使用 ggplot (R) 和 Seaborn (Python) 的静态图形

### 图形语法

图形语法在引言中已被提及，并将在本文的其余部分继续被提及。我们在此简要总结一下。图形语法的概念是由Leland Wilkinson在2000年代初提出的，旨在创建语法、数学和美学规则来定义由统计分析产生的图形。与由程式化参考方案组成的固定图表类型定义不同，图形语法的方法允许以前未知的灵活性。在Wilkinson的定义中，确定了七个基本组成部分，但通过叠加层构建尚未被强调。是R和ggplot的核心开发者Hadley Wickham在2010年引入了*分层*图形语法，通过回顾基本元素更新了Wilkinson的方法。按层次的定义提供了数据的表示，结合了统计和几何，这是两个基本元素，以及*位置*、*美学*、*缩放*、*坐标系*，可能还有*分面*。我们将在ggplot和Altair中找到所有这些元素，这两个图形库是根据本书考虑的图形语法组织的，以及在Seaborn的最近但仍是初步的Seaborn Objects接口中，这是Python的参考图形库。

### 参考文献

Leland Wilkinson, *The Grammar of Graphics*, 2nd Ed., Springer-Verlag New York 2005, https://doi.org/10.1007/0-387-28695-0.

Leland Wilkinson, The Grammar of Graphics, Chapter 13, *Handbook of Computational Statistics, Concepts and Methods*, 2nd Ed., Gentle J.E., Härdle W. K. and Mori Y. (eds.), Springer-Verlag Berlin Heidelberg 2012. https://doi.org/10.1007/978-3-642-21551-3.

Wickham, H. (2010). A Layered Grammar of Graphics. *Journal of Computational and Graphical Statistics* 19 (1): 3–28. http://dx.doi.org/10.1198/jcgs.2009.07098.

## 1

### 散点图和折线图

散点图，其主要变体是折线图，是连续变量对或连续变量与分类变量的基本图表类型，除了与条形图（或条形图/柱状图）一起代表最常见的图表类型外，还是众多变体的基础。指导散点图图形的逻辑是用*标记*（例如，点或其他符号）表示两个量（变量和属性）在一定数量的观测中所取的值。变量对通常与笛卡尔坐标轴*x*和*y*相关联，刻度按升序排列，根据可能不同的测量单位。按照惯例，与*x*轴相关联的变量被称为*自*变量，并与*y*轴上的*因*变量相关联，这意味着所显示的内容隐含了两个变量之间的相关性。这种对笛卡尔坐标轴上变量表示意义的传统解释必须放在正确的背景中，以避免过于频繁的错误。散点图图形的结果，在任何情况下，都不能证明两个变量之间存在因果关系。因果关系必须已经已知，才能认为一个变量真正依赖于另一个变量。或者必须通过扩展图形分析，结合对所观察现象的考虑以及支持存在这种因果关系的理由来证明。相反，散点图只是显示了两个变量的值对在观测样本中的分布情况，没有说明原因。一个经常被提出的典型例子考虑了某个样本人群的身高和体重。每个人代表一个单独的观测，两个量具有不同的测量单位，对于每个人，身高（*x*轴）和体重（*y*轴）坐标的交点用一个点（或其他标记）标记。在这种情况下，我们知道这两个物理特征之间存在因果关系：身高较高往往对应着体重较大，这纯粹是

## 1 散点图与折线图

关于体型的生理原因。这并不意味着高个子的人总是比矮个子的人重——这显然是错误的——而只是说，在同质的总体样本中，这种情况往往成立。

### 数据集

通货膨胀，消费者价格（年度百分比），世界银行开放数据（https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG）。
版权：知识共享 CC BY-4.0（https://creativecommons.org/licenses/by/4.0/）。
精选的210个美国城市的编译历史每日温度和降水数据，Yuchuan Lai 和 David Dzombak，卡内基梅隆大学，2022年4月，DOI: 10.1184/R1/7890488.v5（https://kilthub.cmu.edu/articles/dataset/Compiled_daily_temperature_and_precipitation_data_for_the_U_S_cities/7890488）。
版权：知识共享 CC0 1.0 DEED。
GDP增长率（年度百分比），世界银行开放数据（https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG）。
版权：知识共享 CC BY-4.0（https://creativecommons.org/licenses/by/4.0/）。

#### 1.1 R: ggplot

##### 1.1.1 散点图

让我们从刚才提到的人群样本中身高与体重的关系开始。为此，我们可以使用预定义在 *modelr* 包中的数据集 *heights*，该包是 *tidyverse* 包的一部分。为简单起见，我们始终假设在所有R示例中加载 *tidyverse* 包。该数据集涉及2012年 *美国劳工统计局* 研究中收集的美国公民样本。数值以厘米和千克表示，对于熟悉英制单位的读者，只需在代码中省略转换为厘米和千克的两个转换系数即可进行可视化。

```r
library(tidyverse)

df= modelr::heights
df$height_cm= 2.54*df$height
df$weight_kg= 0.45359237*df$weight

df
# A tibble: 7,006 × 10
   income height weight  age marital sex    height_cm weight_kg
    <int>  <dbl>  <int> <int> <fct>   <fct>      <dbl>     <dbl>
1  19000     60    155    53 married female      152.      70.3
2  35000     70    156    51 married female      178.      70.8
3 105000     65    195    52 married male        165.      88.5
4  40000     63    197    54 married female      160.      89.4
5  75000     66    190    49 married male        168.      86.2
# ... with 7,001 more rows
```

该数据集包含7006个人的数据，除了身高和体重外，还包括性别、收入和婚姻状况信息。

我们可以使用 *ggplot* 创建身高和体重的散点图（在本书中，为简单起见，我们泛指 *ggplot*，意指R包的当前 *ggplot2* 版本）。主要函数是 *ggplot*()，其第一个参数是要使用的数据框，第二个参数代表图形语法的 *美学*，由函数 *aes*() 定义。美学代表其 *值源自数据框变量/列* 的图形元素。换句话说，每个应依赖于数据的图形元素都必须在 *aes*() 函数中定义，并被称为 *美学*。主要的美学是对应于笛卡尔轴的属性 *x* 和 *y*。图1.1显示了仅执行带有 *x* 和 *y* 美学的 *ggplot* 函数的结果。

```r
ggplot(data= df, aes(x= height_cm, y= weight_kg))
```

我们得到了完全指定的内容：笛卡尔平面，两个变量与轴关联，刻度根据数据值定义。与 *图形语法* 一致，这代表了我们图形的第一层，现在我们可以继续添加带有图形元素的后续层。如果我们想绘制散点图，应该通过相应的函数 *geom_point*() 来指定。在这个第一个例子中，我们没有指定其他任何内容，散点图的美学继承自主要 *ggplot* 函数中定义的美学。加号 + 连接了两层：首先创建笛卡尔平面，然后在其上绘制散点图标记（图1.2）。

![](img/f55a40b4f225930378277f4325652a27_30_0.png)

![](img/f55a40b4f225930378277f4325652a27_31_0.png)

图1.2 第一个ggplot散点图。

```r
ggplot(data= df, aes(x= height_cm, y= weight_kg)) +
    geom_point()
```

这是我们公民样本身高和体重的散点图。身高和体重之间存在的因果关系通过上升趋势得到证实，尽管应注意点的分散所代表的较大变异性。我们再进一步。这种关系应该在同质样本中进行研究，例如，将婴儿与成人混合是不正确的，因为他们的体型和比例差异很大，同样，男性和女性的身体结构不同，因此最好分别分析他们。一种可能性是将数据框分为男性和女性两个数据子集，并分别绘制它们。更好的选择是在同一图中以不同方式可视化男性和女性，例如，使用颜色来区分两个子集。在这种情况下，标记的颜色是一个美学，它将依赖于数据框变量sex的数据值。我们应该在aes()函数中使用color=sex来相应地定义它。这可以通过两种方式完成：要么在ggplot()函数中定义，并由所有后续元素继承（除非通过参数inherit.aes=FALSE显式拒绝继承），要么仅为geom_point()定义的特定层设置（这样其他图形层可以将相同的颜色美学与不同于sex的变量关联）。我们选择第二种方式。图1.3显示了结果。

```r
ggplot(data= df, aes(x= height_cm, y= weight_kg)) +
    geom_point(aes(color= sex))
```

现在我们看到了男性和女性之间的差异，毫不奇怪，男性通常比女性高。然而，就身高和体重之间的因果关系而言，如果分别考虑男性和女性，上升趋势的结果就不那么明显了，特别是对于女性，似乎表现出更大的变异性，至少对于这个样本是这样。

![](img/f55a40b4f225930378277f4325652a27_32_0.png)

图1.3 带有颜色美学的散点图。

如果我们尝试使用不同的变量来分析总体中的同质子集，例如，为婚姻状况着色点，结果会改变，并且在这种情况下，它没有表现出任何明显的因果关系（图1.4）。

```r
ggplot(data = df, aes(x = height_cm, y = weight_kg)) +
  geom_point(aes(color = marital))
```

我们可以考虑另一种关系，这里是身高和收入之间的关系，有时被认为包含一些真相，高个子的人应该比矮个子的人赚得多（图1.5）。

```r
ggplot(data = df, aes(x = height_cm, y = income)) +
  geom_point(aes(color = sex))
```

同样，乍一看，对于这个公民样本，似乎没有出现因果关系，除了女性似乎比男性赚得少，并且在

![](img/f55a40b4f225930378277f4325652a27_32_1.png)

图1.4 婚姻状况变量的颜色美学散点图。

![](img/f55a40b4f225930378277f4325652a27_33_0.png)

最富有的人中，男性占绝大多数，这是性别不平等持久状态的两个众所周知的事实。

如果我们想引入第四个变量，例如，除了身高、体重和性别之外的婚姻状况怎么办？我们必须使用除了 *x*、*y* 和 *color* 之外的另一个美学，例如标记的 *形状*。我们有两种可能性：将标记的形状与婚姻状况关联（color=sex, shape=marital）或将性别与形状关联（color=marital, shape=sex）。我们尝试两种方式，并使用 *patchwork* 包（https://patchwork.data-imaginist.com/）将两个图形并排绘制（plot1 + plot2 或 plot1 | plot2）。要将它们上下堆叠，语法将是 plot1 / plot2。图1.6显示了两种替代方案。

```r
library(patchwork)

ggplot(data= df, aes(x= height_cm, y= income)) +
  geom_point(aes(color= sex, shape=marital)) -> plot1

ggplot(data= df, aes(x= height_cm, y= income)) +
  geom_point(aes(color= marital, shape=sex)) -> plot2

plot1 / plot2
```

两种方式的结果几乎都难以阅读。这仅仅表明，仅仅添加更多的美学并不能保证获得可读且信息丰富的更好结果；相反，它很容易导致混乱的视觉表示。这些简单的初始示例涉及了一些重要的方面，我们总结如下：

- 图形语法的逻辑。

## 1.1.1 散点图与折线图

![](img/f55a40b4f225930378277f4325652a27_34_0.png)

图 1.6 (a/b) 包含四个变量的散点图。

- 美学映射的运用。
- 绘制图形时所需的细致考量。
- 解读视觉结果时应保持的审慎态度。

现在，让我们通过 *WDI* 包 (https://github.com/vincentarelbundock/WDI) 来考虑另一个例子，该包包含了来自 *世界银行* 的世界发展指标。为求精确，该包并非严格必需，相同的数据也可以从世界银行的 *DataBank* (https://data.worldbank.org/) 手动收集。

具体而言，我们使用关于 *以消费者价格衡量的通胀变化* 的数据，对应指标 `FP.CPI.TOTL.ZG`，或可从 https://data.worldbank.org/indicator/ 获取。例如，我们使用美国数据（可通过更改属性 `iso2c=='US'` 来选择不同国家）。

```r
library(WDI)

infl = WDI(indicator='FP.CPI.TOTL.ZG')
```

```r
infl = as_tibble(infl)
us_infl = filter(infl, iso2c=='US')
```

```
# A tibble: 62 × 5
   country       iso2c iso3c  year FP.CPI.TOTL.ZG
   <chr>         <chr> <chr> <int>           <dbl>
 1 United States US    USA    2022            8.00
 2 United States US    USA    2021            4.70
 3 United States US    USA    2020            1.23
 4 United States US    USA    2019            1.81
 5 United States US    USA    2018            2.44
 6 United States US    USA    2017            2.13
 7 United States US    USA    2016            1.26
 8 United States US    USA    2015            0.12
 9 United States US    USA    2014            1.62
10 United States US    USA    2013            1.46
11 United States US    USA    2012            2.07
12 United States US    USA    2011            3.16
13 United States US    USA    2010            1.64
# ...
```

该时间序列从1960年延伸至2022年。在这种情况下，可以通过将 *年份* 与 *通胀* 值相关联来生成散点图。我们使用 *管道符号* 并添加一些样式选项：一个具有自定义线宽和内部颜色（描边和填充）的特定标记（形状），标记大小（size），一定程度的透明度（alpha），用于美学映射的自定义标签（labs()）——可以关联到坐标轴、图例，或作为图形标题/副标题——以及一个图形主题（theme()）。图1.7展示了结果。

```r
us_infl %>% ggplot(aes(x= year, y= FP.CPI.TOTL.ZG)) +
  geom_point(shape=21, stroke=2, size=5,
             fill="gold", color= "skyblue3", alpha=0.7) +
  labs(x= "Year", y= 'Inflation (%)') +
  theme_light()
```

本例中用于自定义散点图的选项几乎涵盖了所有可用的可能性。我们可以修改图形以添加更多国家，例如法国、德国和英国。

```r
sample_infl = filter(infl, iso2c %in% c('FR','DE','GB','US'))
```

我们可以再次绘制散点图，这次不使用众多样式选项，而是将 *颜色* 作为与国家关联的美学映射，并使用来自 *Viridis* 的调色板（图1.8）。

![](img/f55a40b4f225930378277f4325652a27_36_0.png)

图 1.7 美国1960–2022年的通胀值。

![](img/f55a40b4f225930378277f4325652a27_36_1.png)

图 1.8 一组国家的通胀值。

```r
sample_infl %>% ggplot(aes(x= year, y= FP.CPI.TOTL.ZG)) +
    geom_point(aes(color=country), size=2) +
    scale_fill_viridis_d()+
    labs( x= "Year", y= 'Inflation (%)',
          color= "Country" ) +
    theme_light()
```

结果再次变得难以清晰辨认，观察相同颜色的点很难识别年度变化，尝试比较不同国家则更加困难。这是一个典型的案例，说明在此情况下，折线图（我们将在下一节讨论）比散点图更可取，因为这里重要的是能够轻松识别点的分组，每组代表一个特定的实体（在我们的例子中是一个特定的国家）。在讨论折线图之前，作为对散点图这一简短介绍的总结，我们再考虑一些其他情况，更多示例将在后续章节中呈现。

![](img/f55a40b4f225930378277f4325652a27_37_0.png)

图 1.9 当超过阈值时，点的颜色基于某个美学映射；否则使用固定颜色。

第一种情况非常常见：我们希望 *根据阈值对标记进行不同的着色*。例如，我们希望超过第一个阈值的点为一种颜色，低于第二个阈值的点为另一种颜色，介于两者之间的点为第三种颜色。或者，在不同的设置中，我们希望仅当标记超过某个阈值时才根据美学映射着色，而低于该阈值时使用固定的中性色调；这是因为我们可能特别关注仅区分超过阈值的数据点，以使观察者将注意力集中于此。同样的逻辑也可以通过使用形状而非颜色来应用。

在下面的例子中，我们将 *颜色* 美学映射关联到国家，并且希望仅对2000年及以后的年份显示彩色标记，而对2000年之前的年份使用中性色调。在这种情况下，我们按如下步骤操作：使用函数 `mutate()` 创建一个新列 *color*，其值根据逻辑条件分配，*如果年份大于或等于* 2000，则分配国家名称，*否则* 值保持未定义。

在图形中，美学映射 `color` 关联到新列 *color*。函数 `scale_color_manual()` 定义要关联到颜色的值（使用属性 `breaks`）（使用属性 `values`），并且通过属性 `na.value`，我们为 *color* 列中具有缺失值的元素分配一个固定颜色（图1.9）。

```r
color_list = c("black","forestgreen","skyblue3","gold")

sample_infl %>%
  mutate(color = ifelse(year>=2000,
                        as.character(sample_infl$country),
                        NA_character_)) %>%
  ggplot(aes(x= year, y= FP.CPI.TOTL.ZG)) +
  geom_point(aes(color=color), size= 2) +
  scale_color_manual(breaks = unique(sample_infl$country),
                     values = color_list, na.value= "azure3") +
  labs(x= "Year", y= 'Inflation (%)', color= "Country" ) +
  theme_light()
```

#### 1.1.2 避免重叠的文本注释：ggrepel 包

在这个例子中，我们为通胀值定义了两个阈值，并对点进行不同的着色。我们还添加了两个 *水平线段*（使用函数 `geom_hline()`）来直观地表示阈值。函数 `scale_color_manual()` 允许手动为 *颜色* 美学映射分配颜色。`scale` 函数有多种变体，主要是 `scale_color_*` 和 `scale_fill_*`（星号表示有多个特定函数可用），分别用于配置 *颜色* 或 *填充* 美学映射。此外，`scale` 函数对于配置坐标轴值和标签也很重要。我们将在其他示例中使用它们。此外，我们介绍一个通常非常有用的包，名为 `ggrepel`，当需要向标记添加文本注释以显示相应值时，它是最佳解决方案。散点图中文本注释的问题在于它们很容易重叠，形成一堆只能部分读取的标签。`ggrepel` 包会自动分离它们，或者至少尽最大努力产生一个易于理解的可视化效果。它有明显的局限性，当标记太多且太近时，即使是 `ggrepel` 也无法以合适的方式放置所有标签，但如果标记数量不多（这是显示文本标签的正确情况），结果通常很好。在这里，我们使用它仅为通胀非常高（大于5%）的年份添加文本标签。

对于这个例子，逻辑如下：使用函数 `cut()`，我们可以定义三个通胀值范围，即从-2到2，从2到5，以及从5到无穷大；变量 `val` 被定义为一个 *列表*，其中元素为 *键=值* 对，键是函数 `cut()` 产生的值，值是颜色代码；变量 `lab` 包含要作为图例键显示的不同文本。

在图形中，我们将 *颜色* 美学映射关联到 `cut()` 函数产生的三个值，并使用函数 `scale_color_manual()` 配置与变量 `val` 的值对应的颜色以及与变量 `lab` 对应的图例名称。进行一些测试和变化以完全阐明示例的逻辑是值得的。文本标签通过加载库 `ggrepel` 并使用函数 `geom_label_repel()` 添加，在本例中，该函数接受数据的一个子集（变量 `highInfl`）并将变量 `year` 的值关联到美学映射 `label`。图1.10展示了结果。

## 1 散点图与折线图

![](img/f55a40b4f225930378277f4325652a27_39_0.png)

图 1.10 基于两个阈值和文本标签着色的标记，美国通货膨胀。

```r
library(ggrepel)

cut = cut(us_infl$FP.CPI.TOTL.ZG, c(-Inf, 2, 5, Inf))

val = c("(-2,2]" = "forestgreen",
       "(2,5]" = "gold",
       "(5,Inf]" = "darkred")

lab = c("less than 2%", "between 2 and 5%", "greater than 5%")

highInfl = filter(us_infl, FP.CPI.TOTL.ZG > 5)

us_infl %>% ggplot(aes(x = year, y = FP.CPI.TOTL.ZG)) +
  geom_point(aes(color = cut), size = 3) +
  scale_color_manual(name = "Inflation",
                     values = val,
                     labels = lab) +
  geom_hline(yintercept = 2, linetype = "dashed",
             color = "grey50", linewidth = .5) +
  geom_hline(yintercept = 5, linetype = "dashed",
             color = "grey50", linewidth = .5) +
  geom_label_repel(data = highInfl, aes(label = year)) +
  labs(x = "Year", y = 'Inflation (%)') +
  theme_light()
```

##### 1.1.3 数据点数量众多的散点图

通过下一个示例，我们将展示即使在数据点数量众多的情况下，散点图也能被有效运用。在这种情况下，除非排除一些特殊情况，否则提供有用信息的并非单个数据点的具体数值，而是整个数据集的形态向读者传达了某种现象。对于这个示例，我们使用了来自卡内基梅隆大学《*为选定的210个美国城市编制的历史每日温度和降水数据*》中关于一些美国城市的温度测量数据集。我们选择了亚特兰大、埃尔帕索、哈夫（蒙大拿州）、密尔沃基、纽约和凤凰城，以覆盖广泛的气候条件。温度通过收集*每日*的*最低*和*最高温度*来测量，数值以华氏度表示（*注*：习惯使用摄氏度的读者可以使用以下公式进行转换：*摄氏度 = (华氏度-32)/1.79999999*）。

这套数据提供的时间序列在许多情况下跨越数十年；例如，我们选择了2010年至2022年的数据。需要进行一些数据整理操作来准备数据框。首先，因为每个数据序列都对应一个测量站，而每个城市可能有不止一个测量站；其次，因为它们被记录为单独的CSV（逗号分隔值）数据集。我们选择了从机场测量站收集的数据，在读取每个数据集后，添加了一列指定城市，然后将单独的数据框合并成一个。最终的数据框被转换为*长格式*，以便将最低和最高温度都放在同一列中。

```r
c1 = vroom('datasets/CarnegieMU/7890488/USW00014839.csv') # Milwaukee
c2 = vroom('datasets/CarnegieMU/7890488/USW00023044.csv') # El Paso
c3 = vroom('datasets/CarnegieMU/7890488/USW00094728.csv') # New York
c4 = vroom('datasets/CarnegieMU/7890488/USW00023183.csv') # Phoenix
c5 = vroom('datasets/CarnegieMU/7890488/USW00013874.csv') # Atlanta
c6 = vroom('datasets/CarnegieMU/7890488/USW00094012.csv') # Havre, Montana

c1$city = 'Milwaukee'
c2$city = 'El Paso'
c3$city = 'New York'
c4$city = 'Phoenix'
c5$city = 'Atlanta'
c6$city = "Havre (MT)"

cities = bind_rows(c1, c2, c3, c4, c5, c6)

citiesL = pivot_longer(cities, cols = tmax:tmin,
                      names_to = "tminmax", values_to = "temp")
```

选择了2010年至2022年的数据后，生成了图形。*x*轴和*y*轴上的刻度根据日期和温度进行了自定义；坐标轴和图例的值也进行了最小程度的调整（使用`scale_x_date()`和`scale_y_continuous()`函数调整坐标轴刻度，使用`theme()`和`guides()`函数调整坐标轴和图例值）。调色板通过`scale_color_wsj()`设置，模仿了《*华尔街日报*》的典型色标。

```r
filter(citiesL, lubridate::year(Date) >= 2010) -> y201022

filter(y201022, tminmax == "tmin") %>%
    ggplot() +
    geom_point(aes(x = Date, y = temp, color = city),
               alpha = 0.7, size = 0.6, shape = 16) +
    scale_color_wsj() +
    scale_x_date(date_breaks = "2 years",
                 date_labels = "%Y") +
    scale_y_continuous(breaks = c(-40, -20, 0, 20, 40, 60, 80, 100)) +
    labs(x = "", y = "Temperature (F)",
         color = "City", subtitle = "Minimum Temperatures 2010-2022") +
    theme_light() +
    theme(axis.text.x = element_text(angle = 0, vjust = 0.5)) -> p

p + guides(color = guide_legend(override.aes = list(size = 3)))
```

图 1.11 显示了最低温度的结果。大量散点图标记的形态提供了关于季节性温度变化的直观信息，这对所有城市来说在定性上是相似的。通过城市名称设置的*颜色*美学属性提供了关于城市的特定信息，尽管由于标记重叠，信息并非完全清晰。最热的城市（即凤凰城）和最冷的城市（即哈夫）在其最极端的温度下相当容易识别，但中间范围的温度细节则显得模糊。我们将在未来的章节中看到如何处理这种情况以产生更清晰的可视化；目前，重要的是要了解散点图极其灵活，适用于多种情况，并且可以也应该发挥创造力。

![](img/f55a40b4f225930378277f4325652a27_41_0.png)

图 1.11 美国一些城市的温度测量，最低温度。

##### 1.1.4 折线图

*折线图*是散点图的一种变体，它用一条线连接*属于同一组*的数据点，这意味着它们共享某个变量的相同值（例如，它们指的是同一个城市）。相同的数据点可以用标记显示，也可以不显示。让我们考虑第一个例子，它将产生一个不连贯的图形，但将有助于理解折线图的主要特征，即定义同质的数据点组。我们使用前面关于国家和通货膨胀值的例子，并添加一个新图层，用`geom_line()`函数表示折线图。图 1.12 显示了结果，这是有问题的。

```r
sample_infl %>% ggplot(aes(x = year, y = FP.CPI.TOTL.ZG)) +
  geom_point(aes(color = country), size = 2) +
  geom_line(aes()) +
  scale_fill_viridis_d() +
  labs(x = "Year", y = 'Inflation (%)', color = "Country") +
  theme_light()
```

结果显然是不连贯的，因为这条线只是按顺序连接数据点，这完全没有意义。相反，我们想要的是连接属于同一个国家的数据点，这样就会产生不同的线，每个国家一条。我们应该使用`group`属性，它代表一个与数据框中包含国家名称的变量相关联的新美学属性。通过`group`属性，我们指定了其唯一值定义同质点组的变量，这些点组将用一条线连接。在示例中，我们设置`group=country`，意味着点应该按相同国家进行逻辑分组，并且属于同一国家的点应该用一条线连接。图 1.13 显示了正确的折线图。

![](img/f55a40b4f225930378277f4325652a27_42_0.png)

**图 1.12** 一个有问题的折线图，未遵循分组。

![](img/f55a40b4f225930378277f4325652a27_43_0.png)

图 1.13 连接同一国家点的折线图。

```r
sample_infl %>% ggplot(aes(x = year, y = FP.CPI.TOTL.ZG)) +
  geom_point(aes(color = country), size = 2) +
  geom_line(aes(group = country)) +
  scale_fill_viridis_d() +
  labs(x = "Year", y = 'Inflation (%)', color = "Country") +
  theme_light()
```

可读性仍然较差，但现在折线图是连贯的，每个国家有一条线。我们可以通过移除散点图标记、除了`color`之外再使用`linetype`作为美学属性使不同国家的线条不同，以及调整其他样式选项（如线条颜色和宽度）来改进它。结果外观更好，可读性更强（图 1.14）。

```r
color_list = c("gold", "skyblue3", "forestgreen", "black")

sample_infl %>% ggplot(aes(x = year, y = FP.CPI.TOTL.ZG)) +
  geom_line(aes(color = country, linetype = country),
            linewidth = 0.6) +
  scale_color_manual(values = color_list) +
  labs(x = "Year", y = 'Inflation (%)',
       color = "Country", linetype = "Country") +
  theme_light()
```

#### 1.2 Python: Seaborn

使用Python的*Seaborn*图形库，我们采用与R语言*ggplot*类似的方法。需要导入的Python库包括*NumPy*、*pandas*、*matplotlib*的*pyplot*模块以及*Seaborn*。这里需要对Seaborn做一个简要介绍。它是作为现有*matplotlib*的高级接口开发的，显著改进了多项图形功能，使其成为数据科学领域的现代图形库。它保持了*matplotlib*库的原生方法，不基于图形语法，而是为每种图形类型提供特定函数。这种方法更简单，适用于配置较少的标准图形，但在处理非标准或高级结果时灵活性和适应性较差。然而，值得注意的是，Seaborn也正在逐步向图形语法迁移。从2022年9月的12.0版本开始，引入了一种名为*Seaborn Objects*的新表示法。它仍处于开发的早期阶段且不完整，但其未来发展方向明确，并与*ggplot*和*Altair*等现代图形库保持一致；关于*Seaborn Objects Interface*的一些细节可在*在线补充材料*中找到。

无论如何，即使以目前的原始形式，Seaborn库也是一个重要的工具，是Python环境中的主要参考。

我们使用世界银行关于多个国家国内生产总值（GDP）增长的数据。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

```python
gdp = pd.read_csv('datasets/world_bank/API_NY.GDP.MKTP.KD.ZG_DS2_en_csv_v2_5358346.csv',
                   skiprows=4)
```

| 国家名称 | 国家代码 | 1960 | 1961 | ... | 2019 | 2020 | 2021 |
|---|---|---|---|---|---|---|---|
| 阿鲁巴 | ABW | NaN | NaN | ... | 0.635 | -18.589 | 17.172 |
| 非洲东部和南部 | AFE | NaN | 0.237 | ... | 2.038 | -3.042 | 4.402 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 赞比亚 | ZMB | NaN | 1.361 | ... | 1.441 | -2.785 | 4.598 |
| 津巴布韦 | ZWE | NaN | 6.316 | ... | -6.332 | -7.816 | 8.468 |

需要进行一些数据整理操作来准备数据（即，删除最后一列无用的数据，并将数据框转换为长格式）。

```python
gdp=gdp.loc[:, gdp.columns != 'Unnamed: 66']
```

```python
df=gdp.melt(id_vars=['Country Name','Country Code',
                      'Indicator Name','Indicator Code'],
            var_name= 'Year', value_name= 'GDP')
df.Year=df.Year.astype('int64')
```

| 国家名称 | 国家代码 | 年份 | GDP |
|---|---|---|---|
| 阿鲁巴 | ABW | 1960 | NaN |
| 非洲东部和南部 | AFE | 1960 | NaN |
| ... | ... | ... | ... |
| 南非 | ZAF | 2021 | 4.913097 |
| 赞比亚 | ZMB | 2021 | 4.598734 |
| 津巴布韦 | ZWE | 2021 | 8.468017 |

图1.15 世界银行美国GDP时间序列的散点图。

##### 1.2.1 散点图

函数`sns.scatterplot()`生成散点图。Seaborn的属性是直观的：`hue`对应于ggplot的`color`，`s`对应于`size`，`alpha`、`data`、`x`和`y`与ggplot相同。图例位置应显式控制，并且需要使用原生的matplotlib功能（例如，`plt.legend()`，还有其他选项可用）。

我们首先从一个简单的例子开始，从长格式的数据框中选择美国，然后添加一些样式指令并使用浅色主题（图1.15）。

```python
us_gdp=df[df['Country Name'] == 'United States']

plt.figure(figsize = (8,5))
plt.rcParams.update({'font.size': 16})
sns.set(style='whitegrid', font_scale=0.9)

g= sns.scatterplot(data=us_gdp, x="Year", y="GDP",
                   color= 'darkmagenta', s=30, )
g.set_title("GDP: United States")
```

现在我们考虑一组国家，并将变量与Seaborn函数属性关联（Seaborn不使用*美学*这个术语）。我们使用`hue`属性根据国家为点着色（图1.16）。

```python
sample_gdp=df[(df['Country Name'] == 'United States') |
              (df['Country Name'] == 'France') |
              (df['Country Name'] == 'Germany') |
              (df['Country Name'] == 'United Kingdom') |
              (df['Country Name'] == 'China')]

sns.scatterplot(data=sample_gdp, x="Year", y="GDP",
                s=40, alpha= 0.7, hue='Country Name',
                palette= 'rocket')
plt.legend(loc='lower right')
```

图1.16 一组国家GDP的散点图。

要复制在ggplot中看到的基于阈值为数据点着色的示例，Seaborn除了创建两个不同的数据点子集并绘制两个重叠的散点图外，没有提供太多其他机会。在这种情况下，我们使用点的大小和透明度来区分高于或低于阈值的数据点。只显示一个图例，第二个将是重复的（图1.17）。

```python
subset1= sample_gdp[sample_gdp.Year < 2000]
subset2= sample_gdp[sample_gdp.Year >= 2000]

sns.scatterplot(data=subset2, x="Year", y="GDP",
                s=40, alpha= 1.0, hue='Country Name',
                palette= 'rocket')
sns.scatterplot(data=subset1, x="Year", y="GDP",
                s=20, alpha= 0.5, hue='Country Name',
                palette= 'rocket', legend=False)
plt.legend(loc='lower right')
```

图1.17 2000年及以后年份标记样式不同的散点图。

我们也可以复制使用美国一些城市温度测量值的示例，这些数据由卡内基梅隆大学的*选定210个美国城市的编译历史每日温度和降水数据*收集。温度测量值是*每日*记录的，指的是*最低*和*最高*温度。数值以华氏度表示。这些数据需要进行一些数据整理操作才能用于可视化。它们与R中已经看到的等效操作相同，即添加一个包含城市名称的新列，连接数据框以形成一个单一的数据框，以及将*tmax*和*tmin*列转换为长格式。此外，还需要对数据类型进行一些其他操作，以仅选择2010年及以后的年份，在本例中是最高温度。

```python
# 密尔沃基
c1=pd.read_csv('datasets/Carnegie_Mellon_Univ/7890488/USW00014839.csv')
# 埃尔帕索
c2=pd.read_csv('datasets/Carnegie_Mellon_Univ/7890488/USW00023044.csv')
# 纽约
c3=pd.read_csv('datasets/Carnegie_Mellon_Univ/7890488/USW00094728.csv')
# 凤凰城
c4=pd.read_csv('datasets/Carnegie_Mellon_Univ/7890488/USW00023183.csv')
# 亚特兰大
c5=pd.read_csv('datasets/Carnegie_Mellon_Univ/7890488/USW00013874.csv')
# 蒙大拿州哈弗
c6=pd.read_csv('datasets/Carnegie_Mellon_Univ/7890488/USW00094012.csv')
```

*Date*列被转换为*datetime*类型，并添加了一个包含城市名称的新列*city*。

```python
c1["Date"] = pd.to_datetime(c1["Date"], format="%Y-%m-%d")
c2["Date"] = pd.to_datetime(c2["Date"], format="%Y-%m-%d")
c3["Date"] = pd.to_datetime(c3["Date"], format="%Y-%m-%d")
c4["Date"] = pd.to_datetime(c4["Date"], format="%Y-%m-%d")
c5["Date"] = pd.to_datetime(c5["Date"], format="%Y-%m-%d")
c6["Date"] = pd.to_datetime(c6["Date"], format="%Y-%m-%d")
```

```python
c1["city"] = "Milwaukee"
c2["city"] = "El Paso"
c3["city"] = "New York"
c4["city"] = "Phoenix"
c5["city"] = "Atlanta"
c6["city"] = "Havre (MN)"
```

数据框应按列连接以形成一个单一的数据框；然后将tmax和tmin列转换为长格式。

```python
cities= pd.concat([c1,c2,c3,c4,c5,c6], axis=0)
```

```python
citiesL= cities.melt(id_vars=['Date', 'city'],
value_vars=['tmax', 'tmin'], var_name="tminmax",
value_name='temp')
```

现在，我们可以生成散点图。我们仍然选择2010年及以后的年份，这次是最高温度，并添加一些样式选项。图1.18显示了散点图。

```python
dataT= citiesL[(citiesL.tminmax=="tmax") & (citiesL.Date.dt.year>=2010)]
```

```python
g= sns.scatterplot(data=dataT, x="Date", y="temp",
hue="city", s=3, palette="coldwarm",
hue_order=["Havre (MT)","Milwaukee","New York",
"Atlanta","El Paso","Phoenix"])
```

```python
plt.figure(figsize = (8,5), dpi=600)
sns.move_legend(g, "lower left")
plt.title('Maximum Temperatures 2010-2022')
plt.xlabel("")
plt.ylabel('Temperatures (F)')
plt.rcParams.update({'font.size': 16})
```

##### 1.2.2 折线图

正如我们已知的，折线图遵循与散点图相同的逻辑，但额外要求正确管理点组。Seaborn 会自动处理同质数据点，与散点图相比，只需调整少数属性，例如，需要使用 `linewidth` 来改变线宽，而不是用 `s` 来设置标记大小（图 1.19）。

```python
sns.set(style='white')

sns.lineplot(data=sample_gdp, x="Year", y="GDP",
             hue='Country Name', linewidth=1,
             palette= 'viridis')
plt.legend(loc='lower center')
plt.xlabel("")
plt.ylabel('GDP (%)')
```

可以通过使用 `style` 属性使线条样式依赖于变量值。在示例中，每条线的样式根据国家名称进行定制；与前一个图形共有的其他样式选项已被省略（图 1.20）。

```python
sns.lineplot(data=sample_gdp, x="Year", y="GDP",
             hue='Country Name', style='Country Name',
             linewidth=1, palette= 'viridis')
plt.legend(loc='lower right')
```

图 1.18 美国部分城市的温度测量，最高温度。

图 1.19 样本国家 GDP 变化的折线图。

图 1.20 线条样式根据国家变化的折线图。

为了在折线图上叠加散点图，以便同时绘制标记和线条，可以按顺序编写两个函数，并将图形绘制在同一图表上。这种可能性并不等同于具有美学层的图形语法逻辑，它只是将不同的图表叠加在同一平面上（图 1.21）。

```python
sns.lineplot(data=sample_gdp, x="Year", y="GDP",
             hue='Country Name', style='Country Name',
             linewidth=0.5, palette= 'viridis', legend=False)
sns.scatterplot(data=sample_gdp, x="Year", y="GDP",
                s=20, alpha= 0.7, hue='Country Name',
                palette= 'viridis')
```

刚才看到的是 Seaborn 叠加不同图形的通用技术。对于特定功能，通常有快捷方式可用。例如，对于折线图，为了显示标记，无需叠加散点图，只需方便地将 `markers` 属性设置为 `True` 即可。然而，快捷方式通常有一些限制，例如在这种情况下，相同的样式应用于标记和线条（见图 1.22）。如果我们想要为标记和线条配置不同的样式，那么使用两个图表叠加的通用技术就是解决方案。

```python
sns.lineplot(data=sample_gdp, x="Year", y="GDP",
             hue='Country Name', style='Country Name',
             linewidth=1, palette= 'viridis', markers=True)
```

图 1.21 叠加的折线图和散点图。

图 1.22 自动添加标记的折线图。

## 2 条形图

在本节中，我们将介绍使用 ggplot 和 Seaborn 绘制条形图的基础知识，并展示其主要特征。条形图与散点图一样，将在后续章节中广泛使用，并提供更多细节和变体，以体现其灵活性。

### 数据集

*2021年空气质量报告*（原文：Report qualità aria 2021），意大利米兰市开放数据（https://dati.comune.milano.it/dataset/ds413-rilevazione-qualita-aria-2021）。
*版权*：知识共享 CC BY-4.0。

#### 2.1 R: ggplot

*条形图*（或*柱状图*）是处理分类变量时的参考图形类型：每个类别都有一个关联的值，并绘制一个条形来表示它。值可以依赖于另一个变量，例如，一个统计量，或者可以表示落入每个类别的观测数量。让我们考虑一个使用*意大利米兰市空气质量*数据的第一个例子，这是一个污染严重的城市。这是一个时间序列，其中测量了该期间每天某些污染物的数量。变量*污染物*是分类变量，我们希望在图形上表示污染物水平在时间段内的变化。列名已翻译成英文。

```r
df=read_csv2("datasets/Milan_municipality/
qaria_datoariagiornostazione_2021.csv")
df=rename(df, c(station_id=stazione_id, date=data,
pollutant=inquinante, value=valore))
head(df)
```

```
# A tibble: 6 × 4
  station_id date       pollutant value
       <dbl> <date>     <chr>     <chr>
1          1 2021-12-31 NO2       <NA>
2          2 2021-12-31 C6H6      2
3          2 2021-12-31 NO2       54
4          2 2021-12-31 O3        2
5          2 2021-12-31 PM10      50
6          2 2021-12-31 PM25      32
```

首先，需要进行一些转换：列 *value* 必须转换为数值类型，并且可以省略缺失值，因为它们没有用处。

```r
df$value=as.numeric(df$value)
df%>%filter(!is.na(value)) -> df1
```

在第一个条形图中，我们希望显示每种污染物在整个期间的总值；需要进行聚合操作。

```r
df1%>%group_by(pollutant) %>%
    summarize(total=sum(value)) -> df1_grp
```

```
# A tibble: 7 × 2
  pollutant total
  <chr>     <dbl>
1 C6H6      774.
2 CO_8h     644.
3 NO2      75839
4 O3       34720
5 PM10     26993
6 PM25      9267
7 SO2       1029
```

使用这个聚合后的数据框，可以创建条形图，并添加一些样式选项，例如调色板。*Color Brewer*（https://r-graph-gallery.com/38-rcolorbrewers-palettes.html）为 R 提供了许多预定义的调色板，这是一个常见的选择，尽管不太有创意。

> **提示**
>
> 除了 *Color Brewer* 之外，还有许多其他预定义调色板列表可用：*ggthemes* 包有几个，而 *r-color-palettes* 中包含了一个更大的列表。值得注意的是，选择调色板是一个重要的选择，不能掉以轻心，因为它会显著影响图形的整体质量。颜色是视觉传达的一个关键方面；有几本专门的出版物讨论了为不同受众和背景选择颜色的含义，因此请明智地选择，始终测试不同的替代方案，如果您认为自定义调色板比预定义的更好，请不要害怕定义自己的自定义调色板。

用于条形图的 ggplot 函数是 `geom_bar()`，一个关键属性是 `stat`（统计）。默认情况下，`stat` 属性的值为 `count`，这意味着条形图需要*一个分类变量作为自变量（x 轴），y 轴的值计算为落入每个类别的观测数量*。在我们的案例研究中，它将计算每种污染物的测量次数。而当*需要一个包含两个变量的条形图*时，一个用于分类值，第二个用于与每个类别关联的值（在我们的示例中，是期间内污染物的总量），则应将属性 `stat` 显式设置为值 `identity`（`stat='identity'`）。另一个重要属性是 `position`，它控制条形组的可视化，其中对于每组，条形可以并排放置（`position='dodged'`）或一个叠在另一个上面（`position='stacked'`），这是默认设置。下一个示例展示了一个包含两个变量的简单条形图，x 轴上是污染物名称，y 轴上是它们的数量，因此指定了 `stat='identity'`。图 2.1 显示了结果。

```r
library(ggthemes)

df1_grp %>% ggplot(aes(x=pollutant, y=total)) +
  geom_bar(aes(fill=pollutant), stat="identity") +
  scale_fill_viridis_d(option = "rocket")+
  theme_clean()
```

让我们看看一个使用*自定义调色板*和*条形水平方向*（函数 `coord_flip()` 切换轴）的变体。条形也按照污染物数量递增排序，通过使用函数 `reorder()` 对 *x* 轴（即 `x=reorder(pollutant, total)`）进行排序。函数 `reorder()` 接受两个参数：第一个是要重新排序其元素的变量，在我们的例子中是 *pollutant*，第二个是用于排序的值的变量。

## 2 条形图

![](img/f55a40b4f225930378277f4325652a27_57_0.png)

图 2.1 包含两个变量的条形图。

![](img/f55a40b4f225930378277f4325652a27_57_1.png)

图 2.2 使用自定义调色板、水平条形方向和有序条形的条形图。

定义顺序，在我们的例子中是*总量*。我们通过指定颜色的十六进制RGB代码（RGB是当前使用的主要颜色模型的名称）来使用自定义调色板，并使用函数`labs()`设置坐标轴标签，图例被省略（`show.legend=FALSE`），因为它是不必要的（图2.2）。

```r
cols=c("C6H6"="#bda50b", "CO_8h"="#a1034a",
"NO2"="#295eb3", "O3"="#94770f", "PM10"="#471870",
"PM25"="#94420f", "SO2"="#356604")
```

```r
df1_grp %>%
    ggplot(aes(x=reorder(pollutant, total), y=total)) +
    geom_bar(aes(fill=pollutant), stat="identity",
             alpha=0.8, show.legend = FALSE) +
    scale_fill_manual(values = cols)+
    labs(x="Pollutant", y="Quantity")+
    coord_flip()+
    theme_light()
```

##### 2.1.1 条形图与连续变量：值范围

我们常常希望使用连续变量的值，但仍然想生成条形图。由于它们是连续尺度上的值，不能直接使用（可能每个值只有一个数据点）。解决方案是定义*值范围*，并将这些范围用作新分类变量的值。

在我们的例子中，我们可能希望将污染物数量划分为范围，并使用条形图来统计每个范围的天数。这种方法类似于我们在上一节中看到的基于阈值为散点图标记着色的方法。对于污染物，应该考虑到它们的尺度差异很大，因此范围应该为单个污染物或尺度相似的污染物单独定义。我们考虑单个污染物（即PM10），并再次使用函数*cut* ()来定义范围。新列*range*将记录每个数据点对应的范围。

```r
df1_PM10 = filter(df1, pollutant=="PM10")
df1_PM10$value=as.numeric(df1_PM10$value)
```

为了定义范围，我们考虑最小值和最大值，对于PM10分别是10和97，并定义合理数量的范围，例如：<30, 30-40, 40-50, 50-60, 60-70, 70-80, >80。

```r
df1_PM10$range <- cut(df1_PM10$value,
                     breaks=c(0, 30, 40, 50, 60, 70, 80, 120),
                     labels=c('<30','30-40','40-50','50-60',
                              '60-70','70-80','>80'))
```

我们可以使用列*range*并统计每个范围的观测数来生成条形图。这次*stat='count'*是正确的，并且作为默认值，可以省略（图2.3）。

![](img/f55a40b4f225930378277f4325652a27_59_0.png)

```r
df1_PM10 %>%
  ggplot(aes(x=range)) +
  geom_bar(aes(fill=range), show.legend = FALSE) +
  scale_fill_tableau(palette = "Miller Stone")+
  labs(x="Value ranges: PM10", y="Number of days")+
  theme_minimal()
```

#### 2.2 Python: Seaborn

我们使用Seaborn复现用ggplot看到的例子。首先，数据需要为绘图做好准备。

```python
df=pd.read_csv("datasets/Milan_municipality/
                qaria_datoariagiornostazione_2021.csv", sep=";")
df.columns=['station_id', 'date', 'pollutant', 'value']

df["date"]=pd.to_datetime(df["date"], format="%Y-%m-%d")
df=df[~df.isna().any(axis=1)]

df_grp=df.groupby(["pollutant"])[["value"]].sum()
df_grp.reset_index(inplace=True)
```

现在我们有了每种污染物的总量，可以开始使用函数`sns.barplot()`绘制一个简单的条形图，我们为其添加了一些选项：属性`order`用于对条形进行排序，它有一个特殊的语法，通用模板如下：`order=df.sort_values("variable_y", ascending=False).variable_x)`，意思是*variable_x*是其条形应被排序的变量，*variable_y*是其值定义排序标准（升序或降序）的变量。最后一个选项，我们将*x*轴的*刻度标签*旋转45°以提高可读性，并设置坐标轴标签（图2.4）。

![](img/f55a40b4f225930378277f4325652a27_60_0.png)

**图 2.4** 条形有序且x刻度旋转的条形图。

```python
sns.barplot(data=df_grp, x="pollutant", y="value",
            order=df_grp.sort_values("value",ascending=
            False).pollutant, palette='mako')

plt.xticks(rotation=45)
plt.xlabel("Pollutant")
plt.ylabel('Quantity')
plt.tight_layout()
```

##### 2.2.1 包含三个变量的条形图

我们可以扩展之前用R看到的例子，以包含第三个变量，即月份。我们希望显示每个月每种污染物的总量。这样我们将得到条形组，每个月一组。我们应该按月份聚合观测值（方法`dt.month`从日期中提取数字形式的月份）。这次，为了根据污染物值区分条形，我们需要使用属性`hue`将颜色与污染物关联起来，在Seaborn中，默认情况下，组内的条形是并排显示的（即，dodged）。图2.5显示了结果。

![](img/f55a40b4f225930378277f4325652a27_61_0.png)

**图 2.5** 包含三个变量和条形组的条形图。

```python
df_grp2= df_py.groupby([df['date'].dt.month, "pollutant"])[["value"]].sum()
df_grp2.reset_index(inplace=True)
df_grp2= df_grp2.rename(columns={"date":"month"})

sns.barplot(data=df_grp2, x='month', y="value",
            hue="pollutant", palette='mako')

plt.xticks(rotation=30)
plt.xlabel("Month")
plt.ylabel('Quantity')
plt.tight_layout()
```

条形图是正确的，尽管样式可以改进。例如，我们可以使用*月份名称*并将*图例移到绘图区域外*。首先，列*month*应转换为*datetime*类型。然后，我们可以使用方法*dt.month_name()*来获取月份名称。对于图例，要将其移到绘图区域外，特定函数`sns.move_legend()`有属性`bbox_to_anchor`，与之前图形共有的样式选项已被省略（图2.6）。

> **提示**

要将图例定位在绘图区域外的右上角，组合"upper left"和*bbox_to_anchor=(1, 1)*可以精确实现该效果，尽管其格式不太直观。

![](img/f55a40b4f225930378277f4325652a27_62_0.png)

图 2.6 使用月份名称且图例移到绘图区域外的条形图。

```python
df_grp2["month"]=pd.to_datetime(df_grp2["month"], format="%m")

g=sns.barplot(df_grp2, x=df_grp2["month"].dt.month_name(),
              y="value", hue="pollutant", palette='mako')

plt.xticks(rotation=30)
plt.xlabel("")
plt.ylabel('Quantity')
sns.move_legend(g, "upper left", bbox_to_anchor=(1, 1))
```

让我们考虑一个变体，使用调色板（`sns.color_palette()`）并使用*堆叠条形*而不是并排条形，为此属性`dodge`必须设置为`False`（`dodge=False`）。图2.7显示了结果，与之前图形共有的样式选项已被省略。

```python
pal=sns.color_palette("magma")

g=sns.barplot(data=df_grp2,
              x=df_grp2["month"].dt.month_name(), y="value",
              hue="pollutant", dodge=False, palette=pal)
```

##### 2.2.2 从连续变量获取值范围

要从连续变量创建分类值，*pandas*提供了函数`pd.cut()`，与相应的R函数非常相似。在示例中，我们选择单个污染物（即NO₂），并在新列*range*中定义一系列值范围。

## 2 条形图

![](img/f55a40b4f225930378277f4325652a27_63_0.png)

图 2.7 堆叠条形图。

```python
df_NO2= df[df.pollutant=="NO2"]

df_NO2[range] = pd.cut(x=df_NO2['value'],
    bins=[0, 30, 40, 50, 60, 70, 80, 100, 120, 140, 200],
    labels=['<30','30-40','40-50','50-60','60-70','70-80',
            '80-100','100-120','120-140','>140'])
```

| station_id | date | pollutant | value | range |
|---|---|---|---|---|
| 2 | 2021-12-31 | NO2 | 54.0 | 50-60 |
| 8 | 2021-12-31 | NO2 | 51.0 | 50-60 |
| 11 | 2021-12-31 | NO2 | 59.0 | 50-60 |
| 17 | 2021-12-31 | NO2 | 67.0 | 60-70 |
| 20 | 2021-12-31 | NO2 | 54.0 | 50-60 |

这次，我们想统计每个范围值的观测数，Seaborn区分两种情况：函数`sns.barplot()`用于*两个变量*的条形图，而对于只有*一个变量*的情况，则使用函数`sns.countplot()`。图2.8显示了结果。

```python
plt.figure(figsize = (8,5))
plt.rcParams.update({'font.size': 16})

sns.countplot(data=df_py_NO2, x="range", palette="viridis")
```

##### 2.2.3 子图可视化

函数 `pd.cut()` 的一个有用变体是函数 `pd.qcut()`，其中字母 *q* 代表 *分位数*。使用此函数，变量值的整个范围被划分为分位数，其基本属性是 *q*，它有两种形式：

- `q=<number>` 表示值的范围被划分为指定数量的箱，这些箱的界限被自动设置，以使每个箱的出现次数尽可能平衡（即，箱的高度将尽可能相似）。
- `q=[list of values]` 表示值的范围被划分为分布的指定分位数（例如，`q=[0, .2, .4, .6, .8, 1]`）。

我们可以使用 `qcut()` 函数进行两个示例。

```python
df_NO2= df[df.pollutant=="NO2"]
df_NO2['es1'] = pd.qcut(df_NO2['value'], q=4)
df_NO2['es2'] = pd.qcut(x=df_NO2['value'],
                        q=[0, .2, .4, .6, .8, 1])
```

图 2.8 基于连续变量值范围的条形图。

```python
plt.xticks(rotation=30)
plt.title("Quantity of NO2")
plt.xlabel("Range")
plt.ylabel('Count')
```

# 40 | 2 条形图

图 2.9 使用分位数表示、子图和样式选项的条形图。

在可视化中，我们添加了一个重要细节，以获得类似于我们使用 R 的 *patchwork* 库生成的结果，该库允许将多个图并排或堆叠绘制。在这种情况下，我们使用 matplotlib *subplots*，它缺乏 *patchwork* 的直观语法，但提供了广泛的可视化可能性。要使用的函数是 *plt.subplots()*，其第一个属性代表子图网格的 *行数*，第二个代表 *列数*（默认为 1），*figsize()* 指定整个图的大小。子图与标准参数 *ax*（坐标轴）相关联，在我们的示例中，它将是一个包含两个元素的数组，*ax[0]* 和 *ax[1]*，分别对应于第一个和第二个子图。通过使用 *ax[0]* 和 *ax[1]*，子图可以具有特定的格式；在示例中，它们将具有不同的标题和不同的轴选项（图 2.9）。

```python
df_py_NO2['es1'] = pd.qcut(df_py_NO2['value'], q=4)
df_py_NO2['es2'] = pd.qcut(x=df_py_NO2['value'],
                          q=[0, .25, .5, .75, 1])

f, ax = plt.subplots(2, figsize=(5, 4))
pal=sns.color_palette("viridis")

sns.countplot(data=df_py_NO2, x="es1", palette=pal, ax=ax[0])
sns.countplot(data=df_py_NO2, x="es2", palette=pal, ax=ax[1])

ax[0].set(title="ES 1: q=4")
ax[1].set(title="ES 2: q=[0, .25, .5, .75, 1]")
ax[0].xaxis.set_tick_params(labelsize=7)
ax[1].xaxis.set_tick_params(labelsize=7)
f.tight_layout()
```

> **提示**

R 函数 `qcut()` 包含在 *timereg* 包中，其工作方式与 `pd.qcut()` 相同。

## 3

### 分面图

*分面图* 代表数据可视化的典型模式之一。其思想是将一组图呈现为一个单一的可视化。然而，以分面形式呈现的图形并非独立且不相关；相反，它们是通过选择特定的数据框变量/列生成的图形，并且对于该变量的每个唯一值，使用共同的 ggplot 定义和美学生成一个图。例如，我们可能希望按年可视化某些地点的游客到达情况。因此，如果我们有一个时间序列（即，每年的游客到达量），但在多个背景下观察（例如，不同的国家），我们该如何用图形表示它？有多种选择。例如，使用折线图，每条线代表某个国家的数据；或者使用堆叠条形图，每个堆叠段对应一个国家。但我们可能更愿意分别查看不同国家的数据，而不是将它们浓缩到一个图中，例如为了更好的清晰度；在这种情况下，我们该怎么做？一个简单的解决方案是从数据框中提取行的子集，每个国家一个子集，然后单独绘制它们。当然，这可行，但效率低下，最终我们会得到几个不同的图需要以某种方式管理。这时，分面可视化提供了一个巧妙的解决方案，它允许在一次执行中创建一个图网格，每个国家一个图，显示每年的游客到达量。像这样的情况是分面图的完美应用场景。这是一个智能且便捷的解决方案，但需要谨慎，因为很容易最终生成一个过大的图网格，这将计算密集且难以解释。在其他情况下，用于生成分面的变量选择不当，可能会导致一个图网格，其中只有少数几个显示有信息的结果，而其他图看起来毫无意义。然而，当分面图使用得当时，它们通常代表一个优秀的解决方案。

#### 3.1 R: ggplot

##### 3.1.1 案例 1：温度

我们使用卡内基梅隆大学关于 2010–2022 年美国某些城市每日温度的数据。要生成分面可视化，ggplot 中有两种格式：基于单个变量不同值的网格（函数 `facet_wrap()`）或基于两个变量不同值组合的网格（函数 `facet_grid()`）。

> **警告**

每个分面实际上是一个完整的图形，需要绘制；因此，分面网格在生成时可能计算密集和/或难以阅读。值得预先估计将要生成的分面数量；当分面大约有十几个时，这已经是一个相当多的图形数量，如果数量达到几十个，那可能就过多了。当使用函数 `facet_grid()` 时，更应谨慎，因为两个变量不同值的组合可能增长很快。

在第 1 章中，我们看到了一个散点图，它将六个美国城市的每日温度作为单一可视化呈现，并评论说，虽然散点图的整体形状提供了信息，但很难清晰地识别所有城市的数据点。现在，我们看看如何通过分面可视化，有效地将不同城市分离到单独的图中。变量 `city` 用于通过函数 `facet_wrap()` 生成分面。这里我们使用与第 1 章中从读取数据集并准备可视化时派生的相同数据框 `citiesL`。选择最低温度，年份从 2010 年到 2022 年。`lubridate` 包的函数 `year()` 从日期中提取 `year` 分量。图 3.1 显示了分面的结果。

```r
filter(citiesL, lubridate::year(Date)>=2010, tminmax=="tmin") %>%
  ggplot(aes(x=Date, y=temp)) +
  geom_point(aes(color=city),size=0.01, show.legend = FALSE) +
  facet_wrap(vars(city), ncol = 3)+
  scale_color_wsj()+
  scale_x_date(date_breaks = "2 years",
              date_labels = "%Y")+
  scale_y_continuous(breaks = c(-40,-20,0,20,40,60,80,100))+
  labs(x="", y="Temperature (F)",
       color="City", subtitle="Minimum Temperatures 2010-2022")+
  theme_light()
```

图 3.1 美国某些城市的温度测量，最低温度，分面可视化。

##### 3.1.2 案例 2：空气质量

这次，我们重用关于米兰市空气质量测量的数据。我们首先使用 *lubridate* 包的函数 month() 从日期中提取 *月份* 分量。

```r
df2%>%filter(!is.na(value)) -> df2
df2$value= as.numeric(df2$value)
df2%>%mutate(month= lubridate::month(date)) -> df2
```

```
# A tibble: 4,416 × 5
  station_id date       pollutant value month
       <dbl> <date>     <chr>     <dbl> <dbl>
1          2 2021-12-31 C6H6          2    12
2          2 2021-12-31 NO2           54    12
3          2 2021-12-31 O3             2    12
```

## 46 | 3 个方面

|    |   | 2021-12-31 | PM10 |   50 |   12 |
|---:|---:|:---|:---|---:|---:|
|  4 |  2 | 2021-12-31 | PM10 |   50 |   12 |
|  5 |  2 | 2021-12-31 | PM25 |   32 |   12 |
| # ... 还有 4,411 行 |

我们希望展示每个月每种污染物的总量。首先，我们需要对每个月和每种污染物进行聚合计算，得出总量。

```r
df2%>%group_by(month, pollutant)%>%
    summarize(total=sum(value)) -> df2_grp
```

```
# A tibble: 84 × 3
# Groups:   month [12]
   month pollutant  total
   <dbl> <chr>      <dbl>
 1     1 C6H6         100
 2     1 CO_8h         74
 3     1 NO2         7106
 4     1 O3          1119
 5     1 PM10        2493
 6     1 PM25         910
 7     1 SO2          95.5
# ... 还有 77 行
```

现在我们可以使用分面和一些样式选项来生成条形图。我们通过将月份编号替换为名称来指定月份名称。为此，我们使用 `scale_x_discrete()` 函数。对于 y 轴或连续值，也存在类似的函数（即 `scale_y_discrete()`、`scale_x_continue()`、`scale_y_continue()`）。在这种情况下，显示图例是多余的，我们通过选项 `show.legend=FALSE` 将其省略。图 3.2 展示了结果。

```r
df2_grp %>% ggplot(aes(x=as.factor(month), y=total)) +
    geom_bar(aes(fill=pollutant),stat="identity", show.legend = FALSE) +
    scale_fill_viridis_d(option='cividis')+
    facet_wrap(vars(pollutant), ncol = 3)+
    labs(x="Month", y="Total value ")+ 
    scale_x_discrete(labels=c("1" = "January", "2" = "February",
                              "3" = "March", "4" = "April", "5"= "May",
                              "6" = "June", "7" = "July", "8" = "August",
                              "9" = "September", "10" = "October",
                              "11" = "November", "12" = "December"))+
    theme_clean()+
    theme(axis.text.x = element_text(angle = 90, hjust = 1),
          axis.text = element_text(size = 12))
```

结果显示了不均匀的分面，其中三个分面的 y 轴刻度差异过大，无法有意义地呈现。解决此问题的一种方法是使分面的 y 轴刻度独立（或者如果是 x 轴的情况，则使 x 轴刻度独立）。这可以通过向 `facet_wrap()` 函数添加 `scales` 属性来简单实现，该属性的值可以是 `free`、`free_x` 或 `free_y`，分别用于使两个轴刻度独立、仅使 x 轴刻度独立或仅使 y 轴刻度独立。在我们的例子中，应该是 `scales="free_y"`。图 3.3 展示了可视化效果的变化。

```r
facet_wrap(vars(pollutant), ncol= 3, scales= "free_y")+
...
```

从技术上讲，我们已经解决了这个问题，但仍需谨慎：观察者很容易忽略不同刻度的存在，从而可能误以为不同分面中的数据可以直接比较。这可能导致严重的错误。根据这种风险的严重程度，选择使用不同刻度的分面值得考虑。否则，可以选择不同的图表组织方式，例如下面的例子。

让我们考虑一个变体，添加第四个变量 `station_id`，代表具体的监测站。我们再次进行聚合，以获得每个监测站、每个月和每种污染物的总量。

```r
df2%>%group_by(station_id, month, pollutant)%>%
    summarize(total=sum(value)) -> df3_grp
```

```
# A tibble: 239 × 4
# Groups:   station_id, month [60]
  station_id month pollutant total
       <dbl> <dbl> <chr>     <dbl>
1          2     1 C6H6       25.5
2          2     1 NO2       1410 
3          2     1 O3         614 
4          2     1 PM10       657 
5          2     1 PM25       508 
6          2     1 SO2        95.5
# ... 还有 233 行
```

我们可以使用 *month*、*total* 和 *pollutant* 变量来绘制条形图，并使用 *station_id* 进行分面。样式通过自定义颜色进行定制。图 3.4 所示的结果在美学上令人愉悦且信息丰富，没有像前一种情况那样的歧义风险。

```r
df3_grp %>% ggplot(aes(x= as.factor(month), y= total)) +
  geom_bar(aes(fill= pollutant), stat= "identity") +
  scale_fill_viridis_d() +
  facet_wrap(vars(station_id), ncol= 3) +
  labs(x= "Month", y= "Values") +
  scale_x_discrete(labels=c("1" = "January", "2" = "February",
                            "3" = "March", "4" = "April", "5"= "May",
                            "6" = "June", "7" = "July", "8" = "August",
                            "9" = "September", "10" = "October",
                            "11" = "November", "12" = "December")) +
coord_flip() +
theme_clean() +
theme(axis.text.x = element_text(angle = 90, hjust = 1),
      axis.text = element_text(size = 12))
```

**图 3.4** 使用条形图的分面可视化，所有分面都易于阅读且平衡。

#### 3.2  Python: Seaborn

在 Seaborn 中，分面以一种特殊的方式管理，有两种不同的方法：一种更简单但灵活性有限，另一种稍复杂但更通用。让我们从简单的方法开始。

这种方法基于*已经配置好用于生成分面可视化*的特殊函数。每个函数适用于一组图形类型。主要的分面导向函数有：

- `sns.relplot()` 为*散点图*和*折线图*生成分面可视化。
- `sns.catplot()` 为基于*分类变量*的多种图形（例如*条形图*、*箱线图*和*分类散点图变体*）生成分面。
- `sns.displot()` 为*单变量*和*双变量分布*（例如*直方图*和*核密度图*）生成分面。

要指定特定的图形类型，所有这些函数都有 `kind` 属性，`col` 属性设置为用于定义分面的变量/列。

> **提示**
>
> 这些函数也可以通过省略指定分面变量的 `col` 属性来生成没有分面的普通图形。这种可能性可能暗示总是使用这些函数代替更具体的函数（例如 `scatterplot()`、`barplot()` 和 `boxplot()`），正如（不幸地）一些在线材料所建议的那样。但这并不是一个好做法，因为这些函数相对于更具体的函数存在局限性，适应性较差，这可能导致图形质量较差。

##### 3.2.1 散点图和折线图的分面

使用 `relplot()` 函数，支持两种图形类型：

- `scatterplot`，通过指定 `kind="scatter"`（默认）。
- `line plot`，通过指定 `kind="line"`。

用法很简单。我们可以用 2010-2022 年美国一些城市的每日温度数据来复制前面的例子，并使用变量 `city` 进行分面。与 `scatterplot()` 和 `lineplot()` 等特定函数相比，一个限制是图表不能通过通常的 `plt.figure(figsize = ())` 调整大小，并且通常不支持许多 `pyplot` 的方法，例如旋转刻度标签的方法。在示例中，我们将 `kind` 属性设置为 `scatter`（尽管这是默认值，但并非必需），将 `col` 设置为 `city`，将 `col_wrap` 设置为 3 以获得三列的网格，并将 `height` 设置为单个分面的高度。为了旋转刻度标签，我们需要采用与前面示例不同的方法。图 3.5 展示了结果。

```python
g=sns.relplot(data=dataT, x="Date", y="temp", hue="city",
              s=1, palette="magma", kind="scatter",
              col="city", col_wrap=3, height=2.3)
g.tick_params(axis='x', rotation=45)
g.set_axis_labels("",'Temperatures (F)')
```

关于图形选项（例如标记、调色板和比例大小）的完整概述，请参考优秀的 Seaborn 在线文档。

##### 3.2.2 折线图

对于折线图，与散点图的唯一区别是 `kind="line"` 和用于设置线宽的 `linewidth`。以下代码是与前面散点图对应的折线图。

## 3.2.3 分类变量的分面与图形

通过函数 `catplot()`，我们可以为以下类型的图形生成分面可视化：

-   条带图，使用 kind="strip"（默认）。
-   蜂群图，使用 kind="swarm"。
-   箱线图，使用 kind="box"。
-   小提琴图，使用 kind="violin"。
-   箱形图，使用 kind="boxen"。
-   点图，使用 kind="point"。
-   条形图，使用 kind="bar"。
-   计数图，使用 kind="count"。

我们不会看到所有这些图形类型的示例，其中许多将在后续章节中专门介绍，而其他一些只是简单的变体。

## 3.2.4 分面与条形图

要获得带条形图的分面可视化，我们使用 `kind=bar`。结果很容易获得，但与 ggplot 的等效功能相比，其可定制性不强。

我们使用之前关于米兰空气质量和污染物的数据来复制之前的示例。需要进行一些常见的数据整理操作来准备数据框。

```python
df["data"] = pd.to_datetime(df["date"], format="%Y-%m-%d")
df = df[~df.isna().any(axis=1)]
df_grp1 = df.groupby([df['date'].dt.month_name(), "pollutant"])[["value"]].sum()

df_grp1.reset_index(inplace=True)
df_grp1 = df_grp1.rename(columns={"date":"month"})
```

| | month | pollutant | value |
|---|---|---|---|
| 0 | April | C6H6 | 32.2 |
| 1 | April | CO_8h | 38.3 |
| 2 | April | NO2 | 5 798.0 |
| 3 | April | O3 | 3 405.0 |
| 4 | April | PM10 | 1 806.0 |
| ... | ... | ... | ... |
| 79 | September | NO2 | 7 549.0 |
| 80 | September | O3 | 4 686.0 |
| 81 | September | PM10 | 2 027.0 |
| 82 | September | PM25 | 589.0 |
| 83 | September | SO2 | 77.0 |

让我们首先使用*月份*作为分面变量。图 3.6 的结果总体上是正确的，但 y 轴上的刻度仅适用于某些污染物（例如，C6H6、CO_8h 和 SO₂ 的条形图几乎总是不可见）。

```python
sns.set_theme(style="white",font_scale=0.9)

g=sns.catplot(data=df_grp1, x="pollutant", y="value",
              kind="bar", height=2, col="month",
              col_wrap=3, palette='cubehelix')

g.set_axis_labels("Pollutants", 'Quantity')
g.tick_params(axis='x', rotation=45)
```

让我们看一个复制 ggplot 示例的变体。在这种情况下，我们希望将*污染物*作为分面，月份放在 x 轴上，并使用 hue 属性为每种污染物的条形图着色。图 3.7 为了清晰起见，只显示了一个分面的细节（即污染物 NO2），其他分面类似。在这种情况下，结果在视觉上不正确，因为 Seaborn 将条形图绘制为并排分组，这就是它们看起来如此细且难以识别的原因。当使用名称时，月份顺序也是不正确的。

```python
sns.set_theme(style="white", font_scale=0.7)

g=sns.catplot(data=df_grp1, x="month", y="value", hue="pollutant",
              kind="bar", height=2, col="pollutant", col_wrap=3)

g.tick_params(axis='x', rotation=90)
g.tight_layout()
```

问题与简化的分面导向函数（relplot()、catplot() 和 displot()）的局限性有关。为了克服这些局限性，存在一种更通用但更复杂的方法来可视化分面。

## 3.2.5 分面：通用方法

通过生成分面可视化的通用方法，我们能够克服之前看到的简化函数的局限性。我们来思考一下其逻辑。它需要两个步骤：首先，定义分面网格，包含通用元素；然后，指定分面的具体图形类型。
对应这两个步骤的函数是 sns.FacetGrid() 和 map()。这两个函数将通过一个代表图形对象的变量关联起来，模板如下：

```python
g=sns.FacetGrid(general elements)
g.map(specific graphic type and attributes)
```

我们可以复制前面的例子以获得正确的可视化。我们还通过定义一个正确排序的月份名称列表来修正错误的月份名称顺序，并用它来配置函数 `map()` 的 `order` 属性。图 3.8 显示了分面可视化。

```python
list=["January", "February", "March", "April", "May",
      "June", "July", "August", "September", "October",
      "November", "December"]
```

```python
g = sns.FacetGrid(df_grp1, col='pollutant', hue='pollutant',
                  col_wrap=3, height=2, palette='cubehelix')
```

```python
g.map(sns.barplot, 'month', 'value', order= list)
```

```python
g.tick_params(axis='x', rotation=90)
g.set_axis_labels("", 'Quantity')
g.tight_layout()
```

从技术上讲，图形现在是正确的。然而，由于污染物的不同刻度，分面并不均匀。我们可以像使用 ggplot 时那样，通过使 y 轴上的刻度独立来修正它。为此，函数 `FacetGrid()` 具有 `sharex` 和 `sharey` 属性，如果为 `True`，则分别在 x 轴或 y 轴上为所有分面使用共享刻度；如果为 `False`，则不共享。在我们的例子中，我们希望 y 轴上的刻度独立（`sharey=False`），x 轴上的刻度共享（`sharex=True`）。图 3.9 显示了修改后的分面可视化。

```python
g = sns.FacetGrid(df_grp1, col='pollutant', hue='pollutant',
                  col_wrap=3, height=2, sharex=True, sharey=False)
```

正如在 R 部分的等效示例中所观察到的，需要一个警示说明：在分面可视化中使用不同的刻度不应轻率行事，因为观察者很容易被误导，认为分面之间的数量可以直接比较，而没有注意到刻度不同。这种误解可能会引起不小的麻烦。

类似于 R 部分，我们展示一个替代方案，使用第四个变量（station_id）作为分面，并将条形图设置为堆叠。图 3.10 显示了结果。

```python
df_grp2= df.groupby(["station_id", df['date'].\n        dt.month_name(), "pollutant"])[["value"]].sum()

df_grp2.reset_index(inplace=True)
df_grp2= df_grp2.rename(columns={"date":"month", "value":"total"})
```

| | station_id | month | pollutant | total |
|---|---|---|---|---|
| 0 | 2 | April | C6H6 | 12.2 |
| 1 | 2 | April | NO2 | 936.0 |
| 2 | 2 | April | O3 | 1 796.0 |
| 3 | 2 | April | PM10 | 457.0 |
| 4 | 2 | April | PM25 | 324.0 |
| ... | ... | ... | ... | ... |
| 234 | 7 | October | O3 | 1 267.0 |
| 235 | 7 | October | PM10 | 752.0 |
| 236 | 7 | September | NO2 | 1 367.0 |
| 237 | 7 | September | O3 | 2 317.0 |
| 238 | 7 | September | PM10 | 479.0 |

```python
sns.set_theme(style="white",font_scale=0.7)

list=["January", "February", "March", "April", "May", "June",
      "July", "August", "September", "October", "November",
      "December"]

g2 = sns.FacetGrid(df_grp2, col='station_id', hue='pollutant',
                   palette='cubehelix', col_wrap=3, height=2)

g2.map(sns.barplot, 'total', 'month', order= list).add_legend()

g2.set_axis_labels("Quantity", "")
g2.tight_layout()
```

## 4 直方图与核密度图

*直方图*是一种基于连续变量的传统图形类型。对于该变量的值，它定义了一定数量的范围，称为*箱*，并计算每个箱的观测数量。从视觉上看，它具有示意性，通常美学上很简单，但它可以提供有关数据的有用信息。因此，它经常被用作分析工具，而不仅仅是在演示中，以研究数据的一般特征，例如异常分布。重要的是要记住，当测试多种*箱宽*或*数量*的组合时，直方图最为有用。

### 数据集

在本节中，我们使用数据集 *Compiled historical daily temperature and precipitation data for selected 210 U.S. cities*，作者 Yuchuan Lai 和 David Dzombak，卡内基梅隆大学，以及 *Report qualità aria 2021*（译为：2021年空气质量报告），米兰市政厅开放数据，这些之前已经介绍过。以下是新的数据集：
*Bologna – B&B List*，意大利博洛尼亚市政厅开放数据 (https://open-data.comune.bologna.it/explore/dataset/bologna-rilevazione-airbnb/information/?disjunctive.neighbourhood&disjunctive.room_type)，
*版权*：Creative Commons CC BY-4.0。

#### 4.1 R: ggplot

用于直方图的主要 ggplot 函数是 `geom_histogram()`，它有两个主要属性，可作为替代方案使用：

-   `binwidth` 定义*箱的宽度*；在这种情况下，箱的数量由整个值范围除以箱的宽度得出，结果是

## 4 直方图与核密度图

![](img/f55a40b4f225930378277f4325652a27_85_0.png)

图 4.1 分箱数量等于30。

通常四舍五入为最大整数：*bins=round((max(values)-min(values))/binwidth)*

- *bins* 定义分箱数量，在此情况下，箱宽计算为 *binwidth=round((max(values)-min(values))/bins)*

##### 4.1.1 单变量分析

简而言之，单变量分析意味着统计量是独立分析的，一次一个。这是直方图的经典参考案例，用于在视觉上检查单个变量在不同箱宽或箱数下的值分布。

让我们先看一个例子，使用2010年至2022年美国一些城市的每日温度数据。我们尝试使用 *bins=30*，然后使用 *binwidth=10*。一些样式元素使用函数 *theme()* 提供的众多选项进行格式化。图4.1和图4.2显示了这两种情况的直方图。

```r
# Number of bins: 30

filter(df, tminmax=="tmin", lubridate::year(Date)>=2010)%>%
ggplot() +
  geom_histogram(aes(temp), bins=30,
                     fill="white", color="lightblue", na.rm=TRUE) +
```

![](img/f55a40b4f225930378277f4325652a27_86_0.png)

图 4.2 箱宽等于10。

```r
labs(x="Temperature range", y="Count")+
theme_clean()+
theme(panel.grid.major.y = element_blank(),
      legend.position = 'none')+
theme(axis.text.x =
      element_text(size = 12, hjust = .75))

# Bin width: 5

filter(df, tminmax=="tmin", lubridate::year(Date)>=2010) %>%
ggplot() +
  geom_histogram(aes(temp), binwidth=10,
                 fill="white", color="lightblue", na.rm=TRUE) +
  labs(x="Temperature range", y="Count")+
  theme_minimal()+
  theme(panel.grid.major.y = element_blank(),
        legend.position = 'none')+
  theme(axis.text.x =
        element_text(size = 12, vjust = 6, hjust = .75))
```

我们可以使用分面来查看温度的月度分布，在函数 `facet_wrap()` 中，符号 `~ Month` 等同于 `vars(Month)`。图4.3显示了结果。

![](img/f55a40b4f225930378277f4325652a27_87_0.png)

图 4.3 使用直方图的分面可视化。

> **提示**

要让分面标题显示月份名称而不是月份编号，与坐标轴的情况不同，没有现成的 `scale_` 函数可用。需要一点创造力。以下是步骤。

使用 `mutate()`，创建一个新列 `Month`，其值为月份编号。然后，第二个 `mutate()` 将新列转换为因子，并将值（1...12）关联到水平（`factor level`）（"1"..."12"），并将水平关联到 `labels`（"January"..."December"）。函数 `facet_wrap()` 将使用标签作为标题。

```r
mutate(df, Month=month(Date)) %>%
mutate(Month=factor(Month,
                    levels = c("1", "2", "3", "4", "5", "6", "7",
                              "8", "9", "10", "11", "12"),
                    labels = c("January", "February", "March", "April", "May",
                              "June", "July", "August", "September", "October",
                              "November", "December"))) %>%
filter(tminmax=="tmin", lubridate::year(Date)>=2010) %>%
ggplot() +
geom_histogram(aes(temp), binwidth=2,
               fill="lightblue", color="gray50", na.rm=TRUE) +
facet_wrap(~ Month, ncol = 3) +
labs(x="Temperature range", y="Count") +
theme_clean() +
theme(panel.grid.major.y = element_blank())
```

##### 4.1.2 双变量分析

简而言之，双变量分析意味着两个统计量被一起分析。在这种情况下，图形的形式不太熟悉，尽管在美学上更具冲击力。`ggplot` 使用两个函数 `geom_bin2d()` 和 `geom_hex()` 作为传统单变量情况的双变量扩展。对于*核密度估计*（`kde`），有函数 `geom_density2d()` 和 `geom_density2d_filled()` 可用。在第二种情况下，结果将显示在值的二维空间中，点密度较高的位置。

对于这个例子，我们再次使用美国一些城市的每日温度数据集。在这种情况下，数据应该是同质的，意味着不能混合从具有非常不同特征的环境中收集的观测值，例如如果我们混合来自菲尼克斯（美国最热的城市之一）和密尔沃基（最冷的城市之一）的数据。因此，我们只选择一个城市，纽约市。变量是月份和温度。

我们从 `geom_bin2d()` 和 `geom_hex()` 开始；它们的使用很简单，与单变量情况非常相似。月份通过包 `lubridate` 的函数 `month()` 使用属性 `label` 获取月份名称；添加了其他样式选项，例如 `scale_fill_continuous()` 用于设置颜色渐变，`scale_x_continuous()` 用于在x轴上显示10个刻度。最后，使用函数 `theme()` 调整了其他格式选项。选择了最高温度；分箱的范围为5°F。图4.4显示了结果，应根据颜色比例尺进行解释，图块的色调越深，观测值越密集；例如，在七月和八月，80–85°F范围内的温度最常见。

![](img/f55a40b4f225930378277f4325652a27_89_0.png)

图 4.4 使用矩形图块的双变量分析直方图。

```r
filter(df, city=="New York", tminmax=="tmax") %>% ggplot() +
  geom_bin2d(aes(x=temp, y=lubridate::month(Date, label=TRUE)),
             binwidth=5, na.rm=TRUE) +
  scale_fill_continuous(low="lightblue", high="darkred") +
  scale_x_continuous(breaks = waiver(), n.breaks = 10)+
  labs(
    x="Temperature (F)",
    y="Month",
    subtitle="New York City: Maximum temperature/Month (1869-2022)"
  )+
  theme_light() +
  theme(panel.grid.major.y = element_blank(),
        legend.position = 'none',
        axis.text.x = element_text(hjust = .75),
        axis.text = element_text(size = 14),
        axis.title = element_text(size = 14))
```

我们尝试使用函数 `geom_hex()`，它产生略有不同的视觉表示，使用六边形图块而不是矩形图块，与前面图形共有的样式选项已省略；在这种情况下，图块的色调越浅，观测值越密集，x轴的箱宽设置为2（`binwidth=c(2,1)`）（见图4.5）。

![](img/f55a40b4f225930378277f4325652a27_90_0.png)

图 4.5 使用六边形图块的双变量分析直方图。

```r
filter(df, city=="New York", tminmax=="tmax") %>% ggplot() +
  geom_hex(aes(x=temp, y=lubridate::month(Date, label=TRUE)),
           binwidth=c(2,1), na.rm=TRUE) +
  scale_fill_continuous(low="darkblue", high="gold") +
...
```

对于这些类型的图形，颜色和样式选项的良好选择很重要，因为美学冲击力可能非常有效。

分面可视化也可以用于双变量直方图。这里我们选择一些年份（即1870、1920、1970、2000、2010和2021），并绘制纽约最高温度相对于月份的分布分面。同样，我们省略了与前面图形共有的样式选项。图4.6显示了分面可视化。

```r
yearsNY=c("1870","1920","1970","2000","2010","2021")

filter(df, city=="New York", tminmax=="tmax",
       lubridate::year(Date) %in% yearsNY) %>% ggplot() +
  geom_bin2d(aes(x=temp, y=lubridate::month(Date, label=TRUE)),
             binwidth=5, na.rm=TRUE) +
  facet_wrap(vars(lubridate::year(Date)), ncol= 3)+
  scale_fill_gradient(low="deepskyblue1", high="darkorange") +
...
```

# 纽约市：最高温度/月份

![](img/f55a40b4f225930378277f4325652a27_91_0.png)

图 4.6 使用分面可视化的双变量分析直方图。

##### 4.1.3 核密度图

我们现在转向使用 `geom_density2d()` 和 `geom_density2d_filled()` 的*核密度图*情况。结果在定性上与前两个函数获得的结果相似，但由于分析方法不同和独特的图形形式，存在一些显著差异。我们仍然在纽约，并保持分面可视化，这次仅针对1940、1970、2000和2021年。对于此图，月份名称不能用作y轴的分类变量，需要数值连续值；分箱数量为20，意味着大约5°F的温度范围。图4.7中的图显示了代表特定密度水平（*等密度线*）的曲线，曲线数量越多，数据点的密度越大。例如，我们仍然看到在八月，温度密集地集中在80°F左右；尽管从1940年到2021年，温度分布的变化是可见的。

```r
yearsNY=c("1940", "1970", "2000", "2021")

filter(df, city=="New York", tminmax=="tmax",
       lubridate::year(Date) %in% yearsNY) %>%
  ggplot() +
  geom_density2d(aes(x=temp, y=lubridate::month(Date)),
                 bins=20, na.rm=TRUE) +
  facet_wrap(vars(lubridate::year(Date)), ncol = 2) +
  scale_x_continuous(breaks = waiver(), n.breaks = 10) +
  scale_y_continuous(breaks = waiver(), n.breaks = 12) +
...
```

第二个函数的结果在定性上相似，只是它使用颜色比例尺而不是等密度线来指示密度水平。我们使用与前面图形相同的设置，只是函数不同。图4.8显示了结果，它比等密度线更直观，尽管不够精确。

```r
yearsNY=c("1940", "1970", "2000", "2021")
filter(df, city=="New York", tminmax=="tmax",
       lubridate::year(Date) %in% yearsNY) %>% ggplot() +
  geom_density2d_filled(aes(x=temp, y=lubridate::month(Date)),
                        bins=20, na.rm=TRUE) +
  facet_wrap(vars(lubridate::year(Date)), ncol = 2) +
  scale_fill_viridis_d(option="plasma") +
  scale_x_continuous(breaks = waiver(), n.breaks = 10) +
  scale_y_continuous(breaks = waiver(), n.breaks = 12) +
...
```

最后，对于好奇的读者，我们也展示了*最低温度*的结果，仍然在纽约，并且与前面图形的年份相同（图4.9）。

## 纽约市：最高气温/月份

![](img/f55a40b4f225930378277f4325652a27_93_0.png)

图 4.7 带等密度曲线的双变量分析核密度图。

## 纽约市：最高气温/月份

![](img/f55a40b4f225930378277f4325652a27_94_0.png)

![](img/f55a40b4f225930378277f4325652a27_94_1.png)

![](img/f55a40b4f225930378277f4325652a27_94_2.png)

![](img/f55a40b4f225930378277f4325652a27_94_3.png)

图 4.8 带颜色渐变的双变量分析核密度图，纽约市最高气温。

## 纽约市：最高气温/月份

![](img/f55a40b4f225930378277f4325652a27_95_0.png)

![](img/f55a40b4f225930378277f4325652a27_95_1.png)

![](img/f55a40b4f225930378277f4325652a27_95_2.png)

![](img/f55a40b4f225930378277f4325652a27_95_3.png)

图 4.9 带颜色渐变的双变量分析核密度图，纽约市最低气温。

```
yearsNY=c("1940","1970", "2000","2021")
filter(df, city=="New York", tminmax=="tmin",
       lubridate::year(Date) %in% yearsNY) %>% ggplot() +
  geom_density2d_filled(aes(x=temp, y=lubridate::month(Date)),
                        bins=20, na.rm=TRUE) +
  facet_wrap(vars(lubridate::year(Date)), ncol = 2)+
  scale_fill_viridis_d(option="turbo")+
  scale_x_continuous(breaks = waiver(), n.breaks = 10)+
  scale_y_continuous(breaks = waiver(), n.breaks = 12)+
...
```

#### 4.2 Python: Seaborn

本节数据来自意大利博洛尼亚市的开放数据，包含该市的民宿列表。

```
df=pd.read_csv("datasets/comune_bologna/bologna-rilevazione-airbnb.csv",
               sep=";")
```

| | id | neigh. | price | number_of_reviews | last_review | reviews_per_month | avail. |
|---|---|---|---|---|---|---|---|
| 0 | 209692 | Navile | 32 | 22 | 2021-11-08 | 0.38 | 256 |
| 1 | 229114 | Navile | 80 | 49 | 2022-09-12 | 0.41 | 125 |
| 2 | 374610 | Santo Stefano | 48 | 100 | 2022-05-05 | 0.86 | 29 |
| 3 | 570880 | Porto-Saragozza | 150 | 67 | 2022-07-03 | 0.54 | 281 |
| 4 | 684271 | Navile | 120 | 4 | 2018-11-11 | 0.05 | 107 |
| ... | ... | ... | ... | ... | ... | ... | ... |

使用 Seaborn，可以通过 `histplot()` 函数生成直方图，该函数具有常用的两个属性 `binwidth` 和 `bins`，分别用于设置箱宽和箱数。我们首先以*评论数量*作为连续变量进行示例，并改变箱宽和箱数。

##### 4.2.1 单变量分析

箱宽设置为 20（图 4.10）。

```
g=sns.histplot(data=df, x="number_of_reviews", binwidth=20)

plt.xlabel("Number of Reviews")
plt.ylabel("Number of BnB (count)")
plt.title("binwidth=20")
plt.tight_layout()
```

![](img/f55a40b4f225930378277f4325652a27_97_0.png)

图 4.10 单变量分析直方图，箱宽等于 20。

要添加核密度估计，属性设置为 `kde=True`（图 4.11）。

```
g=sns.histplot(data=df, x="number_of_reviews",
               binwidth=40, fill=False, kde=True)
```

我们可以尝试使用第三个变量表示街区，并采用堆叠布局（属性 `multiple='stack'`）；同时，我们排除了价格最高的民宿以限制价格范围。不幸的是，图 4.12 所示的结果并不清晰，因为评论数量多的民宿对应的柱条几乎不可见。我们将在本章后面改进它。

```
pal=sns.color_palette("cubehelix")

g=sns.histplot(data=df[df.price<750],
               x="number_of_reviews", hue='neighbourhood',
               bins=20, multiple="stack", palette=pal)

plt.xlabel("Number of Reviews")
plt.ylabel("Number of BnB (count)")
plt.title("bins=20")
plt.tight_layout()
```

![](img/f55a40b4f225930378277f4325652a27_98_0.png)

图 4.11 单变量分析直方图与核密度图，箱宽等于 40。

##### 4.2.2 双变量分析

我们现在使用 `histplot()` 函数，通过两个变量进行双变量分析。我们选择*评论数量*和*价格*。属性 `discrete` 如果设置为 *True*，会将对应轴的 `binwidth` 设置为 1，意味着每个箱对应一个单一值，这在变量是分类变量时很有用。在我们的第一个示例中，变量是连续值，因此我们设置 `discrete=(False, False)`。属性 `cbar` 控制*颜色条*的显示，而 `cbar_kws` 代表一种实际上过于复杂的方法，用于减小字体大小（图 4.13）。

```
g=sns.histplot(data=df[df.price<750],
               x="number_of_reviews", y='price',
               bins=50, discrete=(False, False),
               cbar=True, cbar_kws=dict(shrink=.75))

plt.xlabel("Number of Reviews")
plt.ylabel("Price")
plt.title("bins=50")
```

## 4 直方图与核密度图

![](img/f55a40b4f225930378277f4325652a27_99_0.png)

图 4.12 带堆叠柱条的单变量分析直方图。

为了尝试使用分类变量，我们可以将街区用于 y 轴，在这种情况下，我们设置 `discrete=(False, True)`。图 4.14 显示了结果。

```
g=sns.histplot(data=df[df.price<750],
               x="number_of_reviews", y='neighbourhood',
               bins=30, discrete=(False, True),
               cbar=True, cbar_kws=dict(shrink=.75))
```

如前所述，`displot()` 函数可用于单变量和双变量分布的分面可视化，其主要图形类型是直方图（`kind="hist"`）和核密度估计（`kind='kde'`）。让我们考虑使用街区作为分面变量的直方图情况（图 4.15）。

```
pal=sns.color_palette("crest")

g=sns.displot(data=df[df.price<750],
              x="number_of_reviews",
              y='price', height=2.3,
              kind='hist', col='neighbourhood',
              hue='neighbourhood', col_wrap=3,
              bins=10, discrete=(False, False), palette=pal,
              cbar=True, cbar_kws=dict(shrink=.75),
              legend=False)

g.set_xlabels("Number of Reviews ")
g.set_ylabel("Price")
g.set_titles("Q. {col_name}")
```

![](img/f55a40b4f225930378277f4325652a27_100_0.png)

图 4.13 双变量分析与连续变量的直方图。

##### 4.2.3 对数刻度

为了在刻度跨越多个数量级时使可视化更清晰，经典方法是使用*对数刻度*。我们可以将其应用于第一个示例的 y 轴（民宿数量），该值始终大于零，因此避免了 `log(0)` 的问题（对应于负无穷大）（图 4.16）。

```
g=sns.histplot(data=df, x="number_of_reviews", bins=50)

plt.yscale('log')

plt.xlabel("Number of Reviews ")
plt.ylabel("Number of BnBs (count)")
plt.title("bins=50")
```

![](img/f55a40b4f225930378277f4325652a27_101_0.png)

![](img/f55a40b4f225930378277f4325652a27_102_0.png)

图 4.15 双变量分析与分面可视化的直方图。

## 4 直方图与核密度图

![](img/f55a40b4f225930378277f4325652a27_103_0.png)

图 4.16 对数刻度直方图。

结果是经典的对数图形，使分布的尾部更加可见；在这种情况下，强调了与评论数量多的民宿相关的柱条，这些柱条在线性刻度下几乎不可见。

我们可以尝试使用 `bins=100` 并将对数刻度应用于 x 轴（评论数量），以查看结果。问题在于，这次我们有许多对应于零值的数据点（即没有评论的民宿），这将对应于 $log(0)=-inf$，如果我们简单地在 `histplot()` 函数中设置 `log_scale=True`，将不可避免地导致可视化错误。这是对数刻度的一个常见问题，在 `matplotlib` 中有一个巧妙的解决方案，称为*对称对数*或简称 *symlog*。symlog 将对数刻度在零附近的一个微小范围内转换为线性刻度，从而避免了 $log(0)$ 的情况，并允许进行有意义的可视化。结果（见图 4.17）显示了大量没有评论的民宿的存在，并且也允许可视化分布的尾部。

```
python
g=sns.histplot(df, x="number_of_reviews",
               binwidth=2, fill=False)
plt.xscale('symlog')
```

## 5 发散条形图与棒棒糖图

本章介绍两种特殊的图表类型，*发散条形图*和*棒棒糖图*。其中，棒棒糖图在ggplot中有高效的实现，但在Seaborn中则没有，这迫使我们深入研究*matplotlib*的复杂性，因为它缺乏专门的支持。当然，未来版本的Seaborn（本书使用的是v. 12.2）可能会提供棒棒糖图的原生实现。

### 数据集

*OECD-FAO Agricultural Outlook 2021-2030 by country*，经济合作与发展组织（OECD）（https://stats.oecd.org/index.aspx?queryid=107144）。
*许可使用*：除非上述另有附加限制。您可以出于任何目的，甚至商业用途，从数据中提取、下载、复制、改编、打印、分发、共享和嵌入数据。您必须通过使用与相关数据关联的引用，或者在没有特定引用的情况下，使用以下格式引用来源信息来给予OECD适当的署名：OECD（年份），（数据集名称），（数据来源）DOI或URL（访问于（日期））。当共享或许可使用基于该数据创建的作品时，您同意在您授予的任何子许可中包含相同的署名要求，并要求任何进一步的子许可者也这样做。
(https://www.oecd.org/termsandconditions/)

#### 5.1 R: ggplot

##### 5.1.1 发散条形图

遇到同时包含正负数据的情况并不少见。当它们与一个连续变量相关联时，这种情况与只有正数据或只有负数据的情况并无不同；ggplot只是绘制笛卡尔平面来显示带有负值和正值的刻度，并且对于图形函数（例如，用于散点图）来说，没有任何变化。对于分类变量，当需要制作条形图时，情况则不完全相同，与传统的全负值或全正值情况相比，这种情况需要一些额外的注意。因此，它通常被冠以*发散*条形图的特定形容词，因为结果将显示相对于轴*x*或*y*（取决于条形图是垂直还是水平可视化）的负值和正值的条形朝向相反方向。典型的例子与某个数量在一段时间内的变化有关，该数量可能增加也可能减少，例如国家的国内生产总值（GDP）、商品产量、购买量和人口。

对于我们的示例，我们考虑来自OECD的一个新数据集，其中包含一个时间序列表示*一组国家的农产品产量*。我们感兴趣的信息是国家名称、生产年份和某种商品的数量。由于对可视化正负值都感兴趣，我们可以通过一个简单的程序推导出*年度差异*。在分析中，我们选择一种特定的产品*小麦*，并计算年度差异为连续两年数值之差。

```r
oecd %>%
    filter((Variable=='Production') & (Commodity=="Wheat")) %>%
    select(LOCATION, Country, TIME, Time, Value) -> df
```

有几种实用的方法可以计算数据框列中连续元素之间的差异，例如，使用一个*for循环*，对于每个国家，从第二年开始计算`df$Value[i] - df$Value[i-1]`。从数据中我们知道每个国家有41年，因此很容易从一个国家切换到另一个国家。

```r
df$DIFF=0
num_country= length(unique(oecd$Country))
num_year= length(unique(oecd$TIME))

k=0
for (j in 1:num_country) {
    for (i in 2:num_year) {
        df$DIFF[i+k]=df$Value[i+k] - df$Value[i-1+k]
    }
    k=k+41
}
```

| LOCATION | Country | TIME | Time | Value | DIFF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <chr> | <chr> | <dbl> | <dbl> | <dbl> | <dbl> |
| 1 AFR | AFRICA | 1990 | 1990 | 13084. | 0 |
| 2 AFR | AFRICA | 1991 | 1991 | 16987. | 3903. |
| 3 AFR | AFRICA | 1992 | 1992 | 11946. | -5042. |
| 4 AFR | AFRICA | 1993 | 1993 | 12954. | 1008. |
| 5 AFR | AFRICA | 1994 | 1994 | 15500. | 2547. |
| 6 AFR | AFRICA | 1995 | 1995 | 13279. | -2221. |
| ... | | | | | |

然而，存在一个更简单的解决方案，它利用R函数`lag()`，该函数复制一列的元素并将其向下移动一行；然后可以将结果用于一个新列（即以下代码片段中的`LAG`列）。

```r
df %>% group_by(LOCATION) %>%
    mutate(LAG = lag(Value))
```

# Groups: LOCATION [47]

| LOCATION | Country | TIME | Time | Value | LAG |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <chr> | <chr> | <dbl> | <dbl> | <dbl> | <dbl> |
| 1 AFR | AFRICA | 1990 | 1990 | 13084. | NA |
| 2 AFR | AFRICA | 1991 | 1991 | 16987. | 13084. |
| 3 AFR | AFRICA | 1992 | 1992 | 11946. | 16987. |
| 4 AFR | AFRICA | 1993 | 1993 | 12954. | 11946. |
| 5 AFR | AFRICA | 1994 | 1994 | 15500. | 12954. |
| 6 AFR | AFRICA | 1995 | 1995 | 13279. | 15500. |
| 7 AFR | AFRICA | 1996 | 1996 | 22135. | 13279. |
| 8 AFR | AFRICA | 1997 | 1997 | 14837. | 22135. |
| 9 AFR | AFRICA | 1998 | 1998 | 18437. | 14837. |
| 10 AFR | AFRICA | 1999 | 1999 | 15481. | 18437. |
| ... | | | | | |

有了新列`LAG`，我们就可以轻松计算年度差异，只需将`LAG`列的值从`Value`列的值中减去，并将结果放入另一个新列（即`DIFF`）。

```r
df %>% group_by(LOCATION) %>%
    mutate(LAG = lag(Value)) %>%
    mutate(DIFF= Value - LAG) -> df2
```

```r
df2$LAG=NULL
```

| LOCATION | Country | TIME | Time | Value | DIFF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <chr> | <chr> | <dbl> | <dbl> | <dbl> | <dbl> |
| 1 AFR | AFRICA | 1990 | 1990 | 13084. | NA |
| 2 AFR | AFRICA | 1991 | 1991 | 16987. | 3903. |
| 3 AFR | AFRICA | 1992 | 1992 | 11946. | -5042. |
| 4 AFR | AFRICA | 1993 | 1993 | 12954. | 1008. |
| 5 AFR | AFRICA | 1994 | 1994 | 15500. | 2547. |
| 6 AFR | AFRICA | 1995 | 1995 | 13279. | -2221. |
| ... | | | | | |

我们只需要记住，在这个特定示例中，时间序列的第一年1990年的所有行都应该被省略，因为对于第一行，没有差异值，1990年之后的所有行都具有无意义的值，因为它们是相对于前一个国家的最后一年计算的。

```r
df2=filter(df2, TIME!=1990)
```

我们已经准备好可视化*发散条形图*了。对于发散条形图，一个通常很好的风格选择是使用*发散调色板*，即从某个值（例如，刻度的中心）开始，并对高于或低于该值的值使用*两种不同的颜色渐变*的调色板。例如，一种渐变使用蓝色刻度，另一种使用红色刻度，或任何其他可能的变体。使用ggplot，我们可以使用函数`scale_fill_gradient2()`设置自定义的发散调色板，该函数接受三个属性：`mid`用于中间颜色，`low`和`high`用于两种发散渐变的颜色。在示例中，我们选择阿根廷的数据（图5.1）。

```r
df2 %>% filter(LOCATION=="ARG") %>%
  ggplot(aes(x= as.factor(TIME), y=DIFF)) +
  geom_bar(aes(fill = DIFF), stat="identity", show.legend = FALSE) +
  scale_fill_gradient2(low = "darkred",
                       mid = "lightgray",
                       high = "darkblue")+
  labs(
    y= "Wheat production (yearly variations, tons)",
    x="",
    title="Argentina: OECD-FAO Agricultural Outlook 2021-2030"
  )+
  coord_flip()+
  theme_light()+
  theme(axis.text.x = element_text(size = 8),
        axis.text.y = element_text(size = 6))
```

在这种情况下，根据值对条形进行排序可能不是最合适的解决方案，因为保持年份顺序是最有用的信息。我们可以考虑一个变体，其中考虑所有国家和一个特定年份（即2000年）来对条形进行排序会更有用。我们还通过函数`geom_text()`在每个条形的顶部添加实际值的指示。图5.2显示了结果。

## 阿根廷：OECD-FAO农业展望2021–2030

![](img/f55a40b4f225930378277f4325652a27_112_0.png)

图5.1 发散条形图，阿根廷小麦年产量变化。

## 5 发散条形图与棒棒糖图

```r
df2 %>% filter(TIME==2000) %>%
  ggplot(aes(x= reorder(Country, DIFF), y=DIFF)) +
  geom_bar(aes(fill = DIFF), stat="identity", show.legend = FALSE) +
  scale_fill_gradient2(low = "red",
                       mid = "lightgray",
                       high = "blue")+
  geom_text(aes(label = round(DIFF, 1),
                hjust = ifelse(DIFF < 0, 1.5, -1),
                vjust = 0.5),
            size = 1.5) +
  labs(
    y= "小麦产量（2000年变化量，吨）",
    x="",
    title="世界：OECD-FAO农业展望，2000年"
  )+
  coord_flip()+
  theme_light()+
  theme(axis.text.x = element_text(size = 8),
        axis.text.y = element_text(size = 6))
```

发散条形图，若经过精心设计以呈现高质量外观，可以特别有效且具有美感。

##### 5.1.2 棒棒糖图

棒棒糖图是分类散点图的一种巧妙变体，它通过用点和线段替代条形来模拟条形图（因此得名“棒棒糖”）。它通过组合散点图（`geom_point()`）来可视化数值，以及线段（`geom_segment()`）来创建。与之前的发散条形图类似，若经过精心设计，它也可以既有效又美观。我们考虑两种具有不同图形元素和选项的布局，在第二种布局中还将使用美学尺寸。以下代码片段展示了棒棒糖图的创建，图5.3展示了结果。

```r
df2 %>% filter(LOCATION=="ARG")  %>%
  ggplot(aes(x= as.factor(TIME), y=DIFF)) +
  geom_point(aes(color=DIFF), size=4, show.legend=FALSE) +
  geom_segment(aes(x=as.factor(TIME), xend=as.factor(TIME),
                   y=0, yend=DIFF, color = DIFF),
               show.legend = FALSE)+
  scale_color_gradient2(low = "darkred",
                        mid = "lightgray",
                        high = "darkblue")+
  labs(
    y= "小麦产量（年变化量，吨）",
    x="",
    title="阿根廷：OECD-FAO农业展望2021-2030"
  )+
  theme_light()+
  theme(axis.text.x = element_text(size = 5),
        axis.text.y = element_text(size=8))+
  theme(axis.text.x = element_text(angle=30, hjust=1))
```

## 世界：OECD-FAO农业展望，2000年

![](img/f55a40b4f225930378277f4325652a27_114_0.png)

图5.2 带有序条形和注释的发散条形图，2000年相对于1999年的小麦年产量变化。

## 图5.3 棒棒糖图，阿根廷小麦年产量变化。

### 小麦产量（年差异，吨）

![](img/f55a40b4f225930378277f4325652a27_115_0.png)

阿根廷：OECD-FAO农业展望2021-2030

在下一个示例中，我们重现之前看到的第二个发散条形图，这次使用棒棒糖图代替条形图（图5.4）。

```r
df2 %>% filter(TIME==2000) %>%
    ggplot(aes(x= reorder(Country, DIFF), y=DIFF)) +
    geom_point(aes(size=abs(DIFF), color=DIFF, show.legend=FALSE)) +
    geom_segment(aes(x=Country, xend=Country, y=0, yend=DIFF-1,
                     color=DIFF),
                 linewidth=0.4, show.legend = FALSE)+
    scale_color_gradient2(low = "red",
                          mid = "lightgray",
                          high = "blue")+
    geom_text(aes(label = round(DIFF, 1),
                  hjust = ifelse(DIFF < 0, 1.5, -1),
                  vjust = 0.5),
              size = 1.5) +
    labs(
        y= "小麦产量（2000年变化量，吨）",
        x="",
        title="世界：OECD-FAO农业展望，2000年"
    )+
    coord_flip()+
    theme_minimal()+
    theme(axis.text.x = element_text(size=8),
          axis.text.y = element_text(size=6))
```

#### 5.2 Python：Seaborn

##### 5.2.1 发散条形图

我们使用Python和Seaborn复现之前用ggplot绘制的第一个发散条形图，从准备数据框所需的数据整理操作开始。

```python
oecd=pd.read_csv("../datasets/OECD/OECD-FAO_Agriculture_20212030.csv")

oecd1=oecd[(oecd.Variable=='Production')&(oecd.Commodity=="Wheat")][['LOCATION', 'Country', 'TIME', 'Value']]
```

| | LOCATION | Country | TIME | Value |
|---|---|---|---|---|
| 0 | AUS | Australia | 1990 | 15 066.1 |
| 1 | AUS | Australia | 1991 | 10 557.4 |
| 2 | AUS | Australia | 1992 | 14 738.7 |
| 3 | AUS | Australia | 1993 | 16 479.3 |
| 4 | AUS | Australia | 1994 | 8 961.3 |
| ... | ... | ... | ... | ... |

## 世界：OECD-FAO农业展望，2000年

![](img/f55a40b4f225930378277f4325652a27_117_0.png)

图5.4 按数值排序并带注释的棒棒糖图，2000年相对于1999年的小麦年产量变化。

小麦产量的年际差异计算如下：首先，使用Python函数`shift()`创建*LAG*列，该函数复制并移动指定行数的列值，这里只移动一行。然后，通过从*VALUE*列中减去*LAG*列即可简单得出差异，*DIFF*是新列。

```python
oecd1= oecd1.sort_values(by=['LOCATION', 'TIME'])

oecd1['LAG']=oecd1.groupby('LOCATION')[['Value']].shift(1)
```

| | LOCATION | Country | TIME | Value | LAG |
|---|---|---|---|---|---|
| 0 | AFR | Africa | 1990 | 13 084.2 | NaN |
| 1 | AFR | Africa | 1991 | 16 987.3 | 13 084.2 |
| 2 | AFR | Africa | 1992 | 11 945.7 | 16 987.3 |
| 3 | AFR | Africa | 1993 | 12 953.5 | 11 945.7 |
| 4 | AFR | Africa | 1994 | 15 500.2 | 12 953.5 |
| ... | ... | ... | ... | ... | ... |

```python
oecd1['DIFF']=oecd1.Value-oecd1.LAG
oecd1.drop('LAG', axis=1, inplace=True)
```

| | LOCATION | Country | TIME | Value | DIFF |
|---|---|---|---|---|---|
| 0 | AFR | Africa | 1990 | 13 084.2 | NaN |
| 1 | AFR | Africa | 1991 | 16 987.3 | 3 903.1 |
| 2 | AFR | Africa | 1992 | 11 945.7 | -5 041.6 |
| 3 | AFR | Africa | 1993 | 12 953.5 | 1 007.8 |
| 4 | AFR | Africa | 1994 | 15 500.2 | 2 546.7 |
| ... | ... | ... | ... | ... | ... |

通过这些简单的操作，所有国家的数据几乎准备就绪，我们只需记住，所有对应1990年的行都应被移除，因为其产量差异数据不一致。然后，我们可以选择要绘制数据的国家，这次是美国，并进行绘图。

```python
oecd1=oecd1[oecd1.TIME!=1990]

usa=oecd1[oecd1.Country=='United States']
```

## 94 | 5 发散条形图与棒棒糖图

要绘制发散条形图，我们首先使用标准的Seaborn函数`sns.barplot()`，在此示例中，x轴为年份（变量*TIME*），y轴为产量差异（变量*DIFF*），并添加了一些样式选项。然而，这不足以生成一个合理的发散条形图，因为颜色标尺不会像我们通常希望的那样，为正值和负值使用发散色。这里出现了棘手的部分，因为对于这个看似简单的特性，Seaborn没有提供支持，我们必须转向*matplotlib*，这迫使我们手动为每个条形着色。

逻辑如下：我们希望使用一个发散调色板，并基于每个条形的*高度*设置颜色渐变，这意味着条形越高，色调越深，并且正值和负值的颜色不同。这意味着，首先，由于条形是垂直方向的，我们必须收集所有条形的*高度*（`np.array([bar.get_height() for bar in ax.containers[0]])`）。然后，我们可以设置发散的matplotlib颜色标尺（`mpl.colors.TwoSlopeNorm()`），为此，我们必须加载整个*matplotlib*库（`import matplotlib as mpl`），而不仅仅是通常的*pyplot*模块。函数`TwoSlopeNorm()`是设置发散颜色标尺的参考，通过配置标尺的*中心*和两个边界，使用属性`vcenter`、`vmin`和`vmax`。之后，我们可以为颜色标尺设置调色板，示例中为*bwr*（蓝-白-红）（`plt.cm.bwr(divnorm(heights))`）。最后，应该使用*for*循环为每个条形单独着色，用对应其高度（正值或负值）的颜色填充。这确实是一个过于复杂的过程，而我们想要实现的结果其实相当普通。图5.5展示了结果。

```python
import matplotlib as mpl

sns.set_theme(style="white", font_scale=0.7)

ax = sns.barplot(usa, x='TIME', y='DIFF',
                 edgecolor='black', linewidth=0.5)

# 收集所有条形的高度并配置颜色标尺

heights = np.array([bar.get_height() for bar in ax.containers[0]])
divnorm = mpl.colors.TwoSlopeNorm(vmin=heights.min(),
                                   vcenter=0, vmax=heights.max())

# 为颜色标尺设置调色板（此处称为bwr）

div_colors = plt.cm.bwr(divnorm(heights))

# 使用for循环为每个条形单独着色
```

## 5 发散条形图与棒棒糖图

![](img/f55a40b4f225930378277f4325652a27_120_0.png)

图 5.5 发散条形图，美国小麦年产量变化，垂直条形方向。

```python
for bar, color in zip(ax.containers[0], div_colors):
    bar.set_facecolor(color)

# Style options

plt.xticks(rotation=90)
ax.set_ylabel("Wheat production (yearly variations, tons)")
ax.set_xlabel("")
plt.title("United States: OECD-FAO Agricultural Outlook 2021-2030")
plt.tight_layout()
```

然而，如果条形是水平的，年份在 y 轴上，图表可能更具可读性。这看起来很简单，只需交换属性 x 和 y，或使用函数 `sns.barplot()` 的 `direction` 属性即可。不幸的是，即使是这种简单的变体也隐藏着微妙之处。

有两个需要注意的点：首先，对于水平条形，我们收集的不再是条形的高度，而是它们的宽度，代码必须相应地更改（即，`bar.get_height()` 变为 `bar.get_width()`）；其次，如果我们将年份放在 y 轴上，变量 TIME 是数值型的，它不会被当作分类变量处理，因此图表会变得一团糟。我们必须将其转换为 *category* 数据类型或创建一个新的分类变量。在下面的示例中，创建了新列 *YEAR* 作为分类变量，年份作为值和类别。图 5.6 屾示了结果。

![](img/f55a40b4f225930378277f4325652a27_121_0.png)

图 5.6 发散条形图，美国小麦年产量变化，水平条形方向。

总之，为了生成一个其他数据科学图形库通常提供的普通条形图变体，需要做太多技巧性的工作，期待 Seaborn 未来能支持发散条形图。

```python
# New column YEAR as categorical with years values as categories
list= usa.TIME.tolist()
usa['YEAR']= pd.Categorical(list, categories=list, ordered=True)

sns.set_theme(style="white", font_scale=0.7)

ax = sns.barplot(data=usa, x='DIFF', y='TIME',
                 edgecolor='black', linewidth=0.5)

widths = np.array( [bar.get_width() for bar in ax.containers[0]])
divnorm = mpl.colors.TwoSlopeNorm(vmin=widths.min(), vcenter=0,
                                  vmax=widths.max())
div_colors = plt.cm.PiYG(divnorm(widths))

for bar, color in zip(ax.containers[0], div_colors):
    bar.set_facecolor(color)

ax.set_xlabel("Wheat production (yearly variations, tons)")
ax.set_ylabel("")
plt.title("United States: OECD-FAO Agricultural Outlook 2021-2030")
plt.tight_layout()
```

## 6 箱线图

*箱线图* 是一种重要的分类变量图形，其优点在于以紧凑直观的形式总结了多项统计数据。图 6.1 展示了箱线图的特征。重要的是要注意，箱体（即矩形区域）代表了所有数据点的 50%（*IQR* = *Q3* – *Q1*，其中 *IQR* 代表四分位距，*Q* 代表四分位数），或者等价地，是从第 25 百分位数到第 75 百分位数的数据点范围。对于箱体顶部和底部的两个线段（称为 *须*），没有唯一的定义，但它们本质上是等效的：由两个须定义的区间包含了大部分数据点（即至少 95%）。唯一未包含的数据点是 *异常值*，通常用单个点表示。

然而，术语 *异常值* 需要正确解读，因为如果被误导，它可能会在结果分析中导致严重错误。来自观测的数据点可能由于多种不同原因而远离中位数。这可能是因为某种错误（例如，错误的测量、数据输入错误或某些仪器故障），这证明将它们视为不一致的数据并予以省略是合理的，否则它们可能会错误地影响统计和整体解释。但也可能是因为极端事件，意味着异常罕见但却是所观测系统或现象固有的情况；换句话说，它们可能非常不寻常但并非错误。在这种情况下，将它们视为不一致并从分析中省略，可能是严重错误的来源。因此，分布的异常值最初只是落在分布尾部的数据点，仅此而已。它们是否可以安全地省略，或者是否应该像所有其他数据点一样被视为合法，这取决于对所观测现象的了解和仔细的解释。这是一个需要考虑的重要问题，因为产生远离中位数的数据点的现象并不罕见或必然怪异。

作为一种图形工具，箱线图可视化通常在 x 轴上有一个分类变量（当箱线图垂直绘制时），在 y 轴上有一个连续变量。此外，由于箱线图旨在呈现分布的统计数据，它要求样本具有统计显著性，因此为少量数据点制作箱线图可视化没有意义。基于这些前提，箱线图代表了一种特别有效的可视化，然而，它要求读者具备足够的统计知识来正确解读它们（至少在定性上），这意味着它们并不适合所有类型的受众。

![](img/f55a40b4f225930378277f4325652a27_125_0.png)

图 6.1 箱线图统计。

### 数据集

在本节中，我们使用数据集 *Report qualità aria 2021*（译：2021年空气质量报告），米兰市开放数据，之前已经介绍过。

#### 6.1 R: ggplot

对于箱线图，类似于我们处理条形图的方式，我们使用 *污染物* 作为分类变量，但这次，我们不是聚合计算总量，而是使用所有数据点来获取箱线图的统计数据。让我们尝试函数 `geom_boxplot()` 的最简单配置。图 6.2 显示了结果。

```r
df1 %>% ggplot(aes(x=pollutant, y=value)) +
  geom_boxplot(fill="grey80") +
  theme_light()
```

![](img/f55a40b4f225930378277f4325652a27_126_0.png)

图 6.2 箱线图，2021年米兰空气质量。

> **注意**
>
> *ggplot* 绘制的须没有末端的水平线段，这在大多数箱线图表示中是典型的。这只是一个风格选择；含义上没有任何变化。

从示例中，我们注意到污染物的不同分布和统计数据，但对于其中一些，箱线图由于数值尺度不同而显得收缩到无法解释的程度。我们在条形图的条形中也遇到了同样的问题。相对于中位数的不同变化以及异常值的存在也是可见的，对于某些污染物更为明显。基于这个初始示例，我们可以用之前见过的样式元素来丰富它，并添加 *月份* 作为第三个变量。图 6.3 显示了结果，不幸的是，它基本上难以理解，因为包含了太多元素。

```r
months=c("1"="January", "2"="February", "3"="March",
        "4"="April", "5"="May", "6"="June",
        "7"="July", "8"="August", "9"="September",
        "10"="October", "11"="November", "12"="December")

df1 %>% mutate(month=as.factor(month(date))) %>%
  ggplot(aes(x=month, y=value)) +
  geom_boxplot(aes(fill=pollutant)) +
  scale_fill_viridis_d(option='plasma')+
  scale_x_discrete(labels=months) +
labs( x="", y="Value", fill="Pollutant" ) +
theme_light() +
theme(axis.text.x = element_text(angle = 30, hjust = 1))
```

![](img/f55a40b4f225930378277f4325652a27_127_0.png)

图 6.3 三个变量的箱线图，结果混乱。

为了改进前面的图表，我们可以尝试使用分面，旨在提高信息的可读性。图 6.4 显示了结果，仍然不尽如人意。

```r
months=c("1"="January", "2"="February", "3"="March",
        "4"="April", "5"="May", "6"="June",
        "7"="July", "8"="August", "9"="September",
        "10"="October", "11"="November", "12"="December")

df1 %>% mutate(month=as.factor(month(date))) %>%
  ggplot(aes(x=month, y=value)) +
  geom_boxplot(aes(fill=pollutant)) +
  facet_wrap(vars(pollutant), ncol=4) +
  scale_fill_viridis_d(option='plasma') +
  scale_x_discrete(labels=months)+
  labs( x="", y="Quantity", fill="Pollutant") +
  theme_light() +
  theme(axis.text.x = element_text(angle = 90, hjust = 1))
```

与之前的可视化相比，这个有所改进，但不同尺度的问题仍然存在，而且三个分面几乎无法阅读。正如我们

## 6 箱线图

![](img/f55a40b4f225930378277f4325652a27_128_0.png)

图 6.4 包含三个变量的箱线图，分面可视化不平衡。

![](img/f55a40b4f225930378277f4325652a27_129_0.png)

正如我们在条形图中看到的，一种可能性是让分面在 y 轴上独立缩放，但尽管这在技术上可行，正如我们之前评论过的，它也可能成为观察者误解的来源。另一个选择是修改它以获得更平衡的分面，对于这个例子，我们可以使用月份作为分面而不是污染物。图 6.5 显示了结果，现在可读性好且平衡。

```r
months=c("1"="January", "2"="February", "3"="March",
        "4"="April", "5"="May", "6"="June",
        "7"="July", "8"="August", "9"="September",
        "10"="October", "11"="November", "12"="December")

df1 %>% mutate(month=as.factor(month(data))) %>%
  ggplot(aes(x=pollutant, y=value))+
  geom_boxplot(aes(fill=as.factor(month(date))), )+
  facet_wrap(~month, ncol=4, labeller = labeller(month=months))+
  scale_fill_viridis_d(option='plasma', labels=months)+
  labs(
    x="Pollutant",
    y="Quantity",
    fill="Month"
  )+
  theme_hc()+
  theme(axis.text.x = element_text(angle = 90, hjust = 1))+
  theme(legend.position = "none")
```

## 6.2 Python: Seaborn

为 ggplot 展示的相同示例用 Seaborn 复制，差异很小，这使得创建箱线图特别容易。为了正确排序*月份名称*，这次我们使用了基于外部列表的排序技术，我们在之前的 R 章节中已经见过。Python 中的逻辑是相同的，只是技术细节会改变。我们首先使用方法 `dt.month_name()` 获取月份名称，为了给示例添加一个新特性，我们选择与默认设置（即英语）不同语言的名称。在这种情况下，我们使用法语月份名称，因此我们使用属性 `locale='fr_FR'`，并将它们放入新列 `Month` 中。然后，我们使用函数 `pd.Categorical()` 将包含法语月份名称的列 `Month` 转换为分类类型，其中类别（属性 `categories`）对应于保存在变量（`month_list`）中的有序月份名称列表；最后，通过属性 `ordered=True`，我们指定应尊重列表的顺序。这样，列 `Month` 的值将根据有序列表 `month_list` 进行排序。

> **注意**

应该注意一个微小但相关的细节。罗曼语族语言（例如西班牙语、法语、意大利语和葡萄牙语）的月份名称正确拼写时使用小写名称，而不是像英语那样首字母大写（例如，在法语中一月是 *janvier*，而不是 *Janvier*）。然而，Python 的 `datetime` 函数 `dt.month_name()` 以及 R 的 `lubridate` 函数 `month(labels=TRUE, abbr=FALSE)` 只定义了大写的月份名称。这对于罗曼语族语言来说是不正确的，但在代码中是必需的，否则月份名称将无法被识别。这就是以下代码中法语月份名称大写的原因。

```python
month_list=['Janvier','Février','Mars','Avril','Mai',
           'Juin','Juillet','Août','Septembre','Octobre',
           'Novembre','Décembre']

df["Month"]=df['date'].dt.month_name(locale='fr_FR')
df.Month=pd.Categorical(
    df.Month,
    categories = month_list,
    ordered = True)
```

我们现在可以通过 Seaborn 函数 `sns.boxplot()` 创建我们的第一个箱线图。我们使用三个变量（图 6.6）。

![](img/f55a40b4f225930378277f4325652a27_131_0.png)

图 6.6 包含三个变量的箱线图，结果很混乱。

```python
g=sns.boxplot(data=df_py, x="Month", y="value",
              hue='pollutant', palette='cubehelix',
              linewidth=0.5)

plt.xticks(rotation=30)
plt.xlabel("Month (French)")
plt.ylabel("Value")
plt.legend(title="Pollutant")
sns.move_legend(g, "upper left", bbox_to_anchor=(1, 1))
```

类似于 R 的情况，即使现在可视化也不清晰，太多图形元素堆砌在一起且不易识别。分面会更好，将月份分成分面可能是一个好选择，正如我们之前所做的那样（图 6.7）。

```python
sns.set_theme(style="whitegrid", font_scale=0.8)

g=sns.catplot(data=df_py, x="pollutant", y="value",
              kind="box", height=2, col="Month",
              col_wrap=4, palette='cubehelix',
              linewidth=0.3)

g.set_xticklabels(rotation=90)
g_set_axis_labels("Pollutant","Value")
...
```

![](img/f55a40b4f225930378277f4325652a27_132_0.png)

图 6.7 包含三个变量的箱线图，分面可视化。

## 7 小提琴图

*小提琴图*是箱线图的一种变体，最初引入是为了补充数据点实际分布的缺失信息。小提琴图不是固定的矩形箱线图形状，而是根据连续变量每个值的数据点密度调整其形状，在数据点更丰富的地方形状更宽，在数据点稀疏的地方形状更窄。这通常会产生一个模糊地让人联想到小提琴的形状，因此得名。小提琴图相对于箱线图的缺点是在表示分布分位数的描述性统计方面不够精确。

然而，小提琴图的另一个方面逐渐成为这种图形类型最有趣的特征：它适合通过与其他类型的图形结合，变形为新的、巧妙的图形表示。有时会惊讶地发现利用小提琴图的富有想象力的图形组合，主要是因为它优雅而优美的形状。这是区分它与箱线图的最相关特征，箱线图严谨而严肃，可能会让不太了解其统计意义的读者望而生畏，而小提琴图及其众多变体则令人愉悦且直观，外观漂亮且引人好奇，尽管不如箱线图精确。总之，小提琴图不仅仅是箱线图的一个更优雅但不太精确的变体。这两种图形实际上应被视为适合不同的受众和不同的视觉传播风格。

### 数据集

*OECD 技能调查* (https://pisadataexplorer.oecd.org/ide/idepisa/report.aspx)，OECD 2022（经济合作与发展组织），Pisa 数据浏览器 (https://www.oecd.org/pisa/data/)。产生的报告涉及 OECD 国家 15 岁学生的数学、阅读和科学技能。数值是 2006、2009、2012、2015、2018 和 2022 年男性和女性学生的平均结果。

> 版权：您可以出于任何目的，甚至商业用途，提取、下载、复制、改编、打印、分发、共享和嵌入数据。您必须通过使用与相关数据关联的引用来给予 OECD 适当的署名 [...]。

(https://www.oecd.org/termsandconditions/)。

柏林自行车盗窃案（德语：Fahrraddiebstahl in Berlin）来自德国柏林市政府，柏林开放数据 (https://daten.berlin.de/datensaetze/fahrraddiebstahl-berlin)。它提供了德国警方收集的关于自行车盗窃的数据。

> 版权：通用标准 署名 3.0 德国 (CC BY 3.0 DE) (https://creativecommons.org/licenses/by/3.0/de/)

#### 7.1 R: ggplot

让我们从一个简单的例子开始并详细阐述。我们首先使用 OECD 技能调查的 Pisa 测试，数值指的是平均结果，学生按性别分为男性和女性。数据集是 Microsoft Excel 格式，因此需要 readxl 包来读取，并且相对于原始数据集进行了轻微修改（即，年份值已复制到所有单元格，标题已简化，并添加了一个新列 Test，其中 MAT 代表数学，READ 代表阅读，SCI 代表科学技能）。

我们首先考虑数学技能。需要一些简单的数据整理操作。

```r
library(readxl)

Mat=read_excel("datasets/Eurostat/
              IDEExcelExport-Mar122024-0516PM.xlsx",
              sheet = 'Report 1', range='B12:F227', trim_ws=TRUE)
Mat$Female = round(Mat$Female, 0)
Mat$Male = round(Mat$Male, 0)

MatL= pivot_longer(Mat, cols = c(Female, Male),
                   names_to = 'Sex', values_to = 'Avg')
```

在这些小提琴图的初始示例中——坦率地说，使用这个数据集看起来不太像小提琴——我们将不同国家的结果汇总为总结果。在后续章节中，我们将再次使用这个数据集，但使用未汇总的数据。首先，我们查看不同年份男性和女性学生两个子群体的学生分布（图 7.1）。

## 7 小提琴图

![](img/f55a40b4f225930378277f4325652a27_136_0.png)

图 7.1 小提琴图，OECD/Pisa 测试，男女生，数学技能。

```r
library(ggthemes)

ggplot(MatL, aes(x=as.factor(Year) , y=Avg))+
  geom_violin(aes(fill=Sex)) +
  scale_fill_tableau(palette= "Color Blind") +
  labs(
    x="Year", y="Average", fill="Gender",
    title= 'OECD/Pisa test: Mathematics Skills'
  )+
  theme_hc()+
  theme(legend.position = "bottom")+
  theme(axis.text = element_text(size = 16),
        axis.title = element_text(size = 16))
```

该可视化提供了关于数据点分布的直观信息。小提琴图的形状对应于*每个值水平上的点密度*。这正是其形状的绘制方式，可以通过将小提琴图与由函数 `geom_density()` 生成的*密度图*进行比较来观察。如下方图 7.2 的示例所示，小提琴图实际上是一个密度图与其镜像的合并。

我们可以通过将测试结果（列 *Avg*）设置在 x 轴上，并为性别（列 *Sex*）填充不同颜色的区域来生成密度图。y 轴将自动与数据点密度相关联。为了更好的可读性，我们根据年份配置了分面。最后，为了获得与典型小提琴图相似的方向，我们翻转了坐标轴（`coord_flip()`）。

![](img/f55a40b4f225930378277f4325652a27_137_0.png)

图 7.2 密度图，OECD/Pisa 测试，男女生，数学技能。

```r
ggplot(MatL, aes(x=Avg, fill=Sex))+
    geom_density(alpha=0.4)+
    coord_flip()+
    facet_wrap(~ as.factor(Year))+
    scale_fill_tableau(palette= "Color Blind") +
    labs(
        x="Average", fill="Gender",
        title= 'OECD/Pisa test: Mathematics Skills'
    )+
    theme_hc()+
    theme(axis.text = element_text(size = 16),
          axis.title = element_text(size = 16))+
    theme(plot.margin = unit(c(0.5,0.5,0.5,0.5),"cm"),
          legend.position = 'bottom',
          axis.text.x = element_text(angle=45))
```

小提琴图和密度图的缩放方式不同，但对比它们提供的信息，我们可以立即认出它们是相同的。

小提琴图的第二个重要部分，除了关于数据点密度的信息外，还源于它是箱线图的一个变体。小提琴图中尾部的长度对应于箱线图中最远异常值的距离。通过比较图 7.3 的箱线图与之前图 7.1 的小提琴图，可以很容易地验证这一点。在以下代码中，所有与之前图 7.1 示例相同的指令都已省略。

![](img/f55a40b4f225930378277f4325652a27_138_0.png)

图 7.3 箱线图，OECD/Pisa 测试，男女生，数学技能。

```r
ggplot(MatL, aes(x=as.factor(Year) , y=Avg)) +
  geom_boxplot(aes(fill=Sex)) +
  scale_fill_tableau(...)
```

这些是理解如何使用小提琴图的基础。但是，如前所述，小提琴图在与其他图形类型结合以产生巧妙表示时特别有效。让我们看看前两种组合。

##### 7.1.1 小提琴图与散点图

将小提琴图与散点图通过相互叠加来组合是很常见的。这样，小提琴图传达的不仅仅是数据点的密度，数据点也被明确地显示出来。显然，这种可视化更适合小样本，此时可视化数据点能传达信息且在图形上呈现良好。对于大样本，密度就是我们所需要的。

从技术上讲，需要进行一些调整来生成这种组合图形，主要是因为我们需要的是两个图形的正确叠加。特别是，当呈现点组时（例如，使用美学属性 *color* 或 *fill*），用于散点图的函数 `geom_point()` 具有 `group` 属性，该属性指示 ggplot 绘制点时遵循小提琴图中定义的相同组，以及属性 `position=position_dodge(width=...)` 来告知我们希望属于不同组的点以错开而非重叠的方式呈现。属性 `width` 控制水平对齐。一个好的值应该通过一些测试来经验性地找到（图 7.4）。

![](img/f55a40b4f225930378277f4325652a27_139_0.png)

**图 7.4** 小提琴图与散点图组合并正确叠加和错开。

```r
ggplot(MatL, aes(x=as.factor(Year), y=Avg, fill=Sex)) +
  geom_violin() +
  geom_point(aes(group=Sex), position=position_dodge
             (width=0.9), alpha=0.5, size=0.5) +
  scale_fill_tableau(...)
```

小提琴图与散点图的组合可视化增加了信息，但如图 7.4 清楚显示的，它仍然存在一个反复出现的问题：*大多数散点图标记重叠*，这严重降低了通过显示数据点所传达的信息。这是散点图的一个普遍问题，我们将在未来的章节中讨论。目前，我们介绍小提琴图的第二个常见变体。

##### 7.1.2 小提琴图与箱线图

由于箱线图在传达统计信息方面更严谨，而小提琴图显示数据点密度且外观更直观，为什么不将两者结合呢？这就是经常发生的情况，旨在结合两种图形类型的优势。

与之前一样，属性 `position=position_dodge()` 是实现两个图形正确叠加和错开的关键。额外的属性 `alpha`、`size` 和 `width`，如果仔细调整，可以提高图形的美学质量（图 7.5）。

![](img/f55a40b4f225930378277f4325652a27_140_0.png)

图 7.5 小提琴图与箱线图组合并正确叠加和错开。

```r
ggplot(MatL, aes(x=as.factor(Year), y=Avg, fill=Sex))+
    geom_violin()+
    geom_boxplot(position=position_dodge(width=0.9),
                 alpha=0.4, size=0.3, width= 0.2)+
    scale_fill_tableau(...)
```

最后，我们也可以读取阅读和科学技能的 Pisa 测试结果，将三个数据框的行绑定在一起，重复转换为长格式，并通过变量 `Test` 绘制分面。有两个细节需要注意：第一个是对于箱线图，代表异常值的点是多余的，因为小提琴图的尾部传达了相同的信息。这些可以通过属性 `outlier.shape=NA` 省略；第二个是我们这里使用函数 `facet_grid()` 而不是 `facet_wrap()` 进行分面可视化；这纯粹是为了美学目的，因为 `facet_grid()` 是为通过两个变量值的组合创建分面而设计的，但我们只有一个变量，然而，使用我们的单个变量作为行，我们可以让分面标题位于每个分面旁边而不是顶部。

```r
Rd=read_excel("datasets/Eurostat/IDEEExcelExport-Mar122024-0516PM.xlsx",
              sheet = 'Report 2', range = 'B12:F227', trim_ws = TRUE)
Rd$Female = round(Rd$Female, 0)
Rd$Male = round(Rd$Male, 0)

Sci=read_excel("datasets/Eurostat/IDEExcelExport-Mar122024-0516PM.xlsx",
            sheet = 'Report 3', range = 'B12:F227', trim_ws = TRUE)
Sci$Female = round(Sci$Female, 0)
Sci$Male = round(Sci$Male, 0)
```

这里是转换为长格式。

```r
bind_rows(Mat, Rd, Sci) %>%
    pivot_longer(cols= c(Female, Male),
                 names_to= 'Sex', values_to= 'Avg') -> pisaMRS
```

最终的图形可以生成（图 7.6）。我们本可以添加散点图，但我们将在后面讨论如何处理重叠的散点图标记时再展示这种情况。

```r
ggplot(pisaMRS, aes(x=as.factor(Year), y=Avg, fill=Sex))+
    geom_violin(alpha=0.7)+
    geom_boxplot(position=position_dodge(width=0.9),
                 alpha=0.9, size=0.3, width= 0.2, outlier.shape = NA)+
    facet_grid(rows = vars(Test))+
    scale_fill_tableau(palette= "Superfishel Stone") +
    labs(
        x="Year", y="Average", fill="Gender",
        title= 'OECD/Pisa test: Mathematics, Reading, and Scientific Skills'
    )+
    theme_hc()+
    theme(axis.text = element_text(size = 14),
          axis.title = element_text(size = 14))+
    theme(legend.position = "bottom")
```

![](img/f55a40b4f225930378277f4325652a27_141_0.png)

图 7.6 OECD/Pisa 测试，男女生，数学、阅读和科学技能。

图7.6的结果确实引人注目，有趣的是，当我把它展示给一位对小提琴图和箱线图一无所知的人时，她的第一反应是：“哇！这些像小幽灵一样的旋转轮子真可爱！”但尽管如此，她随后准确地理解了这个紧凑可视化所传达的关于年轻男性和女性学生技能及其多年变化的信息。然而，重要的是要记住，小提琴图及其多种组合不仅仅是*可爱的小幽灵旋转轮子*，而是以非常紧凑的形式浓缩了统计信息，尤其是当与箱线图结合时。

## 7.2 Python：Seaborn

在Python中，我们使用了德国柏林自行车盗窃的数据。

```python
bikes = pd.read_excel("datasets/Berlin_open_data/Fahrraddiebstahl_12_2022_EN.xlsx")
```

该数据集需要进行一些数据整理操作才能用于可视化，特别是通过在线工具从德语翻译成英语时，需要特别注意避免日期格式错误，这些错误可能在后续难以发现。在*在线补充材料*中，介绍了所有数据整理操作、逻辑以及需要注意的棘手细节，这里我们使用经过该准备过程得到的数据框*bikes*。

通过检查日期范围，我们发现日期从2021年1月1日到2022年12月9日，因此我们应该意识到12月的数据是不完整的时间序列。

Seaborn函数`sns.violinplot()`原生地将箱线图添加到小提琴图的可视化中（见图7.7）。

```python
sns.violinplot(x=bikes["START_DATE"].dt.year,
               y="DAMAGES", data=bikes,
               palette="Spectral")
plt.xlabel("")
plt.ylabel("Bike Value")
plt.title("Berlin: bicycle thefts ")
plt.tight_layout()
```

从图7.7中，我们看到大多数被盗自行车的价值在几十到几百欧元之间，只有少数特别昂贵（几千欧元）。让我们尝试一些变化。

我们指定*月份*作为x轴的变量。结果自动在y轴上显示了每个月份值的观测数量。图7.8显示了自行车盗窃的季节性变化，图中看似有波浪的奇特形状只是Seaborn函数的特殊渲染方式，并不代表数据，在这种情况下数据是基于分类变量（即*月份*）的。这是使用Seaborn小提琴图的一种简单方法，有时可能很有用。

![图7.7 小提琴图，柏林自行车盗窃及自行车价值。](img/f55a40b4f225930378277f4325652a27_143_0.png)

![图7.8 小提琴图，2021年和2022年各月柏林自行车盗窃情况。](img/f55a40b4f225930378277f4325652a27_143_1.png)

![图7.9 条形图，2021年和2022年各月柏林自行车盗窃情况。](img/f55a40b4f225930378277f4325652a27_144_0.png)

```python
sns.violinplot(data=bikes,
               x=bikes["START_DATE"].dt.month)
```

我们可以通过计算每个月的盗窃数量并可视化条形图来验证相同的结果。图7.9中条形图的形状与图7.8中小提琴图的形状是等效的。

```python
bikes2 = bikes.groupby(bikes["START_DATE"].dt.month).\
    DAMAGES.count().reset_index()
```

```python
g = sns.barplot(data=bikes2, x="START_DATE", y="DAMAGES",
               palette='cubehelix')
```

| | START_DATE | DAMAGES |
|---|---|---|
| 0 | 1 | 2 201 |
| 1 | 2 | 2 140 |
| 2 | 3 | 3 083 |
| 3 | 4 | 3 074 |
| 4 | 5 | 3 877 |
| 5 | 6 | 4 167 |
| 6 | 7 | 3 995 |
| 7 | 8 | 4 387 |
| 8 | 9 | 4 494 |
| 9 | 10 | 4 550 |
| 10 | 11 | 3 642 |
| 11 | 12 | 1 559 |

## 120 | 7 小提琴图

![图7.10 小提琴图，2021年和2022年按自行车类型和月份统计的柏林自行车盗窃情况。](img/f55a40b4f225930378277f4325652a27_145_0.png)

我们现在可以考虑将*自行车类型*作为y轴，并使用属性`scale='count'`，该属性根据观测数量缩放维度。属性`cut=0`将小提琴图的形状限制在数据中实际存在的值。这听起来可能很奇怪；一个图怎么可能显示不存在的数据呢？实际上，如果没有属性`cut=0`，Seaborn小提琴图在这种情况下就会这样做；小提琴的尾部纯粹出于美学原因，会延伸到最小或最大数据点之外；在这种情况下，我们会看到一个尾部延伸到x轴的负值范围，而x是盗窃数量，这显然是不可能的。函数`despine()`移除了笛卡尔轴的可视化，这有时在美学上可能是多余的（图7.10）。

```python
g = sns.violinplot(data=bici,
                  x=bici["START_DATE"].dt.month,
                  y="TYPE_OF_BICYCLE",
                  scale='count', cut=0,
                  palette="cubehelix")
sns.despine(left=True, bottom=True)
```

## 8 过度绘制、抖动和Sina图

### 数据集

在本章中，我们再次使用来自*OECD技能调查*（OECD 2022，经济合作与发展组织）的数据，以及来自德国柏林市政府、柏林开放数据的*柏林自行车盗窃*（德语：Fahrraddiebstahl in Berlin）数据，这些数据之前已经介绍过。

## 8.1 过度绘制

之前，在图7.4中，我们展示了小提琴图和散点图的组合，并观察到虽然结果是正确的，但散点图标记大多重叠，数据点的实际分布几乎无法识别。重叠的散点图标记是一个常见问题，被称为*过度绘制*。

处理过度绘制最简单的方法是调整标记的透明度，这样较浅或较深的色调传达了较低或较高的密度。然而，仅靠透明度有时可能足以提供清晰的信息，但在许多情况下是不够的。还有一种方法叫做*抖动*。其思想是在标记的位置引入微小的随机误差（称为*抖动*），以便绘制出大多数标记在视觉上是可区分的。抖动的明显缺点是，实际绘制的标记位置不再对应真实的数据点，这只有在视觉效果比标记位置的精确度更重要时才是可接受的。此外，抖动也有局限性，当标记数量众多且位置接近时，引入的微小随机误差可能无法避免过度绘制。通常，这种随机误差的程度是可定制的，可以设置或多或少的抖动，但抖动越强，标记相对于真实数据点的位置就越不精确。

因此，处理过度绘制没有唯一的解决方案，应该明智地选择并根据具体情况进行调整。

## 8.2 R：ggplot

##### 8.2.1 分类散点图

函数`geom_jitter()`等同于`geom_point()`，但在绘制标记时添加了抖动。属性`width`和`height`控制抖动的水平和垂直范围。

> **注意**
>
> 使用`geom_jitter()`时，不能同时使用属性`position`和属性`width`和`height`。在之前的小提琴图和散点图示例中，需要属性`position=position_dodge()`来正确重叠和错开两个图形。我们将看到如何解决这个问题。

让我们考虑第一个示例，使用`geom_jitter()`，属性`width=0.2`和`height=0`，不使用小提琴图。我们定义一个颜色列表，并使用第7章中相同的数据框`MatL`，其中包含关于Pisa数学技能测试的数据，这些数据已转换为长格式并按国家分组。为了精确起见，这种类型的图形通常被称为*分类散点图*或*条带图*，因为它定义在分类变量上。这只是术语问题，与通用散点图相比没有实质性变化。图8.1显示了结果。

```r
colorList = c('#1252b8','#fa866b')

ggplot(MatL, aes(x=as.factor(Year), y=Avg, color=Sex))+
  geom_jitter(width = 0.2, height = 0, size=3)+
  scale_color_manual(values = colorList) +
  labs(
    x="", y="Test Results", color="Gender:",
    title="OCSE/Pisa test: Mathematics Skills"
  )+
  theme_hc()+
  theme(legend.position = "bottom")+
  theme(plot.margin = unit(c(1,1,1,1),"cm"))
```

## 8.2.2 小提琴图与带抖动的散点图

如前所述，`geom_jitter()` 函数不允许同时使用 `position` 属性与 `width` 和 `height` 属性，这一限制使得在使用 `geom_jitter()` 处理重叠点时，更难生成小提琴图与散点图的组合图形。为此，引入了一个特殊选项：`position=position_jitterdodge()`，它具有 `jitter.width`、`jitter.height` 以及已知的 `dodge.width` 属性。我们在图 8.4 中看到一个示例，通过减少重叠点并使数据点信息清晰可见，视觉效果得到了改善。与前面图形共有的样式选项已省略。

![](img/f55a40b4f225930378277f4325652a27_150_0.png)

图 8.4 带抖动的小提琴图与散点图，OECD/Pisa 测试结果，男女生，数学技能。

```r
colorList= c('gold','forestgreen')

ggplot(MatL, aes(x=as.factor(Year), y=Avg, fill=Sex))+
  geom_violin()+
  geom_point(aes(group=Sex),
             position=position_jitterdodge(jitter.width = 0.15,
                                           jitter.height = 0,
                                           dodge.width = 0.9),
             alpha=0.5, size=0.8)+
  scale_fill_manual(values=colorList)+
  labs(...
```

我们可以通过组合小提琴图、带抖动的散点图和箱线图来进一步操作。属性 `outlier.shape=NA` 隐藏了箱线图的异常值，因为散点图标记已经绘制。图形结果（图 8.5）令人愉悦，尽管元素众多，但视觉效果良好。

```r
colorList= c('gold','forestgreen')

ggplot(pisa, aes(x= as.factor(Year), y= Value, fill=CompLevel)) +
  geom_violin(alpha=0.4) +
  geom_boxplot(position= position_dodge(width=0.9),
               alpha= 0.5, size= 0.4, width= 0.2,
               outlier.shape= NA) +
  geom_point(aes(group= CompLevel),
             position= position_jitterdodge(jitter.width = 0.15,
                                           jitter.height = 0,
                                           dodge.width = 0.9),
             alpha=0.5, size=0.7, shape=1) +
  scale_fill_manual(values= colorList)
...
```

![](img/f55a40b4f225930378277f4325652a27_151_0.png)

图 8.5 小提琴图、箱线图与带抖动的散点图，OECD/Pisa 测试结果，男女生，数学技能。

## 8.2.3 Sina 图

我们现在考虑一种称为 *sina 图* 的抖动变体。Sina 图是一种相对较新的图形类型，它引起了相当大的兴趣，因为它不仅仅是基本抖动的简单变体，而且可以被视为小提琴图的一种替代可视化方式。对于 ggplot，它通过 `ggforce` 包的 `geom_sina()` 函数实现。与普通抖动的区别在于，sina 图中的点不是随机位移的，而是*遵循密度曲线，从而复制小提琴图的形状*。这样，sina 图提供了一种解决重叠点的方案，并传达了与小提琴图相同的信息。我们从图 8.6 的基本示例开始，同样省略了与前面图形共有的样式选项。

```r
library(ggforce)
colorList= c('#1252b8', '#fa866b')

ggplot(MatL, aes(x=as.factor(Year), y=Avg, color=Sex)) +
  geom_sina(size=2) +
  scale_color_manual(values= colorList) +
  labs(...
```

![](img/f55a40b4f225930378277f4325652a27_152_0.png)

图 8.6 Sina 图，OECD/Pisa 测试结果，男女生，数学技能。

小提琴图和 sina 图也可以组合，以获得形状更清晰的视觉效果（图 8.7），同样省略了与前面图形共有的样式选项。

```r
colorList= c('#1252b8', '#fa866b')

ggplot(MatL, aes(x=as.factor(Year), y=Avg))+
  geom_violin(aes(fill=Sex), alpha=0.2) +
  geom_sina(aes(color=Sex), shape=1) +
  scale_color_manual(values = colorList) +
  scale_fill_manual(values = colorList) +
  labs(
    x="", y="Test Results",
    title="OCSE/Pisa test: Mathematics Skills",
    fill="Gender:", color="Gender:") +
...
```

![](img/f55a40b4f225930378277f4325652a27_152_1.png)

图 8.7 组合的 sina 图与小提琴图，OECD/Pisa 测试结果，男女生，数学技能。

让我们尝试将 sina 图与 *箱线图* 结合。当数据点适合这种可视化时，即使没有小提琴图，这种组合也可能很有效（图 8.8）。

```r
colorList= c('#1252b8','#fa866b')

ggplot(MatL, aes(x=as.factor(Year), y=Avg)) +
  geom_boxplot(aes(fill=Sex), alpha=0.7, outlier.shape= NA) +
  geom_sina(aes(color=Sex), shape=1) +
  scale_color_manual(values = colorList) +
  scale_fill_manual(values = colorList) +
  labs(...
```

![](img/f55a40b4f225930378277f4325652a27_153_0.png)

**图 8.8** Sina 图与箱线图，OECD/Pisa 测试结果，男女生，数学技能。

我们现在看到另一种变体，使用 `position='identity'` 属性使点组堆叠而非错开，并使用 `maxwidth` 控制抖动。我们还添加了一个逻辑条件（`color= Avg > 500`），使一些点具有与其他点不同的颜色。需要注意一个细节：对美学属性 `color` 的逻辑条件导致与该美学属性关联的值为 *True* 和 *False*，这意味着在 *图例* 中，两种颜色的 *标签* 将是 *TRUE* 和 *FALSE*，读者几乎无法理解。因此，我们在 `scale_color_manual()` 函数中明确重新配置了图例标签。

![](img/f55a40b4f225930378277f4325652a27_154_0.png)

图 8.9 带堆叠数据点组且颜色基于逻辑条件的 sina 图。

```r
ggplot(MatL, aes(x= as.factor(Year) , y= Avg)) +
  geom_sina(aes(color= Avg > 500),
            position= "identity",
            maxwidth=0.6, size=2) +
  scale_color_manual(values= c("lightblue","darkred"),
                     labels= c("FALSE"="Average and Low",
                               "TRUE"="Above average")) +
  labs(
    x="", y="Test Results", color="Scores:",
    title="OCSE/Pisa test: Mathematics Skills")+
  ...
```

## 8.2.4 蜂群图

处理重叠点问题的另一种方法，特别是对于分类数据，是 *蜂群图*。这是另一种相对较新的图形类型，在 ggplot 中通过一个自定义包（*ggbeeswarm*）定义，以复制 Seaborn 原生实现的相应 *swarm plot*。其特点与本节前面看到的图形相似。对于 R，在安装 *ggbeeswarm* 包后，需要加载的库是 *ggbeeswarm*。

> **警告**
>
> 不要将用于蜂群图的库 *ggbeeswarm* 与作为依赖项安装的同名库 *beeswarm* 混淆。

`geom_beeswarm()` 函数有一些特殊属性：

- `cex`：控制标记之间的距离；
- `dodge.width`：控制分组时标记之间的距离；
- `priority`：可以有值 *ascending*（默认）、*descending*、*density*、*random* 和 *none*，用于不同的标记布局。

让我们考虑一个基本示例。图 8.10 所示的是 *蜂群* 图中典型的 *鱼骨* 标记部署。其优点是提供了关于每个因变量水平标记密度的直观信息，比前面的图形更清晰。然而，这种好处是以精度为代价的，标记的位置与真实数据点并不近似接近，比传统的抖动或 sina 图差得多。

![](img/f55a40b4f225930378277f4325652a27_155_0.png)

library(ggbeeswarm)
colorList= c('#1252b8','#fa866b')

ggplot(pisa, aes(x =as.factor(Year), y= Value,
                 color= CompLevel)) +
  geom_beeswarm(size=1, cex=2) +
  scale_color_manual(values= colorList) +
  labs(x="Year", y="Students (%)",
       color="Competence\nLevel") +
  theme_light()+
  theme(plot.margin= unit(c(1,1,1,1),"cm"))

## 8.2.5 抖动图、Sina图与蜂群图的比较

图8.11并排展示了三种处理重叠点的方法以及重叠点的表示方式。其差异一目了然。
该如何选择？通常，与传统的分类散点图抖动处理相比，Sina图和蜂群图都能传达关于数据点分布的额外信息。可以观察到，Sina图保持了更真实的数据点密度表示，非常接近小提琴图，而蜂群图则倾向于更程式化的形状。然而，在Sina图和蜂群图之间做选择，很大程度上取决于主观偏好，无论是审美还是沟通风格。

## 8.3 Python: Seaborn

与ggplot不同，Seaborn并未为传统散点图提供专门的重叠点控制，例如抖动处理。相反，它的方法是提供专门用于*分类散点图*的函数，这些函数能原生处理重叠点：*条带图*（即带有抖动的传统分类散点图）和*蜂群图*（即之前在ggplot中称为*蜂群图*的图表）。Seaborn的函数分别是`stripplot()`和`swarmplot()`。

##### 8.3.1 条带图与蜂群图

条带图和蜂群图是传统分类散点图的变体，前者引入抖动来管理重叠点，但削弱了标记位置与真实数据点之间的对应关系；后者则呈现典型的鱼骨状标记布局，突出了其密度，但几乎完全失去了与真实数据点位置的对应关系。

![](img/f55a40b4f225930378277f4325652a27_157_0.png)

![](img/f55a40b4f225930378277f4325652a27_157_1.png)

![](img/f55a40b4f225930378277f4325652a27_157_2.png)

![](img/f55a40b4f225930378277f4325652a27_157_3.png)

图8.11 比较重叠点、抖动、Sina图和蜂群图。

![](img/f55a40b4f225930378277f4325652a27_158_0.png)

图8.12 条带图，柏林自行车盗窃案。

我们从*条带图*开始，它允许指定*jitter*、*size*和*alpha*等属性来控制重叠点。我们使用关于柏林自行车盗窃的数据集（见图8.12）。

```
g= sns.stripplot(data= bikes,
                x= bici["START_DATE"].dt.month,
                y= "DAMAGES",
                alpha=0.7, size=1.5, jitter=0.3, pal='flare')

plt.xlabel("Month")
plt.ylabel("Bicycle Value ")
plt.title("Berlin: bicycle thefts")
```

对于*蜂群图*，*jitter*属性不可用。我们使用以*month*为变量的分面可视化。为简单起见，我们只选择一个月，2022年10月，以及两种类型的自行车来展示分组的标记（图8.13）。

```
bikes_ml=bikes[((bikes["TYPE_OF_BICYCLE"]=="men's bike") | \
                (bikes["TYPE_OF_BICYCLE"]=="ladies bike")) & \
                (bikes["START_DATE"].dt.month==10) & \
                (bikes["START_DATE"].dt.year==2022)]

g=sns.swarmplot(data=bikes_ml,
                x="TYPE_OF_BICYCLE",
                y="START_HOUR",
                size=2.5,
                palette={"men's bike": "skyblue", "ladies bike": "darkred"})

plt.xlabel("")
plt.ylabel("Hour of day")
plt.title("Berlin: bicycle thefts (October 2022)")
plt.tight_layout()
```

![](img/f55a40b4f225930378277f4325652a27_159_0.png)

图8.13 蜂群图，2022年10月柏林男士和女士自行车盗窃案。

从图形上看，结果并不完全令人满意。它给出了每天每小时盗窃数量的概念，但仅此而已；此外，当点达到虚拟列的最大宽度时，它们会挤在一起，细节就会丢失。生成蜂群图也比条带图耗时得多，计算密集。

这个例子表明，在两种图形类型之间做选择很大程度上仍然是个人选择，但也有一些客观因素需要考虑：*蜂群图仅适用于小样本且数据点不太集中在小范围值内*的情况；对于其他情况，最好使用条带图。

##### 8.3.2 Sina图

*Sina图*在Seaborn中并非原生图形类型（至少到12.2版本为止），但已经提出了自定义实现并可考虑使用。Matthew Parker实现了一个优秀的版本，可从他的GitHub仓库获取，一个Jupyter笔记本提供了使用说明（https://github.com/mparker2/seaborn_sinaplot）。

要使用自定义函数`sinaplot()`，需要将提供的两个文件保存到名为`sinaplot`的本地目录中。执行sinaplot()函数的Jupyter笔记本或Python脚本应位于同一个sinaplot文件夹中。这样，就可以执行通常的导入指令（from sinaplot import sinaplot）。以下示意图展示了重现此功能的文件组织结构。

```
local directory/
|
|-- sinaplot /
|   |
|   |-- __init__.py
|   |
|   \-- sinaplot.py
|
|-- python script_or_sinaplot.ipynb
|
...
```

或者，可以采用更通用的解决方案，使用Python库sys来指定包含要使用的自定义函数的sinaplot目录的路径。

```
import sys
sys.path.append('path to sinaplot directory')
```

设置完成后，使用起来很简单。属性violin=False（默认为True）仅绘制sina图点而不绘制小提琴形状，如果设置为True则相反。对于示例，我们仅选择2021年1月到2022年的数据，以及两种类型的自行车（图8.14）。

```
bikes_ml= bikes[
    ((bikes["TYPE_OF_BICYCLE"]=="men's bike") |
     (bikes["TYPE_OF_BICYCLE"]=="ladies bike")) &
    (bikes["START_DATE"].dt.month==1)]
```

```
g= sinaplot(data= bikes_ml,
    x= bikes_ml["START_DATE"].dt.year,
    y= "DAMAGES", hue= "TYPE_OF_BICYCLE",
    palette= sns.color_palette(['forestgreen','skyblue']),
    s=2, violin=False)
```

```
ax.legend(title="Bike Type ")
ax.set(xlabel=" ", ylabel=" Bicycle Value")
ax.set(title="Berlin: bicycle thefts (January 2021/2022)")
```

![](img/f55a40b4f225930378277f4325652a27_161_0.png)

图8.14 Sina图，2021-2022年1月柏林男士和女士自行车盗窃案。

## 9 半小提琴图

*半小提琴图*这个名字听起来可能有些奇特，像是数据科学家和图形设计师有时为了娱乐而创造的怪异产物之一，但这样想就错了。相反，它是小提琴图的一个重要变体，特别适合以不同方式组合，以直观且美观的形式传达大量信息。

关键前提是，具有对称结构的图形（例如*箱线图*和*小提琴图*）本质上是冗余的，这意味着整个信息可以仅由其一半提供。一方面，这可以简化图形，但在审美上可能不那么令人愉悦；另一方面，它允许用其他东西（如另一种类型的图形）替换图形的一半，以增加可视化的信息内容。在这种情况下，创造力至关重要，同时对可视化工具的有效性和可解释性也需要良好的判断力。

我们从基本特征开始介绍一些案例（还有其他案例）：如何只生成半个小提琴图。在过去几年中，针对R和Python的几种解决方案被引入，最初是作为自定义函数，后来通过更稳定的包实现，因为对这种可能性的兴趣日益增长。

### 数据集

在本章中，我们再次使用来自*OECD技能调查*（OECD 2022，经济合作与发展组织）的数据，以及来自德国柏林市政府的*柏林自行车盗窃案*（德语：Fahrraddiebstahl in Berlin）数据，这些数据之前已经介绍过。

## 9.1 R: ggplot

##### 9.1.1 自定义函数

自定义函数 `geom_split_violin()` 最初由 Stack Overflow 用户 jan-glx 提出（https://stackoverflow.com/questions/35717353/split-violin-plot-with-ggplot2），在撰写本文时，它似乎尚未被 CRAN（The Comprehensive R Archive Network）上的任何软件包收录。该函数可以通过手动将源代码复制到同一个 R 脚本中，或以我们之前描述的 sina 图函数自定义实现相同的方式来使用。源代码可在*附加在线材料 – R: 半小提琴图 – geom_split_violin.R*中找到。让我们看一个基本示例，我们定义一个颜色列表，并使用第 7 章创建的相同数据框 `pisa`。图 9.1 显示了我们预期的结果：只绘制了半个小提琴图，明显类似于密度图（`geom_density()`），包含了原始小提琴图的相同信息，但图形更为精致。当数据点根据一个只有两个值的变量（例如，男性/女性、北方/南方、共和党/民主党）进行分组时，它非常适合将两半粘合在一起。除此之外，还可以利用半小提琴图实现更具创意的方式。

```
colorList= c('#3c77a3','#b1cc29')
```

```
ggplot(pisa, aes(x= as.factor(Year) , y= Value,
                 fill= Sex)) +
```

![](img/f55a40b4f225930378277f4325652a27_163_0.png)

**图 9.1** 半小提琴图，自定义函数，OECD/Pisa 测试结果，男女生，数学技能。

```
geom_split_violin() +
scale_color_manual(values= colorList) +
labs(x=" ", y="Test Results", fill="Gender:",
     title="OCSE/Pisa test: Mathematics Skills"
) +
theme_hc() +
theme(legend.position = "bottom") +
theme(plot.margin = unit(c(1,1,1,1),"cm"))
```

我们可以使用半小提琴图类型来复制一些在小提琴图中看到的示例。我们选择最完整的一个，调整属性 `width` 以正确放置内部箱线图。再次强调，图 9.2 所示的结果在美学上令人愉悦，并以紧凑而新颖的布局传达信息。

```
colorList= c('#3c77a3','#b1cc29')

ggplot(pisa, aes(x= as.factor(Year), y= Value,
                 fill= Sex)) +
  geom_split_violin(alpha=0.4) +
  geom_boxplot(position= position_dodge(width=0.2),
               alpha=0.5, size=0.4, width= 0.2,
               outlier.shape= NA) +
  geom_point(aes(group= Sex),
```

![](img/f55a40b4f225930378277f4325652a27_164_0.png)

**图 9.2** 半小提琴图、箱线图和散点图，正确对齐和错开，OCSE-PISA 测试。

```
position= position_jitterdodge(jitter.width=0.15,
                           jitter.height=0,
                           dodge.width=0.9),
alpha=0.5, size=0.7, shape=1) +
scale_fill_manual(values= colorList) +
labs(x="", y="Test Results", fill="Gender:",
     title="OCSE/Pisa test: Mathematics Skills"
) +
theme_hc() +
theme(legend.position = "bottom") +
theme(plot.margin = unit(c(1,1,1,1), "cm"))
```

类似于我们在第 7 章图 7.6 中展示的内容，一个针对数学、阅读和科学技能的分面可视化是考虑 Pisa 测试整体情况和半小提琴图解决方案的一个有趣补充，后者比我们在图 7.6 中看到的更为紧凑。这一次，我们还包含了散点图作为一个图形层。在代码中，数据集读取操作、行绑定和长格式转换被省略，因为它们与图 7.6 中呈现的相同，与先前图表共有的样式选项也是如此。图 9.3 显示了结果。

```
colorList= c('#3c77a3','#b1cc29')

ggplot(pisaMRS, aes(x=as.factor(Year) , y=Avg, fill=Sex)) +
geom_split_violin(alpha=0.7) +
```

![](img/f55a40b4f225930378277f4325652a27_165_0.png)

图 9.3 OECD/Pisa 测试，男女生，数学、阅读和科学技能。

```
geom_boxplot(position=position_dodge(width=0.2),
            alpha=0.5, size=0.4, width= 0.2, outlier.shape = NA)+
geom_point(aes(group=Sex),
           position=position_jitterdodge(jitter.width = 0.15,
                                        jitter.height = 0,
                                        dodge.width = 0.9),
           alpha=0.5, size=0.7, shape=1)+
facet_grid(rows = vars(Test))+
scale_fill_manual(values = colorList) +
labs(
    x="", y="Test Results", fill="Gender:",
    title= 'OCSE/Pisa test: Mathematics, Reading, and Scientific Skills'
)+
...
```

##### 9.1.2 雨云图

刚刚介绍的图表的一个变体称为*雨云图*，它以一种特别有创意的方式结合了*半小提琴图*、*箱线图*和*点图*，后者是散点图的另一种变体，具有风格化的布局（`geom_dotplot()`）。

> **注意**

雨云图已在以下科学出版物中提出：

Allen M, Poggiali D, Whitaker K, Marshall TR, Kievit RA. Raincloud plots: a multi-platform tool for robust data visualization. Wellcome Open Res. 2019 Apr 1;4:63. doi: 10.12688/wellcomeopenres.15191.1. PMID: 31069261; PMCID: PMC6480976.

要实现这个示例，我们需要一个与之前 `geom_split_violin()` 不同的函数，因为半小提琴图应该具有相同的方向（即，全部在左侧），这是该自定义函数不太支持的功能。有替代方案，CRAN 上一个软件包中可用的是 `gghalves` 包的 `geom_half_violin()`。通过属性 `side="l"`（默认），只绘制*小提琴图的左侧*，类似地，`side="r"` 只绘制*右侧*。让我们看一个简单的示例（图 9.4）。

```
library(gghalves)
colorList= c('#3c77a3','#b1cc29')

ggplot(MatL, aes(x=as.factor(Year) , y=Avg, fill=Sex))+
    geom_half_violin(side="l")+
    scale_fill_manual(values = colorList) +
    labs(...
```

## 9 半小提琴图

![](img/f55a40b4f225930378277f4325652a27_167_0.png)

图 9.4 左侧半小提琴图，男女生，数学技能。

以此为基础，可以生成*雨云图*。需要注意一些事项以正确放置三个图形：*半小提琴图*、*箱线图*和*点图*。特别是，需要属性 `position=position_nudge()` 来克服默认放置；`geom_dotplot()` 的属性 `stackratio` 用于修改对齐标记的距离，属性 `binaxis` 定义用于对齐标记的轴（x 轴是默认值，我们需要指定 y 轴）。采用 `facet_grid()` 而不是 `facet_wrap()` 只是出于美学原因，这样分面标题垂直显示在左侧而不是顶部。在示例中，我们使用一个变量进行分面，与网格的行关联，使用属性 `rows=vars()`；通过属性 `switch="y"`，分面标题显示在右侧。最后一个细节是，通过使用函数 `ggsave()` 的属性 `width` 和 `height` 调整绘图大小（该函数将最后一个绘图保存到文件），我们改善了原始绘图中图形过度垂直紧密的问题，否则不易调整。

图 9.5 显示了结果。它是三个图形的复杂组合，初看可能难以理解，但只要有耐心，一次放置一个元素，逻辑就会变得清晰。

```
library(gghalves)
colorList= c('#3c77a3','#b1cc29')

ggplot(pisaMRS, aes(x=as.factor(Year) , y=Avg, fill=Sex))+
  geom_half_violin(side="r", alpha=0.3,
                   position = position_nudge(x = 0.03))+
  geom_boxplot(size=0.4, width= 0.1, outlier.shape = NA,
```

图 9.5 雨云图，男女生，数学、阅读和科学技能。

## OCSE/Pisa 测试 2006-2022

![](img/f55a40b4f225930378277f4325652a27_168_0.png)

测试结果

性别：女性 男性

144 | 9 半小提琴图

```
position = position_nudge(x = 0.04)) +
scale_fill_manual(values = colorList) +
geom_dotplot(stackdir="down", binaxis = "y",
             dotsize=1.6, binwidth = 0.5,
             stackratio=1.5, width = 0.5,
             position = position_nudge(x= 0),
             fill="#345ceb" ,alpha=0.5)+

facet_grid(rows=vars(Test)) +
coord_flip() +
labs(
  x="", y="Test Results", fill="Gender:",
  title="OCSE/Pisa tests 2006-2022"
) +
theme_hc() +
theme(legend.position = "bottom") +
theme(plot.margin = unit(c(1,1,1,1),"cm")) +
theme(axis.text = element_text(size = 10),
      axis.title = element_text(size = 10),
      legend.text = element_text(size = 10),
      legend.title = element_text(size = 10))

ggsave("raindropPlot.png", dpi=600, bg='transparent',
       width=15, height=30, units="cm")
```

结果既巧妙又富有想象力，名称的由来（即雨滴）现在应该显而易见了。然而，它在以紧凑形式传达信息方面也很有效。关于 Pisa 测试数据的几个提示相当明显地浮现出来。

## 9.2 Python: Seaborn

在本 Python 部分，我们再次使用关于柏林自行车盗窃的数据，就像我们在小提琴图部分所做的那样。我们已经知道，半小提琴图非常适合标记组，其中变量有两个值。因此，我们只选择两种自行车类型，并绘制每个月对应的箱线图。图 9.6 显示了结果。

```
bikes_ml= bici.query(" TYPE_OF_BICYCLE=='men\'s bike' | \n                    TYPE_OF_BICYCLE=='ladies bike' ")

g= sns.violinplot(data= bikes_ml,
                  x=bikes_ml["START_DATE"].dt.month,
                  y= "DAMAGES", hue= "TYPE_OF_BICYCLE",
                  palette={"men's bike": '#3c77a3', "ladies bike": '#b1cc29'},
```

## 9 半小提琴图

这是一个使用半小提琴图的理想案例，它将两个半边组合成一个完整的小提琴，而不是两个并排的小提琴。Seaborn 通过 `sns.violinplot()` 函数的 `split=True` 属性原生支持此功能。为了更清晰地展示结果，我们仅选择一个月（即一月）。通过 `hue_order` 属性，我们可以为用于分组并与 `hue` 属性关联的变量值设置特定顺序。我们还通过 `inner='stick'` 属性添加了视觉效果，以线条形式显示数据分布，同时 `sns.despine(left=True, bottom=True)` 指令移除了外部边框（见图 9.7）。通过指定 `inner='quart'`，可以显示分布的四分位数（Q1、中位数和 Q3）（见图 9.8）。

```python
data= bikes_ml[bikes_ml["START_DATE"].dt.month == 1]

g=sns.violinplot(data= data,
    x= bikes_ml["START_DATE"].dt.year,
    y= "DAMAGES", hue= "TYPE_OF_BICYCLE",
    hue_order= ["men's bike", "ladies bike"],
    palette={"men's bike": '#3c77a3', "ladies bike": '#b1cc29'},
    linewidth=0.1,
    split= True, inner= 'stick')
```

图 9.7 带有线条的半小提琴图。

图 9.8 带有四分位数的半小提琴图。

```python
sns.despine(left=True,bottom=True)

g.legend_.set_title('Bike types')
plt.xlabel('')
plt.ylabel('Bicycle Value')
plt.show()
```

## 10 山脊图

##### 10.1 山脊图的历史

*山脊图*是一种独特的图表类型，其历史与一张标志性图像——曾经著名的英国乐队 Joy Division 首张专辑《Unknown Pleasures》（1979）封面上的图像——有着奇妙的交集。音乐爱好者们长期以来一直在研究那张图像的起源，直到找到了最终的解释。它是对第一颗被观测到的脉冲星（名为 PSR B1919+21，最初称为 CP1919，由 Jocelyn Bell Burnell 于 1967 年首次观测，当时她是英国剑桥大学的博士生）的 80 次脉动的白底黑线表示，这些脉动线垂直堆叠。原始图像（图 10.1）首次出现在 Harold D. Craft, Jr. 1970 年代的博士论文中，并在《*Scientific American*》杂志上发表，该杂志在 1970 年也刊登了这张图像，通过采访作者（当时是康奈尔大学的学生，现为该校荣誉教授）总结了整个故事（https://blogs.scientificamerican.com/sa-visual/pop-culture-pulsar-origin-story-of-joy-division-s-unknown-pleasures-album-cover-video/）。

将这些恒星脉动垂直堆叠以突出频率变化的巧妙构思，正是启发 *山脊图* 的灵感来源。在山脊图中，取代电磁脉动的是 *密度图*，它们展示了一组观测值的不同值分布。

预期的视觉效果是比较从不同时间或背景收集的相似观测值，并以类似波浪流动的视觉效果呈现它们。山脊图无疑是最原创和最引人注目的图表类型之一，但也正因如此，绘制时需要特别注意所有细节。

在本节中，我们仅展示 *ggplot* 的示例，因为它提供了一个能够生成高质量山脊图的特定库。遗憾的是，Seaborn（至少到 12.2 版本）并非如此，它不支持这种图表类型，并且也没有找到其他良好的自定义实现。

*Data Visualization in R and Python*, First Edition. Marco Cremonini.
© 2025 John Wiley & Sons, Inc. Published 2025 by John Wiley & Sons, Inc.
配套网站：www.wiley.com/go/Cremonini/DataVisualization1e

图 10.1 "来自 CP1919 的许多连续脉冲"，出自 Harold Dumont Craft, Jr, "Radio observations of the pulse profiles and dispersion measures of twelve pulsars," 博士论文，康奈尔大学，1970 年，第 214 页，由 Harold D. Craft 教授提供。

使用 Seaborn，只能通过以过于复杂且不尽人意的方式组合基本元素，来近似再现山脊图的图形布局和视觉效果。我们将使用 Seaborn 生成良好山脊图的可能性留待未来开发。

### 数据集

在本章中，我们再次使用之前介绍过的 *OECD 技能调查*（OECD 2022，经济合作与发展组织）的数据。

##### 10.2 R: ggplot

由 Claus O. Wilke 编写的 *ggridges* 包提供了主要函数和一个关于 2016 年内布拉斯加州林肯市温度的示例数据集。详细说明和示例可在该包的文档中找到。

长时间段收集的温度示例非常适合山脊图，因为它代表了在不同时间进行的相同观测。同样，也可以通过收集同一时期（例如一个月）但来自不同地点的温度来实现。

在我们的案例研究中，我们希望使用 *OECD 技能调查* 中关于 OECD/Pisa 测试的数据（已在第 7 章介绍）来生成 *山脊图*，这些测试是不同国家同龄学生完成的相同测试。这种情况与温度案例有相似之处，但也存在需要考虑的差异：

- 它们的相似之处在于，它们都是在可能不同的区域背景下重复进行的相同观测的结果：温度的气候条件，以及 Pisa 测试的社会经济、政治、组织和文化方面。
- 与温度的主要区别在于，温度是在给定尺度上测量的，而 Pisa 测试结果没有用于排序的隐含尺度。可以使用不同的度量标准，应选择一种，并从数据中派生出数值。

我们通过分离数学、阅读和科学技能的结果来呈现示例，因为山脊图可视化在数据同质时才有效，以便在不同背景之间进行比较。*viridis* 包也为具有众多值的离散变量提供了调色板。在我们的案例中，有 35 个国家加上国际平均值（OECD）。函数 `geom_density_ridges()` 绘制密度图，这些图组合起来将形成山脊图。数据框与第 7 章用于可视化的相同，即 *MatL*、*RdL* 和 *SciL*，它们源自读取原始数据集然后转换为长格式。图 10.2 显示了第一个生成的图。

```r
library(ggridges)
library(viridis)

MatL%>%
  ggplot(aes(x=Avg, y=Country))+
  geom_density_ridges(aes(fill=Country), scale=2, rel_min_height=0.005) +
  scale_fill_viridis(discrete= TRUE, option= "viridis" )+
  labs(
    x="Test results", y="",
    title="OECD/Pisa test: Mathematics skills"
  )+
  theme_clean() +
  theme(panel.grid.major.y = element_blank(),
        legend.position = 'none')+
  theme(axis.text.x =
    element_text(size = 8, hjust = .75))
```

第一次尝试生成山脊图在技术上是正确的，密度图看起来足够同质和直观。*viridis* 渐变色令人愉悦。然而，整体视觉效果有些混乱，要把握国家之间的差异需要特别注意，并不立即清晰；可以通过根据基于数据的度量（而不是按国家名称字母顺序）对结果进行排序来改进。最简单的方法是使用描述性统计量作为度量；例如，算术平均值、中位数、最大值或最小值都是可能的度量，选择特定的度量取决于我们想要传达的信息。

为了实现按不同顺序排列国家的解决方案，我们需要一种特殊的技术，允许根据 *外部有序项目列表* 对数据框进行排序。逻辑步骤如下：

1. (a) 首先，应根据所选度量（例如描述性统计量）对国家列表进行排序，(b) 并创建有序国家列表。
2. (a) 应将列表中的有序国家名称转换为类别（R *factor* 数据类型），(b) 并关联到水平（*factor level*）。这样，数据框中的国家名称将根据有序列表进行排序。
3. 最后，根据国家名称对数据框进行排序，这将不再采用字母顺序，而是采用外部列表定义的顺序。

基于这种方法，我们现在可以实现所需的山脊图。

**步骤 1a：** 我们选择一个特定的描述性统计量作为排序标准；在本例中，我们选择算术平均值，并根据平均值对数据框进行排序。

```r
df1_high %>%
    group_by(Country) %>%
    summarize(Mean= mean(Value, na.rm= TRUE)) %>%
    arrange(desc(Mean)) -> df1_sort
```

**步骤 1b：** 根据 *Mean* 列的值排序的国家名称（`df1_sort$Country`）被转换为包含 35 个元素的列表。

```r
list1 = as.list(df1_sort$Country)
```

**步骤 2a：** 在包含 Pisa 测试结果的数据框（`df1_elev`）中，*Country* 列的国家名称被转换为 *factor* 类型。
**步骤 2b：** 使用函数 `fct_relevel()`，*Country* 列的每个值（现在作为 *factor*）通过其属性 *level* 关联到 `list1` 的相应位置。例如，根据 Pisa 测试的平均值，韩国排在第一位，因此所有与韩国相关的行都关联到 *factor level* 1，其他国家依此类推。

**步骤 3：** 现在我们可以根据 *Country* 列对数据框进行排序，从而获得基于因子水平的排序。

## 11 热力图

热力图是一种通常易于制作、且在美学上令人愉悦、能以直观方式有效传达信息的图形类型。实际上，热力图展示的是一个矩形数据框的颜色表示，其中两个分类变量与热力图的两侧（对应笛卡尔坐标轴）相关联，而第三个变量（连续或分类）的值则被转换为一个颜色尺度。其理念是，通过颜色表示，观察者可以轻松直观地把握与坐标轴上两个变量相对应的第三个变量的值。热力图传达的信息在很大程度上是定性的，颜色尺度通常具有定量值，但尤其是在连续渐变的情况下，与特定色调相关联的确切值难以确定，因此观察者得到的往往是真实值的一个大致近似。因此，与相应的数据框相比，热力图在精确度上肯定有所不及，但它在观察者获取信息内容的简便性上获得了优势。除此之外，热力图色彩丰富且结构规整，非常适合以创造性的方式使用，并与不同的图形元素相结合。

### 数据集

在本章中，我们再次使用来自德国柏林市政府、柏林开放数据平台的*柏林自行车盗窃案*（德语原文：Fahrraddiebstahl in Berlin）数据，该数据集此前已介绍过。

#### 11.1 R: ggplot

我们尚未在R中使用柏林自行车盗窃数据集，因此值得提醒的是，如前所述，当使用从德语翻译成英语的版本时，这个案例研究有一些需要考虑的微妙之处。由于自动翻译工具的内在局限性导致日期格式不一致，可能会出现问题，这提示我们在处理日期时需谨慎。*在线补充材料*中关于小提琴图（第7章）的部分，提供了该案例的详细信息以及所有用于正确设置数据框以进行可视化的Python数据整理操作。同样的*在线补充材料*中关于本章热力图的部分，总结了适用于R的相同操作。这些数据整理操作本身并无特别困难；然而，为了充分理解其含义，必须清楚其中的微妙之处和逻辑。

我们从正确设置、日期一致的修改版英文数据集开始。我们读取它，并调整了一些列名以便更高效地操作。然后，我们按盗窃发生的月份和小时对自行车价值和被盗自行车数量进行聚合。

```r
df= read_csv("datasets/Berlin_open_data/Fahrraddiebstahl_12_2022_EN_MOD.csv")

newNames <- c(START_DATE = 'DEED TIME_START_DATE',
              END_DATE = 'DEED TIME_END_DATE',
              START_HOUR = 'TIME_START_HOUR',
              DATE = 'CREATED_AM')
df <- rename(df, all_of(newNames))

bikesR= group_by(df, month(DATE, label=TRUE,
                           abbr=FALSE),
                 START_HOUR) %>%
  summarize(TOT_DMG= sum(DAMAGES), NUM= n()) %>%
  rename(MONTH = 1)
```

```
# A tibble: 288 × 4
# Groups:   MONTH [12]
   MONTH      START_HOUR TOT_DMG   NUM
   <ord>           <dbl>   <dbl> <int>
 1 January             0   28696    29
 2 January             1    7746    13
 3 January             2    8255    11
 4 January             3    8328    11
 5 January             4    6073     6
# … with 283 more rows
```

让我们检查一下*MONTH*列的数据类型，它是*因子*类型，且值已正确排序（我们假设已经根据包含月份名称的外部有序列表对其进行了排序，如前面章节所见）。

```r
class(bikesR$MONTH)
[1] "ordered" "factor"
```

*ggplot*通过`geom_tile()`和`geom_rect()`函数（两者非常相似）以及`geom_raster()`函数（在某些特定情况下更高效，例如相同大小的图块）为热力图提供了基本支持。与Seaborn（我们稍后会看到）需要矩形（即宽格式）数据框不同，*ggplot*函数适用于*长格式*数据框，即它们需要三列分别对应x轴、y轴和颜色尺度的数据。了解这一点后，我们可以创建第一个热力图，但需注意查看结果时应记住，该数据集在12月份的值不完整，肯定被低估了（图11.1）。

```r
bikesR %>% ggplot(aes(x=START_HOUR, y=MONTH)) +
  geom_tile(aes(fill=NUM))+
  scale_x_continuous(breaks= c(0,2,4,6,8,10,12,14,16,18,20,22))+
  labs(x= "Hour of day", y= "", fill="Bikes\nstolen") +
  theme_clean()+
  theme(axis.text = element_text(size= 14),
        axis.title = element_text(size= 14))
```

我们可以制作第二个热力图，改进视觉呈现并加入一些更精心设计的元素，例如反转y轴上的值排序。

**图11.1** 热力图，柏林按月份和一天中的小时统计的自行车盗窃案。

## 10 山脊图

```r
df1_high %>%
    mutate(Country= factor(Country)) %>%
    mutate(Country = fct_relevel(Country,list1)) %>%
    arrange(Country) -> df_high_factor
```

我们现在可以像之前那样再次生成山脊图，为简洁起见省略了样式指令（图10.3）。

```r
df_high_factor %>%
    ggplot(aes(x= Value, y= Country)) +
    geom_density_ridges(aes(fill= Country),
                        scale= 2, rel_min_height=0.005) +
    scale_fill_viridis(discrete=TRUE, option="viridis") + ...
```

结果比之前好得多。现在可以非常清楚地看到各国在Pisa测试结果上的差异。接下来，颜色渐变在这种方式下更有意义，突出了整体趋势。

我们现在可以为*阅读*和*科学*技能复制相同的示例，只需更改初始数据框，就像之前为其他类型的图形所做的那样。

对于*阅读*技能，有一些变化：

- 使用*Viridis*集合中不同的调色板（即*plasma*），并通过direction属性*反转*颜色顺序（即`scale_fill_viridis(discrete=TRUE, option="plasma", direction= -1)`）
- 对*light*主题进行微调，移除x轴的主次网格线和面板边框：

```r
theme_light() +
    theme(panel.grid.major.x = element_blank(),
          panel.border = element_blank(),
          panel.grid.minor.x = element_blank(),
          legend.position = 'none')
```

图10.4展示了结果。

而对于*科学*技能，作为对首个观测到的脉冲星和Joy Division乐队的致敬，我们可以尝试复制那张标志性图像的风格（图10.5）。在脚本中，与之前讨论的唯一区别是：

- 数据框是*SciL*，由读取科学技能的原始数据集并将其转换为长格式得到。
- 颜色和线条粗细：`geom_density_ridges(fill="black", color="white", size=0.5, scale=1.5, rel_min_height=0.005)`。

- 背景颜色：`theme(panel.background=element_rect(fill="black"), axis.text.x=element_text(vjust = 1.5))`。

代码片段仅显示了与之前绘图相比更相关的差异。

```r
...
    geom_density_ridges(fill="black", color="white", size=0.5,
                        scale = 1.5, rel_min_height = 0.005) +
    labs(...) +
    theme_clean() +
    theme(panel.grid.major.y= element_blank(),
          legend.position= 'none') +
    theme(axis.text.x= element_text(size=8, vjust=6, hjust= .75)) +
    theme(panel.background= element_rect(fill= "black"),
          plot.background= element_rect(color='white'),
          axis.text.x= element_text(vjust= 1.5))
```

### OCSE/Pisa测试：数学技能

![图10.3 山脊图，OECD-Pisa测试，基于测试结果算术平均值的自定义排序，数学技能。](img/f55a40b4f225930378277f4325652a27_178_0.png)

### OCSE/Pisa测试：阅读技能

![图10.4 山脊图，OECD-Pisa测试，基于测试结果算术平均值的自定义排序，阅读技能。](img/f55a40b4f225930378277f4325652a27_179_0.png)

### OCSE/Pisa测试：科学技能

![图10.5 山脊图，OECD-Pisa测试，基于测试结果算术平均值的自定义排序，科学技能，致敬脉冲星CP1919和Joy Division。](img/f55a40b4f225930378277f4325652a27_180_0.png)

## 11 热力图

![](img/f55a40b4f225930378277f4325652a27_185_0.png)

图 11.2 热力图，展示柏林自行车盗窃案按月份、小时和样式元素的分布。

通过指令 `scale_y_discrete(limits=rev)` 和一些其他调整（图 11.2）。

```r
min_lim= min(bikesR$NUM)
max_lim= max(bikesR$NUM)

bikesR %>% ggplot(aes(x=START_HOUR, y=MONTH)) +
  geom_tile(aes(fill= NUM), color= "white") +
  scale_fill_gradient(low= "darkolivegreen1", high= "slateblue4",
                      limits= c(min_lim, max_lim),
                      guide= guide_legend(title="Bikes\nstolen")) +
  scale_y_discrete(limits= rev) +
  labs(x= "Hour of day", y= "",
       title= "Bicycle thefts in Berlin (2021/2022)") +
  theme_bw() +
  theme(panel.border= element_blank(),
        panel.grid.major= element_blank(),
        axis.text= element_text(size=12),
        axis.title= element_text(face='bold'))
```

## 11.2 Python: Seaborn

我们仍然使用与前几章相同的柏林自行车盗窃数据集，即数据框 *bikes*。我们对数据框进行聚合，以获得每个月和每天每小时被盗自行车的价值和数量。首先，为简化起见，我们重命名一些列。

```python
bikes.columns= ['DATE', 'START_DATE', 'START_HOUR',
                'END_DATE', 'END_HOUR', 'LOR', 'DAMAGES',
                'EXPERIMENT', 'TYPE_OF_BICYCLE',
                'OFFENSE', 'DETECTION']
```

```python
bikes2= bikes.groupby([bikes['DATE'].dt.month_name(),
                       'START_HOUR'])\
            ['DAMAGES'].agg(TOT_DMG= 'sum', NUM= 'count')\
            reset_index()
```

现在我们希望根据月份名称正确排序新的数据框 *bikes2*。我们需要采用基于外部列表的已知技术。这里我们展示一个微小的变体，即派生月份列表而不是手动编写它。

```python
monthList= pd.date_range(
    start='2022-01-01',
    end='2022-12-01', freq='MS')
monthName=
    monthList.map(lambda x: x.month_name()).to_list()
```

```python
bikes2.DATE= pd.Categorical(bikes2.DATE,
    categories= monthName, ordered= True)
```

```python
bikes2.sort_values('DATE', inplace= True)
```

要生成热力图，Seaborn 要求数据框处于*矩形形式*，且*索引*由*单一级别*组成，这意味着我们需要宽格式的数据。生成的热力图将在 y 轴上显示索引的值，在 x 轴上显示对应的列名。热力图的图块将根据矩形数据框元素的值进行着色。如果这个解释听起来不容易理解，有一个更好的说法：查看矩形形式的数据框，Seaborn 热力图正是将其转换为彩色矩形图形。

对于这个例子，我们使用列 *START_HOUR* 作为新列名，被盗自行车的数量作为值，将数据框 *bikes2* 转换为宽格式。

```python
bikes_wide= pd.pivot_table(bikes2, values= 'NUM',
    index= 'DATE', columns= 'START_HOUR')
```

## 11 热力图

| START_HOUR DATE | 0 | 1 | 2 | 3 | ... | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|
| January | 29 | 13 | 11 | 11 | ... | 69 | 65 | 53 |
| February | 28 | 10 | 3 | 5 | ... | 76 | 64 | 49 |
| March | 50 | 18 | 15 | 10 | ... | 108 | 95 | 58 |
| April | 47 | 21 | 14 | 9 | ... | 118 | 124 | 75 |
| May | 58 | 23 | 29 | 14 | ... | 189 | 157 | 105 |
| June | 79 | 51 | 24 | 13 | ... | 211 | 195 | 146 |
| July | 88 | 47 | 37 | 15 | ... | 218 | 206 | 173 |
| August | 72 | 51 | 19 | 19 | ... | 212 | 215 | 131 |
| September | 88 | 42 | 29 | 18 | ... | 222 | 184 | 123 |
| October | 67 | 51 | 19 | 18 | ... | 204 | 202 | 130 |
| November | 54 | 25 | 15 | 14 | ... | 136 | 127 | 79 |
| December | 23 | 14 | 9 | 4 | ... | 72 | 46 | 31 |

现在我们有了矩形形式的数据框，使用函数 `sns.heatmap()` 可以非常容易地生成 Seaborn 热力图，我们只需要根据需要选择一个调色板；应用了一些样式选项（图 11.3）。

![](img/f55a40b4f225930378277f4325652a27_187_0.png)

**图 11.3** 热力图，展示柏林自行车盗窃案按月份和小时的数量。

```python
sns.set_theme(style="white")

g= sns.heatmap(bici_wide, cmap="mako", ax=ax)

g.xaxis.set_tick_params(labelsize=8, rotation=30)
plt.xlabel("Hour of day")
plt.ylabel("")
plt.title("Bicycle thefts in Berlin: number of thefts (2021/2022)")
plt.tight_layout()
```

我们可以重复这个过程，这次使用自行车价值进行宽格式转换（图 11.4）。

```python
bikes_wide2= pd.pivot_table(bikes2, values= 'TOT_DMG',
                        index= 'DATE',
                        columns= 'START_HOUR')

sns.set_theme(style="white")

g= sns.heatmap(bici_wide, cmap="cubehelix")

g.xaxis.set_tick_params(labelsize=8, rotation=30)
plt.xlabel("Hour of day")
plt.ylabel("")
plt.title("Bicycle thefts in Berlin: bikes value (2021/2022)")
plt.tight_layout()
```

![](img/f55a40b4f225930378277f4325652a27_188_0.png)

**图 11.4** 热力图，展示柏林被盗自行车价值按月份和小时的分布。

## 12 边际图与图形对齐

所谓的*边际图*是一类图形，由一个位于中心位置的主图和一个或两个与 *x* 和 *y* 轴相关联的其他图组合而成。例如，我们可以有一个散点图作为主图，以及与轴相关联的直方图、密度图或箱线图。还有其他几种变体是可能的。

### 数据集

在本章中，我们再次使用来自德国柏林市政厅、柏林开放数据的*柏林自行车盗窃案*（德语：Fahrraddiebstahl in Berlin）数据，该数据集之前已介绍过。

#### 12.1 R: ggplot

数据集的读取和列名更改与之前所示相同，此处省略。我们按年份、月份和自行车类型聚合值，计算自行车价值和被盗自行车数量。

```r
bikesR= group_by(df,
                year(DATE),
                month(DATE, label=TRUE, abbr=FALSE),
                TYPE_OF_BICYCLE) %>%
  summarize(TOT_DMG= sum(DAMAGES), NUM =n()) %>%
  rename(YEAR = 1, MONTH_CREATED = 2)
```

##### 12.1.1 边际图

包 *ggExtra* 通过函数 `ggMarginal()` 提供了生成*边际图*的功能。

我们通过定义一个带有一些样式元素的散点图并将其赋值给变量 *p* 来创建第一个简单示例。为方便起见，我们省略了盗窃数量最少的两种自行车类型，并绘制了每种自行车类型的盗窃数量相对于被盗自行车平均价值的关系图。我们还添加了 *shape* 作为美学映射，以观察在黑白支持（如本书的纸质版）上的效果。函数 `scale_color_brewer()` 允许从 *Color Brewer* 定义的调色板中选择。

```r
library(ggExtra)
library(ggthemes)

filter(bikesR, TYPE_OF_BICYCLE!="children's bike",
       TYPE_OF_BICYCLE!='mountain bike') %>%
  ggplot(aes(x= NUM , y= TOT_DMG/NUM)) +
  geom_point(aes(color=TYPE_OF_BICYCLE, shape=TYPE_OF_BICYCLE),
             alpha=0.8, size=3)+
  scale_color_brewer(palette = 'Paired')+
  labs(
    x="Number of stolen bikes x month",
    y="Average bike value",
    color="Bike type", shape="Bike type"
  ) +
  theme_hc() + theme(legend.position = "left") -> p
```

接下来，我们指定要添加为*边际图*的图形类型。我们选择了一个有 20 个分箱的*直方图*。第一个属性是变量 *p1*，即刚刚定义的散点图。从图 12.1 可以看出，轴上的直方图显示了相应 *x* 轴和 *y* 轴值的分布，当颜色无法清晰区分时，形状（如果不太杂乱）有助于区分不同的类别。

```r
ggMarginal(p,
  type= "histogram",
  fill= "lightblue",
  xparams= list(bins=20))
```

##### 12.1.2 图形对齐

为了查看带有*箱线图*和*密度图*的边际图变体，我们引入了一种新的可能性来定义结果的布局，这将允许以不同的方式对齐不同的图形。对于这个功能，存在几种解决方案，难度各不相同。之前，我们已经看到一个使用 *patchwork* 包的例子，这是最简单的，但不幸的是，它不支持用 *ggMarginal* 生成的图形对象，并且无法进行微调。我们介绍由 *gridExtra* 包提供的最灵活的图形对齐解决方案之一。

## 12 边际图与图形对齐

![](img/f55a40b4f225930378277f4325652a27_192_0.png)

图 12.1 带有散点图和直方图的边际图，柏林自行车盗窃案（2021-2022）。

使用 `gridExtra`，可以创建包含不同图形对象和图像的复杂布局。这里我们以简单的方式使用它，仅用于垂直对齐三个图形：在 `p1` 中创建的图形和两个变体。主要函数是 `grid.arrange()`，它允许指定网格的行数（属性 `nrow`）和列数（属性 `ncol`）。ggplot 对象 `p` 的创建与前面的示例相同，因此省略。图 12.2 展示了结果。

```r
library(gridExtra)

... -> p

p1 <- ggMarginal(p, type= "histogram",
                 fill= "lightblue",
                 xparams= list(bins=20))
p2 <- ggMarginal(p, type= "boxplot")
p3 <- ggMarginal(p, type= "density")

grid.arrange(p1, p2, p3, ncol=1)
```

更精细的对齐和细节调整，例如拥有单一图例，可能需要出人意料地复杂的解决方案。

### 12.1.3 毛毯图

*毛毯图*是一种密度图，它不显示密度曲线，而是显示小线段，其密度代表数据点的密度。它不是一种特别重要的图形类型，但在某些情况下，其视觉效果可能令人愉悦。

要创建毛毯图，存在函数 `geom_rug()`。用法简单，并且如我们在前面的示例中所见，毛毯图可以作为边际图添加。在下面的示例中，我们添加了一些样式选项：我们将毛毯图移动到右上角（属性 `sides`）并相对于坐标轴外部（属性 `outside`）。函数 `coord_cartesian()` 的属性 `clip='off'` 通过隐藏笛卡尔坐标轴添加了一种样式变体。与前面的示例一样，ggplot 对象 `p` 的创建被省略，与图 12.1 中描述的相同。结果如图 12.3 所示。

```r
... -> p

p + geom_rug(length = unit(0.1, "npc"), sides="rt",
             linewidth= 0.1, alpha= 1/2, outside= TRUE) +
    coord_cartesian(clip = "off") +
    theme(plot.margin = margin(1, 1, 1, 1, "cm"))
```

我们更改图形类型并展示另一个变体，更具想象力。我们使用一天中的小时作为 *y* 轴的变量，因此是一个分类变量，被盗自行车的数量作为 *x* 轴，自行车类型作为 *颜色* 美学，这意味着我们将有一个水平方向的分类散点图。使用 `tidyverse` 的一部分 `scales` 包的函数 `pretty_breaks()`，我们可以调整 x 轴的刻度（例如，每 10 个单位一个刻度）。在这种情况下，对于 y 轴同样这样做是不正确的，因为那里是小时，一天应该正好是 24 小时。而 `pretty_breaks()` 函数试图调整刻度，我们最终会得到超过或少于 24 小时的一天。我们将毛毯图作为 x 轴的边际图放置在顶部，将图例移动到底部，并定义一个调色板（图 12.4）。

![](img/f55a40b4f225930378277f4325652a27_193_0.png)

图 12.3 带有散点图和毛毯图的边际图，柏林自行车盗窃案（2021–2022）。

```r
bike_types= c("ladies bike","men's bike","mountain bike")

filter(df_viz, TYPE_OF_BICYCLE %in% bike_types) %>%
  ggplot(aes(x= NUM , y= START_HOUR)) +
  geom_point(aes(color=TYPE_OF_BICYCLE), alpha=0.5, size=2.5)+
  scale_color_viridis_d()+
  scale_y_continuous(breaks = c(0,1,2,3,4,5,6,7,8,9,10,11,12,13,
                               14,15,16,17,18,19,20,21,22,23))+
  scale_x_continuous(breaks = scales::pretty_breaks(n = 10))+
  labs(
    x="Number of stolen bikes", y="Hour of day", color="Bike type"
  ) +
  geom_rug(aes(color=TYPE_OF_BICYCLE),
           length = unit(0.1, "npc"),
           outside = TRUE, sides = "t") +
  coord_cartesian(clip = "off") +
  theme_hc() + theme(legend.position = "bottom") +
  theme(plot.margin = margin(1, 1, 1, 1, "cm"),
        axis.text = element_text(size=8))
```

![](img/f55a40b4f225930378277f4325652a27_194_0.png)

图 12.4 带有散点图和毛毯图的边际图，柏林自行车盗窃案（2021–2022）。

#### 12.2 Python: Seaborn

##### 12.2.1 子图

使用 Python，我们从图形对齐开始，这需要定义 *子图*。该技术源自 *matplotlib*，并非 Seaborn 原生。同样，我们省略数据集读取和列重命名。我们按月份和自行车类型进行聚合。

```python
bikes2= bikes.groupby([bikes['DATE'].dt.month_name(),
    'TYPE_OF_BICYCLE'])['DAMAGES'].
    agg(TOT_DMG= 'sum', NUM= 'count').
    reset_index()
```

我们创建两个 *子图*，分别包含一个 *散点图* 和一个 *箱线图*，并添加一些样式元素。为此，我们需要定义子图的数量（plt.subplots(1, 2,...)）及其可能的相对比例；在这种情况下，第一个的长度将是第二个的三倍（gridspec_kw=dict(width_ratios=[3,1]））。变量 ax 是一个向量，其元素 ax[0] 和 ax[1] 分别对应于第一个和第二个子图。

```python
sns.set_theme(style="white")

f, ax = plt.subplots(1, 2, figsize=(7, 4),
    gridspec_kw= dict(width_ratios= [3,1]))
```

现在我们可以绘制对应于子图的两个图形，第一个是散点图，第二个是箱线图。与 ax[0] 和 ax[1] 关联的两个子图可以分别配置其元素，例如刻度的限制和图例的显示（图 12.5）。

![](img/f55a40b4f225930378277f4325652a27_195_0.png)

图 12.5 子图，水平对齐的散点图和箱线图，柏林被盗自行车（2021/2022）。

```python
sns.scatterplot(data= bikes2, y= "TOT_DMG",
                x= "NUM", hue= "TYPE_OF_BICYCLE",
                s=80, alpha=.6, legend=True,
                palette="cubehelix", ax= ax[0])

sns.boxplot(data= bici2, y= "CREATED_AM", x= 'NUM',
            palette="cubehelix", ax= ax[1])

# 样式元素

ax[0].set(
    xlim=(0, 2200), ylim=(0, 2.5e+06),
    xlabel='Number of bikes (month)',
    ylabel='Value (month)',
)
ax[0].legend()

ax[1].set(
    xlabel=' Number of bikes (month)',
    ylabel=""
)
ax[1].yaxis.set_label_position("right")
ax[1].yaxis.tick_right()

# 去除子图的边框

for ax in ax.flat:
    sns.despine(bottom=False, left=False, ax=ax)

f.tight_layout()
```

在这个例子中，子图是水平对齐的。现在我们希望它们垂直对齐。`plt.subplot()` 的第一个属性与子图网格的 *行* 相关，因此我们将其设置为 2。第二个属性与子图网格的 *列* 相关，1 是默认值，可以省略。这次我们应该指定子图高度之间的相对比例，在这种情况下，第二个的高度应该是第一个的三倍（`height_ratios=[1,3]`）。其余部分与前面的示例相同，`ax[0]` 和 `ax[1]` 分别与第一个和第二个子图关联（相同的代码被省略）。图 12.6 展示了结果。

![](img/f55a40b4f225930378277f4325652a27_196_0.png)

图 12.6 子图，垂直对齐的散点图和箱线图，柏林被盗自行车（2021/2022）。

```python
sns.set_theme(style="white")

f, ax = plt.subplots(2, figsize=(8, 4),
                    gridspec_kw= dict(height_ratios= [1,3]))
...
# 去除子图的边框

for ax in ax.flat:
    sns.despine(bottom=False, left=True, top=True, right=True, ax=ax)
```

##### 12.2.2 边际图：联合图

我们通过仍然使用数据框 *bikes2* 来考虑 Seaborn 中的边际图。与 ggplot 不同，Seaborn 原生实现了两种形式的边际图，分别称为 *联合图* 和 *联合网格*。我们从第一个开始，并展示一个简单的示例。要使用的 Seaborn 函数是 `sns.jointplot()`。它以简化的方式工作，边际图的类型根据一个简单的规则自动选择：如果主图不使用属性 `hue`，则 *直方图* 作为边际图放置在坐标轴上；否则，如果主图使用 `hue` 属性，则 *密度图* 放置在坐标轴上。

我们使用一些样式元素生成联合图。由于我们将使用 `hue` 属性，我们期望看到密度图作为边际图。图例使用 *matplotlib* 指令放置（图 12.7）。

![](img/f55a40b4f225930378277f4325652a27_197_0.png)

图 12.7 带有密度边际图的联合图，柏林被盗自行车（2021/2022）。

```python
sns.set_theme(style="ticks")

g= sns.jointplot(data= bici2, y= "TOT_DMG", x= "NUM",
                hue= "TYPE_OF_BICYCLE",
                ratio=3, alpha=0.7, palette='inferno',
                s=100, kind= "scatter")

# 坐标轴值的限制
g.ax_marg_x.set_xlim(0, 2200)
g.ax_marg_y.set_ylim(0,2.5e+06)

g.ax_joint.legend_._visible= False
g.fig.legend(bbox_to_anchor= (1.0, 1.0), loc=1)
plt.ylabel("Bike values")
plt.xlabel("Number of stolen bikes")
```

##### 12.2.3 边际图：联合网格

*联合网格* 是联合图的扩展版本，它明确指定了配置。逻辑类似于我们之前看到的分面，其

## 12 边际图与图形对齐

![](img/f55a40b4f225930378277f4325652a27_199_0.png)

通用方法结合了 `FacetGrid()` 和 `map()` 函数，前者用于定义通用属性和分面网格，后者用于为分面关联特定的图形类型。

对于*联合网格*图形，存在一种类似的方法，它结合了三个函数：

- `JointGrid()` 定义主图和两个边际图的网格，以及可能与变量关联的附加图形元素。
- `plot_joint()` 定义主图的类型和可选元素。
- `plot_marginals()` 定义边际图的类型和可选元素。

这样就实现了对图形的精细控制。我们使用带有 `sns.rugplot()` 函数作为边际图的联合网格。属性 `ratio` 控制主图和边际图之间的大小比例。图 12.8 展示了结果。

![](img/f55a40b4f225930378277f4325652a27_200_0.png)

图 12.8 带有散点图和毛毯图作为边际图的联合网格，柏林被盗自行车（2021-2022）。

```
g = sns.JointGrid(data= bikes2,
                  y= "TOT_DMG", x= "NUM",
                  hue= "TYPE_OF_BICYCLE",
                  space=0, ratio=5)

# Main graphic
g.plot_joint(sns.scatterplot, s=80, alpha=.6,
             legend=True, palette= 'inferno')

# Marginals
g.plot_marginals(sns.rugplot, height=1,
                 color="teal", alpha=.8)

# Optional element for axes
g.ax_marg_x.set_xlim(0, 2200)
g.ax_marg_y.set_ylim(0, 2.5e+06)
g.set_axis_labels(xlabel='Number of stolen bikes',
                  ylabel='Bike values', fontsize=12)

g.ax_joint.legend_.visible= False
g.fig.legend(bbox_to_anchor=(1.0, 1.0), loc=1)
```

## 13 相关性图形与聚类图

*相关性图形*是一类旨在展示变量间可能存在的统计相关性的图形。相对于前面章节讨论的案例研究，例如，我们可能想知道一天中的小时或月份与柏林自行车盗窃案之间的相关性。从统计*相关指数*出发，就有可能分析两个变量之间可能的因果关系。例如，盗窃案是否确实更频繁地发生在一天中的某些小时或某些月份？直觉上我们可能倾向于给出肯定的回答，但在探究相关性时，直觉常常会误导我们，将纯粹的偶然误认为因果关系，或者想象两个事件之间存在直接相关性，而实际上它们只是与第三个事件（例如季节性现象）相关，而后者可能被隐藏或忽略了。

数据科学和统计学在这类错误上有着悠久的历史，在没有相关性的地方看到相关性，因为为某个结果寻找原因是一种深植于人性中的渴望，或者有时，仅仅是最方便的答案。因此，在分析数据时，应该意识到这种始终存在的风险，并在断言因果关系存在之前极其谨慎。数据可视化，作为一种从数据中传达知识的语言，也很容易无意中或由于有意的操纵而误导观察者，使其相信某个图形证明了因果关系。这几乎从来不是事实，图形的目的不是证明因果关系，它只是反映数据的外观，而不是它们为何如此呈现的原因。在数据中寻找意义，就像在事件之间建立因果关系一样，只能是正确而富有洞察力的分析的结果，而不仅仅是一张数值表或代表它们的图表。这是需要牢记的最重要教训之一。

在*在线补充材料*的*相关指数、相关性分析与正态性检验*部分，概述了相关性分析的基础知识。该部分并非旨在替代基础统计培训（这些培训在印刷或在线资源中广泛可得），只是对这些能力重要性的一个简短提醒。本书的许多读者肯定已经具备这些能力。

*《R与Python数据可视化》*，第一版。Marco Cremonini。
© 2025 John Wiley & Sons, Inc. 由 John Wiley & Sons, Inc. 于 2025 年出版。
配套网站：www.wiley.com/go/Cremonini/DataVisualization1e

### 数据集

在本章中，我们再次使用来自德国柏林市政府、柏林开放数据平台的*柏林自行车盗窃案*（德语：Fahrraddiebstahl in Berlin）数据，该数据集之前已介绍过。

#### 13.1 R: ggplot

##### 13.1.1 聚类图

我们从一种通常被称为*聚类图*的图形类型开始，它代表了传统热图的扩展，通过源自*聚类*方法的图形元素增强了它们。聚类方法是旨在基于*相似性*或*相关性*度量对观测值进行分组的统计方法。目标是识别哪些观测值在某个统计标准下更相似，并将样本划分为内部观测值彼此更相似、而与其他所有观测值相似度较低的簇。所提供的信息是，同一簇中的观测值具有某些共同点，这取决于所使用的具体聚类度量，这种共同点比它们与不属于该簇的观测值的共同点更多。

Ggplot（至少到 ggplot2 3.4.1 版本）本身不支持聚类图，而 Seaborn 则支持。R 中聚类图的标准功能可通过 *stats* 包中的 `stats::heatmap()` 函数获得。除了这些基础功能外，还提出了其他自定义解决方案，但到目前为止，似乎没有一个达到足够成熟的程度，可以被视为参考解决方案。我们将展示使用 `stats::heatmap()` 的示例，它要求数据是*仅包含数值的矩阵*。矩阵是一种表格数据表示形式，但它与数据框不同，它只是一个具有行名和列名的相同类型值的简单表格，仅此而已。`stats::heatmap()` 函数通过使用行名和列名作为 *x* 和 *y* 轴，以及矩阵值作为图块的颜色比例尺来创建聚类图。

我们再次使用数据框 *bikes*，这次我们需要将其转换为*宽*格式。我们选择 *START_HOUR* 列作为值。我们还为小时添加前缀 *h*，以避免列名中出现反引号。

```
bikes_wide= pivot_wider(bikes, id_cols=MONTH_CREATED,
                      names_from =START_HOUR,
                      names_prefix='h',
                      values_from= NUM)
```

| MONTH | h0 | h1 | h2 | h3 | h4 | h5 | h6 | ... |
|---|---|---|---|---|---|---|---|---|
| 1 January | 29 | 13 | 11 | 11 | 6 | 16 | 35 | ... |
| 2 February | 28 | 10 | 3 | 5 | 8 | 22 | 34 | ... |
| 3 March | 50 | 18 | 15 | 10 | 11 | 18 | 38 | ... |
| 4 April | 47 | 21 | 14 | 9 | 10 | 15 | 39 | ... |
| 5 May | 58 | 23 | 29 | 14 | 8 | 16 | 42 | ... |
| 6 June | 79 | 51 | 24 | 13 | 16 | 32 | 61 | ... |
| 7 July | 88 | 47 | 37 | 15 | 12 | 23 | 57 | ... |
| 8 August | 72 | 51 | 19 | 19 | 24 | 37 | 75 | ... |
| 9 September | 88 | 42 | 29 | 18 | 21 | 34 | 62 | ... |
| 10 October | 67 | 51 | 29 | 19 | 18 | 27 | 73 | ... |
| 11 November | 54 | 25 | 15 | 14 | 23 | 23 | 71 | ... |
| 12 December | 23 | 14 | 9 | 4 | 8 | 8 | 20 | ... |

现在数据框是*矩形*形式且没有缺失值，这是基础。但这还不够，矩阵应该只有相同类型的值、行名和列名，并且 `stats::heatmap()` 函数要求数值。而数据框 `bikes_wide` 包含字母数字列 *MONTH* 且没有行名。它需要进一步处理，将 *MONTH* 列转换为行名，然后才能转换为矩阵。

```
bikes_matrix <- bikes_wide %>%
    remove_rownames() %>%
    column_to_rownames(var = 'MONTH')

bikes_matrix = as.matrix(bikes_matrix)
```

| | h0 | h1 | h2 | h3 | h4 | h5 | h6 | h7 | h8 | h9 | h10 | h11 | h12 | h13 | h14 | ... |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| January | 29 | 13 | 11 | 11 | 6 | 16 | 35 | 89 | 144 | 110 | 87 | 82 | 97 | 95 | 124 | ... |
| February | 28 | 10 | 3 | 5 | 8 | 22 | 34 | 89 | 136 | 102 | 79 | 107 | 88 | 127 | ... |
| March | 50 | 18 | 15 | 10 | 11 | 18 | 38 | 152 | 193 | 137 | 152 | 109 | 168 | 135 | 146 | ... |
| April | 47 | 21 | 14 | 9 | 10 | 15 | 39 | 124 | 184 | 154 | 139 | 102 | 170 | 129 | 139 | ... |
| May | 58 | 23 | 29 | 14 | 8 | 16 | 42 | 146 | 232 | 176 | 192 | 112 | 173 | 174 | 183 | ... |
| June | 79 | 51 | 24 | 13 | 16 | 32 | 61 | 156 | 235 | 186 | 187 | 120 | 180 | 159 | 199 | ... |
| ... | | | | | | | | | | | | | | | | |

矩阵 `bikes_matrix` 组织正确，现在可以与 `stats::heatmap()` 函数一起使用，该函数不是 ggplot 函数，因此应通过添加 `stats::` 前缀或显式加载 `stats` 库来调用。属性 `scale` 选择值是否按*行*或*按列*进行缩放（即标准化），这意味着从每个值中减去行或列的最小值，然后将结果除以行或列的最大值。

*标准化*相对于某个维度（行或列）允许显示*相对于非标准化维度的值的相对变化*。例如，如果自行车盗窃案相对于月份（即按行）进行标准化，我们就突出了盗窃案在一天中各小时之间的相对变化，独立于月份的季节性变化。反之，如果自行车盗窃案按

## 13 相关性图形与聚类图

就一天中的小时而言，因此按列来看，需要突出的是盗窃案在月份间的相对变化，这独立于一天中小时之间的变异性。

属性 *margins* 控制轴上值的可视化。在下面的例子中，我们*按行缩放*（scale='row'），因此颜色梯度传达的是一天中小时之间的相对变化（图13.1）。

```r
stats::heatmap(bikes_matrix,
               scale= 'row', margins= c(2,0))
```

结果不仅仅是一个简单的热力图，而是包含了关于观测值聚类的统计信息。颜色尺度传达了盗窃数量的变化（深色为最高，浅色为最低），但轴上的图形元素告诉我们关于聚类的信息，以及*列*（在这种情况下，因为我们是按行缩放的）是如何被重新排序的。小时是根据它们在全年盗窃案方面的相似性重新排序的，例如，从16:00到19:00（即列*h16-h19*）它们是相似的，00:00到06:00之间也是如此（即列*h0-h6*），聚类图顶部的图形显示了细节。这种类型的图形称为*树状图*，它显示了不同层级的聚类，较低层级代表更相似的聚类。因此，例如，查看顶部树状图的最低层级，19:00和20:00这两个小时非常相似，16:00和17:00也是如此；向上移动一个层级，我们看到19:00和20:00的聚类与16:00和17:00的聚类共同形成了一个聚类，这意味着它们相似，但某种程度上不如单独考虑的聚类那么相似；再向上移动，我们发现19:00和20:00/16:00和17:00的组合与18:00相似，但某种程度上又不如那两个分开的聚类相似。这就是树状图的阅读方式，自下而上。

左侧的树状图显示了行（即月份）的聚类，其逻辑与列相同。在这种情况下，我们可能对月份之间的相似性有所了解，但颜色尺度并不代表它们。现在让我们尝试*按列缩放*（图13.2）。

```r
colors <- colorRampPalette(cividis(9,
                                direction = -1)) (25)

stats::heatmap(test, scale = "col",
               margins = c(2,0), col=colors)
```

颜色尺度现在显示了自行车盗窃案在月份间的相对变化（深色为最高，浅色为最低），树状图的含义与前面例子中描述的相同。在这种情况下，按小时（即列）缩放，月份之间的差异看起来不如图13.1中显示的一天中小时之间的差异那么明显，然而，冬季月份的盗窃案明显较少，然后在春季上升，在夏季和秋季则没有表现出大的变异性。这个结论并不真正令人惊讶，但统计学常常需要以一种方法论上合理的方式陈述常识。

**图13.2** 聚类图，柏林自行车盗窃案（2021–2022），值按列缩放。

## 13.2 Python: Seaborn

##### 13.2.1 聚类图

Seaborn中的聚类图通过函数`sns.clustermap()`作为热力图的扩展得到原生支持。使用需要`scipy`包。让我们考虑两种基本情况。属性`standard_scale`控制标准化（即缩放），可以按行（`standard_scale=0`）或按列（`standard_scale=1`）进行。正如上一节已经讨论的，针对一个维度的标准化允许显示另一个维度值的相对变化。用于函数`sns.clustermap()`的数据框与Seaborn热力图的数据框要求相同，它应该是矩形形式，但不应是矩阵，正如我们在R案例中看到的那样。我们省略了该数据框的推导；读者可以参考关于热力图的章节（第11章）获取示例。在第一个例子中，我们按列缩放，因此颜色梯度将显示自行车盗窃案相对于月份的相对变化，独立于一天中的小时（图13.3）。

```python
import scipy

sns.set_theme(color_codes=True)

g= sns.clustermap(df_cluster, figsize= (7, 5),
                  cmap="Blues", standard_scale= 1)
ax= g.ax_heatmap
ax.set_xlabel("Hour")
ax.set_ylabel("")
```

在第二个例子中，我们按行缩放，因此颜色梯度将显示自行车盗窃案在小时之间的相对变化，独立于月份（图13.4）。

```python
g=sns.clustermap(df_cluster, figsize=(7, 5),
                  cmap="Blues", standard_scale=0)
ax = g.ax_heatmap
ax.set_xlabel("Hour")
ax.set_ylabel("")
```

**图13.3** 聚类图，柏林被盗自行车（2021–2022），按列缩放。

**图13.4** 聚类图，柏林被盗自行车（2021–2022），按行缩放。

除少数差异外，Seaborn聚类图的结果与用R产生的结果相当。

## 13.3 R: ggplot

##### 13.3.1 相关矩阵

如何在R中生成相关矩阵在*在线补充材料*的*相关指数、相关性分析和正态性检验*部分中介绍，该部分提供了正确解释相关矩阵和相关指数含义所需的基本信息，这是任何线性相关分析所必需的知识。我们将读者引导至该部分，此处不再重复解释。

## 13.4 Python: Seaborn

##### 13.4.1 相关矩阵

在介绍Python的相关矩阵之前，并假设其基本知识已知（同样，*在线补充材料*的相关部分是推荐阅读），应该澄清的是，我们将计算的是所谓的*皮尔逊相关矩阵*，旨在衡量*具有正态分布的连续变量之间的线性相关程度*。

在我们的案例研究中，*相关矩阵是通过关联数据框的列来生成的*。单个计算值称为*相关指数*，具有以下含义：

- 相关指数的*正值*意味着两列值（即两列）*正相关*（或*正向相关*），即它们倾向于同时增加或减少。
- *负值*意味着两列*负相关*（或*反向相关*），即当一个增加时，另一个倾向于减少，反之亦然。
- 相关指数是*一个介于* [-1, +1] *范围内的值*，当值*接近+1或-1*时，意味着相关性（正或负）是*强*的，而对于范围中间的值，即*接近0*，相关性是*弱*的。

为了计算自行车盗窃案按小时的相关指数，我们需要一个矩形形式的数据框，其中小时作为列，并且所有列都定义为数值型。由宽格式转换产生的行索引应该被删除，列索引应该没有名称。我们使用第11章热力图部分的数据框*bikes_wide*。

```python
# 删除行索引
bikes_corr= bikes_wide.reset_index(drop=True)

# 列索引无名称
bikes_corr.rename_axis(None, axis=1, inplace=True)
```

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | ... | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 29 | 13 | 11 | 11 | 6 | 16 | 35 | ... | 168 | 207 | 139 | 142 | 69 | 65 | 53 |
| 1 | 28 | 10 | 3 | 5 | 8 | 22 | 34 | ... | 168 | 217 | 140 | 135 | 76 | 64 | 49 |
| 2 | 50 | 18 | 15 | 10 | 11 | 18 | 38 | ... | 240 | 357 | 250 | 203 | 108 | 95 | 58 |
| 3 | 47 | 21 | 14 | 9 | 10 | 15 | 39 | ... | 230 | 329 | 252 | 205 | 118 | 124 | 75 |
| 4 | 58 | 23 | 29 | 14 | 8 | 16 | 42 | ... | 277 | 425 | 303 | 304 | 189 | 157 | 105 |
| 5 | 79 | 51 | 24 | 13 | 16 | 32 | 61 | ... | 281 | 448 | 317 | 341 | 211 | 195 | 146 |
| 6 | 88 | 47 | 37 | 15 | 12 | 23 | 57 | ... | 250 | 411 | 278 | 324 | 218 | 206 | 173 |
| 7 | 72 | 51 | 19 | 19 | 24 | 37 | 75 | ... | 317 | 429 | 371 | 339 | 212 | 215 | 131 |
| 8 | 88 | 42 | 29 | 18 | 21 | 34 | 62 | ... | 327 | 473 | 383 | 371 | 222 | 184 | 123 |
| 9 | 67 | 51 | 29 | 19 | 18 | 27 | 73 | ... | 319 | 452 | 379 | 334 | 204 | 202 | 130 |
| 10 | 54 | 25 | 15 | 14 | 23 | 23 | 71 | ... | 335 | 427 | 306 | 263 | 136 | 127 | 79 |
| 11 | 23 | 14 | 9 | 4 | 8 | 8 | 20 | ... | 144 | 163 | 150 | 119 | 72 | 46 | 31 |

数据框配置正确后，我们就可以创建相关矩阵。相关性是在列之间进行的，因此对于N列，结果将是一个N × N的矩阵；这里我们有24小时，因此得到一个24 × 24的相关矩阵。函数是标准的`corr()`。

```python
corrHour= bikes_corr.corr()
```

| | 0 | 1 | 2 | ... | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|
| 0 | 1.000000 | 0.889854 | 0.874354 | ... | 0.957273 | 0.935459 | 0.938598 |
| 1 | 0.889854 | 1.000000 | 0.761488 | ... | 0.919318 | 0.948467 | 0.923206 |
| 2 | 0.874354 | 0.761488 | 1.000000 | ... | 0.888029 | 0.841235 | 0.884983 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 21 | 0.957273 | 0.919318 | 0.888029 | ... | 1.000000 | 0.976417 | 0.947220 |
| 22 | 0.935459 | 0.948467 | 0.841235 | ... | 0.976417 | 1.000000 | 0.957711 |
| 23 | 0.938598 | 0.923206 | 0.884983 | ... | 0.947220 | 0.957711 | 1.000000 |

相关矩阵的典型特征是*主对角线上的所有值始终等于+1*（因为一个序列与自身完全相关），并且关于对角线*对称*（*series1*与*series2*之间的相关性与*series2*与*series1*之间的相关性相同）。

##### 13.4.2 对角线相关热力图

对于相关矩阵，我们需要合适的可视化方法，而Seaborn通过*对角线相关热力图*提供了帮助。这是热力图的一种巧妙变体，它生成一个*三角形热力图*，因为相关矩阵只有一半是必要的，另一半只是其对称镜像。以下代码展示了如何使用Seaborn函数`sns.heatmap()`生成对角线相关矩阵。内联注释有助于理解。图13.5展示了结果。

![](img/f55a40b4f225930378277f4325652a27_211_0.png)

```
sns.set(style="white", font_scale=0.7)

# 掩码，用于省略相关矩阵的上三角部分
# （主对角线以上的值）
mask= np.triu(np.ones_like(corrHour, dtype=bool))

# 发散色板
cmap= sns.diverging_palette(200, 20, as_cmap=True)

# 对角线相关热力图，通过设置渐变中心值
# 为相关指数的近似均值（0.7）进行配置，
# 该值是手动计算的
g= sns.heatmap(corrHour, mask=mask, cmap=cmap, vmax=1.0,
               center=0.7, square=True, linewidths=.5,
               cbar_kws={"shrink": .5})

g.yaxis.set_tick_params(labelsize=8, rotation='auto')
g.set(xlabel='Hour of day', ylabel='Hour of day')
```

我们通过关联*月份*而非小时来重复此过程。月份是先前生成的数据框**bikes_corr**的行，我们需要它们作为列，因此我们计算**转置**。然后我们以相同的方式继续。

```
bikes_corrT= bikes_corr.T
corrMonth= bikes_corrT.corr()
```

| | 0 | 1 | 2 | ... | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|
| 0 | 1.000000 | 0.992954 | 0.949250 | ... | 0.944543 | 0.973583 | 0.965773 |
| 1 | 0.992954 | 1.000000 | 0.967423 | ... | 0.954703 | 0.978279 | 0.964437 |
| 2 | 0.949250 | 0.967423 | 1.000000 | ... | 0.971824 | 0.976873 | 0.964857 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 9 | 0.944543 | 0.954703 | 0.971824 | ... | 1.000000 | 0.970778 | 0.964352 |
| 10 | 0.973583 | 0.978279 | 0.976873 | ... | 0.970778 | 1.000000 | 0.984198 |
| 11 | 0.965773 | 0.964437 | 0.964857 | ... | 0.964352 | 0.984198 | 1.000000 |

现在相关矩阵是12×12的，我们可以生成对角线相关热力图。图13.6展示了结果，结果仍需稍作改进，月份显示为0到11，如果y轴上的顺序反转会更好，这些都是小调整。

![](img/f55a40b4f225930378277f4325652a27_213_0.png)

图13.6 对角线相关热力图，柏林被盗自行车，月份间的相关性。

```
mask= np.triu(np.ones_like(corrT, dtype=bool))

cmap= sns.diverging_palette(200, 20, as_cmap=True)

sns.heatmap(corrMonth, mask=mask, cmap=cmap, vmax=1.0,
            center=0.94, square=True, linewidths=.5,
            cbar_kws={"shrink": .5})
```

##### 13.4.3 散点图热力图

Seaborn为相关矩阵提供了另一种有趣的可视化，同样作为传统图形的巧妙变体。其思想是使用*散点图作为热力图*来表示相关矩阵，并因此得名*散点图热力图*。

对于示例，我们使用函数`relplot()`，这是支持散点图的分面绘图通用函数。我们想要实现的逻辑是模仿热力图，因此它应该看起来是矩形的（不像对角线相关热力图那样是三角形的），散点图标记作为热力图的图块。

这种图形需要精心制作，因为它是一种图形类型对另一种图形类型的特殊模拟，以获得引人注目且特别愉悦的视觉效果。让我们深入细节。作为散点图，参考格式是*长*格式，而不是热力图的宽格式，因此我们需要将先前的相关矩阵转换为长格式。我们使用数据框*corrHour*，其中包含一天中各小时之间的相关性。

```
corrHour_Long= corrHour.stack().reset_index(name="correlation")
```

| | level_0 | level_1 | correlation |
|---|---|---|---|
| 0 | 0 | 0 | 1.000000 |
| 1 | 0 | 1 | 0.571533 |
| 2 | 0 | 2 | 0.512906 |
| 3 | 0 | 3 | 0.446323 |
| 4 | 0 | 4 | 0.279243 |
| ... | ... | ... | ... |
| 571 | 23 | 19 | 0.555608 |
| 572 | 23 | 20 | 0.682778 |
| 573 | 23 | 21 | 0.731613 |
| 574 | 23 | 22 | 0.811389 |
| 575 | 23 | 23 | 1.000000 |

*level_0*和*level_1*列的值组合对应于相关矩阵的所有元素，而*correlation*列包含相关指数。使用这种形式的数据框，我们可以模仿热力图。指令`g.ax.invert_yaxis()`可以反转y轴上的顺序，以便使笛卡尔坐标轴的通常刻度都从原点开始递增。脚本末尾的构造`for_artist in g.legend.legendHandles`是一个小调整，它允许图例中的标记具有彩色边框，如图中所示。脚本包含一些内联注释以指导理解。图13.7展示了结果。

```
sns.set(style="white")

# 自定义发散色板
ccolor=sns.diverging_palette(20, 220, l=55, s=90, center="light",
                           n=4, as_cmap=True)
```

## 13 相关图形与聚类图

![](img/f55a40b4f225930378277f4325652a27_215_0.png)

图13.7 散点图热力图，柏林被盗自行车（2021–2022），小时之间的相关性（建议查看在线补充材料中该图的彩色版本，以获得对多种色调的最佳观察）。

```
# 通过改变大小绘制散点图标记
# edgecolor是标记的边框
g = sns.relplot(
    data=corr_Long,
    x="level_0", y="level_1", hue="correlation", size="correlation",
    palette=ccolor, edgecolor="0.1",
    height=8, sizes=(50, 250), size_norm=(.50, 1.0),
)

# 反转y轴
g.ax.invert_yaxis()

# 样式选项
g.set(xlabel="", ylabel="", aspect="equal")
g.despine(left=True, bottom=True)
```

```
g.ax.xaxis.set_ticks(np.arange(0, 23, 1))
g.ax.yaxis.set_ticks(np.arange(0, 23, 1))
g.ax.margins(.02)

# 在图例键中设置边框，如同散点图标记一样
for artist in g.legend.legendHandles:
    artist.set_edgecolor(".1")
g.tight_layout()
```

## 第二部分

## 使用Altair进行交互式图形

使用*Altair*，一个基于Python的图形库，我们进入了*交互式图形*的领域，这些图形以HTML或JSON对象的形式呈现（也提供其他格式）。我们仍将看到一些静态图形，类似于本书第一部分中介绍的图形，因为我们需要它们作为交互式图形的构建模块，然而，现在的主要兴趣点不在于它们本身，而在于支持这些视觉对象与观察者执行的操作之间交互性的逻辑和机制。因此，图形变得对用户的选择有响应，它们通过用户的输入动态适应，这些输入可以采取不同的形式，如鼠标点击和悬停，或触摸板/触摸屏上的手势。

这种新颖性不是对静态图形的小改进；相反，它是一种真正的视角转变。虽然静态图形仍然植根于传统的图表和示意图，但对某些人来说，这些根源可能看起来很遥远。交互式图形，作为反应性和动态的，迎合了网络并提供了完全不同的用户体验。它不再仅仅是向被动观察者传达信息的视觉语言，而是视觉对象与主动观察者之间的交互关联，涉及从数据可视化项目开始就应想象、设计和开发的操作与响应。交互性不仅仅是静态对象的附加功能；它是这些动态视觉对象的本质。另一个重要的区别是，对于交互式图形，与印刷表示的联系不再存在，或者极其微弱。在纸上，我们只能复制交互式图形的一些截图，这是对真实体验的拙劣近似。同样，这种差异不应被低估，它们确实是用于数字消费的产物，而非用于纸张。因此，考虑Altair不仅仅是学习另一个花哨图形工具的练习，而是

## 14 Altair 交互式图表

### 数据集

*游客/访客抵达与旅游支出*，联合国开放数据 (http://data.un.org/)。不同国家和年份的游客抵达人数与支出数据。
*版权*：“UNdata网站上提供的所有数据和元数据均可免费获取，并可自由复制、复制和进一步分发，前提是引用UNdata作为参考来源。”（使用条款和条件，http://data.un.org/Host.aspx?Content=UNdataUse）。
*统计用标准国家或地区代码（M49）*，来自联合国统计司。国家的官方名称、代码和信息 (https://unstats.un.org/unsd/methodology/m49/overview/)。
*版权*：公共领域
*海上犯罪：全球海事海盗袭击数据库（1993–2020）*。关于1993年1月至2020年12月期间海上海盗袭击的数据。
*来源*：Benden, P., Feng, A., Howell, C., & Dalla Riva, G. V. (2021). «Crime at Sea: A Global Database of Maritime Pirate Attacks (1993–2020)». *Journal of Open Humanities Data*, 7, 19. DOI: http://doi.org/10.5334/johd.39
*版权*：知识共享署名-相同方式共享 4.0 国际许可协议 (CC BY-SA 4.0)。 (https://openhumanitiesdata.metajnl.com/article/10.5334/johd.39/, https://creativecommons.org/licenses/by-sa/4.0/)
*全球货物装载量*，来自联合国贸易和发展会议（UNCTAD STAT）。关于海运货物（十亿吨）的数据（统计手册 2022）(https://unctadstat.unctad.org/EN/Index.html)。
*版权*：知识共享署名 3.0 政府间组织 (CC BY 3.0 IGO) (https://unctadstat.unctad.org/UnctadStatMetadata/Documentation/UNCTAD_CreativeCommonsLicense3.0_IGO_EN.pdf, https://creativecommons.org/licenses/by/3.0/igo/)

*R与Python数据可视化*，第一版。Marco Cremonini。
© 2025 John Wiley & Sons, Inc. 由 John Wiley & Sons, Inc. 于2025年出版。
配套网站：www.wiley.com/go/Cremonini/DataVisualization1e

2007 – 2022年各州时点估计数据，来自美国住房和城市发展部。关于2007年至2022年国家和州级无家可归者人数的数据 (https://www.hudexchange.info/resource/3031/pit-and-hic-data-since-2007/)。

版权：CC0 1.0 通用 (CC0 1.0) 公共领域贡献。 (https://www.hudexchange.info/about/, https://creativecommons.org/publicdomain/zero/1.0/)

#### 14.1 散点图

我们从连续变量的基本图表类型——*散点图*及其重要变体*折线图*开始，Altair显然支持这些图表，以及现代数据可视化库预期提供的许多其他图表类型。

Altair的一个重要技术方面需要立即了解：它对可使用的本地数据量存在*标准限制*。默认阈值将*数据集限制在最多5000行*。该阈值是可配置的，可以更改，但理解这种限制的原因很重要，如果一个人习惯了像ggplot和Seaborn这样的静态图形库，这种限制初看起来似乎难以理解。5000行的数据集意味着一个小数据集，开放数据很容易就有数万行，而数百万行的数据集也并不少见。那么，为什么Altair中会有这么低的阈值呢？

原因在于Altair图表的交互性质。静态图表只是一张图片，里面没有数据。但交互式数据是一个动态对象，当观察者与之交互时，它应该重新配置自身，为此它必须拥有数据。因此，如果数据是本地的，这意味着它们存储在Altair对象*内部*，这也意味着数据越多，Altair对象（HTML或JSON）的大小就越大，存储、访问或传输它就越困难。我们将在本章后面看到一个例子。这就是为什么对本地数据设置阈值是方便的，如果你愿意可以更改，但要意识到可能的后果。当然，有一个替代方案：较大的数据集应该由Altair对象*远程访问*，而不是将所有数据存储为本地数据。这是建议的解决方案：将数据放在可在线访问的位置并配置URL。它可以是GitHub、在线存储库或其他你自己的东西，你甚至可以使用Altair处理最大的数据集。在示例中，我们使用最简单的本地读取数据的解决方案，官方Altair文档提供了有关更改默认阈值和配置远程数据访问的信息。

##### 14.1.1 静态图表

我们使用来自联合国（UN）的数据集*游客/访客抵达与旅游支出*。列*Value*使用逗号作为千位分隔符，因此，为了正确读取它，必须指定属性`thousands`，因为默认情况下没有分隔符，值将被解释为字母数字。

```python
import numpy as np
import pandas as pd
import altair as alt
```

```python
df= pd.read_csv("datasets/UN/SYB65_176_202209_Tourist-Visitors Arrival and Expenditure.csv",
    thousands=',')
```

| Region/Country/Area | Country | Year | Series | Tourism arrivals series type | Value |
|---|---|---|---|---|---|
| 4 | Afghanistan | 2010 | Tourism expenditure | NaN | 147 |
| 4 | Afghanistan | 2018 | Tourism expenditure | NaN | 50 |
| 4 | Afghanistan | 2019 | Tourism expenditure | NaN | 85 |
| 4 | Afghanistan | 2020 | Tourism expenditure | NaN | 75 |
| 8 | Albania | 2010 | Tourist/visitor arrivals | TF | 2191 |
| ... | ... | ... | ... | ... | ... |

数据框应为散点图可视化做好准备。行混合了两个系列，一个用于支出，另一个用于抵达人数，我们通过将列*Series*转换为宽格式来分离它们，使其成为一列货币值（百万美元）和另一列游客数量（千人）。然后，我们添加一个新列*Per_capita_Exp(x1000)*，其中包含游客的人均支出（千美元），这是一个相对信息，可用于比较不同国家，而绝对值则无法做到这一点。

```python
df1= df.pivot(index= ['Country','Year'], columns= 'Series',
              values= 'Value').reset_index()

df1.columns= ['Country','Year','Expenditure','Arrivals']
df1["Per_capita_Exp(x1000)"]= (df1.Expenditure/df1.Arrivals).round(3)
```

| | Country | Year | Expenditure | Arrivals | Per_capita_Exp (x1000) |
|---|---|---|---|---|---|
| 0 | Afghanistan | 2010 | 147.0 | NaN | NaN |
| 1 | Afghanistan | 2018 | 50.0 | NaN | NaN |
| 2 | Afghanistan | 2019 | 85.0 | NaN | NaN |
| 3 | Afghanistan | 2020 | 75.0 | NaN | NaN |
| 4 | Albania | 1995 | 70.0 | NaN | NaN |
| ... | ... | ... | ... | ... | ... |
| 1229 | Zimbabwe | 2005 | 99.0 | 1559.0 | 0.064 |
| 1230 | Zimbabwe | 2010 | 135.0 | 2239.0 | 0.060 |
| 1231 | Zimbabwe | 2018 | 191.0 | 2580.0 | 0.074 |
| 1232 | Zimbabwe | 2019 | 285.0 | 2294.0 | 0.124 |
| 1233 | Zimbabwe | 2020 | 66.0 | 639.0 | 0.103 |

首先，我们省略支出或抵达人数中存在缺失值的行，这些行对图表没有意义。更简单的方法是省略人均支出列中存在缺失值的行，但关于逻辑条件组合的小提醒可能有用。

```python
df2= df1[ ~((df1.Expenditure.isna()) | (df1.Arrivals.isna())) ]
```

现在，我们创建散点图，并为坐标轴、图例、调色板、主题等添加一些样式选项。Altair中的变量可以用其类型进行注释，可以使用属性`type`的扩展形式，也可以使用表示类型的首字母大写形式，`Q`表示*定量*（即数值变量），`O`表示*定序*（即分类变量），以及其他我们将看到的类型。并非总是需要指定数据类型，这里我们为了完整性而使用它。从下面的例子中，读者可以尝试有选择地移除数据类型规范，以了解哪些地方不需要指定，哪些地方不指定会改变结果。

让我们一次考虑一个元素，从使用函数`alt.Chart()`定义Altair图表的通用定义开始。数据框是第一个属性，在我们的例子中是`df2`。与ggplot进行类比，此操作相当于`ggplot()`函数。

现在，我们应该定义我们希望生成的特定图表类型。在这种情况下，它是散点图，所以我们使用函数`mark_circle()`，应用于之前创建的Altair图表对象，然后我们可以指定标记的特征，例如它们的大小（属性`size`）或透明度（属性`opacity`）。

图形元素的规范，例如标记特征，可以通过不同的方式完成。它可以*局部*于特定函数

## 14 Altair 交互式图表

（例如，`mark_circle()`）在本例中仅应用于该函数生成的标记，它也可以是*全局*的，即应用于图表对象时对所有图形元素有效（例如，`p1.configure_mark(opacity=0.5, size=80)`），或者可以位于*编码*中，我们稍后会介绍（例如，`opacity=alt.value(0.5), size= alt.value(80)`）。这里，我们是在局部指定大小和透明度。

```
p1 = alt.Chart(df2)
p1.mark_circle(size=80, opacity=0.7)
```

这两条指令也可以合并书写。

```
alt.Chart(df2).mark_circle(size=80, opacity=0.7)
```

现在我们来考虑*编码*，它通过 `encode()` 函数定义，是为图形元素（如笛卡尔坐标轴的变量、颜色、大小等）定义属性的通用方式（换句话说，是图形语法中美学属性的定义）。在编码中，我们通过属性（`x` 和 `y`）和数据类型（函数 `X()` 和 `Y()`）指定 *x* 和 *y* 轴的变量，通过函数 `Axes()` 的属性 `axis` 和 `title` 指定标题，以及通过函数 `Scale()` 的属性 `scale` 和 `padding` 指定内边距。对于数据类型，我们展示了紧凑形式（例如，`'Arrivals:Q'`）和扩展形式（例如，`'Expenditure', type='quantitative'`）。

```
alt.Chart(df2).mark_circle(size=80, opacity=0.7).encode(

# 为 x 和 y 轴定义标题，为 y 轴定义内边距，
# 即标记与坐标轴的距离

    x= alt.X('Arrivals:Q',
             axis= alt.Axis(title='Arrivals (thousands)')),

    y= alt.Y('Expenditure',
             type= 'quantitative',
             axis= alt.Axis(title='Expenditure (millions $)'),
             scale= alt.Scale(padding=1)),
```

最后，我们添加第三个变量（*Year*），它与*颜色*美学相关联（属性 `color` 和函数 `Color()`）；要指定调色板，我们再次使用函数 `Scale()`；图例通过属性 `legend` 和函数 `Legend()` 放置在图形顶部。凭借本书第一部分获得的 ggplot 知识，Altair 的语法应该看起来很熟悉。图 14.1 展示了本例的 Altair 散点图。

```
    color= alt.Color('Year:O',
                     scale= alt.Scale(scheme='viridis'),
                     legend= alt.Legend(title="Years", orient="top")))
```

![](img/f55a40b4f225930378277f4325652a27_225_0.png)

图 14.1 Altair，带有颜色美学和样式选项的散点图。

通常，Altair 生成的图形质量极高，可以导出为多种格式：PNG/JPG、SVG、HTML 和 JSON。

###### 14.1.1.1 JSON 格式：数据组织

让我们通过将前面的图表保存为 JSON 文件并查看其内容来深入了解一些细节。以下代码片段是 JSON 数据结构的开头部分。JSON 遵循 Python *字典*规范，可以看到键 *mark* 和 *type*，其值为 *circle*，对应于 Altair 函数 `mark_circle()`，后面是局部属性 *opacity* 和 *size*，然后是 *encoding* 等等。它是 Altair 脚本的 JSON 等效形式。

```
"mark": {
    "type": "circle",
    "opacity": 0.7,
    "size": 80
}
```

```
},
"encoding": {
    "color": {
        "field": "Year",
        "legend": {
            "orient": "top",
            "title": "Years"
        },
    },
```

但是，如果我们向下查看 JSON 结构，会发现其他内容。

```
"datasets": {
    "data-afce4904be12f430c4cee42cfa3e79c6": [
        {
            "Country": "Albania",
            "Year": 2010,
            "Expenditure": 1778,
            "Arrivals": 2191,
            "Per_capita_Exp(x1000)": 0.812
        },
        {
            "Country": "Albania",
            "Year": 2018,
            "Expenditure": 2306,
            "Arrivals": 5340,
            "Per_capita_Exp(x1000)": 0.432
        },
        ...
```

这是用于绘制图形的完整数据框，如前所述，当本地访问时，它存储在 Altair 对象*内部*。如果我们生成 HTML 格式的交互式图形，情况也是如此，如果本地读取，其内部包含完整的数据框。这应该能让所有人相信，对本地访问的数据大小进行限制是一个明智的选择，可以随意配置，但要意识到可能的后果。

###### 14.1.1.2 图表对齐与变量类型

我们考虑通过为变量指定不同的数据类型，结果可能会如何变化。我们使用与*颜色*美学相关联的变量 *Year*，并添加一些新功能：如何对齐多个 Altair 图表以及如何指定它们的宽度和高度。具体来说，我们将看到：

- 使用函数 `alt.hconcat()` 进行*水平对齐*，使用函数 `alt.vconcat()` 进行*垂直对齐*。
- 使用方法和属性 *properties*（width= , height= ）指定*宽度*和*高度*。
- 定义一个基础图形，然后将其实例化为不同的图表。

我们首先将 Altair 图形赋值给对象 *base*，不完全指定图形，只指定将从其实例化的图形的共同特征。

```
base= alt.Chart(df2).mark_circle(size=80, opacity=0.7).encode(
    x= alt.X('Arrivals:Q',
              axis= alt.Axis(title='Arrivals (thousands)')),
    y= alt.Y('Expenditure',
              type='quantitative',
              axis= alt.Axis(title='Expenditure (millions $)'))

# 设置宽度和高度

).properties(
    width=150,
    height=150
)
```

此时，图形由对象 *base* 表示，但尚未可视化。现在，我们使用 *base* 定义三个不同的图形，每个图形都有一个不同的特征，在本例中，将是与标记颜色相关联的变量 *Year* 的不同数据类型（即*定量* (Q)、*有序* (O)、*名义* (N)，分别对应数值型、分类型和字母数字型）。最后，我们将在图 14.2 中水平对齐显示这三个图形。

```
# 水平对齐

alt.hconcat(
    base.encode(color='Year:Q').properties(title='quantitative'),
    base.encode(color='Year:O').properties(title='ordinal'),
    base.encode(color='Year:N').properties(title='nominal')
)
```

从结果可以明显看出，通过更改与*颜色*美学相关联的数据类型，调色板会自动更改以适应特定的数据类型。当数据为数值型时，它是连续调色板；当为分类型时，是带有顺序渐变的离散调色板；当为字母数字型时，是离散调色板。

##### 14.1.2 分面

我们介绍*分面*。对于分面可视化，正如我们已经知道的，我们应该指定一个变量，其唯一值将与分面相关联。在我们的示例中，我们使用 *Year*。我们还将图形函数从 *mark_circle()*

![](img/f55a40b4f225930378277f4325652a27_228_0.png)

**图 14.2** Altair，图表的水平对齐以及为变量 Year 分配不同数据类型带来的差异。

更改为 `mark_point()`，它仍然是散点图，但标记的形状从点变为环。通过方法 `facet`，我们指定变量 `Year` 和分面网格，在本例中使用属性 `columns` 指定为三列（要指定行数，有属性 `rows`）。图 14.3 展示了结果。

```
python
alt.Chart(df2
).mark_point(
    size=40,
    opacity=0.5
).encode(
    x= 'Arrivals:Q',
    y= 'Expenditure:Q'
).properties(
    width=150,
    height=150
).facet(
    facet= 'Year:O',
    columns=3 )
```

# Year

![](img/f55a40b4f225930378277f4325652a27_229_0.png)

图 14.3 Altair，分面可视化。

## 14.1.3 交互式图形

我们已经看到了一些包含基本元素和选项的静态图形示例。其他示例将在后续示例中介绍，现在是时候进入 Altair 库的真正核心：交互式图形。

###### 14.1.3.1 动态工具提示

我们回到第一个示例，并为其添加第一个交互元素：*动态工具提示*，这是一个内容框，当鼠标指针悬停在标记或其他与动态工具提示相关联的元素上时会弹出（通常 *tooltip* 和 *popup* 之间存在区别，前者在鼠标悬停在图形元素上时出现，后者需要用户单击元素，因此，这些 Altair 对象被正确地命名为工具提示）。

工具提示中显示的信息可以根据数据框变量进行配置。在示例中，对于每个标记，我们希望显示国家名称和人均旅游支出。工具提示是 Altair 图形的另一个美学属性，因此它们的配置可以在 *encoding* 中轻松完成，使用属性 *tooltip* 关联到变量列表，这些变量的值将显示在工具提示中。图 14.4a 和图 14.4b 展示了两个带有不同工具提示的截图。

```
alt.Chart(df2).mark_point(size=80, opacity=0.7).encode(
    x= alt.X('Arrivals',
              axis= alt.Axis(title='Arrivals (thousands)')),
    y= alt.Y('Expenditure',
              axis= alt.Axis(title='Expenditure (millions $)')),
    color= alt.Color('Year:O', scale= alt.Scale(scheme='viridis')),

# 工具提示规范
    tooltip= ['Country:N', 'Per_capita_Exp(x1000)']
)
```

这是交互式图形的第一个示例，其在纸上或静态格式中的呈现无法完整；只能展示一些截图。在所有情况下，本书中呈现的截图都经过选择，以便读者能够理解其实际功能。然而，为了获得更好、更完整的交互式图形体验，所有交互式图形均可在*附加在线材料*的 HTML 版本中获取。要可视化这些图形，您需要一个 JavaScript 前端，例如具有活动网络连接的 Jupyter Lab 或 Zeppelin 等笔记本环境（https://altair-viz.github.io/user_guide/display_frontends.html），或者可以将它们导入 Web 仪表板（本书第三部分将有更多介绍）。

## 14.1.3.2 交互式图例

我们添加了*交互式图例*，其中*图例的每个键都是一个活动元素，其选择会修改图形可视化*。在下面的示例中，用户需要点击图例键（即年份），只有对应于该年份的散点图标记才会被可视化。首先，应定义从图例中选择变量*Year*值的操作。实际上，这些图例元素将被转换为*单选按钮*，这是图形界面的典型小部件，它显示一个选项列表，每个选项关联一个按钮，其中只能选择一个按钮。在我们的例子中，选择图例上的单个键应对应于选择与该键相关的所有标记。例如，如果我们选择图例上的年份2010，则所有引用2010年的标记都应被选中。因此，我们需要一种能够在图形上选择多个元素的方法，这由函数`alt.selection_point()`提供（参见下面的*注释*），它实现了具有属性`fields`的数据点选择操作，并应通过属性`bind='legend'`连接到图例。

```
selection= alt.selection_point(fields=['Year'], bind='legend')
```

> **注释**

对于示例，我们使用Altair 4的新方法，它已弃用了一些以前的方法。具体来说，`alt.selection_multi()`和`alt.selection_single()`已被`alt.selection_point()`取代；`alt.selection(type='interval')`将被`alt.selection_interval()`取代；而`add_selection()`则被`add_params()`取代。

旧版本仍然有效，但由于已被弃用，它们将在Altair的未来版本中停止支持。然而，由于可以找到的许多Altair脚本示例都是基于旧函数的，因此值得了解它们可以轻松地适应新语法。

我们已经定义了选择标准并将其关联到图例。现在，我们需要指定图形和动态操作，这些操作将根据图例上的选择对其进行修改。*操作*代表选择执行后应完成的内容，例如，如果我们选择图例上的年份2012，图形上应该发生什么？在我们的例子中，我们希望所有与2012年相关的标记保持原始可见状态，而所有其他标记变得不可见或以某种方式变暗。那么，对于所选年份的标记，我们不会做任何事情；它们保持原样。我们需要修改其他标记。最简单的方法是调整*透明度*，使它们更淡或完全透明，或者管理颜色，例如将色调更改为中性、不显眼的色调，如浅灰色等。这里，我们使用属性`opacity`调整透明度。对于所选年份的标记，我们保持完整的颜色；对于其他年份的标记，我们设置高透明度。从技术上讲，这是一个逻辑上等同于*if-else*结构的条件，它有两种可能性：第一种是条件为真，第二种是条件为假。Altair函数是`alt.condition()`，逻辑条件由选择标准（变量`selection`）实现，这意味着如果年份在图例上被选中，则真和假的两种可能性是不同的透明度级别（即`alt.value(0.9)`，`alt.value(0.1)`）。

```
opacity= alt.condition(selection, alt.value(0.9), alt.value(0.1))
```

这样，编码中的美学`opacity`根据图例上的选择而变化。
第二个必要的步骤是指定交互式选择（由变量`selection`表示）与图形关联，这对于每个选择操作都是必需的。应使用方法`add_params(selection)`。以下是完整脚本。

```
selection= alt.selection_point(fields=['Year'], bind='legend')

chart= alt.Chart(df2).mark_circle(size=80, opacity=0.7).encode(
    x= alt.X('Arrivals',
             axis= alt.Axis(title='Arrivals (thousands)')),
    y= alt.Y('Expenditure',
             axis= alt.Axis(title='Expenditure (millions $)')),
    color= alt.Color('Year:O',
                     scale= alt.Scale(scheme='viridis')),
    tooltip= ['Country:N','Per_capita_Exp(x1000)'],

    opacity= alt.condition(selection, alt.value(0.9),
                           alt.value(0.1))
).add_params(
    selection
)
chart.show()
```

两个截图，图14.5a和图14.5b显示了通过改变图例选择，不同标记的透明度如何变化。

## 14.1.3.3 动态缩放

*动态缩放*是另一个交互式元素，允许在图形上放大和缩小，并用鼠标移动它。这与我们习惯于通过鼠标或触摸板手势在在线地图上使用的常见功能相同，滚动激活缩放，而点击和移动则移动图形。对于Altair图形，它可能特别有用，可以检查在标准缩放级别下难以评估的细节，例如当标记非常接近或出现重叠时。通过放大或缩小，*刻度*会动态重新计算，因此，例如，如果标准刻度以千为单位，通过放大可以查看以百或十为单位的刻度细节。在示例中，图14.6a和图14.6b的截图显示了两种情况，第一种已放大到以万为单位的到达量刻度，而第二种则缩小到以百万为单位的游客到达量刻度，并且图表已移动。

添加动态缩放非常容易，只需指定方法`interactive()`且不带任何属性即可。

```
selection= alt.selection_point(fields=['Year'], bind='legend')

alt.Chart(df2).mark_point(...
).add_params(
    selection
)

# 动态缩放
).interactive()
```

同样，动态缩放与分面可视化兼容。

## 14.1.3.4 鼠标悬停和上下文颜色变化

我们已经看到，通过鼠标悬停可以激活动态工具提示，但我们还可以做得更多，例如，我们可以激活标记的上下文颜色变化。具体来说，我们希望突出显示鼠标所在的标记，并同时使其他标记变暗。我们还可以将此操作与动态工具提示结合起来。逻辑与我们之前看到的交互式图例类似，某个操作（这里是鼠标悬停）应激活选择（在这种情况下是单个标记），并且该选择应在编码中用于动态改变图形的美学属性，再次是标记的颜色。与交互式图例情况的不同之处在于，在函数`selection_point()`中，选择通过属性`on='mouseover'`与鼠标悬停关联。在散点图定义中，我们仍然将美学颜色与条件关联（`color=alt.condition()`），在这种情况下，要修改的不是透明度，而是标记的色调，选中的标记为红色，其他标记为灰色。最后，选择应通过方法`add_params()`与图形关联。脚本显示了新元素，图14.7显示了结果。

```
hover= alt.selection_point(on='mouseover',
                        nearest=True, empty=False)

alt.Chart(df2).mark_point(...

    color= alt.condition(hover, alt.value('red'),
                        alt.value('gray'))
).add_params( selection
).interactive()
```

## 14.1.3.5 下拉菜单与单选按钮

下拉菜单和单选按钮是交互式界面的另外两种典型元素，同样可以添加到 Altair 图形中。第一个示例展示了一个包含年份列表的下拉菜单。其逻辑现在应该很熟悉了，因为它与我们之前看到的类似，只是具体的函数和方法有所变化。

在这里，我们首先使用 `alt.binding_select()` 函数定义下拉菜单，其中 `options` 属性指定了可选值的列表，`name` 属性对应于包含相应值（即年份）的数据框列名。与往常一样，这个定义应赋值给一个对象，这里是 `input_dropdown`。通过下拉菜单进行选择后，我们按照之前的示例动态更改图形可视化，现在同时修改透明度和颜色美学属性，从而将之前分别看到的效果结合起来。

```
input_dropdown= alt.binding_select(options=[1995,2005,2010,
                                        2018,2019,2020],
                                        name='Year')
```

对于选择操作，它使用 `fields` 属性指定包含待选择数据点的数据框列，该列与用于定义下拉菜单的列相同（即 `Year`），并通过 `bind` 属性连接到代表下拉菜单的变量。

```
selection= alt.selection_point(fields=['Year'],
                                        bind= input_dropdown)
```

编码部分的操作与之前讨论的类似。下面展示了完整的脚本，图 14.8 显示了结果。

```
# 下拉菜单定义
input_dropdown= alt.binding_select(options=[1995,2005,2010,
                                          2018,2019,2020],
                                name='Year')

# 选择
selection= alt.selection_point(fields=['Year'],
                              bind= input_dropdown)

# 操作
change_color= alt.condition(selection,
                            alt.Color('Year:N', legend=None),
                            alt.value('lightgray'))

change_opacity= alt.condition(selection,
                              alt.value(1.0), alt.value(0.3))

# 图形
alt.Chart(df2).mark_point(...
    color= change_color,
    opacity= change_opacity

).add_params( selection )
```

对于单选按钮，我们采用相同的方式，唯一的区别在于初始定义，现在使用 `alt.binding_radio()` 函数定义单选按钮。图 14.9 显示了结果。

```
input_dropdown= alt.binding_radio(options=[1995,2005,2010,
                                          2018,2019,2020],
                                name='Year')
```

## 14.1.3.6 使用刷选进行选择

通过 *刷选* 机制进行选择，我们增加了复杂性和交互性，因为现在我们不仅有一个需要动态调整的图形，还有一个包含文本值的表格。目标是允许在图形上选择一组标记，并同时在表格中仅显示与这些标记相关的值，*图形和表格这两个对象应在重新配置时保持协调*。我们逐步进行。首先，添加刷选机制，它允许在图形上绘制一个矩形，并用它来选择矩形内的所有标记。这是一种选择，其类型现在是区间（`alt.selection_interval`）。

```
brush= alt.selection_interval()
```

然后，定义图形，仍然是一个散点图（`mark_circle()`），并使用 `add_params()` 将刷选选择添加到其中。这仅在图形上提供了刷选机制。我们现在需要将表格与该选择同步，这意味着使用刷选操作的数据点选择应对应于要在表格中显示的数据框的行选择。我们逐步深入细节。

步骤 1. 变量 `ranked_text` 代表一个由单列组成的表格（`mark_text()`）：
- 行（y 轴）与行号（`'row_number:0'`）关联，但不显示（axis=None）。
- 行号是动态修改的（`transform_window`）。
- 表格值对应于在图形上使用刷选选择的数据点（`transform_filter`）。
- 为了可视化目的，显示的行数受到限制（示例中小于 15），使用 `transform_filter` 方法和 `datum.rank()` 函数。

步骤 2. 这代表了表格 *ranked_text* 的编码，它需要为要显示的表格列重复多次（请记住，每个表格只有一列）：
- 国家、到达人数和支出是我们要显示的三列。
- 为每一列指定了其宽度（`width` 属性）。

此时，从技术上讲，我们有三个单列表格，每个表格关联到不同的数据框列。

步骤 3. 我们指定三个单列表格的水平对齐，使其类似于一个包含三列的单个表格（`hconcat()` 函数），并保存到变量 *data* 中。

步骤 4. 最后，我们有图形对象 *plot* 和包含表格的 *data*，仍然缺少的是它们的可视化。我们希望它们并排显示，因此再次使用 `hconcat()` 函数。使用 `resolve_legend()` 可以修正图例位置，但这只是一个微小的细节。

以下是完整的脚本和图 14.10a 与图 14.10b 中的两个截图。

```
# 使用刷选进行选择
brush= alt.selection_interval(type='interval')

# 散点图
plot= alt.Chart(df2).mark_circle(size=80, opacity=0.7).encode(
    x= alt.X('Arrivals:Q',
              axis= alt.Axis(title='Arrivals (thousands)')),
    y= alt.Y('Expenditure',
              type= 'quantitative',
              axis= alt.Axis(title='Expenditure (millions $)')),

    color= alt.Color('Year:O',
                     scale= alt.Scale(scheme='viridis'),
                     legend= alt.Legend(title="Years",
                                       orient="top"))

).properties( width=300, height=300
).add_params( brush )

# 表格定义
ranked_text= alt.Chart(df2).mark_text().encode(
    y= alt.Y('row_number:O',axis=None)
).transform_window(
    row_number= 'row_number()'
).transform_filter(
    brush
).transform_window(
    rank= 'rank(row_number)'
).transform_filter(
    alt.datum.rank < 15
)
```

```
# 列编码
country= ranked_text.encode(text= 'Country:N'
).properties(width=150, title='Country')

arrivals= ranked_text.encode(text= 'Arrivals:N'
).properties(width=100, title='Arrivals')

expenditure= ranked_text.encode(text= 'Expenditure:N'
).properties(width=100, title='Expenditure')

# 表格可视化
data= alt.hconcat(country, arrivals, expenditure)

# 图形和表格可视化
alt.hconcat(plot, data
).resolve_legend( color="independent" )
```

这种类型的交互式图形很灵活，可以为每组数据点生成有趣的可视化。例如，使用刷选，我们可以选择到达人数大于某个阈值或人均支出小于另一个阈值的国家，等等，并查看相应的表格值。基本上，这是一种通过图形上的手势执行逻辑条件的方法。通过散点图的不同可视化，也可以实现其他选择标准。

然而，需要考虑一些限制。例如，我们可能希望添加动态缩放，以便在不同尺度上通过刷选进行选择。这是一个可以添加到脚本中的可能性，但会出现一个问题。缩放机制可能无法正常工作，因为 *相同的手势*（鼠标或触摸板上的）可能会关联到不同的操作：缩放和定义刷选区域。在这种情况下，其中一个操作需要重新映射到计算机上的不同手势。第二个限制是表格大小，因为它不会动态调整以适应显示文本的实际长度，而是脚本规范中的静态参数或默认设置。因此，大于预设列宽的文本将溢出表格，导致可视化质量下降。这个问题需要手动处理，要么将列宽配置得大于最大的文本值，要么缩短过长的文本值，或者两者兼而有之。另一种选择是使用 `vconcat()` 函数将图形和表格垂直对齐，这本身并不能解决问题，但可以为扩大表格提供更多空间。无论如何，都需要进行测试以找到合适的平衡点。

刷选机制的另一个有用案例研究是允许通过 *同步重新配置来在两个不同的图形中观察相同的数据点选择*。这是 Altair 支持的一个有趣可能性。以下示例展示了这种情况。我们有一个基础图形（对象 *plot*），没有变量与y轴的关联，以及两个条件：一个应用于美学属性*颜色*，另一个应用于*透明度*，两者都依赖于刷选（brush）选择。其逻辑与我们之前看到的类似：对于被选中的标记，颜色和透明度将保持不变；对于其他标记，则会发生变化。这是针对*基础*图形而言的。下一步是从基础图形（*plot1* 和 *plot2*）实例化两个特定的图形，每个图形都*关联一个不同的变量到y轴*。因此，它们是不同的图形。最后，它们应该被同步，使得在一个图形上进行刷选选择，也会对另一个图形的*相同数据点*产生重新配置。完整的脚本已给出，截图如图14.11a和图14.11b所示。

```python
# 刷选定义
brush = alt.selection_interval()

# 基础图形，缺少y轴
plot = alt.Chart(df2).mark_circle(size=80).encode(
    x=alt.X('Arrivals:Q',
             axis=alt.Axis(title='Arrivals (thousands)')),

    # 颜色和透明度的条件
    color=alt.condition(brush, 'Year:O', alt.value('lightblue'),
                        scale=alt.Scale(scheme='magma'),
                        legend=alt.Legend(title="Years",
                                          orient="top")),
    opacity=alt.condition(brush, alt.value(1.0), alt.value(0.3))

).properties(width=300, height=300
).add_params(brush)

# 图形：plot1的y轴关联到Expenditure
# plot2的y轴关联到Per_capita_Exp(x1000)
plot1 = plot.encode(
    y=alt.Y('Expenditure:Q',
             axis=alt.Axis(title='Expenditure (millions $)'),))

plot2 = plot.encode(
    y=alt.Y('Per_capita_Exp(x1000)',
             axis=alt.Axis(title='Per_capita Expenditure (thousands)'),))

alt.hconcat(plot1, plot2)
```

## 14.1.3.7 图形作为图例

Altair提供了一个有趣的可能性：*用交互式图形替换图例*。我们已经见过交互式图例，但其局限在于它们的工作方式类似于单选按钮，因此只能选择一个值。如果我们希望实现*多选*，这个巧妙的变通方法就能派上用场。其逻辑与我们刚刚看到的类似：两个图形同步，使得在一个图形上的选择会自动重新配置第二个图形。让我们从

![](img/f55a40b4f225930378277f4325652a27_246_0.png)

图14.11 (a) (左图) 刷选选择；(右图) 同步的图形，相同的数据点被着色。(b) (左图) 同步的图形，相同的数据点被着色；(右图) 刷选选择。

![](img/f55a40b4f225930378277f4325652a27_247_0.png)

开始，使用`selection_point()`在数据框列`Year`的值上定义一个多选，然后是基于选择改变标记颜色的常规条件。我们已经见过这个了。

```python
selection = alt.selection_point(fields=['Year'])

change_color = alt.condition(selection,
                             alt.Color('Year:O', legend=None,
                                       scale=alt.Scale(scheme='plasma')),
                             alt.value('lightgray'))
```

现在我们需要定义主图形和第二个充当图例的图形。主图形仍然是我们的散点图，其美学属性*颜色*与选择相关联。而模仿图例的图形可以定义为具有*矩形形状*，使用`mark_rect()`，并且只有y轴，没有x轴（技术上讲，它是一个单列的热力图）。y轴将关联到`Year`列以及改变颜色的条件。这个图形也关联了选择，以便重新配置其颜色。结果非常类似于一个实际的图例，并允许多选（通常使用大写键）。这样，我们就可以选择年份的所有组合。完整的脚本已给出，截图如图14.12a和图14.12b所示。

```python
# 主图形
plot = alt.Chart(df2).mark_point(size=80, opacity=0.7).encode(
    x=alt.X('Arrivals',
             axis=alt.Axis(title='Arrivals (thousands)')),
    y=alt.Y('Expenditure',
             axis=alt.Axis(title='Expenditure (millions $)')),
    color=change_color,
    tooltip=['Country:N', 'Per_capita_Exp(x1000)']
)

# 第二个图形作为图例，只定义了y轴
legend = alt.Chart(df2).mark_rect().encode(
    y=alt.Y('Year:O', axis=alt.Axis(orient='right')),
    color=change_color
).add_params(
    selection
)

# 可视化
plot | legend
```

需要注意两个图形是如何水平对齐的。符号`plot1 | plot2`对应于`hconcat(plot1, plot2)`，而`plot1 & plot2`对应于`vconcat(plot1, plot2)`用于垂直对齐。

## 14 Altair交互式绘图

![](img/f55a40b4f225930378277f4325652a27_249_0.png)

![](img/f55a40b4f225930378277f4325652a27_249_1.png)

图14.12 (a) 图形作为交互式图例，所有年份被选中。(b) 图形作为交互式图例，仅选中1995、2010和2020年，散点图被重新配置。

#### 14.2 折线图

##### 14.2.1 静态图形

我们现在来看Altair中的折线图以及可以引入的特殊交互操作。

首先，我们使用来自联合国的数据集*UNSD – Methodology*，其中包含官方名称、代码和地理信息。

```python
country = pd.read_csv("datasets/UN/UNSD – Methodology.csv", sep=';')
```

| Global Code | Region Name | Sub-region Name | Country or Area | M49 Code | ISO-alpha2 Code | ISO-alpha3 Code |
|---|---|---|---|---|---|---|
| 1 | Africa | Northern Africa | Algeria | 12 | DZ | DZA |
| 1 | Africa | Northern Africa | Egypt | 818 | EG | EGY |
| 1 | Africa | Northern Africa | Libya | 434 | LY | LBY |
| 1 | Africa | Northern Africa | Morocco | 504 | MA | MAR |
| 1 | Africa | Northern Africa | Sudan | 729 | SD | SDN |
| ... | ... | ... | ... | ... | ... | ... |

数据框需要为可视化做准备。数据整理操作在*附加在线材料 – Altair – 折线图：转换*中介绍。我们想展示关于各大洲（列*Region*）的折线图，涉及游客人均支出的平均值。我们进行聚合以获取均值并进行可视化。

```python
df2_ext = df1_ext.groupby(['Region Name', 'Year'])\
[['Expenditure', 'Arrivals', 'Per_capita_Exp(x1000)']].mean().\
round(3).reset_index()
```

| Region Name | Year | Expenditure | Arrivals | Per_capita_Exp (x1000) |
|---|---|---|---|---|
| Africa | 1995 | 332.054 | 504.133 | 0.816 |
| Africa | 2005 | 713.625 | 951.638 | 0.760 |
| Africa | 2010 | 1051.854 | 1339.542 | 0.792 |
| Africa | 2018 | 1318.022 | 1857.538 | 0.961 |
| Africa | 2019 | 1371.114 | 2047.057 | 0.909 |
| ... | ... | ... | ... | ... |

折线图与散点图类似，只是调用的函数不同，它是`mark_line()`。

## 14 Altair交互式绘图

```python
alt.Chart(df2_ext).mark_line().encode(
    x=alt.X('Year:O',
             axis=alt.Axis(title='Year')),
    y=alt.Y('Per_capita_Exp(x1000):Q',
             axis=alt.Axis(title='Mean Per_capita Expenditure
                            (thousands)')),
    color=alt.Color('Region Name:N',
                    scale=alt.Scale(scheme='magma'),
                    legend=alt.Legend(title="Regions", orient="bottom"))
).properties(width=300, height=300)
```

之前，我们使用了标准的*pandas*函数来聚合值并获取均值，但同样的操作也可以*直接在Altair图形中*通过属性`aggregate='mean'`完成。以下是使用原始*df1_ext*数据框并在Altair图形中进行聚合的脚本。

```python
alt.Chart(df1_ext).mark_line().encode(...

    y=alt.Y(field='Per_capita_Exp(x1000)',
             aggregate='mean',
             type='quantitative',
             axis=alt.Axis(title='Mean Per_capita Expenditure
                            (thousands $)')),
    ...
```

如果我们希望同时显示人均支出的平均值和总支出（`aggregate='sum'`），直接在Altair中定义它们会很方便。以下脚本将它们与总到达人数一起呈现。图14.13显示了对齐的图形。

```python
plot1 = alt.Chart(df1_ext).mark_line().encode(
    x=alt.X('Year:O', axis=alt.Axis(title='Year')),
    y=alt.Y(field='Per_capita_Exp(x1000)', aggregate='mean',
             type='quantitative',
             axis=alt.Axis(title='Mean Per_capita Expenditure
                            (thousands $)')),
    color=alt.Color('Region Name:N',
                    scale=alt.Scale(scheme='magma'),
                    legend=alt.Legend(title="Regions", orient="bottom"))
).properties(width=200, height=250)

plot2 = alt.Chart(df1_ext).mark_line().encode(
    x=alt.X('Year:O', axis=alt.Axis(title='Year')),
    y=alt.Y(field='Expenditure', aggregate='sum',
             type='quantitative',
             axis=alt.Axis(title='Total Expenditure (millions $)')),
    color=alt.Color('Region Name:N',
                    scale=alt.Scale(scheme='magma'))
).properties(width=200, height=250)
```

##### 14.2.2 交互式图形

###### 14.2.2.1 鼠标悬停时高亮显示线条

在交互式折线图的第一个示例中，我们添加了一个简单的视觉效果：*当鼠标悬停在线条上时，线条会高亮显示*。这个效果很简单，但要实现它，需要考虑一些微妙之处。首先，这个动作实际上不是由线条触发的，而是由标记点触发的，其机制与我们已经见过的散点图示例相同。这意味着需要引入一个散点图，与折线图一起，我们只需要让它对观察者不可见，但能被鼠标检测到。因此，使用 `mark_point` 或 `mark_circle` 函数，我们添加一个散点图，该散点图应叠加在折线图之上。以下是逻辑步骤：

-   1. 首先，我们定义选择标准，变量名为 *highlight*，它与鼠标悬停和数据框列 *Region Name* 相关联。
-   2. 折线图和散点图应共享相同的轴定义才能重叠，为此我们定义一个包含公共元素的 *base* 图，该图将被实例化为折线图和散点图，类似于我们在前面示例中已经完成的操作。
-   3. 最后，折线图和散点图从 *base* 图实例化。

为了更好地展示该技术的细节，我们创建了两个图形，*points1* 和 *points0*，它们仅在一个方面不同：一个的散点图标记不可见，另一个的标记可见。从技术上讲，在第一个图形中，散点图完全透明（`opacity=alt.value(0.0)`），标记用背景色填充（`fill='white'`）；而在第二个图形中，则没有透明度（`opacity=alt.value(1.0)`）。

我们还为线条添加了一个动作，其 *size* 是一个美学属性，会根据选择而变化：当 *未选中* 时（`~highlight`），它是标准的（`alt.value(1)`）；当 *选中* 时，它会变粗（`alt.value(3)`）。需要注意的一个细节是，逻辑条件检查的是线条是否 *未选中*。从逻辑上讲，也可以反过来，但需要考虑一个与初始值相关的技术细节：当没有进行选择时，使用的是第一个值，即对应 *True* 的值。通过检查线条是否未选中，初始值就是标准粗细（大小为1）。读者可以尝试反转条件（即 (highlight, alt.value(3), alt.value(1))），那么最初，会看到所有线条的粗细都是大小为3。

两个图形的叠加是通过加号 + 完成的（例如 lines + points1）。因此，使用 lines + points1 时，Altair 首先绘制线条，然后在其上叠加点。这就是为什么在折线图中指定大小，因为它首先被创建。如果我们反转顺序（即 points1 + lines），则需要相反的操作。对于第二个图形，我们同样使用 lines + points0，最后将两个绘图水平对齐。完整的脚本如下，图14.14展示了结果。

```python
# 与鼠标悬停关联的选择

highlight= alt.selection_interval(on='mouseover',
                fields=['Region Name'], nearest=True)

# 基础图，未设置特定图形

base= alt.Chart(df2_ext).encode(
    x= alt.X('Year:O', axis= alt.Axis(title='Year')),
    y= alt.Y('Per_capita_Exp(x1000):Q',
            axis= alt.Axis(title='Mean Per_capita Expenditure (thousands)')),
    color= alt.Color('Region Name:N',
                scale= alt.Scale(scheme='magma'),
                legend= alt.Legend(title="Regions",
                            orient="right")))

# 第一个散点图，点可见

points1= base.mark_point(fill='white').encode(
            opacity= alt.value(1)
).add_params( highlight )

# 第二个散点图，点不可见

points0= base.mark_point().encode(
            opacity= alt.value(0)
).add_params( highlight )

# 折线图
lines= base.mark_line().encode(
    size= alt.condition(~highlight, alt.value(1), alt.value(3))
).properties( width=300,height=300 )

# 图形叠加与对齐

(lines + points1) | (lines + points0)
```

###### 14.2.2.2 对齐的工具提示

我们想为折线图添加动态工具提示。对于散点图这很容易，但折线图提出了一个新的困难，因为我们想要获得的效果并不那么简单。我们不想只显示单条线的工具提示，这实际上只是叠加散点图上的一个点，这与简单地显示散点图是一样的。我们想要的是显示与x轴上某个坐标相对应的所有点的所有工具提示。例如，当鼠标悬停在图14.14中的某个点上时，假设是对应于2019年美洲地区的点，我们想要显示与2019年所有地区相关的所有工具提示，而不仅仅是美洲地区。这更复杂，需要一个巧妙的解决方案。

像之前一样，我们首先定义选择标准。新的想法是选择散点图的一个标记点，该标记点对观察者不可见（散点图完全透明），并与x轴上的坐标相关联，因此与特定的年份值相关联。这是显示该坐标所有其他工具提示的基础。然后，我们将折线图定义为静态图形。

```python
# 选择标准

selection= alt.selection_point(nearest=True,
                                on='mouseover',
                                fields=['Year'], empty=False)
```

```python
# 折线图

line= alt.Chart(df2_ext).mark_line().encode(
    x= alt.X('Year:O', axis =alt.Axis(title='Year')),
    y= alt.Y('Per_capita_Exp(x1000):Q',
             axis= alt.Axis(title='Mean Per_capita Expenditure (thousands)')),
    color= alt.Color('Region Name:N',
                     scale= alt.Scale(scheme='magma'),
                     legend= alt.Legend(title="Regions",
                                       orient="right")))
```

现在是巧妙的解决方案。第一个散点图应仅与x轴关联，不定义y轴，这将是一系列在x轴上水平对齐的点（且不可见）。我们将选择与这些点关联。为了更清楚地看到机制，可以通过将透明度从0改为1来临时使它们可见。

```python
points0= alt.Chart(df2_ext).mark_point().encode(
    x='Year:O',
    opacity= alt.value(0),
).add_params( selection )
```

*第二个散点图* 的标记点被可视化以获得更好的图形效果。我们可以通过使用折线图定义 `line.mark_point()` 来添加它，并为其关联一个改变透明度的条件：当鼠标悬停在 *x* 坐标（即某个年份）上时，没有透明度，线条上的标记点变得可见；否则，完全透明，标记点被隐藏。

```python
points1= line.mark_point().encode(
    opacity= alt.condition(selection,
        alt.value(1), alt.value(0)))
```

我们还希望在标记点变得可见时显示 *文本值*，代表相应标记点的值。同样，当鼠标悬停在一个标记点上时，我们希望显示具有相同 *x* 坐标的所有点的值。这与显示第二个散点图标记点的机制相同，因此再次使用折线图定义，现在作为 `line.mark_text()`。属性 `align`、`dx` 和 `dy` 调整文本相对于散点图点的位置。

```python
text= line.mark_text(align='right', dx=-5, dy=-7).encode(
    text= alt.condition(selection,
        'Per_capita_Exp(x1000):Q', alt.value(' ')))
```

我们想要引入的最后一个图形元素是 *垂直线*（函数 `mark_rule()`），它对应于点和文本值被可视化的 *x* 坐标。这一次，它不依赖于折线图，而只依赖于 *x* 坐标和鼠标悬停。函数 `transform_filter()` 与选择一起使用，以便在选择为真时可视化这条垂直线。

```python
rules= alt.Chart(df2_ext).mark_rule(color='gray').encode(
    x='Year:O'
).transform_filter( selection )
```

我们有了所有元素，这次图形的复杂程度明显高于之前的情况，因为我们需要组合一个折线图（对象 *line*）、一个带有不可见点以激活选择的散点图（对象 *points0*）、一个带有可见点和动态动作的第二个散点图（对象 *points1*）、带有动态动作的文本元素（对象 *text*）以及一条带有动态动作的垂直线（对象 *rules*）。为了将它们全部组合在一个图形中，我们需要显式使用图层，直接继承自图形语法，使用函数 `alt.layer()`。

```python
alt.layer(
    line, points0, points1, rules, text
).properties( width=300, height=500 )
```

这个解决方案的视觉效果可能因情况而异。特别是，当结果足够分离以便于清晰可读。相反，如果折线图中的线条彼此过于接近，文本标签就会重叠，导致几乎无法阅读，整体效果会显得混乱。图14.15a和图14.15b展示了两个x坐标设置的截图，使得文本标签能够被充分阅读；对于线条非常接近的年份，情况则并非如此。

![](img/f55a40b4f225930378277f4325652a27_258_0.png)

**图14.15** (a) 带有鼠标悬停和所有值协调可视化的折线图，以及对应年份的垂直线段（以2019年为例）。(b) 2018年的情况相同。

![](img/f55a40b4f225930378277f4325652a27_259_0.png)

此解决方案的一个可能替代方案是采用分面图，并且可以保持同步。

该解决方案与刚才看到的相同，但有一个重要细节：在所有图表中，数据在定义`alt.Chart()`函数时被省略（例如，`line=alt.Chart().mark_line().encode(...)`）。相反，它们在分面规范中全局定义，该规范将与图层定义连接，如以下代码片段所示。这样，我们将在每个分面中拥有一个区域，并且所有区域的动态机制都将被复制和同步，如图14.16所示。

```
alt.layer(line, points0, points1, rules, text).facet(
    column='Region Name', data=df2_ext)
```

#### 14.3 条形图

##### 14.3.1 静态图形

在散点图和折线图之后，我们考虑*条形图*，这是分类变量的典型图形类型。与之前一样，我们从静态定义开始，然后是交互组件。我们将介绍一些主要方面，完整列表请读者参阅Altair官方文档。作为数据，我们将使用数据集*《海上犯罪：全球海盗袭击数据库（1993-2020）》*。

```
df= pd.read_csv("datasets/Pirate_Attacks/pirate_attacks.csv")
```

| date | longitude | latitude | location_description | eez_country | vessel_name |
|---|---|---|---|---|---|
| 1993-01-02 | 116.9667 | 19.700000 | Hong Kong – Luzon – Hainan | TWN | Mv Cosmic Leader |
| 1993-01-04 | 116.0000 | 22.350000 | Hong Kong – Luzon – Hainan | CHN | Mv Tricolor Star III |
| 1993-01-06 | 115.2500 | 19.670000 | Hong Kong – Luzon – Hainan | TWN | Mv Arktis Star |
| 1993-01-08 | 124.5833 | 29.900000 | East China Sea | CHN | Ussurijsk |
| 1993-01-12 | 120.2667 | 18.133333 | Hong Kong – Luzon – Hainan | PHL | Mv Chennai Nirmai |

数据框需要进行一些转换才能用于可视化。我们根据年份和月份的袭击次数聚合数据，并执行一些其他简单的数据整理操作。

```
df['date']= pd.to_datetime(df['date'], format='%Y-%m-%d')
df['Year']= df['date'].dt.year
df['Month']= df['date'].dt.month

df1= df.groupby(['Year', 'Month'])[['date']].count().reset_index().rename(columns= {"date": "Attacks"})
```

![](img/f55a40b4f225930378277f4325652a27_261_0.png)

图14.16 带有鼠标悬停和所有分面中对应年份协调可视化的折线图（以2010年为例）。

| | Year | Month | Attacks |
|---|---|---|---|
| 0 | 1993 | 1 | 11 |
| 1 | 1993 | 2 | 13 |
| 2 | 1993 | 3 | 10 |
| 3 | 1993 | 4 | 13 |
| 4 | 1993 | 5 | 9 |
| ... | ... | ... | ... |
| 331 | 2020 | 8 | 8 |
| 332 | 2020 | 9 | 8 |
| 333 | 2020 | 10 | 18 |
| 334 | 2020 | 11 | 24 |
| 335 | 2020 | 12 | 16 |

Altair中用于条形图的函数是`mark_bar()`。以下示例展示了历年海盗袭击次数，并用一条水平线（函数`mark.rule()`）显示算术平均值（见图14.17）。

```
df2= df1.groupby('Year')[['Attacks']].sum().reset_index()

plot= alt.Chart(df2).mark_bar(fill='lightblue').encode(
    x='Year:O',
    y= alt.Y('Attacks:Q',
             axis= alt.Axis(title='Number of Pirate Attacks'))

stat= alt.Chart(df2).mark_rule(color='red', size=3).encode(
    y= 'mean(Attacks):Q')

(plot + stat).properties(width=600)
```

![](img/f55a40b4f225930378277f4325652a27_262_0.png)

**图14.17**（左）：带有算术平均值线段的条形图。

作为第二个基本示例，我们使用原始数据框$df1$和Altair原生的聚合功能（`aggregate='sum'`），然后通过交换轴定义将其水平绘制，并使用函数`mark_text()`在每个条形的末尾添加实际值信息，该函数与条形定义相关联。属性`text`的值是每月袭击次数的总和。图14.18展示了结果。

![](img/f55a40b4f225930378277f4325652a27_263_0.png)

**图14.18**（右）：水平方向的条形图并带有注释。

```
bars= alt.Chart(df1).mark_bar(fill='teal').encode(
    y= 'Year:O',
    x= alt.X(field='Attacks',
              aggregate='sum', type='quantitative',
              axis= alt.Axis(title='Number of Pirate Attacks')))

text= bars.mark_text( align='left', baseline='middle', dx=3
).encode( text='sum(Attacks)')

(bars + text).properties(height=450)
```

###### 14.3.1.1 发散条形图

发散条形图是传统条形图的一个重要变体，其具有正值和负值，导致条形朝向相反方向的典型配置。为了展示这种情况，我们需要构建一个包含正值和负值的数据框；在我们的案例中，可以通过计算连续年份之间海盗袭击次数的差异来实现。Python函数`shift(1)`允许复制一列的值并将其向下移动一个元素。这样，除了第一个元素外，我们将在两列中拥有某个月份和年份的海盗袭击次数值，以及前一个月的值（滞后列），这使得在另一个新列（示例中的`diff`）中计算连续月份的差异非常方便。

```
df1['lag'] = df1['Attacks'].shift(1)
df1['diff']= df1['lag']-df1['Attacks']

df1= df1.assign(Date = df1.Year.astype(str) + '-' + 
                        df1.Month.astype(str))
df1['Date']= pd.to_datetime(df1.Date,format='%Y-%m')
```

| | Year | Month | Attacks | lag | diff | Date |
|---|---|---|---|---|---|---|
| 0 | 1993 | 1 | 11 | NaN | NaN | 1993-01-01 |
| 1 | 1993 | 2 | 13 | 11.0 | -2.0 | 1993-02-01 |
| 2 | 1993 | 3 | 10 | 13.0 | 3.0 | 1993-03-01 |
| 3 | 1993 | 4 | 13 | 10.0 | -3.0 | 1993-04-01 |
| 4 | 1993 | 5 | 9 | 13.0 | 4.0 | 1993-05-01 |
| ... | ... | ... | ... | ... | ... | ... |
| 331 | 2020 | 8 | 8 | 9.0 | 1.0 | 2020-08-01 |
| 332 | 2020 | 9 | 8 | 8.0 | 0.0 | 2020-09-01 |
| 333 | 2020 | 10 | 18 | 8.0 | -10.0 | 2020-10-01 |
| 334 | 2020 | 11 | 24 | 18.0 | -6.0 | 2020-11-01 |
| 335 | 2020 | 12 | 16 | 24.0 | 8.0 | 2020-12-01 |

这样，我们就得到了一个包含正负月度变化的列。我们可以对年度变化做同样的处理，从而得到两个时间序列，可以作为发散条形图进行可视化。我们为正值和负值使用不同的颜色，除了不同的方向外，这将通过逻辑条件应用，其逻辑类似于前面示例中已经看到的。这里有一个区别，因为从逻辑上讲，我们应该检查*diff*列的值是否大于零，但从技术上讲，这个条件需要执行`alt.datum`方法（`alt.datum.diff >= 0`）。完整的脚本如下，图14.19展示了两个时间序列的发散条形图。

```
# 数据聚合
temp= df1.groupby('Year')[['diff']].sum().reset_index()

# 月度变化的发散条形图

plot1= alt.Chart(df1).mark_bar().encode(
    x= alt.X('Date:T', axis= alt.Axis(title=None)),
    y= alt.Y('diff:Q',
             axis= alt.Axis(title='Difference in Number of Pirate Attacks')),
    color= alt.condition(alt.datum.diff >= 0,
                        alt.value("black"), alt.value("orange"))
).properties(height=200,width=800, title='Monthly variations')

# 年度变化的发散条形图

plot2= alt.Chart(temp).mark_bar().encode(
    x= alt.X('Year:O', axis= alt.Axis(title=None,
                                      labels=False, ticks=True)),
    y= alt.Y('diff:Q',
             axis= alt.Axis(title='Difference in Number of Pirate Attacks')),
    color= alt.condition( alt.datum.diff >= 0,
                         alt.value("black"), alt.value("orange"))
).properties(height=200,width=800, title='Yearly variations')

# 垂直对齐
plot2 & plot1
```

###### 14.3.1.2 双刻度图

一个不同的变体，虽然并非条形图所特有，是两个不同的图表重叠的情况，*每个图表都有自己的刻度*。对于第二个图表，我们使用与全球海运相关的数据集*《全球装载货物》*，我们希望将其与海盗袭击数据进行对比，基于一个并非不合理的假设，即这两种现象可能以某种方式相关（记住，可视化并不能证明因果关系，最多只能为更深入的研究提供一个初步线索）。

## 14.3.1.3 堆叠条形图

使用条形图时，可以利用分类变量并为不同类别的数据着以不同颜色。典型的布局有两种：*堆叠条形图*（彩色条形相互堆叠，为每个分类值形成一个复合条形）和*分组条形图*（对于笛卡尔轴的每个分类值，都有一组彩色条形并排放置）。Altair 支持堆叠布局，但奇怪的是，它不支持分组布局。因此，我们只展示第一种情况。

我们仍然使用关于海盗袭击的数据集。它需要进行转换才能为可视化做好准备；由于篇幅原因，这些转换在*附加在线材料 – Altair – 堆叠条形图：转换*中单独介绍。结果是数据框 *df6*，它被用于可视化。颜色与国家名称（变量 *country name*）相关联（图 14.21）。

```
alt.Chart(df6).mark_bar().encode(
    x='Year:O',
    y=alt.Y('Attacks:Q',
            axis= alt.Axis(title='Number of pirate attacks')),

    color= alt.Color('country_name:N',
    scale=alt.Scale(scheme='plasma'),
    legend=alt.Legend(title="Countries",
    orient="right")))
```

## 14.3.1.4 排序条形图

作为静态条形图的最后一个特性，我们来看看如何根据一个定量变量对条形进行排序。数据集仍然是海盗袭击数据集。我们需要一个逻辑条件来选择一个值的子集（函数 `transform_filter`），这次是基于袭击次数（`alt.datum.Attacks > 50`）。我们希望每个代表一个国家的条形，按袭击次数排序。将为 y 轴指定属性 `sort='-x'`，这意味着国家（即 y 轴的值）应按袭击次数（即 x 轴的值）*降序*排序。我们还在每个条形的末尾添加了袭击次数的文本值，正如我们在前面的示例中使用函数 `mark_text()` 所看到的那样。数据框 `df5` 是*附加在线材料*中介绍的一些常见转换的结果（图 14.22）。

```
# Aggregation
data= df5.groupby('country_name')[['Attacks']].agg('sum').reset_index()

# Bar plot

plot= alt.Chart(data).mark_bar(
).encode(
    y= alt.Y('country_name:N',
              sort='-x',
              axis= alt.Axis(title="")),
    x= alt.X('Attacks:Q',
              axis= alt.Axis(title=
              'Number of pirate attacks (1993-2020)'))
).transform_filter(
    'datum.Attacks > 50')

# Textual values

text= plot.mark_text(
    align='left', dx=3,
    baseline='middle'
).encode( text='Attacks:Q')

plot + text
```

图 14.22 带有排序条形和注释的条形图。

##### 14.3.2 交互式图形

###### 14.3.2.1 同步条形图

我们开始介绍条形图的交互特性，首先看一个交互性可能提供原本不易获得的可能性的案例。我们使用刚刚看到的两个静态条形图：*堆叠条形图*，它能以紧凑形式呈现许多细节，但当元素数量增加时，会变得越来越难以阅读；以及*排序条形图*，相反，它易于阅读，但如果条形数量有限，可能会缺乏细节。我们可以让它们*相互交互和同步*，这样在一个条形图上选择一个或多个元素，就能自动看到另一个条形图中对应的元素。这可能特别有用，例如，我们可以在排序条形图中选择一些国家（这是一个简单的操作，因为国家名称被明确列出），并查看这些国家在堆叠条形图中的位置，在那里通过查看颜色比例尺图例可能不太容易识别一个国家。反之亦然，我们想知道堆叠条形图中的某个国家是哪个，如果色调相似，颜色图例可能难以解释，而信息在排序条形图中可能很容易看到。

为了实现这个特性，我们采用与之前在散点图中看到的类似方法。我们首先使用函数 `alt.selection_point()` 基于国家名称定义一个多选。然后，我们定义改变条形颜色的条件，使选中的条形具有完整的颜色，而其他条形则为中性色调。两个条形图的条件将不同（*change_color1* 和 *change_color2*）：在排序条形图中，条形具有统一的颜色，而在堆叠条形图中，颜色是与国家名称相关的美学属性。最后，我们希望交互性是*双向的*，这意味着初始的手动选择可以在两个图表中进行。数据框 *df5* 与上一节使用的相同，是通过*附加在线材料*中介绍的常见转换得出的。图 14.23a 和图 14.23b 显示了两个截图，一个没有多选，一个有多选。结果很有趣，因为它允许所有国家的组合。

```
data= df5.groupby('country_name')[['Attacks']].agg('sum').reset_index()

# Multiple selection based on country names

selection= alt.selection_point(fields=['country_name'])

# Conditions for changing color of bars

change_color1= alt.condition(selection,
                             alt.value('teal'), alt.value('lightgray'))

change_color2= alt.condition(selection,
                             alt.Color('country_name:N'),
                             alt.value('lightgray'))

# Sorted bar plot, it shows the 40 countries with more pirate attacks

bar_ordered= alt.Chart(data).mark_bar().encode(
    y= alt.Y('country_name:N', sort='-x',
              axis= alt.Axis(title='')),
    x= alt.X('Attacks:Q',
              axis= alt.Axis(title='Number of pirate attacks (1993-2020)')),
    color= change_color1,
).transform_filter('datum.Attacks > 40'
).add_params( selection )

# Stacked bar plot, all countries with more than 10 attacks
```

###### 14.3.2.2 带滑块的条形图

我们引入来自美国住房和城市发展部的关于*2007年至2022年美国无家可归者——按州划分的时点估计*数据集，并选取每年调查的总量。与往常一样，需要进行一些常见的数据整理操作来准备用于可视化的数据框（即 `df_hl1`）。这些操作在*附加在线材料 – Altair – 带滑块的条形图 1：数据转换*中介绍。

让我们考虑一个*带滑块的条形图*的简单示例。*滑块*是一种允许选择值范围的图形元素，如果最小步长不够小，通常无法精确选择，但它仍然是一个流行且便捷的交互式选择和更改范围的小部件。我们需要使用函数 `alt.binding_range()` 将滑块对象定义为与一个范围关联，通过设置比例尺的最小值和最大值以及滑块的步长（即与滑块移动相关联的最小增量）。之后，我们定义一个基础图（对象 `base`）来实例化最终的条形图。它将只是一个与数据和关于年份范围的滑块选择相关联的 Altair *Chart*。接下来，添加颜色比例尺的定义。

```
# 滑块定义和选择标准

slider= alt.binding_range(min=2015, max=2022, step=1)

select_year= alt.selection_point(name='Year', fields=['Year'],
                                bind= slider, init={'Year': 2022})

# 带数据和选择的基础图

base= alt.Chart(df_hl1).add_params(
    select_year
).transform_filter(
    select_year
).properties(
    width=250
)

# 颜色比例尺
```

```
color_scale = alt.Scale(domain=['Overall Homeless','Male',
                                'Female','Transgender','Not_S_M_F'],
                        range=['gray','gold', 'darkgreen',
                               'blue','magenta'])
```

有了这些元素，我们可以定义四个最终的图表，它们将响应通过滑块进行的交互式选择。对于所有图表，类别 *Overall Homeless* 从数据中省略（`alt.datum.Category != 'Overall Homeless'`），因为它是所有值的总和，在可视化中相对于单个类别的比例尺会过大，产生不良的视觉效果。各个图表从 *base* 图派生：图表 *left* 和 *right* 是条形图（函数 `mark_bar()`），而 *middle1* 和 *middle2* 是文本表格（函数 `mark_text()`）。*left* 图中的条形使用函数 `alt.SortOrder()` 排序。通过滑块，选择一个年份范围，条形图和表格都会自动更新。最后，将四个图表对齐在一起。图 14.24 显示了选择某个年份范围后的结果。

```
# 左右条形图

left= base.transform_filter(
    alt.datum.Category != 'Overall Homeless'
).encode(
    y= alt.Y('Category:N', axis=None),
    x= alt.X('Value:Q', title='Population',
             sort=alt.SortOrder('descending')),
    color= alt.Color('Category:N', scale=color_scale,
                     legend=None)
).mark_bar().properties(height=150,title='Gender')

right= base.transform_filter(
    alt.datum.Category == 'Overall Homeless'
).encode(
    y= alt.Y('Category:N', axis=None),
    x= alt.X('Value:Q', title='Population'),
    color= alt.Color('Category:N', scale=color_scale, legend=None)
).mark_bar().properties(height=50, title='Overall Homeless')
```

```
# 文本表格 middle1 和 middle2

middle1= base.transform_filter(
    alt.datum.Category != 'Overall Homeless'
).encode(
    y= alt.Y('Category:N', axis=None),
    text= alt.Text('Category:N'),
).mark_text().properties(height=150,width=100)
```

```
middle2= base.transform_filter(
    alt.datum.Category == 'Overall Homeless'
).encode(
    y= alt.Y('Category:N', axis=None),
    text= alt.Text('Category:N'),
).mark_text().properties(height=50,width=100)
```

```
alt.concat(left, middle1, middle2, right, spacing=5)
```

这是一个非常基础的例子；我们进一步阐述以展示更多细节并提升美学质量。我们仍然使用相同的机制，但现在我们分别考虑美国各州以及人口统计中使用的种族类别。同样，数据框（即 *df_hl2*）需要一些常见的转换，这些转换在*附加在线材料 – 带滑块的条形图 2：数据转换*中展示。在我们的案例中，我们希望展示与白人相关的统计数据，并与黑人和西班牙裔/拉丁裔的统计数据进行比较。我们将图表垂直定向，类似于发散条形图，以获得紧凑的可视化效果。我们还注意了一些样式元素，例如中间带有州代码的图表的透明边框。有一个小细节需要考虑：美属萨摩亚（AS）和北马里亚纳群岛（MP）的属地没有数值，因此我们省略了它们。图 14.25a 和图 14.25b 显示了 2022 年和 2021 年的两个截图。

```
df_hl2= df_hl2[(df_hl2.State!="AS") & (df_hl2.State!="MP") &
             (df_hl2.State!="Total")]
```

```
# 滑块、选择和颜色比例尺

slider= alt.binding_range(min=2015, max=2022, step=1)

select_year= alt.selection_point(name='Year', fields=['Year'],
                                bind=slider, init={'Year': 2022})

color_scale= alt.Scale(domain=['White','Black', 'Lat/Hisp'],
                       range=['darkred','#2f89de','gold'])
```

# 2015-2022年美国各州和岛屿领地的白人、黑人和拉丁裔/西班牙裔无家可归者

```
# 基础图

base= alt.Chart(df_hl2).add_params( select_year
).transform_filter( select_year
).properties( height=250 )

# 用于白人的上方条形图
barplot_bottom= base.transform_filter(
                    alt.datum.Category == 'White').encode(
    x= alt.X('State:N', axis=None),
    y= alt.Y('Value:Q', title='White',
             sort= alt.SortOrder('descending'),
             scale= alt.Scale(domain=(0, 120000))),
    color= alt.Color('Category:N',
             scale= color_scale, legend=None)
).mark_bar()

# 中间带有美国州代码的文本表格

middle= base.encode(
    x= alt.X('State:N', axis=None),
    text= alt.Text('State:N'),
).mark_text().properties( height=20 )

# 用于黑人和西班牙裔/拉丁裔的下方条形图

barplot_top= base.transform_filter(
                (alt.datum.Category == 'Black') |
                (alt.datum.Category == 'Lat/Hisp')
).encode(
    x= alt.X('State:N', axis=None),
    y= alt.Y('Value:Q', title='Black & Latin/Hispanic',
             scale= alt.Scale(domain=(0, 120000))),
    color= alt.Color('Category:N', scale=color_scale,
             legend= alt.Legend(title=None, orient="top"))
).mark_bar()

# 图表对齐

alt.vconcat(barplot_top, middle, barplot_bottom ,
            spacing=5).configure_view( stroke='transparent'
).properties(title='White, Black, and Latino/Hispanic
              Homeless 2015-2022, US states and insular territories')
```

一个可能的扩展是包含美国住房和城市发展部定义的所有种族类别。这将使保持良好的可读性变得更加困难，因为美国各州之间的相对差异会增加；这将是一个创造性思考和测试可能解决方案的有用练习。

#### 14.4 气泡图

##### 14.4.1 交互式图形

###### 14.4.1.1 带滑块的气泡图

一种既有效又赏心悦目的图形类型，得到了所有现代图形库（如 ggplot 和 Seaborn）的支持，那就是*气泡图*。它既可用于分类变量，也可用于连续变量。它是散点图的一种变体，利用标记的*大小*作为视觉属性，因此关联变量的值越高，圆的*面积*就越大。在下面的例子中，我们将看到 Altair 中一个带滑块的交互式气泡图，它同样与年份相关联，数据是关于美国各州无家可归人口的。需要注意的一个细节是，y轴上的刻度被配置为*不重新缩放*，以便不同年份可以基于相同的定量刻度进行比较。在代码中，我们使用 `alt.Scale(domain=(100, 20000, 120000))` 设置刻度，其中 100 和 120000 是最小值和最大值，20000 是用于可视化不同面积标记的增量。气泡大小被定义为一个依赖于 *Value* 列的视觉属性（`size= alt.Size('Value:Q' ...)`）。数据框 *df_hl2* 与前一个示例相同，源自*在线补充材料*中的数据集。图 14.26a 和图 14.26b 显示了 2022 年和 2021 年的两个截图。如果数据允许产生不同的气泡，结果可能会引人注目且易于解释，尽管数值永远不会精确，但如果近似评估就足够了，那么气泡图是一个值得考虑的选择。

```python
# 滑块定义和选择标准
slider = alt.binding_range(min=2015, max=2022, step=1)
select_year = alt.selection_point(name='Year',
                                  fields=['Year'], bind=slider, init={'Year': 2015})

# 基础图
base = alt.Chart(df_hl2).add_params(select_year
).transform_filter(select_year).properties(height=300)

# 气泡图
plot = base.mark_circle().encode(
    y=alt.Y('Category:N', title=None),
    x=alt.X('State:N', title=None),
    size=alt.Size('Value:Q',
                  scale=alt.Scale(domain=(100, 20000, 120000)),
                  legend=alt.Legend(title='Population', orient="top")),
    color=alt.Color('Category:N',
                    scale=alt.Scale(scheme="darkblue"), legend=None))

plot.properties(title='Homeless 2015-2022, US states and insular territories')
```

(a)

图 14.26 (a) 气泡图和滑块，美国各州无家可归人口（2022年）。 (b) 气泡图和滑块，美国各州无家可归人口（2021年）。

(b)

图 14.26（续）

#### 14.5 热力图和直方图

##### 14.5.1 交互式图形

我们通过添加一些关于两种流行图形类型的细节，来结束这个专注于 Altair 和交互式图形的第二部分。数据方面，我们仍然使用来自美国住房和城市发展部的关于美国各州无家可归人口的数据。

###### 14.5.1.1 热力图

Altair 热力图的制作遵循与我们为 ggplot 描述的相同逻辑：变量应为长格式，并对应于 x 和 y 笛卡尔轴，颜色刻度代表数值。与往常一样，可以做出多种选择，并可以为颜色渐变指定选项，例如设置最小值和最大值，以及中心值（这对于发散调色板尤其重要）。在示例中，我们希望将无家可归人口的百分比变化可视化为热力图，并添加工具提示，以便观察者检查图块的实际值。之前使用的数据框应转换为长格式（转换很简单，此处不展示），热力图可以使用 `mark_rect()` 函数生成。调色板是发散的，并配置了最小值和最大值，而中心值设置为 0。同样，我们应该省略美国属地 AS 和 MP，导入 datum 模块是为了在 `transform_filter()` 函数中指定相应的条件。图 14.27 显示了结果。

```python
from altair import datum

alt.Chart(df1, title="Homeless people (variation (%)"
).mark_rect().encode(
    y='State:N',
    x='Time:N',
    color=alt.Color('Value:Q',
        scale=alt.Scale(
            scheme="redblue",
            reverse=True,
            domain=[-100, 400],
            domainMid=0, clamp=True),
        legend=alt.Legend(
            title=" Variation (%)")
    tooltip=[alt.Tooltip('Value:Q',
                    title='Variation (%)')]
).transform_filter(
    (datum.State != 'MP') &
    (datum.State != 'Total'))
```

图 14.27 带动态工具提示的热力图，美国各州无家可归人口（% 变化）。

图 14.28 单变量直方图，100 个分箱，美国无家可归人口（% 变化）。

###### 14.5.1.2 直方图

单变量直方图是通用条形图（函数 `mark_bar()`）的变体。让我们看两个例子。在第一个例子中，我们将 x 轴与无家可归人口的百分比变化相关联，这是一个连续变量，使用 `bin` 属性和函数 `alt.Bin(maxbins=100)` 被分箱为 100 个箱（最大值）。条形的高度根据每个箱的值数量计算（`y=alt.Y('count():Q')`）。图 14.28 显示了直方图。

```python
df_h = df1[(df1.State != 'MP') & (df1.State != 'AS')]

base = alt.Chart(df_h).mark_bar(opacity=0.8).encode(
    x=alt.X('Value:Q', bin=alt.Bin(maxbins=100)),
    y=alt.Y('count():Q'),
).properties(title='Homeless people 2015-2022, US states and insular territories')
```

作为第二个例子，我们制作一个*双变量直方图*，它是热力图（函数 `mark_rect()`）的一种变体。在 x 轴上，我们仍然有无家可归人口的百分比变化，现在通过将其分箱为 20 个箱而使其成为分类变量。y 轴的第二个变量是 *Time*，它已经表示为分类时间段。颜色渐变与每个图块的数据点数量相关联。我们还通过叠加一个*散点图*来改进可视化，以显示数据点的实际密度。当精心设计时，视觉效果可以是有效且令人愉悦的（图 14.29）。最后，我们做了一个小的改动，显示*刻度线*（函数 `mark_tick()`）而不是点，这在技术上意味着用地毯图（rug plot）替换散点图（图 14.30）。

```python
# 作为热力图变体的基础图
base = alt.Chart(df_h).mark_rect().encode(
    x=alt.X('Value:Q', bin=alt.Bin(maxbins=20)),
    y=alt.Y('Time:N'),
    color=alt.Color('count()',
        scale=alt.Scale(scheme='purpleblue'),
        legend=alt.Legend(title='Number of points')))

# 叠加的散点图
scatter1 = alt.Chart(df_h).mark_circle(size=5, color='black'
).encode(
    x=alt.X('Value:Q', title='Values (binned)'),
    y=alt.Y('Time:N', title=None))

# 叠加的地毯图
scatter2 = alt.Chart(df_h).mark_tick(size=15, color='brown'
).encode(
    x=alt.X('Value:Q', title='Values (binned)'),
    y=alt.Y('Time:N', title=None))

plot1 = base + scatter1
plot2 = base + scatter2

hconcat(plot1, plot2).properties(
    title='Homeless people 2015-2022, US states and insular territories')
```

图 14.29 双变量直方图，20 个分箱，和散点图，美国无家可归人口（% 变化）。

图 14.30 双变量直方图，20 个分箱，和地毯图，美国无家可归人口（% 变化）。

## 第三部分

## Web 仪表板

*Web 仪表板*代表了数据可视化项目之旅的终点，是从静态图形开始，转向交互式图形（这显然已经是面向 Web 的）的管道的最后一步。

仪表板实际上是真正的 Web 应用程序，由多个元素和功能组成，集成了不同的技术和方法，其复杂性很容易快速增长。简而言之，Web 仪表板以一种连贯且可用的方式将数据科学可视化与 Web 应用程序结合起来。当有效时，这很棒，但它需要不同的技能、必要的练习量以及对细节的高度关注。然而，只要掌握了基本技能，通过耐心和方法，每个人都可以学会设计和构建良好的 Web 仪表板。这可能需要一些时间，但这是可行的，请对此保持信心。

从数据科学中，仪表板继承了数据导入、整理和可视化，以提供以数据为导向的信息内容。而从 Web 应用程序中，仪表板利用了 Web 技术、远程连接和页面提供，以及用于互操作性和内容布局的 Web 标准。仪表板还应部署到生产环境中，无论是在开放 Web 上还是在企业内部网中，以便为许多同时访问的用户提供内容。这带来了 Web 应用程序典型的可扩展性和可靠性问题，Web 仪表板必须处理这些问题。在本书中，我们将不涉及部署问题、Web 访问的可扩展性和可靠性，以及安全性，这些是特定解决方案的技术文档或主要针对 Web 应用程序的文档中通常讨论的问题。我们专注于可视化方面，但同样重要的是要知道，当仪表板部署在生产环境中时，这些操作方面至关重要。

对我们而言，最重要的学习方面是*响应式逻辑*的概念，它是理解所有仪表板工作原理的基础，无论具体使用何种技术或工具。响应式逻辑是学习如何以编程方式定义*响应式事件*的理论基础，这些事件是仪表板的核心组件，即实现允许拦截客户端用户与图形界面交互，并通过已定义的功能在服务器端*响应*这些交互的逻辑，通过调整视觉内容、修改数据，以及——这是最重要的方面——保持所呈现信息的整体一致性。这必须为所有可能与仪表板交互的用户（无论是否同时）得到保证，每个人都必须始终看到由其自身操作产生的连贯信息。

仪表板是技术先进的数字制品，构建它们存在多种商业解决方案和一些优秀的开源方案。我们关注后者，特别是针对R和Python环境：R的*Shiny*和Python的*Plotly/Dash*（后者专为Python数据科学项目设计，其中*Apache*系列工具与Python兼容，更适合处理大数据流的企业项目）。Shiny和Plotly/Dash都是高级工具，具有许多共同点，尽管实现方式不同。首先，两者都允许对仪表板进行细粒度控制，通过底层实现向开发者暴露基本机制，无需使用图形用户界面（GUI）或高级预定义构造。这通常使得学习曲线在开始时更陡峭，但它提供了对逻辑和机制的清晰且必要的理解，并且通过实践，能够开发出高质量和创造性的定制解决方案，这是商业解决方案有时无法提供的。Shiny和Plotly/Dash也是拥有广泛用户基础的工具，被许多专业人士和组织普遍使用，因此它们不仅是学习的良好平台，也是专业的企业级工具。请记住，永远不要相信那些告诉你底层工具已过时、基于GUI的选择才是现代选择的人。这显然不是真的，可能是由那些真正不了解底层开源工具能力的人所说，这些工具通常比基于GUI的商业工具更好。市场上和组织中都有充足的空间容纳这两种工具，重要的是要知道每种工具提供什么样的解决方案。

Shiny和Plotly/Dash都功能丰富且高度可配置，在本书中我们只能介绍主要功能，即学习响应式逻辑和如何配置布局所必需的功能。此外，所有将要展示的示例都可以用多种替代方式实现，同样有效甚至可能更好。目标不是展示制作某个案例研究的最佳方式，而是展示可能性并激发其他应用。我们将循序渐进，从简单、基础的仪表板开始，逐步添加新元素，无论是交互性的、美学性的还是布局方面的。另一个目标是培养创造力，仪表板使这种锻炼成为可能。令人有些失望的是，许多真实的仪表板看起来彼此过于相似，似乎都源自相同的少数几个模板。对于某些应用来说，这完全没问题，不需要创造力，只需要理性呈现的高效功能。但情况并非总是如此，有很多场合创造力会产生显著差异，它应该被锻炼，而不是理所当然或仅仅是天赋。最后，应该承认仪表板从诞生到今天已经走过了漫长的旅程（第3部分，图1）。

![图1 串联推车设计，1850–74年，William Brewster捐赠，1923年，纽约大都会艺术博物馆。来源：大都会艺术博物馆 / 公共领域。](img/f55a40b4f225930378277f4325652a27_294_0.png)

### 数据集

来自欧盟统计局（来源OECD）的15岁青少年在阅读、数学或科学方面表现不佳的数据，按性别划分（https://ec.europa.eu/eurostat/databrowser/view/EDUC_OUTC_PISA__custom_3152295/）。它包含OECD/PISA测试中15岁学生在数学、科学和阅读技能方面的结果。
版权：知识共享署名 4.0 国际许可协议（CC BY 4.0）（http://creativecommons.org/licenses/by/4.0/, https://commission.europa.eu/legal-notice_en#copyright-notice）。

## 15 Shiny仪表板

### 15.1 总体组织

一个Shiny仪表板通常有一个由三个基本元素组成的架构：图形用户界面定义（*用户界面*）、在数据和变量上执行的操作定义（*服务器逻辑*），以及应用程序的执行（*运行应用*）。在我们的示例中，我们将遵循这个架构，逐步向仪表板添加元素，用户界面和服务器逻辑始终保持清晰区分。从以下架构中，展示了一些用于用户界面的关键Shiny函数：`fluidPage()`用于定义动态布局，由行（函数`fluidRow()`）组成，每行可能被分隔成列（函数`column()`）。

```
##### 用户界面 #####
ui <- fluidPage(
  titlePanel( ),
  fluidRow(
    column(  )
    ),
  ...
  )

##### 服务器逻辑 #####
server <- function(input, output, session) {
  ...
  }

##### 运行应用 #####
shinyApp(ui, server)
```

用户界面的定义与Web应用程序的特性和限制以及当前的HTML标准密切相关。由此产生的事实是，将网页视为由行和列组成的*虚拟网格*，用于放置仪表板的图形元素。虚拟列的最大数量为12，大小相同，而行的数量不受限制且高度可变。行和列之间的这种差异很大程度上源于水平和垂直滚动的内在差异。网页的垂直滚动通常是一种直观且成熟的手势，不会带来可用性问题（当然，相对而言，过长的页面并不友好）；相反，水平滚动被认为是烦人的，超出页面宽度的信息可能被忽视，因此限制它是有意义的。仪表板布局的基本图形元素，如下拉菜单、复选框和单选按钮或滑块，是*输入元素*，意味着它们用于收集用户选择并重新配置可视化或对数据执行某些操作。而*输出元素*通常是用于生成信息的元素，例如图形或数据表格。其他输出元素是那些通过操作修改某些内容的元素，例如，用户选择可能作为输出元素的结果而被修改。此外，仪表板可以通过定义*选项卡*拥有单个页面或多个页面（在这种情况下，它是*多页仪表板*）。转向高级Web布局，可以添加其他元素和解决方案，正如现代Web应用程序中常见的那样。在用户界面中，我们通常希望指定标题、页眉、侧边栏，可能还有导航栏，以及定义虚拟网格和所有应可视化的输入和输出元素。我们将在用户界面定义中使用的典型程序构造如下：

```
fluidRow(
    column( )
),
```

通过这个构造，我们指定虚拟网格中一个可变大小的行（`fluidRow()`），并在该行内指定一列（`column()`）。该列可以配置为虚拟网格的一定列数宽度，因此，例如，`column(6, ...)`指定宽度等于6个虚拟列，或页面宽度的50%，因为虚拟列总数为12；`column(3, ...)`对应页面宽度的25%，依此类推。这也意味着，在单行上，可以定义多个列，每个列可能具有相对大小，对应于*水平*对齐的图形元素。而多行则*垂直*对齐显示。

我们现在可以从一个简单的第一个示例开始，只关注用户界面，不涉及服务器端操作。首先，我们导入R库*tidyverse*和*shiny*，并从Eurostat读取低成就学生的PISA测试结果数据集。该数据集以压缩形式存储，但函数`read_csv()`和`vroom()`（此时需要*vroom*包）都能直接读取并提取CSV数据集。为便于理解，我们将表示数学测试的字符串*EF461*替换为*MAT*，并获得国家和测试列表（即阅读理解和科学知识是另外两项测试，在下文中分别用*READ*和*SCI*表示）。

```r
library(tidyverse)
library(shiny)
```

```r
pisa <- read_csv("datasets/Eurostat/educ_outc_pisa__custom_492428_linear.csv.gz")
```

```r
pisa$field <- str_replace_all(pisa$field, 'EF461', 'MAT')
```

```r
choice_test <- unique(pisa$field)
choice_geo <- unique(pisa$geo)
```

如前所述，用户界面通过函数`fluidPage()`创建。作为输入元素，我们选择两个下拉菜单（函数`selectInput()`），分别用于从列表中选择测试和国家；我们将它们垂直排列在两行中。作为输出元素，我们希望有两个文本表格（函数`tableOutput()`），这次水平对齐，以可视化与下拉菜单选择相对应的数据。这些是我们第一个Shiny用户界面的具体细节。总结一下，我们将有两行、两个下拉菜单和两个文本表格。每个元素都应在列中指定（函数`column()`）。我们还使用函数`titlePanel()`添加了标题。

更具体地说，所有输入和输出元素都将关联一个*标识符*，这在服务器逻辑中对于将操作与元素关联变得必要。我们的标识符将称为*test*和*country*用于下拉菜单，*table1*和*table2*用于表格。函数`selectInput()`的属性*choice*用于引用要显示的项目列表，分别是包含测试列表的变量（*choice_test*）和包含国家列表的变量（*choice_geo*），这些在前面的代码片段中已定义。

```r
####### USER INTERFACE #######
ui <- fluidPage(

# Title
    titlePanel("PISA test: Low achieving 15-year-olds in reading, mathematics or science by sex"),

# Drop-down menus, vertically aligned
    fluidRow(
        column(6,
            selectInput("test", "TEST", choices= choice_test)
        )
    ),

    fluidRow(
        column(6,
            selectInput("country", "COUNTRY", choices= choice_geo)
        )
    ),

# Textual tables, horizontally aligned
    fluidRow(
        column(4, tableOutput("table1")),
        column(4, tableOutput("table2")),
    )
)

######### SERVER LOGIC #########
server <- function(input, output, session) { }

######### RUN APP #########
shinyApp(ui, server)
```

从RStudio中，我们可以执行*RunApp*，如果没有错误，结果将是启动一个本地*http服务*，控制台上会出现类似*Listening on http://127.0.0.1*的消息，告知我们新的Shiny仪表板正在本地主机网络端口上监听，并准备通过用户界面接收输入。RStudio允许在*Viewer*面板中可视化仪表板的*渲染*（仅建议用于非常早期的测试），或在预定义的Web浏览器中打开新窗口/选项卡（首选方式）。

此时产生的仪表板显然是初级的，然而，这是一个开始，我们已经在页面上放置了一些元素，同时数据从数据集中读取。两个表格仍然缺失，我们只是将它们定义为输出元素，但尚未生成。为此，我们需要*服务器逻辑来定义作为对输入元素变化的响应而执行的操作，并产生一些输出*。让我们先考虑逻辑。

我们想要实现的是，每当通过下拉菜单选择PISA测试或国家时，两个表格都应使用相应的数据重新配置。这个简单的任务隐藏了一个对所有响应式操作都至关重要的细节：*只有当输入元素发生变化时，才应触发操作并更新输出元素*。这意味着对于输出元素的每次更新，都需要重新读取数据，这是一个计算密集型且基于网络（在生产环境中）的操作，只应在必要时进行，因为它可能具有显著的延迟并需要数据整理操作，所有这些任务都会引入延迟并影响可用性。因此，管理响应式操作的关键方面是*仅当输入元素被修改时才产生输出*。在我们的例子中，当输入元素未被修改时，表格渲染不应重新计算，而应从*本地缓存内存*中恢复，这是仪表板先前状态的副本，只是再次渲染，无需访问数据、网络等。这是在定义响应式操作时需要非常注意和谨慎的主要原因之一，因为正确管理它们对于仪表板至关重要，仪表板越复杂，正确配置响应式操作就越重要。

让我们考虑这两个表格。输入元素是下拉菜单，当修改时，它们将传达用于重新配置表格的新值。Shiny将这些元素定义为*响应式对象*，意味着它们可以在服务器逻辑中触发响应式操作，因此必须监控它们的任何变化。函数`reactive()`（以及类似的`eventReactive()`）是服务器逻辑中定义响应式操作的主要函数。在我们的例子中，响应式操作必须在且仅在相应的响应式对象发生变化时执行，这意味着通过下拉菜单进行了新的选择。我们从第一个下拉菜单开始，即PISA测试。我们用`selectInput("test", "TEST", choices=choice_test)`定义了它，其中第一个属性是标识符（属性`inputId`），第二个是要显示的标题，第三个是值列表，这里存储在变量`choice_test`中。

`inputId`（即`test`）在服务器逻辑中唯一标识一个输入元素，同样，`outputId`标识一个输出元素。在服务器逻辑中，我们将使用美元符号`$`前缀`input`（对于输入元素）或`output`（对于输出元素）来引用它们（在这种情况下，下拉菜单将被称为`input$test`）。类似地，国家的下拉菜单（标识符为`country`）将被称为`input$country`。这样，我们就可以在服务器逻辑中编写基于下拉菜单输入的数据选择操作。

```r
pisa %>% filter(field == input$test)
pisa %>% filter(field == input$country)
```

这些只是过滤操作；我们仍然需要将它们定义为响应式操作。为此，我们需要将每个操作封装在函数`reactive()`中。

```r
selected1 <- reactive(pisa %>% filter(field == input$test))
selected2 <- reactive(pisa %>% filter(field == input$country))
```

这是关键的一步，因为这样我们正确地管理了这种情况下的响应式对象和响应式操作。

现在我们应该生成两个表格。基本函数是`renderTable()`，其内容将是要作为表格显示的数据。在我们的例子中，我们对两个表格执行两个不同的操作。在第一个表格中，我们显示每个国家和性别在所有年份中低技能学生的算术平均值。这是对变量*selected1()*执行的常见聚合操作。在第二个表格中，我们显示所有未聚合的值，并使用变量*selected2()*作为数据。

让我们暂停一下。你可能注意到一些奇怪的地方：为什么带有数据的变量用括号表示（即*selected1()*和*selected2()*）？函数有括号，变量没有，那么为什么是这样呢？这里存在仪表板和普通R脚本之间的根本区别。在普通R脚本中，变量只是R对象，但在Shiny仪表板中，有些变量是普通的R对象，但有些变量是不同的东西，它们是*响应式对象*。这里，*selected1()*和*selected2()*是响应式对象，因为它们依赖于输入元素和相关的响应式操作。具体来说，它们被定义为*reactiveExpr*类型，这意味着它们在技术上是函数，因此应该用括号书写。从这个例子中得出Shiny仪表板的一个重要规则：*所有响应式对象都是函数，而不是简单的R对象*。

最后一个方面需要指定：两个响应式对象*selected1()*和*selected2()*应该在用户界面的哪些图形对象中可视化？*selected1()*和*selected2()*的值是表格形式的，所以它们应该是用户界面对应的图形对象。在那里，我们定义了`tableOutput("table1")`和`tableOutput("table2")`，其中*table1*和*table2*是*outputId*标识符。类似于输入元素的情况，对于输出元素，要使用的语法将是`output$...`，因此，第一个`renderTable()`函数的结果将分配给`output$table1`，第二个分配给`output$table2`。服务器逻辑部分的完整代码如下。

```r
server <- function(input, output, session) {

# Reactive objects selected1 and selected2 associated to
# reactive actions for data selection

    selected1 <- reactive(pisa %>% filter(field == input$test))
    selected2 <- reactive(pisa %>% filter(geo == input$country))

# Tables rendering

# First table
    output$table1 <- renderTable(
        selected1() %>%
            group_by(geo, sex) %>%
            summarize(Mean= mean(OBS_VALUE, na.rm=TRUE))
    )
}
```

## 第二个表格
```r
output$table2 <- renderTable(
  selected2() %>% select(4,5,7,8,9)
)
```

将用户界面和服务器逻辑部分组合在一起，我们就可以运行第一个示例的完整Shiny仪表板了。这仍然是仪表板的最低要求，但它是一个功能齐全、包含所有基本部分的完整仪表板。在此基础上，我们将继续添加元素，使界面和逻辑更加复杂。图15.1a和图15.1b展示了两个不同下拉菜单选择及对应表格的截图。

下一步是添加一个图形，该图形应在输入元素更改时动态重新设计。其逻辑与讨论表格时类似，只是获取结果的方式不同。图形又是一个输出元素，需要放置在用户界面的特定行和列中，并指定大小。我们将其放在与表格相同的行上，使用`plotOutput()`函数，并将`pisa_MF`作为`outputId`。这就是用户界面需要知道的全部信息。现在我们转向服务器逻辑。同样，关键是正确管理响应式事件。对于这个例子，我们希望使用与对应表格相同的数据生成一个简单的*折线图*，这使我们暂时无需定义另一个响应式事件和对象。绘图的语法与表格类似，需要`renderPlot()`函数，并在该函数中包含图形对象。在我们的例子中，图形是用`ggplot`生成的，因此我们可以直接在`renderPlot()`函数中编写ggplot操作，也可以用自定义函数单独编写，然后在`renderPlot()`中使用该函数。这次，我们直接编写ggplot操作。其他调整包括下拉菜单的默认值（通过`selected`属性设置），以及在用户界面中只保留一个表格，以便紧凑地展示表格和对应的图形。

```r
###### 用户界面
ui <- fluidPage(

  titlePanel("PISA测试：低成就的15岁学生"),

  fluidRow(
    column(6, selectInput("test", "测试科目",
             choices = choice_test, selected='READ')
    )
  ),

  fluidRow(
    column(6, selectInput("country", "国家",
        choices = choice_geo, selected="IT")
    ),

    fluidRow(
      column(4, tableOutput("table1")),
      column(4, plotOutput("pisa_MF"))
    )
  )
)
```

# PISA测试：按性别划分的阅读、数学或科学低成就的15岁学生

测试科目：数学，国家：阿尔巴尼亚

| 地区 | 性别 | 平均值 | 领域 | 性别 | 地区 | 时间段 | 观测值 |
|---|---|---|---|---|---|---|---|
| AL | F | 54.60 | MAT | F | AL | 2009.00 | 66.30 |
| AL | M | 57.40 | MAT | F | AL | 2012.00 | 60.30 |
| AL | T | 56.02 | MAT | F | AL | 2015.00 | 51.20 |
| AT | F | 21.80 | MAT | F | AL | 2018.00 | 40.60 |
| AT | M | 18.42 | MAT | M | AL | 2009.00 | 69.10 |
| AT | T | 20.10 | MAT | M | AL | 2012.00 | 61.00 |
| BE | F | 19.28 | MAT | M | AL | 2015.00 | 55.40 |
| BE | M | 17.95 | MAT | M | AL | 2018.00 | 44.10 |

(a)

# PISA测试：按性别划分的阅读、数学或科学低成就的15岁学生

测试科目：阅读，国家：意大利

| 地区 | 性别 | 平均值 | 领域 | 性别 | 地区 | 时间段 | 观测值 |
|---|---|---|---|---|---|---|---|
| AL | F | 46.60 | MAT | F | IT | 2003.00 | 34.00 |
| AL | M | 65.96 | MAT | F | IT | 2006.00 | 35.70 |
| AL | T | 56.38 | MAT | F | IT | 2009.00 | 26.40 |
| AT | F | 15.58 | MAT | F | IT | 2012.00 | 26.70 |
| AT | M | 26.70 | MAT | F | IT | 2015.00 | 25.80 |
| AT | T | 21.18 | MAT | F | IT | 2018.00 | 25.10 |
| BE | F | 14.41 | MAT | M | IT | 2003.00 | 29.70 |
| BE | M | 22.67 | MAT | M | IT | 2006.00 | 30.20 |

(b)

**图15.1** (a) Shiny，测试科目为数学，国家为阿尔巴尼亚。(b) Shiny，测试科目为阅读，国家为意大利。

```r
###### 服务器逻辑
server <- function(input, output, session) {

  selected1 <- reactive(pisa %>%
    filter( (geo == input$country) &
            (field==input$test) &
            (sex!="T") &
            (!is.na(OBS_VALUE))
    )
  )

  output$table1 <- renderTable(
    selected1() %>% select(4,5,7,8,9)
  )

  output$pisa_MF <- renderPlot({
    selected1() %>% ggplot()+
      geom_line(aes(x=as.factor(TIME_PERIOD), y=OBS_VALUE,
                    color=sex, group=sex), linewidth=1)+
      labs(x="" , y="低成就的15岁学生 (%)",
           color="性别" )+
      theme_bw()+
      theme(
        axis.text = element_text(size = rel(1.3)),
        axis.title = element_text(size = rel(1.5)),
        legend.title= element_text(size = rel(1.5)),
        legend.text= element_text(size = rel(1.3))
      )
  })
}
```

```r
##### 运行应用
shinyApp(ui, server)
```

图15.2a和图15.2b展示了不同选择下的两个截图，包含对应的表格和图形。

## 15.2 第二版：图形与样式选项

至此，我们已经知道如何在用户界面中放置元素以及在服务器逻辑中定义操作。我们可以通过添加第二个图形并更好地处理样式来扩展第一个示例。具体来说，我们希望包含以下元素：

- 作为第二个图形，我们重用第1部分中介绍的*山脊图*，该图也使用OECD/PISA数据，按技能和性别划分。
- 第一个图形的样式将通过引入散点图并指定一些样式选项来改进。
- 可以应用图形主题，例如使用*shinythemes*包；我们尝试使用亮色和暗色主题。所使用的主题来自*Bootswatch* (https://bootswatch.com/) 提供的免费主题，这是网络仪表板和应用程序中的常见选择。

在*用户界面*中，要配置*shinythemes*包中的主题，只需在*FluidPage*函数中引用它即可，例如：

```r
fluidPage(theme= shinytheme("cosmo"), ...
```

还有一个特殊的选择器，可以自动添加一个包含可用主题列表的下拉菜单，并允许在仪表板运行时动态更改主题。这是一个方便的功能，可以在不停止仪表板、不修改代码和不重启的情况下进行测试。要使用这个特殊选择器，应添加以下指令：

```r
shinythemes::themeSelector(),
```

作为用户界面的最后一个修改，我们希望显示第二个图形，因此需要定义它。我们希望它位于第一个图形旁边，因此在同一行上作为一个新列（`column(4, plotOutput("pisa_ridges"))`）。

更重要的是对*服务器逻辑*的修改。让我们从创建第二个图形开始，然后处理样式选项。山脊图与第一个折线图不同，它不依赖于国家选择，因为它显示所有国家。我们必须更改数据选择，这意味着创建一个新的响应式操作和响应式对象。我们还省略了缺失值和总计值，以仅保留男性和女性学生的数据。

## PISA测试：低成就的15岁学生

测试科目：阅读，国家：韩国

| 领域 | 性别 | 地区 | 时间段 | 观测值 |
|---|---|---|---|---|
| READ | F | KR | 2000 | 3.70 |
| READ | F | KR | 2003 | 4.40 |
| READ | F | KR | 2006 | 3.30 |
| READ | F | KR | 2009 | 2.40 |
| READ | F | KR | 2012 | 4.50 |
| READ | F | KR | 2015 | 7.60 |
| READ | F | KR | 2018 | 11.20 |
| READ | M | KR | 2000 | 7.30 |
| READ | M | KR | 2003 | 8.40 |
| READ | M | KR | 2006 | 8.20 |
| READ | M | KR | 2009 | 8.80 |
| READ | M | KR | 2012 | 10.40 |
| READ | M | KR | 2015 | 19.20 |
| READ | M | KR | 2018 | 18.70 |

(a)

## PISA测试：低成就的15岁学生

测试科目：数学，国家：韩国

| 领域 | 性别 | 地区 | 时间段 | 观测值 |
|---|---|---|---|---|
| MAT | F | KR | 2003 | 11.00 |
| MAT | F | KR | 2006 | 8.70 |
| MAT | F | KR | 2009 | 7.00 |
| MAT | F | KR | 2012 | 9.10 |
| MAT | F | KR | 2015 | 13.00 |
| MAT | F | KR | 2018 | 14.40 |
| MAT | M | KR | 2003 | 8.50 |
| MAT | M | KR | 2006 | 9.10 |
| MAT | M | KR | 2009 | 9.10 |
| MAT | M | KR | 2012 | 9.20 |
| MAT | M | KR | 2015 | 17.80 |
| MAT | M | KR | 2018 | 15.60 |

(b)

**图15.2** (a) 表格和图形，测试科目为阅读，国家为韩国。(b) 表格和图形，测试科目为数学，国家为韩国。

## 15.2 第二版：响应式事件与主题

282 | 15 Shiny仪表板

```r
selected2 <- reactive(pisa %>%
    filter( (field == input$test) &
    (sex != "T") & (!is.na(OBS_VALUE)))
)
```

山脊图的另一个相关特性是显示按特定指标排序的分类变量值。在第一部分中，我们通过一个外部排序列表，根据每个国家的测试结果算术平均值对其进行排序。要在仪表板中实现相同的功能，我们必须重现该解决方案，而差异再次由响应式事件造成。当测试选择发生变化时（例如从数学变为阅读），排序列表应重新计算，这使得国家排序成为另一个响应式事件。在以下代码片段中，我们按国家分组并聚合以获得测试算术平均值，然后对结果进行排序。它必须被定义为一个响应式事件。

```r
df1_sort= reactive(selected2() %>% group_by(geo) %>%
    summarize(Mean= mean(OBS_VALUE, na.rm=TRUE)) %>%
    arrange(desc(Mean))
)
```

下一步是将包含国家名称的列转换为列表类型。原始版本（名称已适配当前示例）类似于 `list1= as.list(df1_sort$geo)`。然而，如果我们尝试使用此解决方案，Shiny解释器会抛出一个错误：

```
Error in `.getReactiveEnvironment()$currentContext()`:
! Operation not allowed without an active reactive context.
You tried to do something that can only be done from inside a reactive consumer.
```

阅读它，我们认识到它提示需要一个响应式上下文，因为要创建的对象 `list1` 依赖于在上一步中创建的响应式对象 `df1_sort`。此外，`df1_sort` 作为一个响应式对象，实际上是一个需要作为 `df1_sort()` 调用的函数。修正错误后，我们得到正确的形式：

```r
list1= reactive(as.list(df1_sort()$geo))
```

最后一步是根据外部列表进行排序，这包括使用数据（响应式对象 `selected2()`）、将包含国家名称的列（`geo`）转换为因子类型，并将类别（`level`）与排序后的列表 `list1` 关联起来。正如应该已经清楚的那样，此操作需要一个响应式上下文，因为它依赖于两个响应式对象 `selected2()` 和 `list1()`。

```r
df_elev_factor= reactive(
    selected2() %>%
    mutate(geo= factor(geo)) %>%
    mutate(geo= fct_relevel(geo, list1() )) %>%
    arrange(geo)
)
```

现在我们已经正确处理了响应式事件，可以将注意力转向图形方面。山脊图可以很容易地从我们在第一部分中看到的内容进行调整。同样，将散点图叠加到线图上只是对ggplot脚本的一个简单修改。本示例中的新内容是Shiny主题以及如何使用它们。一个重要的细节是，Shiny不会自动将图形的美学特征调整为与主题一致，例如，背景、图例、轴字体和标题字体保持原样，而不是与主题保持一致。这些细节在浅色主题中可能不重要，但在使用深色主题时变得相关，因为它们明显不协调，并且会给人一种质量低劣的印象，甚至可能是一个真正的错误，比如在黑色背景上使用黑色字体。必须考虑并修正这些细节。在以下代码片段中，为了符合深色主题，展示了样式选项。它们使用了ggplot函数 `theme()`，该函数允许对样式选项进行细粒度控制。

```r
theme(
  panel.background= element_rect(fill='transparent'),
  plot.background= element_rect(fill='transparent', color=NA),
  panel.grid.major= element_line(color ='lightgray'),
  panel.grid.minor= element_line(color ='lightgray'),
  legend.background= element_rect(fill='lightgray'),
  legend.box.background= element_rect(fill='transparent'),
  axis.text= element_text(size = rel(1.3),color ='gray50'),
  axis.title= element_text(size = rel(1.3),color ='gray50')
)
```

除了这些选项，还应添加另一个选项，该选项在 `renderPlot()` 函数中用于将图形背景定义为透明：

```r
renderPlot({
  ...
}, bg="transparent")
```

此版本的完整代码可在 *附加在线材料 – PISA测试仪表板，第二版* 中找到。图15.3a和图15.3b展示了结果的两个截图，一个使用浅色主题，另一个使用深色主题。请注意，右上角有一个 *主题选择器* 小部件。

通过这些配置，我们仪表板的美学质量（在第一版中很简陋）无疑得到了提升。它仍然是一个功能简单的仪表板，但我们能够快速添加许多显著的改进。

# PISA测试：成绩不佳的15岁学生

测试

数学

国家

意大利

| field | sex | geo | TIME_PERIOD | OBS_VALUE |
|---|---|---|---|---|
| MAT | F | IT | 2003 | 34.00 |
| MAT | F | IT | 2006 | 35.70 |
| MAT | F | IT | 2009 | 26.40 |
| MAT | F | IT | 2012 | 26.70 |
| MAT | F | IT | 2015 | 25.80 |
| MAT | F | IT | 2018 | 25.10 |
| MAT | M | IT | 2003 | 29.70 |
| MAT | M | IT | 2006 | 30.20 |
| MAT | M | IT | 2009 | 23.60 |
| MAT | M | IT | 2012 | 22.80 |
| MAT | M | IT | 2015 | 20.70 |
| MAT | M | IT | 2018 | 22.60 |

![](img/f55a40b4f225930378277f4325652a27_309_0.png)

![](img/f55a40b4f225930378277f4325652a27_309_1.png)

(a)

图15.3 (a) 一个表格、两个图表和浅色主题。(b) 一个表格、两个图表和带有样式选项的深色主题。

# PISA测试：成绩不佳的15岁学生

测试

国家

| field | sex | geo | TIME_PERIOD | OBS_VALUE |
|---|---|---|---|---|
| READ | F | IT | 2000 | 12.60 |
| READ | F | IT | 2003 | 17.20 |
| READ | F | IT | 2006 | 19.90 |
| READ | F | IT | 2009 | 12.70 |
| READ | F | IT | 2012 | 12.60 |
| READ | F | IT | 2015 | 17.90 |
| READ | F | IT | 2018 | 18.60 |
| READ | M | IT | 2000 | 24.60 |
| READ | M | IT | 2003 | 31.10 |
| READ | M | IT | 2006 | 33.00 |
| READ | M | IT | 2009 | 28.90 |
| READ | M | IT | 2012 | 25.90 |
| READ | M | IT | 2015 | 24.10 |
| READ | M | IT | 2018 | 27.70 |

![](img/f55a40b4f225930378277f4325652a27_310_0.png)

![](img/f55a40b4f225930378277f4325652a27_310_1.png)

(b)

图15.3（续）

## 15.3 第三版：选项卡、小部件和高级主题

我们通过引入其他常用元素来持续改进仪表板：

- *选项卡*（函数 `tabsetPanel()`）用于配置 *多页* 布局。
- 一个 *小部件*（预配置的图形元素）以拥有一个 *多选框*（函数 `multiInput()`）。为了使用小部件，需要 `shinyWidgets` 包。
- 来自 `DT` 包（`DT` 是实际的包名，代表数据表）的高级表格渲染（函数 `renderDataTable()`），它支持用于排序列、选择等的 *JavaScript* 功能。
- 一个名为 `bslib` 的替代主题包。
- 一个名为 `thematic` 的包，它支持对R和Shiny的图形主题进行统一管理。

特别是，`bslib`（https://rstudio.github.io/bslib/index.html）有助于将 *Bootstrap*（https://getbootstrap.com/）集成到仪表板中，这是一个广泛采用的网站配置工具包，支持CSS样式表、JavaScript功能和其他特性。对 *Bootstrap* 的详细介绍超出了本书的范围，但阅读其文档以了解它如何使用Web前端的典型工具来定制仪表板的多种方式将是有用的。使用 `bslib`，还可以使用来自 *Bootswatch*（https://bootswatch.com/）的免费主题，这些主题与 `shinythemes` 中可用的主题相同，并可以通过简单的GUI进行自定义。而 `thematic`（https://rstudio.github.io/thematic/）支持对ggplot和Shiny图形主题进行集中管理，还提供了一种称为 *自动样式* 的功能，以解决我们已经知道的问题，即ggplot图形未与Shiny仪表板的CSS样式表集成，导致多个元素保留其原始颜色。之前，我们通过使用 `theme()` ggplot函数手动配置样式选项来解决这个问题，而Thematic的 *自动样式* 被配置为自动调整这些选项。通常，它是有效的，但某些细节可能会遗漏，仍然需要使用 `theme()` 进行手动干预。`bslib` 和 `thematic` 的组合也高效地支持 *Google Fonts*（https://fonts.google.com/），这是Web应用程序的另一个广泛采用的选择。最后，关于 *Shiny Widgets*，可在以下网址找到画廊：https://shiny.rstudio.com/gallery/widget-gallery.html。

让我们深入探讨技术细节。我们考虑的第一个元素是主题自动样式，它在用户界面之外定义。

```r
thematic_shiny(font='auto')
```

通过此方式，主题功能被激活，图形会根据所选主题进行适配。可以指定特定的字体或字体系列（例如来自 Google Fonts），或者将选择权留给工具，使用 `font='auto'`。

在*用户界面*中，主题定义通过 `bslib` 函数 `bs_theme()` 进行设置。我们不指定特定主题，因为我们希望使用选择器。相反，可以指定一个主题，其属性包括 Bootswatch 版本（属性 `version`，撰写本文时的当前版本为 5）和主题名称（属性 `bootswatch`）。

```
theme = bslib::bs_theme(),
```

接下来，在用户界面中，我们希望包含*多选控件*。存在一个简单版本，使用标准 Shiny 元素 `selectInput()`，这在之前的示例版本中已经见过，它支持属性 `multiple=TRUE`，从而可以从下拉菜单中选择多个值。然而，使用控件 `multiInput()` 可以提供更丰富的布局。其初始属性与函数 `selectInput()` 相同，而特定属性则是 `selected`（配置默认选中的元素）和 `options`（作为列表，包含搜索功能的激活以及选中和未选中值的标签）。

```
multiInput(
    inputId= "country", label= "Countries :",
    choices= unique(pisa$COUNTRY),
    selected= "United States of America",
    width= '100%',
    options= list(
        enable_search= FALSE,
        non_selected_header= "List:",
        selected_header= "Selected:"
    )
)
```

要将我们的单页仪表板转换为多页仪表板，应按照此处所示的模式引入选项卡：

```
tabsetPanel(
    id= ,
    tabPanel(
        id="IdTab1",
        fluidRow(...)
    ),
    tabPanel(
        id="IdTab2",
        fluidRow(...)
    ),
    ...
)
```

通用容器通过函数 `tabsetPanel()` 配置，该函数为每个选项卡包含一个 `tabPanel()` 元素。每个 `tabPanel()` 元素又通过通常的 `fluidRow()` 行序列定义其自身的页面布局，每一行再通过 `column()` 划分为列，正如我们在单页案例中所见。

另一个值得引入的有用改进是程序性的。在之前的版本中，我们通过将 ggplot 脚本包含在函数 `renderPlot()` 中来生成 ggplot 图形。对于简单且简短的 ggplot 脚本来说，这或许是一个合理的选择，但当 ggplot 脚本比基本水平更复杂时，这就变成了一个坏习惯。这是一个坏习惯，因为它很容易在代码中造成混淆，将 ggplot 逻辑与 Shiny 逻辑混在一起。更好的做法是将不同的事物分开，将 ggplot 脚本放在 Shiny 仪表板配置之外，而在 `renderPlot()` 中只使用包含 ggplot 对象的标准构造。这可以通过将 ggplot 脚本定义为自定义函数来实现，例如 `plot_tabs <- function(data) {...}`。这个自定义函数的定义包含正常的 ggplot 脚本，一旦调用，结果将是代表该绘图的 ggplot 对象。总结一下，*良好实践*是：

- 在仪表板之外定义一个*自定义函数*，其中包含用于生成特定图形的 ggplot 脚本。
- 在服务器逻辑的函数 `renderPlot()` 内部，使用其参数调用该自定义函数。

对于初学者来说，这种良好实践可能看起来像是额外的复杂性，但实际上恰恰相反，只需付出一点努力，代码就会变得更具可读性、更清晰、更易于管理。这是一点值得付出的努力。以下是自定义函数 `plot_tabs` 定义的摘录，其模式为：

```
function_name <- function(parameters) {ggplot script}
```

只需记住，此函数定义应放置在用户界面和服务器逻辑之外，并且在调用之前；通常，在最开始，在所有其他内容之前，是一个不错的选择。

```
plot_tabs <- function(data) {

    data %>% ggplot() +
        geom_line(aes(x=YEAR ,Y=`VALUE (%)`,
                      color=COUNTRY, linetype=COUNTRY, group=COUNTRY),
                 linewidth=0.7) +
        geom_point(aes(x=YEAR, y=`VALUE (%)`,
                        color=COUNTRY),
                   size=2, shape=21, fill="white") +
        facet_wrap(vars(GEN), ncol=1) +
        labs(x="" , y="Low achieving 15-year-olds (%)",
             color="Country", linetype='Country') +
        scale_color_viridis_d() +
        theme_minimal() +
        theme(i)
    )
```

对于*服务器逻辑*，我们可以使用函数 `bs_themer()` 激活面板 *Theme customizer*，以插入主题选择器，并通过更改仪表板主题进行测试。

## 15.4 观察与响应式

在管理响应式事件和对象时，我们可能会遇到与之前所见不同的情况，之前的情况都是事件触发新结果重新计算的案例，例如，在输入元素更改后从数据框中重新选择行。此类结果更新的情况是函数 `reactive()` 的典型特征，正如我们之前所做的那样。然而，与*选项卡*相关的操作性质不同。它们显然是响应式上下文，因为更改输入元素（例如测试或国家选择）时，所有选项卡页面中包含的表格数据和绘图都应更改，但它们不仅仅是输出元素的重新计算和更新，与选项卡相关的响应式事件是*对象渲染操作*。Shiny 文档解释了这种场景：“每当您想*执行操作*以响应事件时，请使用 `observeEvent`。（请注意，“重新计算值”通常不算作执行操作——请参阅 `eventReactive`。）第一个参数是您要响应的事件，第二个参数是在每次事件发生时应调用的函数。”（来源：https://shiny.posit.co/r/reference/shiny/0.11/observeevent）

在我们的案例中，更改选项卡正是这种类型的事件，因此需要使用函数 `observeEvent()`。通用模式如下：

```
observeEvent(input$tabs, {
  ... actions for all tab pages
}
```

或者，可以使用 *if-else-if* 类型的逻辑条件来指定基于所选选项卡执行不同的操作（注意：需要指定选项卡标识符。）

```
observeEvent(input$tabs, {
  if(input$tabs == "tab1"){
    ... tab1 actions
  } else if(input$tabs == "tab2"){
    ... tab2 actions
  } else {
    ... tab3 actions
  }
}
```

在我们正在制作的仪表板中，选项卡管理将遵循以下描述的逻辑：

```
observeEvent(input$tabs, {

    if(input$tabs == "MAT") {
    # tab MAT
      ...
      plot and table rendering
      ...}
    } else if (input$tabs == "READ") {
    # tab READ
      ...
      plot and table rendering
      ...
    } else {
    # tab SCI
      ...
      plot and table rendering
      ... }
  })
```

函数 `observeEvent()` 和类似的 `observe()` 的用例很多，包括响应式上下文不仅仅是输入元素更改的情况，而是例如，需要多个事件组合才能执行响应式操作，或者一个事件与按钮相关联，应同时更改多个对象或控件。

# PISA 测试：成绩不佳的 15 岁学生

国家：

- 爱尔兰
- 冰岛
- 意大利
- 日本
- 韩国
- 立陶宛

已选择：
- 德国
- 韩国
- 美国

MAT READ SCI

显示 10 条记录 搜索：

| TEST | YEAR | VALUE (%) | GEN | COUNTRY |
|---|---|---|---|---|
| MAT | 2003 | 21.4 | Female | Germany |
| MAT | 2006 | 22.2 | Female | Germany |
| MAT | 2009 | 20.2 | Female | Germany |
| MAT | 2012 | 18.7 | Female | Germany |
| MAT | 2015 | 19.3 | Female | Germany |
| MAT | 2018 | 21 | Female | Germany |
| MAT | 2003 | 11 | Female | Republic of Korea |

![](img/f55a40b4f225930378277f4325652a27_316_0.png)

![](img/f55a40b4f225930378277f4325652a27_316_1.png)

(a)

图 15.4 (a) 选项卡 MAT，默认主题。(b) 选项卡 READ，深色主题。(c) Google 字体。

## PISA测试：低成就的15岁学生

国家：

- 爱尔兰
- 冰岛
- 意大利
- 日本
- 韩国
- 立陶宛

已选：

- 德国
- 韩国
- 美国

| 测试 | 年份 | 数值 (%) | 性别 | 国家 |
|---|---|---|---|---|
| 阅读 | 2000 | 18.2 | 女性 | 德国 |
| 阅读 | 2003 | 16.3 | 女性 | 德国 |
| 阅读 | 2006 | 14.2 | 女性 | 德国 |
| 阅读 | 2009 | 12.7 | 女性 | 德国 |
| 阅读 | 2012 | 8.7 | 女性 | 德国 |
| 阅读 | 2015 | 13.6 | 女性 | 德国 |
| 阅读 | 2018 | 16.4 | 女性 | 德国 |
| 阅读 | 2000 | 3.7 | 女性 | 韩国 |

![](img/f55a40b4f225930378277f4325652a27_317_0.png)

主题自定义器

主色调

整体主题
超级英雄
(i) 更改整体（Bootswatch）主题可能会撤销其他主题更改。

背景 (bg) 颜色
rgb(15, 37, 55)

前景 (fg) 颜色
rgb(235, 235, 235)

强调色

字体

选项

间距

(b)

图 15.4（续）

## PISA测试：低成就的15岁学生

国家：

- 爱尔兰
- 冰岛
- 意大利
- 日本
- 韩国
- 立陶宛

已选：

- 德国
- 韩国
- 美国

| 测试 | 年份 | 数值 (%) | 性别 | 国家 |
|---|---|---|---|---|
| 数学 | 2003 | 21.4 | 女性 | 德国 |
| 数学 | 2006 | 20.2 | 女性 | 德国 |
| 数学 | 2009 | 20.2 | 女性 | 德国 |
| 数学 | 2012 | 19.7 | 女性 | 德国 |
| 数学 | 2015 | 19.3 | 女性 | 德国 |
| 数学 | 2018 | 21 | 女性 | 德国 |
| 数学 | 2003 | 11 | 女性 | 韩国 |
| 数学 | 2006 | 8.7 | 女性 | 韩国 |

![](img/f55a40b4f225930378277f4325652a27_318_0.png)

(c)

图 15.4（续）

主题自定义器

主色调

整体主题
雪人

背景 (bg) 颜色
#fff

前景 (fg) 颜色
#000

强调色

字体

基础字体
Gentium

代码字体
SFMono-Regular, Menlo, Monaco, Consolas

我们还保留了通过 ggplot 函数 `theme()` 指定的所有样式配置，因为 Thematic 无法统一重新配置所有图形元素——例如，分面标题和轴标签。可以通过有选择地注释掉 `theme()` 函数的单个配置并检查结果，来测试 Thematic 能够管理哪些配置。

完整代码可在*附加在线材料 - PISA测试仪表板，第三版*中找到。图 15.4a、图 15.4b 和图 15.4c 分别展示了仪表板在不同主题（*默认*主题和*超级英雄*主题）下的不同选项卡截图，以及一个使用 Google Fonts（即 *Genos*）的示例。

## 16

### 高级Shiny仪表板

### 数据集

*喜马拉雅数据库版本 2*，喜马拉雅数据库非营利组织，美国密歇根州安娜堡 (https://www.himalayandatabase.com/index.html)。它包含了从1905年到2022年春季所有喜马拉雅山峰远征的信息。在示例中，我们选择了关于珠穆朗玛峰远征的数据。

*版权*：免费向公众发布。(https://www.himalayandatabase.com/downloads.html)

### 16.1 第一版：侧边栏、小部件、自定义主题和响应式/观察

通过这个第二个 Shiny 仪表板，我们通过添加其他图形元素、响应式事件、更精细的布局，以及最终集成交互式 Altair 图表来增加复杂性。我们将考虑的第一个元素是仪表板中非常典型的，几乎在所有实例中都能看到：*侧边栏*，即通常放置小部件、选项和选择器的左侧面板。我们将向侧边栏添加一些新的小部件，但特别要讨论一个特殊情况：一个小部件，其目的不仅仅是让用户在一些选项中做出选择，而是修改其他小部件的操作。

数据和仪表板组织将需要更精细的操作，并使用 `reactive()` 和 `observe()` 函数来管理不同类型的响应式事件，那些旨在重新计算值的（即*响应式*）和那些触发执行除重新计算值之外的其他操作的（即*观察*）。这种情况还需要特别注意图形细节，例如修改文本值以使其与仪表板上的可视化兼容，并利用 CSS 样式表功能实现图形主题。这种对细节及其管理的关注程度是在仪表板上工作时的必要努力；仅仅制作一个功能正确且交互起来还算清晰的仪表板是不够的，相反，仪表板应该在图形上组织良好、精心制作且美观宜人。外观在仪表板中与功能同样重要，它是其质量和有效性的一部分。对于这个第二个仪表板，我们将投入更多精力在其美学上，以证明这些方面不应被忽视。

此外，当制品的复杂性增加时，关注*代码组织*（更不用说其质量）变得非常重要。仪表板的代码应该有序且清晰地编写；不同的模块和功能应附有注释和解释，尤其是在应用了非直观解决方案时；即使语言没有强制要求，代码也应正确缩进，不同的功能应放在单独的模块中，而不是编写一个扁平的长指令序列。这些都是良好编程的基本简单规则，其动机既在于代码的可能重用，也对我们来说最重要的是在于调试仪表板和修复错误。应该明确的是，最终目标是制作一个功能正确、无错误的仪表板，但这并不意味着在开发的所有步骤中都不应该犯错。开发过程中错误是不可避免的，调试代码以及彻底测试所有中间制品和最终产品也是必要的。有序的代码很重要，考虑到调试仪表板比调试传统的 R 或 Python 脚本更复杂，因为响应式事件的逻辑可能很复杂，并且可能隐藏不易检测的微妙错误。

让我们为这个第二个 Shiny 仪表板介绍新元素。

*自定义 bslib 主题。* 预配置的 Bootswatch 主题（或 *shinythemes*）很有用且做得很好，但通用且缺乏原创性。在仪表板项目中，通常不仅在操作上，而且在美学上都欣赏一定程度的定制，而不仅仅是应用普通的图形主题。为此，需要图形项目和手动定制。在我们的案例中，我们将通过使用 *bslib* 手动定制布局的一些元素来展示一些示例，*bslib* 支持 HTML 页面和 CSS 样式表的配置。我们还将使用 *Google Fonts* 和通过*颜色选择器*选择的自定义颜色（我们建议尝试修改示例中的选择并测试不同的结果）。

*侧边栏。* 用户界面的第一个新仪表板元素是*侧边栏*，可以使用函数 `sidebarLayout()` 和 `sidebarPanel()` 根据以下模式定义，参数 `width` 用于设置侧边栏宽度：

```
sidebarLayout(
    sidebarPanel(
        ...小部件、文本、图形元素
    ), width = ...)
```

*小部件。* 我们引入新的小部件，除了第一个仪表板中已经介绍的那些，即下拉菜单（函数 `selectInput()`）和多选框（函数 `multiInput()`）。新的有：

- *滑块*，用于选择值范围（函数 `sliderInput()`）。
- *单个或多个复选框*（函数 `checkboxInput()` 和 `checkboxGroupInput()`）。
- *按钮*（函数 `actionButton()`）。

所有这些小部件的配置方式与已经见过的类似，首先是属性 `id` 作为标识符，在服务器逻辑中需要处理来自/发往该小部件的输入或输出，然后是显示的标题或文本，以及一些特定属性，如滑块的最小和最大值、复选框的选择列表等。这同样适用于本书中未介绍的其他小部件。

*主面板。* 新的用户界面元素*主面板*（函数 `mainPanel()`）定义了除侧边栏（和其他类似元素，如*导航栏*，即页面顶部通常用于在仪表板或菜单中导航的面板，我们将不使用它）之外的页面空间。在主面板中，我们使用行（`fluidRow()`）和列（`column()`）定义用户界面的常规布局。

*自定义函数。* 这不是真正的新事物；我们已经在第一个仪表板中使用过其中一个来创建 ggplot 图形。这次我们将包含更多图形，因此将生成它们的代码与服务器逻辑分离的便利性更大。

### 16.1.1 按钮小部件：观察上下文

*按钮*小部件允许我们讨论一个有趣的*观察*上下文（函数 `observeEvent()` 或 `observe()`）案例，因为要执行的响应式操作不是重新计算某些值。我们希望实现的目标不同。

从数据框中，我们希望通过复选框显示所有远征结果（即数据框列 *Result* 的唯一值），例如“成功”、“恶劣天气”和“事故”。复选框允许多选，其标识符为 `result`。通过更改选择，仪表板上的可视化会更新。不过，还有一个额外功能。通过一个*按钮*小部件（标识符 `selectall`），我们希望增加自动*全选*的可能性，这在需要批量操作时，手动逐个选择每个选项效率低下。与按钮关联的操作逻辑应如下：

-   *若“全选”按钮未被选中*，则根据“远征结果”复选框的选择来筛选数据框行，并在仪表板的表格和图形中进行可视化。
-   *反之，若“全选”按钮被选中*，则复选框中的所有选项均被标记为已选中，并使用所有远征数据进行可视化。

这是一个输入元素（按钮 *selectall*）用于修改数据逻辑条件和另一个输入元素状态的场景。这显然是一个响应式上下文，因为输入数据仅在输入元素被修改时才需要重新读取，但它又不是简单的重新计算。因此，需要使用函数 `observeEvent()` 或 `observe()`。

可能会产生一个问题：如果我们错误地使用了 `reactive()` 而不是 `observe()` 会怎样？这种错误确实很容易发生，并且在仪表板运行时不会导致阻塞。一切似乎都能正常运行，但尝试点击按钮时，什么也不会发生，原因是函数 `reactive()` 不支持那种事件，它只是什么都不做。测试仪表板时很容易发现有些不对劲。

还有一些其他细节需要仔细审视。第一个是用于修改复选框值的函数（即 `updateCheckboxGroupInput()`）需要将 Shiny 服务器正在处理的 *会话标识符* 作为第一个属性。这与 `server <- function(input, output, session)` 中出现的参数相同。会话管理主要涉及管理来自多个用户的并发访问，这在 Web 应用程序中是常见的。在这种情况下，每个用户都应只看到她/他自己与应用程序交互的结果，类似于电子商务网站的情况，每个客户必须只看到她/他自己的购物车，而不是其他人的，即使在同一时间购买商品。这就是会话的意义，用于隔离用户。这些细节在生产环境的部署阶段很重要，我们在此不深入探讨，感兴趣的读者可以参考 Shiny 官方文档。然而，函数 `updateCheckboxGroupInput()` 中该属性的原因类似，如果多个用户正在访问仪表板，其中一人点击了 *全选* 按钮，该操作应仅为她/他本人选择所有结果，而不是为所有连接的用户选择。

## 16.1.2 按钮组件：操作模式

与 *按钮* 组件相关的第二个重要细节是其操作模式。它很容易被误认为类似于一个复选框，每个选项只有两种状态：选中或未选中，数值上为 1 和 0。相反，按钮本质上是一个 *计数器*，每次点击按钮，其关联的值会递增一，代表按钮被点击的次数。这种行为很容易观察到；只需在服务器逻辑中添加一条指令，将按钮的值写入 RStudio 控制台即可。为此，我们可以使用标准的 R 函数 `print()` 和 `cat()`，它们的语法略有不同，但基本等效，选择你喜欢的即可。例如，我们可以在服务器逻辑中添加以下指令：`cat("ALL RESULTS: ", input$selectall, "\n")`，并期望在控制台上看到按钮 *selectall* 的值。不幸的是，我们会收到一条错误消息：

```
Error in input$selectall :
Can't access reactive value 'selectall' outside of
reactive consumer.
Do you need to wrap inside reactive() or observe()?
```

我们已经知道这个错误消息，它关于我们忘记定义的响应式上下文。但为什么仅仅为了打印按钮的值就需要处理响应式上下文呢？答案始终如一：我们正在使用交互式输入元素 `input$selectall` 的状态，因此它被作为响应式事件进行监控，这就需要定义一个响应式上下文。理解了这一点之后，我们应该使用 `reactive()` 还是 `observe()`？我们是在重新计算一个值吗？不是，那么应该使用 `observe()`。我们添加用于打印复选框值的等效指令。

```
observe(cat("ALL RESULTS: ", input$selectall, "\n"))
observe(cat("RESULTS: ", input$result, "\n"))
```

现在，我们可以尝试多次点击按钮，并查看控制台以检查结果：

```
ALL RESULTS:  0
RESULTS:  Success Success  (Claimed)

ALL RESULTS:  1
RESULTS:  Accident Attempt Rumored Bad Conditions Bad
Weather Did not Climb Illness, AMS Lack of Supplies Lack
of Time Not to Reach BC Other Route Difficulty Success
Success  (Claimed)
Success  (Subpeak, ForeSmt) Unknown

ALL RESULTS:  2
RESULTS:
ALL RESULTS: 3
RESULTS: Accident Attempt Rumored Bad Conditions Bad Weather Did not Climb Illness, AMS Lack of Supplies Lack of Time Not to Reach BC Other Route Difficulty Success Success (Claimed) Success (Subpeak, ForeSmt) Unknown

ALL RESULTS: 4
RESULTS:
...
```

我们确认了之前的说法。当仪表板第一次执行时，按钮 *selectall* 的值为 0（*ALL RESULTS: 0*），复选框具有默认值 *Success* 和 *Success (Claimed)*。当按钮第一次被点击时，*selectall* 的值为 1（*ALL RESULTS: 1*），复选框中的所有选项都被选中。如果第二次点击，*selectall* 的值为 2，所有选项都被取消选中。第三次点击，*selectall* 的值为 3，复选框再次选中所有选项。第四次点击，*selectall* 的值为 4，没有选项被选中，依此类推。操作模式很清晰：对于 *selectall* = 0，除了设置默认值（如果有）外，没有执行任何操作；对于 *selectall* = (1, 3, 5, 7, ...)，复选框的所有选项都被选中；对于 *selectall* = (2, 4, 6, 8, ...)，没有选项被选中。程序逻辑如下：

-   对于 *selectall* 的 *奇数* 值，数据框行应使用表示复选框上手动选择选项的逻辑条件进行筛选。
-   对于 *selectall* 的 *偶数* 值，数据框行不应基于任何逻辑条件进行筛选，因为所有选项都被选中。
-   对于 *零*，使用默认值来筛选数据框行。

接下来的问题是：在 R 中我们如何区分偶数和奇数？当然有自定义函数可以做到这一点，但寻找它们是不必要的，也是浪费时间，因为有一个简单而基本的方法：*将值除以 2 并查看余数，如果余数为 0，则该值为偶数；如果余数为 1，则该值为奇数*。此外，R 提供了一个方便的符号来获取除法的余数，即 *双百分号 %%*。因此，条件 `input$selectall%%2 == 0` 对于 *selectall* 的偶数值为 *True*，对于奇数值为 *False*。

代码中会发现的另一个细节是奇怪的指令 `freezeReactiveValue(input, "result")`。这是什么？它不是严格必需的，如果省略，仪表板的功能仍然正确，但它增加了一个有用的功能，可以避免所谓的 *闪烁*，即当仪表板因某个输入元素被更改而更新可视化时，在重新配置期间，短时间内可能显示不一致结果的恼人情况。这就是闪烁，当一个临时的不一致状态变得可见时。函数 `freezeReactiveValue()` 会冻结响应式元素的图形更新，在我们的例子中是 `result`，直到所有响应式元素达到一致状态。按钮组件的代码如下。

```
observeEvent(input$selectall, {

# selectall 等于 0
  if(input$selectall == 0) return(NULL)

# selectall 的偶数值
  else if (input$selectall%%2 == 0)
  {
    freezeReactiveValue(input, "result")
    updateCheckboxGroupInput(session,"result","Result",
                             choices= sort(unique(him$Result)),
                             inline=TRUE)
  }
  else

# selectall 的奇数值
  {
    freezeReactiveValue(input, "result")
    updateCheckboxGroupInput(session,"result","Result",
                             choices= sort(unique(him$Result)),
                             selected= sort(unique(him$Result)),
                             inline=TRUE)
  }
})
```

## 16.1.3 HTML 数据表格

我们应该分析的最后一个细节涉及表格格式化，这可能隐藏着一个微小而微妙的难点。让我们看看这段代码摘录，为便于理解已简化：

```
output$exped <- DT::renderDT(DT::datatable(data= table_data(),
                                            options= list(
                                              ...
                                            )) %>% DT::formatStyle(
                                              columns= colnames(.$x$data),
                                              fontSize= '70%',
                                              textAlign= "center"))
```

这段代码执行数据表格的渲染（函数 `DT::renderDT()`）作为用户界面的输出元素。该函数要求渲染的数据为 HTML 格式，这是函数 `DT::datatable()` 的任务，它接收表格文本数据（矩阵或数据框）并将其转换为 HTML 表格。数据框由响应式对象 `table_data()`，我们通过 `filter()` 指令和原始数据框创建了它。生成的 HTML 表格应使用 `DT::formatStyle()` 函数进行格式化，例如减小字体大小并居中文本。这里出现了一个微妙的问题。`formatStyle()` 函数的第一个属性 `table` 需要一个 HTML 表格，即通过管道传递的、由 `datatable()` 创建的表格；属性 `columns` 用于指定要格式化的列名。我们想要格式化*所有列*；该如何指定呢？一个简单的解决方案是显式列出所有列名，这虽然可行，但并非通用方案。我们希望指定一种方式，让所有列都能自动格式化，这听起来不难，但实际上并不像看起来那么容易。为了清晰地理解这个问题，一个简单的示例会有所帮助。

首先，我们需要从 `datatable()` 创建的表格中获取所有列名。作为一个简单的示例，我们可以尝试仅使用 `datatable()` 处理数据框 *him*（即通过读取数据集生成的原始数据框），并结合常用的 R 函数 `colnames()`。然后，我们测试两个简单的操作：首先，我们格式化单列（即 *Year*），仅将其值标红；其次，我们尝试对所有列执行相同操作，使用 `colnames()` 获取列名列表，期望看到所有列的值都变为红色。

```
> colnames(him)
[1] "Year" "Season" "Host" "Nationalities" "Leader (s)" "Route(s)"
[7] "Result" "Smtrs" "Dead" "Exped ID" "Nation"
```

```
# 测试：
# 1) 仅格式化 Year 列，将其值标红
> datatable(data= him) %>% formatStyle(columns="Year",
                                       color='red')
# 2) 相同操作，但使用 colnames(.) 对所有列进行格式化
> datatable(data= him) %>% formatStyle(columns=colnames(.),
                                       color='red')
```

结果是，第一个测试正确地将 *Year* 列的值标红。但在第二个测试中，使用 *magrittr* 中常见的点符号来指定通过管道传递的数据位置时，没有任何值被标红。格式化未应用于任何列。这说明有些地方出了问题。正如前面所说，这个问题很微妙，它与 `datatable()` 生成的表格并非普通的 R 数据框有关，因此传统的管道点符号语法不起作用。需要一种特殊的语法：`.$x$data`，这意味着从通过管道传递的数据（点符号表示）中——它是一个 HTML 表格——提取 `datatable()` 使用的数据（`$data`），并从中获取所有列（`$x`）。这种语法确实不直观，但它是正确的，使用它我们就能在示例中将所有值标红。

```
datatable(data=him) %>% formatStyle(columns=colnames(.$x$data),
                                       color= 'red')
```

仪表板代码完全反映了我们在示例中讨论的内容，只是应用了不同的格式化操作。这个第二版 Shiny 仪表板的完整代码可在*附加在线材料 – 喜马拉雅数据库仪表板，第一版*中找到。图 16.1a、图 16.1b 和图 16.1c 展示了仪表板在默认配置、自定义年份范围、点击*全选*按钮以及选择部分国籍时的一些截图。显然，其可能性远不止于此。

### 16.2 第二版：选项卡、*Shinydashboard* 与网页抓取

第一版已经是一个可接受的仪表板，虽然简单但整洁，最重要的是，它仍然可以通过配置布局的众多样式选项进行高度自定义。不过，我们关注的是另一个方面。可视化内容密集，为了不让页面过长，一个初步的改进是引入*选项卡*，使其成为多页仪表板。这并不难，正如我们在上一章的第一个仪表板中看到的，整体页面组织保持不变，只是增加了一个主要元素 `tabsetPanel()` 和多个 `tabPanel()` 元素，每个选项卡对应一个独立的页面布局。我们不再详细解释，这与上一章没有区别，只是进行了一些调整。

### 16.2.1 Shiny Dashboard

我们转而考虑一个名为 *shinydashboard* 的新包，它有助于配置 Shiny 仪表板。它可能很有用且可靠，但人们常观察到它生成的仪表板看起来过于相似和传统，就像一个被无休止重复使用的模板。确实如此，但这主要是由于人们倾向于使用默认配置的某种惰性，因为实际上并没有硬性限制来个性化使用此包帮助生成的仪表板。正如我们之前观察到的，同样的批评也适用于所有使用预定义模板和主题的工具和解决方案，例如它也适用于 Bootswatch 主题，这些主题虽然很多，但在某种程度上仍趋向于风格同质化。对于许多预定义的调色板以及大多数商业仪表板开发产品也是如此，它们通常限制了自定义选项。事实是，从预设配置中选择既简单又快捷，而且几乎总是，在预定义的选项中，有几个明显优于其他选项，因此选择通常会落在那几个上。定义一种个性化的、非同质化的、不与常见模板雷同的风格和布局，比看起来要困难得多；它

# 珠峰探险（1921–2021）

年份范围

1921

2021

季节

- [x] 冬季
- [x] 春季
- [x] 夏季
- [x] 秋季

探险队员国籍：

- [x] 所有国籍

结果

- [ ] 事故
- [ ] 传闻中的尝试
- [ ] 条件恶劣
- [ ] 天气恶劣
- [ ] 未攀登
- [ ] 疾病，高原反应
- [ ] 物资短缺
- [ ] 时间不足
- [ ] 未到达大本营
- [ ] 其他，路线难度
- [x] 成功
- [x] 成功（声称）
- [ ] 成功（副峰，前峰）
- [ ] 未知

全选

显示 10 条记录

搜索：

| 年份 | 季节 | 主办方 | 国籍 | 领队 | 路线 | 结果 | 队员数 | 死亡人数 | 探险 ID |
|---|---|---|---|---|---|---|---|---|---|
| 2000 | 春季 | 尼泊尔 | 美国、澳大利亚、英国 | Andrew Lock | 南坳-东南山脊 | 成功 | 3 | 0 | EVER-000-01 |
| 2000 | 春季 | 尼泊尔 | 意大利、哈萨克斯坦 | Simone Moro | 南坳-东南山脊 | 成功 | 2 | 0 | EVER-000-02 |
| 2000 | 春季 | 尼泊尔 | 英国 | Gavin Bate | 南坳-东南山脊 | 成功 | 5 | 0 | EVER-000-04 |
| 2000 | 春季 | 尼泊尔 | 西班牙 | Manuel Gonzalez | 南坳-东南山脊 | 成功 | 3 | 0 | EVER-000-05 |
| 2000 | 春季 | 尼泊尔 | 西班牙 | Antoni Buxo | 南坳-东南山脊 | 成功 | 4 | 0 | EVER-000-06 |
| 2000 | 春季 | 尼泊尔 | 丹麦 | Henrik Hansen | 南壁 | 成功 | 5 | 0 | EVER-000-07 |
| 2000 | 春季 | 尼泊尔 | 波兰 | Anna Czerwinska | 南坳-东南山脊 | 成功 | 2 | 0 | EVER-000-08 |
| 2000 | 春季 | 尼泊尔 | 美国、加拿大 | Vernon Tejas | 南坳-东南山脊 | 成功 | 3 | 0 | EVER-000-11 |
| 2000 | 春季 | 尼泊尔 | 尼泊尔 | Babu Tshering (Babu Chiri) | 南坳-东南山脊 | 成功 | 2 | 0 | EVER-000-12 |
| 2000 | 春季 | 尼泊尔 | 美国 | Robert Hoffman | 南坳-东南山脊 | 成功 | 13 | 0 | EVER-000-14 |

显示第 1 至 10 条，共 1,136 条记录

上一页 1 2 3 4 5 ... 114 下一页

探险次数

![](img/f55a40b4f225930378277f4325652a27_329_0.png)

死亡人数

![](img/f55a40b4f225930378277f4325652a27_329_1.png)

(a)

图 16.1 (a) 默认配置布局，年份范围 2000–2021。(b) 点击全选按钮。(c) 仅选择意大利、美国和英国。

# 珠峰探险（1921–2021）

年份范围

季节

- [x] 冬季
- [x] 春季
- [x] 夏季
- [x] 秋季

探险队员国籍：

- [x] 所有国籍

结果

- [x] 事故
- [x] 传闻中的尝试
- [x] 条件恶劣
- [x] 天气恶劣
- [x] 未攀登
- [x] 疾病，高原反应
- [x] 物资短缺
- [x] 时间不足
- [x] 未到达大本营
- [x] 其他
- [x] 路线难度
- [x] 成功
- [x] 成功（声称）
- [x] 成功（副峰，前峰）
- [x] 未知

显示 10 条记录

搜索：

| 序号 | 年份 | 季节 | 主办方 | 国籍 | 领队 | 路线 | 结果 | 队员数 | 死亡人数 | 探险 ID |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1921 | 春季 | 中国 | 英国、加拿大 | C. K. Howard-Bury | 北、东、西坡 | 未攀登 | 2 | EVER-1921-01 |
| 2 | 1922 | 春季 | 中国 | 英国、澳大利亚 | Charles G. Bruce | 北坳北壁 | 疾病，高原反应 | 7 | EVER-1922-01 |
| 3 | 1924 | 春季 | 中国 | 英国 | Edward F. Norton | 北坳北壁-诺顿至旁峰 / 北坳-东北山脊-拉特利奇历史路线 | 事故 | 4 | EVER-1924-01 |
| 4 | 1933 | 春季 | 中国 | 英国 | Hugh Ruttledge | 北坳北壁 | 路线难度 | 0 | EVER-1933-01 |
| 5 | 1934 | 春季 | 中国 | 英国 | Maurice Wilson | 北坳 | 事故 | 1 | EVER-1934-01 |
| 6 | 1935 | 夏季 | 中国 | 英国、新西兰 | Eric Shipton | 北坳冰瀑至23000英尺 / 西坡冰瀑 | 条件恶劣 | 0 | EVER-1935-01 |
| 7 | 1936 | 春季 | 中国 | 英国 | Hugh Ruttledge | 北坳 | 天气恶劣 | 0 | EVER-1936-01 |
| 8 | 1938 | 春季 | 中国 | 英国 | H. W. Tilman | 东绒布冰川北坳 / 绒布冰川北坳北壁 | 条件恶劣 | 0 | EVER-1938-01 |
| 9 | 1947 | 春季 | 中国 | 加拿大 | Earl Denman | 北坳 | 天气恶劣 | 0 | EVER-1947-01 |
| 10 | 1950 | 秋季 | 尼泊尔 | 美国、英国 | Charles Houston | 昆布冰川冰瀑 | 未攀登 | 0 | EVER-1950-01 |

显示第 1 至 10 条，共 2,213 条记录

上一页 1 2 3 4 5 ... 222 下一页

![](img/f55a40b4f225930378277f4325652a27_330_0.png)

![](img/f55a40b4f225930378277f4325652a27_330_1.png)

(b)

图 16.1（续）

## 珠峰探险活动（1921–2021）

| 年份 | 季节 | 举办地 | 国籍 | 领队 | 路线 | 结果 | 登顶人数 | 死亡人数 | 探险编号 |
|---|---|---|---|---|---|---|---|---|---|
| 1921 | 春季 | 中国 | 英国、加拿大 | C. K. Howard-Bury | 西脊柱、南坳 | 未登顶 | 2 | | EVER-1921-01 |
| 1922 | 春季 | 中国 | 英国、澳大利亚 | Charles G. Bruce | 北坳、东北壁 | 雪崩、高原反应 | 7 | | EVER-1922-01 |
| 1924 | 春季 | 中国 | 英国 | Edward F. Norton | 北坳至东北壁至东北山脊/北坳东北山脊-马洛里至顶峰 | 事故 | 4 | | EVER-1924-01 |
| 1933 | 春季 | 中国 | 英国 | Hugh Ruttledge | 北坳北壁 | 路线困难 | | | EVER-1933-01 |
| 1934 | 春季 | 中国 | 英国 | Maurice Wilson | 北坳 | 事故 | 1 | | EVER-1934-01 |
| 1935 | 夏季 | 中国 | 英国、新西兰 | Eric Shipton | 北坳冰川至冰瀑/西侧冰瀑 | 条件恶劣 | | | EVER-1935-01 |
| 1936 | 春季 | 中国 | 英国 | Hugh Ruttledge | 北坳 | 天气恶劣 | | | EVER-1936-01 |
| 1938 | 春季 | 中国 | 英国 | H. W. Tilman | 东绒布冰川至山口/主绒布冰川北坳北壁 | 条件恶劣 | | | EVER-1938-01 |
| 1939 | 秋季 | 尼泊尔 | 美国、英国 | Charles Houston | 昆布冰川冰瀑 | 未登顶 | | | EVER-1939-01 |
| 1950 | 秋季 | 尼泊尔 | 英国、新西兰 | Eric Shipton | 昆布冰川-昆布冰瀑 | 路线困难 | | | EVER-1950-01 |

显示第 1 至 10 条，共 275 条记录

上一页 1 2 3 4 5 ... 28 下一页

## 探险活动

![](img/f55a40b4f225930378277f4325652a27_331_0.png)

## 死亡人数

![](img/f55a40b4f225930378277f4325652a27_331_1.png)

(c)

图 16.1（续）

这需要投入大量的时间和精力，进行多次尝试和调整，同时还需要对细节给予极大的关注。该领域的专业人才之所以常常供不应求，并非偶然。

为了我们的示例，我们将使用 *shinydashboard* 并应用一些个性化设置，以期展示其众多可能性中的一瞥。该库为用户界面的典型组件提供了几个特定函数，这也是将其清晰组织在单独模块中的另一个原因：函数 `dashboardHeader()`、`dashboardSidebar()`、`dashboardBody()` 和 `dashboardPage()` 分别对应于页头、侧边栏、主体和页面等组件。组织的参考模式如下：

```
dashboardPage(
    dashboardHeader(),
    dashboardSidebar(),
    dashboardBody()
)
```

更好的组织方式是使用变量来处理仪表板的不同部分。让我们从用户界面开始看看如何操作。与其像我们之前所做的那样，将所有用户界面组件定义为单个 `ui` 对象的值，我们可以将用户界面的不同组件分配给特定的变量，并使用这些特定变量来组织仪表板，而不是使用通用的 `ui` 变量。一个例子是使用以下定义：

- *页头* (`header <- dashboardHeader()`)：我们用它来定义仪表板页头的所有特性。
- *侧边栏* (`sidebar <- dashboardSidebar()`)：用于侧边栏的所有特性，例如 `sidebarMenu()` 元件和小部件。
- *主体* (`body <- dashboardBody()`)：用于与主页面、图形对象、表格相关的所有特性，以及对于多页面仪表板的 `tabsetPanel()` 和特定的标签页布局。

最后，由于运行 Shiny 应用需要调用 `shinyApp(ui, server)`，所有特定变量应与 `dashboardPage()` 结合，形成标准的通用 `ui` 变量。

```
ui <- dashboardPage(header, sidebar, body, skin = "blue")

shinyApp(ui, server)
```

对于样式个性化，存在一些预定义的 *皮肤*，"blue" 是标准皮肤，其他还有 "black"、"purple"、"green"、"red" 和 "yellow"。然而，这些皮肤之间的差异仅限于页头面板颜色以及稍许其他变化。

这会产生最明显的同质化效果，除了布局组织之外；以这种方式生成的仪表板本质上都是相似的，大多数具有蓝色页头，但选择不同的皮肤几乎不会带来任何改变。要实现真正的个性化，至少需要处理 CSS 样式表，就像处理传统网站或应用程序一样。可以将自定义 CSS 样式表连接到仪表板，也可以使用内联定义（例如，`tags$head(tags$style(HTML('...')))`），这是 Shiny 中转换 CSS 声明的语法。在下面的摘录中，我们更改了背景和字体颜色。技术细节可在包 `shinydashboard` 的官方文档（http://rstudio.github.io/shinydashboard/appearance.html）中找到，其中包含此处未介绍的其他功能。

```
tags$head(tags$style(HTML('
    .skin_blue, .sidebar-menu, #season a {
        color: #e6e5e3;
        background-color: #2b447a;
    }
    .skin_blue, .shiny-options-group span {
        color: #e6e5e3;
    }
    .skin_blue, .control-label {
        color: #e6e5e3;
    }
    .skin_blue, .checkbox span {
        color: #e6e5e3;
    }
'))),
```

### 16.2.2 HTML 表格的网页抓取

我们现在来探讨此仪表板版本的第二个主要新特性，即 *HTML 表格的网页抓取*。通过此功能，我们希望利用网站上免费提供的表格信息来丰富仪表板，而无需下载这些信息并转换为本地 CSV 数据集以进行传统数据导入。这正是网页抓取技术和工具在直接从网络源检索信息方面发挥作用的地方。或者，我们也可以使用 API（*应用程序编程接口*），即在线源所有者提供的特定函数，以允许远程用户访问信息。如果可用，API 是访问在线信息的最佳选择，但如果不可用，网页抓取可能会有所帮助。通过网页抓取技术，数据直接从 HTML 源中收集，通过选择要收集的元素来实现。

然而，有必要了解，网页抓取作为一种从公共源收集信息的方式，其合法性一直存在无休止的争论。公共网站上的信息是自由可访问的，这在技术上意味着用户可以将其下载到本地进行阅读，但是，公共源上的信息仍然是专有信息，通过自动工具进行程序化收集是否可接受是值得商榷的。如果网络服务器因大量数据收集（可能是系统性重复的）而严重过载，可能导致性能下降，这是合理的担忧。同样，对于用户单独访问在线信息（这是网站上线的原因）与通过自动手段进行程序化信息收集（这不是网站的目的）之间的根本区别，也存在合理的疑问。简而言之，网页抓取通常并非被禁止或是一种可能非法的偷偷摸摸的行为，它通常由标准库和工具（例如，R 和 Python 数据科学库）提供，但在线源所有者可能会决定阻止此类活动，甚至如果检测到系统性的网页抓取活动，会将源 IP 地址列入黑名单。例如，不要试图抓取亚马逊的数据，他们不会容忍这种尝试。

无论如何，出于我们的目的和示例，我们并不关心系统性地抓取大量数据或所有者禁止抓取尝试的专有数据，而是将注意力集中在最无害和简单的在线数据上：*来自静态页面的 HTML 表格*。这很容易做到且没有问题，由 JavaScript 生成的动态内容更难检索，你可以尝试而不用担心引发愤怒的反应。

我们希望从两个 HTML 表格中检索数据，一个来自维基百科页面“攀登珠穆朗玛峰死亡人员名单”（https://en.wikipedia.org/wiki/List_of_people_who_died_climbing_Mount_Everest），涉及探险活动中发生的致命事故；另一个来自 *喜马拉雅数据库*，通过选择珠峰代码（*Peak ID: EVER*）的 *山峰攀登报告*（https://www.himalayandatabase.com/scripts/peaksrmtr.php），该报告提供了珠峰探险队成员的完整名单（截至撰写时，共 11,341 名成员）。

让我们考虑通过 R 功能检索这些数据并将其插入 Shiny 仪表板的基本逻辑。首先，我们需要 *rvest* 包，它包含在 *tidyverse* 中。总体思路是，我们读取与某个 URL 对应的 HTML 页面，然后从页面源中检索我们感兴趣的表格并将其转换为数据框。让我们考虑维基百科表格的相应代码：

```
library(rvest)

# 读取 HTML 页面
```

## 310 | 16 高级 Shiny 仪表板

```r
url <- ("https://en.wikipedia.org/wiki/
        List_of_people_who_died_climbing_Mount_Everest")
webpage <- read_html(x=url)

# 从 HTML 源代码中检索表格

data <- html_elements(webpage, 'table.wikitable')
data <- html_table(data, header= TRUE)

# 将其转换为数据框

dead_him <- data %>%
  bind_rows() %>%
  as_tibble()
```

第一条指令只是将我们希望读取的表格所在页面的 URL 赋值给一个变量（`url`）。然后，使用函数 `read_html()` 读取页面的 HTML 源代码；第一个属性（`x`）应该是一个本地路径或 URL。赋值给变量 `webpage` 的结果是 XML 格式（一种常用于 Web 内容的结构化格式）。图 16.2 显示了使用 RStudio 查看器可视化的部分 XML 文件，主标签 `<html>` 位于顶部，包含标签 `<head>`（HTML 页面的头部）和标签 `<body>`（页面内容）。

接下来的指令是 `html_elements(webpage, 'table.wikitable')`，其中 `html_elements()` 是来自 rvest v.1.0.0 的新函数，取代了之前名为 `html_nodes()` 的函数。这是关键步骤，因为在这里我们指定了要检查的页面（变量 `webpage`），最重要的是，指定了包含我们想要的表格的特定 HTML 元素。有多种方法可以指定 HTML 元素，可以通过 CSS 选择器或 XPath 表达式。我们使用了 CSS 选择器，即 `'table.wikitable'`。让我们看看如何识别它。使用 Web 浏览器（示例中使用了 Chrome）打开对应 URL 的页面。然后，你应该寻找用于 HTML 检查的开发者工具。所有现代 Web 浏览器都以某种方式提供了此类工具，对于 Chrome，可以从菜单 View-Developer 中找到。

| 名称 | 类型 | 值 |
| :--- | :--- | :--- |
| `<html>` | list [2] (S3: xml_document, xr | 长度为 2 的列表 |
| `<head>` | list [2] (S3: xml_node) | 长度为 2 的列表 |
| `<body>` | list [2] (S3: xml_node) | 长度为 2 的列表 |
| (xml attributes) | character [3] | 'client-nojs vector-feature-l |
| (attributes) | list [2] | 长度为 2 的列表 |
| names | character [2] | 'node' 'doc' |
| class | character [2] | 'xml_document' 'xml_node' |

图 16.2 通过网页抓取获得的 HTML 页面的 XML 表示摘录。

（在 MacOS 上使用，如果使用 Windows 则类似）。从中选择 *Inspect Element*，或者，右键单击页面，从上下文菜单中再次选择 *Inspect Element*。出现的是 Chrome 的标准工具，用于检查网页的元素，其他浏览器如 Firefox 和 Bing 也有类似的工具。现在，让我们看看图 16.3。

在菜单栏的最左侧，有诸如 Elements、Console 和 Sources 等项目，有一个小的 *带箭头和方块的图标*，单击它，它会变蓝，这意味着我们可以通过将鼠标悬停在每个元素上来选择页面元素。当鼠标悬停在一个元素上时，它会被高亮显示，

![](img/f55a40b4f225930378277f4325652a27_336_0.png)

**图 16.3** 通过 Chrome 的 Inspect Element 工具选择表格元素。

并且工具提示将显示其属性。在底部的面板中（选择了 *Elements* 菜单），会显示相应的源代码，显示 HTML 标签和元素。

现在是棘手的一步。我们需要做的是选择 HTML `table` 元素，为此需要一定的耐心，因为你很可能会在捕获表格之前选择许多其他元素（尝试将鼠标悬停在表格边框上，这样会更容易）。此时，你会看到整个表格（且仅表格）被高亮显示，相应的工具提示将为你提供所需的信息（图 16.3 正好显示了该工具提示）。在我们的例子中，它指出 CSS 选择器是 `table.wikitable.sortable.jquery-tablesorter`。我们快完成了，现在我们应该尝试用 R 代码进行选择。我们尝试在控制台（或在脚本中当然也可以）执行带有该选择器的函数 `html_elements()` 并查看结果。

```r
data <- html_elements(webpage,
                      'table.wikitable.sortable.jquery-tablesorter')
```

检查结果，我们发现如下：

```
> data
{xml_nodeset (0)}
```

它是空的（`{xml_nodeset (0)}`），意味着选择器没有捕获到表格。应该调整它，尝试通过删除最后一部分使其更通用，只保留 `table.wikitable.sortable`。我们像之前那样再次检查。

```r
data <- html_elements(webpage,'table.wikitable.sortable')
> data
{xml_nodeset (1)}
[1] <table class="wikitable sortable"><tbody>\n<tr>\n<th>Name\n</th>\n<th>Date\n</th>\n<th align=" ...
```

现在结果有内容了，查看它，我们很容易认出这就是表格（我们看到了 `table` 标签，带有列名 *Name*、*Date* 等的 `tbody` 标签）。

所以，我们得到了表格，仅使用 `table.wikitable` 作为选择器也会得到相同的结果。

或者，在这种情况下，我们本可以反向进行，即，知道我们正在寻找一个表格，我们可以立即尝试仅使用 `table` 选择器进行搜索，这是一个合理的猜测，尽管并不总是正确。让我们看看通过这种方式得到的结果。

```r
> data <- html_elements(webpage, 'table')

> data
{xml_nodeset (10)}
[1] <table class="plainlinks metadata ambox mbox-small-left ambox-notice" role="presenta...
[2] <table class="wikitable sortable"><tbody>\n<tr>\n <th>Name\n</th>\n<th>Date\n</th>\...
[3] <table class="nowraplinks mw-collapsible expanded navbox-inner" style="border-...
[4] <table class="nowraplinks hlist mw-collapsible mw-collapsed navbox-inner" style=...
[5] <table class="nowraplinks navbox-subgroup" style="border-spacing:0"><tbody>\n<tr>\...
...
[10] <table class="nowraplinks navbox-subgroup" style="border-spacing:0"><tbody>\n<tr>\...
```

结果有 10 个元素对应于 `table` 选择器（`{xml_nodeset (10)}`），并且很容易从列表中识别出正确的是第二个，`data[2]`（它显示了 `tbody` 标签，`Name`，`Date`）。我们还看到类是 `wikitable sortable`，可以组合形成我们通过第一种方法找到的选择器 `table.wikitable.sortable`。

作为第三种可能性，可以使用 `SelectorGadget` 工具（https://rvest.tidyverse.org/articles/selectorgadget.html），这是一个 Chrome 和其他浏览器的扩展程序，有助于找到与 HTML 页面元素关联的选择器。即使在这种情况下，方法也是纯粹经验性的，你应该使用该工具进行尝试，直到捕获到表格。通常，它工作得很好，但在这种特定情况下，结果证明比前两种解决方案更不容易，但无论如何，值得一试。

无论哪种方式，我们将 HTML 表格放入变量 `data`，在获得数据框之前只剩下最后一步。函数 `html_table()` 提供表格数据，然后使用常见的 R 函数 `bind_rows()` 和 `as_tibble()`，对应于原始表格的数据框就准备好了。

```r
data <- html_table(data, header= TRUE)
dead_him <- data %>%
  bind_rows() %>%
  as_tibble()
```

为了详细解释，使用 `html_table()` 我们已经获得了转换为 R 对象的结果，但有一个注意事项。如果我们查看变量 `data` 的内容或其数据类型，我们会发现它是 `list` 类型，而不是 `dataframe` 类型。它需要一个非常简单的转换，连接行（`bind_rows()`）并转换数据类型（`as_tibble()`）。图 16.4 显示了对应于原始 Wikipedia 表格的最终 R 数据框。

314 | 16 高级 Shiny 仪表板

| 姓名 | 日期 | 年龄 | 远征队 | 国籍 | 死因 | 地点 | 参考文献 |
|---|---|---|---|---|---|---|---|
| Dorje | 1922年6月7日 | | 1922年英国珠穆朗玛峰远征队 | 尼泊尔 | 雪崩 | 北坳下方 | [8] |
| Lhakpa | 1922年6月7日 | | 1922年英国珠穆朗玛峰远征队 | 尼泊尔 | 雪崩 | 北坳下方 | [8] |
| Norbu | 1922年6月7日 | | 1922年英国珠穆朗玛峰远征队 | 尼泊尔 | 雪崩 | 北坳下方 | [8] |
| Pasang | 1922年6月7日 | | 1922年英国珠穆朗玛峰远征队 | 尼泊尔 | 雪崩 | 北坳下方 | [8] |
| Pema | 1922年6月7日 | | 1922年英国珠穆朗玛峰远征队 | 尼泊尔 | 雪崩 | 北坳下方 | [8] |

图 16.4 通过网页抓取从 HTML 页面获得的第一个数据框。

对于要通过网页抓取获得的第二个表格，我们以类似的方式进行，只有一个区别，即来自喜马拉雅数据库的网页是通过 PHP 脚本从初始选择 *Peak Ascent Report* 并指定特定的 *Peak ID* 动态生成的。我们不深入探讨动态页面的网页抓取技术细节，如果你想系统地抓取许多动态生成的网页，这是必需的，但我们以最简单的方式处理这个问题，即简单地手动将喜马拉雅数据库生成的 HTML 页面保存到本地。所以，现在我们的页面是本地资源，而不是通过 URL 访问，除了这个细节，过程与之前看到的相同。

这次我们从仅使用 `table` 作为选择器开始寻找正确的 CSS 选择器。以下是我们得到的结果。

```r
url2 <- ("datasets/Himalaian_expeditions/
Himalayan Database Expedition Archives of Elizabeth Hawley.html")

webpage2 <- read_html(url2)

data2 <- html_elements(webpage2, 'table')

data2
{xml_nodeset (5)}
[1] <table width="100%" border="0" cellspacing="0" cellpadding="0"><tbody>\n<tr>\n<td bgcolor="#2F ...
[2] <table width="100%" border="0" cellspacing="0"><tbody><tr>\n <td width="15"></td>            <td ...
[3] <table width="100%" height="79%" border="0" cellpadding="10" cellspacing="0"><tbody><tr>\n<td ...
[4] <table width="100%" height="100%" border="0" cellpadding="5"> <tbody><tr>\n<td valign="top">\n< ...
[5] <table id="Peaks" border="1"><tbody>\n<tr>\n <th style="width: 40px" align="left"><small> Peak  ...
>
```

我们在页面中找到了五个对应于选择器 `table` 的 HTML 表格，同样很容易识别出我们正在寻找的是哪一个：它是第五个（即 `data2[5]`），其 HTML id 等于 *Peaks*，第一列名为 *Peak*，以此类推。HTML id 与 *class* 不同，我们在之前的表格中遇到过 class，但它也可以作为选择器的一部分，只需在前面加上井号 #，因此更具体的选择器应该是 `table #Peaks`。在本例中，我们使用 `data2[5]`。它应该通过 `data2 <- html_table(data2[5], header=TRUE)` 转换为 R 对象，并使用 `bind_rows()` 和 `as_tibble()` 从列表类型转换为 *dataframe* 类型（参见图 16.5）。

完整的代码可在 *附加在线材料 – 喜马拉雅数据库仪表板，第二版* 中找到。图 16.6a、图 16.6b 和图 16.6c 展示了三个屏幕截图，第一个是 *Expeditions* 选项卡，第二个是 *Summiteers* 选项卡，其中包含来自喜马拉雅数据库网页的表格，第三个是 *Fatalities* 选项卡，其中包含来自维基百科网页的表格。

### 16.2.3 Shiny 仪表板与 Altair 图形集成

在本仪表板的第三版中，我们引入了一项高级改进，即能够将交互式 Altair 图形集成到 Shiny 仪表板中。这既令人感兴趣，因为 Altair 具有卓越的质量和特性，同时也具有挑战性。Shiny 基于 R 环境，而 Altair 是一个 Python 库。

| Peak | Name | Yr/Seas | Date | Time | Citizenship | Sex | Age | Oxy | Dth | Host |
|---|---|---|---|---|---|---|---|---|---|---|
| EVER | Tenzing Norgay | 1953 Spr | May 29 | 11:30 | India | M | 39 | Y | • | Nepal |
| EVER | Edmund Percival Hillary | 1953 Spr | May 29 | 11:30 | New Zealand | M | 33 | Y | • | Nepal |
| EVER | Juerg P. Marmet | 1956 Spr | May 23 | 14:00 | Switzerland | M | 28 | Y | • | Nepal |
| EVER | Ernst Schmied | 1956 Spr | May 23 | 14:00 | Switzerland | M | 31 | Y | • | Nepal |
| EVER | Adolf (Dolf) Reist | 1956 Spr | May 24 | 11:00 | Switzerland | M | 35 | Y | • | Nepal |
| EVER | Hans-Rudolf Von Gunten | 1956 Spr | May 24 | 11:00 | Switzerland | M | 27 | Y | • | Nepal |

**图 16.5** 通过网页抓取从 HTML 页面获得的第二个数据框。

![](img/f55a40b4f225930378277f4325652a27_341_0.png)

(a)

图 16.6 (a) Expeditions 选项卡，默认可视化。(b) Summiters 选项卡，来自喜马拉雅数据库网页的表格。(c) Fatalities 选项卡，来自维基百科网页的表格。

## 珠峰远征与死亡事故 (1921-2021)

年份范围
1921
1947
1963
1989
2015
2021

EXPEDITIONS
SUMMITERS
FATALITIES

显示 10 条记录

搜索：

季节
☑ 冬季 ☑ 春季
☑ 夏季 ☑ 秋季

| # | Peak | Name | Year | Season | Date | Time | Citizenship | Sex | Age | Oxy | Dhk | Host |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | EVER | Tenzing Norgay | 1953 | Spr | May 29 | 11:30 | India | M | 39 | Y | - | Nepal |
| 2 | EVER | Edmund Percival Hillary | 1953 | Spr | May 29 | 11:30 | New Zealand | M | 33 | Y | - | Nepal |
| 3 | EVER | Jean P. Karrer | 1956 | Spr | May 23 | 14:00 | Switzerland | M | 28 | Y | - | Nepal |
| 4 | EVER | Ernst Schmied | 1956 | Spr | May 23 | 14:00 | Switzerland | M | 31 | Y | - | Nepal |
| 5 | EVER | Adolf (Dolfi) Reis | 1956 | Spr | May 24 | 11:00 | Switzerland | M | 33 | Y | - | Nepal |
| 6 | EVER | Hans Rudolf von Gunten | 1956 | Spr | May 24 | 11:00 | Switzerland | M | 27 | Y | - | Nepal |
| 7 | EVER | Gonpo (Mentzu) | 1960 | Spr | May 25 | 02:00 | China | M | 23 | Y | - | China |
| 8 | EVER | Wang Fuzhou | 1960 | Spr | May 25 | 02:00 | China | M | 25 | Y | - | China |
| 9 | EVER | Qu Yinhua | 1960 | Spr | May 25 | 02:00 | China | M | 24 | Y | - | China |
| 10 | EVER | Nawang Gombu | 1963 | Spr | May 01 | 13:00 | India | M | 27 | Y | - | Nepal |

远征队员国籍：

☑ 所有国籍

结果
☑ 事故
☑ 传闻中的尝试
☑ 未成功的尝试

显示第 1 至 10 条，共 11,341 条记录

上一页 1 2 3 4 5 ... 1,135 下一页

(b)

图 16.6（续）

## 珠峰远征与死亡事故 (1921-2021)

(c)

## 图 16.6（续）

事实是，近年来 R 和 Python 之间的可集成性已显著提高，但这仍然是一项具有挑战性的任务。因此，请准备好应对一些困难，这也源于将 Altair 集成到 Shiny 中的可能性相对较新，部分基于 Altair 背后的技术 Vega-Lite 的新发展，尚未有严格的文档记录，且可用示例很少。然而，这些困难在很大程度上是可预见的，其目标绝对值得付出努力。我们将像往常一样逐步进行。

### 16.2.4 Altair 和 Reticulate：安装与配置

首先，建议仔细遵循官方文档给出的安装说明（https://vegawidget.github.io/altair/index.html 和 https://vegawidget.github.io/altair/articles/installation.html）。特别是，建议严格遵守 *Installation* 中描述的步骤，因为仅从 CRAN 安装 R 包 *altair* 是不够的，必须执行一些在 R 环境中使用 Python 函数的基本操作。为此，专门开发了 R 包 *reticulate*，它充当从 R 脚本到本地安装的 Python 执行环境的接口。至少对于初始测试，使用 *mamba*、*conda* 或 *pip* 包管理器创建一个 Python 虚拟环境并将其命名为 Altair 文档中使用的名称（*r-reticulate*）是有用的，因为当 R 前端和 Altair 之间的接口被激活时，该名称是默认名称。这样可以减少需要进行的配置。虚拟环境应安装 Python 以及 Python 版本的 *altair* 包所需的所有依赖项。如果已经存在用于数据科学项目的虚拟环境，克隆它并将其命名为 *r-reticulate* 可能是一个不错的选择。在虚拟环境中安装 Altair 应使用 *特定的安装函数* `altair::install_altair()` *从 R 控制台* 执行。可能会发生错误，提示某些依赖项版本之间存在不一致；在继续之前必须修复所有此类错误（例如，在撰写本文时，使用 Altair 版本 4.2.0，需要将 Python 包 *jsonschema* *降级* 到 4.0 之前的版本）。

最后一步是将 R 与 Python 的接口 *reticulate* 与刚刚创建和配置的虚拟环境 *r-reticulate* 关联起来。技术文档建议通过手动编辑配置文件 *.Rprofile* 来设置它。另一种可能性是使用以下代码，假设已经创建了 *mamba* 或 *conda* 虚拟环境，它将系统变量 *RETICULATE_PYTHON* 设置为使用 *r-reticulate* 虚拟环境。

320 | 16 高级 Shiny 仪表板

```
library(tidyverse)
py_bin <- reticulate::conda_list() %>%
    filter(name == "r-reticulate") %>%
    pull(python)

Sys.setenv(RETICULATE_PYTHON = py_bin)
library(reticulate)
```

还有第三种方式，通过使用 RStudio 开发 Shiny 仪表板，您可能已经定义了一个新的 R 项目（如果没有，建议这样做）。在这种情况下，可以通过菜单 *Tools – Project Options* 指定本地项目配置。在侧边栏上，选择 *Python*，并从 *Virtual environments* 或 *Conda environments* 选项卡（如果您使用 *pip* 则选前者，如果使用 *conda* 则选后者）中选择 *r-reticulate* 虚拟环境来编辑 *Python interpreter*。

当所有安装步骤完成后，建议使用一个简单的仪表板测试其正常运行。下一节将提出一个。

### 16.2.5 用于测试 Shiny-Altair 集成的简单仪表板

带有 Altair 图形的 Shiny 仪表板示例相当稀少，而且通常已过时且不再工作，因为它们基于 Altair 版本 3，但已被版本 4 取代，版本 4 已弃用了一些以前需要的函数，现在由包 *vegawidget* 的原始函数替代，Altair 充当其接口。

在此，我们展示一个用于测试目的的非常简单的 Shiny 仪表板，它集成了一个 Altair 条形图。关注点在于：

- 使用来自包 *vegawidget* 的函数，替代来自包 *altair* 的旧函数（`vegawidget::vegawidgetOutput()` 和 `vegawidget::renderVegawidget()`）。建议保留带有包表示法（`vegawidget::`）的完整语法，以避免冲突或歧义。
- 使用函数 `as_vegaspec()` 将 Altair 图形转换为 *Vega 格式*（即 *vega spec*），使其与包 *vegawidget* 的渲染和输出功能兼容。

我们还建议在测试此简化仪表板的功能之前，不要继续使用我们完整的喜马拉雅远征仪表板的第三版。

```
library(shiny)
library(reticulate)
library(vegawidget)
library(altair)
```

### 16.3 第三版：Altair 图形

通过 Shiny 与 Altair 的正确集成，我们终于可以用静态和交互式的 Altair 图形来扩展仪表板的先前版本。由于 Altair 原本使用 Python 语法，与 R 环境不兼容，因此需要对其语法进行一些特殊调整。主要的语法更改有两点：

- *点号*：这是 Python 中用于连接库、函数和方法名称的传统符号（例如，`alt.Chart()`，其中 `alt` 是 `altair` 库的别名，`Chart()` 是 Altair 函数）。点号与 R 语法不兼容，需替换为美元符号 `$`（例如，`alt.Chart()` 变为 `alt$Chart()`）。
- *逻辑条件*：使用 `datum` 模块来识别源数据框的逻辑条件需要用*引号*括起来重写。例如：`.transform_filter(datum.Year<2010)` 应写为 `$transform_filter('datum.Year < 2010')`。不过，对于字母数字值，Altair 要求用引号标出。逻辑条件的引号和字母数字值的引号不能是相同的符号，否则表达式会产生歧义。必须使用不同的符号，例如：`.transform_filter(datum.Country == 'United States')` 可以重写为 `$transform_filter("datum.Country == 'United States'")` 或等效地 `$transform_filter('datum.Country == "United States"')`。

此外，为了在 Python 中使用 `datum` 模块，需要通过 `from altair import datum` 来导入它，这是 R 无法识别的 Python 指令。为此，R 包 `reticulate` 可以提供帮助，因为它专门设计用于在 R 环境中运行 Python 命令。我们可以通过以下命令执行 Python 导入操作：`py_run_string("from altair import datum")`。

记住这些注意事项，我们就能像定义 ggplot 图形一样，为 Shiny 仪表板定义 Altair 图形：首先，在用户界面中定义输出元素，然后在服务器逻辑中使用读取数据和创建图形的 Altair 脚本进行渲染。所有这些都在正确的响应式上下文中完成。

自定义函数，就像我们为 ggplot 图形所做的那样，仍然有用且推荐使用，有助于管理响应式上下文，并增强代码的组织性和可读性。

让我们从*用户界面*开始考虑仪表板。我们想在 *Summiteers* 选项卡中添加一些 Altair 图形，该选项卡目前只有探险队员的表格。我们将创建四个 Altair 图形，最终通过 Altair 函数 `hconcat()` 和 `vconcat()` 或等效的管道符号 `|` 和 `&` 组合成一个。结果将是一个 HTML/JSON 格式的单一图形。

因此，用户界面只需要一个由 `vegawidget::vegawidgetOutput` 定义的输出元素，标识符为 `climb_altair`，图形被放置在与之前其他选项卡中的 ggplot 图形相同的 *fluidRow* 中，位于表格上方。

```r
tabPanel("SUMMITERS",
  fluidRow(
    br(),
    vegawidget::vegawidgetOutput("climb_altair"),
    p(),hr(),
    column(12, DTOutput("climb"))
  )
),
```

现在*服务器逻辑*从图形渲染开始。输出元素引用为 *output$climb_altair*，渲染使用函数 *vegawidget::renderVegawidget()*。为了创建 Altair 图形，我们定义了一个名为 *plot_climb()* 的自定义函数，它有三个属性，对应于我们将要生成的图形类型所需的不同数据框。这些属性是 *data_climb1()*、*data_climb2()* 和 *data_climb3()*，相应的数据框已通过常见的数据整理操作准备好。

```r
vegawidget::renderVegawidget(plot_climb(
  data_climb1(),
  data_climb2(),
  data_climb3()
)) -> output$climb_altair
```

现在我们来考虑数据框。它们源自 *climb_him*，即通过网页抓取从本地保存的喜马拉雅数据库网页读取的数据。

我们从 *data_climb1* 开始。这需要一个简单的数据聚合，按国籍（*Citizenship* 列）对行进行分组。统计每个国籍的成员数量，并将值存储在新列 *Num_summit* 中。为简单起见，省略成员少于 100 人的国籍。这些数据将用于生成一个条形图，每个条形顶部显示数值。

```r
data_climb1 <- reactive(climb_him %>%
  group_by(Citizenship) %>%
  summarize(Num_summit=n()) %>%
  filter(Num_summit > 100))
```

接下来是 *data_climb2()*，比前一个稍微复杂一点。我们将 *Year* 从 *Season* 中分离出来，并将 *Year* 转换为数值类型。然后，按姓名和国籍分组，并统计每个姓名出现的次数。这告诉我们每位登山者参加的探险次数。同样，为简单起见，我们选择参加过 10 次以上探险的人，并按探险次数排序。这个数据框将用于两个条形图：一个是尼泊尔夏尔巴人的，可以预见他们拥有最多的探险次数；另一个是非尼泊尔登山者的。

```r
reactive(climb_him %>%
    separate('Yr/Seas',
        into = c('Year', 'Season'),
        sep = ' ') %>%
    mutate(Year= as.integer(Year)) %>%
    group_by(Name, Citizenship) %>%
    summarize(Num_summit= n()) %>%
    filter(Num_summit >= 10) %>%
    arrange(desc(Num_summit))) -> data_climb2
```

最后是第三个数据框 *data_climb3()*，这次明显比其他两个更复杂。和之前一样，我们将 *Year* 从 *Season* 中分离出来并转换数据类型；然后，我们删除 *Time* 列中没有有效值的行，因为它们指的是看似无关的条目，这些条目总是重复的，会在后续操作中造成问题。

现在是最棘手的部分。我们按姓名分组*而不进行聚合*（没有使用 `summarize()`），并统计每个人的探险次数。此操作的结果由于未聚合，其大小与原始数据框相同，新列 *Num_summit* 对于同一人的所有行（每人参加的每次探险对应一行）具有相同的值。通过以下转换，我们希望为*每个人*选择 *Age* 列中*最大值*和*最小值*的行。基本上，我们想为每个人获取第一次和最后一次探险（显然，这不适用于只有一次探险的人，但我们对这些情况不感兴趣）。为了获得这种看似简单的选择，在管道表达式中存在一个复杂情况。函数 `slice_max()` 和 `slice_min()` 通常用于获取分组数据框中每组的某列最高值和最低值的行，但不能逻辑组合以获取满足 `slice_max()` 或 `slice_min()` 的行。我们需要另一个解决方案，除非我们想通过将两个条件分成不同的选择然后再组合来使事情复杂化。函数 `filter()` 和函数 `rank()` 的基本组合为我们提供了一个优雅的变通方法。形式 `filter(rank())` 可以用来获得与 `slice_max()` 和 `slice_min()` 相同的结果，可以表示为逻辑条件，因此可以组合。

让我们看看细节。在一个分组数据框中，要获取每组中相对于某列具有*最高*值的行，可以使用以下表达式 `filter(rank(desc(column))<=num)`，其中 *num* 表示我们想要获取的最高值行的数量。相反，要获取每组中相对于某列具有*最低*值的行，以下表格应使用 `filter(rank(column) <=num)` 形式。关键在于，由于两者都是 `filter` 操作，`rank` 表达式实际上是逻辑条件，因此可以使用逻辑运算符进行组合。在我们的案例中，我们希望使用析取（即 OR），并为每个条件仅检索一行，从而获得*对于每个人，年龄最大或最小的远征*：(`filter(rank(Age) <=1 | rank(desc(Age)) <=1)`)。

换句话说，我们获得的是每个人的*第一次和最后一次远征的年龄*。

最后一个细节需要澄清。存在一些人在相同年龄参加了多次远征的情况（这显然很罕见，但确实存在）。因此，出于我们的目的，我们可以只选择需要的列并删除重复行。

```
reactive(climb_him %>%
    separate('Yr/Seas',
             into= c('Year','Season'),
             sep= ' ') %>%
    mutate(Year=as.integer(Year)) %>%
    filter(Time!="") %>%
    group_by(Name) %>%
    mutate(Num_summit=n()) %>%
    filter(rank(Age)<2 |
           rank(desc(Age))<2) %>%
    arrange(desc(Num_summit),Name) %>%
    select(2,3,7,8,9,10,13) %>%
    distinct()
) -> data_climb3
```

### 16.3.1 克利夫兰图及其他图形

刚刚派生的数据框 `data_climb3` 将用于可视化*克利夫兰图*，这是一种*散点图*和*折线图*的优雅组合，适用于由*每个类别的一对值*组成的分类变量，例如男性/女性、北方/南方、左/右等常见类别的最大值和最小值。这是一种简单但巧妙的图形类型，历史悠久，具有直观、引人注目的视觉效果；只是需要一些工作来准备数据。

服务器逻辑已完成，剩下的是为 Altair 图形定义自定义函数 `plot_climb()`。完整代码可在*在线补充材料*中找到，这里我们只给出主要元素。如前所述，自定义函数有三个参数，对应于数据框。

```
plot_climb <- function(data1, data2, data3) {...}
```

此外，Altair 语法需要修正以符合 R 环境，因此我们将使用美元符号代替点表示法。我们将定义六个 `Chart ()` 图形，通过组合形成四个独立的图形，最后组装成一个。以下是四个图形的列表：

条形图 国籍/远征次数：两个图形 *bar_plot1* 和 *text* 组合，第二个在条形顶部添加数值。这些是我们在第14章已经见过的静态图形，没有任何困难。它们的组合指定了某些属性。

```
chart1 <- (bar_plot1 + text
)$properties(title='Number of summits by nationality',
              width=400, height=300)
```

克利夫兰图 年龄/姓名：两个图形 *scatter_plot* 和 *line_plot* 组合，第一个为每个登山者（y轴）绘制对应最小和最大年龄（x轴）的两个点，而第二个图形在两点之间绘制一条线，形成克利夫兰图的典型形状，包含两点和一条线。定义了一些样式选项（即 *size*、*stroke*），并为标记关联了带有上下文信息（远征次数、年龄、年份和国籍）的动态工具提示。两者以类似于前一个图形的方式对齐。

```
chart2 <- (line_plot + scatter_plot
)$properties(title='Top summiters: age at
              first and at last summit',
              height=300)
```

条形图 远征次数/姓名：这是两个不同的条形图 *bar_plot2* 和 *bar_plot3*，分别用于尼泊尔夏尔巴人和非尼泊尔登山者。它们使用相同的数据框，但选择条件不同：`$transform_filter("datum.Citizenship=='Nepal'")` 和 `$transform_filter("datum.Citizenship!='Nepal'")`。

两者都有动态工具提示。

最后，我们考虑四个图形的最终组合，首先成对水平对齐，然后垂直对齐组合对。作为最终属性，我们将背景设置为透明，以符合仪表板主题。最后一步是将 Altair 图形转换为 *Vega Spec* 类型。

```
chart <- ( (chart2 | chart1) & (bar_plot2 | bar_plot3)
)$properties(background='transparent')
```

```
chart %>% as_vegaspec()
```

完整代码可在*在线补充材料 – 喜马拉雅数据库仪表板，第三版*中找到。图16.7显示了带有 Altair 图形的 *Summiteers* 选项卡，包括静态和交互式图形。

图16.7 Shiny 仪表板中的静态和交互式 Altair 图形。

## 17 Plotly 图形

*Plotly* 是一个开源图形库，为 Python 提供现代可视化功能，(https://plotly.com) 用于动态图形。它后来被移植到 R，尽管在静态图形方面尚无法与 ggplot 竞争。在 Python 中，它已与一个名为 *Dash* 的高级 Web 仪表板开发工具集成，该工具提供开放且免费的*社区版*（用于本书示例）和商业企业版。Plotly 语法类似于传统的 Seaborn，不遵循图形语法，而是专门为 Web 可视化开发，它原生提供了有用的交互功能。

在本书中，我们将仅简要介绍 Plotly 的功能，鉴于我们已经通过 Seaborn 学习了所有内容，它们通常很简单，并未增加任何特别的新技能，但对我们重要的是，Plotly 是 *Dash 仪表板*的参考图形库，我们将在下一章讨论，这代表了真正有趣的话题。Plotly 将在本书的最后一部分第4部分中再次出现，届时将讨论 Python 地理地图。

### 数据集

*游客/访客到达和旅游支出*，来自联合国开放数据 (http://data.un.org/)，涉及一组国家和年份的游客到达和支出。该数据集之前已介绍过。

### 17.1 Plotly 图形

Plotly 有两个主要的图形库：较新的 *plotly.express*（标准别名 *px*）和 *plotly.graph.object*（标准别名 *go*），它们在很大程度上可以互换。在以下示例中，我们将主要使用 *plotly.express*，用 *plotly.graph.object* 重写它们很简单。让我们从基础开始。

## 330 | 17 Plotly 图形

```
import pandas as pd
import numpy as np
import plotly.express as px
import plotly.graph_objects as go
import plotly.io as pio
```

我们读取联合国关于游客到达和支出的数据集。

```
df=pd.read_csv("datasets/UN/SYB65_176_202209_Tourist-Visitors Arrival and Expenditure.csv", thousands=',')
```

| Region/Country/Area | Country | Year | Series | Value |
|---|---|---|---|---|
| 0 4 | Afghanistan | 2010 | Tourism expenditure | 147 |
| 1 4 | Afghanistan | 2018 | Tourism expenditure | 50 |
| 2 4 | Afghanistan | 2019 | Tourism expenditure | 85 |
| 3 4 | Afghanistan | 2020 | Tourism expenditure | 75 |
| 4 8 | Albania | 2010 | Tourist/visitor arrivals | 2191 |
| ... | ... | ... | ... | ... |

需要一些简单的初步数据整理操作来为可视化准备数据框（即长格式转换、创建人均旅游支出新列、删除缺失值行）。

```
df1= df.pivot(index=['Country','Year'], columns='Series',
             values='Value').reset_index()

df1.columns= ['Country','Year','Expenditure','Arrivals']
df1["Per_capita_Exp(x1000)"]= (df1.Expenditure/df1.Arrivals).round(3)
df2= df1[~((df1.Expenditure.isna()) | (df1.Arrivals.isna()))]
```

| Country | Year | Expenditure | Arrivals | Per_capita_Exp (x1000) |
|---|---|---|---|---|
| 6 Albania | 2010 | 1778.0 | 2191.0 | 0.812 |
| 7 Albania | 2018 | 2306.0 | 5340.0 | 0.432 |
| 8 Albania | 2019 | 2458.0 | 6128.0 | 0.401 |
| 9 Albania | 2020 | 1243.0 | 2604.0 | 0.477 |
| 11 Algeria | 2005 | 477.0 | 1443.0 | 0.331 |

| 国家 | 年份 | 支出 | 到访人数 | 人均支出（x1000） |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |
| 津巴布韦 | 2005 | 99.0 | 1559.0 | 0.064 |
| 津巴布韦 | 2010 | 135.0 | 2239.0 | 0.060 |
| 津巴布韦 | 2018 | 191.0 | 2580.0 | 0.074 |
| 津巴布韦 | 2019 | 285.0 | 2294.0 | 0.124 |
| 津巴布韦 | 2020 | 66.0 | 639.0 | 0.103 |

### 17.1.1 散点图

通常，我们从散点图开始，Plotly 的函数是 `px.scatter()`，它具有用于坐标轴、颜色、大小等的典型属性。默认情况下，Plotly 会添加*交互式工具提示*和 HTML 页面的标准*缩放功能*。图 17.1 展示了第一个带有动态工具提示的 Plotly 图形，右上角可见缩放和其他功能的图标。

```python
# 连续颜色比例尺：
# https://plotly.com/python/colorscales/

scatter1= px.scatter(df2, x="Arrivals",
                     y="Expenditure", color="Year",
                     size= 'Per_capita_Exp(x1000)', size_max=60,
                     color_continuous_scale= px.colors.sequential.Viridis)
scatter1.show()
```

默认情况下，工具提示会显示用作图形属性的所有值。如果我们想在工具提示中添加与图形定义中指定的变量不同的变量，可以使用 `hover_data` 属性。在图 17.2 中，我们向工具提示中添加了*国家*。

```python
# 离散颜色调色板：
# https://plotly.com/python/discrete-color/

# 工具提示值必须是字符串

df2["Year"]= df2["Year"].astype(str)

scatter2= px.scatter(df2, x="Arrivals", y="Expenditure",
                     color="Year", size='Per_capita_Exp(x1000)',
                     size_max=60, hover_data=['Country'],
                     color_discrete_sequence=px.colors.qualitative.T10)
scatter2.show()
```

![](img/f55a40b4f225930378277f4325652a27_357_0.png)

图 17.1 Plotly，带有默认动态工具提示的散点图。

![](img/f55a40b4f225930378277f4325652a27_358_0.png)

**图 17.2** Plotly，带有扩展动态工具提示的散点图。

### 17.1.2 折线图

对于折线图，Plotly 的函数是 `px.line()`，它同样具有常规属性（见图 17.3）。

```python
line1 = px.line(df2, x="Year", y="Arrivals", color="Country",
                color_discrete_sequence= px.colors.qualitative.T10)
line1.show()
```

### 17.1.3 边际图

边际图可以通过 `marginal_x` 和 `marginal_y` 属性轻松生成，这些属性指定了放置在 x 轴和 y 轴上的图形类型。在下面的示例和图 17.4 中，展示了 x 轴的直方图和 y 轴的地毯图。

```python
px.scatter(df2, x="Arrivals", y="Expenditure",
           color="Year", hover_data=['Country'],
           marginal_x="histogram", marginal_y="rug",
           size= 'Per_capita_Exp(x1000)', size_max=60)
```

### 17.1.4 分面图

我们以分面图来结束对 Plotly 的简要概述。`facet_col` 属性定义了用于生成分面的变量，`facet_col_wrap` 属性定义了网格的列数。以下代码和图 17.5 展示了示例。

```python
df3= df2.sort_values(by="Year")

scatter4= px.scatter(df3, x="Arrivals", y="Expenditure",
                     facet_col="Year", facet_col_wrap=3,
                     hover_data=['Country'])
scatter4.update_traces(marker=
    {"opacity": 0.3, "color":"darkgreen", "size":8})
scatter4.show()
```

这个对 Plotly 的简要概述显然只是对其图形库的一瞥，但凭借 Seaborn 的知识，学习使用 Plotly 所需的努力很小，并且所有经典类型的图形都可以重现。然而，如此简短的介绍足以让我们进入下一章，即非常值得关注的 Dash Web 仪表板。

![](img/f55a40b4f225930378277f4325652a27_360_0.png)

图 17.3 Plotly，带有工具提示的折线图。

![](img/f55a40b4f225930378277f4325652a27_361_0.png)

**图 17.4** Plotly，带有直方图和地毯图作为边际图的散点图。

![](img/f55a40b4f225930378277f4325652a27_362_0.png)

图 17.5 Plotly，分面可视化。

## 18 Dash 仪表板

要使用 *Dash 框架*开发仪表板，建议使用 *Python 集成开发环境*（IDE）。虽然存在对 Jupyter Notebook 和 JupyterLab 的支持，但存在一些差异，通常情况下，在这种情况下 Python IDE 会更好地为您服务。

对于 Dash 的安装，应仔细遵循官方文档中描述的步骤（https://plotly.com/python/getting-started/）。

如果选择 JupyterLab 作为开发工具，它提供三种使用模式：*内联*（仪表板渲染显示在笔记本中）、*jupyterlab*（渲染在 JupyterLab 的新标签页中创建）或*外部*（在预定义的 Web 浏览器中打开一个新标签页并呈现渲染）。*内联*模式只能用于真正简单的仪表板，除此之外它有太多限制。*jupyterlab* 模式提供了更多的灵活性，但它是介于内联和 Web 浏览器之间的中间选择，用途不大。应选择在 Web 浏览器中渲染作为首选选项，在自然环境中显示仪表板，并允许使用传统的 HTML 设置和 CSS 样式表进行操作，而不仅仅是设置内联指令。还存在（至少在撰写本文时）一些文档记录不全的不兼容性，涉及支持 Dash 仪表板的 Jupyter 库版本（包 *jupyter-dash* 及其依赖项）与较新的 Python 版本（例如 v.3.10），这可能会导致在管理执行 Web 浏览器渲染的 HTTP 进程时出现问题。因此，与 JupyterLab 和 Jupyter Notebook 完美支持的 Plotly 图形不同，Dash 仪表板的开发最好使用 Python IDE，而不是 Jupyter 工具。有许多 Python IDE 可用，如 PyCharm、Spyder 等，它们还提供用于调试、着色和缩进代码（与 Python 相关）以及包管理的高级且有用的功能。本章的所有示例都是使用 *PyCharm Community Edition* 开发的，因此相应的文件扩展名为 .py。与使用 Jupyter 工具开发相比，技术差异其实很小：

- 不再需要 `jupyter-dash` 包。
- 仪表板通过运行 `Dash(__name__)` 创建，而不是 `JupyterDash(__name__)`。
- 代表仪表板的 Web 应用程序执行时无需指定模式（例如 `mode='external'`）。

### 数据集

在本章中，我们使用之前介绍的相同的*游客/访客到访人数和旅游支出*数据集。

### 18.1 初步操作：导入和数据整理

以下代码应出现在本章将要介绍的所有代码片段之前。为简洁起见，这些指令不会每次都重复，但它们是运行示例所必需的。

#### 18.1.1 模块和子模块的导入

要导入的模块和子模块列表很丰富，根据所选 IDE 的不同，其中一些可能已预加载。

```python
# NumPy, pandas 和 Dash
import pandas as pd
import numpy as np
from dash import Dash, dcc, html, Input, Output, dash_table

# Plotly
import plotly.express as px
import plotly.graph_objects as go
import plotly.io as pio

# Dash bootstrap 组件
import dash_bootstrap_components as dbc
from dash_bootstrap_templates import load_figure_template

# 包 lxml（pd.read_html() 所需）
import lxml

# 在 HTML 页面中包含 iframe
pio.renderers.default = "iframe"
```

#### 18.1.2 数据导入和数据整理操作

在 Dash 仪表板开发的以下步骤中，为简单起见，我们将保持相同的数据导入和数据整理操作，以避免增加不必要的复杂性。

以下是联合国数据集的数据导入以及为可视化准备数据所需的数据整理操作的代码片段。

我们还创建了三个局部变量 *min_arr*、*max_arr* 和 *country_list*，用于存储游客到访人数的最大值、最小值和国家列表。我们将频繁使用它们。

```python
df= pd.read_csv("datasets/UN/
SYB65_176_202209_Tourist-Visitors Arrival and Expenditure.csv",
    thousands=',')

df1= df.pivot(index=['Country','Year'],
              columns='Series',
              values='Value').reset_index()
df1.columns= ['Country', 'Year', 'Expenditure','Arrivals']
df1["Per_capita_Exp(x1000)"]=
    (df1.Expenditure/df1.Arrivals).round(3)

df2= df1[~((df1.Expenditure.isna())|(df1.Arrivals.isna()))]
min_arr= df2.Arrivals.min()
max_arr= df2.Arrivals.max()
country_list= df2.Country.unique()
```

此外，在将要介绍的不同版本的 Dash 仪表板中，将始终包含一个 Plotly 图形。为简单起见，它将对应于前一章第 17 章中显示的第二个散点图（变量 *scatter2*）。显然，变体是无穷无尽的，然而，对于我们的目标，即讨论如何开发和组织 Dash 仪表板，使用哪种类型的图形并不重要。

### 18.2 第一个 Dash 仪表板：基础元素和布局组织

#### 18.2.1 Plotly 图形

我们从最简单的配置开始，即单个 Plotly 图形的可视化。仪表板通过指令 `Dash(__name__)` 创建，`app` 是代表仪表板的结果对象的标准名称。使用经典的 Python 点表示法进行连接，对象 `app.layout` 被分配给仪表板页面布局。布局定义在很大程度上对应于 HTML 页面的语法和组织，只是转换成了 Python 语法。这样，用于定义页面部分的 HTML 元素 `<div>` 变成了函数 `html.Div()`，它需要一个方括号内的元素列表。这些元素可以是重新定义为 Python 语法的 HTML 元素，也可以是 Dash元素。在示例中，我们看到第一个元素是H4级别的标题（HTML标签 `<h4>`），此处用 `html.H4()` 表示，其后是一个 `dcc.Graph()` 元素，其中 `dcc` 是子模块 *Dash Core Components* 的别名。该元素在布局中定义了一个图形，其属性 *id* 作为标识符，*figure* 属性则包含要插入的图形对象（即本例中的Plotly图形 *scatter2*）。最后一条指令在本地运行Dash仪表板，其形式为 `if __name__ == '__main__': app.run_server()`，其中 *host* 和 *port* 是可选属性。正如讨论Shiny仪表板时一样，我们这里只展示本地执行；若要将Dash仪表板部署到生产服务器，请读者参阅Dash官方文档。

图18.1所示的结果至少可以说并不令人印象深刻，它实际上与简单的Plotly图形相同，然而，重要的是其底层机制，因为这不仅仅是一个图形，而是一个完整的Web应用程序和Dash仪表板。我们将在本章剩余部分对其进行显著改进。

```
app = Dash(__name__)

app.layout = html.Div([
    html.H4('Simple scatterplot'),
    dcc.Graph(
        id= "graph",
        figure= scatter2)
])

if __name__ == '__main__':
    app.run_server(host='127.0.0.1', port=8051)
```

## 18.2.2 主题与小部件

我们现在可以向初始的空白仪表板添加组件、小部件，最重要的是，添加响应式事件。我们从布局元素开始。

为了指定 *Bootswatch主题*，我们应该使用模块 *Dash Bootstrap Components*（标准别名 *dbc*）及其方法 `dbc.themes`。可用主题列表可在Bootswatch主页（https://bootswatch.com/）上找到。我们选择了一个浅色主题（即 `dbc.themes.FLATLY`），并在 `Dash()` 函数中通过 `external_stylesheets` 属性进行指定。

下一个新元素是一个 *小部件*，从一个 *滑块* 开始，它允许我们为关联变量选择一个值范围，在本例中是游客到达数量。滑块小部件的函数是 `dcc.RangeSlider()`，包含一个用于标识符的 *id* 属性和典型的滑块属性：

- `min`、`max` 和 `step` 分别表示最小值、最大值以及滑块移动时的最小步长。
- `value` 表示默认显示的值。

# _简单散点图

![](img/f55a40b4f225930378277f4325652a27_368_0.png)

**图18.1** 包含Plotly图形的Dash仪表板。

在滑块上方，我们可能想添加一些文本，比如标题。我们可以使用 `html.P()` 来实现（同样是HTML标签 `<p>` 的Dash翻译）。所有这些元素在页面布局中垂直对齐。

```
app = Dash(__name__, external_stylesheets=[dbc.themes.FLATLY])

app.layout = html.Div([
    html.H3('Scatterplot + Slider',
            style={
                'textAlign': 'center',
                'color': 'teal'
            }),
    dcc.Graph(id='scatter'),

    html.P("Tourist arrivals:"),

    dcc.RangeSlider(
        id='slider',
        min=min_arr, max=max_arr, step=5000,
        value=[min_arr, max_arr]
    )
])
```

#### 18.2.3 响应式事件与回调

响应式事件，正如我们在Shiny中看到的，是仪表板的核心，这对于Dash同样适用。到目前为止，我们只定义了布局元素，特别是对于滑块，没有关联任何操作。当输入通过用户交互发生变化时（在本例中是滑块被移动），该事件应被捕获，并相应地更新仪表板输出。

在Dash中，响应式事件通过一种称为回调的机制来管理，即一个与特定输入相关联的函数，当该输入发生变化时自动触发，执行某些操作，并更新仪表板。回调机制通过特殊函数 `@app.callback()`（https://dash.plotly.com/basic-callbacks）来定义。在我们的示例中，回调将指定关联的输出（标识符为 `scatter`）是一个图形（即类型为 `'figure'`），并依赖于输入（标识符为 `slider`），该输入将传递一些数值（即类型为 `'value'`）。回调的输入和输出类型在Dash中有编码规范。这就是Dash滑块元素的响应式上下文，它遵循所有仪表板响应式操作的一般逻辑和模型，类似于我们在Shiny中看到的，只是使用了不同的构造。响应式上下文已定义，现在必须指定关联的操作。这由紧随回调之后的自定义函数提供。在本例中，该函数名为 `update_scatterplot()`；它是一个传统的Python自定义函数，当其前面的回调被激活时执行。

总结一下，管理Dash响应式事件的逻辑流程是：输入元素发生变化，这会激活相应的回调（`@app.callback()`）。随后的自定义函数（例如 `update_scatterplot()`）被执行并产生结果，例如重新创建图形（例如 `px.scatter()`）或重新计算表格。结果存储在一个变量中（例如示例中的 `fig`）并被返回，仪表板随之更新。以下代码片段展示了示例的细节。图18.2a和图18.2b展示了仪表板的两个截图，第一个是滑块默认值，第二个是更改滑块输入后的状态。

```
# 回调定义
# 输入类型 'value'，id 'slider'
# 输出类型 'figure'，id 'scatter'

@app.callback(
    Input("slider", "value"),
    Output("scatter", "figure"),
)

# 关联的自定义函数

def update_scatterplot(slider_range):
    low, high = slider_range
    mask = (df2['Arrivals'] >= low) & (df2['Arrivals'] <= high)
    fig = px.scatter(df2[mask],
                     x="Arrivals", y="Expenditure", color="Year",
                     size='Per_capita_Exp(x1000)', size_max=60,
                     hover_data=['Country']
                     )
    return fig

if __name__ == '__main__':
    app.run_server(port=8051)
```

#### 18.2.4 数据表格

我们添加一个包含数据的 `table`。从布局开始，我们按照之前看到的步骤进行，首先创建表格元素，为此使用 `table` 模块的函数 `dash.table.DataTable()`（https://dash.plotly.com/datatable）。让我们通过查看代码中给出的定义来深入了解细节。第一个属性 `data` 的数据格式是 `字典`（`dict`），而不是数据框，因此需要转换数据框。Pandas函数 `to_dict()` 配合关键字 `records` 执行此转换。第二个属性是 `columns`，它仍然是一个 `字典`，这次以列名作为值，索引值作为字典对 `key:value` 中的键。这就是为什么需要对列名进行 `for` 循环。在这两个基本属性之后，代码展示了Dash数据表格众多可选特性中的一些，例如格式化选项、排序、选择等等；简而言之，这些特性将经典的表格形式转变为具有每列关联功能的交互式表格。建议尝试所有这些特性并查看结果。图18.3展示了带有数据表格的仪表板。

```
dash_table.DataTable(
    data=df2.to_dict('records'),
    columns=[{'id': c, 'name': c} for c in df2.columns],
    filter_action="native",
    sort_action="native",
    sort_mode="multi",
    column_selectable="single",
    row_selectable="multi",
    row_deletable=True,
    selected_columns=[],
    selected_rows=[],
    page_action="native",
    page_current=0,
    page_size=10,
    style_as_list_view=True,
    style_table={'margin-top': '48px', 'overflowX': 'auto'},
    style_cell={'textAlign': 'left', 'fontSize': 14,
                'font-family': 'sans-serif'},
    style_data={'backgroundColor': 'white'},
    style_data_conditional=[
        {
            'if': {'row_index': 'odd'},
            'backgroundColor': 'rgb(220, 220, 220)',
        }
    ],
    style_header={
        'backgroundColor': 'teal',
        'color': 'white',
        'fontWeight': 'bold'
    }
)
```

#### 18.2.5 调色板选择器与数据表格布局组织

作为前一个案例的变体，我们想引入一个 *调色板选择器*，并修改数据表格的外观，减小其尺寸并相对于页面宽度居中。

没有预定义的元素或小部件用于调色板选择器，我们需要自己创建。首先，我们需要在布局中放置一个下拉输入元素。我们使用函数 `dcc.Dropdown()`，其 `options` 属性允许关联

## 散点图 + 滑块 + 数据表

![](img/f55a40b4f225930378277f4325652a27_374_0.png)

游客到访量：

![](img/f55a40b4f225930378277f4325652a27_374_1.png)

| 国家 | 年份 | 支出 | 到访量 | 人均支出(x1000) |
|---|---|---|---|---|
| 阿尔巴尼亚 | 2010 | 1778 | 2191 | 0.812 |
| 阿尔巴尼亚 | 2016 | 2306 | 5340 | 0.432 |
| 阿尔巴尼亚 | 2019 | 2458 | 6128 | 0.401 |
| 阿尔巴尼亚 | 2020 | 1243 | 2604 | 0.477 |
| 阿尔及利亚 | 2005 | 477 | 1443 | 0.331 |
| 阿尔及利亚 | 2010 | 324 | 2070 | 0.157 |
| 阿尔及利亚 | 2016 | 197 | 2657 | 0.074 |
| 阿尔及利亚 | 2019 | 140 | 2371 | 0.059 |
| 阿尔及利亚 | 2020 | 50 | 561 | 0.089 |
| 安道尔 | 2019 | 1910 | 3090 | 0.618 |

(a)

图 18.3 (a) Dash，图形，滑块和具有交互功能的数据表，默认可视化效果。(b) Dash，图形，滑块和具有交互功能的数据表，滑块修改后的可视化效果。

## 散点图 + 滑块 + 数据表

![](img/f55a40b4f225930378277f4325652a27_375_0.png)

游客到访量：

![](img/f55a40b4f225930378277f4325652a27_375_1.png)

| 国家 | 年份 | 支出 | 到访量 | 人均支出(x1000) |
|---|---|---|---|---|
| 西班牙 | 1995 | 25368 | 32971 | 0.769 |
| 西班牙 | 2005 | 51559 | 55914 | 0.929 |
| 西班牙 | 2010 | 58348 | 52677 | 1.108 |
| 西班牙 | 2018 | 81420 | 82808 | 0.983 |
| 西班牙 | 2019 | 79611 | 83509 | 0.953 |
| 西班牙 | 2020 | 18302 | 18933 | 0.969 |

(b)

图 18.3 (续)

选项列表，在我们的例子中是预定义的调色板列表。在这种情况下，我们可以合理地猜测存在一个函数可以提供这样的列表；它确实存在：`px.colors.named_colorscales()`，我们可以将其与布局的一个局部变量关联起来。

标识符为 *dropdown* 的下拉菜单可以放置在一个包含 Dash 元素 `html.Div()` 的 HTML *div* 中。

```python
colorscals = px.colors.named_colorscals()
```

```python
html.Div([
    html.H4('交互式颜色比例尺'),
    html.P("选择你的调色板："),
    dcc.Dropdown(
        id='dropdown',
        options=colorscals,
        value='viridis'
    ),
]),
```

这是布局定义；现在需要相应的响应式操作，将选定的调色板应用到图形上。我们需要定义一个回调和一个关联的自定义函数。回调应该将*来自下拉菜单的输入与散点图图形的输出关联起来*。一个接收输入并将输出关联到散点图的回调已经存在，它就是为滑块定义的那个。我们不需要创建一个新的，现有的那个可以通过添加一个额外的输入（即 `Input("dropdown", "value")`）来定制，并且相应的 `update_scatterplot()` 自定义函数也需要修改以处理两种情况：来自滑块（标识符 *slider*）的输入和来自下拉菜单（标识符 *dropdown*）的输入。如果逻辑清晰，代码就很容易重写。`update_scatterplot()` 现在有两个参数：*slider_range*（来自滑块的值）和 *scale*（选定的调色板）。使用 *scale*，我们只需将属性 `color_continuous_scale` 添加到散点图，即可使用选定的调色板生成图形。

```python
# 回调
# 输入滑块和下拉菜单，类型均为 value
# 输出散点图，类型为 figure

@app.callback(
    Output("scatter", "figure"),
    Input("slider", "value"),
    Input("dropdown", "value"))

# 自定义函数
def update_scatterplot(slider_range, scale):
    low, high = slider_range
    mask = (df2['Arrivals'] >= low) & (df2['Arrivals'] <= high)
    fig = px.scatter(df2[mask],
                     x="Arrivals", y="Expenditure", color="Year",
                     size='Per_capita_Exp(x1000)', size_max=60,
                     hover_data=['Country'],
                     color_continuous_scale=scale
                     )
    return fig
```

接下来，我们想通过减小数据表的尺寸并使其相对于页面宽度居中来改善其外观。这种调整听起来可能微不足道，但恰恰相反，它比应有的更棘手，原因在于没有特定的格式化选项可以实现我们想要的效果；如果我们只是减小表格宽度，它会左对齐，可以使用左侧填充在左边框和表格之间引入空间，有一个样式选项可以做到这一点，但表格在所有屏幕分辨率和窗口大小下都不会正确居中。不过，有一个解决方案，就是利用网页的虚拟12列。我们可以使用函数 `dbc.Row()` 创建一个新的虚拟行，并在该行中使用函数 `dbc.Col()` 定义三列。在中间列中，我们定义所需宽度的数据表，而左右列则留空且大小相同。这样，数据表就会相对于页面居中显示。另一个细节是，属性 `xs/sm/md/lg/xl` 在 Bootstrap 框架中被称为断点，用于指定不同的屏幕分辨率。以下代码中显示的值是官方文档（https://getbootstrap.com/docs/5.1/layout/breakpoints/）中的标准值。为简洁起见，此代码片段中省略了之前定义的数据表的所有选项。图 18.4a 和图 18.4b 显示了仪表板的两个截图，顶部是用于选择调色板的下拉菜单，图形应用了不同的调色板，并且表格相对于页面宽度居中。

```python
dbc.Row(
    [
        dbc.Col(
            html.Div(),
            xs=12, sm=12, md=3, lg=3, xl=3,
        ),
        dbc.Col(
            html.Div(
                dash_table.DataTable(
                    data=df2.to_dict('records'),
                    columns=[{'id': c, 'name': c} for c in
                              df2.columns],
                    ...
                )
            ),
        ),
        dbc.Col(
            html.Div(),
            xs=12, sm=12, md=3, lg=3, xl=6,
        ),
        dbc.Col(
            html.Div(),
            xs=12, sm=12, md=3, lg=3, xl=3
        )
    ], className="g-0"  # 这会移除列之间的间距
)
])
```

## 散点图 + 滑块 + 数据表 + 样式

交互式颜色比例尺

选择你的调色板：

icefire

![](img/f55a40b4f225930378277f4325652a27_378_0.png)

游客到访量：

![](img/f55a40b4f225930378277f4325652a27_378_1.png)

| 国家 | 年份 | 支出 | 到访量 | 人均支出(x1000) |
|---|---|---|---|---|
| 阿尔巴尼亚 | 2010 | 1778 | 2191 | 0.812 |
| 阿尔巴尼亚 | 2015 | 2369 | 4138 | 0.572 |
| 阿尔巴尼亚 | 2018 | 2458 | 5128 | 0.480 |
| 阿尔巴尼亚 | 2020 | 1243 | 2604 | 0.477 |
| 阿尔及利亚 | 2005 | 477 | 1443 | 0.331 |
| 阿尔及利亚 | 2010 | 324 | 2070 | 0.157 |
| 阿尔及利亚 | 2018 | 197 | 2657 | 0.074 |
| 阿尔及利亚 | 2019 | 140 | 2371 | 0.059 |
| 阿尔及利亚 | 2020 | 50 | 591 | 0.085 |

(a)

图 18.4 (a) 调色板选择器和居中、调整大小的数据表（示例1）。(b) 调色板选择器和居中、调整大小的数据表（示例2）。

## 散点图 + 滑块 + 数据表 + 样式

交互式颜色比例尺

选择你的调色板：

earth

![](img/f55a40b4f225930378277f4325652a27_379_0.png)

游客到访量：

![](img/f55a40b4f225930378277f4325652a27_379_1.png)

| 国家 | 年份 | 支出 | 到访量 | 人均支出(x1000) |
|---|---|---|---|---|
| 阿尔巴尼亚 | 2010 | 1778 | 2191 | 0.812 |
| 阿尔巴尼亚 | 2018 | 2306 | 5340 | 0.432 |
| 阿尔巴尼亚 | 2019 | 2458 | 6128 | 0.401 |
| 阿尔巴尼亚 | 2020 | 1243 | 2604 | 0.477 |
| 阿尔及利亚 | 2005 | 477 | 1443 | 0.331 |
| 阿尔及利亚 | 2010 | 324 | 2070 | 0.157 |
| 阿尔及利亚 | 2018 | 197 | 2657 | 0.074 |
| 阿尔及利亚 | 2019 | 140 | 2371 | 0.059 |
| 阿尔及利亚 | 2020 | 50 | 591 | 0.085 |

(b)

图 18.4 (续)

### 18.3 第二个 Dash 仪表板：侧边栏、小部件、主题和样式选项

使用上一版本的仪表板，我们从零开始，使用基础图形，并学习了如何在布局中放置一些元素及其对应的具有两个不同输入的回调。不过，它仍然是一个非常简单的仪表板。现在，我们转向第二个版本，它包含多得多的元素和更精细的组织结构。

第一个新步骤是添加带有某些*小部件*的*侧边栏*。

#### 18.3.1 侧边栏、多选和复选框

有了侧边栏，我们获得了更多丰富和改进仪表板布局组织的可能性。让我们首先考虑一个将在后续示例中使用的通用模式；它首先显示侧边栏元素的定义，然后是主页面，每行一个元素，然后连接主页面的元素，最后将侧边栏和主页面也连接起来，以生成最终的布局。

```python
# 侧边栏

sidebar = html.Div(..., style=SIDEBAR_STYLE)

# 主页面
# 第一行

content_first_row = dbc.Row(
    [
        dbc.Col(...),
        dbc.Col(...)
    ]
)

# 第二行

content_second_row = dbc.Row(
```

## 18.3 第二个Dash仪表板：侧边栏、组件、主题与样式选项

通过这种方式，我们可以将布局组织（app.layout）模块化为不同的部分，最后再将它们组合起来。这是一个重要的学习点：将代码分解为模块有许多优点，除了非常简单的情况外，都应该这样做。正如我们将看到的，这也便于对不同的部分和元素应用不同的样式指令。具体来说，在示意图中，SIDEBAR_STYLE和CONTENT_STYLE是变量名，它们指的是CSS内联样式指令，这意味着它们是在Python脚本中指定的，而不是在单独的CSS样式表中定义的，它们指示渲染器对侧边栏和主页面应用不同的样式配置。应用的完整CSS内联指令列表可在“附加在线材料 - 第二个Dash仪表板”中的完整代码中找到。

有了通用的布局组织，我们现在可以考虑如何定义侧边栏。它将包含一些常见的HTML元素和两个组件：一个下拉菜单（函数dcc.Dropdown()），标识符为dropdown，包含国家列表（变量country_list已在本章开头定义）；以及一个复选框列表（函数dcc.Checklist()），标识符为checklist。该复选框列表用于选择或取消选择“所有国家”复选框。

```python
sidebar = html.Div(
    [
        html.H4('Controls', style=TEXT_STYLE),
        html.Hr(),
        html.P('Countries:', style=TEXT_STYLE),
        dcc.Dropdown(id="dropdown",
                     options=country_list,
                     value=['Italy'],
                     multi=True),
        html.Br(),
        dcc.Checklist(id="checklist",
                     options=[{'label': 'All countries',
                               'value': 'AllC'}],
                     value=['AllC']
                     )
    ],
    style=SIDEBAR_STYLE,
)
```

对于主页面的元素，在第一行（*content_first_row*）中，有Plotly图形和滑块，如前一版本所示；在第二行（*content_second_row*）中，我们放置数据表格。对于第一行*content_first_row*，我们还定义了相对大小。属性`md=9`指的是中等尺寸的屏幕（如果我们使用`width=9`效果相同），它设置了12列中的9列宽度，即总宽度的3/4用于主页面，剩余的1/4用于侧边栏。这是关于布局的。

对于响应式操作，我们在回调函数中有一些更改。首先，散点图在前一版本中依赖于两个输入：滑块和调色板，现在应该依赖于三个输入：包含游客数量的*滑块*、包含国家列表的*下拉菜单*（此版本中没有调色板选择器），以及用于选择或取消选择*所有国家*选项的*复选框*。

为了管理复选框，我们必须修改回调和相关的自定义函数，这是对从数据框中选择行的逻辑条件的适应。

逻辑是：*如果复选框被选中*，那么应该包含所有国家，这意味着不需要行选择，并且应忽略下拉菜单中的选择；否则，*如果复选框未被选中*，那么只应呈现通过下拉菜单选择的国家对应的行。对于滑块，只应呈现游客数量在所选范围内的国家对应的行。

这是第一个回调；现在需要第二个回调，因为我们还希望*数据表格具有响应性*，并根据国家选择的下拉菜单输入和*所有国家*复选框重新配置自身。输出应为`data`类型。与数据表格关联的响应式事件背后的逻辑与散点图的逻辑相同，并依赖于相同的两个输入。与数据表格关联的回调应有其相应的自定义函数（`update_table()`）来计算表格值和渲染。以下代码片段展示了解决方案：图18.5a和图18.5b是两个截图，显示了选择*所有国家*选项或选择国家列表的结果。

```python
# 与散点图关联的第一个回调

@app.callback(
    Output("scatter", "figure"),
    Input("slider", "value"),
    Input("dropdown", "value"),
    Input("checklist", "value"))
```

```python
# 散点图的自定义函数

def update_scatterplot(slider_range, dropdown_selection,
                      checkbox_value):
    low, high = slider_range
    if checkbox_value:
        mask = (df2['Arrivals'] >= low) & (df2['Arrivals'] <= high)
    else:
        mask = (df2['Arrivals'] >= low) & (df2['Arrivals'] <= high) & (df2['Country'].isin(dropdown_selection))

    fig = px.scatter(df2[mask],
                     x="Arrivals", y="Expenditure", color="Year",
                     size='Per_capita_Exp(x1000)', size_max=60,
                     hover_data=['Country'],
                     color_continuous_scale='geyser')
    return fig
```

```python
# 与数据表格关联的第二个回调

@app.callback(
    Output("datatable1", "data"),
    Input("dropdown", "value"),
    Input("checklist", "value"))
```

```python
# 数据表格的自定义函数

def update_table(dropdown_selection, checkbox_value):
    if checkbox_value:
        mask = (~df2['Country'].isna())
    else:
        mask = (df2['Country'].isin(dropdown_selection))
    data = df2[mask].to_dict('records')
    return data
```

#### 18.3.2 深色主题

我们继续通过应用*深色主题*来改进仪表板的功能。深色主题通常比浅色主题少见，尤其是在企业环境中，但应该认真考虑，因为它们可能提供特别吸引人的视觉效果。在主题之间选择显然有很大的主观成分，但需要考虑的一个方面是，深色主题比浅色主题需要更多的关注才能获得良好的效果；具有深色主题的仪表板必须具有很高的图形质量，或者如果中等质量可以接受，最好坚持使用更简单的浅色主题。使用深色主题时，细节

#### 18.3.3 单选按钮

我们将*单选按钮*组件添加到仪表板中。它与复选框类似，区别在于单选按钮允许在可用选项中进行唯一选择。然而，在本例中，我们希望以一种略显非常规的方式使用单选按钮，即*允许从数据框中存在的变量中选择哪些变量关联到散点图的笛卡尔坐标轴*。从技术上讲，这很容易实现，而且结果很有趣，因为这样可以*动态重新配置图形的定义以及变量之间的关系*。因此，通过单个图表，可以在坐标轴上实现多种不同的变量组合。显然，对于散点图以外的其他图形类型，这也同样可行。

单选按钮的定义通过 `dcc.RadioItems()` 函数放置在侧边栏中；将有两个单选按钮，一个用于散点图的 *x* 轴，另一个用于 *y* 轴。第一个属性是要显示为可用选择的值列表；在我们的例子中，它将是数据框列的列表（`list(df2.columns)`），当然，更精确的列选择也是可能的。单选按钮与所有组件一样，也有一个标识符，可能还有一个标题。还可以关联*内联样式指令*来自定义外观。内联样式指令的详细信息可在*附加在线材料*中找到。我们还放置了一些 HTML 组件，例如 `html.Hr()`，它是 Dash 版本的 `<hr>` 标签，用于绘制水平线；`html.P()`，对应于 `<p>` 标签，用于插入文本。要插入文本，还可以使用 *Dash Core Component* 的特定函数 `dcc.Markdown()`，顾名思义，它允许添加*Markdown 格式*的文本，并带有相应的格式注释。

```python
html.Hr(),
html.P('Axis:', style=TEXT_STYLE),

dcc.Markdown('"_X Axis:_"'),
dcc.RadioItems(list(df2.columns), 'Arrivals',
               id='radio_X', inputStyle= RADIO_STYLE),
html.Br(),
dcc.Markdown('"_Y Axis:_"'),
dcc.RadioItems(list(df2.columns), 'Expenditure',
               id='radio_Y', inputStyle= RADIO_STYLE)
```

这些是布局中的更改。正如我们已经非常清楚的，一个交互式输入元素应该对应一个*回调*来管理响应事件。在这种情况下，当通过单选按钮选择不同的变量时，散点图需要重新配置。已经存在一个用于重绘散点图的回调，因此只需修改它即可。输出现在依赖于更多的输入元素，即两个单选按钮，其标识符为 *radioX* 和 *radioY*，类型均为 *value*，类似于复选框。

以下自定义函数 `update_scatterplot()` 也需要进行调整，现在从传递给函数的参数 `radio_X` 和 `radio_Y` 中获取变量与 *x* 和 *y* 轴的关联，这些参数对应于在单选按钮上进行的选择。

```python
# Callback

@app.callback(
    Output("scatter", "figure"),
    Input("slider", "value"),
    Input("dropdown", "value"),
    Input("checklist", "value"),
    Input("radio_X", "value"),
    Input("radio_Y", "value")
)

# Custom function

def update_scatterplot(slider_range, dropdown_selection,
                       checkbox_value, radio_X, radio_Y):
    low, high = slider_range
    if checkbox_value:
        mask= (df2['Arrivals'] >= low) & (df2['Arrivals'] <= high)
    else:
        mask= (df2['Arrivals'] >= low) & (df2['Arrivals'] <= high) \
              & (df2['Country'].isin(dropdown_selection))

    fig= px.scatter(df2[mask],
                    x= radio_X, y= radio_Y, color="Year",
                    size='Per_capita_Exp(x1000)', size_max=60,
                    hover_data=['Country'],
                    color_continuous_scale= px.colors.sequential.gray)

    fig.update_layout(plot_bgcolor='rgba(0, 0, 0, 0)',
                      paper_bgcolor='rgba(0, 0, 0, 0)')
    return fig
```

#### 18.3.4 条形图

继续向仪表板添加元素，这次轮到一个新的图形，一个条形图。在布局中，我们需要决定将其放置在哪里。我们选择将其放在与散点图相同的行（`dbc.Row()`）中，通过定义一个新的列（`dbc.Col()`）来放置新的条形图，将其标识符设置为 `bar`，并将其相对尺寸设置为行的 1/3（即 `width=4`）。

```python
content_first_row= dbc.Row(
    [
        dbc.Col([
            dcc.Graph(id= "scatter"),
            ...
        ]),
        dbc.Col([
            dcc.Graph(id= "bar")
        ], width=4)
    ], className="g-0")
```

我们还希望条形图成为一个响应式元素，因此需要定义其对应的回调和要执行的响应操作。输出元素是一个图形，因此其类型将是 `figure`。关于操作，我们希望显示每年游客到达量与游客流入量较多的国家之间的关系。条形图应根据滑块值（允许选择不同的游客到达量范围）以及通过下拉菜单或“所有国家”复选框进行的国家选择进行重新配置。因此，条形图有三个输入元素。以下自定义函数 `update_barplot()` 应根据传递给三个输入元素的参数来选择要在条形图中显示的数据框行。需要一些常见的数据整理操作，并使用 `plotly.express` 函数 `px.bar()` 生成条形图。条形图是堆叠类型，段根据年份着色，我们将其水平定向以提高可读性。Plotly 自动添加的一个功能是*动态图例*，它允许单击图例值并在图中突出显示相应的图形元素。

```python
# Callback

@app.callback(
    Output("bar", "figure"),
    Input("slider", "value"),
    Input("dropdown", "value"),
    Input("checklist", "value")
)

# Custom function update_barplot()

def update_barplot(slider_range, dropdown_selection,
                   checkbox_value):

    df2["Year"]= df2["Year"].astype(str)
    df2['Country']= df2.Country.str.replace(
                       'United States of America', 'USA')

    low, high = slider_range
    if checkbox_value:
        data= df2.sort_values(by='Arrivals',
                              ascending=False).head(20)
    else:
        mask= df2['Country'].isin(dropdown_selection)
        data= df2[mask].sort_values(by='Arrivals', ascending=False)

    # Plotly bar plot

    fig= px.bar(data, x="Arrivals", y="Country", color="Year",
                orientation='h',
                hover_data=["Per_capita_Exp(x1000)"],
                color_discrete_sequence=px.colors.sequential.gray_r,
                labels={"Country": "",
                        "Arrivals": "Total Arrivals"}
                )

    fig.update_layout(plot_bgcolor='rgba(0, 0, 0, 0)',
                      paper_bgcolor='rgba(0, 0, 0, 0)')
    return fig
```

#### 18.3.5 容器

我们在本版本中引入的最后一个元素是*容器*，使用 *Dash Bootstrap Container* 的 `dbc.Container()` 函数，它代表了定义仪表板组织的另一种方式，不同于经典的 `html.Div()`。这种方法不仅可行，特别是在布局已使用 `dbc.Row()` 和 `dbc.Col()` 函数定义的情况下（正如我们在所有示例中所做的那样），而且在技术文档（https://dash-bootstrap-components.opensource.faculty.ai/docs/components/layout/）中也推荐使用。这两种替代方案实际上在很大程度上可以互换，只是在某些非常特殊的配置下，由于某些特定选项的可用性，其中一种解决方案可能更优。在下面的代码片段中，我们可以看到如何使用 `Container` 代替 `HTML Div` 来重写由侧边栏和主页面组成的布局的整体结构。

```
app.layout = dbc.Container([sidebar, content],
                          fluid=True,
                          className="dbc")

if __name__ == '__main__':
    app.run_server(port='8051')
```

图 18.6a 展示了仪表板在所有元素和深色主题下的默认外观。图 18.6b 展示了根据单选按钮选择（人均支出在 y 轴上）和动态工具提示重新配置后的散点图细节。图 18.6c 展示了进一步重新配置的散点图，其中年份在 y 轴上，条形图根据图例选择（选择了 2010 年和 2018 年）进行了调整。

### 18.4 第三个 Dash 仪表板：选项卡与 HTML 表格的网页抓取

在我们的第三个版本的 Dash 仪表板中，我们引入了一个重要的布局组织元素——选项卡，它允许创建多页面仪表板。我们从 Bootswatch 中选择了另一个图形主题（即 SOLAR），它仍然是深色的，但具有不同的色调和一些彩色元素。为了填充第二个选项卡中使用的数据，我们还利用网页抓取技术从 HTML 表格中在线收集数据。

关于网页抓取技术，我们在第 16 章讨论了其背景、限制和实践，我们建议读者参考该讨论，以清晰理解其用法和潜在缺点。

#### 18.4.1 多页面组织：选项卡

为了介绍选项卡，这次我们从最终结果开始。为了在正确的 Dash 布局中组装选项卡，我们需要实现的最终结果是类似于以下代码片段所示的组织结构。最终的 *Container* 结合了 *sidebar* 和 *tabs* 对象，这意味着*选项卡不是侧边栏的一部分，并且包含主要内容*，这是我们首先需要知道的信息。反向推导，我们应该定义 *主选项卡* 上下文。函数 `dcc.Tabs()` 指定了通用的多页面布局，而*单个选项卡*则使用函数 `dcc.Tab()` 定义。对于每个选项卡，通过定义变量（例如 *content_tab1* 和 *content_tab2*）来更好地指定布局，原因与我们之前将内容划分为侧边栏对象、第一行、第二行等相同。这种组织方式有序且清晰；它有助于降低复杂性，并提高代码的可读性和可维护性。它还有助于为选项卡关联不同的图形样式，例如，区分选中的选项卡和其他选项卡。

```
tabs= dcc.Tabs([

    dcc.Tab(label='Countries', children=[
        content_tab1
    ], style= TAB_STYLE, selected_style= TAB_SELECTED_STYLE),

    dcc.Tab(label='Cities', children=[
        content_tab2
    ], style= TAB_STYLE, selected_style= TAB_SELECTED_STYLE)
])

app.layout= dbc.Container([sidebar, tabs],
                          fluid=True,
                          className="dbc")
```

我们现在考虑单个选项卡的组织。以下内容指的是对象 *content_tab1*。很容易看出，它反映了我们之前用于仪表板单页面组织的常规布局结构；它由行和列以及相应的元素组成。最后，一个 HTML *Div* 将它们全部组装起来。基本上，在单个选项卡级别上，与我们已经学过的内容相比，没有什么新东西。

```
# 第一行

content_first_row= dbc.Row(
    [
        dbc.Col([
            ...
        ]),
        dbc.Col([
            ...
        ])
    ])
```

```
# 第二行

content_second_row= dbc.Row(
    [
        dbc.Col(
...
    ]
)

# HTML div

content_tab1= html.Div(
    [
        content_first_row_tab1,
        html.Hr(),
        content_second_row_tab1,
    ],
    style= CONTENT_STYLE
)
```

#### 18.4.2 HTML 表格的网页抓取

Python 中的网页抓取非常简单，至少对于从静态页面收集 HTML 表格等基本案例是如此。主要函数由 *pandas* 提供，即 `pd.read_html()`，应指定的属性是一个 URL。例如，我们读取维基百科页面 *List of cities by international visitors*（https://en.wikipedia.org/wiki/List_of_cities_by_international_visitors）中包含的 HTML 表格。

结果是一个表格，需要通过一些数据整理操作来准备在 Dash 中使用，这些操作在以下代码片段中进行了注释。

```
url= "https://en.wikipedia.org/wiki/
        List_of_cities_by_international_visitors"
dfs= pd.read_html(url)
```

数组 `dfs` 包含结果，`dfs[0]` 是对应于表格的数据框。*Growth in arrivals (Euromonitor)* 列的值带有符号 %，需要将其移除以将其转换为数值类型。此外，用作负号的符号实际上不是减号，而是一个连字符，因此应将其替换为正确的符号；否则，在类型转换时它不会被识别为负数值。

```
dfs[0]['Growth in arrivals (Euromonitor)']=
    dfs[0]['Growth in arrivals (Euromonitor)'].\n    str.replace('%', '')
dfs[0]["Growth in arrivals (Euromonitor)"]=
    dfs[0]["Growth in arrivals (Euromonitor)"].\n    str.replace("[-]", "-", regex=True)
dfs[0]['Growth in arrivals (Euromonitor)']=
    pd.to_numeric(dfs[0]['Growth in arrivals (Euromonitor)'])
```

此外，一些国家/地区名称必须进行对齐，以便与侧边栏中联合国旅游数据的下拉小部件中的名称正确选择。

```
dfs[0]['Country / Territory']= dfs[0]['Country / Territory'].\n    str.replace('United States', 'United States of America')
dfs[0]['Country / Territory']= dfs[0]['Country / Territory'].\n    str.replace('Turkey', 'Türkiye')
```

为简单起见，该表格以静态表格形式呈现，没有关联的响应式事件。当然，可以像我们处理第一个数据表那样使其具有响应性。

#### 18.4.3 第二个选项卡的布局

第二个选项卡相对于之前的仪表板版本是新的。我们希望在其中放置两个条形图（*id=bar2* 和 *id=bar3*）以及通过抓取维基百科页面生成的数据表（*id=datatable2*）。布局组织没有困难。我们省略了数据表的样式选项；它们可在*附加在线材料*中找到。

```
# 第一行

content_first_row_tab2= dbc.Row(
    [
        dbc.Col([
            html.P("Top 20 cities for growth in arrivals (2018)"),
            dcc.Graph(id="bar2"),
        ], width=6),

        dbc.Col([
            html.P("Top 20 cities for arrivals (2018)"),
            dcc.Graph(id="bar3")
        ], width=6)
    ], className="g-0")

# 第二行

content_second_row_tab2= dbc.Row(
    [
        dbc.Col(
            html.Div(
                dash_table.DataTable(
                    data=dfs[0].to_dict('records'),
                    id="datatable2",
                    ...
                )
            )
        )
    ]
)
```

#### 18.4.4 第二个标签页的响应式事件

最后，我们需要指定与条形图相关的响应式操作。我们希望用从维基百科收集的表格数据来填充它们。以下是两个条形图的描述。

条形图（id=bar2）：通过这个条形图，我们希望按游客到达量增长率（列 Growth in arrivals [Euromonitor]）的顺序显示国家。国家可以从下拉菜单列表中选择，也可以通过“所有国家”复选框选择。逻辑是，如果选中了复选框，则考虑所有国家，并按游客到达量增长率降序显示前20个国家；如果未选中复选框，则条形图中绘制的国家是通过下拉菜单选择的那些。我们还想展示另一个图形效果：无论条形代表的是正增长还是负增长，都应使用不同的颜色；为此，我们创建了一个新列 Color，其值为文本。我们添加了带有 hover 属性的动态工具提示。最后，函数 `px.bar()` 的 `barplot='relative'` 属性指示相对于值零绘制条形图，这意味着具有正值和负值的条形朝相反方向延伸。我们制作的是一个发散条形图，Plotly 原生支持它。为精确起见，`barplot='relative'` 选项并非严格必须指定，因为它是默认值，我们在此展示是为了清晰。除了 `relative` 之外，其他可能的值包括 `overlay`（当同一组的条形堆叠时）和 `group`（使同一组的条形并排显示）。

条形图（id=bar3）：第二个条形图与第一个的不同之处在于，当选中“所有国家”复选框时，国家的排序标准不同。在这种情况下，它们根据 Euromonitor 的排名（列 Rank (Euromonitor)）进行排序，并可视化排名前20的国家。在 Plotly 条形图中，我们添加了 `color_discrete_map()` 属性，将不同的颜色与列 Color 的值 Negative 和 Positive 关联起来。

```python
# 第一个条形图：bar2
# 回调

@app.callback(
    Output("bar2", "figure"),
    Input("dropdown", "value"),
    Input("checklist", "value")
)

# 自定义函数 update_barplot2

def update_barplot2(dropdown_selection, checkbox_value):

    temp1= dfs[0].copy(deep=True)
    temp1["Color"]= np.where(temp1["Growth in arrivals
                (Euromonitor)"] < 0, 'Negative', 'Positive')

# 选择行的逻辑条件

    if checkbox_value:
        data= temp1.sort_values(by='Growth in arrivals
                (Euromonitor)', ascending=False).head(20)
    else:
        mask= temp1['Country / Territory'].isin(dropdown_selection)
        data= temp1[mask].sort_values(by='Growth in arrivals
                (Euromonitor)', ascending=False)

# 条形图

    fig= px.bar(data, x="Growth in arrivals (Euromonitor)",
                y="City", barmode='relative',
                orientation='h', color="Color",
                hover_data={'Color': False, 'City': False,
                            "Country / Territory": True,
                            "Arrivals 2018 (Euromonitor)": True},
                labels={"City": ""}
                )

    fig.update_layout(showlegend=False,
                      plot_bgcolor='rgba(0, 0, 0, 0)',
                      paper_bgcolor='rgba(0, 0, 0, 0)')
    return fig

# 第二个条形图：bar3
# 回调

@app.callback(
    Output("bar3", "figure"),
    Input("dropdown", "value"),
    Input("checklist", "value")
)

# 自定义函数 update_barplot3

def update_barplot3(dropdown_selection, checkbox_value):

    temp2 = dfs[0].copy(deep=True)
    temp2["Color"]= np.where(temp2["Growth in arrivals
            (Euromonitor)"] < 0, 'Negative', 'Positive')

# 选择行的逻辑条件

    checkbox_value=1
    if checkbox_value:
        data= temp2.sort_values(by='Rank (Euromonitor)',
                                ascending=True).head(20)
    else:
        mask= temp2['Country / Territory'].isin(dropdown_selection)
        data= temp2[mask].sort_values(by='Growth in arrivals
                (Euromonitor)', ascending=False)

# 条形图

    fig= px.bar(data, x="Growth in arrivals (Euromonitor)",
                y="City",
                orientation='h', color="Color",
                color_discrete_map={
                    'Negative': '#ad0a72',
                    'Positive': '#325ea8'
                },
                hover_data={'Color': False, 'City': False,
                            "Country / Territory": True,
                            "Arrivals 2018 (Euromonitor)": True},
                labels={"City": ""}
                )

    fig.update_layout(barmode='relative', showlegend=False,
                      plot_bgcolor='rgba(0, 0, 0, 0)',
                      paper_bgcolor='rgba(0, 0, 0, 0)')
    return fig
```

此仪表板的完整代码可在*附加在线材料 - 第三个仪表板：标签页与 HTML 表格的网页抓取*中找到。图 18.7a 显示了第一个标签页，其中通过下拉菜单选择了国家以及相应的仪表板重新配置；图 18.7b 代表第二个标签页，其中两个条形图用维基百科表格填充，并显示了表格本身。

## 游客到达量与支出

国家：

- 意大利
- 西班牙
- 法国
- 美利坚合众国
- 中国
- 英国
- 德国

坐标轴：

X 轴：
- 国家
- 年份
- 支出
- 到达量
- 人均支出_Exp(x1000)

Y 轴：
- 国家
- 年份
- 支出
- 到达量
- 人均支出_Exp(x1000)

![](img/f55a40b4f225930378277f4325652a27_400_0.png)

![](img/f55a40b4f225930378277f4325652a27_400_1.png)

游客到达量：

![](img/f55a40b4f225930378277f4325652a27_400_2.png)

| 国家 | 年份 | 支出 | 到达量 | 人均支出_Exp(x1000) |
|---|---|---|---|---|
| 中国 | 1995 | 8730 | 20034 | 0.436 |
| 中国 | 2005 | 29296 | 46809 | 0.626 |
| 中国 | 2010 | 45814 | 55684 | 0.823 |
| 中国 | 2018 | 40386 | 62900 | 0.642 |
| 中国 | 2019 | 35832 | 65725 | 0.545 |
| 中国 | 2020 | 14233 | 7987 | 1.782 |
| 法国 | 1995 | 31295 | 60033 | 0.521 |
| 法国 | 2005 | 52126 | 74988 | 0.695 |
| 法国 | 2010 | 56178 | 76647 | 0.733 |
| 法国 | 2018 | 72918 | 89322 | 0.816 |

(a)

图 18.7 (a) 第一个标签页，通过下拉菜单选择国家以及相应的仪表板重新配置。(b) 第二个标签页，两个条形图用维基百科表格填充，并显示了表格本身。

## 游客到达量与支出

国家：

意大利

所有国家

坐标轴：

- 国家
- 年份
- 支出
- 到达量
- 人均支出_Exp(x1000)

Y 轴：

- 国家
- 年份
- 支出
- 到达量
- 人均支出_Exp(x1000)

## 到达量增长排名前20的城市（2018）

![](img/f55a40b4f225930378277f4325652a27_401_0.png)

## 到达量排名前20的城市（2018）

![](img/f55a40b4f225930378277f4325652a27_401_1.png)

| 排名 (Euromonitor) | 排名 (Mastercard) | 城市 | 国家/地区 | 2018年到达量 (Euromonitor) | 2018年到达量 (Mastercard) | 到达量增长率 (Euromonitor) |
|---|---|---|---|---|---|---|
| 1 | 11 | 香港 | 香港 | 29262700 | 8370000 | 5 |
| 2 | 1 | 曼谷 | 泰国 | 24177500 | 21470000 | 7.7 |
| 3 | 2 | 伦敦 | 英国 | 19233000 | 19880000 | -3 |
| 4 | | 澳门 | 澳门 | 18931400 | | 9.2 |
| 5 | 6 | 新加坡 | 新加坡 | 18551200 | 12110000 | 5.3 |
| 6 | 3 | 巴黎 | 法国 | 17950200 | 18000000 | 10.9 |
| 7 | 4 | 迪拜 | 阿拉伯联合酋长国 | 15920700 | 15270000 | 0.8 |
| 8 | 5 | 纽约市 | 美利坚合众国 | 13600000 | 12710000 | 3.8 |
| 9 | 7 | 吉隆坡 | 马来西亚 | 13434300 | 12020000 | 4.8 |
| 10 | 8 | 伊斯坦布尔 | 土耳其 | 13433000 | 11950000 | 25.2 |

(b)

图 18.7（续）

### 18.5 第四个仪表盘：浅色主题、自定义CSS样式表与交互式Altair图表

我们以第四个版本来结束Dash仪表盘的介绍。此版本采用*浅色主题*，并关联一个*外部CSS样式表*来格式化仪表盘，而非像之前版本那样使用内联指令。

然而，这只是一个小小的改进。本版本真正的创新之处在于将*Altair交互式图表*作为*HTML iframe元素*集成到Dash仪表盘中。我们之前在Shiny仪表盘中做过类似的事情，当时利用了一个特定的R包，并评论了由于该集成方式相对较新，可用文档的匮乏。对于Dash，尽管共享相同的Python环境，将Altair图表集成到Dash仪表盘中的文档甚至比Shiny更少，而且最重要的是，得到的支持也比R环境少。这听起来可能有些奇怪，但事实就是如此。尽管文档匮乏且未得到明确支持，但这并不意味着无法高效地实现并取得良好效果。实际上，Altair图表可以有效地封装在Dash仪表盘中，作为经典的HTML *iframe元素*，但需接受iframe在格式化和配置方面的限制与困难。在没有官方Dash文档指导集成的情况下，我们可以求助于开放社区（例如StackOverflow）来获取关于如何进行的提示和指引。鉴于此背景，你应预料到在找到正确方法之前会遇到一些困难并需要多次尝试，但结果再次证明是值得的，因为Altair交互式图表的卓越质量同样可以在Dash仪表盘中得到有益的应用。

#### 18.5.1 浅色主题与外部CSS样式表

让我们从样式变化开始。选择的Bootswatch主题是*UNITED*，这是一个浅色主题，我们将使用自定义样式指令对其进行个性化设置。

```python
dbc_css = "https://cdn.jsdelivr.net/gh/AnnMarieW/dash-bootstrap-templates@V1.0.2/dbc.min.css"
app = Dash(__name__,
    external_stylesheets=[dbc.themes.UNITED, dbc_css])
load_figure_template("united")
```

我们用外部CSS *tab.css*（可在*在线补充材料*中获取）中的样式，替换了之前版本中定义在*TAB_STYLE*和*TAB_SELECTED_STYLE*中的内联样式指令。使用外部CSS有两个主要的显著*优势*：它允许对HTML图形配置进行*原生控制*，方式与传统网站和应用程序相同；并且它允许在不中断仪表盘、更改内联指令代码和重启仪表盘的情况下查看任何更改的结果，这是因为样式不是在Python脚本中定义的，而是关联到Web浏览器及其HTML渲染。

与CSS样式表（应放置在仪表盘Python文件的同一目录中）的关联由*Dash Core Components*对象管理；在我们的例子中，是使用`dcc.Tab()`创建的特定标签页。之前版本仪表盘中指定的`style`属性不再需要（为清晰起见，在代码中已注释掉），并替换为对CSS类的引用，如`className='custom-tabs'`、`selected_className='custom-tab--selected'`，其中*custom-tabs*和*custom-tab--selected*是在外部CSS *tabs.css*中定义的指令名称。以下代码片段展示了这些引用。

```python
tabs = dcc.Tabs(
    parent_className='custom-tabs',
    className='custom-tabs-container',
    children=[

# 第一个标签页

    dcc.Tab(label='Countries',
            className='custom-tabs',
            selected_className='custom-tab--selected',
            children=[content_tab1]
    ),

# 第二个标签页
# 已替换：style=TAB_STYLE, selected_style=TAB_SELECTED_STYLE),

    dcc.Tab(
        label='Cities',
        className='custom-tabs',
        selected_className='custom-tab--selected',
        children=[content_tab2],
    ),

# 第三个标签页
# 已替换：style=TAB_STYLE, selected_style=TAB_SELECTED_STYLE),

    dcc.Tab(
        label='Altair charts',
        className='custom-tabs',
        selected_className='custom-tab--selected',
        children=[content_tab3],
    )
])
```

```python
app.layout = dbc.Container([sidebar, tabs],
                        fluid=True,
                        className="dbc")
```

#### 18.5.2 Altair图表

从之前的代码片段中，你可能已经注意到定义了一个标题为*Altair charts*的第三个标签页，它与其他标签页类似，其布局引用了局部变量*content_tab3*，将在下面的解释中介绍。

组织结构已经众所周知，与其他标签页类似。不同之处在于输出元素的类型，现在是一个通用的*html.Iframe()*，而不是一个图表，其标识符为*altair1*，并通过*width*和*height*属性预设了尺寸。这很简单，代表了在Dash仪表盘中放置iframe的通用方式。真正的困难在于使Altair对象与Dash iframe兼容。

```python
content_first_row_tab3 = dbc.Row(
    [
        dbc.Col([
            html.P("Altair interactive graphics
                   (interactive legend example)"),
            html.Iframe(
                id='altair1',
                width="900",
                height="1500"
            )
        ])
    ]
)

content_tab3 = html.Div(
    [
        content_first_row_tab3,
    ],
    style=CONTENT_STYLE
)
```

回调是最棘手的部分。让我们从定义输入和输出参数开始。我们希望Altair图表具有响应性，就像我们处理Plotly图表那样；否则，它们就只是包含在iframe中的简单HTML对象。对于这个例子，我们选择让Altair图表响应于已定义的下拉菜单和*All nations*复选框的更改，因此通过更改侧边栏中这些输入元素的选择，Altair图表应该被重新创建。

输出类型带来了最大的困难，因为它不寻常且显然没有文档记录。Altair图表不被Dash识别为`figure`类型的对象，不像Plotly图表。如果我们写`Output('altair1', 'figure')`，iframe中将不会显示任何内容。官方文档（至少在撰写本文时）没有指定哪种输出类型与Dash兼容，只是简要指出参考Mozilla关于HTML 5的文档。没有提供示例。因此，除非你特别精通HTML iframe，否则一开始只能盲目进行，只知道布局对象是一个通用的iframe。因此，帮助我们的不是Dash文档（尽管一个不那么简短的说明会非常受欢迎），而是专门针对HTML 5 iframe的文档。HTML 5中有大量关于iframe的示例，但它们总是指定`src`属性为一个URL作为数据源。在我们的例子中，我们有一个本地的Altair对象，不是一个指向在线数据源的URL，但尝试用本地路径引用它不可避免地会被现代Web浏览器的安全控制所阻止。因此，我们卡在了为回调定义正确的输出类型上。

解决方案来自Mozilla HTML 5 iframe文档的一个角落，其中提到了另一个选项：“要嵌入的内联HTML，覆盖`src`属性。如果浏览器不支持`srcdoc`属性，它将回退到`src`属性中的URL。”（https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe）

“要嵌入的内联HTML”正是我们需要的，`srcdoc`是正确的输出类型，并且在社区的另一个小帮助下，找到了正确的语法：`srcDoc`。

解决了最棘手的问题后，我们就可以定义当回调被激活时，使用自定义函数`plot_altair()`执行的操作。数据框应通过常见的数据整理操作（即，移除每个国家的到达总数和收入，创建一个新列`Diff_Arr`，其中包含2018年和2016年之间的到达差异，并计算列`Diff_Arr_percent`中的百分比）为可视化做好准备。

数据框准备好可视化后，就可以定义Altair图表了，包括一个条形图和一个散点图。两者都是交互式的，通过散点图的动态图例允许选择国家。选择会修改标记和条形的颜色，突出显示与所选国家对应的部分，并将未选中国家的部分变为透明（在第2部分中，我们已经用Altair散点图看到了相同的例子）。在条形图中，我们希望为与正值或负值相关的条形使用不同的颜色。最后，两个图表垂直对齐，背景设置为*透明*。在调整iframe尺寸时也遇到了其他困难，这很微妙，需要一些测试才能找到正确的设置。正如我们正如本节开头所说，将Altair图形集成到Dash中需要耐心和多次尝试。布局越精细，iframe的放置和尺寸调整就越需要细致；本例的布局很简单。然而，尝试Altair是值得的，因为可以获得出色的效果。

```python
# Callback

@app.callback(
    Output('altair1', 'srcDoc'),
    Input("dropdown", "value"),
    Input("checklist", "value")
)

# Custom function plot_altair1

def plot_altair1(dropdown_selection, checkbox_value):

# Data wrangling operations

    temp3 = dfs[0].copy(deep=True)
    temp3 = temp3.rename(columns={"Country / Territory": "Country"})
    temp3 = temp3.groupby('Country')[['Arrivals 2018 (Euromonitor)',
                                      'Arrivals 2016 (Mastercard)',
                                      'Income (billions $) (Mastercard)']].agg('sum').reset_index()

    temp3['Diff_Arr'] = temp3['Arrivals 2018 (Euromonitor)'] - temp3['Arrivals 2016 (Mastercard)']

    temp3['Diff_Arr_percent'] = 100 * (temp3['Arrivals 2018 (Euromonitor)'] - temp3['Arrivals 2016 (Mastercard)']) / temp3['Arrivals 2016 (Mastercard)']

# Data selection

    if checkbox_value:
        data = temp3.sort_values(by='Income (billions $) (Mastercard)', ascending=False).head(20)
    else:
        mask = temp3['Country'].isin(dropdown_selection)
        data = temp3[mask].sort_values(by='Income (billions $) (Mastercard)', ascending=True)

# ALTAIR CHARTS

    selection = alt.selection_point(fields=['Country'],
                                   bind='legend')
    change_opacity = alt.condition(selection, alt.value(1.0),
                                alt.value(0.2))
# Bar plot

    bar_alt = alt.Chart(data).mark_bar().encode(
        y = alt.Y('Country:O', axis=alt.Axis(title="")),
        x = alt.X('Diff_Arr_percent:Q',
                 axis=alt.Axis(title='Difference in arrivals (%)')),
        color = alt.condition(alt.datum.Diff_Arr >= 0,
                             alt.value("#325ea8"),
                             alt.value("#ad0a72")),
        opacity = change_opacity,
        tooltip=['Arrivals 2018 (Euromonitor)',
                 'Arrivals 2016 (Mastercard)',
                 'Income (billions $) (Mastercard)']
    ).properties(title='Percent Difference in arrivals 2018-2016')

# Scatterplot

    scatter_alt = alt.Chart(data).mark_circle(size=200).encode(
        y = alt.Y('Arrivals 2018 (Euromonitor)',
                 type='quantitative',
                 axis=alt.Axis(title='Arrivals')),
        x = alt.X('Income (billions $) (Mastercard)',
                 type='quantitative',
                 scale= alt.Scale(domain=[0, 60])),
        color = alt.Color('Country:O',
                         scale= alt.Scale(scheme='category20'),
                         legend= alt.Legend(title="Years",
                                           orient="right")),
        opacity = change_opacity,
        tooltip=['Country', 'Arrivals 2018 (Euromonitor)',
                 'Income (billions $) (Mastercard)']
    ).add_params(selection
    ).properties(title='Income and arrivals 2018')

# Chart alignment and HTML format

    chart = alt.vconcat(scatter_alt, bar_alt
    ).properties(background='transparent')

    chart.save('iframes/altair_chart.html')

    return chart.to_html()
```

此仪表板版本的完整代码，连同外部CSS文件`tab.css`，可在*附加在线材料 - 第四个仪表板：交互式Altair图形、自定义CSS和浅色主题*中找到。图18.8a显示了第一个标签页，其中包含个性化主题，以及根据滑块选择重新配置的散点图和条形图。图18.8b展示了第二个标签页，其中包含两个条形图。图18.8c显示了第三个标签页，其中Altair图表采用默认配置。图18.8d展示了同一个标签页，但Altair图表已根据选定的国家子集重新配置。

## 游客到达量与支出

国家：

请选择...

所有国家

坐标轴：

X轴：

- 国家
- 年份
- 支出
- 到达量
- 人均支出(x1000)

Y轴：

- 国家
- 年份
- 支出
- 到达量
- 人均支出(x1000)

国家

城市

Altair图表

![](img/f55a40b4f225930378277f4325652a27_408_0.png)

![](img/f55a40b4f225930378277f4325652a27_408_1.png)

游客到达量：

![](img/f55a40b4f225930378277f4325652a27_408_2.png)

| 国家 | 年份 | 支出 | 到达量 | 人均支出(x1000) |
|---|---|---|---|---|
| 阿尔巴尼亚 | 2010 | 1778 | 2191 | 0.812 |
| 阿尔巴尼亚 | 2018 | 2306 | 5340 | 0.432 |
| 阿尔巴尼亚 | 2019 | 2458 | 6128 | 0.401 |
| 阿尔巴尼亚 | 2020 | 1243 | 2604 | 0.477 |
| 阿尔及利亚 | 2005 | 477 | 1443 | 0.331 |
| 阿尔及利亚 | 2010 | 324 | 2070 | 0.157 |
| 阿尔及利亚 | 2018 | 197 | 2657 | 0.074 |
| 阿尔及利亚 | 2019 | 140 | 2371 | 0.059 |
| 阿尔及利亚 | 2020 | 50 | 581 | 0.085 |
| 安道尔 | 2019 | 1910 | 3090 | 0.618 |

(a)

图18.8 (a) 第一个标签页，数据表格、响应式图形和布局。(b) 第二个标签页，条形图和来自网络抓取的数据表格。(c) 第三个标签页，交互式Altair图形和默认配置。(d) 第三个标签页，国家选择和重新配置的Altair图形。

## 游客到达量与支出

国家：

请选择...

☑所有国家

坐标轴：

X轴：

- ○ 国家
- ○ 年份
- ● 支出
- ○ 到达量
- ○ 人均支出(x1000)

Y轴：

- ○ 国家
- ○ 年份
- ● 支出
- ○ 到达量
- ○ 人均支出(x1000)

国家

城市

Altair图表

2018年到达量增长最快的20个城市

2018年到达量最多的20个城市

![](img/f55a40b4f225930378277f4325652a27_409_0.png)

![](img/f55a40b4f225930378277f4325652a27_409_1.png)

| 排名 (Euromonitor) | 排名 (Mastercard) | 城市 | 国家/地区 | 2018年到达量 (Euromonitor) | 2016年到达量 (Mastercard) | 到达量增长率 (Euromonitor) |
|---|---|---|---|---|---|---|
| 1 | 11 | 香港 | 香港 | 29282700 | 8370000 | 5 |
| 2 | 1 | 曼谷 | 泰国 | 24177500 | 21470000 | 7.7 |
| 3 | 2 | 伦敦 | 英国 | 19233000 | 19880000 | -3 |
| 4 | | 澳门 | 澳门 | 18931400 | | 9.2 |
| 5 | 6 | 新加坡 | 新加坡 | 18551200 | 12110000 | 5.3 |
| 6 | 3 | 巴黎 | 法国 | 17560200 | 18030000 | 10.9 |
| 7 | 4 | 迪拜 | 阿拉伯联合酋长国 | 15920700 | 15270000 | 0.8 |
| 8 | 5 | 纽约市 | 美国 | 13600000 | 12750000 | 3.8 |
| 9 | 7 | 吉隆坡 | 马来西亚 | 13434300 | 12020000 | 4.6 |
| 10 | 8 | 伊斯坦布尔 | 土耳其 | 13433000 | 11950000 | 25.2 |

(b)

图18.8（续）

## 游客到达量与支出

国家：

请选择...

☑ 所有国家

坐标轴：

X轴：

- ○ 国家
- ○ 年份
- ○ 支出
- ● 到达量
- ○ 人均支出(x1000)

Y轴：

- ○ 国家
- ○ 年份
- ● 支出
- ○ 到达量
- ○ 人均支出(x1000)

国家

城市

使用Altair生成的交互式图表（交互式图例）

![](img/f55a40b4f225930378277f4325652a27_410_0.png)

![](img/f55a40b4f225930378277f4325652a27_410_1.png)

(c)

图18.8（续）

## 游客到达量与支出

国家：

- 意大利
- 法国
- 美国
- 西班牙
- 德国
- 加拿大
- 英国

所有国家

坐标轴：

X轴：

- 国家
- 年份
- 支出
- 到达量
- 人均支出(x1000)

Y轴：

- 国家
- 年份
- 支出
- 到达量
- 人均支出(x1000)

国家

城市

使用Altair生成的交互式图表（交互式图例）

![](img/f55a40b4f225930378277f4325652a27_411_0.png)

![](img/f55a40b4f225930378277f4325652a27_411_1.png)

(d)

图18.8（续）

## 第四部分

## 空间数据与地理地图

空间数据和地理地图的可视化代表了一个广泛且相对较新的数据可视化领域，在某些方面，它接近并有时部分重叠于传统制图学和使用地理信息系统（GIS）制作的地理地图。在本书的最后一部分，我们介绍了R和Python环境中可用的主要技术，而制图技术和GIS则不在讨论范围之内，因为它们是一个与数据可视化和数据科学明显不同的技术和科学领域，有其自身的特殊性、技能和实践。

关于数据科学和可视化，近年来*分级统计图*在新闻媒体、网络或其他出版物（包括专业和企业材料）中变得流行起来，其典型外观——地图上用不同颜色的区域表示某一现象的差异——现在应该为许多读者所熟悉。分级统计图通常易于制作，这既得益于用于制作它们的开源和专有工具的普及，也得益于带有地理信息的空间数据的可获得性。然而，R和Python中提供的工具允许处理比分级统计图复杂和丰富得多的地理表示，例如管理制图*形状文件*、创建包含多层地理信息的地图、对空间数据执行复杂操作，或在基于Web的可视化中引入交互式小部件。简而言之，R和Python让开发者能够通过相对新颖和先进的工具实现高质量的地理表示。特别是R环境，直到不久前还不提供空间数据的高级功能，但通过新的复杂功能，它已经展现出真正显著的改进，这些功能与Python相匹敌，并且常常使其比Python装备更精良。

以及许多用于处理空间数据和地理地图的商业工具。简而言之，虽然直到最近，来自R和Python的开源工具还不能被视为处理空间数据的专业项目的真正替代品，但现在它们绝对能够提供最先进的地理表示，因此被广泛应用于学术界、企业环境，并且是一些具有地理功能的流行在线服务背后的引擎。GIS工具当然仍然处于更高水平，但在许多情况下，它们不再是唯一可能的选择，R和Python甚至在这个非常具体和迷人的领域也在崛起。

## 19 使用R绘制地理地图

### 数据集/地理数据集

- *家养动物登记册*（意大利语：Banca dati dell'Anagrafe Animali d'Affezione），意大利卫生部，数据提取自*Cani*（意大利语：狗）列 (https://www.salute.gov.it/anagcaninapublic_new/AdapterHTTP)。
  *版权*：通用标准 CC-BY 3.0 (https://www.salute.gov.it/portale/p5_0.jsp?lingua=italiano&id=50, http://creativecommons.org/licenses/by/3.0/it/legalcode)
- 2022年1月1日意大利常住人口，意大利国家统计局 (ISTAT) (http://dati.istat.it/Index.aspx?DataSetCode=DCIS_POPRES1)
  *版权*：知识共享 – 署名 – 3.0版本 (https://www.istat.it/it/note-legali, http://creativecommons.org/licenses/by/3.0/it/)
- *地形地理数据库*，技术地图，威尼斯市政府 (https://dati.venezia.it/?q=content/carta-tecnica)
  *版权*：意大利开放数据许可证 (IODL) (https://www.dati.gov.it/content/italian-open-data-license-v20)
- *罗马首都 – 市政区地图*，IPTSAT s.r.l. (http://www.datiopen.it/it/opendata/Municipi_di_Roma_Capitale)
  *版权*：意大利开放数据许可证 v2.0 (https://www.dati.gov.it/content/italian-open-data-license-v20)
- *罗马开放数据*，罗马首都，*数据集*部分 (https://dati.comune.roma.it/catalog/it/dataset) 和 *地理数据*部分 (https://www.comune.roma.it/TERRITORIO/nic-gwt/)：
  - *罗马首都境内的历史别墅*（意大利语：Ville storiche nel territorio di Roma Capitale）(https://dati.comune.roma.it/catalog/dataset/d386)
  - *2023年罗马首都的旅游住宿设施*（意大利语：Strutture ricettive di Roma Capitale nel 2023）(https://dati.comune.roma.it/catalog/dataset/suar2023)
    *版权*：知识共享署名许可证 (cc-by) (https://open definition.org/licenses/cc-by/)
- *SITAR – 罗马考古地理信息系统*（意大利语：Sistema Informativo Territoriale Archeologico di Roma），开放数据，ArcheoSITARProject – 文化部，罗马考古、美术和景观特别监管局。数据来自WebGIS (https://www.archeositarproject.it/piattaforma/webgis/)。
  *版权*：知识共享 CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.it)

在本章的第一部分，我们将重点关注R环境，并考虑来自意大利的数据源，这些数据源富含地理数据并提供了令人惊叹的案例研究。首先，我们考虑一个最简单的例子，使用关于意大利各地区狗登记的数据，这将用于展示*分级统计图*。纽约市的开放数据有一个类似但更丰富的数据集，我们将用于一个更高级的例子。在掌握了可视化空间数据的基础之后，我们将转向更复杂的工具和地理数据集，考虑关于世界上两个最著名和最受欢迎的城市的数据：威尼斯和罗马。在这两种情况下，我们将使用市政府公开提供的制图形状文件，以及其他地理数据集。

### 19.1 空间数据

像往常一样，让我们从一些简单的基础示例开始。通过这些示例，我们将制作一些基础地图，这些地图有助于学习使用空间数据和地理地图进行数据可视化的逻辑和原理。

对于第一个示例，我们使用R包 *maps*，它包含一些地图，虽然不是特别新，但便于入门。

```r
library(tidyverse)
library(lubridate)
library(maps)
```

简要地，我们看看 *maps* 包提供了什么。在包文档中，提到了一些地图：世界地图（名称 *world*）、美国州级地图（名称 *state*）和县级地图（名称 *county*）。其他国家也可用，例如意大利（名称 *italy*）、法国（名称 *france*）等。主要函数是 map()，加载 *maps* 库后，它会覆盖来自 *purrr* 包的常规 map()，因此如果您想同时使用这两个函数，请注意，您需要将第一个函数前缀为 *maps::map()*，或将第二个函数前缀为 *purrr::map()*。让我们看一个第一个示例。

```r
map1 <- map("world", boundary=TRUE, interior=TRUE, plot=TRUE)
```

如图19.1所示，这是一个墨卡托投影的世界视图地图（最常用于航海图，也用于一般用途）。使用常用工具函数 *class()* 和 *str()* 检查对象 *map1*，我们发现它的数据类型是 *map*，这意味着它不是一个通用图像，而是一个特定的R数据类型，具有关联的特性，实际上，它的内容是 *list* 格式，包含四个元素和键：*x*、*y*、*range* 和 *names*。*names* 的值是1627，远多于现有国家的数量，这意味着除了国家之外，其他区域也被映射了，例如主要岛屿和海外属地。其他值稍后将描述。然而，重要的是要知道R数据类型 *map* 包含与地图中识别的每个领土相关的信息，无论是国家、州、地区还是其他任何被映射的内容。

```r
str(map1)
List of 4
 $ x    : num [1:10671] -69.9 -70.1 -70.1 -69.9 NA ...
 $ y    : num [1:10671] 12.5 12.5 12.6 12.5 NA ...
 $ range: num [1:4] -180 190.3 -85.2 83.6
 $ names: chr [1:1627] "Aruba" "Afghanistan" "Angola" ...
```

让我们尝试另一个示例，这次使用属性 *region* 来指定特定领土，以及两个函数：*map.scale()* 和 *map.axes()*，在使用函数 *map()* 生成的地图上添加比例尺和坐标轴。

```r
map1 <- map("world", region= "Italy",
            boundary=TRUE, interior=TRUE,
            plot=TRUE)
map.scale(7, relwidth = 0.15)
map.axes(cex.axis=0.8)
```

图19.2显示了生成的地图。这次是意大利，带有比例尺和坐标轴，其值表示为 *北经* 和 *东纬* 度。与之前一样，对象 *map1* 是一个列表，键 *names* 有八个值。我们可以查看它们，它们对应于意大利及其主要岛屿。正如接下来将变得清晰的那样，不将单个国家作为一个整体映射，而是将其主要岛屿分开映射，有一个技术原因，这与用于将平面表面表示为空间数据的特殊技术有关。关于原因的一个提示，读者可以尝试另一个国家，例如美国（即 region='US'）。他们会发现，在那种情况下，美国有一个名称，代表加拿大以南的大陆地区，夏威夷有多个名称，它是一个群岛，但阿拉斯加也有一个单独的名称（实际上不止一个），它不是一个岛屿，而是一个在地理上与美国大陆其他州不相连的领土。逻辑应该是清楚的，一个地理区域只有在领土连续的情况下才能作为空间数据表示为一个单一对象，如果有不相连的部分则不行。在这种情况下，每个不相连的部分，要作为空间数据映射，必须单独表示，因此主要岛屿和地理上不相连的区域与国家领土的主要部分分开映射。

```r
map1$names
[1] "Italy:Isola di Pantelleria" "Italy:Sicily"
    "Italy:Sant'Antonio" "Italy:Forio"
[5] "Italy:Asinara" "Italy:Sardinia"
    "Italy:Isola d'Elba" "Italy"
```

列表格式可以直接使用，也可以转换为 *dataframe* 类型。*maps* 包通过一个名为 *map_data()* 的 *map()* 函数变体来帮助实现这一点，它返回一种可以直接转换为数据框的格式，但不会自动生成图形。我们将在R和Python中再次遇到 *list* 和 *dataframe* 数据类型之间的这种替代选择（即在Python中，R的 *list* 格式称为 *dictionary* 格式或 *dict*）。

```r
italy <- map_data("italy") %>% as_tibble()
```

```r
head(italy)
# A tibble: 6 × 6
   long   lat group order region      subregion
  <dbl> <dbl> <dbl> <int> <chr>       <chr>    
1  11.8  46.5     1     1 Bolzano-Bozen <NA>     
2  11.8  46.5     1     2 Bolzano-Bozen <NA>     
3  11.7  46.5     1     3 Bolzano-Bozen <NA>     
4  11.7  46.5     1     4 Bolzano-Bozen <NA>     
5  11.7  46.5     1     5 Bolzano-Bozen <NA>     
6  11.6  46.5     1     6 Bolzano-Bozen <NA>
```

转换为 *tibble*（即 *dataframe* 类型）后，我们看到前两列代表 *经度* 和 *纬度*。我们还看到每一行都有相关信息，例如特定地区（列 *region*），以及可能一个子区域。代码片段展示了意大利北部与奥地利接壤的博尔扎诺-博岑省的数据行。值得注意的是，对于该省份，存在多行数据，我们可以验证每个意大利省份关联的行数。

```r
italy %>% group_by(region) %>% count()
```

```
# A tibble: 95 × 2
# Groups:   region [95]
  region            n
  <chr>         <int>
1 Agrigento       146
2 Alessandria     105
3 Ancona           68
4 Aosta           110
5 Arezzo          105
# ... with 90 more rows
```

由此我们得知，每个省份（即某个地理区域，类似于美国的州或县）关联的行数不同，每一行都包含一对经纬度坐标。这些行和坐标的意义是什么？这些坐标实际上指的是平面表面（例如地理区域）在此类地图中的特定表示方式，即通过并置小的*多边形元素*来近似地理区域的真实形状。这些多边形元素不会在地图上可视化，但它们存在，并对应于数据的每一行。这解释了为什么不同区域（例如意大利省份）用不同数量的行来表示，这取决于用于近似每个区域真实形状和边界的多边形数量。除了多边形，还有其他表示地理元素的方式。这取决于它们的类型；如果不是平面表面，可以用点或线来表示。我们稍后会看到示例。

我们可以使用 *ggplot* 和函数 *geom_polygon()* 绘制与数据框 *italy* 对应的地图。列 *long* 和 *lat* 将关联到笛卡尔坐标轴 *x* 和 *y*，而属性 *group* 将分配给列 *group*。函数 *geom_polygon()* 支持样式选项，如边框的颜色和线宽，以及填充区域的颜色。图形主题 *theme_void* 是地图的常用选择，因为它没有网格、坐标轴等图形元素。图 19.3 显示了对应的地图。

读者可以使用任何其他国家的数据来复制此示例，前提是该国家存在于 *map* 包中。

![](img/f55a40b4f225930378277f4325652a27_422_0.png)

**图 19.3** 意大利各省。

```r
italy %>% ggplot(aes(long, lat, group = group)) +
  geom_polygon(color = "red", linewidth = 0.1,
               fill="ghostwhite") +
  theme_void()
```

## 19.2 分级统计图

到目前为止，我们所看到的是开始处理空间数据和地理地图的基础。现在，我们想创建我们的第一张*分级统计图*。其逻辑是，我们拥有与特定粒度（例如国家、州、县、地区或省份）的领土区域相关的数据（例如人口数据），并且我们需要一张包含相应区域作为空间数据的地图。或者反过来，我们有一张表示某些区域的地图，并且我们需要与感兴趣现象相对应的数据。给定这两个元素——数据和地图，结果将是区域根据某种颜色比例尺被着色以表示数据值。分级统计图得以普及的主要原因之一是，近年来，不同粒度的地图和关于领土区域的数据变得更加可用；另一个原因是它们引人注目、易于理解和制作。

分级统计图中使用的颜色比例尺遵循与传统图表相同的规则：当表示连续值时，通常是连续调色板；而当表示离散值时，颜色调色板是离散的、顺序的或经典的。广泛流行的示例包括用分级统计图表示选举结果（区域呈现获胜联盟或政党的颜色）、收入水平、犯罪率、种族多数群体等，例子几乎无穷无尽。

从技术上讲，我们有数据和地图，我们需要以一种连贯的方式将两者关联起来。这是一个类似于数据框连接的机制，表示区域的地理数据中的键必须与表示相同区域的数据中的相应键匹配。由此，我们可能会遇到数据框连接的典型不匹配问题，这是由于一个或两个数据框中缺少元素，或者键拼写错误（实际上对应于同一元素但写法不同）造成的。

如果逻辑清晰，我们可以运行第一个示例。作为数据，我们使用从意大利家畜登记处提取的关于登记犬只的 Excel 数据集，以及来自意大利国家统计局（ISTAT）的关于常住人口的数据集。

```r
dogs <- read_xlsx("datasets/AnagrafeCanina/
                    Cani_AnagCanina.xlsx")
istat <- read_excel("datasets/ISTAT-IT/
    Codici-statistici-e-denominazioni-al_30_06_2021.xls")
```

作为空间数据，我们使用之前的意大利各省地图（数据集 *italy*）。需要一些常见的数据整理操作来准备数据框 *italy* 和 *dogs*（后者已与数据框 *istat* 的人口数据连接），数据按地区和省份进行了聚合和对齐。这些操作可在*在线补充材料 – 第四部分 – R：数据整理，犬类登记处*中找到。有了这两个数据框（数据和地图），我们可以执行内连接操作，生成一个包含分级统计图所需所有列的唯一数据框。这里，我们使用数据框 *italy* 的列 *region* 和数据框 *dogs* 的列 *Region* 作为键进行连接。列 *Region* 表示意大利行政区（注：不熟悉地区和省份行政区分的读者可以类比美国州和县的类似区分）。

```r
italy %>% inner_join(dogs,
    by = join_by(region == Region)) -> italyDogs
```

| long | lat | Prov | Region | Pop_Reg | Dogs | Dogs × resident |
|---|---|---|---|---|---|---|
| 11.83295 | 46.50011 | Bolzano/Bozen | Trentino–Alto Adige/Südtirol | 1 073 574 | 199 100 | 0.19 |
| 11.81089 | 46.52784 | Bolzano/Bozen | Trentino–Alto Adige/Südtirol | 1 073 574 | 199 100 | 0.19 |
| 11.73068 | 46.51890 | Bolzano/Bozen | Trentino–Alto Adige/Südtirol | 1 073 574 | 199 100 | 0.19 |
| 11.69115 | 46.52257 | Bolzano/Bozen | Trentino–Alto Adige/Südtirol | 1 073 574 | 199 100 | 0.19 |
| ... | ... | ... | ... | ... | ... | ... |

我们可以再次使用 ggplot 函数 `geom_polygon()` 生成*分级统计图*，这次将属性 `fill` 定义为与犬只和居民比率（列 `Dogs x resident`）相关联的美学（即 `fill='Dogs x resident'`）。这是一个连续值，因此我们为区域选择连续调色板，并将边框设为白色。图 19.4 显示了结果。

```r
italyDogs %>% ggplot(aes(long, lat, group= group)) +
    geom_polygon(aes(fill= `Dogs x resident`),
                 colour= alpha("white", 1/2), size= 0.05) +
    scale_fill_viridis_b() +
    labs(fill= "%", title='Residents with dogs (%)') +
    theme_void()
```

我们得到了一张分级统计图；我们看到不同颜色的区域，颜色比例尺告诉我们如何理解它们。意大利中部最浅的区域（彩色图像中为黄色）是翁布里亚，显然那里的居民对狗有特别的爱。乍一看一切似乎都很好。

但有一个问题，这种可视化有些模糊，可能具有误导性。我们看到的是一张省份地图，而不是地区地图——例如，撒丁岛和西西里岛这两个主要岛屿是地区，但地图显示的是它们的省份——而数据指的是地区，因为我们是以地区名称作为键连接的数据框。从分级统计图上看，例如，撒丁岛的所有省份都有相同的犬只与居民比率，同一地区的所有其他省份也是如此。这并非真实的信息，因为在省份层面肯定存在差异，但可视化传达了不同的信息，因为它实际上告诉观察者的是，对于每个地区，其所有省份都具有相同的比率

## 19 使用R绘制地理地图

居民养狗比例（%）

![](img/f55a40b4f225930378277f4325652a27_425_0.png)

**图 19.4** 数据与地理区域之间关联不一致的分级统计图。

每居民养狗数。这是一张*不一致*的分级统计图，意味着它是错误的。你必须对数据可视化传达的信息保持高度警惕，因为传达错误信息非常容易。

正确的分级统计图应该使用相同粒度的地图和数据，要么都使用区域级别，要么都使用省级别。我们通过寻找意大利区域级别的地图来修正它，这种地图很可能可以免费获得。

### 19.2.1 Eurostat – GISCO: giscoR

对于对欧洲地理数据感兴趣的人来说，*giscoR* 包是一个宝贵的资源，因为它提供了一个应用程序编程接口（API），用于访问欧洲统计局（Eurostat）的委员会地理信息系统（GISCO），并包含一些本地数据集。

它需要 *Simple Features*（*sf*）包来实现管理标准格式的多项核心功能，这是一个关键的包，我们将在接下来的章节中详细讨论。正如我们将了解到的，*sf* 包很可能是所有支持空间数据的开源库中最有效、最有价值的包，它在各方面都确实非常出色，绝对值得了解和使用。

> **注意**
>
> *引用和来源*：Hernangomez D (2023). giscoR: Download Map Data from GISCO API - Eurostat. https://doi.org/10.5281/zenodo.4317946, https://ropengov.github.io/giscoR/

有了这两个包，我们可以使用函数 `gisco_get_nuts()`，它允许选择所谓的 *NUTS 几何数据*（https://ec.europa.eu/eurostat/web/nuts/background/），这是欧盟为不同粗糙度级别定义的地理区域的标准表示。级别 2（*nuts_level 2*）对应于行政区域，这样我们就可以获得意大利区域的地图。为了可视化它（图 19.5），我们仍然使用 ggplot，但这次函数应该是 `geom_sf()`，因为地图是 *sf* 格式。或者，也可以使用基础 R 函数 `plot()` 配合 `st_geometry()`。

```r
library(sf)
library(giscoR)

gisco_get_nuts(
  year= 2021, resolution= 20,
  nuts_level= 2, country= "Italy") %>%
  select(NUTS_ID, NAME_LATN)

ggplot() +
  geom_sf(data= nuts2_IT) +
  theme_void() -> nuts2_IT
```

让我们看看 *sf* 格式的数据组织方式。它们是 *sf* 类型，地理坐标表示在一个名为 *geometry* 的列/变量中，在我们的例子中，每个意大利区域（例如普利亚和巴西利卡塔）对应一个几何元素，*geometry* 被定义为 MULTIPOLYGON 类型，因为区域是平面表面，每一行显示一个地理坐标列表。这与之前看到的情况不同，之前每个区域有多行，每行只有一对经纬度坐标，而这里每个区域只有一行，附带一个坐标列表。

![](img/f55a40b4f225930378277f4325652a27_427_0.png)

图 19.5 意大利区域。

```
nuts2_IT

Simple feature collection with 21 features and 2 fields
Geometry type: MULTIPOLYGON
Dimension: XY
Bounding box: xmin: 6.630051 ymin: 35.49457
xmax: 18.51658 ymax: 47.09034
Geodetic CRS: WGS 84
First 10 features: NUTS_ID NAME_LATN geometry
7 ITF4 Puglia MULTIPOLYGON (((15.96243 41...
8 ITF5 Basilicata MULTIPOLYGON (((16.15755 40...
9 ITF6 Calabria MULTIPOLYGON (((16.62071 40...
10 ITG1 Sicilia MULTIPOLYGON (((15.30001 37...
26 ITF1 Abruzzo MULTIPOLYGON (((14.10346 42...
103 ITF2 Molise MULTIPOLYGON (((14.94085 41...
105 ITH3 Veneto MULTIPOLYGON (((12.64487 46...
106 ITH4 Friuli-Venezia Giulia MULTIPOLYGON (((13.44023 46...
111 ITH5 Emilia-Romagna MULTIPOLYGON (((9.878123 45...
137 ITI4 Lazio MULTIPOLYGON (((11.84686 42...
```

乍一看，*sf* 数据类型可能显得陌生，但实际上它是一个 R 数据框，因此我们可以用常规操作来处理它，例如在地理数据框 *nuts2_IT* 和 *dogs* 之间执行普通的内连接。连接键应该是区域名称，在 *nuts2_IT* 中对应于 *NAME_LATN* 列。然后，我们可以再次使用函数 *geom_sf()* 生成分级统计图，用对应于狗与居民比例的颜色比例尺填充区域。通过其他属性，我们将边界线设置为白色并设置线宽。需要一个小调整来对齐两个数据框中意大利区域的名称。图 19.6 显示了结果，现在传达的信息是一致且明确的。

居民养狗比例（%）

![](img/f55a40b4f225930378277f4325652a27_428_0.png)

**图 19.6** 数据与地理区域一致的分级统计图。

```r
nuts2_IT$NAME_LATN = str_replace_all(nuts2_IT$NAME_LATN,
  "Provincia Autonoma di Trento", "Trentino-Alto Adige/Südtirol")
nuts2_IT$NAME_LATN = str_replace_all(nuts2_IT$NAME_LATN,
  "Provincia Autonoma di Bolzano/Bozen", "Trentino-Alto Adige/Südtirol")

nuts2_IT %>% inner_join(dogs,
                       by= join_by(NAME_LATN == Region)) -> italyDogs2
italyDogs2 %>% mutate(Dogs_res= 100*`Dogs x resident`) %>%
  ggplot() +
  geom_sf(aes(fill= Dogs_res),
          color='white', linewidth=0.3)+
  scale_fill_viridis_b(option= 'cividis') +
  labs(fill="%", title="Residents with dogs (%)" )+
  theme_void() +
  theme(text= element_text(size=10))
```

## 19.3 多图与注释地图

我们考虑前一个图的两个变体。第一个变体，我们想创建三个分级统计图，它们的区别在于用于关联颜色比例尺的变量，即：每居民养狗比例、区域人口以及每个区域登记的狗的数量。这三个图形将通过 *patchwork* 包水平对齐（即 `p1|p2|p3`）。图例将被调整大小和位置。在下面的代码中，我们只完整展示一个图形，其他图形使用相同的代码生成，只是与 *fill* 美学关联的变量不同（例如 `aes(fill=Pop)`）。图 19.7 显示了结果。

```r
library(patchwork)

... -> p1

italyDogs2 %>% ggplot() +
  geom_sf(aes(fill= Pop), color='white', lwd=0.3)+
  scale_fill_viridis_b(option= 'cividis') +
  labs(fill= "Residents") +
  theme_void() +
  theme(text= element_text(size = 10),
        legend.position= 'bottom',
        legend.key.size= unit(0.4, 'cm'),
        legend.text= element_text(size=6, angle = 90,
                                  vjust = 0.5),
        legend.title= element_text(size=6))  -> p2

... -> p3

(p1 | p2 | p3)
```

![](img/f55a40b4f225930378277f4325652a27_430_0.png)

图 19.7 分级统计图，从左到右：每居民养狗比例、区域人口、每个区域登记的狗的数量。

在第二个变体中，我们添加*注释*，即放置在分级统计图上的图形和文本元素。这些注释将有两种：*代表某些城市位置的点*和相应的*城市名称*。这些元素应按照城市的正确地理位置放置，因此必须使用地理坐标。有一个小细节需要考虑：如果城市名称放置在精确的地理位置上，它会与点重叠，导致视觉效果不清晰，因此城市名称应稍微偏移，以免与代表城市精确位置的点重叠。

Ggplot 函数 `annotate()` 正是我们需要的；它的语法有一个属性 `geom` 指定*注释类型*，在我们的例子中，点将是 *point*，城市名称是 *text*；属性 `x` 和 `y` 指定注释的*经度*和*纬度*，然后是样式选项。

第二个需要考虑的重要元素是，为了将注释放置在地图上的正确位置，地图和注释必须共享相同的坐标参考系。这起初可能令人困惑，但事实是，定义地球上一个地理点没有唯一的标准方式，有多种方式，它们都同样有效。更准确地说，存在多种*坐标参考系（CRSs）*，关于 CRS 的更多细节将在后续章节中讨论。现在，重要的是要了解，为了正确对齐不同的地理对象，如地图和一些文本注释，它们都必须关联到相同的 CRS，否则坐标将无法对齐。`sf` 包的函数 `coord_sf()` 就是为此目的服务的，因为它可以指定用于解释注释属性 `x` 和 `y` 值的 CRS。我们需要指定属性 `default_crs=sf::st_crs(4326)`，告诉注释应使用 *CRS 4326* 作为解释经度和纬度值的参考。我们将在后面多次提到这个 CRS 代码 4326，因为它指的是*世界大地测量系统 1984（WGS84）*，这是全球最常用的，尽管也有许多其他系统在使用。总结这个重要概念，通过函数 `coord_sf()`，我们指定注释的纬度和经度坐标应根据代码为 4326 的 CRS 来解释，这应该与地图关联的 CRS 相对应。在这个例子中，对于地图，我们只是假设情况如此（实际上确实如此），而没有检查地图的元数据，但在未来的例子中，我们将考虑这种假设不成立的情况，需要进一步的操作。图 19.8 显示了带有注释、点和城市名称的结果，它们正确地定位在地图上。

```r
p2 +
    annotate(geom="point", x=12.496, y=41.903, color="darkred") +
    annotate(geom="text", x=11.95, y=41.903, label="Rome",
             size=3, color="darkred") +
```

![](img/f55a40b4f225930378277f4325652a27_432_0.png)

**图 19.8** 带有点和城市名称的标注地图，显示了米兰、博洛尼亚和罗马。

```
annotate(geom="point", x=9.190, y=45.464, color="darkred") +
annotate(geom="text", x=9.190, y=45.65, label="Milan",
         size=3, color="darkred") +
annotate(geom="point", x=11.342, y=44.495, color="gold") +
annotate(geom="text", x=11.6, y=44.7, label="Bologna",
         size=3, color="gold") +
coord_sf(default_crs = sf::st_crs(4326)) +
theme(text= element_text(size=12),
      legend.position= 'top',
      legend.key.width= unit(1.5, 'cm'),
      legend.key.height= unit(0.5, 'cm'),
      legend.text= element_text(size=8, angle=0, vjust=0.5),
      legend.title= element_text(size=8))
```

### 19.3.1 从 ggplot 到 Plotly 图形

我们介绍最后一个变体，使用 *plotly* 包。我们已经在第 3 部分使用过 Plotly，这里我们使用相应 R 包的一个功能，该功能可以自动将 *ggplot* 对象转换为 *Plotly* 对象，这意味着它不再是静态图像，而是一个 HTML 对象，从而丰富了标准的交互功能，如 *动态工具提示*（在此例中仅限于与 ggplot 美学属性关联的变量）和 *缩放*。在示例中，我们使用之前创建的一个 ggplot 图形，并使用 `ggplotly()` 函数将其转换为 Plotly 图形（图 19.9）。

```
library(plotly)
ggplotly(p1)
```

## 19.4 空间数据 (sp) 和简单要素 (sf)

### 19.4.1 Natural Earth

*rnaturalearth* 包是创建地理可视化和分级统计图的另一个宝贵资源。与 *giscoR* 类似，该包提供了一个 API 来连接远程在线服务 *Natural Earth* (https://www.naturalearthdata.com/)，其中包含公共领域的空间数据和地图数据集。该包提供了一些现成的矢量地图，对于其他地图，它提供了 `ne_download()` 函数允许下载。一个重要的方面是，它默认需要 *sp* 包，这是 *sf* 包的前身。我们同时加载两者，因为我们将分析它们的差异。

```
library(sf)
library(sp)
library(rnaturalearth)
```

*sp* 和 *sf* 都是 R 中的标准格式，可以轻松地相互转换。实际上，我们已经使用过它们，尽管没有特别考虑它们的差异。我们现在通过使用 *rnaturalearth* 中的地图作为示例来进行分析。让我们从由函数 `ne_countries()`、`ne_states()` 和 `ne_coastline()` 提供的更通用的地图开始。

![](img/f55a40b4f225930378277f4325652a27_434_0.png)

**图 19.9** ggplot 图像转换为 Plotly HTML 对象。

使用第一个函数，我们选择瑞典和丹麦，并且可以指定比例尺（即“小”、“中”和“大”）；第二个函数没有比例尺选项，只有国家；第三个函数可以指定比例尺，但不能选择特定区域。我们使用 `sp` 包的 `plot()` 函数来可视化地图，图 19.10 显示了这三张地图。

```
sp::plot(ne_countries(country= c("sweden", "denmark"),
                     scale= "medium"))
sp::plot(ne_states(country= c("sweden", "denmark")))
sp::plot(ne_coastline(scale= "medium"))
```

![](img/f55a40b4f225930378277f4325652a27_435_0.png)

**图 19.10** 来自 Natural Earth 的地图，瑞典和丹麦的边界与区域，海岸线世界地图。

### 19.4.2 sp 和 sf 格式：质心与多边形

我们现在深入探讨 *sp* 和 *sf* 格式的细节。刚刚创建的三张地图是 *sp* 格式，这是 *rnaturalearth* 函数返回的默认格式。如果我们尝试使用 ggplot 和 `geom_sf()` 来可视化它们，将会引发错误：`stat_sf()` 需要以下缺失的美学属性：geometry。这个错误信息很有趣。它告诉我们，在数据中，即在 *sp* 格式中，*缺少所需的变量 geometry*。我们已经在之前使用 *sf* 格式的示例中看到过该变量；*它包含每个区域的几何图形和多边形的坐标列表，用于表示平面表面*。那么，这个错误信息意味着什么？*sp* 格式没有多边形吗？我们可以使用 `str()` 函数直接检查，如下所示的代码片段。

首先，我们注意到，与 *sf* 格式一样，*sp* 格式实际上也是一个 R 数据框，因此可以被 ggplot 使用，只是不被 `geom_sf()` 函数识别，例如，`geom_polygon()` 函数本可以处理它。然后，我们看到一个变量/列和值的列表。我们识别出国家代码是 ISO 标准的 *alpha2*（两个字母的代码，如瑞典的 *SE*）、地理区域的名称（例如 Norrbotten）、瑞典的邮政编码，最后是纬度和经度坐标。这些是多边形坐标吗？不，这些是一对纬度和经度坐标，每个区域一对，因此它们只标识一个特定的地理点，而不是多个多边形。这些坐标是什么？它们代表*通常用于标识一个区域的单个点，称为该区域的质心*，它代表平面表面的地理中心。

```
sw_dk1 <- ne_states(country= c("sweden","denmark"))
str(sw_dk1)

Formal class 'SpatialPolygonsDataFrame' [package "sp"]
  ..@ data :'data.frame': 26 obs. of 121 variables:
  ...
  .. ..$ iso_a2    : chr [1:26] "SE" "SE" "SE" "SE" ...
  ...
  .. ..$ name      : chr [1:26] "Norrbotten" "Västerbotten" ...
  ...
  .. ..$ postal    : chr [1:26] "NB" "VB" "JA" "KO" ...
  ...
  .. ..$ latitude  : num [1:26] 66.8 64.7 63.3 60.8 59.8 ...
  .. ..$ longitude : num [1:26] 20.5 18.4 14.5 14.4 13.1 ...
  ...
  .. ..$ geonunit  : chr [1:26] "Sweden" "Sweden"  ...
  ...
  .. ..$ name_en   : chr [1:26] "Norrbotten" "Västerbotten" ...
  ...
```

如果我们继续查看，会识别出多边形，每个区域都有一个多边形列表。因此，即使 *sp* 格式也有关联到平面表面的多个多边形，只是组织方式与 *sf* 格式不同，并且没有 *geometry* 变量。

```
..@ polygons  :List of 26
.. ..$ :Formal class 'Polygons' [package "sp"] with 5 slots
.. .. .. ..@ Polygons :List of 10
.. .. .. .. ..$ :Formal class 'Polygon' [package "sp"]
.. .. .. .. .. .. ..@ labpt  : num [1:2] 20.1 67
.. .. .. .. .. .. ..@ area   : num 21.5
.. .. .. .. .. .. ..@ hole   : logi FALSE
.. .. .. .. .. .. ..@ ringDir: int 1
.. .. .. .. .. .. ..@ coords : num [1:663, 1:2] 18.2 18.4 ...
.. .. .. .. ..$ :Formal class 'Polygon' [package "sp"]
.. .. .. .. .. .. ..@ labpt  : num [1:2] 22.4 65.4
.. .. .. .. .. .. ..@ area   : num 0.00273
.. .. .. .. .. .. ..@ hole   : logi FALSE
.. .. .. .. .. .. ..@ ringDir: int 1
.. .. .. .. .. .. ..@ coords : num [1:17, 1:2] 22.4 22.4 ...
...
```

### 19.4.3 格式 *sp* 与格式 *sf* 的区别

理解了 *sp* 格式以及为什么尝试使用 `ggplot()+geom_sf()` 可视化 *sp* 对象会得到一个告诉我们缺少 *geometry* 变量的错误后，我们可以查看相同数据的 *sf* 格式 (https://r-spatial.github.io/sf/articles/sf1.html)。*rnaturalearth* 包的函数提供了 *returnclass* 属性，该属性可以有两个值：*sp*（默认值）或 *sf*；我们使用后一个选项来获取 *sf* 格式的数据。

```
sw_dk2 <- ne_states(country= c("sweden","denmark"),
                    returnclass= "sf")

str(sw_dk2)
Classes 'sf' and 'data.frame':  26 obs. of 122 variables:
...
 $ iso_3166_2: chr  "SE-BD" "SE-AC" "SE-Z" "SE-W" ...
 $ iso_a2 : chr "SE" "SE" "SE" "SE" 1
...
 $ name : chr "Norrbotten" "Västerbotten" "Jämtland" ...
```

正如我们已经知道的，sf 格式是一个 R 数据框，数据组织看起来与之前的 sp 格式完全相同，直到我们发现一个微小的差异：

- sp 数据：'data.frame': 26 obs. of 121 variables
- sf 数据：'data.frame': 26 obs. of 122 variables

它们具有相同数量的行（观测值），对应于地理区域，但在 sf 格式中有一个额外的变量。我们可以用 `names()` 检查。

```
names(ne_states(country= c("sweden","denmark"),
                returnclass="sf"))

[1] "featurecla" ..."iso_3166_2" ...
...
[121] "FCLASS_TLC" "geometry"
```

它在这里，geometry 列。因此，sp 格式和 sf 格式之间的区别在于，sp 在初始数据框变量之后跟随着每个区域的多边形坐标列表，而 sf 则有一个 geometry 变量，其中包含每个区域的多边形坐标列表。换句话说，这两种格式包含完全相同的信息，只是组织方式不同。这就是为什么它们可以轻松地相互转换，这只是数据重组。使用 sf 包的以下函数可以实现从 sp 格式到 sf 格式以及反向的转换：

- 从 sf 格式到 sp 格式：sf::as_Spatial()
- 从 sp 格式到 sf 格式：sf::st_as_sf()

我们用两个对象 sw_dk1（sp 格式）和 sw_dk2（sf 格式）来尝试它们。

```
# 从 sp 到 sf
sw_dk_sf <- sf::st_as_sf(sw_dk1)

# 从 sf 到 sp
sw_dk_sp <- sf::as_Spatial(sw_dk2)
```

我们验证结果的数据类型。

```
str(sw_dk_sf)
Classes 'sf' and 'data.frame': 26 obs. of 122 variables:
...
```

## 19.5 叠加图形图层

我们现在使用 Natural Earth 的功能来下载新地图，即 `ne_download()` 函数。案例研究的难度增加了，因为我们希望制作出包含多个图形和地理元素的高质量结果，接近公开演示或出版物的要求。具体来说，我们希望展示*西欧主要铁路网络的地图，并突出显示按年客流量计算最繁忙的一些火车站*。制作该图形存在一些挑战，我们需要做出图形选择，以获得清晰且令人愉悦的可视化效果。所有细节都需要精心设计。

让我们从 Natural Earth 提供的地图开始。列表可以在包文档中查看 (https://cran.r-project.org/web/packages/rnaturalearth/vignettes/rnaturalearth.html)。其中两个对我们有用：*railroads*（铁路）和 *land*（陆地）。并非所有比例尺都可用，*railroads* 只有比例尺 10。我们使用 *sf* 格式。

```r
rail <- ne_download(scale=10, type="railroads",
                    category="cultural", returnclass="sf")
land <- ne_download(scale=50, type="land",
                    category="physical", returnclass="sf")
```

通过执行 `ggplot(rail)+geom_sf()` 和 `ggplot(land)+geom_sf()`，我们得到了图 19.11 中的地图。

它们都是世界地图，对于这些地图，无法选择特定区域，必须通过指定坐标从每个地图中裁剪出来，同样使用 *sf* 函数 `coord_sf()`。在下面的代码中，西欧区域通过 `coord_sf()` 选择，CRS 4326 被指定为参考坐标系，坐标通过属性 `xlim` 和 `ylim` 定义，它们设置了一个矩形的边界，限定了感兴趣的区域。然后，通过将铁路地图叠加在陆地地图上来生成 ggplot 图形。图 19.12 显示了结果。这张地图是朝着最终结果工作的基础；现在我们必须叠加与最繁忙火车站相关的其他图形元素。

```r
ggplot() +
  geom_sf(data= land) +
  geom_sf(data= rail) +
  coord_sf(
    default_crs= sf::st_crs(4326),
    xlim= c(-10,20),
    ylim= c(35,60)
  )
```

以下将逐步解释这些操作，首先从常见的数据整理操作开始，然后逐层向 ggplot 图形添加图形元素。

步骤 1. 首先，需要火车站客流量数据。有多种获取此类数据的方法，一种简单的方法来自维基百科页面“欧洲最繁忙火车站列表” (https://en.wikipedia.org/wiki/List_of_busiest_railway_stations_in_Europe)。数据以 HTML 表格形式呈现，我们通过 *网页抓取* 技术（如第 3 部分所述）读取。需要 *rvest* 包，它包含在 *tidyverse* 中。该表格需要一些整理，因为它有两行表头，我们通过简单的数据整理操作来准备它。

步骤 2. 有了最繁忙火车站的信息，我们知道相应的城市，并且需要它们的地理坐标。通用的解决方案是找到一个包含欧洲主要城市地理坐标的数据集，但为了简单起见，我们通过查找前 14 个最繁忙火车站所在城市的坐标，手动构建了自定义数据集。

步骤 3. 将包含最繁忙火车站信息的数据集和包含城市地理坐标的数据集进行连接。生成的数据框包含了我们需要的所有信息。

步骤 4. 我们绘制基础地图，如前所述。我们希望在地图上放置对应城市位置的散点图标记，因此美学属性 x 和 y 应对应包含纬度和经度坐标的列。

步骤 5. 基本图形元素已放置，现在我们应该关注结果的视觉效果以提高质量。例如，我们不仅仅想为火车站设计简单的点，其中一些可能会重叠（即，拥有多个最繁忙火车站的城市），而且无论如何，它们也不太引人注目，我们想要比点更好的东西。这可能是气泡图的一个好场景，圆圈的面积取决于乘客数量。因此，属性 size 应该是散点图的一个美学属性。接下来，我们可能希望为不同国家的圆圈着色，因此属性 fill 也应该是散点图的美学属性。同样，由于存在拥有多个最繁忙火车站的城市，最好不要让相应的圆圈重叠，而是使用一些抖动，这意味着 `geom_jitter()` 优于 `geom_point()`。最后，我们应该使用样式选项，如透明度、形状、线宽和颜色，以创建令人愉悦的结果。所有细节都应考虑在内。

步骤 6. 我们还想显示城市名称，问题是使用经典的 `geom_label()`，它们很可能最终重叠或导致某些标签无法清晰读取，即使调整了内边距。对于这些情况，`ggrepel` 包几乎总是最佳选择，我们在第 1 部分介绍过它，它能够自动处理与点关联的标签的放置，避免重叠并提供清晰可读的布局（要使用的函数是 `geom_label_repel()`）。在这种情况下，样式选项也应仔细调整。

步骤 7. 最后的细节仍然存在，可以通过函数 `theme()` 提供的选项来管理，我们还应该选择一个调色板（记住，明智地选择，尝试几种替代方案），设置与气泡大小相关的图例，并隐藏颜色图例。

结果是一个图形，显然可以进一步改进或以不同的方式创建，但无论如何，它都具有不错的质量，无论是信息的清晰度还是视觉效果。在下面的代码中是带有内联注释的完整脚本；图 19.13 紧随其后。

```r
library(rvest)
library(ggrepel)

rail <- ne_download(scale=10, type="railroads",
                    category="cultural", returnclass="sf")
land <- ne_download(scale=50, type="land",
                    category="physical", returnclass="sf")

# 网页抓取维基百科 HTML 表格
url <- ("https://en.wikipedia.org/wiki/
        List_of_busiest_railway_stations_in_Europe")
webpage <- read_html(url)

# 对表格进行整理操作
data <- html_elements(webpage, 'table.wikitable')
data <- html_table(data, header=FALSE)
busiest_rail <- data %>%
  bind_rows() %>%
  as_tibble()

# 第一行包含无意义的值，将其省略
busiest_rail <- busiest_rail[2:97,1:8]

# 下一行的第一行是列名，我们用它来设置列名
colnames(busiest_rail)= as.character(unlist(busiest_rail[1,]))

# 第一行现在没用了，将其省略
busiest_rail= busiest_rail[-1, ]

# 一些乘客总数的值带有方括号中的注释，
# 我们将其移除
busiest_rail$Sum= busiest_rail$Sum %>%
  str_replace_all('\[[0-9a-z ]+\]', '') %>%
  as.numeric()

# 包含城市地理坐标的数据框
city <- data.frame(
"RW_St"= c("Gare du Nord", "Hamburg Hbf", 'Frankfurt(Main) Hbf',
'Zürich HB', 'München Hbf', 'Gare de Lyon', "Roma Termini",
'Berlin Hbf', 'Milano Centrale', 'Madrid Atocha', 'Köln Hbf',
'Gare Saint-Lazare', 'Berlin Friedrichstraße',
'London Waterloo'),

"Lon"= c(2.349, 9.993, 8.682, 8.545, 11.576, 2.349, 12.496,
13.404, 9.188, -3.703, 6.953, 2.349, 13.404, -0.118),

"Lat"= c(48.856, 53.551, 50.110, 47.373, 48.137, 48.856,
41.903, 52.520, 45.464, 40.416, 50.935, 48.856, 52.520, 51.509)
)

# 连接两个数据框
busiest_rail %>% left_join(city,
  by= join_by(`Railway station`==RW_St)) -> busiest_rail_geo

# Ggplot 图形
ggplot() +
  geom_sf(data= land, fill="ghostwhite") +
  geom_sf(data= rail, lwd=0.1) +
  geom_jitter(data= head(busiest_rail_geo,15),
        aes(x= Lon, y= Lat, size= Sum, fill= Country),
        color='black', alpha=0.6, shape=21, width=0.1)+
  geom_label_repel(data= head(busiest_rail_geo,15),
        aes(x= Lon, y= Lat, label= `Railway station`),
        size=2.0, alpha =0.85, na.rm = TRUE,
        box.padding = unit(0.75, "lines"))+
  scale_size_binned(range= c(3,25), n.breaks=5,
                    nice.breaks= TRUE)+
  labs(size="Passengers\n(Mil per year)",
       title="Busiest Railway Stations in Western Europe")+
  coord_sf(default_crs= sf::st_crs(4326),
           xlim= c(-10,20),
           ylim= c(35,60)) -> p1

# 样式选项
```

## 19.6 Shape文件与GeoJSON数据集

随着对地图和地理数据兴趣的增长，遇到*制图*数据和*地理数据集*是不可避免的，因为它们现在经常由市政当局和其他公共或私人主体作为开放数据提供。这使我们更接近传统*制图学*的世界，该领域最好的系统拥有悠久的传统和久负盛名的质量。然而，这些系统通常不是开源的，至少最好的那些不是，并且它们需要专门的技能来处理复杂项目，这些技能与数据科学和数据可视化只有部分重叠。

来自数据科学开源环境的工具不应妄想在高度复杂项目的层面上与那些复杂且非常专业的工具竞争，但它们已经能够以良好的方式处理制图数据和地理数据集，当然在中等复杂度项目的层面上，这对于数据可视化项目几乎总是足够的。开源工具达到这种出色质量水平的一个例子是，它们提供了处理*制图shape文件*的原生功能，无需格式转换即可直接使用。这种可能性并非微不足道，它意味着工具已经进化到支持数据和格式的显著复杂度水平，并且能够对空间数据执行复杂操作。可以肯定的是，它们已经达到了远超标准分级统计图的水平，后者只是简单的任务。

除了上一节使用的R包，我们新增一个名为*geojsonsf*的包，它是*sf*包的演进，专门用于处理*GeoJSON*格式的地理数据集，这是一种源自JSON的开放格式，属于*列表*（R）或*字典*（Python）类型，被许多开放数据提供者广泛使用（*shape file*格式比GeoJSON更早，更常见于传统制图，通常包含非常精细的地理数据）。

```r
library(tidyverse)
library(lubridate)
library(sf)
library(sp)
library(geojsonsf)
```

## 19.7 威尼斯：开放数据制图与其他地图

在本节的示例中，我们以世界上最迷人的城市之一——威尼斯为例，利用其官方来源的拓扑开放数据构建一个案例研究。主要来源是威尼斯市政当局的地形地理数据库，它作为开放数据（*意大利开放数据许可证 [IODL]*）提供，并提供了几个有趣的shape文件（https://dati.venezia.it/?q=content/carta-tecnica）。

如前所述，*shape file*是传统的制图格式，通常提供更技术性和精确的地形数据。长期以来，以原生形式读取shape文件一直是专业GIS工具的专属功能，因此R包*sf*允许通过预加载GIS驱动程序的标准支持原生读取它们，这是一个突出的功能。要使用的函数是`st_read()`。从威尼斯市政当局的制图中，我们选择一些shape文件，将它们可视化为叠加图层，以学习R工具的功能。这些shape文件是：

- *Elemento di trasporto su acqua*：`EL_ACQ.shp`
  （Strato01_Viabilita_Mobilita_Trasporti/Tema0103_AltroTrasporto）
  （译：水上交通元素）
- *Area di circolazione pedonale*：`AC_PED.shp`
  （Strato01_Viabilita_Mobilita_Trasporti/Tema0101_Strade）
  （译：行人流通区域）
- *Linea di costa marina cartografica*：`CS_MAR.shp`
  （Tema0402_AcqueMarine）
  （译：海岸线）
- *Canale*：`CAN_LAG.shp`
  （Tema0404_ReticoloIdrografico）
  （译：水文网格）
- *Ponti*：`PONTE.shp`
  （Strato02_Immobili_Antropizzazioni/Tema0203_OpereInfrastruttureTrasporto）
  （译：桥梁）
- *Scarpata*：`SCARPT.shp`
  （Strato05_Orografia/Tema0503_FormeTerreno）
  （译：陡坡）
- *Aree verdi*：`AR_VRD.shp`
  （Strato06_Vegetazione/Tema0604_VerdeUrbano）
  （译：绿地）
- *Numero civico*：`CIVICI.shp`
  （Strato03_Gestione_viabilita_indirizzi）
  （译：门牌号）

```r
waterways= st_read('datasets/Venice/Strato01_Viabilita_Mobilita_Trasporti/Tema0103_AltrTrasporto/EL_ACQ.shp')
sea= st_read('datasets/Venice/Tema0402_AcqueMarine/CS_MAR.shp')
streets= st_read('datasets/Venice/Strato01_Viabilita_Mobilita_Trasporti/Tema0101_Strade/AC_PED.shp')
canals= st_read('datasets/Venice/Tema0404_ReticoloIdrografico/CAN_LAG.shp')
bridges= st_read('datasets/Venice/Strato02_Immobili_Antropizzazioni/Tema0203_OpereInfrastruttureTrasporto/PONTE.shp')
terrain= st_read('datasets/Venice/Strato05_Orografia/Tema0503_FormeTerreno/SCARPT.shp')
green= st_read('datasets/Venice/Strato06_Vegetazione/Tema0604_VerdeUrbano/AR_VRD.shp')
civicNo= st_read('datasets/Venice/Strato03_GestioneViabilita_Indirizzi/Tema0301_ToponimiNumeriCivici/CIVICO.shp')
```

我们已经读取了shape文件，现在让我们查看其中一个R对象的内容，例如*waterways*，其内容来自*EL_ACQ.shp*。

```
Reading layer 'EL_ACQ' from data source
  'datasets/Venezia/Strato01_Viabilita_Mobilita_Trasporti/Tema0103_AltrTrasporto/EL_ACQ.shp'
  using driver 'ESRI Shapefile'
Simple feature collection with 1107 features and 27 fields
Geometry type: MULTILINESTRING
Dimension:     XY
Bounding box:  xmin: 2302196 ymin: 5012733
               xmax: 2326948 ymax: 5047500
CRS:           NA
```

我们找到的第一个信息是确认函数`st_read()`能够通过*ESRI Shapefile驱动程序*以原生形式读取shape文件（ESRI是美国公司的名称，是GIS工具市场的领导者，其广受欢迎的*ArcGIS*）。第二个信息是该对象是*sf*类型，并且对于这个shape文件，变量/列*geometry*的元素是*MULTILINESTRING*类型，而不是平面表面通常使用的多边形（即，这些元素是运河和其他水道，不是平面表面，它们没有封闭的边界）。这告诉我们一些新信息：不同的地理元素可能用不同的几何体表示。最后两项很重要。第一项指定了*边界框*，它提供了表示该区域的矩形的地理坐标。边界框通过对应于矩形区域对角线两端的两个点来定义，即左下角点（即xmin和ymin）和右上角点（即xmax和ymax）。第二项重要信息是*CRS*，我们之前已经遇到过，它表示用于此shape文件坐标的坐标系。换句话说，它是使坐标值（例如*xmin: 2302196 ymin: 5012733*）有意义的坐标系，该shape文件使用这些值来表示地理位置。如果不知道关联的是哪个CRS，我们根本不知道纬度2302196和经度5012733意味着什么。这正是这个shape文件的情况，shape文件中没有与CRS元数据相关的指示。这是错误吗？这奇怪或特殊吗？完全不是，相反，看到没有CRS指示的shape文件相当常见。这并不意味着坐标值没有意义，它们很可能根据某个CRS是完全有意义且正确的，只是没有作为元数据在shape文件中声明。但是，正如数字对象中包含的几乎所有元数据一样，拥有它可能对各种功能有用，但几乎从来不是严格必要的，因为如果元数据不存在，可以在读取文件时手动设置，或者在随附文档中找到。

因此，没有指定CRS不一定是个问题，如果我们无法在需要将一个地理图层叠加到另一个图层时发现CRS是什么，那就会成为问题，因为如果CRS不同，坐标将无法对齐。简而言之，结果将是一团糟，叠加时相同的地方将无法对应。这就是为什么清楚理解CRS的作用如此重要，可能不需要知道每个CRS的细节，坐标系统是如何定义的，它们的历史等等，那是制图师的技能；但必须知道它们在叠加不同地形图层时的作用，何时需要指定CRS，以及何时需要进行坐标系转换以对齐来自不同CRS的坐标图层。

让我们回到我们的案例研究。由于从读取shape文件生成的所有*sf*对象都没有声明CRS，一种可能性是手动设置此信息。使用*sf*函数`st_set_crs()`很容易，但真正的问题是确定应该定义哪个CRS。为此，按照制图中的惯例，文档很可能会提供帮助。事实上，威尼斯市政当局制图的随附信息正确地明确指出：*Sistema di riferimento cartografico: Monte Mario/Italy Zone 2 (fuso E) – Datum: Roma 40 – Proiezione: Gauss-Boaga – Fuso: Est (EPSG 3004)*。我们保留了意大利语的陈述，因为那是需要查看的原始来源，但很容易识别它指定了制图参考系统（即*Sistema di riferimento cartografico*，意为CRS），这个特定的系统称为*Monte Mario/Italy Zone 2*，在意大利制图投影中非常常见（许多使用的CRS都类似地基于本地地形参考）。对我们重要的是*EPSG 3004*提供的信息，因为3004是这个*Monte Mario* CRS的数字代码（也可以通过在线搜索轻松检索）。所以，现在我们有了所需的信息。并且可以使用函数 `st_set_crs()` 为所有这些 sf 对象设置 CRS 为 3004。在图 19.14a,b 中，展示了威尼斯街道和运河的图层，目前仅作为单独图层显示，没有叠加其他内容（*注意*：对于那些去过威尼斯的人来说，这些图层的地形可能看起来令人困惑，它看起来不像你见过的威尼斯；原因是你可能只了解威尼斯岛屿部分的一小部分，即历史和旅游区域，但市政当局管辖的范围更大，部分在岛上，部分在大陆上）。

**图 19.14** (a/b) 威尼斯、街道和运河的制图图层。

图 19.14（续）

```r
streets.crs <- streets %>% st_set_crs(3004)
canals.crs <- canals %>% st_set_crs(3004)
```

```r
ggplot() +
  geom_sf(data= streets.crs, color= "black", lwd=0.1) +
  theme_void() -> plot1
```

```r
ggplot() +
  geom_sf(data= canals.crs, fill= "lightblue") +
  theme_void() -> plot2
```

同样，我们对所有其他 sf 对象执行相同操作。

```r
waterways.crs <- waterways %>% st_set_crs(3004)
sea.crs <- sea %>% st_set_crs(3004)
terrain.crs <- terrain %>% st_set_crs(3004)
green.crs <- green %>% st_set_crs(3004)
civicNo.crs <- civicNo %>% st_set_crs(3004)
bridges.crs <- bridges %>% st_set_crs(3004)
```

我们现在添加一个非必要但有助于清晰理解 CRS 管理的步骤：我们使用 GeoJSON 格式的地理地图，这是一种与制图 shape 文件不同的数据格式，仅包含威尼斯市政当局的边界线。这是一种非常常见的地图类型，我们在早期示例中已经使用过，通常以开放格式提供。我们从 OpenPolis (https://github.com/openpolis/geojson-italy/tree/master/geojson) 获取它，另一个可选来源是 Cartography Vector (https://cartographyvectors.com/map/728-venice)。OpenPolis 地图包含所有意大利市政当局，因此我们只提取威尼斯（意大利语：Venezia）。

对于 GeoJSON 格式，`geojsonsf` 包提供了函数 `geojson_sf()`，它是 `sf` 包的扩展，用于支持 GeoJSON 和 TopoJSON 格式（两者差异很小，与我们的分析无关）。函数 `geojson_sf()` 返回一个 sf 对象，即一个数据框，我们可以使用常见的 `filter()` 轻松提取威尼斯；然后使用 `ggplot()+geom_sf()` 可视化该对象（见图 19.15）。

```r
ven_map <- geojsonsf::geojson_sf("datasets/OpenPolis/
                                limits_IT_municipalities.geojson")

ven_map <- filter(ven_map, name == 'Venezia')
ven_map %>% ggplot() + geom_sf()
```

这是一张简单的地图；我们查看其特征：

```
Simple feature collection
Geometry type: MULTIPOLYGON
Dimension:     XY
Bounding box: xmin: 7.229827 ymin: 44.90396
             xmax: 7.973126 ymax: 45.44821
Geodetic CRS:  WGS 84
```

**图 19.15** 威尼斯市政边界地图。

作为一个平面，它通过多边形表示，这次指定了关联的 CRS：*WGS 84* 是其版本。这是最常见的坐标系之一，至少在西方国家如此，其边界框以熟悉的北纬和东经度数表示。其代码是 *CRS 4326*，此时我们已经很熟悉了。

因此，现在我们有了来自制图 shape 文件的 *sf* 对象，其坐标根据 Monte Mario 参考系表示，以及这张根据 WGS 84 参考系表示坐标的地图。这些对象不能相互叠加，因为坐标无法对齐（你可以尝试，它们不会匹配）。

这种情况下的解决方案很直接：要么将 WGS 84 表示的坐标转换为 Monte Mario 坐标，要么将 Monte Mario 坐标转换为 WGS 84。没有其他办法。

这一步应该被清晰理解。这与之前设置 *sf* 对象中未指定的 CRS 的情况非常不同。那只是将元数据值写入 *sf* 文件的操作，我们没有触及坐标值。而这里，我们需要*将坐标值从一个 CRS 转换到另一个*，这完全是另一回事。我们需要一个*坐标转换函数*：

`st_transform()`。为简单起见，我们选择将带有边界线的地图对象（*ven_map*）的坐标从 WGS 84 转换为 Monte Mario，其 CRS 代码为 3004。

```r
ve_map.crs <- ven_map %>% st_transform(3004)
```

如果我们查看对象 *ve_map.crs* 的细节，会识别出有一个要素，因为我们只提取了威尼斯，几何体通过多边形创建，现在 CRS 是 Monte Mario，边界框坐标值根据该 CRS 表示。

```
Simple feature collection with 1 feature and 18 fields
Geometry type:  MULTIPOLYGON
Dimension:      XY
Bounding box:   xmin: 2298936 ymin: 5012153
                xmax: 2332383 ymax: 5050100
Projected CRS: Monte Mario / Italy zone 2
```

现在我们可以将这些图层，包括地图，相互叠加。图 19.16 是通过叠加地图、街道图层和运河图层实现的。

```r
ggplot() +
  geom_sf(data= ve_map.crs, fill= "ghostwhite") +
  geom_sf(data= streets.crs, color= "gray", lwd=0.1) +
  geom_sf(data= canals.crs, fill= "lightblue") +
  theme_void()
```

生成的地图信息丰富且清晰易读。这个第一个示例可以通过多种可能的方式扩展，就像图层叠加组合所允许的那样多。通过我们的 *sf* 对象，我们可以添加海岸线、桥梁、水道、绿地和地形，但通过威尼斯的制图数据还可以获得更多。

我们利用函数 `coord_sf()` 的另一个特性，它允许我们定义感兴趣区域的坐标，我们可以从 *sf* 对象中裁剪出来。我们关注大多数游客更熟悉的威尼斯部分，即拥有古老宫殿、桥梁和标志性运河的历史岛屿部分。我们使用属性 `xlim` 和 `ylim`，其作用与*边界框*相同，即感兴趣区域矩形的左下角和右上角点。这个示例还有一个额外的复杂性：坐标值是用 Monte Mario CRS 表示的，而不是常见的北纬和东经度数。需要几个步骤：

*步骤 1.* 首先，我们在熟悉的经度和纬度度数中找出两个点的坐标，*xmin*、*ymin* 和 *xmax*、*ymax*。我们可以通过查看提供所选位置地理坐标的在线地图轻松找到它们；否则，我们可以使用 GeoJSON 文件中的地图（它以 WGS 84 坐标表示），通过函数 *coord_sf()* 裁剪它，直到产生所需的区域。

**图 19.16** 威尼斯、市政区域、街道和运河图层。

**图 19.17** 威尼斯历史岛屿部分，叠加图层的地图。

*步骤 2.* 一旦我们确定了通常经度和纬度度数中的坐标，就应该将它们转换为 Monte Mario CRS，例如通过在线服务如 https://epsg.io/transform#s_srs=4326&t_srs=3004&x=NaN&y=NaN，其中通过指定源 CRS 为 4326 和结果 CRS 为 3004 来设置转换。这样我们就可以裁剪所有 sf 对象并再次叠加它们。虽然需要一点努力，但结果绝对值得，因为现在威尼斯以其标志性且独特的形状出现（图 19.17）。

```r
ggplot() +
  geom_sf(data=ve_map.crs, fill= "ghostwhite") +
  geom_sf(data=canals.crs, fill= "skyblue2") +
  geom_sf(data=waterways.crs, color= "skyblue2") +
  geom_sf(data=sea.crs, color= "skyblue4") +
  geom_sf(data=bridges.crs, fill= "tomato3") +
  geom_sf(data=streets.crs, color= "gray", lwd=0.1) +

  coord_sf(default_crs = sf::st_crs(3004),
           xlim = c(2308690,2316697),
           ylim = c(5030945,5036255)) +
  theme_void() -> plot2
```

### 19.7.1 瓦片网络地图

在可视化地理数据时，通常会使用底图。在前面的例子中，我们使用了最简单的一种，仅包含边界线和填充颜色的区域。除此之外，还存在许多其他类型和视觉外观的底图，从逼真的地形图到政治或街道地图，变化多样，有些特别新颖且引人注目。使用底图可能出于信息性原因（例如显示道路或地形），也可能是出于美学考虑，只是为了获得更好看的最终效果。通常，底图的角色由所谓的*瓦片网络地图*实现，或简称为*瓦片地图*。

这个名字可能听起来不熟悉，但每个人都见过它们：当我们使用在线地图服务（如谷歌地图、OpenStreetMap等）时，我们看到的底图就是瓦片地图，即那些提供缩放功能（通常通过触摸板或触摸屏上的手势控制）、允许我们放置标记以设置位置以及其他交互功能的地图。同样的瓦片地图也用于我们正在研究的工具进行数据可视化；其使用没有技术限制，但存在商业限制，因为越来越多的瓦片地图提供商已将其过去免费提供的服务转变为付费订阅服务，最著名的例子是谷歌地图。对于商业提供商，需要一个*API密钥*，这是一个用于下载地图的特定代码。获取API密钥的方式取决于特定商业服务的法律条款。尽管如此，仍有一些瓦片地图提供商保留了免费选项，其中包括*Stamen*（http://maps.stamen.com/）、*OpenStreetMap*（https://wiki.openstreetmap.org/wiki/Tiles），以及在有限程度上的*Carto*（https://carto.com/blog/getting-to-know-positron-and-dark-matter）。*谷歌地图*允许在每月一定阈值内免费使用瓦片地图，但即便如此，也需要通过正式的合同订阅获取API密钥。对于这种向商业领域演变的现象，可以这样评论：一方面，自由实验瓦片地图的可能性已大幅缩减；另一方面，这很可能是一个信号，表明地理数据可视化正日益专业化和普及，这已成为事实并持续增长。

#### 19.7.1.1 ggmap 包

在更好地理解背景之后，我们现在可以将注意力转向`ggmap`包，它提供了两个有用的功能：`get_stamenmap()`和`ggmap()`。通过前者，我们可以访问Stamen在线服务器下载免费地图；而后者则用于替代`ggplot()`函数来创建图形。该包曾经允许访问谷歌地图和OpenStreetMap的地图，但现在已经不再支持。

> **注意**
>
> *引用：* D. Kahle and H. Wickham. ggmap: Spatial Visualization with ggplot2. The R Journal, 5(1), 144–161. URL http://journal.r-project.org/archive/2013-1/kahle-wickham.pdf

让我们考虑一个基本示例。我们可以用WGS 84坐标指定地理区域（变量*mapbound*），并从中下载Stamen提供的可用地图之一。这里，我们以威尼斯底图为例，展示Stamen瓦片地图的两种主要类型：*Terrain*和*Toner*。第二种可以通过以下代码获得，只需将`maptype='toner'`替换即可。为了可视化它们，我们使用`ggmap()`。视觉效果的差异从图19.18a和图19.18b中显而易见。

```
library(ggmap)

mapBound <- c(left=12.30, bottom=45.40, right=12.40, top=45.45)
basemap <- get_stamenmap(bbox= mapBound, zoom=13,
                        messaging= FALSE, maptype= 'terrain')
ggmap(basemap) + theme_void()
```

Stamen的免费瓦片地图信息量不大，它们仅用于美学目的，作为其他叠加信息层的基础。关于*ggmap*包的一点评论是，它提供了良好的功能，但不幸的是，它缺乏对谷歌地图和OpenStreetMap的支持。尽管如此，它仍然值得一提和尝试。

#### 19.7.1.2 Leaflet 包

R包*leaflet*在技术上是一个*包装器*，即一个接口，使得访问不同软件模块的功能成为可能，该模块是JavaScript库*leaflet.js*，广泛用于网站（甚至非常流行的网站）中的交互式网络地图（https://leafletjs.com/）。

Leaflet具有许多特性，使其成为可视化交互式地理地图的完整工具，而不仅仅是一个具有一些有用功能的库。因此，Leaflet绝对是一个值得认真考虑的解决方案。关于Leaflet功能的更详细概述将在最后的Python章节中介绍，然而，这里为R展示的所有示例在Python中也完全可以复制，只需调整代码，因为特定功能在两种环境（R和Python）中都是完全相同的，因为它们都使用了对同一个JavaScript库的包装器。

我们来看一个简单的例子。创建*leaflet*对象的函数是`leaflet()`，它默认从*OpenStreetMap*下载瓦片地图。

其逻辑类似于ggplot，符合*图形语法*。通过函数`addTiles()`，我们创建了由瓦片地图构成的第一层，作为*leaflet*对象。接下来，我们可以指定某个区域，否则默认是世界地图。通过函数`fitBounds()`，我们可以定义特定区域的坐标，即边界框，其属性`lng1`、`lat1`和`lng2`、`lat2`以WGS 84坐标表示，分别为北纬和东经。最后，在这个简单示例中，我们使用函数`setView()`指定地图中心的坐标（即使用的坐标对应于威尼斯的里亚托桥），并通过属性`zoom`设置缩放级别。

```
library(leaflet)

mapL <- leaflet() %>%
  addTiles() %>%
  fitBounds(lng1= 12.30, lat1= 45.40,
            lng2= 12.40, lat2= 45.45) %>%
  setView(12.3359,45.4380, zoom=14)
mapL
```

结果是一张来自OpenStreetMap的地图，其信息内容比Stamen地图更丰富，不仅作为美观的底图，即使单独使用也能为观察者提供有用信息。在此底图之上，可以添加其他图形元素，如位置标记和动态工具提示。Leaflet提供了缩放功能，允许以极高的细节和出色的质量观察地图，如图19.19a和图19.19b所示。

还有其他瓦片网络地图可用，尽管实际可用性取决于所选的特定区域（http://leaflet-extras.github.io/leaflet-providers/preview/index.html）。要使用它们，需要*leaflet.providers*包。在示例中，我们添加了Stamen的*Toner*地图、Carto的*Positron*地图和ESRI的*WorldImagery*地图。图19.20a、图19.20b和图19.20c显示了相应的底图。

```
library(leaflet.providers)

mapL %>% addProviderTiles(providers$Stamen.Toner) -> plot1
mapL %>% addProviderTiles(providers$CartoDB.Positron) -> plot2
mapL %>% addProviderTiles(providers$Esri.WorldImagery) -> plot3
```

### 19.7.2 瓦片网络地图与 sf 对象的图层

到目前为止，我们看到的都是使用ggmap和Leaflet包仅展示底图的例子，对于Leaflet，这些底图可以通过包提供的图形元素进行丰富。然而，这还不够，因为我们正在处理拓扑图层（即制图形状文件、GeoJSON数据集），对于这些图层，我们

#### 19.7.2.1 使用 ggmap 的瓦片网络地图

若非坐标系统具有不同的 CRS（如本案例研究中所示）所带来的复杂性，本案例本不会产生任何特殊问题。文档中的示例通常基于所有图层具有相同 CRS（通常是 WGS 84）的假设进行展示，这消除了任何障碍。然而，现实总是比教学示例更复杂，正如谚语所说，魔鬼藏在细节中。当图层具有不同的 CRS（即 WGS 84 和 Monte Mario）时，我们有两个主要选项：

- 将为 Monte Mario CRS 定义的所有 sf 对象（即制图图层）的坐标转换为 WGS 84 坐标，即底图的坐标。
- 将底图坐标从 WGS 84 转换为 Monte Mario CRS。

两种选项各有利弊，让我们从第一个开始。

选项 1：*从 Monte Mario 到 WGS 84 CRS*。此选项的主要*缺点*是我们需要转换多个 *sf* 对象以匹配单个底图对象的坐标，但*优点*是它是一个易于执行的操作。以下代码片段展示了 *sf* 对象的重复坐标转换。这里，我们还包含了绿色区域图层，然后我们使用 *ggmap*（底图），类似于我们使用普通 *ggplot* 图形时的做法。

```r
canals.4326 <- canals.crs %>% st_transform(4326)
streets.4326 <- streets.crs %>% st_transform(4326)
green.4326 <- green.crs %>% st_transform(4326)
bridges.4326 <- bridges.crs %>% st_transform(4326)
waterways.4326 <- waterways.crs %>% st_transform(4326)
civicNo.4326 <- civicNo.crs %>% st_transform(4326)
```

```r
ggmap(basemap) +
  geom_sf(data= canals.4326, fill= "skyblue2",
          inherit.aes= FALSE) +
  geom_sf(data= streets.4326, color= "gray", lwd=0.1,
          inherit.aes= FALSE) +
  geom_sf(data= waterways.4326, color= "skyblue2",
          inherit.aes= FALSE) +
  geom_sf(data= bridges.4326, fill= "tomato3",
          inherit.aes= FALSE) +
  geom_sf(data= green.4326, size=0.05, alpha=0.01,
          color= "forestgreen", inherit.aes= FALSE) +
  geom_sf(data= civicNo.4326, color= "darkred",
          inherit.aes= FALSE) +
  coord_sf(default_crss= sf::st_crs(4326),
           xlim= c(12.30,12.40),
           ylim= c(45.40,45.45)) +
  theme_void()
```

选项 2：从 WGS 84 到 Monte Mario CRS。此解决方案的明显优势是我们只有一个对象需要转换坐标。缺点是，对于使用 ggmap 的 get_stamenmap() 生成的底图，将其坐标转换为不同的 CRS 并非易事，因为生成的对象不是 sf 数据类型（即 R 数据框），而是 raster 类型的 ggmap 对象，即位图，例如 PNG 或 JPG 图像。深入探讨光栅图像的细节超出了本书的范围，但我们建议读者参考优秀的 R 包 terra 及其文档。

就我们的目标而言，我们需要知道的是，使用 st_transform() 函数进行标准转换是无效的。为了正确执行转换，存在一些经验性解决方案，虽然它们效果相当好，但文档记录不完善，因此需要花费一些精力。对于我们的情况，我们选择了一个被证明有效的解决方案，该方案由社区提出，特别是用户 andyteucher 在 2018 年的一篇帖子中提出 (https://stackoverflow.com/questions/47749078/how-to-put-a-geom-sf-produced-map-on-top-of-a-ggmap-produced-raster/50844502#50844502)。其思想是实现一个自定义函数 (ggmap_bbox)，巧妙地操作 ggmap 对象的格式，使其与 sf 包函数 st_transform() 期望的格式兼容。以下代码展示了这个自定义函数，保留了用户 andyteucher 的原始注释，仅针对我们的案例研究进行了调整，以将坐标从 WGS 84 (CRS 4326) 转换为 Monte Mario (CRS 3004)。与所有自定义解决方案一样，只有在缺乏至少同等质量的标准解决方案时才应选择它，但它确实诚实地完成了工作。

```r
ggmap_bbox <- function(map) {
  if (!inherits(map, "ggmap")) stop("map must be a ggmap object")

  # Extract the bounding box (in lat/lon) from the ggmap
  # to a numeric vector, and set the names to
  # what sf::st_bbox expects:

  map_bbox <- setNames(unlist(attr(map, "bb")),
                       c("ymin", "xmin", "ymax", "xmax"))

  # Convert the bbox to an sf polygon, transform it to 3004,
  # and convert back to a bbox (convoluted, but it works)

  bbox_3004 <- st_bbox(st_transform(st_as_sfc(st_bbox(map_bbox,
                    crs = 4326)), 3004))

  # Overwrite the bbox of the ggmap object with the
  # transformed coordinates

  attr(map, "bb")$ll.lat <- bbox_3004["ymin"]
  attr(map, "bb")$ll.lon <- bbox_3004["xmin"]
  attr(map, "bb")$ur.lat <- bbox_3004["ymax"]
  attr(map, "bb")$ur.lon <- bbox_3004["xmax"]
  map
}
```

```r
# Use the function:

map <- ggmap_bbox(basemap)
```

这样，*raster* 底图对象就符合了 `st_transform()` 函数的要求，然后坐标被转换为与制图图层相同的 CRS，我们现在可以可视化生成的地图。代码与*选项 1* 中展示的相同，只是使用了 `coord_sf()` 函数的指令。

```r
ggmap(map) +
  ...
  coord_sf(default_crs = sf::st_crs(3004),
           xlim = c(2308690, 2316697),
           ylim = c(5030945, 5036255)) +
  theme_void()
```

两种解决方案生成的地图是相同的，只是经验性自定义解决方案引入的底图与制图图层之间存在微小的错位，这个误差可以通过更精确地调整边界框参数来纠正，这证实了经验方法只应在标准方法不可用时采用。图 19.21a 和图 19.21b 展示了使用不同瓦片网络地图的两个结果地图版本，第一种情况是 OpenStreetMap，第二种是 Stamen Toner，绿色区域现在可见。

#### 19.7.2.2 使用 Leaflet 的瓦片网络地图

Leaflet 支持有限的 CRS 种类 (https://leafletjs.com/reference.html#crs)，因此，对于我们的案例研究，更方便的做法是让所有对象都使用 WGS 84 坐标，因此以与之前相同的方式将制图图层从 Monte Mario 转换为 WGS 84。与之前仅可视化 Leaflet 底图的简单示例相比，现在我们必须在其上添加图形图层。为此，我们必须分别使用 Leaflet 函数 addPolygons() 和 addPolylines() 来添加具有通过多边形或多线定义的几何图形的图层。

我们来看两个例子。第一个例子，我们复制刚刚用 ggmap 制作的分层地图。语法直观，结果是 HTML 格式，因此我们使用 htmltools 包的 save_html() 函数保存它。作为一个 HTML 对象，它提供了原生功能，如缩放，可通过手势或点击带有 + 和 – 符号的按钮激活。图 19.22a 和图 19.22b 展示了生成的 HTML 地图的两个截图，分别是威尼斯完整地图和放大里亚托桥 (Ponte di Rialto) 和圣马可广场 (Piazza San Marco) 的细节。瓦片地图是 Carto Positron。

```r
mapL <- leaflet(width=800, height=800) %>%
    addTiles() %>%
    fitBounds(lng1= 12.30, lat1= 45.40,
              lng2= 12.40, lat2= 45.45) %>%
    setView(12.3359, 45.4380, zoom=14) %>%
    addProviderTiles(providers$CartoDB.Positron) %>%
    addPolygons(data= canals.4326, fill="skyblue3", weight=0.5) %>%
    addPolygons(data= streets.4326, color= "gray", weight=0.5) %>%
    addPolygons(data= bridges.4326, color="tomato", weight=1.5) %>%
    addPolygons(data= green.4326, weight = 0.5, color="forestgreen")

htmltools::save_html(mapL, "Leaflet1.html")
```

在第二个例子中，我们引入了一个 Leaflet 非常典型的交互功能：与地理元素关联的动态弹出窗口（在这种情况下是弹出窗口而不是工具提示，因为需要点击地图才能显示它们，而不仅仅是鼠标悬停）。为简单起见，我们使用一个制图图层 (civicNo.4326)，其元素是与建筑物对应的门牌号。此图层将用于两个目的：在地图上表示图形元素，正如我们之前在其他图层中看到的那样，但现在也作为数据框

### 19.7.3 带标记和注释的地图

本节最后，我们将展示交互式地图的另一个典型部件：用于标示特定地理点的*标记*，在本例中还辅以*注释*。这正是 Leaflet 大放异彩、几乎无可匹敌的交互式地图功能，不过使用 ggplot 也能实现类似效果，我们将分别展示这两种情况。首先从 ggplot 开始。

图钉标记来自 Freepik（www.flaticon.com）制作的免费图标，通过 `ggimage` 包的 `geom_image()` 函数在 ggplot 中使用。文本注释则由 `ggrepel` 包的 `geom_label_repel()` 函数生成，我们在之前的示例中已经使用过。底图采用威尼斯市政厅提供的地图图层，数据则通过一个包含少量兴趣点的小型自定义数据框创建。图 19.25 所示的结果在美学上依然简洁，但其概念再次展现了趣味性，能够启发许多应用和变体。

```
library(ggimage)
icon= "./pin.png"

data= data.frame(
  name= c("Guggenheim Museum, Dorsoduro 701-704",
         "Ca' d'Oro, Cannaregio 3932",
         "Ca' Foscari University, Dorsoduro 3246",
         "Cinema Palace, Lungomare Guglielmo Marconi"),
  lon= c(45.4308, 45.44065, 45.4345, 45.40579),
  lat= c(12.3315, 12.33413, 12.3264, 12.36719))

ggplot() +
  geom_sf(data= strade.4326, color= "cornsilk3", lwd=0.1) +
  coord_sf(default_crs = sf::st_crs(4326),
           xlim= c(12.30, 12.40), ylim= c(45.40, 45.45)) +
  theme_void() -> plotX2
```

```
plotX2 +
  ggrepel::geom_label_repel(data= data,
                           aes(x= lat, y= lon, label= name),
                           size=2.5, alpha=0.7, na.rm=TRUE,
                           box.padding= unit(0.75, "lines")) +
  ggimage::geom_image(data= data,
                      aes(x= lat, y= lon, image= icon),
                      size=0.05)
```

最后，我们使用 Leaflet 来实现相同的示例，它将生成质量好得多的结果，类似于我们在在线地图上习惯看到的效果。我们使用相同的兴趣点。数据需要通过转换函数 `st_as_sf()` 并指定坐标参考系统（CRS）转换为 *sf* 对象。新意在于 Leaflet 的 `addCircleMarkers()` 函数，它不仅添加简单的标记图标，还添加*圆形标记*，当地图缩小时，这些标记会动态地将多个邻近标记聚合为一个视觉表示；当地图放大时，又会重新分解为单个标记（通过属性 `clusterOptions= markerClusterOptions()` 实现）。动态弹出值通过属性 `popup= ~name` 从 *sf* 对象的 *name* 列中收集，使用了我们在前一个示例中解释过的波浪符号特殊语法。作为瓦片地图，这次我们尝试使用具有真实感表示的 *Esri.WorldImagery*。

图 19.26a 的较大视图显示了一个位于威尼斯丽都岛的标记，带有弹出窗口，对应 Cinema Palace；另一个标记（原图中为红色）对应大运河上的 Ca' d'Oro，这是一座令人惊叹的威尼斯历史宫殿；第三个较大的标记（原图中为绿色）带有数字 2，表示它是两个彼此靠近的单个标记（即威尼斯古根海姆美术馆和 Ca' Foscari 大学）的动态聚合标记，如果地图放大，它们将被揭示出来，如图 19.26b 所示。

```
data= data.frame( name= c("Guggenheim Dorsoduro 701-704",
                    "Ca d'Oro Cannaregio 3932",
                    "Univ. Ca' Foscari Dorsoduro 3246",
                    "Palazzo del Cinema Lungomare Guglielmo Marconi"),
             lon= c(45.4308, 45.44065, 45.4345, 45.40579),
             lat= c(12.3315, 12.33413, 12.3264, 12.36719))
```

```
data <- data %>%
  sf::st_as_sf(coords= c("lat", "lon"), crs= 4326)
```

```
mapL <- leaflet(data, width=800, height=800) %>%
  addProviderTiles(providers$Esri.WorldImagery) %>%
  fitBounds(lng1= 12.30, lat1= 45.40,
            lng2= 12.40, lat2= 45.45) %>%
  setView(12.3359, 45.4380, zoom=14) %>%
  addCircleMarkers(popup= ~name,
                   radius=10, fillOpacity=0.7,
                   stroke= FALSE, color= 'tomato',
                   clusterOptions=markerClusterOptions())
htmltools::save_html(mapL, "./Fig19.26.html")
```

## 19.8 使用 tmap 制作专题地图

R 包 *tmap*（*thematic map* 的缩写，https://r-tmap.github.io/tmap/）是一个专门用于空间数据可视化的独特工具，因其出色的质量而迅速获得关注和好评。它遵循*图形语法*，并与 *sf* 包良好集成，从而成为使用 ggplot/ggmap 制作地理地图（或 tmap 术语中的*专题地图*）的有力替代方案。它绝对值得在数据可视化中认真考虑和实际使用。

![](img/f55a40b4f225930378277f4325652a27_474_0.png)

(b)

**图 19.26** *（续）*

> **注意**

*引用：* Tennekes M (2018). "tmap: Thematic Maps in R." *Journal of Statistical Software*, **84**(6), 1–39. doi:10.18637/jss.v084.i06.

使用该包的一个潜在障碍是，过去曾有报告称在 MacOS 上由于某些不兼容的依赖项而出现安装问题，这在 R 和 Python 环境中都并非罕见。这就是为什么有时在网上会看到建议优先在 Windows 上使用它的原因。与这些评论相反，本书作者在编写过程中的经验是，在 MacOS (Catalina v. 10.15.17) 上安装 tmap (v. 3.3-3) 及其依赖项是完美无缺的，而该平台正是用于开发所有示例的平台。因此，对于 MacOS 用户的建议是不要被那些报告 MacOS 问题的评论所吓倒，而是应该尝试一下 tmap，因为很可能一切都会非常顺利，或者依赖性问题很容易解决，就像许多其他包一样，只需安装不同版本的依赖项即可，这通常会在安装错误消息中说明。

```r
library(tidyverse)
library(tmap)
library(sf)
library(sfheaders)
```

对于使用 tmap 的案例研究，我们从威尼斯转移到罗马，显然这是另一个为数据可视化实践提供丰富建议和可能性的主题，这也要归功于良好的开放数据可用性。我们从基础示例开始，即使用多边形作为定义平面区域的隐藏元素来可视化简单地图，在本例中是罗马的地名区域。我们使用 GeoJSON 数据集 *Rome Capital – Maps of Municipalities*，其中包含罗马行政区的地理数据，并使用 sf 函数 `read_sf()` 读取它。我们获得一个 sf 对象，从中可以提取两个数据框：一个用于 *neighborhoods*（意大利语：*quartieri*），即通常位于历史市中心之外的地形区域；第二个用于 *districts*（意大利语：*rioni*），即中心区域的历史划分。

对于可视化，主要的 tmap 函数有：

- `tm_shape()`：它创建一个 tmap 对象。第一个属性代表数据，数据应为 sf 格式（几何）或 stars 格式（一种我们将不分析的栅格数据类型）；第二个属性是 name，即在视图模式下显示 tmap 图时与图例关联的标题（稍后会详细介绍）；第三个属性是 projection，指定与地理坐标关联的 CRS，默认情况下它采用 sf 对象元数据中声明的 CRS；下一个属性是 bbox，定义边界框，即地图的大小；接下来的属性对于我们讨论的重要性较小。
- `tm_polygons()`：它绘制以多边形为几何形状的地图。它有两个变体：`tm_fill()` 和 `tm_borders()`，分别用于为每个区域的内部或仅边界线着色，可以使用预设颜色或根据关联变量的值（后一种情况在技术上生成分级统计图）。属性 title 是图例的标题。
- `tm_layout()`：它允许配置地图的样式选项，例如用作底图的瓦片网络地图、颜色、边距和图例。在这种情况下，属性 title 是绘图的标题。

在以下示例中，我们还使用了函数 `tmap_options()`，它允许为 `tmap` 对象定义全局选项，例如图例中要显示的最大类别数，以避免图例过长和过于庞大。我们指定一些样式选项，例如图例的标题、位置和大小。为了与后续使用 Leaflet 保持一致，我们将所有具有 Monte Mario 坐标的 `sf` 对象转换为 WGS 84。

```r
roma <- read_sf('dataset/tmap/Rome/Neighbor/Roma_quartieri.geojson') %>% st_transform(4326)

# 'Quartiere' means 'Neighborhood', 'Rione' is 'District',
# 'Tipologia' is 'Type'

roma %>% filter(TIPOLOGIA == 'Quartiere') -> data1
roma %>% filter(TIPOLOGIA == 'Rione') -> data2

# NEIGHBORHOODS

tm_shape(data1) +
  tmap_options(max.categories=35) +
  tm_polygons("quartiere",
              title='Neighborhoods')+
  tm_layout(legend.position= c("right", "top"),
            title='Rome Neighborhoods',
            title.position= c('left', 'top'),
            legend.width=100)

# DISTRICTS

tm_shape(data2) +
  tmap_options(max.categories=35) +
  tm_polygons("quartiere",
              title='Districts')+
  tm_layout(legend.position= c("right", "top"),
            title='Rome Districts',
            title.position= c('left', 'top'),
            legend.width=100)
```

结果是两张简单的罗马社区和区的分级统计图（图 19.27a 和图 19.27b），有助于开始熟悉 `tmap` 语法。

### 19.8.1 静态和交互式可视化

`tmap` 的一个独特功能是拥有两种可视化模式：*静态*，称为 *plot mode*（绘图模式），和 *交互式*，称为 *view mode*（视图模式）。第一种默认激活或通过指令 `tmap_mode('plot')` 显式激活，第二种通过指令 `tmap_mode('view')` 激活。

![](img/f55a40b4f225930378277f4325652a27_477_0.png)

(a)

**图 19.27** (a/b) 罗马，tmap，社区和区的分级统计图。

两种模式之间的区别很大：对于 *plot mode*（静态），地图作为图像文件生成，通常在 RStudio 的 *Plots* 选项卡中显示，就像 ggplot 图形一样；对于 *view mode*（交互式），地图作为 *leaflet* 对象生成，因此是 HTML 文件。前面的两张分级统计图是在绘图模式下生成的。

我们读取除地名区域之外的新数据，并将它们转换为 WGS 84 坐标（CRS 4326）：

- 来自 *ArcheoSITARProject* 开放数据 (https://www.archeositarproject.it/en/piattaforma/open-data/) 的罗马考古遗址 GeoJSON 数据集。
- 来自 *Roma Capital* 开放数据的罗马历史别墅 Shape 文件。

```r
archeo <- read_sf('datasets/Rome/Archeo/Roma_SITAR.geojson') %>%
  st_transform(4326)
villas <- read_sf('datasets/Rome/Villas/Villestoriche_wgs84.shp') %>%
  st_transform(4326)
```

![](img/f55a40b4f225930378277f4325652a27_478_0.png)

(b)

**图 19.27** *（续）*

我们首先考虑如何*自定义边界框*（此处介绍的解决方案改编自 https://www.jla-data.net/eng/adjusting-bounding-box-of-a-tmap-map/）。步骤如下：

1. 获取用作数据的当前 *sf* 对象的边界框。
2. 从 *sf* 对象的几何体中提取边界框的 x 和 y 坐标。
3. 修改坐标 *xmin*、*xmax*、*ymin*、*ymax* 以定义新的边界框。
4. 使用 `bbox_new %>% st_as_sfc()` 将坐标 x 和 y 转换为 *sf* 对象的 *geometry*。
5. 保存新的边界框。

```r
# bounding box of sf object archeo

bbox_new <- st_bbox(archeo)

# Value range for coordinates x and y
xrange <- bbox_new$xmax - bbox_new$xmin
yrange <- bbox_new$ymax - bbox_new$ymin

# Define new xmin as xmin - left

bbox_new[1] <- bbox_new[1] - (0.5 * xrange)

# Define new ymin as ymin - bottom

bbox_new[2] <- bbox_new[2] - (0.5 * yrange)

# Define new xmax as xmax - right

bbox_new[3] <- bbox_new[3] + (0.5 * xrange)

# Define new ymax as ymax - top

bbox_new[4] <- bbox_new[4] + (0.5 * yrange)
# Save the new bounding box

bbox_new <- bbox_new %>% st_as_sfc()
```

这是一种经验方法，但效果很好，并且可以轻松自定义以获得所需的边界框。让我们看看 *plot* 模式和 *view* 模式的示例。我们使用 *sf* 对象 *villas* 作为新边界框的基础来指定大小（与代码中显示的前一种情况相同，只是 `bbox_new <- st_bbox(villas)` 不同），然后我们从数据中省略了海洋海岸上较远的社区，以便获得更紧凑的地图和可视化效果。图 19.28a 是 *plot* 模式下的静态地图，图 19.28b 是 *view* 模式下的 HTML 地图。

```r
# Select neighborhoods but omit those on the marine coast

roma %>% filter(TIPOLOGIA == 'Quartiere') %>%
  filter(quartiere != "Lido di Ostia Levante" &
         quartiere != "Lido di Ostia Ponente" &
         quartiere != "Lido di Castel Fusano") -> quart

# Uncomment one of the following two rows to have either
# the static or the interactive visualization
```

### 19.8.2 制图图层：罗马考古遗址

我们添加了从 *ArcheoSITARProject* 制图中读取的罗马*考古遗址*数据。在这种情况下，通过*视图模式*提供的 HTML 页面进行交互式可视化具有明显优势，例如缩放功能，允许放大并观察考古遗址和建筑的细节。考虑到 shape 文件提供的精细细节级别，此模式确实具有不可忽视的计算负载。该地图通过将考古图层叠加在罗马市中心历史街区的底图上生成。代码展示了两个步骤：首先，使用底图创建 *leaflet* 对象 *map_center*，然后将考古图层添加到其中。图 19.29a 是未设置瓦片网络地图的完整区域截图，而图 19.29b 是放大到斗兽场区域并使用默认 Leaflet 瓦片网络地图的第二个截图。

```
tmap_mode('view')

# Districts are selected

roma %>% filter(TIPOLOGIA == 'Rione') -> rioni

# New bounding box

bbox_new2 <- st_bbox(rioni)
xrange2 <- bbox_new2$xmax - bbox_new2$xmin
yrange2 <- bbox_new2$ymax - bbox_new2$ymin
bbox_new2[3] <- bbox_new2[3] + (-0.3 * xrange2)
bbox_new2[4] <- bbox_new2[4] + (-0.3 * yrange2)
bbox_new2 <- bbox_new2 %>% st_as_sfc()

# Map of the districts as base map

map_center <- tm_shape(rioni, bbox= bbox_new2) +
  tmap_options(max.categories=111) +
  tm_borders(col= "gray40", lwd=1.5)

# Map of archaeological sites overlaid to the base map

map_center +
  tm_shape(archeo) +
  tm_borders(col= "skyblue3", alpha=0.5) +
  tm_compass(position= c("left", "bottom"), size=2) +
  tm_scale_bar(position= c("left", "bottom"), width=0.15) +
  tm_layout(title= 'City center: archaeological sites',
            bg.color= "ghostwhite")
```

**图 19.29** (a) 罗马，tmap 视图模式，使用 ESRI 瓦片网络地图的市中心考古地图。(b) 罗马，tmap 视图模式，使用 OpenStreetMap 瓦片网络地图放大到斗兽场区域。

## 19.9 罗马住宿：使用简单要素和 tmap 进行几何相交

我们更改要在地图上可视化的图层数据类型，仍然来自 *Roma Capital Open Data*，我们收集了住宿设施（例如酒店、民宿和青年旅舍）的列表。这是一个 CSV 地理数据集，其中还包含每个住宿设施的*纬度*和*经度*两列。

我们从一个看似简单的可视化开始，但它隐藏了一个复杂性，这将引导我们使用 *sf* 包中最强大和最令人惊叹的功能之一，并讨论处理空间数据的一些重要新方面。

我们想要可视化一个*气泡图*，其中圆圈的面积与每个街区和行政区的住宿设施数量成正比。逻辑很直接：我们应该计算 CSV 数据集中为每个区域、街区或行政区定义的住宿设施数量，并创建相应的气泡图，就这么简单。对于传统的分类数据，这只需要通过常见的数据整理操作进行聚合，并使用属性 *size* 作为美学的普通 ggplot 散点图。但这里我们处理的是空间数据，而不是简单的类别，事情变得复杂得多，因为我们必须处理几何图形。因此，我们真正需要做的是找到所有代表地理点的住宿设施，这些点落在每个街区或行政区区域的边界内，然后我们可以计算它们。换句话说，我们需要*相交两个几何图形*，在这种情况下是地理点和多边形。这个任务的复杂程度与仅仅基于分类值聚合数据框行完全不同，难度高出几个数量级。事实上，*几何相交是管理空间数据工具中计算最密集和最复杂的功能之一*。幸运的是，*sf* 包再次通过提供函数 `st_intersection()` 展示了其卓越的质量。这是一个对空间数据和几何图形执行高度复杂任务的函数，根据数据特征和大小，可能需要一段时间（例如几分钟或更长时间）才能完成执行。数据必须仔细准备，几何图形中的缺失值应被忽略，坐标参考系统必须对齐。以下代码片段展示了如何获取住宿设施（点）和行政区（多边形）之间的几何相交，数据框 *roma* 与之前示例中通过读取罗马行政区数据集获得的相同。

```
# Read the geodataset of Rome's accommodations
accom <- read_sf('datasets/Rome/Accom/
                StruttureRicettiveRoma2023-02.csv')

accom$latitude %>% as.numeric() -> accom$latitude
accom$longitude %>% as.numeric() -> accom$longitude

# Omit missing values
filter(accom, !(is.na(longitude) |
                is.na(latitude))) -> accom

# Transformation into sf object
st_as_sf(accom, coords= c("longitude", "latitude"),
         crs=4326) -> accom

# Check if the two CRSs are aligned
st_crs(roma) == st_crs(accom) # TRUE

# Select just some columns for simplicity
accom %>% select(1:7) -> accom

# Geometry intersection (might take a while to complete)
intersection <- st_intersection(x= roma, y= accom)
```

通过这个结果（对象 *intersection*），我们可以通过按 *quartiere*（即街区或行政区）列聚合并计数来获得每个区域的住宿设施数量，结果如下表所示。如果结果看起来不起眼，那将是判断错误，因为它实际上是 *sf* 包的真正瑰宝。

```
# Aggregate for neighborhood/district and count the accommodations
int_result <- intersection %>%
  group_by(quartiere) %>% count()

# To show the results, we convert into table and from that
# into data frame, then we sort for number of accommodations
table(intersection$quartiere) -> table1
data.frame(table1) %>% arrange(desc(Freq))
```

| Quartiere | Num |
|---|---|
| Esquilino | 1026 |
| Prati | 895 |
| Monti | 890 |
| Aurelio | 880 |
| Castro Pretorio | 829 |
| Trionfale | 769 |
| Campo Marzio | 681 |
| Trastevere | 639 |
| ... | ... |

### 19.9.1 质心与活动几何

我们距离想要制作的气泡图又近了一步，但有一个我们之前未曾遇到过的重要细节需要考虑：在这种情况下，我们希望为每个区域设计*一个代表住宿设施数量的点*（实际上是一个气泡图圆圈，但它是基本散点图点的变体）。看似简单，但那个点是什么？它在空间数据中的坐标在哪里？我们应该为每个区域随机选择一个设施并制作一个气泡圆圈吗？这绝对不是一个明智的选择，那么我们如何为每个区域选择一个点呢？

这个棘手的细节让我们分析*质心*的重要概念，之前已经提到过，以及几何图形的一个重要扩展。

首先，我们分析通过几何相交聚合创建的 *sf* 对象 *int_result*，特别是查看其 *geometry* 变量/列。

```
Simple feature collection with 114 features and 3 fields
Geometry type: GEOMETRY
Dimension:     XY
Bounding box:  xmin: 12.24941 ymin: 41.69707
              xmax: 12.7894 ymax: 42.12098
Geodetic CRS:  WGS 84
# A tibble: 114 × 4
   IDquartiere quartiere n     geometry
   <chr>        <chr>     <int> <MULTIPOINT [°]>
 1 Q01          Flaminio  119   ((12.46649 41.93275), (12.46577 41.9317…
 2 Q02          Parioli   37    ((12.46874 41.93045), (12.46824 41.9311…
 3 Q03          Pinciano  73    ((12.48314 41.92752), (12.48203 41.9263…
 4 Q04          Salario   68    ((12.49965 41.91068), (12.49952 41.9106…
 5 Q05          Nomentano 183   ((12.50502 41.9116), (12.50509 41.91081…
 6 Q06          Tiburtino 198   ((12.51669 41.90625), (12.51975 41.8992…
```

## 19.9 罗马的住宿设施：使用简单要素和tmap的交叉几何

共有114行（要素），对应罗马地名区域的数量，其几何类型为 *MULTIPOINT*，对应于每个区域内所有住宿设施的坐标列表，这些设施以地理点表示。

作为初步尝试，我们可能会考虑将 *sf* 对象 *int_result* 作为tmap函数 *tm_shape()* 的数据，并将列 *n* 作为tmap气泡图函数 *tm_bubble()* 的值。

```r
tmap_mode("plot")

tm_shape(roma) +
  tm_polygons(col="ghostwhite", lwd=1.0)
  tm_shape(int_result) +
  tm_bubbles(size= 'n', col= "red") +
  tm_layout(frame= FALSE,
            legend.width=0.3,
            legend.position= c('right','bottom'),
            )
```

图19.30的结果初看可能还不错，我们在地图上看到了小气泡，但不幸的是，这完全错了。请仔细观察图片显示的内容。它并非我们所预期的，气泡散布在所有区域上，而不是每个区域有一个代表该区域住宿设施数量的气泡。在这张图中，散布在一个区域上的气泡对应于该区域的所有住宿设施，并按该区域住宿设施总数按比例调整大小。这不是气泡图应有的样子，这是一团糟。

问题出在哪里？问题很微妙，即 *sf* 对象 *int_result* 的几何并非我们所需，因为其中没有每个区域的单个代表点，而是每个区域有一个点列表，点的数量与该区域的住宿设施数量相同。我们需要 *第二个几何，其中每个区域只有一个代表点*。该点是 *质心*。我们应该采取的步骤如下：

1.  计算每个地形区域的质心。
2.  创建一个仅包含质心的第二个几何。
3.  重新配置 *sf* 对象 *int_result*，以便在地图可视化中使用第二个几何。

根据这些步骤，需要两个 *sf* 函数：*sf_centroid()* 用于计算几何的质心，以及 *sf_geometry()* 用于重新配置当前使用的几何，该几何被称为 *活动几何*。我们将包含质心的新列称为 *centroid*。

![](img/f55a40b4f225930378277f4325652a27_489_0.png)

图19.30 罗马，按地形区域划分的住宿设施，错误的气泡图。

```r
# 我们制作一个副本，因为原始对象在后续示例中仍需使用
int_result1= int_result

# 创建centroid列，包含每个区域的质心坐标
int_result1 %>%
  st_centroid() %>%
  st_geometry() -> int_result1$centroid
```

我们再次查看 *sf* 对象，现在是 *int_result1*。

```
Simple feature collection with 114 features and 3 fields
Active geometry column: geometry
Geometry type: GEOMETRY
Dimension: XY
Bounding box: xmin: 12.24941 ymin: 41.69707
xmax: 12.7894 ymax: 42.12098
Geodetic CRS: WGS 84
```

```
# A tibble: 114 × 5
   quarti...¹ n geometry centroid
   <chr>      <int> <MULTIPOINT [°]> <POINT [°]>
 1 Flaminio   119 ((12.46649 41.93275), (1... (12.46949 41.92139)
 2 Parioli    37 ((12.46874 41.93045), (1... (12.4853 41.92825)
 3 Pinciano   73 ((12.48314 41.92752), (1... (12.48585 41.91942)
 4 Salario    68 ((12.49965 41.91068), (1... (12.501 41.91323)
 5 Nomenta... 183 ((12.50502 41.9116), (12... (12.51926 41.9123)
```

发生了两件重要的事情。第一，现在我们有两个几何，分别对应列 *geometry* 和 *centroid*，第一个是 *MULTIPOINT* 类型，是点坐标的列表，第二个只是 *POINT*，包含每个区域单个点的坐标。存在多个几何并不常见，但并非异常，空间数据框出于多种合理原因可能拥有多个几何。

第二个重要的新发现是，在初始信息中，有一行新内容（第二行），写着：*Active geometry column: geometry*，这意味着 *一个sf对象可以有多个几何，但只有一个将是活动的，因此用于可视化或其他基于几何的操作*。

我们朝着解决问题和正确气泡图迈进了一步。现在我们知道如何为每个区域选择单个代表点，即其坐标写在 *sf* 对象的 *centroid* 几何中的点。

这是最后一步。我们知道只有一个几何可以是活动的，即列 *geometry*，而不是 *centroid*；我们需要更改它。为此，函数 *st_geometry()* 再次提供帮助，这很简单，我们只需指示它新的活动几何应该是列 *centroid*。以下代码片段显示 *centroid* 列被设置为活动几何，*sf* 对象中相应的元信息确认了更改，

```r
# 将centroid列设置为新的活动几何
st_geometry(int_result1) <- "centroid"

# 检查sf对象确认更改
int_result1
```

```
Simple feature collection with 114 features and 3 fields
Active geometry column: centroid
Geometry type: POINT
...
```

以列 *centroid* 作为活动几何，问题得到解决，我们可以像之前一样创建气泡图。我们将视图模式设置为放大结果地图，并添加动态弹出窗口小部件。

```r
# 将列重新定位到第一位置，以便将街区名称作为弹出窗口标题
relocate(roma, quartiere) -> roma
relocate(int_result, quartiere) -> int_result

tmap_mode("view")
tm_shape(roma) +
  tm_polygons(col ="ghostwhite", lwd = 1.0,
              popup.vars=c( "Neighborhood: "="quartiere",
                            "Perimeter: "="PERIMETRO", "Area: "="AREA",
                            "Neighborhood/Zone: "="TIPOLOGIA")) -> map_roma

map_roma +
  tm_shape(int_result1) +
  tm_bubbles(size = 'n', scale= 0.5, col = "red",
             popup.vars=c("Neighborhood: "="quartiere",
                          "No. accommodations: "="n")) +
  tm_layout(frame = FALSE,
            title= 'Accommodations',
            title.position = c('center', 'top'),
            ) -> tmap2
tmap2
```

最终，我们得到了一个正确的气泡图，它看起来既美观又信息丰富。图19.31a和图19.31b展示了正确结果的两个截图，气泡居中于每个区域的质心。弹出窗口有两种类型：一种与地形区域关联，显示有关街区/区域的信息（见图19.31a），另一种与气泡关联（见图19.31b），显示区域名称和住宿设施数量。

### 19.9.2 分位数与自定义图例

在本例中，我们回到分级统计图，并希望通过定义类别来创建一个。每个区域的住宿设施数量是一个连续变量，从中生成类别的标准方法是定义值范围，范围作为分类变量。这里我们选择将值分布划分为 *分位数*，更具体地说，我们定义 *十分位数*。因此，我们将有十个住宿设施数量范围，每个地形区域将落入这十个范围之一。分级统计图基于这十个范围创建。

让我们考虑以下步骤：

1.  再次使用原始 *sf* 对象 *int_result*，即具有单一几何的对象，质心在此示例中无用。

![](img/f55a40b4f225930378277f4325652a27_492_0.png)

(a)

**图19.31** (a) 罗马，tmap，完整地图，气泡居中于质心，弹出窗口与地形区域关联。(b) 罗马，tmap，放大细节，弹出窗口与气泡关联。

![](img/f55a4b4f225930378277f4325652a27_493_0.png)

(b)

**图19.31** *（续）*

2.  根据包含每个区域住宿设施数量的列 *n* 创建分布的十分位数。*tidyverse* 中包含的 `dplyr` 包的函数 `ntile()` 执行计算，它将数据划分为分位数，要得到十分位数，我们指定应为10个。与类似函数一样，分位数会自动计算，试图使每个分位数包含相似数量的项目。*int_result* 中的新列 *decile* 将包含每个区域对应的十分位数索引。

3.  连接两个 *sf* 对象，这是一个 *空间连接*，因此我们使用函数 `st_join()`，连接地形区域地图和 *int_result*，以获取有关区域的更多信息。

有了这些步骤，一切就绪可以进行可视化，但我们要增加一个复杂性，以练习图例和最终结果可能存在的微小细节。我们想要实现的是一个图例，为每个范围指定一个文本，引用范围的端点，例如“从1到4”、“从4到10”等。需要一些数据整理操作来获得这样的图例配置，因为我们需要创建另一个新列，其中包含与区域十分位数对应的文本标签。逻辑如下：

1.  按十分位数排序和分组区域，并为每组提取第一行和最后一行，这对应于该十分位数的最小值和最大值。
2.  使用 `sfheaders::sf_to_df(data, fill = TRUE)` 从 *sf* 对象转换为传统的R *data frame*，否则某些操作无法执行。
3.  省略缺失值并仅选择必要的列：十分位数索引以及最小值和最大值。
4.  创建图例的文本标签并保存数据框（*cat2*）。

有了这个包含十分位数索引和图例文本标签的小数据框，我们可以通过添加一个新列 *CAT*（包含文本标签）来修改数据框，然后通过另一个新列 *dec2*（定义为 *factor* 类型，即分类）设置因子 *levels* 对应于十分位数索引，因子 *labels* 作为图例标签。这有些技巧性，但这是一个有用的数据整理练习，用于调整图例的那个小细节。

```r
# 划分为十分位数并执行空间连接
int_result$decile <- ntile(int_result$n, 10)
st_join(roma, int_result, left= TRUE) -> roma_bb

# 与十分位数对应的值范围
roma_bb %>% arrange(desc(n)) %>% group_by(decile) %>%
  filter( rank(n, ties.method='first')<2 |
          rank(desc(n), ties.method='first')<2 ) %>%
  sfheaders::sf_to_df(fill= TRUE) %>% select(n,decile) %>%
  distinct(.) %>% filter(!is.na(decile)) %>%
  arrange(decile, n) -> categories
```

## 19.9 罗马的住宿设施：使用简单要素和tmap进行几何交叉

```r
len1 = length(categories$n)

# Create labels for the legend
for (i in seq(1, len1, by = 2)) {
  categories$CAT[i] = paste('from', categories$n[i],
                            'to', categories$n[i+1])
  categories$CAT[i+1] = paste('from', categories$n[i],
                              'to', categories$n[i+1])
}

# Create the data frame with decile indexes and textual labels
rows <- nrow(categories)
odd_rows <- seq_len(rows) %% 2
cat2 <- categories[odd_rows == 1, ] %>% as_tibble()

# Create new column CAT in the data frame with
# textual labels for the legend
roma_bb %>% mutate(CAT = case_when(
    decile == 1 ~ cat2$CAT[1],
    decile == 2 ~ cat2$CAT[2],
    decile == 3 ~ cat2$CAT[3],
    decile == 4 ~ cat2$CAT[4],
    decile == 5 ~ cat2$CAT[5],
    decile == 6 ~ cat2$CAT[6],
    decile == 7 ~ cat2$CAT[7],
    decile == 8 ~ cat2$CAT[8],
    decile == 9 ~ cat2$CAT[9],
    decile == 10 ~ cat2$CAT[10],
    is.na(decile) ~ 'none'
  )) -> roma_bb

# Factorize new column dec2 with levels from decile indexes
# and factor labels from column CAT
roma_bb %>% mutate(dec2 = factor(decile, levels = cat2$decile,
                                 labels = cat2$CAT, ordered = TRUE)) -> roma_bb2
```

现在可以进行可视化了。我们使用函数 `tm_basemap()` 添加来自 *Leaflet* 的瓦片网络地图，这里我们展示其中两个的结果，其他选项在以下代码片段中被注释掉。图19.32展示了结果。

```r
# Column relocation in first position to have
# the neighborhood's name as the popup title
relocate(roma_bb2, quartiere.x) -> roma_bb2

tmap_mode("view")
map_roma <- tm_shape(roma_bb2) +
#  tm_basemap("Stamen.TerrainBackground") +
#  tm_basemap("OpenTopoMap") +
#  tm_basemap("CartoDB.DarkMatterNoLabels") +
  tm_basemap("Stamen.TonerLite") +
  tm_polygons(col = "dec2", palette = '-cividis', alpha = 0.6,
              colorNA = NULL, title = 'Accommodations',
              popup.vars = c("Neighborhood: " = "quartiere.x",
                             "No.accomodations: " = "n",
                             "Decile: " = "decile", "Range: " = "dec2"))
map_roma
```

**图19.32** 罗马，tmap，分位数，以及自定义图例标签。

![](img/f55a40b4f225930378277f4325652a27_497_0.png)

图19.33 罗马，tmap，标准分位数划分，以及图例标签。

```r
temp = int_result

temp$decile <- ntile(temp$n, 10)
st_join(roma, temp,
        left = TRUE) -> roma_bb

map_roma <- tm_shape(roma_bb) +
  tm_polygons(col = "n", title = 'Accommodations',
              style = 'quantile', palette = 'viridis',
              n = 10)
map_roma
```

这种复杂程度显然并非真正必要。如果不需要如此特定的图例标签自定义，而是默认图例标签就足够了，那么有一个简单得多的替代方案，它通过函数 `tm_polygons()` 的属性样式自动生成，该函数接受十分位数的数量并自行完成所有工作。

图19.33展示了结果的截图。

### 19.9.3 使用点和弹出窗口的变体

我们以两个最终的简单示例结束本章，尽管它们可能激发利用tmap以及地理地图可视化诸多优秀特性的实践机会。

在第一个示例中，我们使用道路底图（*OpenTopoMap*），并通过叠加一个*透明图层*（属性 `alpha=0.0`）的地形区域来丰富它，并带有*动态弹出窗口*。这个简单的技巧使得瓦片网络地图无论如何都成为一个交互式道路地图，带有来自地形图层的上下文信息。代码和图19.34仅展示了区域的名称，但很容易扩展弹出窗口以包含更多信息。

```r
tmap_mode("view")

map_roma <- tm_shape(roma_bb2) +
  tm_polygons(fill = NULL, alpha = 0.0, lwd = 0.0,
              colorNA = NULL, title = 'Num. B&B',
              id = "quartiere",
              popup.vars = c("Quartiere/Zona" = "quartiere",
                             "Tipologia" = "TIPOLOGIA")) +
  tm_shape(roma_bb2) +
  tm_borders(col = 'blue', lwd = 1.5, alpha = 0.3) +
  tm_basemap('OpenTopoMap')
map_roma

tmap_Roma <- tmap_leaflet(map_roma, mode = "view",
                          show = TRUE) %>%
  setView(12.48, 41.89, zoom = 11)
```

最后一个示例通过使用函数 `tm_dots()` 添加一个*点图层*来扩展地图信息，该图层对应于罗马的住宿设施。结果再次简单但可能具有启发性，因为它展示了与动态弹出窗口关联的罗马民宿和酒店。弹出窗口是为区域和点专门配置的，信息来自关联的数据框。以下代码片段展示了民宿可视化的情况；酒店版本需要简单的调整（即，初始选择值为"Hotel"，函数 `tm_shape()` 中相应的数据框，以及标题更新）。

图19.35a展示了包含*民宿*的完整地图截图，而图19.36a和图19.36b展示了*酒店*的两个截图，完整地图和放大视图。

```r
# Only Bed and Breakfasts are selected
# Column relocation to first position makes the name
# of the bed and breakfast (BnB) as the popup title
filter(struct2, tipologia == "Bed and Breakfast") %>%
  relocate(denominazione) -> BnB

tmap_mode("view")
map_roma <- tm_shape(roma_bb2) +
  tm_fill(fill = NULL, colorNA = NULL, alpha = 0.0,
          interactive = FALSE,
          popup.vars = c("Neighborhood: " = "quartiere.x",
                         "No.accomodations: " = "n")) +
  tm_shape(BnB) +
  tm_dots(size = 0.02, alpha = 0.8, col = 'darkblue',
          popup.vars = c("ID: " = "id", "Type: " = "tipologia",
                         "address" = "via", "civic no." = "civico",
                         "category" = "categoria")) +
  tm_layout(frame = FALSE,
            title = 'Accommodations: Bed and Breakfasts',
            title.position = c('center', 'top'))
map_roma

tmap_Roma <- tmap_leaflet(map_roma, mode = "view",
                          show = TRUE) %>%
  setView(12.48, 41.89, zoom = 14)
tmap_Roma

saveWidget(tmap_Roma, file = "...")
```

![](img/f55a40b4f225930378277f4325652a27_499_0.png)

图19.34 罗马地区tmap，带有动态弹出窗口的道路地图。

![](img/f55a40b4f225930378277f4325652a27_500_0.png)

(a)

图19.35 (a) 罗马，tmap，民宿，完整地图。(b) 罗马，tmap，酒店，完整地图。(c) 罗马，tmap，酒店，放大视图。

![](img/f55a40b4f225930378277f4325652a27_501_0.png)

(b)

**图19.35** *（续）*

![](img/f55a40b4f225930378277f4325652a27_502_0.png)

(a)

**图19.36** (a) 罗马，tmap，酒店，完整地图。(b) 罗马，tmap，酒店，放大视图。

![](img/f55a40b4f225930378277f4325652a27_503_0.png)

(b)

**图19.36** *（续）*

## 20 使用Python绘制地理地图

### 数据集/地理数据集

纽约市开放数据 (https://opendata.cityofnewyork.us/)

- 修改后的邮政编码统计区 (MODZCTA) (https://data.cityofnewyork.us/Health/Modified-Zip-Code-Tabulation-Areas-MODZCTA-/pri4-ifjk)
- 纽约市犬类许可数据集 (https://data.cityofnewyork.us/Health/NYC-Dog-Licensing-Dataset/nu7n-tubp)
- 纽约市公园狗跑道 (https://data.cityofnewyork.us/Recreation/NYC-Parks-Dog-Runs/8nac-uner)
- 纽约市公园饮水喷泉 (https://data.cityofnewyork.us/Environment/NYC-Parks-Drinking-Fountains/622h-mkfu)
- 海平面上升地图（2050年代500年一遇洪泛区） (https://data.cityofnewyork.us/Environment/Sea-Level-Rise-Maps-2050s-500-year-Floodplain-/qwca-zqw3)
- 啮齿动物检查 (https://data.cityofnewyork.us/Health/Rodent-Inspection/p937-wjvj)
- 按邮政编码划分的人口统计数据 (https://data.cityofnewyork.us/City-Government/Demographic-Statistics-By-Zip-Code/kku6-nxdu)
- 地铁站 (https://data.cityofnewyork.us/Transportation/Subway-Stations/arq3-7z49)

版权：公共领域 (https://www.nyc.gov/home/terms-of-use.page)

### 20.1 纽约市：Plotly

为了练习使用Python绘制地理地图，我们转到纽约市，这是另一个像威尼斯和罗马一样的标志性城市，其纽约市开放数据代表了可用开放数据中最丰富的来源之一。

作为底图的来源，我们选择按邮政编码划分的区域领土划分；这是一个GeoJSON格式的地理数据集，我们将使用的图形库是

*R和Python中的数据可视化，第一版。Marco Cremonini。*
*© 2025 John Wiley & Sons, Inc. 由John Wiley & Sons, Inc.于2025年出版。*
*配套网站：www.wiley.com/go/Cremonini/DataVisualization1e*

使用的工具是 *Plotly*。以下代码片段展示了通常需要导入的 Python 库列表以及用于访问数据集内容的通用 *加载* 操作。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from PIL import Image
import plotly.express as px
import plotly.graph_objects as go
import json

nycgeo = json.load(open('datasets/NYC_opendata/Nyc-zip-code-tabulation-areas-polygons.geojson'))
```

访问 GeoJSON 数据集得到的数据类型是 *字典* 类型（简称 dict），这是 Plotly 可视化所需的正确数据类型。我们可以通过命令 `nycgeo.keys()` 来观察其结构。它有两个键：*type* 和 *features*；我们可以查看 *features* 的第一个元素。

```python
nycgeo['features'][0]
{'type': 'Feature',
 'id': 0,
 'properties': {'OBJECTID': 1,
  'postalCode': '11372',
  'PO_NAME': 'Jackson Heights',
  'STATE': 'NY',
  'borough': 'Queens',
  'ST_FIPS': '36',
  'CTY_FIPS': '081',
  'BLDGpostalCode': 0,
  'Shape_Leng': 20624.6923165,
  'Shape_Area': 20163283.8744,
  '@id': 'http://nyc.pediacities.com/Resource/PostalCode/11372'},
 'geometry': {'type': 'Polygon',
  'coordinates': [[[-73.86942457284175, 40.74915687096787],
   [-73.89507143240856, 40.74646547081214],
   [-73.89618737867819, 40.74850942518086],
   ...
   [-73.87207046513889, 40.75386200705204],
   [-73.86942457284175, 40.74915687096787]]]}}
```

我们观察到的内容代表了 GeoJSON 数据集的标准数据结构，其模式如下：

```
features:
    |___ id:
    |___ properties:
            |___ <attributes list as key:value>
            |___ geometry:
                    |___ coordinates:
```

现在，我们需要第一层的数据来叠加到底图上。我们选择纽约市的 *Dogs Licensing* 数据集；它是一个标准的 CSV 数据集。

```python
dogs = pd.read_csv('datasets/NYC_opendata/NYC_Dog_Licensing_Dataset.csv')
```

| | Animal Name | Animal Gender | Animal BirthYear | Breed Name | ZipCode | LicenseIssue Date |
|---|---|---|---|---|---|---|
| 0 | Paige | F | 2014 | American pit bull | 10035.0 | 09/12/2014 |
| 1 | Yogi | M | 2010 | Boxer | 10465.0 | 09/12/2014 |
| 2 | Ali | M | 2014 | Basenji | 10013.0 | 09/12/2014 |
| 3 | Queen | F | 2013 | Akita crossbreed | 10013.0 | 09/12/2014 |
| 4 | Lola | F | 2009 | Maltese | 10028.0 | 09/12/2014 |
| ... | ... | ... | ... | ... | ... | ... |

我们将使用 *ZipCode* 列中的邮政编码值，将它们与从 GeoJSON 数据集读取的对象 *nycgeo* 中包含的区域的相应邮政编码关联起来，这些邮政编码存储在嵌套于 *features* 元素中的 *properties.postalCode* 元素中。在此之前，我们需要对数据框 *dogs* 进行一些常见的数据整理操作，例如省略 *ZipCode* 列中的缺失值并转换数据类型。接下来，我们按邮政编码进行分组和聚合，并统计每个邮政编码的狗的数量。

```python
dogs = dogs[~dogs.ZipCode.isna()]
dogs.ZipCode = dogs.ZipCode.astype('int64')
```

```python
dogs_zipcount = dogs.groupby(['ZipCode']).size().reset_index(name='counts').sort_values(by='counts', ascending=False)
dogs_zipcount
```

| | ZipCode | counts |
|---|---|---|
| 135 | 10025 | 11439 |
| 133 | 10023 | 9164 |
| 371 | 11215 | 8829 |
| 134 | 10024 | 8826 |
| 357 | 11201 | 8757 |
| ... | ... | ... |

| ZipCode | counts |
|---|---|
| 400 | 11274 | 1 |
| 395 | 11242 | 1 |
| 1 | 121 | 1 |
| 352 | 11108 | 1 |
| 783 | 99508 | 1 |

### 20.1.1 等值区域图：plotly.express

如第 3 部分所述，Plotly 有两个不同的图形模块：*plotly.express*（较新的）和 *plotly.graphic.object*（简称 *plotly go*）。它们具有相似的功能；我们将发现在某些与地图相关的情况下（即带有叠加图层的地图），*plotly go* 更为方便。我们首先使用 *plotly.express* 来展示一个 *等值区域图* 的示例。

在标准配置中，函数 `px.choropleth()` 默认使用 GeoJSON 的 `id` 元素将地理数据与 *pandas* 数据框的数据关联起来。你可以将其视为一种以 `id` 作为连接键的连接操作，这意味着 `id` 元素必须具有用于连接操作的正确键。我们的 GeoJSON 数据集和 pandas 数据框并非如此，因为我们希望基于邮政编码进行连接，而邮政编码并不包含在 GeoJSON 的 `id` 元素中，而是包含在嵌套于 `properties` 元素中的 `postalCode` 元素中。我们需要通过属性 `featureidkey` 明确指定这一点，指定从键 `features` 开始的路径，即 `properties.postalCode`。这是 GeoJSON 中用于连接的键，现在我们需要在 pandas 数据框 `dogs` 中识别出对应的连接键列。我们使用属性 `locations` 来指定 `ZipCode` 列。我们已经定义了如何将 GeoJSON 区域与数据框信息关联起来，最后一步是声明数据框的哪一列包含用于等值区域图颜色比例尺的值，在我们的例子中是包含每个邮政编码的有证狗数量的 `counts` 列。

正如我们在前一章介绍等值区域图时所讨论的，它们通常很容易创建。你应该注意准备数据，拥有一个与数据粒度一致的底图，为函数的属性编写值，配置样式选项，然后就完成了。所有图形库都是如此。图 20.1 展示了结果。

```python
plt.figure(figsize=(80,80))

fig = px.choropleth(dogs_zipcount, geojson=nycgeo,
                    locations='ZipCode', color='counts',
                    featureidkey="properties.postalCode",
                    color_continuous_scale="Viridis",
                    labels={'counts':'Dogs Number'}
                    )
fig.update_geos(fitbounds="locations", visible=False)
fig.update_layout(margin={"r":0,"t":0,"l":0,"b":0},
                  width=700, height=500)
fig.show()
```

图 20.1 纽约市，plotly.express，有证狗的等值区域图。

#### 20.1.1.1 动态工具提示

我们修改前一个示例中的数据聚合，以包含狗的品种（*BreedName* 列）作为信息，然后进行计数，这次是统计每个邮政编码中每个品种的狗的数量。最后，我们为每个邮政编码提取出狗数量最多的品种。

```python
a1 = dogs.groupby(['ZipCode', 'BreedName']).size().reset_index(name='counts').sort_values(by='counts', ascending=False)

dogs_maxbreed = a1.groupby('ZipCode').head(1)
dogs_maxbreed
```

486 | 20 使用 Python 绘制地理地图

图 20.2 纽约市，plotly.express，每个邮政编码最受欢迎的狗品种。

| ZipCode | BreedName | counts |
|---|---|---|
| 4620 | 10025 | Unknown | 1312 |
| 4335 | 10024 | Unknown | 946 |
| 17730 | 11215 | Unknown | 931 |
| 4061 | 10023 | Unknown | 876 |
| 10195 | 10312 | Unknown | 842 |
| ... | ... | ... |

有了这些数据，我们可以引入 *动态工具提示* 功能。这是通过配置 `hover_data` 属性（分配 *其值将显示在工具提示中的数据框列的列表*）和 `label` 属性（用于在工具提示中书写的 *文本标签*）来实现的。图 20.2 展示了该地图。

```python
plt.figure(figsize=(80,80))

fig = px.choropleth(dogs_maxbreed, geojson=nycgeo,
                    locations='ZipCode', color='counts',
                    featureidkey="properties.postalCode",
                    color_continuous_scale="Viridis",
                    hover_data=["ZipCode", "BreedName", "counts"],
                    labels={'BreedName':'Breed','counts':'Number of dogs'}
                    )
fig.update_geos(fitbounds="locations", visible=False)
fig.update_layout(margin={"r":0,"t":0,"l":0,"b":0},
                  width=1000, height=1000)
fig.show()
```

通过之前的数据聚合，经常作为每个邮政编码最受欢迎品种出现的实际上是未知品种，这可能不是特别有意义的信息。为了改进结果，我们可以省略品种未知的狗。我们稍微修改一下之前的代码。

```python
dog_breeds = dogs[dogs.BreedName != "Unknown"]

a1 = dog_breeds.groupby(['ZipCode','BreedName']).size().reset_index(name='counts').sort_values(by='counts', ascending=False)

dogs_maxbreed = a1.groupby('ZipCode').head(1)
dogs_maxbreed
```

| ZipCode | BreedName | counts |
|---|---|---|
| 10106 | 10312 | Shih tzu | 591 |
| 5434 | 10029 | Yorkshire terrier | 577 |
| 10318 | 10314 | Shih tzu | 576 |
| 4477 | 10025 | Labrador retriever | 560 |
| 4201 | 10024 | Labrador retriever | 459 |
| ... | ... | ... |

#### 20.1.1.2 Mapbox

使用函数 `choropleth_mapbox()` 可以提高使用 `plotly.express` 生成的等值区域图的美学质量。通过该函数，我们可以添加瓦片网络地图（属性 `mapbox_style`）、缩放级别（属性 `zoom`）、地图中心坐标（属性 `center`）以及其他选项，如透明度（属性 `opacity`）和地图尺寸（属性 `width` 和 `height`）。图 20.3 展示了省略品种未知的狗并设置了一些样式选项后的结果；瓦片网络地图来自 OpenStreetMap。

```python
fig = px.choropleth_mapbox(dogs_maxbreed, geojson=nycgeo,
                           locations='ZipCode', color='counts',
```

### 20.1.2 等值区域图：plotly.graph_objects (plotly go)

现在我们转向第二个 Plotly 模块：*plotly.graph_objects*（或 *plotly go*）。其逻辑与 *plotly.express* 相同，我们只需考虑语法上的一些差异。用于生成图表的主要 *plotly go* 函数是 `go.Figure()`，而专门用于等值区域图的函数是 `go.Choroplethmapbox()`，同样具有 `featureidkey` 和 `location` 属性，用于指定 GeoJSON 中用作连接键的字典元素以及相应的数据框列；属性 `z` 用于指定颜色比例尺的数据框变量，其他属性具有直观的含义。

我们继续之前的示例，并使用 `hovertext` 属性添加更详细的动态工具提示配置，该属性支持非常详细的工具提示设置。为了提高代码的可读性，方便的做法是定义一个变量（如下代码片段中的 `tooltip`），并为其分配布局的具体内容，该内容可以由 *文本*、*列* 和 *HTML 元素*（例如 `<br>` 和 `<b>`）组合而成。

```
tooltip= '<b>Zip Code: </b>'
    + dogs_maxbreed['ZipCode'].astype('str') + '<br>'
    + '<b>Breed: </b>' + dogs_maxbreed['BreedName']
    + '<br>' + '<b>Dogs Number: </b>'
    + dogs_maxbreed['counts'].astype('str')
```

```
fig= go.Figure(go.Choroplethmapbox(geojson= nycgeo,
                        locations= dogs_maxbreed.ZipCode,
                        z= dogs_maxbreed['counts'],
                        featureidkey= "properties.postalCode",
                        colorscale= "Cividis",
                        zmin=0, zmax=600,
                        marker_opacity=0.6, marker_line_width=1,
                        hovertext= tooltip)
                        )
```

```
fig.update_layout(mapbox_style= "open-street-map",
            mapbox_zoom=9,
            mapbox_center= {"lat": 40.7831, "lon": -73.9712})
```

```
fig.update_layout(margin= {"r":0,"t":0,"l":0,"b":0},
            width=600, height=600)
```

```
fig.show()
```

生成的地图与之前的图 20.3 类似，然而，这种方式可以仔细自定义工具提示内容；我们建议感兴趣的读者查阅 Plotly 文档以了解众多可能性（https://plotly.com/r/hover-text-and-formatting/）。

### 20.1.3 GeoJSON 多边形、多重多边形与缺失的 id 元素

我们希望在之前的地图上叠加第二层，为此我们需要来自 *NYC Open Data* 的第二个地理数据集，并选择 *Dog Runs Areas*（狗狗活动区）数据集。

```
dogRuns = json.load(open("datasets/NTC_opendata/
                                NYC Parks Dog Runs.geojson"))
```

让我们看看这个 GeoJSON 的结构，和之前一样，我们关注的是 *关键特征*。

```
dogRuns['features'][0]
{'type': 'Feature',
 'properties': {'zipcode': '10038',
  'name': 'Fishbridge Garden Dog Run',
  'system': 'M291-DOGAREA0043',
  ...
  'seating': None,
  'councildis': '1',
  'borough': 'M'},
 'geometry': {'type': 'MultiPolygon',
  'coordinates': [[[[[-74.0016459156729, 40.70932680472401],
    [-74.00098833771662, 40.70879507039175],
    [-74.00099960334362, 40.70878952584789],
    ...
    [-74.00167338737218, 40.709306008827475],
    [-74.0016459156729, 40.70932680472401]]]]}}
```

它的结构与之前的不同。首先，几何类型现在是 *MultiPolygon*（多重多边形）而不是 *Polygon*（多边形）。简而言之，区别在于：
- *Polygon* 是由一个外部边界和可能的一些内部边界定义的平面表面（基本上，形状可以有孔洞）。
- *MultiPolygon* 由多个多边形定义。

其次，*缺少元素 id*，这种情况并不罕见，但尽管如此，它并不完全符合 GeoJSON 的标准模式。

缺失的 *id* 元素可能是个问题，也可能不是，这取决于 GeoJSON 的用途。例如，在之前的示例中，这不会是个问题，因为对于等值区域图，我们通过使用 `featureidkey` 属性指定了一个不同于默认 *id* 的键元素。但在这种情况下，用法不同，我们不使用此层来生成等值区域图，而是希望将其叠加在等值区域图之上以可视化狗狗活动区，为此 Plotly 要求元素 `id`，因此如果缺失，这就是一个需要解决的问题。

解决方案是将其添加到 GeoJSON 文件中，*为每个关键特征元素添加一个具有唯一值的元素 id*。因此，一个可能的解决方案（参考来自 Plotly 社区的评论 https://community.plotly.com/t/possible-bug-plotting-multipolygons-in-scattermapbox/33479/5）是执行两个操作：
1. 遍历 `features` 键的每个元素并创建元素 `id`（即 `df["features"][i]["id"]`），例如使用 *for 循环*。
2. 为每个元素 `id` 分配一个唯一的 `string` 类型值，这可以只是 *for 循环* 迭代器转换为 `string` 类型的值（即 `str(i)`）。

```
for i in range(len(dogRuns["features"])):
    dogRuns["features"][i]["id"] = str(i)
```

通过检查 `dogRuns['features'][0]`，我们将看到新的键值对 `'id':'0'`，同样适用于 `features` 键的所有其他元素。现在 GeoJSON 已准备好作为附加层进行叠加。

## 20.2 叠加图层

让我们首先简单地使用 `plotly.express` 将 *狗狗活动区* 作为单个图层添加到底图上。与之前示例的主要区别在于 `locations` 属性的配置，之前该属性被分配了邮政编码的数据框列，以生成等值区域图。通常，此属性应包含用作键以与相应 GeoJSON 元素创建关联的值列表，默认情况下这些元素是 `id` 元素，或者可以通过 `featureidkey` 属性指定。

然而，我们考虑的情况不同，现在我们没有一个数据框和一个 GeoJSON 进行逻辑连接，而只有一个单独的 GeoJSON，即狗狗活动区的 GeoJSON，将其作为图层放置在另一个图层（即底图）之上。因此，`locations` 属性应被分配一个对 GeoJSON 内部值的引用，这应该是所有 `id` 元素的列表。

如果逻辑清楚了，唯一的复杂之处在于 GeoJSON 具有 *字典* 数据组织结构，因此我们不能像数据框列那样简单地指定元素的名称（即 `id`），而必须显式地读取它们，例如通过 *迭代*。这就是为什么在下面的代码中有一个 *for 循环*，以紧凑形式（`[f["id"] for f in dogRuns["features"]]`）编写，作为 `locations` 属性的值，它读取嵌套在主元素 `features` 中的所有 `id` 元素。

这可能看起来有点复杂，但这是处理 *字典* 结构的代价，然而，一旦逻辑清楚，剩下的就是技术细节了。

```
fig= px.choropleth_mapbox(dogRuns, geojson= dogRuns,
    locations= [f["id"] for f in dogRuns["features"]],
    mapbox_style='open-street-map',
    zoom=14, center= {"lat": 40.7831, "lon": -73.9712},
    opacity=1.0, height=600
    )

fig.update_layout(margin= {"r":0,"t":0,"l":0,"b":0},
    width=600, height=600,
    hoverlabel= dict(
        bgcolor="white", font_size=16,
        font_family= "Rockwell")
    )
```

使用 *plotly go* 也可以完成同样的操作，唯一的区别是语法上的调整。图 20.4 显示了将 *狗狗活动区* 叠加到底图上的地图。

```
figure= go.Figure(
    data= [go.Choroplethmapbox(
        geojson= dogRuns,
        locations= [f["id"] for f in dogRuns["features"]],

# 在这种情况下，z 属性设置颜色比例尺中的级别数
        z= [1]*len(dogRuns["features"]),

# 这设置了边框的颜色
        marker= dict(opacity=.8,
            line= dict(color="blue", width=2)),

# 这用一种颜色填充区域
        colorscale= [[0, "red"], [1, "red"]],

# 颜色比例尺不显示
        showscale= False
    )],
    layout= go.Layout(
        margin= dict(b=0, t=0, r=0, l=0),
        width=600, height=600,
        mapbox= dict(
            style= "carto-positron",
            zoom=14,
            center_lat= 40.7831,
            center_lon= -73.9712,
        )
    )
)
```

### 20.3 Geopandas：基础地图、数据框与叠加图层

在前面的示例中，我们省略了一些本应属于最基本操作的案例展示，例如添加由点组成的图层，因为考虑到其结果的简洁性，实现过程可能会显得莫名其妙地困难。这主要是由于Plotly对不同几何对象的转换和组合支持不佳，例如从基于多边形的格式转换为具有独立经度和纬度属性的格式，或者在基于地理坐标执行空间连接时的不便。这些都是我们之前看到R语言包*sf*能够出色支持的功能。

包*geopandas*代表了目前使用Python获得类似功能的最佳解决方案，尽管仍存在一些限制，并非所有功能都已覆盖。历史上，它曾因需要众多依赖项而出现一些安装问题，这些依赖项可能导致冲突或版本不匹配。因此，除了建议严格遵循包文档（https://geopandas.org/en/stable/index.html）提供的安装说明外，使用*pip*或*conda*创建一个Python虚拟环境并首先安装*geopandas*可能更安全，这样可以在一个全新的环境中安装所有依赖项，然后再安装其他包。

克服了这些潜在问题后，geopandas的出色功能变得几乎不可或缺，并扮演着包*sf*在R环境中的关键角色。geopandas引入的关键概念是*GeoDataFrame*，即一个扩展了通过变量/列*geometry*支持地理数据的pandas数据框格式。因此，当读取GeoJSON时，原本是一个*字典*，使用geopandas后变成了一个*数据框*，拥有使用数据框而非字典的所有优势和简便性。主要函数是*gpd.read_file()*，其中*gpd*是geopandas的标准别名。例如，我们使用与前面章节相同的纽约市开放数据地理数据库。

```python
import geopandas as gpd

nyc_gpd = gpd.read_file('datasets/NYC_opendata/nyc-zip-code-tabulation-areas-polygons.geojson')
```

| postalCode | PO_NAME | STATE | borough | geometry |
|---|---|---|---|---|
| 11372 | Jackson Heights | NY | Queens | Polygon((-73.86942 40.74916, -73.89507 40.746... |
| 11004 | Glen Oaks | NY | Queens | Polygon((-73.71068 40.75004, -73.70869 40.748... |
| 11040 | New Hyde Park | NY | Queens | Polygon((-73.70098 40.73890, -73.70309 40.744... |
| 11426 | Bellerose | NY | Queens | Polygon((-73.72270 40.75373, -73.72251 40.753... |
| 11365 | Fresh Meadows | NY | Queens | Polygon((-73.81089 40.72717, -73.81116 40.728... |

我们同样使用geopandas读取*dog runs*的GeoJSON数据集，并重现之前看到的地图。

```python
dogruns_gpd = gpd.read_file('datasets/NYC_opendata/NYC Parks Dog Runs.geojson')
```

同样，我们需要添加缺失的`id`属性，现在这个操作变得容易多了，因为它是一个传统的数据框列，我们只需简单地分配顺序编号作为值。

```python
dogruns_gpd = dogruns_gpd.assign(id=range(len(dogruns_gpd)))
```

#### 20.3.1 扩展的动态工具提示

使用geopandas的另一个显著优势是，我们可以将*GeoDataFrame的所有列*用于动态工具提示和弹出窗口，这是以前使用字典和数据框作为不同数据结构时所不具备的可能性。

要生成*分级统计图*，属性`geojson`应设置为GeoDataFrame的`geometry`列，而属性`locations`应设置为区域标识符列（在示例中分别为`dogruns_gpd.geometry`和`dogruns_gpd.id`）。现在可以通过指定`borough`和`precinct`来扩展工具提示。我们使用`plotly.express`创建分级统计图。图20.6显示了通过放大工具提示得到的结果地图，瓦片网络地图来自OpenStreetMap。

```python
fig = px.choropleth_mapbox(dogruns_gpd,
                        geojson=dogruns_gpd.geometry,
                        locations=dogruns_gpd.id,
                        mapbox_style='open-street-map',
                        hover_name='name',
                        hover_data={'id':False, "zipcode":True,
                                    "borough":True, "precinct":True},
                        labels={'zipcode':'<i>Zip Code</i>',
                                'borough':'<i>Borough</i>',
                                'precinct':'<i>Precinct</i>'},
                        center={"lat": 40.7831, "lon": -73.9712},
                        zoom=14, opacity=1.0,
                        width=600, height=600
                        )

fig.update_layout(margin={"r":0,"t":0,"l":0,"b":0},
                  hoverlabel=dict(
                      bgcolor="white",
                      font_size=16,
                      font_family="Rockwell"))
```

使用*plotly go*时，有两个细节需要特别注意。第一，函数`go.Choroplethmapbox`仍然需要`geojson`属性是一个字典，而不是数据框，因此像我们为plotly.express所做的那样，用*dogruns_gpd.geometry*赋值会产生错误。数据框列应使用`eval(dogruns_gpd.geometry.to_json())`进行转换，这会将其返回为字典类型。第二个需要注意的重要细节是，属性`locations`默认引用GeoJSON的`id`元素，但当该元素不存在时，一个可行的替代方案是引用GeoDataFrame的*隐式索引*（此解决方法的参考链接为 https://gis.stackexchange.com/questions/424860/problem-plotting-geometries-in-choropleth-map-using-plotly/436649#436649）。

通过这两个调整，我们可以使用GeoDataFrame生成分级统计图，并如前所述配置工具提示。图20.7显示了结果，同样是放大工具提示，并使用了Carto Positron瓦片网络地图。

```python
tooltip = '<b>Name: </b>' + dogruns_gpd['name'].astype('str') + '<br>' + '<br>' + '<b>Zip Code: </b>' + dogruns_gpd['zipcode'] + '<br>' + '<b>Department: </b>' + dogruns_gpd['department'].astype('str')

figure = go.Figure(
    data=[go.Choroplethmapbox(
        geojson=eval(dogruns_gpd.geometry.to_json()),
        locations=dogruns_gpd.index,
        z=[1]*len(dogruns_gpd),
        marker=dict(opacity=.8,
                     line=dict(color="blue", width=2)),
        hovertext=tooltip,
        colorscale=[[0, "red"], [1, "red"]],
        showscale=False
    )],
    layout=go.Layout(
        margin=dict(b=0, t=0, r=0, l=0),
        width=600, height=600,
        mapbox=dict(
            style="carto-positron",
            zoom=14,
            center_lat=40.7831,
            center_lon=-73.9712,
    )))
```

### 20.3.2 叠加图层：犬种、犬只活动区与公园饮水点

我们通过叠加更多图形图层来扩展之前的示例，这次不使用 geopandas。首先，我们只叠加两个图层，然后添加第三个。我们使用 plotly go，正如之前所见，它更便于配置多个图层。

我们从用于等值区域图的犬种数据和犬只活动区开始。

与之前的示例不同，我们使用 geopandas，因此数据集中的数据是 GeoDataFrame 类型，这使我们能够像处理传统 pandas 数据框一样连接数据。这样，我们可以准备数据，以获得一个包含地图所需所有列和多边形几何信息的单一 GeoDataFrame。如前所述，由于 `go.Choroplethmapbox` 函数默认使用 `id` 元素，而我们的 GeoJSON 中没有该元素，我们可以简单地将一个具有唯一值的数据框列转换为索引，并将其用于 `location` 属性（即在我们的示例中，`OBJECTID` 列被转换为索引）。

关于连接操作，数据框 `dogs_maxbreed` 的 `ZipCode` 列和 GeoDataFrame `nyc_gpd` 的 `postalCode` 列是连接键，但需要注意数据类型应保持一致，因为一个是数值型，另一个是字符串型。

```python
nyc_gpd['postalCode']= nyc_gpd['postalCode'].astype('int64')

nycdogs_gpd= nyc_gpd.merge(dogs_maxbreed, left_on='postalCode',
                           right_on='ZipCode').reset_index(inplace=True)

nycdogs_gpd= nycdogs_gpd.set_index('OBJECTID')
```

单一的 GeoDataFrame 已准备就绪，我们可以生成包含两个图层的地图。首先，我们通过显式配置布局（包含文本、列名和 HTML 元素）来定义将要生成的两个不同的工具提示。`hovertext` 和 `hoverinfo` 属性的组合产生了工具提示。或者，也可以使用 `hovertemplate` 属性（更多信息请参阅 https://plotly.com/python/hover-text-and-formatting/）。

```python
# 第一个工具提示

tooltip1 = '<b>Neighborhood: </b>' + nycdogs_gpd['PO_NAME'] +
'<br>' + '<b>Borough: </b>' + nycdogs_gpd['borough'] +
'<br>' + '<b>Zip Code: </b>' + nycdogs_gpd['ZipCode'].astype('str') +
'<br>' + '<b>Breed: </b>' + nycdogs_gpd['BreedName'] +
'<br>' + '<b>Dogs number: </b>' + nycdogs_gpd['counts'].astype('str')

# 第二个工具提示

tooltip2 = '<b>Name: </b>' + dogruns_gpd['name'] + '<br>' +
'<br>' + '<b>Zip Code: </b>' + dogruns_gpd['zipcode'].astype('str') +
'<br>' + '<b>Department: </b>' + dogruns_gpd['department']
```

**图 20.8** 纽约市，plotly go 和 geopandas，犬种和犬只活动区具有不同的工具提示；a) 完整地图；b) 放大视图。

要创建地图，我们按照之前所见的步骤进行。首先，使用 `go.Figure()` 函数创建图形并赋值给对象 `fig`。然后，使用 `add_trace()` 函数添加第一个包含等值区域图的图层，接着添加第二个包含犬只活动区的图层，最后配置一些样式选项。图 20.8a 和图 20.8b 展示了完整地图的两个截图，其中第一个工具提示显示犬种信息，以及通过放大特定区域显示第二个工具提示（犬只活动区）的详细信息。

```python
fig= go.Figure()

fig.add_trace(
    go.Choroplethmapbox(
        geojson= eval(nycdogs_gpd.geometry.to_json()),
        locations= nycdogs_gpd.index,
        z= nycdogs_gpd['counts'],
        colorscale= "bluered", zmin=0, zmax=600,
        marker_opacity=0.8, marker_line_width=1,
        hovertext= tooltip1,
        hoverinfo= 'text'
))

fig.add_trace(
    go.Choroplethmapbox(
        geojson= eval(dogruns_gpd.geometry.to_json()),
        locations= dogruns_gpd.index,
        z= [1]*len(dogruns_gpd),
        marker= dict(opacity=.8,
        line= dict(color="blue", width=2)),
        hovertext= tooltip2,
        hoverinfo= 'text',
        colorscale= [[0, "red"], [1, "red"]],
        showscale= False
))

fig.update_layout(mapbox_style="open-street-map", mapbox_zoom=9,
                  mapbox_center= {"lat": 40.7831,
                                  "lon": -73.9712},
                  margin= {"r":0,"t":0,"l":0,"b":0},
                  autosize= False, width=600, height=600)
```

我们通过向之前的地图添加第三个图层，来结束对 Plotly 和 geopandas 地理地图的概述。数据来自 *公园可饮用饮水点* 地理数据集，与之前不同的是，它的几何类型是 *点*，而不是多边形。区别在于，配置该图层时，我们现在应该使用 *plotly go* 函数 `go.Scattermapbox()` 而不是 `go.Choroplethmapbox()`。需要注意的细节是，对于点数据，*GeoDataFrame 中需要有独立的经度和纬度列，而不是 geometry 列*。由于 geopandas 读取时 GeoDataFrame 有 *geometry* 列，因此需要进行转换。我们一步一步来。

```python
fountains_gpd= gpd.read_file('datasets/NYC_opendata/
                              NYC Parks Drinking Fountains.geojson')
```

我们已经读取了 GeoJSON 并获得了包含 *geometry* 列的 GeoDataFrame。现在，我们需要从 *geometry* 中提取 *经度* 和 *纬度* 坐标，并创建两个新列（即 *lon* 和 *lat*）来存储相应的值。这很容易，因为我们只需要对 *geometry* 列应用 *x* 和 *y* 方法来提取两个分量，如下所示。

```python
fountains_gpd['lon']= fountains_gpd.geometry.x
fountains_gpd['lat']= fountains_gpd.geometry.y
```

| fountain_ty | signname | borough | descr | geometry | lon | lat |
|---|---|---|---|---|---|---|
| 0 F High Low | Seth Low Playground/ Bealin Square | B | F High Low, Out in Open | Point (-73.98659 40.60753) | -73.9865 | 40.6075 |
| 1 C | Robert Moses Playground | M | C, In Playground | Point (-73.96863 40.74809) | -73.9686 | 40.7480 |
| 2 D | Chelsea Park | M | D, Under Tree, Near Ballfield | Point (-74.00036 40.75004) | -74.0003 | 40.7500 |
| 3 D | John V. Lindsay East River Park | M | D, Just Outside Playground, Near Ballfield | Point (-73.97290 40.72386) | -73.9729 | 40.7238 |

有了经度和纬度两列，我们可以为可饮用饮水点配置第三个工具提示（*tooltip3*），并添加由点组成的新图层。图 20.9a、图 20.9b、图 20.9c 和图 20.9d 展示了最终结果的截图，包括完整地图、可饮用饮水点工具提示的详细信息、犬只活动区工具提示的详细信息，以及邮政编码内最受欢迎犬种工具提示的详细信息。

```python
tooltip3= '<b>Sign Name: </b>' + fountains_gpd['signname'] + \
'<br>' + '<br>' + '<b>Position: </b>' + fountains_gpd['position']

fig= go.Figure()

fig.add_trace(
    go.Choroplethmapbox(
        geojson= eval(nycdogs_gpd.geometry.to_json()),
        locations= nycdogs_gpd.index,
        z= nycdogs_gpd['counts'],
        colorscale= "grays", zmin=0, zmax=600,
        marker_opacity=0.8, marker_line_width=1,
        hovertext= tooltip1,
        hoverinfo= 'text'
))

fig.add_trace(
    go.Scattermapbox(
        lat= fountains_gpd.lat,
        lon= fountains_gpd.lon,
        mode='markers',
        marker= go.scattermapbox.Marker(
            size=5,
            color= 'orangered',
            opacity=0.7
        ),
        hovertext= tooltip3,
        hoverlabel= dict(bgcolor =
        ['gray','#00FF00','rgb(252,141,89)']),
        hoverinfo= 'text'
))

fig.add_trace(
    go.Choroplethmapbox(
        geojson= eval(dogruns_gpd.geometry.to_json()),
        locations= dogruns_gpd.index,
        z= [1]*len(dogruns_gpd),
        marker= dict(opacity=.8,
        line=dict(color="blue", width=2)),
```

**图 20.9** (a) 纽约市，plotly go 和 geopandas，犬种、犬只活动区和公园可饮用饮水点，完整地图。(b) 纽约市，放大显示可饮用饮水点的工具提示。(c) 纽约市，放大显示犬只活动区的工具提示。(d) 纽约市，放大显示邮政编码内最受欢迎犬种的工具提示。

## 20.4 Folium

*Folium* 是一个流行的 Python 图形库，用于创建分级统计图，可作为 Plotly (https://python-visualization.github.io/folium/index.html) 的替代方案。它与 Plotly 共享大部分逻辑和组织结构，但最值得考虑的一点是它与 *Leaflet* 的紧密集成，我们在前一章已经有机会领略过。与 Plotly 类似，Folium 与 *geopandas* 的结合也很有价值，它简化了配置，并扩展了仅使用 *plotly go* 和 *plotly.express* 时的可能性。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from PIL import Image
import json
import geopandas as gpd
import folium
```

### 20.4.1 底图、标记和圆形

Folium 的主要*图形元素*是之前已经遇到过的，并且基本上是所有现代空间数据和地图图形库所共有的，例如瓦片网络地图、标记、工具提示、弹出窗口等。
要定义底图，Folium 有函数 `folium.Map()`，它只需要地图中心的坐标，通过属性 `location` 以纬度和经度表示。
我们留在纽约市，并在中央公园选择一个点，为初始可视化添加缩放级别（属性 `zoom_start`）和地图尺寸（属性 `width` 和 `height`）。要添加瓦片网络地图，有属性 `tiles`，如果是商业瓦片网络地图，则有专门的 `API_key` 属性可用。这里我们使用 OpenStreetMap 的默认瓦片网络地图创建底图（见图 20.10）。

```python
map1= folium.Map(location=[40.78367, -73.96584],
                 zoom_start=11, width=500, height=500)
```

从这个简单的底图中，应该注意其与 Leaflet 的默认集成，如右下角页脚所示。要将地图保存为 HTML 格式，存在函数 `save()`（例如 `map1.save('Map1.html')`）。
要添加*标记*，这是一个从 Leaflet 导入的功能，应使用函数 `folium.Marker()` 并结合方法 `add_to()`，该方法用于将新元素添加到底图。它的用法很直观，如下一个示例所示。
我们选择一些曼哈顿的热门地点来放置相应的标记，并通过属性 `icon` 和函数 `folium.Icon()` 使用样式选项配置它们，例如标记的颜色（属性 `color`）和特定图标（属性 `icon`），我们从 *FontAwesome* v.4 (https://fontawesome.com/v4/icons/) 免费提供的图标中获取，并通过属性 prefix='fa' 指定（即 fa 表示 FontAwesome 作为来源）。FontAwesome 图标的替代方案是 *Bootstrap* 的 *glyphicons*，对于它们，Folium 不需要 prefix 属性 (https://getbootstrap.com/docs/3.3/components/)。我们还将标记与弹出窗口（属性 popup）和工具提示（属性 tooltip）相关联，以进行实践和测试。

图 20.11 显示了生成的 Folium 地图，这次使用的是 Stamen Terrain 瓦片网络地图。

```python
folium.Marker([40.7116, -74.0132],
    popup= "<i>The World Trade Center and the National \n    September 11th Memorial and Museum</i>",
    tooltip= "Ground Zero",
    icon= folium.Icon(icon="building",
                      prefix='fa', color='black')
).add_to(map1)

folium.Marker([40.6892, -74.0445],
    popup= "<b>The Statue of Liberty is a gift from the \n        people of France</b>",
    tooltip= "<b>Statue of Liberty</b>",
    icon= folium.Icon(color="lightblue",
                      icon='ship', prefix='fa')
).add_to(map1)

folium.Marker([40.7813, -73.9740],
    popup= "<b>200 Central Park West, New York, NY \n        10024</b>" + "<br>" + \
           "Open Hours: 10AM:5.30PM",
    tooltip= "<b>American Museum of Natural History</b>",
    icon= folium.Icon(icon="institution", prefix='fa')
).add_to(map1)

folium.Marker([40.7580, -73.9855],
              tooltip= "<b>Times Square</b>",
              icon= folium.Icon(icon="square", prefix='fa',
                                color='red')
).add_to(map1)
```

同样，可以添加圆形元素来代替标记，它们有两种形式：只有圆的边框（函数 `folium.Circle()`）或包含内部区域的圆（函数 `folium.CircleMarker()`）。它们的作用与标记完全相同，只是形状是圆形的。

### 20.4.2 高级工具提示和弹出窗口

Folium 为工具提示提供了多种可能的配置，包括在其中插入 *Vega/Altair* 图形、表格和图像的可能性（参见 https://nbviewer.org/github/python-visualization/folium/blob/main/examples/Popups.ipynb）。

我们来看一个在弹出窗口中包含图像的示例（*注意*：图片来自 *Unsplash*，https://unsplash.com/license）。

从技术上讲，图像应作为 *HTML iframe* 包含在弹出窗口/工具提示中。为了管理 iframe，我们使用来自 `branca` 包的函数（有其他等效解决方案可用）。由于需要管理 iframe，我们应该预料到会遇到 HTML 页面的常见问题和限制，例如*同源策略* (https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)，它禁止加载本地资源。因此，弹出窗口中包含的图像直接从 *Unsplash* 在线读取。图 20.12a 和图 20.12b 显示了两个带有图像的标记弹出窗口的截图。

```python
import branca

map2= folium.Map(location=[40.78367, -73.96584],
                 zoom_start=11, width=500, height=500,
                 tiles= 'Stamen Terrain')

# Iframes configuration with image, text, and html tags

# The World Trade Center Memorial
html1= """<div> <img src="https://images.unsplash.com/photo-1495954283789-905ff632dca0?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=774&q=80" \nalt="The World Trade Center and the National September \n11th Memorial and Museum" width=200 height=300 > \n<br/><span>The World Trade Center and the National \nSeptember 11th Memorial and Museum</span> </div>"""

# American Museum of Natural History
html2= """<div> <img src="https://images.unsplash.com/photo-1647962309326-b77f9732860e?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=774&q=80" \nalt="American Museum of Natural History" \nwidth=300 height=500 > \n<br/><span>American Museum of Natural History</span></div>"""

# Iframes definition with functions from library branca
iframe1= branca.element.IFrame(html=html1,
                               width=250, height=350)
popup1= folium.Popup(iframe1,
                    max_width=250, max_height=1000)

iframe2= branca.element.IFrame(html=html2,
                              width=300, height=400)
popup2= folium.Popup(iframe2,
                    max_width=350, max_height=1000)

# Folium markers with popups
folium.Marker([40.7116, -74.0132], popup= popup1,
    tooltip= "The World Trade Center and the National \n             September 11th Memorial and Museum",
    icon= folium.Icon(icon="building",
                      prefix='fa', color='black')
    ).add_to(map2)

folium.Marker([40.7813, -73.9740], popup= popup2,
    tooltip= "<b>American Museum of Natural History</b>",
    icon= folium.Icon(icon="institution", prefix='fa')
    ).add_to(map2)

#map2.save('./image/map2.html')
```

(图片来自 Unsplash，https://unsplash.com/license)

### 20.4.3 叠加图层和 GeoJSON 数据集

当需要将源自 GeoJSON 数据集的图形元素图层叠加到 Folium 地图上时，我们采用与处理标记类似的方法。使用函数 `folium.GeoJson()`，新图层从 GeoJSON 数据集填充数据，然后使用方法 `add_to()` 将其叠加到地图上。
在下一个示例中，我们将一个包含来自 *Sea Level Rise Maps (2050s 500-year Floodplain)* GeoJSON 数据集元素的图层添加到底图，该数据集的数据代表 FEMA 的估算。关于样式选项的详细信息，我们请读者参阅 Leaflet 官方文档 (https://leafletjs.com/)。图 20.13 显示了生成的 Folium 地图。

```python
seaRise= json.load(open('datasets/FEMA/Sea Level Rise Maps (2050s 500-year Floodplain).geojson'))

map3= folium.Map(location=[40.7831, -73.9712],
                 zoom_start=11, width=500, height=500)

style= {'weight':'1', 'color':'#295499', 'opacity':'0.5'}

folium.GeoJson(seaRise, name="geojson",
               style_function = lambda x: style
               ).add_to(map1)
```

## 20.4.4 分级统计图

使用 Folium 创建分级统计图与我们之前看到的 Plotly 方法非常相似。我们继续使用包含邮政编码的 GeoJSON 数据集来修改示例，但这次，我们使用的不是狗许可证数据，而是*啮齿动物检查*数据。

```python
nyc_zip = json.load(open('datasets/NYC_opendata/nyc-zip-code-tabulation-areas-polygons.geojson'))
```

从所有啮齿动物检查记录中，我们只选择那些发现啮齿动物存在的记录（即*老鼠活动*）。

```python
rats = pd.read_csv('datasets/NYC_opendata/Rodent_Inspection.csv')
rats1 = rats[(rats.RESULT == 'Rat Activity')]
```

| | STREET_NAME | ZIP_CODE | X_COORD | Y_COORD | LAT | LONG | BOROUGH | INSPECTION_DATE |
|---|---|---|---|---|---|---|---|---|
| 1 | NaN | 10003 | NaN | NaN | NaN | NaN | Manhattan | 02/13/2023 01:40:15 PM |
| 9 | NaN | 10025 | NaN | NaN | NaN | NaN | Manhattan | 01/27/2020 12:50:35 PM |
| 11 | NaN | 11237 | NaN | NaN | NaN | NaN | Brooklyn | 07/22/2021 01:43:11 PM |
| 13 | 93 Street | NaN | 102... | 206... | 0.0 | 0.0 | Queens | 10/29/2019 02:15:25 PM |
| 17 | Fordham road | 10458 | NaN | NaN | NaN | NaN | Bronx | 10/14/2022 11:53:12 AM |

为了进行可视化，需要准备数据框，按邮政编码对行进行聚合，并计算每个邮政编码的检查次数。

```python
inspTot = rats1.groupby('ZIP_CODE')[['RESULT']].count().\
    reset_index().sort_values(by='RESULT', ascending=False)

inspTot.ZIP_CODE = inspTot.ZIP_CODE.astype('int64')
```

| | ZIP_CODE | RESULT |
|---|---|---|
| 121 | 11221 | 15827 |
| 116 | 11216 | 15355 |
| 74 | 10457 | 15093 |
| 136 | 11237 | 14821 |
| 75 | 10458 | 13691 |
| ... | ... | ... |

我们已准备好进行可视化。要使用的 Folium 函数是 `folium.Choropleth()`，其 `geo_data` 属性被赋值为包含地理数据的对象名称，该对象已从 GeoJSON 读取并处于字典格式。用于为区域着色的数据通过 `data` 属性设置，它们是啮齿动物检查数据集的聚合结果。现在需要配置地理数据和数据框之间的关联。一方面，我们需要为数据框指定连接键。它通过 `columns` 属性声明，具有特定的语义：它应该是一个包含两个元素的 Python 列表，因此需要方括号，其中第一列是用作与地理数据连接的键的列，第二列是用于颜色比例尺的值列（例如，`columns= ["ZIP_CODE", "RESULT"]`）。对于 GeoJSON，`key_on` 属性则指定了用作键的字典元素（例如，`"feature.properties.postalCode"`，强烈建议阅读以下注释）。

> **注意**
>
> 注意 Folium 的一个*微小但重要的细节*，它与 Plotly 不同，Plotly 对于类似属性隐式地将元素 *features* 作为 JSON 层次结构的根（例如，`featureidkey= "properties.postalCode"`），而 Folium 使用关键字 *feature* 作为 GeoJSON 结构的显式根（例如，`key_on= "feature.properties.postalCode"`）。
>
> 不要将 Folium 的关键字 *feature* 与标准 GeoJSON 文件的实际元素名称 *features* 混淆，否则你最终会尝试使用带末尾 's' 的第二个名称，并且由于看似无法理解的原因，你在地图上得不到任何数据。

其余属性是具有自解释名称的样式选项。最后，应用于 `folium.LayerControl()` 函数的方法 `add_to()` 将图层放置在地图上。图 20.14 显示了结果。

```python
map1 = folium.Map(
    location=[40.7831, -73.9712],
    zoom_start=10, width=500,
    height=500)

folium.Choropleth(
    geo_data=nyc_zip,
    name="choropleth",
    data=inspTot,
    columns=["ZIP_CODE", "RESULT"],
    key_on="feature.properties.postalCode",
    fill_color="Grays",
    fill_opacity=0.6,
    line_opacity=0.2,
    legend_name="Rat presence",
).add_to(map1)

folium.LayerControl().add_to(map1)
```

## 20.4.5 Geopandas

即使使用 geopandas，在 Folium 中的操作方式也让人想起 Plotly。geopandas 文档提供了将其与 Folium 一起使用的详细信息 (https://geopandas.org/en/stable/gallery/plotting_with_folium.html)。

我们复制之前的分级统计图，这次通过 geopandas 读取 GeoJSON 数据集，并将生成的 GeoDataFrame 与按邮政编码聚合的啮齿动物检查数据框 `inspTot` 进行连接。连接操作产生一个单一的 GeoDataFrame，我们用它来生成分级统计图。

```python
nyc_gpd = gpd.read_file('datasets/NYC_opendata/nyc-zip-code-tabulation-areas-polygons.geojson', driver='GeoJSON')
```

数据框之间的传统连接使用 *postalCode* 和 *ZIP_CODE* 作为连接键。需要进行数据类型转换以对齐数据类型。

```python
nyc_gpd.postalCode = nyc_gpd.postalCode.astype('int64')
```

```python
nycRats = nyc_gpd.merge(inspTot, left_on='postalCode',
                     right_on='ZIP_CODE')
```

我们可以生成分级统计图了。需要注意的一个细节（在 Plotly 中也遇到过）是，现在我们有一个单一的 GeoDataFrame，它同时包含 *geometry* 和数据。在 `folium.Choropleth()` 函数中，`geo_data` 属性需要 *字典* 数据格式，但现在我们有的是数据框格式，因此我们不能只指定 GeoDataFrame 的名称（`nycRats`），我们必须使用 `to_json()` 方法将其转换为字典（例如，`geo_data=nycRats.to_json()`）。而 `data` 属性则期望一个数据框，所以 GeoDataFrame 的名称 `nycRats` 是可以的。

我们还定义了一个 *folium 插件*，在这种情况下是一个使用 `GeoJsonPopup()` 函数的 *动态弹出窗口*。要添加它，不是使用通常用于叠加图层的 `add_to()`，而是应该使用 `add_child()` 函数将 *folium 弹出窗口* 添加到地图（变量 `fig1`）（例如，`fig1.geojson.add_child(popup)`）。由于是一个单一的 GeoDataFrame，弹出窗口可以用其列中的所有信息进行配置。生成的地图如图 20.15 所示。

```python
from folium.features import GeoJson, GeoJsonTooltip,
                     GeoJsonPopup, LatLngPopup
```

```python
map1 = folium.Map(location=[40.7831, -73.9712],
                 zoom_start=10, width=500, height=500)
```

```python
fig1 = folium.Choropleth(
    geo_data=nycRats.to_json(),
    name="choropleth",
    data=nycRats,
    columns=["ZIP_CODE", "RESULT"],
    key_on="feature.properties.ZIP_CODE",
    fill_color="Reds",
    fill_opacity=0.7, line_opacity=0.2,
    legend_name="Rat presence",
).add_to(map1)
```

```python
popup = GeoJsonPopup(
    fields=["ZIP_CODE", "borough", "PO_NAME", "RESULT"],
    aliases=["Zip Code: ", "Borough: ", "Neighborhood: ",
              "Num. Inspections: "],
    localize=True, labels=True,
)
fig1.geojson.add_child(popup)
folium.TileLayer('cartodbpositron').add_to(map1)
```

## 20.4.6 Folium 热力图

Folium 有几个*插件*，除了前面示例中看到的弹出窗口外，有关所有详细信息，我们建议感兴趣的读者参阅官方文档 (https://python-visualization.github.io/folium/plugins.html)。这里我们考虑 *folium* 热力图的情况，但建议阅读以下*注释*，因为 Folium 使用的术语很容易误导。

> **注意**
>
> *Folium* 所称的 *heatmap* 与传统的以矩形形式表示数据的 *heatmap* 不同。所谓的 *folium heatmap*，在其他图形工具（例如 ggplot、seaborn）中，更准确地称为 *核密度图* 或 *双变量密度图*。

我们需要准备数据框，因为检查次数太多，会产生不清晰的结果。我们只选择 2022 年进行的检查，并省略日期或坐标缺失值或值为零的行。

```python
rats1['INSPECTION_DATE'] = pd.to_datetime(rats1['INSPECTION_DATE'])
rats1 = rats1[~rats1['INSPECTION_DATE'].isna()]
rats1['YEAR'] = rats1['INSPECTION_DATE'].dt.year.astype('Int64')
rats2022 = rats1[rats1.YEAR == 2022]

rats2022 = rats2022[
    ~rats2022.LATITUDE.isna() & ~rats2022.LONGITUDE.isna() &
    (rats2022.LATITUDE != 0) & (rats2022.LONGITUDE != 0)]
```

数据框现在准备好了。我们可以使用 `folium.Map()` 函数创建 Folium 地图并设置全局元素。然后，我们需要通过只提取纬度和经度两列来对数据框进行子集化（例如，`ratsHeat= rats2022[['LATITUDE','LONGITUDE']]`）。这个新数据框应该是 `plugins.HeatMap()` 函数的数据，用于创建 Folium *热力图*，最后通过 `add_to()` 方法作为新图层添加到地图上。还指定了 *透明度* 和 *模糊度* 的样式选项。图 20.16 显示了结果，如前所述，它看起来不像通常意义上的热力图，而是一个核密度图。

```python
from folium import plugins

map4 = folium.Map(location=[40.7831, -73.9712],
                 tiles="cartodbpositron",
                 zoom_start=10, width=500, height=500)

ratsHeat = rats2022[['LATITUDE', 'LONGITUDE']]

plugins.HeatMap(ratsHeat,
                min_opacity=0.2, blur=11,
                ).add_to(map4)
```

## 20.5 Altair：等值区域图

我们通过介绍 Altair 如何支持等值区域图来结束第四部分。目前，Altair 支持 GeoJSON 和 GeoDataFrame 格式，但其地理可视化和空间数据功能有限（至少在 4.2.2 版本之前），这使得它在 Python 环境中并非 Plotly 或 Folium 的有效替代方案。更不用说 Leaflet 或带有 *sf* 包的 R，它们在 Altair 所能提供的功能方面处于完全不同的质量层次。然而，它很可能会在未来版本中得到改进，并且凭借其通用的图形质量和清晰的组织结构，至少值得被提及。

这里，我们只看看如何使用 Altair 制作一些标准的等值区域图。

```python
import numpy as np
import pandas as pd
import altair as alt
import geopandas as gpd
import json
```

### 20.5.1 GeoJSON 地图

要读取 GeoJSON 数据集，我们应该使用 *geopandas* 或使用 Python 基础方法读取，无论哪种方式，结果都可以在 Altair 函数 `alt.Data()` 中使用。让我们看一个简单的例子。我们从包含邮政编码的 GeoJSON 开始。函数 `alt.Data()` 需要 *字典* 数据格式的属性值，因此使用 Python 基础方法访问 JSON 文件是可行的。它还有一个 `format` 属性，用于通过 Altair 函数 `alt.DataFormat()` 指定嵌套 JSON 数据组织中的 *根元素*。对于 GeoJSON 数据集，该元素是 *features*。

```python
nycgeo = json.load(open('datasets/NYC_opendata/nyc-zip-code-tabulation-areas-polygons.geojson'))

data_obj_geojson = alt.Data(values=nycgeo,
    format=alt.DataFormat(property="features"))
```

函数 `mark_geoshape()` 是用于可视化地理对象的参考函数。在下面的例子中，我们首先可视化由邮政编码定义的区域（`plot_a`），不关联任何变量用于颜色标度，然后通过设置 `color` 属性为包含行政区名称的字典元素（即 `properties.borough`），将纽约市行政区（`plot_b`）可视化为等值区域图。图 20.17a 和图 20.17b 展示了这两种情况。

```python
plot_a = alt.Chart(data_obj_geojson).mark_geoshape(
    fill='ghostwhite', stroke='skyblue')

plot_b = alt.Chart(data_obj_geojson).mark_geoshape(
    ).encode(color='properties.borough:N')
```

### 20.5.2 Geopandas：纽约市地铁站和人口统计数据

接下来，我们考虑 *geopandas*，它通常使处理几何图形变得更加容易。在下一个例子中，我们使用 *NYC Subway Stations* 的 GeoJSON 数据集。元素具有 *点* 几何图形，指示精确位置；因此，我们必须从 GeoJSON *geometry* 中提取纬度和经度。我们在 Plotly 中见过类似的案例。

```python
stations = gpd.read_file('datasets/NYC_opendata/Subway Stations.geojson')

stations['lon'] = stations.geometry.x
stations['lat'] = stations.geometry.y
```

| name | line | notes | geometry | lon | lat |
|---|---|---|---|---|---|
| 0 | Astor Pl | 4-6-6 Express | 4 nights ... | Point (-73.99107 40.73005) | -73.9910 | 40.7300 |
| 1 | Canal St | 4-6-6 Express | 4 nights ... | Point (-74.00019 40.71880) | -74.0001 | 40.7188 |
| 2 | 50th St | 1-2 | 1 all times ... | Point (-73.98385 40.76173) | -73.9838 | 40.7617 |

要创建图表，语法与第二部分中 Altair 图形所见相同，新增了 `mark_geoshape()` 函数以及一些地理属性，如纬度和经度。图 20.18 显示了纽约市地图，其中点对应地铁站。

```python
basemap = alt.Chart(data_obj_geojson).mark_geoshape(
    fill= 'ghostwhite',
    stroke= 'skyblue')

points = alt.Chart(stations).mark_circle(
    size=10,
    color= 'darkred'
).encode(
    longitude= 'lon:Q',
    latitude= 'lat:Q',
    tooltip= ['name','line','notes'])

(basemap + points).properties(width= 500, height= 500)
```

要制作 *等值区域图*，我们使用来自纽约市开放数据的 *按邮政编码划分的人口统计数据* 数据集。

```python
residents = pd.read_csv('datasets/NYC_opendata/Demographic_Statistics_By_Zip_Code.csv')
```

我们将对应四个族裔群体的列转换为长格式，并执行一些常见的数据整理操作。

```python
ethnicGroups = residents.melt(id_vars= 'JURISDICTION NAME',
    value_vars= ['PERCENT HISPANIC LATINO',
                 'PERCENT ASIAN NON HISPANIC',
                 'PERCENT WHITE NON HISPANIC',
                 'PERCENT BLACK NON HISPANIC']).sort_values(by= ['JURISDICTION NAME','value'],
                ascending= [True,False])

ethnicGroups = ethnicGroups[~ethnicGroups.value.isna()]
ethnicGroups.value = 100*ethnicGroups.value
```

| JURISDICTION NAME | variable | value |
|---|---|---|
| 708 10001 | Percent Black Non-Hispanic | 0.48 |
| 0 10001 | Percent Hispanic Latino | 0.36 |
| 236 10001 | Percent Asian Non-Hispanic | 0.07 |
| 472 10001 | Percent White Non-Hispanic | 0.02 |
| 237 10002 | Percent Asian Non-Hispanic | 0.80 |
| ... | ... | ... |

现在我们使用 *geopandas* 读取 GeoJSON 数据集，并将其与刚刚派生的族裔群体数据框进行连接。

```python
nyc_gpd = gpd.read_file('datasets/NYC_opendata/nyc-zip-code-tabulation-areas-polygons.geojson')

nyc_gpd.postalCode = nyc_gpd.postalCode.astype('Int64')

nycEtnies = nyc_gpd.merge(ethnicGroups, left_on= 'postalCode', right_on= 'JURISDICTION NAME', how= 'inner')
```

我们准备好可视化对应每个族裔群体的等值区域图。每个族裔群体是数据的一个子集——请注意在 Altair 中基于逻辑条件执行此选择的特殊语法 `chart |= base.transform_filter(datum.variable == etnies)`——并用于生成等值区域图。图 20.19 水平对齐显示了四个等值区域图，分别对应西班牙裔拉丁裔、亚裔非西班牙裔、白人非西班牙裔和黑人非西班牙裔。

```python
from altair.expr import datum

base = alt.Chart(nycEtnies).mark_geoshape().encode(
    color= alt.Color('value:Q', title="%"),
    tooltip= ['variable:N','postalCode:O', 'value:Q']
).properties(width=200, height=200)

list = ['PERCENT HISPANIC LATINO','PERCENT ASIAN NON HISPANIC',
       'PERCENT WHITE NON HISPANIC','PERCENT BLACK NON HISPANIC']

chart = alt.hconcat()
for etnies in list:
    chart |= base.transform_filter(datum.variable == etnies)
```

## 索引

%% 300–301, 470
%in% 10, 65, 67, 71, 169
%Y-%m-%d 24, 34, 235

alt.Color() 199, 205, 214, 216, 223, 226, 228, 229, 231, 244, 248, 252, 253, 256, 260, 263, 382, 527
alt.condition() 208, 210
alt.Data() 523
alt.DataFormat() 523
alt.datum 216, 240, 246, 252, 253, 256, 382
alt.hconcat() 201, 527
alt.layer() 232
alt.Legend() 199, 216, 220, 226, 229, 231, 246, 256, 257, 262, 263, 382
alt.Scale() 199, 205, 208, 216, 220, 223, 226, 228, 229, 231, 246, 252, 253, 256, 257, 260, 263, 382
alt.selection_interval() 207, 214, 220
alt.selection_point() 207, 248
alt.SortOrder() 252
alt.value() 199, 208, 210, 214, 220, 223, 228, 229, 231, 232, 240, 248, 382
alt.vconcat() 201
Altair 1, 19, 193–265, 295, 315–327, 377–387, 511, 522–528
altair 197, 260, 320–323, 380, 382, 523, 527

a

accommodations 392, 460–479
active geometry 462–466
aesthetic 1, 5–8, 10, 12, 13, 16, 18, 19, 65, 89, 113, 115, 120, 129, 166, 168, 199–202, 205, 208, 210, 220, 223, 228, 242, 248, 253, 257, 283, 296, 399, 404, 416, 430, 431, 460, 487
aggregation 30, 226, 238, 240, 244, 246, 276, 323, 460, 462, 485, 487
Agricultural Outlook 83, 86, 89, 91, 95, 97
alpha 10, 16, 21–22, 27, 33, 51, 112, 114–116, 125–126, 128, 133, 139–142, 144, 166, 168–169, 171, 173, 175, 399, 418, 438, 447, 457, 470, 473, 479
alpha2 ISO 410
alt.binding_select() 212–214
alt.Chart() 198, 199, 202, 203, 205, 208, 210, 214, 216, 220, 223, 226, 228, 229, 231, 232, 234, 237–240, 244, 246, 248, 251, 256, 257, 260, 262, 263, 322, 382, 523, 525, 527
alt$Chart() 321, 322

Data Visualization in R and Python, First Edition. Marco Cremonini.
© 2025 John Wiley & Sons, Inc. Published 2025 by John Wiley & Sons, Inc.
配套网站：www.wiley.com/go/Cremonini/DataVisualization1e

## 530 | 索引

altair::install_altair() 319
美国自然历史博物馆 511–514
角度 16, 46, 49, 89, 102, 104, 112, 404, 408
annotate() 406
带注释的地图 404–408
API 20, 400, 408, 430, 508
API 密钥 430, 508
app.layout 341, 342, 344, 356, 365, 369, 379
app.run_server() 342, 345, 365
面积图 242, 244
arrange() 167
艺术家 189, 191
升序 3, 34, 35, 130, 364, 373, 374, 381, 483, 485, 487, 516, 526
as.character() 12, 418
as_cmap 187–189
as.factor() 46, 48, 86, 89, 101, 102, 104, 111–116, 122, 125–129, 131, 138–142, 279
as.list() 151, 282
as.matrix() 179
as.numeric() 418, 461
assign() 12, 239, 307, 319, 491, 496
as_tibble() 310, 313, 315, 395, 417, 470
astype() 20, 239, 331, 364, 483, 489, 498, 500, 516, 519, 521, 527
as_vegaspec() 320, 321, 326
亚特兰大 15, 23, 24
属性 3, 5, 9, 12, 18, 21, 25, 27, 31, 34–37, 39–40, 47, 49–50, 54–56, 59, 63, 71–73, 86, 94, 95, 105, 113–115, 120, 122–125, 128, 130, 133, 135, 139, 141, 142, 145, 151, 152, 166–168, 172–174, 179–180, 182, 197–200, 202–203, 205, 207–208, 210, 212–213, 216, 226, 232, 238, 242, 246, 262, 273, 275, 277, 287, 297–298, 302, 310, 323, 331, 334, 342, 345, 348, 351–352, 357, 361, 370, 372, 378–380, 393, 396, 399, 403, 406, 411, 413, 416, 427, 433, 447, 450, 460, 472, 473, 482, 484, 486–487, 489–492, 495–496, 498, 500, 508, 509, 517, 519, 523, 525

自动样式 286
ax 40, 41, 94–97, 135, 163, 170–173, 176, 182, 184, 189–191
ax_heatmap 182
ax.invert_yaxis() 189, 190
x 轴 31, 35, 47, 50, 52, 54–56, 78, 84, 142, 166, 168, 199, 262, 334, 361, 366
y 轴 46, 47, 52, 56, 76, 120, 142, 166, 189, 199, 215, 220, 223, 246, 334, 361, 365, 366
axis.text 16, 46, 49, 61, 64, 86, 89, 91, 102, 104, 111, 112, 116, 123, 144, 149, 156, 159, 160, 169, 279, 283
axis.text.x 16, 46, 49, 61, 64, 86, 89, 91, 102, 104, 112, 149, 156
axis.title 64, 111, 112, 116, 123, 144, 159, 160, 279, 283
ax.marg_x.set_xlim() 173, 176
ax.marg_y.set_xlim() 173, 176
ax.margins() 191
ax_joint.legend_._visible 173, 176
azure3 13

b
条形图 3, 29
条形图 3, 29–58, 83–97, 100–101, 104, 119, 235–256, 262, 320, 321, 323, 326, 363–365, 371–375, 380, 382, 387
底图 416, 430, 431, 433–440, 450, 457, 473, 481, 483, 484, 491–493, 495–511, 514, 515

bbox_to_anchor 36, 37, 106, 173, 176

bs_themer() 289

蜂群图 129–132

气泡图 257–260, 416, 460, 462–464, 466

柏林 110, 117–121, 133–137, 144, 145, 157–160, 162, 163, 165, 167–172, 174, 175, 177, 178, 180, 181, 183, 186, 188, 190, 418

按钮 207, 214, 220, 270, 290, 297–301, 303, 304, 361–363, 365, 440

分箱 39, 59, 60, 65, 71–73, 79, 262, 263, 320

缓存 275

Binaxis 142, 144

CALLBACK 344–345, 351, 355, 357, 360, 362–364, 373, 379–381

绑定 15, 115, 116, 140, 207, 208, 210, 212–214, 251, 253, 310, 313, 381, 417

运河 424, 425, 427, 429, 437, 438, 440

bind_rows() 313, 315, 417

卡内基梅隆大学 4, 15, 23, 44, 59

Bing 309–311

笛卡尔坐标轴 3, 5, 120, 157, 168, 189, 199, 260, 361, 396

binwidth 59–61, 63–65, 71–73, 78, 79, 144

Carto 430, 435, 440, 442, 492–494, 498

双变量分析 63–66, 68–70, 73–77

制图学 389, 419–448, 457

黑色 12, 18, 94, 96, 147, 156, 166, 240, 253, 256, 263, 283, 307, 418, 424, 510, 514, 526–528

cat() 299

分类散点图 49, 89, 122–124, 131, 169, 170,

博洛尼亚 59, 71, 407

分类变量 3, 29, 31, 33, 49, 51, 67, 74, 76, 84, 99, 100, 118, 122, 157, 168, 198, 235, 244, 282, 325, 466

Bootstrap 286, 340, 342, 352, 361, 364, 365, 377, 509

因果 6, 7

Bootswatch 280, 286, 287, 296, 303, 342, 361, 365, 377

因果关系 177, 240

边界框 402, 421, 425–427, 439, 440, 450, 453, 454, 457, 462, 465

因果 3, 177

箱线图 51

cbar 73–75, 187, 188

箱线图 49, 51, 99–107, 109, 112–117, 125, 126, 128, 137, 139, 141, 142, 165–167, 171–172

摄氏度 15

质心 410–411, 462–467

branca 513, 514

char_kws 73

branca.element.Iframe 513, 514

图表 3, 29, 198, 199, 202, 203, 205, 208, 210, 214, 216, 220, 223, 226, 228, 229, 231, 234, 237–240, 244, 246, 248, 251, 256, 257, 260, 262, 263, 321, 322, 326, 378–382, 523, 525, 527

断点 352

breaks 12, 13, 16, 33, 45, 64, 67, 71, 159, 169, 418

chart.show() 208

桥梁 420, 421, 425, 427, 429, 437, 438, 440

复选框 272, 297–301, 308, 355–364, 372–374, 379, 381

刷选 214–221

checkboxGroupInput() 298

bslib 286, 287, 296

checkboxInput() 297

bslib::bs_theme() 287

分级统计图 389, 392, 397–406, 408, 419, 450–452, 466, 484–494, 496, 498, 500, 501, 507, 515–519, 522–528

Chrome 310, 311, 313

cividis 46, 181, 404, 470, 488, 489, 494

class() 393

克利夫兰图 325–327

气候 15, 149

聚类 177–191

聚类图 177–191

聚类化 178

cmap 163, 182, 187–189

colnames() 302

颜色 6–8, 10–14, 16–19, 21, 37, 40, 44, 45, 60, 61, 63, 72, 74, 89, 91, 94, 95, 97, 122, 126, 128, 129, 131, 135, 139, 152, 156, 160, 166, 169, 175, 182, 187, 189, 199, 201, 202, 205, 208, 210, 214, 216, 219, 220, 223, 226, 228, 229, 231, 232, 238, 240, 244, 248, 251–253, 256, 260, 263, 279, 283, 288, 289, 302, 308, 331, 334, 345, 348, 351, 352, 360, 363, 364, 372–374, 382, 397, 404, 406, 407, 418, 419, 424, 427, 429, 438, 440, 443, 445, 446, 448, 457, 484–488, 492–494, 498, 502, 505, 506, 510, 511, 514, 517, 519, 523, 525, 527

色盲 111, 112, 445

Color Brewer 30, 166

调色板 10, 16, 30, 32, 37, 40, 50, 72, 74, 86, 94, 135, 145, 162, 166, 187, 189, 198, 199, 202, 248, 260, 303, 331, 348–355, 357, 398, 416

颜色选择器 296

颜色比例尺 16, 64, 67, 94, 157, 159, 178, 180, 181, 248, 251–253, 256, 260, 331, 351, 398, 399, 403, 404, 484, 489, 492, 517, 523

color_discrete_map() 372

罗马斗兽场 457, 458

列 15, 33, 110, 116, 178

column() 271–272, 288, 297

column_to_rownames() 179

col_wrap 50–52, 54–56, 58, 75, 106, 344

conda 319, 320, 495

configure_mark() 199

消费价格 4, 9

容器 94–97, 288, 364–365, 369, 378, 379

颜色的上下文变化 210–212

连续变量 3, 33–34, 37–39, 59, 71, 75, 83, 99, 109, 184, 196, 257, 262, 466

coord_cartesian() 168

coord_flip() 31, 33, 49, 86, 89, 91, 112, 144

坐标参考系 406

坐标变换 427

坐标系 1, 413, 421, 422, 426, 435

coord_sf() 406, 413, 427, 428, 439

copy(deep=True) 373, 374, 381

版权 110, 195, 196, 269, 295, 391, 392, 481

corr() 185, 187

相关性 3, 177–191, 242

相关性分析 177, 184

相关性指数 177, 184, 187, 189

相关性矩阵 184–189

相关性度量 178

cosmo 280

计数图 51

县级 392

CRAN 138, 141, 319

知识共享 4, 29, 59, 195, 269, 391, 392

CRS 406, 407, 414, 418, 421–429, 436–440, 444–447, 450, 452, 461, 462, 465

CRS 4326 406, 407, 414, 418, 426, 429, 439, 446, 447, 457, 461

CSS 286, 295, 296, 308, 310, 312, 314, 339, 356, 361, 377–387

CSS 内联 356

CSS 选择器 310, 312, 314

CSV 15, 273, 308, 460, 483

cubehelix 52, 55, 58, 72, 106, 119, 120, 163, 171

自定义函数 134, 135, 137–144, 277, 288, 297, 300, 322, 323, 325, 344, 345, 351, 357, 360, 362–364, 367, 374, 381, 438

自定义图例 466–472

自定义调色板 31

自定义解决方案 178, 268, 439, 440

cut() 13, 33, 39

d

深色主题 280, 283, 284, 291, 360–361, 365

深红色 14, 64, 86, 89, 129, 134, 253, 406, 407, 419, 438, 443, 525

Dash 268, 329, 339–387

Dash() 342, 361

Dash Bootstrap 容器 364

Dash 核心组件 342, 378

Dash 数据表 345, 348

仪表板 205, 267–269, 271–327, 329, 334, 339–387

dashboardBody() 307

dashboardHeader() 307

dashboardPage() 307

dashboardSidebar() 307

dash_bootstrap_components 340

dash_bootstrap_templates 340

dash.table.DataTable() 345

数据框 5–6, 15, 18, 20–21, 23–24, 30, 43–44, 52, 84, 91, 115, 117, 122, 138, 149, 151–152, 157–162, 173, 178–179, 182, 184–185, 187, 189, 197–198, 201, 205, 212–213, 215–216, 223, 225–226, 228, 235, 238–239, 242, 244, 246, 248, 251, 253, 257, 260, 289, 297–298, 300–302, 309–310, 313–315, 321–326, 330, 345, 357, 361, 363, 370, 380, 395–396, 398–399, 403, 410–413, 416, 418, 425, 438, 440, 442, 446–447, 450, 460–461, 469–470, 473, 483–484, 486, 489, 491, 495–507, 516, 518–519, 521, 527

数据导入 267, 308, 341

数据整理 15, 20, 23, 52, 91, 110, 117, 158, 225, 235, 242, 251, 275, 323, 330, 340–341, 363, 370, 380, 381, 398, 414, 415, 460, 469, 483, 525

数据集 4–5, 15, 20, 23, 29–30, 34, 44, 59, 63, 71, 83, 84, 91, 100, 109–110, 115–117, 121, 133, 137, 140, 148, 149, 152, 157–160, 165, 170, 178, 195–197, 201, 225, 235, 240, 242, 244, 246, 251, 257, 269, 273–274, 295, 302, 308, 314, 329–330, 340, 341, 391–392, 398, 400, 408, 415–416, 419, 421, 425, 433, 450–452, 460–461, 481–484, 490, 495–496, 500, 503, 514–516, 518, 523, 525, 527

数据点 215, 216, 240, 246, 248, 251–253, 260, 262, 322, 326, 382, 422, 527

datum.rank() 215

dbc.Col() 352, 363, 365

dbc.Container() 364

dbc.min.css 361, 377

dbc.Row() 352, 363, 365

## 索引

dbc.themes 342, 344, 361, 377
dcc.Checklist() 356
dcc.Dropdown() 348, 356
dcc.Graph() 342
dcc.Markdown() 362
dcc.RadioItems() 361
dcc.RangeSlider() 342
dcc.Tab() 369, 378
dcc.Tabs() 369
default_crs 369
dendrogram 180, 181
Denmark 409-412
density plot 49, 59-81, 111, 112, 138, 147, 149, 165, 168, 173, 174, 521
dependencies 319, 339, 449, 450, 495
dependent variable 3, 8, 130
deployment 130, 267, 298
desc() 151, 282, 324, 325, 461, 469
df.columns 34
df.pivot() 197, 330, 341
diagonal correlation heatmap 186-189
dict 73-75, 170, 173, 345, 348, 352, 360, 371, 395, 482, 492, 494, 497, 498, 502, 506
dictionary 200, 345, 419, 482, 489, 491, 492, 495, 496, 498, 516, 517, 519, 523
direction 19, 84, 95, 152, 181, 239, 248, 372, 445
directly correlated 184
discrete 46, 48, 73-75, 101, 102, 149, 152, 160, 202, 331, 334, 364, 372, 374, 398
disjunction 325
districts 450-452, 457
diverging bar plot 83-97, 239-241, 253, 371, 372
diverging color palette 86, 189
divnorm() 94, 96
dodged 31, 35, 37, 114, 115, 128, 139, 145, 244
dodged bar plot 244
dodge.width 124, 125, 130, 140, 141
dog runs 481, 490-494, 496, 497, 499-507
Domestic Animals 391, 398
dot notation 302, 325, 341
dot plot 141, 142
double scale 240-244
downgrade 319
dplyr 469
drinking fountains 481, 500-507
drop() 93, 185, 212-214, 272-275, 277, 280, 287, 297, 348, 351, 352, 356-358, 363, 371, 372, 374, 375, 379
drop-down menu 212-214, 272-275, 277, 280, 287, 297, 351, 352, 356-358, 363, 372, 374, 375, 379
DT::datatable() 301
DT::formatStyle() 302
dt.month 35, 36, 52, 57, 105, 119, 120, 133, 135, 144, 161, 170, 235
dt.month_name() 36, 37, 52, 57, 105, 161, 170
DTOutput() 323
DT::renderDT() 301
dt.year 24, 117, 133, 135, 145, 235, 521
dynamic legend 209, 364, 366, 380
dynamic popup 440, 444, 447, 466, 473, 474, 519
dynamic tooltip 205-206, 210, 231, 261, 326, 331-333, 365, 372, 408, 433, 485-487, 489, 496
dynamic zoom 208-211, 219

## e

Edgecolor 94, 96, 190, 191
element id 480, 484, 491, 498, 500
element_blank() 61, 63, 64, 149, 152, 156, 160
element_text() 16, 46, 49, 61, 64, 86, 89, 91, 102, 104, 111, 112, 116, 123, 144, 149, 156, 159, 160, 169, 279, 283, 404, 408, 419
factor() 46, 48, 63, 86, 89, 101, 102, 104, 111-116, 122, 125-129, 131, 138-142, 148, 151, 152, 159, 279, 282, 283, 469, 470
El Paso 15, 24
Fahrenheit 15, 23
enable_search 287
fct_relevel() 151-152, 283
encode() 199
Featureidkey 484-486, 488-491, 493, 517
encoding 199-201, 205, 208, 210, 213, 216, 219
FEMA 514, 515
EPSG 3004 422
fields 207, 208, 210, 213, 214, 223, 229, 231, 248, 251, 253, 257, 381, 401, 421, 427, 464, 465, 467, 519
error 3, 47, 78, 99, 117, 121, 274, 282, 296, 298, 299, 319, 410, 411, 422, 440, 450, 498
fig.legend() 173, 176
ESRI Shapefile 421
figsize 21, 24, 38, 40, 50, 170, 173, 182, 484, 486
European Union 401
fig.update_geos() 485, 487
Eurostat 110, 115, 116, 269, 273, 400-404
fill 10-11, 13, 17-18, 31, 33-34, 46, 48, 60-61, 63-65, 67, 71-72, 78, 86, 89, 100-102, 104, 111-116, 125-126, 128, 138-142, 144, 149, 152, 156, 159-160, 166-167, 228-229, 237, 239, 283, 289, 397, 399, 404, 416, 418-419, 425, 427, 429, 438, 440, 445, 450, 469, 473, 479, 517, 519, 523, 525
eventReactive() 275
Excel 110, 115-117, 398
excerpt of code 85, 89, 156, 200, 235, 273, 282, 301, 341, 345, 352, 357, 369, 378, 379, 396, 410, 437, 460, 465, 470, 473, 482, 489
filter() 232, 260, 302, 324, 425
external CSS 361, 377-379, 382
filter(rank()) 324
external_stylesheet 342, 344, 361, 377
Firefox 311
extreme event 99
fitBound() 433, 440, 443, 447, 485, 487
flaticon 445
facet 1, 43-58, 61-63, 65-67, 71, 74, 77, 102-104, 106-107, 112, 115-116, 133, 140-142, 144, 173-174, 202-204, 210, 212, 234-236, 289, 294, 334
FLATLY 342, 344

## 索引

folium.Icon() 508
folium.LayerControl() 517
folium.Map() 508, 521
folium.Marker() 508
folium plugin 519, 520
folium.Popup() 514
font.size 21, 24, 38
font_scale 21, 52, 54, 58, 94, 96, 106, 187
FontAwesome 508, 509
for() 84, 470
for-cycle 491
forestgreen 12, 14, 18, 125, 135, 438, 440
format 34, 36, 37, 52, 83, 110, 161, 189, 194, 200-201, 235, 239, 301, 302, 310, 320, 322, 345, 362, 377, 382, 393, 395, 401, 410, 412, 413, 419, 420, 425, 438, 440, 450, 481, 495, 508, 512, 513, 516, 519, 523
FP.CPI.TOTL.ZG 4, 9-11, 13, 14, 17, 18
France 10, 21, 392, 510
free_x 47
free_y 47
Freepik 445
freezeReactiveValue() 301
fr_FR 105
function
- actionButton() 297
- add_child() 519
- add_params() 207-208, 210, 214, 216, 220, 223, 229, 231, 248, 251, 256, 257, 382
- add_to() 517
- add_trace() 493, 501
- addCircleMarkers() 447
- addPolygons() 440
- addPolylines() 440
- addTiles() 433
- aes() 5, 6
- all_of() 158
- alt.Axis() 199, 202, 205, 208, 216, 220, 223, 226, 228-229, 231, 238-240, 244, 246, 248, 251, 382
- alt.Bin() 212, 262
- alt.binding_radio() 214
- alt.binding_range() 251, 253, 257
- @app.callback() 344

## g

GDP 4, 20-22, 25-27, 84
GeoDataFrame 496, 498, 500, 503, 518, 519, 522
geodataset 391-392, 419, 460, 461, 481, 490, 503
geographic coordinates 401, 415, 416, 418, 421, 450, 495
geographic maps 329, 389-479, 481-528
GeoJSON 419, 425, 428, 433, 450-452, 481-484, 486, 487, 489-496, 498, 500-504, 506, 514-520, 522, 523, 525, 527
geojson_sf() 425
GeoJsonPopup() 519
Geojsonsf 419, 425
geom_bar() 31, 33, 34, 46, 48, 86, 89
geom_beeswarm() 130, 131
geom_bin2d() 63-65
geom_boxplot() 100-102, 104, 113, 115, 116, 125, 128, 139, 141, 142
geom_density() 63, 67, 71, 111, 112, 138, 149, 152, 156
geom_density_ridges() 149, 152, 156
geom_density2d() 63, 67, 71
geom_density2d_filled() 63, 67, 71
geom_dotplot() 141, 142, 144
geom_half_violin() 141, 142
geom_hex() 63-65
ggmap 430-433, 435-441, 448
geom_histogram() 59-61, 63
ggmap() 431, 437, 439
geom_hline() 13, 14
ggMarginal() 165-167
geom_image() 445, 447
ggplot 1, 4-19, 21-22, 29-34, 43-49, 51-52, 56, 59-71, 83-91, 100-105, 110-117, 122-131, 138-144, 147-160, 165-170, 173, 178-182, 184, 196, 198-199, 257, 277, 283, 286, 288, 294, 297, 322-323, 396, 399, 408-414, 433, 445-446, 452, 460, 521
geom_jitter() 122-124, 416, 418
geom_label_repel() 13, 14, 416, 418, 445, 447
geom_line() 17-19, 279, 288
geom_point() 5-8, 10, 11, 13, 14, 16-18, 44, 89, 91, 113, 114, 122, 125, 139, 141, 166, 169, 289, 416
geom_polygon() 396, 397, 399, 410
geom_raster() 159
geom_rect() 159
geom_rug() 168, 169
geom_segment() 89, 91
geom_sf() 401, 403, 404, 410, 411, 413, 414, 418, 424, 425, 427, 429, 438, 445, 446
geom_sina() 126, 128, 129
geom_split_violin() 138-141
geom_text() 86, 89, 91
geom_tile() 159, 160
geometry 401, 402, 410-412, 421, 425, 427, 440, 450, 453, 461-466, 482, 490, 495, 496, 498, 500-504, 506, 519, 523, 525
geometry.to_json() 498, 501, 502, 504, 506
geopandas 495-508, 518-520, 523-528
Germany 10, 110, 117, 121, 137, 157, 165, 178
gesture 193, 208, 219, 272, 430, 440
get_height() 94, 95
get_stamenmap() 430, 431, 438
get_width() 95, 96
ggbeeswarm 130, 131
ggExtra 165, 166
ggforce 126
gghalves 141, 142
ggimages 445-447
ggplotly() 5-8, 10-11, 13-14, 17-18, 31, 33-34, 44, 46, 48, 86, 89, 91, 100-102, 104, 111-116, 122, 125-129, 131, 138-142, 149, 152, 159-160, 166, 169, 397, 399, 413
ggrepel 13-14, 416, 445, 447
ggridges 148, 149
ggsave() 142, 144
ggthemes 31, 111, 166
ghostwhite 397, 418, 427, 429, 457, 463, 466, 523, 525
GIS 390, 420, 421
GISCO 400-404, 408
gisco_get_nuts() 401
giscoR 400-404, 408
go.Choroplethmapbox() 489, 492, 494, 498, 500-504, 506
go.Figure() 489, 492, 498, 501, 504
gold 10, 12, 14, 18, 65, 125, 252, 253, 407
Google Font 286, 287, 291, 294, 296
Google Maps 430
go.Scattermapbox() 503, 505
gpd.read_file() 495, 496, 503, 518, 525, 527
grammar of graphics 1, 5, 8, 19, 27, 194, 199, 232, 329, 433, 448
graphical layers 6, 413-419, 440, 493, 500

## 538 索引

green areas 420, 427, 437
grey 50, 14
grid.arrange() 167
gridExtra 166, 167
grid of plots 43
gridspec_kw 170, 173
group 17-19, 30, 31, 35, 113, 214, 219, 244, 282, 323, 324, 372, 396, 469, 527
groupby() 34, 36, 52, 57, 93, 119, 161, 170, 225, 235, 237, 240, 244, 246, 248, 381, 483, 485, 487, 516
group_by() 30, 46, 47, 85, 151, 158, 165, 276, 282, 323-325, 396, 461, 469
groups of bars 31, 35, 36
groups of points 11, 25, 113, 128
guide_legend() 16, 160
guides() 3, 16, 419

hovertemplate 500
hovertext 489, 498, 500, 502, 505-507
HTML 193, 196, 200, 201, 205, 272, 296, 301-303, 322, 331, 339-342, 344, 351, 356, 362, 377-379, 408, 409, 440, 452, 454, 457, 489, 500, 508, 511
HTML 5 380
HTML table 301, 302, 308-315, 365-376, 414, 417
html.Br() 356, 362
html.Div() 341, 344, 351, 352, 355, 356, 365, 370-372, 379
html_element() 310, 312, 314, 417
html.H4() 342
html.Hr() 356, 362, 370, 372
html.Iframe() 379
html.P() 344, 351, 356, 362, 371, 379
html_nodes() 310
html_table() 310, 313, 315, 417
htmltools 440, 443, 448
http service 274
hue 21, 22, 24, 25, 27, 35-37, 50, 51, 54-56, 58, 64, 65, 72, 75, 79, 94, 106, 135, 144, 145, 157, 171, 173, 175, 190, 207, 210
hue_order 24, 145

## h

half-violin plot 137-156
Havre 15-17, 23-25
head() 30, 308, 310, 364, 373, 374, 381, 395, 418, 485, 487
header 110, 287, 307, 308, 310, 313, 315, 342, 348, 415, 417
heatmap 157, 159-163, 178-182, 185-191, 223, 260, 261, 263, 520-522
height_ratios 172, 173
hexadecimal RGB 32
highlighted line 228-230
Himalayan Database 295, 303, 309, 314-316, 323, 326
histogram 49, 59-81, 165-167, 173, 260-265, 334, 336
horizontal orientation 31, 238
hover_data 331, 334, 345, 352, 360, 363, 364, 373, 374, 486-488, 494, 497
hoverinfo 500, 502, 503, 505-507

## i

identifier 273, 275, 276, 289, 297, 298, 322, 342, 344, 351, 356, 361-363, 379, 496
identity 31, 33, 46, 48, 86, 89, 128, 129
id_vars 20, 24, 526
ifelse() 12, 89, 91
iframe 340, 377, 379-382, 511-514
implicit index 498
import 19, 20, 94, 135, 182, 197, 260, 267, 272, 308, 322, 330, 340, 341, 482, 495, 508, 511, 519, 521, 523, 527
independent variable 3

索引 | 539

索引 36, 52, 57, 83, 119, 161, 163, 170, 177, 184, 185, 189, 195, 197, 225, 235, 237, 240, 244, 246, 286, 288, 295, 319, 330, 341, 345, 348, 381, 391, 433, 469, 483, 485, 487, 495, 498, 500, 502, 505–507, 516

联合网格 173–176

联合图 173, 174

JSON 193, 194, 196, 200–201, 322, 419, 523

json.load() 482, 490, 514, 515, 523

Jupyter 134, 205, 339, 340

jupyter-dash 339, 340

JupyterDash() 340

通货膨胀变化 9

inherit.aes 6, 438

内联 186, 189, 301, 308, 339, 356, 361, 362, 377, 378, 380, 416

inner_join() 399, 404

inplace 34, 36, 52, 57, 93, 161, 185, 500

Input() 351, 360, 362, 364, 373, 381

输入元素 272–277, 289, 290, 298–300, 345, 348, 362, 363, 379

inputId 275, 287

inputStyle 362

安装 130, 319–320, 339, 449, 450, 495

interactive() 210

交互式图形 193–194, 201, 204–224, 228–235, 247–256, 260, 377, 379

交互式图例 207–208, 210, 220, 224, 379

相交几何体 460–479

负相关 184

isin() 360, 363, 364, 373, 374, 381

isna() 34, 52, 198, 330, 341, 360, 483, 521, 526

is.na() 30, 45, 279, 282, 461, 469, 470

iso2c 9, 10

ISTAT 391, 398

意大利 29, 59, 71, 278, 304, 356, 392–401, 422, 425, 427

Kde 63, 72, 74

核密度 49, 59–81, 521

kind 49–52, 54, 74, 106, 123, 168, 173, 268, 298, 309, 445, 484

韩国 151, 281

标签 13, 14, 63–65, 89, 91, 158, 165, 172, 287, 308, 356, 369, 378, 406, 407, 416, 418, 445, 447, 486

labelsize 41, 163, 187

labs() 10, 11, 13, 14, 16–18, 32–34, 45, 46, 48, 61, 63, 64, 86, 89, 91, 102, 104, 111, 112, 116, 122, 125, 126, 128, 129, 131, 139–141, 144, 149, 156, 159, 160, 166, 169, 279, 289, 399, 404, 418, 445

lag() 85, 93, 239, 420, 421

延迟 274

纬度 394–396, 406, 410, 411, 416, 422, 426, 428, 429, 460, 461, 495, 503, 504, 508, 521, 523, 525

布局 35, 36, 41, 54, 55, 58, 71, 72, 89, 95, 97, 117, 130, 134, 139, 141, 148, 163, 166, 167, 172, 191, 244, 267–269, 271, 272, 286–288, 295–297, 303, 304, 307, 308, 321, 341–357, 362–365, 369, 371, 373, 374, 379–381, 383, 416, 450, 451, 455, 457, 463, 466, 479, 485, 487–489, 492, 495, 497, 498, 500, 503, 507

JavaScript 205, 286, 309, 431

抖动 121–136, 139, 140, 416

jitter.height 124, 125, 140, 141

jitter.width 124, 125, 140, 141

连接 398, 399, 403, 404, 418, 469, 472, 484, 489, 491, 500, 516–519, 527

leaflet 431–435, 440–445, 447, 448, 451, 452, 457, 470, 473, 479, 508, 514, 522

leaflet() 431–435, 440, 442–445, 447, 448, 451, 452, 457, 470, 473, 479, 508, 514, 522

leaflet.js 431

leaflet.providers 433

legend.legendHandles 189, 191

legend.position 61, 64, 104, 111, 112, 116, 122, 139, 140, 144, 149, 152, 156, 166, 169, 404, 408, 419, 451, 463

legend_set_title() 79, 145, 146

length() 84, 112, 168–170, 219, 470

水平 1, 29, 63, 67, 151, 180, 208, 398, 401, 469, 470, 492

library() 1, 4, 8, 9, 13, 14, 19, 20, 31, 40, 94, 110, 111, 126, 130, 131, 135, 141, 142, 147, 149, 166, 167, 179, 193, 194, 196, 205, 273, 307, 309, 315, 320, 322, 329, 339, 392, 401, 404, 408, 416, 419, 431, 433, 446, 450, 481, 507, 513

浅蓝色 60, 61, 63, 64, 129, 166, 167, 220, 237, 425, 427, 510

浅色主题 16, 21, 86, 89, 131, 283, 284, 361, 377, 382

线性相关分析 184

折线图 3–28, 43, 49, 50, 147–156, 196, 225–236, 242, 244, 277, 280, 282, 283, 325, 326, 334, 335

linetype 14, 18, 19, 288, 289

linewidth 14, 18, 25, 27, 50, 51, 91, 94, 96, 106, 145, 168, 187, 188, 279, 288, 396, 397, 404, 416

列表 13, 54, 71, 96, 105, 122, 138, 151, 159, 161, 205, 207, 212, 273, 275, 287, 313, 323, 340–341, 351, 356, 361–362, 370, 393, 395, 419, 486

list() 16, 151, 166, 167, 282, 287, 301, 361, 362

load_figure_template() 340, 361, 377

loc[] 20, 22, 25

区域设置 105

本地主机 274

对数刻度 75–81

逻辑条件 12, 128, 129, 198, 208, 219, 228, 240, 246, 289, 298, 300, 322, 324, 325, 357, 373, 374, 527

log_scale 78

棒棒糖图 83–97

长格式 15, 20, 21, 23, 24, 115, 116, 122, 140, 149, 152, 159, 189, 260, 330, 525

经度 394–396, 401, 406, 410, 411, 416, 422, 426, 428, 429, 433, 460, 461, 495, 503, 504, 508, 521, 523, 525

低成就 269, 273, 277, 279, 289

Lubridate 16, 44, 45, 60, 61, 63–65, 67, 71, 105, 392, 419

Lxml 340

## m

MacOS 311, 449, 450

magma 37, 50, 51, 220, 226, 228, 229, 231

Magrittr 302

主对角线 186, 187

主岛 393, 395, 399

主面板 297

mainPanel() 321

mako 35–37, 163

mapbound 431

mapbox 487–489, 492–494, 496–498, 503, 507

mapbox_style 487–489, 492, 494, 497, 503, 507

map_data() 395

地图 177–191, 208, 329, 389–479, 481–528

map.scale() 393, 394

maptype 431

边际图 165–168, 170, 172–176, 334, 336

marginal_x 334

marginal_y 334

边距 180, 181, 191

mark_area() 242, 244

mark_bar() 237, 239, 240, 244, 248, 251–253, 256, 262, 321, 382

mark_circle() 198–200, 202, 208, 214, 216, 220, 228, 257, 263, 382, 525

mark.geoshape() 523, 525, 527

mark_line() 225, 226, 228, 229, 231, 234, 242, 244

mark_point() 203, 205, 210, 214, 228, 229, 231, 232

mark_rect() 223, 260, 263

mark_rule() 232, 238

mark_text() 215, 216, 232, 238, 239, 246, 252, 253, 256

mark_tick() 263

标记 3, 10, 17, 25, 198, 205, 210, 231, 232, 257, 334, 445, 447–448, 489, 492, 494, 498, 502, 505–506, 508–511, 514

markerClusterOption() 447, 448

带注释的标记 446

遮罩 187, 188, 194, 345, 352, 360, 363, 364, 373, 374, 381

数学 109–116, 122–130, 138–143, 149, 150, 269, 273

Matplotlib 19–21, 40, 78, 94, 170, 173, 482, 508

矩阵 178–180, 182, 184–189, 301

maxwidth 128, 129

mean() 4, 151, 154, 155, 187, 225–227, 237, 238, 276, 282, 377, 410, 422

中位数 99, 101, 145, 151

melt() 20, 24, 526

墨卡托 393

元数据 195, 406, 422, 450

米兰 29, 30, 34, 44, 45, 52, 59, 100, 101, 407, 418

密尔沃基 15, 23–25, 63

缺失值 12, 30, 179, 198, 280, 330, 444, 460, 461, 469, 483, 521

modelr 4

蒙特马里奥 422, 426–429, 436, 438–440, 451

month() 45, 63–65, 67, 71, 101, 102, 104, 105, 158, 165

珠穆朗玛峰 295, 309, 310

鼠标悬停 205, 210, 212, 228–233, 236, 311

鼠标悬停 210–212

mouseover 210, 229, 231

Mozilla 380, 511

mpl.colors.TwoSlopeNorm() 94, 96

multiInput() 286, 287, 297

多线字符串 286, 287, 297

多页仪表板 272, 303, 307, 365

多页布局 286, 369

多选 220, 223, 248, 249, 286, 287, 297, 355–360

多边形 401–403, 425, 427, 490–491, 495, 503

多边形 440, 460

mutate() 12, 45, 63, 85, 101, 102, 104, 152, 283, 324, 325, 404, 470

## n

NA_character 13

names_from 178

names_prefix 178

names_to 15, 110, 116

Natural Earth 408–410, 413, 414

na.value 12, 13

导航栏 272, 297

n.breaks 64, 67, 71, 418

Ncol 45–48, 63, 65, 67, 71, 102, 104, 148, 167, 289

ne_coastline() 409

ne_countries() 409

ne_download() 408, 413, 416, 417

ne_states() 409–412

负相关 184

街区 72, 74, 79, 450–452, 454

纽约 15, 23–25, 63–71, 392, 481–491, 510

nice.breaks 418

名义 202, 203

non_selected_header 287

正态分布 184

正态性检验 177, 184

np.arange() 191

np.array() 94, 96

np.ones_like() 187, 188

np.triu() 187, 188

ntile() 469, 472

NumPy 19, 20, 197, 330, 340, 482, 508, 523

NUTS 几何体 401

## o

观测值 3, 29, 31, 33, 35, 38, 59, 63–65, 99, 117, 120, 147–149, 178, 180, 412

observe() 166, 289–295, 297–299, 301, 457, 482

observeEvent() 289, 290, 297, 298, 301

OECD 83, 84, 109–113, 116, 121, 126–128, 130, 137, 138, 140, 148, 149, 269, 280

OECD-FAO 84, 86, 89, 91, 95, 97

不透明度 199, 200, 202, 203, 205, 208, 214, 216, 220, 223, 228, 229, 231, 232, 244, 262, 334, 382, 448, 487–489, 492, 494, 497, 498, 502, 505, 506, 514, 517, 519, 521

OpenPolis 425

OpenStreetMap 430, 431, 433, 434, 440, 441, 458, 487, 488, 496, 508, 509

OpenTopoMap 470, 473

或 325

序数 198, 202, 203

异常值 99, 101, 112, 115, 116, 125

outlier.shape 115, 116, 125, 128, 139, 141

output() 5, 271–277, 279, 280, 289, 297, 298, 301, 320–323, 340, 344, 345, 351, 357, 360, 362–364, 373, 379–381

输出元素 272–276, 277, 289, 301, 322, 323, 363, 379

outputId 275–277

过绘图 121–136

override.aes 16

## p

内边距 199, 314, 352, 416, 418, 447

配对 166

宫殿 427, 446, 447

Pandas 19, 20, 37, 197, 226, 330, 340, 370, 482, 484, 495, 500, 508, 523

panel.background 156, 283

panel.grid.major.y 61, 63, 64, 149, 156

patchwork 8, 40, 166, 404

pd.Categorical() 96, 105, 161

pd.concat() 24

pd.cut() 37–39

pd.date_range() 161

481–501, 503, 504, 507–508, 515, 517–519, 522, 523

pd.pivot_table() 161, 163

pd.qcut() 39–41

plotly.express 329, 330, 340, 363, 482, 484–489, 491, 493, 496–498, 508

pd.read_csv() 20, 23, 34, 71, 91, 197, 225, 235, 242, 330, 341, 483, 515, 525

plotly.graph_objects 329

plotly.io 330, 340

pd.read_excel() 117

plotOutput() 277, 279, 280

pd.read_html() 370

图表对齐 165–176

pd.to_datetime() 24, 34, 37, 52, 235, 239, 521

plt.cm.bwr() 94

plt.cm.PiYG() 96

皮尔逊相关矩阵 184

plt.figure() 21, 24, 38, 50, 484, 486

步行区 444, 445

plt.legend() 21, 22, 25, 106

现象 3, 15, 99, 389, 398

plt.rcParams.update() 21, 24, 38

菲尼克斯 15, 17, 24, 25, 63

PHP 309, 314

plt.subplots() 40, 170, 173

图钉标记 445

plt.tight_layout() 35, 36, 71, 72, 95, 97, 117, 134, 163

pio.renderers.default 340

pip 319, 320, 495

plt.xlabel() 24, 25, 35–37, 39, 71–73, 76, 79, 106, 117, 133, 134, 145, 146, 163, 173

管道 10, 302, 322

海盗袭击 195, 235, 237–241, 243–251

plt.xlim() 79

plt.xscale() 78

PISA测试 111, 112, 115, 116, 122, 124, 127–130, 138–142, 149, 151, 273, 274, 277, 283, 294

plt.xticks() 35–37, 39, 95, 106

plt.ylabel() 24, 25, 35–37, 39, 71–73, 76, 79, 106, 117, 133, 134, 145, 146, 163, 173

pivot_longer() 15, 110, 116

pivot_wider() 178

plt.yscale() 76, 79

平面 395, 396, 401, 410, 411, 421, 426, 450, 490

插件 520, 521

plugins.HeatMap() 521

plasma 67, 101, 102, 104, 152, 223, 246

PNG/JPG 200

绘图 6, 8, 10, 43, 47, 65, 67, 166, 216, 224, 238, 243, 280–281, 288, 322, 364, 404, 450, 451–452, 454, 455, 460, 462–466, 489, 521, 525

点图 51

plot() 401, 409

污染物 29–31, 33–39, 45–48, 52, 54–58, 100–104, 106

位置 21, 31, 36, 61, 64, 104, 111–116, 121–125, 128–130, 139–142, 144, 149, 151, 152, 156, 165, 166, 169, 172, 216, 232, 404, 406, 408, 419, 430, 433, 451, 463, 466, 470, 473, 479, 504

position_dodge() 113–116, 122, 125, 139, 141

position_jitterdodge() 124, 125, 140, 141

position_nudge() 142, 144

正相关 184

Positron 430, 433, 440, 442, 443, 492–494, 498

所有权 253, 260, 393

pretty_breaks() 169

print() 83, 110, 177, 193

properties() 199, 202, 203, 216, 219, 220, 226, 228, 229, 232, 238–240, 251–253, 256, 257, 260, 262, 263, 312, 326, 382, 482–486, 488–490, 493, 517, 519, 523, 525, 527

省份 396–400

pull() 320

脉冲星 147, 152, 155

purrr 392, 393

px.bar() 363, 364, 372–374

px.choropleth() 484, 486, 487, 492, 493, 496

px.choropleth_mapbox() 487, 492, 493, 496

px.colors.named.colorscales() 351

px.colors.qualitative 331, 334

px.colors.sequential 331, 363, 364

px.line() 334

px.scatter() 331, 334, 345, 352, 360, 363

py_run_string() 322

PyCharm 339

Pyplot 19, 20, 50, 94, 482, 508

Python 1, 19–28, 34–41, 49–58, 71–81, 91–97, 105–107, 117–120, 131–136, 144–148, 160–163, 170–176, 182–191, 193, 200, 239, 268, 296, 309, 315, 319–320, 322, 329, 331, 339, 341, 344, 356, 370, 377–378, 389–390, 393, 419, 431, 449, 481–528

Python IDE 339

Python解释器 320

## q

分位数 39, 40, 109, 466–472

定量 157, 198, 199, 202, 216, 226, 228, 239, 246, 257, 382

query() 144

## r

R 1, 4–19, 21–22, 23, 29–34, 35, 37, 44–49, 51–52, 56, 57, 59–71, 83–91, 100–105, 106, 110–117, 122–131, 137, 138–144, 148–160, 165–170, 178–182, 184, 268, 272, 276, 299–300, 302, 309, 312–313, 315, 319, 322, 325, 329, 377, 389–479, 495, 522

单选按钮 207, 212–215, 220, 361–363, 365

铁路网 413, 417

火车站 413–418

雨云图 141–144

Ralli Car

值范围 33–34, 37–39, 469

r-color-palettes 31

reactive() 275–276, 279, 282, 289, 295, 298–299, 323–325

响应式操作 274–276, 280, 290, 297, 344, 351, 357, 363, 372

响应式上下文 282, 289, 290, 298, 299, 322, 344

resolve_legend() 216, 219

resolve_scale() 242, 244

reticulate 319–320, 322

reticulate::conda_list() 320

RETICULATE_PYTHON 319, 320

响应式事件 268, 277, 282, 283, 289, 295, 296, 299, 342, 344–345, 357, 362, 371–376

里亚托桥 433, 440, 442

reactiveExpr 276

山脊图 147–156, 280, 282, 283

响应式逻辑 268

rnaturalearth 408, 410, 411, 413

响应式对象 275, 276, 280, 282, 302

道路地图 413, 415, 473, 474

read_csv() 20, 23, 30, 34, 71, 91, 158, 197, 225, 235, 242, 273, 330, 341, 483, 515, 525

火箭 22, 31

啮齿动物 481, 515, 516, 518, 520, 522

read_csv2() 30

罗马 273, 310, 311, 313, 391, 392, 406, 407, 450–453, 455, 457, 458, 460–479, 481

read_excel() 110, 115–117, 398

read_html() 310, 314, 370, 417

read_xlsx() 398

round() 60, 89, 91, 110, 115, 116, 197, 225, 242, 330, 341

读取 15, 44, 109, 110, 115, 116, 140, 141, 143, 149, 152, 154, 196, 269, 273, 282, 302, 322, 420–422, 460, 517, 518, 520

Rprofile 319

r-reticulate 319, 320

Readxl 110

RStudio 274, 286, 299, 308, 310, 320, 452

重新计算 289, 297, 298

地毯图 168–170, 174, 175, 263, 265, 334, 336

矩形形式 157, 159, 161, 162, 179, 182, 184

运行应用 271, 274, 279, 321

区域 149, 225, 226, 228, 229, 231, 235, 389, 392, 393, 395, 396, 398–405, 409, 410, 413, 474

Rvest 309, 310, 313, 415, 416

## S

remove_rownames() 179

save_html() 440, 443, 448

rename() 30, 36, 52, 57, 158, 161, 165, 185, 235, 381

saveWidget() 479

按列缩放 181, 182

rename_axis() 185

按行缩放 180, 182

renderDataTable() 286

scale_color_brewer() 166

渲染 118, 274–276, 286, 289, 290, 301, 320–323, 339, 356, 357, 378

scale_color_manual() 12–14, 18, 122, 126, 128, 129, 131, 139

scale_fill_viridis_b() 11, 17, 18, 31, 46, 48, 67, 71, 101, 102, 104, 149, 152, 399, 404

select() 24, 37, 84, 86, 93, 133, 135, 144, 145, 151, 162, 166, 207, 212–214, 219, 223, 231, 246, 247, 251, 253, 256, 257, 273, 277, 279, 287, 297, 298, 311, 312, 320, 323–325, 357, 361, 363, 401, 409, 413, 420, 461, 469, 515, 521

scale_fill_viridis_d() 11, 17, 18, 31, 46, 48, 67, 71, 101, 102, 104

selected_header 287

scale_fill_viridis_d() 11, 17, 18, 31, 46, 67, 71, 101, 102, 104

selectInput() 273–275, 277, 279, 287, 297

缩放函数 13

选择 207–208, 210, 212–214, 223, 228–229, 231–232, 248, 249, 251–253, 257, 272, 275–277, 280, 282, 286–287, 289, 297, 314, 324, 326, 328, 355–366, 371, 373–375, 379–382, 387, 473, 527

scale_size_binned() 418

scale_x_date() 16, 45

scale_x_discrete() 46, 48, 101, 102

scale_y_continuous() 16, 45, 67, 71, 169

scale_y_discrete() 46, 160

刷选选择 214–221

缩放 112, 179–181, 183

选择器 280, 283, 287, 289, 310, 312–315, 348–355, 357

刻度 1, 3, 5, 33, 47, 55, 56, 75, 78, 84, 94, 101, 102, 120, 169, 171, 189, 208, 210, 219, 242–244, 331, 351, 413

SelectorGadget 313

散点图 3–28, 29, 33, 44, 49–50, 84, 89, 113–114, 116, 121–126, 131, 132, 140, 141, 165–167, 169–171, 175, 188–191, 196–224, 225, 228–229, 231–232, 235, 248, 257, 263, 264, 280, 283, 325, 331–333, 336, 341–342, 351, 357, 361–363, 365–366, 380, 387, 416, 460, 462

服务器逻辑 271, 273–277, 279, 280, 288, 289, 297, 299, 321–323, 325

会话 271, 274, 276, 279, 298, 301

set() 21, 25, 40, 135, 171, 187, 189

set_axis_label() 50, 52, 55, 58, 106, 176

散点图热力图 188–191

set_edgecolor() 191

科学 19, 96, 177, 267–269, 273, 309, 319, 389, 419

set_facecolor() 95, 97

set_title() 21, 75, 79, 145, 146

Scipy 182

setView() 433, 440, 443, 448, 473, 479

滚动 208, 272

sf 400–401, 403, 406, 408–413, 419, 420–423, 425–427, 429, 433–445, 447, 448, 450–454, 460–466, 469, 495, 522

形状 8, 10, 15, 16, 44, 109, 111, 115, 116, 118, 119, 125, 126, 128, 131, 135, 139–142, 166, 203, 223, 289, 326, 389, 392, 418–422, 429, 433, 450–452, 455, 457, 463, 466, 470, 472, 473, 479, 482, 490, 511

size_norm 190

技能调查 109, 110, 121, 137, 148, 149

Skiprows 20

skyblue3 10, 12, 18, 440, 457

石板色 361

shape文件 389, 392, 419–422, 425, 426, 433, 452, 457

slice_max() 324

slice_min() 324

sharex 56

滑块 251–254, 257, 258, 272, 297, 342, 344–346, 349, 351, 352, 357, 360, 362–364, 387

sharey 56

shift() 93, 239

Shiny 268, 271–327, 342, 344, 377

sns.barplot() 34–38, 55, 58, 94–96, 119

shiny 272–273, 320

shinyApp() 271, 274, 279, 307, 321

sns.boxplot() 105, 106, 171

shinydashboard 303–321

sns.catplot() 49, 52, 54, 106

shinythemes 280, 286, 296

sns.clustermap() 182

shinyWidgets 286

show.legend 32–34, 44, 46, 86, 89, 91

sns.color_palette() 37, 40, 72, 74, 135

侧边栏 272, 295–303, 307, 308, 320, 321, 355–365, 369, 371, 379

sns.countplot() 38, 40

sidebarLayout() 296, 321

sns.despine() 120, 145, 146, 172, 173

sidebarMenu() 307

sidebarPanel() 296, 321

sns.displot() 49, 74

相似性 178, 180, 181

sns.diverging_palette() 187–189

简单要素 400, 408–413, 460–479

sns.FacetGrid() 54–56, 58

辛图 121–136, 138

sinaplot() 134, 135

sns.heatmap() 162, 163, 186–188

SITAR 392, 452

sns.histplot() 71–74, 76, 78, 79

大小 10, 11, 13–14, 16–18, 21–22, 24, 25, 38, 44, 46, 49, 61, 64, 73, 86, 89, 91, 111–112, 114–116, 118, 123, 125–126, 129, 131, 133, 139–142, 144, 149, 156, 159–160, 166, 169, 174, 190, 196, 198–203, 205, 208, 216, 220, 223, 228–230, 244, 257, 263, 272, 277, 279, 283, 289, 326, 331, 334, 345, 348, 352, 357, 360, 363, 379, 382, 399, 404, 406–408, 416, 418–419, 438, 447, 450–451, 457, 463, 466, 483, 485, 487, 492, 498, 505, 508, 525

sns.JointGrid() 175

sns.jointplot() 173

sns.lineplot() 25, 27

sns.move_legend() 24, 36, 37, 106

sns.relplot() 49–51, 190

sns.rugplot() 174, 175

sns.scatterplot() 21, 22, 24, 27, 171, 175

sns.set() 21, 25, 52, 54, 58, 94, 96, 106, 163, 170, 173, 182, 187, 189

sns.set_theme() 52, 54, 58, 94, 96, 106, 163, 170, 173, 182

sns.stripplot() 133

sns.swarmplot() 133

## 548 索引

sns.violinplot() 117, 120, 144, 145
solar 365
sort_values() 34, 35, 93, 161, 334, 364, 373, 374, 381, 483, 485, 487, 516, 526
sorted bars 246–247
sp 408–413, 419, 448, 465, 468
sp::plot() 409
spatial data 389–398, 401, 408–413, 419, 460, 462, 508, 522
SpatialPolygonsDataFrame 410, 413
srcDoc 380, 381
St. Mark’s Square 440, 442, 443
st_as_sfc() 439, 453, 454, 457
st_bbox() 439, 453, 454, 457
st_crs() 406, 407, 414, 418, 429, 438, 439, 445, 446, 461
st_geometry() 401, 464, 465
st_intersection() 460, 461
st_read() 420, 421
st_set_crs() 422–425
st_transform() 427, 437–439, 451, 452
Stack Overflow 138
stack() 72, 79, 189, 427, 493, 500
stacked 8, 31, 37, 38, 40, 43, 57, 72, 74, 79–81, 128, 129, 244, 247, 248, 251, 363, 372, 420, 431
stacked bar plot 43, 244–248
stackratio 142, 144
Stamen 430–433, 435, 440, 441, 470, 509–511
standard_scale 182
standardized 179
stat 31, 33, 46, 48, 86, 89, 238, 410
state level 196, 392
static graphic 1, 193, 196–200, 205, 225, 231, 235–239, 267, 326, 329
statistics 1, 4, 60, 63, 99–101, 109, 177, 182, 195, 253, 391, 398, 481, 525
stats 83, 178–181, 195
stats::heatmap() 178–181
Statue of Liberty 510
str() 410
strip plot 51, 122, 131–134
stroke 10, 256, 326, 448, 523, 525
style option 10, 18, 19, 24, 25, 30, 36, 37, 40, 46, 63–65, 94, 95, 124, 126, 127, 140, 162, 168, 190, 198, 200, 242, 280, 281, 283, 284, 286, 303, 326, 352, 355–365, 371, 396, 406, 416, 418, 451, 484, 487, 488, 501, 508, 514, 517, 521
subplot 170, 172
Subway stations 481, 523–528
sum() 30, 34, 36, 46, 47, 52, 57, 158, 161, 165, 170, 226, 228, 237–240, 244, 246, 248, 381, 418
summarize() 30, 46, 47, 151, 158, 165, 276, 282, 323, 324
Superfishel Stone 116
SVG 200
swarm plot 51, 131, 133, 134
Sweden 409–412
switch 142
Symlog 78, 79
symmetric log 78–81
synchronized bar plots 247–251
sys.path.append() 135
Sys.setenv() 320

## t

tab 274, 288–291, 303, 307, 315, 316, 320, 322, 326, 339, 365, 369, 371, 374, 375, 377–379, 382, 383, 387, 452
tab.css 377, 382
tableOutput() 273, 274, 276, 279
tabPanel() 287, 288, 303, 323
tabsetPanel() 286–288, 303
tag 310, 312, 313, 342, 344, 362
teal 175, 239, 244, 248, 344, 348
temperature 4, 15–17, 23–25, 44–45, 50, 51, 59–70, 148, 149
terrain 421, 425, 427, 430–432, 470, 509–511
Thematic 286, 287, 294, 448–460
thematic map 448–460
thematic_shiny() 286
theme() 16, 286, 294
theme_bw() 160, 279
theme_clean() 31, 46, 49, 61, 63, 149, 156, 159
theme_hc() 104, 111, 112, 116, 122, 139, 140, 144, 166, 169
theme_light() 10, 11, 13, 14, 16–18, 33, 45, 64, 86, 89, 100, 102, 131, 152
theme_minimal() 34, 61, 91, 289
theme_void() 396, 397, 399, 401, 404, 419, 424, 425, 427, 429, 431, 438, 439, 445, 446
themeSelector() 280
threshold 12–14, 22, 33, 196, 197, 219, 430
tibble 4, 10, 30, 45, 46, 48, 158, 310, 313, 315, 321, 395, 396, 417, 462, 465, 470
tick_params() 41, 50, 52, 54, 55, 163, 187
tidyverse 4, 169, 272, 273, 309, 313, 320, 392, 415, 419, 450, 469
tile map 430, 431, 433, 435, 440, 442, 447, 488
tiled web map 430, 432–435, 440, 441, 450, 457, 458, 487, 493, 494, 496, 498, 508–510
time series 10, 15, 21, 29, 43, 84, 86, 117, 240
timereg 41
Times Square 511
titlePanel() 271, 273, 277, 321
tm_basemap() 470, 473
tm_borders() 450, 455, 457, 473
tm_dots() 473, 479
tm_fill() 450, 479
tm_layout() 450, 455, 457, 463, 466, 479
tm_polygons() 451, 455, 463, 466, 470, 472, 473
tm_shape() 450, 451, 455, 457, 463, 466, 470, 472, 473, 479
tmap 448–461, 463, 465–467, 469, 470, 473–475, 477, 479
tmap_mode('plot') 451, 455, 463
tmap_mode('view') 451, 455, 457
tmap_options() 451, 457
to_dict() 345
to_list() 161
tolist() 96
Toner 431–433, 440, 470
TopoJSON 425
transform_filter() 215, 216, 232, 246, 248, 251–253, 256, 257, 260, 262, 322, 326, 527
transform_window() 215, 216
transpose 187

## u

unique() 341
united 377
United Kingdom 10, 22
United Nations 195, 197, 329, 330, 341
United States 10, 21, 93, 95–97, 251, 252, 262, 264, 265, 287, 322, 364, 371, 395
univariate analysis 60–63, 71–74
Unsplash 511, 512, 514
update_traces() 334
update_layout() 363, 364, 373, 374, 485, 487–489, 492, 495, 497, 503, 507
updateCheckboxGroupInput() 235, 242, 244, 246, 257, 260, 298, 301, 262–263, 271–273, 275–276, 282, 307, 310, 313, 319, 325, 331, 334, 341–342, 345, 351, 356, 361–362, 366, 369, 379, 401, 404, 408, 410–413, 421, 431, 442, 462, 466, 489, 493, 495, 523, 527
URL 83, 196, 309, 310, 314, 370, 380
US Department of Housing and Urban Development 196, 251, 256, 260
usability 272, 275
user interface 268, 271–274, 276, 277, 280, 286–288, 296, 297, 301, 307, 321, 322
vars() 142
Vega 194, 319, 320, 326
Vega-Lite 194, 319
Vegawidget 319–323
vegawidget::renderVegawidget() 320, 321, 323
vegawidget::vegawidgetOutput() 320, 322, 323
Venice 392, 420–448, 450, 481
view mode 451, 452, 454, 455, 458, 466
villas 452, 454–456
violin plot 51, 109–115, 117–128, 131, 137–142, 144, 145
Viridis 10, 11, 17, 18, 25, 27, 31, 38, 40, 46, 48, 67, 71, 101, 102, 104, 149, 152, 169, 199, 205, 208, 216, 289, 331, 351, 399, 404, 472, 485, 486
virtual column 134, 272
virtual environment 319, 320, 495
virtual grid 272
visual communication 31, 109
vjust 16, 61, 89, 91, 156, 404, 408, 419
vroom 273
vroom() 15, 273
value_name 20, 24
values 3–6, 10–18, 23, 25, 29–31, 33–35, 37–39, 43–44, 46, 48, 59–60, 63, 67, 78, 84–86, 89, 93–94, 96, 105, 115, 118, 120, 122, 125–126, 128–129, 131, 134, 138–141, 144–145, 149, 151, 157–159, 161, 163, 165–166, 172–173, 177–182, 184, 186–187, 197–198, 202, 207, 212, 214–215, 219, 223, 226, 232–233, 239–240, 246, 251–253, 257, 260, 262–263, 275–277, 280, 282, 287, 295, 297–302, 307, 322–326, 330, 331, 334, 341–342, 345, 351–352, 361–364, 370, 372–374, 380, 393–394, 398, 406, 410, 422, 427–428, 447, 450, 460–461, 466, 469, 483–485, 487, 491, 496, 500, 516, 521, 523, 526
values_from 178
values_to 15, 110, 116
var_name 20, 24
variable 3, 5–9, 13, 17–18, 21, 25, 29, 31–39, 43–44, 47–52, 54, 57, 59–60, 63, 67, 71–76, 83–84, 91, 94–95, 99–107, 109, 115, 117–118, 122, 130, 133, 138, 142, 144–145, 149, 157, 166, 168, 170, 174, 177, 184, 196, 198–199, 201–203, 205, 207–208, 213, 215–216, 220, 228

## w

waiver() 64, 67, 71
waterways 421, 425, 427, 429, 438
WDI 9
web browser 274, 310, 339, 378, 380
web scraping 303–321, 323, 365–376, 383, 415, 417
WGS 426, 427, 435, 436, 439, 440, 462, 465
xmax 421, 425, 427, 428, 439, 453, 454, 457, 462, 465
Whisker 99
xmin 421, 422, 425, 427, 428, 439, 453, 454, 457, 462, 465
wide form 159, 161, 163, 178, 184, 197
XML 310, 312–314, 340
widget 207, 251, 283, 286, 287, 295, 297–301, 342, 348, 361, 371, 445, 466
Xparams 166, 167
width_ratios 170
Wikipedia 309, 310, 313, 315, 370–372, 374, 375, 414, 417
Windows 311, 449
World Bank 4, 9, 20, 21
World Geodetic System 406
world map 392, 393, 410, 413, 433
WorldImaginery 433
The World Trade Center 509, 511, 512, 514
wrapper 431

## x

X() 239
xaxis.set_tick_params() 41, 163
xend 89, 91
xlim 79, 171, 173, 176, 413, 414, 418, 429, 439, 445, 446

## y

Y() 226, 228
yaxis.set_label_position() 172
yaxis.tick_right() 172
year() 16, 44, 60–61, 63, 65, 67, 71, 165
yend 89, 91
yintercept 14
ylim 171, 173, 176, 413, 414, 418, 427, 429, 439, 445, 446
ymax 421, 425, 427, 428, 439, 453, 454, 457, 462, 465
ymin 421, 422, 425, 427, 428, 439, 453, 454, 457, 462, 465

## z

zip codes 481, 483, 484, 491, 493, 504, 515, 523
zip() 95, 97

## WILEY 最终用户许可协议

请访问 www.wiley.com/go/eula 获取 Wiley 电子书最终用户许可协议。