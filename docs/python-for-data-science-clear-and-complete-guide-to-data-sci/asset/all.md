![](Image00052.jpg)

Python for Data Science

Clear and Complete Guide to Data Science and Analysis with Python.

Alex Campbell

© Copyright 2021 - All rights reserved by Alex Campbell .

The content contained within this book may not be reproduced, duplicated or transmitted without direct written permission from the author or the publisher.

Under no circumstances will any blame or legal responsibility be held against the publisher, or author, for any damages, reparation, or monetary loss due to the information contained within this book, either directly or indirectly.

Legal Notice:

This book is copyright protected. It is only for personal use. You cannot amend, distribute, sell, use, quote or paraphrase any part, or the content within this book, without the consent of the author or publisher.

Disclaimer Notice:

Please note the information contained within this document is for educational and entertainment purposes only. All effort has been executed to present accurate, up to date, reliable, complete information. No warranties of any kind are declared or implied. Readers acknowledge that the author is not engaging in the rendering of legal, financial, medical or professional advice. The content within this book has been derived from various sources. Please consult a licensed professional before attempting any techniques outlined in this book.

By reading this document, the reader agrees that under no circumstances is the author responsible for any losses, direct or indirect, that are incurred as a result of the use of information contained within this document, including, but not limited to, errors, omissions, or inaccuracies.

# Table of Contents

Python for Data Science

BOOK 1 - Python Data Analysis: Comprehensive Guide to Data Science, Analytics and Metrics with Python.

