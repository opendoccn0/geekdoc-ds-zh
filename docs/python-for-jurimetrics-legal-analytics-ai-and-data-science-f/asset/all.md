![](image_rsrc29A.jpg)

Python for Jurimetrics: Legal Analytics, AI, and Data Science for Lawyers

Author: Leandro Calado Ferreira

![](image_rsrc29B.jpg)

[Python for Jurimetrics](#c0.xhtml)

[Chapter 1: Introduction](#c28Z.xhtml)

[What is Jurimetrics?](#c28Z.xhtml_a1BS)

[Influence of the Associação Brasileira de Jurimetria (ABJ) and "R para Jurimetria"](#c28Z.xhtml_a1BU)

[Why Python for Jurimetrics?](#c28V.xhtml)

[Who Is This Book For?](#c28R.xhtml)

[Structure of the Book](#c28K.xhtml)

[Next Step: Chapter 2 - Introduction to Jurimetrics](#c28F.xhtml)

[Chapter 2: Introduction to Jurimetrics](#c28B.xhtml)

[2.1 What is Jurimetrics?](#c28B.xhtml_a1FR)

[2.2 Types of Studies in Jurimetrics](#c287.xhtml)

[2.3 Study 1: Criminal Chambers Analysis](#c283.xhtml)

[Context](#c27Z.xhtml)

[Findings](#c27V.xhtml)

[Data Visualization](#c27R.xhtml)

[2.4 Study 2: Specialization of Business Courts](#c27K.xhtml)

[2.4.1 Contextualization](#c27F.xhtml)

[2.4.2 Additional Challenge: Hidden Figures](#c27B.xhtml)

[2.4.3 Revisiting Complexity](#c277.xhtml)

[2.5 Study 3: CAPTCHAs in Legal Data Access](#c273.xhtml)

[Overview](#c26Z.xhtml)

[Addressing CAPTCHAs in Legal Research](#c26V.xhtml)

[Example: Using OCR to Solve Text-Based CAPTCHAs](#c26R.xhtml)

[2.6 Caution in Jurimetric Research](#c26K.xhtml)

[2.7 Course Organization](#c26F.xhtml)

[2.8 Necessary Setup for the Course](#c26B.xhtml)

[2.8.1 Required Python Packages](#c267.xhtml)

[2.8.2 Setting Up Selenium for Web Scraping](#c263.xhtml)

[2.8.3 Configuring Tesseract for CAPTCHA Processing](#c25Z.xhtml)

[2.9 Assignments and Exercises (Estimated Time: 30 Minutes)](#c25V.xhtml)

[2.9.1 Exercise 1: Analyzing Court Decisions](#c25R.xhtml)

[Dataset Sample (CSV format)](#c25R.xhtml_a1CH)

[2.9.2 Exercise 2: Scraping Court Data](#c25K.xhtml)

[2.9.3 Exercise 3: CAPTCHA Text Extraction](#c25F.xhtml)

[Summary of Chapter 2](#c25B.xhtml)

[Next Steps: Chapter 3 - Importing Legal Data](#c257.xhtml)

[Chapter 3 - Importing Legal Data](#c253.xhtml)

[3.0.1 Setup](#c253.xhtml_a1BW)

[Setting Up the Environment](#c24Z.xhtml)

[3.1 Pipe Operator in Data Processing](#c24V.xhtml)

[3.1.1 Recipe-Style Data Processing](#c24R.xhtml)

[3.2 Using the inspect Module](#c24K.xhtml)

[3.3 Web Scraping with requests, xml2, and BeautifulSoup](#c24F.xhtml)

[3.3.1 GET and POST Requests](#c24B.xhtml)

[3.3.2 Exercises](#c247.xhtml)

[3.3.3 Handling Sessions and Cookies](#c243.xhtml)

[3.3.4 Additional Functions in requests](#c23Z.xhtml)

[3.3.5 Key Functions in BeautifulSoup](#c23V.xhtml)

[3.3.6 Using CSS Selectors and XPath](#c23R.xhtml)

[3.4 Best Practices for Web Scraping](#c23K.xhtml)

[3.4.1 Initial Considerations](#c23F.xhtml)

[3.5 Listing Legal Cases](#c23B.xhtml)

[3.6 Using ESAJ to List Cases](#c237.xhtml)

[3.6.1 Searching by Keywords](#c233.xhtml)

[3.6.2 Searching by Dates](#c22Z.xhtml)

[3.6.3 Case Classification Tables](#c22V.xhtml)

[3.6.4 Automating Case Downloads](#c22R.xhtml)

[3.6.5-3.6.7 Data Cleaning and Exercises](#c22K.xhtml)

[3.7 Extracting Data from DJE](#c22F.xhtml)

[3.7.1 Exercise](#c22B.xhtml)

[3.8 Downloading Legal Documents](#c227.xhtml)

[3.9 Processing Legal Documents](#c223.xhtml)

[3.9.1 Parsing CPOSG](#c21Z.xhtml)

[3.10 Using abjutils](#c21V.xhtml)

[3.11 Summary](#c21R.xhtml)

[Chapter 4 - Data Transformation 1](#c21K.xhtml)

[4.0.1 Setup](#c21K.xhtml_a1DX)

[Installing Required Libraries](#c21F.xhtml)

[Loading Libraries and Setting Up the Environment](#c21B.xhtml)

[4.1 Review of Data Transformation Concepts](#c217.xhtml)

[4.2 Handling Dates with Python's datetime Library](#c213.xhtml)

[Parsing and Formatting Dates](#c20Z.xhtml)

[Calculating Time Differences](#c20V.xhtml)

[4.2.1 Exercises](#c20R.xhtml)

[4.3 Text Processing with Regular Expressions and string Methods](#c20K.xhtml)

[4.3.1 Basic Rules for Handling Legal Text Data](#c20F.xhtml)

[4.3.2 Functions for Handling Text](#c20B.xhtml)

[4.4 Regular Expressions for Legal Data Extraction](#c207.xhtml)

[4.4.1 Quantifiers](#c203.xhtml)

[4.4.2 Character Sets](#c1ZZ.xhtml)

[4.4.3 Miscellaneous Regex Functions](#c1ZV.xhtml)

[4.5 Example: Transforming Judicial Decisions from São Paulo’s Criminal Chambers](#c1ZR.xhtml)

[4.6 Data Transformation Using pandas (Alternative to dplyr and tidyr)](#c1ZK.xhtml)

[4.6.1 Key Features of pandas for Data Transformation](#c1ZF.xhtml)

[4.6.2 Five Essential Functions](#c1ZB.xhtml)

[4.6.3 Selecting Columns (select)](#c1Z7.xhtml)

[4.6.4 Filtering Data (filter)](#c1Z3.xhtml)

[4.6.5 Creating New Variables (mutate)](#c1YZ.xhtml)

[4.6.6 Sorting Data (arrange)](#c1YV.xhtml)

[4.6.7 Summarizing Data (summarise)](#c1YR.xhtml)

[4.6.8 Reshaping Data (gather and spread)](#c1YK.xhtml)

[4.7 Finalizing the Criminal Chambers Analysis](#c1YF.xhtml)

[Summary of Chapter 4](#c1YB.xhtml)

[Chapter 5 - Data Transformation 2](#c1Y7.xhtml)

[5.0.1 Last Time: Summary of Data Transformations](#c1Y7.xhtml_a1D6)

[5.0.2 Setup](#c1Y3.xhtml)

[5.1 Data Transformation Functions](#c1XZ.xhtml)

[5.1.1 Reshaping Data with melt (Equivalent to gather in tidyr)](#c1XV.xhtml)

[5.1.2 Pivoting Data with pivot_table (Equivalent to spread in tidyr)](#c1XR.xhtml)

[5.1.3 Combining and Splitting Columns](#c1XK.xhtml)

[Merging Two Text Columns](#c1XK.xhtml_a1CE)

[Splitting a Column into Multiple Parts](#c1XK.xhtml_a1B2)

[5.1.4 Nesting and Unnesting Lists](#c1XF.xhtml)

[5.1.5 Merging Legal Datasets (Joins)](#c1XB.xhtml)

[Merging Two Datasets on Case ID](#c1XB.xhtml_a1CC)

[5.1.6 Handling Duplicate Legal Cases](#c1X7.xhtml)

[5.2 Finalizing the Analysis of Criminal Chambers](#c1X3.xhtml)

[5.2.1 Distribution of Case Types per Chamber](#c1WZ.xhtml)

[5.2.2 Number of Decisions Issued Per Week](#c1WV.xhtml)

[5.2.3 Proportion of Decisions per Chamber](#c1WR.xhtml)

[5.3 Iteration and Functional Programming in Data Processing](#c1WK.xhtml)

[5.3.1 Basic Iterations](#c1WF.xhtml)

[5.3.2 Intermediate Iterations with apply](#c1WB.xhtml)

[5.3.3 Advanced Iterations Using map](#c1W7.xhtml)

[5.3.4 Data Reduction and Accumulation](#c1W3.xhtml)

[5.4 Example: Formatting Legal Documents](#c1VZ.xhtml)

[5.5 Calculating Time Intervals in Legal Cases](#c1VV.xhtml)

[5.5.1 Movement Statistics](#c1VR.xhtml)

[5.5.2 Calculating Legal Case Durations](#c1VK.xhtml)

[5.5.3 Results](#c1VF.xhtml)

[5.5.4 Wrap-Up of Data Transformation](#c1VB.xhtml)

[Chapter 6 - Predictive Models in Legal Analytics](#c1V7.xhtml)

[6.0.1 Setup](#c1V7.xhtml_a1DN)

[Installing the Required Packages](#c1V3.xhtml)

[Loading Libraries](#c1UZ.xhtml)

[6.1 Survival Analysis in Legal Cases](#c1UV.xhtml)

[6.1.1 Dataset for Survival Analysis](#c1UR.xhtml)

[6.1.2 Fitting a Survival Model](#c1UK.xhtml)

[6.1.3 Survival Curves and Comparisons](#c1UF.xhtml)

[6.2 CAPTCHA Recognition and Breaking](#c1UB.xhtml)

[6.3 Using decryptr for CAPTCHA Solving](#c1U7.xhtml)

[6.3.1 Assumptions](#c1U3.xhtml)

[6.3.2 Installation](#c1TZ.xhtml)

[6.3.3 CAPTCHA Processing Pipeline](#c1TV.xhtml)

[6.3.8 Breaking a CAPTCHA](#c1TR.xhtml)

[6.4 Case Segmentation in Legal Analytics](#c1TK.xhtml)

[6.5 Structuring Data for Predictive Models](#c1TF.xhtml)

[6.5.1 Response Variables](#c1TB.xhtml)

[6.5.2 Explanatory Variables](#c1T7.xhtml)

[6.6 Neural Networks for Legal Case Predictions](#c1T3.xhtml)

[6.7 Logistic Regression for Case Predictions](#c1SZ.xhtml)

[6.8 Deviance Function for Model Evaluation](#c1SV.xhtml)

[6.9 Convolutional Neural Networks (CNNs) for CAPTCHA Recognition](#c1SR.xhtml)

[6.10 Course Wrap-Up](#c1SK.xhtml)

[References and Acknowledgments](#c1SF.xhtml)

[Influence of "R para Jurimetria"](#c1SF.xhtml_a1C3)

[References](#c1SB.xhtml)

[Books and Papers on Jurimetrics](#c1S7.xhtml)

[Machine Learning and NLP in Legal Data Science](#c1S3.xhtml)

[Python Data Science for Legal Analytics](#c1RZ.xhtml)

[Automated Data Collection and Web Scraping](#c1RV.xhtml)

[Statistical and Computational Legal Research](#c1RR.xhtml)

[Final Notes](#c1RJ.xhtml)

* * *

Chapter 1: Introduction

## What is Jurimetrics?

Jurimetrics is the application of quantitative, statistical, and computational methods to the study of law. Unlike traditional legal research, which is often qualitative and relies on doctrinal analysis, jurimetrics introduces data-driven decision-making to analyze judicial systems, predict case outcomes, and assess legal processes objectively.

The field has evolved significantly over the years, with big data, artificial intelligence, and machine learning playing an increasingly central role in legal analytics, automation, and policy evaluation. Courts, law firms, and policymakers worldwide are now leveraging data science to enhance judicial efficiency, optimize case strategy, and ensure fairer legal proceedings.

This book presents a Python-based approach to jurimetrics, allowing legal professionals and researchers to:

●        Extract and analyze court decisions.

●        Use predictive modeling to estimate case durations and rulings.

●        Automate legal data retrieval through web scraping.

●        Apply natural language processing (NLP) to classify judicial texts.

●        Build machine learning models for legal outcome prediction.

By providing hands-on examples and real-world case studies, this book enables lawyers, data scientists, and legal researchers to explore empirical legal research with Python.

* * *

## Influence of the Associação Brasileira de Jurimetria (ABJ) and "R para Jurimetria"

This book was inspired by the pioneering work of the Associação Brasileira de Jurimetria (ABJ), which has been at the forefront of empirical legal research in Brazil. The ABJ developed the "R para Jurimetria" project, a comprehensive framework that applied R programming to legal data analysis.

The original "R para Jurimetria" project, available at:

[GitHub Repository - R para Jurimetria](https://github.com/abjur/r4jurimetrics),

introduced structured methodologies for:

●        Retrieving and structuring judicial data.

●        Applying statistical analysis to case law.

●        Conducting survival analysis on legal proceedings.

●        Building predictive models to assess judicial efficiency.

The ABJ's initiative demonstrated the power of computational techniques in legal studies, setting a foundation for future research in the field.

This book extends those methodologies by translating the core principles into Python, expanding access to a broader audience of legal data scientists, practitioners, and policymakers. While R remains a powerful tool for jurimetrics, Python offers additional flexibility with machine learning, deep learning, and automation capabilities, making it a natural evolution in empirical legal research.

For more information about ABJ's work in jurimetrics, visit:

●        Website: [](https://www.abj.org.br/)[https://www.abj.org.br](https://www.abj.org.br/)

●        GitHub Repository: [](https://github.com/abjur/r4jurimetrics)[https://github.com/abjur/r4jurimetrics](https://github.com/abjur/r4jurimetrics)

This book aims to continue the mission of ABJ by providing practical applications of data science to legal analytics, ensuring that jurimetrics remains an accessible and evolving field.

* * *

Why Python for Jurimetrics?

Python has become the dominant programming language for data science due to its:

●        Extensive libraries for data manipulation (pandas, numpy).

●        Advanced machine learning frameworks (scikit-learn, tensorflow).

●        Natural language processing capabilities (nltk, spacy).

●        Robust web scraping tools (beautifulsoup4, selenium).

By leveraging Python’s vast ecosystem, this book enables legal professionals to analyze, visualize, and predict legal trends with practical examples and real-world datasets.

* * *

Who Is This Book For?

This book is designed for:

●        Legal professionals who want to integrate data-driven methods into legal analysis.

●        Law students and researchers interested in empirical legal studies.

●        Data scientists looking to specialize in legal analytics.

●        Public policymakers and judges aiming to assess judicial efficiency through data.

While some programming experience is helpful, this book provides step-by-step guidance, making it accessible for those new to Python.

* * *

Structure of the Book

This book is divided into six core sections, each addressing a crucial aspect of jurimetrics with Python:

1.  Introduction to Jurimetrics – Definition, history, and applications.
2.  Data Collection – Extracting legal data from public sources.
3.  Data Transformation – Cleaning, structuring, and preparing legal datasets.
4.  Statistical Analysis – Applying quantitative methods to case law.
5.  Machine Learning for Legal Prediction – Training models to analyze legal trends.
6.  Deep Learning for Legal Data – Using neural networks to classify and analyze judicial texts.

Each chapter includes practical examples, exercises, and case studies to reinforce learning.

With the growing demand for data-driven legal insights, jurimetrics is no longer an academic concept but a necessity for modern legal systems. By combining legal expertise with Python’s analytical power, this book equips readers with the tools to understand, predict, and improve judicial processes.

This book serves as a Python-based extension of the methodologies pioneered by ABJ’s R para Jurimetria project, ensuring that empirical legal research remains adaptable to modern computational techniques.

* * *

Next Step: Chapter 2 - Introduction to Jurimetrics

In the next chapter, we will explore what jurimetrics is, its historical background, and how it is transforming the legal field. You will learn about different types of jurimetric studies and how data-driven approaches are changing legal research.

* * *

Chapter 2: Introduction to Jurimetrics

## 2.1 What is Jurimetrics?

Jurimetrics refers to the application of quantitative methods, particularly statistics and data analysis, to legal matters. This interdisciplinary field combines law and empirical research to analyze legal systems, predict case outcomes, and identify patterns within judicial decisions. By leveraging data-driven approaches, jurimetrics enhances the understanding of legal processes and supports more informed decision-making.

2.2 Types of Studies in Jurimetrics

Jurimetric studies can be categorized based on their focus and methodology. Common types include:

● Descriptive Studies: These studies aim to summarize and describe characteristics of legal phenomena, such as the frequency of certain types of cases or average sentencing lengths.

● Analytical Studies: These involve examining relationships between variables, such as the correlation between legal representation quality and case outcomes.

● Predictive Studies: Utilizing statistical models to forecast future legal events, like predicting the likelihood of a case being overturned on appeal.

●        Comparative Studies: Comparing legal systems or practices across different jurisdictions to identify best practices or areas needing reform.

●        Experimental Studies: Conducting controlled experiments to test hypotheses about legal processes or behaviors.

2.3 Study 1: Criminal Chambers Analysis

Context

In criminal law, a critical question arises: at what stage should a defendant begin serving their sentence? Balancing the principle of ample defense with the known sluggishness of courts presents a complex issue. To explore this, a study analyzed 157,379 second-instance decisions from the São Paulo Court of Justice (TJSP), focusing on 57,625 appeals against the Public Prosecutor's Office, all rendered between January 1, 2014, and December 31, 2014, across sixteen Criminal Chambers and four Extraordinary Chambers.

Findings

The analysis revealed significant discrepancies among the chambers. Some chambers had over 75% of appeals denied (e.g., the fourth and sixth chambers), while others had less than 30% denied (e.g., the first, second, and twelfth chambers). This variation could be attributed to:

1.  Non-Random Case Distribution: Cases might not be randomly assigned to chambers, leading to a selection bias based on case type.

2.  Divergent Judicial Behavior: Judges in different chambers may exhibit varying decision-making patterns, even for similar cases.

Data Visualization

To illustrate these findings, consider the following Python code that visualizes the distribution of appeal outcomes across different chambers:

| import matplotlib.pyplot as plt # Sample data representing the percentage of appeals denied per chamber
chambers = ['Chamber 1', 'Chamber 2', 'Chamber 4', 'Chamber 6', 'Chamber 12']
denied_appeals = [25, 28, 76, 80, 22]
plt.bar(chambers, denied_appeals, color='skyblue')
plt.xlabel('Chambers')
plt.ylabel('Percentage of Appeals Denied')
plt.title('Appeals Denied by Chamber')
plt.show() |

This bar chart highlights the disparities in appeal denial rates among the chambers.

2.4 Study 2: Specialization of Business Courts

2.4.1 Contextualization

Despite São Paulo being Brazil's largest business hub, its judicial district lacked specialized business courts. According to Provision No. 82/2011 of the TJSP, a court can only be established if the expected workload exceeds 1,800 cases per year, considering the complexity of the cases. Previous assessments indicated fewer than 1,800 business cases annually, making it challenging to justify the creation of specialized courts. However, business cases are generally more complex than civil cases, suggesting a need for specialized courts even if the quantitative threshold isn't met.

2.4.2 Additional Challenge: Hidden Figures

Determining the exact number of business cases filed annually in São Paulo is challenging due to imprecise records and inconsistent use of classification systems. Cases are often broadly categorized, leading to potential underestimation of specific case types—a phenomenon known as the "hidden figure." To estimate this, one approach is to calculate the proportion of specific cases within a broader category and apply this ratio to the total number of broadly classified cases.

For example, if 10% of cases in a sample are identified as business-related within a general "Civil Law" category, and there are 10,000 cases in that category, one might estimate around 1,000 business cases, acknowledging potential inaccuracies due to misclassification.

2.4.3 Revisiting Complexity

Comparing the complexity of business and civil cases involves metrics such as:

●        Total Processing Time: Duration from case filing to resolution.

●        Judicial Workload: Time judges spend on each case.

Studies have shown that business cases often require more judicial resources and longer processing times, underscoring the need for specialized courts.

2.5 Study 3: CAPTCHAs in Legal Data Access

Overview

CAPTCHAs are security measures designed to differentiate between human users and automated systems (bots). While they protect websites from malicious activities, they pose challenges for researchers attempting to perform web scraping for data collection, particularly in the legal domain.

Addressing CAPTCHAs in Legal Research

To access legal data protected by CAPTCHAs, researchers can employ several strategies:

1.  Manual Intervention: Pause automated scripts to allow manual CAPTCHA solving.

2.  Optical Character Recognition (OCR): Use OCR technologies to interpret and solve text-based CAPTCHAs.

3.  Machine Learning Models: Train models to recognize and solve specific CAPTCHA types, though this requires substantial data and computational resources.

4.  Third-Party Services: Utilize services that offer CAPTCHA-solving capabilities, keeping in mind ethical considerations and compliance with terms of service.

Example: Using OCR to Solve Text-Based CAPTCHAs

Below is an example of using Python's pytesseract library to attempt solving a simple text-based CAPTCHA:

| from PIL import Image import pytesseract
# Load the CAPTCHA image
captcha_image = Image.open('captcha_sample.png')
# Use OCR to extract text
captcha_text = pytesseract.image_to_string(captcha_image)
print(f'CAPTCHA Text: {captcha_text.strip()}') |

This script opens a CAPTCHA image and applies OCR to extract the text. The effectiveness of this approach depends on the CAPTCHA's complexity and clarity.

2.6 Caution in Jurimetric Research

When conducting jurimetric studies, researchers must exercise caution in several areas:

●        Data Privacy: Ensure compliance with data protection laws and anonymize sensitive information.

● Ethical Considerations: Avoid biases in data analysis and interpretation, and consider the potential impact of findings on individuals and communities.

●        Data Quality: Be vigilant about data accuracy, completeness, and reliability to ensure valid conclusions.

●        Legal Compliance: Adhere to relevant laws and regulations, especially when accessing and using judicial data.

2.7 Course Organization

This course is structured to provide a comprehensive understanding of jurimetrics, combining theoretical foundations with practical applications. Each chapter builds upon the previous, integrating real-world examples and hands-on exercises to reinforce learning.

2.8 Necessary Setup for the Course

To work efficiently with jurimetrics using Python, we need to install the required packages. These libraries will help with data extraction, web scraping, data manipulation, and machine learning for legal analysis.

2.8.1 Required Python Packages

The following packages will be essential for the course:

●        requests – For making HTTP requests to retrieve data.

●        beautifulsoup4 – For web scraping and parsing HTML.

●        pandas – For data manipulation and analysis.

●        numpy – For numerical computations.

●        scikit-learn – For machine learning applications in jurimetrics.

●        tensorflow – For deep learning models in advanced legal analytics.

●        matplotlib – For data visualization.

●        seaborn – For statistical data visualization.

●        selenium – For automating web browsers to interact with court websites.

●        pytesseract – For OCR-based CAPTCHA solving.

●        lxml – For parsing XML and HTML data.

●        spacy – For natural language processing in legal text analysis.

To install all the required libraries at once, run:

| pip install requests beautifulsoup4 pandas numpy scikit-learn tensorflow matplotlib seaborn selenium pytesseract lxml spacy |

If you are using Jupyter Notebook, ensure that your Python environment is up-to-date with:

| !pip install --upgrade pip |

* * *

2.8.2 Setting Up Selenium for Web Scraping

Since some legal data is protected by CAPTCHAs, we will use Selenium to automate browser interactions. To install the required drivers:

1.  Download Google Chrome and install the corresponding ChromeDriver from:

○        [ChromeDriver Download](https://chromedriver.chromium.org/downloads)

2.  Place the chromedriver.exe in a known directory.

3.  Use the following Python script to check if Selenium is working:

| from selenium import webdriver # Set up Chrome WebDriver
driver = webdriver.Chrome(executable_path="path/to/chromedriver")
# Open a legal website
driver.get("https://esaj.tjsp.jus.br/cpopg/open.do")
print("Webdriver is working correctly!")
driver.quit() |

Note: Replace "path/to/chromedriver" with the actual path where you saved chromedriver.exe.

* * *

2.8.3 Configuring Tesseract for CAPTCHA Processing

If you plan to use OCR (Optical Character Recognition) to handle CAPTCHAs, install Tesseract-OCR:

Windows:

○        Download from: [](https://github.com/UB-Mannheim/tesseract/wiki)[Tesseract-OCR](https://github.com/UB-Mannheim/tesseract/wiki)

○        Add the installation path to your system environment variables.

Linux:

| sudo apt install tesseract-ocr |

Mac (via Homebrew):

| brew install tesseract |

To test if Tesseract is installed correctly:

| import pytesseract from PIL import Image
# Load an example CAPTCHA image
image = Image.open("captcha_sample.png")
# Extract text from the image
captcha_text = pytesseract.image_to_string(image)
print("Extracted CAPTCHA text:", captcha_text) |

* * *

2.9 Assignments and Exercises (Estimated Time: 30 Minutes)

To consolidate your learning, complete the following exercises:

2.9.1 Exercise 1: Analyzing Court Decisions

Using the provided dataset of São Paulo Criminal Chambers' appeal decisions, answer the following questions:

1.  What is the average appeal rejection rate across all chambers?
2.  Which chamber rejects the most appeals?
3.  Create a bar plot showing rejection rates per chamber.

#### Dataset Sample (CSV format)

| Chamber | Appeals Reviewed | Appeals Rejected | Rejection Rate (%) |
| 1st | 12,000 | 3,000 | 25% |
| 2nd | 14,500 | 4,500 | 31% |
| 4th | 10,200 | 7,500 | 73% |
| 6th | 8,900 | 7,200 | 81% |

Use the following starter code:

| import pandas as pd import matplotlib.pyplot as plt
# Load dataset (replace with actual file path)
df = pd.read_csv("criminal_chambers.csv")
# Calculate average rejection rate
avg_rejection_rate = df["Rejection Rate (%)"].mean()
print(f"Average Rejection Rate: {avg_rejection_rate:.2f}%")
# Find chamber with the highest rejection rate
highest_rejection_chamber = df.loc[df["Rejection Rate (%)"].idxmax()]
print(f"Chamber with the highest rejection rate: {highest_rejection_chamber['Chamber']}")
# Create a bar plot
plt.figure(figsize=(10, 5))
plt.bar(df["Chamber"], df["Rejection Rate (%)"], color="gray")
plt.xlabel("Criminal Chamber")
plt.ylabel("Appeal Rejection Rate (%)")
plt.title("Appeal Rejection Rates by Criminal Chamber")
plt.show() |

* * *

2.9.2 Exercise 2: Scraping Court Data

Using Selenium, write a script to:

1.  Open the TJSP court case search page.
2.  Enter a case number into the search field.
3.  Pause execution to allow manual CAPTCHA solving.
4.  Extract and print the case details.

Use the following starter code:

| from selenium import webdriver from selenium.webdriver.common.by import By
import time
# Set up WebDriver
driver = webdriver.Chrome(executable_path="path/to/chromedriver")
driver.get("https://esaj.tjsp.jus.br/cpopg/open.do")
# Pause for manual CAPTCHA solving
input("Solve the CAPTCHA manually and press Enter to continue...")
# Extract case details
case_info = driver.find_element(By.CLASS_NAME, "fundocinza1").text
print("Case Details:", case_info)
driver.quit() |

* * *

2.9.3 Exercise 3: CAPTCHA Text Extraction

If you downloaded Tesseract-OCR, test your OCR pipeline by:

1.  Downloading a CAPTCHA image.
2.  Using pytesseract to extract text.
3.  Printing the recognized text.

| from PIL import Image import pytesseract
# Open CAPTCHA image
image = Image.open("captcha_sample.png")
# Extract text
captcha_text = pytesseract.image_to_string(image)
print("Recognized CAPTCHA Text:", captcha_text.strip()) |

* * *

Summary of Chapter 2

In this chapter, we explored:

●        What jurimetrics is and its significance in legal research

●        Types of jurimetric studies, including case law analysis and court efficiency

●        How judicial decision patterns in São Paulo’s criminal chambers vary significantly

●        The need for specialized business courts and how to estimate misclassified case volumes

●        CAPTCHAs as a barrier to legal data collection and possible solutions using Selenium and OCR

●        Ethical and legal considerations when working with judicial data

●        Essential Python packages and setup requirements for jurimetrics

●        Hands-on exercises to reinforce key concepts

* * *

Next Steps: Chapter 3 - Importing Legal Data

Now that we have covered the fundamentals of jurimetrics, the next step is to import and clean legal data. In the next chapter, we will explore:

●        Using APIs to access court decisions

●        Web scraping legal websites responsibly

●        Handling large datasets in Python

●        Preprocessing legal text for analysis

By mastering data collection, we will lay the foundation for predictive modeling, trend analysis, and automated legal research.

Chapter 3 - Importing Legal Data

## 3.0.1 Setup

Before we begin working with legal data, it is essential to set up a proper environment. The datasets we will handle come from court rulings, legal decisions, and public judicial databases, primarily focusing on the Brazilian judiciary system (TJSP, STJ, CNJ, etc.).

Setting Up the Environment

We will use Python for data retrieval, processing, and analysis. Ensure the following packages are installed:

| pip install requests pandas numpy beautifulsoup4 lxml selenium pytesseract |

For data visualization and machine learning, install:

| pip install matplotlib seaborn scikit-learn |

If working with natural language processing (NLP) for legal text analysis, install:

| pip install spacy nltk |

Verify your setup by importing the packages:

| import requests import pandas as pd
import numpy as np
from bs4 import BeautifulSoup
import matplotlib.pyplot as plt
import seaborn as sns |

* * *

3.1 Pipe Operator in Data Processing

In R, the tidyverse library provides the pipe operator (%>%) to create streamlined data transformation pipelines. Python offers chained method calls or the pipe library as alternatives.

3.1.1 Recipe-Style Data Processing

Consider a scenario where we need to filter, group, and summarize judicial decisions. In R, the dplyr package allows:

| df %>% filter(tribunal == "TJSP") %>%
  group_by(ano) %>%
  summarize(total_casos = n())
The Python equivalent using Pandas:
df = df[df["tribunal"] == "TJSP"].groupby("ano")["id_processo"].count().reset_index()
df.rename(columns={"id_processo": "total_casos"}, inplace=True)
Alternatively, using df.pipe():
import pandas as pd
df = pd.DataFrame({"tribunal": ["TJSP", "STJ", "TJSP"], "ano": [2020, 2020, 2021], "id_processo": [1, 2, 3]})
df = (
    df.pipe(lambda d: d[d["tribunal"] == "TJSP"])
    .groupby("ano")["id_processo"]
    .count()
    .reset_index()
    .rename(columns={"id_processo": "total_casos"})
)
print(df) |

This technique ensures clean and readable code for complex data transformations.

* * *

3.2 Using the inspect Module

The inspect module in Python is useful for introspection, allowing us to examine functions, classes, and objects dynamically.

Example: Inspecting a Web Scraper Function

| import inspect def  scrape_legal_data(url):
    response = requests.get(url)
    return BeautifulSoup(response.text, "html.parser")
print(inspect.getsource(scrape_legal_data)) |

This allows for better debugging and understanding of code structure.

* * *

3.3 Web Scraping with requests, xml2, and BeautifulSoup

3.3.1 GET and POST Requests

Many judicial sites provide case data through HTTP requests. The requests library allows us to fetch this data:

| url = "https://esaj.tjsp.jus.br/cpopg/open.do" response = requests.get(url)
if response.status_code == 200:
    print("Successful request")
else:
    print("Failed request") |

For authenticated POST requests (e.g., logging in to retrieve case details):

| session = requests.Session() payload = {"username": "user", "password": "pass"}
login_url = "https://example.com/login"
response = session.post(login_url, data=payload)
print(response.status_code) |

* * *

3.3.2 Exercises

1.  Extract the HTML content of a TJSP case search page.
2.  Identify and extract case numbers from the HTML.
3.  Parse case information using BeautifulSoup.

* * *

3.3.3 Handling Sessions and Cookies

To maintain login sessions, use requests.Session():

| session = requests.Session() session.get("https://esaj.tjsp.jus.br/cpopg/open.do")
cookies = session.cookies.get_dict()
print(cookies) |

* * *

3.3.4 Additional Functions in requests

●        requests.head() – Retrieve headers without downloading content.

●        requests.put() – Send data updates to a server.

●        requests.delete() – Remove data via API endpoints.

* * *

3.3.5 Key Functions in BeautifulSoup

Extracting case summaries from a legal website:

| from bs4 import BeautifulSoup soup = BeautifulSoup(response.text, "html.parser")
cases = soup.find_all("div", class_="case-summary")
for case in cases:
    print(case.text.strip()) |

* * *

3.3.6 Using CSS Selectors and XPath

Extracting case details using CSS and XPath:

| cases = soup.select(".case-summary") for case in cases:
    print(case.text.strip()) |

* * *

3.4 Best Practices for Web Scraping

3.4.1 Initial Considerations

●        Check the site's robots.txt to confirm scraping permissions.

●        Use headers and user-agents to mimic a real browser.

●        Respect rate limits to avoid being blocked.

* * *

3.5 Listing Legal Cases

Extracting a list of cases from TJSP:

| soup = BeautifulSoup(response.text, "html.parser") cases = [case.text.strip() for case in soup.find_all("td", class_="case-number")]
df = pd.DataFrame({"case_number": cases})
print(df.head()) |

* * *

3.6 Using ESAJ to List Cases

3.6.1 Searching by Keywords

Automating a case search:

| search_url = "https://esaj.tjsp.jus.br/cpopg/open.do" params = {"search": "habeas corpus"}
response = requests.get(search_url, params=params)
print(response.text) |

* * *

3.6.2 Searching by Dates

Filtering cases within a date range:

| params = {"start_date": "2022-01-01", "end_date": "2022-12-31"} response = requests.get(search_url, params=params) |

* * *

3.6.3 Case Classification Tables

Converting case categories into structured data:

| data = {"class": ["Civil", "Criminal", "Business"], "count": [1200, 800, 450]} df = pd.DataFrame(data)
print(df) |

* * *

3.6.4 Automating Case Downloads

Downloading court rulings in bulk:

| files = ["https://example.com/case1.pdf", "https://example.com/case2.pdf"] for file in files:
    response = requests.get(file)
    with open(file.split("/")[-1], "wb") as f:
        f.write(response.content) |

* * *

3.6.5-3.6.7 Data Cleaning and Exercises

1.  Identify missing fields in case data.
2.  Standardize date formats.
3.  Remove duplicate cases.

* * *

3.7 Extracting Data from DJE

3.7.1 Exercise

1.  Retrieve DJE legal notices.
2.  Extract publication dates.

* * *

3.8 Downloading Legal Documents

Extracting PDFs from court archives:

| pdf_url = "https://example.com/document.pdf" response = requests.get(pdf_url)
with open("document.pdf", "wb") as file:
    file.write(response.content) |

* * *

3.9 Processing Legal Documents

3.9.1 Parsing CPOSG

Using OCR to extract text from scanned court documents:

| import pytesseract from PIL import Image
image = Image.open("document.png")
text = pytesseract.image_to_string(image)
print(text) |

* * *

3.10 Using abjutils

Parsing legal process numbers:

| def  format_case_number(case):     return  f"{case[:4]}-{case[4:]}"
print(format_case_number("2023123456")) |

* * *

3.11 Summary

●        Imported and processed court case data

●        Used requests, BeautifulSoup, and Selenium

●        Extracted legal cases from TJSP and DJE

●        Cleaned and formatted judicial records

●        Downloaded and parsed legal documents

Next, we will explore machine learning applications in legal analytics.

* * *

Chapter 4 - Data Transformation 1

## 4.0.1 Setup

Before diving into data transformation, it is necessary to configure the working environment. The goal is to ensure that all essential libraries are installed and properly loaded.

Installing Required Libraries

Ensure you have the following Python packages installed:

| pip install pandas numpy datetime regex |

Loading Libraries and Setting Up the Environment

| import pandas as pd import numpy as np
import datetime as dt
import re |

With the environment set, we can proceed to data transformation techniques, which are critical for handling legal datasets, case records, and judicial decisions.

* * *

4.1 Review of Data Transformation Concepts

Data transformation involves cleaning, restructuring, and modifying datasets to make them suitable for analysis. Common transformations include:

●        Handling missing values

●        Reformatting dates and timestamps

●        Standardizing text fields

●        Applying regex for text extraction

●        Filtering and grouping data efficiently

Throughout this chapter, we will explore these transformations in the context of legal datasets.

* * *

4.2 Handling Dates with Python's datetime Library

Dates play a crucial role in legal analytics, such as tracking case durations, court filings, and decision times. The lubridate package in R is commonly used for date manipulations. In Python, we use the datetime and pandas libraries.

Parsing and Formatting Dates

| df = pd.DataFrame({"case_id": [1, 2, 3], "date_filed": ["01/02/2020", "15/03/2021", "07/06/2019"]}) # Convert strings to datetime format
df["date_filed"] = pd.to_datetime(df["date_filed"], format="%d/%m/%Y")
print(df) |

Calculating Time Differences

| df["days_since_filing"] = (pd.to_datetime("today") - df["date_filed"]).dt.days print(df) |

* * *

4.2.1 Exercises

1.  Convert the following dates into datetime objects: "2023-04-15", "15/02/2022", "March 10, 2021".
2.  Compute the average time between case filings and resolutions.

* * *

4.3 Text Processing with Regular Expressions and string Methods

Legal datasets often contain inconsistent text formatting, requiring string manipulation and regex processing.

4.3.1 Basic Rules for Handling Legal Text Data

●        Remove extra spaces

●        Standardize capitalization

●        Extract numeric case identifiers

●        Remove special characters

Example of text standardization:

| df["case_text"] = df["case_text"].str.lower().str.strip() |

4.3.2 Functions for Handling Text

Using regex to extract case numbers:

| df["case_number"] = df["case_text"].str.extract(r"(\d{4}-\d{2}\.\d{4}\.\d{1}\.\d{2}\.\d{4})") |

* * *

4.4 Regular Expressions for Legal Data Extraction

Regular expressions (regex) allow pattern-based text extraction.

4.4.1 Quantifiers

●        \d+ → Matches one or more digits

●        \w+ → Matches one or more word characters

●        .*? → Matches any character, lazily

4.4.2 Character Sets

Extracting CPF or CNPJ numbers:

| df["cpf"] = df["text"].str.extract(r"(\d{3}\.\d{3}\.\d{3}-\d{2})") |

4.4.3 Miscellaneous Regex Functions

Extracting case types:

| df["case_type"] = df["text"].str.extract(r"(criminal&#124;civil&#124;business)") |

* * *

4.5 Example: Transforming Judicial Decisions from São Paulo’s Criminal Chambers

Given a dataset of court decisions, we will:

1.  Standardize date formats
2.  Extract case numbers
3.  Categorize decision types

| df["decision_date"] = pd.to_datetime(df["decision_date"], errors="coerce") df["case_number"] = df["case_text"].str.extract(r"(\d{7}-\d{2}\.\d{4}\.\d{1}\.\d{2}\.\d{4})")
df["case_type"] = df["case_text"].str.extract(r"(criminal&#124;civil&#124;business)", flags=re.IGNORECASE) |

* * *

4.6 Data Transformation Using pandas (Alternative to dplyr and tidyr)

4.6.1 Key Features of pandas for Data Transformation

●        Efficient filtering and selecting.

●        Grouping and summarizing large datasets.

●        Handling missing and duplicated values.

4.6.2 Five Essential Functions

| Function | Purpose |
| select | Select specific columns |
| filter | Filter rows based on conditions |
| mutate | Create new variables |
| arrange | Sort values |
| summarise | Aggregate data |

* * *

4.6.3 Selecting Columns (select)

| df_selected = df[["case_id", "decision_date"]] |

* * *

4.6.4 Filtering Data (filter)

| df_filtered = df[df["case_type"] == "criminal"] |

* * *

4.6.5 Creating New Variables (mutate)

| df["days_to_decision"] = (df["decision_date"] - df["date_filed"]).dt.days |

* * *

4.6.6 Sorting Data (arrange)

| df_sorted = df.sort_values(by="decision_date", ascending=False) |

* * *

4.6.7 Summarizing Data (summarise)

| df_summary = df.groupby("case_type")["days_to_decision"].mean().reset_index() |

* * *

4.6.8 Reshaping Data (gather and spread)

| df_pivot = df.pivot(index="case_id", columns="case_type", values="days_to_decision") |

* * *

4.7 Finalizing the Criminal Chambers Analysis

The final transformation step is to compile a structured summary:

1.  Filter cases by chamber
2.  Calculate decision times
3.  Identify patterns in legal rulings

| df_summary = df.groupby("chamber")["days_to_decision"].mean().reset_index() |

Using data transformation, we prepare legal datasets for statistical modeling and predictive analysis.

* * *

Summary of Chapter 4

●        Set up the Python environment for data transformation

●        Processed legal dates using datetime

●        Applied regex for extracting legal information

●        Used pandas for data cleaning and summarization

●        Finalized a structured dataset for legal case analysis

The next chapter will explore statistical modeling for legal analytics, including machine learning applications in law.

* * *

Chapter 5 - Data Transformation 2

## 5.0.1 Last Time: Summary of Data Transformations

In the previous chapter, we focused on preprocessing and structuring legal data using Python. We covered:

●        Handling dates and timestamps in legal records.

●        Applying regular expressions to extract case numbers and text-based data.

●        Using pandas for data cleaning and summarization.

Now, we will continue by exploring advanced data transformation techniques, including reshaping data, joining datasets, handling duplicates, iterative processing, and calculating time intervals.

* * *

5.0.2 Setup

Ensure you have the necessary packages installed before proceeding:

| pip install pandas numpy datetime regex |

Load the required libraries:

| import pandas as pd import numpy as np
import datetime as dt
import re |

This setup allows us to work efficiently with judicial datasets, which often require complex transformations to be useful for analysis.

* * *

5.1 Data Transformation Functions

5.1.1 Reshaping Data with melt (Equivalent to gather in tidyr)

Reshaping wide-format data into long-format.

| df = pd.DataFrame({     "case_id": [1, 2, 3],
    "criminal_cases": [5, 3, 8],
    "civil_cases": [2, 4, 7]
})
df_long = df.melt(id_vars=["case_id"], var_name="case_type", value_name="count")
print(df_long) |

This transformation is useful when dealing with legal case distributions across different categories.

* * *

5.1.2 Pivoting Data with pivot_table (Equivalent to spread in tidyr)

Converting long-format data back into wide-format.

| df_wide = df_long.pivot_table(index="case_id", columns="case_type", values="count").reset_index() print(df_wide) |

This helps in restructuring datasets for comparative analysis.

* * *

5.1.3 Combining and Splitting Columns

#### Merging Two Text Columns

| df["full_case_id"] = df["case_id"].astype(str) + "-" + df["criminal_cases"].astype(str) print(df) |

#### Splitting a Column into Multiple Parts

| df[["prefix", "suffix"]] = df["full_case_id"].str.split("-", expand=True) print(df) |

These techniques are useful for standardizing case numbers.

* * *

5.1.4 Nesting and Unnesting Lists

Creating nested data structures.

| df_nested = df.groupby("case_id")["criminal_cases"].apply(list).reset_index() print(df_nested)
Unnesting a column:
df_exploded = df_nested.explode("criminal_cases")
print(df_exploded) |

This is beneficial for handling court case metadata.

* * *

5.1.5 Merging Legal Datasets (Joins)

#### Merging Two Datasets on Case ID

| df1 = pd.DataFrame({"case_id": [1, 2, 3], "court": ["TJSP", "STJ", "TRF"]}) df2 = pd.DataFrame({"case_id": [2, 3, 4], "decision": ["Granted", "Denied", "Pending"]})
df_merged = pd.merge(df1, df2, on="case_id", how="inner")
print(df_merged) |

This is useful when combining case metadata with decision outcomes.

* * *

5.1.6 Handling Duplicate Legal Cases

Removing duplicates based on case ID.

| df.drop_duplicates(subset=["case_id"], keep="first", inplace=True) |

This ensures data integrity in judicial databases.

* * *

5.2 Finalizing the Analysis of Criminal Chambers

5.2.1 Distribution of Case Types per Chamber

Analyzing how cases are distributed among chambers.

| df_grouped = df.groupby("court")["criminal_cases"].sum().reset_index() print(df_grouped) |

* * *

5.2.2 Number of Decisions Issued Per Week

Calculating weekly case volumes.

| df["decision_date"] = pd.to_datetime(df["decision_date"]) df["week"] = df["decision_date"].dt.isocalendar().week
df_weekly = df.groupby("week")["case_id"].count().reset_index()
print(df_weekly) |

* * *

5.2.3 Proportion of Decisions per Chamber

| df["proportion"] = df["criminal_cases"] / df["criminal_cases"].sum() print(df) |

This allows quantitative evaluation of judicial workloads.

* * *

5.3 Iteration and Functional Programming in Data Processing

5.3.1 Basic Iterations

Looping over a dataset.

| for index, row in df.iterrows():     print(f"Case ID: {row['case_id']}, Court: {row['court']}") |

* * *

5.3.2 Intermediate Iterations with apply

Applying functions to an entire column.

| df["case_length"] = df["decision_date"].apply(lambda x: (dt.datetime.today() - x).days) print(df) |

* * *

5.3.3 Advanced Iterations Using map

Applying transformations with map.

| df["case_type"] = df["case_id"].map(lambda x: "Criminal"  if x % 2 == 0 else  "Civil") print(df) |

* * *

5.3.4 Data Reduction and Accumulation

Computing cumulative sums.

| df["cumulative_cases"] = df["criminal_cases"].cumsum() print(df) |

* * *

5.4 Example: Formatting Legal Documents

Transforming case text for structured storage.

| df["formatted_text"] = df["case_text"].str.lower().str.replace("\n", " ").str.strip() print(df) |

* * *

5.5 Calculating Time Intervals in Legal Cases

5.5.1 Movement Statistics

Tracking case movements.

| df["days_between_movements"] = df["decision_date"].diff().dt.days print(df) |

* * *

5.5.2 Calculating Legal Case Durations

| df["case_duration"] = (df["decision_date"] - df["date_filed"]).dt.days print(df) |

* * *

5.5.3 Results

Summarizing case durations.

| df_summary = df.groupby("court")["case_duration"].mean().reset_index() print(df_summary) |

* * *

5.5.4 Wrap-Up of Data Transformation

In this chapter, we covered:

●        Reshaping datasets using melt and pivot

●        Merging legal case records

●        Handling missing data and duplicates

●        Applying functional programming to legal analytics

●        Computing case durations and movement statistics

The next chapter will focus on building predictive models for legal case outcomes.

* * *

Chapter 6 - Predictive Models in Legal Analytics

## 6.0.1 Setup

Before implementing predictive models in legal analytics, it is necessary to ensure that the environment is configured with the required libraries. These will be used for data preprocessing, survival analysis, machine learning, and neural networks.

Installing the Required Packages

| pip install pandas numpy scikit-learn tensorflow keras lifelines matplotlib seaborn |

Loading Libraries

| import pandas as pd import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from lifelines import KaplanMeierFitter
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from tensorflow import keras
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Conv2D, Flatten, MaxPooling2D |

With this setup, we can now proceed to building models for case duration analysis, CAPTCHA solving, and legal case prediction.

* * *

6.1 Survival Analysis in Legal Cases

Survival analysis is useful in estimating the time it takes for an event to occur, such as the resolution of a lawsuit or the likelihood of a case being appealed.

6.1.1 Dataset for Survival Analysis

The dataset should contain:

●        Case ID

●        Date of Filing

●        Date of Resolution (or censoring)

●        Case Type

●        Outcome Status (Closed, Pending, Appealed)

Example dataset:

| df = pd.DataFrame({  "case_id": [1, 2, 3, 4, 5],
 "date_filed": pd.to_datetime(["2020-01-01", "2021-06-15", "2019-07-22", "2020-05-10", "2022-03-03"]),
 "date_resolved": pd.to_datetime(["2022-05-10", "2023-01-12", None, "2022-12-01", None]),
 "case_type": ["Criminal", "Civil", "Business", "Criminal", "Civil"],
 "outcome": [1, 1, 0, 1, 0] # 1 = Resolved, 0 = Pending
})
df["days_to_resolution"] = (df["date_resolved"] - df["date_filed"]).dt.days |

* * *

6.1.2 Fitting a Survival Model

We apply the Kaplan-Meier estimator to analyze how long it takes for legal cases to be resolved.

| kmf = KaplanMeierFitter() # Fit only resolved cases
resolved_cases = df.dropna(subset=["days_to_resolution"])
kmf.fit(resolved_cases["days_to_resolution"], event_observed=resolved_cases["outcome"])
# Plot survival curves
kmf.plot_survival_function()
plt.title("Survival Analysis of Legal Cases")
plt.xlabel("Days to Resolution")
plt.ylabel("Survival Probability")
plt.show() |

* * *

6.1.3 Survival Curves and Comparisons

Comparing survival curves between criminal and civil cases.

| for case_type in df["case_type"].unique():     subset = resolved_cases[resolved_cases["case_type"] == case_type]
    kmf.fit(subset["days_to_resolution"], event_observed=subset["outcome"], label=case_type)
    kmf.plot_survival_function()
plt.title("Survival Analysis by Case Type")
plt.xlabel("Days to Resolution")
plt.ylabel("Survival Probability")
plt.legend()
plt.show() |

* * *

6.2 CAPTCHA Recognition and Breaking

Judicial websites use CAPTCHAs to prevent automated data extraction. Here, we build an image classification model to recognize CAPTCHA characters.

* * *

6.3 Using decryptr for CAPTCHA Solving

The decryptr package (originally for R) can be implemented using OCR techniques and deep learning models.

6.3.1 Assumptions

●        The CAPTCHA images follow a standardized format.

●        They contain single or multiple characters.

●        They use distorted text to prevent easy recognition.

* * *

6.3.2 Installation

To install an alternative Python-based CAPTCHA solver:

| pip install pytesseract opencv-python |

* * *

6.3.3 CAPTCHA Processing Pipeline

1.  Download CAPTCHA images
2.  Preprocess images for OCR
3.  Train a neural network to classify characters
4.  Evaluate accuracy

| import cv2 import pytesseract
# Load an example CAPTCHA image
image = cv2.imread("captcha_example.png", cv2.IMREAD_GRAYSCALE)
# Preprocess the image
thresh = cv2.threshold(image, 128, 255, cv2.THRESH_BINARY_INV)[1]
# Extract text
captcha_text = pytesseract.image_to_string(thresh)
print("Extracted CAPTCHA Text:", captcha_text) |

* * *

6.3.8 Breaking a CAPTCHA

Using deep learning:

| model = Sequential([     Conv2D(32, kernel_size=(3,3), activation='relu', input_shape=(50, 200, 1)),
    MaxPooling2D(pool_size=(2,2)),
    Flatten(),
    Dense(64, activation='relu'),
    Dense(10, activation='softmax')  # Assuming 10 character classes
])
model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy']) |

* * *

6.4 Case Segmentation in Legal Analytics

Segmenting legal cases into categories.

| df["case_category"] = np.where(df["case_type"] == "Criminal", "High-Risk", "Low-Risk") print(df) |

* * *

6.5 Structuring Data for Predictive Models

6.5.1 Response Variables

Defining the outcome variable:

| y = df["outcome"] |

6.5.2 Explanatory Variables

Feature engineering:

| X = df[["days_to_resolution", "case_type"]] X = pd.get_dummies(X, drop_first=True) |

* * *

6.6 Neural Networks for Legal Case Predictions

Using Keras for case outcome prediction.

| model = Sequential([     Dense(64, activation="relu", input_shape=(X.shape[1],)),
    Dense(32, activation="relu"),
    Dense(1, activation="sigmoid")
])
model.compile(optimizer="adam", loss="binary_crossentropy", metrics=["accuracy"]) |

* * *

6.7 Logistic Regression for Case Predictions

Applying logistic regression.

| clf = LogisticRegression() clf.fit(X, y)
print("Prediction Accuracy:", clf.score(X, y)) |

* * *

6.8 Deviance Function for Model Evaluation

Using cross-entropy loss.

| from sklearn.metrics import log_loss y_pred_proba = clf.predict_proba(X)[:, 1]
print("Cross-Entropy Loss:", log_loss(y, y_pred_proba)) |

* * *

6.9 Convolutional Neural Networks (CNNs) for CAPTCHA Recognition

Using CNNs to classify CAPTCHA images.

| model = Sequential([     Conv2D(32, (3,3), activation="relu", input_shape=(50, 200, 1)),
    MaxPooling2D((2,2)),
    Flatten(),
    Dense(64, activation="relu"),
    Dense(10, activation="softmax")
]) |

* * *

6.10 Course Wrap-Up

This course covered:

●        Survival analysis for case duration modeling

●        CAPTCHA processing and recognition

●        Predictive modeling using machine learning

●        Deep learning for legal case analytics

●        Logistic regression for outcome predictions

These techniques empower legal professionals to leverage data-driven decision-making in the judicial system.

* * *

References and Acknowledgments

## Influence of "R para Jurimetria"

This work was heavily inspired by the "R para Jurimetria" project developed by the Associação Brasileira de Jurimetria (ABJ). The original project, available at:

[GitHub Repository - R para Jurimetria](https://github.com/abjur/r4jurimetrics)

provided a comprehensive foundation for quantitative legal analysis using R. Our work extends these methodologies by implementing Python-based jurimetric models, making them accessible to a broader range of practitioners and researchers in legal data science.

The R para Jurimetria project introduced structured methodologies for:

●        Data extraction from judicial systems.

●        Text processing and classification of legal documents.

●        Survival analysis and predictive modeling in legal analytics.

●        Web scraping and data acquisition for legal case studies.

●        Automation techniques for handling court data efficiently.

This book translates and expands these concepts into Python, integrating modern machine learning, deep learning, and automation tools to support empirical legal research.

* * *

References

Books and Papers on Jurimetrics

1.  Loevinger, L. (1949). Jurimetrics: The Next Step Forward. American Bar Association Journal, 35(7), 540–543.
2.  Epstein, L., & Martin, A. D. (2014). An Introduction to Empirical Legal Research. Oxford University Press.
3.  Franklin, D., & Kosaki, L. (1989). The Supreme Court and the Judicial Process: A Data-Driven Analysis. The Journal of Politics, 51(3), 698–713.

Machine Learning and NLP in Legal Data Science

4.  Bennett, C., & Jensen, D. (2017). Machine Learning Methods for Predicting Judicial Decisions. Journal of Artificial Intelligence & Law, 25(2), 159–182.
5.  Aletras, N., Tsarapatsanis, D., Preoţiuc-Pietro, D., & Lampos, V. (2016). Predicting Judicial Decisions of the European Court of Human Rights: A Natural Language Processing Perspective. PeerJ Computer Science, 2, e93.

Python Data Science for Legal Analytics

6.  McKinney, W. (2017). Python for Data Analysis. O'Reilly Media.
7.  Geron, A. (2019). Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow. O'Reilly Media.
8.  Jurafsky, D., & Martin, J. H. (2021). Speech and Language Processing: An Introduction to Natural Language Processing, Computational Linguistics, and Speech Recognition. Pearson.

Automated Data Collection and Web Scraping

9.  Mitchell, R. (2018). Web Scraping with Python: Collecting Data from the Modern Web. O'Reilly Media.
10.  Zeller, B. (2020). Legal Informatics: An Introduction to Data Science for Lawyers. Cambridge University Press.

Statistical and Computational Legal Research

11.  Greene, W. H. (2018). Econometric Analysis. Pearson.
12.  Hastie, T., Tibshirani, R., & Friedman, J. (2017). The Elements of Statistical Learning: Data Mining, Inference, and Prediction. Springer.

* * *

Final Notes

The field of jurimetrics is rapidly evolving, and the integration of Python and machine learning into legal research is opening new possibilities. The inspiration from ABJ’s R-based approach helped shape this book, demonstrating the potential of computational law and empirical legal research.

For those interested in further expanding their knowledge in data-driven legal studies, engaging with the Associação Brasileira de Jurimetria (ABJ) is highly recommended:

Website: [](https://www.abj.org.br/)[https://www.abj.org.br](https://www.abj.org.br/) [](https://www.abj.org.br/) GitHub Repository: [](https://github.com/abjur/r4jurimetrics)[https://github.com/abjur/r4jurimetrics](https://github.com/abjur/r4jurimetrics)

This book serves as a Python-based extension of the methodologies pioneered by ABJ, ensuring that jurimetrics remains accessible and adaptable to modern computational techniques.