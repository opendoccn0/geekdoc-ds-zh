![](images/978-3-031-48956-3_CoverFigure.jpg)

Undergraduate Topics in Computer ScienceSeries EditorIan MackieUniversity of Sussex, Brighton, UKAdvisory EditorsSamson AbramskyDepartment of Computer Science, University of Oxford, Oxford, UKChris HankinDepartment of Computing, Imperial College London, London, UKMike HincheyLero—The Irish Software Research Centre, University of Limerick, Limerick, IrelandDexter C. KozenDepartment of Computer Science, Cornell University, Ithaca, NY, USAHanne Riis NielsonDepartment of Applied Mathematics and Computer Science, Technical University of Denmark, Kongens Lyngby, DenmarkSteven S. SkienaDepartment of Computer Science, Stony Brook University, Stony Brook, NY, USAIain StewartDepartment of Computer Science, Durham University, Durham, UKJoseph Migga KizzaEngineering and Computer Science, University of Tennessee at Chattanooga, Chattanooga, TN, USARoy CroleSchool of Computing and Mathematics Sciences, University of Leicester, Leicester, UKElizabeth ScottDepartment of Computer Science, Royal Holloway University of London, Egham, UK

‘Undergraduate Topics in Computer Science’ (UTiCS) delivers high-quality instructional content for undergraduates studying in all areas of computing and information science. From core foundational and theoretical material to final-year topics and applications, UTiCS books take a fresh, concise, and modern approach and are ideal for self-study or for a one- or two-semester course. The texts are authored by established experts in their fields, reviewed by an international advisory board, and contain numerous examples and problems, many of which include fully worked solutions.

The UTiCS concept centers on high-quality, ideally and generally quite concise books in softback format. For advanced undergraduate textbooks that are likely to be longer and more expository, Springer continues to offer the highly regarded *Texts in Computer Science* series, to which we refer potential authors.

Laura IgualDepartament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainSanti SeguíDepartament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainISSN 1863-7310e-ISSN 2197-1781Undergraduate Topics in Computer ScienceISBN 978-3-031-48955-6e-ISBN 978-3-031-48956-3[https://doi.org/10.1007/978-3-031-48956-3](https://doi.org/10.1007/978-3-031-48956-3)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2017, 2024This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Springer imprint is published by the registered company Springer Nature Switzerland AG

The registered company address is: Gewerbestrasse 11, 6330 Cham, Switzerland

*In memory of our colleague and friend,*

*Dr. Lluís Garrido.*

Preface

## Subject Area of the Book

In this era, where a huge amount of information from different fields is gathered and stored, its analysis and the extraction of value have become one of the most attractive tasks for companies and society in general. The design of solutions for the new questions emerged from data has required multidisciplinary teams. Computer scientists, statisticians, mathematicians, biologists, journalists, and sociologists, as well as many others are now working together in order to provide knowledge from data. This new interdisciplinary field is called *data science*. The pipeline of any data science goes through asking the right questions, gathering data, cleaning data, generating hypothesis, making inferences, visualizing data, assessing solutions, etc.

## Organization and Feature of the Book

This book is an introduction to concepts, techniques, and applications in data science. This book focuses on the analysis of data, covering concepts from statistics to machine learning and deep learning; techniques for graph analysis and natural language processing; applications such as recommender systems or sentiment analysis. The book ends with a review of the ethical issues that must be addressed to achieve responsible data science.

All chapters introduce new concepts that are illustrated by practical cases using real data (except the last chapter on responsible data science). Public databases such as Eurostat, different social networks, and MoviLens are used. Specific questions about the data are posed in each chapter. The solutions to these questions are implemented using Python programming language and presented in code boxes properly commented. This allows the reader to learn data science by solving problems which can generalize to other problems.

This book is not intended to cover the whole set of data science methods neither to provide a complete collection of references. Currently, data science is an increasing and evolving field, so readers are encouraged to look for specific methods and references using keywords in the net.

## Target Audiences

This book is addressed to upper-tier undergraduate and beginning graduate students from technical disciplines. Moreover, this book is also addressed to professional audiences following continuous education short courses and to researchers from diverse areas following self-study courses.

Basic skills in computer science, mathematics, and statistics are required. Code programming in Python is of benefit. However, even if the reader is new to Python, this should not be a problem, since acquiring the Python basics is manageable in a short period of time.

## Previous Uses of the Materials

Parts of the presented materials have been used in the postgraduate course of *Data Science and Big Data* from Universitat de Barcelona. All contributing authors are involved in this course.

## Suggested Uses of the Book

This book can be used in any introductory data science course. The problem-based approach adopted to introduce new concepts can be useful for the beginners. The implemented code solutions for different problems are a good set of exercises for the students. Moreover, these codes can serve as a baseline when students face bigger projects.

## Supplemental Resources

This book is accompanied by a set of IPython Notebooks containing all the codes necessary to solve the practical cases of the book. The Notebooks can be found on the following GitHub repository: [https://​github.​com/​DataScienceUB/​introduction-datascience-python-book](https://github.com/DataScienceUB/introduction-datascience-python-book).

## Acknowledgments

We acknowledge all the contributing authors: J. Vitrià, E. Puertas, P. Radeva, O. Pujol, S. Escalera and F. Dantí.

Laura IgualSanti SeguíBarcelona, SpainAuthors and ContributorsAbout the AuthorsDr. Laura Igual

is an Associate Professor at the Department of Mathematics and Computer Science at the Universitat de Barcelona. She received Degree in Mathematics from Universitat de Valencia (Spain) in 2000 and Ph.D. degree from the Universitat Pompeu Fabra (Spain) in 2006\. Her areas of interest include computer vision, medical imaging, machine learning, and data science.

Dr. Santi Seguí

is an Associate Professor at the Department of Mathematics and Computer Science at the Universitat de Barcelona. He has been a Computer Science Engineer by the Universitat Autònoma de Barcelona (Spain) since 2007\. He received his Ph.D. degree from the Universitat de Barcelona (Spain) in 2011\. His areas of interest include computer vision, applied machine learning, and data science.

ContributorsDr. Jordi Vitrià

is a Full Professor at the Department of Mathematics and Computer Science at the Universitat de Barcelona. He received his Ph.D. degree from the Universitat Autònoma de Barcelona in 1990\. Dr. Jordi Vitrià has published more than 100 papers in SCI-indexed journals and has more than 30 years of experience in working on Computer Vision, Machine Learning, Causal Inference, and Artificial Intelligence and their applications to several fields. He is now the leader of the “Data Science Group at Universitat de Barcelona”, a multidisciplinary technology transfer unit that conveys results from scientific and technological research in the market and society in general.

Dr. Eloi Puertas

is an Assistant Professor in the Department of Mathematics and Computer Science at the Universitat de Barcelona. He has been a Computer Science Engineer by the Universitat Autònoma de Barcelona (Spain) since 2002\. He received his Ph.D. degree from the Universitat de Barcelona (Spain) in 2014\. His areas of interest include artificial intelligence, software engineering, and data science.

Dr. Petia Radeva

is a Full Professor at the Universitat de Barcelona. She graduated in Applied Mathematics and Computer Science in 1989 at the University of Sofia, Bulgaria, and received her Ph.D. degree on Computer Vision for Medical Imaging in 1998 from the Universitat Autònoma de Barcelona, Spain. She has been an ICREA Academia Researcher since 2015, head of the Consolidated Research Group “Artificial Intelligence and Biomedical Applications”. Her present research interests are on the development of learning-based approaches for computer vision, deep learning, data-centric data analysis, food data analysis, egocentric vision, and data science.

Dr. Oriol Pujol

is a Full Professor at the Department of Mathematics and Computer Science at the Universitat de Barcelona. He received his Ph.D. degree from the Universitat Autònoma de Barcelona (Spain) in 2004 for his work in machine learning and computer vision. His areas of interest include machine learning, computer vision, and data science.

Dr. Sergio Escalera

is a Full Professor at the Department of Mathematics and Computer Science at the Universitat de Barcelona. He has been a Computer Science Engineer by the Universitat Autònoma de Barcelona (Spain) since 2003\. He received his Ph.D. degree from the Universitat Autònoma de Barcelona (Spain) in 2008\. His research interests include, among others, statistical pattern recognition and visual object recognition, with special interest in behavior analysis from multi-modal data.

Francesc Dantí

is an adjunct professor and system administrator from the Department of Mathematics and Computer Science at the Universitat de Barcelona. He is a computer science engineer by the Universitat Oberta de Catalunya (Spain). His particular areas of interest are HPC and grid computing, parallel computing, and cybersecurity. Francesc Dantí is coauthor of Chap. [2](#431834_2_En_2_Chapter.xhtml).

© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_1](https://doi.org/10.1007/978-3-031-48956-3_1)

# 1. Introduction to Data Science

Laura Igual^([1](#431834_2_En_1_Chapter.xhtml_Aff20) [ ](#431834_2_En_1_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_1_Chapter.xhtml_Aff21) [ ](#431834_2_En_1_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordData science

## 1.1 What Is Data Science?

You have, no doubt, already experienced data science in several forms. When you are looking for information on the web by using a search engine or asking your mobile phone for directions, you are interacting with data science products. Data science has been behind resolving some of our most common daily tasks for several years.

Data science involves the application of scientific methods, algorithms, and systems to extract insights and knowledge from large volumes of data. It encompasses various disciplines such as mathematics, statistics, computer science, and domain expertise to analyze, interpret, and make informed decisions based on data.

Most of the scientific methods that power data science are not new and they have been out there, waiting for applications to be developed, for a long time. Statistics is an old science that stands on the shoulders of eighteenth-century giants such as Pierre Simon Laplace (1749–1827) and Thomas Bayes (1701–1761). Machine learning has made significant progress and can be considered a well-established discipline. While it is relatively younger compared to some other branches of science and technology, machine learning has gained prominence and achieved remarkable advancements in recent years. Computer science changed our lives several decades ago and continues to do so; but it cannot be considered new.

While data science itself encompasses scientific knowledge and methodologies, its novelty and impact on society are indeed rooted in a disruptive change brought about by the evolution of technology, specifically the concept of datification. Datification is the process of rendering into data aspects of the world that have never been quantified before. At the personal level, the list of datified concepts is very long and still growing: business networks, the lists of books we are reading, the films we enjoy, the food we eat, our physical activity, our purchases, our driving behavior, and so on. Even our thoughts are datified when we publish them on our favorite social network. At the business level, companies are datifying semi-structured data that were previously discarded: web activity logs, computer network activity, machinery signals, etc. Nonstructured data, such as written reports, e-mails or voice recordings, are now being stored not only for archive purposes but also to be analyzed.

The rise of datification and the vast availability of data offer significant benefits and opportunities. However, it is crucial to acknowledge and address the potential dangers and challenges that accompany this phenomenon. Some of the concerns include privacy and security risks, data bias and discrimination, lack of transparency and accountability, and the perpetuation of social and economic disparities.

However, datification is not the only ingredient of the data science revolution. The other ingredient is the democratization of data analysis. Large companies such as Google, IBM, or SAS were the only players in this field when data science had no name. At the beginning of the century, the huge computational resources of those companies allowed them to take advantage of datification by using analytical techniques to develop innovative products and even to take decisions about their own business.

Currently, there is a decreasing analytical divide between companies utilizing advanced data analytics and the rest of the world, including both companies and individuals. This trend can be attributed to the widespread adoption of open-source tools. However, it is important to note that generative AI, a field that involves creating AI models capable of generating content such as text, images, or videos, raises concerns about democratization. The access and use of generative AI technologies may not be equally distributed, potentially leading to further disparities and unequal opportunities in the application of this technology.

Data science is commonly defined as a methodology by which actionable insights can be inferred from data. This is a subtle but important difference with respect to previous approaches to data analysis, such as business intelligence or exploratory statistics. Performing data science is a task with an ambitious objective: the production of beliefs informed by data and to be used as the basis of decision-making. In the absence of data, beliefs are uninformed and decisions, in the best of cases, are based on best practices or intuition. The representation of complex environments by rich data opens up the possibility of applying all the scientific knowledge we have regarding how to infer knowledge from data.

In general, data science allows us to adopt four different strategies to explore the world using data:

1.  1.

    *Probing reality*. Data can be gathered by passive or by active methods. In the former case, statistical and machine learning methods can be used to answer associative questions in stable environments. In the latter case, data represents the response of the world to our actions. Analysis of those responses can be extremely valuable when it comes to taking decisions about our subsequent actions. Recently, the inclusion of causality in the data science toolbox has significantly improved the understanding and decision-making abilities of data scientists. Causality enables us to identify and comprehend the cause-and-effect relationships between variables, going beyond mere observation of correlations.

2.  2.

    *Pattern discovery*. Divide and conquer is an old heuristic used to solve complex problems; but it is not always easy to decide how to apply this common sense to problems. Datified problems can be analyzed automatically to discover useful patterns and natural clusters that can greatly simplify their solutions. The use of this technique to profile users is a critical ingredient today in such important fields as health or media recommenders.

3.  3.

    *Predicting future events*. Since the early days of statistics, one of the most important scientific questions has been how to build robust data models that are capable of predicting future data samples. Predictive analytics allows decisions to be taken in response to future events; not only reactively. Of course, it is not possible to predict the future in any environment and there will always be unpredictable events, but the identification of predictable events represents valuable knowledge. For example, predictive analytics can be used to optimize the tasks planned for retail store staff during the following week, by analyzing data such as weather, historic sales, traffic conditions, etc.

4.  4.

    *Understanding human perception*. Scientific understanding of some cognitive abilities, such as natural language processing, computer vision, and speech processing, is indeed crucial for data science because a significant portion of stored data is only available in human-readable formats. Many datasets contain unstructured or semi-structured data, including text, images, and audio. Natural language processing, computer vision, and speech processing techniques enable data scientists to extract meaningful information from these data types.

## 1.2 About This Book

Data science is definitely a cool and trendy discipline that routinely appears in the headlines of very important newspapers and on TV stations. Data scientists are presented in those forums as a scarce and expensive resource. As a result of this situation, data science can be perceived as a complex and scary discipline that is only accessible to a reduced set of geniuses working for major companies. The main purpose of this book is to demystify data science by describing a set of tools and techniques that allows a person with basic skills in computer science, mathematics, and statistics to perform the tasks commonly associated with data science.

To this end, this book has been written under the following assumptions:

*   Data science is a complex, multifaceted field that can be approached from several points of view: ethics, methodology, business models, how to deal with big data, data engineering, data governance, etc. Each point of view deserves a long and interesting discussion, but the approach adopted in this book focuses on analytical techniques, because such techniques constitute the core toolbox of every data scientist and because they are the key ingredient in predicting future events, discovering useful patterns, and probing the world.

*   You have some experience with Python programming. For this reason, we do not offer an introduction to the language. But even if you are new to Python, this should not be a problem. Before reading this book you should start with any online Python course. Mastering Python is not easy, but acquiring the basics is a manageable task for anyone in a short period of time.

*   Data science is about evidence-based storytelling and this kind of process requires appropriate tools. The Python data science toolbox is one, not the only, of the most developed environments for doing data science. You can easily install all you need by using Anaconda^([¹](#fn1)): a free product that includes a programming language (Python), an interactive environment to develop and present data science projects (Jupyter notebooks), and most of the toolboxes necessary to perform data analysis.

*   Learning by doing is the best approach to learn data science. For this reason all the code examples and data in this book are available to download at [https://​github.​com/​DataScienceUB/​introduction-datascience-python-book](https://github.com/DataScienceUB/introduction-datascience-python-book).

*   Data science deals with solving real-world problems. So all the chapters in the book include and discuss practical cases using real data.

This book includes three different kinds of chapters. The first kind is about Python extensions. Python was originally designed to have a minimum number of data objects (int, float, string, etc.); but when dealing with data, it is necessary to extend the native set to more complex objects such as (numpy) numerical arrays or (pandas) data frames. The second kind of chapter includes techniques and modules to perform statistical analysis and machine learning. Finally, there are some chapters that describe several applications of data science, such as building recommenders or sentiment analysis. The composition of these chapters was chosen to offer a panoramic view of the data science field, but we encourage the reader to delve deeper into these topics and to explore those topics that have not been covered: big data analytics and more advanced mathematical and statistical methods (e.g., Bayesian statistics).

Acknowledgements

This chapter was writen by Jordi Vitrià.

Footnotes[1](#431834_2_En_1_Chapter.xhtml_Fn1_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_2](https://doi.org/10.1007/978-3-031-48956-3_2)

# 2. Data Science Tools

Eloi Puertas^([1](#431834_2_En_2_Chapter.xhtml_Aff20) [ ](#431834_2_En_2_Chapter.xhtml_ContactOfAuthor3))(1)Dept. of Mathematics and Computer Science, University of Barcelona, Gran Via de les Corts Catalanes, 585, 08007 Barcelona, SpainEloi PuertasEmail: [epuertas@ub.edu](mailto:epuertas@ub.edu)

## 2.1 Introduction

In this chapter, first we introduce some of the cornerstone tools that data scientists use. The toolbox of any data scientist, as for any kind of programmer, is an essential ingredient for success and enhanced performance. Choosing the right tools can save a lot of time and thereby allow us to focus on data analysis.

The most basic tool to decide on is which programming language we will use. Many people use only one programming language in their entire life: the first and only one they learn. For many, learning a new language is an enormous task that, if at all possible, should be undertaken only once. The problem is that some languages are intended for developing high-performance or production code, such as C, C++, or Java, while others are more focused on prototyping code, among these the best known are the so-called scripting languages: Ruby, Perl, and Python. So, depending on the first language you learned, certain tasks will, at the very least, be rather tedious. The main problem of being stuck with a single language is that many basic tools simply will not be available in it, and eventually you will have either to reimplement them or to create a bridge to use some other language just for a specific task.

In conclusion, you either have to be ready to change to the best language for each task and then glue the results together, or choose a very flexible language with a rich ecosystem (e.g., third-party open-source libraries). In this book we have selected Python as the programming language.

## 2.2 Why Python?

Python^([²](#fn2)) is a mature programming language but it also has excellent properties for newbie programmers, making it ideal for people who have never programmed before. Some of the most remarkable of those properties are easy to read code, suppression of non-mandatory delimiters, dynamic typing, and dynamic memory usage. Python is an interpreted language, so the code is executed immediately in the Python console without needing the compilation step to machine language. Besides the Python console (which comes included with any Python installation) you can find other interactive consoles, such as IPython,^([³](#fn3)) which give you a richer environment in which to execute your Python code.

Currently, Python is one of the most flexible programming languages. One of its main characteristics that makes it so flexible is that it can be seen as a multiparadigm language. This is especially useful for people who already know how to program with other languages, as they can rapidly start programming with Python in the same way. For example, Java programmers will feel comfortable using Python as it supports the object-oriented paradigm, or C programmers could mix Python and C code using *cython*. Furthermore, for anyone who is used to programming in functional languages such as Haskell or Lisp, Python also has basic statements for functional programming in its own core library.

In summary, in this book, we have decided to use Python language because it is a mature language programming, easy for the newbies, and can be used as a specific platform for data scientists, thanks to its large ecosystem of scientific libraries and its high and vibrant community. Furthermore, a lot of documentation and courses about python already exist. Besides, Python is one of the languages that modern AI programming assisting tools, like copilot(^([⁴](#fn4))), best supports. Other popular alternatives to Python for data scientists are R and MATLAB/Octave.

## 2.3 Fundamental Python Libraries for Data Scientists

The Python community is one of the most active programming communities with a huge number of developed toolboxes. The most popular basic Python toolboxes for data scientists are NumPy, SciPy, Pandas, Matplotlib, and Scikit-Learn.

**Numeric and Scientific Computation: NumPy, SciPy and Matplotlib**

*NumPy*^([⁵](#fn5)) is the cornerstone toolbox for scientific computing with Python. NumPy provides, among other things, support for multidimensional arrays with basic operations on them and useful linear algebra functions. Many toolboxes use the NumPy array representations as an efficient basic data structure. Meanwhile, *SciPy* provides a collection of numerical algorithms and domain-specific toolboxes, including signal processing, optimization, statistics, and much more. Another core toolbox is the plotting library *Matplotlib*. This toolbox has many tools for data visualization.

**Machine Learning in Python: Scikit-Learn, TensorFlow, Keras, and PyTorch**

Scikit-learn^([⁶](#fn6)) is a machine learning library built from NumPy, SciPy, and Matplotlib. Scikit-learn offers simple and efficient tools for common tasks in data analysis such as classification, regression, clustering, dimensionality reduction, model selection, and preprocessing. For deep learning tasks other specific libraries exists, such TensorFlow,^([⁷](#fn7)) one of the first open-source deep learning frameworks and used in many applications, Keras,^([⁸](#fn8)) a high-level neural network application programming interface or PyTorch,^([⁹](#fn9)) another deep learning framework more flexible than the others.

**Python Data Analysis Library: Pandas**

*Pandas*^([^(10)](#fn10)) provides high-performance data structures and data analysis tools. The key feature of Pandas is a fast and efficient DataFrame object for data manipulation with integrated indexing. The DataFrame structure can be seen as a spreadsheet which offers very flexible ways of working with it. You can easily transform any dataset in the way you want, by reshaping it and adding or removing columns or rows. It also provides high-performance functions for aggregating, merging, and joining datasets. Pandas also has tools for importing and exporting data from different formats: comma-separated value (CSV), text files, Microsoft Excel, SQL databases, and the fast HDF5 format. In many situations, the data you have in such formats will not be complete or totally structured. For such cases, Pandas offers handling of missing data and intelligent data alignment. Furthermore, Pandas provides a convenient Matplotlib interface.

## 2.4 Datascience Ecosystem Installation

Before we can get started on solving our own data-oriented problems, we will need to set up our programming environment. The first question we need to answer concerns Python language itself. Python is evolving continuously and it is important to be updated to the last version. Once we have installed the last Python version, the next thing to decide is whether we want to install the data scientist Python ecosystem in our local system, or to use it directly from the cloud. For newbies, the second option is recommended.

However, if a standalone installation is chosen, the Anaconda Python distribution^([^(11)](#fn11)) is then a good option. The Anaconda distribution provides integration of all the Python toolboxes and applications needed for data scientists into a single directory without mixing it with other Python toolboxes installed on the machine. It contains, of course, the core toolboxes and applications such as NumPy, Pandas, SciPy, Matplotlib, Scikit-learn, IPython, Spyder, etc., but also more specific tools for other related tasks such as data visualization, code optimization, and big data processing.

## 2.5 Integrated Development Environments (IDE)

For any programmer, and by extension, for any data scientist, the integrated development environment (IDE) is an essential tool. IDEs are designed to maximize programmer productivity. Thus, over the years this software has evolved in order to make the coding task less complicated. Choosing the right IDE for each person is crucial and, unfortunately, there is no “one-size-fits-all” programming environment. The best solution is to try the most popular IDEs among the community and keep whichever fits better in each case.

In general, the basic pieces of any IDE are three: the editor, the compiler (or interpreter), and the debugger. Some IDEs can be used in multiple programming languages, provided by language-specific plugins, such as Netbeans,^([^(12)](#fn12)) Eclipse^([^(13)](#fn13)) or Visual Studio Code.^([^(14)](#fn14)) Others are only specific for one language or even a specific programming task. In the case of Python, there are a large number of specific IDEs: PyCharm,^([^(15)](#fn15)) WingIDE,^([^(16)](#fn16)) Spyder.^([^(17)](#fn17),[^(18)](#fn18))

**Web Integrated Development Environment (WIDE): Jupyter**

With the advent of web applications, a new generation of IDEs for interactive languages such as Python has been developed. Starting in the academia and e-learning communities, web-based IDEs were developed considering how not only your code but also all your environment and executions can be stored in a server.

Nowadays, such sessions are called notebooks and they are not only used in classrooms but also used to show results in presentations or on business dashboards. The recent spread of such notebooks is mainly due to IPython. Since December 2011, IPython has been issued as a browser version of its interactive console, called IPython notebook, which shows the Python execution results very clearly and concisely by means of cells. Cells can contain content other than code. For example, markdown (a wiki text language) cells can be added to introduce algorithms and text. It is also possible to insert Matplotlib graphics to illustrate examples or even web pages. Recently, some scientific journals have started to accept notebooks in order to show experimental results, complete with their code and data sources. In this way, experiments can become completely and absolutely replicable.

Since the project has grown so much, IPython notebook has been separated from IPython software and now it has become a part of a larger project: Jupyter^([^(19)](#fn19)) Jupyter (for Julia, Python and R) aims to reuse the same WIDE for all these interpreted languages and not just Python. All old IPython notebooks are automatically imported to the new version when they are opened with the Jupyter platform; but once they are converted to the new version, they cannot be used again in old IPython notebook versions.

Nowadays, Jupyter notebooks are supported by major cloud computing providers. For example, Google released Colaboratory also known as Colab.^([^(20)](#fn20)) With Colab you can open any Jupyter notebook from your Google Drive and execute it in the remote Google servers. It is possible to use it for free, even free GPU instances are available. However, paid plans exist if more powerful machines are needed. In this book, all the examples shown use Jupyter notebook style.

## 2.6 Useful Resources for Data Scientists

Besides libraries and frameworks, there are other resources that can be very useful for data scientists in their everyday tasks:

*   Data Sources: Access to high-quality data is crucial. Relevant data sets can be found in research data repositories, open data databases like governmental data portals or private companies API’s (Application Programming Interface) to access to their data. Websites like Zenodo,^([^(21)](#fn21)) Eurostat,^([^(22)](#fn22)) and academic data repositories such UCI^([^(23)](#fn23)) data sets are excellent starting points.

*   Version Control Systems: Tools like Git^([^(24)](#fn24)) and platforms like Github^([^(25)](#fn25)) are crucial for source code version control and collaboration on data science projects. Not only code version control is needed, also data scientist needs to version control experiments, results, data and even models. For this purpose, data and experiment version control tools exist such as DVC.^([^(26)](#fn26))

*   Online Courses and Tutorials: Websites like Coursera, edX, and Udacity offer courses on data science topics, including machine learning, data analysis, and more.

*   GitHub Repositories: GitHub hosts numerous open-source data science projects and repositories where you can find code, datasets, and useful resources.

*   Data Science Competitions: Platforms like Kaggle host data science competitions where you can practice your skills, learn from others, and even win prizes.

## 2.7 Get Started with Python and Pandas

Throughout this book, we will come across many practical examples. In this chapter, we will see a very basic example to help get started with a data science ecosystem from scratch. To execute our examples, we will use Jupyter notebook, although any other console or IDE can be used.

**The Jupyter Notebook Environment**

Once we have set up our programming environment, we can start by launching the Jupyter notebook platform. We can start the Jupyter notebook platform by clicking on the Jupyter Notebook icon installed by Anaconda in the start menu or on the desktop.

The browser will immediately be launched displaying the Jupyter notebook homepage, whose URL is **https://localhost:8888/tree**. Note that a special port is used; by default it is 8888\. As can be seen in Fig. [2.1](#431834_2_En_2_Chapter.xhtml_Fig1), this initial page displays a tree view of a directory. The root directory is the current user directory. If you prefer to use some cloud computing provider like Google Colab, just log into the Jupyter notebook service and start using it right away.

Now, to start a new notebook, we only need to press the ![](images/431834_2_En_2_Chapter/431834_2_En_2_Figa_HTML.gif)A bar graph with a decreasing trend from left to right indicates the total values for countries. Denmark on the left has the highest value, while Slovakia on the right has the lowest.  button at the top on the right of the home page.![](images/431834_2_En_2_Chapter/431834_2_En_2_Fig1_HTML.png)

A screenshot of a webpage titled Jupyter contains three tabs labeled files, running, and clusters. The files tab is selected. The text below reads select items to perform actions on them. The folder name reads Pandas Book dot i p y n b.

Fig. 2.1

IPython notebook home page, displaying a home tree directory

As can be seen in Fig. [2.2](#431834_2_En_2_Chapter.xhtml_Fig2), a blank notebook is created called Untitled. First of all, we are going to change the name of the notebook to something more appropriate. To do this, just click on the notebook name and rename it: DataScience-GetStartedExample.![](images/431834_2_En_2_Chapter/431834_2_En_2_Fig2_HTML.png)

A screenshot of a webpage titled Jupyter contains 7 tabs labeled file, edit, view, insert, cell, kernel, and help. The content on the left reads, in, left square bracket, right square bracket, colon. An empty text field is on the right.

Fig. 2.2

An empty new notebook

Let us begin by importing those toolboxes that we will need for our program. In the first cell we put the code to import the *Pandas* library as pd. This is for convenience; every time we need to use some functionality from the Pandas library, we will write pd instead of pandas. We will also import the two core libraries mentioned above: the numPy library as np and the matplotlib library as plt.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figb_HTML.png)

Three input lines of a code read as follows. Line 1, import pandas as p d. Line 2, import numpy as n p. Line 3, import matplot lib dot p y plot as p l t.

To execute just one cell, we press the button or click on ![](images/431834_2_En_2_Chapter/431834_2_En_2_Figc_HTML.gif)Two keys are labeled cell and run.  or press the keys ![](images/431834_2_En_2_Chapter/431834_2_En_2_Figd_HTML.gif)Two keys labeled control and enter have a plus sign at the center. . While execution is underway, the header of the cell shows the ***** mark:![](images/431834_2_En_2_Chapter/431834_2_En_2_Fige_HTML.png)

Three lines of a code for input star read as follows. Line 1, import pandas as p d. Line 2, import numpy as n p. Line 3, import matplot library dot p y plot as p l t.

While a cell is being executed, no other cell can be executed. If you try to execute another cell, its execution will not start until the first cell has finished its execution.

Once the execution is finished, the header of the cell will be replaced by the next number of execution. Since this will be the first cell executed, the number shown will be 1\. If the process of importing the libraries is correct, no output cell is produced.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figf_HTML.png)

Three lines of a code for input cell 1 read as follows. Line 1, import pandas as p d. Line 2, import numpy as n p. Line 3, import matplot library dot p y plot as p l t.

For simplicity, other chapters in this book will avoid writing these imports.

**The DataFrame Data Structure**

The key data structure in Pandas is the DataFrame object. A DataFrame is basically a tabular data structure, with rows and columns. Rows have a specific index to access them, which can be any name or value. In Pandas, the columns are called Series, a special type of data, which in essence consists of a list of several values, where each value has an index. Therefore, the DataFrame data structure can be seen as a spreadsheet, but it is much more flexible. To understand how it works, let us see how to create a DataFrame from a common Python dictionary of lists. First, we will create a new cell by clicking ![](images/431834_2_En_2_Chapter/431834_2_En_2_Figg_HTML.gif)Two keys are labeled insert and insert cell below.  or pressing the keys ![](images/431834_2_En_2_Chapter/431834_2_En_2_Figh_HTML.gif)Three keys indicate control +M plus B. . Then, we write in the following code:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figi_HTML.png)

A multi-line code for input cell 13 includes the data with years from 2010 to 2012, teams with F C Barcelona, R Madrid, and Valencia C F, and a data frame with columns = year, team, wins, draws, and losses. It also indicates the horizontal array of wins, draws, and losses.

In this example, we use the pandas DataFrame object constructor with a dictionary of lists as argument. The value of each entry in the dictionary is the name of the column, and the lists are their values.

The DataFrame columns can be arranged at construction time by entering a keyword columns with a list of the names of the columns ordered as we want. If the column keyword is not present in the constructor, the columns will be arranged in alphabetical order. Now, if we execute this cell, the result will be a table like this:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figj_HTML.png)

A table of output cell 2 has 5 columns and 9 rows. The column headers are year, team, wins, draws, and losses. The rows are numbered from 0 to 8 from top to bottom. The year ranges from 2010 to 2012\. The teams are F C Barcelona, R Madrid, and Valencia C F. F C Barcelona indicates more wins.

where each entry in the dictionary is a column. The index of each row is created automatically taking the position of its elements inside the entry lists, starting from 0\. Although it is very easy to create DataFrames from scratch, most of the time what we will need to do is import chunks of data into a DataFrame structure, and we will see how to do this in later examples.

Apart from DataFrame data structure creation, Panda offers a lot of functions to manipulate them. Among other things, it offers us functions for aggregation, manipulation, and transformation of the data. In the following sections, we will introduce some of these functions.

**Open Government Data Analysis Example Using Pandas**

To illustrate how we can use Pandas in a simple real problem, we will start doing some basic analysis of government data. For the sake of transparency, data produced by government entities must be open, meaning that they can be freely used, reused, and distributed by anyone. An example of this is the Eurostat, which is the home of European Commission data. Eurostat’s main role is to process and publish comparable statistical information at the European level. The data in Eurostat are provided by each member state and it is free to reuse them, for both noncommercial and commercial purposes (with some minor exceptions).

Since the amount of data in the Eurostat database is huge, in our first study we are only going to focus on data relative to indicators of educational funding by the member states. Thus, the first thing to do is to retrieve such data from Eurostat. Since open data have to be delivered in a plain text format, CSV (or any other delimiter-separated value) formats are commonly used to store tabular data. In a delimiter-separated value file, each line is a data record and each record consists of one or more fields, separated by the delimiter character (usually a comma). Therefore, the data we will use can be found already processed at book’s Github repository as educ_figdp_1_Data.csv file.

**Reading**

Let us start reading the data we downloaded. First of all, we have to create a new notebook called Open Government Data Analysis and open it. Then, after ensuring that the educ_figdp_1_Data.csv file is stored in the same directory as our notebook directory, we will write the following code to read and show the content:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figk_HTML.png)

A code of input cell 1 reads e d u = p d dot read underscore c s v, left parenthesis, files, c h 0 2, e d u c underscore f i g d p underscore 1 underscore data dot c s v, n a values = colon, use cols = time, geo, value, right parenthesis. Line 2 reads e d u.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figl_HTML.png)

A table of output cell 1 has 3 columns and 384 rows. The column headers are time, G E O, and value. The rows are numbered from 0 to 383. The time column indicates the years from 2000 to 2011\. The value ranges between 5 and 7\. It displays 4 rows at the top and 2 rows at the bottom, separated by an ellipsis.

The way to read CSV (or any other separated value, providing the separator character) files in Pandas is by calling the read_csv method. Besides the name of the file, we add the na_values key argument to this method along with the character that represents “non available data” in the file. Normally, CSV files have a header with the names of the columns. If this is the case, we can use the usecols parameter to select which columns in the file will be used.

In this case, the DataFrame resulting from reading our data is stored in edu. The output of the execution shows that the edu DataFrame size is 384 rows ![$$\times $$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq1.png) 3 columns. Since the DataFrame is too large to be fully displayed, three dots appear in the middle of each column.

Beside this, Pandas also has functions for reading files with formats such as Excel, HDF5, tabulated files, or even the content from the clipboard (read_excel(), read_hdf(), read_table(), read_clipboard()). Whichever function we use, the result of reading a file is stored as a DataFrame structure.

To see how the data looks, we can use the head() method, which shows just the first five rows. If we use a number as an argument to this method, this will be the number of rows that will be listed:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figm_HTML.png)

A line of code for input cell 2 reads e d u dot head, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Fign_HTML.png)

A table of output cell 2 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered from 0 to 4\. The time ranges from 2000 to 2004\. G E O indicates the European Union. The values are N a N, N a N, 5, 5.03, and 4.95.

Similarly, the tail() method returns the last five rows by default.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figo_HTML.png)

A line of code for input cell 3 reads e d u dot tail, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figp_HTML.png)

A table of output cell 3 has 4 columns and 5 rows. The first column has numbers from 379 to 383\. The years in the second column range from 2007 to 2011\. All entries in the third column read Finland. The values in the last column are 5.9, 6.1, 6.81, 6.85, and 6.76\. The first row is highlighted.

If we want to know the names of the columns or the names of the indexes, we can use the DataFrame attributes columns and index respectively. The names of the columns or indexes can be changed by assigning a new list of the same length to these attributes. The values of any DataFrame can be retrieved as a Python array by calling its values attribute.

If we just want quick statistical information on all the numeric columns in a DataFrame, we can use the function describe(). The result shows the count, the mean, the standard deviation, the minimum and maximum, and the percentiles, by default, the 25th, 50th, and 75th, for all the values in each column or series.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figq_HTML.png)

A line of code for input cell 4 reads e d u dot describe, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figr_HTML.png)

A table of output cell 4 has 2 columns and 8 rows. The column headers are time and value. The row headers are count, mean, standard, minimum, 25%, 50%, 75%, and maximum. The data below reads name = value and d type = float 64.

**Selecting Data**

If we want to select a subset of data from a DataFrame, it is necessary to indicate this subset using square brackets ([ ]) after the DataFrame. The subset can be specified in several ways. If we want to select only one column from a DataFrame, we only need to put its name between the square brackets. The result will be a Series data structure, not a DataFrame, because only one column is retrieved.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figs_HTML.png)

A line of code for input cell 5 reads e d u, left square bracket, single quote, value, single quote, right square bracket.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figt_HTML.png)

A table of output cell 5 has 2 columns and 9 rows. The first column has numbers from 0 to 4, ellipsis, and 380 to 383\. The values in the second column are N a N, N a N, 5, 5.03, 4.95, ellipsis, 6.1, 6.81, 6.85, and 6.76\. The data below reads name = value and d type = float 64.

If we want to select a subset of rows from a DataFrame, we can do so by indicating a range of rows separated by a colon (:) inside the square brackets. This is commonly known as a *slice* of rows:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figu_HTML.png)

A line of code for input cell 6 reads e d u, left square bracket, 10 colon 14, right square bracket.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figv_HTML.png)

A table of output cell 6 has 3 columns and 4 rows. The column headers are time, G E O, and value. The rows are numbered from 10 to 13\. The time indicates 2010, 2011, 2000, and 2001\. G E O indicates the European Union. The values are 5.41, 5.25, 4.91, and 4.99.

This instruction returns the slice of rows from the 10th to the 13th position. Note that the slice does not use the index labels as references, but the position. In this case, the labels of the rows simply coincide with the position of the rows.

If we want to select a subset of columns and rows using the labels as our references instead of the positions, we can use loc indexing:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figw_HTML.png)

A line of code for input cell 7 reads e d u dot l o c, left parenthesis, 90 colon 94, left square bracket, time, G E O, double right square brackets. Time and G E O are enclosed within single quotes.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figx_HTML.png)

A table of output cell 7 has 2 columns and 5 rows. The rows are numbered from 90 to 94\. The time ranges from 2006 to 2010\. The entries of G E O read Belgium.

This returns all the rows between the indexes specified in the slice before the comma, and the columns specified as a list after the comma. In this case, loc references the index labels, which means that loc does not return the 90th to 94th rows, but it returns all the rows between the row labeled 90 and the row labeled 94; thus if the index 100 is placed between the rows labeled as 90 and 94, this row would also be returned.

**Filtering Data**

Another way to select a subset of data is by applying Boolean indexing. This indexing is commonly known as a *filter*. For instance, if we want to filter those values less than or equal to 6.5, we can do it like this:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figy_HTML.png)

A line of code for input cell 8 reads e d u, left square bracket, e d u, left square bracket, single quote, value, single quote, right square bracket, greater than 6.5, right square bracket dot tail, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figz_HTML.png)

A table of output cell 8 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered 218, 281, 94, 93, and 95\. The years are 2002, 2005, 2010, 2009, and 2011\. The countries are Cyprus, Malta, and Belgium. The values are 6.6, 6.58, 6.58, 6.57, and 6.55.

Boolean indexing uses the result of a Boolean operation over the data, returning a mask with True or False for each row. The rows marked True in the mask will be selected. In the previous example, the Boolean operation edu[’Value’] > 6.5 produces a Boolean mask. When an element in the “Value” column is greater than 6.5, the corresponding value in the mask is set to True, otherwise it is set to False. Then, when this mask is applied as an index in edu[edu[’Value’] > 6.5], the result is a filtered DataFrame containing only rows with values higher than 6.5\. Of course, any of the usual Boolean operators can be used for filtering: < (less than), ![$$&lt;=$$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq2.png) (less than or equal to), > (greater than), ![$$&gt;=$$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq3.png) (greater than or equal to), ![$$=$$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq4.png) (equal to), and ![$$!=$$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq5.png)(not equal to).

**Filtering Missing Values**

Pandas uses the special value NaN (not a number) to represent missing values. In Python, NaN is a special floating-point value returned by certain operations when one of their results ends in an undefined value. A subtle feature of NaN values is that two NaN are never equal. Because of this, the only safe way to tell whether a value is missing in a DataFrame is by using the isnull() function. Indeed, this function can be used to filter rows with missing values:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figaa_HTML.png)

A line of code for input cell 9 reads e d u, left square bracket, e d u, left square bracket, double quotes, value, double quotes, right square bracket, dot is null, left parenthesis, right parenthesis, right square bracket, dot head, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figab_HTML.png)

A table of output cell 9 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered 0, 1, 36, 37, and 48. The years are 2000 and 2001\. G E O indicates the European Union and Euro area. The values are labeled N a N.

**Manipulating Data**

Once we know how to select the desired data, the next thing we need to know is how to manipulate data. One of the most straightforward things we can do is to operate with columns or rows using aggregation functions. Table [2.1](#431834_2_En_2_Chapter.xhtml_Tab1) shows a list of the most common aggregation functions. The result of all these functions applied to a row or column is always a number. Meanwhile, if a function is applied to a DataFrame or a selection of rows and columns, then you can specify if the function should be applied to the rows for each column (setting the axis=0 keyword on the invocation of the function), or it should be applied on the columns for each row (setting the axis=1 keyword on the invocation of the function).Table 2.1

List of most common aggregation functions

| **Function** | **Description** |
| --- | --- |
| count() | Number of non-null observations |
| sum() | Sum of values |
| mean() | Mean of values |
| median() | Arithmetic median of values |
| min() | Minimum |
| max() | Maximum |
| prod() | Product of values |
| std() | Unbiased standard deviation |
| var() | Unbiased variance |

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figac_HTML.png)

A line of code for input cell 10 reads e d u dot maximum, left parenthesis, axis = 0, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figad_HTML.png)

Four lines of data in output cell 10 read as follows. Line 1, time = 2011\. Line 2, G E O = Spain. Line 3, value = 8.81\. Line 4, d type = object.

Note that these are functions specific to Pandas, not the generic Python functions. There are differences in their implementation. In Python, NaN values propagate through all operations without raising an exception. In contrast, Pandas operations exclude NaN values representing missing data. For example, the pandas max function excludes NaN values, thus they are interpreted as missing values, while the standard Python max function will take the mathematical interpretation of NaN and return it as the maximum:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figae_HTML.png)

Two lines of a code for input cell 11 prints the maximum values of Pandas max function and Python max function.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figaf_HTML.png)

Two lines of output cell 11 read as follows. Line 1, Pandas max function = 8.81\. Line 2, Python max function = nan.

Beside these aggregation functions, we can apply operations over all the values in rows, columns or a selection of both. The rule of thumb is that an operation between columns means that it is applied to each row in that column and an operation between rows means that it is applied to each column in that row. For example we can apply any binary arithmetical operation (+, –, *, /) to an entire row:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figag_HTML.png)

Two lines of code for input cell 12 read as follows. Line 1, s = e d u, left square bracket, double quotes, value, double quotes, right square bracket, over 100\. Line 2, s dot head, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figah_HTML.png)

Five lines of output cell 12 read as follows. 0, N a N. 1, N a N. 2, 0.05\. 3, 0.0503\. 4, 0.0495\. The data below indicates name = value and d type = float 64.

However, we can apply any function to a DataFrame or Series just setting its name as argument of the apply method. For example, in the following code, we apply the sqrt function from the NumPy library to perform the square root of each value in the Value column.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figai_HTML.png)

Two lines of a code for input cell 13 read as follows. Line 1, s = e d u, left square bracket, double quotes, value, double quotes, right square bracket, dot apply, left parenthesis, n p dot s q r t, right parenthesis. Line 2, s dot head, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figaj_HTML.png)

Five lines of output cell 13 read as follows. 0, N a N. 1, N a N. 2, 2.236068\. 3, 2.242766\. 4, 2.22486\. The data below indicates name = value and d type = float 64.

If we need to design a specific function to apply it, we can write an in-line function, commonly known as a ![$$\lambda $$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq6.png)-function. A ![$$\lambda $$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq7.png)-function is a function without a name. It is only necessary to specify the parameters it receives, between the lambda keyword and the colon (:). In the next example, only one parameter is needed, which will be the value of each element in the Value column. The value the function returns will be the square of that value.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figak_HTML.png)

Two lines of code for input cell 14 read as follows. Line 1, s = e d u, left square bracket, double quotes, value, double quotes, right square bracket, dot apply, left parenthesis, lambda d colon d double star 2, right parenthesis. Line 2, s dot head, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figal_HTML.png)

Five lines of output cell 14 read as follows. 0, N a N. 1, N a N. 2, 25\. 3, 25.3009\. 4, 24.5025\. The data below indicates name = value and d type = float 64.

Another basic manipulation operation is to set new values in our DataFrame. This can be done directly using the assign operator (=) over a DataFrame. For example, to add a new column to a DataFrame, we can assign a Series to a selection of a column that does not exist. This will produce a new column in the DataFrame after all the others. You must be aware that if a column with the same name already exists, the previous values will be overwritten. In the following example, we assign the Series that results from dividing the Value column by the maximum value in the same column to a new column named ValueNorm.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figam_HTML.png)

Two lines of code for input cell 15 reads as follows. Line 1, e d u, left square bracket, single quote, value norm, single quote, right square bracket = e d u of value, over e d u of value dot max, left parenthesis, right parenthesis. Line 2, e d u dot tail, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figan_HTML.png)

A table of output cell 15 has 4 columns and 5 rows. The column headers are time, G E O, value, and value norm. The rows are numbered from 379 to 383\. The time ranges from 2007 to 2011\. G E O indicates Finland. The values are 5.9, 6.1, 6.81, 6.85, and 6.76.

Now, if we want to remove this column from the DataFrame, we can use the drop function; this removes the indicated rows if axis=0, or the indicated columns if axis=1. In Pandas, all the functions that change the contents of a DataFrame, such as the drop function, will normally return a copy of the modified data, instead of overwriting the DataFrame. Therefore, the original DataFrame is kept. If you do not want to keep the old values, you can set the keyword inplace to True. By default, this keyword is set to False, meaning that a copy of the data is returned.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figao_HTML.png)

Two lines of code for input cell 16 reads as follows. Line 1, e d u dot drop, left parenthesis, single quote, value norm, single quote, axis = 1, in place = True, right parenthesis. Line 2, e d u dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figap_HTML.png)

A table of output cell 16 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered from 0 to 4\. G E O indicates the European Union. The values are N a N, N a N, 5, 5.03, and 4.95.

Instead, if what we want to do is to insert a new row at the bottom of the DataFrame, we can use the Pandas concat function. This function receives as argument two data frames, and returns a new data frame with the contents of both. To add the new row at the bottom, we set the index to the maximum value of the index of the original DataFrame plus one.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figaq_HTML.png)

Two lines of code of input cell 17 include a data frame with time = 2000, value = 5, G E O = a, and index = maximum of e d u dot index + 1.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figar_HTML.png)

A table of output cell 17 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered from 380 to 384\. The time ranges from 2008 to 2011 and 2000\. G E O indicates Finland and a. The values are 6.1, 6.81, 6.85, 6.76, and 5.

Finally, if we want to remove this row, we need to use the drop function again. Now we have to set the axis to 0, and specify the index of the row we want to remove. Since we want to remove the last row, we can use the max function over the indexes to determine which row is.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figas_HTML.png)

Two lines of code for input cell 18 read as follows. Line 1, e d u dot drop, left parenthesis, maximum of e d u dot index, axis = 0, in place = True, right parenthesis. Line 2, e d u dot tail, left parenthesis, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figat_HTML.png)

A table of output cell 18 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered from 379 to 383\. The years range from 2007 to 2011\. G E O indicates Finland. The values are 5.9, 6.1, 6.81, 6.85, and 6.76.

To remove NaN values, instead of the generic drop function, we can use the specific dropna() function. If we want to erase any row that contains an NaN value, we have to set the how keyword to any. To restrict it to a subset of columns, we can specify it using the subset keyword.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figau_HTML.png)

Two lines of code for input cell 19 read as follows. Line 1, e d u drop = e d u dot drop n a, left parenthesis, how = any, subset = value, right parenthesis. Line 2, e d u drop dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figav_HTML.png)

A table of output cell 19 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered from 2 to 6. The years range from 2002 to 2006\. G E O indicates the European Union. The values are 5, 5.03, 4.95, 4.92, and 4.91.

If, instead of removing the rows containing NaN, we want to fill them with another value, then we can use the fillna() method, specifying which value has to be used. If we want to fill only some specific columns, we have to set as argument to the fillna() function a dictionary with the name of the columns as the key and which character to be used for filling as the value.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figaw_HTML.png)

Two lines of code for input cell 20 read as follows. Line 1, e d u filled = e d u dot fill n a, left parenthesis, value = left curly bracket, value colon 0, right curly bracket, right parenthesis. Line 2, e d u filled dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figax_HTML.png)

A table of output cell 20 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered from 0 to 4. The years range from 2000 to 2004\. G E O indicates the European Union. The values are 0, 0, 5, 4.95, and 4.95.

**Sorting**

Another important functionality we will need when inspecting our data is to sort by columns. We can sort a DataFrame using any column, using the sort function. If we want to see the first five rows of data sorted in descending order (i.e., from the largest to the smallest values) and using the Value column, then we just need to do this:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figay_HTML.png)

Two lines of code for input cell 21 read as follows. Line 1, e d u dot sort values, left parenthesis, by = value, ascending = False, in place = True, right parenthesis. Line 2, e d u dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figaz_HTML.png)

A table of output cell 21 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered 130, 131, 129, 121, and 122\. The years are 2010, 2011, 2009, 2001, and 2002\. G E O indicates Denmark. The values are 8.81, 8.75, 8.74, 8.44, and 8.44.

Note that the inplace keyword means that the DataFrame will be overwritten, and hence no new DataFrame is returned. If instead of ascending = False we use ascending = True, the values are sorted in ascending order (i.e., from the smallest to the largest values).

If we want to return to the original order, we can sort by an index using the sort_index function and specifying axis=0:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figba_HTML.png)

Two lines of code for input cell 22 read as follows. Line 1, e d u dot sort index, left parenthesis, axis = 0, ascending = True, in place = True, right parenthesis. Line 2, e d u dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbb_HTML.png)

A table of output cell 22 has 3 columns and 5 rows. The column headers are time, G E O, and value. The rows are numbered from 0 to 4. The years range from 2000 to 2004\. G E O indicates the European Union. The values are N a N, N a N, 5, 5.03, and 4.95.

**Grouping Data**

Another very useful way to inspect data is to group it according to some criteria. For instance, in our example it would be nice to group all the data by country, regardless of the year. Pandas has the groupby function that allows us to do exactly this. The value returned by this function is a special grouped DataFrame. To have a proper DataFrame as a result, it is necessary to apply an aggregation function. Thus, this function will be applied to all the values in the same group.

For example, in our case, if we want a DataFrame showing the mean of the values for each country over all the years, we can obtain it by grouping according to country and using the mean function as the aggregation method for each group. The result would be a DataFrame with countries as indexes and the mean values as the column:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbc_HTML.png)

Two lines of code for input cell 23 read as follows. Line 1, group = e d u, double left square bracket, G E O, value, double right square bracket, dot group by G E O dot mean, left and right parentheses. Line 2, group dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbd_HTML.png)

A table of output cell 23 has 2 columns and 5 rows. The column headers are G E O and value. The row-wise entries are as follows. Row 1. Austria, 5.618333\. 2\. Belgium, 6.189091\. 3\. Bulgaria, 4.093333\. 4. Cyprus, 7.023333\. 5\. Czech Republic, 4.16833.

**Rearranging Data**

Up until now, our indexes have been just a numeration of rows without much meaning. We can transform the arrangement of our data, redistributing the indexes and columns for better manipulation of our data, which normally leads to better performance. We can rearrange our data using the pivot_table function. Here, we can specify which columns will be the new indexes, the new values, and the new columns.

For example, imagine that we want to transform our DataFrame to a spreadsheet-like structure with the country names as the index, while the columns will be the years starting from 2006 and the values will be the previous Value column. To do this, first we need to filter out the data and then pivot it in this way:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbe_HTML.png)

Three lines of code for input cell 24 includes the filtered data with time greater than 2005, a pivot table with filtered data, values = value, index = G E O, and columns = time. Line 3 reads p i v e d u dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbf_HTML.png)

A table of output cell 24 has 7 columns and 5 rows. The column headers are time, 2006, 2007, 2008, 2009, 2010, and 2011\. The G E O indicates Austria, Belgium, Bulgaria, Cyprus, and Czech Republic.

Now we can use the new index to select specific rows by label, using the ix operator:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbg_HTML.png)

A line of code for input cell 25 reads p i v e d u dot i x, double left square brackets, Spain, Portugal, right square bracket, left square bracket, 2006, 2011, double right square brackets.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbh_HTML.png)

A table of output cell 25 has 3 columns and 2 rows. The column headers are time, 2006, and 2011\. The G E O indicates Spain and Portugal. The values of Spain are 4.26 and 4.82\. The values of Portugal are 5.07 and 5.27

Pivot also offers the option of providing an argument aggr_function that allows us to perform an aggregation function between the values if there is more than one value for the given row and column after the transformation. As usual, you can design any custom function you want, just giving its name or using a ![$$\lambda $$](images/431834_2_En_2_Chapter/431834_2_En_2_Chapter_TeX_IEq8.png)-function.

**Ranking Data**

Another useful visualization feature is to rank data. For example, we would like to know how each country is ranked by year. To see this, we will use the pandas rank function. But first, we need to clean up our previous pivoted table a bit so that it only has real countries with real data. To do this, first we drop the Euro area entries and shorten the Germany name entry, using the rename function and then we drop all the rows containing any NaN, using the dropna function.

Now we can perform the ranking using the rank function. Note here that the parameter ascending=False makes the ranking go from the highest values to the lowest values. The Pandas rank function supports different tie-breaking methods, specified with the method parameter. In our case, we use the first method, in which ranks are assigned in the order they appear in the array, avoiding gaps between ranking.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbi_HTML.png)

Four lines of code for input cell 26 includes p i v e d u = p i v e d u dot drop for 3 Euro area and 3 European union. Line 2 reads p i v e d u = p i v e d u dot rename, index = Germany until 1990 former territory of the F R G colon Germany. Line 4 indicates ascending = False and method = first.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbj_HTML.png)

A table of output cell 26 has 7 columns and 6 rows. The column headers are time and 2006 to 2011\. The G E O indicates Austria, Belgium, Bulgaria, Cyprus, and the Czech Republic.

If we want to make a global ranking taking into account all the years, we can sum up all the columns and rank the result. Then we can sort the resulting values to retrieve the top five countries for the last 6 years, in this way:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbk_HTML.png)

Two lines of code for input cell 27 read as follows. Line 1, total sum = p i v e d u dot sum, axis = 1\. Line 2, total sum dot rank, left parenthesis, ascending = False, method=dense, right parenthesis, dot sort values, left and right parentheses, dot head, left and right parentheses.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbl_HTML.png)

Five lines of output cell 27 read as follows. Denmark, 1\. Cyprus, 2. Finland, 3\. Malta, 4\. Belgium, 5\. The data below indicates d type = float 64.

Notice that the method keyword argument in the in the rank function specifies how items that compare equals receive ranking. In the case of dense, items that compare equals receive the same ranking number, and the next not equal item receives the immediately following ranking number.

**Plotting**

Pandas DataFrames and Series can be plotted using the plot function, which uses the library for graphics Matplotlib. For example, if we want to plot the accumulated values for each country over the last 6 years, we can take the Series obtained in the previous example and plot it directly by calling the plot function as shown in the next cell:![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbm_HTML.png)

Two lines of code for input cell 28 read as follows. Line 1, total sum = p i v e d u dot sum, axis = 1, dot sort values, ascending = False. Line 2, total sum dot plot, left parenthesis, kind = bar, style = b, alpha = 0.4, title = Total Values for Country, right parenthesis.

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbn_HTML.png)

A bar graph of output cell 28 indicates the total values for 22 countries. It has a decreasing trend from left to right. Denmark has the highest value of 50, while Slovakia has the lowest value of 23\. The values are approximate.

Note that if we want the bars ordered from the highest to the lowest value, we need to sort the values in the Series first. The parameter kind used in the plot function defines which kind of graphic will be used. In our case, a bar graph. The parameter style refers to the style properties of the graphic, in our case, the color of bars is set to b (blue). The alpha channel can be modified adding a keyword parameter alpha with a percentage, producing a more translucent plot. Finally, using the title keyword the name of the graphic can be set.

It is also possible to plot a DataFrame directly. In this case, each column is treated as a separated Series. For example, instead of printing the accumulated value over the years, we can plot the value for each year.![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbo_HTML.png)

Three lines of code for input cell 29 read as follows. Line 1, my colors = b, r, g, y, m, c. Line 2, a x = p i v e d u dot plot, kind = bar h, stacked = True, color = my colors. Line 3, a x dot legend, left parenthesis, location = center left and b box to anchor, (1, 0.5).

![](images/431834_2_En_2_Chapter/431834_2_En_2_Figbp_HTML.png)

A horizontal stacked bar graph of output cell 29 indicates the values of 22 countries in G E O. Each bar represents the years from 2006 to 2011 from left to right. Denmark has the highest value, while Slovakia has the lowest.

In this case, we have used a horizontal bar graph (kind=’barh’) stacking all the years in the same country bar. This can be done by setting the parameter stacked to True. The number of default colors in a plot is only 5, thus if you have more than 5 Series to show, you need to specify more colors or otherwise the same set of colors will be used again. We can set a new set of colors using the keyword color with a list of colors. Basic colors have a single-character code assigned to each, for example, “b” is for blue, “r” for red, “g” for green, “y” for yellow, “m” for magenta, and “c” for cyan. When several Series are shown in a plot, a legend is created for identifying each one. The name for each Series is the name of the column in the DataFrame. By default, the legend goes inside the plot area. If we want to change this, we can use the legend function of the axis object (this is the object returned when the plot function is called). By using the loc keyword, we can set the relative position of the legend with respect to the plot. It can be a combination of right or left and upper, lower, or center. With bbox_to_anchor we can set an absolute position with respect to the plot, allowing us to put the legend outside the graph.

## 2.8 Conclusions

This chapter has been a brief introduction to the most essential elements of a programming environment for data scientists. The tutorial followed in this chapter is just a simple introduction to Pandas library. For more advanced uses, refer to the library documentation.^([^(27)](#fn27))

Acknowledgements

This chapter was writen by Eloi Puertas and Francesc Dantí.

Footnotes[1](#431834_2_En_2_Chapter.xhtml_Fn1_source)[2](#431834_2_En_2_Chapter.xhtml_Fn2_source)[3](#431834_2_En_2_Chapter.xhtml_Fn3_source)[4](#431834_2_En_2_Chapter.xhtml_Fn4_source)[5](#431834_2_En_2_Chapter.xhtml_Fn5_source)[6](#431834_2_En_2_Chapter.xhtml_Fn6_source)[7](#431834_2_En_2_Chapter.xhtml_Fn7_source)[8](#431834_2_En_2_Chapter.xhtml_Fn8_source)[9](#431834_2_En_2_Chapter.xhtml_Fn9_source)[10](#431834_2_En_2_Chapter.xhtml_Fn10_source)[11](#431834_2_En_2_Chapter.xhtml_Fn11_source)[12](#431834_2_En_2_Chapter.xhtml_Fn12_source)[13](#431834_2_En_2_Chapter.xhtml_Fn13_source)[14](#431834_2_En_2_Chapter.xhtml_Fn14_source)[15](#431834_2_En_2_Chapter.xhtml_Fn15_source)[16](#431834_2_En_2_Chapter.xhtml_Fn16_source)[17](#431834_2_En_2_Chapter.xhtml_Fn17_source)[18](#431834_2_En_2_Chapter.xhtml_Fn18_source)[19](#431834_2_En_2_Chapter.xhtml_Fn19_source)[20](#431834_2_En_2_Chapter.xhtml_Fn20_source)[21](#431834_2_En_2_Chapter.xhtml_Fn21_source)[22](#431834_2_En_2_Chapter.xhtml_Fn22_source)[23](#431834_2_En_2_Chapter.xhtml_Fn23_source)[24](#431834_2_En_2_Chapter.xhtml_Fn24_source)[25](#431834_2_En_2_Chapter.xhtml_Fn25_source)[26](#431834_2_En_2_Chapter.xhtml_Fn26_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_3](https://doi.org/10.1007/978-3-031-48956-3_3)

# 3. Descriptive Statistics

Laura Igual^([1](#431834_2_En_3_Chapter.xhtml_Aff20) [ ](#431834_2_En_3_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_3_Chapter.xhtml_Aff21) [ ](#431834_2_En_3_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)

## 3.1 Introduction

Descriptive statistics helps to simplify large amounts of data in a sensible way. In contrast to inferential statistics, which will be introduced in a later chapter, in descriptive statistics we do not draw conclusions beyond the data we are analyzing; neither do we reach any conclusions regarding hypotheses we may make. We do not try to infer characteristics of the “population” (see below) of the data, but claim to present quantitative descriptions of it in a manageable form. It is simply a way to describe the data.

Statistics, and in particular descriptive statistics, is based on two main concepts:

*   a *population* is a collection of objects, items (“units”) about which information is sought;

*   a *sample* is a part of the population that is observed.

Descriptive statistics applies the concepts, measures, and terms that are used to describe the basic features of the samples in a study. These procedures are essential to provide summaries about the samples as an approximation of the population. Together with simple graphics, they form the basis of every quantitative analysis of data. In order to describe the sample data and to be able to infer any conclusion, we should go through several steps:

1.  1.

    *Data preparation*: Given a specific example, we need to prepare the data for generating statistically valid descriptions.

2.  2.

    *Descriptive statistics*: This generates different statistics to describe and summarize the data concisely and evaluate different ways to visualize them.

## 3.2 Data Preparation

One of the first tasks when analyzing data is to collect and prepare the data in a format appropriate for analysis of the samples. The most common steps for data preparation involve the following operations.

1.  1.

    *Obtaining the data:* Data can be read directly from a file or they might be obtained by scraping the web.

2.  2.

    *Parsing the data:* The right parsing procedure depends on what format the data are in: plain text, fixed columns, CSV, XML, HTML, etc.

3.  3.

    *Cleaning the data:* Survey responses and other data files are almost always incomplete. Sometimes, there are multiple codes for things such as, not asked, did not know, and declined to answer. And there are almost always errors. A simple strategy is to remove or ignore incomplete records.

4.  4.

    *Building data structures:* Once you read the data, it is necessary to store them in a data structure that lends itself to the analysis we are interested in. If the data fit into the memory, building a data structure is usually the way to go. If not, usually a database is built, which is an out-of-memory data structure. Most databases provide a mapping from keys to values, so they serve as dictionaries.

### 3.2.1 The Adult Example

Let us consider a public database called the “Adult” dataset, hosted on the UCI’s Machine Learning Repository.^([^(28)](#fn28)) It contains approximately 32,000 observations concerning different financial parameters related to the US population: age, sex, marital (marital status of the individual), country, income (Boolean variable: whether the person makes more than $50,000 per annum), education (the highest level of education achieved by the individual), occupation, capital gain, etc.

We will show that we can explore the data by asking questions like: “Are men more likely to become high-income professionals than women, i.e., to receive an income of over $50,000 per annum?”

First, let us read the data:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figa_HTML.png)

A Python code input opens a file, defines an integer, and uses functions like for, if, len, else, and return.

Checking the data, we obtain:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figb_HTML.png)

A code segment is as follows. In left bracket 2 right bracket colon print left parenthesis data left bracket 1 ratio 2 right bracket right parenthesis.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figc_HTML.png)

A Python code output displays an array with numerical values and strings representing attributes such as age, employment type, education level, marital status, occupation, relationship status, race, gender, capital gain slash loss values, and native country.

One of the easiest ways to manage data in Python is by using the DataFrame structure, defined in the *Pandas* library, which is a two-dimensional, size-mutable, potentially heterogeneous tabular data structure with labeled axes:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figd_HTML.png)

A Python code input imports pandas library, defines data frame, and defines columns as strings representing attributes such as age, employment type, education level, marital status, occupation, relationship status, race, gender, capital gain slash loss values, and native country.

The command shape gives exactly the number of data samples (in rows, in this case) and features (in columns):![](images/431834_2_En_3_Chapter/431834_2_En_3_Fige_HTML.png)

A code segment is as follows. In left bracket 4 right bracket colon d f dot shape.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figf_HTML.png)

A code segment is as follows. Out left bracket 4 right bracket colon left parenthesis 32561 comma 15 right parenthesis.

Thus, we can see that our dataset contains 32,561 data records with 15 features each. Let us count the number of items per country:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figg_HTML.png)

A Python code segment is as follows. In left bracket 5 right bracket colon. Counts = d f dot group by left parenthesis single quote country single quote right parenthesis dot size left parenthesis right parenthesis. Prints left parenthesis counts dot head left parenthesis right parenthesis right parenthesis.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figh_HTML.png)

A Python code output is as follows. Out left bracket 5 right bracket colon. Country. Question mark 583\. Cambodia 19\. Canada 121\. China 75. Columbia 59.

The first row shows the number of samples with unknown country, followed by the number of samples corresponding to the firsts countries in the dataset.

Let us split people according to their gender into two groups: men and women.![](images/431834_2_En_3_Chapter/431834_2_En_3_Figi_HTML.png)

A Python code input is as follows. In left bracket 6 right bracket colon. M l = d f left bracket left parenthesis d f dot sex = single quote male single quote right parenthesis right bracket.

If we focus on high-income professionals separated by sex, we can do:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figj_HTML.png)

A Python code snippet creates three variables, m l, f m, and f m l which filter a data frame based on gender and income, creating subsets for males with income over 50 thousand, all females, and females with income over 50 thousand.

## 3.3 Exploratory Data Analysis

The data that come from performing a particular measurement on all the subjects in a sample represent our observations for a single characteristic like country, age, education, etc. These measurements and categories represent a *sample distribution* of the variable, which in turn approximately represents the *population distribution* of the variable. One of the main goals of exploratory data analysis is to visualize and summarize the sample distribution, thereby allowing us to make tentative assumptions about the population distribution.

### 3.3.1 Summarizing the Data

The data in general can be categorical or quantitative. For categorical data, a simple tabulation of the frequency of each category is the best non-graphical exploration for data analysis. For example, we can ask ourselves what is the proportion of high-income professionals in our database:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figk_HTML.png)

A Python code input to print the rate of people with high income, the rate of men with high income, and the rate of women with high income.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figl_HTML.png)

A Python code output is as follows. The rate of people with high income is colon 24%. The rate of men with high income is colon 30%. The rate of women with high income is colon 10%.

Given a quantitative variable, exploratory data analysis is a way to make preliminary assessments about the population distribution of the variable using the data of the observed samples. The characteristics of the population distribution of a quantitative variable are its *mean*, *deviation*, *histograms*, *outliers*, etc. Our observed data represent just a finite set of samples of an often infinite number of possible samples. The characteristics of our randomly observed samples are interesting only to the degree that they represent the population of the data they came from.

#### 3.3.1.1 Mean

One of the first measurements we use to have a look at the data is to obtain *sample statistics* from the data, such as the sample mean [[1](#431834_2_En_3_Chapter.xhtml_CR1)]. Given a sample of *n* values, ![$$\{x_i\}, \;, i=1,\ldots ,n$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq1.png), the *mean*, ![$$\mu $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq2.png), is the sum of the values divided by the number of values,^([^(29)](#fn29)) in other words:![$$\begin{aligned} \mu =\frac{1}{n} \sum _{i=1}^n {x_i}. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ1.png)(3.1)The terms mean and *average* are often used interchangeably. In fact, the main distinction between them is that the mean of a sample is the summary statistic computed by Eq. ([3.1](#431834_2_En_3_Chapter.xhtml_Equ1)), while an average is not strictly defined and could be one of many summary statistics that can be chosen to describe the central tendency of a sample.In our case, we can consider what the average age of men and women samples in our dataset would be in terms of their mean:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figm_HTML.png)

A Python code input to print the average of men, the average age of women, the average age of high-income men, and the average age of high-income women.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Fign_HTML.png)

A Python code output is as follows. The average age of men is colon 39.4335474989\. The average age of women is colon 36.8582304336\. The average age of high-income men is colon 44.6257880516\. The average age of high-income women is colon 42.1255301103.

This difference in the sample means can be considered initial evidence that there are differences between men and women with high income!

*Comment:* Later, we will work with both concepts: the population mean and the sample mean. We should not confuse them! The first is the mean of samples taken from the population; the second, the mean of the whole population.

#### 3.3.1.2 Sample Variance

The mean is not usually a sufficient descriptor of the data. We can go further by knowing two numbers: mean and *variance*. The variance ![$$\sigma ^2$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq8.png) describes the spread of the data and it is defined as follows:![$$\begin{aligned} \sigma ^2=\frac{1}{n} \sum _i (x_i - \mu )^2\. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ2.png)(3.2)The term ![$$(x_i - \mu )$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq9.png) is called the *deviation* from the mean, so the variance is the mean squared deviation. The square root of the variance, ![$$\sigma $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq10.png), is called the *standard deviation*. We consider the standard deviation, because the variance is hard to interpret (e.g., if the units are grams, the variance is in grams squared).Let us compute the mean and the variance of hours per week men and women in our dataset work:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figo_HTML.png)

A Python code input to print the statistics of age for men and statistics of age for men with variables like m l and f m.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figp_HTML.png)

A Python code output is as follows. Out left bracket 10 right bracket colon. Statistics of age for men colon mu colon 39.4335474989 var colon 178.773751745 s t d colon 13.3706301925\. Statistics of age for women colon mu colon 36.8582304336 var colon 196.383706395 s t d colon 14.0136970994.

We can see that the mean number of hours worked per week by women is significantly lesser than that worked by men, but with much higher variance and standard deviation.

#### 3.3.1.3 Sample Median

The mean of the samples is a good descriptor, but it has an important drawback: what will happen if in the sample set there is an error with a value very different from the rest? For example, considering hours worked per week, it would normally be in a range between 20 and 80; but what would happen if by mistake there was a value of 1000? An item of data that is significantly different from the rest of the data is called an *outlier*. In this case, the mean, ![$$\mu $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq11.png), will be drastically changed towards the outlier. One solution to this drawback is offered by the statistical *median*, ![$$\mu _{12}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq12.png), which is an order statistic giving the middle value of a sample. In this case, all the values are ordered by their magnitude and the median is defined as the value that is in the middle of the ordered list. Hence, it is a value that is much more robust in the face of outliers.

Let us see, the median age of working men and women in our dataset and the median age of high-income men and women:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figq_HTML.png)

A Python code input to print the median age per man and woman and median age per man and woman with high income with variables like m l, f m, m l underscore median, f m underscore median.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figr_HTML.png)

A Python code output is as follows. Median age per men and women colon 38.0 35.0\. Median age per men and women with high-income colon 44.0 41.0.

As expected, the median age of high-income people is higher than the whole set of working people, although the difference between men and women in both sets is the same.

#### 3.3.1.4 Quantiles and Percentiles

Sometimes we are interested in observing how sample data are distributed in general. In this case, we can order the samples ![$$\{x_i\}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq13.png), then find the ![$$x_p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq14.png) so that it divides the data into two parts, where:

*   a fraction *p* of the data values is less than or equal to ![$$x_p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq15.png) and

*   the remaining fraction ![$$(1-p)$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq16.png) is greater than ![$$x_p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq17.png).

That value, ![$$x_p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq18.png), is the *p*th quantile, or the ![$$100\times p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq19.png)th percentile. For example, a 5-number summary is defined by the values ![$$x_{min},Q_1,Q_2,Q_3,x_{max}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq20.png), where ![$$Q_1$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq21.png) is the ![$$25\times p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq22.png)th percentile, ![$$Q_2$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq23.png) is the ![$$50\times p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq24.png)th percentile and ![$$Q_3$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq25.png) is the ![$$75\times p$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq26.png)th percentile.

### 3.3.2 Data Distributions

Summarizing data by just looking at their mean, median, and variance can be dangerous: very different data can be described by the same statistics. The best thing to do is to validate the data by inspecting them. We can have a look at the data distribution, which describes how often each value appears (i.e., what is its frequency).

The most common representation of a distribution is a *histogram*, which is a graph that shows the frequency of each value. Let us show the age of working men and women separately.![](images/431834_2_En_3_Chapter/431834_2_En_3_Figs_HTML.png)

A Python code input is as follows. In left bracket 12 right bracket colon. M l underscore age = m l left bracket single quote age single quote right bracket. M l underscore age dot hist left parenthesis hist type = single quote step filled single quote comma bins = 20 right parenthesis.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig1_HTML.png)

Left. A histogram of male samples versus age plots the following values. (20, 1250), (30, 2300), (50, 1250), (70, 250), (90, 50). Right. A histogram of female samples versus age plots the following values. (20, 2500), (30, 1700), (50, 1200), (70, 200), (90, 25). Values are estimated.

Fig. 3.1

Histogram of the age of working men (left) and women (right)

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figt_HTML.png)

A Python code input reads as follows. In left bracket 13 right bracket colon. F m underscore age = f m left bracket single quote age single quote right bracket. F m underscore age dot hist left parenthesis hist type = single quote step filled single quote comma bins = 10 right parenthesis.

The output can be seen in Fig. [3.1](#431834_2_En_3_Chapter.xhtml_Fig1). If we want to compare the histograms, we can plot them overlapping in the same graphic as follows:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figu_HTML.png)

A Python code input imports the Seaborn library and creates two histograms with step filled hist type and an alpha value of 0.5.

The output can be seen in Fig. [3.2](#431834_2_En_3_Chapter.xhtml_Fig2) (left). Note that we are visualizing the absolute values of the number of people in our dataset according to their age (the abscissa of the histogram). As a side effect, we can see that there are many more men in these conditions than women.![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig2_HTML.png)

Left. A histogram of samples versus age plots a right-skewed distribution for the age of working men and a decreasing trend for the age of working women. Right. A histogram of P M F versus age plots overlapping values with mostly a right-skewed distribution.

Fig. 3.2

Histogram of the age of working men (in ochre) and women (in violet) (left). Histogram of the age of working men (in ochre), women (in blue) and their intersection (in violet) after samples normalization (right)

We can normalize the frequencies of the histogram by dividing/normalizing by *n*, the number of samples. The normalized histogram is called the *Probability Mass Function* (PMF).![](images/431834_2_En_3_Chapter/431834_2_En_3_Figv_HTML.png)

A Python code input for plotting histograms using the hist function with setting the number of bins to 20 and 10\. The parameters include density, hist type, alpha, and desaturation.

This outputs Fig. [3.2](#431834_2_En_3_Chapter.xhtml_Fig2) (right), where we can observe a comparable range of individuals (men and women).

The *Cumulative Distribution Function* (CDF), or just distribution function, describes the probability that a real-valued random variable *X* with a given probability distribution will be found to have a value less than or equal to *x*. Let us show the CDF of age distribution for both men and women.![](images/431834_2_En_3_Chapter/431834_2_En_3_Figw_HTML.png)

A Python code input creates two histograms with step-filled hist type and an alpha value of 0.5.

The output can be seen in Fig. [3.3](#431834_2_En_3_Chapter.xhtml_Fig3), which illustrates the CDF of the age distributions for both men and women.![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig3_HTML.png)

A graph of C D F versus age plots the following estimated values. Male, (15, 0.07), (40, 0.61), (55, 0.89), (60, 0.9). Female, (15, 0.1), (40, 0.68), (55, 0.9), (80, 1.0), and (90, 0.0).

Fig. 3.3

The CDF of the age of working male (in blue) and female (in red) samples

### 3.3.3 Outlier Treatment

As mentioned before, outliers are data samples with a value that is far from the central tendency. Different rules can be defined to detect outliers, as follows:

*   Computing samples that are far from the median.

*   Computing samples whose values exceed the mean by 2 or 3 standard deviations.

For example, in our case, we are interested in the age statistics of men versus women with high incomes and we can see that in our dataset, the minimum age is 17 years and the maximum is 90 years. We can consider that some of these samples are due to errors or are not representable. Applying the domain knowledge, we focus on the median age (37, in our case) up to 72 and down to 22 years old, and we consider the rest as outliers.![](images/431834_2_En_3_Chapter/431834_2_En_3_Figx_HTML.png)

A Python code input to calculate the index, age, and income of males and females.

We can check how the mean and the median changed once the data were cleaned:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figy_HTML.png)

A Python code input for printing men and women statistics includes mean, median, s t d, minimum, and maximum ages.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figz_HTML.png)

A Python code output is as follows. Men statistics colon mean: 44.3179821239, s t d colon 10.0197498572, median colon 44.0, min colon 19, max colon 72\. Women statistics colon mean colon 41.877028181, s t d colon 10.0364418073, median colon 41.0, min colon 19, max colon 72.

Let us visualize how many outliers are removed from the whole data by:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figaa_HTML.png)

A Python code snippet uses the mat plot lib library to create two plots based on income conditions. The plots are differentiated by varying levels of opacity.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig4_HTML.png)

A graph of age versus samples plots two jagged lines representing different data sets. The cleaned data shows a general upward trend with some fluctuations, while the outliers have more prominent peaks.

Fig. 3.4

The red shows the cleaned data without the considered outliers (in blue)

Figure [3.4](#431834_2_En_3_Chapter.xhtml_Fig4) shows the outliers in blue and the rest of the data in red. Visually, we can confirm that we removed mainly outliers from the dataset.

Next we can see that by removing the outliers, the difference between the populations (men and women) actually decreased. In our case, there were more outliers in men than women. If the difference in the mean values before removing the outliers is 2.5, after removing them it slightly decreased to 2.44:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figab_HTML.png)

A Python code input to print the mean difference with outliers and the mean difference without outliers.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figac_HTML.png)

A Python code output is as follows. Out left bracket 20 right bracket colon the mean difference with outliers is colon 2.58\. The mean difference without outliers is colon 2.44.

Let us observe the difference of men and women incomes in the cleaned subset with some more details.![](images/431834_2_En_3_Chapter/431834_2_En_3_Figad_HTML.png)

A Python code input uses num py to calculate a histogram and mat plot lib to plot it with variables like count x, division x, and val.

The results are shown in Fig. [3.5](#431834_2_En_3_Chapter.xhtml_Fig5). One can see that the differences between male and female values are slightly negative before age 42 and positive after it. Hence, women tend to be promoted (receive more than 50 K) earlier than men.![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig5_HTML.png)

A line graph plots the differences in promoting men versus women versus age. Some of the estimated values are as follows. (20, negative 0.001), (43, 0.0015), (55, 0.006), and (70, 0.001).

Fig. 3.5

Differences in high-income earner men versus women as a function of age

### 3.3.4 Measuring Asymmetry: Skewness and Pearson’s Median Skewness Coefficient

For univariate data, the formula for *skewness* is a statistic that measures the asymmetry of the set of *n* data samples, ![$$x_i$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq27.png):![$$\begin{aligned} g_1=\frac{1}{n} \frac{\sum _i(x_i-\mu ^3)}{\sigma ^3}, \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ3.png)(3.3)where ![$$\mu $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq28.png) is the mean, ![$$\sigma $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq29.png) is the standard deviation, and *n* is the number of data points.Negative deviation indicates that the distribution ”skews left” (it extends further to the left than to the right). One can easily see that the skewness for a normal distribution is zero, and any symmetric data must have a skewness of zero. Note that skewness can be affected by outliers! A simpler alternative is to look at the relationship between the mean ![$$\mu $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq30.png) and the median ![$$\mu _{12}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq31.png).![](images/431834_2_En_3_Chapter/431834_2_En_3_Figae_HTML.png)

A Python code input uses functions like def, for, in, len, and return to print the skewness of the male population and the skewness of the female population.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figaf_HTML.png)

A Python code output is as follows. Out left bracket 22 right bracket colon skewness of the male population equals 0.266444383843\. Skewness of the female population equals 0.386333524913.

That is, the female population is more skewed than the male, probably since men could be most prone to retire later than women.

The **Pearson’s median skewness coefficient** is a more robust alternative to the skewness coefficient and is defined as follows:![$$\begin{aligned} g_p = 3 (\mu - \mu _{12}) \sigma . \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ4.png)There are many other definitions for skewness that will not be discussed here. In our case, if we check the Pearson’s skewness coefficient for both men and women, we can see that the difference between them actually increases:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figag_HTML.png)

A Python code input uses functions like def and return to print Pearson's coefficient of the male population and Pearson's coefficient of the female population.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figah_HTML.png)

A Python code output is as follows. Out left bracket 23 right bracket colon Pearson’s coefficient of the male population equals 9.55830402221. Pearson’s coefficient of the female population equals 26.4067269073.

#### 3.3.4.1 Discussions

After exploring the data, we obtained some apparent effects that seem to support our initial assumptions. For example, the mean age for men in our dataset is 39.4 years; while for women, it is 36.8 years. When analyzing the high-income salaries, the mean age for men increased to 44.6 years; while for women, it increased to 42.1 years. When the data were cleaned from outliers, we obtained mean age for high-income men: 44.3, and for women: 41.8\. Moreover, histograms and other statistics show the skewness of the data and the fact that women used to be promoted a little bit earlier than men, in general.

### 3.3.5 Continuous Distribution

The distributions we have considered up to now are based on empirical observations and thus are called *empirical distributions*. As an alternative, we may be interested in considering distributions that are defined by a continuous function and are called *continuous distributions* [[2](#431834_2_En_3_Chapter.xhtml_CR2)]. Remember that we defined the PMF, ![$$f_{X}(x)$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq32.png), of a discrete random variable *X* as ![$$f_X(x) =P(X = x)$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq33.png) for all *x*. In the case of a continuous random variable *X*, we speak of the *Probability Density Function* (PDF), which is defined as ![$$F_X(x)$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq34.png) where this satisfies: ![$$F_X(x) = \int _{\infty }^x f_X(t) \delta t$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq35.png) for all *x*. There are many continuous distributions. Here, we will consider the most common ones: the exponential and the normal distributions.

#### 3.3.5.1 The Exponential Distribution

Exponential distributions are well known since they describe the inter-arrival time between events. When the events are equally likely to occur at any time, the distribution of the inter-arrival time tends to an exponential distribution. The CDF and the PDF of the exponential distribution are defined by the following equations:![$$\begin{aligned} CDF(x) = 1 - e^{- \lambda x}, \;\;\; PDF(x) = \lambda e^{- \lambda x}. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ5.png)The parameter ![$$\lambda $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq36.png) defines the shape of the distribution. An example is given in Fig. [3.6](#431834_2_En_3_Chapter.xhtml_Fig6). It is easy to show that the mean of the distribution is ![$$\frac{1}{\lambda }$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq37.png), the variance is ![$$\frac{1}{\lambda ^2}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq38.png) and the median is ![$$\frac{\ln (2)}{\lambda }$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq39.png).Note that for a small number of samples, it is difficult to see that the exact empirical distribution fits a continuous distribution. The best way to observe this match is to generate samples from the continuous distribution and see if these samples match the data. As an exercise, you can consider the birthdays of a large enough group of people, sorting them and computing the inter-arrival time in days. If you plot the CDF of the inter-arrival times, you will observe the exponential distribution.![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig6_HTML.png)

Left. A graph of C D F versus x plots the following estimated values for lambda = 3.00\. (0.0, 0.0), (1.0, 0.9), (1.5, 1.0), (2.4, 1.0). Right. A graph of P D F versus x plots the following estimated values for lambda = 3.00\. (0.0, 3.0), (0.25, 1.5), (1.0, 0.2), (2.4, 0.0).

Fig. 3.6

Exponential CDF (left) and PDF (right) with ![$$\lambda =3.00$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq40.png)

There are a lot of real-world events that can be described with this distribution, including the time until a radioactive particle decays; the time it takes before your next telephone call; and the time until default (on payment to company debt holders) in reduced-form credit risk modeling. The random variable X of the lifetime of some batteries is associated with a probability density function of the form: ![$$PDF(x)=\frac{1}{4} e ^{-\frac{x}{4}} e^{-\frac{(x-\mu )^2}{2 \sigma ^2}}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq41.png).

#### 3.3.5.2 The Normal Distribution

The *normal distribution*, also called the *Gaussian distribution*, is the most common since it represents many real phenomena: economic, natural, social, and others. Some well-known examples of real phenomena with a normal distribution are as follows:

*   The size of living tissue (length, height, weight).

*   The length of inert appendages (hair, nails, teeth) of biological specimens.

*   Different physiological measurements (e.g., blood pressure), etc.

The normal CDF has no closed-form expression and its most common representation is the PDF:![$$\begin{aligned} \text {PD}F(x)=\frac{1}{\sqrt{2 \pi \sigma ^2}} e^{-\frac{(x-\mu )^2}{2\sigma ^2}}. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ6.png)The parameter ![$$\sigma $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq42.png) defines the shape of the distribution. An example of the PDF of a normal distribution with ![$$\mu =6$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq43.png) and ![$$\sigma =2$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq44.png) is given in Fig. [3.7](#431834_2_En_3_Chapter.xhtml_Fig7).![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig7_HTML.png)

A graph of probability density versus x plots the following estimated values for mu = 6.0 and sigma = 2.0\. (0, 0.00), (4, 0.12), (6, 0.20), (10, 0.12), and (14, 0.00). Values are estimated.

Fig. 3.7

Normal PDF with ![$$\mu =6$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq45.png) and ![$$\sigma =2$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq46.png)

### 3.3.6 Kernel Density

In many real problems, we may not be interested in the parameters of a particular distribution of data, but just a continuous representation of the data. In this case, we should estimate the distribution non-parametrically (i.e. making no assumptions about the form of the underlying distribution) using kernel density estimation. Let us imagine that we have a set of data measurements without knowing their distribution and we need to estimate the continuous representation of their distribution. In this case, we can consider a Gaussian kernel to generate the density around the data. Let us consider a set of random data generated by a bimodal normal distribution. If we consider a Gaussian kernel around the data, the sum of those kernels can give us a continuous function that when normalized would approximate the density of the distribution:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figai_HTML.png)

A Python code input for translating slice objects to concatenate along the first axis, smoothing the parameters, and calculating the kernels.

Figure [3.8](#431834_2_En_3_Chapter.xhtml_Fig8) (left) shows the result of the construction of the continuous function from the kernel summarization.![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig8_HTML.png)

A graph on the left has a fluctuating wavy line representing summed kernel functions around scattered points, indicating variability. A graph on the right is a column chart with columns of varying heights, illustrating the kernel density estimate with optimal bandwidth.

Fig. 3.8

Summed kernel functions around a random set of points (left) and the kernel density estimate with the optimal bandwidth (right) for our dataset. Random data shown in blue, kernel shown in black and summed function shown in red

In fact, the library SciPy^([^(30)](#fn30)) implements a Gaussian kernel density estimation that automatically chooses the appropriate bandwidth parameter for the kernel. Thus, the final construction of the density estimate will be obtained by:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figaj_HTML.png)

A Python code input imports the k d e function from scipy dot stats and uses it to plot a histogram and kernel density estimate.

Figure [3.8](#431834_2_En_3_Chapter.xhtml_Fig8) (right) shows the result of the kernel density estimate for our example.

## 3.4 Estimation

An important aspect when working with statistical data is being able to use estimates to approximate the values of unknown parameters of the dataset. In this section, we will review different kinds of estimators (estimated mean, variance, standard score, etc.).

### 3.4.1 Sample and Estimated Mean, Variance and Standard Scores

In continuation, we will deal with point estimators that are single numerical estimates of parameters of a population.

#### 3.4.1.1 Mean

Let us assume that we know that our data are coming from a normal distribution and the random samples drawn are as follows:![$$\begin{aligned} \{0.33, -1.76, 2.34, 0.56, 0.89\}. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ7.png)The question is can we guess the mean ![$$\mu $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq47.png) of the distribution? One approximation is given by the sample mean, ![$$\bar{x}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq48.png). This process is called *estimation* and the statistic (e.g., the sample mean) is called an *estimator*. In our case, the sample mean is 0.472, and it seems a logical choice to represent the mean of the distribution. It is not so evident if we add a sample with a value of −465\. In this case, the sample mean will be −77.11, which does not look like the mean of the distribution. The reason is due to the fact that the last value seems to be an outlier compared to the rest of the sample. In order to avoid this effect, we can try first to remove outliers and then to estimate the mean; or we can use the sample median as an estimator of the mean of the distribution. If there are no outliers, the sample mean ![$$\bar{x}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq49.png) minimizes the following *mean squared error*:![$$\begin{aligned} MSE=\frac{1}{n}\sum (\bar{x}-\mu )^2, \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ8.png)where *n* is the number of times we estimate the mean.Let us compute the MSE of a set of random data:![](images/431834_2_En_3_Chapter/431834_2_En_3_Figak_HTML.png)

A Python code input calculates the mean squared error for normally distributed random numbers using a for loop, NumPy’s random normal function, and mathematical operations.

![](images/431834_2_En_3_Chapter/431834_2_En_3_Figal_HTML.png)

A Python code output is as follows. Out left bracket 26 right bracket colon M S E colon 0.00019879541147.

#### 3.4.1.2 Variance

If we ask ourselves what is the variance, ![$$\sigma ^2$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq50.png), of the distribution of *X*, analogously we can use the sample variance as an estimator. Let us denote by ![$$\bar{\sigma }^2$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq51.png) the sample variance estimator:![$$\begin{aligned} \bar{\sigma }^2=\frac{1}{n}\sum (x_i-\bar{x})^2\. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ9.png)For large samples, this estimator works well, but for a small number of samples it is biased. In those cases, a better estimator is given by:![$$\begin{aligned} \bar{\sigma }^2=\frac{1}{n-1}\sum (x_i-\bar{x})^2\. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ10.png)

#### 3.4.1.3 Standard Score

In many real problems, when we want to compare data, or estimate their correlations or some other kind of relations, we must avoid data that come in different units. For example, weight can come in kilograms or grams. Even data that come in the same units can still belong to different distributions. We need to normalize them to standard scores. Given a dataset as a series of values, ![$$\{x_i\}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq52.png), we convert the data to standard scores by subtracting the mean and dividing them by the standard deviation:![$$\begin{aligned} z_i=\frac{(x_i-\mu )}{\sigma }. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ11.png)Note that this measure is dimensionless and its distribution has a mean of 0 and variance of 1\. It inherits the ”shape” of the dataset: if *X* is normally distributed, so is *Z*; if *X* is skewed, so is *Z*.

### 3.4.2 Covariance, and Pearson’s and Spearman’s Rank Correlation

Variables of data can express relations. For example, countries that tend to invest in research also tend to invest more in education and health. This kind of relationship is captured by the covariance.

#### 3.4.2.1 Covariance

When two variables share the same tendency, we speak about *covariance*. Let us consider two series, ![$$\{x_i\}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq53.png) and ![$$\{y_i\}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq54.png). Let us center the data with respect to their mean: ![$$dx_i=x_i-\mu _X$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq55.png) and ![$$dy_i=y_i-\mu _Y$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq56.png). It is easy to show that when ![$$\{x_i\}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq57.png) and ![$$\{y_i\}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq58.png) vary together, their deviations tend to have the same sign. The covariance is defined as the mean of the following products:![$$\begin{aligned} Cov(X,Y)=\frac{1}{n}\sum _{i=1}^n dx_i dy_i, \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ12.png)where *n* is the length of both sets. Still, the covariance itself is hard to interpret.

#### 3.4.2.2 Correlation and the Pearson’s Correlation

If we normalize the data with respect to their deviation, that leads to the standard scores; and then multiplying them, we get:![$$\begin{aligned} \rho _i=\frac{x_i-\mu _X}{\sigma _X} \frac{y_i-\mu _Y}{\sigma _Y}. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ13.png)The mean of this product is ![$$\rho =\frac{1}{n}\sum _{i=1}^n \rho _i$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq59.png). Equivalently, we can rewrite ![$$\rho $$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq60.png) in terms of the covariance, and thus obtain the *Pearson’s correlation*:![$$\begin{aligned} \rho =\frac{Cov(X,Y)}{\sigma _X \sigma _Y}. \end{aligned}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_Equ14.png)Note that the Pearson’s correlation is always between −1 and ![$$+$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq61.png)1, where the magnitude depends on the degree of correlation. If the Pearson’s correlation is 1 (or −1), it means that the variables are perfectly correlated (positively or negatively) (see Fig. [3.9](#431834_2_En_3_Chapter.xhtml_Fig9)). This means that one variable can predict the other very well. However, having ![$$\rho =0$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq62.png), does not necessarily mean that the variables are not correlated! Pearson’s correlation captures correlations of first order, but not nonlinear correlations. Moreover, it does not work well in the presence of outliers.![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig9_HTML.png)

Left. A scatterplot of gasoline prices versus world oil production plots a declining trend. Right. A scatterplot of stock market returns versus economic growth plots an inclining trend.

Fig. 3.9

Positive correlation between economic growth and stock market returns worldwide (left). Negative correlation between the world oil production and gasoline prices worldwide (right)

#### 3.4.2.3 Spearman’s Rank Correlation

The *Spearman’s rank correlation* comes as a solution to the robustness problem of Pearson’s correlation when the data contain outliers. The main idea is to use the ranks of the sorted sample data, instead of the values themselves. For example, in the list [4, 3, 7, 5], the rank of 4 is 2, since it will appear second in the ordered list ([3, 4, 5, 7]). Spearman’s correlation computes the correlation between the ranks of the data. For example, considering the data: X ![$$= [10,20,30,40,1000]$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq63.png), and Y ![$$= [-70, -1000, -50, -10, -20]$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq64.png), where we have an outlier in each one set. If we compute the ranks, they are: [1.0, 2.0, 3.0, 4.0, 5.0] and [2.0, 1.0, 3.0, 5.0, 4.0]. As value of the Pearson’s coefficient, we get 0.28, which does not show much correlation between the sets. However, the Spearman’s rank coefficient, capturing the correlation between the ranks, gives as a final value of 0.80, confirming the correlation between the sets. As an exercise, you can compute the Pearson’s and the Spearman’s rank correlations for the different Anscombe configurations given in Fig. [3.10](#431834_2_En_3_Chapter.xhtml_Fig10). Observe if linear and nonlinear correlations can be captured by the Pearson’s and the Spearman’s rank correlations.![](images/431834_2_En_3_Chapter/431834_2_En_3_Fig10_HTML.png)

Four scattergraphs plot y 1 versus x 1\. The top left graph has a random distribution of points. The top right graph depicts a quadratic increase. The bottom left graph displays a linear increase. The bottom right graph has all points aligned vertically.

Fig. 3.10

Anscombe configurations

## 3.5 Conclusions

In this chapter, we have familiarized ourselves with the basic concepts and procedures of descriptive statistics to explore a dataset. They help us to understand the experiment or a dataset in detail and allow us to put the data in perspective. We introduced the central measures of tendency such as the sample mean and median; and measures of variability such as the variance and standard deviation. We have also discussed how these measures can be affected by outliers. In order to go deeper into visualizing the dataset, we have introduced histograms, quantiles, and percentiles.

In many situations, when the values are continuous variables, it is convenient to use continuous distributions. The most common continuous distributions are the normal and the exponential distributions. The advantage of most of them is that we can have an explicit expression for their PDF and CDF, as well as the mean and variance in terms of a closed formula. Also, we learned how, by using the kernel density, we can obtain a continuous representation of the sample distribution. Finally, we discussed how to estimate the correlation and the covariance of datasets, where two of the most popular measures are the Pearson’s and the Spearman’s rank correlations, which are affected in different ways by the outliers of the dataset.

Acknowledgements

This chapter was co-written by Petia Radeva and Laura Igual.

Footnotes[1](#431834_2_En_3_Chapter.xhtml_Fn1_source)[2](#431834_2_En_3_Chapter.xhtml_Fn2_source)[3](#431834_2_En_3_Chapter.xhtml_Fn3_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_4](https://doi.org/10.1007/978-3-031-48956-3_4)

# 4. Statistical Inference

Laura Igual^([1](#431834_2_En_4_Chapter.xhtml_Aff20) [ ](#431834_2_En_4_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_4_Chapter.xhtml_Aff21) [ ](#431834_2_En_4_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsStatistical inferenceBootstrappingp-valueFrequentist approach

## 4.1 Introduction

There is not only one way to address the problem of statistical inference. In fact, there are two main approaches to statistical inference: the frequentist and Bayesian approaches. Their differences are subtle but fundamental:

*   In the case of the *frequentist approach*, the main assumption is that there is a population, which can be represented by several parameters, from which we can obtain numerous random samples.

    Population parameters are fixed but they are not accessible to the observer. The only way to derive information about these parameters is to take a sample of the population, to compute the parameters of the sample, and to use statistical inference techniques to make probable propositions regarding population parameters.

*   The *Bayesian approach* is based on a consideration that data are fixed, not the result of a repeatable sampling process, but parameters describing data can be described probabilistically. To this end, Bayesian inference methods focus on producing parameter distributions that represent all the knowledge we can extract from the sample and from prior information about the problem.

A deep understanding of the differences between these approaches is far beyond the scope of this chapter, but there are many interesting references that will enable you to learn about it [[1](#431834_2_En_4_Chapter.xhtml_CR1)]. What is really important is to realize that the approaches are based on different assumptions which determine the validity of their inferences. The assumptions are related in the first case to a sampling process; and to a statistical model in the second case. Correct inference requires these assumptions to be correct. The fulfillment of this requirement is not part of the method, but it is the responsibility of the data scientist.

In this chapter, to keep things simple, we will only deal with the first approach, but we suggest the reader also explores the second approach as it is well worth it!

## 4.2 Statistical Inference: The Frequentist Approach

As we have said, the ultimate objective of statistical inference, if we adopt the frequentist approach, is to produce probable propositions concerning population parameters from analysis of a sample. The most important classes of propositions are as follows:

*   Propositions about *point estimates*. A point estimate is a particular value that best approximates some parameter of interest. For example, the mean or the variance of the sample.

*   Propositions about *confidence intervals* or *set estimates*. A confidence interval is a range of values that best represents some parameter of interest.

*   Propositions about the acceptance or rejection of a *hypothesis*.

In all these cases, the production of propositions is based on a simple assumption: we can estimate the probability that the result represented by the proposition has been caused by chance. The estimation of this probability by sound methods is one of the main topics of statistics.

The development of traditional statistics was limited by the scarcity of computational resources. In fact, the only computational resources were mechanical devices and human computers, teams of people devoted to undertaking long and tedious calculations. Given these conditions, the main results of classical statistics are theoretical approximations, based on idealized models and assumptions, to measure the effect of chance on the statistic of interest. Thus, concepts such as the *Central Limit Theorem*, the *empirical sample distribution* or the *t-test* are central to understanding this approach.

The development of modern computers opened an alternative strategy for measuring chance that is based on simulation; producing computationally intensive methods including resampling methods (such as bootstrapping), Markov chain Monte Carlo methods, etc. The most interesting characteristic of these methods is that they allow us to treat more realistic models.

## 4.3 Measuring the Variability in Estimates

Estimates produced by descriptive statistics are not equal to the *truth* but they are better as more data become available. So, it makes sense to use them as central elements of our propositions and to measure its variability with respect to the sample size.

### 4.3.1 Point Estimates

Let us consider a dataset of accidents in Barcelona in 2013\. This dataset can be downloaded from the OpenDataBCN website,^([^(31)](#fn31)) Barcelona City Hall’s open data service. Each register in the dataset represents an accident via a series of features: weekday, hour, address, number of dead and injured people, etc. This dataset will represent our population: the set of all reported traffic accidents in Barcelona during 2013.

#### 4.3.1.1 Sampling Distribution of Point Estimates

Let us suppose that we are interested in describing the daily number of traffic accidents in the streets of Barcelona in 2013\. If we have access to the *population*, the computation of this parameter is a simple operation: the total number of accidents divided by 365.![](images/431834_2_En_4_Chapter/431834_2_En_4_Figa_HTML.png)

A series of codes, in 1, starts with data equals p d dot read c s v, files slash c h 04 slash accidents G U B C N 2013 dot c s v, and ends in print mean colon, accidents dot mean.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figb_HTML.png)

A value, out 1, mean, 25.90958904109589.

But now, for illustrative purposes, let us suppose that we only have access to a limited part of the data (the *sample*): the number of accidents during *some* days of 2013\. Can we still give an approximation of the population mean?

The most intuitive way to go about providing such a mean is simply to take the *sample mean*. The sample mean is a point estimate of the population mean. If we can only choose one value to estimate the population mean, then this is our best guess.

The problem we face is that estimates generally vary from one sample to another, and this sampling variation suggests our estimate may be close, but it will not be exactly equal to our parameter of interest. How can we measure this variability?![](images/431834_2_En_4_Chapter/431834_2_En_4_Fig1_HTML.png)

A histogram plots the sample mean distribution. 25.7, 25.8, and 26.1 have the highest value of around 560.

Fig. 4.1

Empirical distribution of the sample mean. In red, the mean value of this distribution

In our example, because we have access to the population, we can empirically build the *sampling distribution of the sample mean*^([^(32)](#fn32)) for a given number of observations. Then, we can use the sampling distribution to compute a measure of the variability.

In Fig. [4.1](#431834_2_En_4_Chapter.xhtml_Fig1), we can see the empirical sample distribution of the mean for ![$$s=10.000$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq1.png) samples with ![$$n=200$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq2.png) observations from our dataset. This empirical distribution has been built in the following way:

1.  1.

    Draw *s* (a large number) independent samples ![$$\{\textbf{x}^1, \dots , \textbf{x}^s\}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq3.png) from the population where each element ![$$\textbf{x}^j$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq4.png) is composed of ![$$\{x_i^j\}_{i=1,\dots ,n}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq5.png).

2.  2.

    Evaluate the sample mean ![$$\hat{\mu }^j = \frac{1}{n} \sum _{i=1}^{n} x_i^j$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq6.png) of each sample.

3.  3.

    Estimate the sampling distribution of ![$$\hat{\mu }$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq7.png) by the empirical distribution of the sample replications.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figc_HTML.png)

A series of codes, in 2, starts with number sign population, and ends in means, i, equals sampled d f dot mean.

In general, given a point estimate from a sample of size *n*, we define its *sampling distribution* as the distribution of the point estimate based on samples of size *n* from its population. This definition is valid for point estimates of other population parameters, such as the population median or population standard deviation, but we will focus on the analysis of the sample mean.

The sampling distribution of an estimate plays an important role in understanding the real meaning of propositions concerning point estimates. It is very useful to think of a particular point estimate as being drawn from such a distribution.

#### 4.3.1.2 The Traditional Approach

In real problems, we do not have access to the real population and so estimation of the sampling distribution of the estimate from the empirical distribution of the sample replications is not an option. But this problem can be solved by making use of some theoretical results from traditional statistics.

It can be mathematically shown that given *n* independent observations ![$$\{ x_i \}_{i=1,..,n}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq8.png) of a population with a standard deviation ![$$\sigma _x$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq9.png), the standard deviation of the sample mean ![$$\sigma _{\bar{x}}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq10.png), or *standard error*, can be approximated by this formula:![$$\begin{aligned} SE = \frac{\sigma _{x}}{\sqrt{n}} \end{aligned}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_Equ1.png)The demonstration of this result is based on the Central Limit Theorem: an old theorem with a history that starts in 1810 when Laplace released his first paper on it.

This formula uses the standard deviation of the population ![$$\sigma _x$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq11.png), which is not known, but it can be shown that if it is substituted by its empirical estimate ![$$\hat{\sigma }_x$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq12.png), the estimation is sufficiently good if ![$$n&gt;30$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq13.png) and the population distribution is not skewed. This allows us to estimate the standard error of the sample mean even if we do not have access to the population.

So, how can we give a measure of the variability of the sample mean? The answer is simple: by giving the **empirical standard error of the mean distribution**.![](images/431834_2_En_4_Chapter/431834_2_En_4_Figd_HTML.png)

A series of codes, in 3, starts with rows equals n p dot random dot choice d f dot index dot values, 200, and ends in 200 elements colon, prime, n p dot array, means, dot s t d.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Fige_HTML.png)

A series of values, out, 3, direct estimate of S E from one sample of 200 elements. 0.6536\. Estimation of the S E by simulating 10,000 samples of 200 elements, 0.6362.

Unlike the case of the sample mean, there is no formula for the standard error of other interesting sample estimates, such as the median.

#### 4.3.1.3 The Computationally Intensive Approach

Let us consider from now that our full dataset is a sample from a hypothetical population (this is the most common situation when analyzing real data!).

A modern alternative to the traditional approach to statistical inference is the bootstrapping method [[2](#431834_2_En_4_Chapter.xhtml_CR2)]. In the bootstrap, we draw *n* observations *with replacement* from the original data to create a bootstrap sample or resample. Then, we can calculate the mean for this resample. By repeating this process a large number of times, we can build a good approximation of the mean sampling distribution (see Fig. [4.2](#431834_2_En_4_Chapter.xhtml_Fig2)).![](images/431834_2_En_4_Chapter/431834_2_En_4_Figf_HTML.png)

A series of codes, in 4, starts with d e f mean bootstrap, X, number b colon, and ends in print, mean estimate, n p mean, m.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figg_HTML.png)

A value, out 4, mean estimate, 25.9094.

The basic idea of the bootstrapping method is that the observed sample contains sufficient information about the underlying distribution. So, the information we can extract from resampling the sample is a good approximation of what can be expected from resampling the population.![](images/431834_2_En_4_Chapter/431834_2_En_4_Fig2_HTML.png)

A histogram plots mean sampling distribution in number of accidents. The mean is at 25\. 32 has the highest number of accidents with 36\. All values are approximate.

Fig. 4.2

Mean sampling distribution by bootstrapping. In red, the mean value of this distribution

The bootstrapping method can be applied to other simple estimates such as the median or the variance and also to more complex operations such as estimates of censored data.^([^(33)](#fn33))

### 4.3.2 Confidence Intervals

A point estimate ![$$\Theta $$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq14.png), such as the sample mean, provides a *single plausible value for a parameter*. However, as we have seen, a point estimate is rarely perfect; usually there is some error in the estimate. That is why we have suggested using the standard error as a measure of its variability.

Instead of that, a next logical step would be to provide *a plausible range of values* for the parameter. A plausible range of values for the sample parameter is called a *confidence interval*.

We will base the definition of *confidence interval* on two ideas:

1.  1.

    Our point estimate is the most plausible value of the parameter, so it makes sense to build the confidence interval around the point estimate.

2.  2.

    The *plausibility* of a range of values can be defined from the sampling distribution of the estimate.

For the case of the mean, the Central Limit Theorem states that its sampling distribution is normal:

Theorem 4.1

Given a population with a finite mean ![$$\mu $$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq15.png) and a finite non-zero variance ![$$\sigma ^2$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq16.png), the sampling distribution of the mean approaches a normal distribution with a mean of ![$$\mu $$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq17.png) and a variance of ![$$\sigma ^2/n$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq18.png) as *n*, the sample size, increases.

In this case, and in order to define an interval, we can make use of a well-known result from probability that applies to normal distributions: roughly 95% of the time our estimate will be within 1.96 standard errors of the true mean of the distribution. If the interval spreads out 1.96 standard errors from a normally distributed point estimate, intuitively we can say that we are *roughly 95% confident that we have captured the true parameter*.![$$\begin{aligned} CI = \left[ \Theta - 1.96 \times SE, \Theta + 1.96 \times SE \right] \end{aligned}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_Equ2.png)![](images/431834_2_En_4_Chapter/431834_2_En_4_Figh_HTML.png)

A series of codes, in 5, starts with m equals accidents dot mean, and ends in print, confidence interval, c i.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figi_HTML.png)

A value, out 5, confidence interval, 26.8440.

Suppose we want to consider confidence intervals where the confidence level is somewhat higher than 95%: perhaps we would like a confidence level of 99%. To create a 99% confidence interval, change 1.96 in the 95% confidence interval formula to be 2.58 (it can be shown that 99% of the time a normal random variable will be within 2.58 standard deviations of the mean).

In general, if the point estimate follows the normal model with standard error *SE*, then a confidence interval for the population parameter is![$$\begin{aligned} \Theta \pm z \times SE \end{aligned}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_Equ3.png)where *z* corresponds to the confidence level selected:

| Confidence Level | 90% | 95% | 99% | 99.9% |
| --- | --- | --- | --- | --- |
| *z* Value | 1.65 | 1.96 | 2.58 | 3.291 |

This is how we would compute a 95% confidence interval of the sample mean using bootstrapping:

1.  1.Repeat the following steps for a large number, *s*, of times:

    1.  a.

        Draw *n* observations with replacement from the original data to create a bootstrap sample or resample.

    2.  b.

        Calculate the mean for the resample.

2.  2.

    Calculate the mean of your *s* values of the sample statistic. This process gives you a “bootstrapped” estimate of the sample statistic.

3.  3.

    Calculate the standard deviation of your *s* values of the sample statistic. This process gives you a “bootstrapped” estimate of the SE of the sample statistic.

4.  4.

    Obtain the 2.5th and 97.5th centiles of your *s* values of the sample statistic.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figj_HTML.png)

A series of codes, in 6, m equals mean bootstrap accidents, 10,000, and ends in print, confidence interval, c i.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figk_HTML.png)

A series of values, mean estimate, 25.9039, S E of the estimate, 0.4705, confidence interval, 24.9834, 26.8219.

#### 4.3.2.1 But What Does “95% Confident” Mean?

The real meaning of “confidence” is not evident and it must be understood from the point of view of the generating process.

Suppose we took many (infinite) samples from a population and built a 95% confidence interval from each sample. Then about 95% of those intervals would contain the actual parameter. In Fig. [4.3](#431834_2_En_4_Chapter.xhtml_Fig3) we show how many confidence intervals computed from 100 different samples of 100 elements from our dataset contain the real population mean. If this simulation could be done with infinite different samples, 5% of those intervals would not contain the true mean.

So, when faced with a sample, the correct interpretation of a confidence interval is as follows:

> In 95% of the cases, when I compute the 95% confidence interval from this sample, the true mean of the population will fall within the interval defined by these bounds: ![$$\pm 1.96 \times SE$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq19.png).

We cannot say either that our specific sample contains the true parameter or that the interval has a 95% chance of containing the true parameter. That interpretation would not be correct under the assumptions of traditional statistics.![](images/431834_2_En_4_Chapter/431834_2_En_4_Fig3_HTML.png)

A dot plot of confidence interval for the samples mean estimate plotted in sample, with 100 observations. 3, 9, 18, 31, 37, 48, 66, 75, and 81 do not contain the mean of the population. All values are approximate.

Fig. 4.3

This graph shows 100 sample means (green points) and its corresponding confidence intervals, computed from 100 different samples of 100 elements from our dataset. It can be observed that a few of them (those in red) do not contain the mean of the population (black horizontal line)

## 4.4 Hypothesis Testing

Giving a measure of the variability of our estimates is one way of producing a statistical proposition about the population, but not the only one. R.A. Fisher (1890–1962) proposed an alternative, known as *hypothesis testing*, that is based on the concept of *statistical significance*.

Let us suppose that a deeper analysis of traffic accidents in Barcelona results in a difference between 2010 and 2013\. Of course, the difference could be caused only by chance, because of the variability of both estimates. But it could also be the case that traffic conditions were very different in Barcelona during the two periods and, because of that, data from the two periods can be considered as belonging to two different populations. Then, the relevant question is: Are the observed effects real or not?

Technically, the question is usually translated to: *Were the observed effects statistically significant*?

The process of determining the statistical significance of an effect is called *hypothesis testing*.

This process starts by simplifying the options into two competing hypotheses:

*   ![$$H_0$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq20.png): The mean number of daily traffic accidents is the same in 2010 and 2013 (there is only one population, one true mean, and 2010 and 2013 are just different samples from the same population).

*   ![$$H_A$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq21.png): The mean number of daily traffic accidents in 2010 and 2013 is different (2010 and 2013 are two samples from two different populations).

We call ![$$H_0$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq22.png) the *null hypothesis* and it represents a *skeptical* point of view: the effect we have observed is due to chance (due to the specific sample bias). ![$$H_A$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq23.png) is the *alternative hypothesis* and it represents the other point of view: the effect is real.

The general rule of frequentist hypothesis testing is: we will not *discard* ![$$H_0$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq24.png) (and hence we will not consider ![$$H_A$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq25.png)) unless the observed effect is *implausible* under ![$$H_0$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq26.png).

### 4.4.1 Testing Hypotheses Using Confidence Intervals

We can use the concept represented by *confidence intervals* to measure the *plausibility* of a hypothesis.

We can illustrate the evaluation of the hypothesis setup by comparing the mean rate of traffic accidents in Barcelona during 2010 and 2013:![](images/431834_2_En_4_Chapter/431834_2_En_4_Figl_HTML.png)

A series of codes, in 7, starts with data equals p d dot read c s v, files slash c h 04 slash accidents G U B C N 2010 dot c s v, and ends in print 2013, mean, counts 2013 dot mean.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figm_HTML.png)

A series of values, out 7, 2010, mean 24.8109, 2013, mean 25.9095.

This estimate suggests that in 2013 the mean rate of traffic accidents in Barcelona was higher than it was in 2010\. But is this effect statistically significant?

Based on our sample, the 95% confidence interval for the mean rate of traffic accidents in Barcelona during 2013 can be calculated as follows:![](images/431834_2_En_4_Chapter/431834_2_En_4_Fign_HTML.png)

A series of codes, in 8, starts with n equals len counts 2013, and ends in print C I for 2023, c i.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figo_HTML.png)

A series of values, out 8, 2010 accident rate estimate, 24.8109, 2013 accident rate estimate, 25.9095, C I for 2023, 24.9751, 26.8440.

Because the 2010 accident rate estimate does not fall in the range of plausible values of 2013, we say the alternative hypothesis cannot be discarded. That is, it cannot be ruled out that in 2013 the mean rate of traffic accidents in Barcelona was higher than in 2010.

Interpreting CI Tests

Hypothesis testing is built around rejecting or failing to reject the null hypothesis. That is, we do not reject ![$$H_0$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq27.png) unless we have strong evidence against it. But what precisely does strong evidence mean? As a general rule of thumb, for those cases where the null hypothesis is actually true, we do not want to incorrectly reject ![$$H_0$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq28.png) more than 5% of the time. This corresponds to a *significance level* of ![$$\alpha =0.05$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq29.png). In this case, the correct interpretation of our test is as follows:

> If we use a 95% confidence interval to test a problem where the null hypothesis is true, we will make an error whenever the point estimate is at least 1.96 standard errors away from the population parameter. This happens about 5% of the time (2.5% in each tail).

### 4.4.2 Testing Hypotheses Using *p*-Values

A more advanced notion of *statistical significance* was developed by R.A. Fisher in the 1920s when he was looking for a test to decide whether variation in crop yields was due to some specific intervention or merely random factors beyond experimental control.

Fisher first assumed that fertilizer caused no difference (*null hypothesis*) and then calculated *P*, the probability that an observed yield in a fertilized field would occur if fertilizer had no real effect. This probability is called the *p-value*.

The *p*-value is the probability of observing data at least as favorable to the alternative hypothesis as our current dataset, if the null hypothesis is true. We typically use a summary statistic of the data to help compute the *p*-value and evaluate the hypotheses.

Usually, if *P* is less than 0.05 (the chance of a fluke is less than 5%) the result is declared *statistically significant*.

It must be pointed out that this choice is rather arbitrary and should not be taken as a scientific truth.

The goal of classical hypothesis testing is to answer the question, “*Given a sample and an apparent effect, what is the probability of seeing such an effect by chance?*” Here is how we answer that question:

*   The first step is to quantify the size of the apparent effect by choosing a test statistic. In our case, the apparent effect is a difference in accident rates, so a natural choice for the test statistic is the **difference in means between the two periods**.

*   The second step is to define a *null hypothesis*, which is a model of the system based on the assumption that the apparent effect is not real. In our case, the null hypothesis is that there is no difference between the two periods.

*   The third step is to compute a *p-value*, which is the probability of seeing the apparent effect if the null hypothesis is true. In our case, we would compute the difference in means, then compute the probability of seeing a difference as big, or bigger, under the null hypothesis.

*   The last step is to *interpret the result*. If the *p*-value is low, the effect is said to be *statistically significant*, which means that it is unlikely to have occurred by chance. In this case we infer that the effect is more likely to appear in the larger population.

In our case, the test statistic can be easily computed:![](images/431834_2_En_4_Chapter/431834_2_En_4_Figp_HTML.png)

A series of codes, in 9, starts with m equals len counts 2010, and ends in print mean difference, p.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figq_HTML.png)

A series of values, out 9, m, 365, n, 365, mean difference, 1.0986.

To approximate the *p*-value, we can follow the following procedure:

1.  1.

    Pool the distributions, generate samples with size n and compute the difference in the mean.

2.  2.

    Generate samples with size n and compute the difference in the mean.

3.  3.

    Count how many differences are larger than the observed one.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figr_HTML.png)

A series of codes, in 10, starts with number sign pooling distribution, and ends in diff i equals n p dot mean p 1 to n p mean p 2.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figs_HTML.png)

A series of codes, in 11, starts with number sign counting differences larger than the observed one, and ends in print, the effect is not likely.

![](images/431834_2_En_4_Chapter/431834_2_En_4_Figt_HTML.png)

A series of values, out 11, p value simulation equals 0.0485, 4.85%, difference equals 1.098\. The effect is likely.

Interpreting *P*-Values.

A *p*-value is the probability of an observed (or more extreme) result arising only from chance.

If *P* is less than 0.05, there are two possible conclusions: there is a real effect or the result is an improbable fluke. *Fisher’s method offers no way of knowing which is the case*.

We must not confuse the odds of getting a result (if a hypothesis is true) with the odds of favoring the hypothesis if you observe that result. If *P* is less than 0.05, we cannot say that this means that it is 95% certain that the observed effect is real and could not have arisen by chance. Given an observation *E* and a hypothesis *H*, *P*(*E*|*H*) and *P*(*H*|*E*) are not the same!

Another common error equates *statistical significance* to *practical importance/relevance*. When working with large datasets, we can detect statistical significance for small effects that are meaningless in practical terms.

We have defined the effect as *a difference in mean as large or larger than* ![$$\delta $$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq30.png), *considering the sign*. A test like this is called *one sided*.

If the relevant question is whether *accident rates are different*, then it makes sense to test the absolute difference in means. This kind of test is called two sided because it counts both sides of the distribution of differences.

Direct Approach

The formula for the standard error of the absolute difference in two means is similar to the formula for other standard errors. Recall that the standard error of a single mean can be approximated by:![$$\begin{aligned} SE_{\bar{x}_1} = \frac{\sigma _1}{\sqrt{n_1}} \end{aligned}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_Equ4.png)The standard error of the difference of two sample means can be constructed from the standard errors of the separate sample means:![$$\begin{aligned} SE_{\bar{x}_1 - \bar{x}_2 } = \sqrt{\frac{\sigma _1^2}{n_1} + \frac{\sigma _2^2}{n_2}} \end{aligned}$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_Equ5.png)This would allow us to define a direct test with the 95% confidence interval.

## 4.5 But, Is the Effect *E* Real?

We do not yet have an answer for this question! We have defined a null hypothesis ![$$H_0$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq31.png) (the effect is not real) and we have computed the probability of the observed effect under the null hypothesis, which is ![$$P(E | H_0)$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq32.png), where *E* is an effect as big as or bigger than the apparent effect and a *p*-value.

We have stated that from the frequentist point of view, we cannot consider ![$$H_A$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq33.png) unless ![$$P(E | H_0)$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq34.png) is less than an arbitrary value. But the real answer to this question must be based on comparing ![$$P(H_0 | E)$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq35.png) to ![$$P(H_A | E)$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq36.png), not on ![$$P(E | H_0)$$](images/431834_2_En_4_Chapter/431834_2_En_4_Chapter_TeX_IEq37.png)! One possible solution to these problems is to use *Bayesian reasoning*; an alternative to the frequentist approach.

No matter how many data you have, you will still depend on intuition to decide how to interpret, explain, and use that data. Data cannot speak by themselves. Data scientists are interpreters, offering one interpretation of what the useful narrative story derived from the data is, if there is one at all.

## 4.6 Conclusions

In this chapter we have seen how we can approach the problem of making probable propositions regarding population parameters.

We have learned that in some cases, there are theoretical results that allow us to compute a measure of the variability of our estimates. We have called this approach the “traditional approach”. Within this framework, we have seen that the sampling distribution of our parameter of interest is the most important concept when understanding the real meaning of propositions concerning parameters.

We have also learned that the traditional approach is not the only alternative. The “computationally intensive approach”, based on the bootstrap method, is a relatively new approach that, based on intensive computer simulations, is capable of computing a measure of the variability of our estimates by applying a resampling method to our data sample. Bootstrapping can be used for computing variability of almost any function of our data, with its only downside being the need for greater computational resources.

We have seen that propositions about parameters can be classified into three classes: propositions about point estimates, propositions about set estimates, and propositions about the acceptance or the rejection of a hypothesis. All these classes are related; but today, set estimates and hypothesis testing are the most preferred.

Finally, we have shown that the production of probable propositions is not error free, even in the presence of big data. For these reason, data scientists cannot forget that after any inference task, they must take decisions regarding the final interpretation of the data.

Acknowledgements

This chapter was co-writen by Jordi Vitrià and Sergio Escalera.

Footnotes[1](#431834_2_En_4_Chapter.xhtml_Fn1_source)[2](#431834_2_En_4_Chapter.xhtml_Fn2_source)[3](#431834_2_En_4_Chapter.xhtml_Fn3_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_5](https://doi.org/10.1007/978-3-031-48956-3_5)

# 5. Supervised Learning

Laura Igual^([1](#431834_2_En_5_Chapter.xhtml_Aff20) [ ](#431834_2_En_5_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_5_Chapter.xhtml_Aff21) [ ](#431834_2_En_5_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsMachine learningSupervised learningClassification

## 5.1 Introduction

*Machine learning* involves coding programs that automatically adjust their performance in accordance with their exposure to information in data [[1](#431834_2_En_5_Chapter.xhtml_CR1)]. This learning is achieved via a parameterized model with tunable parameters that are automatically adjusted according to different performance criteria. Machine learning can be considered a subfield of artificial intelligence (AI) and we can roughly divide the field into the following three major classes.

1.  1.

    Supervised learning: Algorithms which learn from a training set of labeled examples (exemplars) to generalize to the set of all possible inputs. Examples of techniques in supervised learning: logistic regression, support vector machines, decision trees, random forest, etc.

2.  2.

    Unsupervised learning: Algorithms that learn from a training set of unlabeled examples. Used to explore data according to some statistical, geometric or similarity criterion. Examples of unsupervised learning include k-means clustering and kernel density estimation. We will see more on this kind of techniques in Chap. [7](#431834_2_En_7_Chapter.xhtml).

3.  3.

    Reinforcement learning: Algorithms that learn via reinforcement from criticism that provides information on the quality of a solution, but not on how to improve it. Improved solutions are achieved by iteratively exploring the solution space.

This chapter focuses on a particular class of supervised machine learning: *classification*. As a data scientist, the first step you apply given a certain problem is to identify the question to be answered. According to the type of answer we are seeking, we are directly aiming for a certain set of techniques.

*   If our question is answered by YES/NO, we are facing a classification problem. Classifiers are also the tools to use if our question admits only a discrete set of answers, i.e., we want to select from a finite number of choices.

    *   Given the results of a clinical test, e.g., does this patient suffer from diabetes?

    *   Given a magnetic resonance image, is it a tumor shown in the image?

    *   Given the past activity associated with a credit card, is the current operation fraudulent?

*   If our question is a prediction of a real-valued quantity, we are faced with a *regression* problem. We will go into details of regression in Chap. 6.

    *   Given the description of an apartment, what is the expected market value of the flat? What will the value be if the apartment has an elevator?

    *   Given the past records of user activity on Apps, how long will a certain client be connected to our App?

    *   Given my skills and marks in computer science and maths, what mark will I achieve in a data science course?

Observe that some problems can be solved using both regression and classification. As we will see later, many classification algorithms are thresholded regressors. There is a certain skill involved in designing the correct question and this dramatically affects the solution we obtain.

## 5.2 The Problem

In this chapter we use data from the Lending Club^([^(34)](#fn34)) to develop our understanding of machine learning concepts. The Lending Club is a peer-to-peer lending company. It offers loans which are funded by other people. In this sense, the Lending Club acts as a hub connecting borrowers with investors. The client applies for a loan of a certain amount, and the company assesses the risk of the operation. If the application is accepted, it may or may not be fully covered. We will focus on the prediction of whether the loan will be fully funded, based on the scoring of and information related to the application.

We will use the partial dataset of period 2007–2011\. Framing the problem a little bit more, based on the information supplied by the customer asking for a loan, we want to predict whether it will be granted up to a certain threshold *thr*. The attributes we use in this problem are related to some of the details of the loan application, such as amount of the loan applied for the borrower, monthly payment to be made by the borrower if the loan is accepted, the borrower’s annual income, the number of incidences of delinquency in the borrower’s credit file, and interest rate of the loan, among others.

In this case we would like to predict unsuccessful accepted loans. A loan application is unsuccessful if the funded amount (funded_amnt) or the amount funded by investors (funded_amnt_inv) falls far short of the requested loan amount (loan_amnt). That is,![$$\begin{aligned}\frac{loan - funded}{loan}\ge 0.95.\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ1.png)

## 5.3 First Steps

Note that in this problem we are predicting a binary value: either the loan is fully funded or not. Classification is the natural choice of machine learning tools for prediction with discrete known outcomes. According to the cardinality of the target set, one usually distinguishes between *binary* classifiers when the target output only takes two values, i.e., the classifier answers questions with a yes or a no; or *multiclass* classifiers, for a larger number of classes. This issue is important in that not all methods can naturally handle the multiclass setting.^([^(35)](#fn35))

In a formal way, classification is regarded as the problem of finding a function ![$$h(\textbf{x}):\mathbb {R}^d \rightarrow \mathbb {K}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq1.png) that maps an input space in ![$$\mathbb {R}^d$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq2.png) onto a discrete set of *k* target outputs or classes ![$$\mathbb {K} = \{1,\dots ,k\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq3.png). In this setting, the features are arranged as a vector ![$$\textbf{x}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq4.png) of *d* real-valued numbers.^([^(36)](#fn36))

We can encode both target states in a numerical variable, e.g., a successful loan target can take value ![$$+1$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq5.png); and it is ![$$-1$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq6.png), otherwise.

Let us check the dataset,![](images/431834_2_En_5_Chapter/431834_2_En_5_Figa_HTML.png)

A 4-line code to open a data file and store input data and y target values.

A problem in Scikit-learn is modeled as follows:

*   Input data is structured in Numpy arrays. The size of the array is expected to be [n_samples, n_features]:

    *   n_samples: The number of samples (*n*). Each sample is an item to process (e.g., classify). A sample can be a document, a picture, an audio file, a video, an astronomical object, a row in a database or CSV file, or whatever you can describe with a fixed set of quantitative traits.

    *   n_features: The number of features (*d*) or distinct traits that can be used to describe each item in a quantitative manner. Features are generally real-valued, but may be Boolean, discrete-valued or even categorical.

![$$\begin{aligned}\mathrm{feature~matrix:~~~} \textbf{X}~=~\left[ \begin{matrix} x_{11} &amp;{} x_{12} &amp;{} \cdots &amp;{} x_{1d}\\ x_{21} &amp;{} x_{22} &amp;{} \cdots &amp;{} x_{2d}\\ x_{31} &amp;{} x_{32} &amp;{} \cdots &amp;{} x_{3d}\\ \vdots &amp;{} \vdots &amp;{} \ddots &amp;{} \vdots \\ \vdots &amp;{} \vdots &amp;{} \ddots &amp;{} \vdots \\ x_{n1} &amp;{} x_{n2} &amp;{} \cdots &amp;{} x_{nd}\\ \end{matrix} \right] \end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ2.png)![$$\begin{aligned}\mathrm{label~vector:~~~} \textbf{y}^T~=~ [y_1, y_2, y_3, \cdots y_n]\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ3.png)The number of features must be fixed in advance. However, it can be very great (e.g., millions of features).![](images/431834_2_En_5_Chapter/431834_2_En_5_Figb_HTML.png)

A 3-line code to input the features and print target values.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figc_HTML.png)

A code output prints, dims as 15, and samples as 4140.

Considering data arranged as in the previous matrices we refer to:

*   the columns as features, attributes, dimensions, regressors, covariates, predictors, or independent variables;

*   the rows as instances, examples, or samples;

*   the target as the label, outcome, response, or dependent variable.

All objects in Scikit-learn share a uniform and limited API consisting of three complementary interfaces:

*   an estimator interface for building and fitting models (fit());

*   a predictor interface for making predictions (predict());

*   a transformer interface for converting data (transform()).

Let us apply a classifier using Python’s Scikit-learn libraries,![](images/431834_2_En_5_Chapter/431834_2_En_5_Figd_HTML.png)

A 9-line code to create an instance of the K-nearest neighbor classifier, train it, and compute the prediction according to the model.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Fige_HTML.png)

A code output prints, the predicted and real target values are equal to minus 1.0.

The basic measure of performance of a classifier is its *accuracy*. This is defined as the number of correctly predicted examples divided by the total amount of examples. Accuracy is related to the error as follows: ![$$acc = 1- err$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq7.png).![$$\begin{aligned}acc = \frac{\text{ Number } \text{ of } \text{ correct } \text{ predictions }}{n}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ4.png)Each estimator has a score() method that invokes the default scoring metric. In the case of k-nearest neighbors, this is the classification accuracy.![](images/431834_2_En_5_Chapter/431834_2_En_5_Figf_HTML.png)

A code input reads, k n n dot score open bracket x, y close bracket.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figg_HTML.png)

A code output prints the score as 0.83164251207729467.

It looks like a really good result. But how good is it? Let us first understand a little bit more about the problem by checking the distribution of the labels.Let us load the dataset and check the distribution of labels:![](images/431834_2_En_5_Chapter/431834_2_En_5_Figh_HTML.png)

A 3-line code to load the dataset and check the distribution of labels. The values such as labels and colors are given.

with the result observed in Fig. [5.1](#431834_2_En_5_Chapter.xhtml_Fig1).![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig1_HTML.png)

A pie chart of the distribution of labels in the dataset. The full amount is equal to 81.57% and the rest is not fully loaded.

Fig. 5.1

Pie chart showing the distribution of labels in the dataset

Note that there are far more positive labels than negative ones. In this case, the dataset is referred to as *unbalanced*.^([^(37)](#fn37)) This has important consequences for a classifier as we will see later on. In particular, a very simple rule such as always predict the majority class, will give us good performance. In our problem, always predicting that the loan will be fully funded correctly predicts ![$$81.57\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq8.png) of the samples. Observe that this value is very close to that obtained using the classifier.

Although accuracy is the most normal metric for evaluating classifiers, there are cases when the business value of correctly predicting elements from one class is different from the value for the prediction of elements of another class. In those cases, accuracy is not a good performance metric and more detailed analysis is needed. The *confusion matrix* enables us to define different metrics considering such scenarios. The confusion matrix considers the concepts of the classifier outcome and the actual ground truth or gold standard. In a binary problem, there are four possible cases:

*   *True positives (TP):* When the classifier predicts a sample as positive and it really is positive.

*   *False positives (FP):* When the classifier predicts a sample as positive but in fact it is negative.

*   *True negatives (TN):* When the classifier predicts a sample as negative and it really is negative.

*   *False negatives (FN):* When the classifier predicts a sample as negative but in fact it is positive.

We can summarize this information in a matrix, namely the confusion matrix, as follows:![](images/431834_2_En_5_Chapter/431834_2_En_5_Figi_HTML.png)

A table of positive and negative values of the gold standard. The values are classified into sensitivity and specificity.

The combination of these elements allows us to define several performance metrics:

*   *Accuracy:*![$$\begin{aligned} \text {accuracy}=\frac{\text {TP}+\text {TN}}{\text {TP}+\text {TN}+\text {FP}+\text {FN}} \end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ5.png)
*   Column-wise we find these two partial performance metrics:

    *   *Sensitivity or Recall:*![$$\begin{aligned}\text {sensitivity}=\frac{\text {TP}}{\text {Real Positives}}=\frac{\text {TP}}{\text {TP}+\text {FN}}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ6.png)
    *   *Specificity:*![$$\begin{aligned}\text {specificity}=\frac{\text {TN}}{\text {Real Negatives}}=\frac{\text {TN}}{\text {TN}+\text {FP}}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ7.png)

*   Row-wise we find these two partial performance metrics:

    *   *Precision or Positive Predictive Value:*![$$\begin{aligned}\text {precision}=\frac{\text {TP}}{\text {Predicted Positives}}=\frac{\text {TP}}{\text {TP}+\text {FP}}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ8.png)
    *   *Negative predictive value:*![$$\begin{aligned}\text {NPV}=\frac{\text {TN}}{\text {Predicted Negative}}=\frac{\text {TN}}{\text {TN}+\text {FN}}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ9.png)

These partial performance metrics allow us to answer questions concerning how often a classifier predicts a particular class, e.g., what is the rate of predictions for not fully funded loans that have actually not been fully funded? This question is answered by recall. In contrast, we could ask: Of all the fully funded loans predicted by the classifier, how many have been fully funded? This is answered by the precision metric.

Let us compute these metrics for our problem.![](images/431834_2_En_5_Chapter/431834_2_En_5_Figj_HTML.png)

A 7-line code to compute the precision metrics of a problem. The values of T P and F N are printed at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figk_HTML.png)

An output with values printed. They are T P, 3370, F P, 690, F N, 7, and T N, 73.

Scikit-learn provides us with the confusion matrix,![](images/431834_2_En_5_Chapter/431834_2_En_5_Figl_HTML.png)

A 4-line code of the confusion matrix by Scikit learn. The targets and predictions are changed at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figm_HTML.png)

A code output with values of 3370, 690, 7, and 73.

Let us check the following example. Let us select a nearest neighbor classifier with the number of neighbors equal to one instead of eleven, as we did before, and check the training error.![](images/431834_2_En_5_Chapter/431834_2_En_5_Fign_HTML.png)

A 7-line code to train a classifier using dot fit. It prints the accuracy and confusion matrix at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figo_HTML.png)

A code output with classification accuracy values of 3370, 0, and 763.

The performance measure is perfect! ![$$100\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq9.png) accuracy and a diagonal confusion matrix! This looks good. However, up to this point we have checked the classifier performance on the same data it has been trained with. During exploitation, in real applications, we will use the classifier on data not previously seen. Let us simulate this effect by splitting the data data into two sets: one will be used for learning (*training set*) and the other for testing the accuracy (*test set*).![](images/431834_2_En_5_Chapter/431834_2_En_5_Figp_HTML.png)

A 10-line code to simulate a real case, randomize data, and split it. It uses 2 formulas for training and testing.

If we check the shapes of the training and test sets we obtain,![](images/431834_2_En_5_Chapter/431834_2_En_5_Figq_HTML.png)

A code output with training and testing values. The training and testing targets shape values are given to the right.

With this new partition, let us train the model![](images/431834_2_En_5_Chapter/431834_2_En_5_Figr_HTML.png)

A 10-line code to train a classifier on training data. It prints the training stats, accuracy, and confusion matrix at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figs_HTML.png)

A code output prints the training stats, accuracy, and confusion matrix.

As expected from the former experiment, we achieve a perfect score. Now let us see what happens in the simulation with previously unseen data.![](images/431834_2_En_5_Chapter/431834_2_En_5_Figt_HTML.png)

A 5-line code to check on the test set. It prints the training stats, classification accuracy, and confusion matrix.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figu_HTML.png)

A code output prints the testing stats, classification accuracy, and confusion matrix. The classification accuracy is around 0.7544.

Observe that each time we run the process of randomly splitting the dataset and train a classifier we obtain a different performance. A good simulation for approximating the test error is to run this process many times and average the performances. Let us do this^([^(38)](#fn38))!![](images/431834_2_En_5_Chapter/431834_2_En_5_Figv_HTML.png)

A 10-line code approximates the test error by running the process many times and averaging the performances. It prints the mean expected error at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figw_HTML.png)

A code output prints the mean expected error as 0.754669887279.

As we can see, the resulting error is below ![$$81\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq10.png), which was the result of the most naive decision process. What is wrong with this result?

Let us introduce the nomenclature for the quantities we have just computed and define the following terms.

*   *In-sample error* ![$$E_{\text {in}}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq11.png): The in-sample error or training error is the error measured over all the observed data samples in the training set, i.e.,![$$\begin{aligned}E_{\text {in}} = \frac{1}{N}\sum \limits _{i=1}^{N} e(x_i,y_i)\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ10.png)
*   *Out-of-sample error* ![$$E_{\text {out}}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq12.png): The out-of-sample error or generalization error measures the expected error on unseen data. We can approximate/simulate this quantity by holding back some training data for testing purposes.![$$\begin{aligned}E_{\text {out}}=\mathbb {E}_{x,y}(e(x,y))\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ11.png)

Note that the definition of the instantaneous error ![$$e(x_i,y_i)$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq13.png) is still missing. For example, in classification we could use the indicator function to account for a correctly classified sample as follows:![$$\begin{aligned}e(x_i,y_i) = I[h(x_i)=y_i] =\left\{ \begin{aligned} 1, \;&amp; \text {if}\quad h(x_i)=y_i\\ 0 \;&amp; \text {otherwise.} \end{aligned} \right. \end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ12.png)Observe that:![$$\begin{aligned}E_{\text {out}} \ge E_{\text {in}}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ13.png)Using the expected error on the test set, we can select the best classifier for our application. This is called model selection. In this example we cover the most simplistic setting. Suppose we have a set of different classifiers and want to select the “best” one. We may use the one that yields the lowest error rate.![](images/431834_2_En_5_Chapter/431834_2_En_5_Figx_HTML.png)

A 20-line code to select the best classifier in model selection. It prints the predictions and accuracy scores at the end.

Figure [5.2](#431834_2_En_5_Chapter.xhtml_Fig2) shows the results of applying the code.![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig2_HTML.png)

A graph of accuracy from 0.72 to 0.86 versus accuracy measurement methods such as S V M and decision tree. S V M has the highest accuracy score.

Fig. 5.2

Comparison of the methods using the accuracy metric

This process is one particular form of a general model selection technique called *cross-validation*. There are other kinds of cross-validation, such as *leave-one-out* or *K-fold cross-validation*.

*   In leave-one-out, given *N* samples, the model is trained with ![$$N-1$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq14.png) samples and tested with the remaining one. This is repeated *N* times, once per training sample and the result is averaged.

*   In K-fold cross-validation, the training set is divided into K nonoverlapping splits. K-1 splits are used for training and the remaining one used to assess the mean. This process is repeated *K* times leaving one split out each time. The results are then averaged.

## 5.4 What Is Learning?

Let us recall the two basic values defined in the last section. We talk of *training error* or in-sample error, ![$$E_{\text {in}}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq15.png), which refers to the error measured over all the observed data samples in the training set. We also talk of *test error* or *generalization error*, ![$$E_{\text {out}}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq16.png), as the error expected on unseen data [[2](#431834_2_En_5_Chapter.xhtml_CR2)].

We can empirically estimate the generalization error by means of cross-validation techniques and observe that:![$$\begin{aligned}E_{\text {out}} \ge E_{\text {in}}.\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ14.png)The goal of learning is to minimize the generalization error; but how can we guarantee this minimization using only training data?

From the above inequality it is easy to derive a couple of very intuitive ideas.

*   Because ![$$E_{\text {out}}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq17.png) is greater than or equal to ![$$E_{\text {in}}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq18.png), it is desirable to have![$$\begin{aligned}E_{\text {in}} \rightarrow 0.\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ15.png)
*   Additionally, we also want the training error behavior to track the generalization error so that if one minimizes the in-sample error the out-of-sample error follows, i.e.,![$$\begin{aligned}E_{\text {out}}\approx E_{\text {in}}.\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ16.png)

We can rewrite the second condition as![$$\begin{aligned}E_{\text {in}} \le E_{\text {out}} \le E_{\text {in}} + \varOmega ,\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ17.png)with ![$$\varOmega \rightarrow 0$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq19.png).

We would like to characterize ![$$\varOmega $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq20.png) in terms of our problem parameters, i.e., the number of samples (*N*), dimensionality of the problem (*d*), etc.

Statistical analysis offers an interesting characterization of this quantity^([^(39)](#fn39))![$$\begin{aligned}E_{\text {out}} \le E_{\text {in}}(C) + \mathcal {O}\big (\sqrt{\frac{\log {C}}{N}}\big ),\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ18.png)where *C* is a measure of the complexity of the model class we are using. Technically, we may also refer to this model class as the hypothesis space.

## 5.5 Learning Curves

Let us simulate the effect of the number of examples on the training and test errors for a given complexity. This curve is called the *learning curve*. We will focus for a moment in a more simple case. Consider the toy problem in Fig. [5.3](#431834_2_En_5_Chapter.xhtml_Fig3).![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig3_HTML.png)

A scatterplot of the toy problem data. It plots classifier values and several examples for training.

Fig. 5.3

Toy problem data

Let us take a classifier and vary the number of examples we feed it for training purposes, then check the behavior of the training and test accuracies as the number of examples grows. In this particular case, we will be using a decision tree with fixed maximum depth.

Observing the plot in Fig. [5.4](#431834_2_En_5_Chapter.xhtml_Fig4), we can see that:

*   As the number of training samples increases, both errors tend to the same value.

*   When we have few training data, the training error is very small but the test error is very large.

Now check the learning curve when the degree of complexity is greater in Fig. [5.5](#431834_2_En_5_Chapter.xhtml_Fig5). We simulate this effect by increasing the maximum depth of the tree.![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig4_HTML.png)

A line graph of error rate versus number of samples from 0 to 300. Two lines of test and train C equal to 5 are plotted.

Fig. 5.4

Learning curves (training and test errors) for a model with a high degree of complexity

![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig5_HTML.png)

A line graph of error rate versus the number of samples times 10 from 0 to 300\. Two lines of test and train C equal to1 are plotted.

Fig. 5.5

Learning curves (training and test errors) for a model with a low degree of complexity

And if we put both curves together, we have the results shown in Fig. [5.6](#431834_2_En_5_Chapter.xhtml_Fig6).![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig6_HTML.png)

A line graph of error rate versus the number of samples times 10 from 0 to 300\. Four lines of test and train C equal to 1 and 5 are plotted.

Fig. 5.6

Learning curves (training and test errors) for models with a low and a high degree of complexity

Although both show similar behavior, we can note several differences:

*   With a low degree of complexity, the training and test errors converge to the bias sooner/with fewer data.

*   Moreover, with a low degree of complexity, the error of convergence is larger than with increased complexity.

The value both errors converge towards is also called the *bias*; and the difference between this value and the test error is called the *variance*. The *bias/variance* decomposition of the learning curve is an alternative approach to the training and generalization view.

Let us now plot the learning behavior for a fixed number of examples with respect to the complexity of the model. We may use the same data but now we will change the maximum depth of the decision tree, which governs the complexity of the model.![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig7_HTML.png)

A line graph of error rate versus the complexity from 0 to 20\. Two lines of testing and training errors are plotted.

Fig. 5.7

Learning curves (training and test errors) for a fixed number of data samples, as the complexity of the decision tree increases

Observe in Fig. [5.7](#431834_2_En_5_Chapter.xhtml_Fig7) that as the complexity increases the training error is reduced; but above a certain level of complexity, the test error also increases. This effect is called *overfitting*. We may enact several cures for overfitting:

*   Observe that models are usually parameterized by some hyperparameters. Selecting the complexity is usually governed by some such parameters. Thus, we are faced with a model selection problem. A good heuristic for selecting the model is to choose the value of the hyperparameters that yields the smallest estimated test error. Remember that this can be done using cross-validation.

*   We may also change the formulation of the objective function to penalize complex models. This is called *regularization*. Regularization accounts for estimating the value of ![$$\varOmega $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq21.png) in our out-of-sample error inequality. In other words, it models the complexity of the technique. This usually becomes implicit in the algorithm but has huge consequences in real applications. The most common regularization strategies are as follows:

    *   L2 weight regularization: Adding an L2 penalization term to the weights of a weight-controlled model implies looking for solutions with small weight values. Intuitively, adding an L2 penalization term can be seen as a surrogate for the notion of smoothness. In this sense, a low complexity model means a very smooth model.

    *   L1 weight regularization: Adding an L1 regularization term forces sparsity in the weights of the model. In this sense, a low complexity model means a model with few components or few active terms.

    These terms are added to the objective function. They trade off with the error function in the objective and are governed by a hyperparameter. Thus, we still have to select this parameter by means of model selection.

*   We can use “ensemble techniques”. A third cure for overfitting is to use ensemble techniques. The best known are *bagging* and *boosting*.

## 5.6 Training, Validation and Test

Going back to our problem, we have to select a model and control its complexity according to the number of training data. In order to do this, we can start by using a model selection technique [[3](#431834_2_En_5_Chapter.xhtml_CR3)]. We have seen model selection before when we wanted to compare the performance of different classifiers. In that case, our best bet was to select the classifier with the smallest ![$${E}_{\text {out}}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq22.png). Analogous to model selection, we may think of selecting the best hyperparameters as choosing the classifier with parameters that performs the best. Thus, we may select a set of hyperparameter values and use cross-validation to select the best configuration.

The process of selecting the best hyperparameters is called *validation*. This introduces a new set into our simulation scheme; we now need to divide the data we have into three sets: training, validation, and test sets. As we have seen, the process of assessing the performance of the classifier by estimating the generalization error is called testing. And the process of selecting a model using the estimation of the generalization error is called validation. There is a subtle but critical difference between the two and we have to be aware of it when dealing with our problem.

*   Test data is used exclusively for assessing performance at the end of the process and will never be used in the learning process.^([^(40)](#fn40))

*   Validation data is used explicitly to select the parameters/models with the best performance according to an estimation of the generalization error. This is a form of learning.

*   Training data are used to learn the instance of the model from a model class.

In practice, we are just given training data, and in the most general case we explicitly have to tune some hyperparameter. Thus, how do we select the different splits?

How we do this will depend on the questions regarding the method that we want to answer:

*   Let us say that our customer asks us to deliver a classifier for a given problem. If we just want to provide the best model, then we may use cross-validation on our training dataset and select the model with the best performance. In this scenario, when we return the trained classifier to our customer, we know that it is the one that achieves the best performance. But if the customer asks about the expected performance, we cannot say anything.

    **A practical issue**: once we have selected the model, we use the complete training set to train the final model.

*   If we want to know about the performance of our model, we have to use unseen data. Thus, we may proceed in the following way:

1.  1.

    Split the original dataset into training and test data. For example, use ![$$30\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq23.png) of the original dataset for testing purposes. This data is held back and will only be used to assess the performance of the method.

2.  2.

    Use the remaining training data to select the hyperparameters by means of cross-validation.

3.  3.

    Train the model with the selected parameter and assess the performance using the test dataset.

**A practical issue**: Observe that by splitting the data into three sets, the classifier is trained with a smaller fraction of the data.

*   If we want to make a good comparison of classifiers but we do not care about the best parameters, we may use *nested cross-validation*. Nested cross-validation runs two cross-validation processes. An external cross-validation is used to assess the performance of the classifier and in each loop of the external cross-validation another cross-validation is run with the remaining training set to select the best parameters.

If we want to select the best complexity of a decision tree, we can use tenfold cross-validation checking for different complexity parameters. If we change the maximum depth of the method, we obtain the results in Fig. [5.8](#431834_2_En_5_Chapter.xhtml_Fig8).![](images/431834_2_En_5_Chapter/431834_2_En_5_Figy_HTML.png)

A 17-line code to create a 10-fold cross-validation set. It searches for a parameter and prints the accuracy scores at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig8_HTML.png)

A graph of accuracy versus complexity from 1 to 18\. A downward trend is plotted on the graph.

Fig. 5.8

Box plot showing accuracy for different complexities of the decision tree

Checking Fig. [5.8](#431834_2_En_5_Chapter.xhtml_Fig8), we can see that the best average accuracy is obtained by the fifth model, a maximum depth of 6\. Although we can report that the best accuracy is estimated to be found with a complexity value of 6, we cannot say anything about the value it will achieve. In order to have an estimation of that value, we need to run the model on a new set of data that are completely unseen, both in training and in model selection (the model selection value is positively biased). Let us put everything together. We will be considering a simple train_test split for testing purposes and then run cross-validation for model selection.![](images/431834_2_En_5_Chapter/431834_2_En_5_Figz_HTML.png)

A 22-line code to train and test split data. It creates a cross-validation set, searches for a parameter, and prints the accuracy scores at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figaa_HTML.png)

A code output prints the mean accuracy values from 0.8254832 to 0.78320988\. The selected model index is 3.

If we run the output of this code, we observe that the best accuracy is provided by the fourth model. In this example it is a model with complexity 5.^([^(41)](#fn41)) The selected model achieves a success rate of 0.83423816 in validation. We then train the model with the complete training set and verify its test accuracy.![](images/431834_2_En_5_Chapter/431834_2_En_5_Figab_HTML.png)

An 8-line code to train a model and test it with the test set. It prints the test accuracy score at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figac_HTML.png)

A code output prints the test accuracy score as 0.826086.

As expected, the value is slightly reduced; it achieves 0.82608. Finally, the model is trained with the complete dataset. This will be the model used in exploitation and we expect to at least achieve an accuracy rate of 0.82608.![](images/431834_2_En_5_Chapter/431834_2_En_5_Figad_HTML.png)

A 3-line code to train the final model. It prints d t dot fit X and Y values at the end.

## 5.7 Two Learning Models

Let us return to our problem and check the performance of different models. There are many learning models in the machine learning literature. However, in this short introduction we focus on two of the most important and pragmatically effective approaches^([^(42)](#fn42)): support vector machines (SVM) and random forests (RF).

### 5.7.1 Generalities Concerning Learning Models

Before going into some of the details of the models selected, let us check the components of any learning algorithm. In order to be able to learn, an algorithm has to define at least three components:

*   *The model class/hypothesis space* defines the family of mathematical models that will be used. The target decision boundary will be approximated from one element of this space. For example, we can consider the class of linear models. In this case our decision boundary will be a line if the problem is defined in ![$$\textbf{R}^2$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq24.png) and the model class is the space of all possible lines in ![$$\textbf{R}^2$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq25.png).

    Model classes define the geometric properties of the decision function. There are different taxonomies but the best known are the families of *linear* and *nonlinear* models. These families usually depend on some parameters; and the solution to a learning problem is the selection of a particular set of parameters, i.e., the selection of an instance of a model from the model class space. The model class space is also called the *hypothesis space*.

    The selection of the best model will depend on our problem and what we want to obtain from the problem. The primary goal in learning is usually to achieve the minimum error/maximum performance; but according to what else we want from the algorithm, we can come up with different algorithms. Other common desirable properties are interpretability, behavior when faced with missing data, fast training, etc.

*   *The problem model* formalizes and encodes the desired properties of the solution. In many cases, this formalization takes the form of an optimization problem. In its most basic instantiation, the problem model can be the *minimization of an error function*. The error function measures the difference between our model and the target. Informally speaking, in a classification problem it measures how “irritated” we are when our model misses the right label for a training sample. For example, in classification, the ideal error function is the *0–1 loss*. This function takes value 1 when we incorrectly classify a training sample and zero otherwise. In this case, we can interpret it by saying that we are only irritated by “one unit of irritation” when one sample is misclassified.

    The problem model can also be used to impose other constraints on our solution,^([^(43)](#fn43)) such as finding a smooth approximation, a model with a low degree of small complexity, a sparse solution, etc.

*   *The learning algorithm* is an optimization/search method or algorithm that, given a model class, fits it to the training data according to the error function. According to the nature of our problem there are many different algorithms. In general, we are talking about finding the minimum error approximation or maximum probable model. In those cases, if the problem is convex/quasi-convex we will typically use first- or second-order methods (i.e., gradient descent, coordinate descent, Newton’s method, interior point methods, etc.). Other searching techniques such as genetic algorithms or Monte Carlo techniques can be used if we do not have access to the derivatives of the objective function.

### 5.7.2 Support Vector Machines

SVM is a learning technique initially designed to fit a linear boundary between the samples of a binary problem, ensuring the maximum robustness in terms of tolerance to isotropic uncertainty. This effect is observed in Fig. [5.9](#431834_2_En_5_Chapter.xhtml_Fig9). Note that the boundary displayed has the largest distance to the closest point of both classes. Any other separating boundary will have a point of a class closer to it than this one. The figure also shows the closest points of the classes to the boundary. These points are called *support vectors*. In fact, the boundary only depends on those points. If we remove any other point from the dataset, the boundary remains intact. However, in general, if any of these special points is removed the boundary will change.![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig9_HTML.png)

A scatterplot of vector machine decision boundary and support vectors. It plots the maximum robustness in terms of tolerance to isotropic uncertainty.

Fig. 5.9

Support vector machine decision boundary and the support vectors

#### 5.7.2.1 A Brief Note on Deriving Hard Margin Support Vector Machines

In order to understand the model, we have to be able to approximately derive its formulation. For this purpose it is important to understand a couple of things about basic geometry of a hyperplane. A hyperplane in ![$$\textbf{R}^d$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq26.png) is defined as an affine combination of the variables: ![$$\pi \equiv a^Tx + b = 0$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq27.png). A hyperplane splits the space into two half-spaces. The evaluation of the equation of the hyperplane on any element belonging to one of the half-spaces is a positive value. It is a negative value for all the elements in the other half-space. The distance of a point ![$$x \in \textbf{R}^d$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq28.png) to the hyperplane ![$$\pi $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq29.png) is![$$\begin{aligned}d(x,\pi )=\frac{|a^Tx+b|}{\Vert a\Vert _2}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ19.png)Given a binary classification problem with training data ![$$\mathcal {D}=\{(x_i,y_i)\},\; i=1\dots N, \; y_i\in \{+1,-1\} $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq30.png), consider ![$$\mathcal {S} \subseteq \mathcal {D}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq31.png) the subset of all data points belonging to class ![$$+1$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq32.png), ![$$\mathcal {S}=\{x_i | y_i=+1\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq33.png), and ![$$\mathcal {R}=\{x_i | y_i=-1\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq34.png) its complement.Then the problem of finding a separating hyperplane consists of fulfilling the following constraints^([^(44)](#fn44))![$$\begin{aligned}a^Ts_i+b&gt;0\; \text {and}\; a^Tr_i+b&lt;0 \quad \forall s_i\in \mathcal {S}, r_i\in \mathcal {R}.\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ21.png)This is a *feasibility problem* and it is usually written in the following way in optimization standard notation:![$$\begin{aligned} \begin{aligned} \text {minimize} &amp;\quad 1\\ \text {subject to} &amp;\quad y_i (a^T x_i + b) \ge 1,\; \forall x_i \in \mathcal {D}\\ \end{aligned} \end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ22.png)The solution of this problem is not unique. Selecting the maximum margin hyperplane requires us to add a new constraint to our problem. Remember from the geometry of the hyperplane that the distance of any point to a hyperplane is given by: ![$$d(x,\pi )=\frac{a^Tx+b}{\Vert a\Vert _2}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq35.png).

Recall also that we want positive data to be beyond value 1 and negative data below ![$$-1$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq36.png). Thus, what is the distance value we want to maximize?

The positive point closest to the boundary is at ![$$1/\Vert a\Vert _2$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq37.png) and the negative point closest to the boundary data point is also at ![$$1/\Vert a\Vert _2$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq38.png). Thus, data points from different classes are at least ![$$2/\Vert a\Vert _2$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq39.png) apart.

Recall that our goal is to find the separating hyperplane with maximum margin, i.e., with maximum distance between elements in the different classes. Thus, we can complete the former formulation with our last requirement as follows:![$$\begin{aligned} \begin{aligned} \text {minimize} &amp;\quad \Vert a\Vert _2/2 \\ \text {subject to} &amp;\quad y_i (a^T x_i + b) \ge 1,\; \forall x_i \in \mathcal {D}\\ \end{aligned} \end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ23.png)This formulation has a solution as long as the problem is linearly separable.

In order to deal with misclassifications, we are going to introduce a new set of variables ![$$\xi _i$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq40.png), that represents the amount of violation in the *i*-th constraint. If the constraint is already satisfied, then ![$$\xi _i=0$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq41.png); while ![$$\xi _i&gt;0$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq42.png) otherwise. Because ![$$\xi _i$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq43.png) is related to the errors, we would like to keep this amount as close to zero as possible. This makes us introduce an element in the objective trade-off with the maximum margin.

The new model becomes:![$$\begin{aligned} \begin{aligned} \text {minimize} &amp;\quad \Vert a\Vert _2/2 + C \sum \limits _{i=1}^N \xi _i\\ \text {subject to} &amp;\quad y_i (a^T x_i + b) \ge 1 - \xi _i,\; i=1\dots N\\ &amp;\quad \xi _i\ge 0 \end{aligned} \end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ24.png)where *C* is the trade-off parameter that roughly balances the rates of margin and misclassification. This formulation is also called *soft-margin SVM*.

The larger the *C* value is, the more importance one gives to the error, i.e., the method will be more accurate according to the data at hand, at the cost of being more sensitive to variations of the data.

The decision boundary of most problems cannot be well approximated by a linear model. In SVM, the extension to the nonlinear case is handled by means of kernel theory. In a pragmatic way, a kernel can be referred to as any function that captures the similarity between any two samples in the training set. The kernel has to be a positive semi-definite function as follows:

*   *Linear kernel*:![$$\begin{aligned}k(x_i,x_j) = x_i^Tx_j\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ25.png)
*   *Polynomial kernel*:![$$\begin{aligned}k(x_i,x_j) = (1+ x_i^Tx_j)^p\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ26.png)
*   *Radial Basis Function kernel*:![$$\begin{aligned}k(x_i,x_j) = e^{-\frac{\Vert x_i-x_j\Vert ^2}{2\sigma ^2}}\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ27.png)

Note that selecting a polynomial or a Radial Basis Function kernel means that we have to adjust a second parameter *p* or ![$$\sigma $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq44.png), respectively. As a practical summary, the SVM method will depend on two parameters ![$$(C,\gamma )$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq45.png) that have to be chosen carefully using cross-validation to obtain the best performance.

### 5.7.3 Random Forest

Random Forest (RF) is the other technique that is considered in this work. RF is an ensemble technique. Ensemble techniques rely on combining different classifiers using some aggregation technique, such as majority voting. As pointed out earlier, ensemble techniques usually have good properties for combating overfitting. In this case, the aggregation of classifiers using a voting technique reduces the variance of the final classifier. This increases the robustness of the classifier and usually achieves a very good classification performance. A critical issue in the ensemble of classifiers is that for the combination to be successful, the errors made by the members of the ensemble should be as uncorrelated as possible. This is sometimes referred to in the literature as the diversity of the classifiers. As the name suggests, the base classifiers in RF are decision trees.

#### 5.7.3.1 A Brief Note on Decision Trees

A decision tree is one of the most simple and intuitive techniques in machine learning, based on the divide and conquer paradigm. The basic idea behind decision trees is to partition the space into patches and to fit a model to a patch. There are two questions to answer in order to implement this solution:

*   How do we partition the space?

*   What model shall we use for each patch?

Tackling the first question leads to different strategies for creating decision tree. However, most techniques share the axis-orthogonal hyperplane partition policy, i.e., a threshold in a single feature. For example, in our problem “Does the applicant have a home mortgage?”. This is the key that allows the results of this method to be interpreted. In decision trees, the second question is straightforward, each patch is given the value of a label, e.g., the majority label, and all data falling in that part of the space will be predicted as such.

The RF technique creates different trees over the same training dataset. The word “random” in RF refers to the fact that only a subset of features is available to each of the trees in its building process. The two most important parameters in RF are the number of trees in the ensemble and the number of features each tree is allowed to check.

## 5.8 Ending the Learning Process

With both techniques in mind, we are going to optimize and check the results using nested cross-validation. Scikit-learn allows us to do this easily using several model selection techniques. We will use a grid search, GridSearchCV (a cross-validation using an exhaustive search over all combinations of parameters provided).![](images/431834_2_En_5_Chapter/431834_2_En_5_Figae_HTML.png)

A code of a cross-validation exhaustive grid search technique. It prints the accuracy score and the confusion matrix at the end.

![](images/431834_2_En_5_Chapter/431834_2_En_5_Figaf_HTML.png)

A code output prints the classification accuracy as 0.856038647343\. A confusion matrix is given below.

The result obtained has a large error in the non-fully funded class (negative). This is because the default scoring for cross-validation grid-search is mean accuracy. Depending on our business, this large error in recall for this class may be unacceptable. There are different strategies for diminishing the impact of this effect. On the one hand, we may change the default scoring and find the parameter setting that corresponds to the maximum average recall. On the other hand, we could mitigate this effect by imposing a different weight on an error on the critical class. For example, we could look for the best parameterization such than one error on the critical class is equivalent to one thousand errors on the noncritical class. This is important in business scenarios where monetization of errors can be derived.

## 5.9 A Toy Business Case

Consider that clients using our service yield a profit of 100 units per client (we will use abstract units but keep in mind that this will usually be accounted in euros/dollars). We design a campaign with the goal of attracting investors in order to cover all non-fully funded loans. Let us assume that the cost of the campaign is ![$$\alpha $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq46.png) units per client. With this policy we expect to keep our customers satisfied and engaged with our service, so they keep using it. Analyzing the confusion matrix we can give precise meaning to different concepts in this campaign. The real positive set ![$$(TP+FN)$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq47.png) consists of the number of clients that are fully funded. According to our assumption, each of these clients generates a profit of 100 units. The total profit is ![$$100\cdot (TP+FN)$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq48.png). The campaign to attract investors will be cast considering all the clients we predict are not fully funded. These are those that the classifier predict as negative, i.e., ![$$(FN+TN)$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq49.png). However, the campaign will only have an effect on the investors/clients that are actually not funded, i.e., *TN*; and we expect to attract a certain fraction ![$$\beta $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq50.png) of them. After deploying our campaign, a simplified model of the expected profit is as follows:![$$\begin{aligned}100\cdot (TP+FN)-\alpha (TN+FN)+100\beta TN\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ28.png)When optimizing the classifier for accuracy, we do not consider the business needs. In this case, optimizing an SVM using cross-validation for different parameters of the *C* and ![$$\gamma $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq51.png), we have an accuracy of ![$$85.60\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq52.png) and a confusion matrix with the following values:![$$\begin{aligned}\begin{pmatrix}3371\. &amp;{} 590.\\ 6\. &amp;{} 173.\end{pmatrix}\ \end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ29.png)If we check how the profit changes for different values of ![$$\alpha $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq53.png) and ![$$\beta $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq54.png), we obtain the plot in Fig. [5.10](#431834_2_En_5_Chapter.xhtml_Fig10). The figure shows two hyperplanes. The horizontal plane is the expected profit if the campaign is not launched, i.e., ![$$100\cdot (TP+FN)$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq55.png). The other hyperplane represents the profit of the campaign for different values of ![$$\alpha $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq56.png) and ![$$\beta $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq57.png) using a particular classifier. Remember that the cost of the campaign is given by ![$$\alpha $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq58.png), and the success rate of the campaign is represented by ![$$\beta $$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq59.png). For the campaign to be successful we would like to select values for both parameters so that the profit of the campaign is larger than the cost of launching it. Observe in the figure that certain costs and attraction rates result in losses.![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig10_HTML.png)

A 3-D graph of campaign cost versus retention rate versus profit. The surfaces of two different campaigns are plotted on the graph.

Fig. 5.10

Surfaces for two different campaign and attraction factors. The horizontal plane corresponds to the profit if no campaign is launched. The slanted plane is the profit for a certain confusion matrix

We may launch different classifiers with different configurations and toy with different weights (2, 4, 8, 16) for elements of different classes in order to bias the classifier towards obtaining different values for the confusion matrix.^([^(45)](#fn45)) The weights define how much a misclassification in one class counts with respect to a misclassification in another. Figure [5.11](#431834_2_En_5_Chapter.xhtml_Fig11) shows the different landscapes for different configurations of the SVM classifier and RF.![](images/431834_2_En_5_Chapter/431834_2_En_5_Fig11_HTML.png)

Six 3-D graphs from A to F of campaign cost versus retention rate versus profit. The surfaces of several campaigns with different investor attraction rates are plotted on the graphs.

Fig. 5.11

3D surfaces of the profit obtained for different classifiers and configurations of retention campaign cost and retention rate. **a** RF, **b** SVM with the same cost per class, **c** SVM with double cost for the target class, **d** SVM with a cost for the target class equal to 4, **e** SVM with a cost for the target class equal to 8, **f** SVM with a cost for the target class equal to 16

In order to frame the problem, we consider a very successful campaign with a ![$$60\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq60.png) investor attraction rate. We can ask several questions in this scenario:

*   What is the maximum amount to be spent on the campaign?

*   How much will I gain?

*   From all possible configurations of the classifier, which is the most profitable?

*   Is it the one with the best accuracy?

Checking the values in Fig. [5.11](#431834_2_En_5_Chapter.xhtml_Fig11), we find the results collected in Table [5.1](#431834_2_En_5_Chapter.xhtml_Tab1). Observe that the most profitable campaign with ![$$60\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq61.png) corresponds to a classifier that considers the cost of mistaking a sample from the non-fully funded class eight times larger than the one from the other class. Observe also that the accuracy in that case is much worse than in other configurations.

The take-home idea of this section is that business needs are often not aligned with the notion of accuracy. In such scenarios, the confusion matrix values have specific meanings. This must be taken into account when tuning the classifier.

## 5.10 Conclusion

In this chapter we have seen the basics of machine learning and how to apply learning theory in a practical case using Python. The example in this chapter is a basic one in which we can safely assume the data are independent and identically distributed, and that they can be readily represented in vector form. However, machine learning may tackle many more different settings. For example, we may have different target labels for a single example; this is called multilabel learning. Or, data can come from streams or be time dependent; in these settings, sequential learning or sequence learning can be the methods of choice. Moreover, each data example can be a non-vector or have a variable size, such as a graph, a tree, or a string. In such scenarios kernel learning or structural learning may be used. During these last years we are also seeing the revival of neural networks under the name of deep learning and achieving impressive results in different domains such as computer vision or natural language processing. Nonetheless, all of these methods will behave as explained in this chapter and most of the lessons learned here can be readily applied to these techniques.Table 5.1

Different configurations of classifiers and their respective profit rates and accuracies

|   | Max profit rate (%) | Profit rate at ![$$60\%$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq62.png) (%) | Accuracy (%) |
| --- | --- | --- | --- |
| Random forest | 4.41 | 2.41 | 87.87 |
| SVM ![$$\{1:1\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq63.png) | 4.59 | 2.54 | 85.60 |
| SVM ![$$\{1:2\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq64.png) | 4.52 | 2.50 | 85.60 |
| SVM ![$$\{1:4\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq65.png) | 4.30 | 2.28 | 83.81 |
| SVM ![$$\{1:8\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq66.png) | 10.69 | 3.57 | 52.51 |
| SVM ![$$\{1:16\}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_IEq67.png) | 10.68 | 2.88 | 41.40 |

Acknowledgements

This chapter was co-written by Oriol Pujol and Petia Radeva.

Footnotes[1](#431834_2_En_5_Chapter.xhtml_Fn1_source)[2](#431834_2_En_5_Chapter.xhtml_Fn2_source)[3](#431834_2_En_5_Chapter.xhtml_Fn3_source)[4](#431834_2_En_5_Chapter.xhtml_Fn4_source)[5](#431834_2_En_5_Chapter.xhtml_Fn5_source)[6](#431834_2_En_5_Chapter.xhtml_Fn6_source)[7](#431834_2_En_5_Chapter.xhtml_Fn7_source)[8](#431834_2_En_5_Chapter.xhtml_Fn8_source)[9](#431834_2_En_5_Chapter.xhtml_Fn9_source)[10](#431834_2_En_5_Chapter.xhtml_Fn10_source)[11](#431834_2_En_5_Chapter.xhtml_Fn11_source)[12](#431834_2_En_5_Chapter.xhtml_Fn12_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_6](https://doi.org/10.1007/978-3-031-48956-3_6)

# 6. Regression Analysis

Laura Igual^([1](#431834_2_En_6_Chapter.xhtml_Aff20) [ ](#431834_2_En_6_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_6_Chapter.xhtml_Aff21) [ ](#431834_2_En_6_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)

## 6.1 Introduction

In this chapter, we introduce *regression analysis* and some of its applications in data science. Regression is related to how to make predictions about real-world quantities such as, for instance, the predictions alluded to in the following questions. How does sales volume change with changes in price? How is sales volume affected by the weather? How does the title of a book affect its sales? How does the amount of a drug absorbed vary with the patient’s body weight; and does this relationship depend on blood pressure? At what time should I go home to avoid traffic jams? What is the chance of rain on the next two Mondays; and what is the expected temperature?

All these questions have a common structure: they ask for a *response* that can be expressed as a combination of one or more (independent) *variables* (also called *covariates*, *predictors* or *regressors*). The role of regression is to build a model to predict the response from the covariates. This process involves the transition *from data to model*.

More specifically, the model can be useful in different tasks, such as the following: (1) understanding the behavior of data (the relation between the response and the variables), (2) predicting data values (whether continuous or discrete), and (3) finding important predictors.

In order to understand how a regression model can be suitable for tackling these tasks, we will introduce three practical cases for which we use three real datasets and solve different questions. These practical cases will motivate *simple linear regression*, *multiple linear regression*, and *logistic regression*, as presented in the following sections.

## 6.2 Linear Regression

The objective of performing a regression is to build a model to express the relation between the response ![$${\textbf {y}} \in \mathbb {R}^n$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq1.png) and a combination of one or more (independent) variables or predictors ![$${\textbf {x}}_i \in \mathbb {R}^n$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq2.png). The model allows us to predict the response ![$${\textbf {y}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq3.png) from the predictors. The simplest model which can be considered is a *linear model*, where the response ![$${\textbf {y}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq4.png) depends linearly on the *d* predictors ![$${\textbf {x}}_i$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq5.png):![$$\begin{aligned} {\textbf {y}} = a_0 + a_1 {\textbf {x}}_1 + \dots + a_d {\textbf {x}}_{d}. \end{aligned}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ1.png)(6.1)The variables ![$$a_i$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq6.png) are termed the *parameters* or *coefficients* of the model and he parameter ![$$a_0$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq7.png) is called the *intercept* or the *constant term*.This equation can be rewritten in a more compact (matricial) form: ![$$ {\textbf {y}} = {\textbf {X}} {\textbf {w}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq8.png), where![$${\textbf {y}} = \left( \begin{array}{c} y_1 \\ y_2 \\ \vdots \\ y_n \end{array} \right) , {\textbf {X}} = \left( \begin{array}{c} x_{11} \dots x_{1d} \\ x_{21} \dots x_{2d}\\ \vdots \\ x_{n1} \dots x_{nd} \end{array} \right) , {\textbf {w}} = \left( \begin{array}{c} a_1 \\ a_2 \\ \vdots \\ a_d \end{array} \right) .$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ3.png)In the matricial form we add a constant term by changing the matrix ![$${\textbf {X}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq9.png) to ![$$({\textbf {1}},{\textbf {X}}).$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq10.png)

*Linear regression* is the technique for creating these linear models and Eq. ([6.1](#431834_2_En_6_Chapter.xhtml_Equ1)) is called *multiple linear regression model* since it has multiple (*d*) variables, in contrast to the *simple* linear regression model.

### 6.2.1 Simple Linear Regression Model

*Simple linear regression* considers *n* samples of a single variable ![$${\textbf {x}} \in \mathbb {R}^n$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq11.png) and describes the relationship between the variable and the response with the model:![$$\begin{aligned} {\textbf {y}} = a_0 + a_1 {\textbf {x}}, \end{aligned}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ2.png)(6.2)With simple linear regression we describe the relationship between the variable and the response with a straight line. The constant ![$$a_0$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq12.png) is necessary to do not force the model to pass through the origin (0, 0). The value of this constant is equal to the value at which the line crosses the ![$${\textbf {y}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq13.png)-axis. This value is not interpretable. For example, if we have the regression between ![$${\textbf {x}}=$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq14.png) height and ![$${\textbf {y}}=$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq15.png) weight, it does not make sense to interpret the value of *y* when the height is 0, so it is not necessary to analyze this value (which will be negative, in this case).In the case of multiple linear regression, we extend this idea by fitting a *d*-dimensional hyperplane to our *d* variables, as defined in Eq. ([6.1](#431834_2_En_6_Chapter.xhtml_Equ1)).![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig1_HTML.png)

A multi-line graph and scatterplot of values from negative 2 to 2.5 versus values from negative 2 to 2.5\. It plots the concentration of dots with an increasing trend above, on, and below the 2 color gradient lines. A third color gradient line intersects them with a decreasing trend.

Fig. 6.1

Illustration of different simple linear regression models. Blue points correspond to a set of random points sampled from a univariate normal (Gaussian) distribution. Red, green and yellow lines are three different simple linear regression models

Given a set of samples ![$$({\textbf {x}},{\textbf {y}})$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq16.png), such as the set illustrated in Fig. [6.1](#431834_2_En_6_Chapter.xhtml_Fig1), we can create a linear model to explain the data, as in Eq. ([6.2](#431834_2_En_6_Chapter.xhtml_Equ2)). But how do we know which is the best model (best parameters) for this particular set of samples? See the three different models (straight lines in different colors) in Fig. [6.1](#431834_2_En_6_Chapter.xhtml_Fig1).

*Ordinary least squares* (OLS) is the simplest and most common *estimator* in which the parameters (*a*’s) are chosen to minimize the square of the distance between the predicted values and the actual values with respect to ![$$a_0, a_1$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq17.png):![$$ ||a_0 + a_1 {\textbf {x}} - {\textbf {y}} ||^2_2 = \sum _{j=1}^n (a_0+a_1 x_{1j} - y_j )^2.$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ4.png)This error expression is often called the *sum of squared errors of prediction* (SSE). The SSE function is quadratic in the parameters, ![$${\textbf {w}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq18.png), with positive-definite Hessian, and therefore this function possesses a unique global minimum at ![$$\hat{{\textbf {w}}}=(\hat{a}_0, \hat{a}_1)$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq19.png). The resulting model is represented as follows: ![$$\hat{{\textbf {y}}} = \hat{a}_0+\hat{a}_1 {\textbf {x}},$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq20.png) where the hats on the variables represent the fact that they are estimated from the data available.

Note that with SSE we are concerned with the y-axis distance, since it does not consider the error in the variables (x-axis). See Fig. [6.2](#431834_2_En_6_Chapter.xhtml_Fig2) for an illustration of the errors. The blue line is the result of the fitting and the black pointed lines correspond to the vertical errors which are minimized.

There are alternatives of errors-in-variables regression models as the *total least squares*. We can also minimize other criteria, such as the sum of absolute differences between the predicted values and the actual values (*sum of absolute errors* (SAE)):![$$ \sum _{j=1}^n |a_0+a_1 x_{1j} - y_j|,$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ5.png)with respect to ![$$a_0, a_1$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq21.png). In this case, far values are penalized less, as it can be seen in Fig. [6.2](#431834_2_En_6_Chapter.xhtml_Fig2) (orange line).![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig2_HTML.png)

A double-line graph of values from 0 to 20 versus values from 2 to 9. It plots 2 intersecting color gradient lines with an increasing trend and 6 minimized errors dotted lines. The lines intersect between 6 and 7 on the y-axis. The values are estimated.

Fig. 6.2

Fitting of a linear model minimizing the SSE (blue) and SAE (orange). The errors minimized with OLS are depicted with black pointed lines

OLS is a popular approach for several reasons. It makes it computationally cheap to calculate the coefficients. It is also easier to interpret than other more sophisticated models. In situations where the main goal is to understand a simple model in detail, rather than to estimate the response well, it can provide insight into what the model captures. Finally, in situations where there is a lot of noise, as in many real scenarios, it may be hard to find the true functional form, so a constrained model can perform quite well compared to a complex model which can be more affected by noise (overfitting).

### 6.2.2 Model Evaluation

On the one hand, as already explained in the previous chapter one of the key aspects of supervised machine learning is model evaluation and validation. In the regression problem there are two popular measures for evaluation of the model fitting: the coefficient of determination (![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq22.png)) of the model and the mean squared error (*MSE*).

The coefficient ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq23.png) is defined as:![$$R^2 = (1 - {\textbf {u}}/{\textbf {v}}).$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ6.png)The term ![$${\textbf {u}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq24.png) is the residual sum of squares:![$${\textbf {u}}=\sum ({\textbf {y}} - \widehat{{\textbf {y}}} )^2,$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ7.png)where ![$${{\textbf {y}}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq25.png) is the observed response and ![$$\widehat{{\textbf {y}}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq26.png) is the predicted response.And the term ![$${\textbf {v}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq27.png) is the total sum of squares:![$${\textbf {v}}=\sum ({\textbf {y}} - \bar{{\textbf {y}}})^2,$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ8.png)where ![$$\bar{{\textbf {y}}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq28.png) is the mean of the observed data.

The best possible score for ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq29.png) is 1.0 (when ![$${\textbf {u}}=0$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq30.png)): lower values are worse; and ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq31.png) is 0.0 when ![$${\textbf {u}}={\textbf {v}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq32.png). ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq33.png) provides a measure of how well the observed data is replicated by the model, based on the proportion of the total variance in the data that is explained by the model.

The *MSE* is defined as:![$$MSE = \frac{1}{n} \sum ({\textbf {y}} - \widehat{{\textbf {y}}} )^2.$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ9.png)On the other hand, as for any problem of supervised machine learning, after doing the fitting of a linear regression model we can do predictions. When you evaluate the predictive performance of your model, it is essential that the process is unbiased. You can not evaluate the predictive performance of a model with the same data you used for the fitting. You need to evaluate the model with fresh data that has not been seen by the model before. This can be accomplish by splitting your dataset before you use it into training-(validation)-test.

Finally, let’s try to answer the question: Could the coefficient ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq34.png) of a model be negative in some situation? The name R-squared can lead to confusion when answering this question. In fact, ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq35.png) can be negative if the model we fit is not correct, for instance, if it does not use a constant/intercept. In this case, we are assuming that the model passes through the origin (0, 0), therefore we are imposing a restriction on the model that prevents to obtain a good fitting. Note that ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq36.png) cannot be negative when a correct model (using constant/intercept) is being evaluated with the same data used for the evaluation and for the adjustment. Since the OLS will find a solution better than or equal to the mean of the observed data. However, ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq37.png) can be negative when we evaluate the model with data other than those used for the adjustment (test set).

### 6.2.3 Practical Case 1: Sea Ice Data and Climate Change

In this practical case, we pose the question: Is the climate really changing? More concretely, we want to show the effect of the climate change by determining whether the amount of sea ice (*area* or *extent*) has decreased over the years. Sea ice area refers to the total area covered by ice, whereas sea ice extent is the area of ocean with at least 15% sea ice. Reliable measurement of sea ice edges began with the satellite era in the late 1970s.

We will use the sea ice data from the National Snow & Ice Data Center^([^(46)](#fn46)) which provides measurements of the area and extend of sea ice at the poles over the last 36 years. The center has given access to the archived monthly Sea Ice Index images and data since 1979 [[1](#431834_2_En_6_Chapter.xhtml_CR1)]. Web-page instructions can be followed easily to access and download the files^([^(47)](#fn47)). The ASCII data files tabulate sea ice extent and area (in millions of square kilometers) by year for a given month.

In order to check whether there is an anomaly in the evolution of sea ice extent over recent years, we want to build a simple linear regression model and analyze the fitting; but before we need to perform several processing steps. First, we read the data, previously downloaded, and create a DataFrame (*Pandas*) as follows:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figa_HTML.png)

A screenshot has a snippet of a 3-line code with a text of in 1 within square brackets. It includes functions of ice = p d dot read underscore c s v, d e l i m underscore white space = true, print, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figb_HTML.png)

A screenshot has a snippet of a 1-line code with a text of out 1 within square brackets. It reads shape colon 424, 6 within parentheses.

For data cleaning, we check the values of all the fields to detect any potential error. We find that there is a ‘−9999’ value in the data_type field which should contain ‘Goddard’ or ‘NRTSI-G’ (the type of the input dataset). So we can easily clean the data, removing these instances.![](images/431834_2_En_6_Chapter/431834_2_En_6_Figc_HTML.png)

A screenshot has a snippet of a 1-line code with a text of in 2 within square brackets. It reads ice 2 = ice ic dot data underscore type exclamation mark = minus 9999 in quotes, within square brackets.

Next, we visualize the data. The lmplot() function from the *Seaborn* toolbox is intended for exploring linear relationships of different forms in multidimensional datasets. For instance, we can illustrate the relationship between the month of the year (variable) and the extent (response) as follows:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figd_HTML.png)

A screenshot has a snippet of a 3-line code with a text of in 3 within square brackets. It includes functions of import seaborn, s n s dot l m plot, aspect, and others.

This outputs Fig. [6.3](#431834_2_En_6_Chapter.xhtml_Fig3). We can observe a monthly fluctuation of the sea ice extent, as would be expected for the different seasons of the year. We should normalize the data before performing the regression analysis to avoid this fluctuation and be able to study the evolution of the extent over the years. To capture the variation for a given interval of time (month), we can compute the mean for the ith interval of time (using the period from 1979 through 2014 for the mean extent) ![$$\mu _i$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq38.png), and subtract it from the set of extent values for that month ![$$\{e_j^i\}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq39.png). This value can be converted to a relative percentage difference by dividing it by the total average (1979–2014) ![$$\mu $$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq40.png), and then multiplying by 100:![$$\tilde{e}_j^i = 100*\frac{e_j^i - \mu _i}{\mu }, i=1,...,12.$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ10.png)We implement this normalization and plot the relationship again as follows:![](images/431834_2_En_6_Chapter/431834_2_En_6_Fige_HTML.png)

A screenshot has a snippet of an 8-line code with a text of in 4 within square brackets. It includes functions of grouped, month underscore means, month underscore variances, for i in range, ice 2 dot extent dot l o c, ice 2 dot m o, mean, and others.

The new output is in Fig. [6.4](#431834_2_En_6_Chapter.xhtml_Fig4). We now observe a comparable range of values for all months.![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig3_HTML.png)

A line plot and line graph of extent versus months. It plots a line with a decreasing trend from 15.8 on the y-axis and various line plots throughout the months. The line plot between months 8 and 10 on the x-axis has the highest data compared to others. All values are estimated.

Fig. 6.3

Ice extent data by month

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig4_HTML.png)

A positive and negative line plot and line graph of extent versus months. It plots a line with a linear trend from 0 on the y-axis and various line plots throughout the months. The line plot between months 8 and 10 on the x-axis has the highest data compared to others. All values are estimated.

Fig. 6.4

Ice extent data by month after the normalization

Next, the normalized values can be plotted for the entire time series to analyze the tendency. We compute the trend as a simple linear regression. We use the lmplot() function for visualizing linear relationships between the year (variable) and the extent (response).![](images/431834_2_En_6_Chapter/431834_2_En_6_Figf_HTML.png)

A screenshot has a snippet of a 2-line code with a text of in 5 within square brackets. It has functions of s n s dot l m plot, x, y, data, and aspect.

This outputs Fig. [6.5](#431834_2_En_6_Chapter.xhtml_Fig5) showing the regression model fitting the extent data. This plot has two main components. The first is a scatter plot, showing the observed data points. The second is a regression line, showing the estimated linear model relating the two variables. Because the regression line is only an estimate, it is plotted with a 95% confidence band to give an impression of the uncertainty in the model (using Bootstraping).In this figure, we can observe that the data show a long-term negative trend over years. The negative trend can be attributed to global warming, although there is also a considerable amount of variation from year to year.![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig5_HTML.png)

A positive and negative line plot and line graph of extent versus years. It plots a line with a decreasing trend from 10 on the y-axis and various line plots throughout the months. The line plot between the years 1995 and 2000 on the x-axis has the highest data compared to others. All values are estimated.

Fig. 6.5

Regression model fitting sea ice extent data for all months by year using lmplot

Up until here, we have qualitatively shown the linear regression using a useful visualization tool. We can also analyze the linear relationship in the data using the *Scikit-learn* library, which allows a quantitative evaluation. As was explained in the previous chapter, Scikit-learn provides an object-oriented interface centered around the concept of an estimator. The sklearn.linear_model.LinearRegression estimator sets the state of the estimator based on the training data using the function fit. Moreover, it allows the user to specify whether to fit an intercept term in the object construction. This is done by setting the corresponding constructor arguments of the estimator object as it is done in the next cell. During the fitting process, the state of the estimator is stored in instance attributes that have a trailing underscore (’_’). For example, the coefficients of a LinearRegression estimator are stored in the attribute coef_. We fit a regression model using years as variables (![$${\textbf {x}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq41.png)) and the extent values as the response (![$${\textbf {y}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq42.png)).![](images/431834_2_En_6_Chapter/431834_2_En_6_Figg_HTML.png)

A screenshot has a snippet of a 7-line code with a text of in 6 within square brackets. It includes functions of from s k learn dot linear underscore model, e s t, x, y, e s t dot fit, print, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figh_HTML.png)

A screenshot has a snippet of a 2-line code with a text of out 6 within square brackets. It includes the coefficients and intercept values. Coefficients has a negative value.

Estimators that can generate predictions provide an Estimator.predict method. In the case of regression, Estimator.predict will return the predicted regression values. The evaluation measures can provide a quantitative answer to the question we are facing: Is there a negative trend in the evolution of sea ice extent over recent years? We can perform this analysis for a particular month or for all months together, as done in the following lines:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figi_HTML.png)

A screenshot has a snippet of a 5-line code with a text of in 7 within square brackets. It includes functions of from s k learn import metrics, y underscore hat, print, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figj_HTML.png)

A screenshot has a snippet of a 3-line code with a text of out 7 within square brackets. It includes values for M S E, R square, and v a r extent.

The negative trend seen in Fig. [6.5](#431834_2_En_6_Chapter.xhtml_Fig5) is validated by the MSE value which is small, ![$$0.1\%$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq43.png), and the ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq44.png) value which is acceptable, given the variance of the data, 0.3%.

Given the model, we can also predict the extent value for the coming years. For instance, the predicted extent for January 2025 can be computed as follows:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figk_HTML.png)

A screenshot has a snippet of a 6-line code with a text of in 8 within square brackets. It includes functions of x = n p dot array, y underscore hat = model dot predict, j, y underscore hat, print, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figl_HTML.png)

A screenshot has a snippet of a 2-line code with a text of out 8 within square brackets. It includes the value of the prediction of extent for January 2025 in millions of square kilometers.

### 6.2.4 Polynomial Regression Model

Multiple linear regression may seem a very simple model, but even when the response depends on the variables in nonlinear ways, this model can still be used by considering nonlinear transformations ![$$\phi (\cdot )$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq45.png) of the variables:![$${\textbf {y}} = a_1 \phi ({\textbf {x}}_1) + \dots + a_d \phi ({\textbf {x}}_d)$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ11.png)This model is called *polynomial regression* and it is a popular nonlinear regression technique which models the relationship between the response and the variables as an *p*th order polynomial. The higher the order of the polynomial, the more complex the functions you can fit. However, using higher-order polynomial can involve *computational complexity* and *overfitting*. Overfitting occurs when a model fits the characteristics of the training data and loses the capacity to generalize from the seen to predict the unseen.

### 6.2.5 Regularization and Sparse Models

**L2 Regularization: Ridge Regression**

Ridge Regression penalizes the coefficients if they are too far from zero, thus enforcing them to be small in a continuous way. This way, it decreases model complexity while keeping all variables in the model. Given the set of samples ![$$({\textbf {X}},{\textbf {y}})$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq46.png), the objective of Ridge regression is to minimize:![$$ || {\textbf {X}} {\textbf {w}} - {\textbf {y}} ||^2_2 + \alpha || {\textbf {w}}||_2 = \sum _{i=0}^n \left( a_0 + \sum _{j=1}^d a_jx_{ij} - y_i\right) ^2 + \alpha \sum _{j=1}^d a_j^2 ,$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ12.png)where ![$$a_j$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq47.png) are the regression coefficients.

**L1 Regularization: Lasso Regression**

Often, in real problems, there are uninformative variables in the data which prevent proper modeling of the problem and thus, the building of a correct regression model. In such cases, a feature selection process is crucial to select only the informative features and discard non-informative ones. This can be achieved by sparse methods which use a regularization approach, such as *Lasso* (least absolute shrinkage and selection operator) to set some model coefficients to zero (thereby discarding those variables). Sparsity can be seen as an application of Occam’s razor: prefer simpler models to complex ones.

For that, Lasso regression adds a *L*1-norm regularization term to the sum of squared errors of prediction (SSE). Given the set of samples ![$$({\textbf {X}},{\textbf {y}})$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq48.png), the objective is to minimize:![$$ || {\textbf {X}} {\textbf {w}} - {\textbf {y}} ||^2_2 + \alpha || {\textbf {w}}||_1 = \sum _{i=0}^n \left( a_0 + \sum _{j=1}^d a_jx_{ij} - y_i\right) ^2 + \alpha \sum _{j=1}^d|a_j|$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ13.png)

### 6.2.6 Practical Case 2: Boston Housing Data and Price Prediction

In this practical case we want to solve the question: Can we predict the price of a new housing market given any of its attributes? We will use the Boston housing dataset from Scikit-learn, which provides recorded measurements of 13 attributes of housing markets around Boston, as well as the median house price. Once we load the dataset (506 instances), the description of the dataset can easily be shown by printing the field DESCR. The data (![$${\textbf {x}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq49.png)), feature names, and target (![$${\textbf {y}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq50.png)) are stored in other fields of the dataset.

**Task 1**: We first consider the task of predicting median house values in the Boston area using as the variable one of the attributes, for instance, LSTAT, defined as the “proportion of lower status of the population”.

We compute the histogram of the prices and use the lmplot() function from *Seaborn* visualization to show the linear relationships easily:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figm_HTML.png)

A screenshot has a snippet of several lines of code with a text of in 9 within square brackets. It includes functions of from s k learn import datasets, boston = datasets dot load underscore boston, X underscore boston y underscore boston, features, print, p l t dot h i s t, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fign_HTML.png)

A screenshot has a snippet of a 3-line code with a text of out 9 within square brackets. It includes the names and values of feature names and shape of data, respectively.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig6_HTML.png)

A histogram of count versus price in 1000 dollars in decreasing order. The price number 20 has the highest count compared to others.

Fig. 6.6

Histogram of the prices on the Boston Housing dataset

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig7_HTML.png)

A scatterplot of price versus l stat. It plots the concentration of dots with a decreasing trend above, on, and below the line. The line is plotted between 30 and 40 on the y-axis. The values are estimated.

Fig. 6.7

Scatter plot of Boston data (LSTAT versus price) and their linear relationship (using lmplot)

Figure [6.6](#431834_2_En_6_Chapter.xhtml_Fig6) show the histogram of the prices. In Fig. [6.7](#431834_2_En_6_Chapter.xhtml_Fig7), we can clearly see that the relationship between PRICE and LSTAT is nonlinear, since the straight line is a poor fit.

We can examine whether a better fit can be obtained by including higher-order terms. For example, a quadratic model. The lmplot function allows to easily change the order of the model as is done in the next code, which outputs Fig. [6.8](#431834_2_En_6_Chapter.xhtml_Fig8), where we observe a better fit.![](images/431834_2_En_6_Chapter/431834_2_En_6_Figo_HTML.png)

A screenshot has a snippet of a 2-line code with a text of in 10 within square brackets. It includes functions of s n s dot l m plot, x, y, data, order, and aspect.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig8_HTML.png)

A scatterplot of price versus L stat. It plots the concentration of dots above, on, and below the concave up, decreasing curve. The curve is plotted from 39 on the y-axis. The value is estimated.

Fig. 6.8

Scatter plot of Boston data (LSTAT versus price) and their polynomial relationship (using lmplot with order 2)

**More visualizations**. To study the relation among multiple variables in a dataset, there are different options. We can study the relationship between several variables in a dataset by using the functions corr and heatmap which allow to calculate a correlation matrix for a dataset and draw a *heat map* with the correlation values. The heat map is a matricial image which helps to interpret the correlations among variables. For the sake of visualization, in the next code, we do not consider all the 13 variables in the Boston housing data, but six: CRIM, per capita crime rate by town; INDUS, proportion of non-retail business acres per town; NOX, nitric oxide concentrations (parts per 10 million); RM, average number of rooms per dwelling; AGE, proportion of owner-occupied units built prior to 1940; and LSTAT.![](images/431834_2_En_6_Chapter/431834_2_En_6_Figp_HTML.png)

A screenshot has a snippet of a 4-line code with a text of in 11 within square brackets. It includes functions of features 2, d f underscore boston 2, c o r r mat, s n s dot heatmap, and others.

Figure [6.9](#431834_2_En_6_Chapter.xhtml_Fig9) shows a heat map representing the correlation between pairs of variables; specifically, the six variables selected and the price of houses. The color bar shows the range of values used in the matrix. This plot is a useful way of summarizing the correlation of several variables. It can be seen that LSTAT and RM are the variables that are most correlated (negatively and positively, respectively) with price.![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig9_HTML.png)

A correlation heatmap of various positive and negative values for price, l stat, age, R M, nox, indus, and crim in different color gradients. It has a color scale ranging from negative 0.6 to 0.8 on the right.

Fig. 6.9

Correlation plot: heat map representing the correlation between seven pairs of variables in the Boston housing dataset

Another good way to explore multiple variables is the *scatter plot* from Pandas. The scatter plot is a grid of plots of multiple variables one against the others, illustrating the relationship of each variable with the rest. For the sake of visualization, we do not consider all the variables, but just three: RM, AGE, and LSTAT in the following code:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figq_HTML.png)

A screenshot has a snippet of a 3-line code with a text of in 12 within square brackets. It includes functions of features 3, d f underscore boston 3, p d dot plotting dot scatter underscore matrix, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig10_HTML.png)

A 4 by 4 confusion scatterplot matrix for R M, age, l stat, and price. It plots 12 concentrations of dots with increasing and decreasing trends. It also plots 4 histograms diagonally with fluctuating, increasing, and decreasing trends.

Fig. 6.10

Scatter plot of Boston housing dataset

This code outputs Fig. [6.10](#431834_2_En_6_Chapter.xhtml_Fig10), where we obtain visual information concerning the density function for every variable, in the diagonal, as well as the scatter plots of the data points for pairs of variables. In the last column, we can appreciate the relation between the three variables selected and house prices. It can be seen that RM follows a linear relation with price; whereas AGE does not. LSTAT follows a higher-order relation with price. This plot gives us an indication of how good or bad every attribute would be as a variable in a linear model.

**Task 2**: We now consider predictions with all variables by fitting multiple linear regression models. We compare them and we analyze the coefficient values and how good the prediction results are.

For the evaluation of the prediction power of the model with new samples, we split the data into a training set and a testing set, and compute the linear regression score, which returns the coefficient of determination ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq51.png) of the prediction. We also calculate the MSE.![](images/431834_2_En_6_Chapter/431834_2_En_6_Figr_HTML.png)

A screenshot has a snippet of several lines of code with a text of in 13 within square brackets. It includes functions of from s k learn dot model underscore selection, from s k learn dot metrics, seed, X underscore boston y underscore boston, X underscore train, print, l r, l r dot fit, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figs_HTML.png)

A screenshot has a snippet of an 8-line code with a text of out 13 within square brackets. It includes various values for train and test sizes of X, train and test sizes of y, M S E, and R square score test.

We can see that all the coefficients obtained are different from zero, meaning that no variable is discarded. Next, we compare this result with the ones obtained with regularization and sparse models. First we build a Ridge model:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figt_HTML.png)

A screenshot has a snippet of several lines of code with a text of in 14 within square brackets. It includes functions of ridge, ridge dot fit, c o e f s underscore ridge, y underscore test underscore p r e d underscore ridge, m s e underscore ridge, r 2 score underscore ridge, print, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figu_HTML.png)

A screenshot has a snippet of a 6-line code with a text of out 14 within square brackets. It includes various values for intercept and c o e f s, M S E, and R square score.

TNow, we fil a sparse model (Lasso) which use the most important variables and discard the non-informative ones, forcing zero coefficients.![](images/431834_2_En_6_Chapter/431834_2_En_6_Figv_HTML.png)

A screenshot has a snippet of several lines of code with a text of in 15 within square brackets. It includes functions of lasso, lasso dot fit, c o e f s underscore lasso, y underscore test underscore p r e d underscore lasso, m s e underscore lasso, r 2 score underscore lasso, print, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figw_HTML.png)

A screenshot has a snippet of a 5-line code with a text of out 15 within square brackets. It includes various values for intercept and c o e f s, M S E, and R square score.

It can be seen that the result of the model fitting for a set of sparse coefficients is very similar than before (using all the variables), with the ![$$R^2$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq52.png) score going from 0.739 to 0.620 but discarding 3 variables.

**Data Standarization**. Let us now introduce the importance of the standarization of the data before the optimization.

There is a special type of Estimator called Transformer which transforms the input data—e.g. selects a subset of the features or extracts new features based on the original ones. One transformer that we will use here is sklearn.preprocessing.StandardScaler. This transformer centers each predictor in ![$${\textbf {X}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq53.png) to have zero mean and unit variance. In the next cell we compare the maximum, minimum, mean and variance values before and after this transformation:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figx_HTML.png)

A screenshot has a snippet of several lines of code with a text of in 16 within square brackets. It includes functions of from s k learn dot preprocessing, scaler x, x underscore train underscore norm, x underscore test underscore norm, print, n p dot max, n p dot v a r, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figy_HTML.png)

A screenshot has a snippet of several lines of code with a text of out 16 within square brackets. It includes various values for train and test max, m i n, mean, and v a r before transformation, and train and test max, m i n, mean, and v a r after transformation.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig11_HTML.png)

6 horizontal bar graphs of 14 variables in decreasing order titled c o e f s l r, c o e f s ridge, c o e f s lasso, c o e f s l r norm, c o e f s ridge norm, and c o e f s lasso norm, respectively. The highest values are recorded for nox and l stat. The lowest values are recorded for crim, z n, tax, age, indus, and B.

Fig. 6.11

Coefficients of the variables before (first row) and after (second row) the standardization

Figure [6.11](#431834_2_En_6_Chapter.xhtml_Fig11) shows a comparison of the coefficient values obtained with the three models (LR, Ridge and Lasso) without and with standarized variables. We can observe that the coefficient values have completely changed. According to the LASSO regression model, the non important variables were [‘CHAS’, ‘NOX’, ‘RM’] (before transformation) and [‘AGE’, ‘RAD’, ‘TAX’] (after transformation).

Moreover, based on the coefficient values of the LASSO result, we can emphasize that the most important factors for determining the price of a new market are ‘LSTAT’ (% lower status of the population), ‘RM’ (average number of rooms per dwelling) and ‘PTRATIO’ (pupil-teacher ratio by town) which has sense.

**Tuning Ridge and Lasso regressors**. Another important issue is how to choose the parameter values of the regularized regression models. We can do a tuning of the Ridge and Lasso regressors by varying the ![$$\alpha $$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq54.png) parameter values:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figz_HTML.png)

A screenshot has a snippet of several lines of code with a text of in 17 within square brackets. It includes functions of n underscore alphas, alphas, c o e f s underscore ridge, r 2 underscore ridge, for a in alphas, r e g r underscore ridge, r 2 underscore ridge dot append, r 2 underscore lasso, and others.

This outputs Fig. [6.12](#431834_2_En_6_Chapter.xhtml_Fig12) which shows the coefficient values (first row), as well as the regression scores (second row), as a function of the regularization parameter (![$$\alpha $$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq55.png)).![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig12_HTML.png)

2 multi-line graphs and 2 line graphs of weights versus alpha and r 2 versus alpha, respectively, for ridge and lasso coefficients and scores. The multi-line graphs plots the intersecting lines of 13 variables with a decreasing trend. The line graphs plot the lines as concave down, decreasing curves.

Fig. 6.12

Evolution of the coefficient values (first row) and the regression scores (second row) as a function of the regularization parameter (![$$\alpha $$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq56.png))

**Feature selection strategies**. There are also other strategies for feature selection. For instance, we can select the k ![$$=$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq57.png) 5 best features, according to the k highest scores, using the function SelectKBest from Scikit-learn:![](images/431834_2_En_6_Chapter/431834_2_En_6_Figaa_HTML.png)

A screenshot has a snippet of a 9-line code with a text of in 18 within square brackets. It includes functions of import s k learn dot feature underscore selection, selector, x underscore new underscore train, x underscore new underscore test, print, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figab_HTML.png)

A screenshot has a snippet of an 3-line code with a text of out 18 within square brackets. It includes functions of non important variables, relevant variables, and others.

The set of selected features is now different, since the criterion has changed. However, three of the most important features are among them: LSTAT, RM, and PTRATIO.

**Plots for the fitting evaluation**. In order to evaluate the predictions we can analyze two interesting plots:

*   A scatter plot of the observed values *y* versus the predicted value ![$$\hat{y}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq58.png)

*   A scatter plot of the residuals ![$$y_i - \hat{y}_i$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq59.png) versus ![$$\hat{y}_i$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq60.png).

In both cases we can add a line to show which would be the perfect result.![](images/431834_2_En_6_Chapter/431834_2_En_6_Figac_HTML.png)

A screenshot has a snippet of an 8-line code with a text of in 19 within square brackets. It includes functions of r e g = linear regression, r e g dot fit, y underscore p r e d, p l t dot scatter, p l t dot plot, p l t dot axis, and others.

The output is in Fig. [6.13](#431834_2_En_6_Chapter.xhtml_Fig13), where we can observe that the original prices are properly estimated by the predicted ones, except for the higher values, around $50.000 (points in the top right corner). Therefore, the model seem to be a good fitting except for the more expensive houses, which is consistent with the histogram shown in Fig. [6.6](#431834_2_En_6_Chapter.xhtml_Fig6).![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig13_HTML.png)

A scatterplot of predicted price versus true price. It plots the concentration of dots with an increasing trend above, on, and below the upward dashed line.

Fig. 6.13

Relation between true (x-axis) and predicted (y-axis) prices

![](images/431834_2_En_6_Chapter/431834_2_En_6_Figad_HTML.png)

A screenshot has a snippet of a 5-line code with a text of in 20 within square brackets. It includes functions of x underscore plot, p l t dot h lines, p l t dot title, p l t dot x label, p l t dot y label, and others.

Intuitively, if the model is good, then a plot of the residuals against the fitted values (![$$\hat{y}_i$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq61.png)) should look like noise. However, this is not the case in Fig. [6.14](#431834_2_En_6_Chapter.xhtml_Fig14) where there is a visible pattern related with the expensive houses.![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig14_HTML.png)

A residual plot of y minus y cap versus y cap. It plots the concentration of dots with a scattered trend above, on, and below the linear dashed line. The highest concentration of dots is between 10 and 30 on the x-axis. The values are estimated.

Fig. 6.14

Residual plot

**Statistical evaluation**. Finally, it is worth noting that we can work with statistical evaluation of a linear regression with the *OLS* toolbox of the *Stats Model* toolbox.^([^(48)](#fn48)) This toolbox is useful to study several statistics concerning the regression model. To know more about the toolbox, go to the Documentation related to Stats Models.

## 6.3 Logistic Regression

*Logistic regression* is a type of model of probabilistic statistical classification. It is used as a binary model to predict a binary response, the outcome of a categorical dependent variable (i.e., a class label), based on one or more variables.

The form of the logistic function is:![$$ f(x) = \frac{1}{1+e^{- \lambda x}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_Equ14.png)Fig. [6.15](#431834_2_En_6_Chapter.xhtml_Fig15) illustrates the logistic function with different values of ![$$\lambda $$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq62.png). This function is useful because it can take as its input any value from negative infinity to positive infinity, whereas the output is restricted to values between 0 and 1 and hence can be interpreted as a probability.![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig15_HTML.png)

A multi-line graph of values from 0 to 1 versus values from negative 10 to 10\. It plots the color gradient lines of lambda = 0.5, 1, and 3 as intersecting S-shaped curves.

Fig. 6.15

Logistic function for different lambda values

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig16_HTML.png)

A positive and negative multi-line graph of y versus x. It plots 3 intersecting color gradient lines where one follows a linear trend from 0.5 on the y-axis, one is a step curve with data points from 0 on the y-axis, and one is an upward slope between negative 1 and negative 0.5 on the y-axis. All values are estimated.

Fig. 6.16

Linear regression (blue) versus logistic regression (red) for fitting a set of data (black points) normally distributed across the 0 and 1 y-values

The set of samples (**X**, **y**), illustrated as black points in Fig. [6.16](#431834_2_En_6_Chapter.xhtml_Fig16), defines a fitting problem suitable for a logistic regression. The blue and red lines show the fitting result for linear and logistic models, respectively. In this case, a logistic model can clearly explain the data; whereas a linear model cannot.

### 6.3.1 Practical Case 3: Winning or Losing Football Team

Now, we pose the question: What number of goals makes a football team the winner or the loser? More concretely, we want to predict victory or defeat in a football match when we are given the number of goals a team scores. To do this we consider the set of results of the football matches from the Spanish league^([^(49)](#fn49)) and we build a classification model with it.

We first read the data file in a DataFrame and select the following columns in a new DataFrame: HomeTeam,AwayTeam, FTHG (home team goals), FTAG (away team goals), and FTR (H=home win, D=draw, A=away win). We then build a *d*-dimensional vector of variables with all the scores, ![$${\textbf {x}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq63.png), and a binary response indicating victory or defeat, ![$${\textbf {y}}$$](images/431834_2_En_6_Chapter/431834_2_En_6_Chapter_TeX_IEq64.png). For that, we create two extra columns containing W the number of goals of the winning team and L the number of goals of the losing team and we concatenate these data. Finally, we can compute and visualize a logistic regression model to predict the discrete value (victory or defeat) using these data.![](images/431834_2_En_6_Chapter/431834_2_En_6_Figae_HTML.png)

A screenshot has a snippet of several lines of code with a text of in 21 within square brackets. It includes functions of from s k learn dot linear underscore model, data, s = data, d e f my underscore f 1, return max, d e f my underscore f 2, return m i n, x 1, y 1, x 2, y 2, log r e g, and others.

![](images/431834_2_En_6_Chapter/431834_2_En_6_Fig17_HTML.png)

A double-line graph and scatterplot of victory 1 or defeat 0 versus the number of goals. It plots the overlapping and intersecting color gradient lines as a step curve and an S-shaped curve between 0 and 1 on the y-axis with 4 dots each at 0 and 1\. All values are estimated.

Fig. 6.17

Fitting of the logistic regression model (blue) and prediction of the logistic regression model (red) for the Spanish football league results

Figure [6.17](#431834_2_En_6_Chapter.xhtml_Fig17) shows a scatter plot with transparency so we can appreciate the overlapping in the discrete positions of the total numbers of victories and defeats. It also shows the fitting of the logistic regression model, in blue, and prediction of the logistic regression model, in red, for the Spanish football league results. With this information we can estimate that the cutoff value is 1\. This means that a team, in general, has to score more than one goal to win.

## 6.4 Conclusions

In this chapter, we have focused on regression analysis and the different Python tools that are useful for performing it. We have shown how regression analysis allows us to better understand data by means of building a model from it. We have formally presented four different regression models: simple linear regression, multiple linear regression, polynomial regression, and logistic regression. We have also emphasized the properties of sparse models in the selection of variables.

The different models have been used in three real problems dealing with different types of datasets. In these practical cases, we solve different questions regarding the behavior of the data, the prediction of data values (continuous or discrete), and the importance of variables for the model. In the first case, we showed that there is a decreasing tendency in the sea ice extent over the years, and we also predicted the amount of ice for the next 20 years. In the second case, we predicted the price of a market given a set of attributes and distinguished which of the attributes were more important in the prediction. Moreover, we presented a useful way to show the correlation between pairs of variables, as well as a way to plot the relationship between pairs of variables. In the third case, we faced the problem of predicting victory or defeat in a football match given the score of a team. We posed this problem as a classification problem and solved it using a logistic regression model; and we estimated the minimum number of goals a team has to score to win.

Acknowledgements

This chapter was co-written by Laura Igual and Jordi Vitriá.

Footnotes[1](#431834_2_En_6_Chapter.xhtml_Fn1_source)[2](#431834_2_En_6_Chapter.xhtml_Fn2_source)[3](#431834_2_En_6_Chapter.xhtml_Fn3_source)[4](#431834_2_En_6_Chapter.xhtml_Fn4_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_7](https://doi.org/10.1007/978-3-031-48956-3_7)

# 7. Unsupervised Learning

Laura Igual^([1](#431834_2_En_7_Chapter.xhtml_Aff20) [ ](#431834_2_En_7_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_7_Chapter.xhtml_Aff21) [ ](#431834_2_En_7_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsClusteringK-meansSpectral clusteringHierarchical clustering

## 7.1 Introduction

In machine learning, the problem of unsupervised learning is that of trying to find hidden structure in unlabeled data. Since the examples given to the learner are unlabeled, there is no error or reward signal to evaluate the goodness of a potential solution. This distinguishes unsupervised from supervised learning. Unsupervised learning is defined as the task performed by algorithms that learn from a training set of unlabeled or unannotated examples, using the features of the inputs to categorize them according to some geometric or statistical criteria.

Unsupervised learning encompasses many techniques that seek to summarize and explain key features or structures of the data. Many methods employed in unsupervised learning are based on data mining methods used to preprocess data. Most unsupervised learning techniques can be summarized as those that tackle the following four groups of problems:

*   *Clustering*: has as a goal to partition the set of examples into groups.

*   *Dimensionality reduction*: aims to reduce the dimensionality of the data. Here, we encounter techniques such as Principal Component Analysis (PCA), independent component analysis, and nonnegative matrix factorization.

*   *Outlier detection*: has as a purpose to find unusual events (e.g., a malfunction), that distinguish part of the data from the rest according to certain criteria.

*   *Novelty detection*: deals with cases when changes occur in the data (e.g., in streaming data).

The most common unsupervised task is clustering, which we focus on in this chapter.

## 7.2 Clustering

Clustering is a process of grouping similar objects together; i.e., to partition unlabeled examples into disjoint subsets of clusters, such that:

*   Examples within a cluster are similar (in this case, we speak of *high intraclass similarity*).

*   Examples in different clusters are different (in this case, we speak of *low interclass similarity*).

When we denote data as similar and dissimilar, we should define a measure for this similarity/dissimilarity. Note that grouping similar data together can help in discovering new categories in an unsupervised manner, even when no sample category labels are provided. Moreover, two kinds of inputs can be used for grouping:

(a) in *similarity-based clustering*, the input to the algorithm is an ![$$n \times n$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq1.png) *dissimilarity matrix* or *distance matrix*;

(b) in *feature-based clustering*, the input to the algorithm is an ![$$n \times D$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq2.png) *feature matrix* or *design matrix*, where *n* is the number of examples in the dataset and *D* the dimensionality of each sample.

Similarity-based clustering allows easy inclusion of domain-specific similarity, while feature-based clustering has the advantage that it is applicable to potentially noisy data.

Therefore, several questions regarding the clustering process arise.

*   What is a natural grouping among the objects? We need to define the “groupness” and the “similarity/distance” between data.

*   How can we group samples? What are the best procedures? Are they efficient? Are they fast? Are they deterministic?

*   How many clusters should we look for in the data? Shall we state this number a priori? Should the process be completely data driven or can the user guide the grouping process? How can we avoid “trivial” clusters? Should we allow final clustering results to have very large or very small clusters? Which methods work when the number of samples is large? Which methods work when the number of classes is large?

*   What constitutes a good grouping? What objective measures can be defined to evaluate the quality of the clusters?

There is not always a single or optimal answer to these questions. It used to be said that clustering is a “subjective” issue. Clustering will help us to describe, analyze, and gain insight into the data, but the quality of the partition depends to a great extent on the application and the analyst.

### 7.2.1 Similarity and Distances

To speak of similar and dissimilar data, we need to introduce a notion of the similarity of data. There are several ways for modeling of similarity. A simple way to model this is by means of a Gaussian kernel:![$$\begin{aligned}s(a,b) = e^{-\gamma d(a,b)}\end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ3.png)where *d*(*a*, *b*) is a metric function, and ![$$\gamma $$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq3.png) is a constant that controls the decay of the function. Observe that when ![$$a = b$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq4.png), the similarity is maximum and equal to one. On the contrary, when *a* is very different to *b*, the similarity tends to zero. The former modeling of the similarity function suggests that we can use the notion of distance as a surrogate. The most widespread distance metric is the *Minkowski distance*:![$$\begin{aligned} d(a,b)=\left( \sum _{i=1}^d |a_i-b_i|^p\right) ^{1/p} \end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ4.png)where *d*(*a*, *b*) stands for the distance between two elements ![$$a,b \in \mathbb {R}^d$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq5.png), *d* is the dimensionality of the data, and *p* is a parameter.The best-known instantiations of this metric are as follows:

*   when ![$$p=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq6.png), we have the *Euclidean distance*,

*   when ![$$p=1$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq7.png), we have the *Manhattan distance*, and

*   when ![$$p=\inf $$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq8.png), we have the *max-distance*. In this case, the distance corresponds to the component ![$$|a_i-b_i|$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq9.png) with the highest value.

### 7.2.2 What Is a Good Clustering? Defining Metrics to Measure Clustering Quality

When performing clustering, the question normally arises: How do we measure the quality of the clustering result? Note that in unsupervised clustering, we do not have groundtruth labels that would allow us to compute the accuracy of the algorithm. Still, there are several procedures for assessing quality. We find two families of techniques: those that allow us to compare clustering techniques, and those that check an specific properties of the clustering, for example “compactness”.

#### 7.2.2.1 Rand Index, Homogeneity, Completeness and V-Measure Scores

One of the best-known methods for comparing the results in clustering techniques in statistics is the *Rand index* or Rand measure (named after William M. Rand). The Rand index evaluates the similarity between two results of data clustering. Since in unsupervised clustering, class labels are not known, we use the Rand index to compare the coincidence of different clusterings obtained by different approaches or criteria. As an alternative, we later discuss the *Silhouette coefficient*: instead of comparing different clusterings, this evaluates the compactness of the results of applying a specific clustering approach.

Given a set of *n* elements ![$$S=\{o_1,\ldots ,o_n\}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq10.png), we can compare two partitions of *S*^([^(50)](#fn50)): ![$$X=\{X_1,\ldots ,X_r\}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq11.png), a partition of *S* into *r* subsets; and ![$$Y=\{Y_1,\ldots ,,Y_s\}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq12.png), a partition of *S* into *s* subsets. Let us use the annotations as follows:

*   *a* is the number of pairs of elements in *S* that are in the same subset in both *X* and *Y*;

*   *b* is the number of pairs of elements in *S* that are in different subsets in both *X* and *Y*;

*   *c* is the number of pairs of elements in *S* that are in the same subset in *X*, but in different subsets in *Y*; and

*   *d* is the number of pairs of elements in *S* that are in different subsets in *X*, but in the same subset in *Y*.

The Rand index, *R*, is defined as follows:![$$\begin{aligned} R=\frac{a+b}{a+b+c+d}, \end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ5.png)ensuring that its value is between 0 and 1.One of the problems of the Rand index is that when given two datasets with random labelings, it does not take a constant value (e.g., zero) as expected. Moreover, when the number of clusters increases it is desirable that the upper limit tends to the unity. To solve this problem, a form of the Rand index, called the *Adjusted Rand index*, is used that adjusts the Rand index with respect to chance grouping of elements. It is defined as follows:![$$\begin{aligned} AR=\frac{\left( {\begin{array}{c}n\\ 2\end{array}}\right) (a+d)-[ (a+b)(a+c)+(c+d)(b+d)]}{\left( {\begin{array}{c}n\\ 2\end{array}}\right) ^2 [ (a+b)(a+c)+(c+d)(b+d) ]}. \end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ6.png)Another way for comparing clustering results is the V-measure. Let us first introduce some concepts. We say that a clustering result satisfies a *homogeneity* criterion if all of its clusters contain only data points which are members of the same original (single) class. A clustering result satisfies a *completeness* criterion if all the data points that are members of a given class are elements of the same predicted cluster. Note that both scores have real positive values between 0.0 and 1.0, larger values being desirable. For example, if we consider two toy clustering sets (e.g., original and predicted) with four samples and two labels, we get:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figa_HTML.png)

Two lines of code. Line 1 reads, from s k learn import metrics. Line 2 prints the value for metrics dot homogeneity underscore score left parenthesis left square bracket 0, 0, 1, 1 right square bracket comma left square bracket 0, 0, 0, 0 right square bracket right parenthesis right parenthesis.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Figb_HTML.png)

A line of output 1 reads, 0.000.

The homogeneity is 0 since the samples in the predicted cluster 0 come from original cluster 0 and cluster 1.![](images/431834_2_En_7_Chapter/431834_2_En_7_Figc_HTML.png)

A line of code for input 2 prints metrics dot completeness underscore score left parenthesis left bracket 0, 0, 1, 1 right bracket, left bracket 1, 1, 0, 0 right bracket right parenthesis right parenthesis.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Figd_HTML.png)

A line for output 2 reads, 1.0

The completeness is 1 since all the samples from the original cluster with label 0 go into the same predicted cluster with label 1, and all the samples from the original cluster with label 1 go into the same predicted cluster with label 0.

However, how can we define a measure that takes into account the completeness as well as the homogeneity? The *V-measure* is the harmonic mean between the homogeneity and the completeness defined as follows:![$$\begin{aligned} v=2 * (\text{ homogeneity } * \text{ completeness})/(\text{ homogeneity }+\text{ completeness}). \end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ7.png)Note that this metric is not dependent of the absolute values of the labels: a permutation of the class or cluster label values will not change the score value in any way. Moreover, the metric is symmetric with respect to switching between the predicted and the original cluster label. This is very useful to measure the agreement of two independent label assignment strategies applied to the same dataset even when the real groundtruth is not known. If class members are completely split across different clusters, the assignment is totally incomplete, hence the V-measure is null:![](images/431834_2_En_7_Chapter/431834_2_En_7_Fige_HTML.png)

A line of code for input 3 prints the value of metrics dot v underscore measure underscore score left parenthesis left bracket 0, 0, 0, 0 right bracket left bracket 0, 1, 2, 3 right bracket right parenthesis right parenthesis.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Figf_HTML.png)

A line for output 3 reads, 0.000.

In contrast, clusters that include samples from different classes destroy the homogeneity of the labeling, hence:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figg_HTML.png)

A line of code for input 4 prints the value of metrics dot v underscore measure underscore score left parenthesis left bracket 0, 0, 1, 1 right bracket, left bracket 0, 0, 0, 0 right bracket right parenthesis right parenthesis.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Figh_HTML.png)

A line for output 4 reads, 0.000.

In summary, we can say that the advantages of the V-measure include that it has bounded scores: 0.0 means the clustering is extremely bad; 1.0 indicates a perfect clustering result. Moreover, it can be interpreted easily: when analyzing the V-measure, low completeness or homogeneity explain in which direction the clustering is not performing well. Furthermore, we do not assume anything about the cluster structure. Therefore, it can be used to compare clustering algorithms such as *K-means*, which assume isotropic blob shapes, with results of other clustering algorithms such as spectral clustering (see Sect. [7.2.3.2](#431834_2_En_7_Chapter.xhtml_Sec9)), which can find clusters with “folded” shapes. As a drawback, the previously introduced metrics are not normalized with regard to random labeling. This means that depending on the number of samples, clusters and groundtruth classes, a completely random labeling will not always yield the same values for homogeneity, completeness and hence, the V-measure. In particular, random labeling will not yield a zero score, and they will tend further from zero as the number of clusters increases. It can be shown that this problem can reliably be overcome when the number of samples is high, i.e., more than a thousand, and the number of clusters is less than 10\. These metrics require knowledge of the groundtruth classes, while in practice this information is almost never available or requires manual assignment by human annotators. Instead, as mentioned before, these metrics can be used to compare the results of different clusterings.

#### 7.2.2.2 Silhouette Score

An alternative to the former scores is to evaluate the final ‘shape’ of the clustering result. This is the underlying idea behind the Silhouette coefficient. It is defined as a function of the intracluster distance of a sample in the dataset, *a* and the nearest-cluster distance, *b* for each sample.^([^(51)](#fn51)) Later, we will discuss different ways to compute the distance between clusters. The Silhouette coefficient for a sample *i* can be written as follows:![$$\begin{aligned} Silhouette (i) =\frac{b - a}{ \max (a, b)}. \end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ8.png)Hence, if the Silhouette *s*(*i*) is close to 0, it means that the sample is on the border of its cluster and the closest one from the rest of the dataset clusters. A negative value means that the sample is closer to the neighbor cluster. The average of the Silhouette coefficients of all samples of a given cluster defines the “goodness” of the cluster. A high positive value i.e., close to 1 would mean a compact cluster, and vice versa. And the average of the Silhouette coefficients of all clusters gives idea of the quality of the clustering result. Note that the Silhouette coefficient only makes sense when the number of labels predicted is less than the number of samples clustered.

The advantage of the Silhouette coefficient is that it is bounded between ![$$-1$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq13.png) and ![$$+1$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq14.png). Moreover, it is easy to show that the score is higher when clusters are dense and well separated; a logical feature when speaking about clusters. Furthermore, the Silhouette coefficient is generally higher when clusters are compact.

### 7.2.3 Taxonomies of Clustering Techniques

Within different clustering algorithms, one can find *soft partition* algorithms, which assign a probability of the data belonging to each cluster, and also *hard partition* algorithms, where each data point is assigned precise membership of one cluster. A typical example of a soft partition algorithm is the Mixture of Gaussians [[1](#431834_2_En_7_Chapter.xhtml_CR1)], which can be viewed as a density estimator method that assigns a confidence or probability to each point in the space. A Gaussian mixture model is a probabilistic model that assumes all the data points are generated from a mixture of a finite number of Gaussian distributions with unknown parameters. The universally used generative unsupervised clustering using a Gaussian mixture model is also known as *EM Clustering*. Each point in the dataset has a soft assignment to the *K* clusters. One can convert this soft probabilistic assignment into membership by picking out the most likely clusters (those with the highest probability of assignment).

An alternative to soft algorithms are the *hard partition* algorithms, which assign a unique cluster value to each element in the feature space. According to the grouping process of the hard partition algorithm, there are two large families of clustering techniques:

*   *Partitional algorithms*: these start with a random partition and refine it iteratively. That is why sometimes these algorithms are called “flat” clustering. In this chapter, we will consider two partitional algorithms in detail: K-means and *spectral clustering*.

*   *Hierarchical algorithms*: these organize the data into hierarchical structures, where data can be agglomerated in the bottom-up direction, or split in a top-down manner. In this chapter, we will discuss and illustrate *agglomerative clustering*.

A typical hard partition algorithm is K-means clustering. We will now discuss it in some detail.

#### 7.2.3.1 K-Means Clustering

K-means algorithm is a hard partition algorithm with the goal of assigning each data point to a single cluster. K-means algorithm divides a set of *n* samples *X* into *k* disjoint clusters ![$$c_i, i=1,\ldots , k$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq15.png), each described by the mean ![$$\mu _i$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq16.png) of the samples in the cluster. The means are commonly called cluster *centroids*. The K-means algorithm assumes that all *k* groups have equal variance.

K-means clustering solves the following minimization problem:![$$\begin{aligned} \arg min_c \sum _{j=1}^k \sum _{x \in c_j} d(x,\mu _j)=\arg min_c \sum _{j=1}^k \sum _{x \in c_j} ||x - \mu _j||_2^2 \end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ1.png)(7.1)where ![$$c_i$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq17.png) is the set of points that belong to cluster *i* and ![$$\mu _i$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq18.png) is the center of the class ![$$c_i$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq19.png). K-means clustering objective function uses the square of the Euclidean distance ![$$d(x,\mu _j)=||x - \mu _j||^2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq20.png), that is also referred to as the *inertia* or *within-cluster sum-of-squares*. This problem is not trivial to solve (in fact, it is NP-hard problem), so the algorithm only hopes to find the global minimum, but may become stuck at a different solution.In other words, we may wonder whether the centroids should belong to the original set of points:![$$\begin{aligned} inertia=\sum _{i=0}^n min_{\mu _j \in c}(||x_i - \mu _j ||^2)). \end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ2.png)(7.2)*The K-means algorithm*, also known as Lloyd’s algorithm, is an iterative procedure that searches for a solution of the *K*-means clustering problem and works as follows. First, we need to decide the number of clusters, *k*. Then we apply the following procedure:

1.  1.

    Initialize (e.g., randomly) the *k* cluster centers, called *centroids*.

2.  2.

    Decide the class memberships of the *n* data samples by assigning them to the nearest-cluster centroids (e.g., the center of gravity or mean).

3.  3.

    Re-estimate the *k* cluster centers, ![$$c_i$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq21.png), by assuming the memberships found above are correct.

4.  4.

    If none of the *n* objects changes its membership from the last iteration, then exit. Otherwise go to step 2.

Let us illustrate the algorithm in Python. First, we will create three sample distributions:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figi_HTML.png)

A multi-line code for input 5\. Line 1, import numpy as n p. Line 2, MAX N = 40\. Variables X and Y are assigned with concatenate functions.

The sample distributions generated are shown in Fig. [7.1](#431834_2_En_7_Chapter.xhtml_Fig1) (left). However, the algorithm is not aware of their distribution. Figure [7.1](#431834_2_En_7_Chapter.xhtml_Fig1) (right) shows what the algorithm sees. Let us assume that we expect to have three clusters (![$$k=3$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq22.png)) and apply the K-means command from the Scikit-learn library:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figj_HTML.png)

A multi-line code for input 6\. Line 1, from s k learn dot cluster import K means. Line 2, K = 3\. Line 3, c l f= K Means left parenthesis init = random, n underscore clusters = K right parenthesis. Line 4, c l f dot fix left parenthesis X right parenthesis.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Figk_HTML.png)

A line of output 6 displays the values for copy underscore x, init, max underscore iter, n underscore clusters, n underscore init, n underscore jobs, precompute underscore distance, random underscore state, tol, and verbose.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig1_HTML.png)

Two scatterplots. 1\. It is titled, data as were generated. It has points grouped under 3 clusters. Each cluster is represented by a different color. 2\. It is titled, data as the algorithm sees them. It has the same points as in the first scatterplot but the points here are in 1 color.

Fig. 7.1

Initial samples as generated (left), and samples seen by the algorithm (right)

Each clustering algorithm in Scikit-learn is used as follows. First, an object from the clustering technique is instantiated. Then we can use the fit method to adjust the learning parameters. We also find the method predict that, given new data, returns the cluster they belong to. For the class, the labels over the training data can be found in the labels_ attribute or alternatively they can be obtained using the predict method.

How many “mis-clusterings” do we have? In order to see this, we tessellate the space and color all grid points from the same cluster with the same color. Then, we overlay the initial sample distributions (see Fig. [7.2](#431834_2_En_7_Chapter.xhtml_Fig2)). In the ideal case, we expect that in each partitioned subspace the sample points are of the same color. However, as shown in Fig. [7.2](#431834_2_En_7_Chapter.xhtml_Fig2), the resulting clustering represented in the figure by the color subspace in gray does not usually coincide exactly with the initial distribution represented by the color of the data. For example, in the same figure, if most of the blue points belong to the same cluster, there are a few ones that belong to the space occupied by the green data.![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig2_HTML.png)

A graph titled, final result of K-means, with three partitions. It has dots separated into three clusters. Each cluster is represented by a color, and each cluster stays in a partition.

Fig. 7.2

Original samples (dots) generated by 3 distributions and the partition of the space according to the K-means clustering

When computing the Rand index, we get:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figl_HTML.png)

A line of code for input 7 prints the adjusted random index. The value is stored in metrics dot adjusted underscore rand underscore score left parenthesis y dot ravel left and right parentheses, c l f dot labels underscore right parenthesis right parenthesis.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Figm_HTML.png)

A line of code for output 7 reads, the adjusted rand index is 0.66.

Taking into account that the Adjusted Rand index belongs to the interval [0, 1], the result of 0.66 in our example means that although most of the clusters were discovered, not 100% of them were; as confirmed by Fig. [7.2](#431834_2_En_7_Chapter.xhtml_Fig2).The inertia can be seen as a measure of how internally coherent the clusters are. Several issues should be taken into account:

*   The inertia assumes that clusters are isotropic and convex, since the Euclidean distance is applied, which is isotropic with regard to the different dimensions of the data. However, we cannot expect that the data fulfill this assumption by default. Hence, the K-means algorithm responds poorly to elongated clusters or manifolds with irregular shapes.

*   The algorithm may not ensure convergence to the global minimum. It can be shown that K-means will always converge to a local minimum of the inertia (Eq. ([7.2](#431834_2_En_7_Chapter.xhtml_Equ2))). It depends on the random initialization of the seeds, but some seeds can result in a poor convergence rate, or convergence to suboptimal clustering. To alleviate the problem of local minima, the K-means computation is often performed several times, with different centroid initializations. One way to address this issue is the k-means++ initialization scheme, which has been implemented in Scikit-learn (use the init=’kmeans++’ parameter). This parameter initializes the centroids to be (generally) far from each other, thereby probably leading to better results than random initialization.

*   This algorithm requires the number of clusters to be specified. Different heuristics can be applied to predetermine the number of seeds of the algorithm.

*   It scales well to a large number of samples and has been used across a large range of application areas in many different fields.

In summary, we can conclude that K-means has the advantages of allowing the easy use of heuristics to select good seeds; initialization of seeds by other methods; multiple points to be tried. However, in contrast, it still cannot ensure that the local minima problem is overcome; it is iterative and hence slow when there are a lot of high-dimensional samples; and it tends to look for spherical clusters.

#### 7.2.3.2 Spectral Clustering

Up to this point, the clustering procedure has been considered as a way to find data groups following a notion of compactness. Another way of looking at what a cluster is provided by connectivity (or similarity). Spectral clustering [[2](#431834_2_En_7_Chapter.xhtml_CR2)] refers to a family of methods that use spectral techniques. Specifically, these techniques are related to the eigendecomposition of an affinity or similarity matrix and solve the problem of clustering according to the connectivity of the data. Let us consider an ideal similarity matrix of two clear sets.

Let us denote the similarity matrix, *S*, as the matrix ![$$S_{ij}=s(x_i,x_j)$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq23.png) which gives the similarity between observations ![$$x_i$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq24.png) and ![$$x_j$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq25.png). Remember that we can model similarity using the Euclidean distance, ![$$d(x_i,x_j) = || x_i - x_j ||^2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq26.png), by means of a Gaussian Kernel as follows:![$$\begin{aligned}s(x_i,x_j)=exp(-\alpha ||x_i - x_j||^2),\end{aligned}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_Equ9.png)where ![$$\alpha $$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq27.png) is a parameter. We expect two points from different clusters to be far away from each other. However, if there is a sequence of points within the cluster that forms a “path” between them, this also would lead to big distance among some of the points from the same cluster. Hence, we define an affinity matrix *A* based on the similarity matrix *S*, where *A* contains positive values and is symmetric. This can be done, for example, by applying a k-nearest neighbor that builds a graph connecting just the *k* closest data points. The symmetry comes from the fact that ![$$A_{ij}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq28.png) and ![$$A_{ji}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq29.png) give the distance between the same points. Considering the affinity matrix, the clustering can be seen as a graph partition problem, where connected graph components correspond to clusters. The graph obtained by spectral clustering will be partitioned so that graph edges connecting different clusters have low weights, and vice versa. Furthermore, we define a degree matrix *D*, where each diagonal value is the degree of the respective graph node and all other elements are 0\. Finally, we can compute the unnormalized graph Laplacian (![$$U=D-A$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq30.png)) and/or a normalized version of the Laplacian (*L*), as follows:

*   *– Simple Laplacian:* ![$$L=I-D^{-1}A$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq31.png), which corresponds to a random walk, being ![$$D^{-1}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq32.png) the transition matrix. Spectral clustering obtains groups of nodes such that the random walk corresponds to seldom transitions from one group to another.

*   *– Normalized Laplacian:* ![$$L=D^{-\frac{1}{2}}UD^{-\frac{1}{2}}$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq33.png).

*   *– Generalized Laplacian:* ![$$L=D^{-1}U$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq34.png).

If we assume that there are *k* clusters, the next step is to find the *k* smallest eigenvectors, without considering the trivial constant eigenvector. Each row of the matrix formed by the *k* smallest eigenvectors of the Laplacian matrix defines a transformation of the data ![$$x_i$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq35.png). Thus, in this transformed space, we can apply K-means clustering in order to find the final clusters. If we do not know in advance the number of clusters, *k*, we can look for sudden changes in the sorted eigenvalues of the matrix, *U*, and keep the smallest ones.

#### 7.2.3.3 Hierarchical Clustering

Another well-known clustering technique of particular interest is hierarchical clustering [[3](#431834_2_En_7_Chapter.xhtml_CR3)]. Hierarchical clustering is comprised of a general family of clustering algorithms that construct nested clusters by successive merging or splitting of data. The hierarchy of clusters is represented as a tree. The tree is usually called a *dendrogram*. The root of the dendrogram is the single cluster that contains all the samples; the leaves are the clusters containing only one sample each. This is a nice tool, since it can be straightforwardly interpreted: it “explains” how clusters are formed and visualizes clusters at different scales. The tree that results from the technique shows the similarity between the samples. Partitioning is computed by selecting a cut on the tree at a certain level.

In general, there are two types of hierarchical clustering:

*   *Top-down* divisive clustering applies the following algorithm:

    *   Start with all the data in a single cluster.

    *   Consider every possible way to divide the cluster into two.

    *   Choose the best division.

    *   Recursively, it operates on both sides until a stopping criterion is met. That can be something as follows: there are as much clusters as data; the predetermined number of clusters has been reached; the maximum distance between all possible partition divisions is smaller than a predetermined threshold; etc.

*   *Bottom-up* agglomerative clustering  applies the following algorithm:

    *   Start with each data point in a separate cluster.

    *   Repeatedly join the closest pair of clusters.

    *   At each step, a stopping criterion is checked: there is only one cluster; a predetermined number of clusters has been reached; the distance between the closest clusters is greater than a predetermined threshold; etc.

    This process of merging forms a binary tree or hierarchy.

When merging two clusters, a question naturally arises: How to measure the similarity of two clusters? There are different ways to define this with different results for the agglomerative clustering. The linkage criterion determines the metric used for the cluster merging strategy:

*   *Maximum* or *complete* linkage minimizes the maximum distance between observations of pairs of clusters. Based on the similarity of the two least similar members of the clusters, this clustering tends to give tight spherical clusters as a final result.

*   *Average* linkage averages similarity between members i.e., minimizes the average of the distances between all observations of pairs of clusters.

*   *Ward* linkage minimizes the sum of squared differences within all clusters. It is thus a variance-minimizing approach and in this sense is similar to the K-means objective function, but tackled with an agglomerative hierarchical approach.

Let us illustrate how the different linkages work with an example. Let us generate three clusters as follows:![](images/431834_2_En_7_Chapter/431834_2_En_7_Fign_HTML.png)

A multi-line code for input 8\. The values for MAX N 1, MAX N 2, and MAX N 3 are assigned as 500, 400, and 300, respectively. X 1 and Y 1 values are assigned with concatenate functions. The variable labels y 1 is assigned as +, star, and box. Colors is assigned with r, g, and b.

Let us apply agglomerative clustering  using the different linkages:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figo_HTML.png)

A multi-line code for input 9\. 1\. from s k learn dot cluster import agglomerative clustering. 2\. from mat plot lib import pyplot as p l t. It prints the linkage value. The last line reads, p l t dot show left and right parentheses.

The results of the agglomerative clustering using the different linkages: complete, average, and Ward are given in Fig. [7.3](#431834_2_En_7_Chapter.xhtml_Fig3). Note that agglomerative clustering exhibits “rich get richer” behavior that can sometimes lead to uneven cluster sizes, with average linkage being the worst strategy in this respect and Ward linkage giving the most regular sizes. Ward linkage is an attempt to form clusters that are as compact as possible, since it considers inter- and intra-distances of the clusters. Meanwhile, for non-Euclidean metrics, average linkage is a good alternative. Average linkage can produce very unbalanced clusters, it can even separate a single data point into a separate cluster. This fact would be useful if we want to detect outliers, but it may be undesirable when two clusters are very close to each other, since it would tend to merge them.![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig3_HTML.png)

Three scatterplots. Each has three groups of points indicated with a plus sign, a star sign, and a circle sign. They are represented in three different colors. The titles are ward linkage, complete linkage, and average linkage.

Fig. 7.3

Illustration of agglomerative clustering using different linkages: Ward, complete and average. The symbol of each data point corresponds to the original class generated and the color corresponds to the cluster obtained

Agglomerative clustering can scale to a large number of samples when it is used jointly with a connectivity matrix, but it is computationally expensive when no connectivity constraints are added between samples: it considers all the possible merges at each step.

#### 7.2.3.4 Adding Connectivity Constraints

Sometimes, we are interested in introducing a connectivity constraint into the clustering process so that merging of nonadjacent points is avoided. This can be achieved by constructing a connectivity matrix that defines which are the neighboring samples in the dataset. For instance, in the example in Fig. [7.4](#431834_2_En_7_Chapter.xhtml_Fig4), we want to avoid the formation of clusters of samples from the different circles. A sample code to compute agglomerative clustering with connectivity would be as follows:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figp_HTML.png)

A multi-line code for input 10\. Line 2, connectivity = k neighbors underscore graph (X, 30). Line 3, model = Agglomerative clustering left parenthesis linkage = average, connectivity = connectivity, n underscore clusters = 8 right parenthesis. Line 4, model dot fit of X.

![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig4_HTML.png)

An illustration of six clusters in two rows formed in the pattern of two concentric circles. The clusters at the top row have three groups. Each circle has a combination of three groups. The first two clusters at the bottom row have two groups. Each circle represents a group.

Fig. 7.4

Illustration of agglomerative clustering without (top row) and with (bottom row) a connectivity graph using the three linkages (from left to right): average, complete and Ward. The colors correspond to the clusters obtained

A connectivity constraint is useful to impose a certain local structure, but it also makes the algorithm faster, especially when the number of the samples is large. A connectivity constraint is imposed via a *connectivity matrix*: a sparse matrix that only has elements at the intersection of a row and a column with indexes of the dataset that should be connected. This matrix can be constructed from a priori information or can be learned from the data, for instance using kneighbors_graph to restrict merging to nearest neighbors or using image.grid_to_graph to limit merging to neighboring pixels in an image, both from Scikit-learn. This phenomenon can be observed in Fig. [7.4](#431834_2_En_7_Chapter.xhtml_Fig4), where in the first row we see the results of the agglomerative clustering without using a connectivity graph. The clustering can join data from different circles (e.g., the black cluster). At the bottom, the three linkages use a connectivity graph and thus two of them avoid joining data points that belong to different circles (except the Ward linkage that attempts to form compact and isotropic clusters).

#### 7.2.3.5 Comparison of Different Hard Partition Clustering Algorithms

Let us compare the behavior of the different clustering algorithms discussed so far. For this purpose, we generate three different datasets’ configurations:

(a) 4 spherical groups of data;

(b) a uniform data distribution; and

(c) a non-flat configuration of data composed of two moon-like groups of data.

An easy way to generate these datasets, is by using Scikit-learn that has predefined functions for it: datasets.make_blobs(), datasets.ma-ke_moons(), etc.

We apply the clustering techniques discussed above, namely K-means, agglomerative clustering with average linkage, agglomerative clustering with Ward linkage, and spectral clustering. Let us test the behavior of the different algorithms assuming ![$$k=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq36.png) and ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq37.png). Connectivity is applied in the algorithms where it is applicable.![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig5_HTML.png)

An illustration differentiates four clustering techniques. Each technique has 4 groups of points arranged in an increasing trend. From left to right, the titles are K means, spectral clustering, average agglomerative clustering, and ward agglomerative clustering.

Fig. 7.5

Comparison of the different clustering techniques (from left to right): K-means, spectral clustering, and agglomerative clustering with average and Ward linkage on simple compact datasets. In the first row, the expected number of clusters is ![$$k=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq38.png) and in the second row: ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq39.png)

In the simple case of separated clusters of data and ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq40.png), most of the clustering algorithms perform well, as expected (see Fig. [7.5](#431834_2_En_7_Chapter.xhtml_Fig5)). The only algorithm that could not discover the four groups of samples is the average agglomerative clustering. Since it allows highly unbalanced clusters, the two noisy data points that are quite separated from the closest two blobs were considered as a different cluster, while the two central blobs were merged in one cluster. In case of ![$$k=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq41.png), each of the methods is obligated to join at least two blobs in a cluster.![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig6_HTML.png)

4 illustrations differentiate 4 different clustering techniques in 2 rows. Each technique has a rectangular space divided into clusters. In the top row, each technique has 2 groups of clusters. From left to right, the titles are K means, spectral, average agglomerative, and ward agglomerative clustering.

Fig. 7.6

Comparison of the different clustering techniques (from left to right): K-means, spectral clustering, and agglomerative clustering with average and Ward linkage on uniformly distributed data. In the first row, the number of clusters assumed is ![$$k=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq42.png) and in the second row: ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq43.png)

Regarding the uniform distribution of data (see Fig. [7.6](#431834_2_En_7_Chapter.xhtml_Fig6)), K-means, Ward linkage agglomerative clustering and spectral clustering tend to yield even and compact clusters; while the average linkage agglomerative clustering attempts to join close points as much as possible following the “rich get richer” rule. This results in a second cluster of a small set of data. This behavior is observed in both cases: ![$$k=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq44.png) and ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq45.png).![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig7_HTML.png)

4 illustrations differentiate 4 different clustering techniques in 2 rows. Each technique has a U-shaped pattern and an inverted U-shaped pattern interlocked. From left to right, the titles are K means, spectral clustering, average agglomerative clustering, and ward agglomerative clustering.

Fig. 7.7

Comparison of the different clustering techniques (from left to right): K-means, spectral clustering, and agglomerative clustering with average and Ward linkage on non-flat geometry datasets. In the first row, the expected number of clusters is ![$$k=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq46.png) and in the second row: ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq47.png)

Regarding datasets with more complex geometry, like in the moon dataset (see Fig. [7.7](#431834_2_En_7_Chapter.xhtml_Fig7)), K-means and Ward linkage agglomerative clustering attempt to construct compact clusters and thus cannot separate the moons. Due to the connectivity constraint, the spectral clustering and the average linkage agglomerative clustering separated both moons in case of ![$$k=2$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq48.png), while in case of ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq49.png), the average linkage agglomerative clustering clusters most of datasets correctly separating some of the noisy data points as two separate single clusters. In the case of spectral clustering, looking for four clusters, the method splits each of the two moon datasets in two clusters.

## 7.3 Case Study

In order to illustrate clustering with a real dataset, we will now analyze the indicators of spending on education among the European Union member states, provided by the Eurostat data bank.^([^(52)](#fn52)) The data are organized by year (TIME) from 2002 until 2011 and country (GEO): [‘Albania’, ‘Austria’, ‘Belgium’, ‘Bulgaria’, etc.]. Twelve indicators (INDIC_ED) of financing of education with their corresponding values (Value) are given: (1) Expenditure on educational institutions from private sources as % of gross domestic product (GDP), for all levels of education combined; (2) Expenditure on educational institutions from public sources as % of GDP, for all levels of government combined, (3) Expenditure on educational institutions from public sources as % of total public expenditure, for all levels of education combined, (4) Public subsidies to the private sector as % of GDP, for all levels of education combined, (5) Public subsidies to the private sector as % of total public expenditure, for all levels of education combined, etc. We can store the 12 indicators for a given year (e.g., 2010) in a table. Figure [7.8](#431834_2_En_7_Chapter.xhtml_Fig8) visualizes the first five countries in the table.![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig8_HTML.png)

A table has 6 rows and 12 columns. From left to right, the columns are labeled from 0 through 11\. From top to bottom, the rows are labeled as G E O, Albania, Austria, Belgium, Bulgaria, and Croatia. The row entries for G E O are left blank.

Fig. 7.8

Expenditure on different educational indicators for the first 5 countries in the Eurostat dataset

![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig9_HTML.png)

2 Graphs. In the top graph, the countries Sweden, Iceland, Malta, Denmark, United Kingdom, Norway, and Cyprus have the highest value of 2. In the bottom graph, the highest value of 2 is attained by the countries including Malta, Poland, Slovenia, Austria, Lithuania, Germany, and France.

Fig. 7.9

Clustering of the countries according to their educational expenditure using filled in (top row) and dropped (bottom row) missing values

As we can observe, this is not a clean dataset, since there are values missing. Some countries have very limited information and should be excluded. Other countries may still not collect or have access to a few indicators. For these last cases, we can proceed in two ways: a) fill in the gaps with some non-informative, non-biasing data; or b) drop the features with missing values for the analysis. If we have many features and only a few have missing values, then it is not very harmful to drop them. However, if missing values are spread across most of the features, we eventually have to deal with them. In our case, both options seem reasonable, as long as the number of missing features for a country is not too large. We will proceed in both ways at the same time.

We apply both options: filling the gap with the mean value of the feature and the dropping option, ignoring the indicators with missing values. Let us now apply K-means clustering to these data in order to partition the countries according to their investment in education and check their profiles. Figure [7.9](#431834_2_En_7_Chapter.xhtml_Fig9) shows the results of this K-means clustering. We have sorted the data for better visualization. At a simple glance, we can see that the partitions (top and bottom of Fig. [7.9](#431834_2_En_7_Chapter.xhtml_Fig9)) are different. Most countries in cluster 2 in the filled-in dataset correspond to cluster 0 in the dropped missing values dataset. Analogously, most of cluster 0 in the filled-in dataset correspond to cluster 1 in the dropped missing values dataset; and most countries from cluster 1 in the filled-in dataset correspond to cluster 2 in the dropped set. Still, there are some countries that do not follow this rule. That is, looking at both clusterings, they may yield similar (up to label permutation) results, but they will not necessarily always coincide. This is mainly due to two aspects: the random initialization of the K-means clustering and the fact that each method works in a different space (i.e., dropped data in 8D space *versus* filled-in data, working in 12D space). Note that we should not consider the assigned absolute cluster value, since it is irrelevant. The mean expenditure of the different clusters is shown by different colors according to the 8 indicators of the indicators-dropped dataset (see Fig. [7.10](#431834_2_En_7_Chapter.xhtml_Fig10)).![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig10_HTML.png)

A triple-bar graph of average expenditure versus economical indicators. The plots represent clusters 0, 1, and 2\. Cluster 1 has the highest value of 7.5 and is attained by 6\. Cluster 0 has the highest value of 5.8 and is attained by 7\. Cluster 2 has the highest value of 5.8 and is attained by 7\. The values are approximate.

Fig. 7.10

Mean expenditure of the different clusters according to the 8 indicators of the indicators-dropped dataset. Clustering with K-means where k ![$$=$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq50.png) 3

So, without loss of generality, we continue analyzing the set obtained by dropping missing values. Let us now check the clusters and check their profile by looking at the centroids. Visualizing the eight values of the three clusters (see Fig. [7.10](#431834_2_En_7_Chapter.xhtml_Fig10)), we can see that cluster 1 spends more on education for the 8 educational indicators, while cluster 0 is the one with least resources invested in education.

Let us consider a specific country: e.g., Spain and its expenditure on education. If we refine cluster 0 further and check how close members are from this cluster to cluster 1, it may give us a hint as to a possible ordering. When visualizing the distance to cluster 0 and 1, we can observe that Spain, while being from cluster 0, has a smaller distance to cluster 1 (see Fig. [7.11](#431834_2_En_7_Chapter.xhtml_Fig11)). This should make us realize that using 3 clusters probably does not sufficiently represent the groups of countries. So we redo the process, but applying ![$$k=4$$](images/431834_2_En_7_Chapter/431834_2_En_7_Chapter_TeX_IEq51.png): we obtain 4 clusters. This time cluster 0 includes the EU members with medium expenditure (Fig. [7.12](#431834_2_En_7_Chapter.xhtml_Fig12)). This reinforce the intuition about Spain being a limit case in the former clustering. The clusters obtained are as follows:

*   Cluster 0: [‘Austria’, ‘Estonia’, ‘EU13’, ‘EU15’, ‘EU25’, ‘EU27’, ‘France’, ‘Germany’, ‘Hungary’, ‘Latvia’, ‘Lithuania’, ‘Netherlands’, ‘Poland’, ‘Portugal’, ‘Slovenia’, ‘Spain’, ‘Switzerland’, ‘United Kingdom’, ‘United States’]

*   Cluster 1: [‘Bulgaria’, ‘Croatia’, ‘Czech Republic’, ‘Italy’, ‘Japan’, ‘Romania’, ‘Slovakia’]

*   Cluster 2: [‘Cyprus’, ‘Denmark’, ‘Iceland’]

*   Cluster 3: [‘Belgium’, ‘Finland’, ‘Ireland’, ‘Malta’, ‘Norway’, ‘Sweden’]

![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig11_HTML.png)

A double-bar graph plots the values of d 1 and d 0 for 10 different countries. Romania has the highest values for d 1 and d 0 at 11.8 and 13.9, respectively. The lowest value of 9 is attained by Latvia and Spain. The values are approximate.

Fig. 7.11

Distance of countries in cluster 0 to centroids of cluster 0 (in red) and cluster 1 (in blue)

![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig12_HTML.png)

A multi-bar graph compares average expenditure versus economical indicator. The highest values for clusters 0, 1, 2, and 3 are 5.5, 4.2, 8.8, and 7, respectively. They are attained by the economical indicator 7.

Fig. 7.12

K-means applied to the Eurostat dataset grouping the countries into 4 clusters

We can repeat the process using the alternative clustering techniques and compare their results. Let us first apply spectral clustering. The corresponding code will be as follows:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figq_HTML.png)

A multi-line code for input 11\. Line 2, distances = euclidean distance left parenthesis edu drop dot values right parenthesis. Line 3, spectral = cluster dot spectral clustering left parenthesis n clusters = 4, affinity = nearest neighbors right parenthesis. Line 3, spectral dot fit, edudrop dot values.

The result of this spectral clustering is shown in Fig. [7.13](#431834_2_En_7_Chapter.xhtml_Fig13). Note that in general, the aim of spectral clustering is to obtain more balanced clusters. In this way, the predicted cluster 1 merges clusters 2 and 3 of the K-means clustering, cluster 2 corresponds to cluster 1 of the K-means clustering, cluster 0 mainly shifts to cluster 2, and cluster 3 corresponds to cluster 0 of the K-means.![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig13_HTML.png)

A graph titled, applying spectral clustering on the drop features. The highest value of 3 is attained by the countries U K, Malta, Iceland, Norway, Finland, Denmark, Cyprus, Sweden, Belgium, and Ireland.

Fig. 7.13

Spectral clustering applied to the European countries according to their expenditure on education

Applying agglomerative clustering, not only we do obtain different clusters, but also we can see how different clusters are obtained. Thus, in some way it is giving us information on which the most similar pairs of countries and clusters are. The corresponding code that applies the agglomerative clustering will be as follows:![](images/431834_2_En_7_Chapter/431834_2_En_7_Figr_HTML.png)

A multi-line code for input 12\. Line 7, dendrogram left parenthesis linkage underscore matrix, orientation = right, color threshold = 3, labels = w r k countries names, leaf font size = 20 right parenthesis semicolon. Line 8, p l t dot tight underscore layout left and right parentheses.

In Scikit-learn, the parameter *color_threshold* of the command dendrogram() colors all the descendent links below a cluster node k the same color if k is the first node below the color_threshold. All links connecting nodes with distances greater than or equal to the threshold are colored blue. Hence, using *color_threshold* = 3, the clusters obtained are as follows:

*   Cluster 0: [‘Cyprus’, ‘Denmark’, ‘Iceland’]

*   Cluster 1: [‘Bulgaria’, ‘Croatia’, ‘Czech Republic’, ‘Italy’, ‘Japan’, ‘Romania’, ‘Slovakia’]

*   Cluster 2: [‘Belgium’, ‘Finland’, ‘Ireland’, ‘Malta’, ‘Norway’, ‘Sweden’]

*   Cluster 3: [‘Austria’, ‘Estonia’, ‘EU13’, ‘EU15’, ‘EU25’, ‘EU27’, ‘France’, ‘Germany’, ‘Hungary’, ‘Latvia’, ‘Lithuania’, ‘Netherlands’, ‘Poland’, ‘Portugal’, ‘Slovenia’, ‘Spain’, ‘Switzerland’, ‘United Kingdom’, ‘United States’]

    Note that, to a high degree, they correspond to the clusters obtained by the K-means (except for permutation of cluster labels, which is irrelevant).

Figure [7.14](#431834_2_En_7_Chapter.xhtml_Fig14) shows the construction of the clusters using complete linkage agglomerative clustering. Different cuts at different levels of the dendrogram allow us to obtain different numbers of clusters.![](images/431834_2_En_7_Chapter/431834_2_En_7_Fig14_HTML.png)

A chart depicting the expenditure on education for various countries. The highest value of 8.5 is attained by the cluster with the countries Ireland, Slovakia, Czech Republic, Italy, Croatia, Romania, Japan, Bulgaria, Denmark, Cyprus, and Iceland.

Fig. 7.14

Agglomerative clustering applied to cluster European countries according to their expenditure on education

To summarize, we can compare the results of the three clustering approaches. We cannot expect the results to coincide, since the different approaches are based on different criteria for constructing clusters. Nonetheless, we can still observe that in this case, K-means and the agglomerative approaches gave the same results (up to a permutation of the number of cluster, which is irrelevant); while spectral clustering gave more evenly distributed clusters. This later approach fused clusters 0 and 2 of the agglomerative clustering in cluster 1, and split cluster 3 of the agglomerative clustering into its clusters 0 and 3\. Note that these results could change when using different distances among data.

## 7.4 Conclusions

In this chapter, we have introduced the unsupervised learning problem as a problem of knowledge or structure discovery from a set of unlabeled data. We have focused on clustering as one of the main problems in unsupervised learning. Basic concepts such as distance, similarity, connectivity, and the quality of the clustering results have been discussed as the main elements to be determined before choosing a specific clustering technique. Three basic clustering techniques have been introduced: K-means, agglomerative clustering, and spectral clustering. We have discussed their advantages and disadvantages and compared them through different examples. One of the important parameters for most clustering techniques is the number of clusters expected.

Regarding scalability, K-means can be applied to very large datasets, but the number of clusters should be as much as medium value, due to its iterative procedure. Spectral clustering can manage datasets that are not very large and a reasonable number of clusters, since it is based on computing the eigenvectors of the affinity matrix. In this aspect, the best option is hierarchical clustering, which allows large numbers of samples and clusters to be tackled. Regarding uses, K-means is best suited to data with a flat geometry (isotropic and compact clusters), while spectral clustering and agglomerative clustering, with either average or complete linkage, are able to detect patterns in data with non-flat geometry. The connectivity graph is especially helpful in such cases. At the end of the chapter, a case study using a Eurostat database has been considered to show the applicability of the clustering in real problems (with real datasets).

Acknowledgements

This chapter was co-written by Petia Radeva and Oriol Pujol.

Footnotes[1](#431834_2_En_7_Chapter.xhtml_Fn1_source)[2](#431834_2_En_7_Chapter.xhtml_Fn2_source)[3](#431834_2_En_7_Chapter.xhtml_Fn3_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_8](https://doi.org/10.1007/978-3-031-48956-3_8)

# 8. Network Analysis

Laura Igual^([1](#431834_2_En_8_Chapter.xhtml_Aff20) [ ](#431834_2_En_8_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_8_Chapter.xhtml_Aff21) [ ](#431834_2_En_8_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsNetwork analysisConnected componentsCentrality measuresEgo networksCommunity detection

## 8.1 Introduction

Network data are generated when we consider relationships between two or more entities in the data, like the highways connecting cities, friendships between people or their phone calls. In recent years, a huge number of network data are being generated and analyzed in different fields. For instance, in sociology there is interest in analyzing blog networks, which can be built based on their citations, to look for divisions in their structures between political orientations. Another example is infectious disease transmission networks, which are built in epidemiological studies to find the best way to prevent infection of people in a territory, by isolating certain areas. Other examples, studied in the field of technology, include interconnected computer networks or power grids, which are analyzed to optimize their functioning. We also find examples in academia, where we can build co-authorship networks and citation networks to analyze collaborations among Universities.

Structuring data as networks can facilitate the study of the data for different goals; for example, to discover the weaknesses of a structure. That could be the objective of a biologist studying a community of plants and trying to establish which of its properties promote quick transmission of a disease. A contrasting objective would be to find and exploit structures that work efficiently for the transmission of messages across the network. This may be the goal of an advertising agent trying to find the best strategy for spreading publicity.

How to analyze networks and extract the features we want to study are some of the issues we consider in this chapter. In particular, we introduce some basic concepts related with networks, such as degree distribution, centrality measures, connected components, ego-networks, and PageRank. We present some useful Python tools for the analysis of networks and discuss some of the visualization options. In order to motivate and illustrate the concepts, we perform social network analysis using real data. We present a practical case based on a public dataset which consists of a set of interconnected Facebook friendship networks. We formulate multiple questions at different levels: local/member level, community level, and global level. Some of the questions we try to solve are the following:

*   What type of network are we dealing with?

*   Which is the most representative member of the network in terms of being the most connected to the rest of the members?

*   Which is the most representative member of the network in terms of being the most circulated on the paths between the rest of the members?

*   Which is the most representative member of the network in terms of proximity to the rest of the members?

*   Which is the most representative member of the network in terms of being the most accessible from any location in the network?

*   There are many ways of calculating the representativeness or importance of a member, each one with a different meaning, so: how can we illustrate them and compare them?

*   Are there different communities in the network? If so, how many?

*   Does any member of the network belong to more than one community? That is, is there any overlap between the communities? How much overlap? How can we illustrate this overlap?

*   Which is the largest community in the network?

*   Which is the most dense community (in terms of connections)?

*   How can we automatically detect the communities in the network?

*   Is there any difference between automatically detected communities and real ones (manually labeled by users)?

## 8.2 Basic Definitions in Graphs

*Graph* is the mathematical term used to refer to a network. Thus, the field that studies networks is called *graph theory* and it provides the tools necessary to analyze networks. Leonhard Euler defined the first graph in 1735, as an abstraction of one of the problems posed by mathematicians of the time regarding Konigsberg, a city with two islands created by the River Pregel, which was crossed by seven bridges. The problem was: is it possible to walk through the town of Konigsberg crossing each bridge once and only once? Euler represented the land areas as nodes and the bridges connecting them as edges of a graph and proved that the walk was not possible for this particular graph.

A graph is defined as a set of *nodes*, which are an abstraction of any entities (parts of a city, persons, etc.), and the connecting links between pairs of nodes called *edges* or relationships. The edge between two nodes can be *directed* or *undirected*. A directed edge means that the edge points from one node to the other and not the other way round. An example of a directed relationship is “a person knows another person”. An edge has a direction when person A knows person B, and not the reverse direction if B does not know A (which is usual for many fans and celebrities). An undirected edge means that there is a symmetric relationship. An example is “a person shook hands with another person”; in this case, the relationship, unavoidably, involves both persons and there is no directionality. Depending on whether the edges of a graph are directed or undirected, the graph is called a *directed graph* or an *undirected graph*, respectively.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig1_HTML.png)

A nodal network exhibits 5 nodes connected to each other as follows. E connects to D and B, D connects to E and B, B connects to E and D, B further connects to A, and A further connects to C.

Fig. 8.1

Simple undirected labeled graph with 5 nodes and 5 edges

The *degree* of a node is the number of edges that connect to it. Figure [8.1](#431834_2_En_8_Chapter.xhtml_Fig1) shows an example of an undirected graph with 5 nodes and 5 edges. The degree of node C is 1, while the degree of nodes A, D and E is 2 and for node B it is 3\. If a network is directed, then nodes have two different degrees, the *in-degree*, which is the number of incoming edges, and the *out-degree*, which is the number of outgoing edges.

In some cases, there is information we would like to add to graphs to model properties of the entities that the nodes represent or their relationships. We could add *strengths* or *weights* to the links between the nodes, to represent some real-world measure. For instance, the length of the highways connecting the cities in a network. In this case, the graph is called a *weighted graph*.

Some other elementary concepts that are useful in graph analysis are those we explain in what follows. We define a *path* in a network to be a sequence of nodes connected by edges. Moreover, many applications of graphs require *shortest paths* to be computed. The shortest path problem is the problem of finding a path between two nodes in a graph such that the length of the path (the number of followed edges or the sum of the weights of the edges in the path) is minimized. In the example in Fig. [8.1](#431834_2_En_8_Chapter.xhtml_Fig1), the paths (C, A, B, E) and (C, A, B, D, E) are those between nodes C and E. This graph is unweighted, so the shortest path between C and E is the one that follows the fewer edges: (C, A, B, E).

A graph is said to be *connected* if for every pair of nodes there is a path between them. A graph is *fully connected* or *complete* if each pair of nodes is connected by an edge. A *connected component* or simply a *component* of a graph is a subset of its nodes such that every node in the subset has a path to every other one. In the example of Fig. [8.1](#431834_2_En_8_Chapter.xhtml_Fig1), the graph has one connected component. A *subgraph* is a subset of the nodes of a graph and all the edges linking those nodes. Any group of nodes can form a subgraph.

## 8.3 Social Network Analysis

Social network analysis processes social data structured in graphs. It involves the extraction of several characteristics and graphics to describe the main properties of the network. Some general properties of networks, such as the shape of the network degree distribution (defined bellow) or the average path length, determine the type of network, such as a *small-world* network or a *scale-free* network. A small-world network is a type of graph in which most nodes are not neighbors of one another, but most nodes can be reached from every other node in a small number of steps. This is the so-called *small-world phenomenon* which can be interpreted by the fact that strangers are linked by a short chain of acquaintances. In a small-world network, people usually form communities or small groups where everyone knows everyone else. Such communities can be seen as complete graphs. In addition, most the community members have a few relationships with people outside that community. However, some people are connected to a large number of communities. These may be celebrities and such people are considered as the *hubs* that are responsible for the small-world phenomenon. Many small-world networks are also scale-free networks. In a scale-free network the node degree distribution follows a power law (a relationship function between two quantities *x* and *y* defined as ![$$y=x^n$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq1.png), where *n* is a constant). The name *scale-free* comes from the fact that power laws have the same functional form at all scales, i.e., their shape does not change on multiplication by a scale factor. Thus, by definition, a scale-free network has many nodes with a very few connections and a small number of nodes with many connections. This structure is typical of the World Wide Web and other social networks. In the following sections, we illustrate this and other graph properties that are useful in social network analysis.

### 8.3.1 NetworkX

*NetworkX*^([^(53)](#fn53)) is a Python toolbox for the creation, manipulation and study of the structure, dynamics and functions of complex networks. After importing the toolbox, we can create an undirected graph with 5 nodes by adding the edges, as is done in the following code. The output is the graph in Fig. [8.1](#431834_2_En_8_Chapter.xhtml_Fig1).![](images/431834_2_En_8_Chapter/431834_2_En_8_Figa_HTML.png)

A Python code snippet that creates a graph using the Network X library. The graph has five nodes, labeled A, B, C, D, and E, and six edges. The edges connect nodes A to B and C, B to D and E, and D to E. The code also includes a line that calls the n x dot draw networkx function.

To create a directed graph we would use nx.DiGraph(). Moreover, with *NetworkX* we can delete nodes using G.remove_node(’A’); delete specific edges using G.remove_edge(’A’,’B’); customize node size and node labels with functions nx.draw_networkx_nodes, nx.draw_networkx_edges and nx.draw_networkx_labels; add properties to nodes or edges, as for instance adding weights to edges using G[’A’][’B’][’weight’] = 10; and convert a directed graph to an undirected using Graph.to_undirected().

### 8.3.2 Practical Case: Facebook Dataset

For our practical case we consider data from the Facebook social network. In particular, we use the data *Social circles: Facebook*^([^(54)](#fn54)) from the Stanford Large Network Dataset^([^(55)](#fn55)) (SNAP) collection. The SNAP collection has links to a great variety of networks such as Facebook-style social networks, citation networks or open communities like Live Journal. The Facebook dataset consists of a network representing friendship between Facebook users. The Facebook data was anonymized by replacing the internal Facebook identifiers for each user with a new value. The network corresponds to an undirected and unweighted graph that contains users of Facebook (nodes) and their friendship relations (edges). This dataset is stored in a plain text file with an edge list with one edge per line. Let us load the Facebook network and start extracting the basic information from the graph, including the numbers of nodes and edges, and the average degree:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figb_HTML.png)

A Python code analyzes social network likely Facebook. It reads connections from a file, calculates basic properties like number of people as nodes and connections as edges, then finds the average number of connections per person.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figc_HTML.png)

A snippet reads out 2 followed by nodes as 4039, edges as 88234, and average degree as 21.

The Facebook dataset has a total of 4,039 users and 88,234 friendship connections, with an average degree of 21\. In order to better understand the graph, we compute the degree distribution of the graph. If the graph were directed, we would need to generate two distributions: one for the in-degree and another for the out-degree. A way to illustrate the degree distribution is by computing the histogram of degrees and plotting it, as the following code does:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figd_HTML.png)

A Python code. The code calculates the degree distribution of a network represented by the variable f b. The code first calculates the degrees of all nodes in the network using the f b dot degree function. Then, it creates a histogram of the degrees using the p l t dot hist function.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig2_HTML.png)

A histogram for number of nodes versus degree, is titled degree distribution. Number of nodes range from 0 to 1000 and degree ranges from 0 to 1000\. The plotted histogram has a decreasing trend with it maximum value at (0, 1000) and the least at (0, 0). Estimated values.

Fig. 8.2

Degree histogram distribution

The output graph, shown in Fig. [8.2](#431834_2_En_8_Chapter.xhtml_Fig2), is a power-law distribution. Thus, we can say that the Facebook network is a *scale-free network*.

Next, let us find out if the Facebook dataset contains more than one connected component:![](images/431834_2_En_8_Chapter/431834_2_En_8_Fige_HTML.png)

A code snippet to print the connected components of facebook network using n x dot number connected components f b function.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figf_HTML.png)

A text in a line reads as follows. Out 4, hashtag connected components of facebook network colon 1.

There is only one connected component in the Facebook network. Thus, the Facebook network is a connected graph (see definitions in Sect. [8.2](#431834_2_En_8_Chapter.xhtml_Sec2)). We can try to divide the graph into different connected components, which can be potential communities (see Sect. [8.6](#431834_2_En_8_Chapter.xhtml_Sec10)). To do that, we can remove one node from the graph (this operation also involves removing the edges linking the node) and see if the number of connected components of the graph changes. In the following code, we prune the graph by removing node ‘0’ (arbitrarily selected) and compute the number of connected components of the pruned version of the graph:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figg_HTML.png)

A code snippet from Python uses the Network X library. It reads an edgelist from a file facebook combined dot t x t and stores it in a variable f b prun. The code then removes the node with I D 0 and prints the number of remaining nodes and the number of connected components in the graph.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figh_HTML.png)

A 2-line text reads as follows. Line 1, out 5 remaining nodes 4038. Line 2 new hashtag connected components 19.

Now there are 19 connected components, but let us see how big the biggest is and how small the smallest is:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figi_HTML.png)

The Python code snippet uses the network x library to find and print the sizes of connected components in a graph stored in f b prun. It calculates these components with n x dot connected components, then iterates over them, printing the size of each.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figj_HTML.png)

A 1-line text reads as follows. Out 6 sizes of the connected components 4015, 1, 3, 2, 2, 1, 1, 1, 1, 1, 1, 1, 1, 2, 1, 1, 1, 1, 1.

This simple example shows that removing a node splits the graph into multiple components. You can see that there is one large connected component and the rest are almost all isolated nodes. The isolated nodes in the pruned graph were only connected to node ‘0’ in the original graph and when that node was removed they were converted into connected components of size 1. These nodes, only connected to one neighbor, are probably not important nodes in the structure of the graph. We can generalize the analysis by studying the *centrality* of the nodes. The next section is devoted to explore this concept.

## 8.4 Centrality

The centrality of a node measures its relative importance within the graph. In this section we focus on undirected graphs. Centrality concepts were first developed in social network analysis. The first studies indicated that central nodes are probably more influential, have greater access to information, and can communicate their opinions to others more efficiently [[1](#431834_2_En_8_Chapter.xhtml_CR1)]. Thus, the applications of centrality concepts in a social network include identifying the most influential people, the most informed people, or the most communicative people. In practice, what centrality means will depend on the application and the meaning of the entities represented as nodes in the data and the connections between those nodes. Various measures of the centrality of a node have been proposed. We present four of the best-known measures: *degree centrality*, *betweenness centrality*, *closeness centrality*, and *eigenvector centrality*.

Degree centrality is defined as the number of edges of the node. So the more ties a node has, the more central the node is. To achieve a normalized degree centrality of a node, the measure is divided by the total number of graph nodes (*n*) without counting this particular one (![$$n-1$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq2.png)). The normalized measure provides proportions and allows us to compare it among graphs. Degree centrality is related to the capacity of a node to capture any information that is floating through the network. In social networks, connections are associated with positive aspects such as knowledge or friendship.

Betweenness centrality quantifies the number of times a node is crossed along the shortest path/s between any other pair of nodes in the graph (except pairs with the node in question itself). For the normalized measure this number is divided by the total number of shortest paths for every pair of nodes. Intuitively, if we think of a public bus transportation network, the bus stop (node) with the highest betweenness has the most traffic. In social networks, a person with high betweenness has more power in the sense that more people depend on him/her to make connections with other people or to access information from other people. Comparing this measure with degree centrality, we can say that degree centrality depends only on the node’s neighbors; thus it is more local than the betweenness centrality, which depends on the connection properties of every pair of nodes. The equivalent measure exists for edges. The betweenness centrality of an edge is the proportion of the shortest paths between all node pairs which pass through it.

Closeness centrality tries to quantify the position a node occupies in the network based on a distance calculation. The distance metric used between a pair of nodes is defined by the length of its shortest path. The closeness of a node is inversely proportional to the length of the average shortest path between that node and all the other nodes in the graph. In this case, we interpret a central node as being close to, and able to communicate quickly with, the other nodes in a social network.

Eigenvector centrality defines a relative score for a node based on its connections and considering that connections from high centrality nodes contribute more to the score of the node than connections from low centrality nodes. It is a measure of the influence of a node in a network, in the following sense: it measures the extent to which a node is connected to influential nodes. Accordingly, an important node is connected to important neighbors.

Let us illustrate the centrality measures with an example. In Fig. [8.3](#431834_2_En_8_Chapter.xhtml_Fig3), we show an undirected star graph with ![$$n=8$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq3.png) nodes. Node C is obviously important, since it can exchange information with more nodes than the others. The degree centrality measures this idea. In this star network, node C has a degree centrality of 7, or 1 if we consider the normalized measure, whereas all other nodes have a degree of 1, or 1/7 if we consider the normalized measure. Another reason why node C is more important than the others in this star network is that it lies between each of the other pairs of nodes, and no other node lies between C and any other node. If node C wants to contact F, C can do it directly; whereas if node F wants to contact B, it must go through C. This gives node C the capacity to broke/prevent contact among other nodes and to isolate nodes from information. The betweenness centrality is underneath this idea. In this example, the betweenness centrality of the node C is 28, computed as ![$$(n-1)(n-2)/2$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq4.png), while the rest of nodes have a betweenness of 0\. The final reason why we can say node C is superior in the star network is because C is closer to more nodes than any other node is. In the example, node C is at a distance of 1 from all other 7 nodes and each other node is at a distance 2 from all other nodes, except C. So, node C has closeness centrality of 1/7, while the rest of nodes have a closeness of 1/13\. The normalized measures, computed by dividing by ![$$n-1$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq5.png), are 1 for C and 7/13 for the other nodes.

An important concept in social network analysis is that of a *hub* node, which is defined as a node with high degree centrality and betweenness centrality. When a hub governs a very centralized network, the network can be easily fragmented by removing that hub.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig3_HTML.png)

A nodal network with a central node labeled C which connects to other nodes labeled F, E, H, A, G, B, and D, in a circular manner.

Fig. 8.3

Star graph example

Coming back to the Facebook example, let us compute the degree centrality of Facebook graph nodes. In the code below we show the user identifier of the 10 most central nodes together with their normalized degree centrality measure. We also show the degree histogram to extract some more information from the shape of the distribution. It might be useful to represent distributions using logarithmic scale. We do that with the matplotlib.loglog() function. Figure [8.4](#431834_2_En_8_Chapter.xhtml_Fig4) shows the degree centrality histogram in linear and logarithmic scales as computed in the box bellow.![](images/431834_2_En_8_Chapter/431834_2_En_8_Figk_HTML.png)

The Python code calculates and plots the degree centrality of a network using Network X. Degree centrality measures node importance. The plot exhibits the distribution of degree values across nodes, indicating how many nodes have each degree.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figl_HTML.png)

A snippet exhibits facebook network analyzed based on user connections. Nodes with higher numbers have more connections, like u 107 with 25.88% reach. This degree centrality helps understand user importance within the network, but other measures like betweenness exist for different analyses.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig4_HTML.png)

2 histograms for number of nodes versus degree centrality. A, is titled degree centrality histogram plots a decreasing pattern of the plotted histogram which max value at (0.00, 1000) and the least value at (0.05, 0). B, titled sorted nodes degree plots a decreasing pattern.

Fig. 8.4

Degree centrality histogram shown using a linear scale (left) and a log scale for both the x- and y-axis (right)

The previous plots show us that there is an interesting (large) set of nodes which corresponds to low degrees. The representation using a logarithmic scale (right-hand graphic in Fig. [8.4](#431834_2_En_8_Chapter.xhtml_Fig4)) is useful to distinguish the members of this set of nodes, which are clearly visible as a straight line at low values for the x-axis (upper left-hand part of the logarithmic plot). We can conclude that most of the nodes in the graph have low degree centrality; only a few of them have high degree centrality. These latter nodes can be properly seen as the points in the bottom right-hand part of the logarithmic plot.

The next code computes the betweenness, closeness, and eigenvector centrality and prints the top 10 central nodes for each measure.![](images/431834_2_En_8_Chapter/431834_2_En_8_Figm_HTML.png)

A snippet of python code calculates betweenness, closeness, and eigenvector centrality for the f b network. It identifies and prints the top 10 nodes with the highest scores for each centrality measure.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Fign_HTML.png)

A screenshot of a program generates centrality scores for network nodes, labeled by numbers, with scores ranging between 0 and 1\. It lists each node alongside its centrality score.

As can be seen in the previous results, each measure gives a different ordering of the nodes. The node ‘107’ is the most central node for degree (see box Out [7]), betweenness, and closeness centrality, while it is not among the 10 most central nodes for eigenvector centrality. The second most central node is different for closeness and eigenvector centralities; while the third most central node is different for all four centrality measures.

Another interesting measure is the *current flow betweenness centrality*, also called *random walk betweenness centrality*, of a node. It can be defined as the probability of passing through the node in question on a random walk starting and ending at some node. In this way, the betweenness is not computed as a function of shortest paths, but of any paths. This makes sense for some social networks where messages may get to their final destination not by the shortest path, but by a random path, as in the case of gossip floating through a social network for example.

Computing the current flow betweenness centrality can take a while, so we will work with a trimmed Facebook network instead of the original one. In fact, we can pose the question: What happen if we only consider the graph nodes with more than the average degree of the network (21)? We can trim the graph using degree values. To do this, in the next code, we define a function to trim the graph based on the degree of the graph nodes. We set the threshold to 21 connections:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figo_HTML.png)

A code snippet of the Python function copies a graph, calculates node degrees, and removes nodes with a degree less than or equal to a threshold. It returns the modified graph.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figp_HTML.png)

A 2-line text reads as follows. Line 1, Out 9, degree threshold 21.0. Line 2, remaining hashtag nodes 2226.

The new graph is much smaller; we have removed almost half of the nodes (we have moved from 4,039 to 2,226 nodes).We compute the current flow betweenness centrality measure of the trimmed Facebook network:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figq_HTML.png)

A code snippet reads as follows. Betweenness = n x dot betweenness centrality fb trimed. Print trimmed facebook betweenness centrality, sorted betweenness dot items, key = lambda x colon x 1, reverse = true, left square bracket colon 10 right square bracket.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figr_HTML.png)

A snippet of the python code calculates betweenness centrality for Facebook network nodes, outputting node I Ds and scores in tuples. High-score nodes are most influential, controlling information flow.

As can be seen, there are similarities in the 10 most central nodes for the betweenness and current flow betweenness centralities. In particular, seven up to ten are the same nodes, even if they are differently ordered.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig5_HTML.png)

A network of several medium sized circles overlapping.

Fig. 8.5

The Facebook network with a random layout

### 8.4.1 Drawing Centrality in Graphs

In this section we focus on graph visualization, which can help in the network data understanding and usability. The visualization of a network with a large amount of nodes is a complex task. Different layouts can be used to try to build a proper visualization. For instance, we can draw the Facebook graph using the random layout (nx.random_layout), but this is a bad option, as can be seen in Fig. [8.5](#431834_2_En_8_Chapter.xhtml_Fig5). Other alternatives can be more useful. In the box below, we use the *Spring* layout, as it is used in the default function (nx.draw), but with more iterations. The function nx.spring_layout returns the position of the nodes using the Fruchterman-Reingold force-directed algorithm. This algorithm distributes the graph nodes in such a way that all the edges are more or less equally long and they cross themselves as few times as possible. In the next code, we also build the graph changing the size of the nodes to that defined by their degree centrality. As can be seen in the code, the degree centrality is normalized to values between 0 and 1, and multiplied by a constant to make the sizes appropriate for the format of the figure:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figs_HTML.png)

A code snippet with Network X for a graph's spring layout, iterating layout algorithm. Calculates node degree centrality, stores in a dictionary, and scales values between 0 and 1 in a Num P y array.

The resulting graph visualization is shown in Fig. [8.6](#431834_2_En_8_Chapter.xhtml_Fig6). This illustration allows us to understand the network better. Now we can distinguish several groups of nodes or “communities” clearly in the graph. Moreover, the larger nodes are the more central nodes, which are highly connected in the Facebook graph.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig6_HTML.png)

A nodal network of Facebook network with nodes as users and edges as connections. Node size indicates degree centrality, with larger nodes having more connections. The layout clusters influential users centrally, suggesting their importance in information spread.

Fig. 8.6

The Facebook network drawn using the Spring layout and degree centrality to define the node size

We can also use the betweenness centrality to define the size of the nodes. In this way, we obtain a new illustration stressing the nodes with higher betweenness, which are those with a large influence on the transfer of information through the network. The new graph is shown in Fig. [8.7](#431834_2_En_8_Chapter.xhtml_Fig7). As expected, the central nodes are now those connecting the different communities.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig7_HTML.png)

A nodal network of the Spring layout for a Facebook network, with node size based on betweenness centrality. Larger nodes are key connectors between network parts, indicating influential users. This helps identify how information flows and the roles of users in bridging different groups.

Fig. 8.7

The Facebook network drawn using the Spring layout and betweenness centrality to define the node size

Generally different centrality metrics will be positively correlated, but when they are not, there is probably something interesting about the network nodes. For instance, if you can spot nodes with high betweenness but relatively low degree, these are the nodes with few links but which are crucial for network flow. We can also look for the opposite effect: nodes with high degree but relatively low betweenness. These nodes are those with redundant communication.

Changing the centrality measure to closeness, we obtain the graph in Fig. [8.8](#431834_2_En_8_Chapter.xhtml_Fig8). As can be seen, the central nodes are also different for this measure. With this or other visualizations you will be able to discern different types of nodes. You can probably see nodes with high closeness centrality but low degree; these are essential nodes linked to a few important or active nodes. If the opposite occurs, if there are nodes with high degree centrality but low closeness, these can be interpreted as nodes embedded in a community that is far removed from the rest of the network. In other examples of social networks, you could find nodes with high closeness centrality but low betweenness; these are nodes near many people, but since there may be multiple paths in the network, they are not the only ones to be near many people. Finally, it is usually difficult to find nodes with high betweenness but low closeness, since this would mean that the node in question monopolized the links from a small number of people to many others.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig8_HTML.png)

A schematic of the Facebook network uses a Spring layout and node sizes based on closeness centrality. Larger nodes indicate higher importance or influence. This method evenly distributes nodes, minimizes edge crossings, and highlights key users based on their proximity to others in the network.

Fig. 8.8

The Facebook network drawn using the Spring layout and closeness centrality to define the node size

### 8.4.2 PageRank

PageRank is an algorithm related to the concept of eigenvector centrality in directed graphs. It is used to rate webpages objectively and effectively measure the attention devoted to them. PageRank was invented by Larry Page and Sergey Brin, and became a Google trademark in 1998 [[2](#431834_2_En_8_Chapter.xhtml_CR2)].

Assigning the importance of a webpage is a subjective task, which depends on the interests and knowledge of the persons that browse the webpages. However, there are ways to objectively rank the relative importance of webpages. We consider the directed graph formed by nodes corresponding to the webpages and edges corresponding to the hyperlinks. Intuitively, a hyperlink to a page counts as a vote of support and a page has a high rank if the sum of the ranks of its incoming edges is high. This considers both cases when a page has many incoming links and when a page has a few highly ranked incoming links. Nowadays, a variant of the algorithm is used by Google. It does not only use information on the number of edges pointing into and out of a website, but uses many more variables.

We can describe the PageRank algorithm from a probabilistic point of view. The rank of page ![$$P_i$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq6.png) is the probability that a surfer on the Internet who starts visiting a random page and follows links, visits the page ![$$P_i$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq7.png). With more details, we consider that the weights assigned to the edges of a network by its transition matrix, M, are the probabilities that the surfer goes from one webpage to another. We can understand the rank computation as a random walk through the network. We start with an initial equal probability for each page: ![$$v_0=(\frac{1}{n},..., \frac{1}{n})$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq8.png), where *n* is the number of nodes. Then we can compute the probability that each page is visited after one step by applying the transition matrix: ![$$v_1=M v$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq9.png). The probability that each page will be visited after k steps is given by ![$$v_k = M^k a$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq10.png). After several steps, the sequence converges to a unique probabilistic vector ![$$a^*$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq11.png) which is the *PageRank vector*. The *i*th element of this vector is the probability that at each moment the surfer visits page ![$$P_i$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq12.png). We need a nonambiguous definition of the rank of a page for any directed web graph. However, in the Internet, we can expect to find pages that do not contain outgoing links and this configuration can lead to certain problems to the explained procedure. In order to overcome this problem, the algorithm fixes a positive constant *p* between 0 and 1 (a typical value for *p* is 0.85) and redefines the transition matrix of the graph as ![$$R = (1-p) \, M + p \, B,$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq13.png) where ![$$B= \frac{1}{n} I$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq14.png), and I is the identity matrix. Therefore, a node with no outgoing edges has probability ![$$\frac{p}{n}$$](images/431834_2_En_8_Chapter/431834_2_En_8_Chapter_TeX_IEq15.png) of moving to any other node.

Let us compute the PageRank vector of the Facebook network and use it to define the size of the nodes, as was done in box In [11].![](images/431834_2_En_8_Chapter/431834_2_En_8_Figt_HTML.png)

A code snippet calculates Page Rank values for a network using Network X, then draws the network graph. Node sizes vary based on Page Rank, with larger nodes indicating higher importance. Edges are also drawn, presenting the network's structure.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig9_HTML.png)

A visualization depicts the Facebook network with node sizes based on Page Rank, indicating user influence. The Spring layout algorithm is used for positioning, optimizing visibility of connections and influence patterns, highlighting key users and group interconnections.

Fig. 8.9

The Facebook network drawn using the Spring layout and PageRank to define the node size

The code above outputs the graph in Fig. [8.9](#431834_2_En_8_Chapter.xhtml_Fig9), that emphasizes some of the nodes with high PageRank. Looking carefully one can realize that there is one large node per community.

## 8.5 Ego-Networks

Ego-networks are subnetworks of neighbors that are centered on a certain node. In Facebook and LinkedIn, these are described as *your network*. Every person in a network has her/his own ego-network and can only access the nodes in it. All ego-networks interlock to form the whole social network. The ego-network definition depends on the network distance considered. In the basic case, a distance of 1, a link means that person A is a friends of person B, a distance of 2 means that a person, C, is a friend of a friend of A, and a distance of 3 means that another person, D, is a friend of a friend of a friend of A. Knowing the size of an ego-network is important when it comes to understanding the reach of the information that a person can transmit or have access to. Figure [8.10](#431834_2_En_8_Chapter.xhtml_Fig10) shows an example of an ego-network. The blue node is the *ego*, while the rest of the nodes are red.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig10_HTML.png)

An ego-network centers on an individual presented by a dark node, connected to five alters representing direct relationships. This network type is useful for studying information flow, relationship formation, and the spread of social norms.

Fig. 8.10

Example of an ego-network. The blue node is the ego

The Facebook network of our practical case was manually labeled by users into a set of 10 ego-networks. The public dataset includes the information of these 10 manually defined ego-networks. In particular, we have available the list of the 10 ego nodes: ‘0’, ‘107’, ‘348’, ‘414’, ‘686’, ‘1684’, ‘1912’, ‘3437’, ‘3980’ and their connections. These ego-networks are interconnected to form the fully connected graph we have been analyzing in previous sections. In Sect. [8.4](#431834_2_En_8_Chapter.xhtml_Sec6) we saw that node ‘107’ is the most central node of the Facebook network for three of the four centrality measures computed. So, let us extract the ego-networks of the popular node ‘107’ with a distance of 1 and 2, and compute their sizes:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figu_HTML.png)

A few lines of code written in Python. The code appears to be creating an ego network of a node with I D 107 from a graph stored in the variable f b. An ego network is a subgraph that consists of a specific node and its neighbors. The code then prints the number of nodes in the ego network.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figv_HTML.png)

A 2-line text reads as follows. Line 1, out 13, hashtag nodes of ego graph 107 colon 1046\. Line 2, hashtag nodes of ego graph 107 with radius up to 2 colon 2687.

The ego-network size is 1,046 with a distance of 1, but when we expand the distance to 2, node ‘107’ is able to reach up to 2,687 nodes. That is quite a large ego-network, containing more than half of the total number of nodes.Since the dataset also provides the previously labeled ego-networks, we can compute the actual size of the ego-network following the user labeling. We can access the ego-networks by simply importing os.path and reading the edge list corresponding, for instance, to node ‘107’, as in the following code:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figw_HTML.png)

A code snippet appears to be reading an ego graph from a file and then printing the number of nodes in the graph.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figx_HTML.png)

A 1-line text reads as follows. Out left square bracket 14 right square bracket colon nodes of the ego graph 107 colon 1034.

As can be seen, the size of the previously defined ego-network of node ‘107’ is slightly different from the ego-network automatically computed using NetworkX. This is due to the fact that the manual labeling is not necessarily referred to the subgraph of neighbors at a distance of 1.We can now answer some other questions about the organization of the Facebook network and compare the 10 different ego-networks among them. First, we can compute which the most densely connected ego-network is from the total of 10\. To do that, in the code below, we compute the number of edges in every ego-network and select the network with the maximum number:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figy_HTML.png)

A Python code snippet iterates through ego-network I Ds, calculating and storing each network's size. It identifies and prints details of the largest ego network, including node and edge counts, and average degree, focusing on networks centered around a single node.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figz_HTML.png)

A 4-line text reads as follows. Line 1, out 15 the most densely connected ego-network is that of node 1912\. Line 2, nodes 747\. Line 3, edges 30025\. Line 4, average degree 40.194109772423026.

The most densely  connected ego-network is that of node ‘1912’, which has an average degree of 40\. We can also compute which is the largest (in number of nodes) ego-network, changing the measure of sizes from G.size() by G.order(). In this case, we obtain that the largest ego-network is that of node ‘107’, which has 1,034 nodes and an average degree of 25.Next let us work out how much intersection exists between the ego-networks in the Facebook network. To do this, in the code below, we add a field ‘egonet’ for every node and store an array with the ego-networks the node belongs to. Then, having the length of these arrays, we compute the number of nodes that belong to 1, 2, 3, 4 and more than 4 ego-networks:![](images/431834_2_En_8_Chapter/431834_2_En_8_Figaa_HTML.png)

A code snippet of python adds an egonet field to Facebook network nodes, tracking egonet I Ds. It updates nodes without egonet with an empty list, appends ego I Ds to existing fields, and calculates nodes' membership across 0 to 4 plus egonets, printing the distribution.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figab_HTML.png)

A snippet exhibits the program output indicates node distribution across ego-networks. 80 nodes belong to none, 3844 to one, 102 to two, 11 to three, and 2 to four ego-networks, with none in more than four.

As can be seen, there is an intersection between the ego-networks in the Facebook network, since some of the nodes belong to more than 1 and up to 4 ego-networks simultaneously.We can also try to visualize the different ego-networks. In the following code, we draw the ego-networks using different colors on the whole Facebook network and we obtain the graph in Fig. [8.11](#431834_2_En_8_Chapter.xhtml_Fig11). As can be seen, the ego-networks clearly form groups of nodes that can be seen as communities.![](images/431834_2_En_8_Chapter/431834_2_En_8_Figac_HTML.png)

A code snippet of Python assigns an ego color to Facebook network nodes, indicating ego network membership. Initially, all nodes are set to 0 no ego network. Each ego network's nodes then receive a unique color. The Network X library visualizes the network, coloring nodes by ego color.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig11_HTML.png)

A Facebook network using a Spring layout, with nodes as users and edges as connections. Different colors represent various ego-networks, highlighting community divisions and central users. Node size indicates connection degree, edge thickness shows connection strength, and labels name users.

Fig. 8.11

The Facebook network drawn using the Spring layout and different colors to separate the ego-networks

However, the graph in Fig. [8.11](#431834_2_En_8_Chapter.xhtml_Fig11) does not illustrate how much overlap is there between the ego-networks. To do that, we can visualize the intersection between ego-networks using a *Venn* or an *Euler* diagram. Both diagrams are useful in order to see how networks are related. Figure [8.12](#431834_2_En_8_Chapter.xhtml_Fig12) shows the Venn diagram of the Facebook network. This powerful and complex graph cannot be easily built in Python toolboxes like NetworkX or Matplotlib. In order to create it, we have used a JavaScript visualization library called D3.JS.^([^(56)](#fn56))![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig12_HTML.png)

A Venn diagram exhibits the relationships between different ego-networks. The size of each circle in the Venn diagram represents the number of friends in each ego-network. The intersection between the circles represents the number of friends that are common to two or more ego-networks.

Fig. 8.12

Venn diagram. The area is weighted according to the number of friends in each ego-network and the intersection between ego-networks is related to the number of common users

## 8.6 Community Detection

A community in a network can be seen as a set of nodes of the network that is densely connected internally. The detection of communities in a network is a difficult task since the number and sizes of communities are usually unknown [[3](#431834_2_En_8_Chapter.xhtml_CR3)].

Several methods for community detection have been developed. Here, we apply one of the methods to automatically extract communities from the Facebook network. We import the Community toolbox^([^(57)](#fn57)) which implements the Louvain method for community detection. In the code below, we compute the best partition and plot the resulting communities in the whole Facebook network with different colors, as we did in box In [17]. The resulting graph is shown in Fig. [8.13](#431834_2_En_8_Chapter.xhtml_Fig13).![](images/431834_2_En_8_Chapter/431834_2_En_8_Figad_HTML.png)

A screenshot of Python code for visualizing network communities. It uses community for partitioning, prints community count, colors nodes by community, and draws the network with network x. Node size reflects degree centrality, and edges are semi-transparent, indicating community structure.

![](images/431834_2_En_8_Chapter/431834_2_En_8_Figae_HTML.png)

A 1-line text reads as follows. Out left square bracket 18 right square bracket colon hashtag communities found colon 15.

As can be seen, the 15 communities found automatically are similar to the 10 ego-networks loaded from the dataset (Fig. [8.11](#431834_2_En_8_Chapter.xhtml_Fig11)). However, some of the 10 ego-networks are subdivided into several communities now. This discrepancy can be due to the fact that the ego-networks are manually annotated based on more properties of the nodes, whereas communities are extracted based only on the graph information.![](images/431834_2_En_8_Chapter/431834_2_En_8_Fig13_HTML.png)

A nodal network visualizes a Facebook network with a Spring layout, highlighting different user communities in colors. It exhibits the network's clustered structure, with a large central community and smaller peripheral ones, indicating complex social groupings.

Fig. 8.13

The Facebook network drawn using the Spring layout and different colors to separate the communities found

## 8.7 Conclusions

In this chapter, we have introduced network analysis and a Python toolbox (NetworkX) that is useful for this analysis. We have shown how network analysis allows us to extract properties from the data that would be hard to discover by other means. Some of these properties are basic concepts in social network analysis, such as centrality measures which return the importance of the nodes in the network or ego-networks which allows us to study the reach of the information a node can transmit or have access to. The different concepts have been practically illustrated by a practical case dealing with a Facebook network. In this practical case, we have resolved several issues, such as, finding the most representative members of the network in terms of the most “connected”, the most “circulated”, the “closest” or the most “accessible” nodes to the others. We have presented useful ways of extracting basic properties of the Facebook network, and studying its ego-networks and communities, as well as comparing them quantitatively and qualitatively. We have also proposed several visualizations of the graph to represent several measures and to emphasize the important nodes with different meanings.

Acknowledgements

This chapter was co-written by Laura Igual and Santi Seguí.

Footnotes[1](#431834_2_En_8_Chapter.xhtml_Fn1_source)[2](#431834_2_En_8_Chapter.xhtml_Fn2_source)[3](#431834_2_En_8_Chapter.xhtml_Fn3_source)[4](#431834_2_En_8_Chapter.xhtml_Fn4_source)[5](#431834_2_En_8_Chapter.xhtml_Fn5_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_9](https://doi.org/10.1007/978-3-031-48956-3_9)

# 9. Recommender Systems

Laura Igual^([1](#431834_2_En_9_Chapter.xhtml_Aff20) [ ](#431834_2_En_9_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_9_Chapter.xhtml_Aff21) [ ](#431834_2_En_9_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsRecommender systemsContent based recommender systemsCollaborative filtering

## 9.1 Introduction

In this chapter, we will see what are recommender systems, how they work, and how they can be implemented. We will also see the different paradigms of recommender systems based on the information they use, as well as the output they produce. We will consider typical questions that companies like Netflix or Amazon include in their products: Which movie should I rent? Which TV should I buy? and we will give some insights in order to deal with more complex questions: Which is the best place for me and my family to travel to?

So, the first question we should answer: What is a recommender system? It can be defined as a tool designed to interact with large and complex information spaces, and to provide information or items that are likely to be of interest to the user, in an automated fashion. We refer to complex information space to the set of items, and its characteristics, which the system recommends to the user, i.e., books, movies, or city trips.

Nowadays, recommender systems are extremely common, and are applied in a large variety of applications [[1](#431834_2_En_9_Chapter.xhtml_CR1)]. Perhaps one of the most popular types are the movie recommender systems in applications used by companies such as Netflix, and the music recommenders in Pandora or Spotify, as well as any kind of product recommendation from Amazon.com. However, the truth is that recommender systems are present in a huge variety of applications, such as movies, music, news, books, research papers, search queries, social tags, and products in general, but they are also present in more sophisticated products where personalization is critical, like recommender systems for restaurants, financial services, life assurance, online dating, and Twitter followers.

**Why and When Do We Need a Recommender System?**

In this new era, where the quantity of information is huge, recommender systems are extremely useful in several domains. People are not able to be experts in all these domains in which they are users, and they do not have enough time to spend looking for the perfect TV or book to buy. Particularly, recommender systems are really interesting when dealing with the following issues:

*   solutions for large amounts of good data;

*   reduction of cognitive load on the user;

*   allowing new items to be revealed to users.

## 9.2 How Do Recommender Systems Work?

There are several different ways to build a recommender system. However, most of them take one of two basic approaches: *content-based filtering* (CBF) or *collaborative filtering* (CF).

### 9.2.1 Content-Based Filtering

CBF methods are constructed behind the following paradigm: “Show me more of the same what I’ve liked”. So, this approach will recommend items which are similar to those the user liked before and the recommendations are based on descriptions of items and a profile of the user’s preferences. The computation of the similarity between items is the most important part of these methods and it is based on the content of the items themselves. As the content of the item can be very diverse, and it usually depends on the kind of items the system recommends, a range of sophisticated algorithms are usually used to abstract features from items. When dealing with textual information such as books or news, a widely used algorithm is *tf–idf* representation. The term tf-idf refers to frequency–inverse document frequency, it is a numerical statistic that measures how important a word is to a document in a collection or corpus.

An interesting content-based filtering system is Pandora.^([^(58)](#fn58)) This music recommender system uses up to 400 songs and artist properties in order to find similar songs to recommend to the original seed. These properties are a subset of the features studied by musicologists in The Music Genome Project who describe a song in terms of its melody, harmony, rhythm, and instrumentation as well as its form and the vocal performance.

### 9.2.2 Collaborative Filtering

CF methods are constructed behind the following paradigm: “Tell me what’s popular among my like-minded users”. This is really intuitive paradigm since it is really similar of what people use to do: ask or look at the preferences of the people they trust. An important working hypothesis behind these kind of recommenders is that similar users tend to like similar items. In order to do so, these approaches are based on collecting and analyzing a large number of data related to the behavior, activities, or tastes of users, and predicting what users will like based on their similarity to other users. One of the main advantages of this type of system is that it does not need to “understand” what the item it is recommending.

Nowadays, these methods are extremely popular because of the simplicity and the large amount of data available from users. The main drawbacks of this kind of method is the need for a user community, as well as the *cold-start* effect for new users in the community. The cold-start problem appears when the system cannot draw any, or an optimal, inference or recommendation for the users (or items) since it has not yet obtained the sufficient information of them.

CF can be of two types: *user-based* or *item-based*.

*   User-based CF works like this: Find similar users to me and recommend what they liked. In this method, given a user, *U*, we first find a set of other users, *D*, whose ratings are similar to the ratings of *U* and then we calculate a prediction for *U*.

*   Item-based CF works like this: Find similar items to those that I previously liked. In item-based CF, we first build an item–item matrix that determines relationships between pairs of items; then using this matrix and data on the current user *U*, we infer the user’s taste. Typically, this approach is used in the domain: people who buy *x* also buy *y*. This is a really popular approach used by companies like Amazon. Moreover, one of the advantages of this approach is that items usually do not change much, so its similarities can be computed offline.

### 9.2.3 Hybrid Recommenders

Hybrid approaches can be implemented in several ways: by making content-based and collaborative predictions separately and then combining them; by adding content-based capabilities to a collaborative approach (and vice versa); or by unifying the approaches into one model.

## 9.3 Modelling User Preferences

Both, CBF and CF recommender systems, require to understand the user preferences. Understanding how to model the user preference is a critical step due to the variety of sources. It is not the same when we deal with applications like the movie recommender from Netflix, where the users rank the movies with 1–5 starts; or as dealing with any product recommender system from Amazon, where usually the tracking information of the purchases is used. In this case, three values can be used: 0—not bought; 1—viewed; 2—bought.

The most common types of labels used to estimate the user preferences are:

*   Boolean expressions (is bought?; is viewed?)

*   Numerical expressions (e.g., star ranking)

*   Up-Down expressions (e.g., like, neutral, or dislike)

*   Weighted value expressions (e.g., number of reproductions or clicks)

In the following sections of this chapter, we only consider the numerical expression described as stars on the scale of 1 to 5.

## 9.4 Evaluating Recommenders

The evaluation of the recommender systems is another important step in order to assess the effectiveness of the method. When dealing with numerical labels, as the 5-star ratings, the most common way to validate a recommender system is based on their prediction value, i.e., the capacity to predict the user’s choices. Standard functions such as *root mean square error* (RMSE), *precision*, *recall*, or *ROC/cost* curves have been extensively used.

However, there are several other ways to evaluate the systems. It is because metrics are entirely relevant to point of view of the person who has to evaluate it. Imagine the following three persons: (a) a marketing guy; (b) a technical system designer; and (c) a final user. It is clear that what is relevant for all of them is not the same. For a marketing guy, what is usually important is how the system helps to push the product, for the technical system designer is how efficient is the algorithm, and for the final user is if the system gives him good, or mostly cool, results. In the literature we can see two main typologies: *offline* and *online* evaluation.

We refer to evaluation as offline when a set of labeled data is obtained and then divided into two sets: a *training set* and a *test set*. The training set is used to create the model and adjust all the parameters; while the test set is used to determine selected evaluation metrics. As mentioned above, standard metrics such as RMSE, precision, and recall are extensively used, but recently other indirect functions have also started to be widely considered. Examples of these: diversity, novelty, coverage, cold-start, or serendipity, the latter is a quite popular metric that evaluates how surprising the recommendations are. For further discussion of this field, the reader is referred to [[2](#431834_2_En_9_Chapter.xhtml_CR2)].

We refer to evaluation as online when a set of tools is used that allows us to look at the interactions of users with the system. The most common online technique is called *A-B testing* and has the benefit of allowing evaluation of the system at the same time as users are learning, buying, or playing with the recommender system. This brings the evaluation closer to the actual working of the system and makes it really effective when the purpose of the system is to change or influence the behavior of users. In order to evaluate the test, we are interested in measuring how user behavior changes when the user is interacting with different recommender systems. Let us give an example: imagine we want to develop a music recommender system like Pandora, where your final goal is none other than for users to love your intelligent music station and spend more time listening to it. In such a situation, offline metrics like RMSE are not good enough. In this case, we are particularly interested in evaluation of the global goal of the recommender system as it is the long-term profit or user retention.

## 9.5 Practical Case

In this section, we will play with a real dataset to implement a movie recommender system. We will work with a user-based collaborative system with the *MovieLens* dataset.

### 9.5.1 MovieLens Dataset

MovieLens datasets are a collection of movie ratings produced by hundreds of users collected by the GroupLens Research Project at the University of Minnesota and released into the public domain. Several versions of this dataset can be found at the GroupLens site.^([^(59)](#fn59)) Figure [9.1](#431834_2_En_9_Chapter.xhtml_Fig1) shows a capture of this website.

Although performance on bigger dataset is expected to be better, we will work with the smallest dataset: *MovieLens 100K Dataset*. Working with this lite version has the benefit of less computational costs, while we will also get the basic skills required on user-based recommender systems.![](images/431834_2_En_9_Chapter/431834_2_En_9_Fig1_HTML.png)

A screenshot of the Group Lens Research lab webpage provides datasets of Movie Lens including the Movie Lens 100 K, 1 M, and 10 M. These datasets comprise ratings from users on various movies serving as stable benchmark datasets for research purposes.

Fig. 9.1

Grouplens website

Once you have downloaded and unzipped the file into a directory, you can create a DataFrame with the following code:![](images/431834_2_En_9_Chapter/431834_2_En_9_Figa_HTML.png)

A snippet of Python code loads user, rating, and movie data from the Movie Lens dataset into a Data Frame. It merges and extracts required fields, then displays basic statistics and the first few rows of the resulting Data Frame.

![](images/431834_2_En_9_Chapter/431834_2_En_9_Figb_HTML.png)

A snippet of the output from a Python script depicts basic statistics about a Movie Lens dataset. It includes the total number of ratings, unique users, unique items, and a snippet of the Data Frame displaying user I D s, movie titles, movie I D s, and ratings.

If you explore the dataset in detail, you will see that it consists of:

*   100,000 ratings from 943 users of 1682 movies. Ratings are from 1 to 5.

*   Each user has rated at least 20 movies.

*   Simple demographic info for the users (age, gender, occupation, zip).

### 9.5.2 The Naïve Recommender

First of all, let’s build our naïve recommender: A random recommender system.

We can define our recommender system with a Python class. This class consists of a constructor and three methods: fit, predict_score and predict_top.![](images/431834_2_En_9_Chapter/431834_2_En_9_Figc_HTML.png)

A snippet of a program defines a Random Recommender class in Python. The class includes methods for fitting the model with training data, predicting scores for given user and movie pairs, and predicting top movie recommendations for a given user.

For the evaluation of the system, we define a function called evaluate. This function estimates the score for all items in the test set (X_test) and compares them with the real values using the RMSE, precision, recall and the Mean Average Precision (MAP).![](images/431834_2_En_9_Chapter/431834_2_En_9_Figd_HTML.png)

A snippet of Python code for evaluating a recommendation system using metrics like R M S E, Precision, Recall, and M A P. The evaluation is performed on test data, and the results are printed.

We are ready to create the object and train it using training data. We can do it with the following code:![](images/431834_2_En_9_Chapter/431834_2_En_9_Fige_HTML.png)

A snippet of Python code creating an instance of the Random Recommender class random underscore recsys and fitting it with training data X underscore train.

Once the model is trained, we can evaluate it as follows:![](images/431834_2_En_9_Chapter/431834_2_En_9_Figf_HTML.png)

A snippet of Python code to evaluate the function to assess the performance of a recommendation system reco underscore random using training data X underscore train and testing data X underscore test with a recommendation parameter set to 50.

![](images/431834_2_En_9_Chapter/431834_2_En_9_Figg_HTML.png)

A snippet of Python code depicts output displaying the R M S E of 1.6240, Precision of 0.0000, Recall of 0.0000, and M A P of 0.0000.

The random model has achieved an RMSE of 1.6241 and Precision, Recall and MAP of 0.0%. These are the numbers we need to beat.

### 9.5.3 User-Based Collaborative Filtering

In order to create a user-based collaborative recommender system we must define: (1) a prediction function, (2) a user-similarity function, and (3) an evaluation function.

**Prediction Function**

The prediction function behind the user-based CF will be based on the movie ratings from similar users. So, in order to recommend a movie, *p*, from a set of movies, *P*, to a given user, *a*, we first need to see the set of users, *B*, who have already seen *p*. Then, we need to see the taste similarity between these users in *B* and user *a*. The most simple prediction function for a user *a* and movie *p* can be defined as follows:![$$\begin{aligned} pred(a,p) = \frac{\sum _{b \in B}{sim(a,b)(r_{b,p})}}{\sum _{b \in B}{sim(a,b)}} \end{aligned}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_Equ1.png)(9.1)where *sim*(*a*, *b*) is the similarity between user *a* and user *b*, *B* is the set of users in the dataset that have already seen *p* and ![$$r_{b,p}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq1.png) is the rating of *p* by *b*.Let us give an example (see Table [9.1](#431834_2_En_9_Chapter.xhtml_Tab1)). Imagine the system can only recommend one movie, since the rest have already been seen by the user. So, we only want to estimate the score corresponding to that movie. The movie has been seen by Paul, Alice, Marc, and Anne and scored 3, 3, 4, and 3, respectively. Similarity between user *a* and Paul, Alice, Marc, and Anne has been computed “somehow” (we will see later how we can compute it) and the values are 0.99, 0.38, 0.89 and 0.92 respectively. If we follow the previous equation, the estimated score is 3.41, as seen in Table [9.1](#431834_2_En_9_Chapter.xhtml_Tab1).Table 9.1

Recommender system

| Critic | sim(a, b) | Rating Movie1: ![$$r_{b,p_1}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq2.png) | ![$$sim(a,b)(r_{b,p_1})$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq3.png) |
| --- | --- | --- | --- |
| Paul | 0.99 | 3 | 2.97 |
| Alice | 0.38 | 3 | 1.14 |
| Marc | 0.89 | 4.5 | 4.0 |
| Anne | 0.92 | 3 | 2.77 |
| ![$$\sum _{b \in N}{sim(a,b)(r_{b,p})}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq4.png) |   |   | 10.87 |
| ![$$\sum _{b \in N}{sim(a,b)}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq5.png) |   |   | 3.18 |
| *pred*(*a*, *p*) |   |   | 3.41 |

**User Similarity Function**

The computation of the similarity between users is one of the most critical steps in the CF algorithms. The basic idea behind the similarity computation between two users *a* and *b* is that we can first isolate the set *P* of items rated by both users, and then apply a similarity computation technique to determine the similarity.

The set of common_movies can be obtained with the following code:![](images/431834_2_En_9_Chapter/431834_2_En_9_Figh_HTML.png)

A snippet of Python code compares the movie ratings between 2 users, determining common movies, and displaying the subset of data for each user.

![](images/431834_2_En_9_Chapter/431834_2_En_9_Figi_HTML.png)

A snippet of Python code for output depicts the number of common movies 11 and subsets of movie ratings for User 1 and User 2, indicating the titles and ratings for shared movies 5 for Kolya for user 1 and Kolya and Shall we dance for user 2.

Once the set of ratings for all movies common to the two users has been obtained, we can compute the user similarity. Some of the most common similarity functions used in CF methods are as follows:

**Euclidean distance:**![$$\begin{aligned} sim(a,b) = \frac{1}{1 + \sqrt{\sum _{p \in P}{(r_{a,p} - r_{b,p})^2}}} \end{aligned}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_Equ2.png)(9.2)**Pearson correlation:**![$$\begin{aligned} sim(a,b) = \frac{\sum _{p\in P} (r_{a,p}-\bar{r_a})(r_{b,p}-\bar{r_b})}{\sqrt{\sum _{p \in P}(r_{a,p}-\bar{r_a})}\sqrt{\sum _{p \in P}(r_{b,p}-\bar{r_b})}} \end{aligned}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_Equ3.png)(9.3)where ![$$\bar{r_a}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq6.png) and ![$$\bar{r_b}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq7.png) are the mean ratings of users *a* and *b*.**Cosine distance:**![$$\begin{aligned} sim(a,b) = \frac{a \cdot b}{|a| \cdot |b|} \end{aligned}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_Equ4.png)(9.4)Now, the question: Which function should we use? The answer is that there is no fixed recipe; but there are some issues we can take into account when choosing the proper similarity function. On the one hand, Pearson correlation usually works better than Euclidean distance since it is based more on the ranking than on the values. So, two users who usually like more the same set of items, although their rating is on different scales, will come out as similar users with Pearson correlation but not with Euclidean distance. On the other hand, when dealing with binary/unary data, i.e., like versus not like or buy versus not buy, instead of scalar or real data like ratings, cosine distance is usually used.Let us define a function to compute the user’s similarity:![](images/431834_2_En_9_Chapter/431834_2_En_9_Figj_HTML.png)

A snippet of Python code defines a function to compute user-based similarity scores using either Pearson correlation or Euclidean distance, depending on the specified method. The function considers common movie ratings between 2 users.

Figure [9.2](#431834_2_En_9_Chapter.xhtml_Fig2) shows the correlation plots for user 1 versus user 8 and user 1 versus user 31\. Each point in the plots corresponds to a different set of ratings from the two users of the same movies. The bigger the dot, the larger the set of movies rated with the corresponding values. We can observe in these plots that ratings from user 1 are more correlated with ratings from user 8 than from the user 31\. However, as we can observe in the following outputs, the Euclidean similarity between user 1 and user 31 is closer than between user 1 and user 8.![](images/431834_2_En_9_Chapter/431834_2_En_9_Fig2_HTML.png)

2 Scatter plots compare the movie ratings of User 1 with Users 8 and 31\. Each point represents a movie rating, showing the relationship between User 1 and the respective users.

Fig. 9.2

Similarity between users

![](images/431834_2_En_9_Chapter/431834_2_En_9_Figk_HTML.png)

A snippet of Python code to compare the Euclidean and Pearson similarity scores between User 1 and Users 8 and 31, based on movie ratings in the dataset.

![](images/431834_2_En_9_Chapter/431834_2_En_9_Figl_HTML.png)

A snippet of code demonstrates the computation of Euclidean and Pearson similarities between User 1 and other users 8, 31 based on movie ratings.

**Evaluation**

In order to validate the system, we will divide the dataset into two different sets: one called X_train containing ![$$80\%$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq8.png) of the data from each user; and another called X_test, with the remaining ![$$20\%$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq9.png) of the data from each user. In the following code we create a function assign_to_set that creates a new column in the DataFrame indicating which sample it belongs to.![](images/431834_2_En_9_Chapter/431834_2_En_9_Figm_HTML.png)

A snippet of code creates a train test split in a data frame using a random sampling approach. Approximately 20% of the data is marked for testing. The resulting train and test data frames are named X underscore train and X underscore test, respectively.

The resulting X_train and X_test sets have 79619 and 20381 ratings, respectively.Once the data is divided in these sets, we can build a model with the training set and evaluate its performance using the test set. To validate or methods we can use the standard Root Mean Square Error (RMSE):![$$\begin{aligned} RMSE = \sqrt{\left( \frac{\sum (\hat{y}-y)^2}{n}\right) } \end{aligned}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_Equ5.png)(9.5)where *y* is the real rating and ![$$\hat{y}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq10.png) is the predicted rating.![](images/431834_2_En_9_Chapter/431834_2_En_9_Fign_HTML.png)

A code snippet defines a function to compute R M S E between predicted and true values. The function takes 2 arrays, y underscore pred predicted values and y underscore true values, and returns the R M S E.

Or instead, we can use ranking measures such as the Precision, Recall or Mean Average Precision (AP) given a set of recommended items:![](images/431834_2_En_9_Chapter/431834_2_En_9_Figo_HTML.png)

A code snippet defines functions for precision, recall, and average precision A P calculations. The precision function calculates the precision of recommended items, the recall function computes recall, and the A P function computes the average precision based on recommended and relevant items.

**Collaborative Filtering Class**

Similarly, we can build our collaborative recommender system with a Python class. This class consists of a constructor and three methods: fit, predict_score, predict_top. In this case, the fit will be in charge to compute and store the users similarities into a Python dictionary. This is a really simple method but quite expensive in terms of computation when dealing with a large dataset. We decided to show one of the most basic schemes in order to implement it. More complex algorithms can be used in order to improve the computations cost. Moreover, online strategies can be used when dealing with a really dynamic problems. In the predict the score for a movie and a user is estimated.![](images/431834_2_En_9_Chapter/431834_2_En_9_Figp_HTML.png)

A code snippet defines the collaborative filtering class for the collaborative filtering model. The fit method prepares data structures for estimation, including creating a similarity matrix based on user similarity using the Pearson correlation method.

Now, the collaborative model can be trained and executed with the following lines:![](images/431834_2_En_9_Chapter/431834_2_En_9_Figq_HTML.png)

A code snippet to predict the scoring method within the collaborative filtering class. This method predicts the score for a given user and movie based on collaborative filtering, utilizing the user's similarity with other users who have also rated the movie.

![](images/431834_2_En_9_Chapter/431834_2_En_9_Figr_HTML.png)

A snippet of code where a collaborative filtering model is instantiated, fitted to the training data X train, and then evaluated on the test data X test with a recommendation list length of 50.

As we can see, our first collaborative recommender has yielded an *RMSE* of 1.069 and an *MAP* of 0.0029\. We have made significant progress from our random model, and while the potential for further improvement exists with a larger dataset, let us explore how we can enhance our results with a few tricks

**Trick 1**: Since humans do not usually act the same as critics, i.e., some people usually rank movies higher or lower than others, this prediction function can be easily improved by taking into account the user mean as follows:![$$\begin{aligned} pred(a,p) = \bar{r_a} + \frac{\sum _{b \in B}{sim(a,b)*(r_{b,p}-\bar{r_b})}}{\sum _{b \in B}{sim(a,b)}} \end{aligned}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_Equ6.png)(9.6)where ![$$ \bar{r_a}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq11.png) and ![$$\bar{r_b}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq12.png) are the mean rating of user *a* and *b*. Let us see an example (see Table [9.2](#431834_2_En_9_Chapter.xhtml_Tab2)).Let us see an example: Prediction for the user “a” with ![$$\bar{r_a}=3.5$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq13.png).Table 9.2

Recommender system using mean user ratings

| Critic | sim(a, b) | Mean ratings: ![$$\bar{r_b}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq14.png) | Rating Movie1: ![$$r_{b,p_1}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq15.png) | ![$$sim(a,b)*(r_{b,p_1})$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq16.png) |
| --- | --- | --- | --- | --- |
| Paul | 0.99 | 4.3 | 3 | −1.28 |
| Alice | 0.38 | 2.73 | 3 | 0.1 |
| Marc | 0.89 | 3.12 | 4.5 | 1.22 |
| Anne | 0.92 | 3.98 | 3 | −0.9 |
| ![$$\sum _{b \in N}{sim(a,b)*(r_{b,p}-\bar{r_b})}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq17.png) |   |   |   | −1.13 |
| ![$$\sum _{b \in N}{sim(a,b)}$$](images/431834_2_En_9_Chapter/431834_2_En_9_Chapter_TeX_IEq18.png) |   |   |   | 3.18 |
| *pred*(*a*, *p*) |   |   |   | 3.14 |

If we modify the recommender system using Eq. ([9.6](#431834_2_En_9_Chapter.xhtml_Equ6)), we obtain an RSME of 1.0151 and an MAP of 0.0025.

## 9.6 Conclusions

In this chapter, we have introduced what are recommender systems, how they work, and how they can be implemented in Python. We have seen that there are different types of recommender systems based on the information they use, as well as the output they produce. We have introduced content-based recommender systems and collaborative recommender systems; and we have seen the importance of defining the similarity function between items and users.

We have learned how recommender system can be implemented in Python in order to answer questions such as which movie should I rent? We have also discussed how recommender system should be evaluated, and several online and offline metrics.

Finally, we have worked with a publicly available dataset from GroupLens in order to implement and evaluate a collaborative recommendation system for movie recommendations.

Acknowledgements

This chapter was co-written by Santi Seguí and Eloi Puertas.

Footnotes[1](#431834_2_En_9_Chapter.xhtml_Fn1_source)[2](#431834_2_En_9_Chapter.xhtml_Fn2_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_10](https://doi.org/10.1007/978-3-031-48956-3_10)

# 10. Basics of Natural Language Processing

Laura Igual^([1](#431834_2_En_10_Chapter.xhtml_Aff20) [ ](#431834_2_En_10_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_10_Chapter.xhtml_Aff21) [ ](#431834_2_En_10_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsNatural language processingSentiment analysisBag of wordsLemmatizing

## 10.1 Introduction

In this chapter, we will go into the basics of Natural Language Processing (NLP) to process text data with examples of application related to sentiment analysis. The term sentiment analysis (or opinion mining) refers to the analysis from data of the attitude of the subject with respect to a particular topic. This attitude can be a judgment (appraisal theory), an affective state, or the intended emotional communication.

Generally, sentiment analysis is performed based on the processing of natural language, the analysis of text and computational linguistics. Although data can come from different data sources, in this chapter we will analyze sentiment in text data, using two particular text data examples: one from film critics, where the text is highly structured and maintains text semantics; and another example coming from social networks (tweets in this case), where the text can show a lack of structure and users may use (and abuse!) text abbreviations.

In the following sections, we will review some basic procedures of NLP that are common to perform sentiment analysis. In particular, we will analyze the steps required for data cleaning (that is, removing irrelevant text items not associated with sentiment information), producing a general representation of the text, and performing some statistical inference on the text represented to determine positive and negative sentiments.

Although the scope of sentiment analysis may introduce many aspects to be analyzed, in this chapter and for simplicity, we will analyze binary sentiment analysis categorization problems. We will thus basically learn to classify positive against negative opinions from text data. The scope of sentiment analysis is broader, and it includes many aspects that make analysis of sentiments a challenging task. Some interesting open issues in this topic are as follows:

*   Identification of sarcasm: sometimes without knowing the personality of the person, you do not know whether ‘bad’ means bad or good.

*   Lack of text structure: in the case of Twitter, for example, it may contain abbreviations, and there may be a lack of capitals, poor spelling, poor punctuation, and poor grammar, all of which make it difficult to analyze the text.

*   Many possible sentiment categories and degrees: positive and negative is a simple analysis, one would like to identify the amount of hate there is inside the opinion, how much happiness, how much sadness, etc.

*   Identification of the object of analysis: many concepts can appear in text, and how to detect the object that the opinion is positive for and the object that the opinion is negative for is an open issue. For example, if you say “She won him!”, this means a positive sentiment for her and a negative sentiment for him, at the same time.

*   Subjective text: another open challenge is how to analyze very subjective sentences or paragraphs. Sometimes, even for humans it is very hard to agree on the sentiment of these highly subjective texts.

## 10.2 Data Cleaning

In order to perform sentiment analysis, first we need to deal with some processing steps on the data. Next, we will apply the different steps on simple ‘toy’ sentences to understand better each one. Later, we will perform the whole process on larger datasets.

Given the input text data in cell [1], the main task of data cleaning is to remove those characters considered as noise in the data mining process. For instance, comma or colon characters. Of course, in each particular data mining problem different characters can be considered as noise, depending on the final objective of the analysis. In our case, we are going to consider that all punctuation characters should be removed, including other non-conventional symbols. In order to perform the data cleaning process and posterior text representation and analysis we will use the *Natural Language Toolkit* (NLTK) library for the examples in this chapter.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figa_HTML.png)

Four lines of Python code. N L T K is library is depicted.

The first step consists of defining a list with all word-vectors in the text. NLTK makes it easy to convert documents-as-strings into word-vectors, a process called tokenizing. See the example below.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figb_HTML.png)

Three lines of code. The tokenizing process is used with all word-vectors in the text.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figc_HTML.png)

A screenshot contains the output of the described Python code. It includes 5 lines of text.

Thus, for each line of text in raw_docs, word_tokenize function will set the list of word-vectors. Now we can search the list for punctuation symbols, for instance, and remove them. There are many ways to perform this step. Let us see one possible solution using the String library.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figd_HTML.png)

Two lines of Python code. The text is as follows. Import string. String dot punctuation.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Fige_HTML.png)

A set of common punctuation symbols. It depicts the string dot punctuation function.

See that string.punctuation contains a set of common punctuation symbols. This list can be modified according to the symbols you want to remove. Let us see with the next example using the *Regular Expressions* (RE) package how punctuation symbols can be removed. Note that many other possibilities to remove symbols exist, such as directly implementing a loop comparing position by position.

In the input cell [6], and without going into the details of RE, re.compile contains a list of “expressions”, the symbols contained in string.punctuation.

Then, for each item in tokenized_docs that matches an expression/symbol contained in regex, the part of the item corresponding to the punctuation will be substituted by u” (where u refers to unicode encoding). If the item after substitution corresponds to u”, it will be not included in the final list. If the new item is different from u”, it means that the item contained text other than punctuation, and thus it is included in the new list without punctuation tokenized_docs_no_punctuation. The results of applying this script are shown in the output cell [7].![](images/431834_2_En_10_Chapter/431834_2_En_10_Figf_HTML.png)

A code snippet illustrate the tokenized underscore docs underscore no underscore punctuation function.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figg_HTML.png)

6 lines of text. It depicts the output cell.

One can see that punctuation symbols are removed, and those words containing a punctuation symbol are kept and marked with an initial u. If the reader wants more details, we recommend to read information about the RE package^([^(60)](#fn60)) for treating expressions.

Another important step in many data mining systems for text analysis consists of stemming and lemmatizing. Morphology is the notion that words have a root form. If you want to get to the basic term meaning of the word, you can try applying a stemmer or lemmatizer. This step is useful to reduce the dictionary size and the posterior high-dimensional and sparse feature spaces. NLTK provides different ways of performing this procedure. In the case of running the porter.stem(word) approach, the output is shown next.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figh_HTML.png)

10 lines of Python code. It illustrates the porter dot stem open bracket, word, close bracket, approach.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figi_HTML.png)

9 lines of text illustrate the output cell of the given previous code snippet.

These kind of approaches are very useful in order to reduce the exponential number of combinations of words with the same meaning and match similar texts. Words such as “interest” and “interesting” will be converted into the same word “interest” making the comparison of texts easier, as we will see later.

Another very useful data cleaning procedure consists of removing HTML entities and tags. Those may contain words and other symbols that were not removed by applying the previous procedures, but that do not provide useful meaning for text analysis and will introduce noise in our posterior text representation procedure. There are many possibilities for removing these tags. Here we show another example using the same NLTK package.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figj_HTML.png)

A code snippet illustrates the example of the N L T K package.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figk_HTML.png)

Two paragraphs. Each paragraph contains 5 to 6 lines of text, that represents the output cell.

You can see that tags such as “<p>” and “</a>” have been removed. The reader is referred to the RE package documentation to learn more about how to use it for data cleaning and HTLM parsing to remove tags.

## 10.3 Text Representation

In the previous section we have analyzed different techniques for data cleaning, stemming, and lemmatizing, and filtering the text to remove other unnecessary tags for posterior text analysis. In order to analyze sentiment from text, the next step consists of having a representation of the text that has been cleaned. Although different representations of text exist, the most common ones are variants of *Bag of Words* (BoW) models [[1](#431834_2_En_10_Chapter.xhtml_CR1)]. The basic idea is to think about word frequencies. If we can define a dictionary of possible different words, the number of different existing words will define the length of a feature space to represent each text. See the toy example in Fig. [10.1](#431834_2_En_10_Chapter.xhtml_Fig1). Two different texts represent all the available texts we have in this case. The total number of different words in this dictionary is seven, which will represent the length of the feature vector. Then we can represent each of the two available texts in the form of this feature vector by indicating the number of word frequencies, as shown in the bottom of the figure. The last two rows will represent the feature vector codifying each text in our dictionary.![](images/431834_2_En_10_Chapter/431834_2_En_10_Fig1_HTML.png)

An illustration of B o W representation for text 1 and 2\. Text 1 contains number 1 for the following words. I. Like. Tomatoes. More. Than. Apples. Number 0 is for reading. Text 2 contains number 1 for the following words. I. Like. Reading.

Fig. 10.1

Example of BoW representation for two texts

Next, we will see a particular case of bag of words, the *Vector Space Model* of text: TF-IDF (term frequency–inverse distance frequency). First, we need to count the terms per document, which is the term frequency vector. See a code example below.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figl_HTML.png)

9 lines of Python code. It illustrates an example for the vector space model text.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figm_HTML.png)

A screenshot contains the output of the given Python code.

Here, we have introduced the Python object called a Counter. Counters are only in Python 2.7 and higher. They are useful because they allow you to perform this exact kind of function: counting in a loop. A Counter is a dictionary subclass for counting hashable objects. It is an unordered collection where elements are stored as dictionary keys and their counts are stored as dictionary values. Counts are allowed to be any integer value including zero or negative counts.

Elements are counted from an iterable or initialized from another mapping (or Counter).![](images/431834_2_En_10_Chapter/431834_2_En_10_Fign_HTML.png)

Two lines of code illustrate the counter objects.

Counter objects have a dictionary interface except that they return a zero count for missing items instead of raising a KeyError.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figo_HTML.png)

Two lines of code illustrate the counter objects.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figp_HTML.png)

A screenshot contains the output cell of the previous code snippet.

Let us call this a first stab at representing documents quantitatively, just by their word counts (also thinking that we may have previously filtered and cleaned the text using previous approaches). Here we show an example for computing the feature vector based on word frequencies.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figq_HTML.png)

A code snippet illustrates the example for computing the feature vector based on word frequencies.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figr_HTML.png)

A screenshot contains the output of the previous code snippet.

Now, every document is in the same feature space, meaning that we can represent the entire corpus in the same dimensional space. Once we have the data in the same feature space, we can start applying some machine learning methods: learning, classifying, clustering, and so on. But actually, we have a few problems. Words are not all equally informative. If words appear too frequently in a single document, they are going to muck up our analysis. We want to perform some weighting of these term frequency vectors into something a bit more representative. That is, we need to do some vector normalizing. One possibility is to ensure that the L2 norm of each vector is equal to 1.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figs_HTML.png)

A code snippet illustrates the L 2 norm of each vector.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figt_HTML.png)

An output cell of the previous Python code.

You can see that we have scaled down the vectors so that each element is between [0, 1]. This will avoid getting a diminishing return on the informative value of a word massively used in a particular document. For that, we need to scale down words that appear too frequently in a document.

Finally, we have a final task to perform. Just as not all words are equally valuable within a document, not all words are valuable across all documents. We can try reweighting every word by its inverse document frequency.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figu_HTML.png)

A code snippet illustrates the inverse document frequency.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figv_HTML.png)

5 lines of text illustrate output of the previous code.

Now we have a general sense of information values per term in our vocabulary, accounting for their relative frequency across the entire corpus. Note that this is an inverse. To get TF-IDF weighted word vectors, we have to perform the simple calculation of the term frequencies multiplied by the inverse frequency values.

In the next example we convert our IDF vector into a matrix where the diagonal is the IDF vector.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figw_HTML.png)

6 lines of Python code illustrate the example of the I D F vector conversion into a matrix.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figx_HTML.png)

An output of the previous python code. The diagonal is the I D F vector.

That means we can now multiply every term frequency vector by the inverse document frequency matrix. Then, to make sure we are also accounting for words that appear too frequently within documents, we will normalize each document using the L2 norm.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figy_HTML.png)

A code snippet illustrates the document using the L 2 form.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figz_HTML.png)

An output of the previous python code.

### 10.3.1 Bi-Grams and n-Grams

It is sometimes useful to take significant bi-grams into the model based on the BoW. Note that this example can be extended to *n*-grams. In the fields of computational linguistics and probability, an *n*-gram is a contiguous sequence of *n* items from a given sequence of text or speech. The items can be phonemes, syllables, letters, words, or base pairs according to the application. The *n*-grams are typically collected from a text or speech corpus.

A *n*-gram of size 1 is referred to as a “uni-gram”; size 2 is a “bi-gram” (or, less commonly, a “digram”); size 3 is a “tri-gram”. Larger sizes are sometimes referred to by the value of *n*, e.g., “four-gram”, “five-gram”, and so on. These *n*-grams can be introduced within the BoW model just by considering each different *n*-gram as a new position within the feature vector representation.

## 10.4 Practical Cases

Python packages provide useful tools for analyzing text. The reader is referred to the NLTK and *Textblob* package^([^(61)](#fn61)) documentation for further details. Here, we will perform all the previously presented procedures for data cleaning, stemming, and representation and introduce some binary learning schemes to learn the text representations in the feature space. The binary learning schemes will receive examples for training positive and negative sentiment texts and we will apply them later to unseen examples from a test set.

We will apply the whole sentiment analysis process in two examples. The first corresponds to the Large Movie reviews dataset [[2](#431834_2_En_10_Chapter.xhtml_CR2)]. This is one of the largest public available datasets for sentiment analysis, which includes more than 50,000 texts from movie reviews including the ground truth annotation related to positive and negative movie reviews. As a proof on concept, for this example we use a subset of the dataset consisting of about 30% of the data.

The code re-uses part of the previous examples for data cleaning, reads training and testing data from the folders as provided by the authors of the dataset. Then, TF-IDF is computed, which performs all steps mentioned previously for computing feature space, normalization, and feature weights. Note that at the end of the script we perform training and testing based on two different state-of-the-art machine learning approaches: *Naive Bayes* and *Support Vector Machines*. It is beyond the scope of this chapter to give details of the methods and parameters. The important point here is that the documents are represented in feature spaces that can be used by different data mining tools.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figaa_HTML.png)

A code snippet illustrate the sentiment analysis process.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figab_HTML.png)

A code snippet illustrate the example of the naive bayes and S V M approaches.

In addition to the machine learning implementations provided by the Scikit-learn module used in this example, NLTK also provides useful learning tools for text learning, which also includes Naive Bayes classifiers. Another related package with similar functionalities is Textblob. The results of running the script are shown next.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figac_HTML.png)

8 lines of text illustrate the output of the previous python code.

We can see that the training error of Naive Bayes on the selected data is 129/4313 while in testing it is 2087/6292\. Interestingly, the training error using SVM is higher (1288/4313), but it provides a better generalization of the test set than Naive Bayes (1680/6292). Thus it seems that Naive Bayes produces more overfitting of the data (selecting particular features for better learning the training data but producing such high modifications of the feature space for testing that cannot be recovered, just reducing the generalization capability of the technique). However, note that this is a simple execution with standard methods on a subset of the dataset provided. More data, as well as many other aspects, will influence the performance. For instance, we could enrich our dictionary by introducing a list of already studied positive and negative words.^([^(62)](#fn62)) For further details of the analysis of this dataset, the reader is referred to [[2](#431834_2_En_10_Chapter.xhtml_CR2)].

Finally, let us see another example of sentiment analysis based on tweets. Although there is some work using more tweet data^([^(63)](#fn63)) here we present a reduced set of tweets which are analyzed as in the previous example of movie reviews. The main code remains the same except for the definition of the initial data.![](images/431834_2_En_10_Chapter/431834_2_En_10_Figad_HTML.png)

A code snippet illustrates the example of the sentiment analysis based on the tweets.

![](images/431834_2_En_10_Chapter/431834_2_En_10_Figae_HTML.png)

An output of the previous program code.

In this scenario both learning strategies achieve the same recognition rates in both training and test sets. Note that similar words are shared between tweets. In practice, with real examples, tweets will include unstructured sentences and abbreviations, making recognition harder.

## 10.5 Conclusions

In this chapter, we reviewed the basics of NLP applied to the problem of binary sentiment analysis from text data: data cleaning to remove irrelevant symbols, punctuation and tags; stemming in order to define the same root for different works with the same meaning in terms of sentiment; defining a dictionary of words (including *n*-grams); and representing text in terms of a feature space with the length of the dictionary. We have also seen codification in this feature space, based on normalized and weighted term frequencies. We have defined feature vectors that can be used by any machine learning technique in order to perform sentiment analysis (binary classification in the examples shown), and reviewed some useful Python packages, such as NLTK and Textblob, for sentiment analysis.

As discussed in the introduction of this chapter, we have only reviewed the sentiment analysis problem and described common procedures for performing the analysis resulting from a binary classification problem. Several open issues can be addressed in further research, such as the identification of sarcasm, a lack of text structure (as in tweets), many possible sentiment categories and degrees (not only binary but also multiclass, regression, and multilabel problems, among others), identification of the object of analysis, or subjective text, to name a few.

The NLP tools described in this chapter can define a basis for dealing with those more challenging problems. One recent example of current state-of-the-art research is the work of [[3](#431834_2_En_10_Chapter.xhtml_CR3)], where deep learning architectures are used for sentiment analysis. Deep learning strategies are currently a powerful tool in the fields of pattern recognition, machine learning, and computer vision, among others; the main deep learning strategies are based on neural network architectures. In the work of [[3](#431834_2_En_10_Chapter.xhtml_CR3)], a deep learning model builds up a representation of whole sentences based on the sentence structure, and it computes the sentiment based on how words form the meaning of longer phrases. In the methods explained in this chapter, *n*-grams are the only features that capture those semantics. Although in the text that lack structures such as tweets, this technology would not benefit from semantics, it will in the case of movie reviews as well as most existing text mining problems. For further discussion in this field, the reader is referred to [[4](#431834_2_En_10_Chapter.xhtml_CR4), [5](#431834_2_En_10_Chapter.xhtml_CR5)].

Acknowledgements

This chapter was co-written by Sergio Escalera and Santi Seguí.

Footnotes[1](#431834_2_En_10_Chapter.xhtml_Fn1_source)[2](#431834_2_En_10_Chapter.xhtml_Fn2_source)[3](#431834_2_En_10_Chapter.xhtml_Fn3_source)[4](#431834_2_En_10_Chapter.xhtml_Fn4_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_11](https://doi.org/10.1007/978-3-031-48956-3_11)

# 11. Deep Learning

Laura Igual^([1](#431834_2_En_11_Chapter.xhtml_Aff20) [ ](#431834_2_En_11_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_11_Chapter.xhtml_Aff21) [ ](#431834_2_En_11_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsMultilayer perceptronConvolutional neural networksImage classificationKeras

## 11.1 Introduction

Artificial Neural Networks (ANN) is a biologically inspired programming paradigm which enables a computer to learn from observational data. The origins of neural networks can be traced, at least, until 1949, when Hebb [[1](#431834_2_En_11_Chapter.xhtml_CR1)] proposed a simple learning principle for neurons: ‘fire together, wire together’. Later, in 1957, Rosenblatt [[2](#431834_2_En_11_Chapter.xhtml_CR2)] invented the first learning machine: the perceptron. These simple models were further developed for more than 30 years until 1986, when the backpropagation algorithm was proposed by Rumelhart et al. [[3](#431834_2_En_11_Chapter.xhtml_CR3)]. This algorithm was the first computational approach for training modern multilayer neural networks.

In spite of the fact that the discovery of the backpropagation algorithm started a rich research field leading to interesting models such as Convolutional Neural Networks (CNN) or Recurrent Neural Networks (RNN), its severe practical limitations at that time provoked after a few years what is known as the neural net winter, a period of reduced funding and interest in the field. The neural net winter ended in 2012, when a neural network called AlexNet [[4](#431834_2_En_11_Chapter.xhtml_CR4)] competed in the ImageNet Large Scale Visual Recognition Challenge. The network achieved a top-5 error of 15.3%, more than 10.8 percentage points ahead of the runner-up. These results, which were unexpectedly good, led to the current Deep Learning boom.

Deep Learning (DL) is a powerful set of techniques (and tricks) for learning neural networks with a high number of layers. Its notoriety builds upon the fact that it currently provides the best solutions to many problems in image recognition, speech recognition, and natural language processing, but at the same time some critics describe deep learning as a black box where data goes in and predictions come out without any kind of transparency.

## 11.2 Perceptron

The Perceptron can be considered the simplest neural network model, and usually referred to as the building block of artificial neural networks. Given an input vector ![$${\textbf{x}}$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq1.png) of *n* values![$$(x_1, x_2, ..., x_n)$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_Equ1.png)often called input features, this model outputs either 1 (yes) or 0 (no). Mathematically, the model is defined as:![$${y} = {\mathbf \sigma } \Big ( \textbf{w} \cdot {\textbf{x}} + { b} \Big )$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_Equ2.png)where *y* is the output of the model, ![$${\textbf{w}}$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq2.png) represents the weights associated with the input features, *b* is the bias term and ![$$\sigma $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq3.png) is known as the activation function, which in the case of the original perceptron is the linear threshold unit defined as:![$${\displaystyle f(\textbf{x} )={{\left\{ \begin{array}{ll}1&amp;{}{\text {if }}\ \textbf{w} \cdot \textbf{x} +b&gt;0,\\ 0&amp;{}{\text {otherwise}}\end{array}\right. }}} $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_Equ3.png)As you may observe, the Perceptron bears a strong resemblance to Logistic Regression. However, while Logistic Regression offers a probabilistic output, the Perceptron produces an output determined by a strict threshold. This is one of the reasons why Logistic Regression is typically favored over the Perceptron for linear classification tasks.

## 11.3 Multilayer Perceptron

Basic neurons, such as Perceptrons, can be assembled into more complex structures by employing various sets of weights on the same data vector. This arrangement creates what is known as a *layer*, and these layers can be stacked one on top of the other to build a multilayer network.

It is important to notice that a multilayer neural network can be seen as a composition of matrix products (matrices represent weights) and non-linear activation functions. For the case of a 2-layer network, the outcome is:![$$ {\textbf{y}} = {\mathbf \sigma }\Big ( W^1 {\mathbf \sigma }\Big ( W^0 {\textbf{x}} + {\textbf{b}}^0 \Big ) + {\textbf{b}}^1 \Big )$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_Equ4.png)where ![$${\mathbf \sigma }$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq4.png) represents a vectorial version of the activation function and ![$$W^i$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq5.png) are the weights of each layer in matrix form.

Non-linear activation functions play a pivotal role in neural networks as they inject non-linearity into the model, empowering neural networks to discern and adapt to intricate non-linear patterns within data. The choice of activation function depends on the specific problem, the architecture of the neural network, and empirical testing. Contemporary neural networks predominantly rely on the ReLU function, ![$$ReLU(\textbf{x}) = \text{ max }(0,\textbf{x})$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq6.png), rather than sigmoid for their activation needs. ReLU and its variants (Leaky ReLU, PReLU, etc.) are often preferred in many scenarios due to their computational efficiency and success in deep learning applications. However, the choice of activation function is a hyperparameter that can be tuned to optimize a neural network for a particular task.

What is interesting about multilayer perceptrons (MLPs) is that it has been shown that even a 2-layer neural network, with a single hidden layer,^([^(64)](#fn64)) containing a finite number of neurons can approximate any continuous function of ![$$\textbf{R}^n$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq7.png). This fact makes neural networks a sound candidate to implement learning from data methods. The question is then: how to find the optimal parameters, ![$${\textbf{w}} = (W^i,{\textbf{b}})$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq8.png), to approximate a function that is implicitly defined by a set of samples ![$$\{({\textbf{x}}_1, {\textbf{y}}_1), \dots , ({\textbf{x}}_n, {\textbf{y}}_n)\}$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq9.png)?

### 11.3.1 Training Neural Networks

Training a neural network using gradient descent is a fundamental process in deep learning. Gradient descent is an optimization algorithm used to minimize the loss or cost function of the neural network by adjusting the model’s parameters (weights and biases). Here’s a step-by-step description of the process:

1.  1.

    Start by initializing the weights and biases of the neural network randomly.

2.  2.

    Perform a forward pass through the neural network with a minibatch^([^(65)](#fn65)) of training data. A predicted output is obtained for each input sample.

3.  3.

    Calculate the loss (or error) between the predicted output and the actual target values. Common loss functions include mean squared error (MSE) for regression tasks and categorical cross-entropy for classification tasks.

4.  4.

    Backpropagation: This is the key step in gradient descent. In backpropagation, the gradient (partial derivatives) of the loss function with respect to each parameter (weights and biases) in the network is computed. This is done by applying the chain rule of calculus in reverse order, starting from the output layer and moving backward through the network.

5.  5.

    Adjust the parameters (weights and biases) in the direction that reduces the loss. This is done by subtracting the gradient of the loss with respect to each parameter from the current parameter value.

Steps 2 to 5 are repeated for multiple epochs^([^(66)](#fn66)) or until the loss converges to a satisfactory level.

Typically, training neural networks involves running multiple epochs, often for tens or hundreds of epochs, depending on the complexity of the problem and the convergence behavior of the model. The number of epochs is a hyperparameter that needs to be tuned during the training process. It is essential to monitor the model’s performance (e.g., training loss and validation accuracy) as the epochs progress to determine when to stop training or if additional epochs are needed to improve the model’s performance.

## 11.4 Playing with Neural Networks

Before proceeding further, we highly encourage the reader to visit this interactive site: [http://​playground.​tensorflow.​org](http://playground.tensorflow.org). Take the opportunity to experiment with creating neural network architectures to tackle three distinct challenges: handling two Gaussian data sets, concentric data, and X-or data (illustrated in Fig. [11.1](#431834_2_En_11_Chapter.xhtml_Fig1)). It is an excellent way to gain hands-on experience and insights into neural network behavior across various scenarios.![](images/431834_2_En_11_Chapter/431834_2_En_11_Fig1_HTML.png)

Three scatter plots feature different types of data distributions. Two Gaussians data, concentric data, and X or data.

Fig. 11.1

Three toy datasets

Upon closer examination of both non-linear scenarios–the concentric and X-or problems–it becomes evident that, despite employing multiple layers with numerous neurons in each layer, the utilization of a linear activation function proves insufficient for resolving the issue. Conversely, by integrating a non-linear activation function like sigmoid or ReLU, we can achieve a solution with just a single hidden layer.

## 11.5 Deep Learning with Keras

Let us see how we can implement our first neural network model. There are several libraries we can use with Python, such as Tensorflow,^([^(67)](#fn67)) PyTorch,^([^(68)](#fn68)) and Keras,^([^(69)](#fn69)) to name a few. These libraries provide powerful tools for developing and training neural networks, making them essential for machine learning and deep learning tasks.

In this chapter, we have chosen to work with Keras due to its simplicity and versatility. Keras is a high-level neural networks library, written in Python and capable of running on top of TensorFlow or PyTorch. It offers a user-friendly and intuitive interface for building and training neural networks, making it an excellent choice for developers who want to quickly prototype and experiment with deep learning models.

### 11.5.1 Running Environment

In order to run the notebooks, we can install Tensoflow library or use Google Colab,^([^(70)](#fn70)) Google’s free cloud service for AI developers. With Colab, we can develop deep learning applications on the GPU for free. We can use GPU as a backend for free for 12 h at a time!

To get started with Google Colab:

*   You need to signup and apply for access before you start using google colab: [https://​colab.​research.​google.​com/​.​](https://colab.research.google.com/.)

*   Once you get access, you can upload notebooks using File![$$-&gt;$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq10.png)Upload Notebook.

*   To enable GPU backend for your notebook use Runtime![$$-&gt;$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq11.png)Change runtime type![$$-&gt;$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq12.png)Hardware Accelerator![$$-&gt;$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq13.png)GPU.

### 11.5.2 Our First Neural Network Model

We will start with a simple dataset: the concentric circles. We can create the data as follows (Fig. [11.2](#431834_2_En_11_Chapter.xhtml_Fig2)):![](images/431834_2_En_11_Chapter/431834_2_En_11_Figa_HTML.png)

A screenshot of Python code that imports libraries for data visualization and model selection, generates a dataset with the make underscore circles function, and visualizes it using mat plot lib, distinguishing two classes of data points.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Fig2_HTML.png)

A scatter plot with two distinct clusters of points forming two concentric circles.

Fig. 11.2

Concentric circles data

Let us divide the data into train and test set.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figb_HTML.png)

A snippet of Python code for splitting datasets into training and testing sets using the train underscore test underscore split function.

The fundamental data structure in Keras is the model, which serves as a means to organize layers. The primary model type is the Sequential model, representing a linear stack of layers.

Creating a MLP with two hidden layers is as straightforward as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figc_HTML.png)

A screenshot of Python code using the keras library to create a sequential model with three dense layers.

Here is a breakdown of the code:

*   The first line initializes the Sequential model.

*   The second line defines the first hidden layer with 64 units. Since this is the initial layer, we specify the number of input features (input_dim=2) for our data, and we use the ReLU activation function.

*   Next, we add a second hidden layer with 64 units, also using the ReLU activation function.

*   Finally, we add the output layer with 1 unit, employing the sigmoid activation function. In this problem, the sigmoid function is suitable as it allows us to output values in the range [0, 1], making it suitable for binary classification tasks.

To obtain a quick overview of our model’s architecture we can call model.summary(). This function displays useful information about the layers, their types, output shapes, and the number of parameters.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figd_HTML.png)

A Python code reads as follows. In left square bracket 4 right square bracket colon model dot summary left parenthesis right parenthesis.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Fig3_HTML.png)

A table of the architecture and parameters of a neural network model named Sequential 2 lists the output shape, and param hashtag values for 3 dense layers 6, 7, and 8\. The values of the total parameters, trainable parameters, and non-trainable parameters are 4417, 4417, and 0 respectively.

Fig. 11.3

Model summary from the previous code

As we can see in Fig. [11.3](#431834_2_En_11_Chapter.xhtml_Fig3), the first hidden layer consists of 192 parameters, while the second layer contains 4,160 parameters. These parameter counts are calculated as follows: for the first hidden layer, there are 2 ![$$\times $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq14.png) 64 connection weights plus an additional 64 biases, and for the second hidden layer, there are 64 ![$$\times $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq15.png) 64 connections plus an additional 64 biases

Once the model looks good for you, configure its learning process .compile() method as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Fige_HTML.png)

A snippet of Python code that compiles a model with binary cross-entropy loss, Adam optimizer, and accuracy metrics.

If you need to, you can further configure your optimizer as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figf_HTML.png)

A snippet of Python code importing Adam optimizer from Tensor Flow and compiling a model with binary cross-entropy loss, Adam optimizer with a learning rate of 0.01, and accuracy as the metric.

With your model compiled, we can now proceed to train it on your data in batches as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figg_HTML.png)

A snippet of Python code features the use of the fit method on a model with training data and parameters.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figh_HTML.png)

A code output displays the progress of training epochs from 1 to 5 with corresponding loss and accuracy values.

We can evaluate the model’s performance on the test set using the following code:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figi_HTML.png)

A code reads as follows. In left square bracket 8 right square bracket colon loss underscore and underscore metrics equals model dot evaluate left parenthesis x underscore test, y underscore test right parenthesis.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figj_HTML.png)

An output of a code reads as follows. Out left bracket 8 right bracket 11 by 11 left square bracket 17 equals sign right square bracket minus 0 s 556 us by step minus loss colon 0.3249 minus accuracy colon 1.0000.

As we can see, we have obtained a 100% accuracy on the test set.

Additionally, we can obtain predictions and probability scores for the new data using the following code:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figk_HTML.png)

A snippet of Python code that imports numpy, predicts probabilities from a model, rounds them to get the predicted class, and prints the predicted class and probability for five instances.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figl_HTML.png)

A code output displays 5 predicted class results with their respective probabilities.

## 11.6 Practical Case: Building an Image Classifier

In this practical case we will work with a synthetic dataset called Medmnist, which can be accessed at [https://​medmnist.​com](https://medmnist.com). This dataset is a comprehensive collection of standardized biomedical images, resembling the original MNIST dataset, and comprises 12 datasets of 2D images and 6 datasets of 3D images. All the images in this dataset have been pre-processed to dimensions 28 ![$$\times $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq16.png) 28 (for 2D images) or 28 ![$$\times $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq17.png) 28 ![$$\times $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq18.png) 28 (for 3D images) and come with corresponding classification labels. This design ensures that users do not require any prior background knowledge. Specifically, we will focus on the ‘BloodMNIST’ dataset.

To install this dataset, we can easily execute the following command:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figm_HTML.png)

A code reads as follows. In left square bracket 10 right square bracket colon p i p install med m nist.

We can import and load the dataset as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Fign_HTML.png)

A snippet of Python code imports the Blood M N I S T dataset and assigns it to a variable named dataset.

We can print some information from the dataset such as the description or the class names as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figo_HTML.png)

A code reads as follows. In left square bracket 12 right square bracket colon dataset dot info.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figp_HTML.png)

A screenshot of Python code output displays metadata for a dataset named Blood M N I S T containing images of individual normal cells, with details on the dataset's description, task, labels, number of samples in training, validation and test sets, and license.

We load the dataset and the corresponding training, validation and test set as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figq_HTML.png)

A Python code for loading a dataset using numpy and o s libraries, and splitting it into training, validation, and test sets.

After loading the data, we can check some information about the dataset, such as the number of training examples and the dimensions of each sample as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figr_HTML.png)

A Python code snippet for the retrieval of dimensions from a dataset and printing statements for displaying the number of training examples, sample size, and total test examples.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figs_HTML.png)

A code output reads as follows. Out left square bracket 14 right square bracket colon. There are 11959 training examples. Each sample has a size of 28 by 28 pixels.

Following this, we can proceed to determine the number of unique classes in the dataset as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figt_HTML.png)

A code reads as follows. In left square bracket 15 right square bracket colon num underscore classes equals n p dot unique left parenthesis y underscore train right parenthesis dot shape left square bracket 0 right square bracket.

To ensure proper data handling, we also normalize the data as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figu_HTML.png)

A Python code snippet demonstrates the conversion of dataset variables to float 32 data types and the normalization of pixel values to a range of 0 to 1 for training, validation, and test datasets.

With these steps, the data is correctly loaded, prepared, and ready for further processing. To visualize some samples, we can use the following code (Fig. [11.4](#431834_2_En_11_Chapter.xhtml_Fig4)):![](images/431834_2_En_11_Chapter/431834_2_En_11_Figv_HTML.png)

A Python code snippet to display a grid of images from the training dataset. Each subplot features an image represented by its pixel values, with corresponding labels. The images are featured using the binary map.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Fig4_HTML.png)

A set of 24 microscopic images of the six different blood cell types. Platelet, i g, neutrophil, erythroblast, monocyte, and eosinophil.

Fig. 11.4

24 random images from bloodMNIST dataset

We are now ready to create our first model. Let us create a simple MLP model. In the following example, we create a MLP model with two hidden layers with 256 neurons each and one output layer with as many neurons as the number of different categories in the dataset.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figw_HTML.png)

A Python code snippet defines a neural network model using the Keras library. The model consists of flattened, dense, and activation layers, forming a sequential structure. The input shape, number of neurons, activation functions, batch size, and epochs are specified.

We can check the model summary to see its architecture and the number of parameters as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figx_HTML.png)

A code reads as follows. In left square bracket 20 right square bracket colon model dot summary left parenthesis right parenthesis.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figy_HTML.png)

A code output of model summary displaying the architecture of a sequential neural network. The model comprises flattened, dense layers with corresponding output shapes and trainable parameters. The total and trainable parameters are provided along with their respective sizes.

As we can observe, the created models have 75,960 parameters that require optimization. This is a substantial number. To optimize all these parameters, we must define both the loss function and the optimization method as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figz_HTML.png)

A Python code snippet for the compilation of a neural network model using the sparse categorical cross entropy loss function and the Adam optimizer. The model performance metric is set to accuracy.

Now, we are ready to train it as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figaa_HTML.png)

A Python code snippet to train a neural network model using the fit method. It utilizes the training dataset X train and Y train with specified batch size and the number of epochs. The validation data X val and Y val are provided for evaluating the model's performance during training.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figab_HTML.png)

A coded output displays the training progress of a neural network model over multiple epochs. Each epoch shows the loss and accuracy metrics for both training and validation datasets. The loss indicates the error value, while accuracy signifies the model's predictive performance.

When plotting the learning curves as it is done in the next cell, we can see (Fig. [11.5](#431834_2_En_11_Chapter.xhtml_Fig5)) that after 20 epochs training and validation are still improving without any overfitting signal.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figac_HTML.png)

A Python code defines a function to plot model training histories. The function takes a list of tuples containing model histories and their names. It creates a 1 times 2 grid of subplots showing accuracy and loss trends across epochs for both training and validation datasets.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Fig5_HTML.png)

Two-line graphs titled Model Accuracy and Model Loss. The lines in graphs A and B slope upwards from the bottom left to the top right and slope downwards from the top left to the bottom right, respectively.

Fig. 11.5

Learning curves for the MLP model

Finally, we evaluate the model on the test set in the next cell, and as we can see the obtained results are similar to the validation set.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figad_HTML.png)

A Python code snippet evaluates a trained neural network model on the test dataset X underscore test and Y underscore test. The evaluation results, including test loss and test accuracy, are printed.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figae_HTML.png)

A coded output displays the test loss and test accuracy values obtained from evaluating a trained neural network model on the test dataset. The test loss is 0.6412, and the test accuracy is 0.7673.

## 11.7 Convolutional Neural Networks

While MLPs are powerful neural network models, they have limitations when it comes to processing raw image data. MLPs are structured in layers, with each neuron in a layer receiving input from all neurons in the previous layer. This design is suitable for certain problems, particularly those with a fixed number of relatively unstructured parameters.

However, let’s consider what happens when we feed raw image data, such as a 200 ![$$\times $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq19.png) 200 pixel image, into an MLP with 1024 neurons: the first hidden layer alone would require more than 40 million parameters.

The situation quickly becomes unmanageable as image sizes grow, way before reaching the sizes typically encountered in practical real-world applications that people usually deal with.

A common solution is to downsample the images to a size that can be effectively processed using MLPs. However, if we directly downsample the image, we potentially lose a wealth of information; it would be great if we would somehow be able to still do some useful (without causing an explosion in parameter count) processing of the image, prior to performing the downsampling.

It turns out that there is a very efficient way of pulling this off, and it makes advantage of the structure of the information encoded within an image—it is assumed that pixels that are spatially closer together will “cooperate” on forming a particular feature of interest much more than ones on opposite corners of the image. Also, if a particular (smaller) feature is found to be of great importance when defining an image’s label, it will be equally important if this feature was found anywhere within the image, regardless of location.

Given a two-dimensional image, *I*, and a small matrix (known as a convolution kernel), *K* of size ![$$h \times w$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq20.png), which we assume encodes a way of extracting an interesting image feature, we compute the convolved image, ![$$I \otimes K$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq21.png), by overlaying the kernel on top of the image in all possible positions, and recording the sum of element-wise products between the image and the kernel, as defined in the next equation:![$$ output(x,y) = (I \otimes K)(x,y) = \sum _{m=0}^{M-1} \sum _{n=1}^{N-1} K(m,n) I(x-n, y-m) $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_Equ5.png)The convolution operator forms the fundamental basis of the convolutional layer of a CNN. The layer is completely specified by a certain number of kernels, *K*, and it operates by computing the convolution of the output images of a previous layer with each of those kernels, afterwards adding the biases (one per each output image). Finally, an activation function, ![$$\sigma $$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq22.png), may be applied to all of the pixels of the output images.

Typically, the input to a convolutional layer will have *d* channels (e.g., red/green/blue in the input layer), in which case the kernels are extended to have this number of channels as well.

Note that, since all we are doing here is addition and scaling of the input pixels, the kernels may be learned from a given training dataset via gradient descent, exactly as the weights of a MLP. In fact, a MLP is perfectly capable of replicating a convolutional layer, but it would require a lot more training time (and data) to learn to approximate that mode of operation.

### 11.7.1 Building Blocks of a CNN

Now, let’s explore the main components that make up a CNN:

*   **Input Layer**: Although CNNs are versatile and not limited to images, they are commonly used for image data, which is typically represented as ![$$h \times w \times d$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq23.png) (*h* = Height, *w* = Width, *d* = Channels). Input layer is the first layer that receives the input data.

*   **Convolutional Layer**: This is the heart of a CNN and often represents multiple layers in the network. These are the layers that will perform most of the architecture’s computational work.

*   **Sub-sampling or Pooling Layer**: This layer serves a dual purpose. First, it creates a smoother representation, reducing sensitivity to noise and variations in the data. Second, it reduces the size of the representation, which lowers the number of parameters and system complexity, helping to prevent overfitting. Sub-sampling typically involves resizing the input to a smaller output size, controlled by the stride parameter. A common approach is to use max-pooling with a filter size of ![$$2 \times 2$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq24.png) (or ![$$4 \times 4$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq25.png)) and a stride of two pixels.

## 11.8 Practical Case: Improving Our Image Classifier

We first import the required packages:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figaf_HTML.png)

A code reads as follows. In left square bracket 25 right square bracket colon from tensor flow dot keras dot layers import con v 2 D, Max Pooling 2 D.

Now, let us take a look at a simple CNN to tackle our problem as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figag_HTML.png)

A Python code defines a C N N model using the Keras Sequential A P I. The model consists of convolutional and max pooling layers followed by flattening and dense layers. The convolutional layers utilize the R e L U activation function, and the dense layer uses the softmax activation function.

The network is composed of the following blocks:

*   **First Convolutional Layer:** This initial layer consists of 32 filters, each with dimensions of ![$$3\times 3$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq26.png), and employs the ReLU activation function. Since it serves as the starting point in our network, we specify the dimensions of our input images. Consequently, the output shape of this layer consists of 32 new images, each with dimensions of ![$$26 \times 26$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq27.png). This output size is derived from our input images, which are of size ![$$28 \times 28 \times 3$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq28.png), accounting for the three color channels (*r*, *g*, *b*). Notably, the filters in this layer are sized at ![$$3 \times 3 \times 3$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq29.png) to match the input data’s three channels (*r*, *g*, *b*).

*   **Pooling Layer:** Following the convolutional layer, there is a pooling layer with a pool size of 2, resulting in a halving of the input’s dimensions. Therefore, the output shape becomes ![$$13 \times 13 \times 32$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq30.png).

*   **Second Convolutional Layer:** This layer features 16 filters, each with dimensions of ![$$3 \times 3 \times 32$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq31.png). Consequently, the output shape is ![$$11 \times 11 \times 16$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq32.png).

*   **Output Layer:** Finally, we have the output layer, which is a dense layer comprising 8 neurons, matching the number of categories in our problem. Note that we previously flattened the input data since the dense layer requires a 1D array.

As we can see with the model.summary() the number of parameters has been substantially reduced with respect to MLP.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figah_HTML.png)

A code reads as follows. In left square bracket 27 right square bracket colon model dot summary left parenthesis right parenthesis.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figai_HTML.png)

An output of a model summary displays the architecture of a C N N model. The model comprises convolutional and max pooling layers with corresponding output shapes and trainable parameters. The total and trainable parameters are provided along with their respective sizes.

Next, we compile the model as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figaj_HTML.png)

A Python code snippet compiles a C N N model using the sparse categorical cross-entropy loss function, Adam optimizer, and accuracy metric for evaluation during training.

We need to reshape the training and test data into an image shape as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figak_HTML.png)

A Python code reshapes the training and test datasets X underscore train and X underscore test to match the specified dimensions of several samples' height, width, and channels.

Now, once the data is prepared, we can fit the model as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figal_HTML.png)

A Python code snippet to train a C N N model using the fit method. The training dataset X underscore train and y underscore train is utilized with a specified batch size and number of epochs. The test dataset X underscore test and y underscore test is provided for validation.

In the next cell we plot the learning curves to compare the performance of MLP versus CNN. In Fig. [11.6](#431834_2_En_11_Chapter.xhtml_Fig6) we can observe that CNN clearly outperforms MLP.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figam_HTML.png)

A Python code calls a function to plot the training histories of two models M L P and C N N. The training histories for both models are provided as input to the function.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Fig6_HTML.png)

Two-line graphs titled Model Accuracy and Model Loss. The lines in Graph A slope upwards from the bottom left to the top right and in Graph B, they slope downwards from the top left to the bottom right, respectively.

Fig. 11.6

Learning curves for the MLP and CNN model

We evaluate the test set as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figan_HTML.png)

A Python code snippet evaluates a trained model on the test dataset X underscore test and y underscore test. The evaluation results, including the test loss and test accuracy, are printed.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figao_HTML.png)

An output displays the test loss and test accuracy values obtained from evaluating a trained model on the test dataset. The test loss is 0.4136, and the test accuracy is 0.8518.

As we can see, the CNN model has substantially outperformed the MLP, achieving an accuracy of 85% compared to the MLP’s 75%.

At this point, you might wonder if we can further improve the accuracy of our CNN model. The answer is clear: yes, we can create a more complex model, either deeper or with more neurons per layer, to enhance the performance. So, let’s try a deeper model created as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figap_HTML.png)

A Python code defines a C N N model using the Keras Sequential A P I. The model consists of multiple convolutional layers with R e L U activation, interspersed with max-pooling layers for downsampling. It concludes with flattened and dense layers, with Re L U and softmax activations, respectively.

We compile the model as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figaq_HTML.png)

A Python code snippet compiles a C N N model using the sparse categorical cross-entropy loss function, Adam optimizer, and accuracy metric for evaluation during training.

We fit the model:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figar_HTML.png)

A Python code snippet to train a deep C N N model using the fit method. The training dataset X underscore train and y underscore train is utilized with a specified batch size and number of epochs. The test dataset X underscore test and y underscore test is provided for validation.

And we evaluate it on the test set as follows:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figas_HTML.png)

A Python code snippet evaluates a trained deep C N N model on the test dataset X underscore test and y underscore test. The evaluation results, including the test loss and test accuracy, are printed.

![](images/431834_2_En_11_Chapter/431834_2_En_11_Figat_HTML.png)

An output displays the test loss and test accuracy values obtained from evaluating a trained deep C N N model on the test dataset. The test loss is 0.3014, and the test accuracy is 0.8974.

This deeper model has reached 89% accuracy. Well done!

But what is the limit? How deep can be the model? Unfortunately, there is no general answer to that question; it depends on the complexity of your problem and the size of your dataset.

One thing is clear: as a model’s complexity increases, characterized by a higher number of trainable parameters, it gains the ability to handle intricate data. However, increasing the complexity or depth of the network introduces other challenges, such as the risk of overfitting, especially when dealing with limited data or the vanishing gradients problem, which can complicate the training process, not to mention the extended time required for training.

### 11.8.1 Avoiding Overfitting

With millions of parameters, neural networks have the capability to fit almost any dataset perfectly. Nevertheless, this adaptability carries the potential for overfitting, a situation in which the model memorizes the training data rather than generalizing from it. To mitigate overfitting, several widely adopted techniques can be employed: regularization, dropout and data augmentation.

#### 11.8.1.1 ![$$L_1$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq33.png) and ![$$L_2$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq34.png) Regularization

As introduced in Chap. [5](#431834_2_En_5_Chapter.xhtml), regularization is a key approach to preventing overfitting and can also be applied in neural networks. Below, we can see how to apply ![$$L_2$$](images/431834_2_En_11_Chapter/431834_2_En_11_Chapter_TeX_IEq35.png) regularization to a Keras layer:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figau_HTML.png)

A Python code imports a regularizer module from Keras and defines a dense layer with Re L U activation function and L 2 regularization with a regularization parameter of 0.01.

Although regularizers can be applied in any layers, they are not usually used in convolution layers because convolutional layers inherently possess a built-in form of regularization through their architecture. Convolutional layers apply a local receptive field over the input data, which forces weight sharing among neurons. This weight sharing reduces the risk of overfitting by limiting the number of independent parameters in the network and thus making explicit regularization techniques less necessary.

#### 11.8.1.2 Dropout

Dropout is another effective technique for regularizing neural networks. During training, some neurons in a layer are randomly deactivated or “dropped out” at each iteration. This introduces an element of randomness and prevents any single neuron from becoming overly reliant on specific neurons in the preceding layer. Dropout promotes a more robust and generalizable model.

Below we can see how dropout can be used in keras:![](images/431834_2_En_11_Chapter/431834_2_En_11_Figav_HTML.png)

A Python code defines a C N N model using the Keras Sequential A P I. The model includes convolutional layers with Re L U activation, dropout layers for regularization, and dense layers with Re L U activation for classification.

#### 11.8.1.3 Data Augmentation

Another way to prevent overfitting is by means of data augmentation. Data augmentation increases the size of the training dataset by applying various transformations to the existing images. These transformations include:

*   Rotation: Rotating the image by a certain angle, which can help the model become more invariant to the orientation of objects.

*   Width and height shifts: Shifting the image horizontally or vertically, simulating variations in object positioning within the frame.

*   Shear: Distorting the image by shifting one part of the image relative to the other along a given axis. This can simulate the effect of tilting or slanting an object.

*   Zoom: Zooming in or out of the image, changing the scale and perspective.

*   Horizontal flip: Flipping the image horizontally, which is useful for tasks where left-to-right orientation does not matter.

By applying these transformations randomly to the training images, we effectively create new training examples, each slightly different from the original. This helps the model generalize better because it learns to recognize objects under various conditions and viewpoints.

In the next code, the ImageDataGenerator from TensorFlow/Keras is used to automate the process of data augmentation. It takes care of applying these transformations to the training images on-the-fly as the model is trained, effectively expanding the training dataset and enhancing the model’s ability to generalize to unseen data.![](images/431834_2_En_11_Chapter/431834_2_En_11_Figaw_HTML.png)

A Python code utilizes the Tensor Flow Keras library for image data augmentation and C N N model training. The model has convolutional and dense layers with Re L U activation and dropout. The model is compiled with a cross-entropy loss function, Adam optimizer, and accuracy metric.

## 11.9 Conclusions

In this chapter we have introduced the main concepts of neural networks and deep learning. We have implemented the classical Multilayer Perceptron model and the Convolution Neural Networks model with Keras on the top of TensorFlow. We have shown how to construct an image classification model, bridging theory with hands-on experience. Furthermore, to ensure effective model training and prevent overfitting, we have introduced various techniques, such as regularization, dropout and data augmentation.

Acknowledgements

This chapter was co-written by Jordi Vitrià and Santi Seguí.

Footnotes[1](#431834_2_En_11_Chapter.xhtml_Fn1_source)[2](#431834_2_En_11_Chapter.xhtml_Fn2_source)[3](#431834_2_En_11_Chapter.xhtml_Fn3_source)[4](#431834_2_En_11_Chapter.xhtml_Fn4_source)[5](#431834_2_En_11_Chapter.xhtml_Fn5_source)[6](#431834_2_En_11_Chapter.xhtml_Fn6_source)[7](#431834_2_En_11_Chapter.xhtml_Fn7_source)© Springer Nature Switzerland AG 2024L. Igual, S. SeguíIntroduction to Data ScienceUndergraduate Topics in Computer Science[https://doi.org/10.1007/978-3-031-48956-3_12](https://doi.org/10.1007/978-3-031-48956-3_12)

# 12. Responsible Data Science

Laura Igual^([1](#431834_2_En_12_Chapter.xhtml_Aff20) [ ](#431834_2_En_12_Chapter.xhtml_ContactOfAuthor3)) and Santi Seguí^([2](#431834_2_En_12_Chapter.xhtml_Aff21) [ ](#431834_2_En_12_Chapter.xhtml_ContactOfAuthor4))(1)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, Spain(2)Departament de Matemàtiques i Informàtica, Universitat de Barcelona, Barcelona, SpainLaura Igual (Corresponding author)Email: [ligual@ub.edu](mailto:ligual@ub.edu)Santi SeguíEmail: [santi.segui@ub.edu](mailto:santi.segui@ub.edu)KeywordsTransparencyAccountabilityFairnessReliability

## 12.1 Data Science and Social Responsibility

The field of data science carries significant social responsibility due to its growing impact on individuals, communities, and society as a whole [[1](#431834_2_En_12_Chapter.xhtml_CR1)]. As data scientists, we must recognize and embrace the significant social responsibility that comes with our work. This responsibility extends beyond technical expertise and requires us to consider the ethical, moral, and societal implications of our actions. By understanding and addressing these responsibilities, we can ensure that data science is used in a way that benefits society and respects individual rights.

Data science has the potential to profoundly impact individuals by influencing their privacy, autonomy, and well-being. As data scientists, we must prioritize the protection of personal data and respect individual privacy rights. We should handle data ethically, ensuring that informed consent is obtained, and implementing robust security measures to prevent unauthorized access or misuse of personal information. By upholding these principles, we can help build trust between individuals and the data-driven systems that affect their lives.

Data science has also the power to shape communities and their interactions. It is crucial to acknowledge the potential for bias and discrimination in data analysis and decision-making processes. We must actively work to identify and mitigate bias in data sources, algorithms, and models, ensuring fairness and equity. By embracing transparency and explaining the rationale behind our data-driven systems, we can foster understanding, inclusion, and trust within communities.

Last but not least, data science has far-reaching implications for society as a whole. It can influence critical areas such as healthcare, education, criminal justice, and public policy. As data scientists, we must consider the broader social impact of our work. Conducting social impact assessments helps us understand the potential benefits and harms our data-driven systems may have on different segments of society. By actively engaging with experts from diverse backgrounds and collaborating across disciplines, we can address societal concerns, mitigate negative consequences, and amplify the positive impact of data science on society.

All these concerns can be grouped in a novel area that is called “data ethics” [[2](#431834_2_En_12_Chapter.xhtml_CR2)].

## 12.2 What Does Data Have to Do with Ethics?

“Data ethics” refers to the ethical considerations and principles that guide the responsible and ethical use of data. It encompasses the moral and societal implications of collecting, storing, analyzing, and sharing data, as well as the impact of data-driven decisions and technologies on individuals, communities, and society as a whole.

The convergence of data analytics, a data-saturated environment, and inadequate regulations has given rise to a complex ethical landscape in data practice. It has become clear that ethical insights and guidelines need to be adaptable and contextual [[3](#431834_2_En_12_Chapter.xhtml_CR3)]. Different sectors, such as industry, academia, and government, operate under distinct circumstances and face unique ethical challenges. Ethics in data practice should consider the specific needs, values, and legal requirements of each context.

In a commercial setting, data ethics must address concerns such as consumer privacy, consent, and responsible data handling practices. Ethical guidelines should encourage transparency, accountability, and fair treatment of customers and employees. Striking a balance between profit-driven objectives and ethical considerations is crucial.

Ethical challenges in academic data practice encompass issues like research integrity, informed consent, and data sharing. Ethical guidelines should emphasize the responsible use of data, protection of research participants’ rights, and rigorous data management practices. Promoting open science and fostering collaboration while respecting privacy and confidentiality are essential.

Ethical challenges in government data practice encompass issues of data security, surveillance, and transparency. Ethical guidelines should focus on protecting citizens’ rights, ensuring data privacy and security, and promoting transparency in data collection and use. Responsible governance, fairness, and accountability are critical in this context.

## 12.3 Responsible Data Science

While ongoing debates and evolving perspectives exist regarding the constituents of a comprehensive responsible data science standard [[4](#431834_2_En_12_Chapter.xhtml_CR4)], the following can be widely acknowledged as crucial elements:

1.  1.

    **Principles**: A set of core principles (lines you will never cross) that data-based systems and products should follow.

2.  2.

    **Governance:** Establishing a governance structure to oversee the development, deployment, and use of data-based systems and products.

3.  3.

    **Transparency:** Ensuring that the data-based system’s decisions and processes are explainable and understandable.

4.  4.

    **Fairness:** Ensuring that data-based systems and products are fair and unbiased in their decision-making.

5.  5.

    **Privacy:** Ensuring that data-based systems and products are compliant with privacy regulations and respects user data privacy.

6.  6.

    **Security:** Ensuring that the data-based systems and products are secure and protected from malicious actors.

7.  7.

    **Robustness and reliability:** Confirming that data-based systems have the ability to learn from humans and other systems and produce consistent and reliable outputs.

8.  8.

    **Lawfulness, accountability and auditability**: Putting an organizational structure and policies in place that can help clearly determine who is responsible for the output of data-based system decisions. Documenting decisions made by these systems and allowing for an audit trail.

The responsibilities associated with responsible data science include various aspects, some of which require management involvement, infrastructure design, and compliance considerations. However, there are specific responsibilities that lie within the realm of data science practitioners. In the following sections, we will review these technically-oriented responsibilities and their implications.

### 12.3.1 Transparency

Transparency refers to the degree to which the inner workings, decision-making processes, and underlying algorithms of a data science system are open, understandable, and explainable to users, developers, and other affected stakeholders. Here are some transparency questions that data scientists must address: What are the factors and values that influence the decisions made by algorithms? Can we understand the reasoning behind each decision? Can we assure that all relevant knowledge (and nothing else) is reflected in the model?

Transparency is crucial for building trust, ensuring accountability, and facilitating ethical and responsible use of these technologies [[5](#431834_2_En_12_Chapter.xhtml_CR5)].

Transparency can manifest in various ways:

1.  1.

    **Explainability** [[6](#431834_2_En_12_Chapter.xhtml_CR6)]: Data-based systems should be designed to provide explanations or justifications for their decisions and outputs. This involves making the reasoning and factors that contribute to a particular outcome understandable to users and stakeholders. Explainability helps users understand how and why the system reached a specific conclusion, increasing trust and facilitating effective decision-making.

2.  2.

    **Algorithmic transparency** [[7](#431834_2_En_12_Chapter.xhtml_CR7)]: The transparency of algorithms used within data-based systems is important. This includes providing details about the algorithms, models, and techniques employed, as well as the data used for training and decision-making. Transparent algorithms enable users and developers to assess potential biases, understand limitations, and identify any unfair or discriminatory behaviors.

3.  3.

    **Data transparency** [[8](#431834_2_En_12_Chapter.xhtml_CR8)]: Transparency in data usage includes providing information about the data sources, collection methods, data quality, and potential biases present in the dataset. This enables stakeholders to evaluate the reliability, representativeness, and potential impact of the data on the system’s outputs.

#### 12.3.1.1 Explainability

Explainability is the ability to express why a data-based system has arrived at a particular decision, recommendation or prediction. To develop this capability it is necessary to understand how the model works and the types of data used to train it. We can get “explanations” from data-based systems by following different strategies:

1.  1.

    **By using interpretable models** [[9](#431834_2_En_12_Chapter.xhtml_CR9)]: Data-based systems that prioritize explainability often employ interpretable models. These models are designed to provide clear and understandable representations of how data inputs are processed and transformed into outputs. Examples of interpretable models include decision trees, linear models, and rule-based systems.

2.  2.

    **By computing feature importance** [[10](#431834_2_En_12_Chapter.xhtml_CR10)]: In this case explainability involves identifying and quantifying the importance of features or inputs that contributed to the data-based system’s decision. By understanding which features were influential in the decision-making process, users and stakeholders can gain insights into the system’s reasoning and understand the underlying factors driving the outcome.

3.  3.

    **By using Post-hoc explainability techniques** [[11](#431834_2_En_12_Chapter.xhtml_CR11), [12](#431834_2_En_12_Chapter.xhtml_CR12)]: Some data-based systems employ post-hoc explainability techniques, which provide explanations after the decision or output has been generated. Post-hoc explanations use methods such as feature importance analysis, sensitivity analysis, or surrogate models to retrospectively explain the data-based system’s behavior.

4.  4.

    **By using visualization techniques**: Explainability can be enhanced through the use of visualizations. Visual representations, such as heat maps, saliency maps, or concept activation maps, can help users and stakeholders visually understand which parts of the input or model contributed the most to the decision.

5.  5.

    **By allowing user interaction**: Explainability can be further improved by allowing users to interact with the data-based system’s explanations. This may involve providing users with the ability to explore alternative scenarios, modify input features, or test different conditions to observe how they affect the system’s decision.

The “explanation” concept is somewhat ambiguous, and can mean different things to different people in different contexts [[13](#431834_2_En_12_Chapter.xhtml_CR13)].

First, explainability can be provided through local and global explanations. Local explanations focus on explaining the decision or output for a specific instance or input. This can involve highlighting the relevant features and explaining how they influenced the decision. Global explanations provide a more general overview of how the data-based system behaves and the patterns it has learned across different instances.

Second, different stakeholders require different kinds of explanations: For a developer, to understand how their system is working, aiming to debug or improve it: to see what is working well or badly, and get a sense for why; for a customer/user, to provide a sense for what the system is doing and why, to enable prediction of what it might do in unforeseen circumstances and build a sense of trust in the technology; for society broadly to understand and become comfortable with the strengths and limitations of the system, overcoming a reasonable fear of the unknown; for a user to understand why one particular prediction or decision was reached, to allow a check that the system worked appropriately and to enable meaningful challenge (e.g. credit approval or criminal sentencing).

Getting algorithms to provide us with explanations about how a particular decision was made allows us to keep ‘meaningful human control’ over the decision. A principle of explicability, then, is an ethical principle that should help bring us closer to acceptable uses of algorithms.

#### 12.3.1.2 Algorithmic and Data Transparency

Algorithmic transparency refers to the visibility and understanding of the algorithms used within data-based systems. Data transparency involves providing clear and comprehensive information about the data used in the systems, including its sources, collection methods, characteristics, and potential biases.

The data science community has developed effective mechanisms for sharing this information, such as **Data Cards** and **Model Cards** for Model Reporting.

Data Cards [[8](#431834_2_En_12_Chapter.xhtml_CR8)] provide information about the dataset used in a data science project. They typically include details such as data source (origin of the data, including its collection methods and any relevant data providers), data description (a description of the dataset, including its scope, size, and format), data pre-processing (details about any pre-processing steps applied to the data, such as data cleaning, normalization, or feature engineering), data quality (information regarding data quality, including any known limitations, biases, or missing data), privacy and security (considerations related to data privacy, anonymization, and security measures implemented to protect sensitive information), and licensing and usage restrictions.

Model Cards [[14](#431834_2_En_12_Chapter.xhtml_CR14)] are documentation frameworks that provide insights into the models used in data science projects. They typically contain details such as model architecture (information about the structure and components of the model, including the types of layers or algorithms employed), training data (description of the dataset used for training the model, including its characteristics, size, and potential biases), model performance (metrics and evaluation results indicating how well the model performs on various tasks or benchmarks), intended use and limitations (an explanation of the intended use cases for the model, as well as any known limitations, constraints, or edge cases where the model might not perform well), ethical considerations (a discussion of potential ethical implications associated with the model, including considerations related to fairness, bias, and potential societal impact), and documentation updates (information on when the model documentation was last updated, indicating the currency of the information provided).

### 12.3.2 Fairness

Fairness in data science refers to the goal of ensuring that data-based systems and algorithms treat all individuals fairly and without bias or discrimination [[15](#431834_2_En_12_Chapter.xhtml_CR15)]. Addressing fairness is crucial to building trust in data-based systems, promoting social justice, and avoiding reinforcing existing biases or discrimination. It requires a multidisciplinary approach, involving ethics, law, computer science, and social sciences to develop robust techniques and guidelines for creating fair and unbiased data-based systems.

Algorithm fairness is a domain of research focused on comprehending and rectifying undesired biases in data and algorithms. Its objectives encompass three areas: Investigating the origins of bias in data and algorithms, establishing and employing metrics to assess fairness, and advancing methodologies for data collection and modeling that aim to mitigate unfairness.

There are several causes of bias in data and algorithms that can contribute to unfair or discriminatory outcomes. These are called bad biases, biases that are problematic from an ethical point of view because they configure the distribution of goods, services, risks, and opportunities, or even access to information in ways that are problematic. Other kinds of biases can be good or necessary to learn.

Bad bias causes include:

1.  1.

    **Structural bias** [[16](#431834_2_En_12_Chapter.xhtml_CR16)]: Structural bias refers to biases that are ingrained within the underlying systems, processes, or institutions, leading to unequal treatment or outcomes for certain groups of people. It is often rooted in societal, economic, or historical factors and can manifest in various domains, including education, employment, criminal justice, healthcare, and more. Structural bias produces implicitly biased datasets.

2.  2.

    **Biased Data Collection**: Bias can be introduced during the data collection process. If the data collection methods are flawed or biased, the collected data may not be representative of the entire population, leading to skewed or incomplete information. More specifically, if the dataset lacks diversity and does not adequately represent various demographic groups, it can lead to biased outcomes. Under representation of certain groups can result in inaccurate or unfair predictions or decisions for those groups. Human biases can inadvertently influence the data collection process, data labeling, or algorithmic decision-making. These biases can arise from cultural, societal, or individual preconceptions and prejudices.

3.  3.

    **Measurement Bias**: Bias can be introduced during the measurement or recording of data. This can happen due to the choice of measurements we decide to use and also to systematic errors, inaccuracies, or inconsistencies in data measurement techniques, instruments, or recording processes.

We can distinguish between two approaches to formalizing fairness: individual fairness definitions are based on the premise that similar entities should be treated similarly, and group fairness definitions are based on the definition of group entities and ask that all groups are treated similarly. To operationalize both approaches to fairness, we need to define similarity for the input and the output of an algorithm.

One way of formulating **individual fairness** is a distance-based one. Given a distance measure between two entities and a distance measure between the outputs of an algorithm, we would like the distance between the output of the algorithm for two entities to be small, when the entities are similar. Another form of individual fairness is counterfactual fairness. An output is fair toward an entity if it is the same in both the actual world and a counterfactual world where the entity belonged to a different group: “Given that Alice did not get promoted in her job, and given that she is a woman, and given everything else we can observe about her circumstances and performance, what is the probability of her getting a promotion if she was a man instead?” Causal inference is used to formalize this notion of fairness.

To formulate **group fairness** let us assume two groups, namely the protected group ![$$G^+$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq1.png) (defined by a protected attribute such as *women*) and the non-protected (or privileged) group ![$$G^-$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq2.png) (defined by a non protected attribute such as *men*) and a binary classifier.

We will start by presenting **statistical approaches** to fairness, commonly used in classification. Assume that *Y* is the actual and ![$$\hat{Y}$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq3.png) the predicted output of the binary classifier, that is, *Y* is the “ground truth”, and ![$$\hat{Y}$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq4.png) the output of the algorithm. Let 1 be the positive class that leads to a favorable decision, e.g., someone getting a loan, or being admitted at a competitive school, and *S* be the predicted probability for a certain classification.

Statistical approaches to group fairness can be distinguished as:

1.  1.

    **Base rates approaches** [[17](#431834_2_En_12_Chapter.xhtml_CR17)]: that use only the output ![$$\hat{Y}$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq5.png) of the algorithm. For example, when the probabilities of a favorable outcome are equal for the two groups, we have a special type of fairness termed demographic, or statistical parity: ![$$P(\hat{Y} = 1|X\in G^+) \sim P(\hat{Y} = 1|X\in G^-)$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq6.png). In a more general setting we can define demographic parity in terms of statistical independence: the protected attribute must be statistically independent of the outcome.

2.  2.

    **Accuracy-based approaches** [[15](#431834_2_En_12_Chapter.xhtml_CR15)]: that use both the output ![$$\hat{Y}$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq7.png) of the algorithm and the ground truth *Y*. Accuracy-based fairness warrants that various types of classification errors (e.g., true positives, false positives) are equal across groups. The case in which we ask that ![$$P(\hat{Y} = 1 | Y=1, X \in G^+) = P(\hat{Y} = 1 | Y=1, X \in G^-)$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq8.png), (same True Positive Rate) is called equal opportunity. Depending on the type of classification errors considered, the achieved type of fairness takes different names. In the general case, this method can be called separation: *Y* must be independent of the protected characteristic, conditional on ![$$\hat{Y}$$](images/431834_2_En_12_Chapter/431834_2_En_12_Chapter_TeX_IEq9.png).

3.  3.

    **Calibration approaches** [[18](#431834_2_En_12_Chapter.xhtml_CR18)]: that use the predicted probability *S* and the ground truth *Y*. In general, a classification algorithm is considered to be well-calibrated if: when the algorithm predicts a set of individuals as having probability *p* of belonging to the positive class, then approximately a *p* fraction of this set is actual members of the positive class. In terms of fairness, intuitively, we would like the classifier to be equally well calibrated for both groups.

**Causal approaches** to fairness [[19](#431834_2_En_12_Chapter.xhtml_CR19)] refer to the use of causal reasoning and analysis in understanding and addressing fairness issues in AI and machine learning systems. These approaches aim to identify and mitigate unfairness by examining the causal relationships between variables and outcomes, rather than relying solely on statistical associations. There are several key concepts and methods within causal approaches to fairness, being the most important Counterfactual Fairness. This approach focuses on counterfactual analysis, which involves assessing the fairness of an algorithm by comparing the outcomes under different hypothetical scenarios. It considers what would have happened to individuals or groups if certain attributes (e.g., gender, race) were different while keeping other relevant factors constant.

Lastly, if any of these metrics indicate the presence of discrimination, we can apply several **bias mitigation strategies** [[20](#431834_2_En_12_Chapter.xhtml_CR20)]. These strategies can be categorized into three types: (i) pre-processing methods manipulate the data to eliminate bias before a machine learning (ML) model is able to incorporate these biases based on the data, (ii) in-processing bias mitigation strategies manipulate the model to mitigate bias that appears during the training process, and (iii) post-processing methods alter the outcomes of a model, preying on bias present in the output.

### 12.3.3 Robustness and Reliability

Robustness and reliability are critical factors in ensuring the effectiveness and trustworthiness of data-based systems. Robustness refers to the ability of a data-based model to perform consistently and accurately in the face of perturbations from the expected conditions. It involves designing models that are resilient to different types of inputs, noise, or adversarial attacks. Robust models are less likely to produce erroneous or misleading results in different scenarios:

1.  1.

    **Adversarial Inputs** [[21](#431834_2_En_12_Chapter.xhtml_CR21)]: Robust models should be resistant to adversarial attacks, where intentionally crafted input modifications aim to mislead or manipulate the model’s predictions.

2.  2.

    **Out-of-Distribution Inputs** [[22](#431834_2_En_12_Chapter.xhtml_CR22)]: Robustness involves models performing reasonably well on inputs that lie outside the distribution of the training data. Handling such inputs ensures the model’s ability to generalize to unseen scenarios.

3.  3.

    **Noisy or Incomplete Inputs**: Robust models can handle noise, errors, or missing data without significant degradation in performance.

ML reliability refers to the consistency and dependability of machine learning systems in producing results with these requirements:

1.  1.

    They should accurately report uncertainty about their predictions (“know what they don’t know”). Uncertainty arises from incomplete or unknown information [[23](#431834_2_En_12_Chapter.xhtml_CR23)], which poses challenges for accurate predictions by models. Predictive uncertainty quantification enables models to calculate optimal decisions and assists practitioners in determining when to rely on the model’s predictions. This capability allows for graceful handling of situations where the model is likely to make incorrect predictions.

2.  2.

    They should generalize robustly to new scenarios (distribution shift) [[24](#431834_2_En_12_Chapter.xhtml_CR24)]. Distribution shifts can occur due to various factors, such as changes in the input data characteristics, unseen scenarios, or shifts in the environment where the model operates.

## 12.4 Conclusions

This chapter has focused on the intersection of data science and ethics. This area is of utmost importance in today’s data-driven world. Ethical considerations play a crucial role in guiding responsible data science practices and ensuring that data-driven technologies are developed and used in a manner that respects individuals’ rights, promotes fairness, and benefits society as a whole.

Data science professionals have a responsibility to incorporate ethical principles into their work. This includes handling data with integrity, protecting privacy, addressing biases, and promoting transparency and explainability. They should actively engage with stakeholders, collaborate with experts from diverse fields, and stay informed about emerging ethical issues in data science.

Moreover, it is essential for organizations, policymakers, and society as a whole to recognize the social responsibility of data science. Establishing robust frameworks, guidelines, and regulations that govern data collection, usage, and privacy can help create an environment where ethical data practices are encouraged and enforced.

Ultimately, by integrating ethics into data science, we can strive for a future where data-driven technologies contribute positively to societal progress, uphold individual rights, and enhance human well-being.

Acknowledgements

This chapter was written by Jordi Vitrià.

IndexBBackpropagation211, 213Bag of words199, 200Bootstrapping52, 55, 56, 58, 65CCentrality measures151, 158, 159, 161, 162, 165, 167, 173Classification7, 67–69, 71, 74, 77, 87, 88, 91, 96, 119, 121, 122, 212, 213, 217, 219, 231, 239, 240Clustering7, 67, 125–131, 133–149, 202Collaborative filtering176–178, 184, 186Community detection172, 173Connected components151, 153, 156, 157Content based recommender systems194Convolutional Neural Networks211, 224–228Correlation2, 47–50, 110, 111, 122, 187DData augmentation229–231Data distribution36Data ethics234Data science1–4, 10, 68, 99, 233–235, 237, 238, 241Deep learning7, 96, 209, 211, 213–215, 231EEgo-networks151, 167–173FFairness233, 234, 238–241Frequentist approach51, 52, 64HHierarchical clustering136, 148Histogram33, 36, 37, 42, 50, 108, 109, 118, 156, 159, 160KK-means67, 129, 131, 132, 134, 135, 137, 140, 141, 143–149LLemmatizing198, 199Linear and polynomial regression107Logistic regression67, 99, 119–122, 212MMachine learning1, 2, 4, 7, 10, 67–69, 79, 87, 91, 96, 102, 103, 125, 202, 205, 207, 209, 213, 215, 240, 241Mean15, 23, 33–36, 39–43, 46–48, 50, 52–62, 76, 92, 102–104, 114, 182, 189, 193, 237Multilayer Perceptron212, 213, 216, 221, 224–227, 231NNatural language processing3, 96, 195, 209, 211Network analysis151, 173OOverfitting81, 82, 88, 91, 102, 107, 207, 223, 225, 229–231PProgramming3–6, 8–10, 28, 211P-value63Python3–9, 12, 15, 18, 122, 132, 151, 154, 171, 173, 182, 190, 194, 200, 205, 209, 215RRecommender systems175, 176, 178, 179, 182, 184, 185, 190, 193, 194Regression analysis99, 104, 122Regularization81, 82, 88, 108, 113, 116, 117, 229, 231Responsible Data Science234, 235, 241Robustness48, 88, 91, 240SSentiment analysis4, 195, 196, 205, 209Sparse model108, 113, 114, 122Spectral clustering129, 131, 135, 140, 141, 145–149Statistical inference51, 52, 55, 195Supervised learning67, 125TToolbox2–8, 104, 119, 154, 171, 173Transparency2, 14, 121, 211, 233–236, 241VVariance34–36, 43, 46, 47, 50, 52, 56, 57, 80, 91, 102, 107, 114, 137

* * *

1.  [https://​www.​anaconda.​com/​](https://www.anaconda.com/).[↩︎](#fnref1)

2.  [https://​www.​python.​org/​downloads/​](https://www.python.org/downloads/).[↩︎](#fnref2)

3.  [http://​ipython.​org/​install.​html](http://ipython.org/install.html).[↩︎](#fnref3)

4.  [https://​github.​com/​features/​copilot](https://github.com/features/copilot).[↩︎](#fnref4)

5.  [http://​www.​scipy.​org/​scipylib/​download.​html](http://www.scipy.org/scipylib/download.html).[↩︎](#fnref5)

6.  [http://​www.​scipy.​org/​scipylib/​download.​html](http://www.scipy.org/scipylib/download.html).[↩︎](#fnref6)

7.  [https://​www.​tensorflow.​org/​](https://www.tensorflow.org/).[↩︎](#fnref7)

8.  [https://​keras.​io/​](https://keras.io/).[↩︎](#fnref8)

9.  [https://​pytorch.​org/​](https://pytorch.org/).[↩︎](#fnref9)

10.  [http://​pandas.​pydata.​org/​getpandas.​html](http://pandas.pydata.org/getpandas.html).[↩︎](#fnref10)

11.  [http://​continuum.​io/​downloads](http://continuum.io/downloads).[↩︎](#fnref11)

12.  [https://​netbeans.​org/​downloads/​](https://netbeans.org/downloads/).[↩︎](#fnref12)

13.  [https://​eclipse.​org/​downloads/​](https://eclipse.org/downloads/).[↩︎](#fnref13)

14.  [https://​code.​visualstudio.​com/​](https://code.visualstudio.com/).[↩︎](#fnref14)

15.  [https://​www.​jetbrains.​com/​pycharm/​](https://www.jetbrains.com/pycharm/).[↩︎](#fnref15)

16.  [https://​wingware.​com/​](https://wingware.com/).[↩︎](#fnref16)

17.  [https://​github.​com/​spyder-ide/​spyder](https://github.com/spyder-ide/spyder).[↩︎](#fnref17)

18.  Eric [https://​eric-ide.​python-projects.​org/​](https://eric-ide.python-projects.org/).[↩︎](#fnref18)

19.  [http://​jupyter.​readthedocs.​org/​en/​latest/​install.​html](http://jupyter.readthedocs.org/en/latest/install.html).[↩︎](#fnref19)

20.  [https://​colab.​research.​google.​com/​](https://colab.research.google.com/).[↩︎](#fnref20)

21.  [https://​zenodo.​org/​](https://zenodo.org/).[↩︎](#fnref21)

22.  [https://​ec.​europa.​eu/​eurostat](https://ec.europa.eu/eurostat).[↩︎](#fnref22)

23.  [https://​archive.​ics.​uci.​edu/​](https://archive.ics.uci.edu/).[↩︎](#fnref23)

24.  [https://​git-scm.​com/​](https://git-scm.com/).[↩︎](#fnref24)

25.  [https://​github.​com/​](https://github.com/).[↩︎](#fnref25)

26.  [https://​dvc.​org/​](https://dvc.org/).[↩︎](#fnref26)

27.  [https://​pandas.​pydata.​org/​docs/​](https://pandas.pydata.org/docs/).[↩︎](#fnref27)

28.  [https://​archive.​ics.​uci.​edu/​ml/​datasets/​Adult](https://archive.ics.uci.edu/ml/datasets/Adult).[↩︎](#fnref28)

29.  We will use the following notation: *X* is a random variable, ![$$\textbf{x}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq3.png) is a column vector, ![$$\textbf{x}^T$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq4.png) (the transpose of ![$$\textbf{x}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq5.png)) is a row vector, ![$$\textbf{X}$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq6.png) is a matrix, and ![$$x_i$$](images/431834_2_En_3_Chapter/431834_2_En_3_Chapter_TeX_IEq7.png) is the ith element of a dataset.[↩︎](#fnref29)

30.  [http://​www.​scipy.​org](http://www.scipy.org).[↩︎](#fnref30)

31.  [http://​opendata.​bcn.​cat/​](http://opendata.bcn.cat/).[↩︎](#fnref31)

32.  Suppose that we draw all possible samples of a given size from a given population. Suppose further that we compute the mean for each sample. The probability distribution of this statistic is called the *mean sampling distribution*.[↩︎](#fnref32)

33.  Censoring is a condition in which the value of observation is only partially known.[↩︎](#fnref33)

34.  [https://​www.​lendingclub.​com/​info/​download-data.​action](https://www.lendingclub.com/info/download-data.action).[↩︎](#fnref34)

35.  Several well-known techniques such as support vector machines or adaptive boosting (adaboost) are originally defined in the binary case. Any binary classifier can be extended to the multiclass case in two different ways. We may either change the formulation of the learning/optimization process. This requires the derivation of a new learning algorithm capable of handling the new modeling. Alternatively, we may adopt ensemble techniques. The idea behind this latter approach is that we may divide the multiclass problem into several binary problems; solve them; and then aggregate the results. If the reader is interested in these techniques, it is a good idea to look for: one-versus-all, one-versus-one, or error correcting output codes methods.[↩︎](#fnref35)

36.  Many problems are described using categorical data. In these cases, either we need classifiers that are capable of coping with this kind of data or we need to change the representation of those variables into numerical values.[↩︎](#fnref36)

37.  The term unbalanced describes the condition of data where the ratio between positives and negatives is a small value. In these scenarios, always predicting the majority class usually yields accurate performance, though it is not very informative. This kind of problems is very common when we want to model unusual events such as rare diseases, the occurrence of a failure in machinery, fraudulent credit card operations, etc. In these scenarios, gathering data from usual events is very easy but collecting data from unusual events is difficult and results in a comparatively small dataset.[↩︎](#fnref37)

38.  *sklearn* allows us to easily automate the train/test splitting using the function train_test_split(...).[↩︎](#fnref38)

39.  The reader should note that there are several bounds in machine learning to characterize the generalization error. Most of them come from variations of Hoeffding’s inequality.[↩︎](#fnref39)

40.  This set cannot be used to select a classifier, model or hyperparameter; nor can it be used in any decision process.[↩︎](#fnref40)

41.  This reduction in the complexity of the best model should not surprise us. Remember that complexity and the number of examples are intimately related for the learning to succeed. By using a test set we perform model selection with a smaller dataset than in the former case.[↩︎](#fnref41)

42.  These techniques have been shown to be two of the most powerful families for classification [[4](#431834_2_En_5_Chapter.xhtml_CR4)].[↩︎](#fnref42)

43.  Remember the regularization cure for overfitting.[↩︎](#fnref43)

44.  Note the strict inequalities in the formulation. Informally, we can consider the smallest satisfied constraint, and observe that the rest must be satisfied with a larger value. Thus, we can arbitrarily set that value to 1 and rewrite the problem as![$$\begin{aligned}a^Ts_i+b\ge 1\; \text {and}\; a^Tr_i+b\le -1.\end{aligned}$$](images/431834_2_En_5_Chapter/431834_2_En_5_Chapter_TeX_Equ20.png)[↩︎](#fnref44)
45.  It is worth mentioning that another useful tool for visualizing the trade-off between true positives and false positives in order to choose the operating point of the classifier is the receiver-operating characteristic (ROC) curve. This curve plots the true positive rate/sensitivity/recall (TP/(TP+FN)) with respect to the false positive rate (FP/(FP+TN)).[↩︎](#fnref45)

46.  [https://​nsidc.​org/​home](https://nsidc.org/home).[↩︎](#fnref46)

47.  [https://​nsidc.​org/​data/​seaice_​index/​data-and-image-archive](https://nsidc.org/data/seaice_index/data-and-image-archive).[↩︎](#fnref47)

48.  [http://​statsmodels.​sourceforge.​net/​devel/​examples/​notebooks/​generated/​ols.​html](http://statsmodels.sourceforge.net/devel/examples/notebooks/generated/ols.html).[↩︎](#fnref48)

49.  [http://​www.​football-data.​co.​uk/​mmz4281/​1213/​SP1.​csv](http://www.football-data.co.uk/mmz4281/1213/SP1.csv).[↩︎](#fnref49)

50.  [https://​en.​wikipedia.​org/​wiki/​Rand_​index](https://en.wikipedia.org/wiki/Rand_index).[↩︎](#fnref50)

51.  The intracluster distance of sample *i* is obtained by the distance of the sample to the nearest sample from the same class, and the nearest-cluster distance is given by the distance to the closest sample from the cluster nearest to the cluster of sample *i*.[↩︎](#fnref51)

52.  [http://​ec.​europa.​eu/​eurostat](http://ec.europa.eu/eurostat).[↩︎](#fnref52)

53.  [https://​networkit.​iti.​kit.​edu](https://networkit.iti.kit.edu).[↩︎](#fnref53)

54.  [https://​snap.​stanford.​edu/​data/​egonets-Facebook.​html](https://snap.stanford.edu/data/egonets-Facebook.html).[↩︎](#fnref54)

55.  [http://​snap.​stanford.​edu/​data/​](http://snap.stanford.edu/data/).[↩︎](#fnref55)

56.  [https://​d3js.​org](https://d3js.org).[↩︎](#fnref56)

57.  [http://​perso.​crans.​org/​aynaud/​communities/​](http://perso.crans.org/aynaud/communities/).[↩︎](#fnref57)

58.  [http://​www.​pandora.​com/​](http://www.pandora.com/).[↩︎](#fnref58)

59.  [http://​grouplens.​org/​datasets/​movielens/​](http://grouplens.org/datasets/movielens/).[↩︎](#fnref59)

60.  [https://​docs.​python.​org/​2/​library/​re.​html](https://docs.python.org/2/library/re.html).[↩︎](#fnref60)

61.  [https://​textblob.​readthedocs.​io/​en/​dev/​](https://textblob.readthedocs.io/en/dev/).[↩︎](#fnref61)

62.  Such as those provided in [http://​www.​cs.​uic.​edu/​~liub/​FBS/​sentiment-analysis.​html](http://www.cs.uic.edu/%257eliub/FBS/sentiment-analysis.html).[↩︎](#fnref62)

63.  [http://​www.​sananalytics.​com/​lab/​twitter-sentiment/​](http://www.sananalytics.com/lab/twitter-sentiment/).[↩︎](#fnref63)

64.  In the context of neural networks, a hidden layer is a layer of artificial neurons or nodes that sits between the input layer and the output layer. It is called “hidden” because it does not directly interact with the external data or the final output of the network. Instead, the hidden layer(s) are responsible for processing and transforming the input data before passing it to the output layer.[↩︎](#fnref64)

65.  A minibatch is a subset of the training dataset that is used during the training of machine learning models, including neural networks. Instead of using the entire training dataset in a single step (which is known as batch or full-batch training), training is typically performed in smaller, manageable batches.[↩︎](#fnref65)

66.  In deep learning, an epoch is one complete pass through the entire training dataset during the training phase of a neural network. During an epoch, the algorithm processes the entire dataset, computes the loss, and updates the model’s parameters (weights and biases) once.[↩︎](#fnref66)

67.  [https://​www.​tensorflow.​org/​](https://www.tensorflow.org/).[↩︎](#fnref67)

68.  [https://​keras.​io/​](https://keras.io/).[↩︎](#fnref68)

69.  [https://​pytorch.​org/​](https://pytorch.org/).[↩︎](#fnref69)

70.  [https://​colab.​research.​google.​com/​](https://colab.research.google.com/).[↩︎](#fnref70)