[Introduction](#text00003.html__Toc79479440)

[Chapter 1: Basics of Data Science](#text00005.html__Toc79479441)

[What is Data Science?](#text00005.html__Toc79479442)

[Career Scope and Impact of Data Science Using Python](#text00007.html__Toc79479443)

[Chapter 2: Various Aspects of Data Science](#text00010.html__Toc79479444)

[Steps Involved in a Data Science Project](#text00010.html__Toc79479445)

[Defining the Problem](#text00010.html__Toc79479446)

[Collecting Data from Sources](#text00010.html__Toc79479447)

[Data Processing](#text00011.html__Toc79479448)

[Feature Engineering](#text00011.html__Toc79479449)

[Algorithm Selection](#text00011.html__Toc79479450)

[Hyperparameter Tuning](#text00012.html__Toc79479451)

[Data Visualization](#text00012.html__Toc79479452)

[Interpretation of Results](#text00012.html__Toc79479453)

[How to Solve the Problems with Python](#text00012.html__Toc79479454)

[Chapter 3: Python Exploratory Analysis with Pandas](#text00014.html__Toc79479455)

[Understanding DataFrames and Series](#text00014.html__Toc79479456)

[Data Set For Practice – A Loan Prediction Problem](#text00015.html__Toc79479457)

[Beginning with Exploration](#text00016.html__Toc79479458)

[How to Import the Data Set and Libraries](#text00017.html__Toc79479459)

[Quick Data Exploration](#text00018.html__Toc79479460)

[Distribution Analysis](#text00019.html__Toc79479461)

[Categorical Variable Analysis](#text00020.html__Toc79479462)

[Using Pandas for Data Munging in Python](#text00027.html__Toc79479463)

[Checking for Missing Values](#text00028.html__Toc79479464)

[Treating Extreme Values in a Distribution](#text00029.html__Toc79479465)

[Chapter 4: Basics of Python for Data Analysis](#text00031.html__Toc79479466)

[Why Do We Use Python v.3 And Not V.2|?](#text00031.html__Toc79479467)

[Data Structures of Python](#text00032.html__Toc79479468)

[Data Analysis in Python Using Pandas](#text00033.html__Toc79479469)

[Data Science Using Python: Start Instantly](#text00033.html__Toc79479470)

[Read the Tutorial Carefully](#text00034.html__Toc79479471)

[Anaconda](#text00034.html__Toc79479472)

[Jupyter Notebook](#text00034.html__Toc79479473)

[Open New Notebook](#text00034.html__Toc79479474)

[Math Calculations](#text00035.html__Toc79479475)

[Data Importing](#text00035.html__Toc79479476)

[Importing Dataset](#text00037.html__Toc79479477)

[Exploration](#text00037.html__Toc79479478)

[Clean the Dataset](#text00038.html__Toc79479479)

[Features](#text00038.html__Toc79479480)

[Develop an Easy Model](#text00039.html__Toc79479481)

[Using Matplotlib](#text00040.html__Toc79479482)

[Chapter 5: Metrics in Python along with Demo](#text00049.html__Toc79479483)

[Changes when a System shows unusual Behavior](#text00050.html__Toc79479484)

[What Are Metrics And How Many Types Of Metrics Are There?](#text00050.html__Toc79479485)

[Counters](#text00050.html__Toc79479486)

[Gauges](#text00051.html__Toc79479487)

[Histograms or Timers](#text00051.html__Toc79479488)

[Demo 1](#text00052.html__Toc79479489)

[Mean](#text00053.html__Toc79479490)

[Median](#text00053.html__Toc79479491)

[Percentile](#text00054.html__Toc79479492)

[Histogram and Cumulative Histogram](#text00054.html__Toc79479493)

[Demo 2](#text00055.html__Toc79479494)

[Network Applications](#text00057.html__Toc79479495)

[Long Processes](#text00058.html__Toc79479496)

[How to Monitor in a Python Application](#text00058.html__Toc79479497)

[Chapter 6: How to Build a Predictive Model in Python](#text00059.html__Toc79479498)

[Logistic Regression](#text00059.html__Toc79479499)

[Decision Tree](#text00059.html__Toc79479500)

[Data Prediction and Analysis](#text00063.html__Toc79479501)

[Chapter 7: Income Increment using Data Science with Python](#text00065.html__Toc79479502)

[Search Options](#text00065.html__Toc79479503)

[Churn Prediction](#text00066.html__Toc79479504)

[Churn Categories](#text00067.html__Toc79479505)

[Data Science and Python: The Essential Relationship](#text00069.html__Toc79479506)

[Learning Python for Data Science](#text00069.html__Toc79479507)

[Conclusion](#text00076.html__Toc79479508)

BOOK 2 - Python for Data Science: Comprehensive Guide to Data Science with Python.

[Introduction](#text00078.html__Toc79479509)

[Chapter 1: Data Analysis? Data Science? Or Machine Learning?](#text00079.html__Toc79479510)

[Machine Learning and Data Analysis Limitations](#text00079.html__Toc79479511)

[Performance and Accuracy](#text00079.html__Toc79479512)

[The Potential and the Implications](#text00079.html__Toc79479513)

[Chapter 2: Get and Process Your Data](#text00080.html__Toc79479514)

[CSV Files](#text00080.html__Toc79479515)

[Feature Selection](#text00080.html__Toc79479516)

[Online Data](#text00080.html__Toc79479517)

[Internal Data](#text00080.html__Toc79479518)

[Chapter 3: Data Visualization](#text00081.html__Toc79479519)

[Importing and Using Matplotlib](#text00081.html__Toc79479520)

[Supervised and Unsupervised Learning](#text00082.html__Toc79479521)

[Chapter 4: A Deeper Look at Regression](#text00084.html__Toc79479522)

[Multiple Linear Regression](#text00084.html__Toc79479523)

[Decision Tree Regression](#text00085.html__Toc79479524)

[Random Forest Regression](#text00085.html__Toc79479525)

[Chapter 5: Digging into Classification](#text00088.html__Toc79479526)

[Logistic Regression](#text00088.html__Toc79479527)

[K-Nearest Neighbors](#text00090.html__Toc79479528)

[Decision Tree Classification](#text00091.html__Toc79479529)

[Random Forest Classification](#text00092.html__Toc79479530)

[Chapter 6: A Look at Clustering](#text00094.html__Toc79479531)

[Clustering Goals and Uses](#text00094.html__Toc79479532)

[K-Means Clustering](#text00095.html__Toc79479533)

[Anomaly Detection](#text00097.html__Toc79479534)

[Chapter 7: What Is Reinforcement  Learning?](#text00098.html__Toc79479535)

[Reinforcement Learning Compared with Supervised and Unsupervised Learning](#text00098.html__Toc79479536)

[How to Apply Reinforcement Learning](#text00099.html__Toc79479537)

[Chapter 8: The Artificial Neural Network](#text00101.html__Toc79479538)

[Imitating the Human Brain](#text00101.html__Toc79479539)

[Conclusion](#text00102.html__Toc79479540)

[References](#text00103.html__Toc79479541)

Python Data Analysis

Comprehensive Guide to Data Science, Analytics and Metrics with Python.

Alex Campbell

# Introduction

People often consider data science to be one of the toughest and most challenging subjects of all time. Its name has more weight than its inner materials. The myth regarding data science makes most students stay away from it.

You would silly to believe in myths rather than verifying it all yourself. You are most likely to fall in love with the subject as it hides many surprises in its deepest folds. Data science does not require anything more than logical mathematic knowledge and little programming skills.

You might have to be aware of terms like discrete mathematics, linear algebra, calculus, vector algebra, etc. Your programming skills on Python, basic, R, and Tableau must be strong. But you can succeed! This book will help you learn the basic concepts and the various sectors in data science. Let's discover the deepest secrets of data science with Python.

# Chapter 1: Basics of Data Science

Stepping into the world of data science will enlighten your path of knowledge. Pay close attention to the following chapter to understand the basics of Data Science.

## What is Data Science?

If you are new to data science, then all the above sentences might seem like Hebrew. But in short, data science is nothing more complicated than scientists extracting data and information from big data and analyzing it. That data comes from multiple sources – search engines, social media sites, surveys, e-commerce sites and many more places.

Every day, our access to data increases. This is mostly down to how technology and techniques in collecting it have advanced and continue to advance. These days, just about anything can be monitored, including buying patterns, customer behavior, and so on, and many companies use this to make predictions about future purchases. These decisions can help them plan better.

However, as fast as this data grows, the more unstructured it becomes and in that format, data is no good and it must be parsed to get any real information from us. That is where data science came into the picture, using machine learning and big data to interpret the data, enabling effective decision-making.

The term, 'data science' has been about for around 30 years. In 1960 it was used instead of the term 'computer science' and, around 15 years later, it was used to define the methods available for processing data; in 2001, data science became an independent discipline.

So, how does data science work? It uses tools from various disciplines to gather in the data, process it, and gain insights from that data, extracting the meaningful data and using it to make the right decisions. It's that simple. Data science comprises several fields, including programming, machine learning, analytics, statistics and data mining.

With data mining, algorithms are applied to the data set, revealing patterns used to extract meaningful data. Predictive analytics or statistical measures use the data extracted to predict what might happen in the future based on what happened previously.

Machine learning is part of the artificial intelligence family. It is used for processing huge amounts of data, quantities that humans simply couldn't even comprehend, let alone process in their entire lifetime. When predictive analytics presents a model, machine learning takes it and makes it even better. It does this by matching event likelihoods to real events that happened at a predicted time.

Analytics is about the data analyst collecting the structured data from the machine learning model and processing it using algorithms. The data is interpreted, converted and summarized into a language easily understood by the decision-making team.  Data science is applied to multiple contexts.  As the role of the data scientist evolves, so the field will evolve with it, encompassing data engineering, data architecture, and data administration.

Until recently, implementing data science skills into practical life was next to impossible, but in the last decade, new upcoming scientists did their best to implement the statistical knowledge into practical life.

Scientists are still working day and night to enhance the concept of data science.

## Career Scope and Impact of Data Science Using Python

Coming to the first part of the topic, the career scope in data science is more than most other job scopes globally. Data science is a field of knowledge that just keeps on growing, with no boundaries. People have considered data science in Python to be the best job for the past three years, but at present, its rank has gone down to third place. Data science is a wise career choice, not just for the salary but the many benefits it offers.

Although data science is relatively new, thanks to the positivity that surrounds it, it is now in much greater demand than ever before. There are few vacancies in the data science field but these are set to increase year on year as the amount of unstructured data grows and data science jobs are created to take care of it.

A career in data science just requires a little knowledge of quantitative studies and programming skills. This is what you have to do to open career scopes in data science:

*   The efficiency with quantitative streams and programming language like that of Python widens your chances of making a data science career.
*   You will have to complete the basic bachelor's degree from a university in one of the quantitative streams. Learning computing languages like Python during your college days is a requirement.

Python is one of the highest-level languages of all time. It is used to code and decodes other programs without much effort in no time. The higher the level of the computing language, the easier it is for the machine to understand.

*   Some world scientists in data sciences even prefer completing their Ph.D. in one of the quantitative fields before getting into data sciences.
*   The next best thing you can do is get into an essential career-making line in data sciences. The value of job experience in data sciences is excellent. So you can quickly gain some knowledge and some experience from the entry-level job, which will help apply for high-level jobs in data sciences.

By this time, you already know how to get started on a career in data science. Here is a list of positions in data science jobs that might be useful to you.

*   Machine learning scientists: one of the most critical career options in data analysis or data science is machine learning. As you already know, machine level language and information continuously modify and a highly skilled machine learning scientist helps by discovering new data and creating algorithms to get new ideas easily.
*   Data Engineer: you already know that the engineers are the gods of creation. They build for the people. Similarly, data engineers give an appropriate structure to the machine learning scientist's raw data. Later on, the software engineer uses the data frame from the data engineer and completes the package.

*   Data Analyst: data analysts also play a pivotal role in the respective companies. They analyze the data from external sources and filter out the only necessary information for the company's needs.
*   Data Consultant: the data consultants and data analysts are dependent on each other. The data consultant looks into the data analyst's information and uses it to make the best possible business decisions.
*   Data Architect: to bring out the best from a company, the data architects apply useful data and information from the raw source and optimize them to apply in the best way possible for the company.
*   Applications Architects: these people track down the various information used in the company. The higher authorities decide on how to deal with the information based on the application architects' report.

The impact of the above aspects and positions equally matters as none of them will work well without one another. The usable information from data scientists helps bring out the best of a company, while the algorithms and new software from the data engineers work in new ways and open up new career-making aspects. With such valuable information, you can do a lot more with the perks of data sciences. Let's move on to the next chapter!

# Chapter 2: Various Aspects of Data Science

In this chapter, you will learn to utilize the knowledge from the previous chapter. The various aspects and more in-depth knowledge from the basics of data science will help you understand it more and in a more appropriate way. Take a look!

## Steps Involved in a Data Science Project

Previously you learned what data science is and the basic concept and ideas related to it. The next step is to learn how to utilize that information and how you can apply it in working with data science. The following steps on the data science project will help you to understand.

### Defining the Problem

Here, the problem is referred to as the data you are seeking. The first step involved in data science or cracking a data code is understanding and defining the type of data you are dealing with. If you fail to understand the first step, you will get the whole process wrong. It is one of the most critical points where the data scientists have to show their skills. After understanding the problem once, you will be able to look for the exact data required.

### Collecting Data from Sources

Defining the problem will take you to the very next step of the data science project. It involves collecting the required data from a sensitive platform to increase your company's standing and reputation.

Millions of data are available in a data platform; the data scientists apply their brains and outstanding knowledge to find the right data to make the right decisions for the company.

### Data Processing

The third most important thing you have to do in the data science project is to process the data. Data processing involves the data analysts and data consultants going through the source data thoroughly to make sure there are no errors that can cause trouble for the company. 

### Feature Engineering

The first step to forming any real meaning from data in data science is feature engineering. In feature engineering, the data engineers take a step forward to look into the data that came from the data consultant and the data analyst. They sensitively observe the data and attempt to give it a shape or simple frame. Data engineers play a vital role in the process. As you know, if the base of a building is not strong enough, it would easily fall with the slightest pressure. Similarly, the data engineer's work has to be solid so the software engineer can do their job properly.

### Algorithm Selection

The most crucial section in any data science project is the algorithm selection. After the data engineer has passed on the data frame, it is the data architect's turn to go through the information and data frame. He or she has to ensure all the data is sorted correctly and divided into the right sections.

Once this is done, the right algorithms can be selected, choosing the most important and useful data for the company and rejecting the rest.

### Hyperparameter Tuning

In this step, the information from the data architect is verified once again. Data science is not an easy project, so all the data has to be right. To achieve this, the date must be filtered several times, through a process of hyperparameter tuning and, when the data finally only has very low-level errors, if any at all, it is ready for the next step. 

### Data Visualization

The second last step in the project of data science is data visualization, which is where the application architect steps in. They will evaluate the result of all the previous steps and determine the exact location where the data will be used. The application architect visualizes the final data frame and fills in the data.

### Interpretation of Results

Moving to the final step of the data science project, the company will judge if the information and data are correct and have been useful depending on the problem the company faces. Using the company's outcome wherever required, the higher authorities try to interpret the final result.

## How to Solve the Problems with Python

Python helps in solving the problems to some great extent and is the best computer programming language to use with data science.

The first thing you must consider is your knowledge of the Python programming language. If you want to work in data science, then you must have experience with Python and know at least the fundamentals of coding with it. You must learn how to identify which libraries to import and how to run exploratory data analysis on the data to understand better the problem you are trying to solve.

Python can help you identify missing data and how to fill in those gaps, perhaps using an average of the available data. Once that has been done, you can verify the results with some simple Python coding; if the method works, you can move onto the next step. If it doesn't, the only thing to do is start over.

The final step is the data cleaning with Python. This process helps you find the best data with the least requirements and lets you cut out data that doesn't affect the result.

# Chapter 3: Python Exploratory Analysis with Pandas  

For further exploitation of the data and a smoother understanding, let us now take into consideration a popular Python library: Pandas! 

Pandas is the most important and widely used library that you will find in Python. It has made the use and implementation of Python more diverse and easier to use for data science. We're going to use it later to read a data set, analyze it and build our first categorization algorithm. It won't be complex, but it does give you a good idea of how it all works.

Before we start working with the data at all, we must understand the two main data structures that are included in Pandas, which are DataFrames and Series.  

## Understanding DataFrames and Series  

We can understand Series as a one-dimensional indexed array or a one-dimensional labeled array. With these labels, it becomes effortless for you to access each of these elements in the complete array.  

A DataFrame, on the other hand, is very similar to an Excel workbook. Here you will see column names and row numbers that let you easily access the specific data you want. In terms of the DataFrame, the numbers are names are termed as row and column indexes.

Basically, DataFrames and Series form the basic data model in Pandas that can be used for Python programming.

All data sets get integrated first and read on these data frames and then forwarded to other operations, for example, group or aggregation, which can very quickly be used from the columns themselves.

## Data Set For Practice – A Loan Prediction Problem

You'll be able to find the data set [here](https://datahack.analyticsvidhya.com/contest/practice-problem-loan-prediction-iii/) .

https://datahack.analyticsvidhya.com/contest/practice-problem-loan-prediction-iii/

The following description of the various variables: 

Description of the Variables

*   Loan_ID: It is used to denote the applicant's load id details. It is unique and different for every customer.                         
*   Gender: Either male or female.
*   Married: It denotes if the applicant is single or married. (Y means married, N means single).                           
*   Dependents: It denotes the total number of family persons dependent on the primary loan holder.
*   Education: It denotes the education qualifications of the applicant. These can be a Graduate, Post Graduate, or Ph.D. holder.
*   Self_Employed: It denotes if the applicant is a salaried person or having his own business. (Y means own business and N means salaried person).

ApplicantIncome: It denotes the yearly income of the loan applicant.

*   Co-applicantIncome: If there is a co-applicant too, it denotes his yearly income.
*   LoanAmount: It denotes the total loan amount requested by the applicant.
*   Loan_Amount_Term: It denotes the duration of the loan in terms of months.
*   Credit_History: It denotes if the applicant has taken any previous loans.
*   Property_Area: It denotes the residential area in which the user lives.
*   Loan_Status: It denotes if the loan application is approved or not. Y means approved, N means not approved. 

### Beginning with Exploration

Start the iPython interface in the Inline Pylab mode by typing the following in your Windows terminal command prompt: 

ipython notebook --pylab=inline  

The command will help you to open the iPython notebook within the Pylab environment. This environment already has some important libraries pre-imported and the following location is where the data is being stored.

/home/mary/project/Loan_Prediction/train.csv

### How to Import the Data Set and Libraries

The libraries that will be used are as follows:

*   pandas
*   matplotlib
*   NumPy 

One thing that has to be noted here is that NumPy and matplotlib don't need to be imported because they are already included in the Pylab environment. However, we are still showing you the code needed to import them should you need them for any other project.

After you import the library, now you will have to start reading the dataset. This has to be done by using the function read_csv(). The following is the code to import the libraries and read the dataset:  

import matplotlib as plt

import numpy as np

import pandas as PD

%matplotlib inline 

df = pd.read_csv("/home/mary/project/Loan_Prediction/train.csv") # This is how to read the dataset with the help of pandas library

### Quick Data Exploration

Once you have taken the data set into consideration, you will now be able to read some of the top rows with the help of the function head()

df.head(15)

This command will print 15 rows. But you can request to see more just by changing the number in the brackets.

After this, you can look at the summary of numerical fields with the describe() method.

df.describe()

The describe() function is very important as it will provide you with mean, quartile, count, min, max, standard deviations (std), as well as their outputs. This will help you to understand the necessary statistics to understand population distribution.  

The following are a few inferences that can quickly be drawn by examining the output at the describe() function: 

1.  There are 50 missing values in the Credit_History. 
2.  There are 14 missing values in the Loan_Amount_Term.
3.  There are 22 missing values in the LoanAmount.

Also note that you can understand possible skews in the data by comparing the mean with the median, which is 50% of the total figure.

For the various non-numerical values which include Credit_History, Property_Area, and more, the frequency distribution can be taken into consideration to see whether it makes sense at all. Print the frequency table using the below command: 

df['Property_Area'].value_counts()  

Similarly, we can also check the unique values related to the applicant's credit history. You need to understand that the code dfname[‘column_name'] is a very preliminary indexing technique used to access a particular column present in the data frame. You can also use it for Conjuring lists of columns.

### Distribution Analysis

Since we have familiarized ourselves with the necessary data characteristics, we can understand the various distributions of the multiple variables. It is best to start with the numeric variables, which include LoanAmount and ApplicantIncome.  

We can start this process by plotting a histogram of the ApplicantIncome, which can be done with the following command:  

df['ApplicantIncome'].hist(bins = 100) 

From the histogram, it can be observed that there are some extreme values present in the data. This is the reason why 100 bins are required to represent the data accurately.  

Next, we can further analyze the box plots that will help us to understand the distribution. The box plot for fares is plotted with the help of the following command: 

df.boxplot(column = 'ApplicantIncome')

This will help us to understand the presence of extreme values, and we can understand the disparity through the differences in income throughout society. Some of this can be attributed to how we can examine the different educational levels of the applicants too. For better analysis, we should segregate them based on educational qualifications. This can be done with the help of the following command: 

df.boxplot(column = 'ApplicantIncome', by = 'Education')

Now we can further see that there is not much discrepancy between the mean of income between graduates and non-graduates. However, there are more people in the high-income group in the graduates segregation and these form the outlier cases. Next, we can see the box plot as well as the histogram for the loan amount with the help of the following commands: 

df['LoanAmount'].hist(bins = 100) 

df.boxplot(column = 'LoanAmount')

We can again see some extreme values, which only indicate that both the loan amount and applicant income require some data munging. We can also see that the loan amount section has some missing data and influential figures, while the presence of powerful statistics can also be noted for the applicant income section. This necessitates the further analysis of the data so we can understand it better. 

### Categorical Variable Analysis

Once we have understood the distribution of data in the Applicant Income and the Loan Amount section, we can now perform categorical variable analysis, which will help us to understand the data even better.

For this step, we will be using cross-tabulation as well as an Excel-style pivot table. For instance, let us first consider the probability of getting a loan based on credit history. This can be easily done on MS Excel by using a pivot table. 

It is important to note that 1 has been quoted as Yes for the loan status and 0 represents no in terms of the probability of getting a loan based on credit history. 

Now we will have to look at the steps required to get similar insights by using Python. You can read online articles that will help you to get the hang of the various data manipulation techniques that are used in Pandas. What we do here will simply help us to get a pivot table like the one we got using Excel. This can also be plotted as a bar graph by using the matplotlib library.

![](Image00000.jpg)  

The bar graph and shows that a person with a better credit history is 8 times more likely to get a loan. Similar graphs can be plotted, taking into consideration other variables such as self-employed, married, etc.  

On the other hand, these two can also be plotted in a manner that will help you to visualize them in a combined form by using a stack chart. In the same way, we can also add gender just like it was present in the Excel sheet.  

If you have not understood yet, we have actually created two classification algorithms, one based on credit history and the other is two categorical variables that include gender.

By using the given codes and techniques, you will be able to use Pandas for exploratory analysis in Python. By now you should be able to see useful Pandas is, keeping in mind how simple it makes various operations and the fact that it is so easy to use and generate. This library can help you to analyze the data with ease.

After this, you can further analyze the two variables, LoanStatus and ApplicantIncome by performing data munging. Once you perform data munging on the data set, you will create a data set that can be used for applying various modeling techniques. To help you understand better, find examples on the internet that use these steps.

Pandas is a powerful and simple data analysis framework for Python. It's tightly incorporated with NumPy and matplotlib packages. In this section, we will show you some examples to demonstrate its power.

DataFrame

It's a 2-dimensional data structure with columns of different types, similar to  an excel spreadsheet or SQL table.

When using pandas, we must import the following:

import pandas as pd

Creating a DataFrame

import pandas as pddf = pd.DataFrame({'A' : [21, 22, 23, 42],

'B' : [24, 23, 22, 13],

'C' : [67, 14, 12, 18],

'D' : [24, 53, 52, 41]})

print df

The below outcome shows the DataFrame creation with the different columns.

     A    B   C   D

0  21  24  67  24

1  22  23  14  53

2  23  22  12  52

3  42  13  18  41

Column Selection, Addition, Deletion

Users can select, add, and delete the columns in DataFrame like an SQL table operation.

Selection: We can select specific or all columns from DataFrame as shown below.

Example - Selection: import pandas as pddf = pd.DataFrame({'A' : [21, 22, 23, 42],

'B' : [24, 23, 22, 13],

'C' : [67, 14, 12, 18],

'D' : [24, 53, 52, 41]})print df['A'] Output: 0    21

1    22

2    23

3    42

Name: A, dtype: int64 Addition:

We can add a specific column to DataFrame as shown below.

Example - Addition: import pandas as pddf = pd.DataFrame({'A' : [21, 22, 23, 42],

'B' : [24, 23, 22, 13],

'C' : [67, 14, 12, 18],

'D' : [24, 53, 52, 41]})df['E'] = df['A'] * df['B']

print df Output:

     A    B    C    D    E

0  21  24  67  24  504

1  22  23  14  53  506

2  23  22  12  52  506

3  42  13  18  41  546

Deletion

Columns can be deleted or popped from DataFrame.

Example:

import pandas as pddf = pd.DataFrame({'A' : [21, 22, 23, 42],

'B' : [24, 23, 22, 13],

'C' : [67, 14, 12, 18],

'D' : [24, 53, 52, 41]})# Delete the column

del df['A']# Pop the column

df.pop('B')print df Output:

    C   D

0  67  24

1  14  53

2  12  52

3  18  41

DataFrame - Insert Column

It's used to insert data at a specific location in the columns. By default, the columns get inserted at the end.

Example:

import pandas as pddf = pd.DataFrame({'A' : [21, 22, 23, 42],

'B' : [24, 23, 22, 13],'C' : [67, 14, 12, 18],

'D' : [24, 53, 52, 41]})df.insert(1, 'E', df['A'])print df Output:

   A   E   B   C   D

0  21  21  24  67  24

1  22  22  23  14  53

2  23  23  22  12  52

3  42  42  13  18  41

DataFrame - Indexing, Selection

Row selection returns a Series result whose index is the columns of the DataFrame.

Example: import pandas as pddf = pd.DataFrame({'A' : [21, 22, 23, 42],

'B' : [24, 23, 22, 13],

'C' : [67, 14, 12, 18],

'D' : [24, 53, 52, 41]})

print "\nActual DataFrame: \n", df

print "\nZero(0) Location Index Result: \n",df.loc[0]

print "\nZero(0) Location Index Result: \n", df.iloc[0] Output:

Actual DataFrame:

     A    B    C    D

0  21  24  67  24

1  22  23  14  53

2  23  22  12  52

3  42  13  18  41Zero (0) Location Index Result:

A    21

B    24

C    67

D    24Zero (0) Location Index Result:

A    21

B    24

C    67

## Using Pandas for Data Munging in Python

If you have lost track of where the last lesson went, the following recap will help you get back on track. When the data was being explored, it was found that there were problems with the data set. These problems need to be solved before we could use it as a good model. This process is known as data munging. The following were the troubles that were encountered: 

*   Some values are missing on some variables. We need to estimate the cost of these missing numbers based on the variable's position and importance.

*   Although it makes intuitive sense to have extreme values on both the variables, they need to be treated for better distribution. 

Along with these problems present in the numerical field, we must also consider the difficulties in the non-numerical areas, including Married, Property_Area, gender, and more, to examine usage information. 

Before you start working on this problem, you should find information on the internet discussing Pandas' data manipulation techniques.

### Checking for Missing Values  

First and foremost, it is important to look for missing values in the variable as most programs do not run without all the values, and even if they do, having all the values yields better results.  

This command provides the number of values that are missing in each column. Even if the number of missing values is not very high, it should still be considered as it may be spread through many variables. These can be estimated and added to the data. You can learn imputation techniques from various sources on the internet. 

Filling Missing Values in LoanAmount 

There are many ways in which you can provide missing values for the loan amount. The easiest way to do so is by replacing them with the mean.  

The other method includes building a supervised model for learning that will predict the loan amount based on the value of other variables. This can then be used with other variables as well.

The primary purpose at the moment is to bring about the various steps in data munging. The most rational method that lies in between these two extremes, whether a person is self-employed or educated, is combining them to give us an estimate of the loan amount. 

This can quickly be done with the help of a box plot to check for the validity of the trend. When we find some variation in the value of the median loan amount in each group's case, this can be used to impute the value. 

Following a few more steps, we can now create a pivot table that will provide all the median values for each group. This helps us to understand the values of the Education and Self-employed features. We can then define the function that will ultimately help us to return the values on the cells and help us to apply it to the missing value in the loan amount. 

### Treating Extreme Values in a Distribution

First, let us analyze the Loan Amount category as it is possible for people to apply for higher loan amounts depending on their needs. So we should treat them as log transformation that will help us to nullify their effects rather than using extreme cases.

This will help us to make the distribution a lot more familiar and curb the effects of the extreme values to a considerable extent.

Now consider the Applicant Income category. One action that can be made is that some applicants may have a low income but strong support from a co-applicant. So both the incomes can be combined and then you can perform log transformation on it.

Doing this, we will be able to make the distribution much better and balanced than previously.

# Chapter 4: Basics of Python for Data Analysis

Why We Learn Python for Data Science

Recently Python became the number one programming language for most data scientists and there are several reasons behind its popularity:

*   It is a versatile platform
*   It is easy to learn
*   It is open-source so anyone can download it
*   In data science, Python is becoming the most common language 

## Why Do We Use Python v.3 And Not V.2 |?

Python V.2

*   This was first introduced in 2000 and remained until it was updated in 2015\. This version of Python is fantastic for beginners.
*   Today you may have found many third-party libraries in Python V.3, but there are still some modules that only work in Python V.2.
*   There are some features in Python V.3 which have backward compatibility and work fine in Python V.2 .  

Python V.3

*   Python V.3 is much cleaner than Python V.2, which makes it more user-friendly.

Most of the previous versions' glitches and bugs are fixed here, which is why the coder will be able to build a strong foundation for the future.

*   It's undeniable that Python V.3 is the future. It is a human tendency to leave previous things behind and move forward with new versions. Since the last release of Python V.2, most data scientists now use the 3x versions of Python.    

There is no clear answer to the above question, but shifting between the programming language versions is just a factor of time. What matters is learning the language; other than that, you can choose any version you want. 

## Data Structures of Python

*   Lists-  This one is the most versatile data structure of Python. Lists can be easily denoted with any list written within the square brackets and each item separated with a comma. It can contain different types of content. 
*   Tuples-  Tuples defines multiple values in a comma-separated list. Lists are mutable (which means they can be changed), but tuples are not, which is why in processing, tuples are faster. 
*   Strings-  In Python, quoted statements are strings. These can be easily defined with single, double, or triple inverted commas. \ is used as an escape character of the string.
*   Dictionary-  Dictionary is a bunch of unordered key:value pairs. Within one dictionary, every key pair is unique and can be used as needed. The pair of empty braces denote an empty dictionary.    

## Data Analysis in Python Using Pandas

There are several useful libraries stored in Python and the process of importing them is straightforward. NumPy, Matplotlib, SciPy, Scikit Learn, Statsmodels, Pandas, Seaborn, Blaze, Bokeh, SymPy, Scrapy, and Requests are some of the libraries that are quite famous among data scientists. 

Pandas is the most useful ones among the others. Among many other reasons, Pandas is one reason for the increased use of Python in data science. This library provides extensive means of data analysis in Python. While working with Pandas, load, process, etc., tasks become very convenient. One of the Pandas high performances is the blackened source code, which is solely written in Python or C.

Another advantage of using Pandas is, it has several methods for data filtering. The list of Pandas' utilities is also quite extensive so that the input or output operations can be easily performed.

In short, Pandas is a powerful, fast, flexible, and user-friendly data analysis and manipulation tool. And the most crucial part is, it is built on the Python Programming language.

## Data Science Using Python: Start Instantly

Data science uses methods that provide some processes and techniques to summarize knowledge from raw data and solve problems. The algorithms provided by Data science are significantly beneficial to increase company profit. The companies use most of the data to gain insights into business and enhance their processing ability.

With the help of the following tutorial, you will learn coding in Python. The coding will work as a strong foundation to help you learn more languages in the future. 

## Read the Tutorial Carefully

### Anaconda

By installing the Anaconda distribution, you will also get significant libraries like Python, Jupyter Notebook, etc. While downloading Anaconda, just keep it in mind that you will need Python3. 

### Jupyter Notebook

Jupyter notebook is a lightweight, integrated development environment that is used by most Data Scientists. You can also call it an advanced text editor. 

When you downloaded Anaconda, the Jupyter notebook was downloaded automatically. To open it, you can either right click the command Jupyter notebook in the Command Prompt, or launch it from Anaconda's Navigator application. 

### Open New Notebook

First, create a folder where you want to save your notebook. Remember, all of your datasets must be kept in that single folder for your benefit during any coding. 

When your Jupyter notebook has opened, navigate to the "New" button at the top right corner. Click on it, and a new notebook will be opened. Now you will see a blank canvas in your default web browser.

### Math Calculations

It's time to write some codes. You can start coding with some math calculations. One thing that is extremely good about Python is, it is a versatile platform that can easily be used as a math calculator.

To activate the code cell, click inside the cell in front of you and press Shift+Enter. 

*   Start by importing math module
*   You must know if your math functions all math constants, like math.sqrt() or math.pi, calculate specific python problems. 
*   To get answers to questions like three to the power five, write 3**5. 
*   Write texts or comments followed by a hashtag (#)
*   To print more than one calculation in one output, use the print (…) function. 
*   Store things in objects (variables)

Write a message surrounded by quote marks to display any sentence. There are many more critical points about Python, which you will learn as your coding days will pass. Additionally, you will find bundles of codes stored into libraries that you can import as per your requirement. 

### Data Importing

Anaconda contains several libraries from where you can easily import specific coding, which is why, at first, we recommended installing Anaconda. 

In the new cell write, 

import matplotlib.pyplot as plt

import pandas As pd

%matplotlib inline

from sklearn.linear_model import LinearRegression 

*   Here we chose to import the panda's library, followed by the alias of pd. With the help of this pd, the library can be evoked. 
*   Then you can see we used the import command again to import matplotlib.pyplot. Here the pyplot module was chosen from the matplotlib library. The Matplotlib library plays a massive role in Python; this is the prime plotting library here.

Now in this tutorial, we have only selected a part of the library with the plt module.

*   Now you must have lots of confusion with the %matplotlib inline command. It's nothing but a specified command for the Jupyter notebook, giving the notebook command to display our plots. Another reason behind this command is, it shows the plots inside the notebook rather than displaying it in another window. 
*   Next, you can see, the basic linear regression algorithm is imported from the scikit-learn. Scikit-learn contains a lot of algorithms from which you can easily choose one .  

You will find lots of excellent libraries here that are quite famous and beneficial in data science. 

### Importing Dataset

With Python, you can work with databases like SQL, CSV, and Excel. Here we are going to give you an example of an excel dataset file. 

First, download a dataset and save it to the same folder where you saved the Anaconda distribution first. 

When your downloading has completed, write the code followed by an object named df (short form of dataframe). The code is, 

df = pd.read_excel( 'mydata.xlsx')

Now your data set has been imported. To take a sneak peek of what's inside the database, simply run the code. 

df.head()

You will be able to see five observations from the dataframe. If you feel like practicing more and more with datasets, then you can easily download as many as you want. 

### Exploration

Now it's time to explore the plots. But first, we are not going through the whole exploratory analysis phase. We will just run our eyes over the distributions of our variables.

Here we have started with the X1 variable. Write plt.hist( df.X1 ), and it will show you a histogram. 

Generally, functions like plt.hist() have several parameters that you can pass to them. With these parameters, you can control things like the color scheme, the axes, the number of bins, etc. You don't have to remember these parameters because you can easily predict things and complete the coding automatically as you gain experience. 

### Clean the Dataset

Though the datasets you will download are very clean, you may still find some missing values. You can check with just a little coding, type:

 df.isnull().sum()

In detail:

*   df is the short form of dataframe and this object stores data in Python
*   .isnull() is called a function in Python. This function searches cells with missing values, and if there are any missing values, it shows True. 
*   .sum() adds up the missing values together. With this method, you can generally sum up any numbers.

### Features

Now we are going to learn about engineer features. Most data scientists are quite in love with this part because they can apply their domain knowledge and create completely new features for input or variables.

Before going into complicated variables, let's see how dummy variables are created here. 

You can choose to create either numerical variables or categorical. If you take education as an example, then numerical refers to the numbers of academic years, and categorical refers to primary school, high school or college or undergraduate, postgraduate, etc. 

If you talk about Glazing Area Distribution and Orientation, they are categorical.

2 == 'north',

3 == 'east',

4 == 'south',

5 == 'west'

The above encoding is basically four integers.

To simplify the whole thing, you can create temporary dummy variables. That's how you can directly refer to the four separate classes of X6\. Write:

df = pd.get_dummies( df, columns = ['X6', 'X8'] )

Run the code and repeat the same with X8.

### Develop an Easy Model

Yeah, you read right. You are all caught up and ready to make the model. But always keep it in mind that this tutorial is written in the simplest possible way. So you can use it to train yourself and practice. Solve simple problems with this coding and start your journey of learning coding and training models.

First, split the dataset into two separate objects. Just predict simple things with the model in the target variable. 

Separate the input features and target variables in Python.

# Target variable

y = df.Y1

# Input features

X = df.drop( ['Y1', 'Y2' ], axis = 1

*   .drop() is a dataframe method. 

Now you are all set, let's get a model ready. 

At first, compute the model instance. If you aim to train another model and also compare the other one with this, you can get the job done with a separate instance;

model_2 = LinearRegression ()

After that, use a fit () method, write input features and the target variable and pass the features as parameters. 

This is most of the part of the basics you need to know before creating a model. And now you can call yourself a data scientist. In the end, we can confidently say that the above tutorial is a great place to start.

## Using Matplotlib

One of the most popular uses of Python is for data analysis. Data scientists want to visualize data to convey their analysis results. Matplotlib is one of the most popular data visualization modules and yet very simple to implement visualization.

We will cover three basic plots here – Line, Bar chart, and Scatter plot.

Installation and Getting Started

To get Matplotlib, you can download the version compatible with your Python from Matplotlib.org. The easiest way to install Matplotlib is by installing it through a package like Anaconda Distribution (a platform for data analysis and scientific computing).

You can find more information on the below link.

[https://matplotlib.org/faq/installing_faq.html](https://matplotlib.org/faq/installing_faq.html)

We can code our program in different IDEs like Jupyter, Spyder which comes with the Anaconda package.

We can use matplotlib with other libraries like NumPy, pandas, SKlearn for data analysis and visualization purposes.

Note: All the coding (screenshots attached) is performed in Jupyter Notebook using Python 3 kernel .

Import pandas, matplotlib, and NumPy libraries

Pyplot is a sub-library of matplotlib and is used to plot the data.

![](Image00001.jpg)

With the code above, we just imported pyplot from matplotlib, to plot the data.

Line Graph

We need data points for plotting. Let's take a simple one

![](Image00002.jpg)

plot takes various variables. As of now, for plotting purposes only, we have taken x and y.

show method displays the plot like below.

![](Image00003.jpg)

The above graph is very basic and does not provide any useful information.

Let's see at one more example where we can decorate the plot.

![](Image00004.jpg)

After running the above code, we get a plot like below.

![](Image00005.jpg)

The style package adds support for easy-to-switch plotting "styles". Here we have used the ggplot style. You can import the style package from the matplotlib library as below.

![](Image00006.jpg)

The color of the line is set to red using the color parameter.

The X and Y axis are labeled as 'Year' and 'Population in millions' respectively using xlabel and ylabel .

The title of the plot is set using plt.title

Plotting Multiple Lines in the Same Graph

Multiple lines can be plotted in a single graph as shown below.

The point to note here is, we have called plt.show() at the end. If one wants to plot multiple lines in a single graph, you have to call plt.show() only once. We can specify which line represents what type of data by using the label parameter of plt.plot() and using plt.legend() after plt.plot()

![](Image00007.jpg) After running the code, we get a plot like:

![](Image00008.jpg)

Bar Chart

Bar charts are useful for visualization of counts or summary statistics. We will use the same example of the population of India used in the bar chart.

![](Image00009.jpg)

We can specify the width of bars using bar_width. This is a positional parameter. All other parameters are the same as line graphs. After running the above code, we will get a bar chart like below:

![](Image00010.jpg)

We can also plot 2 bars side-by-side for comparison purposes.

For the second bar, we have added bar_width to index. By doing this we will get two bars side by side. You have to choose appropriate bar_width so adjacent bars do not get overlap.

After running the above code, we will get the following bar chart.

![](Image00011.jpg)

Scatter Plot

The Scatter plot is very close to the line plot. The only difference between line and scatter is that the dot points are not joined by a line in scatter plot.

Below is a simple example of a scatter plot used to plot the cosine function.

![](Image00012.jpg)

After running the above code, we will get the below scatter plot.

![](Image00013.jpg)

For the below example, we have randomly generated values and used them as data points.

![](Image00014.jpg)

After running the above code, we will get the below graph.

![](Image00015.jpg)

Here we have to note that the color parameter is automatically mapped to a color scale.

# Chapter 5: Metrics in Python along with Demo

The terminology like 'gauge,' 'mean,' 'upper90' and 'counter' are integral parts of Python metrics. These are the parts of network applications that one needs to learn to use metrics in their programming. The three crucial parts to comprehending monitoring include the following:

*   What is it?
*   What is the use of no metrics at all?
*   How can we refrain from using metrics the wrong way?

Before we get a head start into this chapter’s main topic, let us get to know the prerequisites as far as the software is considered. You will be required to have docker-compose and docker installed to play with the demos that we talk about here. All the demos are available on GitHub. Before we understand the topic, we need to understand why the need for monitoring arises and where it arises from. One needs monitoring for the following reasons:

*   To realize the difference between usual and unusual system behavior and services
*   To perform the planning of capacities, and to scale down or up
*   To work out troubleshooting methods
*   To realize the changes and the way the software or hardware influences the working of the system

*   Altered behavior of the system as a reaction to a particular measurement

## Changes when a System shows unusual Behavior

## What Are Metrics And How Many Types Of Metrics Are There?

In Python's language and for our use of the language, metrics define a value that has been observed to represent a particular quantity at any particular point in time. Some examples of metrics include the following:

*   The total number of attendees at an event
*   The total number of likes on a post
*   The total number of times an item was searched
*   The total number of users that have signed into a system
*   The total number of people reading an article online
*   The total number of time you did not find the data you were looking for in the system.

These counts represent a specific value, and these values are broadly called metrics under Python's language. The metrics can be classified into three categories based on their characteristics. They are:

## Counters

Suppose you have made a post on your account on a social media platform or published an article.

You wish to keep a tab on the number of views, likes or hits the link receives. This number of views, hits, or likes can only show an increment in the number. This metric is known as a counter.

A counter determines a number that starts at 0 and shows an increment over the time the post or the blog article exists on your social media handle. If you represent a counter graphically, it will be a constant upward rising curve where the metric is always shown to increase. 

## Gauges

Let us consider the same blog article or the social media post you have put up on your social media account. In the place of the total number of views, likes, or hits, you wish to keep a count of the number of hits your blog article or post receives per day. This number could either increase or decrease. Thus, it is a variable and is commonly known as a gauge in the Python language. Graphically representing a gauge, it has no fixed path concerning the time axis. However, the gauge metric has a ceiling as well as a floor in a particular time frame. 

## Histograms or Timers

Histograms or timers are metrics that keep track of the observations which have been sampled over time. It is nothing like the gauge or the counter as it does not showcase a net upward or downward trend of data. The fundamental difference between a gauge and a histogram is the purpose for which you require the data. We will understand this more clearly if we visualize a histogram curve that shows latency data over the two axes.

This metric is called histogram by Prometheus and timer by StatsD. To understand the use of the metrics mentioned above, we need to understand the demos in Python. 

Calculation and the Report of Metrics in Python

## Demo 1

Before we understand the calculation and report of metrics, what is Demo 1? Demo 1 is nothing but a standard web-based program that has been coded using the Flask framework, and it is used to represent the calculation and the report of the metrics. We use the Demo 1 program or code to make a calculation and report particular report latency.

The app.py program or application can be found in the src directory with the pathname src/helpers/middleware.py. When the programmer calls the setup_metrics() from the application, the function named start_timer() must be configured. This must be called before a request is processed; the function named stop_timer() is called when the request has already been processed.

However, in this function, we use the timestamp to note down the operation's time for the request to be carried out where time is measured in milliseconds. After this, the function named docker_compose in the directory for demo1 begins the web application. Following this, the client part of the application makes several requests meant for the web application. Following this, a src/metrics.csv file is created along with two columns - request_latency and timestamp. There are precisely two things we can learn from this file.

They are: There is a lot of data that has been produced. There has been no observation as far as the metric is considered to have typical traits associated with it. This typical trait is a characteristic of the metric. If no characteristic is related to metric observation, it will be difficult to tell which endpoint of HTTP the metric is attached to. Alternatively, it will be difficult to tell which computer or access node the application had generated in the first place.

Use of Statistical Tools in Python

The metric system in Python uses statistical tools we had used in high school to analyze various data and situations so the application may carry out the task successfully. The tools include the following:

### Mean

Mean is also known as the average total of numbers. The sum of the numbers is divided by the number of observations. For example, the mean of 4, 5, and 6 is the sum of the three numbers, 15, divided by the number of observations, 3\. Thus, 15/3 = 5.

The mean of 4, 5, and 6 is 5.  

### Median

Another statistical tool is the median, which is slightly different from the mean. The median calculation involves the central number among the total observations, arranged from the least to the highest number in ascending order. The order can be the opposite as well. This means that out of three numbers 4, 7, and 11, the median is 7.

The calculation of the median is a longer process than that of the mean.

### Percentile

Percentile is used to denote the percentage of observations lying beneath it. It is a relative parameter that measures one constant's performance compared to the other variables or constants. On a general basis, it is supposed to tell you how the number concerns the other numbers. The percentile can range between 0 to 100.

Putting things more interestingly, the median which is 7, has a percentile of 50%.

A few monitoring systems denote the percentile measure as upper_Xin, in which case X is the percentile, and the upper 90 is the data at the 90th percentile.  Quantile

A q-quantile is a metric allocating position to the ranks qN where N is a set of numbers. In this case, the value of q ranges from 0 to 1, where both the numbers are included. The median value in terms of quantile is 0.5.

What is the difference between quantile and percentile? The quantile q is corresponding to the measure of the 100q percentile. 

### Histogram and Cumulative Histogram

The histogram is a model that showcases the observed data. It functions based on the implementation of specific monitoring systems. Statistically, histogram categorizes data and pushed them into categories, which are known as buckets.

Let us take the example of your blog where you wish to find out the age group of the people going through your blog. Having a fuller idea of your user's data, you can plot the histogram points, which shows you a cleaner outcome graphically.  

However, a cumulative histogram is where the count of every 'bucket' is inclusive of the count registered in the classes of previously recorded. This assembling of total count shows on a histogram where the set of data looks neater graphically. In Demo 1, we understood the need for statistical tools in the data that is being generated. Along with the metrics, another essential part of the game is statistics, as it helps one record the overall experience of a person. In the Demo 1 procedure that we saw above in the working of the latency report calculation and report, only a few characteristics have been identified concerning the request at hand. These characteristics include:

*   The endpoint for the HTTP
*   The method of the HTTP

The node or host of the identifier on which the request is running. On assigning the characteristics to the observation made using metrics, we can gather some context on the metric and it's working. In Demo 2, we can learn about the addition of characteristics to the metrics.

## Demo 2

The file src/helpers/middleware.py is used to write several columns to the CSV file. During the writing of this particular demo, we have used random and unrelated IP addresses as the node IDs during the metrics report.

Furthermore, on running the docker-compose up for demo2, the CSV file shows as a result of many options in columns.

CSV files can be analyzed with the use of pandas. When the user runs the docker-compose up the file, it takes a print of the web address or URL, which is, in turn, used to open a Jupyter file session. The user can upload the notebook for analysis.ipynb in the Jupyter session and can access the CSV file in the Pandas dataframe. In this code, the index_col shows that we wish to use the timestamp call to action as the index.

The user can also perform the aggregation and regrouping based on the columns representing each character that we add. 

What be Monitored?

In the software system or a code, there are quite a few variables as well as constants. The variables change their value throughout their life in the code. The code that runs in a framework or system changes the software system variables as well. Thus, this is a classic example of something going wrong when you have more data to handle.

Some essential operating system metrics have been given below:

*   Usage of System memory 
*   Usage of CPU 
*   Usage of Disk Usage
*   Usage of File Descriptor.

Apart from this, the other metrics depend on the software application.

### Network Applications

In case your code has been written for a network-based application, it will have the purpose to offer help to clients and chat with them. The essential metrics here are:

*   The total requests that are registered – counter
*   The number of errors yet to be handled – counter
*   The latency of request – histogram/timer
*   Time queued in case the application has such a system – histogram/timer
*   Queued size in case the application has such a system – gauge
*   Usage of threads/Worker processes – gauge

These metrics are used to track the behavior of the services and communications with the client. The most important ones are the total number of requests, response time, response status, and request latency.

HTTP Backends of the Web-Based Application

The HTTP applications are ones that should use monitoring above everything else. Additionally, they should also use and keep granular data on the total amount of non-200 HTTP bunch of statuses gathered using all added HTTP status codes. In case your web-based application has a log-in or sign-up availability function, it should also have metrics for those.

### Long Processes

The things that fall under long-running processes are task-queue workers or consumers such as RabbitMQ consumers. These are not technically network servers, but they work in such a manner that they pick up a particular task and work on it to process it. Thus, it is vital to monitor the total number of requests processed and the request latency for each process. It does not matter what the type of application may be; every metric should follow with its suitable metadata that comes attached to it. 

### How to Monitor in a Python Application

There are two processes to integrate monitoring into a Python application. They are:

Update the calculation to process and report the metrics

Make an infrastructure for monitoring, which keeps the metrics used in the application and allows the complaints or queries to be made against them. Users often use context managers, decorators, as well as middleware for the use of network applications to calculate and report the metrics. In both the Demo1 and Demo 2, the use of the Flask application has been made. This will help you understand what a metric type could be in a monitoring system. Furthermore, you can also monitor some of the essential components of the application using these metrics.

# Chapter 6: How to Build a Predictive Model in Python

After the data has finally been made useful for modeling, we will now look at the various Python codes that will help us develop a predictive model based on our data set. The most common library used in Python to solve this function is Scikit-Learn (sklearn). 

All the inputs and numeric must be converted to a categorical variable and the missing values need to be filled in the data set. Then we will have to import the required modules. After the test, the generic classification function is defined, which takes a particular model as an input, determining the cross-validation and accuracy scores. The details of the coding are not required in an introductory class like this. For a detailed analysis of algorithms and Python codes, you can check online articles. 

## Logistic Regression

The first model that will be made is a Logistic Regression model. One way to do so will be to write all the variables into the model itself; frequency results in overfitting. If you take all the variables at once, it may lead to the model understanding the various complex relations only specific to the data set itself. It will not generalize it in other circumstances. On the other hand, we can provide a crucial hypothesis and increase accuracy by adding more variables.

## Decision Tree

This is the next method that is employed for making a predictive model on a data set.

This method generally provides us with higher accuracy than the Logistic regression model. We can also increase the result by adding various variables, and the cross-validation error may go down, which leads to a model where the data is overfitted.

Random Forest

Random forest is a critical algorithm that will help you to solve the classification problem when it comes to making a model with a data set. One of the main advantages of this algorithm is that it can work with most of the features, and it also provides a feature importance matrix used to select various features.

Make a Model with the Data Set

Now that you understand the various steps required to start with the problem in Python using the Pandas library. Now, you finally make a model with the data set after smoothening extreme values and munging missing data, and you are now ready to work on some problems that will help you further sharpen your knowledge.

So if you are ready to take some exciting challenges, here are some projects:

*   Find data on food demand forecasting and then predict the demand for various means for a particular mail delivery company.
*   Find data on HR analytics and then identify those employees were most likely to get promotions and those whose job position means to be terminated.

*   Find data on the number of upvotes and check the number of upvotes for a particular question asked during an online question and answer sequence in a virtual platform. 

These problems will allow you to expand your knowledge on Python and use it in daily life scenarios. 

Python is one of the best tools available for coding and has now become one of the most popular coding languages for data scientists. The reason why it is so popular is that not only is it easy to learn, but it can also be well integrated into existing tools and databases. 

Learning Python will help you perform data science projects and even help you achieve the full life cycle of these projects. It is much more than coding and requires your full attention in reading, visualizing, analyzing, and finally making fruitful predictions with the data set you are working on.

Data Science and Metrics with Python

When you want to calculate your company's exact metrics, you would need something more than a calculator, specifically a programming language, to keep the records and predict the data in your system. The first and foremost step you need to take is to calculate the exact revenue, income, and expenditure every month. The following chapter will help you know the exact way of using Python in places where necessary.

*   Monthly Revenue: Various Python programs would help you know the exact monthly revenue you have to work with.

Here, you can deal with the exact information on customer IDs, Unit prices, quantity sold, and the invoice dates on which the items were sold. You can use Python to keep track of the above points without much effort at all. It would also help you form a line graph to understand the company's revenue system without even going through the details.

*   Active Customers: Every business deals with some permanent customers pr those who buy often. A significant part of income and revenue comes from these active customers monthly. You can predict the percentage of income in the upcoming months or calculate the details of income in one particular month by counting on these active customers. Python programs would help you take out the list of these sources of fixed incomes and form a graph.
*   Quantity Field: One of the essential points you should keep in mind while dealing with the metrics is to keep a monthly record of the monthly orders. Some months your business might do well, and it might suffer from a loss in the others. If you use Python to find out the quantity field or keep a record of every day orders month-wise, it will help you take out the profit or loss metrics at ease.
*   Per Order Revenue: When you are taking out the metric in your business or company, you should record the monthly Revenue per order. Python would help you track the Revenue per order and predict or calculate the amount of profit per order in no time. You can form a bar graph at ease with Python to find out the revenue details per order monthly without going through the details.

*   New Customers: If you want to find out the metrics on company progress, then nothing would help you more than details of the new customer gains every day. A line graph with Python to keep a record would help you know your business or company's credentials. The new customer base of your company also marks the increment in income and eventually gives you an idea or estimate to predict the monthly revenue with Python.
*   Retention Rate: One of the most critical and essential parts of company metrics is the monthly retention rate. The retention rate of customers in a company indicates the improvement or downfall of the company. With its metric bars and programming language, Python would help you know the points of further improvement or investment for betterment. 

## Data Prediction and Analysis

Only dealing with the metrics is not enough. You also have to take some action based on data science metrics. This part of data science is considered to be the analytical part. In the following section, you would know how to take action based on analytics.

*   Arrangement of Customers: You already know how to keep a record of your company's customers from the previous section. Now you would have to divide the customers according to their investment in your company. There are mainly three types of customer divisions: the high, mid, and low-level customers.
*   Judging Monthly Data Analysis: From the above part, you have already taken out your company's monthly expenditure and income.

At times, when you suffer a loss, Python's record and graphical representation of the records would quickly help you understand the flaws in your company. Such a system would help you push your limits from the next month. It would also help you fix your company's flaws and improve the ratio from the previous month's records on Python.

*   Customer Judgment: After bringing about a positive change in your company's atmosphere or product, you can ask for honest opinions and reviews from the customers. Bring about every possible change in your company to make it reach the peak of success in no time. It would help if you were open to suggestions from the customers as well. Python programs can help you determine the outcome of the recent changes in your company by forming graphs.
*   Use Python: The most crucial role which Python plays in your company is by keeping records, retention rates, new customer gain rates, etc. Feature engineering based on customer needs is necessary too. The relatable features for the company based on the Python graphs from previous months and the current month would help you understand the basics at ease. You must train yourself and the company employees before bringing about a change; if you feel it is positive for the company, you can continue with it without any hesitation.

You will be able to handle your online business or site properly on knowing the analytics and metrics using data science. In this book, you will come across ideas on data science analytics and metrics using Python.

# Chapter 7: Income Increment using Data Science with Python

Have you ever imagined doubling your income using data science? Yes, you heard it right! Now you can boost your income rate at ease without much effort using data science. Data science provides an array of streams and options to find various aspects of your source of income. The streams do not focus on one point but several points equally. You will learn about the details of different ways to boost your income in the following chapter. Let's take a deep dive into the chapter now!

## Search Options

When it comes to boosting your income in less time, the first and foremost thing which you should do is to perform some searches based on your needs. You can search for various job options related to data science projects. Such searches would not only provide you with job options but also widen your knowledge of data science projects to boost your income. You would know different facts on data science streams and automatically push your limits with data science. Companies working with data science analytics would offer you job opportunities because of your knowledge on the subject. The more you search, the more you get. So doing searches to look for better job opportunities and increasing your knowledge on the subject can easily increase your experience and knowledge on data science that would opt the companies to seek for you and your work.

## Churn Prediction

One of the most important points in increasing growth in the company and increasing income is predicting churn beforehand. When you have a good customer base for your company, then you should focus on retention soon. The customers in every company keep on changing with time. You cannot expect the same customer base to stay intact forever. Some will come, and some will leave. But your target should be on how to keep the customer base intact. You need to think first if the customers get what they desire from your company, then they would not leave, but if they do not get their needs, then they would leave anyway.

You have to find out the data science for the customers and fulfill their demands before they leave. The attrition rate in a company cannot be nil even after giving your best, but you should at least try to keep it low. The first step towards decreasing the attrition rate is to find out the needs of the customers. According to the needs of the clients, you can easily match what your company can offer them with Python. You have to find out the flaws in your company and work on them for improvement.

You would not be able to decrease the churn if you do not work on the above points. Python can be of great help to predict the churn rate beforehand, and using the prediction graph with Python can help you understand the Churn prediction with ease. Churn prediction models with Python can also be of great help.

## Churn Categories

The churn features are of two types, mainly categorical and numerical. The categorical features consist of various categories like gender, streaming, payment modes, etc. At the same time, the numerical features in churn consist of tenure, monthly charges, and total charges. 

*   Genders in churn categories are one of the most important points. Your company does not stay focused on only one gender. It is for both males and females. It is clear that females or males would not churn alone. But according to the statistics data science, the female customers tend to churn more than the males. So the focus of your company should be to impress the females more. Python can help you predict the churn graph with gender churning at ease.
*   Internet service is another factor. People use different internet portals and you can easily use Python to determine which internet service users tend to churn out more usually. When you find it, you can divert some focus on those customers to decrease the churn rate from those internet service portals.
*   Contracts play a pivotal role in churn prediction in data science companies. You should be careful and wise with the contracts of your company while offering goods and services to the customers. If the customers find your contracts satisfactory and interesting, they will not churn out irrespective of gender and internet services. Your company should have enough contracts to attract customers. The lesser number of contracts leads to loss of customers and clients of the company.

The contracts should be such that the customers find them quite reasonable Such tips can be of great use to decrease the churn prediction rate with Python's graph. 

*   A lot of churn prediction depends on the payment method. The payment method decides whether your company would have a strong customer base or not. If the customers do not get any profit from staying or using data science from your company, then what is the point of staying and sticking with your company. You have to keep your payment method such that the customers find it quite affordable. The payment method can make a difference of about 30% in your company's churn prediction.

Python's graphs can be of great help to the churn prediction for a numerical feature like tenure. The higher the tenure graph goes, the lower is the churn prediction or company loss rate. If your company can arrange for some good tenure for the customers, then it is obvious that they would stay intact in your company without much variation. Monthly and total charges of a company work similar as that of tenures. Even the monthly and total charges decide a lot about the customer base and spread rate of the information of data science at ease. The more the monthly and total charges of your company, the lesser the churn prediction of the company. 

The above facts can easily help you increase the profit of your company and decrease the churning rate of your company.

## Data Science and Python: The Essential Relationship

Many studies have repeatedly proven that Python is the favorite coding language among data scientists. It is an easy to use language that has good availability of a library and stellar participation from the community. It has often been seen that projects that have an inactive organization often fizzle out because of the lack of updates and maintenance. However, this is not true at all for Python. At the same time, Python is straightforward to learn the syntax angle. It has an extensive library, a very active community that results in the interaction of data science and Python. Python is hence the best programming platform that is available to data scientists as it is adaptable with emerging technologies like machine learning and data science itself. Those who work in the data science department do not want to be slowed down by programming languages that are too complicated. This is where Python becomes handy.   

## Learning Python for Data Science

When you want to learn Python that can be applied in data science, you will need to begin with a course that will allow you to not only learn at your speed but at the same time, encourage you to write your codes and become an active member of the Python community. However, merely learning Python as a part of a course is not enough; you also need to develop a range of soft skills that will allow you to become successful as a data scientist. Other than these, there are also some technical skills that you can learn along with Data science which is complementary to one another.  

Step 1: Learning the fundamentals of Python

When you begin your journey in Python and data science, you need to start learning the fundamentals of not only Python but also data science. This will include fundamental coding using the Python language as well as an introduction to data science itself. In this regard, there is a particular tool that you must begin using in your initial days of Python, which is known as the Jupyter Notebook. This tool comes  with Python libraries, and will help you to learn both the programming language as well as data science.  

It is also imperative for you to join our community when learning Python. Some people do not understand the importance of getting associated with the community and its impact on learning Python. However, what people often seem to miss out on is the fact that when you join a community, you surround yourself with those who have specialized or are at a similar level learning Python. This increases the opportunity of learning as well as creates a chance to get notified for any job openings that are available in the area. 30% of employment that takes place in the data science department are from human resource referrals. Hence, you need to consider joining a community.

Another important skill that you can develop along with Python that will help you in learning data science is Command Line Interface. This guide will enable you to run various scripts more effectively as well as quickly. This, in turn, allows you to test programs at a faster rate and hence work with more volume of data. 

Step 2: Get practical knowledge by performing short Python projects

Programming depends vastly on hands-on training, and you need to start building your own mini-projects in Python. Although this may seem like a daunting task, it is relatively easy for even those at a beginner level to start working on small Python projects. Here are a few ideas that you can take as guidance to create your Python projects: 

Analyze and track your spending habits on Amazon or other online shopping portals : This is a fun little project that will help you to practice not only Python but also Pandas while at the same time providing you with relevant data on your personal finances which is always motivating in nature.

Try a guided project:  No matter which Python community or learning group you join, you will always find a host of interactive Python projects that you can work on. These projects are available for every skill level and use actual data. There is no problem if you get stuck here and there because you will always have guidance in completing the project. These projects have versatile challenges that will help you to develop and use your skill in the best manner possible.

Analysis of survey data:  You can find a vast majority of data from various surveys online; you can even use your own survey data from a beginner project. 

There are many more ways in which you can enjoy programming in Python, let using the calculators and an online game or even getting weather data from Google in your city, which you can then further analyze.

What's more? You may also try your hand at building elementary applications and games that will help you to get adjusted with the nitty-gritty of Python. If you are genuinely motivated, there is no shortage of data or opportunities that you can use to have a career in Python. These mini projects will help you to learn to program and build a solid idea of the various basics that will only enable you to learn further in your career. You can also try building your experiential data with the help of web scraping. Not only will it help you learn Python programming but also is useful for getting data in the years to come.  

Step 3: Familiarize with Python data science library

One of the biggest advantages of using Python in data science is that some libraries will help you to get the job done in no time at all. Three of the most important libraries that are used in Python include NumPy, Matplotlib, and Pandas. Some of the most important Python libraries that are useful in data science and their description are as follows: 

Matplotlib:  This is basically a visualization library that will allow you to generate charts quickly and easily from your data set.

NumPy:  This is a library that makes the use of several mathematical and statistical operations easier. It also provides a basis for various features in the Pandas library.

Pandas:  This library has been specifically created to facilitate working with various data sets. This is one of the most important libraries for several python data science workers.

Scikit-learn:  This is the most critical library available in Python for machine learning. 

In short, NumPy and Pandas while Matplotlib is essential for visualization of these data and turning them into graphs that you can easily find in Google sheets for Excel.  

At this stage, you need to ask relevant questions where ever you get stuck. If you find that you are not able to understand something, you must make use of the affluent community of experts who are influential in the field of Python and are experts. These experts will provide you with guaranteed answers no matter what your query is. You can make use of platforms such as Stack Overflow, Quora, or any other learning group that you are a part of. These groups are generally formed with very knowledgeable and experienced personnel who will be able to provide you with all the answers you need concerning Python.  

Step 4: Build a portfolio

Building a portfolio is imperative for those who are aspiring to become a data scientist. Your portfolio must include projects that come from a variety of data sets and explore various facets of data science. The readers must find your portfolio to be insightful while also getting a look at the level of expertise you show. Some projects that you can definitely include are as follows: 

Data Visualization Project:  You need to show your skill in developing easy to read as well as attractive visualizations. This is not only a programming challenge but also a designing aspect that needs to be taken care of. However, if you can strike the right balance, you will be able to create a significant impact on your readers. 

Your portfolio will definitely stand out if you can provide visual inputs that are impactful and easy to understand. 

Data cleaning projects:  If you can clean up unstructured or dirty projects, this will automatically grab the attention of potential employers. This is an essential skill that needs to be employed more often than not. If you can add this to the team, you will definitely be an important candidate. 

Various machine learning projects:  If you want to work as a data scientist, you need to show your skills in the machine learning department as they are connected. You might have to provide various machine learning projects and there are many of these, requiring different algorithms. It is hence best to showcase a few of these projects that shows your diversity.  

A very important aspect that you need to keep in mind here is that your analysis must be provided visually and in an unambiguous format. It is best to offer them in a Jupyter Notebook format which will help technical people to understand your codes. At the same time, enable those from a non-technical background to follow the charts and the written explanation you have provided.  

One thing that you must always bear in mind is that your portfolio does not need to maintain a particular theme at all times. It is more vital for you to show your diversity and a vast area of expertise. Hence always choose data sets that interest you, and then you can find a way to put them together. However, if you have a particular company or industry in mind, you should showcase such projects that are relevant to the industry in particular.

When you display such projects, it allows potential employers to collaborate to full term and unleashes all your potentials. At the same time, it shows your future employers that you are passionate about Python and hence have developed some of the most important skills.  

You need to communicate and collaborate based on your technical competence at this stage. The more real-life experience you gather, the better your portfolio becomes. Your portfolio actually doubles as a resume itself and hence has to be perfect. You must also start gathering information about beginner and intermediate level statistics, as it is vital to have a solid understanding of statistics when learning Python for data science.  

Step 5: Application of advanced techniques in data science 

Once you have covered the basics, you must develop your skills and make them even better. Data science is all about learning and getting accustomed to the new surge of material. You need to learn the advanced forces that will help you to get ahead in your game.  

You need to learn regression, k-means clustering, and classification models. Along with this, there are also some machine learning modules that you might find interesting. These include bootstrapping models as well as creating various neural networks with the help of scikit learning. You can also try programming projects that need you to create models with the use of live data feeds. Other machine learning models may also interest you.

# Conclusion

Data science is a vital part of our lives today; it exists everywhere, and most of the time you do not see it. Financial institutions, websites, major online marketplaces, social media sites, even email providers use data science every single day to improve your user experience.

Learning Python is one of the best ways to get the hang of data science. It is the preferred language, and it is your starting point. Do not rush this stage – the more you understand Python and how to code with it, the easier you will find data science.

Python for Data Science

Comprehensive Guide to Data Science with Python.

Alex Campbell

# Introduction

"Data is the new oil." That's a phrase you'll see a lot in your data science journey, and it's also true to say that being a data scientist is considered incredibly sexy these days.  As each day passes, more and more data is produced, and it becomes more imperative to find ways of dealing with all of it. Somehow, we have to make sense of it all, and the only way to do that is through the methods and tools that data science provides us.

This is a short but comprehensive guide on how to use Python for data science and analysis. You will learn how to apply machine learning and Python to real-world applications – technology, retail, science, business, manufacturing, market research, and financial, to name a few. You will see many practical and helpful examples of how modern data analysis works with modern-day problems and problem-solving.

This is a very important thing to earn because the sheer amount of data we are faced with today gives us so many opportunities to gain meaningful insight and positively impact virtually every field. This comes with its own challenges, requiring new approaches and technologies, new mindsets, and skills.

Why Python?

Because it is the easiest and most intuitive programming language, it's as simple as that. Python is widely used by data scientists the world over. Its simplicity ensures that scientists don't have to spend hours and hours learning a complex language before even getting into their data science tasks.

Python provides us with tons of useful tools for data science – Scikit-learn, TensorFlow, NumPy, Pandas, and more – making our jobs much easier and faster to do. Python is the most taught computer programming language globally, and it has one of the largest communities – whatever you want to know, whatever you are stuck on, somebody will know the answer and be happy to share it with you.

Prerequisites

There are some things you need before you dive into this guide:

*   Knowledge of Computer Programming and Python

This guide is not a guide into how to use Python – you should already know the basics before you even start on this. You need to understand Boolean operators, comparison operators, variables, lists, loops, functions, and more so. If you don't, go learn them before you start learning data science. I will not be giving you an overview of the Python basics.

You don't need to be an expert, but even the most basic knowledge can help things go much smoother. It's not even that complicated – computer programming is about nothing more than giving a computer a series of commands, telling it what you want it to do. Once your computer understands what you are telling it, it can do what it's told – execute the instructions.

And another reason why Python is used for data science is that much of what you need is already there, built-in to the programming language or included as libraries. Many times, all you may need to do is copy some code, modify it slightly and then execute it. But that's no excuse for laziness. It doesn't mean you shouldn't put your all into learning Python – otherwise, how you spot any problems? How will you troubleshoot things if error messages appear? Learning the programming language will boost confidence because you will know how it all works.

*   Install and Set Up Python

If you want to take part in this guide and try all the code examples for yourself, you will need to have Anaconda installed on your system. It's completely free and works on macOS, Windows, and Linus – follow the link to download and install it on your system – full instructions are given at the link:

[https://www.anaconda.com/download/](https://www.anaconda.com/download/)

Included in Anaconda is Jupyter Notebook, and this is the tool we will use the most. Jupyter is a notebook where your code is typed and executed, where you can add notes and text. Provided Anaconda is installed properly, you can open the Anaconda prompt and type jupyter notebook at the cursor. The notebook opens in your default browser, and you can create a new one or open an existing one.

Python also includes tools to help you study and analyze much faster, ensuring your know where something has gone wrong and what is needed to fix it.

No Math Needed!

Often, when you do data analysis, you are working with numbers and pulling insights from them. However, you do not need to be an expert in mathematics! Yes, you need decent math skills and programming, and you need some knowledge of the domain you end up working on. But you don't need to be at an expert level for any of them.

You'll come across many people who claim to be experts who can teach you all they know – be aware that many of them are nothing but fakes or know a fraction of what they claim to. Successfully finishing your project means knowing what comes next. This book will not make you an expert, nor does it claim to, but it will give you a decent basis from which to work.

In terms of mathematical expertise, you probably already know most of the common statistics terms – standard deviation, mean, etc. – and you are likely to encounter linear algebra and calculus on your data science journey. If you have time, you can always make it a side-study to learn more about these if you are really interested. It may give you a slight edge over others on your particular project, it may not.

Data science is about problem-solving at the end of the day, and your focus should be on facing challenges and working through them. Focus your attention on the core data science subjects, and you'll not go far wrong.

Tips to Learn Faster

The best tip I can give you to learn faster is to put more time into learning. Learning to program and think as a programmer does takes time. You can also make use of cheat sheets, which you can find all over the internet. Even the most experienced programmers are still learning – nobody knows everything, and this is one field that is constantly changing. Keeping up with the latest concepts and practicing constantly is all you can do.

With all that said, let's start finding out what data science with Python is all about.

Sources of image and code in this guide:

[https://matplotlib.org/2.0.2/gallery.html](https://matplotlib.org/2.0.2/gallery.html)

[http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-](http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py) [examples-linear-model-plot-ols-py](http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py)

[http://chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm](http://chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm)

# Chapter 1: Data Analysis? Data Science? Or Machine Learning?

Those three terms are commonly heard and often used interchangeably. But, should they be, or are they something completely different?

Data science and data analysis are pretty much the same because they both work towards the same goal – deriving useful insight from data and making decisions based on those insights.

Data analysis is mostly associated with data summarization tools and those finding patterns, such as Microsoft Excel. Data science is associated with coding to manage huge datasets. Data science became more popular as more data came online, from search engines, retail sectors, e-commerce businesses, social media, and more.

Tell someone you are a data scientist, and it sounds much cooler than saying you are a data analyst. The jobs are similar, and their functions overlap to a certain extent – they both generate insights and find patterns in data, both asking the right intelligent questions about the data.

So, where does machine learning fit into the picture?

Again, machine learning and data science are two terms interchangeably used because machine learning is about learning from the data. When we apply a machine-learning algorithm to data, it will find patterns and then used its learned abilities on new data.

Let's say that we want to know if a person is likely to pay their debts. We have a very large database containing details about different people and whether they paid their debts. We also have access to lots of other data from customer profiles, such as age, location, income, occupation, and so on. By applying the right machine learning algorithm, the model can learn from that data. When we add new, previously unseen data, i.e., information about a new credit applicant, the computer will apply what it learned before to that data.

Then, we could create a small program that used information, such as location, age, income, etc., to determine if a person is likely to pay their debts. That is a simple example of a prediction model.

Possibilities and Potentials

Allowing a machine to learn from data opens a whole new world of possibilities and potentials, especially predicting and optimizing data. The availability of huge amounts of data has made this possible, not to mention massive amounts of computer processing power, allowing us to use the cloud or a computer to process ginormous amounts of data daily.

Machine learning and data science algorithms are constantly being perfected, but they are already in use in search engine rankings, rooting out spam email, image recognitions, even in medical diagnoses.

## Machine Learning and Data Analysis Limitations

No doubt you have seen the news about how machine learning and data analysis can change the way we work – think AI taking over, job losses, automation, and so on. That won't happen in the future because it is happening right now. Machine learning is already changing how you do things, gathering data from social media sites, search engines, and more. With machine learning, we can do the following much faster:

*   Determine whether images contain human faces – image recognition
*   Predict whether an ad is appealing or personal enough for a user to click on it - predictions
*   Create accurate YouTube video captions – speech recognition, speech-to-text translation
*   Whether an engine or engine component will fail – preventative maintenance
*   Whether a transaction is fraudulent
*   Whether an email is spam

All of this is only possible because we have the processing power and the data we need at our fingertips. However, using Python and machine learning to analyze all this data is not magic – we can't just wave a magic wand, and it's all done! And it certainly can't be used to solve every problem.

Why not?

It's simple - the performance and the accuracy of the tools we use are almost entirely dependent on the data, not to mention our own judgment and skill.

Sure, algorithms and computers can certainly be used to provide the answers we want, but only if we ask the right questions.  Those questions can only come from a human, and it all comes down to whether we use the answers our computers provide.

## Performance and Accuracy

Data analysis is commonly used to make predictions and optimize data and results. Some of the questions it can answer are:

*   Will product demand increase over the next five or ten years?
*   What are the best delivery routes to save on costs and optimize business?

This is why improving accuracy by just 1% can result in millions of dollars in extra revenue and why a decrease of just 1% can result in huge losses. For example, a major store can use the prediction results to stock up on specific products, should the prediction say that demand will increase.

Logistics and shipping companies can plan their routes better, lowering fuel costs and speeding up delivery times.

Besides an improvement in accuracy, data analysis also ensures better, more reliable performance.  How does our analysis work on unseen data? Are there other factors we should consider when we analyze data and make some predictions? No matter what work we do, the results should always be accurate and consistent. Otherwise, the results cannot be reproducible, and it isn't scientific – it's just guesswork.

Aside from optimization and predictions, data analysis also helps us find new opportunities, and we can use our work in different fields and projects to produce results. Dig deeper into the data, and we can also see patterns and outliers. Let's say we are analyzing customer data, and the data aggregates into large clusters we can explore. We can tap into that information and see whether there are high concentrations in specific spending levels or income ranges.

Those are just a  few examples of how data analysis can be used. Next, we'll look at a quick example of how it all works.

The Iris Dataset

We'll use a real-world example to show you how it all works and the potentials that machine learning and Python have on interesting, real-world problems. The computer will use the code we provide to learn and find patterns. It will then use what it learned and apply it to new data.

Here's the code:

#import the necessary libraries from sklearn.datasets import load_iris from sklearn import tree

from sklearn.metrics import accuracy_score

import numpy as np

#loading the iris dataset

iris = load_iris()

x = iris.data #array of the data

y = iris.target #array of labels (i.e. answers) of each data entry

#getting label names i.e. the three flower species

y_names = iris.target_names

#use random indices to split the dataset into train and test test_ids = np.random.permutation(len(x))

#splitt data and labels into train and test

#keep last 10 entries for testing, rest for training

x_train = x[test_ids[:-10]]

x_test = x[test_ids[-10:]]

y_train = y[test_ids[:-10]]

y_test = y[test_ids[-10:]]

#classify using decision tree

clf = tree.DecisionTreeClassifier()

#train (fit) the classifier with the training set

clf.fit(x_train, y_train)

#predictions on the test dataset

pred = clf.predict(x_test)

print(pred) #predicted labels i.e. flower species

print(y_test) #actual labels

print((accuracy_score(pred, y_test)))*100 #prediction accuracy

Run that code and you should see this, or something similar:

[0 1 1 1 0 2 0 2 2 2]

[0 1 1 1 0 2 0 2 2 2]

100.0

In the first line of the output, we see the predictions. For reference:

*   0 refers to Iris setosa
*   1 refers to Iris versicolor
*   2 refers to Iris virginica

In the second line, we have the actual species, as indicated above and from the dataset. Note that we have a prediction accuracy of 100%, meaning we got a correct prediction on every species.

If this seems confusing, don't worry. All you really need to understand is that the model we created predicts the species. We do that by splitting our dataset into two – a training set and a test set.  The algorithm is run on the training dataset, and then we use it on the testing dataset to see how accurate it is. We can predict the species in the test set based on what was learned in the training set.

## The Potential and the Implications

That was just a small example, but it has huge potential, and the implications are widespread. With a modification or two,  that workflow can be applied to many different problems and tasks.

For example, we could use it on other species of flowers, animals, and plants. We could use it in classification tasks, which we'll see more of later, like determining whether cancer is malignant or benign, whether a person is likely to be a customer or not, and whether a photo shows human faces.

The real challenge lies in getting sufficient quality data to train the computer on – the real essence of machine learning lies in training a computer on one set of data and testing it on another, potentially using the same model on future datasets.

You can easily see why there is so much hype around machine learning and data analysis. With sufficient data, automated systems can be created to classify objects and predict events. Computers can learn to classify unlabeled images, especially in medical diagnoses and x-rays.

Data analysis used to look at past events and prepare reports, but now, we can use it to make real-time and future predictions.

In the chapters ahead, we'll take you deeper into a data analyst's mindset and look at different approaches to doing certain things. You will learn that a data analysis workflow and the process typically follows this pattern:

*   Asking questions to identify the problem
*   Get the data and process it
*   Visualize the data
*   Choose the approach you want to follow and the algorithm
*   Evaluate the output
*   Try different approaches
*   Compare the results
*   Know if you can stop – are the result good enough?

You should always determine the project objectives first. That way, you can set clear boundaries and expectations. Second, the data needs to be gathered or accessed, which we will do in the next chapter.

# Chapter 2: Get and Process Your Data

GIGO. Garbage In, Garbage Out is a term you've probably come across already in your programming journey and is commonly used in data analysis. Our data analysis accuracy is heavily dependent on how good the data is – if garbage goes in, we only get garbage out.

As a data scientist or a machine learning engineer, you will spend a lot of time getting quality data and processing it. The only way you can do this successfully is to ensure the data is in a format that data analysts can use. In terms of processing it, it must be done so that algorithms can be applied to it, which will ensure we are doing our job rights.

## CSV Files

One of the most common formats is the humble CSV file, especially when using Python for data analysis. CSV stands for Comma-Separated-Values, which means commas separate all the values in the columns.

Here's an example:

cauliflower,6.8

kale,7.2

cucumber,4.2

This is just a simple example, containing two columns but, in most modern data science projects, your data is likely to look more like this:

RowNumber,CustomerId,Surname,CreditScore,Geography,Gender,Age,Tenure….

1,15634602,Hargrave,619,Italy,Female,42,2,0,1,1,1,101348.88,1

2,15647311,Hill,608,Greece,Female,41,1,83807.86,1,0,1,112542.58,0

3,15619304,Onio,502,Italy,Female,42,8,159660.8,3,1,0,113931.57,1

4,15701354,Boni,699,Italy,Female,39,1,0,2,0,0,93826.63,0

5,15737888,Mitchell,850,Greece,Female,43,2,125510.82,1,1,1,79084.1,0

6,15574012,Chu,645,Greece,Male,44,8,113755.78,2,1,0,149756.71,1

7,15592531,Bartlett,822,Italy,Male,50,7,0,2,1,1,10062.8,0

8,15656148,Obinna,376,Portugal,Female,29,4,115046.74,4,1,0,119346.88,1

9,15792365,He,501,Italy,Male,44,4,142051.07,2,0,1,74940.5,0

10,15592389,H?,684,Italy,Male,27,2,134603.88,1,1,1,71725.73,0

11,15767821,Bearce,528,Italy,Male,31,6,102016.72,2,0,0,80181.12,0

12,15737173,Andrews,497,Greece,Male,24,3,0,2,1,0,76390.01,0

13,15632264,Kay,476,Italy,Female,34,10,0,2,1,0,26260.98,0

14,15691483,Chin,549,Italy,Female,25,5,0,2,0,0,190857.79,0

15,15600882,Scott,635,Greece,Female,35,7,0,2,1,1,65951.65,0

16,15643966,Goforth,616,Portugal,Male,45,3,143129.41,2,0,1,64327.26,0

17,15737452,Romeo,653,Portugal,Male,58,1,132602.88,1,1,0,5097.67,1

18,15788218,Henderson,549,Greece,Female,24,9,0,2,1,1,14406.41,0

19,15661507,Muldrow,587,Greece,Male,45,6,0,1,0,0,158684.81,0

20,15568982,Hao,726,Italy,Female,24,6,0,2,1,1,54724.03,0

21,15577657,McDonald,732,Italy,Male,41,8,0,2,1,1,170886.17,0

22,15597945,Dellucci,636,Greece,Female,32,8,0,2,1,0,138555.46,0

23,15699309,Gerasimov,510,Greece,Female,38,4,0,1,1,0,118913.53,1

24,15725737,Mosman,669,Italy,Male,46,3,0,2,0,1,8487.75,0

25,15625047,Yen,846,Italy,Female,38,5,0,1,1,1,187616.16,0

26,15738191,Maclean,577,Italy,Male,25,3,0,2,0,1,124508.29,0

27,15736816,Young,756,Portugal,Male,36,2,136815.64,1,1,1,170041.95,0

28,15700772,Nebechi,571,Italy,Male,44,9,0,2,0,0,38433.35,0

29,15728693,McWilliams,574,Portugal,Female,43,3,141349.43,1,1,1,100187.43,0

30,15656300,Lucciano,411,Italy,Male,29,0,59697.17,2,1,1,53483.21,0

31,15589475,Azikiwe,591,Greece,Female,39,3,0,3,1,0,140469.38,1

….

In the real world, particularly where social media. E-commerce, online ads, etc., are concerned, data could run to thousands of columns and millions of rows.

CSVs are a convenient format, and there are thousands of them online. They are structured and, with just a couple of lines of easy code, Python makes processing such data simple. The code you need is nothing more than:

import pandas as pd dataset = pd.read_csv('Data.csv')

This is a necessary step before your computer and Python can do anything with the data so, whenever your data source is a CSV file and you are using Python, make sure those code lines are there at the top of your project.

Next, the input values are set (X), along with the output files (y). More often than not, the output values are the target outputs. For example, one of the most common data science goals is to work out how certain input values affect their corresponding output values. Later, we can apply that to new input values and see if it is useful in predicting previously unknown output values.

Once the data is readable and we can use it, the next step is often to make sure there isn't too much variance in the magnitude and scale of the values. Why do we need to do this? Because values in some columns may be in a completely different league to others. For example, customer ages can run from 18 to 70, but income ranges from 90,000 to 950,000\. These two columns show massive gaps in the values. These would significantly affect the model – the income ranges may contribute more to the predictions that the model pushes out, rather than both columns being treated equally.

Scaling similar or same magnitude values is known as feature scaling and one way we can do this is to use these code lines:

from sklearn.preprocessing import StandardScaler

sc_X = StandardScaler()

X_train = sc_X.fit_transform(X_train)

X_test = sc_X.transform(X_test)

# sc_y = StandardScaler()

# y_train = sc_y.fit_transform(y_train )

What we are trying to do here is scale all our values to be of the same magnitude. That way, all the values, no matter what columns or rows they come from, can contribute to the predictions and resulting outputs.

Machine learning and data analysis often require that the dataset is split into two – a training set and a smaller test set. We need the training dataset, which is much larger, to allow the computer to learn from the data. That learning is then applied to the test set to see how it performs and how accurate the predictions are.

The code below is one of the commonest ways we can achieve this:

from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)

We imported train_test_split from Scikit-Learn, a free Python library for machine learning, and then used it to split the dataset. The most common split is 80% for training and 20% for testing.  To do that, we set the test set as:

test_size = 0.2

The random_state may be whatever value you want so long as you use the same value consistently throughout the project.

While 80-20 is the most common split, you can use whatever ratios you want. Some programmers choose 70-30 while others choose 60-40 – it all depends on what your project requires. Just bear in mind that your training dataset must be large enough to provide the computer with sufficient meaningful data to learn from.

This is why the more data you can use, the better, as it tends to ensure the learning is more accurate. With little data, your system may not be able to spot patterns, and the algorithm we apply to the date may overgeneralize. This will result in the algorithm not working on any new data.  In other words, on the existing data, the algorithm will provide excellent results, but it is likely to fail in a big way on new data.

You may also come across a case where you have enough data to ensure the system learns meaningfully. Obtaining new data won't do any good because the effect could be as small as an improvement in accuracy of 0.0000001%. Not only that, gathering more data could result in wasting time, money, and effort, and it's much better to work with what you have than waste time looking for new data.

## Feature Selection

While you have a ton of data, how do you know if all of it is relevant? Useful? Which columns in those data are likely to contribute significantly to your results?

Often, some of the data you have is irrelevant. For example, does the name of a startup business affect how successful, or otherwise it can get funding? Does a person's favorite color bear any relationship to how intelligent they are?

Another critical task in data processing is picking the relevant features to analyze. There is little point in wasting time and resources on analyzing irrelevant columns, and features and those features may even result in your analysis being skewed.

Go back to the first line of this chapter – GIGO – Garbage in, Garbage Out.

If irrelevant features are included in the analysis, your results are also likely to be irrelevant and inaccurate. Your computer and the algorithm would only be learning from poor examples, leading to poor results.

Feature selection helps us remove the "Garbage" and ensure our analysis is accurate and relevant. The term is self-explanatory – we select the features with the most relevance to our project, which contribute the most, ensuring the predictive model is much easier to understand.

Let's say we have more than 20 features describing customers. Those could include age, gender, location, income, whether they have children, own a house, their recent purchases, and much more. Not all of these will be relevant to the analysis we are doing or the model we are building. Although it is perfectly possible that all of them will have some effect, the resulting analysis is likely to be too complex to be of any use.

Feature selection allows us to focus on relevance and simplify our analysis. The big question is – how do you know if a feature has relevance? Remember – in the introduction, I told you that data scientists need domain knowledge. That, together with expertise, are important factors in telling the relevance of a feature. For example, taking our example of a customer database for the retail sector, the data team needs retail knowledge. That way, they can choose the right features that will positively affect the model and the analysis.

Different fields will sometimes offer features with differing levels of relevance. For example, retail data must be analyzed differently from wine quality data. With retail, the focus is on features that might influence the purchases a customer makes. At the same time, wine data tends to focus more on the chemical constituents and how they affect preferences.

Domain knowledge is also needed to know what features depend on others and to what level. For example, in the wine quality data, substances present in wine may negatively react with one another, which could affect how much of each substance there is. When the level of one substance is changed, it could affect the levels of other substances.

This applies to the analysis of business data, too. The more customers you have, the more sales you are likely to have. And customers with a higher income are also more likely to spend more money.

All of these features depend on one another, and if we excluded some, the analysis could become more simplified.

When you have a very large dataset, potentially containing hundreds of thousands of columns, it can take time to choose the right features.  Often, professionals will try combinations to see what gives the best results or look for what makes sense regarding their project.

In some circles, domain expertise is seen as being more important than skills in data analysis. If we start by asking the right questions rather than applying elaborate, complex algorithms to the date, we get better results. And the only way to know what the right questions are, or the most important ones, is to have someone on your team with domain expertise.

## Online Data

We looked at data processing and feature selection, but we haven't looked at where the data comes from. How do we know our data is credible?  And for beginners, where do you get your data from so you can practice data analysis?

The best place to start is the UCI Machine Learning Repository:

[(https://archive.ics.uci.edu/ml/datasets.html](https://archive.ics.uci.edu/ml/datasets.html) )

Here, you gain access to loads of databases relating to social sciences, business, physical sciences, engineering, and life sciences.  You can work on data about bank marketing, handwritten characters, social media, sensorless drive diagnostics, El Nino, and much more.

Another place to look is Kaggle:

[(https://www.kaggle.com/datasets)](https://www.kaggle.com/datasets)

Here, you will find datasets on grocery shopping, the popular Titanic Survival dataset, Amazon reviews, housing prices, crimes, statistics, and historical air quality.

Start with both of those places, and you will have plenty to work on. In fact, go ahead, and start browsing their datasets to give you a few ideas on how you could analyze the data. Keep in mind that data analysis is all about exploration and problem solving, and that's why you should take the time to explore the data available.

## Internal Data

If you aim to work in a University, a company, or a research institution, you will likely be working with internal data. For example, if you get a job in a large e-commerce business, you will probably be working on that business data, both gathered and generated by the company.

Large companies can generate many megabytes of data per second, and these data are usually stored in or processed in databases. Your job would be to make some sense of the never-ending data streams, using the insights you derive to ensure better profitability and/or efficiency.

First, the data should be relevant to the business operations. This could be the time of purchase, what was purchased, whether it was discounted product, and so on. All this information goes in the database, backed up, allowing the team to analyze it later.

That data can be stored in all manner of file types and formats, like SQLite, CSV, BigQuery, and JSON. The specific file type will depend on what the company finds convenient and its existing infrastructure. The most important thing you would need to know is how to work with all the file types to ensure you get the best insights from the data.

# Chapter 3: Data Visualization

Data visualization ensures that our meaningful data analysis is faster and easier to do, and, in many cases, it should be one of the first steps in analyzing data.

The data is accessed, processed, and then visualized to show quick insights, such as looking for outliers, patterns, etc.

Visualization Goals

The two main aims of data visualization are exploring data and communicating it. When data is visualized in histograms, bar charts, or another visualization format, you should be able to see any patterns immediately. If you use a line graph, you will see straight away if a trend is rising. If you use a pie chart, you can see the magnitude of a factor compared to other factors. Data visualization is used because it makes data clearer than long lists of numbers and other data.

For example, look at the graph at the link – it shows the search trend across the world on the word "bitcoin":

[https://trends.google.com/trends/explore?q=bitcoin](https://trends.google.com/trends/explore?q=bitcoin)

Straightaway you should see a massive, albeit temporary, increase in searches for "bitcoin," but it decreases steadily after that huge peak. It could be that, during the peak, there is a great deal of hype about bitcoin, but that will die down over time because that's what happens with hypes or because people have become familiar with it.

Whatever the case, data visualization showed us those patterns quickly – imagine that data presented in a list of numbers. You know it would take much longer to analyze, but a simple graph showed us at a glance what was going on.

This is why data visualization is important when presenting data to the public or a panel. Some people prefer an overview that doesn't go into vast amounts of details, and the last thing you want to do is present them with a whole heap of boring numbers and text. When you present the data so that people can immediately see what's important and what isn't, you make a much bigger impact.

Data visualization can be done in a few ways. You can use Microsoft Excel to create graphs and plots or use matplotlib, Bokeh, D3, and Seaborn to create a visualization. We'll be using Matplotlib throughout the rest of this guide, as it is one of the most popular data visualization libraries for Python.

## Importing and Using Matplotlib

According to the Matplotlib home page:

"Matplotlib is a Python 2D plotting library that produces publication quality figures in various hardcopy formats and interactive environments across platforms. Matplotlib can be used in Python scripts, the Python and IPython shell, the jupyter notebook, web application servers, and four graphical user interface toolkits."

This means that using Python and some simple code, you can generate scatterplots, bar charts, plots, and many other visualization types very easily. Rather than wasting all that time and effort on working things out, you can place your focus firmly on faster data exploration and analysis.

Okay, so that sounds like a bit of a mouthful - all you need to remember is that it is about nothing more than exploring the data and communicating the insights.

We can make this clearer by looking at a simple example. Look at the bar chart below:

![index-39_1.jpg](Image00016.jpg)

You only need to use the following code block to create that bar chart:

import matplotlib.pyplot as plt

plt.rcdefaults()

import numpy as np

import matplotlib.pyplot as plt

plt.rcdefaults()

fig, ax = plt.subplots()

# Example data

people = ('Tom', 'Dick', 'Harry', 'Slim', 'Jim')

y_pos = np.arange(len(people))

performance = 3 + 10 * np.random.rand(len(people))

error = np.random.rand(len(people))

ax.barh(y_pos, performance, xerr=error, align='center',

color='green', ecolor='black')

ax.set_yticks(y_pos)

ax.set_yticklabels(people)

ax.invert_yaxis() # labels read top-to-bottom

ax.set_xlabel('Performance')

ax.set_title('How fast do you want to go today?')

plt.show( )

This might look complex, but it really isn't. First, we imported the libraries we needed. Then we set our data and described how we wanted to see it. If you had to write the entire code from scratch, you might struggle a bit, especially as a beginner, but we don't need to do this. All we need to do is copy the code and modify it as per our needs.

Matplotlib isn't just useful for creating horizontal bar charts. You can also use it to create boxplots, scatterplots, and lots of other data representations.

![index-40_1.jpg](Image00017.jpg)

"""

Simple demo of a scatter plot.

"""

import numpy as np

import matplotlib.pyplot as plt

N = 50

x = np.random.rand(N)

y = np.random.rand(N)

colors = np.random.rand(N)

area = np.pi * (15 * np.random.rand(N))**2 # 0 to 15 point radii plt.scatter(x, y, s=area, c=colors, alpha=0.5)

![index-41_1.jpg](Image00018.jpg)

plt.show()

import matplotlib.pyplot as plt

from numpy.random import rand

fig, ax = plt.subplots()

for color in ['red', 'green', 'blue']:

n = 750

x, y = rand(2, n)

scale = 200.0 * rand(n)

ax.scatter(x, y, c=color, s=scale, label=color,

alpha=0.3, edgecolors='none')

ax.legend()

ax.grid(True)

plt.show()

![index-42_1.jpg](Image00019.jpg)

![index-42_2.jpg](Image00020.jpg)

These are just a few simple examples to show you what you can do with Matplotlib.

You can use this cool library to make data visualizations that are suited to publication. You can modify the code as you need it to suit your project and your requirements.

Reinventing the wheel is no longer necessary – simply copy the code you need and adapt it.

Maybe, in the near future, things will get even easier for creating data visualizations, especially where we are dealing with massive datasets. It's even possible to create animated visualizations, those that change with data changes through time.

We've discussed some general topics relating to data analysis, so now it's time to go a bit more in-depth and look at advanced topics specific to data analysis and machine learning. This book aims to familiarize you with the terms and concepts related to data analysis and data science, and we'll start by looking at supervised and unsupervised learning.

## Supervised and Unsupervised Learning

These are two of the most common terms you will encounter in data science and machine learning because they are the two most used machine learning categories used by data scientists.

Supervised Learning

Supervised learning is very much like learning by looking at examples. For example, let's say we have a large collection of images of dogs and cats. All the images are correctly labeled as "cat" or "dog." When we give that collection to our computer, it will learn, by looking at them, how to correctly classify a dog or cat picture. As it does, the computer will find similarities and patterns in the images.

When we introduce a new set of images to our computer model, it will correctly identify those images with cats or dogs.

It's much like you sitting down and learning something while being supervised. There are right answers and wrong ones; our computer model needs to put what it learned on the first dataset into practice on the second one, so it can correctly predict the right answers in the majority of cases – it is virtually impossible to reach 100%.

Linear regression is one of the best-known examples of supervised learning. Linear regression is all about predicting an output value (y) for a given input (X). The first thing that must be done is to find patterns in the data. Then, a line must be "fit" to describe the X/y relationship and predict the y values.

![index-44_1.jpg](Image00021.jpg)

print(__doc__)

# Code source: Jaques Grobler

# License: BSD 3 clause

import matplotlib.pyplot as plt

import numpy as np

from sklearn import datasets, linear_model

from sklearn.metrics import mean_squared_error, r2_score

# Load the diabetes dataset

diabetes = datasets.load_diabetes()

# Use only one feature

diabetes_X = diabetes.data[:, np.newaxis, 2]

# Split the data into training/testing sets

diabetes_X_train = diabetes_X[:-20]

diabetes_X_test = diabetes_X[-20:]

# Split the targets into training/testing sets

diabetes_y_train = diabetes.target[:-20]

diabetes_y_test = diabetes.target[-20:]

# Create linear regression object

regr = linear_model.LinearRegression()

# Train the model using the training sets

regr.fit(diabetes_X_train, diabetes_y_train)

# Make predictions using the testing set

diabetes_y_pred = regr.predict(diabetes_X_test)

# The coefficients

print('Coefficients: \n', regr.coef_)

# The mean squared error

print("Mean squared error: %.2f"

% mean_squared_error(diabetes_y_test, diabetes_y_pred))

# Explained variance score: 1 is perfect prediction

print('Variance score: %.2f' % r2_score(diabetes_y_test, diabetes_y_pred))

# Plot outputs

plt.scatter(diabetes_X_test, diabetes_y_test, color='black') plt.plot(diabetes_X_test, diabetes_y_pred, color='blue', linewidth=3) plt.xticks(())

plt.yticks(())

plt.show( )

This looks relatively simple, but the resulting line came from an iterative minimization of the sum of squares between the values (true) and the predictions. That means the model aimed to come up with the right prediction by using what it learned from the data it looked at before.

Classification is another supervised learning task with the goal of classifying data correctly into one of two categories.

For example, we want to determine if an email is spam or not. The model will learn on a training set of correctly labeled data – spam/not spam – and then use what it learned to create a model to predict labels on new data.

Unsupervised Learning

Unsupervised learning is the opposite – the machine does not have any guidance or supervision to help it. This type of learning is often considered as having acceptable answers but not necessarily correct ones.

Clustering is an unsupervised learning task that tries to determine an aggregation for data points – where the data points cluster naturally. The data points do not have labels, so there are no examples for the machine model to learn from. Instead, it must learn to identify patterns on its own.

That is the real essence of AI (Artificial Intelligence), where a computer can do what it has to without any human intervention. It's all about using the data to learn and trying to work out relationships between the inputs. Unlike classification and regression, no output is expected with clustering or unsupervised learning. The focus is entirely on the inputs and looking for relationships and patterns. There may be clusters. The inputs may show clear relationships or associations. Or it could be that the model doesn't find any kind of relationship at all. 

Approaching Problems

The common approach to problems among many data scientists is the binary method – is the task covered by supervised learning or unsupervised learning?

The easiest way to determine this is to work out what output you expect. Do you want outputs predicted on new inputs?

In that case, it would be regression under supervised learning. Or does a new input fall under category A or B, based on already labeled data? That would fall under classification as a supervised learning task.  Do you want to see if or how data points aggregate? Are there any natural clusters? That would be clustering under unsupervised learning. Also, under unsupervised learning would be if you were trying to see any interesting relationships between inputs.

Most advanced problems in data analysis come under these questions as the objective is always going to be the same – something needs to be predicted, be it based on training examples or data exploration.

In the next chapter, we will look at regression in more depth.

# Chapter 4: A Deeper Look at Regression

In the last chapter, we looked at the differences between supervised and unsupervised learning, and we also talked a bit about linear regression. This chapter will focus more deeply on regression, particularly predicting outputs based on learning and new inputs.

Regression is all about allowing us to see if relationships exist between independent and dependent variables. For example, we could use simple linear regression to tell us if a relationship exists between x and y. This is useful for making predictions on where trends are heading and doing time series modeling, i.e., yearly temperature levels and whether they prove global warming or n0t.

Simple Linear Regression

In this section, we will use one dependent and one independent variable. Later, we'll look at using multiple variables and use them to predict outputs, similar to how we talked about using multiple attributes or features to make a prediction.

Let's start with a simple linear regression example. We will analyze data about salaries from a file called Salary_Data.csv.  The dataset is as follows, commas separate all the values and with three columns – years, experience, and salary.

YearsExperience,Salary 1.1,39343.00

1.3,46205.00

1.5,37731.00

2.0,43525.00

2.2,39891.00

2.9,56642.00

3.0,60150.00

3.2,54445.00

3.2,64445.00

3.7,57189.00

3.9,63218.00

4.0,55794.00

4.0,56957.00

4.1,57081.00

4.5,61111.00

4.9,67938.00

5.1,66029.00

5.3,83088.00

5.9,81363.00

6.0,93940.00

6.8,91738.00

7.1,98273.00

7.9,101302.00

8.2,113812.00

8.7,109431.00

9.0,105582.00

9.5,116969.00

9.6,112635.00

10.3,122391.00

10.5,121872.00

The following code is used to  fit the training set with a simple linear regression:

# Import the libraries

import matplotlib.pyplot as plt

import pandas as pd

# Import the dataset

dataset = pd.read_csv('Salary_Data.csv')

X = dataset.iloc[:, :-1].values

y = dataset.iloc[:, 1].values

# Split the dataset into the Training set and Test set from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 1/3, random_state = 0)

# Fit Simple Linear Regression to the Training set

from sklearn.linear_model import LinearRegression

regressor = LinearRegression()

regressor.fit(X_train, y_train)

# Predict the Test set results

y_pred = regressor.predict(X_test)

# Visualiz e the Training set results

plt.scatter(X_train, y_train, color = 'red')

plt.plot(X_train, regressor.predict(X_train), color = 'blue') plt.title('Salary vs Experience (Training set)')

plt.xlabel('Years of Experience')

plt.ylabel('Salary')

plt.show()

# Visual ize the Test set results

plt.scatter(X_test, y_test, color = 'red')

plt.plot(X_train, regressor.predict(X_train), color = 'blue') plt.title('Salary vs Experience (Test set)')

plt.xlabel('Years of Experience')

plt.ylabel('Salary')

plt.show( )

The goal we are aiming for is a model that used years of experience to predict salary. First, we use the training set to create the model with 70% of the dataset. It then fits a line as near as it can be to the majority of data points.

![index-50_1.jpg](Image00022.jpg)

Once the line is created, it is applied to our test set, which is 30% of the original dataset.

![index-51_1.jpg](Image00023.jpg)

You can see from the images that our line performed well on the training and the test datasets, and that means the line or the model will do well with new data.

Let's recap what happened. First, the libraries were imported – we need pandas to process the data and matplotlib to do the visualization. Then the dataset was imported. The independent variable, X, was assigned to Years of Experience, and the dependent variable, y, was assigned to Salary. The dataset was split, 70% to training and 30% to testing.

The linear regression model was applied, and Scikit-learn was used to fit a line. We did that with the following code:

from sklearn.linear_model import LinearRegression

regressor = LinearRegression()

regressor.fit(X_train, y_train)

After the model has learned from the training set – X_train and y-train – the regressor is applied to X_test, the test set, and matplotlib is used to create the visualization to compare the results.

It's a pretty straightforward way of doing things – the model learns from the training data, applies what it learned to the testing data, and determines if the model is good enough. That is the principle of simple linear regression.

## Multiple Linear Regression

The same is also similar to multiple linear regression.  We still have the same goal, to fit a line showing the relationship between independent and dependent variables. The difference between this and simple linear regression is that we have more than one independent variable.

Let's look at an example of a dataset called 50_Startups.csv, containing details of 50 startup companies.

R&D Spend,Administration,Marketing Spend,State,Profit

165349.2,136897.8,471784.1,New York,192261.83

162597.7,151377.59,443898.53,California,191792.06

153441.51,101145.55,407934.54,Florida,191050.39

144372.41,118671.85,383199.62,New York,182901.99

142107.34,91391.77,366168.42,Florida,166187.94

131876.9,99814.71,362861.36,New York,156991.12

134615.46,147198.87,127716.82,California,156122.51

130298.13,145530.06,323876.68,Florida,155752.6

120542.52,148718.95,311613.29,New York,152211.77

123334.88,108679.17,304981.62,California,149759.96

101913.08,110594.11,229160.95,Florida,146121.95

100671.96,91790.61,249744.55,California,144259.4

93863.75,127320.38,249839.44,Florida,141585.52

91992.39,135495.07,252664.93,California,134307.35

119943.24,156547.42,256512.92,Florida,132602.65

114523.61,122616.84,261776.23,New York,129917.04

78013.11,121597.55,264346.06,California,126992.93

94657.16,145077.58,282574.31,New York,125370.37

91749.16,114175.79,294919.57,Florida,124266.9

86419.7,153514.11,0,New York,122776.86

76253.86,113867.3,298664.47,California,118474.03

78389.47,153773.43,299737.29,New York,111313.02

73994.56,122782.75,303319.26,Florida,110352.25

67532.53,105751.03,304768.73,Florida,108733.99

77044.01,99281.34,140574.81,New York,108552.04

64664.71,139553.16,137962.62,California,107404.34

75328.87,144135.98,134050.07,Florida,105733.54

72107.6,127864.55,353183.81,New York,105008.31

66051.52,182645.56,118148.2,Florida,103282.38

65605.48,153032.06,107138.38,New York,101004.64

61994.48,115641.28,91131.24,Florida,99937.59

61136.38,152701.92,88218.23,New York,97483.56

63408.86,129219.61,46085.25,California,97427.84

55493.95,103057.49,214634.81,Florida,96778.92

46426.07,157693.92,210797.67,California,96712.8

46014.02,85047.44,205517.64,New York,96479.51

28663.76,127056.21,201126.82,Florida,90708.19

44069.95,51283.14,197029.42,California,89949.14

20229.59,65947.93,185265.1,New York,81229.06

38558.51,82982.09,174999.3,California,81005.76

28754.33,118546.05,172795.67,California,78239.91

27892.92,84710.77,164470.71,Florida,77798.83

23640.93,96189.63,148001.11,California,71498.49

15505.73,127382.3,35534.17,New York,69758.98

22177.74,154806.14,28334.72,California,65200.33

1000.23,124153.04,1903.93,New York,64926.08

1315.46,115816.21,297114.46,Florida,49490.75

0,135426.92,0,California,42559.73

542.05,51743.15,0,New York,35673.41

0,116983.8,45173.06,California,14681.4

You can see that there are several features – R&D Spend, Marketing Spend, Administration, etc. We aim to see if there are any relationships between the independent variables and the dependent variable of Profit. You should also see that the data is in text format under the State column rather than in number format. That text is New York, California, and Florida. So, how do we deal with this?

A good way is to transform the categorical data – the text – into numerical and we do this with the code below:

from sklearn.preprocessing import LabelEncoder, OneHotEncoder

labelencoder = LabelEncoder()

X[:, 3] = labelencoder.fit_transform(X[:, 3]) #Note this

onehotencoder = OneHotEncoder(categorical_features = [3]) X = onehotencoder.fit_transform(X).toarray()

Pay attention to

X[:, 3] =

labelencoder.fit_transform(X[:, 3])

We transformed the data from the State column, which is the fourth column – note that it is numbered 3 because indexing begins at zero in Python. We wanted to transform this data into something we could work with, so we created dummy variables, taking a value of 0 or 1\. That means they indicate that something is there or it isn't.

For example, we have this data with categorical variables:

3.5, New York 2.0, California 6.7, Florida

If dummy variables were instead, that data would look like this:

3.5, 1, 0, 0

2.0, 0, 1, 0

6.7, 0, 0, 1

The State column is now the equivalent of three columns:

|  | New York | California | Florida |
| 3.5 | 1 | 0 | 0 |
| 2.0 | 0 | 1 | 0 |
| 6.7 | 0 | 0 | 1 |

As we said earlier, a dummy variable is used to indicate whether something is there or not. Commonly, they are used as substitutes, allowing us to take qualitative data and do quantitative analysis. From that table, we can easily see that New York is 3.5, split as follows:

*   New York – 1
*   California – 0
*   Florida – 0

This is a very easy way of representing text categories into numeric values.

However, you need to watch out for the dummy variable trap. In this trap, an extra variable exists – this could have been eliminated because the other variables could predict it. In the above example, when the New York and California columns are zero, you automatically know it is Florida. Even with two variables, you can know the State.

Going back to our Startups example, we can get around this trap by having the following in the code:

X = X[:, 1:]

Here's what we have so far:

import numpy as np

import matplotlib.pyplot as plt

import pandas as pd

# Importing the dataset

dataset = pd.read_csv('50_Startups.csv')

X = dataset.iloc[:, :-1].values

y = dataset.iloc[:, 4].values

Have a look at the data:

dataset.head()

![index-55_1.jpg](Image00024.jpg)

Next, the categorical variables are transformed into numeric or dummy variables:

# Encode categorical data

from sklearn.preprocessing import LabelEncoder, OneHotEncoder labelencoder = LabelEncoder()

X[:, 3] = labelencoder.fit_transform(X[:, 3])

onehotencoder = OneHotEncoder(categorical_features = [3]) X = onehotencoder.fit_transform(X).toarray() # Avoiding the Dummy Variable Trap

X = X[:, 1:]

This is the result of all your data preprocessing:  Note that the categorical variables are gone, and the redundant variable is eliminated, so we don't fall into the dummy variable trap.

![index-55_2.jpg](Image00025.jpg) Now we can get on with dividing the dataset and we use the code below to do this:

from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)

We’ve gone for an 80/20 split so our next step is creating a regressor, fitting the line and then using it on our testing data:

from sklearn.linear_model import LinearRegression

regressor = LinearRegression()

regressor.fit(X_train, y_train)

# Predicting the Test set results

y_pred = regressor.predict(X_test )

The predicted Profit values for X_test look like this:

![index-56_1.jpg](Image00026.jpg)

Surely, there is more to it than that? Did all of the variables contribute to the target?

Many data analysts will add in extra steps in the hope of creating better predictors and models.  They could include Backward Elimination, which is where variables are eliminated one at a time until there are just a couple left. In that case, we know which variable contributes the most to the result, providing accurate predictions.

There are many ways to make your model give better results; it all comes down to your objectives and resources.

## Decision Tree Regression

The regression method is great if a linear relationship exists between the independent and dependent variables. But what if that relationship doesn't exist, even though the target can still be predicted using the dependent variables?

That's where methods like decision tree regression can be used. In this method, there is no linearity; it works by breaking the dataset down into ever-smaller subsets. Have a look at the following illustration to explain it:

![index-57_1.jpg](Image00027.jpg)

Rather than lines being plotted and fit, decision nodes and leaf nodes are used.

Here’s an example of how it all works – we’re using a dataset called Position_Salaries.csv and it looks like this:

Position,Level,Salary Business Analyst,1,45000

Junior Consultant,2,50000

Senior Consultant,3,60000

Manager,4,80000

Country Manager,5,110000

Region Manager,6,150000

Partner,7,200000

Senior Partner,8,300000

C-level,9,500000

CEO,10,1000000

# Decision Tree Regression

# Import the libraries

import numpy as np

import matplotlib.pyplot as plt

import pandas as pd

# Importing the dataset

dataset = pd.read_csv('Position_Salaries.csv')

X = dataset.iloc[:, 1:2].values

y = dataset.iloc[:, 2].values

# Split the dataset into the Training set and Test set

"""from sklearn.cross_validation import train_test_split X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)"""

# Fit Decision Tree Regression to the dataset

from sklearn.tree import DecisionTreeRegressor

regressor = DecisionTreeRegressor(random_state = 0)

regressor.fit(X, y)

# Predicting a new result

y_pred = regressor.predict(6.5)

# Visualize the Decision Tree Regression results (higher resolution) X_grid = np.arange(min(X), max(X), 0.01)

X_grid = X_grid.reshape((len(X_grid), 1))

plt.scatter(X, y, color = 'red')

plt.plot(X_grid, regressor.predict(X_grid), color = 'blue') plt.title('Truth or Bluff (Decision Tree Regression)')

plt.xlabel('Position level')

plt.ylabel('Salary')

plt.show()

Run that code in Jupyter notebook, and you should see something like the following:

When you run the previous code, you should see the following in the Jupyter Notebook:

![index-58_1.jpg](Image00028.jpg)

As you can see, a linear relationship doesn't exist between Position Level and Salary.  Instead, the result is a step-wise one. There is a relationship between the two, and we can see it, but it is expressed differently, in a less straightforward approach.

## Random Forest Regression

Decision tree regression works when there is little linearity between independent and dependent variables. However, in this approach, the dataset is only used once to produce the results. Why? Because most of the time, it is better to see what results other approaches produce, such as using multiple decision trees and getting an average of the results.

This can be solved using random forest regression, nothing more than a collection of decision trees, using different subsets, where the results are averaged. It's similar to creating decision trees over and over and getting a result from each one.

In code form, it would look like this:

# Random Forest Regression

# Import the libraries

import numpy as np

import matplotlib.pyplot as plt

import pandas as pd

%matplotlib inline

# Import the dataset

dataset = pd.read_csv('Position_Salaries.csv')

X = dataset.iloc[:, 1:2].values

y = dataset.iloc[:, 2].values

# Split the dataset into the Training set and Test set

"""from sklearn.cross_validation import train_test_split X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0)"""

# Feature Scaling

"""from sklearn.preprocessing import StandardScaler sc_X = StandardScaler()

X_train = sc_X.fit_transform(X_train)

X_test = sc_X.transform(X_test)

sc_y = StandardScaler()

y_train = sc_y.fit_transform(y_train)"""

# Fit Random Forest Regression to the dataset

from sklearn.ensemble import RandomForestRegressor

regressor = RandomForestRegressor(n_estimators = 300, random_state = 0) regressor.fit(X, y)

# Predict a new result

y_pred = regressor.predict(6.5)

# Visualize the Random Forest Regression results (higher resolution)

X_grid = np.arange(min(X), max(X), 0.01)

X_grid = X_grid.reshape((len(X_grid), 1))

plt.scatter(X, y, color = 'red')

plt.plot(X_grid, regressor.predict(X_grid), color = 'blue') plt.title('Truth or Bluff (Random Forest Regression)')

plt.xlabel('Position level')

plt.ylabel('Salary')

plt.show()

![index-60_1.jpg](Image00029.jpg)

![index-60_2.jpg](Image00030.jpg)

As you can see, it is much like the decision tree regression – it is a collection of trees, anyway. If the dataset doesn't show much deviation, the results should look similar. Here's a visualization to see what they would look like: ![index-60_2.jpg](Image00031.jpg)

Most data scientists prefer using random forest regression because the averaged results are good at reducing errors.  When you look at the code, it seems fairly simple, but it's a different matter behind the scenes, where complex algorithms are doing their work. Think of it as being akin to a  black box – you have an input, a black box, and a result. We don't know much about what goes on in the black box, but we could find out if we were prepared to dig deep into the mathematics.

We'll come across this quite a lot throughout this guide, and, in the next chapter, we go on to discuss classification.

# Chapter 5: Digging into Classification

One of the most popular uses for classification is determining whether an email is spam or not. It falls under supervised learning, the same as regression – the model uses labeled data to learn from and then applies what it learned to a new dataset.

Let's say we have a dataset containing lots of different email messages. Each one has a label of Pam or Not Spam. The model looks for patterns in the messages marked Spam and, when the model performs the prediction, the model looks for the same patterns in new messages.

There are several approaches to classification, and we're going to discuss a few of them now.

## Logistic Regression

Many classification tasks use two independent variables to decide if the result is 0 or 1\. Let's say, with variables of Estimated Salary and Age, we want to decide an outcome, like if and when a person made a purchase. How would we do this? We need a model that will show relationships between variables and make predictions.

The illustration below explains this better:

![index-62_1.jpg](Image00032.jpg)

We have our two variables, Age and Estimated Salary. The data points are classified – o indicates a purchase was not made, and 1 indicates a purchase was made. As you can see, a line separates the two, and colors are used to make it easy to visualize. This is logistic regression, and it's based on the probability of a data point being 1 or 0.

Remember that black box we talked about in the last chapter? This is much the same, and there is a lot of complex stuff going on behind the scenes.  There is good news – implementing it is straightforward, particularly when Scikit-learn and Python are used.

Have a look at the dataset = Social_Network.csv:

![index-63_1.jpg](Image00033.jpg)

# Logistic Regression

# Import the libraries

import numpy as np

import matplotlib.pyplot as plt

import pandas as pd

%matplotlib inline

# Import the dataset

dataset = pd.read_csv('Social_Network_Ads.csv')

X = dataset.iloc[:, [2, 3]].values

y = dataset.iloc[:, 4].values

# Split the dataset into the Training set and Test set from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# Feature Scaling

from sklearn.preprocessing import StandardScaler

sc = StandardScaler()

X_train = sc.fit_transform(X_train)

X_test = sc.transform(X_test)

# Fit Logistic Regression to the Training set from sklearn.linear_model import LogisticRegression

classifier = LogisticRegression(random_state = 0)

classifier.fit(X_train, y_train)

# Predict the Test set results

y_pred = classifier.predict(X_test)

# Make the Confusion Matrix

from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred)

# Visualize the Training set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_train, y_train

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step =

0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01)) plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape), alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('Logistic Regression (Training set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show()

# Visualize the Test set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_test, y_test

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step =

0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01)) plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape), alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('Logistic Regression (Test set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show()

Run that, and this will show up in your Jupyter notebook:

![index-65_1.jpg](Image00032.jpg)

As you already know, supervised learning uses training data, which the machine learns on, and applies it to the test set to ![index-65_2.jpg](Image00034.jpg) see if the model is accurate at predicting results on new data.

In the test set visualization, you can see that most green dots are in the green region, with just a few red ones. 100% accuracy is almost impossible to achieve with logistic regression.  So, the model could be good at predicting whether people of a specific age and with a specific estimated salary would make a purchase or not.

Make sure you look carefully at this code block:

# Feature Scaling from sklearn.preprocessing import StandardScaler

sc = StandardScaler()

X_train = sc.fit_transform(X_train)

X_test = sc.transform(X_test)

The data was transformed to get it in the same scale, thus avoiding reliance on one variable or skewing. The Estimated Salary in our dataset has been expressed in thousands but age is a much smaller scale. We need them all in the same range to make our model more reasonable.

Logistic regression isn't the only way to do classification.

## K-Nearest Neighbors

You've already seen that there is a linear boundary between 0 and 1 in logistic regression. The result of that is that some data points are missed, some that should have been placed on the other side.

Some non-linear models more accurately capture more data points, and one of those is using K-Nearest Neighbors.

This provides a new data point and then counts the number of neighbors that belong in each category. If there are more in category A than B, the new point goes into category A.

In this case, when a new point is classified, it is based on a majority of nearest neighbors. We can do this using the code below:

from sklearn.neighbors import KNeighborsClassifier classifier = KNeighborsClassifier(n_neighbors = 5, metric = 'minkowski', p

= 2)

classifier.fit(X_train, y_train)

Again, rather than writing everything from scratch, we can import code already written and modify it for our purposes. This makes everything much faster. Sure, you could learn everything that goes on behind the scenes, but, in most cases, pre-built code is more convenient and enough to give us a decent model.

Using the Social_Network.csv database again, here’s how we would implement this code:

‘Social_Network_Ads.csv’:

# K-Nearest Neighbors (K-NN)

# Import the libraries

import numpy as np

import matplotlib.pyplot as plt

import pandas as pd

%matplotlib inline

# Import the dataset

dataset = pd.read_csv('Social_Network_Ads.csv')

X = dataset.iloc[:, [2, 3]].values

y = dataset.iloc[:, 4].values

# Split the dataset into the Training set and Test set from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# Feature Scaling

from sklearn.preprocessing import StandardScaler

sc = StandardScaler()

X_train = sc.fit_transform(X_train)

X_test = sc.transform(X_test)

# Fit K-NN to the Training set

from sklearn.neighbors import KNeighborsClassifier

classifier = KNeighborsClassifier(n_neighbors = 5, metric = 'minkowski', p

= 2)

classifier.fit(X_train, y_train)

# Predict the Test set results

y_pred = classifier.predict(X_test)

# Make the Confusion Matrix

from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred)

# Visualize the Training set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_train, y_train

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step =

0.01))

plt.contourf(X1,

X2,

classifier.predict(np.array([X1.ravel(),

X2.ravel()]).T).reshape(X1.shape),

alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('K-NN (Training set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show()

# Visualize the Test set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_test, y_test

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step =

0.01))

plt.contourf(X1,

X2,

classifier.predict(np.array([X1.ravel(),

X2.ravel()]).T).reshape(X1.shape),

alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('K-NN (Test set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show()

Run it in Jupyter notebook, and here's what you would see:

![index-69_1.jpg](Image00035.jpg)

![index-69_2.jpg](Image00036.jpg) As you can see, we have a non-linear boundary.  This is because K-Nearest Neighbors takes a different approach. You can also see that some data points have still been missed, i.e., some red dots still show up in the green region. If you wanted to capture all the red dots, you would need to consider using a much larger dataset or a different method. Alternatively, you might need to consider that there is no way of capturing 100% because the model and data are not, and never will be, perfect.

## Decision Tree Classification

Decision trees are often implemented in classification, and, as you learned earlier, decision trees are all about breaking datasets down into smaller subsets. We can also create an associated decision tree by branching the subsets out.

Here's an illustration to show you what we mean:

![index-70_1.jpg](Image00037.jpg)

The result of breaking the dataset down into small subsets are branches and leaves. This can be applied in classification using the code below with the Social_Network.csv dataset:

# Decision Tree Classification

# Import the libraries

import numpy as np

import matplotlib.pyplot as plt

import pandas as pd

%matplotlib inline

# Import the dataset

dataset = pd.read_csv('Social_Network_Ads.csv')

X = dataset.iloc[:, [2, 3]].values

y = dataset.iloc[:, 4].values

# Split the dataset into the Training set and Test set from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# Feature Scaling

from sklearn.preprocessing import StandardScaler

sc = StandardScaler()

X_train = sc.fit_transform(X_train)

X_test = sc.transform(X_test)

# Fit Decision Tree Classification to the Training set from sklearn.tree import DecisionTreeClassifier

classifier = DecisionTreeClassifier(criterion = 'entropy', random_state = 0) classifier.fit(X_train, y_train)

# Predict the Test set results

y_pred = classifier.predict(X_test)

# Make the Confusion Matrix

from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred)

# Visualize the Training set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_train, y_train

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step = 0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step =

0.01))

plt.contourf(X1,

X2,

classifier.predict(np.array([X1.ravel(),

X2.ravel()]).T).reshape(X1.shape),

alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('Decision Tree Classification (Training set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show()

# Visualize the Test set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_test, y_test

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:,

0].max() + 1, step = 0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step =

0.01))

plt.contourf(X1,

X2,

classifier.predict(np.array([X1.ravel(),

X2.ravel()]).T).reshape(X1.shape),

alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('Decision Tree Classification (Test set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show() The most important difference is in this block of code: from sklearn.tree import DecisionTreeClassifier

classifier = DecisionTreeClassifier(criterion = 'entropy', random_state = 0) classifier.fit(X_train, y_train)

The following will appear in your Jupyter notebook when you run this code:

![index-72_1.jpg](Image00038.jpg)

![index-73_1.jpg](Image00039.jpg)

As you can see, there is a huge difference between this and K-Nearest Neighbors and logistic regression. The latter ones show two boundaries, but the decision tree shows points that are not in the main red region but are inside smaller red regions. Because of this, the model could capture otherwise impossible data points.

## Random Forest Classification

If you recall, a random forest in regression is made up of multiple decision trees.  The same applies to a random forest in classification, with multiple trees being used and the results being averaged:

# Random Forest Classification

# Import the libraries

import numpy as np

import matplotlib.pyplot as plt

import pandas as pd

%matplotlib inline

# Import the dataset

dataset = pd.read_csv('Social_Network_Ads.csv')

X = dataset.iloc[:, [2, 3]].values

y = dataset.iloc[:, 4].values

# Split the dataset into the Training set and Test set from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state = 0)

# Feature Scaling

from sklearn.preprocessing import StandardScaler

sc = StandardScaler()

X_train = sc.fit_transform(X_train)

X_test = sc.transform(X_test)

# Fit Random Forest Classification to the Training set from sklearn.ensemble import RandomForestClassifier

classifier = RandomForestClassifier(n_estimators = 10, criterion = 'entropy', random_state = 0) classifier.fit(X_train, y_train)

# Predict the Test set results

y_pred = classifier.predict(X_test)

# Make the Confusion Matrix

from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred)

# Visualize the Training set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_train, y_train

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step =

0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01)) plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape), alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('Random Forest Classification (Training set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show()

# Visualize the Test set results

from matplotlib.colors import ListedColormap

X_set, y_set = X_test, y_test

X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, stop = X_set[:, 0].max() + 1, step =

0.01),

np.arange(start = X_set[:, 1].min() - 1, stop = X_set[:, 1].max() + 1, step = 0.01)) plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), X2.ravel()]).T).reshape(X1.shape), alpha = 0.75, cmap = ListedColormap(('red', 'green')))

plt.xlim(X1.min(), X1.max())

plt.ylim(X2.min(), X2.max())

for i, j in enumerate(np.unique(y_set)):

plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1],

c = ListedColormap(('red', 'green'))(i), label = j)

plt.title('Random Forest Classification (Test set)')

plt.xlabel('Age')

plt.ylabel('Estimated Salary')

plt.legend()

plt.show()

Run the code and you should see this:

![index-75_1.jpg](Image00040.jpg)

![index-75_2.jpg](Image00041.jpg)

Note how similar the decision tree and random forest are – they both take an approach of breaking the dataset into smaller subsets.

The difference lies in the random forest using randomness and averaging the results of the decision trees to create a model that produces more accurate results.

In the next chapter, we will look at clustering.

# Chapter 6: A Look at Clustering

Previously, we discussed regression and classification, two supervised learning methods, and we also talked about labeled data and how a machine can learn from it. In the early days of machine learning and data science, we had the right answers, and our job was to find out how to get to the answers and then apply that to new data.

This chapter will be a bit different because we are going to start with unsupervised learning. Here, we have no right answers or labels. We have all the input data, but we don't have an output, and the machine is not supervised when it is learning from the data. The algorithm is left to learn what it can from the data.

This is particularly the case with clustering, where we want to see clusters or aggregates in the data.

## Clustering Goals and Uses

Clustering falls under unsupervised learning, where no data is labeled and, in many cases, there may not be a right answer. Why? Because we didn't start with any correct answers as we do in supervised learning. We have our dataset and know what we want to achieve – to see organic data clusters.

Clustering isn't about predicting outcomes. It's about looking for structures that may be visible in the data. That means the dataset is being split into groups where the members of each group share similarities.

For example, e-commerce customers may belong to a group depending on their income or their spending. If sufficient data points are there, we may see aggregates.

To start with, the data points won't show much of a pattern. But, once the clustering algorithm is applied, the data will begin to make some sense because we can easily see clusters. Besides finding natural clusters, the clustering algorithm may also show outliers for anomaly detection – we'll discuss this a bit later.

Clustering is constantly being applied in certain fields, such as earthquake studies, biology, categorizing products, manufacturing, etc.  However, there are no hard and fast rules regarding how many clusters there are or which cluster a data point should be in. It's down to our project goal to determine this, and this is also where domain expertise comes into play.

With a solid knowledge of a domain, we can analyze the data properly – it doesn't matter how advanced your techniques or tools are. Objective and context are still two of the most important factors in making sense of the data.

## K-Means Clustering

The K-Means algorithm is one way you can use clustering to analyze data. It's simple and works by splitting the objects into the number of clusters we want – k-clusters. You can set any number you want but try to use a number just enough to ensure your work means something. Here's an example.

We have a dataset called Mall_Customers.csv, containing details of mall customers, including age, income, spending, gender, etc. The higher the spending score is, the higher their spending level.

First, we need the right libraries imported:

import numpy as np import matplotlib.pyplot as plt

import pandas as pd

%matplotlib inline

Then the data is imported and we take a look:

dataset =

pd.read_csv('Mall_Customers.csv') dataset.head(10)

![index-78_1.jpg](Image00042.jpg)

Here, we want the customers grouped by annual income and spending score.

X = dataset.iloc[:, [3, 4]].values

We want to show the clusters, enabling the marketing department to build their strategies. We could divide the customers into five groups:

1.  Medium Annual Income, Medium Spending Score
2.  High Annual Income, Low Spending Score
3.  Low Annual Income, Low Spending Score
4.  Low Annual Income, High Spending Score
5.  High Annual Income, High Spending Score

Pay close attention to group two – if many customers are in this group, the mall can potentially have a massive opportunity. These customers may have a large income, but they aren't spending it at the mall. With enough numbers in that group, the marketing department could devise a plan to get them to spend their cash at the mall and not elsewhere.

While you can pick the number of clusters you want, there is a way to determine the optimal number – we use the Elbow method with WCSS (within-cluster sums of squares. This is the code:

from sklearn.cluster import KMeans

wcss = []

for i in range(1, 11):

kmeans = KMeans(n_clusters = i, init = 'k-means++', random_state = 42) kmeans.fit(X)

wcss.append(kmeans.inertia_)

plt.plot(range(1, 11), wcss)

plt.title('The Elbow Method')

plt.xlabel('Number of clusters')

plt.ylabel('WCSS')

plt.show()

![index-79_1.jpg](Image00043.jpg)

The elbow is pointing at five as the optimal cluster number, and this was also the number of groups we specified earlier.

Once the optimal number is determined, K-Means can be applied to our dataset and the data visualization performed.

kmeans

= KMeans(n_clusters = 5, init = 'k-means++', random_state = 42) y_kmeans = kmeans.fit_predict(X)

plt.scatter(X[y_kmeans == 0, 0], X[y_kmeans == 0, 1], s = 100, c = 'red', label = 'Cluster 1') plt.scatter(X[y_kmeans == 1, 0], X[y_kmeans == 1, 1], s = 100, c = 'blue', label = 'Cluster 2')

plt.scatter(X[y_kmeans == 2, 0], X[y_kmeans == 2, 1], s = 100, c = 'green', label = 'Cluster 3')

plt.scatter(X[y_kmeans == 3, 0], X[y_kmeans == 3, 1], s = 100, c = 'cyan', label = 'Cluster 4')

plt.scatter(X[y_kmeans == 4, 0], X[y_kmeans == 4, 1], s = 100, c =

'magenta', label = 'Cluster 5')

plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1], s =

300, c = 'yellow', label = 'Centroids')

plt.title('Clusters of customers')

plt.xlabel('Annual Income (k$)')

plt.ylabel('Spending Score (1-100)')

plt.legend()

plt.show()

![index-80_1.jpg](Image00044.jpg)

As you can see, we have five clusters. Cluster or group two has enough points for the marketing department to focus their attention on it.

Note the yellow points. These are called centroids, and they are integral to how K-Means works. Random points are initially placed until they converge to a minimum – this means the sum of distances has been minimized.

This all depends on what the results will be applied to. We don't have to go with five – n-clusters can be set to anything. The elbow method helps us decide the optimal number, but it's all down to the project's goal and whether the results are good enough.

## Anomaly Detection

Clustering isn't just about showing the natural clusters. We can also use it to show points that don't belong, and this is where anomaly detection comes in.

Anomaly detection is important because large deviations can cause trouble. Is there suspicion surrounding a login? Is a credit card transaction genuine or fraudulent?  Are a tank's pressure and temperature levels consistent?

Data visualization allows us to see the outliers immediately and evaluate if they present a threat. We can also use the mean and standard deviation to assess the outliers – if data points deviate from the mean by a standard deviation, it may be an anomaly.

Again, domain expertise comes into play. Are the consequences of an anomaly serious?  For example, thousands of transactions may be happening in an online store daily. If our anomaly detection is tight, quite a few transactions could be rejected, resulting in a loss of sales. Conversely, if too much freedom is given, more transactions would be approved. This could lead to complaints and potential loss of customers.

Let’s move on to reinforcement learning.

# Chapter 7: What Is Reinforcement Learning?

In the last few chapters, we have focused on deriving insights from previous information. However, if machine learning and data science are to be successful, our algorithms need to work on real-time problems. For example, we need systems that learn on current data and adjust as the data does to ensure the maximum reward.

That's where reinforcement learning steps in. It is about reinforcing behavior over time, rewarding correct behavior, and punishing incorrect behavior. In the recent past, reinforcement learning was used to beat the world Go game champions and play Atari video games. Because reinforcement is used to train the system, it could reach its goals or maximize its rewards.

A simple example of this online ad CTR (click-through rate.) Let's say you have ten ads, all saying much the same thing but in different words and/or designs. You want to know which one gets the highest CTR – the more clicks an ad gets, the more potential customers for the business.

To maximize the CTR, you could make the adjustments while the ads are running. You don't need to run through your entire ad budget to know which ones work and which don't. Instead, monitor them while they run and make early adjustments so that, later, prospective customers will only see the high-performing ads.

This is much like a probability theory problem about a multi-armed bandit. Let's assume that you have a limited advertising budget and ten variants of your ad.

How would your resources be allocated among the ads to ensure the best CTR?

First, you would try each ad on its own. If the first one performed well, you would use it for the rest of your ad campaign, rather than wasting money on others. However, there is a catch to this. The first ad might perform so well at the start that you keep on using it. But what if the second ad starts performing really well and overtakes the first one in results? You wouldn't know because you already exploited the first ad's performance.

Many projects contain tradeoffs which is why you should set your performance targets at the start rather than wallowing in a load of what-ifs later down the line. Even the sophisticated algorithms and techniques have constraints and tradeoffs - it's all about finding what works for your given project.

## Reinforcement Learning Compared with Supervised and Unsupervised Learning

By definition, reinforcement learning doesn't fall under supervised or unsupervised learning. Supervised learning uses structured and labeled data to learn from, while unsupervised uses unstructured and unlabeled data to derive insights. The biggest differences are that reinforcement learning can update itself in real-time, maximize its reward, and learn from user interaction. By contrast, supervised and unsupervised learning use historic data to learn from.

The line between the three types of learning is very fine because they all focus on optimization, and all three are useful in business and scientific settings.

## How to Apply Reinforcement Learning

Reinforcement learning is useful for businesses because it can be used to optimize CTR. How do we maximize the CTR for a specific headline? Often, a news story will be limited in its lifespan in terms of popularity and relevance. 

Given that time is a limited resource, how can we show the headline that performs the best straight away?

This works the same for online ad CTR. Our ad budget is limited, and we want the most out of it. Let's have a look at an example using the ads_CTR_Optimization.csv dataset.  First, we need to import our libraries for working on the data and doing the data visualization:

import matplotlib.pyplot as plt

import pandas as pd

%matplotlib inline #so plots can show in our Jupyter Notebook

We then import the dataset and take a peek

dataset =pd.read_csv('Ads_CTR_Optimisation.csv') dataset.head(10)

![index-89_1.jpg](Image00045.jpg)

In every round, we see the ads displayed. We can also see an indication of which were clicked – 0 indicates no, 1 indicates yes. As we said earlier, we want to explore these first, choose the best one and exploit it.

A good way of doing this is to use Thompson sampling. This is used to address the dilemma of exploration-exploitation, i.e., finding that balance. It does it by sampling the potentially promising actions while discarding those that look like underperformers. This algorithm uses probabilities, and we can use the following code to express this:

import random

N = 10000

d = 10

ads_selected = []

numbers_of_rewards_1 = [0] * d

numbers_of_rewards_0 = [0] * d

total_reward = 0

for n in range(0, N):

ad = 0

max_random = 0

for i in range(0, d):

random_beta

=

random.betavariate(numbers_of_rewards_1[i]

+

1,

numbers_of_rewards_0[i] + 1)

if random_beta > max_random:

max_random = random_beta

ad = i

ads_selected.append(ad)

reward = dataset.values[n, ad]

if reward == 1:

numbers_of_rewards_1[ad] = numbers_of_rewards_1[ad] + 1

else:

numbers_of_rewards_0[ad] = numbers_of_rewards_0[ad] + 1

total_reward = total_reward + reward

When we run and the code and visualize:

plt.hist(ads_selected)

plt.title('Histogram of ads selections')

plt.xlabel('Ads')

plt.ylabel('Number of times each ad was selected')

plt.show()

![index-90_1.jpg](Image00046.jpg)

Implementing Thompson sampling is not always easy. It is one of the more interesting algorithms, widely used in optimizing online ads, sorting products, recommending news articles, and other applications.

There are a lot of other interesting heuristics and algorithms, like the Upper Confidence Bound. The goal is the same – earn at the same time as learning. Instead of making the analysis later, the algorithm performs in real-time, making the necessary adjustments as needed.  We want to maximize the reward while, at the same time, balancing the exploration-exploitation tradeoff. This means we want the immediate performance maximized to ensure future performance is improved. Rather than going deep into that here, I would point you in the direction of the following tutorial, which I would urge you to take the time to look at.

[https://web.stanford.edu/~bvr/pubs/TS_Tutorial.pdf](https://web.stanford.edu/~bvr/pubs/TS_Tutorial.pdf)

# Chapter 8: The Artificial Neural Network

Humans find it easy to recognize digits or objects. We can also determine what a piece of text or a sentence means with little effort.  However, computers are a whole new ball game. What we find trivial, what we do automatically, could be a huge task for an algorithm or a computer.

By contrast, where humans struggle to do complex or long calculations, a computer can do it with ease. By that, you can see that human and computer capabilities are complementary, opposite to one another.

The next natural step for computers is to imitate human capabilities, even to surpass them. At first glance, it would seem that the goal is to set computers to do what humans do, and, in the future, you may struggle to determine if you are talking to a human or a computer.

## Imitating the Human Brain

One of the best ways to accomplish this is using artificial neural networks, or ANNs as they are popularly known.  These are loosely based on how the human brain and its neurons work. The basic model, the one we use now, shows the brain working by neurons receiving signals, processing them, and sending new signals. In the process, they may connect with another neuron,  get their inputs from senses or provide an output.  It isn't a 100% accurate picture, but this kind of model is useful for many different applications.

In an artificial neural network, neurons are placed in one or more layers and used to send and receive signals. Here's an illustration from the TensorFlow Playground to make this a little clearer:

![index-93_1.jpg](Image00047.jpg)

Here, you can see that the inputs or features are the starting point. These are then connected to two layers (hidden) of neurons. Lastly, we get that output, where the data was iteratively processed to provide a generalization or useful model.

In many ways, artificial neural networks are used in much the same way that supervised learning works. ANNs are often fed huge amounts of training data and create a model or system that lets them learn from the sample data. During the learning phase, the ANN will infer some rules that allow it to recognize data, such as images, audio, or text.

As you already know, recognition accuracy is heavily dependent on how much data there is and its quality. Remember – Garbage In, Garbage Out.

An artificial neural network will learn from the data fed to it. We can still improve the performance and accuracy, and we can do it in ways that don't always revolve around improving the data quantity and quality. Those ways include changes to the learning rate, feature selection, and regularization.

Constraints and Potentials

The theory behind the ANN is not new but has recently re-emerged very strongly, causing people to talk about it, whether they understand it or not.  This came about because there is so much more data available now, not to mention an exponential increase in computing power. It wasn't always considered practical to build and implement artificial neural networks in the early days, especially in terms of resources and time.

Because of the increase in data and computing power, ANNs are easier than ever to implement, and they can be done just about anywhere, even on your everyday laptop or desktop computer.

ANNs are already hard at work behind the scenes, providing you the right search results, products you might be interested in purchasing, ads you are likely to click on, etc. They can also be used to recognize video, image, and audio content.

Right now, we are literally scratching the surface of what ANNs can do for us, and there is still so much potential. Think about Michael Faraday; when he performed an experiment with electricity, nobody knew where that would lead. At the time, Faraday told the UK prime minister he would eventually be able to tax electricity. Today, virtually our whole lives revolve around or depend on electricity, be it directly or indirectly.

The same thing may apply to ANNs and deep learning, which is an ANN-focused subfield of machine learning.

Have a look at the following example:

TensorFlow Playground lets us see how all this works, so have a look on their website, [https://playground.tensorflow.org](https://playground.tensorflow.org) , at all the different terms you see – Regularization, Features, Activation, Learning Rate, Hidden Layers, and so on.

To start with, it will look like the following:

![index-94_1.jpg](Image00048.jpg)

If you then click the Play button at the top left corner, you will see an animation. Make sure you look at the far right to see the output. After a while, it will look like this:

![index-95_1.jpg](Image00049.jpg)

You can clearly see the connections between the inputs (features), the hidden layers, and the output. You can also see the blue region on the output. This may well be a classification task, where the orange is in group B while the blue is in group A.

Watch the ANN run, and you will see the division between the two groups becomes clearer. This is because of the system's continuous learning from the training data – the more solid that learning becomes, the more accurate the classification.

The TensorFlow Playground gives you an easy way of learning how neural networks operate, showing you a visualization of the features, the hidden layers, and the output. It even allows you to tweak things a little, such as altering the learning rate, the training to test data ratio, and how many hidden layers there are.

For example,  the number of hidden layers could be set to 3 and the learning ratio to 1 – that would look like this:

![index-95_2.jpg](Image00050.jpg)

Click the Play button and leave it to run – for some reason, the image will stay like this:

![index-96_1.jpg](Image00051.jpg)

Again, look at the output. As you can see, the classification looks worse. Rather than most of the orange points being enclosed in the orange area, we can see many misses, with orange points showing in the blue area instead. This is because of those changes we made.

Pay attention to the Output. Notice that the Classification seems worse. Instead of enclosing most of the yellow points under the Yellow region, there are many misses (many yellow points fall under the Blue region instead). This occurred because of the change in parameters we've done.

For example, changing the learning rate will significantly affect the accuracy and convergence. Too low, and convergence will take much longer while too high, and convergence may be overshot altogether.

Convergence can be achieved in good time in a few ways, for example, the right learning rate, the right number of hidden layers, a change in the number of features, regularization being applied, etc. But it doesn't always make sense to over-optimize everything. Right at the start, a clear objective should be set, and you should stick to it. If an interesting opportunity arises along the way, you can also tune the parameters a little and improve your model's performance.

The sample code below will give you a simple idea of how ANNs look in Python:

X = np.array([ [0,0,1],[0,1,1],[1,0,1],[1,1,1] ]) y = np.array([[0,1,1,0]]).T

syn0 = 2*np.random.random((3,4)) - 1

syn1 = 2*np.random.random((4,1)) - 1

for j in xrange(60000):

l1 = 1/(1+np.exp(-(np.dot(X,syn0))))

l2 = 1/(1+np.exp(-(np.dot(l1,syn1))))

l2_delta = (y - l2)*(l2*(1-l2))

l1_delta = l2_delta.dot(syn1.T) * (l1 * (1-l1))

syn1 += l1.T.dot(l2_delta)

syn0 += X.T.dot(l1_delta)

It is a simple example – real-world ANNs are a lot longer and more complex, but it is becoming far easier to work with them – even those not well-versed in the technical stuff can use them.

# Conclusion

Thank you for taking the time to read my guide. It is by no means an in-depth guide into using Python for data science but it does cover the most important subjects, providing you with practical examples on how they work.

Data science is a complex subject and, to understand how it works, you need to have prior knowledge of programming in the right language – Python, in this case. I have not given you the basics of Python here because you already need to know that to follow this guide, and, to be honest, it’s a whole new book.

Data Science is an up-and-coming area, fast-growing and providing tons of opportunities for people with the right skills. Today, there are more jobs than ever in this exciting field and the future holds plenty of promise.

It isn’t going anywhere and, the more data the world produces, the more in-depth data science will become, not to mention more important so take the right steps now and join a revolution that shows no signs of slowing down.

# References

Carter, Daniel Smilkov and Shan. “Tensorflow — Neural Network Playground.” Playground.tensorflow.org , playground.tensorflow.org/. Accessed 2 June 2021.

“Datasets - Keras Documentation.” Keras.io , keras.io/datasets/.

“Datasets | Kaggle.” Kaggle.com , 2019, www.kaggle.com/datasets.

“Deep Learning | Coursera.” Coursera , 2019, www.coursera.org/specializations/deep-learning.

https://www.facebook.com/data36. “Learn Python for Data Science - from Scratch (14 Articles).” Data36 , 2017, data36.com/learn-python-for-data-science-from-scratch/. Accessed 1 Dec. 2019.

“Learn Python - Free Interactive Python Tutorial.” Learnpython.org , 2019, www.learnpython.org/.

Matplotlib. “Matplotlib: Python Plotting — Matplotlib 3.1.1 Documentation.” Matplotlib.org , 2012, matplotlib.org/.

“NumPy — NumPy.” Numpy.org , 2019, www.numpy.org/.

Pandas. “Python Data Analysis Library — Pandas: Python Data Analysis Library.” Pydata.org , 2018, pandas.pydata.org/.

“Python for Beginners.” Python.org , Python.org, 2019, www.python.org/about/gettingstarted/.

“PyTorch.” Pytorch.org , 2019, pytorch.org/.

“Virtualenv — Virtualenv 20.4.7 Documentation.” Virtualenv.pypa.io , virtualenv.pypa.io/en/stable/. Accessed 2 June 2021.

Sources of image and code in this guide:

[https://matplotlib.org/2.0.2/gallery.html](https://matplotlib.org/2.0.2/gallery.html)

[http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-](http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py) [examples-linear-model-plot-ols-py](http://scikit-learn.org/stable/auto_examples/linear_model/plot_ols.html#sphx-glr-auto-examples-linear-model-plot-ols-py)

[http://chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm](http://chem-eng.utoronto.ca/~datamining/dmc/decision_tree_reg.htm)