
# 实用信道感知资源分配：MATLAB 与 Python 代码

# 引言

一方面，移动宽带用户数量的持续增长，另一方面，他们产生的巨大流量，已将移动宽带网络的需求推向了超出网络规划者曾经设想的任何数字的程度。这种移动宽带订阅量的不断增长趋势源于移动宽带智能设备的广泛普及，其应用程序消耗了大量的带宽。然而，通信网络拥有有限的资源，如无线电频谱和传输回程，这些资源昂贵且在众多服务的众多用户之间共享。尽管已有几项联邦倡议旨在将政府实体使用的频谱与移动宽带服务共享，但在当前的通信系统中，对更多带宽的需求只会增加。此外，虽然这种容量增加的方法可以满足移动宽带流量的增长，但移动性特性（如间歇性连接和位置变化），加上智能设备的激增、廉价的移动数据资费，以及第四代、第五代和即将到来的第六代（即4G、5G和6G）蜂窝网络中普遍存在的四重播放的出现和普及，为实现卓越的端到端网络性能带来了众多现场挑战。因此，现代移动宽带设备的通信系统在处理流量增长方面必须更加智能。

由于庞大的移动宽带流量包含了传统的多重播放服务，如互联网协议电视、IP语音和视频会议，这些服务具有相当众所周知的服务质量要求，因此这种混合移动宽带流量必须在考虑相关运行应用程序服务质量要求的前提下进行处理。此外，现代蜂窝通信系统向5G和6G中全IP范式的演进，为传统服务（如电话）带来了新的挑战，这些服务需要保证最低性能水平。此外，基于云和网络托管服务的采用，对网络性能提出了新的服务质量要求。而且，区分移动用户至关重要；一些统计数据表明，由于所使用服务的性质，不到10%的移动广播用户产生了大部分流量。另一方面，产生移动宽带流量的应用程序的时间使用模式对于应对当今移动互联网流量复杂性的智能蜂窝通信系统至关重要。一个典型的例子是智能手机在社交网络和即时消息应用程序中产生的大量信令流量，这些应用程序在后台间歇性地连接到网络。随着移动游戏的出现，这种情况将进一步加剧，移动游戏不仅会在长时间内产生过多的交互式信令，而且还会显著增加网络中的数据流量。一些著名的游戏服务器在几年前每天可以承载高达数PB的数据，将这些数据转移到智能设备上，将把数据流量推高到前所未有的水平。

鉴于上述关于蜂窝系统中从带宽角度进行过度配置、为满足服务质量要求而对流量和用户进行差异化处理、对回程中的流量进行适当处理以及考虑无线信道条件的讨论，对于提升蜂窝通信生态系统中的体验质量至关重要。在观察到智能设备产生的流量持续增加的情况下，扩展移动宽带服务的容量是必须的，而通过服务质量分类来优化网络效率以最大化资源利用率则是极其期望的。引入高效和动态的流量管理作为资源分配技术，不仅可以提高体验质量，还可以减少用户流失，并为那些努力在其网络中利用此类面向服务质量技术的运营商提供了商业机会。服务质量机制必须从核心网络延伸到无线接入网络，以防止系统任何部分的拥塞。然而，这一努力在当今5G网络中普遍存在的虚拟化和软件无线电的出现下得到了极大的促进。

本书探讨了现代蜂窝通信系统的无线资源分配概念，该概念将在智能的基于软件的调度器中实现，这些调度器在拥塞和对抗环境中运行，并强调服务质量。本书旨在创建一个无线资源分配优化的理论和实践框架，该框架采用比例公平性公式化，以便将基于订阅和流量类型区分以及时间使用变化纳入方程，以满足用户设备上托管的应用程序的服务质量要求，从而提升用户体验质量并降低用户流失率。所设计的新型资源分配操作模式在集中式和分布式架构中实现，保持数学凸性，并具有可在下一代移动设备和基站中实现的可处理的解决方案算法。研究了资源分配技术对用户数量和应用程序使用时间动态的敏感性，并研究了上述集中式和分布式架构的传输开销。

此外，虽然本书提供了对无线资源块分配公式的增强，以使资源分配方法更加务实，它为此类功能增强提供了简单的解决方案算法。此外，通过无线电环境图反映的信道条件的影响被加入到资源分配方法中，使得资源分配过程不仅考虑了流量类型、订阅权重和时间使用变化，而且通过用户及其信道条件的视角来呈现资源分配。信道的影响通过利用不规则地形模型进行筛选，该模型依赖于精确的路径高程，从而将资源分配从理论领域转移到面向现场的环境中，在该环境中，地形条件直接反映用户信道质量，并据此进行资源分配。

Michael Ghorbanzadeh

# 缩略语

- RF: 射频
- TVWS: 电视白频段
- VHF: 甚低频
- UHF: 超高频
- P2P: 点对点
- P2PM: 点对点模式
- APM: 区域预测模式
- ITM: 不规则地形模型
- IP: 互联网协议
- QoS: 服务质量
- QoE: 体验质量
- RAN: 无线接入网
- VPI: 虚拟通路标识符
- QCI: QoS类别标识符
- FDMA: 频分多址
- VCI: 虚拟电路标识符
- WSQM: Web服务质量模型
- BE: 尽力而为
- AF: 确保转发
- EF: 加速转发
- M2MC: 机器对机器通信
- AV: 音视频
- MMSE: 最小均方误差
- OFDM: 正交频分复用
- IoT: 物联网
- CQI: 信道质量指示
- MCS: 调制编码方案
- OPEX: 运营支出
- AP: 接入点
- RB: 资源代理
- PC: 个人计算机
- VM: 虚拟机
- PCI: 外围组件互连
- Mbps: 兆比特每秒
- kbps: 千比特每秒
- s: 秒
- m: 米
- S: 西门子
- deg: 度
- RB: 资源块
- MEC: 多接入边缘计算
- RRE: 无线资源单元
- AMC: 自适应调制编码
- RMM: 速率匹配模块
- NF: 噪声系数
- DSP: 数字信号处理
- SRS: 探测参考信号
- RM: 资源管理
- PUCCH: 物理上行控制信道
- PUSCH: 物理上行共享信道
- REM: 无线环境图
- SNR: 信噪比
- GHz: 吉赫兹
- MHz: 兆赫兹
- kHz: 千赫兹
- DB: 数据库
- dB: 分贝
- dBm: 毫瓦分贝
- dBi: 相对于各向同性天线的分贝
- TX: 发射机
- RX: 接收机
- AGL: 离地高度
- AMSL: 平均海平面以上高度
- kB: 千字节
- WGS: 世界地质调查
- WGS84: 世界地质调查1984
- DEM: 数字高程模型
- NED: 国家高程数据集
- arcs: 弧秒
- USGS: 美国地质调查局
- ITU: 国际电信联盟
- ITU-R: 国际电信联盟无线电通信部门
- ITU-R P: 国际电信联盟无线电通信部门无线电波传播
- DOD: 国防部
- SAS: 频谱接入系统
- PyShp: Python shape-file库
- ESRI: 环境系统研究所
- JSON: JavaScript对象表示法
- SSL: 开放安全套接层
- psutil: 进程和系统工具
- CPU: 中央处理器
- API: 应用程序编程接口
- GB: 吉字节
- LFS: 大文件存储
- EIRP: 有效全向辐射功率
- LCLU: 土地利用土地覆盖
- K: 开尔文
- EB: 艾字节
- MSO: 多系统运营商
- CBRS: 公民宽带无线电服务
- UMTS: 通用移动陆地系统
- 3GPP: 第三代合作伙伴计划
- MNO: 移动网络运营商
- 6G: 第六代
- 5G: 第五代
- 4G: 第四代
- QoS: 服务质量
- QoE: 体验质量
- IPTV: 互联网协议电视
- VoIP: IP语音
- LTE: 长期演进
- LTE-A: LTE-Advanced
- WiMAX: 全球微波接入互操作性
- RAN: 无线接入网
- RSVP: 资源预留协议
- IntServ: 集成服务
- DiffServ: 区分服务
- IPv6: IP版本6
- IPv4: IP版本4
- DSCP: 区分服务代码点
- EF: 加速转发
- AF: 确保转发
- UE: 用户设备
- BS: 基站
- eNB: 演进型节点B
- eNodeB: 演进型节点B
- MS: 移动设备
- VLL: 虚拟租用线路
- AP: 接入点
- AR: 接入路由器
- PHY: 物理层
- MAC: 媒体接入控制
- PAPR: 峰均功率比
- RRB: 无线资源块
- RB: 资源块
- OFDMA: 正交频分多址
- SC-OFDMA: 单载波OFDMA
- FFT: 快速傅里叶变换
- IFFT: 逆快速傅里叶变换
- DPI: 深度包检测
- WSQM: Web服务质量模型
- OSI: 开放系统互连
- TCP: 传输控制协议
- UDP: 用户数据报协议
- RRM: 无线资源管理
- BER: 误比特率
- CAC: 呼叫准入控制
- VCI: 虚拟电路标识符
- ATM: 异步传输模式
- UL: 上行链路
- DL: 下行链路
- FCC: 联邦通信委员会
- NTIA: 国家电信和信息管理局
- PCAST: 总统科技顾问委员会
- NPRM: 拟议规则制定通知
- FNPRM: 最终拟议规则制定通知
- FTP: 文件传输协议
- SMTP: 简单邮件传输协议
- inf: 拐点
- FCFS: 先到先服务
- WFQ: 加权公平队列
- SINR: 信号与干扰加噪声比
- SNR: 信噪比
- BLER: 误块率
- VM: 虚拟机
- HTTP: 超文本传输协议
- EURA: 外部UE资源分配
- IURA: 内部UE资源分配
- MME: 移动性管理实体
- FSPL: 自由空间路径损耗
- ITM: 不规则地形模型
- InH: 室内热点
- UMa: 城市宏蜂窝
- UMi: 城市微蜂窝
- SMa: 郊区宏蜂窝
- EESM: 指数有效SINR映射
- FDD: 频分双工
- TDD: 时分双工
- PRI: 脉冲重复间隔
- TTI: 传输时间间隔
- MIMO: 多输入多输出
- HARQ: 混合自动重传请求
- Hz: 赫兹
- LoS: 视距
- NLoS: 非视距
- km: 公里

# 第1章
通信系统中的服务质量与资源分配

## 1.1 引言

年复一年，移动宽带用户的数量及其产生的数据流量持续增长。爱立信[1]的数据显示，到2019年底，全球每月移动数据总流量约为33艾字节（EB），并预测到2025年将增长五倍，达到每月约164 EB。这反映了全球约60亿人口使用智能手机、笔记本电脑以及各类最新设备所产生的移动数据消耗。根据爱立信[1]的报告，智能手机将继续成为这一数据生成趋势的核心，因为它们产生了当前95%的移动数据流量，且这一份额预计在预测期内直至2025年将持续增长。此外，推出第五代（5G）技术的市场可能会在预测期内推动流量增长，预计5G将承载45%的移动数据流量。再者，爱立信等机构[1–3]认为，基于各国本地市场的动态，移动宽带流量增长在不同国家之间可能存在显著差异。例如，虽然美国的流量增长率在2018年有所下降，但在2019年反弹至先前预测的水平；而中国在2018年观察到了创纪录的高流量增长，印度在同一年则呈现出持续上升的数据增长轨迹。爱立信的报告[1]将移动数据流量增长归因于设备能力的增强、数据密集型流量内容/服务的增加以及经济实惠的数据套餐的普及。

爱立信[1]的结果如图1.1所示。移动宽带流量如此急剧增长的趋势源于移动宽带智能设备的普及，这些设备产生了巨大的流量，给移动网络运营商（MNO）和多系统运营商（MSO）行业带来了严重关切。这些关切催生了对为移动宽带服务分配更多射频（RF）频谱的持续需求。另一方面，RF频谱稀缺且回程容量昂贵。RF频谱的稀缺促使政府采取举措，以非干扰为基础提供共享频谱操作，以进一步满足移动宽带服务的需求。这些举措的例子包括：公民宽带无线电服务（CBRS），作为一个框架，旨在实现移动宽带与联邦舰载和地面雷达以及星载卫星系统之间的共享；电视白频段（TVWS），寻求在移动宽带与甚低频（VHF）和超高频（UHF）电视台之间共享RF频谱；6 GHz频段，旨在创建移动宽带与微波点对点（P2P）链路之间的共享框架；以及5.9 GHz频段，试图促进移动宽带与智能交通公共安全及雷达系统之间的共享。

虽然对更多带宽的需求是一个问题，但移动性要求与智能设备的普及和廉价移动数据资费相结合，再加上四重播放的出现和普及，以及第四代（4G）和5G蜂窝通信网络的广泛部署，在实现令人满意的用户体验、良好的端到端网络性能和运营商盈利收入方面带来了许多挑战[2, 4]。因此，通信系统在处理流量增长方面应比传统蜂窝网络更加智能。由于移动宽带流量的性质多种多样，例如具有已知服务质量（QoS）要求的传统多播放服务，如IP语音（VoIP）、互联网协议（IP）电视（IPTV）和视频会议，因此在处理时应考虑到生成流量的服务的QoS要求。此外，4G和5G全IP范式中蜂窝网络服务的存在，对需要最低性能水平的传统电话服务提出了挑战。

此外，云服务的广泛普及应能通过在云上以可扩展、稳健的方式实现基础设施功能的软件无线电，来应对许多服务质量挑战。例如，利用云软件实现，我们可以轻松区分移动用户；Zokem [5] 的报告指出，不到 10% 的移动宽带用户，其订阅的月度通话时长相对较少，但由于他们使用的服务类型，却产生了绝大部分的流量。这些生成移动宽带流量的应用程序的时变使用模式，应能解释当今移动流量的复杂性。例如，来自社交网络和即时通讯应用的大量智能手机信令流量，这些应用在后台每天多次间歇性地连接网络，这是一个主要挑战。此外，移动游戏应用的出现不仅在长时间内产生过多的交互信令，还增加了流量体积，这是另一个主要挑战；一个例子是 Zynga 服务器每天承载 0.82 拍字节（PB）的数据 [6, 7]。将这些流量完全转移到智能设备上，将使数据流量超出网络规划者所能设想的任何数字。

在移动互联网流量的背景下，上述讨论的一个要点是无线接入网（RAN）出现严重拥塞，以及回程网络成为蜂窝通信系统的瓶颈。RAN 成为瓶颈是因为无线电频谱稀缺，用户的流量分别在上行链路（UL）和下行链路（DL）方向与基站之间传输。这种流量包括消耗带宽的信令尖峰，以及具有各种服务质量要求并包含基于用户对设备关注度的时变动态的应用生成流量。此外，移动宽带流量流汇聚到回程网络，其拥塞因主要由传统网络组成而加剧，这些传统网络可能通过引入过多的延迟、抖动和丢包来对流量的服务质量产生不利影响。这些性能参数应被纳入现代蜂窝系统，以确保回程网络的服务质量，这直接影响应用性能，并提升用户的体验质量（QoE），即他们对蜂窝通信网络端到端性能的感知，这直接关系到用户流失和运营商收入。

最后但同样重要的是，虽然过度配置带宽是解决方案的一部分，但根据服务质量要求区分流量和用户，并妥善处理回程网络流量，对于提升蜂窝通信系统的体验质量至关重要。总而言之，尽管由于智能设备生成的流量不断增加，扩展移动宽带服务的网络容量是必不可少的，但移动网络运营商应通过服务质量处理来优化其网络效率，这能改善网络中的体验质量并有效最大化网络资源利用率。利用高效的动态流量管理和资源分配技术可以改善用户的体验质量，从而减少用户流失；同时，这为运营商努力在其网络中利用与服务质量相关的技术提供了商业案例。在无线接入网和核心网中实现的服务质量机制，必须从核心网延伸到无线接入网，以避免网络任何部分发生拥塞，因为局部的拥塞部分可能会对整体网络性能产生不利影响并降低体验质量。本章的其余部分组织如下。第 1.2 节提供了关于蜂窝通信系统中服务质量当前趋势的信息。第 1.2 节对蜂窝通信网络中服务质量背景下的当前研究进行了文献综述 [7]。第 1.3 节讨论了与蜂窝系统中服务质量相关的各种挑战。第 1.4 节讨论了本书的贡献。最后，第 1.5 节介绍了本书的组织结构和贡献。

## 1.2 蜂窝网络中端到端服务质量的当前趋势

在本节中，我们对蜂窝通信网络中服务质量背景下的当前研究进行了文献综述。特别是，我们关注某些针对全 IP 有线和无线网络的服务质量解决方案。智能设备在蜂窝通信系统中的广泛部署（第 2 章）所带来的挑战，导致了针对无线接入网中服务质量的研究工作激增。此外，长期演进（LTE）[8, 9] 已成为在全球广泛部署的首要 4G 技术。因此，当前许多无线接入网服务质量的研究都是针对 LTE 基础设施量身定制的。此类工作通常关注协议栈的特定层，包括物理层（PHY）、链路层、网络层或应用层。

Piro 等人 [10] 开发了一个链路级服务质量框架。他们的方法使用离散控制理论，在 LTE 网络中为实时多媒体服务创建下行链路方向的最大吞吐量调度器。Marchese 等人 [11] 使用链路层服务质量方法来调整将分配给缓冲区的带宽，以传输异构流量。文献 [12] 的作者提出了一种流量分割方法，以频谱效率、成本和资源过度配置来量化给定体验质量下的服务质量。在他们的工作中，核心网基于深度包检测（DPI）对传入数据包进行分类，并使用 DSCP 标记数据包头。然后，使用队列权重对数据包进行调度。

接下来，Larmo 等人 [13] 关注 LTE 的物理层和链路层设计。他们指出，在上行链路方向部署单载波正交频分多址（SC-OFDMA）[14] 可以改善（降低）LTE 系统中的峰均功率比（PAPR），从而提高小区边缘用户的频谱效率或增加小区半径。作者还提到，利用 LTE 无线资源块（RRB）中的 12 个子载波和 180 kHz 信道会产生非常窄的帧。因此，用户的上行链路数据传输可以根据当前状态下的信道质量进行调度。

接下来，Ali 等人 [15] 提出了一种使用博弈论的调度器。第一级分布式无线资源块在具有不同服务质量要求的类别之间分配；然后，第二级的基于延迟的空中接口调度器满足为 LTE 类别定义的延迟要求。接着，进行了不同服务类别流之间的合作博弈，并使用拉格朗日公式来找到相关的帕累托最优 [16]。基于延迟的调度器会检查每个用户在其各自服务类别中的数据包延迟，并根据当前信道条件在下行链路方向做出调度决策。接下来，文献 [17] 的作者提出了一种基于微观经济学理论中供给函数竞价的数学框架 [18]。他们的方法使用户能够根据其需求机会主义地权衡效率，使得每个用户对较低的服务质量感到满意，同时最大化用户的社会福利。Monghal 等人 [11] 为 LTE 引入了一种解耦的时频正交频分多址（OFDMA）[19] 数据包调度器，以控制用户间的吞吐量公平性。

蜂窝系统中的一些服务质量工作依赖于网络层。例如，Lee [20] 研究了多跳无线网络中基于服务质量的路由，着眼于能源效率。他从能源效率的角度研究了各种路由方法产生的影响。特别是，他证明了他的方法在端到端延迟、吞吐量和能源效率之间存在权衡，并建议在综合考虑延迟、带宽和能源时，最短路径路由是一个很好的候选方案。同样，Ekstrom [21] 调查了第三代合作伙伴计划（3GPP）标准化 [22] 中的流量分离服务质量保障，这最终导致了 LTE 的承载和服务流。接下来，Alasti 等人 [23] 解释了在当时作为两种竞争 4G 技术的全球微波接入互操作性（WiMAX）[24] 和 LTE 中内置的服务质量保障。他们讨论了服务流和承载作为针对网络层的服务质量机制。

然后，文献 [25] 的作者研究了 LTE 回程网络的服务质量，并表明回程网络造成了瓶颈。他建议利用服务质量类别标识符（QCI）-DSCP 以及流量的监管、调度和整形来提供回程网络上的服务质量。另一方面，文献 [26] 的作者从策略管理的角度研究了网络层的服务质量，强调流量和用户区分。此外，他们通过为服务质量生成商业模式来研究运营商收入，并建议采用策略管理方法，该方法首先侧重于减少拥塞，然后针对每个用户甚至每个数据流应用策略。接下来，Li [27] 研究了通用移动通信系统（UMTS）[22] 中的服务质量、流量管理和资源管理，并建议在用户设备和基站（BS）中采用分布式基础设施来为 UMTS 网络提供服务质量。他提出在必要时对用户设备流量进行整形。他还在基站应用流量整形来处理拥塞小区。然后，Gorbil 等人 [28] 提出了一种网络层服务质量解决方案，以支持无线网络中的实时流量。他们利用混合路由协议，通过在源节点进行明智的路径选择，实现对实时流量的服务质量支持。

无线网络要面向大众市场，就必须提高系统效率，因为用户所请求的服务质量（QoS）并不关心资源利用率，这使得QoS成为一个相互冲突的概念。然而，通过跨层设计可以有效地解决QoS问题。在这种情况下，跨层信息将在无线技术协议栈内从高层向低层交换，反之亦然。在开放系统互连（OSI）模型[29]中，非相邻层只能通过中间层进行通信，而跨层方法则有助于在不相邻的层之间交换琐碎信息。一些跨层提案建议设立一个全局协调器[30, 31]，而另一些则推荐以媒体访问控制（MAC）为中心的跨层空中接口，如图1.2所示。全局协调器从各个层收集信息，并将其放置在共享内存中。全局协调器可以位于应用层或MAC层。

在跨层方法中，各层有特定的要求。例如，对于物理层（PHY），应持续估计无线信道，并且信号强度和误码率（BER）估计值应可用，以便在链路层实现调制和编码并选择合适的格式。对于网络层，应考虑移动性，以便链路层在切换阶段对用户进行优先级排序。此外，将IP QoS特性映射到链路层无线资源管理（RRM）至关重要。对于传输层，应修改RRM方法，以适当处理传输控制协议（TCP）与用户数据报协议（UDP）[29]以及广播与组播流量。应用层必须考虑流量类型，并与链路层功能联合监控操作，以提供优先级服务。

值得注意的是，这种方法依赖于协议，如果我们使用异步传输模式（ATM）网络[29]，跨层QoS要求将会有所不同。对于MAC子层，最重要的是带宽分配，这可能成为一个约束，例如在上行链路（UL）方向上由用户共享的卫星链路。MAC子层的另一个例子是在ATM网络的背景下，需要一个包含虚拟路径标识符（VPI）和虚拟电路标识符（VCI）的查找表，以支持各种ATM服务类别的QoS。文献[32]中的作者修改了ATM协议栈，以实现跨层QoS概念。在网络层，呼叫准入控制（CAC）[33]至关重要。CAC算法在呼叫建立期间执行一个过程，以确定是否可以在不违反现有承诺的情况下接受新连接。CAC方法应正确映射到链路层RRM协议。

其他一些研究工作集中在通过机器可理解的语言声明QoS要求。例如，Tournier等人[34]提出了一种基于组件的QoS架构，使用分数组件并考虑主要的QoS概念。此外，Ahmed等人[35]提出了一种针对智能手机的端到端QoS模型，使用本体论。该模型解决了与服务环境、应用服务和用户级别相关的基本QoS属性，并利用了Web服务质量模型（WSQM）——一种基于XML的标准化表达服务与客户之间QoS的方法——来声明QoS分类法。本质上，他们的模型解决了在服务环境中起作用的主要元素（基础设施、服务和用户）及其动态特性，以及将特定领域的QoS纳入建模的可能性。他们开发了本体论，可以制定健壮的QoS描述，将QoS本体的丰富语义与QoS语言的准确性相结合。

在IP网络中提供QoS的方法是通过集成服务（IntServ）[36]和区分服务（DiffServ）[37, 38]。这些方法将调度、路由和整形等QoS机制置于路由器上。IntServ通过使用资源预留协议（RSVP）[39, 40]在路径上的节点中为每个流预留资源，提供端到端的QoS保证。RSVP使用目标IP地址、端口号和传输层协议来标识IP版本4（IPv4）的会话，或使用目标IP地址和流标签来标识IP版本6（IPv6）的会话。因为预留需要一个监管过程，所以QoS代理将策略决策传达给可能执行策略的路由器。RSVP由源自源的路径消息和源自目标的预留消息组成。这种方法的主要优点是提供了极好的保证。不幸的是，IntServ在节点中维护每个流的操作方面存在严重的可扩展性问题。

相比之下，DiffServ是一种相对可扩展的QoS方法；然而，它不能提供任何QoS保证，因为它依赖于通过IP报头的区分代码点（DSCP）字段[41]对数据包进行分类的概念，该字段定义了三个优先级类别：尽力而为（BE）、确保转发（AF）和加速转发（EF）。BE不提供任何保证，其DSCP为000000。AF细分为四个类别，每个类别有三个丢弃优先级值用于队列。EF的DSCP为101110，提供非常小的丢弃概率、延迟和抖动，因此可以被视为虚拟租用线（VLL）。在支持DiffServ的路由器中，EF数据包经历短队列并得到快速服务。尽管如此，DiffServ网络需要在接入路由器中部署访问控制机制，以便只有授权用户才能将此类高优先级数据包注入网络。除了支持QoS的路由器外，QoS代理[42]可以监控网络以管理资源。

## 1.3 网络服务质量挑战

由于现代移动宽带网络对更多数据的需求持续增长，远远超出了为商业无线通信授权的频谱范围，因此迫切需要增加频谱资源。虽然为移动宽带服务分配更多频谱是非常可取的，但当前在非商业领域（如联邦通信）的频谱利用不足鼓励了频谱重用，以满足移动宽带对带宽的需求。这种重用频谱的想法进一步受到下一代移动宽带网络持续带宽需求的推动，这些网络配备了交互式流量密集型游戏和多媒体应用。实现这一想法已由频谱管理机构（如FCC）通过各种措施提出，例如频谱共享和频谱拍卖，旨在为移动通信提供更多资源。另一方面，尽管为移动宽带服务分配更多频谱和重用利用不足的频谱应该能缓解当前通信网络的一些需求，但智能设备变得越来越复杂，使其能够托管各种应用程序以增强广泛的日常任务，这进一步使网络上的流量多样化。这种流量多样性引起了对应用程序性能和用户对网络操作感知的关注，并可能导致非常严格的QoS要求。

鉴于出现的流量多样性和QoS约束，通过频谱拍卖和共享对宽带带宽的过度慷慨增加并不能省去开发复杂的无线电资源分配方法的需要，这些方法应成为智能下一代蜂窝系统的组成部分。拥有一个能够管理时间数据变化及其QoS要求的复杂资源分配方案，可以高效地细粒度分配稀缺宝贵的频谱。此类资源分配方案应考虑广泛的QoS问题。首先，设计的无线电资源分配方法应高效，以使资源不被利用不足和浪费。频谱效率意味着使用频谱，使得无线接入网（RAN）中的所有用户设备（UE）根据其当前流量需求接收所需的资源。另一方面，不应向那些可以使用更少带宽的UE提供额外资源。另一方面，现代移动宽带网络充满了同时运行许多应用程序的智能设备，这些应用程序涵盖广泛的类别，以完成从金融服务到教育课程再到娱乐节目的大量任务。因此，应用程序生成具有各种QoS要求的各种流量类型，这些要求必须得到满足，以便应用程序能够正常运行。例如，应考虑应用程序的延迟容忍度，资源分配方案需要考虑运行应用程序的类型，这些应用程序生成具有严格QoS要求的混合流量。

此外，蜂窝通信系统的动态特性应被纳入考量。UE可能具有高度移动性，从RAN的一个区域移动到另一个区域，这种动态性应包含在无线电资源分配中。现代蜂窝系统中普遍存在的另一种动态性是智能设备上运行应用程序的使用百分比会随时间变化。智能资源分配方案在分配资源时会考虑到这种时间上的使用变化。此外，在当今蜂窝系统中应对用户进行区分，以便对高优先级用户给予优先处理。这些用户包括公共安全响应人员和国家安全/应急准备用户，他们的流量应获得最高优先级。此外，用户与移动网络运营商（MNO）的订阅关系，例如预付费与后付费用户，也具有类似性质。同时，订阅第三方服务（如Netflix）可能会给网络带来沉重负担，因此应将其纳入新型无线资源分配方法中，以确保网络公平性并为运营商创造收入。

虽然此类智能频谱分配方案可以通过对上述问题进行数学建模来推导，但所设计的方法应针对实际蜂窝系统（即4G和5G）中部署的带宽分配单元进行调整。这些蜂窝技术依赖于将频谱离散地分配给用户设备（UE），而纯理论的无线资源分配技术可能缺乏适用于此类技术的实用性。此外，所设计的方法应具有计算效率，因为当前移动互联网流量的规模及其增长，以及移动宽带产生的海量信令流量都在不断增长，无线资源分配方案应在合理的传输开销（或尽可能最小的开销）内分配资源。同时，从系统中用户数量变化和智能设备中应用程序使用百分比变化所引起的变化角度来看，当今网络的时间动态性如何影响无线资源分配性能和信令也很重要。无论其结构包含多少细微差别，过多的信令都可能成为实现资源分配技术的限制因素。

## 1.4 本书重点

由于现代移动宽带网络对更多数据的需求持续增长，远远超出了为商业无线通信许可的频谱范围，因此迫切需要增加为移动宽带分配的频谱资源。尽管为移动宽带服务分配更多频谱是高度可取的，但当前联邦通信对频谱的利用不足使得频谱重用成为满足移动宽带带宽需求的解决方案。这种频谱重用的迷人概念因未来移动宽带网络持续不断的带宽需求而进一步加强，这些网络配备了交互式重度游戏和多媒体应用，可以将数据需求推高到网络规划者无法想象的程度。美国联邦通信委员会（FCC）等频谱管理机构已通过频谱共享和频谱拍卖等措施提出了实现这一想法的方案，旨在为移动通信提供更多资源。

另一方面，虽然为移动宽带服务分配更多频谱片段和重用利用不足的频谱可以在一定程度上缓解当今通信网络对数据的渴求，但网络智能设备向更复杂方向的演进——让它们承载各种应用程序以增强日常任务——进一步多样化了网络上运行的流量类型。这种流量多样性与应用程序的性能和用户对网络运行的感知紧密相关，并可能导致对流量的非常严格的要求，以满足服务质量（QoS）。

鉴于上述流量多样性和QoS约束，即使通过频谱拍卖和共享过度增加移动宽带网络的带宽，也无法消除开发复杂的无线资源分配实体作为智能蜂窝通信系统组成部分的必要性。拥有一个复杂的无线资源分配方案，处理现代通信网络中充斥着智能设备的时间数据需求和QoS要求，可以细化高效分配稀缺宝贵频谱的过程。此类资源分配方案应能够处理广泛的QoS相关问题。首先，所设计的无线资源分配方法在分配可用资源时应具有频谱效率，既不能使资源利用不足，也不能浪费资源。频谱效率要求利用可用频谱的每一小部分，以便无线接入网（RAN）中的所有用户设备（UE）根据其流量需求获得所需资源。另一方面，不应向需要较少带宽的用户设备分配过多的资源。

另一方面，现代移动宽带网络充斥着可以同时运行多个应用程序以增强日常任务的智能设备。这些应用程序涵盖广泛的类别，旨在履行从金融服务到教育课程、行政工作再到娱乐节目的大量职责。因此，应用程序会产生各种具有不同QoS要求的流量类型，为了使应用程序正常运行，必须满足这些要求。例如，应考虑应用程序对网络延迟的容忍度。因此，部署在现代蜂窝通信网络中的资源分配方案应考虑运行应用程序的类型，这些应用程序产生具有严格QoS要求的混合流量，满足这些要求可以提升网络中的用户体验质量（QoE）。此外，在设计无线资源分配方法时，应考虑当今蜂窝通信系统的动态特性。例如，用户设备可能具有高度移动性，从RAN的一个区域移动到另一个区域，这种动态性应被纳入当今蜂窝网络的无线资源分配方法中。

在充斥着智能设备的现代蜂窝通信系统中普遍存在的另一种动态性是智能设备上运行的多个应用程序使用百分比随时间发生的变化。一种智能资源分配方案在向运行其应用程序且使用情况随时间变化的智能设备分配资源时，应考虑到网络中的这种动态性，以便在这种时变系统中高效分配资源。此外，在当今蜂窝通信系统中应对用户进行区分。由于高优先级用户与公共用户在同一蜂窝通信系统中运行，因此应有机制对用户进行差异化处理。这些高优先级用户包括公共安全响应人员和国家安全/应急准备用户，他们的流量应以最高可能的优先级处理。此外，用户可以与移动网络运营商（MNO）有各种订阅关系，例如预付费与后付费用户。此外，订阅第三方服务可能会给网络带来沉重负担（例如，订阅了Netflix的智能设备）。此类与订阅相关的问题应被纳入新型无线资源分配方法中，以确保网络公平性并为运营商创造收入。

虽然此类复杂的频谱分配方案可以通过对所有上述问题进行精确的数学建模来推导，但所设计的资源分配方法应针对当今蜂窝系统（即4G和5G）中部署的带宽分配单元进行调整。这些蜂窝技术依赖于将频谱离散地分配给用户设备（UE），而纯理论的无线资源分配技术可能缺乏适用于此类蜂窝通信技术的能力。此外，任何无线资源分配方案都应具有计算效率。考虑到当前移动互联网流量的规模及其增长，以及移动宽带设备产生的海量信令流量，无线资源分配方案应能够在合理的或尽可能最小的传输开销内分配资源。同时，从系统中用户数量变化和智能设备中应用程序使用百分比变化所引起的变化角度来看，当今网络的时间动态性如何影响无线资源分配性能和信令也很重要。无论其结构包含多少细微差别，过多的信令都可能成为实现资源分配技术的限制因素。

为当今蜂窝系统设计并旨在提供网络QoS的无线资源分配方法需要考虑的另一个问题是适应带宽增加的新颖性，例如频谱共享。根据目前的讨论，政府持有的部分频谱[43-47]已被释放用于移动宽带目的。由于目前释放的大部分频段与雷达系统共享，因此考虑与频段现有用户（例如雷达和卫星）进行频谱共享的新型资源分配方案，从长远来看可以作为智能、面向未来的蜂窝通信网络的一部分。尽管创建复杂的然而，务实的无线资源分配方案，若能考虑流量类型与动态性、用户订阅情况以及频谱共享，将是迈向智能蜂窝通信系统发展的有效一步。此类系统能够满足当前无线网络的数据量需求和应用服务质量要求，但生成的流量可能需要经过核心网络。由于核心网络可能包含传统网络，即使在无线接入网中通过高效的资源管理和分配得到了妥善处理的海量移动宽带数据流量，在未配备复杂资源分配和管理方案的传统核心网络中也可能遭受严重影响。值得注意的是，尽管LTE拥有全IP核心网络，但智能设备生成的流量可能仍需经过传统网络，并且无法在整个回程网络上提供端到端的服务质量保障。

另一方面，移动宽带网络中生成的流量规模持续惊人增长，导致回程网络成为当今蜂窝网络中的一个棘手瓶颈。此外，生成流量的服务质量要求在整个回程网络上得到满足的可能性微乎其微；这严重损害了运行在智能设备上的应用程序的性能，并降低了蜂窝网络中的用户体验质量。这种用户体验的恶化，表现为流量的长时间延迟或过度丢失，最终导致用户流失。最终，现实资源分配中的信道条件至关重要。任何现实的资源分配都必须处理可能使系统在服务质量方面陷入困境的传播问题。因此，现实的资源分配应考虑信道条件。此外，地形对传播的影响也极为重要。因此，为资源分配机制配备地形感知的信道建模，以便区分不同地形条件下的用户并相应地分配资源，才具有实际意义。

## 1.5 本书的高层贡献与组织结构

本书的贡献如下。我们为蜂窝通信系统开发了一种基于比例公平性公式以及混合实时与延迟容忍流量的无线资源分配方案。接着，我们为该无线资源分配方案赋予了用户优先级排序能力，通过应用效用函数考虑其服务质量建模来对应用进行优先级排序的能力，以及考虑系统中用户设备应用使用情况随时间变化的能力。我们证明了所开发的无线资源分配方案是凸的，并且具有可处理的全局解；因此，通过我们的资源分配方案实现的速率分配是最优的。此类证明将混合流量资源分配问题从一个（非确定性多项式时间困难）NP难问题推进到一个可用多项式复杂度求解的问题。此外，我们证明了所开发的方案通过始终分配非零速率来避免用户被丢弃。而且，我们为无线资源分配方案制定了一个集中式架构，并通过用户设备与其各自基站之间的一组消息交换来求解该架构，这确实直接分配了应用速率。我们不仅在真实网络上实现了集中式方法，还将应用资源分配分解为一个更简单的分布式架构，该架构包括网络和设备优化，并提供了解决方案算法，以便在应用程序与其宿主用户设备之间以及用户设备与其各自基站之间交换消息时给出最优速率。此外，我们证明了两种架构在数学上的等价性。同时，我们分析了集中式和分布式方法的传输开销，以及这些方法对系统中用户设备数量或应用使用情况发生的时间动态变化的敏感性。两种方法的影子价格收敛性都经过了数学分析，并开发了一种保证全时收敛的解决方案算法变体。无线资源分配方案还附加了信道建模效应。地形感知的传播建模也被纳入其中，以进一步使信道感知的资源分配更加现实。最后，提供了大规模仿真以观察信道感知资源分配的效果。

本书的组织结构如下。第1章介绍了现代通信系统中的资源分配。第2章讨论了理解本书所需的背景信息。特别地，它探讨了效用函数的概念及其在描述无线网络中流量服务质量方面的作用。第3章提出了资源分配方案并提供了相应的解决方案算法。此外，它在真实网络上实现了第3章提出的集中式资源分配架构，并表明应用该机制提升了网络中的用户体验质量。第4章扩展了第3章的资源分配，重点分析了所提资源分配的流量。它进一步研究了所提架构对用户设备数量和应用使用情况动态变化的敏感性。第5章扩展了所提资源分配框架以考虑信道条件。第6章提出了传播建模，以便用于第5章的信道感知资源分配公式。第7章提供了一个大规模仿真，将第5章的信道感知资源分配与第6章的传播建模相结合。最后，第8章对全书进行了总结。此组织结构总结如下。

## 1 通信系统中的服务质量与资源分配

![](img/94d10ea29e7a82d75694488c1acb2caa_31_0.png)

### 参考文献

1. 移动数据流量展望 爱立信。 https://www.ericsson.com/en/mobility-report/reports/june-2020/mobile-data-traffic-outlook. 访问于 2020年11月10日
2. M. Ghorbanzadeh, A. Abdelhadi, C. Clacy, *拥塞环境中的蜂窝通信系统资源分配与端到端服务质量解决方案（使用MATLAB）* (Springer, Berlin, 2017)
3. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 雷达共存蜂窝网络中的效用比例公平带宽分配，见 *军事通信会议 (MILCOM)*, 2014
4. Y. Chen, M. Ghorbanzadeh, K. Ma, C. Clancy, R. McGwier, 运行时恶意Android应用的隐马尔可夫模型检测，见 *2014年第23届无线与光通信会议 (WOCC)*, 2014
5. G. Intelligence, 智能手机用户在应用上花费的“面对面”时间超过语音通话或网页浏览。技术报告, 2011
6. N. S. Networks, 理解网络中的智能手机行为。白皮书, 2011
7. M. Ghorbanzadeh, 拥塞和对抗环境中蜂窝通信系统的资源分配与端到端服务质量，见 博士论文, Virginia Tech, 2015
8. A. Ghosh, R. Ratasuk, LTE与LTE-A基础。剑桥无线基础系列, 2011
9. M. Ghorbanzadeh, Y. Chen, K. Ma, C. Clancy, R. McGwier, Android应用类别验证的神经网络方法，见 *IEEE计算、网络与通信会议 (ICNC)*, 2013
10. G. Piro, L. Grieco, G. Boggia, P. Camarda, LTE蜂窝网络下行链路中支持服务质量的两级调度算法，见 *无线会议 (EW)*, 2010
11. M. Marchese, M. Mongelli, 延迟约束下无线服务质量映射的参考追踪器带宽控制器。EURASIP J. Wirel. Commun. Netw. (2010)
12. D. Soldani, H.X. Jun, B. Luck, 移动宽带增长策略：流量细分以提升客户体验。*IEEE车辆技术会议 (VTC)*, 2011
13. A. Larmo, M. Lindstrom, M. Meyer, G. Pelletier, J. Torsner, H. Wiemann, LTE链路层设计。IEEE Commun. Mag. **47**(4), 52—59 (2009)
14. C. Ciochini, H. Sari, OFDMA与单载波FDMA综述，见 *无线会议 (EW)*, 2010
15. S. Ali, M. Zeeshan, LTE网络中延迟调度器耦合的博弈论资源分配方案，见 *信息技术前沿 (FIT)*, 2011
16. D. Fudenberg, J. Tirole, *纳什均衡：多重纳什均衡、焦点与帕累托最优* (MIT Press, Cambridge, 1991)
17. P. Ranjan, K. Sokol, H. Pan, 退而求其次——机会移动网络中的服务质量折衷机制，见 *SIGMETRICS性能评估*, 2011
18. R. Johari, J. Tsitsiklis, 参数化供给函数投标：均衡与效率。Oper. Res. **59**(5), 1079-1089 (2011)
19. H. Yin, S. Alamouti, OFDMA：一种宽带无线接入技术，见 *IEEE萨诺夫研讨会*, 2006
20. L. Chung, 多跳无线网络中服务质量路由的能效，见 *IEEE电子/信息技术国际会议 (EIT)*, 2010
21. H. Ekstrom, 3GPP演进分组系统中的服务质量控制。IEEE Commun. Mag. **47**(2), 76–83 (2009)
22. G. T. . V9.0.0, E-UTRA物理层方面的进一步进展，见 *异构无线与有线网络测量*, 2012
23. M. Alasti, B. Neekzad, H. Jie, R. Vannithamby, WiMAX与LTE网络中的服务质量[无线通信专题]。IEEE Commun. Mag. **48**(5), 104–111 (2010)
24. J. Andrews, A. Ghosh, and R. Muhamed, “WiMAX基础：理解宽带无线网络，” Prentice Hall通信工程与新兴技术系列, 2007.
25. B. Mota, 使用VortiQa软件为服务提供商设备提供的无线回程应用中的服务质量，见 *Freescale*, 2010
26. IXIACOM, 移动数据网络中的服务质量（QoS）与策略管理。白皮书, 2010

## 1 通信系统中的服务质量与资源分配

27. F. Li，通用移动通信系统（UMTS）中的服务质量、流量调控与资源管理。博士论文，挪威科技大学，2003年

28. G. Gorbil, I. Korpeoglu，在多跳无线移动网络中支持网络层QoS流量，载于*无线通信与移动计算会议（IWCMC）*，2011年

29. W. Stallings，数据与计算机通信，载于*William Stallings计算机与数据通信著作*，2013年

30. C. Dovrolis, D. Stiliadis, P. Ramanathan，比例区分服务：延迟区分与数据包调度，载于*IEEE/ACM网络汇刊*，2002年

31. A. Sali, A. Widiawan, S. Thilakawardana, R. Tafazolli, B. Evans，卫星网络中组播调度的跨层设计方法，载于*第二届无线通信系统国际研讨会*，2005年

32. E. Lutz, D. Cygan, M. Dippold, F. Dolainsky, W. Papke，陆地移动卫星通信信道——记录、统计与信道模型。IEEE车辆技术汇刊 **40**(2), 375–386 (1991)

33. H. Perros, K. Elsayed，呼叫准入控制方案：综述。IEEE通信杂志 **34**(11), 82–91 (1996)

34. J. Tournier, J. Babau, V. Olive，Qinna，一种基于组件的QoS架构，载于*第八届基于组件的软件工程国际会议论文集*，2005年

35. N. Ahmed, H. Yan，使用神经网络和模拟退火的MPEG视频应用访问控制，载于*工程数学问题*，2004年

36. R. Braden，互联网架构中的集成服务：概述。IETF RFC 1633, 1994

37. S. Blake，区分服务架构。IETF RFC 2475, 1998

38. M. Ghorbanzadeh, Y. Chen, C. Clancy，通过向量量化和隐马尔可夫过程实现的细粒度端到端网络模型，载于*IEEE通信会议（ICC）*，2013年

39. R. Braden，资源预留协议（RSVP）——版本1功能规范。IETF RFC 2205, 1997

40. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy，蜂窝网络中基于效用比例公平的无线资源块分配，载于*IEEE计算、网络与通信国际会议（ICNC）*，2015年

41. K. Nichols，互联网的双位区分服务架构。IETF RFC 2638, 1999

42. K. Nahrstedt，QoS代理，*IEEE多媒体*，1995年

43. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy，3.5 GHz频段雷达带内和带外干扰对LTE宏基站和小基站上行链路的影响，载于*2015年IEEE无线通信与网络会议（WCNC）*，2015年

44. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy，美国3.5 GHz频段雷达带内干扰对宏蜂窝LTE上行链路部署的影响，载于*2015年计算、网络与通信国际会议（ICNC）*，2015年

45. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy，3.5 GHz频段雷达对LTE基站的干扰。物理通信 **20**, 33–47 (2016)

46. H. Shajaiah, M. Ghorbanzadeh, A. Abdelhadi, C. Clancy，基于信道信息的蜂窝网络应用感知资源分配，载于*2019年IEEE无线通信与网络会议（WCNC）* (2019), pp. 1–6

47. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy，蜂窝网络中混合流量的应用感知资源分配。IEEE认知通信与网络汇刊 **3**(2), 226–241 (2017)

# 第2章 效用函数与无线资源分配

## 2.1 引言

无线通信中的射频资源分配已在研究工作中得到广泛研究，采用了线性代数、排队论、机器学习等方法。将基于服务质量的射频资源分配建模为定义流量服务质量要求的效用函数优化，一直是研究工作的主要焦点。理解流量服务质量的效用函数建模和优化理论方法，对于掌握本书的射频资源分配方法至关重要。为此，本章介绍了上述主题的背景信息，以促进对现有材料的理解。此外，本章第2.2节提供了一个简明的文献综述，使读者熟悉射频资源分配方法的要点。在本章中，我们解释以下内容。

- 提供了作为服务质量建模度量的应用效用函数的背景信息。
- 简要回顾了蜂窝通信系统中流行的射频资源分配公式。
- 深入解释了射频资源分配的效用比例公平公式。
- 详细阐述了根据服务质量要求、应用使用随时间的变化以及用户优先级来区分流量的机制。

本章其余部分安排如下。第2.2节阐述了现代蜂窝通信系统中资源分配的文献综述，第2.3节介绍了应用效用函数，第2.4节介绍了常见的比例公平资源分配公式，第2.5节总结了本章。

## 2.2 无线资源分配文献综述

在[1]中的网络效用最大化工作之后，无线资源分配优化研究受到了极大关注，该工作通过效用比例公平最大化来分配用户设备速率，并通过拉格朗日乘数法[2]求解。在此研究之后不久，提出了使用优化对偶性的迭代求解算法[3–5]。这些研究工作的流量特性具有弹性，适用于有线通信系统，并由凹效用函数建模。然而，现代高速无线网络增加了具有非凹应用效用函数的实时应用的使用[6]。例如，VoIP应用效用函数可以表示为一个阶跃函数，在达到最小阈值速率之前和之后，其效用分别为0和100%。另一个例子是具有S形应用效用函数的视频流应用，在其拐点以下/以上的速率处为凸/凹函数。因此，[1, 3]中提出的方法存在以下缺点：（i）这些方法为凹效用函数找到最优解，但不适用于现代网络中日益常见的非弹性流量；（ii）它们不优先处理具有严格服务质量要求的实时应用；（iii）它们没有关注应用使用随时间的变化动态；（iv）它们无法优先处理从业务和/或安全角度来看可能至关重要的用户。

接下来，[7, 8]中的作者引入了使用凹和S形应用效用函数的分布式资源分配算法，但尽管近似最优解，这些方法可能会丢弃用户设备以最大化系统效用；因此，它无法保证最低服务质量。[9–11]中的作者提出了一种用于无线通信系统的效用比例公平资源分配，将其建模为凸优化问题，分别使用对数和S形效用函数来建模延迟容忍和实时应用。虽然他们的方法优先处理实时应用而非延迟容忍应用，但未考虑应用状态、用户设备优先级处理以及现在常见的混合流量。

[12, 13]和[14–16]中的作者提出了类似的具有用户设备优先级的多载波最优资源分配，但未考虑应用使用随时间的变化或用户设备数量。在[17]中，作者使用非凸优化来最大化包含对数和S形应用效用函数的资源分配系统效用。使用分布式过程在零对偶间隙下获得分配速率，但该算法在正对偶间隙下无法收敛，导致采用启发式方法以确保网络稳定性。在[18]中，作者考虑了对数和S形应用效用函数的加权聚合，通过最小均方误差（MMSE）度量在用户设备内近似为最近的凹效用函数。近似应用效用函数通过[1]中传统分布式资源分配方法的变体来解决速率分配优化问题，使得速率分配估计最优解。这项工作由Shajaiah等人[19, 20]扩展到允许多载波网络。

在类似的工作[21–23]中，作者使用效用比例公平优化，在与雷达系统[24–27]共存的蜂窝频谱共享生态系统中分配最优用户设备速率，提出了正交频分复用（OFDM）系统中的子载波级分配，并利用网络延迟模型[28–30]进行子载波分配。[31, 32]的作者为共享通信网络单路径的混合流量开发了效用最大最小公平资源分配。类似地，[33–35]通过效用最大最小公式提出了具有高信干噪比（SINR）系统的效用比例公平优化，与比例公平方法[36–39]形成对比，并给出了消除网络振荡的闭式解。然而，这些方法在分配速率时没有关注流量类型或用户优先级[40–42]创建了效用比例公平资源块分配，将其作为整数优化问题，首先获得连续最优速率，然后使用边界映射技术提取一组等效于最优连续速率的资源块。

Bjornson广泛撰写了关于无线资源分配的文章[43–51]，[8, 52–61, 61–63]中提出了许多理论贡献。最后，[64]提出了蜂窝网络中的上下文感知资源分配，但未考虑应用使用百分比的时间变化、系统中的用户设备数量或用户优先级。

## 2.3 应用效用函数

应用效用函数用于建模系统的特征属性，例如服务质量（QoS），如文献[28, 65–69]所示；这些研究利用效用函数对功率分配的调制方案进行建模。它们还可用于传感器，以实现最优的机器对机器通信（M2MC）[70–75]。对于现代蜂窝网络，智能设备上的应用具有QoS要求，其满足程度可以通过应用效用函数来表示，该函数显示了满足QoS百分比的可行速率。传统应用，如文件传输协议（FTP）和简单邮件传输协议（SMTP），是延迟容忍型的，其流量具有弹性，能够适应拥塞和网络延迟[21, 40, 76–80]。直观地说，应用分配的速率越大，应用效用函数的QoS满意度就越高。

延迟容忍型应用弹性流量的QoS满意度应用效用函数建模如图2.1所示，其中观察到随着分配速率的增加，应用效用函数的值略有增加。另一个观察是，图2.1中的对数应用效用函数是凸的。这一特性对于后续本章将看到的资源分配的简便求解至关重要。另一方面，电话和视频会议等应用产生的是非弹性流量，需要最低的QoS要求速率。这类应用如果无法满足特定延迟界限所需的最低数据速率，其性能就会很差，被称为实时应用。它们在达到可接受性能之前要求最低吞吐量，其应用效用函数如图2.1所示，该图描绘了在满足最低速率后，性能满意度几乎保持不变，而当吞吐量降至满足所需延迟界限所需的最低速率以下时，性能会骤降至零。虽然音频和视频（AV）应用具有严格的QoS要求，但它们对偶尔的延迟/丢包具有一定的容忍度。因此，当应用速率低于该流量的固有数据生成速率时，QoS性能会严重下降，从而导致软实时应用。对于这些应用效用函数，在满足最低速率后，性能满意度百分比主要保持不变，而当应用分配速率低于满足延迟界限所需的值时，性能满意度会骤降至接近零。与硬实时应用相比，延迟自适应实时应用的性能下降不如图2.1所示的硬实时应用剧烈，该图显示应用效用函数的形状在最低速率前后分别为凸和凹。此后，除非明确说明，本书将应用性能满意度视为速率的函数，称为应用效用函数，记为 $U(r)$，其中 $r$ 为分配速率。应用效用函数的主要性质是 $U(0) = 0$ 且 $U(r)$ 是 $r$ 的增函数，$U(r)$ 在 $r$ 上二阶可微，且 $U(r)$ 有上界[6, 81–85]。

第一个陈述意味着应用效用函数的连续性，这是预期的，因为它们代表应用性能满意度。第二和第三个陈述揭示了速率越大，QoS满意度越高，并表明应用效用函数是连续且有界的。混合流量包含来自实时和延迟容忍型应用的非弹性和弹性流量流，其QoS分别由公式（2.2）和（2.1）给出的S形和对数效用函数建模[7, 86]。

$$U(r) = c \left( \frac{1}{1 + e^{-a(r-b)}} - d \right)$$

其中，$c = \frac{1+e^{ab}}{e^{ab}}$ 且 $d = \frac{1}{1+e^{ab}}$。可以验证 $\lim_{r \to \infty} U(r) = 1$ 且 $U(0) = 0$，其中第一个等式表示无限资源分配导致100%满意度，第二个等式是前述应用效用函数的重复。此外，可以很容易地推导出公式（2.1）中应用效用函数的拐点位于 $r = r^{\text{inf}} = b$，其中上标“inf”是“拐点”的缩写。这个拐点可以通过对 $U(r)$ 关于 $r$ 求二阶导数并令二阶导数等于零来求得，即 $\frac{\partial^2 U}{\partial r^2} = 0 \rightarrow r = b$。这里，$r^{\text{max}}$ 是应用QoS完全满足时的最大速率（$U(r^{\max}) = 100\%$），$k$ 是应用效用函数随速率 $r$ 增加而增加的参数。归一化对数函数的拐点出现在 $r = r^{\inf} = 0$。

$$U(r) = \frac{\log(1 + kr)}{\log(1 + kr^{\max})}$$

S形应用效用函数在分配速率超过拐点后获得较小的QoS满意度，而对数效用函数即使在速率小幅增加时也能享受一定的QoS满足度，这些事实使得S形和对数应用效用函数分别成为实时和延迟容忍型流量QoS满意度的代表性模型。与此相关的数学分析在文献[7, 33, 87, 88]中有更详细的阐述。考虑6个用户设备（UE），每个设备同时运行一个延迟容忍型和一个实时应用，分别由对数和S形应用效用函数建模，其中S形效用参数 $a = 5$ 和 $b = 10$ 在速率 $r = 5$ 处近似一个阶跃函数，参数 $a = 3$ 和 $b = 15$ 是拐点在速率 $r = 15$ 处的实时应用的近似，参数 $a = 1$ 和 $b = 25$ 是拐点在 $r = 25$ 处的实时应用的估计，而 $r^{\max} = 100$ 且具有不同 $k_i$ 参数的对数效用函数代表延迟容忍型应用。应用效用函数的绘图如图2.1所示，该图证实了效用函数是递增的且在零速率处值为零。参数总结在表2.1中。

### 表2.1 应用效用参数

| 应用效用参数 | |
|---|---|
| UE1 App1, App2 | S形 $a = 5$, $b = 5$, 对数 $k = 15$, $r^{\max} = 100$ |
| UE2 App1, App2 | S形 $a = 4$, $b = 10$, 对数 $k = 12$, $r^{\max} = 100$ |
| UE3 App1, App2 | S形 $a = 3$, $b = 15$, 对数 $k = 9$, $r^{\max} = 100$ |
| UE4 App1, App2 | S形 $a = 2$, $b = 20$, 对数 $k = 6$, $r^{\max} = 100$ |
| UE5 App1, App2 | S形 $a = 1$, $b = 25$, 对数 $k = 3$, $r^{\max} = 100$ |
| UE6 App1, App2 | S形 $a = 0.5$, $b = 30$, 对数 $k = 1$, $r^{\max} = 100$ |

### 2.3.1 应用效用函数MATLAB代码

以下代码创建并绘制了图2.1所示的应用效用函数。代码第1-12行根据表2.1初始化应用效用函数参数，需要MATLAB符号工具箱。如果读者无法访问该工具箱，可以在代码中将x声明为向量，例如 $x = 0.1 : 1000$；并删除“syms x”。

```
1  %创建应用效用函数
2  syms x
3  k = 15;
4  a = 1;
5  b = 25;
6  c = (1 + exp(a .* b)) ./ (exp(a .* b));
7  d = 1 ./ (1 + exp(a .*b));
8  for i = 1: length(a)
9      % S形效用函数
10     y(i) = c(i).*(1./(1+exp(-a(i).*(x-b(i))))-d(i));
11     % 对数效用函数
12     y2(i) = log(k(i).*x+1)./(log(k(i).*100+1));
13     m(i) = exp(-a(i).*(x-b(i)));
14     dy_log(i) = k(i)./((1+k(i).*x).*log(1+k(i).*x));
15 end
16 %绘制应用效用函数
17 yy(1) = 0;
18 yy2(1) = 0;
19 for j = 2:1: 1000
20     x0(j) = 0.1 * j ;
21     yy(j) = subs(y(i),x0(j));
22     yy2(j) = subs(y2(i),x0(j));
23 end
24 plot(x0,yy,x0,yy2);
25 legend('S形', '对数');
```

## 2.4 比例公平性与Frank Kelly算法

数学文献中已经提出了多种与应用效用函数用于资源分配相关的公式，这些公式也包含了上述资源分配公式的多种解决方案，其中最大最小[89–96]和比例公平性公式[97]因其产生最优和/或高效解[98–100]而受到关注。此外，文献[18, 101, 102]的作者定义了帕累托无效、帕累托最优和不可行解的概念。第三个术语表示在可用资源和网络需求的视角下，速率分配是不可行的。然而，文献[18]将帕累托无效解定义为不分配资源的速率分配；它进一步将帕累托最优定义为分配所有可用资源。本书的本章和下一章将利用导致帕累托最优解的公式。

如果一个可行的资源分配在最大化整体系统效用的同时，为需要资源的各个系统实体提供最小服务，则该分配是比例公平的[67]。这种比例公平的资源分配通过为每个实体分配与其资源需求成反比的速率来实现[103, 104]。对于应用效用函数 $U_i(r_i)$，其中 $r_i$ 是分配给第 $i$ 个UE的速率，比例公平性公式可以写为公式（2.3）。应用

第2.3节中效用函数的性质包括 $U_i(r_i = 0) = 0$，这使得系统效用（$\prod_{i=1}^N U_i(r_i)$）归零；因此，在此公式下，没有用户设备（UE）会被分配零速率。文献中已提出多种解决比例公平优化问题的方法，例如加权公平队列（WFQ）[105–107] 和 Frank Kelly 算法 [1]。后者是一种迭代算法，允许用户设备竞标资源，直至算法达到最优速率分配和影子价格（即每数据比特消耗的资源数）[1]。另一方面，比例公平资源分配可以通过将影子价格的倒数设置为 WFQ 所用的权重来获得。在本章及下一章中，我们将采用一种比例公平资源分配公式，并在此基础上逐步扩展，以纳入用户设备优先级和应用时间使用情况。

$r_i = argmax_{r_i} \prod_{i=1}^N U_i(r_i)$ (2.3)

Frank Kelly 算法是实现比例公平资源分配的开创性工作，首次发表于文献 [1]，该文献证明了比例公平资源分配公式的帕累托最优解。Frank Kelly 算法首先由用户设备向资源分配实体发送其出价 $w_i$，该实体计算一个影子价格，定义为所有出价之和除以资源分配实体可用的总资源 $R$，即 $p = \frac{\sum_{i=1}^N w_i}{R}$。出价与影子价格的比率 $r_i = \frac{w_i}{p}$ 决定了分配的速率。接下来，用户设备通过求解 $r_{i,\text{opt}} = \arg \max_{r_i} (U_i(r_i) - p r_i)$ 来评估分配的速率是否最优，如果 $r_i \neq r_{i,\text{opt}}$，则它们会发送新的出价 $w_i = r_{i,\text{opt}} p$ 给资源分配实体。该过程通过将应用效用函数的导数等于影子价格 $\frac{\partial U_i}{\partial r_i} |_{r_i=r_{i,\text{opt}}} = p$ [1, 18] 来迭代直至收敛。整个过程总结在算法1中。在本章及后续章节中，我们将采用一种基于 Frank Kelly 算法的方法来解决比例公平资源分配公式。接下来，第2.2节将简要综述无线资源分配的相关文献。

## 2.5 章节总结

本章介绍了应用效用函数的概念，分别通过对数效用函数和S型效用函数来建模延迟容忍型和实时应用的QoS需求。本章解释了最大最小公平和比例公平优化作为资源分配的常见方法，并针对延迟容忍型和实时应用（分别数学建模为对数和S型应用效用函数），提出了一种面向QoS的效用比例公平资源分配方法。

### 算法1 Frank Kelly 算法

```
向资源分配实体发送初始出价 $w_i(n=1)$。
循环
    计算影子价格 $p(n) = \frac{\sum_{i=1}^N w_n}{R}$。
    从资源分配实体接收影子价格 $p(n)$。
    计算分配速率 $r_i = \frac{w_i(n)}{p(n)}$。
    求解 $r_{i,\text{opt}} = \arg \max_{r_i} \left( U_i(r_i) - p(n)r_i \right)$。
    如果 $r_i \neq r_{i,\text{opt}}$ 则
        计算 $w_i = r_{i,\text{opt}} p$。
        向资源分配实体发送新出价 $w_i(n)$。
    结束如果
结束循环
```

### 参考文献

1.  F. Kelly, A. Maulloo, D. Tan, Rate control in communication networks: shadow prices, proportional fairness and stability. J. Oper. Res. Soc. **49**(3), 237–252 (1998)
2.  S. Boyd, L. Vandenberghe, *Introduction to Convex Optimization with Engineering Applications* (Cambridge University Press, Cambridge, 2004)
3.  S. Low, D. Lapsley, Optimization flow control, I: basic algorithm and convergence. IEEE/ACM Trans. Netw. **7**(6), 861–874 (1999)
4.  P. de Kerret, D. Gesbert, The multiplexing gain of the network MIMO channel with distributed CSI, in *2011 IEEE International Symposium on Information Theory Proceedings* (IEEE, Piscataway, 2011)
5.  M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, A utility proportional fairness resource allocation in spectrally radar-coexistent cellular networks, in *Military Communications Conference (MILCOM)*, 2014
6.  S. Shenker, Fundamental design issues for the future Internet. IEEE J. Sel. Areas Commun. **13**(7), 1176–1188 (1995)
7.  J. Lee, R. Mazumdar, N. Shroff, Downlink power allocation for multi-class wireless systems. IEEE/ACM Trans. Netw. **13**(4), 854–867 (2005)
8.  H. Shajaiah, A. Abdelhadi, C. Clancy, Spectrum sharing approach between radar and communication systems and its impact on radar's detectable target parameters, in *2015 IEEE 81st Vehicular Technology Conference (VTC Spring)* (2015), pp. 1–6
9.  A. Abdelhadi, C. Clancy, A utility proportional fairness approach for resource allocation in 4G-LTE, in *IEEE International Conference on Computing, Networking, and Communications (ICNC), CNC Workshop*, 2014
10. A. Abdelhadi, C. Clancy, A robust optimal rate allocation algorithm and pricing policy for hybrid traffic in 4G-LTE, in *IEEE International Symposium on Personal, Indoor, and Mobile Radio Communications (PIMRC)*, 2013
11. A. Abdelhadi, C. Clancy, J. Mitola, A resource allocation algorithm for users with multiple applications in 4G-LTE, in *ACM Workshop on Cognitive Radio Architectures for Broadband (MobiCom Workshop CRAB)*, 2013
12. M. Han, T. Yu, J. Kim, K. Kwak, S. Lee, S. Han, D. Hong, OFDM channel estimation with jammed pilot detector under narrow-band jamming. IEEE Trans. Veh. Technol. **57**(3), 1934–1939 (2008)
13. M. Ghorbanzadeh, A. Abdelhadi, T. Clancy, A utility proportional fairness approach for resource block allocation in cellular networks, in *IEEE International Conference on Computing, Networking and Communications (ICNC)*, 2015
14. H. Shajaiah, A. Abdelhadi, C. Clancy, Multi-application resource allocation with users discrimination in cellular networks, in *IEEE International Symposium on Personal, Indoor and Mobile Radio Communications*, 2014
15. Y. Yu, A jamming scheme based on pilot assisted channel estimation of OFDM. J. Electron. Inf. Warfare Technol. (2008)
16. A. Khawar, A. Abdel-Hadi, T.C. Clancy, MIMO radar waveform design for coexistence with cellular systems, in *IEEE International Symposium on Dynamic Spectrum Access Networks: SSPARC Workshop (IEEE DySPAN 2014—SSPARC Workshop)*, 2014
17. G. Tychogiorgos, A. Gkelias, K. Leung, A new distributed optimization framework for hybrid ad-hoc networks, in *GLOBECOM Workshops*, 2011
18. R. Kurrle, Resource allocation for smart phones in 4G-LTE advanced carrier aggregation. Master Thesis, Virginia Tech, 2012
19. H. Shajaiah, A. Abdelhadi, C. Clancy, Spectrum sharing between public safety and commercial users in 4G-LTE, in *IEEE International Conference on Computing, Networking and Communications (ICNC)*, 2014
20. H. Shajaiah, A. Abdelhadi, C. Clancy, Utility proportional fairness resource allocation with carrier aggregation in 4G-LTE, in *IEEE Military Communications Conference (MILCOM)*, 2013
21. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, A utility proportional fairness bandwidth allocation in radar-coexistent cellular networks, in *Military Communications Conference (MILCOM)*, 2014
22. A. Khawar, A. Abdel-Hadi, T.C. Clancy, Spectrum sharing between S-band radar and LTE cellular system: a spatial approach, in *2014 IEEE International Symposium on Dynamic Spectrum Access Networks: SSPARC Workshop (IEEE DySPAN 2014—SSPARC Workshop)*, 2014
23. M. Ghorbanzadeh, A. Abdelhadi, A. Amanna, J. Dwyer, T. Clancy, Implementing an optimal rate allocation tuned to the user quality of experience, in *2015 International Conference on Computing, Networking and Communications (ICNC)* (2015), pp. 292–297
24. T. Jiang, L. Song, Y. Zhang, Orthogonal frequency division multiple access fundamentals and applications. Auerbach Publications, 2010
25. M. Dohler, R. Heath, A. Lozano, C. Papadias, R. Valenzuela, Is the PHY layer dead? IEEE Commun. Mag. **49**(4), 159–165 (2011)
26. Y. Eldar, N. Merhav, A competitive minimax approach to robust estimation of random parameters. IEEE Trans. Signal Process. **52**(7), 1931–1946 (2004)
27. K. Eriksson, S. Shi, N. Vucic, M. Schubert, E. Larsson, Globally optimal resource allocation for achieving maximum weighted sum rate, in *IEEE Global Communications Conference*, 2010
28. M. Ghorbanzadeh, Y. Chen, C. Clancy, Fine-grained end-to-end network model via vector quantization and hidden Markov processes, in *IEEE Conference on Communications (ICC)*, 2013
29. P. de Kerret, D. Gesbert, Towards optimal CSI allocation in multicell MIMO channels, in *Proceedings of IEEE International Conference on Communications*, 2012
30. H. Shajaiah, A. Abdelhadi, T.C. Clancy, A price selective centralized algorithm for resource allocation with carrier aggregation in LTE cellular networks, in *2015 IEEE Wireless Communications and Networking Conference (WCNC)* (IEEE, Piscataway, 2015), pp. 813–818
31. T. Harks, Utility proportional fair bandwidth allocation: an optimization oriented approach, in *QoS-IP*, 2005
32. A. Abdelhadi, C. Clancy, Context-aware resource allocation in cellular networks (2014). arXiv preprint arXiv:1406.1910
33. G. Tychogiorgos, A. Gkelias, K. Leung, Utility proportional fairness in wireless networks, in *IEEE International Symposium on Personal, Indoor, and Mobile Radio Communications (PIMRC)*, 2012
34. R. Etkin, A. Parekh, D. Tse, Spectrum sharing for unlicensed bands. IEEE J. Sel. Areas Commun. **25**(3), 517–528 (2007)

### 参考文献

35. R. Etkin, D. Tse, and H. Wang, “高斯干扰信道容量至一比特以内”，发表于 *IEEE Transactions on Information Theory*, 2008.

36. T. Nandagopal, T. Kim, X. Gao, V. Bharghavan, 在无线分组网络中实现MAC层公平性，发表于 *Proceedings of the 6th annual International Conference on Mobile Computing and Networking (MobiCom)*, 2000.

37. P. Dighe, R. Mallik, S. Jamuar, 瑞利衰落中收发分集分析。IEEE Trans. Commun. **51**(4), 694–703 (2003).

38. P. Dighe, R. Mallik, S. Jamuar, 关于基于贪婪用户选择的下行波束成形：性能分析与一种简单新算法。IEEE Trans. Signal Process. **53**(10), 3857–3868 (2005).

39. M. Ghorbanzadeh, A. Abdelhadi, T. Clancy, 雷达共存蜂窝网络中的效用比例公平带宽分配，发表于 *Military Communications Conference (MILCOM)*, 2014.

40. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 蜂窝网络中的效用比例公平无线资源块分配，发表于 *IEEE International Conference on Computing, Networking and Communications (ICNC)*, 2015.

41. T. Erpek, A. Abdelhadi, C. Clancy, LTE中一种最优的应用感知资源块调度，发表于 *IEEE International Conference on Computing, Networking and Communications (ICNC) (Workshop CCS)*, 2015.

42. A. Abdelhadi, C. Clancy, 4G-LTE中联合载波聚合的最优资源分配，发表于 *2015 International Conference on Computing, Networking and Communications (ICNC)* (2015), pp. 138–142.

43. E. Bjornson, 多天线蜂窝通信：信道估计、反馈与资源分配，博士论文，KTH皇家理工学院, 2011.

44. E. Bjornson, M. Bengtsson, B. Ottersten, 多用户MIMO系统中的接收合并与多流复用，发表于 *Proceedings of IEEE Swedish-Communication Technologies Workshop*, 2001.

45. E. Bjornson, M. Bengtsson, B. Ottersten, 具有简单接收机的多小区MIMO性能区域的帕累托表征，发表于 *IEEE Transactions on Signal Processing*, 2012.

46. E. Bjornson, M. Bengtsson, B. Ottersten, 协调多小区系统中最优鲁棒波束成形的计算框架，发表于 *Proceedings of IEEE Computational Advance in Multi-Sensor Adaptive Processing*, 2011.

47. E. Bjornson, M. Bengtsson, B. Ottersten, 协调多小区OFDMA传输的最优性、分布式策略与基于测量的评估，发表于 *IEEE Transactions on Signal Processing*, 2011.

48. E. Bjornson, B. Ottersten, 任意相关莱斯MIMO信道中具有莱斯扰动的基于训练的估计框架。IEEE Trans. Signal Process. **58**(3), 1807–1820 (2009).

49. E. Bjornson, R. Zakhour, D. Gesbert, B. Ottersten, 协作多小区预编码：速率区域表征与具有瞬时和统计CSI的分布式策略。IEEE Trans. Signal Process. **58**(8), 4298–4310 (2010).

50. E. Bjornson, R. Zakhour, D. Gesbert, B. Ottersten, 具有收发机损伤的多小区下行链路中最优协调波束成形，发表于 *IEEE Global Communication Conference*, 2012.

51. E. Bjornson, R. Zakhour, D. Gesbert, B. Ottersten, 干扰耦合无线系统中凸与凹资源分配问题的表征。IEEE Trans. Signal Process. **59**(5), 2382–2394 (2011).

52. H. Boche, M. Schubert, 上行与下行波束成形的一般对偶理论，发表于 *IEEE Vehicular Technology Conference*, 2002.

53. H. Boche, M. Schubert, 对数凸干扰函数的演算。IEEE Trans. Inf. Theory **54**(12), 5469–5490 (2008).

54. F. Bock, B. Ebstein, 通过线性规划分配发射功率。IEEE Trans. Electromagn. Compat. **6**(2), 36–44 (1964).

55. D. Cai, T. Quek, C. Tan, S. Low, 最大最小SINR协调多点下行传输-对偶性与算法。IEEE Trans. Signal Process. **60**(10), 5384–5395 (2012).

56. G. Caire, N. Jindal, M. Kobayashi, N. Ravindran, 具有下行训练和信道状态反馈的多用户MIMO可达速率。IEEE Trans. Inf. Theory, **56**(6), 2845–2866 (2010).

57. G. Caire, S. Ramprashad, H. Papadopoulos, 重新思考网络MIMO：CSIT的成本、性能分析与架构比较，发表于 *IEEE Transactions on Information Theory*, 2010.

58. G. Caire, S. Shamai, 关于多天线高斯广播信道的可达吞吐量，发表于 *IEEE Transactions on Information Theory*, 2003.

59. I. Csiszar, J. Korner, 具有机密消息的广播信道，发表于 *IEEE Transactions on Information Theory*, 1978.

60. H. Dahrouj, W. Yu, 多小区多天线无线系统的协调波束成形。IEEE Trans. Wirel. Commun. **9**(5), 1748–1759 (2010).

61. D. Dardari, V. Tralli, A. Vaccari, OFDM系统中非线性失真效应的理论表征。IEEE Trans. Commun. **48**(10), 1755–1764 (2000).

62. K. Fan, 极小极大定理，发表于 *Proceedings of National Academic Society*, 1953.

63. C. Farsakh, J. Nossek, SDMA移动无线电系统中的信道分配与下行波束成形，发表于 *IEEE International Symposium on Personal, Indoor and Mobile Radio Communications*, 1995.

64. A. Abdelhadi, C. Clancy, 蜂窝网络中的上下文感知资源分配 (2014). arXiv preprint arXiv:1406.1910.

65. Z. Kbah, A. Abdelhadi, 具有随机参数的应用在蜂窝系统中的资源分配，发表于 *2016 International Conference on Computing, Networking and Communications (ICNC)* (IEEE, Piscataway, 2016), pp. 1–5.

66. A. Abdel-Hadi, J. Michel, A. Gerstlauer, S. Vishwanath, AAV网络中视频传输的实时优化，发表于 *2011 IEEE Vehicular Technology Conference (VTC Fall)* (2011), pp. 1–5.

67. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, *拥塞环境中的蜂窝通信系统资源分配与端到端服务质量解决方案及MATLAB实现* (Springer, Berlin, 2017).

68. M. Ghorbanzadeh, 拥塞和对抗环境中蜂窝通信系统的资源分配与端到端服务质量。博士论文, 弗吉尼亚理工大学, 2015.

69. M. Ghorbanzadeh, Y. Chen, K. Ma, C. Clancy, R. McGwier, 一种用于Android应用分类验证的神经网络方法，发表于 *IEEE Conference on Computing, Networking, and Communications (ICNC)*, 2013.

70. A. Kumar, A. Abdelhadi, T.C. Clancy, 异构M2M上行链路的延迟最优MAC和分组调度器 (2016). arXiv preprint arXiv:1606.06692.

71. E. Hossain, Z. Han, H.V. Poor, *智能电网通信与网络* (Cambridge University Press, Cambridge, 2012).

72. A. Kumar, A. Abdelhadi, T.C. Clancy, 通用M2M上行链路的在线延迟最优迭代多类调度器，投稿中.

73. A. Gotsis, A. Lioumpas, A. Alexiou, LTE上机器类型通信分组调度的演进：算法设计与性能分析，发表于 *IEEE GLOBECOM Workshop* (2012), pp. 1620–1625.

74. A. Kumar, A. Abdelhadi, T.C. Clancy, M2M上行链路的延迟最优分组调度器，发表于 *IEEE MILCOM*, 2016.

75. J.J. Nielsen, G.C. Madueno, N.K. Pratas, R.B. Sørensen, C. Stefanovic, P. Popovski, 无线蜂窝技术能为即将到来的智能计量流量做些什么？IEEE Commun. Mag. **53**, 41–47 (2015).

76. V. Annapureddy, V. Veeravalli, 低干扰机制下MIMO干扰信道的和容量。IEEE Trans. Inf. Theory **57**(5), 2565–2581 (2011).

77. A. Abdelhadi, T. Clancy, 蜂窝网络中具有频率复用的最优资源分配 (2015).

78. Y. Chen, M. Ghorbanzadeh, K. Ma, C. Clancy, R. McGwier, 运行时恶意Android应用的隐马尔可夫模型检测，发表于 *2014 23rd Wireless and Optical Communication Conference (WOCC)*, 2014.

79. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 3.5 GHz频段雷达带内和带外干扰对LTE宏基站和小基站上行链路的影响，发表于 *2015 IEEE Wireless Communications and Networking Conference (WCNC)*, 2015.

80. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 美国3.5 GHz频段雷达带内干扰对宏蜂窝LTE上行链路部署的影响，发表于 *2015 International Conference on Computing, Networking and Communications (ICNC)*, 2015.

81. A. Abdel-Hadi, S. Vishwanath, 关于多跳系统中的多播干扰对齐，发表于 *IEEE Information Theory Workshop 2010 (ITW 2010)*, 2010.

82. J. Jose, A. Abdel-Hadi, P. Gupta, S. Vishwanath, 关于移动性对无线网络多播容量的影响，发表于 *2010 Proceedings IEEE INFOCOM* (2010), pp. 1–5.

83. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 3.5 GHz频段雷达对LTE基站的干扰，发表于 *Phys. Commun. 20*, 33–47 (2016).

84. H. Shajaiah, M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 基于信道信息的蜂窝网络应用感知资源分配，发表于 *2019 IEEE Wireless Communications and Networking Conference (WCNC)* (2019), pp. 1–6.

85. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 蜂窝网络中混合流量的应用感知资源分配。IEEE Trans. Cogn. Commun. Netw. **3**(2), 226–241 (2017).

86. Y. Wang, A. Abdelhadi, 针对具有不同调制方式的蜂窝用户的基于QoS的功率分配 (2015). abs/1507.07141.

87. Y. Wang, A. Abdelhadi, 具有不同调制方式的LTE用户的最优功率分配 (2015). abs/1507.07159.

88. A. Abdelhadi, A. Khawar, T.C. Clancy, 蜂窝网络中的最优下行功率分配 (2014). abs/1405.6440.

89. M. Li, Z. Chen, Y. Tan, 一种用于多用户MIMO-OFDM系统可扩展视频传输的最大最小资源分配方法，发表于 *IEEE International Symposium on Circuits and Systems (ISCAS)*, 2011.

90. A. Khawar, A. Abdelhadi, T.C. Clancy, 船载MIMO雷达与MIMO蜂窝系统之间的信道建模 (2015). abs/1504.04325.

91. R.M.J.-W. Lee, N.B. Mandayam, 一种基于效用的多类无线系统方法。IEEE/ACM Trans. Netw. **13**, 854–867 (2015).

92. S. Ahmed, J.S. Thompson, B. Mulgrew, Y. Petillot, MIMO雷达的恒包络波形设计，发表于 *International Conference on Acoustics, Speech, and Signal Processing* (2010), pp. 4066–4069.

93. A. Khawar, A. Abdelhadi, T.C. Clancy, 船载MIMO雷达与MIMO蜂窝系统之间的3D信道建模 (2015). abs/1504.04333.

94. P. Marbach, R. berry, 无线网络的下行功率分配与定价。Proc. IEEE INFOCOM **3**, 1470–1479 (2002).

95. S. Ahmed, J.S. Thompson, Y.R. Petillot, B. Mulgrew, MIMO雷达的有限字母恒包络波形设计。IEEE Trans. Signal Process. **59**(11), 5326–5337 (2011).

96. A. Khawar, A. Abdelhadi, T.C. Clancy, 视距信道中雷达与蜂窝系统的共存分析 (2015). abs/1506.07468.

97. M. Andrews, K. Kumaran, K. Ramanan, A. Stolyar, P. Whiting, R. Vijayakumar, 在共享无线链路上提供服务质量。IEEE Commun. Mag. **39**(2), 150–154 (2001).

98. D. Fudenberg, J. Tirole, 纳什均衡：多重纳什均衡、焦点与帕累托最优 (MIT Press, Cambridge, 1991).

99. C. Shahriari, A. Abdelhadi, T.C. Clancy, 用于与通信系统共存的重叠MIMO雷达波形设计 (2015). abs/1502.04117.

# 第3章
无信道条件下的资源分配

## 3.1 引言

本章提出一个基于比例公平的资源分配框架（第3.2节），旨在解决第1章提及的部分挑战，例如最优资源分配、便于求解的凸性、用户设备优先级、业务量变化考量以及业务类型感知。所提出的资源分配方法不考虑信道条件，即不考虑因环境传播损耗效应导致的性能恶化。本章讨论的内容如下：

-   提供了无信道建模的集中式与分布式资源分配架构。
-   证明了所设计的集中式架构是一个凸优化问题。
-   给出了集中式与分布式射频资源分配的求解算法。
-   通过仿真展示了所提出的射频资源分配在蜂窝网络中的应用。

本章后续内容安排如下：第3.2节通过第3.3节的资源分配公式化，提出本章开发的效用比例公平资源分配框架的集中式资源分配。然后，第3.4节证明了集中式与分布式方法的数学等价性。第3.5节讨论了两种方法的优缺点。第3.6节将本章开发的方法与文献中的其他一些方法进行了比较。最后，第3.7节对本章进行了总结。

## 3.2 资源分配：集中式架构与解决方案

近年来，由于移动宽带用户数量的急剧增长、移动宽带产生的流量规模扩大[1]、蜂窝通信提供商从提供单一服务转向提供多媒体电话和移动电视等多服务框架[2]、M2M通信和物联网（IoT）技术路线的出现[3–6]，以及智能手机同时运行具有不同服务质量（QoS）要求的延迟容忍型和实时型应用的普及[7, 8]，移动宽带服务对更多无线资源的需求持续不断，这迫切需要动态地为应用提供不同的比特率，以提升直接关系到用户流失率[2]的用户体验质量（QoE）；因此，创建一种作为资源分配组成部分的服务差异化机制非常重要。此外，应用的时间使用变化直接影响生成的流量，因此，在资源分配中纳入应用差异化是另一个因素。而且，移动网络运营商采用具有用户差异化[2]（企业用户与个人用户、后付费用户与预付费用户、特权用户与漫游用户）的资源分配能力，可以进一步微调资源分配。因此，采用此类增强功能的资源分配方法能够通过考虑所有上述问题来适应多样化的混合业务。即便如此，大多数资源分配提案未能综合考虑前述问题。本章提出的分配方法使用了Levenberg-Marquardt方法[9–11]、信道质量指示（CQI）[7, 12–18]以及自适应调制编码方案（MCS）[19–21]。所提出的方法是一个凸效用比例公平最大化公式，用于最优资源分配，并配备了应用状态、用户和业务差异化参数化的应用权重、用户设备权重以及应用效用函数。网络提供商提供的权重为前台运行的应用分配比后台运行应用更高的应用状态权重。移动用户同时运行多个应用，其效用函数和状态取决于业务类型和时间使用百分比。在效用比例公平下进行业务差异化，以优先处理实时应用而非延迟容忍型应用，从而满足QoS要求，这一点很重要。然后，对形式化的资源分配进行解析求解。

资源分配的目标是确定分配给用户设备应用的最优速率，使得实时应用优先于延迟容忍型应用，没有用户被丢弃（定义为零速率分配），考虑应用使用变化，并考虑基于订阅的服务。假设每个用户设备同时包含实时和延迟容忍型应用，分别用S形和对数应用效用函数在数学上表示，如第2.3节所述。考虑一个蜂窝网络单小区，其中基站（BS）服务$M$个用户设备（此处$M=6$，如图3.1所示），使得一个用户设备同时运行第2.3节所示的由S形和对数效用函数表示的实时和延迟容忍型应用。基站分配给第$i$个用户设备的速率称为$r_i$。聚合效用函数表示为$V_i(r_i)$，它与单个用户设备应用效用函数的关系由公式（3.1）给出，其中$r_{ij}$、$U_{ij}(r_{ij})$和$\alpha_{ij}$分别是分配给第$i$个用户设备第$j$个应用的速率、该应用的效用函数以及该应用的使用百分比。由于可以写出$\sum_{j=1}^{N_i} \alpha_{ij} = 1$和$r_i = \sum_{j=1}^{N_i} r_{ij}$，其中$N_i$是第$i$个用户设备上运行的应用数量，$r_i$是基站分配的资源，前者表示第$i$个用户设备应用使用百分比之和等于100%的使用率，后者意味着第$i$个用户设备的速率是其$N_i$个应用资源分配的总和。在深入探讨之前，先给出以下引理，并在本章后续部分使用。

$$V_i(r_i) = \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij})$$

图3.1 系统模型：蜂窝网络中的单小区，基站覆盖$M=6$个用户设备，每个用户设备同时运行延迟容忍型和实时型应用，分别由对数和S形效用函数表示

**引理 3.2.1** *聚合效用函数的自然对数，即$\log(V_i(r_i))$，是一个严格凹函数。*

**证明** 由公式（3.1），我们可以写出$\log V_i(r_i) = \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})$，其中$U_{ij}(r_{ij}) > 0$，符合第2章效用函数的性质。此外，对数效用的凹性源于$U'_{ij}(r_{ij}) = \frac{dU_{ij}(r_{ij})}{dr_{ij}} > 0$和$U''_{ij}(r_{ij}) = \frac{d^2U_{ij}(r_{ij})}{dr_{ij}^2} < 0$，由于$U_{ij}(r_{ij}) > 0$和$U'_{ij}(r_{ij}) > 0$，导致$\frac{d\log(U_{ij}(r_{ij}))}{dr_{ij}} = \frac{U'_{ij}(r_{ij})}{U_{ij}(r_{ij})} > 0$，并且由于$U''_{ij}(r_{ij}) < 0$，导致$\frac{d^2\log(U_{ij}(r_{ij}))}{dr_{ij}^2} = \frac{U''_{ij}(r_{ij})U_{ij}(r_{ij})-U'^2_{ij}(r_{ij})}{U^2_{ij}(r_{ij})} < 0$。因此，对数效用的自然对数是严格凹的。另一方面，对于在$0 < r_{ij} < R$范围内的S形效用$U_{ij}(r_{ij})$，我们有以下不等式，其中第一个不等式源于S形函数的连续性和$0 \le U_{ij}(r_{ij}) < 1$，其余不等式是第一个不等式的纯代数推导。

$$0 < c_{ij}\left(\frac{1}{1+e^{-a_{ij}(r_{ij}-b_{ij})}} - d_{ij}\right) < 1 \quad \wedge \quad d_{ij} < \frac{1}{1+e^{-a_{ij}(r_{ij}-b_{ij})}} < \frac{1+c_{ij}d_{ij}}{c_{ij}} \quad \wedge$$
$$\frac{1}{d_{ij}} > 1+e^{-a_{ij}(r_{ij}-b_{ij})} > \frac{c_{ij}}{1+c_{ij}d_{ij}} \quad \wedge \quad 0 < 1-d_{ij}(1+e^{-a_{ij}(r_{ij}-b_{ij})}) < \frac{1}{1+c_{ij}d_{ij}}$$

在上述不等式中，“$\wedge$”表示逻辑“与”，当其两个组成部分陈述都为“真”时，它才为“真”。对于$0 < r_{ij} < R$，我们有以下不等式，其中第一个不等式源于第一个加项分母的正性。

100. A. Khawar, A. Abdel-Hadi, T. Clancy, R. McGwier, Beampattern analysis for MIMO radar and telecommunication system coexistence, in *2014 International Conference on Computing, Networking and Communications (ICNC)* (2014), pp. 534–539

101. A. Khawar, A. Abdelhadi, T. Clancy, A mathematical analysis of cellular interference on the performance of s-band military radar systems, in *Wireless Telecommunications Symposium (WTS)*, 2014 (2014), pp. 1–8

102. A. Babaei, W.H. Tranter, T. Bose, A practical precoding approach for radar/communications spectrum sharing, in *Cognitive Radio Oriented Wireless Networks (CROWNCOM)* (2013), pp. 13–18

103. H. Kushner, P. Whiting, Convergence of proportional-fair sharing algorithms under general conditions. IEEE Trans. Wirel. Commun. **3**(4), 1250–1259 (2004)

104. Shajiah, H., Khawar, A., Abdel-Hadi, A., Clancy, T.C., Resource allocation with carrier aggregation in LTE Advanced cellular system sharing spectrum with S-band radar, in *2014 IEEE International Symposium on Dynamic Spectrum Access Networks (DYSPAN)* (IEEE, Piscataway), pp. 34–37

105. A. Parekh, R. Gallager, A generalized processor sharing approach to flow control in integrated services networks: the single-node case. IEEE/ACM Trans. Netw. **1**(3), 344–357 (1993)

106. A. Demers, S. Keshav, S. Shenker, Analysis and simulation of a fair queuing algorithm. SIGCOMM Comput. Commun. Rev. **19**(4), 1–12 (1989)

107. A. Khawar, A. Abdelhadi, T.C. Clancy, On the impact of time-varying interference-channel on the spatial approach of spectrum sharing between S-band radar and communication system, in *Military Communications Conference (MILCOM)*, 2014

除了先前推导出的陈述 $0 < 1 - d_{ij}(1 + e^{-a_{ij}(r_{ij}-b_{ij})}) < \frac{1}{1+c_{ij}d_{ij}}$ 以及其他组成部分的正定性外，最后一项可通过代数方式检验其各项来验证。因此，S型效用函数的自然对数是严格凹的。如此，系统模型（公式 (3.1)）的应用效用函数 $U_{ij}(r_{ij}) > 0$ 具有严格凹的自然对数，这意味着聚合效用 $\log V_i(r_i) = \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})$ 是严格凹的。

$$\frac{d}{dr_{ij}} \log U_{ij}(r_{ij}) = \frac{a_{ij}d_{ij}e^{-a_{ij}(r_{ij}-b_{ij})}}{1 - d_{ij}(1 + e^{-a_{ij}(r_{ij}-b_{ij})})} + \frac{a_{ij}e^{-a_{ij}(r_{ij}-b_{ij})}}{(1 + e^{-a_{ij}(r_{ij}-b_{ij})})} > 0$$

$$\frac{d^2}{dr_{ij}^2} \log U_{ij}(r_{ij}) = \frac{-a_{ij}^2 d_{ij} e^{-a_{ij}(r_{ij}-b_{ij})}}{c_{ij}\left(1 - d_{ij}(1 + e^{-a_{ij}(r_{ij}-b_{ij})})\right)^2} + \frac{-a_{ij}^2 e^{-a_{ij}(r_{ij}-b_{ij})}}{(1 + e^{-a_{ij}(r_{ij}-b_{ij})})^2} < 0$$

(3.2)

引理 3.2.1 证明了聚合效用函数自然对数的凹性，其本身就是在第 3.2 节中提出的资源分配中使用的效用函数。接下来，引理 3.2.2 给出了另一个有用的结果。

> **引理 3.2.2** 聚合效用函数 $V_i(r_i)$ 和斜率曲率函数 $\frac{\partial \log V_i(r_i)}{\partial r_i}$ 在第 $j$ 个应用效用函数 $U_{ij}$ 的拐点 $r_i = r_{ij}^s \approx r_{ij}^{inf}$ 处具有拐点，并且在 $r_{ij} > \max_j r_{ij}^s$ 时是凸的。

**证明** 对于第 $i$ 个用户设备的聚合效用 $V_i(r_i)$，令 $S_i(r_i) = \frac{\partial \log V_i(r_i)}{\partial r_i}$ 为聚合效用斜率曲率函数，令 $S_{ij}(r_{ij}) = \frac{\partial \log U_{ij}(r_{ij})}{\partial r_{ij}}$ 为第 $j$ 个应用效用斜率曲率函数，并令 $N_i^S$ 为 S 型效用函数的数量。对公式 (3.1) 两边取对数并求导，得到公式 (3.3)。

$$S_i(r_i) = \frac{\partial \log V_i(r_i)}{\partial r_i} = \frac{\partial}{\partial r_i} \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij}) = \sum_{j=1}^{N_i} \alpha_{ij} \frac{\partial \log U_{ij}(r_{ij})}{\partial r_{ij}}$$

$$= \sum_{j=1}^{N_i} \alpha_{ij} S_{ij}(r_{ij}) = \sum_{j=1}^{N_i^S} \alpha_{ij} S_{ij}(r_{ij}) + \sum_{j=N_i^S+1}^{N_i} \alpha_{ij} S_{ij}(r_{ij})$$

(3.3)

对公式 (3.3) 求一阶和二阶导数，得到公式 (3.4) 和 (3.5)。

$$\frac{\partial S_i}{\partial r_i} = \sum_{j=1}^{N_i^S} \left\{ \frac{-\alpha_{ij} a_{ij}^2 d_{ij} e^{-a_{ij}(r_{ij}-b_{ij})}}{c_{ij}\left(1 - d_{ij}(1 + e^{-a_{ij}(r_{ij}-b_{ij})})\right)^2} + \frac{\alpha_{ij} a_{ij}^2 e^{-a_{ij}(r_{ij}-b_{ij})}}{\left(1 + e^{-a_{ij}(r_{ij}-b_{ij})}\right)^2} \right\}$$

$$- \sum_{j=N_i^S+1}^{N_i} \left\{ \frac{\alpha_{ij} k_{ij}^2}{(1 + k_{ij} r^{max}) \log(1 + k_{ij} r_{ij})^2} \right\} \quad (3.4)$$

容易证明 \( \forall r_i, \frac{\partial S_i}{\partial r_i} < 0 \)。将公式 (3.4) 的第一项以及公式 (3.5) 的第二项和第三项分别记为 \( S_i^1, S_i^2, \) 和 \( S_i^3 \)，则可得出公式 (3.2) 的性质。

$$\frac{\partial^2 S_i}{\partial r_i^2} = \sum_{j=1}^{N_i^S} \left\{ \frac{d_{ij} e^{-a_{ij}(r_{ij}-b_{ij})} (1 - d_{ij}(1 - e^{-a_{ij}(r_{ij}-b_{ij})}))}{c_{ij} (1 - d_{ij}(1 + e^{-a_{ij}(r_{ij}-b_{ij})}))^3} + \frac{e^{-a_{ij}(r_{ij}-b_{ij})} (1 - e^{-a_{ij}(r_{ij}-b_{ij})})}{(1 + e^{-a_{ij}(r_{ij}-b_{ij})})^3} \right\} \times a_{ij}^3 \alpha_{ij}$$

$$- \sum_{j=N_i^S+1}^{N_i} \left\{ \frac{\alpha_{ij} k_{ij}^2 (\log(1 + k_{ij} r_{ij}) - 1)}{(1 + k_{ij} r_{ij})^2 \log^2(1 + k_{ij} r_{ij})} \right\} \quad (3.5)$$

公式 (3.2) 表明，斜率曲率函数 \( S_i \) 在 \( r_i = r_{ij}^s \approx b_{ij} = r_{ij}^{\text{inf}} \) 处有一个拐点，并且它在原点附近从凸函数变为拐点前的凹函数，再在拐点后变为凸函数。

$$\begin{cases} S_i^1 = \frac{\alpha_{ij} a_{ij}^3 e^{a_{ij} b_{ij}} (e^{a_{ij} b_{ij}} + e^{-a_{ij}(r_{ij}-b_{ij})})}{(e^{a_{ij} b_{ij}} - e^{-a_{ij}(r_{ij}-b_{ij})})^3} \\ S_i^2 = \frac{a_{ij}^3 \alpha_{ij} e^{-a_{ij}(r_{ij}-b_{ij})} (1 - e^{-a_{ij}(r_{ij}-b_{ij})})}{(1 + e^{-a_{ij}(r_{ij}-b_{ij})})^3} \\ S_i^3 = \frac{\alpha_{ij} k_{ij}^2 (\log(1 + k_{ij} r_{ij}) - 1)}{(1 + k_{ij} r_{ij})^2 \log^2(1 + k_{ij} r_{ij})} \end{cases} \quad (3.6)$$

$$\begin{cases} \lim_{r_i \to 0} S_i^1 = \infty, \\ \lim_{r_i \to b_{ij}} S_i^1 = 0 \text{ for } b_{ij} \gg \frac{1}{a_{ij}} \forall j \\ S_i^2(b_{ij}) = 0 \\ S_i^2(r_{ij} > b_{ij}) > 0 \\ S_i^2(r_{ij} < b_{ij}) < 0 \\ S_i^3(r_{ij} > 0) > 0 \end{cases} \quad (3.7)$$

接下来，本章后面使用的引理 3.2.3 证明了聚合效用函数和应用效用函数的对数是可逆函数，并且其反函数是严格递减的。

**引理 3.2.3** 聚合效用和应用效用斜率曲率函数 \( S_i(r_i) = \frac{\partial \log V_i(r_i)}{r_i} \) 和 \( S_{ij}(r_{ij}) = \frac{\partial \log U_{ij}(r_{ij})}{r_{ij}} \) 是可逆的，且其反函数 \( r_i = S_i^{-1}(.) \) 和 \( r_{ij} = S_{ij}^{-1}(.) \) 是严格递减的。

**证明** 对数应用效用函数 \( U_{ij} \) 的凹性源于 \( U_{ij}'(r_{ij}) = \frac{\partial U_{ij}(r_{ij})}{\partial r_{ij}} > 0 \) 和 \( U_{ij}''(r_{ij}) = \frac{\partial^2 U_{ij}(r_{ij})}{\partial r_{ij}^2} < 0 \)，并且由引理 3.2.1 可得

$S_{ij}(r_{ij}) = \frac{\partial \log(U_{ij}(r_{ij}))}{\partial r_{ij}} = \frac{U'_{ij}(r_{ij})}{U_{ij}(r_{ij})} > 0$ 且 $\frac{\partial S_{ij}(r_{ij})}{\partial r_{ij}} = \frac{U''_{ij}(r_{ij})U_{ij}(r_{ij}) - U'^2_{ij}(r_{ij})}{U^2_{ij}(r_{ij})} < 0$。此外，对于应用效用函数，我们有 $U_{ij}(r_{ij}) > 0$，$U_{ij}(r_{ij})$ 是递增的，并且它对 $r_{ij}$ 是二阶可微的。因此，对数应用效用函数的 $S_{ij}(r_{ij})$ 是一个严格递减函数。根据公式 (3.2)，对于满足 $0 < r_{ij} < R$ 的 S 型应用效用函数 $U_{ij}(r_{ij})$，可以写出不等式 (3.8) 并表明 S 型应用效用函数的 $S_{ij}(r_{ij})$ 是一个严格递减函数。

$$S_{ij}(r_{ij}) > 0, \quad \frac{\partial}{\partial r_{ij}} S_{ij}(r_{ij}) < 0 \qquad (3.8)$$

结合公式 (3.3) 和不等式 (3.8) 可得不等式 (3.9)。因此，第 2 章中所有应用效用函数的 $S_{ij}(r_{ij})$ 和 $S_i(r_i)$ 都是严格递减函数，这导致斜率曲率函数 $S_{ij}(r_{ij})$ 和 $S_i(r_i)$ 是可逆的，并且其反函数是严格递减的。

$$S_i(r_i) = \sum_{j=1}^{N_i^S} \alpha_{ij} S_{ij}(r_{ij}) + \sum_{j=N_i^S+1}^{N_i} \alpha_{ij} S_{ij}(r_{ij}) > 0$$

$$\frac{\partial S_i(r_i)}{\partial r_i} = \sum_{j=1}^{N_i^S} \alpha_{ij} \frac{\partial S_{ij}(r_{ij})}{\partial r_{ij}} + \sum_{j=N_i^S+1}^{N_i} \alpha_{ij} \frac{\partial S_{ij}(r_{ij})}{\partial r_{ij}} < 0 \qquad (3.9)$$

接下来，我们推导将资源分配给用户设备应用的公式，其聚合效用如公式 (3.1) 所示。我们将资源分配视为一个优化问题，即基站在一个阶段直接分配资源，如公式 (3.10) 所示。由于分配在一个阶段发生，这种方法有利于在集中式架构中实现。

$$\max_{\mathbf{r}} \quad \prod_{i=1}^M \left( \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij}) \right)^{\beta_i}$$

$$\text{subject to} \quad \sum_{i=1}^M \sum_{j=1}^{N_i} r_{ij} \leq R, \quad r_{ij} \geq 0, \quad i = 1, 2, \dots, M, \quad j = 1, 2, \dots, N_i \qquad (3.10)$$

这里，对于基站覆盖的 $M$ 个用户设备，$\mathbf{r} = [r_1, r_2, \dots, r_M]$ 是用户设备分配的速率向量，$R$ 是基站可用的资源，$\beta_i$ 是第 $i$ 个用户设备的订阅权重。集中式架构的目标函数 $\prod_{i=1}^M \left( \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij}) \right)^{\beta_i}$ 在数学上对应于陈述 (3.11)。然后，将公式 (3.10) 重新表述为公式 (3.12)，下文称为对数集中式问题，证明了推论 3.2.4，并将在后面使用。

## 3.2 资源分配：集中式架构与解决方案

$$\sum_{i=1}^{M} \beta_i \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})$$

$$\max_{\mathbf{r}} \quad \sum_{i=1}^{M} \beta_i \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})$$
$$\text{subject to} \quad \sum_{i=1}^{M} \sum_{j=1}^{N_i} r_{ij} \leq R, r_{ij} \geq 0, \quad i=1,2,\dots,M, \quad j=1,2,\dots,N_i$$

推论 3.2.4 证实了公式 (3.10) 中资源分配优化存在全局最优解。

**推论 3.2.4** *公式 (3.10) 中的资源分配优化问题是凸问题，并且存在一个唯一的、可处理的全局最优解。*

**证明** 引理 3.2.1 证实了应用效用自然对数的凹性，这进而源于公式 (3.12) 中对数集中式优化的凸性 [22, 23]。这导致了等效资源分配优化问题（公式 (3.10)）的凸性，并证明了存在一个可处理的全局最优解 [22]。

类似于 [24, 25]，公式 (3.10) 中凸优化问题的对偶性可以高效地求解它，其用户设备（UE）和基站（BS）部分的解分别在算法 2 和算法 3 中展示。其执行过程（图 3.2）始于 UE 将其应用效用参数传输给 BS，由 BS 求解整个优化问题。速率值 $r_{ij}$ 是满足方程 $\frac{\partial \log U_{ij}(r_{ij})}{\partial r_{ij}} = p(n)$ 的解，在几何上，它们是时变影子价格水平线 $y = p(n)$ 与曲线 $y = \frac{\partial \log U_{ij}(r_{ij})}{\partial r_{ij}}$ 的交点。接下来，第 3.2.1 节提供了本章开发的集中式架构的仿真结果。

**算法 2 UE 集中式算法**
**循环**
    UE 将应用效用参数 $\{a_{ij}, b_{ij}, \alpha_{ij}, k_{ij}, r_{ij}^{\max}\}$ 发送给 BS。
    UE 从 BS 接收速率 $r_i^{\text{opt}} = \{r_{i1}^{\text{opt}}, r_{i2}^{\text{opt}}, \dots, r_{iN_i}^{\text{opt}}\}$。
    UE 在内部将资源 $r_{ij}^{\text{opt}}$ 分配给第 $j$ 个应用。
**结束循环**

图 3.2 集中式算法在单个阶段内为 UE 应用分配资源，其中 UE 将其应用效用参数发送给其服务 BS，BS 计算最优应用速率并将其发送给 UE。

**算法 3 BS 集中式算法**
**循环**
    BS 从其服务的 UE 接收应用效用参数 $\{a_{ij}, b_{ij}, \alpha_{ij}, k_{ij}, r_{ij}^{\max}\}$。
    BS 求解 $\mathbf{r} = \arg \max_{\mathbf{r}} \sum_{i=1}^{M} \beta_i \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij}) - p(\sum_{i=1}^{M} \sum_{j=1}^{N_i} r_{ij} - R)$。{其中 $\mathbf{r} = \{r_1, r_2, \dots, r_M\}$ 且 $r_i = \{r_{i1}, r_{i2}, \dots, r_{iN_i}\}$}
    BS 将资源 $r_i = \{r_{i1}, r_{i2}, \dots, r_{iN_i}\}$ 发送给第 $i$ 个 UE。
**结束循环**

### 3.2.1 集中式架构仿真

考虑一个包含 $M = 6$ 个 UE 和 1 个 BS 的小区，如图 3.1 所示，每个 UE 同时运行一个延迟容忍应用和一个实时应用，分别由表 2.1 中的对数和 S 形应用效用函数建模。S 形效用参数 $a = 5$ 和 $b = 10$ 在速率 $r = 5$ 处近似一个阶跃函数；参数 $a = 3$ 和 $b = 15$ 是拐点在速率 $r = 15$ 处的实时应用的近似；参数 $a = 1$ 和 $b = 25$ 是拐点在 $r = 25$ 处的实时应用的估计；而 $r^{\max} = 100$ 且具有不同 $k_i$ 参数的对数效用函数代表延迟容忍应用。应用效用函数的图示如图 2.1 所示，这重申了第 2 章的性质，即递增的效用函数且在零速率处值为零。此外，效用函数自然对数的一阶导数（记为 $S_{ij}(r_{ij})$）如图 3.3a 所示，描绘了 $S_{ij}(r_{ij})$ 的正性和递减性，证实了引理 3.2.3。然后，应用算法 2 和 3 中的资源分配。公式 (3.1) 中的应用状态权重向量设置为 $\boldsymbol{\alpha} = \{\alpha_{11}, \alpha_{21}, \alpha_{31}, \alpha_{41}, \alpha_{51}, \alpha_{61}, \alpha_{12}, \alpha_{22}, \alpha_{32}, \alpha_{42}, \alpha_{52}, \alpha_{62}\}$，其中 $\alpha_{ij}$ 是第 $i$ 个 UE 的第 $j$ 个应用状态权重。值得注意的是，$\alpha_{i1} + \alpha_{i2} = 1$ 符合预期。图 3.3b 显示了 UE 斜率曲率。这些证实了引理 3.2.2，即 $S_i(r_i)$ 的拐点位于应用效用函数的拐点处，同时也证实了引理 3.2.3，即 $S_i(r_i)$ 函数是严格递减的。终止阈值设置为 $\delta = 10^{-4}$，BS 资源设置为 $R = 10, 15, 20, \ldots, 200$，应用状态权重设置为 $\boldsymbol{\alpha} = \{0.1, 0.5, 0.9, 0.1, 0.5, 0.9, 0.9, 0.5, 0.1, 0.9, 0.5, 0.1\}$。应用算法 2 和 3 产生了图 3.4a 中的应用速率与 $R$ 的关系；最初，UE 被分配了一些速率，因为它们有需要立即分配速率的实时应用，增加 $R$ 会增加 UE 速率，而较小的 $R$ 会导致具有高服务质量（QoS）应用的 UE 竞标更高以获取资源。例如，UE2 有一个实时应用，因此最初竞标更高以获得快速分配，如图 3.4a 所示。然后，资源分配算法分配速率，如图 3.4b 所示，描绘了应用速率 $\{r_{ij} | i \in \{1, \ldots, 6\} \wedge j \in \{1, 2\}\}$ 与 $R$ 的关系。首先，资源被分配给实时应用，因为它们有严格的 QoS 要求。当 $R$ 超过 S 形效用函数拐点之和 $\sum b_{ij}$ 时，BS 可以将更多资源分配给对数效用应用；这在图 3.4a 中当 $R > \sum b_{ij} = 105$ 时速率/竞标增加中得以揭示。

### 3.2.2 现实世界实现中的集中式资源分配

本节表明，在现实世界网络中的路由器上实现集中式资源分配，可以通过消除实时流量缓冲和减少网络的总资源消耗及运营支出（OPEX）来改善用户的体验质量（QoE）。实现架构如图 3.5a 所示，其中 2 个 UE 通过 Wi-Fi 接入点（AP）连接到互联网，资源分配在安装于路由器上的资源代理（RB）逻辑实体上实现，该实体根据资源分配方案对 AP 接收的 UE 流量进行整形。为了在现实世界网络中实现图 3.5a 中的场景，我们利用一台个人计算机（PC）通过虚拟机（VM）架构 [26] 以分布式方式配置网络，以减少处理负载，如图 3.5b 所示。在这里，我们使用了一台单插槽 IBM x3250 M4 服务器 [27]，具有 2 个物理端口和 2 个外围组件互连（PCI）端口 [28]，以创建 2 个具有三个接口的 VM。其中一个 VM 托管 RB 实体，另一个构成执行引擎，通过板载路由器流量控制管理速率分配，还有一个 VM 是专用文件服务器。这 2 个 VM 在图 3.5b 中被标注为“Guest 1”和“Guest 2”，其中路由器和 RB 分别位于“Guest 1”和“Guest 2”上。此外，我们创建了 3 个虚拟交换机，分别用于电话网络、连接互联网的外部设备和网络

图 3.4 (a, b) 显示了最优 UE 和应用速率与 $R$ 的关系，其中 UE 应用以相同颜色标识。实时应用最初比延迟容忍应用获得更多资源，因为前者有严格的 QoS 要求。(a) UE 分配的速率。(b) 应用分配的速率

图 3.5 UE 通过 Wi-Fi 连接到互联网，并运行 1 个延迟容忍应用和 1 个实时应用。RB 实体分配资源，因为它包含了资源分配算法。现实世界网络架构有 2 个 VM “Guest 1”和“Guest 2”，分别托管路由器和资源分配。(a) 高层图表的实现。(b) 实现细节

## 3.2 资源分配：集中式架构与解决方案

表 3.1 图 3.5b 中在无总带宽约束和资源分配应用情况下的网络吞吐量

| 场景 | 手机 1 | 手机 2 | 手机 3 | 速率 (Mbps) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 视频流 1 | 视频流 2 | – | 3.492 |
| 2 | 视频流 1 | HTTP 1 | – | 4.050 |
| 3 | 视频流 1 | – | – | 0.951 |
| 4 | 视频流 2 | — | – | 2.11 |
| 5 | HTTP 1 | HTTP 1 | – | 4.262 |
| 6 | HTTP 1 | HTTP 2 | – | 24.866 |
| 7 | HTTP 1 | HTTP 1 | 视频流 1 | 13.747 |

在没有任何应用和约束的情况下，网络吞吐量为 32 Mbps。

维护问题。智能手机及其接入点位于其私有以太网网络 [29] 上，IP 地址为 192.168.2.1 [30–35]。路由器网关设置使其能够连接到办公网络（内网）和互联网。智能手机运行视频流和 HTTP 下载应用。实时/可容忍延迟的视频流/HTTP 应用产生的流量是可容忍延迟/实时的，我们应用资源分配来获取应用速率。QoE 的负面影响体现在视频流缓冲和 HTTP 流量下载不完整上，而缺乏这些则表明 QoE 可接受。在图 3.5b 中，高吞吐量 Wi-Fi 网络中少量手机的情况值得关注；为了展示资源分配的流量整形效果，我们将整体网络带宽限制为 1 兆比特每秒 (Mbps)。在没有网络约束和资源分配算法应用的情况下，视频流和 HTTP 应用的吞吐量如表 3.1 所示。该表显示了低速率视频流 1 和高速率视频流 2，以及小下载量 HTTP 1 和大下载量 HTTP 2 在三个用户设备上运行的情况。在没有任何应用的情况下，网络速度测量为 32 Mbps；例如，第 1 个场景显示 2 部手机运行视频流 1，带宽消耗为 3.492 Mbps，而单个用户设备的第 3 个场景观察到带宽消耗为 0.951 Mbps。尽管如此，由于第 4 个场景中的视频流 2，带宽消耗增加到 2.11 Mbps，并且在从第 5 个场景过渡到第 6 个场景时观察到类似的增加，其中高速率 HTTP 2 在第二部手机上取代了低速率 HTTP 1，产生 24.866 Mbps。最后一个场景观察到较低的速率 13.747 Mbps，低于第 6 个场景 (24.866 Mbps)，尽管在最后一种情况下向手机 3 添加了一个视频流 1 应用。这可以解释为需要在更长的时间段内传输更多数据，与第 6 种情况相比。

表 3.2 在 $R = 1$ Mbps 带宽约束下，有/无资源分配整形流量的智能手机应用。

| 手机 | IP | 流量类型 | 应用 |
| :--- | :--- | :--- | :--- |
| 用户设备 1 | 192.168.2.57 | 非弹性 | 视频流 1 |
| 用户设备 2 | 192.168.2.98 | 弹性 | HTTP 1 |

接下来，将整体网络带宽限制为 $R = 1$ Mbps，并且仅将图 3.5b 中运行视频流 1 和 HTTP 1 的 2 部手机（如表 3.2 所示）置于网络中。在没有资源分配的情况下，视频流 1 会发生多次缓冲，总平均带宽为 0.963 Mbps，HTTP 1 下载在 1200 秒内完成。使用 Wireshark [36, 37]，观察到图 3.6a 的跟踪，两个应用共享 1 Mbps 吞吐量的情况在黑色曲线上以突发传输间隔显示。有时，HTTP 1 应用（红色曲线）耗尽可用资源，表现为红色曲线达到黑色曲线，并将视频流 1 的吞吐量（由绿色曲线表示）降至时间轴。在图 3.5b 中使用资源分配重复相同的场景，其中用户设备 1 和用户设备 2 向计算路由器强制速率的 RB 实体注册。视频流 1 和 HTTP 1 的吞吐量分别为 731 和 267 kbps，算法在 528 毫秒 (ms) 内收敛，吞吐量为 0.758 Mbps。在整体 $R = 1$ Mbps 约束下，视频流 1 和 HTTP 1 的速率如图 3.6b 所示，其中黑色曲线指代可用资源。视频流 1（绿色曲线）比 HTTP 1 应用消耗更多资源，后者在 2650 秒内完成下载（表 3.3），并且存在视频流 1 吞吐量变为 0 的实例，在此期间 HTTP 1 拥有更多资源，没有视频流缓冲发生，与图 3.6a 中未整形的流量情况相比，视频观看体验得到改善。这一实际实施表明，资源分配提升了 QoE 并使用了更少的资源，从而降低了运营支出 (OPEX)。例如，带宽消耗从 0.963 Mbps 降至 0.758 Mbps。

### 3.2.3 集中式资源分配的 MATLAB 代码

以下 MATLAB 代码绘制了第 2 章中给出的应用效用函数。第 1-12 行使用表 2.1 初始化图 2.1 中的应用效用参数，并初始化图 3.3a 中的应用斜率曲率函数。

![](img/94d10ea29e7a82d75694488c1acb2caa_63_0.png)

图 3.6 在带宽约束 R = 1 Mbps 下，图 3.5b 中无资源分配和使用表 3.2 参数的 Wireshark 吞吐量分析：黑色/绿色/红色曲线显示网络/视频流 1/HTTP 1 应用吞吐量，HTTP 1 在 1200 秒内下载完成，视频流 1 显示缓冲，因为 HTTP 1（红色曲线）耗尽了所有资源。在带宽约束 R = 1 Mbps 下，图 3.5b 中使用表 3.2 参数并带有资源分配的 Wireshark 吞吐量分析：黑色/绿色/红色曲线显示网络/视频流 1/HTTP 1 吞吐量，HTTP 1 在 2650 秒内下载完成，且没有发生视频流 1 缓冲。(a) 无整形时的速率。(b) 有整形时的速率

```matlab
1 syms x
2 alpha = [0.1 0.5 0.9 0.1 0.5 0.9; 0.9 0.5 0.1 0.9 0.5 0.1];
3 k = [15 12 9 6 3 1];
4 a = [5 4 3 2 1 0.5];
5 b = [5 10 15 20 25 30];
6 c = (1 + exp(a .* b)) ./ (exp(a .* b));
7 d = 1 ./ (1 + exp(a .* b));
8
9 for i = 1: length(a)
10     % Sigmoid utility function
11     y(i) = c(i) .*(1./(1+exp(-a(i) .*(x-b(i))))-d(i));
12     % Logarithmic utility function
13     y2(i) = log(k(i) .*x+1)./(log(k(i) .*100+1));
14     m(i) = exp(-a(i) .*(x-b(i)));
15     % Diff Sigmoid utility function
16     dy_sig(i) = a(i) .*m(i) ./((1+m(i)) .*(1-d(i) .*(1+m(i))));
17     % Diff Logarithmic utility function
18     dy_log(i) = k(i) ./((1+k(i) .*x) .*log(1+k(i) .*x));
19 end
20 %%%%%%%%% the log utility functions %%%%%%%%%
21 z = log(y);
22 z2 = log(y2);
23 %%%%%%%% the multiple utility functions %%%%%
24 u = alpha(1,:).*z + alpha(2,:).*z2;
25 u = z + 10*z2;
26 v = alpha(1,:).*y + alpha(2,:).*y2;
27 % Diff aggregated utility function
28 y_mul = alpha(1,:).*dy_sig + alpha(2,:).*dy_sig;
29 y_mul2 = alpha(1,:).*dy_sig ;
30 y_mul3 = alpha(2,:).*dy_sig;
31 y_mul = dy_sig + 10*dy_log;
32 y_mul2 = dy_sig ;
33 y_mul3 = 10*dy_log;
34 for i = 1: length(a)
35     for j = 2:1: 1000
36         x0(j) = 0.1 * j ;
37         yy(j,i) = subs(y(i),x0(j));
38         yy2(j,i) = subs(y2(i),x0(j));
39         dy(j,i) = diff(y(i),x);
40         dy2(j,i) = diff(y2(i),x);
41         dyy(j,i) = subs(dy(j,i),x,x0(j));
42         dyy2(j,i) = subs(dy2(j,i),x,x0(j));
43         zz(j,i) = subs(z(i),x0(j));
44         zz2(j,i) = subs(z2(i),x0(j));
45         dz(j,i) = diff(z(i),x);
46         dz2(j,i) = diff(z2(i),x);
47         dzz(j,i) = subs(dz(j,i),x,x0(j));
48         dzz2(j,i) = subs(dz2(j,i),x,x0(j));
49         uu(j,i) = subs(u(i),x,x0(j));
50         du(j,i) = diff(u(i),x);
51         duu(j,i) = subs(du(j,i),x,x0(j));
52         vv(j,i) = subs(v(i),x,x0(j));
53         dv(j,i) = diff(v(i),x);
54         dvv(j,i) = subs(dv(j,i),x,x0(j));
55         yy_mul(j,i) = subs(y_mul(i),x0(j));
56         yy_mul2(j,i) = subs(y_mul2(i),x0(j));
57         yy_mul3(j,i) = subs(y_mul3(i),x0(j));
58     end
59 end
60 %%%%%%%%% Plots %%%%%
61 subplot(2,1,1);
62 plot(x0,yy,x0,yy2);
63 subplot(2,1,2);
64 plot(x0,dyy,x0,dyy2);
65 figure;
66 subplot(2,1,1);
67 plot(x0, vv);
68 subplot(2,1,2);
69 plot(x0, dvv);
70 figure;
71 subplot(2,1,1);
72 plot(x0,zz,x0,zz2);
```

## 3.3 资源分配：分布式架构与解决方案

3.2节介绍了一种凸效用比例公平最大化方法，用于在单一步骤中执行最优资源分配。3.2节中的优化将用户、应用状态和QoS分别参数化为UE订阅权重、应用状态权重和应用效用函数。虽然这种集中式架构通过服务UE并托管应用的基站，在单一步骤中根据托管UE传输给基站的应用效用函数参数来分配应用资源，但本节旨在实现一种分布式架构，以实现相同的资源分配，即通过两个步骤从基站到UE、再从UE到其托管应用来分配应用速率。此外，所提出的架构提供了一种定价机制，以帮助移动网络运营商在高峰时段平滑其流量。3.2节中资源分配的集中式架构基于公式(3.10)，为方便起见，下面重复为公式(3.13)，其中，如图3.1所示，一个拥有$R$资源的基站为$M$个UE分配速率，这些UE的订阅相关权重为$\{\beta_i|1 \leq i \leq M\}$，速率向量为$\mathbf{r} = [r_1, r_2, \dots, r_M]$。

$$\max_{\mathbf{r}} \prod_{i=1}^{M} \left( \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij}) \right)^{\beta_i}$$

约束条件为 $$\sum_{i=1}^{M} \sum_{j=1}^{N_i} r_{ij} \leq R, \quad r_{ij} \geq 0, \quad i=1, 2, \dots, M, \quad j=1, 2, \dots, N_i$$

(3.13)

为了将公式(3.13)中的公式转化为分布式架构，将公式(3.13)中的集中式架构优化分为两个更简单的优化问题分别求解。第一个优化称为外部UE资源分配，通过基站与其服务的UE协作，使基站能够分配UE资源；第二个优化称为内部UE速率分配，使UE能够根据其托管应用通过应用效用函数参数传达的QoS要求，内部将资源分配给其托管应用。此外，UE的聚合效用函数与集中式架构相同，即公式(3.14)。

$$V_i(\mathbf{r}_i) = \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij})$$

(3.14)

EURA优化可以写成公式(3.15)，其中$V_i(\mathbf{r}_i) = \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij})$是第$i$个UE的聚合效用函数，如公式(3.13)所示，$\mathbf{r} = [r_1, r_2, \dots, r_M]$是UE速率向量，其第$i$个分量是基站分配给第$i$个UE的速率，$M$是基站服务的UE数量。本节证明公式(3.15)中的EURA优化是凸的，具有可处理的最优解，并提出了求解公式(3.15)中EURA优化的算法。

$$\max_{\mathbf{r}} \prod_{i=1}^{M} V_i^{\beta_i}(r_i)$$

约束条件为 $$\sum_{i=1}^{M} r_i \leq R, \quad r_i \geq 0, \quad i=1, 2, \dots, M$$

(3.15)

IURA优化在每个UE内部求解，对于$i \in \{1, 2, \dots, M\}$的第$i$个UE，写成公式(3.16)，其中$\mathbf{r}_i = [r_{i1}, r_{i2}, \dots, r_{iN_i}]$是应用速率分配向量，其第$j$个分量是第$i$个UE分配给第$j$个应用的资源，$r_i^{\text{opt}}$是基站首先通过求解公式(3.15)的EURA优化分配给第$i$个UE的资源，$N_i$是第$i$个UE托管的应用数量。这里，上标“opt”表示UE速率的最优性。此外，本节证明公式(3.16)中的IURA优化总是存在一个可处理的全局最优解，并提出了IURA优化的求解算法。下一节将证明EURA和IURA优化问题的凸性。

$$\max_{\mathbf{r}_i} \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij})$$

约束条件为 $$\sum_{j=1}^{N_i} r_{ij} \leq r_i^{\text{opt}}, r_{ij} \geq 0, \quad j = 1, 2, \ldots, N_i$$

(3.16)

对数函数是严格递增的；因此，创建了一个与公式(3.15)中EURA优化目标函数等价的目标函数$\arg \max_{\mathbf{r}} \sum_{i=1}^M \beta_i \log(V_i(r_i))$，称为公式(3.17)和log-EURA问题。

$$\max_{\mathbf{r}} \sum_{i=1}^M \beta_i \log(V_i(r_i))$$

约束条件为 $$\sum_{i=1}^M r_i \leq R, r_i \geq 0, \quad i = 1, 2, \ldots, M$$

(3.17)

引理3.2.1证明了聚合效用自然对数$\log(V_i(r_i))$是严格凹的。因此，定理3.3.1证实了公式(3.15)中EURA优化的凸性，这反过来证明了基站分配的UE速率的最优性，即EURA优化的解。

> **定理 3.3.1** *公式(3.15)中的EURA优化是凸的，并且具有唯一的可处理全局最优解。*

> **证明** *引理3.2.1中的聚合效用凹性揭示了log-EURA优化的凸性[22]，这反过来证实了公式(3.15)中EURA优化的凸性，因为log-EURA和EURA的目标函数是等价的。这种EURA凸性证明了EURA优化总是存在唯一的可处理全局最优解[22]。*

对数函数是严格凸的，这意味着公式(3.16)中的IURA目标函数，即$\prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij})$，等价于$\sum_{j=1}^{N_i} \alpha_{ij} \log(U_{ij}(r_{ij}))$。因此，公式(3.16)可以表示为公式(3.18)，称为log-IURA优化，并为此提供了推论3.3.2。

$$\max_{\mathbf{r}_i} \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})$$

约束条件为 $$\sum_{j=1}^{N_i} r_{ij} \leq r_i^{\text{opt}}, r_{ij} \geq 0, \quad j = 1, 2, \ldots, N_i$$

(3.18)

**推论 3.3.2** *公式(3.16)中的IURA优化是凸的，并且具有唯一的可处理全局最优解。*

**证明** 引理3.2.1证明了应用效用函数的自然对数提供了凸函数，这证实了公式(3.18)中log-IURA优化的凸性[22]，这反过来证明了公式(3.16)中IURA优化的凸性，因为log-IURA和IURA优化具有等价的目标函数。因此，凸的IURA优化具有可处理的全局最优解[22]。

由于定理3.3.1和推论3.3.2表明EURA和IURA优化的凸性，构成了分布式优化，因此分布式优化是凸的，其解，即分配的UE/应用速率集，是最优的。分布式资源分配的解是通过应用EURA和IURA优化的对偶优化的拉格朗日函数获得的。凸优化的对偶性允许它们被高效求解[24, 25]。公式(3.17)中的log-EURA优化可以通过转换为其对偶问题来求解[24, 25]。为此，将拉格朗日函数定义为公式(3.19)，其中$z_i \ge 0$是松弛变量，$p$是EURA优化的拉格朗日乘子，在EURA优化的上下文中称为影子价格（所有$M$个信道的单位带宽价格）。

$$L(\mathbf{r}, p) = \sum_{i=1}^{M} \log(V_i(r_i)) - p \left( \sum_{i=1}^{M} r_i + z - R \right) = \sum_{i=1}^{M} \left( \log(V_i(r_i)) - p r_i \right) + p(R - z) = \sum_{i=1}^{M} L_i(r_i, p) + p(R - z) \quad (3.19)$$

因此，第$i$个UE的资源分配出价可以写为$w_i = p r_i$，其中$\sum_{i=1}^{M} w_i = p \sum_{i=1}^{M} r_i$。公式(3.19)的第一项在$r_i$上是可分离的，可以写成$\max_{\mathbf{r}} \sum_{i=1}^{M} (\log(V_i(r_i)) - p r_i) = \sum_{i=1}^{M} \max_{r_i} (\log(V_i(r_i)) - p r_i)$；因此，对偶优化目标函数可以表示为公式(3.20)。

$$D(p) = \max_{\mathbf{r}} L(\mathbf{r}, p) = \sum_{i=1}^{M} \max_{r_i} \left( \log(V_i(r_i)) - p r_i \right) + p(R - z) = \sum_{i=1}^{M} \max_{r_i} (L_i(r_i, p)) + p(R - z) \quad (3.20)$$

接下来，对偶优化被表述为公式(3.21)。

$$\min_{p} \quad D(p)$$

$$\text{约束条件为} \quad p \ge 0. \quad (3.21)$$

表 3.3 带宽消耗 (kbps) 和下载时间 (s)

| 性能指标 | 整形流量 | 未整形流量 |
| :--- | :--- | :--- |
| HTTP 1 下载时间 | 1200 | 2650 |
| 视频流 1 缓冲 | 否 | 是 |
| 总带宽 | 758 | 951 |

```matlab
subplot(2,1,2);
plot(x0,dzz,x0,dzz2);
figure;
subplot(2,1,1);
plot(x0, uu)
subplot(2,1,2);
plot(x0, duu)
figure;
subplot(2,1,1);
plot(x0, yy_mul);
subplot(2,1,2);
plot(x0, yy_mul2,x0, yy_mul3);
```

利用拉格朗日乘数法，我们得到公式 (3.22)。

$$\frac{\partial D(p)}{\partial p} = R - \sum_{i=1}^{M} r_i - \sum_{i=1}^{M} z_i = 0 \quad (3.22)$$

将 $\sum_{i=1}^{M} r_i$ 用 $\sum_{i=1}^{M} w_i = p \sum_{i=1}^{M} r_i$ 代入，得到公式 (3.23)，其最小值出现在 $p = \frac{\sum_{i=1}^{M} w_i}{R}$，其中 $z = 0$，此时第 $i$ 个用户设备发送给基站用于资源分配的出价为 $w_i = p r_i$。

$$p = \frac{\sum_{i=1}^{M} w_i}{R - \sum_{i=1}^{M} z_i} \quad (3.23)$$

接下来，我们将公式 (3.17) 中的对数 EURA 优化分解为基站处的更简单优化（称为基站 EURA 优化）和用户设备处的优化（称为用户设备 EURA 优化），分别如公式 (3.25) 和 (3.24) 所示，其解保证了公式 (3.15) 的效用比例公平性，分别在算法 4 和算法 5 中阐明。

$$\max_{r_i} \quad \log V_i(r_i) - p r_i$$
$$\text{subject to} \quad p \geq 0, r_i \geq 0, \quad i = 1, 2, \ldots, M \quad (3.24)$$

上述算法将第 $i$ 个用户设备的初始出价初始化为 $w_i(0) = 0$，并将第一个出价 $w_i(1)$ 发送给基站。基站从同一用户设备的先前出价 $w_i(n-1)$ 中减去接收到的出价 $w_i(n)$（其中 $n = 1, 2, \ldots$），如果差值小于终止阈值 $\delta$ 则停止，否则计算并发送影子价格 $p(n) = \frac{\sum_{i=1}^{M} w_i(n)}{R}$ 给其服务的所有用户设备。然后，第 $i$ 个用户设备从接收到的影子价格 $p(n)$ 中提取其速率 $r_i(n)$，使得 $\log V_i(r_i) - p(n)r_i$ 最大化。接着，上述速率 $r_i(n)$ 用于估计新出价 $w_i(n) = p(n)r_i(n)$，并将其发送给基站。此过程重复进行，直到用户设备出价差值 $|w_i(n) - w_i(n-1)|$ 低于阈值 $\delta$。算法 4 中第 $i$ 个用户设备 EURA 优化的解，即 $r_i(n) = \arg \max_{r_i} \left( \log V_i(r_i) - p(n)r_i \right)$，本质上是求解方程 $\frac{\partial \log V_i(r_i)}{\partial r_i} = p(n)$，这是公式 (3.24) 的拉格朗日乘数，其几何解释是水平线 $y = p(n)$ 与曲线 $y = \frac{\partial \log V_i(r_i)}{\partial r_i}$ 的交点。

$$\min_{p} \quad D(p)$$
$$\text{subject to} \quad p \geq 0. \quad (3.25)$$

### 算法 4 用户设备 EURA 优化算法

```
1: 向基站发送初始出价 $w_i(1)$。
2: 循环
3:     从基站接收影子价格 $p(n)$。
4:     如果收到 eNB 的停止指令则
5:         计算分配速率 $r_i^{\text{opt}} = \frac{w_i(n)}{p(n)}$。
6:         停止
7:     否则
8:         求解 $r_i(n) = \arg \max_{r_i} \left( \log V_i(r_i) - p(n)r_i \right)$。
9:         向基站发送新出价 $w_i(n) = p(n)r_i(n)$。
10:    结束如果
11: 结束循环
```

### 算法 5 基站 EURA 优化算法

```
1: 循环
2:     从用户设备接收出价 $w_i(n)$。{令 $w_i(0) = 1$ $\forall i$}
3:     如果 $|w_i(n) - w_i(n-1)| < \delta$ $\forall i$ 则
4:         分配速率，$r_i^{\text{opt}} = \frac{w_i(n)}{p(n)}$ 给用户 $i$。
5:         停止
6:     否则
7:         计算 $p(n) = \frac{\sum_{i=1}^M w_i(n)}{R}$。
8:         向所有用户设备发送新影子价格 $p(n)$。
9:     结束如果
10: 结束循环
```

为了开始对 EURA 算法 4 和 5 进行收敛性分析，引理 3.2.2 很有帮助，该引理指出，聚合效用函数 $V_i(r_i)$ 和斜率曲率函数 $\frac{\partial \log V_i(r_i)}{\partial r_i}$ 在第 $j$ 个应用效用函数 $U_{ij}$ 的 $r_i = r_{ij}^s \approx r_{ij}^{\text{inf}}$ 处有拐点，并且在 $r_{ij} > \max_j r_{ij}^s$ 时是凸的。接下来，考虑推论 3.3.3。

**推论 3.3.3** 如果 $\sum_{i=1}^M \max_j r_{ij}^s \ll R$，则算法 4 和 5 收敛到对应于稳态影子价格 $p_{ss} < \frac{a_{i_{\text{max}}} d_{i_{\text{max}}}}{1 - d_{i_{\text{max}}}} + \frac{a_{i_{\text{max}}}}{2}$ 的全局最优速率，其中 $i_{\text{max}} = \arg \max_i r_{ij_{\text{max}}}^s$ 且 $r_{ij_{\text{max}}}^s = \max_j r_{ij}^s$。

**证明** 为了达到算法 4 的最优解，应通过公式 (3.26) 中的拉格朗日乘数求解 $r_i(n) = \arg \max_{r_i} \left( \log V_i(r_i) - p(n)r_i \right)$。

$$\frac{\partial \log V_i(r_i)}{\partial r_i} - p = S_i(r_i) - p = 0. \quad (3.26)$$

此外，公式 (3.7) 表明斜率曲率函数 $S_i(r_i)$ 在 $r_i > \max_j r_{ij}^s \approx \max_j b_{ij}$ 时是凸的。因此，当 $S_i(r_i)$ 处于其凸区域时，算法 4 和 5 保证收敛到全局最优解。因此，聚合效用函数的自然对数在 $r_i > \max_j r_{ij}^s \approx \max_j b_{ij}$ 时也收敛到全局最优解。另一方面，S 形效用函数的拐点出现在 $r_i^{\text{inf}} = b_{ij}$。对于 $\sum_{i=1}^M \max_j r_{ij}^s \ll R$，算法 4 和 5 为所有用户分配速率 $r_{ij} > b_{ij}$，并且由于 $S_{ij}(r_{ij})$ 在 $r_{ij} > r_{ij}^s \approx b_{ij}$ 时是凸的，算法可以获得最优解。公式 (3.26) 和 $S_{ij}(r_{ij})$ 在 $r_{ij} > r_{ij}^s \approx b_{ij}$ 时的凸性表明 $p_{ss} < S_{ij}(r_{ij} = \max_j b_{ij})$，其中 $S_{ij}(r_{ij} = \max_j b_{ij}) = \frac{a_{ij} d_{ij} e^{\frac{a_{ij} b_{ij}}{2}}}{1 - d_{ij}} + \frac{a_{ij}}{2}$ 且 $i_{\text{max}} = \arg \max_i b_{ij}$。

接下来，推论 3.3.4 说明了 EURA 优化可能是不稳定的。

> **推论 3.3.4** 对于 $\sum_{i=1}^M \max_j r_{ij}^s > R$ 和全局最优影子价格 $p_{ss} \approx \frac{a_{ij} d_{ij} e^{\frac{a_{ij} b_{ij}}{2}}}{1 - d_{ij}(1 + e^{\frac{a_{ij} b_{ij}}{2}})} + \frac{a_{ij} e^{\frac{a_{ij} b_{ij}}{2}}}{(1 + e^{\frac{a_{ij} b_{ij}}{2}})}$，EURA 算法 4 和 5 的解会在全局最优解附近波动。

**证明** 由引理 3.2.2 可知，对于 $\sum_{i=1}^M r_{ij}^{\text{inf}} > R$，存在 $i$ 使得最优速率 $r_{ij}^{\text{opt}} < b_{ij}$。因此，$p_{ss} \approx \frac{a_{ij} d_{ij} e^{\frac{a_{ij} b_{ij}}{2}}}{1 - d_{ij}(1 + e^{\frac{a_{ij} b_{ij}}{2}})} + \frac{a_{ij} e^{\frac{a_{ij} b_{ij}}{2}}}{(1 + e^{\frac{a_{ij} b_{ij}}{2}})}$ 是公式 (3.15) 中优化的最优影子价格。那么，第 $n$ 次迭代中影子价格 $p(n)$ 的微小变化会导致速率 $r_{ij}(n)$（即 $S_{ij}(r_{ij}) - p(n) = 0$ 的根）在第 $i$ 个用户设备的斜率曲线 $S_{ij}(r_{ij})$ 的凹凸曲率之间波动。因此，这会导致发送给基站的出价值 $w_i(n)$ 波动，进而引起从基站发送给用户设备的影子价格 $p(n)$ 摆动。因此，迭代解会在全局最优速率 $r_{ij}^{\text{opt}}$ 附近振荡。

推论 3.3.4 中的 EURA 优化不稳定性意味着 EURA 优化分配的速率不是最优的，如定理 3.3.5 所示。

> **定理 3.3.5** *对于所有基站速率 $R$，EURA 算法 4 和 5 并不收敛到最优解。*

**证明** 推论 3.3.3 和 3.3.4 揭示了 EURA 算法对于所有 $R$ 值并不收敛到全局最优解。

为了增强 EURA 算法 4 和 5 的鲁棒性，使其对于所有基站最大资源值都能收敛，需要算法在 $\sum_{i=1}^M \max_j r_{ij}^s \ll R$ 时不发生波动。为此，引入一个*波动衰减函数* $\Delta w(n)$，它可以是指数波动衰减函数 $\Delta w(n) = l_1 e^{-\frac{n}{l_2}}$ 或有理波动衰减函数 $\Delta w(n) = \frac{l_3}{n}$，其中 $l_1, l_2, l_3$ 可调整以改变出价 $w_i$ 的衰减率，该函数减少了发生波动的第 $i$ 个用户连续两次出价之间的步长，即 $w_i(n) - w_i(n-1)$。对于 $\sum_{i=1}^M \max_j r_{ij}^s > R$ 的情况，分配的速率应与 EURA 算法 4 和 5 的速率协同。

波动衰减函数可以包含在用户设备 EURA 算法 4 或基站 EURA 算法 5 中。在我们的模型中，我们将衰减函数纳入用户设备 EURA 算法 4，尽管它也可以纳入基站 EURA 算法 5。新兴的鲁棒 EURA 算法 6 和 7 以 $w_i(0) = 0$ 开始，之后每个用户设备向其服务基站发送初始出价 $w_i(1)$，基站在第 $n$ 次迭代时计算最近两次连续出价之间的差值，即 $w_i(n) - w_i(n-1)$，如果差值小于终止阈值 $\delta$ 则停止，否则计算影子价格 $p_E(n) = \frac{\sum_{i=1}^M w_i(n)}{R}$ 并将其发送给其服务的用户设备，第 $i$ 个用户设备提取其速率 $r_i$，最大化表达式 $\log \beta_i V_i(r_i) - p_E(n)r_i$，估计新出价 $w_i(n) = p_E(n)r_i(n)$，并将其发送给基站。此过程重复进行，直到第 $i$ 个用户设备的连续两次出价差值小于终止阈值 $\delta$。

### 算法 6 用户设备 EURA 鲁棒算法

```
1: 向基站发送初始出价 $w_i(1)$。
2: 循环
3:     从基站接收影子价格 $p(n)$。
4:     如果收到 eNB 的停止指令则
5:         计算速率 $r_{ij}^{\text{opt}} = \frac{w_i(n)}{p(n)}$。
6:         停止
7:     否则
8:         求解 $r_i(n) = \arg \max_{r_i} \left( \beta_i \log V_i(r_i) - p_E(n)r_i \right)$。
9:         计算新出价 $w_i(n) = p(n)r_i(n)$。
10:        如果 $|w_i(n) - w_i(n-1)| > \Delta w(n)$ 则
11:            $w_i(n) = w_i(n-1) + \text{sign}(w_i(n) - w_i(n-1))\Delta w(n)$
12:        结束如果
13:        向基站发送新出价 $w_i(n)$。
14:    结束如果
15: 结束循环
```

### 算法 7 基站 EURA 算法

```
1: 循环
2:     从用户设备接收出价 $w_i(n)$。{令 $w_i(0) = 1$ $\forall i$}
3:     如果 $|w_i(n) - w_i(n-1)| < \delta$ $\forall i$ 则
4:         分配速率，$r_i^{\text{opt}} = \frac{w_i(n)}{p(n)}$ 给用户 $i$。
5:         停止并分配速率（即 $r_i^{\text{opt}}$ 给用户 $i$）
6:     否则
7:         计算 $p_E(n) = \frac{\sum_{i=1}^M w_i(n)}{R}$
8:         向所有用户设备发送新影子价格 $p_E(n)$
9:     结束如果
10: 结束循环
```

注 3.3.6 若用户区分参数 $\beta_i$ 仅在基站可用，则影子价格 $p_E$ 变为 $\frac{p_E}{\beta_i}$。

接下来，我们解释分布式资源分配第二阶段的解决方案，其中应用速率 $r_{ij}$ 由用户设备通过算法 8 进行最优分配。第 $i$ 个用户设备利用 EURA 分配的最优速率 $r_i^{\text{opt}}$ 来求解 $\mathbf{r}_i = \arg \max_{\mathbf{r}_i} \sum_{j=1}^{N_i} (\alpha_{ij} \log U_{ij}(r_{ij}) - p_I r_{ij}) + p_I r_i^{\text{opt}}$。

```
算法 8 用户设备 IURA 算法
循环
    从 eNB 接收 $r_i^{\text{opt}}$。{通过 EURA 算法}
    求解
    $\mathbf{r}_i = \arg \max_{\mathbf{r}_i} \sum_{j=1}^{N_i} (\alpha_{ij} \log U_{ij}(r_{ij}) - p_I r_{ij}) + p_I r_i^{\text{opt}}$ {注：$\mathbf{r}_i = \{r_{i1}, r_{i2}, \dots, r_{iN_i}\}$}
    将 $r_{ij}$ 分配给第 $j$ 个应用。
结束循环
```

### 3.3.1 分布式资源分配仿真

类似于第 3.2.1 节集中式架构的仿真，考虑一个包含 $M = 6$ 个用户设备和一个基站的小区，如图 3.1 所示。用户设备同时运行一个延迟容忍型和一个实时型应用，分别建模为对数型和 S 型应用效用函数，其参数见表 2.1。参数为 $a = 5, b = 10$ 的 S 型应用效用函数表示在速率 $r = 5$ 处的阶跃函数，而参数 $a = 3, b = 15$ 表示在速率 $r = 15$ 处具有拐点的实时应用效用函数。参数 $a = 1, b = 25$ 的应用效用函数则描述了拐点在 $r = 25$ 的实时应用。对数效用函数在 $r^{\text{max}} = 100$ 且具有不同 $k_i$ 参数的情况下，代表延迟容忍型 FTP 应用。表 2.1 中应用效用函数的曲线如图 2.1 所示，从中我们可以观察到，实时应用需要一个等于拐点的最小速率，之后应用 QoS 基本得到满足。另一方面，对数效用函数即使在低速率下也能提供边际 QoS。此外，图 2.1 如预期所示，效用函数是严格递增的，且在零速率时值为零。此外，效用函数自然对数的一阶导数 $S_{ij}(r_{ij})$ 如图 3.3 所示，这反映了一阶导数为正且递减，符合引理 3.2.3。然后，将分布式资源分配解决方案算法 6、7 和 8 应用于对数型和 S 型效用函数，其使用百分比是等式 (3.14) 中的应用状态权重向量 $\boldsymbol{\alpha} = \{\alpha_{11}, \alpha_{21}, \alpha_{31}, \alpha_{41}, \alpha_{51}, \alpha_{61}, \alpha_{12}, \alpha_{22}, \alpha_{32}, \alpha_{42}, \alpha_{52}, \alpha_{62}\}$。这里，$\alpha_{ij}$ 是第 $i$ 个用户设备的第 $j$ 个应用的状态权重。

此外，$i \in \{1, \dots, 6\}$ 的聚合效用函数 $V_i(r_i)$ 如图 3.7a 所示。在接下来的仿真中，终止阈值为 $\delta = 10^{-4}$，基站资源 $R$ 以 5 个带宽单位的步长从 10 扫描到 200。同时，应用状态权重向量为 $\alpha = \{0.1, 0.5, 0.9, 0.1, 0.5, 0.9, 0.9, 0.5, 0.1, 0.9, 0.5, 0.1\}$。对于分布式资源分配算法 6、7 和 8，用户设备资源根据 EURA 优化算法中的图 3.4a 随 $R$ 的变化进行分配。最初，所有用户设备都被分配了速率，因为它们具有需要立即分配资源的实时应用，然后才能满足任何 QoS。例如，用户设备 2 包含一个实时流视频应用（表 2.1），需要立即分配资源。这些速率与集中式资源分配的速率相等；这一观察结果与第 3.4 节的结论一致，即集中式和分布式方法产生相同的速率。图 3.7b 显示了在基站 $R$ 变化下，EURA 优化算法中的用户设备出价 $\{w_i | i \in \{1, \dots, 6\}\}$。首先，基站有更多可用资源，这相当于分配了更高的用户设备资源。然而，较小的 $R$ 会导致具有严格 QoS 要求应用的用户设备出价更高以获取资源。例如，由于用户设备 2 包含一个实时流视频应用，它最初出价较高，并如图 3.4a 所示快速获得资源分配。然后，用户设备采用分布式资源分配 IURA 优化，根据应用出价在其应用内部分配资源。图 3.4b 描绘了从 IURA 优化获得的分配应用速率 $\{r_{ij} | i \in \{1, \dots, 6\} \wedge j \in \{1, 2\}\}$ 随基站资源 $R$ 变化的情况，并揭示了最初由于严格的 QoS 要求，更多资源被分配给实时应用。IURA 优化中的应用出价 $\{w_{ij} | i \in \{1, \dots, 6\} \wedge j \in \{1, 2\}\}$ 随基站最大资源 $R$ 的变化而变化。由于实时应用需要更多资源，特别是在资源稀缺时，它们的出价高于延迟容忍型应用。此外，具有更高 QoS 要求的应用，如用户设备 1 的实时流视频（红色曲线），出价更高以获取更多资源。值得注意的是，基站资源 $R$ 的丰富会降低出价值。

由于在分布式资源分配优化等式 (3.15) 和 (3.16) 的构建中采用了效用比例公平目标函数，这些算法不会为任何用户设备分配零速率；从而保证了最低 QoS。此外，基站将其大部分资源分配给实时应用，直到它们获得其效用拐点速率 $r_{ij} = b_{ij}$。然而，当基站总资源超过拐点速率之和 $\sum b_{ij}$ 时，基站也可以为延迟容忍型应用提供更多资源；当基站资源 $R$ 超过 $R = \sum b_{ij} = 105$ [10] 时，观察到分配速率增加和出价值降低的行为。此外，鲁棒算法 6 和 7 的改进体现在图 3.8 所示的影子价格波动减少中，其中衰减函数通过消除振荡来稳定资源分配。当 $R > \sum b_{ij} = 105$ 时，算法 6 和 7 相对于算法 4 和 5 也观察到类似的行为，但算法 6 和 7 在 $R < \sum b_{ij} = 105$ 时无法分配最优速率。因此，即使在资源稀缺的情况下，算法 6 和 7 也是鲁棒的。例如，由 S 型应用效用函数建模的实时应用在基站资源稀缺/丰富时出价更高/更低；因此，与出价成比例的定价为移动网络运营商提供了一种定价机制，可以在高流量负载情况下提高服务价格，以激励移动用户在网络非高峰时段使用网络。影子价格 p(n)，即所有用户和应用的单位带宽价格，与基站最大资源的关系如图 3.8 所示，该图显示了在用户数量恒定的高流量情况下，小 R 对应高价格，而在相同用户数量的低流量情况下，大 R 值对应低价格。在速率 R = {15, 25, 85, 105}（S 型效用函数的拐点）之后，影子价格的大幅下降是显著的。此外，在 $\sum_{i=1}^{k} r_{ij}^{\text{inf}}$ 处可见影子价格的大幅下降，其中 $k = \{1, 2, \dots, M\}$ 是 M 个用户设备的用户设备索引，i 是具有最大效用函数斜率 $\arg \max_i S_i(r_i)$ 的用户，在我们的案例中是用户设备 3（$b_{3j} = 15$），其次是用户设备 2（$b_{2j} = 10$），然后是用户设备 1、用户设备 5 和用户设备 6，它们具有 $S_i(r_i)$（$b_{1j} = 5, b_{5j} = 25, b_{6j} = 30$），最后是用户设备 4（$b_{4j} = 20$）。斜率差 $\Delta S_{ij} = |S_i(r_i) - S_j(r_j)|$ 越大，影子价格 p(n) 与 R 的变化就越大。

图 3.7 (a) 显示了聚合效用函数和应用效用函数 $V_i(r_i)$ 的乘积（提升到使用百分比）与用户设备速率 $r_i$（$i \in \{1, \dots, 6\}$）的关系。(b) 描绘了用户设备为获取资源而进行的出价。

### 3.3.2 分布式资源分配的MATLAB代码

这是用于生成第3.3.1节中分布式资源分配仿真的MATLAB代码。

```
%1. 主代码
syms x
global p_old
NoUE = 6;    % 用户数量
for i_rate = 1:1:39
    Rate(i_rate) = 5 + i_rate * 5 % 最大速率
    w = [10 10 10 10 10 10
    ΔUE = 1;
    for i = 1: NoUE
        time = 0;   % 为每个UE初始化
        while   (time<40)
            time = time + 1;
            t(time) = time;
            ii =i;
            ii2 =i + NoUE;
            w_oldUE(ii) = wUE(ii);
            w_oldUE(ii2) = wUE(ii2);
            R2 = r_sim(t_final, ii);
            pUE(time,ii) = UE(ii, wUE, R2);
            pUE(time,ii2) = pUE(time,ii);
            ppUE(ii) = pUE(time,ii);
            soln(ii) = fzero(@(x) ...
                utility_UE(x,ii,ppUE(ii)),[.0001 100]);
            r_optUE(ii) = max(soln(ii), r_minUE(ii));
            wUE(ii) = r_optUE(ii) * ppUE(ii);
            soln(ii2) = fzero(@(x) ...
                utility_UE(x,ii2,ppUE(ii)),[.0001 100]);
            r_optUE(ii2) = max(soln(ii2), r_minUE(ii2));
            wUE(ii2) = r_optUE(ii2) * ppUE(ii);
            if abs(w_oldUE(ii)-wUE(ii)) > (5.* ...
                exp(-0.1*time))
                wUE(ii) = w_oldUE(ii) + (5.* ...
                    exp(-0.1*time)) .* ...
                    sign(wUE(ii)-w_oldUE(ii));
            end
            if abs(w_oldUE(ii2)-wUE(ii2)) > (5.* ...
                exp(-0.1*time))
                wUE(ii2) = w_oldUE(ii2) + (5.* ...
                    exp(-0.1*time)) .* ...
                    sign(wUE(ii2)-w_oldUE(ii2));
            end
            w_simUE(time,ii) = wUE(ii);
            w_simUE(time,ii2) = wUE(ii2);
            r_simUE(time,ii) = ...
                w_simUE(time,ii)./pUE(time,ii);
            r_simUE(time,ii2) = ...
                w_simUE(time,ii2)./pUE(time,ii2);
            ΔUE = max(abs(wUE-w_oldUE));
        end
    end
    r_ssUE(i_rate,:) = r_simUE(time,:);
    w_ssUE(i_rate,:) = w_simUE(time,:);
end
%%%%%%%%%% 绘制UE速率图%%%%%%%%%%%%%%%%%%
plot(Rate,r_ss)
xlabel('Rate');
legend('UE1','UE2','UE3','UE4','UE5','UE6');
ylabel('UE rates')
%%%%%%%%%% 绘制UE出价图%%%%%%%%%%%%%%%%%%
figure;
plot(Rate,w_ss)
xlabel('Rate');
legend('UE1','UE2','UE3','UE4','UE5','UE6');
ylabel('UE bids ')
figure;
plot(Rate,time_ss,Rate,time_ss2)
xlabel('Rate');
ylabel('Iterations')
%%%%%%%%% 绘制应用速率图%%%%%%%%%%%%%%%
figure;
plot(Rate,r_ssUE)
xlabel('Rate');
legend('UE1 App1','UE1 App1','UE2 App1','UE2 App1','UE3 ... App1','UE3 App1');
ylabel('App rates')
%%%%%%%%% 绘制应用速率图%%%%%%%%%%%%%%%
figure;
plot(Rate,w_ssUE)
xlabel('Rate');
legend('UE1 App1','UE1 App1','UE2 App1','UE2 App1','UE3 ... App1','UE3 App1');
ylabel('App bids')
figure;
plot(Rate,time_ssUE);
%2. 被主代码调用
function [p] = eNodeB(w)
global p_old R
R = 180;
p = sum(w)/R;
%3. 被主代码调用
function [p] = eNodeB(w,Rate)
R = Rate;
p = sum(w)/R;
```

## 3.4 数学等价性

在此，我们展示分布式资源分配与集中式资源分配的数学等价性。图3.9显示，在集中式架构中，基站从用户设备接收其托管应用的QoS需求，然后基站相应地为所有用户设备的应用分配速率。另一方面，该问题可以通过将应用速率分配分解为两个更简单的优化来简化：首先基站为用户设备分配速率，然后用户设备再将资源分配给应用。接下来，推论3.4.1证明，式(3.13)中的集中式资源分配与式(3.15)和式(3.16)中的分布式资源分配产生相同的用户设备和应用速率，以证明它们的等价性。

![](img/94d10ea29e7a82d75694488c1acb2caa_80_0.png)

**推论 3.4.1** *式(3.15)和式(3.16)中分布式资源分配所分配的最优速率等于式(3.13)中集中式资源分配所分配的速率。*

**证明** *式(3.13)中的集中式资源分配优化可以写成式(3.12)中的对数集中式优化，即式(3.27)。对数集中式优化的拉格朗日函数可以表示为式(3.28)，其中$z \geq 0$是松弛变量，$p_T$是拉格朗日乘子。*

$$\max_{\mathbf{r}} \sum_{i=1}^{M} \beta_i \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})$$
$$\text{subject to} \sum_{i=1}^{M} \sum_{j=1}^{N_i} r_{ij} \leq R, r_{ij} \geq 0, \quad i=1,2,\dots,M, \quad j=1,2,\dots,N_i$$
$$(3.27)$$

为求解拉格朗日函数，我们对其关于$\mathbf{r}$求导，如式(3.28)所示。

$L_T(\mathbf{r}) = \left(\sum_{i=1}^{M} \beta_i \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})\right) - p_T \left(\sum_{i=1}^{M} \sum_{j=1}^{N_i} r_{ij} - R + z\right)$
$\Rightarrow \frac{\partial L_T(\mathbf{r})}{\partial r_{ij}} = 0 \Rightarrow p_T = \beta_i \alpha_{ij} S_{ij}(r_{ij})$

因此，第$i$个用户设备的第$j$个应用速率可以写成式(3.29)。

$r_{ij} = S_{ij}^{-1}\left(\frac{p_T}{\beta_i \alpha_{ij}}\right)$

利用式(3.3)，第$i$个用户设备的速率可以写成式(3.30)。

$N_i p_T = \beta_i S_i(r_i) \Rightarrow r_i = S_i^{-1}\left(\frac{N_i p_T}{\beta_i}\right)$

接下来，我们关注分布式资源分配。分布式资源分配对数EURA优化的拉格朗日函数可以写成式(3.31)，其中$z \ge 0$是松弛变量，$p_E$是拉格朗日乘子。为求解拉格朗日函数，我们对其关于$\mathbf{r}$求导。

$L_E(\mathbf{r}) = \left(\sum_{i=1}^{M} \beta_i \log V_i(r_i)\right) - p_E \left(\sum_{i=1}^{M} r_i - R + z\right) \Rightarrow \frac{\partial L_E(\mathbf{r})}{\partial r_i}$
$= \beta_i S_i(r_i) - p_E = 0 \Rightarrow p_E = \beta_i S_i(r_i)$

因此，第$i$个用户设备的速率可以写成

$r_i = S_i^{-1}\left(\frac{p_E}{\beta_i}\right)$

将式(3.3)中的$S_i$代入，我们可以写出式(3.33)。

$p_E = \beta_i \sum_{j=1}^{N_i} \alpha_{ij} S_{ij}(r_{ij})$

并且，我们得到下面的式(3.34)。

$p_E = \sum_{j=1}^{N_i} p_T = N_i p_T$

式(3.30)给出的集中式资源分配的用户设备速率$r_i$等于分布式资源分配EURA优化（给出用户设备速率）的式(3.32)；这表明集中式和分布式资源分配产生相同的用户设备速率。接下来，我们关注应用速率。式(3.18)中分布式资源分配对数IURA优化的拉格朗日函数可以表示为式(3.35)，其中$z \geq 0$是松弛变量，$p_I$是拉格朗日乘子，本质上是第$i$个用户设备所有应用的用户设备影子价格（每单位带宽的价格）。

$$L_I(r_i) = \left( \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij}) \right) - p_I \left( \sum_{j=1}^{N_i} r_{ij} - r_{ij}^{\text{opt}} + z \right) \Rightarrow \frac{\partial L_I(r_i)}{\partial r_{ij}} = \alpha_{ij} S_{ij}(r_{ij}) - p_I = 0 \Rightarrow p_I = \alpha_{ij} S_{ij}(r_{ij}) \quad (3.35)$$

将第$i$个用户设备的应用相加得到式(3.36)。

$$\sum_{j=1}^{N_i} p_I = \sum_{j=1}^{N_i} \alpha_{ij} S_{ij}(r_{ij}) \quad (3.36)$$

利用式(3.3)，我们可以写出式(3.37)。

$$\beta_i N_i p_I = \beta_i S_i(r_i) = p_E = N_i p_T \Rightarrow p_T = \beta_i p_I \quad (3.37)$$

然后，第$i$个用户设备为其第$j$个应用分配式(3.38)中的速率。

$$r_{ij} = S_{ij}^{-1} \left( \frac{p_I}{\alpha_{ij}} \right) = S_{ij}^{-1} \left( \frac{p_T}{\beta_i \alpha_{ij}} \right) \quad (3.38)$$

考虑式(3.18)的约束，第$i$个用户设备的总速率可以写成式(3.39)。

$$r_i^{\text{opt}} = \sum_{j=1}^{N_i} r_{ij} = \sum_{j=1}^{N_i} S_{ij}^{-1} \left( \frac{p_T}{\beta_i \alpha_{ij}} \right) \quad (3.39)$$

式(3.38)给出的分布式资源分配IURA优化的应用速率$r_{ij}$等于式(3.29)中集中式资源分配的应用速率；这表明集中式和分布式资源分配产生相等的应用速率。因此，式(3.15)和式(3.16)中的分布式资源分配与式(3.13)中的集中式资源分配产生相同的用户设备和应用速率。

接下来，定理3.4.2证明式(3.13)中的集中式资源分配在数学上等价于式(3.15)和式(3.16)中的分布式资源分配。

> **定理 3.4.2** *式(3.15)和式(3.16)中的分布式资源分配等价于式(3.13)中的集中式资源分配。*

**证明** 推论 3.4.1 证明了分布式和集中式资源分配方法产生相同的 UE 和应用资源。因此，式 (3.15) 和 (3.16) 中的分布式资源分配等价于式 (3.13) 中的集中式资源分配。

## 3.5 分布式还是集中式

本节简要讨论分布式资源分配和集中式资源分配哪种更优。答案取决于资源分配所应用的具体场景。对于本书出版时具备当前智能手机能力和电池寿命的现代无线系统，集中式资源分配更为可取。分布式资源分配要求在 UE 中实现 IURA。在 LTE 和 5G 调度系统中常见的几毫秒资源分配周期内执行这些计算，对智能手机来说负担过重，并会消耗设备的电池寿命。在重新竞价机制下实现鲁棒版本的分布式资源分配，会使这种情况进一步恶化。正如我们之前提到的，在重新竞价策略下，分配的资源保持最优，而让 UE 持续计算资源、发送竞价等，会进一步损耗智能手机的电池。另一方面，5G 严重依赖软件实现，*即*虚拟化，这将计算负担转移到云端，其巨大的计算能力显著有助于资源分配的实现。这种基于云的架构使得蜂窝通信系统的资源分配便于采用集中式实现。鉴于此讨论，就当前现状而言，集中式资源分配更有利于蜂窝通信系统的资源分配。另一方面，随着我们迈向 5G，多接入边缘计算（MEC）[7, 12, 17, 33–35] 等新服务可以将资源分配等计算任务分散化。在这种情况下，为 UE 分配资源的计算可以转移到 MEC 单元。这种框架显然有利于分布式架构。然而，由于资源是由 UE 请求的，虽然 MEC 和 5G 可以通过分布式资源分配运行，但问题归结为 MEC 和 UE 之间的分配，为了不让 UE 执行计算从而对其电池寿命和用户体验质量（QoE）产生不利影响，采用集中式方法仍然是更优的选择。

## 3.6 基准比较

为了评估我们提出的资源分配工作原理与其他比例公平方法，我们选择了文献 [38] 中的方法，该方法使用与式 (3.40) 相同的优化，但采用式 (3.41) 所示的加权对数函数，而非 S 形效用函数。权重因子 $w_i$ 本质上是试图将对数效用函数拟合到 S 形函数，以便利用凸性来求解优化问题。

$$\max_{\mathbf{r}} \quad \prod_{i=1}^{M} \left( \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij}) \right)^{\beta_i}$$
$$\text{subject to} \quad \sum_{i=1}^{M} \sum_{j=1}^{N_i} r_{ij} \leq R, r_{ij} \geq 0, \quad i = 1, 2, \ldots, M, \quad j = 1, 2, \ldots, N_i$$

(3.40)

为了找到对数函数的权重，我们使用 Levenberg-Marquardt 算法（LMA）[39, 40]，其主要应用于最小二乘曲线拟合。本质上，对于 $n$ 对独立/因变量数据点 $(x_i, y_i)$，LMA 优化函数 $f(x; \beta)$ 的参数 $\beta$，以最小化 $\sum_{i=1}^{n} (y_i - f(x_i; \beta))$。

$$U_i(r_i) = \chi_i \log(r_i)$$

(3.41)

为了进行比较，我们使用第 3.3.1 节中的对数和 S 形效用函数，但通过 LMA 将 S 形效用函数曲线拟合到式 (3.41) 中的加权对数函数。结果如图 3.10 所示，该图分别以深蓝色和浅蓝色条形图展示了第 3.3.1 节方法和文献 [38] 方法分配给实时应用的资源。此外，分别以黄色和棕色条形图展示了第 3.3.1 节方法和文献 [38] 方法分配给延迟容忍应用的资源。该图显示，文献 [38] 的方法分配给实时应用的资源比第 3.3.1 节的方法至少少 10%，而前者分配给延迟容忍流量的资源更多，尽管实时应用比延迟容忍流量需要更多资源。

这表明第 3.3.1 节提出的方法是应用感知的，因为它根据流量的 QoS 要求分配资源，为实时/延迟容忍应用分配更多/更少的资源。

## 3.7 本章总结

本章利用应用效用函数的概念，分别通过对数和 S 形效用函数对延迟容忍和实时应用的 QoS 要求进行建模，并利用比例公平优化的概念，创建了一种注重 QoS 的效用比例公平资源分配，该分配融合了使用和用户区分，并置于集中式架构下。本章证明了所提出的集中式资源分配的凸性，通过对偶问题的拉格朗日方法求解，并通过仿真展示了应用所提出的集中式资源分配的效果。最后，本章在一个真实网络中实现了集中式架构，以表明资源分配的缺失会导致视频流缓冲，从而降低 QoE，而资源分配的存在通过延长延迟容忍应用的下载时间消除了任何视频流缓冲，从而在不损害应用 QoS 要求的情况下提高了 QoE。此外，本章开发了由 EURA 优化（由 BS 分配 UE 速率）和 IURA 优化（由 UE 分配应用速率）组成的分布式资源分配架构。本章不仅证明了所提出的分布式资源分配的凸性，还证明了分布式资源分配在 BS 的所有资源可用性情况下并不能导致最优速率，并引入了一种分布式资源分配的变体，该变体通过衰减函数将鲁棒性融入分布式资源分配。最后，本章进行了仿真，以展示所提出的分布式资源分配在蜂窝通信系统中的应用。

### 参考文献

1.  爱立信移动报告，载于 *爱立信新闻发布*，2013
2.  H. Ekstrom，3GPP 演进分组系统中的 QoS 控制。IEEE Commun. Mag. **47**(2), 76–83 (2009)
3.  A. Kumar, A. Abdelhadi, T.C. Clancy，用于异构 M2M 上行链路的延迟高效多类数据包调度器，载于 *IEEE MILCOM*，2016
4.  Machina Research，M2M 增长需要网络规划和优化的新方法 (2015)。https://goo.gl/CDmd6M
5.  A. Sengupta, A. Abdelhadi, T.C. Clancy，保密约束下物联网上行链路网络中的性能权衡（投稿中）
6.  A. Kumar, A. Abdelhadi, T.C. Clancy，用于工业自动化中 M2M 流量的在线延迟高效数据包调度器，载于 *IEEE Systems Conference*，2016
7.  M. Ghorbanzadeh, Y. Chen, K. Ma, C. Clancy, R. McGwier，一种用于 Android 应用类别验证的神经网络方法，载于 *IEEE 计算、网络和通信会议 (ICNC)*，2013
8.  Z. Kbah, A. Abdelhadi，具有随机参数的应用在蜂窝系统中的资源分配 (2015)。abs/1507.07608
9.  Q. Fang，*Levenberg-Marquardt 方法与 Tikhonov 正则化的区别* (达特茅斯学院出版，2004)。
10. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy，*拥塞环境中的蜂窝通信系统资源分配与端到端服务质量解决方案及 MATLAB* (Springer, Berlin, 2017)
11. M. Ghorbanzadeh，拥塞和对抗环境中蜂窝通信系统的资源分配与端到端服务质量。博士论文，弗吉尼亚理工大学，2015
12. M. Ghorbanzadeh, Y. Chen, C. Clancy，通过向量量化和隐马尔可夫过程实现的细粒度端到端网络模型，载于 *IEEE 通信会议 (ICC)*，2013
13. M. Ibrahim，长期演进（LTE）系统中的信道质量指示反馈。IOSR J. Electron. Commun. Eng. **9**(2), 14–19 (2014)
14. G. T. S. . R. 8，复用和信道编码（FDD）
15. 第三代合作伙伴计划，演进的通用陆地无线接入（e-UTRA）：物理层过程（版本 8），载于 *TS 2008*
16. X. Li, Q. Fang, L. Shi，TD-LTE 系统中 CQI 反馈的有效 SINR 链路到系统映射方法，载于 *2011 IEEE 第二届计算、控制和工业工程国际会议*，第 2 卷 (2011), pp. 208–211
17. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy，蜂窝网络中一种效用比例公平无线资源块分配，载于 *IEEE 计算、网络和通信国际会议 (ICNC)*，2015
18. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy，雷达共存蜂窝网络中一种效用比例公平带宽分配，载于 *军事通信会议 (MILCOM)*，2014
19. A.J. Goldsmith, S.-G. Chua，衰落信道的自适应编码调制。IEEE Trans. Commun. **46**(5), 595–602 (1998)
20. D. Kim, B.C. Jung, H. Lee, D. K. Sung, H. Yoon，采用混合 ARQ 错误控制的蜂窝网络中的最优调制和编码方案选择。IEEE Trans. Wirel. Commun. **7**(12), 5195–5201 (2008)
21. J. Fan, Q. Yin, G.Y. Li, B. Peng, X. Zhu，用于提高下行 LTE 系统吞吐量的 MCS 选择，载于 *2011 第 20 届计算机通信和网络国际会议 (ICCCN) 论文集* (IEEE, Piscataway, 2011), pp. 1–5
22. S. Boyd, L. Vandenberghe，*面向工程应用的凸优化导论* (剑桥大学出版社, 剑桥, 2004)

# 第4章
无线资源块分配

## 4.1 引言

旨在满足现代网络服务质量要求的资源分配方法一直是许多研究的重点[1-8]。对面向服务质量的资源分配技术的关注，部分原因在于现代蜂窝系统中的智能手机同时运行着具有不同服务质量要求的应用程序。尽管许多最先进的资源分配研究[9-12]考虑了流量特性，但它们并未同时解决所有与服务质量相关的问题。第3章在效用比例公平框架下，开发了单载波无线资源分配公式，证明了该资源分配方法的最优性，并在公式中纳入了流量特性、用户类型和应用使用比例，同时在集中式和分布式架构下进行了资源分配。本章通过深入探讨无线资源块，对第3章提出的资源分配公式进行离散化，从而补充了第3章开发的集中式和分布式最优资源分配。第4.2节讨论了第3章中引用的连续优化的松弛，并提供了无线资源块分配公式及其仿真，第4.4节对本章进行了总结。

## 4.2 连续优化松弛

本节将第3章中的比例公平资源分配扩展到蜂窝通信的无线资源块分配，其中用户设备运行着延迟容忍型和实时型应用，其服务质量分别由S形和对数型应用效用函数建模。如第3章所示，该优化最大化了系统效用函数的比例公平性，同时高效地将无线资源块分配给用户设备。无线资源块分配是通过对凸连续资源分配优化（第3章）进行拉格朗日松弛[5, 6, 13-16]实现的，将无线资源块分配表述为一个整数非线性资源分配优化问题，其正整数解即为网络调度器要分配的无线资源块。拉格朗日松弛首先利用其对偶优化（第3章）求解连续资源分配优化问题。然后，连续最优资源的离散边界点反映了基站可分配给其服务用户设备的可能候选解，即无线资源块。在找到合格的候选解后，选择那些最大化效用函数比例公平性的解作为最终解。这种方法保证了最小服务质量，因为比例公平公式永远不会分配零资源。考虑如图4.1所示的具有单个基站和$M$个用户设备的小区。基站分配给第$i$个用户设备的资源称为$r_i$，用户设备效用函数表示为$U_i(r_i)$，分别为对数函数和S形函数，公式(4.1)将服务质量满意度百分比建模为$r_i$的函数。目标是找到基站在比例公平策略下分配的无线资源块，以保证用户设备的最小服务质量。在公式(4.1)中，$I_A(x)$是一个指示函数，当$x \in A$时为1，否则为0。因此，加法的第一项在效用函数为S形时$I_{\text{Sigmoidal}} = 1$，否则为0；而加法的第二项在效用函数为对数型时$I_{\text{Logarithmic}} = 1$，否则为0。

图4.1 系统模型：蜂窝网络中的单小区，一个基站覆盖$M = 6$个用户设备，每个用户设备同时运行延迟容忍型和实时型应用，分别由对数型和S形效用函数表示

$U_i(r_i|x) = c_i \left( \frac{1}{1 + e^{-a_i(r_i - b_i)}} - d_i \right) I_{\text{Sigmoidal}}(x) + \frac{\log(1 + k_i r_i)}{\log(1 + k_i r_{max})} I_{\text{Logarithmic}}(x)$

(4.1)

此外，$c_i = \frac{1+e^{a_i b_i}}{e^{a_i b_i}}$ 且 $d_i = \frac{1}{1+e^{a_i b_i}}$，并且 $U(0) = 0$ 和 $\lim_{r_i \to \infty} U(r_i|\text{Sigmoidal}) = 1$，其中后者表示在无限资源下达到100%的服务质量满意度。第2章讨论了$b_i$是公式(4.1)中S形效用函数的拐点，超过该点服务质量得到满足，低于该点服务质量则会受到不利影响。各种参数$a_i$、$b_i$、$c_i$和$d_i$直接塑造了效用函数，并等同于各种实时应用。在公式(4.1)中，参数$r_{max}$是达到100%服务质量满意度的速率，$k_i$是效用百分比随$r_i$增大而增加的速率。同时，可以验证$U(r_{max}|\text{Logarithmic}) = 1$，这意味着在提供一定量资源后，应用获得了可接受的服务质量满意度。第3章将比例公平资源分配表示为公式(4.2)，其中$\mathbf{r} = [r_1, r_2, \dots, r_M]$是一个速率向量，指定了其服务基站分配给$M$个用户设备的资源。资源分配目标函数将基站资源分配给用户设备，使得资源分配在最大化目标函数的同时，保持各个效用函数的比例公平性。第3章提到，这种资源分配公式会导致所有用户设备都获得非零资源分配，从而保证了最小服务质量。此外，第3章解释说，这种方法为运行实时应用的用户设备分配更多资源；然而，为了使资源分配方法适应LTE和5G等无线技术（这些技术分配的是离散资源，而非连续的无线资源元素），提出了公式(4.2)中的资源块分配。由于基站资源$R$有限，我们修改了该公式

23. Y. Chen, M. Ghorbanzadeh, K. Ma, C. Clancy, R. McGwier, A hidden Markov model detection of malicious Android applications at runtime, in *2014 23rd Wireless and Optical Communication Conference (WOCC)*, 2014

24. F. Kelly, A. Maulloo, D. Tan, Rate control in communication networks: shadow prices, proportional fairness and stability. J. Oper. Res. Soc. **49**(3), 237–252 (1998)

25. S. Low, D. Lapsley, Optimization flow control, I: basic algorithm and convergence. IEEE/ACM Trans. Netw. 7(6), 861–874 (1999)

26. M. Portnoy, *Virtualization Essentials* (Wiley, London, 2012)

27. IBM, x3250 m4. IBM Redbooks Product Guide, 2011

28. A. Bachmutsky, *System Design for Telecommunication Gateways* (Wiley, 2010)

29. C. Spurgeon, *Ethernet: The Definitive Guide* (O'Reilly, 2014)

30. W. Stallings, Data and computer communications, in *William Stallings Books on Computer and Data Communications*, 2013

31. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, Radar inband and out-of-band interference into LTE macro and small cell uplinks in the 3.5 GHz band, in *2015 IEEE Wireless Communications and Networking Conference (WCNC)*, 2015

32. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, Radar in-band interference effects on macrocell LTE uplink deployments in the U.S. 3.5 GHz band, in *2015 International Conference on Computing, Networking and Communications (ICNC)*, 2015

33. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, Radar interference into LTE base stations in the 3.5 GHz band. Phys. Commun. **20**, 33–47 (2016)

34. H. Shajaiah, M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, Application-aware resource allocation based on channel information for cellular networks, in *2019 IEEE Wireless Communications and Networking Conference (WCNC)* (2019), pp. 1–6

35. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, Application-aware resource allocation of hybrid traffic in cellular networks. IEEE Trans. Cogn. Commun. Netw. **3**(2), 226–241 (2017)

36. L. Chappell, G. Combs, *Wireshark Network Analysis: The Official Wireshark Certified Network Analyst Study Guide* (Protocol Analysis Institute, Chappell University, 2010)

37. A. Abdelhadi, T. Clancy, An optimal resource allocation with frequency reuse in cellular networks (2015). abs/1507.07161

38. I.-H. Hou, C.S. Chen, Self-organized resource allocation in LTE systems with weighted proportional fairness, in *2012 IEEE International Conference on Communications (ICC)*, 2012

39. K. Levenberg, A method for the solution of certain non-linear problems in least squares. Q. Appl. Math. **2**(2), 164–168 (1944)

40. D. Marquardt, An algorithm for least-squares estimation of nonlinear parameters. SIAM J. Appl. Math. **11**(2), 431–441 (1963)

在式 (4.2) 中考虑这 2 个因素。基站可用的带宽是式 (4.2) 优化问题的约束条件，而资源块分配可以通过引入另一个非线性约束来实现，即资源（解）必须为正整数。将这些约束添加到式 (4.2) 的优化问题中，就构成了一个离散资源分配优化问题。下一节将介绍离散资源块分配优化问题的公式。

$$\max_{\mathbf{r}} \prod_{i=1}^{M} U_i(r_i) \quad (4.2)$$

## 4.3 无线资源块分配优化与求解

效用比例资源块分配优化问题如式 (4.3) 所示，其中 $R$ 是服务 $M$ 个用户设备的基站可用的总资源，$\mathbf{r} = [r_1, r_2, \dots, r_M]$ 是用户设备资源块向量，$r_i$ 是分配给第 $i$ 个用户设备的资源块，其服务质量由应用效用函数 $U_i(r_i|x)$ 表示，其中 $x = \text{Sigmoidal, Logarithmic}$ 分别对应于 S 型和对数型应用效用函数。显而易见，式 (4.3) 中的非线性约束是对第 3 章所述优化问题的修改。

$$\max_{\mathbf{r}} \prod_{i=1}^{M} U_i(r_i) \quad (4.3)$$
$$\text{subject to} \sum_{i=1}^{M} r_i \leq R, r_i \geq 0, r_i \in \mathbb{N}, \quad i = 1, 2, \dots, M$$

第 3 章证明了式 (4.1) 中 S 型和对数效用函数的对数是凹的，式 (4.3) 中的连续优化问题是凸的，并且对于速率不是正整数的优化问题，存在全局最优解且易于求解。放宽式 (4.3) 中资源块分配优化的离散性约束，可以通过生成连续速率来轻松获得解，这些连续速率的全局解能使比例效用公平性最大化。接下来，第 4.2 节解释了一种操作方法，通过消除 $r_i \in \mathbb{N}$ 约束，将式 (4.3) 中的离散优化问题转换为另一个具有连续速率的优化问题。通过拉格朗日松弛法 [13, 17] 放宽式 (4.3) 中资源块分配的 $r_i \in \mathbb{N}$ 约束，式 (4.4) 即为效用比例公平连续速率分配优化问题。暂时删除式 (4.3) 的 $r_i \in \mathbb{N}$ 约束，可得到另一个易于求解的优化问题。

$$\max_{\mathbf{r}} \prod_{i=1}^{M} U_i(r_i)$$
$$\text{subject to} \sum_{i=1}^{M} r_i \leq R, r_i \geq 0, \quad i = 1, 2, \ldots, M$$
(4.4)

为了获得式 (4.4) 对偶优化问题的拉格朗日乘子，我们首先将拉格朗日函数定义为式 (4.5)，其中 $z \geq 0$ 是拉格朗日函数的松弛变量，$p$ 是拉格朗日乘子。第 3 章指出，$p$ 是 $M$ 个用户设备的单位带宽总价格。

$$L(\mathbf{r}, p) = \sum_{i=1}^{M} \log(U_i(r_i)) - p(\sum_{i=1}^{M} r_i + z - R)$$
$$= \sum_{i=1}^{M} \left( \log(U_i(r_i)) - p r_i \right) + p(R - z)$$
(4.5)

那么，$w_i = p r_i$ 是第 $i$ 个用户设备的出价，我们可以将其写为 $\sum_{i=1}^{M} w_i = p \sum_{i=1}^{M} r_i$。接下来，对偶优化问题如式 (4.6) 所示。

$$\min_{p} \max_{\mathbf{r}} L(\mathbf{r}, p)$$
$$\text{subject to} \quad p \geq 0$$
(4.6)

值得注意的是，$\sum_{i=1}^{M} (\log(U_i(r_i)) - p r_i)$ 关于 $r_i$ 的可分离性导致 $\max_{\mathbf{r}} \sum_{i=1}^{M} (\log(U_i(r_i)) - p r_i) = \sum_{i=1}^{M} \max_{r_i} (\log(U_i(r_i)) - p r_i)$，因此式 (4.6) 中的对偶问题可以表示如下：

$$\min_{p} \sum_{i=1}^{M} \max_{r_i} \left( \log(U_i(r_i)) - p r_i \right) + p(R - z)$$
$$\text{subject to} \quad p \geq 0$$
(4.7)

我们可以通过拉格朗日乘子法求解式 (4.7) 中的优化问题。由于 $\frac{\partial \max_{\mathbf{r}} L}{\partial p}$ 和 $\sum_{i=1}^{M} w_i = p \sum_{i=1}^{M} r_i$，可得式 (4.8)。

$$p = \frac{\sum_{i=1}^{M} w_i}{R - z}$$
(4.8)

值得注意的是，当 $z = 0$ 时，影子价格 $p$ 最小，此时 $\sum_{i=1}^{M} w_i = pR$。本质上，式 (4.4) 以类似于第 3 章的方式被分解为针对用户设备和基站的两个更简单的优化问题。那么，第 $i$ 个用户设备的优化问题可以表示为

$$\max_{r_i} \quad \log U_i(r_i) - pr_i$$
$$\text{subject to} \quad p \geq 0, r_i \geq 0, \quad i = 1, 2, \dots, M$$
(4.9)

此外，基站的优化问题可以表示为式 (4.10)。解 $r_i(n) = \arg \max_{r_i} \left( \log U_i(r_i) - p(n)r_i \right)$ 是使方程 $\frac{\partial \log U_i(r_i)}{\partial r_i} = p(n)$ 成立的 $r_i$ 值，几何上，这是水平线 $y = p(n)$ 与第 $i$ 个用户设备的曲线 $y = \frac{\partial \log U_i(r_i)}{\partial r_i}$ 的交点。式 (4.4) 优化目标函数中的效用比例公平性，对于式 (4.9) 的用户设备优化和式 (4.10) 的基站优化都得到了保证。这些优化问题的求解算法在算法 9 和 10 中给出，其开发过程在第 3 章中针对连续资源分配问题已完成。

$$\min_{p} \max_{\mathbf{r}} L(\mathbf{r}, p)$$
$$\text{subject to} \quad p \geq 0$$
(4.10)

算法 9 和 10 从每个用户设备向其服务基站发送初始出价 $w_i(1)$ 开始，基站计算前两次接收出价的差值。如果差值的绝对值小于阈值 $\delta$，算法终止操作并退出；否则，基站通过公式 $p(n) = \frac{\sum_{i=1}^{M} w_i(n)}{R}$ 计算新的影子价格，并将其发送给其服务的用户设备。然后，用户设备使用影子价格找到使 $\log U_i(r_i) - p(n)r_i$ 最大化的连续速率 $r_i$，并用于计算新的出价 $w_i(n) = p(n)r_i(n)$ 发送给基站。与第 3 章类似，使用了鲁棒算法来确保连续速率分配算法对于所有基站带宽 $R$ 的收敛性。使用收敛度量 $w(n) == l_1 e^{-\frac{n}{l_2}}$ 来减小连续出价之间的步长。这里，调整参数 $l_1, l_2, l_3$ 或 $\Delta w(n) = \frac{l_3}{n}$ 会使出价和速率相应变化。第一个衰减函数产生指数衰减。波动衰减函数可以包含在算法 9（用户设备端）或算法 10（基站优化）中。本节中，我们将衰减函数放在用户设备算法 9 中。影子价格 $p(n)$ 的波动在每次迭代 $n$ 中减小，并收敛到与最优速率相关的最优影子价格。

### 算法 9 用户设备算法（来自第 3 章）
1: 向基站发送初始出价 $w_i(1)$。
2: 循环
3:     从基站接收影子价格 $p(n)$。
4:     如果收到基站的停止信号，则
5:         计算速率 $r_i^{\text{opt}} = \frac{w_i(n)}{p(n)}$。
6:         停止
7:     否则
8:         计算新出价 $w_i(n) = p(n)r_i(n)$。
9:         如果 $|w_i(n) - w_i(n-1)| > \Delta w(n)$ 则
10:            $w_i(n) = w_i(n-1) + \text{sign}(w_i(n) - w_i(n-1))\Delta w(n)$。
11:        结束如果
12:        向基站发送新出价 $w_i(n)$。
13:    结束如果
14: 结束循环

### 算法 10 基站算法（来自第 3 章）
1: 循环
2:     从用户设备接收出价 $w_i(n)$。{令 $w_i(0) = 1 \ \forall i$}
3:     如果对所有 $i$ 都有 $|w_i(n) - w_i(n-1)| < \delta$ 则
4:         停止并计算速率 $r_i^{\text{opt}} = \frac{w_i(n)}{p(n)}$。
5:     否则
6:         计算 $p(n) = \frac{\sum_{i=1}^M w_i(n)}{R}$。
7:         向所有用户设备发送新的影子价格 $p(n)$。
8:     结束如果
9: 结束循环

在通过算法 9 和 10 找到等效的松弛连续速率分配优化问题式 (4.4) 的连续速率后，我们专注于寻找离散资源作为式 (4.3) 中资源块分配优化问题的解。下一节将介绍一种将连续资源映射到可行离散资源块的方法。这基于从最优连续资源中提取的一系列可行候选解来解决式 (4.3) 中的离散优化问题。根据第 3 章，应用效用函数对于延迟容忍流量是对数型的，对于实时流量是 S 型的，两者的对数都是凹的；这意味着优化问题存在全局最优解，即基站分配给用户设备的速率。例如，假设一个具有 1 个基站和 $M$ 个用户设备的 LTE 系统的比例公平优化问题为 $U(\mathbf{r}) = U(r_1, \dots, r_M) = \prod_{i=1}^M U_i(r_i)$，已证明其存在全局最优解 $[r_{c1}, \dots, r_{cM}]$，其中 $[r_{c1}, \dots, r_{cM}] = \underset{\mathbf{r}}{\text{argmax}} \prod_{i=1}^M U_i(r_i)$。$[r_{c1}, \dots, r_{cM}]$ 是从算法 9 和 10 获得的连续最优速率向量。接下来，我们考虑 $U(r_1, \dots, r_M)$ 的 $M$ 维域中的所有离散点作为可能值的笛卡尔积。例如，如果用户设备资源 $r_i$ 的值范围从 1 到 100，则存在 $100^M$ 个可行离散速率。显然，穷举

随着系统规模的增长，搜索可能的离散资源在计算上变得复杂。为了克服这种复杂性，我们可以关注连续最优速率的邻域，即对于速率向量的每个分量，选择低于连续速率的下界（向下取整函数）整数点和高于连续速率的上界（向上取整函数）整数点。这将离散速率候选的数量减少到 $2^M$ 个序列，与原始的 $100^M$ 个点相比，计算复杂度大大降低。这种方法对应于定位连续速率的下界和上界，即 $\lfloor r_{c1} \rfloor, \dots, \lfloor r_{cM} \rfloor$ 和 $\lceil r_{c1} \rceil, \dots, \lceil r_{cM} \rceil$。候选离散速率是 $M$ 维向量，其元素是等效连续速率的下界或上界，从而产生 $2^M$ 个可行的 RB 向量。对于仅有 2 个 UE 的系统，效用函数是一个二维点的曲面，其坐标 $r_1$ 和 $r_2$ 为实数，等效于分配给 $U_1(r_1)$ 和 $U_2(r_2)$ 的连续速率。速率必须转换为离散点，以便 RB 分配是切实可行的。尽管在 $U(r_1, r_2)$ 域的 $r_i$ 轴上存在许多有效的离散点，但专注于 $[r_1, r_2]$ 的边界点会得到 4 个整数点：$[\lfloor r_1 \rfloor, \lfloor r_2 \rfloor]$、$[\lceil r_1 \rceil, \lfloor r_2 \rfloor]$、$[\lfloor r_1 \rfloor, \lceil r_2 \rceil]$ 和 $[\lceil r_1 \rceil, \lceil r_2 \rceil]$。这些边界点（最接近连续速率 $r_1$ 和 $r_2$ 的整数）是 4 种组合（4 种离散速率，分别为红色、绿色、黄色和青色），最接近蓝色的连续点。因此，搜索空间仅限于这 4 个边界点，而不是无线系统效用函数曲面上所有可能的离散点。为了进一步限制搜索空间，我们考虑连续优化约束 $\sum_{i=1}^M r_i \leq R$。虽然上述边界点最接近最优连续解，但由于向下和向上取整操作，它们可能违反此约束。因此，我们评估并选择满足此要求的候选边界点。

从式 (4.4) 优化中获得的连续速率中提取 RB 候选的方法如算法 11 所示。我们观察到，在定位 RB 候选后，我们评估每个候选的优化效用，并存储那些使效用函数最大化的候选。算法 11 将小于一个单位带宽的连续速率在向上取整和向下取整时都映射为 1，因为在比例公平策略下，分配 1 个单位的 RB 是最小的可能离散资源分配，从而避免了零资源分配。有趣的是，许多应用不需要大量资源，对于这些应用，离散速率可以映射到 RB 1。这种方法为连续速率序列生成了相等的离散序列。另一方面，该算法可以生成大量的 RB 序列，为基站分配资源提供了更多选择和更高的灵活性。这在具有多个基站的场景中尤为重要，因为基站可以为 UE 分配不同的 RB，从而减少小区内和小区间干扰。下一节将展示算法 10、9 和 11 的仿真结果。

### 4.3.1 无线资源块分配仿真结果

本节研究了应用于图 4.1 所示的具有 6 个 UE 和 1 个基站的代表性场景的算法 10、9 和 11。每个 UE 运行 1 个应用，其中 3 个应用是延迟容忍型的，另外 3 个是实时应用。考虑了参数为 $a = 5, b = 10$ 的 S 形效用函数来建模 VoIP，参数为 $a = 3, b = 20$ 的 S 形效用函数来演示实时标准流视频，参数为 $a = 1, b = 30$ 的 S 形效用函数来描述高清视频应用，以及参数为 $k = \{15, 3, 0.5\}$ 的对数效用函数来建模 FTP 服务。效用函数与 RB 的关系如图 4.2a 所示。绘制的 6 个应用效用函数对应于图 4.1 中 6 个 UE 上运行的应用，其中 6 个 UE 由基站服务。UE 1、2 和 3 运行由 S 形效用函数表示的实时应用，UE 4、5 和 6 运行由对数效用函数建模的延迟容忍型应用。目标是基站将 RB 分配给 UE。图 4.2a 中的红色 S 形函数显示了高清视频应用（拐点 30）。绿色 S 形函数建模标准流视频，蓝色代表 VoIP 应用。图 4.2a 显示，在超过拐点后，效用 QoS 百分比约为 100%（参考第 2 章）。紫色、青色和黄色对数效用函数分别是 FTP 应用，按其延迟容忍行为的升序排列。例如，对于相同的速率，黄色曲线所示的效用函数位于其他对数函数曲线之下，这表示较低的 QoS 满意度。我们将离散 RB 分配优化放宽为易于求解的连续速率分配优化。放宽的连续资源分配中等效于 RB 分配的效用函数如图 4.3b 所示。比较图 4.2a 和 4.3b，我们看到连续优化松弛生成的效用函数紧密跟随离散效用函数，使得 RB 分配类似于资源分配优化连续版本的采样。

## 4 无线资源块分配

![](img/94d10ea29e7a82d75694488c1acb2caa_97_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_97_1.png)

图 4.2 (a) 表示其中一个 UE 的效用函数；其中 3 个应用是延迟容忍型的，另外 3 个是实时应用。(b) 显示了连续优化效用函数，其中水平轴是连续速率。(a) RRB 与可用总资源。(b) 连续优化效用函数

## 4.3 无线资源块分配优化与求解

![](img/94d10ea29e7a82d75694488c1acb2caa_98_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_98_1.png)

图 4.3 (a) 显示了放宽优化的连续资源分配：红色、绿色和蓝色曲线分别代表 UE 1、2 和 3 上的 VoIP、标准流视频和高清视频应用。此外，青色、紫色和黄色曲线建模了分配给 UE 4、5 和 6 上 FTP 应用的资源。(b) 显示了放宽优化的连续资源分配与基站带宽的关系

在这里，我们考虑两种场景，一种是 $R = 50$，另一种是 $50 \leq R \leq 100$。在第一种场景中，基站资源可用性为 $R = 50$ 且 $n = 35$。图 4.3a 显示了分配给 6 个 UE 的连续资源与放宽连续资源分配优化的算法迭代次数的关系，并且算法优先考虑 S 形应用效用函数而非对数效用函数。值得注意的是，在资源分配稳定后，资源高于 S 形效用函数的拐点；然而，这取决于基站是否有足够的资源来满足 S 形效用函数拐点所描绘的需求；否则，应用的 QoS 将严重受损。

```
**算法 11 资源块分配**
循环
    $r_i$ 的连续值为 $r_i^{opt}$。{将小于单位的连续速率的下界映射为一个单位。}
    计算 $r_i$ 的上界和下界。
结束循环
列出所有可以从下界和上界获得的可能序列。
如果离散速率之和超过 $R$ 则
    消除该离散速率序列。
否则
    将该离散速率序列存储为 RB 分配的候选。
结束如果
循环
    计算存储的 RB 候选的系统效用。
    存储使效用最大化的 RB。
结束循环
```

## 4.3 无线资源块分配优化与求解

在算法的多次迭代过程中，用户设备的竞价/资源是成比例的，这意味着更高的竞价会产生更高的用户设备速率。同样，时延容忍型应用在算法初始阶段会出价更高。为了评估所提方法在分配资源块方面的性能，考虑以下仿真：进行40次迭代，基站速率 $R$ 在50–100范围内以单位步长变化。与图4.3a类似，基站将大部分资源分配给运行实时应用的用户设备。该过程持续进行，直到这些应用的效用函数达到其拐点；然而，如果 $R$ 小于拐点之和，实时用户设备获得的资源将少于其拐点速率，这会对应用的服务质量产生不利影响。另一方面，当基站速率 $R$ 超过拐点速率之和时，基站会为运行时延容忍型应用的用户设备分配更多资源。在本次仿真中，当基站带宽超过65个单位时，就会出现这种情况。

此外，我们观察到用户设备会随着基站资源的变化而调整竞价。随着基站资源的增长，用户设备的竞价会变小，如图4.4a所示，其中较高的竞价对应较高的速率，并且用户设备的竞价随着基站带宽的增加而急剧下降。此外，增加基站带宽 $R$ 会降低用户设备的竞价和影子价格，因为 $R$ 越高，用户设备的竞价越低，影子价格也越低。图4.4b显示了使用算法11，随着基站可用带宽的变化，资源块如何分配给用户设备。由于大多数现代通信网络（如LTE）利用离散速率（即资源块）来分配无线资源，正是资源块的分配使得连续速率资源分配变得实用。当资源稀缺时，运行实时应用的用户设备最初会获得更多的资源块。另一方面，增加 $R$ 使得基站也能为运行时延容忍型应用的用户设备分配更多的资源块。接下来，我们查看表4.1中任意基站带宽 $R$ 的连续和资源块分配情况，例如，第一列是任意基站带宽 $R$，第二列是一个6维连续速率向量，其第 $i$ 个元素是通过松弛连续速率分配优化分配给第 $i$ 个用户设备的资源，最后一列是一个离散的6维向量，其第 $i$ 个元素是使用算法11分配给第 $i$ 个用户设备的资源块。如我们所见，一个最优的连续速率可以映射到一个或多个资源块，这为基站提供了从可行离散分配池中选择资源块的灵活性。当系统中存在多个基站以改善小区间和小区内干扰时，这很有帮助。

如表4.1所示，对于基站带宽为100的情况，松弛连续速率分配优化将资源最优地分配给6个用户设备，速率为 [11.57, 21.57, 33.58, 7.72, 10.36, 15.21]，最大化了效用比例公平性。另一方面，对于此基站速率，有8种可行的资源块分配方案；它们是 [11, 21, 33, 8, 11, 16]、[11, 21, 33, 8, 11, 15]、[11, 21, 33, 8, 10, 16]、[11, 21, 33, 8, 10, 15]、[11, 21, 33, 7, 11, 16]、[11, 21, 33, 7, 11, 16]、[11, 21, 33, 7, 10, 16] 和 [11, 21, 33, 7, 10, 15]，每一种都是可能的资源块分配；然而，基站速率为50时，产生的连续资源分配为 [10.46, 20.46, 24.21, 9.13, 9.13, 9.13]，离散资源块分配为 [10, 20, 17, 1, 1, 1]。最后，让我们考虑资源块算法11的计算复杂度。由于分配给第 $i$ 个用户设备效用函数 $U_i$ 的每个连续速率 $r_i$ 至少有1个、最多有2个可能的边界点。因此，对于 $M$ 个用户设备，该算法的计算复杂度最多为 $O(2^M)$。这并非所有 $2^M$ 种连续速率下界和上界的可能组合；因此，一些最初可行的离散资源块候选方案未被包含，因为它们在优化约束中违反了基站可用资源。排除违反松弛连续优化资源约束的资源块序列显著提高了计算复杂度。假设每个用户设备有 $n$ 个可能的资源块分配，对于 $M$ 个用户设备，计算复杂度从 $O(n^M)$ 降低到最多 $O(2^M)$。对于一个包含100个资源块分配可能性和100个用户设备的基站，这将计算量从 $10^{200}$ 减少到仅 $2^{100}$，如图4.5所示。此外，该算法性能良好。在基站带宽以1为步长从50变化到100的情况下，运行时间为16秒。

### 4.3.2 资源块分配MATLAB代码

此代码是第4.3.1节中介绍的资源块分配求解算法仿真的MATLAB实现。

```
1  %1. 基站算法。
2  %M=基站覆盖下的用户设备数量。
3  %k=对数效用参数。
4  %a,b,c,d=S形效用参数。
5  %eNRate=基站速率
6  %r_UE=连续用户设备速率。
7  %p=影子价格。
8  %w=竞价
9  %----------------------------------
10 %初始化
11 M=6;
12 k=[15 3 0.5];
13 a=[3 3 1];
14 b=[10 20 30];
15 c=(1+exp(a.*b))./(exp(a.*b));
16 d= 1./(1+exp(a.*b));
17  eNRate=50:100;
18  r_UE=1:100;
19  rM=max(r_UE);
20  MxItr=40;
21  r_inflection = [b zeros(1,size(a,2))];
22  r_min=zeros(1,M);
23  %用户设备效用 vs. 用户设备连续速率。
24  [SgUt,LgUt]=UeUtFn(k,a,b,c,d,r_UE,rM);
25  %计算连续用户设备速率、影子价格和竞价。
26  for RtIn=1:length(eNRate)
27      %初始竞价
28      w=10*ones(1,M);
29      n=1;
30      while (n<MxItr)
31          w_old=w;
32          p(n)=eNB_Rt(w,eNRate(RtIn));
33          for i=1:M
34              r_opt(i)=max(fzero(@(x) ...
35                  utility(x,i,p(n),k,a,b,d),[.01 1000]),r_min(i));
36              w(i)=r_opt(i)*p(n);
37              if abs(w_old(i)-w(i))>(5.*exp(-0.1*n))
38                  w(i)=w_old(i)+(5.*exp(-0.1*n)).*sign(w(i)-w_old(i));
39            end
40        end
41        Sp(RtIn,n)=p(n);
42        w_sim{RtIn}(n,:)=w;
43        r_sim{RtIn}(n,:)=w./p(n);
44        n=n+1;
45    end
46    %计算资源块。
47    RsBl{RtIn}=DscrtRte(r_sim{RtIn}(end,:),eNRate(RtIn));
48 end
49 %绘图
50 n=n-1;
51 UtPl(r_UE,SgUt,LgUt,n,r_sim,w_sim,Sp,eNRate,RsBl);
52 %2.用户设备效用 vs. 用户设备连续速率。
53 %k=对数效用参数。
54 %c,d=S形效用参数。
55 %r_UE=连续用户设备速率。
56 %------------------------------------------
57 function [SgUt,LgUt]=UeUtFn(k,a,b,c,d,r_UE,rM)
58     format long;
59     syms x
60     for i=1:length(c)
61         SgUt(i,:)=c(i).*(1./(1+exp(-a(i).*(x-b(i))))-d(i));
62     end
63     for i=1:length(k)
64         LgUt(i,:)=log(k(i).*x+1)./(log(k(i).*rM+1));
65     end
66     SgUt=subs(SgUt,x,r_UE);
67     LgUt=subs(LgUt,x,r_UE);
68 end
69 %3. 影子价格计算。
70 %w=竞价
71 %eNRate=基站速率
72 %p=影子价格。
73 %------------------------------------------
74 function p=eNodeB(w,eNRate)
75     p=sum(w)/eNRate;
76 end
77 %4. 获取连续速率。
78 %k=对数效用参数。
79 %a,b,c,d=S形效用参数。
80 %r_UE=连续用户设备速率。
81 %------------------------------------------
82 function f=utility(x,i,p,k,a,b,d)
83     for j=1:length(a)
84         m(j)=exp(-a(j).*(x-b(j)));
85         dy_sig(j)=a(j).*m(j)./((1+m(j)).*(1-d(j).*(1+m(j))));
86         dy_log(j+length(a))=k(j)./((1+k(j).*x).*log(1+k(j).
87         *x));
88         dy(j)=dy_sig(j);
89         dy(j+length(a))=dy_log(j+length(a));
90     end
91     f=dy(i)-p;
92 end
```

### 表4.1 基站速率100和50时的连续速率分配与资源块分配

前者产生8种可能的离散速率分配，而后者仅产生1种离散资源分配。

| R | $r_i$ | RB |
|---|---|---|
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 8, 11, 16 |
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 8, 11, 15 |
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 8, 10, 16 |
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 8, 10, 15 |
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 7, 11, 16 |
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 7, 11, 16 |
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 7, 10, 16 |
| 100 | 11.57, 21.57, 33.58, 7.72, 10.36, 15.21 | 11, 21, 33, 7, 10, 15 |
| 50 | 10.46, 20.46, 24.21, 9.13, 9.13, 9.13 | 10, 20, 17, 1, 1, 1 |

### 计算复杂度与用户设备数量的关系

图4.5 计算复杂度：红色曲线描绘了半对数计算复杂度与用户设备数量的关系，考虑了不违反约束的序列可能性。蓝色曲线是未考虑违反约束序列的半对数计算复杂度。

## 4 无线资源块分配

## 4.3 无线资源块分配优化与求解

```matlab
%5. 离散速率分配。
%DsUp=连续速率的上取整
%DsDn=连续速率的下取整
%BndPnt=每个连续速率可能的上取整和下取整值。
%DsCmb=可能的离散速率。
%VlDsCmb=有效的离散候选速率。
%VlRt=有效的离散速率索引。
%RsBl=能给出最大效用的可能资源块。
%------------------------------------------
function RsBl=DscrteRte(CntRt,eNR)
    DsUp=ceil(CntRt);
    DsDn=floor(CntRt);
    DsDn(find(DsDn==0))=1;
    BndPnt=[DsUp;DsDn];
    C=mat2cell(BndPnt,size(BndPnt,1),ones(size(BndPnt,2),1));
    DsCmb=CmbFn(C{:});
    RtSum=sum(DsCmb,2);
    VlRt=find(sum(RtSum,2)<=eNR);
    VlDsCmb=DsCmb(VlRt,:);
    PrpFr=UtCl(VlDsCmb);
    RsBl=VlDsCmb(find(PrpFr==max(PrpFr)),:);
end
%6. 离散分配的可能性。
%varargin=需要求其组合的输入向量。
%Cmb=输入向量的组合。
%------------------------------------------
function Cmb = CmbFn(varargin)
    error(nargchk(1,Inf,nargin)) ;
    q =~cellfun('isempty',varargin) ;
    if any(~q),
        warning('Empty inputs result in an empty ... output.') ;
        Cmb = zeros(0,nargin) ;
    else
        ni = sum(q) ;
        argn = varargin{end} ;
        if ischar(argn) && (strcmpi(argn,'matlab') || ...
                strcmpi(argn,'john')),
            ni = ni-1 ;
            ii = 1:ni ;
            q(end) = 0 ;
        else
            ii = ni:-1:1 ;
        end
        if ni==0,
            Cmb = [] ;
        else
            args = varargin(q) ;
            if ni==1,
                Cmb = args{1}(:) ;
            else
                [Cmb{ii}] = ndgrid(args{ii}) ;
                Cmb = reshape(cat(ni+1,Cmb{:}),[],ni) ;
            end
        end
    end
end
end
end
%7. 计算效用函数。
%-----------------------------------
function PrpFr=UtCl(VlDsCmb)
    k=[15 3 0.5];
    a=[3 3 1];
    b=[10 20 30];
    c=(1+exp(a.*b))./(exp(a.*b));
    d= 1./(1+exp(a.*b));
    rM=100;
    for j=1:size(VlDsCmb,1)
        for i=1:length(a)
            Utl(i) = c(i).*(1./(1+exp(-a(i).*(VlDsCmb(j,i)
                -b(i))))-d(i));
        end
        for i=1:length(k)
            Utl(length(a)+i)=log(k(i).*VlDsCmb(length(a)+i)+1)
                ./(log(k(i).*rM+1));
        end
        PrpFr(j)=sum(abs(log(Utl)));
        Utl=0;
    end
end
%8. UE效用图
%r_UE=连续的UE速率。
%-----------------------------------
function UtPl(r_UE,SgUt,LgUt,n,rCn,wB,Sp,eNRate,RsBl)

    figure(1);
    plot(r_UE,SgUt);
    hold on;
    plot(r_UE,LgUt);
    hold off;
    title('UE效用与连续速率的关系');
    ylabel('\itU_i(r_i)');
    xlabel('\itr_i');
    %绘制效用的对数与连续速率的关系图。
    figure(2);
    plot(r_UE,log(SgUt));
    hold on;
    plot(r_UE,log(LgUt));
    hold off;
    title('UE效用的对数与连续速率的关系');
    ylabel('\itlog(U_i(r_i))');
    xlabel('\itr_i');
    %绘制效用与离散速率的关系图。
    figure(3);
    for i=1:(length(r_UE)-1)
        plot([r_UE(i) r_UE(i+1)],[SgUt(:,i) SgUt(:,i)]);
        plot([r_UE(i) r_UE(i+1)],[LgUt(:,i) LgUt(:,i)]);
        hold on;
    end
    plot([r_UE(end) r_UE(end)+1],[SgUt(:,end) SgUt(:,end)]);
    plot([r_UE(end) r_UE(end)+1],[LgUt(:,end) LgUt(:,end)]);
    hold off;
    title('UE效用与资源块的关系');
    ylabel('\itU_i(r_i)');
    xlabel('\itr_i');
    figure(4);
    %绘制效用的对数与连续速率的关系图。
    for i=1:(length(r_UE)-1)
        plot([r_UE(i) r_UE(i+1)],[log(SgUt(:,i)) ...
            log(SgUt(:,i))]);
        plot([r_UE(i) r_UE(i+1)],[log(LgUt(:,i)) ...
            log(LgUt(:,i))]);
        hold on;
    end
    plot([r_UE(end) r_UE(end)+1],[log(SgUt(:,end)) ...
        log(SgUt(:,end))]);
    plot([r_UE(end) r_UE(end)+1],[log(LgUt(:,end)) ...
        log(LgUt(:,end))]);
    hold off;
    title('UE效用的对数与资源块的关系');
    ylabel('\itlog(U_i(r_i))');
    xlabel('\itr_i');
    %绘制分配的连续速率与迭代次数的关系图。
    figure(5);
    plot(1:n,rCn{1});
    title('UE分配的连续速率与迭代次数的关系');
    ylabel('\itr_i(n)');
    xlabel('迭代次数 (\itn)');
    %绘制UE出价与迭代次数的关系图。
    figure(6);
    plot(1:n,wB{1});
    title('UE出价与迭代次数的关系');
    ylabel('\itw_i(n)');
    xlabel('迭代次数 (\itn)');
    %绘制影子价格与迭代次数的关系图。
    figure(7);
    plot(1:n,Sp(1,:));
    title('影子价格与迭代次数的关系');
    ylabel('\itp(n)');
    xlabel('迭代次数 (\itn)');
    %绘制UE速率、UE出价和影子价格与基站速率的关系图。
    UE_ER=[];
    W_ER=[];
    Sp_ER=[];
    RsBl_ER=[];
    for i=1:length(eNRate)
        UE_ER=[UE_ER ; rCn{i}(end,:)];
        W_ER=[W_ER ; wB{i}(end,:)];
        Sp_ER=[Sp_ER ; Sp(i,end)];
        RsBl_ER=[RsBl_ER ; RsBl{i}(1,:)];
    end
    figure(8);
    plot(eNRate,UE_ER);
    title('UE连续速率与eNB速率的关系');
    ylabel('\itr_i');
    xlabel('\itR');
    figure(9);
    plot(eNRate,W_ER);
    title('UE出价与eNB速率的关系');
    ylabel('\itw_i');
    xlabel('\itR');
    figure(10);
    plot(eNRate,Sp_ER);
    title('影子价格与eNB速率的关系');
    ylabel('\itp');
    xlabel('\itR');
    figure(11);
    plot(eNRate,RsBl_ER);
    title('资源块与eNB速率的关系');
    ylabel('资源块');
    xlabel('\itR');
end
```

## 4.4 本章小结

本章研究了一种采用比例公平策略的资源块分配优化，旨在将资源分配给用户设备。我们将资源块分配建模为一个难以求解的整数优化问题。为了找到解决方案，我们利用拉格朗日松弛法，将离散的资源块分配优化问题转化为连续速率分配的凸优化问题，并通过对偶问题的拉格朗日乘子法求解。松弛后的连续速率分配解是一系列由基站分配给用户设备的速率。当连续速率被分配给用户设备后，我们通过使用计算出的连续速率上下紧邻的离散边界点来逼近原始的离散资源块优化问题。这些值以较小的计算复杂度生成了一系列候选离散速率，即用户设备的资源块。此外，我们评估了满足松弛连续速率分配优化约束条件的候选资源块，并从中选出满足约束条件的、能使比例公平效用函数最大化的资源块。这些资源块构成了用户设备的一组可行离散资源块。我们研究了解决方案算法对可用基站带宽变化的敏感性。我们发现，随着基站资源的增加，用户设备的出价和影子价格都会下降。此外，我们解释了所提出的优化方法优先考虑具有实时应用的用户设备。进一步地，我们解释了当基站带宽超过松弛连续资源分配优化中的拐点之和时，它会为运行延迟容忍型应用的用户设备分配更多资源。最后，我们发现该资源块分配算法的计算效率为 $O(2^M)$ 量级，而多项式复杂度的算法则不具备此优势。

### 参考文献

1.  H. Shajaiah, A. Abdelhadi, C. Clancy, 4G-LTE中公共安全与商业用户之间的频谱共享，发表于 *IEEE国际计算、网络与通信会议 (ICNC)*，2014年
2.  H. Shajaiah, A. Abdelhadi, C. Clancy, 4G-LTE中基于载波聚合的效用比例公平资源分配，发表于 *IEEE军事通信会议 (MILCOM)*，2013年
3.  M. Yokoo, E. Durfee, T. Ishida, K. Kuwabara, 分布式约束满足问题：形式化与算法。IEEE Trans. Knowl. Data Eng. **10**(5), 673–685 (1998)
4.  M. Andrews, K. Kumaran, K. Ramanan, A. Stolyar, P. Whiting, R. Vijayakumar, 在共享无线链路上提供服务质量。IEEE Commun. Mag. **39**(2), 150–154 (2001)
5.  M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, *《拥塞环境中的蜂窝通信系统资源分配与端到端服务质量解决方案（MATLAB实现）》* (Springer, Berlin, 2017)
6.  M. Ghorbanzadeh, 拥塞和对抗环境中蜂窝通信系统的资源分配与端到端服务质量。博士论文，弗吉尼亚理工大学，2015年
7.  H. Shajaiah, M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 基于信道信息的蜂窝网络应用感知资源分配，发表于 *2019 IEEE无线通信与网络会议 (WCNC)*，第1–6页，2019年
8.  M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 蜂窝网络中混合流量的应用感知资源分配。IEEE Trans. Cogn. Commun. Netw. **3**(2), 226–241 (2017)
9.  J. Lee, R. Mazumdar, N. Shroff, 互联网中多类别服务的非凸优化与速率控制。IEEE/ACM Trans. Netw. **13**(4), 827–840 (2005)
10. A. Abdelhadi, C. Clancy, 4G-LTE中资源分配的效用比例公平方法，发表于 *IEEE国际计算、网络与通信会议 (ICNC), CNC研讨会*，2014年
11. A. Abdelhadi, C. Clancy, 4G-LTE中混合流量的鲁棒最优速率分配算法与定价策略，发表于 *IEEE个人、室内与移动无线电通信国际研讨会 (PIMRC)*，2013年
12. A. Abdelhadi, C. Clancy, J. Mitola, 4G-LTE中多应用用户的资源分配算法，发表于 *ACM宽带认知无线电架构研讨会 (MobiCom Workshop CRAB)*，2013年
13. K. Kiwiel, T. Larsson, P. Lindberg, 通过球步子梯度法进行拉格朗日松弛。Math. Oper. Res. **32**(3), 669–686 (2007)
14. Y. Chen, M. Ghorbanzadeh, K. Ma, C. Clancy, R. McGwier, 运行时恶意安卓应用的隐马尔可夫模型检测，发表于 *2014年第23届无线与光通信会议 (WOCC)*，2014年
15. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 3.5 GHz频段雷达带内和带外干扰对LTE宏基站和小基站上行链路的影响，发表于 *2015 IEEE无线通信与网络会议 (WCNC)*，2015年
16. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 美国3.5 GHz频段雷达带内干扰对宏基站LTE上行链路部署的影响，发表于 *2015年国际计算、网络与通信会议 (ICNC)*，2015年
17. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 雷达共存蜂窝网络中的效用比例公平带宽分配，发表于 *军事通信会议 (MILCOM)*，2014年

# 第5章 带信道的资源分配

## 5.1 引言

在第3章中，我们介绍了一种新颖的凸效用比例公平最大化方法，用于无线网络中的最优资源分配，并为该优化配置了分别参数化为UE订阅权重、应用状态权重和应用效用函数的用户、应用状态和服务差异化参数。在那里，我们为所提出的资源分配开发了一种集中式架构，该架构由基站（BS）在单个阶段根据UE发送给BS的应用效用参数分配应用速率。此外，我们为第3章介绍的相同无线资源分配框架提供了一种分布式架构，该架构考虑了应用类型、时间使用情况以及UE优先级，并分两个阶段从BS到UE以及由UE到正在运行的应用分配应用速率。虽然我们在第3章中看到了所提方法在真实WiFi网络中的有效性，但在现实的大规模无线通信系统中，还有其他因素需要考虑。无线电波会经历各种传播效应[1]，包括路径损耗、氧气和水蒸气的吸收[2-4]以及衍射损耗，统称为信道。

当说一个UE的信道质量差时，意味着根据其相对于服务基站的当前位置，基站和UE之间传输的信号（反之亦然）遭受严重的路径损耗，并可能遭受衍射损耗，从而导致UE的吞吐量大大降低。在恶劣条件下传输会导致传输损耗和比特错误；因此，为了在恶劣信道条件下传输，会使用较低阶的调制编码方案（MCS）。较低的编码MCS意味着每个符号可以传输的比特数较少。本章展示了第3章和第4章中介绍的资源分配方法在各种信道条件下的低效性，它为所提出的资源分配框架开发了一种分布式信道感知架构，证明了新的信道感知机制是凸的，为信道感知资源分配提供了解决算法，提供了在隔离场景下的仿真结果以展示所提方法在考虑信道因素的资源分配中的有效性，并展示了在资源丰富和稀缺情况下考虑信道效应的资源分配结果。

本章其余部分组织如下。5.2节提供了将信道纳入资源分配的动机及其必要性。5.3节讨论了长期演进（LTE）系统中的无线资源管理。5.4节讨论了不考虑信道效应将导致的低效性。5.5节提出了针对第4章介绍的资源分配框架的信道感知分布式架构。5.6节提供了解决资源分配的算法。5.7节提供了仿真结果；5.8节对本章进行了总结。

## 5.2 信道质量、调制与编码

信道编码作为数字通信系统的支柱，可以被视为模拟系统和数字系统之间的区别之一，它使错误检测/纠正成为可能。纠错可以采用自动重传请求（ARQ）的形式，即接收端（RX）在检测到错误时请求重传数据。另一种纠错机制是前向纠错（FEC），即在数据比特下添加冗余比特，采用分组编码或卷积编码[5]。另一种机制是Turbo编码[1, 6-8]，其性能距离香农极限[9-11]仅差几分之一分贝。

链路自适应是现代无线系统的另一个特性，是一种自动匹配传输参数与信道的机制。LTE链路自适应利用自适应调制与编码（AMC），如果信干噪比（SINR）足够高，则使用具有更高频谱效率的高阶调制方案。这导致更高的比特率，而较低阶的调制方案本质上对传输错误更稳健，但频谱效率较低。另一方面，对于给定的调制方案，可以根据信道质量选择适当的编码速率[9, 12-16]。更好的信道质量允许更高的编码速率，从而导致更高的数据速率。LTE通过Turbo编码器之后的速率匹配模块（RMM）来实现这一点，允许通过打孔和重复选择适当的编码速率[1]。图5.1展示了具有Turbo编码和调制模块的LTE物理层信号生成链。

如前所述，信道质量是无线系统的一个重要方面。在LTE中，下行链路（DL）信道的质量在UE处针对参考符号[17]进行测量，并作为信道质量指示（CQI）传输到演进型节点B（eNB）。CQI取决于信道、噪声、干扰和接收质量（例如，模拟前端噪声系数（NF）和数字信号处理（DSP）算法性能）。这意味着具有更好前端或更强大信号处理算法的接收器会提供更高的CQI。信噪比（SNR）推荐一个MCS，以确保块错误率（BLER）[5]低于阈值，例如0.1 [9]。

表5.1显示了与16种可能MCS对应的CQI。CQI 1被选为最差信道质量，因为它是最稳健的传输参数，QPSK调制，以及最低的编码速率0.076。最高的MCS是64 QAM和0.93（CQI 15）。该表假设为慢衰落信道，因此在两次连续CQI测量之间不会发生变化；换句话说，信道的相干时间不超过CQI测量周期。

上行链路（UL）的链路自适应非常相似，但eNB使用探测参考信号（SRS）[17]（图5.2）来估计信道质量。

## 5.3 无线资源管理

表5.1 LTE DL链路自适应

| MCS | 调制 | 编码速率 | 编码效率 |
|---|---|---|---|
| 0 | 不传输 | – | – |
| 1 | QPSK | 0.076 | 0.1523 |
| 2 | QPSK | 0.12 | 0.2344 |
| 3 | QPSK | 0.19 | 0.377 |
| 4 | QPSK | 0.3 | 0.6016 |
| 5 | QPSK | 0.44 | 0.877 |
| 6 | QPSK | 0.59 | 1.1758 |
| 7 | 16QAM | 0.37 | 1.4766 |
| 8 | 16QAM | 0.48 | 1.9141 |
| 9 | 16QAM | 0.6 | 2.4063 |
| 10 | 64QAM | 0.45 | 2.7305 |
| 11 | 64QAM | 0.55 | 3.3223 |
| 12 | 64QAM | 0.65 | 3.9023 |
| 13 | 64QAM | 0.75 | 4.5234 |
| 14 | 64QAM | 0.85 | 5.1152 |
| 15 | 64QAM | 0.95 | 5.554 |

在LTE物理层，资源使用资源管理（RM）模块进行管理，该模块将数据块分配给资源资源块（RRB）。一个RRB包括12个子载波和一个时隙。LTE中的资源管理如图5.4所示，其中CQI值被用于选择RRB。CQI可以是周期性的，由物理上行控制信道（PUCCH）报告，或者物理上行共享信道（PUSCH）报告非周期性CQI。后者用于基站希望在特定时间获得信道质量的情况。带宽被划分为由RRB组成的子带，其中子带的数量为$N = \lceil \frac{N_{RB}^{DL}}{k} \rceil$，$k$是RRB的数量（图5.4）。

LTE有两种操作模式：频分双工（FDD）和时分双工（TDD）[1]。对于FDD模式，我们有以下内容。一个帧的时间持续时间为10毫秒，这意味着每秒有100个无线帧。在10毫秒的LTE帧中有307,200个样本，即1秒内有3072万个样本。一个帧中有10个子帧，1个子帧中有2个时隙。因此，一个帧由20个时隙组成，每个时隙0.5毫秒。值得注意的是，时隙不是LTE中最小的时间单位。通常，每个时隙包含7个称为符号的小时间块，这是信号在I/Q星座图上承载一个点的特定时间跨度[5]。此外，在每个符号的开头，有一个称为循环前缀的小时间跨度，其余部分是符号数据。循环前缀可以是常规的或扩展的，前者导致7个数据符号，后者产生6个数据符号。上述解释总结在图5.3中。

对于下行链路，符号是正交频分复用（OFDM），对于上行链路，它们是单载波频分多址（SC-OFDMA）[1]。第一个符号比其他符号稍长。由于每秒有3007.2万个样本，因此将有2048个频点/快速傅里叶逆变换（IFFT）。由于子载波之间的间隔相同（15 kHz），改变系统带宽会产生不同数量的子载波，如表5.2所示。因此，对于5、10和20 MHz的LTE，分别有300、600和1200个子载波。符号为66.7毫秒，每个RRB包含7个符号，因为它是1个时隙，以及12个子载波，相当于一个RRB中有84个资源元素。因此，5、10和20 MHz的LTE分别包含25、50和100个资源块（RB）。关于TDD LTE的详细信息可以在

## 5.4 资源分配效率与信道条件

第3章中用于最优速率分配的分布式架构遵循公式 (5.1)，为便于参考此处重复列出。其中，对于如图 5.4 所示的由一个 eNB 覆盖的 $M$ 个 UE，$\mathbf{r} = [r_1, r_2, \ldots, r_M]$ 是 UE 分配的速率向量，$R$ 是 eNB 处的最大可用资源，$\beta_i$ 是第 $i$ 个 UE 的基于订阅的权重，$V_i(r_i) = \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij})$ 是第 $i$ 个 UE 的聚合效用函数。

$$ \max_{\mathbf{r}} \quad \prod_{i=1}^{M} V_i^{\beta_i}(r_i) $$
$$ \text{subject to} \quad \sum_{i=1}^{M} r_i \leq R, r_i \geq 0, \quad i = 1, 2, \ldots, M $$
(5.1)

并且，应用速率使用公式 (5.2) 进行分配，其中 $\mathbf{r}_i = [r_{i1}, r_{i2}, \ldots, r_{iN_i}]$ 是应用速率分配向量，其第 $j$ 个分量表示第 $i$ 个 UE 分配给其第 $j$ 个应用的带宽，$r_i^{\text{opt}}$ 是 eNB 分配给第 $i$ 个 UE 的速率。

$$ \max_{\mathbf{r}_i} \prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}} (r_{ij}) $$

subject to $$ \sum_{j=1}^{N_i} r_{ij} \leq r_i^{\text{opt}}, r_{ij} \geq 0, \quad j = 1, 2, \ldots, N_i $$

(5.2)

然而，公式 (5.1) 和 (5.2) 指定的模型并未考虑第 5.2 节中讨论的 UE 的信道条件。这在图 5.5 中有所展示，从中我们可以看到，服务其两个 UE 的 eNB A 与图中蓝色区域的 UE 之间信道状况较差，这从右侧热图索引看代表低信噪比，而另一个 UE 则因高信噪比而观察到极佳的信道。

应用公式 (5.1) 和 (5.2) 的算法完全没有区分这两个用户，因为它只考虑 UE 订阅、瞬时应用使用情况和应用类型。因此，对于两个在订阅类型和应用重点方面相同的 UE，两个在 QoS 要求方面相同的应用，将仅基于应用和 UE 的比特率要求以及 UE 和应用权重分配相同的资源。然而，在实践中，信道条件差的 UE 的吞吐量（以比特每秒计）可能无法满足，因为该 UE 信道差，必须使用低得多的调制编码方案阶数以保持低误块率。实际上，在这种情况下，信道差的 UE 需要多得多的资源块才能满足其 QoS 要求。

## 5.5 信道感知的分布式资源分配公式

在此，我们将使用 $k_i$ 个资源元素在信噪比 $SNR_i$ 下可传输的比特数定义为公式 (5.3) 所示的函数 $f$。使用 $k_i$ 个资源元素可传输的比特数是相同 SNR 下仅使用 1 个资源元素可传输比特数的 $k_i$ 倍。另一方面，$f_1$ 根据香农定律有一个上界，因此我们可以写出公式 (5.4)，其中 $\beta$ 是资源块带宽。

$r_i = f(k_i, SNR_i) = k_i f(1, SNR_i)$

(5.3)

然后，我们可以乘以一个比例因子将其转化为等式。为此，我们知道每个资源块都有控制和导频。因此，如果我们假设在总共 $n$ 个可用资源元素中有 $m$ 个非数据控制和导频比特，那么 $\frac{n-m}{n}$ 就会进入等式。此外，如果帧时间为 $T_f$，资源块时间为 $T_{RB}$，那么 $\frac{T_{RB}}{T_f}$ 也会进入等式。

$r_i \propto k_i \beta \log_2(1 + SNR_i)$

(5.4)

因此，我们可以写出以下等式：

$r_i = \beta k_i \frac{T_{RB}}{T_f} \frac{n-m}{n} \epsilon_i \log_2(1 + SNR_i)$

(5.5)

作为一个例子，如果一个资源块中有 4 个导频和 84 个资源元素（7 个符号和 12 个子载波），子载波为 15 kHz，因此资源块为 180 kHz，考虑 0.5 ms 时隙（资源块时间，由 7 个符号组成，每个符号 71.4 $\mu$ s），则得到以下以 kbps 为单位的等式：

$r_i = 8.5713 k_i \epsilon_i \log_2(1 + SNR_i)$

(5.6)

那么，公式 (5.1) 中的资源分配可以写成公式 (5.7)，其中 $\mathbf{k} = [k_1, k_2, \dots, k_M]$ 是资源块向量，其第 $i$ 个元素是分配给处于 $SNR_i$ 信道条件下的第 $i$ 个 UE 的资源块数量。优化中的约束条件是资源块总数应小于或等于 eNB 可用的数据资源块总数，并且分配的资源块数量必须为正。我们可以在后一个条件中使用 $\ge$ 代替 $>$，因为效用的乘积（第 3 章）意味着非零分配。

$$\max_{\mathbf{k}} \prod_{i=1}^{M} V_i^{\beta_i} \left( \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} \epsilon_i \log_2(1 + SNR_i) \right)$$

subject to $$\sum_{i=1}^{M} k_i \leq K, k_i \geq 0, \quad i = 1, 2, \ldots, M$$

(5.7)

值得注意的是，要将所提出的算法应用于实际场景，必须获得参数 $K$ 和 $\epsilon$ 的值。后者被添加以将公式 (5.6) 变为 (5.5)。它意味着速率应受香农容量限制，因此它应该是编码效率和 SNR 的函数。此外，参数 $K$ 应通过从可用资源块总数中减去控制、导频和同步信道的数量来获得。

### 5.5.1 确定 $\epsilon$

不同 CQI 报告所需的最小 SNR 在 3GPP 文档中给出，如表 5.3 所示。前四列摘自表 5.1，第 5-9 列显示了各种 MIMO/HARQ 模式在不同 CQI 下所需的最小 SNR [17]。然后，我们选择所需的最小 SNR，该最小 SNR 的线性刻度在最后一列中描绘。那么，参数 $\epsilon$ 将如公式 (5.8) 所示。

$$\epsilon_i = \frac{\gamma_i}{\log_2(1 + SNR_{i,\text{lin}})}$$

(5.8)

为了获得连续的图，我们基于线性回归对该参数 $\epsilon$ 与 SNR 的值进行曲线拟合，得到公式 (5.9)，如图 5.6 所示。

$$\epsilon_i = 0.0087 SNR_{\text{dB}} + 0.6821$$

(5.9)

因此，公式 (5.7) 可以写为

$$\max_{\mathbf{k}} \prod_{i=1}^{M} V_i^{\beta_i} \left( \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1 + SNR_i) \right)$$

subject to $$\sum_{i=1}^{M} k_i \leq K, k_i \geq 0, \quad i = 1, 2, \ldots, M$$

表 5.3 不同信道的 epsilon 特征（$M$ 调制，$CR$ 编码率，$SE$ 频谱效率，$T$ 发送模式 [17]）

| CQI | M | CR | SE | T1 | T2 | T3 | T4 | T5 | $SNR_{min,lin}$ |
|---|---|---|---|---|---|---|---|---|---|
| 0 | NT | – | – | – | – | – | – | – | – |
| 1 | QPSK | 0.76 | 0.1523 | 1.95 | 2.00 | -7.00 | -3.10 | -4.80 | 0.199526231 |
| 2 | QPSK | 0.12 | 0.2344 | 4.00 | 4.05 | -5.00 | -1.15 | -2.60 | 0.316227766 |
| 3 | QPSK | 0.19 | 0.377 | 6.00 | 5.10 | -3.15 | 1.50 | 0.00 | 0.484172368 |
| 4 | QPSK | 0.3 | 0.6016 | 8.00 | 8.00 | -1.00 | 4.00 | 2.60 | 0.794328235 |
| 5 | QPSK | 0.44 | 0.877 | 10.00 | 10.00 | 1.00 | 6.00 | 4.95 | 1.258925412 |
| 6 | QPSK | 0.59 | 1.1758 | 11.95 | 11.80 | 3.00 | 8.90 | 7.60 | 1.995262315 |
| 7 | 16QAM | 0.37 | 1.4766 | 14.05 | 13.90 | 5.00 | 12.70 | 10.60 | 3.16227766 |
| 8 | 16QAM | 0.48 | 1.9141 | 16.00 | 16.10 | 6.90 | 14.90 | 12.95 | 4.897788194 |
| 9 | 16QAM | 0.6 | 2.4063 | 17.90 | 17.45 | 8.90 | 17.50 | 15.40 | 7.762471166 |
| 10 | 64QAM | 0.45 | 2.7305 | 19.9 | 19.50 | 10.85 | 20.50 | 18.10 | 12.16186001 |
| 11 | 64QAM | 0.55 | 3.3223 | 21.5 | 21.50 | 12.60 | 22.45 | 20.05 | 18.19700859 |
| 12 | 64QAM | 0.65 | 3.9023 | 23.45 | 23.10 | 14.35 | 23.20 | 22.00 | 27.22701308 |
| 13 | 64QAM | 0.75 | 4.5234 | 25.00 | 24.90 | 16.15 | 24.90 | 24.55 | 41.20975191 |
| 14 | 64QAM | 0.85 | 5.1152 | 27.30 | 27.00 | 18.15 | 27.00 | 26.80 | 65.31305526 |
| 15 | 64QAM | 0.95 | 5.554 | 22.00 | 29.10 | 20.00 | 29.10 | 29.60 | 100.00 |

值得注意的是，我们假设 SNR 是遍历的，并且资源块在相干时间/带宽内分配，因此我们只有平坦和慢衰落。

### 5.5.2 确定 $K$

可用资源元素的数量取决于 LTE 系统的带宽和工作模式，即 FDD 与 TDD。$M$ 个资源块中的资源元素总数为 $M \times 12 \times 7 \times 2 \times 10 \times 1000$，其中 12 是 1 个资源块中的 12 个子载波，7 是 1 个资源块中的符号数，2 是因为 1 个子帧中有 2 个时隙，10 是因为 1 帧中有 10 个子帧，1000 是因为 1 秒内有 1000 帧。然而，存在数据导频和同步符号，应从总可用资源中减去，以得出数据资源元素的数量。这在表 5.4 中进行了描述。

表 5.4 不同信道的 $K$ 特征（$BW$ 带宽，$TB$ 发送带宽，$TREPF$ 每帧总资源元素，$TREPS$ 每秒总资源元素，$OREPF$ 每帧开销资源元素，$OREPS$ 每秒开销资源元素，$DREPS$ 每秒数据资源元素）

| BW | TB | PUCCH | TREPF | TREPS | OREPF | OREPS | DREPS |
|---|---|---|---|---|---|---|---|
| 10 | 9 | 2 | 84,000 | 84,000,000 | 16,857 | 67,143 | 67,143,000 |
| 20 | 18 | 2 | 168,000 | 168,000,000 | 27,454 | 140,546 | 140,546,000 |

## 5.6 全局解的存在性

为了遵循与第 3 章和第 4 章相同的流程，我们必须证明 UE 效用函数的对数是凸的。值得注意的是，将信道效应纳入优化会改变公式 (5.10) 下目标函数的形状，使其不再是原始的 S 形或对数形式。这样做使得公式 (5.10) 中的优化成为凸优化，从而证明了全局最优解的存在性。为了证明这种全局最优解的存在，我们首先提出以下定理作为垫脚石。

**引理 5.6.1** *公式 (5.10) 中优化的目标函数是凸的。*

**证明** 第 3 章中的 S 形效用函数 $U(r)$ 现在被公式 (5.3) 中的 $U(f(k, SNR))$ 所取代。因此，对于 S 形效用函数，我们有

$$\frac{\partial f}{\partial k} = \frac{\partial f}{\partial U} \frac{\partial U}{\partial r} \frac{\partial r}{\partial k} = \frac{\partial \log(U)}{\partial r} \left( \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} \epsilon_i \log_2(1 + SNR_i) \right) > 0$$

$$\underbrace{\frac{\partial \log(U)}{\partial r}}_{>0}$$

(5.11)

现在，我们只需证明二阶导数为负。我们有

$$\left(\frac{\partial^2 \log(U)}{\partial k^2} = \frac{\partial}{\partial k}\left(\frac{\partial \log(U)}{\partial r}\right)\frac{\partial r}{\partial k}\right) = \frac{\partial g}{\partial k} \underbrace{\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} \epsilon_i \log_2(1+SNR_i)}_{>0} + g \underbrace{\frac{\partial^2 r}{\partial k^2}}_{=0}$$

(5.12)

因此，正负性取决于 $\frac{\partial g}{\partial k}$。

$$\frac{\partial g}{\partial k} = \frac{\partial}{\partial k}\left(\frac{\partial \log(U)}{\partial r}\right) = \frac{\partial}{\partial k}\left(\frac{ade^{-a(r-b)}}{1-d(1+e^{-a(r-b)})} + \frac{ae^{-a(r-b)}}{1+e^{-a(r-b)}}\right)$$

(5.13)

令 $\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} \epsilon_i \log_2(1+SNR_i) - b)$ 为 $\Psi$，第一项的导数变为

$$\frac{\partial}{\partial k} \frac{ade^{-a(r-b)}}{1-d(1+e^{-a(r-b)})} = ade^{-a\Psi} 1-d(1+e^{-a\Psi})$$
$$= \underbrace{-a^2 d\Psi}_{A} e^{-a\Psi} [1-d(1+e^{-a\Psi})] \frac{-Ae^{-a\Psi}(ade^{-a\Psi})}{[1-d(1+e^{-a\Psi})]^2}$$
$$- \frac{aAe^{(Bk-ba)}[1-d(1+e^{-(Bk-ba)})] + de^{-(Bk-ba)}}{[1-d(1+e^{-(Bk-ba)})]^2}$$
$$= \frac{-Aae^{-(Bk-ba)(1-d)}}{[1-d(1+e^{-(Bk-ba)})]^2}$$

(5.14)

第二项的导数变为

$$\frac{\partial}{\partial k} \frac{ae^{-a(r-b)}}{1+e^{-a(r-b)}} = \frac{\partial}{\partial k} \frac{ae^{-aB}}{1+e^{-aB}}$$
$$= \frac{(-a^2 \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} \epsilon_i \log_2(1+SNR_i)e^{-aBk-ba})(1+e^{-a(Bk-b)})}{(1+e^{-a(Bk-ba)})^2}$$
$$= \frac{-aAe^{-(Bk-ba)}(1+e^{-(Bk-ba)}) + Aae^{-(Bk-ba)}e^{-(Bk-ba)}}{[1-d(1+e^{-(Bk-ba)})]^2}$$
$$= \frac{-aAe^{-(Bk-ba)}}{[1-d(1+e^{-(Bk-ba)})]^2}$$

(5.15)

因此，导数由以下方程给出：

$$\frac{\partial g}{\partial k} = -\frac{Aae^{-(Bk-ba)(1-d)}}{\left[1-d(1+e^{-(Bk-ba)})\right]^2} - \frac{aAe^{-(Bk-ba)}}{\left[1-d(1+e^{-(Bk-ba)})\right]^2}$$
$$= \frac{d(1+e^{-(Bk-ba)})^2(1-d) + \left[1-d(1+e^{-(Bk-ba)})\right]^2}{(1-d(1+e^{-(Bk-ba)}))^2 d(1+e^{-(Bk-ba)})^2}$$
$$- Aae^{-(Bk-ba)} = -\frac{aAd^2(1+e^{-2(Bk-ba)})e^{-(Bk-ba)} + (2d+1)Aae^{-(Bk-ba)}}{(1-d(1+e^{-(Bk-ba)}))^2 d(1+e^{-(Bk-ba)})^2}$$

(5.16)

因此，二阶导数为负，故其为凹函数。对数效用函数的证明类似。

**定理 5.6.2** *公式 (5.8) 中的优化问题是凸的，并且具有唯一可处理的全局最优解。*

**证明** 我们可以通过对 (5.8) 取对数来形成等效的对数-EURA 优化 (5.17)

$$\max_{\mathbf{k}} \quad \sum_{i=1}^{M} \beta_i \log\left(V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1+SNR_i)))\right)$$
$$\text{subject to} \quad \sum_{i=1}^{M} r_i \leq K, k_i \geq 0, \quad i=1, 2, \dots, M$$

(5.17)

基于引理 5.6.1 的聚合效用凹性得出，信道感知的对数-EURA 优化是凸的 [20]，这反过来又证明了公式 (5.8) 中 EURA 问题的凸性，因为它们的目标函数是等价的。并且，对于凸优化问题，通常存在唯一可处理的全局最优解 [20]，对于 EURA 问题尤其如此。

### 5.6.1 信道感知 EURA 优化的解

分布式架构信道感知资源分配公式的解是通过 EURA 优化的对偶问题的拉格朗日函数获得的。类似于 [21, 22]，我们部署凸优化问题的对偶性来高效地解决它们。接下来是对分布式速率分配问题的 EURA 和 IURA 组成部分应用对偶性。

$$L(\mathbf{k}, p) = \sum_{i=1}^{M} \log\left(V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821)\right)$$
$$\times \log_2(1 + SNR_i))) - p\left(\sum_{i=1}^M k_i + z - K\right)$$
$$= \sum_{i=1}^M \left( \log(V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087SNR_i + 0.6821)$$
$$\times \log_2(1 + SNR_i))) - pk_i \right) + p(K - z)$$
$$= \sum_{i=1}^M L_i(k_i, p) + p(K - z) \qquad (5.18)$$

这里，$z_i \ge 0$ 是松弛变量，$p$ 是拉格朗日乘子或影子价格（所有 $M$ 个信道的单位带宽价格）。因此，第 $i$ 个 UE 对带宽的出价可以写为 $w_i = pk_i$，其中 $\sum_{i=1}^M w_i = p \sum_{i=1}^M k_i$。公式 (3.19) 中的第一项在 $k_i$ 上是可分离的，所以我们有 $\max_{\mathbf{k}} \sum_{i=1}^M (\log(V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087SNR_i + 0.6821)\log_2(1 + SNR_i))) - pk_i) = \sum_{i=1}^M \max_{k_i} (\log(V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087SNR_i + 0.6821)\log_2(1 + SNR_i))) - pk_i)$，对偶问题的目标函数可以写为公式 (5.19)。

$$D(p) = \max_{\mathbf{k}} L(\mathbf{k}, p)$$
$$= \sum_{i=1}^M \max_{k_i} \left( \log(V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087SNR_i + 0.6821)$$
$$\times \log_2(1 + SNR_i))) - pk_i \right)$$
$$+ p(K - z) = \sum_{i=1}^M \max_{k_i} (L_i(k_i, p)) + p(K - z) \qquad (5.19)$$

因此，对偶问题表述为

$$\min_p \quad D(p)$$
$$\text{subject to} \quad p \ge 0 \qquad (5.20)$$

利用拉格朗日乘子法，我们有

$$\frac{\partial D(p)}{\partial p} = K - \sum_{i=1}^M k_i - z = 0 \qquad (5.21)$$

代入 $\sum_{i=1}^{M} w_i = p \sum_{i=1}^{M} k_i$，我们得到公式 (5.22)，当 $z = 0$ 时最小化为 $p = \frac{\sum_{i=1}^{M} w_i}{K}$，其中 $w_i = pk_i$ 由第 $i$ 个 UE 发送给 eNB。

$$p = \frac{\sum_{i=1}^{M} w_i}{K - z} \quad (5.22)$$

这样，我们将信道感知的对数-EURA 问题 (5.17) 分解为 eNB（eNB EURA 问题）和 UE（UE EURA 问题）上更简单的优化。它们分别如公式 (5.24) 和 (5.23) 所示，其解保证了公式 (3.15) 中的效用比例公平性，总结在算法 13 和 12 中。

$$\max_{r_i} \quad \log V_i(r_i) - pr_i \quad (5.23)$$
$$\text{subject to} \quad p \ge 0, r_i \ge 0, \quad i = 1, 2, \dots, M$$

在执行上述算法期间，从 $w_i(0) = 0$ 开始，第 $i$ 个 UE 向 eNB 发送初始出价 $w_i(1)$，eNB 随后减去后收到的出价 $w_i(n)$ 和先前收到的出价 $w_i(n-1)$，如果差值小于阈值 $\delta$，则停止该过程；否则，它计算并发送影子价格 $p(n) = \frac{\sum_{i=1}^{M} w_i(n)}{R}$ 给覆盖的 UE。第 $i$ 个 UE 从接收到的 $p(n)$ 中提取其速率 $k_i(n)$，使得 $\log V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087SNR_i + 0.6821) \log_2(1 + SNR_i)) - p(n)k_i$ 最大化。速率 $k_i(n)$ 用于估计新的出价 $w_i(n) = p(n)k_i(n)$，并传输给 eNB。此例程重复进行，直到出价差值 $|w_i(n) - w_i(n-1)|$ 低于阈值 $\delta$。

$$\min_{p} \quad D(p) \quad (5.24)$$
$$\text{subject to} \quad p \ge 0.$$

第 $i$ 个 UE EURA 优化的解 $k_i(n)$ 可以写为公式 (5.25)，然后算法 (12) 解决公式 (5.26)。该解在代数上是公式 (5.23) 的拉格朗日乘子解，在几何上是水平线 $y = p(n)$ 与公式 (5.27) 给出的曲线的交点。

$$k_i(n) = \arg \max_{k_i} \left( \log V_i(\beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087SNR_i + 0.6821) \times \log_2(1 + SNR_i)) - p(n)k_i \right) \quad (5.25)$$

#### 算法 12 UE 信道感知 EURA 优化算法

```
向 eNB 发送初始出价 $w_i(1)$。
循环
    从 eNB 接收影子价格 $p(n)$。
    如果收到 eNB 的 STOP 指令，则
        计算分配速率 $k_i^{\text{opt}} = \frac{w_i(n)}{p(n)}$。
        停止
    否则
        求解 $k_i(n) = \arg \max_{k_i} \left( \log V_i \left( \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1 + SNR_i) \right) - p(n) k_i \right)$。
        向 eNB 发送新出价 $w_i(n) = p(n) k_i(n)$。
    结束 if
结束循环
```

#### 算法 13 eNB EURA 优化算法

```
循环
    从 UE 接收出价 $w_i(n)$。{令 $w_i(0) = 1 \ \forall i$}
    如果 $|w_i(n) - w_i(n-1)| < \delta \ \forall i$，则
        分配速率 $k_i^{\text{opt}} = \frac{w_i(n)}{p(n)}$ 给用户 $i$。
        停止
    否则
        计算 $p(n) = \frac{\sum_{i=1}^M w_i(n)}{K}$。
        向所有 UE 发送新的影子价格 $p(n)$。
    结束 if
结束循环
```

$$\frac{\partial \log V_i \left( \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1 + SNR_i) \right)}{\partial k_i} = p(n) \quad (5.26)$$

$$y = \frac{\partial \log V_i \left( \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1 + SNR_i) \right)}{\partial k_i} \quad (5.27)$$

### 5.6.2 IURA 全局最优解

对数函数的严格递增特性意味着式 (5.2) 中的 IURA 目标函数，即 $\prod_{j=1}^{N_i} U_{ij}^{\alpha_{ij}}(r_{ij})$，对应于 $\sum_{j=1}^{N_i} \alpha_{ij} \log(U_{ij}(r_{ij}))$。因此，式 (3.16) 可以重新表述为式 (5.28)，称为对数-IURA 问题，对于该问题，推论 (3.3.2) 是可设想的。值得注意的是，对于式 (5.28)，$r_i$ 的值由式 (5.29) 给出。

#### 算法 14 UE IURA 算法

```
循环
    从 eNB 接收 $r_i^{\text{opt}}$。{通过 EURA 算法}
    求解
    $\mathbf{r}_i = \arg \max_{\mathbf{r}_i} \sum_{j=1}^{N_i} (\alpha_{ij} \log U_{ij}(r_{ij}) - p_I r_{ij}) + p_I r_i^{\text{opt}} \{\mathbf{r}_i = \{r_{i1}, r_{i2}, \dots, r_{iN_i}\}\}$
    将 $r_{ij}$ 分配给第 $j$ 个应用。
结束循环
```

$\max_{\mathbf{r}_i} \sum_{j=1}^{N_i} \alpha_{ij} \log U_{ij}(r_{ij})$

约束条件为 $\sum_{i=1}^{N_i} r_{ij} \leq \beta k_i^{\text{opt}} \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \times \log_2(1 + SNR_i), r_{ij} \geq 0, \quad j = 1, 2, \dots, N_i$ (5.28)

$r_i^{\text{opt}} = (\beta k_i^{\text{opt}} \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1 + SNR_i))$ (5.29)

**推论 5.6.3** *式 (5.2) 中的 IURA 优化问题是凸问题，并且具有唯一可处理的全局最优解。*

**证明** 证明引理 5.6.1 伴随着证明应用效用函数自然对数的凹性；这确定了式 (5.28) 中对数-IURA 问题的凸性 [20]。由于对数-IURA 和 IURA 优化具有等效的目标函数，式 (5.2) 中的 IURA 优化也是凸的。每个凸优化问题通常都具有可处理的全局最优解 [20]，IURA 优化也不例外。

定理 5.6.2 和推论 5.6.3 表明，第 5.4 节中的分布式优化是凸的，并且它最优地分配速率。应用速率 $r_{ij}$ 根据算法 14 在 UE 内部进行最优分配，其中第 $i$ 个 UE 利用 EURA 分配的速率 $r_i^{\text{opt}}$ 来求解 $\mathbf{r}_i = \arg \max_{\mathbf{r}_i} \sum_{j=1}^{N_i} (\alpha_{ij} \log U_{ij}(r_{ij}) - p_I r_{ij}) + p_I r_i^{\text{opt}}$。

## 5.7 仿真结果

我们考虑 9 个 UE 和一个为 UE 服务的基站。我们假设一个 10 MHz 的 LTE 系统，因此有 67,143,000 个资源单元可用。然后，我们应用该算法来观察分配给 UE 和应用的速率。我们假设遍历 SNR。然后，吞吐量和分配的资源数量如图 5.7a、b 所示。这里，UE 的比特率要求分别为 0.25、1 和 5 Mbps，SNR 分别为 -5、5 和 15 dB，如 x 轴所示。我们可以观察到，对于相同的 QoS 要求，算法为 SNR 较低（即信道质量较差）的 UE 分配了更多资源。另一方面，由于可以使用更高的 MCS，较少的资源就能满足与低 SNR UE 相同的比特率要求。此外，资源的丰富使得 UE 的吞吐量得以满足，如图 5.7a 所示。

接下来，我们考虑相同的 9 个 UE，但在每个 UE 中放置两个应用，并将资源减少到 5,000,000 个资源单元。我们可以看到，为了满足其比特率要求，更多的资源被分配给 SNR 较低的 UE（图 5.7a）。UE 的吞吐量得以满足，如图 5.7b 所示，并且 IURA 算法将资源分配给其应用。由于应用是相同的，资源在它们之间平均分配，这由堆叠条形图 5.8c 所示。

接下来，我们将资源减少到仅 1,000,000 个资源单元，用于 9 个 UE。从图 5.9a 的吞吐量图中可以看出，信道条件较差的 UE 的吞吐量未得到满足。尽管根据图 5.9b，更多的资源被分配给了这些 UE；然而，根本没有足够的资源来满足运行在这些 UE 上的应用的 QoS 要求。

接下来，如图 5.10 所示，我们将资源数量减少到仅 100,000。在这种情况下，网络严重受损，由于没有足够的资源可用，没有任何应用的吞吐量得到满足。

### 5.7.1 MATLAB 代码

以下是本章使用的 MATLAB 代码。

![](img/94d10ea29e7a82d75694488c1acb2caa_128_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_128_1.png)

图 5.7 系统包含 9 个 UE，每个 UE 同时运行一个具有相应同色 S 形效用函数的实时应用。SNR 较低的 UE 被分配了更多资源，以便其吞吐量满足其 QoS 要求。(a) UE 的吞吐量。(b) 分配给 UE 的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_129_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_129_1.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_129_2.png)

图 5.8 系统包含 9 个 UE，每个 UE 同时运行两个具有相应同色 S 形效用函数的实时应用。SNR 较低的 UE 被分配了更多资源，以便其吞吐量满足其 QoS 要求。(a) UE 的吞吐量。(b) 分配给 UE 的资源。(c) 分配给 UE 的资源

114

5 基于信道的资源分配

![](img/94d10ea29e7a82d75694488c1acb2caa_130_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_130_1.png)

(b)

图 5.9 系统包含 9 个 UE，每个 UE 同时运行一个具有相应同色 S 形效用函数的实时应用。SNR 较低的 UE 被分配了更多资源，以便其吞吐量满足其 QoS 要求。(a) UE 的吞吐量。(b) 分配给 UE 的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_131_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_131_1.png)

图 5.10 系统包含 9 个 UE，每个 UE 同时运行一个具有相应同色 S 形效用函数的实时应用。SNR 较低的 UE 被分配了更多资源，以便其吞吐量满足其 QoS 要求。(a) UE 的吞吐量。(b) 分配给 UE 的资源

```
1  %function ComputeUeApRateRe.m 是调用...代码的主文件。
2  close all;clear all;clc;
3  format long;
4  syms x
5  global numUEs a b c d alpha coeffUE
6  %LTE 参数
7  chanBW = 10;
8  numPucch = 2;
9  numDataRe = computeLteDataRePerSec(chanBW,numPucch);
10 %UE SNR
11 numUEs = 9;    % 用户数量
12 SNR_dB = [-5 -5 -5 5 5 5 15 15 15];
13 epsil = 0.0087*SNR_dB+0.6821;
14 SNR = 10.^(SNR_dB/10);
15 coeffUE = 8.57*epsil.*log2(1+SNR);
16 %UE 应用
17 numApp = 1;
18 %初始化
19 if numApp == 1
20     alpha = ones(1,numUEs);
21 else
22     alpha = [0.1 0.5 0.9 0.1 0.5 0.9 0.8 0.4 0.2;...
23              0.9 0.5 0.1 0.9 0.5 0.1 0.2 0.6 0.8];
24 end
25 bOld = ones(1,numUEs).*[0.25 1 5 0.25 1 5 0.25 1 5]*(10^6);
26 %a = ones(1,numUEs).*[15 12 9 6 3 1 2 4 9];
27 a = coeffUE;
28 b = bOld./a;
29 c = (1+exp(a.*b))./(exp(a.*b));
30 d = 1./(1+exp(a.*b));
31 % k = ones(1,numUEs).*[15 12 9 6 3 1 8 4 2];
32 %效用图;
33 numDataRe = numDataRe;
34 %%%%%%%%%% UE & eNodeB %%%%%%%%%%%%%%%%
35 for i_rate = 1:length(numDataRe)
36     Rate(i_rate) = numDataRe;
37     w = 10*ones(1,numUEs);
38     r_min = zeros(1,numUEs);
39     Δ = 1;
40     time = 0;
41     while (Δ > 0.001)
42         time = time + 1;
43         w_old = w;
44         t(time) = time;
45         p(time) = eNodeB(w, Rate(i_rate));
46         for i = 1:numUEs
47             pp = p(time);
48             ii = i;
49             f = utility_UE(x,ii,pp);
50             %r0 = 5;
51             %g = fsolve(@myfun,r0);
```

## 5.7 仿真结果

```matlab
52          %soln(i) = fzero(@(x) ...
53              utility_UE(x,ii,pp),[.001 100]);
54          if (a(ii) <= pp)
55              dis('error: shadow price should be less ...
56                  than a(ii).');
57          else
58              soln(i) = b(ii)+((log(a(ii)/pp - 1))/a(ii));
59          end
60          r_opt(i) = max(soln(i), r_min(i));
61          w(i) = r_opt(i)* p(time);
62          if abs(w_old(i)-w(i)) > (5.* ...
63              exp(-0.1*time))%(10 ./ time)
64              w(i) = w_old(i) + (5.* exp(-0.1*time)) .* ...
65                  sign(w(i)-w_old(i));
66          end
67      end
68      w_sim(time,:) = w;
69      r_sim(time,:) = w_sim(time,:)./p(time);
70      Δ = max(abs(w-w_old));
71  end
72  t_final =time;
73  r_ss(i_rate,:) = r_sim(time,:);
74  w_ss(i_rate,:) = w_sim(time,:);
75  p_ss(i_rate) = p(time);
76  time_ss(i_rate) = time;
77  time_ss2(i_rate) = 1;
78  throughput_UE(i_rate,:) = r_ss.*coeffUE;
79  %Some plots
80  figure;
81  bar([-5 5 15],[r_ss(1:3);r_ss(4:6);r_ss(7:9)])
82  grid on
83  xlabel('SNR (dB)')
84  ylabel('number of resource element units')
85  legend('b = 0.25','b = 1','b= 5');
86  title('Resources allocated 6MHz');
87  figure;
88  bar([-5 5 15],[throughput_UE(1:3);throughput_UE(4:6);
89      throughput_UE(7:9)])
90  grid on
91  xlabel('SNR (dB)')
92  ylabel('UE Throughput')
93  legend('b =0.25','b = 1','b= 5');
94  title('Throughput');
95  %%%%%%%%% INSIDE UE  %%%%%%%%%%%%%%%%
96  wUE = [10 10 10 10 10 10 10 10 10 10 10 10];
97  w_oldUE = [100 100 100 100 100 100 100 100 100 100 ...
98      100 100];
99  r_minUE = [0 0 0 0 0 0 0 0 0 0 0 0]; % initial new ...
100     min_rate of optimization
101 ΔUE = 1;
102 for i = 1: NoUE
103     time = 0;   % initate for each UE
104     while  (time<40)%(ΔUE > 0.01) %
105         time = time + 1;
106         t(time) = time;
107         ii =i;
108         ii2 =i + NoUE;
109         w_oldUE(ii) = wUE(ii);
110         w_oldUE(ii2) = wUE(ii2);
111         R2 = r_sim(t_final, ii);     % solution ...
112             from algorithm1 so it is the maximum for ...
113             2nd algorithm
114         pUE(time,ii) = UE(ii, wUE, R2);  % solve ...
115             centralized on the UE
116         pUE(time,ii2) = pUE(time,ii);
117         %ppUE(time,ii) = pUE(time);
118         ppUE(ii) = pUE(time,ii);
119         soln(ii) = fzero(@(x) ...
120             utility_UE(x,ii,ppUE(ii)),[.0001 100]);
121         r_optUE(ii) = max(soln(ii), r_minUE(ii));
122         wUE(ii) = r_optUE(ii) * ppUE(ii);
123         soln(ii2) = fzero(@(x) ...
124             utility_UE(x,ii2,ppUE(ii)),[.0001 100]);
125         r_optUE(ii2) = max(soln(ii2), r_minUE(ii2));
126         wUE(ii2) = r_optUE(ii2) * ppUE(ii);
127         if abs(w_oldUE(ii)-wUE(ii)) > (5.* ...
128             exp(-0.1*time))%(10 ./ time)
129             wUE(ii) = w_oldUE(ii) + (5.* ...
130                 exp(-0.1*time)) .* ...
131                 sign(wUE(ii)-w_oldUE(ii));
132                 %l
133         end
134         %
135         if (r_optUE(ii) > r_inflectionUE(ii) && ...
136             r_inflectionUE(ii) > 0)
137             %
138             r_minUE(ii) = r_inflectionUE(ii);
139             %
140         end
141         if abs(w_oldUE(ii2)-wUE(ii2)) > (5.* ...
142             exp(-0.1*time))%(10 ./ time)
143             wUE(ii2) = w_oldUE(ii2) + (5.* ...
144                 exp(-0.1*time)) .* ...
145                 sign(wUE(ii2)-w_oldUE(ii2));
146                 %l
147         end
148         %
149         if (r_optUE(ii2) > r_inflectionUE(ii2) && ...
150             r_inflectionUE(ii2) > 0)
151             %
152             r_minUE(ii2) = r_inflectionUE(ii2);
153             %
154         end
155         w_simUE(time,ii) = wUE(ii);
156         w_simUE(time,ii2) = wUE(ii2);
157         r_simUE(time,ii) = ...
158             w_simUE(time,ii)./pUE(time,ii);
159         r_simUE(time,ii2) = ...
160             w_simUE(time,ii2)./pUE(time,ii2);
161         dUE = max(abs(wUE-w_oldUE));
162     end
163     r_ssUE(i_rate,:) = r_simUE(time,:);
164     w_ssUE(i_rate,:) = w_simUE(time,:);
165     %p_ss(i_rate) = p(time);
166     %time_ss(i_rate) = time;
167 end % end for i_rate
168 plot(Rate,r_ss)
169 xlabel('Rate');
170 legend('UE1','UE2','UE3','UE4','UE5','UE6');
171 ylabel('UE rates')
172 figure;
173 plot(Rate,w_ss)
174 xlabel('Rate');
175 legend('UE1','UE2','UE3','UE4','UE5','UE6');
176 ylabel('UE bids ')
177 figure;
178 plot(Rate,time_ss,Rate,time_ss2)
179 xlabel('Rate');
180 ylabel('Iterations')
181 figure;
182 plot(Rate,r_ssUE)
183 xlabel('Rate');
184 legend('UE1 App1','UE1 App1','UE2 App1','UE2 App1','UE3 ... App1','UE3 App1');
185 ylabel('App rates')
186 figure;
187 plot(Rate,w_ssUE)
188 xlabel('Rate');
189 legend('UE1 App1','UE1 App1','UE2 App1','UE2 App1','UE3 ... App1','UE3 App1');
190 ylabel('App bids')
191 %figure;
192 %plot(Rate,time_ssUE)
```

上述代码 *ComputeUeApRateRe.m* 调用了 computeLteDataRePerSec.m，该函数返回 10 MHz 和 20 MHz 带宽下的 LTE 资源单元（RE）数量。用于资源分配的 RE 数量应仅包含 LTE 的数据信道，而不包括控制信道。

```matlab
1  %computeLteDataRePerSec.m
2  function numDataRe = computeLteDataRePerSec(chanBW,numPucch)
3  if chanBW == 10
4      switch numPucch
5          case 2
6              numDataRe = 67143e3;
7          case 4
8              numDataRe = 63783e3;
9          case 6
10             numDataRe = 60423e3;
11         otherwise
12             disp('PUCCH can only be 2, 4, and 6');
13     end
14 elseif chanBW == 20
15     switch numPucch
16          case 2
17              numDataRe = 140564e3;
18          case 4
19              numDataRe = 137095e3;
20          case 6
21              numDataRe = 133735e3;
22          otherwise
23              disp('PUCCH can only be 2, 4, and 6');
24      end
25  else
26      error('LTE Channel Bandwidth is 10 or 20 MHz');
27  end
```

上述代码 *ComputeUeApRateRe.m* 还调用了下面的 *eNodeB.m* 代码以返回影子价格。

```matlab
1  %eNodeB.m
2  function [p] = eNodeB(w,Rate)
3  R = Rate;
4  p = sum(w)/R;
```

此外，上述代码 *ComputeUeApRateRe.m* 还调用了 *utility_UE.m* 代码。

```matlab
1  %utility_UE.m
2  function f = utility_UE(x,i,pp)
3  global  a b d alpha coeffUE
4  %y_sig(i) = log(c(i).*(1./(1+exp(-a(i).*(x-b(i)))-d(i))));
5  %y_log(i) = log(log(k(i).*x+1)./(1+ log(k(i).*100+1)));
6  m = exp(-a(i).*(x-b(i)));
7  dy_sig = (alpha(1,i).*a(i).*m)./((1+m).*(1-(d(i).*(1+m)))));
8  dy = dy_sig;
9  f = dy-pp;
```

## 5.8 本章小结

在本章中，我们为第3章引入的蜂窝通信系统小区资源分配，开发了面向服务质量（QoS）的效用比例公平框架下的信道感知资源分配。该分布式架构由基站（eNB）执行的EURA优化（分配用户设备速率）和用户设备（UE）执行的IURA优化（分配应用速率）组成。我们不仅证明了所提出的分布式资源分配架构中的EURA和IURA优化问题是凸问题，并通过其对偶问题的拉格朗日函数进行了求解，还证明了速率分配的最优性。我们表明，在资源充足的情况下，资源分配会为信道条件较差的用户设备分配更多资源，以满足其应用的QoS要求。这是考虑到在信道条件差的情况下，可以使用较低的调制阶数和编码方案，这会降低频谱效率。另一方面，当资源受限时，会为信道条件好的用户设备分配更多资源，以满足其比特率要求。最后，我们在MATLAB中进行了仿真，以展示所提出的分布式资源分配架构在蜂窝通信系统中的应用。

### 参考文献

1.  J. Reed, N. Tripathi, *蜂窝通信：全面实用指南* (Wiley-IEEE出版社, 2014)
2.  M. Richards, J. Scheer, W. Holm, *现代雷达原理* (SciTech出版社, 2010)
3.  M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, *拥塞环境中的蜂窝通信系统资源分配与端到端服务质量解决方案（含MATLAB）* (Springer, 柏林, 2017)
4.  M. Ghorbanzadeh, 拥塞和对抗环境中蜂窝通信系统的资源分配与端到端服务质量。博士论文, 弗吉尼亚理工大学, 2015
5.  J.G. Proakis, *数字通信* (McGraw Hill, 纽约, 2007)
6.  M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 雷达带内和带外干扰对3.5 GHz频段LTE宏基站和小基站上行链路的影响，发表于 *2015 IEEE无线通信与网络会议 (WCNC)*, 2015
7.  M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 雷达带内干扰对美国3.5 GHz频段宏蜂窝LTE上行链路部署的影响，发表于 *2015计算、网络与通信国际会议 (ICNC)*, 2015
8.  M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 雷达对3.5 GHz频段LTE基站的干扰。物理通信 **20**, 33–47 (2016)
9.  S. Zarei, 信道编码与链路自适应。研讨会 LTE：未来的移动通信, 2009
10. H. Shajaiah, M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 基于信道信息的蜂窝网络应用感知资源分配，发表于 *2019 IEEE无线通信与网络会议 (WCNC)*, pp. 1–6, 2019
11. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 蜂窝网络中混合流量的应用感知资源分配。IEEE认知通信与网络汇刊 **3**(2), 226–241 (2017)
12. Y. Chen, M. Ghorbanzadeh, K. Ma, C. Clancy, R. McGwier, 运行时恶意安卓应用的隐马尔可夫模型检测，发表于 *2014第23届无线与光通信会议 (WOCC)*, 2014
13. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 蜂窝网络中的效用比例公平无线资源块分配，发表于 *IEEE计算、网络与通信国际会议 (ICNC)*, 2015
14. M. Ghorbanzadeh, Y. Chen, K. Ma, C. Clancy, R. McGwier, 安卓应用分类验证的神经网络方法，发表于 *IEEE计算、网络与通信会议 (ICNC)*, 2013
15. M. Ghorbanzadeh, Y. Chen, C. Clancy, 通过向量量化和隐马尔可夫过程实现的细粒度端到端网络模型，发表于 *IEEE通信会议 (ICC)*, 2013
16. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 雷达共存蜂窝网络中的效用比例公平带宽分配，发表于 *军事通信会议 (MILCOM)*, 2014

# 第6章
传播建模

## 6.1 引言

第5章介绍了应用于第3章所述资源分配的信道建模。如第5章所示，信道建模依赖于信噪比（SNR）的概念。

虽然第5章在其第5.7节的仿真中使用了一些典型数值，但要在实际无线网络中进行资源分配（如下一章所述），利用一个真实的传播模型来表示无线电环境图（REM）至关重要。

传播建模直接对应于第5章第5.5节所述的SNR，该SNR用于第5章资源分配优化问题的公式化。为了使传播模型适用于真实的无线网络，考虑地形高程的影响至关重要。简单的传播模型，如自由空间路径损耗（FSPL）[1–3]（如公式(6.1)所示，其中对于$(f, d)$单位为(kHz, m)、(MHz, m)、(MHz, km)和(GHz, km)时，$X$分别为$-87.55, -27.55, 32.44, 92.45$），或Egli传播模型[4]等，并未考虑特定的传播路径。对于这类模型，如果接收点位于水面上，且与城市环境中另一个接收点到发射机（TX）的距离相等，它们会产生相同的路径损耗，这在直觉上是错误的。为了提供精细的REM，路径损耗和杂波损耗是很好的组合；然而，在本章中，我们重点关注一种称为不规则地形模型（ITM）[5–9]的地形相关路径损耗模型的应用。

$L_{p,dB} = 20(log_{10}(f) + log_{10}(d)) + X$

ITM最初由Longley和Rice开发，旨在用于天线高度和频率等多种场景。它可用于区域预测模式（APM），该模式不依赖于特定的发射机-接收机（TX-RX）地形，而是依赖于地理区域内的整体地形变化。此外，它也可用于点对点模式（P2PM），该模式依赖于利用地形数据库（DB）来提取TX和RX之间路径上的精确高程值。在本章中，我们重点使用P2PM，因为它使用了TX和RX之间路径上的精确高程，这正是我们在上一段中提到的我们所期望的。

下文中，提及ITM即指P2PM ITM，而非APM ITM。从高层次看，ITM需要TX和RX之间大圆路径上等距点的高程，以及TX和RX的离地高度（AGL）天线高度，以返回路径损耗。

沿大圆路径的地理坐标的计算依赖于各种大地测量算法，这些算法在第6.2节中描述。此外，上述地理坐标的高程分别依赖于使用高程数据库和高程提取算法，这在第6.3节和第6.3.1节中讨论。另外，虽然可以利用典型的气候代码和折射率值[10]，但它们也可以从数据库中提取，相关提取算法在第6.3.2节中介绍。第6.4节包含ITM路径损耗的计算，第6.5节包含运行ITM路径损耗的Python代码设置，第6.6节总结本章。

## 6.2 大地测量计算

本节介绍有助于ITM输入参数的大地测量计算算法，即计算TX和RX之间大圆路径上的地理坐标。这些计算包括正向Vincenty算法[11]，用于计算从一个地理坐标出发，在给定距离和方位角处的地理坐标；以及反向Vincenty算法[11]，用于计算两个地理坐标$\mathbf{S_1} = (\phi_1, \xi_1)$和$\mathbf{S_2} = (\phi_2, \xi_2)$之间的距离$d$、正向方位角$\alpha_F$和反向方位角$\alpha_B$，其中元组的第一个/第二个元素是地球上的纬度/经度（单位：度）。反向Vincenty算法根据算法15执行，而从$\mathbf{S_1}$出发，在距离/方位角$d_k/\alpha_{12}$处的地理坐标$\mathbf{S_k} = (\phi_k, \xi_k)$可以使用算法16获得。这两个算法可以一起使用，通过算法17来计算大圆路径坐标。算法15和16的实现在[12]中给出。

Vincenty旨在将椭球体上的现有大地测量算法表达出来，以最小化程序长度。[11]最初使用的是配备几千字节（kB）内存的Wang 720台式计算器。为了达到良好的精度，算法16和15使用了基于辅助球的Legendre、Bessel和Helmert经典解法。Vincenty利用了Rainsford的公式。最初，Legendre证明了椭球大地线可以通过将纬度映射为归化纬度，并将大圆的方位角等同于大地线的方位角，从而映射到辅助球上。然后，椭球经度和距离通过若干积分，用球面经度和大圆弧长来表示。接着，Bessel和Helmert为这些积分提供了收敛级数，以便以任意精度进行计算。

Vincenty为了最小化程序长度，通过参数化每个级数的第一项来展开上述级数，并将其截断到$O(f^3)$，从而产生了距离和经度积分运算的紧凑表达式。接下来，这些表达式被表述为霍纳形式，使得多项式可以通过单个内存寄存器进行求值。最终，如算法16和15所示，使用迭代技术分别解决了正向和反向方法中的方程。

反向Vincenty算法15从地理坐标$(\phi_1, \xi_1)$到地理坐标$(\phi_2, \xi_2)$，求得距离$d$（单位：km）和正向/反向方位角$\alpha_{12}/\alpha_{21}$（单位：度）。另一方面，正向Vincenty算法16从一个地理坐标$\mathbf{S_1}$（单位：度）出发，在距离$d_k$（单位：km）和正向方位角$\alpha_{12}$（单位：度）处，求得地理坐标$\mathbf{S_k}$（单位：度）。在这些算法中，$a = 6378.1370$是地球半长轴，$f = \frac{1}{298.257223563}$是地球椭球扁率，根据世界地质调查（WGS）1984（WGS84）标准。

### 算法15 反向Vincenty算法，从$(\phi_1, \xi_1)$到$(\phi_2, \xi_2)$求距离$d$（km）和正向/反向方位角$\alpha_{12}/\alpha_{21}$（度）

```
Ensure: $a = 6378.1370, f = \frac{1}{298.257223563}, \lambda_0 = 9e^{40}$
1: $U_i = atan((1 - f) \tan(\phi_i \frac{\pi}{180})), i = 1, 2$
2: $\lambda = |(\xi_2 - \xi_1) \frac{\pi}{180}|$
3: while $|\lambda - \lambda_0| > e^{-12}$ do
4: $\lambda_0 = \lambda$
5: $\sin(\sigma) = [(\cos(U_2) \sin(\lambda))^2 + (\cos(U_1) \sin(U_2) - \cos(U_2) \sin(U_1) \cos(\lambda))^2]^{0.5}$
6: $\cos(\sigma) = \sin(U_1) \sin(U_2) + \cos(U_1) \cos(U_2) \cos(\lambda)$
7: $\sigma = atan2(\frac{\sin(\sigma)}{\cos(\sigma)})$
8: $\sin(\alpha) = \frac{\cos(U_1) \cos(U_2) \sin(\lambda)}{\sin(\sigma)}$
9: $\cos(2\sigma_m) = \cos(\sigma) - \frac{2 \sin(U_1) \sin(U_2)}{1 - \sin^2(\alpha)}$
10: $C = \frac{f[4 + f[4 - 3(1 - \sin^2(\alpha))](1 - \sin^2(\alpha))]}{16}$
11: $\lambda = |(\xi_2 - \xi_1) \frac{\pi}{180}| + f(1 - C) \sin(\alpha)\{\sigma + C \sin(\sigma)[\cos(2\sigma_m) + C \cos(\sigma)(-1 + 2 \cos^2(2\sigma_m))]\}$
12: end while
13: $u^2 = \frac{(a^2 - b^2)(1 - \sin^2(\alpha))}{b^2}$
14: $A = 1 + \frac{u^2[4096 + u^2[-768 + u^2(320 - 175u^2)]]}{16384}$
15: $B = \frac{u^2[256 + u^2[-128 + u^2(74 - 47u^2)]]}{1024}$
16: $\Delta\sigma = B \sin(\sigma)[\cos(2\sigma_m) + \frac{B}{4}[\cos(\sigma)(-1 + 2 \cos^2(2\sigma_m)) - \frac{B}{6} \cos(2\sigma_m)(-3 + 4 \sin^2(\sigma))(-3 + 4 \cos^2(2\sigma_m))]]$
17: $d = aA(1 - f)(\sigma - \Delta\sigma)$
18: $\alpha_{12} = \frac{[atan2(\frac{\sin(U_2)\sin(\lambda)}{\cos(U_1)\sin(U_2) - \sin(U_1)\cos(U_2)\cos(\lambda)}) + 2\pi) \mod 2\pi]180}{\pi}$
19: $x = atan2(\frac{\cos(U_1)\sin(\lambda)}{-\cos(U_2)\sin(U_1) + \sin(U_2)\cos(U_1)\cos(\lambda)})$
20: $\alpha_{21} = \frac{[(x + 2\pi U(\pi - x) - \pi U(x - \pi) + 2\pi) \mod 2\pi]180}{\pi}$
```

如图6.1所示，其中虚线代表球面模型，并显示了带有轴的地球椭球体。由于ITM传播依赖于TX和RX之间大圆路径的高程[10, 13–16]，为了获得高程，需要计算沿大圆路径的地理坐标。这可以通过算法17来完成，该算法首先使用算法15求出从地理坐标$\mathbf{S}_1$到$\mathbf{S}_2$的距离$d$（单位：km）和方位角$\theta$（单位：度），从而找到从地理坐标$\mathbf{S}_1$到$\mathbf{S}_2$的大圆坐标。接下来，利用计算出的距离$d$来计算大圆路径上的点数$n$，点间距为$\Delta d_0$ km，最大点数为$n_{Max}$。

然后，对于这$n$个大圆点，计算点间距离$\Delta d = \frac{d}{n-1}$（单位：km）。最后，利用算法16计算$n$个点$\mathbf{S}_{ik}$，其中下标$i$表示“中间”，意指$\mathbf{S}_1$到$\mathbf{S}_2$之间的中间点，这些点位于距离$k\Delta d$处，其中$k \in \{0, 1 \ldots, n\}$。算法17的实现在[12]中给出。既然大圆路径上的地理坐标已经计算出来，它们的坐标$\mathbf{S}_{ik}$就可以利用高程数据库和相关算法（如第6.3.1节所述）来提取高程。此外，ITM可以使用典型的气候和折射率指数值[10]，或者它们

## 6.2 大地线计算

### 算法 16 正向 Vincenty 算法：从点 $\mathbf{S}_1$（度）出发，沿正向方位角 $\alpha_{12}$（度）前进距离 $d_k$（公里），求得点 $\mathbf{S}_k$（度）

确保：$a = 6378.1370$, $f = \frac{1}{298.257223563}$, $\sigma_0 = e^{40}$

```
1: $U_1 = atan((1 - f) \tan(\frac{\phi_1 \pi}{180}))$
2: $\sigma_1 = atan2(\frac{tan(U_1)}{cos(\alpha_1)})$
3: $\sin(\alpha) = \cos(U_1) \sin(\frac{\alpha_{12} \pi}{180})$
4: $u^2 = \frac{a^2(1 - \sin^2(\alpha))[1 - (1 - f)^2]}{(1 - f)a^2}$
5: $A = 1 + \frac{u^2[4096 + u^2[-768 + u^2(320 - 175u^2)]]}{1024}$
6: $B = \frac{u^2[256 + u^2[-128 + u^2(74 - 47u^2)]]}{1024}$
7: if $d_k > e^{-20}$ then
8: $\sigma = \frac{d_k}{(1 - f)aA}$
9: while $|\sigma - \sigma_0| > e^{-12}$ do
10: $\sigma_0 = \sigma$
11: $2\sigma_m = 2\sigma_1 + \sigma$
12: $\Delta\sigma = B \sin(\sigma)\{\cos(2\sigma_m) + 0.25B[\cos(\sigma)(-1 + 2\cos^2(2\sigma_m) - \frac{B}{6} \cos(2\sigma_m)(-3 + 4\sin^2(\sigma))(-3 + 4\cos^2(2\sigma_m)))]\}$
13: $\sigma = \frac{d_k}{(1 - f)aA} + \Delta\sigma$
14: end while
15: $y = (1 - f)[\sin^2(\alpha) + (\cos(U_1) \cos(\sigma) \cos(\frac{\alpha_{12} \pi}{180}) - \sin(U1) \sin(\sigma))^2]^{0.5}$
16: $\phi_k = atan2(\frac{\sin(U_1) \cos(\sigma) + \cos(U_1) \sin(\sigma) \cos(\frac{\alpha_{12} \pi}{180})}{y}, \frac{180}{\pi})$
17: $\lambda = atan2(\frac{\sin(\sigma) \sin(\frac{\alpha_{12} \pi}{180})}{\cos(U_1) \cos(\sigma) - \sin(U_1) \sin(\sigma) \cos(\frac{\alpha_{12} \pi}{180})})$
18: $C = \frac{f(1 - \sin^2(\alpha))\{4 + f[4 - 3(1 - \sin^2(\alpha))]\}}{16}$
19: $L = \lambda - (1 - C)f \sin(\alpha)[\sigma + C \sin(\sigma)[\cos(2\sigma_m) + C \cos(\sigma)(2\cos^2(2\sigma_m) - 1)]]$
20: $\xi_k = \frac{180L + \xi_1 \pi}{\pi}$
21: end if
```

### 算法 17 $\mathbf{S}_1$ - $\mathbf{S}_2$ 大圆路径点 $S_{i,k}$ 计算，其中 $i$ 表示“中间点”

确保：$k = 0$，设置 $\Delta d_0$ 和 $n_{Max}$。

```
1: 求 $\mathbf{S}_1$ - $\mathbf{S}_2$ 距离 $d$，方位角 $\theta$（算法 15）。
2: $n = max\{min\{\frac{d}{\Delta d_0}, n_{Max}\}, 1\}$。
3: $\Delta d = \frac{d}{n - 1}$
4: for $k \in \{0, 1, \dots, n\}$ do
5: 求 $S_{ik} = (\phi_{ik}, \xi_{ik})$，$k = 0, 1, \dots, n - 1$，位于距离 $k\Delta d$ 公里处，方位角（算法 16）。
6: end for
```

![](img/94d10ea29e7a82d75694488c1acb2caa_144_0.png)

**图 6.1** WGS84 地球椭球体

可从数据库中提取，如第 6.3 节所示。文献 [12] 中的实现设置 $n_{Max} = 1501$ 个点，$\Delta d_0 = 0.03$ 公里，但选择任何其他正间距和点数也是有效的。

如前所述，这些大地线方法的实现可在开源 git 仓库 [12] 中找到，获取代码库的说明见第 6.5 节。一旦获得代码，您可以在 `src/harness/reference_models/geo/vincenty.py` 中看到算法 15 的实现，其函数 `GeodesicDistanceBearing` 如图 6.2 所注，实现了算法 15，用于返回从一个地理坐标到另一个地理坐标的距离、正向方位角和反向方位角，这些是该函数的输入。

另一方面，`src/harness/reference_models/geo/vincenty.py` 中的函数 `GeodesicPoint` 实现了算法 16，即正向 Vincenty 算法，用于返回从另一个输入地理坐标出发，沿输入距离（公里）和正向方位角（度）所到达的地理坐标，如图 6.3 所示。虽然此函数可以接受一个输入距离向量以返回一个输出地理坐标向量，但也有一个标量版本的上述函数，它输入单个距离（公里）并返回一对地理坐标。此函数名为 `GeodesicPoint`，当输入距离向量中只有一个元素时，它等同于 `GeodesicPoints`。

此外，算法 17 的实现在 `src/harness/reference_models/geo/vincenty.py` 的函数 `GeodesicSampling` 中，如图 6.4 所示，它依赖于前面提到的正向 Vincenty 实现（即算法 16），该实现位于函数 `GeodesicPoints` 中。

![](img/94d10ea29e7a82d75694488c1acb2caa_145_0.png)

图 6.2 逆向 Vincenty 算法（算法 15）在开源 git 仓库 [12] 的 `src/harness/reference_models/geo/vincenty.py` 中的函数 $GeodesicDistanceBearing$ 中实现

![](img/94d10ea29e7a82d75694488c1acb2caa_145_1.png)

图 6.3 正向 Vincenty 算法（算法 16）在开源 git 仓库 [12] 的 `src/harness/reference_models/geo/vincenty.py` 中的函数 $GeodesicPoints$ 中实现

## 6.3 数据库

本节介绍用于计算 ITM 传播损耗的数据库。这些是地形高程、地表折射率指数和气候，如第 6.3.1 和 6.3.2 节所示。

### 6.3.1 地形剖面

下文中的高程剖面指的是第 6.2 节所述的大圆路径 $\{S_{ik}, k = 0, 1, \dots, n_{Max}\}$ 的平均海平面以上（AMSL）高程。

![](img/94d10ea29e7a82d75694488c1acb2caa_146_0.png)

图 6.4 大圆路径计算（算法 17）在开源 git 仓库 [12] 的 `src/harness/reference_models/geo/vincenty.py` 中的函数 *Geodesic-Sampling* 中实现

上述大圆路径地理坐标的高程从数字高程模型（DEM）数据库中提取，其中一个开源数据库是由美国地质调查局（USGS），即国家高程数据（NED），以 1 弧秒（arcs）分辨率、1 度分幅进行测量的 [17]。

每个高程分幅由其西北角唯一标识，当分幅西北角纬度/经度位于北半球/西半球或南半球/东半球时，分别以“N”/“W”或“S”/“E”为前缀的整数纬度/经度。例如，分幅 N37W078 和 S04E171 分别覆盖纬度/经度范围 (36, 37]/[−78, −77) 和 (−5, −4]/[171, 172) 度。对于大圆路径上的第 $k$ 个点 $\mathbf{S}_{i,k} = (\phi_{i,k}, \xi_{i,k})$，相关分幅为 $(\lceil \xi_{i,k} \rceil, \lceil \phi_{i,k} \rceil)$。每个 1 度分幅包含 3612 行和 3612 列，其中第 6 – 3600 行/列唯一构成 1 度的高程数据，间距为 $\frac{1}{3600}$ 角秒。

然后，点 $\mathbf{S}_{i,k}$ 的高程 $e_{i,k}$ 可以从由 $\lceil \phi_{i,k} \rceil$ 和 $\lceil \xi_{i,k} \rceil$ 指定的分幅（记为 $E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}$）中，通过该点的四个邻居（即左上、右上、左下和右下邻居）的高程 $E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}[n]$、$E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}[n+3612]$、$E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}[n+1]$ 和 $E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}[n+3613]$ 进行双线性插值 [18] 获得，如公式 (6.2) 所示，其实现见文献 [12]。

$$e_{i,k} = E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}[n](1 - \Delta Y)(1 - \Delta X) + E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}[n+1]\Delta X(1 - \Delta Y) + E_{\lceil \phi_{i,k} \rceil, \lceil \xi_{i,k} \rceil}[n+3612]\Delta Y(1 - \Delta X)$$

![](img/94d10ea29e7a82d75694488c1acb2caa_147_0.png)

图 6.5 点高程计算在开源 git 仓库 [12] 的 *src/harness/reference_models/geo/terrain.py* 中的函数 *GeodesicSampling* 中实现

$+ E_{\widetilde{\lfloor \phi_{i,k} \rfloor}, \widetilde{\lfloor \xi_{i,k} \rfloor}}[n + 3613] \Delta Y \Delta X$

方括号内的数字是分幅 $E_{\widetilde{\lfloor \phi_{i,k} \rfloor}, \widetilde{\lfloor \xi_{i,k} \rfloor}}$ 中元素的索引，从 0 开始，因为每个 $3612 \times 3612$ 分幅是二维矩阵的一维向量版本，按行排列。例如，第二行第三列（索引 1 和 2）可以在一维等效位置 $(2-1) \times 3612+1$ 找到。插值权重为 $R = 3600(\lfloor \phi_{i,k} \rfloor - \phi_{i,k}) + 5.5$, $C = 3600(\lfloor \xi_{i,k} \rfloor - \xi_{i,k}) + 5.5$, $\Delta Y = R - \lfloor R \rfloor$, $\Delta X = C - \lfloor C \rfloor$, 以及 $n = \lfloor C \rfloor + 3612 \lfloor R \rfloor$。高程计算的实现在 *src/harness/reference_models/geo/terrain.py* 的函数 *GetTerrainElevation* 中，如图 6.5 所示，该函数返回输入地理坐标的高程。

此外，两个地理坐标之间大圆路径高程的实现在 *src/harness/reference_models/geo/terrain.py* 的函数 *TerrainProfile* 中，如图 6.6 所示，该函数根据算法 17 计算大圆路径，并依赖前面提到的函数 *GetTerrainElevation* 计算/返回大圆路径地理坐标处的高程。接下来，第 6.3.2 节描述了 ITM 传播模型将使用的气候和地表折射率指数参数。

### 6.3.2 地表折射率和气候

气候数据库，即国际电信联盟无线电通信部门（ITU-R）无线电波传播（ITU-R）建议 2001（ITU-R P.2001）[19] 中出现的 $360 \times 720$ 矩阵 $\widetilde{A}$，包含全球气候代码，其值来自集合 $\{0, 1, 2, 3, 4, 5, 6, 7\}$，其元素分别对应集合 {缺失数据、赤道气候、亚热带、海洋性热带、沙漠、大陆性温带、陆地海洋性温带、海洋海洋性温带} 的元素，位于纬度 $89.75 - 0.5n, n =$

## 6 传播建模

![](img/94d10ea29e7a82d75694488c1acb2caa_148_0.png)

图 6.6 大圆仰角计算在开源代码库 [12] 的 `src/harness/reference_models/geo/terrain.py` 文件中的 *TerrainProfile* 函数中实现。

纬度为 89.75 − 0.5n, n = 0, 1, . . . , 359，经度为 −179.75 + 0.5m, m = 0, 1, . . . , 719。另一方面，出现在 ITU-R P.452 [20] 中的折射率指数，表示电波在地球上传播的衰减程度，是一个 121 × 241 的矩阵 $\widetilde{B}$，其纬度为 90 − 1.5n, n = 0, 1, . . . , 120，经度为 (1.5m + 180 mod 360) − 180, m = 0, 1, . . . , 240。根据 [12]，从点 ($\phi_1$, $\xi_1$) 到 ($\phi_2$, $\xi_2$) 的大圆路径，其距离为 $d$，方位角为 $\alpha_{12}$，其气候参数 $K_{\text{Climate}}$ 通过以下步骤计算，这些步骤在算法 18 中进行了简要总结。

1.  根据算法 16，计算从 ($\phi_1$, $\xi_1$) 出发，距离为 0.5d km，方位角为 $\alpha_{12}$ 的中点坐标 ($\phi_M$, $\xi_M$)。
2.  从上述气候数据库中，找到最接近中点坐标的行 ($\lfloor \frac{89.75 - \phi_M}{0.5} \rfloor + 0.5$) 和列 ($\lfloor \frac{\xi_M + 179.75}{0.5} \rfloor + 0.5$)) 处的中点气候代码 $\beta_{\phi_M \xi_M}$。
3.  提取为 0 的 $\beta_{\phi_M \xi_M}$ 在计算时映射为 7，而值为 7 的 $\beta_{\phi_M \xi_M}$（无论是海洋性温带气候还是映射为 7 的缺失数据类别）则需要进一步计算点 ($\phi_1$, $\xi_1$) 和 ($\phi_2$, $\xi_2$) 的相同参数 $\beta_{\phi_i \xi_i}$，i = 1, 2，并选择这些端点 $\beta_{\phi_i \xi_i}$ 值中的最小值作为 $k_{\text{Climate}}$；否则，中点 $K_{\text{Climate}} = \beta_{\phi_M \xi_M}$。
4.  使用公式 (6.3) 从邻近点进行插值，即双线性插值 [18]。

$k_{\text{Refractivity}} = \widetilde{B} \left( \frac{90 - \phi_M}{1.5} + 1, \frac{\xi_M}{1.5} + 1 \right) \left( \frac{90 - \phi_M}{1.5} - \lfloor \frac{90 - \phi_M}{1.5} \rfloor \right) \left( \frac{\xi_M}{1.5} - \lfloor \frac{\xi_M}{1.5} \rfloor \right)$

$+ \tilde{B} \left( \frac{90 - \phi_M}{1.5}, \frac{\xi_M}{1.5} \right) \left( 1 - \frac{90 - \phi_M}{1.5} + \lfloor \frac{90 - \phi_M}{1.5} \rfloor \right) \left( 1 - \frac{\xi_M}{1.5} + \lfloor \frac{\xi_M}{1.5} \rfloor \right)$

$+ \tilde{B} \left( \frac{90 - \phi_M}{1.5}, \frac{\xi_M}{1.5} + 1 \right) \left( 1 - \frac{90 - \phi_M}{1.5} + \lfloor \frac{90 - \phi_M}{1.5} \rfloor \right) \left( \frac{\xi_M}{1.5} - \lfloor \frac{\xi_M}{1.5} \rfloor \right)$

$+ \tilde{B} \left( \frac{90 - \phi_M}{1.5} + 1, \frac{\xi_M}{1.5} \right) \left( \frac{90 - \phi_M}{1.5} - \lfloor \frac{90 - \phi_M}{1.5} \rfloor \right) \left( 1 - \frac{\xi_M}{1.5} + \lfloor \frac{\xi_M}{1.5} \rfloor \right)$

**算法 18** 地表折射率和气候计算
1: 求 $\mathbf{S}_1 - \mathbf{S}_2$ 的距离 $d$，方位角 $\theta$（算法 15）。
2: 求从 $\mathbf{S}_1$ 出发，距离 $0.5d$，方位角 $\theta$ 的点 $(\phi_M, \xi_M)$（算法 16）。
3: for $i \in \{1, 2, M\}$ do
4: $\beta_{\phi_i \xi_i} = \hat{A}(\lfloor \frac{89.75 - \phi_i}{0.5} + 0.5 \rfloor, \lfloor \frac{\xi_i + 179.75}{0.5} + 0.5 \rfloor)$
5: end for
6: 使用公式 (6.3) 得到 $K_{\text{Climate}}$
7: if $\xi_M < 0$ then
8: $\xi_M = \xi_M + 360$
9: end if
10: 应用公式 (6.3) 获得 $k_{\text{Refractivity}}$。

表示来自 ITU-R P.2001 的气候代码和来自 ITU-R P.452 的折射率指数的数据库分别如图 6.7a,b 所示。这些是纬度/经度值 $89.75 - 0.5n, n = 0, 1, \dots, 359$ 和 $-179.75 + 0.5m, m = 0, 1, \dots, 719$ 处的原始数据库值（用于气候代码），以及 $90 - 1.5n, n = 0, 1, \dots, 120$ 和 $(1.5m + 180 \mod 360) - 180, m = 0, 1, \dots, 240$ 处的原始数据库值（用于地表折射率）。

$$k_{\text{Climate}} = \min \left\{ \frac{\gamma_{\phi_i \xi_i}, i \in \{1, 2, M\}}{\beta_{\phi_i \xi_i} (U(7 - \beta_{\phi_i \xi_i}) - U(\beta_{\phi_i \xi_i} - 1)) + 7\delta(\beta_{\phi_i \xi_i})} \right\} \times \prod_{j=1}^2 \delta(\gamma_{\phi_j \xi_j} - 7) + \gamma_{\phi_m \xi_m} U(6 - \gamma_{\phi_m \xi_m}) \quad (6.3)$$

公式 (6.2) 所示的双线性插值 [18] 如图 6.8 所示，该图显示了需要进行数据计算的点（无论是需要仰角的地理坐标，还是需要折射率的坐标），即黑色圆圈，其西北、东北、西南和东南方向的直接邻近点分别是黄色、紫色、绿色和粉色的点，这些点是图 6.8 中间黑色点最近的地理坐标。

上述邻近点的值是底层数据库（如第 6.3.1 节所述的 USGS 1 角秒仰角数据库 [17]）中，对于需要计算（仰角或折射率）的黑色点而言，具有值的最近点，或者

![](img/94d10ea29e7a82d75694488c1acb2caa_150_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_150_1.png)

如第 6.3.2 节所述的 ITU-R P.452 [20]。接下来，从底层数据库中提取上述每个邻近点的数据值；这些将是黄色、紫色、绿色和粉色点（即地理坐标）的平均海平面（AMSL）仰角，或它们的折射率指数。接下来，第 6.4 节解释 ITM 传播路径损耗 [21]。

然后，邻近点的提取值根据与待分配权重的点对角线相对的矩形面积进行加权。这些面积的颜色与邻近点的颜色相同。例如，粉色地理坐标（黑色点的东南邻近点）的权重是图 6.8 左上角粉色矩形的面积。以仰角提取为例，这些点的仰角乘以指定的面积。最后，将加权邻近点值的乘积相加，得出黑色点的最终结果。对于仰角或地表折射率，这些参数乘以它们对应的面积，乘积相加得出最终的仰角或地表折射率。两个地理坐标之间大圆路径的折射率实现在 `src/harness/reference_models/geo/refractivity.py` 文件的 `Refractivity` 函数中，该函数计算/返回地理坐标处的折射率。类似地，气候代码计算的实现在 `src/harness/reference_models/geo/tropoclim.py` 文件的 `TropoClim` 函数中，如图 6.9 所示。接下来，

![](img/94d10ea29e7a82d75694488c1acb2caa_151_0.png)

图 6.9 气候/折射率计算在开源代码库 [12] 的 `src/harness/reference_models/geo/tropoclim.py`/`src/harness/reference_models/geo/refractivity.py` 文件中的 TropoClim/Refractivity 函数中实现。

第 6.3.2 节描述了 ITM 传播模型将使用的气候和地表折射率指数参数。

## 6.4 ITM 传播路径损耗

ITM [21] 是一个基于电磁理论并从大量测量数据中推导出的统计模型，它通过绕射和对流层散射现象来估计无线电传播路径损耗。ITM 为较大距离（公里量级）以及农村地区（其中地形平均海平面仰角而非人造杂波构成了环境的主要部分）提供了精确的建模。如前所述，ITM 有两种操作模式，分别称为点对点预测模式（P2PM）和区域预测模式（APM）[21]。下文中，ITM 的使用均指 P2PM ITM。ITM 已被一些公民无线电宽带服务（CBRS）[12] 背景下的应用程序采用，并且可以从 CBRS 相关的 Winnforum [12] 和国家电信和信息管理局（NTIA）[22] 获得参考开源代码。此外，ITM 及其准备模块/参数的细微差别（在第 6.3.1、6.2 和 6.3.2 节中提及）已经通过 NTIA、国防部（DOD）和各种相关商业实体的持续和广泛反馈进行了广泛审查，并且所有内容都包含在 CBRS [12] 提供的参考代码中，这使得所有模块都易于使用。ITM 依赖于大圆路径 [21] 的平均海平面仰角，简称路径剖面（第 6.3.1 节）。要使用 ITM，需要从发射机（TX）到其接收机（RX）沿其大圆路径提取地形剖面，提供 TX 和 RX 天线离地高度（AGL），计算大圆路径地表折射率（第 6.3.2 节）和气候（第 6.3.2 节），然后 ITM 以分贝（dB）为单位估计信号衰减。

ITM 适用于 20 MHz–20 GHz 频段，距离范围 0.1–2000 km，天线离地高度 0.5–3000 m，以及具有垂直

### 算法 19 ITM 高级算法

1.  使用算法 15 计算发射-接收距离 $d$ 和前向方位角 $\alpha_{12}$。
2.  通过算法 17 找到大圆长度 $n$ 和点。
3.  使用 USGS 数据库（第 6.3.1 节）和公式 (6.2) 中的双线性插值，找到大圆高程剖面 $e_{i1}, \dots, e_{in}$。
4.  通过算法 18 计算折射率和气候。
5.  计算 ITM 路径损耗 $L_{\text{ITM}}$。

或水平极化 [21]。ITM 是发射-接收距离以及信号随时间变化的函数。ITM 的使用准备涉及多种大地测量计算以考虑地球曲率；因此，任何地理计算都应考虑地球曲率的细微差别。此类计算的算法在第 6.2 节中已作解释。此外，ITM 计算需要利用地形高程数据库（在第 6.3.1 节中解释）和折射率/气候参数（第 6.3.2 节）。这在算法 19 中进行了总结。虽然 ITM 明确评估了由于地形平均海平面高程造成的信号损耗，但模型中也包含了由于植被、人造建筑、树叶和波导效应造成的损耗，其程度与原始测量中存在的情况一致 [21, 23]。该模型包含一些变异性，以置信度和可靠性表示 [21]，旨在隐式地反映地面杂波的存在，因为变异性参数是基于可能包含植被和人造物体的路径上的测量。该模型的另一个局限性是其预测依赖于数字地形数据库和剖面提取方法。例如，对于通信链路，ITM 采用 30 角秒数据库并以 500 米间隔提取高程点，与从 3 角秒数据库以 50 米间隔提取高程点相比，可能产生显著不同的结果。该模型的另一个局限性是缺乏降水引起的损耗、一天中的时间和一年中的季节 [21]。ITM 的一个实现位于 `src/harness/reference_models/propagation/wf_itm.py` 的函数 `$CalcItmPropagationLoss$` 中，该函数计算/返回从位于输入地理坐标和天线地面高度的发射机到位于输入地理坐标和天线地面高度的接收机的 ITM 路径损耗，如图 6.10 所示。此函数是端到端函数，包括算法 17 中的大圆计算、第 6.3.1 节中的高程计算以及算法 18 中的折射率/气候计算，并应通过第 6.5.2 节中介绍的包装器调用。

## 6.5 Python 代码

Python 代码版本 2.7 [24]，适用于 Ubuntu 风格的 Linux [25]，位于 [12]。该仓库包含用于评估频谱接入系统 (SAS) 软件合规性的代码和数据库，该系统由联邦通信委员会 (FCC) 第 12–354 号文件定义为授权访问 3550–3700 MHz CBRS 的系统。代码库包括第 6.2 节中的大地测量计算、第 6.3.1 节中的高程计算、第 6.3.2 节中的气候/折射率计算以及第 6.4 节中的传播计算。安装说明在第 6.5.1 节中提供。

![图 6.10 ITM 路径损耗计算在开源 git 仓库 [12] 的 *src/harness/reference_models/propagation/wf_itm.py* 中的函数 *CalcItmPropagationLoss* 中实现](img/94d10ea29e7a82d75694488c1acb2caa_153_0.png)

### 6.5.1 代码库安装

可以按照如下所示获取代码。接下来应安装 “pip” Python 包管理系统 [26]。然后，需要 “libgeos” 二进制库 [27] 来支持 Python shapely 库。接着，应安装支持 Python XML 库的 [28] 二进制库。可能需要配置特定于平台的 C++ 解释器以完成安装。接下来，应安装处理地理空间数据方法的 libgdal [29] 二进制库。此外，项目代码利用了 numpy [30]，它提供了对各种数值方法的帮助。此外，需要安装 [31] 来处理程序中使用的地理形状。

此外，需要 pyJWT [32]、pykml [33]、cryptography 和用于在 Python 中处理 KML 地理空间文件的 [34] 二进制库。还需要 Python Shape-file Library (PyShp)，它在纯 Python 中读写环境系统研究所 (ESRI) Shape-files。此外，应安装 ftputil [35]，这是一个高级 FTP 客户端 Python 库，它实现了用于访问 FTP 服务器的虚拟文件系统。另外，需要 jsonschema [36] 来处理 JavaScript 对象表示法 (JSON)，pyopenssl [37] 来处理开放安全套接字层 (SSL)，mock [38] 来处理/创建模拟软件测试，以及 functools [39] 库来支持高级 functools。

此外，应安装进程和系统实用程序 (psutil) [40]，这是一个跨平台库，可以通过实现许多 UNIX 功能来检索运行进程和系统利用率（如中央处理器 (CPU)、内存、网络和磁盘）的信息。还需要 portpicker，它提供了一个应用程序编程接口 (API) 来定位和返回可用的网络端口，适用于单元测试。假设它们在 Ubuntu 终端中运行，上述步骤总结如下。

```
git clone https://github.com/Wireless-Innovation-Forum/Spectrum-Access-System.git
sudo apt install python-pip
sudo apt-get install libgeos-dev
pip install --user https://github.com/matplotlib/basemap/archive/master.zip
pip install GDAL
pip install numpy
pip install Shapely
pip install PyJWT
pip install pykml
pip install cryptography
pip install pyshp
pip install ftputil
pip install jsonschema
pip install pyOpenSSL
pip install mock
pip install functools32
pip install psutil
pip install portpicker
```

接下来，需要获取第 6.3 节中解释的 USGS 1 角秒高程数据和气候/折射率数据。该仓库位于 [41]。完整数据集大约为 52 千兆字节 (GB)。此外，需要从大文件存储 (LFS) [42] 检索原始文件以替换大文件。接下来，运行解压下载的数据库的命令。

```
git clone https://github.com/Wireless-Innovation-Forum/SAS-Data.git
git lfs install
git lfs pull
python extract_geo.py
python extract_census.py
```

接下来，必须在从 [12] 获取的代码仓库的文件 *src/harness/reference_models/geo/CONFIG.py* 中指定 NED 的位置。或者，强烈建议在主代码仓库中创建软链接——Ubuntu 命令 `ln -s`——将下载的数据库中的 *data/geo/ned/* 指向 *SAS-Data/ned/data/geo/ned/*。另一个选项是将解压的文件移动到主代码仓库的目录 *data/geo/ned/* 中。最终，由于位于 *src/harness/reference_models/propagation/itm/its/itm.cpp* 的 ITM 代码是 C++ 代码，应启用 Python 来调用它。为此，可以导航到 *src/harness/reference_models/propagation/itm/* 并运行 *setup.py* Python 代码，这将在 *src/harness/reference_models/propagation/itm/its/* 中生成 *itm_its.so* 文件，这是 Python 运行以调用 C++ 文件 *itm.cpp* 的文件。这些在下面的脚本片段中进行了总结。接下来，第 6.5.2 节创建了额外的代码包装器来调用 ITM 传播并返回发射机和接收机之间的路径损耗。

```
cd src/harness/reference_models/propagation/itm/
python setup.py build_ext -i
```

### 6.5.2 传播代码运行

代码包装器如下所示，应放置在目录中。此脚本将发射机地理坐标和地面高度设置为 (30.745948, −81.590209) 度和 10 米，将接收机地理坐标和地面高度设置为 (30.316543, −81.345152) 度和 1.5 米，将发射机工作频率设置为 3000 MHz，将发射机设置为室外，将 ITM 可靠性设置为 0.5。如果将发射机设置为室内，代码将向路径损耗添加 15 dB，当前返回值为 186.32859 dB。此外，0.5 的可靠性代表 ITM 的中值传播损耗 [21]。

```python
from math import ceil
from reference_models.propagation import wf_itm
from reference_models.geo import vincenty
import numpy as np
dTxLat = 30.745948
dTxLon = -81.590209
dTxH = 10
dRxLat = 30.316543
dRxLon = -81.345152
dRxH = 1.5
dFreqMhz = 3000
bTX_indoor = False
dReliability = 0.5
```

14  db_lossItm = wf_itm.CalcItmPropagationLoss(dTxLat, ...
        dTxLon, dTxH, dRxLat, dRxLon, dRxH, reliability= ...
        dReliability, bTX_indoor=False, freq_mhz=dFreqMhz)
15  print(db_lossItm)

## 6.6 章节总结

本章介绍了ITM传播损耗的计算方法，通过计算大圆坐标、其海拔高度以及气候/折射率来计算路径损耗。本章包含了基于Vincenty正向和反向大地测量计算的大圆路径算法，并提供了相应算法。然后，本章介绍了可从中提取海拔高度的数据库，并展示了从相关数据库片段中提取海拔高度的算法。本章涵盖了大圆路径的气候和折射率计算，并描述了ITM路径损耗的计算过程。最后，本章以提供开源代码库、如何获取代码库以及如何运行代码库作为结束。

### 参考文献

1.  H. Friis, A note on a simple transmission formula, in *IRE Proc* (1946)
2.  M. Ghorbanzadeh, Resource allocation and end-to-end quality of service for cellular communications systems in congested and contested environments, in *Ph.D. Thesis, Virginia Tech* (2015)
3.  M. Ghorbanzadeh, A. Abdelhadi, C. Clacy, *Cellular Communications Systems in Congested Environments Resource Allocation and End-to-End Quality of Service Solutions with MATLAB* (Springer, Berlin, 2017)
4.  J. Egli, Radio propagation above 40 mc over irregular terrain, in *Proceedings of the IRE. IEEE* (1957)
5.  M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clacy, Radar inband and out-of-band interference into LTE macro and small cell uplinks in the 3.5 GHz band, in *Proceedings of the 2015 IEEE Wireless Communications and Networking Conference (WCNC)* (2015)
6.  M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clacy, Radar in-band interference effects on macrocell LTE uplink deployments in the U.S. 3.5 GHz band, in *Proceedings of the 2015 International Conference on Computing, Networking and Communications (ICNC)* (2015)
7.  M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clacy, Radar interference into lte base stations in the 3.5 GHz band, in *Elsevier, Physical Communication* (2016)
8.  H. Shajaiah, M. Ghorbanzadeh, A. Abdelhadi, C. Clacy, Application-aware resource allocation based on channel information for cellular networks, in *Proceedings of the 2019 IEEE Wireless Communications and Networking Conference (WCNC)* (2019), pp. 1–6
9.  M. Ghorbanzadeh, A. Abdelhadi, C. Clacy, Application-aware resource allocation of hybrid traffic in cellular networks. IEEE Trans. Cogn. Commun. Netw. **3**(2), 226–241 (2017)
10. G. Hufford, A. Longley, W. Kissick, A guide to the use of the its irregular terrain model in the area prediction mode, in *US Department of Commerce* (1982)
11. T. Vincenty, Direct and inverse solutions of geodesics on the ellipsoid with application of nested equations, Surv. Rev. 23(176), (1975)
12. Wireless Innovation Forum (2019). https://github.com/wireless-innovation-forum/spectrum-access-system
13. M. Ghorbanzadeh, Y. Chen, K. Ma, C. Clancy, R. McGwier, A neural network approach to category validation of android applications, in IEEE Conference on Computing, Networking, and Communications (ICNC) (2013)
14. M. Ghorbanzadeh, Y. Chen, C. Clancy, Fine-grained end-to-end network model via vector quantization and hidden Markov processes, in Proceedings of the IEEE Conference on Communications (ICC) (2013)
15. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, A utility proportional fairness radio resource block allocation in cellular networks, in Proceedings of the IEEE International Conference on Computing, Networking and Communications (ICNC) (2015)
16. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, A utility proportional fairness bandwidth allocation in radar-coexistent cellular networks, in Military Communications Conference (MILCOM) (2014)
17. O.U.G.S. (USGS), National elevation dataset (ned), in US Geological Survey (2009)
18. FCC, Use of computer-generated terrain data for determining antenna heights above average terrain, in FCC 84-341 (1984)
19. ITU-R Recommendation P.2001, A General Purpose Wide-range Terrestrial Propagation Model in the Frequency Range 30 MHz–50 GHz (2015)
20. ITU-R Recommendation P.452, Prediction Procedure for the Evaluation of Interference between Stations on the Surface of the Earth at Frequencies Above about 0.1 GHz, Radio-communication Sector (2015)
21. G. Hufford, A. Longley, W. Kissick, A Guide to the Use of the its Irregular Terrain Model in the Area Prediction Mode (1982)
22. NTIA ITM Reference Code. https://www.its.bldrdoc.gov/resources/radio-propagation-software/itm/itm.aspx. Accessed: December 2020
23. P. Rice, A. Longley, K. Norton, A. Barsis, Transmission Loss Predictions for Tropospheric Communications Circuits (1978)
24. Python 2.7. https://www.python.org/download/releases/2.7/. Accessed: December 2020
25. Ubuntu for Desktop. https://ubuntu.com/download/desktop. Accessed: December 2020
26. PIP. https://pip.pypa.io/en/stable/installing/. Accessed: December 2020
27. Shapely. http://trac.osgeo.org/geos/. Accessed: December 2020
28. XML for Python. http://lxml.de/installation.html. Accessed: December 2020
29. libgdal for Python. https://pypi.python.org/pypi/gdal/ and http://trac.osgeo.org/gdal/wiki/Downloadinggdalbinaries. Accessed: December 2020
30. numpy for Python. http://www.scipy.org/scipylib/download.html. Accessed: December 2020
31. shapely for Python. https://pypi.python.org/pypi/shapely. Accessed: December 2020
32. pyJWT for Python. https://pypi.python.org/pypi/pyjwt. Accessed: December 2020
33. pykml for Python. https://pythonhosted.org/pykml/installation.html. Accessed: December 2020
34. cryptography for Python. https://pypi.python.org/pypi/cryptography. Accessed: December 2020
35. ftputil for Python. http://ftputil.sschwarzer.net/trac/wiki/documentation. Accessed: December 2020

# 第7章
信道感知资源分配
大规模仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_158_0.png)

## 7.1 引言

在第3章和第4章中，我们介绍了一种新颖的凸效用比例公平最大化方法，用于无线网络中的最优资源分配，并分别为用户设备订阅权重、应用状态权重和应用效用函数参数化了用户、应用状态和服务差异化。在那里，我们为所提出的资源分配开发了一种集中式架构，该架构由eNB在单个阶段根据UE发送给eNB的应用效用参数分配应用速率。此外，我们为第3章中介绍的相同无线资源分配框架提供了一种分布式架构，该架构考虑了应用类型、时间使用以及UE优先级，并分两个阶段从eNB到UE以及由UE到正在运行的应用分配应用速率。虽然我们在第3章中看到了所提方法在真实世界WiFi网络中的有效性，但在现实的大规模无线通信系统中，还有其他因素需要考虑。无线电波会经历各种传播效应[1-7]，包括路径损耗、氧气和水蒸气的吸收[8-14]以及衍射损耗，统称为信道。当说一个UE的信道差时，意味着根据其相对于服务基站的当前位置，基站和UE之间传输的信号（反之亦然）遭受严重的路径损耗，可能还有衍射损耗，导致UE的吞吐量大大降低。在恶劣条件下传输会导致传输损耗和比特错误，因此为了在恶劣信道条件下传输，会使用较低阶的MCS。较低编码的MCS意味着每个符号可以传输的比特数更少。我们在一个大的地理区域上进行了大规模仿真，并展示了所提方法的应用。在进行仿真之前，为了方便起见，重复了第5章的主要内容。

## 7.1 不同信道的epsilon特性

表 7.1 不同信道的epsilon特性

| CQI | M | CR | SE | T1 | T2 | T3 | T4 | T5 | $SNR_{min,lin}$ |
|---|---|---|---|---|---|---|---|---|---|
| 0 | NT | – | – | – | – | – | – | – | – |
| 1 | QPSK | 0.76 | 0.1523 | 1.95 | 2.00 | -7.00 | -3.10 | -4.80 | 0.199526231 |
| 2 | QPSK | 0.12 | 0.2344 | 4.00 | 4.05 | -5.00 | -1.15 | -2.60 | 0.316227766 |
| 3 | QPSK | 0.19 | 0.377 | 6.00 | 5.10 | -3.15 | 1.50 | 0.00 | 0.484172368 |
| 4 | QPSK | 0.3 | 0.6016 | 8.00 | 8.00 | -1.00 | 4.00 | 2.60 | 0.794328235 |
| 5 | QPSK | 0.44 | 0.877 | 10.00 | 10.00 | 1.00 | 6.00 | 4.95 | 1.258925412 |
| 6 | QPSK | 0.59 | 1.1758 | 11.95 | 11.80 | 3.00 | 8.90 | 7.60 | 1.995262315 |
| 7 | 16QAM | 0.37 | 1.4766 | 14.05 | 13.90 | 5.00 | 12.70 | 10.60 | 3.16227766 |
| 8 | 16QAM | 0.48 | 1.9141 | 16.00 | 16.10 | 6.90 | 14.90 | 12.95 | 4.897788194 |
| 9 | 16QAM | 0.6 | 2.4063 | 17.90 | 17.45 | 8.90 | 17.50 | 15.40 | 7.762471166 |
| 10 | 64QAM | 0.45 | 2.7305 | 19.9 | 19.50 | 10.85 | 20.50 | 18.10 | 12.16186001 |
| 11 | 64QAM | 0.55 | 3.3223 | 21.5 | 21.50 | 12.60 | 22.45 | 20.05 | 18.19700859 |
| 12 | 64QAM | 0.65 | 3.9023 | 23.45 | 23.10 | 14.35 | 23.20 | 22.00 | 27.22701308 |
| 13 | 64QAM | 0.75 | 4.5234 | 25.00 | 24.90 | 16.15 | 24.90 | 24.55 | 41.20975191 |
| 14 | 64QAM | 0.85 | 5.1152 | 27.30 | 27.00 | 18.15 | 27.00 | 26.80 | 65.31305526 |
| 15 | 64QAM | 0.95 | 5.554 | 22.00 | 29.10 | 20.00 | 29.10 | 29.60 | 100.00 |

M：调制方式，CR：编码率，SE：频谱效率，T：传输模式 [15]

表 7.1 重复了第5章中使用的LTE下行链路链路自适应参数，即MCS、编码率和编码效率，这些参数用于将信道效应纳入第3章的资源分配优化中。此外，考虑信道效应的资源分配也从第5章重复为下面的公式 (7.1)，其解在第5章的算法20、21和22中给出。接下来，第7.2节将介绍仿真。

$$\max_{\mathbf{k}} \prod_{i=1}^{M} V_i^{\beta_i} \left( \beta k_i \frac{T_{\text{RB}}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1 + SNR_i) \right)$$

$$\text{subject to} \sum_{i=1}^{M} k_i \leq K, k_i \geq 0, \quad i = 1, 2, \ldots, M$$

(7.1)

## 7.2 大规模网络仿真

在此，我们进行大规模网络仿真，以观察考虑信道效应的资源分配的影响。我们考虑弗吉尼亚州（VA）福尔斯彻奇市一个10公里 × 10公里的区域。我们考虑该区域内的一个蜂窝系统，如图7.1所示。该地理区域覆盖了北弗吉尼亚州的福尔斯彻奇市和安南代尔市。图中的红点表示网格的角点。首先，我们需要获取整个地理区域的无线电环境地图（REM）。REM将包括传播路径损耗、衍射损耗以及对流层散射损耗；然而，由于区域的大小，仅存在传播和衍射损耗[16]。为了获取路径损耗，我们使用ITM模型的点对点（P2P）[16]模式。采用ITM的原因是，它是唯一公开可用的、考虑了地形形态和高程的传播模型。它还适用于从VHF到20GHz的广泛频率范围，使其能够适应广泛的应用。

ITM有两种操作模式，即APM和P2P，前者仅考虑地理区域内的平均高程变化，而后者考虑路径上的精确高程。为了获取高程数据，我们下载了1弧秒的USGS NED数据。这些数据免费提供，分辨率为30米。高程数据以32位二进制文件的形式提供。

一旦获得REM，就会在上行链路（UL）和下行链路（DL）方向进行链路预算，以获取信噪比（SNR），这些SNR将用于资源分配算法。将有20个演进型基站（eNB）分布在整个地理区域。我们将使用遗传算法在该区域部署基站，以最大化区域覆盖。值得注意的是，基站的覆盖范围是基于下行链路SNR为1 dB来确定的。由于不同方向的路径损耗不同，覆盖范围将不是圆形的。系统中各eNB服务的用户设备（UE）的SNR图如图7.2所示。我们可以看到，y轴（eNB）显示了我们系统中的20个eNB，x轴（UE）显示了由y轴中每个相应eNB服务的UE。由于UE根据接收到的SNR选择其服务eNB，因此不同eNB中的UE数量也不同。此外，我们可以看到一些UE的SNR非常低（例如eNB 1中的那些）。这是因为我们纯粹随机地分布UE，因此一些UE处于较差的信道条件下。

一旦eNB分布在整个区域，我们就在整个网格中随机分布UE，并使用来自基站的下行链路SNR来帮助UE选择其服务基站。因此，我们不会丢弃基站覆盖范围下的UE，而是随机分布它们，SNR决定了服务基站。然后，利用上行链路SNR获取用于公式 (5.8) 的系数。我们假设使用全向天线且不考虑干扰。UE根据它们从每个基站下行链路方向接收到的最强信号来选择其服务基站。因此，UE将分布在基站的不同小区中，如图7.3所示。

网络规划依赖于上行链路（UP）和下行链路（DL）方向链路预算参数的计算。上行链路链路预算包含固定部分和可变部分。第一部分可以按公式 (7.2) 计算。这里，$P_i$ 是第 $i$ 个UE的有效全向辐射功率（EIRP），它是UE发射功率（dB）和eNB方向增益（dBi）之和。$L_{\text{Cable}}$ 是电缆损耗（dB），$I$ 是干扰余量（dB），$G_{\text{TX}}$ 是eNB天线增益，$G_{\text{MH}}$ 是eNB主头增益 [15]。在仿真中，我们取UE EIRP为24 dBm，干扰余量为2 dB，电缆损耗为1 dB，eNB天线增益为6 dBi，主头增益为2 dB。

$$P_i^{\text{UL}} = P_{\text{UE}} - I + L_{\text{Cable}} + G_{\text{TX}} + G_{\text{MH}} - L_{\text{Implementation Margin}} - L_{\text{Fast Fading Margin}} - L_{\text{Body Loss}} + G_{\text{RX}} - L_{\text{Loss}}$$

此外，在公式 (7.2) 中，我们取实现余量为5 dB，人体损耗为3 dB，接收机增益为6 dB，快衰落余量为5 dB，杂波损耗为12 dB。值得注意的是，12 dB的杂波损耗是保守的，可以使用USGS土地利用土地覆盖（LCLU）数据[17]获得精确的杂波损耗。然而，这超出了本次仿真的范围。此外，接收机（即上行链路方向的eNB）的噪声系数（NF）为2 dB，这累积为接收机噪声基底密度，如公式 (7.3) 所示。加法中的第二项和第三项来自热噪声，在10 MHz LTE和290开尔文（K）温度下评估。

### 算法20 UE信道感知EURA优化算法

```
向eNB发送初始出价 $w_i(1)$。
循环
    从eNB接收影子价格 $p(n)$。
    如果从eNB收到STOP指令，则
        计算分配速率 $k_i^{opt} = \frac{w_i(n)}{p(n)}$。
        停止
    否则
        求解 $k_i(n) = \arg \max_{k_i} \left( \log V_i \left( \beta k_i \frac{T_{RB}}{T_f} \frac{n-m}{n} (0.0087 SNR_i + 0.6821) \log_2(1 + SNR_i) \right) - p(n)k_i \right)$。
        向eNB发送新出价 $w_i(n) = p(n)k_i(n)$。
    结束如果
结束循环
```

### 算法21 eNB EURA优化算法

```
循环
    从UE接收出价 $w_i(n)$。{令 $w_i(0) = 1$ $\forall i$}
    如果 $|w_i(n) - w_i(n-1)| < \delta$ $\forall i$ 则
        向用户 $i$ 分配速率 $k_i^{opt} = \frac{w_i(n)}{p(n)}$。
        停止
    否则
        计算 $p(n) = \frac{\sum_{i=1}^M w_i(n)}{K}$。
        向所有UE发送新的影子价格 $p(n)$。
    结束如果
结束循环
```

### 算法22 UE IURA算法

```
循环
    从eNB接收 $r_i^{opt}$。{通过EURA算法}
    求解
    $\mathbf{r}_i = \arg \max_{\mathbf{r}_i} \sum_{j=1}^{N_i} (\alpha_{ij} \log U_{ij}(r_{ij}) - p_I r_{ij}) + p_I r_i^{opt}$ $\{\mathbf{r}_i = \{r_{i1}, r_{i2}, \dots, r_{iN_i}\}\}$
    将 $r_{ij}$ 分配给第 $j^{th}$ 个应用。
结束循环
```

## 7 信道感知资源分配大规模仿真

$ND_{\mathrm{eNB}} = NF_{\mathrm{eNB}} + 30 + 10 \log(1.38e^{-23} \times 290)$

然后，第 $j$ 个 eNB 位置的信号强度可按公式 (7.4) 计算，其中 $P_{i,j}$ 是从第 $i$ 个 UE 到第 $j$ 个 eNB 的信号强度，其噪声底限密度为 $ND_j$，$L_{\mathrm{REM}}(i, j)$ 是第 $i$ 个 UE 到第 $j$ 个 eNB 之间的路径损耗。

$P_{i,j}^{\mathrm{UL}} = P_i^{\mathrm{UL}} - L_{\mathrm{REM}}(i, j) - ND_j - 10 \log(180 \times 1000)$

此外，在下行链路方向，链路预算可按公式 (7.5) 计算。

$P_i^{\mathrm{DL}} = P_{\mathrm{eNB}} - I + L_{\mathrm{Cable}} + G_{\mathrm{MH}} - L_{\mathrm{Implementation\ Margin}} - L_{\mathrm{Fast\ Fading\ Margin}} - L_{\mathrm{Body\ Loss}} + G_{\mathrm{RX}} - L_{\mathrm{Loss}}$

然后，第 $j$ 个 UE 位置的信号强度可按公式 (7.6) 计算，其中 $P_{i,j}$ 是从第 $i$ 个 eNB 到第 $j$ 个 UE 的信号强度，其噪声底限密度为 $ND_j$，$L_{\mathrm{REM}}(i, j)$ 是第 $i$ 个 eNB 到第 $j$ 个 UE 之间的路径损耗。

$P_{i,j}^{\mathrm{DL}} = P_i^{\mathrm{DL}} - L_{\mathrm{REM}}(i, j) - ND_j - 10 \log(180 \times 1000)$

对于 eNB 1，分配给 UE 的资源单元以及以 Mbps 为单位的吞吐量分别在图 7.4a 和 7.4b 中给出。从图中我们可以观察到，横轴是 UE 索引，表明 eNB 1 正在服务 31 个 UE。纵轴是通过算法 12 和 13 的优化分配的资源单元数量。每个 UE 只运行一个应用。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此执行了信道感知的 EURA。另一方面，在 UE 内部没有信道，IURA 不需要显示任何信道效应，而仅仅是分配给应用，这在第 3 章和第 4 章中已有广泛介绍。此外，图例显示了 UE 的信噪比（单位为 dB）。应用的比特率要求根据 $\{0.25, 1, 5, 0.25, 1, 5, \dots\}$ Mbps。

从图 7.4b 我们可以观察到，信噪比低的 UE 接收到了更多的资源单元，以满足其比特率要求。另一方面，信噪比高的 UE 接收到的资源较少。另一方面，图 7.4a 显示 UE 8、14、15、24 的吞吐量未得到满足。这是由于 UE 8、14、15、20、24、26 和 29 各自具有 -20 dB 的信噪比，它们分别要求 1、1、5、1、5、1 和 1 Mbps 的高比特率，这在低信噪比下意味着需要使用许多资源单元。我们可以在图 7.4b 中看到这些，在 UE 8、14、15、20、24、26 和 29 处有一个峰值，表明算法正在为这些 UE 分配更多的资源单元。

此外，从图 7.5 我们可以看到，UE 8、14、15、20、24、26 和 29 的出价最高，这是由于考虑到它们糟糕的信道条件，它们需要更多的资源。此图显示了算法的最后一次迭代，其中影子价格已经收敛。此外，我们可以在图 7.6a 中观察到 eNB 1 的覆盖区域，正如我们所看到的，覆盖不是圆形的，这是由于 REM 和不同方向的仰角导致不同的信噪比。覆盖区域（显示为黄色）中间的黑色加号是 eNB 1 在 101 × 101 网格中的坐标。侧边栏显示 0（深蓝色）和 1（黄色），分别代表未覆盖和已覆盖的区域。区域中的绿点是散布在整个区域的 UE。正如我们所看到的，一些 UE 不在 eNB 的覆盖范围内，这是由于 UE 仅基于接收的信噪比选择其服务 eNB，因此许多 UE 随机分布在该区域并处于糟糕的信道条件下（特别是那些信噪比为 -20 dB 的 UE，正如我们之前讨论的）。它们只是选择了 eNB1，因为这是它们能接收到的最强信号。此外，我们可以看到 REM，它显示了坐标 (50, 83) 处的一个蓝点，对应于 eNB 1，侧边栏的蓝色代表 0 dB 的损耗，这在 eNB 位置是预期的。然而，随着我们离 eNB 越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为 215 dB。

对于 eNB 2，分配给 UE 的资源单元以及以 Mbps 为单位的吞吐量分别在图 7.7a 和 7.7b 中给出。从图中我们可以观察到，横轴是 UE 索引，表明 eNB 2 正在服务 23 个 UE。纵轴是通过算法 12 和 13 的优化分配的资源单元数量。每个 UE 只运行一个应用。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此执行了信道感知的 EURA。此外，图例显示了 UE 的信噪比（单位为 dB）。应用的比特率要求根据 {0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图 7.7b 我们可以观察到，信噪比低的 UE 接收到了更多的资源单元，以满足其比特率要求。另一方面，信噪比高的 UE 接收到的资源较少。另一方面，图 7.4a 显示 UE 的吞吐量得到了满足。这是由于所有 UE 都处于良好的信道条件下，最低信噪比为 10.1885 dB。我们可以在图 7.7b 中看到，比特率需求更高的 UE 被分配了更多的资源，即对于 UE $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这个说法表明，分配给 UE 1、4、7、... 的速率小于分配给 UE 2、5、8、... 的速率，并且小于分配给 UE 3、6、9、... 的速率（即逐个比较对应的索引）。

此外，从图 7.8 我们可以看到，UE $3 + 3K$ 的出价高于 UE $2 + 3K$，而 UE $2 + 3K$ 的出价又高于 UE $1 + 3K$，这是由于考虑到它们的应用（5 Mbps 对比 1 Mbps 对比 0.25 Mbps），它们需要更多的资源。此图显示了算法的最后一次迭代，其中影子价格已经收敛。此外，我们可以在图 7.9a 中观察到 eNB 1 的覆盖区域，正如我们所看到的，覆盖不是圆形的，这是由于 REM 和不同方向的仰角导致不同的信噪比。覆盖区域（显示为黄色）中间的黑色加号是 eNB 2 在 $101 \times 101$ 网格中的坐标。侧边栏显示 0（深蓝色）和 1（黄色），分别代表未覆盖和已覆盖的区域。区域中的绿点是散布在整个区域的 UE。正如我们所看到的，UE 在 eNB 的覆盖范围内并具有良好的信道条件。它们只是选择了 eNB 2，因为这是它们能接收到的最强信号。此外，我们可以看到 REM，它显示了 eNB 位置处的一个蓝点，对应于 eNB 2，侧边栏的蓝色代表 0 dB 的损耗，这在 eNB 位置是预期的。然而，随着我们离 eNB 越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为 210 dB。

对于 eNB 3，分配给 UE 的资源单元以及以 Mbps 为单位的吞吐量分别在图 7.10a 和 7.10b 中给出。从图中我们可以观察到，横轴是 UE 索引，表明 eNB 3 正在服务 22 个 UE。纵轴是通过算法 12 和 13 的优化分配的资源单元数量。每个 UE 只运行一个应用。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此执行了信道感知的 EURA。此外，图例显示了 UE 的信噪比（单位为 dB）。应用的比特率要求根据 {0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图 7.10b 我们可以观察到，信噪比低的 UE 接收到了更多的资源单元，以满足其比特率要求。另一方面，

## 7.2 大规模网络仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_170_0.png)

图 7.8 UE 向 eNB 2 提交的竞标值

信噪比高的 UE 接收到的资源较少。另一方面，图 7.10a 显示 UE 的吞吐量得到了满足。这是因为所有 UE 都处于良好的信道条件下，最低信噪比为 10.1885 dB。我们可以在图 7.7b 中看到，比特率需求更高的 UE 被分配了更多资源，即对于 UE $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话的意思是，分配给 UE 1、4、7、... 的速率小于分配给 UE 2、5、8、... 的速率，并且小于分配给 UE 3、6、9、... 的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比更高的 UE 被分配的资源更少。例如，UE 6、15 和 18 被分配的 RE 比 UE 3、9 和 12 少，尽管两者的比特率要求都是 5 Mbps。这是因为这些 UE 具有更高的信噪比。此外，在 UE 6、15 和 18 中，最后一个的信噪比最小，为 15.67 dB，而 UE 15 的信噪比为 19.71 dB，这导致 UE 18 比 UE 15 获得更多资源。另一方面，UE 12 在系统中具有最低的信噪比，为 12.97 dB，同时它是一个高比特率要求的应用（5 Mbps），因此它需要更多的 RE，正如算法所分配的那样。

## 7 信道感知资源分配大规模仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_171_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_171_1.png)

(b)

图 7.9 系统包含 23 个 UE，每个 UE 同时运行一个实时应用。(a) eNB 2 覆盖范围。(b) eNB 2 REM

## 7.2 大规模网络仿真

157

![](img/94d10ea29e7a82d75694488c1acb2caa_172_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_172_1.png)

图 7.10 系统包含 22 个 UE，每个 UE 同时运行一个实时应用。(a) eNB 3 的 UE 吞吐量。(b) eNB 3 分配给 UE 的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_173_0.png)

图 7.11 UE 向 eNB 3 提交的竞标值

此外，从图 7.11 中我们可以看到，UE $3 + 3K$ 的竞标值高于 UE $2 + 3K$，后者又高于 UE $1 + 3K$，这是由于它们的应用需要更多资源（5 Mbps 对比 1 Mbps 对比 0.25 Mbps）。此图显示了算法的最后一次迭代，此时影子价格已经收敛。此外，我们可以在图 7.12a 中观察 eNB 1 的覆盖区域，如我们所见，覆盖范围不是圆形的，这是 REM 和不同方向上的海拔高度导致不同信噪比的结果。覆盖区域（显示为黄色）中间的黑色加号是 eNB 3 在 $101 \times 101$ 网格中的坐标。侧边栏显示 0（深蓝色）和 1（黄色），分别代表未覆盖和已覆盖的区域。该区域中的绿点是散布在整个区域中的 UE。如我们所见，UE 位于 eNB 的覆盖范围内，并且具有良好的信道条件。它们简单地选择了 eNB 3，因为这是它们能接收到的最强信号。此外，我们可以看到 REM，它显示了 eNB 位置处的一个蓝点，对应于 eNB 3，侧边栏中的蓝色代表 0 dB 的损耗，这是在 eNB 位置所预期的。然而，随着我们离 eNB 越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为 218 dB。

## 7.2 大规模网络仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_174_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_174_1.png)

(b)

**图 7.12** 系统包含 22 个 UE，每个 UE 同时运行一个实时应用。(a) eNB 3 覆盖范围。(b) eNB 3 REM

对于 eNB 4，分配给 UE 的资源元素以及以 Mbps 为单位的吞吐量分别在图 7.13a 和 7.13b 中给出。从图中我们可以观察到，水平轴是 UE 索引，表明有 28 个 UE 正在由 eNB 4 服务。垂直轴是算法 12 和 13 中优化分配的资源元素数量。每个 UE 只运行 1 个应用。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此执行了信道感知的 EURA。此外，图例显示了 UE 的信噪比（以 dB 为单位）。应用的比特率要求根据 {0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图 7.13b 中我们可以观察到，信噪比低的 UE 接收到更多的资源元素以满足其比特率要求。另一方面，信噪比高的 UE 接收到的资源较少。另一方面，图 7.13a 显示 UE 的吞吐量得到了满足。这是因为所有 UE 都处于良好的信道条件下，最低信噪比为 10.1885 dB。我们可以在图 7.13b 中看到，比特率需求更高的 UE 被分配了更多资源，即对于 UE k，R_{1+3K} < R_{2+3K} < R_{3+3K}。这句话的意思是，分配给 UE 1、4、7、... 的速率小于分配给 UE 2、5、8、... 的速率，并且小于分配给 UE 3、6、9、... 的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比更高的 UE 被分配的资源更少。例如，UE 11、12 和 18 被分配了更多的 RE，因为它们的信噪比较低。特别是，UE 11 的峰值很有趣，尽管它的比特率需求低于需要 5 Mbps 的 UE 12。这个峰值是因为该 UE 处于系统中最低的信噪比情况，为 1.58 dB。我们看到 UE 20 也有类似的行为，与具有 1 Mbps 要求的其他 UE 相比，它获得了更多的 RE，因为它的信噪比较低。另一方面，具有 5 Mbps 高比特率要求的 UE 15 获得的 RE 比其同类 UE 少，因为它处于良好的信道条件下，为 25.16 dB。

此外，从图 7.14 中我们可以看到，UE 3 + 3K 的竞标值高于 UE 2 + 3K，后者又高于 UE 1 + 3K，这是由于它们的应用需要更多资源（5 Mbps 对比 1 Mbps 对比 0.25 Mbps）。此图显示了算法的最后一次迭代，此时影子价格已经收敛。有趣的是，在良好信道条件下需要高资源的 UE 15 的竞标值低于其同类 UE。此外，我们可以在图 7.15a 中观察 eNB 4 的覆盖区域，如我们所见，覆盖范围不是圆形的，这是 REM 和不同方向上的海拔高度导致不同信噪比的结果。覆盖区域（显示为黄色）中间的黑色加号是 eNB 4 在 101 × 101 网格中的坐标。侧边栏显示 0（深蓝色）和 1（黄色），分别代表未覆盖和已覆盖的区域。该区域中的绿点是散布在整个区域中的 UE。如我们所见，UE 位于 eNB 的覆盖范围内，并且具有良好的信道条件。它们简单地选择了 eNB 4，因为这是它们能接收到的最强信号。此外，我们可以看到 REM，它显示了 eNB 位置处的一个蓝点，对应于 eNB 3，侧边栏中的蓝色代表 0 dB 的损耗，这是在 eNB 位置所预期的。然而，随着我们离 eNB 越来越远，路径损耗

## 7.2 大规模网络仿真

161

![](img/94d10ea29e7a82d75694488c1acb2caa_176_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_176_1.png)

(b)

**图 7.13** 系统包含 28 个 UE，每个 UE 同时运行一个实时应用。(a) eNB 4 的 UE 吞吐量。(b) eNB 4 分配给 UE 的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_177_0.png)

图 7.14 UE 向 eNB 4 提交的竞标值

增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为 211 dB。

对于 eNB 5，分配给 UE 的 RE 以及以 Mbps 为单位的吞吐量分别在图 7.16a 和 7.16b 中给出。从图中我们可以观察到，水平轴是 UE 索引，表明有 14 个 UE 正在由 eNB 5 服务。垂直轴是算法 12 和 13 中优化分配的资源元素数量。每个 UE 只运行 1 个应用。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此执行了信道感知的 EURA。此外，图例显示了 UE 的信噪比（以 dB 为单位）。应用的比特率要求根据 {0.25, 1, 5, 0.25, 1, 5, ...} Mbps。最低信噪比为 9.6584 dB。

从图 7.16b 中我们可以观察到，信噪比低的 UE 接收到更多的资源元素以满足其比特率要求。另一方面，信噪比高的 UE 接收到的资源较少。另一方面，图 7.16a 显示 UE 的吞吐量得到了满足。这是因为所有 UE 都处于良好的信道条件下，最低信噪比为 9.6584 dB。我们可以在图 7.16b 中看到，比特率需求更高的 UE 被分配了更多资源，即对于 UE $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话的意思是，分配给 UE 1、4、7、... 的速率

## 7 信道感知资源分配大规模仿真

**图 7.15** 系统包含28个UE，每个UE同时运行一个实时应用。**(a)** eNB 4覆盖范围。**(b)** eNB 4 REM

**图 7.16** 系统包含14个UE，每个UE同时运行一个实时应用。(a) eNB 5下UE的吞吐量。(b) eNB 5分配给UE的资源

**图 7.17** UE向eNB 5提交的竞价。

小于分配给UE 2、5、8、...的速率，并且与分配给UE 3、6、9、...的速率逐一比较（即对应索引相互比较）时也更小。此外，我们看到对于相同的比特率要求，信噪比较高的UE被分配的资源较少。例如，UE 5比UE 2、8、11和14被分配了更多的资源单元，因为它的信道条件更好。

此外，从图7.17中我们可以看到，UE $3 + 3K$的竞价高于UE $2 + 3K$，而后者又高于UE $1 + 3K$，这是由于考虑到它们的应用（5 Mbps vs. 1 Mbps vs 0.25 Mbps），它们需要更多的资源。此图显示了算法最后一次迭代的结果，此时影子价格已经收敛。此外，我们可以在图7.18a中观察到eNB 4的覆盖区域，如我们所见，覆盖范围不是圆形的，这是由于REM和不同方向的海拔差异导致不同的信噪比所致。覆盖区域（显示为黄色）中间的黑色加号是eNB 5在$101 \times 101$网格中的坐标。侧边栏显示0—深蓝色—和1—黄色—分别代表未覆盖和已覆盖的区域。区域中的绿点是散布在整个区域的UE。如我们所见，UE位于eNB的覆盖范围内，并且具有良好的信道条件。它们选择eNB 5仅仅是因为这是它们能接收到的最强信号。此外，我们可以看到REM，它显示在eNB位置有一个蓝点，这对应于eNB 5，侧边栏的蓝色代表0 dB的损耗，这在eNB位置是预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为210 dB。

**图 7.18** 系统包含14个UE，每个UE同时运行一个实时应用。(a) eNB 5覆盖范围。(b) eNB 5 REM

对于eNB 6，分配给UE的资源单元以及以Mbps为单位的吞吐量图分别在图7.19a和7.19b中给出。从图中我们可以观察到，横轴是UE索引，表明有28个UE由eNB 4服务。纵轴是通过算法12和13中的优化分配的资源单元数量。每个UE只有一个应用在运行。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此进行了信道感知的EUR。此外，图例显示了UE的信噪比（以dB为单位）。应用的比特率要求遵循{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.19b中我们可以观察到，信噪比较低的UE接收了更多的资源单元以满足其比特率要求。另一方面，信噪比较高的UE接收的资源较少。另一方面，图7.19a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为9.65 dB。我们可以在图7.19b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话表示分配给UE 1、4、7、...的速率小于分配给UE 2、5、8、...的速率，并且与分配给UE 3、6、9、...的速率逐一比较（即对应索引相互比较）时也更小。此外，我们看到对于相同的比特率要求，信噪比较高的UE被分配的资源较少。例如，UE 9和15比UE 3和5被分配了更多的资源单元，因为它们的信噪比较低。

此外，从图7.20中我们可以看到，UE $3 + 3K$的竞价高于UE $2 + 3K$，而后者又高于UE $1 + 3K$，这是由于考虑到它们的应用（5 Mbps vs. 1 Mbps vs 0.25 Mbps），它们需要更多的资源。此图显示了算法最后一次迭代的结果，此时影子价格已经收敛。有趣的是，在良好信道条件下需要高资源的UE 15的竞价低于其对应项。此外，我们可以在图7.21a中观察到eNB 6的覆盖区域，如我们所见，覆盖范围不是圆形的，这是由于REM和不同方向的海拔差异导致不同的信噪比所致。覆盖区域（显示为黄色）中间的黑色加号是eNB 6在$101 \times 101$网格中的坐标。侧边栏显示0—深蓝色—和1—黄色—分别代表未覆盖和已覆盖的区域。区域中的绿点是散布在整个区域的UE。如我们所见，UE位于eNB的覆盖范围内，并且具有良好的信道条件。它们选择eNB 6仅仅是因为这是它们能接收到的最强信号。此外，我们可以看到REM，它显示在eNB位置有一个蓝点，这对应于eNB 6，侧边栏的蓝色代表0 dB的损耗，这在eNB位置是预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为216 dB。

**图 7.19** 系统包含20个UE，每个UE同时运行一个实时应用。(a) eNB 6下UE的吞吐量。(b) eNB 6分配给UE的资源

**图 7.20** UE向eNB 6提交的竞价

对于eNB 7，分配给UE的资源单元以及以Mbps为单位的吞吐量图分别在图7.22a和7.22b中给出。从图中我们可以观察到，横轴是UE索引，表明有32个UE由eNB 7服务。纵轴是通过算法12和13中的优化分配的资源单元数量。每个UE只有一个应用在运行。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此进行了信道感知的EUR。此外，图例显示了UE的信噪比（以dB为单位）。应用的比特率要求遵循{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

**图 7.21** 系统包含20个UE，每个UE同时运行一个实时应用。(a) eNB 6覆盖范围。(b) eNB 6 REM

## 7.2 大规模网络仿真

**图 7.22** 系统包含32个UE，每个UE同时运行一个实时应用。(a) eNB 7下UE的吞吐量。(b) eNB 7分配给UE的资源

**图 7.23** UE向eNB 7提交的竞价

从图7.22b中我们可以观察到，信噪比较低的UE接收了更多的资源单元以满足其比特率要求。另一方面，信噪比较高的UE接收的资源较少。另一方面，图7.22a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，所有信噪比都是两位数的正值，唯一较差的信噪比是UE 17的$-13.31$ dB。我们可以在图7.22b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话表示分配给UE 1、4、7、...的速率小于分配给UE 2、5、8、...的速率，并且与分配给UE 3、6、9、...的速率逐一比较（即对应索引相互比较）时也更小。此外，我们看到对于相同的比特率要求，信噪比较高的UE被分配的资源较少。特别地，UE 17的尖峰很有趣，这是由于其信噪比较低，为$-13.32$ dB，因此算法必须为该UE分配更多的资源单元以满足其比特率要求。

此外，从图7.23中我们可以看到，UE $3 + 3K$的竞价高于UE $2 + 3K$，而后者又高于UE $1 + 3K$，这是由于考虑到它们的应用（5 Mbps vs. 1 Mbps vs 0.25 Mbps），它们需要更多的资源。此图显示了算法最后一次迭代的结果，此时影子价格已经收敛。有趣的是，在良好信道条件下需要高资源的UE 15的竞价低于其对应项。

## 7.2 大规模网络仿真

与同类基站相比，其性能更优。此外，我们可以观察图7.24a中eNB 4的覆盖区域，如图所示，覆盖并非圆形，这是由于无线电环境地图以及不同方向的海拔差异导致信噪比不同所致。黄色覆盖区域中央的黑色加号符号，代表eNB 7在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖区域和已覆盖区域。区域内的绿色点是散布在整个区域的用户设备。如图所示，用户设备位于基站的覆盖范围内，并具有良好的信道条件。它们选择eNB 7仅仅是因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，其中基站位置的蓝色点代表eNB 7，侧边栏的蓝色表示0 dB的损耗，这在基站位置是预期的。然而，随着我们远离基站，路径损耗增加，这由颜色光谱从浅蓝色、绿色到黄色依次递增来表示。该区域的最大路径损耗约为214 dB。

对于eNB 8，图7.25a和7.25b分别给出了分配给用户设备的资源元素图以及以Mbps为单位的吞吐量图。从图中我们可以观察到，横轴是用户设备索引，表明eNB 8正在服务27个用户设备。纵轴是通过算法12和13优化分配的资源元素数量。每个用户设备仅运行一个应用程序。此假设简化了仿真，因为本章的目标是观察信道的影响，为此进行了信道感知的EUR。此外，图例显示了用户设备的信噪比（以dB为单位）。应用程序的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, . . .} Mbps设定。

从图7.25b中我们可以观察到，信噪比较低的用户设备接收更多的资源元素以满足其比特率要求。另一方面，信噪比较高的用户设备接收较少的资源。另一方面，图7.25a显示用户设备的吞吐量得到了满足。这是因为所有用户设备都处于良好的信道条件下，最低信噪比为−15.4759 dB。我们可以在图7.25b中看到，比特率需求较高的用户设备被分配了更多的资源，即对于用户设备k，R_{1+3K} < R_{2+3K} < R_{3+3K}。这句话的意思是，分配给用户设备1、4、7、...的速率小于分配给用户设备2、5、8、...的速率，并且小于分配给用户设备3、6、9、...的速率（即对应索引相互比较）。同时，我们看到对于相同的比特率要求，信噪比较高的用户设备被分配的资源较少。例如，用户设备10和26被分配了更多的资源元素，因为它们的信噪比较低，分别为−14.80和−15.48 dB。

此外，从图7.26中我们可以看到，用户设备3+3K的出价高于用户设备2+3K，而用户设备2+3K的出价又高于用户设备1+3K，这是由于它们的应用程序需要更多资源（5 Mbps vs. 1 Mbps vs. 0.25 Mbps）。此图显示了算法最后一次迭代的结果，此时影子价格已经收敛。有趣的是，在良好信道条件下需要高资源的用户设备15，其出价低于同类设备。此外，我们可以在图7.27a中观察到eNodeB 8的覆盖区域，如图所示，覆盖并非圆形，这是由于无线电环境地图以及不同方向的海拔差异导致信噪比不同所致。黄色覆盖区域中央的黑色加号符号，代表eNB 8在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖区域和已覆盖区域。区域内的绿色点是散布在整个区域的用户设备。如图所示，用户设备位于基站的覆盖范围内，并具有良好的信道条件。它们选择eNB 8仅仅是因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，其中基站位置的蓝色点代表eNB 8，侧边栏的蓝色表示0 dB的损耗，这在基站位置是预期的。然而，随着我们远离基站，路径损耗增加，这由颜色光谱从浅蓝色、绿色到黄色依次递增来表示。该区域的最大路径损耗约为221 dB。

对于eNB 9，图7.28a和7.28b分别给出了分配给用户设备的资源元素图以及以Mbps为单位的吞吐量图。从图中我们可以观察到，横轴是用户设备索引，表明eNB 9正在服务28个用户设备。纵轴是通过算法12和13优化分配的资源元素数量。每个用户设备仅运行一个应用程序。此假设简化了仿真，因为本章的目标是观察信道的影响，为此进行了信道感知的EUR。此外，图例显示了用户设备的信噪比（以dB为单位）。应用程序的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, . . . } Mbps设定。

从图7.28b中我们可以观察到，信噪比较低的用户设备接收更多的资源元素以满足其比特率要求。另一方面，信噪比较高的用户设备接收较少的资源。另一方面，图7.28a显示用户设备的吞吐量得到了满足。这是因为所有用户设备都处于良好的信道条件下，最低信噪比为−0.6 dB。我们可以在图7.28b中看到，比特率需求较高的用户设备被分配了更多的资源，即对于用户设备k，R1+3K < R2+3K < R3+3K。这句话的意思是，分配给用户设备1、4、7、...的速率小于分配给用户设备2、5、8、...的速率，并且小于分配给用户设备3、6、9、...的速率（即对应索引相互比较）。同时，我们看到对于相同的比特率要求，信噪比较高的用户设备被分配的资源较少。例如，与用户设备6、9、12、18和21相比，用户设备3和15被分配了较少的资源元素，因为它们的信噪比较低。特别是，用户设备20由于其低信噪比（−0.6 dB）而出现峰值。

此外，从图7.29中我们可以看到，用户设备3 + 3K的出价高于用户设备2 + 3K，而用户设备2 + 3K的出价又高于用户设备1 + 3K，这是由于它们的应用程序需要更多资源（5 Mbps vs. 1 Mbps vs 0.25 Mbps）。此图显示了算法最后一次迭代的结果，此时影子价格已经收敛。有趣的是，在恶劣信道条件下需要高资源的用户设备15，其出价高于同类设备。此外，我们可以在图7.30a中观察到eNB 9的覆盖区域，

## 7 信道感知资源分配大规模仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_195_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_195_1.png)

(b)

**图 7.30** 系统包含26个用户设备，每个设备同时运行一个实时应用。(a) eNB 9 覆盖范围。(b) eNB 9 参考信号接收功率

如我们所见，覆盖范围并非圆形，这是由于参考信号接收功率以及不同方向的海拔差异导致了不同的信噪比。覆盖范围（以黄色显示）中央的黑色加号是eNB 9在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖区域和已覆盖区域。该区域内的绿色点是散布在整个区域的用户设备。我们可以看到，用户设备位于基站的覆盖范围内，并且信道条件良好。它们选择eNB 9仅仅是因为这是它们能接收到的最强信号。此外，用户设备15位于基站覆盖范围之外，这反映在其-0.6 dB的低信噪比上。进一步地，我们可以看到参考信号接收功率图，其中基站位置处的蓝色点代表eNB 9，侧边栏的蓝色代表0 dB的损耗，这在基站位置是预期的。然而，随着我们远离基站，路径损耗增加，这由颜色谱从浅蓝色、绿色到黄色依次表示。该区域内的最高路径损耗约为208 dB。

对于eNB 10，分配给用户设备的资源单元图以及以Mbps为单位的吞吐量图分别在图7.31a和7.31b中给出。从图中我们可以观察到，横轴是用户设备索引，表明有14个用户设备由eNB 10服务。纵轴是通过算法12和13中的优化分配的资源单元数量。每个用户设备只运行一个应用。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此执行了信道感知的EUR算法。此外，图例显示了用户设备的信噪比（以dB为单位）。应用的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.31b中我们可以观察到，信噪比较低的用户设备接收更多的资源单元以满足其比特率要求。另一方面，信噪比较高的用户设备接收较少的资源。另一方面，图7.31a显示用户设备的吞吐量得到了满足。这是因为所有用户设备都处于良好的信道条件下，最低信噪比为5.62 dB。我们可以在图7.31b中看到，比特率需求更高的用户设备被分配了更多的资源，即对于用户设备 $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话的意思是，分配给用户设备1、4、7、...的速率小于分配给用户设备2、5、8、...的速率，并且小于分配给用户设备3、6、9、...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比较高的用户设备被分配的资源较少。例如，用户设备3和12比用户设备6和9被分配了更多的资源单元，因为它们的信噪比较低。特别地，用户设备14的尖峰与其他用户设备速率 $R_{2+3K}$ 相比很有趣。这个尖峰是因为该用户设备处于系统中最低的信噪比情况，为5.62 dB。

此外，从图7.32中我们可以看到，用户设备 $3 + 3K$ 高于用户设备 $2 + 3K$，后者又高于用户设备 $1 + 3K$，这是由于考虑到它们的应用（5 Mbps vs. 1 Mbps vs 0.25 Mbps），它们需要更多的资源。该图显示了算法的最后一次迭代，其中影子价格已经收敛。有趣的是，在良好信道条件下需要高资源的用户设备14，其出价低于其对应设备。此外，我们可以在图7.33a中观察到eNB 10的覆盖区域，如我们所见，覆盖范围并非圆形，这是由于参考信号接收功率以及不同方向的海拔差异导致了不同的信噪比。覆盖范围（以黄色显示）中央的黑色加号是eNB 10在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖区域和已覆盖区域。该区域内的绿色点是散布在整个区域的用户设备。我们可以看到，用户设备位于基站的覆盖范围内，并且信道条件良好。它们选择eNB 10仅仅是因为这是它们能接收到的最强信号。此外，我们可以看到参考信号接收功率图，其中基站位置处的蓝色点代表eNB 10，侧边栏的蓝色代表0 dB的损耗，这在基站位置是预期的。我们看到信噪比最低的用户设备14位于基站覆盖范围之外。然而，随着我们远离基站，路径损耗增加，这由颜色谱从浅蓝色、绿色到黄色依次表示。该区域内的最高路径损耗约为210 dB。

对于eNB 11，分配给用户设备的资源单元图以及以Mbps为单位的吞吐量图分别在图7.34a和7.34b中给出。从图中我们可以观察到，横轴是用户设备索引，表明有24个用户设备由eNB 11服务。纵轴是通过算法12和13中的优化分配的资源单元数量。每个用户设备只运行一个应用。这个假设简化了仿真，因为本章的目标是观察信道的影响，为此执行了信道感知的EUR算法。此外，图例显示了用户设备的信噪比（以dB为单位）。应用的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.34b中我们可以观察到，信噪比较低的用户设备接收更多的资源单元以满足其比特率要求。另一方面，信噪比较高的用户设备接收较少的资源。另一方面，图7.34a显示用户设备的吞吐量得到了满足。这是因为所有用户设备都处于良好的信道条件下，最低信噪比为10.7 dB。我们可以在图7.34b中看到，比特率需求更高的用户设备被分配了更多的资源，即对于用户设备 $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话的意思是，分配给用户设备1、4、7、...的速率小于分配给用户设备2、5、8、...的速率，并且小于分配给用户设备3、6、9、...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比较高的用户设备被分配的资源较少。例如，用户设备15被分配了更多的资源单元，因为它处于系统中最低的信噪比，为10.7 dB。

此外，从图7.35中我们可以看到，用户设备 $3 + 3K$ 高于用户设备 $2 + 3K$，后者又高于用户设备 $1 + 3K$，这是由于考虑到它们的应用（5 Mbps vs. 1 Mbps vs 0.25 Mbps），它们需要更多的资源。该图显示了算法的最后一次迭代，其中影子价格已经收敛。

## 7.2 大规模网络模拟

有趣的是，在良好信道条件下需要高资源的UE 15，其出价却低于同类UE。此外，我们可以从图7.36a中观察eNB 11的覆盖区域，如图所示，覆盖并非圆形，这是由于无线电环境地图以及不同方向的海拔差异导致信噪比不同所致。覆盖区域（显示为黄色）中央的黑色加号符号是eNB 11在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖区域和已覆盖区域。该区域内的绿色点是散布在整个区域的UE。如图所示，UE位于eNB的覆盖范围内，且信道条件良好。这些UE简单地选择了eNB 11，因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，其中eNB位置处的蓝色点代表eNB 11，侧边栏的蓝色表示0 dB的损耗，这在eNB位置是预期的。然而，随着我们远离eNB，路径损耗增加，这由颜色光谱从浅蓝色、绿色到黄色依次递增来表示。该区域内的最高路径损耗约为206 dB。

对于eNB 12，分配给UE的资源单元图以及以Mbps为单位的吞吐量图分别在图7.37a和7.37b中给出。从图中我们可以观察到，横轴是UE索引，表明有25个UE由eNB 12服务。纵轴是通过算法12和13的优化分配的资源单元数量。每个UE仅运行1个应用程序。此假设简化了模拟，因为本章的目标是观察信道的影响，为此进行了信道感知的EURA。此外，图例显示了UE的信噪比（以dB为单位）。应用程序的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.37b中我们可以观察到，信噪比低的UE接收更多的资源单元以满足其比特率要求。另一方面，信噪比高的UE接收较少的资源。另一方面，图7.37a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为-8.67 dB。我们可以在图7.37b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE k，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。该陈述表明，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比更高的UE被分配了较少的资源。例如，UE 11、12和18由于信噪比较低而被分配了更多的资源单元。特别地，UE 8的尖峰很有趣，因为它处于系统中最低的信噪比情况-8.67 dB。

此外，从图7.38中我们可以看到，UE $3 + 3K$高于UE $2 + 3K$，而UE $2 + 3K$又高于UE $1 + 3K$，这是由于它们的应用程序需要更多资源（5 Mbps vs. 1 Mbps vs 0.25 Mbps）。此图显示了算法的最后一次迭代，其中影子价格已经收敛。有趣的是，在恶劣信道条件下需要高资源的UE 8，其出价却高于同类UE。此外，我们可以从图7.39a中观察eNB 12的覆盖区域，如图所示，覆盖并非圆形，这是由于无线电环境地图以及不同方向的海拔差异导致信噪比不同所致。覆盖区域（显示为黄色）中央的黑色加号符号是eNB 12在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖区域和已覆盖区域。该区域内的绿色点是散布在整个区域的UE。如图所示，UE位于eNB的覆盖范围内，且信道条件良好。这些UE简单地选择了eNB 12，因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，其中eNB位置处的蓝色点代表eNB 12，侧边栏的蓝色表示0 dB的损耗，这在eNB位置是预期的。此外，我们看到一些UE位于eNB的覆盖范围之外，这反映在系统中较低的信噪比上。然而，随着我们远离eNB，路径损耗增加，这由颜色光谱从浅蓝色、绿色到黄色依次递增来表示。该区域内的最高路径损耗约为205 dB。

对于eNB 13，分配给UE的资源单元图以及以Mbps为单位的吞吐量图分别在图7.40a和7.40b中给出。从图中我们可以观察到，横轴是UE索引，表明有21个UE由eNB 13服务。纵轴是通过算法12和13的优化分配的资源单元数量。每个UE仅运行1个应用程序。此假设简化了模拟，因为本章的目标是观察信道的影响，为此进行了信道感知的EURA。此外，图例显示了UE的信噪比（以dB为单位）。应用程序的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.40b中我们可以观察到，信噪比低的UE接收更多的资源单元以满足其比特率要求。另一方面，信噪比高的UE接收较少的资源。另一方面，图7.40a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为13.18 dB。我们可以在图7.40b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE k，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。该陈述表明，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比更高的UE被分配了较少的资源。例如，UE 9由于信噪比较低而被分配了更多的资源单元。特别地，UE 9的尖峰很有趣，因为该UE处于系统中最低的信噪比情况13.18 dB。

此外，从图7.41中我们可以看到，UE $3 + 3K$高于UE $2 + 3K$，而UE $2 + 3K$又高于UE $1 + 3K$，这是由于它们的应用程序需要更多资源（5 Mbps vs. 1 Mbps vs 0.25 Mbps）。

## 7.2 大规模网络仿真

考虑到其应用，资源分配为5 Mbps、1 Mbps和0.25 Mbps。该图显示了算法最后一次迭代的结果，此时影子价格已收敛。有趣的是，需要在良好信道条件下获取高资源的UE 9，其出价低于其同类设备。此外，我们可以在图7.15a中观察eNB 13的覆盖区域，如我们所见，覆盖并非圆形，这是由于无线电环境地图以及不同方向的海拔差异导致了不同的信噪比。覆盖区域（显示为黄色）中间的黑色加号符号是eNB 4在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖和已覆盖的区域。该区域中的绿色点是散布在整个区域的UE。如我们所见，UE位于eNB的覆盖范围内，并且信道条件良好。它们简单地选择了eNB 13，因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，它显示了eNB位置处的一个蓝点，对应于eNB 13，侧边栏的蓝色代表0 dB的损耗，这在eNB位置是预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为218 dB（图7.42）。

对于eNB 14，分配给UE的资源单元以及以Mbps为单位的吞吐量分别在图7.43a和7.43b中给出。如我们从图中观察到的，水平轴是UE索引，表明有25个UE由eNB 14服务。垂直轴是通过算法12和13中的优化分配的资源单元数量。每个UE只有一个应用程序在运行。此假设简化了仿真，因为本章的目标是观察信道的影响，为此进行了信道感知的EUR。此外，图例显示了UE的信噪比（以dB为单位）。应用程序的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

如我们从图7.43b观察到的，信噪比低的UE接收更多的资源单元以满足其比特率要求。另一方面，信噪比高的UE接收较少的资源。另一方面，图7.43a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为11.25 dB。我们可以在图7.43b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE k，R_{1+3K} < R_{2+3K} < R_{3+3K}。这句话表示，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比更高的UE被分配了较少的资源。例如，具有高比特率要求（5 Mbps）的UE 18由于处于较差的信道条件（11.25 dB），获得了比其同类设备更多的资源单元。

此外，如我们从图7.44所见，UE 3 + 3K高于UE 2 + 3K，后者又高于UE 1 + 3K，这是由于它们根据其应用需要更多资源（5 Mbps vs. 1 Mbps vs. 0.25 Mbps）。该图显示了算法最后一次迭代的结果，此时影子价格已收敛。有趣的是，需要在良好信道条件下获取高资源的UE 18，由于其处于较差的信道条件，其出价高于其同类设备。此外，我们可以在图7.45a中观察eNB 14的覆盖区域，如我们所见，覆盖并非圆形，这是由于无线电环境地图以及不同方向的海拔差异导致了不同的信噪比。覆盖区域（显示为黄色）中间的黑色加号符号是eNB 14在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖和已覆盖的区域。该区域中的绿色点是散布在整个区域的UE。如我们所见，UE位于eNB的覆盖范围内，并且信道条件良好。它们简单地选择了eNB 14，因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，它显示了eNB位置处的一个蓝点，对应于eNB 14，侧边栏的蓝色代表0 dB的损耗，这在eNB位置是预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为209 dB。

对于eNB 15，分配给UE的资源单元以及以Mbps为单位的吞吐量分别在图7.46a和7.46b中给出。如我们从图中观察到的，水平轴是UE索引，表明有31个UE由eNB 15服务。垂直轴是通过算法12和13中的优化分配的资源单元数量。每个UE只有一个应用程序在运行。此假设简化了仿真，因为本章的目标是观察信道的影响，为此进行了信道感知的EUR。此外，图例显示了UE的信噪比（以dB为单位）。应用程序的比特率要求根据{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

如我们从图7.46b观察到的，信噪比低的UE接收更多的资源单元以满足其比特率要求。另一方面，信噪比高的UE接收较少的资源。另一方面，图7.46a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为−2.14 dB。我们可以在图7.46b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE k，R1+3K < R2+3K < R3+3K。这句话表示，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比更高的UE被分配了较少的资源。例如，UE 12和24由于信噪比较低而被分配了更多的资源单元。特别地，UE 10的尖峰很有趣，尽管它的比特率需求较低（0.25 Mbps）。这个尖峰是因为该UE处于系统中最低的信噪比情况（−2.14 dB）。

此外，如我们从图7.47所见，UE 3 + 3K高于UE 2 + 3K，后者又高于UE 1 + 3K，这是由于它们根据其应用需要更多资源（5 Mbps vs. 1 Mbps vs 0.25 Mbps）。该图显示了算法最后一次迭代的结果，此时影子价格已收敛。有趣的是，需要在良好信道条件下获取高资源的UE 15，其出价低于其同类设备。此外，我们可以在图7.48a中观察eNB 15的覆盖区域，如我们所见，覆盖并非圆形，这是由于无线电环境地图以及不同方向的海拔差异导致了不同的信噪比。覆盖区域（显示为黄色）中间的黑色加号符号是eNB 15在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖和已覆盖的区域。该区域中的绿色点是散布在整个区域的UE。如我们所见，UE不仅位于eNB的覆盖范围内，而且这些UE代表了系统中最低的信噪比。它们简单地选择了eNB 15，因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，它显示了eNB位置处的一个蓝点，对应于eNB 15，侧边栏的蓝色代表0 dB的损耗，这在eNB位置是预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为209 dB。

对于eNB 16，分配给UE的资源单元以及以Mbps为单位的吞吐量分别在图7.49a和7.49b中给出。如我们从图中观察到的

## 7 信道感知资源分配大规模仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_215_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_215_1.png)

图 7.46 系统包含31个UE，每个UE同时运行一个实时应用。(a) eNB 15服务的UE吞吐量。(b) eNB 15分配给UE的资源

## 7.2 大规模网络仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_216_0.png)

图 7.47 UE向eNB 15提交的竞价

从图中可以看出，横轴是UE索引，表明eNB 16正在服务14个UE。纵轴是通过算法12和13优化分配的资源单元数量。每个UE只运行1个应用。这一假设简化了仿真，因为本章的目标是观察执行信道感知EURA时信道的影响。此外，图例显示了UE的信噪比（单位为dB）。应用的比特率要求为{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.49b中我们可以观察到，信噪比较低的UE接收了更多的资源单元，以满足其比特率要求。另一方面，信噪比较高的UE接收的资源较少。另一方面，图7.49a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为-12.30 dB。我们可以在图7.19b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE k，R_{1+3K} < R_{2+3K} < R_{3+3K}。这句话的意思是，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引逐一比较）。同时，我们看到对于相同的比特率要求，信噪比较高的UE被分配的资源较少。例如，UE 4被分配了更多的RE，因为它处于最低的信噪比-12.30 dB。

![](img/94d10ea29e7a82d75694488c1acb2caa_217_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_217_1.png)

(b)

图 7.48 系统包含31个UE，每个UE同时运行一个实时应用。(a) eNB 15覆盖范围。(b) eNB 15 REM

![](img/94d10ea29e7a82d75694488c1acb2caa_218_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_218_1.png)

(b)

**图 7.49** 系统包含14个UE，每个UE同时运行一个实时应用。(a) eNB 16服务的UE吞吐量。(b) eNB 16分配给UE的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_219_0.png)

图 7.50 UE向eNB 16提交的竞价

此外，从图7.50中我们可以看到，UE 3 + 3K的竞价高于UE 2 + 3K，而UE 2 + 3K的竞价又高于UE 1 + 3K，这是由于它们的应用需要更多资源（5 Mbps vs. 1 Mbps vs 0.25 Mbps）。此图显示了算法最后一次迭代的结果，此时影子价格已经收敛。此外，我们可以在图7.51a中观察到eNB 16的覆盖区域，如我们所见，覆盖范围不是圆形的，这是由于REM和不同方向的海拔高度导致不同信噪比的结果。覆盖区域（显示为黄色）中间的黑色加号是eNB 16在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖和已覆盖的区域。区域中的绿点是散布在整个区域的UE。我们可以看到，UE位于eNB的覆盖范围内，并且具有良好的信道条件。它们选择eNB 16仅仅是因为这是它们能接收到的最强信号。在eNB覆盖范围之外存在信噪比，这反映在较低的信噪比上。此外，我们可以看到REM，它显示在eNB位置有一个蓝点，对应eNB 16，侧边栏的蓝色代表0 dB的损耗，这在eNB位置是预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为205 dB。

![](img/94d10ea29e7a82d75694488c1acb2caa_220_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_220_1.png)

(b)

**图 7.51** 系统包含14个UE，每个UE同时运行一个实时应用。(a) eNB 16覆盖范围。(b) eNB 16 REM

对于eNB 17，分配给UE的资源单元以及以Mbps为单位的吞吐量分别在图7.52a,b中给出。从图中我们可以观察到，横轴是UE索引，表明eNB 18正在服务18个UE。纵轴是通过算法12和13优化分配的资源单元数量。每个UE只运行1个应用。这一假设简化了仿真，因为本章的目标是观察执行信道感知EURA时信道的影响。此外，图例显示了UE的信噪比（单位为dB）。应用的比特率要求为{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.52b中我们可以观察到，信噪比较低的UE接收了更多的资源单元，以满足其比特率要求。另一方面，信噪比较高的UE接收的资源较少。另一方面，图7.52a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为8.68 dB。我们可以在图7.52b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话的意思是，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引逐一比较）。同时，我们看到对于相同的比特率要求，信噪比较高的UE被分配的资源较少。例如，UE 9被分配了比UE 3, 12, 15和18更多的RE，因为它处于较低的信噪比。

此外，从图7.53中我们可以看到，UE $3 + 3K$的竞价高于UE $2 + 3K$，而UE $2 + 3K$的竞价又高于UE $1 + 3K$，这是由于它们的应用需要更多资源（5 Mbps vs. 1 Mbps vs 0.25 Mbps）。此图显示了算法最后一次迭代的结果，此时影子价格已经收敛。有趣的是，在信道条件差的情况下需要大量资源的UE 9，其竞价高于其对应组。此外，我们可以在图7.54a中观察到eNB 17的覆盖区域，如我们所见，覆盖范围不是圆形的，这是由于REM和不同方向的海拔高度导致不同信噪比的结果。覆盖区域（显示为黄色）中间的黑色加号是eNB 17在$101 \times 101$网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖和已覆盖的区域。区域中的绿点是散布在整个区域的UE。我们可以看到，UE位于eNB的覆盖范围内，并且具有良好的信道条件。它们选择eNB 17仅仅是因为这是它们能接收到的最强信号。此外，我们可以看到REM，它显示在eNB位置有一个蓝点，对应eNB 17，侧边栏的蓝色代表0 dB的损耗，这在eNB位置是预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为210 dB。

对于eNB 18，分配给UE的资源单元以及以Mbps为单位的吞吐量分别在图7.55a,b中给出。从图中我们可以观察到，横轴是UE索引，表明

## 7.2 大规模网络仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_222_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_222_1.png)

图 7.52 系统包含18个UE，每个UE同时运行一个实时应用。(a) eNB 17服务的UE吞吐量。(b) eNB 17分配给UE的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_223_0.png)

图 7.53 UE向eNB 17提交的投标

eNB 4服务的30个UE。纵轴是算法12和13优化分配的资源单元数量。每个UE只运行1个应用。此假设简化了仿真，因为本章的目标是观察执行信道感知EURA的信道的影响。此外，图例显示了UE的信噪比（单位：dB）。应用的比特率要求为{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.55b中我们可以观察到，信噪比较低的UE接收了更多的资源单元以满足其比特率要求。另一方面，信噪比较高的UE接收的资源较少。另一方面，图7.55a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为5.64 dB。我们可以在图7.55b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE k，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。该陈述表明，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比较高的UE被分配的资源较少。例如，UE 12、21、24和18由于相对于其对应UE具有较低的信噪比，因此被分配了更多的资源单元。

## 7.2 大规模网络仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_224_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_224_1.png)

(b)

图 7.54 系统包含18个UE，每个UE同时运行一个实时应用。(a) eNB 17覆盖范围。(b) eNB 17无线环境地图

## 7 信道感知资源分配大规模仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_225_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_225_1.png)

图 7.55 系统包含30个UE，每个UE同时运行一个实时应用。(a) eNB 18服务的UE吞吐量。(b) eNB 18分配给UE的资源

## 7.2 大规模网络仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_226_0.png)

图 7.56 UE向eNB 18提交的投标

此外，从图7.56中我们可以看到，UE 3 + 3K的投标高于UE 2 + 3K，而UE 2 + 3K的投标又高于UE 1 + 3K，这是由于考虑到它们的应用，它们需要更多的资源（5 Mbps vs. 1 Mbps vs. 0.25 Mbps）。该图显示了算法最后一次迭代的结果，此时影子价格已经收敛。有趣的是，需要在恶劣信道条件下获取高资源的UE 24，其投标高于其对应UE。此外，我们可以在图7.57a中观察到eNB 18的覆盖范围，正如我们所见，覆盖范围不是圆形的，这是无线环境地图和不同方向的海拔导致不同信噪比的结果。覆盖范围（显示为黄色）中间的黑色加号是eNB 18在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖和已覆盖的区域。该区域中的绿点是散布在整个区域的UE。正如我们所见，UE位于eNB的覆盖范围内，并且具有良好的信道条件。它们简单地选择了eNB 18，因为这是它们能接收到的最强信号。此外，我们可以看到无线环境地图，它显示eNB位置（eNB 3）有一个蓝点，侧边栏中的蓝色代表0 dB的损耗，这是在eNB位置预期的。然而，随着我们离eNB越来越远，路径损耗增加，这由颜色光谱浅蓝色、绿色和黄色按递增顺序表示。该区域内的最高路径损耗约为217 dB。

## 7 信道感知资源分配大规模仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_227_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_227_1.png)

(b)

图 7.57 系统包含30个UE，每个UE同时运行一个实时应用。(a) eNB 18覆盖范围。(b) eNB 18无线环境地图

对于eNB 19，分配给UE的资源单元以及以Mbps为单位的吞吐量分别在图7.58a,b中给出。从图中我们可以观察到，横轴是UE索引，表明有23个UE由eNB 19服务。纵轴是算法12和13优化分配的资源单元数量。每个UE只运行1个应用。此假设简化了仿真，因为本章的目标是观察执行信道感知EURA的信道的影响。此外，图例显示了UE的信噪比（单位：dB）。应用的比特率要求为{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.58b中我们可以观察到，信噪比较低的UE接收了更多的资源单元以满足其比特率要求。另一方面，信噪比较高的UE接收的资源较少。另一方面，图7.58a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下，最低信噪比为−18.95 dB。我们可以在图7.58b中看到，比特率需求更高的UE被分配了更多的资源，即对于UE k，R1+3K < R2+3K < R3+3K。该陈述表明，分配给UE 1, 4, 7, ...的速率小于分配给UE 2, 5, 8, ...的速率，并且小于分配给UE 3, 6, 9, ...的速率（即对应索引相互比较）。此外，我们看到对于相同的比特率要求，信噪比较高的UE被分配的资源较少。

此外，从图7.59中我们可以看到，UE 3 + 3K的投标高于UE 2 + 3K，而UE 2 + 3K的投标又高于UE 1 + 3K，这是由于考虑到它们的应用，它们需要更多的资源（5 Mbps vs. 1 Mbps vs 0.25 Mbps）。该图显示了算法最后一次迭代的结果，此时影子价格已经收敛。有趣的是，需要在良好信道条件下获取高资源的UE 15，其投标低于其对应UE。此外，我们可以在图7.60a中观察到eNB 19的覆盖范围，正如我们所见，覆盖范围不是圆形的，这是无线环境地图和不同方向的海拔导致不同信噪比的结果。覆盖范围（显示为黄色）中间的黑色加号是eNB 19在101 × 101网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖和已覆盖的区域。该区域中的绿点是散布在整个区域的UE。

对于eNB 20，分配给UE的资源单元以及以Mbps为单位的吞吐量分别在图7.61a,b中给出。从图中我们可以观察到，横轴是UE索引，表明有32个UE由eNB 4服务。纵轴是算法12和13优化分配的资源单元数量。每个UE只运行1个应用。此假设简化了仿真，因为本章的目标是观察执行信道感知EURA的信道的影响。此外，图例显示了UE的信噪比（单位：dB）。应用的比特率要求为{0.25, 1, 5, 0.25, 1, 5, ...} Mbps。

从图7.61b中我们可以观察到，信噪比较低的UE接收了更多的资源单元以满足其比特率要求。另一方面，信噪比较高的UE接收的资源较少。另一方面，图7.61a显示UE的吞吐量得到了满足。这是因为所有UE都处于良好的信道条件下

## 7 信道感知资源分配大规模仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_229_0.png)

![](img/94d10ea29e7a82d75694488c1acb2caa_229_1.png)

图 7.58 系统包含23个用户设备，每个设备同时运行一个实时应用。(a) 用户设备在eNB 19下的吞吐量。(b) eNB 19分配给用户设备的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_230_0.png)

图 7.59 用户设备向eNB 19提交的出价

使得最小信噪比为12.5 dB。我们可以从图7.13b中看到，比特率需求更高的用户设备被分配了更多资源，即对于用户设备 $k$，$R_{1+3K} < R_{2+3K} < R_{3+3K}$。这句话的意思是，分配给用户设备1、4、7、...的速率小于分配给用户设备2、5、8、...的速率，并且小于分配给用户设备3、6、9、...的速率（即逐一比较对应索引）。此外，我们看到对于相同的比特率要求，信噪比更高的用户设备被分配的资源更少。

此外，从图7.62中我们可以看到，用户设备 $3 + 3K$ 的出价高于用户设备 $2 + 3K$，后者又高于用户设备 $1 + 3K$，这是由于考虑到它们的应用需求（5 Mbps 对比 1 Mbps 对比 0.25 Mbps），它们需要更多资源。该图显示了算法最后一次迭代的结果，此时影子价格已经收敛。此外，我们可以在图7.63a中观察到eNB 20的覆盖区域，如我们所见，覆盖区域并非圆形，这是由于无线电环境地图和不同方向的海拔高度导致不同信噪比的结果。覆盖区域（显示为黄色）中间的黑色加号符号是eNB 20在 $101 \times 101$ 网格中的坐标。侧边栏显示0（深蓝色）和1（黄色），分别代表未覆盖区域和覆盖区域。该区域中的绿色点是散布在整个区域的用户设备。如我们所见，用户设备位于eNB的覆盖范围内，并且具有良好的

![](img/94d10ea29e7a82d75694488c1acb2caa_231_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_231_1.png)

(b)

图 7.60 系统包含23个用户设备，每个设备同时运行一个实时应用。(a) eNB 20覆盖范围。(b) eNB 20无线电环境地图

## 7.2 大规模网络仿真

![](img/94d10ea29e7a82d75694488c1acb2caa_232_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_232_1.png)

(b)

图 7.61 系统包含32个用户设备，每个设备同时运行一个实时应用。(a) 用户设备在eNB 20下的吞吐量。(b) eNB 20分配给用户设备的资源

![](img/94d10ea29e7a82d75694488c1acb2caa_233_0.png)

图 7.62 用户设备向eNB 20提交的出价

信道条件。它们只是选择了eNB 20，因为这是它们能接收到的最强信号。此外，我们可以看到无线电环境地图，它显示在eNB位置有一个蓝点，对应eNB 20，侧边栏的蓝色代表0 dB的损耗，这是预期的，因为我们处于eNB的位置。

## 7.3 本章总结

在本章中，我们为第3章引入的蜂窝通信系统小区资源分配的、面向服务质量的效用比例公平框架，开发了信道感知的分布式架构。该分布式架构由eNB执行的用户设备速率优化分配和用户设备执行的应用速率优化分配组成。我们不仅证明了所提出的分布式资源分配架构的用户设备速率优化分配和应用速率优化分配问题是凸问题，并通过其对偶问题的拉格朗日方法求解，还证明了速率分配的最优性。我们表明，在资源充足的情况下，资源分配会向信道条件较差的用户设备分配更多资源，以

![](img/94d10ea29e7a82d75694488c1acb2caa_234_0.png)

(a)

![](img/94d10ea29e7a82d75694488c1acb2caa_234_1.png)

(b)

**图 7.63** 系统包含32个用户设备，每个设备同时运行一个实时应用。(a) eNB 20覆盖范围。(b) eNB 20无线电环境地图

满足其应用的服务质量要求。这是基于这样一个事实：在信道条件差的情况下，可以使用较低的调制阶数和编码方案，这会降低频谱效率。另一方面，当资源受限时，会向信道条件好的用户设备分配更多资源，以满足其比特率要求。最终，我们在MATLAB中进行了仿真，以展示所提出的分布式资源分配架构在蜂窝通信系统中的应用。我们还通过网络规划进行了大规模仿真，其中信道条件基于无线电环境地图确定，并应用该算法根据信道条件分配资源。

### 参考文献

1. J. Reed, N. Tripathi, *蜂窝通信：全面实用指南* (Wiley-IEEE, 纽约, 2014)
2. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 3.5 GHz频段雷达带内和带外干扰对LTE宏基站和小基站上行链路的影响，见 *2015年IEEE无线通信与网络会议 (WCNC) 论文集* (2015)
3. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 美国3.5 GHz频段雷达带内干扰对宏蜂窝LTE上行链路部署的影响，见 *2015年计算、网络与通信国际会议 (ICNC) 论文集* (2015)
4. M. Ghorbanzadeh, E. Visotsky, P. Moorut, W. Yang, C. Clancy, 3.5 GHz频段雷达对LTE基站的干扰，见 *Elsevier, Physical Communication* (2016)
5. H. Shajaiah, M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 基于信道信息的蜂窝网络应用感知资源分配，见 *2019年IEEE无线通信与网络会议 (WCNC) 论文集* (2019), pp. 1–6
6. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 蜂窝网络中混合流量的应用感知资源分配。*IEEE Trans. Cogn. Commun. Netw.* 3(2), 226–241 (2017)
7. Y. Chen, M. Ghorbanzadeh, K. Ma, C. Clancy, R. McGwier, 运行时恶意安卓应用的隐马尔可夫模型检测，见 *2014年第23届无线与光通信会议 (WOCC) 论文集* (2014)
8. M. Richards, J. Scheer, W. Holm, *现代雷达原理* (SciTech Publishing, 纽约, 2010)
9. M. Ghorbanzadeh, 拥塞和对抗环境中蜂窝通信系统的资源分配与端到端服务质量，见 *博士论文, 弗吉尼亚理工大学* (2015)
10. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, *拥塞环境中的蜂窝通信系统资源分配与端到端服务质量解决方案及MATLAB实现* (Springer, 柏林, 2017)
11. M. Ghorbanzadeh, Y. Chen, K. Ma, C. Clancy, R. McGwier, 一种用于安卓应用类别验证的神经网络方法，见 *IEEE计算、网络与通信会议 (ICNC)* (2013)
12. M. Ghorbanzadeh, Y. Chen, C. Clancy, 通过向量量化和隐马尔可夫过程实现的细粒度端到端网络模型，见 *IEEE通信会议 (ICC)* (2013)
13. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 蜂窝网络中的效用比例公平无线资源块分配，见 *IEEE计算、网络与通信国际会议 (ICNC)* (2015)
14. M. Ghorbanzadeh, A. Abdelhadi, C. Clancy, 雷达共存蜂窝网络中的效用比例公平带宽分配，见 *军事通信会议 (MILCOM)* (2014)
15. G.T. V9.0.0, E-UTRA物理层方面的进一步演进，见 *异构无线与有线网络测量* (2012)
16. F. Sanders, J. Carrol, G. Sanders, R. Sole, *雷达干扰对LTE基站接收机性能的影响* (NTIA, 美国商务部, 纽约, 2013)
17. T.U.S.G. Survey, *国家土地覆盖数据集* (2005). [https://edcftp.cr.usgs.gov/pub/data/landcover/states](https://edcftp.cr.usgs.gov/pub/data/landcover/states)

# 第8章
书籍总结

在本章中，我们总结了本书所呈现的内容。

- 我们可以利用S型效用函数在比例公平资源分配框架下为实时应用建模服务质量（QoS）；并且我们证明了这些优化问题是凸的。
- 我们证明了，作为优化凸性的结果，分配的速率是最优的。
- 我们分别使用S型和对数效用函数为实时和延迟容忍应用建模QoS，并证明了源自S型和对数应用效用的混合流量优化问题是凸的，且解是最优的。
- 通过证明优化问题的凸性，我们证明了传统上通过将S型应用效用近似为最近的对数应用效用来解决的实时资源分配NP难问题，可以在多项式复杂度内解决。
- 我们将应用使用变化纳入资源分配公式，并证明了更高的应用使用率会导致根据用户当前关注点的动态资源分配，从而产生多样化的应用使用情况。
- 我们将用户设备（UE）优先级纳入资源分配公式，并证明了在权重分配中优先考虑更高的权重，以便权重更高的UE最初被分配更多资源。
- 我们开发了一个集中式公式，在单个阶段为应用分配速率。
- 我们证明了当流量是实时和延迟容忍流量的混合，且其QoS由S型和对数效用函数建模时，集中式公式是凸的。
- 我们获得了集中式资源分配方法的传输开销。
- 我们分析了集中式方法对系统中UE数量变化的敏感性，并说明了当UE在系统中UE数量变化时重新竞标资源，速率保持其最优性。
- 我们研究了集中式方法对系统中UE数量变化的敏感性，并证明了当UE在系统中UE数量动态变化时不重新竞标资源，速率不保持最优性。
- 我们研究了集中式资源分配方法对应用使用变化的敏感性，并证明了当UE重新竞标资源时，速率在面对应用使用变化时保持最优性。
- 我们研究了集中式资源分配对应用使用变化的敏感性，并证明了当UE不重新竞标资源时，速率在面对系统变化时不保持最优性。
- 我们开发了一种分布式资源分配方法，由基站（BS）为UE分配速率，并由UE为应用分配速率。
- 我们证明了分布式资源分配优化是凸的，并导致最优解。
- 我们研究了分布式方法对系统中UE数量变化的敏感性，并证明了当UE在面对UE数量变化时不重新竞标资源时，速率不保持最优性。
- 我们研究了分布式资源分配方法对UE数量变化的敏感性，并证明了当UE在面对UE数量变化时重新竞标资源，速率保持最优性。
- 我们研究了分布式资源分配方法对UE应用使用变化的敏感性，并证明了当UE在面对应用使用变化时不重新竞标资源时，速率不保持最优性。
- 我们研究了分布式资源分配方法对系统中UE应用使用变化的敏感性，并证明了当UE在面对应用使用变化时重新竞标资源，速率保持最优性。
- 我们研究了分布式资源分配方法对系统中UE应用使用变化的敏感性，并证明了当所有应用在面对应用使用变化时不重新竞标资源时，速率不保持最优性。
- 我们研究了分布式资源分配对系统中UE应用使用变化的敏感性，并证明了当应用在面对应用使用变化时重新竞标资源，速率保持最优性。
- 我们证明了集中式和分布式资源分配方法在数学上是等价的，因为每种方法提供的UE和应用速率等于另一种方法提供的速率。
- 我们研究了分布式资源分配的传输开销，并推导了传输开销的数学下界。
- 我们证明了使用集中式方法的影子价格总是收敛到最优值。
- 我们证明了使用分布式方法的影子价格收敛到最优值，当且仅当基站可用资源多于所有实时应用效用函数拐点之和。
- 我们表明，当基站资源不超过实时应用S型效用函数拐点之和时，分布式方法的影子价格围绕最优值波动。
- 我们提供了一种通过衰减函数概念来稳定所有基站可用资源的分布式资源分配方法的技术。
- 我们通过考虑LTE无线资源块结构使资源分配更加实用，并开发了一种改进的优化方法，将资源块分配给UE。
- 我们证明了混合流量下的资源块分配优化是凸的。
- 我们提供了一种使用拉格朗日松弛法解决资源块优化的方法，并创建了一种快速机制，将最优连续速率映射到最接近的最优离散速率。
- 我们证明了所提出的离散优化映射机制极大地降低了搜索空间的复杂性，并为资源块提供了一系列选择。
- 我们展示了将信道条件纳入资源分配建模方法的效果。
- 应用感知信道感知方法的实现在运行时可能非常繁琐。研究所提出方法的并行实现以加快速度，为该方法的实际部署铺平道路，将是一个很好的项目。
- 我们考虑了平坦衰落和慢衰落信道的信道效应。
- 我们通过定义资源分配所需的消息交换协议，将所提出的资源分配方法映射到LTE结构，并最终推动为该方法定义标准。
- 我们研究了在各种信道条件下资源分配的效果。

# 索引

A
地面以上高度（AGL），124，135
接入点（AP），44
自适应调制和编码（AMC），94
聚合效用函数，50
应用层QoS，7
应用效用函数，20
区域预测模式（APM），124
异步传输模式，7
自动重传请求（ARQ），94

B
误码率（BER），6

C
呼叫准入控制（CAC），7
笛卡尔积，77
集中式架构，37
集中式资源分配，63
信道质量指示（CQI），94
公民无线电宽带服务（CBRS），135
连续速率，74
凸，50，72
凸优化，38
跨层QoS，6

D
分贝（DB），135
深度包检测（DPI），4
延迟容忍应用，20
国防部（DOD），135
数字高程模型（DEM），130，146
数字信号处理（DSP），94
分布式架构，48
对偶问题，51，107

E
弹性流量，20
以太网，44
演进型Node-B（eNB），94，143
外部UE资源分配（EURA），49

F
联邦通信委员会（FCC），136
波动衰减函数，76
前向纠错（FEC），94
Frank Kelly算法，24

G
几何解释，52
全局最优解，49
大圆，124

H
超文本传输协议（HTTP），44

I
IBM，41
小区间干扰，82
内部UE速率分配（IURA），49

© 作者，根据Springer Nature Switzerland AG 2022的独家许可
M. Ghorbanzadeh, A. Abdelhadi, *实用信道感知资源分配*, https://doi.org/10.1007/978-3-030-73632-3

227

## L

- 拉格朗日乘子，18，52
- 拉格朗日量，63
- 土地利用土地覆盖（LCLU），148
- 链路层服务质量（QoS），4
- 对数中心化优化，63
- 对数效用，56
- 长期演进（LTE），94

## M

- 数学等价性，62
- 移动网络运营商（MNO），1
- 调制与编码方案（MCS），33，93，143
- 多系统运营商（MSO），1

## N

- 国家高程数据（NED），130
- 网络层服务质量（QoS），5
- 噪声系数（NF），94
- 非线性，72
- 非负性，21

## O

- 开放系统互连（OSI），6

## P

- 帕累托最优性，5
- 峰值平均功率比，4
- 物理上行控制信道（PUCCH），97
- 点对点（P2P），2
- 点对点模式（P2PM），124
- 比例公平性，24

## Q

- 服务质量（QoS）挑战，8
- 服务质量等级标识符（QCI），5
- 服务质量（QoS），2

## R

- 无线环境地图（REM），123，145
- 射频（RF），2
- 无线资源块（RRB），71
- 无线资源元素（RREs），74
- 速率匹配模块（RMM），94
- 实时应用，21
- 资源分配需求，33
- 资源块分配，72，77
- 资源元素，149，151，154，160，162，167，169，173，176，181，183，187，190，194，199，206，213
- 资源管理（RM），97
- 鲁棒算法，55
- 路由器，44

## S

- 服务器，41
- 影子价格，52，108
- S形效用，56
- 信噪比（SNR），123
- 单载波，71
- 探测参考信号（SRS），96
- 频谱接入系统（SAS），136
- 用户差异化，56

## T

- 流量整形，45
- 传输控制协议（TCP），6
- Turbo编码，94

## U

- 美国地质调查局（USGS），130，146
- 用户数据报协议（UDP），6
- 用户设备（UE），93，143

## V

- 虚拟路径标识符（VPI），7

## W

- 加权公平队列（WFQ），24
- 世界大地测量系统1984（WGS84），126