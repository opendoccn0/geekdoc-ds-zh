

# AWS 数据科学：端到端、持续 AI 与机器学习流水线构建指南

通过这本实用的书籍，AI和机器学习从业者将学习如何在Amazon Web Services上成功构建和部署数据科学项目。Amazon AI和机器学习技术栈统一了数据科学、数据工程和应用开发，帮助你提升技能。本指南将向你展示如何在云端构建和运行流水线，然后在几分钟内（而非几天）将结果集成到应用程序中。在整本书中，作者Chris Fregly和Antje Barth展示了如何降低成本并提高性能。

-   将Amazon AI和ML技术栈应用于自然语言处理、计算机视觉、欺诈检测、对话设备等真实用例
-   使用自动化机器学习，通过Amazon SageMaker Autopilot实现特定用例子集
-   深入了解基于BERT的NLP用例的完整模型开发生命周期，包括数据摄取、分析、模型训练和部署
-   将所有内容整合成一个可重复的机器学习运维流水线
-   使用Amazon Kinesis和Managed Streaming for Apache Kafka，探索数据流上的实时ML、异常检测和流式分析
-   了解数据科学项目和工作流的安全最佳实践，包括身份和访问管理、认证、授权等

> “哇——这本书将帮助你将数据科学项目从构想一路推进到生产环境。Chris和Antje涵盖了所有重要概念和关键的AWS服务，并提供了大量真实世界示例，助你开启数据科学之旅。”
—Jeff Barr
Amazon Web Services副总裁兼首席布道师

Chris Fregly是Amazon Web Services的AI和机器学习首席开发者布道师，常驻旧金山。他定期在全球各地的AI和机器学习会议上发表演讲，包括O'Reilly AI Superstream系列会议。

Antje Barth是Amazon Web Services的AI和机器学习高级开发者布道师，常驻德国杜塞尔多夫。Antje是Women in Big Data杜塞尔多夫分会的联合创始人，并经常在全球各地的AI和机器学习会议和聚会上发表演讲。她还主持并策划O'Reilly AI Superstream活动的内容。

# 对*AWS上的数据科学*的赞誉

> “哇——这本书将帮助你将数据科学项目从构想一路推进到生产环境。Chris和Antje涵盖了所有重要概念和关键的AWS服务，并提供了大量真实世界示例，助你开启数据科学之旅。”

—Jeff Barr, Amazon Web Services副总裁兼首席布道师

> “很难找到一本全面涵盖模型开发和部署完整端到端流程的书！如果你是ML从业者，这本书是必读之作！”

—Ramine Tinati, Accenture董事总经理/首席数据科学家

> “这本书是构建AWS云上可扩展机器学习解决方案的绝佳资源。它涵盖了模型构建所有方面的最佳实践，包括训练、部署、安全、可解释性和MLOps。”

—Geeta Chauhan, Facebook AI AI/PyTorch合作伙伴工程负责人

> “AWS上为数据科学家和工程师提供的工具格局可能令人眼花缭乱。Chris和Antje为社区提供了一项服务，他们提供了一张地图，从业者可以用它来定位自己，找到完成工作所需的工具，并构建将想法变为现实的新系统。”

—Josh Wills, 《Advanced Analytics with Spark》(O’Reilly)作者

> “成功的数据科学团队知道，数据科学不仅仅是建模，还需要对数据和生产部署采取有纪律的方法。在AWS等主要云平台中，我们拥有大量工具来处理所有这些。从业者将欣赏这本全面、实用的现场指南，它不仅展示了如何应用工具，还说明了何时使用哪些工具。”

—Sean Owen, Databricks首席解决方案架构师

> “据我所知，这是关于AWS上ML最广泛的资源，在广度和深度上无与伦比。虽然ML文献通常侧重于科学，但Antje和Chris深入探讨了在生产环境中服务科学所需的实用架构概念，例如安全、数据工程、监控、CI/CD和成本管理。这本书在科学方面也是最先进的：它介绍了Transformer架构、AutoML、在线学习、蒸馏、编译、贝叶斯模型调优和bandits等高级概念。它的突出之处在于既提供了对服务和概念的业务友好描述，也提供了底层实现技巧和说明。对于在AWS上构建ML系统或希望提升对AWS AI和机器学习技术栈知识的个人和组织来说，这是一本必读之作。”

—Olivier Cruchant, Amazon Web Services首席ML专家解决方案架构师

> “这本书是理解AWS上端到端机器学习工作流细节以及如何在AWS上大规模构建高效运行的机器学习工作负载的绝佳资源。强烈推荐*AWS上的数据科学*给任何在AWS上构建机器学习工作负载的人！”

—Shelbee Eigenbrode, Amazon Web Services AI/ML专家解决方案架构师

> “这本书是深入探索AWS上数据科学的综合资源。作者在理论、讨论和实践示例之间取得了良好平衡，指导读者使用AWS服务实施机器学习应用的所有阶段。这不仅是入门的绝佳资源，也是扩展和保护端到端ML应用的宝贵指南。”

—Sireesha Muppala, PhD, Amazon Web Services AI/ML首席解决方案架构师

> “实施一个健壮的端到端机器学习工作流是一项艰巨的挑战，由于可用的工具和技术范围广泛而变得更加复杂；作者在利用AWS服务的力量指导新手和专家从业者完成这项任务方面做得非常出色。”

—Brent Rabowsky, Amazon Web Services数据科学家

> “使用真实世界的示例，Chris和Antje为在AWS中构建和管理ML和AI应用提供了不可或缺且全面的指导。”
—Dean Wampler, 《Programming Scala》(O’Reilly)作者

> “AWS上的数据科学既令人兴奋又令人望而生畏，因为可用的服务和方法论数量庞大。这本书是欢迎的指南，帮助将机器学习引入AWS平台的生产环境，无论你是想用AWS Lambda还是Amazon SageMaker进行ML。”
—Noah Gift, Duke大学教员及Pragmatic AI Labs创始人

> “AWS上的数据科学深入探讨了AWS上的现代数据科学技术栈。机器学习从业者将了解在ML流水线每个阶段可以利用的服务、开源库和基础设施，以及如何使用MLOps将所有内容整合在一起。这本书是绝佳资源，绝对是任何希望使用AWS提升ML技能的人的必读之作。”
—Kesha Williams, A Cloud Guru

> “随着AWS持续产生爆炸式增长，当今的数据科学从业者需要知道如何在云端运作。本书带领从业者了解基于云的数据科学的关键主题，如SageMaker、AutoML、模型部署和MLOps云安全最佳实践。对于那些希望跟上AWS上机器学习步伐的人来说，这是书架上的必备品。”
—Josh Patterson, 《Kubeflow Operations Guide》(O’Reilly)作者

> “AWS是一个极其强大的工具，是云计算的远见者和领导者。可用服务的多样性可能令人印象深刻，而这正是本书变得重要的地方。Antje和Chris精心打造了一本完整的AWS指南，用于构建符合最佳实践的ML/AI流水线。让自己保持冷静，走向生产环境。”
—Andy Petrella, Kensu首席执行官兼创始人

> “这本书是任何想要学习如何在AWS上组织生产环境数据科学项目的人的必备之书。它涵盖了从研究到生产的整个旅程，并介绍了沿途每个步骤可以使用的AWS工具和服务。”

—Rustem Feyzkhanov，机器学习工程师，Instrumental，亚马逊云科技ML英雄

> “Chris和Antje成功地将所有AWS AI内容浓缩在这本精彩的书中。如果你计划使用AWS构建AI，这本书将从头到尾为你提供全面指导，甚至更多。干得漂亮！”

—Francesco Mosconi，作者兼创始人，Zero to Deep Learning

> “Chris和Antje专业地引导机器学习从业者穿越AWS上托管云服务这一复杂且有时令人不知所措的领域。由于本书作为服务及其交互的综合指南，旨在完成从数据摄取到预测应用的端到端数据科学工作流，你很快会发现它作为重要的快速参考工具，会在你的办公桌上占有一席之地！”

—Benjamin Bengfort，Rotational Labs

> “本书涵盖了用于数据科学的不同AWS工具，以及如何选择正确的工具并使它们协同工作。”

—Holden Karau，作者，《Learning Spark》和《Kubeflow for Machine Learning》（O’Reilly）

> “本书易于阅读，并附有经过测试和良好管理的代码库。我强烈推荐给任何对大规模数据科学、数据工程和机器学习工程感兴趣的人。”

—Shreenidhi Bharadwaj，高级董事总经理，私募股权/风险投资咨询（并购），West Monroe Partners


# 前言

通过这本实用的书籍，人工智能和机器学习从业者将学习如何在Amazon Web Services上成功构建和部署数据科学项目。Amazon AI和ML技术栈统一了数据科学、数据工程和应用程序开发，帮助你提升技能。本指南将向你展示如何在云端构建和运行流水线，然后在几分钟内（而非几天）将结果集成到应用程序中。在整本书中，作者Chris Fregly和Antje Barth展示了如何降低成本并提升性能。

- 将Amazon AI和ML技术栈应用于自然语言处理、计算机视觉、欺诈检测、对话设备等真实用例。
- 使用自动机器学习通过Amazon SageMaker Autopilot实现特定用例子集。
- 深入探讨基于BERT的自然语言处理用例的完整模型开发生命周期，包括数据摄取和分析等。
- 将所有内容整合到可重复的机器学习运维流水线中。
- 使用Amazon Kinesis和Amazon Managed Streaming for Apache Kafka探索实时数据流上的实时机器学习、异常检测和流式分析。
- 了解数据科学项目和工作流的安全最佳实践，包括AWS身份和访问管理、身份验证、授权、数据摄取和分析、模型训练和部署。

# 章节概览

第1章概述了广泛而深入的Amazon AI和ML技术栈，这是一套功能强大且多样化的服务、开源库和基础设施，可用于任何复杂性和规模的数据科学项目。

第2章描述了如何将Amazon AI和ML技术栈应用于推荐、计算机视觉、欺诈检测、自然语言理解、对话设备、认知搜索、客户支持、工业预测性维护、家庭自动化、物联网、医疗保健和量子计算等真实用例。

第3章演示了如何使用自动机器学习通过SageMaker Autopilot实现这些用例的一个特定子集。

第4-9章深入探讨了基于BERT的NLP用例的完整模型开发生命周期，包括使用Amazon SageMaker、Amazon Athena、Amazon Redshift、Amazon EMR、TensorFlow、PyTorch和无服务器Apache Spark进行数据摄取和分析、特征选择和工程、模型训练和调优以及模型部署。

第10章使用SageMaker Pipelines、Kubeflow Pipelines、Apache Airflow、MLflow和TFX将所有内容整合到可重复的MLOps流水线中。

第11章演示了使用Amazon Kinesis和Apache Kafka在实时数据流上进行实时机器学习、异常检测和流式分析。

第12章介绍了数据科学项目和工作流的一整套安全最佳实践，包括IAM、身份验证、授权、网络隔离、静态数据加密、传输中的后量子网络加密、治理和可审计性。

在整本书中，我们提供了在AWS上为数据科学项目降低成本和提升性能的技巧。

# 谁应该阅读本书

本书适用于任何使用数据做出关键业务决策的人。这里的指导将帮助数据分析师、数据科学家、数据工程师、机器学习工程师、研究科学家、应用程序开发人员和DevOps工程师拓宽对现代数据科学技术栈的理解，并在云端提升他们的技能。

Amazon AI和ML技术栈统一了数据科学、数据工程和应用程序开发，帮助用户超越当前角色提升技能。我们展示了如何在云端构建和运行流水线，然后在几分钟内（而非几天）将结果集成到应用程序中。

理想情况下，为了充分利用本书，我们建议读者具备以下知识：

- 对云计算有基本了解
- 具备Python、R、Java/Scala或SQL的基本编程技能
- 熟悉Jupyter Notebook、pandas、NumPy或scikit-learn等数据科学工具

# 其他资源

有许多优秀的作者和资源为本书提供了灵感：

- Aurélien Géron的《使用Scikit-Learn、Keras和TensorFlow进行机器学习实战》是一本很棒的实践指南，教你如何使用Python、scikit-learn和TensorFlow等流行工具构建智能机器学习系统。
- Jeremy Howard和Sylvain Gugger的《使用fastai和PyTorch为程序员打造的深度学习》是使用PyTorch构建深度学习应用的优秀参考，无需博士学位。
- Hannes Hapke和Catherine Nelson的《构建机器学习流水线》是使用TensorFlow和TFX构建自动机器学习流水线的绝佳且易读的参考。
- Eric R. Johnston、Nic Harrigan和Mercedes Gimeno-Segovia的《量子计算机编程》是量子计算机的入门读物，通过易于理解的例子展示了量子优势。
- Micha Gorelick和Ian Ozsvald的《高性能Python》是一本高级参考书，揭示了许多用于分析和优化Python代码以实现高性能数据处理、特征工程和模型训练的宝贵技巧和窍门。
- 《AWS上的数据科学》有一个专门的网站，提供与本书内容相关的高级研讨会、每月网络研讨会、聚会、视频和幻灯片。

# 本书中使用的约定

本书使用以下排版约定：

*斜体*
表示新术语、URL、电子邮件地址、文件名和文件扩展名。

**等宽字体**
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**
显示用户应按字面意思输入的命令或其他文本。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_17_0.png)

此元素表示提示或建议。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_17_1.png)

此元素表示一般说明。

# 使用代码示例

补充材料（代码示例、练习等）可在https://github.com/data-science-on-aws下载。本书中显示的一些代码示例已缩短以突出特定实现。该仓库包含本书未涵盖但对读者有用的其他笔记本。笔记本按书籍章节组织，应易于跟随。

本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在程序和文档中使用它。除非你复制了大部分代码，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发O'Reilly书籍中的示例需要许可。通过引用本书并引用示例代码来回答问题不需要许可。将本书中的大量示例代码纳入产品文档中需要许可。

我们感谢但不要求注明出处。注明出处通常包括书名、作者、出版商和ISBN。例如：“*AWS上的数据科学*，Chris Fregly和Antje Barth著（O'Reilly）。版权所有2021 Antje Barth和Flux Capacitor, LLC，978-1-492-07939-2。”

如果你觉得你对代码示例的使用超出了合理使用或上述许可范围，请随时通过permissions@oreilly.com联系我们。

# O'Reilly 在线学习

四十多年来，*O'Reilly Media* 一直致力于提供技术与商业培训、知识和见解，以帮助企业取得成功。

我们独特的专家与创新者网络，通过书籍、文章以及我们的在线学习平台分享他们的知识和专长。O'Reilly 的在线学习平台为您提供按需访问的直播培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的海量文本和视频资源。欲了解更多信息，请访问 http://oreilly.com。

# 如何联系我们

请将有关本书的意见和问题寄给出版商：

O'Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-998-9938（美国或加拿大）
707-829-0515（国际或本地）
707-829-0104（传真）

我们为本书设有一个网页，列出了勘误、示例以及任何其他信息。您可以通过 https://oreil.ly/data-science-aws 访问此页面。

发送电子邮件至 bookquestions@oreilly.com 以评论或提出有关本书的技术问题。

有关我们书籍和课程的新闻和信息，请访问 http://oreilly.com。

在 Facebook 上找到我们：http://facebook.com/oreilly

在 Twitter 上关注我们：http://twitter.com/oreillymedia

在 YouTube 上观看我们：http://www.youtube.com/oreillymedia

作者们经常在 Twitter 或 LinkedIn 上分享相关的博客文章、会议演讲、幻灯片、聚会邀请和研讨会日期。

在 Twitter 上关注作者：https://twitter.com/cfregly 和 https://twitter.com/anbarth

在 LinkedIn 上找到作者：https://www.linkedin.com/in/cfregly 和 https://www.linkedin.com/in/antje-barth

# 致谢

我们要感谢我们的 O'Reilly 开发编辑 Gary O'Brien，他帮助我们完成了书籍的创作过程，更重要的是，每次聊天都让我们开怀大笑。谢谢你，Gary，允许我们在第 1 章中包含源代码和底层硬件规格！我们还要感谢高级策划编辑 Jessica Haberman，她从最初的书籍提案到最后的页数统计，都提供了关键建议。在提交书籍提案七年之后，您帮助我们提高了标准，使提案得以被接受！特别感谢 O'Reilly 的 Mike Loukides 和 Nicole Taché，在书籍写作过程的早期，你们提供了深思熟虑的建议，包括章节大纲、引言和摘要。

我们要向书籍审阅者致以热烈的感谢，他们不知疲倦地审阅——并反复审阅——本书的每一页。审阅者按名字字母顺序列于此处：Ali Arsanjani、Andy Petrella、Brent Rabowsky、Dean Wampler、Francesco Mosconi、Hannah Marlowe、Hannes Hapke、Josh Patterson、Josh Wills、Liam Morrison、Noah Gift、Ramine Tinati、Robert Monarch、Roy Ben-Alta、Rustem Feyzkhanov、Sean Owen、Shelbee Eigenbrode、Sireesha Muppala、Stefan Natu、Ted Dunning 和 Tim O'Brien。你们深厚的专业知识和详尽的反馈，不仅对本书，而且对我们未来呈现技术内容的方式都具有不可估量的价值。你们帮助我们将这本书从优秀提升到了卓越，我们非常享受与你们所有人在这个项目上的合作。

# Chris

我想将这本书献给我已故的父亲 Thomas Fregly。爸爸：在我 8 岁时，你带回了我的第一台 Apple 电脑，永远地改变了我的生活。你在我 10 岁时帮助我理解了你的大学微积分教材，进一步巩固了我对数学的浓厚兴趣。你教会我如何如饥似渴地阅读、简洁地写作、有效地表达、快速地打字以及尽早地提问。看着你在密歇根湖上搁浅时修理船用发动机，我不断受到启发，去深入理解驱动我软件的硬件。在你位于 *芝加哥太阳时报* 的办公室里走动时，我了解到每个人都有一个有趣的故事，包括前台人员、首席执行官和维修人员。你平等地向每个人问好，询问他们的孩子，倾听他们的故事，并用你自己的有趣故事逗他们笑。小时候牵着你的手在大学校园里散步时，我学会了离开人行道，在草地上开辟自己的道路是没问题的。你说：“别担心，克里斯，他们最终会铺好这条路，因为这显然是从工程楼到食堂的最短路径。”你是对的，爸爸。多年后，我们走在那条新铺好的路上，从食堂买了你最喜欢的饮料——健怡百事可乐。从你身上，我学会了在生活中开辟自己的道路，而不是总是随波逐流。

虽然你没能亲眼看到 Windows 95，但坦白说，你也没错过太多。而且，是的，Mac OS 最终转向了 Linux。在这一点上，你也是对的。

我还要感谢我的合著者 Antje Barth，感谢你许多个深夜和周末的工作，帮助我们完成了这次精彩的书籍写作体验。尽管旧金山和杜塞尔多夫之间有 8-9 小时的时差，你总是随时准备进行虚拟白板会议、最后一刻的源代码改进以及关于牛津逗号的讨论。因为这次经历，我们成为了更好的朋友，没有你，我不可能创作出如此内容丰富且高质量的书。我期待着与你在未来的许多项目中继续合作！

# Antje

我要感谢 Ted Dunning 和 Ellen Friedman，感谢你们成为伟大的导师，并一直鼓励我接受新的挑战。Ted，当我们交谈时，你总是有智慧的话语可以分享，帮助我从不同的角度看待事物，无论是在准备演示比赛时，还是在建议我们如何帮助读者充分利用这本书时。Ellen，我仍然记得当我开始为 O'Reilly Strata 和 AI 会议提交演讲时，你是如何指导我创建引人入胜的会议演讲提案的。直到今天，我都会在想出吸引人的标题上投入额外的思考。不幸的是，O'Reilly 拒绝了我将这本书命名为 *Alexa, Please Train My Model* 的提案。

你们俩都以身作则地说：“帮助女孩们构建她们所能成就的梦想。”出于同样的原因，我想将这本书献给所有梦想或正在追求技术职业的女性和女孩们。只要你们相信自己，就没有什么能阻止你们在这个职业中实现梦想。

在我的职业生涯中，还有许多其他人支持和鼓励过我。我感谢你们所有人。

我还要感谢 Chris，感谢你是一位有趣且富有洞察力的合著者。从一开始，你就坚持最高的标准，推动我深入钻研，并鼓励我保持好奇心，多提问。你帮助我简化代码，清晰地表达我的想法，并最终接受了有争议的牛津逗号！

# 第 1 章

# AWS 数据科学简介

在本章中，我们将讨论在云端构建数据科学项目的好处。我们首先讨论云计算的好处。接下来，我们将描述一个典型的机器学习工作流程，以及将我们的模型和应用程序从原型阶段推向生产阶段所面临的常见挑战。我们简要介绍了在 Amazon Web Services (AWS) 上开发数据科学项目的整体好处，并介绍了模型开发工作流程每个步骤相关的 AWS 服务。我们还将分享架构最佳实践，特别是围绕卓越运营、安全性、可靠性、性能和成本优化方面。

# 云计算的好处

云计算通过互联网按需交付 IT 资源，并采用按使用量付费的定价模式。因此，我们无需购买、拥有和维护自己的数据中心和服务器，而是可以根据需要获取计算能力、存储、数据库和其他服务等技术。类似于我们在家中打开电灯开关时，电力公司会立即送电，云通过点击按钮或调用 API 来按需配置 IT 资源。

> “经验无法压缩”是 Amazon Web Services 首席执行官 Andy Jassy 的一句名言。这句话表达了该公司自 2006 年以来在构建可靠、安全和高性能服务方面的长期经验。

AWS 不断扩展其服务组合，以支持几乎任何云工作负载，包括人工智能和机器学习领域的许多服务和功能。这些 AI 和机器学习服务中，有许多源于亚马逊在过去 20 年中在推荐系统、计算机视觉、语音/文本和神经网络方面的开创性工作。一篇 2003 年题为“Amazon.com Recommendations: Item-to-Item Collaborative Filtering”的论文最近获得了

## 敏捷性

云计算让我们能够按需快速创建资源。这使我们能够快速且频繁地进行实验。也许我们想测试一个新的库来对数据集进行数据质量检查，或者利用最新一代的 GPU 计算资源来加速模型训练。我们可以在几分钟内创建数十、数百甚至数千台服务器来执行这些任务。如果实验失败，我们随时可以释放这些资源，没有任何风险。

## 成本节约

云计算允许我们将资本支出转换为可变支出。我们只需为实际使用的资源付费，无需预先投资可能在几个月内就过时的硬件。如果我们创建计算资源来执行数据质量检查、数据转换或模型训练，我们只需为这些计算资源的使用时间付费。通过利用 Amazon EC2 Spot 实例进行模型训练，我们可以实现进一步的成本节约。Spot 实例让我们能够利用 AWS 云中未使用的 EC2 容量，与按需实例相比，最高可享受 90% 的折扣。预留实例和节省计划允许我们通过预付一定时间的费用来节省资金。

## 弹性

云计算使我们能够根据应用需求自动扩展或缩减资源。假设我们已经将数据科学应用部署到生产环境，并且我们的模型正在提供实时预测。现在，如果我们观察到模型请求出现高峰，我们可以自动扩展模型托管资源。同样，当模型请求数量下降时，我们可以自动缩减资源。无需过度配置资源来处理峰值负载。

## 加速创新

云计算让我们能够更快地创新，因为我们可以专注于开发能够使我们的业务脱颖而出的应用程序，而不是将时间花在管理基础设施这种无差别的繁重工作上。云帮助我们在几秒钟内（而不是几个月）尝试新的算法、框架和硬件。

## 全球部署，分秒必达

云计算让我们能够在几分钟内将数据科学应用部署到全球。在全球经济中，贴近客户至关重要。AWS 有一个区域的概念，这是 AWS 在全球范围内集群数据中心的物理位置。每组逻辑数据中心称为一个*可用区*。每个 AWS 区域由地理区域内多个独立且物理隔离的可用区组成。AWS 区域和可用区的数量在持续增长。

我们可以利用 AWS 区域和可用区的全球覆盖范围，将数据科学应用部署在靠近客户的地方，通过超快的响应时间提高应用性能，并遵守每个区域的数据隐私限制。

## 从原型到生产的平滑过渡

在云中开发数据科学项目的好处之一是从原型到生产的平滑过渡。我们可以在几分钟内从在笔记本中运行模型原型代码，切换到对 PB 级数据进行数据质量检查或分布式模型训练。一旦完成，我们就可以将训练好的模型部署到全球数百万用户，提供实时或批量预测。

原型开发通常在单机开发环境中进行，使用 Jupyter Notebook、NumPy 和 pandas。这种方法对于小型数据集来说效果很好。当扩展到处理大型数据集时，我们将很快超出单机的 CPU 和 RAM 资源。此外，我们可能希望使用 GPU——或多台机器——来加速模型训练。这在单机上通常是不可能的。

当我们想要将模型（或应用程序）部署到生产环境时，下一个挑战就出现了。我们还需要确保我们的应用程序能够处理全球范围内数千或数百万的并发用户。

生产部署通常需要数据科学、数据工程、应用程序开发和 DevOps 等多个团队之间的紧密协作。一旦我们的应用程序成功部署，我们需要持续监控并应对模型推送到生产环境后可能出现的模型性能和数据质量问题。

在云中开发数据科学项目使我们能够将模型从原型平滑过渡到生产，同时无需构建自己的物理基础设施。托管云服务为我们提供了自动化工作流并将模型部署到可扩展且高性能生产环境的工具。

## 数据科学管道和工作流

数据科学管道和工作流涉及许多复杂的、跨学科的和迭代的步骤。让我们以典型的机器学习模型开发工作流为例。我们从数据准备开始，然后进行模型训练和调优。最终，我们将模型（或应用程序）部署到生产环境。这些步骤中的每一个都包含几个子任务，如图 1-1 所示。

![图 1-1。典型的机器学习工作流涉及许多复杂的、跨学科的和迭代的步骤。](img/9bd647f63ec7996208e1a8053ccf3d1a_25_0.png)

如果我们使用 AWS，我们的原始数据很可能已经存储在 Amazon Simple Storage Service (Amazon S3) 中，格式为 CSV、Apache Parquet 或类似格式。我们可以使用 Amazon AI 或自动化机器学习 (AutoML) 服务快速开始训练模型，通过直接指向我们的数据集并单击“训练”按钮来建立基线模型性能。我们将在第 2 章和第 3 章深入探讨 AI 服务和 AutoML。

对于更定制化的机器学习模型——这是本书的主要关注点——我们可以开始手动数据摄取和探索阶段，包括数据分析、数据质量检查、摘要统计、缺失值、分位数计算、数据偏斜分析、相关性分析等。我们将在第 4 章和第 5 章深入探讨数据摄取和探索。

然后我们应该定义机器学习问题类型——回归、分类、聚类等。一旦确定了问题类型，我们就可以选择最适合解决给定问题的机器学习算法。根据我们选择的算法，我们需要选择数据的一个子集来训练、验证和测试我们的模型。我们的原始数据通常需要转换为数学向量，以实现数值优化和模型训练。例如，我们可能决定将分类列转换为独热编码向量，或将基于文本的列转换为词嵌入向量。在将原始数据的一个子集转换为特征后，我们应该将特征拆分为训练、验证和测试特征集，为模型训练、调优和测试做准备。我们将在第 5 章和第 6 章深入探讨特征选择和转换。

在模型训练阶段，我们选择一个算法，并使用我们的训练特征集训练模型，以验证我们的模型代码和算法是否适合解决给定问题。我们将在第 7 章深入探讨模型训练。

在模型调优阶段，我们调整算法超参数，并根据验证特征集评估模型性能。我们重复这些步骤——根据需要添加更多数据或更改超参数——直到模型在测试特征集上达到预期结果。在将模型推送到生产环境之前，这些结果应符合我们的业务目标。我们将在第 8 章深入探讨超参数调优。

最后阶段——从原型到生产——通常对数据科学家和机器学习从业者来说是最大的挑战。我们将在第 9 章深入探讨模型部署。

在第 10 章，我们将所有内容整合到一个自动化管道中。在第 11 章，我们对流数据执行数据分析和机器学习。第 12 章总结了在云中保护数据科学的最佳实践。

一旦我们构建了机器学习工作流的每个单独步骤，我们就可以开始将这些步骤自动化为一个单一的、可重复的机器学习管道。当新数据进入 S3 时，我们的管道会使用最新数据重新运行，并将最新模型推送到生产环境以服务我们的应用程序。有几种工作流编排工具和 AWS 服务可以帮助我们构建自动化机器学习管道。

### Amazon SageMaker Pipelines

Amazon SageMaker Pipelines 是在 Amazon SageMaker 上实现 AI 和机器学习管道的标准、功能齐全且最完整的方式。SageMaker Pipelines 与 SageMaker Feature Store、SageMaker Data Wrangler、SageMaker Processing Jobs、SageMaker Training Jobs、SageMaker Hyper-Parameter Tuning Jobs、SageMaker Model Registry、SageMaker Batch Transform 和 SageMaker Model Endpoints 集成，我们将在本书中讨论这些内容。我们将在第 10 章深入探讨托管的 SageMaker Pipelines，并讨论如何使用 AWS Step Functions、Kubeflow Pipelines、Apache Airflow、MLflow、TFX 和人在回路工作流构建管道。

### AWS Step Functions Data Science SDK

Step Functions 是一项托管的 AWS 服务，是构建复杂工作流的绝佳选择，无需构建和维护我们自己的基础设施。我们可以使用 Step Functions Data Science SDK 从 Python 构建机器学习管道。环境，例如 Jupyter Notebook。我们将在第 10 章深入探讨用于机器学习的托管 Step Functions。

## Kubeflow Pipelines

Kubeflow 是一个相对较新的、基于 Kubernetes 构建的生态系统，其中包含一个名为 *Kubeflow Pipelines* 的编排子系统。借助 Kubeflow，我们可以重启失败的流水线、调度流水线运行、分析训练指标并跟踪流水线血缘。我们将在第 10 章深入探讨如何在 Amazon Elastic Kubernetes Service (Amazon EKS) 上管理 Kubeflow 集群。

## AWS 上的 Apache Airflow 托管工作流

Apache Airflow 是一个非常成熟且流行的选择，主要用于编排数据工程和提取-转换-加载 (ETL) 流水线。我们可以使用 Airflow 将工作流编写为任务的有向无环图。Airflow 调度器在遵循指定依赖关系的同时，在一系列工作节点上执行我们的任务。我们可以通过 Airflow 用户界面可视化生产环境中运行的流水线、监控进度并在需要时进行故障排除。我们将在第 10 章深入探讨 Amazon Managed Workflows for Apache Airflow (Amazon MWAA)。

## MLflow

MLflow 是一个开源项目，最初专注于实验跟踪，但现在支持称为 *MLflow Workflows* 的流水线。我们也可以使用 MLflow 来跟踪使用 Kubeflow 和 Apache Airflow 工作流的实验。然而，MLflow 要求我们构建并维护自己的 Amazon EC2 或 Amazon EKS 集群。我们将在第 10 章更详细地讨论 MLflow。

## TensorFlow Extended

TensorFlow Extended (TFX) 是一个开源 Python 库集合，用于在 AWS Step Functions、Kubeflow Pipelines、Apache Airflow 或 MLflow 等流水线编排器中。TFX 专用于 TensorFlow，并依赖另一个开源项目 Apache Beam 来扩展到单个处理节点之外。我们将在第 10 章更详细地讨论 TFX。

## 人在回路工作流

虽然人工智能和机器学习服务让我们的生活更轻松，但人类远未过时。事实上，“人在回路”的概念已成为许多 AI/ML 工作流的重要基石。人类为生产中敏感和受监管的模型提供重要的质量保证。

Amazon Augmented AI (Amazon A2I) 是一项完全托管的服务，用于开发人在回路工作流，包括一个简洁的用户界面、基于角色的 AWS Identity and Access Management (IAM) 访问控制以及使用 S3 的可扩展数据存储。Amazon A2I 与许多 Amazon 服务集成，包括用于内容审核的 Amazon Rekognition 和用于表单数据提取的 Amazon Textract。我们还可以将 Amazon A2I 与 Amazon SageMaker 和任何自定义 ML 模型一起使用。我们将在第 10 章深入探讨人在回路工作流。

## MLOps 最佳实践

机器学习操作 (MLOps) 领域在过去十年中兴起，用于描述运行 AI 和机器学习等“软件加数据”系统所面临的独特挑战。借助 MLOps，我们正在开发用于自动化模型训练、模型托管和流水线监控的端到端架构。从一开始就使用完整的 MLOps 策略，我们正在积累专业知识、减少人为错误、降低项目风险，并腾出时间专注于困难的数据科学挑战。

我们已经看到 MLOps 经历了三个不同的成熟阶段：

- *MLOps v1.0*：手动构建、训练、调优和部署模型
- *MLOps v2.0*：手动构建和编排模型流水线
- *MLOps v3.0*：当新数据到达或代码发生确定性触发器（如 GitOps）变化时自动运行流水线，或者当模型性能开始因统计触发器（如漂移、偏差和可解释性分歧）而下降时自动运行流水线

AWS 和 Amazon SageMaker Pipelines 支持完整的 MLOps 策略，包括使用确定性 GitOps 触发器以及数据漂移、模型偏差和可解释性分歧等统计触发器进行自动流水线重训练。我们将在第 5、6、7 和 9 章深入探讨统计漂移、偏差和可解释性。我们将在第 10 章使用各种流水线编排和自动化选项（包括 SageMaker Pipelines、AWS Step Functions、Apache Airflow、Kubeflow 以及其他选项（包括人在回路工作流））来实施持续和自动化的流水线。现在，让我们回顾一些关于 MLOps 卓越运营、安全性、可靠性、性能效率和成本优化的最佳实践。

## 卓越运营

以下是一些特定于机器学习的最佳实践，可帮助我们在云端构建成功的数据科学项目：

*数据质量检查*：由于我们所有的 ML 项目都始于数据，请确保能够访问高质量的数据集并实施可重复的数据质量检查。数据质量差会导致许多项目失败。在流水线早期就提前解决这些问题。

*从简单开始并重用现有解决方案*：从最简单的解决方案开始，因为如果不需要，就没有必要重新发明轮子。很可能有现成的 AI 服务可以解决我们的任务。利用 Amazon SageMaker 等托管服务，这些服务内置了许多算法和预训练模型。

*定义模型性能指标*：将模型性能指标映射到业务目标，并持续监控这些指标。我们应该制定一个策略，在性能下降时触发模型失效并重新训练模型。

*跟踪并对所有内容进行版本控制*：通过实验和血缘跟踪来跟踪模型开发。我们还应该对数据集、特征转换代码、超参数和训练好的模型进行版本控制。

*为模型训练和模型服务选择合适的硬件*：在许多情况下，模型训练的基础设施需求与模型预测服务不同。为每个阶段选择合适的资源。

*持续监控已部署的模型*：检测数据漂移和模型漂移——并采取适当的措施，例如重新训练模型。

*自动化机器学习工作流*：构建一致、自动化的流水线，以减少人为错误并腾出时间专注于困难问题。流水线可以包括人工审批步骤，以便在将模型推送到生产环境之前进行审批。

## 安全性

安全性和合规性是 AWS 和客户之间的共同责任。AWS 确保云“本身”的安全，而客户负责云“中”的安全性。

在云端构建安全的数据科学项目时，最常见的安全考虑涉及访问管理、计算和网络隔离、加密、治理和可审计性领域。

我们需要围绕数据具备深度的安全性和访问控制能力。我们应该限制对数据标注任务、数据处理脚本、模型、推理端点和批量预测任务的访问。

我们还应该实施数据治理策略，确保数据集的完整性、安全性和可用性。实施并强制执行数据血缘，监控和跟踪应用于训练数据的数据转换。确保数据在静态和传输中都已加密。此外，我们应在需要时强制执行法规合规性。

我们将在第 12 章更详细地讨论在 AWS 上构建安全的数据科学和机器学习应用程序的最佳实践。

## 可靠性

可靠性是指系统从基础设施或服务中断中恢复、动态获取计算资源以满足需求以及缓解错误配置或瞬态网络问题等中断的能力。

我们应该自动化训练数据的变更跟踪和版本控制。这样，在发生故障时，我们可以重新创建模型的精确版本。我们将构建一次，并使用模型工件在多个 AWS 账户和环境中部署模型。

## 性能效率

*性能效率*是指高效利用计算资源以满足需求，以及如何在需求变化和技术发展时保持这种效率。

我们应该为机器学习工作负载选择正确的计算资源。例如，我们可以利用基于 GPU 的实例，通过更大的队列深度、更高的算术逻辑单元和增加的寄存器数量来更高效地训练深度学习模型。

了解模型的延迟和网络带宽性能需求，并在需要时将每个模型部署到更靠近客户的位置。在某些情况下，我们可能希望将模型“部署在边缘”以提高性能或遵守数据隐私法规。“部署在边缘”是指在设备本身上运行模型以在本地运行预测。我们还希望持续监控模型的关键性能指标，以便尽早发现性能偏差。

## 成本优化

我们可以通过利用不同的 Amazon EC2 实例定价选项来优化成本。例如，Savings Plans 相比按需实例价格提供显著的节省，以承诺在特定时间内使用特定计算量为交换。节省计划非常适合已知/稳定状态的工作负载，例如稳定的推理工作负载。

对于按需实例，我们根据运行的实例类型按小时或秒支付计算能力费用。按需实例最适合新的或有状态的突发性工作负载，例如短期模型训练任务。

最后，Amazon EC2 Spot 实例允许我们以按需价格最高 90% 的折扣请求闲置的 Amazon EC2 计算能力。Spot 实例可以覆盖灵活、容错的工作负载，例如对时间不敏感的模型训练任务。图 1-2 展示了节省计划、按需实例和 Spot 实例的组合方式。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_31_0.png)

对于许多托管服务，我们可以受益于“按使用量付费”的模式。例如，使用 Amazon SageMaker，我们只需为模型训练或自动模型调优运行的时间付费。使用较小的数据集开始开发模型，以便更快速、更经济地进行迭代。一旦我们有了一个性能良好的模型，就可以扩展到使用完整数据集进行训练。另一个重要方面是为模型训练和模型托管实例选择合适的规格。

很多时候，模型训练受益于 GPU 加速，但模型推理可能不需要相同的加速。事实上，大多数机器学习工作负载实际上是预测。虽然模型可能需要数小时或数天来训练，但部署的模型很可能每天 24 小时、每周 7 天在数千台预测服务器上运行，为数百万客户提供服务。我们应该根据用例决定是需要 24 × 7 的实时端点，还是在晚上使用 Spot 实例进行批量转换。

## Amazon AI 服务与 Amazon SageMaker AutoML

我们知道数据科学项目涉及许多复杂、多学科和迭代的步骤。我们需要一个机器学习开发环境，它既能支持模型原型设计阶段，又能平滑过渡到为生产环境准备模型。我们可能希望尝试各种机器学习框架和算法，并开发自定义的模型训练和推理代码。

其他时候，我们可能只想使用现成的预训练模型来解决简单任务。或者我们可能希望利用 AutoML 技术为项目创建第一个基线。AWS 为每种场景提供了广泛的服务和功能。图 1-3 展示了完整的 Amazon AI 和机器学习堆栈，包括 AI 服务和用于 AutoML 的 Amazon SageMaker Autopilot。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_32_0.png)

## Amazon AI 服务

对于许多常见用例，例如个性化产品推荐、内容审核或需求预测，我们也可以使用 Amazon 的托管 AI 服务，并可选择在我们的自定义数据集上进行微调。我们可以通过简单的 API 调用将这些“一键式”AI 服务集成到我们的应用程序中，几乎不需要（有时完全不需要）机器学习经验。

完全托管的 AWS AI 服务是使用简单 API 调用为我们的应用程序添加智能的最快、最简单的方式。AI 服务提供预训练或自动训练的机器学习模型，用于图像和视频分析、高级文本和文档分析、个性化推荐或需求预测。

AI 服务包括用于自然语言处理的 Amazon Comprehend、用于计算机视觉的 Amazon Rekognition、用于生成产品推荐的 Amazon Personalize、用于需求预测的 Amazon Forecast 以及用于自动化源代码审查的 Amazon CodeGuru。

## 使用 SageMaker Autopilot 进行 AutoML

在另一种场景中，我们可能希望为简单且众所周知的机器学习问题自动化数据分析、数据准备和模型训练的重复性步骤。这有助于我们将时间集中在更复杂的用例上。AWS 在 Amazon SageMaker 服务中提供了 AutoML。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_33_0.png)

AutoML 不仅限于 SageMaker。许多 Amazon AI 服务都执行 AutoML，以为给定数据集找到最佳模型和超参数。

“AutoML”通常指的是自动化我们之前描述的模型开发工作流的典型步骤。Amazon SageMaker Autopilot 是一项完全托管的服务，它将 AutoML 技术应用于我们的数据集。

SageMaker Autopilot 首先分析我们的表格数据，识别机器学习问题类型（即回归、分类），并选择算法（即 XGBoost）来解决问题。它还创建所需的数据转换代码，以预处理数据用于模型训练。然后，Autopilot 创建多个多样化的机器学习模型候选管道，代表数据转换和所选算法的变体。它在特征工程步骤中应用数据转换，然后训练和调整每个模型候选。结果是根据定义的客观指标（如验证准确率）对模型候选进行排序的列表（排行榜）。

SageMaker Autopilot 是透明 AutoML 的一个例子。Autopilot 不仅与我们共享数据转换代码，还生成额外的 Jupyter 笔记本，记录数据分析步骤和模型候选管道的结果，以重现模型训练。

我们可以在许多场景中利用 SageMaker Autopilot。我们可以赋能组织中更多的人构建模型，例如可能具有有限机器学习经验的软件开发人员。我们可以为简单易解的机器学习问题自动化模型创建，并将时间集中在新的、复杂的用例上。我们可以自动化数据分析和数据准备的初始步骤，然后将结果作为基线，应用我们的领域知识和经验来调整和进一步改进模型。Autopilot 生成的模型指标也为我们提供了使用给定数据集可实现的模型质量的良好基线。我们将在第 3 章深入探讨 SageMaker Autopilot。

## AWS 中的数据摄取、探索和准备

我们将在第 4、5 和 6 章分别介绍数据摄取、探索和准备。但现在，让我们讨论模型开发工作流的这一部分，以了解在每个步骤中可以利用哪些 AWS 服务和开源工具。

### 使用 Amazon S3 和 AWS Lake Formation 进行数据摄取和数据湖构建

一切都始于数据。如果我们回顾近几十年来的一个持续趋势，那就是数据的持续爆炸式增长。数据呈指数级增长，并且日益多样化。如今，业务成功通常与公司快速从数据中提取价值的能力密切相关。现在有越来越多的人、团队和应用程序需要访问和分析数据。这就是为什么许多公司正在转向高度可扩展、可用、安全和灵活的数据存储，通常称为数据湖。

数据湖是一个集中且安全的存储库，使我们能够以任何规模存储、治理、发现和共享数据。通过数据湖，我们可以高效地运行任何类型的分析，并使用多种 AWS 服务，而无需转换或移动数据。

数据湖可以包含结构化关系数据以及半结构化和非结构化数据。我们甚至可以摄取实时数据。数据湖使数据科学和机器学习团队能够访问大型且多样化的数据集，以训练和部署更准确的模型。

Amazon Simple Storage Service (Amazon S3) 是一种对象存储，旨在以任何格式从任何地方存储和检索任意数量的数据。我们可以使用精细的访问控制来组织数据，以满足我们的业务和合规要求。我们将在第 12 章深入讨论安全性。Amazon S3 的设计持久性为 99.999999999%（11 个 9），并提供强读写一致性。S3 是 AWS 中数据湖的热门选择。

我们可以利用 AWS Lake Formation 服务来创建我们的数据湖。该服务有助于从数据库和对象存储中收集和编目数据。Lake Formation 不仅移动我们的数据，还使用机器学习算法清理、分类和保护对敏感数据的访问。

我们可以利用 AWS Glue 自动发现和分析新数据。AWS Glue 是一个可扩展的无服务器数据目录和数据准备服务。该服务包含一个 ETL 引擎、一个兼容 Apache Hive 的数据目录服务，以及一个数据转换和分析服务。我们可以构建数据爬虫来定期检测和编目新数据。AWS Glue DataBrew 是一项具有易于使用的用户界面的服务，它简化了数据摄取、分析、可视化和转换。

## 使用 Amazon Athena、Amazon Redshift 和 Amazon QuickSight 进行数据分析

在开始开发任何机器学习模型之前，我们需要理解数据。在数据分析步骤中，我们探索数据、收集统计信息、检查缺失值、计算分位数并识别数据相关性。

有时我们只想快速分析开发环境中的可用数据，并原型化一些初始模型代码。也许我们只是想快速尝试一种新算法。我们称之为“临时”探索和原型化，在此过程中我们查询部分数据，以初步了解针对当前特定机器学习问题的数据模式和数据质量。然后我们开发模型代码并确保其功能正确。这种临时探索和原型化可以从 SageMaker Studio、AWS Glue DataBrew 和 SageMaker Data Wrangler 等开发环境中进行。

Amazon SageMaker 为我们提供了一个托管的 Jupyter 环境以及一个集成开发环境 SageMaker Studio。我们可以直接在笔记本环境中使用 pandas 等工具开始分析数据集，pandas 是一个流行的 Python 开源数据分析和操作工具。请注意，pandas 使用内存数据结构（DataFrames）来保存和操作数据。由于许多开发环境的内存资源有限，我们需要谨慎地将多少数据加载到 pandas DataFrames 中。

对于笔记本中的数据可视化，我们可以利用 Matplotlib 和 Seaborn 等流行的开源库。Matplotlib 让我们可以在 Python 中创建静态、动画和交互式可视化。Seaborn 建立在 Matplotlib 之上，并增加了对额外统计图形的支持——以及一个更易于使用的编程模型。这两个数据可视化库都与 pandas 数据结构紧密集成。

开源的 AWS Data Wrangler 库将 pandas 的功能扩展到 AWS。AWS Data Wrangler 将 pandas DataFrames 与 Amazon S3、AWS Glue、Amazon Athena 和 Amazon Redshift 等 AWS 服务连接起来。

AWS Data Wrangler 提供了优化的 Python 函数来执行常见的 ETL 任务，以便在数据湖、数据仓库和数据库之间加载和卸载数据。使用 `pip install awswrangler` 安装 AWS Data Wrangler 并导入后，我们可以直接将数据集从 S3 读取到 pandas DataFrame 中，如下所示：

```python
import awswrangler as wr

# Retrieve the data directly from Amazon S3
df = wr.s3.read_parquet("s3://<BUCKET>/<DATASET>/")
```

AWS Data Wrangler 还提供了额外的内存优化，例如分块读取数据。如果我们需要查询大型数据集，这特别有用。启用分块后，AWS Data Wrangler 会将路径中的每个数据集文件作为单独的 pandas DataFrame 读取并返回。我们还可以设置块大小，以返回行数等于我们定义为块大小的数值的 DataFrame。有关完整功能列表，请查看[文档](https://docs.aws-sdk.com/)。我们将在第 5 章深入探讨 AWS Data Wrangler。

我们可以利用 Amazon Athena 等托管服务，从笔记本中对 S3 中的数据运行交互式 SQL 查询。Amazon Athena 是一个托管的、无服务器的、动态可扩展的分布式 SQL 查询引擎，旨在对超大型数据集进行快速并行查询。Athena 基于流行的开源查询引擎 Presto，无需维护。使用 Athena，我们只需为我们运行的查询付费。并且我们可以直接在 S3 数据湖中以原始形式查询数据，无需额外的转换。

Amazon Athena 还利用 AWS Glue Data Catalog 服务来存储和检索我们 SQL 查询所需的模式元数据。当我们定义 Athena 数据库和表时，我们指向 S3 中的数据位置。然后 Athena 将此表到 S3 的映射存储在 AWS Glue Data Catalog 中。我们可以使用流行的开源库 PyAthena，从我们基于 Python 的笔记本和脚本中查询 Athena。我们将在第 4 章和第 5 章深入探讨 Athena、AWS Glue Data Catalog 和 PyAthena。

Amazon Redshift 是一个完全托管的云数据仓库服务，允许我们对 PB 级的结构化数据运行复杂的分析查询。我们的查询在多个节点上进行分发和并行化。与优化为按行存储数据并主要服务于事务性应用程序的关系数据库不同，Amazon Redshift 实现了列式数据存储，这针对分析应用程序进行了优化，在这些应用程序中，我们主要关注这些列的汇总统计信息。

Amazon Redshift 还包括 Amazon Redshift Spectrum，它允许我们直接从 Amazon Redshift 对 Amazon S3 数据湖中 EB 级的非结构化数据执行 SQL 查询，而无需物理移动数据。Amazon Redshift Spectrum 根据接收到的数据量自动扩展所需的计算资源，因此无论数据大小如何，对 Amazon S3 的查询都能快速运行。

如果我们需要创建数据的仪表板式可视化，我们可以利用 Amazon QuickSight。QuickSight 是一个易于使用的无服务器业务分析服务，可快速构建强大的可视化。我们可以创建交互式仪表板和报告，并通过浏览器或移动设备与同事安全共享。QuickSight 已经包含了一个广泛的可视化、图表和表格库。

QuickSight 实现了机器学习和自然语言功能，帮助我们从数据中获得更深入的见解。使用 ML Insights，我们可以发现数据中隐藏的趋势和异常值。该功能还使任何人都可以运行假设分析和预测，无需任何机器学习经验。我们还可以通过将 QuickSight 连接到我们在 Amazon SageMaker 中构建的机器学习模型来构建预测性仪表板。

## 使用 AWS Deequ 和 SageMaker 处理作业评估数据质量

我们需要高质量的数据来构建高质量的模型。在创建训练数据集之前，我们希望确保我们的数据满足某些质量约束。在软件开发中，我们运行单元测试以确保我们的代码符合设计和质量标准，并按预期运行。类似地，我们可以在数据集上运行单元测试，以确保数据符合我们的质量期望。

AWS Deequ 是一个建立在 Apache Spark 之上的开源库，它允许我们为数据定义单元测试并测量大型数据集中的数据质量。使用 Deequ 单元测试，我们可以在数据用于模型训练之前尽早发现异常和错误。Deequ 旨在处理非常大的数据集（数十亿行）。这个开源库支持表格数据，即 CSV 文件、数据库表、日志或扁平化的 JSON 文件。任何我们可以放入 Spark DataFrame 的内容，都可以用 Deequ 进行验证。

在后面的示例中，我们将利用 Deequ 对我们的示例数据集实施数据质量检查。我们将利用 SageMaker Processing Jobs 对 Apache Spark 的支持来大规模运行我们的 Deequ 单元测试。在这种设置中，我们不需要自己配置任何 Apache Spark 集群，因为 SageMaker Processing 为我们处理了繁重的工作。我们可以将其视为“无服务器” Apache Spark。一旦我们拥有了高质量的数据，我们现在就可以创建我们的训练数据集。

## 使用 SageMaker Ground Truth 标记训练数据

许多数据科学项目实施监督学习。在监督学习中，我们的模型通过示例学习。我们首先需要收集和评估，然后提供准确的标签。如果存在错误的标签，我们的机器学习模型将会学习从错误示例中学习。这最终会导致预测不准确。SageMaker Ground Truth 帮助我们高效且准确地标注存储在 Amazon S3 中的数据。SageMaker Ground Truth 结合了自动化和人工数据标注。

SageMaker Ground Truth 为常见的数据标注任务提供了预构建的工作流和界面。我们定义标注任务，并将标注作业分配给通过 Amazon Mechanical Turk 的公共众包团队或私有众包团队（例如我们的同事）。我们还可以利用 AWS Marketplace 上列出的第三方数据标注服务提供商，这些提供商已经过 Amazon 的预审。

SageMaker Ground Truth 为预构建的工作流实现了主动学习技术。它创建一个模型，根据人工标注的标签自动标注一部分数据子集。随着模型不断从人工标注中学习，准确性会提高，需要发送给人工标注的数据量也会减少。随着时间的推移和数据的积累，SageMaker Ground Truth 的主动学习模型能够提供高质量的自动标注，从而降低整体标注成本。我们将在第 10 章深入探讨 SageMaker Ground Truth。

## 使用 AWS Glue DataBrew、SageMaker Data Wrangler 和 SageMaker Processing Jobs 进行数据转换

现在让我们转向数据转换。我们假设数据已存储在 S3 数据湖或 S3 存储桶中。通过数据分析，我们已经对数据集有了扎实的理解。下一步是为模型训练准备数据。

数据转换可能包括删除或合并数据集中的数据。我们可能需要将文本数据转换为词嵌入，以便用于自然语言模型。或者，我们可能需要将数据从数值表示转换为文本表示，反之亦然。有许多 AWS 服务可以帮助我们实现这一点。

AWS Glue DataBrew 是一款可视化的数据分析和准备工具。凭借 250 种内置转换，DataBrew 可以检测异常、在标准格式之间转换数据，并修复无效或缺失的值。DataBrew 可以分析我们的数据、计算汇总统计信息并可视化列之间的相关性。

我们还可以使用 Amazon SageMaker Data Wrangler 大规模开发自定义数据转换。SageMaker Data Wrangler 提供低代码、UI 驱动的数据转换。我们可以从各种来源读取数据，包括 Amazon S3、Athena、Amazon Redshift 和 AWS Lake Formation。SageMaker Data Wrangler 附带了与 AWS DataBrew 类似的预配置数据转换，用于转换列类型、执行独热编码和处理文本字段。SageMaker Data Wrangler 支持使用 Apache Spark 的自定义用户定义函数，甚至可以生成包括 Python 脚本和 SageMaker Processing Jobs 在内的代码。

SageMaker Processing Jobs 让我们能够运行自定义数据处理代码，用于跨 S3 中的数据进行数据转换、数据验证或模型评估。配置 SageMaker Processing Job 时，我们定义所需的资源，包括实例类型和实例数量。SageMaker 获取我们的自定义代码，从 Amazon S3 复制数据，然后拉取一个 Docker 容器来执行处理步骤。

SageMaker 提供了预构建的容器镜像，用于运行基于 Apache Spark 和 scikit-learn 的数据处理。如果需要，我们也可以提供自定义容器镜像。SageMaker 随后会启动我们指定的集群资源，并在作业完成后终止它们。作业完成后，处理结果会写回 Amazon S3 存储桶。

## 使用 Amazon SageMaker 进行模型训练和调优

让我们更详细地讨论模型开发工作流中的模型训练和调优步骤，并了解我们可以利用哪些 AWS 服务和开源工具。

### 使用 SageMaker Training 和 Experiments 训练模型

Amazon SageMaker Training Jobs 提供了大量功能来支持我们的模型训练。我们可以使用 SageMaker Experiments 来组织、跟踪和评估我们的单个模型训练运行。通过 SageMaker Debugger，我们可以深入了解模型训练过程。Debugger 在训练期间自动捕获实时指标，并提供可视化界面来分析调试数据。Debugger 还会分析和监控系统资源利用率，并识别资源瓶颈，例如过度使用的 CPU 或 GPU。

使用 SageMaker 训练时，我们只需指定数据的 Amazon S3 位置、执行模型训练代码的算法容器，并定义所需的 SageMaker ML 实例类型和数量。SageMaker 将负责初始化资源并运行我们的模型训练。如果收到指令，SageMaker 会启动一个分布式计算集群。模型训练完成后，SageMaker 将结果写入 S3 并终止 ML 实例。

SageMaker 还支持托管 Spot 训练。托管 Spot 训练利用 Amazon EC2 Spot 实例来执行模型训练。使用 Spot 实例，与按需实例相比，我们可以将模型训练成本降低高达 90%。

除了 SageMaker Autopilot，我们还可以从 Amazon SageMaker 附带的任何内置算法中进行选择，或者通过提供我们自己的模型代码（脚本模式）或我们自己的算法/框架容器来自定义模型训练。

### 内置算法

SageMaker 附带了许多内置算法，帮助机器学习从业者快速开始训练和部署机器学习模型。内置算法不需要额外的代码。我们只需要提供数据和任何模型设置（超参数），并指定计算资源。大多数内置算法还开箱即用地支持分布式训练，以支持无法在单台机器上容纳的大型数据集。

对于监督学习任务，我们可以选择回归和分类算法，例如 Linear Learner 和 XGBoost。Factorization Machines 非常适合推荐系统。

对于无监督学习任务，例如聚类、降维、模式识别和异常检测，还有其他可用的内置算法。这些算法包括主成分分析（PCA）和 K-Means 聚类。

我们还可以利用内置算法进行文本分析任务，例如文本分类和主题建模。这些算法包括 BlazingText 和 Neural Topic Model。

对于图像处理，我们会发现用于图像分类和目标检测的内置算法，包括语义分割。

### 自带脚本（脚本模式）

如果我们需要更多灵活性，或者没有适合我们用例的内置解决方案，我们可以提供自己的模型训练代码。这通常被称为“脚本模式”。脚本模式让我们专注于训练脚本，而 SageMaker 为每个熟悉的开源框架（如 TensorFlow、PyTorch、Apache MXNet、XGBoost 和 scikit-learn）提供高度优化的 Docker 容器。我们可以通过 requirements 文件添加所有需要的代码依赖项，SageMaker 将负责使用内置框架容器之一运行我们的自定义模型训练代码，具体取决于我们选择的框架。

### 自带容器

如果内置算法或脚本模式都不能满足我们的用例，我们可以自带自定义 Docker 镜像来托管模型训练。Docker 是一种软件工具，为称为 *Docker 容器* 的隔离环境提供构建时和运行时支持。

SageMaker 使用 Docker 镜像和容器来提供数据处理、模型训练和预测服务功能。

如果我们需要的包或软件不包含在受支持的框架中，我们可以使用 *自带容器*（BYOC）。这种方法为我们提供了无限的选择和最大的灵活性，因为我们可以构建自己的 Docker 容器并安装任何我们需要的东西。通常，当人们有自定义安全要求，或者希望将库预安装到 Docker 容器中以避免第三方依赖（即通过 PyPI、Maven 或 Docker Registry）时，我们会看到他们使用此选项。

使用 BYOC 选项来使用我们自己的 Docker 镜像时，我们首先需要将 Docker 镜像上传到 Docker 注册表，如 DockerHub 或 Amazon Elastic Container Registry（Amazon ECR）。只有在熟悉开发、维护和支持自定义 Docker 镜像以及拥有高效的 Docker 镜像流水线时，才应选择 BYOC 选项。否则，我们应该使用内置的 SageMaker 容器。

> 我们不需要在构建时将代码“烧录”到 Docker 镜像中。我们可以简单地在 Docker 镜像中指向 Amazon S3 中的代码，并在 Docker 容器启动时动态加载代码。这有助于避免每次代码更改时都进行不必要的 Docker 镜像构建。

### 使用 SageMaker JumpStart 的预构建解决方案和预训练模型

SageMaker JumpStart 让我们可以访问来自 AWS、TensorFlow Hub 和 PyTorch Hub 的预构建机器学习解决方案和预训练模型。预构建的解决方案涵盖了许多常见用例，例如欺诈检测、预测性维护和需求预测。预训练模型涵盖自然语言处理、目标检测和图像分类领域。我们可以使用自己的数据集对模型进行微调，并只需点击几下即可将其部署到我们 AWS 账户的生产环境中。我们将在第 7 章深入探讨 SageMaker JumpStart。

### 使用 SageMaker Hyper-Parameter Tuning 调优和验证模型

开发高质量模型的另一个重要步骤是找到合适的模型配置或模型超参数。与算法学习的模型参数相反，超参数控制算法如何学习参数。

Amazon SageMaker 具有自动模型调优和验证功能，可以为我们的模型和数据集找到性能最佳的模型超参数。我们需要定义要优化的目标指标（例如验证准确率）以及要探索的超参数范围。SageMaker 随后将运行许多模型训练作业，以探索我们指定的超参数范围，并根据目标指标评估结果以衡量成功。

探索超参数范围有不同的策略：网格搜索、随机搜索和贝叶斯优化是最常见的几种。我们将在第8章深入探讨SageMaker超参数调优。

## 使用Amazon SageMaker和AWS Lambda函数进行模型部署

一旦我们完成了模型的训练、验证和优化，就可以部署和监控模型了。根据应用需求，通常有三种方式使用Amazon SageMaker部署模型：用于基于REST预测的SageMaker端点、用于无服务器预测的AWS Lambda函数，以及用于批量预测的SageMaker批量转换。

## SageMaker端点

如果我们需要优化模型部署以实现低延迟、实时预测，可以使用SageMaker托管服务部署模型。这些服务将启动一个SageMaker端点来托管模型，并提供REST API来提供预测服务。我们可以从应用程序调用REST API来获取模型预测结果。SageMaker模型端点支持自动扩展以匹配当前流量模式，并跨多个可用区部署以实现高可用性。

## SageMaker批量转换

如果我们需要对整个数据集进行预测，可以使用SageMaker批量转换。批量转换针对高吞吐量进行了优化，无需实时、低延迟预测。SageMaker将启动指定数量的资源，对我们的S3数据执行大规模批量预测。任务完成后，SageMaker会将数据写入S3并释放计算资源。

## 使用AWS Lambda进行无服务器模型部署

另一种提供模型预测的方式是使用AWS Lambda函数作为无服务器模型服务器。使用SageMaker训练模型后，我们使用AWS Lambda函数从S3检索模型并提供预测服务。AWS Lambda确实存在内存和延迟限制，因此在最终确定此部署方式之前，请务必大规模测试此选项。

## AWS上的流式分析和机器学习

到目前为止，我们假设所有数据都集中存储在一个静态位置，例如基于S3的数据湖。实际上，数据是从世界各地众多不同来源持续流式传输的。在许多情况下，我们希望在数据落入数据湖之前，对这些流式数据进行实时分析和机器学习。为了获得竞争优势并快速响应不断变化的客户和市场趋势，需要缩短获得（业务）洞察的时间。

流式技术为我们提供了实时收集、处理和分析数据流的工具。AWS提供了广泛的流式技术选项，包括Amazon Kinesis和Amazon Managed Streaming for Apache Kafka（Amazon MSK）。我们将在第11章深入探讨流式分析和机器学习。

## Amazon Kinesis流

Amazon Kinesis是一项流数据服务，帮助我们实时收集、处理和分析数据。通过Kinesis Data Firehose，我们可以持续准备和加载实时数据到各种目标，包括Amazon S3和Amazon Redshift。通过Kinesis Data Analytics，我们可以在数据到达时处理和分析数据。而通过Amazon Kinesis Data Streams，我们可以为自定义应用程序管理数据流的摄入。

## Amazon Managed Streaming for Apache Kafka

Amazon MSK是一项管理Apache Kafka基础设施和运营的流数据服务。Apache Kafka是一个流行的开源、高性能、容错且可扩展的平台，用于构建实时流数据管道和应用程序。使用Amazon MSK，我们可以在AWS上运行Apache Kafka应用程序，无需自己管理Apache Kafka集群。

## 流式预测和异常检测

在流数据章节中，我们将重点分析从可用在线渠道收集的连续产品评论消息流。我们将运行流式预测来检测客户情绪，以便识别哪些客户可能需要优先关注。

接下来，我们对传入的评论消息运行连续流式分析，以捕获每个产品类别的平均情绪。我们将连续平均情绪可视化在面向业务线（LOB）所有者的指标仪表板中。

LOB所有者现在可以快速检测情绪趋势并采取行动。我们还计算传入消息的异常分数，以检测数据模式或数据值中的异常。如果异常分数上升，我们可以提醒负责的应用程序开发人员调查根本原因。

作为最后一个指标，我们还计算接收消息的连续近似计数。这个在线消息数量可以被数字营销团队用来衡量社交媒体活动的效果。

## AWS基础设施和定制硬件

云计算的一个关键优势是能够尝试与我们的工作负载特别匹配的基础设施选项。如图1-4所示，AWS为我们的数据科学项目提供了多种高性能计算、网络和存储基础设施选项。让我们看看这些选项，我们将在全文中引用它们。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_44_0.png)

## SageMaker计算实例类型

AWS允许我们根据工作负载从多种实例类型中进行选择。以下是数据科学用例中常用的实例类型列表：

- **T实例类型**：通用型、可突发性能实例，当我们不需要持续高水平的CPU，但在需要时能从快速CPU中受益时使用
- **M实例类型**：通用型实例，在计算、内存和网络带宽之间取得良好平衡
- **C实例类型**：计算优化型实例，非常适合具有高CPU要求的计算密集型工作负载
- **R实例类型**：内存优化型实例，针对受益于将大型数据集存储在内存中的工作负载进行优化，例如Apache Spark
- **P、G、Inferentia和Trainium实例类型**：高性能计算实例，配备硬件加速器或协处理器，如GPU或Amazon定制硬件，例如用于推理的AWS Inferentia和用于训练工作负载的AWS Trainium
- **Amazon Elastic Inference加速器**：网络附加协处理器，当特定工作负载（如批量转换和推理）需要额外计算能力时，由其他实例类型使用

## GPU和Amazon定制计算硬件

类似于Amazon S3在云中提供存储，Amazon Elastic Compute Cloud（Amazon EC2）提供计算资源。我们可以根据业务需求和工作负载从超过350种实例中进行选择。AWS还提供Intel、AMD和基于ARM的处理器选择。硬件加速的P4、P3和G4实例类型是基于GPU的高性能模型训练的热门选择。Amazon还提供针对模型训练和推理优化的定制硬件。

P4d实例由八个NVIDIA A100 Tensor Core GPU组成，具有400 Gbps实例网络，并支持带有NVIDIA GPUDirect RDMA（远程直接内存访问）的Elastic Fabric Adapter（EFA）。P4d实例部署在名为*Amazon EC2 UltraClusters*的超大规模集群中，为日常ML开发人员、研究人员和数据科学家提供超级计算机级别的性能。每个P4d实例的EC2 UltraCluster使我们能够访问超过4,000个NVIDIA A100 GPU、PB级非阻塞网络，以及通过Amazon FSx for Lustre提供的高吞吐量/低延迟存储。

P3实例最多包含八个NVIDIA V100 Tensor Core GPU，提供高达100 Gbps的网络吞吐量。P3实例每个实例可提供高达1 petaflop的混合精度性能。P3dn.24xlarge实例也支持EFA。

G4实例是成本敏感型、小规模训练或推理工作负载的绝佳选择。G4实例由NVIDIA T4 GPU组成，提供高达100 Gbps的网络吞吐量和高达1.8 TB的本地NVMe存储。

AWS还提供用于机器学习训练的定制芯片AWS Trainium和用于推理工作负载的AWS Inferentia芯片。AWS Trainium和AWS Inferentia都旨在提高机器学习性能并降低基础设施成本。

AWS Trainium针对深度学习训练工作负载进行了优化，包括图像分类、语义搜索、翻译、语音识别、自然语言处理和推荐引擎。

AWS Inferentia处理器支持许多流行的机器学习模型，包括计算机视觉的单次检测器和ResNet——以及自然语言处理的Transformers和BERT。

AWS Inferentia可通过Amazon EC2 Inf1实例使用。我们可以为每个Inf1实例选择1到16个AWS Inferentia处理器，每个处理器可提供高达2,000 tera operations per second的性能。我们可以使用AWS Neuron SDK将TensorFlow、PyTorch或Apache MXNet模型编译为在Inf1实例上运行。

Inf1 实例有助于降低推理成本，与 Amazon EC2 G4 实例相比，每次推理成本最高可降低 45%，吞吐量最高可提高 30%。表 1-1 展示了一些可用于模型推理的实例类型选项，包括 Amazon 自研的 Inferentia 芯片、CPU 和 GPU。

表 1-1. 用于模型推理的 EC2 实例选项

| 模型特性 | EC2 Inf1 | EC2 C5 | EC2 G4 |
| :--- | :---: | :---: | :---: |
| 需要低延迟、高吞吐量且成本低 | X | | |
| 对延迟和吞吐量不敏感 | | X | |
| 需要 NVIDIA 的 CUDA、CuDNN 或 TensorRT 库 | | | X |

Amazon Elastic Inference 是另一个利用加速计算进行模型推理的选项。Elastic Inference 允许我们将一部分 GPU 加速器附加到任何 Amazon EC2（基于 CPU）实例类型上。使用 Elastic Inference，我们可以将模型推理的实例选择与推理加速量解耦。

如果我们需要的实例特性与 Inf1 实例提供的不同，或者我们的性能要求低于最小 Inf1 实例提供的性能，那么选择 Elastic Inference 而非 Inf1 可能是合理的。

Elastic Inference 的推理加速能力可从单精度 TFLOPS（每秒万亿次浮点运算）扩展到 32 混合精度 TFLOPS。

Graviton 处理器是 AWS 自研的 ARM 处理器。这些 CPU 利用了 64 位 Arm Neoverse 内核以及 AWS 使用先进的 7 纳米制造技术设计的定制芯片。基于 ARM 的实例可以为在 Amazon EC2 上运行的许多工作负载提供极具吸引力的性价比。

第一代 Graviton 处理器随 Amazon EC2 A1 实例提供。与第一代相比，Graviton2 处理器提供了 7 倍的性能提升、4 倍的计算核心数量、5 倍的内存速度和 2 倍的缓存容量。我们可以在 Amazon EC2 T4g、M6g、C6g 和 R6g 实例中找到 Graviton2 处理器。

AWS Graviton2 处理器为视频编码工作负载提供了增强的性能，为压缩工作负载提供了硬件加速，并支持机器学习预测。

## GPU 优化网络与定制硬件

AWS 提供先进的网络解决方案，帮助我们高效运行分布式模型训练和横向扩展推理。

Amazon EFA 是一种适用于 Amazon EC2 实例的网络接口，可优化大规模节点间通信。EFA 使用定制的绕过操作系统硬件接口，增强了节点间通信的性能。如果我们使用 NVIDIA 集合通信库进行模型训练，可以使用 EFA 扩展到数千个 GPU。

我们可以将每个实例高达 400 Gbps 的网络带宽设置与 NVIDIA GPUDirect RDMA 结合使用，以实现实例之间低延迟的 GPU 到 GPU 通信。这使我们能够获得本地 GPU 集群的性能，同时兼具云的按需弹性和灵活性。

## 针对大规模模型训练优化的存储选项

我们已经了解了在 Amazon S3 上构建数据湖的好处。如果需要为分布式模型训练提供更快的存储访问，可以使用 Amazon FSx for Lustre。

Amazon FSx for Lustre 将开源 Lustre 文件系统作为完全托管服务提供。Lustre 是一种高性能文件系统，提供亚毫秒级延迟、高达数百 GB/s 的吞吐量和数百万 IOPS。

我们可以将 FSx for Lustre 文件系统与 Amazon S3 存储桶关联。这允许我们通过 FSx 文件系统和 Amazon S3 访问和处理数据。使用 FSx for Lustre，我们可以设置模型训练计算实例，通过高性能共享存储访问同一组数据。

Amazon Elastic File System (Amazon EFS) 是另一种文件存储服务，可为多达数千个 Amazon EC2 实例提供文件系统接口。该文件系统接口提供标准操作系统文件 I/O API，并支持文件系统访问语义，例如强一致性和文件锁定。

## 通过标签、预算和警报降低成本

在整本书中，我们提供了关于如何使用 Amazon AI 和机器学习栈降低数据科学项目成本的技巧。总体而言，我们应该始终为资源打上业务单元、应用程序、环境和用户的标签。我们应该使用能够清晰显示资金去向的标签。除了 AWS 内置的成本分配标签外，我们还可以提供特定于我们领域的自定义分配标签。AWS Budgets 帮助我们在成本接近或超过给定阈值时创建警报。

## 总结

在本章中，我们讨论了在云中开发数据科学项目的好处，特别关注 AWS。我们展示了如何利用 Amazon AI 和机器学习栈快速为应用程序添加智能。我们介绍了 AutoML 的概念，并解释了 SageMaker Autopilot 如何提供一种透明的 AutoML 方法。然后，我们讨论了云中典型的机器学习工作流程，并介绍了辅助工作流程每个步骤的相关 AWS 服务。我们概述了可用于构建和自动化机器学习管道的工作流编排工具。我们描述了如何对实时数据运行流式分析和机器学习。最后，我们概述了可在数据科学项目中利用的 AWS 基础设施选项。

在第 2 章中，我们将讨论跨媒体、广告、物联网和制造等行业的突出数据科学用例。

# 第 2 章
数据科学用例

在本章中，我们将展示人工智能和机器学习如何颠覆了几乎每一个行业——并且未来将继续如此。我们将讨论跨媒体、广告、物联网和制造等行业的突出用例。随着越来越多的构建模块变得可用，越来越多的用例变得切实可行。云原生开发者可以通过现成的 AI 服务（如 Amazon Rekognition）、完全可定制的 ML 服务（包括 Amazon SageMaker）以及易于访问的量子计算机（如 Amazon Braket）来使用这些构建模块。

得益于云计算的最新创新、计算能力的飞跃以及数据收集的爆炸式增长，人工智能和机器学习已变得真正无处不在。这种人工智能和机器学习的民主化，是由易于集成到应用程序中、几乎不需要维护并提供按需付费定价的 AI 服务的激增所推动的。

无需数据科学博士学位，我们就可以实施产品推荐以取悦客户，实施高精度预测模型以改进供应链，或者构建虚拟助手以简化客户支持——所有这些只需一个 API 调用！这些 AI 服务解放了宝贵的人力资源，使其能够专注于特定领域和产品差异化功能。

## 跨行业的创新

许多人工智能和机器学习用例属于以下两类之一：改进业务运营或创造新的客户体验。改进业务运营的突出例子包括 AI 驱动的需求预测、资源优化和欺诈检测。创造新客户体验的例子包括个性化产品推荐和丰富的视频流体验。

毫无疑问，人工智能和机器学习正在推动每个行业的创新。以下是跨不同行业的一些例子：

- *媒体和娱乐*：公司通过高度吸引人、个性化的内容取悦客户。人工智能还实现了高效且有效的元数据提取，使媒体内容更容易被客户和媒体制作人员发现和搜索。
- *生命科学*：公司从人工智能和机器学习中受益，应用于药物发现、临床试验管理、药物制造、数字疗法开发和临床决策支持。
- *金融服务*：人工智能和机器学习改进了合规性、监控和欺诈检测。它们有助于加速文档处理，创建个性化定价和金融产品推荐，并辅助交易决策。
- *汽车*：人工智能和机器学习驱动自动驾驶、导航和联网汽车。
- *制造业*：人工智能和机器学习支持工程设计、管理供应链库存，并优化维护、维修和运营。它们增强了装配线，并支撑着智能产品或工厂。
- *游戏*：游戏行业利用人工智能和机器学习，根据一天中需求的变化，为其游戏服务器实施智能自动扩展。

让我们更详细地讨论一些突出的 AI 用例，并看看我们如何开始使用 AWS 的现成 AI 服务来实施它们。

## 个性化产品推荐

在过去的几十年里，消费者体验了越来越多的个性化在线产品和内容推荐。推荐无处不在，包括 Amazon.com 建议下一个要购买的产品，以及 Amazon Prime Video 推荐下一个要观看的节目。

许多推荐系统基于客户与目录中项目的协作方式来寻找相似性。这种“协同过滤”的早期实现描述在 Amazon.com 2003 年的一篇论文中：“Amazon.com Recommendations: Item-to-Item Collaborative Filtering”。

如今，复杂的深度学习技术能够在恰当的时间和合适的场景下理解客户需求。无论我们是在亚马逊商城购物、在Prime Music上听音乐、在Prime Video上观看节目、在亚马逊Kindle上阅读电子书，还是通过Audible收听有声读物，都会看到新的个性化推荐。

简单的推荐系统通常始于基于规则的系统。随着我们系统中用户和产品数量的增加，很难定义足够具体到每个用户的规则来提供有意义的推荐。宽泛的规则通常不够专业化，无法吸引客户持续回访。

即使是基于机器学习的推荐系统也可能面临挑战。我们还必须处理新用户和新项目进入我们系统的情况，而我们没有任何数据可以作为推荐的基础。这是经典的“冷启动”问题，任何在现代实施推荐引擎的人都应该解决这个问题。冷启动是指我们几乎没有或根本没有历史事件活动可用作信号，来为给定用户或产品构建推荐模型。

推荐还应避免“人气陷阱”，即只推荐热门项目，而可能错过对非热门项目的惊喜推荐。这可以通过使用诸如多臂老虎机等算法探索新项目的推荐系统来解决，我们将在第9章讨论这一点。

此外，我们希望处理用户在使用我们应用程序时意图的实时变化。这需要一个实时的、动态的推荐系统，而不是传统的离线、预计算的推荐，这些推荐通常从数据库中提供。

有了这样一个动态系统，客户将欣赏到相关且及时的内容——而我们的业务将从更个性化的客户体验中获得以下好处：

*提高产品参与度*
通过向用户推荐相关内容，我们增加了网站的粘性，鼓励用户经常回访，并给他们理由停留更长时间。

*提高产品转化率*
用户更有可能购买更多相关产品。

*提高点击率*
针对个人用户的个性化产品更新可能会带来更高的点击率。

*增加收入*
当客户在正确的时间获得正确的推荐时，公司会看到收入的增长。

*减少流失*
我们可以减少整体流失率，并减少用户退出有趣的电子邮件活动。

在过去的二十年里，亚马逊持续推进其专注于个性化的机器学习研究。Smith和Linden（2017）的论文《亚马逊推荐系统二十年》很好地总结了这段历程。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_53_0.png)

更多关于亚马逊科学研究和学术出版物的见解可在亚马逊网站上找到。

## 使用Amazon Personalize推荐产品

与许多机器学习一样，没有单一的算法可以解决个性化中的所有挑战。如果任何人都能利用亚马逊在创建个性化产品和内容推荐方面的丰富经验，并将此功能添加到我们的应用程序中，那岂不是很好？Amazon Personalize正是提供了这样的功能。

Amazon Personalize反映了亚马逊在创建、扩展和管理个性化技术方面的数十年经验。Amazon Personalize使开发人员能够轻松创建个性化的产品推荐以及有针对性的营销推广。这项AI服务使开发人员能够构建自定义的个性化模型，而无需处理管理我们自己的机器学习基础设施的复杂性。

要开始生成推荐，我们只需向Amazon Personalize提供来自我们应用程序的持续活动流（即点击、页面浏览、注册、购买）以及我们想要推荐的产品库存，如图2-1所示。

活动数据包含有关用户如何与系统交互的事件信息。一些示例事件活动包括用户点击、添加到购物车、购买商品和观看电影。这种事件活动代表了构建有效推荐模型的强烈信号。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_54_0.png)

图2-1。向Amazon Personalize提供活动数据集和产品库存以开始生成推荐。

我们还可以提供有关事件活动中涉及的用户和产品的额外元数据，例如产品类别、产品价格、用户年龄、用户位置等。虽然这些额外的元数据是可选的，但在处理“冷启动”场景时很有帮助，即我们几乎没有或根本没有历史事件活动可用作信号来构建推荐模型。

此外，Amazon Personalize最近宣布了一种新的冷启动算法，该算法结合了神经网络和强化学习，以便在对用户知之甚少时提供更相关的推荐。

有了这些事件活动和元数据，Amazon Personalize会为我们的用户和产品训练、调整和部署一个自定义的推荐模型。Amazon Personalize执行机器学习管道的所有步骤，包括特征工程、算法选择、模型调整和模型部署。一旦Amazon Personalize为我们的数据集选择、训练并部署了最佳模型，我们只需调用Amazon Personalize的get_recommendations() API即可为我们的用户实时生成推荐：

```
get_recommendations_response = personalize_runtime.get_recommendations(
    campaignArn = campaign_arn,
    userId = user_id
)

item_list = get_recommendations_response['itemList']
recommendation_list = []
for item in item_list:
    item_id = get_movie_by_id(item['itemId'])
    recommendation_list.append(item_id)
```

使用包含数百万用户电影评分的流行MovieLens数据集进行训练，Amazon Personalize为我们的示例用户生成以下推荐电影：

- 怪物史莱克
- 天使爱美丽
- 指环王：双塔奇兵
- 玩具总动员2
- 心灵捕手
- 美丽心灵的永恒阳光
- 千与千寻
- 指环王：王者无敌
- 辛德勒的名单
- 这个杀手不太冷

## 使用Amazon SageMaker和TensorFlow生成推荐

多任务推荐器创建一个同时优化两个或多个目标的模型。该模型通过在模型训练期间在任务之间共享变量来执行迁移学习。

在以下使用[TensorFlow Recommenders (TFRS)](https://www.tensorflow.org/recommenders)库的TensorFlow示例中，我们将找到一个模型，该模型训练推荐器来预测评分（排序任务）以及预测电影观看次数（检索任务）：

```
user_model = tf.keras.Sequential([
    tf.keras.layers.experimental.preprocessing.StringLookup(
        vocabulary=unique_user_ids),
    # We add 2 to account for unknown and mask tokens.
    tf.keras.layers.Embedding(len(unique_user_ids) + 2, embedding_dimension)
])

movie_model = tf.keras.Sequential([
    tf.keras.layers.experimental.preprocessing.StringLookup(
        vocabulary=unique_movie_titles),
    tf.keras.layers.Embedding(len(unique_movie_titles) + 2, embedding_dimension)
])

rating_task = tfrs.tasks.Ranking(
    loss=tf.keras.losses.MeanSquaredError(),
    metrics=[tf.keras.metrics.RootMeanSquaredError()],
)

retrieval_task = tfrs.tasks.Retrieval(
    metrics=tfrs.metrics.FactorizedTopK(
        candidates=movies.batch(128).map(self.movie_model)
    )
)
```

## 使用Amazon SageMaker和Apache Spark生成推荐

Amazon SageMaker通过SageMaker处理作业支持无服务器Apache Spark（Python和Scala）。我们将在整本书中使用SageMaker处理作业来执行数据质量检查和特征转换。然而，在本节中，我们将使用SageMaker处理作业与Apache Spark ML的协同过滤算法（称为*交替最小二乘法*（ALS））来生成推荐。如果我们已经有一个基于Spark的数据管道，并希望使用该管道生成推荐，我们将使用此算法。

以下是使用Apache Spark ML和ALS生成推荐的`train_spark.py`文件：

```
import pyspark
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.ml.evaluation import RegressionEvaluator
from pyspark.ml.recommendation import ALS
from pyspark.sql import Row

def main():
    ...
    lines = spark.read.text(s3_input_data).rdd
    parts = lines.map(lambda row: row.value.split("::"))
    ratingsRDD = parts.map(lambda p: Row(userId=int(p[0]),
                                        movieId=int(p[1]),
                                        rating=float(p[2]),
                                        timestamp=int(p[3])))
    ratings = spark.createDataFrame(ratingsRDD)
    (training, test) = ratings.randomSplit([0.8, 0.2])

    # Build the recommendation model using ALS on the training data
    als = ALS(maxIter=5,
              regParam=0.01,
              userCol="userId",
              itemCol="itemId",
              ratingCol="rating",
              coldStartStrategy="drop")
    model = als.fit(training)

    # Evaluate the model by computing the RMSE on the test data
    predictions = model.transform(test)
    evaluator = RegressionEvaluator(metricName="rmse",
                                    labelCol="rating",
                                    predictionCol="prediction")
    rmse = evaluator.evaluate(predictions)

    # Generate top 10 recommendations for each user
    userRecs = model.recommendForAllUsers(10)
    userRecs.show()
```

## 为每位用户生成前10条推荐

```python
userRecs.repartition(1).write.mode("overwrite")\
    .option("header", True).option("delimiter", "\t")\
    .csv(f"{s3_output_data}/recommendations")
```

现在，让我们在一个作为SageMaker处理任务运行的无服务器Apache Spark环境中启动PySpark脚本：

```python
from sagemaker.spark.processing import PySparkProcessor
from sagemaker.processing import ProcessingOutput

processor = PySparkProcessor(base_job_name='spark-als',
                            role=role,
                            instance_count=1,
                            instance_type='ml.r5.2xlarge',
                            max_runtime_in_seconds=1200)

processor.run(submit_app='train_spark_als.py',
              arguments=['s3_input_data', s3_input_data,
                        's3_output_data', s3_output_data,
                        ],
              logs=True,
              wait=False
)
```

输出显示了用户ID和推荐列表（项目ID，排名），按推荐度从高到低排序：

| userId | recommendations |
|---|---|
| 12 | [[46, 6.146928], ... |
| 1 | [[46, 4.963598], ... |
| 6 | [[25, 4.5243497], ... |

## 使用Amazon Rekognition检测不当视频

计算机视觉在许多不同的用例中都很有用，包括用户生成内容的审核、安全登录的数字身份验证以及无人驾驶汽车的危险识别。

Amazon Rekognition是一项高级AI服务，可以识别图像和视频中的人物、文本和活动等对象。Amazon Rekognition使用AutoML来训练自定义模型，以识别特定于我们用例和业务领域的对象。

让我们使用Amazon Rekognition来检测我们应用用户上传的视频中的暴力内容。例如，我们希望使用Amazon Rekognition的内容审核API来拒绝包含武器的视频，如下所示：

```python
startModerationLabelDetection = rekognition.start_content_moderation(
    Video={
        'S3Object': {
            'Bucket': bucket,
            'Name': videoName,
        }
    },
)

moderationJobId = startModerationLabelDetection['JobId']

getContentModeration = rekognition.get_content_moderation(
    JobId=moderationJobId,
    SortBy='TIMESTAMP'
)

while(getContentModeration['JobStatus'] == 'IN_PROGRESS'):
    time.sleep(5)
    print('.', end='')

    getContentModeration = rekognition.get_content_moderation(
        JobId=moderationJobId,
        SortBy='TIMESTAMP')

display(getContentModeration['JobStatus'])
```

以下是显示检测到的标签的输出。请注意时间戳（Timestamp），它表示相对于视频开始的偏移量，以及置信度（Confidence），它表示Amazon Rekognition预测的置信度：

```json
{'JobStatus': 'SUCCEEDED',
 'VideoMetadata': {'Codec': 'h264',
  'DurationMillis': 6033,
  'Format': 'QuickTime / MOV',
  'FrameRate': 30.0,
  'FrameHeight': 1080,
  'FrameWidth': 1920},
 'ModerationLabels': [{'Timestamp': 1999,
   'ModerationLabel': {'Confidence': 75.15272521972656,
    'Name': 'Violence',
    'ParentName': ''}},
  {'Timestamp': 1999,
   'ModerationLabel': {'Confidence': 75.15272521972656,
    'Name': 'Weapons',
    'ParentName': 'Violence'}},
  {'Timestamp': 2500,
   'ModerationLabel': {'Confidence': 87.55487060546875,
    'Name': 'Violence',
    'ParentName': ''}}]}
```

视频中的审核标签
========================================

在1999毫秒处：暴力（置信度：75.15）
在1999毫秒处：武器（置信度：75.15）
在2500毫秒处：暴力（置信度：87.55）

![](img/9bd647f63ec7996208e1a8053ccf3d1a_59_0.png)

我们可以通过使用自己的数据集进行训练来进一步提高Amazon Rekognition预测的置信度。此功能称为“自定义标签”；许多Amazon AI服务都支持此功能。

## 需求预测

需求预测被广泛应用于许多领域，用于预测电力使用、供应链库存、呼叫中心人员配置、现金流规划、医院床位使用以及许多其他用例的需求。预测是一个时间序列问题，可以使用自回归综合移动平均、误差趋势季节性、非参数时间序列、Prophet和DeepAR++等流行算法来解决。

企业使用从简单的电子表格到复杂的时间序列软件等各种工具来预测未来的业务结果，例如产品需求、资源需求或财务表现。这些方法通常使用历史时间序列数据构建预测模型，并假设未来需求由过去的活动决定。这些纯粹的时间序列方法在处理不规则趋势和模式时难以产生准确的预测。此外，这些方法通常不考虑与预测相关的重要元数据，例如产品价格、产品类别和商店位置。

过度预测会因过度配置资源而导致效率降低和成本增加，这些资源往往未被充分利用。预测不足会降低客户满意度，因系统缺乏必要资源而减少收入，并需要支付加班工资等高成本替代方案。

一个有效的预测系统应具备以下特点：

- **分析复杂关系，而不仅仅是时间序列数据**：将时间序列数据与其他元数据（如产品特征和商店位置）相结合。
- **将预测时间从数月缩短至数小时**：在自动加载、检查和识别关键数据集属性后，系统将快速训练、优化和部署适合我们数据集的自定义模型。
- **为多种不同用例创建预测**：使用大量算法库，为几乎所有用例（包括供应链、物流和财务）构建预测，并自动确定最适合我们特定用例的算法。
- **确保数据安全**：每个数据点都通过静态和传输加密进行保护，以确保敏感信息的安全和机密性。
- **在需要时自动重新训练和重新部署模型**：当新数据到达——或当模型评估指标低于某个阈值时——模型将被重新训练和重新部署，以改进预测结果。

## 使用Amazon Forecast预测能源消耗

Amazon Forecast是一项完全托管的服务，其技术支撑着Amazon.com的需求预测需求，例如高效的库存管理、即时产品履行和当日达配送。Forecast使用机器学习从我们的数据集中自动训练、调整和优化高度专业化的需求预测模型。我们只需向Forecast注册我们的历史数据集和相关元数据，即可开始生成需求预测。需求预测可以导出为CSV文件，通过AWS控制台UI访问，或通过Forecast API集成到我们的应用程序中。

让我们使用Forecast的DeepAR++算法和来自[UCI机器学习库](https://archive.ics.uci.edu/ml/datasets/individual+household+electric+power+consumption)的公共数据集，训练一个需求预测模型来预测未来24小时的单个家庭能源消耗。

以下是数据集的一个片段，包括每个客户的用电量：

| timestamp | value | item |
|---|---|---|
| 2014-01-01 01:00:00 | 38.34991708126038 | client_12 |
| 2014-01-01 02:00:00 | 33.5820895522388 | client_12 |
| 2014-01-01 03:00:00 | 34.41127694859037 | client_12 |

以下是我们为表示公共数据集而在Forecast中定义的模式：

```python
forecast_schema = {
    "Attributes": [
        {
            "AttributeName": "timestamp",
            "AttributeType": "timestamp"
        },
        {
            "AttributeName": "target_value",
            "AttributeType": "float"
        },
        {
            "AttributeName": "item_id",
            "AttributeType": "string"
        }
    ]
}
```

让我们向Forecast注册数据集：

```python
response = forecast.create_dataset(
    Domain="CUSTOM",
    DatasetType='TARGET_TIME_SERIES',
    DatasetName=forecast_dataset_name,
    DataFrequency=DATASET_FREQUENCY,
    Schema=forecast_schema
)
```

现在，让我们使用Forecast训练需求预测模型：

```python
forecast_horizon = 24  # hours

algorithm_arn = 'arn:aws:forecast:::algorithm/Deep_AR_Plus'

create_predictor_response = \
    forecast.create_predictor(PredictorName=predictor_name,
                             AlgorithmArn=algorithm_arn,
                             ForecastHorizon=forecast_horizon,
                             PerformAutoML=False,
                             PerformHPO=False,
                             EvaluationParameters={
                                 "NumberOfBacktestWindows": 1,
                                 "BackTestWindowOffset": 24
                             },
                             InputDataConfig={
                                 "DatasetGroupArn": forecast_dataset_group_arn
                             },
                             FeaturizationConfig={
                                 "ForecastFrequency": "H",
                                 "Featurizations": [{
                                     "AttributeName": "target_value",
                                     "FeaturizationPipeline":
                                     [{
                                         "FeaturizationMethodName": "filling",
                                         "FeaturizationMethodParameters": {
                                             "frontfill": "none",
                                             "middlefill": "zero",
                                             "backfill": "zero"
                                         }
                                     }]
                                 }]
                             })
```

让我们做一个预测：

```python
forecastResponse = forecastquery.query_forecast(
    ForecastArn=forecast_arn,
    Filters={"item_id":"client_12"}
)
```

## 使用 Amazon Forecast 预测 Amazon EC2 实例的需求

AWS 使用 Forecast 来预测 Amazon Redshift 集群内 Amazon EC2 实例的需求。随着新数据被摄入 Forecast，Amazon Redshift 控制平面会查询 Forecast 以调整 Amazon Redshift 的 Amazon EC2 预热池大小，如图 2-2 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_62_0.png)

图 2-2 中的步骤可描述如下：

1.  Amazon EC2 预热池缓存需求的变化被发布到 S3。
2.  Forecast 从 S3 摄入需求数据，然后创建新的预测。
3.  一个 Lambda 函数将新的预测复制到 Amazon DynamoDB。
4.  Amazon EC2 集群扩展器从 DynamoDB 读取预测，并根据预期需求调整预热池缓存大小。

## 使用 Amazon Fraud Detector 识别虚假账户

每年，全球因在线欺诈损失数百亿美元。在线公司尤其容易受到恶意行为者的攻击，他们试图通过创建虚假用户账户和使用被盗信用卡购物来欺诈系统。典型的欺诈检测系统在检测恶意行为者时，通常依赖于业务规则，而这些规则适应最新欺诈技术的速度较慢。

有效的欺诈检测和隐私泄露预防系统具有以下特点：

- **在恶意行为者影响我们业务之前阻止他们**：在恶意行为者造成真正伤害之前标记可疑活动。
- **无需大量数据的高质量欺诈检测模型**：预训练算法可以分析即使是最少量的历史事件数据，仍然能提供高质量的欺诈检测模型。
- **让欺诈团队更快、更可控地行动**：当有新的事件数据可用时，自动处理构建、训练、调整、部署和更新欺诈检测模型所需的复杂任务。

Amazon Fraud Detector 是一项完全托管的服务，可识别潜在的欺诈性在线活动，例如在线支付和虚假账户。Amazon Fraud Detector 使用机器学习以及来自 AWS 和 Amazon.com 的 20 年欺诈检测专业知识。

使用 Amazon Fraud Detector，我们只需点击几下、相对少量的历史数据和最少的代码，即可创建欺诈检测模型。我们只需上传我们的历史在线事件数据，例如在线交易和账户注册——Amazon Fraud Detector 会完成其余工作，包括为我们的业务训练、调整和部署自定义欺诈检测模型。

以下是在我们的交易数据集上训练 Amazon Fraud Detector 的代码：

```python
response = client.create_model_version(
    modelId      = MODEL_NAME,
    modelType    = 'ONLINE_FRAUD_INSIGHTS',
    trainingDataSource = 'EXTERNAL_EVENTS',
    trainingDataSchema = trainingDataSchema,
    externalEventsDetail = {
        'dataLocation'      : S3_FILE_LOC,
        'dataAccessRoleArn': ARN_ROLE
    }
)
```

以下是预测给定交易是否为欺诈的代码：

```python
pred = client.get_event_prediction(
    detectorId = DETECTOR_NAME,
    detectorVersionId = DETECTOR_VER,
    eventId = str(eventId),
    eventTypeName = EVENT_TYPE,
    eventTimestamp = timestampStr,
    entities = [{'entityType': ENTITY_TYPE,
    'entityId':str(eventId.int)}],
    eventVariables = record)

record["score"] = pred['modelScores'][0]['scores']["{0}_insightscore".format(MODEL_NAME)]
```

以下是 Amazon Fraud Detector 预测的输出，显示了相关数据、预测结果和预测置信度：

| ip_address | email_address | state | postal | name | phone_number | score | outcomes |
|---|---|---|---|---|---|---|---|
| 84.138.6.238 | synth1@yahoo.com | LA | 32733 | Brandon Moran | (555)784-5238 | 5.0 | [approve] |
| 194.147.250.63 | synth2@yahoo.com | MN | 34319 | Dominic Murray | (555)114-6133 | 4.0 | [approve] |
| 192.54.60.50 | synth3@gmail.com | WA | 32436 | Anthony Abbott | (555)780-7652 | 5.0 | [approve] |
| 169.120.193.154 | synth4@gmail.com | AL | 34399.0 | Kimberly Webb | (555)588-4426 | 938.0 | [review] |
| 192.175.55.43 | synth5@hotmail.com | IL | 33690.0 | Renee James | (555)785-8274 | 16.0 | [approve] |

## 使用 Amazon Macie 启用隐私泄露检测

一个经过良好监控的应用程序会产生许多日志和指标，以增加洞察力并保持高系统正常运行时间，避免客户不满。然而，有时这些日志包含敏感的账户信息，例如家庭邮政编码或信用卡号。我们需要一个系统来监控我们的数据中的敏感信息，检测对此敏感信息的访问，并在检测到未经授权的访问或数据泄露时发送通知。

检测和监控敏感信息访问的有效系统具有以下特点：

- **持续评估数据敏感性并评估访问控制**：攻击者的投资回报率计算表明，包含敏感客户数据且 IAM 角色配置宽松的 S3 存储桶是一个容易的目标。我们通过持续监控整个 S3 环境并生成可操作的步骤来快速响应需求，从而领先一步。
- **支持多种数据源**：评估多种不同数据源的数据敏感性并评估访问控制，例如 S3、Amazon Relational Database Service (Amazon RDS)、Amazon Aurora、电子邮件、文件共享、协作工具等。
- **维护法规合规性**：除了监控和保护敏感数据外，合规团队还需要提供证据，证明他们正在执行数据安全和隐私保护，以满足法规合规要求。
- **在数据迁移期间识别敏感数据**：当将大量数据迁移到 AWS 时，我们想知道数据是否包含敏感数据。如果是，我们可能需要在数据迁移时更新安全访问控制、加密设置和资源标签。

Amazon Macie 是一项完全托管的安全服务，它使用机器学习来识别我们基于 AWS 的数据源（如 S3）中的敏感数据，例如个人身份信息。Macie 提供了这些数据存储位置以及谁在访问这些数据的可见性。通过监控对敏感数据的访问，Macie 可以在检测到泄露或泄露风险时发送警报。

Macie 持续识别敏感数据并评估这些数据的安全性和访问控制。Macie 有助于维护我们所有数据的数据隐私和安全，并提供全面的选项来安排我们的数据敏感性和访问控制分析，以维护我们的数据隐私和合规要求。

我们可以安排每日、每周或每月的发现任务来生成我们的发现结果，包括评估结果、时间戳以及为敏感数据扫描的所有存储桶和对象的历史记录。这些发现结果总结在符合数据隐私和保护审计的标准报告中，以确保长期数据保留。对于数据迁移，当我们的数据迁移到 AWS 时，Macie 会自动配置数据保护和基于角色的访问策略。

## 对话设备和语音助手

无论是 Alexa 还是其他著名的家庭语音助手，它们都使用自动语音识别 (ASR) 和自然语言理解 (NLU) 领域最先进的深度学习技术来识别我们语音文本的意图。

## 使用 Amazon Lex 进行语音识别

使用 Amazon Lex 为语音和文本构建对话界面，我们可以访问为 Amazon Alexa 提供支持的相同深度学习技术。Amazon Lex 是一项完全托管的服务，它使用 ASR 将语音转换为文本。Amazon Lex 还使用 NLU 来识别文本的意图。我们可以为广泛的语音和文本查询构建自定义响应，例如，“这个办公室的 IT 帮助台在哪里？”和“将这个房间预留 30 分钟。”

## 使用 Amazon Polly 进行文本转语音

Amazon Polly 是一项自动文本转语音服务，提供数十种涵盖多种语言、方言和性别的真人语音。我们可以利用 Amazon Polly 构建支持语音的应用程序，将文本转换为类似人声的语音，例如用于无障碍访问。

## 使用 Amazon Transcribe 进行语音转文本

Amazon Transcribe 是一项 ASR 服务，使开发者能够轻松地为其实时和批量应用程序添加语音转文本功能。Amazon Transcribe 通过批量或实时处理音频，将语音转换为文本。Amazon Transcribe 的常见用例包括创建图像字幕和视频字幕。

## 文本分析与自然语言处理

自然语言处理（NLP）是人工智能的一个领域，专注于机器阅读、理解和从人类语言中获取意义的能力。这是一个研究历史非常悠久的领域，相关研究出版物可追溯到 20 世纪初。

快进到 2021 年，我们仍然经历着突破性的 NLP 研究，新的语言模型几乎每月都在涌现。在后面的章节中，我们将讨论 NLP 算法的演变，探讨新颖的 Transformer 神经网络架构，并深入研究 BERT 系列的 NLP 算法。

有效的文本分析和认知搜索系统具有以下特点：

-   快速发现：新文档应能快速变得可搜索，且无需人工修正错误。
-   高效处理工作流：文档处理工作流应实现自动化，以提高速度和质量，同时减少人工投入、自定义代码和成本。

## 使用 Amazon Translate 翻译语言

在当今的全球经济中，我们需要通过将内容翻译成多种本地化、特定区域的多语言版本来吸引国际用户。常见用例包括按需翻译用户生成的内容、通信应用的实时翻译，以及社交媒体内容的多语言情感分析。

Amazon Translate 是一项神经机器翻译服务，能够创建比传统统计和基于规则的翻译模型更准确、更流畅的翻译。

## 使用 Amazon Comprehend 对客户支持消息进行分类

客户至上是亚马逊的关键领导原则之一——客户关注对每个业务和行业都很重要。在许多情况下，客户体验在很大程度上受到客户支持质量的影响。在本节中，我们将使用 Amazon Comprehend 对示例客户支持消息的情感进行分类。

文本分类是 NLP 领域的一项热门任务。如前所述，我们可以使用 Amazon Comprehend 作为完全托管的 NLP 服务来实现文本分类，而无需太多机器学习经验。

更广泛地说，Amazon Comprehend 可以从我们的文本文档中识别重要的实体、关键短语、情感、语言和主题。重要的实体包括名称、地点、物品和日期。关键短语包括“早上好”、“谢谢”和“不高兴”。情感包括“积极”、“中立”和“消极”。Amazon Comprehend 目前支持多种语言，并且经常添加新的语言。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_67_0.png)

Amazon Comprehend 还支持一组名为 *Amazon Comprehend Medical* 的医疗保健 API。Amazon Comprehend Medical 已在大量医疗保健数据集上进行了预训练，可以识别医疗状况、药物、检测、治疗、手术、解剖结构和受保护的健康信息。

让我们看看如何使用 Amazon Comprehend 开箱即用的情感分析 API，仅用几行代码就能对示例产品评论进行分类。

首先，让我们使用 Amazon Comprehend 的 `create_document_classifier()` API 创建分类器：

```python
training_job = comprehend.create_document_classifier(
    DocumentClassifierName=comprehend_training_job_name,
    DataAccessRoleArn=iam_role_comprehend_arn,
    InputDataConfig={
        'S3Uri': comprehend_train_s3_uri
    },
    OutputDataConfig={
        'S3Uri': s3_output_job
    },
    LanguageCode='en'
)
```

接下来，让我们使用该分类器，通过 Amazon Comprehend 的 `detect_sentiment()` API 预测一个示例 *正面* 评论的情感：

```python
txt = """I loved it!  I will recommend this to everyone."""
response = comprehend.detect_sentiment(
    Text=txt
)
```

以下是输出结果：

```json
{
    "SentimentScore": {
        "Mixed": 0.030585512690246105,
        "Positive": 0.94992071056365967,
        "Neutral": 0.0141543131828308,
        "Negative": 0.00893945890665054
    },
    "Sentiment": "POSITIVE",
    "LanguageCode": "en"
}
```

接下来，让我们使用该分类器，通过 Amazon Comprehend 的 `detect_sentiment()` API 预测一个示例 *负面* 评论的情感：

```python
txt = """Really bad.  I hope they don't make this anymore."""

response = comprehend.detect_sentiment(
    Text=txt
)
```

以下是 *负面* 评论的输出结果：

```json
{
    "SentimentScore": {
        "Mixed": 0.030585512690246105,
        "Positive": 0.00893945890665054,
        "Neutral": 0.0141543131828308,
        "Negative": 0.94992071056365967
    },
    "Sentiment": "NEGATIVE",
    "LanguageCode": "en"
}
```

使用 Amazon Comprehend Custom Labels，我们可以训练 Amazon Comprehend 来预测特定于我们数据集的自定义标签。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_68_0.png)

在第 3 章中，我们将训练一个自定义的 Amazon Comprehend 模型，将支持消息分类为星级评分（1-5），作为更细粒度的情感分析形式。我们将使用 Amazon Customer Reviews Dataset。

## 使用 Amazon Textract 和 Comprehend 提取简历详情

长期以来，组织一直在努力高效处理半结构化文档，使其易于索引和搜索。文档处理通常需要大量的定制和配置。Amazon Textract 是一项完全托管的服务，可准确地从文档中提取文本，它使用光学字符识别（OCR）和机器学习从扫描的文档中自动提取信息。

Amazon Textract 不仅仅是 OCR，它还使用 NLP 来解析和保存文档中找到的特定单词、短语、日期和数字。结合 Amazon Comprehend，Amazon Textract 可以构建和维护我们文档内容的智能索引。我们还可以使用 Amazon Textract 构建自动化的文档处理工作流，并维护文档存档的合规性。

扫描并解析 PDF 简历后，Amazon Textract 生成此基于文本的版本：

```
NAME
...
LOCATION
...
WORK EXPERIENCE
...
EDUCATION
...
SKILLS
C (Less than 1 year), Database (Less than 1 year),
Database Management (Less than 1 year),
Database Management System (Less than 1 year),
Java (Less than 1 year)
...
TECHNICAL SKILLS
Programming language: C, C++, Java
Oracle PeopleSoft
Internet of Things
Machine Learning
Database Management System
Computer Networks
Operating System worked on: Linux, Windows, Mac
...
NON-TECHNICAL SKILLS
Honest and Hard-Working
Tolerant and Flexible to Different Situations
Polite and Calm
Team-Player
```

让我们训练 Amazon Comprehend 来理解一个特定于我们简历领域的新概念“SKILLS”：

```python
comprehend_client = boto3.client('comprehend')

custom_recognizer_name = 'resume-entity-recognizer-'+ str(int(time.time()))

comprehend_custom_recognizer_response = \
    comprehend_client.create_entity_recognizer(
        RecognizerName = custom_recognizer_name,
        DataAccessRoleArn = iam_role_textract_comprehend_arn,
        InputDataConfig = {
            'EntityTypes': [
                {'Type': 'SKILLS'},
            ],
            'Documents': {
                'S3Uri': comprehend_input_doucuments
            },
            'EntityList': {
                'S3Uri': comprehend_input_entity_list
            }
        },
        LanguageCode='en'
    )
```

使用我们通过 Amazon Comprehend 构建的这个新的 Skills 实体识别器，我们可以对之前使用 Amazon Textract 从 PDF 中提取的基于文本的简历执行实体识别：

```python
# Start a recognizer Job:
custom_recognizer_job_name = 'recognizer-job-'+ str(int(time.time()))

recognizer_response = comprehend_client.start_entities_detection_job(
    InputDataConfig = {
        'S3Uri': s3_test_document,
        'InputFormat': 'ONE_DOC_PER_LINE'
    },
    OutputDataConfig = {
        'S3Uri': s3_test_document_output
    },
    DataAccessRoleArn = iam_role_textract_comprehend_arn,
    JobName = custom_recognizer_job_name,
    EntityRecognizerArn = comprehend_model_response['EntityRecognizerProperties']\
                          ['EntityRecognizerArn'],
    LanguageCode = 'en'
)
```

以下是我们自定义的 Amazon Comprehend 实体识别器的输出结果，其中包含文本、文档中的偏移量、实体类型（SKILLS）以及预测置信度：

| 起始偏移量 | 结束偏移量 | 置信度 | 文本 | 类型 |
|---|---|---|---|---|
| 9 | 39 | 0.9574943836014351 | analytical and problem solving | SKILLS |
| 8 | 11 | 0.7915781756343004 | AWS | SKILLS |
| 33 | 41 | 0.9749685544856893 | Solution | SKILLS |
| 20 | 23 | 0.9997213663311131 | SQL | SKILLS |
| 2 | 13 | 0.9996676358048374 | Programming | SKILLS |
| 25 | 27 | 0.9963501364429431 | C, | SKILLS |
| 28 | 32 | 0.9637213743240001 | C++, | SKILLS |
| 33 | 37 | 0.9984518452247634 | Java | SKILLS |
| 39 | 42 | 0.9986466628533158 | PHP | SKILLS |
| 44 | 54 | 0.9993487072806023 | JavaScript | SKILLS |

## 认知搜索与自然语言理解

我们每个人或多或少都曾为在网站、企业内容管理系统、公司维基或公司文件共享中深埋的相关信息而苦苦搜寻。我们也深知一遍又一遍地重新回答相同常见问题的痛苦。

呈现相关且及时的搜索结果是一个由来已久的问题，催生了许多开源解决方案，包括 Apache Lucene、Apache SOLR 和 Elasticsearch。这些解决方案植根于多年前创建的较旧的自然语言处理技术。在与这些解决方案交互时，我们通常发出关键词搜索，如果输入错误或顺序不当，可能会导致搜索结果不佳。

认知搜索是解决这一古老信息发现难题的现代方案。它基于现代自然语言理解，允许终端用户提出人类自然会问的自然语言问题。

Amazon Kendra 使用机器学习、自然语言理解和认知搜索，以现代方式解决企业搜索问题。我们无需发出需要额外精力提炼的传统关键词搜索，而是可以向 Amazon Kendra 提出完整的自然语言问题，例如“这间办公室的 IT 部门在哪一层？”，并获得诸如“19层”这样的具体答案。

Amazon Kendra 可与多种不同的数据源集成，包括 Amazon S3、SharePoint、Salesforce、ServiceNow、Amazon RDS 数据库、OneDrive 等等。它支持所有类型的数据模式，包括结构化、非结构化和半结构化数据。它还支持多种不同的格式，包括 PDF、HTML、富文本、Microsoft Word 和 PowerPoint。

虽然 Amazon Kendra 开箱即用，提供了针对多个领域优化的各种预训练模型，但我们可以使用自己的数据集来训练 Amazon Kendra，以提高结果的准确性。此外，Amazon Kendra 会根据终端用户的使用模式（包括对特定搜索结果的明确反馈，如点赞和点踩）主动学习并重新训练自身。

结合 Amazon Kendra 和 Lex，我们可以构建一个跨多种设备的支持聊天机器人，以帮助回答常见问题。在此示例中，我们还包含了流行的团队协作工具 Slack，如图 2-3 所示。

![图 2-3. 使用 Slack、Amazon Lex 和 Amazon Kendra 自动回答问题。](img/9bd647f63ec7996208e1a8053ccf3d1a_72_0.png)

以下是 Antje 在一次现场研讨会期间使用 Slackbot 提问的示例对话。聊天机器人回答了与会者的常见问题。这使得研讨会主持人能够专注于需要人工干预的更复杂的问题：

Antje: “你好。”
Slackbot: “你好！有什么可以帮您？”
Antje: “你们会录制这次研讨会吗？”
Slackbot: “是的，这次研讨会正在录制中。”
Antje: “我在哪里可以找到录像？”
Slackbot: “录像将在24小时内分享到 https://youtube.datascienceonaws.com。”
Antje: “你知道如何开始使用 SageMaker 吗？”
Slackbot: “我想您问题的答案是：在 Amazon SageMaker Studio 页面上，在‘Get Started’下，选择‘Quick Start’，然后选择‘Create Studio Domain’。”

## 智能客户支持中心

优质的客户支持对每个行业和企业都至关重要（如前所述，客户至上是亚马逊的一项关键领导原则）。在许多情况下，客户支持直接影响客户对企业的看法。Amazon Connect 是一个云联络中心解决方案，它通过实施机器学习来提供智能联络中心功能。借助 Connect Wisdom，客户支持代理只需输入一个问题，例如“书籍的换货政策是什么？”，Wisdom 就会返回最相关的信息和最佳答案。Wisdom 还会对实时通话记录运行机器学习，以自动识别客户问题并向代理推荐响应。

Contact Lens for Amazon Connect 为 Amazon Connect（一个基于与亚马逊客服相同技术的云联络中心服务）添加了机器学习功能。Contact Lens 使用语音转文本转录、自然语言处理和认知搜索功能来分析客户与代理的互动。

通过自动索引通话记录，Contact Lens 让我们能够搜索特定的词语、短语和情绪——并从记录中编辑敏感信息以避免泄露。Contact Lens 帮助主管实时发现互动中的反复出现的主题，自动培训代理以提高其客户支持技能，并根据客户使用的关键词和短语持续对联系进行分类。

借助 Contact Lens for Amazon Connect，联络中心主管可以全面了解客户与代理的互动、产品反馈趋势以及潜在的合规风险。Amazon Connect 会复制成功的互动，突出显示产品反馈异常，并将不良的客户与代理互动上报给主管。

## 工业 AI 服务与预测性维护

作为 AWS for Industrial 服务组合的一部分，AWS 提供了一系列 AI 服务和硬件，包括 Amazon Lookout for Metrics、Lookout for Vision、Lookout for Equipment、Amazon Monitron 和 AWS Panorama。

我们可以使用 Amazon Lookout for Metrics 创建准确的异常检测模型。上传数据后，Lookout for Metrics 将自动检查数据并构建异常检测模型。如果模型检测到异常，该服务会将相关异常分组并分配一个严重性分数。Lookout for Metrics 内置了到流行数据源的连接器，包括 Amazon S3、Amazon Redshift、Amazon CloudWatch、Amazon RDS 以及各种 SaaS 应用程序。该异常检测模型利用人在环反馈，随着时间的推移不断改进。

我们可以使用 Amazon Lookout for Vision 发现产品缺陷。Lookout for Vision 实现计算机视觉以识别物体中的视觉缺陷。它可以帮助自动检测零件损坏、识别缺失组件或发现生产线中的流程问题。Lookout for Vision 已经配备了一个预训练的异常检测模型。我们只需针对我们特定的图像对其进行微调。

我们可以使用 Amazon Lookout for Equipment 监控设备的健康状况和效率。我们将历史设备传感器数据上传到 Lookout for Equipment，该服务将构建一个自定义的机器学习模型来检测任何异常的设备行为。此外，该服务会自动发送警报，以便我们采取行动。Lookout for Equipment 适用于任何时间序列模拟数据，包括温度、流量等传感器数据。

我们可以使用 Amazon Monitron 实现端到端的预测性维护用例，该用例包括设备传感器、一个用于安全连接到 AWS 的网关设备，以及一个用于分析数据以发现异常机器模式的托管服务。Amazon Monitron 从我们的设备捕获传感器数据，识别健康的传感器模式，并训练一个特定于该设备的机器学习模型。我们可以通过 Amazon Monitron 移动应用程序提供反馈来改进模型，例如。

我们可以通过 AWS Panorama 使我们的本地摄像头支持计算机视觉，该服务附带一个硬件设备，我们可以将其连接到我们的网络和现有摄像头。然后，我们可以将计算机视觉应用程序部署到该设备上，以处理来自连接摄像头的视频流。摄像头设备制造商可以使用 AWS Panorama SDK 来构建在边缘运行计算机视觉模型的新摄像头。

## 使用 AWS IoT 和 Amazon SageMaker 实现家庭自动化

我们生活在一个估计有五十亿人拥有某种移动设备的世界，并且超过一半的互联网流量通过移动设备发生。此外，工业物联网革命在我们的家庭、办公楼、工厂、汽车、船舶、飞机、石油钻机、农田等地方带来了数十亿的连接传感器和设备。

这种向移动和物联网设备发展的趋势也将计算推向了边缘，无论我们需要在数据发送和摄入中央数据湖之前对其进行分析和预处理（例如，出于数据隐私合规原因），还是通过更快地提供应用程序响应来改善用户体验，消除往返云端的延迟。我们也看到越来越多的机器学习在边缘发生。虽然机器学习模型的训练通常需要强大的计算资源，但对这些模型进行推理通常需要的计算能力要少得多。

在边缘执行推理有助于减少延迟和成本，因为我们节省了往返云端的时间。我们还可以更快地捕获和分析预测结果，在本地触发某些操作，或将分析后的数据发送回云端以重新训练和改进我们的机器学习模型。

AWS IoT Greengrass 将模型从 S3 部署到边缘，以便使用边缘本地数据进行预测。AWS IoT Greengrass 还会将模型推理结果同步回 S3 存储桶。然后，这些预测数据可用于重新训练和改进SageMaker 模型。AWS IoT Greengrass 支持空中部署，在每个设备上本地运行，并将 AWS 扩展到这些设备。

图 2-4 展示了一个家庭自动化用例，该用例在名为“边缘设备”的本地家庭自动化服务器上运行 AWS IoT Greengrass。AWS IoT Greengrass 将 SageMaker 模型部署到边缘设备，并使用运行在边缘设备上的边缘版 Lambda 处理从摄像头、电灯开关和灯泡接收的数据。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_75_0.png)

AWS 提供了广泛的服务来在边缘实现机器学习，包括用于将模型部署到边缘的 AWS IoT Greengrass、用于模型优化的 SageMaker Neo，以及用于在边缘管理模型的 SageMaker Edge Manager。我们将在第 9 章深入探讨 SageMaker Neo 和 Edge Manager。

## 从医疗保健文档中提取医疗信息

在医疗保健领域，AWS 提供了许多专用服务。这些服务是专门为医疗保健数据的特点和需求而开发的，并符合医疗保健法规。作为 Amazon AI 符合 HIPAA 资格的医疗保健服务组合的一部分，AWS 提供了 Amazon Comprehend Medical、Amazon Transcribe Medical 和 Amazon HealthLake。

Comprehend Medical 是一项 NLP 服务，专门针对医疗语言进行了预训练。Comprehend Medical 可自动从医疗文本（如医生笔记、临床试验报告或患者健康记录）中提取健康数据。

Transcribe Medical 是一项 ASR 服务，同样针对医疗语言进行了预训练。我们可以使用 Transcribe Medical 将医疗语音转录为文本。通过简单的 API 调用，我们可以自动化临床文档工作流程，甚至为远程医疗添加字幕。

HealthLake 是一个符合快速医疗保健互操作性资源行业标准的安全数据湖。除了存储、索引和转换医疗保健数据外，Amazon HealthLake 还利用机器学习从原始数据（如医疗报告和患者笔记）中识别、理解和提取医疗信息。我们可以使用 Amazon QuickSight、Athena 和 SageMaker 对我们的医疗保健数据运行高级分析和机器学习。

## 自优化和智能云基础设施

到目前为止，我们介绍的 Amazon AI/ML 服务并非唯一提供复杂机器学习的服务。事实上，越来越多的现有 AWS 服务正在通过机器学习能力得到增强，并且在各种用例中推出了新的基于机器学习的服务。让我们快速了解一下其中一些隐藏的瑰宝。

### Amazon EC2 的预测性自动扩展

Amazon EC2（Elastic Compute Cloud 的缩写）在 AWS 云中提供虚拟服务器实例。在这些 Amazon EC2 实例上运行应用程序的挑战之一是如何确保扩展实例数量以服务当前工作负载，基本上是匹配供需。幸运的是，有 Amazon EC2 Auto Scaling，它正好帮助我们解决这个问题。根据需求变化，我们可以配置 Amazon EC2 Auto Scaling 以自动添加或移除计算能力。然而，这种动态扩展方法仍然是反应性的，因为它基于监控的流量和 Amazon EC2 实例利用率指标进行操作。

我们可以更进一步，结合名为 *AWS Auto Scaling* 的服务采取主动方法。AWS Auto Scaling 提供了一个单一界面来设置多个 AWS 服务（包括 Amazon EC2）的自动扩展。它结合了动态扩展和预测性扩展。通过预测性扩展，AWS 使用机器学习算法根据每日和每周趋势预测我们未来的流量，并在预期变化发生之前预配置正确数量的 Amazon EC2 实例，如图 2-5 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_77_0.png)

图 2-5。使用 AWS Auto Scaling 的预测性扩展可预测流量变化，以预配置正确数量的 Amazon EC2 实例。

### 数据流上的异常检测

流技术为我们提供了实时收集、处理和分析数据流的工具。AWS 提供了广泛的流技术选项，包括 Amazon MSK 和 Amazon Kinesis。虽然我们将在第 10 章深入探讨使用 Amazon Kinesis 和 Apache Kafka 的流分析和机器学习，但我们希望强调 Kinesis Data Analytics 作为一种简单而强大的方式，只需几行代码即可创建流应用程序。

Kinesis Data Analytics 提供了内置的异常检测功能，使用 Kinesis Data Analytics 中的随机切割森林函数实时构建机器学习模型，并计算每条消息中数值的异常分数。该分数表示该值与观察到的趋势相比的差异程度。RCF 函数还为每列计算一个归因分数，该分数反映该特定列中数据的异常情况。所有列的所有归因分数之和就是整体异常分数。

### 认知和预测性商业智能

许多机器学习应用程序和模型假设数据已准备好在数据湖中可用（在第 4 章讨论）。然而，实际上，世界上大部分数据都存储和处理在结构化的关系数据库中。为了将机器学习应用于这些结构化数据，我们必须导出数据或开发自定义应用程序来读取数据，然后才能应用任何机器学习。如果我们能直接从业务智能服务、数据仓库或数据库中使用机器学习，那不是很好吗？让我们看看如何在 AWS 上做到这一点。

### 使用 Amazon QuickSight 提出自然语言问题

Amazon QuickSight 是一项商业智能服务，可在 Amazon Redshift、Amazon RDS、Amazon Athena 和 Amazon S3 等数据源上执行交互式查询并构建可视化。QuickSight 还可以通过 QuickSight ML Insights 和 QuickSight Q 检测异常、创建预测并回答我们数据的自然语言问题。

QuickSight ML Insights 运行 RCF 算法，以识别数百万指标、数十亿数据点中的变化。ML Insights 还支持基于观察到的指标进行预测。RCF 算法自动检测我们数据中的季节性模式，排除任何异常值，并填补缺失值。

使用 QuickSight Q，我们可以提出自然语言问题，例如“美国加利福尼亚州最畅销的产品类别是什么？”QuickSight 使用机器学习来理解问题，将问题应用于我们的数据，并创建图表来回答我们的问题，如图 2-6 所示。我们将在第 5 章深入探讨 QuickSight。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_78_0.png)

### 使用 Amazon Redshift 训练和调用 SageMaker 模型

Amazon Redshift 是一个完全托管的数据仓库，允许我们对 PB 级结构化数据运行复杂的分析查询。使用 Amazon Redshift ML，我们可以使用 Amazon Redshift 中的数据，在新数据到达时使用 SageMaker Autopilot 训练模型。SageMaker Autopilot 自动训练、调整和部署模型。然后，我们在 Amazon Redshift 查询中将模型注册并作为用户定义函数调用。图 2-7 展示了如何使用 USING FUNCTION SQL 子句进行预测。我们将在第 3 章展示 Amazon Redshift ML 和 SageMaker Autopilot 的更详细示例。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_79_0.png)

我们可以创建一个 UDF 来使用 Lambda 函数调用任何 AWS 服务。此示例 UDF 调用一个 Lambda 函数：

```
USING FUNCTION invoke_lambda(input VARCHAR)
RETURNS VARCHAR TYPE LAMBDA_INVOKE WITH
(Lambda_name='<LAMBDA_NAME>') SELECT invoke('<INPUT>');
```

### 从 Amazon Aurora SQL 数据库调用 Amazon Comprehend 和 SageMaker 模型

Aurora 是一个兼容 MySQL 和 PostgreSQL 的关系数据库，与 Amazon Comprehend 和 Amazon SageMaker 原生集成，如图 2-8 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_79_1.png)

我们可以在查询中使用内置的SQL函数（配合Amazon Comprehend）或自定义的SQL函数（配合Amazon SageMaker），将机器学习应用于数据。如前面章节所述，我们可以利用Amazon Comprehend对产品评论等进行客户情感分析（内置SQL函数），或者使用Amazon SageMaker集成任何自定义开发的机器学习模型。

假设我们有一个关系型表，其中包含一些示例产品评论：

```sql
CREATE TABLE IF NOT EXISTS product_reviews (
    review_id INT AUTO_INCREMENT PRIMARY KEY,
    review_body VARCHAR(255) NOT NULL
);

INSERT INTO product_reviews (review_body)
VALUES ("Great product!");
INSERT INTO product_reviews (review_body)
VALUES ("It's ok.");
INSERT INTO product_reviews (review_body)
VALUES ("The worst product.");
```

然后，我们可以使用以下内置SQL函数，让Amazon Comprehend为我们返回情感和置信度分数：

```sql
SELECT review_body,
    aws_comprehend_detect_sentiment(review_body, 'en') AS sentiment,
    aws_comprehend_detect_sentiment_confidence(review_body, 'en') AS confidence
FROM product_reviews;
```

这将显示类似以下的结果：

| review_body | sentiment | confidence |
|---|---|---|
| Great product! | POSITIVE | 0.9969872489 |
| It's ok. | POSITIVE | 0.5987234553 |
| The worst product. | NEGATIVE | 0.9876742876 |

## 从Amazon Athena调用SageMaker模型

类似地，我们可以使用Amazon Athena（一项允许我们使用SQL查询存储在Amazon S3中的数据的服务），并直接从这些查询中调用SageMaker机器学习模型进行推理，如图2-9所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_81_0.png)

图2-9. Amazon Athena可以调用SageMaker模型。

我们使用`USING FUNCTION` SQL语句定义一个UDF，该语句调用一个自定义构建的、用于提供情感预测的Amazon SageMaker端点。然后，查询中的任何后续`SELECT`语句都可以引用该函数，将值传递给模型。

这是一个简单的示例：

```sql
USING FUNCTION predict_sentiment(review_body VARCHAR(65535))
    RETURNS VARCHAR(10) TYPE
    SAGEMAKER_INVOKE_ENDPOINT WITH (sagemaker_endpoint = '<ENDPOINT_NAME>')

SELECT predict_sentiment(review_body) AS sentiment
    FROM "dsoaws"."amazon_reviews_tsv"
    WHERE predict_sentiment(review_body)="POSITIVE";
```

## 使用Amazon Neptune对图数据运行预测

Amazon Neptune是一个完全托管的图数据库，允许我们在高度互联的数据集上构建和运行应用程序。Neptune ML实现了图神经网络（GNNs），以利用图数据进行预测。虽然像XGBoost这样的算法是为传统的表格数据集设计的，但GNNs是专门为处理图的复杂性以及潜在数十亿关系而设计的。Neptune ML使用开源的Deep Graph Library和Amazon SageMaker，自动为我们的图数据选择、训练和部署最佳模型。

## 培养下一代AI和ML开发者

Amazon和AWS提供许多项目和服务，帮助培养下一代AI/ML开发者。Amazon的[机器学习大学项目](https://aws.amazon.com/machine-learning/mlu/)（曾用于培训Amazon员工）于2020年向公众开放。AWS培训和认证（T&C）提供广泛的点播和课堂培训课程，帮助准备AWS机器学习专业认证。此外，AWS已与Udacity、Coursera和DeepLearning.AI合作，创建了多个大规模开放在线课程，以提供使用Amazon AI和机器学习技术栈的实践经验。

在本节中，我们将讨论由深度学习驱动的AWS设备，这些设备提供了一种有趣且具有教育意义的方式，让我们能够亲身体验计算机视觉、强化学习和生成对抗网络（GANs）。

面向开发者的设备系列包括：AWS DeepLens、DeepRacer和DeepComposer。AWS DeepLens是一款支持无线连接的深度学习视频摄像头。AWS DeepRacer是一辆由强化学习驱动的完全自主的1/18比例赛车。AWS DeepComposer则是一款由GANs驱动的音乐键盘，可以将我们的旋律转化为原创歌曲。

## 使用AWS DeepLens构建计算机视觉模型

AWS DeepLens是一款支持深度学习的视频摄像头，附带丰富的计算机视觉教程和预构建模型。如果我们想学习如何构建计算机视觉应用并在几分钟内看到初步结果，只需使用众多示例项目中的一个即可，这些项目包含预训练模型和简单的推理函数。摄像头将在设备上针对部署的模型执行本地推理。

如果我们是经验更丰富的开发者，可以在任何支持的深度学习框架（如TensorFlow、Apache MXNet或Caffe）中构建和训练自定义的卷积神经网络（CNN）模型，然后将项目部署到AWS DeepLens设备。图2-10展示了一个典型的AWS DeepLens工作流程。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_82_0.png)

AWS DeepLens既是一个边缘设备，也是一个摄像头。因此，AWS DeepLens运行AWS IoT Greengrass Core，并可以执行自己的Lambda函数。新模型通过AWS IoT Greengrass推送到AWS DeepLens。摄像头捕获输入视频流并产生两个输出流：一个原样传递的设备流，以及一个由部署模型处理视频帧后产生的项目流。

我们部署的任何项目都需要包含一个Lambda函数来处理输入视频帧，也称为*推理Lambda函数*。我们首先将该函数与Lambda运行时和训练好的模型打包在一起。然后，我们使用AWS IoT Greengrass将项目部署到AWS DeepLens设备。

## 使用AWS DeepRacer学习强化学习

AWS DeepRacer是一辆由强化学习驱动的完全自主的1/18比例赛车。该车配备了两个摄像头、一个LIDAR传感器和一个车载计算模块。计算模块执行推理，以便在赛道上驾驶汽车。

强化学习被应用于各种自主决策问题。当[DeepMind](https://www.deepmind.com/)的科学家、工程师和机器学习专家团队在2015年发布了AlphaGo——第一个击败职业人类围棋选手的计算机程序时，它获得了更广泛的普及。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_83_0.png)

围棋是一种古老的策略性棋盘游戏，以其复杂性而闻名。它大约三千年前在中国发明，至今仍被全球业余爱好者和各种职业联赛所使用。

虽然AlphaGo通过与人类选手进行数千局对弈学会了围棋，但随后发布的AlphaGo Zero则通过自我对弈学会了围棋。这再次革新了强化学习领域，因为它表现得比之前的版本更好，并表明模型能够发现新知识并运用非常规策略获胜。

从高层次来看，强化学习是一种机器学习方法，旨在通过智能体与环境的交互，实现自主决策以达到特定目标，如[图2-11](#figure-2-11)所示。学习是通过试错来实现的。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_84_0.png)

图2-11. 强化学习是一种机器学习方法，旨在通过智能体与环境的交互，实现自主决策以达到特定目标。

我们将在第9章深入探讨强化学习，比较生产环境中的模型与多臂老虎机，但现在让我们回到我们的自动驾驶赛车场景。在我们的例子中，智能体是AWS DeepRacer赛车，环境包括赛道布局、行驶路线和交通状况。动作包括向左转向、向右转向、刹车和加速。选择动作是为了最大化一个奖励函数，该函数代表了快速且无事故到达目的地的目标。动作导致状态变化。图2-12展示了AWS DeepRacer的动作、奖励和状态流程。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_84_1.png)

图2-12. AWS DeepRacer根据状态和奖励采取行动。

我们甚至不需要物理赛道或汽车就可以开始。我们可以在AWS DeepRacer控制台中开始训练自定义强化学习模型，并使用AWS DeepRacer模拟器在虚拟赛道上评估我们的模型，如图2-13所示。

## 通过 AWS DeepComposer 理解 GAN

是的，当 AWS 在 2019 年 12 月的年度 AWS re:Invent 大会上推出 AWS DeepComposer 设备时，每个人都显得有些困惑。然而，很快，我们开始听到拉斯维加斯各酒店走廊里传来那些独特的声音。AWS DeepComposer 是一个音乐 USB 键盘，旨在帮助我们学习生成式 AI。它被设计为与 AWS DeepComposer 服务配合使用，将简单的旋律转化为原创歌曲。图 2-14 展示了一个 AWS DeepComposer 设备。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_85_1.png)

图 2-14. AWS DeepComposer 是一个帮助我们学习生成式 AI 的音乐 USB 键盘。来源：*AWS*。

生成式 AI，特别是以 GAN 的形式，用于根据我们提供的输入生成新内容。这种输入可以是图像、文本，或者——是的——音乐。生成式 AI 模型自动发现并学习数据中的模式，并利用这些知识基于其训练数据生成新数据。GAN 使用两个相互竞争的算法——生成器和判别器——来生成新内容，如图 2-15 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_86_0.png)

图 2-15. GAN 利用生成器和判别器算法。

生成器是一个 CNN，它学习根据输入数据的模式创建新内容。判别器是另一个 CNN，经过训练以实际区分真实内容和生成内容。生成器和判别器都通过交替运行进行训练，以迫使生成器创建越来越逼真的内容，同时判别器在识别合成内容与真实内容方面不断改进。

应用于我们的音乐示例，当我们在键盘上演奏一段旋律时，AWS DeepComposer 可以添加最多三个额外的伴奏轨道来创作一首新的乐曲。生成器网络改编自计算机视觉中流行的 U-Net 架构，并已在公开可用的巴赫作品数据集上进行了训练。

## 用量子计算编程自然的操作系统

构建有用的量子应用需要新的技能和一种截然不同的问题解决方法。掌握这些专业知识需要时间，并且需要接触量子技术和编程工具。

Amazon Braket 帮助我们探索量子硬件的潜力，理解量子算法，并为量子未来重新装备。图 2-16 展示了量子计算的飞轮效应，通过更好的硬件、更多的开发者和更多的用例来增长生态系统。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_87_0.png)

图 2-16. 量子计算的飞轮随着 Amazon Braket 而增长。

当今的图形处理单元（GPU）和未来的量子处理单元（QPU）之间有许多相似之处。GPU 通过高度并行的数字计算彻底改变了 AI 和机器学习。GPU 也需要一套不同的技能、库（即 NVIDIA 的 CUDA）和硬件来利用这种大规模并行性。此外，相对于传统上管理更大计算工作流的 CPU 设备，GPU 设备是“片外”的。在 CPU 和 GPU 之间同步数据需要特殊的硬件和软件来适应物理分离。

类似地，QPU 通过大规模并行的量子计算执行计算——其并行度比数字对应物高出许多数量级。此外，QPU 需要一套不同的技能、库和硬件。它们相对于 CPU 是片外的，因此需要特殊的硬件和软件来执行类似于 GPU 的同步操作，如图 2-17 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_88_0.png)

图 2-17. 将 QPU 与经典数字计算机结合使用。

## 量子比特与数字比特

量子比特（qubit）是经典数字比特的量子计算等价物。然而，它们的状态（0 或 1）是概率性的，因此在知道值之前需要执行一次 READ 操作。这种概率性状态被称为“叠加”，是量子计算背后的一个关键原理。

当今可访问的量子计算机大约有 70 到 100 个量子比特。然而，考虑到量子硬件相对“嘈杂”的环境，这些量子比特中有很大一部分需要用于纠错。例如，密码学需要近 6,000 个干净的量子比特才能破解 2048 位 RSA。六千个干净的量子比特大约需要 1,000,000 个纠错冗余量子比特来调整当前量子硬件提供的嘈杂环境。

## 量子霸权与量子计算时代

直到最近，我们一直处于“经典可模拟”阶段，在这个阶段我们可以模拟量子计算机的性能改进。然而，在 2019 年，我们达到了“量子霸权”的点，在这个点上，由于当今数字计算机的限制，我们无法再模拟和衡量量子计算机带来的额外性能改进。

当前的时代被称为*嘈杂中等规模量子*时代。在这个时代，我们试图纠正量子计算环境引入的噪声，这需要非常特定的温度和真空特性。类似于纠错寄存器和 RAM 芯片，我们需要纠错量子比特和 QRAM 才能进入下一个时代，称为*纠错量子计算机*时代，如图 2-18 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_89_0.png)

图 2-18. 量子计算时代。

## 破解密码学

据估计，量子计算机距离破解现代 RSA 密码学只有大约 10 年的时间。如今，密码学之所以有效，是因为我们没有足够的计算能力来执行破解代码所需的数字分解。

然而，据估计，使用 6,000 个“完美”量子比特（无需纠错），我们可以在几分钟内破解 RSA 代码。这很可怕，并催生了“量子感知”或“后量子”密码学，例如 Amazon 的 s2n 开源 TLS 协议实现，它使用后量子密码学而非经典密码学。我们将在第 12 章深入探讨后量子密码学。

## 分子模拟与药物发现

量子计算机具有独特的并行化能力，可以原生地操纵量子力学状态。因此，它们有潜力解决非常重要的问题，例如绘制分子的电子结构。量子模拟可能会导致发现新材料、催化剂、药物和高温超导体。

## 物流与金融优化

优化问题在许多领域无处不在，包括供应链物流和金融服务。从指数级数量的可能选项中找到最优方法可能会耗尽经典数字计算机的资源。量子计算机可以突破这一障碍，加速许多优化技术，包括线性规划算法和蒙特卡洛方法。

## 量子机器学习与 AI

遗憾的是，当今量子计算机在机器学习和 AI 中的应用相当有限。我们已经看到一些线性算法的早期改进，例如支持向量机和主成分分析。我们也看到量子研究启发经典推荐算法改进的例子。未来，纠错量子计算机可能会催生一系列可扩展且高性能的量子机器学习和 AI 模型。

## 使用 Amazon Braket 编程量子计算机

Amazon Braket 支持 Jupyter Notebook，并提供 Python SDK 以允许开发者与量子计算机交互。使用 Python SDK，我们异步地将任务提交到远程 QPU。这类似于我们在计算早期提交作业并“租用”共享计算机来完成这些作业的方式。这也类似于将计算从 CPU 卸载到 GPU。然而，关键区别在于 CPU 和 GPU 共享经典数字基础——QPU 则不然。

以下代码演示了如何构建一个涉及多个量子比特的量子电路。这个示例演示了如何执行“量子隐形传态”，其中信息（*不是物质*）从一个量子比特传输到另一个量子比特，而无需使用经典数字电路或网络电缆：

```python
from braket.aws import AwsDevice
from braket.circuits import Circuit, Gate, Moments
from braket.circuits.instruction import Instruction

device = AwsDevice("arn:aws:braket:::device/qpu/ionq/ionQdevice")

# Alice and Bob initially share a Bell pair.
circ = Circuit();
circ.h([0]);
circ.cnot(0,1);

# Define Alice's encoding scheme.
# Define four possible messages and their gates.
message = {
    "00": Circuit().i(0),
    "01": Circuit().x(0),
    "10": Circuit().z(0),
    "11": Circuit().x(0).z(0)
    }

# Alice selects a message to send.  Let's choose '01'.
m = "01"

# Alice encodes her message by applying the gates defined above.
```

## AWS 量子计算中心

AWS 已与加州理工学院合作建立 AWS 量子计算中心，计划于 2021 年开放。该中心将专注于开发实用的量子应用、纠错量子比特、量子编程模型以及新型量子硬件。

## 提升性能并降低成本

如果我们能够将代码执行速度提升一倍，并将服务器池规模缩减一半，会怎样？我们可能节省大量资金。如果我们能自动检测应用程序中的运维问题，并看到推荐的修复方案以提高可用性呢？减少应用程序停机时间是另一个巨大的成本节约机会。

在本节中，我们将介绍全托管服务 Amazon CodeGuru Reviewer、Amazon CodeGuru Profiler 和 Amazon DevOps Guru。CodeGuru Reviewer 和 Profiler 帮助我们提升代码性能并减少资源需求，而 Amazon DevOps Guru 则帮助检测运维问题并提高应用程序可用性。

## 使用 CodeGuru Reviewer 进行自动代码审查

代码审查是软件开发中众所周知的最佳实践。其理念是由经验更丰富的团队成员审查我们的代码，就代码性能、质量和安全性提供反馈。除了领域专业知识外，这些经验丰富的团队成员还掌握团队编码惯例的隐性知识，并对代码异味有敏锐的洞察力。

然而，有时即使是最资深的团队成员也可能忽略细微的性能瓶颈或异常处理不当的问题。这些审查者通常专注于特定领域的问题，例如领域模型实现不佳或服务集成配置错误。此外，审查者通常局限于代码的静态视图，而非代码运行时的实时指标。CodeGuru 由用于自动代码审查的 CodeGuru Reviewer 和用于监控代码性能的 CodeGuru Profiler 组成。

CodeGuru Reviewer 自动化代码审查流程，并利用基于亚马逊数十万内部代码库以及 GitHub 上 10,000 多个开源项目的数百万行代码训练的机器学习模型提出建议。

我们只需以安全私密的方式将 CodeGuru 指向我们的源代码仓库——CodeGuru 就会开始提出建议。CodeGuru 分析我们源代码仓库中的所有拉取请求，并自动标记关键缺陷，如凭证泄露、资源泄露、并发竞态条件以及 AWS 资源的低效使用。它会建议修改特定代码行以修复缺陷，如图 2-19 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_92_0.png)

图 2-19. CodeGuru Reviewer 分析我们的源代码并添加建议以提升性能并降低成本。

在此案例中，Lambda 函数的原始代码在每次调用时都创建一个新的 DynamoDB 客户端，而不是创建一次客户端并缓存它。如果不进行此更改，我们将在每次调用时不断重新创建相同的 DynamoDB 客户端对象，从而浪费不必要的计算周期和内存寄存器。通过此更改，我们的 Lambda 函数每秒可以处理更多请求，从而减少资源使用并降低成本。

CodeGuru Reviewer 检查 Python 和 Java 的最佳实践，包括连接池和异常处理。Reviewer 包含安全检测器，用于检测安全问题，例如传递给操作系统级 Python 子进程调用的未净化参数。CodeGuru Reviewer 还能识别代码异味、减少技术债务并提高代码库的可维护性。

## 使用 CodeGuru Profiler 提升应用程序性能

CodeGuru Profiler 可以通过分析应用程序运行时配置文件，在运行时检测代码中的瓶颈，标记最耗资源的代码行，并提供智能建议。Profiler 创建可视化图表，如图 2-20 中的火焰图，以帮助我们确定应将时间花在何处来优化性能并节省最多资金。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_93_0.png)

图 2-20. CodeGuru Profiler 生成的火焰图，突出显示代码中的性能瓶颈。

火焰图以人类可读的形式显示调用栈，并包含确切的函数名称。分析火焰图时，我们应深入研究发现的任何平台期。平台期通常表明资源因等待网络或磁盘 I/O 而停滞。理想情况下，我们的火焰图应显示许多狭窄的峰值，而不是大量的平台期。

## 使用 DevOps Guru 提升应用程序可用性

Amazon DevOps Guru 是一项基于机器学习的运维服务，可自动检测应用程序中的运维问题并推荐修复方案。DevOps Guru 分析应用程序指标、日志和事件，以识别任何偏离正常运行模式的行为，例如响应延迟增加、错误率升高和资源使用过度。当识别出此类模式时，DevOps Guru 会发送警报，并附上相关异常摘要、潜在根本原因和可能的解决方案。

## 总结

在本章中，我们展示了多种不同的用例，这些用例可以通过各种 AWS AI 和机器学习服务开箱即用地解决，只需很少或无需代码。无论我们是不太了解机器学习的应用程序开发者，还是希望专注于解决困难机器学习问题的资深数据科学家，亚马逊提供的托管 AI 和机器学习服务都值得探索。

我们可以轻松地使用现成的 AI 服务来丰富我们的应用程序，无论我们的业务用例要求我们将机器学习带到边缘，还是我们刚刚开始 AI/ML 之旅，希望找到一些有趣的教育方式来入门计算机视觉、强化学习或 GANs。

我们还展示了一些如何应用高级 AI 服务的示例，包括用于推荐的 Amazon Personalize 和用于预测需求的 Forecast。

我们展示了机器学习如何驱动许多现有的 AWS 服务，包括预测性 Amazon EC2 自动扩展和预热池。我们还探讨了如何使用 Macie 检测和防止敏感数据泄露，以及如何使用 Amazon Fraud Detector 防止欺诈。我们介绍了如何通过 Amazon Contact Lens for Amazon Connect、Comprehend、Kendra 和 Lex 改善客户支持体验。我们还描述了如何使用 CodeGuru Reviewer、CodeGuru Profiler 和 DevOps Guru 自动化源代码审查并识别性能和成本效益。

在第 3 章中，我们将讨论自动化机器学习的概念。我们将展示如何通过 Amazon SageMaker Autopilot 和 Amazon Comprehend，只需点击几下即可构建预测模型。

# 第 3 章
## 自动化机器学习

在本章中，我们将展示如何使用全托管的 Amazon AI 和机器学习服务，避免为我们的 AI 和机器学习流水线管理自己的基础设施。我们将深入探讨两个用于自动化机器学习的 Amazon 服务：Amazon SageMaker Autopilot 和 Amazon Comprehend，两者都旨在帮助用户只需点击几下即可从其数据集构建强大的预测模型。我们可以使用 SageMaker Autopilot 和 Comprehend，以极低的努力和成本建立基线模型性能。

机器学习从业者通常需要花费数周或数月的时间来构建、训练和调整他们的模型。他们准备数据，并决定使用哪种框架和算法。在迭代过程中，机器学习从业者尝试为他们的数据集和问题类型找到性能最佳的算法。不幸的是，这个过程没有捷径可循。我们仍然需要经验、直觉和耐心来运行大量实验，并为我们的算法和数据集找到最佳的超参数。经验丰富的数据科学家受益于多年的经验和直觉，能够为给定的数据集和问题类型选择最佳算法，但他们仍然需要通过实际的训练运行和反复的模型验证来验证他们的直觉。

如果我们能够使用一项服务，只需单击一下，就能为我们的数据集找到最佳算法，训练和调整模型，并将模型部署到生产环境，会怎样？Amazon SageMaker Autopilot 简化了模型训练和调整过程，并加速了整个模型开发生命周期。通过减少在特征选择和超参数调整（HPT）等样板生命周期阶段花费的时间，我们可以将更多时间投入到特定领域的问题上。

通过分析我们存储在 S3 中的数据，SageMaker Autopilot 基于亚马逊多年的人工智能和机器学习经验，探索不同的算法和配置。SageMaker Autopilot 比较各种回归、分类和深度学习算法，以找到最适合我们数据集和问题类型的算法。

模型候选方案由SageMaker Autopilot通过一组自动生成的Jupyter笔记本和Python脚本进行汇总。我们对这些生成的笔记本和脚本拥有完全的控制权。我们可以修改它们、实现自动化，并与同事分享。我们可以根据对模型准确性、模型大小和预测延迟的期望平衡来选择最佳的模型候选方案。

## 使用SageMaker Autopilot进行自动化机器学习

我们通过在S3存储桶中以表格CSV文件的形式提供原始数据来配置SageMaker Autopilot作业。我们还需要告诉SageMaker Autopilot哪一列是目标列。然后，SageMaker Autopilot应用自动化机器学习技术来分析数据，为我们的数据集识别最佳算法，并生成最佳的模型候选方案。

SageMaker Autopilot分析并平衡数据集，并将数据集拆分为训练集/验证集。根据我们试图预测的目标属性，SageMaker Autopilot会自动识别机器学习问题类型，例如回归、二元分类或多类分类。然后，SageMaker Autopilot会根据问题类型比较一组算法。算法选择包括逻辑回归、线性回归、XGBoost、神经网络等。

SageMaker Autopilot生成代码以执行特定于每个算法的一组模型管道。生成的代码包括数据转换、模型训练和模型调优。由于SageMaker Autopilot是透明的，我们可以完全访问这些生成的代码，以便自行复现。我们甚至可以随时修改代码并重新运行管道。

在并行训练和调优生成的管道之后，SageMaker Autopilot会根据客观指标（如准确性、AUC和F1分数等）对训练好的模型进行排名。

SageMaker Autopilot采用透明的方法实现AutoML。在非透明方法中，如图3-1所示，我们无法控制或了解所选算法、应用的数据转换或超参数选择。我们将自动化机器学习（AutoML）服务指向我们的数据，并接收一个训练好的模型。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_98_0.png)

图3-1。对于许多AutoML服务，我们无法了解所选算法、应用的数据转换或超参数选择。

这使得理解、解释和复现模型变得困难。许多AutoML解决方案都实现了这种非透明方法。相比之下，SageMaker Autopilot在整个数据分析、特征工程和模型调优步骤中记录并共享其发现。

SageMaker Autopilot不仅共享模型；它还记录所有观察到的指标，并生成Jupyter笔记本，其中包含复现模型管道的代码，如图3-2所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_98_1.png)

图3-2。SageMaker Autopilot生成Jupyter笔记本、特征工程脚本和模型代码。

数据分析步骤识别潜在的数据质量问题，例如如果不处理可能影响模型性能的缺失值。数据探索笔记本包含数据分析步骤的结果。SageMaker Autopilot还会生成另一个Jupyter笔记本，其中包含所有管道定义，以提供透明度和可复现性。候选定义笔记本重点介绍了学习我们给定数据集的最佳算法，以及将我们的数据集与每个算法一起使用所需的代码和配置。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_98_2.png)

两个Jupyter笔记本在第一个数据分析步骤后即可使用。我们可以将Autopilot配置为仅执行“试运行”并在该步骤后停止。

## 使用SageMaker Autopilot跟踪实验

SageMaker Autopilot使用SageMaker Experiments来跟踪所有数据分析、特征工程和模型训练/调优作业。这个更广泛的Amazon SageMaker ML服务家族的功能帮助我们组织、跟踪、比较和评估机器学习实验。SageMaker Experiments支持跨ML生命周期所有阶段的模型版本控制和谱系跟踪。

一个SageMaker Experiment由多个trial组成。一个trial是一组步骤的集合，包括数据预处理、模型训练和模型调优。SageMaker Experiments还提供跨S3位置、算法、超参数、训练好的模型和模型性能指标的谱系跟踪。

我们可以通过UI或使用SDK（例如[Amazon SageMaker Python SDK](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-python-sdk.html)或[AWS SDK for Python (Boto3)](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/index.html)）来探索和管理SageMaker Autopilot实验和trial。

> SageMaker SDK是基于Boto3的高级、特定于SageMaker的抽象层，是SageMaker模型开发和管理的首选。

## 使用SageMaker Autopilot训练和部署文本分类器

让我们创建一个SageMaker Autopilot实验，以构建一个自定义文本分类器，对我们销售的产品的社交反馈进行分类。产品反馈来自各种在线渠道，例如我们的网站、合作伙伴网站、社交媒体、客户支持电子邮件等。我们捕获产品反馈，并希望我们的模型将反馈分类为星级评级类别，其中5代表最佳反馈，1代表最差反馈。

作为输入数据，我们利用[Amazon Customer Reviews Dataset](https://s3.amazonaws.com/amazon-reviews-pds/readme.html)中的样本。该数据集包含1995年至2015年Amazon.com上超过1.5亿条产品评论。这些产品评论和星级评级是Amazon.com上受欢迎的客户功能。我们将在第4章和第5章更详细地描述和探索这个数据集。现在，我们专注于`review_body`（特征）和`star_rating`（预测标签）。

## 使用SageMaker Autopilot UI进行训练和部署

SageMaker Autopilot UI集成在SageMaker Studio中，这是一个IDE，提供了一个单一的、基于Web的可视化界面，我们可以在其中进行机器学习开发。只需导航到AWS控制台中的Amazon SageMaker，然后单击SageMaker Studio。然后按照说明设置SageMaker Studio并单击Open Studio。

这将带我们进入SageMaker Studio UI，我们可以通过Experiments and trials菜单访问SageMaker Autopilot UI。在那里，我们可以单击Create Experiment来创建和配置我们的第一个SageMaker Autopilot实验。

为了准备我们的SageMaker Autopilot实验，我们使用Amazon Customer Reviews Dataset的一个子集来训练我们的模型。我们希望训练一个分类器模型，根据给定的review_body预测star_rating。我们创建了输入CSV文件，其中包含star_rating作为我们的标签/目标列，以及包含产品反馈的review_body列：

```
star_rating,review_body
5,"GOOD, GREAT, WONDERFUL"
2,"It isn't as user friendly as TurboTax."
4,"Pretty easy to use. No issues."
...
```

在其他场景中，我们可能希望使用数据集中的更多列，并让SageMaker Autopilot通过自动特征选择来选择最重要的列。然而，在我们的示例中，我们保持简单，使用star_rating和review_body列来专注于创建Autopilot实验的步骤。

接下来，我们使用几个输入参数配置SageMaker Autopilot实验，这些参数定义了数据集、要预测的目标列，以及可选的问题类型（如二元分类、多类分类或回归）。如果我们不指定问题类型，SageMaker Autopilot可以根据它在目标列中找到的值自动确定问题类型：

*实验名称*
用于标识实验的名称，例如*amazon-customer-reviews*。

*输入数据位置*
训练数据的S3路径，例如*s3://<MY-S3-BUCKET>/data/amazon_reviews_us_Digital_Software_v1_00_header.csv*。

*目标*
我们要预测的目标列，例如*star_rating*。

*输出数据位置*
用于存储生成的输出（如模型和其他工件）的S3路径，例如*s3://<MY-S3-BUCKET>/autopilot/output*。

## 问题类型
机器学习问题类型，例如二元分类、多元分类和回归。默认值“自动”允许 SageMaker Autopilot 根据给定的输入数据（包括分类数据）自行选择。

## 运行完整实验
我们可以选择运行完整实验，或者仅生成数据探索和候选定义笔记本作为数据分析阶段的一部分。在这种情况下，SageMaker Autopilot 会在数据分析阶段后停止，不会运行特征工程、模型训练和调优步骤。

让我们点击“创建实验”并启动我们的第一个 SageMaker Autopilot 任务。我们可以通过 SageMaker Studio 的 Autopilot 界面观察任务的进度，包括预处理、候选生成、特征工程和模型调优。一旦 SageMaker Autopilot 完成候选生成阶段，我们可以在界面中看到两个生成的笔记本链接：候选生成和数据探索。

我们可以直接从界面下载这些文件，或者直接从 S3 自动化下载。我们可以在以下结构中找到生成的笔记本、代码和转换后的数据：

```
amazon-customer-reviews/
    sagemaker-automl-candidates/
        ...
            generated_module/
                candidate_data_processors/
                    dpp0.py
                    dpp1.py
                    ...
            notebooks/
                SageMakerAutopilotCandidateDefinitionNotebook.ipynb
                SageMakerAutopilotDataExplorationNotebook.ipynb
                ...
    data-processor-models/
        amazon-cus-dpp0-1-xxx/
            output/model.tar.gz
        amazon-cus-dpp1-1-xxx/
            output/model.tar.gz
        ...
    preprocessed-data/
        header/
        headers.csv
    tuning_data/
        train/
            chunk_20.csv
            chunk_21.csv
            ...
        validation/
            chunk_0.csv
            chunk_1.csv
            ...
```

当特征工程阶段开始时，我们将在 AWS 控制台或 SageMaker Studio 中直接看到 SageMaker 训练任务。每个训练任务都是一个模型候选和数据预处理器（dpp）代码的组合，命名为 dpp0 到 dpp9。我们可以将这些训练任务视为 SageMaker Autopilot 构建的 10 个机器学习管道，以找到性能最佳的模型。我们可以选择任何训练任务来查看任务状态、配置、参数和日志文件。我们将在第 6 章深入探讨特征工程，在第 7 章探讨 SageMaker 训练任务。

特征工程阶段完成后，我们可以直接在 S3 中按管道分组查看转换后的数据。数据已被分成更小的块，并分割成单独的训练和验证数据集，如下所示：

```
transformed-data/
    dpp0/
        rpb/
            train/
                chunk_20.csv_out
                chunk_21.csv_out
                ...
            validation/
                chunk_0.csv_out
                chunk_1.csv_out
                ...
    dpp1/
        csv/
            train/
                chunk_20.csv_out
                chunk_21.csv_out
                ...
            validation/
                chunk_0.csv_out
                chunk_1.csv_out
                ...
    ...
    dpp9/
```

最后，SageMaker Autopilot 运行模型调优阶段，我们开始在 SageMaker Studio 的 Autopilot 界面中看到试验出现。模型调优阶段会创建一个 SageMaker 超参数调优任务。HPT，或通常称为超参数优化（HPO），是 Amazon SageMaker 原生支持的，并且可以在 SageMaker Autopilot 之外用于自定义模型的独立 HPT 任务，我们将在第 8 章中看到。

SageMaker 超参数调优任务通过使用我们指定的算法和超参数范围，在我们的数据集上运行许多训练任务来找到模型的最佳版本。SageMaker 支持多种 HPT 算法，包括随机搜索和贝叶斯搜索。使用随机搜索时，SageMaker 从我们指定的范围中随机选择超参数组合。使用贝叶斯搜索时，SageMaker 将调优视为一个回归问题。我们将在第 8 章探讨 SageMaker 的自动模型调优功能。

我们可以在 SageMaker 训练任务界面或 SageMaker Studio 中直接找到相应的训练任务。同样，我们可以点击并检查任何这些任务以查看任务状态、配置、参数和日志文件。回到 SageMaker Autopilot 界面，我们可以检查试验。

SageMaker Autopilot 的四个试验组件构成了以下任务的管道：

- **处理任务**：将数据分割为训练和验证数据，并分离标题数据。
- **训练任务**：使用先前分割的训练和验证数据以及每个模型候选的数据预处理器代码（dpp[0-9].py）训练批量转换模型。
- **批量转换任务**：将原始数据转换为特征。
- **调优任务**：通过优化算法配置和参数，使用先前转换的特定于算法的特征找到性能最佳的模型候选。

这四个组件通过跟踪所有超参数、输入数据集和输出工件来保留模型的谱系。模型调优步骤完成后，我们可以在 S3 存储桶中找到最终输出和模型候选，按模型候选管道组织：

```
tuning/
    amazon-cus-dpp0-xgb/
        tuning-job-1-8fc3bb8155c645f282-001-da2b6b8b/
            output/model.tar.gz
        tuning-job-1-8fc3bb8155c645f282-004-911d2130/
            output/model.tar.gz
        tuning-job-1-8fc3bb8155c645f282-012-1ea8b599/
            output/model.tar.gz
    ...
    amazon-cus-dpp3-ll/
    ...
    amazon-cus-dpp9-xgb/
```

请注意，管道名称（即 amazon-cus-dpp0-xgb）方便地包含了所使用设置的信息（dpp0 = 数据预处理器管道 dpp0，xgb = 选择的算法 XGBoost）。除了以编程方式检索性能最佳的模型外，我们还可以使用 SageMaker Studio 的 Autopilot 界面直观地突出显示最佳模型。

将此模型部署到生产环境现在就像右键单击名称并选择“部署模型”操作一样简单。我们只需要为端点命名，选择要部署模型的 AWS 实例类型（例如 ml.m5.xlarge），并定义要为模型提供服务的实例数量。

> 这里有一个 Amazon SageMaker 支持的所有 AWS 实例类型及其性能特征的概述。请注意，这些实例的名称以 ml. 开头。

或者，我们可以为部署的模型启用所有预测请求和响应的数据捕获。我们现在可以点击“部署模型”并观察模型端点的创建。一旦端点显示为 *In Service*，我们就可以调用端点来提供预测。

这是一个简单的 Python 代码片段，展示了如何调用部署到 SageMaker 端点的模型。我们传递一个示例评论（“I loved it!”）并查看模型选择的星级评分。请记住，星级评分 1 是最差的，5 是最好的：

```python
import boto3
sagemaker_runtime = boto3.client('sagemaker-runtime')
csv_line_predict = """I loved it!"""
ep_name = 'reviews-endpoint'

response = sagemaker_runtime.invoke_endpoint(
    EndpointName=ep_name,
    ContentType='text/csv',
    Accept='text/csv',
    Body=csv_line_predict)

response_body = response['Body'].read().decode('utf-8').strip()
print(response_body)
```

以下是模型预测的星级评分：

"5"

我们的模型成功地将评论分类为 5 星评级。

# 使用 SageMaker Autopilot Python SDK 训练和部署模型

除了使用前面的 SageMaker Autopilot 界面外，我们还可以使用 Python SDK 启动 SageMaker Autopilot 任务，只需几行代码即可训练和部署文本分类器，如下所示：import boto3
import sagemaker

session = sagemaker.Session(default_bucket="dsoaws-amazon-reviews")
bucket = session.default_bucket()
role = sagemaker.get_execution_role()
region = boto3.Session().region_name

sm = boto3.Session().client(service_name='sagemaker',
                            region_name=region)

我们可以指定要探索的模型候选数量，并为每个训练任务和整个 SageMaker Autopilot 任务设置最大运行时间（以秒为单位）：

```
max_candidates = 3

job_config = {
    'CompletionCriteria': {
        'MaxRuntimePerTrainingJobInSeconds': 600,
        'MaxCandidates': max_candidates,
        'MaxAutoMLJobRuntimeInSeconds': 3600
    },
}
```

与 SageMaker Autopilot UI 配置类似，我们提供一个 S3 输入和输出位置，并定义用于预测的目标属性：

```
input_data_config = [
    {
        'DataSource': {
            'S3DataSource': {
                'S3DataType': 'S3Prefix',
                'S3Uri': 's3://<BUCKET>/amazon_reviews.csv'
            }
        },
        'TargetAttributeName': 'star_rating'
    }
]

output_data_config = {
    'S3OutputPath': 's3://<BUCKET>/autopilot/output/'
}
```

接下来，我们创建 SageMaker Autopilot 任务。请注意，我们在 SageMaker Autopilot 任务名称中添加了时间戳，这有助于保持任务的唯一性并便于跟踪。我们传递任务名称、输入/输出配置、任务配置和执行角色。执行角色是 AWS 身份和访问管理（IAM）服务的一部分，用于管理服务访问权限：

```
from time import gmtime, strftime, sleep
timestamp_suffix = strftime('%d-%H-%M-%S', gmtime())

auto_ml_job_name = 'automl-dm-' + timestamp_suffix

sm.create_auto_ml_job(AutoMLJobName=auto_ml_job_name,
                     InputDataConfig=input_data_config,
                     OutputDataConfig=output_data_config,
                     AutoMLJobConfig=job_config,
                     RoleArn=role)
```

SageMaker Autopilot 任务已创建，并具有一个唯一标识符，之前描述为 AutoMLJobArn。ARN（Amazon 资源名称）通常以 `arn:partition:service:region:account-id:resource-id` 的形式编码。ARN 在所有 AWS 服务中用于明确指定资源。

我们可以轮询 SageMaker Autopilot 任务状态，并检查数据分析步骤是否已完成：

```
job = sm.describe_auto_ml_job(AutoMLJobName=auto_ml_job_name)
job_status = job['AutoMLJobStatus']
job_sec_status = job['AutoMLJobSecondaryStatus']

if job_status not in ('Stopped', 'Failed'):
    while job_status in ('InProgress') and job_sec_status in ('AnalyzingData'):
        job = sm.describe_auto_ml_job(AutoMLJobName=auto_ml_job_name)
        job_status = job['AutoMLJobStatus']
        job_sec_status = job['AutoMLJobSecondaryStatus']
        print(job_status, job_sec_status)
        sleep(30)
    print("Data analysis complete")

print(job)
```

代码将返回以下输出（已缩短）：

```
InProgress AnalyzingData
InProgress AnalyzingData
...
Data analysis complete
```

类似地，我们可以查询 `job_sec_status in ('FeatureEngineering')` 和 `job_sec_status in ('ModelTuning')`，以获取 SageMaker Autopilot 的后续两个步骤。

一旦 SageMaker Autopilot 任务完成，我们可以列出所有模型候选：

```
candidates = sm.list_candidates_for_auto_ml_job(AutoMLJobName=auto_ml_job_name,
                            SortBy='FinalObjectiveMetricValue')['Candidates']

for index, candidate in enumerate(candidates):
    print(str(index) + " "
          + candidate['CandidateName'] + " "
          + str(candidate['FinalAutoMLJobObjectiveMetric']['Value']))
```

这将生成类似于以下内容的输出：

```
0  tuning-job-1-655f4ef810d441d4a8-003-b80f5233  0.4437510073184967
1  tuning-job-1-655f4ef810d441d4a8-001-7c10cb15  0.29365700483322144
2  tuning-job-1-655f4ef810d441d4a8-002-31088991  0.2874149978160858
```

我们还可以检索最佳候选：

```
best_candidate = \
    sm.describe_auto_ml_job(AutoMLJobName=auto_ml_job_name)['BestCandidate']

best_candidate_identifier = best_candidate['CandidateName']

print("Candidate name: " + best_candidate_identifier)

print("Metric name: " + \
    best_candidate['FinalAutoMLJobObjectiveMetric']['MetricName'])

print("Metric value: " + \
    str(best_candidate['FinalAutoMLJobObjectiveMetric']['Value']))
```

这将生成类似于以下内容的输出：

```
Candidate name: tuning-job-1-655f4ef810d441d4a8-003-b80f5233
Metric name: validation:accuracy
Metric value: 0.4437510073184967
```

现在，让我们将最佳模型部署为 REST 端点。首先，我们需要创建一个模型对象：

```
model_name = 'automl-dm-model-' + timestamp_suffix

model_arn = sm.create_model(Containers=best_candidate['InferenceContainers'],
                           ModelName=model_name,
                           ExecutionRoleArn=role)

print('Best candidate model ARN: ', model_arn['ModelArn'])
```

输出应类似于以下内容：

```
Best candidate model ARN:
arn:aws:sagemaker:<region>:<account_id>:model/automl-dm-model-01-16-34-00
```

前面的代码揭示了 UI 中隐藏的另一个细节。当我们将模型部署为 REST 端点时，我们实际上部署的是一个完整的推理管道。该推理管道由三个容器组成。

*数据转换容器*
这本质上是“请求处理器”，它将应用程序输入（例如，`review_body`）转换为模型识别的格式（即 NumPy 数组或张量）。该容器托管了 SageMaker Autopilot 为特征工程步骤训练的模型。

*算法容器*
此容器托管实际提供预测的模型。

*逆标签转换器容器*
这是“响应处理器”，它将特定于算法的输出（即 NumPy 数组或张量）转换回调用者识别的格式（例如，`star_rating`）。

图 3-3 展示了推理管道的一个示例。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_108_0.png)

我们将评论作为原始文本传递，数据转换容器将文本转换为 TF/IDF 向量。TF/IDF 代表*词频-逆文档频率*，它使更常见的术语权重降低，更独特的术语权重增加。TF/IDF 编码了一个词在文档集合中与文档的相关性。

算法容器处理输入并预测星级评分。请注意，我们示例中的算法将预测结果作为从 0 开始的索引值返回。逆标签转换器容器的任务是将索引（0,1,2,3,4）映射到正确的星级评分标签（1,2,3,4,5）。

要部署推理管道，我们需要创建一个端点配置：

```
# EndpointConfig name
timestamp_suffix = strftime('%d-%H-%M-%S', gmtime())
epc_name = 'automl-dm-epc-' + timestamp_suffix

# Endpoint name
ep_name = 'automl-dm-ep-' + timestamp_suffix
variant_name = 'automl-dm-variant-' + timestamp_suffix

ep_config = sm.create_endpoint_config(
    EndpointConfigName = epc_name,
    ProductionVariants=[{
        'InstanceType': 'ml.c5.2xlarge',
        'InitialInstanceCount': 1,
        'ModelName': model_name,
        'VariantName': variant_name}])

create_endpoint_response = sm.create_endpoint(
    EndpointName=ep_name,
    EndpointConfigName=epc_name)
```

SageMaker Autopilot 现在正在部署推理管道。让我们查询端点状态，以查看管道何时成功投入服务：

```
response = sm.describe_endpoint(EndpointName=autopilot_endpoint_name)
status = response['EndpointStatus']

print("Arn: " + response['EndpointArn'])
print("Status: " + status)
```

几分钟后，输出应类似于以下内容：

```
Arn: arn:aws:sagemaker:<region>:<account_id>:endpoint/automl-dm-ep-19-13-29-52
Status: InService
```

我们现在可以调用端点并运行一个示例预测。我们传递评论“It's OK.”，以查看模型预测的星级类别：

```
sagemaker_runtime = boto3.client('sagemaker-runtime')
csv_line_predict = """It's OK."""

response = sagemaker_runtime.invoke_endpoint(
    EndpointName=ep_name,
    ContentType='text/csv',
    Accept='text/csv',
    Body=csv_line_predict)

response_body = response['Body'].read().decode('utf-8').strip()
```

让我们打印响应：

```
response_body
'3'
```

我们的端点已成功将此示例评论分类为 3 星评级。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_109_0.png)

我们可以再次检查 S3 输出位置，以获取所有生成的模型、代码和其他工件，包括数据探索笔记本和候选定义笔记本。

使用 SageMaker SDK 调用我们的模型只是其中一种选择。AWS 中还有更多可用的服务集成。在下一节中，我们将描述如何使用 Amazon Athena 在 SQL 查询中运行实时预测。

## 使用 Amazon Athena 和 SageMaker Autopilot 进行预测

Amazon Athena 是一项交互式查询服务，允许我们使用标准 SQL 分析存储在 S3 中的数据。由于 Athena 是无服务器的，我们无需管理任何基础设施，只需为运行的查询付费。借助 Athena，我们可以查询大量数据（TB 级别），而无需将数据移动到关系数据库中。现在，我们可以通过调用 SageMaker 模型端点来丰富我们的 SQL 查询，并接收模型预测结果。

要从 Athena 调用 SageMaker，我们需要使用 `USING FUNCTION` 子句定义一个函数，如图 3-4 所示。随后的任何 `SELECT` 语句都可以引用该函数来调用模型预测。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_110_0.png)

这是一个简单的 SQL 查询示例，它从名为 `dsoaws.product_reviews` 的 Athena 表中选择产品评论。函数 `predict_star_rating` 随后调用名为 `reviews` 的 SageMaker 端点来提供预测：

```
USING FUNCTION predict_star_rating(review_body VARCHAR)
    RETURNS VARCHAR TYPE
    SAGEMAKER_INVOKE_ENDPOINT WITH (sagemaker_endpoint = 'reviews')

SELECT review_id, review_body,
       predict_star_rating(REPLACE(review_body, ',', ' '))
           AS predicted_star_rating
FROM dsoaws.product_reviews
```

结果应与此类似（已缩短）：

| review_id | review_body | predicted_star_rating |
|---|---|---|
| R23CFDQ6SLMET | The photographs of this book is a let down. I ... | 1 |
| R1301KYAYKX8FU | This is my go-to commentary for all of my semi... | 5 |
| R1CKM3AKI920D7 | I can't believe I get to be the first to tell ... | 5 |
| R6CYWHAHSR9H | There's Something About Christmas / Debbie Mac... | 5 |
| R1T1CCMH2N9LBJ | This revised edition by Murray Straus is an ex... | 1 |
| ... | ... | ... |

此示例展示了使用简单的 SQL 查询，通过机器学习预测结果来丰富我们的 S3 数据是多么容易。

## 使用 Amazon Redshift ML 和 SageMaker Autopilot 进行训练和预测

Amazon Redshift 是一个完全托管的数据仓库，允许我们对 PB 级结构化数据运行复杂的分析查询。借助 Amazon Redshift ML，我们可以使用 Amazon Redshift 中的数据，在新数据到达时使用 SageMaker Autopilot 创建和训练模型。以下是使用从 Amazon Redshift 查询中检索的训练数据来训练文本分类器模型的代码。`SELECT` 语句指向我们希望用作模型训练数据的 Amazon Redshift 中的数据。`TARGET` 关键字定义要预测的列。`FUNCTION` 关键字定义用于在 Amazon Redshift 预测查询中调用模型的函数名称：

```
CREATE MODEL dsoaws.predict_star_rating
FROM (SELECT review_body,
              star_rating
       FROM dsoaws.amazon_reviews_tsv_2015)
TARGET star_rating
FUNCTION predict_star_rating
IAM_ROLE '<ROLE_ARN>'
SETTINGS (
  S3_BUCKET '<BUCKET_NAME>'
);
```

前面的语句执行一个 Amazon Redshift 查询，将选定的数据导出到 S3，并触发一个 SageMaker Autopilot 作业来生成和部署模型。然后，Amazon Redshift ML 将训练好的模型和函数部署到我们名为 `predict_star_rating` 的 Amazon Redshift 集群中。

要使用我们训练好的 Amazon Customer Reviews 文本分类器模型进行预测，我们查询 Amazon Redshift 中的 `review_body` 列并预测 `star_rating`，如下所示：

```
SELECT review_body,
       predict_star_rating(review_body) AS "predicted_star_rating"
FROM dsoaws.amazon_reviews_tsv_2015
```

以下是展示 Amazon Redshift ML 的示例查询结果：

| review_body | predicted_star_rating |
|---|---|
| I love this product! | 5 |
| It's ok. | 3 |
| This product is terrible. | 1 |

## 使用 Amazon Comprehend 进行自动化机器学习

Amazon Comprehend 是一项完全托管的 AI 服务，用于自然语言处理（NLP）任务，它使用 AutoML 为我们的数据集找到最佳模型。Amazon Comprehend 以文本文档作为输入，并识别实体、关键短语、语言和情感。随着新的语言模型被发现并集成到托管服务中，Amazon Comprehend 持续改进。

## 使用 Amazon Comprehend 的内置模型进行预测

情感分析是一项文本分类任务，它预测给定输入文本的积极、消极或中性情感。例如，如果我们想分析产品评论并从社交流中识别产品质量问题，这将非常有帮助。

让我们使用 Amazon Comprehend 来实现这个文本分类器。作为输入数据，我们利用 Amazon Customer Reviews 数据集的一个子集。我们希望 Amazon Comprehend 对提供的评论进行情感分类。Comprehend UI 是最简单的入门方式。我们可以粘贴任何文本，Amazon Comprehend 将使用内置模型实时分析输入。让我们用一个示例产品评论来测试，例如 “I loved it! I will recommend this to everyone.” 点击 Analyze 后，我们在 Insights 选项卡下看到积极情感的预测和预测置信度分数。该分数告诉我们，Amazon Comprehend 有 99% 的把握认为我们的示例评论具有积极情感。现在，让我们再次实现一个将我们的产品评论分类为星级评分的自定义模型。

## 使用 Amazon Comprehend UI 训练和部署自定义模型

Comprehend Custom 是自动化机器学习的一个示例，它使从业者能够将 Amazon Comprehend 的内置模型微调到特定数据集。让我们重用上一个 SageMaker Autopilot 示例中的 Amazon Customer Reviews 数据集文件作为我们的训练数据：

```
star_rating,review_body
5,"GOOD, GREAT, WONDERFUL"
2,"It isn't as user friendly as TurboTax"
4,"Pretty easy to use. No issues."
...
```

我们可以使用 Comprehend UI 通过提供自定义分类器的名称、选择多类别模式并输入训练数据的路径来训练自定义多类别文本分类器。接下来，我们定义存储训练模型输出的 S3 位置，并选择一个具有访问该 S3 位置权限的 IAM 角色。然后，我们点击 Train classifier 开始训练过程。我们现在看到自定义分类器出现在 UI 中，状态为 Submitted，不久后状态变为 Training。

一旦分类器显示为 Trained，我们就可以将其部署为 Comprehend 端点来提供预测。只需选择训练好的模型并点击 Actions。为端点命名并点击 Create Endpoint。在 Comprehend UI 中，导航到 Real-time analysis 并选择分析类型 Custom。从端点下拉列表中选择自定义端点。Amazon Comprehend 现在可以使用自定义文本分类器模型分析输入文本。让我们粘贴评论 “Really bad. I hope they don't make this anymore.” 并点击 Analyze。

我们可以在结果中看到，我们的自定义模型现在将输入文本分类为 1 到 5 的星级评分（5 为最佳评分）。在此示例中，模型有 76% 的把握认为该评论属于 2 星评级。

只需点击几下，我们就在 Amazon Customer Reviews 数据集上训练了一个 Comprehend Custom 模型，以从评论文本中预测星级评分。这就是 Amazon AI 服务的强大之处。

## 使用 Amazon Comprehend Python SDK 训练和部署自定义模型

我们也可以通过编程方式与 Amazon Comprehend 交互。让我们使用 Amazon Comprehend Python SDK 来训练和部署自定义分类器：

```
import boto3
comprehend = boto3.client('comprehend')

# Create a unique timestamp ID to attach to our training job name
import datetime
id = str(datetime.datetime.now().strftime("%s"))

# Start training job
training_job = comprehend.create_document_classifier(
    DocumentClassifierName='Amazon-Customer-Reviews-Classifier-'+ id,
    DataAccessRoleArn=iam_role_comprehend_arn,
    InputDataConfig={
        'S3Uri': 's3://<bucket>/<path>/amazon_reviews.csv'
    },
    OutputDataConfig={
        'S3Uri': 's3://<bucket>/<path>/model/outputs'
    },
```

输入参数如下：

**DocumentClassifierName**
自定义模型的名称

**DataAccessRoleArn**
授予 Amazon Comprehend 对输入数据读取权限的 IAM 角色的 ARN

**InputDataConfig**
指定训练数据的格式和位置（S3Uri：训练数据的 S3 路径）

**OutputDataConfig**
指定模型输出的位置（S3Uri：模型输出的 S3 路径）

**LanguageCode**
训练数据的语言

训练任务现在将运行一段时间，具体取决于要处理的训练数据量。完成后，我们可以部署一个带有自定义分类器的端点来提供预测服务。

要部署自定义模型，我们首先需要找到需要引用的模型的 ARN：

```
model_arn = training_job['DocumentClassifierArn']
```

有了 `model_arn`，我们现在可以创建一个模型端点：

```
inference_endpoint_response = comprehend.create_endpoint(
    EndpointName='comprehend-inference-endpoint',
    ModelArn = model_arn,
    DesiredInferenceUnits = 1
)
```

输入参数如下：

**EndpointName**
端点的名称。

**ModelArn**
端点将要附加到的模型的 ARN。

**DesiredInferenceUnits**
附加到此端点的模型所需的推理单元数量。每个推理单元代表每秒一百个字符的吞吐量。

一旦模型端点成功创建并处于“服务中”状态，我们就可以调用它进行示例预测。要调用自定义模型，我们首先需要找到端点的 ARN：

```
endpoint_arn = inference_endpoint_response["EndpointArn"]
```

我们现在可以使用 `comprehend.classify_document()` 以及我们要分类的文本和端点的 ARN 来运行预测：

```
# 要分类的示例文本
txt = """It's OK."""

response = comprehend.classify_document(
    Text= txt,
    EndpointArn = endpoint_arn
)
```

JSON 格式的响应将类似于：

```
{
    "Classes": [
        {
            "Name": "3",
            "Score": 0.977475643157959
        },
        {
            "Name": "4",
            "Score": 0.021228035911917686
        },
        {
            "Name": "2",
            "Score": 0.001270478474907577
        }
    ],
    ...
}
```

我们的自定义分类器有 97% 的信心认为我们的示例评论应该获得 3 星评级。仅仅通过几行 Python 代码，我们就在 Amazon Customer Reviews 数据集上训练了一个 Amazon Comprehend 自定义模型，用于根据评论文本预测星级评分。

## 总结

在本章中，我们讨论了 AutoML 的概念。我们介绍了 SageMaker Autopilot 透明化的 AutoML 方法。SageMaker Autopilot 承担了构建 ML 流水线的繁重工作，同时提供了对自动化过程的完全可见性。我们演示了如何使用 Amazon Athena 从 SQL 查询中调用机器学习模型。我们还展示了 Amazon Comprehend 如何使用 AutoML，仅通过几次点击或几行 Python 代码，就在公开的 Amazon Customer Reviews 数据集上训练和部署一个自定义文本分类模型。

在接下来的章节中，我们将深入探讨如何使用 Amazon SageMaker 和 TensorFlow 构建一个基于 BERT 的自定义文本分类器，以对来自不同来源（包括社交渠道和合作伙伴网站）的产品评论进行分类。

# 第 4 章
将数据摄入云端

在本章中，我们将展示如何将数据摄入云端。为此，我们将考察一个典型场景：一个应用程序将文件写入 Amazon S3 数据湖，而机器学习工程/数据科学团队以及商业智能/数据分析团队都需要访问这些数据，如图 4-1 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_118_0.png)

图 4-1. 一个应用程序将数据写入我们的 S3 数据湖，供数据科学、机器学习工程和商业智能团队使用。

Amazon Simple Storage Service (Amazon S3) 是完全托管的对象存储，提供极高的持久性、高可用性和无限的数据可扩展性，且成本非常低。因此，它是数据湖、训练数据集和模型的完美基础。

我们将在下一节中进一步了解在 Amazon S3 上构建数据湖的优势。

假设我们的应用程序持续捕获数据（即我们网站上的客户交互、产品评论消息），并以制表符分隔值（TSV）文件格式将数据写入 S3。

作为数据科学家或机器学习工程师，我们希望快速探索原始数据集。我们将介绍 Amazon Athena，并展示如何利用 Athena 作为交互式查询服务，使用标准 SQL 分析 S3 中的数据，而无需移动数据。第一步，我们将使用 Athena 在 S3 存储桶中注册 TSV 数据，然后对数据集运行一些临时查询。我们还将展示如何轻松地将 TSV 数据转换为更适合查询的列式文件格式 Apache Parquet。

我们的商业智能团队可能也希望在数据仓库中拥有一部分数据，然后他们可以使用标准 SQL 客户端进行转换和查询，以创建报告和可视化趋势。我们将介绍 Amazon Redshift，一个完全托管的数据仓库服务，并展示如何将 TSV 数据插入 Amazon Redshift，以及如何通过 Amazon Redshift Spectrum 将数据仓库查询与仍位于 S3 数据湖中、访问频率较低的数据结合起来。我们的商业智能团队还可以使用 Amazon Redshift 的数据湖导出功能，将（转换后的、丰富的）数据以 Parquet 文件格式卸载回我们的 S3 数据湖。

本章最后将提供一些使用压缩算法提高性能以及通过利用 S3 智能分层降低成本的技巧和窍门。在第 12 章中，我们将深入探讨保护数据集、跟踪数据访问、加密静态数据和加密传输中数据。

## 数据湖

在第 3 章中，我们讨论了过去几年人工智能和数据科学的普及、数据的爆炸式增长，以及云服务如何提供基础设施敏捷性来存储和处理任何数量的数据。

然而，为了高效地使用所有这些数据，公司需要打破现有的数据孤岛，并找到分析非常多样化数据集的方法，处理结构化和非结构化数据，同时确保最高标准的数据治理、数据安全和隐私法规合规性。这些（大）数据挑战为数据湖奠定了基础。

数据湖最大的优势之一是我们不需要预定义任何模式。我们可以大规模存储原始数据，然后稍后决定需要以何种方式处理和分析它。数据湖可以包含结构化、半结构化和非结构化数据。图 4-2 展示了集中且安全的数据湖存储库，使我们能够以任何规模（甚至是实时）存储、治理、发现和共享数据。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_120_0.png)

图 4-2. 数据湖是一个集中且安全的存储库，使我们能够以任何规模存储、治理、发现和共享数据。

数据湖为数据科学和机器学习提供了完美的基础，因为它们使我们能够访问大型且多样化的数据集来训练和部署更准确的模型。构建数据湖通常包括以下（高级）步骤，如图 4-3 所示：

- 1. 设置存储。
- 2. 移动数据。
- 3. 清理、准备和编目数据。
- 4. 配置和执行安全与合规策略。
- 5. 使数据可用于分析。

每个步骤都涉及一系列工具和技术。虽然我们可以从头开始手动构建数据湖，但也有云服务可以帮助我们简化此过程，例如 AWS Lake Formation。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_121_0.png)

图 4-3. 构建数据湖涉及许多步骤。

**Lake Formation** 从数据库和对象存储中收集和编目数据，将数据移动到基于 S3 的数据湖中，保护对敏感数据的访问，并使用机器学习对数据进行去重。

Lake Formation 的其他功能包括行级安全、列级安全和支持原子、一致、隔离和持久事务的“受控”表。通过行级和列级权限，用户只能看到他们有权访问的数据。通过 Lake Formation 事务，用户可以并发且可靠地在受控表中插入、删除和修改行。Lake Formation 还通过自动压缩数据存储和优化受控表的数据布局来提高查询性能。

S3 已成为数据湖的热门选择，因为它提供了多种摄入数据的方式，同时通过智能分层数据（包括冷存储和归档功能）实现成本优化。S3 还提供了许多对象级控制，以确保安全和合规。

在 S3 数据湖之上，AWS 实现了 Lake House 架构。Lake House 架构将我们的 S3 数据湖与 Amazon Redshift 数据仓库集成，形成统一的治理模型。在本章中，当我们运行一个连接 Amazon Redshift 数据仓库和 S3 数据湖数据的查询时，我们将看到此架构的一个示例。

从数据分析的角度来看，将数据存储在 Amazon S3 中的另一个关键好处是，它大大缩短了“获得洞察的时间”，因为我们可以直接在 S3 中的数据上运行临时查询。我们不必通过复杂的数据转换过程和数据管道将数据导入传统的企业数据仓库，正如我们将在本章接下来的部分中看到的那样。

## 将数据导入 S3 数据湖

我们现在准备将数据导入 S3。我们选择了 [Amazon Customer Reviews Dataset](https://s3.amazonaws.com/amazon-reviews-pds/readme.html) 作为本书的主要数据集。

Amazon Customer Reviews Dataset 包含了从 1995 年到 2015 年，Amazon.com 网站上 43 个不同产品类别中超过 1.5 亿条客户对产品的评论。正如我们在本书中所展示的，它是演示机器学习概念（如自然语言处理）的绝佳资源。

我们许多人在考虑是否通过 Amazon.com 市场购买产品时，都见过这些客户评论。图 4-4 展示了 Amazon.com 上 Amazon Echo Dot 设备的产品评论部分。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_122_0.png)

*图 4-4. Amazon Echo Dot 设备的评论。来源：Amazon.com。*

## 描述数据集

客户评论是 Amazon 为客户做出明智购买决策提供的最有价值的工具之一。在 Amazon 的年度股东信中，杰夫·贝佐斯（Amazon 创始人）经常阐述“口碑”作为客户获取工具的重要性。杰夫喜欢他所谓的“客户的持续不满”：

> > “我们现在为客户提供……远超以往的评论、内容、浏览选项和推荐功能……口碑仍然是我们拥有的最强大的客户获取工具，我们感谢客户对我们的信任。重复购买和口碑的结合使 Amazon.com 成为在线图书销售的市场领导者。”
> 
> –杰夫·贝佐斯，[1997 年股东（“股份所有者”）信](https://www.sec.gov/Archives/edgar/data/1018724/000119312510052898/d10k.htm)

以下是数据集的模式：

*marketplace*
    两位字母的国家代码（在此案例中均为“US”）。

*customer_id*
    随机标识符，可用于聚合单个作者撰写的评论。

*review_id*
    评论的唯一 ID。

*product_id*
    Amazon 标准识别号（ASIN）。

*product_parent*
    该 ASIN 的父级。多个 ASIN（同一产品的颜色或格式变体）可以归入单个产品父级。

*product_title*
    产品的标题描述。

*product_category*
    可用于对评论进行分组的宽泛产品类别。

*star_rating*
    评论的 1 到 5 星评级，其中 1 为最差，5 为最佳。

*helpful_votes*
    评论获得的“有帮助”投票数。

*total_votes*
    评论收到的总投票数。

*vine*
    该评论是否为 Vine 计划的一部分？

*verified_purchase*
    该评论是否来自已验证的购买？

*review_headline*
    评论本身的标题。

*review_body*
    评论的文本内容。

*review_date*
    评论撰写的日期。

该数据集共享在公共 Amazon S3 存储桶中，提供两种文件格式：

- TSV，一种文本格式：s3://amazon-reviews-pds/tsv
- Parquet，一种优化的列式二进制格式：s3://amazon-reviews-pds/parquet

Parquet 数据集按 `product_category` 列进行分区（划分为子文件夹），以进一步提高查询性能。这样，我们可以在 SQL 查询中对 `product_category` 使用 WHERE 子句，仅读取特定类别的数据。

我们可以使用 AWS 命令行界面（AWS CLI）通过以下 CLI 命令列出 S3 存储桶的内容：

- aws s3 ls s3://amazon-reviews-pds/tsv
- aws s3 ls s3://amazon-reviews-pds/parquet

![](img/9bd647f63ec7996208e1a8053ccf3d1a_124_0.png)

AWS CLI 工具为 Amazon Web Services 提供了统一的命令行界面。我们可以在[此处](https://example.com)找到有关如何安装和配置该工具的更多信息。

以下列表向我们展示了 TSV 格式的可用数据集文件和 Parquet 分区文件夹结构。

TSV 格式的数据集文件：

```
2017-11-24 13:49:53 648641286 amazon_reviews_us_Apparel_v1_00.tsv.gz
2017-11-24 13:56:36 582145299 amazon_reviews_us_Automotive_v1_00.tsv.gz
2017-11-24 14:04:02 357392893 amazon_reviews_us_Baby_v1_00.tsv.gz
2017-11-24 14:08:11 914070021 amazon_reviews_us_Beauty_v1_00.tsv.gz
2017-11-24 14:17:41 2740337188 amazon_reviews_us_Books_v1_00.tsv.gz
2017-11-24 14:45:50 2692708591 amazon_reviews_us_Books_v1_01.tsv.gz
2017-11-24 15:10:21 1329539135 amazon_reviews_us_Books_v1_02.tsv.gz
...
2017-11-25 08:39:15 94010685 amazon_reviews_us_Software_v1_00.tsv.gz
2017-11-27 10:36:58 872478735 amazon_reviews_us_Sports_v1_00.tsv.gz
2017-11-25 08:52:11 333782939 amazon_reviews_us_Tools_v1_00.tsv.gz
2017-11-25 09:06:08 838451398 amazon_reviews_us_Toys_v1_00.tsv.gz
2017-11-25 09:42:13 1512355451 amazon_reviews_us_Video_DVD_v1_00.tsv.gz
2017-11-25 10:50:22 475199894 amazon_reviews_us_Video_Games_v1_00.tsv.gz
2017-11-25 11:07:59 138929896 amazon_reviews_us_Video_v1_00.tsv.gz
2017-11-25 11:14:07 162973819 amazon_reviews_us_Watches_v1_00.tsv.gz
2017-11-26 15:24:07 1704713674 amazon_reviews_us_Wireless_v1_00.tsv.gz
```

Parquet 格式的数据集文件：

```
PRE product_category=Apparel/
PRE product_category=Automotive/
PRE product_category=Baby/
PRE product_category=Beauty/
PRE product_category=Books/
...
PRE product_category=Watches/
PRE product_category=Wireless/
```

请注意，PRE 代表“前缀”。目前，我们可以将前缀视为 S3 中的文件夹。

有时在查询中使用 EXPLAIN 来确保 S3 分区被正确利用是很有用的。例如，Spark 会在 Spark SQL 中突出显示正在使用的分区。如果我们的查询模式随时间变化，我们可能需要重新考虑更新现有分区——甚至添加新分区以匹配我们的业务需求。

那么我们应该选择哪种数据格式呢？在运行分析查询时，Parquet 列式文件格式绝对是首选，因为许多分析查询会对数据列执行汇总统计（AVG、SUM、STDDEV 等）。另一方面，许多应用程序以简单的 CSV 或 TSV 文件格式写出数据，例如应用程序日志文件。因此，让我们实际假设我们没有现成的 Parquet 文件可用，因为这可以向我们展示如何轻松地从 CSV 或 TSV 文件转换而来。

第一步，让我们将 TSV 数据从 Amazon 的公共 S3 存储桶复制到私有托管的 S3 存储桶中以模拟此过程，如图 4-5 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_125_0.png)

我们可以再次使用 AWS CLI 工具执行以下步骤。

1.  创建一个新的私有 S3 存储桶：
   
   aws s3 mb s3://data-science-on-aws
   
2.  将公共 S3 存储桶的内容复制到我们新创建的私有 S3 存储桶，如下所示（仅包含以 amazon_reviews_us_ 开头的文件，即跳过该目录中的任何索引、多语言和示例数据文件）：
   
   aws s3 cp --recursive s3://amazon-reviews-pds/tsv/ \
             s3://data-science-on-aws/amazon-reviews-pds/tsv/ \
             --exclude "*" --include "amazon_reviews_us_*"
   

我们现在准备使用 Amazon Athena 来注册和查询数据，并将 TSV 文件转换为 Parquet。

## 使用 Amazon Athena 查询 Amazon S3 数据湖

Amazon Athena 是一项交互式查询服务，可轻松使用标准 SQL 分析 Amazon S3 中的数据。借助 Athena，我们可以直接从基于 S3 的数据湖中查询原始数据——包括加密数据。Athena 将计算与存储分离，缩短了我们业务的整体洞察时间。当我们为 S3 数据注册 Athena 表时，Athena 会存储表到 S3 的映射关系。Athena 使用 AWS Glue Data Catalog（一个与 Hive Metastore 兼容的服务）来存储表到 S3 的映射。我们可以将 AWS Glue Data Catalog 视为 AWS 账户中的持久化元数据存储。其他 AWS 服务（如 Athena 和 Amazon Redshift Spectrum）可以使用数据目录来定位和查询数据。Apache Spark 也可以从 AWS Glue Data Catalog 读取数据。

除了数据目录，AWS Glue 还提供了构建 ETL（提取-转换-加载）工作流的工具。ETL 工作流可以包括从不同源自动发现和提取数据。我们可以利用 Glue Studio 可视化地组合和运行 ETL 工作流，而无需编写代码。Glue Studio 还提供了单一界面来监控所有 ETL 作业。AWS Glue 在基于 Apache Spark 的无服务器 ETL 引擎上执行工作流。

Athena 查询在动态扩展的无服务器查询引擎中并行运行。Athena 会根据涉及的查询和数据集自动扩展集群。这使得 Athena 在处理大型数据集时速度极快，并使用户无需担心基础设施细节。

此外，Athena 支持具有数千万个分区（例如，按 product_category、year 或 marketplace 分区）的 Parquet 列式文件格式，以提高查询性能。例如，如果我们计划频繁运行按 product_category 分组结果的查询，那么我们应该在 Athena 中为 product_category 创建一个分区。创建后，Athena 将相应地更新 AWS Glue Data Catalog，以便未来的查询将继承此新分区的性能优势。

Athena 基于 Presto，这是一个开源的分布式 SQL 查询引擎，专为在大型数据集上进行快速、临时的数据分析而设计。与 Apache Spark 类似，Presto 使用高内存集群来执行查询。然而，Presto 不需要大量磁盘空间，因为它专为临时查询（而非自动、可重复的查询）设计，因此不执行容错所需的检查点操作。

对于运行时间较长的 Athena 作业，我们可以使用 Amazon CloudWatch Events 监听查询完成事件。当查询完成时，所有监听器都会收到事件详情的通知，包括查询成功状态、总执行时间和扫描的总字节数。

通过一项名为 *Athena 联邦查询* 的功能，我们还可以对存储在关系型数据库（如 Amazon RDS 和 Aurora）、非关系型数据库（如 DynamoDB）、对象存储（如 Amazon S3）以及自定义数据源中的数据运行 SQL 查询。这为我们提供了一个统一的分析视图，可以跨数据仓库、数据湖和操作数据库中的数据进行查询，而无需实际移动数据。

我们可以通过 AWS 管理控制台、API 或用于编程访问的开放数据库连接（ODBC）或 Java 数据库连接（JDBC）驱动程序来访问 Athena。让我们看看如何通过 AWS 管理控制台使用 Amazon Athena。

## 从 AWS 控制台访问 Athena

要使用 Amazon Athena，我们首先需要快速设置该服务。首先，在 AWS 管理控制台中点击 Amazon Athena。如果系统要求我们为 Athena 在 S3 中设置“查询结果”位置，请为查询结果指定一个 S3 位置（例如，`s3://<BUCKET>/data-science-on-aws/athena/query-results`）。

在下一步中，我们创建一个数据库。在 Athena 查询编辑器中，我们看到一个带有示例查询的查询窗格。我们可以在查询窗格的任意位置开始输入查询。要创建我们的数据库，请输入以下 CREATE DATABASE 语句，运行查询，并确认 `dsoaws` 出现在目录仪表板的 DATABASE 列表中：

```
CREATE DATABASE dsoaws;
```
当我们在 Athena 中运行 CREATE DATABASE 和 CREATE TABLE 查询，并以 AWS Glue 数据目录作为数据源时，我们会自动看到数据库和表元数据条目在 AWS Glue 数据目录中被创建。

## 将 S3 数据注册为 Athena 表

现在我们有了一个数据库，就可以基于 Amazon 客户评论数据集创建表了。我们定义映射到数据的列，指定数据的分隔方式，并提供数据的 Amazon S3 路径。

让我们定义一个“读时模式”，以避免在数据写入和摄取时需要预定义严格的模式。在 Athena 控制台中，确保 DATABASE 选择了 `dsoaws`，然后选择“新建查询”。运行以下 SQL 语句来读取压缩文件（`compression=gzip`）并跳过每个文件顶部的 CSV 标题行（`skip.header.line.count=1`）。运行 SQL 语句后，验证新创建的表 `amazon_reviews_tsv` 是否出现在左侧的“表”列表下：

```
CREATE EXTERNAL TABLE IF NOT EXISTS dsoaws.amazon_reviews_tsv(
    marketplace string,
    customer_id string,
    review_id string,
    product_id string,
    product_parent string,
    product_title string,
    product_category string,
    star_rating int,
    helpful_votes int,
    total_votes int,
    vine string,
    verified_purchase string,
    review_headline string,
    review_body string,
    review_date string
) ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'
LINES TERMINATED BY '\n'
LOCATION 's3://data-science-on-aws/amazon-reviews-pds/tsv'
TBLPROPERTIES ('compressionType'='gzip', 'skip.header.line.count'='1')
```
让我们运行一个像这样的示例查询来检查一切是否正常工作。此查询将产生如下表所示的结果：

```
SELECT *
FROM dsoaws.amazon_reviews_tsv
WHERE product_category = 'Digital_Video_Download' LIMIT 10
```

| marketplace | customer_id | review_id | product_id | product_title | product_category |
|---|---|---|---|---|---|
| US | 12190288 | R3FBDHSJD | B00AYB23D | Enlightened | Digital_Video_Download |
| ... | ... | ... | ... | ... | ... |

## 使用 AWS Glue 爬虫在新数据到达时更新 Athena 表

以下代码每晚在 UTC 时间 23:59 爬取 S3，并在新数据到达时更新 Athena 表。例如，如果我们向 S3 添加另一个 .tar.gz 文件，那么在爬虫完成其计划运行后，我们将在 Athena 查询中看到新数据：

```
glue = boto3.Session().client(service_name='glue', region_name=region)

create_response = glue.create_crawler(
    Name='amazon_reviews_crawler',
    Role=role,
    DatabaseName='dsoaws',
    Description='Amazon Customer Reviews Dataset Crawler',
    Targets={
        'CatalogTargets': [
            {
                'DatabaseName': 'dsoaws',
                'Tables': [
                    'amazon_reviews_tsv',
                ]
            }
        ]
    },
    Schedule='cron(59 23 * * ? *)', # run every night at 23:59 UTC
    SchemaChangePolicy={
        'DeleteBehavior': 'LOG'
    },
    RecrawlPolicy={
        'RecrawlBehavior': 'CRAWL_EVERYTHING'
    }
)
```

## 在 Athena 中创建基于 Parquet 的表

在下一步中，我们将展示如何轻松地将该数据转换为 Apache Parquet 列式文件格式以提高查询性能。Parquet 针对列式查询（如计数、求和、平均值和其他基于聚合的汇总统计信息）进行了优化，这些查询关注的是列值而非行信息。

通过以列式格式存储数据，Parquet 可以对列式汇总统计信息执行顺序读取。这比让磁盘控制器在行之间跳转并不得不重新寻道以检索列数据，能实现更高效的数据访问和“机械同理心”。如果我们正在进行任何类型的大规模数据分析，我们应该使用像 Parquet 这样的列式文件格式。我们将在性能部分讨论 Parquet 的优势。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_129_0.png)

虽然我们已经从公共数据集中获得了 Parquet 格式的数据，但我们认为创建 Parquet 表是一个足够重要的话题，值得在本书中进行演示。

再次确保 DATABASE 选择了 `dsoaws`，然后选择“新建查询”并运行以下 CREATE TABLE AS (CTAS) SQL 语句：

```
CREATE TABLE IF NOT EXISTS dsoaws.amazon_reviews_parquet
WITH (format = 'PARQUET',
      external_location = 's3://<BUCKET>/amazon-reviews-pds/parquet',
      partitioned_by = ARRAY['product_category']) AS

SELECT marketplace,
       customer_id,
       review_id,
       product_id,
       product_parent,
       product_title,
       star_rating,
       helpful_votes,
       total_votes,
       vine,
       verified_purchase,
       review_headline,
       review_body,
       CAST(YEAR(DATE(review_date)) AS INTEGER) AS year,
       DATE(review_date) AS review_date,
       product_category

FROM dsoaws.amazon_reviews_tsv
```
从查询中我们可以看到，我们还通过将 review_date 字符串转换为日期格式，然后从日期中提取年份，为数据集添加了一个新的 year 列。让我们将 year 值存储为整数。运行 CTAS 查询后，我们现在应该看到新创建的表 `amazon_reviews_parquet` 也出现在左侧的“表”列表下。最后一步，我们需要加载 Parquet 分区。为此，只需执行以下 SQL 命令：

```
MSCK REPAIR TABLE amazon_reviews_parquet;
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_130_0.png)

我们可以将 MSCK REPAIR TABLE 命令自动化，以便在从任何工作流管理器摄取数据后加载分区（或使用一个 Lambda 函数，该函数在新数据上传到 S3 时运行）。

我们可以再次运行示例查询来检查一切是否正常工作：

```
SELECT *
FROM dsoaws.amazon_reviews_parquet
WHERE product_category = 'Digital_Video_Download' LIMIT 10
```

这两个表在与 Hive Metastore 兼容的 AWS Glue 数据目录中也都有元数据条目。此元数据定义了许多查询和数据处理引擎（如 Amazon EMR、Athena、Redshift、Kinesis、SageMaker 和 Apache Spark）使用的模式。

仅仅通过几个步骤，我们就设置了 Amazon Athena 来将 TSV 数据集文件转换为 Apache Parquet 文件格式。对 Parquet 文件的查询完成时间只是对 TSV 文件查询的一小部分。我们通过利用列式 Parquet 文件格式和 product_category 分区方案，加速了查询响应时间。

## 使用 AWS Glue 爬虫持续摄取新数据

新数据总是从应用程序中不断到达，我们需要一种方法将这些新数据注册到我们的系统中，用于分析和模型训练目的。AWS Glue 提供了复杂的数据清洗和机器学习转换，包括“模糊”记录去重。将S3中的新数据注册到AWS Glue数据目录的一种方法是使用Glue爬虫，如图4-6所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_131_0.png)

我们可以按计划定期触发爬虫，或者例如通过S3触发器来触发。以下代码创建爬虫，并安排每晚UTC时间23:59摄取新的S3文件夹（前缀）：

```
create_response = glue.create_crawler(
    Name='amazon_reviews_crawler',
    Role=role,
    DatabaseName='dsoaws',
    Description='Amazon Customer Reviews Dataset Crawler',
    Targets={
        'CatalogTargets': [
            {
                'DatabaseName': 'dsoaws',
                'Tables': [
                    'amazon_reviews_tsv',
                ]
            }
        ]
    },
    Schedule='cron(59 23 * * ? *)',
    SchemaChangePolicy={
        'DeleteBehavior': 'LOG'
    },
    RecrawlPolicy={
        'RecrawlBehavior': 'CRAWL_NEW_FOLDERS_ONLY'
    }
)
```

这假设我们将新数据存储在新文件夹中。通常，我们使用包含年、月、日、小时、刻钟等的S3前缀。例如，我们可以将应用程序日志存储在按小时划分的S3文件夹中，S3前缀的命名约定如下：`s3://<S3_BUCKET>/<YEAR>/<MONTH>/<DAY>/<HOUR>/`。如果我们想爬取所有数据，可以将RecrawlBehavior设置为CRAWL_EVERYTHING。我们可以使用不同的cron()触发器来更改计划。我们还可以添加第二个触发器，在计划的Glue爬虫达到SUCCEEDED状态时，启动一个ETL作业来转换和加载新数据。

## 使用Amazon Redshift构建数据湖仓

数据湖和数据仓库的一个根本区别在于，虽然我们在数据湖中摄取和存储大量原始、未处理的数据，但通常只将最近数据的一部分加载到数据仓库中。根据我们的业务和分析用例，这可能是过去几个月、一年或过去两年的数据。假设我们希望将过去两年的亚马逊客户评论数据集放在数据仓库中，以分析逐年客户行为和评论趋势。我们将使用Amazon Redshift作为我们的数据仓库。

Amazon Redshift是一个完全托管的数据仓库，允许我们对PB级的结构化数据、半结构化数据和JSON数据运行复杂的分析查询。我们的查询在多个节点上分布式并行执行。与优化以行存储数据并主要服务于事务性应用的关系数据库不同，Amazon Redshift实现了列式数据存储，这针对分析应用进行了优化，我们主要关注单个列中的数据。

Amazon Redshift还包括Amazon Redshift Spectrum，它允许我们直接从Amazon Redshift对Amazon S3数据湖中EB级的非结构化数据执行SQL查询，而无需物理移动数据。Amazon Redshift Spectrum是Lake House架构的一部分，该架构统一了我们的S3数据湖和Amazon Redshift数据仓库——包括共享的安全性和基于行和列的访问控制。Amazon Redshift Spectrum支持各种开源存储框架，包括Apache Hudi和Delta Lake。

由于Amazon Redshift Spectrum根据检索的数据量自动扩展所需的计算资源，因此对Amazon S3的查询运行速度快，无论我们的数据规模如何。Amazon Redshift Spectrum将使用下推过滤器、布隆过滤器和物化视图来减少寻道时间，并提高对外部数据存储（如S3）的查询性能。我们将在第119页的“降低成本并提高性能”中讨论更多性能技巧。

Amazon Redshift Spectrum通过将数据加载到Amazon Redshift后进行转换和清理，将传统的ETL转换为提取-加载-转换（ELT）。我们将使用Amazon Redshift Spectrum访问S3中的数据，然后展示如何将存储在Amazon Redshift中的数据与仍在S3中的数据结合起来。

这可能听起来与我们之前使用Amazon Athena的方法类似，但请注意，在这种情况下，我们展示了我们的商业智能团队如何使用未存储在数据仓库本身中的数据来丰富他们的查询。一旦我们设置并配置好Redshift集群，我们就可以导航到AWS控制台和Amazon Redshift，然后单击查询编辑器来执行命令。

我们可以利用之前在Amazon Athena中创建的表，其元数据和模式信息存储在AWS Glue数据目录中，通过Amazon Redshift Spectrum访问S3中的数据。我们所需要做的就是在Amazon Redshift中创建一个外部模式，将其指向我们的AWS Glue数据目录，并将Amazon Redshift指向我们创建的数据库。

在Amazon Redshift查询编辑器（或通过我们可能更喜欢使用的任何其他ODBC/JDBC SQL客户端）中，执行以下命令：

```
CREATE EXTERNAL SCHEMA IF NOT EXISTS athena FROM DATA CATALOG
    DATABASE 'dsoaws'
    IAM_ROLE '<IAM-ROLE>'
    CREATE EXTERNAL DATABASE IF NOT EXISTS
```

通过此命令，我们在Amazon Redshift中创建一个名为athena的新模式，以突出我们通过Amazon Athena中的表设置的数据访问：

- FROM DATA CATALOG 表示外部数据库在AWS Glue数据目录中定义。
- DATABASE 指的是我们之前在AWS Glue数据目录中创建的数据库。
- IAM_ROLE 需要指向一个IAM角色的Amazon资源名称（ARN），我们的集群使用该角色进行身份验证和授权。

IAM是AWS身份和访问管理服务，它使我们能够管理和控制对AWS服务和资源的访问。通过IAM角色，我们可以指定授予用户或服务的权限。在此示例中，IAM角色必须至少具有对要访问的Amazon S3存储桶执行LIST操作的权限，以及对存储桶中包含的Amazon S3对象执行GET操作的权限。如果外部数据库在Amazon Athena数据目录中定义，则IAM角色必须具有访问Athena的权限，除非指定了CATALOG_ROLE。我们将在本章后面的章节中更详细地讨论IAM，届时我们将讨论如何保护我们的数据。

如果现在在Amazon Redshift查询编辑器的模式下拉菜单中选择athena，我们可以看到我们使用Amazon Athena创建的两个表amazon_reviews_tsv和amazon_reviews_parquet出现了。让我们再次运行一个示例查询以确保一切正常。在查询编辑器中，运行以下命令：

```
SELECT
    product_category,
    COUNT(star_rating) AS count_star_rating
FROM
    athena.amazon_reviews_tsv
GROUP BY
    product_category
ORDER BY
    count_star_rating DESC
```

我们应该看到类似于下表的结果：

| product_category | count_star_rating |
|---|---|
| Books | 19531329 |
| Digital_Ebook_Purchase | 17622415 |
| Wireless | 9002021 |
| ... | ... |

因此，只需一个命令，我们现在就可以从Amazon Redshift访问和查询我们的S3数据湖，而无需将任何数据移动到我们的数据仓库中。这就是Amazon Redshift Spectrum的强大之处。

但现在，让我们实际将一些数据从S3复制到Amazon Redshift中。让我们拉取2015年的客户评论数据。

首先，我们使用以下SQL命令创建另一个名为redshift的Amazon Redshift模式：

```
CREATE SCHEMA IF NOT EXISTS redshift
```

接下来，我们将创建一个表示客户评论数据的新表。我们还将添加一个新列，并将年份添加到我们的表中：

```
CREATE TABLE IF NOT EXISTS redshift.amazon_reviews_tsv_2015(
    marketplace varchar(2) ENCODE zstd,
    customer_id varchar(8) ENCODE zstd,
    review_id varchar(14) ENCODE zstd,
    product_id varchar(10) ENCODE zstd DISTKEY,
    product_parent varchar(10) ENCODE zstd,
    product_title varchar(400) ENCODE zstd,
    product_category varchar(24) ENCODE raw,
    star_rating int ENCODE az64,
    helpful_votes int ENCODE zstd,
    total_votes int ENCODE zstd,
    vine varchar(1) ENCODE zstd,
    verified_purchase varchar(1) ENCODE zstd,
    review_headline varchar(128) ENCODE zstd,
    review_body varchar(65535) ENCODE zstd,
    review_date varchar(10) ENCODE bytedict,
    year int ENCODE az64) SORTKEY (product_category)
```

在性能部分，我们将深入探讨SORTKEY、DISTKEY和ENCODE属性。现在，让我们将数据从S3复制到我们新的Amazon Redshift表中，并运行一些示例查询。

对于此类批量插入，我们可以使用COPY命令或INSERT INTO命令。通常，COPY命令是首选，因为它可以从Amazon Redshift或其他支持的数据源并行且更高效地加载数据。

如果我们正在将数据或数据子集从一个表加载到另一个表，我们可以使用带有SELECT子句的INSERT INTO命令进行高性能数据插入。由于我们正在从athena.amazon_reviews_tsv表加载数据，让我们选择此选项：

```
INSERT
INTO
    redshift.amazon_reviews_tsv_2015
    SELECT
        marketplace,
        customer_id,
        review_id,
        product_id,
        product_parent,
        product_title,
        product_category,
        star_rating,
        helpful_votes,
        total_votes,
        vine,
        verified_purchase,
        review_headline,
        review_body,
        review_date,
        CAST(DATE_PART_YEAR(TO_DATE(review_date,
        'YYYY-MM-DD')) AS INTEGER) AS year
    FROM
        athena.amazon_reviews_tsv
    WHERE
        year = 2015
```

我们使用日期转换从 `review_date` 列中解析出年份，并将其存储在一个单独的 `year` 列中，然后用它来筛选 2015 年的记录。这是一个如何简化 ETL 任务的示例，我们将数据转换逻辑直接放在 `SELECT` 查询中，并将结果加载到 Amazon Redshift。

优化表的另一种方法是将它们创建为一系列时序表，特别是当我们的数据有固定的保留期时。假设我们想在数据仓库中存储过去两年（24 个月）的数据，并每月用新数据更新。

如果我们为每个月创建一个表，就可以通过在相应表上运行 `DROP TABLE` 命令轻松删除旧数据。这种方法比运行大规模 `DELETE` 过程快得多，也省去了后续运行 `VACUUM` 过程来回收空间和重新排序行的麻烦。

为了跨表合并查询结果，我们可以使用 `UNION ALL` 视图。同样，当需要删除旧数据时，我们只需从 `UNION ALL` 视图中移除被删除的表。

这是一个跨两个包含 2014 和 2015 年客户评论的表的 `UNION ALL` 视图示例——假设我们为 2014 和 2015 年的数据各有一个表。下表显示了查询结果：

```sql
SELECT
    product_category,
    COUNT(star_rating) AS count_star_rating,
    year
FROM
    redshift.amazon_reviews_tsv_2014
GROUP BY
    redshift.amazon_reviews_tsv_2014.product_category,
    year
UNION ALL
SELECT
    product_category,
    COUNT(star_rating) AS count_star_rating,
    year
FROM
    redshift.amazon_reviews_tsv_2015
GROUP BY
    redshift.amazon_reviews_tsv_2015.product_category,
    year
ORDER BY
    count_star_rating DESC,
    year ASC
```

| product_category | count_star_rating | year |
|---|---|---|
| Digital_Ebook_Purchase | 6615914 | 2014 |
| Digital_Ebook_Purchase | 4533519 | 2015 |
| Books | 3472631 | 2014 |
| Wireless | 2998518 | 2015 |
| Wireless | 2830482 | 2014 |
| Books | 2808751 | 2015 |
| Apparel | 2369754 | 2015 |
| Home | 2172297 | 2015 |
| Apparel | 2122455 | 2014 |
| Home | 1999452 | 2014 |

现在，让我们实际运行一个查询，将 Amazon Redshift 中的数据与仍在 S3 中的数据结合起来。我们取上一个查询中 2015 和 2014 年的数据，并通过运行以下命令查询 Athena/S3 中 1995-2013 年的数据：

```sql
SELECT
    year,
    product_category,
    COUNT(star_rating) AS count_star_rating
FROM
    redshift.amazon_reviews_tsv_2015
GROUP BY
    redshift.amazon_reviews_tsv_2015.product_category,
    year
UNION ALL
SELECT
    year,
    product_category,
    COUNT(star_rating) AS count_star_rating
FROM
    redshift.amazon_reviews_tsv_2014
GROUP BY
    redshift.amazon_reviews_tsv_2014.product_category,
    year
UNION ALL
SELECT
    CAST(DATE_PART_YEAR(TO_DATE(review_date,
    'YYYY-MM-DD')) AS INTEGER) AS year,
    product_category,
    COUNT(star_rating) AS count_star_rating
FROM
    athena.amazon_reviews_tsv
WHERE
    year <= 2013
GROUP BY
    athena.amazon_reviews_tsv.product_category,
    year
ORDER BY
    product_category ASC,
    year DESC
```

| year | product_category | count_star_rating |
|------|------------------|-------------------|
| 2015 | Apparel          | 4739508           |
| 2014 | Apparel          | 4244910           |
| 2013 | Apparel          | 854813            |
| 2012 | Apparel          | 273694            |
| 2011 | Apparel          | 109323            |
| 2010 | Apparel          | 57332             |
| 2009 | Apparel          | 42967             |
| 2008 | Apparel          | 33761             |
| 2007 | Apparel          | 25986             |
| 2006 | Apparel          | 7293              |
| 2005 | Apparel          | 3533              |
| 2004 | Apparel          | 2357              |
| 2003 | Apparel          | 2147              |
| 2002 | Apparel          | 907               |
| 2001 | Apparel          | 5                 |
| 2000 | Apparel          | 6                 |
| 2015 | Automotive       | 2609750           |
| 2014 | Automotive       | 2350246           |

## 将 Amazon Redshift 数据导出为 Parquet 格式到 S3 数据湖

Amazon Redshift Data Lake Export 使我们能够将 Amazon Redshift 查询的结果以优化的 Apache Parquet 列式文件格式卸载到我们的 S3 数据湖中。这使我们能够将我们在 Amazon Redshift 中完成的任何数据转换和丰富工作以开放格式共享回 S3 数据湖。卸载的数据会自动在 AWS Glue Data Catalog 中注册，供任何与 Hive Metastore 兼容的查询引擎使用，包括 Amazon Athena、EMR、Kinesis、SageMaker 和 Apache Spark。

我们可以指定一个或多个分区列，以便卸载的数据自动分区到 Amazon S3 存储桶的文件夹中。例如，我们可以选择卸载客户评论数据并按 `product_category` 进行分区。

我们可以简单地运行以下 SQL 命令，将 2015 年的客户评论数据以 Parquet 文件格式卸载到 S3，并按 `product_category` 分区：

```sql
UNLOAD (
    'SELECT marketplace, customer_id, review_id, product_id, product_parent,
        product_title, product_category, star_rating, helpful_votes, total_votes,
        vine, verified_purchase, review_headline, review_body, review_date, year
    FROM redshift.amazon_reviews_tsv_2015')
TO 's3://data-science-on-aws/amazon-reviews-pds/parquet-from-redshift/2015'
IAM_ROLE '<IAM_ROLE>'
PARQUET PARALLEL ON
PARTITION BY (product_category)
```

我们可以再次使用 AWS CLI 工具列出 S3 文件夹，并查看我们以 Parquet 格式卸载的 2015 年数据：

```bash
aws s3 ls s3://data-science-on-aws/amazon-reviews-pds/parquet-from-redshift/2015
```

## 在 Amazon Redshift 集群之间共享数据

Amazon Redshift 还实现了一项数据共享功能，允许我们安全地跨 Amazon Redshift 集群共享实时数据，而无需移动数据。相反，我们创建一个“数据共享”对象，指定要共享的数据以及允许访问该数据的 Amazon Redshift 集群列表。在消费端 Amazon Redshift 集群上，我们从数据共享对象创建一个新数据库，并向相关的 IAM 用户和组分配权限以管理对数据库的访问。如果我们需要在多个业务单元之间共享数据，或者希望将中央数据仓库集群的数据与额外的 BI 和分析集群共享，数据共享功能非常有用。

## 在 Amazon Athena 和 Amazon Redshift 之间选择

Amazon Athena 是在存储于 Amazon S3 中的数据上运行临时 SQL 查询的首选。它不需要我们设置或管理任何基础设施资源——我们无需移动任何数据。它支持结构化、非结构化和半结构化数据。使用 Athena，我们定义的是“读时模式”——我们基本上只需登录、创建一个表，然后开始运行查询。

Amazon Redshift 针对的是对 PB 级结构化数据进行现代数据分析。在这里，我们需要一个预定义的“写时模式”。与无服务器的 Athena 不同，Amazon Redshift 要求我们创建一个集群（计算和存储资源）、加载数据并构建表，然后才能开始查询，但它能满足性能和规模要求。因此，对于具有事务性质（数据会被更新）的高度关联数据、涉及复杂连接的工作负载，或亚秒级延迟要求，Amazon Redshift 是正确的选择。

Athena 和 Amazon Redshift 都针对读密集型分析工作负载进行了优化；它们不是写密集型关系数据库（如 Amazon Relational Database Service (RDS) 和 Aurora）的替代品。从高层次来看，使用 Athena 进行探索性分析和操作调试；使用 Amazon Redshift 处理业务关键报告和仪表板。

## 降低成本并提高性能

在本节中，我们想提供一些技巧和窍门，以在数据摄取过程中降低成本并提高性能，包括文件格式、分区、压缩以及排序/分布键。我们还将演示如何使用 Amazon S3 Intelligent-Tiering 来降低存储成本。

### S3 Intelligent-Tiering

我们在本章介绍了 Amazon S3，它是一种可扩展、持久的存储服务，用于构建共享数据集，例如云中的数据湖。虽然我们在本书中保持 S3 的使用相当简单，但该服务实际上为我们提供了多种选项，以便在数据增长时优化存储成本。

根据我们数据的访问频率模式和服务级别协议 (SLA) 需求，我们可以从各种 Amazon S3 存储类别中进行选择。表 4-1 从数据访问频率和数据检索时间方面比较了 Amazon S3 存储类别。

**表 4-1. Amazon S3 存储类别比较**

| 从频繁访问 | | | 到不频繁访问 | | |
|---|---|---|---|---|---|
| **S3 Standard**（默认存储类别） | **S3 Intelligent-Tiering** | **S3 Standard-IA** | **S3 One Zone-IA** | **Amazon S3 Glacier** | **Amazon S3 Glacier Deep Archive** |
| 通用存储<br>活跃、频繁访问的数据<br>毫秒级访问 | 访问模式未知或变化的数据<br>毫秒级访问<br>可选择自动归档 | 不频繁访问 (IA) 数据<br>毫秒级访问 | 较低持久性（单个可用区）<br>可重建的数据<br>毫秒级访问 | 归档数据<br>分钟或小时级访问 | 长期归档数据<br>小时级访问 |

但我们如何知道要移动哪些对象呢？想象一下，我们的 S3 数据湖随着时间的推移不断增长，我们可能在多个 S3 存储桶中拥有数十亿个 S3 Standard 存储类别的对象。其中一些对象极其重要，而另一些我们可能几个月甚至几年都没有访问过。这就是 S3 Intelligent-Tiering 发挥作用的地方。

Amazon S3 Intelligent-Tiering 通过将对象在针对频繁使用优化的频繁访问层和针对较少访问数据优化的低成本不频繁访问层之间移动，自动优化我们数据的存储成本。Intelligent-Tiering 监控我们的访问模式，并在不影响性能或任何操作开销的情况下，在细粒度的对象级别自动分层。

## Parquet 分区与压缩

Athena 支持 Parquet 列式格式，用于大规模分析工作负载。Parquet 为我们的查询提供了以下性能优化：

*分区与下推*
分区是磁盘上数据的物理分组，以匹配我们的查询模式（即 `SELECT * FROM reviews WHERE product_category='Books'`）。像 Athena、Amazon Redshift 和 Apache Spark 这样的现代查询引擎会将 WHERE 条件“下推”到物理存储系统，允许磁盘控制器只需寻道一次，就能在一次扫描中读取所有相关数据，而无需随机跳转到磁盘的不同区域。即使使用寻道时间比传统机械硬盘更低的固态硬盘（SSD），这也能提升查询性能。

*字典编码/压缩*
当少量分类值存储在磁盘上时（即 `product_category`，在我们的数据集中共有 43 个值），这些值可以被压缩成少量比特来表示每个值（即 Books、Lawn_and_Garden、Software 等），而不是存储整个字符串。

*类型压缩*
当相似类型（即 String、Date、Integer）的值存储在磁盘上时，这些值可以一起压缩：(String, String), (Date, Date), (Integer, Integer)。这种压缩比将值以行式方式分开存储在磁盘上更高效：(String, Date, Integer), (String, Date, Integer)

*向量化聚合*
因为列值存储在磁盘上，磁盘控制器只需执行一次磁盘寻道即可找到数据的起始位置。从该点开始，它将扫描数据以执行聚合。此外，现代芯片/处理器提供高性能向量化指令，用于对大量数据执行计算，而不是将数据在各种数据缓存（L1、L2）或主内存中来回传输。

有关行式与列式数据格式的示例，请参见图 4-7。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_142_0.png)

## Amazon Redshift 表设计与压缩

以下是我们用于创建 Amazon Redshift 表的 `CREATE TABLE` 语句：

```
CREATE TABLE IF NOT EXISTS redshift.amazon_reviews_tsv_2015(
    marketplace varchar(2) ENCODE zstd,
    customer_id varchar(8) ENCODE zstd,
    review_id varchar(14) ENCODE zstd,
    product_id varchar(10) ENCODE zstd DISTKEY,
    product_parent varchar(9) ENCODE zstd,
    product_title varchar(400) ENCODE zstd,
    product_category varchar(24) ENCODE raw,
    star_rating int ENCODE az64,
    helpful_votes int ENCODE zstd,
    total_votes int ENCODE zstd,
    vine varchar(1) ENCODE zstd,
    verified_purchase varchar(1) ENCODE zstd,
    review_headline varchar(128) ENCODE zstd,
    review_body varchar(65535) ENCODE zstd,
    review_date varchar(10) ENCODE bytedict,
    year int ENCODE az64) SORTKEY (product_category)
```

创建表时，我们可以指定一个或多个列作为 SORTKEY。Amazon Redshift 根据 SORTKEY 对磁盘上的数据进行排序存储。因此，我们可以通过选择反映最常用查询类型的 SORTKEY 来优化表。如果我们经常查询最近的数据，可以指定一个时间戳列作为 SORTKEY。如果我们经常基于某一列的范围或等值过滤进行查询，就应该选择该列作为 SORTKEY。由于我们将在下一章中运行大量基于 `product_category` 过滤的查询，让我们选择它作为 SORTKEY。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_143_0.png)

Amazon Redshift Advisor 会持续为频繁查询的表推荐 SORTKEY。Advisor 会生成一个 `ALTER TABLE` 命令，我们可以直接运行，无需重新创建表——不会影响并发的读写查询。请注意，如果 Advisor 没有看到足够的数据（查询）或收益相对较小，它不会提供建议。

我们还可以为每个表定义一种分布样式。当我们将数据加载到表中时，Amazon Redshift 根据表的分布样式将表的行分布到集群节点中。当我们执行查询时，查询优化器会根据需要重新分布行到集群节点，以执行任何连接和聚合。因此，我们的目标应该是优化行分布，以最小化数据移动。我们可以选择三种分布样式：

- **KEY *分布***
  根据一列中的值分布行。
- **ALL *分布***
  将整个表的副本分发到每个节点。
- **EVEN *分布***
  行以循环方式分布在所有节点上，这是默认的分布样式。

对于我们的表，我们选择了基于 `product_id` 的 KEY 分布，因为该列具有高基数、分布均匀，并且可用于与其他表连接。

在任何时候，我们都可以对 Amazon Redshift 查询使用 `EXPLAIN` 来确保 DISTKEY 和 SORTKEY 被利用。如果我们的查询模式随时间变化，我们可能需要重新考虑更改这些键。

此外，我们对大多数列使用了压缩，以减少整体存储占用并降低成本。表 4-2 分析了我们模式中每个 Amazon Redshift 列使用的压缩。

## 表 4-2. 我们的 Amazon Redshift 表中使用的压缩类型

| 列名 | 数据类型 | 编码 | 说明 |
|---|---|---|---|
| marketplace | varchar(2) | zstd | 低基数，值太小，不值得使用更高压缩开销 |
| customer_id | varchar(8) | zstd | 高基数，重复值相对较少 |
| review_id | varchar(14) | zstd | 唯一，基数无界，无重复值 |
| product_id | varchar(10) | zstd | 基数无界，重复值相对较少 |
| product_parent | varchar(10) | zstd | 基数无界，重复词相对较少 |
| product_title | varchar(400) | zstd | 基数无界，重复词相对较少 |
| product_category | varchar(24) | raw | 低基数，许多重复值，但作为第一个 SORT KEY 使用 raw |
| star_rating | int | az64 | 低基数，许多重复值 |
| helpful_votes | int | zstd | 相对高基数 |
| total_votes | int | zstd | 相对高基数 |
| vine | varchar(1) | zstd | 低基数，值太小，不值得使用更高压缩开销 |
| verified_purchase | varchar(1) | zstd | 低基数，值太小，不值得使用更高压缩开销 |
| review_headline | varchar(128) | zstd | 可变长度文本，高基数，重复词较少 |
| review_body | varchar(65535) | zstd | 可变长度文本，高基数，重复词较少 |
| review_date | varchar(10) | bytedict | 固定长度，相对低基数，许多重复值 |
| year | int | az64 | 低基数，许多重复值 |

![](img/9bd647f63ec7996208e1a8053ccf3d1a_144_0.png)

虽然 AWS CEO Andy Jassy 坚持认为“经验没有压缩算法”，但数据有压缩算法。压缩是不断增长的大数据世界中的一个强大工具。所有现代大数据处理工具都支持压缩，包括 Amazon Athena、Redshift、Parquet、pandas 和 Apache Spark。对 `varchar(1)` 这样的小值使用压缩可能不会提高性能。然而，由于原生硬件支持，使用压缩几乎没有缺点。

zstd 是一种通用压缩算法，适用于多种不同的数据类型和列大小。`star_rating` 和 `year` 字段设置为默认的 `az64` 编码，适用于大多数数字和日期字段。对于大多数列，我们通过为整数使用默认的 `az64` 编码，并为其他所有内容（包括文本）覆盖默认的 `lzo` 编码而采用灵活的 `zstd` 编码，从而获得了快速收益。

我们对 `review_date` 使用 `bytedict` 对基于字符串的日期（YYYY-MM-DD）进行字典编码。虽然它看似有大量唯一值，但 `review_date` 实际上包含少量唯一值，因为在 20 年的时间跨度内只有大约 7,300 天（每年 365 天 × 20 年）。这个基数足够低，只需几个比特就能捕获所有可能的日期，而不是为每个日期使用完整的 `varchar(10)`。

虽然 `product_category` 是 `bytedict` 字典编码的绝佳候选者，但它是我们第一个（在这种情况下也是唯一的）`SORTKEY`。作为性能最佳实践，第一个 `SORTKEY` 不应被压缩。

虽然 `marketplace`、`product_category`、`vine` 和 `verified_purchase` 似乎是 `bytedict` 的良好候选者，但它们的数据量太小，无法从额外的开销中受益。目前，我们仍将其保留为 `zstd`。

如果我们有一个现有的 Amazon Redshift 表需要优化，我们可以在 Amazon Redshift 中运行 `ANALYZE COMPRESSION` 命令，生成如下建议的压缩编码报告：

```
ANALYZE COMPRESSION redshift.customer_reviews_tsv_2015
```

结果将是一个类似下表的表格，显示如果我们切换到另一种编码，压缩率的预期提升百分比：

| 列名 | 编码 | 预期缩减百分比 (%) |
|---|---|---|
| marketplace | zstd | 90.84 |
| customer_id | zstd | 38.88 |
| review_id | zstd | 36.56 |
| product_id | zstd | 44.15 |
| product_parent | zstd | 44.03 |
| product_title | zstd | 30.72 |
| product_category | zstd | 99.95 |
| star_rating | az64 | 0 |
| helpful_votes | zstd | 47.58 |
| total_votes | zstd | 39.75 |
| vine | zstd | 85.03 |
| verified_purchase | zstd | 73.09 |
| review_headline | zstd | 30.55 |
| review_body | zstd | 32.19 |
| review_date | bytedict | 64.1 |
| year | az64 | 0 |

我们是在一个未指定任何 `ENCODE` 属性的 `CREATE TABLE` 版本上执行此分析的。默认情况下，Amazon Redshift 会为数值/日期类型使用 `az64`，为其他所有类型使用 `lzo`（因此对于 `az64` 的建议，增益为 0%）。我们也可以使用 `ALTER TABLE` 语句来更改每列使用的压缩方式。

请记住，这些建议并不总是适合我们的特定环境。我们应该为我们的数据集尝试不同的编码，并查询 `STV_BLOCKLIST` 表以比较物理块数量的缩减百分比。例如，分析器建议对我们的 `SORTKEY` `product_category` 使用 `zstd`，但我们的经验表明，当我们压缩 `SORT KEY` 时，查询性能会下降。我们正在利用额外的磁盘空间来提高查询性能。

Amazon Redshift 支持自动表优化和其他自调优功能，这些功能利用机器学习来优化峰值性能并适应不断变化的工作负载。性能优化包括自动清理删除、智能工作负载管理、自动表排序以及自动选择分布键和排序键。

## 使用布隆过滤器提高查询性能

Amazon Redshift 是一个分布式查询引擎，而 S3 是一个分布式对象存储。分布式系统由许多集群实例组成。为了提高分布式查询的性能，我们需要最小化被扫描的实例数量以及实例之间传输的数据量。

布隆过滤器是一种概率性且内存高效的数据结构，它有助于回答这样一个问题：“这个特定的集群实例是否包含可能包含在查询结果中的数据？”布隆过滤器的回答要么是明确的“否”，要么是“可能”。如果布隆过滤器回答“否”，引擎将完全跳过该集群实例，并扫描那些布隆过滤器回答“可能”的剩余实例。

通过过滤掉与给定查询不匹配的数据行，布隆过滤器为连接查询带来了巨大的性能提升。而且由于布隆过滤发生在靠近数据源的地方，因此在分布式集群的节点之间进行连接查询时，数据传输被最小化。这最终提高了像 S3 这样的数据存储的查询性能。

Amazon Redshift Spectrum 实际上会自动为外部数据（如 S3）创建和管理布隆过滤器，但我们应该意识到它们在提高分布式数据存储查询性能方面的重要性。布隆过滤器是贯穿整个分布式计算（包括分布式查询引擎）的一种模式。

## Amazon Redshift Spectrum 中的物化视图

物化视图为外部数据源（如 S3）提供了可重复且可预测的查询性能。它们在 SQL 查询执行之前对数据进行预转换和预连接。物化视图可以使用 Amazon Redshift Spectrum 手动更新或按预定义的计划更新。

## 总结

在本章中，我们概述了如何将数据加载到 Amazon S3，讨论了 S3 数据湖的价值，并展示了如何利用 Amazon Athena 等服务在无需物理移动数据的情况下，对 S3 中的数据运行临时 SQL 查询。我们展示了如何使用 AWS Glue Crawler 持续摄取新的应用数据。我们还介绍了我们的数据集——Amazon Customer Reviews Dataset，我们将在本书的后续部分中使用它。

由于不同的用例需要不同格式的数据，我们详细阐述了如何使用 Athena 将制表符分隔的数据转换为针对查询优化的列式 Parquet 数据。

我们 S3 数据湖中的数据通常不仅需要数据科学和机器学习团队访问，还需要商业智能团队访问。我们介绍了基于 Amazon Redshift（AWS 的 PB 级云数据仓库）的 Lake House 架构。我们展示了如何使用 Amazon Redshift Spectrum 跨数据存储（包括 Amazon Redshift 和 S3）组合查询。

在本章结束时，我们讨论了各种数据压缩格式和 S3 分层选项，展示了它们如何降低成本并提高查询性能。

在第 5 章中，我们将更详细地探索该数据集。我们将运行查询以理解和可视化我们的数据集。我们还将展示如何使用 Apache Spark 和 Amazon SageMaker Processing Jobs 检测数据异常。

# 第 5 章

## 探索数据集

在上一章中，我们演示了如何使用 Amazon Athena 和 Redshift 将数据摄取到云中。Amazon Athena 为 S3 中的数据提供临时、无服务器的 SQL 查询，无需设置、扩展和管理任何集群。Amazon Redshift 为企业报告和商业智能工作负载提供最快的查询性能——特别是那些涉及跨多个数据源（包括关系数据库和平面文件）的复杂 SQL（包含多个连接和子查询）的工作负载。我们使用 AWS Glue Catalog 为基于 S3 的数据湖创建了数据目录映射。我们使用 Athena 在数据湖上运行了临时查询。并且我们使用 Amazon Redshift 在数据仓库上运行了查询。

我们也初步了解了我们的数据集。正如我们所知，Amazon Customer Reviews Dataset 包含了从 1995 年到 2015 年，Amazon.com 网站上 43 个不同产品类别中超过 1.5 亿条客户产品评论。该数据集包含实际的客户评论文本以及额外的元数据。它有两种格式：基于行的制表符分隔值（TSV）和基于列的 Apache Parquet。

在本章中，我们将使用 SageMaker Studio 集成开发环境（IDE）作为数据分析和模型开发生命周期的主要工作空间。SageMaker Studio 提供完全托管的 Jupyter Notebook 服务器。只需点击几下，我们就可以配置 SageMaker Studio IDE，并开始使用 Jupyter notebooks 运行临时数据分析和启动基于 Apache Spark 的数据质量作业。

我们将在本书的剩余部分中使用 SageMaker Studio，在第 6 章中启动数据处理和特征工程作业，在第 7 章中训练模型，在第 8 章中优化模型，在第 9 章中部署模型，在第 10 章中构建管道，在第 11 章中开发流式应用程序，并在第 12 章中保护我们的数据科学项目。

让我们更深入地探索我们的数据集，并分析我们的数据以寻找相关性、异常、偏差、不平衡和有用的业务洞察。这些数据分析和探索的知识将为我们在第 6 章中的数据偏差、特征选择和特征工程，以及第 7 章和第 9 章中的模型偏差、公平性和可解释性分析做好准备。

## 在 AWS 中探索数据的工具

让我们介绍一些将协助我们完成数据探索任务的工具和服务。为了为正确的目的选择正确的工具，我们将描述 AWS 中可用工具的广度和深度，并使用这些工具来回答关于我们 Amazon Customer Reviews Dataset 的问题。

为了从在 SageMaker Studio IDE 中运行的 Jupyter notebooks 与 AWS 资源进行交互，我们利用 AWS Python SDK Boto3 和 Python DB 客户端 PyAthena 连接到 Athena，使用 Python SQL 工具包 SQLAlchemy 连接到 Amazon Redshift，并使用开源的 AWS Data Wrangler 库来简化 pandas 与 Amazon S3、Athena、Redshift、Glue 和 EMR 之间的数据移动。

> 开源的 AWS Data Wrangler 库与 SageMaker Data Wrangler 无关。这是一个不幸的名称冲突。AWS Data Wrangler 专注于将一般数据摄取到 AWS 存储服务（如 Amazon S3、Athena、Redshift 等）中以及在这些服务之间移动，而 SageMaker Data Wrangler 专注于基于 ML 的数据摄取、分析和转换，以构建可重现的管道。我们将在本章后面更详细地描述 SageMaker Data Wrangler，并描述何时使用其中一个而不是另一个。

Amazon EMR 支持灵活、高度分布式的处理和分析框架，如 Apache Spark 和 Hadoop。Amazon EMR 是一项托管服务，具有自动集群设置和自动扩展功能，并支持 Spot 实例。Amazon EMR 允许我们运行具有特定计算、内存和存储参数的自定义作业，以优化我们的分析查询。Amazon EMR Studio 是一个用于在 AWS 上进行数据处理的统一 IDE。SageMaker Studio 也通过特定于 EMR 的 Jupyter 内核（包括 PySpark）支持 Amazon EMR。

QuickSight 是一项快速、易于使用的商业智能服务，可从许多数据源（跨多种设备）构建可视化、执行临时分析和构建仪表板。

## 使用 SageMaker Studio 可视化我们的数据湖

在本节中，我们将开始使用 Amazon SageMaker Studio IDE，它为我们提供了托管的 Jupyter 笔记本。我们将使用第 4 章介绍的 Amazon 客户评论数据集。以下是该数据集模式的另一个快速概览：

- **marketplace**：两位字母的国家代码（在此情况下，仅为“US”）。
- **customer_id**：用于聚合单个作者撰写的评论的随机标识符。
- **review_id**：评论的唯一 ID。
- **product_id**：亚马逊标准识别号（ASIN）。
- **product_parent**：多个 ASIN（同一产品的不同变体）可以归并到一个父级下。
- **product_title**：产品的标题描述。
- **product_category**：用于对评论进行分组的广泛产品类别。
- **star_rating**：评论的 1 到 5 星评级，其中 1 为最差，5 为最佳。
- **helpful_votes**：评论获得的有用投票数。
- **total_votes**：评论获得的总投票数。
- **vine**：该评论是否为 Vine 计划的一部分？
- **verified_purchase**：该评论是否来自已验证的购买？
- **review_headline**：评论的标题。
- **review_body**：评论的实际文本。
- **review_date**：提交评论的日期。

## 准备 SageMaker Studio 以可视化我们的数据集

为了在本 Jupyter 笔记本中进行探索性数据分析，我们将使用 pandas、NumPy、Matplotlib 和 Seaborn，这些可能是 Python 中最常用的数据分析和数据可视化库。Seaborn 构建在 Matplotlib 之上，增加了对 pandas 的支持，并通过简化的 API 提供了更高级的可视化。我们还将使用 PyAthena（Amazon Athena 的 Python 数据库客户端）直接从笔记本中运行 Athena 查询：

```python
import pandas as pd

import numpy as np

import matplotlib.pyplot as plt
%matplotlib inline
%config InlineBackend.figure_format='retina'

import seaborn as sns
```

在使用配备 Retina 显示屏的 Mac 时，请确保指定 retina 设置，以便在 Mac 上使用 Matplotlib 获得更高分辨率的图像。

让我们在 Amazon Athena 中定义存储 Amazon 客户评论数据集信息的数据库和表：

```python
database_name = 'dsoaws'
table_name = 'amazon_reviews_parquet'
```

至此，我们已准备好直接从笔记本运行我们的第一个 SQL 查询。

## 在 SageMaker Studio 中运行示例 Athena 查询

在下面展示的第一个示例中，我们将查询数据集以获取不同产品类别的列表。PyAthena 建立与数据源的连接。然后，我们将使用 pandas 执行 SQL 命令，传递要执行的 SQL 语句和 PyAthena 连接对象：

```python
# PyAthena imports
from pyathena import connect

# Set the Athena query results S3 bucket
s3_staging_dir = 's3://{0}/athena/staging'.format(bucket)

# Set up the PyAthena connection
conn = connect(region_name=region, s3_staging_dir=s3_staging_dir)

# The SQL statement to execute
sql_statement="""
SELECT DISTINCT product_category from {0}.{1}
ORDER BY product_category
""".format(database_name, table_name)

# Execute the SQL statement with pandas
import pandas as pd
pd.read_sql(sql_statement, conn)
```

以下是查询所有产品类别的 `read_sql()` 调用结果：

| product_category | product_category (continued) |
| :--- | :--- |
| Apparel | Luggage |
| Automotive | Major Appliances |
| Baby | Mobile_Apps |
| Beauty | Mobile_Electronics |
| Books | Music |
| Camera | Musical Instruments |
| Digital_Ebook_Purchase | Office Products |
| Digital_Music_Purchase | Outdoors |
| Digital_Software | PC |
| Digital_Video_Download | Personal_Care_Appliances |
| Digital_Video_Games | Pet Products |
| Electronics | Shoes |
| Furniture | Software |
| Gift Card | Sports |
| Grocery | Tools |
| Health & Personal Care | Toys |
| Home | Video |
| Home Entertainment | Video DVD |
| Home Improvement | Video Games |
| Jewelry | Watches |
| Kitchen | Wireless |
| Lawn and Garden | |

如果处理的数据集大小超过笔记本服务器可用内存，我们可能需要使用 pandas 游标。将数据读入 DataFrame 时，请注意文件大小。处理大型数据集时，我们很容易超出可用内存。

## 使用 Athena 和 SageMaker 深入探索数据集

我们需要理解数据，以便为下一步的特征选择和特征工程做好准备。我们将运行跨数据的查询，以了解数据相关性、识别数据异常和类别不平衡。

让我们使用 Athena、SageMaker Studio、Matplotlib 和 Seaborn 来追踪整个数据集上以下问题的答案：

1.  哪些产品类别的平均评分最高？
2.  哪些产品类别的评论数量最多？
3.  根据首次评论的日期，每个产品类别何时在亚马逊目录中上架？
4.  每个产品类别的星级评分（1-5）分布情况如何？
5.  星级评分随时间如何变化？某些产品类别在全年中是否存在下降点？
6.  哪些星级评分（1-5）最有帮助？
7.  评论长度（单词数）的分布情况如何？

从这里开始，我们将只展示 Athena 查询和结果。执行和呈现结果的完整源代码可在随附的 GitHub 仓库中找到。

### 1. 哪些产品类别的平均评分最高？

以下是回答此问题的 SQL 查询：

```sql
SELECT product_category, AVG(star_rating) AS avg_star_rating
FROM dsoaws.amazon_reviews_parquet
GROUP BY product_category
ORDER BY avg_star_rating DESC
```

让我们使用 Seaborn 和 Matplotlib 将结果绘制为水平条形图，以提供哪些产品类别平均更受欢迎的高级概览。在接下来的几章中选择训练数据集时，我们可能需要考虑这种分布。

图 5-1 显示，亚马逊礼品卡是评分最高的产品类别，平均星级评分为 4.73，其次是音乐购买，平均为 4.64，音乐，平均为 4.44。

图 5-1. 礼品卡是亚马逊.com 市场上评分最高的产品类别。

### 2. 哪些产品类别的评论数量最多？

以下是回答此问题的 SQL 查询：

```sql
SELECT product_category,
       COUNT(star_rating) AS count_star_rating
FROM dsoaws.amazon_reviews_parquet
GROUP BY product_category
ORDER BY count_star_rating DESC
```

让我们再次使用 Seaborn 和 Matplotlib 将结果绘制为水平条形图，如图 5-2 所示。

图 5-2. “Books”产品类别拥有近 2000 万条评论。

从图 5-2 中我们可以看到，“Books”产品类别的评论数量最多，接近 2000 万。这很合理，因为亚马逊.com 最初在 1995 年推出时就是“地球上最大的书店”。

评论数量第二多的类别是“Digital_Ebook_Purchase”，代表 Kindle 书籍评论。因此我们注意到，书籍评论——无论是印刷版还是电子书——仍然占据了最多的评论数量。

“Personal_Care_Appliances”的评论数量最少。这可能是因为该产品类别是最近才添加的。

让我们通过查询每个类别的首次评论来验证这一点，这将为我们提供产品类别上线的大致时间线。

### 3. 每个产品类别何时在亚马逊目录中上架？

首次评论日期是每个产品类别在亚马逊.com 上线时间的有力指标。以下是回答此问题的 SQL 查询：

```sql
SELECT
    product_category,
    MIN(year) AS first_review_year
FROM dsoaws.amazon_reviews_parquet
GROUP BY product_category
ORDER BY first_review_year
```

结果应与此类似：

| product_category | first_review_year |
| :--- | :--- |
| Books | 1995 |
| Video Games | 1997 |
| Office Products | 1998 |
| Pet Products | 1998 |
| Software | 1998 |
| Gift Card | 2004 |
| Digital_Video_Games | 2006 |
| Digital_Software | 2008 |
| Mobile_Apps | 2010 |

我们可以看到，个人护理电器确实是稍后才添加到亚马逊.com 目录中的，但这似乎并不是评论数量少的唯一原因。移动应用程序似乎是在 2010 年左右添加的。

让我们可视化每个类别每年的首次评论数量，如图 5-3 所示。

我们注意到，我们的许多首次产品类别评论（13 个）发生在 1999 年。无论这是否真的与这些产品类别在

## 4. 各产品类别的星级评分（1-5星）分布情况如何？

以下是回答此问题的SQL查询：

```sql
SELECT product_category,
       star_rating,
       COUNT(*) AS count_reviews
FROM dsoaws.amazon_reviews_parquet
GROUP BY product_category, star_rating
ORDER BY product_category ASC, star_rating DESC,
         count_reviews
```

结果应与此类似（已缩短）：

| product_category | star_rating | count_reviews |
| :--- | :--- | :--- |
| Apparel | 5 | 3320566 |
| Apparel | 4 | 1147237 |
| Apparel | 3 | 623471 |
| Apparel | 2 | 369601 |
| Apparel | 1 | 445458 |
| Automotive | 5 | 2300757 |
| Automotive | 4 | 526665 |
| Automotive | 3 | 239886 |
| Automotive | 2 | 147767 |
| Automotive | 1 | 299867 |
| ... | ... | ... |

有了这些信息，我们还可以快速按星级评分分组，并统计每个评分（5、4、3、2、1星）的评论数量：

```sql
SELECT star_rating,
       COUNT(*) AS count_reviews
FROM dsoaws.amazon_reviews_parquet
GROUP BY star_rating
ORDER BY star_rating DESC, count_reviews
```

结果应与此类似：

| star_rating | count_reviews |
|---|---|
| 5 | 93200812 |
| 4 | 26223470 |
| 3 | 12133927 |
| 2 | 7304430 |
| 1 | 12099639 |

大约62%的评论是5星评分。当我们进行特征工程以准备模型训练时，会再次讨论这种星级评分的相对不平衡问题。

我们现在可以可视化一个堆叠百分比水平条形图，显示每个产品类别中各星级评分的比例如图5-4所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_158_0.png)

我们看到，5星和4星评分在每个产品类别中占比最大。但让我们看看是否能发现产品满意度随时间的变化差异。

## 5. 星级评分随时间如何变化？某些产品类别在全年中是否存在下降点？

首先，让我们看看所有产品类别多年来的平均星级评分。以下是回答此问题的SQL查询：

```sql
SELECT year, ROUND(AVG(star_rating), 4) AS avg_rating
FROM dsoaws.amazon_reviews_parquet
GROUP BY year
ORDER BY year;
```

结果应与此类似：

| year | avg_rating |
|---|---|
| 1995 | 4.6169 |
| 1996 | 4.6003 |
| 1997 | 4.4344 |
| 1998 | 4.3607 |
| 1999 | 4.2819 |
| 2000 | 4.2569 |
| ... | ... |
| 2010 | 4.069 |
| 2011 | 4.0516 |
| 2012 | 4.1193 |
| 2013 | 4.1977 |
| 2014 | 4.2286 |
| 2015 | 4.2495 |

如果我们将此绘制成图，如图5-5所示，我们会注意到总体呈上升趋势，在2004年和2011年有两个低点。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_160_0.png)

图5-5. 所有产品类别随时间变化的平均星级评分。

现在让我们看看按评论数量排名前五的产品类别（'Books'、'Digital_Ebook_Purchase'、'Wireless'、'PC'和'Home'）。以下是回答此问题的SQL查询：

```sql
SELECT
    product_category,
    year,
    ROUND(AVG(star_rating), 4) AS avg_rating_category
FROM dsoaws.amazon_reviews_parquet
WHERE product_category IN
    ('Books', 'Digital_Ebook_Purchase', 'Wireless', 'PC', 'Home')
GROUP BY product_category, year
ORDER BY year
```

结果应与此类似（已缩短）：

| product_category | year | avg_rating_category |
| :--- | :--- | :--- |
| Books | 1995 | 4.6111 |
| Books | 1996 | 4.6024 |
| Books | 1997 | 4.4339 |
| Home | 1998 | 4.4 |
| Wireless | 1998 | 4.5 |
| Books | 1998 | 4.3045 |
| Home | 1999 | 4.1429 |
| Digital_Ebook_Purchase | 1999 | 5.0 |
| PC | 1999 | 3.7917 |
| Wireless | 1999 | 4.1471 |

如果现在我们将此绘制成图，如图5-6所示，我们可以看到一些有趣的现象。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_161_0.png)

图5-6. 各产品类别（前5名）随时间变化的平均星级评分。

虽然书籍的星级评分相对稳定，数值在4.1到4.6之间，但其他类别受客户满意度的影响更大。数字电子书购买（Kindle书籍）似乎波动很大，在2005年低至3.5，在2003年高达5.0。这绝对需要我们更仔细地研究数据集，以确定这是由于该时期评论有限、某种数据偏差，还是确实反映了我们客户的声音。

## 6. 哪些星级评分（1-5星）被认为最有帮助？

以下是回答此问题的SQL查询：

```sql
SELECT star_rating,
       AVG(helpful_votes) AS avg_helpful_votes
FROM dsoaws.amazon_reviews_parquet
GROUP BY star_rating
ORDER BY star_rating DESC
```

结果应与此类似：

| star_rating | avg_helpful_votes |
|---|---|
| 5 | 1.672697561905362 |
| 4 | 1.6786973653753678 |
| 3 | 2.048089542651773 |
| 2 | 2.5066350146417995 |
| 1 | 3.6846412525200134 |

我们看到，客户认为负面评论比正面评论更有帮助，这在图5-7中得到了可视化。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_162_0.png)

图5-7. 客户认为负面评论（1星评分）最有帮助。

## 7. 评论长度（单词数）的分布情况如何？

以下是回答此问题的SQL查询：

```sql
SELECT CARDINALITY(SPLIT(review_body, ' ')) as num_words
FROM dsoaws.amazon_reviews_parquet
```

我们可以通过百分位数来描述结果分布：

```python
summary = df['num_words']\
    .describe(percentiles=\
              [0.10, 0.20, 0.30, 0.40, 0.50, 0.60, 0.70, 0.80, 0.90, 1.00])
```

摘要结果应与此类似：

```
count    396601.000000
mean         51.683405
std         107.030844
min           1.000000
10%           2.000000
20%           7.000000
30%          19.000000
40%          22.000000
50%          26.000000
60%          32.000000
70%          43.000000
80%          63.000000
90%         110.000000
100%        5347.000000
max         5347.000000
```

如果现在我们将此绘制成图，如图5-8所示，我们可以看到80%的评论单词数在63个或更少。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_163_0.png)

图5-8. 直方图可视化了评论长度的分布。

## 查询我们的数据仓库

此时，我们将使用Amazon Redshift来查询和可视化用例。与Athena示例类似，我们首先需要准备SageMaker Studio环境。

## 从SageMaker Studio运行示例Amazon Redshift查询

在以下示例中，我们将查询数据集以获取每个产品类别的唯一客户数量。我们可以使用pandas的`read_sql_query`函数来运行我们的SQLAlchemy查询，并将查询结果存储在pandas DataFrame中：

```python
df = pd.read_sql_query("""
    SELECT product_category, COUNT(DISTINCT customer_id) as num_customers
    FROM redshift.amazon_reviews_tsv_2015
    GROUP BY product_category
    ORDER BY num_customers DESC
""", engine)

df.head(10)
```

输出应与此类似：

| product_category | num_customers |
|---|---|
| Wireless | 1979435 |
| Digital_Ebook_Purchase | 1857681 |
| Books | 1507711 |
| Apparel | 1424202 |
| Home | 1352314 |
| PC | 1283463 |
| Health & Personal Care | 1238075 |
| Beauty | 1110828 |
| Shoes | 1083406 |
| Sports | 1024591 |

我们可以看到，Wireless产品类别拥有最多的提供评论的唯一客户，其次是Digital_Ebook_Purchase和Books类别。我们现在已准备好查询Amazon Redshift以获取更深入的客户洞察。

## 使用Amazon Redshift和SageMaker深入探索数据集

现在，让我们查询2015年在Amazon Redshift中的数据，以更深入地了解我们的客户，并找到以下问题的答案：

- 1. 2015年哪些产品类别的评论最多？
- 2. 2015年哪些产品的评论最有帮助？这些评论有多长？
- 3. 2015年星级评分如何变化？某些产品类别在全年中是否存在下降点？
- 4. 2015年哪些客户撰写了最有帮助的评论？他们写了多少评论？跨越多少个类别？他们的平均星级评分是多少？
- 5. 2015年哪些客户对同一产品提供了不止一条评论？他们对每个产品的平均星级评分是多少？

![](img/9bd647f63ec7996208e1a8053ccf3d1a_164_0.png)

与Athena示例一样，我们只展示Amazon Redshift SQL查询和结果。执行和呈现结果的完整源代码可在随附的GitHub仓库中找到。

让我们运行查询并找出答案！

## 1. 2015年哪些产品类别的评论数量最多？

以下是回答此问题的SQL查询：

```sql
SELECT
    year,
    product_category,
    COUNT(star_rating) AS count_star_rating
FROM
    redshift.amazon_reviews_tsv_2015
GROUP BY
    product_category,
    year
ORDER BY
    count_star_rating DESC,
    year DESC
```

结果应与此数据子集类似：

| year | product_category | count_star_rating |
|---|---|---|
| 2015 | Digital_Ebook_Purchase | 4533519 |
| 2015 | Wireless | 2998518 |
| 2015 | Books | 2808751 |
| 2015 | Apparel | 2369754 |
| 2015 | Home | 2172297 |
| 2015 | Health & Personal Care | 1877971 |
| 2015 | PC | 1877971 |
| 2015 | Beauty | 1816302 |
| 2015 | Digital_Video_Download | 1593521 |
| 2015 | Sports | 1571181 |
| ... | ... | ... |

我们注意到，图书仍然是评论最多的产品类别，但实际上现在是电子书（Kindle图书）。让我们将结果可视化为水平条形图，如图5-9所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_166_0.png)

图5-9. 2015年，Digital_Ebook_Purchase拥有最多的评论。

## 2. 2015年哪些产品的评论最有帮助？

此外，这些评论有多长？以下是回答此问题的SQL查询：

```sql
SELECT
    product_title,
    helpful_votes,
    LENGTH(review_body) AS review_body_length,
    SUBSTRING(review_body, 1, 100) AS review_body_substring
FROM
    redshift.amazon_reviews_tsv_2015
ORDER BY
    helpful_votes DESC LIMIT 10
```

结果应与此类似：

| product_title | helpful_votes | review_body_length | review_body_substring |
|---|---|---|---|
| Fitbit Charge HR Wireless Activity Wristband | 16401 | 2824 | Full disclosure, I ordered the Fitbit Charge HR only after I gave up on Jawbone fulfilling my preord |
| Kindle Paperwhite | 10801 | 16338 | Review updated September 17, 2015<br /><br />As a background, I am a retired Information Systems pro |
| Kindle Paperwhite | 8542 | 9411 | [[VIDEOID:755c0182976ece27e407ad2367f3a8e]]If you're reading reviews of the new 3rd generation Pape |
| Weslo Cadence G 5.9 Treadmill | 6246 | 4295 | I got the Weslo treadmill and absolutely dig it. I'm 6'2&#34;, 230 lbs. and like running outside (ab |
| Haribo Gummi Candy Gold-Bears | 6201 | 4736 | It was my last class of the semester, and the final exam was worth 30% of our grade.<br />After a la |
| FlipBelt - World's Best Running Belt & Fitness Workout Belt | 6195 | 211 | The size chart is wrong on the selection. I've attached a photo so you can see what you really need. |
| Amazon.com eGift Cards | 5987 | 3498 | I think I am just wasting time writing this, but this must have happened to someone else. Something |
| Melanie's Marvelous Measles | 5491 | 8028 | If you enjoyed this book, check out these other fine titles from the same author:<br /><br />Abby's |
| Tuft & Needle Mattress | 5404 | 4993 | tl;dr: Great mattress, after some hurdles that were deftly cleared by stellar customer service. The |
| Ring Wi-Fi Enabled Video Doorbell | 5399 | 3984 | First off, the Ring is very cool. I really like it and many people that come to my front door (sale |

我们看到，“Fitbit Charge HR Wireless Activity Wristband”在2015年获得了最有帮助的评论，总共有16,401票，评论长度也相当可观，为2,824个字符。紧随其后的是两条关于“Kindle Paperwhite”的评论，人们分别撰写了16,338和9,411个字符的较长评论。

## 3. 2015年星级评分是如何变化的？

此外，某些产品类别在全年中是否存在评分下降点？以下是回答此问题的SQL查询：

```sql
SELECT
    CAST(DATE_PART('month', TO_DATE(review_date, 'YYYY-MM-DD')) AS integer)
    AS month,
    AVG(star_rating ::FLOAT) AS avg_rating
FROM redshift.amazon_reviews_tsv_2015
GROUP BY month
ORDER BY month
```

结果应与此类似：

| month | avg_rating |
|---|---|
| 1 | 4.277998926134835 |
| 2 | 4.267851231035101 |
| 3 | 4.261042822856084 |
| 4 | 4.247727865199895 |
| 5 | 4.239633709986397 |
| 6 | 4.235766635971452 |
| 7 | 4.230284081689972 |
| 8 | 4.231862792031927 |

我们注意到，数据只到2015年8月。我们还可以发现平均评分在缓慢下降，这一点在图5-10中可以清楚地看到。虽然我们没有确切的解释，但这种下降在2015年可能已被调查过。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_168_0.png)

图5-10. 2015年所有产品类别的平均星级评分。

现在让我们探究一下，这是由于某个产品类别的客户满意度急剧下降，还是所有类别的普遍趋势。以下是回答此问题的SQL查询：

```sql
SELECT
    product_category,
    CAST(DATE_PART('month', TO_DATE(review_date, 'YYYY-MM-DD')) AS integer)
    AS month,
    AVG(star_rating ::FLOAT) AS avg_rating
FROM redshift.amazon_reviews_tsv_2015
GROUP BY product_category, month
ORDER BY product_category, month
```

结果应与此类似（已缩短）：

| product_category | month | avg_rating |
|---|---|---|
| Apparel | 1 | 4.159321618698804 |
| Apparel | 2 | 4.123969612021801 |
| Apparel | 3 | 4.109944336469443 |
| Apparel | 4 | 4.094360325567125 |
| Apparel | 5 | 4.0894595692213125 |
| Apparel | 6 | 4.09617799917213 |
| Apparel | 7 | 4.097665115845663 |
| Apparel | 8 | 4.112790034578352 |
| Automotive | 1 | 4.325502388403887 |
| Automotive | 2 | 4.318120214368761 |
| ... | ... | ... |

让我们将结果可视化，以便更容易发现趋势，如图5-11所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_169_0.png)

图5-11. 2015年各产品类别的平均星级评分随时间变化。

虽然图表有点杂乱，但我们可以看到大多数类别在各月份的平均星级评分趋势相同，有三个类别的波动比其他类别更大：“Digital Software”、“Software”和“Mobile Electronics”。然而，它们在全年中都在改善，这是好事。

## 4. 2015年哪些客户撰写了最有帮助的评论？

此外，他们写了多少评论？跨越多少个类别？他们的平均星级评分是多少？以下是回答这些问题的SQL查询：

```sql
SELECT
    customer_id,
    AVG(helpful_votes) AS avg_helpful_votes,
    COUNT(*) AS review_count,
    COUNT(DISTINCT product_category) AS product_category_count,
    ROUND(AVG(star_rating::FLOAT), 1) AS avg_star_rating
FROM
    redshift.amazon_reviews_tsv_2015
GROUP BY
    customer_id
HAVING
    count(*) > 100
ORDER BY
    avg_helpful_votes DESC LIMIT 10;
```

结果应与此类似：

| customer_id | avg_helpful_votes | review_count | product_category_count | avg_star_rating |
|---|---|---|---|---|
| 35360512 | 48 | 168 | 26 | 4.5 |
| 52403783 | 44 | 274 | 25 | 4.9 |
| 28259076 | 40 | 123 | 7 | 4.3 |
| 15365576 | 37 | 569 | 30 | 4.9 |
| 14177091 | 29 | 187 | 15 | 4.4 |
| 28021023 | 28 | 103 | 18 | 4.5 |
| 20956632 | 25 | 120 | 23 | 4.8 |
| 53017806 | 25 | 549 | 30 | 4.9 |
| 23942749 | 25 | 110 | 22 | 4.5 |
| 44834233 | 24 | 514 | 32 | 4.4 |

我们可以看到，这些客户撰写的评论平均获得了最多的有用投票（提供了超过一百条评论），并且跨越了许多不同的类别；这些评论通常反映了积极的情绪。

## 5. 2015年哪些客户为同一产品提供了多条评论？

此外，他们对每个产品的平均星级评分是多少？以下是回答此问题的SQL查询：

```sql
SELECT
    customer_id,
    product_category,
    product_title,
    ROUND(AVG(star_rating::FLOAT), 4) AS avg_star_rating,
    COUNT(*) AS review_count
FROM
    redshift.amazon_reviews_tsv_2015
GROUP BY
    customer_id,
    product_category,
    product_title
HAVING
    COUNT(*) > 1
ORDER BY
    review_count DESC LIMIT 5
```

结果应与此类似：

| customer_id | product_category | product_title | avg_star_rating | review_count |
|---|---|---|---|---|
| 2840168 | Camera | (Create a generic Title per Amazon's guidelines) | 5.0 | 45 |
| 9016330 | Video Games | Disney INFINITY Disney Infinity: Marvel Super Heroes (2.0 Edition) Characters | 5.0 | 23 |
| 10075230 | Video Games | Skylanders Spyro's Adventure: Character Pack | 5.0 | 23 |
| 50600878 | Digital_Ebook_Purchase | The Art of War | 2.35 | 20 |
| 10075230 | Video Games | Activision Skylanders Giants Single Character Pack Core Series 2 | 4.85 | 20 |

请注意，avg_star_rating并不总是整数。这意味着一些客户在不同时间对产品的评分不同。

值得高兴的是，客户9016330认为迪士尼无限：漫威超级英雄视频游戏是5星——即使在玩了23次之后！客户50600878对《*The Art of War*》如此着迷，以至于阅读了20次，但仍然难以从中找到积极的情绪。

## 使用Amazon QuickSight创建仪表板

QuickSight是一项托管的、无服务器的、易于使用的商业分析服务，我们可以利用它来快速构建强大的可视化效果。QuickSight会自动发现我们AWS账户中的数据源，包括MySQL、Salesforce、Amazon Redshift、Athena、S3、Aurora、RDS等等。

让我们使用QuickSight为我们的Amazon Customer Reviews数据集创建一个仪表板。只需点击几下，我们就可以获得按产品类别划分的评论数量可视化，并且可以通过任何设备访问，甚至包括我们的手机。我们可以在数据摄取后使用QuickSight Python SDK自动刷新仪表板。使用QuickSight UI，我们可以看到数据集中的不平衡，如图5-12所示。

## 使用 Amazon SageMaker 和 Apache Spark 检测数据质量问题

数据永远不会完美——尤其是在一个包含超过1.5亿行、跨越20年的数据集中！此外，随着新应用功能的引入和旧功能的淘汰，数据质量实际上可能会随时间推移而下降。数据模式会演变，代码会过时，查询会变慢。

由于上游应用团队并不总是将数据质量作为优先事项，下游的数据工程和数据科学团队需要处理错误或缺失的数据。我们希望确保我们的数据对下游消费者（包括商业智能、机器学习工程和数据科学团队）具有高质量。

图5-13展示了应用程序如何为工程师、科学家和分析师生成数据以供使用——以及各个团队在访问这些数据时可能使用的工具和服务。

数据质量可能会使数据处理管道完全停滞。如果这些问题没有及早发现，可能会导致误导性报告（例如，收入重复计算）、有偏见的AI/ML模型（偏向或排斥单一性别或种族）以及其他非预期的数据产品。

为了及早发现这些数据问题，我们使用了AWS的两个开源库：Deequ和PyDeequ。这些库使用Apache Spark来分析数据质量、检测异常，并使我们能够在凌晨3点“通知数据科学家”有关数据问题。Deequ在模型的完整端到端生命周期中持续分析数据，从特征工程到模型训练再到生产环境中的模型服务。图5-14展示了Deequ架构和组件的高级概览。

Deequ会从一次运行中学习，并在下一次遍历数据集时建议应用新的规则。例如，Deequ在模型训练时学习我们数据集的基线统计数据，然后在新数据到达用于模型预测时检测异常。这个问题在经典上被称为“训练-服务偏差”。本质上，模型是用一组学习到的约束条件训练的，然后模型看到不符合这些现有约束的新数据。这表明数据已经从训练时使用的原始预期分布发生了偏移或偏差。

由于我们有超过1.5亿条评论，我们需要在集群上运行Deequ，而不是在我们的笔记本电脑内部。这是处理大规模数据时的权衡。笔记本电脑适用于小型数据集的探索性分析，但不适合处理大型数据集或训练大型模型。我们将使用笔记本电脑，通过SageMaker处理作业，在一个独立的、临时的、无服务器的Apache Spark集群上启动Deequ Spark作业。

## SageMaker 处理作业

SageMaker处理作业可以在完全托管的、按需付费的AWS基础设施上运行任何Python脚本——或自定义Docker镜像——使用熟悉的开源工具，如scikit-learn和Apache Spark。图5-15展示了SageMaker处理作业容器。

幸运的是，Deequ是Apache Spark之上的高级API，因此我们使用SageMaker处理作业来运行我们的大规模分析作业。

Deequ在概念上类似于TensorFlow Extended——特别是TensorFlow数据验证组件。然而，Deequ建立在流行的开源Apache Spark之上，以提高可用性、可调试性和可扩展性。此外，Apache Spark和Deequ原生支持Parquet格式——这是我们首选的分析文件格式。

## 使用 Deequ 和 Apache Spark 分析我们的数据集

表5-1仅展示了Deequ支持的部分指标。

表5-1. Deequ指标示例

| 指标 | 描述 | 使用示例 |
|---|---|---|
| ApproxCountDistinct | 使用HLL+的近似不同值数量 | ApproxCountDistinct("review_id") |
| ApproxQuantiles | 分布的近似分位数 | ApproxQuantiles("star_rating", quantiles = Seq(0.1, 0.5, 0.9)) |
| Completeness | 列中非空值的比例 | Completeness("review_id") |
| Compliance | 符合给定列约束的行比例 | Compliance("top star_rating", "star_rating >= 4.0") |
| Correlation | 皮尔逊相关系数 | Correlation("total_votes", "star_rating") |
| Maximum | 最大值 | Maximum("star_rating") |
| Mean | 平均值；排除空值 | Mean("star_rating") |
| Minimum | 最小值 | Minimum("star_rating") |
| MutualInformation | 从另一列可以推断出多少关于某一列的信息 | MutualInformation(Seq("total_votes", "star_rating")) |
| Size | DataFrame中的行数 | Size() |
| Sum | 列中所有值的总和 | Sum("total_votes") |
| Uniqueness | 唯一值的比例 | Uniqueness("review_id") |

让我们通过调用PySpark处理器并从我们的笔记本电脑启动一个10节点的Apache Spark集群，来启动基于Apache Spark的Deequ分析器作业。我们选择了高内存的r5实例类型，因为Spark通常在更多内存下表现更好：

```
s3_input_data='s3://{}/amazon-reviews-pds/tsv/'.format(bucket)
s3_output_analyze_data='s3://{}/{}/output/'.format(bucket, output_prefix)

from sagemaker.spark.processing import PySparkProcessor

processor = 
    PySparkProcessor(base_job_name='spark-amazon-reviews-analyzer',
                     role=role,
                     framework_version='2.4',
                     instance_count=10,
                     instance_type='ml.r5.8xlarge',
                     max_runtime_in_seconds=300)

processor.run(submit_app='preprocess-deequ-pyspark.py',
              submit_jars=['deequ-1.0.3-rc2.jar'],
              arguments=['s3_input_data', s3_input_data,
                         's3_output_analyze_data', s3_output_analyze_data,
              ],
              logs=True,
              wait=False
)
```

以下是我们指定要应用于TSV数据集的各种约束的Deequ代码。在本示例中，我们使用TSV以保持与其余示例的一致性，但我们只需一行代码更改即可轻松切换到Parquet：

```
dataset = spark.read.csv(s3_input_data,
                        header=True,
                        schema=schema,
                        sep="\t",
                        quote="")
```

定义分析器：

```
from pydeequ.analyzers import *

analysisResult = AnalysisRunner(spark) \
    .onData(dataset) \
    .addAnalyzer(Size()) \
    .addAnalyzer(Completeness("review_id")) \
    .addAnalyzer(ApproxCountDistinct("review_id")) \
    .addAnalyzer(Mean("star_rating")) \
    .addAnalyzer(Compliance("top star_rating", 
                           "star_rating >= 4.0")) \
    .addAnalyzer(Correlation("total_votes", 
                           "star_rating")) \
    .addAnalyzer(Correlation("total_votes",
    "helpful_votes")) \
    .run()
```

定义检查，计算指标，并验证检查条件：

```
from pydeequ.checks import *
from pydeequ.verification import *

verificationResult = VerificationSuite(spark) \
    .onData(dataset) \
    .addCheck(
        Check(spark, CheckLevel.Error, "Review Check") \
            .hasSize(lambda x: x >= 150000000) \
            .hasMin("star_rating", lambda x: x == 1.0) \
            .hasMax("star_rating", lambda x: x == 5.0)  \
            .isComplete("review_id")  \
            .isUnique("review_id")  \
            .isComplete("marketplace")  \
            .isContainedIn("marketplace", ["US", "UK", "DE", "JP", "FR"])) \
    .run()
```

我们已经定义了要应用于数据集的约束和断言集。让我们运行作业并确保我们的数据符合预期。表5-2展示了我们Deequ作业的结果，总结了我们指定的约束和检查的结果。

表5-2. Deequ作业结果

| check_name | columns | value |
| :--- | :--- | :--- |
| ApproxCountDistinct | review_id | 149075190 |
| Completeness | review_id | 1.00 |
| Compliance | Marketplace contained in US,UK, DE,JP,FR | 1.00 |
| Compliance | top star_rating | 0.79 |
| Correlation | helpful_votes,total_votes | 0.99 |
| Correlation | total_votes,star_rating | -0.03 |
| Maximum | star_rating | 5.00 |
| Mean | star_rating | 4.20 |
| Minimum | star_rating | 1.00 |
| Size | * | 150962278 |
| Uniqueness | review_id | 1.00 |

我们了解到以下信息：

- review_id没有缺失值，并且大约（在2%的精度内）有149,075,190个唯一值。
- 79%的评论的“顶级”星级评分为4或更高。

## 检测我们数据集中的偏差

仅使用几行 Python 代码配合 Seaborn 库（如下所示），我们就能识别出 pandas DataFrame 中三个示例产品类别在五个不同 `star_rating` 类别下的评论数量不平衡。图 5-16 可视化了此数据样本中的这种不平衡。

```python
import seaborn as sns

sns.countplot(data=df,
              x="star_rating",
              hue="product_category")
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_180_0.png)

图 5-16. 数据集在星级评分类别和产品类别之间的评论数量上存在不平衡。

现在，我们将使用 SageMaker Data Wrangler 和 Clarify 来大规模分析我们数据集中的不平衡和其他潜在偏差。

## 使用 SageMaker Data Wrangler 生成和可视化偏差报告

SageMaker Data Wrangler 与 SageMaker Studio 集成，专为机器学习、数据分析、特征工程、特征重要性分析和偏差检测而设计。通过 Data Wrangler，我们可以指定自定义的 Apache Spark 用户定义函数、pandas 代码和 SQL 查询。此外，Data Wrangler 提供了超过 300 种内置数据转换，用于特征工程和偏差缓解。我们将在第 6 章深入探讨用于特征工程的 SageMaker Data Wrangler。现在，让我们使用 Data Wrangler 和 SageMaker Clarify（Amazon SageMaker 的一个功能，我们将在本书剩余部分中使用它来评估偏差、统计漂移/偏移、公平性和可解释性）来分析数据集。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_181_0.png)

SageMaker Data Wrangler 服务与开源的 AWS Data Wrangler 项目不同。AWS Data Wrangler 主要用于数据摄取和在 AWS 服务之间移动数据。SageMaker Data Wrangler 是专注于机器学习的数据摄取、分析和转换的首选工具，因为它在整个机器学习管道中保持完整的数据血缘。

让我们使用 SageMaker Data Wrangler 来分析相对于 `product_category` 列（或在此上下文中通常称为“方面”）的类别不平衡。通常，我们分析的是年龄和种族等敏感方面。我们选择分析 `product_category` 方面，因为例如，撰写礼品卡评论与软件评论时使用的语言可能存在差异。

类别不平衡是数据偏差的一个例子，如果不加以缓解，可能导致模型偏差，即模型不成比例地偏向于过度代表的类别（如 `Gift Card`），而牺牲了代表不足的类别（如 `Digital_Software`）。这可能导致代表不足的、处于劣势的类别的训练误差更高。

换句话说，我们的模型可能比软件更准确地预测礼品卡的 `star_rating`，因为我们的数据集拥有更多的礼品卡评论而非软件评论。这通常被称为针对给定方面（在我们这里是 `product_category`）的“选择偏差”。我们使用 SageMaker Data Wrangler 和 Clarify 来生成包含许多指标的偏差报告，包括类别不平衡（CI）、正比例标签差异（DPL）和 Jensen-Shannon 散度（JS）等。图 5-17 显示了相对于 `Gift Card` 产品类别和目标 `star_rating` 为 5 和 4 的数据子集的类别不平衡。

此偏差报告显示 `Gift Card` 产品类别方面的类别不平衡为 0.45。类别不平衡值范围在区间 [-1, 1] 内。接近 0 的值表示相对于所分析方面的样本分布平衡。接近 -1 和 1 的值表示数据集不平衡，可能需要在继续进行特征选择、特征工程和模型训练之前进行平衡。

- total_votes 和 star_rating 弱相关。
- helpful_votes 和 total_votes 强相关。
- 平均 star_rating 为 4.20。
- 数据集恰好包含 150,962,278 条评论（与近似计数不同值相差 1.27%）。

Deequ 支持 MetricsRepository 的概念，用于随时间跟踪这些指标，并在我们检测到数据质量下降时可能停止我们的管道。以下是创建 FileSystemMetricsRepository、使用修订后的 AnalysisRunner 开始跟踪我们的指标以及加载我们的指标进行比较的代码：

```python
from pydeequ.repository import *

metrics_file = FileSystemMetricsRepository.helper_metrics_file(spark,
    'metrics.json')
repository = FileSystemMetricsRepository(spark, metrics_file)
resultKey = ResultKey(spark, ResultKey.current_milli_time())

analysisResult = AnalysisRunner(spark) \
    .onData(dataset) \
    .addAnalyzer(Size()) \
    .addAnalyzer(Completeness("review_id")) \
    .addAnalyzer(ApproxCountDistinct("review_id")) \
    .addAnalyzer(Mean("star_rating")) \
    .addAnalyzer(Compliance("top star_rating", \
                           "star_rating >= 4.0")) \
    .addAnalyzer(Correlation("total_votes", \
                            "star_rating")) \
    .addAnalyzer(Correlation("total_votes", \
                            "helpful_votes")) \
    .useRepository(repository) \
    .run()

df_result_metrics_repository = repository.load() \
    .before(ResultKey.current_milli_time()) \
    .forAnalyzers([ApproxCountDistinct("review_id")]) \
    .getSuccessMetricsAsDataFrame()
```

Deequ 还根据我们数据集的当前特征建议了有用的约束。当有新数据进入系统且其统计特性可能与原始数据集不同时，这非常有用。在现实世界中，这非常常见，因为新数据一直在涌入。

表 5-3 列出了 Deequ 建议我们添加的检查——以及随附的代码——以便在新数据进入系统时检测异常。

表 5-3. Deequ 建议添加的检查

| column | check | deequ_code |
|---|---|---|
| customer_id | 'customer_id' 的类型为 Integral | .hasDataType("customer_id", ConstrainableDataTypes.Integral) |
| helpful_votes | 'helpful_votes' 没有负值 | .isNonNegative("helpful_votes") |
| review_headline | 'review_headline' 的缺失值少于 1% | .hasCompleteness("review_headline", lambda x: x >= 0.99, Some("It should be above 0.99!")) |
| product_category | 'product_category' 的值范围为 'Books', 'Digital_Ebook_Purchase', 'Wireless', 'PC', 'Home', 'Apparel', 'Health & Personal Care', 'Beauty', 'Video DVD', 'Mobile_Apps', 'Kitchen', 'Toys', 'Sports', 'Music', 'Shoes', 'Digital_Video_Download', 'Automotive', 'Electronics', 'Pet Products', 'Office Products', 'Home Improvement', 'Lawn and Garden', 'Grocery', 'Outdoors', 'Camera', 'Video Games', 'Jewelry', 'Baby', 'Tools', 'Digital_Music_Purchase', 'Watches', 'Musical Instruments', 'Furniture', 'Home Entertainment', 'Video', 'Luggage', 'Software', 'Gift Card', 'Digital_Video_Games', 'Mobile_Electronics', 'Digital_Software', 'Major Appliances', 'Personal_Care_Appliances' | .isContainedIn("product_category", Array("Books", "Digital_Ebook_Purchase", "Wireless", "PC", "Home", "Apparel", "Health & Personal Care", "Beauty", "Video DVD", "Mobile_Apps", "Kitchen", "Toys", "Sports", "Music", "Shoes", "Digital_Video_Download", "Automotive", "Electronics", "Pet Products", "Office Products", "Home Improvement", "Lawn and Garden", "Grocery", "Outdoors", "Camera", "Video Games", "Jewelry", "Baby", "Tools", "Digital_Music_Purchase", "Watches", "Musical Instruments", "Furniture", "Home Entertainment", "Video", "Luggage", "Software", "Gift Card", "Digital_Video_Games", "Mobile_Electronics", "Digital_Software", "Major Appliances", "Personal_Care_Appliances")) |
| vine | 'vine' 的值范围中至少 99.0% 的值为 'N' | .isContainedIn("vine", Array("N"), lambda x: x >= 0.99, Some("It should be above 0.99!")) |

除了 Integral 类型和非负检查外，Deequ 还建议我们将 product_category 约束为当前已知的 43 个值，包括 Books、Software 等。Deequ 还识别出至少 99% 的 vine 值为 N，且少于 1% 的 review_headline 值为空，因此它建议我们未来添加针对这些条件的检查。

除了使用 SageMaker Data Wrangler 检测数据偏差外，SageMaker Clarify 还有助于为模型训练选择最佳列（即“特征”），在训练后检测模型中的偏差，解释模型预测，并检测模型预测输入和输出的统计漂移。图 5-18 展示了 SageMaker Clarify 在机器学习流水线剩余阶段（包括模型训练、调优和部署）中的应用位置。

在第 7 章中，我们将以类似方式计算“训练后”指标，以检测模型预测中的偏差。在第 9 章中，我们将通过为各种分布距离指标设置阈值，将实时指标与模型部署前基于训练模型创建的基线指标集进行比较，并在模型部署后超过阈值时发出警报，从而计算生产环境中实时模型的数据分布漂移和模型可解释性。

## 使用 SageMaker Clarify 处理作业检测偏差

我们还可以将 Clarify 作为 SageMaker 处理作业运行，以大规模持续分析数据集，并在新数据到达时计算偏差指标。以下是使用 DataConfig 指定输入数据集和 BiasConfig 指定要分析的 product_category 分面来配置和运行 SageMakerClarifyProcessor 作业的代码：

```python
from sagemaker import clarify
import pandas as pd

df = pd.read_csv('./amazon_customer_reviews_dataset.csv')
bias_report_output_path = 's3://{}/clarify'.format(bucket)

clarify_processor = clarify.SageMakerClarifyProcessor(
    role=role,
    instance_count=1,
    instance_type='ml.c5.2xlarge',
    sagemaker_session=sess)

data_config = clarify.DataConfig(
    s3_data_input_path=data_s3_uri,
    s3_output_path=bias_report_output_path,
    label='star_rating',
    headers=df.columns.to_list(),
    dataset_type='text/csv')

data_bias_config = clarify.BiasConfig(
    label_values_or_threshold=[5, 4],
    facet_name='product_category',
    facet_values_or_threshold=['Gift Card'],
    group_name=product_category)

clarify_processor.run_pre_training_bias(
    data_config=data_config,
    data_bias_config=data_bias_config,
    methods='all',
    wait=True)
```

我们使用 `methods='all'` 在此“训练前”阶段计算所有数据偏差指标，但也可以指定指标列表，包括 CI、DPL、JS、Kullback–Leibler 散度（KL）、Lp-范数（LP）、总变差距离（TVD）、Kolmogorov–Smirnov 指标（KS）和条件人口差异（CDD）。

一旦 SageMakerClarifyProcessor 作业完成对数据集偏差的分析，我们可以在 SageMaker Studio 中查看生成的偏差报告，如图 5-19 所示。此外，SageMaker Clarify 会生成包含偏差指标的 *analysis.json* 和用于可视化偏差指标并与同事共享的 *report.ipynb*。

## 使用 SageMaker Clarify 开源库将偏差检测集成到自定义脚本中

SageMaker 还提供 Clarify 作为独立的开源 Python 库，以便将偏差和漂移检测集成到我们的自定义 Python 脚本中。以下是使用 smclarify Python 库从 Python 脚本中检测 CSV 文件偏差和类别不平衡的示例。要安装此库，请使用 `pip install smclarify`：

```python
from smclarify.bias import report
import pandas as pd

df = pd.read_csv('./amazon_customer_reviews_dataset.csv')

facet_column = report.FacetColumn(name='product_category')

label_column = report.LabelColumn(
    name='star_rating',
    data=df['star_rating'],
    positive_label_values=[5, 4]
)
group_variable = df['product_category']

report.bias_report(
    df,
    facet_column,
    label_column,
    stage_type=report.StageType.PRE_TRAINING,
    group_variable=group_variable
)
```

结果类似于：

```json
[{'value_or_threshold': 'Gift Card',
 'metrics': [{'name': 'CDDL',
   'description': 'Conditional Demographic Disparity in Labels (CDDL)',
   'value': -0.3754164610069102},
  {'name': 'CI',
   'description': 'Class Imbalance (CI)',
   'value': 0.4520671273445213},
  {'name': 'DPL',
   'description': 'Difference in Positive Proportions in Labels (DPL)',
   'value': -0.3679426717770344},
  {'name': 'JS',
   'description': 'Jensen-Shannon Divergence (JS)',
   'value': 0.11632161004661548},
  {'name': 'KL',
   'description': 'Kullback-Leibler Divergence (KL)',
   'value': 0.3061581684888518},
  {'name': 'KS',
   'description': 'Kolmogorov-Smirnov Distance (KS)',
   'value': 0.36794267177703444},
  {'name': 'LP', 'description': 'L-p Norm (LP)', 'value': 0.5203495166028743},
  {'name': 'TVD',
   'description': 'Total Variation Distance (TVD)',
   'value': 0.36794267177703444}]}]
```

## 通过平衡数据来缓解数据偏差

我们可以通过平衡星级评分类别和产品类别之间的评论数量来缓解数据集中的不平衡，如下所示。图 5-20 使用 Seaborn 可视化了三个示例产品类别的结果：

```python
df_grouped_by = df.groupby(
    ["product_category", "star_rating"]
)[["product_category", "star_rating"]]

df_balanced = df_grouped_by.apply(
    lambda x: x.sample(df_grouped_by.size().min())
    .reset_index(drop=True)
)

import seaborn as sns

sns.countplot(data=df_balanced,
              x="star_rating",
              hue="product_category")
```

图 5-20. 评论数量现在在星级评分类别和产品类别之间保持平衡。

我们可以使用 SageMaker Clarify 在平衡后的数据集上重新运行偏差分析。以下是分面值“Gift Card”的示例结果：

```json
[{'value_or_threshold': 'Gift Card',
  'metrics': [{'name': 'CDDL',
    'description': 'Conditional Demographic Disparity in Labels (CDDL)',
    'value': 0.0},
   {'name': 'CI',
    'description': 'Class Imbalance (CI)',
    'value': 0.3333333333333333},
   {'name': 'DPL',
    'description': 'Difference in Positive Proportions in Labels (DPL)',
    'value': 0.0},
   {'name': 'JS',
    'description': 'Jensen-Shannon Divergence (JS)',
    'value': 0.0},
   {'name': 'KL',
    'description': 'Kullback-Leibler Divergence (KL)',
    'value': 0.0},
   {'name': 'KS',
    'description': 'Kolmogorov-Smirnov Distance (KS)',
    'value': 0.0},
   {'name': 'LP', 'description': 'L-p Norm (LP)', 'value': 0.0},
   {'name': 'TVD',
    'description': 'Total Variation Distance (TVD)',
    'value': 0.0}]}]
```

我们可以看到，除一个指标外，所有偏差指标值都等于 0，这表明三个产品类别之间的分布相等。类别不平衡指标值为 0.33，由于我们总共有三个产品类别，因此这是均匀平衡的。其他两个产品类别 Digital_Software 和 Digital_Video_Games 的类别不平衡指标值也为 0.33，如下所示：

```json
[{'value_or_threshold': 'Digital_Software',
  'metrics': [
    ...
    {'name': 'CI',
     'description': 'Class Imbalance (CI)',
     'value': 0.3333333333333333},
    ...
    ]
  }
]

[{'value_or_threshold': 'Digital_Video_Games',
  'metrics': [
    ...
    {'name': 'CI',
     'description': 'Class Imbalance (CI)',
     'value': 0.3333333333333333},
    ...
    ]
  }
]
```

类别不平衡指标值为 0.33 代表数据集均匀平衡，因为我们正在分析三个产品类别。如果我们分析四个产品类别，所有四个产品类别的理想类别不平衡指标值将为 0.25。

## 使用 SageMaker Clarify 检测不同类型的漂移

数据分布的统计变化在统计学术语中通常称为“偏移”，在应用数据科学术语中称为“漂移”。漂移有多种类型，包括“协变量”、“标签偏移”和“概念偏移”。协变量偏移发生在模型输入（自变量）的数据分布中。标签偏移发生在模型输出（因变量）的数据分布中。当标签的实际定义根据特定特征（如地理位置或年龄组）而变化时，就会发生概念偏移。

> 在本书中，我们交替使用 *漂移* 和 *偏移* 这两个术语来表示统计分布的变化。有关分布漂移/偏移类型的更多信息，请参阅 [d2l.ai](https://d2l.ai)。

让我们通过分析美国不同地区对“软饮料”的不同称呼来分析概念偏移。美国东部地区称软饮料为“soda”，中北部地区称其为“pop”，南部地区称它们“可乐”。标签随地理位置的变化（概念漂移）如图5-21所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_188_0.png)

图5-21. 美国软饮料名称的概念漂移。来源：http://popvssoda.com。

概念漂移的另一个例子涉及我们早期的一位书评人，他用“beef”一词来描述第9章。虽然这个词最初被本书在美国和德国的作者解读为负面含义，但我们意识到“beef”一词在评论者所在的地理位置和年龄群体中意味着积极的东西。如果我们正在构建一个模型来对本书的评论进行分类，我们可能希望通过考虑评论者的位置和年龄来调整这种概念漂移——或者为不同的位置和年龄构建单独的模型。

为了检测协变量和标签漂移，我们在模型训练期间计算基线统计量。然后，我们可以使用前面讨论的各种统计分布距离度量（如KL、KS、LP、L-infinity范数等）来设置阈值。这些度量回答了关于偏差的各种问题。例如，散度度量KL回答“不同产品类别的星级评分分布有多不同？”而KS度量回答“哪个星级评分在每个产品类别中造成的差异最大？”

如果计算出的漂移大于给定的阈值，SageMaker可以向我们发出警报并自动触发重新训练操作。为了检测预测标签相对于特定特征的概念漂移，我们使用SageMaker Model Monitor捕获实时模型输入和输出，并将模型输入发送到离线人工标注工作流以创建真实标签。我们使用SageMaker Clarify将捕获的模型输出与人工提供的真实标签进行比较。如果模型输出的分布相对于真实标签的差异超过给定的阈值，SageMaker可以通知我们并自动触发模型重新训练。我们在第9章演示了如何使用SageMaker Model Monitor和Clarify来监控实时预测。

同样在第9章，我们演示了SageMaker Model Monitor如何采样实时模型输入和输出，计算模型特征重要性和模型可解释性统计量，并将这些统计量与从我们训练好的模型创建的基线进行比较。如果SageMaker Model Monitor检测到特征重要性和模型可解释性相对于基线发生偏移，它可以自动触发模型重新训练并通知相应的值班科学家或工程师。

## 使用AWS Glue DataBrew分析我们的数据

我们也可以使用Glue DataBrew来分析我们的数据。虽然DataBrew没有与SageMaker血统和工件跟踪原生集成，但它提供了一个流畅的交互式可视化界面，无需编写任何代码即可摄取和分析数据。我们可以连接来自数据湖、数据仓库和数据库的数据源。让我们将Amazon Customer Reviews Dataset（Parquet）加载到DataBrew中，并分析一些可视化效果：

```python
db.create_dataset(
    Name='amazon-reviews-parquet',
    Input={
        'S3InputDefinition': {
            'Bucket': 'amazon-reviews-pds',
            'Key': 'parquet/'
        }
    }
)
```

一旦在DataBrew中创建了数据集，我们就开始看到相关性和其他汇总统计量，如图5-22所示。具体来说，我们可以看到helpful_votes和total_votes之间存在强相关性，而star_rating与helpful_votes或total_votes都不相关。

除了相关性，DataBrew还突出显示缺失单元格、重复行和类别不平衡，如图5-23所示。

### 相关性

相关系数（r）定义了两个变量之间的关联程度。它的范围从-1.0到+1.0，其中0表示变量之间没有关系。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_190_0.png)

图5-22. Glue DataBrew显示数据集列之间的相关性。

### 值分布

唯一值 5 总计 20,000

![](img/9bd647f63ec799620e1a8053ccf3d1a_190_1.png)

图5-23. Glue DataBrew突出显示星级评分类别1-5之间的类别不平衡。

我们可以将Glue DataBrew用于许多数据分析和转换用例，但对于基于机器学习的工作负载，我们应该使用SageMaker Data Wrangler，以便在整个管道中更好地跟踪我们的数据和模型血统。

## 降低成本并提高性能

在本节中，我们想提供一些技巧和窍门，以在数据探索期间降低成本并提高性能。我们可以通过使用近似计数来优化跨大型数据集的昂贵SQL COUNT查询。利用Redshift AQUA，我们可以减少网络I/O并提高查询性能。如果我们觉得我们的QuickSight仪表板可以从性能提升中受益，我们应该考虑启用QuickSight SPICE。

### 为非敏感Athena查询结果使用共享S3存储桶

通过为团队选择共享的S3位置存储Athena查询结果，我们可以重用缓存的查询结果，提高查询性能，并节省数据传输成本。以下代码示例突出显示了s3_staging_dir，它可以在不同的团队成员之间共享，通过重用缓存结果来提高常用查询的性能：

```python
from pyathena import connect
import pandas as pd

# 设置Athena查询结果的S3存储桶
s3_staging_dir = 's3://{0}/athena/staging'.format(bucket)

conn = connect(region_name=region, s3_staging_dir=s3_staging_dir)

sql_statement="""
SELECT DISTINCT product_category from {0}.{1}
ORDER BY product_category
""".format(database_name, table_name)

pd.read_sql(sql_statement, conn)
```

### 使用HyperLogLog进行近似计数

计数在分析中至关重要。我们总是需要统计用户（每日活跃用户）、订单、退货、支持电话等。在不断增长的数据集中保持超快计数能力可能是相对于竞争对手的关键优势。

Amazon Redshift和Athena都支持HyperLogLog（HLL），这是一种“基数估计”或COUNT DISTINCT算法，旨在以少量时间（秒）提供高度准确的计数（<2%误差），并且只需要极小的存储空间（1.2 KB）即可存储超过1.5亿个独立计数。HLL是一种概率数据结构，常见于计数用例中，例如点赞数、页面访问量、点击量等。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_192_0.png)

HLL的其他形式包括HyperLogLog++、Streaming HyperLogLog和HLL-TailCut+等。Count-Min Sketch和Bloom Filters是分别用于近似计数和集合成员关系的类似算法。局部敏感哈希（LSH）是另一种流行的算法，用于在大型数据集上以较小的存储空间计算“模糊”相似度度量。

其工作原理是，当向数据库插入新数据时，Amazon Redshift和Athena会更新一个微小的HLL数据结构（可以想象成一个微小的哈希表）。当下次用户发起计数查询时，Amazon Redshift和Athena只需在HLL数据结构中查找该值并快速返回——无需实际扫描集群中的所有磁盘来执行计数。

让我们比较一下Amazon Redshift中SELECT APPROXIMATE COUNT()和SELECT COUNT()的执行时间。首先是SELECT APPROXIMATE COUNT()：

```python
%%time
df = pd.read_sql_query("""
SELECT APPROXIMATE COUNT(DISTINCT customer_id)
FROM {}.{}
GROUP BY product_category
""".format(redshift_schema, redshift_table_2015), engine)
```

对于这个查询，我们应该看到类似这样的输出：

```
CPU times: user 3.66 ms, sys: 3.88 ms, total: 7.55 ms
Wall time: 18.3 s
```

接下来是SELECT COUNT()：

```python
%%time
df = pd.read_sql_query("""
SELECT COUNT(DISTINCT customer_id)
FROM {}.{}
GROUP BY product_category
""".format(redshift_schema, redshift_table_2015), engine)
```

对于这个查询，我们应该看到类似这样的输出：

```
CPU times: user 2.24 ms, sys: 973 µs, total: 3.21 ms
Wall time: 47.9 s
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_192_1.png)

请注意，我们先运行APPROXIMATE COUNT以排除查询缓存带来的性能提升。COUNT要慢得多。如果我们重新运行，由于查询缓存，两个查询都会非常快。

我们看到，在这种情况下，近似计数去重（APPROXIMATE COUNT DISTINCT）比常规计数去重（COUNT DISTINCT）快160%。结果差异约为1.2%——满足了HLL保证的<2%误差范围。

请记住，HLL是一种近似方法，可能不适用于需要精确数字的用例（例如，财务报告）。

## 使用AQUA for Amazon Redshift动态扩展数据仓库

现有的数据仓库在查询执行期间将数据从存储节点移动到计算节点。这需要节点之间的高网络I/O——并降低了整体查询性能。AQUA（高级查询加速器）是构建在我们的Amazon Redshift数据仓库之上的硬件加速分布式缓存。AQUA使用定制的AWS设计芯片直接在缓存中执行计算。这减少了将数据从存储节点移动到计算节点的需求——从而减少了网络I/O并提高了查询性能。这些AWS设计芯片在可编程门阵列中实现，有助于加速数据加密和压缩，以确保我们数据的最大安全性。AQUA还能动态扩展更多容量。

## 使用QuickSight SPICE提升仪表板性能

QuickSight内置了“超快、并行、内存计算引擎”，即SPICE。SPICE结合了列式存储、内存存储和机器代码生成，以在大型数据集上运行低延迟查询。当底层数据源（包括Amazon S3和Redshift）中的数据发生变化时，QuickSight会更新其缓存。

## 总结

在本章中，我们使用AWS分析堆栈中的工具（包括Athena和Amazon Redshift）回答了关于数据的各种问题。我们使用QuickSight创建了一个商业智能仪表板，并使用开源的AWS Deequ和Apache Spark部署了一个SageMaker处理作业，以持续监控数据质量并在新数据到达时检测异常。这种持续的数据质量监控为我们的数据管道建立了信心，并允许下游团队（包括数据科学家和AI/ML工程师）为我们的应用程序开发高度准确和相关的模型。我们还使用了Glue DataBrew和SageMaker Data Wrangler来分析我们的数据，以查找相关性、异常、不平衡和偏差。

在第6章中，我们将从数据集中选择和准备特征，分别用于第7章和第8章的模型训练和优化阶段。

# 第6章
为模型训练准备数据集

在上一章中，我们使用SageMaker Studio和各种基于Python的可视化库探索了我们的数据集。我们使用Amazon Customer Reviews数据集对我们的产品目录获得了一些关键的业务洞察。此外，我们使用SageMaker处理作业、Apache Spark和AWS Deequ开源库分析了数据集的摘要统计信息并进行了质量检查。

在本章中，我们将讨论如何将人类可读的文本转换为机器可读的向量，这个过程称为“特征工程”。具体来说，我们将把Amazon Customer Reviews数据集中的原始review_body列转换为BERT向量。我们将在第7章和第8章中分别使用这些BERT向量来训练和优化评论分类模型。我们还将在第7章深入探讨自然语言处理和BERT的起源。

我们将使用评论分类模型来预测来自社交渠道、合作伙伴网站等的产品评论的star_rating。通过预测野外评论的star_rating，产品管理和客户服务团队可以利用这些预测在质量问题公开升级时及时应对——而不是等待直接的电子邮件或电话。这将检测质量问题的平均时间从几天/几个月缩短到几分钟/小时。

## 执行特征选择和工程

人工智能和机器学习算法是数值优化方法，它们操作的是数字和向量，而不是原始文本和图像。这些向量通常被称为“嵌入”，被投影到一个高维向量空间中。算法在这个高维向量空间中执行优化。

独热编码是表格数据集中分类数据的一种嵌入形式。通过独热编码，我们用一个唯一的0和1向量表示每个分类值。维度的数量——每个向量的大小——等于唯一分类值的数量。

特征工程是人工智能和机器学习最重要的方面之一，通常比典型机器学习管道中的任何其他阶段都需要更多时间。特征工程有助于降低数据维度，防止某些特征在统计上主导算法，加快模型训练时间，减少数值不稳定性，并提高整体模型预测准确性。

通过多次特征工程迭代和可视化，我们将开始真正理解我们的数据集，包括异常值、相关性和主成分。在模型的背景下分析特征，我们还将直观地了解哪些特征比其他特征更重要。一些特征会提高模型性能，而其他特征则没有改进或降低了模型性能。

粗心的特征工程可能导致灾难性的结果。最糟糕的是，糟糕的特征工程可能导致传播种族、性别和年龄偏见的社会破坏性模型。最好的情况是，糟糕的特征工程产生次优模型，这些模型会做出糟糕的电影推荐、高估收入预测或造成库存过剩。

虽然领域专家当然可以帮助评估应包含哪些特征以及如何设计这些特征，但我们的数据集中隐藏着一些人类无法立即识别的“潜在”特征。Netflix的推荐系统以发现超越通常剧情片、恐怖片和浪漫喜剧片的新电影类型而闻名。例如，他们发现了非常具体的类型，如“血腥加拿大复仇电影”、“适合11-12岁的感人马匹电影”、“基于经典文学的浪漫犯罪电影”和“低俗疯狂科学家喜剧”。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_195_0.png)

许多这些“秘密”类型是通过Netflix的观看历史服务（也称为“VHS”）发现的——这是对1980年代和1990年代流行的录像带格式的致敬。

从高层次来看，特征工程分为三种逻辑类型：选择、创建和转换。并非所有类型都适用于我们的用例，但都应该考虑和探索。

特征选择识别最能代表我们数据集的数据属性。此外，特征选择使用统计方法过滤掉不相关和冗余的属性。例如，如果两个数据点高度相关，比如`total_votes`和`helpful_votes`，那么可能只需要其中一个来训练我们的模型。只选择其中一个属性有助于降低特征维度并更快地训练模型，同时保持模型准确性。

特征创建将现有数据点组合成新特征，以帮助提高模型的预测能力。例如，将`review_headline`和`review_body`组合成一个特征，可能比单独使用它们产生更准确的预测。

特征转换将数据从一种表示形式转换为另一种表示形式，以促进机器学习。将连续值（如时间戳）转换为分类“箱”（如每小时、每天或每月）有助于降低维度。虽然在分箱转换过程中我们丢失了一些信息和粒度，但我们的模型实际上可能从更广泛的概括中受益。两种常见的统计特征转换是归一化和标准化。归一化将特定数据点的所有值缩放到0和1之间，而标准化将值转换为均值为0、标准差为1。标准化通常更受青睐，因为它比归一化更好地处理异常值，并允许我们比较不同单位和尺度的特征。这些技术有助于减少大数据点（例如，以千为单位表示的评论数量）与小数据点（例如，以十为单位表示的`helpful_votes`）的影响。如果没有这些技术，考虑到数值的数量级差异，模型可能会偏向于评论数量而不是`helpful_votes`。

让我们从特征选择到特征转换，逐步了解一个典型的特征工程管道，如图6-1所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_196_0.png)

*图6-1. 典型特征工程管道中的步骤。*

## 基于特征重要性选择训练特征

我们可以使用SageMaker Data Wrangler的“快速模型”分析来评估我们的数据中哪些列在预测给定标签（在我们的案例中是`star_rating`）时最有用。我们只需选择要让Data Wrangler分析的数据以及我们要预测的`star_rating`标签。Data Wrangler会自动预处理数据，训练一个“快速模型”，评估模型，并为每个特征计算特征重要性分数。图6-2显示了使用Data Wrangler的快速模型分析功能对我们的Amazon Customer Reviews数据集得出的特征重要性结果。

## 平衡数据集以提升模型准确率

在上一章中，我们展示了数据集中所有评论的`star_rating`分布情况，我们看到大约62%的评论的`star_rating`为5，如图6-3所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_198_0.png)

如果我们天真地在这个不平衡的数据集上进行训练，我们的分类器可能只会简单地学会预测`star_rating`为5，因为62%的准确率要好于在5个类别（1、2、3、4或5）上随机猜测的20%准确率。换句话说，一个不平衡的训练数据集可能会产生一个准确率虚高的模型，而实际上它只是学会了每次都预测5。这样的模型在生产环境中表现不会好。

> 一些算法，如XGBoost，支持一个缩放因子来抵消类别不平衡的问题。然而，通常来说，在特征工程阶段处理类别不平衡是一个好主意，以避免后续误用这些特征。

平衡数据集并防止对特定类别产生偏差有两种常见方法：对多数类（`star_rating` 5）进行欠采样，以及对少数类（`star_rating` 2和3）进行过采样。在选择采样策略时，我们应该仔细考虑采样如何影响特征数据分布的整体均值和标准差。我们在图6-4中看到了欠采样的例子，在图6-5中看到了过采样的例子。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_199_0.png)

![](img/9bd647f63ec7996208e1a8053ccf3d1a_200_0.png)

图6-5. 将少数类过采样至与多数类数量相当。

其思想是沿着特定的标签或通常所说的“类别”均匀分布数据。在我们的例子中，类别就是我们的分类字段`star_rating`。因此，我们希望训练数据集包含每个`star_rating`（1、2、3、4和5）数量一致的评论。以下是使用`star_rating`对原始数据集进行欠采样的代码：

```python
df_grouped_by = df.groupby(["star_rating"])

df_balanced = df_grouped_by.apply(
    lambda x: x.sample(df_grouped_by.size().min())
    .reset_index(drop=True)
)
```

我们现在有了一个平衡的数据集，如图6-6所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_200_1.png)

图6-6. 针对`star_rating`类别的平衡数据集。

欠采样的一个缺点是训练数据集的大小被采样到最小类别的大小。这可能会通过减少欠采样类别的信号来降低训练模型的预测能力和鲁棒性。在这个例子中，我们将评论数量减少了65%，从大约100,000条减少到35,000条。

过采样将人为地为代表性不足的类别创建新数据。在我们的例子中，`star_rating` 2和3是代表性不足的。一种常见的技术称为*合成少数类过采样技术*，它使用统计方法从现有数据中合成生成新数据。当我们有更大的数据集时，它们往往效果更好，因此在对少数类样本数量较少的小数据集使用过采样时要小心。

## 将数据集划分为训练集、验证集和测试集

模型开发通常遵循三个阶段：模型*训练*、模型*验证*和模型*测试*（图6-7）。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_201_0.png)

为了与这三个阶段保持一致，我们将平衡后的数据划分为独立的训练集、验证集和测试集。训练集用于模型训练。验证集用于验证称为“超参数”的模型训练配置。测试集用于测试所选的超参数。对于我们的模型，我们选择了90%训练、5%验证和5%测试，因为如图6-8所示的这种划分对我们的数据集和模型效果很好。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_202_0.png)

图6-8. 模型开发生命周期典型阶段的数据集划分。

让我们使用scikit-learn的`train_test_split`函数来划分数据，并将`stratify`参数设置为`star_rating`字段，以保持我们之前的平衡工作。如果我们不指定`stratify`参数，划分函数可以自由选择给定数据集中的任何数据，导致划分变得不平衡：

```python
from sklearn.model_selection import train_test_split

# Split all data into 90% train and 10% holdout
df_train, df_holdout = train_test_split(
    df_balanced,
    test_size=0.10,
    stratify=df_balanced['star_rating'])

# Split holdout data into 50% validation and 50% test
df_validation, df_test = train_test_split(
    df_holdout,
    test_size=0.50,
    stratify=df_holdout['star_rating'])
```

在这种情况下，我们没有使用k折交叉验证——这是一种经典的机器学习技术，它在不同的划分（包括训练、验证和测试）中重用每一行数据。K折交叉验证传统上应用于较小的数据集，而在我们的例子中，我们有大量数据，因此可以避免k折交叉验证的缺点：训练、验证和测试阶段之间的数据“泄露”。数据泄露可能导致我们训练的模型准确率虚高。这些模型在实验室之外的真实数据上表现不佳。总之，训练、验证和测试这三个阶段中的每一个都应该使用独立且互不相关的数据集，否则可能会发生泄露。

相关地，时间序列数据通常容易在划分之间发生泄露。公司通常希望在将模型投入生产之前，使用“回溯”历史信息来验证新模型。在处理时间序列数据时，确保模型不会意外地窥探未来。否则，这些模型可能看起来比实际更准确。

> 窥探未来几乎让电影*回到未来*中的角色们遭遇灾难。同样，窥探未来也可能给我们的建模工作带来麻烦。

此外，我们可能希望将同一客户的所有数据保留在同一个划分中。否则，单个客户的数据会分散在多个划分中，这可能会导致问题。在这种情况下，我们会在创建划分之前按`customer_id`对数据进行分组。我们的模型不需要我们按`customer_id`对数据进行分组，因此我们将跳过这一步。

当使用SageMaker大规模处理大型数据集时，我们可以将数据分布在集群中的多个实例上。这称为*分片*，我们将在后面使用scikit-learn、Apache Spark和TensorFlow在SageMaker集群中使用多个实例转换数据时演示这一点。

## 将原始文本转换为BERT嵌入

我们将使用TensorFlow和一个名为BERT的最先进的自然语言处理和自然语言理解神经网络架构。我们稍后将深入探讨*BERT*。从高层次来看——与前几代NLP模型（如Word2Vec）不同——BERT捕捉了句子中每个单词的双向（从左到右和从右到左）上下文。这使得BERT能够学习同一个单词在不同句子中的不同含义。例如，单词*bank*在这两个句子中的含义不同：“小偷从*银行*金库偷了钱”和“后来，他在河*岸*上钓鱼时被捕”。

对于每个`review_body`，我们使用BERT在一个先前学习的、包含30,000个单词或“标记”的高维向量空间中创建一个特征向量。BERT通过在包括维基百科和谷歌图书在内的数百万份文档上进行训练，学习了这些标记。

图6-9展示了BERT如何将原始输入文本转换为最终的BERT嵌入，然后将其传递给实际的模型架构。

BERT首先对原始输入文本应用WordPiece分词。WordPiece是一种在自然语言处理任务中将单词分割到子词级别的技术，其词表维度约为30,000个标记。请注意，BERT还会在输入序列的开头添加特殊标记，例如`[CLS]`用于标记分类任务。

接下来，BERT通过查找任何输入标记的768维向量表示来创建标记嵌入。`input_id`是指向相关标记嵌入向量的实际ID。`input_mask`指定BERT应该关注哪些标记（0或1）。如果我们向BERT传递多个句子，段嵌入会将每个标记映射到相应的输入句子（0指第一句，1指第二句）。然后，位置嵌入跟踪输入序列中每个标记的位置（0、1、2等）。我们将了解到，BERT的一个非常重要的超参数是`max_seq_length`，它定义了我们可以为每个样本传递给BERT的最大输入标记数。由于此参数的最大值为512，因此位置嵌入是一个维度为(512, 768)的查找表。

最后一步，BERT创建标记嵌入、段嵌入和位置嵌入的逐元素求和。得到的维度为(n, 768)的嵌入（其中n代表输入标记的数量）将作为BERT的输入嵌入传递。

让我们使用一个名为DistilBERT的BERT变体。DistilBERT是BERT的一个轻量级版本，速度快60%，体积小40%，同时保留了BERT 97%的语言理解能力。我们使用流行的Hugging Face Python库`Transformers`来执行转换。要安装此库，只需输入`pip install transformers`：

```python
from transformers import DistilBertTokenizer

tokenizer = DistilBertTokenizer.from_pretrained('distilbert-base-uncased')

tokens = tokenizer.tokenize("""I needed an antivirus application and know the quality of Norton products. This was a no brainer for me and I am glad it was so simple to get.""")
```

分词器执行小写转换，并将文本解析为包含在预训练DistilBERT词表中的一组单词。`Transformers`库使用另一个名为WordPieces的流行库将文本解析为单词标记：

```python
print(tokens)

['i', 'needed', 'an', 'anti', '##virus', 'application', 'and', 'know', 'the', 'quality', 'of', 'norton', 'products', '.', 'this', 'was', 'a', 'no', 'brain', '##er', 'for', 'me', 'and', 'i', 'am', 'glad', 'it', 'was', 'so', 'simple', 'to', 'get', '.']
```

大多数BERT变体，包括DistilBERT，都有一个“最大序列长度”的概念，它定义了用于表示每个文本输入的最大标记数。在我们的例子中，任何最终产生`max_seq_length`个标记（分词后）的评论将被截断到64。最终标记数少于64的评论将被填充到长度64。根据经验，我们选择64作为最大序列长度，因为正如我们在第5章所看到的，我们80%的评论少于64个单词，虽然不完全精确，但单词数量是标记数量的一个良好指标。以下是第5章中展示的每条评论单词数量的分布：

```
10%         2.000000
20%         7.000000
30%         19.000000
40%         22.000000
50%         26.000000
60%         32.000000
70%         43.000000
80%         63.000000 <===
90%         110.000000
100%        5347.000000
```

在特征工程和模型训练期间，我们必须使用相同的最大序列长度。因此，如果我们想尝试不同的值，我们需要用更新的值重新生成BERT嵌入。如果我们不确定选择哪个值，我们可能想使用128、256和512作为最大序列长度生成多个版本的嵌入。这些值似乎对大多数BERT任务都有效。更大的值可能会由于更高的维度而增加模型训练时间。

然而，我们还有一些处理要做，因为我们的DistilBERT模型使用从前面基于文本的标记派生出的长度为64的数字数组：

- **input_ids**：来自BERT词表的标记的数字ID
- **input_mask**：指定BERT应该关注哪些标记（0或1）
- **segment_ids**：在我们的例子中始终为0，因为我们正在执行单序列自然语言处理任务（如果我们正在执行双序列自然语言处理任务，如下一句预测，则为1）

幸运的是，`Transformers`分词器为我们创建了三个数组中的两个——甚至根据最大序列长度根据需要填充和截断数组！

```python
MAX_SEQ_LENGTH = 64

encode_plus_tokens = tokenizer.encode_plus(
    text_input.text,
    pad_to_max_length=True,
    max_length=MAX_SEQ_LENGTH)

# 将标记转换为来自预训练BERT词表的ID

input_ids = encode_plus_tokens['input_ids']
print(input_ids)
```

输出：

```
[101, 1045, 2734, 2019, 3424, 23350, 4646, 1998, 2113, 1996, 3737, 1997, 10770,
3688, 1012, 2023, 2001, 1037, 2053, 4167, 2121, 2005, 2033, 1998, 1045, 2572,
5580, 2009, 2001, 2061, 3722, 2000, 2131, 1012, 102, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0

第三个数组 `segment_ids` 很容易自行生成，因为在我们的案例中，由于我们执行的是单序列分类的NLP任务，它包含的全是0。对于双序列NLP任务，例如问答，`sequence_id` 要么是0（问题），要么是1（答案）：

```python
segment_ids = [0] * MAX_SEQ_LENGTH
print(segment_ids)
```

输出：

```
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,

tf.train.Feature(int64_list=tf.train.Int64List(
    value=input_mask))
tfrecord_features['segment_ids'] =
    tf.train.Feature(int64_list=tf.train.Int64List(
        value=segment_ids))

# 目标标签（星级评分）
tfrecord_features['label_ids'] =
    tf.train.Feature(int64_list=tf.train.Int64List(
        value=[label_id]))

tfrecord = tf.train.Example(
    features=tf.train.Features(feature=tfrecord_features))

tfrecord_writer.write(tfrecord.SerializeToString())

tfrecord_writer.close()
```

`tf.train.Example.SerializeToString()` 会生成一个序列化的、二进制的、人类不可读的字符串，如下所示：

```
[b'\n\xfe\x03\n\x96\x01\n\x0bsegment_ids\x12\x86\x01\x1a\x83\x01\n\x80\x01\n\xb6\x01\n\x0binput_ids\x12\xa8\x01\x1a\xa5\x01\n\xa2\x01e\x95\x08\x8d\x10\x8a\x1d\xd0\x0f\xd3\x10\xf4\x07f\n\x95\x01\n\ninput_mask\x12\x01\x01\x01\x01\x01\x01\x01\x01\n\x0blabel_ids\x12\x05\x1a\x03\n\x01\x04']
```

## 使用 SageMaker 处理作业扩展特征工程

到目前为止，我们一直在 SageMaker Notebook 中处理数据集的一个样本。现在，让我们将自定义 Python 代码移至 SageMaker 处理作业，并将特征工程扩展到数据集中的全部 1.5 亿条评论。SageMaker 处理作业将把我们的自定义脚本（即“脚本模式”）或 Docker 镜像（即“自带容器”）并行化到集群中的多个 SageMaker 实例上，如图 6-10 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_208_0.png)

在后面的章节中，我们将使用端到端流水线自动化此步骤。现在，让我们专注于使用处理作业将特征工程步骤扩展到 SageMaker 集群。

## 使用 scikit-learn 和 TensorFlow 进行转换

让我们使用 TensorFlow、scikit-learn、BERT 和 SageMaker 处理作业，在集群上平衡、拆分和转换整个数据集，如图 6-11 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_209_0.png)

首先，我们使用 scikit-learn 版本、实例类型和集群实例数量来配置 scikit-learn 处理作业。由于转换是无状态的，我们使用的实例越多，处理速度就越快。请注意，我们仅使用 scikit-learn 来平衡和拆分数据。繁重的工作由 TensorFlow 和 Transformers 完成：

```
from sagemaker.sklearn.processing import SKLearnProcessor
from sagemaker.processing import ProcessingInput, ProcessingOutput

processor = SKLearnProcessor(framework_version='<SCIKIT_LEARN_VERSION>',
                            role=role,
                            instance_type='ml.c5.4xlarge',
                            instance_count=2)
```

我们可以在 SageMaker 处理作业中指定 `instance_type='local'`，以便在笔记本内部或本地笔记本电脑上运行脚本。这使我们可以在启动完整的 SageMaker 处理作业之前，在笔记本中“本地”运行处理作业，处理一小部分数据。

接下来，我们通过指定转换后特征的位置，并将数据分片到处理作业集群的两个实例中，以减少转换数据所需的时间，从而启动 SageMaker 处理作业。我们指定输入数据集的 S3 位置和各种参数，例如训练、验证和测试集的拆分百分比。我们还提供了为 BERT 选择的 `max_seq_length`：

```
processor.run(code='preprocess-scikit-text-to-bert.py',
    inputs=[
        ProcessingInput(input_name='raw-input-data',
                        source=raw_input_data_s3_uri,
                        destination='/opt/ml/processing/input/data/',
                        s3_data_distribution_type='ShardedByS3Key')
    ],
    outputs=[
        ProcessingOutput(output_name='bert-train',
                         s3_upload_mode='EndOfJob',
                         source='/opt/ml/processing/output/bert/train'),
        ProcessingOutput(output_name='bert-validation',
                         s3_upload_mode='EndOfJob',
                         source='/opt/ml/processing/output/bert/validation'),
        ProcessingOutput(output_name='bert-test',
                         s3_upload_mode='EndOfJob',
                         source='/opt/ml/processing/output/bert/test'),
    ],
    arguments=['--train-split-percentage',
               str(train_split_percentage),
               '--validation-split-percentage',
               str(validation_split_percentage),
               '--test-split-percentage',
               str(test_split_percentage),
               '--max-seq-length', str(max_seq_length)],
    logs=True,
    wait=False)
```

作业完成后，我们按如下方式检索 S3 输出位置：

```
output_config = processing_job_description['ProcessingOutputConfig']

for output in output_config['Outputs']:
    if output['OutputName'] == 'bert-train':
        processed_train_data_s3_uri = output['S3Output']['S3Uri']
    if output['OutputName'] == 'bert-validation':
        processed_validation_data_s3_uri = output['S3Output']['S3Uri']
    if output['OutputName'] == 'bert-test':
        processed_test_data_s3_uri = output['S3Output']['S3Uri']
```

## 使用 Apache Spark 和 TensorFlow 进行转换

Apache Spark 是一个强大的数据处理和特征转换引擎，由 SageMaker 处理作业支持。虽然 Apache Spark 本身不支持 BERT，但我们可以在 PySpark 应用程序中使用基于 Python 的 BERT Transformers 库，将 BERT 转换扩展到分布式 Spark 集群。在这种情况下，我们仅将 Spark 用作分布式处理引擎，将 Transformers 用作集群中安装的另一个 Python 库，如图 6-12 和 6-13 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_211_0.png)

Apache Spark ML 库包含一个高度并行、分布式的词频-逆文档频率（TF-IDF）实现，用于基于文本的特征工程。TF-IDF 可追溯到 1980 年代，它需要一个有状态的预训练步骤来计算词频并在给定数据集上构建“词汇表”。这限制了 TF-IDF 在给定数据集之外学习更广泛语言模型的能力。

另一方面，BERT 已在数百万文档上进行了预训练，并且在我们的自然语言数据集上通常比 TF-IDF 表现更好，因此我们将使用 BERT 来完成此处介绍的特征工程任务。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_212_0.png)

如果我们更喜欢使用 Apache Spark，因为我们已经有一个基于 Spark 的特征工程流水线，我们可以启动一个云原生、无服务器、按使用付费的 Apache Spark 集群，使用 SageMaker 处理作业从原始 `review_body` 数据创建 BERT 向量。

我们只需要提供 PySpark 脚本，指定实例类型，并决定集群实例数量——SageMaker 将在集群上运行我们的 Spark 作业。由于 Spark 在更多 RAM 下性能更好，我们使用高 RAM 的 r5 实例类型：

```
from sagemaker.spark.processing import PySparkProcessor

processor = PySparkProcessor(base_job_name='spark-amazon-reviews-processor',
                            role=role,
                            framework_version='<SPARK_VERSION>',
                            instance_count=2,
                            instance_type='ml.r5.xlarge',
                            max_runtime_in_seconds=7200)
```

让我们运行处理作业。由于 Apache Spark 可以高效地直接读写 S3，我们不需要向 `run()` 函数指定通常的 `ProcessingInput` 和 `ProcessingOutput` 参数。相反，我们使用 `arguments` 参数传入四个 S3 位置：一个用于原始 TSV 文件，另外三个用于为训练、验证和测试拆分生成的 BERT 向量。我们还传递了拆分百分比和 BERT 的 `max_seq_length`：

```
train_data_bert_output = 's3://{}/{}/output/bert-train'.format(bucket,
                                                              output_prefix)
validation_data_bert_output = 's3://{}/{}/output/bert-validation'.format(bucket,
                                                                        output_prefix)
test_data_bert_output = 's3://{}/{}/output/bert-test'.format(bucket,
                                                            output_prefix)
processor.run(submit_app='preprocess-spark-text-to-bert.py',
              arguments=['s3_input_data',
```

```python
s3_input_data,
's3_output_train_data',
train_data_bert_output,
's3_output_validation_data',
validation_data_bert_output,
's3_output_test_data',
test_data_bert_output,
'train_split_percentage',
str(train_split_percentage),
'validation_split_percentage',
str(validation_split_percentage),
'test_split_percentage',
str(test_split_percentage),
'max_seq_length',
str(max_seq_length)
],
outputs=[
ProcessingOutput(s3_upload_mode='EndOfJob',
output_name='bert-train',
source='/opt/ml/processing/output/bert/train'),
ProcessingOutput(s3_upload_mode='EndOfJob',
output_name='bert-validation',
source='/opt/ml/processing/output/bert/validation'),
ProcessingOutput(s3_upload_mode='EndOfJob',
output_name='bert-test',
source='/opt/ml/processing/output/bert/test'),
],
logs=True,
wait=False
)
```

上述代码在笔记本中运行，并在运行 Apache Spark 的 SageMaker 处理作业集群上启动 *preprocess-spark-text-to-bert.py* 脚本。以下代码是该 PySpark 脚本的一个片段：

```python
def transform(spark, s3_input_data, s3_output_train_data,
s3_output_validation_data, s3_output_test_data):

schema = StructType([
StructField('marketplace', StringType(), True),
StructField('customer_id', StringType(), True),
StructField('review_id', StringType(), True),
StructField('product_id', StringType(), True),
StructField('product_parent', StringType(), True),
StructField('product_title', StringType(), True),
StructField('product_category', StringType(), True),
StructField('star_rating', IntegerType(), True),
StructField('helpful_votes', IntegerType(), True),
StructField('total_votes', IntegerType(), True),
StructField('vine', StringType(), True),
StructField('verified_purchase', StringType(), True),
StructField('review_headline', StringType(), True),
StructField('review_body', StringType(), True),
StructField('review_date', StringType(), True)
])

df_csv = spark.read.csv(path=s3_input_data,
                        sep='\t',
                        schema=schema,
                        header=True,
                        quote=None)
```

以下是用于将原始文本转换为 BERT 嵌入的 Spark 用户定义函数 (UDF)，它使用了 Transformers Python 库：

```python
MAX_SEQ_LENGTH = 64
DATA_COLUMN = 'review_body'
LABEL_COLUMN = 'star_rating'
LABEL_VALUES = [1, 2, 3, 4, 5]

label_map = {}
for (i, label) in enumerate(LABEL_VALUES):
    label_map[label] = i

def convert_input(label, text):
    encode_plus_tokens = tokenizer.encode_plus(
        text,
        pad_to_max_length=True,
        max_length=MAX_SEQ_LENGTH)

    # 将基于文本的标记转换为来自预训练 BERT 词汇表的 ID
    input_ids = encode_plus_tokens['input_ids']
    # 指定 BERT 应该关注哪些标记（0 或 1）
    input_mask = encode_plus_tokens['attention_mask']
    # 对于单序列任务，段 ID 始终为 0
    # （对于双序列任务则为 1）
    segment_ids = [0] * MAX_SEQ_LENGTH

    # 我们训练数据的标签（star_rating 1 到 5）
    label_id = label_map[label]

    return {'input_ids': input_ids, 'input_mask': input_mask,
            'segment_ids': segment_ids, 'label_ids': [label_id]}
```

以下是调用集群中每个工作节点上的 UDF 的 Spark 代码。请注意，我们正准备写入 TFRecord，因此我们正在设置一个与所需 TFRecord 格式匹配的 PySpark 模式：

```python
tfrecord_schema = StructType([
    StructField("input_ids", ArrayType(IntegerType(), False)),
    StructField("input_mask", ArrayType(IntegerType(), False)),
    StructField("segment_ids", ArrayType(IntegerType(), False)),
    StructField("label_ids", ArrayType(IntegerType(), False))
])

bert_transformer = udf(lambda text, label: convert_input(text, label),
                            tfrecord_schema)
```

接下来，我们将数据拆分为训练集、验证集和测试集，并将拆分后的数据以 TFRecord 格式保存到 S3 中：

```python
train_df, validation_df, test_df = features_df.randomSplit(
    [
        train_split_percentage,
        validation_split_percentage,
        test_split_percentage
    ]
)

train_df.write.format('tfrecord').option('recordType', 'Example')\
    .save(path=s3_output_train_data)

validation_df.write.format('tfrecord').option('recordType', 'Example')\
    .save(path=s3_output_validation_data)

test_df.write.format('tfrecord').option('recordType', 'Example')\
    .save(path=s3_output_test_data)
```

> 我们使用的是一个开源库中的 format('tfrecord')，该库实现了用于 TFRecord 的 Apache Spark DataFrameReader 和 DataFrameWriter 接口。有关此库的引用在本书的 GitHub 仓库中。

## 通过 SageMaker 特征存储共享特征

特征工程需要直觉、耐心、尝试和错误。随着越来越多的团队利用人工智能和机器学习来解决业务用例，对一个集中式、可发现且可重用的特征库的需求应运而生。这种类型的库被称为 *特征存储*。

特征存储是机器学习特征的数据湖。由于特征有时需要大量的计算处理，正如我们之前使用 SageMaker 处理作业演示的 BERT 特征一样，我们希望能够存储并在整个组织中重用这些特征。

针对使用 SageMaker 的机器学习工作流的特征存储，与针对使用 Amazon Redshift 的商业智能报告和仪表板的数据仓库，可能需要不同的转换。例如，我们将 BERT 嵌入存储在特征存储中，而将清理和丰富的数据存储在数据仓库中，如图 6-14 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_216_0.png)

图 6-14. 特征存储、数据湖和数据仓库之间的关系。

我们不必自己构建特征存储，而是可以利用 Amazon SageMaker 提供的托管特征存储。SageMaker 特征存储可以存储离线特征和在线特征。离线特征存储在针对高吞吐量和批量检索工作负载（如模型训练）优化的存储库中。在线特征存储在针对低延迟和实时请求（如模型推理）优化的存储库中。

由于我们花了相当多的时间来生成 BERT 特征，我们希望与组织中的其他团队共享这些特征。也许这些其他团队可以发现我们从未探索过的、我们特征的新颖且改进的组合。我们希望使用我们的特征存储来帮助我们安全地“穿越时间”并避免数据泄露。

特征存储可以将频繁访问的特征缓存到内存中，以减少模型训练时间。它们还可以提供治理和访问控制来规范和审计我们的特征。最后，特征存储可以通过确保批量训练和实时预测使用相同的特征，来提供模型训练和推理之间的一致性。

## 将特征摄取到 SageMaker 特征存储

假设我们有以下数据帧 `df_records`，其中包含使用 DistilBERT 处理过的 BERT 特征，最大序列长度为 64：

| input_ids | input_mask | segment_ids | label_id | review_id | date | label | split_type |
|---|---|---|---|---|---|---|---|
| [101, 1045, 2734, 2019, 1000, 3424, 23350, 100... | [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1] | [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0] | 4 | ABCD12345 | 2021-01-30T20:55:33Z | 5 | train |
| [101, 1996, 3291, 2007, 10777, 23663, 2003, 20.. | [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ... | [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, ... | 2 | EFGH12345 | 2021-01-30T20:55:33Z | 3 | train |
| [101, 6659, 1010, 3904, 1997, 2026, 9537, 2499... | [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ... | [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, ... | 0 | IJKL2345 | 2021-01-30T20:55:33Z | 1 | train |

我们现在将把 BERT 特征 `df_records` 摄取到我们的特征存储中，特征组名称为 `reviews_distilbert_64_max_seq_length`：

```python
from sagemaker.feature_store.feature_group import FeatureGroup

reviews_feature_group_name = "reviews_distilbert_max_seq_length_64"

reviews_feature_group = FeatureGroup(name=reviews_feature_group_name,
                                      sagemaker_session=sagemaker_session)
```

我们需要指定唯一的记录标识符列，在我们的例子中是 `review_id`。此外，我们需要指定一个事件时间，该时间对应于记录在特征存储中创建或更新的时间。在我们的例子中，我们将在摄取时生成一个时间戳。所有记录都必须具有唯一的 ID 和事件时间：

```python
record_identifier_feature_name = "review_id"
event_time_feature_name = "date"

reviews_feature_group.load_feature_definitions(data_frame=df_records)
```

SageMaker 特征存储 Python SDK 将根据输入数据自动检测数据模式。以下是检测到的模式：

```python
FeatureGroup(
    feature_definitions=[
        FeatureDefinition(feature_name='input_ids',
                          feature_type=<FeatureTypeEnum.STRING: 'String'>),
        FeatureDefinition(feature_name='input_mask',
                          feature_type=<FeatureTypeEnum.STRING: 'String'>),
        FeatureDefinition(feature_name='segment_ids',
                          feature_type=<FeatureTypeEnum.STRING: 'String'>),
        FeatureDefinition(feature_name='label_id',
                          feature_type=<FeatureTypeEnum.INTEGRAL: 'Integral'>),
        FeatureDefinition(feature_name='review_id',
                          feature_type=<FeatureTypeEnum.STRING: 'String'>),
        FeatureDefinition(feature_name='date',
                          feature_type=<FeatureTypeEnum.STRING: 'String'>),
        FeatureDefinition(feature_name='label',
                          feature_type=<FeatureTypeEnum.INTEGRAL: 'Integral'>),
```

## 从SageMaker特征存储中检索特征

我们可以使用Athena从离线特征存储中检索特征。这些特征可用于模型训练，例如：

```python
reviews_feature_store_query = reviews_feature_group.athena_query()

reviews_feature_store_table = reviews_feature_store_query.table_name

query_string = """
SELECT review_body, input_ids, input_mask, segment_ids, label_id FROM "{}"
""".format(reviews_feature_store_query)

reviews_feature_store_query.run(query_string=query_string, ...)
```

以下是特征存储查询的输出，展示了我们的BERT特征：

| review_body | input_ids | input_mask | segment_ids | label_id |
| :--- | :--- | :--- | :--- | :--- |
| I needed an "antivirus" application and know t... | [101, 1996, 3291, 2007, 10777, 23663, 2003, 20... | [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ... | [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, ... | 2 |
| The problem with ElephantDrive is that it requ... | [101, 6659, 1010, 3904, 1997, 2026, 9537, 2499... | [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ... | [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, ... | 0 |
| Terrible, none of my codes work. | [101, 1045, 2734, 2019, 1000, 3424, 23350, 100... | [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ... | [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, ... | 4 |

请注意，label_id是从0开始索引的。在这种情况下，label_id为0对应star_rating类别1，4代表star_rating 5，以此类推。

我们也可以通过记录标识符查询特征组中的特定特征，用于模型预测，如下所示：

```python
featurestore_runtime = boto3.Session() \
    .client(
        service_name='sagemaker-featurestore-runtime',
        region_name=region)

record_identifier_value = 'IJKL2345'

featurestore_runtime.get_record(
    FeatureGroupName=reviews_feature_group_name,
    RecordIdentifierValueAsString=record_identifier_value)
```

## 使用SageMaker Data Wrangler摄取和转换数据

Data Wrangler是SageMaker的原生工具，专注于机器学习用例，并在整个模型开发生命周期中保留工件谱系，包括数据摄取、特征工程、模型训练、模型优化和模型部署。除了在第5章分析我们的数据外，SageMaker Data Wrangler还准备和转换我们的机器学习特征，支持超过300种内置转换——以及自定义SQL、pandas和Apache Spark代码。Data Wrangler用于多种目的，例如转换列数据类型、填充缺失数据值、将数据集拆分为训练/验证/测试集、缩放和归一化列以及删除列。

数据转换步骤存储为Data Wrangler `.flow`定义文件，并在新数据到达系统时重复使用。

我们还可以将`.flow` Data Wrangler转换导出到SageMaker处理作业、流水线、特征存储或原始Python脚本。让我们将Data Wrangler流程导出到SageMaker流水线，以自动化转换并通过SageMaker Lineage跟踪谱系。我们将在下一节深入探讨谱系，并在第10章探讨SageMaker Pipelines。以下是将流程导出到SageMaker流水线时Data Wrangler生成的代码摘录：

```python
import time
from sagemaker.workflow.parameters import (
    ParameterInteger,
    ParameterString,
)
from sagemaker.workflow.pipeline import Pipeline

with open(flow_file_name) as f:
    flow = json.load(f)

s3_client = boto3.client("s3")
s3_client.upload_file(flow_file_name, bucket,
    f"{prefix}/{flow_name}.flow")

pipeline_name = f"datawrangler-pipeline-{int(time.time() * 10**7)}"
instance_type = ParameterString(name="InstanceType",
                                default_value="ml.m5.4xlarge")
instance_count = ParameterInteger(name="InstanceCount",
                                  default_value=1)

step_process = Step(
    name="DataWranglerProcessingStep",
    step_type=StepTypeEnum.PROCESSING,
    step_args=processing_job_arguments
)

pipeline = Pipeline(
    name=pipeline_name,
    parameters=[instance_type, instance_count],
    steps=[step_process],
    sagemaker_session=sess
)
pipeline.create(role_arn=role)

pipeline.start()
```

## 使用Amazon SageMaker跟踪工件和实验谱系

人类天生好奇。当面对一个物体时，人们很可能想知道它是如何被创造出来的。现在考虑一个像机器学习的预测模型这样强大而神秘的物体。我们自然想知道这个模型是如何创建的。使用了哪个数据集？选择了哪些超参数？探索了哪些其他超参数？这个版本的模型与之前的版本相比如何？所有这些问题都可以通过SageMaker ML Lineage Tracking和SageMaker Experiments来回答。

作为最佳实践，我们应该跟踪从特征工程到模型训练再到模型部署的整体开发生命周期中使用的数据转换的谱系。SageMaker Data Wrangler会自动跟踪其摄取或转换的任何数据的谱系。此外，SageMaker处理作业、训练作业和端点也会跟踪其谱系。我们可以随时使用SageMaker Studio IDE或直接使用SageMaker Lineage API来检查谱系。对于工作流中的每一步，我们存储输入工件、操作和生成的输出工件。我们可以使用Lineage API来检查谱系图，并分析步骤、操作和工件之间的关系。

我们可以利用SageMaker Lineage API和谱系图实现多种目的，例如维护模型实验历史、与同事共享工作、重现工作流以改进模型、追踪生产中每个模型使用了哪些数据集、确定模型部署位置，以及遵守监管标准和审计要求。

## 理解谱系跟踪概念

SageMaker Lineage Tracking API使用以下关键概念：

- **谱系图**：端到端跟踪我们机器学习工作流的连接图。
- **工件**：表示可通过URI寻址的对象或数据。工件通常是操作的输入或输出。
- **操作**：表示执行的操作，例如计算、转换或作业。
- **上下文**：提供一种逻辑分组其他实体的方法。
- **关联**：谱系图中连接两个实体的有向边。关联可以是Produced、DerivedFrom、AssociatedWith或ContributedTo类型。
- **谱系遍历**：从任意点开始，跟踪谱系图以发现和分析工作流中步骤之间的上游或下游关系。
- **实验**：实验实体，包括试验和试验组件，是谱系图的一部分。它们与SageMaker Lineage核心组件相关联，包括工件、操作和上下文。

SageMaker会自动为SageMaker流水线中的每一步创建谱系跟踪实体，包括SageMaker处理作业、训练作业、模型、模型包和端点。每个流水线步骤都与输入工件、操作、输出工件和元数据相关联。我们将在第7、8和9章中继续构建我们的谱系图，同时训练、调整和部署我们的模型。然后，我们将在第10章中将所有内容整合到一个具有完整端到端谱系图的流水线中。

## 显示特征工程作业的血缘关系

我们可以展示为从原始评论文本创建 BERT 嵌入而使用的 SageMaker 处理作业所捕获的血缘信息：

```python
import time
import sagemaker
from sagemaker.lineage.visualizer import LineageTableVisualizer

viz = LineageTableVisualizer(sagemaker.session.Session())

viz.show(processing_job_name='<sm_processing_job_name>')
```

输出应与此类似：

| 名称/来源 | 方向 | 类型 | 关联类型 | 血缘类型 |
|---|---|---|---|---|
| s3://.../amazon-reviews-pds/tsv/ | 输入 | 数据集 | 贡献于 | 工件 |
| 68331.../sagemaker-scikit-learn:0.20.0-cpu-py3 | 输入 | 镜像 | 贡献于 | 工件 |
| s3://.../output/bert-test | 输出 | 数据集 | 产生 | 工件 |
| s3://.../output/bert-validation | 输出 | 数据集 | 产生 | 工件 |
| s3://.../output/bert-train | 输出 | 数据集 | 产生 | 工件 |

SageMaker 血缘跟踪自动记录了输入数据（TSV）、输出数据（TFRecord）和 SageMaker 容器镜像。关联类型显示输入已*贡献于*此管道步骤。

生成的训练数据被拆分为训练集、验证集和测试集，并被记录为此步骤的输出。关联类型正确地将它们归类为此步骤*产生*的工件。

## 理解 SageMaker Experiments API

SageMaker Experiments 是我们数据科学工具包中的一个宝贵工具，它让我们能够深入了解模型训练和调优过程。通过 Experiments，我们可以在 MDLC 的所有阶段（包括特征工程、模型训练、模型调优和模型部署）跟踪、组织、可视化和比较我们的 AI 和机器学习模型。Experiments 与 SageMaker Studio、Processing Jobs、Training Jobs 和 Endpoints 无缝集成。SageMaker Experiments API 由以下关键抽象组成：

*Experiment*
相关试验的集合。将我们希望一起比较的试验添加到一个实验中。

*Trial*
一个多步骤机器学习工作流的描述。工作流中的每个步骤都由一个 Trial Component 描述。

*Trial Component*
机器学习工作流中单个步骤的描述，例如数据转换、特征工程、模型训练、模型评估等。

*Tracker*
关于单个 Trial Component 信息的日志记录器。

虽然 SageMaker Experiments 原生集成在 SageMaker 中，但我们也可以通过使用 SageMaker Experiments API 和几行代码，从任何 Jupyter notebook 或 Python 脚本中跟踪实验。

图 6-15 显示了一个实验中的三个试验：试验 A、B 和 C。所有试验都重用了相同的特征工程试验组件“Prepare A”，使用不同的超参数训练了三个不同的模型。试验 C 提供了最佳准确率，因此我们部署该模型并跟踪部署试验组件“Deploy C”。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_223_0.png)

图 6-15. 使用 SageMaker Experiments 比较使用不同超参数的训练运行。

使用 SageMaker Experiments API，我们创建了重新创建模型 A、B 和 C 所用的每个步骤和超参数的完整记录。在任何时间点，我们都可以确定模型是如何训练的，包括使用的精确数据集和超参数。这种可追溯性对于审计、解释和改进我们的模型至关重要。我们将在第 7、8 和 9 章分别深入探讨跟踪模型训练、优化和部署步骤。现在，让我们使用 SageMaker Experiment API 来跟踪我们特征工程步骤的血缘关系。首先，我们按如下方式创建实验：

```python
import time
from smexperiments.experiment import Experiment

experiment_name = 'Experiment-{}'.format(int(time.time()))

experiment = Experiment.create(
    experiment_name=experiment_name,
    description='Amazon Customer Reviews BERT Experiment',
    sagemaker_boto_client=sm)
```

接下来，让我们创建 experiment_config 参数，该参数将在我们创建 BERT 嵌入时传递给处理器。此 experiment_config 被 SageMaker Processing Job 用于添加一个名为 prepare 的新 TrialComponent，该组件跟踪原始评论输入的 S3 位置以及转换后的训练、验证和测试输出拆分：

```python
experiment_config = {
    'ExperimentName': experiment_name,
    'TrialName': trial.trial_name,
    'TrialComponentDisplayName': 'prepare'
}

processor.run(code='preprocess-scikit-text-to-bert.py',
              ...
              experiment_config=experiment_config)
```

我们可以使用 SageMaker Experiments API 来显示 prepare 步骤中使用的参数，如下所示。我们将在第 7、8 和 9 章分别继续跟踪我们的实验血缘，涵盖模型训练、超参数调优和模型部署：

```python
from sagemaker.analytics import ExperimentAnalytics

lineage_table = ExperimentAnalytics(
    sagemaker_session=sess,
    experiment_name=experiment_name,
    sort_by="CreationTime",
    sort_order="Ascending",
)

lineage_df = lineage_table.dataframe()
lineage_df
```

| TrialComponentName | DisplayName | max_seq_length | train_split_percentage | validation_split_percentage | test_split_percentage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| bert-transformation-2021-01-09-062410-pxuy | prepare | 64.0 | 0.90 | 0.05 | 0.05 |

## 使用 AWS Glue DataBrew 摄取和转换数据

我们可以使用内置的 Glue DataBrew 数据转换来组合、透视或转置数据。应用的数据转换序列被捕获在一个配方中，我们可以将其应用于新到达的数据。对于机器学习用例，SageMaker Data Wrangler 优于 Glue DataBrew，因为 Data Wrangler 与 SageMaker 集成，并跟踪 MDLC 所有阶段的完整血缘关系。虽然 Data Wrangler 专注于机器学习用例，并且数据转换可以导出为处理代码，但我们可以利用 Glue DataBrew 进行计划的、初始的数据清理和转换。

应用的数据转换序列被捕获在一个配方中，我们可以将其应用于新到达的数据。虽然 DataBrew 专注于传统的提取-转换-加载工作流，但它包含一些非常强大的统计函数来分析和转换数据，包括 Amazon Reviews Customer Dataset 中的基于文本的数据。

让我们通过在 DataBrew UI 中创建一个名为 amazon-reviews-dataset-recipe 的配方，来创建一个简单的配方，从我们的数据集中移除一些未使用的字段。从 UI 导出 *recipe.json* 后，我们可以使用 DataBrew Python SDK 以编程方式删除列。以下是用于从我们的数据集中删除未使用列的 *recipe.json*：

```json
[
    {
        "Action": {
            "Operation": "DELETE",
            "Parameters": {
                "sourceColumns": "["marketplace","customer_id", \n"product_id","product_parent","product_title", \n"total_votes","vine","verified_purchase", \n"review_headline","year"]"
            }
        }
    }
]
```

我们需要为我们的数据集和配方创建一个 DataBrew 项目：

```python
project_name = 'amazon-customer-reviews-dataset-project'
recipe_name='amazon-customer-reviews-dataset-recipe'

response = db.create_project(
    Name=project_name,
    DatasetName=dataset_name,
    RecipeName=recipe_name,
    Sample={
        'Size': 500,
        'Type': 'FIRST_N'
    },
    RoleArn=<ROLE_ARN>
)
```

现在让我们调用 DataBrew Python SDK，基于前面列出的 *recipe.json* 创建一个转换作业：

```python
job_name = 'amazon-customer-reviews-dataset-recipe-job'

response = db.create_recipe_job(
    Name=job_name,
    LogSubscription='ENABLE',
    MaxCapacity=10,
    MaxRetries=0,
    Outputs=[
        {
            'Format': 'CSV',
            'PartitionColumns': [],
            'Location': {
                'Bucket': <S3_BUCKET>,
                'Key': <S3_PREFIX>
            },
            'Overwrite': True
        },
    ],
    ProjectName=project_name,
    RoleArn=<IAM_ROLE>,
    Timeout=2880
)
```

我们按如下方式启动数据转换作业：

```python
response = db.start_job_run(
    Name=job_name
)
```

DataBrew 跟踪每个数据转换步骤的血缘关系，如图 6-16 所示。

一旦 DataBrew 作业完成，我们就在 S3 中拥有了转换后的数据。以下是作为 pandas DataFrame 的数据样本：

| star_rating | review_body |
|---|---|
| 5 | 参加了几次气功课后，我想要... |
| 4 | 克劳斯追溯了...的显著转变 |
| 4 | 牙科保健员丽贝卡接到一个... |
| 5 | 角色和情节线都很好。我度过了一个愉快的... |

## 总结

在本章中，我们通过一个实际案例，探讨了如何使用 BERT 和 TensorFlow 将原始的亚马逊客户评论转化为机器学习特征，从而进行特征工程。我们描述了如何使用 SageMaker Data Wrangler 来选择特征并对数据进行转换，为模型训练做好准备。我们还演示了如何使用 SageMaker Lineage 和 Experiment API 来跟踪和分析转换的血缘关系。此外，我们展示了如何使用 Glue DataBrew 作为 SageMaker 之外进行数据分析和转换的另一种选择。

在第 7 章中，我们将使用这些特征来训练一个评论分类模型，以预测从社交渠道、合作伙伴网站和其他产品评论来源捕获的评论文本中的星级评分。我们将深入探讨各种模型训练和深度学习选项，包括 TensorFlow、PyTorch、Apache MXNet，甚至 Java！我们将演示如何使用 SageMaker Debugger 对训练作业进行性能分析、检测模型偏差并解释模型预测。

# 第 7 章
训练你的第一个模型

在上一章中，我们使用了 SageMaker Processing Jobs，通过“特征工程”过程将原始数据集转化为机器可用的特征。在本章中，我们将使用这些特征，利用 TensorFlow、PyTorch、BERT 和 SageMaker 来训练一个自定义的评论分类器，对来自社交渠道、合作伙伴网站等“野外”评论进行分类。我们甚至展示了如何使用 Java 训练 BERT 模型！

在此过程中，我们将解释关键概念，如 Transformers 架构、BERT 和微调预训练模型。我们还将描述 SageMaker 提供的各种训练选项，包括内置算法和“自带”选项。接下来，我们将讨论 SageMaker 基础设施，包括容器、网络和安全性。然后，我们将使用 SageMaker 来训练、评估和分析我们的模型。性能分析有助于我们调试模型、减少训练时间并降低成本。最后，我们提供了一些技巧，以在使用 SageMaker 开发模型时进一步降低成本并提高性能。

## 了解 SageMaker 基础设施

SageMaker 主要基于容器，它管理基础设施并帮助我们专注于特定的机器学习任务。开箱即用，我们可以直接利用众多内置算法之一，这些算法涵盖了自然语言处理（NLP）、分类、回归、计算机视觉和强化学习等用例。除了这些内置算法，SageMaker 还为许多流行的 AI 和机器学习框架（如 TensorFlow、PyTorch、Apache MXNet、XGBoost 和 scikit-learn）提供了预构建的容器。最后，我们也可以提供自己的 Docker 容器，其中包含我们选择的库和框架。在本节中，我们将更详细地介绍 SageMaker 基础设施，包括环境变量、S3 位置、安全性和加密。

我们可以选择在单个实例上训练，也可以在分布式实例集群上训练。Amazon SageMaker 消除了管理底层基础设施的负担，并为我们处理无差别的繁重工作。

## SageMaker 容器简介

运行训练作业时，SageMaker 从 Amazon S3 读取输入数据，使用该数据训练模型，最后将模型工件写回 Amazon S3。图 7-1 展示了 SageMaker 如何使用容器进行训练和推理。从左下角开始，来自 S3 的训练数据被提供给模型训练实例容器，该容器从 Amazon Elastic Container Registry 拉取。训练作业将模型工件持久化到训练作业配置中指定的输出 S3 位置。当我们准备部署模型时，SageMaker 会启动新的 ML 实例并拉取这些模型工件，用于批量或实时模型推理。

与软件框架非常相似，SageMaker 为我们的训练脚本提供了多个“热点”以供利用。有两个热点值得强调：输入/输出数据位置和环境变量。

SageMaker 为我们的容器提供了训练输入和输出文件的位置。例如，典型的训练作业会读取数据文件、训练模型并写出模型文件。一些 AI 和机器学习框架支持模型检查点，以防我们的训练作业失败或我们决定使用比最新模型具有更好预测性能的先前检查点。在这种情况下，作业可以从上次中断的地方重新开始。这些输入、输出和检查点文件必须在临时的 Docker 容器和更持久的存储（如 S3）之间来回移动。否则，当训练作业结束且 Docker 容器消失时，数据就会丢失。

虽然看似简单，但这种映射是训练性能拼图中非常关键的一环。如果这一层映射没有优化，我们的训练时间将受到很大影响。稍后，我们将讨论一个名为 Pipe Mode 的 SageMaker 功能，它专门优化了这一层的数据移动。图 7-2 显示了 Docker 容器内部文件位置到容器外部 S3 位置的映射。

SageMaker 自动为我们的容器提供许多预定义的环境变量，例如容器可用的 GPU 数量和日志级别。我们的训练脚本可以使用这些 SageMaker 注入的环境变量来相应地修改训练作业的行为。以下是 SageMaker 从 Jupyter notebook、脚本、管道等传递给我们的脚本的环境变量子集：

- **SM_MODEL_DIR**：包含训练或处理脚本以及依赖库和资产的目录（/opt/ml/model）
- **SM_INPUT_DIR**：包含输入数据的目录（/opt/ml/input）
- **SM_INPUT_CONFIG_DIR**：包含输入配置的目录（/opt/ml/input/config）
- **SM_CHANNELS**：数据划分的 S3 位置，包括“train”、“validation”和“test”
- **SM_OUTPUT_DATA_DIR**：用于存储评估结果和其他非训练相关输出资产的目录（/opt/ml/output/data）
- **SM_HPS**：算法使用的模型超参数
- **SM_CURRENT_HOST**：当前实例的唯一主机名
- **SM_HOSTS**：集群中所有实例的主机名
- **SM_NUM_GPUS**：当前实例的 GPU 数量
- **SM_NUM_CPUS**：当前实例的 CPU 数量
- **SM_LOG_LEVEL**：训练脚本使用的日志级别
- **SM_USER_ARGS**：用户指定并由训练或处理脚本解析的附加参数

_DIR 变量映射是运行我们训练代码的 Docker 容器内部的本地文件路径。它们映射到外部的输入和输出文件位置（例如，由 SageMaker 提供并在启动训练作业时由用户指定）。但是，我们的训练脚本在读取输入或写入输出时引用的是本地路径。

## 通过计算和网络隔离提高可用性

从高可用性的角度来看，网络隔离也很重要。虽然我们通常从微服务和实时系统的角度讨论高可用性，但我们也应该努力提高训练作业的可用性。

我们的训练脚本几乎总是包括从 PyPI 安装 Python 库或从互联网上的第三方模型仓库（或“模型动物园”）下载预训练模型。通过对外部资源创建依赖，我们的训练作业现在依赖于这些第三方服务的可用性。如果其中一项服务暂时宕机，我们的训练作业可能无法启动。

在 Netflix，我们将所有依赖项“烧录”到我们的 Docker 镜像和 Amazon 机器映像（AMI）中，以消除所有外部依赖并实现更高的可用性。在快速扩展事件和故障转移场景中，减少外部依赖绝对至关重要。

为了提高可用性，建议我们通过将这些资源复制到我们的 Docker 镜像或我们自己的 S3 存储桶中，来尽可能减少外部依赖。这还有一个额外的好处，即减少网络延迟并更快地启动我们的训练作业。以下 IAM 策略将不会启动禁用了网络隔离的 SageMaker Training Jobs。如果我们不启用网络隔离，训练作业将立即失败，这正是我们想要强制执行的：

```json
{
    "Sid": "SageMakerNetworkIsolation",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateTrainingJob"
    ],
    "Resource": "*",
    "Condition": {
        "Bool": {
            "sagemaker:NetworkIsolation": "false"
        }
    }
}
```

计算和网络隔离还能提高安全性，并降低攻击者访问我们数据的风险。作为一项安全最佳实践，所有 SageMaker 组件都应在没有直接互联网连接的虚拟私有云（VPC）中使用。这要求我们仔细配置 IAM 角色、VPC 端点、子网和安全组，以实现对 Amazon S3、SageMaker、Redshift、Athena、CloudWatch 和我们的数据科学工作流使用的任何其他 AWS 服务的最小权限访问策略。在第 12 章中，我们将更深入地探讨如何使用计算隔离、网络隔离、VPC 端点和 IAM 策略来保护我们的数据科学环境。

## 使用 SageMaker JumpStart 部署预训练 BERT 模型

SageMaker JumpStart 提供了来自 AWS、TensorFlow Hub 和 PyTorch Hub 的预构建机器学习解决方案和预训练模型，涵盖众多用例和任务，例如欺诈检测、预测性维护、需求预测、自然语言处理、目标检测和图像分类，如图 7-3 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_233_0.png)

当我们希望在自己的数据集上快速测试某个解决方案或模型，并生成一组基线评估指标时，SageMaker JumpStart 非常有用。我们可以快速排除那些与我们的数据配合不佳的模型，反之，也可以深入研究那些效果良好的解决方案和模型。

让我们使用 Amazon Customer Reviews 数据集微调一个预训练的 BERT 模型，并在 SageMaker Studio 中只需点击几下即可将模型部署到生产环境，如图 7-4 所示。

## BERT Base Uncased

文本 · 句子对分类

**开始使用**

### 微调模型

创建一个训练作业，将此预训练模型微调以适应您自己的数据。微调是在新数据集上训练预训练模型，而不是从头开始训练。它可以用更小的数据集和更少的训练时间生成准确的模型。[了解更多。](https://example.com)

### 部署模型

将预训练模型部署到端点进行推理。在 SageMaker 上部署会将模型托管在指定的计算实例上，并创建一个内部 API 端点。部署完成后，JumpStart 将为您提供一个示例笔记本以访问该模型。[了解更多。](https://example.com)

*图 7-4。SageMaker JumpStart 让我们只需点击几下即可微调和部署预训练的 BERT 模型。*

使用 Amazon Customer Reviews 数据集微调选定的 BERT 模型后，SageMaker JumpStart 会部署该模型，以便我们可以立即开始进行预测：

```python
import json
import boto3

text1 = 'i simply love this product'
text2 = 'worst product ever'

label_map = {0: "1", 1: "2", 2: "3", 3: "4", 4: "5"}

def query_endpoint(encoded_text):
    endpoint_name = 'jumpstart-tf-tc-bert-en-uncased-l-12-h-768-a-12-2'
    client = boto3.client('runtime.sagemaker')
    response = client.invoke_endpoint(
        EndpointName = endpoint_name,
        ContentType = 'application/x-text',
        Body = encoded_text)
    model_predictions = json.loads(response['Body'].read())['predictions'][0]
    return model_predictions

for text in [text1, text2]:
    model_predictions = query_endpoint(text.encode('utf-8'))
    class_index = model_predictions.index(max(model_predictions))
```

输出将类似于：

```
Review text: 'i simply love this product'
Predicted star_rating: 5

Review text: 'worst product ever'
Predicted star_rating: 1
```

## 开发 SageMaker 模型

正如 Amazon.com 通过 Amazon.com Marketplace 为客户提供多种选择一样，Amazon SageMaker 也为构建、训练、调优和部署模型提供了多种选择。我们将在第 8 章深入探讨模型调优，在第 9 章探讨部署。根据所需的定制化程度，主要有三种选择，如图 7-5 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_235_0.png)

### 内置算法

SageMaker 提供了开箱即用的内置算法，涵盖多个不同领域，例如自然语言处理、计算机视觉、异常检测和推荐。只需将这些高度优化的算法指向我们的数据，我们就能获得一个完全训练好、易于部署的机器学习模型，以集成到我们的应用程序中。下表所示的这些算法，面向的是那些不想管理大量基础设施，而是希望重用经过实战检验、专为处理超大规模数据集设计且被成千上万客户使用的算法的用户。此外，它们还提供了诸如大规模分布式训练以减少训练时间、混合精度浮点支持以改善模型预测延迟等便利功能。

| 分类 | 计算机视觉 | 文本处理 |
| --- | --- | --- |
| • 线性学习器 | • 图像分类 | • BlazingText |
| • XGBoost | • 目标检测 | • 有监督 |
| • KNN | • 语义分割 | • 无监督 |
| **回归** | **异常检测** | **主题建模** |
| • 线性学习器 | • 随机切割森林 | • LDA |
| • XGBoost | • IP insights | • NTM |
| • KNN | | |
| **序列翻译** | **推荐** | **聚类** |
| • Seq2Seq | • 因子分解机 | • KMeans |
| **特征降维** | **预测** | |
| • PCA | • DeepAR | |
| • Object2Vec | | |

### 携带自己的脚本

SageMaker 提供了一个更可定制的选项——“携带自己的脚本”，通常称为 *脚本模式*。脚本模式让我们专注于训练脚本，而 SageMaker 为每个熟悉的开源框架（如 TensorFlow、PyTorch、Apache MXNet、XGBoost 和 scikit-learn）提供高度优化的 Docker 容器，如图 7-6 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_236_0.png)

此选项在高度定制和低维护之间取得了良好的平衡。本书中剩余的大多数 SageMaker 示例将使用脚本模式，结合 TensorFlow 和 BERT 用于自然语言处理和自然语言理解用例，如图 7-7 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_237_0.png)

图 7-7。SageMaker 脚本模式结合 BERT 和 TensorFlow，在高度定制和低维护之间取得了良好平衡。

### 携带自己的容器

最具定制性的选项是“携带自己的容器”。此选项让我们构建自己的 Docker 容器并将其部署到 SageMaker。此 Docker 容器可以包含任何库或框架。虽然我们完全控制训练脚本及其依赖项的细节，但 SageMaker 管理着底层基础设施，用于日志记录、监控、注入环境变量、注入超参数、映射数据集输入和输出位置等。此选项面向具有系统背景的更底层的机器学习从业者——或者出于合规和安全原因需要使用自己的 Docker 容器的场景。将现有的 Docker 镜像转换为在 SageMaker 中运行是简单直接的——只需按照这个 [AWS 开源项目](https://github.com/aws/amazon-sagemaker-examples) 中列出的步骤操作即可。

## 自然语言处理简史

在上一章中，我们将原始的 Amazon Customer Reviews 转换为 BERT 特征向量，最终构建了一个评论分类器模型，用于从 `review_body` 文本预测 `star_rating`。在构建我们的自然语言模型之前，我们想提供一些关于自然语言处理的背景知识。

1935 年，著名的英国语言学家 J. R. Firth 说过：“一个词的完整意义总是依赖于上下文，任何脱离上下文的意义研究都是不可信的。” 快进 80 年到 2013 年：词向量，或“词嵌入”，开始主导语言表示，如图 7-8 所示。这些词嵌入捕获了一组文档（或通常称为“语料库”）中词语之间的上下文关系。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_238_0.png)

图 7-8。自然语言处理算法和架构的演进。

Word2Vec 和 GloVe 是过去十年中流行的两种自然语言处理算法。它们都使用上下文信息在向量空间中创建我们文本数据的向量表示，使我们能够执行诸如词语相似度和词语差异等数学计算。

FastText 继承了上下文自然语言处理算法的创新，并使用子词分词构建词嵌入。这使得 FastText 能够用相对较少的数据学习非英语语言模型。Amazon SageMaker 提供了一个内置的、按使用付费的 SageMaker 算法，称为 *BlazingText*，它使用了针对 AWS 优化的 FastText 实现。该算法在第 214 页的“内置算法”中有所展示。

然而，这一代自然语言处理模型存在一些缺点，因为它们都是静态词嵌入的形式。虽然静态嵌入捕获了词语的语义含义，但它们实际上并不理解高级语言概念。事实上，一旦嵌入创建完成，实际的模型通常在训练后就被丢弃（即 Word2Vec、GloVe），而只是保留词嵌入用作经典机器学习算法（如逻辑回归和 XGBoost）的特征。

ELMo 保留了训练好的模型，并使用两个长短期记忆网络分支：一个从左到右学习，一个从右到左学习。上下文被捕获在 LSTM 状态中，并在两个网络分支中每个词之后更新。因此，ELMo 并没有学习语料库中词语和短语的真正双向上下文表示，但它的表现仍然非常出色。

## BERT Transformer 架构

LSTM 是一种特殊的循环神经网络（RNN），它可以选择性地记住或遗忘信息。这使得 LSTM 能够高效地利用内存和计算资源，避免梯度消失问题，并保持非常强的预测能力。门控循环单元是另一种 RNN 变体，比 LSTM 更简单且性能出色。然而，ELMo 专门使用 LSTM。

GPT 以及更新的 GPT-2 和 GPT-3 模型（GPT-n）保留了训练好的模型，并使用一种名为“Transformer”的神经网络架构来学习上下文词表示。Transformer 及其注意力机制在 2017 年题为《Attention Is All You Need》的论文中得到推广。Transformer 提供高度并行的计算能力，从而实现更高的吞吐量、更好的性能以及更高效的计算资源利用。LSTM 和 ELMo 不支持并行计算。

GPT-n Transformer 使用一种定向的、从左到右的“掩码自注意力”机制来学习从左到右的上下文表示，如图 7-9 所示。这防止了模型“偷看”句子中的下一个词。即使有这个限制，由于这种从左到右的机制，GPT-n 在文本生成任务上表现非常出色。

2018 年，一种新的基于神经网络的自然语言处理算法发布，名为 *Bidirectional Encoder Representations from Transformers*（BERT）。BERT 革新了自然语言处理和自然语言理解领域，目前被 Facebook、LinkedIn、Netflix、Amazon 以及许多其他以 AI 为先的公司广泛使用。BERT 建立在高度可并行的 Transformer 架构之上，并添加了真正的双向自注意力机制，可以同时向前和向后查看。BERT 的自注意力机制改进了 GPT-n 的向后看、掩码自注意力机制。

BERT Transformer 架构的核心是使用注意力机制，在遍历语料库时“关注”特定且有趣的词或短语。具体来说，BERT Transformer 使用“自注意力”来关注数据中的每个标记（token）与输入序列中所有其他标记的关系。此外，BERT 使用“多头注意力”来处理词义的歧义，也称为 *多义性*（希腊语 *poly* = 多，*sema* = 符号）。图 7-10 展示了一个注意力示例，其中单词 *it* 高度关注单词 *movie*，同时也关注单词 *funny* 和 *great*，尽管关注度低于 *movie*。

图 7-10。“自注意力”机制关注数据中的每个标记与输入序列中所有其他标记的关系。

如果没有这种双向注意力，算法可能会为以下两个句子中的单词 *bank* 生成相同的嵌入向量：“A thief stole money from the *bank* vault”和“Later, he was arrested while fishing on a river *bank*。”请注意，单词 *bank* 在每个句子中的含义不同。由于我们终身的、自然的“预训练”，人类很容易区分这一点，但对于没有类似预训练的机器来说，这并不容易。BERT 通过学习每个标记在特定（序列）上下文中的不同向量来区分这两个词（标记）。学习到的标记向量称为“输入标记向量表示”，学习到的句子向量称为“池化文本向量表示”。

BERT 基于 Transformer 的序列模型由多个堆叠的 Transformer 块组成。预训练的 BERT<sub>Base</sub> 模型包含 12 个这样的 Transformer 块，而 BERT<sub>Large</sub> 模型包含 24 个 Transformer 块。每个 Transformer 块实现一个多头注意力层和一个全连接前馈层。每一层都包裹着一个跳跃连接（残差连接）和一个层归一化模块。

我们添加另一层来微调模型以适应特定的自然语言处理任务。对于文本分类，我们会添加一个分类器层。在训练数据通过所有 Transformer 块处理后，数据通过微调层，并学习针对我们的自然语言处理任务和数据集的特定参数。图 7-11 展示了 BERT 架构。

让我们更仔细地看看 BERT 如何实现注意力。我们可以将注意力视为根据输入标记对解决自然语言处理任务的重要性为其分配权重的过程。用更数学化的术语来说，注意力是一个函数，它接受输入序列 X 并返回另一个序列 Y，Y 由与 X 中相同长度的向量组成。Y 中的每个向量是 X 中向量的加权平均值，如图 7-12 所示。

这些权重表示模型在计算加权平均值时对 X 中每个输入向量的关注程度。那么 BERT 如何计算注意力权重呢？

一个兼容性函数为每对词分配一个分数，表示它们彼此*关注*的强度。第一步，模型为正在关注的词创建一个查询向量（query vector），为被关注的词创建一个键向量（key vector），这两个向量都是从实际值向量线性变换而来。然后，兼容性分数计算为一个词的查询向量与另一个词的键向量的点积。然后通过应用 softmax 函数对分数进行归一化。结果就是注意力权重，如图 7-13 所示。

## 从头开始训练 BERT

虽然我们可以直接使用 BERT 而无需从头训练，但了解 BERT 如何使用词掩码和下一句预测——并行地——来学习和理解语言是很有用的。

### 掩码语言模型

当 BERT 看到新文本时，它会掩码每个句子（在 BERT 术语中称为“序列”）中 15% 的词。然后 BERT 预测被掩码的词，并在预测错误时进行自我纠正（即“更新模型权重”）。这被称为 *掩码语言模型* 或掩码 LM。掩码迫使模型学习每个序列中周围的词，如图 7-14 所示。

更具体地说，BERT 通过强制预测句子中被掩码的词（实际上是标记）来进行训练。例如，如果我们输入本书的内容，我们可以要求 BERT 预测以下句子中缺失的词：“This book is called Data ____ on AWS。”显然，缺失的词是“Science”。对于一个自出生以来就在数百万文档上进行过预训练的人来说，这很容易，但对于机器来说并不容易——至少没有训练的话是这样。

### 下一句预测

在 BERT 掩码和预测输入标记的同时，它还在对输入序列对执行下一句预测（NSP）。这两个训练任务被一起优化，为组合训练工作创建一个单一的准确度分数。这导致了一个更强大的模型，能够执行词级和句子级的预测任务。

为了执行 NSP，BERT 随机选择 50% 的句子对，并将其中一个句子替换为文档另一部分的随机句子。然后 BERT 预测这两个句子是否是有效的句子对，如图 7-15 所示。BERT 会在预测错误时进行自我纠正。

有关 BERT 的更多详细信息，请查看 2018 年的论文《BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding》。

在大多数情况下，我们不需要从头开始训练 BERT。神经网络被设计为可重复使用，并在新数据进入系统时持续训练。由于 BERT 已经在来自维基百科和 Google Books 语料库的数百万公共文档上进行了预训练，因此其词汇表和学习到的表示可以转移到各种领域的大量自然语言处理和自然语言理解任务中。

从头开始训练 BERT 需要大量的数据和计算资源，但它允许 BERT 使用高度专业化的词汇表来学习自定义数据集的表示。像 Amazon 和 LinkedIn 这样的公司已经从头开始预训练了内部版本的 BERT，以学习特定于其领域的语言表示。LinkedIn 的

## 微调预训练的BERT模型

ELMo、GPT/GPT-2和BERT保留了一些被称为“预训练模型”的已训练模型。这些模型在涵盖多个不同领域的数百万文档上进行了预训练，它们不仅擅长预测缺失的词语，还擅长学习词语的含义、句子结构和句子之间的关联。它们生成有意义、相关且真实文本的能力令人惊叹，甚至有些可怕。让我们深入探讨BERT的预训练模型。

BERT的预训练模型，与大多数神经网络模型一样，只是从迄今为止所见数据中学习到的模型权重的某个时间点的快照。并且像大多数模型一样，BERT随着数据的增多而变得更有价值。

核心的BERT预训练模型有“基础版”和“大型版”两种变体，它们在层数、注意力头数、隐藏单元数和参数量上有所不同，如下表所示。我们看到，仅有12个注意力头和1.1亿参数的较小模型就表现得非常出色。

| | 层数 | 隐藏单元 | 参数量 |
|---|---|---|---|
| BERT 基础版 | 12 | 768 | 1.1亿 |
| BERT 大型版 | 24 | 1024 | 3.4亿 |

此外，社区已经使用特定领域和语言的数据集创建了许多BERT的预训练版本，包括PatentBERT（美国专利数据）、ClinicalBERT（医疗保健数据）、CamemBERT（法语）、GermanBERT（德语）和BERTje（荷兰语）。

这些BERT变体是从头开始预训练的，因为默认的BERT模型（在维基百科和谷歌图书的英文版本上训练）与自定义数据集（例如，CamemBERT的法语数据，ClinicalBERT的医疗术语）不共享相同的词汇表。从头开始训练时，我们可以重用BERT的神经网络Transformer架构，但丢弃从维基百科和谷歌图书中学到的预训练基础模型权重。

对于我们的亚马逊客户评论数据集，我们可以安全地重用默认的BERT模型，因为它们共享相似的词汇表和语言表示。毫无疑问，从头开始训练BERT以学习特定的亚马逊产品目录将提高某些任务（如实体识别）的准确性。然而，默认的BERT模型在我们的评论文本上表现非常好，因此我们将保持简单，通过“微调”一个默认的BERT模型，使用我们的亚马逊客户评论数据集来创建一个自定义的文本分类器。

让我们重用预训练BERT模型学到的语言理解和语义知识，使用亚马逊客户评论数据集来学习一个新的、特定领域的NLP任务。这个过程被称为“微调”，如图7-16所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_245_0.png)

BERT自注意力机制的简洁性和双向性使我们能够将基础BERT模型微调到各种开箱即用的“下游”NLP/NLU任务，包括用于分析情感的文本分类、用于检测产品名称的实体识别，以及用于回答自然语言问题的下一句预测，如图7-17所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_245_1.png)

由于微调是一个有监督的训练过程（与无监督的预训练不同），掩码和下一句预测在微调期间不会发生——只在预训练期间发生。因此，微调非常快，并且只需要相对较少的样本，在我们的案例中就是评论。这转化为更低的处理能力、更低的成本和更快的训练/调优迭代。

请记住，我们可以使用SageMaker JumpStart快速尝试这些预训练模型，并评估它们作为我们机器学习任务解决方案的有效性。通过快速将预训练的BERT模型微调到我们的数据集，我们可以确定BERT是否适合。

由于我们已经在第6章中从原始的`review_body`文本生成了BERT嵌入，我们已经准备就绪！让我们微调BERT，使用我们的数据集创建一个自定义的文本分类器，从`review_body`预测`star_rating`，如图7-18所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_246_0.png)

图7-18。我们可以微调BERT模型，使用我们的评论数据集创建一个自定义的文本分类器。

例如，我们可以使用这个分类器来预测传入的客户服务电子邮件或Twitter评论的情感。因此，当新的电子邮件或评论进入系统时，我们首先将电子邮件分类为负面（star_rating 1）、中性（star_rating 3）或正面（star_rating 5）。这可以帮助我们确定响应的紧急程度——或者帮助我们将消息路由给合适的人员，如图7-19所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_246_1.png)

图7-19。我们可以微调BERT，将评论文本分类为从1（最差）到5（最佳）的star_rating类别。

## 创建训练脚本

让我们创建一个名为`tf_bert_reviews.py`的训练脚本，使用TensorFlow和Keras创建我们的分类器。然后，我们将上一章生成的特征传递给分类器进行模型训练。

## 设置训练、验证和测试数据集划分

在上一章中，我们使用SageMaker处理作业将原始的亚马逊客户评论转换为BERT嵌入，如图7-20所示。

![](img/9bd647f63ec799620e1a8053ccf3d1a_247_0.png)

在本节中，我们加载训练、验证和测试数据集，以馈送到我们的模型进行训练。我们将使用TensorFlow的`TFRecordDataset`实现来并行加载TFRecords并打乱数据，以防止模型学习数据呈现给模型的模式。

> 在人工智能和机器学习中，随机性是备受推崇的。对训练数据进行适当的打乱将提供足够的随机性，以防止模型学习任何关于数据如何存储在磁盘上和/或呈现给模型的模式。“自助法”是一种常见的技术，用于描述有放回的随机抽样。自助法为抽样过程增加了偏差、方差、置信区间和其他指标。

在第6章中，我们创建了一个SageMaker处理作业，使用Hugging Face Transformers库将原始的`review_body`列转换为BERT嵌入。这个处理作业使用TensorFlow优化的TFRecord文件格式将嵌入存储在S3中，我们将在训练作业中使用它。让我们创建一个辅助函数来加载、解析和打乱TFRecords。我们应该能从上一章认出input_ids、input_mask、segment_ids和label_ids这些字段名：

```python
def file_based_input_dataset_builder(channel,
                                    input_filenames,
                                    pipe_mode,
                                    is_training,
                                    drop_remainder,
                                    batch_size,
                                    epochs,
                                    steps_per_epoch,
                                    max_seq_length):

    dataset = tf.data.TFRecordDataset(input_filenames)
    dataset = dataset.repeat(epochs * steps_per_epoch * 100)
    dataset = dataset.prefetch(tf.data.experimental.AUTOTUNE)

    name_to_features = {
        "input_ids": tf.io.FixedLenFeature([max_seq_length], tf.int64),
        "input_mask": tf.io.FixedLenFeature([max_seq_length], tf.int64),
        "segment_ids": tf.io.FixedLenFeature([max_seq_length], tf.int64),
        "label_ids": tf.io.FixedLenFeature([], tf.int64),
    }

    def _decode_record(record, name_to_features):
        """Decodes a record to a TensorFlow example."""
        record = tf.io.parse_single_example(record, name_to_features)
        return record

    dataset = dataset.apply(
        tf.data.experimental.map_and_batch(
            lambda record: _decode_record(record, name_to_features),
            batch_size=batch_size,
            drop_remainder=drop_remainder,
            num_parallel_calls=tf.data.experimental.AUTOTUNE))

    dataset.cache()

    if is_training:
        dataset = dataset.shuffle(seed=42,
                                 buffer_size=steps_per_epoch * batch_size,
                                 reshuffle_each_iteration=True)

    return dataset
```

如果`is_training`为真，我们处于训练阶段。在训练阶段，我们希望在迭代之间打乱数据。否则，模型可能会学到数据如何存储在磁盘上并呈现给模型的模式——即，首先是所有的5星评论，然后是所有的4星、3星、2星、1星评论等。为了阻止模型学习这种模式，我们需要在每次迭代时打乱数据。模式，我们会打乱数据。如果 `is_training` 为 false，则我们处于验证或测试阶段，可以避免打乱数据的开销并按顺序迭代。

让我们使用之前创建的辅助函数读取训练、验证和测试数据集：

```
# Training Dataset
train_data_filenames = glob(os.path.join(train_data,
                                        '*.tfrecord'))
train_dataset = file_based_input_dataset_builder(
    channel='train',
    input_filenames=train_data_filenames,
    pipe_mode=pipe_mode,
    is_training=True,
    drop_remainder=False,
    batch_size=train_batch_size,
    epochs=epochs,
    steps_per_epoch=train_steps_per_epoch,
    max_seq_length=max_seq_length)\n    .map(select_data_and_label_from_record)

# Validation Dataset
validation_data_filenames = glob(os.path.join(validation_data,
                                              '*.tfrecord'))
validation_dataset = file_based_input_dataset_builder(
    channel='validation',
    input_filenames=validation_data_filenames,
    pipe_mode=pipe_mode,
    is_training=False,
    drop_remainder=False,
    batch_size=validation_batch_size,
    epochs=epochs,
    steps_per_epoch=validation_steps,
    max_seq_length=max_seq_length)\n    .map(select_data_and_label_from_record)
```

我们很快会将这些训练、验证和测试数据集传递给模型训练过程。但首先，让我们使用 TensorFlow、Keras、BERT 和 Hugging Face 来设置自定义评论分类器。

## 设置自定义分类器模型

很快，我们将把 `review_body` 嵌入向量和 `star_rating` 标签输入到神经网络中，以微调 BERT 模型并训练自定义评论分类器，如图 7-21 所示。请注意，图中显示的单词在分词过程中可能会被拆分为更小的词元。但为了说明目的，我们将其显示为完整的单词。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_250_0.png)

为此，我们使用 TensorFlow 2.x 的 Keras API，在预训练的 BERT 模型之上添加一个神经分类器层，以学习 `star_rating`（1-5）。请记住，我们使用的是一个名为 DistilBERT 的相对轻量级的 BERT 变体，它需要更少的内存和计算资源，但在我们的数据集上保持了非常好的准确性。为了减小模型大小，DistilBERT 作为一个学生神经网络，是通过一个更大的教师神经网络在称为知识蒸馏的过程中训练出来的，如图 7-22 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_250_1.png)

让我们加载 `DistilBertConfig`，将我们的 1 索引 `star_rating` 标签映射到 0 索引的内部类别，并加载我们预训练的 DistilBERT 模型，如下所示：

```
from transformers import DistilBertConfig
from transformers import TFDistilBertForSequenceClassification

CLASSES=[1, 2, 3, 4, 5]

config = DistilBertConfig.from_pretrained('distilbert-base-uncased',
                                          num_labels=len(CLASSES),
                                          id2label={
                                              0: 1, 1: 2, 2: 3, 3: 4, 4: 5
                                          },
                                          label2id={
                                              1: 0, 2: 1, 3: 2, 4: 3, 5: 4
                                          })

transformer_model = TFDistilBertForSequenceClassification.from_pretrained(
    "distilbert-base-uncased", config=config
)
```

需要强调的是，`from_pretrained()` 函数调用将从 Hugging Face 服务下载一个大型模型。我们应该考虑将此模型下载到我们自己的 S3 存储桶中，并将 S3 URI 传递给 `from_pretrained()` 函数调用。这个小小的改变将使我们与 Hugging Face 服务解耦，消除潜在的单点故障，实现网络隔离，并减少模型训练任务的启动时间。接下来，让我们设置输入和模型层：

```
input_ids = tf.keras.layers.Input(shape=(max_seq_length,),
                                name='input_ids',
                                dtype='int32')
input_mask = tf.keras.layers.Input(shape=(max_seq_length,),
                                  name='input_mask',
                                  dtype='int32')

embedding_layer = transformer_model.distilbert(input_ids,
                                              attention_mask=input_mask)[0]
X = tf.keras.layers.Bidirectional(tf.keras.layers.LSTM(50,
                                                       return_sequences=True,
                                                       dropout=0.1,
                                                       recurrent_dropout=0.1))(embedding_layer)
X = tf.keras.layers.GlobalMaxPool1D()(X)
X = tf.keras.layers.Dense(50, activation='relu')(X)
X = tf.keras.layers.Dropout(0.2)(X)
X = tf.keras.layers.Dense(len(CLASSES), activation='softmax')(X)

model = tf.keras.Model(inputs=[input_ids, input_mask], outputs = X)

for layer in model.layers[:3]:
    layer.trainable = not freeze_bert_layer
```

我们选择不训练 BERT 层，通过指定 `trainable=False`。我们这样做是为了保持底层 BERT 模型不变——只专注于训练我们的自定义分类器。训练 BERT 层可能会提高我们的准确性，但训练任务将花费更长时间。由于在不训练底层 BERT 模型的情况下我们的准确性已经相当好，我们只专注于训练分类器层。接下来，让我们添加一个基于 Keras 的神经分类器来完成我们的神经网络，并为模型训练做准备：

```
loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)
metric=tf.keras.metrics.SparseCategoricalAccuracy('accuracy')

optimizer=tf.keras.optimizers.Adam(learning_rate=learning_rate, epsilon=epsilon)

model.compile(optimizer=optimizer, loss=loss, metrics=[metric])

model.summary()
```

以下是模型摘要的输出，显示了可训练和不可训练参数的细分：

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| input_ids (InputLayer) | [(None, 64)] | 0 |
| input_mask (InputLayer) | [(None, 64)] | 0 |
| distilbert (TFDistilBertMainLay | ((None, 64, 768),) | 66362880 |
| bidirectional (Bidirectional) | (None, 64, 100) | 327600 |
| global_max_pooling1d (GlobalMax | (None, 100) | 0 |
| dense (Dense) | (None, 50) | 5050 |
| dropout_19 (Dropout) | (None, 50) | 0 |
| dense_1 (Dense) | (None, 5) | 255 |
| 总参数：66,695,785 | | |
| 可训练参数：332,905 | | |
| 不可训练参数：66,362,880 | | |

## 训练和验证模型

此时，我们已经准备好了训练、验证和测试数据集作为输入数据，并定义了我们的自定义分类器模型。让我们将所有内容整合起来，并使用 `train_dataset` 和 `validation_dataset` 在我们的模型上调用 `fit()` 函数。

通过传递 `validation_dataset`，我们使用 TensorFlow 2.x 的 Keras API 同时执行训练和验证：

```
train_and_validation_history = model.fit(train_dataset,
    shuffle=True,
    epochs=5,
    ...
    validation_data=validation_dataset)
```

我们设置 `shuffle=True` 以打乱数据集，设置 `epochs=5` 以遍历数据集五次。轮数（发音为“eh-puhks”）是可配置和可调优的。我们将在下一章探讨模型调优。

## 保存模型

现在，让我们使用预测应用程序使用的 TensorFlow SavedModel 格式保存模型：

```
model.save('./tensorflow/', save_format='tf')
```

在第 9 章中，我们将使用保存在 `./tensorflow/` 中的模型与 TensorFlow Serving 一起部署我们的模型，并使用 SageMaker Batch Transform（离线、批量）和 SageMaker Endpoints（在线、实时）大规模提供评论分类预测。

## 从 SageMaker Notebook 启动训练脚本

让我们逐步了解从 SageMaker Notebook 运行训练脚本所需的步骤。稍后，我们将从自动化管道运行相同的脚本。现在，我们从 notebook 运行脚本。首先，我们将设置监控训练任务所需的指标。然后，我们将配置算法特定的超参数。接下来，我们将选择集群中的实例类型和实例数量。最后，我们将启动训练任务。

### 定义要捕获和监控的指标

我们可以从训练脚本打印或记录到控制台的任何内容创建指标。假设我们的 TensorFlow 模型输出以下日志行，包含训练损失和训练准确率（loss, accuracy）以及验证损失和验证准确率（val_loss, val_accuracy）：

```
5000/10000 [>.......................] - loss: 0.1420 - accuracy: 0.800103
6000/10000 [>.......................] - loss: 0.1081 - accuracy: 0.939455
...
10000/10000 [>.......................] - val_loss: 0.1420 - val_accuracy: 0.512193
```

接下来，我们定义四个正则表达式，通过解析日志行中的值来填充四个指标。如果我们升级框架——或者切换到新的框架——这些正则表达式可能需要调整。当这种情况发生时，我们会知道，因为我们将不再在 CloudWatch 仪表板中看到正确的模型指标：

metrics_definitions = [
    {'Name': 'train:loss', 'Regex': 'loss: ([0-9\.]+)'},
    {'Name': 'train:accuracy', 'Regex': 'accuracy: ([0-9\.]+)'},
    {'Name': 'validation:loss', 'Regex': 'val_loss: ([0-9\.]+)'},
    {'Name': 'validation:accuracy', 'Regex': 'val_accuracy: ([0-9\.]+)'},
]

## 为我们的算法配置超参数

需要明确的是，“参数”（也称为“权重”）是模型在训练过程中学习到的*内容*，而“超参数”则是模型学习参数的*方式*。每种算法都支持一组超参数，这些参数在学习数据集时会改变算法的行为。超参数可以是任何东西，从决策树的深度到我们神经网络的层数。

超参数的选择涉及延迟和准确性之间的常规权衡。例如，一个层数较多的深层神经网络可能比浅层神经网络提供更好的准确性，但更深的网络可能会导致推理时延迟更高，因为预测时间会随着网络中每一层的增加而增加。

虽然大多数超参数基于经验测试有合适的默认值，但它们具有高度可调性。事实上，机器学习中有一个专门的子领域致力于超参数调优/超参数优化。

我们将在第8章深入探讨超参数选择和优化的艺术与科学，以找到最佳的超参数组合。目前，我们根据经验和直觉，以及针对我们特定数据集和算法的一些轻量级、临时的经验测试，手动设置这些超参数：

```
epochs=500
learning_rate=0.00001
epsilon=0.00000001
train_batch_size=128
validation_batch_size=128
train_steps_per_epoch=100
validation_steps=100
test_steps=100
train_volume_size=1024
use_xla=True
use_amp=True
freeze_bert_layer=True
```

在评估算法时，我们应该力求理解所有可用的超参数。将这些超参数设置为次优值可能会决定数据科学项目的成败。这就是为什么超参数优化这个子领域如此重要。

## 选择实例类型和实例数量

实例类型和实例数量的选择取决于我们的工作负载和预算。幸运的是，AWS提供了许多不同的实例类型，包括具有超快GPU、TB级RAM和千兆网络带宽的AI/ML优化实例。在云端，我们只需一行代码，就可以轻松地将训练任务扩展到具有更多内存和计算能力的更大实例，或者扩展到数十、数百甚至数千个实例。

让我们使用一个`p4d.24xlarge`实例类型进行训练，该实例配备8个NVIDIA Tesla A100 GPU、96个CPU、1.1 TB的RAM、400 Gbps的网络带宽，以及使用NVIDIA NVSwitch“网格”网络硬件的600 GB/s的GPU间通信，如图7-23所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_255_0.png)

为了节省成本，我们通常会从小规模开始，然后逐步增加我们特定工作负载所需的计算资源，以找到成本最低的选项。这通常被称为“调整我们的集群规模”。根据经验，我们发现这种实例类型非常适合我们的特定模型、数据集和成本预算。我们的示例只需要一个这样的实例，因此我们将`train_instance_count`设置为1，如下所示：

```
train_instance_type='ml.p4d.24xlarge'
train_instance_count=1
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_256_0.png)

我们可以在SageMaker训练任务中指定instance_type='local'，以便在我们的笔记本内部或本地笔记本电脑上运行脚本。更多信息请参见第268页的“降低成本并提高性能”。

选择可并行化的算法非常重要，这样可以从多个集群实例中受益。如果我们的算法不可并行化，我们就不应该添加更多实例，因为它们不会被使用。而且添加过多的实例实际上可能会因为实例之间产生过多的通信开销而减慢我们的训练任务。大多数基于神经网络的算法，如BERT，都是可并行化的，并且在大型数据集上进行训练或微调时可以从分布式集群中受益。

## 在笔记本中整合所有内容

以下是我们使用SageMaker脚本模式设置和调用TensorFlow训练任务的Jupyter笔记本：

```
from sagemaker.tensorflow import TensorFlow

epochs=500
learning_rate=0.00001
epsilon=0.00000001
train_batch_size=128
validation_batch_size=128
test_batch_size=128
train_steps_per_epoch=100
validation_steps=100
test_steps=100
train_instance_count=1
train_instance_type='ml.p4d.24xlarge'
train_volume_size=1024
use_xla=True
use_amp=True
freeze_bert_layer=False
enable_sagemaker_debugger=True
enable_checkpointing=False
enable_tensorboard=True
input_mode='File'
run_validation=True
run_test=True
run_sample_predictions=True
max_seq_length=64

hyperparameters={'epochs': epochs,
                 'learning_rate': learning_rate,
                 'epsilon': epsilon,
                 'train_batch_size': train_batch_size,
                 'validation_batch_size': validation_batch_size,
                 'test_batch_size': test_batch_size,
                 'train_steps_per_epoch': train_steps_per_epoch,
                 'validation_steps': validation_steps,
                 'test_steps': validation_steps,
                 'use_xla': use_xla,
                 'use_amp': use_amp,
                 'max_seq_length': max_seq_length,
                 'freeze_bert_layer': freeze_bert_layer,
                 'run_validation': run_validation,
                 'run_sample_predictions': run_sample_predictions}
```

```
estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                      instance_count=train_instance_count,
                      instance_type=train_instance_type,
                      volume_size=train_volume_size,
                      py_version='<PYTHON_VERSION>',
                      framework_version='<TENSORFLOW_VERSION>',
                      hyperparameters=hyperparameters,
                      metric_definitions=metrics_definitions,
                      max_run=7200 # seconds)
```

最后，我们使用训练、验证和测试数据集分割调用estimator.fit()方法，从笔记本启动训练任务，如下所示：

```
from sagemaker.inputs import TrainingInput

s3_input_train_data = TrainingInput(s3_data=processed_train_data_s3_uri,
                  distribution='ShardedByS3Key')

s3_input_validation_data = TrainingInput(s3_data=processed_validation_data_s3_uri,
                  distribution='ShardedByS3Key')

s3_input_test_data = TrainingInput(s3_data=processed_test_data_s3_uri,
                  distribution='ShardedByS3Key')

estimator.fit(inputs={'train': s3_input_train_data,
                      'validation': s3_input_validation_data,
                      'test': s3_input_test_data
                      },
              wait=False)
```

## 从S3下载并检查我们训练好的模型

让我们使用AWS CLI从S3下载我们的模型，并使用TensorFlow的saved_model_cli脚本进行检查：

```
aws s3 cp s3://$bucket/$training_job_name/output/model.tar.gz ./model.tar.gz
mkdir -p ./model/
tar -xvzf ./model.tar.gz -C ./model/
saved_model_cli show --all --dir ./model/tensorflow/saved_model/0/
```

```
### OUTPUT ###

signature_def['serving_default']:
  The given SavedModel SignatureDef contains the following input(s):
    inputs['input_ids'] tensor_info:
        dtype: DT_INT32
        shape: (-1, 64)
        name: serving_default_input_ids:0
    inputs['input_mask'] tensor_info:
        dtype: DT_INT32
        shape: (-1, 64)
        name: serving_default_input_mask:0
  The given SavedModel SignatureDef contains the following output(s):
    outputs['dense_1'] tensor_info:
        dtype: DT_FLOAT
        shape: (-1, 5)
        name: StatefulPartitionedCall:0
```

我们看到模型期望两个大小为64的输入向量，这是input_ids和input_mask向量的max_seq_length，并返回一个大小为5的输出向量，这是star_rating 1-5的类别数。输出代表五个类别上的置信度分布。置信度最高的预测将是我们的star_rating预测。

让我们使用saved_model_cli，用样本数据（全零）进行快速预测，以验证模型输入是否足够。这里的实际输入和输出值并不重要。我们只是在测试网络，以确保模型接受两个预期输入大小的向量，并返回一个预期输出大小的向量：

```
saved_model_cli run --dir '$tensorflow_model_dir' --tag_set serve --signature_def serving_default --input_exprs 'input_ids=np.zeros((1,64));input_mask=np.zeros((1,64))'

### OUTPUT ###

Result for output key dense_1:
[[0.5148565  0.50950885 0.514237   0.5389632  0.545161  ]]
```

## 显示我们SageMaker训练任务的实验谱系

一旦超参数调优任务完成，我们就可以直接在笔记本中或通过SageMaker Studio分析结果。

让我们总结一下到目前为止的实验谱系。在第8章，我们将调整我们的超参数，并扩展我们的实验谱系以包含超参数优化。在第9章，我们将部署模型，并进一步扩展我们的实验谱系以包含模型部署。然后，我们将在第10章将所有内容整合到一个具有完整谱系跟踪的端到端管道中：

from sagemaker.analytics import ExperimentAnalytics

lineage_table = ExperimentAnalytics(
    sagemaker_session=sess,
    experiment_name=experiment_name,
    metric_names=['validation:accuracy'],
    sort_by="CreationTime",
    sort_order="Ascending",
)

lineage_table.dataframe()

| TrialComponentName | DisplayName | max_seq_length | learning_rate | train_accuracy | ... |
|---|---|---|---|---|---|
| TrialComponent-2021-01-09-062410-pxuy | prepare | 64.0 | NaN | NaN | ... |
| tensorflow-training-2021-01-09-06-24-12-989 | train | 64.0 | 0.00001 | 0.9394 | ... |

## 展示我们 SageMaker 训练任务的制品溯源

我们可以展示为用于微调我们产品评论分类器的 SageMaker 训练任务所捕获的制品溯源信息：

```python
import time
import sagemaker
from sagemaker.lineage.visualizer import LineageTableVisualizer

viz = LineageTableVisualizer(sagemaker.session.Session())
df = viz.show(training_job_name='<TRAINING_JOB_NAME>')
```

输出应类似于：

| Name/source | Direction | Type | Association type | Lineage type |
|---|---|---|---|---|
| s3://.../output/bert-test | Input | DataSet | ContributedTo | artifact |
| s3://.../output/bert-validation | Input | DataSet | ContributedTo | artifact |
| s3://.../output/bert-train | Input | DataSet | ContributedTo | artifact |
| 76310.../tensorflow-training:2.3.1-gpu-py37 | Input | Image | ContributedTo | artifact |
| s3://.../output/model.tar.gz | Output | Model | Produced | artifact |

SageMaker 溯源跟踪自动记录了输入数据、输出制品和 SageMaker 容器镜像。关联类型表明输入数据为此管道步骤做出了贡献。我们将在第 8 章和第 9 章中，在调整和部署模型时继续构建我们的模型溯源图。然后，我们将在第 10 章中，将所有内容整合到一个具有完整溯源跟踪的端到端管道中。

## 评估模型

在我们训练并验证模型之后，我们可以使用剩余的保留数据集——测试数据集——来执行我们自己的预测并衡量模型的性能。使用测试数据集测试模型有助于我们评估模型在未见数据上的泛化能力。因此，我们绝不应使用保留的测试数据集进行训练或验证。根据测试结果，我们可能需要修改我们的算法、超参数或训练数据。此外，更多的训练数据——以及更多样化的特征工程——可能有助于改善我们的评估结果。

以下是使用 TensorFlow 中的 Keras API 评估模型的代码——类似于我们在上一节中训练和验证模型的方式：

```python
test_batch_size = 128
test_steps = 1000

test_data_filenames = glob(os.path.join(test_data, '*.tfrecord'))

test_dataset = file_based_input_dataset_builder(
    channel='test',
    input_filenames=test_data_filenames,
    pipe_mode=pipe_mode,
    is_training=False,
    drop_remainder=False,
    batch_size=test_batch_size,
    epochs=epochs,
    steps_per_epoch=test_steps,
    max_seq_length=max_seq_length) \
    .map(select_data_and_label_from_record)

test_history = model.evaluate(test_dataset,
                              steps=test_steps,
                              callbacks=callbacks)
print(test_history)
```

test_history 分别包含 test_loss 和 test_accuracy：

```
[0.17315794393, 0.50945542373]
```

## 从 Notebook 运行一些临时预测

我们也可以从 Notebook 运行一些粗略的预测，以快速满足我们对模型健康状况的好奇心。以下是运行样本预测的相关代码片段：

```python
import pandas as pd
import numpy as np

from transformers import DistilBertTokenizer

tokenizer = DistilBertTokenizer.from_pretrained('distilbert-base-uncased')
```

```python
def predict(text):
    encode_plus_tokens = tokenizer.encode_plus(
        text,
        pad_to_max_length=True,
        max_length=max_seq_length,
        truncation=True,
        return_tensors='tf')

    input_ids = encode_plus_tokens['input_ids']

    input_mask = encode_plus_tokens['attention_mask']

    outputs = model.predict(x=(input_ids, input_mask))

    prediction = [{"label": config.id2label[item.argmax()], \
                   "score": item.max().item()} for item in outputs]

    return prediction[0]
```

```python
predict('This is great!')
predict('This is OK.')
predict('This is terrible.')
```

以下输出显示了预测的标签（1-5）以及每个预测标签的置信度。在这种情况下，模型有 92% 的置信度认为评论文本 “This is great!” 的标签是 5：

```
{'label': 5, 'score': 0.92150515}
{'label': 3, 'score': 0.2807838}
{'label': 1, 'score': 0.48466408}
```

## 使用混淆矩阵分析我们的分类器

混淆矩阵是评估分类器性能的一种可视化方法。让我们创建一个混淆矩阵，通过比较预测值和实际值来直观地检查测试结果。我们首先读入包含原始 review_body 文本的保留测试数据集：

```python
import csv

df_test_reviews = pd.read_csv(
    './data/holdout_test.tsv.gz',
    delimiter='\t',
    quoting=csv.QUOTE_NONE,
    compression='gzip')[['review_body', 'star_rating']]

df_test_reviews = df_test_reviews.sample(n=100000)
```

接下来，我们使用 predict 函数计算预测的 y_test 数据集。我们将使用以下代码将其与观察值 y_actual 进行比较：

```python
y_test = df_test_reviews['review_body'].map(predict)

y_actual = df_test_reviews['star_rating']
```

这将产生如图 7-24 所示的混淆矩阵。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_262_0.png)

图 7-24. 显示真实（实际）标签和预测标签的混淆矩阵。

## 使用 TensorBoard 可视化我们的神经网络

TensorBoard 是由 TensorFlow 社区维护的开源可视化和探索工具，旨在提供对 TensorFlow 模型训练的洞察。SageMaker 在模型训练期间捕获并保存 TensorBoard 指标到 S3。然后，我们可以使用保存的 TensorBoard 指标的 S3 位置，直接从我们的 SageMaker Studio notebook 可视化这些指标，如图 7-25 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_263_0.png)

图 7-25. TensorBoard 显示随时间变化的损失和准确率。

我们还可以检查我们的神经网络，如图 7-26 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_263_1.png)

图 7-26. TensorBoard 显示 BERT 的 TensorFlow 图。

要从 SageMaker Notebook 运行 TensorBoard，只需使用 `pip install tensorboard` 安装它，指向 S3 中的 TensorBoard 日志，然后从 notebook 终端启动进程，如下所示：

```
S3_REGION=<REGION> tensorboard --port 6006 \
    --logdir s3://$bucket/$training_job_name/debug-output/events
```

使用我们的浏览器，我们可以安全地导航到在 SageMaker Notebook 中运行的 TensorBoard，如下所示：

https://<NOTEBOOK_NAME>.notebook.<REGION>.sagemaker.aws/proxy/6006/

![](img/9bd647f63ec7996208e1a8053ccf3d1a_264_0.png)

端口 6006 是由创建 TensorBoard 的一位 Google 工程师选择的。这个端口是单词 “goog” 倒过来！

## 使用 SageMaker Studio 监控指标

训练后，我们应该使用准确率等指标来评估模型的性能，以确定模型是否达到我们的业务目标。在我们的示例中，我们希望衡量模型是否能从 `review_body` 正确预测 `star_rating`。请注意，我们在同一个 Keras 步骤中执行了训练和验证。

我们可以在整个训练过程中直接使用 SageMaker Studio 可视化我们的训练和验证指标，如图 7-27 所示。我们直观地看到过拟合发生得非常早，因此我们可能希望提前停止训练任务以节省成本。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_265_0.png)

图 7-27. 直接在 SageMaker Studio 中监控训练和验证指标。

## 使用 CloudWatch Metrics 监控指标

我们也可以在 CloudWatch 中可视化我们的模型指标，以及 CPU、GPU 和内存利用率等系统指标。图 7-28 显示了 CloudWatch 中的训练和验证准确率指标以及系统指标。

## 使用 SageMaker Debugger 调试和分析模型训练

在训练过程中，我们可以使用 SageMaker Debugger 通过监控、记录和分析每个模型训练任务的状态，来全面洞察模型训练过程——无需修改任何代码。我们还可以使用 SageMaker Debugger 在检测到某些条件（如过拟合）时提前停止训练任务，以节省成本。

借助 SageMaker Debugger，我们可以交互式地、可视化地探索训练期间捕获的数据，包括张量、梯度和资源利用率。SageMaker Debugger 会为单实例训练任务以及多实例分布式训练集群捕获这些调试和分析信息。

## 使用 SageMaker Debugger 规则和操作检测并解决问题

结合 CloudWatch Events，SageMaker Debugger 可以在满足特定规则条件时触发警报，例如训练数据质量差、梯度消失和梯度爆炸。质量差的数据包括 NaN 和空值。梯度消失发生在非常小的值与其他非常小的值相乘时，结果小到我们的浮点数据类型无法存储。梯度爆炸则与梯度消失相反，它们发生在非常大的值与其他非常大的值相乘时，结果无法用我们浮点数据类型的 32 位来表示。由于深度神经网络各层中会发生大量的矩阵乘法，梯度消失和梯度爆炸都可能发生。当小数字与其他小数字相乘时，它们最终会趋近于零，无法再用 32 位浮点数表示。

例如，如果 SageMaker Debugger 在凌晨 3 点触发警报，SageMaker 可以自动停止训练任务。SageMaker 还可以向值班的数据科学家发送电子邮件或短信，以便调查问题。然后，数据科学家可以使用 SageMaker Debugger 分析训练运行情况，可视化张量，查看 CPU 和 GPU 系统指标，并确定警报的根本原因。

除了梯度消失和梯度爆炸，SageMaker Debugger 还支持针对常见调试场景的内置规则，例如 `loss_not_decreasing`、`overfit`、`overtraining` 和 `class_imbalance`。SageMaker 会为指定的每个 SageMaker 规则启动一个评估任务。我们也可以通过提供 Docker 镜像和 Rule 框架的实现来提供自定义规则。

以下是创建两个规则的代码，用于检测训练损失何时停止以足够速率下降（`loss_not_decreasing`），以及模型在正常下降行为持续若干步骤后，验证损失开始增加时何时开始过训练。这两个信号都表明应“提前停止”训练任务，以降低整体训练任务的成本，避免模型对训练数据集过拟合，并使模型在新的、未见过的数据上泛化得更好。规则配置了阈值来定义何时应触发规则，以及触发规则时应采取的操作：

```python
from sagemaker.debugger import Rule
from sagemaker.debugger import rule_configs
from sagemaker.debugger import CollectionConfig
from sagemaker.debugger import DebuggerHookConfig

actions=rule_configs.ActionList(
    rule_configs.StopTraining(),
    rule_configs.Email("<EMAIL_ADDRESS>"),
    rule_configs.SMS("<PHONE_NUMBER>")
)

rules=[
    Rule.sagemaker(
        base_config=rule_configs.loss_not_decreasing(),
        rule_parameters={
            'collection_names': 'losses,metrics',
            'use_losses_collection': 'true',
            'num_steps': '10',
            'diff_percent': '50'
        },
        collections_to_save=[
            CollectionConfig(name='losses',
                            parameters={
                                'save_interval': '10',
                            }),
            CollectionConfig(name='metrics',
                            parameters={
                                'save_interval': '10',
                            })
        ],
        actions=actions
    ),
    Rule.sagemaker(
        base_config=rule_configs.overtraining(),
        rule_parameters={
            'collection_names': 'losses,metrics',
            'patience_train': '10',
            'patience_validation': '10',
            'delta': '0.5'
        },
        collections_to_save=[
            CollectionConfig(name='losses',
                            parameters={
                                'save_interval': '10',
                            }),
            CollectionConfig(name='metrics',
                            parameters={
                                'save_interval': '10',
                            })
        ],
        actions=actions
    )
]
```

我们还需要创建一个调试器钩子，以便在 TensorFlow 2.x 中与 Keras API 一起使用，如下所示：

```python
hook_config = DebuggerHookConfig(
    hook_parameters={
        'save_interval': '10', # number of steps
        'export_tensorboard': 'true',
        'tensorboard_dir': 'hook_tensorboard/',
    })
```

然后，我们需要在 Estimator 中设置规则和调试器钩子，如下所示：

```python
from sagemaker.tensorflow import TensorFlow
estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       ...,
                       rules=rules,
                       debugger_hook_config=hook_config,
                       ...
)
```

## 分析训练任务

让我们配置一些 `ProfileRules` 来分析 CPU、GPU、网络和磁盘 I/O 指标，并为我们的训练任务生成 `ProfilerReport`。这里，我们在调试部分现有规则列表的基础上添加更多规则：

```python
from sagemaker.debugger import Rule
from sagemaker.debugger import rule_configs
from sagemaker.debugger import ProfilerRule

rules=[
    Rule.sagemaker(...),
    ProfilerRule.sagemaker(rule_configs.ProfilerReport()),
    ProfilerRule.sagemaker(rule_configs.BatchSize()),
    ProfilerRule.sagemaker(rule_configs.CPUBottleneck()),
    ProfilerRule.sagemaker(rule_configs.GPUMemoryIncrease()),
    ProfilerRule.sagemaker(rule_configs.IOBottleneck()),
    ProfilerRule.sagemaker(rule_configs.LoadBalancing()),
    ProfilerRule.sagemaker(rule_configs.LowGPUUtilization()),
    ProfilerRule.sagemaker(rule_configs.OverallSystemUsage()),
    ProfilerRule.sagemaker(rule_configs.StepOutlier())
]
```

然后，我们需要创建一个 `ProfilerConfig` 并将其传递给我们的 Estimator，如下所示：

```python
from sagemaker.debugger import ProfilerConfig, FrameworkProfile

profiler_config = ProfilerConfig(
    system_monitor_interval_millis=500,
    framework_profile_params=FrameworkProfile(
        local_path="/opt/ml/output/profiler/",
        start_step=5,
        num_steps=10)
)

from sagemaker.tensorflow import TensorFlow

estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       ...,
                       py_version='<PYTHON_VERSION>',
                       framework_version='<TENSORFLOW_VERSION>',
                       hyperparameters={...},
                       rules=rules,
                       debugger_hook_config=hook_config,
                       profiler_config=profiler_config,
                       ...
)
```

图 7-29 显示了 SageMaker Debugger 在训练运行期间生成的分析报告。该报告包括一个建议，即增加批处理大小以提高 GPU 利用率、加快训练任务速度并降低成本。

## 解释和说明模型预测

我们还可以使用 SageMaker Debugger 在训练过程中跟踪梯度、层和权重。我们将用它来监控模型训练期间的 BERT 注意力机制。通过理解模型是如何学习的，我们可以更好地识别模型偏差，并可能解释模型预测。为此，我们需要捕获张量，包括注意力分数、查询向量和键向量，作为 SageMaker Debugger 的“集合”。然后，这些信息可用于绘制注意力头以及查询和键向量中的单个神经元。让我们创建 `DebuggerHookConfig` 和一个 `CollectionConfig`，使用正则表达式在训练期间的特定间隔捕获注意力张量：

```python
debugger_hook_config = DebuggerHookConfig(
    s3_output_path=s3_bucket_for_tensors,
    collection_configs=[
        CollectionConfig(
            name="all",
            parameters={
                "include_regex":
                    ".*multiheadattentioncell0_output_1|.*key_output|.*query_output",
                "train.save_steps": "0",
            }
        )
    ]
)
```

我们还在训练脚本的验证循环中添加以下几行代码，以记录输入令牌的字符串表示形式：

```python
if hook.get_collections()['all'].save_config \
        .should_save_step(modes.EVAL, hook.mode_steps[modes.EVAL]):

    hook._write_raw_tensor_simple("input_tokens", input_tokens)
```

为了可视化结果，我们创建一个指向捕获的张量的试验：

```python
from smdebug.trials import create_trial
trial = create_trial(path)
```

我们将使用一个脚本，该脚本使用交互式可视化库 Bokeh 来绘制注意力头：

```python
from utils import attention_head_view, neuron_view
from ipywidgets import interactive
```

让我们获取注意力分数的张量名称：

```python
tensor_names = []

for tname in sorted(trial.tensor_names(regex='.*multiheadattentioncell0_output_1')):
    tensor_names.append(tname)
```

由于我们使用的是具有 12 个注意力头的 BERT 模型，张量名称应与此类似：

```python
['bertencoder0_transformer0_multiheadattentioncell0_output_1',
 'bertencoder0_transformer10_multiheadattentioncell0_output_1',
 'bertencoder0_transformer11_multiheadattentioncell0_output_1',
 'bertencoder0_transformer1_multiheadattentioncell0_output_1',
 'bertencoder0_transformer2_multiheadattentioncell0_output_1',
 'bertencoder0_transformer3_multiheadattentioncell0_output_1',
 'bertencoder0_transformer4_multiheadattentioncell0_output_1',
 'bertencoder0_transformer5_multiheadattentioncell0_output_1',
 'bertencoder0_transformer6_multiheadattentioncell0_output_1',
 'bertencoder0_transformer7_multiheadattentioncell0_output_1',
 'bertencoder0_transformer8_multiheadattentioncell0_output_1',
 'bertencoder0_transformer9_multiheadattentioncell0_output_1']
```

接下来，我们遍历可用的张量并检索张量值：

```python
steps = trial.steps(modes.EVAL)
tensors = {}

for step in steps:
    print("Reading tensors from step", step)
    for tname in tensor_names:
        if tname not in tensors:
            tensors[tname] = {}
        tensors[tname][step] = trial.tensor(tname).value(step, modes.EVAL)
num_heads = tensors[tname][step].shape[1]
```

接下来，我们检索查询和键输出张量的名称：

```python
layers = []
layer_names = {}

for index, (key, query) in enumerate(
        zip(trial.tensor_names(regex='.*key_output_'),
            trial.tensor_names(regex='.*query_output_'))):

    layers.append([key, query])
    layer_names[key.split('_')[1]] = index
```

我们还检索输入令牌的字符串表示形式：

```python
input_tokens = trial.tensor('input_tokens').value(0, modes.EVAL)
```

现在我们已准备好绘制注意力头，以显示不同令牌之间的注意力分数。线条越粗，分数越高。让我们使用以下代码绘制前 20 个令牌，总结在图 7-30 中：

```python
n_tokens = 20
view = attention_head_view.AttentionHeadView(input_tokens,
                                            tensors,
                                            step=trial.steps(modes.EVAL)[0],
                                            layer='bertencoder0_transformer0_multiheadattentioncell0_output_1',
                                            n_tokens=n_tokens)
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_273_0.png)

图 7-30. 前 20 个令牌的注意力头视图。来源：“Visualizing Attention in Transformer-Based Language Representation Models”。

接下来，我们检索查询和键向量张量：

```python
queries = {}
steps = trial.steps(modes.EVAL)

for step in steps:
    print("Reading tensors from step", step)

    for tname in trial.tensor_names(regex='.*query_output'):
        query = trial.tensor(tname).value(step, modes.EVAL)
        query = query.reshape((query.shape[0], query.shape[1], num_heads, -1))
        query = query.transpose(0, 2, 1, 3)
        if tname not in queries:
            queries[tname] = {}
        queries[tname][step] = query

keys = {}
steps = trial.steps(modes.EVAL)

for step in steps:
    print("Reading tensors from step", step)

    for tname in trial.tensor_names(regex='.*key_output'):
        key = trial.tensor(tname).value(step, modes.EVAL)
        key = key.reshape((key.shape[0], key.shape[1], num_heads, -1))
        key = key.transpose(0, 2, 1, 3)
        if tname not in keys:
            keys[tname] = {}
        keys[tname][step] = key
```

有了张量值，我们就可以绘制详细的神经元视图：

```python
view = neuron_view.NeuronView(input_tokens,
                            keys=keys,
                            queries=queries,
                            layers=layers,
                            step=trial.steps(modes.EVAL)[0],
                            n_tokens=n_tokens,
                            layer_names=layer_names)
```

生成的可视化结果如图 7-31 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_274_0.png)

在此可视化中，颜色越深，表示神经元对注意力分数的影响越大。

如前所述，BERT 注意力的可视化有助于识别模型预测错误的根本原因。目前业界对于注意力是否可用于模型可解释性存在激烈争论。一种更流行的模型可解释性方法是基于梯度的工具包，它们生成显著性图，例如 AllenNLP Interpret。显著性图可以识别哪些输入令牌对模型预测的影响最大，这可能是 NLP 模型可解释性更直接的方法。让我们使用 AllenNLP 演示网站，在预测以下评论文本的情感时创建一个显著性图：“a very well-made, funny and entertaining picture.” 图 7-32 显示了导致“正面”预测的前 10 个最重要的词。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_275_0.png)

图 7-32. 使用 AllenNLP Interpret 可视化情感分析预测中前 10 个最重要的词。

我们可以通过使用 `pip install allennlp` 安装 AllenNLP，将 AllenNLP 显著性图集成到我们的 Python 应用程序中。在下面的代码中，我们正在计算积分梯度，这是衡量每个令牌对预测影响程度的一种指标。我们特别使用了一种名为 RoBERTa 的 BERT 变体，但 AllenNLP 支持许多 BERT 变体：

```python
from pprint import pprint
from allennlp.predictors.predictor import Predictor
from allennlp.interpret.saliency_interpreters import IntegratedGradient

predictor = Predictor.from_path(
    "https://.../allennlp-public-models/sst-roberta-large-2020.06.08.tar.gz"
)

integrated_gradient_interpreter = IntegratedGradient(predictor)

sentence = "a very well-made, funny and entertaining picture."

integrated_gradient_interpretation = \
    integrated_gradient_interpreter.saliency_interpret_from_json(inputs)

pprint(integrated_gradient_interpretation)
```

输出如下所示：

```python
{'instance_1': {'grad_input_1': [0.10338538634781776,
                                  0.19893729477254535,
                                  0.008472852427212439,
                                  0.0005615125409780962,
                                  0.01615882936970941,
                                  0.19841675479930443,
                                  0.06983715792756516,
                                  0.02557800239689324,
                                  0.06044705677145928,
                                  0.16507210055696683,
                                  0.1531329783765724]}}
```

## 检测模型偏差并解释预测

即使使用无偏见的数据集，仍然有可能训练出有偏见的模型。这听起来令人惊讶，但某些超参数可能对输入特征的某些方面比对同一特征的其他方面更有利。此外，当使用有偏见的预训练模型进行微调时，我们应该小心。例如，BERT 由于其训练数据的类型而存在偏见。由于模型从上下文中学习的能力，BERT 会吸收维基百科训练数据的统计特性，包括任何表达的偏见和社会刻板印象。正如我们努力减少社会中的偏见和刻板印象一样，我们也应该实施机制来检测并阻止这种偏见传播到我们的模型中。

SageMaker Clarify 帮助我们在机器学习管道的每个步骤中检测偏差并评估模型公平性。我们在第 5 章中看到了如何使用 SageMaker Clarify 来检测数据集中的偏差和类别不平衡。我们现在使用 SageMaker Clarify 来分析我们训练好的模型。

对于训练后偏差分析，SageMaker Clarify 与 SageMaker Experiments 集成。SageMaker Clarify 将检查训练数据、标签和模型预测，并运行一组算法来计算常见的数据和模型偏差指标。我们还可以使用 SageMaker Clarify 通过分析特征重要性来解释模型预测。

## 使用 SageMaker Clarify 处理作业检测偏差

与训练前偏差分析类似，我们可以将 SageMaker Clarify 作为处理作业运行，以计算训练后数据和模型偏差指标。计算训练后偏差指标确实需要一个训练好的模型，因为分析现在包括数据、标签和模型预测。我们在 ModelConfig 中定义我们的训练模型并在 `ModelPredictedLabelConfig` 中指定模型预测格式。SageMaker Clarify 通过将模型预测与训练数据中的标签进行比较，针对所选方面执行训练后偏差分析。

提供的训练数据必须与模型预期的推理输入加上标签列相匹配。我们选择仅使用 `review_body` 作为单一输入特征来训练模型。然而，在本示例中，我们添加了 `product_category` 作为第二个特征并重新训练了模型。我们使用 `product_category` 作为方面，来分析礼品卡、数字软件和数字视频游戏之间的偏差和不平衡：

```python
from sagemaker import clarify

clarify_processor = clarify.SageMakerClarifyProcessor(
    role=role,
    instance_count=1,
    instance_type='ml.c5.2xlarge',
    sagemaker_session=sess)

bias_report_output_path = 's3://{}/clarify'.format(bucket)

data_config = clarify.DataConfig(
    s3_data_input_path=train_dataset_s3_uri,
    s3_output_path=bias_report_output_path,
    label='star_rating',
    headers=['product_category', 'review_body'],
    dataset_type='text/csv')

bias_config = clarify.BiasConfig(
    label_values_or_threshold=[5,4],
    facet_name='product_category',
    facet_values_or_threshold=['Gift Card'],
    group_name='product_category')
```

在 `ModelConfig` 中，我们定义了训练好的模型，并指定了 SageMaker Clarify 创建的影子端点的实例类型和数量：

```python
model_config = clarify.ModelConfig(
    model_name=model_name,
    instance_type='ml.m5.4xlarge',
    instance_count=1,
    content_type='text/csv',
    accept_type='application/jsonlines')
```

`ModelPredictedLabelConfig` 定义了如何解析和读取模型预测。我们可以指定 `label`、`probability`、`probability_threshold` 和 `label_headers`。如果我们的模型返回类似 `{"predicted_label": 5}` 的 JSON 输出，我们可以通过设置 `label='predicted_label'` 来解析预测结果。如果模型输出与训练数据提供的标签类型和格式匹配，我们可以直接保持原样：

```python
predictions_config = clarify.ModelPredictedLabelConfig(label='predicted_label')

clarify_processor.run_post_training_bias(
    data_config=data_config,
    data_bias_config=bias_config,
    model_config=model_config,
    model_predicted_label_config=predictions_config,
    methods=['DPPL', 'DI', 'DCA', 'DCR', 'RD',
            'DAR', 'DRR', 'AD', 'CDDPL', 'TE'],
    wait=True)
```

在 `methods` 中，我们可以选择要计算哪些训练后偏差指标。

在我们的示例中，我们可以分析模型是否对某个特定产品类别（方面）值（例如数字软件）比对另一个方面值（例如礼品卡）预测出更多的负面星级评分。其中一个对应的偏差指标是条件拒绝差异（DCR），它比较每个方面（product_category）在负面分类（拒绝）中的标签与预测标签。在这种情况下，我们可以将 `star_rating==5` 和 `star_rating==4` 定义为正面结果，其他类别定义为负面结果。

> 训练后指标包括预测标签中正例比例差异、不同影响、条件接受差异、条件拒绝差异、召回率差异、接受率差异、拒绝率差异、准确率差异、处理平等性、预测标签中的条件人口统计差异以及反事实翻转测试。

SageMaker Clarify 通过验证提供的配置输入和输出参数来启动训练后偏差分析。然后，SageMaker Clarify 创建一个临时的影子 SageMaker 模型端点并部署训练好的模型。处理作业随后计算定义的偏差指标。表 7-1 显示了我们模型的计算出的训练后偏差指标。作业完成后，SageMaker Clarify 生成输出文件并删除影子端点。

表 7-1. 训练后偏差指标分析结果

| 名称 | 描述 | 值 |
|---|---|---|
| AD | 准确率差异 (AD) | -0.25 |
| CDDPL | 预测标签中的条件人口统计差异 (CDDPL) | -0.333333 |
| DAR | 接受率差异 (DAR) | -0.444444 |
| DCA | 条件接受差异 (DCA) | -0.333333 |
| DCR | 条件拒绝差异 (DCR) | -1.27273 |
| DI | 不同影响 (DI) | 2.222222 |
| DPPL | 预测标签中正例比例差异 (DPPL) | -0.55 |
| DRR | 拒绝率差异 (DRR) | -0.909091 |
| RD | 召回率差异 (RD) | -0.166667 |
| TE | 处理平等性 (TE) | -0.25 |

此外，SageMaker Clarify 生成包含偏差指标的 *analysis.json* 和用于可视化偏差指标并与同事分享的 *report.ipynb*。处理作业还会生成一个偏差基线，我们将使用它与 SageMaker Model Monitor 一起检测实时模型端点上的偏差漂移。我们将在第 9 章更详细地描述这一点。

## 使用 SageMaker Clarify 和 SHAP 进行特征归因和重要性分析

SageMaker Clarify 还支持 SHAP，这是一种源自博弈论并应用于机器学习内容的概念，用于确定每个特征对模型预测的贡献。我们可以使用此信息来选择特征或创建新的特征组合。以下是使用 SageMaker Clarify 处理作业执行特征归因和模型可解释性的代码：

```python
from sagemaker import clarify

shap_config = clarify.SHAPConfig(
    baseline=[shap_dataset.iloc[0].values.tolist()],
    num_samples=15,
    agg_method='mean_abs')

explainability_output_path = 's3://{}/clarify'.format(bucket)

explainability_data_config = clarify.DataConfig(
    s3_data_input_path=train_dataset_s3_uri,
    s3_output_path=explainability_output_path,
    label='star_rating',
    headers=['product_category', 'review_body'],
    dataset_type='text/csv')

clarify_processor.run_explainability(
    data_config=explainability_data_config,
    model_config=model_config,
    model_score='predicted_label',
    explainability_config=shap_config)
```

除了 *analysis.json* 和 *report.ipynb*，处理作业还会生成 *explanations_shap/out.csv*，其中包含数据集中每个特征和预测标签的 SHAP 值。以下是 *analysis.json* 中关于特征归因和解释的相关片段：

```json
"explanations": {
    "kernel_shap": {
        "star_rating": {
            "global_shap_values": {
                "product_category": 0.04999999999999998,
                "review_body": 1.3833333333333333
            },
            "expected_value": 2.0
        }
    }
}
```

我们还可以在 SageMaker Studio 中看到每个特征的聚合 SHAP 值的可视化，如图 7-33 所示。这代表了每个特征对预测的重要性。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_280_0.png)

处理作业还会生成一个可解释性基线，我们将使用它与 SageMaker Model Monitor 一起检测实时模型端点上的特征归因和模型可解释性漂移。我们将在第 9 章更详细地描述这一点。

## BERT 的更多训练选项

虽然本书使用了大量的 TensorFlow 示例，但 SageMaker 支持其他流行的 AI 和机器学习框架，包括 PyTorch 和 Apache MXNet，我们将在接下来的几节中讨论。我们还将演示如何使用 AWS 的开源 Deep Java Library 用 Java 训练深度学习模型。这对于希望将深度学习集成到基于 Java 的应用程序中的企业非常有用。

## 将 TensorFlow BERT 模型转换为 PyTorch

在某些情况下，我们可能希望尝试不同的框架，以查看是否能获得更好的训练或推理性能。由于我们使用的是流行的 Transformers 库来处理 BERT，我们只需几行代码即可将模型从 TensorFlow 转换为 PyTorch：

```python
# 导入 DistilBert 的 PyTorch 版本（不带 TF 前缀）
from transformers import DistilBertForSequenceClassification

# 使用 from_tf=True 将模型从 TensorFlow 加载到 PyTorch
loaded_pytorch_model = \
    DistilBertForSequenceClassification.from_pretrained(
        tensorflow_model_path, from_tf=True)

# 将模型保存为 PyTorch 格式
loaded_pytorch_model.save_pretrained(pytorch_models_dir)
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_281_0.png)

我们也可以将 PyTorch 模型转换为 TensorFlow。这是 Transformers 库的一个特性，不适用于非 Transformers 的 PyTorch 和 TensorFlow 模型。

转换模型后，我们得到了与使用 TensorFlow 训练的相同模型的 PyTorch 版本——使用相同的权重。我们将在第 9 章使用 TorchServe 运行时部署这个 PyTorch 模型。TorchServe 由 AWS、Facebook 和 PyTorch 社区构建和优化，用于提供 PyTorch 模型预测并在 AWS 的弹性基础设施上进行扩展：

```python
print(loaded_pytorch_model)

### OUTPUT ###

DistilBertForSequenceClassification(
  (distilbert): DistilBertModel(
    (embeddings): Embeddings(
      (word_embeddings): Embedding(30522, 768, padding_idx=0)
      (position_embeddings): Embedding(512, 768)
      (LayerNorm): LayerNorm((768,), eps=1e-12, elementwise_affine=True)
      (dropout): Dropout(p=0.1, inplace=False)
    )
    (transformer): Transformer(
      (layer): ModuleList(
        (0): TransformerBlock(
          (attention): MultiHeadSelfAttention(
            (dropout): Dropout(p=0.1, inplace=False)
            (q_lin): Linear(in_features=768, out_features=768, bias=True)
            (k_lin): Linear(in_features=768, out_features=768, bias=True)
            (v_lin): Linear(in_features=768, out_features=768, bias=True)
```

(out_lin): Linear(in_features=768, out_features=768, bias=True)
    )
    (sa_layer_norm): LayerNorm((768,), eps=1e-12, elementwise_affine=True)
    (ffn): FFN(
        (dropout): Dropout(p=0.1, inplace=False)
        (lin1): Linear(in_features=768, out_features=3072, bias=True)
        (lin2): Linear(in_features=3072, out_features=768, bias=True)
    )
    (output_layer_norm): LayerNorm((768,), eps=1e-12, elementwise_affine=True)
)
...
)
)
(pre_classifier): Linear(in_features=768, out_features=768, bias=True)
(classifier): Linear(in_features=768, out_features=5, bias=True)
...
)

## 使用 SageMaker 训练 PyTorch BERT 模型

PyTorch 是一个流行的深度学习框架，拥有来自 Facebook 和 AWS 等众多公司的庞大贡献者社区。SageMaker 原生支持 PyTorch，包括分布式模型训练、调试、性能分析、超参数调优和模型推理端点。以下是在 SageMaker 上训练 DistilBERT PyTorch 模型并将代码保存到 S3 以在第 9 章部署的代码片段。完整代码可在本书的 GitHub 仓库中找到：

```python
from sagemaker.pytorch import PyTorch

estimator = PyTorch(
    entry_point='train.py',
    source_dir='src',
    role=role,
    instance_count=train_instance_count,
    instance_type=train_instance_type,
    volume_size=train_volume_size,
    py_version='<PYTHON_VERSION>',
    framework_version='<PYTORCH_VERSION>',
    hyperparameters=hyperparameters,
    metric_definitions=metric_definitions,
    input_mode=input_mode,
    debugger_hook_config=debugger_hook_config
)

estimator.fit(inputs={'train': s3_input_train_data,
                     'validation': s3_input_validation_data,
                     'test': s3_input_test_data},
              experiment_config=experiment_config,
              wait=False)
```

以下是设置网络并训练模型的 Python `train.py` 脚本。请注意，我们使用的是 PyTorch 的 `DistilBertForSequenceClassification`，而不是 TensorFlow 的 `TFDistilBertForSequenceClassification`，后者使用 TF 前缀来区分实现：

```python
import torch
import torch.distributed as dist
import torch.nn as nn
import torch.optim as optim
import torch.utils.data

PRE_TRAINED_MODEL_NAME = 'distilbert-base-uncased'

tokenizer = DistilBertTokenizer.from_pretrained(
    PRE_TRAINED_MODEL_NAME)

config = DistilBertConfig.from_pretrained(PRE_TRAINED_MODEL_NAME,
    num_labels=len(CLASS_NAMES),
    id2label={0: 1, 1: 2, 2: 3, 3: 4, 4: 5},
    label2id={1: 0, 2: 1, 3: 2, 4: 3, 5: 4}
)
config.output_attentions=True

model = DistilBertForSequenceClassification.from_pretrained(
    PRE_TRAINED_MODEL_NAME, config=config)

device = torch.device('cuda' if use_cuda else 'cpu')
model.to(device)

ds_train = ReviewDataset(
    reviews=df_train.review_body.to_numpy(),
    targets=df_train.star_rating.to_numpy(),
    tokenizer=tokenizer,
    max_seq_len=max_seq_len
)

train_data_loader = DataLoader(
    ds_train,
    batch_size=batch_size,
    shuffle=True
)

loss_function = nn.CrossEntropyLoss()
optimizer = optim.Adam(params=model.parameters(), lr=args.lr)
for epoch in range(args.epochs):
    for i, (sent, label) in enumerate(train_data_loader):
        model.train()
        optimizer.zero_grad()
        sent = sent.squeeze(0)
        if torch.cuda.is_available():
            sent = sent.cuda()
            label = label.cuda()
        output = model(sent)[0]
        _, predicted = torch.max(output, 1)

        loss = loss_function(output, label)
        loss.backward()
        optimizer.step()
        ...
        torch.save(model.state_dict(), save_path)
```

## 使用 SageMaker 训练 Apache MXNet BERT 模型

MXNet 是另一个流行的深度学习框架，在 Amazon 和 AWS 内部被广泛用于许多不同的用例，包括需求预测、物流运输、基础设施资源优化、自然语言处理、计算机视觉、欺诈检测等等。SageMaker 原生支持 MXNet，包括分布式训练、调试、性能分析、超参数调优和模型推理端点。以下是使用 MXNet 训练 BERT 模型的代码：

```python
from sagemaker.mxnet import MXNet

estimator = MXNet(
    entry_point='train.py',
    source_dir='src',
    role=role,
    instance_count=train_instance_count,
    instance_type=train_instance_type,
    volume_size=train_volume_size,
    py_version='<PYTHON_VERSION>',
    framework_version='<MXNET_VERSION>',
    hyperparameters=hyperparameters,
    metric_definitions=metric_definitions,
    input_mode=input_mode,
    debugger_hook_config=debugger_hook_config
)

estimator.fit(inputs={'train': s3_input_train_data,
                      'validation': s3_input_validation_data,
                      'test': s3_input_test_data
                     },
              experiment_config=experiment_config,
              wait=False)
```

## 使用 PyTorch 和 AWS Deep Java Library 训练 BERT 模型

虽然 Python 和 C 是数据科学领域的主流语言，但在某些场景下，需要与自 1990 年代 Java 诞生以来编写的数十亿行 Java 代码进行集成。此外，许多大数据框架，如 Apache Hadoop、Spark 和 ElasticSearch，都是用 Java 实现的。以下是一系列代码片段，展示了如何使用 AWS Deep Learning Java 通过 Java 原生接口调用 TensorFlow、PyTorch 和 Apache MXNet 库，从而使用 PyTorch 训练 BERT 模型。这些示例源自 [Deep Java Library GitHub 仓库](https://github.com/awslabs/djl)。

首先，让我们定义大量的导入：

```java
import ai.djl.*;
import ai.djl.engine.Engine;
import ai.djl.basicdataset.CsvDataset;
import ai.djl.basicdataset.utils.DynamicBuffer;
import ai.djl.modality.nlp.SimpleVocabulary;
import ai.djl.modality.nlp.bert.BertFullTokenizer;
import ai.djl.ndarray.NDArray;
import ai.djl.ndarray.NDList;
import ai.djl.repository.zoo.*;
import ai.djl.training.*;
import ai.djl.training.dataset.Batch;
import ai.djl.training.dataset.RandomAccessDataset;
import ai.djl.training.evaluator.Accuracy;
import ai.djl.training.listener.CheckpointsTrainingListener;
import ai.djl.training.listener.TrainingListener;
```

接下来，我们定义一个 Java 类，将原始文本转换为 BERT 嵌入：

```java
final class BertFeaturizer implements CsvDataset.Featurizer {
    private final BertFullTokenizer tokenizer;
    private final int maxLength; // the cut-off length

    public BertFeaturizer(BertFullTokenizer tokenizer, int maxLength) {
        this.tokenizer = tokenizer;
        this.maxLength = maxLength;
    }

    @Override
    public void featurize(DynamicBuffer buf, String input) {
        SimpleVocabulary vocab = tokenizer.getVocabulary();
        // convert sentence to tokens (toLowerCase for uncased model)
        List<String> tokens = tokenizer.tokenize(input.toLowerCase());
        // trim the tokens to maxLength
        tokens = tokens.size() > maxLength ?
            tokens.subList(0, maxLength) : tokens;
        // BERT embedding convention "[CLS] Your Sentence [SEP]"
        buf.put(vocab.getIndex("[CLS]"));
        tokens.forEach(token -> buf.put(vocab.getIndex(token)));
        buf.put(vocab.getIndex("[SEP]"));
    }
}
```

让我们定义一个函数来获取我们的 Amazon Customer Reviews Dataset。在这个例子中，我们使用 Digital_Software 产品类别：

```java
CsvDataset getDataset(int batchSize, BertFullTokenizer tokenizer, int maxLength){
    String amazonReview =
        "https://s3.amazonaws.com/amazon-reviews-pds/tsv/amazon_reviews_us_Digital_Software_v1_00.tsv.gz";
    float paddingToken = tokenizer.getVocabulary().getIndex("[PAD]");
    return CsvDataset.builder()
        .optCsvUrl(amazonReview) // load from Url
        .setCsvFormat(CsvFormat.TDF.withQuote(null).withHeader())
        .setSampling(batchSize, true) // make sample size and random access
        .addFeature(
            new CsvDataset.Feature(
                "review_body", new BertFeaturizer(tokenizer,
                    maxLength)))
        .addLabel(
            new CsvDataset.Feature(
                "star_rating", (buf, data) ->
                    buf.put(Float.parseFloat(data) - 1.0f)))
        .optDataBatchifier(
            PaddingStackBatchifier.builder()
                .optIncludeValidLengths(false)
                .addPad(0, 0, (m) ->
                    m.ones(new Shape(1)).mul(paddingToken))
                .build())
        .build();
}
```

现在，我们从 Deep Java Library 模型库中获取一个预训练的 DistilBERT PyTorch 模型：

```java
String modelUrls =
    "https://resources.djl.ai/test-models/traced_distilbert_wikipedia_uncased.zip";

Criteria<NDList, NDList> criteria = Criteria.builder()
    .optApplication(Application.NLP.WORD_EMBEDDING)
    .setTypes(NDList.class, NDList.class)
    .optModelUrls(modelUrls)
    .optProgress(new ProgressBar())
    .build();
ZooModel<NDList, NDList> embedding = ModelZoo.loadModel(criteria);
```

让我们构建我们的模型，使用 Amazon Customer Reviews Dataset 对 DistilBERT 进行微调：

```java
Predictor<NDList, NDList> embedder = embedding.newPredictor();
Block classifier = new SequentialBlock()
    // text embedding layer
    .add(
        ndList -> {
            NDArray data = ndList.singletonOrThrow();
```

NDList inputs = new NDList();
long batchSize = data.getShape().get(0);
float maxLength = data.getShape().get(1);

if ("PyTorch".equals(Engine.getInstance().getEngineName())) {
    inputs.add(data.toType(DataType.INT64, false));
    inputs.add(data.getManager().full(data.getShape(), 1,
            DataType.INT64));
    inputs.add(data.getManager().arange(maxLength)
            .toType(DataType.INT64, false)
            .broadcast(data.getShape()));
} else {
    inputs.add(data);
    inputs.add(data.getManager().full(new Shape(batchSize),
            maxLength));
}
// 运行嵌入层
try {
    return embedder.predict(inputs);
} catch (TranslateException e) {
    throw new IllegalArgumentException("嵌入错误", e);
}
})
// 分类层
.add(Linear.builder().setUnits(768).build()) // 预分类器
.add(Activation::relu)
.add(Dropout.builder().optRate(0.2f).build())
.add(Linear.builder().setUnits(5).build()) // 5星评级
.addSingleton(nd -> nd.get(":,0")); // 取[CLS]作为头部
Model model = Model.newInstance("AmazonReviewRatingClassification");
model.setBlock(classifier);

最后，让我们将所有部分整合起来，将数据集转换为BERT嵌入，设置检查点回调监听器，并使用Java训练我们基于BERT的评论分类器！

```
// 准备词汇表
SimpleVocabulary vocabulary = SimpleVocabulary.builder()
        .optMinFrequency(1)
        .addFromTextFile(embedding.getArtifact("vocab.txt"))
        .optUnknownToken("[UNK]")
        .build();
// 准备数据集
int maxTokenLength = 64; // 截断的token长度
int batchSize = 128;

BertFullTokenizer tokenizer = new BertFullTokenizer(vocabulary, true);

CsvDataset amazonReviewDataset = getDataset(batchSize, tokenizer, maxTokenLength);

RandomAccessDataset[] datasets = amazonReviewDataset.randomSplit(0.9, 0.1);
RandomAccessDataset trainingSet = datasets[0];
RandomAccessDataset validationSet = datasets[1];

CheckpointsTrainingListener listener =
        new CheckpointsTrainingListener("build/model");
        listener.setSaveModelCallback(
            trainer -> {
                TrainingResult result = trainer.getTrainingResult();
                Model model = trainer.getModel();
                // 跟踪准确率和损失
                float accuracy = result.getValidateEvaluation("Accuracy");
                model.setProperty("Accuracy", String.format("%.5f", accuracy));
                model.setProperty("Loss", String.format("%.5f",
                        result.getValidateLoss()));
            });
DefaultTrainingConfig config =
        new DefaultTrainingConfig(Loss.softmaxCrossEntropyLoss())
                .addEvaluator(new Accuracy())
                .optDevices(Device.getDevices(1)) // 使用单GPU训练
                .addTrainingListeners(TrainingListener.Defaults.logging("build/model"))
                .addTrainingListeners(listener);

int epoch = 2;

Trainer trainer = model.newTrainer(config);
trainer.setMetrics(new Metrics());
Shape encoderInputShape = new Shape(batchSize, maxTokenLength);
// 使用合适的输入形状初始化训练器
trainer.initialize(encoderInputShape);
EasyTrain.fit(trainer, epoch, trainingSet, validationSet);
System.out.println(trainer.getTrainingResult());

model.save(Paths.get("build/model"), "amazon-review.param");
```

我们可以使用一个自定义的Translator类来运行一些样本预测，该类使用DistilBERT分词器将原始文本转换为BERT嵌入：

```
class MyTranslator implements Translator<String, Classifications> {

    private BertFullTokenizer tokenizer;
    private SimpleVocabulary vocab;
    private List<String> ranks;

    public MyTranslator(BertFullTokenizer tokenizer) {
        this.tokenizer = tokenizer;
        vocab = tokenizer.getVocabulary();
        ranks = Arrays.asList("1", "2", "3", "4", "5");
    }

    @Override
    public Batchifier getBatchifier() {return new StackBatchifier();}

    @Override
    public NDList processInput(TranslatorContext ctx, String input) {
        List<String> tokens = tokenizer.tokenize(input);
        float[] indices = new float[tokens.size() + 2];
        indices[0] = vocab.getIndex("[CLS]");
        for (int i = 0; i < tokens.size(); i++) {
            indices[i+1] = vocab.getIndex(tokens.get(i));
        }
        indices[indices.length - 1] = vocab.getIndex("[SEP]");
        return new NDList(ctx.getNDManager().create(indices));
    }

    @Override
    public Classifications processOutput(TranslatorContext ctx, NDList list)
    {
        return new Classifications(ranks, list.singletonOrThrow().softmax(0));
    }
}

String review = "It works great, but takes too long to update";
Predictor<String, Classifications> predictor =
        model.newPredictor(new MyTranslator(tokenizer));

System.out.println(predictor.predict(review));
```

### 输出

4

## 降低成本并提升性能

在本节中，我们将提供一些关于如何通过使用硬件和基础设施级别的优化（如降低精度和Spot实例）来提升性能和降低成本的技巧。此外，我们还将描述如何在训练作业停止改进时提前终止训练。

## 使用小型笔记本实例

作为最佳实践，我们应该在SageMaker处理、训练或批量转换作业中进行所有繁重的基于GPU的计算，而不是在我们的笔记本中进行。这有助于我们节省成本，因为我们可以为运行时间较长的笔记本实例使用更小的实例类型。如果我们发现自己为SageMaker笔记本使用了GPU实例类型，那么通过切换到更便宜的笔记本实例类型，并将基于GPU的计算移至SageMaker训练或处理作业中，我们很可能可以节省成本，这样我们只需为训练或处理作业期间的GPU付费。

## 在笔记本中本地测试模型训练脚本

我们可以在SageMaker训练作业中指定`instance_type='local'`，以便在SageMaker笔记本内部或我们的本地笔记本电脑上运行脚本。这使我们能够在启动完整的SageMaker训练作业之前，在笔记本中使用一小部分数据“本地”运行训练作业。如果我们在笔记本中运行，我们应该记住，我们受限于笔记本实例的内存和计算资源。因此，在笔记本实例内训练时，我们应仅使用较小的批处理大小，在训练数据集的一个子集上运行一到两个epoch。

## 使用SageMaker Debugger分析训练作业

分析器提供了关于训练作业瓶颈的宝贵见解，并提供了修复这些瓶颈的有用建议。很多时候，我们实际上并非受计算限制，而是受I/O限制。SageMaker Debugger通过实际数据帮助识别这些不太直观的瓶颈，从而帮助我们提高资源利用率、缩短训练时间并降低成本。在此示例中，SageMaker Debugger识别出一个CPU瓶颈，并建议我们添加更多数据加载器或启用更积极的数据预取：

```
CPUBottleneck - Issue Found
CPU bottlenecks can happen when data preprocessing is very compute intensive.
You should consider increasing the number of data-loader processes or apply
pre-fetching.
Number of times the rule triggered: 16
Number of violations: 8090
Number of datapoints: 62020
Rule parameters:
threshold: 50%
cpu_threshold: 90%
gpu_threshold: 10%
patience: 1000
```

SageMaker Debugger还建议使用更小的实例或增加批处理大小，因为我们的GPU利用率较低：

```
BatchSize - Issue Found
Run on a smaller instance type or increase batch size
Number of times the rule triggered: 4072
Number of violations: 4072
Number of datapoints: 62012
Rule parameters:
cpu_threshold_p95: 70%
gpu_threshold_p95: 70%
gpu_memory_threshold_p95: 70%
patience: 1000
window: 500
LowGPUUtilization - Issue Found
Check for bottlenecks, minimize blocking calls, change distributed training
strategy, increase batch-size.
Number of times the rule triggered: 4072
Number of violations: 4072
Number of datapoints: 62013
Rule parameters:
threshold_p95: 70%
threshold_p5: 10%
window: 500
patience: 1000
```

## 从预训练模型开始

微调像BERT这样的预训练模型可以为我们节省大量时间和金钱，因为它让我们避免了已经为我们完成的任务。在某些情况下，如果我们使用的领域与BERT等选项使用截然不同的语言模型，我们可能需要从头开始训练模型。然而，我们应该首先尝试这些预训练模型，看看它们能带我们走多远。

## 使用16位半精度和bfloat16

大多数模型使用完整的32位数值精度来存储参数和执行计算。直观地说，如果我们降低精度到16位或“降低”或“半”精度，我们不仅会将存储参数的占用空间减半，而且由于芯片可以在相同的32位硬件上执行两个16位计算，计算性能也会提高2倍。

另一种降低精度的16位浮点数bfloat16是float32的截断版本，它保留了float32的8位指数部分，但仅保留7位用于小数部分。请注意，bfloat不符合IEEE标准；然而，它在ARM、Intel、Google和Amazon的现代芯片中得到原生支持。图7-34显示了float16、float32和bfloat16的比较，包括用于表示指数和小数的位数。

然而，降低精度也有缺点。虽然在这个完美的世界中训练时间趋近于零，但准确性和数值稳定性也可能趋近于零。通过将数值精度降低到16位，我们的模型可能无法像32位模型那样学习得好。此外，由于模型只有16位来表示参数和梯度，我们可能会经历更频繁的梯度消失。因此，值变为0的机会比使用32位时高得多。bfloat16通过保留float32的8位指数的动态范围，降低了梯度消失的可能性。我们还可以使用损失缩放策略来减少梯度消失的可能性。

## 混合32位全精度与16位半精度

选择32位还是16位是另一个需要优化的超参数。某些算法和数据集可能对精度降低更为敏感。然而，存在一种折中方案，称为“混合”精度，它以32位“全精度”存储参数以维持数值稳定性，但使用16位“半精度”操作执行计算。理想情况下，半精度操作能带来2倍的速度提升，并使用一半的内存。然而，由于开销，实践中我们看到的改进并不理想。

TensorFlow和Keras在网络层级别提供原生的混合精度支持。在此，我们使用自动混合精度“策略”为所有层设置全局策略，允许框架决定哪些层和操作应使用16位半精度：

```python
import tf.keras.mixed_precision.Policy

policy = mixed_precision.Policy('mixed_float16')
mixed_precision.set_policy(policy)
```

这实际上相当于模型训练的“涡轮增压按钮”；然而，我们应像对待任何其他超参数一样对待它，并针对我们特定的数据集和算法进行调优。

## 量化

在未来的模型部署章节中，我们将描述如何在训练后将模型的精度从32位降低到16位，以减小模型大小并加速计算。量化过程使用统计方法——植根于音频信号处理——来保留参数值的动态范围。虽然不是必需的，但我们可以修改训练脚本以使其“量化感知”，并为训练后量化做好准备。这有助于在量化后保持模型精度。

## 使用训练优化硬件

AWS Trainium是一款训练优化芯片，旨在加速流行深度学习框架（包括TensorFlow、PyTorch和Apache MXNet）的模型训练工作负载。AWS Trainium使用AWS Neuron SDK，并支持将32位全精度浮点数自动转换为16位bfloat，以提高吞吐量并降低成本。

## Spot实例与检查点

如果我们使用的算法支持检查点功能，例如TensorFlow、PyTorch和Apache MXNet，我们可以将Spot实例与SageMaker训练任务结合使用以节省成本。Spot实例比按需实例更便宜。要使用Spot实例进行训练，我们在估算器中指定`use_spot_instances=True`，如下所示：

```python
checkpoint_s3_uri = 's3://<BUCKET>/<CHECKPOINT_PREFIX/'

estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src'
                       use_spot_instances=True,
                       max_wait=120, # seconds,
                       checkpoint_s3_uri=checkpoint_s3_uri,
                       ...
```

Spot实例可能在训练任务运行时被终止。使用`max_wait`参数，SageMaker将等待`max_wait`秒，以便新的Spot实例替换先前被终止的Spot实例。超过`max_wait`秒后，任务将结束。最新的检查点将用于从Spot实例被终止的时间点恢复训练。

图7-35展示了一个示例，其中在时间0替换了一个Spot实例，在时间1替换了三个Spot实例。然而，替换节奏由Spot实例的供需关系驱动，且难以预测。使用检查点的单实例训练任务也可以从Spot实例节省中受益。

然后，我们的脚本利用提供的检查点位置，使用Keras ModelCheckpoint保存检查点，如下所示：

```python
checkpoint_path = '/opt/ml/checkpoints'

checkpoint_callback = ModelCheckpoint(
    filepath=os.path.join(checkpoint_path, 'tf_model_{epoch:05d}.h5'),
    save_weights_only=False,
    verbose=1,
    monitor='val_accuracy')

callbacks.append(checkpoint_callback)
```

要加载模型，我们的脚本使用检查点位置加载模型，如下所示：

```python
def load_checkpoint_model(checkpoint_path):
    import glob
    import os

    glob_pattern = os.path.join(checkpoint_path, '*.h5')
    print('glob pattern {}'.format(glob_pattern))

    list_of_checkpoint_files = glob.glob(glob_pattern)
    print('List of checkpoint files {}'.format(list_of_checkpoint_files))

    latest_checkpoint_file = max(list_of_checkpoint_files)
    loaded_model = TFDistilBertForSequenceClassification.from_pretrained(
        latest_checkpoint_file,
        config=config)

    if os.listdir(checkpoint_path):
        model = load_checkpoint_model(checkpoint_path)
```

## SageMaker Debugger中的早停规则

SageMaker Debugger支持多种内置操作，当规则触发时执行。例如，StopTraining()操作通过在目标指标（例如准确率）趋于平稳且不再随额外训练而改善时停止训练任务来降低成本。平稳期由过拟合等规则检测。我们根据给定时间或步数内的相对变化来配置规则。例如，如果我们的准确率在一千步内没有提高1%，我们希望停止训练任务并节省一些资金。

StopTraining()操作将在规则触发时突然结束训练任务。与使用Spot实例类似，我们应该使用检查点，特别是任务被提前停止之前的最后一个检查点。

## 总结

在本章中，我们使用TensorFlow 2.x中的Keras API、BERT和Amazon SageMaker训练了我们的第一个模型。我们深入探讨了SageMaker基础设施、模型开发SDK和SageMaker训练任务。我们使用SageMaker训练了一个模型，描述了安全最佳实践，并探索了一些节省成本和提高性能的技巧。

我们还了解了BERT的Transformer神经网络架构如何通过使用双向方法学习语料库中单词的上下文表示，从而彻底改变了NLP和NLU领域。我们演示了如何微调预训练的BERT模型，为产品评论构建特定领域的文本分类器。这与上一代NLP模型（如Word2Vec、GloVe和ELMo）形成对比，后者要么（1）一次只在一个方向上学习，要么（2）丢弃原始模型并仅保留学习到的嵌入，要么（3）使用需要大量内存和计算的复杂循环神经网络（RNN）架构。

在第8章中，我们将使用不同的配置和超参数重新训练我们的模型，这个过程称为超参数优化或超参数调优。通过这个过程，我们将找到提供最高准确率的最佳模型和超参数组合。我们将进一步优化模型，以利用目标部署硬件（如NVIDIA GPU或AWS Inferentia芯片）提供的硬件优化。在第9章中，我们将在生产环境中部署和监控我们的模型。在第10章中，我们使用SageMaker Pipelines、AWS Step Functions、Apache Airflow、Kubeflow和其他开源选项为我们的模型构建端到端管道。

# 第8章

# 大规模训练和优化模型

彼得·德鲁克，杰夫·贝佐斯最喜欢的商业战略家之一，曾说过：“如果你无法衡量它，你就无法改进它。”这句话抓住了本章的精髓，本章专注于衡量、优化和改进我们的预测模型。

在上一章中，我们使用Amazon SageMaker用一组超参数训练了一个单一模型。我们还演示了如何微调预训练的BERT模型，以构建一个评论文本分类器模型，用于预测来自社交渠道、合作伙伴网站等野生环境中的产品评论情感。

在本章中，我们将使用SageMaker Experiments来大规模地衡量、跟踪、比较和改进我们的模型。我们还将使用SageMaker Hyper-Parameter Tuning为我们的特定算法和数据集选择最佳超参数。我们还将展示如何使用各种通信策略和分布式文件系统进行分布式训练。最后，我们将提供一些关于如何使用SageMaker Autopilot的超参数选择算法、SageMaker到S3的优化管道以及AWS的增强网络硬件来降低成本和提高性能的技巧。

## 自动寻找最佳模型超参数

现在我们了解了如何跟踪和比较模型训练运行，我们可以使用一个称为超参数调优（HPT）或超参数优化（HPO）的可扩展过程，自动为我们的数据集和算法找到最佳超参数。SageMaker原生支持HPT任务。这些调优任务是SageMaker Autopilot的构建块，在第3章中讨论过。

我们已经了解到，超参数控制着我们的机器学习算法在模型训练期间*如何*学习模型参数。在调整超参数时，我们需要定义一个优化目标，例如模型

## 设置超参数范围

让我们使用 SageMaker HPT 来为上一章中基于 BERT 的评论分类器寻找最佳超参数。首先，让我们创建一个优化实验跟踪器并将其与我们的实验关联起来：

```python
from smexperiments.tracker import Tracker

tracker_optimize = Tracker.create(display_name='optimize-1',
                                  sagemaker_boto_client=sm)

optimize_trial_component_name = \
    tracker_optimize.trial_component.trial_component_name

trial.add_trial_component(tracker_optimize.trial_component)
```

为了保持示例简单并避免试验运行的组合爆炸，我们将冻结大多数超参数，并仅针对此次特定的优化运行探索有限的参数集。在资源无限、预算充足的完美世界中，我们会探索超参数的每一种组合。目前，我们将手动选择以下部分超参数，并在我们的 HPO 运行中探索其余部分：

```
epochs=500
epsilon=0.00000001
train_batch_size=128
validation_batch_size=128
test_batch_size=128
train_steps_per_epoch=100
validation_steps=100
test_steps=100
use_xla=True
use_amp=True
freeze_bert_layer=True
```

接下来，让我们设置我们希望探索的超参数范围。我们基于直觉、领域知识和算法文档来选择这些超参数。我们可能也会发现研究论文很有用——或者社区中其他先前的工作。在机器学习和预测分析的这个生命周期阶段，我们几乎总能找到关于我们试图解决的问题的相关信息。

如果我们仍然找不到合适的起点，我们应该以对数方式（而非线性方式）探索范围，以帮助获得超参数的量级概念。例如，如果我们的最佳超参数在数量级上相差甚远，达到数千，那么探索集合 [1, 2, 3, 4] 就没有意义。

SageMaker Autopilot 是另一种为我们的问题和数据集确定基线超参数集的方法。SageMaker Autopilot 的超参数选择过程已在亚马逊内部针对广泛的数据集、算法和用例，通过数千小时的训练任务进行了优化。

SageMaker HPT 支持三种类型的参数范围：分类、连续和整数。分类用于离散值集合（例如，product_category）。连续用于浮点数，整数用于整数。我们还可以为每种超参数范围类型指定缩放类型。缩放类型可以设置为 Linear、Logarithmic、ReverseLogarithmic 或 Auto，后者允许 SageMaker 自行决定。某些超参数更适合某些缩放类型。在这里，我们指定 SageMaker 调优任务应使用线性缩放在给定范围内探索连续超参数 learning_rate：

```python
from sagemaker.tuner import ContinuousParameter

hyperparameter_ranges = {
    'learning_rate': ContinuousParameter(0.00001, 0.00005,
                                        scaling_type='Linear'),
}
```

> 如果我们没有合适的范围来探索特定的超参数——即使在研究了其他解决类似问题的算法之后——我们可以从该超参数的对数缩放类型开始，然后缩小范围，随后使用线性缩放类型进行线性探索。

最后，我们需要定义 HPT 任务试图优化的目标指标——在我们的例子中是验证准确率。请记住，我们需要提供正则表达式（regex）以从 SageMaker 容器日志中提取指标。我们选择也收集训练损失、训练准确率和验证损失以供参考：

```python
objective_metric_name = 'validation:accuracy'

metrics_definitions = [
    {'Name': 'train:loss', 'Regex': 'loss: ([0-9\.]+)'},
    {'Name': 'train:accuracy', 'Regex': 'accuracy: ([0-9\.]+)'},
    {'Name': 'validation:loss', 'Regex': 'val_loss: ([0-9\.]+)'},
    {'Name': 'validation:accuracy', 'Regex': 'val_accuracy: ([0-9\.]+)'}]
```

## 运行超参数调优任务

我们首先像上一章一样创建 TensorFlow 估算器。请注意，在这种情况下我们没有指定 learning_rate 超参数。我们稍后会将其作为超参数范围传递给 HyperparameterTuner：

```python
from sagemaker.tensorflow import TensorFlow

hyperparameters={'epochs': epochs,
                'epsilon': epsilon,
                'train_batch_size': train_batch_size,
                'validation_batch_size': validation_batch_size,
                'test_batch_size': test_batch_size,
                'train_steps_per_epoch': train_steps_per_epoch,
                'validation_steps': validation_steps,
                'test_steps': test_steps,
                'use_xla': use_xla,
                'use_amp': use_amp,
                'max_seq_length': max_seq_length,
                'freeze_bert_layer': freeze_bert_layer,
}

estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       role=role,
                       instance_count=train_instance_count,
                       instance_type=train_instance_type,
                       py_version='<PYTHON_VERSION>',
                       framework_version='<TENSORFLOW_VERSION>',
                       hyperparameters=hyper_parameters,
                       metric_definitions=metrics_definitions,
                       )
```

接下来，我们可以通过传递 TensorFlow 估算器、超参数范围、目标指标、调优策略、并行/总运行任务数以及早停策略来创建我们的 HPT 任务。SageMaker 将使用给定的优化策略（即“贝叶斯”或“随机”）来探索给定范围内的值：

```python
objective_metric_name = 'validation:accuracy'

tuner = HyperparameterTuner(
    estimator=estimator,
    objective_type='Maximize',
    objective_metric_name=objective_metric_name,
    hyperparameter_ranges=hyperparameter_ranges,
    metric_definitions=metrics_definitions,
    max_jobs=100,
    max_parallel_jobs=10,
    strategy='Bayesian',
    early_stopping_type='Auto'
)
```

在这个例子中，我们使用贝叶斯优化策略，10 个任务并行运行，总共 100 个。通过一次只运行 10 个，我们给贝叶斯策略一个从先前运行中学习的机会。换句话说，如果我们并行运行所有 100 个，贝叶斯策略就无法利用先前信息来在给定范围内选择更好的值。

通过将 `early_stopping_type` 设置为 Auto，SageMaker 将在调优任务无法改进目标指标时停止该任务。这有助于节省时间，减少对训练数据集过拟合的可能性，并降低调优任务的总体成本。

让我们通过调用 `tuner.fit()` 并使用训练、验证和测试数据集划分来启动调优任务：

```
s3_input_train_data = TrainingInput(s3_data=processed_train_data_s3_uri,
                  distribution='ShardedByS3Key')

s3_input_validation_data = TrainingInput(s3_data=processed_validation_data_s3_uri,
                  distribution='ShardedByS3Key')

s3_input_test_data = TrainingInput(s3_data=processed_test_data_s3_uri,
                  distribution='ShardedByS3Key')

tuner.fit(inputs={'train': s3_input_train_data,
                  'validation': s3_input_validation_data,
                  'test': s3_input_test_data
                 },
          include_cls_metadata=False)
```

## 分析调优任务的最佳超参数

以下是确定最佳超参数的调优任务结果。此次调优任务的最佳候选模型最终训练准确率为 0.9416，高于第 7 章使用一组手动选择的超参数值得到的 0.9394 的准确率：

```
from sagemaker.analytics import HyperparameterTuningJobAnalytics

hp_results = HyperparameterTuningJobAnalytics(
    sagemaker_session=sess,
    hyperparameter_tuning_job_name=tuning_job_name
)

df_results = hp_results.dataframe()
df_results
```

| freeze_bert_layer | learning_rate | train_batch_size | TrainingJob Name | TrainingJob Status | FinalObjectiveValue | TrainingElapsed TimeSeconds |
|---|---|---|---|---|---|---|
| "False" | 0.000017 | "128" | tensorflow-training-210109-0222-003-cf95cdaa | Completed | 0.9416 | 11245.0 |
| ... | | | | | | |
| "False" | 0.000042 | "128" | tensorflow-training-210109-0222-004-48da4bab | Stopped | 0.8056 | 693.0 |

根据此次调优任务的结果，最佳超参数组合是 `learning_rate` 0.000017、`train_batch_size` 128 和 `freeze_bert_layer` False。SageMaker 提前停止了一个任务，因为其超参数组合未能改进训练准确率目标指标。这是 SageMaker 通过智能地提前停止未对业务目标产生价值的任务来为我们节省资金的一个例子。

## 展示 SageMaker 调优任务的实验谱系

一旦超参数调优任务完成，我们可以直接在笔记本中或通过 SageMaker Studio 分析结果。

首先，让我们更新实验谱系，以包含我们的超参数调优任务找到的最佳超参数和目标指标：

```
best_learning_rate = df_results.sort_values('FinalObjectiveValue',
    ascending=0).head(1)['learning_rate']

tracker_optimize.log_parameters({
    'learning_rate': best_learning_rate
})

best_accuracy = df_results.sort_values('FinalObjectiveValue',
    ascending=0).head(1)['FinalObjectiveValue']

tracker_optimize.log_metrics({
    'train:accuracy': best_accuracy
})

tracker_optimize.trial_component.save()
```

现在，让我们总结到目前为止的实验谱系。在第 9 章中，我们将部署模型并进一步扩展我们的实验谱系以包含模型部署。然后，我们将在第 10 章中将所有内容整合到一个具有完整谱系跟踪的端到端管道中：

```
from sagemaker.analytics import ExperimentAnalytics

lineage_table = ExperimentAnalytics(
    sagemaker_session=sess,
    experiment_name=experiment_name,
    metric_names=['train:accuracy'],
    sort_by="CreationTime",
    sort_order="Ascending",
)

lineage_table.dataframe()
```

| TrialComponentName | DisplayName | max_seq_length | learning_rate | train_accuracy | ... |
|---|---|---|---|---|---|
| TrialComponent-2021-01-09-062410-pxuy | prepare | 64.0 | NaN | NaN | ... |
| tensorflow-training-2021-01-09-06-24-12-989 | train | 64.0 | 0.00001 | 0.9394 | ... |
| TrialComponent-2020-06-12-193933-bowu | optimize-1 | 64.0 | 0.000017 | 0.9416 | ... |

在此示例中，我们优化了 TensorFlow BERT 分类器层的超参数。SageMaker HPT 还支持通过在调优任务定义中添加算法列表来跨多个算法进行自动超参数调优。我们可以为每个算法指定不同的超参数和范围。同样，SageMaker Autopilot 使用多算法调优，根据我们的问题类型、数据集和目标函数，在不同算法中找到最佳模型。

## 使用热启动进行额外的 SageMaker 超参数调优任务

一旦我们有了最佳候选模型，我们可以选择使用一种称为“热启动”的技术执行另一轮超参数优化。热启动重用先前超参数调优任务（或一组任务）的结果，以加速优化过程并降低总体成本。热启动创建多对多的父子关系。在我们的示例中，我们使用单个父任务（即先前的调优任务）执行热启动，如图 8-2 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_306_0.png)

图 8-2. 使用热启动从先前的调优任务启动额外的超参数调优任务。

当我们想要更改先前任务的可调超参数范围或添加新的超参数时，热启动特别有用。这两种场景都使用先前的调优任务来更快地找到最佳模型。这两种场景通过两种热启动类型实现：`IDENTICAL_DATA_AND_ALGORITHM` 和 `TRANSFER_LEARNING`。

如果我们选择 `IDENTICAL_DATA_AND_ALGORITHM`，新的调优任务将使用与父任务相同的输入数据和训练镜像。我们被允许更新可调超参数范围和最大训练任务数。我们还可以将先前固定的超参数添加到可调超参数列表中，反之亦然——只要固定和可调超参数的总数保持不变。完成后，使用此策略的调优任务将返回一个额外的字段 `OverallBestTrainingJob`，其中包含最佳模型候选，包括此次调优任务以及已完成的父调优任务。

如果我们选择 `TRANSFER_LEARNING`，我们可以使用更新的训练数据和不同版本的训练算法。也许我们自上次优化运行以来收集了更多训练数据——现在我们希望使用更新的数据集重新运行调优任务。或者也许发布了更新版本的算法，我们希望重新运行优化过程。

## 使用热启动运行超参数调优任务

我们需要使用 `WarmStartConfig` 配置调优任务，并将一个或多个先前的超参数调优任务作为父任务。父超参数调优任务必须已完成并处于以下成功或失败状态之一：`Completed`、`Stopped` 或 `Failed`。不支持递归的父子关系。我们还需要指定 `WarmStartType`。在我们的示例中，我们将使用 `IDENTICAL_DATA_AND_ALGORITHM`，因为我们计划只修改超参数范围，而不使用更新的数据集或算法版本。

让我们从设置 `WarmStartConfig` 开始：

```
from sagemaker.tuner import WarmStartConfig
from sagemaker.tuner import WarmStartTypes

warm_start_config = WarmStartConfig(
    warm_start_type=WarmStartTypes.IDENTICAL_DATA_AND_ALGORITHM,
    parents={tuning_job_name})
```

让我们定义不打算调优的固定超参数：

```
epochs=500
epsilon=0.00000001
train_batch_size=128
validation_batch_size=128
test_batch_size=128
train_steps_per_epoch=100
validation_steps=100
test_steps=100
use_xla=True
use_amp=True
freeze_bert_layer=False

from sagemaker.tensorflow import TensorFlow

hyperparameters={'epochs': epochs,
                 'epsilon': epsilon,
                 'train_batch_size': train_batch_size,
                 'validation_batch_size': validation_batch_size,
                 'test_batch_size': test_batch_size,
                 'train_steps_per_epoch': train_steps_per_epoch,
                 'validation_steps': validation_steps,
                 'test_steps': test_steps,
                 'use_xla': use_xla,
                 'use_amp': use_amp,
                 'max_seq_length': max_seq_length,
                 'freeze_bert_layer': freeze_bert_layer
}

estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       role=role,
```

instance_count=train_instance_count,
instance_type=train_instance_type,
volume_size=train_volume_size,
py_version='<PYTHON_VERSION>',
framework_version='<TENSORFLOW_VERSION>',
hyperparameters=hyperparameters,
metric_definitions=metrics_definitions,
)

虽然我们可以选择在这个热启动调优任务中调整更多的超参数，但我们只需修改`learning_rate`的范围，以缩小在父调优任务中找到的最佳值：

```python
from sagemaker.tuner import IntegerParameter
from sagemaker.tuner import ContinuousParameter
from sagemaker.tuner import CategoricalParameter

hyperparameter_ranges = {
    'learning_rate': ContinuousParameter(0.00015, 0.00020,
                                        scaling_type='Linear')}
```

现在，让我们定义目标指标，使用前面的`warm_start_config`创建`HyperparameterTuner`，并启动调优任务：

```python
objective_metric_name = 'validation:accuracy'

tuner = HyperparameterTuner(
    estimator=estimator,
    objective_type='Maximize',
    objective_metric_name=objective_metric_name,
    hyperparameter_ranges=hyperparameter_ranges,
    metric_definitions=metrics_definitions,
    max_jobs=50,
    max_parallel_jobs=5,
    strategy='Bayesian',
    early_stopping_type='Auto',
    warm_start_config=warm_start_config
)
```

最后，让我们配置数据集划分并启动调优任务：

```python
s3_input_train_data = TrainingInput(s3_data=processed_train_data_s3_uri,
                  distribution='ShardedByS3Key')

s3_input_validation_data = TrainingInput(s3_data=processed_validation_data_s3_uri,
                  distribution='ShardedByS3Key')

s3_input_test_data = TrainingInput(s3_data=processed_test_data_s3_uri,
                  distribution='ShardedByS3Key')

tuner.fit({'train': s3_input_train_data,
          'validation': s3_input_validation_data,
          'test': s3_input_test_data},
         include_cls_metadata=False)
```

## 分析热启动调优任务的最佳超参数

以下是确定最佳超参数的调优任务结果。该调优任务产生的最佳候选训练准确率为0.9216，低于父HPT任务的最佳候选训练准确率0.9416。在使用热启动HPT结果更新我们的实验谱系后，我们将继续使用父调优任务中产生最高训练准确率0.9416的候选超参数。

| TrialComponentName | DisplayName | max_seq_length | learning_rate | train_accuracy | ... |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TrialComponent-2021-01-09-062410-pxuy | prepare | 64.0 | NaN | NaN | ... |
| tensorflow-training-2021-01-09-06-24-12-989 | train | 64.0 | 0.00001 | 0.9394 | ... |
| TrialComponent-2021-01-09-193933-bowu | optimize-1 | 64.0 | 0.000017 | 0.9416 | ... |
| TrialComponent-2021-01-09-234445-dep | optimize-2 | 64.0 | 0.000013 | 0.9216 | ... |

在本例中，我们优化了TensorFlow BERT分类器层的超参数。SageMaker HPT还支持通过向调优任务定义添加算法列表来跨多个算法进行自动HPT。我们可以为每个算法指定不同的超参数和范围。同样，SageMaker Autopilot使用多算法调优，根据我们的问题类型、数据集和目标函数，在不同算法中找到最佳模型。

热启动调优任务未能超越父调优任务最佳候选的准确率。因此，在本例中，从父调优中找到的超参数仍然是最佳候选。

## 使用SageMaker分布式训练进行扩展

大多数现代AI和机器学习框架都支持某种形式的分布式处理以扩展计算。没有分布式处理，训练任务就局限于单个实例的资源。虽然单个实例类型的能力（RAM、CPU和GPU）在不断提高，但我们现代的大数据世界需要一个集群来支持持续的数据摄入、实时分析和数据饥渴的机器学习模型。

让我们运行一个分布式训练任务，使用TensorFlow 2.x Keras API、BERT和SageMaker对TensorFlow的原生分布式训练支持来构建我们的评论分类器模型。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_310_0.png)

虽然我们在本章中没有包含PyTorch示例，但SageMaker绝对支持分布式PyTorch。请查看我们的GitHub仓库以获取PyTorch和BERT示例。此外，Hugging Face Transformers库原生支持SageMaker对TensorFlow和PyTorch的分布式训练基础设施。

## 选择分布式通信策略

任何分布式计算都需要集群实例之间相互通信和共享信息。这种集群通信受益于实例之间更高带宽的连接。因此，如果可能，实例应在云数据中心中物理上彼此靠近。幸运的是，SageMaker为我们处理了所有这些繁重的工作，这样我们就可以专注于创建我们的评论分类器并解决我们对野外产品评论进行分类的业务问题。SageMaker支持与许多分布式原生框架进行分布式计算，包括Apache Spark、TensorFlow、PyTorch和Apache MXNet。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_310_1.png)

虽然大多数现代AI和机器学习框架（如TensorFlow、PyTorch和Apache MXNet）是为分布式计算而设计的，但许多经典数据科学库（如scikit-learn和pandas）并不原生支持分布式通信协议或分布式数据集。Dask是一个流行的运行时，可以帮助将某些scikit-learn模型扩展到集群中的多个节点。

“参数服务器”是大多数分布式机器学习框架支持的一种基本分布式训练策略。请记住，参数是算法正在学习的内容。参数服务器存储学习到的参数，并在训练过程中与每个实例共享。由于参数服务器存储参数的状态，SageMaker在每个实例上运行一个参数服务器以提高可用性，如图8-3所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_311_0.png)

图8-3. 使用参数服务器的分布式通信。

在每个实例上运行有状态的参数服务器有助于SageMaker从故障情况或训练过程中Spot实例被终止和替换的情况中恢复。

另一种源于并行计算和消息传递接口（MPI）的常见分布式通信策略是“all-reduce”。All-reduce使用类似环的通信模式，如图8-4所示，并在参数服务器之间的通信开销变得难以承受的非常大的集群中提高整体训练效率。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_311_1.png)

图8-4. All-reduce分布式通信策略。

SageMaker的all-reduce分布式训练策略与Horovod兼容，Horovod是一种流行的all-reduce和MPI实现，通常用于将TensorFlow和PyTorch训练任务扩展到集群中的多个实例。如果我们当前正在使用Horovod进行分布式训练，我们可以轻松过渡到SageMaker的all-reduce策略。在我们的示例中，我们将使用SageMaker内置的分布式all-reduce通信策略。

## 选择并行策略

执行分布式计算时有两种主要类型的并行：数据并行和模型并行。我们大多数人已经从经典的map-reduce数据处理工具（如Apache Spark）中熟悉了数据并行，这些工具将数据集分成“分片”并放置在单独的实例上。每个实例在“map”阶段单独处理其分片，然后在“reduce”阶段合并结果。当我们的数据集无法放入单个实例时，就需要数据并行，就像大多数现代大数据处理和分布式机器学习的情况一样。图8-5显示了数据并行如何将数据分割到不同的实例上，以便模型单独处理。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_312_0.png)

图8-5. 将数据集分片到多个实例上，使用数据并行进行分布式训练。

模型并行则相反，它将处理分割到单独的实例上，并在每个实例上单独处理整个数据集。这要复杂得多，通常当我们的模型太大而无法放入单个实例的资源（由于内存限制）时才需要。图8-6显示了模型并行将模型拆分到不同的实例上，并使用每个“模型分片”处理完整的数据集。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_313_0.png)

图 8-6. 将模型分片到多个实例上，以使用模型并行进行分布式训练。

SageMaker 原生支持数据并行和模型并行。对于我们的 BERT 模型，我们将使用数据并行，因为我们的模型可以放入单个实例中，因此我们将在不同的实例上分片我们的数据集，在每个分片上进行训练，并通过 SageMaker 分布式训练内置的 all-reduce 通信策略合并结果。

## 选择分布式文件系统

通常，我们的分布式训练集群直接与 S3 通信以读写数据。但是，某些框架和工具并非原生针对 S3 进行优化——或者仅支持兼容 POSIX 的文件系统。对于这些场景，我们可以使用 FSx for Lustre (Linux) 或 Amazon FSx for Windows File Server，在 S3 之上提供一个兼容 POSIX 的文件系统。这个额外的层还提供了关键的缓存性能优势，可以将大型数据集的训练时间减少到合理的水平。

Amazon FSx for Lustre 是一个高性能、兼容 POSIX 的文件系统，可与 S3 原生集成。FSx for Lustre 基于开源 Lustre 文件系统，专为高度可扩展、高度分布式和高度并行的训练作业而设计，可处理 PB 级数据、TB/s 级的聚合 I/O 吞吐量以及一致的低延迟。

还有 Amazon FSx for Windows File Server，它提供了一个与 S3 原生集成的 Windows 兼容文件系统。但是，我们选择专注于 FSx for Lustre，因为我们的示例基于 Linux。这两个文件系统都针对使用 S3 的机器学习、分析和高性能计算工作负载进行了优化。并且这两个文件系统提供类似的功能。

FSx for Lustre 是一项完全托管的服务，简化了设置和管理 Lustre 文件系统的复杂性。FSx for Lustre 可以在几分钟内将 S3 存储桶挂载为文件系统，让我们能够从任意数量的实例并发访问数据，并缓存 S3 对象以提高迭代机器学习工作负载的性能，这些工作负载需要多次遍历数据集以拟合高精度模型。图 8-7 展示了 SageMaker 如何使用 FSx for Lustre 提供对 S3 数据的快速、共享访问，并加速我们的训练和调优作业。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_314_0.png)

我们的 SageMaker 训练集群实例使用 `/mnt/data/file1.txt` 访问 FSx for Lustre 中的文件。FSx for Lustre 会翻译此请求并向 S3 发出 GetObject 请求。文件被缓存并返回给集群实例。如果文件未更改，后续请求将从 FSx for Lustre 的缓存中返回。由于训练数据在训练作业运行期间通常不会更改，因此我们在多个训练周期中遍历数据集时会看到巨大的性能提升。

一旦我们设置了 FSx for Lustre 文件系统，我们就可以将 FSx for Lustre 文件系统的位置传递给训练作业，如下所示：

```
estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       instance_count=train_instance_count,
                       instance_type=train_instance_type,
                       subnets=['subnet-1', 'subnet-2'],
                       security_group_ids=['sg-1'])

fsx_data = FileSystemInput(file_system_id='fs-1',
                           file_system_type='FSxLustre',
                           directory_path='/mnt/data',
                           file_system_access_mode='ro')

estimator.fit(inputs=fsx_data)
```

请注意，我们需要指定创建 FSx for Lustre 文件系统时使用的子网和 security_group_ids。我们将在第 12 章深入探讨网络和安全。

分布式训练的另一个选择是 Amazon Elastic File System (Amazon EFS)。Amazon EFS 兼容行业标准的网络文件系统协议，但针对 AWS 的云原生和弹性环境进行了优化，包括网络、访问控制、加密和可用性。在本节中，我们将调整分布式训练作业以同时使用 FSx for Lustre (Linux) 和 Amazon EFS。Amazon EFS 为分布式训练集群中数千个实例上的训练数据集提供集中、共享的访问，如图 8-8 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_315_0.png)

SageMaker Studio 使用 Amazon EFS 为所有获得适当授权的团队成员提供对代码和笔记本的集中、共享和安全访问。

存储在 Amazon EFS 中的数据会在多个可用区之间复制，这提供了更高的可用性和读/写吞吐量。随着新数据的引入，Amazon EFS 文件系统将自动扩展。

假设我们已经挂载了 Amazon EFS 文件系统并填充了训练数据，我们可以使用两种不同的实现方式将 Amazon EFS 挂载点传递给训练作业：FileSystemInput 和 FileSystemRecordSet。

此示例展示了如何使用 FileSystemInput 实现：

```
estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       instance_count=train_instance_count,
                       instance_type=train_instance_type,
                       subnets=['subnet-1', 'subnet-2'],
                       security_group_ids=['sg-1'])

efs_data = FileSystemInput(file_system_id='fs-1',
                           file_system_type='EFS',
                           directory_path='/mnt/data',
                           file_system_access_mode='ro')

estimator.fit(inputs=efs_data)
```

请注意，我们需要指定创建 Amazon EFS 文件系统时使用的子网和 security_group_ids。我们将在第 12 章深入探讨网络和安全。

对于我们的示例，我们将使用 FSx for Lustre，因为它具有 S3 缓存功能，这大大提高了我们的训练性能。

## 启动分布式训练作业

SageMaker 遵循云原生原则，本质上是分布式和可扩展的。在上一章中，我们通过指定 train_instance_count=1 使用了单个实例。在这里，我们将增加 train_instance_count 并在 TensorFlow 估计器中指定 distribution 参数以启用 SageMaker 分布式训练，如下所示：

```
train_instance_count=3
train_instance_type='ml.p4d.24xlarge'

from sagemaker.tensorflow import TensorFlow

estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       instance_count=train_instance_count,
                       instance_type=train_instance_type,
                       ...
                       py_version='<PYTHON_VERSION>',
                       framework_version='<TENSORFLOW_VERSION>',
                       distribution={'smdistributed':{
                           'dataparallel':{
                               'enabled': True
                           }
                       }
                       }
```

SageMaker 会自动将相关的集群信息传递给 TensorFlow，以启用 all-reduce 策略并使用分布式 TensorFlow。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_317_0.png)

SageMaker 还会传递相同的集群信息以启用分布式 PyTorch 和 Apache MXNet，但在此示例中我们仅展示 TensorFlow。

## 降低成本并提高性能

在本节中，我们将讨论使用一些高级 SageMaker 功能来提高成本效益和性能的各种方法，包括用于基线超参数选择的 SageMaker Autopilot、用于在所有训练实例之间分发输入文件的 ShardedByS3Key，以及用于提高 I/O 吞吐量的 Pipe 模式。我们还重点介绍了 AWS 的增强网络功能，包括弹性网络适配器 (ENA) 和弹性结构适配器 (EFA)，以优化训练和调优集群中实例之间的网络性能。

### 从合理的超参数范围开始

通过研究他人的工作，我们很可能找到一组超参数范围，从而缩小搜索空间并加快 SageMaker HPT 作业的速度。如果我们没有一个好的起点，我们可以使用对数缩放策略来确定我们应该探索的范围。仅仅知道 10 的幂次方就能在减少为我们的算法和数据集寻找最佳超参数的时间方面产生巨大差异。

### 使用 ShardedByS3Key 分片数据

在进行大规模训练时，我们需要考虑集群中的每个实例将如何读取大型训练数据集。我们可以使用一种简单粗暴的方法，将所有数据复制到所有实例上。然而，对于较大的数据集，这可能需要很长时间，并可能主导整体训练时间。例如，在执行特征工程之后，我们的分词训练数据集大约有 45 个 TFRecord “part” 文件，如下所示：与其将所有45个分片文件加载到集群中的所有实例上，我们可以通过仅将15个分片文件放置在3个集群实例中的每一个上来提升启动性能，从而使总共45个分片文件分布在集群中。这被称为“分片”。我们将使用SageMaker的一个名为`ShardedByS3Key`的功能，它能将分片文件均匀地分配到集群中，如图8-9所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_318_0.png)

在此，我们为S3输入数据（包括训练、验证和测试数据集）设置`ShardedByS3Key`分发策略：

```
s3_input_train_data =
    sagemaker.s3_input(s3_data=processed_train_data_s3_uri,
                       distribution='ShardedByS3Key')

s3_input_validation_data =
    sagemaker.s3_input(s3_data=processed_validation_data_s3_uri,
                       distribution='ShardedByS3Key')

s3_input_test_data =
    sagemaker.s3_input(s3_data=processed_test_data_s3_uri,
                       distribution='ShardedByS3Key')
```

接下来，我们使用每个数据集划分（包括训练、验证和测试）的输入映射来调用`fit()`：

```
estimator.fit(inputs={'train': s3_input_train_data,
                     'validation': s3_input_validation_data,
                     'test': s3_input_test_data
                    })
```

在这种情况下，集群中的每个实例将为每个数据集划分接收大约15个文件。

## 使用管道模式实时流式传输数据

除了分片，我们还可以使用SageMaker的一个名为管道模式的功能，按需实时加载数据。到目前为止，我们一直使用默认的文件模式，它在训练任务开始时将所有数据复制到所有实例。这会在训练任务开始时因数据复制而产生长时间的停顿。当使用10GB、100GB或1000GB范围的大型数据集时，管道模式能提供最显著的性能提升。如果我们的数据集较小，则应使用文件模式。

管道模式从S3并行流式传输数据，直接输入到每个实例上运行的训练进程中，这提供了比文件模式高得多的I/O吞吐量。通过仅在需要时流式传输所需的数据，我们的训练和调优任务启动更快、完成更快，并且总体上使用更少的磁盘空间。这直接降低了我们训练和调优任务的成本。

管道模式与S3协同工作，按需拉取训练数据行。在底层，管道模式使用Unix先进先出文件从S3读取数据，并在训练任务需要数据之前不久将其缓存在实例本地。这些FIFO文件是单向可读的。换句话说，我们不能回退或随机跳过。

以下是我们如何配置训练任务以使用管道模式：

```
estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       instance_count=train_instance_count,
                       instance_type=train_instance_type,
                       ...
                       input_mode='Pipe')
```

由于管道模式包装了我们的TensorFlow数据集读取器，我们需要稍微修改TensorFlow代码以检测管道模式并使用`PipeModeDataset`包装器：

```
if input_mode == 'Pipe':
    from sagemaker_tensorflow import PipeModeDataset

    dataset = PipeModeDataset(channel=channel,
                              record_format='TFRecord')
else:
    dataset = tf.data.TFRecordDataset(input_filenames)
```

## 启用增强网络

大规模训练需要集群实例之间进行超快速通信。请务必选择支持ENA和EFA的实例类型，以提供高网络带宽和集群实例之间一致的网络延迟。

ENA与AWS深度学习实例类型（包括C、M、P和X系列）配合良好。这些实例类型提供大量CPU，因此它们从网络适配器的高效共享中获益匪浅。通过执行各种网络级优化，如基于硬件的校验和生成和基于软件的路由，ENA减少了开销，提高了可扩展性，并最大化了稳定性。所有这些优化旨在减少瓶颈、将工作从CPU上卸载，并为网络数据包创建高效的路径。

EFA使用定制的、操作系统级的旁路技术来提高集群中实例之间的网络性能。EFA原生支持MPI，这对于扩展到数千个CPU的高性能计算应用至关重要。EFA受到许多计算优化实例类型的支持，包括C和P系列。

虽然没有太多具体数据可以验证，但一些从业者注意到在虚拟私有云中运行分布式SageMaker任务时性能有所提升。这可能是由于在同一VPC中运行的集群实例之间的网络延迟降低所致。如果我们的训练任务对延迟特别敏感，我们可能需要尝试在VPC中运行训练任务。我们将在第12章深入探讨VPC和SageMaker。

## 总结

在本章中，我们使用了SageMaker Experiments和HPT来跟踪、比较并为我们的特定算法和数据集选择最佳超参数。我们探索了各种分布式通信策略，例如参数服务器和all-reduce。我们演示了如何使用FSx for Lustre来提高S3性能，以及如何配置训练任务以使用Amazon EFS。接下来，我们探索了几种使用SageMaker Autopilot的超参数选择功能以及SageMaker的优化数据加载策略（如`ShardedByS3Key`和管道模式）来降低成本和提高性能的方法。最后，我们讨论了计算优化实例类型的增强网络功能，包括ENA和EFA。

在第9章中，我们将使用各种滚动发布、A/B测试和多臂老虎机策略将模型部署到生产环境。我们将讨论如何使用实时REST端点、离线批处理作业和边缘设备将模型预测集成到应用程序中。我们将演示如何根据内置和自定义CloudWatch指标自动扩展端点。我们还将深入探讨如何使用SageMaker Model Monitor来检测实时SageMaker端点的数据分布漂移、模型偏差和模型可解释性。

# 第9章
## 将模型部署到生产环境

在前面的章节中，我们演示了如何训练和优化模型。在本章中，我们将重点从研究实验室中的模型开发转移到生产环境中的模型部署。我们将演示如何部署、优化、扩展和监控模型，以服务于我们的应用程序和业务用例。

我们将模型部署为提供在线、实时预测，并展示如何运行离线、批量预测。对于实时预测，我们通过SageMaker端点部署模型。我们讨论最佳实践和部署策略，例如金丝雀发布和蓝/绿部署。我们展示如何使用A/B测试来测试和比较新模型，以及如何使用多臂老虎机测试来实现强化学习。我们演示如何根据模型预测流量的变化自动扩展模型托管基础设施。我们展示如何持续监控部署的模型，以检测概念漂移、模型质量或偏差的漂移，以及特征重要性的漂移。我们还介绍了如何通过使用Lambda的无服务器API提供模型预测，以及如何在边缘优化和管理模型。本章最后提供了一些关于如何使用各种硬件、服务和工具（如AWS Inferentia硬件、SageMaker Neo服务和TensorFlow Lite库）来减小模型大小、降低推理成本并提高预测性能的技巧。

## 选择实时或批量预测

我们需要理解应用程序和业务背景，以在实时和批量预测之间做出选择。我们是试图优化延迟还是吞吐量？应用程序是否需要我们的模型在全天自动扩展以处理周期性的流量需求？我们是否计划通过A/B测试在生产环境中比较模型？

如果我们的应用需要低延迟，那么我们应该将模型部署为实时API，例如通过HTTPS在单个预测请求上提供超快预测。我们可以使用REST API协议（通过HTTPS和JSON）来部署、扩展和比较我们的模型预测服务器，如图9-1所示。

![图9-1. 将模型部署为实时REST端点。](img/9bd647f63ec7996208e1a8053ccf3d1a_323_0.png)

对于延迟敏感度较低但需要高吞吐量的应用，我们应该将模型部署为批处理作业，例如对S3中的大量数据执行批量预测。我们将使用SageMaker Batch Transform执行批量预测，并结合Amazon RDS或DynamoDB等数据存储来将预测结果投入生产，如图9-2所示。

![图9-2. 使用SageMaker Batch Transform将模型部署为批处理作业，对S3中的大量数据执行批量预测。](img/9bd647f63ec7996208e1a8053ccf3d1a_323_1.png)

## 使用SageMaker端点进行实时预测

2002年，亚马逊创始人杰夫·贝佐斯给员工写了一份备忘录，后来被称为“贝佐斯API指令”。该指令规定所有团队必须通过API暴露其服务，并通过这些API相互通信。该指令解决了亚马逊在2000年代初面临的“僵局”局面，当时每个人都想构建和使用API，但没有人愿意花时间重构其单体代码以支持这一理想化的最佳实践。该指令打破了僵局，要求亚马逊内部所有团队都必须构建和使用API。

> 贝佐斯API指令被视为亚马逊早期成功的基石，也是我们今天所知的亚马逊网络服务的基础。API帮助亚马逊将其内部生态系统作为可扩展的托管服务复用，供其他组织在此基础上构建。

遵循贝佐斯API指令，我们将使用SageMaker端点将模型部署为REST API。SageMaker端点默认是分布式容器。应用程序通过一个简单的RESTful接口调用我们的模型，如图9-3所示，该图显示了模型跨多个集群实例和可用区部署以实现更高可用性。

![图9-3. 模型跨多个集群实例和可用区部署。](img/9bd647f63ec7996208e1a8053ccf3d1a_324_0.png)

## 使用SageMaker Python SDK部署模型

有两种方式可以使用SageMaker Python SDK部署模型。我们可以在模型对象上调用`deploy()`，或者在用于训练模型的SageMaker estimator对象上调用`deploy()`。

> 我们也可以将未使用SageMaker训练的模型部署到SageMaker。这通常被称为“自带模型”。

以下是使用SageMaker训练的基于TensorFlow和BERT的评论分类模型的部署代码：

```python
from sagemaker.tensorflow.model import TensorFlowModel

tensorflow_model = TensorFlowModel(
    name=tensorflow_model_name,
    source_dir='code',
    entry_point='inference.py',
    model_data=<TENSORFLOW_MODEL_S3_URI>,
    role=role,
    framework_version='<TENSORFLOW_VERSION>')

tensorflow_model.deploy(endpoint_name=<ENDPOINT_NAME>,
                        initial_instance_count=1,
                        instance_type='ml.m5.4xlarge',
                        wait=False)
```

接下来是前面指定的`inference.py`。这个Python脚本包含`input_handler()`和`output_handler()`函数，用于在原始JSON和TensorFlow张量之间进行转换。这些函数是预测请求/响应过程的关键部分。

`input_handler()`函数使用DistilBertTokenizer将包含原始评论文本的JSON转换为BERT嵌入张量。这些嵌入被转换为张量并用作TensorFlow模型的输入：

```python
def input_handler(data, context):
    data_str = data.read().decode('utf-8')

    jsonlines = data_str.split("\n")

    transformed_instances = []

    for jsonline in jsonlines:
        review_body = json.loads(jsonline)["features"][0]
        encode_plus_tokens = tokenizer.encode_plus(
            review_body,
            pad_to_max_length=True,
            max_length=max_seq_length,
            truncation=True)

        input_ids = encode_plus_tokens['input_ids']

        input_mask = encode_plus_tokens['attention_mask']

        transformed_instance = {
            "input_ids": input_ids,
            "input_mask": input_mask
        }

        transformed_instances.append(transformed_instance)

    transformed_data = {
        "signature_name":"serving_default",
        "instances": transformed_instances
    }

    transformed_data_json = json.dumps(transformed_data)

    return transformed_data_json
```

`output_handler()`将TensorFlow响应从张量转换为包含预测标签（`star_rating`）和预测置信度的JSON响应：

```python
def output_handler(response, context):
    response_json = response.json()

    outputs_list = response_json["predictions"]

    predicted_classes = []

    for outputs in outputs_list:
        predicted_class_idx = tf.argmax(outputs, axis=-1, output_type=tf.int32)
        predicted_class = classes[predicted_class_idx]

        prediction_dict = {}
        prediction_dict["predicted_label"] = predicted_class

        jsonline = json.dumps(prediction_dict)

        predicted_classes.append(jsonline)

    predicted_classes_jsonlines = "\n".join(predicted_classes)

    response_content_type = context.accept_header

    return predicted_classes_jsonlines, response_content_type
```

## 在我们的实验中跟踪模型部署

我们还希望在实验中跟踪部署以实现数据溯源：

```python
from smexperiments.trial import Trial
trial = Trial.load(trial_name=trial_name)

from smexperiments.tracker import Tracker
tracker_deploy = Tracker.create(display_name='deploy',
                                sagemaker_boto_client=sm)

deploy_trial_component_name = tracker_deploy.trial_component.trial_component_name

# 将“deploy”试验组件和跟踪器附加到试验
trial.add_trial_component(tracker_deploy.trial_component)

# 跟踪端点名称
tracker_deploy.log_parameters({
    'endpoint_name': endpoint_name,
})

# 记录后必须保存
tracker_deploy.trial_component.save()
```

## 分析已部署模型的实验溯源

让我们使用实验分析API来展示我们生产环境中模型的溯源，包括特征工程、模型训练、超参数优化和模型部署。我们将在第10章中将所有内容整合到一个具有完整溯源跟踪的端到端管道中，但让我们先分析到目前为止的实验溯源：

```python
from sagemaker.analytics import ExperimentAnalytics

lineage_table = ExperimentAnalytics(
    sagemaker_session=sess,
    experiment_name=experiment_name,
    metric_names=['validation:accuracy'],
    sort_by="CreationTime",
    sort_order="Ascending",
)

lineage_table.dataframe()
```

| TrialComponentName | DisplayName | max_seq_length | learning_rate | train_accuracy | endpoint_name |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TrialComponent-2021-01-09-062410-pxuy | prepare | 64.0 | NaN | NaN | |
| tensorflow-training-2021-01-09-06-24-12-989 | train | 64.0 | 0.00001 | 0.9394 | |
| TrialComponent-2021-01-09-193933-bowu | optimize-1 | 64.0 | 0.000017 | 0.9416 | |
| TrialComponent-2021-01-09214921-dgtu | deploy | NaN | NaN | NaN | tensorflow-training-2021-01-09-06-24-12-989 |

## 使用SageMaker Python SDK调用预测

以下是一些简单的应用程序代码，用于调用我们部署的模型端点，并将原始产品评论分类为`star_rating` 1-5：

```python
import json
from sagemaker.tensorflow.model import TensorFlowPredictor
from sagemaker.serializers import JSONLinesSerializer
from sagemaker.deserializers import JSONLinesDeserializer

predictor = TensorFlowPredictor(endpoint_name=tensorflow_endpoint_name,
                                sagemaker_session=sess,
                                model_name='saved_model',
                                model_version=0,
                                content_type='application/jsonlines',
                                accept_type='application/jsonlines',
                                serializer=JSONLinesSerializer(),
                                deserializer=JSONLinesDeserializer())
```

```python
inputs = [
    {"features": ["This is great!"]},
    {"features": ["This is OK."]},
    {"features": ["This is bad."]}
]
```

```python
predicted_classes = predictor.predict(inputs)
```

```python
for predicted_class in predicted_classes:
    print(predicted_class)
```

```
### OUTPUT ###
```

```
{"predicted_label": 5}
{"predicted_label": 3}
{"predicted_label": 1}
```

现在让我们使用pandas DataFrame对一批原始产品评论样本进行预测：

```python
import pandas as pd
```

```python
df_reviews = pd.read_csv('./data/amazon_reviews_us_Digital_Software_v1_00.tsv.gz',
                        delimiter='\t',
                        quoting=csv.QUOTE_NONE,
                        compression='gzip')
```

```python
df_sample_reviews = df_reviews[['review_body']].sample(n=100)
```

```python
def predict(review_body):
    inputs = [
        {"features": [review_body]}
    ]
    predicted_classes = predictor.predict(inputs)
    return predicted_classes[0]['predicted_label']
```

```python
df_sample_reviews['predicted_class'] = df_sample_reviews['review_body'].map(predict)
```

输出显示了`star_rating` 1-5的预测类别。

| review_body | predicted_class |
|---|---|
| "这很棒！" | 5 |
| "这还可以。" | 3 |
| "这太糟糕了。" | 1 |

## 使用 HTTP POST 调用预测

当我们将模型产品化为微服务时，需要决定如何让客户端应用程序能够使用我们的预测。假设我们拥有正确的身份验证凭据和 HTTP 头信息，我们可以直接使用以下 HTTP 请求/响应语法，将模型作为 SageMaker 端点进行调用。

HTTP 请求语法：

```
POST /endpoints/<EndpointName>/invocations HTTP/1.1
Content-Type: ContentType
Accept: Accept
X-Amzn-SageMaker-Custom-Attributes: <CustomAttributes>
X-Amzn-SageMaker-Target-Model: <TargetModel>
X-Amzn-SageMaker-Target-Variant: <TargetVariant>
X-Amzn-SageMaker-Inference-Id: <InferenceId>

This is great!
```

HTTP 响应语法：

```
HTTP/1.1 200
Content-Type: ContentType
x-Amzn-Invoked-Production-Variant: <InvokedProductionVariant>
X-Amzn-SageMaker-Custom-Attributes: <CustomAttributes>

{'label': 5, 'score': 0.92150515}
```

在此示例中，我们使用单个 `inference.py` 脚本实现了 `input_handler()` 和 `output_handler()` 函数。对于更复杂的请求和响应处理，我们可以使用 SageMaker 推理管道，将每个函数部署在自己的容器中，正如我们在下一节中看到的。

## 创建推理管道

推理管道是部署在单个端点上的一系列步骤。按照我们的示例，我们可以将请求处理器部署为自己的 scikit-learn 容器（步骤1），接着是 TensorFlow/BERT 模型部署在其自己的 TensorFlow Serving 容器中（步骤2），然后是响应处理器部署为自己的 scikit-learn 容器（步骤3），如图 9-4 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_330_0.png)

图 9-4. 包含三个步骤的推理管道。

我们还可以跨不同的 AI 和机器学习框架部署模型集成，包括 TensorFlow、PyTorch、scikit-learn、Apache Spark ML 等。每个步骤都是由 SageMaker 控制的容器之间的一系列 HTTPS 请求。一个步骤的响应被用作下一个步骤的预测请求，依此类推。最后一个步骤将最终响应返回给推理管道，然后管道将响应返回给调用应用程序。推理管道完全由 SageMaker 管理，可用于实时预测和批量转换。

要部署推理管道，我们创建一个包含一系列步骤的 `PipelineModel`，包括请求处理器、模型预测和响应处理器。然后，我们可以对 `PipelineModel` 调用 `deploy()`，这将部署推理管道并返回端点 API：

```
# Define model name and endpoint name
model_name = 'inference-pipeline-model'
endpoint_name = 'inference-pipeline-endpoint'

# Create a PipelineModel with a list of models to deploy in sequence
pipeline_model = PipelineModel(
    name=model_name,
    role=sagemaker_role,
    models=[
        request_handler,
        model,
        response_handler])

# Deploy the PipelineModel
pipeline_model.deploy(
    initial_instance_count=1,
    instance_type='ml.c5.xlarge',
    endpoint_name=endpoint_name)
```

`pipeline_model.deploy()` 返回一个预测器，如单模型示例所示。每当我们向此预测器发出推理请求时，请确保传递第一个容器期望的数据。预测器返回最后一个容器的输出。

如果我们想使用 `PipelineModel` 运行批量转换作业，只需按照创建 `pipeline_model.transformer()` 对象并调用 `transform()` 的步骤：

```
transformer = pipeline_model.transformer(
    instance_type='ml.c5.xlarge',
    instance_count=1,
    strategy='MultiRecord',
    max_payload=6,
    max_concurrent_transforms=8,
    accept='text/csv',
    assemble_with='Line',
    output_path='<S3_OUTPUT_PATH>')

transformer.transform(
    data='<S3_PATH_TO_DATA>',
    content_type='text/csv',
    split_type='Line')
```

前面的示例演示了如何从一系列 Python 脚本创建步骤。使用 SageMaker 推理管道，我们还可以为每个步骤提供自己的 Docker 容器。

## 从 SQL 和基于图的查询调用 SageMaker 模型

AWS 在 Amazon AI、机器学习和分析服务之间提供了深度集成。Amazon Redshift、Athena 和 Aurora 可以使用部署为 SageMaker 端点的模型执行预测性 SQL 查询。Neptune 也可以使用 SageMaker 端点执行基于图的查询。

## 使用 Amazon CloudWatch 自动扩展 SageMaker 端点

虽然我们可以使用 `EndpointConfig` 中的 `InstanceCount` 参数手动扩展，但我们可以配置端点，根据给定的指标（如每秒请求数）自动扩展（增加实例）或缩减（减少实例）。随着更多请求的到来，SageMaker 将自动扩展我们的模型集群以满足需求。

在云环境中，除了典型的“缩减”和“扩展”之外，我们还谈论“缩减”和“扩展”。缩减和扩展分别指移除和添加相同类型的实例。缩减和扩展分别指使用更小或更大的实例类型。通常，更大的实例拥有更多的 CPU、GPU、内存和网络带宽。

在定义集群时，最好使用同构的实例类型。如果我们混合使用实例类型，可能难以调整集群并定义适用于异构集群中每个实例的一致扩展策略。在尝试新的实例类型时，我们建议创建一个仅包含该类型实例的新集群，并将每个集群作为一个整体进行比较。

## 使用 AWS 提供的指标定义扩展策略

在此示例中，我们使用 AWS 提供的 CloudWatch 指标 `SageMakerVariantInvocationsPerInstance`，当每个实例的调用次数达到某个阈值时，自动扩展我们的模型端点。在下一节中，我们将使用自定义自动扩展指标：

```
autoscale = boto3.Session().client(
    service_name='application-autoscaling',
    region_name=region)

autoscale.register_scalable_target(
    ServiceNamespace='sagemaker',
    ResourceId="endpoint/" + tensorflow_endpoint_name + "/variant/AllTraffic",
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    MinCapacity=1,
    MaxCapacity=2,
    RoleARN=role,
    SuspendedState={
        'DynamicScalingInSuspended': False,
        'DynamicScalingOutSuspended': False,
        'ScheduledScalingSuspended': False
    }
)

autoscale.put_scaling_policy(
    PolicyName='bert-reviews-autoscale-policy',
    ServiceNamespace='sagemaker',
    ResourceId="endpoint/" + tensorflow_endpoint_name + "/variant/AllTraffic",
    ScalableDimension='sagemaker:variant:DesiredInstanceCount',
    PolicyType='TargetTrackingScaling',
    TargetTrackingScalingPolicyConfiguration={
        'TargetValue': 1000.0,
        'PredefinedMetricSpecification': {
            'PredefinedMetricType': 'SageMakerVariantInvocationsPerInstance',
        },
        'ScaleOutCooldown': 60,
        'ScaleInCooldown': 300,
    }
)
```

我们可以看到，在向端点发送大量流量后，CloudWatch 中的 `InvocationsPerInstance` 指标出现峰值，如图 9-5 所示，CPU 和内存利用率也出现峰值，如图 9-6 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_333_0.png)

图 9-5. `InvocationsPerInstance` 指标的峰值。

![](img/9bd647f63ec799620e1a8053ccf3d1a_333_1.png)

图 9-6. 由于预测流量增加导致的 CPUUtilization、DiskUtilization 和 MemoryUtilization 峰值。

这会触发一个警报，导致从一个实例扩展到两个实例的扩展事件，以通过在两个实例之间共享流量来处理预测流量的峰值。图 9-7 显示了向端点集群添加额外实例的积极效果。随着 `InvocationsPerInstance` 数量的减少，CPU 和内存利用率也随之降低。

## 使用自定义指标定义扩展策略

Netflix 以使用名为“每秒启动数”或 SPS 的自定义自动扩展指标而闻名。每当用户点击“播放”观看电影或电视剧时，就会记录一次启动。这是自动扩展的关键指标，因为“每秒启动数”越多，我们的流媒体控制平面开始接收的流量就越多。

假设我们正在发布 StartsPerSecond 指标，我们可以使用这个自定义指标在更多电影开始播放时扩展我们的集群。这个指标被称为“目标跟踪”指标，我们需要定义指标名称、目标值、模型名称、变体名称和汇总统计信息。以下扩展策略将在我们模型服务集群中所有实例的聚合 StartsPerSecond 指标平均值超过 50% 时开始扩展集群：

```json
{
  "TargetValue": 50,
  "CustomizedMetricSpecification": {
    "MetricName": "StartsPerSecond",
    "Namespace": "/aws/sagemaker/Endpoints",
    "Dimensions": [
      {"Name": "EndpointName", "Value": "ModelA"},
      {"Name": "VariantName", "Value": "VariantA"}
    ],
    "Statistic": "Average",
    "Unit": "Percent"
  }
}
```

在为扩展策略使用自定义指标时，我们应该选择一个衡量实例利用率的指标，该指标应随着更多实例的添加而减少，并随着实例的移除而增加。

## 使用冷却期调整响应性

当我们的端点自动扩展或缩减时，我们可能希望指定一个以秒为单位的“冷却”期。冷却期本质上通过定义扩展事件迭代之间的秒数来降低扩展策略的响应性。我们可能希望在流量激增时快速扩展，但应该缓慢缩减，以确保在快速扩展事件期间处理任何临时的流量下降。以下扩展策略的缩减时间将是扩展时间的两倍，如 ScaleInCooldown 和 ScaleOutCooldown 属性所示：

```json
{
    "TargetValue": 60.0,
    "PredefinedMetricSpecification":
    {
        "PredefinedMetricType":
            "SageMakerVariantInvocationsPerInstance"
    },
    "ScaleInCooldown": 600,
    "ScaleOutCooldown": 300
}
```

## 自动扩展策略

为 SageMaker 端点设置自动扩展时，有三种主要类型的扩展策略可供选择：

- *目标跟踪*：指定单个指标，AWS 根据需要自动扩展；例如，“保持 InvocationsPerInstance = 1000。”此策略需要最少的配置。
- *简单*：在给定阈值上根据指标触发固定数量的扩展；例如，“当 InvocationsPerInstance > 1000 时，添加 1 个实例。”此策略需要一些配置，但比目标跟踪策略提供更多的控制。
- *步进扩展*：在不同阈值上根据指标触发，并在每个阈值处配置可扩展的数量；例如，“当 InvocationsPerInstance > 1000 时，添加 1 个实例，InvocationsPerInstance > 2000 时，添加 5 个实例，”等等。此策略需要最多的配置，但为流量波动等情况提供最多的控制。

## 部署新模型和更新模型的策略

我们可以使用称为“生产变体”的概念，在单个 SageMaker 端点后测试和部署新模型和更新模型。这些变体可以在硬件（CPU/GPU）、数据（喜剧/剧情片）或区域（美国西部或德国北部）上有所不同。我们可以在端点中的模型变体之间安全地转移流量，用于金丝雀发布、蓝/绿部署、A/B 测试和 MAB 测试。使用这些部署策略，我们可以最大限度地降低将新模型和更新模型推向生产环境时涉及的风险。

## 为金丝雀发布分配流量

由于我们的数据在不断变化，我们的模型需要演进以捕捉这种变化。当我们更新模型时，我们可能会选择使用“金丝雀发布”缓慢进行，这个名称源于使用金丝雀检测人类是否能在煤矿中呼吸的古老而病态的过程。如果金丝雀在煤矿中存活下来，那么条件良好，我们可以继续。如果金丝雀没有存活下来，那么我们应该进行调整，稍后用不同的金丝雀再试一次。同样，我们可以将一小部分流量指向我们的“金丝雀”模型，并测试该模型是否提供服务。也许存在内存泄漏或其他生产环境特有的问题，而我们在研究实验室中没有发现。

提供计算、内存和存储的云实例与模型容器应用程序的组合称为“生产变体”。生产变体定义了实例类型、实例数量和模型。默认情况下，SageMaker 端点配置为单个生产变体，但我们可以根据需要添加多个变体。

以下是设置单个变体 VariantA 的代码，该变体位于单个端点上，接收 20 个实例上 100% 的流量：

```python
endpoint_config = sm.create_endpoint_config(
    EndpointConfigName='my_endpoint_config_name',
    ProductionVariants=[
        {
            'VariantName': 'VariantA',
            'ModelName': 'ModelA',
            'InstanceType': 'ml.m5.large',
            'InitialInstanceCount': 20,
            'InitialVariantWeight': 100,
        }
    ])
```

为我们的金丝雀创建新的生产变体后，我们可以创建一个新的端点，并将少量流量（5%）指向金丝雀，将其余流量（95%）指向我们现有的变体，如图 9-8 所示。

以下是创建新端点的代码，包括接受 5% 流量的新金丝雀 VariantB。请注意，我们为新金丝雀 VariantB 指定了 'InitialInstanceCount': 1。假设 20 个实例处理当前 100% 的流量，那么每个实例可能处理大约 5% 的流量。这 5% 与我们希望发送到新金丝雀实例的流量量相匹配。例如，如果我们希望向新金丝雀发送 10% 的流量，我们将选择 'InitialInstanceCount': 2 以支持 10% 的金丝雀流量。这假设我们为新金丝雀使用相同的实例类型。如果选择不同的实例类型，我们可能需要更多或更少的实例来处理 % 的流量负载：

```python
updated_endpoint_config=[
    {
        'VariantName': 'VariantA',
        'ModelName': 'ModelA',
        'InstanceType': 'ml.m5.large',
        'InitialInstanceCount': 20,
        'InitialVariantWeight': 95,
    },
    {
        'VariantName': 'VariantB',
        'ModelName': 'ModelB',
        'InstanceType': 'ml.m5.large',
        'InitialInstanceCount': 1,
        'InitialVariantWeight': 5,
    }
])

sm.update_endpoint(
    EndpointName='my_endpoint_name',
    EndpointConfigName='my_endpoint_config_name'
)
```

金丝雀发布将新模型安全地发布给一小部分用户，用于在实际生产环境中进行初步测试。如果我们想在不影响整个用户群的情况下在实时生产环境中进行测试，它们非常有用。由于大部分流量流向现有模型，金丝雀模型的集群规模可以相对较小，因为它只接收 5% 的流量。在前面的示例中，我们仅为金丝雀变体使用单个实例。

## 为蓝/绿部署转移流量

如果新模型表现良好，我们可以继续进行蓝/绿部署，将所有流量转移到新模型，如图 9-9 所示。蓝/绿部署有助于减少在需要回滚到旧部署时的停机时间。通过蓝/绿部署，我们使用新的金丝雀模型启动现有模型服务器集群的完整克隆。然后，我们将所有流量从旧集群（蓝色）转移到新集群（绿色），如图 9-9 所示。蓝/绿部署防止了部分部署场景，即一些实例运行新的金丝雀模型，而一些实例运行现有模型。这种部分部署场景在规模上非常难以调试和管理。

以下是更新端点并将 100% 流量转移到成功的金丝雀模型 VariantB 的代码。请注意，我们还增加了新集群的大小以匹配现有集群，因为新集群现在处理所有流量：updated_endpoint_config=[
    {
        'VariantName': 'VariantA',
        'ModelName': 'ModelA',
        'InstanceType': 'ml.m5.large',
        'InitialInstanceCount': 20,
        'InitialVariantWeight': 0,
    },
    {
        'VariantName': 'VariantB',
        'ModelName': 'ModelB',
        'InstanceType': 'ml.m5.large',
        'InitialInstanceCount': 20,
        'InitialVariantWeight': 100,
    }
])

sm.update_endpoint_weights_and_capacities(
    EndpointName='my_endpoint_name',
    DesiredWeightsAndCapacities=updated_endpoint_config
)

我们将让旧的集群（VariantA）空闲24小时，以防我们的金丝雀部署意外失败，需要快速回滚到旧集群。24小时后，我们可以移除旧环境，完成蓝/绿部署。以下是通过从端点配置中移除VariantA并更新端点来移除旧模型VariantA的代码：

updated_endpoint_config=[
    {
        'VariantName': 'VariantB',
        'ModelName': 'ModelB',
        'InstanceType': 'ml.m5.large',
        'InitialInstanceCount': 20,
        'InitialVariantWeight': 100,
    }
])

sm.update_endpoint(
    EndpointName='my_endpoint_name',
    EndpointConfigName='my_endpoint_config_name'
)

虽然让旧集群空闲一段时间（在我们的例子中是24小时）可能看起来有些浪费，但请考虑在回滚和扩展先前模型VariantA所需时间内发生服务中断的成本。有时新模型集群在最初几个小时内运行良好，但在夜间定时任务、清晨产品目录刷新或其他未经测试的场景后，可能会意外降级或崩溃。在这些情况下，我们能够立即将流量切换回旧集群，并照常开展业务。

## 测试和比较新模型

我们可以使用与上一节模型部署中描述的相同“生产变体”概念，在单个SageMaker端点后测试新模型。在本节中，我们将配置SageMaker端点，以便在端点中的模型之间转移流量，使用A/B和MAB测试在生产环境中比较模型性能。

在生产环境中测试模型时，我们需要定义和跟踪希望优化的业务指标。业务指标通常与收入或用户参与度挂钩，例如购买的订单、观看的电影或点击的广告。我们可以将指标存储在任何数据库中，例如DynamoDB，如图9-10所示。分析师和科学家将使用这些数据来确定我们测试中的获胜模型。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_340_0.png)

继续我们的文本分类器示例，我们将创建一个测试，以最大化成功标记的客户服务消息数量。当客户服务收到新消息时，我们的应用程序将预测消息的star_rating（1-5星），并将1星和2星的消息路由到高优先级客户服务队列。如果客服代表同意预测的star_rating，他们将把我们的预测标记为成功（正面反馈）；否则，他们将把预测标记为不成功（负面反馈）。不成功的预测可以使用Amazon A2I和SageMaker Ground Truth路由到人在回路工作流中，我们将在第10章更详细地讨论这一点。然后，我们将选择具有最多成功star_rating预测数量的模型变体，并开始将流量转移到这个获胜变体。让我们深入了解如何管理实验和转移流量。

## 执行A/B测试以比较模型变体

与金丝雀部署类似，我们可以使用流量分割将用户子集引导至不同的模型变体，以便在实时生产中比较和测试不同的模型。目标是看哪个变体表现更好。通常，这些测试需要运行很长时间（数周）才能具有统计显著性。图9-11显示了两个不同的推荐模型，使用随机50/50的流量分割在两个变体之间部署。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_341_0.png)

虽然A/B测试看起来与金丝雀部署相似，但它们侧重于收集关于模型不同变体的数据。A/B测试针对更大的用户群体，占用更多流量，并且运行时间更长。金丝雀部署更侧重于风险缓解和平滑升级。

> 要基于IP地址、HTTP头、查询字符串或负载内容进行细粒度的流量路由，请在SageMaker端点前使用应用程序负载均衡器。

模型A/B测试的一个例子可以是流媒体音乐推荐。假设我们正在为周日早晨推荐播放列表。我们可能想测试是否可以识别出更可能收听强劲唤醒节拍（模型A）或更喜欢舒缓休闲音乐（模型B）的特定用户群体。让我们使用Python实现这个A/B测试。我们首先创建一个SageMaker端点配置，为模型A和模型B定义单独的生产变体。我们使用相同的实例类型和实例数量初始化两个生产变体：

```python
import time
timestamp = '{}'.format(int(time.time()))

endpoint_config_name = '{}-{}'.format(training_job_name, timestamp)

variantA = production_variant(model_name='ModelA',
                              instance_type="ml.m5.large",
                              initial_instance_count=1,
                              variant_name='VariantA',
                              initial_weight=50)

variantB = production_variant(model_name='ModelB',
                              instance_type="ml.m5.large",
                              initial_instance_count=1,
                              variant_name='VariantB',
                              initial_weight=50)

endpoint_config = sm.create_endpoint_config(
    EndpointConfigName=endpoint_config_name,
    ProductionVariants=[variantA, variantB]
)

endpoint_name = '{}-{}'.format(training_job_name, timestamp)

endpoint_response = sm.create_endpoint(
    EndpointName=endpoint_name,
    EndpointConfigName=endpoint_config_name)
```

在我们监控了两个模型一段时间的性能后，我们可以将100%的流量转移到表现更好的模型，在我们的例子中是模型B。让我们将流量从50/50分割转移到0/100分割，如图9-12所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_343_0.png)

图9-12. A/B测试流量从50/50转移到0/100。

以下是将所有流量转移到VariantB，并在确认VariantB正常工作后最终移除VariantA的代码：

```python
updated_endpoint_config = [
    {
        'VariantName': 'VariantA',
        'DesiredWeight': 0,
    },
    {
        'VariantName': 'VariantB',
        'DesiredWeight': 100,
    }
]

sm.update_endpoint_weights_and_capacities(
    EndpointName='my_endpoint_name',
    DesiredWeightsAndCapacities=updated_endpoint_config
)

updated_endpoint_config=[
    {
        'VariantName': 'VariantB',
        'ModelName': 'ModelB',
        'InstanceType': 'ml.m5.large',
        'InitialInstanceCount': 2,
        'InitialVariantWeight': 100,
    }
])

sm.update_endpoint(
    EndpointName='my_endpoint_name',
    EndpointConfigName='my_endpoint_config_name'
)
```

## 使用多臂老虎机测试进行强化学习

A/B测试是静态的，必须运行一段时间——有时是数周或数月——才能被认为具有统计显著性。在此期间，我们可能已经部署了一个表现不佳的模型变体，对收入产生了负面影响。然而，如果我们提前停止测试，就会破坏实验的统计显著性，无法从结果中得出太多意义。换句话说，我们的模型最初可能表现不佳，但如果实验运行时间更长，它实际上可能是一个更好的模型。A/B测试是静态的，不允许我们在实验期间动态转移流量，以最小化表现不佳的模型造成的“遗憾”。它们也不允许我们在实验生命周期内添加或移除模型变体。

一种更动态的测试不同模型变体的方法称为MAB（多臂老虎机）。这些老虎机以能快速拿走我们钱的老虎机命名，这些淘气的强盗实际上可以通过比A/B测试更早地将流量动态转移到获胜的模型变体，为我们赚取相当多的钱。这是MAB的“利用”部分。同时，MAB继续“探索”非获胜的模型变体，以防早期的获胜者不是整体最佳的模型变体。这种“利用与探索”之间的动态拉扯赋予了MAB其力量。基于强化学习（RL），MAB依赖于正负反馈机制来选择一个“动作”。

在我们的例子中，MAB根据当前的奖励指标和选择的利用-探索策略来选择模型变体。基于RL的MAB充当主要的SageMaker端点，并将预测流量动态路由到可用的基于BERT的SageMaker端点，如图9-13所示。

## 9.3 使用强化学习和多臂老虎机优化BERT模型

![](img/9bd647f63ec7996208e1a8053ccf3d1a_345_0.png)

图9-13. 使用强化学习和多臂老虎机寻找最佳BERT模型。

多臂老虎机有多种探索策略，包括ε贪心、汤普森采样、袋装法和在线覆盖。ε贪心使用固定的利用-探索阈值，而汤普森采样则使用基于先验信息的更复杂、动态的阈值——这是一种源于贝叶斯统计的技术。袋装法采用集成方法，通过在数据的随机子集上训练来生成一组策略进行集成。在线覆盖在理论上是最优的探索算法，基于论文《驯服怪兽：上下文老虎机的快速简单算法》。与袋装法类似，在线覆盖在数据集的不同子集上训练一组策略。然而，与袋装法不同的是，在线覆盖训练这组策略以产生多样化的预测，从而实现更复杂和完整的探索策略。

SageMaker原生支持流行的强化学习库，包括Vowpal Wabbit、Ray、Coach、Unity等。此外，我们可以通过构建自己的Docker镜像来部署和管理SageMaker，从而使用任何其他强化学习库。在我们的示例中，我们将使用Vowpal Wabbit和在线覆盖探索策略。我们基于Vowpal Wabbit的多臂老虎机会持续根据最新的奖励指标进行训练，并调整预测流量，将更多流量发送给获胜的基于BERT的模型，如图9-14所示，其中模型2在积累更多奖励后开始获得更多流量。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_346_0.png)

图9-14. 多臂老虎机动态地将流量转移到“获胜”的模型变体。

图9-15展示了在AWS上使用Vowpal Wabbit强化学习框架、SageMaker、Amazon Kinesis Firehose、用于持久存储的S3以及用于应用查询的Athena，实现多臂老虎机的完整端到端生产部署。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_347_0.png)

图9-15. 在AWS上实现多臂老虎机和强化学习的完整端到端部署。

我们使用Vowpal Wabbit强化学习框架持续训练我们的多臂老虎机，因为新的奖励数据会从我们的应用程序流入系统。多臂老虎机模型的新版本会作为SageMaker端点持续部署。由于多臂老虎机的动态特性，我们可以动态地添加和移除测试中的模型变体。这是传统A/B测试无法做到的，在传统A/B测试中，我们需要在实验的整个生命周期内保持所有模型变体固定。

以下是使用Vowpal Wabbit与SageMaker、DynamoDB和Kinesis的原生集成来配置我们的多臂老虎机模型的一个子集。此配置还突出了在线覆盖探索策略使用的超参数，包括要训练的子策略数量以及要使用的反事实分析策略：

```
resource:
  shared_resource:
    experiment_db:
      table_name: "BanditsExperimentTable" # 实验状态
    model_db:
      table_name: "BanditsModelTable" # 已训练模型的状态
    join_db:
      table_name: "BanditsJoinTable" # 奖励摄取状态
image: "sagemaker-rl-vw-container:vw-<VW_VERSION>"
<VOWPAL_WABBIT_VERSION>-<CPU_OR_GPU>" # Vowpal Wabbit容器
algor: # Vowpal Wabbit算法参数
  algorithms_parameters:
    exploration_policy: "cover"
    num_policies: 3 # 要创建的在线覆盖策略数量
    num_arms: 2
    cfa_type: "dr" # 支持 "dr", "ips"
```

我们选择训练三个子策略来决定采取哪个动作（调用哪个BERT模型），以及使用双重稳健反事实分析方法。有关这些超参数的更多信息，请参阅[Vowpal Wabbit文档](https://vowpalwabbit.org/)以及与本书相关的GitHub仓库。

以下是SageMaker训练作业日志的一个片段，显示了当老虎机模型在系统上持续接收新的奖励数据进行训练时的情况。在这种情况下，系统接收到了六百个新奖励：

```
/usr/bin/python train-vw.py --cfa_type dr --epsilon 0.1 --exploration_policy cover --num_arms 2 --num_policies 3
INFO:root:channels ['pretrained_model', 'training']
INFO:root:hps: {'cfa_type': 'dr', 'epsilon': 0.1, 'exploration_policy': 'cover', 'num_arms': 2, 'num_policies': 3}
INFO:root:Loading model from /opt/ml/input/data/pretrained_model/vw.model
INFO:VW CLI:creating an instance of VWModel
INFO:VW CLI:successfully created VWModel
INFO:VW CLI:command: ['vw', '--cb_explore', '2', '--cover', '3', '-i', '/opt/ml/input/data/pretrained_model/vw.model', '-f', '/opt/ml/model/vw.model', '--save_resume', '-p', '/dev/stdout']
INFO:VW CLI:Started VW process!
INFO:root:Processing training data: [PosixPath('/opt/ml/input/data/training/local-joined-data-1605218616.csv')]
finished run
number of examples = 600
INFO:root:Model learned using 600 training experiences.
INFO     Reporting training SUCCESS
```

假设我们想比较两个BERT模型：BERT模型1和BERT模型2。我们将重用我们在[第7章](https://github.com/your-repo/chapter7)中为BERT模型1训练的模型。该模型的训练准确率接近93%，验证准确率约为50%。考虑到随机猜测五个类别的概率是20%，50%的准确率并不算差。对于BERT模型2，我们训练了一个模型，其训练和验证准确率略低，约为40%。

我们部署了这两个BERT模型和一个全新的多臂老虎机。在生产环境中运行这些模型后，我们分析了多臂老虎机用于选择模型1或模型2的最新概率。动作概率是衡量在当前奖励信息和上下文下，选择模型1或模型2是最佳选择的概率。BERT模型1的平均动作概率为0.743，BERT模型2为0.696。根据较高的动作概率，BERT模型1在此情况下更受青睐。图9-16显示了多臂老虎机用于所有预测的动作概率图。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_349_0.png)

图9-16. 多臂老虎机动作概率。

样本概率是衡量老虎机根据探索策略、当前奖励信息和上下文选择模型1或模型2的概率。动作概率和样本概率的组合决定了老虎机将使用哪个BERT模型来对评论文本进行分类。我们的老虎机用于BERT模型1的平均样本概率为0.499，用于BERT模型2的为0.477。根据较高的样本概率，BERT模型1在此情况下更受青睐。

图9-17显示了多臂老虎机在所有预测中用于在BERT模型1和BERT模型2之间进行选择的样本概率。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_350_0.png)

图9-17. 多臂老虎机样本概率。

我们还注意到两个变体之间的流量发生了转移，如图9-18所示。模型2最初获得了所有流量，但随着多臂老虎机由于更高的奖励而开始青睐模型1，导致更高的样本概率，模型2获得的流量逐渐减少。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_350_1.png)

图9-18. BERT模型1和BERT模型2之间的流量分配。

我们看到BERT模型1（现有模型）比挑战者模型BERT模型2具有优势。在这种情况下，我们选择将模型1保留在生产环境中，而不是用BERT模型2替换它。

让我们分析奖励与遗憾，并确保我们的模型适当地进行利用和探索，没有在探索过程中放弃太多。我们分配奖励：如果模型正确预测了星级评分，则奖励为1；如果预测错误，则奖励为0。因此，奖励与模型准确率挂钩。平均奖励为0.472，这并非巧合，是我们在第7章中训练的BERT模型1和BERT模型2的验证准确率的混合。图9-19显示了所有预测的滚动一百次平均奖励图。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_351_0.png)

图9-19. 我们实验的滚动一百次平均奖励。

所有这些图表表明，老虎机最初通过向BERT模型1和BERT模型2发送流量来探索动作空间，找到一个早期的赢家，并利用BERT模型2直到大约230次预测。然后它再次开始探索，直到大约330次预测，此时它开始再次利用BERT模型2，直到第500次预测，此时它可能又会开始探索。

这种利用与探索之间的权衡由所选的探索策略控制，是A/B测试和多臂老虎机测试之间的关键区别。使用激进的探索策略，我们会看到老虎机探索空间并降低平均奖励。这里，我们使用的是自调优的在线覆盖探索策略。

老虎机帮助我们最小化在生产中部署表现不佳的模型的遗憾，并为我们提供关于BERT模型在真实世界数据上性能的近实时洞察。如果我们的某个BERT模型表现不佳，我们可以将其从实验中移除——甚至可以添加新的模型变体，老虎机将使用我们选择的探索策略开始探索这些新变体。

我们可以使用框架文档中描述的超参数来调整我们的Vowpal Wabbit老虎机模型。有关Vowpal Wabbit的更多信息，请参阅其文档。

在线覆盖探索策略的超参数，请参阅[Vowpal Wabbit文档](https://vowpalwabbit.org/)。

我们还可以提供历史数据，在初始部署到生产环境之前对强化学习模型进行预训练。这为我们的模型提供了动作和样本概率的初始值，可能减少强化学习模型从零开始学习动作和样本空间时，初始探索阶段所造成的遗憾。

请记住，这只是一个几分钟内预测的示例。我们可能希望运行更长时间的实验，以更深入地了解哪个模型更适合我们的应用和用例。

## 监控模型性能并检测漂移

世界在我们周围不断变化。客户行为变化相对较快。应用团队正在发布新功能。Netflix目录因新内容而不断膨胀。欺诈者正在寻找巧妙的方法来盗刷我们的信用卡。一个不断变化的世界需要我们持续地重新训练和重新部署预测模型，以适应这些现实世界的漂移场景。

在第5章中，我们讨论了可能导致模型性能下降的各种漂移类型。通过自动记录SageMaker端点的输入（特征）和输出（预测），SageMaker Model Monitor会自动检测并衡量相对于所提供基线的漂移。然后，当漂移达到用户指定的阈值（该阈值基于我们训练模型时学习到的基线，并在模型部署期间指定）时，SageMaker Model Monitor会通知我们。

SageMaker Model Monitor使用统计方法（如Kullback–Leibler散度和L-infinity范数）来计算漂移。例如，对于L-infinity范数，SageMaker Model Monitor支持`linf_simple`和`linf_robust`。`linf_simple`方法基于两个分布累积分布函数之间的最大绝对差。`linf_robust`方法基于`linf_simple`，但在样本不足时使用。`linf_robust`公式基于双样本Kolmogorov–Smirnov检验。

## 启用数据捕获

SageMaker Model Monitor分析我们的模型预测（及其输入），以检测数据质量、模型质量、模型偏差或特征归因方面的漂移。第一步，我们需要为给定的端点启用数据捕获，如图9-20所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_353_0.png)

图9-20. 为给定端点启用数据捕获。

以下是启用数据捕获的代码。我们可以在DataCaptureConfig对象中定义所有配置选项。通过此配置，我们可以选择捕获请求负载、响应负载或两者。捕获配置适用于端点的所有模型生产变体：

```
from sagemaker.model_monitor import DataCaptureConfig

data_capture_config = DataCaptureConfig(
    enable_capture=True,
    sampling_percentage=100,
    destination_s3_uri='<S3_PATH>')
```

接下来，我们在model.deploy()调用中传入DataCaptureConfig：

```
predictor = model.deploy(
    initial_instance_count=1,
    instance_type='ml.m5.xlarge',
    endpoint_name=endpoint_name,
    data_capture_config=data_capture_config)
```

我们现在正在将所有推理请求和预测结果捕获到指定的S3目标位置。

## 理解基线和漂移

在第5章中，我们探索了数据集并可视化了每个product_category和star_rating的评论分布。我们将使用这些数据创建基线分布指标，与我们的SageMaker模型端点看到的实时分布进行比较。图9-21显示了每个产品类别的评论数量。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_354_0.png)

图9-21. 我们数据中每个产品类别的评论数量是输入特征分布的一个示例基线。

这代表了用于训练我们模型的product_category输入特征的基线分布。SageMaker Model Monitor捕获我们的SageMaker模型端点看到的实际模型输入分布，与训练期间使用的基线分布进行比较，并生成一个漂移指标，用于衡量我们模型输入分布中的协变量偏移。

如果测量到的漂移超过了我们指定的阈值，SageMaker Model Monitor将通知我们，并可能重新训练和重新部署基于最新输入数据分布训练的更新模型版本。图9-22显示了第5章中每个product_category和star_rating的数据基线分布。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_355_0.png)

图9-22. 我们训练数据中star_rating标签的分布是目标分布的一个示例基线。

我们可以使用SageMaker Model Monitor的数据质量监控功能检测模型输入分布中的协变量偏移。我们还可以使用SageMaker Model Monitor的模型质量监控功能检测概念偏移，该功能将实时预测与SageMaker Model Monitor在实时预测中捕获的相同模型输入的真实标签进行比较。这些真实标签由人类在离线的人机协作工作流中提供，例如使用第3章中描述的Amazon A2I和SageMaker Ground Truth。

此外，SageMaker Model Monitor的模型质量功能可以监控、衡量和检测模型偏差、特征重要性和模型可解释性方面的漂移。每种漂移都是相对于从我们训练模型生成的基线来衡量的。这些基线提供给每个启用了SageMaker Model Monitor的SageMaker端点。

## 监控已部署SageMaker端点的数据质量

我们的模型学习并适应训练数据的统计特征。如果我们的在线模型接收的数据的统计特征偏离了该基线，模型质量将会下降。我们可以使用第5章中讨论的Deequ创建数据质量基线。Deequ分析输入数据，并为每个输入特征创建模式约束和统计信息。我们可以识别缺失值并检测相对于该基线的协变量偏移。SageMaker Model Monitor使用Deequ为数据质量监控创建基线。

### 创建基线以衡量数据质量

数据质量基线帮助我们检测在线模型输入的统计特征相对于所提供基线数据的漂移。我们通常使用训练数据创建第一个基线，如图9-23所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_356_0.png)

训练数据集模式和推理数据集模式必须完全匹配，包括特征数量以及它们传递给推理的顺序。我们现在可以启动一个SageMaker处理作业，以建议一组基线约束并生成数据统计信息，如下所示：

```
from sagemaker.model_monitor import DefaultModelMonitor
from sagemaker.model_monitor.dataset_format import DatasetFormat

my_default_monitor = DefaultModelMonitor(
    role=role,
    instance_count=1,
    instance_type='ml.m5.xlarge',
    volume_size_in_gb=20,
    max_runtime_in_seconds=3600,
)

my_default_monitor.suggest_baseline(
    baseline_dataset='s3://my_bucket/path/some.csv',
    dataset_format=DatasetFormat.csv(header=True),
    output_s3_uri='s3://my_bucket/output_path/',
    wait=True
)
```

基线作业完成后，我们可以查看生成的统计信息：

```
import pandas as pd

baseline_job = my_default_monitor.latest_baselining_job

statistics = pd.io.json.json_normalize(
    baseline_job.baseline_statistics().body_dict["features"])
```

以下是我们review_body预测输入的统计信息示例：

```
"name" : "Review Body",
"inferred_type" : "String",
"numerical_statistics" : {
    "common" : {
        "num_present" : 1420,
        "num_missing" : 0
    }, "data" : [ [ "I love this item.", "This item is OK", ... ] ]
```

我们可以如下查看生成的约束：

```
constraints = pd.io.json.json_normalize(
    baseline_job.suggested_constraints().body_dict["features"])
```

以下是我们review_body预测输入的约束定义示例：

```
{
    "name" : "Review Body",
    "inferred_type" : "String",
    "completeness" : 1.0
}
```

在此示例中，如果review_body存在缺失值，该约束将触发警报。有了基线，我们现在可以创建和调度数据质量监控作业。

### 调度数据质量监控作业

SageMaker Model Monitor使我们能够按计划持续监控从端点收集的数据。我们可以使用Create Monitoring Schedule API定义一个周期性间隔来创建调度。与数据质量基线作业类似，SageMaker Model Monitor启动一个SageMaker处理作业，将当前分析的数据集与基线统计信息进行比较，并约束条件。最终生成一份违规报告。此外，SageMaker Model Monitor 会将每个特征的指标发送到 CloudWatch，如图 9-24 所示。

我们可以使用 `my_default_monitor.create_monitoring_schedule()` 为端点创建模型监控计划。在监控计划的配置中，我们指向基线统计信息和约束条件，并定义一个 cron 计划：

```python
from sagemaker.model_monitor import DefaultModelMonitor
from sagemaker.model_monitor import CronExpressionGenerator

mon_schedule_name = 'my-model-monitor-schedule'

my_default_monitor.create_monitoring_schedule(
    monitor_schedule_name=mon_schedule_name,
    endpoint_input=predictor.endpoint,
    output_s3_uri=s3_report_path,
    statistics=my_default_monitor.baseline_statistics(),
    constraints=my_default_monitor.suggested_constraints(),
    schedule_cron_expression=CronExpressionGenerator.hourly(),
    enable_cloudwatch_metrics=True,
)
```

SageMaker Model Monitor 现在会按计划间隔运行，并根据基线分析捕获的数据。该作业会生成一份违规报告，并将报告与收集数据的统计报告一起存储在 Amazon S3 中。

一旦监控作业开始执行，我们可以使用 `list_executions()` 查看所有执行情况：

```python
executions = my_monitor.list_executions()
```

SageMaker Model Monitor 作业应以以下状态之一退出：

- **Completed**
  监控执行完成，未发现违规。
- **CompletedWithViolations**
  监控执行完成，但发现了约束违规。
- **Failed**
  监控执行失败，可能是由于角色权限不正确或基础设施问题。
- **Stopped**
  作业超出了指定的最大运行时间或被手动停止。

我们可以使用预处理和后处理脚本创建自己的自定义监控计划和流程。我们也可以构建自己的分析容器。

## 检查数据质量结果

随着监控数据被收集并持续与数据质量基线进行比较，我们现在处于一个更好的位置来决定如何改进模型。根据模型监控结果，我们可能会决定重新训练并重新部署模型。在这最后一步中，我们可视化并解释数据质量监控结果，如图 9-25 所示。

图 9-25. 可视化并解释数据质量监控结果。

让我们查询生成报告的位置：

```python
report_uri = latest_execution.output.destination
print('Report Uri: {}'.format(report_uri))
```

接下来，我们可以列出生成的报告：

```python
from urllib.parse import urlparse

s3uri = urlparse(report_uri)
report_bucket = s3uri.netloc
report_key = s3uri.path.lstrip('/')

print('Report bucket: {}'.format(report_bucket))
print('Report key: {}'.format(report_key))

s3_client = boto3.Session().client('s3')

result = s3_client.list_objects(Bucket=report_bucket,
                               Prefix=report_key)

report_files = [report_file.get("Key") for report_file in
                result.get('Contents')]
```

```python
print("Found Report Files:")
print("\n ".join(report_files))
```

输出：

```
s3://<bucket>/<prefix>/constraint_violations.json
s3://<bucket>/<prefix>/constraints.json
s3://<bucket>/<prefix>/statistics.json
```

我们已经查看了 *constraints.json* 和 *statistics.json*，所以让我们分析违规情况：

```python
violations = my_default_monitor.latest_monitoring_constraint_violations()

violations = pd.io.json.json_normalize(
    violations.body_dict["violations"])
```

以下是我们 *review_body* 输入的示例违规：

```json
{
    "feature_name" : "review_body",
    "constraint_check_type" : "data_type_check",
    "description" : "Value: 1.0 meets the constraint requirement"
}, {
    "feature_name" : "review_body",
    "constraint_check_type" : "baseline_drift_check",
    "description" : "Numerical distance: 0.2711598746081505 exceeds
        numerical threshold: 0"
}
```

为了找到这种数据质量漂移的根本原因，我们希望检查模型输入，并检查可能最近引入的任何上游应用程序错误（或特性）。例如，如果应用程序团队添加了一组我们的模型未训练过的新产品类别，模型对这些特定产品类别的预测可能会很差。在这种情况下，SageMaker Model Monitor 会检测到模型输入中的协变量偏移，通知我们，并可能重新训练和重新部署模型。

作为一个极端的例子，假设应用程序团队开始将表情符号作为主要的评论机制。鉴于我们的评论分类器没有在包含表情符号的词汇表上进行训练，模型对包含表情符号的评论的预测可能会很差。在这种情况下，SageMaker Model Monitor 会通知我们评论语言分布的变化。然后我们可以重新训练并重新部署一个理解表情符号语言的更新模型。

## 监控已部署 SageMaker 端点的模型质量

我们还可以使用 SageMaker Model Monitor 来检测模型质量指标（如准确率）的漂移。SageMaker Model Monitor 将在线模型预测与提供的真实标签进行比较。模型质量监控可用于检测概念漂移。

输入数据由 SageMaker Model Monitor 使用实时数据捕获功能捕获。这些数据被保存到 S3 中，并由人工离线标记。然后，模型质量作业会按照我们定义的时间表比较离线数据。如果模型质量下降，SageMaker Model Monitor 将通知我们，并可能重新训练和重新部署模型，包括人工标记的真实标签数据。请注意，由于需要人工交互，真实标签的可用性可能会延迟。图 9-26 展示了使用人工提供的离线真实标签进行模型质量漂移检测的高级概述。

在这里，模型质量作业将人工选择的实际真实 *star_rating* 与模型端点预测的 *star_rating* 进行比较。该作业计算混淆矩阵和标准的多类别分类指标，包括准确率、精确率、召回率等：

```json
"multiclass_classification_metrics" : {
    "confusion_matrix" : {
        ...
    },
    "accuracy" : {
        "value" : 0.6288167938931297,
        "standard_deviation" : 0.00375663881299405
    },
    ...
}
```

在我们开始监控模型质量之前，我们需要创建一个基线。

## 创建用于衡量模型质量的基线

模型质量基线作业将模型的预测与我们存储在 S3 中提供的真实标签进行比较。然后，基线作业计算相关的模型质量指标，并建议适用的约束条件以识别漂移。

我们首先创建一个 `ModelQualityMonitor`，如下所示：

```python
from sagemaker.model_monitor import ModelQualityMonitor

model_quality_monitor = ModelQualityMonitor(
    role=role,
    instance_count=1,
    instance_type='ml.m5.xlarge',
    volume_size_in_gb=20,
    max_runtime_in_seconds=1800,
    sagemaker_session=sess
)
```

然后，我们可以使用 `suggest_baseline` 启动基线作业，如下所示：

```python
job = model_quality_monitor.suggest_baseline(
    job_name=baseline_job_name,
    baseline_dataset=baseline_dataset_uri,
    dataset_format=DatasetFormat.csv(header=True),
    output_s3_uri = baseline_results_uri,
    problem_type='MulticlassClassification',
    inference_attribute= 'prediction',
    probability_attribute= 'probability',
    ground_truth_attribute= 'star_rating')
```

作业完成后，我们可以在指定的 S3 输出路径中的 `constraints.json` 文件中查看建议的约束条件。在我们的示例中，该文件将包含我们多类别分类模型的建议约束。请务必检查约束条件，并在需要时进行调整。然后，我们将在安排模型质量监控作业时将约束条件作为参数传递：

```json
{
    "version" : 0.0,
```

"multiclass_classification_constraints" : {
  "weighted_recall" : {
    "threshold" : 0.5714285714285714,
    "comparison_operator" : "LessThanThreshold"
  },
  "weighted_precision" : {
    "threshold" : 0.6983172269629505,
    "comparison_operator" : "LessThanThreshold"
  },
  ...
}

## 安排模型质量监控任务

模型质量监控任务遵循与数据质量监控任务相同的调度步骤。需要记住的一个区别是，模型质量监控任务假定已获取预测结果的真实标签可用。由于需要人工提供真实标签，我们需要处理潜在的延迟。因此，模型质量监控任务提供了额外的 `StartOffset` 和 `EndOffset` 参数，它们分别从任务的开始和结束时间中减去指定的偏移量。

例如，如果我们从数据捕获后一天开始提供真实标签，我们可以通过为监控任务指定 `StartOffset` 为 `-P3D` 和 `EndOffset` 为 `-P1D` 来授予三天的窗口期，用于标记真实数据。假设真实数据在此时间内被标记，该任务将分析从三天前到一天前的数据。然后，该任务将真实标签与捕获的模型预测合并，并计算分布漂移。

我们可以按如下方式创建模型质量监控任务：

```
sm = boto3.Session().client(service_name='sagemaker', region_name=region)

sm.create_model_quality_job_definition(
    JobDefinitionName=<NAME>,
    ModelQualityBaselineConfig={...},
    ModelQualityAppSpecification={...},
    ModelQualityJobInput={...
        'EndpointInput': {...},
        'GroundTruthS3Input': {...}},
    ModelQualityJobOutputConfig={...},
    JobResources={...}
    NetworkConfig={...},
    RoleArn=<IAM_ROLE_ARN>)
```

我们为 `ModelQualityMonitor` 定义监控计划如下：

```
model_quality_monitor.create_monitoring_schedule(
    endpoint_input=<ENDPOINT_NAME>,
    ground_truth_input=<S3_INPUT_PATH>,
    problem_type='MulticlassClassification',
    record_preprocessor_script=<S3_PRE_SCRIPT_PATH>,
    post_analytics_processor_script=<S3_POST_SCRIPT_PATH>,
    output_s3_uri=<S3_OUTPUT_PATH>,
    constraints=<S3_CONSTRAINTS_PATH>,
    monitor_schedule_name=<NAME>,
    schedule_cron_expression=<SCHEDULE>,
    enable_cloudwatch_metrics=True)
```

`ModelQualityMonitor` 现在按计划间隔运行，并将基于捕获的数据和真实标签的模型质量指标与基线进行比较。我们可以在 Amazon S3 中检查约束违规报告。

## 检查模型质量监控结果

`ModelQualityMonitor` 将约束违规存储在 Amazon S3 中。我们可以在 SageMaker Studio 中直接比较基线和观察到的模型质量指标，如图 9-27 所示，或者使用以下代码以编程方式检查约束违规。基线平均准确率在顶部，当前平均准确率在底部。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_365_0.png)

```
import pandas as pd

latest_exec = model_quality_monitor.list_executions()[-1]

report_uri = \
    latest_exec.describe()\
    ["ProcessingOutputConfig"]["Outputs"][0]["S3Output"]["S3Uri"]

pd.options.display.max_colwidth = None

violations = \
    latest_exec.constraint_violations().body_dict["violations"]
pd.json_normalize(violations)
```

## 监控已部署 SageMaker 端点的偏差漂移

尽管我们已经清除了训练数据中的偏差，并采取措施减轻了训练模型中的偏差，但偏差仍然可能在已部署的模型中引入。如果模型看到的数据与训练数据具有不同的分布，就会发生这种情况。新数据也可能导致模型为输入特征分配不同的权重。SageMaker Clarify 与 SageMaker Model Monitor 集成，帮助我们检测已部署模型中的偏差漂移。

## 创建基线以检测偏差

SageMaker Clarify 持续监控已部署模型的偏差指标，如果这些指标超过定义的阈值，则会发出警报。我们首先按如下方式创建 `ModelBiasMonitor`：

```
from sagemaker.model_monitor import ModelBiasMonitor

model_bias_monitor = ModelBiasMonitor(
    role=role,
    sagemaker_session=sagemaker_session,
    max_runtime_in_seconds=1800,
)
```

与第 7 章中使用 SageMaker Clarify 检测训练后模型偏差类似，我们需要指定 `DataConfig`、`BiasConfig` 和 `ModelConfig`，后者指向用于推理的模型。`ModelPredictedLabelConfig` 再次指定如何解析模型预测：

```
from sagemaker import clarify

data_config = clarify.DataConfig(
    s3_data_input_path=validation_dataset,
    s3_output_path=model_bias_baselining_job_result_uri,
    label='star_rating',
    headers=['review_body', 'product_category', ...],
    dataset_type='text/csv')

bias_config = clarify.BiasConfig(
    label_values_or_threshold=[5, 4],
    facet_name='product_category',
    facet_values_or_threshold=['Gift Card'],
    group_name='product_category')

model_config = clarify.ModelConfig(
    model_name=model_name,
    instance_type='ml.m5.4xlarge',
    instance_count=1,
    content_type='text/csv',
    accept_type='application/jsonlines')

predictions_config = clarify.ModelPredictedLabelConfig(label='predicted_label')
```

通过此配置，我们可以创建并启动模型偏差基线任务：

```
model_bias_monitor.suggest_baseline(
    model_config=model_config,
    data_config=data_config,
    bias_config=bias_config,
    model_predicted_label_config=model_predicted_label_config,
)
```

通过调用 `suggest_baseline()`，我们启动一个 SageMaker Clarify 处理任务来生成约束。一旦任务完成并获得偏差基线，我们就可以创建偏差漂移监控任务和计划。

## 安排偏差漂移监控任务

监控器将自动从基线任务中获取结果作为其模型偏差分析配置。如果我们没有运行基线任务，也可以手动创建分析配置：

```
model_bias_monitor.create_monitoring_schedule(
    analysis_config=analysis_config,
    output_s3_uri=s3_report_path,
    endpoint_input=EndpointInput(
        endpoint_name=endpoint_name,
        destination="/opt/ml/processing/input/endpoint",
        start_time_offset="-PT1H",
        end_time_offset="-PT0H",
        probability_threshold_attribute=<THRESHOLD>,
    ),
    ground_truth_input=ground_truth_upload_path,
    schedule_cron_expression=schedule_expression,
)
```

请注意，模型偏差监控器也使用提供的真实标签数据。偏差监控任务将真实标签与捕获的模型预测合并，并使用组合作为其验证数据集。偏差漂移监控结果再次存储在 Amazon S3 中。

## 检查偏差漂移监控结果

我们在 SageMaker Studio 中检查每个受监控端点的偏差和漂移结果，如图 9-28 所示，或使用以下代码以编程方式检查：

```
schedule_desc = model_bias_monitor.describe_schedule()

exec_summary = schedule_desc.get("LastMonitoringExecutionSummary")

if exec_summary and exec_summary["MonitoringExecutionStatus"] in \
    ["Completed", "CompletedWithViolations"]:

    last_exec = model_bias_monitor.list_executions()[-1]
    last_exec_report_uri = last_exec.output.destination
    last_exec_report_files = \
        sorted(S3Downloader.list(last_exec_report_uri))

last_exec = None
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_368_0.png)

图 9-28. SageMaker Studio 端点详细信息显示偏差漂移监控结果。

如果偏差漂移监控器检测到与其基线相比的任何违规，我们可以按如下方式列出违规：

```
if last_exec:
    model_bias_violations = last_exec.constraint_violations()
if model_bias_violations:
    print(model_bias_violations.body_dict)
```

## 监控已部署 SageMaker 端点的特征归因漂移

与模型偏差漂移类似，SageMaker Clarify 会随时间监控对预测产生贡献的特征。特征归因有助于解释模型预测。如果特征归因的排名发生变化，SageMaker Clarify 会发出特征归因漂移警报。SageMaker Clarify 实现了一种与模型无关的方法，称为 *SHAP*，用于分析全局和局部特征重要性。SHAP 的灵感源于博弈论，它生成多个仅在一个特征上有所不同的数据集。SHAP 使用训练好的模型来获取每个生成数据集的模型预测结果。该算法将结果与预先计算的基线统计信息进行比较，以推断每个特征对预测目标的重要性。

## 创建用于监控特征归因的基线

特征归因基线作业可以利用与模型偏差基线作业相同的数据集：

```python
model_explainability_data_config = DataConfig(
    s3_data_input_path=validation_dataset,
    s3_output_path=model_explainability_baselining_job_result_uri,
    label='star_rating',
    headers=['review_body', 'product_category', ...],
    dataset_type='text/csv')
```

SageMaker Clarify 使用 SHAP 进行模型解释。因此，我们需要提供一个 SHAPConfig，如下所示：

```python
# 使用测试数据集的平均值作为 SHAP 基线
test_dataframe = pd.read_csv(test_dataset, header=None)
shap_baseline = [list(test_dataframe.mean())]

shap_config = SHAPConfig(
    baseline=shap_baseline,
    num_samples=100,
    agg_method="mean_abs",
    save_local_shap_values=False,
)
```

`shap_baseline` 需要包含一个行列表，用作基线数据集，或者一个指向基线数据集的 S3 对象 URI。数据应仅包含特征列，不包含标签列。`num_samples` 指定在 Kernel SHAP 算法中使用的样本数量。`agg_method` 定义全局 SHAP 值的聚合方法。我们可以选择 `mean_abs`（SHAP 绝对值的平均值）、`median`（所有 SHAP 值的中位数）或 `mean_sq`（SHAP 值的平方平均值）。

然后，我们可以按如下方式启动特征归因基线作业：

```python
model_explainability_monitor.suggest_baseline(
    data_config=model_explainability_data_config,
    model_config=model_config,
    explainability_config=shap_config,
)
```

通过调用 `suggest_baseline()`，我们启动一个 SageMaker Clarify 处理作业来生成约束条件。一旦基线作业完成，我们可以按如下方式查看建议的约束条件：

```python
model_explainability_constraints = \
    model_explainability_monitor.suggested_constraints()
```

现在，我们可以创建一个特征归因漂移监控作业并设置计划。

## 安排特征归因漂移监控作业

监控器将自动获取基线作业的结果作为其特征归因分析配置。如果我们尚未运行基线作业，也可以手动创建分析配置：

```python
model_explainability_monitor.create_monitoring_schedule(
    output_s3_uri=s3_report_path,
    endpoint_input=endpoint_name,
    schedule_cron_expression=schedule_expression,
)
```

## 检查特征归因漂移监控结果

我们可以按如下方式检查特征归因漂移监控结果：

```python
schedule_desc = model_explainability_monitor.describe_schedule()

exec_summary = schedule_desc.get("LastMonitoringExecutionSummary")

if exec_summary and exec_summary["MonitoringExecutionStatus"] in \
    ["Completed", "CompletedWithViolations"]:

    last_exec = model_explainability_monitor.list_executions()[-1]
    last_exec_report_uri = last_exec.output.destination

    last_exec_report_files = sorted(S3Downloader.list(last_exec_report_uri))

else:
    last_exec = None
```

如果特征归因漂移监控器检测到与其基线相比的任何违规行为，我们可以按如下方式列出违规项：

```python
if last_exec:
    explainability_violations = last_exec.constraint_violations()
```

```python
if explainability_violations:
    print(explainability_violations.body_dict)
```

我们还可以在 SageMaker Studio 的端点详细信息中找到每个受监控端点的可解释性结果，如图 9-29 所示。此外，我们可以看到一个图表，可视化了前 10 个特征的变化，如图 9-30 所示。

![图 9-29. SageMaker Studio 端点详细信息显示模型可解释性监控结果，在生成报告时显示“无问题”。](img/9bd647f63ec7996208e1a8053ccf3d1a_371_0.png)

![图 9-30. SageMaker Studio 端点详细信息显示前 10 个特征的变化，其中 review_body、review_headline、product_category、product_title 和 total_votes 是前 5 个。](img/9bd647f63ec7996208e1a8053ccf3d1a_371_1.png)

既然我们已经对模型进行了详细的监控，我们就可以构建额外的自动化流程。我们可以利用 SageMaker Model Monitor 与 CloudWatch 的集成，在基线漂移警报触发时执行操作，例如模型更新、训练数据更新或模型的自动重新训练。

## 使用 SageMaker Batch Transform 执行批量预测

Amazon SageMaker Batch Transform 允许我们对 S3 中的数据批次进行预测，而无需设置 REST 端点。批量预测也称为“离线”预测，因为它们不需要在线的 REST 端点。通常适用于可以容忍更高延迟和较低新鲜度的高吞吐量工作负载，批量预测服务器通常不像实时预测服务器那样每天运行 24 小时。它们在一批数据上运行几个小时，然后关闭——因此得名“批量”。SageMaker Batch Transform 管理执行推理所需的所有资源，包括作业完成后集群的启动和终止。

例如，如果我们的电影目录每天只变化几次，我们可能只需每晚运行一个批量预测作业，该作业使用当天新电影和用户活动训练的新推荐模型。由于我们只在晚上更新一次推荐，因此我们的推荐在一天中会有些过时。然而，我们的总体成本被最小化，更重要的是，成本是可预测的。

另一种选择是随着每部新电影加入或离开我们的电影目录，在全天持续重新训练和重新部署新的推荐模型。这可能导致难以控制和预测的过度模型训练和部署成本。这类持续更新通常属于 Facebook 和 Netflix 等热门网站的“当前趋势”类别，这些网站提供实时内容推荐。我们将在讨论流数据分析时探讨这些类型的持续模型。

## 选择实例类型

与模型训练类似，实例类型的选择通常涉及延迟、吞吐量和成本之间的平衡。始终从较小的实例类型开始，仅在需要时增加。批量预测可能比实时端点预测更受益于 GPU，因为 GPU 在处理大批量数据时表现更好。但是，我们建议首先尝试 CPU 实例，以建立延迟、吞吐量和成本的基线。这里，我们使用一个高 CPU 实例集群：

```python
instance_type='ml.c5.18xlarge'
instance_count=5
```

## 设置输入数据

让我们指定输入数据。在我们的案例中，我们使用存储为 gzip 压缩文本文件的原始 TSV：

```python
# 指定输入数据
input_csv_s3_uri = \
    's3://{}/amazon-reviews-pds/tsv/'.format(bucket)
```

我们指定 `MultiRecord` 作为策略，以利用我们的多个 CPU。我们指定 `Gzip` 作为压缩类型，因为我们的输入数据是使用 gzip 压缩的。我们使用的是 TSV，因此 `text/csv` 是合适的 `accept_type` 和 `content_type`。并且由于我们的行由换行符分隔，我们使用 `Line` 作为 `assemble_with` 和 `split_type`：

```python
strategy='MultiRecord'
compression_type='Gzip'
accept_type='text/csv'
content_type='text/csv'
assemble_with='Line'
split_type='Line'
```

## 调整 SageMaker Batch Transform 配置

当我们启动批量转换作业时，我们的代码在 TensorFlow Serving 推理容器内的 HTTP 服务器中运行。请注意，TensorFlow Serving 原生支持单个请求上的数据批处理。

让我们利用 TensorFlow Serving 的内置批处理功能，将多条记录批处理以提高预测吞吐量——尤其是在处理大批量数据时表现良好的 GPU 实例上。设置以下环境变量以启用批处理：

```python
batch_env = {
    # 配置是否启用记录批处理。
    'SAGEMAKER_TFS_ENABLE_BATCHING': 'true',

    # 模型名称 - 这在多模型部署中很重要
    'SAGEMAKER_TFS_DEFAULT_MODEL_NAME': 'saved_model',

    # 配置等待完整批次的时间，以微秒为单位。
    'SAGEMAKER_TFS_BATCH_TIMEOUT_MICROS': '50000', # 微秒

    # 对应于 TensorFlow Serving 中的 "max_batch_size"。
    'SAGEMAKER_TFS_MAX_BATCH_SIZE': '10000',

    # SageMaker Web 服务器超时的秒数
    'SAGEMAKER_MODEL_SERVER_TIMEOUT': '3600', # 秒

    # 配置可以排队的批次数。
    'SAGEMAKER_TFS_MAX_ENQUEUED_BATCHES': '10000'
}
```

## 准备 SageMaker 批量转换任务

我们可以将预处理和后处理代码直接注入批量转换容器，以自定义预测流程。预处理代码在 *inference.py* 中指定，它将把请求从原始数据（即 *review_body* 文本）转换为机器可读的特征（即 BERT 令牌）。然后，这些特征被输入模型进行推理。模型预测结果随后通过 *inference.py* 中的后处理代码进行转换，将模型预测转换为人类可读的响应，然后再保存到 S3。图 9-31 详细展示了 SageMaker 批量转换的工作原理。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_374_0.png)

让我们设置批量转换器以使用我们稍后将展示的 *inference.py* 脚本。我们指定了在上一章中训练的分类器模型的 S3 位置：

```
batch_model = Model(entry_point='inference.py',
                     source_dir='src_tsv',
                     model_data=<TENSORFLOW_MODEL_S3_URI>,
                     role=role,
                     framework_version='<TENSORFLOW_VERSION>',
                     env=batch_env)

batch_predictor = batch_model.transformer(
    strategy=strategy,
    instance_type=instance_type,
    instance_count=instance_count,
    accept=accept_type,
    assemble_with=assemble_with,
    max_concurrent_transforms=max_concurrent_transforms,
    max_payload=max_payload, # This is in Megabytes
    env=batch_env)
```

以下是前面定义的批量转换任务所使用的 *inference.py* 脚本。该脚本包含一个用于请求处理的 *input_handler* 和一个用于响应处理的 *output_handler*，如图 9-32 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_375_0.png)

预处理处理器 *input_handler* 和后处理处理器 *output_handler* 与之前用于 SageMaker REST 端点的函数类似。*input_handler* 函数使用 Transformer 库将原始文本批次转换为 BERT 令牌。然后，SageMaker 将 *input_handler* 的这个批处理输出传递给我们的模型，模型生成批次预测。预测结果通过 *output_handler* 函数，该函数将预测转换为 JSON 响应。然后，SageMaker 将批次中的每个预测与其特定的输入行连接起来。这为传入的每一行生成一个单一、连贯的输出行。

## 运行 SageMaker 批量转换任务

接下来，我们将指定输入数据并启动实际的批量转换任务。请注意，我们的输入数据使用 *gzip* 压缩，因为批量转换任务支持多种压缩类型：

```
batch_predictor.transform(data=input_csv_s3_uri,
                        split_type=split_type,
                        compression_type=compression_type,
                        content_type=content_type,
                        join_source='Input',
                        experiment_config=experiment_config,
                        wait=False)
```

我们指定 `join_source='Input'` 以强制 SageMaker 在写入 S3 之前将我们的预测与原始输入连接起来。虽然此处未显示，但 SageMaker 允许我们使用 InputFilter 指定要传递到此批量转换过程的确切输入特征，并使用 OutputFilter 指定要写入 S3 的确切数据。这有助于减少开销、降低成本并提高批量预测性能。

如果我们同时使用 `join_source='Input'` 和 InputFilter，SageMaker 将把原始输入（包括被过滤掉的输入）与预测连接起来，以保持所有数据在一起。我们还可以过滤输出，以减少写入 S3 的预测文件的大小。整个流程如图 9-33 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_376_0.png)

## 查看批量预测结果

一旦批量转换任务完成，我们就可以查看生成的逗号分隔的 .out 文件，其中包含我们的 review_body 输入和 star_rating 预测，如下所示：

```
amazon_reviews_us_Digital_Software_v1_00.tsv.gz.out
amazon_reviews_us_Digital_Video_Games_v1_00.tsv.gz.out
```

以下是一些示例预测：

```
'This is the best movie I have ever seen', 5, 'Star Wars'
'This is an ok, decently-funny movie.', 3, 'Spaceballs'
'This is the worst movie I have ever seen', 1, 'Star Trek'
```

此时，我们已经执行了大量预测并生成了逗号分隔的输出文件。通过少量的应用程序代码（SQL、Python、Java 等），我们可以利用这些预测来驱动基于自然语言的应用程序，从而改善客户服务体验。

## AWS Lambda 函数和 Amazon API Gateway

我们还可以使用 Lambda 将模型部署为无服务器 API。当预测请求到达时，Lambda 函数加载模型并执行推理函数代码。模型可以直接从 Lambda 函数内部加载，也可以从 Amazon S3 和 EFS 等数据存储加载。Lambda 函数可从许多 AWS 服务调用，包括 Amazon Simple Queue Service 和 S3，以有效实现基于事件的预测。

我们可以使用 Lambda 的“预配置并发”功能将模型预加载到函数中，从而显著提高预测延迟。Amazon API Gateway 为应用程序身份验证、授权、缓存、速率限制和 Web 应用程序防火墙规则提供额外支持。图 9-34 展示了我们如何使用 Lambda 和 API Gateway 实现无服务器推理。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_377_0.png)

## 在边缘优化和管理模型

我们可以利用 Amazon SageMaker Neo 编译任务来优化我们的模型，使其适用于特定的硬件平台，例如 AWS Inferentia、NVIDIA GPU、Intel CPU 和 ARM CPU。SageMaker Neo 使我们免于手动调整模型以适应不同 CPU 和 GPU 架构或计算和存储资源有限的边缘设备平台中发现的特定硬件和软件配置。SageMaker Neo 编译器使用设备特定的指令集将模型转换为高效且紧凑的格式。这些指令直接在目标设备上执行低延迟的机器学习推理。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_378_0.png)

2019 年，AWS 将 SageMaker Neo 开源，允许处理器供应商、设备制造商和软件开发人员协作，将 ML 模型带到各种硬件优化平台。

一旦模型被 SageMaker Neo 编译，SageMaker Edge Manager 会对模型进行加密签名，将模型与轻量级运行时打包，并将模型包上传到 S3 存储桶以准备部署。SageMaker Edge Manager 管理所有已注册边缘设备上的模型，跟踪模型版本，收集健康指标，并定期捕获模型输入和输出以检测模型漂移和退化。

## 使用 TorchServe 部署 PyTorch 模型

TorchServe 是 AWS、Facebook 和 PyTorch 社区之间的开源协作项目。使用 TorchServe，我们可以像 TensorFlow Serving 一样，将 PyTorch 模型作为 REST 端点在生产环境中提供服务。SageMaker 提供了原生的 TorchServe 集成，使我们能够专注于预测请求的业务逻辑，而不是基础设施代码。

与我们之前创建的基于 TensorFlow Serving 的 SageMaker 端点类似，我们需要提供一个名为 *inference.py* 的基于 Python 的请求和响应处理器，以将来自 REST 请求的原始审查文本从 JSON 转换为 PyTorch 输入的 BERT 向量。此外，*inference.py* 需要将 PyTorch 的 *star_rating* 分类响应转换回 JSON，以返回给调用应用程序。以下是 *inference.py* 的相关代码片段：

```
def model_fn(model_dir):
    model_path = '{}/{}'.format(model_dir, MODEL_NAME)
    device = torch.device(
        'cuda' if torch.cuda.is_available() else 'cpu')
    config = DistilBertConfig.from_json_file(
        '/opt/ml/model/code/config.json')
```

model = DistilBertForSequenceClassification.from_pretrained(
    model_path, config=config)
model.to(device)
return model

def predict_fn(input_data, model):
    model.eval()
    data_str = input_data.decode('utf-8')
    jsonlines = data_str.split("\n")

    predicted_classes = []

    for jsonline in jsonlines:
        review_body = json.loads(jsonline)["features"][0]

        encode_plus_token = tokenizer.encode_plus(
            review_body,
            max_length=max_seq_length,
            add_special_tokens=True,
            return_token_type_ids=False,
            pad_to_max_length=True,
            return_attention_mask=True,
            return_tensors='pt',
            truncation=True)

        input_ids = encode_plus_token['input_ids']
        attention_mask = encode_plus_token['attention_mask']

        output = model(input_ids, attention_mask)

        softmax_fn = nn.Softmax(dim=1)
        softmax_output = softmax_fn(output[0])
        print("softmax_output: {}".format(softmax_output))

        _, prediction = torch.max(softmax_output, dim=1)

        predicted_class_idx = prediction.item()
        predicted_class = classes[predicted_class_idx]

        prediction_dict = {}
        prediction_dict['predicted_label'] = predicted_class

        jsonline = json.dumps(prediction_dict)

        predicted_classes.append(jsonline)

    predicted_classes_jsonlines = '\n'.join(predicted_classes)

    return predicted_classes_jsonlines

现在，让我们使用*inference.py*请求/响应处理器，将我们的模型部署为SageMaker端点：

```python
class StarRatingPredictor(Predictor):
    def __init__(self, endpoint_name, sagemaker_session):
        super().__init__(endpoint_name,
                         sagemaker_session=sagemaker_session,
                         serializer=JSONLinesSerializer(),
                         deserializer=JSONLinesDeserializer())
```

```python
model = PyTorchModel(model_data=<PYTORCH_MODEL_S3_URI>,
                     name=pytorch_model_name,
                     role=role,
                     entry_point='inference.py',
                     source_dir='code-pytorch',
                     framework_version='<PYTORCH_VERSION>',
                     predictor_cls=StarRatingPredictor)
```

```python
predictor = model.deploy(initial_instance_count=1,
                         instance_type='ml.m5.4xlarge',
                         endpoint_name=pytorch_endpoint_name,
                         wait=False)
```

现在，我们可以通过向评论分类器端点传递评论文本来进行预测：

```python
import json

inputs = [
    {"features": ["This is great!"]},
    {"features": ["This is OK."]},
    {"features": ["This is bad."]}
]

predicted_classes = predictor.predict(inputs)

for predicted_class in predicted_classes:
    print(predicted_class)
```

```
### OUTPUT ###

{'predicted_label': 5}
{'predicted_label': 3}
{'predicted_label': 1}
```

## 使用AWS Deep Java Library进行TensorFlow-BERT推理

让我们从AWS Deep Java Library (DJL)导入所需的Java库：

```java
import ai.djl.*;
import ai.djl.engine.*;
import ai.djl.inference.*;
import ai.djl.modality.*;
import ai.djl.modality.nlp.*;
import ai.djl.modality.nlp.bert.*;
import ai.djl.ndarray.*;
import ai.djl.repository.zoo.*;
import ai.djl.translate.*;
import ai.djl.training.util.*;
import ai.djl.util.*;
```

接下来，让我们下载预训练的DistilBERT TensorFlow模型：

```java
String modelUrl =
    "https://resources.djl.ai/demo/tensorflow/amazon_review_rank_classification.zip";
DownloadUtils.download(modelUrl,
        "build/amazon_review_rank_classification.zip",
        new ProgressBar());
Path zipFile = Paths.get("build/amazon_review_rank_classification.zip");
Path modelDir = Paths.get("build/saved_model");
if (Files.notExists(modelDir)) {
    ZipUtils.unzip(Files.newInputStream(zipFile), modelDir);
}
```

接下来，我们设置BERT分词器并定义转换器，将原始文本转换为BERT嵌入：

```java
// 准备词汇表
Path vocabFile = modelDir.resolve("vocab.txt");
SimpleVocabulary vocabulary = SimpleVocabulary.builder()
        .optMinFrequency(1)
        .addFromTextFile(vocabFile)
        .optUnknownToken("[UNK]")
        .build();
BertFullTokenizer tokenizer = new BertFullTokenizer(vocabulary, true);
int maxTokenLength = 64; // 截断的token长度

class MyTranslator implements Translator<String, Classifications> {

    private BertFullTokenizer tokenizer;
    private SimpleVocabulary vocab;
    private List<String> ranks;
    private int length;

    public MyTranslator(BertFullTokenizer tokenizer, int length) {
        this.tokenizer = tokenizer;
        this.length = length;
        vocab = tokenizer.getVocabulary();
        ranks = Arrays.asList("1", "2", "3", "4", "5");
    }

    @Override
    public Batchifier getBatchifier() {
        return new StackBatchifier();
    }

    @Override
    public NDList processInput(TranslatorContext ctx, String input) {
        List<String> tokens = tokenizer.tokenize(input);
        long[] indices = new long[length];
        long[] mask = new long[length];
        long[] segmentIds = new long[length];
        int size = Math.min(length, tokens.size());
        for (int i = 0; i < size; i++) {
            indices[i + 1] = vocab.getIndex(tokens.get(i));
        }
        Arrays.fill(mask, 0, size, 1);
        NDManager m = ctx.getNDManager();
        return new NDList(m.create(indices),
                m.create(mask),
                m.create(segmentIds));
    }

    @Override
    public Classifications processOutput(TranslatorContext ctx, NDList list) {
        return new Classifications(ranks, list.singletonOrThrow().softmax(0));
    }
}
```

最后，我们加载模型，并使用BERT和Java进行一些预测！

```java
MyTranslator translator = new MyTranslator(tokenizer, maxTokenLength);

Criteria<String, Classifications> criteria = Criteria.builder()
        .setTypes(String.class, Classifications.class)
        .optModelPath(modelDir) // 从模型目录加载模型
        .optTranslator(translator) // 使用自定义转换器
        .build();

ZooModel<String, Classifications> model = ModelZoo.loadModel(criteria);

String review = "It works great, but it takes too long to update";

Predictor<String, Classifications> predictor = model.newPredictor();
predictor.predict(review);
```

### OUTPUT

5

## 降低成本并提高性能

在本节中，我们将介绍多种降低成本并提高性能的方法，包括将多个模型打包到单个SageMaker部署容器中、利用基于GPU的弹性推理加速器、针对特定硬件优化我们训练好的模型，以及利用推理优化硬件（如AWS Inferentia芯片）。

## 删除未使用的端点并缩减利用不足的集群

SageMaker端点是长期运行的资源，很容易在成功的蓝/绿部署后被遗忘而继续运行。我们应该尽快移除未使用的资源。我们可以设置CloudWatch警报，在SageMaker端点未收到调用时通知我们。同样，如果SageMaker端点集群配置过度且利用不足，我们应记得缩减该集群。

## 在一个容器中部署多个模型

如果我们有大量相似的模型可以通过共享的服务容器提供服务——并且不需要同时访问所有模型——我们可以在单个SageMaker端点内部署多个模型。当存在大量访问频率较低的ML模型时，使用一个端点可以高效地服务推理流量，并实现显著的成本节约。

每个SageMaker端点都可以根据流量和资源利用率自动加载和卸载模型。例如，如果模型1的流量降为零，而模型2的流量激增，SageMaker将动态卸载模型1并加载另一个模型2实例。我们可以通过在预测请求中指定目标模型名称作为参数来调用特定的模型变体，如图9-35所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_383_0.png)

这使我们能够训练两个不同的特定类别TensorFlow模型——例如Digital_Software和Gift_Card——并将它们部署到单个端点以方便使用。

## 流水线与 MLOps

在前面的章节中，我们演示了如何执行典型机器学习流水线的每个独立步骤，包括数据摄取、分析和特征工程，以及模型训练、调优和部署。

在本章中，我们使用完整的机器学习操作（MLOps）解决方案 SageMaker Pipelines，将所有内容整合为可重复和自动化的流水线。我们还将讨论各种流水线编排选项，包括 AWS Step Functions、Kubeflow Pipelines、Apache Airflow、MLFlow 和 TensorFlow Extended（TFX）。

然后，我们将深入探讨如何在提交新代码、新数据到达或按固定计划时自动化我们的 SageMaker Pipelines。我们将描述当检测到已部署模型中的统计变化（如数据漂移或模型偏差）时，如何重新运行流水线。我们还将讨论人在回路工作流的概念，这有助于提高我们的模型准确性。

## 机器学习操作

完整的模型开发生命周期通常需要应用程序、数据科学和 DevOps 团队之间的密切协作，才能成功地将我们的模型投入生产，如图 10-1 所示。

## 总结

在本章中，我们将模型从研究实验室转移到最终用户应用领域。我们展示了如何使用现实世界中生产就绪的基础知识（如金丝雀发布、蓝/绿部署和 A/B 测试）来衡量、改进和部署我们的模型。我们演示了如何执行数据漂移、模型漂移和特征归因漂移检测。此外，我们执行了批量转换以提高离线模型预测的吞吐量。最后，我们提供了关于如何使用 SageMaker Neo、TensorFlow Lite、SageMaker 多模型端点以及推理优化硬件（如 EIA 和 AWS Inferentia）来降低成本和提高性能的技巧。

在第 10 章中，我们将特征工程、模型训练、模型验证和模型部署步骤整合到一个使用 SageMaker Pipelines、AWS Step Functions、Apache Airflow、Kubeflow 和各种其他开源选项的单一、统一和端到端的自动化流水线中。

## 使用推理优化硬件

AWS Inferentia 是一种推理优化芯片，被 Amazon “Inf” 实例类型使用。该芯片加速由 AWS Neuron 编译器生成的 16 位和 8 位浮点运算，以针对 AWS Inferentia 芯片和 SageMaker Neo 及 Neuron 运行时优化我们的模型（见图 9-38）。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_387_0.png)

## 使用 SageMaker Neo 和 TensorFlow Lite 优化训练模型

SageMaker Neo 接收一个训练好的模型，并执行一系列特定于硬件的优化，例如 16 位量化、图剪枝、层融合和常量折叠，以在最小精度损失的情况下实现高达 2 倍的模型预测速度提升。SageMaker Neo 适用于流行的 AI 和机器学习框架，包括 TensorFlow、PyTorch、Apache MXNet 和 XGBoost。

SageMaker Neo 解析模型、优化图、量化张量，并为各种目标环境（包括 Intel x86 CPU、NVIDIA GPU 和 AWS Inferentia）生成特定于硬件的代码，如图 9-36 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_385_0.png)

SageMaker Neo 支持 TensorFlow Lite（TFLite），这是一个轻量级、高度优化的 TensorFlow 运行时解释器和代码生成器，适用于内存和计算资源有限的小型设备。SageMaker Neo 使用 TFLite 转换器为 TensorFlow Lite 运行时解释器执行特定于硬件的优化，如图 9-37 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_386_0.png)

我们可以选择针对小尺寸进行优化（`tf.lite.Optimize.OPTIMIZE_FOR_SIZE`），针对低延迟进行优化（`tf.lite.Optimize_FOR_LATENCY`），或者在尺寸和性能之间取得平衡（`tf.lite.Optimize.DEFAULT`）。以下是执行 16 位量化的 TFLite 代码，在尺寸和性能之间取得平衡：

```python
import tensorflow as tf

converter = tf.lite.TocoConverter.from_saved_model('./tensorflow/')
converter.post_training_quantize = True
converter.optimizations = [tf.lite.Optimize.DEFAULT]
tflite_model = converter.convert()
tflite_model_path = './tflite/tflite_optimized_model.tflite'
model_size = open(tflite_model_path, "wb").write(tflite_model)
```

以下是预测代码，由于量化，预测时间实现了数量级的加速：

```python
import numpy as np
import tensorflow as tf

# Load TFLite model and allocate tensors.
interpreter = tf.lite.Interpreter(model_path=tflite_model_path)
interpreter.allocate_tensors()

# Get input and output tensors.
input_details = interpreter.get_input_details()
output_details = interpreter.get_output_details()

# Test model on random input data.
input_shape = input_details[0]['shape']
input_data = np.array(np.random.random_sample(input_shape),
                       dtype=np.float32)

interpreter.set_tensor(input_details[0]['index'], input_data)
interpreter.invoke()

output_data = interpreter.get_tensor(output_details[0]['index'])
print('Prediction: %s' % output_data)

### OUTPUT ###
5
```

## 附加基于 GPU 的弹性推理加速器

弹性推理加速器（EIA）是一种低成本、动态附加的、基于 GPU 的 SageMaker 实例附加组件。虽然独立的 GPU 实例非常适合在大型数据集上进行模型训练，但对于较小的批处理推理请求（消耗少量 GPU 资源）来说，它们通常过大。

虽然 AWS 提供了广泛的实例类型，具有不同的 GPU、CPU、网络带宽和内存组合，但我们的模型可能使用自定义组合。通过 EIA，我们可以从选择一个基础 CPU 实例开始，并添加 GPU，直到找到适合我们模型推理需求的正确平衡点。否则，我们可能被迫优化一组资源（如 CPU 和 RAM），而未充分利用其他资源（如 GPU 和网络带宽）。

以下是使用 EIA 部署相同模型的代码：

```python
import time
timestamp = '{}'.format(int(time.time()))
endpoint_config_name = '{}-{}'.format(training_job_name, timestamp)

variantA = production_variant(model_name='ModelA',
                              instance_type="ml.m5.large",
                              initial_instance_count=1,
                              variant_name='VariantA',
                              initial_weight=50,
                              accelerator_type='ml.eia2.medium')

variantB = production_variant(model_name='ModelB',
                              instance_type="ml.m5.large",
                              initial_instance_count=1,
                              variant_name='VariantB',
                              initial_weight=50)

endpoint_config = sm.create_endpoint_config(
    EndpointConfigName=endpoint_config_name,
    ProductionVariants=[variantA, variantB]
)

endpoint_name = '{}-{}'.format(training_job_name, timestamp)

endpoint_response = sm.create_endpoint(
    EndpointName=endpoint_name,
    EndpointConfigName=endpoint_config_name)
```

## 将多个模型部署到单个端点

为了方便和节省成本。以下是将两个模型部署到单个 SageMaker 端点的代码。

对于 TensorFlow，我们需要按如下方式打包模型：

```
├── multi
│   ├── model1
│   │   ├── <version number>
│   │   │   ├── saved_model.pb
│   │   │   ├── variables
│   │   │   │   └── ...
│   ├── model2
│   │   ├── <version number>
│   │   │   ├── saved_model.pb
│   │   │   ├── variables
│   │   │   │   └── ...
```

```python
from sagemaker.tensorflow.serving import Model, Predictor

# For endpoints with multiple models, we should set the default
# model name in this environment variable.
# If it isn't set, the endpoint will work, but the model
# it will select as default is unpredictable.
env = {
    'SAGEMAKER_TFS_DEFAULT_MODEL_NAME': 'model1' # <== This must match the directory
}

model_data = '{}/multi.tar.gz'.format(multi_model_s3_uri)
model = Model(model_data=model_data,
              role=role,
              framework_version='<TENSORFLOW_VERSION>',
              env=env)
```

## MLOps

MLOps 已经历了三个成熟度阶段：

- **MLOps v1.0**
  手动构建、训练、调优和部署模型

- **MLOps v2.0**
  手动构建和编排模型流水线

- **MLOps v3.0**
  当新数据到达或代码发生变更时，通过确定性触发器（如 GitOps）自动运行流水线；或者当模型性能开始因统计触发器（如漂移、偏差和可解释性分歧）而下降时自动运行。

在本章中，我们将描述 SageMaker 如何支持完整的 MLOps 策略，包括流水线编排、基于数据或代码变更的确定性自动化，以及基于漂移、偏差或可解释性变更的统计自动化。

## 软件流水线

在 21 世纪初，软件从业者开始使用持续集成（CI）和持续交付（CD）来自动构建、测试并将其软件模块直接、安全地部署到生产环境。CI 和 CD 促进了 DevOps 工程师与软件工程师之间的低摩擦协作。在 CI 和 CD 出现之前，软件工程师会将代码“隔墙抛给”DevOps 工程师，后者在预生产暂存环境中确认集成测试成功，并与质量保证（QA）团队协调后，才将软件推送到生产环境。图 10-2 展示了一个软件流水线的示例。

Jenkins 是一个流行的用于管理软件流水线的开源工具。凭借其丰富的插件架构，Jenkins 可以编排复杂的 CI/CD 软件流水线，并在流水线执行的任何阶段提供关于流水线健康状况的深入报告。对于大型代码库，流水线执行可能持续多日，且组件可能因各种原因失败。Jenkins 提供了重启任何失败组件并保持流水线运行的机制。然而，通常需要人工干预。Jenkins 也支持手动的人工介入反馈。

除了重启功能，像 Jenkins 这样复杂的流水线编排引擎还支持组件缓存策略，以提高流水线执行性能。例如，如果我们的流水线在集成测试步骤中因远程系统不可用而失败，编排引擎可以检测哪些流水线步骤已经运行，如果依赖项没有更改，则重用缓存的结果，重试失败的步骤，并继续执行流水线直至完成。

## 机器学习流水线

虽然 CI 和 CD 流水线主要是为了自动化软件开发生命周期并提高应用程序发布质量而构建的，但它们也可以改进机器学习发布。机器学习工程师和数据科学家寻求以最小的摩擦持续、重复地训练、测试和部署模型到生产环境。这让我们可以花更多时间在构建和实验新模型上，而不是手动用最新数据集重新训练和重新部署现有模型。

类似于 CI 和 CD 用于高效更新和改进生产环境中的软件，机器学习流水线自动执行机器学习的持续训练和 CD，以高效更新和改进生产环境中的模型。自动化、可重现和参数化的流水线有助于在整个过程中（从特征摄入和特征工程到模型训练和部署）维护和跟踪框架版本、容器运行时和硬件。

使用自动化的机器学习流水线，而不是手动的一次性 Python 脚本，将有助于减少可能潜入流水线任何步骤的细微错误。例如，对上游应用程序的微小更改可能会引入数据质量问题，例如星级评分超出了 1（最差）到 5（最好）之间的有界离散值范围。

虽然模型可能在使用低质量数据时看似训练成功，但如果将其推送到生产环境，可能会对我们的业务产生负面影响。通过在模型训练前自动执行数据质量检查，我们可以引发流水线异常，通知应用程序团队数据存在问题，并节省训练不良模型的成本。

我们还可以将机器学习流水线与制品和实验跟踪相结合，以实现模型的可重现性和审计。制品跟踪提供了已部署模型的完整血缘关系，一直追溯到模型训练期间使用的原始数据集版本。实验跟踪记录了训练期间使用的超参数以及训练结果，例如模型准确率。SageMaker Experiments 和 Lineage API 集成在整个 SageMaker 中，以处理这些场景。

可验证的机器学习流水线有助于解决模型退化问题。由于监控生产环境中的模型具有复杂性，模型退化是一个相对常见且工程化不足的场景。模型预测能力下降会导致评论分类不佳和错失商业机会。

通过使用 SageMaker Model Monitor 和 Clarify 持续监控我们的模型预测，我们可以检测数据分布的变化、模型偏差和模型可解释性——从而触发流水线重新训练和部署新的评论分类器模型。

图 10-3 展示了一个映射到 AWS 服务的示例机器学习流水线，包括 S3、Data Wrangler 和 SageMaker。

一旦流水线运行顺畅，我们可以通过添加并行流水线来提高实验速度，将同一模型的多个版本部署到生产环境，如图 10-4 所示。这可用于在线 A/B/C 测试或多臂老虎机（MAB）测试。

## 有效机器学习流水线的组成部分

仍然有许多机器学习流水线包含一个高摩擦步骤，即数据科学家将模型“隔墙抛给”DevOps 工程师或机器学习工程师进行部署。机器学习流水线已经准备好迎接在 21 世纪初震惊软件工程界的那场革命。

有效的机器学习流水线隐藏了流水线实现的细节，允许数据科学从业者专注于他们特定业务的数据科学问题。机器学习是持续的。我们自动化流程的程度越高，我们就越能自由地解决更多的业务问题。否则，我们会发现自己每次新数据到达时都要手动重新运行一次性脚本。虽然运行脚本相当简单，但监控或重启脚本需要认知负荷，而这些负荷本可以应用于更高价值的任务。

从“临时 Jupyter 笔记本”到“可重复的机器学习流水线”再到“生产集群”的能力，仍然是一个复杂、容易出错且工程化不足的工作流程。但是，我们将提供一些关于如何使用 AWS 最小化复杂性和减少错误的选项。

有效的机器学习流水线应包括以下内容：

- 以数据为中心的任务，例如数据摄入、数据版本控制、数据质量检查、数据预处理和特征工程。
- 模型构建任务，例如模型训练、模型质量检查和模型版本控制。
- 自动化模型部署、模型扩展、模型解释和偏差检测。
- 实验和血缘跟踪，以便追溯并从头开始重现任何模型版本。
- 自动获取新数据（S3 PutObject 事件）并重新训练——或者可能使用类似 cron 的计时器（每晚午夜）进行自动化。
- 反馈机制，以根据我们的业务目标和关键结果持续改进模型，例如在未来 12 个月内将客户满意度提高 10%。

根据我们的经验，数据质量问题是导致机器学习流水线不佳的首要原因。在第 5 章中，我们演示了如何使用 AWS Deequ 开源库对我们的数据执行数据质量检查，作为机器学习流水线的“第 0 步”。没有一致且符合预期的质量，我们的机器学习流水线充其量会快速失败并最小化成本。最坏的情况是，低质量的数据会产生低质量的模型，这些模型可能包含偏差并对我们的业务产生负面影响。

在机器学习探索的初始阶段，我们可能不需要流水线。流水线的刚性可能显得过于限制。流水线通常在我们准备好开始定期训练模型时部署。如果我们正在快速实验许多不同类型的特征、模型和超参数，我们可能希望留在研究实验室中，直到我们准备好长期自动化并获得定期流水线执行的好处，包括数据质量检查、血缘跟踪和基础设施扩展。然而，即使是最简单的流水线也可以帮助改进我们的模型探索。

## 有效机器学习流水线的步骤

以下是构成一个有效的、现代机器学习流水线的步骤集合。我们将在接下来的部分中演示如何使用 SageMaker Pipelines、AWS Step Functions、Airflow、Kubeflow 和其他开源选项在 AWS 中执行这些步骤中的每一个。

## 数据摄取与版本控制
从数据库、S3或流等数据源读取原始数据集。将数据集转换为后续流程步骤所需的格式（即CSV、Parquet等），并对原始数据集和转换后的数据集进行版本控制。

## 数据分析与验证
分析摄取数据集的质量和偏差。验证数据是否已准备好用于后续流程步骤。

## 特征工程
将数据集转换为后续流程步骤使用的特征，例如BERT嵌入。平衡数据集并将其拆分为训练集、验证集和测试集。将特征发布到特征存储库，供整个组织用于训练和推理。

## 模型训练与调优
使用前一流程步骤创建的特征以及特定于模型算法的一组超参数训练模型，使用已知的验证集拆分分析模型和超参数的准确性，并使用不同的超参数集重复此过程，直到模型准确性达到要求。

## 模型评估
使用已知的测试集拆分测试训练好的模型，计算其他指标（如混淆矩阵和曲线下面积），验证模型在测试集拆分不同部分（例如不同产品类别）上的偏差，并重新训练和调优以减少或消除偏差。

## 模型版本与部署
对训练好的模型连同超参数和数据集拆分进行版本控制，并将模型部署到生产环境，作为实时端点或批量预测作业。

## 模型反馈与偏差检测
根据业务指标（例如收入增长、成功欺诈检测等）分析模型性能，通过分析模型输入和输出（预测）相对于训练数据基线来检测训练-服务偏差，如果检测到偏差则重新训练模型。

# 使用SageMaker Pipelines进行流水线编排

SageMaker Pipelines是在AWS上实现AI和机器学习流水线最完整的方式。让我们为基于BERT的评论分类器构建一个流水线，并执行前面章节描述的许多步骤，包括数据摄取、特征工程、模型训练和模型部署，如图10-5所示。

![图10-5。使用SageMaker Pipeline训练、验证、创建和注册我们训练好的BERT模型。](img/9bd647f63ec7996208e1a8053ccf3d1a_397_0.png)

让我们使用SageMaker Python SDK以编程方式设置流水线，定义前面讨论的每个步骤。

# 创建实验以跟踪我们的流水线血缘

首先，我们创建一个实验和试验来跟踪和比较我们的流水线运行：

```python
import time
from smexperiments.experiment import Experiment

experiment_name = 'Experiment-{}'.format(int(time.time()))

experiment = Experiment.create(
    experiment_name=experiment_name,
    description='Amazon Customer Reviews BERT Pipeline Experiment',
    ...)

trial_name = 'trial-{}'.format(int(time.time()))

trial = Trial.create(trial_name=trial_name,
                     experiment_name=experiment_name,
                     ...)
```

# 定义我们的流水线步骤

我们流水线的第一步是使用SageMaker Processing Job将原始评论文本转换为BERT特征。我们将重用第6章中的同一个处理器，但将其包装在SageMaker Pipeline Python SDK的ProcessingStep中：

```python
experiment_config_prepare = {
    'ExperimentName': experiment_name,
    'TrialName': trial_name,
    'TrialComponentDisplayName': 'prepare'
}

from sagemaker.processing import ProcessingInput, ProcessingOutput
from sagemaker.workflow.steps import ProcessingStep

processing_step = ProcessingStep(
    name='Processing',
    code='preprocess-scikit-text-to-bert-feature-store.py',
    processor=processor,
    inputs=processing_inputs,
    outputs=processing_outputs,
    job_arguments=['--train-split-percentage',
                   str(train_split_percentage),
                   '--validation-split-percentage',
                   str(validation_split_percentage),
                   '--test-split-percentage',
                   str(test_split_percentage),
                   '--max-seq-length',
                   str(max_seq_length),
                   '--balance-dataset',
                   str(balance_dataset),
                   '--feature-store-offline-prefix',
                   str(feature_store_offline_prefix),
                   '--feature-group-name',
                   str(feature_group_name)
                   ]
)
```

现在让我们使用前一个特征工程处理步骤的输出来训练我们的模型。我们将重用第7章中的同一个估计器，但将其包装在SageMaker Pipeline Python SDK的TrainingStep中：

```python
from sagemaker.inputs import TrainingInput
from sagemaker.workflow.steps import TrainingStep

experiment_config_train = {
    'ExperimentName': experiment_name,
    'TrialName': trial_name,
    'TrialComponentDisplayName': 'train'
}

training_step = TrainingStep(
    name='Train',
    estimator=estimator,
    inputs={
        'train': TrainingInput(
            s3_data=processing_step.properties.ProcessingOutputConfig.Outputs[
                'bert-train'
            ].S3Output.S3Uri,
            content_type='text/csv'
        ),
        'validation': TrainingInput(
            s3_data=processing_step.properties.ProcessingOutputConfig.Outputs[
                'bert-validation'
            ].S3Output.S3Uri,
            content_type='text/csv'
        ),
        'test': TrainingInput(
            s3_data=processing_step.properties.ProcessingOutputConfig.Outputs[
                'bert-test'
            ].S3Output.S3Uri,
            content_type='text/csv'
        )
    }
)
```

接下来，让我们添加一个步骤，使用SageMaker Processing Job评估我们的模型，使用`evaluate_model_metrics.py`计算模型测试准确性，并将结果写入S3中名为`evaluation.json`的文件。此文件将被后续步骤用于有条件地注册模型并准备部署：

```python
from sagemaker.workflow.properties import PropertyFile

experiment_config_evaluate = {
    'ExperimentName': experiment_name,
    'TrialName': trial_name,
    'TrialComponentDisplayName': 'evaluate'
}

evaluation_report = PropertyFile(
    name='EvaluationReport',
    output_name='metrics',
    path='evaluation.json'
)

from sagemaker.sklearn.processing import SKLearnProcessor

evaluation_processor = SKLearnProcessor(
    framework_version='<SCIKIT_LEARN_VERSION>',
    role=role,
    ...)

evaluation_step = ProcessingStep(
    name='Evaluation',
    processor=evaluation_processor,
    code='evaluate_model_metrics.py',
    inputs=[
        ProcessingInput(
            source=training_step.properties.ModelArtifacts.S3ModelArtifacts,
            destination='/opt/ml/processing/input/model'
        ),
        ProcessingInput(
            source=raw_input_data_s3_uri,
            destination='/opt/ml/processing/input/data'
        )
    ],
    outputs=[
        ProcessingOutput(output_name='metrics',
                         s3_upload_mode='EndOfJob',
                         source='/opt/ml/processing/output/metrics/'),
    ],
    job_arguments=[
        '--max-seq-length',
        str(max_seq_length.default_value),
    ],
    property_files=[evaluation_report],
    experiment_config=experiment_config_evaluate
)
```

`evaluate_model_metrics.py`文件下载模型，运行一组测试预测，并将结果写入`evaluation.json`，如下所示：

```python
def predict(text):
    encode_plus_tokens = tokenizer.encode_plus(
        text,
        pad_to_max_length=True,
        max_length=args.max_seq_length,
        truncation=True,
        return_tensors='tf')

    input_ids = encode_plus_tokens['input_ids']

    input_mask = encode_plus_tokens['attention_mask']
    outputs = model.predict(x=(input_ids, input_mask))
    scores = np.exp(outputs) / np.exp(outputs).sum(-1, keepdims=True)

    prediction = [{"label": config.id2label[item.argmax()],
                   "score": item.max().item()} for item in scores]

    return prediction[0]['label']
...

df_test_reviews = pd.read_csv(
```

test_data_path,
delimiter='\t',
quoting=csv.QUOTE_NONE,
compression='gzip')[['review_body', 'star_rating']]

y_test = df_test_reviews['review_body'].map(predict)
y_actual = df_test_reviews['star_rating']

accuracy = accuracy_score(y_true=y_test, y_pred=y_actual)

metrics_path = os.path.join(args.output_data, 'metrics/')

os.makedirs(metrics_path, exist_ok=True)

report_dict = {
    "metrics": {
        "accuracy": {
            "value": accuracy,
        },
    },
}

evaluation_path = "{}/evaluation.json".format(metrics_path)
with open(evaluation_path, "w") as f:
    f.write(json.dumps(report_dict))

让我们将训练好的模型注册到 SageMaker 模型注册表中。模型注册后，我们的流水线需要一个手动批准步骤才能将模型部署到暂存环境。我们首先需要将上一步评估生成的评估指标捕获到一个名为 `model_metrics` 的 `ModelMetrics` Python 对象中，如下所示：

```python
from sagemaker.model_metrics import MetricsSource, ModelMetrics

model_metrics = ModelMetrics(
    model_statistics=MetricsSource(
        s3_uri="{}/evaluation.json".format(
            evaluation_step.arguments["ProcessingOutputConfig"]
            ["Outputs"][0]["S3Output"]["S3Uri"]
        ),
        content_type="application/json"
    )
)
```

让我们传递 `model_metrics` 并使用上一步 `TrainingStep` 中的估计器创建 `RegisterModel` 步骤。我们可以通过分别为 `inference_instances` 和 `transform_instances` 指定列表来限制 SageMaker 端点和批量转换作业的实例类型：

```python
from sagemaker.workflow.step_collections import RegisterModel

inference_image_uri = sagemaker.image_uris.retrieve(
    framework="tensorflow",
    region=region,
    version="<TENSORFLOW_VERSION>",
    py_version="<PYTHON_VERSION>",
    instance_type=deploy_instance_type,
    image_scope="inference"
)

register_step = RegisterModel(
    name="RegisterModel",
    estimator=estimator,
    image_uri=inference_image_uri,
    model_data=
        training_step.properties.ModelArtifacts.S3ModelArtifacts,
    content_types=["application/jsonlines"],
    response_types=["application/jsonlines"],
    inference_instances=["ml.m5.4xlarge"],
    transform_instances=["ml.c5.18xlarge"],
    model_package_group_name=model_package_group_name,
    model_metrics=model_metrics
)
```

现在，我们将编写 `CreateModelStep` 来包装 SageMaker 端点和批量转换作业所使用的 SageMaker 模型：

```python
from sagemaker.model import Model

model = Model(
    name=<MODEL_NAME>,
    image_uri=inference_image_uri,
    model_data=
        training_step.properties.ModelArtifacts.S3ModelArtifacts,
    ...
)

from sagemaker.inputs import CreateModelInput

create_inputs = CreateModelInput(
    instance_type="ml.m5.4xlarge",
)

from sagemaker.workflow.steps import CreateModelStep

create_step = CreateModelStep(
    name="CreateModel",
    model=model,
    inputs=create_inputs,
)
```

让我们添加一个 `ConditionStep` 来将评估准确率指标与阈值进行比较。只有当模型准确率超过给定的 95% 阈值时，我们的流水线才会注册、创建并准备部署模型，如下所示：

```python
from sagemaker.workflow.conditions import ConditionGreaterThanOrEqualTo

from sagemaker.workflow.condition_step import (
    ConditionStep,
    JsonGet,
)

minimum_accuracy_condition = ConditionGreaterThanOrEqualTo(
    left=JsonGet(
        step=evaluation_step,
        property_file=evaluation_report,
        json_path="metrics.accuracy.value",
    ),
    right=0.95 # 95% accuracy
)

minimum_accuracy_condition_step = ConditionStep(
    name="AccuracyCondition",
    conditions=[minimum_accuracy_condition],
    # success, continue with model registration
    if_steps=[register_step, create_step],
    # fail, end the pipeline
    else_steps=[],
)
```

## 配置流水线参数

在创建流水线之前，我们必须使用 SageMaker Pipelines Python SDK 中的 `ParameterInteger`、`ParameterString` 和 `ParameterFloat` 定义参数占位符，以便在流水线的所有步骤中使用。这些目前只是占位符，因为我们正在定义流水线。当我们启动流水线时，我们将指定每个参数要使用的具体值——或者如果未提供值，则使用 `default_value`：

```python
from sagemaker.workflow.parameters import (
    ParameterInteger,
    ParameterString,
    ParameterFloat,
)

input_data = ParameterString(
    name="InputData",
    default_value=raw_input_data_s3_uri,
)
...
max_seq_length = ParameterInteger(
    name="MaxSeqLength",
    default_value=64,
)
...
learning_rate = ParameterFloat(
    name="LearningRate",
    default_value=0.00001,
)
...
```

## 创建流水线

接下来，我们使用之前定义的所有步骤创建流水线。这包括 `processing_step`、`training_step`、`evaluation_step`，以及 `minimum_accuracy_condition_step`，如果模型在评估期间达到 95% 的最低准确率，该步骤将有条件地调用 `register_step` 和 `create_step`：

```python
pipeline = Pipeline(
    name=<PIPELINE_NAME>,
    parameters=[
        input_data, # InputData
        ...
        max_seq_length, # MaxSeqLength
        ...
        learning_rate, # LearningRate
        ...
    ],
    steps=[processing_step, training_step, evaluation_step,
           minimum_accuracy_condition_step]
)

pipeline.create(role_arn=role)
```

## 使用 Python SDK 启动流水线

最后，我们通过提供所需的参数值来启动流水线，包括评论数据集的 S3 位置、BERT 令牌的最大序列长度以及 TensorFlow 梯度下降优化器的学习率：

```python
execution = pipeline.start(
    InputData=raw_input_data_s3_uri,
    MaxSeqLength=64,
    LearningRate=0.000012,
    ...
)
```

## 使用 SageMaker Studio UI 启动流水线

我们也可以通过 SageMaker Studio UI 触发 SageMaker 流水线执行，如图 10-6 所示。Studio UI 为流水线对象中定义的每个参数提供了输入字段。

![图 10-6. 通过 SageMaker Studio UI 启动流水线执行。](img/9bd647f63ec7996208e1a8053ccf3d1a_405_0.png)

## 批准模型用于暂存和生产

我们可以通过 SageMaker 模型注册表批准模型，既可以通过 SageMaker Studio UI 手动批准，也可以通过我们的笔记本以编程方式批准。批准模型将自动将模型部署到暂存环境进行测试。如果测试成功，我们的流水线随后需要单独的批准才能将模型从暂存环境移至生产环境。我们可以使用以下代码以编程方式批准模型到暂存环境：

```python
for execution_step in execution.list_steps():
    if execution_step['StepName'] == 'RegisterModel':
        model_package_arn = \
            execution_step['Metadata']['RegisterModel']['Arn']
        break

model_package_update_response = sm.update_model_package(
    ModelPackageArn=model_package_arn,
    ModelApprovalStatus="Approved",
)
```

## 审查流水线制品谱系

我们可以直接通过 SageMaker Studio UI 或在笔记本中使用 Python SDK 以编程方式审查制品谱系。以下是列出所有步骤制品的代码，包括特征工程、模型训练、评估、批准和部署：

```python
import time
from sagemaker.lineage.visualizer import LineageTableVisualizer

viz = LineageTableVisualizer(sagemaker.session.Session())
for execution_step in reversed(execution.list_steps()):
    if execution_step['StepName'] == 'Processing':
        processing_job_name=
            execution_step['Metadata']['ProcessingJob']['Arn']
            .split('/')[-1]
        display(viz.show(processing_job_name=processing_job_name))
    else:
        display(viz.show(pipeline_execution_step=execution_step))
        time.sleep(5)
```

输出类似于下表：

| 名称/来源 | 方向 | 类型 | 关联类型 | 谱系类型 |
|---|---|---|---|---|
| 0 preprocess-scikit-text-to-bert-feature-store.py | 输入 | 数据集 | 贡献于 | 制品 |
| 1 s3://.../amazon-reviews-pds/tsv/ | 输入 | 数据集 | 贡献于 | 制品 |
| 2 68331...om/sagemaker-scikit-learn:0.23-1-cpu-py3 | 输入 | 镜像 | 贡献于 | 制品 |
| 3 s3://.../output/bert-test | 输出 | 数据集 | 产生 | 制品 |
| 4 s3://.../output/bert-validation | 输出 | 数据集 | 产生 | 制品 |
| 5 s3://.../output/bert-train | 输出 | 数据集 | 产生 | 制品 |
| 6 s3://.../output/bert-test | 输入 | 数据集 | 贡献于 | 制品 |
| 7 s3://.../output/bert-validation | 输入 | 数据集 | 贡献于 | 制品 |
| 8 s3://.../output/bert-train | 输入 | 数据集 | 贡献于 | 制品 |
| 9 76310.../tensorflow-training:2.3.1-cpu-py37 | 输入 | 镜像 | 贡献于 | 制品 |
| 10 model.tar.gz | 输出 | 模型 | 产生 | 制品 |
| 11 model.tar.gz | 输入 | 模型 | 贡献于 | 制品 |
| 12 76310.../tensorflow-inference:2.1.0-cpu | 输入 | 镜像 | 贡献于 | 制品 |
| 13 bert-reviews-1610437484-1-Approved-1610443150-aws-model-group | 输入 | 批准 | 贡献于 | 操作 |
| 14 bert-reviews-1610437484-1-Approved-1610443150-aws-endpoint | 输出 | 模型部署 | 贡献于 | 操作 |
| 15 bert-reviews-1610437484-1-aws-model-group | 输出 | 模型组 | 关联于 | 上下文 |

## 审查管道实验谱系

使用 SageMaker Experiments API，我们可以展示管道在所有步骤中的实验谱系，包括特征工程、模型训练、评估和部署，如下所示：

```python
from sagemaker.analytics import ExperimentAnalytics

experiment_analytics = ExperimentAnalytics(
    experiment_name=experiment_name,
)

experiment_analytics.dataframe()
```

| TrialComponentName | DisplayName | max_seq_length | learning_rate | train_accuracy | test_accuracy | endpoint_name |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| pipelines-0tsa93mahu8v-processing-kch2vw03qc-aws-processing-job | prepare | 64.0 | NaN | NaN | NaN | |
| pipelines-0tsa93mahu8v-Train-tlvC7YdBl9-aws-training-job | train | 64.0 | 0.000017 | 0.9416 | NaN | |
| pipelines-1daa23hlku3v-processing-hkc9w0v0q-aws-processing-job | evaluate | 64.0 | NaN | NaN | 0.9591 | |
| TrialComponent-2021-01-09214921-dgtu | deploy | NaN | NaN | NaN | NaN | bert-reviews-1610437484-endpoint |

## 使用 SageMaker Pipelines 实现自动化

自动启动管道主要有两种方式：基于事件的触发器和基于时间的触发器。基于事件的触发器会在特定事件发生时启动管道，例如，当一个新的 *train.py* 文件提交到我们基于 Git 的代码仓库时。这通常被称为“GitOps”自动化。我们也可以在新的数据通过 PutObject 事件到达 S3 时启动一个新的管道。基于时间的触发器会按计划启动管道，例如每周、每两天或每四小时一次。让我们讨论如何实现 GitOps、S3 和基于时间的触发器来自动启动 SageMaker Pipeline。

## 提交代码时的 GitOps 触发器

SageMaker 通过 SageMaker Projects 实现 GitOps 管道自动化。SageMaker Projects 附带预构建的 MLOps 模板，可自动化模型构建和部署管道。我们可以根据需要自定义模板，或创建自己的模板。

我们可以通过选择 SageMaker 提供的预构建 MLOps 模板之一，或使用我们自己提供的自定义模板来创建我们自己的项目。MLOps 模板使用 AWS CloudFormation 自动设置所有必需的组件，以实现使用 SageMaker Pipelines 的 GitOps 自动化工作流。MLOps 模板还会设置一个触发器，每次我们向代码仓库提交新代码时运行管道。

我们的 SageMaker Pipelines MLOps 模板有两个主要组件：`modelbuild` 和 `modeldeploy`。`modelbuild` 组件构建并注册模型。`modeldeploy` 组件将模型部署到暂存环境和生产环境。将模型部署到生产环境需要第二个手动批准步骤，如图 10-7 所示。

![图 10-7. MLOps 管道，通过手动批准将模型部署到暂存环境和生产环境。](img/9bd647f63ec7996208e1a8053ccf3d1a_408_0.png)

`modelbuild` 和 `modeldeploy` 的分离允许职责分离和访问控制。例如，数据科学家可能负责 `modelbuild` 阶段，将模型推送到暂存环境，而 DevOps 团队负责 `modeldeploy` 阶段，将模型推送到生产环境。

## 新数据到达时的 S3 触发器

当新数据到达系统时——直接来自应用程序或通过 Kinesis Streams 和 Managed Streaming for Apache Kafka 等数据流服务——我们可能希望持续运行管道并更新模型以包含新数据。虽然每周、每天甚至每小时手动运行管道是完全可以接受的，但当新数据从上游应用程序落入 S3 时，我们可以轻松地自动化管道，如图 10-8 所示。

![图 10-8. 当新数据到达 S3 时自动启动 SageMaker Pipeline。](img/9bd647f63ec7996208e1a8053ccf3d1a_409_0.png)

首先，我们需要通过在 S3 存储桶上启用 AWS CloudTrail 数据事件日志记录来接收新数据到达 S3 的通知：

```bash
watched_bucket_arn=<S3_BUCKET_ARN_TO_WATCH>

event_selector=\n'\[{ "ReadWriteType": "WriteOnly", "IncludeManagementEvents":true, \n    "DataResources": \n        [{ "Type": "AWS::S3::Object", \n            "Values": ["' + watched_bucket_arn + '"]
        }]
    }]\'

!aws cloudtrail put-event-selectors \n    --trail-name $trail_name \n    --event-selectors $event_selector
```

接下来，我们将创建一个 Amazon EventBridge 规则，该规则在每次新文件上传到 S3 存储桶时触发 SageMaker Pipeline，使用匹配 S3 PutObject 和 CompleteMultipartUpload 的 EventBridge 规则。以下是启用此行为的 Python 代码：

```python
events = boto3.client('events')
watched_bucket=<S3_BUCKET_NAME_TO_WATCH>

pattern = {
    "source": [
        "aws.s3"
    ],
    "detail-type": [
        "AWS API Call via CloudTrail"
    ],
    "detail": {
        "eventSource": [
            "s3.amazonaws.com"
        ],
        "eventName": [
            "PutObject",
            "CompleteMultipartUpload",
            "CopyObject"
        ],
        "requestParameters": {
            "bucketName": [
                "{}".format(watched_bucket)
            ]
        }
    }
}

response = events.put_rule(
    Name='S3-Trigger',
    EventPattern=json.dumps(pattern),
    State='ENABLED',
    Description='Triggers an event on S3 PUT',
    EventBusName='default'
)
```

最后，我们将该规则与一个 AWS Lambda 函数关联，以便在规则匹配时启动我们的管道：

```python
response = events.put_targets(
    Rule='S3-Trigger',
    EventBusName='default',
    Targets=[
        {
            'Id': '1',
            'Arn': lambda_arn,
            'RoleArn': iam_role_eventbridge_arn,
        }
    ]
)
```

以下是用于触发我们的 SageMaker 管道的 AWS Lambda 函数的摘录：

```python
sm = boto3.client('sagemaker', region_name=region)

timestamp = int(time.time())

def lambda_handler(event, context):
    response = sm.start_pipeline_execution(
        PipelineName=<PIPELINE_NAME>,
        PipelineExecutionDisplayName='<PIPELINE_EXECUTION_DISPLAY_NAME>',
        PipelineParameters=[
            ...
        ]
    )
```

每当有新文件上传到此 S3 存储桶时，EventBridge 将触发该规则并启动我们的管道执行。我们可以使用 lambda_handler 函数的 event 变量来找出上传的确切文件，并可能仅在该新文件上增量训练我们的模型。根据我们的用例，我们可能不想为上传到 S3 的每个文件启动一个新管道。然而，这是从许多 AWS 服务构建我们自己的规则和触发器的一个良好起点。

> 在撰写本文时，EventBridge 和 SageMaker Pipelines 之间没有原生集成，因此我们需要使用 Lambda 函数垫片。但是，在本书出版时可能会有原生集成，因此我们可能能够跳过 Lambda 函数，直接将 EventBridge 与 SageMaker Pipelines 集成。

## 基于时间的计划触发器

我们可能希望按特定时间段（例如每小时、每天、每月等）触发管道处理数据批次。类似于配置 cron 作业，我们可以创建一个 EventBridge 规则来按计划运行我们的管道。我们可以使用熟悉的 cron 语法或通过定义固定速率（例如每小时）来指定计划。或者我们可以使用 AWS Python SDK for EventBridge 以编程方式定义计划。以下代码触发管道每小时运行一次：

```python
events = boto3.client('events')

response = events.put_rule(
    Name='Hourly_Time_Based_Trigger',
    ScheduleExpression='rate(1 hour)',
    State='ENABLED',
    Description='Hourly Time-Based Trigger',
    EventBusName='default'
)
```

## 统计漂移触发器

如果 SageMaker Model Monitor 检测到相对于给定基线或真实标签集的数据质量漂移、模型质量漂移、偏差漂移或可解释性漂移，我们也可以启动一个新的管道。我们可以为数据质量、模型质量、模型偏差和特征重要性创建基线，并使用 SageMaker Model Monitor 监控我们部署的模型，如第 9 章所述。

Model Monitor 捕获实时模型预测，并分析模型输入和模型输出的数据分布，与从训练数据中学到的基线阈值进行比较。这有助于我们检测统计变化，例如协变量偏移或概念漂移，这些变化可能触发新的管道执行以重新训练模型。

Model Monitor 与 SageMaker Clarify 集成。借助 Clarify，SageMaker 能够持续监控已部署模型在模型偏差和特征重要性方面的变化。我们基于离线训练数据为模型定义了偏差指标的置信区间。我们持续监控模型在线预测中观察到的置信区间。如果观察到的置信区间与定义的置信范围不重叠，SageMaker Clarify 将触发偏差漂移警报，我们可以利用该警报启动新的流水线。类似地，如果特征重要性的变化超过定义的阈值，SageMaker Clarify 将触发特征归因漂移警报，我们也可以利用该警报启动新的流水线。

## 更多流水线选项

虽然 SageMaker Pipelines 是在 AWS 上实现 AI 和机器学习流水线的标准方式，但我们同样介绍了 AWS Step Functions 以及各种开源选项，例如 Kubeflow Pipelines、Apache Airflow、TFX 和 MLflow。这些工具为 AWS 数据存储提供了出色的支持，包括 Amazon S3、Athena、EMR、EFS 和 FSx for Lustre。

## AWS Step Functions 与 Data Science SDK

Step Functions 是构建复杂工作流的绝佳选择，无需我们自行构建和维护基础设施。虽然 Step Functions 并非专为机器学习设计，但它们提供了极大的灵活性，并与许多 AWS 服务深度集成，同时公开了 Step Functions Data Science SDK。

图 10-9 展示了一个 Step Function 流水线，该流水线用于编排与 SageMaker Pipelines 部分所示相同的、基于 BERT 的评论分类器流水线。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_412_0.png)

图 10-9. 用于在 SageMaker 上编排我们基于 BERT 流水线的 Step Function 流水线。

以下是流水线训练步骤的 Step Function 配置摘录。完整代码位于与本书关联的 GitHub 仓库中：

```
"Training": {
  "AlgorithmSpecification": {
    "TrainingImage": "<TENSORFLOW_IMAGE_URI>".format(region),
    "TrainingInputMode": "{}".format(input_mode)
  },
  "HyperParameters": {
    "epochs": "{}".format(epochs),
    "learning_rate": "{}".format(learning_rate),
    "epsilon": "{}".format(epsilon),
    ...
  }
}
```

## Kubeflow Pipelines

Kubeflow 是一个基于 Kubernetes 构建的流行机器学习生态系统，其中包含一个名为 *Kubeflow Pipelines* 的编排子系统。虽然 Kubeflow 要求我们自行构建和维护 Amazon EKS 集群，但它在 AWS 上得到了良好支持，如图 10-10 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_413_0.png)

图 10-10. *Kubeflow 由于与 Amazon EKS 的紧密集成，在 AWS 上得到了良好支持。*

借助 Kubeflow，我们可以运行分布式训练任务、分析训练指标、跟踪流水线血缘、重启失败的流水线以及调度流水线运行。Kubeflow 中使用的约定定义明确，并得到了来自众多组织的庞大开源贡献者社区的良好支持。如果我们已经在使用 Kubernetes，Kubeflow 可能是管理我们流水线的一个不错选择。

虽然管理 Kubernetes 对某些人来说很有趣——包括本书的作者——但这会分散日常数据科学和工程任务的精力。本书的作者曾花费许多个夜晚和周末来排查 Kubernetes 级别的问题——这些时间本可以用来设计更多功能和训练更好的模型。

由于 Kubeflow 与 Kubernetes 的紧密集成，几乎每个关于管理和扩展 Kubeflow 集群的问题，都可以通过查阅 Kubernetes 和 Amazon EKS 的功能来解答。以下是一些示例：

*问题：* “我如何监控 Kubeflow 训练任务中的 GPU？”
*答案：* “与监控 AWS 上 Kubernetes 中其他系统资源的方式相同：Prometheus、Grafana 和 CloudWatch。”

*问题：* “我如何自动扩展我的 Kubeflow REST 端点？”
*答案：* “与自动扩展 AWS 上其他 Kubernetes 资源的方式相同：Horizontal Pod Autoscaling、Cluster Autoscaling 和 CloudWatch。”

*问题：* “Kubeflow 支持 Spot 实例吗？”
*答案：* “支持，因为 Amazon EKS 支持 Spot 实例。”

![](img/9bd647f63ec7996208e1a8053ccf3d1a_414_0.png)

值得注意的是，当使用 Spot 实例通过 Kubeflow 训练模型时，我们必须使用一个能够容忍 Spot 实例离开集群（在训练任务期间）的框架，因为当新的 Spot 实例可用时，它们会被替换。当 Spot 实例被替换时，它们会从集群中移除，并在训练任务中显示为失败的实例。现代框架如 TensorFlow、PyTorch 和 Apache MXNet 支持实例故障，但需要额外的代码和配置来执行检查点操作，以便从故障中高效恢复并继续训练。我们在第 8 章演示了用于检查点的 TensorFlow 代码和 SageMaker 配置。

让我们创建一个开源的 Kubeflow 流水线，该流水线使用托管的 Amazon SageMaker 和与前面章节相同的 Amazon Customer Reviews 数据集来训练一个 BERT 模型，如图 10-11 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_415_0.png)

图 10-11. Kubeflow 流水线在 SageMaker 上编排我们基于 BERT 的流水线。

首先，我们导入 Kubeflow Pipelines 的 SageMaker 组件 Python 库以及将在我们的 Kubeflow 流水线中使用的支持资源。以下 YAML 可在 GitHub 上找到：

```
sagemaker_process_op = components.load_component_from_url(
    'components/aws/sagemaker/process/component.yaml')

sagemaker_train_op = components.load_component_from_url(
    'components/aws/sagemaker/train/component.yaml')

sagemaker_model_op = components.load_component_from_url(
    'components/aws/sagemaker/model/component.yaml')

sagemaker_deploy_op = components.load_component_from_url(
    'components/aws/sagemaker/deploy/component.yaml')
```

现在，让我们设置原始训练数据的 S3 位置：

```
def processing_input(input_name,
                    s3_uri,
                    local_path,
                    s3_data_distribution_type):
    return {
        "InputName": input_name,
        "S3Input": {
            "LocalPath": local_path,
            "S3Uri": s3_uri,
            "S3DataType": "S3Prefix",
            "S3DataDistributionType": s3_data_distribution_type,
            "S3InputMode": "File",
        },
    }
```

让我们定义转换后特征的 S3 位置：

```
def processing_output(output_name, s3_uri,
                      local_path, s3_upload_mode):
    return {
        "OutputName": output_name,
        "S3Output": {
            "LocalPath": local_path,
            "S3Uri": s3_uri,
            "S3UploadMode": s3_upload_mode
        },
    }
```

让我们使用 Kubeflow Pipelines Python SDK 定义实际的 Kubeflow 流水线：

```
@dsl.pipeline(
    name="BERT Pipeline",
    description="BERT Pipeline",
)
def bert_pipeline(role=role,
                  bucket=bucket,
                  region=region,
                  raw_input_data_s3_uri=<RAW_DATA_S3_URI>):
```

让我们将原始输入数据转换为 BERT 特征：

```
# Training input and output location based on bucket name
process = sagemaker_process_op(
    ...
    container_arguments=['--train-split-percentage',
                        str(train_split_percentage),
                        '--validation-split-percentage',
                        str(validation_split_percentage),
                        '--test-split-percentage',
                        str(test_split_percentage),
                        '--max-seq-length',
                        str(max_seq_length),
                        '--balance-dataset',
                        str(balance_dataset)])
```

让我们训练模型：

```
hyperparameters={
    'epochs': '{}'.format(epochs),
    'learning_rate': '{}'.format(learning_rate),
    'epsilon': '{}'.format(epsilon),
    ...
}
hyperparameters_json = json.dumps(hyperparameters)

training = sagemaker_train_op(
    hyperparameters=hyperparameters_json,
    ...
).after(process)
```

将 BERT 模型部署为基于 REST 的 SageMaker 端点：

```
create_model = sagemaker_model_op(
    model_name=training.outputs["job_name"],
    model_artifact_url=training.outputs["model_artifact_url"],
    ...
)

deploy_model = sagemaker_deploy_op(
    variant_name_1='AllTraffic',
    model_name_1=create_model.output,
    instance_type_1=deploy_instance_type,
    initial_instance_count_1=deploy_instance_count
)
```

让我们编译并运行 Kubeflow 流水线，这将生成一个部署了我们 BERT 模型的 SageMaker 端点：

```
kfp.compiler.Compiler().compile(bert_pipeline, 'bert-pipeline.zip')

client = kfp.Client()

experiment = client.create_experiment(name='kubeflow')

my_run = client.run_pipeline(experiment.id,
                             'bert-pipeline',
                             'bert-pipeline.zip')
```

让我们调用 SageMaker 端点，并从评论文本中获取星级评分预测：

```
sm_runtime = boto3.Session(region_name=region).client('sagemaker-runtime')

review = "This is great!".encode('utf-8')

response = sm_runtime.invoke_endpoint(
    EndpointName=endpoint_name,
    ContentType='application/jsonlines',
```

## Apache Airflow

Apache Airflow 是一个非常成熟且流行的选项，最初是为编排数据工程和分析工作负载的提取-转换-加载（ETL）管道而开发的。然而，Airflow 已扩展到机器学习领域，成为一个可行的管道编排器。Amazon 支持 Amazon Managed Workflows for Apache Airflow，以减轻在 AWS 上运行 Airflow 集群的运维负担。

凭借庞大的第三方插件库以及与许多 AWS 服务的原生集成，Amazon MWAA 是使用 Airflow 在 AWS 上管理管道的绝佳选择。如果我们已经在使用 Airflow 进行数据工程和 ETL 管道，那么 Airflow 可能是一个很好的选择来编排我们的机器学习管道。图 10-12 展示了我们基于 BERT 的评论分类器管道，该管道使用 Amazon MWAA 和 SageMaker 实现为 Apache Airflow 有向无环图（DAG）。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_418_0.png)

让我们演示如何使用 SageMaker 构建一个 Airflow DAG 来编排我们基于 BERT 的机器学习管道。首先，我们需要定义 Airflow DAG：

```python
import airflow
from airflow import DAG

default_args = {
    'owner': 'airflow',
    'provide_context': True
}

dag = DAG('bert_reviews',
          default_args=default_args,
          schedule_interval='@once')
```

接下来，让我们将原始数据转换为 BERT 特征：

```python
from airflow.contrib.operators.sagemaker_processing_operator \
    import SageMakerProcessingOperator
from sagemaker.workflow.airflow import processing_config

process_config = processing_config(estimator=estimator,
                                  inputs=input_data_s3_uri,
                                  outputs=output_data_s3_uri)

process_op = SageMakerProcessingOperator(
    task_id='process',
    config=process_config,
    wait_for_completion=True,
    dag=dag)
```

让我们训练模型：

```python
import sagemaker
from sagemaker.tensorflow import TensorFlow

estimator = TensorFlow(
    entry_point='tf_bert_reviews.py',
    source_dir='src',
    role=role,
    instance_count=train_instance_count,
    instance_type=train_instance_type,
    volume_size=train_volume_size,
    use_spot_instances=True,
    # Seconds to wait for spot instances to become available
    max_wait=7200,
    checkpoint_s3_uri=checkpoint_s3_uri,
    py_version='<PYTHON_VERSION>',
    framework_version='<TENSORFLOW_VERSION>',
    hyperparameters={
        'epochs': epochs,
        'learning_rate': learning_rate,
        'epsilon': epsilon,
        ...
    },
    input_mode=input_mode,
    metric_definitions=metrics_definitions,
    rules=rules,
    debugger_hook_config=hook_config,
    max_run=7200, # number of seconds
)
```

```python
from airflow.contrib.operators.sagemaker_training_operator \
    import SageMakerTrainingOperator
from sagemaker.workflow.airflow import training_config

train_config = training_config(estimator=estimator,
                               inputs=training_data_s3_uri)

train_op = SageMakerTrainingOperator(
    task_id='train',
    config=train_config,
    wait_for_completion=True,
    dag=dag)
```

现在让我们部署模型：

```python
from airflow.contrib.operators.sagemaker_model_operator \
    import SageMakerModelOperator
from sagemaker.workflow.airflow import model_config

model_op = SageMakerModelOperator(
    task_id='model',
    config=model_config,
    wait_for_completion=True,
    dag=dag)

from airflow.contrib.operators.sagemaker_endpoint_operator \
    import SageMakerEndpointOperator

from sagemaker.workflow.airflow import endpoint_config

deploy_op = SageMakerEndpointOperator(
    task_id='deploy',
    config=endpoint_config,
    wait_for_completion=True,
    dag=dag)
```

让我们定义管道：

```python
init.set_downstream(process_op)
processing_op.set_downstream(train_op)
train_op.set_downstream(model_op)
model_op.set_downstream(deploy_op)
```

## MLflow

MLflow 是一个开源项目，提供实验跟踪和多框架支持，包括 Apache Spark，但工作流支持有限。虽然 MLflow 有一些不错的功能，但它要求我们构建和维护自己的 Amazon EC2 或 EKS 集群。如果我们需要一种轻量级、简单的方式来跟踪实验和运行简单的工作流，MLflow 可能是一个不错的选择。

## TensorFlow Extended

TFX 是一个开源的 Python 库集合，用于在 Kubeflow Pipelines、Apache Airflow 和 MLflow 等管道编排器中。从高层次来看，TFX 是一组 Python 库，涵盖了机器学习管道的每个步骤。TFX 主要在 TensorFlow 社区中使用，但也有限地支持其他框架，例如 scikit-learn。如果我们已经在使用 TensorFlow，并希望为我们的流程增加一些结构，TFX 可能是一个不错的选择。然而，为了在单个节点之外扩展、调整和管理 TFX，我们应该了解 Apache Beam，它驱动着 TFX 的分布式数据处理。Apache Beam 有一定的学习曲线，但一旦深入其中，它就相当直观。图 10-13 展示了 TFX 的不同库和组件。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_421_0.png)

*图 10-13. TFX 库和组件。*

## 人在回路工作流

虽然人工智能和机器学习服务让我们的生活更轻松，但人类远未过时。事实上，“人在回路”的概念已成为许多 AI/ML 工作流的重要基石。人类在将敏感或受监管的模型投入生产之前提供必要的质量保证。我们还可以通过“众包”数据标注任务给人类来利用人类智慧。

我们描述了两个服务，Amazon A2I 和 SageMaker Ground Truth，它们展示了人类和人工智能如何成功合作。Amazon A2I 使机器学习从业者能够将人工审核工作流集成到他们的应用程序中。SageMaker Ground Truth 利用人工劳动力结合主动学习方法来创建准确的训练数据集。

## 使用 Amazon A2I 提高模型准确性

Amazon A2I 是一项完全托管的服务，用于开发人在回路工作流，其中包括用户界面、基于 IAM 的角色访问控制以及使用 S3 的数据存储。Amazon A2I 与 Amazon Rekognition（用于内容审核）和 Amazon Textract（用于表单数据提取）等服务集成。图 10-14 展示了一个 Amazon A2I 工作流，用于审核来自 Amazon Comprehend 的模型预测。我们也可以将 Amazon A2I 与 Amazon SageMaker 和自定义 ML 模型一起使用。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_422_0.png)

在这个示例中，Amazon Comprehend 在预测请求中接收输入数据。我们设置一个置信度阈值，定义何时需要人工审核员介入。如果模型的预测达到置信度阈值，Amazon A2I 将直接将预测结果发送给客户端应用程序。如果模型无法做出高置信度预测，Amazon A2I 将任务发送给人工审核员。

在我们对产品评论进行分类的示例中，低置信度预测可能会错误地将负面评论分类为中性或正面评论。如果我们没有自动化的方式来修复这些低置信度预测并改进模型，我们的业务可能会受到负面影响。

我们可能还希望随机审核所有预测的样本——无论是低置信度还是高置信度。这对于做出关键决策的模型可能很重要，例如在医疗保健/医疗领域。在这种情况下，我们可能希望人工审核和审计高置信度预测，以确保模型正确执行。

Amazon A2I 整合人工审核员的结果，并将最终的预测响应发送给客户端应用程序。Amazon A2I 还可以将人工审核结果存储在 S3 中，我们可以将其用作新的训练数据。

Amazon A2I 引入了几个新术语：工作者任务模板、流程定义和人工循环。工作者任务模板定义了工作者的人工任务界面。此界面显示输入数据和给工作者的说明。流程定义定义了人工审核工作流。该定义包含所选的劳动力，并提供有关如何完成审核任务的信息。人工循环代表实际的人工审核工作流。一旦触发人工循环，Amazon A2I 就会按照流程定义中的指定将人工审核任务发送给工作者。

让我们定义一些示例产品评论，我们将发送给 Amazon Comprehend：

```python
sample_reviews = [
    'I enjoy this product',
    'I am unhappy with this product',
    'It is okay',
    'sometimes it works'
]
```

我们还定义了 70% 的预测置信度分数阈值，这在我们的用例中效果良好。如果我们的模型返回的预测置信度分数较低，Amazon A2I 将触发人工循环，我们的劳动力团队将收到一个任务：

```python
human_loops_started = []

CONFIDENCE_SCORE_THRESHOLD = 0.70

for sample_review in sample_reviews:
    # Call the Comprehend Custom model
    response = comprehend.classify_document(
        Text=sample_review,
        EndpointArn=comprehend_endpoint_arn)

    star_rating = response['Classes'][0]['Name']
    confidence_score = response['Classes'][0]['Score']

    print(f'Processing sample_review: "{sample_review}"')

    # Our condition for when we want to engage a human for review
    if (confidence_score < CONFIDENCE_SCORE_THRESHOLD):

        humanLoopName = str(uuid.uuid4())
        inputContent = {
            'initialValue': star_rating,
            'taskObject': sample_review
        }
        start_loop_response = a2i.start_human_loop(
            HumanLoopName=humanLoopName,
```

FlowDefinitionArn=flowDefinitionArn,
HumanLoopInput={
    'InputContent': json.dumps(inputContent)
}
)

human_loops_started.append(humanLoopName)

print(f'Confidence score of {confidence_score} for star rating of \n            {star_rating} is less than the threshold of \n            {CONFIDENCE_SCORE_THRESHOLD}')
print(f'Confidence score of {confidence_score} for star rating of \n            {star_rating} is above threshold of \n            {CONFIDENCE_SCORE_THRESHOLD}')
print('No human loop created. \n')
```

如果我们运行这段代码，将会看到以下响应：

```
Processing sample_review: "I enjoy this product"
Confidence score of 0.8727718591690063 for star rating of 3 is
    above threshold of 0.7
No human loop created.

Processing sample_review: "I am unhappy with this product"
Confidence score of 0.8727718591690063 for star rating of 3 is
    above threshold of 0.7
*** ==> Starting human loop with name: 72331439-0df9-4190-a42b-3e4048efb0a9

Processing sample_review: "It is okay"
Confidence score of 0.9679936170578003 for star rating of 4 is
    above threshold of 0.7
No human loop created.

Processing sample_review: "sometimes it works"
Confidence score of 0.6361567974090576 for star rating of 3 is
    less than the threshold of 0.7
*** ==> Starting human loop with name: e7994a4c-57bf-4578-aa27-dc5fb8c11d36
```

我们看到，有两个预测未达到我们的置信度阈值，并启动了人工审核循环。当指定的工作人员登录审核系统时，他们会看到提交的审核任务。

通过使用增强型AI，我们可以在公共或私有劳动力之间进行选择。公共劳动力与Amazon Mechanical Turk服务集成，该服务拥有数十万经过亚马逊预先筛选的人工标注员。我们也可以使用AWS Marketplace上列出的第三方、经过预先筛选的劳动力提供商。或者，我们可以使用同事或员工创建私有劳动力。

任务说明是“将评论分类为1（最差）到5（最佳）的星级评分。”工作人员看到输入数据“sometimes it works”，可能会将其分类为3星评分。请注意，我们可以将单个任务分配给多个人工审核员，以减轻人为偏见。Amazon A2I使用加权审核员评分来整合每个任务的多个响应。一旦所有审核任务完成，用户界面会从工作人员的界面中清除该任务。我们可以使用S3中这个新标注的数据来构建一个持续的管道，用于训练和改进我们的Comprehend自定义模型，如图10-15所示。

![图10-15. 用于改进模型预测的持续训练管道。](img/9bd647f63ec7996208e1a8053ccf3d1a_425_0.png)

我们的模型变得越准确，发送给工作人员的评论就越少。这个概念也称为“主动学习”，并在SageMaker Ground Truth中实现。

## 使用SageMaker Ground Truth的主动学习反馈循环

主动学习从人工标注工作流开始，然后在看到足够多的样本后过渡到自动标注。主动学习反馈循环用于持续重新训练模型，并提高未来标签预测的置信度。主动学习通过处理高置信度预测来帮助扩展数据标注过程，并释放劳动力，使其专注于需要专业人类智能的低置信度预测。

Amazon SageMaker Ground Truth是用于自动数据标注的增强型AI工作流实现。有了足够的数据，SageMaker Ground Truth将人工审核工作流与主动学习相结合。随着人工劳动力标注越来越多的数据，SageMaker Ground Truth会主动训练一个模型加入劳动力，并在新数据到达时执行自动标注。如果模型置信度不高，数据将被发送给人工劳动力进行审核。图10-16说明了SageMaker Ground Truth工作流以及从手动标注到自动标注的过渡。

![图10-16. SageMaker Ground Truth使用主动学习来增强人工数据标注。](img/9bd647f63ec7996208e1a8053ccf3d1a_426_0.png)

SageMaker Ground Truth提供预构建的标注工作流和任务模板，用于处理图像、文本和视频。我们也可以定义自定义工作流。在下面的示例中，我们将为图像创建一个主动学习管道。随着SageMaker Ground Truth看到越来越多的人工标签，它将在后台主动创建一个新的目标检测模型。SageMaker Ground Truth使用这个新模型自动检测图像中的目标，准确度不断提高。这使得人类可以专注于标注更难分类的图像。图10-17显示了SageMaker Ground Truth中的一个示例工作人员用户界面，用于检测和标注每张图像中的目标。

![图10-17. SageMaker Ground Truth中的示例工作人员用户界面。](img/9bd647f63ec7996208e1a8053ccf3d1a_426_1.png)

## 降低成本并提高性能

大多数管道编排引擎都支持某种类型的步骤缓存，以避免重新执行未更改的步骤。这称为管道“步骤缓存”。并且由于管道通常建立在其他原语（如SageMaker训练作业）之上，我们将重点介绍我们的SageMaker管道中使用的SageMaker训练作业的Spot实例成本节省。

### 缓存管道步骤

在某些情况下，我们可以重用先前成功管道步骤的结果，并避免再次运行该步骤。SageMaker Pipelines通过检查相同输入工件和参数的先前成功步骤执行来支持步骤缓存。其他编排器也支持管道步骤缓存，包括Kubeflow Pipelines。

要在SageMaker Pipelines中启用步骤缓存，我们在创建时为每个步骤提供一个缓存配置，如下所示，用于特征工程ProcessingStep。如果SageMaker Pipelines检测到原始数据集和处理参数未更改，SageMaker Pipelines将跳过步骤执行，重用生成的BERT嵌入，并继续执行管道：

```python
from sagemaker.workflow.steps import CacheConfig

cache_config_prepare = CacheConfig(
    enable_caching=True,
    expire_after=<EXPIRE_TIME>
)

experiment_config_prepare = {
    'ExperimentName': experiment_name,
    'TrialName': trial_name,
    'TrialComponentDisplayName': 'prepare'
}

processing_step = ProcessingStep(
    name='Processing',
    code='preprocess-scikit-text-to-bert-feature-store.py',
    processor=processor,
    inputs=processing_inputs,
    outputs=processing_outputs,
    job_arguments=[...],
    experiment_config=experiment_config_prepare,
    cache_config=cache_config_prepare
)
```

### 使用更便宜的Spot实例

SageMaker Pipelines建立在SageMaker原语（如训练作业）之上，这些原语支持Spot实例。我们在第7章中演示了如何为SageMaker训练作业启用Spot实例。请记住，在使用Spot实例进行训练时也要启用检查点，如下所示，在定义我们的估算器时：

```python
checkpoint_s3_uri = 's3://<BUCKET>/<CHECKPOINT_PREFIX>/'

estimator = TensorFlow(
    entry_point='tf_bert_reviews.py',
    source_dir='src',
    use_spot_instances=True,
    checkpoint_s3_uri=checkpoint_s3_uri,
    ...
)

training_step = TrainingStep(
    name='Train',
    estimator=estimator,
    ...
)
```

## 总结

在本章中，我们描述了有效的机器学习管道如何帮助提高模型质量，并释放人力资源以专注于更高层次的任务。我们确定了有效机器学习管道的关键组件，例如数据摄入时的数据质量检查和模型训练后的模型验证。我们演示了如何使用SageMaker Pipelines以及各种其他选项（包括AWS Step Functions、Kubeflow Pipelines、Apache Airflow、MLflow和TFX）来编排管道。

我们展示了如何使用SageMaker Pipelines实现管道自动化。我们讨论了基于事件的触发器，例如代码提交和新数据到达S3以启动管道执行。我们还学习了如何设置基于时间的计划和统计触发器来自动运行管道执行。我们展示了如何使用人在回路工作流来自动化数据标注，如何使用Amazon Augmented AI来提高模型准确性，以及如何使用SageMaker Ground Truth实现主动学习反馈循环。

掌握了如何创建可重复和自动化的管道的知识后，我们现在完全有能力将数据科学项目从实验阶段推进到生产阶段。我们通过自动化模型开发和模型部署工作流中的所有步骤来提高生产力并确保可重复性。我们通过实施GitOps实践来强制执行一致性和质量，从而提高可靠性。并且我们通过使用SageMaker跟踪所有管道步骤和执行来实现可审计性。

通过 ML Lineage Tracking 实现实验与输入/输出制品的追踪。我们还可以通过自动检查数据集、模型、预测和解释的统计属性变化来维护高质量模型。

在第 11 章中，我们将分析和机器学习扩展到流数据领域。我们将计算实时汇总统计信息、检测异常，并在持续的产品评论数据流上训练模型。

# 第 11 章

## 流式分析与机器学习

在前面的章节中，我们假设所有数据都集中存储在一个静态位置，例如基于 S3 的数据湖。而现实世界的数据是从全球多个不同来源持续不断地流式传输的。我们需要对数据流执行机器学习，以应对欺诈预防和异常检测等场景——在这些场景中，批处理的延迟是不可接受的。我们可能还希望对实时数据流运行持续分析，以获得竞争优势并缩短业务洞察的时间。

在本章中，我们将从客户评论训练数据集转向一个真实场景。我们将重点分析从所有可用在线渠道收集的持续产品评论消息流。客户-产品反馈无处不在，包括社交媒体渠道、合作伙伴网站和客户支持系统。我们需要尽快捕获这些关于产品的宝贵客户情绪，以识别趋势并快速做出反应。

借助流式分析和机器学习，我们能够分析持续的数据流，例如应用程序日志、社交媒体动态、电子商务交易、客户支持工单和产品评论。例如，我们可能希望通过分析实时产品评论来检测质量问题。

第一步，我们将分析客户的情绪，以便识别哪些客户可能需要优先关注。接下来，我们将对传入的评论消息运行持续的流式分析，以捕获每个产品类别的平均情绪。我们将为业务线（LOB）所有者在指标仪表板中可视化持续的平均情绪。LOB 所有者现在可以快速检测情绪趋势并采取行动。我们还将计算传入消息的异常分数，以检测数据模式或数据值中的异常。如果异常分数上升，我们将提醒负责的应用程序开发人员调查根本原因。作为最后一个指标，我们还将计算接收消息的持续近似计数。数字营销团队可以使用这个在线消息数量来衡量社交媒体活动的效果。

本章提供了描述性分析（汇总统计）和预测性分析的示例，使用了我们在前面章节中训练、调优和部署的基于 BERT 的 SageMaker 模型。

## 在线学习与离线学习

在第 9 章中，我们演示了如何通过使用来自示例客户评论应用程序的实时奖励数据持续训练强化学习模型来执行近实时“在线学习”。在线或增量机器学习是机器学习的一个小子集，并且在某种程度上难以适应经典的离线算法以进行有效的在线训练。在在线学习中，新数据被整合到模型中，而无需使用完整数据集进行完全重新训练。

通常，线性算法（如线性回归、逻辑回归和 K-Means 聚类）由于其背后相对简单的数学原理，使用实时数据训练起来稍微容易一些。Scikit-learn 通过在某些线性算法上使用 `partial_fit()` 函数支持增量学习。Apache Spark 支持线性回归和 K-Means 聚类的流式版本。

深度学习算法也能够进行在线学习，因为它们使用新数据的小批量持续对学习到的权重进行微小调整。事实上，任何时候我们从现有的模型检查点或预训练模型（而不是随机初始权重）训练深度学习模型时，我们本质上都在执行在线增量训练——尽管相对较慢，因为数据通常是从磁盘而不是从流中呈现给算法的。

## 流式应用程序

流式应用程序数据不同于 REST API 和关系数据库通常处理的传统应用程序数据。大数据的 3V 特征也适用于流数据：容量、速度和多样性。数据通常较小且可能具有不同的结构，但数量巨大——并且比典型应用程序数据快得多。REST API 的开销和关系数据库的引用完整性通常无法跟上高容量和高速流式应用程序的性能要求，这些应用程序可能消费半结构化或非结构化数据。

像 Apache Kafka 和 Amazon Kinesis 这样的分布式流式系统需要多个实例通过网络进行通信，以扩展和分担处理高容量和高速流的负载。由于需要多个实例通过网络进行通信，实例有时会根据网络延迟、硬件故障和其他意外情况以不同的速度处理数据。因此，分布式流式系统无法保证数据从流中消费的顺序与放入流中的顺序相同——这通常称为“全序”。

流式应用程序需要适应这种缺乏全序保证的情况，并维护自己的顺序概念。虽然我们在本章中没有详细介绍全序保证，但在构建流式应用程序时这是需要考虑的一点。一些分布式流式系统允许我们启用全序，但全序会对性能产生负面影响，并可能抵消构建流式应用程序的好处。

流式技术为我们提供了实时收集、处理和分析数据流的工具。AWS 提供了广泛的流式技术选项，包括 Amazon MSK 和 Kinesis 服务。通过 Kinesis Data Firehose，我们可以持续准备和加载数据到我们选择的目标。通过 Kinesis Data Analytics，我们可以使用 SQL 或 Apache Flink 应用程序在数据到达时处理和分析数据。Apache Flink 用 Scala 和 Java 编写，提供了高级流式分析功能，包括用于减少停机时间的检查点和用于提高性能的并行执行。

通过 Kinesis Data Streams，我们可以管理自定义应用程序的数据流摄取。通过 Kinesis Video Streams，我们可以捕获和存储视频流以进行分析。AWS Glue Data Catalog 帮助我们定义和强制执行结构化流数据的模式。我们可以使用像 Apache Avro 这样的自描述文件格式，与 AWS Glue Data Catalog、Kafka 和 Kinesis 一起，在整个流式应用程序中维护结构化数据。

## 流数据上的窗口查询

描述性流式分析通常受窗口约束来处理——按时间或按输入记录数。例如，我们可以指定一个 30 秒的窗口或 1,000 条输入记录。

如果我们实现基于时间的窗口，我们的输入记录需要包含一个时间戳列。Kinesis Data Analytics 自动添加一个名为 ROWTIME 的时间戳列，我们可以在 SQL 查询中使用它来定义基于时间的窗口。

Kinesis Data Analytics 支持三种不同类型的窗口：交错窗口、翻转窗口和滑动窗口。稍后，我们将使用窗口查询来实现使用流式产品评论数据的流式分析和机器学习用例。

## 交错窗口

交错窗口是基于时间的窗口，当新数据到达时打开，是聚合数据的推荐方式，因为它们减少了延迟或乱序数据。因此，如果我们需要分析以不一致时间到达但应聚合在一起的数据组，交错窗口是一个很好的选择。我们指定一个分区键来标识哪些记录属于一起。当匹配分区键的第一个事件到达时，交错窗口将打开。要关闭窗口，我们指定一个窗口存在时间，该时间从窗口打开时开始计算。我们使用 Kinesis 特定的 SQL 子句 `WINDOWED BY` 定义交错窗口。交错窗口将分区键和窗口长度作为参数：

```
...
FROM <stream-name>
WHERE <... optional statements...>
WINDOWED BY STAGGER(
    PARTITION BY <partition key(s)>
    RANGE INTERVAL '1' MINUTE
);
```

分区键可以是我们的产品评论消息出现的时间，以及产品类别：

```
PARTITION BY FLOOR(message_time TO MINUTE), product_category
```

生成的交错窗口如图 11-1 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_433_0.png)

在此示例中，我们看到四条数据记录到达：

| ROWTIME | message_time | product_category |
|---|---|---|
| 11:00:20 | 11:00:10 | BOOKS |
| 11:00:30 | 11:00:20 | BOOKS |
| 11:01:05 | 11:00:55 | BOOKS |
| 11:01:15 | 11:01:05 | BOOKS |

假设我们正在SQL查询中按产品类别计算数据记录的计数。一分钟的交错窗口将按如下方式聚合记录：

| ROWTIME | message_time | product_category | count |
|---|---|---|---|
| 11:01:20 | 11:00:00 | BOOKS | 3 |
| 11:02:15 | 11:01:00 | BOOKS | 1 |

我们的交错窗口按一分钟间隔进行分组。当收到每个产品类别的第一条消息时，窗口打开。对于BOOKS，这发生在ROWTIME为11:00:20时。一分钟窗口在11:01:20过期。此时，会输出一条记录，其中包含落入此一分钟窗口的结果（基于ROWTIME和message_time）。此示例中的计数为3。第四条数据记录的message_time在该一分钟窗口之外，因此被单独聚合。发生这种情况是因为message_time被指定在分区键中。例如，第一个窗口中message_time的分区键是11:00。

## 滚动窗口

滚动窗口在非重叠的窗口中处理流式数据记录，最适合在固定时间间隔打开和关闭的离散时间窗口。在此，每条数据记录属于一个特定窗口，并且只被处理一次，如图11-2所示。

使用GROUP BY SQL子句的聚合查询在滚动窗口中处理行：

```
SELECT ...
FROM <stream-name>
GROUP BY <column>,
    STEP(<stream-name>.ROWTIME BY INTERVAL '60' SECOND);
```

![](img/9bd647f63ec7996208e1a8053ccf3d1a_435_0.png)

图11-2. 滚动窗口。

在此示例中，滚动窗口是一个基于时间的一分钟窗口。我们按ROWTIME对记录进行分组。STEP函数将ROWTIME向下舍入到最近的分钟。请注意，STEP可以将值向下舍入到任意间隔，而FLOOR函数只能将时间值向下舍入到整个时间单位，例如小时、分钟或秒。

## 滑动窗口

滑动窗口使用固定间隔和固定大小持续聚合数据。它们随时间持续滑动。我们可以使用显式的WINDOW子句而不是GROUP BY子句来创建滑动窗口，并且间隔可以是基于时间的或基于行的。滑动窗口可以重叠，并且一条数据记录可以属于多个窗口。如果一条数据记录属于多个窗口，则该记录将在每个窗口中被处理，如图11-3所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_435_1.png)

图11-3. 滑动窗口。

以下示例创建一个一分钟滑动窗口：

```
SELECT ...
FROM <stream-name>
WINDOW W1 AS (
    PARTITION BY <column>
    RANGE INTERVAL '1' MINUTE PRECEDING);
```

我们也可以基于行数定义滑动窗口：

```
SELECT ...
FROM <stream-name>
WINDOW
    last2rows AS (PARTITION BY <column> ROWS 2 PRECEDING),
    last10rows AS (PARTITION BY <column> ROWS 10 PRECEDING);
```

在此示例中，我们创建了一个2行滑动窗口和一个10行滑动窗口。2行滑动窗口将与10行滑动窗口重叠。如果我们计算不同大小记录批次的平均指标，这种场景非常有用。

现在我们对如何使用窗口化查询有了更好的理解，让我们使用AWS来实现我们的在线产品评论示例。

## AWS上的流式分析与机器学习

我们将使用Kinesis服务来实现我们的在线产品评论示例。为简单起见，假设流处理团队已经解析了社交媒体源消息，并为每条消息附加了唯一的评论ID和相关的产品类别。

我们从这些消息的摄入开始。我们设置一个Kinesis Data Firehose传送流，它接收消息并将其持续传送到S3位置，如图11-4中的“摄入和存储消息”列所示。

我们还希望使用客户情感来丰富消息。我们可以利用前几章中微调的基于BERT的模型，将消息分类为星级评分，如图11-4中的“检测客户情感”列所示。星级评分将作为情感的代理指标。我们可以将预测的4到5星评级映射为正面情感，3星评级映射为中性情感，1到2星评级映射为负面情感。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_437_0.png)

图11-4. 在线产品评论消息的流式数据架构。

接下来，我们希望分析我们的消息。我们设置Kinesis Data Analytics来处理我们的情感丰富消息，如图11-4中的“分析和计算指标”列所示。Kinesis Data Analytics使我们能够在流式数据上运行SQL查询。Kinesis Data Analytics SQL基于ANSI 2008 SQL标准，并扩展了处理流式数据的功能。

我们定义一个SQL查询，持续计算平均星级评分以反映情感变化，并将结果推送到实时指标仪表板，如图11-4中的“可视化和消费指标”列所示。我们定义另一个SQL查询，根据消息数据持续计算异常分数，以捕获任何意外的模式或数据值。例如，我们突然收到一个不存在的100星评级。解析消息的应用程序一定有错误。在这种情况下，我们希望通知负责团队调查可能的根本原因并修复问题。在第三个SQL查询中，我们持续计算消息的近似计数，数字营销团队的应用程序可以使用这些消息来评估和引导社交媒体活动。

SQL查询在我们的传入产品评论消息数据流上持续运行。我们可以通过基于时间或基于行的窗口来定义流式数据记录的小批次。在计算每个批次的平均值和近似计数时，我们可以将SQL查询限制在这些小批次（窗口）的流式数据记录。这种类型的SQL查询称为*窗口化查询*。

## 使用Amazon Kinesis、AWS Lambda和Amazon SageMaker对实时产品评论进行分类

我们设置一个Kinesis Data Firehose传送流来接收和转换来自客户的实时消息，如图11-5所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_438_0.png)

1. 我们接收实时输入数据并预测星级评分以推导客户情感。该情感可用于快速识别可能需要我们高度关注的客户。
2. Kinesis Firehose允许我们借助Lambda函数转换数据记录。我们构建一个Lambda函数，该函数接收Firehose数据记录，并将评论消息发送到托管我们微调的基于BERT模型的SageMaker端点。
3. 模型预测star_rating，我们的Lambda函数将其添加到原始数据记录中；然后该函数将新记录返回给我们的Firehose传送流。
4. Firehose传送流随后将转换后的数据记录传送到我们指定的S3存储桶。Kinesis Firehose还允许我们保留原始数据记录的备份。我们可以将这些备份数据记录传送到另一个S3存储桶。

## 使用Amazon Kinesis Data Firehose实现流式数据摄入

Kinesis Data Firehose是一项完全托管的服务，用于将实时流式数据传送到Amazon S3、Redshift、Elasticsearch或任何自定义HTTP端点等目标。

作为数据源，我们可以选择DirectPut或Kinesis Data Stream。通过DirectPut，我们可以直接将数据发送到传送流，或从AWS IoT、CloudWatch Logs或CloudWatch Events检索数据。在我们的示例中，我们将选择DirectPut。

## 创建Lambda函数以调用SageMaker端点

在创建Kinesis Firehose传送流之前，我们需要创建Lambda函数来调用我们的SageMaker端点。Lambda函数通过提供一种简单的机制来帮助扩展我们的Python代码，该机制可以根据流负载的增加或减少动态增加或减少基于Python的Lambda函数数量——每个函数运行自己的Python解释器。这在概念上类似于通过添加更多在实例上运行的进程和解释器来扩展单个实例上的Python。Lambda函数的此自动扩展功能类似于我们在第9章中介绍的SageMaker端点的自动扩展功能。

我们创建一个Lambda函数，该函数从Kinesis Firehose传送流接收数据记录。除了recordID等Kinesis元数据外，每条数据记录还包含review_id、product_category和实际的review_body。我们解析review_body并将其发送到指定的SageMaker端点。我们接收预测结果，将其添加到数据记录中，并将带有原始recordID的修改后数据记录返回给Kinesis Data Firehose。

以下是我们的Lambda函数的Python代码摘录，该函数在新数据推送到Kinesis流时调用SageMaker端点：

```
ENDPOINT_NAME = os.environ['ENDPOINT_NAME']
runtime = boto3.client('runtime.sagemaker')

def lambda_handler(event, context):
    outputs = []

    for record in event['records']:
        ...
        inputs = [
            {"features": [review_body]}
        ]

        response = runtime.invoke_endpoint(
            EndpointName=ENDPOINT_NAME,
            ContentType='application/jsonlines',
```

## 创建 Kinesis Data Firehose 传输流

我们将传输流类型配置为 DirectPut，以便可以直接将产品评论放入流中。同时，为了存储流数据记录，我们定义了指向 S3 存储桶的 ExtendedS3DestinationConfiguration。我们在 ProcessingConfiguration 中添加了 Lambda 函数，该函数调用 SageMaker Endpoint 并将预测的星级评分添加到我们的数据中。我们在 S3BackupConfiguration 中指定了另一个 S3 存储桶，用于备份原始产品评论（转换前）。

以下是使用上述所有配置以编程方式创建 Kinesis Data Firehose 传输流的代码：

```python
firehose = boto3.Session().client(service_name='firehose', region_name=region)

response = firehose.create_delivery_stream(
    DeliveryStreamName=<FIREHOSE_NAME>,
    DeliveryStreamType='DirectPut',
    ExtendedS3DestinationConfiguration={
        'RoleARN': <KINESIS_ROLE_ARN>,
        'BucketARN': <S3_BUCKET_ARN>,
        'Prefix': 'kinesis-data-firehose/',
        ...
        'ProcessingConfiguration': {
            'Enabled': True,
            'Processors': [{
                'Type': 'Lambda',
                'Parameters': [
                    {
                        'ParameterName': 'LambdaArn',
                        'ParameterValue': '<LAMBDA_ARN>:$LATEST'
                    },
                    ...
                ]
            }]
        },
        'S3BackupMode': 'Enabled',
        'S3BackupConfiguration': {
            'RoleARN': <KINESIS_ROLE_ARN>,
            'BucketARN': <BACKUP_S3_BUCKET_ARN>,
            'Prefix': 'kinesis-data-firehose-source-record/',
            ...
        },
        ...
    }
)
```

我们需要等待几秒钟，让传输流变为活动状态。然后，我们就可以在 Kinesis Data Firehose 传输流上放置一些实时消息并查看结果。

## 向流中发送消息

为了模拟我们持续的在线产品评论消息流，我们可以从 Amazon Customer Reviews 数据集中读取示例客户评论，并将包含 review_id、product_category 和 review_body 的消息发送到 Kinesis Data Firehose，如下所示：

```python
import boto3
import csv
import pandas as pd

firehose = boto3.Session().client(service_name='firehose', region_name=region)

# Read in sample reviews
df = pd.read_csv('./data/amazon_reviews_us_Digital_Software_v1_00.tsv.gz',
                 delimiter='\t',
                 quoting=csv.QUOTE_NONE,
                 compression='gzip')

# Generate 500 online messages
step = 1
for start_idx in range(0, 500, step):
    end_idx = start_idx + step

    # Create message (review_id, product_category, review_body)
    df_messages = df[['review_id',
                      'product_category',
                      'review_body']][start_idx:end_idx]

    reviews_tsv = df_messages.to_csv(sep='\t',
                                     header=None,
                                     index=False)

    # Put messages on Firehose
    response = firehose.put_record(
        Record={
            'Data': reviews_tsv.encode('utf-8')
        },
        DeliveryStreamName=<FIREHOSE_NAME>
    )
```

一旦消息到达，Firehose 就会调用指定的 Lambda 函数 InvokeSageMakerEndpointFromKinesis 来转换数据。我们可以看到原始消息格式，其中包含 review_id、product_category 和 review_body：

```
['R1066MVAFC477L', 'Digital_Software', "It's good"]
```

我们的 Lambda 函数解析 review_body "It's good"，将其发送到 SageMaker Endpoint，接收端点响应，并解码出星级评分预测结果为 5。

在最后一步，Lambda 函数将星级评分添加到原始数据记录中，并将其返回给 Kinesis Data Firehose：

```
R1066MVAFC477L    5    Digital_Software    It's good
```

我们还可以检查为 Kinesis Data Firehose 指定的 S3 存储桶目标。在这里，我们应该能找到转换后的数据记录：

确实，在 `s3://<bucket>/kinesis-data-firehose/<year>/<month>/<day>/<hour>` 处，我们找到了一个包含以下（缩短的）输出的文件：

```
...
R2EI7QLPK4LF7U 5    Digital_Software    So far so good
R1W50MFK1Q3I3O 3    Digital_Software    Needs a little more work.....
RPZWSYWRP92GI 1    Digital_Software    Please cancel.
R2WQWM04XHD9US 5    Digital_Software    Works as Expected!
...
```

这些就是我们转换后的数据记录。我们还配置了 Firehose 来备份我们的源数据记录。同样，我们可以检查我们为备份指定的 S3 存储桶：

`s3://<bucket>/kinesis-data-firehose-source-record/<year>/<month>/<day>/<hour>`

我们找到了另一个包含类似源记录的文件：

```
...
R2EI7QLPK4LF7U Digital_Software    So far so good
R1W50MFK1Q3I3O Digital_Software    Needs a little more work.....
RPZWSYWRP92GI Digital_Software    Please cancel.
R2WQWM04XHD9US Digital_Software    Works as Expected!
...
```

注意缺少的星级评分。这里缺少星级评分，因为这是最初接收到的产品评论消息。此数据代表了我们通过 Lambda 函数调用基于 BERT 的模型来预测并添加星级评分到流数据记录之前的产品评论消息。我们保留此原始数据作为备份。

这表明使用 Kinesis Data Firehose 进行流数据摄取和数据转换是有效的。现在让我们进入下一步。

## 使用流式分析汇总实时产品评论

我们想要持续计算的第一个业务指标是每个产品类别的平均情感。我们可以将结果推送到实时指标仪表板。在我们的示例实现中，我们将把平均星级评分（作为情感的代理指标）发布到 Amazon CloudWatch。业务线所有者现在可以快速检测情感趋势并采取行动。

我们持续计算的另一个业务指标是基于消息数据的异常分数，以捕获任何意外的模式或数据值。如果发生应用程序错误，我们希望通知负责的团队，以调查可能的根本原因并快速修复。对于我们的实现，我们将使用 Amazon Simple Notification Service (Amazon SNS) 通过电子邮件发送计算出的异常分数。Amazon SNS 是一项完全托管的服务，用于发送短信、电子邮件和移动推送通知。

作为最后一个指标，我们持续计算产品评论消息的近似数量，数字营销团队可以使用这些数据来评估和指导在线活动。对于我们的实现，我们将把近似数量作为连续记录流传递到 Kinesis Data Stream。数字营销团队可以开发一个自定义应用程序，从 Kinesis Data Stream 中读取数据记录，并根据需要处理这些记录。

图 11-6 展示了我们演进后的流数据用例实现。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_444_0.png)

## 设置 Amazon Kinesis Data Analytics

我们将设置一个 Kinesis Data Analytics 应用程序来分析我们的产品评论消息。Kinesis Data Analytics 使我们能够对流数据运行 SQL 查询。

我们将使用 Kinesis Data Firehose 交付流作为 Kinesis Data Analytics 应用程序的输入源。然后，我们将开发一个 Kinesis Data Analytics 应用来执行 SQL 查询，以计算传入消息的平均情感、异常分数和近似计数。

与 Kinesis Data Firehose 类似，我们也可以选择预处理传入的流数据。我们将重用现有的 Lambda 函数来调用 SageMaker 端点，并接收我们传入消息的星级评分。星级评分将再次作为我们情感的代理指标。

> 为什么不重用 Kinesis Firehose 中已包含星级评分的转换后数据记录？那些转换后的记录会直接被发送到 S3 目标存储桶。在 Kinesis Data Analytics 中，我们只能从 Firehose 交付流接收源数据记录。

Kinesis Data Analytics 支持将分析结果发送到多种目标。我们将设置两个 Lambda 函数和一个 Kinesis Data Stream 作为目标。我们可以利用 Lambda 函数与 Amazon CloudWatch 和 Amazon SNS 进行集成。让我们从目标开始，实现此架构所需的组件。

## 创建 Kinesis Data Stream 以将数据交付到自定义应用程序

Kinesis Data Streams 用于实时摄取大量数据、存储数据，并使数据可供消费者应用程序使用。Kinesis Data Streams 存储的数据单元是数据记录。一个数据流代表一组数据记录。数据流中的数据记录被分布到分片中。一个分片包含流中的一系列数据记录。当我们创建流时，需要指定流的分片数量。流的总容量是其所有分片容量之和。我们可以根据需要增加或减少流中的分片数量。

在流数据的上下文中，我们经常提到生产者和消费者。生产者是生成数据的应用程序或服务。消费者是接收流数据以进行进一步处理的应用程序或服务。图 11-7 展示了 Kinesis Data Stream 的高级架构。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_446_0.png)

图 11-7。Kinesis Data Stream 架构由数据生产者和消费者组成，数据记录被分布到分片中。

请注意，数据仅在 Kinesis Data Streams 中临时存储。Kinesis Data Stream 的默认数据保留期目前限制为 24 小时。但是，我们可以增加数据保留期以进行长期保留，最长可达一年。更长的保留期有助于满足合规性要求，而无需将数据移动到 S3 等长期存储中。更高的保留时间也有助于应对背压场景，即当推送到流的数据意外增加时，消费者无法跟上生产者。在这种情况下，Kinesis 会存储流数据，直到消费者扩展以处理峰值——或者数据量减少，消费者能够赶上。更长的保留期还允许我们直接从 Kinesis 使用在线数据更快地训练模型——或者将在线 Kinesis 数据与 S3 中的离线数据相结合。

在我们的示例中，Kinesis Data Stream 将接收我们消息近似计数的结果，因此生产者是 Kinesis Data Analytics 应用程序。消费者可以是任何自定义应用程序。在我们的示例中，我们建议使用来自数字营销团队的应用程序。图 11-8 突出了我们即将实现的架构中的当前步骤。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_447_0.png)

图 11-8。Kinesis Data Stream 用作近似计数的 Kinesis Data Analytics 目标。

以下是创建 Kinesis Data Stream 的代码：

```python
kinesis = boto3.Session().client(service_name='kinesis',
                                region_name=region)

kinesis.create_stream(
    StreamName=<STREAM_NAME>,
    ShardCount=<SHARD_COUNT>
)
```

我们需要等待几分钟，让 Kinesis Data Stream 变为活动状态。

我们可以通过以下代码以编程方式检查流的状态并等待流变为活动状态：

```python
import time

status = ''
while status != 'ACTIVE':
    r = kinesis.describe_stream(StreamName=<STREAM_NAME>)
    description = r.get('StreamDescription')
    status = description.get('StreamStatus')
    time.sleep(5)
```

接下来，让我们创建一个 Lambda 函数，作为我们异常分数的 Kinesis Data Analytics 目标。

## 创建 AWS Lambda 函数以通过 Amazon SNS 发送通知

在我们的 Kinesis Data Analytics 应用程序中，我们将为数据计算一个异常分数。如果异常分数上升，我们希望通知应用程序开发人员进行调查和修复问题。为了发送通知，我们利用 Amazon SNS。我们将向负责团队发送一封电子邮件，其中包含根据我们传入消息计算出的最新异常分数。

由于 Amazon SNS 不直接支持作为 Kinesis Data Analytics 目标，我们创建另一个 Lambda 函数作为代理目标。图 11-9 突出了我们即将实现的架构中的步骤。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_448_0.png)

图 11-9。Lambda 函数用作异常分数的 Kinesis Data Analytics 目标。

以下是创建 Amazon SNS 主题的代码：

```python
import boto3

sns = boto3.Session().client(service_name='sns', region_name=region)

response = sns.create_topic(
    Name=<SNS_TOPIC_NAME>,
)

sns_topic_arn = response['TopicArn']
```

以下是我们的 Lambda 函数代码 *push_notification_to_sns.py* 的摘录，该函数记录输入记录批次中的最高异常分数，并将分数发布到 Amazon SNS 主题：

```python
import boto3
import base64
import os

SNS_TOPIC_ARN = os.environ['SNS_TOPIC_ARN']
sns = boto3.client('sns')

def lambda_handler(event, context):
    output = []
    highest_score = 0
    ...
    r = event['records']

    for record in event['records']:
        try:
            payload = base64.b64decode(record['data'])
            text = payload.decode("utf-8")
            score = float(text)
            if (score != 0) and (score > highest_score):
                highest_score = score
                output.append({'recordId': record['recordId'],
                    'result': 'Ok'})
            ...

    if (highest_score != 0):
        sns.publish(TopicArn=SNS_TOPIC_ARN,
            Message='New anomaly score: {}'
                .format(str(highest_score)),
            Subject='New Reviews Anomaly Score Detected')

    return {'records': output}
```

与之前的 Lambda 函数类似，我们可以以编程方式创建此 Lambda 函数，并使用设置为 Amazon SNS 主题 ARN 的环境变量更新该函数。

我们可以通过以下方式订阅 Amazon SNS 主题以接收 Amazon SNS 通知：

```python
response = sns.subscribe(
    TopicArn=sns_topic_arn,
    Protocol='email',
    Endpoint='<EMAIL_ADDRESS>',
)
```

我们还有一个 Lambda 函数需要实现。

## 创建 AWS Lambda 函数以将指标发布到 Amazon CloudWatch

在我们的 Kinesis Data Analytics 应用程序中，我们还将计算流消息窗口上的平均情感。我们希望将平均情感结果作为自定义指标发布到 CloudWatch。同样，我们将使用星级评分作为我们情感的代理指标。由于 CloudWatch 不直接支持作为 Kinesis Data Analytics 目标，我们需要另一个 Lambda 函数作为代理目标。图 11-10 突出了我们即将实现的架构中的步骤。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_450_0.png)

图 11-10. 一个 Lambda 函数被用作 Kinesis Data Analytics 的目标，用于计算平均星级评分。

以下是我们的 Lambda 函数代码 *deliver_metrics_to_cloudwatch.py* 的摘录，用于将平均星级评分作为自定义指标发布到 CloudWatch：

```python
client = boto3.client('cloudwatch')

def lambda_handler(event, context):
    output = []
    ...

    for record in event['records']:
        payload = base64.b64decode(record['data'])
        datapoint = float(payload)

        client.put_metric_data(
            Namespace='kinesis/analytics/AVGStarRating',
            MetricData=[
                {
                    'MetricName': 'AVGStarRating',
                    'Dimensions': [
                        {
                            'Name': 'Product Category',
                            'Value': 'All'
                        }
                    ],
                    'Value': datapoint,
                    'StorageResolution': 1
                }
            ]
        )
        output.append({'recordId': record['recordId'], 'result': 'Ok'})
    ...
    return {'records': output}
```

创建 Lambda 函数后，我们就完成了所有 Kinesis Data Analytics 应用程序目标的设置，现在可以创建 Kinesis Data Analytics 应用程序了。

## 在 Kinesis Data Analytics 中转换流数据

类似于 Kinesis Data Firehose 中的数据转换功能，我们可以在 Kinesis Data Analytics 中转换传入的流数据。我们可以使用 Lambda 函数来转换、转换格式、丰富或过滤我们的流数据。此步骤在 Data Analytics 应用程序为数据流创建模式之前执行。在我们的示例中，我们将重用为 Kinesis Data Firehose 数据转换创建的 Lambda 函数。我们将再次使用该函数用星级评分来丰富我们的消息。图 11-11 展示了此步骤的详细信息。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_451_0.png)

工作流程如下：

1.  我们在 Kinesis Data Firehose 传送流上接收产品评论消息，该传送流将记录传送到 S3。
2.  我们设置 Kinesis Data Analytics 应用程序，以 Firehose 传送流作为输入流。应用程序从 Firehose 传送流接收产品评论消息，并将其发送到 Lambda 函数进行预处理。
3.  我们重用 Lambda 函数 `InvokeSageMakerEndpointFromKinesis`，该函数调用托管在 SageMaker Endpoint 上的基于 BERT 的模型，根据我们产品评论消息中的评论文本预测星级评分。
4.  Lambda 函数从我们的模型接收预测的星级评分，并将其附加到产品评论消息。
5.  Lambda 函数将丰富了星级评分的产品评论消息返回给 Kinesis Data Analytics 应用程序。现在，丰富后的产品评论消息被用作所有后续 SQL 查询的输入。

由于我们已经有了 Lambda 函数，我们可以继续为应用程序开发 SQL 查询。

## 理解应用内流和泵

Kinesis Data Analytics 应用程序中的一个重要概念是应用内流和泵。在我们的示例中，我们将使用 Firehose 传送流作为 Data Analytics 应用程序的输入。此输入流需要映射到 Data Analytics 应用程序中的一个应用内流。一旦映射完成，数据就会持续从输入流流入应用内流。我们可以将应用内流视为一个表，然后可以使用 SQL 语句对其进行查询。由于我们处理的不是真正的表，而是一个连续的数据流，因此我们称之为流。

请注意，Kinesis Data Analytics 应用内流仅存在于分析应用程序内部。它们存储我们 SQL 查询的中间结果。如果我们想在应用程序外部处理结果，需要将应用内流映射到受支持的 Kinesis Data Analytics 目标。因此，我们设置了三个不同的目标来捕获应用内流的结果。

以下是创建一个包含三列的应用内流 (MY_STREAM) 的示例：

```sql
CREATE OR REPLACE STREAM "MY_STREAM" (
    "column1" BIGINT NOT NULL,
    "column2" INTEGER,
    "column3" VARCHAR(64));
```

要将数据插入此流，我们需要一个泵。可以将泵视为一个持续运行的插入查询，它将数据从一个应用内流插入到另一个应用内流。

这是一个创建泵 (MY_PUMP) 并通过从另一个 INPUT_STREAM 选择数据记录将数据插入 MY_STREAM 的示例：

```sql
CREATE OR REPLACE PUMP "MY_PUMP" AS
INSERT INTO "MY_STREAM" ( "column1",
"column2",
"column3")
SELECT STREAM inputcolumn1,
inputcolumn2,
inputcolumn3
FROM "INPUT_STREAM";
```

假设我们 Data Analytics 应用程序中的输入流（我们的 Firehose 传送流）名为 SOURCE_SQL_STREAM_001。

## Amazon Kinesis Data Analytics 应用程序

让我们创建三个应用内流来计算平均 star_rating、异常分数和近似消息计数。

### 计算平均星级评分

我们的第一个应用内流名为 AVG_STAR_RATING_SQL_STREAM。我们使用 GROUP BY 语句（指定 INTERVAL '5'）计算在五秒翻转窗口内接收消息的平均星级评分。

以下是实现此功能的 SQL 代码：

```sql
CREATE OR REPLACE STREAM "AVG_STAR_RATING_SQL_STREAM" (
avg_star_rating DOUBLE);

CREATE OR REPLACE PUMP "AVG_STAR_RATING_SQL_STREAM_PUMP" AS
INSERT INTO "AVG_STAR_RATING_SQL_STREAM"
SELECT STREAM AVG(CAST("star_rating" AS DOUBLE)) AS avg_star_rating
FROM "SOURCE_SQL_STREAM_001"
GROUP BY
STEP("SOURCE_SQL_STREAM_001".ROWTIME BY INTERVAL '5' SECOND);
```

### 检测流数据中的异常

第二个应用内流名为 ANOMALY_SCORE_SQL_STREAM。我们利用内置的 RANDOM_CUT_FOREST 实现，在消息的滑动窗口上计算异常分数。

Kinesis Data Analytics 中的随机切割森林 (RCF) 实现基于 AWS 共同撰写的“Robust Random Cut Forest Based Anomaly Detection on Streams”研究论文。该论文详细介绍了使用 RCF 进行实时数据流的在线学习。但是，AWS 还提供 RCF 用于使用内置 SageMaker 算法进行离线批量训练。RCF 也用于 QuickSight 中的异常检测。

Kinesis Data Analytics 中的 RANDOM_CUT_FOREST 函数构建一个机器学习模型，为每条消息中的数值计算异常分数。该分数表示该值与观察到的趋势相比的差异程度。该函数还为每列计算一个归因分数，反映该特定列中数据的异常程度。所有列的所有归因分数之和就是整体异常分数。

由于 RANDOM_CUT_FOREST 作用于数值，我们将基于星级评分计算异常分数。RANDOM_CUT_FOREST 函数唯一必需的参数是指向我们输入流的指针，我们使用 CURSOR 函数定义它。以下是实现此功能的 SQL 代码：

```sql
CREATE OR REPLACE STREAM "ANOMALY_SCORE_SQL_STREAM" (
    anomaly_score DOUBLE);

CREATE OR REPLACE PUMP "ANOMALY_SCORE_STREAM_PUMP" AS
INSERT INTO "ANOMALY_SCORE_SQL_STREAM"
SELECT STREAM anomaly_score
FROM TABLE(RANDOM_CUT_FOREST(
    CURSOR(SELECT STREAM "star_rating"
    FROM "SOURCE_SQL_STREAM_001")
    )
);
```

### 计算流数据的近似计数

第三个应用内流名为 APPROXIMATE_COUNT_SQL_STREAM。我们计算在五秒翻转窗口内传入消息的近似计数。Kinesis Data Analytics 有一个内置函数 COUNT_DISTINCT_ITEMS_TUMBLING 用于计算近似计数，翻转窗口大小设置为五秒。该函数使用 HyperLogLog 算法，该算法在小型数据结构中存储大量近似计数。

以下 SQL 代码实现了在五秒翻转窗口内 review_id 列的不同项的近似计数：

```sql
CREATE OR REPLACE STREAM "APPROXIMATE_COUNT_SQL_STREAM"(
    number_of_distinct_items BIGINT);

CREATE OR REPLACE PUMP "APPROXIMATE_COUNT_STREAM_PUMP" AS
INSERT INTO "APPROXIMATE_COUNT_SQL_STREAM"
SELECT STREAM number_of_distinct_items
FROM TABLE(COUNT_DISTINCT_ITEMS_TUMBLING(
    CURSOR(SELECT STREAM "review_id" FROM "SOURCE_SQL_STREAM_001"),'review_id', 5)
);
```

## 创建 Kinesis Data Analytics 应用程序

我们现在已完全准备好创建 Kinesis Data Analytics 应用程序，因此首先让我们创建一个组合的 SQL 语句，其中包含我们的三个 SQL 查询，用于计算平均星级评分、检测异常以及计算给定窗口大小内流数据的近似计数。我们在创建应用程序时，将这个组合的 SQL 查询作为 `ApplicationCode` 传递。以下是代码：

```python
in_app_stream_name = 'SOURCE_SQL_STREAM_001' # Firehose 输入流
window_seconds = 5

sql_code = '''
    CREATE OR REPLACE STREAM "AVG_STAR_RATING_SQL_STREAM" (
        avg_star_rating DOUBLE);
    CREATE OR REPLACE PUMP "AVG_STAR_RATING_SQL_STREAM_PUMP" AS
        INSERT INTO "AVG_STAR_RATING_SQL_STREAM"
            SELECT STREAM AVG(CAST("star_rating" AS DOUBLE))
            AS avg_star_rating
            FROM "{}"
            GROUP BY
            STEP("{}".ROWTIME BY INTERVAL '{}' SECOND);

    CREATE OR REPLACE STREAM "ANOMALY_SCORE_SQL_STREAM"
    (anomaly_score DOUBLE);
    CREATE OR REPLACE PUMP "ANOMALY_SCORE_STREAM_PUMP" AS
        INSERT INTO "ANOMALY_SCORE_SQL_STREAM"
            SELECT STREAM anomaly_score
            FROM TABLE(RANDOM_CUT_FOREST(
                CURSOR(SELECT STREAM "star_rating"
                    FROM "{}"
                )
            )
        );

    CREATE OR REPLACE STREAM "APPROXIMATE_COUNT_SQL_STREAM"
    (number_of_distinct_items BIGINT);
    CREATE OR REPLACE PUMP "APPROXIMATE_COUNT_STREAM_PUMP" AS
        INSERT INTO "APPROXIMATE_COUNT_SQL_STREAM"
            SELECT STREAM number_of_distinct_items
            FROM TABLE(COUNT_DISTINCT_ITEMS_TUMBLING(
                CURSOR(SELECT STREAM "review_id" FROM "{}"),
                'review_id',
                {}
            )
        );
    '''.format(in_app_stream_name,
               in_app_stream_name,
               window_seconds,
               in_app_stream_name,
               in_app_stream_name,
               window_seconds)
```

接下来，让我们创建 Kinesis Data Analytics 应用程序。我们将应用程序输入设置为 Firehose 交付流，并配置 `InputProcessingConfiguration` 以调用我们的 Lambda 函数，该函数调用基于 BERT 的模型。然后，我们定义 `InputSchema` 以匹配我们丰富的、包含 `review_id`、`star_rating`、`product_category` 和 `review_body` 的产品评论消息。

对于应用程序输出，我们引用三个 SQL 查询的应用内流名称并定义目标。我们将目标 `AVG_STAR_RATING_SQL_STREAM` 和 `ANOMALY_SCORE_SQL_STREAM` 设置为相应的 Lambda 函数。我们将 `APPROXIMATE_COUNT_SQL_STREAM` 连接到 Kinesis Data Stream 目标。以下是创建 Kinesis Data Application 并引用先前定义的 `sql_code` 的代码：

```python
kinesis_analytics = boto3.Session().client(service_name='kinesisanalytics',
                           region_name=region)

response = kinesis_analytics.create_application(
    ApplicationName=kinesis_data_analytics_app_name,
    Inputs=[
        {
            'NamePrefix': 'SOURCE_SQL_STREAM',
            'KinesisFirehoseInput': {
                ...
            },
            'InputProcessingConfiguration': {
                'InputLambdaProcessor': {
                    ...
                }
            },
            'InputSchema': {
                'RecordFormat': {
                    'RecordFormatType': 'CSV',
                    'MappingParameters': {
                        'CSVMappingParameters': {
                            'RecordRowDelimiter': '\n',
                            'RecordColumnDelimiter': '\t'
                        }
                    }
                },
                'RecordColumns': [
                    {
                        'Name': 'review_id',
                        ...
                    },
                    {
                        'Name': 'star_rating',
                        ...
                    },
                    {
                        'Name': 'product_category',
                        ...
                    },
                    {
                        'Name': 'review_body',
                        ...
                    }
                ]
            }
        }
    ],
    Outputs=[
        {
            'Name': 'AVG_STAR_RATING_SQL_STREAM',
            'LambdaOutput': {
                ...
            },
            'DestinationSchema': {
                'RecordFormatType': 'CSV'
            }
        },
        {
            'Name': 'ANOMALY_SCORE_SQL_STREAM',
            'LambdaOutput': {
                ...
            },
            'DestinationSchema': {
                'RecordFormatType': 'CSV'
            }
        },
        {
            'Name': 'APPROXIMATE_COUNT_SQL_STREAM',
            'KinesisStreamsOutput': {
                ...
            },
            'DestinationSchema': {
                'RecordFormatType': 'CSV'
            }
        }
    ],
    ApplicationCode=sql_code
)
```

## 启动 Kinesis Data Analytics 应用程序

创建 Kinesis Data Analytics 应用程序后，我们必须显式启动应用程序才能接收和处理数据。以下是启动 Kinesis Data Analytics 应用程序的代码：

```python
input_id = response['ApplicationDetail']['InputDescriptions'][0]['InputId']

response = kinesis_analytics.start_application(
    ApplicationName=kinesis_data_analytics_app_name,
    InputConfigurations=[
        {
            'Id': input_id,
            'InputStartingPositionConfiguration': {
                'InputStartingPosition': 'NOW'
            }
        }
    ]
)
```

## 将消息放入流中

一旦应用程序运行，我们可以通过将消息放入流中来测试我们的流处理管道。为了模拟我们持续的在线产品评论消息流，我们重用了之前的代码。我们从 Amazon Customer Reviews Dataset 中读取示例客户评论，并将包含 `review_id`、`product_category` 和 `review_body` 的消息发送到 Kinesis Data Firehose。我们的 Kinesis Data Analytics 应用程序配置为使用 Firehose 交付流作为输入源。

让我们回顾一下 Data Analytics 应用程序的结果。如果我们在 AWS 控制台中打开 Kinesis Data Analytics 应用程序，我们可以看到源和目标配置，如图 11-12 和 11-13 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_458_0.png)

Firehose 交付流被映射到应用内流 `SOURCE_SQL_STREAM_001`。我们还使用 Lambda 函数 `InvokeSageMakerEndpointFromKinesis` 对输入记录执行预处理。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_458_1.png)

目标配置显示了从我们的三个应用内流 `AVG_STAR_RATING_SQL_STREAM`、`ANOMALY_SCORE_SQL_STREAM` 和 `APPROXIMATE_COUNT_SQL_STREAM` 到其相应目标的正确映射。

从该控制台，我们还可以打开实时分析仪表板，以查看消息到达时的 SQL 查询执行结果。如果我们选择“Source”选项卡，我们可以看到传入的消息，如图 11-14 所示。消息已经过 Lambda 函数预处理，并包含星级评分。

| ROWTIME | ANOMALY_SCORE |
|---|---|
| 2020-11-12 16:22:31.173 | 1.056515594361638 |
| 2020-11-12 16:22:31.173 | 0.9871839401037168 |
| 2020-11-12 16:22:31.173 | 0.9791619936388584 |
| 2020-11-12 16:22:31.173 | 1.0562475887652574 |
| 2020-11-12 16:22:31.173 | 0.9789555993988099 |
| 2020-11-12 16:22:31.173 | 0.9031220381956967 |
| 2020-11-12 16:22:31.173 | 0.9789288160707215 |

图 11-14. 消息输入流。

如果我们选择“Real-time analytics”选项卡，我们可以看到三个应用内流的结果，包括平均星级评分、不同项目数量和异常分数，如图 11-15 所示。

| ROWTIME TIMESTAMP | review_id VARCHAR(14) | star_rating INTEGER | product_category VARCHAR(24) | review_body VARCHAR(65535) |
|---|---|---|---|---|
| 2020-11-12 16:07:26.899 | R5RJEAB9MP170 | 5 | Digital_Software | excelente |
| 2020-11-12 16:07:26.939 | R12IBIG2YN17HA | 3 | Digital_Software | after reading reviews on |
| 2020-11-12 16:07:26.939 | R3RHFEP MIFLC8X | 4 | Digital_Software | I feel safe having my pho |
| 2020-11-12 16:07:26.939 | R1JEQAB4GAWW4S | 2 | Digital_Software | Despite what this page a |
| 2020-11-12 16:07:26.939 | R3LZ1UZT7GV8KN | 1 | Digital_Software | Junk, errors out each tim |
| 2020-11-12 16:07:26.939 | R19GGQGDL3WY42 | 5 | Digital_Software | not for me |

图 11-15. `ANOMALY_SCORE_SQL_STREAM` 的应用内流结果。

最后，让我们回顾一下我们的目标。如果导航到 CloudWatch Metrics，我们可以找到我们的自定义指标 `AVGStarRating`。我们可以将该指标添加到图表中，并查看传入消息的实时情感趋势。我们的 Amazon SNS 主题也收到了最新的异常分数，并通过电子邮件通知了应用程序团队。

## 使用 Apache Kafka、AWS Lambda 和 Amazon SageMaker 对产品评论进行分类

Amazon MSK 是一项完全托管的 Apache Kafka 分布式流处理集群服务。我们可以创建一个 Lambda 函数，利用 Amazon MSK 流中的数据作为预测输入来调用我们的 SageMaker 端点，并使用预测输出来丰富我们的 Kafka 流。这与我们之前使用 Kinesis 流触发 Lambda 函数、以 Kinesis 流数据作为预测输入调用 SageMaker 端点并用预测输出丰富 Kinesis 流的方式类似。图 11-16 展示了如何使用 Amazon MSK 接收和转换数据记录，具体步骤如下：

![](img/9bd647f63ec7996208e1a8053ccf3d1a_460_0.png)

1.  我们接收实时输入数据，并预测星级评分以推断客户情绪。
2.  Amazon MSK 允许我们在 Lambda 函数的帮助下转换数据记录。我们构建一个 Lambda 函数，该函数接收 Kafka 数据记录，并将评论消息发送到托管我们微调过的基于 BERT 模型的 SageMaker 端点。
3.  模型预测 `star_rating`，我们的 Lambda 函数将其添加到原始数据记录中；然后该函数将新记录返回到我们的 Kafka 流。
4.  Kafka 流随后使用适用于 Kafka 的 Amazon S3 接收器连接器将转换后的数据记录传递到 S3 存储桶。

要设置此流程，我们需要创建一个 Amazon MSK 集群、一个用于模型输入的 Kafka 输入主题（输入流）和一个用于模型预测的 Kafka 输出主题（输出流）。接下来，我们需要使用 Amazon MSK Python API 的 `create_event_source_mapping()` 创建一个 Lambda 事件源映射，将我们的 Kafka 输入流映射到调用 SageMaker 端点并将预测写入 Kafka 输出流的 Lambda 函数的输入。

以下是通过 reviews 主题在 Amazon MSK 集群和 Lambda 函数之间创建事件源映射的代码：

```
response = client.create_event_source_mapping(
    EventSourceArn='<MSK_CLUSTER_ARN>',
    FunctionName='<LAMBDA_FUNCTION_NAME>',
    Enabled=True,
    Topics=[
        'reviews',
    ]
)
```

## 降低成本并提高性能

我们可以进一步优化流数据架构以降低成本并提高性能。例如，Lambda 函数符合计算节省计划的条件，该计划为承诺一年或三年的计算使用量提供折扣。有几种方法可以降低使用 Kinesis 服务的成本。一个最佳实践是将较小的数据记录聚合到一个 PUT 请求中。我们还可以考虑使用 Kinesis Firehose 而非 Data Streams 来节省成本。我们可以通过启用增强型扇出（EFO）来提高 Kinesis Data Streams 的性能。

## 聚合消息

Kinesis Data Streams 的成本基于预配置的分片数量以及我们以 25 KB 为单位的消息 PUT 负载。降低成本的一个最佳实践是将较小的消息聚合到一个 PUT 请求中。我们可以使用 Kinesis Producer Library（KPL）来实现此技术。KPL 将多个逻辑数据记录聚合并压缩成一个 Kinesis 数据记录，然后我们可以将其高效地放入流中。

## 考虑使用 Kinesis Firehose 而非 Kinesis Data Streams

Kinesis Data Firehose 最适合需要零管理且能容忍一定数据处理延迟的用例。Firehose 提供近实时处理。它由 AWS 完全托管，并自动扩展以匹配吞吐量要求。我们还可以对数据进行批处理和压缩，以最小化目标端的存储占用。使用 Firehose，我们只需为处理过的数据付费。

Kinesis Data Streams 最适合需要对每条传入记录进行自定义处理的用例。它提供实时处理。我们必须自行管理 Kinesis Data Streams 的吞吐量容量。Kinesis Data Streams 的成本基于处理过的数据量*以及*为满足吞吐量需求而预配置的分片数量。

> 如果我们选择使用 Lambda 函数提供训练好的模型服务，我们可以将 Kinesis Data Stream 直接连接到 Lambda 函数。Lambda 函数直接从 Kinesis Data Stream 读取记录，并使用事件数据作为预测输入同步执行预测。

## 为 Kinesis Data Streams 启用增强型扇出

在没有 EFO 的情况下，所有消费者都在竞争每个分片的读取吞吐量限制。这限制了每个流的消费者数量，并且需要扇出到额外的流才能扩展到大量消费者，如图 11-17 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_462_0.png)

使用 EFO，每个分片-消费者组合都可以利用其专用的、完整的读取吞吐量限制。图 11-18 展示了具有完整读取吞吐量的专用分片-消费者管道。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_463_0.png)

图 11-18. 使用 EFO 通过单个流扩展消费者，该流具有专用的、全吞吐量的分片-消费者连接。

为了启用 EFO，我们使用 Kinesis Data Streams Python API 中的 `register_stream_consumer()` 和 `subscribe_to_share()` 函数。当使用 EFO 注册我们的消费者时，Kinesis Data Streams 将使用高度并行、非阻塞的 HTTP/2 协议将数据推送给消费者。这种推送机制带来了更具响应性、低延迟和高性能的流应用程序，可扩展到大量消费者。

## 总结

在本章中，我们展示了如何使用流数据执行流分析和机器学习。我们使用 Kinesis 流技术建立了一个端到端的流数据管道，以捕获我们的产品评论、执行描述性分析并应用预测性机器学习。我们计算了持续产品评论流的汇总统计信息，对流数据执行了异常检测，并使用我们基于 BERT 的 SageMaker 模型的预测丰富了数据。我们在 CloudWatch Metrics 仪表板中可视化了结果，发送了电子邮件通知以提醒团队，并将结果提供给其他应用程序。

在第 12 章中，我们将讨论如何在 AWS 上保护数据科学和机器学习项目。在介绍 AWS 共同责任模型并讨论常见的安全注意事项之后，我们将重点介绍 Amazon SageMaker 在访问管理、计算和网络隔离、加密、治理和可审计性方面的安全最佳实践。

# 第 12 章

## 在 AWS 上保护数据科学

在所有层面（从网络到应用程序）以及整个数据科学工作流（从数据摄取到模型部署）中，保持最小权限安全至关重要。在本章中，我们强调安全是 AWS 的首要任务，通常被称为“工作零”或“优先级零”。我们讨论常见的安全注意事项，并介绍在 AWS 上构建安全的数据科学和机器学习项目的最佳实践。我们将描述旨在阻止事件发生的预防性控制，以及快速检测潜在事件的检测性控制。我们还将识别有助于补救安全违规的响应性和纠正性控制。

在云中构建安全数据科学项目最常见的安全注意事项涉及访问管理、计算和网络隔离以及加密领域。让我们首先讨论这些更通用的安全最佳实践和安全优先原则。然后，我们将应用这些实践和原则，通过网络级安全和应用程序安全来保护我们的数据科学环境，从笔记本电脑到 S3 存储桶。我们还将讨论用于合规和监管目的的治理和可审计性最佳实践。

## AWS 与客户之间的共同责任模型

AWS 实施共同责任模型，通过该模型，他们提供全球安全的基础设施以及基础计算、存储、网络和数据库服务，以及一系列安全服务，我们可以使用这些服务来保护我们在这些服务之上构建和运行的任何内容。

安全和合规是 AWS 和客户共同的责任。AWS 确保云“本身”的安全，而客户负责云“内部”的安全，如图 12-1 所示。

## 应用 AWS 身份和访问管理

IAM 是一项帮助我们管理对 AWS 资源访问权限的服务。IAM 控制谁可以访问环境（身份验证）以及经过身份验证的用户拥有哪些权限（授权）。我们可以使用 IAM 来定义用户、用户组和角色。IAM 实现了主体、操作、资源和条件的概念。这定义了哪些主体可以在哪些条件下对哪些资源执行哪些操作。

我们通过创建 IAM 策略并将其附加到 IAM 身份或 AWS 资源来控制对特定资源的访问。根据不同的工作角色或职能，我们可能希望向用户授予不同的权限。例如，一些开发人员可能只需要启动笔记本进行临时数据探索。数据科学家很可能需要对数据存储、训练任务和实验的权限。数据工程师和机器学习工程师可能需要构建可重复的数据和模型流水线的权限。DevOps 团队需要访问模型部署和性能监控。

Amazon SageMaker 利用 IAM 进行基于角色的访问控制。我们还可以映射来自 AWS Directory Service（我们的企业用户目录）或 Web 身份提供商（称为*联合用户*）的任何现有用户/组/角色。

## IAM 用户

我们可以为访问我们 AWS 账户的人员创建单独的 IAM 用户。每个用户将拥有唯一的安全凭证。我们还可以将 IAM 用户分配到具有定义访问权限（即针对特定工作职能）的 IAM 组，IAM 用户将继承这些权限。

## IAM 策略

访问权限使用 IAM 策略定义。仅授予执行给定任务所需的特定权限，即遵循最小权限原则，这是一种标准的安全最佳实践。

## IAM 用户角色

委托访问权限的一种更可取的方式是通过 IAM 角色。与唯一与一个人关联的 IAM 用户不同，角色可以由任何需要它的人承担，并且仅在角色会话期间为我们提供临时安全凭证。IAM 服务角色控制服务可以代表我们执行哪些操作。IAM 用户角色由个人用户承担。

最佳实践是为各个工作角色创建单独的 IAM 用户角色，例如 DataScientistRole、MLEngineerRole、DataEngineeringRole、MLOpsEngineering Role 等。这允许为模型开发生命周期中的不同角色提供细粒度且不同的策略。

## IAM 服务角色

IAM 服务角色由 AWS 服务承担。最佳实践是为不同的服务创建单独的服务角色，并为每个服务的不同任务创建单独的角色。对于 Amazon SageMaker，我们可以按如下方式分离服务角色：

**SageMakerNotebookExecutionRole**
由 SageMaker 笔记本实例或 SageMaker Studio 应用程序承担的角色，定义对 SageMaker 训练或模型托管服务的访问权限

**SageMakerProcessingRole**
由 SageMaker 处理任务承担的角色，定义对用于数据输入/输出的 S3 存储桶的访问权限

**SageMakerTrainingRole**
由 SageMaker 训练或调优任务承担的角色，定义模型训练/调优期间的权限

**SageMakerModelRole**
由 SageMaker 端点上的模型托管推理容器承担的角色，定义模型推理期间的权限

图 12-2 展示了数据科学家 IAM 用户角色以及讨论的各种 SageMaker IAM 服务角色。

通过 IAM 策略定义用户和服务权限时，我们应始终分配执行手头任务所需的最小权限。

## 为 IAM 角色指定条件键

我们可以使用 IAM 条件键在策略中指定防护栏。例如，当主体调用服务 API 来创建资源时，请求信息会与主体 IAM 策略中定义的条件进行比较。如果条件语句通过，则 API 调用成功；如果条件语句失败，则请求将被拒绝。条件语句通常如下所示：

```
"Condition": {
    "{condition-operator}": {
        "{condition-key}": "{condition-value}"
    }
}
```

这是一个拒绝将任何未加密对象上传到 S3 的示例条件策略语句：

```
"Statement": [{
    "Sid": "DenyUnencryptedObjectUploads",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:PutObject",
    "Resource": "arn:aws:s3:::<bucket_name>/*",
    "Condition": {
        "StringNotEquals": {
            "s3:x-amz-server-side-encryption": "aws:kms"
        }
    }
}]
```

SageMaker 支持全局条件键，并添加了一些特定于服务的条件键。全局条件上下文键以 `aws:` 前缀开头。SageMaker 支持以下全局条件键：

- **aws:RequestTag/${TagKey}**
  将请求中传递的标签键值对与策略中指定的标签对进行比较
- **aws:ResourceTag/${TagKey}**
  将策略中指定的标签键值对与附加到资源的键值对进行比较
- **aws:SourceIp**
  将请求者的 IP 地址与策略中指定的 IP 地址进行比较
- **aws:SourceVpc**
  检查请求是否来自策略中指定的 Amazon Virtual Private Cloud (Amazon VPC)
- **aws:SourceVpce**
  将请求的 Amazon VPC 端点标识符与策略中指定的端点 ID 进行比较
- **aws:TagKeys**
  将请求中的标签键与策略中指定的键进行比较

SageMaker 添加了以 `sagemaker:` 前缀开头的特定于服务的条件键，如下所示：

- **sagemaker:AcceleratorTypes**
  在创建或更新笔记本实例以及创建端点配置时使用特定的 Amazon Elastic Inference 加速器
- **sagemaker:DirectInternetAccess**
  控制从笔记本实例的直接互联网访问
- **sagemaker:FileSystemAccessMode**
  指定与输入数据通道（Amazon EFS 或 FSx）关联的目录的访问模式
- **sagemaker:FileSystemDirectoryPath**
  指定与训练和超参数调优 (HPT) 请求中资源关联的文件系统目录路径
- **sagemaker:FileSystemId**
  指定与训练和 HPT 请求中资源关联的文件系统 ID
- **sagemaker:FileSystemType**
  指定与训练和 HPT 请求中资源关联的文件系统类型
- **sagemaker:InstanceTypes**
  指定笔记本实例、训练任务、HPT 任务、批处理转换任务和用于托管实时推理的端点配置的所有实例类型列表
- **sagemaker:InterContainerTrafficEncryption**
  控制分布式训练和 HPT 任务的容器间流量加密
- **sagemaker:MaxRuntimeInSeconds**
  通过指定训练、HPT 或编译任务可以运行的最大时间（以秒为单位）来控制成本
- **sagemaker:ModelArn**
  指定与批处理转换任务和用于托管实时推理的端点配置关联的模型的 Amazon 资源名称 (ARN)
- **sagemaker:NetworkIsolation**
  在创建训练、HPT 和推理任务时启用网络隔离
- **sagemaker:OutputKmsKey**
  指定用于加密存储在 Amazon S3 中的输出数据的 AWS KMS 密钥
- **sagemaker:RequestTag/${TagKey}**
  将请求中传递的标签键值对与策略中指定的标签对进行比较
- **sagemaker:ResourceTag/${TagKey}**
  将策略中指定的标签键值对与附加到资源的键值对进行比较
- **sagemaker:RootAccess**
  控制笔记本实例上的 root 访问权限
- **sagemaker:VolumeKmsKey**
  指定在创建笔记本实例、训练任务、HPT 任务、批处理转换任务和用于托管实时推理的端点配置时用于加密存储卷的 AWS KMS 密钥
- **sagemaker:VPCSecurityGroupIds**
  列出与 Amazon SageMaker 在 Amazon VPC 子网中创建的弹性网络接口 (ENI) 关联的所有 Amazon VPC 安全组 ID
- **sagemaker:VPCSubnets**
  列出 Amazon SageMaker 创建 ENI 以与 Amazon S3 等其他资源通信的所有 Amazon VPC 子网

## 启用多因素认证

SageMaker 还支持多因素认证 MFA。MFA 增加了额外的安全性，因为它要求用户提供来自 AWS 支持的 MFA 机制的第二个唯一身份验证。支持的 MFA 机制包括虚拟 MFA 设备、U2F 安全密钥、硬件 MFA 设备或基于短信的 MFA。

作为最佳实践，我们应该为具有管理员访问权限的用户启用 MFA。我们还应该将 MFA 作为授权的第二步——除了 IAM 策略之外——以防止破坏性操作，例如终止和删除资源。当合规性和治理策略要求模型在删除前存储一段时间时，这非常有用。

## 使用 IAM 角色和策略实现最小权限访问

IAM 策略控制对 AWS 资源的访问。我们将 IAM 策略附加到 IAM 身份或 AWS 资源上，以定义该身份或资源的权限。默认情况下，IAM 用户或角色在创建时没有任何权限。管理员必须为该 IAM 用户或角色授予权限。当用户属于某个组时，用户会继承该组的权限。

我们可以根据需要定义一组 IAM 策略池，然后根据适用情况将策略分配给我们的 IAM 身份。图 12-3 展示了 IAM 策略与 IAM 用户/组/角色之间多对多关系的示例。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_471_0.png)

策略有不同的类型，包括基于身份的策略和基于资源的策略。基于身份的策略是我们附加到 IAM 用户/组/角色的 JSON 策略文档。该策略定义了用户/组/角色的权限。

## 基于资源的 IAM 策略

基于资源的策略是我们附加到 AWS 资源（例如 S3 存储桶）的 JSON 策略文档。对于基于资源的策略，该策略控制对资源的访问，即允许谁在什么条件下访问 S3 存储桶。

请注意，基于资源的策略需要一个主体（允许谁在什么条件下对该资源执行操作）。主体可以是 AWS 账户、IAM 用户、IAM 角色、联合用户或其他 AWS 服务。

这是一个基于资源的 IAM 策略示例。以下 S3 存储桶策略要求使用多因素认证（MFA）才能访问存储桶。这是通过 `aws:MultiFactorAuthAge` 条件键实现的：

```json
{
    "Version": "2012-10-17",
    "Id": "123",
    "Statement": [
        {
            "Sid": "",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": "arn:aws:s3:::<SAMPLE_BUCKET>/*",
            "Condition": { "Null": { "aws:MultiFactorAuthAge": true }}
        }
    ]
}
```

如果 Amazon S3 收到带有 MFA 的存储桶访问请求，`aws:MultiFactorAuthAge` 会携带一个数值，表示自临时凭证创建以来的秒数。如果该键为 null，则表示凭证不是通过 MFA 设备创建的，访问请求将被拒绝。

## 基于身份的 IAM 策略

这是一个基于身份的 IAM 策略示例，可以附加到数据科学家 IAM 角色。该策略授予该角色访问特定 S3 存储桶和 SageMaker Studio 环境的权限：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:Abort*",
                "s3:DeleteObject",
                "s3:Get*",
                "s3:List*",
                "s3:PutAccelerateConfiguration",
                "s3:PutBucketCors",
                "s3:PutBucketLogging",
                "s3:PutBucketNotification",
                "s3:PutBucketTagging",
                "s3:PutObject",
                "s3:Replicate*",
                "s3:RestoreObject"
            ],
            "Resource": [
                "arn:aws:s3:::<BUCKET_NAME>/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "sagemaker:CreatePresignedDomainUrl",
                "sagemaker:DescribeDomain",
                "sagemaker:ListDomains",
                "sagemaker:DescribeUserProfile",
                "sagemaker:ListUserProfiles",
                "sagemaker:*App",
                "sagemaker:ListApps"
            ],
            "Resource": "*"
        }
    ]
}
```

## 隔离计算和网络环境

我们可以通过创建独立的账户以及在每个账户内创建独立的 VPC 来隔离我们的开发、预生产和生产环境。这为我们提供了所需的计算和网络隔离，以便以最小权限和无互联网的方式部署我们的 Amazon SageMaker、S3、CloudWatch、Redshift 和其他 AWS 资源。如果没有计算和网络隔离，我们将面临数据泄露到网络之外并落入错误之手的风险。此外，我们还面临外部攻击者查看我们计算节点上的数据或检查我们网络上的数据包的风险。

## 虚拟私有云

我们可以通过路由表指定允许进出我们 VPC 的网络通信。路由表包含规则（“路由”），这些规则定义了从我们虚拟私有云（VPC）的子网或网关发送网络流量的位置。

一个 VPC 由一个或多个子网组成。VPC 是一个区域级服务，我们可以通过创建一个或多个附加到可用区（AZ）的子网，使我们的 VPC 跨越所选区域中的一个或所有可用区。我们还可以在每个可用区中添加一个或多个子网。子网被定义为一个 IP 地址范围。对于每个子网，我们可以通过安全组进一步指定允许进出我们 Amazon EC2 实例（例如我们的 SageMaker 笔记本实例）的通信。VPC 也可以对等连接，以在账户内和账户之间形成安全连接。许多流行的 SaaS 产品在主机和客户账户之间使用 VPC 对等连接。

图 12-4 展示了 VPC 与相关组件（如网关、路由表、子网、安全组和实例）之间的关系。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_474_0.png)

图 12-4. VPC 与相关组件之间的关系。

## VPC 端点和 PrivateLink

VPC 端点允许我们连接到由 AWS PrivateLink 生态系统支持的服务，包括大多数 AWS 服务以及第三方 AWS 合作伙伴和市场产品。服务的所有者是“服务提供者”。服务的消费者是“服务消费者”。

VPC 端点是一个放置在特定子网中的 ENI，可通过私有 IP 地址访问。我们可以通过 VPC 安全组控制该 ENI 的网络通信。为了控制对 VPC 端点后面资源的访问，我们指定 VPC 端点策略。

我们可以创建 VPC 端点，以在我们的 VPC 和 AWS 资源（如 Amazon S3、SageMaker、Redshift、Athena 和 CloudWatch）之间建立私有连接。如果没有 VPC 端点，我们将通过公共互联网安全地访问这些服务，而不是通过私有隧道，如图 12-5 所示。这就是为什么我们应该使用 VPC 端点来访问我们使用的服务，如图 12-6 所示。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_475_0.png)

图 12-5. 没有 VPC 端点时，我们的私有 VPC 通过公共互联网以安全但公共的隧道访问 AWS 服务。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_475_1.png)

图 12-6. 使用 VPC 端点时，我们的私有 VPC 通过安全且私有的隧道与 AWS 服务通信。

幸运的是，大多数服务（包括 Amazon S3、SageMaker、Redshift、Athena 和 CloudWatch）都支持 VPC 端点。但是，在与不提供 VPC 端点的第三方 AWS 合作伙伴或市场服务集成时，我们应该谨慎。连接将是安全的，但除非使用 VPC 端点，否则它们将不是私有的。

## 使用 VPC 端点策略限制 Athena API

我们可以创建 VPC 端点策略，仅允许对特定资源进行某些 API 调用。例如，让我们使用基于资源的策略将 Athena VPC 端点锁定到仅特定的工作组和一组 Athena API，如下所示：

```json
{
    "Statement": [{
        "Principal": "*",
        "Effect": "Allow",
        "Action": [
            "athena:StartQueryExecution",
            "athena:RunQuery",
            "athena:GetQueryExecution",
            "athena:GetQueryResults",
            "athena:CancelQueryExecution",
            "athena:ListWorkGroups",
            "athena:GetWorkGroup",
            "athena:TagResource"
        ],
        "Resource": [
            "arn:aws:athena:<REGION>:<ACCOUNT_ID>:workgroup/<WORKGROUP>"
        ]
    }]
}
```

## 保护 Amazon S3 数据访问

在当今世界，确保数据安全是首要任务。默认情况下，所有 Amazon S3 资源都是私有的，因此只有资源所有者（创建它的 AWS 账户）才能访问该资源。资源所有者可以选择通过编写访问策略向其他人授予访问权限。

Amazon S3 与 AWS IAM 集成，用于安全和访问管理。我们已经了解到，我们可以提供基于身份的 IAM 策略，指定附加该策略的 IAM 用户/组/角色被允许或拒绝在哪些 AWS 资源（即 S3 存储桶）上执行哪些操作。我们还可以提供基于资源的 IAM 策略，例如 S3 存储桶策略，这些策略定义了特定主体对存储桶的权限。如果不保护数据访问，我们将面临敏感数据暴露给错误受众的风险。

通常，如果我们需要为S3之外的资源定义权限，或者有多个S3存储桶且每个存储桶的权限要求不同时，我们会使用基于IAM身份的策略。我们可能希望将访问控制策略保留在IAM环境中。

如果我们需要一种简单的方法来授予对S3环境的跨账户访问权限，而无需使用IAM角色，或者我们的IAM策略达到了大小限制，我们会使用S3存储桶策略。我们可能希望将访问控制策略保留在S3环境中。

请注意，我们可以同时应用定义存储桶权限的基于IAM身份的策略以及同一存储桶的S3存储桶策略。最终的授权将是所有已定义权限并集中的最小权限。

当我们为数据科学和机器学习项目创建S3存储桶时，应考虑创建独立的存储桶以匹配我们的数据分类和数据访问控制需求。在必须遵守标准和控制措施的严格监管行业（如支付卡行业），我们应将S3存储桶与同样遵守相同标准和控制措施的独立账户对齐。在这种情况下，我们的敏感和原始数据集只能从合规账户访问，而非敏感、经过转换和脱敏的数据集则可以从数据科学账户访问。

作为最佳实践，我们还应考虑为不同的团队、特征存储、模型制品和自动化管道创建独立的存储桶。此外，我们应启用S3存储桶版本控制，以保留对象的多个版本或从意外的用户操作中恢复。通过启用版本控制的S3存储桶，我们还可以启用S3对象锁定，这将强制执行“一次写入多次读取”，以确保对象在写入后不会更改——也不会被删除。这是满足金融和医疗保健行业合规性法规所必需的。

在其他场景中，我们需要能够根据请求删除特定的用户数据。例如，我们可能需要遵守“被遗忘权”规则，这是许多数据保护法规（如《通用数据保护条例》）的重要支柱。

根据我们使用的数据存储方式，有多种实现方法。例如，使用Amazon Redshift Spectrum处理存储在S3中的数据时，我们可以将需要删除数据的外部表复制到临时的Amazon Redshift表中。然后，我们删除受影响的记录，并将临时表写回S3，覆盖键名。最后一步，我们删除临时的Amazon Redshift表。如果我们需要扩展和自动化数据删除过程，可以利用Apache Spark从数据源将数据加载到临时表中，删除需要被遗忘的数据，然后将数据重写回原始数据存储。

在模型已使用需要被遗忘的数据进行训练和部署的情况下，我们需要从数据向前追溯数据血缘，以找到所有使用该数据训练的模型。删除数据后——根据数据保护法规的细节，我们可能需要重新训练和重新部署模型，以真正“遗忘”用户并删除其数据。

## 使用S3存储桶策略要求VPC端点

在我们讨论IAM角色和VPC端点的基础上，我们可以通过使用S3存储桶策略要求VPC端点来锁定对特定S3存储桶的访问，如下所示：

```json
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Effect": "Deny",
            "Principal": "*",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::<s3-bucket-name>/*",
                "arn:aws:s3:::<s3-bucket-name>"
            ],
            "Condition": {
                "StringNotEquals": {
                    "aws:sourceVpce": "<S3_VPC_ENDPOINT_ID>"
                }
            }
        }
    ]
}
```

## 使用VPC端点策略限制S3存储桶的S3 API

我们还可以将策略附加到S3的VPC端点，并仅允许对特定S3存储桶使用S3 API的子集，如下所示：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::<S3_BUCKET_NAME>",
                "arn:aws:s3:::<S3_BUCKET_NAME>/*"
            ]
        }
    ]
}
```

## 使用S3存储桶策略将S3存储桶访问限制到特定VPC

我们不必完全锁定S3存储桶，而是可以将访问限制到指定的VPC，如下所示：

```json
{
    "Version": "2008-10-17",
    "Statement": [{
        "Effect": "Deny",
        "Principal": "*",
        "Action": [
            "s3:ListBucket"
        ],
        "Resource": [
            "arn:aws:s3:::<BUCKET_NAME>"
        ],
        "Condition": {
            "StringNotEquals": {
                "aws:sourceVpc": <vpc_id>
            }
        }
    }]
}
```

将此S3存储桶策略附加到S3存储桶后，所有来自指定源VPC外部的访问请求都将被拒绝。

我们可以验证访问被拒绝，如下所示：

```bash
!aws s3 ls s3://<BUCKET_NAME>
```

我们将收到类似以下的错误消息：

```text
An error occurred (AccessDenied) when calling the ListObjectsV2 operation
```

## 使用S3存储桶策略限制S3 API

我们可以通过指定以下S3存储桶策略来限制特定存储桶的S3 API操作，该策略拒绝给定存储桶的ListBucket API：

```json
{
    'Version': '2012-10-17',
    'Statement': [{
        'Sid': '',
        'Effect': 'Deny',
        'Principal': '*',
        'Action': [
            's3:ListBucket'
        ],
        'Resource': [
            'arn:aws:s3:::<BUCKET_NAME>'
        ]
    }]
}
```

我们可以验证访问被拒绝，如下所示：

```bash
!aws s3 ls s3://<BUCKET_NAME>
```

我们将收到类似以下的错误消息：

```text
An error occurred (AccessDenied) when calling the ListObjectsV2 operation
```

## 使用IAM角色策略限制S3数据访问

以下示例展示了如何使用基于身份的IAM策略来限制对S3存储桶的访问：

```json
{
    'Version': '2012-10-17',
    'Statement': [{
        'Sid': '',
        'Effect': 'Deny',
        'Action': [
            's3:ListBucket'
        ],
        'Resource': [
            'arn:aws:s3:::<BUCKET_NAME>'
        ]
    }]
}
```

我们可以验证访问被拒绝，如下所示：

```bash
!aws s3 ls s3://<BUCKET_NAME>
```

我们将收到类似以下的错误消息：

```text
An error occurred (AccessDenied) when calling the ListObjectsV2 operation
```

## 使用IAM角色策略将S3存储桶访问限制到特定VPC

我们可以将S3存储桶的访问限制到指定的VPC，如下所示：

```json
{
    'Version': '2012-10-17',
    'Statement': [{
        'Sid': '',
        'Effect': 'Deny',
        'Action': [
            's3:ListBucket'
        ],
        'Resource': [
            'arn:aws:s3:::<BUCKET_NAME>'
        ],
        'Condition': {
            'StringNotEquals': {
                'aws:sourceVpc': <VPC_ID>
            }
        }
    }]
}
```

将此IAM策略附加到角色后，所有使用此角色发起的ListBucket请求必须来自VPC内部，否则将被拒绝。

我们可以验证访问被拒绝，如下所示：

```bash
!aws s3 ls s3://<BUCKET_NAME>
```

我们将收到类似以下的错误消息：

```text
An error occurred (AccessDenied) when calling the ListObjectsV2 operation
```

## 使用S3访问点限制S3数据访问

Amazon S3访问点简化了大型共享存储桶（如数据湖）的访问控制。传统上，我们通过唯一的存储桶主机名访问S3存储桶，并使用IAM策略和单个存储桶策略的组合来定义访问控制。可以想象，对于共享数据集以及越来越多需要访问的用户、团队和应用程序，这很快就会成为一个我们难以维护的复杂环境。

Amazon S3访问点通过提供进入存储桶的自定义路径来简化数据访问管理，每个路径都有唯一的主机名和IAM访问策略，该策略强制执行通过访问点发出的任何请求的特定权限和网络控制。这对于管理共享数据集的访问特别有用。

我们还可以要求所有访问点都限制在VPC内，通过基本上将我们的数据防火墙到私有网络内，提供额外的安全级别。

假设我们有一个名为data-science-on-aws的示例S3存储桶，其中包含名为feature-store和data-warehouse的前缀（子文件夹）。我们的数据科学团队需要对特征存储数据进行读/写访问，而我们的商业智能团队需要对该存储桶中存储的数据仓库数据进行读取访问。

图12-7展示了在不使用S3访问点的情况下该场景的样子。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_482_0.png)

图 12-7. 在不使用 S3 访问点的情况下，通过唯一的存储桶主机名访问 Amazon S3 中的对象。

一个单一的 S3 存储桶策略可能看起来像这样：

```json
"Sid":"PrefixBasedAccessDataScience",
"Effect":"Allow",
"Principal":{"AWS":"arn:aws:iam::123456789012:group/ds"},
"Action":["s3:GetObject","s3:PutObject"],
"Resource":"arn:aws:s3:::data-science-on-aws/feature-store/*"
...
"Sid":"TagBasedAccessBusinessIntelligence",
"Effect":"Allow",
"Principal":{"AWS":"arn:aws:iam::123456789012:group/bi"},
"Action":["s3:GetObject"],
"Resource":"arn:aws:s3:::data-science-on-aws/data-warehouse/*"
...
```

现在，让我们看看如何通过使用 S3 访问点来简化这一点。以下示例命令展示了如何通过 AWS CLI 命令在我们名为 `data-science-on-aws` 的示例存储桶上创建名为 `ap1-ds` 和 `ap2-bi` 的访问点：

```bash
aws s3control create-access-point \
    --name ap1-ds \
    --account-id 123456789012 \
    --bucket data-science-on-aws

aws s3control create-access-point \
    --name ap2-bi \
    --account-id 123456789012 \
    --bucket data-science-on-aws
```

然后，在访问点策略中，我们授予账户 `123456789012` 中数据科学团队（“ds”）的 IAM 组通过访问点 `ap1-ds` 获取和放置具有前缀 `feature-store/` 的对象的权限，并授予商业智能团队（“bi”）的 IAM 组通过访问点 `ap2-bi` 获取具有前缀 `data-warehouse/` 的对象的权限：

```json
{
    "Version":"2012-10-17",
    "Statement": [
    {
        "Effect": "Allow",
        "Principal": {
            "AWS": "arn:aws:iam::123456789012:group/ds"
        },
        "Action": ["s3:GetObject", "s3:PutObject"],
        "Resource":
"arn:aws:s3:us-east-1:123456789012:accesspoint/ap1-ds/object/feature-store/*"
    }]
}
```

```json
{
    "Version":"2012-10-17",
    "Statement": [
    {
        "Effect": "Allow",
        "Principal": {
            "AWS": "arn:aws:iam::123456789012:group/bi"
        },
        "Action": ["s3:GetObject"],
        "Resource":
"arn:aws:s3:us-east-1:123456789012:accesspoint/ap2-bi/object/data-warehouse/*"
    }]
}
```

图 12-8 展示了我们如何使用 S3 访问点来管理对 S3 对象的访问。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_484_0.png)

然后，通过 S3 访问点对该存储桶中对象的 AWS CLI 请求将如下所示（如果我们位于 `us-east-1` 区域并拥有访问权限）：

```bash
aws s3api get-object \
    --key sample_us.tsv \
    --bucket arn:aws:s3:us-east-1:123456789012:accesspoint/ap1-ds feature-store/raw/sample_us.tsv
```

我们也可以使用 AWS 管理控制台、AWS SDK 或 S3 REST API 通过访问点访问 Amazon S3 存储桶中的对象。要使应用程序或用户能够通过访问点访问对象，访问点和底层存储桶都必须允许该请求。

## 静态加密

如果没有加密，任何获得访问权限的人都可以读取数据。所有数据都应加密，作为额外的保护层，以防数据最终泄露到攻击者（无论是组织内部还是外部）的恶意手中。

SageMaker 与 AWS 密钥管理服务（AWS KMS）原生集成，使用对称或非对称客户主密钥（CMK）对我们的静态数据进行加密。CMK 是 AWS KMS 的主要资源，是主密钥的逻辑表示，包括元数据，如 ID、描述、创建日期和密钥状态。

CMK 有三种类型：客户管理的、AWS 管理的和 AWS 拥有的。它们的区别在于谁管理密钥、谁可以访问密钥元数据、密钥自动轮换的频率以及密钥在账户间的范围。摘要如表 12-1 所示。

表 12-1. 不同类型的 CMK

| CMK 类型 | 可以查看 CMK 元数据 | 可以管理 CMK | 仅用于我们的 AWS 账户 | 自动轮换 |
| :--- | :--- | :--- | :--- | :--- |
| 客户管理的 CMK | 是 | 是 | 是 | 可选，每 365 天（1 年） |
| AWS 管理的 CMK | 是 | 否 | 是 | 必需，每 1095 天（3 年） |
| AWS 拥有的 CMK | 否 | 否 | 否 | 各不相同 |

我们应该为所有存储卷启用默认加密，包括 Amazon S3、Amazon EC2 实例磁盘、网络附加的 Amazon Elastic Block Store（Amazon EBS）和分布式 Amazon EFS。此外，建议我们使用拒绝策略来防止将未加密的数据上传到这些存储卷。我们应该加密所有数据工件，包括笔记本、转换后的特征、训练好的模型、批量预测和端点预测。同时，我们不应忘记加密存储在 Amazon ECR 中的 Docker 镜像——以及数据处理和模型训练期间使用的临时“暂存”本地存储和 Amazon EBS 卷。

## 创建 AWS KMS 密钥

我们首先使用 AWS KMS 创建一个密钥，以加密 SageMaker 示例中使用的存储卷：

```python
kms = boto3.Session().client(service_name='kms', region_name=region)

key_response = kms.create_key()

key_id = key_response['KeyMetadata']['KeyId']
```

## 在训练期间加密 Amazon EBS 卷

以下示例展示了如何在 SageMaker 训练任务中使用 AWS KMS 密钥来加密 SageMaker 实例的 Amazon EBS 卷：

```python
estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       role=role,
                       instance_count=1,
                       instance_type='ml.p4d.24xlarge',
                       framework_version='<TENSORFLOW_VERSION>',
                       volume_kms_key=key_id)

estimator.fit(inputs)
```

## 在训练后加密上传到 S3 的模型

以下示例展示了如何在 SageMaker 训练任务中使用 AWS KMS 密钥来加密生成的输出资产（包括我们存储在 S3 中的训练好的模型）：

```python
estimator = TensorFlow(
    entry_point='tf_bert_reviews.py',
    source_dir='src',
    role=role,
    instance_count=1,
    instance_type='ml.p4d.24xlarge',
    framework_version='<TENSORFLOW_VERSION>',
    output_kms_key=key_id<KMS_KEY_ID>)

estimator.fit(inputs)
```

## 使用 AWS KMS 存储加密密钥

AWS KMS 是一项托管服务，使我们能够轻松创建和控制用于加密操作的密钥。有两种方法可以将 AWS KMS 与 Amazon S3 结合使用来实现静态数据加密。我们可以使用服务器端加密，用主密钥保护我们的数据，或者我们可以将 AWS KMS CMK 与 Amazon S3 加密客户端结合使用，在客户端保护我们的数据。

如果我们选择服务器端加密，可以在以下选项中进行选择：

- **SSE-S3**：要求 Amazon S3 管理数据和主加密密钥
- **SSE-C**：要求我们管理加密密钥
- **SSE-KMS**：要求 AWS 管理数据密钥，但要求我们管理 AWS KMS 中的 CMK

## 强制对上传的 S3 对象进行加密

要要求对特定 Amazon S3 存储桶中的所有对象进行服务器端加密（强制静态数据加密），我们可以使用存储桶策略。例如，以下存储桶策略在请求不包含要求使用 SSE-KMS 进行服务器端加密的 `x-amz-server-side-encryption` 头时，会拒绝所有人上传对象（`s3:PutObject`）的权限：

```json
{
    "Version": "2012-10-17",
    "Id": "DenyIncorrectEncryptionalgorithmAES256",
    "Statement": [
        {
            "Sid": "DenyUnencryptedObjectUploads",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::<bucket_name>/*",
            "Condition": {
                "StringNotEquals": {
                    "S3:x-amz-server-side-encryption": "aws:kms"
                }
            }
        }
    ]
}
```

在这种情况下，S3 会在存储每个对象之前对其进行加密，并在检索每个对象之后对其进行解密。此加密和解密过程在后台无缝完成。当我们上传对象时，可以使用 `x-amz-server-side-encryption-aws-kms-key-id` 头指定 AWS KMS CMK。如果请求中不存在该头，Amazon S3 将假定使用 AWS 管理的 CMK。

## 强制 SageMaker 任务进行静态加密

以下 IAM 策略将不允许在没有 Amazon EBS 卷加密的情况下创建 SageMaker 任务：

```json
{
    "Sid": "SageMakerJobVolumeEncryption",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateTrainingJob"
    ],
    "Resource": "*",
    "Condition": {
        "Null": {
            "sagemaker:VolumeKmsKey": "true"
        }
    }
}
```

## 强制 SageMaker 笔记本进行静态加密

以下 IAM 策略将不允许在没有 Amazon EBS 卷加密的情况下创建 SageMaker 笔记本实例：

```json
{
    "Sid": "SageMakerNotebookVolumeEncryption",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateNotebookInstance",
        "sagemaker:UpdateNotebookInstance"
    ],
    "Resource": "*",
    "Condition": {
        "Null": {
            "sagemaker:VolumeKmsKey": "true"
        }
    }
}
```

## 强制 SageMaker Studio 静态加密

以下 IAM 策略将不允许在未启用 Amazon EFS 卷加密的情况下创建 SageMaker Studio 域：

```
{
  "Sid": "SageMakerStudioVolumeEncryption",
  "Effect": "Deny",
  "Action": [
    "sagemaker:CreateDomain"
  ],
  "Resource": "*",
  "Condition": {
    "Null": {
      "sagemaker:HomeEfsFileSystemKmsKey": "true"
    }
  }
}
```

## 传输中加密

默认情况下，所有公共 AWS API 调用都通过安全的传输层安全（TLS）加密隧道进行。这意味着，例如在 SageMaker 和 S3 之间，所有网络流量默认都是加密传输的。如果没有这种加密，攻击者可以在数据以明文形式在网络中传输时对其进行检查。请记住，攻击可能来自组织内部和外部。

对于传输中的数据，SageMaker 支持分布式训练和 HPT 作业的容器间加密。训练实例之间传递的信息通常包括模型权重和其他元数据，而非训练数据本身，但启用此设置有助于满足监管要求并增加数据保护。

## 使用 KMS 进行传输中后量子 TLS 加密

AWS KMS 支持用于交换 TLS 加密密钥的抗量子或“后量子”选项。虽然经典的 TLS 密码套件实现足以防止当今对密钥交换机制的暴力攻击，但在不久的将来，当大规模量子计算机变得可用时，它将不够强大。

AWS KMS 为后量子 TLS 加密提供多种密钥交换算法选项，包括 Kyber、比特翻转密钥封装和超奇异同源密钥封装。图 12-9 显示了经典 TLS 1.2 和后量子 TLS 1.2 之间的区别。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_489_0.png)

这些后量子密钥交换机制会影响性能，因为它们需要额外的计算开销。因此，在部署到生产环境之前，我们应该始终彻底测试这些算法的性能。

## 加密训练集群容器之间的流量

对于分布式模型训练作业，我们可以选择加密分布式训练集群容器之间的内部网络流量。虽然容器间加密会增加训练时间，但我们应该启用此设置以防止敏感数据泄露。

以下是使用 `encrypt_inter_container_traffic=True` 标志加密容器间通信的示例：

```
from sagemaker.tensorflow import TensorFlow

estimator = TensorFlow(entry_point='tf_bert_reviews.py',
                       source_dir='src',
                       role=role,
                       instance_count=2,
                       instance_type='ml.p4d.24xlarge',
                       framework_version='<TENSORFLOW_VERSION>',
                       encrypt_inter_container_traffic=True)
```

## 强制 SageMaker 作业启用容器间加密

以下策略将不允许 SageMaker 训练作业运行，除非启用了容器间流量加密：

```
{
    "Sid": "SageMakerInterContainerTrafficEncryption",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateTrainingJob"
    ],
    "Resource": "*",
    "Condition": {
        "Bool": {
            "sagemaker:InterContainerTrafficEncryption": "false"
        }
    }
}
```

## 保护 SageMaker Notebook 实例

通过在我们的 VPC 内运行 SageMaker notebook 实例，我们创建了所需的网络和计算隔离，以防止敏感 notebook 从组织外部被访问。请记住，notebook 与典型的软件源文件不同，它们通常包含描述我们数据集的输出，例如可视化和汇总统计信息。这些与数据本身一样敏感。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_490_0.png)

如果我们希望为数据科学团队实施集中、受管且自助的 SageMaker notebook 实例访问，我们可以使用 AWS Service Catalog 将 SageMaker notebook 实例定义为产品，并预配置所有必需的安全策略。

创建 SageMaker notebook 实例时，我们可以通过指定子网 ID 和安全组将其连接到我们的私有 VPC，如下所示：

```
sm.create_notebook_instance(
    NotebookInstanceName='dsoaws',
    InstanceType='ml.t3.medium',
    SubnetId='<SUBNET_ID>',
    SecurityGroupIds=[
        '<SECURITY_GROUP_IDS>',
    ],
    RoleArn='arn:aws:iam::<ACCOUNT_ID>:role/service-role/<ROLE_NAME>',
    KmsKeyId='<KEY_ID>',
    DirectInternetAccess='Disabled',
    VolumeSizeInGB=10,
    RootAccess='Disabled'
)
```

## 禁止在 SageMaker Notebook 内部使用 Root 访问

请注意，该示例还指定了用于加密附加卷的 SageMaker 执行 IAM 角色和 KMS 密钥，禁用了 notebook 的直接互联网访问，并禁用了用户的 root 访问。如果我们想限制用户创建启用了 root 访问的 notebook 实例，我们可以将以下 IAM 策略附加到 SageMaker 执行角色：

```
{
    "Sid": "DenyRootAccess",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateNotebookInstance",
        "sagemaker:UpdateNotebookInstance"
    ],
    "Resource": "*",
    "Condition": {
        "StringEquals": {
            "sagemaker:RootAccess": [
                "Enabled"
            ]
        }
    }
}
```

## 禁用 SageMaker Notebook 的互联网访问

另一个最佳实践是禁用对我们有权访问数据的 VPC 的互联网访问。我们可以通过一个单独的、共享的服务 VPC 提供任何外部项目依赖项。例如，该 VPC 可以托管一个包含我们批准的 Python 包的 PyPI 镜像。

以下示例 IAM 策略将不允许创建启用了直接互联网访问的 SageMaker notebook 实例：

```
{
    "Sid": "PreventDirectInternet",
    "Effect": "Deny",
    "Action": "sagemaker:CreateNotebookInstance",
    "Resource": "*",
    "Condition": {
        "StringEquals": {
            "sagemaker:DirectInternetAccess": [
                "Enabled"
            ]
        }
    }
}
```

## 保护 SageMaker Studio

通过将 SageMaker Studio 锁定到我们的 VPC，我们阻止了外部攻击者访问包含敏感数据的 notebook，例如描述我们数据集的可视化和汇总统计信息。SageMaker Studio 还支持 IAM 和单点登录（SSO）认证和授权机制。使用 IAM 和 SSO，我们可以根据最小权限安全原则，将 Studio 访问限制为有限数量的个人或组。如果没有 IAM 和 SSO 认证和授权，恶意攻击者可能会访问我们的 notebook 和其他 Studio 资源。

## 要求 SageMaker Studio 使用 VPC

我们可以通过将参数 `AppNetworkAccessType` 设置为 `VpcOnly` 来要求从我们的 VPC 访问 SageMaker Studio。此部署设置将创建一个 ENI，我们的 VPC 中的资源可以通过该 ENI 使用 VPC 端点与 SageMaker Studio 服务进行通信。我们可以通过将安全组应用于 VPC 端点创建的 ENI 来进一步控制通信。

以下示例 IAM 策略将不允许在私有 VPC 之外创建 SageMaker Studio 域：

```
{
    "Sid": "PreventDirectInternetforStudio",
    "Effect": "Allow",
    "Action": "sagemaker:CreateDomain",
    "Resource": "*",
    "Condition": {
        "StringEquals": {
            "sagemaker:AppNetworkAccessType": [
                "VpcOnly"
            ]
        }
    }
}
```

使用 `VpcOnly` 模式，所有 SageMaker Studio 流量都通过指定的 VPC 和子网路由。默认设置是 `PublicInternetOnly`，它将所有非 Amazon EFS 流量通过启用了互联网访问的 AWS 托管服务 VPC 发送。

我们在创建域时定义 SageMaker Studio 的 IAM 角色。可以通过设置 `AppNetworkAccessType=VpcOnly` 来指定用于网络通信的私有 VPC，并提供相应的子网 ID 和 VPC ID。我们还可以传递一个 KMS 密钥来加密 SageMaker Studio 创建的 Amazon EFS 卷。

以下是如何通过编程方式创建 SageMaker Studio 域、用户配置文件以及应用上述设置的 SageMaker Studio 应用的示例：

```python
sagemaker.create_domain(DomainName='default',
                        AuthMode='IAM',
                        DefaultUserSettings={
                            'ExecutionRole': <ROLE_ARN>,
                            'SecurityGroups': <SECURITY_GROUP_IDS>,
                        },
                        SubnetIds='<SUBNET_IDS>',
                        VpcId='<VPC_ID>',
                        AppNetworkAccessType='VpcOnly',
                        KmsKeyId='<EFS_KMS_KEY_ID>')

sagemaker.create_user_profile(DomainId=domain_id,
                              UserProfileName='default')

sagemaker.create_app(DomainId=domain_id,
                     UserProfileName='default',
                     AppType='JupyterServer',
                     AppName='default')
```

## SageMaker Studio 身份验证

SageMaker Studio 支持两种用户身份验证模式：SSO 和 IAM。在 SSO 模式下，我们将联合身份池映射到用户。在 IAM 模式下，SageMaker Studio 与 AWS IAM 完全集成，并遵循我们的 IAM 用户、角色和策略配置。我们通过运行在 SageMaker 服务账户和平台 VPC 中的 SageMaker Studio 进行身份验证，该 VPC 通过私有隧道连接到我们的私有账户和 VPC，如图 12-10 所示。

![图 12-10. SageMaker Studio 跨用户 VPC 和 SageMaker 平台 VPC 的高级网络架构。](img/9bd647f63ec7996208e1a8053ccf3d1a_494_0.png)

## 保护 SageMaker 作业和模型

我们还可以使用服务级 IAM 角色为 SageMaker 作业定义权限，以限制 IAM 用户/组/角色的权限，类似于我们讨论过的用于限制对 S3 存储桶数据访问的防护措施。我们可以将 SageMaker 作业限制为仅能访问特定资源，例如 S3 存储桶或其他数据源。此外，我们可以要求 SageMaker 作业在私有 VPC 中运行，以提供所需的计算和网络隔离，防止外部攻击者访问存储在计算节点上或在网络中传输的数据。

### 要求 SageMaker 作业使用 VPC

在 SageMaker 的上下文中，我们可以指定 IAM 策略，要求 SageMaker 在没有 VPC 的情况下创建资源。以下是此类 IAM 策略的示例：

```json
{
    "Sid": "SageMakerJobsVPC",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateTrainingJob"
    ],
    "Resource": "*",
    "Condition": {
        "Null": {
            "sagemaker:VpcSubnets": "true",
            "sagemaker:VpcSecurityGroupIds": "true"
        }
    }
}
```

以下是如何通过向 SageMaker 训练作业提供子网和 security_group_ids，将其连接到我们的私有 VPC 的示例：

```python
from sagemaker.tensorflow import TensorFlow

estimator = TensorFlow(
    entry_point='tf_bert_reviews.py',
    source_dir='src',
    role=role,
    instance_count=1,
    instance_type='ml.p4d.24xlarge',
    py_version='<PYTHON_VERSION>',
    framework_version='<TENSORFLOW_VERSION>',
    hyperparameters={...},
    subnets=[
        "<SUBNET_ID>"
    ],
    security_group_ids=[
        "<SECURITY_GROUP_ID>"
    ]
)
```

通过此配置，SageMaker 将创建 ENI 以将训练容器连接到我们指定的 VPC。

我们可以通过如下 IAM 策略强制执行特定的 VPC 配置：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "SageMakerJobsVPC",
            "Effect": "Deny",
            "Action": [
                "sagemaker:CreateTrainingJob"
            ],
            "Resource": "*",
            "Condition": {
                "StringNotEquals": {
                    "sagemaker:VpcSecurityGroupIds":
                        "<SECURITY_GROUP_IDS>",
                    "sagemaker:VpcSubnets": [
                        "<SUBNET_ID>",
                        "<SUBNET_ID>"
                    ]
                }
            }
        }
    ]
}
```

在 VPC 内运行训练作业之前，我们需要确保 VPC 通过在 VPC 内设置的 S3 VPC 端点（或 NAT 设备）可以访问 S3。这包括配置子网路由表、安全组和网络访问控制列表（ACL）。如果我们不这样做，将会看到如下错误：

> UnexpectedStatusException: Error for Training job: Failed. Reason: ClientError: Data download failed:Please ensure that the subnet's route table has a route to an S3 VPC endpoint or a NAT device, both the security groups and the subnet's network ACL allow outbound traffic to S3.

通过示例 IAM 策略，我们明确拒绝了模型创建以及 SageMaker Autopilot 作业、训练作业、处理作业或超参数调优作业的创建，除非使用指定的 VPC 子网 ID 和安全组进行部署。

让我们运行一个未指定匹配 VPC 参数的训练作业：

```python
from sagemaker.tensorflow import TensorFlow

estimator = TensorFlow(
    entry_point='tf_bert_reviews.py',
    source_dir='src',
    role=role,
    instance_count=1,
    instance_type='ml.p4d.24xlarge',
    py_version='<PYTHON_VERSION>',
    framework_version='<TENSORFLOW_VERSION>',
    hyperparameters={...},
)

estimator.fit(inputs={...})
```

我们将看到如下客户端错误：

> ClientError: An error occurred (AccessDeniedException) when calling the CreateTrainingJob operation: User: arn:aws:sts::<ACCOUNT_ID>:assumed-role/<ROLE>/SageMaker is not authorized to perform: sagemaker:CreateTrainingJob on resource: arn:aws:sagemaker:<REGION>:<ACCOUNT_ID>:training-job/<JOB> with an explicit deny

图 12-11 显示了 SageMaker 训练作业在 UTC 时间 17:56 启动并停止的情况。

![图 12-11. SageMaker 训练作业因不符合策略而停止。](img/9bd647f63ec7996208e1a8053ccf3d1a_497_0.png)

### 要求 SageMaker 作业进行网络隔离

如果我们需要完全隔离模型训练作业，可以为执行模型训练的容器启用网络隔离。在这种情况下，容器被限制进行所有出站网络通信（包括对 Amazon S3 的 API 调用），只能与本地 Amazon EBS 卷通信。训练作业所需的所有输入和输出数据都必须存储在容器的本地 Amazon EBS 卷上，并且这些卷应被加密。

此外，当启用网络隔离时，不会向容器运行时环境提供 AWS 凭证。如果我们运行分布式训练作业，网络通信仅限于训练集群的容器之间，这些通信也可以被加密。

以网络隔离模式运行 SageMaker 作业是防范数据泄露风险的有力保护措施。然而，要将流量限制到特定的 AWS 资源（例如从我们的 VPC 内访问 S3），并不需要网络隔离。为此，我们使用 VPC 子网和安全组配置。

以下示例策略将在禁用网络隔离时拒绝创建 SageMaker 作业：

```json
{
    "Sid": "SageMakerNetworkIsolation",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateTrainingJob"
    ],
    "Resource": "*",
    "Condition": {
        "Bool": {
            "sagemaker:NetworkIsolation": "false"
        }
    }
}
```

如果我们尝试访问容器外的任何资源，将会看到以下 NoCredentialsError：

```
botocore.exceptions.NoCredentialsError: Unable to locate credentials
```

虽然由于网络隔离，训练容器无法直接访问 S3，但 SageMaker 运行时仍然可以在 S3 和运行训练作业容器的底层 SageMaker 实例之间复制数据。在将 S3 数据复制到训练实例后，容器仍然可以通过 SageMaker 挂载的 `/opt/ml/input/` 目录访问训练数据。同样，训练好的模型将被放置在 `/opt/ml/output/` 中，SageMaker 会将其复制到 S3，如图 12-12 所示。

![图 12-12.](img/9bd647f63ec7996208e1a8053ccf3d1a_498_0.png)

我们可以通过额外的 IAM 或 S3 存储桶策略进一步限制 SageMaker 运行时对 S3 的访问。此外，网络隔离模式可以与 VPC 结合使用，在这种情况下，数据的下载/上传通过 VPC 子网路由。不过，模型训练容器将继续保持隔离状态，无法访问我们 VPC 或互联网中的资源。

## 保护 AWS Lake Formation

AWS Lake Formation 为给定主体提供对数据行和列的细粒度访问控制。通过 Lake Formation，我们可以在表、行和列上指定权限，而不是在 S3 存储桶、前缀和对象上。通过 Lake Formation 的“数据权限”界面，我们可以在单一视图中分析授予用户的所有策略。

Lake Formation 实时监控和记录所有数据访问事件。我们可以订阅以在访问敏感数据时接收警报。除了查看实时仪表板和警报外，我们还可以导出数据访问日志以进行离线审计和报告。

## 使用 AWS Secrets Manager 保护数据库凭证

我们绝不应在脚本、应用程序或笔记本中使用硬编码的明文凭证。暴露用户名、密码和 API 密钥会制造安全漏洞，从而导致恶意攻击和数据泄露。相反，我们应该从 AWS Secrets Manager 存储和检索凭证。

Secrets Manager 使用 AWS KMS 加密密钥，并利用 AWS IAM 策略来控制对存储凭证的访问。除了手动轮换凭证外，我们还可以使用 Secrets Manager 按计划轮换凭证。许多 AWS 数据库与 Secrets Manager 集成，包括 Amazon RDS、Aurora 和 Redshift。对于这些数据库，我们在执行查询时指定唯一的 ARN。然后，AWS 会在后台检索和验证凭证，而不会暴露任何用户名、密码或 API 密钥。

## 治理

我们讨论了几种实施和强制执行配置的机制，这些机制有助于我们遵守组织的安全策略。示例展示了特定于单个 AWS 账户内 IAM 用户、角色和策略的控制。如果我们想在 AWS 账户和区域之间实施安全和治理，可以利用 AWS Organizations、AWS Config 和多账户环境。

通过 AWS Organizations，我们可以定义服务控制策略（SCP），这使我们能够集中控制组织中所有账户的最大可用权限。如果我们需要设置新的、安全的多账户 AWS 环境，可以使用 AWS Control Tower。

我们可以使用 AWS Config 根据最佳实践和我们的自定义策略来评估我们账户中的 AWS 资源配置。AWS Config 是一个检测控制示例，当配置不符合要求时会向我们发出警报。

然后，我们可以应用多账户设置来改善我们数据科学项目的治理和安全性，例如，将模型部署工作流分离到数据科学、预生产和生产环境中。

## 使用 AWS Control Tower 保护多账户 AWS 环境

AWS Control Tower 使我们只需点击几下即可设置和治理新的、安全的多账户 AWS 环境。使用 AWS Control Tower，我们可以使用多账户结构、身份、访问管理和账户配置工作流的最佳实践蓝图来自动化 AWS 环境的设置。例如，我们可能希望禁止所有对所有 S3 存储桶的公共访问，禁止对未加密的存储桶的访问，或禁止对禁用版本控制的存储桶的访问。

## 使用 AWS Organizations 管理账户

AWS Organizations 是一项账户管理服务，允许我们将多个 AWS 账户合并到一个组织中。然后，我们可以集中管理映射到此组织的所有账户。

如果我们需要对特定 AWS 账户进行分组，可以创建组织单元（OU），添加相关账户，并为每个 OU 附加不同的策略。图 12-13 展示了如何将单个账户分组到 OU 中并附加策略。

![](img/9bd647f63ec7996208e1a8053ccf3d1a_500_0.png)

## 使用 SCP 强制执行账户级权限

AWS Organizations 允许我们指定 SCP 来定义组织中成员账户的权限。我们可以利用 SCP 在 AWS 账户之间实施和强制执行讨论过的安全控制。

我们可以利用 SCP 来限制每个映射的 AWS 成员账户中的用户和角色对 AWS 服务、资源和单个 API 操作的访问。请注意，这些限制甚至会优先于成员账户的管理员。换句话说，SCP 使我们能够集中控制组织中所有账户的最大可用权限。

我们可以利用 SCP 作为护栏，或定义成员账户管理员可以授予单个账户 IAM 用户和角色的操作限制。我们仍然需要创建 IAM 策略，并将策略附加到成员账户中的 IAM 用户/角色。最终的权限是 SCP 允许的权限与成员账户 IAM 策略的交集。

基于 IAM 的条件键，以下示例定义了一个 SCP，以强制在映射的 AWS 成员账户中创建的所有 SageMaker 训练作业使用特定的 KMS 密钥进行加密：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EncryptSageMakerTraining",
            "Effect": "Deny",
            "Action": "sagemaker:CreateTrainingJob",
            "Resource": [
                "*"
            ],
            "Condition": {
                "ArnNotEquals": {
                    "sagemaker:OutputKmsKey": [
                        "arn:aws:kms:<REGION>:<ACCOUNT_ID>:key/<KMS_KEY_ID>"
                    ]
                }
            }
        }
    ]
}
```

让我们在一个附加的成员账户中启动一个 SageMaker 训练作业，而不指定给定的 KMS 密钥：

```python
estimator = TensorFlow(
    entry_point='tf_bert_reviews.py',
    role=role,
    train_instance_count=1,
    train_instance_type='ml.p4d.24xlarge',
    framework_version='<TENSORFLOW_VERSION>'
)
```

在这里，我们看到训练作业将因预期的 AccessDeniedException 而失败：

```
ClientError: An error occurred (AccessDeniedException) when calling the CreateTrainingJob operation: User: arn:aws:sts::<ACCOUNT_ID>:assumed-role/<ROLE>/SageMaker is not authorized to perform: sagemaker:CreateTrainingJob on resource: arn:aws:sagemaker:<REGION>:<ACCOUNT_ID>:training-job/<JOB> with an explicit deny
```

要解决此问题，我们将使用指定的 KMS 密钥启动相同的训练作业，训练作业将成功启动：

```python
estimator = TensorFlow(
    entry_point='tf_bert_reviews.py',
    role=role,
    train_instance_count=1,
    train_instance_type='ml.p4d.24xlarge',
    framework_version='<TENSORFLOW_VERSION>',
    subnets=<SUBNETS>,
    security_group_ids=<SECURITY_GROUP_IDS>,
    output_kms_key="<KMS_KEY_ID>"
)

estimator.fit(inputs)
```

在这里，我们看到 SageMaker 训练作业使用提供的 KMS 密钥成功启动：

```
arn:aws:iam::<ACCOUNT_ID>:role/service-role/<ROLE_NAME> \n    2020-10-30 16:04:01 Starting - Starting the training job.
training job.
```

## 实施多账户模型部署

我们可以利用 AWS Control Tower、AWS Organizations 和 AWS Config 来设置和管理多个 AWS 账户。为了改善模型部署的治理和安全性，我们应该为我们的数据科学家以及预生产和生产环境创建单独的 AWS 账户。一个定义相应 OU 和映射 AWS 账户的简单 AWS Organizations 结构可能如下所示：

```
ROOT
├── DATA_SCIENCE_MULTI_ACCOUNT_DEPLOYMENTS (OU)
│   ├── <AWS_ACCOUNT_DATA_SCIENCE>
│   ├── STAGING (OU)
│   │   └── <AWS_ACCOUNT_STAGING>
│   └── PRODUCTION (OU)
│       └── <AWS_ACCOUNT_PRODUCTION>
```

数据科学家应该能够在数据科学账户中自由构建、训练和调整模型。一旦训练好的模型符合部署条件，数据科学家批准该模型，该模型就会被部署到预生产环境。预生产环境可供 DevOps 团队在将模型部署到生产环境之前运行单元和集成测试。在第 10 章中，我们讨论了 Amazon SageMaker Projects 如何自动化跨数据科学、预生产和生产环境的模型部署管道。我们可以将 SageMaker Projects 模板调整为任何自定义的多账户设置。

## 可审计性

除了实施安全控制外，我们还需要通过记录活动、收集事件以及跟踪用户活动和 API 调用来审计我们的环境。可审计性是实施合规框架和流程的主要要求。有多种 AWS 服务和功能可用于实施可审计性。我们可以标记资源，并利用 CloudWatch Logs 和 CloudTrail 来接收日志和跟踪 API 调用。

## 标签资源

我们可以为任何 AWS 资源添加标签。资源标签可用作审计机制。例如，我们可以通过 IAM 策略中的条件键，强制要求我们的 SageMaker Studio 应用程序包含特定的团队或项目标识符，如下所示：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EnforceAppTag",
            "Effect": "Allow",
            "Action": [
                "sagemaker:CreateApp"
            ],
            "Resource": "*",
            "Condition": {
                "ForAllValues:StringLike": {
                    "aws:RequestTag/Project": "development"
                }
            }
        }
    ]
}
```

如果我们将此 IAM 策略附加到属于“development”项目的主体，那么该 IAM 用户或角色就无法创建带有其他项目标签的应用程序。

## 记录活动与收集事件

Amazon SageMaker 会自动记录我们模型开发过程中的所有 API 调用、事件、数据访问和交互。我们可以跟踪和追溯这些交互，直至单个用户和 IP 地址。

我们可以利用 CloudWatch Logs 来监控、存储和访问我们的 SageMaker 日志文件。来自 SageMaker Studio 笔记本、SageMaker Processing 或模型训练作业的日志也会作为 CloudWatch 事件被捕获。我们可以使用 CloudWatch Metrics 跟踪指标并创建自定义仪表板。当指标达到指定阈值时，我们可以设置通知或操作。请注意，SageMaker 容器日志和指标会发送到我们的 CloudWatch 环境，而底层基础设施日志则由 SageMaker 服务平台保留。

## 跟踪用户活动和 API 调用

我们可以使用 CloudTrail 跟踪单个用户活动和 API 调用。CloudTrail 还会显示 SageMaker 实例代表我们进行的 API 调用，包括所承担的 IAM 角色。如果需要将活动映射到每个用户，我们需要为每个用户在承担角色的每个 SageMaker 服务中创建一个单独的 IAM 角色。

所有捕获的 API 调用日志都会发送到我们指定的 Amazon S3 存储桶。API 日志包括每次 API 调用的用户和账户身份、源 IP 地址以及 API 调用的时间戳。

## 降低成本与提升性能

我们可以通过减少应用程序所需的 KMS API 调用次数来降低 KMS 成本。此外，我们可以通过使用 IAM 策略来限制用户可用的实例类型，从而降低 SageMaker 成本。

### 限制实例类型以控制成本

我们可能希望仅允许生产环境中长期运行的实时模型端点使用 CPU 实例类型——将 GPU 留给相对短期、计算密集型的批量训练作业。以下策略在创建 SageMaker 模型端点时将实例类型限制为基于 CPU 的实例：

```json
{
    "Sid": "LimitSageMakerModelEndpointInstances",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateEndpoint"
    ],
    "Resource": "*",
    "Condition": {
        "ForAnyValue:StringNotLike": {
            "sagemaker:InstanceTypes": [
                "ml.c5.large",
                "ml.m5.large"
            ]
        }
    }
}
```

我们还可以限制用于 SageMaker 笔记本实例和 SageMaker Studio 域的实例类型。由于笔记本实例和 SageMaker Studio 是长期运行的资源，我们可能希望将实例类型限制为基于 CPU 的实例，因为基于 GPU 的繁重计算工作（如 SageMaker Training Jobs）应该在 SageMaker 集群上进行，而不是在我们的笔记本中。以下策略将限制长期运行的 SageMaker 笔记本实例和 SageMaker Studio 应用程序的实例类型，以帮助控制成本并鼓励更有效地利用更昂贵的 GPU 实例：

```json
{
    "Sid": "LimitSageMakerNotebookInstanceTypes",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateNotebookInstance"
    ],
    "Resource": "*",
    "Condition": {
        "ForAnyValue:StringNotLike": {
            "sagemaker:InstanceTypes": [
                "ml.c5.large",
                "ml.m5.large",
                "ml.t3.medium"
            ]
        }
    }
}
{
    "Sid": "LimitSageMakerStudioInstanceTypes",
    "Effect": "Deny",
    "Action": [
        "sagemaker:CreateApp"
    ],
    "Resource": "*",
    "Condition": {
        "ForAnyValue:StringNotLike": {
            "sagemaker:InstanceTypes": [
                "ml.c5.large",
                "ml.m5.large",
                "ml.t3.medium"
            ]
        }
    }
}
```

### 隔离或删除未标记的资源

为了控制成本，我们应该为每个资源添加标签，以正确跟踪和监控我们的支出。我们可以使用 AWS Config 服务的“required-tags”规则来强制执行标签。此规则检查资源是否具有所需的标签。如果资源没有所需的标签，可以将其隔离或删除以节省成本。

### 使用 S3 存储桶 KMS 密钥以降低成本并提升性能

我们可以通过使用 S3 Bucket Keys 来降低加密成本，这减少了上传新对象时对 AWS KMS 服务的 API 调用次数。我们可以通过以下代码为存储桶添加 S3 Bucket Key：

```python
response = client.put_bucket_encryption(
    Bucket=<BUCKET_NAME>,
    ServerSideEncryptionConfiguration={
        'Rules': [
            {
                'ApplyServerSideEncryptionByDefault': {
                    'SSEAlgorithm': 'aws:kms',
                    'KMSMasterKeyID': <KMS_KEY_ID>
                },
                'BucketKeyEnabled': True
            },
        ]
    }
)
```

## 总结

在本章中，我们首先讨论了 AWS 云安全为何是“工作零”和“优先零”。我们介绍了相关的安全概念以及我们可以利用的 AWS 安全服务和功能——以及 AWS 共享责任安全模型。我们展示了如何在 AWS 上构建安全的数据科学和机器学习项目。我们描述了如何实施预防性和检测性控制以阻止事件发生——以及响应性和纠正性控制以帮助补救安全违规。

我们描述了在计算和网络隔离、身份验证和授权、加密以及治理，以及审计性和合规性方面的最佳实践。我们学习了如何通过实施 AWS IAM 访问控制来保护数据，以及如何使用 VPC 限制网络访问。我们强调了一些应利用的重要概念，并展示了如何为我们的 S3 数据访问和 SageMaker 作业添加不同级别安全性的具体示例。我们展示了如何使用 S3 Access Points 来帮助管理对共享 S3 存储桶（即我们的 S3 数据湖）中数据的访问。我们描述了使用 AWS KMS 进行静态数据加密，以及使用传统和后量子密码学进行传输中加密。接下来，我们讨论了实施治理和审计性的机制。最后，我们通过分享如何利用 AWS 安全服务降低成本和提升性能的技巧结束了本章。

# 索引

### 符号

- 16 位半精度，270
- 32 位全精度，271

### A

- A/B 测试，320
- 主动学习，404
- 聚合消息，440
- 算法（另见 BERT）
    - 交替最小二乘法 (ALS)，35
    - Blazing Text，217
    - 简史，216
    - 内置于 SageMaker，19，214-216
    - 检查点与，272
    - 分类，177
    - Amazon Personalize 中的冷启动，33
    - DeepAR++，39
    - ELMo，217
    - 寻找最佳超参数，277
    - 寻找最佳，76-77
    - HyperLogLog (HLL)，170，433
    - Kernel SHAP，348
    - 在线覆盖，324
    - RCF（随机切割森林），57，432
    - zstd，123
- AllenNLP Interpret，254
- 交替最小二乘法 (ALS) 算法，35
- Amazon AI 和机器学习栈（另见数据科学项目；用例）
    - 附加资源，xv
    - 简介
        - AWS 服务概述，10-13
        - 云计算的优势，1-3
        - 数据分析，14-16
        - 数据评估，16
        - 数据摄取，13
        - 数据标注，16
        - 数据转换，17
        - 基础设施和定制硬件，23-26
        - MLOps 最佳实践，7-10
        - 模型部署，21
        - 模型训练和调优，18-21
        - 管道和工作流，4-7
        - 流式分析和机器学习，21
    - 学习前提，xv
- Amazon API Gateway，356
- Amazon Athena
    - 在 Athena 和 Redshift 之间选择，118
    - 联合查询，106
    - 提升性能
        - 近似计数，170
        - 共享 S3 存储桶，170
    - 从 Athena 调用 SageMaker 模型，59
    - 使用 SageMaker Autopilot 进行预测，89
    - 查询编辑器，106
    - 使用 Athena 查询数据湖，105-109
    - 使用 Athena 可视化数据湖
        - 深度数据探索，132-141
        - Athena 查询示例，130
        - SageMaker Studio 中的查询示例，130
- Amazon Augmented AI，401-404
- Amazon Aurora，58
- Amazon CloudWatch（见 CloudWatch）
- Amazon CodeGuru，70-72
- Amazon Comprehend，46，58，91-94
- Amazon Connect，51

## Amazon DevOps Guru, 73

Amazon EC2（弹性计算云）
- Amazon EC2 Auto Scaling, 55
- 预测需求, 41

Amazon EKS（弹性 Kubernetes 服务）, 392
Amazon EMR Studio, 128
Amazon Forecast, 39
Amazon Fraud Detector, 42
Amazon FSx, 292
Amazon HealthLake, 55
Amazon Kendra, 50
Amazon Lex, 44, 50
Amazon Lookout, 52
Amazon Macie, 44
Amazon Managed Workflows for Apache Airflow (Amazon MWAA), 397
Amazon MSK（Amazon Managed Streaming for Apache Kafka）, 56, 439
Amazon Neptune, 60
Amazon Personalize, 32
Amazon Polly, 45

Amazon Redshift
- 高级查询加速器 (AQUA), 172
- 构建湖仓一体, 111-118
- 在 Athena 和 Redshift 之间选择, 118
- 提升性能
    - 近似计数, 170
    - 动态扩展, 172
- 查询编辑器, 112
- 查询数据仓库
    - 深度数据探索, 143-150
    - 从 SageMaker Studio 运行示例查询, 142
- 表设计与压缩, 121-125
- 训练和调用 SageMaker 模型, 57
- 使用 SageMaker Autopilot 进行训练和预测, 90

Amazon Redshift Spectrum, 111, 125
Amazon Rekognition, 36-38

Amazon S3（简单存储服务）
- 优势, 13, 97
- 将数据导入 S3, 101
- 智能分层, 119
- 使用 S3 存储桶策略限制 S3 API, 458
- 使用 Athena 查询数据湖, 105-109
- 保护数据访问
    - 使用 VPC 端点策略限制 S3 API, 457
    - 概述, 455
    - 使用 IAM 角色策略限制 S3 存储桶访问, 459
    - 使用 S3 存储桶策略限制 S3 存储桶访问, 458
    - 使用 IAM 角色策略限制 S3 数据访问, 459
    - 使用 S3 访问点限制 S3 数据访问, 460
    - 使用 S3 存储桶策略的 VPC 端点, 457
- 共享 S3 存储桶, 170

Amazon S3 访问点, 460
Amazon SageMaker（参见 SageMaker）
Amazon Simple Notification Service (SNS), 423, 426
Amazon Transcribe, 45
Amazon Translate, 45
“Amazon.com Recommendations: Item-to-Item Collaborative Filtering”, 1, 30
分析工作负载, 397

异常检测
- 计算异常分数, 423
- 在流数据中, 56, 432

Apache Airflow, 6, 397
Apache Kafka, 439
Apache MXNet, 263
Apache Parquet 列式文件格式, 108, 120

Apache Spark
- 使用其检测质量问题, 151-159
- 产品推荐, 35
- 通过 MLflow 提供支持, 400
- 将原始文本转换为 BERT 嵌入, 189

应用程序可用性, 73
Application Load Balancer, 320
- 近似计数, 170

ARN（Amazon 资源名称）, 85, 478
可审计性, 481
自动扩展, 55, 310-314
自动语音识别 (ASR), 44

AutoML（自动化机器学习）
- Amazon Comprehend
    - 优势, 91
    - 使用 Comprehend Python SDK 构建自定义模型, 92
    - 使用 Comprehend UI 构建自定义模型, 91
    - 使用内置模型进行预测, 91
    - 非透明与透明方法, 76
- AWS 服务概述, 12
- SageMaker Autopilot
    - 优势, 75
    - SageMaker Autopilot 作业概述, 76
    - 跟踪实验, 78
- SageMaker Autopilot 文本分类器
    - 输入数据, 78
    - 使用 Athena 进行预测, 89
    - 使用 SageMaker Autopilot Python SDK 进行训练和部署, 83-88
    - 使用 SageMaker Autopilot UI 进行训练和部署, 79-83
    - 使用 Amazon Redshift ML 进行训练和预测, 90

提升可用性, 211
AWS Auto Scaling, 55
AWS 量子计算中心, 70
AWS CLI 工具, 103
AWS Config, 478, 481
AWS Control Tower, 478
AWS Data Wrangler, 128, 160
AWS Deep Java Library (DJL), 263, 360
AWS DeepComposer, 64
AWS DeepLens, 61
AWS DeepRacer, 62-64
AWS Directory Service, 445

AWS Identity and Access Management (IAM)
- 计算和网络隔离, 211
- 执行角色, 84
- IAM 策略, 445
- IAM 服务角色, 445
- IAM 用户角色, 445
- IAM 用户, 445
- 基于身份的策略, 451
- 最小权限访问, 450
- 多因素认证 (MFA), 449
- 概述, 444
- 基于资源的策略, 450
- 指定条件键, 447
- 指定权限, 112

AWS IoT Greengrass, 53
AWS Key Management Service (AWS KMS), 463
AWS Key Management Service (KMS), 467, 478, 483
AWS Lambda, 356, 417, 426, 439
AWS Organizations, 478
AWS Panorama, 52
AWS PrivateLink, 453
AWS 区域, 3
AWS Secrets Manager, 478
AWS Step Functions, 391
AWS 培训与认证 (T&C), 60
AWS Trainium, 272
可用区 (AZs), 3

### B

基线分布指标, 332

批量预测
- 与实时预测对比, 301-302
- 使用 SageMaker Batch Transform, 351-356

贝叶斯优化, 278

BERT（来自 Transformer 的双向编码器表示）
- 附加训练选项
    - 将 TensorFlow 转换为 PyTorch, 260
    - 使用 SageMaker 训练 Apache MXNet, 263
    - 使用 SageMaker 训练 PyTorch, 261
    - 使用 PyTorch 和 AWS Deep Java Library 进行训练, 263
- 优势, 182
- 算法简史, 218
- 创建训练脚本, 226-232
- 自定义分类器, 225
- 调试模型, 245-249
- 部署预训练 BERT 模型, 212
- 评估模型, 239-244
- 启动训练脚本, 232-238
- TensorFlow-BERT 推理, 360
- 从头开始训练 BERT, 221
- Transformer 架构, 219-221
- 将原始文本转换为 BERT 嵌入, 182-186
- 使用预训练 BERT 模型, 223-225

BERT 注意力机制, 249

最佳实践
- 代码审查, 70
- 成本优化, 9
- MLOps 开发阶段, 7
- 运营卓越, 7
- 性能效率, 9
- 可靠性, 9
- 安全性, 8

贝佐斯 API 指令, 302
贝佐斯, 杰夫, 101, 302
bfloat16, 270

偏差检测
- 草率特征工程的危险, 174
- 生成和可视化偏差报告, 159-166
- 识别不平衡, 159, 177, 249
- 监控已部署端点的偏差漂移, 345-347
- 使用 SageMaker Clarify 处理作业, 255

双向注意力, 219
BlazingText 算法, 217
布隆过滤器, 125
蓝/绿部署, 317
引导加载, 226
Boto3, 128
瓶颈, 269
Braket, 65, 69
自带容器 (BYOC), 216
商业智能, 56-60

### C

缓存, 406
金丝雀发布, 315
基数估计, 170
聊天机器人, 50
检查点, 272
密码套件, 467
类别不平衡, 160, 177

云计算
- AWS 全球安全基础设施, 443
- 优势, 1-3
- 云联络中心, 52
- 将数据摄入云中
    - 构建湖仓一体, 111-118
    - 在 Athena 和 Redshift 之间选择, 118
    - 持续摄入新数据, 109
    - 数据湖基础, 98-104
    - 概述, 97
    - 使用 Athena 查询数据湖, 105-109
    - 降低成本并提升性能, 119-125
- 扩缩容, 310
- 自优化云基础设施, 55

CloudWatch
- 未使用资源的警报, 362
- 自动扩展 SageMaker 端点, 310-314
- 发布指标, 428
- 总结实时产品评论, 422
- 可视化模型指标, 244

CloudWatch Events, 105
CMK（客户主密钥）, 463
代码示例，获取和使用, xvi
代码审查, 70
CodeGuru Profiler, 72
CodeGuru Reviewer, 70
认知搜索, 50
冷启动问题, 31
集合, 249
列式文件格式, 108
评论和问题, xvii
合规性, 443
Comprehend Custom, 91
Comprehend Medical API, 46, 54
Comprehend Python SDK, 92
压缩算法, 121-125
计算隔离, 211, 452-455

计算机视觉
- Amazon Rekognition, 36-38
- AWS DeepLens, 61
- 用途, 36

概念漂移, 341
条件键, 447
混淆矩阵, 240
Connect Wisdom, 51
Contact Lens, 52

容器
- 自带容器 (BYOC), 216
- 在一个容器中部署多个模型, 362
- 预构建的 SageMaker 容器, 207
- 用于训练和推理的 SageMaker 容器, 208

持续交付 (CD), 371
持续集成 (CI), 371
持续训练, 371
对话设备, 44
语料库, 216

成本
- 成本优化最佳实践, 9
- 在数据探索期间降低成本, 170-172
- 在数据摄入期间降低成本, 119-125
- 在模型部署期间降低成本, 362-366
- 在模型训练期间降低成本, 268-274
- 在扩展期间降低成本, 296-299
- 在流分析期间降低成本, 440
- 在 MLOps 中降低成本, 406
- 使用完全托管服务降低成本, 70-73
- 使用标签、预算和警报降低成本, 26
- 安全性与成本, 483

计数用例, 170
凭证, 478
密码学, 68
客户至上, 46, 51
客户支持, 51
客户支持消息, 46
客户-客服交互, 52

### D

仪表板
- 使用 Amazon Redshift 构建, 118
- QuickSight 的优势, 16
- 使用 QuickSight 创建, 150
- 使用 QuickSight SPICE 提升性能, 172
- 面向业务线所有者的指标仪表板, 22

数据湖
- 优势, 98
- 构建, 99
- 与数据仓库对比, 111
- 描述数据集, 101-104
- 将数据导入 S3, 101
- 用于机器学习特征, 194
- 保护安全, 477
- 使用 SageMaker Studio 可视化, 129-141

数据捕获, 331
数据维度, 174

数据摄入与分析
- 基本流程, 13-18
- 探索数据集
    - 使用 Glue DataBrew 分析, 168
    - 创建仪表板, 150
    - 检测偏差, 159-166
    - 检测漂移, 166-168
    - 检测质量问题, 151-159
    - 查询数据仓库, 142-150
    - 降低成本并提升性能, 170-172
    - 工具, 128
    - 使用 SageMaker Studio 可视化数据湖, 129-141
- 将数据摄入云中
    - 构建湖仓一体, 111-118
    - 在 Athena 和 Redshift 之间选择, 118
    - 持续摄入新数据, 109
    - 数据湖基础, 98-104
    - 概述, 97
    - 使用 Athena 查询数据湖, 105-109
    - 降低成本并提升性能, 119-125
- 为模型训练准备数据
    - 使用 AWS Glue DataBrew 摄入和转换数据, 204-205
    - 使用 SageMaker Data Wrangler 摄入和转换数据, 198
    - 概述, 173
    - 执行特征选择和工程, 173-186
    - 扩展特征工程, 187-194
    - 共享特征, 194
    - 跟踪制品和实验谱系, 199-203

数据并行, 291
数据预处理器 (dpp) 代码, 81

数据科学项目（另请参阅 Amazon AI 和机器学习栈）
- AWS 基础设施和定制硬件, 23-26
- AWS 服务概述, 10-13
- 云计算的优势, 1-3
- 数据分析, 14-16
- 数据评估, 16
- 数据摄入, 13
- 数据标注, 16
- 数据转换, 17
- MLOps 最佳实践, 7-10
- 模型部署, 21
- 模型训练和调优, 18-21
- 流水线和工作流, 4-7
- 流分析和机器学习, 21

Data Science SDK, 391
数据科学用例（参见用例）

数据仓库
- 构建, 111-118
- 动态扩展, 172
- 查询, 142-150

Data Wrangler（参见 AWS Data Wrangler；SageMaker Data Wrangler）
数据质量基线, 335
数据库凭证, 478

### E

- 早停规则，274
- 边缘设备平台，357
- ELMo算法，217
- 嵌入，173
- ENA（弹性网络适配器），299
- 加密
    - 静态加密，463-467
    - 传输中加密，467
- 增强型扇出（EFO），441
- 增强型网络，299
- 勘误，xvii
- ETL（提取-转换-加载）工作流，105，112，204，397
- 基于事件的触发器，386
- EventBridge规则，390
- 可解释性基线，259
- 外部依赖，211

### F

- 虚假账户，42
- 快速医疗互操作性资源，55
- FastText算法，217
- 特征归因，258
- 特征归因漂移，348-350
- 特征工程
    - 平衡数据集以提高准确性，177-180
    - 益处，174
    - 将特征和标签转换为TensorFlow格式，186
    - 粗心大意的危险，174
    - 使用AWS Glue DataBrew，204-205
    - 潜在特征，174
    - 使用SageMaker Data Wrangler，198
    - 使用SageMaker处理作业进行扩展，187-194
    - 基于重要性选择特征，175-177
    - 共享特征，194-198
    - 拆分数据集，180-182
    - 跟踪工件和实验谱系，199-203
    - 将原始文本转换为BERT嵌入，182-186
    - 类型，174
    - 典型流程，175
- 特征存储，194-198
- 反馈循环，404
- 财务优化，68
- 预测（参见需求预测）
- 欺诈检测，42-43
- 频繁请求的功能，195
- 全精度，271

### G

- 门控循环单元，218
- 生成对抗网络（GAN），64
- GitOps自动化，386
- GloVe算法，217
- Glue爬虫，107，109
- Glue数据目录，105，109
- Glue DataBrew，168-170，204-205
- Glue Studio，105
- 治理，478-481
- GPT算法，218
- 图数据，运行预测，60

### H

- 半精度，270
- 硬件，亚马逊定制，23-26
- 医疗保健数据，54
- 高可用性，211
- 高维向量空间，173
- 家庭自动化，53
- 人在回路工作流
    - Amazon Augmented AI，401-404
    - 益处，400
    - Ground Truth，404
- 超参数优化（HPO），233，277
- 超参数选择算法，280
- 超参数调优（HPT），81，233，277，284
- 超参数，180，233
- HyperLogLog（HLL），170

### I

- 身份和访问管理（参见AWS身份和访问管理）
- 基于身份的策略，451
- 使用Amazon Rekognition分析图像和视频，36-38
- 应用内流，431
- 工业AI服务，52
- 推理管道，308
- 推理优化硬件，366
- Inferentia，366
- 基础设施
    - 避免管理自己的需求，75
    - AWS全球安全基础设施，443
    - AWS基础设施和定制硬件，23-26
    - 智能云基础设施，55
- 智能云基础设施，55
- 智能分层，119
- 交互式查询，57，89
- 交互式查询服务，105
- 物联网（IoT），53

### J

- Jassy，Andy，1，123
- Jenkins，371
- 零作业，443
- JSON策略文档，450

### K

- k折交叉验证，181
- 密钥交换机制，467
- Kinesis数据分析
    - 异常检测，56
    - 应用
        - 计算流数据的近似计数，433
        - 计算平均星级评分，432
        - 创建，434
        - 检测流数据中的异常，432
        - 将消息放在流上，437
        - 启动，436
    - 概述，424
    - 处理情感丰富的消息，416
    - 设置
        - 创建Kinesis数据流，424
        - 将指标发布到Cloudwatch，428
        - 发送通知，426
        - 转换流数据，430
        - 理解应用内流和泵，431
    - 窗口查询
        - 滑动窗口，414
        - 交错窗口，412
        - 翻滚窗口，413
- Kinesis数据Firehose，415，418-422，440
- Kinesis数据流
    - 近似计数，423
    - 增强型扇出，441
    - 与Kinesis Firehose对比，440
- Kinesis生产者库（KPL），440
- Kolmogorov-Smirnov检验，331
- Kubeflow Pipelines，392
- Kubernetes，392
- Kullback-Leibler散度，331

### L

- L-无穷范数，331
- Lake Formation，99，477
- 数据湖仓架构，100
- Lambda函数，356，418
- 语言翻译，45
- 最小权限访问，450
- 谱系跟踪，199-203
- 逻辑回归算法，217
- 物流，68
- LSTM（长短期记忆），217

### M

- 机器学习（ML）
    - 管道，371-375
    - 流行框架，215
- 机器学习操作（MLOps）（另见管道）
    - 自动化管道的益处，372
    - 最佳实践，7-10
    - 三个阶段，370
- 机器学习项目（参见数据科学项目）
- 机器学习大学，60-65
- 掩码语言模型（掩码LM），221
- 大规模开放在线课程，60
- 物化视图，125
- Matplotlib，14，130
- MDLC（模型开发生命周期）
    - 跨生命周期保留工件谱系，198
    - 团队协作，369
    - 三个阶段，180
- 平均检测时间，173
- 指标，训练后，257
- 混合精度，271
- MLflow，400
- 模型部署
    - 使用CloudWatch自动扩展，310-314
    - 云计算的益处，3
    - 部署新模型和更新模型，315-318
    - 部署PyTorch模型，357
    - Lambda函数和API Gateway，356
    - 监控已部署端点的偏差漂移，345-347
    - 监控已部署端点的数据质量，335-340
    - 监控已部署端点的特征归因漂移，348-350
    - 监控已部署端点的模型质量，341-344
    - 监控性能和检测漂移，331-334
    - 在边缘优化和管理模型，357
    - 概述，21
    - 执行批量预测，351-356
    - 实时或批量预测，301-302
    - 使用SageMaker端点进行实时预测，302-310
    - 降低成本并提高性能，362-366
    - TensorFlow-BERT推理，360
    - 测试和比较新模型，319-331
        - A/B测试比较变体，320
        - 使用多臂老虎机测试进行强化学习，323
- 模型开发（参见数据摄取和分析；模型部署；模型训练和调优）
- 模型可解释性，254
- 模型并行，291
- 模型质量基线，342
- 模型训练和调优
    - Amazon Augmented AI提高准确性，401-404
    - Amazon Comprehend
        - 使用Comprehend Python SDK的自定义模型，92
        - 使用Comprehend UI的自定义模型，91
    - 大规模
        - 分布式训练，288-296
        - 寻找最佳模型超参数，277-284
        - 降低成本并提高性能，296-299
        - 使用热启动技术，284-288
    - 自定义评论分类器
        - BERT训练选项，259-267
        - NLP简史，216-221
        - 创建训练脚本，226-232
        - 调试和分析模型训练，245-249
        - 检测模型偏差并解释预测，255-259
        - 开发SageMaker模型，214-216
        - 评估模型，239-244
        - 解释和说明模型预测，249-255
        - 启动训练脚本，232-238
        - 预训练BERT模型，212-214
        - 降低成本并提高性能，268-274
        - SageMaker基础设施，207-211
        - 从头训练BERT，221-223
        - 使用预训练BERT模型，223-225
    - 概述，5，18-21
    - SageMaker Autopilot文本分类器
        - 使用Athena进行预测，89
        - 使用SageMaker Autopilot Python SDK，83-88
        - 使用SageMaker Autopilot UI，79-83
        - 使用Amazon Redshift进行训练和调用，57
        - 使用Amazon Redshift进行训练和预测，90
- 分子模拟，68
- 多臂老虎机（MAB），323-331
- 多因素认证（MFA），449
- 多头注意力，219

### N

- 网络隔离，211，452-455，476
- 新模型和更新模型
    - 部署
        - 蓝/绿部署的流量转移，317
        - 金丝雀发布的流量分割，315
    - 测试和比较
        - A/B测试比较变体，320
        - 概述，319
        - 使用多臂老虎机测试进行强化学习，323
- 下一句预测（NSP），222
- NLP（自然语言处理）
    - Amazon Comprehend，91-94
    - 简史，216-221
    - 用例，45-50
- NLU（自然语言理解），44，50
- 噪声中等规模量子，67
- NumPy，130

### O

- 离线学习，410
- 独热编码，173
- 在线学习，410
- 开源库
    - Apache Airflow，6，397
    - Apache MXNet，263
    - Apache Spark，35，151-159，189，400
    - AWS Data Wrangler，128，160
    - Deequ，16，152，154-159，335
    - Kubeflow Pipelines，6，392
    - Matplotlib，14，130
    - MLflow，6，400
    - NumPy，130
    - PyAthena，128
    - PyDeequ，152
    - PyTorch，260，263，357
    - SageMaker Clarify，163，255
    - scikit-learn，188
    - Seaborn，14，130，159
    - TFX（TensorFlow Extended），6，400
- 过采样，180

### P

- pandas，130
- 并行，291
- 参数，233
- 基于Parquet的表，108，120
- 按需付费定价，1，29，153，217，268
- 性能效率
    - 最佳实践，9
    - 特征存储，195
    - 数据探索期间提高，170-172
    - 数据摄取期间提高，119-125
    - 模型部署期间提高，362-366
    - 模型训练期间提高，268-274
    - 扩展期间提高，296-299
    - 流分析期间提高，440
    - MLOps期间提高，406
    - 使用完全托管服务提高，70
    - 监控性能，331-334
    - 安全性和，483
- 个人身份信息，44
- 管道
    - 人在回路工作流，400-405
    - 推理管道，308
    - 介绍
        - Amazon SageMaker，5
        - Apache Airflow，6
        - AWS Step Functions，5
        - 自定义模型，4
        - 典型示例，4
        - 人在回路工作流，6
        - Kubeflow Pipelines，6
        - ML问题类型和算法，4
        - MLflow工作流，6
        - 模型部署，5
        - 模型训练和调优，5
        - TFX（TensorFlow Extended），6
    - 机器学习管道，371-375
    - 降低成本并提高性能，406
    - 可重复和自动化
        - Apache Airflow，397
        - AWS Step Functions，391
        - Kubeflow，392
        - MLflow，400
        - SageMaker Pipelines自动化，386-391
        - SageMaker Pipelines编排，375-386
        - TFX（TensorFlow Extended），400
    - 软件管道，371
    - 特征工程的典型流程，175
- 多义性，219

### D

- 死锁情况，302
- 调试，245-249
- DeepAR++算法，39
- Deequ，16，152，154-159，335
- 需求预测
    - 有效系统的特征，38
    - 过度预测和预测不足的危险，38
    - 使用Amazon Forecast的能源消耗，39
    - 预测Amazon EC2实例的需求，41
    - 用途，38
- 分布式训练，288-296
- 漂移，检测，166-168，331-334，345-347
- Drucker，Peter，277
- 药物发现，68

### P

-   兼容POSIX的文件系统，292
-   后量子TLS加密，467
-   训练后指标，257
-   预训练模型，270
-   预测延迟，356
-   预测性维护，52
-   Presto，105
-   优先级零，443
-   隐私泄露，43
-   产品推荐
    -   Amazon Personalize，32-34
    -   Amazon SageMaker与Apache Spark，35
    -   Amazon SageMaker与TensorFlow，34
    -   个性化推荐的优势，31
    -   冷启动问题，31
    -   早期系统，30
    -   现代系统，31
    -   流行度陷阱，31
-   生产变体，315
-   原型设计，3
-   预配置并发，356
-   泵，431
-   PyAthena，128
-   PyDeequ，152
-   PyTorch
    -   将TensorFlow BERT模型转换为PyTorch，260
    -   使用TorchServe部署模型，357
    -   使用SageMaker训练BERT，261

### Q

-   质量问题，数据中的检测，151-159
-   量化，272
-   量子应用，65-70
-   量子比特（qubits），67
-   量子霸权，67
-   抗量子安全，467
-   查询
    -   交互式查询，57，89
    -   窗口化查询，411-415
-   问题与评论，xvii
-   快速模型分析功能，175
-   QuickSight
    -   使用自然语言提问，57
    -   优势，16，128
    -   创建仪表板，150
    -   数据分析，14
    -   使用SPICE提升仪表板性能，172

### R

-   随机搜索优化，278
-   随机性，226
-   RCF（随机切割森林）算法，57，432
-   实时预测
    -   与批量预测对比，301-302
    -   使用SageMaker端点，302-310
    -   总结产品评论，422
-   推荐系统（参见产品推荐）
-   循环神经网络（RNNs），218
-   强化学习（RL），62-64，323
-   可靠性，9
-   资源标签，482，484
-   基于资源的策略，450，455
-   资源，移除未使用的，362
-   RoBERTa，254
-   "基于鲁棒随机切割森林的流异常检测"，432

### S

-   S3智能分层，119
-   SageMaker
    -   优势，208
    -   内置算法，207
    -   计算实例类型，23
    -   开发模型，214-216
    -   使用SageMaker进行家庭自动化，53
    -   基础设施
        -   用于训练和推理的容器，208-210
        -   提高可用性，211
        -   预构建容器，207
    -   从Athena调用模型，59
    -   从Aurora SQL数据库调用模型，58
    -   概述，12
    -   产品推荐
        -   使用Apache Spark，35
        -   使用TensorFlow，34
    -   基于角色的访问控制，445
    -   使用Amazon Redshift训练和调用模型，57
-   SageMaker Autopilot
    -   优势，75
    -   超参数选择算法，280
    -   SageMaker Autopilot作业概述，76
    -   文本分类器示例
        -   输入数据，78
        -   使用Athena进行预测，89
        -   使用SageMaker Autopilot Python SDK进行训练和部署，83-88
        -   使用SageMaker Autopilot UI进行训练和部署，79-83
        -   使用Amazon Redshift ML进行训练和预测，90
        -   跟踪实验，78
        -   透明的方法，76
-   SageMaker批量转换，351-356
-   SageMaker Clarify
    -   检测偏差和类别不平衡，162-164
    -   检测已部署端点中的偏差漂移，345-347
    -   使用SageMaker Clarify检测偏差，255
    -   使用SageMaker Clarify检测漂移类型，166-168
    -   使用SageMaker Clarify进行特征归因和重要性分析，258
    -   监控已部署端点的特征归因漂移，348-350
-   SageMaker Data Wrangler
    -   与AWS Data Wrangler对比，128
    -   使用SageMaker Data Wrangler进行特征工程，175
    -   生成和可视化偏差报告，159-166
    -   使用SageMaker Data Wrangler摄取和转换数据，198
-   SageMaker Debugger
    -   调试和分析模型训练，245-249
    -   早停规则，274
    -   解释和说明预测，249-255
    -   使用SageMaker Debugger分析训练作业，269
-   SageMaker Edge Manager，357
-   SageMaker端点
    -   使用CloudWatch自动扩展，310-314
    -   对产品评论进行分类，439
    -   对实时产品评论进行分类，417
    -   删除未使用的端点，362
    -   部署新模型和更新模型，315-318
    -   使用Lambda函数调用，418
    -   使用SageMaker端点进行实时预测，302-310
    -   降低成本并提高性能，362-366
-   SageMaker Experiments，78，199-203，277，372
-   SageMaker Feature Store，194-198
-   SageMaker Ground Truth，404
-   SageMaker超参数调优（HPT）
    -   分布式训练，288
    -   寻找最佳超参数，277-284
    -   使用热启动技术，284-288
-   SageMaker超参数调优（HPT）作业，233
-   SageMaker超参数调优作业，81
-   SageMaker作业
    -   静态加密，466
    -   传输中加密，469
    -   保护作业安全，473-477
-   SageMaker JumpStart，212
-   SageMaker ML血缘追踪，199-203
-   SageMaker Model Monitor
    -   检测和衡量漂移，331-334
    -   监控已部署端点的数据质量，335-340
    -   监控已部署端点的模型质量，341-344
-   SageMaker Neo，364
-   SageMaker Neo编译作业，357
-   SageMaker笔记本
    -   静态加密，466
    -   保护实例安全，469
-   SageMaker Pipelines
    -   集成能力，5
    -   使用SageMaker Pipelines实现流水线自动化
        -   事件触发与基于时间的触发，386
        -   提交代码时的GitOps触发，386
        -   新数据到达时的S3触发，387
        -   统计漂移触发，390
        -   基于时间的计划触发，390
    -   使用SageMaker Pipelines进行流水线编排
        -   批准模型进入预生产和生产环境，384
        -   配置流水线参数，382
        -   创建流水线，383
        -   定义流水线步骤，377
        -   查看流水线制品血缘，385
        -   查看流水线实验血缘，386
        -   使用Python SDK启动流水线，383
        -   使用SageMaker Studio UI启动流水线，383
    -   包含的步骤，375
    -   追踪流水线血缘，376
    -   降低成本并提高性能，406
-   SageMaker处理作业
    -   优势，153
    -   使用SageMaker处理作业检测偏差，162
    -   使用SageMaker Clarify检测偏差，255
    -   使用SageMaker处理作业扩展特征工程，187-194
    -   调度数据质量监控，336
-   安全
    -   计算和网络隔离，211，452-455
    -   数据库凭证，478
    -   静态加密，463-467
    -   传输中加密，467
    -   欺诈活动，42
    -   治理，478-481
    -   识别和防止隐私泄露，43
    -   重要性，443
    -   Lake Formation，477
    -   降低成本并提高性能，483
-   SageMaker Studio
    -   优势，127
    -   检测质量问题
        -   使用Deequ和Apache Spark进行分析，154-159
        -   早期发现问题，151
        -   SageMaker处理作业，153
    -   静态加密，467
    -   使用SageMaker Studio监控指标，243
    -   查询数据仓库
        -   深入数据探索，143-150
        -   运行示例Amazon Redshift查询，142
    -   保护SageMaker Studio安全，471
    -   使用SageMaker Studio启动流水线，383
    -   使用SageMaker Autopilot UI进行训练和部署，79
    -   可视化数据湖
        -   深入数据探索，132-141
        -   准备SageMaker Studio，130
        -   运行示例Athena查询，130
        -   模式概述，129
-   S3数据访问
    -   使用S3存储桶策略限制S3 API，458
    -   使用VPC端点策略限制S3 API，457
    -   概述，455
    -   使用IAM角色策略限制S3存储桶访问，459
    -   使用S3存储桶策略限制S3存储桶访问，458
    -   使用IAM角色策略限制S3数据访问，459
    -   使用S3访问点限制S3数据访问，460
    -   使用S3存储桶策略的VPC端点，457
-   SageMaker笔记本，469
-   SageMaker Studio，471
-   共享模型，443
-   显著性图，254
-   扫描文档，54
-   读时模式，118
-   写时模式，118
-   scikit-learn，188
-   Seaborn，14，130，159
-   搜索问题，50
-   Secrets Manager，478
-   安全
    -   可审计性，481
    -   AWS身份和访问管理（IAM）
        -   IAM策略，445
        -   IAM服务角色，445
        -   IAM用户角色，445
        -   IAM用户，445
        -   基于身份的策略，451
        -   最小权限访问，450
        -   多因素认证（MFA），449
        -   概述，444
        -   基于资源的策略，450
        -   指定条件键，447
    -   最佳实践，8
-   自注意力机制，219
-   情感分析
    -   对社交反馈进行分类，78-91
    -   使用Amazon Comprehend进行预测，91
    -   用例，46
-   情感分析API，46
-   服务控制策略（SCPs），478
-   SHAP，258，348-350
-   分片，182，189，291
-   偏移（参见漂移）
-   Slack，50
-   滑动窗口，414
-   软件流水线，371
-   语音识别，44
-   语音转文本，45
-   SPICE（超快速、并行、内存计算引擎），172
-   流量分割，用于金丝雀发布，315

Spot 实例，272，393，407
SQL 查询，106
SQLAlchemy，128
交错窗口，412
每秒启动次数 (SPS)，313
统计漂移触发器，390
统计函数，204
步骤缓存，406
存储类，119

流式分析
    异常检测，56
    优势，409
    对产品评论进行分类，439
    对实时产品评论进行分类，417
    Kinesis Data Analytics 应用程序，432-438
    Kinesis Data Analytics 设置，424-432
    与 AWS 上的机器学习，415
    在线学习与离线学习，410
    概述，21
    降低成本并提高性能，440
    流式应用程序，410
    流式数据摄入，418-422
    总结实时产品评论，422
    用例，409
    对流式数据进行窗口查询，411-415

合成少数类过采样技术，180

### T

表
    创建基于 Parquet 的表，108
    在数据湖中，100
    Amazon Redshift 中的设计与压缩，121-125
    优化，115
    将 S3 数据注册为 Athena 表，106
    表到 S3 的映射，105
    随着新数据到达而更新，107
    查看表元数据，106

TensorBoard，241

TensorFlow
    将特征和标签转换为 TFRecord 文件格式，186
    使用 SageMaker 进行产品推荐，34
    将原始文本转换为 BERT 嵌入，189

TensorFlow Data Validation (TFDV)，154
TensorFlow Lite，364
词频-逆文档频率 (TF-IDF)，190
测试数据集，180
文本分析
    对社交反馈进行分类，78-91
    使用 Amazon Comprehend 进行预测，91
    用例，45-50
文本转语音转换，45
TFRecord 文件格式，186
TFX (TensorFlow Extended)，6，154，400
基于时间的触发器，386，390
基于时间的窗口，411
时间序列数据，182
分词，217
TorchServe，357
流量
    用于蓝/绿部署的流量转移，317
    用于金丝雀发布的流量分割，315
训练数据集，180
训练优化芯片，272
Transcribe Medical，54
Transformer 神经网络，218
基于 Transformer 的序列模型，219
Transformers 库，260
翻译，45
传输层安全 (TLS)，467
触发器，事件触发与时间触发，386
“亚马逊推荐系统二十年”（Smith 和 Linden），32

### U

欠采样，180
用例
    认知与预测性商业智能，56-60
    认知搜索与自然语言理解，50
    计算机视觉，36
    对话设备，44
    计数用例，170
    客户支持，51
    需求预测，38-41
    培养下一代开发者，60-65
    欺诈检测，42-44
    医疗保健，54
    家庭自动化，53
    识别和防止隐私泄露，43
    提高性能并降低成本，70-73
    工业预测性维护，52
    跨行业的创新，29
    物联网 (IoT)，53
    产品推荐，30-36
    量子计算，65-70
    自优化云基础设施，55
    文本分析与自然语言处理，45-50
    语音助手，44
VPC 端点，453

### W

热启动技术，284-288
权重，233
窗口查询
    滑动窗口，414
    交错窗口，412
    基于时间的窗口，411
    滚动窗口，413
词嵌入，216
口碑，101
词向量，216
Word2Vec 算法，217

### V

验证数据集，180
视频（参见图像和视频）
虚拟私有云 (VPC)，211，452
可视化
    偏差报告，159-166
    使用 CodeGuru Profiler，72
    使用 QuickSight 创建仪表板，150
    开源库，14
    查询数据仓库，142-150
    使用 QuickSight，57
    使用 SageMaker Studio 可视化数据湖，129-141

### X

XGBoost 算法，217

### Z

zstd 算法，123

## 关于作者

**Chris Fregly** 是 AWS 的首席 AI 和机器学习开发者布道师，常驻旧金山。他定期在全球各地的 AI 和机器学习会议上发表演讲，包括 O'Reilly AI Superstream 系列。此前，Chris 曾是 PipelineAI 的创始人、Databricks 的解决方案工程师以及 Netflix 的软件工程师。在过去的十年里，Chris 一直专注于使用 AWS 构建 AI 和机器学习流水线。

**Antje Barth** 是 AWS 的高级 AI 和机器学习开发者布道师，常驻德国杜塞尔多夫。Antje 是杜塞尔多夫 Women in Big Data 分会的联合创始人，并经常在全球各地的 AI 和机器学习会议和聚会上发表演讲。她还主持并策划 O'Reilly AI Superstream 活动的内容。此前，Antje 曾在 Cisco 和 MapR 担任工程师，专注于数据中心基础设施、大数据和 AI 应用。

## 版权页

*Data Science on AWS* 封面上的鸟是针尾鸭雄鸟（*Anas acuta*）。这些大型鸭类在繁殖季节（春季和夏季）遍布北半球，并在冬季迁徙到南方。

针尾鸭具有性二态性——只有雄鸟才有标志性的 4 英寸长中央尾羽。一只成年针尾鸭平均重约 2 磅，体长 21 至 25 英寸。它们在野外可以存活超过 20 年。春季，雌鸟会产下 7 到 9 枚奶油色的蛋，并孵化约 3 周。这些鸟类主要以植物为食，如种子、根和谷物，也吃一些动物性食物，包括昆虫、软体动物和甲壳类动物。

针尾鸭种群数量有所下降，但 IUCN 红色名录认为该物种保护良好，将其列为“无危”等级。O'Reilly 封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由 Karen Montgomery 绘制，基于 *British Birds* 中的一幅黑白版画。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。
