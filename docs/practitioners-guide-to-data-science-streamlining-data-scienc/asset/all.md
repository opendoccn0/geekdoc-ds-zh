![](images/cover.jpg)

![image](images/cover.jpg)

# Practitioner’s
Guide to
Data Science

![](images/line.jpg)

# *Streamlining Data Science Solutions Using Python,
Scikit-Learn, and Azure ML Service Platform*

![](images/line.jpg)

# Nasir Ali Mirza

![](images/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

**FIRST EDITION 2022**

**Copyright © BPB Publications, India**

**ISBN: 978-93-91392-871**

All Rights Reserved. No part of this publication may be reproduced, distributed or transmitted in any form or by any means or stored in a database or retrieval system, without the prior written permission of the publisher with the exception to the program listings which may be entered, stored and executed in a computer system, but they can not be reproduced by the means of publication, photocopy, recording, or by any electronic and mechanical means.

**LIMITS OF LIABILITY AND DISCLAIMER OF WARRANTY**

The information contained in this book is true to correct and the best of author’s and publisher’s knowledge. The author has made every effort to ensure the accuracy of these publications, but publisher cannot be held responsible for any loss or damage arising from any information in this book.

All trademarks referred to in the book are acknowledged as properties of their respective owners but BPB Publications cannot guarantee the accuracy of this information.

![](images/logo1.jpg)

[www.bpbonline.com](http://www.bpbonline.com/)

# Foreword

Many of the modern applications these days have Data science models integrated to score and predict. In the journey to democratize data science, the methodology and ease of consumption of those models have evolved. Many of the popular Machine learning cloud services have seamless application integration capabilities to predict based on the context along with prescriptive capabilities.

Application Integration with ML Model require Programmers to work closely with Machine learning engineers and data scientists to build consumption for models. In this book, Nasir Mirza first introduces the field of data science along with its process, methodologies, data analysis to make application programmers familiarize with the data science process. Subsequently, he takes the journey to preprocessing data and to train a machine learning model and the methodologies to evaluate the accuracy of the Model. Finally, he introduces how to use Azure Machine Learning services to train the model and then to deploy and manage the model. Thus, this book builds a great foundation for application programmers and data engineers to leap towards the discipline of Data science.

I’m honored to have had the opportunity to work directly with Nasir in my previous roles and I will be recommending this book to my colleagues that wish to learn data science.

**Vijay Korapadi**
*Principal*
*Data and Applied Scientist*
***Microsoft***

# Dedicated to

*Most humbly to
my beloved father (late) Alhajj **Mirza Ali Mohammed**
for his resolute hopeful outlook*

*and*

*my beloved mother Alhajjah **Hamida Khan**
for filling the void*

# About the Author

**Nasir Ali Mirza** is a Data Architect and Data Science Professional with over 20 years of experience in data technologies. He has designed and implemented large scale data movement pipelines and data transformations for very large global organizations in private and public sector like Lehman Brothers, Caudwell Communications, Bell South, Museum of Science, Delaware State, Wells Fargo, Kennametal, GEICO utilizing big data and analytics platforms.

He is currently a Data Architect at Applied Information Sciences, designing and implementing modern data analytics solutions. Prior to joining AIS, he served in the Database and BI practice at Microsoft Global Services. In this role, he architected data solutions for customers in the banking, insurance, and telecom industry.

With a desire to share his expertise with others, Mr. Mirza has been a presenter at Microsoft TechReady and a contributor to other data communities. Over the course of his career, he has become a Microsoft Certified Professional, completed the Microsoft Professional Program for Data Science, and achieved numerous other Microsoft certifications. Outside his profession, Mr. Mirza takes keen interest in community education programs and spending time in natural landscapes. He lives with his mother, wife, and three lovely daughters at what is known in the literature as ‘Paradise on Earth’ - Kashmir.

Your Blog links: **[https://dosqlbi.azurewebsites.net/](https://dosqlbi.azurewebsites.net/)**

# About the Reviewer

**Rami Vemula** is a technology consultant and author who has more than 11 years of experience in delivering scalable cloud solutions using Microsoft Azure. He holds a Master’s degree in Electrical Engineering from CSULB and he is a Microsoft Certified .Net and Azure Developer.

He currently works for ThoughtWorks India. As part of his work, he architects, develops, and maintains various technical solutions targeting Microservices and Distributed Systems using Container technologies. He was a Microsoft Most Valuable Professional (MVP) in .NET from 2011 to 2014 and a Microsoft Community Contributor for 2011. In his free time, he enjoys answering questions at StackOverflow and forums.asp.net. He loves to share his technical experience through his blog at **[http://intstrings.com/ramivemula](http://intstrings.com/ramivemula)**.

He is married and lives with his wife, children, and parents in Hyderabad, India. You can reach Rami at [rami.ramilu@gmail.com](mailto:rami.ramilu@gmail.com) or **[https://twitter.com/RamiRamilu](https://twitter.com/RamiRamilu)**.

He holds below publications in collaboration with APress publishers.

1.  **Real-Time Web Application Development with ASP.NET Core, SignalR, Docker and Azure**

    Published on December, 2017

    21K Downloads

2.  **Integrating Serverless Architecture Using Azure Functions, Cosmos DB, and SignalR Service**

    Published on May, 2019

    5K Downloads

# Acknowledgement

It took one long year to complete the journey, writing a book was much harder than I had anticipated, at the same time greatly pleasing to have one done. I want to take this opportunity to express my gratitude to EVERYONE that helped me in small and big ways to get to this point in life.

My uncles, Professor Dr. Mohammed Zaman Azurdah, an eminent author and Sahitya Akademi award winner. As a child I grew up seeing you write dozens of books. Mohi-ud-din Mirza for grooming and training us since childhood, Mirza Ghulam Hassan for your love of unique type, and Bashir Ahmed Khan for the little poetic entertainments. My brothers, Asif Ali Mirza for the values you inculcated in me, Niyaz Ali Mirza for being the moral and emotional support through the thick and thin of life. My sisters-in-law Sakina Misbah and Khusroojahan Khan for making a wonderful family, and you all lovely children Mujtaba, Amirah, Aliyah, Ali, Yusra, Arsalan, and Ayaan.

Special gratitude to my mother Hamida Khan, my wife Aaminah, and three lovely daughters Zahra – very thoughtful and passionate girl, Maryam – you always surprise me with your acumen, and Zainab – our family chitter-chatter box and great thinking mind. You all supported me days and nights during this book journey while I would spend all my spare time, evenings and weekends in an isolation doing the writing work. You adjusted with my lifestyle for more than a year. THANK YOU.

Great appreciation for my publisher BPB for granting me an opportunity to write. I had an excellent experience with BPB team.

My technical reviewer and friend Rami Vemula (Microsoft MVP), this book wouldn’t exist today without you motivating me for it. My co-worker Anirban (Microsoft Associate Data Scientist) your thoughtful feedbacks added great value. My colleague and friend at Microsoft Vijay Korapadi (Principal Data Scientist) for accepting the foreword writing request for my book. THANK YOU.

Fred Elleman AIS Chairman and Tom O’Connell Chief Consulting Office for building AIS, an excellent place where we continue to enjoy working.

Among my teacher and mentors Shakir B. Sayyad, you hand-held my start into the field of IT some 25 years ago. Professor Dr. Abdul Majid Khan for the mentoring blessing that you have been to me. Vishwas Lele CTO at AIS for the inspiration and guidance you always provided. Mohammed Maseehuddin and Parvez Mullah, your support at start with Microsoft was exceptional. THANK YOU.

My well-wishers and family, Dr. Gul Ahmad for great memories we build and cherished over years, Altaf Gadoo for your dependable and enriching friendship, Shabir Mithai for all you have done for me, and Tahir Naqvi for wonderful time in your companionship.

My managers, Vivek Jindgar at NIIT, Ramshanker Krishnan at Microsoft, Rajesh Agarwal at AIS. My friends and colleagues, Kuldeep Chauhan, Vijay Korapadi, Ajay Bhandari at Microsoft; Amit Agisgekar, Sandeep Joshi, Brent Wodicka, Gautam Shah at AIS. I learnt a lot from each one of you. Thank You!

# Preface

Dear reader

I have been contemplating to write a book since 2013 but office, family, and travel did not leave much room to take up any practical steps. It was finally in Aug 2020 when the proposal with BPB took a final shape. Time when all of us were impacted with COVID-19 pandemic and everyone had to live through weeks and months of heartfelt grief. A small ray of hope kept us moving.

It is 20+ years that I am engaged with data technologies. During this time, I got to work with small, medium, and very large customers globally in domains like telecom, insurance, manufacturing, healthcare, banking etc. As Microsoft Certified Solution Developer, I got to design and develop vital business applications; as MCTS – Database Developer I got to work on designing databases, data ingestion pipelines and reporting systems, as MCTS – BI Developer and Data Science Professional I got to design and develop Data Science solutions, as MCITP – DBA I got to work on operational and infrastructure side of managing very large production databases. During these years I got to execute large number of data projects, covering the entire lifecycle of data from generation to storage, ingestion to transformation, retrieval to reporting, and finally archiving. I have started doing data mining type projects since 2004, and experienced both successful and failed projects closely. As part of the journey, I picked up new tools, technologies, and languages as required for implementing the Data Science solutions.

Couple decades of field experience led to the strong desire of sharing the learnings made on the way. Also, in my role I get an opportunity to mentor individuals of varied backgrounds and levels, fresh college graduates to very senior professionals. Over the years I learnt the power of self-driving towards one’s passion and the impact of leading by example. That is all what drove me to take up the challenge of writing this book.

I wanted to write a book with few key goals, the book which ultimately serves the Data Science practitioner’s needs for delivering the successful solutions. The book that helps any experienced programmer to take on the Data Science developer journey. The book having a hands-on use case that mimics the real-world project development and delivery closely, not just a happy path type scenario. The book which focuses on the Data Science solution development lifecycle, not on just model development or a particular vendor technology. The approach taken in this book is driven by these key factors.

The book in your hand starts with basic explanation of what is Data Science, its basic concepts and application in the context of challenges and opportunities brought forward by the world-data. It moves on to discuss importance of process frameworks in software engineering in general, and frameworks that are natively meant for Data Science projects like CRISP-DM and Microsoft TDSP. It references these frameworks throughout the book and implements the hands-on use case utilizing Microsoft TDSP framework. It is observed that less than 2% of the Data Science projects realize their business value, and the reason for such low-level success is not technology. Throughout the journey of the book, great effort and attention has been given to building the contexts and concepts in a simple conversational way with focus on Data Science solution development lifecycle. Three-fourth of the book is not tied to any vendor technology; however, this version of the book utilizes Microsoft cloud based Azure ML Service platform for operationalizing the solution.

Important challenge that I faced in writing this book was maintaining a thin balance among its key aspects which were simplification of content, concept building, technical completeness, and Data Science lifecycle processes discussion. Another challenge was managing my social commitments in the field of community education, office, family, and the book writing all at the same time. It was quite hard, and I end up spending long evenings and endless weekends in moving forward, and what kept me moving was this mindset to attempt hard to lead with example. It is my sincere hope that you find this book helpful to whatever little extent in accomplishing your Data Science solutioning journey!

# Code Bundle and Coloured Images

Please follow the link to download the
***Code Bundle*** and the ***Coloured Images*** of the book:

# [https://rebrand.ly/269a55](https://rebrand.ly/269a55)

The code bundle for the book is also hosted on GitHub at **[https://github.com/bpbpublications/Practitioner-s-Guide-to-Data-Science](https://github.com/bpbpublications/Practitioner-s-Guide-to-Data-Science)**. In case there's an update to the code, it will be updated on the existing GitHub repository.

We have code bundles from our rich catalogue of books and videos available at **[https://github.com/bpbpublications](https://github.com/bpbpublications)**. Check them out!

# Errata

We take immense pride in our work at BPB Publications and follow best practices to ensure the accuracy of our content to provide with an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

**[errata@bpbonline.com](mailto:errata@bpbonline.com)**

Your support, suggestions and feedbacks are highly appreciated by the BPB Publications’ Family.

Did you know that BPB offers eBook versions of every book published, with PDF and ePub files available? You can upgrade to the eBook version at **[www.bpbonline.com](http://www.bpbonline.com)** and as a print book customer, you are entitled to a discount on the eBook copy. Get in touch with us at: **[business@bpbonline.com](mailto:business@bpbonline.com)** for more details.

At **[www.bpbonline.com](http://www.bpbonline.com)**, you can also read a collection of free technical articles, sign up for a range of free newsletters, and receive exclusive discounts and offers on BPB books and eBooks.

# Piracy

If you come across any illegal copies of our works in any form on the internet, we would be grateful if you would provide us with the location address or website name. Please contact us at [**business@bpbonline.com**](mailto:business@bpbonline.com) with a link to the material.

# If you are interested in becoming an author

If there is a topic that you have expertise in, and you are interested in either writing or contributing to a book, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/) We have worked with thousands of developers and tech professionals, just like you, to help them share their insights with the global tech community. You can make a general application, apply for a specific hot topic that we are recruiting an author for, or submit your own idea.

# Reviews

Please leave a review. Once you have read and used this book, why not leave a review on the site that you purchased it from? Potential readers can then see and use your unbiased opinion to make purchase decisions. We at BPB can understand what you think about our products, and our authors can see your feedback on their book. Thank you!

For more information about BPB, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/)

# [CHAPTER 1](#toc.xhtml_c01)

# [Data Science for Business](#toc.xhtml_c01)

Data Science is an emerging requirement for successful businesses. Data strategy is becoming a critical factor for business success and growth. Dependency on data usage for businesses has moved way beyond traditional departmental or enterprise reporting. Competitive usage of enterprise data has entered the realm of building and utilizing Data Science solutions to drive operational efficiency, deliver context-based personalization of services and offerings, and have **Machine Learning** (**ML**)/**Artificial Intelligence** (**AI**) model-assisted decision support systems and automations. This chapter provides an overview of Data Science and the scope of its application in business. It also touches upon its responsible use and implementation in terms of ethical and legal principles.

# [Structure](#toc.xhtml_s1a)

In this chapter, we will discuss the following topics:

*   Application programmer to Data Science professional
*   What is Data Science?
*   Unprecedented scope of Data Science
*   Data Science application
*   Big Data, **Data Mining** (**DM**), **Machine Learning** (**ML**), **Deep Learning** (**DL**), **Artificial Intelligence** (**AI**), and Data Science
*   Legal, ethical, and security aspects of Data Science
*   Methodology used in organizing this book

# [Objectives](#toc.xhtml_s2a)

At the end of this chapter, you should be able to:

*   Describe and differentiate ML, DL, AI, Big Data, and Data Science.
*   Understand the scope and application of Data Science.
*   Explain the responsible use of Data Science.

# [Application programmer to Data Science professional](#toc.xhtml_s3a)

As an application programmer, we deal with data for things like recording data, adding validations, performing aggregations, efficiently storing and retrieving data, developing transactional reports, performing data fixes, making sure data types are right and optimal.

Data Science is another level of working with data than regular application development. It is about finding insights from the data that are not otherwise evident. We perform a statistical study of data and explore the relations among different data elements present in the dataset. As an example, in regular working with data, we will capture, store, and report on sales data, whereas in Data Science the focus is on how sales data are influenced by related internal and external factors, for example, how are sales affected by price, season, geography, customer demography, promotional schemes, and competitors offers.

While developing a Data Science solution, we start with studying the business goals, then define hypotheses and theories, determine data collection needs, and how to obtain required data (Data Engineering). We look at the range of values in the dataset, their mean, mode, median, standard deviation, data distribution, multicollinearity, and variance. We will conduct visual and statistical exploration of data to find out correlations among the data elements. These correlations help identify causes and effects using statistical procedures and measurements. Once influential data elements (features) in the dataset are identified, the solution will utilize these features with appropriate algorithms for training the model(s) for building insights and predicting the future outcomes. Data Science solution development also involves refining and enriching raw data into more valuable features that will make model training more efficient in determining data relations and their weightage. As a part of solution development, we need to deal with data problems like mixed scaling, skewness, class imbalances.

**Data Science is the next level of working with data, performing its statistical analysis and building predictive models.**

The purpose of the Data Science programming is to determine patterns, correlations, predictor weightages in the existing data such that relevant models can be built for predicting future outcomes. There are well-developed methods to evaluate the performance of these models in terms of their correctness and error margins when used with the newly available data.

*[Table 1.1](#c01.xhtml_tab1_1)* shows how scope, purpose, and evaluation paths are different when working with data as an application programmer and as Data Science professional:

|  | **Application programmer** | **Data Science professional** |
| **Scope** | CRUD operations. | Statistical analysis. |
| **Main purpose** | Enable business transactions. | Make predictions and extract insights. |
| **Evaluation** | Efficient storage and retrieval. | Correctness and error margin in predictions and outcomes. |

**Table 1.1:** Different aspects of application programming and Data Science solutioning

# [What is Data Science?](#toc.xhtml_s4a)

Data Science is the application of a scientific methodology to the study of data for the purpose of extracting insights and making predictions with trained models.

Its full scope comprises of defining theories and hypothesis, data collection, its statistical analysis, raw data enrichment, model building, its optimization, and evaluation. During the study of data, scientific methodology is applied to accept or reject the hypothesis based on the statistical calculations and measurements, things like significance tests, confidence intervals, measurement of correctness, and errors in making predictions.

Data scientists possess a strong passion for devising interesting questions and obtaining raw data to answer those questions. They have personalities full of curiosity, inquisitiveness, and imagination. Their skills include conducting statistical analysis of data, its numerical interpretation, utilization of programming languages like Python and R, effective verbal and written communication skills, ability to comprehend business domain to the extent of Data Science work and research and investigative mindset.

**Data Science is the application of a scientific methodology to the study of data for the purpose of extracting insights and making predictions with trained models.**

As a Data Science professional, you would understand the business goals for conducting the data science work and review the business data landscape. You will devise the plan for collecting business data, prepare and clean this data, and perform its detailed exploration and analysis. Once data validity and reliability are established, work on building the models, their testing, optimization, and evaluation. Finally, deploy the model for use with the newly available data.

# [The unprecedented scope of Data Science](#toc.xhtml_s5a)

Data Science as an area of study and application has been there for a long time albeit not with the same name. Since it is based on the concepts and principles of statistics and mathematics, it did exist in academic, and business fields for a long time. What has given birth to the unprecedented scope of Data Science application in the last couple of decades owes to the fact of tremendous advancement in Computer Science and related technologies.

**Data Science applies to every field and situation where data either already exist or can be obtained, essentially every industry, and subject.**

Earlier there were limitations in capturing, storing, and processing data. In all these aspects, there was manual human labor involved with very limited automation. During the last two to three decades (1990 onwards), there has been exponential advancement in automatic data capturing, storage, and processing technologies. For example, a number of IoT-connected devices in *2015* were *15.4 billion* that increased to *30.7 billion* by *2020* and is estimated to increase to *150 billion* by *2025*. A number of internet users by *1995* were *16 million* (*0.4%* of the world population) and by *2020* it was *4,833 million*, that is, *62%* of the world population. The volume of data created in the year *2010* alone was *2* ***Zettabytes*** *(****ZB****)* (2 trillion GBs approximately). World data in *2018* was *33 ZB* and it is estimated to grow to *175 ZB* by *2025*.

On one hand, there has been a huge progress in storage technologies, and on another their cost has been reduced significantly to make it affordable at an individual and small business levels as well. Storage cost in *1985* was *$ 100,000* per GB, in *2000* it reduced to *$7.5* per GB, in *2015* *$ 0.038* per GB and by *2020* it was *$ 0.01* per GB.

In the field of automatic data capturing, the huge amount of data gets recorded *24×7* about our personal and public life. In *2010*, there were 298 data interactions daily per person, and by the year *2025,* this is estimated to increase to 4909 interactions daily per person. Right from gadgets and appliances that we use are IoT enabled meaning they are generating and transmitting data, things like refrigerators, washing machines, cookers, security cameras, elevators, watches we wear, cell phones we use. Our communication over social media, net surfing we do, our likes, dislikes, preferences all of this gets recorded automatically. Cell phones and applications running on our cell phones collect a variety of data round the clock about us. Alone Google Maps platform is consumed by more than a billion people and *5 million* active apps and websites regularly, this generates very large location data *24×7* that is of significant interest for multiple business use cases. Smartwatches and phones capture our health and fitness data. Our spending behaviors, consumption and credit data, travel data are all getting recorded automatically. In the public life, the vehicles we use, the routes we take, public surveillance systems generate, and capture a large volume of audio-visual data. The knowledge produced in the past is getting digitized with the help of tools and technologies like image to text, searchable video contents. Telemetry data from manufacturing, transportation, utility services, and so on continue to add a large volume of real-time data that gets captured, transmitted, and saved automatically.

**The global datasphere will grow from 33 ZB in 2018 to 175 ZB by 2025\. Nearly 30% of the world’s data will need real-time processing. *(Data Age 2025)***

This level of automatic data capturing is equally matched with enormous growth in low-cost storage, and compute power. These three factors − **automatic data capturing**, **low-cost storage**, and **compute power** − together with advancement in other areas of Computer Science have facilitated the application of Data Science factually everywhere. The recent advent and faster adoption of cloud computing has removed the physical barriers further, and taken this automatic data capturing, storing, and processing to new heights.

# [Data Science application](#toc.xhtml_s6a)

Data Science applies to every field and situation where data either already exist or can be obtained, essentially every industry and subject. This is because the Data Science deals with the study of data for the purpose of extracting meaningful insights, finding answers to interesting questions, and being able to make predictions.

The advancement in automatic data capturing, low-cost storage, and compute power has opened opportunities for applying Data Science in an unprecedented scenario. Let’s take a brief look at some of those scenarios:

*   **Health services** will have data about patients visits to clinics, medical diagnostics data, medications prescribed by doctors, improvements in the patients’ health, data about diseases, and patient demographics. Data Science is applied here for a large variety of scenarios like building insights about the effectiveness of various treatments, predicting the high-risk patients for specific diseases, and preventive care that can be adopted.
*   **Educational services** like schools, colleges, universities possess data about different educational programs, student’s socio-economic data, teachers, enrollment data, student and teacher performance, dropouts, job placements. Data Science is applied for building insights about student’s engagement, teacher’s effectiveness, improvements in educational programs, determining dropout risk to help plan some preventive measures. Performance evaluations and effective formation of educational programs.
*   **Sales and services** companies like telecom providers, insurance providers, hospitality industry, manufacturing. Service providers have data about various services and products they offer, data about existing customers, data about the bundling of services, promotions, customer service consumption, feedback, and so on. Data Science is applied for driving customer satisfaction campaigns, proactive maintenance of infrastructure, profitable grouping of services, adjustments, and alterations for different geographies and seasons, effective stock management, early identification of risk of customer churn.
*   **Governance**, different state, and central governments possess very large valuable data about cities and populations at large, their socio-economic data, demographic data, educational and employment data, health data, criminal data, developmental data. Data Science can greatly help in extracting insights for objective evaluation of successes and challenges in all the important areas that affect the well-being of society at large. These insights and predictions will help in the efficient allocation of resources and execution of developmental projects.
*   **Financial sector** is another important field where a very large number of financial transactions take place daily. In *2019*, daily average transactions in the Forex market were to the tune of *6.6 trillion* U.S. dollars. NPCI platform for retail payments and settlements in India recorded *4,428 million* transactions in *2014-15* which reached *42,660 million* transactions in *2019*−*2020*. Extracting insights and patterns from this huge volume of transactions is possible only with the use of Data Science. The determination of new opportunities, cross-selling, and detection of fraudulent transactions and much more can be achieved with the application of Data Science.
*   **Research and analysis** is closely related to the scientific methodology of Data Science. Research work revolves around building theories and hypotheses, conducting experiments, collecting, and analyzing data to prove or reject the hypothesis. Hence, the research and data science are very closely related.

    **Health, education, governance, trade, and commerce are some examples where Data Science can be applied for extracting insights and making predictions.**

*   **Intelligent applications** are another big area for applying Data Science. User’s historical and contextual data is utilized in building the models that help in delivering the personalized application behavior, preferences, and choices. This produces highly adaptive applications with higher user satisfaction and retention.

# [Big Data, DM, ML, DL, AI, and Data Science](#toc.xhtml_s7a)

Multiple terms related to Data Science are used interchangeably at times, some of them have overlapping roles and meanings but each has its own unique purpose, application, and scope. Let’s look at each one of these.

Big Data is what the name suggests, it is a very large volume of data, that gets generated at a high rate (velocity), is of variety like structured, unstructured, text, audio, images, and video. Just to get some sense of how big the big data is, global data grew from less than 20 **ZB** in *2016* to 33 ZB in *2018*, and it is estimated to grow to 175 ZB by *2025*. A Zettabyte is *1,099,511,627,776 gigabytes*, and 1 GB is enough to store 1000 books where each book is of *1000 pages* approximately. Hours of video uploaded to YouTube every minute have increased from *6* in *2007* to *500* in *2019*. Automated cars are estimated to create data in the range of 3 terabytes each hour. It is estimated that there will be *150 billion* connected devices by *2025* that will produce 90 ZB data in the year *2025* alone. Big Data did not evolve alone from small to big, rather there are a host of other technologies which made the equal strides to produce what is generally known as Big Data, some of these are Big Compute, Big Connectivity, Big Storage. *[Figure 1.1](#c01.xhtml_fig1_1)* depicts this ecosystem of Big Data. Big Data is not **Artificial Intelligence** (**AI**), **Machine Learning** (**ML**), **Deep Learning** (**DL**), or Data Science.

***Credit:** Big Data numbers quoted are based on publicly available market research from Thomson Reuters, IDC Data Age 2025, Statista:*

![](images/Figure-1.1.jpg)

**Figure 1.1:** Big Data is the result of strides in multiple technologies

**Big Data is an outcome of a host of other big strides in technology like Big Storge, Big Compute, and connectivity. It is not ML, DL, AI, or Data Science by itself.**

*   **Data Mining (DM)** is the process of knowledge discovery from the large volume of data. Algorithms are used to determine patterns and relations in the data that are not otherwise apparent in the raw data. Identifying such hidden relations in the data help in making more effective inferences and decisions. Data Mining if extended into building prediction models overlaps with Machine Learning.
*   **Machine Learning (ML)** is an approach to making programmable machines learn to perform tasks by learning from the past facts (data) with the building of models that are based on different algorithms. Which algorithm to choose will depend upon the problem type. The ML approach to making machines perform the tasks is different from making the machines do specific things by programming. When the program is written, we explicitly hand-code the implementation logic and the machine executes the coded instructions to produce the results. In ML, we don’t code the exact implementation logic, rather machine derives the logic itself based on the algorithm used. In this sense, we can say ML is the next level of performing the tasks by the machines that are beyond the level of programming. ML models can be built with small to moderate size datasets as well.
*   **Deep Learning (DL)** is a subset of Machine Learning which works with very large datasets – typically millions of data points - to build the models that solve complex problems. DL models can’t be developed with small datasets. Another aspect of how DL differs from ML is how to choose the factors in the data that have high impact on the outcome. In ML this activity is performed by the ML engineer and domain expect as part of *feature engineering*. While doing the DL model development, DL algorithm is itself able to determine important factors and can learn hidden patterns from the data itself, but still data must be properly labeled, which is tagging of raw data by human labelers. Things like computer vision, voice recognition are some applications of deep learning.

    **Deep Learning is the subset of ML that is utilized to solve complex problems. DL model’s big advantage is their automatic feature engineering with large datasets.**

*   **Artificial Intelligence** (**AI**) is making machines learn and apply intelligence on the pattern of the human learning experience by utilizing the advancement in several fields and technologies. The core of these AI enabling technologies are ML/DL, **Automatic Speech Recognition** (**ASR**), **Natural Language Processing** (**NLP**), Cognitive Computing, GPUs, high-speed networks, Big Data, cloud datacenters, and IoT. AI can be applied to augment human intelligence in every field, automate processes, and control with much more accuracy and safety, intelligent networks to smart homes and cities. *[Figure 1.2](#c01.xhtml_fig1_2)* shows core technologies and fields that enable AI:

    ![](images/Figure-1.2.jpg)

    **Figure 1.2:** AI enabling technologies

*   Data Science is a multi-disciplinary subject of processes, scientific methodology, data preparation and cleaning, building models and using algorithms, producing insights and predictions. In essence, Data Science makes use of all the disciplines of programming, ML, DL, and AI.

    *[Figure 1.3](#c01.xhtml_fig1_3)* shows this relationship among programming, ML, DL, AI, Big Data, and Data Science:

    ![](images/Figure-1.3.jpg)

    **Figure 1.3:** Relationship among Data Science related disciplines

# [Legal, ethical, and security aspects of Data Science](#toc.xhtml_s8a)

We are at the beginning of the data revolution, 90% of the world data in *2017* was created during *2015−2016*, and the rate of new data generation in *2017* was *2.5 billion* gigabytes per day. There is also an enormous trend of data adoption in managing personal and professional life. Businesses of all sizes run their daily activities with significant utilization of data and data services. Let’s see some examples of this data adoption and its consequences.

**Algorithms do not solve the problem of human bias by itself. Their implementation must be audited for legal and ethical compliance.**

Social, financial, criminal, and demographic data is being utilized on daily basis for making decisions. Insights and predictions produced from such data with the help of algorithms are referred by the law enforcement agencies, judicial systems, developmental planners, and corporates houses. While there is a significant benefit in adopting data-based decisions, there is also a high risk of errors in its use and misuse.

Financial services and banks while processing the credit applications would refer to the past credit data and financial transactions of an applicant and use that as one main factor in approving or declining the application. They will also make use of algorithms-driven software to assess the range of bad credit risk. Applicants whose financial transactions are not available will be at disadvantage; similarly, how the algorithm functions in determining credit risk will have an impact on the decision.

Data is transforming into a powerful tool and significant leverage, largely in the hands of few corporates. Data directly affect individuals, organizations, and society in a variety of ways. This modern power base needs to be governed such that its benefits are realized and the harm it can potentially cause is controlled with an appropriate legal and ethical framework. In the past, other important revolutions took place like Agrarian and industrial revolutions, but enough attention was not paid in identifying and controlling the harmful effects of such revolutions, for example, the industrial revolution was not designed for sustainability and the outcome is the global environmental crisis.

**Data revolution and big data bring big benefits as well as problems unless there is not a strong ethical and legal framework in place.**

The reason it is important to study ethics and laws for data science is to ensure responsible use of data, staying ahead and competitive. Data revolution without a strong legal and ethical framework is a high-risk composition.

The ethical side of working with data is to uphold values concerning one’s own wellbeing and the well-being of others. Being mindful of considerations like equality, trust, and autonomy. Data affects in all aspects of its life cycle, right from how it is collected, stored, processed, visualized, and finally used in decision making. Every element of our society can get affected by data, be it individual, group, society, citizens, customers, employees, businesses, and the government.

**Data collection** is the most critical aspect where legal and ethical issues can arise. Essential things to consider here are, is data collection inclusive, is collection authorized and consented, are data collection risks communicated clearly, is the required professional competency engaged, is bias in the collection controlled. Secure data storage is another high impacting legal and ethical issue. Breach of data security has significant moral, legal, and financial implications. Data processing and the use of algorithms need careful auditing for accuracy, transparency, and fairness. For example, algorithms used by social media platforms like Twitter, Facebook must be regularly audited to ensure compliance with legal and ethical principles. Data science insights and results must be looked upon critically. Finally, the purpose and use of the data processing results must meet legal and ethical principles. *[Figure 1.4](#c01.xhtml_fig1_4)* depicts this relation of dependence between core processes involved in the implementation of Data Science solutions from legal and ethical aspects:

![](images/Figure-1.4.jpg)

**Figure 1.4:** Legal and ethical consideration of core Data Science processes

Data Science solutions and results have an impact on the rights of individuals and organizations. There are overlapping interpretations among intellectual property, privacy, transparency, regulatory authority, and moral responsibilities. It is the law and ethics that will be responsible for bringing the clarity, resolving the issues, and protecting the rights of individuals and organizations.

There are several other challenges when it comes to laws governing data, its processing and usage. First, there is a little law available compared to the complexities that can potentially arise while collecting and working with data. The current legal system that is evolved over a period, has its territorial scope and application. While laws are bound to states and countries, data is generally not tied to a specific geography. This non-territorial nature of data makes it difficult to apply laws bound to specific territories. The legal system is still catching up to put the legal framework in place for governing data revolution.

**There is a little law available compared to the complexities that can potentially arise while collecting and working with data.**

The **General Data Protection Regulation** (**GDPR**) was agreed and adopted by the European Parliament in *2018*. GDPR replaced EU’s earlier *Data Protection Directive 95/46/EC*, and GDPR is the primary law, regulating how companies protect EU citizens' personal data. The **Personal Data Protection** (**PDP**) **Bill 2019** was tabled in the Indian Parliament in *December 2019*, it is being analyzed to finalize the draft law. The United States doesn’t have single encompassing law like EU’s GDPR, there are Federal Trade Commission's **fair information practice principles** (**FIPPs**) guidelines that are widely accepted as reference for fair information practices. UN adopted **PERSONAL DATA PROTECTION AND PRIVACY PRINCIPLES** in *Oct 2018*.

# [Methodology used in organizing this book](#toc.xhtml_s9a)

Most parts of this book, its content, and concepts apply irrespective of any specific Data Science technology and vendor. In this book, however, we will use Python for coding and Microsoft Azure platform for deploying and operationalizing the solution, particularly Azure Machine Learning service that supports all major open-source frameworks and libraries.

This book will utilize the real-world publicly available **Home Mortgage Disclosure Act (HMDA)** dataset from FFIEC for explaining and demonstrating key concepts of implementing a Data Science solution. We will use this dataset for end-to-end implementation and will also produce the final report of that implementation.

The focus of this book is on the core Data Science implementation process with practitioners’ needs in view. Concepts, tools, and technologies are discussed and utilized from this perspective. This book strives to enable the reader to look at other existing or future tools and technologies and map their alignment and use for implementing the core data science processes.

**Most parts of this book, its content and concepts apply irrespective of any specific Data Science technology and vendor, it focuses on practitioners’ needs.**

We will use Python and various Data Science related frameworks and libraries (for example, **`scikit-learn`**, **`seaborn`**, **`matplotlib`**), and Azure ML service.

# [Conclusion](#toc.xhtml_s10a)

In this chapter, we laid out the conceptual foundation for starting the journey of studying, practicing, and implementing Data Science solutions. We started by explaining the difference between working with data as a programmer and Data Science professional. Then we explained the commonly referred terminology of Data Science. We discussed big data and the ecosystem of technologies that made the big data revolution the reality of our time. We examined the factors that led to unprecedented scope of Data Science, its application in different businesses, and services. Finally, the importance of a strong ethical and legal framework for effective governance of Data Science use.

In the next chapter, we will cover Data Science project development methodology, team, and project processes, various roles, and best practices for successful project implementation.

# [Points to remember](#toc.xhtml_s11a)

*   Data Science is the next level of working with data, where statistical analysis, correlations, and predictor weights are determined for building predictive models.
*   Data scientists possess a strong passion for devising interesting questions, obtaining raw data, enriching, and processing this data to answer those questions.
*   Data Science is the application of a scientific methodology to the study of data for the purpose of extracting insights and making predictions with trained models.
*   Data Science is applicable to every field and situation where there is data. Health, education, governance, trade, and commerce, transportation are some examples.
*   Big Data is not AI, ML, DL, or Data Science by itself. It is the outcome of big strides in several technologies like big storage, big compute, big connectivity, and IoT.
*   Data Science solution development utilizes programming, ML, DL, and AI depending upon the kind of problem it attempts to solve.
*   Responsible use of Data Science requires a strong legal and ethical framework to ensure its use is inclusive, professional, unbiased, secure, accurate, transparent, and fair.

# [Multiple choice questions](#toc.xhtml_s12a)

1.  **Focus of business application programmers while working with data is:**
    1.  Facilitate processing of business transactions.
    2.  Perform statistical analysis.
    3.  Extract insights.
    4.  Make predictions.
2.  **Data Science professionals work with data primarily for:**
    1.  CRUD operations.
    2.  Efficient data storage.
    3.  Extracting insights and making predictions.
    4.  Faster data retrieval.
3.  **Data Science activities comprise of:**
    1.  Making use of AI.
    2.  Building ML models.
    3.  Creating DL models.
    4.  Exploring, cleaning, and preparing data for building ML, DL, and AI models.
4.  **Data Science applies to:**
    1.  **Artificial intelligence** (**AI**) in robotics.
    2.  Data analytics utilizing ML, DL, and AI models.
    3.  **Machine Learning** (**ML**) models in manufacturing.
    4.  **Deep Learning** (**DL**) models in **Natural Language Processing** (**NLP**).
5.  **Big data is defined as:**
    1.  Utilization of ML, DL, and AI.
    2.  Application of Data Science.
    3.  Realtime data.
    4.  Large volume of data, that continues to grow at very high rate.
6.  **Use of legal and ethical framework in Data Science is to:**
    1.  Ensure high-profit margins.
    2.  Provide safety of IT companies.
    3.  Implement responsible use of Data Science for the wellbeing of all.
    4.  Speed up faster adoption of cloud computing.

# [Answers](#toc.xhtml_s13a)

1.  **A**
2.  **C**
3.  **D**
4.  **B**
5.  **D**
6.  **C**

# [Questions](#toc.xhtml_s14a)

1.  What is Data Science?
2.  Define and differentiate these terms: programming, ML, DL, AI, and Data Science?
3.  Why is a legal and ethical framework required in Data Science?
4.  How has big data affected Data Science?

# [Key terms](#toc.xhtml_s15a)

*   **Data Science**: Data Science is the application of a scientific methodology to the study of data for the purpose of extracting insights and making predictions with trained models.
*   **Machine Learning** (**ML**): An approach to making programmable machines learn to perform tasks by learning from the past facts (data), using algorithms, and building models.
*   **Deep Learning** (**DL**): It is a subset of ML which works with very large datasets – typically millions of data points - to build the models that solve complex problems. DL self learns the features to be used in model building unlike ML process.
*   **Artificial Intelligence** (**AI**): It is making machines learn and apply intelligence on the pattern of human learning and intelligence by utilizing several fields and technologies.
*   **Big Data**: It is a very large volume of data, that gets generated at a high rate (velocity), is of variety like structured, unstructured, text, audio, images, and video. It is not ML, DL, AI, or Data Science by itself.

# [CHAPTER 2](#toc.xhtml_c02)

# [Data Science Project Methodologies and Team Processes](#toc.xhtml_c02)

In the Data Science project, like other projects, various activities are planned and executed to realize the project goals. It is however observed that only *27%* of the Data Science projects are regarded as successful, with only 13% of organizations achieving full-scale production (*Data Science Summit 2016*). According to the recent *Gartner report*, only *15–20%* of the Data Science projects get completed, and only about *8%* of them generate value. Major contributors to such a high rate of failure of Data Science projects are not the technology or the available skills, rather inadequate understanding, and practice of the Data Science processes. The Data Science project team needs to be aware of the importance of adopting a strong and effective process in performing the project work. It is for this reason, I want to discuss this problem upfront and talk about different Data Science process frameworks in this chapter.

# [Structure](#toc.xhtml_s16a)

In this chapter, we will discuss the following topics:

*   What is the process and its importance?
*   Data Science from a process perspective.
*   Software engineering and Data Science – similarities and differences.
*   Data Science project methodologies and processes.

# [Objectives](#toc.xhtml_s17a)

At the end of this chapter, you should be able to:

*   Understand the significance of processes for a successful Data Science project.
*   Distinguish between software engineering and Data Science work.
*   Gain knowledge about various Data Science process frameworks.

# [What is a process and its importance?](#toc.xhtml_s18a)

A **process** specifies a set of activities in detail, their interaction, and sequence of execution to achieve a result. The process is the efficient method of conducting activities to achieve a maximum result. These efficient methods are direct outcomes from previous experiences, and they continue to evolve from time to time based on the new learnings. Processes produce best practices, and best practices increase efficiencies. Process-driven execution of activities and tasks make the results predictable, and repeatable. They help in reducing the risks and facilitate the execution at scale. In the long run, strong, and efficient processes deliver the results in a cost-effective way.

When work is conducted without following a process, there is a high chance of unpredictable results. Risks and uncertainties about the outcome of an activity grow manifold. Randomly the results could be satisfactory or highly substandard. Process-less functioning and execution of any work deprive the opportunity of its standardization, with the result it cannot be conducted on the scale. With a lack of standardization and constraints in scalability, its economic viability is also greatly affected. *[Table 2.1](#c02.xhtml_tab2_1)* provides the general comparison between adoption and absence of process in executing the work:

![](images/Table-2.1.jpg)

**Table 2.1:** Effects of adopting and ignoring project execution process

**The process is the efficient method of conducting activities to maximize the result. These are outcomes of the past experiences and evolve over time.**

Processes have been developed and utilized in almost all fields of work. Some examples are **Total Quality Management** (**TQM**), Six Sigma, **Business Process Re-Engineering** (**BPR**), Lean, **Software Development Life Cycle** (**SDLC**), **Rapid Application Development** (**RAD**), Agile development. The most prominently used processes and methodologies in Data Science are KDD, CCC Big Data Pipeline, CRISP-DM, Microsoft’s **Team Data Science Process** (**TDSP**), Domino’s **Data Science Life Cycle** (**DSLC**), **Data Driven Scrum (DSS)**, and SEMMA. We will discuss Data Science methodologies in detail in upcoming sections.

# [Data Science from a process perspective](#toc.xhtml_s19a)

Data Science work is about the exploration of data, the discovery of insights, and determining the probabilities of the future outcome. In this aspect, it is functionally closer to scientists working in a lab, performing research work to explore, and discover. This intrinsic nature of the Data Science work that is characterized by experimentation and exploration, puts it in a different domain from software engineering.

**Data Science work is functionally closer to the exploration of natural resources or the work performed by scientists in the lab.**

It is very important to recognize and understand the nature of performing Data Science work so that the right processes and methodologies are adopted. Expectations from such a work need to be realistic, assessment of risks, and potential returns ought to be well understood. In the analogy of exploration of natural resources at a particular geographic location, the outcome may conclude with no discovery. Similarly, in the analogy of scientists performing experiments in the lab cannot have a definite timeframe as to when the final results will be accomplished. Indeterminate timeframe and non-conclusive results in the first attempt of Data Science solution development is an important consideration to be aware of in planning and execution.

# [Software engineering and Data Science](#toc.xhtml_s20a)

Software engineering and Data Science development both build upon development lifecycle, collaboration process, and implementation platform as shown in *[figure 2.1](#c02.xhtml_fig2_1)*:

![](images/Figure-2.1.jpg)

**Figure 2.1:** Primary building blocks of software development and Data Science solution

During the last three to four decades particularly, multiple process frameworks have evolved to address the needs of lifecycle and collaboration aspects of software engineering and Data Science. Given the similarities between the two fields, process frameworks developed for software engineering were applied for delivering Data Science projects, this resulted in problems, and issues like mismatch in expected outcomes, timelines, and so on. These fields differ greatly and need their own processes and methods. Therefore, we should get a good grasp of similarities and differences so that the right processes are adopted for the Data Science work.

We write code while doing software engineering and Data Science work, but there are differences in what we write the code for and possible outcomes of such code. There are differences in how we evaluate the performance of the code between these two fields. How the code behaves over the period of time also differs as shown in *[figure 2.2](#c02.xhtml_fig2_2)*:

![](images/Figure-2.2.jpg)

**Figure 2.2:** Core differences between software engineering and Data Science work

Coding for Data Science and software engineering differs in terms of its inputs, process, and output. *[Figure 2.3](#c02.xhtml_fig2_3)* shows the coding aspect of Data Science work:

![](images/Figure-2.3.jpg)

**Figure 2.3:** Input, process, and output of Data Science work

In software engineering, coding is done against specifications that produce the same output for the same input data every time the code is executed as depicted in *[figure 2.4](#c02.xhtml_fig2_4)*:

![](images/Figure-2.4.jpg)

**Figure 2.4:** Input, process, and output of software engineering

To sum up, we saw that the software engineering and Data Science do have some similarities, but they differ greatly in their purpose, execution, results, and process. Data Science work cannot be shoehorned in the time-boxed methodologies of the Software Engineering. It is a creative analytical process that has elements of trial and error. Discovery and building of insights cannot be scheduled. For example, the widely used SCRUM methodology in Software Engineering that is bound to sprint deliverables and estimates cannot be applied as is to Data Science work. This is the reason Data Scientists disdain from providing work-size estimates. Good progress has been made in the development of Data Science native methodologies and processes, that is what we will discuss in the rest of this chapter.

**Data Science work is a creative analytical process that cannot be shoehorned in the time-boxed methodologies of the software engineering.**

# [Data Science project methodologies and processes](#toc.xhtml_s21a)

Like software engineering, Data Science also has three aspects to its process framework. These are the **lifecycle process**, **team collaboration process**, and **implementation tools/platform guidelines**. Different Data Science process frameworks evolved over the period of time, and they differ in whether they cover one, or two, or all these three aspects. They also differ in the level of details they provide as we will see under the explanation of each process framework.

In this section, we will go over Data Science native process frameworks. The ones we will cover are **Knowledge Discovery in Databases** (**KDD**), **Computing Community Consortium** (**CCC**) Big Data pipeline, **Cross-Industry Standard Process for Data Mining** (**CRISP-DM**), Domino’s **Data Science Life Cycle** (**DSLC**), Microsoft **Team Data Science Process** (**TDSP**), **Sample Explore Modify Model Assess** (**SEMMA**), **Data-Driven Scrum** (**DDS**).

# [Knowledge Discovery in Databases](#toc.xhtml_s22a)

The phrase knowledge discovery in databases was coined at the first KDD workshop in *1989*; *Piatetsky-Shapiro* organized the first three KDD workshops in *1989*, *1991*, and *1993*. There were subsequent conferences on this topic as **KDD-95** and **KDD-96** (*AI Magazine Volume 17 Number 3*). **Knowledge Discovery in Databases** (**KDD**) defines an overall process of discovering useful knowledge from data, whereas data mining or machine learning is one step in that process as shown in *[figure 2.5](#c02.xhtml_fig2_5)* from KDD documentation:

![](images/Figure-2.5.jpg)

**Figure 2.5:** An overview of the steps that comprise the KDD process

This process involves performing the following broad list of activities:

1.  Understanding the application domain and the business goal from the customer’s viewpoint.
2.  Determining the data required for the discovery process to begin. Selecting what is available and producing what is not available (**Selection** step).
3.  Pre-processing and cleaning the selected data. Activities like removing noise from the data, deciding the approach of handling missing data, treating class imbalances, and so on (**Preprocessing** step).
4.  Data reduction and projection, identifying features that represent the underlying situation in a most effective and representative way (**Transformation** step).
5.  Picking the most suitable algorithm for the given KDD goal, for example, **classification**, **regression**, **summarization**. Performing exploratory analysis, and the selection of hypothesis and the model. Conducting the data mining work to find the interesting patterns in the data that has come from successfully completing the preceding steps (**Data Mining** step).
6.  Interpreting and evaluating the patterns found from data mining. At this point, we may need to repeat one or more steps from the preceding steps (**Evaluation** step).
7.  In this concluding step, the knowledge gained is presented to the users and utilized to fulfill the goal of conducting the KDD process.

# [CCC Big Data pipeline](#toc.xhtml_s23a)

CCC Big Data pipeline white paper was published in *2012*. It was the outcome of the research work performed by multiple researchers’ that was focused on challenges and opportunities brought in with big data. This framework laid out the flow of Big Data processing pipeline as five distinct stages. It also highlights important cross-cutting challenges as shown in *[figure 2.6](#c02.xhtml_fig2_6)* from CCC documentation:

![](images/Figure-2.6.jpg)

**Figure 2.6:** The Big Data analysis pipeline and cross-cutting challenges

CCC whitepaper also discussed the system architecture challenges prevalent at the time of writing the whitepaper in *2012,* for example, the need of unified storage for supporting different phases of processing pipeline instead of moving the data from one system to another.

This framework highlights five key challenges while working on different phases of the data processing pipeline, which are heterogeneity of data, its scale, timeliness, privacy, and human collaboration. It is important to note that the collaboration aspect listed here is human ingenuity in the loop of computational analysis.

Let’s take a brief look at the different phases of this pipeline:

*   **Data acquisition and recording**: This phase is about setting up data systems that cater to the challenge of filtering the noise in the data without losing the useful information. The system generates the metadata automatically and captures data provenance that helps in data linkage thereby increase the accuracy of interpretation.
*   **Extraction/cleaning/annotation**: Transforming the data into a structure that is suitable for analysis and where data anomalies have been identified and treated.
*   **Data integration, aggregation, and representation**: The purpose of this phase is to get data ready for analysis, and model building. Given the heterogeneity of data and its scale, it is essential to have an automated integration and interpretation of differences in the semantic models (modeling that captures meaning and relationships in data).
*   **Analysis/modeling**: In this phase of the big data pipeline, analysis and modeling work are carried out. There are still challenges that big data is noisy, heterogenous, inter-related, and element of untrustworthy.
*   **Interpretation**: The results produced at the end of the processing pipeline need to be interpreted and contextualized to derive insights. There is a risk of wrong conclusions and errors that may be caused by multiple factors like erroneous data, assumptions, transformations errors, and so on. It is therefore important not just to present the results, rather to provide supplementary information that explains how the results were derived through the processing pipeline.

# [CRoss-Industry Standard Process for Data Mining](#toc.xhtml_s24a)

CRISP-DM was conceived in *1996* by the joint effort of three companies, *Daimler Chrysler* (then *Daimler-Benz*), SPSS (then ISL), and NCR. It was funded by the *European Commission* and developed through a series of workshops and published in *1999* as **CRISP-DM 1.0**. The development of this framework heavily utilized the project experiences of its working group members across the industries before releasing its first version.

Prominent features of CRISP-DM methodology are as follows:

*   It is described as a hierarchical process model, in which tasks are arranged in four levels – from generic to specific: **phases**, **generic tasks**, **specialized tasks**, and **process instances**.
*   Each phase is comprised of a set of generic tasks with their explanation. These generic tasks are then mapped to specialized tasks which describe how the task needs to be executed. Finally, the process instance is the record of what tasks were carried out and how they were performed.
*   Horizontally, the CRISP-DM methodology categorizes tasks into reference model and user guide. The reference model provides an overview of the phases, the tasks to be performed in each phase, their relationships, and the outcome of each such task.
*   CRISP-DM reference model phases show the iterative nature of Data Science work as a whole (outermost circle), and iteration between the phases like business understanding and data understanding, Data preparation, and modeling. Evaluation phase outcome could require additional work in the business understanding phase, and another iteration through the lifecycle phases as shown in *[figure 2.7](#c02.xhtml_fig2_7)* from CRISP-DM documentation:

    ![](images/Figure-2.7.jpg)

    **Figure 2.7:** Phases of the CRISP-DM reference model

*   CRISP-DM reference model also provides a mapping among phases, tasks, and outcomes as shown in *[figure 2.8](#c02.xhtml_fig2_8)* from CRISP-DM documentation:

    ![](images/Figure-2.8.jpg)

    **Figure 2.8:** Phases, generic tasks, and outputs of the CRISP-DM reference model

*   CRISP-DM user guide provides a detailed list and a description of the tasks and their outputs under each phase. In addition to that, it also provides a detailed list of activities to perform for a given task to achieve the desired output.
*   The CRISP-DM has one full section that describes the reports to be produced at each phase. It describes the purpose of each such report(s) and its contents in detail. Consumers of these reports may or may not have been involved in a particular phase or the entire project. These reports are not *1:1* mapping to the outcomes listed under the reference model or user guide. *[Table 2.2](#c02.xhtml_tab2_2)* summarizes report(s) and/or contents of these reports for each phase:

    | **Phase** | **Reports** |
    | Business understanding | The single report containing background, business objectives, success criteria, inventory of resources, requirements, assumptions, constraints, risks, and contingencies and terminology. Costs and benefits; data mining goals and success criteria; project plan and initial assessment of tools and techniques. |
    | Data understanding | Results of this phase are documented into several reports. Examples are initial data collection report, data description report, data exploration report, and data quality report. |
    | Data preparation | Dataset description report, that describes the pre-processing steps and the process by which it was produced. |
    | Modeling | Report that contains modeling assumptions, test design, model description, and model assessment. |
    | Evaluation | Report that will cover data mining results in the context of business success criteria, process review, and a list of possible actions. |
    | Deployment | The report describing the deployment plan, monitoring and maintenance plan, and final report. |

    **Table 2.2:** Summary of report(s) and/or content of each phases in CRISP-DM

The CRISP-DM documentation also has an appendix section that further elaborates framework terminology, description of data mining problem types, and examples.

# [Domino’s Data Science Life Cycle](#toc.xhtml_s25a)

Domino Data Lab, also a provider of the Data Science platforms, came up with a Data Science lifecycle whitepaper in *2017*. This whitepaper draws upon the experiences from the fieldwork carried out with hundreds of Data Science projects, and the inspiration from the earlier framework particularly CRISP-DM. It is organized into five chapters, the first three cover the goals, challenges, and diagnosis in doing Data Science projects. The fourth chapter is on project recommendations and a description about the Data Science lifecycle methodology. The fifth chapter describes the ways to make Data Science practice stable and scalable by setting measurements in everything that is done. It ends with the description of people roles and organization design for successful implementation.

In terms of the goals, DSLC lays emphasis on alignment with business objectives and results that are reliable, scalable, and produce a positive impact on the business decision making. It lists the following as main challenges:

*   Solving the wrong problem by inadequate understanding of the use case itself.
*   Working on the problem that is either already resolved or not reproducible.
*   Utilizing sub-optimal collaboration processes and tools.
*   Unable to keep the pace with business needs and timelines.
*   Hurdles in the adoption of the solution.
*   Insufficient user training and awareness.
*   Challenges in maintaining and updating the Data Science solutions.
*   Problems in scaling the new solution development.

**Data Science Life Cycle** (**DSLC**) methodology is laid out as six phases and activities to be performed in each phase, their flow of execution, and outcome. It also maps the roles with the activities and high-level listing of tools and technologies relevant to each phase in the lifecycle. *[Table 2.3](#c02.xhtml_tab2_3)* shows the summary of DSLC phases, activities, and outcomes. For a detailed look at the flowchart refer to *Domino’s DSLC whitepaper 2017*. This methodology emphasizes the iterative aspect of Data Science work, some of these iteration points are needed for additional data, the outcome of business and technical validation, deployment readiness, and lastly improvement areas:

| **Phase** | **Activities** | **Outcome** |
| Ideation |  
*   Project scoping
*   Feasibility assessment

 |  
*   Kick-off/abandon project
*   Model requirements Doc

 |
| Data acquisition and exploration |  
*   Identify data sources
*   Procure required data
*   Explore data
*   Prepare data

 | Data dictionary |
| Research and development |  
*   Generate hypothesis
*   Conduct experiments
*   Assess results
*   Identify new data needs

 | Share insights |
| Validation |  
*   Business validation
*   Technical validation

 | Publish validation results |
| Delivery |  
*   Plan delivery
*   Build test infrastructure
*   Deploy
*   Conduct UAT

 |  
*   Share UAT results
*   Rollout to users

 |
| Monitoring | Monitor usage, performance, and business value |  
*   Document business values achieved
*   Identify improvement areas

 |

**Table 2.3:** Summary of phases, activities, and outcomes of Domino’s DSLC

Salient features and focus of this methodology are:

*   Engaging stakeholders early in the lifecycle and focus on business value and ROI.
*   Reusability and reliability.
*   Getting into the cadence of delivering incremental value to the business.
*   Upfront planning for operationalizing the Data Science solution, its monitoring, and maintenance.
*   Guideline on making Data Science work scalable by adopting the culture of measurements and KPIs for everything including Data Science work. Reduction in time-to-iterate and socializing Data Science work in the organization.
*   On the people front, awareness about less understood but critical roles like **Data Product Manager** and **Data Storyteller**.

DSLC identifies the following as main factors that contribute to the sub-optimal outcomes of the Data Science projects:

*   Critical stakeholders from business, IT, and executives not fully engaged.
*   Limited culture of introspection with this relatively young discipline of Data Science.
*   Missing other roles on the project for change management, feasibility assessment, rapid prototyping, ROI estimations, trainings, and stakeholder’s education.
*   Lack of awareness that Data Science work is not the application of tried-and-tested resolution on every problem type in the first attempt, it is rather an iterative solution development process.
*   Disconnected from the business criticalities in terms of timeline and primary goals.
*   Lag in the adoption of effective processes to make Data Science work scalable and cost-effective.
*   Gaps in the overall realization that Data Science and software engineering work are widely different.

# [Microsoft’s Team Data Science Process](#toc.xhtml_s26a)

Team Data Science Process is an agile, iterative, Data Science methodology for efficient delivery of predictive analytics solutions. TDSP especially caters to the Data Science usage for delivering of intelligent business applications and is suitable for other use cases as well where Data Science is relevant as described in the previous chapter in detail. TDSP was launched in *2016* and is maintained by Microsoft.

TDSP covers all three aspects of delivering a successful Data Science solution, that is, **lifecycle process**, **team collaboration process**, and **tools and platform guidelines**. It has the following key components:

*   Data Science lifecycle
*   Standardized project structure
*   Infrastructure and resources
*   Tools and utilities

# [Data Science lifecycle](#toc.xhtml_s27a)

TDSP outlines the lifecycle of developing the Data Science solution in five major stages. Each stage has its goals, how-to, and artifacts defined in detail. These stages are:

*   Business understanding
*   Data acquisition and understanding
*   Modeling
*   Deployment
*   Customer acceptance

TDSP lifecycle comprises of its stages and their iterative flow. Initial lifecycle flow and subsequent iteration among various stages (**Business Understanding**, D**ata acquisition and understanding**, **Modeling**, **Deployment**) are intertwined together. One can even combine TDSP with other methodologies, for example, CRISP-DM, in that case, one can utilize CRISP-DM for lifecycle process and TDSP for collaborative and platform processes. TDSP lifecycle is shown in *[figure 2.9](#c02.xhtml_fig2_9)* from TDSP documentation:

![](images/Figure-2.9.jpg)

**Figure 2.9:** Microsoft TDSP lifecycle process

TDSP provides a mapping among lifecycle stages, tasks, artifacts, and roles as shown in *[figure 2.10](#c02.xhtml_fig2_10)* from TDSP documentation:

![](images/Figure-2.10.jpg)

**Figure 2.10:** TDSP mapping among lifecycle stages, roles, tasks, and artifacts

# [Standardized project structure](#toc.xhtml_s28a)

TDSP facilitates effective team collaboration by standardizing the development process of the entire team across roles. Its jump-start document templates and project structure are laid out in granular detail that eases organizing the code, project documents, and sample data. This enables knowledge sharing within the project team and across projects. It brings standardization in a folder structure, version control, feature tracking, roles, and deliverables. Such a common structure helps to understand the work that is already done by others. Its templates are available under publicly available git repository. TDSP templates are grouped into code, documents, and sample data as shown in *[table 2.4](#c02.xhtml_tab2_4)*:

| **Template group** | **Description** |
| **Code** | Contains folders and necessary instructions, naming conventions for storing artifacts of three stages of Data Science lifecycle, for example, data acquisition and understanding, modelling, and deployment. |
| **Docs** | Contains folders and templates for hosting all project documents for the Data Science project. These include folders for data dictionaries, data reports, models, and project managements. |
| **Sample data** | Contains folders and templates for hosting raw data, processed data, and modeling data for the development purpose so that the Data Science pipeline can execute. |

**Table 2.4:** TDSP publicly available template types

TDSP is an agile methodology, its structure facilitates developing, tracking, and rolling out features. It also recommends a separate repository in the version control system for each project. It provides templates for the project plan, checklists, and guidance to ensure the business problem is well defined and deliverables meet the quality standards. In case, Microsoft ADO is utilized for project backlog management, TDSP recommends setting up a new ADO template that is Data Science project specific. This new template is inherited from the Agile process template in which Epic is changed to **`TDSP Projects`** and work item type **`TDSP Project`** is added. Features are changed to **`TDSP Stages`** and four new work item types are added as:

1.  **`Business Understanding`**
2.  **`Data Acquisition`**
3.  **`Modeling`**
4.  **`Deployment`**

These work items correspond to the TDSP lifecycle stages. Stories are changed to **`TDSP Substages`** and work item type **`TDSP Substage`** is added. Under the iteration backlog, a new work item type **`TDSP Task`** is added for task management. To sum up, in this new template Epic is **`TDSP Project`**, features are **`TDSP Stage`**, the user story is **`TDSP Substage`**, and the task is **`TDSP Task`**.

# [Infrastructure and resources](#toc.xhtml_s29a)

Infrastructure and resources are key enablers of team collaboration and productivity. TDSP provides recommendations for provisioning and managing shared computing and storage infrastructure so that experiments and analysis are reproducible without duplicating the effort and cost. Recommendations include the use of tools for provisioning, tracking, and sharing of resources in a secure way. Each member needs to have a consistent compute environment to replicate and validate the experiment results. It recommends the use of **Data Science Virtual Machine** (**DSVM**) as the primary development environment. DSVM is utilized as a shared resource, having pre-setup development environment.

# [Tools and utilities](#toc.xhtml_s30a)

TDSP provides an initial set of tools and scripts to jump-start the adoption of processes within the team, for example, **Interactive Data Exploration, Analysis, and Report** (**IDEAR**) tool. It generates data reports automatically from the raw data. It also helps in the automation of common tasks like data exploration and baseline modeling. Python version of IDEAR utility is available from Azure-TDSP-utilities Git repository.

TDSP also provides a comprehensive list of worked-out examples and implementation details for various scenarios. All that information along with the core processes and guidelines makes TDSP a very comprehensive guide for implementing Data Science solutions.

# [Sample, Explore, Modify, Model, and Assess](#toc.xhtml_s31a)

The SEMMA process was developed by SAS Institute, which is a five-step process defined as **Sample**, **Explore**, **Modify**, **Model**, and **Assess**. SAS provides a product known as SAS Enterprise Miner that is closely mapped to SEMMA process for performing Data Science (Data Mining) work. SAS Enterprise Miner is a licensed product from SAS; Enterprise Miner is the integrated software product that enables the business users and subject matter experts with limited Data Science skills to perform data mining and analytics work.

The process starts with obtaining the required sample data. Once sample data is available, Enterprise Miner facilitates its exploration and transformation (modify) to design the most suitable models. It allows assessing the effectiveness of models. SEMMA process also supports iterations based on assessment results. Enterprise Miner contains a rich set of tools that are easy to consume for doing Data Mining work.

# [Data-Driven Scrum (DDS)](#toc.xhtml_s32a)

Scrum development methodology is driven by fixed-length sprints for the development of well-estimated features, and this methodology is widely popular in delivering software solutions. Kanban is a lightweight process for depicting overall work into three simple categories, that is, **To-Do Items**, **In-Progress Items**, and **Completed Items**. Data-Driven Scrum is the combination of scrum and Kanban principles that are further tailored for the execution of Data Science projects.

The key aspect of this customization is variable-length sprints in DDS to align with the nature of Data Science activities. Variable-length sprints facilitate logical increment of work which is done in one iteration. Another difference is in the timing of conducting retrospection and item review meetings. In DDS retrospections are not conducted at the end of each iteration, rather when the team deems suitable based on the logical increment in the work. It utilizes Kanban flow for iteration coordination.

All different Data Science processes and methodologies we discussed in this chapter are summarized in *[table 2.5](#c02.xhtml_tab2_5)* as follows:

| **Methodology** | **Tools and platform** |
| KDD | Developed during 1989–1996, it is the iterative methodology for knowledge discovery. Starting with understanding the domain and goals, its lifecycle stages are data selection, pre-processing, transformation, data mining, and interpretation/evaluation. |
| CRISP-DM | CRISP-DM was conceived in 1996 and made available first time in 1999 as CRISP-DM 1.0\. This iterative methodology lifecycle has six phases as business understanding, data understanding, data preparation, modeling, evaluation, and deployment. |
| CCC Big Data pipeline | Released as a white paper in 2012, this process laid out the data pipeline as five distinct stages and five cross-cutting challenges from the perspective of Big Data analysis. These stages are data acquisition, cleaning, data integration, modeling, and interpretation. |
| Microsoft’s TDSP | Launched in 2016, this Data Science methodology provides detailed guidance on project lifecycle, standardization, infrastructure, and tools. It also provides extensive worked-out example implementations. Its lifecycle has five major stages – business understanding, data acquisition and understanding, modeling, deployment, and customer acceptance. It also provides a mapping of lifecycle stages, roles, tasks, and deliverables. |
| Domino’s DSLC | Published as a whitepaper in 2017, this methodology is organized into five sections that are, goals, challenges, diagnosis, project lifecycle, and process scalability. This iterative methodology lifecycle has six phases – ideation, data acquisition and exploration, research and development, validation, delivery, and monitoring. |
| SEMMA | SEMMA process was developed by SAS Institute and published few years before CRISP-DM. Its lifecycle is a five steps process and mainly focused on data mining work and SAS Enterprise Miner software. Its lifecycle phases are – **sample**, **explore**, **modify**, **model**, and **assess**. |
| DDS | **Data-Driven Scrum** (**DDS**) is the outcome of combining the principles of scrum and Kanban, and tailoring it further for the purpose of agile Data Science work. This process focuses on the collaboration aspect mainly. |

**Table 2.5:** Summary of native Data Science process frameworks

# [Conclusion](#toc.xhtml_s33a)

In this chapter, we discussed what is the process, its importance in executing the Data Science projects successfully. We described the similarities and core differences between software engineering and Data Science work. Among the native Data Science process methodologies, we went over KDD, CCC Big Data Pipeline, CRISP-DM, DSLC, Microsoft TDSP, SEMMA, and DDS.

In the next chapter, we will start with the exploration section of this book, and the first thing in that would be knowing the business and its data landscape.

# [Points to remember](#toc.xhtml_s34a)

*   Process is the efficient method of conducting a work to maximize the result. By adopting the processes, work improve over time, and make outcome predictable and scalable.
*   Data Science and software engineering have similarities as well as core differences which requires Data Science solution development to have its native development methodologies.
*   Data Science work is about experimentation and finding of insights, because of this reason the timeboxed methodologies of software engineering cannot be shoehorned for Data Science work.
*   Data Science process frameworks have much in common. However, they differ in the level of details they provide, and how many core elements they cover from lifecycle process, collaboration process, and tools and platform recommendations.

# [Multiple choice questions](#toc.xhtml_s35a)

1.  **High rate of failure of Data Science projects is mainly caused by:**
    1.  Not choosing the latest algorithm in the modeling.
    2.  Insufficient technical skills in the projects.
    3.  Not having GPU-based compute power and data lake storage.
    4.  Insufficient understanding and adoption of Data Science processes.
2.  **Adoption of processes in performing the work results in:**
    1.  Lot of documentation work.
    2.  Making the outcome repeatable and scalable over time.
    3.  Increases the risks and uncertainties.
    4.  Raise in the project cost.
3.  **Software engineering and Data Science are similar in:**
    1.  Both have aspects of coding.
    2.  Both follow similar methodologies.
    3.  Both have guaranteed results.
    4.  Both can be executed under a fixed timeline.
4.  **Core components of process methodology are:**
    1.  Lifecycle processes and tools.
    2.  Lifecycle and collaboration processes.
    3.  Collaboration processes and infrastructure.
    4.  Tools and infrastructure.
5.  **KDD methodology does not include:**
    1.  Knowledge discovery lifecycle.
    2.  Activity of understanding business goals.
    3.  Iterative process in its lifecycle.
    4.  Tools and platform recommendations.
6.  **CCC Big Data pipeline lifecycle stages are:**
    1.  5
    2.  6
    3.  4
    4.  8
7.  **CRISP-DM process define:**
    1.  Phases, tasks, and outputs in its user guide.
    2.  Phases, tasks, outputs, and activities in its user guide.
    3.  Phases of the lifecycle.
    4.  Phases and tasks.
8.  **Ideation phase is part of:**
    1.  KDD.
    2.  CCC Big Data pipeline.
    3.  Domino’s SDLC.
    4.  CRISP-DM.
9.  **Microsoft TDSP covers these core components:**
    1.  Data Science lifecycle process.
    2.  Standardized project structure.
    3.  Infrastructure, resources, tools, and utilities.
    4.  All of the above.
10.  **Microsoft TDSP maps:**
    1.  Lifecycle stages and tasks.
    2.  Lifecycle stages and roles.
    3.  Lifecycle stages and deliverables.
    4.  Lifecycle stages, tasks, roles, and deliverables.

# [Answers](#toc.xhtml_s36a)

1.  **D**
2.  **B**
3.  **A**
4.  **B**
5.  **D**
6.  **A**
7.  **B**
8.  **C**
9.  **D**
10.  **D**

# [Questions](#toc.xhtml_s37a)

1.  What is a process and its importance in Data Science work?
2.  Why can’t software engineering methodology be utilized as-is in Data Science work?
3.  List down the key process aspects that are essential for successful Data Science solution development without reference to any particular tool and methodology?

# [Key terms](#toc.xhtml_s38a)

*   **Process**: A process is a specification for performing a set of activities to achieve a result.
*   **Native Data Science methodology**: Methodologies that have been developed specifically for executing Data Science solution development work, for example, KDD, CRISP-DM, TDSP.
*   **KDD**: Knowledge Discovery in Databases.
*   **CRISP-DM**: Cross Industry Standard Process for Data Mining.
*   **Domino’s DSLC**: Data Science Life Cycle.
*   **Microsoft’s TDSP**: Team Data Science Process.
*   **SEMMA**: Sample, Extract, Modify, Model, Access.
*   **DDS**: Data-Driven Scrum.

# [CHAPTER 3](#toc.xhtml_c03)

# [Business Understanding and Its Data Landscape](#toc.xhtml_c03)

Developing comprehensive business understanding regarding the goals and objectives of a Data Science solution should be given paramount importance and significance. As per Data Science methodologies and processes, business understanding is the first step in the lifecycle of implementing a Data Science solution. As a part of the business understanding, the scope of the work is determined, and success criteria for the project are defined. We learn about the existing business data landscape and identify if any additional data is required. In this chapter, we will examine in detail what needs to be done in the business understanding phase and how to do it based on specifications mentioned in the process frameworks.

# [Structure](#toc.xhtml_s39a)

In this chapter, we will discuss the following topics:

*   What is involved in business understanding?
*   Business problem types and Data Science solutions
*   Reliability and validity of business data
*   Hands-on use case of this book

# [Objectives](#toc.xhtml_s40a)

At the end of this chapter, you should be able to:

*   Conduct business understanding activity for a Data Science project.
*   Determine business problem type and its fitment for a Data Science solution.
*   Understand the concept of data reliability and validity.
*   Get to know the use case that will be developed in this book.

# [What is involved in business understanding?](#toc.xhtml_s41a)

Business understanding is the process of understanding all those aspects of the business that help in identifying the business objective and goals for a Data Science project. Different processes and methodologies provide a varying degree of details for gaining the required understanding. Among those CRISP-DM and TDSP elaborate in detail the activities to be performed and the outcome of those activities for achieving the desired business understanding.

**Comprehensive business understanding pertaining to the goals and objectives of a Data Science solution is of high significance.**

In the previous chapter, we discussed the Data Science solution lifecycle with the help of multiple methodologies; in this and future chapters we will use CRISP-DM and TDSP framework as references as we move through the lifecycle.

# [CRISP-DM guidelines](#toc.xhtml_s42a)

CRISP-DM methodology for implementing a Data Science solution categorizes the business understanding activity into four areas as:

*   Determining the business objective.
*   Assessing the situation.
*   Determine the data mining goals.
*   Producing the project plan.

CRISP-DM reference guide describes the tasks to be undertaken under each area and the output to be produced. Its user guide section further provides a list of activities to perform for completing the identified tasks, which are explained as follows:

*   **Determining the business objective**: This would require understanding the business requirement from the customer’s viewpoint. It needs to understand the scope of the solution and its feasibility, organizational impact of the solution, what is the current state and desired state. To gain the firm understanding of the business objective, CRISP-DM framework identifies the following outputs:
    *   Background understanding like who are the key individuals and their roles in the organization. Knowing the org chart, project financial sponsor, primary users, domain experts, and project stakeholders. *Who in the business units get affected with the solution?*
    *   Business goals understanding, what are the primary goals, and are these realistic.
    *   Definition of business success criteria, which needs working with the customer to evolve such a criterion and then documenting it. In case criterion is partly or fully subjective, then determining who makes such subjective decisions.
*   **Assessing the situation**: This is to conduct the detailed fact-finding about requirements, resources, assumptions, constraints, risks, and contingencies. This aspect expects to produce the following output:
    *   Inventory of resources, including personnel, data, compute, and tools.
    *   Requirements, assumptions, and constraints related to resources, project timeline, security, and legal considerations.
    *   Risks and contingencies in accomplishing the project goals.
    *   Learning the business terminology relevant to the project.
    *   Building the cost-benefit analysis for the project in an objective way.
*   **Determining the data mining goals**: This describes the objectives in the technical terms. For example, the business goal might be, *reducing the customer dissatisfaction*. The data mining goal might be, *predict satisfaction scores given the recent data about customers repeat purchases, referrals, complaints, and feedbacks*. The specific output for this would be:
    *   Describing what the Data Science solution needs to accomplish to enable the achievement of business objectives.
    *   Measurable definition of the success of a solution in technical terms.
*   **Producing the project plan**: This defines the roadmap, milestones, timeline, and activities. The plan should call out the dependencies, tools, and technology decisions. Specific outputs are:
    *   Project plan.
    *   Assessment of tools and technologies.

CRISP-DM methodology highlights the back-and-forth between business understanding and data understanding, later in the evaluation phase, there might be the need to go back and refine business understanding as per CRISP-DM lifecycle.

# [Microsoft TDSP guidelines](#toc.xhtml_s43a)

TDSP provides the templates with detailed descriptions as a guidance on activities to be performed and documentation to be made. These templates are available in GitHub repository managed by Microsoft at the following link:

**[https://github.com/Azure/Azure-TDSP-ProjectTemplate](https://github.com/Azure/Azure-TDSP-ProjectTemplate)**

The sample use case that is a part of this book will utilize TDSP methodology for its implementation and use case documentation will be based on these TDSP templates that readers can reference.

TDSP methodology describes the two main activities for business understanding as, defining the business objectives and identifying the data sources. As far as defining the business objectives, TDSP asks for determining the answers to the following questions:

*   *What are the key variables to predict by the Data Science solution?*
*   *What metrics will be quantifying the business objectives?*
*   *What are the project goals?*
*   *What would be the project team roles and responsibilities?*
*   *What are the project milestones?*
*   *What are the metrics for evaluating the project success?*

As regard to data sources identification, TDSP asks for identifying the relevant data during the business understanding phase and documenting these sources as a key requirement. TDSP process also provides a useful set of tools and templates for undertaking a business understanding activity. These templates help in staying focused on what needs to be done, and what deliverables need to be produced. Not only that, but it also identifies the roles that own each of these deliverables.

Major activities to be performed for gaining business understanding as per TDSP methodology are:

*   Understanding the business background that includes client and its business domain. *What business problem are we trying to solve?*
*   Defining the scope of the solution and its use.
*   Laying out the project team composition.
*   Determining the qualitative and quantitative business metrics as goals for the success. Baseline values of these metrics and their measurement method at the end of the project.
*   Development of project plan containing milestones, timeline, and deliverables.
*   Solution architecture describing the data sources, data movement pipeline during development and in production.
*   Explaining the use of model results in decision making, and its impact on the current business workflow.
*   Defining the communication plan for the project team.

**Key deliverables in the business understanding phase as per TDSP are the project charter, data source document, and the data dictionary.**

In the TDSP, key deliverables for the business understanding phase of the project are:

*   **Project charter**: This is owned by the project manager role. This document contains key details about the project like the business background, project scope and objective, success criteria, solution architecture, project team structure, and communication plan. It is a living document where details get added and updated as the project proceeds through different phases.
*   **Raw data sources**: There is a section in the **TDSP data report** template to capture the details of data sources like the summary of the data source, source location, destination location, data movement tools, and any scripts used as part of procuring the data. Raw data sources document captures the data landscape of the business and helps in deciding if the required data is available.
*   **Data dictionary**: A document that explains the data provided by the customer and their relationships. Information about schema, data types, validation rules. TDSP provide a template for capturing data dictionary details.

Data Science being an iterative process, there could be a need to do back-and-forth between the business understanding and data acquisition and modeling phases. This repetition enables refining the business understanding. TDSP denotes this with two-way arrows as shown in *[figure 3.1](#c03.xhtml_fig3_1)* from TDSP documentation:

![](images/Figure-3.1.jpg)

**Figure 3.1:** TDSP iterative aspect among various lifecycle stages

We saw briefly what different Data Science processes and methodologies describe about the activities and their outcomes for gaining the business understanding. The essence of the business understanding is to bring the project stakeholders to the same level of understanding on the following key aspects and outputs:

*   Business problem we are trying to address with the Data Science solution.
*   Technical and operational feasibility of the proposed solution.
*   Impact of the solution on existing business workflow.
*   Cost-benefit analysis for the Data Science solution.
*   Identification of key resources, dependencies, constraints, risks, and mitigations.
*   Quantitative and subjective criterion for evaluating the success of the project.
*   Team composition, roles, and responsibilities, and project plan.

Getting a good handle of business understanding is not limited to only certain roles on the project, everyone on the team needs to know the business objective and goals for the project. As a part of the business understanding, several different activities are performed that has bearing on all the roles in the project and the outcome. There are number of activities carried out as shown in *[figure 3.2](#c03.xhtml_fig3_2)* to ascertain the business value from the investment on the project:

![](images/Figure-3.2.jpg)

**Figure 3.2:** Multitude of activities performed to gain the business understanding

# [Business problem types and Data Science solutions](#toc.xhtml_s44a)

Data Science has a broad application scope, following are the five types of typical questions where Data Science is used to obtain answers:

1.  Quantity type question, like *how much or how many?* For example, predicting the sales quantity in a particular city during the holiday season. In Data Science, it is referred to as a **regression type** problem.
2.  *Determining the category out of the given list of categories?* For example, what category a particular customer falls under based on the spending pattern, credit history, and job profile. This falls under the **classification type** problem.
3.  Grouping entities based on their characteristics and features without any known list of groups in advance. For example, grouping the customers based on their purchase behavior, educational qualification, income level, and social data. This comes under the **clustering type** problem.
4.  Identifying if something is standing out of normal in the given context. For example, determining if the banking transaction is looking fraudulent. In Data Science, it is known as **anomaly detection**.
5.  *What should be recommended in the given context based on observed characteristics*. For example, if someone is looking at a particular product on the online portal what other products to recommend. This is referred to as a **recommendation problem type** in Data Science.

Data Science advancement in deep learning and artificial intelligence made it possible to solve/handle many other types of tasks with Data Science solutions. One such application is **Natural Language Processing** (**NLP**). NLP facilitate the use of Data Science for machine translation, text summarization, automatic question and answer building, text classification, and so on. Deep learning is applied in an area like image recognition, text extraction, and the list goes on.

**Data Science offers solutions to different types of business problems. Some common ones are regression, classification, clustering, and anomaly detection.**

# [Reliability and validity of business data](#toc.xhtml_s45a)

The Data Science solution development process has a large similarity with the research process in the sense that it intends to find insights and answers. Solution envisioning begins with the critical examination of the business objective and the definition of the hypotheses based on those. It then determines what data is required to evaluate those hypotheses, and if the required data is already available or not. In case the required data is not available fully or in part, we need to determine how the required data can be collected. To put this differently, we cannot start straight from the available data and try to fit the business objective within it.

Data is of two types, direct measurements, for example, age, weight, date, and indirect measurements (latent measures), for example, loyalty, attitude. In situations where Data Science solution is attempting to answer inferred type questions that require latent measurements, specific attention is needed in designing data collection surveys. Latent measures in the data need to be tested for internal consistency and correctness. For example, if Data Science solution is required to determine the brand loyalty of the customers, this would require obtaining latent measures. The data collected for this purpose will need to be verified for consistency, which is to determine whether latent variables measure one thing consistently and reliably. There are methods like Cronbach’s Alpha that measures reliability of the data based on correlations of variables. On the scale of 0 – 1, .6 and above is considered acceptable.

The validity of the latent measures is to determine that the right thing is being measured, for example in case of brand loyalty are we measuring customer’s enthusiasm about the brand or loyalty that results in repeat purchase of the brand products. Data validity is verified with correlations and confidence intervals with respect to the target variables.

In case, data reliability and validity are weak, the outcome of the solution will not be satisfactory. Often, project teams working on the Data Science solution development overlook this critical verification. With the result, significant risk is added to the project because essential data may be missing, and end results of the Data Science project may not meet the business objective. This is an important checkpoint on which the rest of the solution effectiveness would depend.

**Establishing the business data reliability and validity for its use in the Data Science solution implementation is a significant verification to be performed early on.**

In the credit assessment use case of this book (introduced in next section), the business objective translates into the implementation of ML-based prediction system for predicting the loan interest rate. The variables in the use case data are direct measures, and loan interest rate in this use case will be the target variable.

# [Hands-on use case](#toc.xhtml_s46a)

One of the important aspects of this book is the implementation of the use case, which we will treat as a limited scope Data Science project. This use case is about predicting the mortgage (loan) rate spread (interest rate). We will work upon this use case during the rest of this book and align its development with the Microsoft **Team Data Science Process** (**TDSP**) methodology. In doing so you as a reader will get the practical pointers and tips for conducting the similar activities in your customer projects.

Before we proceed, you may be wondering *why TDSP was chosen for the implementation of this use case?* We saw in the previous chapter that the project process needs to support three key requirements, these are **lifecycle process**, **collaboration process**, and **tools and platform guidance**. For Data Science projects, TDSP shines in all these three aspects with Microsoft Platform, and even when the project adopts non-Microsoft platform, TDSP can still be applied selectively, for example, its lifecycle and collaboration processes can still be utilized. As we will be utilizing the Microsoft Azure Machine Learning service for the deployment of this use case, TDSP was the perfect choice.

In this chapter, we are at the first phase of the Data Science lifecycle. This phase is about the business understanding; hence we will introduce the use case and produce the required deliverables as per Microsoft TDSP. These deliverables include project charter, data sources document, and data dictionary.

# [Project charter](#toc.xhtml_s47a)

**Credit Assessment Corporation** (**CAC**) a credit assessment company (a fictitious company in our use case) offers its services to potential home loan applicants in determining their home loan rate of interest. Its credit expert staff work on the requests received from the customers and provide the credit approval and interest rate scores.

# [Business background](#toc.xhtml_s48a)

CAC is seeing a significant growth in its business but faces a problem of scaling up with the current manual assessments by its credit assessment staff. They are looking for the technology solution that can enable them to scale up the service. They got in touch with **Horizon IT Services** (**HITS**) that is one of the leading Data Science solution providers. HITS follow the Microsoft TDSP methodology for implementing the Data Science solution. HITS initiated their work by preparing the project charter, the document that contains the business objective, project scope, team composition, project evaluation metrics, project plan, solution architecture, and communication plan as described in the next section.

HITS business analyst and CAC management had several requirement analysis meetings, the important extracts from those discussions are as following:

*   Existing credit assessment staff at CAC are overwhelmed with the volume of work, credit assessment staff cannot meet the increase in demand of the service.
*   CAC management wanted to hire more credit assessment staff, but these skills are not available easily in the job market, and those that are available are at a high cost. The market demand for CAC service is highly fluctuating, so they don't want to hire additional credit rating staff on the full-time employment basis.
*   CAC management wants to explore and adopt technology-based solution for scaling up their credit assessment service.
*   There has been a problem of inconsistencies in the approval and interest rate predictions between the senior and junior staff. This has resulted in negative customer feedback.
*   CAC management also has the consideration that the infrastructure and operational cost of the technology solution to their business problem should be reasonable, and investment should be justified with ROI.
*   CAC's IT policy requires them not to be in vendor lock-in, that is, dependent on a specific vendor proprietary tools and technology. They want to go for a platform that can scale-up to handle seasonal spike in business and scale-down when the demand is back to normal.

# [Project scope](#toc.xhtml_s49a)

The scope of the project has been determined as the following items:

*   CAC wants to go for the Data Science solution that will predict the applicant's loan approval and interest rate by providing applicant's loan information, property location data, applicant details, and census information.
*   The machine learning model will be built by consuming the publicly available data set from **Home Mortgage Disclosure Act** (**HMDA**) – a regulatory body that receives mortgage loan applications and outcomes data from all lending institutions in the USA. This data is comprised of loan application details, property location information, applicant details, and the census information. The data also contain application outcomes (approved, declined, and so on) for each such application and the rate spread (interest rate) if the application was approved.
*   Once the Data Science solution is built, the model is trained and evaluated, the solution will be deployed for consumption by the credit assessment department of CAC. New credit rating requests received by CAC will be automatically submitted to the newly developed Data Science solution, the ML model will return interest rate predictions based on the applicant’s profile.

# [Project team](#toc.xhtml_s50a)

Staff on the project from HITS and CAC will be as follows:

*   HITS
    *   Project lead
    *   Business analyst
    *   PM
    *   Data scientist(s)
    *   Account manager
    *   Solution architect
*   CAC
    *   Project lead
    *   Data steward
    *   Business contact
    *   Project business sponsor

# [Evaluation metrics](#toc.xhtml_s51a)

Criteria for evaluating the success of the Data Science solution is defined with the following qualitative and quantitative metrics:

*   Qualitative objectives for the intended Data Science solution will be gaining the ability to predict mortgage (home loan) rate spread (interest rate) without significant variation among the credit assessment staff.
*   Quantifiable metric of measuring the success of the intended Data Science solution will be:
    *   Processing of all incoming requests on the same day with approval and interest rate predictions. At present daily maximum number of requests processed are in the range of *100–150*.
    *   Addressing the issue of inconsistency in predictions with manual processing of the mortgage (home loan) applications.
    *   No credit rating request should remain pending for more than *24 h*.
    *   Seasonal peak loads are expected to go as high as *5000 requests* per day, solution should scale up to handle this load.
*   Interest rate prediction would be measured by the margin of errors in prediction against the test data.

# [Project plan](#toc.xhtml_s52a)

As part of project plan, phases (milestones), timeline, a short description of what we'll do in each phase is laid out. The project will have the following phases, activities, and deliverables:

*   **Business understanding**: This phase is about getting a good grasp of business objectives and goals to accomplish. Here, we define the qualitative and quantitative metrics for measuring the success of the project, as well as the approach for measurement. Define the team composition, roles, and responsibilities. Deliverables of this phase are project charter, raw data sources, and data dictionary. Creation of project structure using template repository.
*   **Data acquisition and understanding**: In this phase, we start with the data ingestion into the appropriate analytical environment and begin the exploration with the aim to produce a clean and high-quality data set that is ready for modeling. Solution architecture pipeline for data refresh and scoring will be defined. Deliverables of this phase are data quality reports and solution architecture. This phase ends with a checkpoint decision whether to proceed to the next phase, return to the previous phase or abandon the project.
*   **Modeling**: In modeling, we determine the optimal data features for use in ML model, then train and evaluate various models. We then choose the model that is best for production deployment. Deliverables of this phase are feature sets and model report. Here, again we have checkpoint decision, that is, objective evaluation of whether the model meets the business objectives, should we proceed to the next phase or continue more work in this phase or return to the previous phase.
*   **Deployment**: This phase is about operationalizing the model and integrating the solution with the rest of the business process so that the user acceptance testing can begin. Deliverables include health check system for a newly deployed solution, final modeling report, and solution architecture document.
*   **Customer acceptance**: This phase is to finalize the project deliverables and confirmation of business objectives and project goals are realized. Project hand-off is conducted, and the deliverables include exit reports and system operational guides.

# [Solution architecture](#toc.xhtml_s53a)

This section of the project charter contains information about the data to be used for the building of the Data Science solution, a description of the development environment, how project backlog would be managed, and technology stack for the solution as described here:

*   **Data**: HMDA provided data will be used for model development and training. This data is available in CSV format. It contains data reported by lending institutions from all the states of USA for the year *2017*. Data are about *14.2 million* records; we will take a representative sample of *200 thousand* records for ease in the development of the model during training and testing.
*   **Development environment**: We will have two options to do the development, local development environment, and cloud development environment. For local development, data will be stored locally, and Python Notebooks will be used for model development, training, and testing. For cloud development, data will be stored in Azure storage and Python Notebooks will be used in Azure ML service.
*   **Backlog management**: Azure ADO will be used for backlog management.
*   **Technology stack**: Python will be used for development. Azure ML Service will be used for deployment of the solution. The solution will be exposed as a secure web service in Azure ML service.
*   **Deployment and testing**: Deployment of the solution will be performed using Azure Pipelines. There will be a pipeline for deployment to the test environment to carry out the manual and/or automated testing. Once deployment is verified in the test environment and approved for deployment to production, Azure pipeline will deploy to the production environment.
*   **Operationalization of the solution**: Credit assessment requests received by CAC will be posted as a secure web service call to the deployed solution in Azure ML Service. The solution will return the interest rate prediction scores. The request can be a single request or a batch of requests at a time. There would not be any significant change in the CAC's business workflow.

# [Communication plan](#toc.xhtml_s54a)

The project charter needs to include the communication plan. As part of the use case implementation, the plan is as follows:

*   HITS team and CAC project lead will meet for a daily stand up.
*   Weekly progress update and impediments meeting will be conducted with HITS and CAC project stake holders.
*   Project leads from HITS and CAC will be contact persons, and escalation contacts will be the account managers from HITS and project sponsors from CAC.

**Project charter contains details on business background, project scope, team formation, success metrics, project plan, solution architecture, and communication plan.**

# [Data sources](#toc.xhtml_s55a)

Another deliverable of the business understanding phase of the Data Science project is the documentation of raw data sources. In TDSP, there is a template in the **`Data reports`** folder to capture data sources details. These details describe, source, and destination location of each data source, any scripts that might be used for the data movement pipeline. This book includes a full set of TDSP templates for the hands-on credit assessment use case.

# [Data dictionary](#toc.xhtml_s56a)

Data dictionary contain the description of the data provided by the customer for developing the Data Science solution. TDSP provides a template for capturing the data dictionary details in the folder named **`Data_Dictionaries`**. This is essentially the description of data at the column level containing things like data type, values, and their ranges, short description, relationship with other data items, and a sample data example. The data dictionary can be in any form of the document, for example, Excel, Word, PDF provided it contains the contents of data dictionary. For the credit assessment use case of this book, the data dictionary for the HMDA data set is provided as two PDF files (**`lar_record_codes.pdf`**, **`lar_record_format.pdf`**) that describe each data item, its type, and size.

# [Conclusion](#toc.xhtml_s57a)

In this chapter, we covered activities and deliverables related to the business understanding phase of the Data Science project. I also introduced the credit assessment use case that we will be working on through the rest of this book. We discussed the project charter, scope, team composition, evaluation criteria, project plan, data sources, solution architecture, and the data dictionary in the context of the use case. We concluded with the emphasis on determining the required data is available based on the business objective, and the importance of data reliability and validity.

In the next chapter, we will start with the topic of acquiring, exploring, and analyzing the data.

# [Points to remember](#toc.xhtml_s58a)

*   Business understanding phase defines the key aspects of the project, like project goals, success criteria, team composition, roles, timeline, and ROI.
*   CRISP-DM and Microsoft TDSP provide elaborative description and guidance for conducting the business understanding activity.
*   In the credit assessment use case, we used TDSP templates to produce the project charter, data sources, and data dictionary documents.
*   Data Science addresses different problem types, common ones being regression, classification, clustering, anomaly detection, and recommendation system.
*   NLP – an advanced application of Data Science – enable things like machine translation, text summarization, question and answer building, and text classification.
*   Deep learning application of Data Science enables scenarios like image recognition, text extraction, and the list goes on.
*   In the credit assessment use case, the target variable is mortgage loan interest rate prediction.
*   Business objective will determine what data is required for implementing the Data Science solution. To ascertain the right data is available, we conduct the reliability and validity test of the data for the given target variable(s).

# [Multiple choice questions](#toc.xhtml_s59a)

1.  **The following are not part of the business understanding phase:**
    1.  Defining the project goals and knowing the data sources.
    2.  Determining project ROI and success criteria.
    3.  Both (A) and (B).
    4.  None of the above.
2.  **It is not important to determine during business understanding:**
    1.  Impact on business workflow.
    2.  Project resources.
    3.  Team, roles, and responsibilities.
    4.  None of the above.
3.  **Data Science problem types include:**
    1.  Regression.
    2.  Classification and clustering.
    3.  Anomaly detection.
    4.  All the above.
4.  **Credit assessment use case has the following target variables:**
    1.  Mortgage loan approval.
    2.  Interest rate.
    3.  Loan approval and interest rate.
    4.  None of the above.
5.  **Data Science solution’s data requirements are based on:**
    1.  Business objectives.
    2.  Project goals.
    3.  Existing data.
    4.  None of the above.
6.  **Data reliability and validity testing determine:**
    1.  Consistency and correctness of data.
    2.  Primary keys and foreign keys in the data are correct.
    3.  Data volume is sufficient.
    4.  None of the above.

# [Answers](#toc.xhtml_s60a)

1.  **D**
2.  **D**
3.  **D**
4.  **B**
5.  **A**
6.  **A**

# [Questions](#toc.xhtml_s61a)

1.  What are the main activities and deliverables of the business understanding phase?
2.  What is to be covered in the project charter as per TDSP?
3.  What is the importance of data reliability and validity testing?

# [Key terms](#toc.xhtml_s62a)

*   **Project charter**: Document that covers the business background, project scope and team composition, success metrics, project plan, solution architecture, and communication plan.
*   **Data dictionary**: Document that describes the data to be used for model training and testing. It includes data types, value range, relationships, calculations, and any transformations.
*   **Data reliability**: It is the measure of the consistency of data items intended to be used in the model training.
*   **Data validity**: It is the measure of the relevancy of data items intended to be used in the model training.

# [CHAPTER 4](#toc.xhtml_c04)

# [Acquire, Explore, and Analyze Data](#toc.xhtml_c04)

Data acquisition requires a careful planning to make it available on time in the analytical environment for exploration and analysis. Important planning aspects include acquisition time, effort, data volume, security, legal and compliance considerations, acquisition method, and selection of tools. Real-world data sets are noisy and contaminated with discrepancies; exploring and understanding them is a critical Data Science skill. Data exploration is required to establish that the acquired data are good enough to proceed to the next phase of the project and define the scope of data preparation required before modeling can begin.

We will cover the details of data acquisition and exploration in this chapter. Python plotting tools and libraries like **Matplotlib** and **Seaborn** are leveraged in this chapter to explore and visualize the credit assessment data set.

# [Structure](#toc.xhtml_s63a)

In this chapter, we will discuss the following topics:

*   Development environment options.
*   Guidelines for data acquisition and understanding.
*   Data acquisition and sampling.
*   Data exploration and visualization.
*   Data quality report and decision checkpoint.

# [Objectives](#toc.xhtml_s64a)

Chapter objectives comprise of gaining an understanding of available options for setting up the development environment for data exploration. The reader will be able to layout the plan for raw data acquisition and its exploration for deeper understanding. Finally, being able to identify data cleansing and preparation requirements for modeling.

# [Development environment options](#toc.xhtml_s65a)

There are number of options available for Python development tools, both open source like **PyCharm** and **Spyder** and proprietary tools like **VS code** and **Visual Studio**. Python Notebooks is the most common and preferred option for doing data science work as it can work seamlessly in both local and cloud environments.

**Anaconda** is the open source and free distribution platform of Python for performing Data Science and machine learning work, its key features are:

*   It has more than *1000 Data Science* and **Conda** packages.
*   It comes with a number of tools in addition to the core Python and IPython.
*   Anaconda ships with a virtual environment manager tool called **Anaconda Navigator**. It is used to launch applications that it supports like **Jupyter Notebook**, **Jupyter Lab**, **Spyder**, and so on.
*   Anaconda supports two package managers, **`pip`** and **`conda`**. While both are package managers, **`conda`** is also an environment manager.
*   GUI tool as shown in *[figure 4.1](#c04.xhtml_fig4_1)* is a central place for managing environments, packages, and channels:

    ![](images/Figure-4.1.jpg)

    **Figure 4.1:** Anaconda navigator GUI tool

For the implementation of the credit assessment use case in this book, I will use Jupyter Notebooks with **Anaconda** individual edition on my local machine. The same development tools can be used to work with remote compute environments instead of local. We will use that during later chapters in the book.

**Anaconda can be downloaded from its official page at [https://www.anaconda.com/download/](https://www.anaconda.com/download/) for any local platform.**

There are multiple cloud environment options (Azure, Google, and Amazon) for doing Python development work using notebooks. Free usage accounts put some restrictions like data size, compute time, and may require credit-card-based authentication for signing up. These cloud environments provide browser-based IDE as well for doing the development. There is an option of pre-configured virtual machines from these cloud providers for the purpose of doing data science work, for example, Azure provides Data Science virtual machines for Linux and Windows.

# [Guidelines for data acquisition and understanding](#toc.xhtml_s66a)

In the Data Science implementation lifecycle, phase two is about acquiring and exploring the data. Let’s review the guidelines provided for this phase. We will follow Microsoft **Team Data Science Process** (**TDSP**) while implementing the credit assessment use case, and as a part of discussing the guidelines, we will be referencing both **Cross-Industry Standard Process for Data Mining** (**CRISP-DM**) and TDSP.

# [CRISP-DM](#toc.xhtml_s67a)

CRISP-DM Data Science implementation framework identifies this phase in the lifecycle as *data understanding*. It groups the activities to be performed and outputs to be produced into the following four areas:

*   Collect initial data
*   Describe data
*   Explore data
*   Verify data quality

These are explained as follows:

*   **Collect initial data**: This starts with documenting the selection criteria of the data to be extracted, the relative importance of the data, time-period of extraction, and whether there is a need to merge different data sources. You then evaluate the impact of merging the data, verifying its availability, and if any data encoding is required. Then, come up with the extraction method, any known issues, and challenges that exist, effort, and duration required. Selection of the data loading tool is done, and the initial data extraction and loading are carried out. As a part of this activity, a data collection report is produced that describes the data sources, method of capturing and extraction, and any issues faced.
*   **Describe data**: This activity is about surface-level analysis of the acquired data. Here, quantitative analysis and characteristics of data attributes are looked into. Existing relationships in the data are explored. As a part of this activity, a data description report is prepared that describes each dataset and its attributes are similar to a data dictionary.
*   **Explore data**: This requires querying and visualizing the collected data to gain the deeper level of data understanding. The purpose of data exploration is to determine the patterns in the data and get clues about the data transformations needs. It also brings up areas that need further examination. This activity produces a data exploration report that contains the exploration results and conclusions like patterns found in the data, surprises revealed, take-aways for transformations and cleaning, and any disrupting impact on the business objective of the project.
*   **Verify data quality**: This activity is used to determine the completeness and correctness of the acquired data for the purpose of the Data Science project. Identify the data coverage (data being representative), missing data, blank attributes, erroneous data, outliers, and other inconsistencies that may exist in the data. Assumptions about the data are validated, and data problems and their potential solutions are identified. Finally, the data quality report is prepared that contain data quality assessment results for each of the acquired dataset.

# [Microsoft TDSP](#toc.xhtml_s68a)

**TDSP** lifecycle for implementing the Data Science solution identifies this stage as **data acquisition and understanding**. The main activities in this stage are data acquisition and exploration, and pre-processing and cleaning of data to get ready for building the model. TDSP puts, *feature engineering* as a part of the *modeling stage* in the lifecycle.

**In this book, we are covering pre-processing and feature engineering in a dedicated chapter on data preparation.**

TDSP breaks data acquisition and understanding into goals, tasks, and deliverables as described next.

*   Goals for this stage are as follows:
    *   Ingesting (loading) the source data into the appropriate analytics environment for exploring and preparing data that is suitable for the purpose of modeling.
    *   Producing the clean and high-quality data in which discrepancies, inconsistencies, and errors are treated with pre-processing and cleaning methods. Cleaned dataset having appropriate features (attributes) whose relationship (correlation) with the target variable are understood and established.
    *   Putting together solution architecture for a *data pipeline* that will refresh the data for retraining when required and scoring the new data.
*   Tasks to be performed for accomplishing these goals are as follows:
    *   Ingestion of source data into the analytics environment with the suitable set of tools and methods as per the selected technology platform.
    *   Down sampling the data for exploration and analysis if in case the source data are very large. It can be computationally expensive to carry exploration and analysis with large data set. However, an appropriate sampling method must be used that produces the true representative sample of the full dataset.
    *   Explore the data using relevant tools and options for a given technology platform choice. Custom code is used for exploration and visualization of the source data to establish the data quality, data relations, and how strongly relations exist with the target variable. This will determine what the next steps would be, for example, continue with existing data or additional data is required.
    *   Define the data pipeline for data refreshes, model retraining, and scoring purposes. Depending upon the given scenario and the technology platform, the approaches will vary, for example, batch based, streaming or real-time, or a hybrid solution.
*   **Deliverables** of this stage of the lifecycle as per TDSP are as follows:
    *   **Data quality report** that summarizes the data, its quality, and relationships between each attribute and the target variable.
    *   **Solution architecture** as the description or diagram of data pipeline for periodic data refresh (to retrain the model) and scoring. This document is stored in the project directory in the TDSP recommended structure.
    *   **Checkpoint decision** to re-evaluate the benefits and risks for going ahead with the project. Assessing how strong the chances are for achieving the goals of the project, and the **returns on the investments** (**ROI**). The outcome of this assessment could be reassuring to proceed further, or need to collect more data before proceeding, or the conclusion could be to abandon the project for lack of data and expected business value.

# [Data acquisition and sampling](#toc.xhtml_s69a)

Data acquisition and sampling are two of the important tasks listed in TDSP. We will go over essential aspects of these in the real-world projects and carry out data acquisition and down-sampling for the credit assessment use case data.

# [Essential considerations](#toc.xhtml_s70a)

Data acquisition involves gaining access to the source data that has been identified for the Data Science solution development, and its movement to the analytics environment. This activity needs a proper planning and design. Some of the important considerations are:

*   Timeline for the initial loading of the data and setting up the data pipeline for subsequent data refreshes.
*   Volume of the source data to be moved to the analytics environment, and any network bandwidth considerations/constraints.
*   Legal, security, and compliance clearance for the movement of data. Any preparatory steps that may be required before the movement can begin, for example, data masking.
*   Selection of tools for bringing data into the Data Science analytics environment depends upon source and destination technology. For example, in the Azure environment some of the data movement tools that could be utilized are **Azure Storage Explorer**, **AzCopy**, **SSIS**, and **Azure Data Factory**. Source and designation technology on Azure could be **Azure Blob Storage**, **Azure Data Lake**, **SQL Server on Azure VM**, **Azure SQL Database**, **Hive Tables**, and **SQL partitioned tables**.
*   Data down-sampling may be required if the source data volume is too large to work with during exploration and analysis. Down-sampling of the data to the manageable size needs an effective method to ensure the sample data is truly representative of the full dataset.
*   Some methods for down-sampling data stored in blob/local storage or SQL Server are with the use of Python **`pandas`** library and **`pyodbc`**. Other options are SQL **TABLESAMPLE**, and **Hive** queries. Some sampling methods are uniform random sampling, random sampling by groups (stratified sampling).
*   As a part of data acquisition, we also need to determine the amount of data required for training and testing.

# [Use case data](#toc.xhtml_s71a)

The source data for the credit assessment use case is available at **Consumer Financial Protection Bureau** (**cfpb**) for download. We will perform the following steps for downloading this data set:

1.  Open the browser and go to the following link:

    **[https://www.consumerfinance.gov/data-research/hmda/historic-data/](https://www.consumerfinance.gov/data-research/hmda/historic-data/)**

    cfpb HMDA data download page will open.

2.  On the **`Download HMDA data`** page, make the data download filter selections by choosing **`Nationwide`** for **`Geographic area`**, **`All records`** for **`Records included`**, and **`HDMA codes only`** for **`Variable descriptions`** as in *[figure 4.2](#c04.xhtml_fig4_2)*:

    ![](images/Figure-4.2.jpg)

    **Figure 4.2:** Filter selection for downloading of HMDA data

3.  After making the preceding selections, click the **`Search`** button and you will see the results for different years with the link to download the CSV file as in *[figure 4.3](#c04.xhtml_fig4_3)*:

    ![](images/Figure-4.3.jpg)

    **Figure 4.3:** Search results with CSV download link

4.  Download the **`2017`** CSV file that has about *14.2 million records*.

In the TDSP folder structure, the source data are stored in the folder path **`Sample_Data\Raw\hmda`** with **`hmda_2017.csv`** filename as shown in *[figure 4.4](#c04.xhtml_fig4_4)*:

![](images/Figure-4.4.jpg)

**Figure 4.4:** TDSP folder structure

**TDSP artifacts for credit assessment use case are part of this book and are available for the reader to download.**

Acquiring the data for the use case was a simple downloading process directly into the local analytical environment. In real-world project, multiple considerations described earlier may exist that need to be addressed. Use case data is quite large (*14.2 million records*) to work with for exploration, plotting different visualization is computationally expensive. It is therefore recommended to reduce the development data set (down-sampling) by using an appropriate method that will ensure sample data is statistically representative of the original data set.

# [Down-sampling the use case data](#toc.xhtml_s72a)

Down-sampled data set will be used for data exploration to gain the deeper understanding of the source data. It will be also used for model training and testing. Sampling needs to be performed appropriately without losing the statistical characteristics of the full population.

**Code repository of the book includes `Sampling_for_rate_spread.ipynb` notebook for the reader to refer.**

We will be producing sample data set for rate spread requirement and modeling.

# [Down-sampling for rate spread use case](#toc.xhtml_s73a)

*HMDA 2017 US* nationwide data has *14.2 million records* having 45 different variables (columns). In this data, the target variable for predicting the interest rate is *rate spread*. The first simple step of down-sampling is to identify what data are not relevant for the given purpose and filter that out. You will use only those cases (rows) where *rate spread* was not missing, while doing this check, you will find that only 493 thousand cases had *rate spread* present. Here is a code snippet from the Jupyter Notebook to do this:

![](images/Figure-page-67.jpg)

Next, you will examine variables that don’t add any value to the purpose of predicting the *rate spread* and remove those from the dataset. There were *17* out of the *45* variables that could be dropped safely as shown in *[table 4.1](#c04.xhtml_tab4_1)*:

| **Column** | **Reason for dropping** |
| **`as_of_year`** | All the data is of 2017, this doesn’t differentiate rate spread. |
| **`respondent_id`** | Identifier column of each loan application. |
| **`sequence_number`** | Unique number of each loan application. |
| **`action_taken`** | All cases with a value of one for a loan originated (approved). |
| **`application_date_indicator`** | All cases are of the known year 2017. |
| **`applicant_race_2, applicant_race_3, applicant_race_4, applicant_race_5, co_applicant_race_2, co_applicant_race_3, co_applicant_race_4, co_applicant_race_5, denial_reason_1, denial_reason_2, denial_reason_3, edit_status`** | All these columns are almost blank. |

**Table 4.1:** Variables that are dropped from the dataset for rate spread use case

Here is the code snippet from the Jupyter Notebook for removing columns that are not required:

![](images/Figure-page-68.jpg)

You then use **`isna()`** function of **`pandas`** to see which variable(s) has significantly missing data. **`msamd`** has *16%* missing data out of *493 thousand* cases. MSAMD is a geographical area that HMDA uses for reporting purposes:

![](images/Figure-page-68-a.jpg)

We use the **`pandas`** correlation function to check the correlation between all remaining variables and the target variable. **`msamd`** has a correlation of only **−0.01** and it is missing in large number of rows, it is insignificant and can be removed, which will bring the sample dataset down to *27 variables* with *493 thousand* cases:

![](images/Figure-page-69.jpg)

Correlations of variables with the target variable rate spread:

![](images/Figure-page-69a.jpg)

Next, you check the missing data in these *27 variables* and observe that the missing data is in the range of *100–3000* cases in about *10 variables* that are less than *1%* of the sample dataset. Applicant income variable has about *8000 missing values* that are still less than *2%*. For the purpose of data exploration and understanding, we will remove all such rows having missing values in one or more variables. This way we get the sample dataset down to *481 thousand* rows having *27 variables*. Here is the code snippet from the Jupyter Notebook to do this:

![](images/Figure-page-69b.jpg)

Dataset of *481 thousand* cases is still large for creating various visualizations on a reasonably powerful local compute environment. Not only that, too many data points cause overplotting issues, which make it hard to interpret and identify any patterns in the data. At this point, you will go for sampling to extract a representative sample without losing valuable information in the data to work with. We will utilize two sampling methods, **simple random sampling**, and **stratified random sampling**.

Before we proceed, let us clarify few terms related to data sampling and significance testing. In most of the Data Science work, it is not possible to work with a full population of data, either a full population of data is not available, or the sheer data volume makes working with it impractical. We work with data samples to make inferences and conclusions about the full population from which those samples come. Working with sample data brings with it what is called as **sampling error**, and there are methods to measure this error. While working with samples, we assume that the results obtained with sample data are due to sampling error and these results do not hold true for the full population, this assumption is called as the **null hypothesis**. Statistical methods are utilized to measure how likely the null hypothesis (assumption) could be *true* and that is what the significance testing tells us as a *p value*. Python **`scipy`** library has required functions that calculate *p value*. Generally, the *p value* of *<5% (<0.05)* is considered highly unlikely, meaning the null hypothesis being true is <*5% chance*, and hence we reject the null hypothesis. **`scipy.stats.ks_2samp`** function (from the following code snippet) when used with the option of **`alternative=two-sided`** corresponds to the null hypothesis that the distribution of sample data and full dataset are identical, and alternate hypothesis that they are not identical. There is a way to calculate the range of confidence about the sampling results, that range is called as **Confidence Interval** (**CI**), which is the minimum and maximum percentage the results obtained with sample data are true. You will get to see more on these concepts in the coming chapters. At this point let’s return to our sampling of HMDA data set.

Here is the code snippet from Jupyter Notebook, first it has a function **`get_p_values`** defined that takes both the sample data set and the source data set (from which sample is derived) as input, then it compares the distribution statistics for each column from both the data sets. Finally, it displays each column and their *p value* test result:

![](images/Figure-page-70.jpg)

As shown in the following code, the *p values* returned for sample versus full population data are very high – in the range of *70–99%* – hence null hypothesis cannot be rejected, meaning sample data extracted is true representative of the full population. Alternatively, we can say that sample data are not carrying noticeable sampling error, rather results obtained from use of such sample data will hold true for the population as well:

![](images/Figure-page-71.jpg)

So, the sampling outcome is satisfactory that the essential information and distribution pattern is preserved in the sample data set. There are multiple ways how sample data can be extracted, these include **simple random sampling** and **stratified random sampling**.

*   **Simple random sampling** is fairly easy to achieve and is the most direct method of probability sampling. There is however the risk of introducing sampling bias.
*   **Stratified random sampling** ensures the sample is a representative of the whole population by defining the sub-populations (sub-groups) or strata, and then generate simple random samples from each sub-population. How to break the data set into sub-groups, one way is to utilize the variable having the strongest correlation with the target variable.

**Caution must be exercised in extracting the data sample to comply with both the business needs and ethical values. For example, if ethnicity and housing area are two features with housing area having marginally more correlation with the target than ethnicity, it is better to create subpopulations on the basis of ethnicity so that sample contains all ethnic groups to remove inherent bias, otherwise, there will be bias in – bias out scenario. The mathematics of Data Science will weed out numerical bias, but ethical practices have to safeguard systematic bias.**

In the case of the *rate spread*, the strongest correlated variable as seen earlier is **`property_type`**, so you will use the **`property_type`** for grouping the dataset for obtaining the stratified random sample using **`scikit-learn`** ML library as shown next in the following code:

![](images/Figure-page-72.jpg)

The final sample dataset for rate spread use case has *240 thousand cases* with *27 variables*. This dataset is saved into the **`hmda_2017_rate_spread_sample.CSV`** file for later use in exploration and visualization:

![](images/Figure-page-72a.jpg)

You saw with the help of credit assessment use case that the data acquisition and down-sampling is not a simple activity. While working on your particular Data Science project, you may have to deal with additional complexity in terms of volume of data and other considerations described earlier. Any gaps or errors in performing data acquisition and down-sampling will have an impact on data understanding, which is going to affect data preparation and modeling phases subsequently.

# [Data exploration and visualization](#toc.xhtml_s74a)

Data exploration and visualization are carried out for gaining the in-depth understanding of data. In this iterative process, the objective is to understand each of the variables (columns) in the dataset, their usefulness, relations among those variables, and their relationship with the target variable. This detailed understanding of the data helps in determining the data cleaning requirements for producing the high-quality dataset for modeling.

There are many tools and graphic libraries available for performing the exploration and visualization work. It broadly involves understanding data distribution and data relations. Source data will be comprised of variables of type numeric and categorical (for example, property type). These variables can be explored and analyzed individually (**univariate analysis**), two variables at a time (**bivariate analysis**), or multiple variables at a time (**multivariate analysis**) as shown in *[figure 4.5](#c04.xhtml_fig4_5)*:

![](images/Figure-4.5.jpg)

**Figure 4.5:** Data visualization types and purpose

Let’s go over the important considerations for performing the data exploration and visualization in the Data Science projects and then we will carry it out for the credit assessment use case data.

**Reason for picking up HMDA as a use case is that its data set is characterized with most of the issues and complexities that we face while working on Data Science projects. This creates an opportunity to experience, learn, and be better prepared for taking on customer projects.**

# [Essential considerations](#toc.xhtml_s75a)

The goals of data exploration and visualization are to understand relations among the variables in the data, and how strongly or inadequately they are related with each other and with the target variable. The important aspects to remember are:

*   Data exploration and visualization are an iterative process. We first conduct it on a raw data, develop some surface-level understanding, clean, and prepare data based on the initial understanding, then perform the exploration and visualization again. This cycle repeats till we obtain a high-quality dataset for modeling.
*   Data may have code values that are not intuitive for human comprehension, in such a case-codes must be converted into a human-understandable form.
*   We look at data characteristics like size, type, and a sample data.
*   Produce data summary statistics for each of the variables like **`min`**, **`max`**, **`mean`**, **`median`**, **`quantile`**, **`scale`**, and **`range`** of values.
*   Look at data distribution to observe the data quality parameters like normal or skewed distribution, balanced or imbalanced data, errors, and outliers.
*   Identify the patterns in the data and variables that are good differentiators of the target variable.
*   Determine variables that are just noise and don’t add value, for examples variables that are collinear, meaning variables having an exact linear relationship. Using all such variables affects model estimations and only one variable from such group is enough to use.
*   Data exploration brings the depth of understanding about data for deciding what kind of data pre-processing, cleaning, and transformation is required. It helps in figuring out the feature engineering opportunities.
*   While looking at high dimension dataset for multivariate analysis, visualization can become problematic with overplotting. Techniques like multi-axis plots, conditioned plots, transparency settings, contour plots, and hex-bin plots help address these challenges.

In summary, we need to know the data well enough before going too far down the road implementing the Data Science solution.

# [Explore and visualize HMDA use case data](#toc.xhtml_s76a)

The credit assessment use case has the goal of creating the model(s) that will assist in predicting the *interest rate* of a mortgage loan application. In this chapter, we will explore and visualize HMDA data, code repository with this book contain Python Notebook **`Visualizing_Data_for_rate_spread.ipynb`** that has complete steps and explanations. We will go over the main portions of this notebook in this section.

# [HMDA use case data distribution](#toc.xhtml_s77a)

In **`Visualizing_Data_for_rate_spread.ipynb`** notebook, we start with exploring the sample data in **`hmda_2017_rate_spread_sample.csv`** file that was produced during down-sampling activity. This sample file has *240 thousand* cases and *27 variables* including the target variable of **`rate_spread`**.

To begin, we examine the data distribution and frequencies of numeric variables, the output of the code snippet from the Python Notebook is shown in *[figure 4.6](#c04.xhtml_fig4_6)*:

![](images/Figure-page-74.jpg)![](images/Figure-4.6.jpg)

**Figure 4.6:** Distribution and frequency of rate spread numeric variables

We can make the following inferences from the distribution of numeric data in the rate spread sample:

*   The count of the cases for all numeric variables is the same (*240,807*), there is no missing data as we have removed that during sampling.
*   All of the numeric variables have significant outliers as you can see the large variation between mean and maximum values of variables, including the target variable **`rate_spread`**.
*   Numeric variables look significantly right skewed as the difference between median values (*50 percentile*) and preceding is very large. Meaning data distribution has a long tail to the right.
*   Different variables have different range of data values, some have significantly different ranges, for example, loan amount data range (*1–10,000*) is significantly different from that of population values (*0–53,812*), **`track_to_msamd_income`** data range (*0–468*) is quite different from **`number_of_owner_occupied_units`** (*0–19,529*).

**Missing values, outliers, mixed scale values, skewness in data are some of the data quality issues that need to be treated during data preparation.**

You saw in the frequency distribution table of numeric variables that there are a number of data issues like outliers and mixed scaling. Visualizing data that has significant outliers won’t explain much about the data patterns, so you will remove the outliers that are greater than three standard deviations *–* which is a common cut-off practice for identifying outliers with reference to a normal distribution *–* before visualizing as shown in the code snippet from the Python Notebook:

![](images/Figure-page-76.jpg)

Python Notebook has the custom function **`plot_hist`** for plotting the histogram of the numeric variables. This function takes data frame and list of numeric columns as input and uses **`matplotlib`** plotting features to create a histogram of each numeric column. Most of the function is about formatting to improve the readability of the graphs:

![](images/Figure-page-76-a.jpg)

We will call **`plot_hist`** function for plotting histogram with the data set with outliers removed:

![](images/Figure-page-76-b.jpg)

Visualizations in *[figure 4.7](#c04.xhtml_fig4_7)* depict the numeric variables of rate spread sample data with histograms after having missing values and outliers removed:

![](images/Figure-4.7.jpg)

**Figure 4.7:** Histogram of rate spread numeric variables

You can notice from the histograms that there is visible right skewness in many variables including the target variable of **`rate_spread`**. Next, let’s look at the distribution of categorical variables with a frequency table. Python Notebook has the following code to do that:

![](images/Figure-page-78.jpg)

*[Figure 4.8](#c04.xhtml_fig4_8)* shows the distribution of categorical variables (without **`census_tract_number`** as it has a very large number of categories):

![](images/Figure-4.8.jpg)

**Figure 4.8:** Distribution of categorical variables in rate spread sample

There are some important facts we can derive from the distribution of categorical variables from *[figure 4.8](#c04.xhtml_fig4_8)* as follows:

*   Some variables have large number of categories, for example, **County** has *307 categories*, the census tract number has *20,040 categories* (not shown in *[figure 4.4](#c04.xhtml_fig4_4)* to avoid huge table size); and within those categories, some have very few cases.
*   Class imbalances can be noticed, for example, loan type FSA/RHS (type 4) has only *509 cases* compared to other loan types which are in large number, Farmer Mac purchaser (purchased type 4) has only two cases compared to other purchaser types.

**Class imbalances in the data set impact the statistical properties during model building, data preparation needs to deal with this data issue.**

Python Notebook has custom function **`plot_bars`** for plotting the bar charts of the categorical variables in the rate spread sample data set. Function **`plot_bars`** is called to plot categorical variables of the rate spread sample data set except for those variables that has *50 or more categories* (to avoid cluttering of visualization):

![](images/Figure-page-79.jpg)

The function call is made with the following code that plots the bar charts:

![](images/Figure-page-80.jpg)

*[Figure 4.9](#c04.xhtml_fig4_9)* displays the bar graph of the categorical variables. Class imbalances are easily visible in all the categorical variables:

![](images/Figure-4.9.jpg)![](images/Figure-4.9-b.jpg)![](images/Figure-4.9-c.jpg)

**Figure 4.9:** Bar chart of the categorical variables

# [Data relations (bivariate)](#toc.xhtml_s78a)

Bivariate analysis of data focuses on exploring relations between two variables in the data set. In this section, we will study relations in numeric and categorical variables and look for any patterns in the data. As shown in *[figure 4.5](#c04.xhtml_fig4_5)* earlier, we have a number of visualization types for bivariate analysis, we will use scatter plots and box plots for this analysis.

# Numeric variables

Python Notebook has a custom function **`plot_scatter`** defined that takes data frame, **`x`**, and **`y`** columns as input and uses scatter function of **`pandas`** data frame to plot the scatter plot:

![](images/Figure-page-82.jpg)

You call the scatter plot for examining the relationship among the numeric variables as shown in *[figure 4.10](#c04.xhtml_fig4_10)*:

![](images/Figure-4.10.jpg)

**Figure 4.10:** Scatter plot of numeric variables in rate spread data sample

The scatter plots don’t show any significant patterns in the relationship with the target variable **`rate_spread`** as there is not a visible trend or any sort of linear association in the scatter plots. However, the higher loan amount and applicant income tend to have the smaller rate spread. This shows that HMDA dataset is not a straightforward use case, and this was chosen intentionally so that you get a chance to deal with the complexity of modeling for such a use case. You will see in coming chapters on data preparation and modeling how to deal with complexity observed in HMDA data set.

# [Categorical variables](#toc.xhtml_s79a)

Having explored the relationship between the rate spread and numeric features, we will use **`seaborn`** library to explore relationship between categorical features and rate spread. Python Notebook has the custom function **`plot_box`** to do this. It filters out variables that have **`50`** or more categories:

![](images/Figure-page-84.jpg)

This plots the box plot as shown in *[Figure 4.11](#c04.xhtml_fig4_11)*:

![](images/Figure-4.11-a.jpg)![](images/Figure-4.11-b.jpg)

**Figure 4.11:** Relationship between categorical variables and rate_spread

Box in box plot shows the second and third quartiles (also known as interquartile range), whiskers on both sides show first and fourth quartile. *[Figure 4.11](#c04.xhtml_fig4_11)* shows the categorical columns relationship with the rate spread, the observations from these plots are as follows:

*   Box plots of the categorical features reveal quite a bit of overlap with respect to the rate spread. Only a limited number of the categorical features show a differentiation, that is, different values of the variable have different **`rate_spread`**, this includes **lien status**, **hoepa status**, **property type**, **loan type**, and **loan purpose**.
*   Conventional loan (type 1) in box plots tends to have a higher rate spread than other loan types.
*   As far as the target variable rate spread, property type is a clear differentiator. Manufactured housing (type 2) has a higher rate spread whereas *1–4* family dwelling (type 1) has the smaller rate spread.
*   Grouping the loan applications by the type of purpose, mortgage applications for home improvement purpose (loan purpose – type 2) are clearly differentiator of rate spread, this type has a higher rate spread compared to other loan purposes.
*   With respect to rate spread, other categorical features like occupancy, pre-approval, applicant ethnicity, race, sex, and co-applicant show quite a bit of overlap within their classes and across the features as well.
*   The presence of outliers is seen in most of the categorical features as well, that is something that needs to be handled during data preparation.

**In the box plot, any value that is more than 1.5 times below or above the interquartile range is marked outside the whiskers as outliers.**

# [Data relations (multivariate)](#toc.xhtml_s80a)

In multivariate analysis, we explore the relationship among multiple variables at a time in order to gain a composite understanding of the data. There are various ways to do that like pair-wise scatter plots, heatmaps, conditioned plots. We will look at these in this section.

# Pair-wise scatter plot

In this plot, variables in the data set are laid out across rows and columns. The plot itself has three parts, the **diagonal row**, **upper diagonal area**, and **lower diagonal area**. Each part can be set to a particular plot type. Python Notebook has the code that uses the **`seaborn`** library for pair plotting numeric variables where the diagonal plot is set to kernel density plot (which is a variation of histogram), upper diagonal area to **`kdeplot`** (method of visualizing data distribution), and low diagonal area to scatter plot. Variables in the pair-wise plot are scaled using **`MinMaxScaler`** from the **`sklearn`** library for better visualization:

![](images/Figure-page-87.jpg)

The pair-wise plot created thus is shown in *[figure 4.12](#c04.xhtml_fig4_12)*:

![](images/Figure-4.12.jpg)

**Figure 4.12:** Pair-wise scatter plot of numeric variables of rate spread sample data

Looking at the pair plot reflect the following:

*   In the single view, we can examine the relationship between any two variables.
*   In general **`property_type`** is a good differentiator of rate spread.
*   Higher loan amount and applicant income tend to have smaller rate spread.
*   You could also see the linear pattern in relationship between population and **`number_of_1_to_4_family_units`** and **`number_of_owner_occupied_units`**.
*   Most of the relationships don’t show a simpler linear pattern something that was observed in other visualizations also.

# Heatmap of a correlation table

The correlation between the numeric columns is plotted as heatmap for easier visualization with annotations. Python Notebook has the following code that produces heatmap using **`seaborn`** library. From the dataset where outliers are removed, correlation of the numeric variables is calculated (**`no_outliers_df[num_cols].corr()`**) and passed to the **`seaborn`** heatmap function:

![](images/Figure-page-88.jpg)

The figure produced is as shown in *[Figure 4.13](#c04.xhtml_fig4_13)*:

![](images/Figure-4.13.jpg)

**Figure 4.13:** Heatmap of a correlation table of numeric variables

Annotation of each cell along with heatmap color makes it easy to identify variables that are strongly correlated with each other. We are particularly interested in correlation with the **`rate_spread`**. The last row in *[figure 4.13](#c04.xhtml_fig4_13)* shows that among the numeric variables **`loan_amount`** is strongly correlated with the **`rate_spread`**. As you notice, it is negatively correlated (−**0.33**), which means with an increase in **`loan_amount`** rate spread decreases.

Similarly, Python Notebook has code to visualize the heatmap of a correlation table of categorical variables as shown in *[figure 4.14](#c04.xhtml_fig4_14)*:

![](images/Figure-page-89.jpg)![](images/Figure-4.14.jpg)

**Figure 4.14:** Heatmap of a correlation table of categorical variables

Notice the last row that shows how different categorical variables are correlated with the target variable **`rate_spread`**. **`Property_type`**, **`lien_status`**, **`loan_type`**, and **`purchaser_type`** are strongly related compared to other categorical variables with the **`rate_spread`**, this aspect was noticed during other visualizations as well.

# Conditioned plots

Conditioned plots allow us to group data by other variables across rows and columns, you can also set a column for the hue to categorize further. Different groupings – also known as **interaction terms** – can be tried out to visualize their differentiating factor on the rate spread. These plots produce the side-by-side graphs to observes different groups, we can also set what kind of graphs we want to draw. Python Notebook has the following code snippet to create the conditioned plot, we use the data set with outliers removed, and set variables to use for **`col`**, **`row`**, and **`hue`**. Calculated variable **`rate_spread_grp`** was added to the data set to represent **low (1)**, **medium (2)**, and **high (3)** rate spread. Low when rate spread is *<3*, medium when rate spread is between *3 and 5*, and high when rate spread is *>5*. We take a further samples from the already down sampled data for plotting conditioned plots:

![](images/Figure-page-90.jpg)

*[Figure 4.15](#c04.xhtml_fig4_15)* shows some of the conditioned plots grouped by **`property_type`** and **`loan_purpose`** with hue set to **`rate_spread_grp`** calculated column. Data exploration and visualization are an exploratory work where we attempt to understand relationships among variables in the dataset, particularly with the target variable. We can start with visualization of variables having stronger correlations, and then explore further to gain a deeper understanding:

![](images/Figure-4.15-a.jpg)![](images/Figure-4.15-b.jpg)

**Figure 4.15:** Conditioned plot by loan_purpose and property_type

Visualizing the numeric features against the rate spread, that are conditioned on property type and loan purpose, reveal multiple aspects, important ones being:

*   Large number of loan applications are for home purchase purposes (type 1) compared to other purposes like home improvement and refinancing.
*   Rate spread for manufactured housing property type (type 2) has a higher range than property types 1–4 family (type 1).
*   As loan amount increases the rate spread tends to decrease, similar trend is noticed with other visualizations earlier.

We went through the process of data exploration and visualization by utilizing rate spread sample data. Python Notebook in the code repository of this book contains end-to-end implementations for all the visualization with explanations that we have discussed during data exploration so far. These notebooks implement additional visualizations like multi-axis plots to visualize data relations among multiple variables.

# [Data quality report and decision checkpoint](#toc.xhtml_s81a)

This section presents the analysis of the data about mortgage applications and their rate spread. The analysis is based on *240 thousand* observations of mortgage applications data containing *27 variables* related to the property location, loan application details, applicant information, census information, and the rate spread for each application.

**This book includes the TDSP artifacts about the credit assessment use case,** **`lar_record_codes.pdf`** **file explains each of the variables in the dataset.**

After exploring the data by calculating summary and descriptive statistics, and by creating visualizations of the data, several potential relationships between mortgage applications and their rate spread were identified. Property type, loan type, loan purpose, loan amount, and applicant income showed having more predictive potential, other observations during exploration are as follows:

*   The property type of mortgage application stood as one strong predictor of rate spread. It was observed that manufactured housing (*property type = 2*) tends to have a higher rate spread than other types (refer to box plots in *[figure 4.11](#c04.xhtml_fig4_11)* and heatmap in *[figure 4.14](#c04.xhtml_fig4_14)*).
*   Visualization reflects that there are large number of loan applications for home purchase (*loan purpose = 1*) than other purposes (refer to condition plot in *[figure 4.15](#c04.xhtml_fig4_15)*).
*   Visualizations make it easy to know that for manufactured housing (*property type = 2*) and conventional home purchase (*loan type = 1*) the rate spread tends to be higher (refer to box plot in *[figure 4.11](#c04.xhtml_fig4_11)*).
*   We also get to see that for higher loan amounts, the rate spread tends to be smaller (refer to scatter plot in *[figure 4.10](#c04.xhtml_fig4_10)*, conditioned plots in *[figure 4.15](#c04.xhtml_fig4_15)*).

# [Data quality](#toc.xhtml_s82a)

Data exploration revealed the issues in the mortgage applications dataset. These issues comprised of:

*   Significant outliers in the numeric data, for example, in the loan amount, rate spread (*[figure 4.7](#c04.xhtml_fig4_7)*).
*   High level of class imbalances in the categorical data, for example, in property type, applicant ethnicity (*[figure 4.8](#c04.xhtml_fig4_8)*).
*   Missing values, for example, in state code, FFIEC median family income.
*   Numeric data on a significantly varied scale, for example, rate spread, loan amount, and population (*[figure 4.6](#c04.xhtml_fig4_6)*).

In the next chapter on data preparation, we will work on treating these data quality issues to produce a data set suitable for modeling.

# [Decision checkpoint](#toc.xhtml_s83a)

Data exploration and visualization conducted so far revealed some patterns in the data and relations with the target variables **`rate_spread`**. It was also observed that only a few variables show strong relations with the target variables. Feature engineering can potentially raise the predictive power by designing new features from the existing variables (topic of next chapter on data preparation). On the data quality side, it is found that the data preparation is required to treat missing data, outliers, mixed scale, and class imbalances. At this point, it makes sense to continue with the data preparation activity and feature engineering.

# [Conclusion](#toc.xhtml_s84a)

Data exploration and visualization are an essential Data Science skill. We went over the guidelines provided in the CRISP-DM and TDSP for this stage of the project. The whole purpose of the data exploration is to understand the data distribution and relationship among its variables, particularly the relationship with the target variable. This is accomplished by performing different types of data analysis known as univariate, bivariate, and multivariate analysis. We often need to do the down-sampling to work effectively during development and need to ensure characteristics of the data are not lost during such sampling. We used a credit assessment use case for discussing and implementing the concepts of this chapter using Jupyter Python Notebook which is part of the code repository of this book.

In the next chapter on data preparation, I will cover the data pre-processing and feature engineering topics to produce a refined data set that is ready for modeling activity.

# [Points to remember](#toc.xhtml_s85a)

*   Data exploration and visualization is an essential Data Science skill that helps in gaining the critical insights into the data for performing data preparation and feature engineering.
*   CRISP-DM calls this phase of the project as data understanding and breaks its activities into collecting initial data, describing, exploring, and verifying data quality.
*   TDSP names this stage of the project as data acquisition and understanding and divides its activities into goals, tasks, and deliverables.
*   Data acquisition needs a careful planning and design with appropriate selection of tools for data movement for the given source and analytics platform.
*   Sampling of source data is required if the data size is large for performing the data exploration and visualization, and this needs to be done without losing essential information in the data.
*   Data exploration comprises of performing data distribution analysis as well as exploring simple and complex relations in the data using appropriate visualizations for univariate, bivariate, and multivariate analysis.

# [Multiple choice question](#toc.xhtml_s86a)

1.  **Which of these are part of the data understanding?**
    1.  Data acquisition and sampling.
    2.  Understanding data distribution.
    3.  Understanding data relations.
    4.  All the above.
2.  **CRISP-DM lifecycle identifies the following activities for understanding the data:**
    1.  Collect initial data.
    2.  Describe and explore data.
    3.  Verify data quality.
    4.  All the above.
3.  **In TDSP, acquiring and understanding data includes:**
    1.  Data acquisition and cleaning.
    2.  Data exploration and visualization.
    3.  Both (A) and (B).
    4.  Feature engineering.
4.  **In TDSP, deliverables of acquiring and understanding data are:**
    1.  Data quality report.
    2.  Data pipeline solution architecture.
    3.  Checkpoint decision.
    4.  All the above.
5.  **Which of the following are Python development environment options for Data Science?**
    1.  Spyder.
    2.  Jupyter Notebooks.
    3.  Azure DSVM.
    4.  All the above.
6.  **Sample data can be obtained with the following methods:**
    1.  Simple random sampling.
    2.  Stratified random sampling.
    3.  Both (A) and (B).
    4.  None of the above.
7.  **Data distribution can be visualized using:**
    1.  Bar charts.
    2.  Histograms.
    3.  Frequency tables.
    4.  All the above.
8.  **Data relations can be visualized using:**
    1.  Scatter plots, join plots, hex-bin plots.
    2.  Box plots, violin plots.
    3.  Both (A) and (B).
    4.  None of the above.
9.  **Multivariate data relations are visualized using:**
    1.  Pair-wise scatter plots.
    2.  Conditioned plots.
    3.  Correlation matrix.
    4.  All the above.
10.  **We obtain interaction terms clues with the following visualization:**
    1.  Conditioned/faceted plots.
    2.  Scatter plots.
    3.  Bar charts.
    4.  Histograms.

# [Answers](#toc.xhtml_s87a)

1.  **D**
2.  **D**
3.  **C**
4.  **D**
5.  **D**
6.  **C**
7.  **D**
8.  **C**
9.  **D**
10.  **A**

# [Questions](#toc.xhtml_s88a)

1.  What are the key considerations of data acquisition and sampling?
2.  What is a data exploration and its goals?
3.  Describe the univariate, bivariate, and multivariate analysis and related visualization options?

# [Key terms](#toc.xhtml_s89a)

*   **Case/observation**: Case or observation is a representation of an entity with data element(s). The entity could be physical or logical.
*   **Variable**: Each data item in a case is called as a variable or attribute, for example, a person entity may be represented with variables like name, age, gender, weight, and so on.
*   **Target variable**: In machine learning, the target variable or dependent variable is a variable that is modeled and predicted based on other variables (also known as independent variables).
*   **Variable type**: In machine learning, two characteristics of a variable are data types (for example, numeric, string, date) and value type (for example, categorical, numeric, continuous).
*   **Skewness**: When variable doesn’t have a normal data distribution, it is called skewed. Skewed data will have mean, median, and mode vary noticeably. Skew may be negative (left) or positive (right).
*   **ROI**: **Return on Investment** is a way to calculate costs incurred on accomplishing something and the returns gained from such investment.
*   **Univariate, bivariate, multivariate analysis**: During data analysis when each variable is explored individually, it is called **univariate analysis**, when two variables are studied together for understanding relations it is called **bivariate analysis**, and when more than two variables are analyzed together it is called **multivariate analysis**.

# [CHAPTER 5](#toc.xhtml_c05)

# [Pre-processing and Preparing Data](#toc.xhtml_c05)

Data exploration and analysis conducted during the previous chapter revealed the statistical characteristics, feature relationships, and the shape of the data. It also highlighted the data quality issues that need to be addressed as a part of the data preparation to make the data suitable and ready for modeling. The shape of the data with the help of visualizations provided an initial perspective on whether the data has a simple linear pattern or a complex non-linear one. These differences require the use of different modeling algorithms for better results. Data preparation is about acting on what we have learnt during data exploration and analysis, and taking it further with the design of new features from the existing data elements if those new features can improve the ML model’s performance.

# [Structure](#toc.xhtml_s90a)

In this chapter, we will discuss the following topics:

*   Guidelines for data preparation
*   Data pre-processing and cleaning
*   Feature engineering

# [Objectives](#toc.xhtml_s91a)

The goal of data preparation is to cleanse, transform, and enrich the data to make it suitable for model building. The data pre-processing needs identified during its exploration and analysis are implemented as a part of data preparation. We also explore the opportunity of enriching the data by designing new features (feature engineering) that can improve the model performance.

# [Guidelines for data preparation](#toc.xhtml_s92a)

In this section, we will go over the guidelines provided by the process frameworks for data preparation. CRISP-DM framework identifies this phase as **data preparation** in which both data cleansing and feature engineering are carried out. As far as Microsoft TDSP, the data cleansing is a part of **data acquisition and understanding**, whereas feature engineering is part of the **modeling**. This chapter, on data preparation, will cover data cleansing and basic aspects of feature engineering.

# [CRISP-DM for data preparation](#toc.xhtml_s93a)

CRISP-DM framework identifies the number of tasks and outputs as part of the data preparation. It also lists out the activities for accomplishing each of the recommended tasks to produce the required output as described next.

# [Selection of data](#toc.xhtml_s94a)

In view of the Data Science implementation goals, this task is about making decisions on the selection of attributes (columns) and cases (rows). It requires the documentation of what is included and excluded as well as the rationale for doing so. In light of the data exploration and analysis performed earlier during data understanding, there might be the need for additional data. Based on the significance and correlation tests, you need to determine the columns to be included or excluded. Given the amount of data available, there may be the need to oversample or under-sample the data without losing the statistical significance of the data using the suitable sampling approaches. Other reasons for sampling are to facilitate faster training, performance plateauing after a certain number of training examples. All the variables in the data may not be of the same level of significance as far determining the target value is concerned, we need to determine, and document this aspect of the data that is selected. Later during ML model development, there is a way to assign different weightage to the attributes in the dataset.

# [Cleaning of data](#toc.xhtml_s95a)

The purpose of the data cleaning is to raise the data quality level by addressing the issues identified during the data exploration and analysis. Issues like outliers, missing data, class imbalances, mixed scaling, treatment of special values, and other noise in the data. Each data transformation action needs to be documented along with any potential impact on the results of the analysis.

# [Construction of data](#toc.xhtml_s96a)

This comprises of deriving new or transformed features from the existing attributes in the data or generating new records that may not be there in the original data to represent some factual scenario, for example, the record for customers with *0* purchases. The purpose of the data construction is to represent facts that are either not captured in the existing data directly or not represented easily, construction of such features enhances the prediction power of the ML model.

# [Integration of data](#toc.xhtml_s97a)

Data containing different features may not be in the single table, source, or structure (may be semi-structured, unstructured). These different sources may have different levels of granularity, for example, customer data may be available (or present) in two tables, one having customer’s socio-economic details with one record per customer, and another having customer’s purchase history with one record per purchase per customer. In order to integrate this data, there will be a need to aggregate the purchase history into new summary attributes to get one record per customer and then merge that with the customer’s socio-economic data in a new table.

# [Data formatting](#toc.xhtml_s98a)

Formatting of data includes changes made to the data that do not change its meaning but are required to fulfill modeling tools or algorithm’s needs. Few examples include random ordering of the data, having the outcome column as the last column in the data, removing commas in the data from the comma-delimited files. Most of the data processing libraries automatically take care of such needs.

# [Microsoft TDSP for data preparation](#toc.xhtml_s99a)

On completion of the initial data exploration, we discover the data quality issues that need cleansing. TDSP describes the data cleansing process under the following items:

*   Data pre-processing concept
*   Data health screening
*   Data pre-processing major tasks

# [Data pre-processing concept](#toc.xhtml_s100a)

Given the fact that data comes from different sources and processes, it gets contaminated with irregularities and gaps in those processes. Quality machine learning models are dependent on quality data, so to avoid *garbage-in, garbage-out* it is important to conduct data health screening to identify quality issues and work out corresponding data processing and cleaning steps.

# [Data health screening](#toc.xhtml_s101a)

Data exploration, visualization, and analysis are a detailed process of performing the data health screening. TDSP lists the following checks for the general data health screening:

*   Number of records
*   Number of attributes (features)
*   Attribute data types (nominal, ordinal, continuous)
*   Number of missing values
*   Well-formed data
*   Inconsistent data records

When issues are identified in the data, processing steps are necessary for correction.

# [Data pre-processing major tasks](#toc.xhtml_s102a)

TDSP identifies the following pre-processing as major tasks:

*   **Data cleaning**: Treating missing data, detecting, and removing inconsistent data and outliers. Once the reason for missing data is identified, its treatment can be deletion, dummy substitution, mean substitution (for numeric features), frequent substitution (most frequent item for categorical features), regression substitution, and so on.
*   **Data transformation**: Numeric features in the data may be in different ranges, this can cause bias in the model by giving more weightage to the features with higher range values, for example, *salary versus age*. Popular data normalization methods include min-max normalization, Z-score normalization, and decimal scaling.

**Note**: Categorical features don’t normally need this, rather they are encoded with a value of range *0–1*.

*   **Data reduction**: Sampling data records and/or features for easier data handling, such that the sample data is a representative subset of the full dataset. Depending on the domain and the data size, the methods that can be applied are record sampling, attribute sampling, and aggregation.
*   **Data discretization**: Converting continuous attributes to categorical attributes for ease of use with certain machine learning models. Such continuous values can be converted to nominal attributes or intervals. A couple of ways of doing this are **equal-width binning** (groups of same ranges) and **equal-height binning** (groups of same members).
*   **Text cleaning**: This is cleaning the text with any embedded characters that may cause a variety of issues.

# [Feature engineering](#toc.xhtml_s103a)

In the Data Science implementation lifecycle, data preparation involves data cleansing and feature engineering activities. Feature engineering is the process of creating new features from raw data to increase the predictive power of the ML models. These new features capture additional information that is either missing in the original dataset or not easily apparent. This additional information enhances recognition of patterns in the data, and domain knowledge is often required to performing feature engineering. Another aspect of feature engineering is **feature selection** to reduce the dimensionality of the training problem.

Normally feature engineering is applied first to generate additional features, and then feature selection is done to remove redundant, irrelevant, or highly correlated features.

**In TDSP, feature engineering and selection are part of the modeling stage, however, we are covering data cleansing and some aspects of feature engineering as part of this chapter on data preparation bearing the fact that these Data Science processes are often overlapping and iterative.**

Feature selection is the minimal set of independent variables that explain the maximum possible variability in the data and predict the outcome successfully. It is not always necessary to perform feature engineering, but it is also rare to train the model on the raw features alone.

Data preparation flow goes as depicted in *[figure 5.1](#c05.xhtml_fig5_1)*. Raw data undergoes data cleansing, and then feature engineering, the outcome is the modeling ready data:

![](images/Figure-5.1.jpg)

**Figure 5.1:** Data preparation flow from raw data to modeling ready data

# [Data pre-processing and cleaning](#toc.xhtml_s104a)

The data pre-processing and cleaning needs are identified during data exploration and visualization as you saw in the previous chapter. We carried out some pre-processing steps during visualization in the last chapter because that was required for effective visualization. In this section, we will discuss these concepts end-to-end with examples from the HMDA use case dataset.

**Code repository includes Python notebook Data_`Preparation_for_rate_spread.ipynb`** **that implements these cleaning steps.**

Let’s go over the cleansing steps based on the data preparation needs identified earlier as follows:

1.  The first step in the pre-processing is a selection of the relevant data. For the HMDA use case, it is the selection of data for the purpose of rate spread predictions. In the case of rate spread (as we saw during visualization in the previous chapter), data was selected based on records that had rate spread present, which gave *493 thousand records* out of *14.2 million*.
2.  One of the types of noise in the data is the presence of redundant and irrelevant data items with respect to the business problem that is being worked upon. In the case of HMDA use case data, we had the large number of variables that were not adding any value to the requirement, for example, **`as_of_year`**, **`respondent_id`**, **`sequence_number`**, **`application_date_indicator`**, **`denial_reason_1`**, **`denial_reason_2`**, **`denial_reason_3`**, and more. Such items need to be removed from the dataset as was done in the case of the HMDA dataset by dropping *17 different columns*.
3.  Missing data reduces the statistical power and can cause bias in the estimation of variables. There are number of ways to deal with missing data like deletion, dummy substitution, frequent substitution, or regression substitution. In the HMDA use case, we went for the deletion approach. Variable with a large number of missing values and low correlation with the target variable was removed, for example, **`msamd`**. Deletion of cases (rows) that were smaller in number with one or more variables having missing values, for example, rows having missing values for the loan amount, state, or county codes.
4.  Sampling of data is another important pre-processing step. In the situation where data is less than minimal, we use over-sampling methods to create additional data. In the case the data is large than what can be conveniently utilized (for development), we go for down-sampling. While working on the HMDA dataset, we needed to down-sample the data as it was inconvenient to work with selected data of large size. We utilized the down-sampling method (stratified) that ensured the samples were true representatives of the full dataset. At the end, we got *240 thousand* for the rate spread use case.

    **In *[Chapter 4 on Acquire, Explore, and Analyze Data](#c04.xhtml)*, we discussed the implementation of the data cleansing *steps 1–4,* these steps are implemented in Python notebook** **`Visualizing_Data_for_rate_spread.ipynb`*.* Remaining steps of data preparation are implemented in Python notebook** **`Data_Preparation_for_rate_spread.ipynb`. These notebooks are included with the code repository of this book.**

5.  Outliers in data alter its statistics like mean and standard deviation, which in turn affects the learning of the models from such data. Some investigation needs to be performed about the probable cause for the outliers. In many cases, it could be errors in data capturing but there is a possibility of genuine outliers. There are models that don’t assume the normal distribution of data like **Support Vector Machine** (**SVM**), decision trees, and they can handle outliers if left in the data for being genuine. During data exploration and visualization of the HMDA dataset, we removed cases that had outlier values with a standard deviation of more than three.
6.  Dataset having different features with different ranges of values or scale can affect some of the ML algorithms like gradient descend based (linear regression and logistic regression), distance based (**KNN**, **K-means**) whereas tree-based algorithms are insensitive to the scale of the features. There are two approaches to deal with the mixed scaling of features in the dataset, **normalization**, and **standardization**. In normalization, all features are shifted and scaled in the range of *0–1*, this is also called as **min-max scaling**. Normalization is used when you know the data is not having normal distribution and will be used with algorithms that don’t assume a normal distribution of data. Whereas in standardization, each feature is centered around the mean with unit standard deviation (Z-score normalization). It does not have a fixed range and if data has outliers they will not be affected. It is preferred in cases where the data follow the Gaussian distribution (normal distribution). While working with HMDA data during exploration and analysis, we used the **scikit-learn** **`MinMaxScaler`** to scale all the numeric fields.
7.  Skewness is the measure of how drifted the data is from the normal distribution. If data has a long tail on the positive side it is known as **right skewed**, and when on negative side it is called as **left skewed**. Models trained with skewed data can have bias in predictions, hence prior to model training, skewness in the data is treated in ways like **power transformation**, **log transformation**, **exponential transformation**, when right skewed you can utilize techniques like **square roots**, **cube roots**, **logarithms**, and **reciprocals**. When left skewed, you can apply squares, cubes, higher powers. In the HMDA dataset, loan amount and applicant income were both right skewed as we saw in histograms in previous chapter on *Acquire, Explore, and Analyze Data* (*[figure 4.7](#c04.xhtml_fig4_7)*). We used log transformation to treat skewness of these two variables with the following code snippet. **`numpy`** log function is used for transformation, and **`seaborn`** library is used to plot before and after transformation to see the change as shown in *[figure 5.2](#c05.xhtml_fig5_2)*:

    ![](images/Figure-Page-106.jpg)![](images/Figure-5.2.jpg)

    **Figure 5.2:** Data distribution plot before and after transformation

8.  Class imbalances are an issue in the dataset when the distribution of the variable across different categories has a very large variance in number. Some classes are in majority and some are in minority. This affects the learning of the model during training. We could see that in multiple variables in the HMDA dataset, for example, agency codes **1**, **2**, **5** are in the minority, whereas **7** is in majority. Loan types **3**, **4** are in minority, whereas **1**, **2** are in majority. There are a number of ways to deal with this problem, one of which is random under and over sampling. In under-sampling, the majority class from the training set is under sampled and the minority class is over-sampled. **Synthetic Minority Over Sampling** (**SMOTE**) for the classification problems, and **Synthetic Minority Over-Sampling Technique for Regression with Gaussian Noise** (**SMOGN**) for regression are well-known techniques for treating class imbalances. Resample in **`sklearn.utils`** is the simplest one used to handle class imbalance, and we will use this for treating skewness in property type variable that has property type **`1`** as a **`majority`** and **`2`** as a **`minority`**. Using resample, type **`1`** is under-sampled to **`110346`**, and type **`2`** is over-sampled to **`110345`** as implemented in the following code snippet. Property type value counts before and after treating the class imbalance are as shown in *[figure 5.3](#c05.xhtml_fig5_3)*:

    ![](images/Figure-Page-108.jpg)![](images/Figure-5.3.jpg)

    **Figure 5.3:** Treating class imbalance using resample from sklearn library

# [Feature engineering](#toc.xhtml_s105a)

Feature engineering is one of the key activities in implementing the Data Science solution. The goal of the feature engineering is to explore an opportunity of adding new features from the existing ones that enhance the predictive power of the ML model. Good feature engineering needs both technical and domain understanding. New features may be created by transformation, aggregation, or computation as described following:

*   **Aggregating categories**: Categorical variables having too many unique categories with a smaller number of observations in those categories affect the machine learning model. In such cases, smaller categories can be grouped together provided such grouping is valid from the domain perspective. In the HDMA dataset, one such example to aggregate categories is applicant sex. After completing all the preceding pre-processing steps for rate spread (from code repository refer **`Data_Preparation_for_rate_spread`** notebook) we have *220,691 records*, out of which there are *136,605 males (code 1)*, *76,558 females (code 2)*, *7,491 with no information (code 3)*, *37 with not applicable (code 4)*. We can combine **`3`** and **`4`** and assign it a new code say **`0`** as shown in the following code snippet:![](images/Figure-Page-109.jpg)
*   **Transforming numeric variables**: Numeric variables can be transformed to improve their distribution characteristics. Transformations like **power**, **log**, and **exponential** are applied to features and label as well in case of regression problems. In the HMDA dataset, you saw an example of this earlier when performing a log transformation of applicant income and loan amount.
*   **Computing new features**: Creating new features from two or more existing features that result in enhancing the predictive power of the ML model. These new features are commonly known as **interaction terms**. In the case of the HMDA dataset, one such example is rate spread depends upon property type and loan amount, creating a feature that is a combination of both of these would be a good feature to have. Sklearn preprocessing has **`PolynomialFeatures`** class to create such interaction terms on the input data. When the input of **`26`** variables was run through this feature creation, it produced **`379`** total features. In the next chapter, we will see the impact of interaction terms on ML model performance. The code snippet from Python notebook **`Scenario_4_RateSpread_Model_InteractionTerms.ipynb`** provides a quick glimpse to do this, we will discuss this more in the next chapter:![](images/Figure-Page-109-a.jpg)

# [Conclusion](#toc.xhtml_s106a)

Data preparation is about getting data ready for modeling by addressing the data quality issues identified during data exploration and analysis. In this chapter, we looked at the guidelines provided in the process frameworks for data preparation and discussed their implementation for the HMDA rate spread dataset. While one part of the data preparation is to perform data cleansing, the other part is to carry out feature engineering to enhance the prediction power of the ML model. In practice, data exploration, data preparation, and model building are iterative and intertwined processes.

In the next chapter, we will start with the model building and its evaluation.

# [Points to remember](#toc.xhtml_s107a)

*   Data preparation is focused on dealing with the data quality issues identified during data exploration and getting data ready for model building.
*   Microsoft TDSP describe the data cleansing as pre-processing concepts, data health screening, and major tasks for pre-processing.
*   Major pre-processing tasks are data cleaning, transformation, reduction, discretization, and text cleaning.
*   Feature engineering is the process of creating new features from the raw data to increase the predictive power of the ML models.
*   In data cleansing, you deal with issues like data selection, redundant and irrelevant data, missing data, sampling, outliers, mixed scaling, skewness, and class imbalances.
*   During feature engineering, you enhance the quality of data features with aggregations, transformations, and computations.
*   Data preparation process is closely tied with data exploration and model building in the sense that we go back and forth among these during data science implementation.

# [Multiple choice questions](#toc.xhtml_s108a)

1.  **Data preparation is a phase of data science implementation:**
    1.  Before data exploration.
    2.  After model building.
    3.  Between data exploration and model building.
    4.  None of the above.
2.  **Data preparation is about:**
    1.  Handling data quality issues.
    2.  Preparing data for model building.
    3.  Both (A) and (B).
    4.  None of the above.
3.  **Data quality issues are identified during:**
    1.  Data acquisition.
    2.  Data exploration.
    3.  Model building.
    4.  None of the above.
4.  **Data quality issues include:**
    1.  Removing redundant and irrelevant data.
    2.  Handling missing data.
    3.  Removing outliers.
    4.  All the above.
5.  **Feature engineering is about:**
    1.  Adding new features.
    2.  Transforming existing features.
    3.  Both (A) and (B).
    4.  None of the above.
6.  **CRISP-DM data preparation comprises of:**
    1.  Data cleansing.
    2.  Feature engineering (construct data).
    3.  Both (A) and (B).
    4.  None of the above.
7.  **Which statement is correct about Microsoft TDSP guideline:**
    1.  Data cleansing is part of data acquisition and understanding.
    2.  Feature engineering is part of model building.
    3.  Data cleansing and feature engineering is an iterative process.
    4.  All the above.
8.  **Data normalization and standardization are:**
    1.  Similar approaches for resolving the same problem.
    2.  Different approaches for resolving different problems.
    3.  Methods for resolving data scaling issues.
    4.  None of the above.
9.  **Skewness is a measure of:**
    1.  Drift in data from the normal distribution.
    2.  Drift in data on the right side of the mean.
    3.  Drift in the data on the left side of the mean.
    4.  None of the above.
10.  **Class imbalances in the data are where:**
    1.  Data is not distributed evenly across categories in a variable.
    2.  Some categories of a variable have majority cases and some minority cases.
    3.  Both (A) and (B).
    4.  None of the above.

# [Answers](#toc.xhtml_s109a)

1.  **C**
2.  **C**
3.  **B**
4.  **D**
5.  **C**
6.  **C**
7.  **D**
8.  **C**
9.  **A**
10.  **C**

# [Questions](#toc.xhtml_s110a)

1.  What is a data preparation and its purpose?
2.  Summarize Microsoft TDSP guidelines for data preparation.
3.  What are the similarities and differences between data cleansing and feature engineering?

# [Key terms](#toc.xhtml_s111a)

*   **Data preparation**: Data preparation is a process of getting data ready for modeling by addressing the data quality issues and its improvement through feature engineering.
*   **Data cleansing**: Data cleansing is a pre-processing activity where data quality issues identified during data exploration are addressed. Issues like mixed scaling, missing data, outliers, skewness, and class imbalances.
*   **Feature engineering**: It is a process of transforming and adding new features in the dataset for enhancing the predictive power of the ML model. A fair understanding of the domain or involvement of the domain expert is essential for performing good feature engineering.

# [CHAPTER 6](#toc.xhtml_c06)

# [Developing a Machine Learning Model](#toc.xhtml_c06)

After covering the topics of data exploration, analysis, and preparation, we completed the pre-requisites for model development. So, *what is a model in the Data Science context, what are the Data Science framework guidelines for model development, and what is its process and flow?* *How to choose the initial model type and algorithm for a given problem*. In this chapter, we will cover all these topics and go through the implementation with the help of the HMDA use case.

# [Structure](#toc.xhtml_s112a)

In this chapter, we will discuss the following topics:

*   Guidelines for model development
*   Modeling algorithms and evaluation
*   Model development procedure
*   Modeling for HMDA use case

# [Objectives](#toc.xhtml_s113a)

At the end of this chapter, you should be able to:

*   Understand model development guidelines and processes.
*   Describe model development and evaluation concepts.
*   Gain an understanding of model development with the help of the HMDA use case.

# [Guidelines for model development](#toc.xhtml_s114a)

Let’s start with the guidelines provided in the Data Science process frameworks for model development. We will look at CRISP-DM and Microsoft TDSP to define the scope of tasks and the deliverables to be produced during the modeling activity.

# [CRISP-DM](#toc.xhtml_s115a)

CRISP-DM identifies the following as main activities for model development:

*   Selection of modeling technique.
*   Generation of test design.
*   Model building.
*   Model assessment.

Let’s take a closer look at each of these areas of model development as in CRISP-DM.

# [Selection of modeling technique](#toc.xhtml_s116a)

The purpose of this activity is to determine the appropriate modeling technique(s) suitable for the given problem type at hand, for example, **Decision Tree**, **Neural Network**. The output comprises documenting the actual technique(s) to be used and any assumptions about the data for choosing a particular technique. These assumptions are about the nature of the data, for example, kind of data distribution, tolerance to missing or outlier values.

# [Generation of test design](#toc.xhtml_s117a)

In this case, we define how the testing of the model will be carried out and how its validity will be established. For example, how to divide the available data into training, testing, and validation sets. *Which metrics will be used for measuring the performance of the model?* The evaluation of the model results by the domain and data experts.

# [Model building](#toc.xhtml_s118a)

In model building, the focus is on implementing the selected techniques with the help of custom code and/or tools for producing one or more models. The data produced at the end of *data preparation* is utilized for model building, the model is also fine-tuned by setting various model parameters. We also need to document the model parameters used and the reason for those specific values. A detailed description of the model(s) produced contains essential information about the model like its accuracy, performance, robustness, and any shortcomings. It also records the conclusion and insights gained with the help of those models.

# [Model assessment](#toc.xhtml_s119a)

The primary purpose of the model assessment is to perform the technical assessment of one or more models as per the test design. Different models’ results are compared and ranked, domain, and data experts are consulted to determine the business sanity of the results. Revised model parameter settings are determined for fine tuning the model to produce the best results.

# [Microsoft TDSP](#toc.xhtml_s120a)

TDSP guideline for model development is described as **goals**, **tasks**, and **deliverables** as explained next.

# [Goals](#toc.xhtml_s121a)

The goals of model development comprise of the following:

*   Determining the optimal set of data features for the model.
*   Create the most efficient model that predicts the target optimally.
*   Produce a production-ready model.

# [Tasks](#toc.xhtml_s122a)

In order to accomplish the goals of model building, some key tasks to be undertaken are as follows:

*   Carry out feature engineering that produces the most informative features for the model training.
*   Train and test models relevant to the problem type; and choose the one that is performing best as per the success metrics.
*   Conduct a review to determine the model is good enough to be deployed to production for consumption by end users.

# [Deliverables](#toc.xhtml_s123a)

The deliverables at this stage of the lifecycle comprise the following artifacts:

*   Data definition report is updated with feature sets details that point out how the features were generated, their meaning, and reference to the code used for its generation.
*   Model reports as per TDSP template for each of the models that are produced. The report contains the explanation of model target, inputs used, type of model, hyper-parameters, model performance based on relevant metrics, and finally mention of benefits and conclusion of the model.
*   Checkpoint decision for production deployment and use of the model. The test results are assessed to determine that they meet the performance thresholds, and if any deficiency is noticed having the plan of addressing those limitations. For example, the need for additional data, more features, or utilizing other algorithms.

**While CRISP-DM describes generic guidelines for various phases, TDSP goes a step further in facilitating practitioner’s needs with standard templates.**

The comparison in *[Table 6.1](#c06.xhtml_tab6_1)* shows the mapping between CRISP-DM and Microsoft TDSP for the Data Science implementation lifecycle. As one can see, there is a close match between the two lifecycle processes. CRISP-DM clubs feature engineering with *data preparation*, whereas TDSP lists it under *modeling*, since lifecycle phases are iterative this is not a significant difference. However, TDSP takes up a business evaluation as part of the customer acceptance after the deployment phase, whereas CRISP-DM lists business evaluation phase prior to deployment:

| **#** | **CRISP-DM** | **TDSP** |
| 1 | Business understanding | Business understanding |
| 2 | Data understanding | Data acquisition and understanding |
| 3 | Data preparation(Include feature engineering) |  |
| 4 | Modeling | Modeling(Include feature engineering) |
| 5 | Evaluation(Business evaluation) |  |
| 6 | Deployment | Deployment |
| 7 |  | Customer acceptance(Business evaluation) |

**Table 6.1:** CRISP-DM and TDSP lifecycle mapping

# [Modeling algorithms and evaluation](#toc.xhtml_s124a)

In this section, we will discuss what is a *model* in the Data Science context and how are *algorithms* related to a model. We will also discuss the key factors in choosing the initial algorithm for modeling. We will go over the flow of model development and discuss the metrics for the evaluation of the model performance. Let’s take a look at each one of these items.

# [What is a model?](#toc.xhtml_s125a)

In simple terms, the **model** is the output that is comprised of *prediction logic* and the *associated data*, both of which are produced when an algorithm is run on the training data. Training data and test data come from the past observations that are recorded and prepared to be suitable for model development. There are different types of algorithms available for building the models, for example, **Decision Tree**, **Random Forest**, **Linear Regression**, **Logistic Regression**, **SVM**, **Naïve Bayes**, and **Neural Network**. The model is saved in a file for later use with new data for making predictions.

Each ML algorithm tries to optimize the *prediction logic* that it produces by utilizing the *test data* for verification. Prediction logic produced by the algorithms is basically determining the optimum weightage of different features in the data for making the predictions. Optimization of the *prediction logic* is to adjust the weightage of different features to reduce the margin of errors in the predictions with the test data.

Over-optimization of the model (prediction logic) with the training and test data could result in reduced generalization of the logic, which will perform poorly when used with the new data for making predictions. Similarly, under-optimization is a problem, so both over-fitting and under-fitting must be avoided.

**The algorithm runs on data to learn the weightage of features, it then optimizes the weights to reduce the margin of error in predictions, and then generalizes the model by balancing under-fitting and over-fitting.**

Algorithms differ in some important respects, like:

*   Type of problem(s) each algorithm can solve.
*   Method an algorithm uses in building the *prediction logic*.
*   Assumptions an algorithm make for the training data.
*   Way an algorithm optimizes the *prediction logic* that it produces.
*   Method an algorithm uses in balancing under-fitting and over-fitting.
*   Amount of time an algorithm takes to run on the training data.
*   Tolerance level to data issues like class imbalance, outliers.

*[Figure 6.1](#c06.xhtml_fig6_1)* depicts the flow showing how an algorithm produces the model:

![](images/Figure-6.1.jpg)

**Figure 6.1:** Algorithm to model production flow

# [How to choose an algorithm?](#toc.xhtml_s126a)

At the end of the *business understanding* phase in the Data Science lifecycle, we gain an understanding of the type of problem that needs to be solved, for example, is it a classification problem or a regression problem. In HMDA use case, our requirement is to predict the interest rate for the loan that is a regression problem. Based on problem type we will look into the family of algorithms pertaining to that problem type.

While working on the *data understanding and analysis*, we figured out the structure of the data with the help of visualizations. In particular, we explored what kind of linearity exists in the data, that is to say whether the features and the target variables have a linear or non-linear relationship. In the case of the HMDA use case, we found that the data has a rather complex non-linear structure. So, when picking the algorithm, we will choose those that can handle non-linear data structures.

So, we choose the baseline algorithm based on the problem type and data linearity and continue further refinement and optimization on the following additional considerations:

*   Training time required by an algorithm.
*   Assumptions by an algorithm about the training data.
*   Tolerance of an algorithm for data issues (if any) like class imbalance, outliers.

On identifying top performing ones, further optimization can be achieved with the tuning of parameters available with each algorithm.

**Start with an algorithm that is matching problem type and data shape, and refine further on factors like training time, data assumptions, results.**

Microsoft ML documentation has this useful comparison on selecting an algorithm based on problem type, accuracy, training time, data linearity, and tuning parameters support as shown in *[Table 6.2](#c06.xhtml_tab6_2)*:

| **Algorithm** | **Accuracy** | **Training time** | **Linearity** | **Parameters** | **Notes** |
| Classification family |  |  |  |  |  |
| Two-class logistic regression | Good | Fast | Yes | 4 |  |
| Two-class decision forest | Excellent | Moderate | No | 5 | Shows slower scoring times |
| Two-class boosted decision tree | Excellent | Moderate | No | 6 | Large memory footprint |
| Two-class neural network | Good | Moderate | No | 8 |  |
| Two-class averaged perceptron | Good | Moderate | Yes | 4 |  |
| Two-class support vector machine | Good | Fast | Yes | 5 | Good for large feature sets |
| Multiclass logistic regression | Good | Fast | Yes | 4 |  |
| Multiclass decision forest | Excellent | Moderate | No | 5 | Shows slower scoring times |
| Multiclass boosted decision tree | Excellent | Moderate | No | 6 | Tends to improve accuracy with some small risk of less coverage |
| Multiclass neural network | Good | Moderate | No | 8 |  |
| One-versus-all multiclass | - | - | - | - | See properties of the two-class method selected |
| Regression family |  |  |  |  |  |
| Linear regression | Good | Fast | Yes | 4 |  |
| Decision forest regression | Excellent | Moderate | No | 5 |  |
| Boosted decision tree regression | Excellent | Moderate | No | 6 | Large memory footprint |
| Neural network regression | Good | Moderate | No | 8 |  |
| Clustering family |  |  |  |  |  |
| K-means clustering | Excellent | Moderate | Yes | 8 | A clustering algorithm |

**Table 6.2:** Algorithm comparison on essential factors

# [Metrics for model evaluation](#toc.xhtml_s127a)

Model evaluation is based on the correctness of the output or margin of the error between the results produced by the model and the known results in the test data. Different model types have different metrics for measuring their correctness. Let’s look at classification and regression-type metrics.

# [Classification metrics](#toc.xhtml_s128a)

In the classification problem types, the model is used to predict the probability of two or more classes to which the observation belongs. A table called the **confusion matrix** is used to describe the performance of the classification model. A confusion matrix is a way to describe the predicted results of the model in comparison with the known results from the test data. The predicted results will either match or not match the known results, so the possible prediction options are *correct* or *incorrect*. Each of these *correct* and *incorrect* predictions can be interpreted in two ways in view of the question (or class) that we want the model to predict. Let’s take an example, if the classification model is to predict the existence of a disease, then the model may *correctly* predict some as having the disease (**True Positive**) and some not having the disease (**True Negative**). The model can also *incorrectly* predict some having a disease (**False Positive**) or some not having a disease (**False Negative**), classification prediction flow is depicted in *[figure 6.2](#c06.xhtml_fig6_2)*:

![](images/Figure-6.2.jpg)

**Figure 6.2:** Classification prediction flow

In the real-life use of classification models, different predictions (**TP**, **TN**, **FP**, **FN**) have different costs and consequences depending upon the kind of problem and the domain we are working in. For example, in the *Banking*, if the model is used to identify the bad credit customer, it is said that missing to identify a bad customer is *5 times* more loss than the benefit in missing to predict one good customer. In this situation, one would want to have high **True Positive** (correctly predicting bad customer) and least to zero **False Negative** (missing to identify bad customer), in other terms, we will say our *recall* score (correctly predicting true positive out of total true positive) for the model should be good which is calculated as follows:

![](images/c06eq-1.jpg)

This is because the cost and consequences of missing to identify the bad credit customer are many times high.

Let’s take another example, in the field of medicine if we use the model to predict if the patient will benefit from the use of a new drug or not, in such a situation we would want a very high confidence that the patient would indeed benefit. In this case, we would want the **True Positive** to be high (correctly predicting patients that will benefit) and **False Positive** (incorrectly predicting the patient(s) that will benefit) should be least to zero, in other terms we will want the *precision* score of the model to be good that is calculated as follows:

![](images/c06eq-2.jpg)

This is because the cost and consequences for wrongly predicting the patient(s) to benefit from the use of the new drug are high.

There can be yet another situation where incorrect prediction (both **False Positive** and **False Negative**) has high cost and consequence, for example, if the model is used to predict whether the elevator needs a maintenance or not. In case, model wrongly predicts that the elevator needs maintenance (**False Positive**), then the cost of the maintenance team visiting the elevator location and performing the checks will be incurred when it was not actually required. Similarly, if the model wrongly predicts that the elevator doesn’t need a maintenance (**False Negative**) then the consequence of customer dissatisfaction, risk of additional damage to the machinery, and unplanned maintenance would be the result. In this scenario, we would want both **False Positive** and **False Negative** to be the least possible, in other terms we will want the *F1* score of the model to be good that is calculated as a weighted average of *Precision* and *Recall*:

![](images/c06eq-3.jpg)

Another evaluation metric for the classification model is *accuracy*, which is a measure of total correct predictions out of total observations. In a scenario where the model is used to predict the diagnostic test results, one would want to achieve the highest accuracy possible, meaning both **True Positive** (confirming the presence of a medical condition) and **True Negative** (confirming the absence of a medical condition) need to be high. Accuracy is calculated as follows:

![](images/c06eq-4.jpg)

Accuracy is a good measure of model performance as long there is not a significant class imbalance in the data, but in the case of the class imbalance *accuracy* is not a good measure of the model evaluation. In such a situation, other measures should be considered based on the costs of incorrect predictions. To give you an example, if the model is used to predict the fraudulent banking transactions that are a minority cases compared to genuine banking transactions, the accuracy score would still be high if the model predicts all the transactions as genuine.

**The confusion matrix of the classification model results is based on the corrections of prediction results for the chosen threshold level.**

Classification models return the probability value that an observation/case (input data) could belong to the given class. Depending upon the threshold that has been decided, the classification metrics would change accordingly. One would want to see the model results from the smallest to the highest threshold and choose the one that suits the most for the given requirement, for example, in a marketing campaign we may want to send marketing material even when purchasing probability is small, whereas in trying new medicine we want to try only when the probability is high. This is where **receiver operating characteristic** (**ROC**) and **area under curve** (**AUC**) curves come in, but for that to understand we need to know about **True Positive Rate** and **False Positive Rate**:

*   **True Positive Rate** (Sensitivity): It is an amount of correctly predicted positives out of total positives, which is *TP/TP + FN*.
*   **False Positive Rate** (Specificity): It is the amount of incorrectly predicted positive out of total negatives, which is *FP/FP + TN*.
*   **ROC Curve**: This is the graph that plots True Positive Rate on the *y-axis*, and False Positive Rate on the *x-axis* for a range of thresholds between *0* and *1*. Confusion matrices produced at different threshold values are summarized with ROC graphs. This graph makes it easy to identify the best performing threshold results.
*   **Area Under Curve** (**AUC**): The area underneath the ROC curve is called as **AUC**. The AUC value and its visualization provide an easy way to compare models visually irrespective of the classification threshold used as shown in *[figure 6.3](#c06.xhtml_fig6_3)*:

    ![](images/Figure-6.3.jpg)

    **Figure 6.3:** ROC and AUC of the classification model

Lastly, let’s look at a couple of sample examples for measuring of evaluation metrics for the classification model as shown in *[table 6.3](#c06.xhtml_tab6_3)*.

**These numbers are for explaining the calculations, they are not from our HMDA use case.**

![](images/Table-6.3.jpg)

**Table 6.3:** Classification metrics for model performance evaluation

# [Regression metrics](#toc.xhtml_s129a)

In the regression problem type, the model is used to predict the continuous value instead of a fixed list of two or more categorical values, for example, prediction of temperature, interest rate. In the HMDA use case, predicting the rate spread (interest rate) is a regression-type problem. The performance evaluation of the regression model is carried out by calculating the difference between the predicted values and the actual values in the test data. This difference is also called as the **residual value** or **error** that is basically predicted value minus the actual value as:

*ri = f(xi) - yi = ŷi - yi*

Where for observation *i*, we have residual *r*, predicted value as *f(x)*, and actual value *y*.

The predicted value could be either less or more than the actual value, in case the predicted value is less, the residual value will be a negative number, if the predicted value is more than the actual, the residual value will be a positive number, and if the predicted value is same as actual, the residual value will be zero. Generally, the closer the residuals are to zero, the better the model is performing.

Instead of looking at the residual value of each observation, the residual value of all the observations could be added up to represent a single number that will indicate the overall performance of a regression model. The following are various ways to add up the residual value of all the observations:

*   **Mean Squared Error** (**MSE**): In this metric, errors (residuals) are squared so that negative values don’t cancel out the positive values, and the sum of all the squared values is divided with the total number of observations. This is identical to the variance in the residuals, it is calculated as follows:![](images/c06eq-5.jpg)
*   **Root Mean Squared Error** (**RMSE**): This metric is the root of MSE and is identical to the standard deviation of the residuals, it is calculated as follows:![](images/c06eq-6.jpg)
*   **Mean Absolute Error** (**MAE**): Negative residuals are handled by taking their absolute values, and then all the residuals are added up and divided with the total observations, this is more intuitive than squaring and square rooting. It is calculated as:![](images/c06eq-7.jpg)
*   **Median Absolute Error**: Absolute values of the residuals are added up and then its median value is taken. This measure is resilient to the outliers in the residual data, if the significant difference exists between the mean absolute error and median absolute error, then it denotes the residual data has outliers, it is calculated as:![](images/c06eq-8.jpg)
*   **R squared or R²:** It is also known as the coefficient of determination, in this metric, we take the sum of all the residuals and square it, and then divide it with the sum of actual values (labels) squared. What this actually finds out is how much total error has been made in predictions out of the total actual values, since prediction errors could be negative also, so both the sums are squared. The error amount obtained (*sum of squared residuals/sum of squared actuals*) is then subtracted from *1* to determine how much predictions were right as *1 – Prediction Errors*, it is calculated as:

    ![](images/c06eq-9.jpg)

    Sum of Squared Residuals = ![](images/c06eq-10.jpg), that is total prediction errors squared;

    and Sum of Squared Actuals = ![](images/c06eq-11.jpg), that is total actual values squared.

*   **R squared adjusted or R² adj**: This metric of model performance measurement is based on the variance of the sum of squared residuals (prediction errors) divided by the variance of the sum of squared actuals as:

    ![](images/c06eq-13.jpg)

    However, while calculating the variance of residuals, the number of parameters in the model is factored, that is, instead of dividing the *sum of residuals squared with the number of cases minus 1*, it is divided with *number of cases minus number of model parameters minus 1*. The effect of factoring the number of parameters in the model is that the variance of residuals is proportionately higher as the number of parameters to the number of observations in the data, it is calculated as:

    ![](images/c06eq-12.jpg)

    The overall effect of having the higher variance in residuals is that its distribution over the variance of actuals will be proportionately higher, this when subtracted from *1* will produce *R2* adjusted lower than *R2*. Hence, *R2* adjusted is a good measure of the model’s generalization.

**Regression model evaluation is primarily based on the margin of error between the predicted values and the actual values in the test data.**

*[Table 6.4](#c06.xhtml_tab6_4)* shows an example of the regression metrics with the sample data with actual formulas and calculations.

**These are sample calculations to explain the metrics, not HMDA use case results.**

![](images/table-6.4.jpg)

**Table 6.4:** Regression metrics for model performance evaluation

# [Model development procedure](#toc.xhtml_s130a)

In the Data Science lifecycle, a number of prerequisites are required before model development can begin. These include understanding the business requirement, data acquisition, exploration and understanding, and finally the data preparation for modeling. The model development has its own procedure and flow, broadly speaking we start with data pre-processing, then identify the algorithms that are relevant for the given problem. Pick up an algorithm and split the data into the training and test set; train the model, evaluate the model, and finally fine tune the model. We try different algorithms and tuning parameters, and finally, pick the one that performs best based on the evaluation results. *[Table 6.5](#c06.xhtml_tab6_5)* lists the model development flow and important activities to be carried out:

| **#** | **Step** | **Activity** |
| **1** | Choose an algorithm | Out of the list of training algorithms, we need to identify those that match the given problem type. Among the important factors for this selection are: 
*   Problem type (for example, classification, regression)
*   Data shape (for example, linear, non-linear)
*   Training time

 |
| **2** | Data pre-processing | Dataset that is prepared for model development may need one or more of the following pre-processing actions if not already performed: 
*   Categorical variables encoding.
*   Removing of outliers in the data.
*   Numeric variables scaling.
*   Removing of skewness in data.
*   Treating of class imbalances.

 |
| **3** | Split data | The data needs to be divided into the training set and testing sets. Sometimes, it may be evenly divided into training, testing, and validation sets depending on the type of algorithm that is used. A validation set is used for tuning the model, in some cases that are achieved with training data itself. |
| **4** | Train the model | The algorithm is run over the training data to produce the model. |
| **5** | Evaluate the model | Multiple models are trained using the test dataset, and each one is evaluated as per performance metrics it produces. |
| **6** | Fine tune the model | Model tuning is carried out for each model to determine best performing settings, once each model is tuned and tested, the model that performs the best among all the models is selected for deployment and use. |
| **7** | Save and deploy the model | Once the best-performing model is trained and tested, it is saved in a file. The saved models can be deployed for use in the desired local or remote environment. |
| **8** | Use and monitor the model | Deployed models are used with the newly available data, these models can be integrated and utilized in a variety of ways depending upon the environment and architecture, for example, as REST end-point, as part of the application code, as part of the database object. The model usage needs to be monitored for its throughput and performance. |
| **9** | Model retraining | Over the period of time, the data pattern on which the model was originally trained can change significantly. In such cases, the model would not perform satisfactorily and would need the retraining. |

**Table 6.5:** Model development procedure and flow

# [Modeling for HMDA use case](#toc.xhtml_s131a)

In this section, we will follow the model development procedure for the HMDA rate spread (interest rate) use case.

# [Choosing an algorithm](#toc.xhtml_s132a)

In order to identify the algorithms that are relevant to the HMDA rate spread use case, we will first consider the problem type we are dealing with. We want to build the model that will predict the rate spread that is a continuous numeric value, hence this is the regression problem type. While exploring and analyzing the HMDA dataset, we noticed that its structure is not linear. The variables in the data have a complex non-linear relation with the target variable rate spread. With these two facts about the problem type and data shape, let’s see which are some of the algorithms available for regression problem type having non-linear data shape. From *[table 6.2](#c06.xhtml_tab6_2)*, we see **Decision Forest** regression, **Boosted Decision Tree** regression, and **Neural Network** regression. We will try few algorithms and observe the results from each one.

The data that we will utilize for model development is the *rate spread sample* that was produced at the end of the sampling process previously, and the *rate spread cleaned* that was produced at the end of data preparation process. The cleaned version of the data has the following pre-processing operations performed:

*   Outliers in the numeric variables are removed using **`z-score`** method.
*   Scaling of the numeric variables is done using **`MinMaxScaler`**.
*   Skewness in the numeric variables is treated using the **`Log`** method.
*   Class imbalance has been fixed with over-sampling minority and under-sampling majority classes.
*   Some amount of feature engineering.

# [Modeling scenario-1](#toc.xhtml_s133a)

We will start with building the models using Radom Forest, Decision Tree, and Gradient Boost algorithms. First, these models will be built using sampled HMDA data without any pre-processing and then the performance of these models will be tested. Secondly, we will rebuild these models using cleaned (pre-processed) sampled HMDA data and then retest the performance of the newly trained models. We want to notice the difference in the models’ performance when they are trained on raw data and when they are trained on pre-processed cleaned data.

Code repository has the Python notebook **`CH6_Scenario_1A_RawData.ipynb`** that has the detailed implementation. Let’s go over the main sections, we start with loading the required **`scikit-learn`** libraries shown as follows:

![](images/Figure-without-no-1.jpg)

Next, we load the data, separate the features and label, and then split the data into the training and test sets shown as follows:

![](images/Figure-without-no-2.jpg)

We then created **Random Forest** regression, **Decision Tree** regression with **AdaBoost**, and **Gradient Boosting** regression (family of regression algorithms as shown in *[table 6.2](#c06.xhtml_tab6_2)* earlier and more on related concepts under the *Model Tuning* section later) and score the test data with each of these models:

![](images/Figure-without-no-3.jpg)

Next, we use the Decision Tree algorithm to build the model. I have set the **`max_depth`** and **`n_estimators`**, **`max_depth`** in **`DecisionTreeRegressor`** control the tree depth, and **`n_estimators`** parameter control number of estimators to use in training the model:

![](images/Figure-without-no-4.jpg)

Another model I developed is based on Gradient Boost algorithm; this algorithm allows us to set the learning rate parameter as well. This**`learning_rate`** is a tuning parameter that define the value by which to adjust weights of the model during optimization, loss parameter value **`ls`** is to use least squares regression for optimization:

![](images/Figure-without-no-5.jpg)

The model development is repeated by training these models with the pre-processed data. The code repository of this book has the Python notebook **`CH6_Scenario_1B_PreProcessedData.ipynb`** that has the detailed implementation. Once these models are trained using different algorithms and data (raw and pre-processed), the performance is tested using the test data. The results of scoring of these two sets of models are as shown in *[table 6.6](#c06.xhtml_tab6_6)*:

|  | **Random forest** | **Decision tree with AdaBoost** | **Gradient boosting** |
| Train and testusingraw sample data | **R²**: 0.75**Adj R²**: 0.75**MSE**: 0.49**RMSE**: 0.70**MAE**: 0.44**Median AE**: 0.27 | **R²**: -0.64**Adj R²**: -0.64**MSE** 3.22**RMSE**: 1.79**MAE**: 1.43**Median AE**: 1.23 | **R²**: 0.75**Adj R²**: 0.75**MSE**: 0.49**RMSE**: 0.70**MAE**: 0.44**Median AE**: 0.27 |
| Train and testusingpre-processed data | **R²**: 0.92**Adj R²**: 0.91**MSE**: 0.20**RMSE**: 0.45**MAE**: 0.26**Median AE**: 0.13 | **R²**: 0.59**Adj R²**: 0.59**MSE**: 1.05**RMSE**: 1.02**MAE**: 0.81**Median AE**: 0.61 | **R²**: 0.81**Adj R²**: 0.81**MSE**: 0.48**RMSE**: 0.69**MAE**: 0.49**Median AE**: 0.32 |

**Table 6.6:** Model evaluation results for different algorithms and datasets

Some important observations from *[table 6.6](#c06.xhtml_tab6_6)* are as follows:

*   Training the model with pre-processed data performs noticeably better than when the model is trained with raw data, this is true across all algorithms tried out.
*   AdaBoost regression is one of the ensembles regressors that tunes the model with multiple iterations. In each iteration, the weights of the features are adjusted according to the error of the current predictions. Since, raw data has significant outliers, class imbalances, and skewness this leads the model to wrong learning and misinterpretation. Alternately, we can say that the model fine tunes itself to the noise and problems in the training data. During testing, the model performs poorly as can be seen with the mean square error of **`3.22`**.
*   **R²** and adjusted **R²** are close to each other, thus we can say that models are not overfitted or over complicated.
*   Difference between mean absolute error and the median absolute error is much more significant when the model is trained with raw data, this indicates the presence of outliers in the data.
*   Random forest algorithm performs better with **R²** of **`0.92`** than other algorithms in case of pre-processed HMDA dataset we utilized.

# [Modeling scenario-2](#toc.xhtml_s134a)

In this scenario, we will utilize the training and test datasets that have been extracted from the raw data itself with *70–30 split*, that is, *70% of data for training*, *30% for testing*. The raw training data are then pre-processed for the purpose of training the model, and the raw test data are used with different combinations of pre-processing before passing it on to the model for scoring. The goal is to examine the impact of these changes on the model performance, let’s see these different cases:

*   **Case-1**: Use the randomly selected unprocessed raw data for training and testing the model.
*   **Case-2**: Use the pre-processed data for training the model and unprocessed raw data for testing the model.
*   **Case-3**: Use the pre-processed data for training the model and the raw test data with outliers removed for testing of the model.
*   **Case-4**: Use the pre-processed data for training the model and the raw test data with numeric variables scaled for testing of the model.
*   **Case-5**: Use the pre-processed data for training the model and the raw test data with skewness treated for testing of the model.
*   **Case-6**: Use the pre-processed data for training the model, and the raw data for testing the model. Prior to scoring, the test data underwent the following pre-processing steps in the order listed:
    1.  Scaling of numeric variables.
    2.  Treating of skewness in the data.
    3.  Removal of outliers in the data.
*   **Case-7**: Use the pre-processed data for training the model, and the raw data for testing the model. Prior to scoring, the test data underwent the following pre-processing steps in the order listed:
    1.  Removal of outliers in the data.
    2.  Treating of skewness in the data.
    3.  Scaling of numeric variables.
*   **Case-8**: Use the pre-processed data for training the model, and the raw data for testing the model. Prior to scoring, the test data underwent the following pre-processing steps in the order listed:
    1.  Removal of outliers in the data.
    2.  Scaling of numeric variables.
    3.  Treating of skewness in the data.

The impact on the model performance with different combinations and sequence of pre-processing steps is summarized in *[Table 6.7](#c06.xhtml_tab6_7)*:

| **Metrics** | **Case-1** | **Case-2** | **Case-3** | **Case-4** | **Case-5** | **Case-6** | **Case-7** | **Case-8** |
| **MSE** | 0.657 | 1.372 | 0.880 | 1.402 | 1.310 | 1.351 | 0.703 | 0.414 |
| **RMSE** | 0.810 | 1.171 | 0.938 | 1.184 | 1.144 | 1.162 | 0.838 | 0.643 |
| **MAE** | 0.441 | 0.779 | 0.710 | 0.828 | 0.756 | 0.898 | 0.581 | 0.424 |
| **Median AE** | 0.274 | 0.530 | 0.513 | 0.575 | 0.513 | 0.651 | 0.362 | 0.272 |
| **R^2** | 0.692 | 0.357 | 0.357 | 0.343 | 0.385 | 0.012 | 0.486 | 0.697 |
| **Adj. R^2** | 0.691 | 0.356 | 0.356 | 0.343 | 0.385 | 0.012 | 0.485 | 0.697 |

**Table 6.7:** Model performance results with different pre-processing steps

There are some interesting patterns in the model performance and some observations are as follows:

*   In *Case-1*, unprocessed data are utilized for both training and testing, this dataset is quite noisy. As far **Case-8**, training is performed on pre-processed data, and then test data also undergoes the required level of pre-processing before passing it on to the model for scoring. Notice the RMSE difference between *Case-1* and *Case-8*, it is about 15% more when unprocessed data is used for model training. Looking at *R^2* of *Case-1* and *Case-2*, the difference looks marginal, this smaller difference in *R^2* should not be interpreted as equally performing. The model developed in *Case-1* has a high chance of underperforming with new data as it was trained on noisy data.
*   From different combinations of pre-processing the test data prior to scoring, it is noticed that the best performing sequence of pre-processing (as seen in metric values of *Case-8*) is to remove the outliers first, then carry out the scaling of numeric variables, and then treat the skewness in the data. Scaling when outliers are present in the data would carry the same impact as prior to scaling and treating skewness in that case would not be of much value.

# [Model tuning](#toc.xhtml_s135a)

When an algorithm is run over the training data, there are multiple factors that will determine how an effective model will be produced. These factors include the following:

*   *How correctly the problem has been modeled with the kind of features in the training data?*
*   *How effectively the training data has been prepared and pre-processed?*
*   Appropriate selection of the training algorithm that aligns well with the problem type and the shape of the training data.
*   How effectively the under-fitting and over-fitting of the model has been managed during the training. Some of the ways to manage these directly or indirectly are as follows:
    *   Feature selection
    *   Dimensionality reduction
    *   Cross-validation
    *   Regularization
    *   Bagging
    *   Boosting

In the HMDA rate spread use case, we will take a look at some aspects of handling under-fitting and over-fitting i.e., *point 4* listed above.

# [Feature selection](#toc.xhtml_s136a)

The goal of feature selection is to pick up those features from the training data that are most informative, and there are several techniques for doing that. Among those are removing features with zero-variance and low-variance. These are features with the least number of unique values or all values being the same. Dummy variables added through encoding can produce features with very low variance, which when used in model training add a noise to the model and affect its generalization.

**`VarianceThreshold`** function from scikit-learn **`feature_selection`** package is used to identify the features that are below the variance threshold level and candidate for removal:

![](images/Figure-without-no-6.jpg)

In the case of the HMDA pre-processed training data, feature selection reduced the number of features with the threshold of *80% variance* from *26 to 23 features*.

# [Dimensionality reduction](#toc.xhtml_s137a)

Dimensionality reduction means reducing the number of features used in training the model. Features are chosen based on the amount of variance each feature explains in the data, those features that contribute the highest variance are chosen first. **Principal Components Analysis** (**PCA**) is one such method to accomplish dimensionality reduction in the numeric features in the data. In the case of categorical features, one of the methods used for dimensionality reduction is **Multiple Correspondence Analysis** (**MCA**) from the **`prince`** Python library. HMDA training data has both numeric and categorical features, we will use both **`PCA`** and **`MCA`** to perform the dimensionality reduction.

Using the **`PCA`** function from scikit-lean decomposition package, we can pick the numeric features that explain *x* amount of variance in the data. It is important to scale the data before performing **`PCA`**, HMDA pre-processed data is however already scaled. In the following code snippet, we set that variance to *95%*. PCA picked *4* out of *8* numeric variables to meet the given target:

![](images/Figure-without-no-7.jpg)

In case of categorical variables in the data, we use **`MCA`** function from **`prince`** Python library. Here, we set the number of categorical components (variables) to pick from the data to **`8`** meaning it should shortlist **`8`** categorical variables as shown in the next code snippet. We also set the number of iterations to **`3`**, and random state to repeat the results:

![](images/Figure-without-no-8.jpg)

This brought the number of features from *24 to 12* in the HMDA dataset. Training the model with this significantly reduced set of features has multiple benefits including reduced training time and better generalization of the model if the performance is in the acceptable range. In order to verify the model performance after feature selection and dimensionality reduction, we used the **Random Forest** algorithm to train the model with these reduced set of features. The comparison of model performance with smaller features against the previous results with larger features is shown in *[Table 6.8](#c06.xhtml_tab6_8)*. The results are close and most likely in the acceptable range:

| **Metrics** | **12-features** | **26-features** |
| **MSE** | 0.276 | 0.20 |
| **RMSE** | 0.526 | 0.45 |
| **MAE** | 0.298 | 0.26 |
| **Median AE** | 0.156 | 0.13 |
| **R²** | 0.891 | 0.92 |
| **Adjusted R²** | 0.891 | 0.91 |

**Table 6.8:** Model performance with reduced features

# [Cross-validation](#toc.xhtml_s138a)

Cross-validation is a way to create multiple splits (folds) of the training data such that the model can be repeatedly trained and performance can be validated with the portion of data not seen during the current iteration of training. This indicates how the model is expected to perform with the newly available data when put to real use. In addition to the cross-validation, we also have nested cross-validation that is helpful in doing what cross-validation does plus tuning of model parameters (hyperparameters) during each validation cycle. The objective of the nested cross-validation is to identify the optimal model parameters along with a model performance with different validation datasets.

Cross-validation of the model with reduced features for the HMDA rate spread use case with evaluation metric as R² showed the average results **`of 0.884`** with a standard deviation of **`0.003`**, and scores ranging from **`0.877`** to **`0.887`**. This reflects the reasonable generalization of the model. Code repository of the book has Python notebook **`CH6_Scenario_3_Model_Tuning.ipynb`** with details of full implementation:

![](images/Figure-without-no-9.jpg)

# [Regularization](#toc.xhtml_s139a)

Regularization controls the model overfitting by controlling the model coefficients. These are of two types: **L2 regularization** or **Ridge regression** and **L1 regularization** or **Lasso regression**. L2 regularization is preferable when most of the variables in the data are useful as it reduces coefficients close to zero (not fully zero) based on the importance of the variable. L1 regularization is preferable when data have a mix of useful and noisy variables, and we want the noisy ones to be eliminated with shrinking the coefficient to zero for such variables. Another variation of regularization is **Elastic net regression**, which uses both **L1** and **L2 regularization**, this is useful when data have correlated variables and we don’t know in advance about the usefulness of the variables in the data.

**Lambda** (λ) parameter controls the amount of regularization applied to the model, and it is obtained with cross-validation. When Lambda is too high, the model can underfit the data; and if it is too low model can overfit. Earlier during model development, one of the algorithms we used was **GradientBoostingRegressor**, this algorithm utilizes regularization to optimize the model.

# [Bagging and boosting](#toc.xhtml_s140a)

These are two families of ensemble learning methods which is use of multiple learning algorithms to obtain better predictive performance, it does so by averaging or voting the results produced from each of the models. These methods improve the generalization and reduce the overfitting of a model:

*   In the **bagging method**, several estimators are built independently, and then the final result is obtained by averaging or voting their predictions. They come in many flavors but they mostly differ in the way they draw random samples from the training dataset. Random Forest is an example of bagging that is based on bootstrap sampling.
*   In **boosting method**, estimators are built sequentially and in each iteration the weights of the training examples are adjusted based on errors in the boosted model. Weights are increased for training examples that were predicted incorrectly and decreased for those that were predicted correctly. Boosting combines the results of several weak estimators into strong performance. AdaBoost is an example of boosting ensemble. Earlier during model development one of the algorithms we utilized was **AdaBoostRegressor**.

# [Conclusion](#toc.xhtml_s141a)

In this chapter, we started with the guidelines provided by the Data Science frameworks for the model development. We then explained how to pick an algorithm for the given problem type. Further, we described in detail the metrics for evaluating the classification and regression model performance. We also listed the procedure and flow of model development and executed the process for HMDA rate spread use case. During this, we documented the performance results of different models and various pre-processing steps and their impact on the performance results. We ended with various approaches available for model tuning. By now, we have reached an important milestone in the journey of implementing the Data Science solution.

In the next chapter, we will go over Microsoft Azure ML Service and what it offers as a platform for building, deploying, and managing the Data Science solutions, this will prepare us for deploying the models we have developed for the HMDA use case.

# [Points to remember](#toc.xhtml_s142a)

*   Model is the output that comprises of *prediction logic* and the *associated data*, both of which are produced when an algorithm is run on the training data.
*   Algorithms are categorized and differentiated by their relevance to problem type, data linearity, training time, and tuning parameters.
*   Classification model evaluation metrics include accuracy, precision, recall, F1 score, ROC, and AUC.
*   Regression model evaluation metrics include MSE (Mean squared error), RMSE (Root mean square error), MAE (Mean absolute error), median absolute error, R², adjusted R².
*   Model performance is greatly influenced by effective problem modeling, data preparation, selection of appropriate algorithm, hyperparameters tuning.
*   Model tuning is to balance the under-fitting and over-fitting of the model, some ways to accomplish this are using methods like feature selection, dimensionality reduction, cross-validation, regularization, bagging, and boosting.

# [Multiple choice questions](#toc.xhtml_s143a)

1.  **Algorithm when executed on the training dataset learns:**
    1.  Feature weights.
    2.  Number of features.
    3.  Both (A) and (B).
    4.  None of the above.
2.  **Algorithm when executed on the training dataset produce:**
    1.  Model.
    2.  Prediction.
    3.  Both (A) and (B).
    4.  None of the above.
3.  **Algorithms differ in their relevance to:**
    1.  Problem type.
    2.  Data shape.
    3.  Training time.
    4.  All the above.
4.  **Classification model evaluation metrics are based on:**
    1.  Correctness of predictions.
    2.  ROC Curve.
    3.  AUC.
    4.  None of the above.
5.  **Among classification metrics:**
    1.  Precision is affected by False Positive.
    2.  Recall is affected by False Positive.
    3.  Both (A) and (B).
    4.  None of the above.
6.  **Regression model evaluation metrics are based on:**
    1.  Margin of errors in predictions and actuals.
    2.  Sum of squared errors.
    3.  Both (A) and (B).
    4.  None of the above.
7.  **Among regression metrics the number of model parameters affect:**
    1.  R².
    2.  Adjusted R².
    3.  Both (A) and (B).
    4.  None of the above.
8.  **Correct order for applying the below pre-processing steps is:**
    1.  Scale, Skew, Outlier.
    2.  Skew, Scale, Outlier.
    3.  Outlier, Skew, Scale.
    4.  Outlier, Scale, Skew.
9.  **Which of the following can reduce the number of features?**
    1.  Feature selection.
    2.  Dimensionality reduction.
    3.  Regularization.
    4.  All the above.
10.  **Bagging and boosting help in:**
    1.  Model tuning.
    2.  Reducing model complexity.
    3.  Both (A) and (B).
    4.  None of the above.

# [Answers](#toc.xhtml_s144a)

1.  **A**
2.  **A**
3.  **D**
4.  **A**
5.  **A**
6.  **A**
7.  **B**
8.  **D**
9.  **D**
10.  **C**

# [Questions](#toc.xhtml_s145a)

1.  What are some aspects in which algorithms differ?
2.  What are the pointers for the selection of an algorithm in model development?
3.  How to map the classification metrics with the business problem?
4.  What is the difference between R² and adjusted R²?
5.  Which techniques can be used for reducing the model features?

# [Key terms](#toc.xhtml_s146a)

*   **Model**: It is the output produced when an algorithm is run on the training data.
*   **Problem type**: Requirement type for which Data Science solution is developed, for example, classification, regression, clustering.
*   **Data shape**: The relationship pattern among the features in the data and with the target variable, for example, linear, non-linear.
*   **Evaluation metrics**: Measurement of the model performance, for example, accuracy, precision, MSE, RMSE.
*   **Pre-processing**: Execution of different data cleansing steps on the dataset to get it ready for modeling, for example, encoding, removal of outliers, scaling.
*   **Model tuning**: Methods for optimizing various model parameters to gain effective balance between bias and variance in the model.

# [CHAPTER 7](#toc.xhtml_c07)

# [Lap Around Azure ML Service](#toc.xhtml_c07)

Azure **machine learning** (**ML**) Service is a robust cloud-native service that provides infrastructure and tooling for building, deploying, and operationalizing ML models of any scale. In this chapter, we will go over the architecture and key concepts of Azure ML Service, how to get started with it, understand its **AutoML capabilities**, and various model development options available with Azure ML.

# [Structure](#toc.xhtml_s147a)

In this chapter, we will discuss the following topics:

*   Azure ML Service overview
*   Architecture and key concepts
*   Getting started: signup and provisioning
*   AutoML in Azure ML Service
*   Model development with Azure ML Service

# [Objectives](#toc.xhtml_s148a)

The goal of this chapter is to gain an understanding of the Azure ML Service platform for developing, hosting, and maintaining ML solutions. In this lap around Azure ML Service, we will utilize the HMDA dataset as and when required to explore Azure ML platform features and capabilities.

# [Azure ML Service overview](#toc.xhtml_s149a)

Azure **ML** Service is a cloud-based service provided by Microsoft Azure, which helps in creating, delivering, and maintaining ML solutions. It provides a suite of services to build, train, and deploy ML models in a collaborative environment. It provides end-to-end lifecycle support for ML workflows and brings the capabilities of a DevOps lifecycle to ML workflows with **MLOps**.

Along with conventional development environments like Jupyter notebooks for experimentations, Azure ML Service also provides low-code and no-code designers for citizen developers with zero-coding experience to get started with ML solutions.

For Data Scientists and ML developers with advanced coding experience, Azure ML Service cuts down the efforts and time spent on manual repetitive tasks. Automated ML enables faster and smarter model prototyping and development. AutoML takes care of feature engineering, algorithm selection, and hyperparameter tuning.

Azure ML Service provides out-of-box support for the most common open-source frameworks like **ONNX**, **PyTorch**, **scikit-learn**, and **TensorFlow**. Along with providing Jupyter notebooks as a development environment inside its own web UI, Azure ML Service also provides support for IDE’s like **PyCharm** and **Visual Studio Code**. It has support for both Python and R languages, which are the most used languages for Data Science and ML workflows.

**Microsoft Azure ML Service is a cloud-based service that helps in creating, delivering, and maintaining ML solutions.**

Azure ML Service lets us build end-to-end pipelines for Data Science experiments and optimized workflows. Azure ML Service helps us use Azure DevOps to manage and automate the ML pipelines for an integrated MLOps workflow. Azure ML Service enables us to track all aspects of model training using **MLFlow** to create reproducible **MLOps** workflows.

Azure ML Service also helps us build responsible ML models to eliminate bias generated from human perspectives that may get introduced during model development. Azure ML Service enables us to explain the working of a model, this capability brings transparency, and fairness as to how the model is performing prediction (inference).

In addition to features discussed so far, Azure ML Service facilitates easily **Role-Based Access Control** (**RBAC**), custom ML roles, virtual networks, and private links to further improve security and governance of production ML environments.

Overall, Azure ML service is a robust platform that provides all necessary capabilities so that data scientists and ML engineers can concentrate on developing the *state-of-the-art models* to achieve the best results.

# [Architecture and key concepts](#toc.xhtml_s150a)

In this section, we will go over important concepts and building blocks of Azure ML Service.

# [Workspace](#toc.xhtml_s151a)

An Azure ML Workspace is a logical container that contains all ML assets that will be used to deliver an end-to-end seamless ML workflow. It consists of computes, storage accounts, data, scripts like Python and R notebooks, experiments, pipelines, models, and their versions. Other resources included with workspace are **Azure Container Registry (ACR)**, **Azure Application Insight**, and **Azure Key Vault**.

An ML workspace is the top-level resource for Azure ML as shown in *[Figure 7.1](#c07.xhtml_fig7_1)*:

![](images/Figure-7.1.jpg)

**Figure 7.1:** Workspace, its components, and dependencies (Microsoft documentation)

# [Compute](#toc.xhtml_s152a)

In Azure ML Service, **compute** resource has been abstracted into a separate building block that is provisioned separately and made available for use by the training and inferencing jobs. This separation of compute resources has made it possible to share the resources across different users and jobs, as well as utilize a wide variety of compute options. These options are broadly divided into managed and unmanaged types.

# [Managed compute](#toc.xhtml_s153a)

Managed compute resource doesn’t need any manual management in terms of setup, configuration, maintenance, and scaling; rather Azure will manage resources for us. Azure ML platform provides two managed compute resource options, that is, **compute instance** and **compute cluster**.

*   **Compute instance**: It is your workstation in the Azure cloud for development and testing. Data scientists utilize this for developing training scripts and testing inferencing jobs without needing to worry about hardware setup, configuration, and maintenance. During the development, you generally work with smaller data sets that need limited CPU and memory resources, compute instance provides enough to serve this purpose. You can still start and stop compute instances to manage your usage cost.
*   **Compute cluster**: Compute clusters are single or multi-node managed compute resources that offer very large CPU and memory resources. Compute clusters are used while working with large datasets for executing the training scripts and testing inferencing jobs. These provide auto-scaling capabilities for the effective usage of resources. Once satisfied with training and testing, production deployment can be performed on more robust and powerful compute services like **Azure Kubernetes Service**.

# [Un-managed compute](#toc.xhtml_s154a)

Azure ML platform provides an option to bring in our own compute resource that is not managed by Azure ML. Such compute resources can be attached to the Azure ML workspace and utilized for training and inferencing jobs. There is a wide variety of options right from your local machine to remote VM; and compute services like **Azure HDInsight**, **Azure Batch**, **Azure Databricks**, **Azure Data Lake Analytics**, and **Azure Container Instances**.

# [Datasets and datastores](#toc.xhtml_s155a)

Azure ML Service architecture is based on the abstraction of building blocks that provide great flexibility and modularity. Like compute, it provides storage abstraction in the form of datastores that are defined in the ML workspace. Datastore contains the connection information to the underlying storage service that is registered with a specific name under datastores. At the time of this writing, Azure ML Services had support for various storage services like **Azure Blob Container**, **Azure File Share**, **Azure Data Lake**, **Azure Data Lake Gen2**, **Azure SQL Database**, **PostgreSQL**, **MySQL**, and **Databricks filesystem**.

Datasets on the other hand are a reference to the data in the storage service of Azure ML Service along with a copy of its metadata, not the duplicate copy of the actual data. Dataset creates a consumable data object for ML tasks that can be registered and shared across different uses without data ingestion complexity. Datasets can be created from local files, public URLs, Azure Open Datasets, or Azure Storage Services via datastores.

Since the data remains in its existing location, we incur no extra storage cost.

# [Environments](#toc.xhtml_s156a)

The environment is a way to package the details about software settings, packages, and other dependencies that are required for the training, scoring, and deployment of ML models. The environments can be updated and versioned, and they ease the way for reproducing a particular environment locally or remotely. It provides preconfigured curated environments and also allows defining our own custom environments. Environments are contained within a workspace.

# [Experiments](#toc.xhtml_s157a)

In Azure ML Service, an experiment is the container of one or more models that run from a specified run script or other methods. The experiment represents a collection of trials for validating the user’s hypothesis.

Experiments can be run interactively using Jupyter notebook or submitted from a source code or they can be run using no-code solutions. These can be run, tagged, archived, reactivated, deleted.

# [Runs](#toc.xhtml_s158a)

Run represents one of the core functions of Azure ML Service under which model training takes place. It is a single trial of an experiment that is used to monitor asynchronous execution, log metrics, store output, analyze the results, and access the artifacts produced. Run configuration support management of execution pre-requisites, setting up a hierarchy of child runs, model registration, and produce a snapshot of all the artifacts utilized by every single execution for reference and reproducibility.

Run can be instantiated and submitted in various ways like **script run**, **auto-ml run**, **pipeline run**, and so on.

# [Run configurations](#toc.xhtml_s159a)

Each experiment run would need a run configuration that encapsulates all the required details needed for a successful submission and execution of a run. This configuration captures details like training environment, dependencies of the environment, training script file, script interpreter, compute resource information, the framework to use, and so on.

Run configuration can be persisted into a file, or it can be created as an in-memory object and passed to the **`run`** command.

# [Snapshots](#toc.xhtml_s160a)

When we submit a run, Azure ML compresses the directory that contains the script as a ZIP file and sends it to the compute target. The ZIP file is then extracted, and the script is executed. Azure ML also stores the ZIP file as a snapshot as part of the run record. Anyone with access to the workspace can browse a run record and download the snapshot.

# [Pipelines](#toc.xhtml_s161a)

In software development, pipelines are generally a way of organizing the entire flow of coding to operationalization that facilitate collaboration, efficient utilization of resources, and repeatable results. Azure cloud provides different types of pipelines, each with a different purpose, for example, Azure ML Pipelines for model orchestration, Azure Data Factory Pipelines for data orchestration, Azure Pipelines for code and app orchestration (CI/CD).

Azure ML Pipelines is an independently executable workflow for the complete ML phases like data preparation, model training, model deployment, and inferencing/scoring. It allows the grouping of ML workflow into subtasks, where each subtask is a step in the workflow. This arrangement facilitates collaboration wherein different data scientists can work on different tasks in parallel, dependency relation among steps is established, a particular step can be executed directly, a step(s) in the workflow can be skipped if not needed, each step can be assigned a different compute resource, and pipeline step(s) can be shared.

Azure ML Pipelines can be developed using Azure ML Python SDK or with the visual designer provided with Azure ML Service.

# [Models](#toc.xhtml_s162a)

Model is the result of the ML training run that contains one or more files and model metadata information. Once the model is produced, it is registered in the ML workspace for further management and utilization. The model can be deployed for inferencing in various ways like batch-inferencing or real-time inferencing.

Azure ML Service is flexible to let use any popular ML framework, such as **Scikit-Learn**, **XGBoost**, **PyTorch**, **TensorFlow**, and **Chainer**. Model created outside of Azure ML can also be brought in and register in the workspace.

# [Model registry](#toc.xhtml_s163a)

The model registry is a way to keep track of all the models registered in the Azure ML workspace. This contains the metadata information of the model and its state of health.

Metadata information includes name, version, experiment name that produced the model, deployment target, any tags added to the model, and the model description.

# [Deployment](#toc.xhtml_s164a)

Deployment of the model is required to make it available for consumption. There are various options in the Microsoft stack where a model can be deployed, for example, SQL Server (ML services), as a part of Visual Studio project with ML.Net, to Azure ML Service as service endpoint. To deploy the model to Azure ML Service, we need an environment configuration that contains details of dependencies, the trained model, and the scoring script. When a request is received by the service endpoint, the scoring script is invoked which uses the trained model for predictions and the results are returned to the consumer.

# [Endpoints](#toc.xhtml_s165a)

Endpoint is an identifier where the request to the deployed model is posted, and results are returned to the consumer. Depending upon the specific deployment, the endpoint can be of different types, for example, **web service endpoint** and **IoT module endpoint**.

# [Web service endpoint](#toc.xhtml_s166a)

Web service endpoint is created when a model is deployed to a compute target like Azure Kubernetes Service or Azure Container Instance. We need to provide execution environment dependency details, model, and scoring script. The Docker image gets created and stored in **ACR** on which the web service gets deployed.

The deployed web service endpoint can be set to be consumed as real-time endpoint that receives and processes a single request at a time and return a prediction in real-time. Whereas in batch processing, multiple requests data are posted as a batch of values at once and the results are stored in the datastore upon completion.

We can also structure deployments as pipelines that are divided into logical steps. These pipeline endpoints can be called programmatically, some steps if not required can be skipped. This enables automation of the entire workflow and consumption.

# [IoT module endpoints](#toc.xhtml_s167a)

IoT module is a container that can run Azure and other services even in offline mode. We create an IoT module along with the model, scoring script, and other dependencies required for consuming the model. Azure IoT run-time pulls this module on the IoT edge device or service for consumption as an IoT module endpoint.

# [Getting started: signup and provisioning](#toc.xhtml_s168a)

The very first step for starting to use Azure ML Service is to create a free Azure account. We visit the following website:

**[www.azure.com](http://www.azure.com)**

and click on the **`Try Azure for Free`** button as shown in *[figure 7.2](#c07.xhtml_fig7_2)*:

![](images/Figure-7.2.jpg)

**Figure 7.2:** Creating a free Azure account for learning the platform

We then need to sign-in/sign-up with any of the Microsoft accounts, and to avail the free Azure consumption hours, it may ask to provide the card details for verification. Upon successful registration, we reach the Azure portal home page as shown in *[figure 7.3](#c07.xhtml_fig7_3)*:

![](images/Figure-7.3.jpg)

**Figure 7.3:** Azure portal home page

To get started with Azure ML Service, we need to create an Azure ML workspace resource. To do that we click on the **`Create a Resource`** button and then under the **`AI +`** **ML** section, we choose **ML** as shown in *[figure 7.4](#c07.xhtml_fig7_4)*:

![](images/Figure-7.4.jpg)

**Figure 7.4:** Creating machine learning resource on Azure portal

In Azure, every resource resides in a resource group. So, we need to create a new resource group that will contain our related resources like the Azure ML Workspace, Azure Storage Account, Azure Key Vault, Azure Application Insights, and ACR. These resources are necessary while creating an ML workspace. On filling the necessary details and the resource group, we are ready to create the ML workspace as shown in *[figure 7.5](#c07.xhtml_fig7_5)*:

![](images/Figure-7.5.jpg)

**Figure 7.5:** Details required for creatingAzure ML Workspace

We click on the **`Review + create`** a button that takes us to the deployment page, when resource creation is complete, we click on **`Go to resource`** as shown in *[figure 7.6](#c07.xhtml_fig7_6)*:

![](images/Figure-7.6.jpg)

**Figure 7.6:** View of ML workspace deployment completed

Our area of interest is the ML Studio that provides us the web user interface to use the Azure ML Service. On the **`Machine Learning Workspace`** homepage, we click on the **`Launch studio`** button as shown in *[figure 7.7](#c07.xhtml_fig7_7)*:

![](images/Figure-7.7.jpg)

**Figure 7.7:** Azure ML Workspace home page

This takes us to the **`Azure Machine Learning Studio`** as shown in *[figure 7.8](#c07.xhtml_fig7_8)*:

![](images/Figure-7.8.jpg)

**Figure 7.8:** Azure ML Studio home page

All the necessary resources to consume and clean datasets, train ML models using notebooks or drag-and-drop designers, monitoring experiments, pipelines, models, and endpoints are readily available from this studio home page.

Azure ML Service provides an easy to provision development environment and uses development workstation as compute instance. It is a cloud-based fully managed compute resource used for development with applications like **Jupyter**, **VS Code**, and **RStudio**.

To create a compute instance, we need to go to the **`Compute`** tab and under the **`Compute instances`** header, click on the **`Create`** button as shown in *[figure 7.9](#c07.xhtml_fig7_9)*:

![](images/Figure-7.9.jpg)

**Figure 7.9:** Create compute instance in Azure ML Studio

We choose the appropriate size based on our needs, provide a name for the compute instance and once it is provisioned, we can use any of the development environment options in the cloud for ML like **JupyterLab**, **Jupyter**, **RStudio,** or the **Terminal** as shown in *[figure 7.10](#c07.xhtml_fig7_10)*:

![](images/Figure-7.10.jpg)

**Figure 7.10:** Azure ML Studio development environment choices

# [AutoML in Azure ML Service](#toc.xhtml_s169a)

The model development process typically involves data preparation tasks like pre-processing, feature extraction, feature generation; selection of an algorithm; and determining the optimal settings for its hyperparameters for training. This process is time consuming and resource intensive. Further, trying out different algorithms and comparing the results to figure out the one that performs the best is iterative, tedious, and lengthy. AutoML is the way to address these issues at scale. It leverages recent advances in **Bayesian optimization**, **meta-learning**, and **ensemble construction**.

**AutoML leverages recent advances in Bayesian optimization, meta-learning, and ensemble construction.**

AutoML accelerates the model development process by intelligently testing multiple models to get the optimized model with far fewer iterations and far fewer steps saving our time, money, and resources. Using AutoML we provide the data, define our goals as the value of the primary metric (R square, accuracy, and so on), and apply the constraints. AutoML facilitates building models at scale, we can define which algorithms to allow or deny, the number of iterations, limit the training time, and exit score. *[Figure 7.11](#c07.xhtml_fig7_11)* illustrate the AutoML process:

![](images/Figure-7.11.jpg)

**Figure 7.11:** Azure AutoML process (Microsoft documentation)

# [Model development with Azure ML Service](#toc.xhtml_s170a)

Azure ML Service allows multiple ways we can perform the model development. Low-code/no-code model development using the Azure ML visual designer, rapid model development using AutoML with ML Studio UI or Python/R SDK, and custom development with our choice of frameworks and custom coding using notebooks.

The AutoML and designer features of Azure ML Service make it very easy for citizen developers with less coding experience in Python or R to deliver the best ML models with almost no code.

**Low-code/no-code designer, AutoML in studio UI or SDK, and custom coding with notebooks are model development options with Azure ML.**

Azure ML Service also provides a fully managed cloud development environment. Developers with knowledge of Python, who are adept with using libraries like **scikit-learn**, **Tensorflow**, **PyTorch**, **PyCaret**, and want to have greater control over the ML development workflow; Data Scientist can use the Jupyter notebooks on these cloud instances without worrying about the underlying infrastructure and take advantage of the scalability and security to rapidly prototype and deliver state-of-the-art ML models.

# [Azure ML Designer](#toc.xhtml_s171a)

Azure ML Designer is a browser-based designer that provides an interactive canvas to create ML models. This visual canvas let us build, test, and deploy ML models. The designer comes with several modules ranging from data ingress functions to training, scoring, and validations. These modules are dragged and dropped on the design canvas, connected visually in a flow, and configured with settings provided by each of the module. Azure ML Designer is a *low-code/no-code* option for model development, *[figure 7.12](#c07.xhtml_fig7_12)* provides a glimpse of the designer and how modules are put together in a flow on the design canvas:

![](images/Figure-7.12.jpg)

**Figure 7.12:** Azure ML Designer view

While putting the pipeline together using designer modules and dataset(s), it is saved as a draft pipeline that can be submitted for execution once the draft is ready. These pipelines are created to train one or more models and can be deployed as an inferencing pipeline to make predictions in real-time or in batch.

# [AutoML using ML Studio UI](#toc.xhtml_s172a)

In order to use AutoML workflows, we first need to register a dataset. To register a dataset, we go to the datasets blade, and then choose **`+ Create dataset`** and then click **`From local files`**. We upload HMDA sample data CSV file as shown in *[figure 7.13](#c07.xhtml_fig7_13)*:

![](images/Figure-7.13.jpg)

**Figure 7.13:** Registering dataset in Azure ML

The AutoML training happens on a compute cluster. Similar to how we created the compute instance, we need to create a compute cluster for using the AutoML capabilities of Azure ML Service. We will register the HMDA dataset and create a compute cluster to begin a new AutoML run.

From the **`AutoML`** tab, we will perform the following steps to prepare the AutoML run:

1.  Click on **`New Automated Run`** and choose the dataset we just registered (HMDA) and click **`Next`**.
2.  Configure the run by defining experiment name, target column (ratespread), compute cluster, and click **`Next`**.
3.  Choose the task type (**`Regression`**/ **`Classification`**), in our case select **`Regression`**.
4.  Under additional configuration, we will choose primary metric as **`R2 score`**, block any algorithms that we don’t want AutoML to try, set the maximum time for an experiment to train the model and primary metric score threshold to achieve, and specify the validation type (for example, **`auto`**, **`cross-validation`**) and max parallel iterations. I left the primary metric threshold blank (generally **`.6`** or above may be suitable to your scenario) and set the exit criterion to a maximum training time of **`3`** h and parallel iterations to **`4`**, these settings and other blocked algorithms are as shown in *[figure 7.14](#c07.xhtml_fig7_14)*.
5.  Under featurization settings, we can configure actions for data preparation like enable/disable the use of specific features, set feature type or leave it to **auto**, specify impute setting for each feature, that is, how to handle missing values, and click **`Finish`**. In featurization, I set features not included for training to **`county_code`** and **`census_tract_number`**. These variables have a large number of unique values and don’t add any meaningful information:

    ![](images/Figure-7.14.jpg)

    **Figure 7.14:** AutoML configuration settings

Once the run is complete, we can look under run details what all algorithms AutoML tried out and their score for the primary metric that we had chosen as shown in *[figure 7.15](#c07.xhtml_fig7_15)*. We can pick the one we are satisfied with and deploy it for inferencing:

![](images/Figure-7.15.jpg)

**Figure 7.15:** AutoML run details displaying various algorithms and scores

# [AutoML using Python SDK](#toc.xhtml_s173a)

AutoML run can be executed by utilizing **Azure ML Python SDK**. It can be coded using Jupyter, JupyterLab, VS Code, or default notebook editor. We will use the default notebook environment to find the best model for our HMDA dataset. Like in our earlier experience with AutoML using Studio UI, we need to create an experiment. This experiment logs all the necessary details to track our *experimentation*. It contains the metrics we wish to log against the different models so that we can choose the best model with tuned hyperparameters. Code repository of this book contains **`CH7_automlsdk.ipynb`** notebook that implements AutoML using Python SDK. This notebook is executed in Azure ML studio.

To create an experiment using the SDK we use the **`Experiment`** class of the Azure ML SDK:

![](images/p181.jpg)

The next step is to set the compute target to be used for training with the **`Compute_Target`** class of the SDK. Azure cloud provides VM of different capacities to choose from, you set the **`vm_size`** to your required size:

![](images/p182.jpg)

We need to specify the dataset which we wish to work on. We can refer to the HMDA dataset, we had registered earlier by getting the default datastore of the workspace and pulling the CSV file from it. This allows us to securely use our files. The seed value given for splitting the data is just to make the process repeatable, here we use *80% data for training* and *20% for testing*:

![](images/p182a.jpg)

That’s it, we can now submit our AutoML experiment. We will get all our metrics in the **`Experiment`** page like before or we can display them in the notebook itself. We can retrieve the best model using the SDK and register and deploy it:

![](images/p183.jpg)

We get to see all the metrics and charts in the **`Experiment`** Tab. We can see for our use case; the stack ensemble algorithm performed the best as shown in *[figure 7.16](#c07.xhtml_fig7_16)*:

![](images/Figure-7.16.jpg)

**Figure 7.16:** AutoML run using ML SDK displaying various algorithms and scores

We can see more metrics about the algorithm by clicking on **`Algorithm name`** and going to the **`Metrics`** tab as shown in *[figure 7.17](#c07.xhtml_fig7_17)*:

![](images/Figure-7.17.jpg)

**Figure 7.17:** Metrics view of best performing algorithm

Azure ML Service provides all the necessary tools to bring about a cultural change in the Data Science teams across the board. Transitioning the ML model development cycle from a maze of codes and un-versioned models and datasets to a fully compliant MLOps workflow. Azure ML Service enables Data Scientists to prototype, train, and deliver state-of-art ML models rapidly, securely, and resiliently.

# [Conclusion](#toc.xhtml_s174a)

Microsoft offers a complete Data Science cloud and hybrid platform as Azure ML Service for building, deploying, operationalizing, and maintaining ML solutions of any size and scale. Azure ML Service architecture is open and modular to bring together key building blocks of our choice as part of the platform in terms of storage, compute, algorithm frameworks, and pipelines. It has a rich collaboration capability and MLOps framework for automating the key processes of provisioning, scaling, deploying, and maintaining enterprise-level solutions. It also provides a range of choices in tooling like Jupyter, JupyterLabs, RStudio, notebooks, and VS Code for Data Scientists to carry out their work. It has features like AutoML and visual designer to facilitate *low-code/no-code* and rapid development to build professional class ML solutions.

In the next chapter, we will focus on utilizing the Azure ML Service for the deployment and operationalization of ML solutions.

# [Points to remember](#toc.xhtml_s175a)

*   Azure ML Service provides a complete Data Science solution platform that facilitates all phases of the Data Science lifecycle.
*   Architecture of Azure ML Service is flexible and modular that enables a great level of flexibility and customization in bringing together platform building blocks like storage, compute, algorithm frameworks, model development, collaboration, automation, security, and a wide variety of tooling.
*   Azure ML Service supports AutoML to automate the time-consuming process of developing and optimizing ML models, it provides Studio UI and SDK libraries to leverage this capability.
*   Azure ML Service provides multiple ways and tools for model development, or we can even bring our own model and deploy it to the cloud as REST service or as modules to IoT devices. Model development can be performed using Jupyter, JupyterLabs, RStudio, VS Code, notebooks.

# [Multiple choice questions](#toc.xhtml_s176a)

1.  **Azure ML Service comprises of:**
    1.  Workspace and its assets like Environment, Experiments, Pipelines.
    2.  Linked services like datastores and compute targets.
    3.  Managed resources like compute instances and compute clusters.
    4.  All of the above.
2.  **Azure ML Service dependencies are:**
    1.  Azure Storage Account.
    2.  Azure Container Registry and Azure Key Vault.
    3.  Azure Application Insights.
    4.  All of the above.
3.  **Azure ML Service is:**
    1.  Cloud native and hybrid platform for implementing Data Science solutions.
    2.  Flexible and modular architecture for building enterprise grade ML models.
    3.  Rich collaboration and variety of tooling options for Data Science work.
    4.  All of the above.
4.  **AutoML capability is based on:**
    1.  Brute force approach of trying and optimizing different algorithms.
    2.  Time-consuming method of doing the model development.
    3.  Advancement in Bayesian optimization, meta-learning, and ensemble building.
    4.  None of the above.
5.  **AutoML run can be generated using:**
    1.  Azure ML Studio UI.
    2.  Azure ML SDK libraries.
    3.  Both (A) and (B).
    4.  None of the above.
6.  **Azure ML Designer provides:**
    1.  Datasets and modules for model development.
    2.  Design canvas for building models visually.
    3.  Both (A) and (B).
    4.  None of the above.
7.  **Azure ML Designer provides modules for:**
    1.  Data ingress functions.
    2.  Training and scoring.
    3.  Validations.
    4.  All of the above.
8.  **In Azure ML Notebooks can be build using:**
    1.  Jupyter and JupyterLabs.
    2.  Azure ML Notebook editor.
    3.  VS Code.
    4.  All of the above.
9.  **In Azure ML we can:**
    1.  Build ML models.
    2.  Utilize models build outside of Azure ML.
    3.  Both (a) and (b).
    4.  None of the above.
10.  **Azure ML Service allows deploying the model:**
    1.  As REST endpoint to cloud.
    2.  As module to IoT device.
    3.  Both (A) and (B).
    4.  None of the above.

# [Answers](#toc.xhtml_s177a)

1.  **D**
2.  **D**
3.  **D**
4.  **C**
5.  **C**
6.  **C**
7.  **D**
8.  **D**
9.  **C**
10.  **C**

# [Questions](#toc.xhtml_s178a)

1.  Describe the architecture of Azure ML Service?
2.  What is AutoML and ways to utilize this in Azure ML Service?
3.  Describe various options for doing model development in Azure ML Service?

# [Key terms](#toc.xhtml_s179a)

*   **ML Workspace**: It is the main container of Azure ML assets, linked services, and managed resources.
*   **Environment**: In Azure ML, it represents all the artifacts and dependencies for running the training and scoring of ML models.
*   **Experiment**: It is the container of one or more models that runs from the specific run script.
*   **Pipelines**: Pipelines are a way of organizing the entire flow of coding to operationalization, some of these pipelines are ADF Pipeline, Azure ML Pipelines, Azure Pipelines.
*   **AutoML**: Framework for automation of model selection and hyperparameter tuning to determine the best performing algorithm and configuration.

# [CHAPTER 8](#toc.xhtml_c08)

# [Deploying and Managing Models](#toc.xhtml_c08)

Deployment and management of machine learning models and its lifecycle are a key factors to realize the benefits of investment in Data Science projects. The Azure platform provides the necessary infrastructure, flexibility, and tooling to build the robust model deployment and management solution. Azure cloud facilitates the application of DevOps practices to machine learning solutions by creating build and release pipelines.

# [Structure](#toc.xhtml_s180a)

In this chapter, we will discuss the following topics:

*   Guidelines for deployment and evaluation
*   Model lifecycle using Azure ML SDK and ML Studio
*   MLOps with Azure Pipelines

# [Objectives](#toc.xhtml_s181a)

The objective of this chapter is to understand the process of deploying, utilizing, and monitoring the Data Science solutions on the Azure platform. Readers will also get a closer look on how to implement these concepts using Azure ML Python SDK and how to make the process repeatable by implementing the Azure DevOps pipelines for build and release. We will use the HMDA use case of this book to implement the Data Science lifecycle phases and concepts.

# [Guidelines for deployment and evaluation](#toc.xhtml_s182a)

Data Science process frameworks provide guidelines on the evaluation and deployment of the Data Science solutions. These guidelines broadly cover:

*   Pre-deployment assessment
*   Deployment plan
*   Operational monitoring and maintenance
*   Post-deployment customer acceptance
*   Final project report and review

We will look at CRISP-DM and Microsoft TDSP guidelines in these areas.

# [CRISP-DM](#toc.xhtml_s183a)

During model development, we carry out the technical evaluation of the model, for example, its accuracy, **Root Mean Square Error** (**RMSE**), whereas in pre-deployment evaluation, the focus is on comparing the model results with the business objectives laid out at the start of the project. In addition, we also call out any new findings, trends, patterns, problems, unknowns that were uncovered during Data Science solution development. CRISP-DM identifies the following key aspects as part of the pre-deployment evaluation:

*   The assessment of the solution results with respect to the business criteria, determining the impact of the results, validating if there are any gaps that make the solution unfeasible, or if additional work and iterations need to be carried out. Finally, approving the model(s) that meet the business criteria.
*   Quality assurance review (review process) of the approved model(s) and documenting the lessons learnt for future reference.
*   Determining next steps like *go/no-go* for production deployments, and if any additional iterations are required, impact analysis, final decision, and its rationale.

As far the deployment goes, CRISP-DM specifies these key activities and outputs:

*   **Deployment** plan that details out what needs to be deployed, pre-requisites for deployment, who will perform the deployment and how it will take place, the impact of deployment, user training needs, legal, security, and compliance aspects of the deployment, monitoring the usage after deployment, and impact on the business KPIs.
*   **Monitoring and maintenance** plan that lays out monitoring method of the new solution, its usage and business impact, thresholds, and maintenance activities for keeping the solution healthy, for example, change in business environment and the output it generates.
*   **Final report and its presentation** to the stakeholders. This report captures the business results obtained, costs incurred, deviations (if any) to the original plan, implementations plan, new findings, and future recommendations.
*   **Project review** will focus on documenting the experiences and feedback from business, technical, and user perspectives in such a way to form best practices for future similar efforts.

# [Microsoft TDSP](#toc.xhtml_s184a)

TDSP guideline for deployment and user acceptance phases of Data Science solutions cover their goals, artifacts (deliverables), and how to produce those. Even though CRISP-DM and TDSP differ a bit in terminology and sequence when it comes to deployment and evaluation, but they are essentially covering the same aspects. TDSP talks about the deployment process once a model(s) has been validated to be performing well, it specifically lists the following items regarding deployment:

*   Goal is to deploy the model(s) to production or production-like environment using data pipelines for application consumption and user acceptance.
*   Deployed models may be consumed in real-time and/or batch mode depending upon the business requirements. They can be deployed to different targets and exposed for consumption by different types of applications.
*   It recommends having a model health status dashboard, detailed documentation of deployed model, and solution architect document.

**Pre- and post-deployment evaluation of the Data Science solutions is focused on validating how far business objectives are met.**

TDSP comes with various example walk throughs that demonstrate the implementation for specific scenarios. In terms of user acceptance, TDSP talks about the following key areas:

*   Goal for the customer acceptance is to finalize the project deliverables, that is, model is deployed to production, deployment pipeline is in place, and system validation is carried out to confirm that the customer’s objective is accomplished satisfactorily.
*   Project hand-off to the entity that is going to manage the solution in the production along with system documentation.
*   Project exit report is prepared that contains all the necessary technical information to be able to operate the new system.

# [Model lifecycle management](#toc.xhtml_s185a)

In the previous chapter, we explored Azure ML Service capabilities, here in this chapter, we will utilize these capabilities in managing the model development lifecycle. Deploying and managing models can be accomplished in multiple ways depending upon the platform you have chosen for operationalizing the Data Science solution. The lifecycle of a Data Science solution is more than just a model development and deployment, and the Microsoft Azure platform provides the necessary tooling and infrastructure to support the entire lifecycle, that is, data acquisition and preparation, model development, training, testing, deployment, consumption, monitoring, and retraining. The Azure cloud platform provides multiple choices for managing Data Science solution lifecycle that ranges from *low-code/no-code* tools to full-blown SDK as shown in *[figure 8.1](#c08.xhtml_fig8_1)*:

![](images/Figure-8.1.jpg)

**Figure 8.1:** Azure cloud options for Data Science solution lifecycle management

As for the development, deployment, and monitoring of a Data Science solution is concerned, the Azure ML platform provides SDK that can be leveraged for performing these lifecycle activities as shown in *[figure 8.1](#c08.xhtml_fig8_1)*. On the *low-code/no-code* side, it provides Azure ML Studio to carry out these lifecycle activities.

Software engineering has progressed a great deal with automation of infrastructure provisioning, environment setup, development collaboration, testing, deployment, and monitoring. This lifecycle automation has produced consistency, reliability, and repeatability on one hand and reduced the time-to-productionize significantly on another. In the world of application development, DevOps has become an integral and indispensable part of the development process. Data Science solution development cannot be any different, and when we talk of DevOps for machine learning we are talking of MLOps. The Azure platform enables the implementation of DevOps for machine learning with the development of pipelines for build and releases activities as shown in *[figure 8.1](#c08.xhtml_fig8_1)*. These tasks can be performed either with SDK or by visually with Azure DevOps pipelines. In the next sections, we will go over some of these options.

# [Model lifecycle using Azure ML SDK](#toc.xhtml_s186a)

Let’s go over the model development lifecycle using Azure ML SDK. We will be utilizing the **HMDA dataset** that we cleansed previously and is uploaded in the **Azure Blob Storage** under ML workspace.

# [Training the model](#toc.xhtml_s187a)

To train the model, we need the following items:

*   Training data
*   Training script
*   Compute resources for the training
*   Training environment with required dependencies

We will use relevant libraries of Azure ML SDK to perform model training tasks. All the training pre-requisites are packaged as **run configuration** for the training of the model. Let’s go over the process with relevant code snippets from the Python notebook (**`build.ipynb`**) from the code repository of this book.

We import core libraries of Azure ML to use for executing required tasks:

![](images/p193.jpg)

In *[Chapter 5](#c05.xhtml)* on data pre-processing, we finally produced a cleaned dataset named **`hmda_2017_rate_spread_cleaned.csv`**. This CSV file is a part of the code repository of this book. We will use the Azure portal to create a new blob container named **`hmda-cleaned`** in the storage account of ML workspace and upload the CSV file (**`hmda_2017_rate_spread_cleaned.csv`**) into this blob container. Then, in Azure ML Service Studio, we will add a new datastore named **`hmdacleaned`** which will create a connection to the newly created blob contained (**`hmda-cleaned`**) as shown in *[figure 8.2](#c08.xhtml_fig8_2)*. For authentication, I used blob storage access key:

![](images/Figure-8.2.jpg)

**Figure 8.2:** Adding a new datastore in Azure ML Service

Now, we can register the CSV file as a dataset in the ML Service using the newly created datastore connection as shown in the following code snippet:

![](images/p194.jpg)![](images/p195.jpg)

We will then prepare a training script file **`train.py`**:

![](images/p195a.jpg)

This script will create a **`train.py`** file that will be used later for training the model. Script pulls the HMDA data from the registered dataset, uses sklearn library **`ElasticNet`** algorithm to train the model. **`ElasticNet`** algorithm is suitable in cases where we have a large number of variables, and we are not very sure about their usefulness factor. The trained model is saved as a pickle file in the **`outputs`** folder for later deployment and use:

![](images/p195b.jpg)![](images/p196.jpg)

We need a compute target for training the model, there are many choices including local compute, attaching an existing compute, or creating a new compute. In the following code, we will check if a target compute in our workspace exists then use it, and if it doesn’t then create one:

![](images/p196a.jpg)![](images/p197.jpg)

We then need to create a training environment that will define the dependencies that are required for the training as shown in the following script:

![](images/p197a.jpg)

Next, we instantiate the **`RunConfiguration`** object to define environment information:

![](images/p198.jpg)

To get a feel of the Azure ML Pipelines, we will run the training by defining the pipeline and its steps. There are many step types supported by the **`azureml`** library, like **`adla_step`**, **`automl_step`**, **`azurebatch_step`**, **`command_step`**, **`data_transfer_step`**, **`r_script_step`**, and so on. Now, we will create a pipeline step of type **`PythonScript`** and specify the script to execute (**`train.py`**), **`RunConfiguration`**, and compute target:

![](images/p198a.jpg)

The pipeline may have one or more steps depending upon how we structure the pipeline and what all activities we perform in the pipeline; finally, we tie pipeline steps by defining the pipeline container and validate the pipeline as seen in the following code snippet:

![](images/p199.jpg)

At this point, we are ready to submit the pipeline for execution by specifying an experiment name for the run and wait for the run to complete as shown in the following code snippet:

![](images/p199a.jpg)

The pipeline assigned to an **`Experiment`** is made up of one or more steps, and each step has its own **`outputs`** folder to store logs and any other output that it may produce. In our case, the training step produces the trained model which gets saved into the output folder as a pickle file. We will copy the contents of the **`outputs`** folder which contains the trained model for later use in the deployment as shown in the following script:

![](images/p200.jpg)

# [Registering model](#toc.xhtml_s188a)

Now that our model is trained, we will register this model in the Azure ML workspace. We need to provide the **`model`** file and the framework details for registering the model as follows:

![](images/p200a.jpg)![](images/p201.jpg)

# [Deploying the model](#toc.xhtml_s189a)

Now that the trained model is ready; we can prepare for deploying the model that will need the following items:

*   Scoring script that will be used for scoring consumer requests.
*   Environment details with required dependencies.
*   Inferencing configuration that specifies scoring script and environment detail.
*   Compute target where the trained model will be used for making predictions.
*   Web service configuration that will serve as an endpoint for consumers to make a request.

Let’s prepare these pre-requisites to be able to deploy the model, code repository of this book contains a copy of all these files. To start with the deployment Python notebook (**`deploy.ipynb`**), we will import all the necessary libraries and get the reference to the Azure ML workspace as shown in the following code snippet:

![](images/p201a.jpg)

Next, we create the scoring script that will be used to accept and process the inferencing (prediction) requests from the consumers to the deployed model. The scoring script has two methods, **`init()`** and **`run()`**. As the name suggests, **`init()`** method initializes the deployed model, and **`run()`** method accepts the raw data in JSON format and then calls the model to make a prediction and return the predicted value. Request to the model may be a single input case or multiple cases; similarly, the predicted value could be a single prediction or batch of predictions. We will also collect the model usage data to determine the data drift (described later in this chapter) for any future retraining needs as shown in the following code:

![](images/p202.jpg)![](images/p203.jpg)

We need to prepare an environment configuration with all required dependencies, these are supplied with the **`environment.yml`** file as shown here:

![](images/p203a.jpg)

Environment YML file (**`environment.yml`**) contains the list of all dependencies required for operationalizing the trained model like Python, Azure ML libraries, and so on. Code repository of this book contains this file.

Next, we create inference configuration by providing scoring **`script`** file and environment configuration information as follows:

![](images/p204.jpg)

We also need to create the inferencing cluster that will host the trained model and serve the consumer requests as shown here:

![](images/p204a.jpg)![](images/p205.jpg)

AKS web service configuration is also required, it is created as follows. Notice we are setting the data collection to true for later use in determining model retraining requirement (data drift):

![](images/p205a.jpg)

We deploy the model to the AKS cluster by passing inference configuration, web service configuration, compute target, and the registered model shown as follows:

![](images/p205b.jpg)

# [Testing/consuming deployed model](#toc.xhtml_s190a)

The deployed inferencing web service on the AKS cluster can be tested/consumed by making a post request to the deployed web service (code repo **`consume.ipynb`**). To make a call, we need the service key and the input data.

We will pull service key to use for making a request for inferencing as shown here:

![](images/p206.jpg)

We will use HMDA data that is registered as a dataset in the workspace for testing the deployed inferencing webservice as follows:

![](images/p206a.jpg)

From HMDA data, we will pick five cases randomly to prepare a payload for making the prediction request to the deployed web service as follows:

![](images/p207.jpg)

The response from the deployed inferencing service is the prediction of rate spread for each of the case as follows:

**`Length of Payload is`**`: 5`

**`Sample single payload is`**`:`

`{'data': [{'agency_code': 7, 'loan_type': 1, 'property_type': 2, 'loan_purpose': 1, 'owner_occupancy': 1, 'loan_amount_000s': 2.8389358203, 'preapproval': 3, 'state_code': 5.0, 'county_code': 103.0, 'census_tract_number': 9502.0, 'applicant_ethnicity': 2, 'co_applicant_ethnicity': 5, 'applicant_race_1': 3, 'co_applicant_race_1': 8, 'applicant_sex': 1, 'co_applicant_sex': 5, 'applicant_income_000s': 2.0366677257, 'purchaser_type': 0, 'hoepa_status': 2, 'lien_status': 1, 'population': 18.1435776732, 'minority_population': 37.5904, 'hud_median_family_income': 13.7264573991, 'tract_to_msamd_income': 59.4079545455, 'number_of_owner_occupied_units': 26.1505265862, 'number_of_1_to_4_family_units': 32.3419980601}]}`

**`Predictions from the model`**

`['{"outputs": [4.0125643214]}', '{"outputs": [3.9678698221]}', '{"outputs": [4.2496726801]}', '{"outputs": [3.6531181041]}', '{"outputs": [3.1208562298]}']`

# [Retraining a model](#toc.xhtml_s191a)

Retraining of the model can be carried out periodically to ensure model performance is not affected by the potential change (drift) in the input data over time compared to data that were used for training the model originally. Azure ML Service, however, provides an alternate way to determine the need of retraining a model or not.

Azure ML allows the collection of input data while the model is being consumed, notice in our scoring script we are collecting the input data using **`ModelDataCollector`** that automatically stores the collected data in a dataset and gives it a descriptive name. Check this name under datasets as we would need that for setting up the dataset monitor. This dataset shows under registered datasets with source as **`modeldata`**.

Azure ML Service automatically compares the input data while consuming the model with the baseline data (used at model training time) to determine the change in input data pattern also known as **data drift**. We can define the threshold for such data change that would then trigger the model retraining. The benefit of this approach is to avoid unnecessary retaining of models.

There are two ways to define the baseline data for comparison, one that is based on a data collection from the model usage itself for a particular date range, and another based on the original training data that were used for model training.

Azure ML provides **`datadrift`** package to setup drift detector monitors and alerts. We need to install this package, if not already done, using **`pip install azureml-datadrift`**, and then set up the drift detector as follows:

![](images/p209.jpg)

Drift detector basically defines the data drift job that can be executed on **adhoc**, **scheduled**, or **backfill** basis.

# [Model lifecycle using Azure ML Studio UI](#toc.xhtml_s192a)

Model building and deployment activities that we carried out earlier using Azure ML SDK can all be performed using Azure ML Studio UI. As shown in *[figure 8.1](#c08.xhtml_fig8_1)*, each activity in the model development lifecycle: **model training**, **registering**, **deployment**, **testing**, **consuming**, and **setting data drift monitors for retraining**, can all be executed using Azure ML Studio.

**In the interest of brevity, we will skip the step-by-step walk through of executing this with the ML Studio more so because in *[Chapter 7, Lap around Azure ML Service](#c07.xhtml)*, we went over the Azure ML Service topic, so performing these tasks with ML Studio should be quite intuitive and familiar.**

I wanted to cover, however, the way we can test the deployed model from the Azure ML Studio. In the Studio, go to **`Endpoints`** and open the endpoint **`hmda-aks`** and go to the **`Test`** tab, here we need to provide the input data that will be used to make a request to the model web service as shown in *[figure 8.3](#c08.xhtml_fig8_3)*:

![](images/Figure-8.3.jpg)

**Figure 8.3:** Using Studio for testing the deployed model

Under the **`Consume`** tab, you get a boilerplate code for consuming the model in the language of your choice (Python, C#, R), we need to incorporate input data and service key of the model web service to use these ready-made scripts for consuming the model.

# [MLOps with Azure Pipelines](#toc.xhtml_s193a)

MLOps is DevOps for machine learning and on the Azure platform, MLOps is implemented using Azure Pipelines. The benefit of using pipelines is to automate build, test, deployment, and monitoring activities for a Data Science solution. Data Scientists and Data Engineers can focus on the creative work while the nuts and bolts can be taken care of with pipelines.

**DevOps and MLOps are extensive topics by itself; here, I will walk through the process as much as required for building and deploying machine learning solutions. Code repository with this book includes the working solution of Azure Pipeline developed for MLOps.**

To develop an Azure Pipeline for MLOps, we will need to put together build and release pipelines. Before these pipelines can be put together, we need to have pre-requisites in place. Let’s go over each of these items.

# [Pre-requisites](#toc.xhtml_s194a)

To develop pipelines, we need to have the following pre-requisites in place:

*   Azure DevOps project
*   Project repository
*   Azure subscription
*   Azure service connection

# [Azure DevOps project](#toc.xhtml_s195a)

**Azure DevOps** (**ADO**) project can be created by having a personal or company account at the following link:

**[https://dev.azure.com/](https://dev.azure.com/)**

ADO provides lifecycle management of software solution that covers things like work item management, source control, build and release pipelines, test plans, and runs, artifacts for package management. You need to provide the project name, choose visibility level (public or private), set version control (Git or team foundation), and work item process. I created a project with these details:

*   **`Project Name`**: **`mlops-learn`**
*   **`Visibility`**: **`Private`**
*   **`Version Control`**: **`Git`**
*   **`Work Item Process`**: **`Basic`**

To return to the DevOps project we need to login at the following link:

**[https://dev.azure.com](https://dev.azure.com)**

# [Project repository](#toc.xhtml_s196a)

Once the project is added, you need to create a repository, the repository is created in the DevOps project page from scratch or by importing the existing repository, I created the repository by importing an existing Git repository and gave it the name **`mlops-pipeline`**. *[Figure 8.4](#c08.xhtml_fig8_4)* provides a view of the Azure DevOps project:

![](images/Figure-8.4.jpg)

**Figure 8.4:** Azure DevOps project page

# [Azure Subscription](#toc.xhtml_s197a)

Azure Subscription is required to setup Azure ML Service workspace, which will contain all the resources, infrastructure, and tooling required for implementing the Data Science solution. As described in *[Chapter 7, Lap around Azure ML Service](#c07.xhtml)*, the Azure Subscription trial version can be used for learning purposes. All the required assets and resources for building, training, deploying, operationalizing, and monitoring machine learning models are provisioned under Azure ML Service workspace. During the development and use of pipelines, we will be needing an Azure Subscription.

# [Azure Service connection](#toc.xhtml_s198a)

For Azure DevOps pipelines to connect to Azure Subscription for provisioning of resources and execution of tasks we will need to add the Azure Service connection under ADO settings as shown in *[figure 8.5](#c08.xhtml_fig8_5)*:

![](images/Figure-8.5.jpg)

**Figure 8.5:** Azure DevOps Service connections

When you click the **`New Service Connection,`** wizard will pop up to fill in the details of creating a new connection. We can choose from the list of services, specify subscriptions, and resource groups. I added a service connection with the following settings:

*   **`Connection Type`**: **`Azure Resource Manager`**
*   **`Authentication Method`**: **`Service principal (automatic)`**
*   **`Scope Level`**: **`Subscription`**
*   **`Subscription`**: **`<select your subscription>`**
*   **`Resource Group`**: **`amlrg`** (created under my subscriptions)
*   **`Service connection name`**: **`mysvcconn`**

For the ADO pipeline to provision resources under the Azure Subscription defined in the service connection, resource providers in the subscription should be registered. By default, only a limited number of resource providers are registered, this registration can be done from the Azure portal under the subscription **`Resource providers`** tab as shown in *[figure 8.6](#c08.xhtml_fig8_6)*:

![](images/Figure-8.6.jpg)

**Figure 8.6:** Resource providers registration in a subscription

You select the resource you want to register and click the **`Register`** option. Build and release pipelines for MLOps will need the following resource providers registration for provisioning the necessary resources:

*   **`Microsoft.KeyVault`** for key vault.
*   **`Microsoft.Storage`** for storage.
*   **`Microsoft.insights`** for application insights.
*   **`Microsoft.MachineLearningServices`** for machine learning workspace.

# [Creating a build pipeline](#toc.xhtml_s199a)

We will create the build pipeline using a classic editor in the ADO project. In ADO, click **`Pipelines`** → **`New Pipeline`** → **`Use classic editor`** as shown in *[figure 8.7](#c08.xhtml_fig8_7)*:

![](images/Figure-8.7.jpg)

**Figure 8.7:** Create a new ADO pipeline using the classic editor

*[Table 8.1](#c08.xhtml_tab8_1)* lists down the steps and tasks along with commands that were set/executed for building the MLOps build pipeline:

| # | **Step / task** | **Details** |
| 1 | **`Select a source`** | **`Source`:** **`Azure Repos Git`****`Team project`:** **`mlops-learn`****`Repository`:** **`mlops-pipeline`****`Default branch`:** **`master`** |
| Source repository where data scientists and engineers would have checked-in their work as shown in *[Figure 8.8](#c08.xhtml_fig8_8)*:![](images/Figure-8.8.jpg)**Figure 8.8:** Select a source for the new ADO pipeline in the classic editor |
| 2 | **`Select a template`** | **`Empty job`** |
| Template to use for creating the MLOps build pipeline as shown in *[Figure 8.9](#c08.xhtml_fig8_9)*:![](images/Figure-8.9.jpg)**Figure 8.9:** Selecting an empty job template for pipeline creation |
| 3 | **`Pipeline`** | **`Name`:** **`mlops-build-pipeline`****`Agent Pool`:** **`Azure Pipelines`****`Agent Specification`:** **`ubuntu-20.04`** |
| It is not necessary to have the same agent specifications, this is what I have used at the time of creating the build pipeline as shown in *[figure 8.10](#c08.xhtml_fig8_10)*:![](images/Figure-8.10.jpg)**Figure 8.10:** Agent specification in ADO build pipeline |
| 4 | **`Get sources`** | **`Source`:** **`Azure Repos Git`****`Team project`:** **`mlops-learn`****`Repository`:** **`mlops-pipeline`****`Default branch`:** **`master`****Other setting to defaults.** |
| Setting the source DevOps project, repository, and the branch to pull the development artifacts. Repository has the structure and files as shown in *[figure 8.11](#c08.xhtml_fig8_11)*.These files are also available in the code repository of this book.![](images/Figure-8.11.jpg)**Figure 8.11:** Repository view of the ADO build pipeline |
| 5 | **`Build Agent Job`** | **`Display name`:** **`Build Agent Job`**Leave all other settings to defaults. |
| Agent job is the logical grouping of tasks that are executed on the target agent defined in pipeline settings in Step-1 (ubuntu-20.04). Further, we will add tasks under this build agent. |
| 6 | **`Use Python version`** | **`Display name`:** **`Use Python 3.6`****`Version spec`:** **`3.6`****`Add to PATH`:** **`Select the checkbox`** |
| We need to add the `Use Python version` task, this defines the version of Python to be used on the agent machine, in the case of our build pipeline we have set this to **Python 3.6** as shown in [figure 8.12](#c08.xhtml_fig8_12):![](images/Figure-8.12.jpg)**Figure 8.12:** Adding a task to the Build Agent job |
| 7 | **`Bash Command`** | **`Display name`:** **`Install Python requirements`****`Type`:** **`File Path`****`Script Path`:** **`setup/install_requirements.sh`****`Working Directory`:** **`setup`** |
| Next, we will add the **Bash command** task. Any additional requirements to be installed on the build agent machine are executed in this **`bash`** command, **`bash`** command executes the shell script file **`install_requirements.sh`**. This file **`pip`** installs **`azure-cli and azureml-sdk`** on the agent machine, it then installs dependencies listed in the **`requirements.txt`** file. These dependencies are **`scikit-learn`**, **`joblib`**, **`scipy`**, **`numpy`**, and **`pandas`** packages. |
| 8 | **`Azure CLI`** | **`Display name`:** **`Add Azure ML CLI Client`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Inline Script`:** **`az extension add -n azure-cli-ml`** |
| This adds the Azure Machine Learning extension to the build agent machine which is needed for working with the Azure ML Service. |
| 9 | **`Azure CLI`** | **`Display name`:** **`Create Azure ML Service workspace`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Inline Script`:** |
| **`az ml workspace create -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -l $(azureml_location) --exist-ok –yes`** |
| This task is for adding the Azure ML workspace under the resource group and subscription defined in the ARM connection. Variables are defined in the pipeline by clicking `Variables` → `Pipeline variables` as we will need them in multiple tasks. For this task, I am passing resource group name, workspace name, and Azure Data Center location name variables for getting the workspace created. If the workspace already exists, then it will not recreate. All the variables added in the pipeline are listed at the end of this table. |
| 10 | **`Azure CLI`** | **`Display name`:** **`Create Azure ML Compute Cluster`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Inline Script`:** |
| **`az ml computetarget create amlcompute -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -n $(amlcompute_clusterName) -s $(amlcompute_vmSize) --min-nodes $(amlcompute_minNodes) --max-nodes $(amlcompute_maxNodes) --idle-seconds-before-scaledown $(amlcompute_IdleSeconds)`** |
| This Azure CLI task creates the compute cluster for the training of the model. We pass the resource group name, workspace name, cluster name, VM size, minimum and maximum nodes, idle time before cluster node(s) is shutdown. |
| 11 | **`Azure CLI`** | **`Display name`:** **`Upload Data to the Default Datastore`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Inline Script`:** |
| **`az ml datastore upload -w $(azureml_workspaceName) -g $(azureml_resourceGroup) -n $(az ml datastore show-default -w $(azureml_workspaceName) -g $(azureml_resourceGroup) --query name -o tsv) -p data -u hmda --overwrite true`** |
| We need data for training the model, this data is in the repository under the data folder. This Azure CLI task uploads the data from the repository to the Azure ML datastore under the folder named **`hmda`**. Datastore upload command is passed values through variables for workspace name, resource group name, default datastore in ML workspace, folder name in the repository that contains data, and folder name in datastore for uploading the data.Default datastore in ML workspace is passed with the help of sub-command `datastore show-default`. |
| 12 | **`Bash Command`** | **`Display Name`:** **`Create Folder`****`Type`:** **`Inline`****`Script`:** **`mkdir models`** |
| This **`bash`** command creates a folder named **`models`** in the build agent machine. We need this folder to download the trained model later. |
| 13 | **`Azure CLI`** | **`Display name`:** **`Train Model`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Working directory`:** **`training`****`Inline Script`:** |
| **`az ml run submit-script -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -e $(experiment_name) --ct $(amlcompute_clusterName) -d conda_dependencies.yml -c trainhmda train.py`** |
| This Azure CLI task performs the model training by submitting the training script to the compute cluster provisioned earlier. We pass the values for the resource group name, Azure ML workspace name, experiment name, training cluster name, **`conda`** dependencies list required in the compute cluster, and run configuration file. All the required artifacts are in the training folder of the repository.**`train.py`** script has all that is required to train the model, and it also registers the model in the model registry of Azure ML workspace. |
| 14 | **`Azure CLI`** | **`Display name`:** **`Download Model`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Inline Script`:** |
| **`az ml model download -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -i $(az ml model show -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -n $(model.name) --query id -o tsv) -t ./models --overwrite`** |
| This Azure CLI task downloads the model from the Azure ML workspace to the build agent machine into the models directory so that it can be published as build artifacts to be used in the release pipeline later.We pass values for the resource group name, workspace name, model ID, and target directory. Notice that model ID is obtained with the sub-command **`model show`**. |
| 15 | **`Copy files`** | **`Display name`:** **`Copy Files to Artifacts Staging Directory`****`Source folder`:** **`$(Build.SourcesDirectory)`****`Contents`:****`**/models/*`****`**/deployment/*`****`Target Folder`:** **`$(Build.ArtifactStagingDirectory)`** |
| Copy files task copy contents of models and deployment folder from the build agent source folder to the build agent target folder, that is, artifacts staging directory. Once copied to the artifacts staging directory, these will be published as Pipeline artifacts that will be used in the release pipeline.**`models`** folder contains the trained model that we downloaded in the previous step, and the **`deployment`** folder contains ACI configuration, inference configuration, scoring environment dependencies, and scoring script. |
| 16 | **`Publish pipeline artifacts`** | **`Display name`:** **`Publish Pipeline Artifact`****`File or Directory Path`:** **`$(Build.ArtifactStagingDirectory)`****`Artifact name`:** **`builddrop`****`Artifact publish location`:** **`Azure Pipelines`** |
| Finally, `Publish Pipeline Artifacts` task publishes the contents of the build agent artifact staging directory to the artifact named **`builddrop`**, in the release pipeline this artifact can be consumed via linking in the release pipeline later. |
| Variables used in the pipeline are listed here with their values.**`amlcompute_clusterName = amlcc, amlcompute_IdleSeconds = 300, amlcompute_maxNodes = 2, amlcompute_minNodes = 0, amlcompute_vmSize = STANDARD_DS2_V2, azureml_location = eastus, azureml_resourceGroup = amlrg, azureml_workspaceName = amlws, experiment_name = hmdaexp, model.name = hmdamodel`** |

**Table 8.1:** Details of each task created in the build pipeline

Once all the steps are created as listed in *[table 8.1](#c08.xhtml_tab8_1)*, the final view of the build pipeline looks as shown in *[figure 8.13](#c08.xhtml_fig8_13)*:

![](images/Figure-8.13.jpg)

**Figure 8.13:** View of build pipeline created in Azure DevOps

There will be multiple resources added under the Azure Resource Group, these are machine learning workspace, application insights, key vault, and storage account; the successful execution of the build pipeline looks as shown in *[figure 8.14](#c08.xhtml_fig8_14)*:

![](images/Figure-8.14.jpg)

**Figure 8.14:** Successful execution of the build pipeline created in Azure DevOps

On a successful run of the pipeline, the model would be trained, and artifacts would be published that would be used in the release pipeline for deploying the model. *[Figure 8.15](#c08.xhtml_fig8_15)* shows the status of the successful run of the build pipeline and the artifact published confirmation:

![](images/Figure-8.15.jpg)

**Figure 8.15:** Successful run of the build pipeline

We can view the published artifact by clicking on the **`Related`** published link as shown in *[figure 8.15](#c08.xhtml_fig8_15)* and it will open a window as shown in *[figure 8.16](#c08.xhtml_fig8_16)*:

![](images/Figure-8.16.jpg)

**Figure 8.16:** Artifacts produced by a successful run of the build pipeline

# [Creating a release pipeline](#toc.xhtml_s200a)

A release pipeline is required to deploy the build to pre-production and production environments. Deployment may require additional steps like **review and approval step**, **execution of unit tests**, and so on. The release pipeline has features for building the required workflow to automate the entire release. Azure DevOps release pipeline can utilize a variety of artifact source types like Azure DevOps Build, Azure Repos, Git Hub, Azure Containers, Docker Hub, Jenkins, and so on. In this section, we will go over a simple release pipeline that will utilize the artifact source type of Azure Build Pipeline and deploy the solution, and then do a simple test of the deployed solution.

In the **`Azure DevOps`** project, under **`Pipelines`**, go to **`Releases`** to create a new release pipeline as shown in *[figure 8.17](#c08.xhtml_fig8_17)*:

![](images/Figure-8.17.jpg)

**Figure 8.17:** Adding new release pipeline in Azure DevOps

On clicking **`New release pipeline`**, a template selection list will pop up, and there is the option of choosing the **`Empty Job`** template as well as shown in *[figure 8.18](#c08.xhtml_fig8_18)*:

![](images/Figure-8.18.jpg)

**Figure 8.18:** Release pipelines templates in Azure DevOps

To create the release pipeline, we will execute the steps listed in *[table 8.2](#c08.xhtml_tab8_2)*:

| **#** | **Step/task** | **Details** |
| **1** | `Select a template` | Choose **`Empty Job`**. |
| We will use the `Empty job` template for creating the release pipeline as shown in *[figure 8.19](#c08.xhtml_fig8_19)*:![](images/Figure-8.19.jpg)**Figure 8.19:** Empty Job template for building the release pipeline |
| **2** | **`Add an artifact`** | **`Source type`:** **`Build`** **(Azure DevOps Build)****`Project`:** **`mlops-learn`****`Source (build pipeline)`:** **`mlops-build-pipeline`****`Default version`:** **`Latest`****`Source alias`:** **`_mlops-build-pipeline`** |
| In the empty job template, we will add an artifact by clicking on the `Add an artifact` option as shown in *[figure 8.20](#c08.xhtml_fig8_20)*:![](images/Figure-8.20.jpg)**Figure 8.20:** Adding artifact to the release pipeline |
| **3** | **`Agent job`** | **`Display name`:** **`Agent Job`****`Agent pool`:** **`Azure Pipelines`****`Agent Specification`:** **`ubuntu-20.04`** |
| Agent job `Artifact download` is set to the latest `builddrop` that was published by the build pipeline earlier and added as an artifact to the release pipeline. Contents of the `builddrop` artifact are downloaded to the release agent, and it contains the trained model and other deployment artifacts (configuration files and scoring script). *[Figure 8.21](#c08.xhtml_fig8_21)* shows the agent job details:![](images/Figure-8.21.jpg)**Figure 8.21:** Setting agent job properties in the release pipelineAs in the build pipeline, we will create additional required tasks for the agent job of the release pipeline next. |
| **4** | **`Use Python version`** | **`Display name`:** **`Use Python 3.6`****`Version spec`:** **`3.6`****`Add to PATH`:** **`Select`** |
| This defines the version of Python to be used on the release agent, I have set it to `Python 3.6`. |
| **5** | **`Azure CLI`** | **`Display name`:** **`Add Azure ML CLI client`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Inline Script`:** **`az extension add -n azure-cli-ml`** |
| This adds the Azure Machine Learning extension to the release agent machine which is needed for working with the Azure ML Service. |
| **6** | **`Azure CLI`** | **`Display name`:** **`Register Trained Model`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Script Location`:** **`Inline script`****`Inline Script`:** **`az extension add -n azure-cli-ml`** |
| `az ml model register --name $(model.name) --model-path "hmdamodel.pkl" --workspace-name $(azureml_workspaceName) --resource-group $(azureml_resourceGroup) --model-framework "ScikitLearn" --model-framework-version "0.24.2" --description "Predict Rate Spread with ElasicNet trained on Compute Target"` |
| The trained model **`hmdamodel.pkl`** in the build artifact folder is registered in the ML workspace. This will be used as part of the deployment in the next step. |
| **7** | **`Azure CLI`** | **`Display name`:** **`Deploy to ML Service as ACI`****`ARM Connection`:** **`mysvcconn`****`Script Type`:** **`Shell`****`Working Directory`:** **`$(System.DefaultWorkingDirectory)/_mlops-build-pipeline/builddrop/deployment`****`Script Location`:** **`Inline script`****`Inline Script`:** |
| **`az ml model deploy -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -n $(service_name_staging) -m $(az ml model show -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -n $(model.name) --query id -o tsv) --dc acideploymentconfig.yml --ic inferenceconfig.yml --overwrite`** |
| This Azure CLI command deploys the trained model as a service inside the Azure Container Instance under the resource group and workspace we specify. We pass the ACI deployment configuration and inferencing configuration files values from the ADO repository. Deployment configuration file **`acideploymentconfig.yml`** contains information about compute type and hardware configuration. The inferencing configuration file provides details for run time requirements and contains a reference to scoring script file **`score.py`** and environment dependencies YML file **`scoring-env.yml`**.The model **`id`** is one required parameter to the deploy command. This parameter is retrieved with the help of this sub-command **`$(az ml model show -g $(azureml_resourceGroup) -w $(azureml_workspaceName) -n $(model.name) --query id -o tsv)`** and passed to the deploy command. |
| **Tasks listed previously make use of various variables that are added to the release pipeline and these are listed here:****`azureml_resourceGroup = amlrg, azureml_workspaceName = amlws, model.name = hmdamodel, service_name_staging = hmda-service-aci`** |

**Table 8.2:** Details of each task created in the release pipeline

Deploying the model inside ACI adds container instance and container registry in the Azure Resource Group as shown in *[figure 8.22](#c08.xhtml_fig8_22)*:

![](images/Figure-8.22.jpg)

**Figure 8.22:** Azure container instance and registry added to ML resource group

There are multiple ways to trigger the release pipeline, Azure DevOps allow manual trigger, continuous deployment trigger, and scheduled trigger. I triggered the release manually and it finished successfully as shown in *[figure 8.23](#c08.xhtml_fig8_23)*:

![](images/Figure-8.23.jpg)

**Figure 8.23:** Successful execution of the release pipeline in Azure DevOps

On a successful run of the pipeline, endpoint gets added in the Azure ML workspace as shown in *[figure 8.24](#c08.xhtml_fig8_24)*:

![](images/Figure-8.24.jpg)

**Figure 8.24:** Deployed service endpoint on Azure container instance

We can test the endpoint by clicking on its name and going to the **`Test`** tab in a similar way as we have seen earlier in *[figure 8.3](#c08.xhtml_fig8_3)* when the model was developed and deployed using Azure ML SDK. We can also extend the release pipeline to run some automation tests and inject the approval step before deploying to the production. To deploy to the production, we will need to add another stage and tasks under that stage. Production deployments are normally done with the compute target of **Azure Kubernetes Service** (**AKS**).

# [Conclusion](#toc.xhtml_s201a)

In this concluding chapter on model deployment and management, we covered the framework guidance and use of Azure ML Python SDK for performing the model development, deployment, testing, and monitoring for data drifts. We also saw the mapping of how these activities can be performed using Azure ML Studio. Finally, we went over the importance of MLOps in machine learning, had a walkthrough of pre-requisites, and the actual development and execution of the build and release pipelines with reference to the HMDA use case of the book.

In this book, we started the journey of Data Science in *[Chapter 1](#c01.xhtml)* on *[Data Science for Business](#c01.xhtml)* by setting the context of what is Data Science and its extended scope of application in the backdrop of unprecedented growth in global data. I attempted to put related concepts like Big Data, IoT, AI, ML, DL in perspective.

In *[Chapter 2](#c02.xhtml)* on *[Data Science Project Methodologies and Team Processes](#c02.xhtml)*, the focus was on understanding the processes and their importance in building successful software solutions. I discussed similarities and differences between generic software processes and Data Science solution development-specific processes. We then went over some major Data Science processes like KDD, CCC, CRISP-DM, DSLC, and Microsoft TDSP.

In *[Chapter 3](#c03.xhtml)* on *[Business Understanding and its Data Landscape](#c03.xhtml)*, I started with the discussion on the business understanding phase of the Data Science life cycle. We took a closer look at CRISP-DM and TDSP guidelines on activities and deliverables of this phase, and the need of establishing the fitment of the Data Science application to the given business problem. I introduced the hands-on use case of the book related to *credit assessment* based on HMDA public data. We developed artifacts like project charter, scope, team composition, and so on considering TDSP framework for our use case.

In *[Chapter 4](#c04.xhtml)* on *[Acquire, Explore, and Analyze Data](#c04.xhtml)*, we explored options for setting up the development environment to get ready for acquiring data. Considering process frameworks, I discussed the purpose of data exploration, analysis, and expected outcomes from this phase of the life cycle. We also carried out these activities for HMDA use case of the book. I then discussed the key objectives of data understanding which is to validate required data is available and develop requirements of data preparation and feature engineering.

In *[Chapter 5](#c05.xhtml)* on *[Pre-Processing and Preparing Data](#c05.xhtml)*, we built on what was learnt from the data understanding phase regarding data preparation requirements and by referring to the guidelines in the CRISP-DM and TDSP frameworks. I discussed two levels of data pre-processing, one - where we treat and clean the existing data issues like missing data, outliers, mixed scaling, skewness, and two - enriching the cleaned data with designing of new features from existing data. Central objective of the data preparation is to make it ready for model building. Lastly, we implemented data preparation activities for the HMDA use case of the book.

In *[Chapter 6](#c06.xhtml)* on *[Developing a Machine Learning Model](#c06.xhtml)*, I discussed what is a model and its algorithms. We started with the basic question of how to choose an algorithm to build a model for a given business problem. I then explained various metrics for evaluating the performance of a model, and which metrics should be preferred based on the problem type (use case). Then I described the procedure of model development followed by developing the model for the HMDA use case of the book as well as its evaluation.

*[Chapter 7](#c07.xhtml)* on *[Lap Around Azure ML Services](#c07.xhtml)*, was dedicated to understanding and exploring the architecture and capabilities of Azure ML Service. We explored this platform for developing, deploying, operationalizing, and monitoring Data Science solutions. We started with how to sign up for Azure ML Service and then did hands-on learning with reference to the HMDA use case of the book.

*I wish you a good luck on your further journey in exploring and developing Data Science solutions!*

# [Points to remember](#toc.xhtml_s202a)

*   Azure cloud platform provides a range of choices for managing Data Science solution lifecycle from *low-code/no-code* tools to full-blown development using Azure ML SDK.
*   We can use Azure ML SDK or ML Studio to train, register, deploy, test, and retrain the model based on data drift monitoring jobs.
*   DevOps for machine learning (also known as **MLOps)** implements concepts and practices of DevOps to Data Science solutions by creating build and release pipelines.
*   There are several pre-requisites for developing build and release pipelines, these include DevOps project, project repository, Azure subscription, and setting up Azure Service connection.
*   Azure DevOps Release Pipelines can be integrated with a variety of build artifact sources like Azure DevOps Build, Azure Repos, Git Hub, Azure containers, Docker Hub, Jenkins.

# [Multiple choice questions](#toc.xhtml_s203a)

1.  **Azure platform support implementation of these model development lifecycle stages:**
    1.  Data acquisition
    2.  Modeling
    3.  Deployment
    4.  All of the above
2.  **Parent container of Azure Machine Learning resources is:**
    1.  Resource group
    2.  Machine learning workspace
    3.  DevOps project
    4.  None of the above
3.  **Machine learning model development in Azure Cloud can be performed using:**
    1.  Azure ML SDK
    2.  Azure ML Studio UI
    3.  Both (A) and (B)
    4.  None of the above
4.  **DevOps in machine learning is implemented using:**
    1.  Build pipelines
    2.  Release pipelines
    3.  Both (A) and (B)
    4.  None of the above
5.  **Retraining of the model is required for the reason that:**
    1.  Model returns results faster
    2.  Model accuracy stays consistent
    3.  Both (A) and (B)
    4.  None of the above
6.  **Efficient method of model retraining is:**
    1.  Scheduled retraining of the model
    2.  Data drift threshold-based retraining
    3.  Both (A) and (B)
    4.  None of the above
7.  **Artifacts required for deployment of the model are:**
    1.  Produced and published in build pipelines
    2.  Utilized in release pipelines
    3.  Both (A) and (B)
    4.  None of the above
8.  **Training of the model requires:**
    1.  Training data and script
    2.  Compute target
    3.  Training environment dependencies
    4.  All of the above
9.  **Deployment of the model requires:**
    1.  Scoring script and dependencies
    2.  Compute target
    3.  Inferencing and web service configurations
    4.  All of the above
10.  **Compute target for inferencing in production is preferred to be:**
    1.  Azure container instance
    2.  Azure Kubernetes Service
    3.  Both (A) and (B)
    4.  None of the above

# [Answers](#toc.xhtml_s204a)

1.  **D**
2.  **A**
3.  **C**
4.  **C**
5.  **B**
6.  **B**
7.  **C**
8.  **D**
9.  **D**
10.  **B**

# [Questions](#toc.xhtml_s205a)

1.  What services does Azure Cloud offer for Data Science solutioning?
2.  What is MLOps? Explain its benefits.
3.  What are the key requirements for model deployment and utilization?

# [Key terms](#toc.xhtml_s206a)

*   **Azure Pipelines**: Pipelines is a way of organizing the entire flow of coding to operationalization, Azure Pipelines is an offering from Azure Cloud to automate the build and release process along with any workflow needs.
*   **MLOps**: DevOps for machine learning is MLOps.
*   **Compute target**: One or more compute nodes that we use for training and production deployments of the ML models.
*   **Dependencies**: Software and packages are required to be available on the compute node for performing activities like training and inferencing.
*   **Environment configuration**: Environment configuration contains the details of the packages required for performing a specific activity like model training.
*   **Run configuration**: Run configuration ties together environment configuration, training script, and compute target for model training that is submitted to an experiment for execution.
*   **Inferencing configuration**: Inference configuration tie together the environment configuration and scoring script. Deploy configuration define deploying target (ACI, AKS, and so on). Both inference and deploy configurations are needed for model deployment.
*   **Data drift**: It is a change in data patterns over the period of time on which the model was originally trained.

# [Index](#toc.xhtml_ind)

A

accuracy [124](#c06.xhtml_page124)

AdaBoostRegressor [140](#c06.xhtml_page140)

algorithm, for modeling [119](#c06.xhtml_page119)

selecting [120](#c06.xhtml_page120), [121](#c06.xhtml_page121)

algorithms [119](#c06.xhtml_page119)

Anaconda [60](#c04.xhtml_page60)

download link [61](#c04.xhtml_page61)

anomaly detection [48](#c03.xhtml_page48)

application programmer [2](#c01.xhtml_page2)

Area Under Curve (AUC) [125](#c06.xhtml_page125)

Artificial Intelligence (AI) [8](#c01.xhtml_page8)

Automatic Speech Recognition (ASR) [8](#c01.xhtml_page8)

AutoML

in Azure ML Service [157](#c07.xhtml_page157)

ML Studio UI, using [159](#c07.xhtml_page159)-[161](#c07.xhtml_page161)

Python SDK, using [161](#c07.xhtml_page161)-[164](#c07.xhtml_page164)

Azure account

signing up [152](#c07.xhtml_page152)

Azure Application Insight [147](#c07.xhtml_page147)

Azure Container Registry (ACR) [147](#c07.xhtml_page147)

Azure DevOps project [191](#c08.xhtml_page191)

URL [191](#c08.xhtml_page191)

Azure Key Vault [147](#c07.xhtml_page147)

Azure Kubernetes Service (AKS) [148](#c07.xhtml_page148), [211](#c08.xhtml_page211)

Azure ML Designer [158](#c07.xhtml_page158)

Azure ML SDK

for model development lifecycle [173](#c08.xhtml_page173)

Azure ML Service

AutoML [157](#c07.xhtml_page157)

compute [147](#c07.xhtml_page147)

datasets [148](#c07.xhtml_page148), [149](#c07.xhtml_page149)

datastores [148](#c07.xhtml_page148), [149](#c07.xhtml_page149)

deployment [151](#c07.xhtml_page151)

endpoints [151](#c07.xhtml_page151)

environments [149](#c07.xhtml_page149)

experiment [149](#c07.xhtml_page149)

model development with [157](#c07.xhtml_page157), [158](#c07.xhtml_page158)

model registry [151](#c07.xhtml_page151)

models [150](#c07.xhtml_page150), [151](#c07.xhtml_page151)

overview [146](#c07.xhtml_page146)

pipelines [150](#c07.xhtml_page150)

using [152](#c07.xhtml_page152)

working with [153](#c07.xhtml_page153)-[156](#c07.xhtml_page156)

workspace [147](#c07.xhtml_page147)

Azure ML Studio UI

for model development lifecycle [189](#c08.xhtml_page189), [190](#c08.xhtml_page190)

Azure Pipeline for MLOps

developing [191](#c08.xhtml_page191)

Azure Service connection [193](#c08.xhtml_page193)

Azure Subscription [193](#c08.xhtml_page193)

B

bagging method [140](#c06.xhtml_page140)

Big Data [7](#c01.xhtml_page7), [8](#c01.xhtml_page8)

bivariate analysis [82](#c04.xhtml_page82)

boosting method [140](#c06.xhtml_page140)

build pipeline, MLOps

creating [195](#c08.xhtml_page195)-[205](#c08.xhtml_page205)

business data

reliability [48](#c03.xhtml_page48), [49](#c03.xhtml_page49)

validity [48](#c03.xhtml_page48), [49](#c03.xhtml_page49)

business problem types

anomaly detection [48](#c03.xhtml_page48)

classification type problem [47](#c03.xhtml_page47)

clustering type problem [48](#c03.xhtml_page48)

Data Science solutions, for [47](#c03.xhtml_page47), [48](#c03.xhtml_page48)

recommendation problem type [48](#c03.xhtml_page48)

regression type problem [47](#c03.xhtml_page47)

business understanding [42](#c03.xhtml_page42)

CRISP-DM guidelines [42](#c03.xhtml_page42)-[44](#c03.xhtml_page44)

Microsoft TDSP guidelines [44](#c03.xhtml_page44)-[47](#c03.xhtml_page47)

C

categorical variables [83](#c04.xhtml_page83)

CCC Big Data pipeline [24](#c02.xhtml_page24)

phases [25](#c02.xhtml_page25)

classification metrics, model evaluation [122](#c06.xhtml_page122)

accuracy [124](#c06.xhtml_page124)

prediction [123](#c06.xhtml_page123)

classification prediction flow [123](#c06.xhtml_page123)

classification type problem [47](#c03.xhtml_page47)

clustering type problem [48](#c03.xhtml_page48)

compute cluster [148](#c07.xhtml_page148)

compute instance [148](#c07.xhtml_page148)

compute options

managed compute [148](#c07.xhtml_page148)

un-managed compute [148](#c07.xhtml_page148)

Confidence Interval (CI) [70](#c04.xhtml_page70)

confusion matrix [122](#c06.xhtml_page122)

Consumer Financial Protection Bureau (cfpb) [65](#c04.xhtml_page65)

Credit Assessment Corporation (CAC) project [50](#c03.xhtml_page50)

business background [50](#c03.xhtml_page50), [51](#c03.xhtml_page51)

communication plan [54](#c03.xhtml_page54)

evaluation metrics [52](#c03.xhtml_page52)

project plan [52](#c03.xhtml_page52), [53](#c03.xhtml_page53)

project scope [51](#c03.xhtml_page51)

project team [51](#c03.xhtml_page51)

solution architecture [53](#c03.xhtml_page53), [54](#c03.xhtml_page54)

CRISP-DM, for data preparation

data cleaning [100](#c05.xhtml_page100)

data construction [101](#c05.xhtml_page101)

data formatting [101](#c05.xhtml_page101)

data integration [101](#c05.xhtml_page101)

data selection [100](#c05.xhtml_page100)

CRISP-DM, for model development

model assessment [117](#c06.xhtml_page117)

model building [116](#c06.xhtml_page116), [117](#c06.xhtml_page117)

modeling technique selection [116](#c06.xhtml_page116)

CRISP-DM guidelines

for business understanding [42](#c03.xhtml_page42)-[44](#c03.xhtml_page44)

for data acquisition and understanding [61](#c04.xhtml_page61), [62](#c04.xhtml_page62)

for deployment and evaluation [170](#c08.xhtml_page170), [171](#c08.xhtml_page171)

Cross-Industry Standard Process for Data Mining (CRISP-DM) [25](#c02.xhtml_page25)

features [26](#c02.xhtml_page26), [27](#c02.xhtml_page27)

phases [28](#c02.xhtml_page28)

cross-validation [139](#c06.xhtml_page139)

D

data acquisition and sampling [64](#c04.xhtml_page64)

essential considerations [64](#c04.xhtml_page64)

rate spread use case, down-sampling [67](#c04.xhtml_page67)-[72](#c04.xhtml_page72)

use case data, down-sampling [67](#c04.xhtml_page67)

use case data, obtaining [65](#c04.xhtml_page65)-[67](#c04.xhtml_page67)

data acquisition and understanding

CRISP-DM guidelines [61](#c04.xhtml_page61), [62](#c04.xhtml_page62)

guidelines [61](#c04.xhtml_page61)

Microsoft TDSP guidelines [62](#c04.xhtml_page62), [63](#c04.xhtml_page63)

data collection [11](#c01.xhtml_page11)

data dictionary [55](#c03.xhtml_page55)

data drift [188](#c08.xhtml_page188)

Data-Driven Scrum (DDS) [35](#c02.xhtml_page35)

data exploration and visualization [72](#c04.xhtml_page72), [73](#c04.xhtml_page73)

essential considerations [73](#c04.xhtml_page73), [74](#c04.xhtml_page74)

HMDA use case data [74](#c04.xhtml_page74)

Data Mining (DM) [8](#c01.xhtml_page8)

data preparation

CRISP-DM guidelines [100](#c05.xhtml_page100)

guidelines [100](#c05.xhtml_page100)

Microsoft TDSP guidelines [101](#c05.xhtml_page101)

data pre-processing and cleaning [104](#c05.xhtml_page104)-[108](#c05.xhtml_page108)

data pre-processing major tasks

data cleaning [102](#c05.xhtml_page102)

data discretization [103](#c05.xhtml_page103)

data reduction [103](#c05.xhtml_page103)

data transformation [102](#c05.xhtml_page102)

text cleaning [103](#c05.xhtml_page103)

data quality report [92](#c04.xhtml_page92), [93](#c04.xhtml_page93)

data relations (bivariate) [82](#c04.xhtml_page82)

categorical variables [83](#c04.xhtml_page83)-[86](#c04.xhtml_page86)

numerical variables [82](#c04.xhtml_page82), [83](#c04.xhtml_page83)

data relations (multivariate) [86](#c04.xhtml_page86)

conditioned plots [90](#c04.xhtml_page90)-[92](#c04.xhtml_page92)

heatmap of correlation table [88](#c04.xhtml_page88)-[90](#c04.xhtml_page90)

pair-wise scatter plot [86](#c04.xhtml_page86)-[88](#c04.xhtml_page88)

Data Science [2](#c01.xhtml_page2)-[4](#c01.xhtml_page4), [9](#c01.xhtml_page9)

and software engineering [20](#c02.xhtml_page20)

application [5](#c01.xhtml_page5)

ethical aspects [10](#c01.xhtml_page10)-[12](#c01.xhtml_page12)

from process perspective [19](#c02.xhtml_page19)

legal aspects [10](#c01.xhtml_page10)-[12](#c01.xhtml_page12)

processes and methodologies [36](#c02.xhtml_page36)

process frameworks [22](#c02.xhtml_page22)

purpose [3](#c01.xhtml_page3)

security aspects [10](#c01.xhtml_page10)-[12](#c01.xhtml_page12)

unprecedented scope [4](#c01.xhtml_page4), [5](#c01.xhtml_page5)

versus software engineering [21](#c02.xhtml_page21), [22](#c02.xhtml_page22)

Data Science scenarios

educational services [6](#c01.xhtml_page6)

financial sector [6](#c01.xhtml_page6)

governance [6](#c01.xhtml_page6)

health services [5](#c01.xhtml_page5)

intelligent applications [7](#c01.xhtml_page7)

research and analysis [6](#c01.xhtml_page6)

sales and services [6](#c01.xhtml_page6)

Data Science solutions

for business problem types [47](#c03.xhtml_page47), [48](#c03.xhtml_page48)

Data Science Virtual Machine (DSVM) [34](#c02.xhtml_page34)

data sources [54](#c03.xhtml_page54)

decision checkpoint [92](#c04.xhtml_page92), [93](#c04.xhtml_page93)

Deep Learning (DL) [8](#c01.xhtml_page8)

deployment and evaluation

CRISP-DM guidelines [170](#c08.xhtml_page170)

guidelines [170](#c08.xhtml_page170)

Microsoft TDSP guidelines [171](#c08.xhtml_page171)

development environment options [60](#c04.xhtml_page60), [61](#c04.xhtml_page61)

Domino’s Data Science Life Cycle (DSLC) [28](#c02.xhtml_page28)

challenges [28](#c02.xhtml_page28), [29](#c02.xhtml_page29)

factors, contributing to Data Science projects [30](#c02.xhtml_page30)

features [30](#c02.xhtml_page30)

phases [29](#c02.xhtml_page29)

E

Elastic net regression [140](#c06.xhtml_page140)

endpoints, Azure ML Service [151](#c07.xhtml_page151)

IoT module endpoints [152](#c07.xhtml_page152)

web service endpoint [151](#c07.xhtml_page151), [152](#c07.xhtml_page152)

equal-height binning [103](#c05.xhtml_page103)

equal-width binning [103](#c05.xhtml_page103)

experiments, Azure ML Service [149](#c07.xhtml_page149)

run [149](#c07.xhtml_page149)

run configuration [149](#c07.xhtml_page149), [150](#c07.xhtml_page150)

snapshot [150](#c07.xhtml_page150)

F

fair information practice principles (FIPPs) guidelines [13](#c01.xhtml_page13)

False Positive Rate [125](#c06.xhtml_page125)

feature engineering [108](#c05.xhtml_page108), [109](#c05.xhtml_page109)

categories, aggregating [109](#c05.xhtml_page109)

new features, computing [109](#c05.xhtml_page109)

numerical variables, transforming [109](#c05.xhtml_page109)

feature selection [103](#c05.xhtml_page103)

G

General Data Protection Regulation (GDPR) [12](#c01.xhtml_page12)

GradientBoostingRegressor [140](#c06.xhtml_page140)

H

HMDA use case data exploration and visualization [74](#c04.xhtml_page74)-[80](#c04.xhtml_page80)

data distribution [74](#c04.xhtml_page74)

Home Mortgage Disclosure Act (HMDA) [51](#c03.xhtml_page51)

Horizon IT Services (HITS) [50](#c03.xhtml_page50)

I

IDEAR tool [34](#c02.xhtml_page34)

interaction terms [90](#c04.xhtml_page90), [109](#c05.xhtml_page109)

K

Knowledge Discovery in Databases (KDD) [23](#c02.xhtml_page23)

activities [23](#c02.xhtml_page23), [24](#c02.xhtml_page24)

L

L1 regularization [140](#c06.xhtml_page140)

L2 regularization [140](#c06.xhtml_page140)

Lambda (λ) parameter [140](#c06.xhtml_page140)

Lasso regression [140](#c06.xhtml_page140)

left skewed [106](#c05.xhtml_page106)

M

Machine Learning (ML) [8](#c01.xhtml_page8)

Mean Absolute Error (MAE) [127](#c06.xhtml_page127)

Mean Squared Error (MSE) [127](#c06.xhtml_page127)

Median Absolute Error [127](#c06.xhtml_page127)

metrics, for model evaluation

classification metrics [122](#c06.xhtml_page122)-[125](#c06.xhtml_page125)

regression metrics [126](#c06.xhtml_page126)-[128](#c06.xhtml_page128)

Microsoft TDSP, for data preparation [101](#c05.xhtml_page101)

data health screening [102](#c05.xhtml_page102)

data pre-processing [102](#c05.xhtml_page102)

data pre-processing major tasks [102](#c05.xhtml_page102)

feature engineering [103](#c05.xhtml_page103)

Microsoft TDSP, for model development

deliverables [117](#c06.xhtml_page117), [118](#c06.xhtml_page118)

goals [117](#c06.xhtml_page117)

tasks [117](#c06.xhtml_page117)

Microsoft TDSP guidelines

for business understanding [44](#c03.xhtml_page44)-[47](#c03.xhtml_page47)

for data acquisition and understanding [62](#c04.xhtml_page62), [63](#c04.xhtml_page63)

for deployment and evaluation [171](#c08.xhtml_page171)

Microsoft Team Data Science Process (TDSP) [31](#c02.xhtml_page31)

Data Science lifecycle [31](#c02.xhtml_page31), [32](#c02.xhtml_page32)

infrastructure and resources [34](#c02.xhtml_page34)

standardized project structure [33](#c02.xhtml_page33), [34](#c02.xhtml_page34)

tools and utilities [34](#c02.xhtml_page34)

min-max scaling [106](#c05.xhtml_page106)

MLFlow [146](#c07.xhtml_page146)

MLOps [146](#c07.xhtml_page146), [191](#c08.xhtml_page191)

MLOps, with Azure Pipelines

Azure DevOps (ADO) project [191](#c08.xhtml_page191)

Azure DevOps project repository [192](#c08.xhtml_page192)

Azure Service connection [193](#c08.xhtml_page193), [194](#c08.xhtml_page194)

Azure Subscription [193](#c08.xhtml_page193)

build pipeline, creating [195](#c08.xhtml_page195)-[205](#c08.xhtml_page205)

pre-requisites [191](#c08.xhtml_page191)

release pipeline, creating [205](#c08.xhtml_page205)-[211](#c08.xhtml_page211)

model [119](#c06.xhtml_page119)

model development

algorithm, for flow [120](#c06.xhtml_page120)

CRISP-DM guidelines [116](#c06.xhtml_page116)

guidelines [116](#c06.xhtml_page116)

Microsoft TDSP guidelines [117](#c06.xhtml_page117)

procedure [129](#c06.xhtml_page129)-[131](#c06.xhtml_page131)

model development lifecycle, with Azure ML SDK

deployed model, testing/consuming [185](#c08.xhtml_page185)-[188](#c08.xhtml_page188)

model, deploying [181](#c08.xhtml_page181)-[185](#c08.xhtml_page185)

model, registering [180](#c08.xhtml_page180)

model, retraining [188](#c08.xhtml_page188), [189](#c08.xhtml_page189)

model, training [173](#c08.xhtml_page173)-[180](#c08.xhtml_page180)

model development lifecycle, with Azure ML Studio UI [189](#c08.xhtml_page189), [190](#c08.xhtml_page190)

model development procedure, for HMDA use case

algorithm, selecting [131](#c06.xhtml_page131)

modeling scenario [132](#c06.xhtml_page132)-[136](#c06.xhtml_page136)

model tuning [136](#c06.xhtml_page136)

observations [134](#c06.xhtml_page134)

model evaluation

metrics [122](#c06.xhtml_page122)

model lifecycle management [172](#c08.xhtml_page172), [173](#c08.xhtml_page173)

model tuning, for HMDA use case [136](#c06.xhtml_page136), [137](#c06.xhtml_page137)

bagging [140](#c06.xhtml_page140)

boosting [140](#c06.xhtml_page140)

cross-validation [139](#c06.xhtml_page139)

dimensionality reduction [138](#c06.xhtml_page138), [139](#c06.xhtml_page139)

feature selection [137](#c06.xhtml_page137)

regularization [140](#c06.xhtml_page140)

Multiple Correspondence Analysis (MCA) [138](#c06.xhtml_page138)

multivariate analysis [86](#c04.xhtml_page86)

N

Natural Language Processing (NLP) [9](#c01.xhtml_page9)

normalization [106](#c05.xhtml_page106)

null hypothesis [70](#c04.xhtml_page70)

numeric variables [82](#c04.xhtml_page82)

O

observations [85](#c04.xhtml_page85)

P

prediction [123](#c06.xhtml_page123)

Principal Components Analysis (PCA) [138](#c06.xhtml_page138)

process [18](#c02.xhtml_page18)

examples [19](#c02.xhtml_page19)

significance [18](#c02.xhtml_page18)

process frameworks, Data Science [22](#c02.xhtml_page22)

project charter [50](#c03.xhtml_page50)

PyCharm [60](#c04.xhtml_page60)

R

Random Forest algorithm [138](#c06.xhtml_page138)

recommendation problem type [48](#c03.xhtml_page48)

regression metrics, model evaluation [126](#c06.xhtml_page126), [129](#c06.xhtml_page129)

Mean Absolute Error (MAE) [127](#c06.xhtml_page127)

Mean Squared Error (MSE) [127](#c06.xhtml_page127)

Median Absolute Error [127](#c06.xhtml_page127)

Root Mean Squared Error (RMSE) [127](#c06.xhtml_page127)

R squared [127](#c06.xhtml_page127)

regression model evaluation [128](#c06.xhtml_page128)

regression type problem [47](#c03.xhtml_page47)

regularization

L1 regularization [140](#c06.xhtml_page140)

L2 regularization [140](#c06.xhtml_page140)

release pipeline, MLOps

creating [205](#c08.xhtml_page205)-[211](#c08.xhtml_page211)

residual value [126](#c06.xhtml_page126)

returns on the investments (ROI) [63](#c04.xhtml_page63)

Ridge regression [140](#c06.xhtml_page140)

right skewed [106](#c05.xhtml_page106)

ROC Curve [125](#c06.xhtml_page125)

Role-Based Access Control (RBAC) [146](#c07.xhtml_page146)

Root Mean Squared Error (RMSE) [127](#c06.xhtml_page127)

R squared or R² [127](#c06.xhtml_page127)

R squared adjusted or R² adj [128](#c06.xhtml_page128)

run configuration [173](#c08.xhtml_page173)

S

Sample Explore Modify Model Assess (SEMMA) [34](#c02.xhtml_page34), [35](#c02.xhtml_page35)

sampling error [70](#c04.xhtml_page70)

simple random sampling [69](#c04.xhtml_page69), [71](#c04.xhtml_page71)

skewness [75](#c04.xhtml_page75), [106](#c05.xhtml_page106)

SMOGN [107](#c05.xhtml_page107)

SMOTE [107](#c05.xhtml_page107)

Spyder [60](#c04.xhtml_page60)

standardization [106](#c05.xhtml_page106)

stratified random sampling [69](#c04.xhtml_page69), [71](#c04.xhtml_page71)

T

target variable [73](#c04.xhtml_page73)

True Positive Rate [125](#c06.xhtml_page125)

U

univariate analysis [72](#c04.xhtml_page72)

use case [49](#c03.xhtml_page49)

Credit Assessment Corporation (CAC) project [50](#c03.xhtml_page50)

V

variables [67](#c04.xhtml_page67)

Visual Studio [60](#c04.xhtml_page60)

VS code [60](#c04.xhtml_page60)