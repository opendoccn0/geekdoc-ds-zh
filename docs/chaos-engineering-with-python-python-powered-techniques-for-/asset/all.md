![](images/cover.jpg)

![Cover](images/cover.jpg)

First Edition 2025

Copyright © BPB Publications, India

ISBN: 978-93-65892-079

All Rights Reserved. No part of this publication may be reproduced, distributed or transmitted in any form or by any means or stored in a database or retrieval system, without the prior written permission of the publisher with the exception to the program listings which may be entered, stored and executed in a computer system, but they can not be reproduced by the means of publication, photocopy, recording, or by any electronic and mechanical means.

LIMITS OF LIABILITY AND DISCLAIMER OF WARRANTY

The information contained in this book is true to correct and the best of author’s and publisher’s knowledge. The author has made every effort to ensure the accuracy of these publications, but publisher cannot be held responsible for any loss or damage arising from any information in this book.

All trademarks referred to in the book are acknowledged as properties of their respective owners but BPB Publications cannot guarantee the accuracy of this information.

![](images/BPB_Catalogue_QR.png)

[www.bpbonline.com](https://www.bpbonline.com)

**Dedicated to**

My parents
whose departed souls continue to be
a source of my inspiration.

My wife and son

for being my moral compass and inspiring me to
build a legacy that is worthy of their love and support.

My brother and sister
for being a steadfast presence,
I can always rely on, even from afar.

# About the Author

Mandeep Ubhi is a passionate technologist whose career spans over two decades. He worked on his first commercial software project in the year 2000 and published a series of technical articles on .NET in “i.t. magazine” in 2003\. Since then, Mandeep has been at the forefront of several technology roles in the Fortune 500 companies, developing, operating, and transforming products and services at scale. Mandeep is passionate about automation and innovation and takes pride in having built autonomous systems that reduce the need for human intervention for monotonous tasks and enhance operational excellence. He has coached numerous teams and individuals on the path to DevOps and Site Reliability Engineering.

Mandeep is a highly sought-after thought leader in the DevOps and SRE domains and has been featured in tens of international conferences as a speaker and panelist. Mandeep is also the founder of DevSRE, a transformative shift combining the DevOps and SRE paradigms. DevSRE provides structured SRE implementation and maturity models, which makes it easier to learn, implement, and mature SRE practices.

Outside of his professional life, Mandeep enjoys music and practices healthy lifestyle choices like yoga and meditation. Mandeep is also a follower of deep philosophical topics and often spends time reading ancient and modern philosophers.

# About the Reviewers

*   Chetan Sachdeva is a tech enthusiast with over 15 years of expertise in C++, Rust and Python in software development. With a dynamic career spanning Automotive, AR/VR, IoT, Android native development, Typography, and Printing RIP.

    His true passion lies in solving complex problems with data structures and algorithms. His entrepreneurial spirit has led to the successful design of software and products for startups. Beyond his professional endeavors, Chetan is an avid reader of non-fiction and IT-related books, staying at the forefront of industry trends.

*   Jasbeer Singh is a passionate Software Engineer and a cloud practitioner with extensive professional experience in the domains of Python development, testing methodologies, system automation, CI/CD, DevOps practices, data warehousing, and framework development. He is proficient in various tools and technologies related to these domains. Jasbeer specializes in building robust and efficient software systems and loves exploring new technologies and sharing his insights. He has reviewed this book, bringing his practical experience and deep understanding of software development best practices to his assessment of the material.

# Acknowledgement

This book is the culmination of countless hours of work, thought, and collaboration to produce a precise and practical handbook on chaos engineering with Python. It would not have been possible without the support, encouragement, and inspiration of many incredible people.

To my family, thank you for being my unwavering foundation. Your love and patience have been the bedrock of my journey. Your support, even during the most difficult moments of writing and researching, has been my greatest source of strength.

To BPB Publications, I am deeply grateful for your trust in my capabilities and for your incredible support and patience while I juggled through my professional commitments. Your guidance and meticulous reviews have made this book more polished, insightful, and accessible.

To the countless technology hustlers whose stories inspire me every day—you are the heartbeat of innovation. Your relentless drive to push boundaries and create meaningful solutions is what fuels my passion to do better, be better, and give back to the community. You remind me that chaos is not the enemy but an opportunity to grow, learn, and build systems that we can all be proud of.

This book is as much yours as it is mine. Thank you for being a part of this journey and for inspiring me to contribute to a community that values resilience, scalability, and operational excellence.

# Preface

We live in a world where our lives are intricately woven into the fabric of the Internet, technology, and the systems that power them. A brief disconnection from the Internet and our daily routines seem to grind to a halt. But what keeps these systems running seamlessly, almost all the time? It is not by chance. It is the result of resilient engineering practices, one of which is chaos engineering.

This book discusses chaos engineering and offers practical ways to apply it to real-world scenarios, such as cloud infrastructure, virtualized applications, Kubernetes workloads, and even integrating with CI/CD pipelines. It also demonstrates how chaos engineering practices can be seamlessly aligned with existing DevOps and Site Reliability Engineering (SRE) methodologies widely adopted by organizations today.

To cater to a diverse audience, the book adopts a progressive approach—starting with foundational concepts and gradually advancing to complex implementations. Whether you are just beginning your journey with DevOps/SRE, or you are a seasoned professional, the book includes accessible code examples and practical guidance.

The book intentionally includes redundancy in a few topics to emphasize the significance of repeatability and consistency. These traits are essential for any practice to be easily adaptable and automatable. By reinforcing key principles, the book aims to make these approaches second nature for practitioners.

The topics and use cases discussed in this book are designed to intersect with your professional work, offering insights and strategies that will hopefully prove invaluable to your chaos engineering journey.

[Chapter 1: Resilience and Evolution of Chaos Engineering](#ch01.xhtml) - The term resilience can often take many forms. So, this chapter defines what resilience really means in the context of IT systems. Traditional software testing methods, while effective in many respects, often fall short in addressing the complexities of production workloads running on cloud and distributed systems. This gap is precisely where chaos engineering shines, offering organizations a practical and innovative approach to testing and fortifying their systems against unexpected failures. This chapter introduces readers to the transformative power of chaos engineering—a methodology born at Netflix and now widely adopted across industries. Chaos engineering moves beyond conventional testing, employing real-world experiments to predict system behavior, test failure scenarios directly in production, and ensure graceful degradation during outages. It emphasizes minimizing the impact of tests through careful planning and blast radius control while leveraging automation to make experimentation efficient and repeatable. By the end of this chapter, readers will grasp why chaos engineering is not just a trend but a necessity for modern IT operations. They will see how its principles align with the broader goals of ensuring resilience and reducing downtime, ultimately safeguarding user experience and business continuity. This chapter is essential for anyone eager to explore the evolution of cutting-edge practices that drive dependable, high-performing systems in an unpredictable digital landscape.

[Chapter 2: Rapid Refresher on Python Essentials](#ch02.xhtml) - For readers new to Python, this chapter serves as a comprehensive foundation. It begins by introducing Python as an accessible yet powerful programming language, detailing how to install and configure it, including setting up virtual environments for isolated and efficient development.

The chapter systematically covers Python's core concepts—variables, data types, control structures, data structures, file handling, and object-oriented programming. It also explores modules, packages, regular expressions, and the rich ecosystem of Python’s standard and third-party libraries, equipping readers with versatile tools for solving real-world challenges. Since error handling and debugging techniques are essential for any development work, the chapter emphasizes relevant techniques ensuring readers can write resilient scripts capable of gracefully managing unexpected scenarios. By the end of this chapter, readers will have the necessary refresher on Python knowledge to design and execute complex chaos experiments, laying a strong foundation for building resilient systems.

[Chapter 3: Implementation Journey of Chaos Experiments](#ch03.xhtml) - This chapter provides a practical journey into implementing chaos experiments. Using an e-commerce application as a real-world example, the chapter illustrates how chaos engineering principles and workflows are applied to design and execute meaningful experiments. The chapter also explains the anatomy of chaos experiments, with Python scripts as the backbone for injecting faults and testing system resilience. The chapter delves into fault injection techniques, fault tolerance patterns, and the interpretation of experiment results. Key metrics, system behavior, and hypotheses are analyzed to assess how well the system responds to simulated failures. Additionally, the chapter emphasizes the vital role of monitoring and explains how the technical aspects of chaos engineering can be monitored in real production environments, especially in cloud-native and distributed systems. By the end of this chapter, readers will have an understanding of how to plan, execute, and evaluate chaos experiments, equipping them with the skills to strengthen the reliability and robustness of their systems in real-world scenarios.

[Chapter 4: Up and Running with Python Chaos Toolkit](#ch04.xhtml) - This chapter introduces the Chaos Toolkit, a Python-based solution for designing and executing chaos experiments. Readers are guided through the features, configuration, and practical usage of the Chaos Toolkit, using a sample Python application as a hands-on example. The chapter demonstrates how the toolkit simplifies and automates the process of planning, running, and analyzing chaos experiments, making it an essential tool for scaling resilience efforts. In addition to the Chaos Toolkit, the chapter explores other available toolkits, each suited for specific scenarios and contexts, providing readers with a broader perspective on the tools available for chaos engineering. Furthermore, it highlights the managed services offered by major cloud providers, showcasing how these services can be leveraged to implement chaos engineering practices for cloud-native workloads.

[Chapter 5: Chaos Experiments on Virtual Machines](#ch05.xhtml) - This chapter provides a practical guide to leveraging the Chaos Engineering Toolkit for common use cases in virtualized environments, with a focus on VMware. Building on the foundational principles and workflows discussed in earlier chapters, the chapter emphasizes the importance of establishing clear business use cases, setting the right context, and following a structured chaos engineering workflow to ensure successful implementations. Readers are guided through environment setup, including the creation of virtual environments, the installation of the Chaos Toolkit, including relevant Python libraries, and programmatically connecting to VMware environments. The chapter showcases the use of both the Python Chaos Toolkit and custom Python scripts to interact with virtualized environments and execute chaos experiments. In addition to hands-on implementations, the chapter highlights best practices for conducting effective chaos experiments, such as starting with small, controlled tests, maintaining clear documentation, and adhering to robust security practices. By the end of the chapter, readers will have a comprehensive understanding of how to apply chaos engineering principles to virtualized workloads, identifying vulnerabilities and strengthening the resilience of their VMware environments.

[Chapter 6: Chaos Experiments with Kubernetes](#ch06.xhtml) - This chapter sets the stage for understanding and implementing chaos engineering in Kubernetes environments. Focusing on practical applications, it introduces key concepts and workflows essential for building resilient, cloud-native Kubernetes applications. Readers are guided through the deployment of a microservices application on Google Kubernetes Engine (GKE) and the configuration of the Chaos Toolkit, both locally and as a Kubernetes operator, to run chaos experiments. Emphasizing a structured approach, the chapter outlines the importance of steady-state hypotheses, precise experiment design, and detailed analysis. It walks through foundational steps, including setting up monitoring and uptime checks, executing experiments such as pod deletions, and evaluating system recovery and resilience. Additionally, it addresses strategies for remediating identified weaknesses and improving overall robustness. By aligning chaos experiments with Service Level Objectives (SLOs) and error budgets, the chapter also provides a framework for balancing rapid delivery with system reliability. By embedding chaos engineering into routine workflows, the chapter demonstrates how organizations can proactively uncover vulnerabilities, enhance system performance, and deliver a more consistent and reliable user experience for Kubernetes workloads. By the end of the chapter, readers will gain the essential understanding of applying chaos engineering principles to Kubernetes workloads and further enhance their resilience.

[Chapter 7: Chaos Experiments with Infrastructure](#ch07.xhtml) - This chapter delves into the practical implementation of chaos engineering in IT infrastructure, with a focus on cloud environments. Since Chapter 6 used Google Cloud Platform (GCP) as an example, this chapter uses Amazon Web Services (AWS) as an example to provide a broader perspective to the readers. The chapter showcases the application of the Python Chaos Toolkit and its AWS extension to conduct chaos experiments targeting EC2 instances. The chapter also introduces readers to managed chaos engineering services provided by AWS and Azure, emphasizing their integration within their respective ecosystems. These services offer a streamlined, low-effort approach to running experiments, though they come with associated costs. Additionally, the chapter explores how Python’s extensive library of binaries enables developers to encapsulate and leverage managed services within custom programs, providing flexibility and extending the functionality of chaos engineering workflows. By the end of this chapter, readers will have a comprehensive understanding of applying chaos engineering principles to cloud infrastructure, weighing the benefits and trade-offs of managed services versus custom implementations. This knowledge equips readers to identify and address vulnerabilities in their IT environments, enhancing system resilience and reliability.

[Chapter 8: Integrating Chaos Experiments into CI/CD Pipelines](#ch08.xhtml) - This chapter provides a comprehensive guide to embedding chaos engineering into CI/CD pipelines, emphasizing the importance of automation in building resilient and fault-tolerant systems. Beginning with a refresher on the fundamentals of CI/CD, the chapter underscores its pivotal role in enabling a repetitive and “shift-left” approach to rapid and reliable software delivery. The chapter then explores the strategic and practical integration of chaos experiments into CI/CD workflows, demonstrating how these experiments proactively identify weaknesses and enhance system stability. A detailed examination of Jenkins highlights its flexibility as a CI/CD tool, showcasing its ability to orchestrate chaos experiments alongside traditional build and deployment tasks. By aligning chaos experiments with infrastructure-as-code principles and embedding them into the software delivery lifecycle, the chapter emphasizes the importance of collaboration, improved observability, and proactive incident prevention. By the end of this chapter, readers will understand how integrating chaos engineering into CI/CD pipelines applies the principle of automation in chaos engineering in a practical way to enable repeatability and consistency.

[Chapter 9: Embedding Chaos Engineering Culture](#ch09.xhtml) - This chapter explores the foundational role of culture in chaos engineering, emphasizing its impact as a catalyst for thriving in uncertainty. Moving beyond tools and techniques, it delves into the mindset shift required to prioritize resilience, experimentation, and continuous improvement in modern software systems. The chapter highlights the significance of culture in empowering teams, fostering autonomy, and encouraging accountability. It contrasts a proactive chaos engineering culture with the pitfalls of reactive firefighting, such as technical debt and team burnout. By embedding regular experimentation and data-driven decision-making into DevOps and SRE practices, a chaos engineering culture transforms resilience into a shared responsibility. Leadership plays a pivotal role in championing this cultural shift, driving collaboration, innovation, and ownership within dynamic, forward-thinking environments. The chapter concludes by acknowledging the challenges of adopting a chaos engineering culture while celebrating the long-term rewards: resilient systems, empowered teams, and a future-ready organization equipped to navigate uncertainty.

# Code Bundle and Coloured Images

Please follow the link to download the

***Code Bundle*** and the ***Coloured Images*** of the book:

[https://rebrand.ly/ebc4cc](https://rebrand.ly/ebc4cc)

The code bundle for the book is also hosted on GitHub at [https://github.com/bpbpublications/Chaos-Engineering-with-Python](https://github.com/bpbpublications/Chaos-Engineering-with-Python). In case there’s an update to the code, it will be updated on the existing GitHub repository.

We have code bundles from our rich catalogue of books and videos available at [**https://github.com/bpbpublications**](https://github.com/bpbpublications). Check them out!

Errata

We take immense pride in our work at BPB Publications and follow best practices to ensure the accuracy of our content to provide with an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

**[errata@bpbonline.com](mailto:errata@bpbonline.com)**

Your support, suggestions and feedbacks are highly appreciated by the BPB Publications’ Family.

**Join our book’s Discord space**

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 1Resilience and Evolution of Chaos Engineering](#contents.xhtml_ch01a)

[Introduction](#contents.xhtml_sc2_1a)

Resilience refers to a computing system’s ability to continue functioning despite disruptions. We often use the term reliability also to refer to resilience.

In this chapter, we will learn about the core of resilience, revealing its importance in keeping systems reliable and performant. We also uncover the shortcomings of traditional software testing methods in ensuring resilience. We then discuss chaos engineering, which is a transformative approach that helps systems gracefully handle unforeseen failures, surpassing the limitations of traditional testing. We also explore chaos engineering principles, practical workflow for implementation, the role of automation, and an overall industry perspective. We aim to embrace how chaos engineering has evolved from a choice to a necessity for ensuring uninterrupted IT operations.

[Structure](#contents.xhtml_sc2_2a)

In this chapter, we will cover the following topics:

*   Importance of resilience
*   Overview of cloud systems
*   Limitations of software testing
*   Overcoming limitations of software testing
*   Load testing lack
*   Measuring resilience
*   Principles of chaos engineering
*   Chaos engineering workflow
*   Role of automation and Python
*   Industry perspective

[Objectives](#contents.xhtml_sc2_3a)

By the end of this chapter, you will be able to explain the problem statement for chaos engineering and how it evolved. You will know the limitations of standard software testing for production workloads running on cloud environments. You will also know the chaos engineering principles and a workflow to implement it in practice.

[Importance of resilience](#contents.xhtml_sc2_4a)

Let us understand why is resilience required in the first place, and what are the potential consequences of not building resilient systems?

Resilience is required as it allows a system to continue functioning even in the face of unexpected events. Without resilience, even the smallest glitch would translate to production outages. The internet is full of studies suggesting an hour of downtime can cost businesses thousands of dollars. In today's fast-paced and data-driven world, resilience has become even more critical for ensuring data security and customer satisfaction. For companies in the financial, healthcare, or services domains (such as airlines, transport, and so on), additional penalties may be imposed to compensate for downtime and data breaches because of insurance, compliance, and government regulations.

From a business perspective, we can understand the importance of resilience by looking at business continuity. Business continuity refers to the ability of an organization to maintain essential business functions and operations during and after disruptive events, such as natural disasters, cyber-attacks, or power outages. Organizations achieve business continuity with thorough planning, identifying critical business functions, risks, and vulnerabilities, developing strategies to mitigate those risks, and ensuring that essential services and operations can continue uninterrupted.

Since cloud computing has become the cornerstone of modern business applications, organizations of all sizes have begun to usher in this new era of digital transformation. However, as cloud systems are inherently complex and operate at scale on a distributed system architecture, it is challenging for organizations to ensure resilience of their applications and infrastructure running on cloud environments.

Let us explore why cloud systems are complex and how standard software testing methods lack in providing the required resilience.

[Overview of cloud systems](#contents.xhtml_sc2_5a)

In the earlier days of computing, business applications were deployed on a dedicated, central server to which all users connected using their personal computers. The dedicated server was essential to ensure the uninterrupted functioning of the business application. The application became unavailable in case the server crashed, and the business suffered a downtime until the server was replaced.

We refer to such a topology as a centralized system, as depicted in [Figure 1.1](#ch01.xhtml_fig1-1):

![](images/Figure_1.1.png)

Figure 1.1: Depiction of a centralized system

Today’s modern computing systems run on the internet. The global load of applications requires multiple interconnected servers, often near the user’s geolocation. For example, when you watch a video, it is streamed from a server that is near your geolocation. Moreover, multiple copies of that video all over the internet serve a global audience using a similar approach.

We refer to such a topology as a distributed system, as depicted in [Figure 1.2](#ch01.xhtml_fig1-2). In a distributed system, multiple copies of an application run on multiple servers simultaneously. If one server goes down, users are routed to other working servers. A well-orchestrated play of several complex configurations takes place in distributed systems to make that happen:

![](images/Figure_1.2.png)

Figure 1.2: Depiction of a distributed system

With cloud computing, organizations do not need to own these servers. Cloud providers like Amazon Web Services (AWS), Google, and Microsoft Azure have built a fleet of high-end computing infrastructure. When we talk of cloud computing, we refer to business applications and resources running on these high-end computing infrastructures spread across different layers known as Software-as-a-Service (SaaS), Platform-as-a-Service (PaaS), and Infrastructure-as-a-Service (IaaS). See [Figure 1.3](#ch01.xhtml_fig1-3):

![](images/Figure_1.3.png)

Figure 1.3: Depiction of a cloud system

With internet connectivity, we can access these applications and resources from anywhere, anytime, and on any device. It is one of the reasons why cloud computing is so efficient. Also, the cloud computing infrastructure inherently runs on a distributed system architecture.

[Limitations of software testing](#contents.xhtml_sc2_6a)

Let us imagine a standard Software Development Lifecycle (SDLC) scenario where we have designated development, staging, and production environments. In this scenario, the traditional software testing pyramid spans only the development and staging environments, not production. However, the use of cloud is more prominent in the production environment. Refer to [Figure 1.4](#ch01.xhtml_fig1-4):

![](images/Figure_1.4.png)

Figure 1.4: Overlay of SDLC, software testing, and use of Cloud

[Figure 1.4](#ch01.xhtml_fig1-4) highlights two important points:

*   The production environment uses cloud computing the most. However, with the cloud-native evolution, the use of cloud for the development and staging environments is also gaining momentum.
*   In a typical SDLC, traditional software testing fades down at the staging area once all layers of the software testing pyramid are complete. Though this part looks satisfactory, it leaves production environment and its resilience to chance.

So, we need a way to extend software testing practices to production environments running on the cloud infrastructure. However, testing live production environments on cloud is a complex and challenging task as there are several, often perplexing, aspects. One of these aspects is the sheer complexity of cloud environments. For example, the computing resources on cloud are abstracted and distributed across different data centers and regions, often dynamically. In such a configuration, it is challenging to set up and maintain a staging environment that consistently mirrors production. It is also challenging to work with test data, as data might be stored in distributed cloud databases or services. Disparity between staging and production and incomplete test data can lead to suboptimal testing, which means more vulnerability to failures in production. Although it is technically possible to solve these challenges by creating redundant environments, the solutions may involve high cost and high maintenance.

Network latency adds another layer of complexity because some cloud resources may use dedicated bandwidth while others may share the bandwidth with other cloud services. This can make it difficult to isolate the network performance of a specific application or transaction. In addition, because of cloud’s distributed infrastructure, network latency may vary based on different geolocations. So, testing network performance in cloud requires predefined latency thresholds and their continuous monitoring.

To ensure resilience of workloads in cloud, we also need to ensure that cloud is secure in terms of data encryption, access control, and compliance regulations. However, cloud’s ever-evolving threat landscape and security measures pose several challenges for the traditional testing methods. For example, ensuring legitimate use of service accounts for a cloud resource. So, securing a cloud environment requires proactive measures that continuously identify security vulnerabilities before the systems are compromised.

One of the key benefits of cloud computing is scalability, which can automatically scale allocated resources up or down depending on varying business needs. It is important to identify scalability bottlenecks and prevent incidents that may arise because of misconfigured scalability. However, at the same time, scalability itself may become a challenge to test a production environment that is scaling up or down in real-time.

In short, we must adapt software testing for the cloud to ensure production environments are resilient. However, cloud’s inherent complexity introduces additional challenges and failures scenarios that are beyond the purview of standard software testing practices. Given the nature of complexity, there are thousands of possible failure scenarios at any time. It is nearly impossible to predict all possible scenarios and apply preventive measures. In fact, testing live production environment poses another significant challenge--live user traffic alongside the deployment of new features.

However, we have identified categories of common failures on production environments. For example, nodes of a cluster going down, applications running out of CPU or memory resources, latency spikes, new deployments or configuration changes introducing cascading failures, and so on. However, we do not know when, where, and how a particular failure would occur. Most importantly, we do not know how the overall system would respond when such a failure does occur.

| Note: We have identified what kind of failures can occur in production environments, but we do not know when, how, and where a specific failure would occur and how the overall system would respond to its impact. |

To understand the system’s capability to respond to potential failures in the production environment, we need to deliberately introduce production failures to evaluate the system's capacity to handle potential issues and identify areas for improvement. Given that the production environment serves live user traffic, wouldn’t that create chaos, you may ask?

Yes, and that is the objective. Welcome to the world of chaos engineering.

[Overcoming limitations of software testing](#contents.xhtml_sc2_7a)

In simple terms, chaos engineering helps to extend the software testing to production environments to enable more resilient applications and infrastructure.

Refer to [Figure 1.5](#ch01.xhtml_fig1-5):

![](images/Figure_1.5.png)

Figure 1.5: Overlay of SDLC, software testing, use of cloud, and chaos engineering

Chaos engineering creates failure scenarios to identify how and where specific failures can occur before such failures actually occur and manifest into outages, revenue loss, and negative user experiences. For example, creating a failure scenario could mean shutting down a random server to see how the system responds to this failure. The potential outcome is identifying impacts, such as network bottlenecks, slow response times, or data loss, and determining the best approach to prevent those impacts. This outcome can then improve the system's resilience and overall reliability.

Let us look at chaos engineering from a business perspective:

*   Chaos engineering allows organizations to identify and address issues in their systems that may not be apparent during normal operations. For example, a system may seem perfectly fine under normal conditions. Chaos engineering can reveal that it struggles to recover from a failure or lacks sufficient redundancy to handle outages.
*   Chaos engineering can also help organizations validate assumptions about their systems' behavior under different conditions. For example, an organization may assume that its system will automatically redirect resources to other servers when a server goes down, but a chaos engineering test can validate or void this assumption.

The term chaos in chaos engineering might lead you to believe that it involves introducing random, unpredictable events into a production environment. The engineering part of chaos engineering is the key, as the goal is to test and improve the system and not cause harm. The process of chaos engineering involves planning and executing controlled chaos engineering tests, technically referred to as chaos experiments, in a safe and isolated environment. This ensures no impact to live user traffic or business-as-usual operations.

Chaos engineering is not just a technical practice but is also supported by strategic business decisions. Chaos engineering aims to make critical business applications and the underlying infrastructure more resilient, reliable, and performant. This is achieved by identifying and fixing weaknesses and vulnerabilities before they can be exploited in a real-world scenario. By proactively testing and improving the system, organizations can reduce downtime, minimize the risk of data loss, and increase the overall availability of their applications.

The evolution of chaos engineering primarily applies to production environments, but is not limited to only production. Chaos engineering can be shifted left to development and staging environments as well.

[Load testing versus chaos engineering](#contents.xhtml_sc2_8a)

If practices like load testing, stress testing, and performance testing can also be used to test and improve the resilience of systems, then why chaos engineering?

Though there are subtle differences among load testing, stress testing, and performance testing, we will refer to all as load testing for simplicity. Load testing involves simulating a high volume of users or transactions to see how the system behaves under heavy load. Load testing aims to identify bottlenecks and measure performance under normal conditions to determine the system's maximum capacity. Load testing is typically performed in development and staging environments, using tools and scripts to generate traffic. The outcome of such tests provides insights about what can be done to improve the system’s capacity, for example, adding more CPU, memory, database instances, optimizing cache strategies, and so on.

Chaos engineering is a more proactive approach to identifying and fixing potential problems in a system. The overall objective of chaos engineering is to improve system resilience by proactively identifying weaknesses in the system through intentional failures and observing how the system responds. This involves introducing random and unexpected events, such as network partitions or hardware failures, to see how the system reacts. By observing the system under real-world conditions, organizations can identify areas for improvement and make changes to prevent potential outages and negative business impacts.

While load testing helps determine a system’s capacity, chaos engineering helps determine how it responds when it is over capacity or under other failure scenarios.

To create resilient systems, organizations combine both approaches: load testing in development and staging environments and chaos engineering in production environments.

[Measuring resilience](#contents.xhtml_sc2_9a)

In chaos engineering, we measure resilience by assessing a system's ability to withstand and recover from unexpected events. So, we design chaos experiments that simulate various types of disruptions, such as network failures, software crashes, and cyber-attacks, and then measure the impact of these disruptions on the system's performance. To measure the impact, we use several metrics, such as the time it takes to detect and recover from disruption, the business impact on critical services, and the effectiveness of the system's failover and restore mechanisms.

Refer to [Figure 1.6](#ch01.xhtml_fig1-6):

![](images/Figure_1.6.png)

Figure 1.6: Example of measuring resilience

Continuously improving the system's ability to response to disruptions is also a part of measuring resilience. By continuously testing and improving the system's resilience, organizations build a culture of resilience that prioritizes risk management and prepares them for unexpected events.

[Principles of chaos engineering](#contents.xhtml_sc2_10a)

Chaos engineering did not evolve overnight. It was in the early 2000s when ideas of injecting intentional failures in systems to improve their resilience were first implemented. Internet companies like Amazon and Google were going through exponential growth and had business reasons to ensure that their websites and systems remained resilient. In 2003, an engineer at Amazon launched an initiative, GameDay, to improve the reliability of Amazon’s website by intentionally causing failures to identify vulnerable areas where potential failures could occur.

Around 2011, as part of their cloud migration to AWS, Netflix developed Chaos Monkey, a Java-based tool to ensure that AWS failures do not disrupt streaming services. Chaos Monkey was designed to randomly terminate virtual machine instances in Netflix’s production environment running on the AWS cloud infrastructure. The name, Chaos Monkey, came from the idea of releasing a monkey in a data center or cloud region, which would randomly take down hardware resources and disrupt connections. The objective was to ensure that Netflix services would continue to function if a situation like this had to happen in real life. Chaos Monkey was built on the idea that server failures are inevitable. It was not about if the failure would occur; it was about when the failure would occur. So, by intentionally introducing this failure during business hours in a carefully monitored and constrained manner, Netflix engineers could observe how the system responded to the failure and identified what steps they needed to take to build automated recovery mechanisms. Through continuous iterations, Chaos Monkey was further refined, and in 2012, Netflix released it on GitHub for public use.

Looking at the success of Chaos Monkey, Netflix engineers continued to create more tools to improve the resilience of their services at a broader level. For instance:

*   Latency Monkey: To simulate service degradation and downtime
*   Conformity Monkey: To shut down non-compliant instances
*   Janitor Monkey: To clean unused cloud resources
*   Security Monkey: To find and terminate security violations
*   Chaos Kong: To simulate an outage of an entire AWS Region
*   Chaos Gorilla: To simulate an outage of an AWS Availability Zone

Collectively, these monkeys are referred to as Simian Army.

| Note: Simian Army project was retired in 2021, and the functionality was moved to other Netflix projects. However, Chaos Monkey 2.0 is actively maintained and remains available as of this publication. |

In 2015, the Netflix engineering team realized that they needed a model to formalize their approach to improving resilience. So, they coined the term chaos engineering, created a formal definition, and published the principles of chaos engineering at [https://principlesofchaos.org/](https://principlesofchaos.org/).

The principles of chaos engineering officially define chaos engineering as follows:

Chaos engineering is the discipline of experimenting on a system in order to build confidence in the system’s capability to withstand turbulent conditions in production.

The following sections describe each principle in detail and what it means in practice.

[Hypothesizing the system behavior and steady state](#contents.xhtml_sc3_11a)

Before introducing intentional failures to a system, we need to understand the expected state of the system during a failure scenario. In other words, based on the system's architecture, design, and implementation, how is the system expected to behave during a given failure scenario?

So, with this principle, we build a hypothesis around how a system is supposed to respond to the introduced failure. In addition, the hypothesis includes which critical services are expected to continue to work normally while the system is trying to withstand the introduced failure. A state of the system where the identified critical services continue to work normally is called a steady state.

While building a hypothesis, the focus of the steady state should be on validating whether the system works (as expected by the end-users or upstream systems) rather than testing its internal workflows or sequence diagrams. In other words, the steady state should focus on the external aspects of the system. For example, for an e-commerce application, the steady state hypothesis can be that the catalog search will continue to function despite losing connection to the backend database.

By examining the external patterns of the system during the introduced failure scenarios, chaos engineering can help ensure whether the system is working as per the hypothesis or identify any potential issues or weaknesses.

Identifying the key metrics to measure the system’s steady state is also important. In general, error rates, latency, performance degradation, etc., measure how steady the system remains.

Refer to [Figure 1.7](#ch01.xhtml_fig1-7) for key points of this principle and what it means in practice:

![](images/Figure_1.7.png)

Figure 1.7: Hypothesize behavior and state

[Introduce varying real-world events](#contents.xhtml_sc3_12a)

With chaos engineering, we work on improving the system’s capability to withstand turbulent conditions in production. So, it is important to simulate real-world events to identify where the system can fail in real life, which is where chaos variables come into play.

Chaos variables represent real-world events that can disrupt a system's steady state. This principle of chaos engineering suggests using a variety of chaos variables, where each variable represents a real-world event.

We can prioritize these events based on their estimated frequency and potential impact. For example, high-impact events like server crashes or malformed responses are usually given a higher priority.

Refer to [Figure 1.8](#ch01.xhtml_fig1-8) for key points of this principle and what it means in practice:

![](images/Figure_1.8.png)

Figure 1.8: Use real-world events

[Target production environment](#contents.xhtml_sc3_13a)

Going by the chaos engineering definition again, it is about improving the system’s capability to withstand turbulent conditions in production. So, this principle suggests running chaos experiments in the production environment and using the production data.

Production environments are far more complex than development or testing environments. From a business standpoint, the production environment is what customers use. So, any outage on the production environment has a direct impact to the business. Therefore, running chaos experiments in the production environment to identify potential weaknesses not only makes sense, but also helps to collaborate directly with business owners.

Refer to [Figure 1.9](#ch01.xhtml_fig1-9) for key points of this principle and what it means in practice:

![](images/Figure_1.9.png)

Figure 1.9: Target production environment

[Automate chaos experiments](#contents.xhtml_sc3_14a)

Running a chaos experiment is a carefully planned event because we need to ensure that the intentional failure does not cause real production downtime. The overall goal is not to break things but to cause failure in a constrained environment to identify and improve the system’s capability to respond to failures.

So, teams need to allocate their time and put effort into planning and running the chaos experiments amidst their day-to-day operational work. However, this principle of chaos engineering strongly advocates automation to build repeatability and reduce manual work in running these experiments.

Automating chaos experiments has two main benefits:

*   Teams can continuously improve the system's resilience without incurring high costs in time and effort.
*   Quick orchestration of the experiment and accurate analysis of the results.

Refer to [Figure 1.10](#ch01.xhtml_fig1-10) for key points of this principle and what it means in practice:

![](images/Figure_1.10.png)

Figure 1.10: Automate chaos experiments

Minimize blast radius

One of the previous principles suggests targeting the production environment, which has a potential risk of causing an actual outage. So, this principle suggests running the chaos experiments in a contained environment. We call this minimizing the blast radius. We generally do that by creating control and experimental groups. Only the workloads in the experimental group are exposed to disruptions, whereas workloads in the control group are immune to the chaos experiment.

If the experiment is not contained and spreads to other parts of the system, it can cause more problems and potentially lead to a system-wide outage. To minimize the blast radius, first identify the critical services of the system and then design experiments that target only those services. You can use various techniques, such as canary releases, feature flags, and traffic shaping, to limit the system's exposure to the experiment.

For example, in a microservices architecture, you might isolate one service and run a chaos experiment independently from the rest of the system. By doing so, you can limit the impact of the experiment to that one service and prevent it from affecting the entire system.

Refer to [Figure 1.11](#ch01.xhtml_fig1-11) for key points of this principle and what it means in practice:

![](images/Figure_1.11.png)

Figure 1.11: Minimize blast radius

Chaos engineering workflow

Let us now put the principles of chaos engineering into practice with the chaos engineering workflow. Refer to [Figure 1.12](#ch01.xhtml_fig1-12):

![](images/Figure_1.12.png)

Figure 1.12: Chaos engineering workflow

The following points describe each workflow state in detail:

*   Define a measurable steady state (A): Identify and measure key metrics or indicators that represent the "normal" or "steady" state of your system (e.g., response time, error rates, throughput). This step sets the baseline against which the impact of experiments can be assessed.
*   Formulate potential failure scenarios (B): Next, define hypothetical failure scenarios that might disrupt the steady state (e.g., server crashes, network latency, resource exhaustion). These scenarios should be based on real-world possibilities or assumptions about how your system might fail.
*   Hypothesize A against B: Develop a hypothesis that predicts how the system's steady state (A) will behave under the failure scenario (B). For example, you might hypothesize that if a server instance crashes, the system will reroute traffic and maintain a steady response time.
*   Design the chaos experiment: Write experiments to simulate the potential failure scenarios considering the control group, experimental group, and blast radius as explained:
    *   Control group: Part of production environment unaffected by the failure scenario.
    *   Experimental group: Part of production environment that will experience the failure scenario.
    *   Blast radius: The scope or area of impact the experiment will target, for example, a specific cluster, cloud region, or zone.
*   Execute the chaos experiment: Run the experiment in the experimental group while closely monitoring the system's steady state to observe its response to the simulated failure scenarios.
*   Analyze results and identify issues: Analyze the results of the experiments by reviewing logs, performance metrics, or other indicators to identify any detected issues and evaluate the system's response to the failure scenarios. For example, performance metrics may show that users interacting with applications running in the experimental group faced higher latency as compared to users using applications in the control group.
*   Remediate the identified issues: If issues are found, take actions to remediate them. This could include modifying the system configuration, improving error-handling procedures, or enhancing the system's monitoring capabilities. Ensure that the lessons learned are incorporated into system design and operations.

This process is iterative and continuous. Once issues are remediated, the process repeats to test new failure scenarios and validate the fixes. Over time, this iterative testing enhances the overall resilience of the system.

[Role of automation and Python](#contents.xhtml_sc2_15a)

In addition to being one of the principles of chaos engineering, the role of automation cannot be over-emphasized. By automating the process of running chaos experiments, you can improve system resilience without excessive time or effort and achieve faster and more accurate experimentation and analysis.

Python is a popular language for writing experiments and building automation tools in chaos engineering. It offers a wide range of libraries and frameworks to work with infrastructure, deploy applications, and monitor system performance. Some common ways that we can use Python in chaos engineering include the following:

*   Writing chaos experiments: We can use Python to write chaos engineering experiments that introduce disruptions to applications and infrastructure.
*   Building automation scripts: We can use Python to write scripts that automate the process of running chaos engineering experiments. These scripts might include code to deploy scripts, inject failures, and collect and analyze data on system behavior.
*   Developing testing frameworks: We can also use Python to develop testing frameworks that make managing chaos engineering experiments at scale easier. These frameworks might include features like scheduling, analysis, and reporting.
*   Creating custom tools: We can also create custom tools for chaos engineering using Python, such as toolkits for chaos experiments, dashboards for monitoring system performance, or integrations with other systems like alerting tools or incident response platforms.

Python's flexibility and ease of use make it a popular choice for building automation tools in chaos engineering. With its extensive libraries and community support, Python can be used to automate the chaos engineering processes and build more resilient systems.

[Industry perspective](#contents.xhtml_sc2_16a)

Chaos engineering has become a cornerstone for ensuring resilient systems. Implementing chaos engineering has its challenges, as it requires the adoption of resilience-focused practices, toolsets, and workforce upskilling. It also requires careful planning and execution to ensure that chaos experiments do not go beyond the blast radius to cause production outages. Despite these challenges, the benefits of chaos engineering are clear and outgrow the investment in time and resources.

It is not just Netflix anymore; other tech giants have also developed their own solutions to keep their systems resilient. Google's Disaster Recovery Testing (DiRT) and Facebook's Storm serve as prime examples.

Google DiRT is a tool that allows Google engineers to simulate disasters in a controlled environment. By injecting faults and failures into its systems, Google can proactively identify weaknesses and improve its disaster recovery capabilities. DiRT has been used to test various Google services, including Google Search, Gmail, and Google Cloud Platform.

Similarly, Facebook Storm is a chaos engineering tool created to test the scalability and fault-tolerance of Facebook's infrastructure. Storm randomly kills servers and introduces network latency to simulate real-world failure scenarios. The tool has been used to test various Facebook services, including Messenger, Instagram, and WhatsApp.

Both Google DiRT and Facebook Storm underscore the vital role of chaos engineering in enhancing system resilience, minimizing downtime, and ensuring continuous service availability. These projects have ignited a broader industry-wide adoption of chaos engineering practices, affirming its enduring importance in the world of software and system management.

No wonder we rarely see services from the tech giants facing downtime. Thanks to the idea of improving the resilience of a system by breaking it down to identify areas of improvement!

[Conclusion](#contents.xhtml_sc2_17a)

Resilience, a critical element in IT operations, holds the key to a system's reliability and performance. It is challenging for traditional software testing practices to ensure resilience of production workloads running on cloud and distributed environments. Chaos engineering empowers organizations to bolster their system's ability to gracefully handle unexpected failures, reducing instances of sudden crashes that disrupt user experience and business transactions. Developed at Netflix, chaos engineering involves real-world testing and has gained significant popularity. Key principles of chaos engineering include predicting a system's behavior, targeting the production environment, and minimizing the blast radius of experiments. Automation, another principle, streamlines these experiments for greater efficiency. From an industry perspective, chaos engineering is seen as a valuable tool to enhance a system's resilience, reduce potential downtime, and ensure a consistently smooth operation. Embracing chaos engineering and resilience practices is vital for businesses seeking to maintain dependable and high-performing production environments, safeguarding the success of their IT operations. In the next chapter, we will cover a rapid refresher on Python essentials so that you are ready to start implementing chaos engineering with Python!

[Multiple choice questions](#contents.xhtml_sc2_18a)

1.  What is the primary goal of chaos engineering?
    1.  To introduce random failures in production environments.
    2.  To improve system security by testing attack scenarios.
    3.  To proactively identify weaknesses and improve system resilience.
    4.  To reduce the cost of infrastructure management.
2.  Which of the following is an example of a use case for chaos engineering?
    1.  Measuring the performance of a new feature.
    2.  Validating that a distributed system can handle server crashes without downtime.
    3.  Reducing the size of a database.
    4.  Scaling an application during high traffic.
3.  Which step is not part of the chaos engineering workflow?
    1.  Define the steady state.
    2.  Introduce random, unstructured failures into the system.
    3.  Formulate a hypothesis about the system’s behavior under failure.
    4.  Analyze the results and address issues identified.
4.  How does automation contribute to chaos engineering?
    1.  By ensuring experiments are consistent and repeatable.
    2.  By reducing the need for monitoring and analysis.
    3.  By preventing failure scenarios from occurring.
    4.  By eliminating the need for human intervention.
5.  What is the difference between resilience and redundancy in the context of chaos engineering?
    1.  Resilience is about adding extra resources, while redundancy is about testing failover mechanisms.
    2.  Resilience is about ensuring the system can recover from failure, while redundancy is about adding backup systems.
    3.  Resilience focuses on performance optimization, while redundancy focuses on scalability.
    4.  Resilience is about improving security, while redundancy is about improving stability.

[Answers](#contents.xhtml_sc3_19a)

1.  c
2.  b
3.  b
4.  a
5.  b

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 2Rapid Refresher on Python Essentials](#contents.xhtml_ch02a)

[Introduction](#contents.xhtml_sc2_20a)

In this chapter, we provide a rapid refresher on Python. We install and configure Python along with initializing the necessary environment. The configuration and initialization we do in this chapter are necessary to execute the example code in this chapter and the rest of the book.

[Structure](#contents.xhtml_sc2_21a)

In this chapter, we will cover the following topics:

*   Python overview
*   Install and configure Python
*   Variables and data types
*   Control structures
*   Data structures
*   File input and output
*   Object-oriented programming
*   Modules and packages
*   Regular expressions
*   Standard libraries
*   Third-party libraries
*   Exception handling
*   Debugging techniques

[Objectives](#contents.xhtml_sc2_22a)

By the end of this chapter, you will be able to understand the core fundamentals of Python for building chaos experiments. You will also create the necessary environment to write and execute the Python code.

[Python overview](#contents.xhtml_sc2_23a)

Python is an open-source, interpreter-based, high-level programming language. Guido van Rossum released it over 30 years ago, and its latest version is 3.13\. We often refer to this version as Python 3\. Given its ease of use, Python is often used for rapid application development, scientific computing, data analysis, artificial intelligence, and web development.

Python comes with an interactive interpreter that allows you to write and execute Python code without needing a compiler. The interpreter is an excellent tool for testing small pieces of code, debugging, and prototyping. However, for larger projects, you will need an Integrated Development Environment (IDE).

Python has a large and active community that has created hundreds of libraries, frameworks, and tools to make Python development faster and easier. NumPy, Pandas, Matplotlib, Scikit-learn, Flask, and Django are among the most common and popular libraries.

Python's syntax is designed to be simple and easy to read. For example, to print the string Hello, world!, you only need to write:

print("Hello, world!")

Python also supports various data structures such as lists, tuples, dictionaries, and sets. These data structures are built-in and can be used to store and manipulate collections of data. Python's standard library is extensive and includes modules for working with files, regular expressions, networking, databases, and more.

[Install and configure Python](#contents.xhtml_sc2_24a)

Python is a cross-platform programming language, which means you can install it on a variety of operating systems, including Windows, macOS, and Linux. To install Python, follow these steps:

1.  Download the Python installer: Go to the official Python website at [https://www.python.org/downloads/](https://www.python.org/downloads/) and download the latest version of Python for your operating system.
2.  Run the installer: Once the installer download is complete, run it to begin the installation process. The installer will guide you through the installation process.
3.  Configure the installation: During the installation process, you will get an option to customize the installation. You can choose to add Python to your system PATH, which will allow you to run Python from the command line, and you can also choose to install the pip package manager, which will allow you to easily install third-party packages.
4.  Verify the installation: Once the installation is complete, you can verify that Python is installed correctly by opening a command prompt or terminal window and typing python followed by the Enter key. If Python is installed correctly, you should see the Python interpreter open, displaying the version number and other information.

In addition to Python, you will also need a development environment, for example, Visual Studio Code or VSCode. We will be using VSCode throughout this chapter, however, you may choose to use any other development environment like PyCharm or Sublime Text.

A virtual environment is an isolated Python environment that allows you to install packages and dependencies for a specific project without affecting the global Python installation.

To create a virtual environment, follow these steps:

1.  Open the terminal on Mac/Linux or Git Bash on Windows system and create a new project directory. Let us name the project directory as code-examples:

    $ mkdir -p refresher/code-examples

2.  Navigate to the newly created directory:

    $ cd refresher/code-examples

3.  Install the virtualenv package using pip if it is not already installed:

    $ pip install virtualenv

4.  Create a new virtual environment using the following command:

    $ virtualenv venv

5.  For Mac/Linux system, activate the virtual environment using the following command:

    $ source venv/bin/activate

    This will activate the virtual environment and you will see (venv) prefix in your terminal prompt.

6.  For Windows system, activate the virtual environment using the following command:

    $ source venv/Scripts/activate

    This will activate the virtual environment and you will see (venv) prefix in your terminal prompt.

It is recommended to create a virtual environment for each project to avoid dependency conflicts and to keep your system clean.

| TIP: Ensure to keep the virtual environment running and activated to practice the example code that follows. |

[Variables and data types](#contents.xhtml_sc2_25a)

Variables are used to store data in memory. In Python, you do not need to specify the data type of a variable explicitly. Python infers the data type from the value assigned to the variable. For example:

x = 42 # x is an integer

y = 3.14 # y is a float

z = "hello" # z is a string

You can also assign multiple variables in one line:

x, y, z = 1, 2.5, "hello"

Python supports various data types as explained as follows (not an exhaustive list):

*   Numbers: There are three types of numbers in Python: integers, floats, and complex numbers. Integers are whole numbers, floats are numbers with a decimal point, and complex numbers have a real and imaginary part.
*   Strings: Strings are sequences of characters enclosed in quotes (either single or double quotes). Strings are immutable, meaning that you cannot modify them once they are created.
*   Booleans: Booleans are either true or false and are used to represent the truth value of an expression.
*   Lists: Lists are ordered collections of elements. They are mutable, which means that you can modify them.
*   Tuples: Tuples are like lists but are immutable, which means their values cannot be modified during runtime.
*   Sets: Sets are unordered collections of unique elements.
*   Dictionaries: Dictionaries are key-value pairs, where each key is associated with a value.

You can check the data type of a variable using the type() function. For example:

x = 42

print(type(x)) # Output: <class 'int'>

In the context of chaos engineering, variables, and data types can be used to represent and manipulate various system states and behaviors. For example, variables can be used to store the current state of a system, while data types can be used to represent various system metrics and data. Operators and expressions can be used to perform calculations and manipulations on system data, such as calculating error rates, simulating traffic loads, or adjusting system configurations.

[Control structures](#contents.xhtml_sc2_26a)

Control structures are used to control the flow of execution in a program. With control structures, we specify how the program behaves based on certain conditions.

Python provides the following control structures:

*   Conditional statements: Conditional statements are used to execute a block of code only if a certain condition is true. In Python, the if statement is used for this purpose. For example:

    x = 10

    if x > 5:

    print("x is greater than 5")

*   Loops: Loops are used to execute a block of code repeatedly. Python provides two types of loops: for loops and while loops.
    *   for loops: for loops are used to iterate over a sequence of elements. For example:

        fruits = ["apple", "banana", "cherry"]

        for fruit in fruits:

        print(fruit)

    *   while loops: while loops are used to execute a block of code repeatedly until a certain condition is true. For example:

        i = 1

        while i <= 5:

        print(i)

        i += 1

*   Control statements: Control statements are used to change the flow of execution in a program. Python provides the following control statements:
    *   break: The break statement is used to exit a loop prematurely. For example:

        fruits = ["apple", "banana", "cherry"]

        for fruit in fruits:

        if fruit == "banana":

        break

        print(fruit)

    *   continue: The continue statement is used to skip the current iteration of a loop and move on to the next iteration. For example:

        fruits = ["apple", "banana", "cherry"]

        for fruit in fruits:

        if fruit == "banana":

        continue

        print(fruit)

    *   pass: The pass statement is used as a placeholder for code that has not been written yet. For example:

        if x > 5:

        pass # TODO: Write code here

        else:

        print("x is less than or equal to 5")

In the context of chaos engineering, let us say we are testing the resilience of a microservice that communicates with a database. We want to simulate a database failure to see how the microservice handles it. We can use a control structure like an if statement to check if the database is available before sending a request to it. If the database is not available, we can introduce chaos by randomly delaying the response or returning an error code.

Let us look at an example code:

import random, time

def send_request_to_database():

if check_database_availability():

# send request to database

return "Success"

else:

# introduce chaos by randomly delaying response or returning error code

delay = random.randint(1, 5)

time.sleep(delay)

return "Error"

def check_database_availability():

# code to check if database is available

return # return True if available, False if not

In this example, the if statement is used to check if the database is available before sending a request to it. If the database is not available, the code introduces chaos by randomly delaying the response or returning an error code.

[Data structures](#contents.xhtml_sc2_27a)

Data Structures are used to store and organize data in a program and are an essential part of designing a software solution. Data structures primarily operate in the computer’s memory as opposed to databases, which are stored on physical disk drives.

Python provides several built-in data structures, including:

*   Lists: Lists are used to store a collection of elements. They are ordered, changeable, and allow duplicate elements. For example:

    fruits = ["apple", "banana", "cherry"]

    print(fruits)

*   Tuples: Tuples are used to store a collection of elements. They are ordered, unchangeable, and allow duplicate elements. For example:

    fruits = ("apple", "banana", "cherry")

    print(fruits)

*   Sets: Sets are used to store a collection of elements. They are unordered, and unindexed, and do not allow duplicate elements. For example:

    fruits = {"apple", "banana", "cherry"}

    print(fruits)

*   Dictionaries: Dictionaries are used to store key-value pairs. They are unordered, changeable, and do not allow duplicate keys. For example:

    person = {"name": "John", "age": 30, "city": "New York"}

    print(person)

Python also provides several built-in functions and methods to manipulate data structures. For example:

*   len(): The len() function is used to get the number of elements in a data structure. For example:

    fruits = ["apple", "banana", "cherry"]

    print(len(fruits))

*   Indexing and slicing: Indexing and slicing are used to access specific elements or ranges of elements in a data structure. For example:

    fruits = ["apple", "banana", "cherry"]

    print(fruits[0])

    print(fruits[1:3])

*   append(): The append() method is used to add an element to the end of a list. For example:

    fruits = ["apple", "banana", "cherry"]

    fruits.append("orange")

    print(fruits)

*   remove(): The remove() method is used to remove an element from a list. For example:

    fruits = ["apple", "banana", "cherry"]

    fruits.remove("banana")

    print(fruits)

Data structures can be used in a variety of ways in chaos engineering. For example, lists can be used to store and manipulate sets of test cases, while dictionaries can be used to store and retrieve data related to various components of a system. Tuples can be used to store configuration data that should not be modified, and sets can be used to store unique sets of data related to specific scenarios.

[File input and output](#contents.xhtml_sc2_28a)

File input and output are used to read from and write to files in a program. In Python, you can read from and write to text files using the built-in open() function. The open() function takes two arguments: the name of the file to open and the mode in which to open it. There are primarily three modes in which you can open a file:

*   w: Write mode to write to a new or existing file. If the file already exists, it will be truncated.
*   a: Append mode to write to the end of an existing file.
*   r: Read mode to read from an existing file.

For example, to open a file in write mode and write to it, you can use the following code:

with open("file.txt", "w") as file:

file.write("Hello, World!")

To open a file in append mode and write to it, you can use the following code:

with open("file.txt", "a") as file:

file.write("Hello, World!")

To open a file in read mode and read its contents, you would use the following code:

with open("file.txt", "r") as file:

contents = file.read()

print(contents)

In addition to reading and writing text files, Python also provides modules for reading and writing other types of files, such as CSV files and JSON files. For example, to write to a CSV file using the CSV module, you would use the following code:

import csv

with open("file.csv", "w") as file:

writer = csv.writer(file)

writer.writerow(["Name", "Age"])

writer.writerow(["John", 30])

writer.writerow(["Jane", 25])

To read from a CSV file using the csv module, you can use the following code:

import csv

with open("file.csv", "r") as file:

reader = csv.reader(file)

for row in reader:

print(row)

In the context of chaos engineering, let us consider the following example:

import random

# Generate random latency values

latency_values = [random.randint(0, 1000) for _ in range(10)]

# Write the values to a file

with open('latency_results.txt', 'w') as f:

for value in latency_values:

f.write(str(value) + '\n')

In this example, we are generating a list of random latency values and writing them to a file called latency_results.txt. We use the with open() statement to open the file and write the values to it.

Let us consider another example:

import datetime

# Get the current time and date

current_time = datetime.datetime.now()

# Append the time and date to an existing file

with open('output.log', 'a') as f:

f.write('Chaos experiment run at ' + str(current_time) + '\n')

In this example, we are appending the current time and date to an existing log file called output.log. We use the with open() statement with the a (append) mode to open the file and write the data to the end of the file.

[Object oriented programming](#contents.xhtml_sc2_29a)

Object-oriented programming is a programming paradigm that is based on the concept of objects. An object is an instance of a class, which is a blueprint or template for creating objects. In Python, classes are defined using the class keyword.

The following code block is an example of a simple class definition:

class Person:

def __init__(self, name, age):

self.name = name

self.age = age

def say_hello(self):

print("Hello, my name is", self.name, "and I am", self.age, "years old.")

This Person class has two attributes, name and age, and a method called say_hello() that prints a greeting message. The __init__() method is a special method that is called when an object is created and is used to initialize the object's attributes.

To create an object of this class, you can use the following code:

person1 = Person("John", 30)

person1.say_hello()

This will create an object named person1 of the Person class with name attribute set to "John" and age attribute set to 30\. The say_hello() method is then called on the person1 object to print the greeting message.

Object-oriented programming in Python also supports inheritance, polymorphism, and encapsulation are explained as follows:

*   Inheritance: It is the ability of a class to inherit attributes and methods from another class. In Python, you can define a subclass by specifying the parent class in parentheses after the class name. For example:

    class Student(Person):

    def __init__(self, name, age, student_id):

    super().__init__(name, age)

    self.student_id = student_id

    def say_hello(self):

    print("Hello, my name is", self.name, "and I am a student with ID", self.student_id)

    This Student class is a subclass of the Person class and inherits the name and age attributes and the say_hello() method. It also has its own attribute, student_id, and its own implementation of the say_hello() method.

*   Polymorphism: It is the ability of a class to take on multiple forms. In Python, you achieve polymorphism through method overriding and method overloading. Method overriding is when a subclass provides its own implementation of a method that is already defined in its parent class. Method overloading is when a class provides multiple methods with the same name but with different parameters.
*   Encapsulation: It is the practice of hiding the implementation details of a class from the outside world and providing a public interface for interacting with the class. In Python, you achieve encapsulation through naming conventions. By convention, attributes, and methods that are intended to be private are prefixed with an underscore.

In the context of chaos engineering, object-oriented programming can be used to create custom classes and objects to represent the different components of a system and simulate the chaos scenarios. For example, if you are testing a distributed system, you can create a Node class that represents each node in the system and has attributes and methods to simulate the different failure scenarios.

For example, let us create an example Node class:

class Node:

def __init__(self, name, ip_address, status="healthy"):

self.name = name

self.ip_address = ip_address

self.status = status

def simulate_network_failure(self):

self.status = "unreachable"

def simulate_disk_failure(self):

self.status = "disk_failure"

def simulate_cpu_failure(self):

self.status = "cpu_failure"

This Node class has attributes like name, ip_address, and status, and methods like simulate_network_failure(), simulate_disk_failure(), and simulate_cpu_failure() to simulate different types of failures.

Using this Node class, you can create objects to represent the different nodes in your system and simulate the different types of failures to test the resilience of the system. For example:

node1 = Node("Node 1", "192.168.0.1")

node2 = Node("Node 2", "192.168.0.2")

# Simulate network failure on node1

node1.simulate_network_failure()

# Simulate disk failure on node2

node2.simulate_disk_failure()

[Modules and packages](#contents.xhtml_sc2_30a)

Modules and packages allow for code organization and reusability in Python. A module is a file containing Python definitions and statements, while a package is a directory containing multiple modules, as well as other sub-packages.

[Modules](#contents.xhtml_sc3_31a)

To create a module, you can simply create a new file with the .py extension, and define functions, classes, or variables within it.

For example, create a new file named math_functions.py, and define a simple function add as follows:

def add(a, b):

return a + b

To use a module in your Python program, you need to import it. For example, to use the add function from the math_functions module in your program, you can simply import it as follows:

import math_functions

result = math_functions.add(3, 5)

print(result) # Output: 8

Alternatively, you can import only the required functions or variables from the module using the from keyword. For example:

from math_functions import add

result = add(3, 5)

print(result) # Output: 8

[Packages](#contents.xhtml_sc2_32a)

To create a package, you need to create a directory and include one or more modules within it. Additionally, you can include a special file named __init__.py within the package directory, which is executed when the package is imported. This file can contain initialization code or additional import statements.

For example, let us create a directory named my_package, which contains a module named math_functions, as well as an __init__.py file:

my_package/

__init__.py

math_functions.py

The __init__.py file can be empty, or it can contain initialization code, such as importing modules or defining variables that are used across the package.

To use a module from a package, you need to import it using the package name as a prefix. For example:

import my_package.math_functions

result = my_package.math_functions.add(3, 5)

print(result) # Output: 8

Alternatively, you can use the from keyword to import only the required module or function from the package, as follows:

from my_package.math_functions import add

result = add(3, 5)

print(result) # Output: 8

Using packages and modules in this way can help to organize your code and make it more reusable, as well as make it easier to share code with others.

In the context of chaos engineering, you can use modules and packages to organize and reuse code for injecting chaos into a system. For example, you can create a module or a package that contains functions to simulate different types of failures or errors, such as network latency, timeouts, or resource exhaustion.

These functions can be used in different scenarios or experiments to inject specific types of chaos into the system and observe how the system behaves under stress. Additionally, you can use packages or modules to share this code across different teams or projects, making it easier to collaborate and build upon each other's work.

For example, you can create a package named chaos_tools that contains different modules for simulating different types of chaos, such as network failures, CPU spikes, or memory leaks. You can then use these modules to inject chaos into distinct parts of your system, such as a web application, a database, or a messaging system.

The following code block provides an example of how you can use a package to inject network latency into a web application:

| Note: Before you can execute the following code, you need to install the requests library using the pip install requests command. See Third-party libraries for more information. |

import requests

import chaos_tools.network as network

# Simulate network latency for requests to the API endpoint

with network.latency(delay=500, jitter=50):

response = requests.get(‘http://myapi.com/users’)

print(response.json())

In this example, the latency function from the chaos_tools.network module is used as a context manager to wrap a requests.get call, which simulates a delay of 500 milliseconds with a jitter of 50 milliseconds. This can be useful for testing how the web application behaves under slow network conditions, or for testing how it handles retries or timeouts.

[Regular expressions](#contents.xhtml_sc2_33a)

Regular expressions (regex) are a powerful tool for pattern matching and text processing in Python. They allow you to search, extract, and manipulate text based on a specific pattern or set of rules.

Here are the basic elements of regular expressions in Python:

*   Literal characters: These are characters that match themselves in a text string. For example, the regex hello matches the string "hello" in a text.
*   Metacharacters: These are special characters that have a specific meaning in regular expressions. For example, the dot (.) matches any single character, the asterisk * matches zero or more of the previous character or group, and the plus + matches one or more of the previous character or group.
*   Character classes: These are sets of characters that match any one of the characters in the set. For example, the regex [aeiou] matches any vowel in a text.
*   Anchors: These are special characters that match the position of a character in a text. For example, the caret ^ matches the beginning of a text, and the dollar sign $ matches the end of a text.
*   Groups and capturing: These are used to group regular expressions together and capture the matched text. For example, the regex (\d{3})-(\d{2})-(\d{4}) matches a date in the format "123-45-6789", and captures the three groups of digits.

The following code block is an example of using regular expressions in Python to search for a pattern in a string:

import re

text = "The quick brown fox jumps over the lazy dog."

pattern = "fox"

# Search for the pattern in the text

match = re.search(pattern, text)

# Print the matched text and its position

if match:

print(f"Matched '{match.group()}' at position {match.start()}-{match.end()}.")

else:

print("No match found.")

In this example, we import the re module, which provides regular expression support in Python. We define a text string and a pattern to search for and use the search function to find the first occurrence of the pattern in the text. If a match is found, we print the matched text and its position in the text.

In the context of chaos engineering, regular expressions can be a powerful tool for the following use cases:

*   To identify patterns in system logs or events: Suppose you have a log file that contains a series of error messages, and you want to extract the error codes and IP addresses associated with each error. You could use regular expressions to extract this information as follows:

    import re

    # Define a regular expression pattern to match error codes and IP addresses

    pattern = r"Error (\d+): IP address (\d+\.\d+\.\d+\.\d+)"

    # Open the log file and read its contents

    with open("logfile.txt", "r") as f:

    contents = f.read()

    # Use regular expressions to extract error codes and IP addresses from the log file

    matches = re.findall(pattern, contents)

    # Print the extracted information

    for error_code, ip_address in matches:

    print(f"Error {error_code} occurred at IP address {ip_address}")

*   To generate or manipulate data for testing and experimentation: Suppose you want to generate a random email address that meets a specific format, such as "firstname.lastname@domain.com". You could use regular expressions to generate this email address as follows:

    import re

    import random

    import string

    # Define a regular expression pattern to match valid email addresses

    pattern = r”(\w+\.\w+)@(\w+\.\w+)”

    # Generate a random first name and last name

    first_name = ''.join(random.choice(string.ascii_lowercase) for _ in range(8))

    last_name = ''.join(random.choice(string.ascii_lowercase) for _ in range(8))

    # Generate a random domain name

    domain_name = ''.join(random.choice(string.ascii_lowercase) for _ in range(8))

    # Use regular expressions to generate a random email address

    email_address = re.sub(pattern, f"{first_name}.{last_name}@{domain_name}.com", "dummy@dummy.com")

    # Print the generated email address

    print(email_address)

*   To validate data inputs and ensure that they meet specific requirements: Suppose you have a form on your website that asks users to enter their email addresses, and you want to ensure that the email address is valid before submitting the form. You could use regular expressions to validate the email address as follows:

    import re

    # Define a regular expression pattern to match valid email addresses

    pattern = r”^\w+[\w\.-]*@\w+[\w\.-]+\.\w{2,4}$”

    # Ask the user to enter their email address

    email = input("Enter your email address: ")

    # Use regular expressions to validate the email address

    if re.match(pattern, email):

    print("Email address is valid")

    else:

    print("Email address is not valid")

[Standard libraries](#contents.xhtml_sc2_34a)

Python comes with a vast set of standard libraries that provide many useful functionalities. These libraries are included with every Python distribution, making them easily accessible and reliable.

The following are common standard libraries in Python that you can use for chaos experiments:

*   os: The os library can be used to simulate faults in the operating system. For example, you can use the os.kill function to simulate a process crash, or the os.remove function to simulate a file deletion.
*   sys: The sys library can be used to simulate faults in the Python runtime environment. For example, you can use the sys.exit function to simulate a process termination, or the sys.settrace function to simulate a debugging interruption.
*   datetime: The datetime library can be used to simulate time-related faults. For example, you can use the datetime.now function to get the current time, and then manipulate it to simulate a time delay, time skew, or time drift.
*   random: The random library can be used to introduce randomness in the system. For example, you can use the random.choice function to randomly select a process or a service to fail, or the random.shuffle function to randomly reorder the execution of tasks.
*   re: The re library can be used to simulate faults in the input data. For example, you can use regular expressions to inject invalid input data or to filter out valid input data.
*   json: The json library can be used to simulate faults in the communication protocols. For example, you can use the json.dumps function to encode JSON data, and then manipulate it to simulate data corruption, data loss, or data duplication.

The following code shows an example of how you can use the os library to simulate a process crash:

import os

def simulate_process_crash():

pid = os.getpid()

os.kill(pid, 9)

In this example, the os.getpid function is used to get the process ID of the current process and the os.kill function is used to send a signal to the process, causing it to terminate abruptly. You can use this function as part of a chaos experiment to test the resiliency of the system to process failures.

[Third-party libraries](#contents.xhtml_sc2_35a)

In addition to standard libraries, you can also use third-party libraries for chaos experiments. Some of the commonly used third-party libraries are explained as follows:

*   Requests: The Requests library can be used to simulate network-related faults. For example, you can use the requests.get function to send a GET request to a remote service, and then manipulate the response to simulate network errors such as timeouts, connection resets, or server errors.
*   Faker: The Faker library can be used to generate realistic test data. For example, you can use the Faker class to generate fake names, addresses, emails, and other types of data, and then use this data to simulate different scenarios in the system.
*   PyTest: The PyTest library can be used to write and run automated tests. For example, you can use the pytest.raises function to test the behavior of the system when an exception is raised, or the pytest.mark.parametrize a function to test different input combinations.
*   PyYAML: The PyYAML library can be used to read and write YAML files. For example, you can use the yaml.safe_load function to load a YAML configuration file, and then manipulate the values to simulate different system configurations.
*   Pandas: The Pandas library can be used to manipulate and analyze data. For example, you can use the pandas.DataFrame class to create a data frame, and then manipulate the data to simulate different scenarios, such as data corruption, data duplication, or data loss.

To install these libraries, you can use the pip package manager, which is included with Python. For example, to install the Requests library, you can run the following command:

pip install requests

The following example shows how you can use the Requests library to simulate a network timeout:

import requests

def simulate_network_timeout():

url = "https://example.com"

try:

response = requests.get(url, timeout=0.001)

except requests.exceptions.Timeout:

print("Network timeout occurred")

In this example, the requests.get function sends a GET request to a remote service, and the timeout parameter simulates a network timeout.

[Exception handling](#contents.xhtml_sc2_36a)

Error handling is an essential part of any programming language, and Python provides a robust mechanism to handle errors and exceptions. In Python, errors and exceptions are used interchangeably. When an error occurs during the execution of a program, an exception is raised, and the program's execution is terminated.

Python provides a try-except block to handle exceptions. The code that might raise an exception is written inside the try block, and the code that handles the exception is written inside the except block. If an exception is raised in the try block, Python checks the corresponding except block for a matching exception. If a match is found, the code inside the except block is executed.

The syntax for the try-except block is as follows:

try:

# code that might raise an exception

except ExceptionType:

# code that handles the exception

The ExceptionType can be any built-in or user-defined exception class. If you do not specify any exception type in the except block, it will handle all the exceptions. However, it is a good practice to be specific about the type of exceptions you want to handle.

Python provides several built-in exception types such as ValueError, TypeError, IndexError, KeyError, etc. You can also define your custom exception classes by inheriting them from the built-in Exception class.

The following code block demonstrates how to handle the ZeroDivisionError exception:

try:

x = 10 / 0

except ZeroDivisionError:

print("Cannot divide by zero!")

In addition to the try-except block, Python provides a finally block that is executed regardless of whether an exception is raised or not. The code inside the finally block is executed after the try and except blocks, whether an exception is raised or not. The following code demonstrates how to use the final block:

try:

f = open("file.txt", "r")

# code to read the file

except FileNotFoundError:

print("File not found!")

finally:

f.close()

In this example, the code inside the try block attempts to open a file for reading. If the file is not found, a FileNotFoundError exception is raised and caught in the except block. Regardless of whether an exception is raised or not, the code inside the finally block closes the file handle.

Here are some code examples that illustrate how to handle exceptions and errors in the context of chaos engineering:

*   Introducing a random failure:

    import logging

    import random

    def perform_operation():

    if random.random() < 0.5:

    raise Exception("Something went wrong during the operation.")

    else:

    return "Operation completed successfully."

    try:

    result = perform_operation()

    except Exception as e:

    logging.error(f"An error occurred during the operation: {e}")

    # introduce fallback behavior or alternative paths here

    In this example, we use the random module to introduce a random failure during the operation. If the failure occurs, we catch the exception and log the error, allowing us to introduce fallback behavior or alternative paths.

*   Handling network errors:

    import logging

    import requests

    try:

    response = requests.get("http://example.com")

    response.raise_for_status()

    except requests.exceptions.RequestException as e:

    logging.error(f"An error occurred during the network operation: {e}")

    # introduce fallback behavior or alternative paths here

    In this example, we use the requests library to make a network request. If an error occurs during the request, we catch the exception and log the error, allowing us to introduce fallback behavior or alternative paths.

*   Introducing a simulated delay:

    import logging

    import time

    def perform_operation():

    time.sleep(5) # introduce a simulated delay

    return "Operation completed successfully."

    try:

    result = perform_operation()

    except Exception as e:

    logging.error(f"An error occurred during the operation: {e}")

    # introduce fallback behavior or alternative paths here

    In this example, we introduce a simulated delay during the operation using the time module. If an error occurs during the operation, we catch the exception and log the error, allowing us to introduce fallback behavior or alternative paths.

[Debugging techniques](#contents.xhtml_sc2_37a)

Debugging is the process of identifying and resolving bugs or errors in software code. It is an essential part of software development, including chaos engineering. Debugging helps in identifying and resolving issues that may arise during chaos experiments.

In chaos engineering, debugging plays a critical role in identifying and resolving issues related to fault injection and testing. During chaos experiments, you may encounter issues such as code failures, errors, and crashes. Identifying and resolving these issues quickly is essential to ensure that the system remains stable and resilient during and after the experiment.

Some of the commonly used debugging techniques that can be applied in the context of chaos engineering are explained as follows:

*   Print statements: One of the simplest and most effective ways to debug your code is by using print statements. Print statements allow you to output the value of a variable or a specific message at a particular point in the code. By strategically placing print statements in your code, you can get a better understanding of what is happening at each step of the code execution.
*   Logging: Logging is another useful debugging technique that is widely used in software development. Logging allows you to record messages that are generated during the execution of your code. You can use logging to track the execution of your code and identify issues that may occur during chaos experiments.
*   Debugging tools: There are several debugging tools available that can help you identify and resolve issues during chaos experiments. These tools provide advanced debugging features that can help you trace code execution, analyze memory usage, and identify performance issues. Some of the commonly used debugging tools in Python include Python Debugger (pdb), PyCharm Debugger, and VSCode Debugger:
    *   Python Debugger (pdb): pdb is a built-in Python debugger that allows you to debug your code interactively. pdb allows you to set breakpoints, step through code, and examine the state of variables at each step.
    *   PyCharm Debugger: PyCharm is a popular Python IDE that provides a powerful debugging tool. PyCharm Debugger allows you to debug your code using breakpoints, step-by-step execution, and inspection of variables, and objects.
    *   VSCode Debugger: Visual Studio Code (VSCode) is a popular open-source code editor that provides a built-in debugger for Python. VSCode Debugger allows you to set breakpoints, step through code, and examine variables and objects at each step.
*   Interactive debugging: Interactive debugging allows you to step through your code line by line and examine the state of variables and objects at each step. This can be especially useful when debugging complex issues during chaos experiments.

[Conclusion](#contents.xhtml_sc2_38a)

In this chapter, we covered essential aspects of Python required to use it for implementing chaos engineering. We started with an introduction to Python, and how to install and configure it including the virtual environments. We then discussed variables, data types, control structures, data structures, file input and output, object-oriented programming, modules, packages regular expressions, standard libraries, third-party libraries, error handling, and debugging.

Throughout the chapter, we have seen examples of how these concepts can be applied in the context of chaos engineering to write robust and reliable automation scripts. With this refresher, you now have the required knowledge needed to dive deeper into using Python to write complex chaos experiments to make systems more resilient.

In the next chapter, we will discuss implementation journey of chaos experiments.

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 3Implementation Journey of Chaos Experiments](#contents.xhtml_ch03a)

[Introduction](#contents.xhtml_sc2_39a)

In the previous chapters, we learned the principles of chaos engineering and its workflow. In this chapter, let us look at an end-to-end implementation journey of a chaos experiment using an example use case and a sample application. We will use chaos engineering principles and workflow to build this implementation journey. We will also focus on understanding the anatomy of a chaos experiment using sample Python scripts. In addition, we will understand the importance of monitoring and outline some best practices to ensure that chaos experiments become useful tools to improve resilience and business outcomes.

[Structure](#contents.xhtml_sc2_40a)

In this chapter, we will cover the following topics:

*   Use case and the sample application
*   Implementation journey
*   Anatomy of chaos experiments
*   Best practices

[Objectives](#contents.xhtml_sc2_41a)

By the end of this chapter, you will have a ready-to-use reference to implement a chaos experiment. Additionally, you will learn the anatomy of a chaos experiment, which will be useful for you to build your experiments.

[Use case and the sample application](#contents.xhtml_sc2_42a)

The implementation journey of chaos experiments is built around the chaos engineering principles and workflow discussed in the previous chapters. We must consider a use case and sample application to put things into perspective. Let us consider an e-commerce application that is built using a microservices architecture. Let us say the system comprises multiple microservices such as authentication, product catalog, shopping cart, payment gateway, and order management. Each microservice is hosted on a separate server and communicates with other microservices via APIs.

Let us use Python and its Flask web framework to build one microservice, say a product catalog, for this e-commerce application. Refer to the following steps:

| NOTE: We will use Visual Studio Code editor (VS Code) to work with the code examples in this chapter. All commands will run in the VS Code terminal window unless stated otherwise. You can download the VS Code editor from their official website ([https://code.visualstudio.com/](https://code.visualstudio.com/)). |

1.  To create a virtual environment for this chapter, follow these steps:

    1.  Open VS Code editor.
    2.  Open a Terminal window in VS Code by clicking Terminal | New Terminal.
    3.  Select a profile using the + sign at the top right corner of the Terminal window. Select Git Bash for Windows systems or Terminal for Mac or Linux systems. If you do not see Git Bash as an option on your Windows system, download it from Git’s official website ([https://git-scm.com/download/win](https://git-scm.com/download/win)) and follow this step again.
    4.  Create a new directory structure to work with code examples in this chapter:

        $ mkdir -p chaos-journey/code-examples

    5.  Navigate to the newly created directory:

        $ cd chaos-journey/code-examples

    6.  Install the virtualenv package using pip if it is not already installed:

        $ pip install virtualenv

    7.  Create a new virtual environment using the following command:

        $ virtualenv venv

    8.  For Mac or Linux systems, activate the virtual environment using the following command:

        $ source venv/bin/activate

        This will activate the virtual environment, and you will see the (venv) prefix in your terminal prompt:

    9.  For Windows systems, activate the virtual environment using the following command:

        $ source venv/Scripts/activate

    This will activate the virtual environment, and you will see the (venv) prefix in the terminal prompt.

2.  Install the dependencies and required libraries using the following command:

    $ pip install flask

    Flask is a popular Python web framework used for developing web applications.

3.  Create a new file named app-ecommerce.py in the VS Code editor and add the following code:

    from flask import Flask, jsonify

    app = Flask(__name__)

    @app.route('/products')

    def get_products():

    products = [

    {

    'name': 'Product 1',

    'price': 10.0

    },

    {

    'name': 'Product 2',

    'price': 20.0

    },

    {

    'name': 'Product 3',

    'price': 30.0

    }

    ]

    return jsonify(products)

    if __name__ == '__main__':

    app.run(debug=True)

    The preceding code defines a Flask application with a single endpoint (/products) that returns a list of products.

4.  Run the application by using the following command:

    $ py app-ecommerce.py

5.  Ensure the application is running by opening [http://localhost:5000/products](http://localhost:5000/products) in a web browser. You should see the product listing in a JSON format.

    The reason for using port 5000 is that it is a commonly used port for running web applications on the Flask web framework. The default port the Flask development server uses is 5000 when developing a Flask application. It is important to note that in a real-world scenario, it would be best to use the actual endpoint of the microservice that is exposed to users rather than assuming a specific port. This would ensure that the chaos experiment accurately simulates real-world traffic and provides insights into the system's resilience under actual usage conditions. On cloud and distributed systems, this endpoint can essentially be an endpoint to a specific server or cluster in a specific geographic region or zone.

Now we want to run chaos experiments on this application to identify scenarios where this application can fail. We then want to use that knowledge and improve application’s overall resilience. The chaos experiment aims to test the system's resilience when the product catalog microservice experiences some chaos, let us say, a sudden increase in traffic. We want to identify how the application responds to the increased traffic and whether it can handle the traffic spike without affecting the overall performance.

[Implementation journey](#contents.xhtml_sc2_43a)

The implementation journey of a chaos experiment is a process aspect of chaos engineering and starts with setting the context for the experiment, followed by the chaos engineering workflow, and finally, the optimization of monitoring capabilities. Refer to [Figure 3.1](#ch03.xhtml_fig3-1).

![](images/Figure_3.1.png)

Figure 3.1: Chaos Implementation Journey

Let us understand each step in detail:

1.  Set the context: Before implementing chaos engineering in a production environment, it is important to identify a clear business use case that identifies the fault injection technique, justifies the risks and potential impacts on users, the business, data privacy and security, regulatory compliance, and legal considerations. In other words, set the overall context for the chaos experiment. For example, fault injection may involve manipulating data or network traffic, potentially exposing sensitive data, or creating security vulnerabilities. From the regulatory compliance perspective, chaos experiments may need to comply with industry-specific regulations or data protection laws. Lastly, from the legal perspective, chaos experiments may involve legal implications, such as liability for damages caused by the experiments. It is important to remember that all these perspectives may or may not apply to all industries. However, highly regulated industries such as banking, finance, and healthcare are more viable and apt to consider data security, regulatory, and legal perspectives.

    For the e-commerce use case being considered in this chapter, let us assume that the context is to ensure the availability of the application during the holiday season as a greater number of users will likely access the application leading to a resource crunch on the network and server bandwidths.

2.  Follow the chaos engineering workflow:
    1.  Define a measurable steady state (A): The steady state of the e-commerce application for this use case can be defined as the product catalog microservice responding within the expected response time. We can refer to the microservice’s past performance and historical data to determine the expected response time. In the absence of past data, we can use performance benchmarking tools, such as JMeter, to generate data about the typical response time of the microservice.

        For this use case, let us assume the expected response time to be less than 2.5 seconds. This can also be considered as a hypothesis for the chaos experiment.

    2.  Formulate potential failure scenarios (B): Based on the steady state, we can formulate potential failure scenarios that could occur, such as the sudden increase in traffic to the product catalog microservice, a database failure, or a network outage. All these potential failures can negatively impact the microservice’s response time. Let us say the potential failure scenario for this use case is a spike of 1000+ concurrent connections.
    3.  Hypothesize A against B: Considering the steady state, as response time of less than 2.5 seconds, let us hypothesize that the steady state will hold true against the potential failure scenario of 1000+ concurrent requests.
    4.  Design the chaos experiment: For the chaos experiment, we will design an experiment to simulate the sudden increase in traffic to the product catalog microservice. We will write a Python script to simulate the increased traffic with more than 1000 concurrent requests. We can design multiple experiments. For example, we can also design an experiment to simulate a network outage.
    5.  Execute the chaos experiment: We will run the Flask application and the Python script simultaneously to simulate the increased traffic to the product catalog microservice. We will monitor the response time and performance of the system during the chaos experiment.
    6.  Analyze results and identify issues: We will analyze the results of the chaos experiment to identify any weaknesses or vulnerabilities in how the system responds during the induced failures. We will analyze the results using tools such as logs and performance metrics.
    7.  Remediate the identified issues: Based on the results, we will remediate any issues found during the chaos experiment. For example, we may optimize the database queries or add caching mechanisms to handle high-traffic situations. We may also plan high-value optimizations, such as auto-scaling using Kubernetes or auto-scaling load balancer services from prominent cloud providers.
3.  Optimize monitoring: Based on the outcome of chaos experiments, we can optimize monitoring by adjusting the Service Level Objectives (SLOs) and Service Level Agreements (SLAs). For example, if the experiment reveals that the network bandwidth is prone to choke under high traffic conditions or the system becomes unstable, we may adjust the SLOs and SLAs to reflect this increased risk. Alternatively, if the experiment shows that network bandwidth is highly resilient and performs well under high load, we may raise the SLOs and SLAs to reflect this improved performance.

    We should use real-time and historical data to optimize monitoring effectively to gain a holistic view of system performance. This may include monitoring key metrics such as latency, error rates, throughput, user behavior, and system logs. Additionally, we should have clear processes for analyzing and interpreting monitoring data and adjusting SLOs and SLAs based on this data. By continually monitoring and adjusting SLOs and SLAs based on the outcomes of chaos experiments, we can ensure that we deliver reliable and high-performing services to our users.

[Anatomy of chaos experiments](#contents.xhtml_sc2_44a)

The two most important aspects of every chaos experiment are fault injection techniques and fault tolerance patterns. Let us understand these techniques and patterns with some examples.

[Fault injection techniques](#contents.xhtml_sc3_45a)

Fault injection techniques refer to how a disruption is introduced to a working system to test its resilience. In chaos engineering, we employ several types of fault injection techniques as explained below:

*   Latency injection: Simulates delays in network configuration or service response times. For example, Netflix’s chaos monkey and latency monkey introduce artificial network delays in their streaming service to validate that user playback remains uninterrupted.
*   Network traffic injection: Generates high amounts of network traffic targeting a specific endpoint or URL to check if the system can handle traffic spikes. For example, you can simulate high traffic to a web application, possibly from different geographies, and test if the application continues to operate normally.
*   Resource exhaustion/CPU contention: Tests system’s behavior when its critical resource like CPU, memory, disk etc. are saturated. For example, you can run CPU and memory starvation tests on Kubernetes clusters to ensure pods properly scale up or migrate to healthy nodes during heavy workloads.
*   Dependency failure injection: Simulates failure of critical services or APIs that the system depends on. For example, cloud providers tests dependency failure scenarios to verify that fallback mechanisms and redundancy protocols handle failures gracefully.
*   Network partitioning: Introduces network isolation or connectivity loss between services. For example, several cloud providers use network partitioning tests to ensure their regional failover strategies work as expected during an outage in one availability zone.
*   Disk I/O or storage issues: Simulates scenarios like disk corruption, out-of-storage conditions, or high disk I/O latency. For example, you can apply disk I/O throttling tests to evaluate how VMs recover or degrade during storage stress.
*   Random process termination: Terminates random processes or services to assess the impact on overall system functionality. For example, chaos monkey can kill random instances in a production environment to validate if auto-scaling and load-balancing mechanisms keep the system stable.
*   Data corruption tests: Injects corrupt or invalid data into the system to evaluate error-handling mechanisms. For example, several banking and financial institutions use this technique to ensure that invalid transactions are flagged and do not propagate through their banking systems.

[Fault tolerance patterns](#contents.xhtml_sc3_46a)

Fault tolerance patterns refer to how a system is designed to respond to a failure scenario. It is important to configure the system with relevant fault tolerance patterns so that a failure in one component or microservice does not cascade to a full system failure. Fault tolerance patterns are useful to remediate the issues identified by chaos experiments.

The following are some of the most common fault tolerance patterns:

*   Retry pattern: Automatically retries failed operations, especially useful for transient issues like timeouts or connectivity glitches. For example, several payment gateway companies employ a retry mechanism for API calls to handle transient network failures without affecting transaction outcomes.
*   Circuit breaker pattern: Temporarily halts repeated attempts to contact a failing service, avoiding cascading failures and resource wastage. For example, several retail platforms use circuit breakers to prevent overloaded services from impacting other components, ensuring order processing continues during high traffic.
*   Graceful degradation: Prioritizes critical system functionalities by disabling non-essential features during failures or resource constraints. For example, several e-commerce platforms disable recommendations and dynamic banners in case of resource constraints during peak sales but keep the checkout process operational.
*   Fallback mechanism: Provides an alternate service or static response when a primary service is unavailable. For example, several streaming platforms’ video recommendations fall back to displaying default popular titles when personalized recommendations are unavailable.
*   Load balancing and auto-scaling: Distributes traffic across multiple instances and scales up resources dynamically to prevent overload. For example, several tech giants rely on load balancers to handle billions of requests, scaling infrastructure to ensure query latency stays low even during traffic spikes.
*   Data replication and sharding: Maintains multiple replicas of critical data or shards datasets across regions to ensure availability and fault tolerance. For example, MongoDB replicas allow organizations to maintain read/write availability even when a primary database node fails.
*   Timeouts and deadlines: Sets limits on how long a system waits for a response before aborting a task. For example, several messaging platforms employ timeouts in their API calls to prevent long-running requests from stalling on the messaging platform.
*   Bulkhead pattern: Isolates system components into separate pools, preventing failures in one area from cascading into others. For example, a shipping service might isolate order management and tracking services into separate bulkheads to ensure one’s failure does not affect the other.

Let us now design and execute a chaos experiment. We need to ensure that the scripts have some basic monitoring setup. It is required because, in the absence of monitoring, how else we can identify and analyze the impact of chaos experiments.

Monitoring has an interesting role to play in chaos engineering. The reason is that monitoring is the basis to evaluate the impact of chaos experiments, but it can also be an area that can hugely benefit from chaos engineering. When we identify the hypothesis and the steady state, we must also identify the relevant monitoring to monitor the steady state and validate or invalidate the hypothesis. So, if the monitoring for that steady state or hypothesis does not exist, we must implement that monitoring first. Hence, the monitoring stack will improve with another use case directly correlating to the business.

Refer to the following steps to create a Python script to simulate an increase in traffic by sending multiple HTTP requests in parallel to the endpoint of the product microservice:

| Note: Remember to check this book’s GitHub repository for the latest code and instructions. |

1.  Install the dependencies and required libraries using the following command:

    $ pip install requests

    Each of the imported libraries is for a specific purpose, described in the next step.

2.  Create a new file named traffic-spike.py in the VS Code editor and add the following code:

    import requests

    import threading

    import logging

    import time

    def send_request():

    url = 'http://localhost:5000/products'

    start_time = time.time() # Capture the start time

    response = requests.get(url)

    end_time = time.time() # Capture the end time

    elapsed_time = end_time - start_time # Calculate the elapsed time

    logging.info(f'Response: {response.status_code}, Elapsed Time: {elapsed_time:.2f} seconds')

    if __name__ == '__main__':

    # Basic logging configuration

    logging.basicConfig(filename='traffic.log', level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')

    # Simulate traffic by sending multiple requests in parallel

    for i in range(500):

    t = threading.Thread(target=send_request)

    t.start()

    The requests library is required to generate HTTP requests and parse the responses, whereas the threading library is required to generate concurrent requests to the e-commerce application. We use the logging library to record the logs and other relevant metadata while the application runs. With the logging library, we can also format the logs and decide where to store the generated logs. The time library is required for time functions, which are useful to capture time, for example, when the request is initiated and when the response is returned.

    The send_request function defines a URL where the generated request will be sent. In cloud and distributed systems production environments, the url can be changed to point to a specific geographical region, zone, server, or cluster to minimize the blast radius. Minimizing the blast radius is one of the principles of chaos engineering discussed in [Chapter 2](#ch02.xhtml), Success of Chaos Engineering.

    We use time.time() function to calculate the elapsed time, which represents the response time of an HTTP request to the endpoint of the product catalog microservice. We calculate the response time by subtracting the start time (when the request is sent) from the end time (when the response is received).

    We then use the logging.info() function to create an informational log entry that captures the HTTP response code and the calculated elapsed (response) time for each generated HTTP request.

    The if __name__ == '__main__' construct ensures that the script is run only when it is called directly, not as part of import in another Python program. The logging.basicConfig() function sets up the basic monitoring configuration with the log filename as traffic.log, the level of logging as informational and above, and the format of the log entries.

    Then we use the threading library to generate a thread of concurrent requests using a for loop. The loop is configured to run 10 times. However, you can change that number to generate howsoever number of requests you want to generate in parallel. With each iteration of the loop, a new thread is created with the threading.Thread() function and the send_request function as the target. The t.start() function starts the thread.

3.  Ensure the e-commerce application runs before executing the traffic-spike.py script we just developed. To ensure the application is running, open [http://localhost:5000/products](http://localhost:5000/products) in a web browser. You should see the product listing in JSON format. If you do not, run the following command in the Terminal window of VS Code to run the application:

    $ py app-ecommerce.py

    If you open [http://localhost:5000/products](http://localhost:5000/products) in a web browser now, you will see the product listing in a JSON format.

4.  Run the traffic-spike.py script to initiate the chaos experiment. To do that, hover over to the + sign at the top right corner of the Terminal window in VS Code and click the drop-down arrow to create a new terminal window. Select Git Bash for Windows systems or Terminal for Mac/Linux systems. In the new terminal window, run the following command:

    $ py traffic-spike.py

    The script will create the log file, traffic.log, in the current directory.

5.  Interpret and analyze results by opening the traffic.log file. A sample of the log file is given below:

    2024-10-13 14:07:53,462 - INFO - Response: 200, Elapsed Time: 2.05 seconds

    2024-10-13 14:07:53,464 - INFO - Response: 200, Elapsed Time: 2.05 seconds

    2024-10-13 14:07:53,467 - INFO - Response: 200, Elapsed Time: 2.05 seconds

    2024-10-13 14:07:53,475 - INFO - Response: 200, Elapsed Time: 2.06 seconds

    2024-10-13 14:07:53,476 - INFO - Response: 200, Elapsed Time: 2.06 seconds

    …

    …

    …

    2024-10-13 14:07:56,536 - INFO - Response: 200, Elapsed Time: 3.64 seconds

    2024-10-13 14:07:56,540 - INFO - Response: 200, Elapsed Time: 3.64 seconds

    2024-10-13 14:07:56,542 - INFO - Response: 200, Elapsed Time: 3.65 seconds

    2024-10-13 14:07:56,545 - INFO - Response: 200, Elapsed Time: 3.64 seconds

    2024-10-13 14:07:56,547 - INFO - Response: 200, Elapsed Time: 3.64 seconds

    As evident from the log file, the response time increased to 3.65 seconds from the initial 2.05 seconds, which means a spike of 1.6 seconds (1600ms). The expected response time per the hypothesis is a maximum of 2.5 seconds.

    So, the interpretation of this chaos experiment disapproved the hypothesis that the response time will stay under 2.5 seconds for up to 1000 concurrent requests. That implies action for remediation.

6.  Remediate the high response time by determining the most appropriate action plan based on the use case. For example, actions to remediate the failed hypothesis in production environments running on the cloud and distributed systems will vary based on several factors, such as a content delivery network in use, load balancers in use, and allocated network bandwidth. The capability to auto-scale the infrastructure or divert the traffic to another region or cluster based on certain thresholds, like the number of requests, is an essential consideration for successful chaos engineering.
7.  Repeat the process by designing and executing other chaos experiments like introducing a network glitch. For example, use the following code to simulate a network glitch:

    import requests

    import threading

    import logging

    import time

    def send_request():

    url = 'http://localhost:5000/products'

    start_time = time.time() # Capture the start time

    try:

    # Simulate network glitch by introducing a delay of 5 seconds

    time.sleep(5)

    response = requests.get(url)

    end_time = time.time() # Capture the end time

    elapsed_time = end_time - start_time # Calculate the elapsed time

    logging.info(f'Response: {response.status_code}, Elapsed Time: {elapsed_time:.2f} seconds')

    except requests.exceptions.RequestException as e:

    logging.error(f'Request failed: {str(e)}')

    if __name__ == '__main__':

    # Basic logging configuration

    logging.basicConfig(filename='traffic.log', level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')

    # Simulate traffic by sending multiple requests in parallel

    for i in range(1000):

    t = threading.Thread(target=send_request)

    t.start()

    In this script, we use a time.sleep(5) function after the request is made. This simulates a network glitch where the response from the server is delayed by 5 seconds. We can change the sleep time or use a random delay to simulate higher or lower levels of network glitches. We can then analyze the logs against the hypothesis and plan the remediation steps.

We configured only the basic monitoring using the built-in Python libraries in these experiments. However, in the real world, where we work with large and complex applications at scale, we use separate monitoring tools and platforms, such as Prometheus, Grafana, New Relic, ELK, Dynatrace, Datadog, etc. All such platforms allow collection, aggregation, and analysis at scale with millions of log entries. The built-in logging libraries can be configured to send the captured data to these monitoring platforms, which can then be aggregated with other data to derive meaningful insights.

[Best practices](#contents.xhtml_sc2_47a)

Chaos engineering does not end with designing and executing chaos experiments. In fact, by analyzing data generated by chaos experiments, we better understand how applications and systems will behave under chaotic conditions and what actions we can undertake to improve their resilience.

Following are the top three best practices you can consider while designing and executing the chaos experiments:

*   Build relevant monitoring: Implement relevant monitoring and observability platforms to monitor and impact chaos experiments and capture key metrics such as response times (latency), error rates, traffic, and saturation of system resources.
*   Document the observations: Using a dedicated wiki system that has documentation of chaos experiments, including their design, execution, data analysis, remediation steps, etc., is extremely useful. It promotes the culture of chaos engineering and helps share knowledge across teams and organizations.
*   Develop and execute an action plan to improve resilience: Just the execution of chaos experiments will not improve resilience. Improving resilience will require implementing the action items derived as part of planning remediation. It may require feeding the action items into the product backlog and working with the product management and development teams to ensure that the derived action items are implemented as part of the product roadmap and infrastructure engineering.

[Conclusion](#contents.xhtml_sc2_48a)

This chapter explored the implementation journey of chaos experiments, a crucial aspect of building more resilient systems. We embraced chaos engineering principles and workflow to build the implementation journey with an e-commerce application as an example use case.

We then explored the anatomy of chaos experiments with Python scripts. We covered fault injection techniques and fault tolerance patterns. We also covered how we can interpret the results of chaos experiments by analyzing key metrics, observing system behavior, and comparing it against the hypothesis. We also emphasized the importance of monitoring and what technical aspects will change while implementing this journey in real production environments running on the cloud and distributed systems.

The next chapter will explore Python toolkits for implementing chaos engineering.

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 4Up and Running with Python Chaos Toolkit](#contents.xhtml_ch04a)

[Introduction](#contents.xhtml_ch4sc1a)

In the previous chapters, we learned the implementation journey and anatomy of chaos experiments using custom Python scripts. In this chapter, we introduce the Python toolkits, specifically the Chaos Toolkit, that enable a more reusable, automated, and scalable approach for running chaos experiments.

[Structure](#contents.xhtml_sc2_49a)

In this chapter, we will cover the following topics:

*   Chaos Toolkit in Python
*   Chaos Toolkit in other languages
*   Cloud-native Chaos Toolkits

[Objectives](#contents.xhtml_sc2_50a)

By the end of this chapter, you will know how to download, configure, and use the Chaos Toolkit ([https://chaostoolkit.org](https://chaostoolkit.org)) to run chaos experiments on web-based applications.

[Chaos toolkit in Python](#contents.xhtml_sc2_51a)

The Chaos Toolkit is an open-source toolkit written in Python that provides a more integrated, standardized, and scalable approach to writing chaos experiments, as explained in the following paragraphs:

*   Integrated: The Chaos Toolkit follows a declarative approach to defining chaos experiments. With a declarative approach, you write either a JSON or YAML configuration file for chaos experiments, which is similar to creating configuration files for application and infrastructure provisioning, deployment, and management. A sample boilerplate chaos experiment configuration file in the JSON format looks like the following:

    {

    "title": "Chaos Experiment",

    "description": "This is an example chaos experiment configuration.",

    "tags": [],

    "steady-state-hypothesis": {

    "title": "Steady State Hypothesis",

    "probes": []

    },

    "method": [],

    "rollbacks": []

    }

    A declarative approach for writing chaos experiments means you can integrate chaos experiments as part of the application or infrastructure source code and maintain the experiments’ version history as well. Moreover, a declarative approach enables more reusability and automation.

*   Standardized: The Chaos Toolkit provides a structured workflow using Open API and CLI interfaces. That means you can write chaos experiments that follow a standard approach across teams and the organization.
*   Scalable: Being open-sourced, the functionality of the Chaos Toolkit can be easily extended with extensions and add-ons. For example, you can use extensions for public cloud providers like AWS, monitoring and logging platforms like OpenTelemetry, and notification platforms like Slack.

[Figure 4.1](#ch04.xhtml_fig4-1) explains a typical workflow of how you would create a chaos experiment with the Chaos Toolkit:

![](images/Figure_4.1.png)

Figure 4.1: A typical workflow of Chaos Toolkit

You can approach writing chaos experiments in two ways. The quickest way is to create an experiment file and declare the required elements, like probes in the steady state hypothesis block and action in the method block. The probes in the steady state hypothesis block help to define what the steady state is. The action in the method block defines the chaos that you want to create, e.g., shutting down a service or terminating an instance. Once the experiment file is ready, simply run it and analyze the output. You can analyze the output directly in the command prompt or refer to another file, journal.json, that the Chaos Toolkit creates automatically.

When you use the Chaos Toolkit with extensions, for example, extension for Kubernetes workloads, you first want to find out what components you can target for the Kubernetes environment and what kind of probes you can use. That is where the Discover phase comes in. You can use the chaos discover command to discover the potential targets and probes for the environment. Once you have discovered the potential targets and probes, you can move the Init phase that allows you to bootstrap the experiment file (and other required files) by using the chaos init command.

In this chapter, we will not use the discover and init commands. We will use these commands in the later chapters where we use Chaos Toolkit for the Kubernetes workloads.

| Note: Refer to the Chaos Toolkit documentation at their official website, [https://chaostoolkit.org](https://chaostoolkit.org) for the latest instructions on how to install Chaos Toolkit. |

Let us now install and configure the Chaos Toolkit. We will be using the VS Code and Chaos Toolkit’s CLI interface. All commands will run in the VS Code terminal window unless stated otherwise. You can download the VS Code editor from their official website ([https://code.visualstudio.com/](https://code.visualstudio.com/)):

1.  To create a virtual environment for this chapter, refer to the following steps:
    1.  Open VS Code editor.
    2.  Open a Terminal window in VS Code by clicking Terminal | New Terminal.
    3.  Select a profile using the + sign at the top right corner of the Terminal window. Select Git Bash for Windows systems or Terminal for Mac or Linux systems. If you do not see Git Bash as an option on your Windows system, download it from Git’s official website ([https://git-scm.com/download/win](https://git-scm.com/download/win)) and follow this step again.
    4.  Create a new directory structure to work with code examples in this chapter:

        $ mkdir -p chaos-toolkit/code-examples

    5.  Navigate to the newly created directory:

        $ cd chaos-toolkit/code-examples

    6.  Install the virtualenv package using pip if it is not already installed:

        $ pip install virtualenv

    7.  Create a new virtual environment using the following command:

        $ virtualenv venv

    8.  For Mac or Linux systems, activate the virtual environment using the following command:

        $ source venv/bin/activate

        This will activate the virtual environment, and you will see (venv) prefix in your terminal prompt.

    9.  For Windows systems, activate the virtual environment using the following command:

        $ source venv/Scripts/activate

        This will activate the virtual environment and you will see (venv) prefix in the terminal prompt.

1.  Install the Chaos Toolkit using the following command:

    $ pip install -U chaostoolkit

2.  Verify if the Chaos Toolkit installation is successful using the following command:

    $ chaos info core

    If the chaos info command displays CLI and Core library versions, shown as follows, then the Chaos Toolkit installation is successful:

    $ chaos info core

    NAME VERSION

    CLI 1.19.0

    Core library 1.43.2

Having installed and configured the Chaos Toolkit, let us now create some chaos experiments with it. Since chaos engineering is more apt for complex environments running on cloud and distributed systems, we will add some more complexity to the e-commerce Flask application that we created in [Chapter 3](#ch03.xhtml), Implementation Journey of Chaos Experiments. We will add an API gateway that will act as an interface between the front-end web UI and the backend database that contains the product listings. However, to keep things simple and avoid too much complexity for this setup, we will use a YAML file in place of the database. You can find more information about YAML at [https://yaml.org/](https://yaml.org/).

[Figure 4.2](#ch04.xhtml_fig4-2) depicts the application architecture:

![](images/Figure_4.2.png)

Figure 4.2: Application Architecture for the Sample Application

Follow these steps to setup the application:

| Note: Remember to check this book’s GitHub repository for the latest code and instructions. |

1.  Ensure that you are in the code-examples directory for this chapter:

    $ cd chaos-toolkit/code-examples

2.  Ensure that the new virtual environment you created for this chapter is activated:
    1.  For Mac or Linux systems, activate the virtual environment using the following command:

        $ source venv/bin/activate

    2.  For Windows systems, activate the virtual environment using the following command:

        $ source venv\Scripts\activate

3.  Create a new file named, front-end.py in the VS Code editor and add the following code:

    from flask import Flask, jsonify, abort

    import requests

    app = Flask(__name__)

    API_GATEWAY_URL = 'http://localhost:8000'

    @app.route('/products')

    def get_products():

    response = requests.get(API_GATEWAY_URL)

    if response.status_code == 200:

    products = response.json()

    return jsonify(products)

    else:

    abort(500, 'Product listing not found!')

    if __name__ == '__main__':

    app.run(port=5000, debug=True)

    The preceding code defines a front-end application with a single endpoint (/products) that in turn points to an API gateway URL to get the product listing. If the response from the API gateway is successful (HTTP 200 OK), the list of products is displayed. If the response from the API gateway is not HTTP 200, then the application aborts with an Internal Server error (HTTP 500). Other HTTP response codes like 300s and 404 can also be considered as successful in some cases. However, in this example, we will consider only HTTP 200 as a successful response. For more information, refer to RFC 9110 ([https://www.rfc-editor.org/rfc/rfc9110.html#name-status-codes](https://www.rfc-editor.org/rfc/rfc9110.html#name-status-codes)).

    It is worth noting that the front-end application is configured to run at port 5000.

4.  Create another file named, api-gateway.py in the VS Code editor and add the following code to create an API gateway:

    from flask import Flask, jsonify

    import yaml, os

    app = Flask(__name__)

    @app.route('/')

    def get_products():

    filename = 'products.yaml'

    if os.path.exists(filename):

    with open(filename, 'r') as file:

    products = yaml.safe_load(file)

    return jsonify(products)

    else:

    return "Product listing not found!", 500

    if __name__ == '__main__':

    app.run(port=8000, debug=True)

    The preceding code defines an API gateway application that is configured to run at port 8000\. The application reads the product information from a YAML file and populates the product list. If the file is not found, the application returns an error message with an HTTP code of 500 (Internal server error).

5.  Start both the applications, but in their own individual terminal windows:
    1.  In the current terminal window, start the front-end application by using the following command:

        $ py front-end.py

    2.  Open a new terminal window and start the API gateway application by using the following command:

        $ py api-gateway.py

        You can open a new Terminal window in VS Code by clicking Terminal | New Terminal. Select a profile using the + sign at the top right corner of the Terminal window. Select Git Bash for Windows systems or Terminal for Mac or Linux systems.

6.  Ensure the application is running by opening [http://localhost:5000/products](http://localhost:5000/products) in a web browser. You should see the products listing in a JSON format. However, recall that the product listing is provided by the API gateway (running at port 8000) through a locally stored YAML file. The front-end application is simply getting the product information from the API gateway and displaying that information.
7.  Keep both the terminals open and applications running.

Now, let us create a chaos experiment using the Chaos Toolkit. Follow these steps:

1.  Create a new file named experiment.json in the VS Code editor and add the following code:

    {

    "title": "Chaos Toolkit Experiment",

    "description": "This experiment simulates unavailability of the Products database",

    "tags": [],

    "steady-state-hypothesis": {

    "title": "App continues to list products even if the database is unavailable",

    "probes": [

    {

    "type": "probe",

    "name": "availability",

    "tolerance": 200,

    "provider": {

    "type": "http",

    "timeout": 3,

    "verify_tls": false,

    "url": "http://localhost:5000/products"

    }

    }

    ]

    },

    "method": [

    {

    "type": "action",

    "name": "kill_db",

    "provider": {

    "type": "process",

    "path": "mv",

    "arguments": "products.yaml new-products.yaml"

    }

    }

    ],

    "rollbacks": [

    {

    "type": "action",

    "name": "restore_db",

    "provider": {

    "type": "process",

    "path": "mv",

    "arguments": "new-products.yaml products.yaml"

    }

    }

    ]

    }

    The Chaos Toolkit allows defining chaos experiments in a descriptive way using either JSON or YAML formats. In this step, we define a chaos experiment in the JSON format with a hypothesis that the application will continue to list products even if the product database file is unavailable. In a distributed production environment, managed by DevOps and SRE practices, it is common for applications to reroute traffic to other instances of databases when one instance goes down or becomes unreachable. In such scenarios, it is extremely useful to validate this hypothesis by intentionally taking down one or more database instances. Even though, in this specific example, we have only one instance of the database, it is worth understanding how Chaos Toolkit can be configured to run such experiments. In the later chapters of this book, we will run experiments with the Kubernetes cluster, where we will deploy multiple instances of the application and the database.

    Let us now understand the different components of this declarative chaos experiment file. It defines the steady-state hypothesis, the actions to be taken during the experiment, and the rollbacks to restore the system after the experiment:

    *   title: The title of the experiment, which gives a brief description of what the experiment is about.
    *   description: A more detailed description of the experiment, explaining its purpose and what it aims to simulate or achieve.
    *   tags: Optional tags to categorize or label the experiment for better organization or filtering.
    *   steady-state-hypothesis: This section defines the expected steady state of the system under normal conditions. It specifies a title for the hypothesis and contains one or more probes:
        *   probes: Probes are used to gather data or metrics from the system to determine if it is in the expected steady state. In this example, there is a single probe of type probe  named  availability  that checks the availability of the front-end application using a URL.
        *   type: Specifies the type of probe, which in this case is  probe.
        *   name: A unique name for the probe to identify it within the experiment.
        *   tolerance: The acceptable tolerance value for the probe's result. In this case, it is set to 200, indicating that the probe's result should return 200 as the HTTP status code.
        *   provider: Specifies the provider of the probe:
            *   type: The type of provider, which is http for an HTTP-based probe.
            *   timeout: The timeout value in seconds for the HTTP request.
            *   verify_tls: A Boolean flag indicating whether to verify TLS/SSL certificates. In this example, it is set to false because we have not installed any SSL certificates for the sample application.
            *   url: The URL to probe like  http://localhost:5000/products.
    *   method: This section defines the actions to be taken during the experiment:
        *   type: Specifies the type of action, which in this case is  action.
        *   name: A unique name for the action to identify it within the experiment.
        *   provider: Specifies the provider of the action:
            *   type: The type of provider, which is  process  for a process-based action. In other words, use this to run shell commands.
            *   path: The path or command to execute as part of the action. In this example, it is the  mv  command that can be executed within the Git Bash  prompt.
            *   arguments: The arguments or parameters to be passed to the command. In this example, it renames the file  products.yaml  to  new-products.yaml, simulating the unavailability of the original file (acting as the product database).
    *   rollbacks: This section defines the actions to be taken to rollback or restore the system to its initial state after the experiment:
        *   type: Specifies the type of action, which in this case is  action.
        *   name: A unique name for the action to identify it within the experiment.
        *   provider: Specifies the provider of the action:
            *   type: The type of provider, which is  process  for a process-based action.
            *   path: The path or command to execute as part of the action. In this example, it is the  mv  command.
            *   arguments: The arguments or parameters to be passed to the command. In this example, it renames the file  new-products.yaml  back to  products.yaml, technically restoring the product database.
2.  Initiate the chaos experiment. To do that, hover over to the + sign at the top right corner of the Terminal window in VS Code and click the drop-down arrow to create a new terminal window. Select Git Bash for Windows systems or Terminal for Mac/Linux systems. In the new terminal window, run the following command:

    $ chaos run experiment.json

    Running the preceding command generates an output similar to the following:

    [2024-11-28 12:15:57 INFO] Validating the experiment's syntax

    [2024-11-28 12:15:57 INFO] Experiment looks valid

    [2024-11-28 12:15:57 INFO] Steady state hypothesis: App continues to list products even if the database is unavailable

    [2024-11-28 12:15:57 INFO] Probe: availability

    [2024-11-28 12:16:01 INFO] Steady state hypothesis is met!

    [2024-11-28 12:16:01 INFO] Playing your experiment's method now...

    [2024-11-28 12:16:01 INFO] Action: kill_db

    [2024-11-28 12:16:01 INFO] Steady state hypothesis: App continues to list products even if the database is unavailable

    [2024-11-28 12:16:01 INFO] Probe: availability

    [2024-11-28 18:46:12 INFO] Running experiment: Chaos Toolkit Experiment

    [2024-11-28 18:46:12 INFO] Steady-state strategy: default

    [2024-11-28 18:46:12 INFO] Rollbacks strategy: default

    [2024-11-28 18:46:12 INFO] Steady state hypothesis: App continues to list products even if the database is unavailable

    [2024-11-28 18:46:12 INFO] Probe: availability

    [2024-11-28 18:46:16 INFO] Steady state hypothesis is met!

    [2024-11-28 18:46:16 INFO] Playing your experiment's method now...

    [2024-11-28 18:46:16 INFO] Action: kill_db

    [2024-11-28 18:46:16 INFO] Steady state hypothesis: App continues to list products even if the database is unavailable

    [2024-11-28 18:46:16 INFO] Probe: availability

    [2024-11-28 18:46:20 CRITICAL] Steady state probe 'availability' is not in the given tolerance so failing this experiment

    [2024-11-28 18:46:20 INFO] Let's rollback...

    [2024-11-28 18:46:20 INFO] Rollback: restore_db

    [2024-11-28 18:46:20 INFO] Action: restore_db

    [2024-11-28 18:46:20 INFO] Experiment ended with status: deviated

    [2024-11-28 18:46:20 INFO] The steady-state has deviated, a weakness may have been discovered

3.  Interpret and analyze the output. In the preceding log, you will notice three messages that capture more attention than others:

    1.  [2024-11-28 18:46:20 CRITICAL] Steady state probe 'availability' is not in the given tolerance so failing this experiment.
    2.  It indicates that the probe availability, defined in the steady-state-hypothesis has not met the specified tolerance (status code 200), causing the experiment to fail. It also indicates that the steady state hypothesis has been proved invalid.
    3.  [2024-11-28 18:46:20 INFO] Experiment ended with status: deviated.
    4.  The deviated state simply indicates that the steady state was not maintained.
    5.  [2024-11-28 18:46:20 INFO] The steady state has deviated; a weakness may have been discovered.
    6.  It is what chaos engineering and chaos experiments are supposed to bring to surface—weakness in the systems. This message indeed indicates that because the steady state was not maintained, the system has a potential weakness that must be remediated for higher resiliency.

    In addition to the preceding log, the Chaos Toolkit also creates journal.json, which basically captures details like start time, end time, duration, and status etc. However, the Chaos Toolkit also provides a plugin (chaostoolkit-reporting) to export the journal into a more readable HTML as well as PDF formats.

4.  Remediate the identified weakness. In theory, we can do this by adding redundant instances of the database (YAML file) and configuring the API gateway to look for other instances when the primary instance is not available. In practice, we will need to deploy both the applications (front-end and API gateway) to a production environment like Kubernetes that provides autoscaling and self-healing.

Congratulations! At this point, you have installed, configured, and used the Chaos Toolkit to find potential weaknesses of an application. We will explore the advanced capabilities of the toolkit with containerized applications running on Kubernetes in the later chapters of the book. You can find additional resources for the Chaos Toolkit at these links:

*   [https://chaostoolkit.org/](https://chaostoolkit.org/)
*   [https://pypi.org/project/chaostoolkit/](https://pypi.org/project/chaostoolkit/)
*   [https://github.com/chaostoolkit](https://github.com/chaostoolkit)
*   [https://hub.docker.com/r/chaostoolkit/chaostoolkit/](https://hub.docker.com/r/chaostoolkit/chaostoolkit/)

[Chaos Toolkits in other languages](#contents.xhtml_sc2_52a)

In addition to Chaos Toolkit, written in Python, many similar toolkits are available in other languages like Golang, TypeScript, etc.

[Table 5.1](#ch04.xhtml_tab5-1) describes some of the commonly used non-Python Chaos Toolkits:

| Name and description | Reference link |
| Netflix Chaos Monkey (in Golang)Chaos Monkey randomly terminates virtual machine instances and containers running in a production environment. | [https://github.com/Netflix/chaosmonkey](https://github.com/Netflix/chaosmonkey) |
| Chaos Mesh (in Golang)Chaos Mesh is a powerful chaos engineering platform for Kubernetes workloads.Chaos Mesh is a CNCF supported project. | [https://github.com/chaos-mesh/chaos-mesh](https://github.com/chaos-mesh/chaos-mesh) |
| Litmus (in TypeScript)Litmus is an end-to-end chaos engineering platform for cloud native infrastructure and applications.Litmus is also a CNCF supported project. | [https://github.com/litmuschaos/litmus](https://github.com/litmuschaos/litmus) |
| Toxiproxy (in Golang)Toxiproxy is a framework for simulating network conditions and checking network resiliency. | [https://github.com/Shopify/toxiproxy](https://github.com/Shopify/toxiproxy) |
| Pumba (in Golang)Pumba is a chaos testing command line tool for Docker containers. Pumba can also stress-test container resources like CPU, memory, IO, and others. | [https://github.com/alexei-led/pumba](https://github.com/alexei-led/pumba) |

Table 5.1: Description of non-Python Chaos Toolkits

[Cloud native Chaos Toolkits](#contents.xhtml_sc2_53a)

All prominent cloud providers offer native chaos engineering or resiliency testing services. These services are designed to help organizations validate the resiliency and reliability of their applications and infrastructure in a controlled manner. The following points provide more details. However, remember to check cloud providers’ website for the latest information:

*   In AWS, you can leverage the AWS Fault Injection Simulator (FIS) to simulate and inject various types of faults, such as network failures, latency, and resource exhaustion. For example, you might use FIS to simulate API Gateway delays in a serverless architecture built on AWS Lambda. You will be able to see if the configured retry mechanisms and error handling strategies are robust enough. FIS also provides guardrails like blast radii, time limits, and integration with CloudWatch to help you monitor and manage experiments safely.
*   Microsoft Azure provides Azure Chaos Studio that helps to improve application resiliency with chaos testing by deliberately introducing faults that simulate real-world outages. You can introduce failures such as CPU spikes, network latency, or even service outages to understand how your systems respond. For instance, if you are using Azure Cosmos DB, you can simulate a database outage to test how well your application handles failovers. Azure Chaos Studio also includes approval workflows, ensuring that no experiment runs without proper authorization. Plus, with integration into Azure Monitor, you can easily track the impact of your experiments and gather insights to improve your architecture.
*   Google Cloud Platform (GCP) provides multiple resources such as patterns for scalable and resilient apps and a dedicated Security & Resilience Framework. While GCP does not have a dedicated tool like AWS FIS or Azure Chaos Studio, it provides a suite of resources and best practices for building resilient systems. You can use Kubernetes-native tools like Chaos Mesh or LitmusChaos in conjunction with GCP’s services like Cloud Monitoring and Cloud Logging to inject faults and observe behaviour.

    For example, if you are running workloads on Google Kubernetes Engine (GKE), you could simulate node failures or pod crashes to validate your autoscaling and failover mechanisms. GCP also encourages you to test distributed systems by leveraging managed services like Spanner for database resilience or Pub/Sub for message processing.

These native solutions for chaos engineering empower organizations to proactively identify weaknesses, uncover potential vulnerabilities, and improve the overall reliability and resilience of their cloud-based systems.

[Conclusion](#contents.xhtml_sc2_54a)

In conclusion, the Chaos Toolkit written in Python has proven to be an asset for improving the resilience of applications and other IT systems. Throughout this chapter, we explored the features, configuration, and usage of the Chaos Toolkit with a sample Python application. We discovered how the toolkit can automate and scale the process of designing, executing, and analyzing the chaos experiments. We also looked at a list of other toolkits (not written in Python) that can also be used to design and execute chaos experiments, albeit for specific contexts and scenarios.

We further learned that all prominent cloud providers offer managed services for implementing chaos engineering practices for the cloud-native workloads.

In the next chapters, we will learn how to use Chaos Toolkit and Python scripts for the production grade applications running in different kinds of deployment environments, including VMWare and Kubernetes.

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 5Chaos Experiments on Virtual Machines](#contents.xhtml_ch05a)

[Introduction](#contents.xhtml_sc2_55a)

In the previous chapters, we learned how to install, configure, and use the Chaos Toolkit for a simple Python application. In this chapter, we take the learning to the next level and introduce how to use the toolkit and custom Python scripts to improve the resilience of virtualized environments, especially running on VMware Virtualization refers to the usage of hypervisor technology for running IT infrastructure assets, such as servers, networks, and storage. We will use the Python Chaos Toolkit to ensure the resilience and stability of such an infrastructure.

[Structure](#contents.xhtml_sc2_56a)

This chapter is structured into the following topics:

*   Common use cases
*   Environment setup
*   Virtual machines
*   Industry best practices

[Objectives](#contents.xhtml_sc2_57a)

By the end of this chapter, you will be able to understand how to apply chaos engineering principles and workflow to virtualization and use the Python Chaos Toolkit to design and execute experiments for some of the common use cases. You will also be presented with some industry best practices for applying chaos engineering to virtualized workloads in general.

[Common use cases](#contents.xhtml_sc2_58a)

Chaos engineering offers immense value in VMware environments by testing and validating the resilience of virtualized infrastructure under real-world failure scenarios. With VMware’s widespread adoption in enterprise IT—spanning virtual machines, vCenter Server, and NSX—ensuring reliability is critical for minimizing downtime and maintaining seamless operations. By injecting controlled failures, you can uncover hidden weaknesses in your VMware stack and enhance its fault tolerance. Let us explore some of these use cases in detail:

*   Virtual machines (VMs): For VMs, chaos experiments can help identify how workloads behave under conditions like CPU contention, memory exhaustion, or disk inaccessibility. For example, you can simulate a spike in resource demand across VMs in a cluster to evaluate whether resource pools and reservations are configured to handle the strain effectively. Similarly, you might simulate scenarios where disks temporarily become inaccessible, validating your failover mechanisms and backup policies.
*   vCenter server: In vCenter Server, chaos engineering can uncover gaps in availability and performance during scenarios like vCenter outages or network disruptions. For instance, you could simulate a loss of connectivity between vCenter and ESXi hosts to verify whether workloads continue operating without disruption.
*   NSX: NSX, which is VMware's network virtualization and security platform, also benefits from chaos experiments by testing how the system handles disruptions to virtual network devices, routing, or firewall rules. These experiments ensure that your virtual networks remain resilient and capable of enforcing security policies even under adverse conditions.

In this chapter, we will focus on writing chaos experiments for VMware virtual machines. For every chaos experiment, we will follow the chaos engineering implementation journey discussed in [Chapter 3](#ch03.xhtml), Implementation Journey of Chaos Experiments.

| Note: This book is not about VMware. Therefore, you are encouraged to refer to the official VMware documentation for further details on VMware. |

[Environment setup](#contents.xhtml_sc2_59a)

To work with the use cases in this chapter, set up the following environment for running Chaos Toolkit experiments:

1.  Create a virtual environment by following these steps:
    1.  Open VS Code editor.
    2.  Open a Terminal window in VS Code by clicking Terminal | New Terminal.
    3.  Select a profile using the + sign at the top right corner of the Terminal window. Select Git Bash for Windows systems or Terminal for Mac or Linux systems. If you do not see Git Bash as an option on your Windows system, download it from Git’s official website ([https://git-scm.com/download/win](https://git-scm.com/download/win)) and follow this step again.
    4.  Create a new directory structure to work with code examples in this chapter:

        $ mkdir -p vmware/code-examples

    5.  Navigate to the newly created directory:

        $ cd vmware/code-examples

    6.  Install the virtualenv package using pip if it is not already installed:

        $ pip install virtualenv

    7.  Create a new virtual environment using the following command:

        $ virtualenv venv

    8.  For Mac or Linux systems, activate the virtual environment using the following command:

        $ source venv/bin/activate

        This will activate the virtual environment, and you will see (venv) prefix in your terminal prompt:

    9.  For Windows systems, activate the virtual environment using the following command:

        $ source venv\Scripts\activate

        This will activate the virtual environment and you will see (venv) prefix in the terminal prompt.

1.  Install the Chaos Toolkit using the following command:

    $ pip install -U chaostoolkit

2.  Verify if the Chaos Toolkit installation is successful using the following command:

    $ chaos info core

    If the chaos info command displays CLI and Core library versions, shown as follows, the Chaos Toolkit installation is successful:

    $ chaos info core

    NAME VERSION

    CLI 1.19.0

    Core library 1.43.2

3.  Install the pyVmomi library to interact with VMware setup programmatically:

    $ pip install pyvmomi

[Virtual machines](#contents.xhtml_sc2_60a)

Let us write chaos experiments targeting VMs simulating CPU contention and disk inaccessibility faults. Refer to the following sections.

[CPU contention](#contents.xhtml_sc3_61a)

Let us consider a datacenter environment running VMware virtual machines. To start implementing chaos engineering for this use case, let us define the business use case as ensuring the resilience and stability of VMs (servers) in the event of increased workload causing CPU resource contention. Though VMware has features that can dynamically adjust the VM resource allocation in the case of workload increase, chaos experiments allow validating the configured behavior to ensure the resilience and stability of the system.

We will follow the chaos engineering implementation journey discussed in previous chapters. Refer to [Figure 5.1](#ch05.xhtml_fig5-1):

![](images/Figure_5.1.png)

Figure 5.1: Chaos implementation journey

[Set the context](#contents.xhtml_sc4_62a)

CPU contention, a scenario where multiple VMs compete for limited CPU resources, can lead to significant performance degradation and impact critical applications. As VMware environments often host diverse workloads with varying priorities, understanding how resource allocation policies, such as CPU shares, reservations, and limits, respond to such contention is essential for ensuring system reliability. This chaos experiment is designed to simulate CPU contention faults, providing valuable insights into how well a VMware infrastructure manages resource competition and whether critical workloads maintain their expected performance levels during stress conditions. Through this controlled fault injection, we can identify potential weaknesses and fine-tune the resource management policies to build a more resilient virtualized ecosystem.

[Follow the chaos engineering workflow](#contents.xhtml_sc4_63a)

Having set the context, let us now move to the chaos engineering workflow:

1.  Define a measurable steady state (A): Let us define the steady state as less than or equal to 20% deviation on the CPU resource contention in the event of a workload surge. It means if the CPU resource utilization is 50% before the experiment, then during the experiment, the average CPU usage is supposed to stay within a range of 40% to 60%. (20% of 50% is 10%, so the acceptable range is 50% ± 10%).
2.  Formulate potential failure scenarios (B): One of the key potential failure scenarios for this specific experiment could CPU intensive workloads (like a data processing pipeline) causing VMs to require more CPU resources. This scenario could negatively impact the user experience and cause error budget consumption. In terms of SRE, such failure scenarios could also have an impact on the service level objectives (SLOs).
3.  Hypothesize A against B: Let us hypothesize that should the potential failure scenario (B) occur, the defined steady state (A) will hold true. That is, the CPU utilization will remain within 40% to 60% range.
4.  Design the chaos experiment: We can start with some controlled chaos experiments, like simulating a CPU spike in the VMs. We can then design more complex scenarios like simulating ESXi host failures to slowly expand the blast radius and assess how the infrastructure responds to critical incidents. Let us create an experiment using the Chaos Toolkit to simulate a CPU spike in the VMs. Follow these steps:
    1.  Create a new file named experiment.json in the VS Code editor and add the following code:

        {

        "title": "VMware Data Center CPU Contention",

        "description": "This experiment simulates CPU resource contention in a VMware virtualized environment.",

        "tags": [],

        "steady-state-hypothesis": {

        "title": "CPU resource contention to remain within 20%.",

        "probes": [

        {

        "type": "probe",

        "name": "cpu-usage-baseline",

        "tolerance": {

        "percentage": 20

        },

        "provider": {

        "type": "python",

        "module": "vmware_module",

        "func": "get_cpu_usage_baseline",

        "arguments": {

        "baseline": 40

        }

        }

        }

        ]

        },

        "method": [

        {

        "type": "action",

        "name": "introduce-cpu-contention",

        "provider": {

        "type": "python",

        "module": "vmware_module",

        "func": "introduce_cpu_contention"

        }

        }

        ],

        "rollbacks": [

        {

        "type": "action",

        "name": "remove-cpu-contention",

        "provider": {

        "type": "python",

        "module": "vmware_module",

        "func": "remove_cpu_contention"

        }

        }

        ]

        }

        | Note: Remember to check this book’s GitHub repository for the latest code and instructions. |

        This experiment file defines the steady-state hypothesis, the actions to be taken during the experiment, and the rollbacks to restore the system after the experiment. Let us understand the building blocks of this file:

        *   title, description, and tags: The title, description, and optional tags to describe the experiment.
        *   steady-state-hypothesis: This section defines the expected steady state of the system under normal conditions. It specifies a  title  for the hypothesis and contains one or more probes.
            *   probes: Probes are used to gather data or metrics from the system to determine if it is in the expected steady state. In this example, there is a single probe of type  probe  named  cpu-usage-baseline  that checks average CPU contention across all VMs.
            *   type: Specifies the type of probe, which in this case is  probe.
            *   name: A unique name for the probe to identify it within the experiment.
            *   tolerance: The acceptable tolerance value for the probe's result. In this case, it is set to a  percentage  value of 20, indicating that the probe's result should be within 20% of the baseline value. The baseline value is specified in the provider  block.
            *   provider: Specifies the provider of the probe.
                *   type: The type of provider, which is  python  because we are writing a custom Python function to probe the CPU usage.
                *   module: The name of the Python module, which in this case is  vmware_module. Ensure that this Python module exists in the same directory as that of  experiment.json.
                *   func: The name of the Python function, which in this case is get_cpu_usage_baseline.

                    | Note: This function is defined in the Python module specified in the previous step. |

                *   arguments: The arguments that you need to pass to the Python function. In this case, we pass the argument  baseline  with a default value 40\. It indicates that during the steady state, the average CPU contention is expected to be 40% across all VMs.
        *   method: This section defines the actions to be taken during the experiment.
            *   type: Specifies the type of action, which in this case is  action.
            *   name: A unique name for the action to identify it within the experiment.
            *   provider: Specifies the provider of the action.
                *   type: The type of provider, which is  python  because we are writing a custom Python function to introduce CPU contention.
                *   module: The name of the Python module, which in this case is the same as specified in the  probes  block.
                *   func: The name of the Python function, which in this case is  introduce_cpu_contention.
        *   rollbacks: This section defines the actions to roll back or restore the system to its initial state after the experiment.
            *   type: Specifies the type of action, which in this case is  action.
            *   name: A unique name for the action to identify it within the experiment.
            *   provider: Specifies the provider of the action.
                *   type: The type of provider, which is python, because we are writing a custom Python function to introduce CPU contention.
                *   module: The name of the Python module, which in this case is the same as specified in the probes block.
                *   func: The name of the Python function, which in this case is remove_cpu_contention.
    2.  Create a new Python file (vmware_module.py) to write the required Python functions used in the experiment file. The latest code for this file is available on the GitHub repository for this book, however the overall approach is explained as follows:
        *   Import the pyVmomi library and required modules (vim, vmodl) for the VMware interaction.
        *   Connect to VMware vCenter server using a custom function, such as connect_to_vmware():
            *   Use pyVmomi.connect.SmartConnect() to establish a connection to the VMware vCenter Server.
            *   Handle any exceptions that may occur during the connection attempt.
            *   Return the service instance if the connection is successful; otherwise, return None.
        *   Introduce CPU contention across all VMs using a custom function like introduce_cpu_contention() and call connect_to_vmware() to get the VMware service instance.
            *   If the service instance exists, retrieve a list of all VMs using the CreateContainerView function and iterate through each VM in the list.
            *   For each VM, modify the CPU allocation configuration to introduce CPU contention and handle any exceptions that may occur during the modification process.
        *   Remove CPU contention across all VMs using a separate function like remove_cpu_contention() and call connect_to_vmware() to get the VMware service instance.
            *   If the service instance exists, retrieve a list of all VMs using the CreateContainerView function and iterate through each VM in the list.
            *   For each VM, reset the CPU allocation configuration to remove CPU contention and handle any exceptions that may occur during the reset process.
        *   Get baseline CPU usage using a separate function like get_cpu_usage_baseline and call connect_to_vmware() to get the VMware service instance.
            *   If the service instance exists, initialize variables to store total CPU usage and VM count.
            *   Retrieve a list of all VMs using the CreateContainerView function and iterate through each VM in the list.
            *   For each VM, retrieve the CPU usage information and calculate CPU usage percentage in total.
            *   Calculate the average CPU usage percentage and deviation from the baseline. Handle any exceptions that may occur during the calculation process.
5.  Execute the chaos experiment: Hover over to the + sign at the top right corner of the Terminal window in VS Code and click the drop-down arrow to create a new terminal window. Select Git Bash for Windows systems or Terminal for Mac/Linux systems. In the new terminal window, ensure the virtual environment is activated. You will see the name of the virtual environment (for example, venv) at the prompt when the virtual environment is activated. Run the following command:

    $ chaos run experiment.json

6.  Analyze results and identify issues: Monitor key performance metrics during experiments, such as VM response times, resource utilization, and VM migrations. Use vMotion to move VMs between hosts during experiments to ensure minimal service disruption. Monitor CPU usage before and after the experiment. If CPU usage significantly increases during the experiment and returns to a stable state afterward, the infrastructure's resilience to CPU contention is confirmed.
7.  Remediate the identified issues: Identify weaknesses in the infrastructure setup's resource allocation, fault tolerance, and failover mechanisms. Mitigate these vulnerabilities to enhance the overall resilience of the virtualized data center. Optimize monitoring and alerting to include such potential weaknesses and scenarios.

[Disk inaccessibility](#contents.xhtml_sc3_64a)

Now let us use disk and storage fault injections to target disk accessibility in a VMWare environment.

[Set the context](#contents.xhtml_sc4_65a)

For this use case, let us define the context as ensuring continuous application functionality in the event disks become inaccessible or unavailable to the VMs. In a VMware environment, the reliability of disk storage is paramount, as VMs depend on consistent access to their datastores for read and write operations. Disk inaccessibility, whether caused by hardware failures, network disruptions in storage systems, or misconfigurations, can lead to application downtime, data corruption, or loss of critical functionality. This chaos experiment targets disk inaccessibility faults by simulating scenarios where a VM temporarily loses access to its primary datastore. The goal is to evaluate the effectiveness of recovery mechanisms, such as failover to alternate storage paths, alerting systems, and backup policies. By introducing this controlled fault, we can identify gaps in VMware storage strategy and ensure the infrastructure is prepared to handle real-world disruptions without compromising data integrity or application availability.

[Follow the chaos engineering workflow](#contents.xhtml_sc4_66a)

Let us follow these steps to continue with the chaos engineering workflow:

1.  Define a measurable steady state (A): Let us define the steady state as applications running on the VM should continue to function correctly, processing user requests and responding within the expected timeframes. Additionally, we can factor in slowness or temporary glitches in application availability, for example, within a range of 0-to-10%.
2.  Formulate potential failure scenarios (B): Let us say that the potential failure scenarios for this specific experiment is disk inaccessibility causing application unavailability, database inconsistency, and issues with data integrity.
3.  Hypothesize A against B: Let us hypothesize that should the potential failure scenario (B) occur, the defined steady state (A) will hold true. That is, despite inaccessibility to disks and storage, the applications will continue to function with slowness ranging from 0 to 10%.
4.  Design the chaos experiment: Let us design this experiment using custom Python scripts instead of Python Chaos Toolkit. We will use the PyVmomi library. We also need API access to the vCenter server and credentials to authenticate with the vCenter host. Create a new Python file (ce_vmware_disk.py) and add the following code:

    from pyVmomi import vimtypes

    from pyVmomi import VirtLib

    from pyVmomi import VmwareUtil

    from pyVim.connect import SmartConnectNoSSL

    def detach_disk(vm_name_or_dc_path, username, password):

    """

    Detaches a disk from the specified VM.

    Args:

    vm_name_or_dc_path (str): The hostname or datacenter path of the target VM.

    username (str): Username for vCenter API access.

    password (str): Password for vCenter API access.

    """

    service_instance = SmartConnectNoSSL(host="vcenter_server",

    user=username,

    pwd=password)

    content = service_instance.RetrieveContent()

    # Locate the VM by name or datacenter path

    container = content.rootFolder

    obj_view = content.viewManager.CreateContainerView(container, [vimtypes.vim.VirtualMachine], True)

    vm = [vm for vm in obj_view.view if vm.name == vm_name_or_dc_path or vm.summary.config.vmPathName == vm_name_or_dc_path]

    if not vm:

    print(f"VM '{vm_name_or_dc_path}' not found.")

    return

    vm = vm[0]

    # Get all disks attached to the VM

    hardware = vm.config.hardware

    disks = hardware.device

    # Detach the first disk

    # **CAUTION** Detaching disks can cause data loss!

    try:

    print(f"Detaching disk: {disks[0].deviceInfo.label}")

    vm.HotRemoveDisk(key=disks[0].key)

    print("Disk detached successfully.")

    except vimtypes.vim.Fault as e:

    print(f"Failed to detach disk: {e}")

    # Reattach the disk after a delay to simulate chaos

    reconnect_delay = 5

    task = vm.HotAddDisk(reconnect=True, controllerKey=disks[0].controllerKey, deviceInfo=disks[0].deviceInfo, diskSpec=disks[0].disk)

    VmwareUtil.waitForTask(task)

    print(f"Disk reattached after {reconnect_delay} seconds.")

    service_instance.Disconnect()

    # Replace with real values

    vm_name_or_dc_path = "vm_name_or_dc_path"

    username = "username"

    password = "password"

    detach_disk(vm_name_or_dc_path, username, password)

    | Note: Remember to check this book’s GitHub repository for the latest code and instructions. |

5.  Execute the chaos experiment: Hover over to the + sign at the top right corner of the Terminal window in VS Code and click the drop-down arrow to create a new terminal window. Select Git Bash for Windows systems or Terminal for Mac/Linux systems. In the new terminal window, run the following command:

    $ py ce_vmware_disk.py

6.  Analyze results and identify issues: Monitor the key metrics related to the steady state defined earlier. For example, metrics related to application availability, such as uptime, latency, and anomalies in a number of user requests. You could also monitor database consistency or related issues in stateful applications. If there are no negative trends, the hypothesis of the steady state is confirmed.
7.  Remediate the identified issues: If the monitoring shows negative trends, for example, application becomes unavailable for a prolonged period, the hypothesis of the steady state is proved false. In such cases, deeper analysis of logs, infrastructure state, and application deployment architecture becomes essential. Mitigate such issues to enhance the overall resilience of virtual machines. You may also need to optimize monitoring and alerting to include such potential weaknesses and scenarios in a proactive manner.

[Industry best practices](#contents.xhtml_sc2_67a)

To run effective chaos experiments on your VMware workloads, it is advisable to start small and gradually increase the complexity of your experiments as you gain confidence. It is also essential to understand your VMware environment inside out, including your VMs, clusters, and resource allocations. You should clearly define your experiment objectives and focus on your most critical workloads. When designing failure scenarios, consider real-world issues like network latency, CPU spikes, or storage bottlenecks that can genuinely impact your applications. Automate the execution of experiments. This ensures repeatability and reduces the risk of human error. You should always have a rollback plan in case chaos experiments cause significant disruptions. It is important to monitor everything and use monitoring tools to watch the impact of your chaos experiments closely. Define tolerance thresholds for various metrics to determine when an experiment should be considered a failure. Communication is key, so ensure that your teams are aware of ongoing experiments. Chaos engineering often involves deliberate disruptions, and teams need to be prepared. So, preparing a business use case upfront is often an advisable approach. Documentation matters, so keep detailed records of each experiment, including what was tested, the results, and any lessons learned. This documentation is invaluable for future improvements. Consider security implications, as chaos experiments can sometimes reveal security vulnerabilities. Ensure that sensitive data and systems are not exposed during experiments. Test failover and recovery mechanisms to ensure your failover and recovery procedures work as expected. This is critical for maintaining high availability.

Iterate and learn by analyzing the results of each experiment, learning from any failures, and using that knowledge to enhance the resilience of your virtual workloads. Keep the experiments effective and relevant. By following these industry practices, you can harness the power of chaos engineering to proactively identify weaknesses in your virtualized environment and strengthen its overall resilience.

[Conclusion](#contents.xhtml_sc2_68a)

In this chapter, we explored how to leverage the Chaos Engineering Toolkit for common use cases in virtualized environments. We followed the Chaos Engineering implementation journey discussed in the previous chapters, emphasizing the importance of setting the context and following a structured workflow.

For each use case, we established the environment setup, including creating a virtual environment, installing necessary packages, such as the Chaos Toolkit and pyVmomi library for VMware interaction, and connecting to the VMware setup programmatically.

We used Python Chaos Toolkit to interact with virtual environments and execute chaos experiments. Lastly, we highlighted best practices for effective chaos experiments on virtual workloads, emphasizing starting small, clear documentation and security considerations. To summarize, this chapter provided a practical guide to applying chaos engineering principles to virtualized environments, especially VMware to identify its weaknesses and enhance its overall resilience.

In the next chapter, we will discuss how to use Python scripts and Chaos Toolkit to run chaos experiments for containerized workloads running primarily on Kubernetes.

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 6Chaos Experiments with Kubernetes](#contents.xhtml_ch06a)

[Introduction](#contents.xhtml_sc2_69a)

In the previous chapter, we explored how we can apply the principles and practices of chaos engineering to VMware-based virtual machine infrastructure. We learned how intentional disruption can reveal weaknesses and improve the resiliency of VM-based systems. In this chapter, we shift our focus to cloud-native environments, specifically Kubernetes, which has become the de facto platform for deploying, managing, and scaling containerized applications.

To learn the intricacies of running chaos experiments on Kubernetes workloads, we will deploy a microservices-based application on a Kubernetes cluster. Since we are focusing on cloud-native environments, we will use Google Cloud Platform (GCP) and provision a managed Kubernetes cluster, also known as Google Kubernetes Engine (GKE). We then explore various ways to run chaos experiments on the deployed application and identify gaps in resiliency using the chaos engineering workflow we have learned in previous chapters.

[Structure](#contents.xhtml_sc2_70a)

This chapter is structured into the following topics:

*   Refresher on Kubernetes
*   Use cases
*   Chaos engineering tools for Kubernetes
*   Python Chaos Toolkit
*   Python script
*   Integration with DevOps and Site Reliability Engineering practices

[Objectives](#contents.xhtml_sc2_71a)

By the end of this chapter, you will know how to plan and execute chaos experiments on complex, microservices-based Kubernetes workloads. You will solidify your understanding of the chaos engineering workflow and learn to apply it to industrial use cases based on the de facto standard of scalable deployments, Kubernetes. You will gain further insights on the essential role that monitoring plays in designing impactful chaos experiments to enhance resilience.

[Refresher on Kubernetes](#contents.xhtml_sc2_72a)

Kubernetes, often abbreviated as K8s, is an open-source platform designed to automate the deployment, scaling, and management of containerized applications. Initially developed by Google, Kubernetes has become the industry standard for container orchestration, supported by a vibrant open-source community. The core concept behind Kubernetes is to provide a robust platform for running distributed systems with resilience. It is not a single application but rather a symphony of various components working seamlessly with one another. These components are installed across multiple machines (called nodes) in a cluster. Based on specific components installed, the nodes are classified as controller nodes and worker nodes. A controller node runs components that orchestrate the deployment, scaling, and management of containerized applications, whereas a worker node runs components that provide a runtime environment for those applications. A cluster typically has one controller node and many worker nodes. However, in a High Availability (HA) configuration, a cluster can also have multiple controller nodes.

Controller node components are as follows:

*   kube-apiserver: The primary control plane component that provides the Kubernetes API. It handles RESTful requests for managing cluster resources.
*   kube-controller-manager: Manages the lifecycle of various cluster resources like Pods, Services, Replication Controllers, etc.
*   kube-scheduler: Decides which node to place a Pod on based on resource availability and constraints.
*   etcd: A distributed key-value store used to store the desired state of the cluster.

Worker node components:

*   kubelet: An agent that runs on each node and communicates with the control plane. It manages the Pod lifecycle, container lifecycle, and node resource management.
*   Container Runtime: The software responsible for running containers. Common options include Docker, containerd, and CRI-O.
*   kube-proxy: Manages network rules on the node, enabling communication between Pods and services.

When an application is deployed on Kubernetes, it uses several kinds of objects. Some of the most used objects are:

*   Pods: The smallest deployable unit in Kubernetes. A pod represents a single instance of an application, which may contain one or more containers.
*   Deployments: A declarative way to manage a set of identical Pods and their replicas.
*   Services: Defines how a group of Pods can be accessed by other Pods or external users.
*   Namespaces: Isolates groups of resources within a cluster.
*   ConfigMaps and Secrets: Manages configuration and sensitive information for applications.

All Kubernetes objects are usually defined with a declarative approach using YAML. Specific to application deployments, Kubernetes follows a desired state paradigm, which means Kubernetes will continue to maintain the declared desired state and report failure when it is not able to.

When one of the nodes, components, or objects malfunction, deployed workloads experience unexpected behavior. So, with its inherent complexity and the multitude of components that need to work seamlessly together, Kubernetes presents a unique environment for chaos engineering. Let us dive into specific use cases.

[Use cases](#contents.xhtml_sc2_73a)

Following are the standard use cases for Kubernetes workloads:

*   Pod Disruptions: Introduce pod failures, evictions, and network disruptions (for example, network partitions and latency spikes).
*   Node Disruptions: Simulate node failures, network isolation, resource exhaustion (for example, CPU, memory).
*   Application Chaos: Injects faults directly into applications running in containers (for example, high latency and memory leaks).
*   Chaos on Service Mesh: Explores chaos experiments for service meshes like Istio (for example, service latency injection and fault injection on service communication).

However, different business domains may have non-standard, corner cases where chaos experiments can uncover potential vulnerabilities in Kubernetes. For example, in the aviation sector, chaos experiments can validate the resilience of Kubernetes-run airport management systems, such as flight scheduling, baggage handling, and passenger information services. In the energy sector, chaos experiments can validate the continuous operations of smart grids controlled by Kubernetes environments. We will not discuss such specific use cases in this chapter.

[Chaos engineering tools for Kubernetes](#contents.xhtml_sc2_74a)

The following table, [Table 6.1](#ch06.xhtml_tab6-1), describes tools that you can use to run chaos experiments on the Kubernetes workloads:

| Tool | Description | Primary language |
| Chaos Toolkit | An open-source tool for chaos engineering that supports Kubernetes through its extensions. | Python |
| PowerfulSeal | Designed for Kubernetes clusters to inject failures and verify system behavior. | Python |
| Chaos Mesh | A cloud-native Chaos Engineering platform that orchestrates chaos experiments in Kubernetes environments. | Go |
| LitmusChaos | Provides a complete framework for practicing chaos engineering in Kubernetes. | Go |
| Gremlin | A cloud-native chaos engineering platform that supports Kubernetes and other infrastructures. | Go |
| Kube-monkey | Randomly schedules the termination of Kubernetes pods to encourage the development of reliable services. | Go |
| Pumba | Chaos testing tool for Docker containers and Kubernetes clusters. | Go |
| kube-inject | A chaos engineering tool for Kubernetes that injects random faults. | Go |
| ChaosKube | Periodically kills random pods in a Kubernetes cluster. | Go |

Table 6.1: Chaos Tools for Kubernetes workloads

[Python Chaos Toolkit](#contents.xhtml_sc2_75a)

As explained in previous chapters, the Python Chaos Toolkit is an open-source tool that simplifies the process of conducting chaos engineering experiments. It provides a framework for defining, executing, and analyzing chaos experiments in a structured and repeatable manner.

For Kubernetes workloads, the toolkit has a specific extension, called chaostoolkit-kubernetes. Let us configure an environment to use the Kubernetes extension with the Chaos Toolkit.

[Environment setup](#contents.xhtml_sc3_76a)

As we are focusing on cloud-native Kubernetes workloads, let us use GCP as the cloud provider and deploy a microservices-based application that Google uses to demonstrate Google Cloud products, including the GKE.

The application is called microservices-demo^([1](#ch06.xhtml_fn1a)). For more information about this application and how to deploy it on GKE, refer to the Quickstart (GKE) section on the GCP GitHub page [https://github.com/GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo).^([1](#ch06.xhtml_fn1a))

We will deploy the application on GKE and then configure the Chaos Toolkit to run chaos experiments. That way, we will learn how to implement chaos engineering for the Kubernetes workloads using the Chaos Toolkit.

| Note: You can also deploy this application on a local Kubernetes cluster, such as Minikube. However, instructions in this chapter assume that this application is deployed on GKE. Instructions on how create or work with a Kubernetes cluster is beyond the scope of this chapter. |

Once deployed, you can confirm that all microservices in the deployed application are up and running by using the kubectl command in the CLI:

$ kubectl get pods

NAME READY STATUS RESTARTS AGE

adservice-7fc864d99f-qjl47 1/1 Running 0 4m12s

cartservice-854bd558c4-dmwzz 1/1 Running 0 4m12s

checkoutservice-5cbc97f4bc-l2h6v 1/1 Running 0 4m12s

currencyservice-5cffd5549-fgbmc 1/1 Running 0 4m11s

emailservice-5ffbfbf664-l68fw 1/1 Running 0 4m11s

frontend-7d7bfd6c-lz77q 1/1 Running 0 4m11s

loadgenerator-67456c5675-pzs5f 1/1 Running 0 4m11s

opentelemetrycollector-5598b57cf4-djhw4 1/1 Running 0 4m11s

paymentservice-767765bd88-vjkhh 1/1 Running 0 4m11s

productcatalogservice-79c784f5d-ns7xl 1/1 Running 0 4m10s

recommendationservice-5546c64d9c-xxkpc 1/1 Running 0 4m10s

redis-cart-5d68cb5ff4-lsp9m 1/1 Running 0 4m10s

shippingservice-7cf4bfd5c5-qcdlv 1/1 Running 0 4m10s

Note the loadgenerator pod in the list. This pod continuously generates traffic on the application through the frontend service.

| TIP: The OpenTelemetry pod is optional for this setup. However, it is recommended if you would like a comprehensive observability of the cluster and its workloads. You would need to enable Google Cloud Operations on the cluster for the telemetry to work. Instructions to configure Google Cloud Operations are available here: [https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/kustomize/components/google-cloud-operations](https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/kustomize/components/google-cloud-operations). |

Similar to the Command Line Interface (CLI) output, you can verify that all associated Kubernetes workloads are running with an OK status in the GUI console. Refer to [Figure 6.1](#ch06.xhtml_fig6-1):

![](images/Figure_6.1.jpg)

Figure 6.1: Kubernetes Workloads in GCP Console

You can also run the following command and get the external IP address to see the live application:

$ kubectl get service frontend-external | awk '{print $4}'

EXTERNAL-IP

35.187.111.132

| Note: The output IP address shown in the preceding output is for reference only. The IP address output when you run the command will be different. |

Next, create an uptime check so that we have some basic monitoring in place to check if the application is up and running through the following steps:

1.  On the GCP console, click on Monitoring | Uptime checks. The first step is to configure the Target.

    In the Protocol field, HTTP will already be selected. Select Kubernetes LoadBalancer Service in the Resource Type field and online-boutique/frontend-external in the Kubernetes LoadBalancer service field. Specify a check frequency in the Check Frequency field. Recommended value is five minutes, but you may want to set it to one minute for testing purposes. Refer to [Figure 6.2](#ch06.xhtml_fig6-2):

    ![](images/Figure_6.2.png)

    Figure 6.2: Uptime Check Step 1

    Click CONTINUE to move to the next step.

2.  In the Response Validation step, we specify a response timeout value and configure what kind of response we want to consider as healthy. Leave all values to their default configuration, which means we consider the HTTP 200 OK response received within ten seconds as healthy. Refer to [Figure 6.3](#ch06.xhtml_fig6-3):

    ![](images/Figure_6.3.jpg)

    Figure 6.3: Uptime Check Step 2

    Click CONTINUE to move to the next step.

3.  In the Alert & Notification step, we create alerts to notify relevant teams when the uptime check fails. However, we will skip this step for this environment as alerts require notification channels to be configured first. Refer to [Figure 6.4](#ch06.xhtml_fig6-4):

    ![](images/Figure_6.4.jpg)

    Figure 6.4: Uptime Check Step 3

    Click CONTINUE to move to the next step.

4.  In the last step, click TEST to test the uptime check and click on CREATE to finally put the uptime check into action! Refer to [Figure 6.5](#ch06.xhtml_fig6-5):

    ![](images/Figure_6.5.jpg)

    Figure 6.5: Uptime Check Step 4

Once the check runs for a while, you will see the uptime percentage, latency, and graphs in the uptime check details screen. Refer to [Figure 6.6](#ch06.xhtml_fig6-6):

![](images/Figure_6.6.png)

Figure 6.6: Uptime Check details screen

The next step is to configure the Chaos Toolkit so that we can run chaos experiments on these Kubernetes workloads. There are two methods to configure the Chaos Toolkit for this environment:

1.  With the Chaos Toolkit Kubernetes extension: In this method, you first install the Kubernetes extension (chaostoolkit-kubernetes) on an existing chaostoolkit setup. You then run chaos experiments as usual, providing Kubernetes credentials in the experiment file. If you run chaos experiment from a working directory where the kube config is available in the home directory (~/.kube/config), then you may not need to provide Kubernetes credentials in the experiment file. In other words, if you run chaos experiments from where you run the kubectl commands, the experiment should run using the same credentials as kubectl.

    This method is recommended if you want to initiate chaos experiments from a local development or testing environment that has Chaos Toolkit preconfigured. In other words, use this method when you want to target a remote production system (for example, Kubernetes cluster in public cloud) from a local development system (for example, your laptop) without specifically configuring the remote system itself for any chaos experiments.

    Let us now configure the Chaos Toolkit with the Kubernetes extension in a virtual environment that we will create for this chapter through the following steps:

    1.  Open Visual Studio (VS) Code editor.
    2.  Open a Terminal window in VS Code by clicking Terminal | New Terminal.
    3.  Select a profile using the + sign at the top right corner of the Terminal window. Select Git Bash for Windows systems or Terminal for Mac or Linux systems. Refer to [Figure 6.7](#ch06.xhtml_fig6-7). If you do not see Git Bash as an option on your Windows system, download it from Git’s official website ([https://git-scm.com/download/win](https://git-scm.com/download/win)) and follow this step again:

        ![](images/Figure_6.7.png)

        Figure 6.7: Git Bash Terminal in VS Code for Windows

    4.  Create a new directory to work with Chaos Toolkit code examples in this chapter and cd into it:

        $ mkdir code-examples

        $ cd code-examples

    5.  Install the virtualenv package using pip if it is not already installed and create a new virtual environment, venv:

        $ pip install virtualenv

        $ virtualenv venv

    6.  For Mac or Linux systems, activate the virtual environment using the following command:

        $ source venv/bin/activate

        This will activate the virtual environment and you will see (venv) prefix in your terminal prompt:

    7.  For Windows systems, activate the virtual environment using the following command:

        $ source venv\Scripts\activate

        This will activate the virtual environment and you will see (venv) prefix in the terminal prompt.

    8.  Install the Chaos Toolkit and the Kubernetes extension:

        $ pip install -U chaostoolkit

        Collecting chaostoolkit

        Downloading chaostoolkit-1.19.0-py3-none-any.whl.metadata (5.8 kB)

        … [truncated]

        … [truncated]

        Downloading urllib3-2.2.2-py3-none-any.whl (121 kB)

        ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 121.4/121.4 kB 3.6 MB/s eta 0:00:00

        Installing collected packages: zipp, urllib3, pyyaml, python-json-logger, idna, colorama, charset-normalizer, certifi, requests, importlib-metadata, click, click-plugins, chaostoolkit-lib, chaostoolkit

        Successfully installed certifi-2024.7.4 chaostoolkit-1.19.0 chaostoolkit-lib-1.43.2 charset-normalizer-3.3.2 click-8.1.7 click-plugins-1.1.1 colorama-0.4.6 idna-3.7 importlib-metadata-8.2.0 python-json-logger-2.0.7 pyyaml-6.0.1 requests-2.32.3 urllib3-2.2.2 zipp-3.19.2

        $ pip install chaostoolkit-kubernetes

        Collecting chaostoolkit-kubernetes

        Downloading chaostoolkit_kubernetes-0.39.0-py3-none-any.whl.metadata (10 kB)

        … [truncated]

        … [truncated]

        Downloading pyasn1-0.6.0-py2.py3-none-any.whl (85 kB)

        ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 85.3/85.3 kB 600.6 kB/s eta 0:00:00

        Installing collected packages: pytz, websocket-client, tzdata, six, regex, pyasn1, oauthlib, cachetools, tzlocal, rsa, requests-oauthlib, python-dateutil, pyasn1-modules, google-auth, dateparser, kubernetes, chaostoolkit-kubernetes

        Successfully installed cachetools-5.4.0 chaostoolkit-kubernetes-0.39.0 dateparser-1.2.0 google-auth-2.32.0 kubernetes-30.1.0 oauthlib-3.2.2 pyasn1-0.6.0 pyasn1-modules-0.4.0 python-dateutil-2.9.0.post0 pytz-2024.1 regex-2024.7.24 requests-oauthlib-2.0.0 rsa-4.9 six-1.16.0 tzdata-2024.1 tzlocal-5.2 websocket-client-1.8.0

    9.  Verify the installation:

        $ chaos info core

        If the chaos info command displays CLI and Core library versions, shown as follows, then the installation is successful:

        NAME VERSION

        CLI 1.19.0

        Core library 1.43.2

    There are additional ways to configure the Chaos Toolkit Kubernetes extension, including building it as a docker image and running it as a pod in the cluster. However, this step concludes setting up the Chaos Toolkit Kubernetes extension.

    | Note: The Chaos Toolkit has specific extensions for cloud infrastructures, including the GCP. We will not discuss or use those extensions in this chapter. |

2.  With Chaos Toolkit as Kubernetes operator: Another method to use the Chaos Toolkit with Kubernetes is with a Kubernetes operator. In this method, you integrate the Chaos Toolkit within your Kubernetes cluster, and the toolkit runs in its own pod. This method makes it easier to initiate chaos experiments and analyze results, which directly map to the status of the toolkit pod.

    This method is recommended when you want the Chaos Toolkit functionality integrated into the production system. That way, chaos experiments can be initiated directly within the remote production cluster without the need to have Chaos Toolkit locally installed and configured. However, the Chaos Toolkit operator does not include extensions (like the Kubernetes extension we configured in the previous method). Therefore, the common practice is to build specific docker images that include both the Chaos Toolkit and the required extension. Once the image is built and pushed to a container registry, it is deployed in a specific namespace and custom resource definition in the cluster.

    Let us now configure the Chaos Toolkit Kubernetes operator on the GKE cluster we just deployed. For this, we will use Kustomize, a configuration management tool for Kubernetes manifests. Although the deployed application already uses Kustomize, it does not include the component for the Chaos Toolkit. Therefore, we need to install the Kustomize binary and then configure the Chaos Toolkit operator. You can find more information about Kustomize on their official website: [https://kustomize.io/](https://kustomize.io/).

    The steps to install the Kustomize binary and configure the Chaos Toolkit Kubernetes operator are:

    1.  Download the latest version of Kustomize as appropriate for the architecture and operating system of your computer. For example, if you use Windows® on Intel® chipset, you will download kustomize_v5.4.3_windows_amd64.zip.
    2.  Unzip or untar to a location that does not already have a kustomize folder. For this set up, it is recommended to unzip or untar it under its own folder, such as D:/kustomize/ (on Windows) or /opt/kustomize/ (on Linux or Mac).
    3.  Run Kustomize as you would run a standard shell script. For example, run the following command to check the installed version of Kustomize:

        $ ./kustomize version

        v5.4.3

    4.  Clone the required Kubernetes Custom Resource Definition (CRD) using the following command for building Chaos Toolkit manifests from the chaostoolkit-incubator GitHub repository: [https://github.com/chaostoolkit-incubator/kubernetes-crd](https://github.com/chaostoolkit-incubator/kubernetes-crd):

        $ git clone https://github.com/chaostoolkit-incubator/kubernetes-crd.git

    5.  Build the Chaos Toolkit manifests. The first part of the following command refers to the Kustomize binary that you configured in Step 2. The second part refers to the GitHub repo that you cloned in Step 4. Adjust the command as per your local directory structure:

        $ ./kustomize.exe build manifests/overlays/generic-rbac | kubectl apply -f –

        namespace/chaostoolkit-crd created

        namespace/chaostoolkit-run created

        customresourcedefinition.apiextensions.k8s.io/chaosexperiments.chaostoolkit.org created

        serviceaccount/chaostoolkit-crd created

        role.rbac.authorization.k8s.io/chaostoolkit-kopf-crd-watcher created

        clusterrole.rbac.authorization.k8s.io/chaostoolkit-kopf-crd-watcher created

        rolebinding.rbac.authorization.k8s.io/chaostoolkit-kopf-crd-watcher created

        clusterrolebinding.rbac.authorization.k8s.io/chaostoolkit-kopf-crd-watcher created

        configmap/chaostoolkit-resources-templates created

        Warning: autopilot-default-resources-mutator:Autopilot updated Deployment chaostoolkit-crd/chaostoolkit-crd: adjusted 'cpu' resource to meet requirements for containers [crd] (see http://g.co/gke/autopilot-defaults).

        deployment.apps/chaostoolkit-crd created

    In the GUI console, you can verify that the Chaos Toolkit CRD is deployed successfully. Refer to [Figure 6.8](#ch06.xhtml_fig6-8):

    ![](images/Figure_6.8.png)

    Figure 6.8: Chaos Toolkit CRD as part of Kubernetes Workloads

This step concludes the environment setup. The next step is to set the context and follow the chaos engineering workflow.

[Run chaos experiments](#contents.xhtml_sc3_77a)

We will follow the chaos experiment implementation journey discussed in the previous chapters. Refer to [Figure 6.9](#ch06.xhtml_fig6-9):

![](images/Figure_6.9.png)

Figure 6.9: Chaos implementation journey

[Setting the context](#contents.xhtml_sc4_78a)

The microservices-demo application that we are using simulates an e-commerce website where users can browse items, add them to their cart, and purchase them. It is designed to showcase the deployment and management of microservices on Kubernetes. The architecture comprises multiple loosely coupled services, each handling different functionalities, such as product catalog, shopping cart, checkout, payment, and user account management. These services communicate with each other over gRPC and HTTP REST APIs. The frontend service is a critical component that interacts with various backend services to provide a seamless user experience. Understanding the interactions and dependencies within this architecture is crucial for identifying potential failure points. In our chaos experiments, we will target the frontend microservice to evaluate its resilience and observe the impact of induced failures on the overall system's behavior and user experience. This will help us understand and improve the robustness of the application under adverse conditions.

[Following the chaos engineering workflow](#contents.xhtml_sc4_79a)

Having set the context, let us now move to the chaos engineering workflow:

1.  Define a measurable steady state (A): Defining a measurable steady state is critical to understanding the normal behavior of the system and to detect deviations when chaos is introduced. For the microservices application, let us define the steady state based on Kubernetes’ resilience by design principle that recreates a deleted pod and continues to meet the desired number of replicas. In other words, if we induce chaos to the frontend deployment by deleting a pod, the deployment object should be able to recreate the deleted pod and keep the application resilient.

    To keep the defined state measurable, let us hypothesize that the recreated pod will reach the “Running” state within 10 seconds, which correlates with the timeout specified on the uptime check we created previously in the Environment setup section. We also have the uptime monitoring dashboard to monitor any deviations. See [Figure 6.6](#ch06.xhtml_fig6-6).

2.  Formulate potential failure scenarios (B): The potential failure scenario in this case is the frontend pod crashing causing disruption to the traffic and critical user journeys.
3.  Hypothesize A against B: Let us hypothesize that should the potential failure scenario (B) occur, the defined steady state (A) will hold true. That is, the recreated pod will reach the “Running” state within 10 seconds.
4.  Design the chaos experiment: One of the key aspects in designing a chaos experiment is to monitor how the experiment is impacting the steady state. Therefore, it is essential to ensure that monitoring capability is in place to monitor the functioning of chaos experiment.

    On the frontend deployment page, click on the OBSERVABILITY tab and then click on Kube State to see the observability dashboard of the deployment. Ensure to enable the auto-fresh (the refresh button on the top right). Refer to [Figure 6.10](#ch06.xhtml_fig6-10):

    ![](images/Figure_6.10.png)

    Figure 6.10: Observability for frontend Deployment

5.  Execute the chaos experiment: In the VS Code editor, create a new file named, experiment.json and add the following code. Ensure that you are in the code-examples directory of this chapter and that the virtual environment is enabled:

    {

      "version": "1.0.0",

      "title": "Kubernetes Chaos Experiment",

      "description": "An experiment to test the resilience of the Online Boutique application",

      "tags": ["kubernetes", "chaos"],

      "steady-state-hypothesis": {

        "title": "Application is healthy",

        "probes": [

          {

            "type": "probe",

            "name": "check_frontend_healthy",

            "tolerance": true,

            "provider": {

              "type": "python",

              "module": "chaosk8s.deployment.probes",  

              "func": "deployment_partially_available",

              "arguments": {

                "name": "frontend",

                "label_selector": "app=frontend"

              }

            }

          }

        ]

      },

      "method": [

        {

          "type": "action",

          "name": "terminate_frontend_pod",

          "provider": {

            "type": "python",

            "module": "chaosk8s.pod.actions",

            "func": "terminate_pods",

            "arguments": {

              "label_selector": "app=frontend",

              "name_pattern": "frontend-.*",

              "rand": true

            }

          },

          "pauses": {

            "after": 10

          }      

        }

      ],

      "rollbacks": [

        {

          "type": "action",

          "name": "rollback_terminate_frontend_pod",

          "provider": {

            "type": "python",

            "module": "chaosk8s.pod.actions",

            "func": "terminate_pods",

            "arguments": {

              "label_selector": "app=frontend",

              "name_pattern": "frontend-.*"

            }

          }

        }

      ]

    }

    The experiment is organized into several key sections. The steady-state-hypothesis defines the normal operational state of the application, verified by a probe named check_frontend_healthy. This probe utilizes a Python function from the chaosk8s.deployment.probes module to ensure the frontend deployment is partially available, confirmed by the presence of at least one healthy pod with the label app=frontend. The method section outlines the actions to induce chaos, specifically the termination of a random frontend pod. This is implemented using a function from the chaosk8s.pod.actions module, which selects the frontend pods based on specified labels and patterns, introduces randomness with the rand parameter and includes a 10-second pause after the action. The rollbacks section details how to undo the chaos action if needed, reusing the pod termination function to clean up or reset the state, ensuring the experiment can revert any changes and maintain stability.

    In the Terminal window of the VS Code editor, execute the experiment with the chaos run command specifying the experiment.json file, and you will see an output similar to the following:

    $ chaos run experiment.json

    [2024-08-04 18:40:06 INFO] Validating the experiment's syntax

    [2024-08-04 18:40:07 INFO] Experiment looks valid

    [2024-08-04 18:40:07 INFO] Running experiment: Kubernetes Chaos Experiment

    [2024-08-04 18:40:07 INFO] Steady-state strategy: default

    [2024-08-04 18:40:07 INFO] Rollbacks strategy: default

    [2024-08-04 18:40:07 INFO] Steady state hypothesis: Application is healthy

    [2024-08-04 18:40:07 INFO] Probe: check_frontend_healthy

    [2024-08-04 18:40:10 INFO] Steady state hypothesis is met!

    [2024-08-04 18:40:10 INFO] Playing your experiment's method now...

    [2024-08-04 18:40:10 INFO] Action: terminate_frontend_pod

    [2024-08-04 18:40:10 INFO] Pausing after activity for 10s...

    … [truncated]

    … [truncated]

    [2024-08-04 18:40:21 CRITICAL] Steady state probe 'check_frontend_healthy' is not in the given tolerance so failing this experiment

    [2024-08-04 18:40:21 INFO] Experiment ended with status: deviated

    [2024-08-04 18:40:21 INFO] The steady-state has deviated, a weakness may have been discovered

6.  Analyze results and identify issues: Looking closely at the output of the chaos run command in the previous step, we can see that the steady state was deviated. That is, since the deployment had only one pod, which was deleted, the deployment did not remain available (even partially) as it took more than ten seconds for the recreated pod to reach an available state.

    In the cloud console, we can clearly see the disruption on the frontend deployment observability page. Refer to [Figure 6.11](#ch06.xhtml_fig6-11):

    ![](images/Figure_6.11.png)

    Figure 6.11: Disrupted frontend deployment

    Similarly, the uptime check will also show the disruption in availability and latency of the HTTP requests to the frontend deployment. [Figure 6.12](#ch06.xhtml_fig6-12) shows that the availability dropped from 100% to 99.486%, and the average latency increased to 346ms from 300ms with a spike of up to 8 seconds:

    ![](images/Figure_6.12.jpg)

    Figure 6.12: Disruption Showing on Uptime Check

    | Note: During the experiment execution, if you try to access the application through a browser using the IP address identified earlier, you will see a “page unavailable” or similar error, indicating that the user journey is basically unavailable. That translates to a business loss in most scenarios. |

    To summarize the analysis in this step, we have identified two interlinked issues. Even though the Kubernetes resilience by design principle stands true and the deployment object recreates the deleted pod, it takes more than 10 seconds for the recreated pod to become available. Secondly, the uptime check fails as there is no redundant pod to fall back on if one pod crashes or gets terminated.

7.  Remediate the identified issues: We can remediate the identified issues in two ways. One is to increase the number of replicas to have redundant pods so that if a pod is randomly deleted or crashes, the business resiliency does not suffer. However, this configuration requires more financial commitment to the infrastructure as the cluster would need a higher number of CPUs and memory to operate.

    The other way is to give more time for the recreated pod to reach the running state. However, this may translate to some impact on the user journey and users may feel the glitch while the frontend pod starts. For example, let us modify the chaos experiment and give 30 seconds instead of 10 seconds for the deployment object to start another pod to meet the desired state of one replica.

    Update the experiment.json file created in Step 5 and ensure the pause interval is set to 30, instead of 10\. Refer to the following code:

    … [truncated]

      "method": [

        {

          "type": "action",

          "name": "terminate_frontend_pod",

          "provider": {

            "type": "python",

            "module": "chaosk8s.pod.actions",

            "func": "terminate_pods",

            "arguments": {

              "label_selector": "app=frontend",

              "name_pattern": "frontend-.*",

              "rand": true

            }

          },

          "pauses": {

            "after": 30

          }      

        }

      ],

    … [truncated]

    Run the experiment and notice the change in the output, which is as follows:

    $ chaos run experiment.json

    [2024-08-04 19:46:33 INFO] Validating the experiment's syntax

    [2024-08-04 19:46:34 INFO] Experiment looks valid

    [2024-08-04 19:46:34 INFO] Running experiment: Kubernetes Chaos Experiment

    [2024-08-04 19:46:34 INFO] Steady-state strategy: default

    [2024-08-04 19:46:34 INFO] Rollbacks strategy: default

    [2024-08-04 19:46:34 INFO] Steady state hypothesis: Application is healthy

    [2024-08-04 19:46:34 INFO] Probe: check_frontend_healthy

    [2024-08-04 19:46:38 INFO] Steady state hypothesis is met!

    [2024-08-04 19:46:38 INFO] Playing your experiment's method now...

    [2024-08-04 19:46:38 INFO] Action: terminate_frontend_pod

    [2024-08-04 19:46:38 INFO] Pausing after activity for 30s...

    [2024-08-04 19:47:08 INFO] Steady state hypothesis: Application is healthy

    [2024-08-04 19:47:08 INFO] Probe: check_frontend_healthy

    [2024-08-04 19:47:08 INFO] Steady state hypothesis is met!

    [2024-08-04 19:47:08 INFO] Let's rollback...

    [2024-08-04 19:47:08 INFO] Rollback: rollback_terminate_frontend_pod

    [2024-08-04 19:47:08 INFO] Action: rollback_terminate_frontend_pod

    [2024-08-04 19:47:08 INFO] Experiment ended with status: completed

    (venv)

    As you can note from the output, the steady state hypothesis was met after pausing the activity for 30s. It had failed with a pause interval of 10s; refer to Step 5.

    | Tip: We can configure the rollback to happen only if the steady state deviates. However, it is a good practice to rollback. |

    However, this approach will have known or agreed-upon downtime on the uptime check. Refer to [Figure 6.13](#ch06.xhtml_fig6-13):

    ![](images/Figure_6.13.png)

    Figure 6.13: Disruption Showing on Uptime Check with 30s Pause

If you do not want any disruption on the uptime check, you will need to increase the number of replicas to at least two. So, you can either increase the redundancy of pods to improve the application resiliency at the cost of higher infrastructure cost, or you can agree with business stakeholders that the application runs in production with an agreed-upon risk of unavailability of up to 30 seconds if a pod happens to crash unexpectedly. Usually, this discussion aligns very well with Site Reliability Engineering (SRE) ways of working, where you define the Service Level Objectives (SLOs) and error budget for critical business transactions.

[Optimize monitoring](#contents.xhtml_sc4_80a)

Even though we created an uptime check, merely having an uptime check is not sufficient if it is not integrated into a dashboard that the team actively uses. A good practice is to incorporate the uptime check into the main dashboard and link it to the number of requests being received by the service. This helps in understanding the availability of the service in relation to the traffic it handles. Further, adding CPU and memory usage panels to the dashboard elevates the effectiveness of the monitoring to the next level.

Finally, ensure that alerting is configured properly. Create alerts for significant events, such as a pod going down or high resource utilization and link these alerts to appropriate notification channels like email, Slack, or PagerDuty. This setup guarantees that the team is promptly notified of any critical issues, enabling a swift response to minimize impact.

[Python script](#contents.xhtml_sc2_81a)

Running chaos experiments on Kubernetes workloads using just Python involves directly interacting with the Kubernetes APIs to create, manipulate, and observe the state of resources in the cluster. Though not commonly used, this approach can sometimes be useful for the following use cases:

*   Security and compliance: If the organization’s compliance regulations do not approve third-party or open-source tools, then custom Python modules can be written in compliance with the regulations.
*   More flexibility and customization: Since all chaos functionalities will need to be written from scratch, organizations have more control on how to target specific objects in the cluster.
*   Integration with existing Python systems: If most of the code base is Python, then it is easier to integrate custom Python modules that implement chaos engineering.

To work directly with the Kubernetes APIs, you would need to install the Kubernetes client for Python. You can do so with the following command:

pip install kubernetes

Once installed, you can import Kubernetes client and config libraries to interact with the pod and other Kubernetes objects directly. One of the key aspects will be authenticating with the Kubernetes cluster. You can use the config library to load the configuration automatically from the default config location, which is, ~/.kube/config. However, there are other ways for the Python script to authenticate with the cluster that depend on the cluster configuration.

The following script is an example of how we can use Python code (without any toolkit) to run a similar chaos experiment that we did using the Chaos Toolkit:

from kubernetes import client, config

import time

# Load configuration based on the environment

def load_k8s_config():

    try:

 config.load_kube_config()

 print("Loaded kubeconfig from default location.")

    except:

 config.load_incluster_config()

 print("Loaded in-cluster configuration.")

# Delete a pod in the specified namespace

def delete_pod(namespace, pod_name):

    try:

        v1.delete_namespaced_pod(name=pod_name, namespace=namespace)

 print(f"Pod {pod_name} deleted.")

except client.exceptions.ApiException as e:

 print(f"Exception when deleting pod {pod_name}: {e}")

# Check the status of pods matching the label selector in the specified namespace

def check_pod_status(namespace, label_selector):

    pods = v1.list_namespaced_pod(namespace, label_selector=label_selector)

for pod in pods.items:

 print(f"Pod: {pod.metadata.name}, Status: {pod.status.phase}")

# Run the chaos experiment

def main():

    load_k8s_config()

    global v1

v1 = client.CoreV1Api()

    namespace = "default"  

 label_selector = "app=frontend"  

    # Check initial status of pods

 print("Initial pod status:")

 check_pod_status(namespace, label_selector)

    # Introduce chaos by deleting a pod

    pods = v1.list_namespaced_pod(namespace, label_selector=label_selector).items

    if pods:

 pod_name = pods[0].metadata.name

 delete_pod(namespace, pod_name)

    # Wait for some time to observe the impact

 time.sleep(30)

    # Check the status of pods after chaos

 print("Pod status after chaos:")

 check_pod_status(namespace, label_selector)

if __name__ == "__main__":

    main()

The code begins by defining a function to load the Kubernetes configuration, either from a local kubeconfig file or in-cluster settings. It then defines functions to delete a specified pod and to check the status of pods matching a given label selector within a namespace. The main function orchestrates the experiment: it loads the configuration, initializes the Kubernetes client, specifies the namespace and label selector, and checks the initial status of the targeted pods. It then randomly deletes one of the pods to introduce chaos, waits for 30 seconds to allow the system to react, and finally checks and prints the status of the remaining pods to evaluate the impact of the experiment.

[Integration with DevOps and Site Reliability Engineering practices](#contents.xhtml_sc2_82a)

Incorporating chaos engineering into routine "business as usual" activities is highly recommended to ensure continuous improvement and resilience of systems. To achieve this, it is essential to integrate chaos experiments with DevOps and SRE practices. While DevOps emphasizes continuous delivery, SRE focuses on balancing this with service reliability. One of the core concepts of SRE is the SLO. You can enhance the effectiveness and readiness of your SLOs by linking them to chaos experiments. For instance, by integrating the discussed chaos experiment with an SLO that measures pod availability, you can evaluate whether your system can recover or restore service within the allocated error budget. An example of such an SLO might look like [Figure 6.14](#ch06.xhtml_fig6-14):

![](images/Figure_6.14.png)

Figure 6.14: Example of Pod Availability SLO

You can monitor the time it takes for the deployment to bring up a new pod as a response to the chaos experiment. Associating this recovery time with your error budget can help you to see if it fits within the allowable limits. In collaboration with the business stakeholders, you can adjust the error budget or the SLO calculations to ensure that temporary pod failures have minimal impact on your overall reliability targets. This proactive approach ensures that your system maintains high reliability even in the face of unexpected failures.

By integrating chaos engineering with DevOps and SRE practices, you can make resilience a core part of your operational strategy. This approach not only helps in identifying weaknesses but also ensures that your SLOs are realistic and achievable, thus maintaining a balance between continuous delivery and service reliability.

[Conclusion](#contents.xhtml_sc2_83a)

In this chapter, we explored running chaos experiments on Kubernetes workloads, covering the deployment of a microservices application on GKE and configuring Chaos Toolkit both locally and as a Kubernetes operator. We set up basic monitoring and uptime checks, executed a chaos experiment by deleting a pod, and evaluated the system's resilience and recovery. We then discussed how to remediate the identified resilience issues. We also discussed integrating chaos engineering with DevOps and SRE practices, aligning experiments with SLOs and error budgets to balance continuous delivery with reliability. Following a structured chaos engineering workflow, we emphasized the importance of steady-state hypotheses, precise experimentation, and detailed analysis.

By embedding chaos engineering into routine operations, organizations can proactively identify weaknesses and enhance system robustness. This practice ensures applications are better prepared for disruptions, delivering a more reliable experience to users.

In the next chapter, we will implement chaos experiments on the IT infrastructure, which can be on-premises or cloud-native. We will also explore the in-built chaos engineering services that the most common cloud providers offer.

* * *

^([1](#ch06.xhtml_fn1).) Application used under the Apache License, Version 2.0\. The full text of the license is available at [https://www.apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0).

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 7Chaos Experiments with Infrastructure](#contents.xhtml_ch07a)

[Introduction](#contents.xhtml_sc2_84a)

In the previous chapter, we explored how we can apply the principles and practices of chaos engineering to microservices-based Kubernetes workloads running on a cloud-native environment. We learned how chaos experiments can help validate if the built-in resiliency measures of Kubernetes are adequate for business continuity. We also learned how chaos experiments can suggest optimizations for the Kubernetes deployment manifests. In this chapter, we discuss chaos experiments for the IT infrastructure, primarily compute, networks, and storage.

Most of the large organizations use public cloud infrastructure, mainly from the three top providers – Amazon Web Services (AWS), Google Cloud Platform (GCP), and Microsoft Azure. However, regulated organizations in some sectors, for example, the financial and healthcare sectors, have obligations to host all the infrastructure on-premises, which means companies’ own data centers. The approach to using chaos engineering for the infrastructure components may slightly vary based on whether the infrastructure is cloud-native or on-premises. The main variation lies in managed chaos engineering services available in the top three cloud-native environments, except for GCP at the time of this writing.

[Structure](#contents.xhtml_sc2_85a)

This chapter consists of the following topics:

*   Primer on IT infrastructure
*   Use cases
*   Chaos engineering tools for infrastructure
*   Python chaos toolkit
*   Cloud-native solutions
*   Python script

[Objectives](#contents.xhtml_sc2_86a)

By the end of this chapter, you will know how to plan and execute chaos experiments on compute, networks, and storage infrastructure hosted on public cloud as well as on-premises environments. You will also gain an understanding of the cloud-native chaos engineering managed services and how to encapsulate those services within your Python application landscape.

[Primer on IT infrastructure](#contents.xhtml_sc2_87a)

IT infrastructure forms the backbone of businesses and organizations, supporting everything from daily operations to large-scale data processing. At its core, IT infrastructure consists of three essential components: compute, networks, and storage. These elements work together to process, transmit, and store data efficiently, ensuring that applications and systems run smoothly.

[Compute](#contents.xhtml_sc3_88a)

Compute refers to the resources that perform the processing tasks required by applications, services, and data analytics. This typically includes physical or Virtual Machines (VMs), servers, and CPUs/GPUs. [Table 7.1](#ch07.xhtml_tab7-1) draws a comparison between cloud-native and on-premises compute resources:

| Parameter | On-premises | Cloud-native |
| Infrastructure | Organizations invest in physical servers housed in data centers or server rooms. These machines are dedicated to running applications, processing data, and executing business tasks. | In the cloud, compute resources are virtualized and hosted by third-party providers like AWS, Microsoft Azure, or Google Cloud. These resources can be dynamically allocated based on demand. |
| Cost | Initial Capital Expenditure (CapEx) is high because businesses need to buy and maintain the hardware. Additionally, there is the cost of energy, cooling, and facilities. | Cloud compute operates on a pay-as-you-go (OpEx) model, allowing businesses to pay only for the resources they use. No upfront hardware investment is required. |
| Performance | Organizations can customize hardware configurations to optimize performance for specific workloads, such as High-Performance Computing (HPC) or AI/ML tasks. | Cloud providers offer a wide range of instance types with various CPU/GPU configurations optimized for different workloads, from general-purpose VMs to specialized compute engines for AI/ML. |
| Scalability | Limited. Scaling on-premises infrastructure can take weeks or months, as it involves purchasing new hardware and configuring it. | Near-instantaneous. Cloud infrastructure can scale up or down within minutes, offering elasticity for spikes in demand. |

Table 7.1: Comparison of On-premises and Cloud-native Compute Infrastructure

In 2021, Netflix reported using over 150,000 compute instances across AWS regions to handle its massive data processing needs. In contrast, a medium-sized business may have only a few dozen physical servers on-premises, which would struggle to handle sudden spikes in traffic.

[Networks](#contents.xhtml_sc4_89a)

Networks enable communication between devices, systems, and data centers. They are essential for data transmission, ensuring that information flows seamlessly between users, applications, and services. Refer to [Table 7.2](#ch07.xhtml_tab7-2) for a comparison between on-premises and cloud-native network solutions:

| Parameter | On-premises | Cloud-native |
| --- | --- | --- |
| Infrastructure | Local Area Networks (LAN) and Wide Area Networks (WAN) are typically managed internally, connecting physical servers and storage within the company’s premises. IT teams oversee switches, routers, and firewalls. | Cloud providers offer global network infrastructure that spans multiple regions and data centers. Services like AWS Virtual Private Cloud (VPC) or Azure Virtual Network allow businesses to create isolated networks in the cloud. |
| Cost | Significant investment in networking hardware, including routers, switches, and load balancers, as well as ongoing maintenance and upgrades. | Networking costs in the cloud are variable and tied to data transfer. For example, AWS charges for outbound data transfer, which can add up depending on the volume of traffic. |
| Performance | On-premises networks can offer high-speed, low-latency connections within a localized environment. This is ideal for latency-sensitive applications like financial trading platforms or high-throughput databases. | Cloud networks often feature high-bandwidth, low-latency connections between cloud regions, ensuring fast data transfers for global applications. However, accessing cloud resources from a remote office can introduce latency depending on network congestion and routing. |
| Security | More control over security protocols and access management, as the entire network is internal. However, this also means IT teams bear full responsibility for preventing cyber threats. | Cloud providers offer advanced security features like network isolation, encryption, and traffic monitoring. However, organizations still share responsibility for securing their data and configuring networks properly. |

Table 7.2: Comparison of On-premises and Cloud-native Network Infrastructure

AWS has a global network infrastructure that spans over 25 regions and 80 availability zones, with network speeds ranging from 10 Gbps to 100 Gbps between data centers. In contrast, an on-premises network might cap out at 10 Gbps for internal connections, with external connections depending on ISP limitations.

[Storage](#contents.xhtml_sc3_90a)

Storage refers to where and how data is saved and retrieved. Organizations deal with vast amounts of data—from customer records to transaction logs—and need reliable, scalable storage systems. You can refer to [Table 7.3](#ch07.xhtml_tab7-3) for a comparison between on-premises and cloud-native storage solutions:

| Parameter | On-premises | Cloud-native |
| Infrastructure | Typically includes storage arrays, Network-Attached Storage (NAS), or Storage Area Networks (SAN). Storage can be Hard Disk Drive (HDD) based or Solid State Drive (SSD)based, depending on performance requirements. | Cloud storage solutions like AWS S3, Azure Blob Storage, or Google Cloud Storage provide virtually limitless storage capacity. Data is replicated across multiple data centers for redundancy. |
| Cost | High initial cost for purchasing storage hardware and implementing redundancy and backups. Managing these systems also requires specialized skills. | Storage is billed based on usage, offering flexibility and lower upfront costs. However, frequent data retrieval or high data transfer volumes can increase costs significantly. |
| Scalability | Limited. Expanding storage requires physical hardware upgrades, which take time and can be expensive. The business must also account for future storage needs, often resulting in overprovisioning. | Infinite scalability. Cloud storage automatically adjusts to growing data volumes, making it ideal for businesses that expect their data needs to grow significantly. |
| Backup/ Recovery | Backup solutions must be maintained internally, and recovery can be slower in case of hardware failure. | Cloud storage offers built-in replication and backup solutions. For example, AWS S3 automatically stores copies of data across different regions, offering high durability rates of 99.999999999% (11 nines). |

Table 7.3: Comparison of On-premises and Cloud-native storage infrastructure

Pinterest stores over 100 petabytes of data on AWS S3\. For an on-premises solution, this would require purchasing and managing hundreds of physical storage devices, along with the space, power, and cooling requirements that come with it.

From a practical standpoint, many organizations are adopting hybrid approaches—leveraging both on-premises and cloud-native solutions to optimize costs, performance, and security based on specific workloads.

[Use cases](#contents.xhtml_sc2_91a)

Following are the common use cases of chaos engineering for infrastructure:

*   Compute: In the realm of compute, chaos engineering is used to test the resilience of server resources, virtual machines, and containers that power applications. By introducing failure scenarios such as CPU throttling, random server shutdowns, or container crashes, you can evaluate how well your infrastructure handles unexpected events like high traffic spikes or hardware malfunctions. For example, simulating a sudden spike in CPU usage can reveal whether auto-scaling policies for cloud instances are properly configured to prevent downtime. Similarly, shutting down critical VMs helps verify failover mechanisms and redundancy strategies, ensuring that critical applications can seamlessly transition to backup resources. Chaos experiments on compute assets help ensure that workloads remain stable and can recover swiftly from unpredictable incidents, minimizing the impact on end-users.
*   Networks: Chaos engineering applied to networks focuses on testing the robustness of communication channels that connect various parts of the infrastructure. Common experiments involve introducing latency, dropping packets, or simulating network partitions to observe how distributed applications handle degraded connectivity or complete network outages. For instance, adding artificial latency between data centers can test the effectiveness of load balancers and verify if applications can still provide consistent performance during such events. Network partitioning experiments, where certain parts of a network are isolated, help determine if microservices can continue functioning independently or degrade gracefully. By simulating these network disruptions, you can identify weaknesses in the network architecture and optimize routing protocols and traffic distribution strategies to ensure high availability.
*   Storage: Chaos engineering in storage environments focuses on testing data durability, availability, and performance under failure conditions. This can involve simulating disk failures, introducing delays in I/O operations, or corrupting data to assess how effectively storage systems can recover and protect data. For example, you can deliberately introduce slow reads and writes to test the impact on database performance or simulate the failure of a primary storage node to verify the effectiveness of failover to secondary systems. Another common use case is testing how well data replication processes work under failure, ensuring that backup strategies prevent data loss. These experiments validate the resilience of storage architectures, such as Redundant Array of Independent Disks (RAID) setups or cloud-based storage solutions, ensuring data remains accessible and consistent during outages or hardware malfunctions.

[Chaos engineering tools for infrastructure](#contents.xhtml_sc2_92a)

The following table, [Table 7.4](#ch07.xhtml_tab7-4), describes tools that you can use to run chaos experiments on infrastructure assets:

| Tool | Description | Primary language |
| Chaos toolkit | An open-source toolkit for chaos engineering that allows running chaos experiments on public cloud infrastructure through its extensions. | Python |
| Chaos Monkey | Randomly terminates instances to test auto-scaling and failover. | Java |
| Toxiproxy | Simulates network failures like latency and disconnections; primarily for testing service-to-service communication. | Go |
| Mangle | Designed by VMware that simulates resource outages in VMs, containers, and networks. | Java |
| AWS Fault Injection Simulator (FIS) | Managed chaos engineering service from AWS. Injects failure scenarios in AWS environments; simulates EC2 failures, Relational Database Service (RDS) I/O errors, network disruptions. | AWS SDK |
| Azure Chaos Studio | Azure native / managed chaos engineering service for Azure environments. Simulates chaos by VM crashes, storage I/O delays, and network outages. | Azure SDK |

Table 7.4: Chaos Tools for Infrastructure

[Python chaos toolkit](#contents.xhtml_sc2_93a)

As explained in the previous chapters, the Python chaos toolkit is an open-source toolkit that simplifies the process of conducting chaos engineering experiments. It provides a framework for defining, executing, and analyzing chaos experiments in a structured and repeatable manner.

For various cloud providers, the toolkit has specific extensions. For example, for AWS, the extension is called chaostoolkit-aws. Let us configure an environment to use the AWS extension with the chaos toolkit.

[Environment setup for Amazon Web Services](#contents.xhtml_sc3_94a)

To set up the environment for running chaos experiments on AWS infrastructure, let us utilize an Auto Scaling Group (ASG). An ASG on AWS is designed to maintain a specified number of desired VMs by automatically provisioning new VMs when an existing VM is deemed unhealthy. We will use chaos experiments to validate if the auto-provisioning functionality of ASG is adequate to maintain the resilience of workloads running on AWS VMs.

There are two core elements of this environment, which are as follows:

*   AWS account with access to AWS console and Command-Line Interface (CLI). The AWS account needs sufficient permissions to work with EC2 instances and ASG. Usually, AWS managed AmazonEC2FullAccess and AutoScalingFullAccess ought to be sufficient but refer to the AWS documentation for the latest information on required permissions.

    | Note: To keep the instructions simple, we will primarily use AWS console. We will also use AWS CLI to configure AWS credentials with the AWS SDK. If you are interested in using Infrastructure-as-Code (IaC), you can configure these instructions with IaC tools like AWS CloudFormation or Terraform as well. |

*   Local computer with Python and chaos toolkit installed. We will use the AWS extension of the chaos toolkit to work with AWS infrastructure.

For this experiment, let us create an ASG with a minimum of two and maximum three EC2 instances (VMs). That is, the ASG is configured to ensure a minimum of two instances at any time. Refer to the following figure:

![](images/Figure_7.1.png)

Figure 7.1: AWS Auto Scaling Group Configuration

The default AutoScaling dashboard on AWS CloudWatch shows the instances are up and running as per the defined configuration.

![](images/Figure_7.2.png)

Figure 7.2: AWS Autoscaling Dashboard on CloudWatch

The next step is to configure the chaos toolkit on the local system so that we can run chaos experiments on the ASG. The chaos toolkit requires authentication to work with the remote systems, in this case, the AWS infrastructure. We can either use environment variables to store the AWS account credentials or create an AWS configuration file (usually ~/.aws/config). The chaos experiment will fetch the credentials dynamically during runtime. However, the AWS region must be specified directly in the experiment file.

Let us follow a step-by-step process and configure this setup in a virtual environment for this chapter:

1.  Open Visual Studio (VS) Code editor.
2.  Open a Terminal window in VS Code by clicking Terminal | New Terminal.
3.  Select a profile using the + sign at the top right corner of the Terminal window. Select Git Bash  for Windows systems or Terminal for Mac or Linux systems. Refer to [Figure 7.3](#ch07.xhtml_fig7-3):

    ![](images/Figure_7.3.png)

    Figure 7.3: Git Bash Terminal in VS Code for Windows

    If you do not see Git Bash as an option on your Windows system, download it from Git’s official website ([https://git-scm.com/download/win](https://git-scm.com/download/win)) and follow this step again:

4.  Create a new directory to work with chaos toolkit code examples in this chapter and cd into it:

    $ mkdir code-examples

    $ cd code-examples

5.  Install the virtualenv package using pip if it is not already installed and create a new virtual environment, venv:

    $ pip install virtualenv

    $ virtualenv venv

6.  For Mac or Linux systems, activate the virtual environment using the following command:

    $ source venv/bin/activate

    This will activate the virtual environment and you will see (venv) prefix in your terminal prompt.

7.  For Windows systems, activate the virtual environment using the following command:

    $ source venv\Scripts\activate

    This will activate the virtual environment and you will see (venv) prefix in the terminal prompt.

8.  Install the chaos toolkit and the Kubernetes extension:

    $ pip install -U chaostoolkit

    Collecting chaostoolkit

    Using cached chaostoolkit-1.19.0-py3-none-any.whl.metadata (5.8 kB)

    … [truncated]

    … [truncated]

    Downloading urllib3-2.2.3-py3-none-any.whl (126 kB)

    Installing collected packages: zipp, urllib3, pyyaml, python-json-logger, idna, colorama, charset-normalizer, certifi, requests, importlib-metadata, click, click-plugins, chaostoolkit-lib, chaostoolkit

    Successfully installed certifi-2024.8.30 chaostoolkit-1.19.0 chaostoolkit-lib-1.44.0 charset-normalizer-3.3.2 click-8.1.7 click-plugins-1.1.1 colorama-0.4.6 idna-3.10 importlib-metadata-8.5.0 python-json-logger-2.0.7 pyyaml-6.0.2 requests-2.32.3 urllib3-2.2.3 zipp-3.20.2

9.  Install the AWS extension for the chaos toolkit:

    $ pip install -U chaostoolkit-aws

    Collecting chaostoolkit-aws

    Downloading chaostoolkit_aws-0.35.1-py3-none-any.whl.metadata (15 kB)

    … [truncated]

    … [truncated]

    Using cached six-1.16.0-py2.py3-none-any.whl (11 kB)

    Installing collected packages: six, jmespath, python-dateutil, aws-requests-auth, botocore, s3transfer, boto3, chaostoolkit-aws

    Successfully installed aws-requests-auth-0.4.3 boto3-1.35.19 botocore-1.35.19 chaostoolkit-aws-0.35.1 jmespath-1.0.1 python-dateutil-2.9.0.post0 s3transfer-0.10.2 six-1.16.0

10.  Verify the installation:

    $ chaos info core

    If the chaos info command displays CLI and Core library versions like shown below, the installation is successful:

    NAME VERSION

    CLI 1.19.0

    Core library 1.44.0

Next, ensure that you have created an AWS configuration profile for supplying account credentials to the experiment file. Follow the official AWS documentation for more details (Authenticate with IAM user credentials - AWS Command Line Interface (amazon.com)) and create a profile named chaos for this experiment. For example, the profile configuration file may look like the following:

[profile chaos]

output = json

aws_access_key_id = AK****************7V

aws_secret_access_key = My************************************kE

This step concludes the environment setup. Next step is to set the context and follow the chaos engineering workflow.

Run chaos experiments

We will follow the chaos experiment implementation journey discussed in previous chapters. Refer to [Figure 7.4](#ch07.xhtml_fig7-4):

![](images/Figure_7.4_(1).png)

Figure 7.4: Chaos Implementation Journey

[Set the context](#contents.xhtml_sc4_95a)

The ASGs in AWS automatically manage the lifecycle of EC2 instances by scaling in or out based on demand. In this chaos experiment, we are using the chaos toolkit to simulate the failure of EC2 instances within an ASG to observe how the system responds and whether the ASG correctly launches new instances to replace the terminated ones. The experiment is designed to test the fault tolerance of the ASG and ensure that the application running on EC2 instances can recover gracefully from infrastructure disruptions, validating that the Auto Scaling mechanism works as expected under stress.

[Following the chaos engineering workflow](#contents.xhtml_sc4_96a)

Having set the context, let us now move to the following chaos engineering workflow:

1.  Define a measurable steady state (A): Defining a measurable steady state is critical to understanding the normal behavior of the system and to detect deviations when chaos is introduced. For the ASG experiment, let us define the steady state based on ASG’s design principle that can automatically create a new EC2 instance to keep the defined desired state, which is three minimum instances. If we induce chaos by randomly deleting an instance, the ASG should be able to create a new instance to keep the infrastructure resilient.

    To keep the defined state measurable, let us hypothesize that the new instance will be initialized within 300 seconds, which correlates with the health check grace period configured on the ASG.

2.  Formulate potential failure scenarios (B): The potential failure scenario in this case is an instance in the ASG crashing and causing disruption to the infrastructure resilience, potentially impacting the business transactions.
3.  Hypothesize A against B: Let us hypothesize that should the potential failure scenario (B) occur, the defined steady state (A) will hold true. That is, a new instance will be initialized within 300 seconds.
4.  Design the chaos experiment: One of the key aspects in designing a chaos experiment is to be able to monitor how the experiment is impacting the steady state. Therefore, it is essential to ensure that monitoring capability is in place to monitor the functioning of chaos experiments.
5.  Execute the chaos experiment: In the VS Code editor, create a new file named, experiment.json and add the following code. Ensure that you are in the code-examples directory of this chapter and that the virtual environment is enabled:

    {

    "version": "1.0.0",

    "title": "Terminate an EC2 instance in an Auto Scaling Group",

    "description": "Simulate the termination of an EC2 instance in an ASG and verify it is replaced.",

    "tags": ["aws", "ec2", "asg", "resilience"],

    "configuration": {

    "aws_profile_name": "chaos",

    "aws_region": "ap-southeast-1"

    },

    "steady-state-hypothesis": {

    "title": "The Auto Scaling Group has a desired number of instances running",

    "probes": [

    {

    "type": "probe",

    "name": "check_desired_equals_healthy",

    "tolerance": true,

    "provider": {

    "type": "python",

    "module": "chaosaws.asg.probes",

    "func": "desired_equals_healthy",

    "arguments": {

    "asg_names": ["asg-chaos"]

    }

    }

    }

    ]

    },

    "method": [

    {

    "type": "action",

    "name": "terminate_random_instances_asg",

    "provider": {

    "type": "python",

    "module": "chaosaws.asg.actions",

    "func": "terminate_random_instances",

    "arguments": {

    "asg_names": ["asg-chaos"],

    "instance_count": 1

    }

    },

    "pause": {

    "after": 300

    }

    }

    ],

    "rollbacks": [

    {

    "type": "action",

    "name": "rollback_terminate_random_instances",

    "provider": {

    "type": "python",

    "module": "chaosaws.asg.actions",

    "func": "terminate_random_instances",

    "arguments": {

    "asg_names": ["asg-chaos"],

    "instance_count": 1

    }

    }

    }

    ]

    }

    This chaos experiment is designed to simulate the termination of an EC2 instance within an ASG and verify that the ASG can automatically replace the instance. Before initiating the experiment, the steady-state hypothesis checks whether the ASG is functioning as expected, confirming that the number of healthy instances matches the desired capacity. This ensures the system is stable before proceeding with the test. The core of the experiment involves randomly terminating an EC2 instance within the specified ASG (asg-chaos), followed by a 300-second pause to observe how the ASG responds. During this time, the ASG should detect the instance termination and launch a replacement, demonstrating its self-healing capability.

    In the Terminal window of the VS Code editor, execute the experiment with the chaos run command specifying the experiment.json file, and you will see an output similar to the following:

    $ chaos run experiment.json

    [2024-09-17 20:33:37 INFO] Validating the experiment's syntax

    [2024-09-17 20:33:37 INFO] Experiment looks valid

    [2024-09-17 20:33:37 INFO] Running experiment: Terminate an EC2 instance in an Auto Scaling Group

    [2024-09-17 20:33:37 INFO] Steady-state strategy: default

    [2024-09-17 20:33:37 INFO] Rollbacks strategy: default

    [2024-09-17 20:33:37 INFO] Steady state hypothesis: The Auto Scaling Group has a desired number of instances running

    [2024-09-17 20:33:37 INFO] Probe: check_desired_equals_healthy

    [2024-09-17 20:33:40 INFO] Steady state hypothesis is met!

    [2024-09-17 20:33:40 INFO] Playing your experiment's method now...

    [2024-09-17 20:33:40 INFO] Action: terminate_random_instances_asg

    [2024-09-17 20:33:43 INFO] Steady state hypothesis: The Auto Scaling Group has a desired number of instances running

    [2024-09-17 20:33:43 INFO] Probe: check_desired_equals_healthy

    [2024-09-17 20:33:44 INFO] Steady state hypothesis is met!

    [2024-09-17 20:33:44 INFO] Let's rollback...

    [2024-09-17 20:33:44 INFO] Rollback: rollback_terminate_random_instances

    [2024-09-17 20:33:44 INFO] Action: rollback_terminate_random_instances

    [2024-09-17 20:33:47 INFO] Experiment ended with status: completed

6.  Analyze results and identify issues: Looking closely at the output of the chaos run command in the previous step, we can see that the steady-state hypothesis is met. That is, the ASG was able to initialize another instance within 300 seconds to continue to meet the desired state of three instances.

    On the cloud console | EC2 instances page, we can see that as soon as one instance was terminated, ASG started initializing another instance. Refer to [Figure 7.5](#ch07.xhtml_fig7-5).

    ![](images/Figure_7.5.png)

    Figure 7.5: EC2 Instance Terminating and Initializing States

    On the CloudWatch monitoring console, we can see no impact on the average number of instances. However, the dashboard does show a spike in the terminating panel. We can also see a temporary spike in the total number of instances, indicating more than three instances. It shows how quickly ASG responded to the disruption. Refer to [Figure 7.6](#ch07.xhtml_fig7-6):

    ![](images/Figure_7.6.png)

    Figure 7.6: AWS CloudWatch AutoScaling dashboard

7.  Remediate the identified issues: Since the experiment did not reveal any weaknesses against the hypothesis, no remediation steps are required for this experiment.

[Optimize monitoring](#contents.xhtml_sc4_97a)

The default AutoScaling dashboard on CloudWatch service has all the foundational elements of a good monitoring dashboard. However, a more optimized practice would be adding the most important panels, like the current and desired number of instances to the main dashboard or the central monitoring system.

Secondly, ensure that alerting is configured properly. Create alerts for significant events, such as instance terminating or high resource utilization, and link these alerts to appropriate notification channels like email, Slack, or PagerDuty. This setup guarantees that the team is promptly notified of critical issues, enabling a swift response to minimize impact.

[Cloud-native solutions](#contents.xhtml_sc2_98a)

Though this book is about chaos engineering with Python, it is essential to cover cloud-native solutions for chaos engineering.

[AWS Fault Injection Simulator](#contents.xhtml_sc3_99a)

AWS Fault Injection Simulator (FIS) is a fully managed service from AWS that allows you to run chaos engineering experiments on your cloud infrastructure. It is designed to help you identify and address weaknesses in your applications and systems by intentionally injecting faults and monitoring how the infrastructure responds. FIS makes it easy to simulate real-world failures, such as instance terminations, network latency, or throttled disk performance, all within a controlled and safe environment.

Let us discuss the use cases of FIS:

*   Testing Auto Scaling: One of the primary uses of FIS is to test how auto-scaling mechanisms behave during failure events. For example, you can terminate EC2 instances in an ASG and observe if new instances are spun up to maintain application availability. It is the same experiment we implemented using the Python chaos toolkit.
*   Simulating network latency: FIS can introduce network latency to test how resilient distributed systems are when there is a delay in communication between services.
*   Validating backup and recovery: You can simulate an instance or service failure to ensure that backup systems kick in as expected and data recovery occurs seamlessly.
*   Stress testing: By simulating resource constraints such as CPU or memory stress, FIS helps you validate how your applications behave under peak load conditions.

FIS enables you to safely experiment on production or pre-production environments by simulating failures that are typical in cloud-native environments. It provides real-time visibility into how systems behave when components fail, ensuring that organizations can build resilient, self-healing systems. Cloud-native architectures, which typically consist of distributed services running on auto-scaling, event-driven infrastructure, can be vulnerable to failures in various layers. FIS provides a mechanism to simulate those failures, observe system behavior, and improve infrastructure robustness, particularly for mission-critical applications.

Unlike the Python Chaos Toolkit, AWS FIS is a fully managed service and is tightly integrated into the AWS ecosystem. FIS operates specifically within AWS environments, making it ideal for organizations that rely exclusively on AWS infrastructure. It offers built-in actions like terminating EC2 instances, manipulating RDS or Elastic Block Store (EBS) resources, and throttling Lambda functions, all without needing custom code.

[Azure Chaos Studio](#contents.xhtml_sc3_100a)

Azure Chaos Studio is Microsoft Azure’s native chaos engineering service, allowing you to simulate faults and stress the Azure-based applications and services in a controlled manner. Chaos Studio is fully integrated into the Azure platform and can be used to inject various types of faults across different Azure resources, including VMs, App Services, databases, and Kubernetes clusters. It is designed to help you validate the resilience of the Azure cloud infrastructure by simulating failure scenarios and monitoring how systems recover from those disruptions.

The use cases of Azure Chaos Studio are as follows:

*   Service outage simulation: Azure Chaos Studio can simulate the failure of critical services, such as shutting down a virtual machine or introducing errors in Azure Kubernetes Services (AKS). This helps in testing how well disaster recovery plans and load balancers are configured.
*   Network failure testing: By simulating network outages or introducing network latency between services, Chaos Studio helps you understand how well your microservices handle communication failures.
*   Database failover: You can simulate a database failure to test whether failover mechanisms, such as Azure SQL replication or CosmosDB redundancy work as intended.
*   Resilience validation for Azure PaaS Services: Chaos Studio allows you to inject faults into Azure-managed services, such as Azure App Service or Azure Functions, to test how applications behave under stress or unexpected service behavior.

Azure Chaos Studio is specifically built for Azure-native cloud infrastructures. It enables you to test the cloud services under various fault conditions, thus validating the resilience of the applications and improving their fault tolerance. For cloud-native applications running on Azure, Chaos Studio helps identify weaknesses in distributed systems, enabling engineers to preemptively address issues that could cause downtime. By running chaos experiments directly in a cloud-native environment, you can validate the robustness of Azure’s built-in services, such as auto-scaling, availability zones, and traffic management features.

Chaos Studio offers fine-grained control over experiments and integrates deeply with other Azure services, providing real-time monitoring and logging through Azure Monitor and Application Insights. This makes it highly suitable for organizations fully invested in Azure and looking to streamline chaos experiments without additional overhead.

Azure Chaos Studio is similar to AWS FIS in that it is a fully managed, cloud-native service with deep integration into the Azure platform. It provides built-in fault injection actions specific to Azure resources, allowing you to run chaos experiments with minimal setup and without needing to write custom scripts. Like AWS FIS, Chaos Studio is tightly coupled with its respective cloud platform, limiting its scope to Azure services but offering a higher degree of native support and ease of use.

[Python script](#contents.xhtml_sc2_101a)

With Python’s vast library, you can use cloud-native solutions directly from within a Python program. For example, the FIS relies on pre-built templates. An example FIS template is as follows:

{

"description": "Terminate EC2 instances in an Auto Scaling Group",

"stopConditions": [

{

"source": "aws:cloudwatch:alarm",

"value": "CPUAlarm"

}

],

"targets": {

"EC2Instances": {

"resourceType": "aws:ec2:instance",

"selectionMode": "ALL",

"filters": [

{

"path": "tags.Name",

"values": ["test-instance"]

}

]

}

},

"actions": {

"terminateInstances": {

"actionId": "aws:ec2:terminate-instances",

"parameters": {},

"targets": {

"Instances": "EC2Instances"

}

}

}

}

You can use one of such templates directly in a Python program. For example, refer to the following code:

import boto3

import time

# Initialize the boto3 client for FIS

fis_client = boto3.client('fis')

experiment_template_id = 'experiment-template-id'

def start_fis_experiment(template_id):

"""

Starts an AWS FIS experiment based on a provided experiment template.

"""

try:

print(f"Starting AWS FIS experiment from template {template_id}...")

response = fis_client.start_experiment(

experimentTemplateId=template_id

)

experiment_id = response['experiment']['id']

print(f"Experiment started successfully. Experiment ID: {experiment_id}")

return experiment_id

except Exception as e:

print(f"Error starting experiment: {str(e)}")

return None

…

… [truncated]

…

The program makes use of the boto3 library to connect with the AWS infrastructure and run the experiment using FIS.

[Conclusion](#contents.xhtml_sc2_102a)

In this chapter, we explored how chaos engineering can be implemented for IT infrastructure. Since most of the organizations are using cloud infrastructure, we focused on one of the most used cloud providers, AWS. We did a deep dive into using the Python chaos toolkit and its AWS extension to run a chaos experiment on AWS infrastructure, targeting EC2 instances. We learned that AWS and Azure also provide managed chaos engineering services, which are tied closely to their ecosystems and provide a low-effort approach to implementing chaos experiments. However, being managed services, there is an element of cost associated with using those services. We also learned how managed services can be directly encapsulated in Python programs using Python’s vast library of binaries.

In the next chapter, we will look at extending CI/CD pipelines to include chaos experiments. By integrating chaos experiments directly within the CI/CD pipelines, we can ensure chaos experiments become a part of business-as-usual activities, providing resilient applications and infrastructure.

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 8Integrating Chaos Experiments into CI/CD Pipelines](#contents.xhtml_ch08a)

[Introduction](#contents.xhtml_sc2_103a)

In today’s fast-paced development environment, Continuous Integration/Continuous Deployment (CI/CD) pipelines are the backbone of software delivery. They automate the process of testing, building, and deploying applications, ensuring that code reaches production faster and with fewer errors.

In this chapter, we will explore the use case and benefits of integrating chaos experiments with CI/CD pipelines, taking chaos engineering automation to the next level. We will cover practical examples based on popular CI/CD tools and demonstrate how chaos experiments can be automated within the pipelines to preemptively uncover weaknesses. We will also showcase real-world use cases and share Python Chaos Toolkit code examples to help you integrate chaos experiments into software delivery pipelines effectively.

[Structure](#contents.xhtml_sc2_104a)

This chapter consists of the following topics:

*   Continuous Integration/Continuous Deployment refresher
*   Use case
*   Jenkins pipelines
*   Cloud-native environments
*   Elevating DevOps and SRE practices

[Objectives](#contents.xhtml_sc2_105a)

By the end of this chapter, you will have the knowledge and skills to integrate chaos engineering into CI/CD pipelines, enhancing the resilience and reliability of your systems. You will refresh your understanding of CI/CD fundamentals and explore the critical role these pipelines play in modern, fast-paced software delivery lifecycles. By understanding the value of embedding chaos experiments into CI/CD workflows, you will learn to proactively identify vulnerabilities and validate system stability under failure scenarios. Leveraging Jenkins as a CI/CD tool, you will gain practical insights into setting up the environment, running chaos experiments, and orchestrating these tests within existing workflows. Additionally, this chapter will guide you through integrating chaos engineering with cloud-native platforms like AWS, Azure, and GCP, utilizing their unique tools to test distributed, scalable applications. Finally, you will discover how these practices elevate DevOps collaboration and Site Reliability Engineering (SRE) principles, embedding resilience testing as a continuous and automated process to ensure your systems remain robust in real-world conditions.

[Continuous Integration/Continuous Deployment refresher](#contents.xhtml_sc2_106a)

CI/CD are foundational practices in modern software development, designed to enable fast, reliable, and consistent delivery of code changes. CI focuses on automatically integrating code from multiple developers into a shared repository, running automated tests to detect issues early, and ensuring a stable build. CD extends this by automating the deployment of code to various environments, from testing to production, ensuring quick delivery of new features and fixes. In today's fast-paced delivery lifecycles, CI/CD is critical for cloud-native and distributed environments, where applications are composed of microservices, frequently updated, and deployed across diverse infrastructures. These practices minimize manual intervention, reduce errors, and support agile workflows, enabling teams to focus on innovation. By integrating CI/CD pipelines, organizations achieve shorter development cycles, faster feedback, and higher quality releases, making them indispensable in a competitive, cloud-driven landscape.

Let us look at some of the common CI/CD tools that organizations adopt:

*   Jenkins: An open-source automation server for building, testing, and deploying code.
*   GitLab CI: A built-in CI/CD tool in GitLab used to manage all aspects of DevOps pipelines.
*   CircleCI: A cloud-based CI/CD service that automates testing and deployments.
*   GitHub Actions: Provides automation directly within GitHub repositories to build, test, and deploy code.

| Note: This list is not exhaustive, and there are several other tools and platforms for continuous deployment, as listed on the CNCF landscape website ([https://landscape.cncf.io/](https://landscape.cncf.io/)). |

[Use case](#contents.xhtml_sc2_107a)

Integrating chaos experiments into CI/CD pipelines brings a proactive approach to building resilient systems by embedding failure testing early in the development lifecycle. As infrastructure is increasingly managed as code (IaC), stored alongside application source code in repositories, it becomes easier to deploy both the infrastructure and application in isolated environments for chaos testing. For instance, a CI/CD pipeline can dynamically create a new Kubernetes namespace, deploy the same application and infrastructure stack as production, and run chaos experiments to simulate failures, such as pod disruptions, network latency, or resource exhaustion. This isolated environment limits the blast radius, ensuring experiments do not impact production while still providing realistic conditions. By testing resilience with this approach, you can automate chaos engineering, improving confidence in production environments with frequent runs.

For example, consider a Kubernetes environment defined via YAML manifests. During a pipeline run, a script can create a namespace chaos-testing, apply deployment manifests, and run a pod deletion chaos experiment. Refer to the following code:

apiVersion: apps/v1

kind: Deployment

metadata:

name: my-app

namespace: chaos-testing

spec:

replicas: 3

selector:

matchLabels:

app: my-app

template:

metadata:

labels:

app: my-app

spec:

containers:

- name: app-container

image: my-app-image:latest

Integrating this code into a CI/CD pipeline can create a limited blast radius with the chaos-testing namespace and then delete the namespace (along with all its resources) once the experiment is done. For example, see the following code given:

kubectl create namespace chaos-testing

kubectl apply -f deployment.yaml

chaos run chaos-experiment.json

kubectl delete namespace chaos-testing

Running chaos experiments like pod deletions (chaosk8s.pod.actions.delete_random_pod) or simulating network latency ensures the application’s resilience in real-world scenarios because the exact same production code is used for the chaos experiments as well. Such integration fosters continuous resilience validation, prevents regressions, and aligns with modern practices of immutable infrastructure and declarative configurations, making it a cornerstone of robust, scalable, and fault-tolerant cloud-native systems.

[Jenkins pipelines](#contents.xhtml_sc2_108a)

Jenkins is an open-source automation server that you can use to streamline software development and deployment processes. It is designed to help you implement CI/CD pipelines, enabling you to build, test, and deploy your projects quickly and efficiently. Jenkins takes care of tasks like pulling code from source code repositories, running tests, packaging the application, and deploying it to testing/staging and production environments.

With its extensive plugin ecosystem, you can easily integrate Jenkins with tools you already use, like Git for version control, Maven or Gradle for builds, and Kubernetes or Docker for deployment. Jenkins offers you two main ways to define your pipelines: Freestyle Jobs, which lets you configure tasks using a user-friendly interface, and Declarative Pipelines, where you write code (a Jenkinsfile) to define your pipeline stages. The Jenkinsfile allows you to store your pipeline configurations alongside your source code, making them version-controlled and collaborative. For example, you could write a pipeline to automate building, testing, and deploying a Java application:

pipeline {

agent any

stages {

stage('Build') {

steps {

sh 'mvn clean install'

}

}

stage('Test') {

steps {

sh 'mvn test'

}

}

stage('Deploy') {

steps {

sh './deploy.sh'

}

}

}

}

Jenkins is also highly scalable, making it a great fit for both small projects and large-scale systems. If you have multiple components to build, Jenkins can distribute the work across different nodes (agents), so one node might build your backend while another handles your frontend. This parallelism saves you time and makes your pipelines run faster.

As you adopt IaC practices, Jenkins can help you manage your infrastructure provisioning as part of your CI/CD pipeline. You can automate tasks like setting up test environments, deploying applications to Kubernetes clusters, or provisioning cloud resources with tools like Terraform. By incorporating these tasks into your pipeline, you will ensure consistency and reproducibility in how your infrastructure is deployed, just like your application code.

For example, you might use a Jenkins pipeline to automatically provision a Kubernetes cluster with Terraform and deploy your application to it:

pipeline {

agent any

stages {

stage('Provision Infrastructure') {

steps {

sh 'terraform init && terraform apply -auto-approve'

}

}

stage('Deploy Application') {

steps {

sh 'kubectl apply -f k8s/deployment.yaml'

}

}

}

}

[Environment setup](#contents.xhtml_sc3_109a)

For this experiment, we will use Jenkins as the CI/CD tool and Python chaos toolkit for the chaos experiments. We will first install and configure Jenkins and then install the Python chaos toolkit on the Jenkins server. Since we are going to target a Kubernetes cluster for the chaos experiment from within the Jenkins pipeline, we will also install the chaos toolkit Kubernetes extension.

Let us follow a step-by-step process for this setup:

1.  Ensure you have a server with Docker installed.
2.  Install Jenkins as a Docker container:

    docker run -p 8080:8080 -p 50000:50000 jenkins/jenkins:lts

3.  Launch the Jenkins server via the web browser on port 8080. For example, launch [http://localhost:8080](http://localhost:8080).
4.  Install the following required plugins once Jenkins is successfully running:
    1.  Pipeline: To enable Jenkins Pipelines.
    2.  Git: To clone repositories from GitHub or other Git servers.
    3.  Python: To execute Python scripts.
5.  Login to the Jenkins server via SSH and install Python and Python chaos toolkit with the Kubernetes extension:
    1.  Install Python with the following command:

        sudo apt update

        sudo apt install python3 python3-pip

    2.  Install Python toolkit with the following command:

        pip3 install chaostoolkit

    3.  Install the chaos toolkit Kubernetes extension:

        pip3 install chaostoolkit-kubernetes

This step concludes the environment setup with the assumption that you have a Kubernetes cluster configured in the same subnet as the Jenkins server.

[Run chaos experiments](#contents.xhtml_sc3_110a)

We will follow the chaos experiment implementation journey discussed in the previous chapters.

Refer to [Figure 8.1](#ch08.xhtml_fig8-1):

![](images/Figure8.1.jpg)

Figure 8.1: Chaos Implementation Journey

[Set the context](#contents.xhtml_sc4_111a)

This experiment aims to validate the resilience of an application running on a Kubernetes cluster by introducing chaos into its environment with a Jenkins pipeline. In this case, we simulate CPU stress on a Kubernetes pod to assess the application's ability to handle resource constraints, ensuring that potential weaknesses are identified and fixed. By integrating this chaos experiment into the Jenkins pipeline, you can continuously monitor and improve the robustness of your application, ensuring it can withstand real-world challenges in production environments.

[Follow the chaos engineering workflow](#contents.xhtml_sc4_112a)

Having set the context, let us now move to the chaos engineering workflow:

1.  Define a measurable steady state (A): The steady state for this experiment is defined by the application's performance and availability under normal conditions. Specifically, the application pod(s) should remain in a Running state, and the application's response time or service metrics should stay within acceptable limits. For example, the application should continue serving requests without any noticeable degradation in response times, and the Kubernetes pod running the application should maintain its healthy status with a stable CPU utilization.
2.  Formulate potential failure scenarios (B): In this experiment, the failure scenario involves simulating CPU stress on the application’s Kubernetes pod. The goal is to evaluate how the application behaves when the pod is subjected to high CPU consumption, which could occur during traffic spikes or resource contention in real-world scenarios. Other possible failures that could be explored in future experiments include memory stress, network latency, or pod failures.
3.  Hypothesize A against B: The hypothesis is that, despite the CPU stress (B), the application's steady state (A) should remain consistent. In other words, the Kubernetes pod should continue to run without crashing, and the application should still serve requests without significant performance degradation. If the system is resilient, the stress should not cause the application to fail or become unresponsive.
4.  Design the chaos experiment: We will use the Python chaos toolkit with the Kubernetes extension. The experiment will inject CPU stress into a specific Kubernetes pod, causing it to consume high CPU resources for a defined duration (e.g., 60 seconds). We will monitor the pod's health by checking the status of the pod and the CPU utilization during the experiment. Finally, after the stress period, the experiment will roll back by recovering the pod to its normal state or deleting the pod to allow Kubernetes to recreate it.
5.  Execute the chaos experiment: Create an experiments directory on the Jenkins server using the following command:

    mkdir -p /var/jenkins_home/chaos

    cd /var/jenkins_home/chaos

    Next, create a new file named chaos-experiment.json in the VS Code editor and add the following code:

    {

        "version": "1.0.0",

        "title": "Simulate CPU Stress on Kubernetes Pod",

        "description": "This experiment tests the application›s resilience by stressing CPU resources on a Kubernetes pod.",

        "tags": ["kubernetes", "resilience", "cpu-stress"],

        "steady-state-hypothesis": {

          "title": "Application remains functional under CPU stress",

          "probes": [

            {

              "type": "probe",

              "name": "pod-is-running",

              "provider": {

                "type": "python",

                "module": "chaosk8s.pod.probes",

                "func": "read_pod_status",

                "arguments": {

                  "name": "my-app-pod",

                  "namespace": "default"

                }

              },

              "tolerance": {

                "type": "equal",

                "value": "Running"

              }

            },

            {

              "type": "probe",

              "name": "app-health-check",

              "provider": {

                "type": "http",

                "url": "http://localhost:8000/app/health",

                "method": "GET"

              },

              "tolerance": {

                "type": "less_than",

                "value": 200

              }

            }

          ]

        },

        "method": [

          {

            "type": "action",

            "name": "inject-cpu-stress",

            "provider": {

              "type": "python",

              "module": "chaosk8s.pod.actions",

              "func": "exec_in_pod",

              "arguments": {

                "name": "my-app-pod",

                "namespace": "default",

                "container": "app-container",

                "command": ["stress", "--cpu", "4", "--timeout", "60"]

              }

            }

          }

        ],

        "rollbacks": [

          {

            "type": "action",

            "name": "recover-pod",

            "provider": {

              "type": "python",

              "module": "chaosk8s.pod.actions",

              "func": "delete_pod",

              "arguments": {

                "name": "my-app-pod",

                "namespace": "default"

              }

            }

          }

        ]

      }

    The experiment is structured with a steady-state hypothesis, which defines the expected normal behavior of the system. This includes ensuring that the Kubernetes pod remains in a Running state throughout the experiment and that the application continues to serve requests without significant degradation in response time. To validate this hypothesis, two probes are used. The first probe checks the status of the Kubernetes pod to confirm it remains healthy, while the second probe makes an HTTP request to the application’s health endpoint to ensure it is responsive within acceptable performance limits.

    To simulate the failure scenario, the experiment introduces CPU stress using the Linux stress tool. This action is executed within the application’s pod container, where the CPU is forced to handle a high load for a specified duration, such as 60 seconds. By observing the system's behavior during this period, the experiment assesses whether the application can handle resource constraints gracefully. A rollback mechanism is included to clean up after the experiment. Specifically, the targeted pod is deleted to allow Kubernetes to recreate it in its normal state, ensuring no residual effects from the chaos experiment.

    The expected outcomes of this experiment vary. A successful outcome occurs when the pod remains in a Running state and the application maintains its performance without crashing or significant degradation. Conversely, if the application becomes unresponsive or the pod crashes, these issues highlight areas requiring attention.

    Next, create a Jenkinsfile and add the following code:

    pipeline {

        agent any

        environment {

            CHAOS_TOOLKIT_HOME = "/usr/local/bin"

            KUBECONFIG = "/path/to/kubeconfig"

        }

        stages {

     stage('Setup Environment') {

                steps {

                    echo ‹Setting up Kubernetes cluster and application...›

     sh 'kubectl apply -f deployment.yaml'

                }

            }

     stage('Run Chaos Experiment') {

                steps {

                    echo ‹Running CPU stress experiment...›

     sh '''

                    export KUBECONFIG=${KUBECONFIG}

    chaos run chaos_experiment.json

                    ‹››

                }

            }

     stage('Analyze Results') {

                steps {

                    echo ‹Analyzing experiment results...›

     sh '''

                    # Define variables for logs and metrics locations

                    LOG_DIR=/var/logs/chaos

                    METRICS_FILE=/var/metrics/experiment_metrics.json

                    # Ensure the logs directory exists

    if [ ! -d "$LOG_DIR" ]; then

                        echo "Log directory does not exist: $LOG_DIR"

                        exit 1

                    fi

                    # Print recent logs

                    echo "Displaying recent logs from the chaos experiment:"

                    tail -n 50 $LOG_DIR/experiment.log || echo "No logs found"

                    # Check for metrics file and validate results

                    if [ -f "$METRICS_FILE" ]; then

                        echo "Analyzing metrics from: $METRICS_FILE"

                        # Example of checking for specific metrics

                        RESPONSE_TIME=$(jq '.response_time' $METRICS_FILE)

                        STATUS=$(jq '.status' $METRICS_FILE)

    echo "Response Time: $RESPONSE_TIME ms"

                        echo "Application Status: $STATUS"

    if (( $(echo "$RESPONSE_TIME > 200" | bc -l) )); then

                            echo "WARNING: Response time exceeds acceptable limits!"

                            exit 1

                        fi

                        if [ "$STATUS" != "healthy" ]; then

                            echo "ERROR: Application is not healthy!"

                            exit 1

                        fi

                    else

     echo "Metrics file not found: $METRICS_FILE"

                        exit 1

                    fi

                    echo "Chaos experiment analysis completed successfully."

                    ‹››

                }

            }

            stage(‹Cleanup›) {

                steps {

                    echo ‹Cleaning up resources...›

     sh '''

     kubectl delete namespace chaos-testing || true

                    ‹››

                }

            }

        }

        post {

            always {

                echo ‹Pipeline execution completed.›

            }

            failure {

     echo ‹Pipeline failed. Investigate the issues.›

            }

        }

    }

    The commands in the script are designed to analyze the results of the chaos experiment. First, it sets the paths for the log directory LOG_DIR and the metrics file METRICS_FILE for reuse throughout the process. The script then checks whether the log directory exists, exiting with an error if it does not. Next, it uses the tail command to display the last 50 lines of the experiment log, providing insights into the experiment's execution. If the metrics file is found, the script reads key performance indicators using jq, a JSON processor. It checks the response time to ensure it remains below an acceptable threshold (e.g., 200ms) and verifies that the application status is marked as "healthy." If the metrics do not meet the expected criteria, the script logs warnings or errors. Finally, if all checks pass, the script concludes with a success message; if any checks fail, it exits with an error code, signaling a failure to Jenkins.

    Once the pipeline runs, it generates an output similar to the following:

    [2024-10-29 10:15:23] INFO: Chaos experiment started for pod 'my-app-pod'

    [2024-10-29 10:15:25] INFO: Injecting CPU stress using 'stress --cpu 4 --timeout 60'

    [2024-10-29 10:15:28] INFO: Pod 'my-app-pod' successfully stressed for 60 seconds

    [2024-10-29 10:16:00] INFO: Monitoring pod status and application metrics

    [2024-10-29 10:16:05] INFO: Pod 'my-app-pod' status: Running

    [2024-10-29 10:16:10] INFO: Application health endpoint: 200ms response time, status: healthy

    [2024-10-29 10:16:15] INFO: Chaos experiment completed successfully

6.  Analyze results and identify issues: Looking at the output generated in the previous step, we can conclude that the hypothesis defined in step 3 holds true. In other words, the application maintained its steady state despite the CPU stress.
7.  Remediate the identified issues: Since no issues were identified, we can skip this step for this experiment.

By structuring the experiment as code, using tools like the chaos toolkit, and incorporating it into CI/CD pipelines, this approach demonstrates how chaos engineering can be automated effectively. It underscores the importance of validating both application and infrastructure resilience in today’s distributed, cloud-native environments.

However, in addition to simply automating chaos experiments with their own dedicated CI/CD pipelines, you can integrate chaos experiments early in the development cycle by enhancing the existing delivery pipelines. For example, you can add another stage in the pipeline that runs a chaos experiment in the staging environment and based on the outcome, moves forward with the production deployment.

[Cloud-native environments](#contents.xhtml_sc2_113a)

Integrating chaos experiments into cloud-native environments such as AWS, Azure, and GCP pipelines allows organizations to test and validate the resilience of their applications and infrastructure within the context of modern, distributed systems. These platforms provide robust tools and services that make implementing chaos engineering seamless as part of CI/CD pipelines. For instance:

*   On AWS, you can leverage services like AWS Fault Injection Simulator (FIS) to create controlled fault scenarios, such as introducing latency into a Relational Database Service (RDS) database or terminating EC2 instances within an Auto Scaling group. This can be triggered as a step in a CodePipeline or a Jenkins pipeline, ensuring fault injection tests are conducted with every deployment.
*   On Azure, tools like Azure Chaos Studio enable you to simulate disruptions such as high CPU or memory utilization on Virtual Machines or introduce network outages within an Azure Kubernetes Service (AKS) cluster. These chaos experiments can be linked with Azure DevOps pipelines to automate resilience validation during the delivery lifecycle.
*   Similarly, on GCP, tools like GCP’s Operations Suite (formerly Stackdriver) or third-party solutions like LitmusChaos can be used to inject faults into Google Kubernetes Engine (GKE) clusters or compute instances. For example, you can create a pipeline stage in Google Cloud Build that spins up a temporary environment, deploys the application, and executes chaos experiments such as randomly deleting pods or introducing network partitioning. By scoping experiments to ephemeral namespaces or isolated test environments, you limit the blast radius and ensure controlled testing.

Across all platforms, integrating chaos experiments directly into pipelines enables IaC practices where both application and infrastructure are validated simultaneously. For example, a pipeline might deploy a GKE cluster using Terraform, execute chaos experiments to validate resilience and proceed to deploy the application only if the environment passes the chaos tests. This approach ensures that both the infrastructure and application can withstand real-world conditions, enhancing overall system robustness.

[Elevating DevOps and Site Reliability Engineering practices](#contents.xhtml_sc2_114a)

Integrating chaos experiments into CI/CD pipelines represents a significant evolution in an organization's DevOps and SRE practices by embedding resilience testing directly into the software delivery lifecycle. This approach enables teams to validate the reliability, fault tolerance, and robustness of applications and infrastructure continuously and proactively rather than waiting for issues to emerge in production.

The following points go into more detail:

*   Shift-left resilience testing: Chaos experiments in CI/CD pipelines align with the DevOps principle of shifting left, where testing is conducted earlier in the development process. By introducing controlled faults during the build or staging phases, developers gain immediate feedback on how code changes impact system behavior under failure scenarios. This reduces the risk of undetected vulnerabilities making their way into production.
*   Automated resilience validation: Automation is central to DevOps, and chaos experiments in pipelines ensure that resilience testing is as consistent and repeatable as unit or integration tests. For example, a pipeline can deploy a Kubernetes application into an isolated namespace, execute a chaos experiment such as killing a pod or simulating high latency, and then evaluate metrics like response time and pod recovery. If the system fails these checks, the pipeline halts, preventing unstable deployments.
*   Increased collaboration: Chaos experiments encourage a culture of cross-functional collaboration. Developers, testers, and operations teams can work together to define steady-state metrics and acceptable tolerances. This shared responsibility fosters a deeper understanding of system dependencies and potential failure modes, improving communication and shared goals within the DevOps lifecycle.
*   Embedding reliability engineering: By integrating chaos experiments into CI/CD pipelines, organizations bring SRE principles such as reliability and availability into the early stages of development. SRE teams can define Service Level Objectives (SLOs) tied to chaos experiment outcomes, such as ensuring that response times remain within a defined range even under resource constraints or failures.
*   Resilience-as-Code: IaC practices, common in SRE workflows, align perfectly with chaos engineering. For example, when deploying infrastructure with Terraform, chaos experiments can test its robustness by simulating failure scenarios like instance termination in an Auto Scaling group or network partitioning in a multi-region architecture. This ensures that infrastructure components meet reliability standards before going live.
*   Proactive incident prevention: Continuous chaos experimentation reduces the likelihood of incidents by uncovering potential weaknesses during development and staging. For instance, an experiment might simulate database connection failures in a test environment, allowing engineers to optimize connection pool handling or retry mechanisms before such failures occur in production. This proactive approach strengthens incident management and reinforces organizational resilience.
*   Better monitoring and observability: Integrating chaos experiments with CI/CD pipelines improves the organization's monitoring and observability capabilities. As experiments run, metrics such as CPU usage, memory consumption, response times, and error rates are collected and analyzed. This data helps refine monitoring dashboards and alerts, ensuring they are calibrated to detect and respond to real-world failure conditions effectively.

Integrating chaos experiments into CI/CD pipelines ensures that resilience becomes a first-class citizen in the software delivery lifecycle. It prevents regressions by validating that every change aligns with reliability goals, encourages collaboration by bridging development and operations teams, and strengthens overall system observability and incident management. By proactively addressing failure scenarios, organizations can significantly improve uptime, meet SLOs, and build customer trust through dependable and resilient systems.

[Conclusion](#contents.xhtml_sc2_115a)

In this chapter, we explored the transformative potential of integrating chaos engineering into CI/CD pipelines, providing a roadmap for building resilient, fault-tolerant systems. Starting with a refresher on CI/CD, we revisited its importance in modern software delivery, emphasizing how continuous integration and deployment enable rapid, reliable development cycles. We then delved into the practical and strategic use cases of embedding chaos experiments into these pipelines, highlighting their role in proactively uncovering weaknesses and enhancing the stability of applications and infrastructure. A deep dive into Jenkins showcased its flexibility and power as a CI/CD tool, detailing how it can orchestrate chaos experiments alongside traditional build and deployment processes. We also explored the integration of chaos engineering within cloud-native environments, including AWS, Azure, and GCP. Finally, we discussed how these practices elevate DevOps and SRE approaches, embedding resilience testing into the software delivery lifecycle. By aligning chaos experiments with infrastructure-as-code and proactive incident prevention, organizations can foster collaboration, improve observability, and ensure that reliability remains a cornerstone of their development processes.

In the next chapter, we will discuss how chaos engineering culture can be embedded with DevOps and SRE practices and how organizations can measure the maturity and effectiveness of their chaos engineering implementation.

Join our book’s Discord space

Join the book's Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 9Embedding Chaos Engineering Culture](#contents.xhtml_ch09a)

[Introduction](#contents.xhtml_sc2_116a)

In the previous chapters, we have focused on the technical implementation of chaos experiments. However, in the world of chaos engineering, it is not just about experiments and technology; it is about fostering a mindset and culture that embraces resilience and continuous learning. In this chapter, we will explore the importance of building a culture of chaos engineering within an organization and explore how the culture benefits both the organization as a whole and the individuals responsible for its technical operations, such as DevOps engineers and Site Reliability Engineers (SREs). In addition, we also look at how to measure the success of chaos engineering and continue to mature chaos engineering practices.

[Structure](#contents.xhtml_sc2_117a)

This chapter is structured into the following topics:

*   Importance of  culture
*   Overview of DevOps and SRE practices
*   Embedding chaos engineering culture with DevOps and SRE
*   Challenges and mitigation strategies
*   Measuring chaos engineering success
*   Sustaining the chaos engineering culture

[Objectives](#contents.xhtml_sc2_118a)

Our objectives for this chapter are two-fold. First, to understand why focusing on culture is paramount for organizations and individuals in DevOps and SRE roles. We explore the pitfalls of neglecting culture and highlight how chaos engineering culture enables autonomy, responsibility, and effective collaboration. Secondly, we provide actionable insights for embedding chaos engineering culture within DevOps and SRE practices. By uniting theory with execution, we offer strategies to cultivate this culture, making it an integral part of organizational DNA.

Through a comprehensive exploration of challenges, mitigation strategies, and measurement techniques, you will be able to identify the tools needed to navigate the complex journey of nurturing and sustaining a culture of chaos engineering. By understanding the strategic, tactical, and cultural KPIs and recognizing the long-term sustainability practices, you can embark on a transformative path toward building resilient systems and fostering a culture that thrives on embracing chaos engineering.

[Importance of culture](#contents.xhtml_sc2_119a)

In today's rapidly evolving technological landscape, where internet-based services power the world economy, downtime and failures can have significant financial and reputational consequences. Organizations must shift their perspective on how they handle application and infrastructure resilience. The journey towards a culture of chaos is not just a matter of adopting new tools and platforms; it is about fostering a mindset that values resilience, experimentation, and continuous improvement.

Focusing on culture is important because an apt culture promotes autonomy without having the management team to micro-manage and track people. That saves valuable time for the management and promotes a sense of responsibility and accountability in teams. Without a culture that promotes chaos engineering, DevOps teams are likely to spend more time in reactive problem-solving. In other words, teams are likely to stay engaged in firefighting, trying to resolve production incidents for most of their productive hours. That often leads to negative productivity, high technical debt, and a negative impact on user experience. In addition, the mid-to-long-term effects of such consistent work create low morale for teams and a high attrition rate for organizations.

So what does a culture of chaos engineering look like, you may wonder. The following points describe key characteristics of a culture that promotes chaos engineering:

*   Proactive mindset: An apt culture for chaos engineering encourages a proactive approach to identifying weaknesses before they turn into critical production incidents. DevOps and SRE teams actively seek out potential failure points and simulate scenarios to uncover vulnerabilities, making it possible to address them before they can cause real production downtimes. It is important to remember that the number of production incidents that can be prevented with chaos engineering largely depends on the kind of chaos experiments that teams run and the measures that teams take to address the identified vulnerabilities.
*   Regular chaos experimentation: Chaos experiments are not seen as occasional, need-based events but rather a regular part of the development lifecycles (agile development, DevOps pipelines, etc.). Teams conduct experiments on an ongoing basis, integrating them into their backlog, workflows, and release cycles.
*   Data-driven decision-making: DevOps and SRE teams make decisions about application and infrastructure optimizations based on data and observations from chaos experiments. Monitoring and observability tools play a critical role in assessing the impact of experiments and guiding improvements. In addition, results from chaos experiments are openly shared among teams. Successes are celebrated, and failures are discussed without the fear of blame, which also aligns well with the blameless postmortem practice of SRE.
*   Support from leadership: In a culture of chaos engineering, leadership understands and advocates the importance of integrating chaos experiments in SDLC. They allocate resources, provide time for experimentation, and uphold the value of resilient systems to the relevant stakeholders and the entire organization. System resilience is a shared value across the organization. Everyone understands that investing in resilience leads to more reliable services, improved customer experiences, and increased business stability.
*   Continuous improvement: A culture of continuous improvement provides the foundation for the culture of chaos engineering. DevOps teams regularly assess their chaos engineering practices, adapting and evolving based on the insights gained from experiments and their impact on system resiliency.
*   Ethical and responsible experimentation: Even though the idea is to create chaos in production environments to identify vulnerabilities, chaos experiments are run in a controlled manner (with a minimum blast radius) so as not to cause any disruption to customers and business transactions. A culture of chaos engineering respects ethical boundaries and focuses on responsible experimentation.
*   Integrated tools and platforms: In a culture of chaos engineering, automation tools are leveraged to execute experiments efficiently and reliably. Infrastructure-as-code, deployment pipelines, and monitoring systems are used to orchestrate experiments seamlessly.

In essence, a culture of chaos engineering feels like a dynamic and innovative environment where the entire organization is dedicated to building resilient systems. There is a strong sense of ownership and collaboration, and teams are empowered to experiment while actively preventing and mitigating potential failures.

[Overview of DevOps and SRE practices](#contents.xhtml_sc2_120a)

DevOps and SRE are key industry paradigms that have transformed the landscape of software development and operations. DevOps is an approach that breaks down silos between development, operations, and other relevant teams, enabling a collaborative environment where software/product is developed, tested, and deployed with increased speed and efficiency. DevOps emphasizes continuous integration, continuous delivery, and continuous deployment through automated pipelines.

SRE, a concept introduced by Google, focuses on ensuring the reliability of software systems by applying software engineering principles to operational practices. SRE is both a practice (Site Reliability Engineering) and a role (Site Reliability Engineer). SREs aim to strike a balance between system stability and the speed of feature deployment. This is achieved by setting and meeting Service Level Objectives (SLOs), implementing effective monitoring and observability practices, and using automation to manage systems at scale.

DevOps encourages teams to work collaboratively and take shared ownership of the entire software delivery pipeline. SRE extends this ethos by emphasizing the importance of defining and monitoring the reliability (and resilience) of deployed systems in the context of business and user experience.

It can be confusing to understand the similarities and differences between DevOps and SRE, as both paradigms share a fundamental commitment to effective product development and operational practices. To address this confusion, a new and simplified concept is now available in the industry, DevSRE. DevSRE converges DevOps and SRE into a single paradigm and simplifies SRE implementation.

In the context of chaos engineering, the principles and practices of DevOps and SRE provide an ideal foundation for cultivating a culture that values resilience and controlled experimentation. By integrating chaos engineering into the DevOps and SRE approaches, organizations can proactively identify weaknesses, enhance system reliability, and optimize performance—all while maintaining a fast-paced and innovative development cycle.

[Embedding chaos engineering culture with DevOps and SRE](#contents.xhtml_sc2_121a)

Let us explore some actionable strategies for embedding chaos engineering culture with DevOps and SRE practices:

*   Establish a shared understanding: Begin by establishing a shared understanding of chaos engineering and its objectives among your teams. Highlight the benefits of embedding chaos engineering into DevOps and SRE practices to build more resilient systems.
*   Collaborative experiment planning and execution: Gather representatives from development, operations, and SRE teams to brainstorm and prioritize chaos experiments. It can be an easy-to-implement strategy within an agile development environment with cross-functional teams. Collaboratively design experiments that challenge critical system components and failure scenarios. Execute these experiments within agile development cycles and CI/CD pipelines to continuously validate system performance and identify potential vulnerabilities. Utilize retrospectives and feedback loops to identify action items and areas for further experimentation. Use this information to refine your processes, optimize system performance, and bolster resilience. Integrating chaos engineering within agile development cycles encourages adaptation and continuous learning.
*   Use SLOs to measure impact: Extend the SRE practice of defining SLOs to measure the impact of chaos experiments. Regularly assess your system's ability to meet these objectives and adjust your strategies accordingly. Use error budgets to constrain the impact of chaos experiments.
*   Improve incident management: Use chaos engineering to enhance incident response preparedness. Design experiments that mimic potential incidents and failures. Test how well your teams detect, diagnose, and resolve these simulated incidents. This proactive approach builds confidence and proficiency in real-world incident scenarios.
*   Foster a culture of learning and sharing: Encourage teams to share lessons learned from chaos experiments openly. Host regular knowledge-sharing sessions where teams discuss insights, best practices, and solutions discovered through experimentation. This fosters a culture of learning, collaboration, and cross-functional growth.

By taking proactive steps to embed chaos engineering into DevOps and SRE practices, your organization will have the tools and mindset needed to build resilient systems. Embrace experimentation, foster collaboration, and drive continuous improvement as you embed a culture that thrives on resilience in the face of unexpected events.

Challenges and mitigation strategies

Implementing a culture of chaos engineering can have several challenges, as chaos engineering may look counterproductive at first. [Table 10.1](#ch09.xhtml_tab10-1) describes common challenges and their mitigation strategies:

| Common challenge | Mitigation strategy |
| Complex architectures: Modern architectures, like microservices, introduce complexities that make it challenging to predict all failure scenarios. Legacy architectures, though simpler, do not integrate well with chaos engineering toolsets. | Focus on specific areas of concern, such as critical services or dependencies. Use monitoring and observability tools to gain insights into the behavior of complex architectures during experiments. Plan to simplify architectures and align with the Simplicity principle of SRE. |
| Leadership support: Obtaining support from leadership and management to allocate time, resources, and people for chaos engineering initiatives can be challenging. | Build a comprehensive business case that highlights the long-term benefits of chaos engineering, including improved reliability, customer satisfaction, and reduced downtime. Present data from successful experiments and showcase the competitive advantages gained. |
| Lack of skills and resources: Teams might lack the necessary skills, tools, or resources to implement chaos engineering effectively. | Conduct training sessions and provide resources to build skills in chaos engineering practices. Leverage open-source tools and platforms to simplify experimentation and analysis. |
| Fear of impacting production: Since chaos engineering largely impacts production systems, there may be a fear that chaos experiments will disrupt production systems and negatively affect customer experience. | Create case studies by beginning with controlled experiments in isolated environments that mirror production systems. Gradually progress to more complex scenarios, ensuring minimal impact on actual users. |
| Fading momentum: Over time, enthusiasm for chaos engineering can fade away, leading to inconsistent implementation. | Foster a culture of continuous improvement by celebrating successes, sharing insights, and integrating chaos engineering into regular development and operations workflows. |

Table 10.1: Challenges and mitigation strategies

[Measuring chaos engineering success](#contents.xhtml_sc2_122a)

Let us now explore the essential aspects of measuring the success of your chaos engineering initiatives. From leadership to product, operations, and SRE teams, understanding Key Performance Indicators (KPIs) is crucial for gauging the impact and value of your chaos engineering efforts. KPIs provide tangible metrics against which teams can measure their achievements, ensuring that progress is grounded in quantifiable results rather than subjective assumptions. Understanding KPIs also helps align chaos engineering practices with broader organizational goals. When KPIs are aligned with business objectives, chaos engineering efforts gain strategic significance, demonstrating how they contribute to the organization's success, in turn securing continued support and resources.

To provide a structure to how we measure chaos engineering KPIs, let us consider an SRE maturity model published by DevSRE.org ([https://www.devsre.org/sre-maturity-model/](https://www.devsre.org/sre-maturity-model/)) and categorize chaos engineering KPIs across strategic, cultural, and tactical aspects.

[Strategic](#contents.xhtml_sc3_123a)

Strategic KPIs reveal the alignment between an organization's envisioned benefits from chaos engineering and its overarching strategic direction. When an organizational strategy lacks KPIs to enable or assess the progress of chaos engineering consistently, DevOps engineers and SREs often find themselves immersed in reactive tasks, struggling to find time and resources to improve system resilience with a proactive approach. However, it is important to note that strategic KPIs are not directly measuring the success of chaos engineering. Instead, strategic KPIs measure if the organizational strategies allow chaos engineering to succeed.

Some of the strategic KPIs for chaos engineering are described as follows:

*   Application and infrastructure optimizations: In a complex distributed system, the intricacies often manifest in the interactions and integrations between various systems and applications. In this context, chaos engineering often illuminates vulnerabilities in these communication and integration points. Rectifying such vulnerabilities necessitates streamlining the system's architecture or, in some instances, reimagining the architecture of the applications and underlying infrastructure components. This collaborative effort involves engaging solution architects and cross-functional teams to engineer robust solutions.

    For instance, consider a microservices-based e-commerce platform. Chaos engineering experiments reveal that during peak loads, the communication between the user authentication service and the order processing service experiences delays, causing transactions to fail. To address this vulnerability, the solution architects and teams responsible for these services collaborate to optimize the communication flow, perhaps by implementing caching or load-balancing techniques. This optimization effort not only enhances the system's reliability but also streamlines the overall user experience.

    However, such architectural and infrastructure optimizations are not small undertakings. They often demand dedicated resources, time, and careful planning. The strategic importance of these optimizations is where strategic KPIs come into play. An illustrative KPI could be the ratio of successfully completed architecture optimizations in relation to the total number of vulnerabilities identified through chaos engineering experiments. This KPI can offer insights into the organization's agility in prioritizing resiliency enhancements.

    In many scenarios, these optimizations span several months of meticulous work. It is imperative to integrate these endeavors into the larger product roadmaps, ensuring that they align with the organization's strategic goals. Strategic KPIs, by quantifying the progress in addressing vulnerabilities and optimizing the architecture, become instrumental in monitoring the alignment between chaos engineering efforts and the organization's broader strategic vision.

*   Integrating chaos engineering into an organization’s Objectives and Key Results (OKRs): Integrating chaos engineering implementation into an organization’s OKRs can ensure a bespoke focus on improving the overall resiliency of the organization’s applications and infrastructure. For example, consider a scenario where an organization intends to improve resiliency by implementing chaos engineering practices. To achieve this, an OKR such as the following can be defined:

    *   Objective: Improve resiliency through chaos engineering integration.
    *   Key results:
        *   Conduct chaos experiments for 5 critical services

        *   Achieve a 20% reduction in P1 incidents

        *   Increase the number of people trained and evaluated on chaos engineering by 50%

        *   Conduct 5 “share and learn” sessions every quarter

    By defining these OKRs, the organization commits to a focused, measurable approach to embedding chaos engineering practices within its larger resiliency strategy. These OKRs serve as a roadmap, guiding the organization's efforts while providing a transparent framework to track progress.

*   Leadership support: The extent to which leadership actively champions and empowers chaos engineering efforts has a profound impact on their achieving the benefits of chaos engineering. For instance, consider the Chief Technology Officer (CTO) advocating for a "Chaos Engineering Initiative" as a key strategic direction. This demonstrates leadership support by setting the tone for the organization's commitment to enhancing system reliability. Leadership's involvement also extends to resource allocation. Allocating dedicated time and teams for chaos engineering projects, such as forming a "Chaos Engineering Task Force," exemplifies tangible leadership support. Furthermore, senior leaders engaging in regular communication and dialogues about chaos engineering's significance foster a culture of understanding and buy-in. Quarterly town hall meetings discussing the outcomes of chaos experiments and their contributions to system stability demonstrate leadership's commitment. Providing budgetary support for training programs and tools directly showcases leadership's investment in building expertise and technical infrastructure for chaos engineering.

    The tangible impact of leadership support can be measured in various ways:

    *   Frequency of leadership engagement: Count the number of leadership-driven discussions, presentations, or communications about the importance of chaos engineering. Increased frequency indicates higher support.
    *   Budget allocation: Track the budget dedicated to chaos engineering initiatives, including training, tools, and team allocation. A larger budget allocation signifies stronger leadership backing.
    *   Chaos engineering initiatives initiated by leadership: Monitor the number of chaos engineering initiatives spearheaded by senior leaders. This reflects their proactive involvement.
    *   Employee engagement in chaos engineering programs: Measure employee participation and enthusiasm in chaos engineering training and initiatives, influenced by the endorsement and motivation from leadership.
    *   Alignment with organizational priorities: Assess how closely chaos engineering goals align with broader organizational priorities. A direct alignment indicates leadership's active integration of chaos engineering into strategic planning.

    Incorporating leadership support as a KPI underpins the crucial role leaders play in fostering a culture of resilience through chaos engineering. Their backing not only amplifies the impact of chaos engineering initiatives but also showcases its strategic importance within the organization's overall direction.

[Tactical](#contents.xhtml_sc3_124a)

Tactical KPIs provide a lens into the operational facets of chaos engineering initiatives, delving into the execution and refinement processes. These KPIs illuminate the outcomes of the practical implementation of chaos engineering practices and unveil the challenges faced by DevOps engineers and SREs when translating theory into action. When an organization lacks tactical KPIs to assess the day-to-day progress of chaos engineering, teams may grapple with haphazard attempts at experimentation, hindering their ability to build resilience effectively. In this context, tactical KPIs bridge the gap between strategy and execution, offering a pragmatic measurement of the alignment between intended chaos engineering benefits and the hands-on reality of implementation.

Following are some of the tactical KPIs for chaos engineering:

*   Experiment success rate: Measure the percentage of chaos experiments that are successfully executed without causing disruptions outside the experiment’s blast radius. A higher success rate indicates the effectiveness of the chosen experiment scenarios and the team's proficiency in conducting controlled tests. In the context of SRE, you can measure if the chaos experiment violated any SLOs or how much percentage of the error budget was consumed in the experiment.
*   Mean Time to Remediation (MTTR): Compare the MTTR for incidents caused by chaos experiments to similar incidents in production. MTTR for the real incidents in production must be less than MTTR measured during chaos experiments. Such an improvement in MTTR for real production incidents suggests that lessons learned from chaos experiments are being applied to reduce downtime.
*   Experiment automation level: Measure the percentage of chaos experiments automated through CI/CD pipelines or other scripts. A higher level of automation indicates tactical efficiency in executing experiments and reduces the potential for human errors. In addition, automated experiments mean less manual work for DevOps engineers and SREs.
*   Ratio of vulnerabilities addressed: Measure the percentage of vulnerabilities that are addressed after having been identified in the chaos experiments. A higher percentage indicates that the results of chaos experiments are being translated into actual resiliency improvements.
*   Rate of new experiments: Given the evolving technology and cloud infrastructure, it is important to keep the chaos experiments relevant to the current trends. As a result, it is important to measure the rate of new experiments that are designed and executed. A higher rate indicates an organization’s adaptability to technology and commitment to keeping its applications and infrastructure resilient.

Tactical KPIs provide a pragmatic view of chaos engineering's impact on the ground. By monitoring these metrics, organizations can ensure that their chaos engineering efforts translate theory into effective practices, leading to enhanced system resilience and a culture of continuous improvement.

[Cultural](#contents.xhtml_sc3_125a)

Cultural KPIs indicate an organization's ethos and the degree to which chaos engineering is ingrained in its fabric. These KPIs measure the attitudes, behaviors, and collective mindset of teams as they navigate the landscape of chaos engineering. Just as strategic KPIs shed light on alignment with overarching strategies, cultural KPIs provide a lens into how deeply chaos engineering principles permeate the organization's culture. The absence of cultural KPIs highlights the challenge of driving proactive practices and cultivating a shared sense of ownership toward enhancing system resilience. Like strategic KPIs, cultural KPIs do not measure the outcomes of chaos experiments directly. Instead, they measure the extent to which the organization nurtures a culture conducive to successful chaos engineering implementation and maturity.

Let us explore some of the cultural KPIs that enable chaos engineering:

*   People enablers: Measure if people are enabled to embrace experimentation, learn from failures, and champion proactive measures for system resilience. For instance, measuring the participation rates in chaos engineering workshops and training sessions offers insights into employees' eagerness to acquire new skills. Additionally, tracking the frequency of knowledge-sharing sessions related to lessons learned from chaos experiments reflects a commitment to disseminating insights and fostering a collaborative learning environment. You may also want to measure if people have the right projects or work where implementing chaos engineering is feasible. For example, running chaos experiments on front-end projects may not be valuable or feasible.
*   Practice enablers: Measure the organization's commitment to embedding chaos engineering practices into its operational workflows. This KPI assesses the extent to which chaos engineering is integrated into day-to-day processes, driving collaboration, accountability, and a proactive mindset. An example of a practice enabler KPI could be the incorporation of chaos engineering tasks into sprint planning/project management tools and CI/CD pipelines, which demonstrates the integration of chaos engineering practices into routine activities.
*   Technology enablers: Measure how technologically feasible it is to run chaos experiments with the organization’s current technology landscape. For example, you can measure if some chaos experiments were not run because of the lack of the required tool or platform. It could also be a lack of required monitoring or observability platform. Another measure could be the adoption rate of specialized chaos engineering tools or automation frameworks. In addition, tracking the number of innovative solutions developed based on insights from chaos experiments showcases a culture that actively translates experimentation into tangible improvements.

In essence, these cultural KPIs—People Enablers, Practice Enablers, and Technology Enablers—offer a comprehensive view of how deeply chaos engineering principles have permeated an organization's culture.

[Sustaining the chaos engineering culture](#contents.xhtml_sc2_126a)

Creating a culture of chaos engineering is not a one-time endeavor; it is a continuous journey that requires careful nurturing and a long-term commitment. The sustainability of this culture is essential to ensure that chaos engineering becomes an integral part of an organization's DNA. Let us explore some industry practices that contribute to the long-term sustainability of a chaos engineering culture:

*   Dedicated roles and champions: Appointing dedicated chaos engineering roles or champions within teams fosters ownership and accountability. These individuals can drive the adoption of chaos engineering practices, offer guidance, and share insights, helping sustain the culture by spreading expertise.
*   Gamification and engagement: Incorporating gamification elements keeps the chaos engineering culture engaging and exciting. Design challenges, competitions, and interactive scenarios encouraging participation and friendly rivalry. Gamification injects energy into the practice, making it more likely that teams will maintain their commitment over time.
*   Continuous training and skill development: As technologies evolve, ongoing training and skill development are crucial. Provide regular opportunities for teams to enhance their expertise in chaos engineering techniques, tools, and methodologies. This ensures the culture remains adaptable and aligned with the latest industry advancements.
*   Cultural audits and assessments: Periodic cultural audits and assessments gauge the level of chaos engineering adoption and integration within the organization. Conduct surveys, interviews, and workshops to identify areas for improvement and tailor strategies to address evolving needs.
*   Encourage experimentation beyond chaos engineering: Extend the culture of experimentation beyond chaos engineering itself. Encourage teams to explore innovative approaches, test assumptions, and embrace change. This broader culture of experimentation reinforces resilience and adaptability across the organization.
*   Celebrate milestones and achievements: Acknowledge and celebrate milestones, achievements, and contributions related to chaos engineering. Recognition reinforces the value of the culture and motivates teams to continue investing in resilience efforts.

By following these strategies, an organization can ensure its chaos engineering culture remains vibrant and effective in the long-term.

[Conclusion](#contents.xhtml_sc2_127a)

In this chapter, we learned that a culture of chaos engineering is a catalyst for thriving in uncertainty. It is not just about tools; it is a mindset shift that values resilience, experimentation, and continuous growth.

Why does culture matter? It empowers teams, enabling autonomy and accountability. Without it, reactive firefighting dominates, leading to technical debt and demoralized teams. A chaos engineering culture shifts this, making proactivity the norm. This culture revolves around proactive thinking, regular experimentation, and data-driven decisions. It is championed by leadership, embedded in DevOps and SRE practices, and is an ongoing journey of improvement. It is a dynamic environment where teams collaborate, innovate, and own the pursuit of resilient systems.

As you embrace chaos engineering culture, remember that the path is challenging but rewarding. It empowers your teams to build systems that can withstand the unexpected, fostering a future-ready organization poised for success.

# Index

A

Amazon Web Services (AWS) [4](#ch01.xhtml_page4)

append() method [31](#ch02.xhtml_page31)

Auto Scaling Group (ASG) [136](#ch07.xhtml_page136)

AWS Fault Injection Simulator (FIS) [79](#ch04.xhtml_page79), [146](#ch07.xhtml_page146)

use cases [146](#ch07.xhtml_page146)

AWS S3 [133](#ch07.xhtml_page133)

Azure Blob Storage [133](#ch07.xhtml_page133)

Azure Chaos Studio [147](#ch07.xhtml_page147)

use cases [147](#ch07.xhtml_page147)

Azure Kubernetes Services (AKS) [147](#ch07.xhtml_page147)

B

Booleans [27](#ch02.xhtml_page27)

C

chaos engineering [8](#ch01.xhtml_page8), [9](#ch01.xhtml_page9)

blast radius, minimizing [16](#ch01.xhtml_page16)

chaos experiments, automating [15](#ch01.xhtml_page15)

principles [11](#ch01.xhtml_page11), [12](#ch01.xhtml_page12)

real-world events [13](#ch01.xhtml_page13), [14](#ch01.xhtml_page14)

role of automation [18](#ch01.xhtml_page18)

system behavior and steady state, hypothesizing [12](#ch01.xhtml_page12), [13](#ch01.xhtml_page13)

target production environment [14](#ch01.xhtml_page14)

use cases for infrastructure [134](#ch07.xhtml_page134)

workflow [16](#ch01.xhtml_page16)-[18](#ch01.xhtml_page18)

chaos engineering culture

challenges and mitigation strategies [176](#ch09.xhtml_page176), [177](#ch09.xhtml_page177)

embedding, with DevOps and SRE [175](#ch09.xhtml_page175), [176](#ch09.xhtml_page176)

importance [172](#ch09.xhtml_page172)-[174](#ch09.xhtml_page174)

sustaining [183](#ch09.xhtml_page183), [184](#ch09.xhtml_page184)

chaos engineering success

measuring [177](#ch09.xhtml_page177)

chaos engineering tools

for infrastructure [135](#ch07.xhtml_page135)

for Kubernetes [102](#ch06.xhtml_page102), [103](#ch06.xhtml_page103)

chaos experiments [9](#ch01.xhtml_page9)

anatomy [56](#ch03.xhtml_page56)

best practices [63](#ch03.xhtml_page63), [64](#ch03.xhtml_page64)

designing [58](#ch03.xhtml_page58)

executing [59](#ch03.xhtml_page59)-[63](#ch03.xhtml_page63)

fault injection techniques [56](#ch03.xhtml_page56)

fault tolerance patterns [57](#ch03.xhtml_page57), [58](#ch03.xhtml_page58)

implementation journey [50](#ch03.xhtml_page50)-[55](#ch03.xhtml_page55)

integrating, with DevOps and SRE practices [126](#ch06.xhtml_page126), [127](#ch06.xhtml_page127)

sample application [50](#ch03.xhtml_page50)-[52](#ch03.xhtml_page52)

Chaos Monkey [11](#ch01.xhtml_page11), [12](#ch01.xhtml_page12)

Chaos Toolkit [65](#ch04.xhtml_page65), [66](#ch04.xhtml_page66)

chaos experiments, creating [69](#ch04.xhtml_page69)-[74](#ch04.xhtml_page74)

configuring [69](#ch04.xhtml_page69)

environment setup [85](#ch05.xhtml_page85), [86](#ch05.xhtml_page86)

in other languages [78](#ch04.xhtml_page78), [79](#ch04.xhtml_page79)

installing [68](#ch04.xhtml_page68)

integrated [66](#ch04.xhtml_page66)

scalable [66](#ch04.xhtml_page66)

standardized [66](#ch04.xhtml_page66)

workflow [67](#ch04.xhtml_page67)

Chief Technology Officer (CTO) [179](#ch09.xhtml_page179)

CI/CD pipelines [151](#ch08.xhtml_page151), [152](#ch08.xhtml_page152)

use case [153](#ch08.xhtml_page153), [154](#ch08.xhtml_page154)

CI/CD tools [153](#ch08.xhtml_page153)

CircleCI [153](#ch08.xhtml_page153)

GitHub Actions [153](#ch08.xhtml_page153)

GitLab CI [153](#ch08.xhtml_page153)

Jenkins [153](#ch08.xhtml_page153)

CircleCI [153](#ch08.xhtml_page153)

cloud native Chaos Toolkits [79](#ch04.xhtml_page79), [80](#ch04.xhtml_page80)

cloud-native environments [166](#ch08.xhtml_page166), [167](#ch08.xhtml_page167)

cloud-native solutions

AWS Fault Injection Simulator (FIS) [146](#ch07.xhtml_page146)

Azure Chaos Studio [147](#ch07.xhtml_page147), [148](#ch07.xhtml_page148)

cloud systems

overview [3](#ch01.xhtml_page3)

Command Line Interface (CLI) [105](#ch06.xhtml_page105)

control statements [28](#ch02.xhtml_page28)

break statement [28](#ch02.xhtml_page28)

continue statement [28](#ch02.xhtml_page28), [29](#ch02.xhtml_page29)

control structures [27](#ch02.xhtml_page27)

conditional statements [27](#ch02.xhtml_page27)

control statements [28](#ch02.xhtml_page28), [29](#ch02.xhtml_page29)

loops [28](#ch02.xhtml_page28)

cultural KPIs [182](#ch09.xhtml_page182), [183](#ch09.xhtml_page183)

D

data structures [30](#ch02.xhtml_page30)

dictionaries [30](#ch02.xhtml_page30)

lists [30](#ch02.xhtml_page30)

sets [30](#ch02.xhtml_page30)

tuples [30](#ch02.xhtml_page30)

data types [26](#ch02.xhtml_page26), [27](#ch02.xhtml_page27)

datetime library [42](#ch02.xhtml_page42)

debugging [46](#ch02.xhtml_page46)

interactive debugging [48](#ch02.xhtml_page48)

techniques [46](#ch02.xhtml_page46), [47](#ch02.xhtml_page47)

declarative chaos experiment file

components [74](#ch04.xhtml_page74)-[78](#ch04.xhtml_page78)

DevOps and SRE practices

elevating [167](#ch08.xhtml_page167)-[169](#ch08.xhtml_page169)

integrating [126](#ch06.xhtml_page126), [127](#ch06.xhtml_page127)

overview [174](#ch09.xhtml_page174), [175](#ch09.xhtml_page175)

dictionaries [27](#ch02.xhtml_page27)

E

exception handling [43](#ch02.xhtml_page43)-[46](#ch02.xhtml_page46)

F

Facebook Storm [19](#ch01.xhtml_page19)

Faker library [42](#ch02.xhtml_page42)

fault injection techniques [56](#ch03.xhtml_page56)

fault tolerance patterns [57](#ch03.xhtml_page57), [58](#ch03.xhtml_page58)

file input [31](#ch02.xhtml_page31)-[33](#ch02.xhtml_page33)

file output [31](#ch02.xhtml_page31)-[33](#ch02.xhtml_page33)

Flask [51](#ch03.xhtml_page51)

G

Git Bash [93](#ch05.xhtml_page93), [137](#ch07.xhtml_page137)

GitHub Actions [153](#ch08.xhtml_page153)

GitLab CI [153](#ch08.xhtml_page153)

Google Cloud Platform (GCP) [80](#ch04.xhtml_page80), [99](#ch06.xhtml_page99)

Google Cloud Storage [133](#ch07.xhtml_page133)

Google DiRT [19](#ch01.xhtml_page19), [20](#ch01.xhtml_page20)

Google Kubernetes Engine (GKE) [80](#ch04.xhtml_page80), [99](#ch06.xhtml_page99)

H

Hard Disk Drive (HDD) [133](#ch07.xhtml_page133)

High Availability (HA) [100](#ch06.xhtml_page100)

I

indexing [30](#ch02.xhtml_page30)

industry perspective [19](#ch01.xhtml_page19)

Infrastructure-as-a-Service (IaaS) [5](#ch01.xhtml_page5)

Instagram [19](#ch01.xhtml_page19)

Integrated Development Environment (IDE) [24](#ch02.xhtml_page24)

interactive debugging [48](#ch02.xhtml_page48)

IT infrastructure [130](#ch07.xhtml_page130)

chaos engineering tools [135](#ch07.xhtml_page135)

compute [130](#ch07.xhtml_page130), [131](#ch07.xhtml_page131)

networks [131](#ch07.xhtml_page131), [132](#ch07.xhtml_page132)

storage [132](#ch07.xhtml_page132), [133](#ch07.xhtml_page133)

J

Jenkins [153](#ch08.xhtml_page153), [154](#ch08.xhtml_page154)

Jenkins pipelines [154](#ch08.xhtml_page154)-[156](#ch08.xhtml_page156)

chaos engineering workflow [158](#ch08.xhtml_page158)-[166](#ch08.xhtml_page166)

chaos experiment implementation [157](#ch08.xhtml_page157)

context, setting [158](#ch08.xhtml_page158)

environment setup [156](#ch08.xhtml_page156), [157](#ch08.xhtml_page157)

json library [42](#ch02.xhtml_page42)

K

KPIs for chaos engineering [177](#ch09.xhtml_page177)

cultural KPIs [182](#ch09.xhtml_page182), [183](#ch09.xhtml_page183)

strategic KPIs [178](#ch09.xhtml_page178)-[180](#ch09.xhtml_page180)

tactical KPIs [181](#ch09.xhtml_page181), [182](#ch09.xhtml_page182)

Kubernetes [100](#ch06.xhtml_page100)-[102](#ch06.xhtml_page102)

chaos engineering tools [102](#ch06.xhtml_page102), [103](#ch06.xhtml_page103)

use cases [102](#ch06.xhtml_page102)

L

len() function [30](#ch02.xhtml_page30)

lists [27](#ch02.xhtml_page27)

load testing [9](#ch01.xhtml_page9)

versus chaos engineering [9](#ch01.xhtml_page9), [10](#ch01.xhtml_page10)

Local Area Networks (LAN [131](#ch07.xhtml_page131)

loops [28](#ch02.xhtml_page28)

M

Messenger [19](#ch01.xhtml_page19)

microservices-demo [103](#ch06.xhtml_page103)

Microsoft Azure [80](#ch04.xhtml_page80)

module [36](#ch02.xhtml_page36)

creating [36](#ch02.xhtml_page36)

N

Network-Attached Storage (NAS) [133](#ch07.xhtml_page133)

non-Python Chaos Toolkits [79](#ch04.xhtml_page79)

NSX [84](#ch05.xhtml_page84)

numbers [26](#ch02.xhtml_page26)

O

object-oriented programming (OOP) [33](#ch02.xhtml_page33)-[35](#ch02.xhtml_page35)

OKRs [179](#ch09.xhtml_page179)

os library [41](#ch02.xhtml_page41)

P

package [36](#ch02.xhtml_page36)

creating [36](#ch02.xhtml_page36)-[38](#ch02.xhtml_page38)

Pandas library [43](#ch02.xhtml_page43)

Platform-as-a-Service (PaaS) [5](#ch01.xhtml_page5)

PyCharm Debugger [47](#ch02.xhtml_page47)

PyTest library [43](#ch02.xhtml_page43)

Python [18](#ch01.xhtml_page18)

configuring [25](#ch02.xhtml_page25), [26](#ch02.xhtml_page26)

in chaos engineering [18](#ch01.xhtml_page18), [19](#ch01.xhtml_page19)

installing [25](#ch02.xhtml_page25)

overview [24](#ch02.xhtml_page24), [25](#ch02.xhtml_page25)

Python Chaos Toolkit, for IT infrastructure [135](#ch07.xhtml_page135), [136](#ch07.xhtml_page136)

chaos engineering workflow [140](#ch07.xhtml_page140)-[145](#ch07.xhtml_page145)

chaos experiments, running [140](#ch07.xhtml_page140)

context, setting [140](#ch07.xhtml_page140)

environment setup, for AWS [136](#ch07.xhtml_page136)-[139](#ch07.xhtml_page139)

monitoring optimization [145](#ch07.xhtml_page145)

Python Chaos Toolkit, for Kubernetes [103](#ch06.xhtml_page103)

chaos engineering workflow [115](#ch06.xhtml_page115)-[123](#ch06.xhtml_page123)

chaos experiment, running [114](#ch06.xhtml_page114)

context, setting [114](#ch06.xhtml_page114), [115](#ch06.xhtml_page115)

environment setup [103](#ch06.xhtml_page103)-[114](#ch06.xhtml_page114)

monitoring optimization [123](#ch06.xhtml_page123), [124](#ch06.xhtml_page124)

Python Debugger (pdb) [47](#ch02.xhtml_page47)

Python script

for IT infrastructure [148](#ch07.xhtml_page148)-[150](#ch07.xhtml_page150)

for Kubernetes [124](#ch06.xhtml_page124), [126](#ch06.xhtml_page126)

PyYAML library [43](#ch02.xhtml_page43)

R

random library [42](#ch02.xhtml_page42)

Redundant Array of Independent Disks (RAID) [135](#ch07.xhtml_page135)

regular expressions (regex) [38](#ch02.xhtml_page38)

elements [38](#ch02.xhtml_page38)-[41](#ch02.xhtml_page41)

re library [42](#ch02.xhtml_page42)

remove() method [31](#ch02.xhtml_page31)

Requests library [42](#ch02.xhtml_page42)

resilience [1](#ch01.xhtml_page1), [2](#ch01.xhtml_page2)

measuring [10](#ch01.xhtml_page10), [11](#ch01.xhtml_page11)

S

Service Level Agreements (SLAs) [55](#ch03.xhtml_page55)

Service Level Objectives (SLOs) [55](#ch03.xhtml_page55), [123](#ch06.xhtml_page123), [174](#ch09.xhtml_page174)

sets [27](#ch02.xhtml_page27)

Simian Army [12](#ch01.xhtml_page12)

Site Reliability Engineering (SRE) [123](#ch06.xhtml_page123)

slicing [30](#ch02.xhtml_page30)

Software-as-a-Service (SaaS) [5](#ch01.xhtml_page5)

Software Development Lifecycle (SDLC) [5](#ch01.xhtml_page5)

software testing

limitations [5](#ch01.xhtml_page5)-[8](#ch01.xhtml_page8)

Solid State Drive (SSD) [133](#ch07.xhtml_page133)

standard libraries [41](#ch02.xhtml_page41)

datetime library [42](#ch02.xhtml_page42)

json library [42](#ch02.xhtml_page42)

os library [41](#ch02.xhtml_page41)

random library [42](#ch02.xhtml_page42)

re library [42](#ch02.xhtml_page42)

sys library [41](#ch02.xhtml_page41)

Storage Area Networks (SAN) [133](#ch07.xhtml_page133)

strategic KPIs [178](#ch09.xhtml_page178)-[180](#ch09.xhtml_page180)

strings [27](#ch02.xhtml_page27)

sys library [41](#ch02.xhtml_page41)

T

tactical KPIs [181](#ch09.xhtml_page181), [182](#ch09.xhtml_page182)

third-party libraries [42](#ch02.xhtml_page42)

Faker library [42](#ch02.xhtml_page42)

Pandas library [43](#ch02.xhtml_page43)

PyTest library [43](#ch02.xhtml_page43)

PyYAML library [43](#ch02.xhtml_page43)

Requests library [42](#ch02.xhtml_page42)

tuples [27](#ch02.xhtml_page27)

V

variables [26](#ch02.xhtml_page26)

vCenter Server [84](#ch05.xhtml_page84)

virtual machines (VMs) [84](#ch05.xhtml_page84), [86](#ch05.xhtml_page86)

chaos engineering workflow [88](#ch05.xhtml_page88)-[97](#ch05.xhtml_page97)

context, setting [87](#ch05.xhtml_page87), [94](#ch05.xhtml_page94)

CPU contention [86](#ch05.xhtml_page86), [87](#ch05.xhtml_page87)

disk inaccessibility [93](#ch05.xhtml_page93)

industry best practices [97](#ch05.xhtml_page97), [98](#ch05.xhtml_page98)

Virtual Private Cloud (VPC [131](#ch07.xhtml_page131)

VSCode Debugger [47](#ch02.xhtml_page47)

W

WhatsApp [19](#ch01.xhtml_page19)

Wide Area Networks (WAN) [131](#ch07.xhtml_page131)

Y

YAML [69](#ch04.xhtml_page69)