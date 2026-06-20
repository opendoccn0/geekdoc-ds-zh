![](images/cover.jpg)

![image](images/cover.jpg)

# Python
Text Mining

![](images/line.jpg)

# *Perform Text Processing, Word Embedding,
Text Classification and Machine Translation*

![](images/line.jpg)

# Alexandra George

![](images/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

**FIRST EDITION 2022**

**Copyright © BPB Publications, India**

**ISBN: 978-93-89898-781**

All Rights Reserved. No part of this publication may be reproduced, distributed or transmitted in any form or by any means or stored in a database or retrieval system, without the prior written permission of the publisher with the exception to the program listings which may be entered, stored and executed in a computer system, but they can not be reproduced by the means of publication, photocopy, recording, or by any electronic and mechanical means.

**LIMITS OF LIABILITY AND DISCLAIMER OF WARRANTY**

The information contained in this book is true to correct and the best of author’s and publisher’s knowledge. The author has made every effort to ensure the accuracy of these publications, but publisher cannot be held responsible for any loss or damage arising from any information in this book.

All trademarks referred to in the book are acknowledged as properties of their respective owners but BPB Publications cannot guarantee the accuracy of this information.

![](images/logo1.jpg)

[www.bpbonline.com](http://www.bpbonline.com/)

# Dedicated to

*My beloved family & friends*

# About the Author

**Alexandra George** is an NLP trainer and has main experience in solving real-world NLP applications in Salesforce. He is an engineer, and high-tech who primarily works on data science, analytics, application development, and building intelligent systems. Alexandra research focuses on data mining, text mining as well as Machine Learning and Deep Learning applications.

# About the Reviewer

**Rima Anekar** is an experienced and dedicated Data Scientist with over six years of work experience in the field of Natural Language Processing, Machine Learning and Artificial Intelligence. Her research interests revolve around deep learning , BI Tools. She is contributing to the business requirement and is highly accomplished in providing solutions and problem solving. She has earned certifications on data science, machine learning, deep learning, image processing and natural language processing

# Acknowledgement

There are a few people I want to thank for the support they have given me during the writing of this book. First and foremost, I would like to thank my parents for continuously encouraging me to write the book. I could have never completed this book without their support.

My gratitude also goes to the team at BPB Publications for being supportive enough to provide me quite a long time to finish the book and also giving us the opportunity and providing us the necessary support in writing this book.

We would like to thank our family members for the support they have provided for us to focus on the book during our personal time.

# Preface

This book covers many different aspects of **Natural Language Processing (NLP)**, the importance of Feature Extraction and Context Understanding in NLP. This book also introduces these concepts with the help of projects. Firstly, it shows how the text data can be preprocessed. It then moves on to solve the real time industry problems associated with the text data like context understanding or Machine Translation, and so on. This book gives information about the usefulness of Python in Natural Language Processing.

This book takes a practical approach through the projects for NLP. It covers a few real-time industry examples as well. It covers information that Python basically used for text preprocessing and Natural Language Processing, which can also be used for easy data manipulating and transforming. You can code different Natural Language Processing tasks by using the code and a bit of theory provided in this book as a blueprint, and use the same to solve the complex Natural Language Processing tasks.

This book is divided into *10 chapters*. They will cover the basics of preprocessing, converting texts to numbers, and model building in Natural Language Processing – all this using a project, so that we can have a deep business understanding as well as the technical understanding of the method. The details are listed in the following section.

**[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml)**

Pre-processing in text data is done to convert the text into a predictable model and an analyzable format. As data scientists, we spend 95% of our time processing the data and only 5% of the time building the model. The limit of pre-processing is subject to one’s imagination; the basic pre-processing that is mandatory will be discussed in this chapter. Although there are various methods that perform the steps stated in this lesson, we will be looking at a set of libraries and programs for NLP in Python NLTK (Natural Language Toolkit) and a set of libraries and codes called the Regular expressions.

**[Chapter 2: Text to Numbers](#c02.xhtml)**

The machine learning models cannot understand the text or special characters. It can only understand the numbers. Just like our computer, which uses the compiler and interpreter to convert the data from high-level language to machine language, we will need to convert all the text into numbers to make use of the data for the prediction and analysis purposes. This conversion of data from text to number or vectors (fancy term for calling the converted word as numbers) is mandatory as the model (both machine learning and deep learning) cannot understand anything other than numbers.

**[Chapter 3: Word Embeddings](#c03.xhtml)**

These word embeddings are nothing but word vectors, i.e., the vector representation of a word. It is one of the most popular representations of the vocabulary of the document. The advantage of using the word embedding is that it can capture the semantic and syntactical structure and other words related to this and so on. The word embeddings make use of the various methods that we will be reading in *[Chapter 1, Basic Text Preprocessing Techniques](#c01.xhtml)* and *[Chapter 2, Text to Numbers](#c02.xhtml)*.

**[Chapter 4: Topic Modeling](#c04.xhtml)**

Data mining is one of the important tasks of data analytics. Data mining is all about extracting information from the data. With the increasing number of unstructured data, it is becoming harder for the data scientists to extract information. But thanks to technology, we have the capability to handle them. Topic modeling is one of the data mining techniques; the difference between using the regular expressions and rule-based is that topic modeling is an unsupervised technique that is used to extract a set of topics from the text. They can be used to organize a large amount of data.

**[Chapter 5: Unsupervised Sentiment Classification](#c05.xhtml)**

Text, in general, contains polarity, positive, negative, or neutral. This polarity extraction is known as the sentiment classification. It is usually done in the sentence level. Sentiment classification finds its application in various places like opinion summarization, market analysis, identifying the voice of customers, and so on.

Unsupervised Sentiment classification is done when the text does not contain sentiment labels. The input to the algorithm will be unlabeled data in this case to find the hidden polarities.

**[Chapter 6: Text Classification Using ML](#c06.xhtml)**

We will be using unsupervised classification if the data does not contain sentiment labels. But if the data contains the sentiment labels, all we must do is build a model that trains on the pre-processed sentence-level sentiment labeled data, and thereby identifies the patterns that contribute to polarity and uses these patterns to predict the sentiment labels on the test data. This is one such example that we will be talking about in this chapter to show the capability of the simple machine learning models like logistic regression and Naïve Bayes handling text data.

**[Chapter 7: Text Classification Using Deep learning](#c07.xhtml)**

Deep learning has always been able to help us with many robust and effective algorithms when it comes to large amount of data. However, it is not just with large amount of data, even with respect to accuracy, the deep learning algorithms have been outperforming even the human benchmark lately. Sentiment classification with pre-trained models like Bert and ELMO is one such example of this excellence. We will first build the deep learning models ourselves and then learn to use the pre-trained models and compare the same.

**[Chapter 8: Recommendation Engine](#c08.xhtml)**

The recommendation engines or recommendation systems are something that you can come across very often in today’s world, from Netflix to Amazon, Google to Goodreads, all e-commerce websites have started making use of these recommendation systems. These are one of the applications of machine learning. We will learn the mathematics and logic behind building these in this chapter.

**[Chapter 9: Machine Translation](#c09.xhtml)**

With the power of machine learning and deep learning comes the very powerful algorithm in the field of computational linguistics, the Neural Machine Translation. Giants like Google Translate, Amazon Translate, etc., are very good examples of Neural Machine Translation. The global business giants are already making very effective use of this to translate the data from one language to another. With the increasing research, various versions and variety of algorithms are being tested and deployed for use in the market. We will learn this with an example of a translation from English to German in this chapter.

**[Chapter 10: Transfer Learning](#c10.xhtml)**

Being able to use the knowledge learnt or extract knowledge from one source and apply it into another place has been one of the most important and unrecognized quality in understanding Natural Language Processing. In this chapter, we will learn to use a model that was pretrained on a larger language corpus and use it to perform similar tasks on another dataset.

# Code Bundle and Coloured Images

Please follow the link to download the
***Code Bundle*** and the ***Coloured Images*** of the book:

# [https://rebrand.ly/3b0b66](https://rebrand.ly/3b0b66)

The code bundle for the book is also hosted on GitHub at **[https://github.com/bpbpublications/Python-Text-Mining](https://github.com/bpbpublications/Python-Text-Mining)**. In case there's an update to the code, it will be updated on the existing GitHub repository.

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

# [Basic Text Preprocessing Techniques](#toc.xhtml_c01)

# [Introduction](#toc.xhtml_s1a)

The market demand for data scientists has been in an increasing deluge because it is his responsibility to do all the steps of the data science workflow single handedly. The main steps among these are data capturing and data cleaning. The life cycle or the work flow of any project is defined in the steps mentioned below:

![](images/Figure-1.1.jpg)

**Figure 1.1:** Data science workflow

These steps are the ones that will decide the quality of the data we are going to deal with. If there are any compromises in the quality of the data, the resultant model will also turn out to be erroneous.

# [Structure](#toc.xhtml_s2a)

In this chapter, we will learn:

*   How to scrape tweets from Twitter?
*   The different common pre-processing techniques when it comes to the text data such as:
    *   Html tag removal
    *   Accented character removal
    *   Contraction expansion
    *   Stemming and lemmetization
    *   Emoji handling
    *   Special character and stop word removal
*   How to apply these pre-processing techniques to tweet data scrapped from twitter as Project 1
*   How to scrape data from Inshorts and then apply the pre-processings we learned as Project 2

# [Objectives](#toc.xhtml_s3a)

After studying this chapter, you should be able to:

*   Understand the different types of common pre-processing techniques we do for the text data
*   Identify which type of pre-processing is necessary for the data
*   Effectively maximize information retrieval from the dirty data

# [Data preparation](#toc.xhtml_s4a)

Data preparation is one of the most important steps in data science. We as data scientists will spend almost 80% of our time collecting and cleaning the data. It is only this step that will determine the quality of the results we can expect.

Only when the data is clean enough can the model find effective patterns from it. So it is very necessary to choose correct preprocessing steps. The steps we need to perform in data preprocessing are not fixed and purely depend on the impurities in data we are dealing with. So inversely we will need to possess a clear understanding of the data set in order to choose which steps to perform in the preprocessing.

We shall understand the data preprocessing more in detail with the help of a practical application.

# [Project 1: Twitter data analysis](#toc.xhtml_s5a)

The humongous growth of the Internet has resulted in the data tsunami. This data is used for a variety of applications and acts as a crucial element for understanding the voice of the people.

For this, we will need to scrape the data first and thereby process it to convert it into usable insights.

# [Scraping the data](#toc.xhtml_s6a)

Scraping data from Twitter is straightforward if you have a developer account! Steps to convert your account into a developer account and to generate keys can be found at the following links:

1.  Steps to apply for a developer account: **[https://developer.twitter.com/en/docs/basics/developer-portal/faq](https://developer.twitter.com/en/docs/basics/developer-portal/faq)**
2.  Steps to generate consumer and access keys can be found at this link: **[https://themepacific.com/how-to-generate-api-key-consumer-token-access-key-for-twitter-oauth/994/](https://themepacific.com/how-to-generate-api-key-consumer-token-access-key-for-twitter-oauth/994/)**

**Necessary libraries:**

*   Pandas
*   Tweepy

Pandas is used for converting the data into dataframe. Tweepy is also an open-source library which enables scrapping the data from Twitter. TQDM stands for progress in Arabic. It is used to insert progress bars to the processes:

In any given programming language, we will have plenty of them which of course won't be necessary. So, the first step before going into actual program will be install the necessary packages locally in our working jupyter notebook.

1.  **Importing the necessary libraries:**

    The **`package`** function we defined here checks whether the package available is installed; if it is already installed, it imports the package and if it is not installed, it installs it. So it is always better to use a function for packages you have doubt about. In case you think the name is lengthy or complex you can always use the '**`as`'** command to give the specific package an alternative name that will be used further in the program.

    `import os`

    `def package(package):`

    `try:`

    `import package`

    `except ImportError:`

    `print("Trying to Install required module")`

    `cmd = 'python -m pip install '+package`

    `os.system(cmd)`

    `#making use of the function`

    `package('tweepy')`

    `import pandas as pd`

    `package('tqdm')`

    `from tqdm import tqdm`

2.  Define your consumer and access keys (steps to convert your twitter account into developer account has been specified in the preceding link provided):

    `#input your credentials here`

    `consumer_key= 'Your Consumer key'`

    `consumer_secret= 'Your Secret Key'`

    `access_token= 'Your Access token'`

    `access_token_secret='Your Secret Access token'`

3.  Oauth authentication is a protocol to provide authorization messages for web-based applications and APIs. Since we are using the **`tweepy`** twitter access API, we will need the authentication from twitter:

    `auth = tweepy.OAuthHandler(consumer_key, consumer_secret)`

    `auth.set_access_token(access_token, access_token_secret)`

    `api = tweepy.API(auth,wait_on_rate_limit=True)`

4.  We get the data from the desired Hashtags and append it with the dataframe we created. I am scrapping from the hashtag **`#ClimateChange`**, but please feel free to change and try out different hashtags:

    `# Open/Create a file to append data`

    `for tweet in tweepy.Cursor(api.search,q="#ClimateChange",count=500,`

    `lang="en",`

    `since="2019-10-16").items():`

    `#print(tweet.created_at, tweet.text)`

    `date = tweet.created_at`

    `user = tweet.user`

    `tweet = tweet.text.encode('utf-8')`

    `twitter_data = twitter_data.append(`

    `{"Tweet_date":date,"User"`

    `:user, "Tweets":tweet},`

    `ignore_index = True)`

Now that we have scrapped the data we want with the help of the **`tweepy`** package and it is further more capable than just scrapping the tweet text and tweet date. So I urge you guys to further explore the possibilities.

# [Data pre-processing](#toc.xhtml_s7a)

Data pre-processing consists of multiple sub-steps and let us now look at all the different steps written as functions, understand them independently, and then summate them to be used in our data.

# [Importing necessary packages](#toc.xhtml_s8a)

The first step will be install the necessary packages we need in our program which is done below by calling the function we have created in the previous step:

`#making use of the package function here`

`package('re')`

`from bs4 import BeautifulSoup`

`package('unicodedata')`

`package('contractions')`

`package('spacy')`

`package('nltk')`

`import re`

`import unicodedata`

`import contractions`

`import spacy`

`import nltk`

`import numpy as np`

`nlp = spacy.load('en_core_web_sm')`

`ps = nltk.porter.PorterStemmer()`

`nltk.download('punkt')`

`nltk.download('stopwords')`

`os.system('python -m spacy download en')`

Here, the package re is for Regular Expressions, **`bs4`** is called the beautiful soup and is used for parsing XML and HTML documents. Unicodedata is used to provide access to the **Unicode Character Database** (**UCD**) that is used to define the character properties for all Unicode properties (as per Python documentation page **[https://docs.python.org/3/library/unicodedata.html](https://docs.python.org/3/library/unicodedata.html)**).

# [HTML parsing](#toc.xhtml_s9a)

To access text from any webpage we need to scrape using a special package called Beautiful Soup. To do this, we will be writing a small function to use BeautifulSoup package and extract only the text from the webpage using regular expression (`re`):

`def strip_html_tags(text):`

`soup = BeautifulSoup(text, "html.parser")`

`stripped_text = soup.get_text()`

`stripped_text = re.sub(r'[\r|\n|\r\n]+', '\n', stripped_text)`

`return stripped_text`

Here, we make use of the package `BeautifulSoup` as mentioned earlier which can be used for HTML or XML parsing. We will define an object of the package `BeautifulSoup` soup by fitting it with the text and define the feature that needs to be performed in the text to be **`html.parser`**.

So now we can make use of the BeautifulSoup object soup to extract the desired part from the text. **`Soup.get_text()`** is to get the text. Similarly, there are many operations that can be done which we allow you to explore. Then, we will perform a substitute operation using regular expression (**`re`**) where the patterns like **`\r`**, **`\n`** and **`\r\n`** are all converted to **`\n`** in the html tag **`stripped_text`**.

![](images/Figure-1.2.jpg)

**Figure 1.2:** Available functions inside Beautiful Soup

**Output**:

Now, let us take a look at how the function works:

![](images/Figure-1.3.jpg)

**Figure 1.3:** Shows how HTML tags are removed and patterns like “\r”,”\n” and “\r\n” are replaced from the text

The underlying data can only be seen after we remove the HTML tags as it is directly from the websites. This is the first step when we scrape data from the websites.

# [Removing accented characters](#toc.xhtml_s10a)

Accented characters and marks are very important parts of both written and spoken language. These characters are mainly from European languages like Spanish, German, Italian, French, and Portuguese:

`def remove_accented_chars(text):`

`text = unicodedata.normalize('NFKD', text).encode('ascii', 'ignore').decode('utf-8', 'ignore')`

`return text`

Here, we perform unicode normalization. **NFKD** (**Normal Form KD**) here KD stands for Compatibility and Decomposition. Basically, Unicode is a superset of the ASCII form so we convert text to ASCII and then decode to UTF-8 format.

**Output**:

![](images/Figure-1.5.jpg)

**Figure 1.4:** Showing the output of the function to remove accented characters

The accented characters are mostly due to the presence of non-English words in the text data. If not treated properly, it may cause encoding issues when you save the data in the database at times.

# [Expanding contractions](#toc.xhtml_s11a)

To make the code reusable, we will make it a point to put the code in a function. So, when we need the code in further part, we can always simply call the function. Here we are writing a function to replace the contraction words with its actual abbreviated form.

`def expand_contractions(text):`

`return contractions.fix(text)`

Here, this function makes use of the contractions package to expand the contractions in the text.

**Output**:

![](images/Figure-1.4.jpg)

**Figure 1.5:** Output of the after expanding contradictions

As seen in the output, the contradictions like didn't and wasn't are converted to did not and was not.

# [Lemmetization and stemming](#toc.xhtml_s12a)

Stemming and lemmetization are two processes which convert the words from their derived form to their root form. For example:

**Derived form**: am,are, is -> Root form: be

**Word with inflections**: cycle, cycle's, cycles -> Root form: cycle

But although both perform the same operation, they vary in their methods. Stemming is the rough process of cutting off the ends in a motive to produce the root words called stems and are right most of the time. Lemmetization brings the words to their root words by making use of a dictionary. This making use of a proper vocabulary or morphology to convert the words into their root words is better than stemming but at the cost of costlier computation.

# [Fail case](#toc.xhtml_s13a)

Both will aim to produce the same results until we give them words like **`saw`**. The stemmer will produce a result s but the lemmetizer might produce a result **`see`** or **`saw`**:

`def spacy_lemmatize_text(text):`

`text = nlp(text)`

`text = ' '.join([word.lemma_ if word.lemma_ != '-PRON-' else word.text for word in text])`

`return text`

`def simple_stemming(text, stemmer=ps):`

`text = ' '.join([stemmer.stem(word) for word in text.split()])`

`return text`

**Output**:

![](images/Figure-1.6.jpg)

**Figure 1.6:** Output of the after stemming and lemmatization

We will make use of spacy to build our stemmer and lemmetizer here. And the stemmer we will use here is called the **Porterstemmer**. The output shows variation between stemming and lemmatization. The difference between which to choose is purely dependent on the use case as we know the stemmer is just a random way of removing the trailing words while lemmatization is a proper way of doing it using a vocabulary. One should not forget since lemmatization involves the use of a vocabulary. It is also costly in terms of computation than stemmer.

# [Removing special characters](#toc.xhtml_s14a)

Special characters add impurities to the unstructured data. They can be removed with the help of simple regular expressions:

`def remove_special_characters(text, remove_digits=False):`

`pattern = r'[^a-zA-Z0-9\s]' if not remove_digits else r'[^a-zA-Z\s]'`

`text = re.sub(pattern, '', text)`

If **`remove_digits = True,`** then we will remove the numbers as well.

**Output**:

![](images/Figure-1.7.jpg)

**Figure 1.7:** Output after removing special characters

Some special characters like '**`.`**' or '**`?`**' can sometimes add value to the data so this list can be customizable by adding whatever we want to keep or remove inside this expression **`r'[^a-zA-Z0-9.?\s]'`**.

# [Removing stop words](#toc.xhtml_s15a)

Words that possess little to no significance in a sentence are called stop words. Words like a, an, the, and are stop words. They can be articles, conjunctions, prepositions, and so on:

`def remove_stopwords(text, is_lower_case=False, stopwords=None):`

`if not stopwords:`

`stopwords = nltk.corpus.stopwords.words('english')`

`tokens = nltk.word_tokenize(text)`

`tokens = [token.strip() for token in tokens]`

`if is_lower_case:`

`filtered_tokens = [token for token in tokens if token not in stopwords]`

`else:`

`filtered_tokens = [token for token in tokens if token.lower() not in stopwords]`

`filtered_text = ' '.join(filtered_tokens)`

`return filtered_text`

First, we load the stopword corpus from nltk. Then, tokenize the sentences into words and then check whether the words are in the stopword corpus and if not there, have it.

**Output**:

![](images/Figure-1.8.jpg)

**Figure 1.8:** Output after removing stopwords

The preceding example clearly shows what happens when we remove the stop words from the data. Words like 'there, is, an, to, how' from the input are not seen in the output. This is just the case of pre-existing set of stopwords; words can be removed or added to that list as per the requirement.

# [Handling emojis or emoticons](#toc.xhtml_s16a)

Emojis or emoticons if handled properly can give us a lot of meaning when it comes to sentiment analysis or any other text analysis:

`import emoji`

`#Converting emojis to words.`

`def convert_emojis(text):`

`return emoji.demojize(text).replace(":"," ").replace(","," ")`

`#Conversion of Emoticon to Words`

`def convert_emoticons(text):`

`for emot in EMOTICONS:`

`text = re.sub(u'('+emot+')',`

`"_".join(EMOTICONS[emot].replace(",","").split()), text)`

`return text`

Emoji can be converted into text by using the package emoji which contains a function demojize.

**Output**:

![](images/Figure-1.9.jpg)

**Figure 1.9:** Output after converting the emojis

Converting emojis is an option. We convert the emojis to maximize the information retrieval from the data. But there is also another option available.

# [Emoji removal](#toc.xhtml_s17a)

Emoji if not converted into text is also an impurity to the unstructed data which can be removed:

`def remove_emoji(string):`

`emoji_pattern = re.compile("["`

`u"\U0001F600-\U0001F64F" # emoticons`

`u"\U0001F300-\U0001F5FF" # symbols & pictographs`

`u"\U0001F680-\U0001F6FF" # transport & map symbols`

`u"\U0001F1E0-\U0001F1FF" # flags (iOS)`

`u"\U00002702-\U000027B0"`

`u"\U000024C2-\U0001F251"`

`"]+", flags=re.UNICODE)`

`return emoji_pattern.sub(r'', string)`

**Output**:

![](images/Figure-1.10.jpg)

**Figure 1.10:** Output after removing emojis

Of course, this emoji removal might neglect some of the strong information that the data has to convey. But it is also convenient in some places where using emojis could include unwanted noise into the data.

# [Text acronym abbreviation](#toc.xhtml_s18a)

Nowadays, acronyms like brb, ttyl, and so on are becoming more and more popular in social media platforms. If you are an avid social media user, you would have come across these acronyms at least once:

`import csv`

`def translator(user_string):`

`user_string = user_string.split(" ")`

`j = 0`

`for _str in user_string:`

`# File path which consists of Abbreviations.`

`fileName = "slang.txt"`

`# File Access mode [Read Mode]`

`accessMode = "r"`

`with open(fileName, accessMode) as myCSVfile:`

`# Reading file as CSV with delimiter as "=", so that`

`# abbreviation are stored in row[0] and phrases in row[1]`

`dataFromFile = csv.reader(myCSVfile, delimiter="=")`

`# Removing Special Characters.`

`_str = re.sub('[^a-zA-Z0-9-_.]', '', _str)`

`for row in dataFromFile:`

`# Check if selected word matches short forms[LHS] in`

`# text file.`

`if _str.upper() == row[0]:`

`# If match found replace it with its Abbreviation in`

`# text file.`

`user_string[j] = row[1]`

`myCSVfile.close()`

`j = j + 1`

`# Replacing commas with spaces for final output.`

`return (' '.join(user_string))`

Here, we read the file **`slang.txt`** which contains the acronyms and their abbreviations. And then, we perform regular expressions to remove special characters and then if the acronym in the input text matches with the ones in the **`slang.txt,`** then the word is replaced:

![](images/Figure-1.11.jpg)

**Figure 1.11:** Inside the slang.txt file

**Output**:

If we could notice the BRB in the text, it is converted into Be Right Back:

![](images/Figure-1.12.jpg)

**Figure 1.12:** Output after expanding text acronym abbrevations

This way, all the colloquial short forms that we use can be transformed into their abbreviated form so that maximum information can be used from them.

# [Twitter data processing](#toc.xhtml_s19a)

We have seen what each of the pre-processing functions that we are going to use do. Let us now use them on a practical real-life dataset. This time let us make use of twitter tweets for our next project. The first step is always importing the required packages:

`#making use of the package function here`

`import pandas as pd`

`package('tweepy')`

`from tqdm import tqdm`

`import tweepy`

`package('re')`

`from bs4 import BeautifulSoup`

`package('unicodedata')`

`package('contractions')`

`package('spacy')`

`package('nltk')`

`import re`

`import unicodedata`

`import contractions`

`import spacy`

`import nltk`

`from nltk.stem import PorterStemmer`

`import numpy as np`

`ps = PorterStemmer()`

`nlp = nlp = spacy.load('en_core_web_sm')`

`ps = nltk.porter.PorterStemmer()`

`nltk.download('punkt')`

`nltk.download('stopwords')`

`os.system('python -m spacy download en')`

Recall we have already scrapped the data:

`# Open/Create a file to append data`

`for tweet in tweepy.Cursor(api.search,q="#ClimateChange",count=500,`

`lang="en",`

`since="2019-10-16").items():`

`#print(tweet.created_at, tweet.text)`

`date = tweet.created_at`

`tweet_id = tweet.id`

`tweet_reply_status_id = tweet.in_reply_to_status_id`

`retweet_count = tweet.retweet_count`

`user_name = tweet.user.name`

`tweet_text = tweet.text.encode('utf-8')`

`tweet_language = tweet.lang`

`twitter_data = twitter_data.append(`

`{"Tweet_id":tweet_id,`

`'tweet_reply_status_id':tweet_reply_status_id,`

`'retweet_count':retweet_count, "Tweet_date":date,"User":user_name,`

`"Tweets":tweet_text,`

`"tweet_language":tweet_language},`

`ignore_index = True)`

The **`twitter_data`** now contains three columns with scrapped data from **`#ClimateChange`**. I have scrapped data from this hashtag. You can feel free to scrape data from different hashtags.

**The dataset we are dealing with is real-life dataset, so no wonder it is large and might take few to several minutes to run based on your system specifications. (I am just scraping one day's data.)**

Let's now integrate all the functions we have seen so far into one function that can perform all the pre-processing functions we have seen so far.

**It is always good to build a generic function for whatever operation we perform so that it can be re-used wherever it is necessary. This is called code reusability.**

`def text_pre_processor(text, html_strip=True,`

`accented_char_removal=True,`

`contraction_expansion=True, text_lower_case=True,`

`text_stemming=False, text_lemmatization=True,`

`special_char_removal=True, remove_digits=True,`

`stopword_removal=True, stopword_list=None,`

`emoji_remove = True, translator=False,`

`convert_emojis=False):`

`# strip HTML`

`if html_strip:`

`text = strip_html_tags(text)`

`# remove extra newlines (often might be present in really noisy text)`

`text = text.translate(text.maketrans("\n\t\r", " "))`

`# remove accented characters`

`if accented_char_removal:`

`text = remove_accented_chars(text)`

`# expand contractions`

`if contraction_expansion:`

`text = expand_contractions(text)`

`# lemmatize text`

`if text_lemmatization:`

`text = spacy_lemmatize_text(text)`

`# remove special characters and\or digits`

`if special_char_removal:`

`# insert spaces between special characters to isolate them`

`#special_char_pattern = re.compile(r'([{.(-)!}])')`

`#text = special_char_pattern.sub(" \\1 ", text)`

`text = remove_special_characters(text, remove_digits=remove_digits)`

`# stem text`

`if text_stemming and not text_lemmatization:`

`text = simple_stemming(text)`

`# lowercase the text`

`if text_lower_case:`

`text = text.lower()`

`# remove stopwords`

`if stopword_removal:`

`text = remove_stopwords(text, is_lower_case=text_lower_case,`

`stopwords=stopword_list)`

`# remove emoji`

`if emoji_remove:`

`text = remove_emoji(text)`

`#remove_emoticons`

`if emoticons_remove:`

`text = remove_emoticons(text)`

`if translator:`

`text = translator(text)`

`# remove extra whitespace`

`text = re.sub(' +', ' ', text)`

`text = text.strip()`

`return text`

We put true to pre-processings that we would like to perform to our text and put false to the processings that are not necessary:

`html_strip=True, accented_char_removal=True,`

`contraction_expansion=True,`

`text_lower_case=True, text_stemming=False,`

`text_lemmatization=True,`

`special_char_removal=True, remove_digits=True,`

`stopword_removal=True,`

`stopword_list=None, emoji_remove = True,`

`translator=False, convert_ emojis=False`

So we would remove HTML tags, accented characters, special characters, stopwords and emojis, expand contractions, convert the text to lower case, and perform text lemmetization.

# [Extracting usertags and hashtags](#toc.xhtml_s20a)

Let's now extract the usertags and Hashtags from the tweet text. These usertags or the hashtags can be used as additional information to whatever operations we choose to perform on the data:

`def find_usertags(text):`

`title_search = re.findall('@\s*([\w-]+)', text, re.IGNORECASE)`

`if(title_search):`

`title_search = ["@" + s for s in title_search]`

`return(title_search)`

`else:`

`return np.nan`

`def find_hashtags(text):`

`title_search = re.findall('#\s*([\w-]+)', text, re.IGNORECASE)`

`if(title_search):`

`title_search = ["#" + s for s in title_search]`

`return(title_search)`

`else:`

`return np.nan`

`twitter_data['User_tags'] = twitter_data['Tweet'].apply(find_usertags)`

`twitter_data['Hash_tags'] = twitter_data['Tweet'].apply(find_hashtags)`

`def remove_all_special(text, remove_digits=False):`

`pattern = r'[^a-zA-Z0-9\s]' if not remove_digits else r'[^a-zA-Z\s]'`

`text = re.sub(pattern, '', text)`

`return text`

`twitter_data['Tweet'] = twitter_data['Tweet'].apply(remove_all_special)`

We extract the usertags and hashtags using simple regular expressions. If there are no usertags or hashtags, the function returns NaN (that is, null value) , same for the hashtags as well. And then after extraction, we remove them as well:

![](images/Figure-1.13.jpg)

**Figure 1.13:** Dataframe after pre-processings and extracting user tags and hash tags

**Output**:

Now that we have cleaned the text and have extracted the user-tags and hash-tags from the scrapped tweets, let's see how the data looks! To have a look, let us print the dataframe we have stored our tweet data.

`twitter_data[['Tweets','Tweet']]`

![](images/Figure-1.14.jpg)

**Figure 1.14:** Text before and after pre-processings

Here, the **`Tweet`** is the cleaned column and **`Tweets`** is the original column.

# [Project 2: In-shots data pre-processing](#toc.xhtml_s21a)

In-shots is a leading content discovery and distribution company. They post day-to-day news in their app and online. We will scrape the data from them and then perform pre-processing.

# [Importing the necessary packages](#toc.xhtml_s22a)

Before performing any pre-processing, we first need to import necessary package we would need in our program, as follows:

`import requests`

`from bs4 import BeautifulSoup`

`import pandas as pd`

`import numpy as np`

`import matplotlib.pyplot as plt`

`import seaborn as sns`

`import os`

`%matplotlib inline`

# [Setting the urls for data extraction](#toc.xhtml_s23a)

This time we will try to use multiple websites from where we are going to scrape data from and perform preprocessing. Let us quickly use a few websites as mentioned here. If you wish to experiment, you can choose more sub – categories and try to pre-process them.

`seed_urls = ['https://inshorts.com/en/read/technology',`

`'https://inshorts.com/en/read/sports',`

`'https://inshorts.com/en/read/world']`

# [Function to scrape data from the urls](#toc.xhtml_s24a)

To scrape data from the **`urls`**, we need the help of a package called BeautifulSoup to extract the clean text, appropriate category, content, etc. from the news webpages. Look at the following code snippet:

`def build_dataset(seed_urls):`

`news_data = []`

`for url in seed_urls:`

`news_category = url.split('/')[-1]`

`data = requests.get(url)`

`soup = BeautifulSoup(data.content, 'html.parser')`

`news_articles = [{'news_headline': headline.find('span',`

`attrs={"itemprop": "headline"}).string,`

`'news_article': article.find('div',`

`attrs={"itemprop": "articleBody"}).string,`

`'news_category': news_category}`

`for headline, article in`

`zip(soup.find_all('div',`

`class_=["news-card-title news-right-box"]),`

`soup.find_all('div',`

`class_=["news-card-content news-right-box"]))`

`]`

`news_data.extend(news_articles)`

`df = pd.DataFrame(news_data)`

`df = df[['news_headline', 'news_article', 'news_category']]`

`return df`

With the help of the package called BeautifulSoup, we will extract the data from the URLs the **`Headline`**, **`The body,`** and the **`news_category`**.

`news_df = build_dataset(seed_urls)`

`news_df.head(10)`

**Output**:

Let us now see how the output of the scrapped data looks like:

![](images/Figure-1.15.jpg)

**Figure 1.15:** Scrapped Dataframe

Now that we have the data, let's start pre-processing.

# [Importing packages](#toc.xhtml_s25a)

This time let us make use of a function to import the packages we need in our program. This function can always we called whenever you wish to use it in further program.

`import os`

`def package(package):`

`try:`

`import package`

`except ImportError:`

`print("Trying to Install required module")`

`cmd = 'python -m pip install '+package`

`os.system(cmd)`

`import package`

`from bs4 import BeautifulSoup`

`package('unicodedata')`

`package('contractions')`

`package('spacy')`

`package('nltk')`

`import re`

`package('re')`

`import unicodedata`

`import contractions`

`import spacy`

`import nltk`

`from nltk.stem import PorterStemmer`

`import numpy as np`

`ps = PorterStemmer()`

`nlp = spacy.load('en_core_web_sm')`

`ps = nltk.porter.PorterStemmer()`

`nltk.download('punkt')`

`nltk.download('stopwords')`

`os.system('python -m spacy download en')`

`#nlp = spacy.load('en', parse = True, tag=True, entity=True)`

`#nlp_vec = spacy.load('en_vecs', parse = True, tag=True, entity=True)`

`tokenizer = ToktokTokenizer()`

`stopword_list = nltk.corpus.stopwords.words('english')`

`stopword_list.remove('no')`

`stopword_list.remove('not')`

`!pip install emot --upgrade`

`!pip install emoji`

`import emoji`

`import csv`

Now, let us fit our data to the function we wrote in our previous example:

`def strip_html_tags(text):`

`soup = BeautifulSoup(text, "html.parser")`

`stripped_text = soup.get_text()`

`stripped_text = re.sub(r'[\r|\n|\r\n]+', '\n', stripped_text)`

`return stripped_text`

`def remove_accented_chars(text):`

`text = unicodedata.normalize('NFKD', text).encode('ascii', apos;ignore').decode('utf-8', 'ignore')`

`return text`

`def expand_contractions(text):`

`return contractions.fix(text)`

`def lemmatize_text(text):`

`text = nlp(text)`

`text = ' '.join([word.lemma_ if word.lemma_ != '-PRON-' else word.`

`text for word in text])`

`return text`

`def simple_stemming(text, stemmer=ps):`

`text = ' '.join([stemmer.stem(word) for word in text.split()])`

`return text`

`def remove_special_characters(text, remove_digits=False):`

`pattern = r'[^a-zA-Z0-9@#\s]' if not remove_digits else r'[^a-zA-`

`Z@#\s]'`

`text = re.sub(pattern, '', text)`

`return text`

`def remove_stopwords(text, is_lower_case=False, stopwords=None):`

`if not stopwords:`

`stopwords = nltk.corpus.stopwords.words('english')`

`tokens = nltk.word_tokenize(text)`

`tokens = [token.strip() for token in tokens]`

`if is_lower_case:`

`filtered_tokens = [token for token in tokens if token not in`

`stopwords]`

`else:`

`filtered_tokens = [token for token in tokens if token.lower() not`

`in stopwords]`

`filtered_text = ' '.join(filtered_tokens)`

`return filtered_text`

`def translator(user_string):`

`user_string = user_string.split(" ")`

`j = 0`

`for _str in user_string:`

`# File path which consists of Abbreviations.`

`fileName = "slang.txt"`

`# File Access mode [Read Mode]`

`accessMode = "r"`

`with open(fileName, accessMode) as myCSVfile:`

`# Reading file as CSV with delimiter as "=", so that`

`# abbreviation are stored in row[0] and phrases in row[1]`

`dataFromFile = csv.reader(myCSVfile, delimiter="=")`

`# Removing Special Characters`

`_str = re.sub('[^a-zA-Z0-9-_.#@]', '', _str)`

`for row in dataFromFile:`

`# Check if selected word matches short forms[LHS] in`

`# text file.`

`if _str.upper() == row[0]:`

`# If match found replace it with its Abbreviation in`

`# text file.`

`user_string[j] = row[1]`

`myCSVfile.close()`

`j = j + 1`

`# Replacing commas with spaces for final output.`

`return (' '.join(user_string))`

`def corpus_pre_processor(corpus):`

`norm_corpus = []`

`for doc in tqdm.tqdm(corpus):`

`norm_corpus.append(text_pre_processor(doc))`

`return norm_corpus`

Putting true to functions, we need to include for pre-processing and false to functions we don't need:

`def normalize_corpus(corpus, html_stripping=True,`

`contraction_expansion=True,`

`accented_char_removal=True, text_lower_case=True,`

`text_lemmatization=True, special_char_removal=True, stopword_removal=True, remove_digits=True):`

`normalized_corpus = []`

`# normalize each document in the corpus`

`for doc in corpus:`

`# strip HTML`

`if html_stripping:`

`doc = strip_html_tags(doc)`

`# remove accented characters`

`if accented_char_removal:`

`doc = remove_accented_chars(doc)`

`# expand contractions`

`if contraction_expansion:`

`doc = expand_contractions(doc)`

`# lowercase the text`

`if text_lower_case:`

`doc = doc.lower()`

`# remove extra newlines`

`doc = re.sub(r'[\r|\n|\r\n]+', ' ',doc)`

`# lemmatize text`

`if text_lemmatization:`

`doc = lemmatize_text(doc)`

`# remove special characters and\or digits`

`if special_char_removal:`

`# insert spaces between special characters to isolate them`

`special_char_pattern = re.compile(r'([{.(-)!}])')`

`doc = special_char_pattern.sub(" \\1 ", doc)`

`doc = remove_special_characters(doc,`

`remove_digits=remove_digits)`

`# remove extra whitespace`

`doc = re.sub(' +', ' ', doc)`

`# remove stopwords`

`if stopword_removal:`

`doc = remove_stopwords(doc, is_lower_case=text_lower_case)`

`normalized_corpus.append(doc)`

`return normalized_corpus`

`#Taking full text by combining the headline and the body of the article`

`news_df['full_text'] = news_df["news_headline"].map(str)+ '. ' +`

`news_df["news_article"]`

`#fitting with the function`

`news_df['clean_text'] = normalize_corpus(news_df['full_text'])`

**Output**:

This output shows the difference between the cleaner text and the text before pre-processing:

`news_df[['clean_text','full_text']]`

![](images/Figure-1.16.jpg)

**Figure 1.16:** Text before and after pre-processings

For example, take line 6 where because we chose to remove the numbers and the special characters from the text, we can see the absence of numbers and special characters.

# [Conclusion](#toc.xhtml_s26a)

In this chapter, we looked at why pre-processing is necessary and saw different common text pre-processing techniques that need to be applied to maximize the information retrieval in the data. We also learned how to write it as a function to maximize the reusability of the code. Please remember these are just the common pre-processings techniques and there are still a lot of techniques that can be done. This list is by no means complete.

You should now be able to understand the data and identify what type of pre-processing needs to be applied to the data. And then effectively, we write a pre-processing function and use it in multiple places.

Now that we have cleaned the data, we will look at the different methods to convert the data into numbers in the next chapter, so that the machine can also understand the information and do whatever operations we ask it to do on the data.

# [Questions](#toc.xhtml_s27a)

Scrape data from tweets related to 'COVID-19' and perform pre-processings for the same.

# [Multiple choice questions](#toc.xhtml_s28a)

1.  **Does NLP focus on the interaction between computers and human (natural) languages?**
    1.  Yes
    2.  No
2.  **What is the package used for scrapping data from HTML or XML files?**
    1.  Tweepy
    2.  Scrappy
    3.  Beautiful Soup
    4.  Pandas
3.  **What is the package for scrapping data from twitter?**
    1.  Tweepy
    2.  Scrappy
    3.  Beautiful Soup
    4.  Pandas
4.  **_______________ refers to finding root words with the use of vocabulary and morphological analysis.**
    1.  Stemming
    2.  Accentend character removal
    3.  Lemmetization
    4.  preprocessing
5.  **What is does NLTK mean?**
    1.  Natural Language processing Tool Kit
    2.  Natural Language TalKing
    3.  Natural Language Tool Kit
    4.  Natural Language ToKen

# [Answers](#toc.xhtml_s29a)

1.  **a**
2.  **c**
3.  **a**
4.  **c**
5.  **c**

# [CHAPTER 2](#toc.xhtml_c02)

# [Text to Numbers](#toc.xhtml_c02)

# [Introduction](#toc.xhtml_s30a)

Language is developed through years and years of evolution and human usage. This has made the languages so complex that we humans find it so hard to understand some of its intricacies.

Imagine if we find it hard to understand some parts of the natural language, then any machine learning model can only understand numbers irrespective of the objective it is being used for. Therefore, it becomes necessary to convert the text into numbers in order for the model to understand the data and perform the desired operations in it.

So, it is important to engineer the text features carefully in a manner that a machine can understand. This process of converting the text to numbers is called as Feature Encoding or Feature Engineering.

# [Structure](#toc.xhtml_s31a)

In this chapter, we will:

*   Learn different types of encoding techniques
    *   One-hot encoding
    *   Bag of words
    *   N-grams
    *   TF-IDF
*   Understand the advantages and disadvantages of these methods
*   Apply whatever we have learned to the Amazon electronic review dataset

# [Objectives](#toc.xhtml_s32a)

After studying this chapter, you should be able to:

*   Understand different types of encoding techniques in NLP
*   Identify which type of encoding can be used for a particular use case
*   Understand different parameters while using these functions to maximize information retrieval

# [Feature encoding or engineering](#toc.xhtml_s33a)

The first thing we do as soon as we get the data is data pre-processing (after understanding the data of course), and encoding takes up a big part of it. What do we mean by features? The data we get will be organized in terms of rows called the observations and attributes or different properties arranged in columns called the **features** (features discussed more in detail in *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml)*):

![](images/Figure-2.1.jpg)

**Figure 2.1:** Image depicting feature extraction

We convert the text in one particular column into feature vectors and the way these vectors are filled depends on the type of encoding we use. In this chapter, we will see different types of traditional text to number conversion techniques that are widely used:

*   One-hot encoding
*   Bag of words
*   TF-IDF

# [One-hot encoding](#toc.xhtml_s34a)

If you are not new to machine learning, you would have already come across this thing called the **One-hot encoding**. One-hot encoding is the process of transforming the text or categorical data in a column into separate columns or it is the process of converting the text or the categorical data into binary vectors.

For example: Consider the data:

| **Synod.** | **Document** |
| 1 | I felt happy because I saw the others were happy. |
| 2 | We live for freedom; we love our freedom. |
| 3 | I feel happy enjoying freedom. |

**Table 2.1:** Showing the sample data

Here, we have the sample text and we will need to do some basic pre-processing to it before converting them to numbers.

# [Corpus](#toc.xhtml_s35a)

**What is a corpus?**

The word corpus translates to body (literally) in Latin is a collection of text. This collection of text is usually from a single language and if it consists of multiple language texts, it is called multilingual corpora.

# [Code](#toc.xhtml_s36a)

We will first manually perform the one-hot-encoding to understand the working in detail. Consider the sample corpus:

`docA = " We live for the freedom we love our freedom"`

`docB = "I feel happy enjoying freedom"`

The one-hot-encoding converts the text into vectors and the weights are assigned 1 if the word is present in the sentence. So, let us now perform word tokenization to this set:

`ohA = docA.split(" ")`

`ohB = docB.split(" ")`

`ohB`

**Output**:

![](images/Figure-2.2.jpg)

**Figure 2.2:** Output showing the word tokenized Doc B

Now, that we have the list of words, the shape of the vector is the total number of distinct words in all the documents. So, the next step would be to find the set of all distinct words from all the documents:

`wordSet= set(ohA).union(set(ohB))`

`#all words in all bags/documents`

`wordSet`

We then create a dictionary to hold the weight of the words and then assign 1 if the word is present in the document for each words:

`wordDictA = dict.fromkeys(wordSet, 0)`

`wordDictB = dict.fromkeys(wordSet, 0)`

`for word in ohA:`

`wordDictA[word]=1`

`for word in ohB:`

`wordDictB[word]=1`

`wordDictA`

**Outputs**:

![](images/Figure-2.3.jpg)

**Figure 2.3:** Outputs of WordSet and dictionary of presence of words: Doc A

Finally, let us convert them into matrices:

`import pandas as pd`

`pd.DataFrame([wordDictA, wordDictB],index = ['doc1','doc2'])`

The output as discussed would be a binary matrix in which 1 depicts the presence of the particular word in that document and 0 depicts the absence of that word in the document:

![](images/Figure-2.4.jpg)

**Figure 2.4:** One-hot-encoded output

We have now converted the sentences into one-hot vectors manually. But often in our programs, we will convert the texts into one-hot vectors using the popular machine learning library `sklearn`.

# [Creating the text corpus](#toc.xhtml_s37a)

The first step before going further, will be to import the necessary packages that we need. You can import in different ways which in explained in detail in *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml)* (please refer if needed):

`import pandas as pd`

`import numpy as np`

`pd.options.display.max_colwidth = 200`

`corpus = ['I feel happy because I saw the others were happy.',`

`'We live for freedom, we love our freedom.',`

`'I feel happy enjoying the freedom.'`

`]`

`corpus = np.array(corpus)`

`corpus_df = pd.DataFrame({'Document': corpus})`

`corpus_df = corpus_df[['Document']]`

`corpus_df`

**Output**:

![](images/Figure-2.5.jpg)

**Figure 2.5:** Output of sample corpus

As per the order of sequence, converting text to numbers is the final step in any project, before which we will perform all the data cleaning techniques.

# [Some basic pre-processings](#toc.xhtml_s38a)

Before starting with our actual code, we always need to make sure we have importing necessary packages that we would need. This is how you should import the packages:

`import nltk`

`nltk.download('stopwords')`

`nltk.download('punkt')`

`import re`

`stop_words = nltk.corpus.stopwords.words('english')`

`ps = nltk.porter.PorterStemmer()`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`# filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`doc = ' '.join([ps.stem(word) for word in doc.split()])`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

We remove the special characters from the text and then convert the text to lowercase. Strip unwanted empty spaces and then perform word tokenization. After word tokenization, we remove the stopwords and then perform stemming.

**Output**:

![](images/Figure-2.6.jpg)

**Figure 2.6:** Documents after pre-processings

Here, we import the function **`CountVectorizer`** from the package **`sklearn`**, and then we say **`binary = True`** which converts the normalized list of words to one-hot vectors:

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(min_df=0., max_df=1, binary=True)`

`cv_matrix = cv.fit_transform(norm_corpus)`

`cv_matrix = cv_matrix.toarray()`

`cv_matrix`

# [Min_df](#toc.xhtml_s39a)

If they are given a float value, for example, **`min_df = 0.1`**, then it will ignore terms that appear in less than 10% of the documents.

If they are given the integer value, for example, **`min_df = 10`**, then it will ignore terms that appear in less than 10 documents.

# [Max_df](#toc.xhtml_s40a)

If they are given a float value, for example, **`max_df = 0.9`**, then it will ignore terms that appear in more than 90% of the documents.

If they are given integer value, for example, **`max_df = 50`**, then it will ignore terms that appear in more than 50 documents.

**Output**:

Let us look at the output of the one-hot converted documents performed using the sklearn library:

![](images/Figure-2.7.jpg)

**Figure 2.7:** One-hot encoded text

It is the simplest method of converting the text to numbers by assigning 1 when the word is present in the document and 0 when the word is absent. The resulting output is a binary vector. As the size of vector increases, computation power (i.e. – the time it takes to process) increases exponentially.

# [Limitations](#toc.xhtml_s41a)

Even though we can convert text to vectors , we can only know whether a particular word is present or not. What about the sequence and context a word is present in the document. There are a few drawbacks which text- vector has which is as mentioned.

*   Absence of context
*   Can't determine the order of words
*   Frequency of occurrence of the words is missing

# [Bag of words](#toc.xhtml_s42a)

Bag of words is a very popular model for feature extraction from text data. It is the process of converting the text data into term vectors. Term vectors are algebraic models used to convert the text into numbers.

The vector for a document D can be mathematically represented as:

***D***[***vs***] ***= {W***[***D1***] ***+ W***[***D2***] ***+ W***[***D3***] ***,…...., W***[***DN***]***}***

Where,

**W**[**D**] – Stands for distinct words,

And the weights for each words is the frequency of the word in that document.

# [Code](#toc.xhtml_s43a)

We will first manually perform the bag of words model to understand the working in detail.

Consider the sample corpus:

`docA = "We live for the freedom we love our freedom"`

`docB = "I feel happy enjoying freedom"`

The bag of words converts the text into word vectors and the weights are assigned as per the frequency of occurrence in the document. So let us now perform word tokenization to this set:

`bowA = docA.split(" ")`

`bowB = docB.split(" ")`

`bowB`

**Output**:

![](images/Figure-2.8.jpg)

**Figure 2.8:** Word Tokenized document A

What we have now is the list of words from each document. The total number of columns for the resultant vector would be the length of the distinct words in all the documents. So our next step is to find all the distinct documents:

`wordSet= set(bowA).union(set(bowB))`

`#all words in all bags/documents`

`wordSet`

We will then create a dictionary to hold the count of the words and then count the term frequency for each words:

`wordDictA = dict.fromkeys(wordSet, 0)`

`wordDictB = dict.fromkeys(wordSet, 0)`

`for word in bowA:`

`wordDictA[word]+=1`

`for word in bowB:`

`wordDictB[word]+=1`

`wordDictA`

**Outputs**:

![](images/Figure-2.9.jpg)

**Figure 2.9:** Outputs of WordSet and dictionary of count of words: Doc A

Finally, let us convert them into matrices:

`import pandas as pd`

`pd.DataFrame([wordDictA, wordDictB],index = ['doc1','doc2'])`

**Output**:

![](images/Figure-2.10.jpg)

**Figure 2.10:** Output of the bag of words model as a matrix

We have performed the Bag of words manually. But in most of the cases, we will make use of the BOW function from sklearn.

# [Performing bag-of-words using sklearn](#toc.xhtml_s44a)

We will take the same corpus we used for the one-hot encoding for bow (bag – of - words) so that we can differentiate who the two technique works:

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(min_df=0., max_df=1.)`

`cv_matrix = cv.fit_transform(norm_corpus)`

`cv_matrix = cv_matrix.toarray()`

`# get all unique words in the corpus`

`vocab = cv.get_feature_names()`

`# show document feature vectors`

`pd.DataFrame(cv_matrix, columns=vocab,index = ['doc1','doc2','doc3'])`

**Output**:

![](images/Figure-2.11.jpg)

**Figure 2.11:** Output of the Bag-Of-Words model as matrix using sklearn and their word list

Let us now look at the text we have to compare if the counts have been captured right or not:

![](images/Figure-2.12.jpg)

**Figure 2.12:** The text in the corpus

Here, if we look at the output and analyze, we can clearly see that the counts of each words have been captured very well by the **`count_vectorizer`**.

# [Difference between one-hot encoding and bag of words](#toc.xhtml_s45a)

As we can very well see from the preceding processes, one-hot encoding does not consider the frequency or count of occurrence of the words. Whereas the bag of words keeps track of the count of the words which will give us extra information about the text.

For example:

*   **Sentence 1**: This food tastes very good.
*   **Sentence 2**: This food tastes very bad.

If we look at both the sentences, we can easily say sentence two conveys a strong dislike than the first one. So, when we look at the polarity of the sentences, the second one will convey a strong one:

![](images/Figure-2.13.jpg)

**Figure 2.13:** Showing output of One-hot-encoding and BOW

The bag-of-words (bow) can help us avoid information loss.

# [Limitations](#toc.xhtml_s46a)

The BOW does not tell us anything about the spatial arrangement of the data, as in what word comes next, what is the context it is used in, etc. So we can make use of N-grams to capture even the spatial information from the text.

# [N-gram model](#toc.xhtml_s47a)

Here, N-grams is a combination of continuous words taken together in a sequence. Bi-grams are 2 words taken together where N = 2, tri-grams are 3 words taken together where N = 3, and so on:

`bv = CountVectorizer(ngram_range=(2,2))`

`bv_matrix = bv.fit_transform(norm_corpus)`

`bv_matrix = bv_matrix.toarray()`

`vocab = bv.get_feature_names()`

`pd.DataFrame(bv_matrix, columns=vocab, index = ['doc1','doc2','doc3'])`

**Output**:

![](images/Figure-2.14.jpg)

**Figure 2.14:** Showing output of Bi-gram model

The output shows each feature with bi-gram representing a two-word sequence from the text.

# [Limitations](#toc.xhtml_s48a)

Even though the bag of words captures the term frequency, there might be words that are present across all the documents that may dominate or mask the weight of other words.

# [TF-IDF](#toc.xhtml_s49a)

There are two frequencies associated with the words in a textual data: the relative frequency and the absolute frequency. The relative frequency is associated with the count of the word within the document and the absolute frequency is associated with the frequency of the word among all the documents. The BOW only concentrates on the relative frequency of the word but TF-IDF concentrates on both the relative frequency and also the absolute frequency. This will help in many cases where there are words that occur a lot of times across all the documents and might overshadow the other features that aren't so frequent but are important.

This is where TF-IDF comes into the picture. Where the **TF** stands for the **Term Frequency** and **IDF** stands for the **Inverse Document Frequency**.

Mathematically:

**TFIDF = TF * IDF**

Where,

TF and IDF are two different matrices.

Here, the term frequency matrix is the one generated in the bag of words model. There can also be other representations for this as the matrix output of one-hot-encoding can also be taken for the term frequency.

The inverse document frequency is the inverse of the document frequency for each word across all the documents:

![](images/c02eq-1.jpg)

Where,

IDF – here stands for the **Inverse Document Frequency** and *IDF(w)* stands for the IDF for the word ***w***. Here, this is a log of the total number of documents(*c*) divided by the count of that particular word inside the document*(df(w))*. This frequency may be zero to avoid the divide by zero error, we add 1 in the denominator. We then add the whole term after log with 1 to not ignore the terms that may have 0 idf.

# [Code](#toc.xhtml_s50a)

We will first manually perform the TF-IDF model to understand working in detail. Consider, the sample corpus:

`docA = " We live for the freedom we love our freedom"`

`docB = "I feel happy enjoying freedom"`

We then perform the same operations as we did for bag of words:

`bowA = docA.split(" ")`

`bowB = docB.split(" ")`

`bowB`

**Output**:

![](images/Figure-2.15.jpg)

**Figure 2.15:** Output of word tokenized doc B

After splitting the text into words, we create a dictionary of words and add 0's to each of the words as dummy values to start with:

`wordSet= set(bowA).union(set(bowB))`

`#all words in all bags/documents`

`wordDictA = dict.fromkeys(wordSet, 0)`

`wordDictB = dict.fromkeys(wordSet, 0)`

We then compute the term frequency matrix for both the documents in our corpus:

`def computeTF(wordDict, bow):`

`tfDict = {}`

`bowCount = len(bow)`

`for word, count in wordDict.items():`

`tfDict[word] = count / float(bowCount)`

`return tfDict`

`tfBowA = computeTF(wordDictA, bowA)`

`tfBowB = computeTF(wordDictB, bowB)`

After we compute the term frequency, we then compute the inverse document frequency for the documents in the corpus:

`def computeIDF(docList):`

`import math`

`idfDict = {}`

`N = len(docList)`

`#counts the number of documents that contain a word w`

`idfDict = dict.fromkeys(docList[0].keys(),0)`

`for doc in docList:`

`for word, val in doc.items():`

`if val > 0:`

`idfDict[word] +=1`

`#divide N by denominator above, take the log of that`

`for word, val in idfDict.items():`

`idfDict[word]= math.log(N / float(val))`

`return idfDict`

`idfs = computeIDF([wordDictA, wordDictB])`

Now that we have computed the *Term-Frequency* matrix and the *Inverse-Document-Frequency* matrix, let us write a function that computes the TF-IDF for the same:

`def computeTFIDF(tfBow, idfs):`

`tfidf = {}`

`for word, val in tfBow.items():`

`tfidf[word] = val * idfs[word]`

`return tfidf`

`tfidfBowA = computeTFIDF(tfBowA, idfs)`

`tfidfBowB = computeTFIDF(tfBowB, idfs)`

`tfidfBowA`

**Output**:

The dictionary of the each words and their weights as TF-Idf. Let us then convert them into a dataframe:

![](images/Figure-2.16.jpg)

**Figure 2.16:** Output showing dictionary with the normalized TF-IDF values for each words

Putting it into a matrix form:

`import pandas as pd`

`pd.DataFrame([tfidfBowA, tfidfBowB])`

**Output**:

![](images/Figure-2.17.jpg)

**Figure 2.17:** Output of TF-IDF matrix

As we can see, the output of TF-IDF gives us scaled and normalized values rather than the raw 1's and 0's output from the BOW or one-hot-encoding. Here, these numbers represent the significance of that particular word as the product of term frequency and inverse of the document frequency.

# [Performing TF-IDF using sklearn](#toc.xhtml_s51a)

Unlike how we used the same function for the one-hot, CBOW, and n-grams, we will use a different function to perform TF-IDF. The **`TfidfVectorizer`** is also present under the text feature extraction from sklearn and has an option to choose whether to use idf or not:

`from sklearn.feature_extraction.text import TfidfVectorizer`

`tv = TfidfVectorizer(min_df=0., max_df=1., use_idf=True)`

`tv_matrix = tv.fit_transform(norm_corpus)`

`tv_matrix = tv_matrix.toarray()`

`vocab = tv.get_feature_names()`

`pd.DataFrame(np.round(tv_matrix, 2), columns=vocab)`

**Output**:

![](images/Figure-2.18.jpg)

**Figure 2.18:** Output of TF-IDF matrix using Sklearn

This number gives us the weightage of the words as a weightage of term frequency and the inverse of document frequency.

# [Project -1](#toc.xhtml_s52a)

The dataset Electronics_data.xlsx is a subset of the bigger dataset from the Amazon product data site: **[http://jmcauley.ucsd.edu/data/amazon/](http://jmcauley.ucsd.edu/data/amazon/)**.

Generate Feature vectors for the following:

*   One-hot encoding
*   Bow
*   Bi-gram Bow

And then output the resultant shape of the matrices for the same using the library sklearn.

# [Solution](#toc.xhtml_s53a)

# [Loading the dataset](#toc.xhtml_s54a)

Let's import the dataset into our notebook and take a look at the sample data to understand how the data is:

`import pandas as pd`

`import numpy as np`

`data = pd.read_excel('Electronics_data.xlsx')`

`data.head()`

**Output**:

The data has two columns **`title`** and the **`Reviews`**; it is the **`Reviews`** column that we will be working with.

![](images/Figure-2.19.jpg)

**Figure 2.19:** Top 10 rows of the dataset

As this corpus is very large, we shall take 500 rows from this set for our purpose:

`data = data.iloc[0:500,:]data.head()`

We will then join the **`title`** and **`Reviews`** column together and create a column **`Full_text`**. This will be the column we will use to perform encodings:

`data['Full_text'] = data['title'].str.cat(data['Reviews'], sep =" ")`

`corpus = data['Full_text'].tolist()`

`corpus = np.array(corpus)`

# [Some basic pre-processings](#toc.xhtml_s55a)

The pre-processing steps that we are going to do here are stemming, removing special characters, converting to lower, and stop word removal. As seen in the previous section, the text is not very much dirty so this is enough:

`import nltk`

`import re`

`stop_words = nltk.corpus.stopwords.words('english')`

`ps = nltk.porter.PorterStemmer()`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`# filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`doc = ' '.join([ps.stem(word) for word in doc.split()])`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

**Output**:

The sample output of the pre-processed data would give us a good picture of all the pre-processing steps we did:

![](images/Figure-2.20.jpg)

**Figure 2.20:** Output of pre-processed text

Let us now move on to convert this text into one-hot vectors.

# [One-hot encoding](#toc.xhtml_s56a)

We will use **`CountVectorizer`** from the **`sklearn`** library here to convert the features into vectors. We will use the parameter binary and set it to **`True`** to obtain one-hot vectors:

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(min_df=0., max_df=1, binary=True)`

`cv_matrix = cv.fit_transform(norm_corpus)`

`cv_matrix = cv_matrix.toarray()`

`# get all unique words in the corpus`

`vocab = cv.get_feature_names()`

`# show document feature vectors`

`count_vec = pd.DataFrame(cv_matrix, columns=vocab)`

`count_vec.shape`

**Output**:

`(500, 4754)`

# [Bag of words](#toc.xhtml_s57a)

Similar to how it was done for one-hot encoding, we will make use of the **`sklearn`** library to convert the texts into BOW, but let the binary be False which is the default value:

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(min_df=0., max_df=1.)`

`cv_matrix = cv.fit_transform(norm_corpus)`

`cv_matrix = cv_matrix.toarray()`

`# get all unique words in the corpus`

`vocab = cv.get_feature_names()`

`# show document feature vectors`

`count_vec = pd.DataFrame(cv_matrix, columns=vocab)`

`count_vec.shape`

**Output**:

![](images/Figure-2.21.jpg)

**Figure 2.21:** Shape of Count Vectorizer

The sample output of the one-hot-encoding and BOW matrix is as follows:

![](images/Figure-2.22.jpg)

**Figure 2.22:** Sample output of One-Hot and BOW matrices, respectively

When we see the output of the one-hot vector and the BOW vectors together side by side gives us a clear picture of the difference between both of them.

# [Bag of N-grams model](#toc.xhtml_s58a)

The parameter **`ngram_range`** can be used to convert from just CBOW to n-gram BOW features. You can use 1, 2 to get unigrams and 2, 2 to get bigrams, and so on:

`from sklearn.feature_extraction.text import CountVectorizer`

`bv = CountVectorizer(ngram_range=(2,2))`

`bv_matrix = bv.fit_transform(norm_corpus)`

`bv_matrix = bv_matrix.toarray()`

`vocab = bv.get_feature_names()`

`bi_gram = pd.DataFrame(bv_matrix, columns=vocab)`

`bi_gram.shape`

**Output**:

![](images/Figure-2.23.jpg)

**Figure 2.23:** Shape of Count Vectorizer using n-gram feature

Let us now see the sample output of the 2-Gram CBOW model:

![](images/Figure-2.24.jpg)

**Figure 2.24:** Sample output of N-gram matrix

As discussed before, the N-gram output can be achieved using the **`sklearn`** by assigning changes to the parameter **`ngram_range`**.

# [Project -2](#toc.xhtml_s59a)

The data we will use for this project will be the data collected from SMS; the data has been tagged whether it is a **`Spam`** message or not (**`ham`**) in this case. The messages are in English (5,574 messages in total). Tagging has been done by humans. The original link with the dataset can be found at **[https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)**.

Generate the TF-IDF feature vector for the following using sklearn.

# [Loading the dataset](#toc.xhtml_s60a)

The first step will be to import the necessary packages we need. There are some other methods also to import which are discussed in *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml)* (please refer if needed):

`import pandas as pd`

`import numpy as np`

`data = pd.read_excel(r'spam.xlsx')`

`data.head()`

**Output**:

![](images/Figure-2.25.jpg)

**Figure 2.25:** Top 10 rows form the dataset

As this corpus is very large, we shall take 500 rows and remove unwanted columns from this set for our purpose:

`data = data.iloc[0:500,:2]`

`data.head()`

**Output**:

![](images/Figure-2.26.jpg)

**Figure 2.26:** Top 10 rows filtered dataset

The data is not very dirty compared to other datasets we have seen, so let us perform minimal pre-processing steps to the document.

# [Some basic pre-processings](#toc.xhtml_s61a)

The pre-processing steps that we will perform depends purely on the data that we deal with. For this particular data stemming, removing special characters, converting to lower, and stop word removal will be enough as the text is not very much dirty.

`import nltk`

`import re`

`stop_words = nltk.corpus.stopwords.words('english')`

`ps = nltk.porter.PorterStemmer()`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`# filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in`

`stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`doc = ' '.join([ps.stem(word) for word in doc.split()])`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

**Output:**

![](images/Figure-2.27.jpg)

**Figure 2.27:** Pre-processed Text

Now that we have got our pre-processed text, let us proceed to perform TF-IDF on the same.

# [TF-IDF](#toc.xhtml_s62a)

In the before step we have performed the basic pre-processing on the data. Now let us create TF-IDF vector –

`from sklearn.feature_extraction.text import TfidfVectorizer`

`tv = TfidfVectorizer(min_df=0., max_df=1., use_idf=True)`

`tv_matrix = tv.fit_transform(norm_corpus)`

`tv_matrix = tv_matrix.toarray()`

`vocab = tv.get_feature_names()`

`tf_idf = pd.DataFrame(np.round(tv_matrix, 2), columns=vocab)`

`tf_idf.shape`

**Output**:

`(500, 1657)`

![](images/Figure-2.28.jpg)

**Figure 2.28:** Output of the TF-IDF matrix

As we can see here, there are weights assigned to each of the terms by multiplying the term frequency and the Inverse Document Frequency (IDF).

# [Comparison of One-Hot, BOW, and TF-IDF](#toc.xhtml_s63a)

|  | **One-Hot-Encoding** | **Bag-Of-Words** | **Term-Frequency Inverse-Document-Frequency** |
| Working | Checks whether the word is present in the document or not. | Checks whether the word is present in the document and if present, it also captures the count along with a special arrangement in the N-gram model. | Checks whether the term is present in the document or not and if present, it captures the significance wrt to the TF and Inverse of DF. |
| Shape | Is equal to the total number of distinct terms in all the documents. | Is equal to the number of distinct terms in all the documents in case of Unigram and unique n-pair configuration in case of N-gram. | Is equal to the total number of distinct terms in all the documents. |
| Magnitude | It is 1 if there is occurrence of the word in that particular document. | It is the same as the count of the occurrence of the word in a document. | It is a normalized value that is the result of the product of the Term Frequency and IDF. |

**Table 2.2:** Comparing One-Hot, Bow, and TF-IDF

# [Conclusion](#toc.xhtml_s64a)

In this chapter, we looked at different techniques to convert the text into numbers. One-hot encoding is the conversion of text to vectors based on the presence of a word in a document. The weights of the vectors are just 1's or 0's. BOW is slightly advantageous than the one-hot vectors as the weights are the frequency of the words inside the document. However, the Bow doesn't care about the spatial arrangement of the data. So we saw the n-gram model which is same as the BOW but for a combination of words taken as a sequence. We then saw TF-IDF which takes into account the frequency of words among all the documents and not just within a single document.

You will now be able to analyze and understand the different types of text to number conversion techniques and know what parameters should you meddle with to generate the desired type of encoding using sklearn or even perform it manually.

We are able to provide normalized magnitudes with Term-Frequency and inverse of the document frequency with TF-IDF and also the special arrangement with the N-Gram model. We do not get any information regarding the context of the text data which could be very important in identifying the underlying pattern (text mining). We will discuss the methods used to capture the context of the text too in the next chapter.

# [Questions](#toc.xhtml_s65a)

1.  Make use of the manual function that we wrote to generate all the encoding for data used in project 1.
2.  Make use of the manual function that we wrote to generate all the encoding for data used in project 2.

# [Multiple choice questions](#toc.xhtml_s66a)

1.  **One–hot encoding captures the frequency of the occurrence of the words in a document.**
    1.  Yes
    2.  No
2.  **What is the package used for performing the text vectorization in Python?**
    1.  Tweepy
    2.  Scrappy
    3.  Sklearn
    4.  Pandas
3.  **What does IDF stand of in TF-IDF?**
    1.  Intelligent Document Frequency
    2.  Inverse Document Frequency
    3.  Inherent Digital Foundation
    4.  Internal Document Frequency
4.  **What is the formula for calculating IDF?**
5.  **The N-Gram model becomes unusable as we go above bi-gram as it will have more zeros.**
    1.  True
    2.  False

# [Answers](#toc.xhtml_s67a)

1.  **b**
2.  **c**
3.  **b**
4.  ![](images/c02eq-2.jpg)
5.  **a**

# [CHAPTER 3](#toc.xhtml_c03)

# [Word Embeddings](#toc.xhtml_c03)

# [Introduction](#toc.xhtml_s68a)

Although TF-IDF could still extract information about the term frequency and the document frequency, we still lack a proper technique that could extract the information from the context of the words.

Besides having all the words in any language, the main power lies in understanding the meaning of all these words and also how they form a sentence given the context they appear in. For example:

`“Tom hugged his wife! So did Hank.”`

Now, take a look at the preceding sentence. Here, this sentence says tom hugged his wife and it also says so did hank!! So, did hank hug tom's wife? Such ambiguity may exist in the data. So it is necessary to have a clear understanding of the context of the data. These word embeddings are very important in understanding the context of the text where each word is converted into a word vector which helps in finding similar words.

# [Structure](#toc.xhtml_s69a)

In this chapter, we will learn:

*   Word vectors or word embeddings
*   Difference between word vector and TF-IDF
*   Feature engineering with word embeddings
*   Word2Vec
*   t-SNE
*   GloVe model
*   FastText
*   t-SNE visualization
*   Finding odd words using FastText
*   Comparing Word2Vec, GloVe, and FastText
*   Using pre-trained word embeddings

# [Objective](#toc.xhtml_s70a)

After studying this chapter, you should be able to:

*   Take any data/text and convert it to vector.
*   Apply different techniques like Word2Vec, GloVe, and FastText on any given text.
*   Differentiate between Word vector, Bag of Words and TF-IDF.
*   Create and compare Word2Vec, GloVe, and FastText with any text.

# [Word vectors or word embeddings](#toc.xhtml_s71a)

Simple vectors of numbers that represent the meaning of a word are called word vectors. Here, each number in the vector represents the meaning of the vector as the weight.

In *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml),* we discussed that feature engineering is the key to creating a better and high-performance model. As discussed earlier, though CBOW and TF-IDF are effective methods of feature extraction from the text data, they are still a bag of unstructured words. By converting the text into word vectors with word embeddings, we can extract additional information like the structure, semantics, sequence, and the context of the words around it in each document.

With the above statements we can observe that CBOW and TFIDF model might not be able to capture the complete information. Thus, we will explore more sophisticated models like **Word Embeddings**.

# [Difference between word embeddings and TF-IDF](#toc.xhtml_s72a)

|  | **Word embeddings** | **TF-IDF matrix** |
| **Usage** | These are vectors that capture words similar with other words in a multi-dimensional space. | This is a sparse matrix where the words carry weight with no meaning. |
| **Training** | Uses external large corpus for training. | No external corpus of data involved. |
| **Memory usage** | Very high memory usage. | Low memory usage when compared to word embeddings. |
| **Application** | Since it is applied to each word individually, it is ideal for places like machine translation and so on. | Since it is applied for all the documents, it is ideal for larger files. |

**Table 3.1:** Comparison of word embeddings and TF-IDF technique

# [Feature engineering with word embeddings](#toc.xhtml_s73a)

We will look at the following three main feature engineering techniques in this chapter:

*   Word2Vec
*   Glove
*   Fast Text

# [Word2Vec](#toc.xhtml_s74a)

Created in 2013 by Google based on a pre-defined two-layer neural network trained to generate vector representations of words through which we can extract highly-contextual and semantic similarity. It is an unsupervised method where a large text data is input from which we create a vocabulary and produce similar word embeddings for each word in the vocabulary.

As discussed, each word is represented in the form of a vector when it comes to word2vec embedding. Let us now look at an example implementing word2vec for a sample corpus:

# [Code](#toc.xhtml_s75a)

**Preparing** **the** **corpus**:

`import pandas as pd`

`import numpy as np`

`pd.options.display.max_colwidth = 200`

`corpus = ['This has been a rainy weather.',`

`'Tamil Nadu capital only one with bad weather',`

`'Animals to get tokens under new regulations set by Tamil Nadu Government',`

`'Food and nutrition are the way that we get fuel',`

`'Biriyani is one of the most liked food in India',`

`'Tiger is the national animal of India',`

`'Sunny weather is when the sun shines',`

`'Fox is the smartest among animals']`

`labels = ['weather', 'weather', 'animals', 'food', 'food', 'animals', 'weather', 'animals']`

`corpus = np.array(corpus)`

`corpus_df = pd.DataFrame({'Document': corpus, 'Category': labels})`

`corpus_df = corpus_df[['Document', 'Category']]`

`corpus_df`

**Output**:

![](images/Figure-3.1.jpg)

**Figure 3.1:** Output of a sample corpus and its classification into various categories

**Pre-processings:**

`import nltk`

`import re`

`stop_words = nltk.corpus.stopwords.words('english')`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`# filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

**Output:**

![](images/Figure-3.2.jpg)

**Figure 3.2:** Output of the text after normalization and convertion into vectors

**Importing the Word2Vec model from Gensim:**

Gensim is an open-source library that can be used for unsupervised natural language processing. It already includes implementations of models like wor2vec, fastText, and so on. This allows us to select the parameters like word vector dimensionality, the window size which determines the number of words before and after that would be included as the context word for the given word, and the minimum times a word needs to be seen in the training data for quality results.

So, let us now understand what these terms mean. Consider the following sentence:

**This has been a rainy weather.**

Let us assume the window size here is 3, Skip-gram here is 1\. Given a specific word with window 3, we will start forming words inside the window with that specific word.

**has** been a rainy weather – (this, has)

**This** **been** a rainy weather – (has, this),(has, been)

This **has** **a** rainy weather – (been, has),(been, a)

For every word, one word will be selected on both sides of the specific word for the window size being 3.

Here, with these pair of words suppose (tamil, food) and (tamil, nadu),the pair of words (tamil, nadu) will occur in many places together than (tamil, food), so when we look up tamil, then the probability for the output to be nadu will be greater than the word food, as the word food can be associated with many other entities

**Code**:

`import nltk`

`from gensim.models import word2vec`

`tokenized_corpus = [nltk.word_tokenize(doc) for doc in norm_corpus]`

`# Set values for various parameters`

`feature_size = 15 # Word vector dimensionality`

`window_context = 20 # Context window size`

`min_word_count = 1 # Minimum word count`

`sg = 1 # skip-gram model`

`w2v_model = word2vec.Word2Vec(tokenized_corpus, size=feature_size,`

`window=window_context, min_count = min_word_count,`

`sg=sg, iter=5000)`

Now that we have fit the model, let us check the vector for a particular word, say **`weather`**:

`w2v_model.wv['weather'], w2v_model.wv['weather'].shape`

**Output**:

![](images/Figure-3.3.jpg)

**Figure 3.3:** Output vector of a particular word “weather” and its shape

The shape of the vector is 15, which we have already specified as **`feature_size`**.

# [t-SNE](#toc.xhtml_s76a)

t-SNE stands for t-Distributed Stochastic Neighbor Embedding. This is an unsupervised learning technique that can be used mainly for visualization of high-dimensional data and also for data exploration purposes. The visualization of the embeddings is as follows:

`import matplotlib.pyplot as plt`

`%matplotlib inline`

`# visualize embeddings`

`fromsklearn.manifold import TSNE`

`words = w2v_model.wv.index2word`

`wvs = w2v_model.wv[words]`

`tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)`

`np.set_printoptions(suppress=True)`

`T = tsne.fit_transform(wvs)`

`labels = words`

`plt.figure(figsize=(12, 6))`

`plt.scatter(T[:, 0], T[:, 1], c='orange', edgecolors='r')`

`for label, x, y in zip(labels, T[:, 0], T[:, 1]):`

`plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0), textcoords='offset points')`

![](images/Figure-3.4.jpg)

**Figure 3.4:** A visual representation of words in a corpus, the closer two words are the more connected or associated.

As we all know that Word2Vec is already trained with a larger corpus, it could easily identify and differentiate among the different contexts present in the different words of the sentence. Visualizing the vectors as a dataframe:

`vec_df = pd.DataFrame(wvs, index=words)`

`vec_df.head(20)`

**Output**:

![](images/Figure-3.5.jpg)

**Figure 3.5:** Words in our sample corpus as vectors depicted in a dataframe

# [Word similarity dataframe](#toc.xhtml_s77a)

The first step is to importing necessary packages. This is how you need to import packages -

`import numpy as np`

`from sklearn.metrics.pairwise import cosine_similarity`

`similarity_matrix = cosine_similarity(vec_df.values)`

`similarity_df = pd.DataFrame(similarity_matrix, index=words,`

`columns=words)`

`similarity_df.head(10)`

**Output**:

![](images/Figure-3.6.jpg)

**Figure 3.6:** Determining similarity between words and finding nearest words in the same direction.

`feature_names = np.array(words)`

`similarity_df.apply(lambda row: feature_names[np.argsort(-row.values) [1:4]], axis=1)`

![](images/Figure-3.7.jpg)

**Figure 3.7:** From the daaframe that we obtained in the previous step, sorting the first 3 words

# [Global Vector (GloVe) Model](#toc.xhtml_s78a)

The Global Vector model is an unsupervised learning model that finds out how frequently words appear together in a bigger corpus. It is a count based model. In this method, we will be finding the semantic relationships between words from co-occurrence matrix

**So why use Glove when Word2Vec is already in use?**

The main advantage of Glove here is unlike Word2Vec, GloVe does not rely on the local context of the word information that the document provides. Rather obtains the information as the global level to get the word vectors.

*“You will know a word by the company it keeps.”*

*– J.R. Firth*

So in word vectors, we form a tuple of words and then we use these tuples and feed these into a model and then predict the context of the word.

Example:

If we take a sentence *The food was the best*.

Word2Vec would not capture the information like whether the word *The* in the sentence is a special context for the words food and best in the sentence or it is just a stopword.

**How does GloVe overcome this disadvantage of Word2Vec?**

GloVe aims at creating a word-context co-occurrence matrix. The Co-occurrence matrix for our example with window size 1 is as follows:

|  | **the** | **food** | **was** | **best** |
| **the** | 0 | 1 | 1 | 1 |
| **food** | 1 | 0 | 1 | 0 |
| **was** | 1 | 1 | 0 | 0 |
| **best** | 1 | 0 | 0 | 0 |

**Table 3.2:** Co-occurrence matrix for our example with window size = 1

We then perform matrix factorization to this matrix for approximation purposes. Now that we know the approximate word context matrix, we then find the same WC matrix from the **Word-Feature** (**WF**) matrix and **Feature-Context** (**FC**) matrix with which we try to factorize:

**WC = WF x FC.**

Our main aim here will be to reconstruct the **Word-Context** matrix that we have already by assigning random weights to WF and FC and then arrive at WC' (an approximated value of WC). We find the error as the measure of how close it is to WC. We use **Stochastic Gradient Descent** (**SGD**) to minimize the error. The **Word-Feature** (**WF**) matrix is the word embedding for the words. F here is the dimension of these vectors which can be set beforehand.

# [The GloVe Model using Spacy](#toc.xhtml_s79a)

Let us use the GloVe model using the open-source package **`spacy`**. If you already have installed Spacy, we will use **`en_vectors_web_lg`** where the dimension is 300 per word vector and is trained using the common crawl with GloVe.

Install instructions:

**`# Use the following command to install spaCy`**

**`>pip install -U spacy`**

OR

**`>conda install -c conda-forge spacy`**

Download the Spacy English model and the spacy English word vector model. The general naming convention for model packages in spacy is **`[lang]_[name]`**. Here, we will download is the one with dimension 300.

**`en_vectors_web_lg`** – means that we will download English language vectors for web text size large. Size can be (**`sm`**, **`md`**, or **`lg`**):

`!python -m spacy download en`

`!python -m spacy download en_vectors_web_lg`

# [Loading the downloaded vector model](#toc.xhtml_s80a)

Before loading the particular model, we need to importing necessary libraries from where we can access the data -

`import spacy`

`import en_vectors_web_lg`

`nlp = en_vectors_web_lg.load()`

`total_vectors = len(nlp.vocab.vectors)`

`print('Total word vectors:', total_vectors)`

**Output**:

![](images/Figure-3.8.jpg)

**Figure 3.8:** Output of total number of vectors in en_vectors_web_lg

# [Word vector dataframe](#toc.xhtml_s81a)

While converting the data into word vector, the first step is to obtain the unique words present in the entire corpus –

`unique_words = list(set([word for sublist in tokenized_corpus for word`

`in sublist]))`

`word_glove_vectors = np.array([nlp(word).vector for word`

`in unique_words])`

`vec_df = pd.DataFrame(word_glove_vectors, index=unique_words)`

`vec_df.head()`

**Output**:

![](images/Figure-3.9.jpg)

**Figure 3.9:** We have created a dataframe from our unique words w.r.t to the words in the entire corpus (Glove Model)

Here, we used the word vector model of dimension 300 and we have got 300 columns.

# [t-SNE visualization](#toc.xhtml_s82a)

In the following steps, we will try to create the t-SNE vector after which we will try to visualize our vector to have a better understanding –

`tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=3)`

`np.set_printoptions(suppress=True)`

`T = tsne.fit_transform(word_glove_vectors)`

`labels = unique_words`

`plt.figure(figsize=(12, 6))`

`plt.scatter(T[:, 0], T[:, 1], c='red', edgecolors='r')`

`for label, x, y in zip(labels, T[:, 0], T[:, 1]):`

`plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0), textcoords='offset points')`

**Output**:

![](images/Figure-3.10.jpg)

**Figure 3.10:** Visualizing the Glove Vector Model

# [Word similarity dataframe](#toc.xhtml_s83a)

To create a Cosine Similarity matrix, we need to importing necessary libraries and functions with which we can create the cosine similarity matrix –

`import numpy as np`

`from sklearn.metrics.pairwise import cosine_similarity`

`similarity_matrix = cosine_similarity(vec_df.values)`

`similarity_df = pd.DataFrame(similarity_matrix, index=unique_words, columns=unique_words)`

`similarity_df.head(10)`

**Output:**

![](images/Figure-3.11.jpg)

**Figure 3.11:** Creating a dataframe based on Cosine Similarity

`feature_names = np.array(unique_words)`

`similarity_df.apply(lambda row: feature_names[np.argsort(-row.values) [1:4]], axis=1)`

![](images/Figure-3.12.jpg)

**Figure 3.12:** Sorting the top three words associated based on Cosine Similarity

Using cosine similarity, we have tried to find the top few similar words using Cosine Similarity.

# [fastText](#toc.xhtml_s84a)

Introduced in 2016, fastText was essentially an improvement of the Vanilla Word2Vec model. This is an open-source light weight model that allows users work on text classification, text representation and is claimed to have the following:

*   Recent state-of-the-art English word vectors.
*   Word vectors for 157 languages trained on Wikipedia and Crawl.
*   Models for language identification and various supervised tasks.

**Why Fast-text?**

As we all know, Word2Vec only takes each word as a single entity and ignores the morphological structure the words occur in. fastText, on the other hand, considers these words as n-gram bag of words.

For example:

Consider the word: **`Success`** with **`n=3`**.

Then, the fastText would represent the word as **`<su, suc, ucc, cce, ces, ess, ss>`** where the

*   **`<`** – represents the beginning of the word
*   **`>`** –represents the end of the word

And the word **`<Success>`** is taken as a whole. This would help a lot in understanding the prefixes, suffixes, and the meaning of the shorter words better. Once we have the n-gram representation of the word, we will then train a skipgram model to get the embeddings.

**But how is this helpful in understanding shorter words better?**

Consider the word **`<here>.`** If we represent the word for **`n=3,`** we will get **`<he, her, ere, re>`** and the word **`<her>`** is different from the tri-gram derived from the word **`<here>`**.

The paper mentioned in the next paragraph (official paper of the model), suggests us to extract all the n-grams from **`n≥ 3`** and **`n≤ 6`**. Thereby, we will represent a word by the total sum of or the average of the embeddings of the n-grams. Because of the presence of n-grams for the words, there will be a higher probability to get a good representation of rare words with their character-based n-grams occurring in many other words.

Based on the paper: 'Enriching Word Vectors with Subword Information'

# [fastText using Gensim](#toc.xhtml_s85a)

Just like Word2Vec, we can select the dimension of the embeddings for each word by setting values in the parameter -

`from gensim.models.fasttext import FastText`

`# Set values for various parameters`

`feature_size = 15 # Word vector dimensionality`

`window_context = 20 # Context window size`

`min_word_count = 1 # Minimum word count`

`sg = 1 # skip-gram model`

`ft_model = FastText(tokenized_corpus, size=feature_size,`

`window=window_context, min_count = min_word_count,`

`sg=sg, iter=5000)`

# [t-SNE visualization](#toc.xhtml_s86a)

Let us now create tSNE vector for our sample data and visualize it so we can have a better understanding of the working –

`# visualize embeddings`

`From sklearn.manifold`

`import TSNE`

`words = ft_model.wv.index2word`

`wvs = ft_model.wv[words]`

`tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)`

`np.set_printoptions(suppress=True)`

`T = tsne.fit_transform(wvs)`

`labels = words`

`plt.figure(figsize=(12, 6))`

`plt.scatter(T[:, 0], T[:, 1], c='green', edgecolors='k')`

**`for`** `label, x, y` **`in`** `zip(labels, T[:, 0], T[:, 1]):`

`plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0),`

`textcoords='offset points')`

**Output**:

![](images/Figure-3.13.jpg)

**Figure 3.13:** Visualizing our sample document corpus based on t-SNE model

`ft_model.wv['weather'], ft_model.wv['weather'].shape`

**Output**:

![](images/Figure-3.14.jpg)

**Figure 3.14:** Output score of each feature in t-SNE

The preceding output shows an array of size 15, as we mentioned earlier in our **`feature _size`** as 15.

# [Finding Odd word out using FastText](#toc.xhtml_s87a)

Given a series of words and finding the odd one out using fastText

`st1 = "rain sunny hat"`

`print('Odd one out for [',st1, ']:',`

`ft_model.wv.doesnt_match(st1.split()))`

`st2 = "government nation sausages"`

`print('Odd one out for [',st2, ']:',`

`ft_model.wv.doesnt_match(st2.split()))`

**Output**:

![](images/Figure-3.15.jpg)

**Figure 3.15:** Finding the odd one out

We have tried to print the odd word using FastText.

# [Difference between Word2Vec, GloVe, and FastText](#toc.xhtml_s88a)

Word2Vec and GloVe are similar to each other. Word2Vec takes text as training data and results in embeddings whether those words appear in similar context or not. On the other hand, GloVe takes the entire corpus as input and finds embedding related to the probabilities that two words appear together in the corpus. FastText goes one step further and takes into account parts of each word (n-grams), thus enabling it to generalize unknown words:

*   FastText treats the rare words well by generating better word embeddings, which is not the case in Word2Vec and GloVe.
*   Out of the vocabulary words: FastText generates word embeddings for these out of the vocabulary words with the n-grams. Word2Vec and GloVe cannot achieve this.
*   The hyperparameters play a very important role in training the FastText models considering selecting the n-gram level.
*   It would take longer to generate FastText embeddings than Wor2Vec and GloVe.
*   The memory requirement is also large for FastText as they need to house the number of n-grams into the same bucket.

# [Using pre-trained word embeddings](#toc.xhtml_s89a)

We will use the word2vec word vector model that is pre-trained on the Google News corpus. You can download the model from the following link: **[https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit](https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit)**

Download the **`gun`** zip file and extract it. It will have the extension .bin.

# [Importing necessary libraries](#toc.xhtml_s90a)

Let us now importing necessary libraries and build the Word2Vec model for our sample data:

`import pandas as pd`

`import numpy as np`

`from matplotlib import pyplot`

`from nltk.tokenize import word_tokenize`

`import gensim`

`import os`

`import nltk`

`nltk.download('stopwords')`

`nltk.download('punkt')`

`import re`

`%matplotlib inline`

`import spacy`

`nlp = spacy.load('en_core_web_sm')`

# [Loading the Word2Vec model](#toc.xhtml_s91a)

Loading a specific vector model from the Gensim package:

`model = gensim.models.KeyedVectors.load_word2vec_format(`

`'GoogleNews-vectors-negative300.bin', binary=True)`

# [Sample data initialization](#toc.xhtml_s92a)

Creating a sample data and forming dataframe from the data:

`import pandas as pd`

`import numpy as np`

`pd.options.display.max_colwidth = 200`

`corpus = ['This has been a rainy weather.',`

`'Tamil Nadu capital only one with bad weather',`

`'Animals to get tokens under new regulations set by Tamil Nadu`

`Government',`

`'Food and nutrition are the way that we get fuel',`

`'Biriyani is one of the most liked food in India',`

`'Tiger is the national animal of India',`

`'Sunny weather is when the sun shines',`

`'Fox is the smartest among animals']`

`labels = ['weather', 'weather', 'animals', 'food', 'food', 'animals', 'weather', 'animals']`

`corpus = np.array(corpus)`

`corpus_df = pd.DataFrame({'Document': corpus, 'Category': labels})`

`corpus_df = corpus_df[['Document', 'Category']]`

`corpus_df`

**Output**:

![](images/Figure-3.16.jpg)

**Figure 3.16:** A dataframe consisting of each

`document and category to which it belongs based on our sample input`

# [Pre-processings and word tokenizations](#toc.xhtml_s93a)

As seen, it is extremely necessary to perform proper pre-processing and convert the sentence to words in order to get proper word embeddings. Step by step we will convert it into the format we need:

`stop_words = nltk.corpus.stopwords.words('english')`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`# filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`norm_corpus`

`tokenized_corpus = [nltk.word_tokenize(doc) for doc in norm_corpus]`

Now **`tokenized_corpus`** would contain the word tokenized text data. Let us now extract all unique words from our word **`tokenized_corpus`**.

# [Extracting list of unique words](#toc.xhtml_s94a)

While forming corpus from the given data, only the unique words present in total corpus, is necessary for us:

`words= list(set([j for i in tokenized_corpus for j in i]))`

`len(words)`

**Output**:

![](images/Figure-3.17.jpg)

**Figure 3.17:** The number of unique words present

# [t-SNE visualization](#toc.xhtml_s95a)

Fitting the t-SNE model to our data and visualizing it to have a better understanding.

`# visualize embeddings`

`from sklearn.manifold import TSNE`

`#words = w2v_model.wv.index2word`

`wvs = model.wv[words]`

`tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)`

`np.set_printoptions(suppress=True)`

`T = tsne.fit_transform(wvs)`

`labels = words`

`plt.figure(figsize=(12, 6))`

`plt.scatter(T[:, 0], T[:, 1], c='orange', edgecolors='r')`

`for label, x, y in zip(labels, T[:, 0], T[:, 1]):`

`plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0),`

`textcoords='offset points')`

**Output**:

![](images/Figure-3.18.jpg)

**Figure 3.18:** t-SNE Visualization of embedding based on our sample document

In both the preceding and following plots, we are trying to visualize our embedding vector based on different methods.

The two images compare our word vectors from pre-trained Word2Vec and GloVe built purely based on our sample corpus. A comparison between word vectors from pre-trained Word2Vec and Vectors is built using just the sample corpus:

![](images/Figure-3.19.jpg)

**Figure 3.19:** Word Vectors built using only our sample document

The following figure represents Word vectors built using pre-trained Word2Vec:

![](images/Figure-3.20.jpg)

**Figure 3.20:** Word vectors built using pre-trained Word2Vec

The vectors that are obtained using the pre-trained word2vec give us more meaningful vectors as the similar words such as the **`national`**, **`government`**, **`capital`**, and **`india`** are closer to each other than in the other. When it comes to the words like **`fox`**, **`tiger`**, **`animal`**, and **`animals`** which have similar vectors but they are very different when it comes to vectors that are built just using this corpus.

# [Project](#toc.xhtml_s96a)

Scrape and obtain word embeddings for the data from inshots using Word2Vec.

# [Solution](#toc.xhtml_s97a)

# [Importing necessary libraries](#toc.xhtml_s98a)

In the below steps, we will build a Word2Vec model for our data. Let us perform each step one at a time:

`import pandas as pd`

`import numpy as np`

`from gensim.models import Word2Vec`

`from sklearn.decomposition import PCA`

`from matplotlib import pyplot`

`from nltk.tokenize import word_tokenize`

`from gensim.models import KeyedVectors`

`from matplotlib.pyplot import figure`

`import gensim`

`import requests`

`from bs4 import BeautifulSoup`

`import seaborn as sns`

`import os`

`import nltk`

`nltk.download('stopwords')`

`nltk.download('punkt')`

`import re`

`%matplotlib inline`

`import spacy`

`nlp = spacy.load('en_core_web_sm')`

# [Loading the Word2Vec model](#toc.xhtml_s99a)

Now, let us load the particular model that we wish to use and store it in a variable:

`model = gensim.models.KeyedVectors.load_word2vec_format('GoogleNews-vectors-negative300.bin', binary=True)`

# [Scrapping data from inshots](#toc.xhtml_s100a)

Let us now extract the real-time data from inshots and then use this pre-trained Word2Vec to convert the text data to real-time word vectors:

Let us choose a few urls from Inshorts web pages and try to extract the text:

`seed_urls = ['https://inshorts.com/en/read/technology',`

`'https://inshorts.com/en/read/sports',`

`'https://inshorts.com/en/read/world']`

`def build_dataset(seed_urls):`

`news_data = []`

`for url in seed_urls:`

`news_category = url.split('/')[-1]`

`data = requests.get(url)`

`soup = BeautifulSoup(data.content, 'html.parser')`

`news_articles = [{'news_headline': headline.find('span', attrs={"itemprop": "headline"}).string,`

`'news_article': article.find('div',`

`attrs={"itemprop": "articleBody"}).string,`

`'news_category': news_category}`

`for headline, article in`

`zip(soup.find_all('div',`

`class_=["news-card-title news-right-box"]),`

`soup.find_all('div',`

`class_=["news-card-content news-right-box"]))`

`]`

`news_data.extend(news_articles)`

`df = pd.DataFrame(news_data)`

`df = df[['news_article', 'news_category']]`

`returndf`

`news_df = build_dataset(seed_urls)`

`news_df.head(10)`

**Output**:

![](images/Figure-3.21.jpg)

**Figure 3.21:** A dataframe consisting of differnet news articles from inshorts each as different documents and category to which it belongs

To show proper visualizations possible, let us take a sample of 5 rows from the scrapped data:

`news_df = news_df.head()`

`news_df['news_article'] = news_df['news_article'].astype('str')`

# [Pre-processings and word tokenizations](#toc.xhtml_s101a)

As seen, it is extremely necessary to perform proper pre-processings and convert the sentence to words in order to get proper word embeddings:

`def lemmatize_text(text):`

`text = nlp(text)`

`text = ' '.join([word.lemma_ if word.lemma_ != '-PRON-' else`

`word.text for word in text])`

`return text`

`news_df['news_article'] = news_df['news_article'].`

`apply(lemmatize_text)`

`corpus = np.array(news_df['news_article'])`

`corpus_df = news_df`

`stop_words = nltk.corpus.stopwords.words('english')`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`# filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in`

`stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`return doc`

`normalize_corpus = np.vectorize(normalize_document)`

`norm_corpus = normalize_corpus(corpus)`

`tokenized_corpus = [nltk.word_tokenize(doc) for doc in norm_corpus]`

Now **`tokenized_corpus`** would contain the word tokenized text data. Let us now extract all unique words from our word **`tokenized_corpus`**.

# [Extracting list of unique words](#toc.xhtml_s102a)

To create a vocabulary, we need to first extract the unique words present in the corpus:

`words= list(set([j for i in tokenized_corpus for j in i]))`

`len(words)`

**Output**:

![](images/Figure-3.22.jpg)

**Figure 3.22:** Number of unique words present

# [Removing words not in vocab](#toc.xhtml_s103a)

Here, there might be words that are names of a place or people that might not be in the Word2Vec vocabulary. We will need to remove from our words to get vector representations for the same:

`for word in words:`

`if word not in model.vocab:`

`words.remove(word)`

`len(words)`

**Output**:

![](images/Figure-3.23.jpg)

**Figure 3.23:** Number of words after removing words not present in the Word2Vec library

There were 138 words before and after removing words that are not in the Word2Vec vocabulary, there are only 125 words.

# [t-SNE visualization](#toc.xhtml_s104a)

`Once our pre-processing of the data is complete, let us now fit tSNE model and visualize the output:`

`# visualize embeddings`

`from sklearn.manifold import TSNE`

`#words = w2v_model.wv.index2word`

`wvs = model.wv[words]`

`tsne = TSNE(n_components=2, random_state=42, n_iter=5000, perplexity=5)`

`np.set_printoptions(suppress=True)`

`T = tsne.fit_transform(wvs)`

`labels = words`

`plt.figure(figsize=(12, 6))`

`plt.scatter(T[:, 0], T[:, 1], c='orange', edgecolors='r')`

`for label, x, y in zip(labels, T[:, 0], T[:, 1]):`

`plt.annotate(label, xy=(x+1, y+1), xytext=(0, 0),`

`textcoords='offset points')`

**Output:**

![](images/Figure-3.24.jpg)

**Figure 3.24:** Vector representations of our sample documents scraped from inshorts based on the Word2Vec method

# [Conclusion](#toc.xhtml_s105a)

In this chapter, we learned about word embeddings. We saw different methods to convert text to word vectors. We saw three types of word embeddings Word2Vec, GloVe, and fastText. The first two uses text as input and creates word embeddings to find the probabilitiy of co-occurrence of words in the embeddings. Further, we saw that fastText treats each word as n-grams in addition to the word itself. This preseves the meaning of shorter words which might be found in ngrams of other words. This preserves the context of the whole text and thus does a very good job of generalization. As of now, we learned how to convert text to word embeddings. In the upcoming chapter, we will look how to categorize a text or document based on its context.

# [Project](#toc.xhtml_s106a)

Scrape and obtain word embeddings for the data from inshots using GloVe.

# [CHAPTER 4](#toc.xhtml_c04)

# [Topic Modeling](#toc.xhtml_c04)

# [Introduction](#toc.xhtml_s107a)

We are living in an era of information overloading. The era of Internet has bombarded us with a new level of possibilities to access and generate data with the rise of social media, websites, etc. This is make our decision making more difficult as we are over loaded with information. We cannot spend the entire time reading and classifying the information. Business is all about making important decisions quickly. Extracting information from the data and making a decision is not an easy task. To make our work easier and take quick decisions, we need to first extract that huge amount of data. With efficient and structured methods of information extraction, we can take our decision in a simplified manner. This method is termed *topic modeling*. To perform topic modeling, we will learn few techniques, which we will discuss in this chapter.

# [Structure](#toc.xhtml_s108a)

In this chapter, we will learn:

*   Topic modeling
*   Singular value decomposition
*   Latent semantic indexing
*   TF-IDF vectorization
*   Advantages and disadvantages of LSI
*   Latent Dirichlet Allocation
*   Generating Bi-Gram (Bag of Words)
*   LDA using Gensim and Visualization
*   Extending stop words and building n-gram models
*   Creating Term-Document frequency and the LDA model
*   Dominant topic identification
*   PyLDAvis
*   Disadvantages of LDA
*   Building TF-IDF vectorizer
*   NMF modeling
*   Disadvantages of NMF

# [Objectives](#toc.xhtml_s109a)

After studying this chapter, you should be able to:

*   Take any data/text and find the topic of the text/data.
*   Apply different techniques like Latent Semantic Indexing (LSI) and Latent Dirichlet Allocation (LDA) on any given text.
*   Generate Bag of Words for any text visualizing the input text
*   Create a term – document frequency and build a model.

# [Topic modeling](#toc.xhtml_s110a)

It is the process of using statistical and mathematical modeling techniques to extract topics from the documents. The focus here is on the corpus because the number of topics here depends on how the corpus is. The more varied the corpus the more topics we will have.

Before we move on, let us take a look at many of the mathematical concepts that can be helpful in understanding topic modeling in detail. This is just an overview of the concepts and not in detail

# [Identity a matrix](#toc.xhtml_s111a)

A matrix where only the diagonals are present and whose value is 1 is called as an identity matrix of shape m x n where m rows and n columns are present.

For example, an identity matrix of dimension 2x2

![](images/c04eq-1.jpg)

# [Unitary matrix](#toc.xhtml_s112a)

A unitary matrix is a matrix which upon multiplication with its own transpose gives us the result as an identity matrix of dimension m x n.

Let A be a matrix of shape m x n then,

*AXA*[*T*] *= I[m]Xn*

# [Eigen values and Eigen vectors](#toc.xhtml_s113a)

Consider having a square matrix B. For example

![](images/c04eq-2.jpg)

And a scalar , if

*Bxλ = λxv*

Where is a non-zero vector; In that case here is the eigen value and *v* is the Eigen vector for the matrix B. Similarly, there are two types of right eigen vectors and left eigen vectors, as finding eigen vectors is computationally an extensive process, we will make use of Python to find the same. We will make use of the linear algebra package from **SciPy**.

**Code**:

`import numpy as np`

`import matplotlib.pyplot as plt`

`import scipy.linalg as la`

`A = np.array([[3,2],[3,-2]])`

`print(A)`

**Output**:

![](images/Figure-4.1.jpg)

**Figure 4.1:** Printing a 2D array

`eigvals, eigvecs = la.eig(A)`

`print(eigvals)`

**Output**:

![](images/Figure-4.2.jpg)

**Figure 4.2:** Printing the Eigen vector of the before array

Finding the left eigen vectors:

`eigvals_left, eigvecs_left = la.eig(A,left = True,right = False)`

`print(eigvecs_left)`

**Output**:

![](images/Figure-4.3.jpg)

**Figure 4.3:** Finding and printing the left Eigen Vectors

Finding the right eigen vectors – the function **`la.eig()`** finds right eigen vectors by default if not specified:

`print(eigvecs)`

**Output**:

![](images/Figure-4.4.jpg)

**Figure 4.4:** Finding and printing the left Eigen Vectors

# [Singular value decomposition](#toc.xhtml_s114a)

This is a linear algebraic technique in which a matrix *M* of dimension m x n (m rows and n columns) can be represented in terms of three different matrices:

*M*[*mXn*] *= U*[*mXm*] *S*[*mXn*] *Vn*[*Xn**T*]

Here, the factorization can be applied to matrices that are real or complex. The decompositions are as follows:

*   The U here represents a unitary matrix and is the left eigen vector of M. S here is a diagonal matrix where the diagonal elements being positive real numbers and *V*[*T*] represents a unitary matric and is the right eigen vector of M.

Let us now look at how to perform SVD to the given matrix.

**Code**:

`from numpy import array`

`from scipy.linalg import svd`

`# define a matrix`

`A = array([[1, 2], [3, 4], [5, 6]])`

`print(A)`

`# SVD`

`U, s, VT = svd(A)`

This concept is used in the implementation of topic modeling in the upcoming section. We will learn the following 3 topic modeling techniques in this chapter:

*   Latent Semantic Indexing
*   Latent Dirichlet Analysis
*   Non-negative matrix factorization

# [Latent semantic indexing](#toc.xhtml_s115a)

This is one of the basic and simplest methods for topic modeling. This is faster than the other methods as it only does decomposition of the matrices.

We decompose the matrix we have into a document matrix and a topic term matrix. Let us now implement topic modeling through LSI step by step:

![](images/Figure-4.5.jpg)

**Figure 4.5:** Basic flow of Latent Semantic Indexing

The matrix *Ut* here is the document-topic matrix and V here is the term – topic matrix.

**Code**:

Importing necessary libraries and importing the dataset: We need certain special libraries, so we will first import those libraries:

`import numpy as np`

`import pandas as pd`

`import matplotlib.pyplot as plt`

`import seaborn as sns`

`from bs4 import BeautifulSoup`

`import re`

`# from nltk.corpus import stopwords`

`import nltk`

`from nltk import word_tokenize, pos_tag`

`nltk.download('punkt')`

`nltk.download('averaged_perceptron_tagger')`

`nltk.download('wordnet')`

`from sklearn.feature_extraction import text`

`pd.set_option("display.max_colwidth", 200)`

`documents = pd.read_csv("Input/Reviews.csv")`

**Some** **pre-processing:**

`#removing html tags`

`def strip_html_tags(text):`

`soup = BeautifulSoup(text, "html.parser")`

`stripped_text = soup.get_text()`

`stripped_text = re.sub(r'[\r|\n|\r\n]+', '\n', stripped_text)`

`return stripped_text`

`# Expand contractions`

`contractions_dict = {`

`'didn\'t': 'did not',`

`'don\'t': 'do not',`

`"aren\'t": "are not",`

`"you\'ve": "you have",`

`"couldn\'t": "could not",`

`"can't": "cannot",`

`"cant": "cannot",`

`"can't've": "cannot have",`

`"'cause": "because",`

`"could've": "could have",`

`"couldn't": "could not",`

`"couldn't've": "could not have",`

`"didn't": "did not",`

`"didnt": "did not",`

`"doesn't": "does not",`

`"doesnt": "does not",`

`"don't": "do not",`

`"dont" : "do not",`

`"hadn't": "had not",`

`"hadn't've": "had not have",`

`"hasn't": "has not",`

`"haven't": "have not",`

`"he'd": "he had",`

`"he'd've": "he would have",`

`"he'll": "he will",`

`"he's": "he is",`

`"how'd": "how did",`

`"how'd'y": "how do you",`

`"how'll": "how will",`

`"how's": "how is",`

`"i'd": "i had",`

`"i'd've": "i would have",`

`"i'll": "i will",`

`"i'm": "i am",`

`"i've": "i have",`

`"isn't": "is not",`

`"it'll": "it will",`

`"it's": "it is",`

`"let's": "let us",`

`"ma'am": "madam",`

`"mayn't": "may not",`

`"might've": "might have",`

`"mightn't": "might not",`

`"must've": "must have",`

`"mustn't": "must not",`

`"mustn't've": "must not have",`

`"needn't": "need not",`

`"needn't've": "need not have",`

`"oughtn't": "ought not",`

`"oughtn't've": "ought not have",`

`"shan't": "shall not",`

`"sha'n't": "shall not",`

`"shan't've": "shall not have",`

`"she'd": "she had",`

`"she'd've": "she would have",`

`"she'll": "she will",`

`"she's": "she is",`

`"should've": "should have",`

`"shouldn't": "should not",`

`"shouldn't've": "should not have",`

`"that's": "that is",`

`"there's": "there is",`

`"they'd": "they had",`

`"they'd've": "they would have",`

`"they'll": "they will",`

`"they're": "they are",`

`"they've": "they have",`

`"to've": "to have",`

`"wasn't": "was not",`

`"we'd": "we had",`

`"we'd've": "we would have",`

`"we'll": "we will",`

`"we'll've": "we will have",`

`"we're": "we are",`

`"we've": "we have",`

`"weren't": "were not",`

`"what're": "what are",`

`"what's": "what is",`

`"what've": "what have",`

`"when've": "when have",`

`"where'd": "where did",`

`"where's": "where is",`

`"where've": "where have",`

`"who'll": "who will",`

`"who's": "who is",`

`"will've": "will have",`

`"won't": "will not",`

`"won't've": "will not have",`

`"would've": "would have",`

`"wouldn't": "would not",`

`"wouldn't've": "would not have",`

`"y'all": "you all",`

`"you'll": "you will",`

`"you're": "you are",`

`"you've": "you have"`

`}`

`contractions_re = re.compile('(%s)' % '|'.join(contractions_dict.keys()))`

`def expand_contractions(s, contractions_dict=contractions_dict):`

`def replace(match):`

`return contractions_dict[match.group(0)]`

`return contractions_re.sub(replace, s)`

`# Removing unwanted characters`

`import re`

`def remove_unwanted_char(text):`

`text = text.replace('www.', '')`

`text = text.replace('.com', '')`

`text = re.sub('https://','',text)`

`text = re.sub('http://','',text)`

`text = text.replace('{', '')`

`text = text.replace('}', '')`

`text = text.replace('amazon','')`

`text = text.replace('Amazon','')`

`text = text.replace('food','')`

`text = text.replace('Food','')`

`return text`

`# Work with only nouns. Use NLTK to get only nouns in the corpus`

`def nouns(text):`

`is_noun = lambda pos: pos[:2] == 'NN'`

`tokenized = word_tokenize(text)`

`all_nouns = [word for (word, pos) in pos_tag(tokenized)`

`if is_noun(pos)]`

`return ' '.join(all_nouns)`

`documents['Text'] = documents['Text'].apply(strip_html_tags)`

`documents['Text'] = documents['Text'].apply(expand_contractions)`

`documents['Text'] = documents['Text'].apply(remove_unwanted_char)`

`documents['data_nouns'] = pd.DataFrame(documents.Text.apply(nouns))`

`# Further cleaning, removing stopwords, lemmatizing`

`import re`

`temp =[]`

`my_stop_words = text.ENGLISH_STOP_WORDS`

`from nltk.stem import WordNetLemmatizer`

`lemmatizer = WordNetLemmatizer()`

`for sentence in documents['data_nouns']:`

`sentence = sentence.lower()`

`cleaner = re.compile('<.*?>')`

`sentence = re.sub(cleaner, ' ', sentence) # Remove html tags`

`sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)`

`sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # removing`

`punctuations`

`words = [lemmatizer.lemmatize(word) for word in sentence.split()`

`if word not in my_stop_words] # removing stopwords and lemm`

`temp.append(words)`

`final_X = temp`

`sent = []`

`for row in final_X:`

`sequ = ''`

`for word in row:`

`sequ = sequ + ' ' + word`

`sent.append(sequ)`

`final_X = sent`

`documents['cleaned'] = final_X`

`documents.head(2)`

**Output**: Prints the first two records in the data after pre-processing the data obtained.

![](images/Figure-4.6.jpg)

**Figure 4.6:** Printing first two records after pre-processing

Now that we have somewhat clean data, we will find the context of each word present in the data. It can do in various methods; let us look at them one by one.

# [TF-IDF vectorization](#toc.xhtml_s116a)

TF-IDF is simply a measure that evaluates how relevant a word is in a document in a number of documents. Each word in each document has a respective TF and IDF score. Multiplying those scores will give us the weight that particular term/word carries in the entire collection of documents:

`from sklearn.feature_extraction.text import TfidfVectorizer`

`vectorizer = TfidfVectorizer(stop_words='english',`

`max_features= 1000, # keep top 1000 terms`

`max_df = 0.5, smooth_idf=True)`

`X = vectorizer.fit_transform(documents['cleaned'])`

`X.shape # check shape of the document-term matrix`

**Output**: Checking the shape of the TF-IDF vector.

![](images/Figure-4.7.jpg)

**Figure 4.7:** Shape of TF-IDF vector

We have seen how the TF- IDF vector works; let us now see how to build an SVD model.

# [Building an SVD model](#toc.xhtml_s117a)

Recall, Normal SVDs are those that produce decomposition of a matrix A of dimension nxn into U, S, and V all of which with n columns but the truncated SVD decomposes them into matrices with a number of columns as specified by the user. This is also a method of dimensionality reduction like PCA:

`from sklearn.decomposition import TruncatedSVD`

`# SVD represent documents and terms in vectors`

`svd_model = TruncatedSVD(n_components=5, algorithm='randomized', n_iter=100, random_state=122)`

`svd_model.fit(X)`

`len(svd_model.components_)`

**Output:**

![](images/Figure-4.8.jpg)

**Figure 4.8:** Components of SVD model

Reading more about SVD and understanding the parameters:

![](images/Figure-4.9.jpg)

**Figure 4.9:** Explanation for each parameter and components present in the SVD model

# [Looking at the topics and the words contributing to the topic](#toc.xhtml_s118a)

Traversing through the SVD model and printing the statements:

`terms = vectorizer.get_feature_names()`

`for i, comp in enumerate(svd_model.components_):`

`terms_comp = zip(terms, comp)`

`sorted_terms = sorted(terms_comp, key= lambda x:x[1],`

`reverse=True)[:7]`

`print(" ")`

`print("Topic "+str(i)+": ")`

`for t in sorted_terms:`

`print(t[0],end = " ")`

**Output**:

![](images/Figure-4.10.jpg)

**Figure 4.10:** Printing few sample statements from the SVD model

We have extracted a few sample sentences using SVD; let us now try use some other method.

# [Advantages and disadvantages of LSI](#toc.xhtml_s119a)

The easiest method for finding the similarity among the documents would be to simply cluster them. But the main disadvantage here would be in matching the words with multiple meanings and multiple words that would have the same meaning. LSI overcomes this disadvantage as it makes use of the latent semantic space to match the terms with the help of SVD.

But the main disadvantage of using LSI here is that LSI lacks the proper probabilistic base. These probabilistic models are used extensively to identify the hidden structure from the large data.

# [Latent Dirichlet Allocation](#toc.xhtml_s120a)

# [Introduction](#toc.xhtml_s121a)

LDA was the first full probabilistic model for text clustering and topic modeling. The one thing that is common between the LSI and LDA is the bag-of-words assumption, that is, the order of the words is not taken into consideration (read the documentation for further information **[http://www.jmlr.org/papers/volume3/blei03a/blei03a.pdf](http://www.jmlr.org/papers/volume3/blei03a/blei03a.pdf))**.

# [Working](#toc.xhtml_s122a)

Here, the LDA first imagines the topics are generated already; it then uses the topic itself to identify the words that best describe the topic.

*   We will first pick a topic. For example say **`sports`** (as per the multinomial distribution of the document).
*   Now, we will use this topic and generate words. For example, if we have the topic **`sports`**, we might have the document with 20% about football, 40% about players, 10% about bats, and so on.

We will understand this better with the help of an amazing explanation given by Christine Doig available in **[http://chdoig.github.io/pygotham-topic-modeling/#/3/2](http://chdoig.github.io/pygotham-topic-modeling/#/3/2)**, borrowing some excellent pictorial representations from this presentation:

![](images/Figure-4.11.jpg)

**Figure 4.11:** Schematic Representation of LDA

This shows how the document cells are connected and the topics are connected with the document and the terms. As seen in this image, we assume we have *M* documents and *N* no. of words, where the number of topics we want to generate is *K*.

![](images/Figure-4.12.jpg)

**Figure 4.12:** Visual representation of LDA

Now we have a basic understanding of how LDA works. Let us now quickly look at how to implement this in Python.

**Code**:

`!pip install wordcloud`

`import pandas as pd`

`from sklearn.feature_extraction.text import CountVectorizer`

`from sklearn.feature_extraction import text`

`from sklearn.decomposition import LatentDirichletAllocation`

`import numpy as np`

`import pickle`

`import warnings`

`warnings.filterwarnings("ignore", category=DeprecationWarning)`

`warnings.filterwarnings('ignore')`

`import matplotlib.pyplot as plt`

`%matplotlib inline`

`from bs4 import BeautifulSoup`

`import re`

`import nltk`

`# from nltk.corpus import stopwords`

`from nltk import word_tokenize, pos_tag`

`# from nltk.stem import PorterStemmer`

`nltk.download('averaged_perceptron_tagger')`

`nltk.download('wordnet')`

# [About the data](#toc.xhtml_s123a)

The data we will use here is the Amazon review data, which contains more than 34,000 reviews for products from Amazon. This is a sample of the full data set and the full data set can be available through **Datafiniti**.

Let us first read the input csv file -

`df_orig = pd.read_csv("Input/Reviews.csv")`

# [Some pre-processing](#toc.xhtml_s124a)

Since we have gone through pre-processing already, let’s write all our functions in a file called **`preprocess.py`** and call it whenever necessary:

`from preprocess import strip_html_tags, expand_contractions, remove_unwanted_char,`

`remove_unwanted_char,`

`nouns, display_topics, showdocs,`

`get_top_n_words, get_top_n2_words`

`# Check how many rows have missing values for consumer_complaint_`

`# narrative column`

`df_orig.Text.isnull().values.sum()`

**Output**:

**`0`**

`# extract only the relevant column for this project`

`df_orig = df_orig.loc[:,['Text']]`

`# Exclude all rows with null`

`df_orig.dropna(inplace=True)`

`# removing HTML tags from data`

`df_orig['Text'] = df_orig['Text'].apply(strip_html_tags)`

`# Expand contractions`

`df_orig['Text'] = df_orig['Text'].apply(expand_contractions)`

`# Create a doc id for merging the results back to the original file`

`df_orig.insert(0, 'Doc_Id', range(0, 0 + len(df_orig)))`

`df_orig.head()`

`df = df_orig.loc[:,['Text','Doc_Id']]`

`# Get the word count for each document`

`df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))`

`# Get the word count for each document`

`df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))`

`# Summary statistics`

`df.word_count.describe()`

**Output**:

![](images/Figure-4.13.jpg)

**Figure 4.13:** Extracting review data and separating each word and displaying the summary statistics

After extracting the review data, we have performed some basic pre-processing after which we have separated each word as a single entity:

`# just to get a sizable data to work with in this tutorial`

`df1= df[(df['word_count']>=191)&(df['word_count']<=255)]`

`# Removing unwanted characters`

`df1['Text'] = df1['Text'].apply(remove_unwanted_char)`

`# Top 20 most frequent words`

`freq = pd.Series(' '.join(df1['Text']).split()).value_counts()[:20]`

`# Work with only nouns. Use NLTK to get only nouns in the corpus`

`df1['data_nouns'] = pd.DataFrame(df1.Text.apply(nouns))`

`# Further cleaning, removing stopwords, lemmatizing`

`import re`

`temp =[]`

`my_stop_words = text.ENGLISH_STOP_WORDS`

`from nltk.stem import WordNetLemmatizer`

`lemmatizer = WordNetLemmatizer()`

`for sentence in df1['data_nouns']:`

`sentence = sentence.lower()`

`cleaner = re.compile('<.*?>')`

`sentence = re.sub(cleaner, ' ', sentence) # Remove html tags`

`sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)`

`sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # removing punctuations`

`words = [lemmatizer.lemmatize(word) for word in sentence.split()`

`if word not in my_stop_words]`

`# removing stopwords and lemm`

`temp.append(words)`

`final_X = temp`

`sent = []`

`for row in final_X:`

`sequ = ''`

`for word in row:`

`sequ = sequ + ' ' + word`

`sent.append(sequ)`

`final_X = sent`

`# remove unwanted characters, numbers and symbols`

`df1['cleaned'] = final_X`

`df1.head(2)`

**Output**: After we have obtained the raw text, with the help of **`re`** expressions, lemmatizer, we are able to obtain clean data along with nouns from the text extracted in a separate column:

![](images/Figure-4.14.jpg)

**Figure 4.14:** Displaying raw test, along with the word count, nouns, and clean text

In the previous segment, we have seen how to extract meaningful text, nouns, etc. from raw input data using `re` (regular expression), lemmatizer. Further, we will inspect other possible work that can be carried out with this clean data.

# [Looking at the top 20 frequently used words](#toc.xhtml_s125a)

In the previous step we have created a converted our raw text into dataframe with information like word_count, preprocessed text, ext. Now, let us do some Exploratory Data Analysis with our data:

`# let us see the top 20 words after cleaning`

`freq_NN = pd.Series`

`(' '.join(df1['cleaned']).split()).value_counts()[:20]`

`freq_NN`

**Output**: We will view the top 20 words that are frequently used from our data:

![](images/Figure-4.15.jpg)

**Figure 4.15:** Displaying the top 20 frequently used words in our data

In the previous topic, we extracted clean text, nouns, and count of words from each document (review). In the later segments, let us try to apply some other methods.

# [Some EDA](#toc.xhtml_s126a)

How good will it be if we cannot visualize what we have done? So, let's explore with our data:

`#wordcloud`

`from wordcloud import WordCloud`

`wordcloud = WordCloud(width = 800, height=500, random_state=21,`

`max_font_size = 110).generate(str(df1['cleaned']))`

`plt.figure(1,figsize=(13, 10))`

`fig = plt.figure(1)`

`plt.imshow(wordcloud, interpolation="bilinear")`

`plt.axis('off')`

`plt.show( )`

`fig.savefig('wordcloud')`

**Output**: We will try to plot all the words present in our data. Depending on the frequency of its occurrence, the size of the words differs widely.

![](images/Figure-4.16.jpg)

**Figure 4.16:** Visualizing the words present in our data.

Now that we have an idea after visually seeing our frequently used words, let us plot and see them in terms of numbers.

# [Generating Bi-grams (BoW)](#toc.xhtml_s127a)

To increase the efficiency of our model, let us convert the text into bi-gram words and see the pattern in the words that are commonly utilized:

`#Use CountVectorizer to get bigrams to visualize`

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(max_df = 0.95, min_df = 2, stop_words= 'english',`

`max_features=10000, ngram_range=(1,3))`

`X = cv.fit_transform(df1['cleaned'])`

Convert most frequently occurring words to the dataframe for visuals:

`top_words = get_top_n_words(df1['cleaned'], n=20)`

`top_df = pd.DataFrame(top_words)`

`top_df.columns = ['Word', 'Freq ']`

`# barplot of most freq words`

`import seaborn as sns`

`sns.set(rc={'figure.figsize':(13,6)})`

`g = sns.barplot(x='Word', y='Freq', data=top_df)`

`g.set_xticklabels(g.get_xticklabels(), rotation=45)`

`fig = g.get_figure()`

`fig.savefig("sns_output.png")`

**Output**: Using the bag of words technique, we will try to plot the frequent words with the help of the **`seaborn`** package:

![](images/Figure-4.17.jpg)

**Figure 4.17:** Bar Plot of most frequent words used in our document

Next, let's look at the top co-occurring words present in our document, otherwise termed as Bi-Gram words. Convert most frequently co-occurring words to the dataframe for visuals:

`# Most frequently Co-occurring words`

`# Convert most freq words to dataframe for visuals`

`top2_words = get_top_n2_words(df1['data_nouns'], n=20)`

`top2_df = pd.DataFrame(top2_words)`

`top2_df.columns = ['Bi-gram', 'Freq']`

`# for bigram wordcloud`

`top100_words = get_top_n2_words(df1['data_nouns'], n=100)`

`top100_df = pd.DataFrame(top100_words)`

`top100_df.columns = ['Bi-gram', 'Freq']`

`print(top2_df)`

`# barplot of most freq words`

`import seaborn as sns`

`sns.set(rc={'figure.figsize':(13,6)})`

`h = sns.barplot(x='Bi-gram', y='Freq', data=top2_df)`

`h.set_xticklabels(h.get_xticklabels(), rotation=45)`

`fig = h.get_figure()`

`fig.savefig("sns_output_bigrams.png")`

**Output**: Listing out the top 20 Bi-gram occurring words in our document:

![](images/Figure-4.18.jpg)

**Figure 4.18:** Printing the top Bi-Gram words present along with it count

In the previous step we have seen the top 20 bi-gram words as a tabulation. Now, let us visualize the same in a histogram plot.

![](images/Figure-4.19.jpg)

**Figure 4.19:** Visualizing the previous table in the bar plot

We can see how few Bi-Gram words have occurred very frequently apart from others. Does this mean something?! Let us explore further and find out. Replacing the space between two words by '**`_`**' and visualizing the same:

`top100_df['Bi_gram'] = top100_df['Bi-gram'].str.replace(' ','_')`

`from wordcloud import WordCloud`

`wordcloud = WordCloud(width=800, height=500, random_state=21, max_font_size=110).generate(str (top100_df['Bi_gram']))`

`plt.figure(1,figsize=(13, 10))`

`fig=plt.figure(1)`

`plt.imshow(wordcloud, interpolation="bilinear")`

`plt.axis('off')`

`plt.show()`

`fig.savefig('wordcloud_bigram')`

**Output**: Instead of just viewing it in the table format, why not visually see.

![](images/Figure-4.20.jpg)

**Figure 4.20:** Visually seeing

Getting the feature names from Count Vectorizer:

`no_features = 10000`

`cv_feature_names = cv.get_feature_names()`

`print('Vocabulary has %d distinct terms' % len(cv_feature_names))`

**Output**:

**`Vocabulary has 10000 distinct terms`**

# [LDA model fitting](#toc.xhtml_s128a)

Our next step is to fit our sample data to LDA model. In the parameters we will mention the number of components. You can always explore more parameter present in the LatentDirichletAllocation() function:

`no_topics = 5`

`from sklearn.decomposition import LatentDirichletAllocation`

`LDA = LatentDirichletAllocation(n_components=5, random_state=42).fit(X)`

`def display_topics(model, feature_names, no_top_words):`

`col1 = 'topic'`

`col2 = 'top_ten_words'`

`dct = {col1: [], col2: []}`

`for topic_idx, topic in enumerate(model.components_):`

`dct[col1].append(str(topic_idx))`

`dct[col2].append(" ".join([feature_names[i]`

`for i in topic.argsort() [:-no_top_words - 1:-1]]))`

`return pd.DataFrame.from_dict(dct)`

Top 10 words per topic:

`no_top_words = 10`

`topic_word = display_topics(LDA, cv_feature_names, no_top_words)`

`topic_word`

**Output**:

![](images/Figure-4.21.jpg)

**Figure 4.21:** Creating a dataframe based on the LDA technique and seeing its first few data

Theme per every topic:

`no_top_words = 1`

`topic_word_3 = display_topics(LDA, cv_feature_names, no_top_words)`

`topic_word_3['Theme'] = topic_word_3.top_ten_words.str.title()`

`topic_word_4 = topic_word_3.loc[:,['topic', 'Theme']]`

`topic_word_4`

**Output**:

![](images/Figure-4.22.jpg)

**Figure 4.22:** Encoding the topics on theme taken

`# Merge the theme with the top_ten`

`topic_word = pd.merge(topic_word_4, topic_word, on ='topic')`

`topic_word`

**Output**:

![](images/Figure-4.23.jpg)

**Figure 4.23:** Merging the clean data based on encoding from previous step

To have a better view of our data, let’s transform the data into its components and put it into a data frame:

`lda_W = LDA.transform(X)`

`lda_H = LDA.components_`

`df2 = pd.DataFrame({'topic': lda_W.argmax(axis=1),`

`'Doc_Id': df1['Doc_Id'],`

`'Text': df1['Text']},`

`columns = ['topic', 'Doc_Id', 'Text'])`

`numbers = tuple(list(range(0, no_topics)))`

`final = showdocs(df2, numbers)`

`final.head(10)`

**Output**:

![](images/Figure-4.24.jpg)

**Figure 4.24:** Creating a separate document_id for each text

Visualizing the text with topics and theme:

`topic_word['topic']=pd.to_numeric(topic_word['topic'])`

`topic_body_2 =pd.merge(topic_word, final,on='topic')`

`topic_body_3 = pd.merge(topic_body_2, df_orig, on='Doc_Id')`

`topic_body_3.head(2)`

**Output**:

![](images/Figure-4.25.jpg)

**Figure 4.25:** Creating a new column which displays the top words used in each text

Next, we will try to visualize this theme using a package available and see what the words that have been repeated frequently are.

# [LDA using Gensim and its visualization](#toc.xhtml_s129a)

As we have understood the concepts of LDA and saw how it works from the **`sklearn`** library, let us now do its implementation with the help of the Gensim library:

**Code:**

Importing necessary libraries:

`!pip install wordcloud`

`import pandas as pd`

`from sklearn.feature_extraction.text import CountVectorizer`

`from sklearn.feature_extraction import text`

`import sys`

`# !{sys.executable} -m spacy download en`

`import re, numpy as np, pandas as pd`

`from pprint import pprint`

`# Gensim`

`import gensim, spacy, logging, warnings`

`import gensim.corpora as corpora`

`from gensim.utils import lemmatize, simple_preprocess`

`from gensim.models import CoherenceModel`

`nltk.download('stopwords')`

`# NLTK Stop words`

`from nltk.corpus import stopwords`

`import numpy as np`

`import pickle`

`import warnings`

`warnings.filterwarnings("ignore", category=DeprecationWarning)`

`warnings.filterwarnings('ignore')`

`import matplotlib.pyplot as plt`

`%matplotlib inline`

`from bs4 import BeautifulSoup`

`import re`

`import nltk`

`from nltk import word_tokenize, pos_tag`

`nltk.download('averaged_perceptron_tagger')`

`nltk.download('wordnet')`

`from preprocess import strip_html_tags, expand_contractions,`

`remove_unwanted_char, remove_unwanted_char, nouns`

# [Importing the data](#toc.xhtml_s130a)

It is the same data we saw in the previous example:

`df_orig = pd.read_csv("Input/Reviews.csv")`

# [Some pre-processing](#toc.xhtml_s131a)

Let us first start with looking at how many missing values are present in our data:

`# Check how many rows have missing values for consumer_complaint_`

`# narrative column`

`df_orig.Text.isnull().values.sum()`

Let’s perform some pre-processing like dropping null values, applying our pre–processing functions:

**Output**:

**`0`**

`# extract only the relevant column for this project`

`df_orig = df_orig.loc[:,['Text']]`

`# Exclude all rows with null`

`df_orig.dropna(inplace=True)`

`# removing HTML tags from data`

`df_orig['Text'] = df_orig['Text'].apply(strip_html_tags)`

`# Expand contractions`

`df_orig['Text'] = df_orig['Text'].apply(expand_contractions)`

`# Create a doc id for merging the results back to the original file`

`df_orig.insert(0, 'Doc_Id', range(0, 0 + len(df_orig)))`

`df_orig.head()`

`df = df_orig.loc[:,['Text','Doc_Id']]`

`# Get the word count for each document`

`df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))`

`# Get the word count for each document`

`df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))`

`# Summary statistics`

`df.word_count.describe()`

**Output**:

![](images/Figure-4.26.jpg)

**Figure 4.26:** checking the summary statistics of our word_count

To simplify the size of data we are working on, let us reduce and apply some basic pre-processing to the data:

`# just to get a sizable data to work with in this tutorial`

`df1= df[(df['word_count']>=191)&(df['word_count']<=255)]`

`# Removing unwanted characters`

`import re`

`df1['Text'] = df1['Text'].apply(remove_unwanted_char)`

`# Top 20 most frequent words`

`freq = pd.Series(' '.join(df1['Text']).split()).value_counts()[:20]`

`# Work with only nouns. Use NLTK to get only nouns in the corpus`

`df1['data_nouns'] = pd.DataFrame(df1.Text.apply(nouns))`

`# Further cleaning, removing stopwords, lemmatizing`

`import re`

`temp =[]`

`my_stop_words = text.ENGLISH_STOP_WORDS`

`from nltk.stem import WordNetLemmatizer`

`lemmatizer = WordNetLemmatizer()`

`for sentence in df1['data_nouns']:`

`sentence = sentence.lower()`

`cleaner = re.compile('<.*?>')`

`sentence = re.sub(cleaner, ' ', sentence) # Remove html tags`

`sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)`

`sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # removing`

`punctuations`

`words = [lemmatizer.lemmatize(word) for word in sentence.split()`

`if word not in my_stop_words] # removing stopwords and lemm`

`temp.append(words)`

`data_words = temp`

In the preceding function, we can clean our text from special characters, remove stop words, etc. using the **`re`** regular expression.

# [Extending stop words and building ngram models](#toc.xhtml_s132a)

In the previous segment, we used the default stop words available from the package. Now, let’s add some more words to the list and then build an n-gram model:

`stop_words = stopwords.words('english')`

`stop_words.extend(['from', 'subject', 're', 'edu', 'use', 'not',`

`'would', 'say', 'could', '_', 'be', 'know', 'good',`

`'go', 'get', 'do', 'done', 'try', 'many', 'some',`

`'nice', 'thank', 'think', 'see', 'rather', 'easy',`

`'easily', 'lot', 'lack', 'make', 'want', 'seem',`

`'run', 'need', 'even', 'right', 'line', 'even',`

`'also', 'may', 'take', 'come'])`

`%matplotlib inline`

`warnings.filterwarnings("ignore",category=DeprecationWarning)`

`logging.basicConfig(format='%(asctime)s : %(levelname)s : %(message)s',`

`level=logging.ERROR)`

`# Build the bigram and trigram models`

`bigram = gensim.models.Phrases(data_words, min_count=5, threshold=100)`

`# higher threshold fewer phrases.`

`trigram = gensim.models.Phrases(bigram[data_words], threshold=100)`

`bigram_mod = gensim.models.phrases.Phraser(bigram)`

`trigram_mod = gensim.models.phrases.Phraser(trigram)`

`def process_words(texts, stop_words=stop_words,`

`allowed_postags=['NOUN', 'ADJ', 'VERB', 'ADV']):`

`"""Remove Stopwords, Form Bigrams, Trigrams and Lemmatization"""`

`texts = [[word for word in simple_preprocess(str(doc))`

`if word not in stop_words] for doc in texts]`

`texts = [bigram_mod[doc] for doc in texts]`

`texts = [trigram_mod[bigram_mod[doc]] for doc in texts]`

`texts_out = []`

`nlp = spacy.load('en', disable=['parser', 'ner'])`

`for sent in texts:`

`doc = nlp(" ".join(sent))`

`texts_out.append([token.lemma_ for token in doc if token.pos_ in`

`allowed_postags])`

`# remove stopwords once more after lemmatization`

`texts_out = [[word for word in simple_preprocess(str(doc))`

`if word not in stop_words]`

`for doc in texts_out]`

`return texts_out`

`data_ready = process_words(data_words) # processed Text Data!`

In the preceding code we have extended our stop words list and build a bi-gram and tri-gram model.

# [Creating term document frequency and the LDA model](#toc.xhtml_s133a)

To get an idea about the words that occur frequently in our document, let us create a Term-Document Frequency:

`# Create Dictionary`

`id2word = corpora.Dictionary(data_ready)`

`# Create Corpus: Term Document Frequency`

`corpus = [id2word.doc2bow(text) for text in data_ready]`

`# Build LDA model`

`lda_model = gensim.models.ldamodel.LdaModel(corpus=corpus, id2word=id2word,`

`num_topics=5,`

`random_state=100,`

`update_every=1,`

`chunksize=10,`

`passes=10,`

`alpha='symmetric',`

`iterations=100,`

`per_word_topics=True)`

`print(lda_model.print_topics())`

After applying BoW to our document, we have built our LDA model based on that in the preceding code.

# [Dominant topic identification](#toc.xhtml_s134a)

Let us now identify the main topic in each document and try to get the percentage contribution and keywords for each document with the text at the end of it:

`# Display setting to show more characters in column`

`pd.options.display.max_colwidth = 100`

`sent_topics_sorteddf_mallet = pd.DataFrame()`

`sent_topics_outdf_grpd = df_topic_sents_keywords.groupby(`

`'Dominant_Topic')`

`for i, grp in sent_topics_outdf_grpd:`

`sent_topics_sorteddf_mallet = pd.concat(`

`[sent_topics_sorteddf_mallet, grp.sort_values(`

`['Perc_Contribution'], ascending=False).head(1)],`

`axis=0)`

`# Reset Index`

`sent_topics_sorteddf_mallet.reset_index(drop=True, inplace=True)`

`# Format`

`sent_topics_sorteddf_mallet.columns = ['Topic_Num',`

`"Topic_Perc_Contrib", "Keywords", "Representative Text"]`

`# Show`

`sent_topics_sorteddf_mallet.head(2)`

**Output**:

![](images/Figure-4.27.jpg)

**Figure 4.27:** Having a view at the first two rows of our data

`# Display setting to show more characters in column`

`pd.options.display.max_colwidth = 100`

`sent_topics_sorteddf_mallet = pd.DataFrame()`

`sent_topics_outdf_grpd = df_topic_sents_keywords.groupby`

`('Dominant_Topic')`

`for i, grp in sent_topics_outdf_grpd:`

`sent_topics_sorteddf_mallet = pd.concat(`

`[sent_topics_sorteddf_mallet, grp.sort_values(['Perc_Contribution'], ascending=False).head(1)], axis=0)`

`# Reset Index`

`sent_topics_sorteddf_mallet.reset_index(drop=True, inplace=True)`

`# Format`

`sent_topics_sorteddf_mallet.columns = ['Topic_Num',`

`"Topic_Perc_Contrib", "Keywords",`

`"Representative Text"]`

`# Show`

`sent_topics_sorteddf_mallet.head(2)`

**Output**: We have slightly altered our dataframe to have a slightly deeper view into our data.

![](images/Figure-4.28.jpg)

**Figure 4.28:** Displaying first two rows including keywords and text

# [PyLDAvis](#toc.xhtml_s135a)

This is a library in Python which is used for effective visualization of topic models in Python as web-based visualization. The visualization is completely interactive!

Installation:

**`!pip install pyLDAvis`**

**Visualization**

Importing necessary libraries for visualization and loading the model:

`import pyLDAvis.gensim`

`pyLDAvis.enable_notebook()`

`vis = pyLDAvis.gensim.prepare(lda_model, corpus,`

`dictionary=lda_model.id2word)`

`vis`

**Output**: For each topic, let us see the top 30 most relevant terms:

![](images/Figure-4.29.jpg)

**Figure 4.29:** Bar plot displaying a particular term frequency w.r.t individual document as well overall document

Apart from the term frequency, we have also plotted the distance between topics:

![](images/Figure-4.30.jpg)

**Figure 4.30:** Let us have a glimpse of the frequent words used in the entire text

We urge you guys to play with this and explore the rest.

# [Disadvantages of LDA](#toc.xhtml_s136a)

In LDA, the number of topics must be known well before and the topics that we assign well ahead of time are static and cannot evolve. Here, the sentence structure is not preserved (Bag Of Words assumption).

# [Non-Negative Matrix Factorization (NMF)](#toc.xhtml_s137a)

The last technique we will implement is the **Non-Negative Matrix Factorization** (**NMF**). It is just like LDA where the decomposition happens. Suppose we have a non-negative matrix *V*, we decompose it into two non-negative matrix factors *W* and *H*. This is used in case of multivariate data. Mathematically:

*V = WH*

Where if we multiply *W* and *H,* we could reconstruct *V* approximately. To obtain this approximation, we make use of the L2 Normal form or Euclidean distance:

![](images/c04eq-3.jpg)

This can be rewritten as:

![](images/c04eq-4.jpg)

This implementation is available in **`scikitlearn`**.

**Code**:

# [Importing necessary libraries](#toc.xhtml_s138a)

Importing necessary libraries and doing some basic pre-processing on our text data after reading the data:

`import pandas as pd`

`from sklearn.feature_extraction.text import TfidfVectorizer`

`from sklearn.feature_extraction import text`

`from sklearn.decomposition import NMF`

`import numpy as np`

`import pickle`

`import warnings`

`warnings.filterwarnings("ignore", category=DeprecationWarning)`

`warnings.filterwarnings('ignore')`

`import matplotlib.pyplot as plt`

`%matplotlib inline`

`import nltk`

`nltk.download('punkt')`

`from bs4 import BeautifulSoup`

`import re`

`# from nltk.corpus import stopwords`

`from nltk import word_tokenize, pos_tag`

`# from nltk.stem import PorterStemmer`

`#nltk.download('averaged_perceptron_tagger')`

`#nltk.download('wordnet')`

`from preprocess import strip_html_tags, expand_contractions, remove_unwanted_char, remove_unwanted_`

`char, nouns, display_topics, showdocs, get_top_n_words,`

`get_top_n2_words, rank_terms`

Import the dataset:

`df_orig = pd.read_csv("Input/Reviews.csv")`

# [Some pre-processing](#toc.xhtml_s139a)

Checking the number of null values in the data:

`# Check how many rows have missing values for consumer_complaint_`

`# narrative column`

`df_orig.Text.isnull().values.sum()`

**Output**:

**`0`**

Retaining only those columns that are needed for us and performing a little pre-processing:

`# extract only the relevant column for this project`

`df_orig = df_orig.loc[:,['Text']]`

`# Exclude all rows with null`

`df_orig.dropna(inplace=True)`

`# removing HTML tags from data`

`df_orig['Text'] = df_orig['Text'].apply(strip_html_tags)`

`# Expand contractions`

`contractions_re = re.compile('(%s)' % '|'.join(`

`contractions_dict.keys()))`

`def expand_contractions(s, contractions_dict=contractions_dict):`

`def replace(match):`

`return contractions_dict[match.group(0)]`

`return contractions_re.sub(replace, s)`

`df_orig['Text'] = df_orig['Text'].apply(expand_contractions)`

`# Create a doc id for merging the results back to the original file`

`df_orig.insert(0, 'Doc_Id', range(0, 0 + len(df_orig)))`

`df_orig.head()`

`df = df_orig.loc[:,['Text','Doc_Id']]`

`# Get the word count for each document`

`df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))`

`# Get the word count for each document`

`df['word_count'] = df['Text'].apply(lambda x: len(str(x).split(" ")))`

`# Summary statistics`

`df.word_count.describe()`

**Output**: We are trying to find the overall count of words in the text:

![](images/Figure-4.31.jpg)

**Figure 4.31:** Descriptive statistics of count of words

`# just to get a sizable data to work with in this tutorial`

`df1= df[(df['word_count']>=191)&(df['word_count']<=255)]`

`# Removing unwanted characters`

`df1['Text'] = df1['Text'].apply(remove_unwanted_char)`

`# Top 20 most frequent words`

`freq = pd.Series(' '.join(df1['Text']).split()).value_counts()[:20]`

`# Work with only nouns. Use NLTK to get only nouns in the corpus`

`def nouns(text):`

`is_noun = lambda pos: pos[:2] == 'NN'`

`tokenized = word_tokenize(text)`

`all_nouns = [word for (word, pos) in pos_tag(tokenized)`

`if is_noun(pos)]`

`return ' '.join(all_nouns)`

`df1['data_nouns'] = pd.DataFrame(df1.Text.apply(nouns))`

`# Further cleaning, removing stopwords, lemmatizing`

`import re`

`temp =[]`

`my_stop_words = text.ENGLISH_STOP_WORDS`

`from nltk.stem import WordNetLemmatizer`

`lemmatizer = WordNetLemmatizer()`

`for sentence in df1['data_nouns']:`

`sentence = sentence.lower()`

`cleaner = re.compile('<.*?>')`

`sentence = re.sub(cleaner, ' ', sentence) # Remove html tags`

`sentence = re.sub(r'[?|!|\'|"|#]',r'',sentence)`

`sentence = re.sub(r'[.|,|)|(|\|/]',r' ',sentence) # removing`

`punctuations`

`words = [lemmatizer.lemmatize(word) for word in sentence.split()`

`if word not in my_stop_words]`

`# removing stopwords and lemm`

`temp.append(words)`

`final_X = temp`

`sent = []`

`for row in final_X:`

`sequ = ''`

`for word in row:`

`sequ = sequ + ' ' + word`

`sent.append(sequ)`

`final_X = sent`

`# remove unwanted characters, numbers and symbols`

`df1['cleaned'] = final_X`

`df1.head(2)`

**Output**: Corresponding to each document, let us view its **`word_count`**, clean data, and the actual data.

![](images/Figure-4.32.jpg)

**Figure 4.32:** Displaying the raw content, word_count, nouns and the clean data we obtain after pre-processing

# [Looking at the top 20 frequently used words](#toc.xhtml_s140a)

Putting our processed data in a data frame and looking at the counts:

`# let us see the top 20 again after cleaning`

`freq_NN = pd.Series(' '.join(df1['cleaned']).split()).`

`value_counts()[:20]`

`freq_NN`

**Output**: Let us briefly glance at the top 20 frequently used words in the data.

![](images/Figure-4.33.jpg)

**Figure 4.33:** Displaying first 30 frequently used words along with its count

# [Some EDA](#toc.xhtml_s141a)

Let us plot our finding from previous step and visualize them:

`#wordcloud`

`from wordcloud import WordCloud`

`wordcloud = WordCloud(width=800, height=500, random_state=21,`

`max_font_size=110).generate(str(df1['cleaned']))`

`plt.figure(1,figsize=(13, 10))`

`fig=plt.figure(1)`

`plt.imshow(wordcloud, interpolation="bilinear")`

`plt.axis('off')`

`plt.show( )`

`fig.savefig('wordcloud')`

**Output**: We will try to visualize the preceding code in a plot.

![](images/Figure-4.34.jpg)

**Figure 4.34:** Visualizing frequently used words with the help of WordCloud

# [Generating Bi-grams (BoW)](#toc.xhtml_s142a)

In the previous segment, we have seen the most frequent single words; extending that let us now try to find bi-gram words with the help of BoW:

`#Use CountVectorizer to get bigrams to visualize`

`from sklearn.feature_extraction.text import CountVectorizer`

`cv = CountVectorizer(max_df = 0.95, min_df = 2, stop_words= 'english',`

`max_features=10000, ngram_range=(1,3))`

`X = cv.fit_transform(df1['cleaned'])`

Convert the most frequently occurring words to a dataframe for visuals:

`top_words = get_top_n_words(df1['cleaned'], n=20)`

`top_df = pd.DataFrame(top_words)`

`top_df.columns = ['Word', 'Freq ']`

`# barplot of most freq words`

`import seaborn as sns`

`sns.set(rc={'figure.figsize':(13,6)})`

`g = sns.barplot(x='Word', y='Freq', data=top_df)`

`g.set_xticklabels(g.get_xticklabels(), rotation=45)`

`fig = g.get_figure()`

`fig.savefig("sns_output.png")`

**Output**: Let us take a statistical look at the frequently used words:

![](images/Figure-4.35.jpg)

**Figure 4.35:** Bar plot representation of frequent words in the data

Convert the most frequently co-occurring words to a dataframe for visuals:

`# Most frequently Co-occurring words`

`# Convert most freq words to dataframe for visuals`

`top2_words = get_top_n2_words(df1['data_nouns'], n=20)`

`top2_df = pd.DataFrame(top2_words)`

`top2_df.columns = ['Bi-gram', 'Freq']`

`# for bigram wordcloud`

`top100_words = get_top_n2_words(df1['data_nouns'], n=100)`

`top100_df = pd.DataFrame(top100_words)`

`top100_df.columns = ['Bi-gram', 'Freq']`

`print(top2_df)`

`# barplot of most freq words`

`import seaborn as sns`

`sns.set(rc={'figure.figsize':(13,6)})`

`h = sns.barplot(x='Bi-gram', y='Freq', data=top2_df)`

`h.set_xticklabels(h.get_xticklabels(), rotation=45)`

`fig = h.get_figure()`

`fig.savefig("sns_output_bigrams.png")`

**Output**: Frequently occurring Bi-gram words in our data:

![](images/Figure-4.36.jpg)

**Figure 4.36:** Displaying most frequent bi-gram words along with their count

What if we can visualize the same with the help of a plot?

![](images/Figure-4.37.jpg)

**Figure 4.37:** Bar plot of frequently used bi-gram words along with count

Replacing the space between two words by '**`_`**' and visualizing the same:

`top100_df['Bi_gram'] = top100_df['Bi-gram'].str.replace(' ','_')`

`from wordcloud import WordCloud`

`wordcloud = WordCloud(width=800, height=500, random_state=21,`

`max_font_size=110).generate(str(top100_df['Bi_gram']))`

`plt.figure(1,figsize=(13, 10))`

`fig=plt.figure(1)`

`plt.imshow(wordcloud, interpolation="bilinear")`

`plt.axis('off')`

`plt.show()`

`fig.savefig('wordcloud_bigram')`

**Output**: Visualizing bi-gram words with the help of WordCloud.

![](images/Figure-4.38.jpg)

**Figure 4.38:** Visual representation of bi-gram words

# [Building TF-IDF vectorizer](#toc.xhtml_s143a)

Let us build TF-IDF matrix with the sample data that we are working on:

`no_features = 10000`

`tfidf_vectorizer = TfidfVectorizer(max_df = 0.95, min_df = 2,`

`stop_words= 'english',`

`max_features=no_features,`

`ngram_range=(1,1),`

`analyzer='word')`

`tfidf = tfidf_vectorizer.fit_transform(df1['cleaned'])`

`# get the feature names`

`tfidf_feature_names = tfidf_vectorizer.get_feature_names()`

`print('Vocabulary has %d distinct terms' % len(tfidf_feature_names))`

**Output**:

**`Vocabulary has 10000 distinct terms`**

# [Visualizing ranks with the TF-IDF weights](#toc.xhtml_s144a)

In the previous step, we have calculated the TD-IDF, but we are yet to visualize them. Let us do that now:

`#Ranking all the terms as per the TF-IDF weights`

`ranking = rank_terms(tfidf, tfidf_feature_names)`

`for i, pair in enumerate( ranking[0:20] ):`

`print( "%02d. %s (%.0f)" % ( i+1, pair[0], pair[1] ) )`

**Output**: Ranking the most occurring words through the TF-IDF technique:

![](images/Figure-4.39.jpg)

**Figure 3.39:** Displaying most occurred words along with its count

# [NMF modelling](#toc.xhtml_s145a)

Let us use our sample data to prepare NMF model and see the top ten words in each of the individual document:

`no_topics = 5`

`nmf=NMF(n_components = no_topics, random_state =1, alpha=0.1,`

`l1_ratio = 0.5, init= 'nndsvd').fit(tfidf)`

`#Top 10 words pre topic:`

`no_top_words = 10`

`topic_word = display_topics(nmf, tfidf_feature_names, no_top_words)`

`topic_word`

**Output**: For each document, let us check its individual top occurring words.

![](images/Figure-4.40.jpg)

**Figure 4.40:** Displaying the top frequent words present in each document

Theme per every topic:

`no_top_words = 1`

`topic_word_3 = display_topics(nmf, tfidf_feature_names, no_top_words)`

`topic_word_3['Theme'] = topic_word_3.top_ten_words.str.title()`

`topic_word_4 = topic_word_3.loc[:,['topic', 'Theme']]`

`topic_word_4`

**Output**: Now that we have seen frequently used words in each document, let us see the theme of each document:

![](images/Figure-4.41.jpg)

**Figure 4.41:** The theme of each document

Merge the theme with **`top_ten`** words:

`# Merge the theme with the top_ten`

`topic_word['topic'] = topic_word['topic'].astype('int')`

`topic_word_4['topic'] = topic_word_4['topic'].astype('int')`

`topic_word = pd.merge(topic_word_4, topic_word, on ='topic')`

`topic_word`

Output: Let us combine the last two outputs into a single dataframe:

![](images/Figure-4.42.jpg)

**Figure 4.42:** Merging the previous two outputs and having a combined look

Fitting the model with the Tf-idf vectorized text:

`nmf_W = nmf.transform(tfidf)`

`nmf_H = nmf.components_`

Creating a dataframe with all the required columns and building a function to group by topics:

`df2 = pd.DataFrame({'topic': nmf_W.argmax(axis=1),`

`'Doc_Id': df1['Doc_Id'],`

`'Text': df1['Text']},`

`columns = ['topic', 'Doc_Id', 'Text'])`

`numbers = tuple(list(range(0, no_topics)))`

`final = showdocs(df2, numbers)`

`final.head(2)`

**Output**: To apply the NMF model, we need only certain columns. Let us make a dataframe out of it.

![](images/Figure-4.43.jpg)

**Figure 4.43:** Displaying the clean text along with its doc_id

Merging the topics with the dataframe containing the theme and the top 10 words:

`topic_word['topic']=pd.to_numeric(topic_word['topic'])`

`topic_body_2 =pd.merge(topic_word, final,on='topic')`

`topic_body_3 = pd.merge(topic_body_2, df_orig, on='Doc_Id')`

`topic_body_3.head(2)`

**Output**: Merging theme, **`doc_id`**, top words, and the text.

![](images/Figure-4.44.jpg)

**Figure 4.44:** Preparing our data to input into NMF model

# [Disadvantages of NMF](#toc.xhtml_s146a)

One main disadvantage of NMF is that it fails to take into consideration the structure of the data. To overcome this, we can make use of a graph-based NMF approach which is explained in detail in the paper given below.

Non-Negative Matrix Factorization paper - **[https://papers.nips.cc/paper/2000/file/f9d1152547c0bde01830b7e8bd60024c-Paper.pdf](https://papers.nips.cc/paper/2000/file/f9d1152547c0bde01830b7e8bd60024c-Paper.pdf)**

# [Conclusion](#toc.xhtml_s147a)

In this chapter, we saw how to extract information from a given text and find the topic, the text, etc. To do this, we learned few popular methods like LSI, LDA, and NMF along with visualizing the same with WordCloud. Latent Semantic Indexing uses Bag of Words resulting in a term-document matrix. The fundamental differentiation between LSI and LDA is that LSI does not assume any distribution of words/topics whereas LDA assumes they have Dirichlet distribution. Further, we tried to find the pair words that were frequently used in the data. Finally, we concluded with the NMF method. We will further extend this topic of modeling to sentiment classification.

# [Questions](#toc.xhtml_s148a)

1.  **Topic Modeling is all about**
    1.  Creating a topic for the given data.
    2.  Finding the pattern in the data and eventually, finding the topic it talks about.
2.  **WordCloud is a package to**
    1.  Perform topic modeling
    2.  Preprocessing technique
    3.  Visualization package like seaborn
3.  **Bag of Words and TF-IDF are the same.**
    1.  True
    2.  False
4.  **LSI assumes the words and topics to a particular distribution.**
    1.  True
    2.  False
5.  **Formula of TF-IDF is**
    1.  tf(t, d) * log(N/(df + 1))
    2.  tf(t, d) * idf(t,d)
    3.  tf(t,d) * log(N/df)

# [Answers](#toc.xhtml_s149a)

1.  **b**
2.  **c**
3.  **b**
4.  **b**
5.  **c**

# [Projects](#toc.xhtml_s150a)

Perform NMF and LDA with 10 topics.

# [CHAPTER 5](#toc.xhtml_c05)

# [Unsupervised Sentiment Classification](#toc.xhtml_c05)

# [Introduction](#toc.xhtml_s151a)

Sentiment classification is a process of reading a text and then identifying whether the opinion in that piece of text is positive or negative. With the evolution of natural language, it has always been an innate skill for humans to classify a sentence as positive or negative!

**For example**: Consider the sentence:

*"The movie was horrible."*

Here, the sentence is a review for a movie. Is this a positive sentence or a negative review? Obviously, negative! Because the sentence says the movie was horrible. So there are totally 4 words in the sentence and this whole sentence becomes negative because of this one negative word. Okay let's now try to replace the negative word in the sentence with a positive word and see how the sentiment gets affected!

*"The movie was awesome."*

Viola! The sentiment of the whole sentence is now positive. So we can say the semantic orientation varies largely on the presence of a negative or a positive words or phrases in the sentence.

# [Structure](#toc.xhtml_s152a)

In this chapter, we will learn:

*   Lexicon-based approach
*   Opinion lexicon
*   Tokenizing text into sentences
*   Sentiment classification
*   Applying Senti WordNet Lexicon to our example dataset
*   Applying TextBlob to our example dataset
*   AFINN
*   VADER

# [Objective](#toc.xhtml_s153a)

After studying this chapter, you should be able to:

*   Understand the theory behind the Lexicon based approach.
*   Convert text into tokens before using it in any model.
*   Comprehend how to use the AFINN and VADER techniques on our dataset.

# [Lexicon-based approach](#toc.xhtml_s154a)

So, from the pattern, we understood using the examples from the introduction, these words are called adjectives (words describing the subject or the noun). Using this pattern that we have found, we can be sure that if we have a dictionary of positive and negative words with sentiment values assigned to each word, then classifying the sentiment of large amount of texts (either reviews or comments or tweets, or so on) need not be done manually.

So the easiest method would be to represent the sentence or text we have into bag of words and assign sentiment values to these based on the positive or negative words, or phrases in the sentence or text.

Before we dive into the different lexicon-based approaches, let us understand the data we will be using to understand the lexicon-based approach.

# [About the dataset](#toc.xhtml_s155a)

This dataset contains the product reviews and metadata from Amazon reviews spanning from May 1996 – Oct 2018.

Where,

*   **`index`**: This is the index number given to each review.
*   **`title`**: This is the title given to the review.
*   **`review`**: This is the review text.
*   **`sentiment`**: This is either 1 or 2.

Where 2 represents the positive sentiment and 1 represents the negative sentiment. We have already taken the labeled dataset so it would be easy to benchmark each lexicon method against the actual sentiment.

# [Loading necessary libraries](#toc.xhtml_s156a)

We have seen a glimpse of the data we are going work on; now, let us quickly jump into action. Before we proceed, let us first import the necessary libraries we need:

`import scipy.linalg as la`

`import pandas as pd`

`import numpy as np`

`from sklearn.metrics import confusion_matrix, classification_report`

`np.set_printoptions(precision=2, linewidth=80)`

`from tqdm import tqdm`

`tqdm.pandas()`

`from nltk.tokenize import word_tokenize`

`from nltk.tokenize import sent_tokenize`

`import re`

`import contractions`

`from statistics import mode`

`from nltk.corpus import stopwords`

`stop = stopwords.words('english')`

Here, the metrics from **`sklearn`** are used for evaluation of the classification results with the confusion matrix and the best in the calls classification report **`sklearn`** offers us. TQDM is used to implement progress bars to look at the progress in the processes..

# [Importing the dataset](#toc.xhtml_s157a)

Although, there are a lot of product reviews available, we will take the electronics data reviews:

`dataset = pd.read_excel(r'Input/Electronics_data.xlsx')`

# [Some pre-processings](#toc.xhtml_s158a)

Let us now perform some basic pre-processing that we saw in the previous chapters of this book:

`#dropping null values and resetting index`

`dataset = dataset.dropna()`

`dataset = dataset.reset_index()`

`#dropping unwanted columns from the dataset`

`dataset = dataset.drop(columns = ['index','Unnamed: 0'])`

`#taking first 1000 rows from a set of 1,689,188 reviews`

`dataset = dataset.iloc[0:1000,:]`

`dataset.head()`

**Output**: Prints the first 5 records of our data, as shown in the following screenshot:

![](images/Figure-5.1.jpg)

**Figure 5.1:** Reading the first few rows of our data.

Now that we have seen a small sample of our data, let us see the overall sentiment count of our reviews:

`dataset['sentiment'].value_counts()`

**Output**:

![](images/Figure-5.2.jpg)

**Figure 5.2:** Output shows two distinct count values in 1 and 2, where 1 = Negative sentiment and 2 = Positive sentiment

# [Defining a function to perform the following](#toc.xhtml_s159a)

We will apply some of the pre –processing steps that we have discussed in *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml).* According to the data that we have, we are going to perform only:

*   Convert text to lowercase and remove special characters/whitespaces
*   Remove stop words
*   Expand contractions

Defining a function, which removes stop words and does some basic pre-processing of the text.

`def normalize_document(doc):`

`words = word_tokenize(doc)`

`words = [word for word in words if word not in stop]`

`doc = " ".join([word.lower() for word in words if word not in stop])`

`doc = re.sub(r'[^a-zA-Z0-9\s]', '', doc, re.I|re.A)`

`doc = doc.strip()`

`doc = contractions.fix(doc)`

`return doc`

Now that we have performed the basic pre-processing, let us move on to understand the different types of lexicon-based sentiment classifications.

# [Opinion lexicon](#toc.xhtml_s160a)

There are several popular lexicon models for sentiment analysis and this is a simple and rather a naïve lexicon approach where the classification depends on the opinion (sentiment) words; the words which express positive or negative sentiments. The lexicon contains two classes (positive/negative).

# [Importing the opinion lexicon](#toc.xhtml_s161a)

These lexicon models are based on opinions; these can be widely used in performing sentiment analysis and opinion mining. To analyze our data, let us first import necessary libraries:

`from nltk.corpus import opinion_lexicon`

`pos_list=set(opinion_lexicon.positive())`

`neg_list=set(opinion_lexicon.negative())`

`from nltk.tokenize import sent_tokenize`

The lexicon provides the set of positive words and a set of negative words (adjectives) based on which we will calculate the sentiment. The **`pos_list`** contains 2006 positive words and the negative list contains 4783 negative words of which words can be added or removed. Here, there are more negative words than positive words because these are the reviews that can lead to product improvement. But, however, keeping this review content as authentic is critical.

**Sample of** **`pos_list`:**

`{'steadfast', 'comfort', 'pleasant', 'precisely', 'winner', 'preferes', 'youthful', 'cashback', 'saintliness', 'excellent', 'recommendations', 'inspirational', 'mightily', 'fidelity', 'prosperous', 'elate', 'invigorate', 'morality', 'sumptuously', 'infallibly', 'well-mannered', 'proud', 'excitedness', 'encouragement', 'skill', 'chivalry', 'revive', 'ambitiously', 'excels', 'verifiable', 'wow', 'cheaper'……}`

**Sample of** **`neg_list`:**

`{'tank', 'sluts', 'immobilized', 'deviousness', 'hurted', 'spoiled', 'tenuously', 'dropouts', 'oddest', 'deteriorate', 'shriek', 'deprave', 'relapse', 'scarce', 'blameworthy', 'unkind', 'oppositions', 'capitulate', 'enflame', 'wack', 'parody', 'beg', 'insular', 'debilitate', 'humming', 'perverted', 'yawn', 'abominably', 'dispirited', 'sagging', 'cranky', 'downturns', 'hardheaded', 'wrip', 'enslave', 'illiterate'………}`

Now, let us take one review from the data we have:

`'My lovely Pat has one of the GREAT voices of her generation. I have listened to this CD for YEARS and I still LOVE IT. When I\'m in a good mood it makes me feel better. A bad mood just evaporates like sugar in the rain. This CD just oozes LIFE. Vocals are just STUUNNING and lyrics just kill. One of life\'s hidden gems. This is a desert isle CD in my book. Why she never made it big is just beyond me. Everytime I play this, no matter black, white, young, old, male, female EVERYBODY says one thing "Who was that singing ?"'`

***And its sentiment:*** *2 (POSITIVE)*

Here, in the dataset, the **`sentiment`** column defines the sentiment for the whole review. To benchmark against this, we will calculate the sentiment of each sentence and take the aggregate of all these sentiments to calculate the review level sentiment.

# [Tokenize the reviews into a sentence and form the sentence and review the ID](#toc.xhtml_s162a)

We have a handful of reviews with us. Now, we will split it into each sentence with the help **`sent_tokenize`** and also create another column called **`sentence`**:

`data = dataset[['Reviews', 'index']]`

`data.rename(columns={'index': 'INDEX'}, inplace=True)`

`# Tokenize reviews by its sentences`

`from nltk.tokenize import sent_tokenize`

`data['split'] = data['Reviews'].apply(sent_tokenize)`

`data_split = data.set_index('INDEX').split.apply(pd.Series).`

`stack().reset_index(level=0).`

`rename(columns={0:'Reviews'})`

`data_split.reset_index(level=0, inplace=True)`

`data_split.rename(columns={'INDEX': 'review_no', 'index': 'sentence'},`

`inplace=True)`

`data_split.head(15)`

**Output**:

![](images/Figure-5.3.jpg)

**Figure 5.3:** We have split our entire reviews into each sentence with the help of "sent_tokenize" and classified into a sentiment

There are in total 4705 rows (sentences) from 1000 reviews. Sometimes, each review would consist of multiple sentences. With the help of **`sent_tokenize`**, we will split it into each sentence.

# [Sentiment classification](#toc.xhtml_s163a)

In the previous step, we have simply classified our sentence into two categories, but we haven't yet differentiated it into positive and negative. So that would be our next step:

`def sentiment_opinion_lexicon(sentence):`

`words = [word.lower() for word in tokenizer.tokenize(sentence)]`

`for word in words:`

`if word in pos_list:`

`return "positive"`

`elif word in neg_list:`

`return "negative"`

`#applying preprocessing`

`data_split['Reviews'] = data_split['Reviews'].apply(normalize_document)`

`#applying the function to dataframe`

`data_split['sentiment'] = data_split['Reviews'].apply(`

`sentiment_opinion_lexicon)`

Here, some sentences may contain words that are not there in either positive or negative words or may be with spelling mistakes. Since negative sentiment reviews are more important, we will fill the null classifications as negative:

`data_split['sentiment'].fillna("negative",inplace = True)`

`data_split['sentiment'].value_counts()`

**Output**:

![](images/Figure-5.4.jpg)

**Figure 5.4:** Our entire dataset is categorized into positive and negative based on words present in each sentence

# [Converting the sentiments to a review level](#toc.xhtml_s164a)

We will write a **`for`** loop (using try and except) which traverses through the data to extract the review level out of it:

`for i in range(0,len(dataset)):`

`sent_list = []`

`sent_list = data_split.loc[data_split['review_no'] == i] ['sentiment'].tolist()`

`#print(sent_list)`

`try:`

`senti = mode(sent_list)`

`dataset.loc[i,'sentiment_pred'] = senti`

`except:`

`senti = sent_list[-1]`

`dataset.loc[i,'sentiment_pred'] = senti`

We use `try` and `except` to find the mode if its present. If there is no unique mode, we take the sentiment of the last sentence assuming the concluding sentences are the ones that bear the actual sentiment of the review.

# [Converting the sentiment codes from the dataset to sentiments](#toc.xhtml_s165a)

In the previous step, we have given only a number to our sentiments. Let us now classify the same as *positive* and *negative*:

`def convert(data):`

`if data == 2:`

`return "positive"`

`if data == 1:`

`return "negative"`

`dataset['sentiment'] = dataset['sentiment'].apply(convert)`

`dataset['sentiment'].value_counts()`

**Output**:

![](images/Figure-5.5.jpg)

**Figure 5.5:** Distinct count of positive and negative reviews

# Evaluation

`Now that we have found the sentiment for our sample data, we will compare it with the actual sentiment of those text:`

`labels = ['negative', 'positive']`

`predicted_sentiments = dataset['sentiment_pred'].tolist()`

`test_sentiments = dataset['sentiment'].tolist()`

`print(classification_report(test_sentiments, predicted_sentiments))`

`pd.DataFrame(confusion_matrix(test_sentiments, predicted_sentiments),`

`index=labels, columns=labels)`

**Output**:

![](images/Figure-5.6.jpg)

**Figure 5.6:** Classification report of our sentiment review

Here,

![](images/c05eq-1.jpg)

This implies that the next time we use the opinion lexicon to classify 100 reviews as negative, then 68 reviews will actually be correct; likewise for positive reviews also:

![](images/c05eq-2.jpg)

This implies that if we have 100 negative reviews, then 51 reviews will be classified correctly and likewise for negative:

![](images/c05eq-3.jpg)

This is a weighted average of precision and recall. This is used in cases where there is presence of an unbalanced class.

**Confusion matrix:**

A confusion matrix is an error metric, where we compare how accurately our data has been classified into positive and negative. It denotes how many have been correctly classified and how many have been wrongly classified (actual and predicted):

![](images/Figure-5.7.jpg)

**Figure 5.7:** Confusion matrix

The opinion lexicon model has classified (predicted) 382 positive reviews correctly and classified 242 negative as positive. It has also classified 256 negative reviews correctly and 120 positive sentences have been classified as negative.

**Note:** The total number of positive reviews = 120 + 382 = 502

The total number of negative reviews = 256 + 242 = 498

Let us now move on to the next lexicon model.

# [Senti WordNet lexicon](#toc.xhtml_s166a)

This is another publicly available lexical resource for Opinion Mining. This is the first lexicon resource used to provide subjective to objective trade–off. **`SentiWordNet`** associates each WordNet synsets (These are groupings of words that explain a concept.) to three numerical scores Pos(s), Neg(s), and Obj(s). This was trained using the film review dataset.

**Understanding Synsets:**

`from nltk.corpus import wordnet`

`syn = wordnet.synsets('welcome')[0]`

`from nltk.tokenize import treebank`

`tokenizer = treebank.TreebankWordTokenizer()`

`from nltk.corpus import sentiwordnet as swn`

`print ("Synset name : ", syn.name())`

`# Defining the word`

`print ("\nSynset meaning : ", syn.definition())`

`# list of phrases that use the word in context`

`print ("\nSynset example : ", syn.examples())`

**Output**:

![](images/Figure-5.8.jpg)

**Figure 5.8:** Printing a particular word along with its meaning and an example sentence

This **`SentiWordNet`** explains how positive, negative, and objective the synsets are. It helps in identifying whether the review has a positive or a negative connotation and also helps in identifying whether it is of opinionated content (Subjective) or not (Objective). SentiWordnet's coverage is on all the 1,15,000+ WordNet synsets.

Graphical representation of how SentiWordNet score should be observed is show below:

![](images/Figure-5.9.jpg)

**Figure 5.9:** Graphical representation of SentiWordNet
**Source:** **[https://github.com/aesuli/SentiWordNet/blob/master/papers/LREC06.pdf](https://github.com/aesuli/SentiWordNet/blob/master/papers/LREC06.pdf)** (official paper)

# [Function to perform SentiWordNet](#toc.xhtml_s167a)

In the previous section, we have seen the representation of SentiWordNet. Now, let us define a function to perform it. We will create various functions to perform SentiWordNet:

`def split_line(line):`

`cols = line.split("\t")`

`return cols`

`def get_words(cols):`

`words_ids = cols[4].split(" ")`

`words = [w.split("#")[0] for w in words_ids]`

`return words`

`def get_positive(cols):`

`return cols[2]`

`def get_negative(cols):`

`return cols[3]`

`def get_objective(cols):`

`return 1 - (float(cols[2]) + float(cols[3]))`

`def get_gloss(cols):`

`return cols[5]`

`def get_scores(sentiword, filepath = "Utilities/sentiwordnet-master/`

`SentiWordNet_3.0.0_20130122.txt"):`

`f = open(filepath)`

`totalobject =0.0`

`count =0.0`

`totalpositive =0.0`

`totalnegative =0.0`

`for line in f:`

`if not line.startswith("#"):`

`cols = split_line(line)`

`words = get_words(cols)`

`# print(words)`

`for word in sentiword:`

`if word in words:`

`if word == "not":`

`totalobject = totalobject + 0`

`totalpositive = totalpositive + 0`

`totalnegative = totalnegative + 16`

`count =count + 1`

`else:`

`#print("For given word {0} - {1}".format(word,`

`get_gloss(cols)))`

`#print("P Score: {0}".format(get_`

`positive(cols)))`

`#print("N Score: {0}".format(get_`

`negative(cols)))`

`#print("O Score: {0}\n".format(get_`

`objective(cols)))`

`totalobject = totalobject + get_objective(cols)`

`totalpositive = totalpositive + float`

`(get_positive(cols))`

`totalnegative = totalnegative + float(`

`get_negative(cols))`

`count =count + 1`

`if count >0:`

`if totalpositive > totalnegative :`

`return "positive"`

`else :`

`return "negative"`

Here, a polarity is assigned to each synset term +ve or -ve and whichever score is greater the opinion is tagged relatively.

# [Sentiment classification](#toc.xhtml_s168a)

Our next step will be to convert the text to a data frame and apply basic pre-processing and get the `SentiWordNet` score for the each of the data:

`df = pd.DataFrame(reviews,columns = ['Reviews'])`

`df['Review'] = df['Reviews'].apply(lambda x: ' '.join([word for word in`

`x.split() if word not in (stop)]))`

`df['Word_tokenized'] = df['Reviews'].apply(lambda x: word_tokenize(x))`

`df['sentiment'] = df['Word_tokenized'].progress_apply(get_scores)`

**Output**: Splitting each word, storing it in a separate column, and finding the score for it:

![](images/Figure-5.10.jpg)

**Figure 5.10:** A progress bar showing the progress

The **`progress_apply`** is implemented from the **`tqdm`** library:

`df['sentiment'].fillna(value = 'negative',inplace = True)`

# [Evaluation](#toc.xhtml_s169a)

In our previous step, we have obtained the scores for the data. Now we will convert those scores into the two major sentiment – Positive and Negative and compare it with the actual sentiment:

`labels = ['negative', 'positive']`

`predicted_sentiments = df['sentiment'].tolist()`

`print(classification_report(sentiments, predicted_sentiments))`

`pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),`

`index=labels, columns=labels)`

**Output**: Viewing the classification report of our sentiment review:

![](images/Figure-5.11.jpg)

**Figure 5.11:** Classification report of our review data

The results are more or less equal to that of the Opinion Lexicon results but the technique of Opinion Mining (Sentiment Analysis) is much better as it also gives a trade-off between subjective and objective and positive and negative.

# [TextBlob](#toc.xhtml_s170a)

We saw a lexicon model SentiWordNet which provided a Subjective to Objective trade-off. TextBlob also provides Subjectivity lexicon for English adjectives. The polarity are -1.0 (negative) - 1.0 (Positive) and subjectivity polarity +0.0 (Objective) –+1.0 (Subjective). This also makes use of synsets from WordNet and the version is WordNet3.

Each adjective is tagged as per sense, for example: (as given in the GitHub original documentation **[https://github.com/sloria/TextBlob/blob/dev/textblob/en/en-sentiment.xml](https://github.com/sloria/TextBlob/blob/dev/textblob/en/en-sentiment.xml)**)

Ridiculous (pitiful) = negative

Ridiculous (humorous) = positive

Let us take the example:

Consider the sentence: "*I love it.*"

The polarity for this sentence as per textblob is:

`textblob.TextBlob("I love it").sentiment.polarity`

**Output**:

**`0.5`**

And they arrived at this polarity using the scores for each word from this file: **[https://github.com/sloria/TextBlob/blob/dev/textblob/en/en-sentiment.xml](https://github.com/sloria/TextBlob/blob/dev/textblob/en/en-sentiment.xml)**

`<word form="love" wordnet_id="v-1775164" pos="VB" sense="have a great affection or liking for" polarity="0.5" subjectivity="0.6" intensity="1.0" confidence="0.9" />`

The verb **`love`** as per the **`en-sentiment.xml`** has a polarity of 0.5 which is the result from the code. The other words like **`I`** and it does not have a polarity score in the XML file. The dataset used for training is movie dataset benchmarking accuracy of 75%. But let us compare it ourselves with our data shall we?

# [Importing libraries](#toc.xhtml_s171a)

Importing the necessary libraries we need:

`!pip install textblob`

`import textblob`

# [Predicting a sentiment of sample reviews](#toc.xhtml_s172a)

`It would make no sense to simply view the scores also, so we will print the document along with its score and sentiment which will be easier when observing it:`

`reviews = np.array(dataset['Reviews'])`

`sentiments = np.array(dataset['sentiment'])`

`sample_review_ids = [353, 699, 900]`

`for review, sentiment in zip(reviews[sample_review_ids],`

`sentiments[sample_review_ids]):`

`print('REVIEW:', review)`

`print('Actual Sentiment:', sentiment)`

`print('Predicted Sentiment polarity:', textblob.TextBlob(review).`

`sentiment.polarity)`

`print('-'*60)`

**Output**: Displaying each review and its sentiment polarity:

![](images/Figure-5.12.jpg)

**Figure 5.12:** Printing each of our review data with its predicted sentiment polarity

# [Prediction and evaluation](#toc.xhtml_s173a)

Comparing the sentiment obtained from textblob model with its actual sentiment. Only then we can find how well or accurate our model has found the pattern in data.

`sentiment_polarity = [textblob.TextBlob(review).sentiment.polarity for`

`review in reviews]`

`predicted_sentiments = ['positive' if score >= 0.1 else 'negative' for`

`score in sentiment_polarity]`

`labels = ['negative', 'positive']`

`print(classification_report(sentiments, predicted_sentiments))`

`pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),`

`index=labels, columns=labels)`

**Output**: The classification report for review data is based on the TextBlob method:

![](images/Figure-5.13.jpg)

**Figure 5.13:** Classification report based on the TextBlob method for review data

Looking at the f1-Score and the confusion matrix the results are much better than the previous two methods. We have found 404 positive and almost 300 negative reviews correctly which is a major improvement.

# [AFINN](#toc.xhtml_s174a)

The version that we will be using now is AFINN-en-165\. This contains more than 3300 words with polarity score either positive or negative associated with it. The Sentiment tagging is based on the Wordlist-based approach where you simply compare a word against a list of labelled wordlist. The sentiment values run between -5 and +5\. AFINN can also extract sentiment information from emoticons; for example, , :D, etc.

Let us take the example: Consider the sentence:

"*I love it.*"

The polarity for this sentence as per AFINN is:

`afn.score("I love it")`

**Output:**

**`3.0`**

And they arrived at this score using the scores for each word from this file:

**[https://github.com/fnielsen/afinn/blob/master/afinn/data/AFINN-111.txt#L1474](https://github.com/fnielsen/afinn/blob/master/afinn/data/AFINN-111.txt#L1474)**

Checking the score of a sample statement:

![](images/Figure-5.14.jpg)

**Figure 5.14:** Printing the score of an example sentence

The verb **`love`** as per the AFINN-111.txt has a score of 3.0 which is the result from the code. The other words like I and it does not have a polarity score in the TXT file. Find more details in: Finn Årup Nielsen, "*A new ANEW: evaluation of a word list for sentiment analysis in microblogs*", Proceedings of the ESWC2011 Workshop on *'Making Sense of Microposts*': Big things come in small packages. Volume 718 in CEUR Workshop Proceedings: 93-98. 2011 May. *Matthew Rowe*, *Milan Stankovic*, *Aba-Sah Dadzie*, *Mariann Hardey* (editors).

The author has also created a nice wrapper library on top of this in Python called **`afinn`**, which we will use for our analysis.

# [Importing necessary libraries](#toc.xhtml_s175a)

In case a particular package is not installed already, this is how you install those packages. Once importing the package is complete, we will use AFINN method to predict review score for our sample data:

`!pip install afinn`

`from afinn import Afinn`

`afn = Afinn(emoticons=True)`

# [Sentiment classification and evaluation](#toc.xhtml_s176a)

Using the AFINN method, we will try to predict the score for our review data:

`for review, sentiment in zip(reviews[sample_review_ids],`

`sentiments[sample_review_ids]):`

`print('REVIEW:', review)`

`print('Actual Sentiment:', sentiment)`

`print('Predicted Sentiment polarity:', afn.score(review))`

`print('-'*60)`

**Output**: Printing the score of the sentiment for our review data:

![](images/Figure-5.15.jpg)

**Figure 5.15:** Finding the review score for our review data using the AFINN method

`sentiment_polarity = [afn.score(review) for review in reviews]`

`predicted_sentiments = ['positive' if score >= 1.0 else 'negative' for`

`score in sentiment_polarity]`

`labels = ['negative', 'positive']`

`print(classification_report(sentiments, predicted_sentiments))`

`pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),`

`index=labels, columns=labels)`

**Output**: Checking the classification report for the AFINN method:

![](images/Figure-5.16.jpg)

**Figure 5.16:** Displaying the classification report and confusion matrix for AFINN method

Here, the results are more or less similar to that of textblob but again much better than that of SentiWordNet and Opinion Lexicon methods.

# [VADER](#toc.xhtml_s177a)

VADER (Valence Aware Dictionary and Sentiment Reasoner) is a rule-based and lexicon sentiment classification tool that was built specifically for texts from social media, product reviews, movie reviews, and New York Times editorials.

Based on the semantic orientation of the words, the texts are labeled as positive and negative. The main advantage is that it does not just tell us whether the text is positive or negative it also tells us how much it is positive or negative.

Vader contains sentiment scores associated with words, emoticons, and slangs (wtf, lol, nah, and so on).

Each feature will be rated from -4 (Extremely Negative) - +4 (Extremely Positive) with 0 being Neutral.

Let us take the example: Consider the sentence:

"*I love it.*"

The polarity for this sentence as per VADER is:

`analyzer = SentimentIntensityAnalyzer()`

`scores = analyzer.polarity_scores("i love it")`

`scores['pos']`

**Output**:

**`0.808`**

And they arrived at this score using the scores for each word from this file:

**[https://github.com/cjhutto/vaderSentiment/blob/master/vaderSentiment/vader_lexicon.txt](https://github.com/cjhutto/vaderSentiment/blob/master/vaderSentiment/vader_lexicon.txt)**

The score provided for each verb is based on the rating received:

![](images/Figure-5.17.jpg)

**Figure 5.17:** Analysing the score for a particular word based on VADER

The verb **`love`** as per the classified by 10 people [3,3,3,3,3,3,3,4,4,3] has an average score of 3.2\. The result from the code is 0.808 which can be obtained by = 0.8 as the score was out of 4 (-4 extremely negative and +4 extremely positive) as rated by 10 people. The other words like I and it does not have a polarity score in the TXT file.

***Source:** Hutto, C.J. & Gilbert, E.E. (2014). VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text. Eighth International Conference on Weblogs and Social Media (ICWSM-14). Ann Arbor, MI, June 2014.*

We will make use of the NLTK interface for VADER.

# [Importing necessary libraries](#toc.xhtml_s178a)

Based on our need we will install libraries and load if nay model if required for our data:

`nltk.download('vader_lexicon')`

`from nltk.sentiment.vader import SentimentIntensityAnalyzer`

# [Sentiment classification and evaluation](#toc.xhtml_s179a)

Let us apply the VADER sentiment tool to accurately predict the sentiment for a sample data. You can also explore the different parameters we can tune in **`SentimentIntensityAnalyzer`**:

`stop_words = nltk.corpus.stopwords.words('english')`

`norm_corpus = np.vectorize(normalize_document)`

`norm_corpus = norm_corpus(reviews)`

`len(norm_corpus)`

**Output**:

**`1000`**

Defining a function to fit the **`SentimentIntensityAnalyzer`** to our sample reviews and looking at the predictions made by it:

`def analyze_sentiment_vader_lexicon(review,`

`threshold=0.1,`

`verbose=False):`

`# analyze the sentiment for review`

`analyzer = SentimentIntensityAnalyzer()`

`scores = analyzer.polarity_scores(review)`

`# get aggregate scores and final sentiment`

`agg_score = scores['compound']`

`final_sentiment = 'positive' if agg_score >= threshold\`

`else 'negative'`

`if verbose:`

`# display detailed sentiment statistics`

`positive = str(round(scores['pos'], 2)*100)+'%'`

`final = round(agg_score, 2)`

`negative = str(round(scores['neg'], 2)*100)+'%'`

`neutral = str(round(scores['neu'], 2)*100)+'%'`

`sentiment_frame = pd.DataFrame([[final_sentiment, final, positive,`

`negative, neutral]],`

`columns=pd.MultiIndex(levels=[['SENTIMENT STATS:'],`

`'Predicted Sentiment', 'Polarity Score',`

`'Positive', 'Negative', 'Neutral']],`

`codes=[[0,0,0,0,0],[0,1,2,3,4]]))`

`print(sentiment_frame)`

`return final_sentiment`

# [Sample prediction](#toc.xhtml_s180a)

In our previous step we have predicted the sentiment score. Now, let us view the sentiment score for each document:

`for review, sentiment in zip(norm_corpus[sample_review_ids],`

`sentiments[sample_review_ids]):`

`print('REVIEW:', review)`

`print('Actual Sentiment:', sentiment)`

`pred = analyze_sentiment_vader_lexicon(review, threshold=0.4, verbose=True)`

`print('-'*60)`

**Output**:

![](images/Figure-5.18.jpg)

**Figure 5.18:** Printing the sample prediction for our review data based on the VADER method

As seen in the sample prediction, there are no neutral classifications in our dataset. So, we will take a step back and assign a threshold above which we classify a positive or else a negative sentiment:

`predicted_sentiments = [analyze_sentiment_vader_lexicon(review,`

`threshold=0.4, verbose=False) for review in reviews]`

`labels = ['negative', 'positive']`

`print(classification_report(sentiments, predicted_sentiments))`

`pd.DataFrame(confusion_matrix(sentiments, predicted_sentiments),`

`index=labels, columns=labels)`

**Output**: Checking the classification report and confusion matrix based on the VADER method.

![](images/Figure-5.19.jpg)

**Figure 5.19:** Classification report and confusion matrix for the VADER method

Looking at the evaluation results, there is a well-balanced trade-off between the numbers correctly predicted positive and correctly predicted negative reviews. The results are not so bigger than the former two methods, but slightly better than them and far better than the first two methods. Vader is by far the best lexicon method for sentiment classification.

**Summary of the lexicon models**

|  | **Text -blob** | **AFINN** | **VADER** |
| No of words and characters | 2920 (words from wordnet synsets) | 3382 | 7518 |
| Year | 2014 | 2011 | 2014 |
| Dataset | Pang and lee popularity dataset v2.0 | Built using tweets for United Nation Climate Conference (COP15) + Urban dictionary + The compass derose guide to emotion words + wikitionary | Combining sentiment word banks like LIWC, ANEW and GI with numerous lexical features from microblogs |
| Scoring | [-1 to 1] | [-5 to 5] as per SentiStrength | [-4 to 4] average of scores of 10 people |
| Emoticons and Emoji support | No | Only Emoticons | Both Emoticon and Emoji |
| Paper or documentation link | **[https://pypi.org/project/textblob-de/](https://pypi.org/project/textblob-de/)** | **[http://www2.imm.dtu.dk/pubdb/views/edoc_download.php/6006/pdf/imm6006.pdf](http://www2.imm.dtu.dk/pubdb/views/edoc_download.php/6006/pdf/imm6006.pdf)** | **[http://comp.social.gatech.edu/papers/icwsm14.vader.hutto.pdf](http://comp.social.gatech.edu/papers/icwsm14.vader.hutto.pdf)** |

**Table 5.1:** Comparison of different methods of Sentiment Classification

# [Drawbacks of lexicon-based sentiment classification](#toc.xhtml_s181a)

The data that we dealt with now is the reviews of electronics from Amazon but most of the models that we saw were built using movie review data sets or some other datasets (not electronic reviews).

Consider the following review for a headphone:

*"High Noise Cancellation!"*

Electronics review perspective: Positive

Film review perspective: ?????

Now, in terms of headphones, noise cancellation is a desirable feature. But look at the context of a film review. Doesn't make any sense. Some places it may be classified as a negative review also (presence of the word Cancellation). This is where we will need a dedicated model to be trained on the review from that particular domain to classify the reviews of the text from that domain. Which takes us to supervised sentiment classification. We will look at it in the next chapter.

# [Conclusion](#toc.xhtml_s182a)

In this chapter, we took a review data as an example and tried to find the sentiment of it with different methods like TextBlob, VADER, AFINN, etc. In TextBlob, we tried to quantify the amount of personal opinion and factual information present in a text termed subjectivity. Further, in AFINN, we tried to compare words in our text with standard words provided by them. VADER tries to quantify the sentiment score by taking an average of score from the ratings obtained. Though each method may be flexible and has its own drawbacks, depending on our use case, we need to carefully choose which model we want to use. In the next chapter, we will use machine learning models to classify our sentiment in reviews. Machine learning algorithms are widely applied to any use case. We will try to apply it to our sentiment review and see how the models perform on our data. In the following chapter, we would extend our study of sentiment classification to machine learning techniques.

# [Questions](#toc.xhtml_s183a)

1.  **Unsupervised learning consists of training data.**
    1.  True
    2.  False
2.  **Which of these features is not available in textBlob:**
    1.  pos tagging
    2.  Sentiment analysis
    3.  Feature Extraction
3.  **VADER is a**
    1.  Statistical based sentiment analysis
    2.  Rule based sentiment analysis
4.  **Overall sentiment is obtained from**
    1.  Named Entity Recognition
    2.  Sign of polarity score

# [Answers](#toc.xhtml_s184a)

1.  **b**
2.  **c**
3.  **b**
4.  **b**

# [CHAPTER 6](#toc.xhtml_c06)

# [Text Classification Using ML](#toc.xhtml_c06)

# [Introduction](#toc.xhtml_s185a)

In the previous chapter, we saw unsupervised sentiment classification techniques where the models could be trained in some other datasets.

For example:

Consider the following review for a headphone:

*"High Noise Cancellation!"*

Electronics review perspective: Positive Film review perspective: ?????

Now, in terms of headphones ‘noise cancellation’ is a desirable feature. But look at it in the context of a film review. Doesn't make any sense. Some places it may be classified as a negative review also (presence of the word cancellation). This is where we will need a dedicated model to be trained on the review from that particular domain to classify the reviews of the text from that domain. This brings us to supervised sentiment classification.

# [Structure](#toc.xhtml_s186a)

In this chapter, we will learn:

*   Supervised learning algorithm
    *   Regression
    *   Ridge
    *   Lasso
    *   Elastic Net
*   Classification
    *   k-Nearest Neighbors
    *   Decision Tree
    *   Random Forest
    *   AdaBoost
    *   Gradient Boosting Machine
*   Grid Search technique

# [Objectives](#toc.xhtml_s187a)

After studying this chapter, you should be able to:

*   Explain what is supervised learning
*   Differentiate between supervised and unsupervised learning
*   Recognize a regression and classification problem
*   Understand the fundamental working of various supervised learning algorithms briefly

# [Supervised learning](#toc.xhtml_s188a)

Supervised learning is a type of machine learning algorithm. As the name suggests, it will have a supervisor or a teacher to teach the model what to do. We will split the data into two, namely, the training and the testing data set. We will first build our model with the help of *training data*, using which the model learns the pattern in the training data and applies the same to the testing data. The model applies the pattern it has learned in the training data to the test data using which it predicts the new or unseen *test data*. The training data contains labels along with our target variables that are to be predicted.

For example, consider a student preparing for his final exams. He will practice with a set of question answers to learn how to do it and writes a series of tests to perform a validation of his preparation. After which he goes and writes the final exam with all these experiences he got throughout his training.

The following are the types of variables in a dataset:

*   Independent variable
*   Dependent variable

Let us compare and study the similarities and differences between Independent and Dependent Variable in a tabulation

| **Independent variable** | **Dependent variable** |
| They are input variables. | They are output variables(also called target variables) |
| They are independent of the changes in other variables. | They are dependent on the other variables (independent variables). |
| Example: For the house price prediction problem, variables like square foot, number of bedrooms, number of bathrooms, city, population, etc. are independent variables. | Example: For the same problem, the price of the house will be the dependent variable. |

**Table 6.1:** The similarities and differences between Independent and Dependent Variable

Types of supervised learning algorithms:

Supervised learning is a method of finding the relationship between independent variables and dependent variables. Based on the relationship, we can now predict the output (dependent variables) of the new input (independent variables). Relationship means building a mathematical equation that can be used for the prediction.

Based on the type of output variables (dependent variables), we have two types of supervised learning:

*   **Regression**: Regression is a type of supervised learning where the output is a continuous data. Example: Predicting a salary of an employee, predicting the insurance premium, predicting the house price, etc.
*   **Classification**: Classification is a type of supervised learning where the output is defined labels or category data. Example: Predicting the gender, predicting whether the mail is a spam or not, predicting whether the customer will buy or not, etc. Classifications can be binary or multi-class classifications. The different evaluation metrics that we will be concerned with when we are dealing with classification type problems are the same as discussed in the previous chapter.

# [About the dataset](#toc.xhtml_s189a)

This dataset contains the product reviews and metadata from Amazon reviews spanning from May 1996 – Oct 2018\. Where,

*   **index**: This is the index number given to each review.
*   **title**: This is the title given to the review.
*   **review**: This is the review text.
*   **sentiment**: This is either 1 or 2.

Where 2 represents the positive sentiment and 1 represents the negative sentiment. We have already taken the labeled dataset so it would be easy to benchmark each model against each other.

# [Loading the necessary libraries](#toc.xhtml_s190a)

We have an exclusive library for the machine learning algorithm which we will have to import first along with other libraries:

`!pip install xgboost`

`!pip install textsearch`

`!pip install contractions`

`!pip install tqdm`

`!python -m spacy validate`

`!python -m spacy download en`

`!pip install emot --upgrade`

`!pip install emo_unicode`

`!pip install emoji import pandas as pd import numpy as np from numpy import sqrt`

`from numpy import argmax import seaborn as sns`

`from matplotlib import pyplot`

`from sklearn.model_selection import train_test_split`

`%matplotlib inline`

`## Models Library`

`from sklearn.linear_model import LogisticRegression`

`from sklearn.linear_model import SGDClassifier`

`from sklearn.neighbors import KNeighborsClassifier`

`from sklearn.naive_bayes import GaussianNB, BernoulliNB`

`from sklearn.tree import DecisionTreeClassifier`

`from sklearn.neighbors import KNeighborsClassifier`

`from sklearn.ensemble import AdaBoostClassifier`

`from sklearn.ensemble import RandomForestClassifier,`

`GradientBoostingClassifier from xgboost import XGBClassifier`

`from sklearn.preprocessing import StandardScaler, MinMaxScaler`

`from sklearn.metrics import roc_auc_score, confusion_matrix,`

`recall_score, precision_score, accuracy_score`

`from sklearn.metrics import roc_curve, precision_recall_curve,`

`classification_report, f1_score`

`from sklearn.feature_extraction.text import TfidfVectorizer`

`## Model Evaluation`

`from sklearn.model_selection import cross_val_score`

`from sklearn.model_selection import GridSearchCV`

`from sklearn.metrics import confusion_matrix`

`from sklearn.metrics import roc_curve`

`## Hyperparameter optimization`

`from sklearn.model_selection import RandomizedSearchCV, GridSearchCV`

`## Other import os import warnings`

`from sklearn.utils.testing import ignore_warnings`

`from sklearn.exceptions import ConvergenceWarning`

`%matplotlib inline`

`warnings.filterwarnings("ignore", category=FutureWarning)`

`warnings.filterwarnings("ignore", category = ConvergenceWarning)`

`from Preprocess import text_pre_processor`

Here, we will use the Confusion Matrix and Classification Report for our evaluation that **`sklearn`** offers us. TQDM is used to implement progress bars for our processes.

The function file **`Preprocess.py`** contains a pre-written function encapsulating all the other pre-processing functions. The docstring and parameters are as follows:

![](images/Figure-6.1.jpg)

**Figure 6.1:** The default parameters present in "text_pre_processor"

Here, assign the parameters to **`true`** or **`false`** based on your requirements to use the same. Further, if you need the progress bar to import the function **`corpus_pre_processor`** from the **`Preprocess`** file and use it.

# [Importing the dataset](#toc.xhtml_s191a)

Although, there are a lot of product reviews available, we will take the electronics data reviews. The first step will be to read the data:

`dataset = pd.read_excel(r'Input/Electronics_data.xlsx')`

# [Pre-processings](#toc.xhtml_s192a)

Let us now perform some basic pre-processing that we saw in the previous chapters of this book:

`#dropping all the null values dataset = dataset.dropna()`

`dataset['Reviews'] = dataset['Reviews'].apply(text_pre_processor)`

`# Spell Correct Algorithm`

`from symspellpy.symspellpy import SymSpell`

`# import the module max_edit_distance_dictionary = 0`

`prefix_length = 7`

`# create object`

`sym_spell = SymSpell(max_edit_distance_dictionary, prefix_length) dictionary_path = "frequency_dictionary_en_82_765.txt"`

`term_index = 0 # column of the term in the dictionary text file`

`count_index = 1 # column of the term frequency in the dictionary text file`

`if not sym_spell.load_dictionary(dictionary_path, term_index, count_index):`

`sym_spell.load_dictionary(dictionary_path, term_index, count_index)`

`#performing word segmentation and replacing with corrected spelling`

`dataset['Reviews'] = dataset['Reviews'].apply(sym_spell.`

`word_segmentation)`

`dataset['Reviews'] = dataset['Reviews'].apply(lambda x:`

`x.corrected_string)`

`def convert(data):`

`if data == 2:`

`return 1`

`if data == 1:`

`return 0`

`dataset['sentiment'] = dataset['sentiment'].apply(convert)`

`dataset.head()`

**Output**: Extracting the sentiment from each review:

![](images/Figure-6.2.jpg)

**Figure 6.2:** Extracting the sentiment review after some pre-processing and displaying the first few records

Take a close look at the data; here, the sentiment values are 2 for positive and 1 for negative. Let's convert them into 1 and 0:

`def convert(data):`

`if data == 2:`

`return 1`

`if data == 1:`

`return 0`

`dataset['sentiment'] = dataset['sentiment'].apply(convert)`

# [Performing TF-IDF](#toc.xhtml_s193a)

We are using TF-IDF here because of the rank importance it offers as the score. The tfidf score for any word is defined by:

*tf(w) * idf(w)*

Where *tf* is the term frequency of the word and *idf* is the inverse document frequency for the same (as discussed in detail in *[Chapter 2: Text to Numbers](#c02.xhtml)*).

Let us first start with splitting the data into training and testing data to make the model learn from the data. Then, we will form the TF-IDF vector for our sample data

`#Test Train Split`

`x = dataset['Reviews']`

`y = dataset['sentiment']`

`x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)`

`def tf(data):`

`tfidf = TfidfVectorizer(ngram_range=(1, 2))`

`emb = tfidf.fit_transform(data)`

`return emb, tfidf`

`X_train_tfidf, tfidf = tf(x_train)`

`X_test_tfidf = tfidf.transform(x_test)`

**Model building**

Since we are going to train a lot of models, let’s write a function to increase the re-usability. So, anytime we want, we can simply call the function.

`def modelfit(alg, train_X, train_Y,test_X, test_Y, performCV=True,`

`cv_folds=5):`

**`#Fit the algorithm on the data`**

`alg.fit(train_X, train_Y)`

**`#Perform cross-validation: 5 – fold cross validation`**

`if performCV:`

`cv_score = cross_val_score(alg, train_X, train_Y, cv=cv_folds, scoring='f1_macro')`

`print("CV Score : Mean - %.7g | Std - %.7g | Min - %.7g |`

`Max - %.7g" %np.mean(cv_score),np.std(cv_score),`

`np.min(cv_score),np.max(cv_score)))`

**`#Print model report:`**

`print("\nModel Report with test")`

`pred = alg.predict(test_X)`

`print(classification_report(test_Y, pred))`

`labels = ['negative', 'positive']`

`print(pd.DataFrame(confusion_matrix(test_Y, pred), index=labels, columns=labels))`

`yhat = alg.predict_proba(test_X)`

`yhat = yhat[:, 1]`

**`# calculate roc curves`**

`fpr, tpr, thresholds = roc_curve(test_Y, yhat)`

**`# calculate the g-mean for each threshold sensitivity * specificity`**

`gmeans = sqrt(tpr * (1-fpr))`

**`# locate the index of the largest g-mean`**

`ix = argmax(gmeans)`

`print('Best Threshold=%f, G-Mean=%.3f' % (thresholds[ix], gmeans[ix]))`

**`# plot the roc curve for the model`**

`pyplot.plot([0,1], [0,1], linestyle='--', label='No Skill')`

`pyplot.plot(fpr, tpr, marker='.', label='Logistic')`

`pyplot.scatter(fpr[ix], tpr[ix], marker='o', color='black', label='Best')`

**`# axis labels`**

`pyplot.xlabel('False Positive Rate')`

`pyplot.ylabel('True Positive Rate')`

`pyplot.legend()`

`# show the plot`

`pyplot.show()`

`prediction_threshold= [1 if x > thresholds[ix] else 0 for x in yhat]`

`print(pd.DataFrame(confusion_matrix(test_Y, prediction_threshold),index=labels, columns=labels))`

# [Model fitting](#toc.xhtml_s194a)

# [Logistic regression](#toc.xhtml_s195a)

This is a predictive probabilistic model that at its basic level uses the **sigmoid function** also known as the **logistic function** to map the predicted values from linear regression to probabilities between 0 and 1:

![](images/Figure-6.3.jpg)

**Figure 6.3:** Sigmoid curve based on which logistic regression performs binary classification

The formula for the sigmoid function:

*f(x) = 1 1+𝑒−𝑥*

Let us start from the scratch and apply all classification algorithm one by one and check which algorithm learns best from the data. To start with we will use Logistic Regression.

`from sklearn.linear_model import LogisticRegression`

`log_cv = LogisticRegression()`

`modelfit(log_cv, X_train_tfidf, y_train,X_test_tfidf, y_test, performCV=True,cv_folds=5)`

**Output**:

Checking the minimum, maximum, and standard deviation values of cross-validation in logistic regression:

`CV Score: Mean - 0.847158 | Std - 0.003634912 | Min - 0.8422632 | Max - 0.8513985`

`Model Report with test`

`     precision      recall   f1-score   support`

`0              0.85    0.84     0.85     4951`

`1              0.84    0.86     0.85     5049`

`micro avg  0.85    0.85     0.85     10000`

`macro avg  0.85    0.85     0.85     10000`

`weighted avg  0.85    0.85     0.85     10000`

`negative positive`

`negative 4144  807`

`positive 705  4344`

`Best Threshold=0.522374, G-Mean=0.850`

![](images/Figure-6.4.jpg)

**Figure 6.4:** ROC Curve of Logistic Regression

`  negative positive`

`negative 4240   711`

`positive 788  4261`

Here, in the output, the **`CV_Score`** gives the output of the mean f1-macro score, minimum, maximum, and the standard deviation of 5 fold cross validation. But what are these parameters?

*   **TP (True Positive)**: The number of positives records that are predicted by the model as positive.
*   **FP (False Positive)**: The number of negatives records that are predicted as positive.
*   **FN (False Negative)**: The number of positives records that are predicted as negative.
*   **TN (True Negative)**: The number of negatives records that are predicted by the model as negative.

And the evaluators are as follows:

*   **Accuracy:** This is the ratio of all correctly predicted by total decisions.![](images/p199.jpg)
*   **Sensitivity**: This tells us how many positive examples our model can predict correctly. This is also called recall.![](images/p199a.jpg)
*   **Specificity**: This tells us how many negative examples our model can predict correctly.![](images/p199b.jpg)
*   **Precision**: This tells us the ratio of positive examples predicted correctly to the total positive predictions.![](images/p199c.jpg)
*   **F1-score**: This is the harmonic mean of precision and recall. The maximum value of this measure is 1.![](images/p200.jpg)
*   **G-mean**: This is the geometric mean of sensitivity and specificity.

    *G - means = Sqrt(Sensitivity * Specificity)*

Even though we have the accuracy why do we need F1-score and G-mean? Consider the following confusion matrix:

![](images/c06eq-1.jpg)

Here, in this example:

![](images/p200a.jpg)

Very good accuracy indeed, Excellent!! But look closely. It is an imbalanced class where we have 950 positive values and just 50 negative values. So the classifier takes in accuracy as the metric and predicts just most of the positives well and boasts to have predicted well. As the accuracy is just concerned with the true values, it flops when we have an unbalanced class. So we need a value which gives a trade-off between finding True Positives, True Negatives but also False Negatives and False Positives as they are crucial as well. So we use the harmonic mean which is the f1-score if we are facing unbalanced datasets in real life. This is the same reason why we use the geometric mean of sensitivity and specificity to find the best possible threshold for classification:

![](images/Figure-6.5.jpg)

**Figure 6.5:** ROC Curve of Logistic Regression along with the best possible threshold value

We have two confusion matrix outputs: one with the default threshold which is 0.5 and the other after finding the best threshold by the g-mean method.

**Default threshold:**

`  negative positive`

`negative 4144  807`

`positive 705  4344`

**`Best Threshold=0.522374, G-Mean=0.850`**

**With the best found threshold:**

`negative positive`

`negative 4144  807`

`positive 705  4344`

The logistic regression classification is the most basic method of classification and it is prone to overfitting so let's move on and see more derivatives applying regularization in the logistic regression.

# [Lasso regularization](#toc.xhtml_s196a)

**Lasso** stands for **Least Absolute Shrinkage and Selection Operator**, which uses a modulo penalty function. This is mainly used a lot because it performs regularization and variable selection. Lasso selects a highly correlated variable from the set of features and ignores the others:

`lasso = LogisticRegression(penalty='l1')`

`modelfit(lasso,X_train_tfidf, y_train,X_test_tfidf,`

`y_test ,performCV=True,cv_folds=5)`

Lasso regularization can be obtained in the logistic regression using the parameter **`penalty`** in logistic regression to **`l1`**.

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in Lasso Regularization (L1 – penalty term):

**`CV Score : Mean - 0.840489 | Std - 0.005524251 | Min - 0.8309865 | Max`**

**`- 0.8471447`**

**`Model Report  with   test`**

**`   precision recall   f1-score support`**

**`0   0.84  0.83  0.83  4901`**

**`1   0.84  0.85  0.84  5099`**

**`micro avg  0.84  0.84  0.84  10000`**

**`macro avg  0.84  0.84  0.84  10000`**

**`weighted avg  0.84  0.84  0.84  10000`**

**`negative positive`**

**`negative 4057  844`**

**`positive 762  m4337`**

**`Best Threshold=0.473930, G-Mean=0.839`**

![](images/Figure-6.6.jpg)

**Figure 6.6:** ROC Curve of Lasso Regularization (L1 -penalty term on Logistic)

**`negative positive`**

**`negative 3993  908`**

**`positive 691  4408`**

Looking at the results; the results are not so different from what we saw in the logistic regression as it is without any penalty. This can be because the lasso selects just one highly correlated variable out of all the features which might hold some information as well. Let's move on to ridge to see how the resultant metrics are.

# [Ridge regularization](#toc.xhtml_s197a)

Ridge Regularization also called *Tikhonov Regularization* is used particularly when there is multicollinearity in the data. The performance of the model is substantially increased with a slight compensation in the bias of the model. The penalty is a square added to the least squares of the linear regression:

`ridge = LogisticRegression(penalty='l2')`

`modelfit(ridge,X_train_tfidf, y_train,X_test_tfidf, y_test ,`

`performCV=True,cv_folds=5)`

Ridge regularization can be obtained in the logistic regression using the parameter **`penalty`** logistic regression to **`l2`**.

**Output**: Checking the minimum, maximum and standard deviation values of cross-validation in Ridge Regularization (L2 – penalty term)

**`CV Score : Mean - 0.8511983 | Std - 0.005526248 | Min - 0.8447731 | Max`**

**`- 0.8592897`**

**`Model Report with test`**

**`  precision  recall  f1-score support`**

**`0  0.85   0.85  0.85  4901`**

**`1  0.86   0.86  0.86  5099`**

**`micro avg 0.85   0.85  0.85  10000`**

**`macro avg 0.85   0.85  0.85  10000`**

**`weighted avg 0.85   0.85  0.85  10000`**

**`  negative positive`**

**`negative 4161  740`**

**`positive 723  4376`**

**`Best Threshold=0.488950, G-Mean=0.854`**

![](images/Figure-6.7.jpg)

**Figure 6.7:** ROC Curve of Ridge Regression (L2-penalty term on Logistic)

**`  negative positive`**

**`negative 4117  784`**

**`positive 669  4430`**

The results are not very different from the latter, but we can somehow see an improvement in the scores. Let's now move on to Elastic net and see how the results are.

# [Elastic-net classifier](#toc.xhtml_s198a)

Elastic net uses apply penalties of both ridge and lasso to the least squares term. It overcomes the limitation of lasso which selects just one feature neglecting the others by adding the penalty of ridge also within where the loss function would convex to a unique local minima:

`elasticnet = SGDClassifier(loss='log')`

`modelfit(elasticnet,X_train_tfidf, y_train,X_test_tfidf, y_test ,`

`performCV=True, cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in Elastic Net Classifier:

**`CV Score : Mean - 0.8371281 | Std - 0.005742721 | Min - 0.8303342 | Max`**

**`- 0.8449651`**

**`Model Report with test`**

**`  precision  recall  f1-score support`**

**`0  0.83   0.83  0.83  4901`**

**`1  0.84   0.84  0.84  5099`**

**`micro avg 0.83   0.83  0.83  10000`**

**`macro avg 0.83   0.83  0.83  10000`**

**`weighted avg 0.83   0.83  0.83  10000`**

**`  negative positive`**

**`negative 4081  820`**

**`positive 831  4268`**

**`Best Threshold=0.503046, G-Mean=0.836`**

![](images/Figure-6.8.jpg)

**Figure 6.8:** ROC Curve of Elastic Net Classifier (L1 and L2 penalty term on Logistic)

**`  negative positive`**

**`negative 4108  793`**

**`positive 848  4251`**

We can be very sure that the results that are obtained here are not because of overfitting or multicollinearity.

# [Naïve Bayes algorithm](#toc.xhtml_s199a)

Naive Bayes is a classification algorithm based on the Bayes theorem which is used predominantly in text classification. It is said to be naïve because the algorithm assumes all the features and rows are independent to each other. The algorithm is evolved from the Naïve Bayes theorem as follows:

![](images/p206.jpg)

The Naïve Bayes algorithm is very efficient when it comes to classification with less data given. One type of the Naïve Bayes algorithm is Bernoulli naïve bayes. We make use of this as this is very efficient when the data that is used for classification is binomial as well. For example, take 1 or 0 from TF-IDF:

`bnb = BernoulliNB()`

`modelfit(bnb,X_train_tfidf, y_train,X_test_tfidf, y_test ,`

`performCV=True,cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in Naïve Bayes:

**`CV Score : Mean - 0.8236278 | Std - 0.003620258 | Min - 0.8176006 | Max`**

**`- 0.8273219`**

**`Model Report  with   test`**

**`   precision recall  f1-score support`**

**`0   0.89  0.72  0.80  4901`**

**`1   0.77  0.92  0.84  5099`**

**`micro avg  0.82  0.82  0.82  10000`**

**`macro avg  0.83  0.82  0.82  10000`**

**`weighted avg  0.83  0.82  0.82  10000`**

**`  negative positive`**

**`negative 3516  1385`**

**`positive 422  4677`**

**`Best Threshold=0.992299, G-Mean=0.853`**

![](images/Figure-6.9.jpg)

**Figure 6.9:** ROC Curve of Naïve Bayes

**`  negative  positive`**

**`negative 4321  580`**

**`positive 896  4203`**

I am not surprised looking at the output; the output of ridge and lasso was better than the output of naïve bayes as the naïve bayes classifier has higher bias and lower variance than the latter and when we have a higher bias, then naïve bayes will be a better classifier. However, once a proper threshold was defined, the results seem better.

# [K – Nearest Neighbors](#toc.xhtml_s200a)

KNN uses distance as the parameter to classify the data; the nature of the closest K neighbors from that data point will be the classification result of that data point as well:

`knn = KNeighborsClassifier()`

`modelfit(knn,X_train_tfidf, y_train,X_test_tfidf, y_test ,`

`performCV=True,cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in k-Nearest Neighbor:

**`CV Score : Mean - 0.7128013 | Std - 0.004032283 | Min - 0.7071079 | Max`**

**`- 0.7196058`**

**`Model Report with test`**

**`  precision recall  f1-score support`**

**`0  0.71  0.67  0.69  4901`**

**`1  0.70  0.73  0.71  5099`**

**`micro avg 0.70  0.70  0.70  10000`**

**`macro avg 0.70  0.70  0.70  10000`**

**`weighted avg 0.70  0.70  0.70  10000`**

**`  negative positive`**

**`negative 3299  1602`**

**`positive 1372  3727`**

**`Best Threshold=0.600000, G-Mean=0.701`**

![](images/Figure-6.10.jpg)

**Figure 6.10:** ROC Curve of k-Nearest Neighbors

**`  negative positive`**

**`negative 4301  600`**

**`positive 2663  2436`**

The default neighbor value in the function is 5\. And looking at the results, they are not very good when compared to the other models. Let's play with the parameters a bit to see how the output changes. The important parameters inside KNN are neighbors, weights, and the leaf size. The default values for the same are 5, **`weights = 'Uniform'`** which means all the neighbors get uniformly voted on the classification but **`distance`** means the weights would be assigned based on the distance and 30 for the leaf size:

`knn = KNeighborsClassifier(n_neighbors= 12, weights='distance',`

`leaf_size = 30)`

`modelfit(knn, X_train_tfidf, y_train, X_test_tfidf, y_test ,`

`performCV=True, cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in modified k-Nearest Neighbors:

**`CV Score: Mean - 0.7204189 | Std - 0.004610988 | Min - 0.7132494 | Max`**

**`- 0.7272147`**

**`Model  Report  with   test`**

**`    precision recall  f1-score support`**

**`0   0.74  0.67  0.70  4893`**

**`1   0.71  0.77  0.74  5107`**

**`micro avg  0.72  0.72  0.72  10000`**

**`macro avg  0.72  0.72  0.72  10000`**

**`weighted avg  0.72  0.72  0.72  10000`**

**`  negative positive`**

**`negative 3291  1602`**

**`positive 1171  3936`**

`Best Threshold=0.501849, G-Mean=0.729`

![](images/Figure-6.11.jpg)

**Figure 6.11:** ROC Curve of Modified kNN

**`  negative positive`**

**`negative 3533  1360`**

**`positive 1349  3758`**

We tweak the parameters a bit and we see the results are improving than the default values. Let's now look at the decision tree.

# [Decision tree](#toc.xhtml_s201a)

The most important parameter while using the decision tree regressor or any tree-based algorithm is the maximum depth of the tree. It is very important to select this carefully because they may result in underfitting or overfitting. So, it is very important to take into consideration different values to see their scores and then select the best to proceed with among them (hyper-parameter tuning):

`Decision=DecisionTreeClassifier(max_depth = 15)`

`modelfit(decision, X_train_tfidf, y_train, X_test_tfidf, y_test ,`

`performCV=True, cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in the Decision Tree:

**`CV Score : Mean - 0.7021508 | Std - 0.006941328 | Min - 0.6949614 | Max`**

**`- 0.7140867`**

**`Model Report  with   test`**

**`   precision recall  f1-score support`**

**`0   0.68  0.79  0.73  5016`**

**`1   0.75  0.63  0.68  4984`**

**`micro avg  0.71  0.71  0.71  10000`**

**`macro avg  0.71  0.71  0.71  10000`**

**`weighted avg  0.71  0.71  0.71  10000`**

**`  negative positive`**

**`negative 3957  1059`**

**`positive 1855  3129`**

**`Best Threshold=0.436620, G-Mean=0.705`**

![](images/Figure-6.12.jpg)

**Figure 6.12:** ROC Curve of Decision Tree

**`negative positive`**

**`negative 3956  1060`**

**`positive 1854  3130`**

Hmm, let's change the depth to 20 and see how the performance changes:

`Decision=DecisionTreeClassifier(max_depth = 20)`

`modelfit(decision, X_train_tfidf, y_train, X_test_tfidf, y_test, performCV=True, cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in modified Decision Tree:

**`CV Score : Mean - 0.7131039 | Std - 0.002151426 | Min - 0.7110336 | Max`**

**`- 0.7164291`**

**`Model Report with test`**

**`  precision recall  f1-score support`**

**`0  0.69  0.75  0.72  4893`**

**`1  0.74  0.68  0.71  5107`**

**`micro avg 0.71  0.71  0.71  10000`**

**`macro avg 0.72  0.72  0.71  10000`**

**`weighted avg 0.72  0.71  0.71  10000`**

**`  negative positive`**

**`negative 3691  1202`**

**`positive 1650  3457`**

**`Best Threshold=0.490196, G-Mean=0.715`**

![](images/Figure-6.13.jpg)

**Figure 6.13:** ROC Curve of Modified Decision Tree

**`negative positive`**

**`negative 3691  1202`**

**`positive 1642  3465`**

Increasing the **`max_depth`** would obviously increase the results as the model would learn more with increasing depth.

# [Random forest](#toc.xhtml_s202a)

Let us now do the predictions using the random forest algorithm. There was just one parameter in decision tree but when it comes to random forest, there are 4 parameters we will be looking at:

*   **`min_samples_split`**
*   **`n_estimators`**
*   **`max_depth`**
*   **`max_leaf_nodes`**

But how do we find the best parameter values for these? Although, the best parameter values matter depend on the nature of the data so how do we start? Let’s first start building a random forest classification model with default parameters:

`random=RandomForestClassifier()`

`modelfit(random, X_train_tfidf, y_train, X_test_tfidf, y_test ,`

`performCV=True, cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in the Random Forest:

**`CV Score : Mean - 0.7496576 | Std - 0.005162753 | Min - 0.7409592 | Max`**

**`- 0.7549668`**

**`Model Report with test`**

**`  precision recall   f1-score support`**

**`0  0.70  0.81  0.75  4893`**

**`1  0.79  0.67  0.72  5107`**

**`micro avg 0.74  0.74  0.74  10000`**

**`macro avg 0.74  0.74  0.74  10000`**

**`weighted avg 0.75  0.74  0.74  10000`**

**`negative positive`**

**`negative 3966  927`**

**`positive 1680  3427`**

**`Best Threshold=0.600000, G-Mean=0.738`**

![](images/Figure-6.14.jpg)

**Figure 6.14:** ROC Curve of Random Forest

**`  negative positive`**

**`negative 4433  460`**

**`positive 2571  2536`**

Looking at the results with just default parameters, we can see they are to some extent better than KNN or decision tree, so let’s also see other ensemble learning techniques also with default parameters to see how they perform.

# [Ada Boost](#toc.xhtml_s203a)

When it comes to understanding boosting, Ada boost is the starting point. It was basically built for the binary classification purposes. Ada boost can be used to improve the performance of any machine learning models:

`ada=AdaBoostClassifier()`

`modelfit(ada, X_train_tfidf, y_train, X_test_tfidf, y_test ,`

`performCV=True, cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in modified AdaBoost Classifier:

**`CV Score : Mean - 0.7560739 | Std - 0.005459218 | Min - 0.7480712 | Max`**

**`- 0.7644373`**

**`Model Report with test`**

**`  precision recall  f1-score support`**

**`0  0.80  0.66  0.72  4901`**

**`1  0.72  0.84  0.77  5099`**

**`micro avg 0.75  0.75  0.75  10000`**

**`macro avg 0.76  0.75  0.75  10000`**

**`weighted avg 0.76  0.75  0.75  10000`**

**`  negative positive`**

**`negative 3257  1644`**

**`positive 838  4261`**

**`Best Threshold=0.500576, G-Mean=0.765`**

![](images/Figure-6.15.jpg)

**Figure 6.15:** ROC Curve of AdaBoost

**`negative positive`**

**`negative 3820  1081`**

**`positive 1274  3825`**

# [Gradient boosting machine](#toc.xhtml_s204a)

The main difference between the AdaBoost and the Gradient Boost is that the Ada boost identifies the drawbacks of the algorithms using the largely weighed data points and whereas the Gradient Boost uses the gradient techniques to find the same:

`gd=GradientBoostingClassifier()`

`modelfit(gd, X_train_tfidf, y_train, X_test_tfidf, y_test , performCV=True,`

`cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in Gradient Boosting Machine:

**`CV Score : Mean - 0.7723567 | Std - 0.004196055 | Min - 0.7673649 | Max`**

**`- 0.778801`**

**`Model Report with test`**

**`  precision recall  f1-score support`**

**`0  0.79  0.71  0.75  4901`**

**`1  0.75  0.82  0.78  5099`**

**`micro avg 0.77  0.77  0.77  10000`**

**`macro avg 0.77  0.77  0.77  10000`**

**`weighted avg 0.77  0.77  0.77  10000`**

**`  negative positive`**

**`negative 3476  1425`**

**`positive 900  4199`**

**`Best Threshold=0.509350, G-Mean=0.775`**

![](images/Figure-6.16.jpg)

**Figure 6.16:** ROC Curve of Gradient Boosting Machine

**`negative positive`**

**`negative 3805  1096`**

**`positive 1154  3945`**

# [XG-Boost](#toc.xhtml_s205a)

Another gradient boosting algorithm from the family of ensemble learning is the Xtreme – gradient boosting. It is a decision tree-based ensemble machine learning technique. This is the best among the boosting techniques:

`xgb=XGBClassifier()`

`modelfit(xgb, X_train_tfidf, y_train, X_test_tfidf, y_test ,`

`performCV=True, cv_folds=5)`

**Output**: Checking the minimum, maximum, and standard deviation values of cross-validation in XG-Boost:

**`CV Score : Mean - 0.8217265 | Std - 0.004801232 | Min - 0.8142027 | Max`**

**`- 0.8285369`**

**`Model Report with test`**

**`  precision recall  f1-score support`**

**`0  0.83  0.79  0.81  4901`**

**`1  0.81  0.84  0.83  5099`**

**`micro avg 0.82  0.82  0.82  10000`**

**`macro avg 0.82  0.82  0.82  10000`**

**`weighted avg 0.82  0.82  0.82  10000`**

**`  negative positive`**

**`negative 3890  1011`**

**`positive 799  4300`**

**`Best Threshold=0.544441, G-Mean=0.824`**

![](images/Figure-6.17.jpg)

**Figure 6.17:** ROC Curve of XGBoost

**`negative positive`**

**`negative 4120  781`**

**`positive 983  4116`**

As we can clearly see the output is free from overfitting and is the best among the other boosting techniques even with default parameters.

# [Grid Search](#toc.xhtml_s206a)

As seen in the previous model implementations, if we play with the parameters of the model, the model performance seems to increase. This process of tuning the parameters to get better results is called as hyperparameter tuning. **`GridsearchCV`** is a Python library that performs model evaluations with different parameters of the model given as an input. We have implemented this only for Random forest and we will allow you to explore this with different model parameters as this is a very time consuming process.

The 4 parameters we are concerned about are as follows:

*   **`min_samples_split,`**
*   **`n_estimators,`**
*   **`max_depth,`**
*   **`max_leaf_nodes`**

Let us manipulate different values that we think can give us good results for all these parameters:

`from sklearn.ensemble import RandomForestRegressor`

`from sklearn.model_selection import GridSearchCV`

`# Create the parameter grid based on the results of random search`

`param_grid = {`

`'min_samples_split': [3,5],`

`'n_estimators': [100,150],`

`'max_depth': [50,75,100],`

`'max_leaf_nodes': [15000,20000]`

`}`

`# Create a based model`

`rf = RandomForestRegressor()`

`# Instantiate the grid search model`

`grid_search = GridSearchCV(estimator = rf, param_grid = param_grid,`

`cv = 3, n_jobs = -1, verbose = 1,scoring = 'roc_auc')`

Here, we say the model we are concerned about is random forest and the parameters are the ones given above, with 3-fold cross-validation and scoring parameter as **`roc_auc`**. And then, we fit it with the data:

`# Fit the model`

`grid_search.fit(X_train_tfidf, y_train)`

`grid_search.best_params_`

As we gave **`verbose = 1`**,

**Output**:

![](images/Figure-6.18.jpg)

**Figure 6.18:** Progress bar showing how many jobs have been completed and the time taken

**`{'max_depth': 100,`**

**`'max_leaf_nodes': 20000,`**

**`'min_samples_split': 5,`**

**`'n_estimators': 150}`**

**`CV Score : Mean - 0.8108721 | Std - 0.004720006 | Min - 0.8043026 | Max - 0.8188368`**

Let’s now use the same parameters in the model fit also:

`random=RandomForestClassifier(bootstrap= True, max_depth =100,`

`max_leaf_nodes= 20000, min_samples_split= 5, n_estimators= 150)`

`modelfit(random,X_train_tfidf, y_train,X_test_tfidf, y_test ,`

`performCV=True,cv_folds=5)`

`grid_search.best_params_`

**Output**:

**`CV Score : Mean - 0.8222671 | Std - 0.001536159 | Min - 0.8194666 | Max - 0.8238692`**

**`Model Report with test`**

**`  precision recall  f1-score support`**

**`0  0.85  0.77  0.81  4880`**

**`1  0.80  0.87  0.83  5120`**

**`micro avg 0.82  0.82  0.82  10000`**

**`macro avg 0.82  0.82  0.82  10000`**

**`weighted avg 0.82  0.82  0.82  10000`**

**`  negative positive`**

**`negative 3780  1100`**

**`positive 689  4431`**

**`Best Threshold=0.516493, G-Mean=0.827`**

![](images/Figure-6.19.jpg)

**Figure 6.19:** ROC Curve of Random Forest Classifier (using Grid Search)

**`  negative positive`**

**`negative 4073  807`**

**`positive 930  4190`**

The results are obviously better than the default parameter. But it's really a very long and time consuming process.

# [Conclusion](#toc.xhtml_s207a)

We jumped to supervised sentiment classification from the lexicon models as the lexicon models even though convenient are not data-specific and can be erroneous in some special cases. We tried with different models. Starting from logistic regression, assigning penalty changed it to lasso or ridge. The results were very good with these models. KNN and tree-based models need more hyper parameter tuning to provide better to best results or can also provide good results with boosting models. We also learned how to perform automated hyper-parameter tuning using the **`GridSearchCV`** library in Python. We can further leverage this result with the help of neural networks which we will be look at in the next chapter.

# [Questions](#toc.xhtml_s208a)

1.  **A supervised learning is where:**
    1.  Training data is not provided
    2.  Training data is not labeled
    3.  Training data is labeled
2.  **In a Regression model, we assume each variable is independent of each other:**
    1.  False
    2.  True
3.  **Which of the following is a penalty term:**
    1.  Lasso
    2.  n_neighbors
    3.  max_depth
    4.  n_estimators
4.  **Default value of n_neighbors is:**
    1.  10
    2.  5
    3.  2
5.  **What happens when a decision tree is hyper- parameter tuned?**
    1.  Training data is over fit to model
    2.  Training data is under fit to model
    3.  Model captures the pattern in the data

# [Answers](#toc.xhtml_s209a)

1.  **c**
2.  **a**
3.  **a**
4.  **b**
5.  **b**

# [Project](#toc.xhtml_s210a)

1.  Perform Grid Search and find the optimal parameters for the KNN classifier and fit the model using the same.

# [CHAPTER 7](#toc.xhtml_c07)

# [Text Classification Using Deep Learning](#toc.xhtml_c07)

# [Introduction](#toc.xhtml_s211a)

Deep learning is a subset of machine learning where learning is based on human brain-like models known as the neural nets. Most of the living organisms receive and process the information with the help of millions of inter-connected cells known as neurons. These neurons are present inside our brain and an attempt to replicate this complex structure of a human brain is known as the neural networks. *Andrew Ng* in his 2013 keynote talk explained deep learning as:

*Using brain simulations, hope to:*

*Make learning algorithms much better and easier to use.*

*Make revolutionary advances in machine learning and AI.*

*I believe this is our best shot at progress towards real AI*

![](images/Figure-7.1.jpg)

**Figure 7.1:** Performance of different algorithms vs. amount of data
(**Sources:** Why Deep Learning? Slide by Andrew Ng, all rights reserved.)

# [Structure](#toc.xhtml_s212a)

In this chapter, we will learn:

*   Basics of a neural network
*   A neural network for sentiment classification
*   A neural network with TF-IDF
*   The architecture of a neural network
*   Activation functions
*   Creating a neural network with the Word2Vec model
*   An artificial neural network
*   Sentiment analysis using LSTM
*   Comparing results of different models

# [Objectives](#toc.xhtml_s213a)

After studying this chapter, you should be to:

*   Understand the working of neural network in detail
*   Differentiate between various neural networks
*   Understand the working of LSTM
*   Learn about the different activation functions used widely in a neural network
*   Extend an example dataset to different models and observe how different models perform with the same data

But why do we try to replicate the functionalities of neurons?

The computers cannot understand even the simple things the human brain can understand with ease like identifying humans by face or understanding natural languages (speech or text). Although there are a lot of neural networks available, the simplest of all is the multilayer perceptron:

![](images/Figure-7.2.jpg)

**Figure 7.2:** Basic structure of a neural network

This multilayer perceptron contains three layers the Input, Hidden, and the Output Layers. These neurons are interconnected with different layers and these layers assign weights and biases to the inputs and handle linearity with the help of an activation function.

# [Learning about the Neural Networks](#toc.xhtml_s214a)

One of the most important features in the neural networks is that no matter how dirty or noisy the input data is, the neural network adjusts the weights and biases again and again until the correct class is predicted. This is known as the backpropagation.

During this training process, the labeled training set is processed over and over many times refining the weights every time:

![](images/Figure-7.3.jpg)

**Figure 7.3:** Flow of information in a neural network

Here, what happens is that each layer extracts the information from the input until the final layer makes a decision. What students feel very hard to understand is what exactly the layers do. So, we are not going to look at understanding the mathematics of neural networks instead just look at the high-level working of it.

# [Neural networks for sentiment classification](#toc.xhtml_s215a)

Recall, the logistic regression was the best performing classifier for the sentiment classification as we saw in the previous chapter. If the logistic regression could perform well then, the same applies for neural networks as well, because the logistic regression is nothing but a neural network without the hidden layer:

![](images/Figure-7.4.jpg)

**Figure 7.4:** Comparison of logistic regression vs. neural network

# [Neural networks with TF-IDF](#toc.xhtml_s216a)

This TF-IDF is something we have been seeing for quite some time now. But how will it perform with the neural networks? Let's find out. We will make use of the high-level encapsulation of Tensorflow. We will use **`keras`** because of the following advantages:

*   User-friendly
*   Easily scalable
*   Modular structure of the codes
*   Convenient error detection and correction

# [Installing libraries](#toc.xhtml_s217a)

Writing a small function to install necessary packages. There are many methods to perform. Let’s start with using a function to do this:

`import os`

`def package(package):`

`try:`

`import package`

`except ImportError:`

`print('Trying to Install required module')`

`cmd = 'python -m pip install '+package`

`os.system(cmd)`

`package('textsearch')`

`package('contractions')`

`package('tqdm')`

`!python -m spacy validate`

`!python -m spacy download en`

`package('emot')`

`package('emo_unicode')`

`package('emoji')`

`package('spacy')`

`package('en_core_web_sm')`

Using the same function to install the packages as used in the previous chapters which essentially checks whether the package is available or not and if it's not available, it installs it.

# [Importing libraries](#toc.xhtml_s218a)

The first step will always be to import packages:

`#General Libraries`

`import numpy as np`

`import pandas as pd`

`from Preprocess import text_pre_processor`

`import os`

`import warnings`

`from sklearn.utils.testing import ignore_warnings`

`from sklearn.exceptions import ConvergenceWarning`

`%matplotlib inline`

`warnings.filterwarnings("ignore", category=FutureWarning)`

`warnings.filterwarnings("ignore", category = ConvergenceWarning)`

`from sklearn.model_selection import train_test_split`

`from sklearn.feature_extraction.text import TfidfVectorizer`

`from tqdm import tqdm_notebook as tqdm`

`tqdm().pandas()`

`import multiprocessing`

`from sklearn import utils`

`## Model Evaluation`

`from sklearn.model_selection import cross_val_score`

`from sklearn.metrics import confusion_matrix`

`from sklearn.metrics import classification_report`

`#Deep learning libraries`

`seed = 6`

`np.random.seed(seed)`

`from keras.models import Sequential`

`from keras.layers import Dense, Dropout`

`from keras.layers import Flatten`

`from keras.layers.embeddings import Embedding`

`from keras.preprocessing import sequence`

`from keras.preprocessing.text import Tokenizer`

`from keras.preprocessing.sequence import pad_sequences`

`#Gensim`

`package('gensim')`

`import gensim`

`from gensim.models.word2vec import Word2Vec`

`from gensim.models.doc2vec import TaggedDocument`

# [Importing the dataset](#toc.xhtml_s219a)

**About the dataset:**

This dataset contains the product reviews and metadata from Amazon reviews spanning from May 1996 – Oct 2018.

Where,

*   **`index`**: This is the index number given to each review.
*   **`title`**: This is the title given to the review.
*   **`review`**: This is the review text.
*   **`sentiment`**: This is either 1 or 2.

Where 2 represents the positive sentiment and 1 represents the negative sentiment. We have already taken the labeled dataset so it would be easy to benchmark. This is the same dataset that we have been using for the previous two chapters.

Although there are a lot of product reviews available, we will take the electronics data reviews:

`dataset = pd.read_excel(r'Input/Electronics_data.xlsx')`

# [Pre-processings](#toc.xhtml_s220a)

Let us now perform some basic pre-processing that we saw in the previous chapters of this book (discussed in detail in *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml)*):

`#dropping all the null values`

`dataset = dataset.dropna()`

`#Removing accented characters, special characters, numbers, converting`

`text to lowercase, removing stop_words and performing text lemmetization`

`dataset['Reviews'] = dataset['Reviews'].apply(text_pre_processor)`

`def convert(data):`

`if data == 2:`

`return 1`

`if data == 1:`

`return 0`

`dataset['sentiment'] = dataset['sentiment'].apply(convert)`

# [Train, test, and validation set](#toc.xhtml_s221a)

We will split the dataset into train, test, and validation sets. Where the training set is the set in which the model will learn from, the validation set is the set which is not seen by the model but is used for tuning the hyper-parameters. For example, overfitting is one of the issues that can be found using this validation set. The final evaluation will be done in the test set.

`Splitting the data to fit accordingly (independent and dependent variables)`

`Test Train Val Split`

`x = dataset['Reviews']`

`y = dataset['sentiment']`

`x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2,`

`random_state=1)`

`x_train, x_val, y_train, y_val = train_test_split(x_train, y_train,`

`test_size=0.2, random_state=1)`

`x_train_tfidf, tfidf = tf(x_train)`

`x_test_tfidf = tfidf.transform(x_test)`

`x_val_tfidf = tfidf.transform(x_val)`

# [Performing TF-IDF](#toc.xhtml_s222a)

We will use TF-IDF here because of the rank importance it offers as the score. The **`tfidf`** score for any word is defined by:

*tf(w) * idf(w)*

Where *tf* is the term frequency of the word and *idf* is the inverse document frequency for the same (discussed in detail in *[Chapter 2: Text to Numbers](#c02.xhtml)*).

`def tf(data):`

`tfidf = TfidfVectorizer(ngram_range=(1, 2))`

`emb = tfidf.fit_transform(data)`

`return emb, tfidf`

`X_train_tfidf, tfidf = tf(x_train)`

`X_test_tfidf = tfidf.transform(x_test)`

# [Model building](#toc.xhtml_s223a)

Now, let us build the simple ANN model and fit it with the data. Before that, let us understand how the training works inside the neural network.

A simple neural network would consist of input neurons equal to no. of variables in data, as many as hidden neurons you want in hidden layer and finally no. of neurons in Output layer depending on the output you want to extract from the data (regression / classification problem).

![](images/Figure-7.5.jpg)

**Figure 7.5:** Working block of an entire neural network

Here, changing the weights of one node will change the output of the whole neural network. So, it becomes totally impossible to change the weights one by one. Hence, we begin with a naïve approach where we initially start with a random weight and keep changing the weights towards a good result.

# [Linear regression](#toc.xhtml_s224a)

As we saw a comparison between the logistic regression and the neural networks, it becomes important to understand the output working of the linear regression to understand that of the neural networks.

Let's say we have a dependent feature *y* and an independent feature *x*. The output of the prediction, that is, the dependent feature will be modeled by the expression:

*F(x) = m.x + b*

And the output graph looks like this:

![](images/Figure-7.6.jpg)

**Figure 7.6:** Graph of a line drawing between x and y axis

Where the m stands for the slope of the line and the b here is the y-intercept. If we have to use an optimization algorithm here, that would be to alter the slope and the y-intercept values continuously to find the best values as close as possible to *y*.

# [Increasing the dimensionality](#toc.xhtml_s225a)

When we were dealing with the linear regression, there was just one dimension. But when it comes to the neural networks, the dimensionality of the solution we are dealing with increases exponentially giving rise to the curse of dimensionality (which we will explain in some time):

There are 2 main parameters in a Neural Network, namely Weight and Bias.

![](images/Figure-7.7.jpg)

**Figure 7.7:** Bias and weights in a neural network

The formula not taking into account the bias becomes as follows:

![](images/c07eq-1.jpg)

Then, the total output of the neural network will be as shown in the following figure:

![](images/Figure-7.8.jpg)

**Figure 7.8:** Entire mathematical representation of neural network

Where in the equation that depicts the activation function say sigmoid only in the last layer and *W2* depicts the weight matrix before the output layer. This is called feed-forward in a neural network. Remember the result is still linear and is almost as good as a logistic regression. So, we add some non-linear to this, which means breaking the linear relationship between the *y* and *x* variables. We achieve this with the help of an activation function.

# [Activation functions](#toc.xhtml_s226a)

An activation function is the one that eliminates the linearity in the neural networks. We will look at different activation functions with their advantages and disadvantages:

| **Activation Function** | **Graph** | **Formula** | **About** |
| **Sigmoid** | ![](images/c07eq-2.jpg) | ![](images/c07eq-3.jpg) | The sigmoid is a non-zero activation function.This is a saturating activation function where for very large positive or negative values it saturates. |
| **Tanh** | ![](images/c07eq-4.jpg) | ![](images/c07eq-5.jpg) | The outputs are zero centered unlike sigmoid.The output still saturates for higher values in the red region.Tanh is preferred for non-linearity than Sigmoid. |
| **ReLu** | ![](images/c07eq-6.jpg) | ![](images/c07eq-7.jpg) | This is a non-saturating activation function.The main disadvantage with this function is that it is zero for negative values which could make the neurons die in some cases. |

**Table 7.1:** Comparison of different Activation functions we can use

Choose the type of Neural Network you want to fit your data to, mention the number of neurons in each layer and other parameter one by one.

`model1 = Sequential()`

`model1.add(Dense(64, activation='relu', input_dim=753939))`

`model1.add(Dropout(0.2))`

`model1.add(Dense(1, activation='sigmoid'))`

`model1.compile(optimizer='adam',`

`loss='binary_crossentropy',`

`metrics=['accuracy'])`

`model1.summary()`

The activation used for non-linearity here in the hidden layer is **`relu`** and the layer dropout is used to avoid overfitting here which intentionally turns off 20% of the neurons. And the activation function at the output layer is Sigmoid which is used for classification. Adam is an adaptive optimizer especially for the neural networks (to know further about Adam read **Adam: A Method for Stochastic Optimization**), loss is **`binary_crossentropy`** for binary classification and **`categorical_crossentropy`** for multi class classification. Metrics is accuracy as the class is balanced.

**Output**:

`_________________________________________________________________`

`Layer (type)                 Output Shape              Param #`

`=================================================================`

`dense_1 (Dense)              (None, 64)                48252160`

`_________________________________________________________________`

`dropout_1 (Dropout)          (None, 64)                0`

`_________________________________________________________________`

`dense_2 (Dense)              (None, 1)                 65`

`=================================================================`

`Total params: 48,252,225`

`Trainable params: 48,252,225`

`Non-trainable params: 0`

`_________________________________________________________________`

Recall this is the same 3 – layer model that we saw in the preceding example.

# [Model fitting](#toc.xhtml_s227a)

**Epoch, batch size, and iterations:**

Let's say we have a data with 1000 rows. 1 epoch is the full round of feed forward and backpropagation. If we assign the **`batch_size`** to be 200, then it would take 5 iterations to complete 1 epoch. Remember the higher the **`batch_size`** the greater the memory occupation:

`model1.fit(x_train_tfidf, y_train, validation_data=(x_val_tfidf, y_val),`

`epochs=5, batch_size=32, verbose=2)`

**Output**:

`Train on 31997 samples, validate on 8000 samples`

`Epoch 1/5`

`- 600s - loss: 0.4321 -` **`acc: 0.8230`** `- val_loss: 0.3247 -` **`val_acc: 0.8578`**

`Epoch 2/5`

`- 186s - loss: 0.0564 -` **`acc: 0.9849`** `- val_loss: 0.3530` **`- val_acc:`** `0.8544`

`Epoch 3/5`

`- 186s - loss: 0.0064 -` **`acc: 0.9991`** `- val_loss: 0.3719 -` **`val_acc: 0.8531`**

`Epoch 4/5`

`- 186s - loss: 0.0020 -` **`acc: 0.9997`** `- val_loss: 0.3869 -` **`val_acc: 0.8540`**

`Epoch 5/5`

`- 187s - loss: 9.5515e-04 -` **`acc: 0.9999`** `- val_loss: 0.4020 -` **`val_acc: 0.8531`**

Please note the simple neural network can give us a very good accuracy in the validation of 85.3% in the first attempt itself.

# [Cross – validation](#toc.xhtml_s228a)

You have to cross check the model output using a technique called Cross-Validation, where the train and test will be shuffled each time and check if the results are the same.

`score, acc = model1.evaluate(x_test_tfidf, y_test, batch_size=32)`

`#score here is the loss`

`print('Test score:', score)`

`print('Test accuracy:', acc)`

**Output**:

**`10000/10000 [==============================] - 45s 4ms/step`**

**`Test score: 0.39069525314569475`**

**`Test accuracy: 0.8602`**

`predictions = model1.predict_classes(x_test_tfidf)`

`labels = ['negative', 'positive']`

`print(classification_report(y_test, predictions))`

`pd.DataFrame(confusion_matrix(y_test, predictions), index=labels,`

`columns=labels)`

**Output**:

**`   precision    recall   f1-score   support`**

**`           0       0.87       0.85      0.86       4889`**

**`           1       0.86       0.88       0.87       5111`**

**`    accuracy                             0.86      10000`**

**`   macro avg       0.86       0.86       0.86      10000`**

**`weighted avg       0.86       0.86       0.86      10000`**

**`  negative positive`**

**`negative 4143  746`**

**`positive 638  4473`**

Given that we have also performed with the test set the results are quite promising when compared to that of the other ML models, an accuracy of 86%.

# [Neural networks with word2vec:](#toc.xhtml_s229a)

Since we already have the data pre-processed and ready, let's use the same done earlier for this model as well.

# [Data splitting](#toc.xhtml_s230a)

Before we create word vectors, let us first split the text into words and then create a word2vec model and then obtain word vectors from the same:

`def split_data(data):`

`result = []`

`for t in data:`

`result.append(t.split())`

`return result`

`#concatenating train, val and test data to create a word2vec model`

`x_total = pd.concat([x_train,x_val,x_test])`

`total_w2v = split_data(x_total)`

# [Creating a Word2Vec model](#toc.xhtml_s231a)

Let's now create a skip-gram **`word2vec`** model and then create word vectors using the same:

`sg = Word2Vec(sg=1, size=100, negative=5, window=2, min_count=2,`

`workers= 8, alpha=0.065, min_alpha=0.065)`

`#Building dictionary using the set of words that we just split`

`sg.build_vocab([x for x in tqdm(total_w2v)])`

Here, we will build a word2vec skip-gram model which is of 100 dimensions:

*   **`window`**: The frame that we give for the vector of a particular word to be affected by the presence of other words. Less the window better the results.
*   **`Sg`**: Sg stands for the skip gram (refer *[Chapter 2, Text to Numbers](#c02.xhtml)*, for more details).
*   **`Workers`**: This is used to train the model with multi threads (faster training).
*   **`min_count`**: This ignores all words with the total frequency lower than this.
*   **`alpha`**: This is the initial learning rate.
*   **`min_alpha`**: This is the minimum point up to which the learning rate can drop after training.

# [Word2Vec model fitting](#toc.xhtml_s232a)

We then fit the data to the model using the following code:

`sg.train(utils.shuffle([x for x in tqdm(total_w2v)]),`

`total_examples = len(total_w2v), epochs=6)`

The preceding code is for training for 6 epochs.

# [Creating word vectors](#toc.xhtml_s233a)

Using the skip gram model we have created, we can find the vectors for each word as follows:

**`sg.wv['read']`**

**Output**:

**`array([-0.1937362,  0.3990455,  0.0850077, -0.272696 , -0.07830252,`**

**`-0.23962064, -0.09726249, -0.02105474,  0.1689831, -0.26478764,`**

**`0.11108225,  0.07444373,  0.00601773,  0.20556577, -0.13986683,`**

**`0.2714207,  0.3283642,  0.25141707,  0.48971176, -0.6011156,`**

**`0.01686779, -0.09632193,  0.11754029,  0.42225716,  0.20130464,`**

**`0.02463281,  0.03690429,  0.3936893,  0.16756882,  0.10034031,`**

**`-0.10323804,  0.16661695, -0.10064546,  0.2685299, -1.0251167,`**

**`0.0459257,  0.6711724, -0.21779144, -0.04114356, -0.3616217,`**

**`0.24996646,  0.1496649,  0.12941362,  0.3587408, -0.07591052,`**

**`-0.12557231, -0.787246 , -0.22578818, -0.27236223,  0.08932468,`**

**`-0.10549225, -0.43866402, -0.20253597, -0.1539268,  0.15079021,`**

**`-0.16032937, -0.13345096,  0.29142833,  0.00404773,  0.38294435,`**

**`0.05836251,  0.01285728, -0.13500537, -0.37669122, -0.1151268,`**

**`-0.3247245, -0.13049076,  0.31171608, -0.591815 , -0.27563733,`**

**`-0.43477  ,  0.58140224,  0.00778078, -0.6150938, -0.31234258,`**

**`0.35757193,  0.11826501, -0.31800795,  0.51072454, -0.3777032,`**

**`-0.23316053, -0.27777487, -0.3462714, -0.4034308,  0.39627716,`**

**`0.42543477, -0.18727864,  0.35531563, -0.26892292, -0.05950779,`**

**`0.06533433, -0.08285447,  0.19028175, -0.21378762, -0.46301672,`**

**`0.2897615,  0.38549647,  0.30845392,  0.22701745, -0.15376629]`**

**`dtype=float32)`**

Let us see how many word vectors are can we created from our data. We will use a small `for` loop to store our complete data.

`embeddings_index = {}`

`for w in sg.wv.vocab.keys():`

`embeddings_index[w] = sg.wv[w]`

`print('Found %s word vectors.' % len(embeddings_index))`

**Output**:

`Found 32445 word vectors.`

# [Padding sequences](#toc.xhtml_s234a)

Before feeding in the data into the model, padding is a pre-processing step where we make all the rows of the text equal in length by adding 0's. All the rows will be of length of the row with maximum number of words:

`length = []`

`for x in x_train:`

`length.append(len(x.split()))`

`maxlength = max(length)`

`print("The max length among the rows are:",maxlength)`

**Output**:

**`The max length among the rows are: 139`**

To perform padding, we will make use of the **`pad_sequence`** function from **`keras`**:

`#Padding the train data`

`x_train_w2v = pad_sequences(sequences, maxlen=maxlength)`

`print('Shape of data tensor:', x_train_w2v.shape)`

**Output**:

**`Shape of data tensor: (31997, 139)`**

The padding procedure is repeated in Validation data also to maintain uniformity. By doing this we ensure both training and testing data are in same range of values.

`#Padding the validation data`

`sequences_val = tokenizer.texts_to_sequences(x_val)`

`x_val_w2v = pad_sequences(sequences_val, maxlen=maxlength)`

`print('Shape of data tensor:', x_val_w2v.shape)`

**Output**:

**`Shape of data tensor: (8000, 139)`**

# [ANN model building](#toc.xhtml_s235a)

Before we build the model, let us start building the weights for the model. These weights are essentially embedding for all the words in the training dataset:

`#Setting the maximum number of words`

`num_words = 100000`

`#creating a dummy matrix with all zeros of dimension 100`

`embedding_matrix = np.zeros((num_words, 100))`

`#preparing the weight matrix`

`for word, i in tokenizer.word_index.items():`

`#we take a total of 1,00,000 words in the weights not more than that`

`if i >= num_words:`

`continue`

`#Getting the embeddings from the words from the sg model we built`

`embedding_vector = embeddings_index.get(word)`

`if embedding_vector is not None:`

`embedding_matrix[i] = embedding_vector`

**Model declaration:**

Once pre-processing is done, we can create a neural network model and fit it to our data. The neural network that we will be using here is a Sequential model. Let us give the inputs needed for building a neural network from scratch.

`model_w2v = Sequential()`

`e = Embedding(100000, 100, weights=[embedding_matrix],`

`input_length=maxlength, trainable=True)`

`model_w2v.add(e)`

`model_w2v.add(Flatten())`

`model_w2v.add(Dense(256, activation='relu'))`

`model_w2v.add(Dense(1, activation='sigmoid'))`

`model_w2v.compile(loss='binary_crossentropy', optimizer='adam',`

`metrics=['accuracy'])`

`model_w2v.summary()`

We have initialized an embedding layer for the model with the weights as the vectors from the training dataset. This layer is a very flexible layer and can be used in different ways which are as follows:

*   This layer can be saved as a stand-alone layer where it can used in a different model altogether.
*   It can be used in a model like this where it leans from together with the model.
*   It can also be used for transfer learning purposes.

Flatten is used to flatten the input. For example, if flatten is applied to the layer having the input shape as (**`batch_size, 2,2`**), then the output shape of the layer will be (**`batch_size, 4`**) (as given in the Keras official documentation).

For example:

`model = Sequential()`

`model.add(Conv2D(64, (3, 3),`

`input_shape=(3, 32, 32), padding='same',))`

`# now: model.output_shape == (None, 64, 32, 32)`

`model.add(Flatten())`

`# now: model.output_shape == (None, 65536) #64*32*32`

**Output**:

**`_________________________________________________________________`**

**`Layer (type)                 Output Shape              Param #`**

**`=================================================================`**

**`embedding_5 (Embedding)      (None, 139, 100)          10000000`**

**`_________________________________________________________________`**

**`flatten_3 (Flatten)          (None, 13900)             0`**

**`_________________________________________________________________`**

**`dense_7 (Dense)              (None, 256)               3558656`**

**`_________________________________________________________________`**

**`dense_8 (Dense)              (None, 1)                 257`**

**`=================================================================`**

**`Total params: 13,558,913`**

**`Trainable params: 13,558,913`**

**`Non-trainable params: 0`**

**`_________________________________________________________________`**

# [Model fitting](#toc.xhtml_s236a)

We then fit the model we have built with the data that we have after padding:

`model_w2v.fit(x_train_w2v, y_train, validation_data=(x_val_w2v, y_val),`

`epochs=5, batch_size=32, verbose=2)`

**Output**:

**`Train on 31997 samples, validate on 8000 samples`**

**`Epoch 1/5`**

**`- 6s - loss: 0.4391 - acc: 0.7915 - val_loss: 0.3925 - val_acc: 0.8204`**

**`Epoch 2/5`**

**`- 6s - loss: 0.2131 - acc: 0.9156 - val_loss: 0.4662 - val_acc: 0.8131`**

**`Epoch 3/5`**

**`- 6s - loss: 0.0628 - acc: 0.9788 - val_loss: 0.6633 - val_acc: 0.8071`**

**`Epoch 4/5`**

**`- 6s - loss: 0.0102 - acc: 0.9978 - val_loss: 1.0037 - val_acc: 0.8073`**

**`Epoch 5/5`**

**`- 6s - loss: 0.0028 - acc: 0.9995 - val_loss: 1.1432 - val_acc: 0.8033`**

We have still got a better result than the other machine learning models 81% on the validation set. This is the very simple implementation of the word embeddings with neural network and we have let it this way for the readers to understand.

# [Cross-validation](#toc.xhtml_s237a)

Once we have created the model, we need to evaluate the model. To ensure the model shows consistent performance, let us apply the Cross-Validation technique.

`score, acc = model_w2v.evaluate(x_test_tfidf, y_test, batch_size=32)`

`#score here is the loss`

`print('Test score:', score)`

`print('Test accuracy:', acc)`

**Output**:

**`10000/10000 [==============================] - 0s 41us/step`**

**`Test score: 1.103556968009472`**

**`Test accuracy: 0.806`**

To validate the results, there are many parameter. But we will check the result using confusion matrix and classification report. These parameters accurately give us how many were incorrectly predicted and correctly predicted.

`predictions = model_w2v.predict_classes(x_test_w2v)`

`from sklearn.metrics import confusion_matrix, classification_report`

`labels = ['negative', 'positive']`

`print(classification_report(y_test, predictions))`

`pd.DataFrame(confusion_matrix(y_test, predictions), index=labels,`

`columns=labels)`

**Output**:

**`              precision    recall  f1-score   support`**

**`   0       0.79      0.82      0.81      4889`**

**`   1       0.82      0.79      0.81      5111`**

**`   accuracy                           0.81     10000`**

**`  macro avg       0.81      0.81      0.81     10000`**

**`weighted avg       0.81      0.81      0.81     10000`**

**`negative positive`**

**`negative 4028  861`**

**`positive 1066  4045`**

The results however are not better than the ANN with TFIDF but still better for a very basic model. Always remember the more the complexity of the model the more parameters you will have to tune. Because here the performance of the ANN model also depends on the hyper – parameters used in the word2vec + and ANN.

# [Sentiment analysis using LSTM](#toc.xhtml_s238a)

Consider the following sentence:

*“I was born in India and I have been learning Tamil for 23 years ……………………………… I am very fluent in ________.”*

Here, to predict what comes in the blank, the model needs to understand the context of the previous sentences and predict Tamil. What lacks in the normal neural network is the memory. The normal neural does not have a memory unit while the LSTM has a very reliable memory unit with 3 gates for the proper functioning of it. The input gate, the forget gate, and the output gate:

![](images/Figure-7.9.jpg)

**Figure 7.9:** Block diagram of a single LSTM layer

*T – Tanh function, – Sigmoid function, + - Pointwise addition, X – Pointwise multiplication*

These three gates help us with retaining a very long memory to help us find with the context. Anyhow we will not be going deep into the working of the LSTM. The forget gate decides what to remember and what not to remember; recall the output from the sigmoid is always 0 or 1\. If the output from the sigmoid is 0, it forgets and if the output from the sigmoid is 1 it remembers.

# [Importing the dataset](#toc.xhtml_s239a)

The first step is to read the data using ‘read_excel’. Next we will perform use pre-processing techniques on the data

`dataset = pd.read_excel(r'Input/Electronics_data.xlsx')`

# [Pre-processings](#toc.xhtml_s240a)

Let us now perform some basic pre-processing that we saw in the previous chapters of this book (discussed in detail in *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml)*):

`#dropping all the null values`

`dataset = dataset.dropna()`

`#Removing accented characters, special characters, numbers, converting #text to lowercase, removing stop_words and performing text lemmetization`

`dataset['Reviews'] = dataset['Reviews'].apply(text_pre_processor)`

`def convert(data):`

`if data == 2:`

`return 1`

`if data == 1:`

`return 0`

`dataset['sentiment'] = dataset['sentiment'].apply(convert)`

# [Data splitting and padding](#toc.xhtml_s241a)

We will split the dataset into train, test, and validation sets after performing padding to the dataset:

`x = dataset`

`y = dataset['sentiment']`

`# Use the Keras tokenizer`

`tokenizer = Tokenizer(num_words=max_features)`

`tokenizer.fit_on_texts(x['Reviews'].values)`

`# Pad the data`

`X = tokenizer.texts_to_sequences(x['Reviews'].values)`

`X = pad_sequences(X, maxlen=maxlen)`

`x_train, x_test, y_train, y_test = train_test_split(X, y, test_size=0.2,`

`random_state=1)`

`x_train, x_val, y_train, y_val = train_test_split(x_train, y_train,`

`test_size=0.2, random_state=1)`

# [LSTM model building](#toc.xhtml_s242a)

Now that our data is ready. Let us now build a LSTM neural network and give all the necessary parameters step by step.

`model = Sequential()`

`model.add(Embedding(max_features, embedding_size, input_length=maxlen))`

`model.add(Dropout(0.25))`

`model.add(LSTM(lstm_output_size))`

`model.add(Dense(1))`

`model.add(Activation('sigmoid'))`

`model.compile(loss='binary_crossentropy',`

`optimizer='adam',`

`metrics=['accuracy'])`

`model.summary()`

**Output**:

**`_________________________________________________________________`**

**`_________________________________________________________________`**

**`Layer (type)                 Output Shape              Param #`**

**`=================================================================`**

**`embedding_1 (Embedding)      (None, 2000, 128)         2560000`**

**`_________________________________________________________________`**

**`dropout_1 (Dropout)          (None, 2000, 128)         0`**

**`_________________________________________________________________`**

**`lstm_1 (LSTM)                (None, 70)                55720`**

**`_________________________________________________________________`**

**`dense_1 (Dense)              (None, 1)                 71`**

**`_________________________________________________________________`**

**`activation_1 (Activation)    (None, 1)                 0`**

**`=================================================================`**

**`Total params: 2,615,791`**

**`Trainable params: 2,615,791`**

**`Non-trainable params: 0`**

**`_______________________________________________________`**

This is a very basic LSTM model with the input as the embedding layer, dropout layer to avoid overfitting, which intentionally switches off 25% of the neurons. Finally, the output layer is as follows:

`print('Train...')`

`model.fit(x_train, y_train,`

`batch_size=batch_size,`

`epochs=epochs,`

`validation_data=(x_val, y_val))`

**Output**:

`Train`**`...`**

**`Train on 31997 samples, validate on 8000 samples`**

**`Epoch 1/5`**

**`31997/31997 [==============================] - 3618s 113ms/step - loss: 0.4163 - acc: 0.8088 - val_loss: 0.3763 - val_acc: 0.8319`**

**`Epoch 2/5`**

**`31997/31997 [==============================] - 3210s 100ms/step - loss: 0.2745 - acc: 0.8875 - val_loss: 0.3913 - val_acc: 0.8307`**

**`Epoch 3/5`**

**`31997/31997 [==============================] - 3222s 101ms/step - loss: 0.1966 - acc: 0.9233 - val_loss: 0.4468 - val_acc: 0.8240`**

**`Epoch 4/5`**

**`31997/31997 [==============================] - 3218s 101ms/step - loss: 0.1038`** `- acc: 0.9617 - val_loss: 0.6313 - val_acc: 0.8150`

The results are pretty good for a very basic LSTM model with a validation accuracy of 82%. Let's see the accuracy with test.

# [Cross-validation](#toc.xhtml_s243a)

In the previous segment, we have built a neural network We have built a LSTM model, now let us apply cross – validation technique and check the results of the model !

`score, acc = model.evaluate(x_test, y_test, batch_size=batch_size)`

`print('Test score:', score)`

`print('Test accuracy:', acc)`

**Output**:

**`10000/10000 [==============================] - 272s 27ms/step`**

**`Test score: 0.6061482572197914`**

**`Test accuracy: 0.8264`**

The score here is the loss in the test dataset. And the accuracy here is ~83%. As we can see just a very basic LSTM could give us very good results:

`predictions = model.predict_classes(x_test)`

`from sklearn.metrics import confusion_matrix, classification_report`

`labels = ['negative', 'positive']`

`print(classification_report(y_test, predictions))`

`pd.DataFrame(confusion_matrix(y_test, predictions), index=labels,`

`columns=labels)`

**Output**:

**`       precision    recall  f1-score   support`**

**`    0       0.84      0.80      0.82      4889`**

**`    1       0.82      0.85      0.83      5111`**

**`accuracy                           0.83     10000`**

**`  macro avg       0.83      0.83      0.83     10000`**

**`weighted avg       0.83      0.83      0.83     10000`**

**`negative positive`**

**`negative 3907  982`**

**`positive 754  4357`**

# [Comparison of results](#toc.xhtml_s244a)

The following table shows the results of various models of same dataset:

| **Model** | **Train acc** | **Val acc** | **Test acc** |
| ANN + TfIdf | 99.9 | 85.31 | 86.02 |
| ANN + W2V | 99.95 | 80.33 | 80.6 |
| LSTM | 96.17 | 81.53 | 82.64 |

**Table 7.2:** Comparing our results for different models for the same dataset

# [Conclusion](#toc.xhtml_s245a)

The neural networks give us better results than the most of the machine learning models. The neural networks were able to take up and leverage the score using very basic models we built. Although TF-IDF with ANN gave us very good results than the other models, it is because of the complexity involved in the other models (both w2v and LSTM) which needs better hyper parameter tuning to give better results. In the next chapter, we will look at building a recommendation system using NLP techniques.

# [Questions](#toc.xhtml_s246a)

1.  **As the amount of data increases, Deep Learning model fails to perform well.**
    1.  False
    2.  True
2.  **The shape of output layer is**
    1.  Same as input layer
    2.  Only one
    3.  Depends on the problem
3.  **The neural network continuously adjusts the weights and bias to predict the output class correctly, this is termed**
    1.  Feed Forward Network
    2.  Back Propagation
    3.  Under Fitting
4.  **Which is not an activation function?**
    1.  ReLU
    2.  eLu
    3.  Tanh
    4.  Adam
5.  **What is the optimum number of hidden layers in a neural network?**
    1.  2
    2.  5
    3.  Depends on the problem

# [Answers](#toc.xhtml_s247a)

1.  **a**
2.  **c**
3.  **b**
4.  **d**
5.  **c**

# [CHAPTER 8](#toc.xhtml_c08)

# [Recommendation Engine](#toc.xhtml_c08)

# [Introduction](#toc.xhtml_s248a)

Here is another example to describe the power of NLP. The recommendation system is one of the advanced NPL applications, as today the entire world has migrated to online sales and services, and they play a major role in online selling and digital marketing.

# [Structure](#toc.xhtml_s249a)

In this chapter, we will discuss the following topics:

*   Introduction to a recommender system
*   Applications of a recommender system
*   Classification of a recommendation system
    *   Simple rule-based
    *   Content-based
    *   Collaborative-based filtering
        *   User-based filtering
        *   Item-based filtering
*   Extracting TF-IDF features
*   Computing pairwise document similarity
*   Building a movie recommender
*   Advantages of a recommendation system

# [Objective](#toc.xhtml_s250a)

After studying this chapter, you should be able to:

*   Understand the concept of a recommender system
*   Learn about the various applications of a recommender system
*   Classify the various types of a recommender system
*   Extracting TF-IDF features from our example dataset
*   Computing a pairwise document similarity
*   Build a recommender system for our example dataset
*   List the various advantages of a recommender system

The recommendation system recommends the end user with the product or service that he/she probably likes, so that the user may get what he/she likes without spending much time on searching for that with reduce information overload by retrieving the most relevant information and services from a huge amount of data. The key feature of the recommendation system is to identify the user/customer interest through his actions on the particular site or through similar customers and provide them more personalized suggestions that enable a good relationship bond between the vendor and customer:

![](images/Figure-8.1.jpg)

**Figure 8.1:** A screen showing recommendations from popular online website

For example, let us consider an online shopping site; assume a customer has ordered a mobile phone once he is ready to purchase the mobile. Their recommendation system recommends the customer with related products like ear phones, power bank, screen guard, mobile cases, etc. which reduces the time for the customer in searching for those products and that internally increase the sales for that particular online store and allows them to provide a more personalized service to the customers.

Thus, undoubtedly a recommendation system increases the revenue of the seller as it increases the number of items per order. The recommendation may be based on the item or it may be with reference to similar customers who have brought that particular product; however, we will see this in detail in this chapter.

# [Applications](#toc.xhtml_s251a)

The recommendation system is used in almost all the online services. Some of them are explained as follows:

*   **Online shopping**: Almost all the online shopping sites are using recommendation systems in order to maintain a good customer relationship management chain for the business. They understand the customer behavior and recommends them similar products of their interest and convince them to buy additional products along with the one that they need, which increases the profit for the seller.
*   **E-learning**: In online course offering sites, it's used to suggest similar courses to the students based on their stream or interest that reduces a lot of time in searching the relevant course.
*   **Social media**: In social media, we may get friend suggestions based on our college, office or mutual friends that help in connecting with people faster, especially when there are multiple profiles with the same name.
*   **Online entertainment**: Online movies and music apps engage their customers with their applications through the suggestions, thus saving a lot of time on searching the movie/music that probably he/she would like. The suggestions may be on different things like genre, director, composer, singer, etc. which allows the user to enjoy the other movies that belong to the same genre.
*   **Solution recommender**: For certain electronic gadgets, the companies are using recommendation systems to suggest trouble shooting methods for their products so that the customer can solve their issues themselves quickly.

Apart from the above mentioned ones, recommendation system are playing a remarkable role in e-governance, online gaming, customer support services, banking, etc.

# [Classification of a recommendation system](#toc.xhtml_s252a)

There are three main classifications of a recommendation system which are as follows:

*   Simple rule based
*   Content based
*   Collaborative based

These methods are explained in-depth in the following sections.

# [Simple rule-based recommenders](#toc.xhtml_s253a)

Typically, it is based on specific global metrics and thresholds like movie popularity, global ratings, etc. Irrespective of the user, the system will recommend the movie based on their rating or popularity which is above the threshold. For example, in case of a movie recommendation system, the user will be recommended with the new released or top rated movies irrespective of his interest. This is because of the movies might be above the threshold on the rating set by the system.

# [About the dataset](#toc.xhtml_s254a)

This dataset contains the movie details where,

*   **index**: This is the index number given to each review.
*   **title**: This contains the title of the movies.
*   **vote average**: This is the average star the movie acquired out of 10.
*   **vote count**: This is the total number of votes for the movie.
*   **popularity**: This describes the popularity of the movie.
*   It has 4800 rows

# [Installing and loading necessary libraries](#toc.xhtml_s255a)

The basic and necessary libraries are installed. There are many methods to import, which ae discussed in detail in *[Chapter 1: Basic Text Preprocessing Techniques](#c01.xhtml)* (please refer if necessary).

`import pandas as pd`

`import numpy as np`

# [Importing the dataset](#toc.xhtml_s256a)

Here, we will use the movie details dataset to build our recommendation system:

`Dataset=pd.read_csv('movies_data.csv')`

# [Building a simple rule-based recommendation system](#toc.xhtml_s257a)

Let us first calculate the average movie rating from the given movie list:

`Avg = dataset['vote_average'].mean()`

`print(Avg)`

**Output**:

**`6.092171559442011`**

Now, let's set an threshold on the vote count to filter such that only the top 10% of the highest voted movies is required:

`# Calculate the minimum number of votes required to provide #recommendation`

`threshold = dataset['vote_count'].quantile(0.90)`

`print(threshold)`

`# Filter out the records based on the threshold values`

`qualified_movies = dataset.copy().loc[dataset['vote_count'] >= threshold]`

`qualified_movies.shape`

**Output**:

**`1838.4000000000015`**

**`(481, 5)`**

Here, `quantile(0.90)` is similar to the one we saw in the box and whisker plot which allows only 90% above of the total vote count for calculation, which means the movies that have a vote count greater than or equal to 1838.4 vote counts will be taken for recommendation; it is found that there are 481 movies above the threshold, but we need to recommend only the top 10 movies . So let us further simplify this in order to produce a better recommendation.

# [Weighted ratings calculation](#toc.xhtml_s258a)

Compute the weight of each document / movie (in this example). This weight column will be manipulated using other columns present in the data.

`# Function that computes the weighted rating of each movie`

`def weighted_rating(x, m=threshold, C=C):`

`a = x['vote_count']`

`b = x['vote_average']`

`# Calculation based on the IMDB formula`

`return (a/(a+m) * b) + (m/(m+a) * C)`

Here, for every filtered record, we will calculate some weighted rating using a formula which was adopted by one of the famous movie rating blogs.

# [Applying the calculation on the filtered records](#toc.xhtml_s259a)

Let us define a new column called “Score” and calculate its weight using the previously created function.

`# Define a new feature 'score' and calculate its value with`

`# weighted_rating()`

`qualified_movies['score'] = qualified_movies.apply(weighted_rating,`

`axis=1)`

Now, let's sort the movies based on the weighted average and let's take only top 10 movies:

`#Sort movies based on score calculated above`

`qualified_movies = qualified_movies.sort_values('score', ascending=False)`

`#Print the top 10 movies`

`qualified_movies[['title', 'vote_count', 'vote_average', 'score']].`

`head(10)`

**Output**:

![](images/Figure-8.2.jpg)

**Figure 8.2:** A dataframe displaying the title of top 10 rated movies with their count, average vote and score (based on weighted rating)

Thus, these top 10 movies are calculated periodically based on the threshold and weighted calculation and these movies were recommended to all the users based on their ratings.

This is how many online movie applications recommend irrespective of the users, which is based on some global metrics like popularity or rating.

# [Content based](#toc.xhtml_s260a)

In order to provide recommendations personally for each user, we can go with the content-based method. As the name suggests, here the system will provide its recommendation based on the content .Content metadata of the product is used here to generate recommendations:

![](images/Figure-8.3.jpg)

**Figure 8.3:** Flow of content-based filtering (Recommender System)

Here, the system will monitor the behavior of the user and provide recommendations based on that metadata. For example, let us consider an online movie application like Netflix or Amazon prime. Now, let us assume a 20-year-old user is searching for a movie like *Avengers*. In that case, the system thinks that the user is more fascinated and likes super hero-oriented movies. Hence, the system suggests similar movies which are based on the similar interpretation. So the user will likely be getting recommendations like *Iron man*, *Captain America*, *Tho*r, *Black Panther,* etc.

Let us consider the same scenario but this time it is a 10-year-old kid searching for Minion, so probably he will be recommended to watch *Toy story*, *Finding Nemo*, *The Lion King*, etc. You may have a question what happens when a 10-year-old kid searches for *Avengers*, the answer is he/she will also get the same recommendations as a 20-year-old user.

So here, irrespective of the age, the user will be getting recommendations based only on the description of the movies. Sometimes, they may have a track on the user history in which case much more relevant recommendations can be obtained.

Let us implement the same using NLP.

# [Using document similarity](#toc.xhtml_s261a)

Here, we will recommend based on the similarity in the description, i.e., the system recommends the movies that have similar description, the more similar description highly they are recommended.

The similarity is identified using cosine similarity. Here, you will build your own recommender system. We will use the following pipeline:

*   Text pre-processing
*   Feature engineering
*   Document similarity computation
*   Find top similar movies
*   Build a movie recommendation function

# [About the dataset](#toc.xhtml_s262a)

This dataset contains the movie details where:

*   **index**: This is the index number given to each review.
*   **title**: This contains the title of the movies.
*   **tagline**: This provides some small taglines for a particular movie.
*   **overview**: This is an overview of the movie.
*   **popularity**: This describes the popularity of the movie.
*   It has 4800 rows

# [Installing and loading necessary libraries](#toc.xhtml_s263a)

To use TF-IDF vector, cosine-similarity we need to first import them from the standard. Since we are dealing with language (text) we need to we other packages too which are listed below.

`!pip install textsearch`

`!pip install contractions nltk.download('punkt')`

`nltk.download('stopwords')`

`import nltk`

`import pandas as pd`

`import re`

`import numpy as np`

`import contractions`

`import nltk`

`from sklearn.metrics.pairwise import cosine_similarity`

`from sklearn.feature_extraction.text import TfidfVectorizer`

Here, the **`cosine_similarity`** from **`sklearn`** is used to identify the similarity among the documents. **`TfidfVectorizer`** is used to calculate the weights for each word in the document.

**Cosine similarity**: It is used to calculate a numeric score to denote the similarity between two text documents. It is independent on the magnitude and relatively easy and fast to calculate the distance. Mathematically, it is defined as follows:

![](images/Figure-8.4.jpg)

**Figure 8.4:** Cosine similarity formula

# [Importing the dataset](#toc.xhtml_s264a)

Here, we use the movie details dataset to build our recommendation system:

`df = pd.read_csv('movies_data.csv')`

# [Some pre-processing](#toc.xhtml_s265a)

Let us now perform some basic pre-processing that we saw in the previous chapters of this book:

`df.tagline.fillna('', inplace=True)`

`df['description'] = df['tagline'].map(str) + ' ' + df['overview']`

`df.dropna(inplace=True)`

`df = df.sort_values(by=['popularity'], ascending=False)`

`df.head()`

**Output**: We will try to create a new column, **`description`** which simply combines our **`tagline`** and **`overview`** column:

![](images/Figure-8.5.jpg)

**Figure 8.5:** Viewing first few records after performing some basic pre-processing on the data

Here, we will combine the column **`tagline`** and **`overview`** of each record and put them into a new column called **`description,`** and we will arrange the dataset based on the popularity.

We will define a function to perform the following:

*   Convert text to lowercase and remove special characters/whitespaces
*   Remove stop words
*   Expand contractions

While dealing with language text, we need to load the stop words dictionary from nltk corpus for English language. Also, we need to perform some pre-processing on our text:

`stop_words = nltk.corpus.stopwords.words('english')`

`def normalize_document(doc):`

`# lower case and remove special characters\whitespaces`

`doc = re.sub(r'[^a-zA-Z0-9\s]', '', doc, re.I|re.A)`

`doc = doc.lower()`

`doc = doc.strip()`

`doc = contractions.fix(doc)`

`# tokenize document`

`tokens = nltk.word_tokenize(doc)`

`#filter stopwords out of document`

`filtered_tokens = [token for token in tokens if token not in`

`stop_words]`

`# re-create document from filtered tokens`

`doc = ' '.join(filtered_tokens)`

`return doc`

`#applying the preprocessing function to the description field`

`norm_corpus = normalize_corpus(list(df['description']))`

# [Extract TF-IDF features](#toc.xhtml_s266a)

Now, let us calculate the weights for each word in the preprocessed data in order to check how often each word is repeated in the particular document. Note that the document here refers to a single record of the description field. Here is a function to extract TF-IDF features:

`def tf_idf_extaction(text):`

`tf = TfidfVectorizer(ngram_range=(1, 2), min_df=2)`

`tfidf_matrix = tf.fit_transform(text)`

`return tfidf_matrix`

# [Computing pairwise document similarity](#toc.xhtml_s267a)

The following function allows us to perform the cosine similarity with the **`tf_idf`** matrix which is obtained with the preprocessed data:

`def cosine_similarity(tfidf_matrix):`

`doc_similarity= cosine_similarity(tfidf_matrix)`

`doc_sim_df = pd.DataFrame(doc_similarity)`

`return doc_sim_df`

# [Building a movie recommender](#toc.xhtml_s268a)

Now, let us write a function to perform the recommendation with the TF-IDF matrix and cosine similarity.

The following function will provide top 5 recommendations when the movie title and document similarity is given which is obtained after executing the function **`cosine_similarity()`**:

`def movie_recommender(movie_title,doc_similarity):`

`# find movie id`

`movie_index = np.where(movies_list == movie_title)[0][0]`

`# get movie similarities`

`movie_similarities = doc_similarity.iloc[movie_index].values`

`# get top 5 similar movie IDs`

`similar_movie_indices = np.argsort(-movie_similarities)[1:6]`

`# get top 5 movies`

`similar_movies = movies_list[similar_movie_indices]`

`# return the top 5 movies`

`return similar_movies`

Now, let us apply the TF-IDF feature extraction function and cosine similarity on the preprocessed data:

`tfidf_matrix = tf_idf_extaction(norm_corpus)`

`doc_sim_df = cosine_similarity(tfidf_matrix)`

`doc_sim_df.head()`

Measure of each movie and its relational score wrt all other movies (documents in general). This gives us an overall understanding of the entire data (corpus)

![](images/Figure-8.6.jpg)

**Figure 8.6:** Finding the similarity b/w each movie in our record and displaying only top 5 records

Now, the document similarity number is created for each record in the dataset using which the distance between the documents will be calculated.

Now, let us apply and check the recommendation system with a movie title and then obtain the document similarity data frame. So when a movie title is given, the distance from the given movie description to all other records in the description will be calculated and the nearest 5 records movie titles will be recommended.

Let us check this with an example:

`movie_recommender('Jurassic World',doc_sim_df)`

**Output**:

`array(['Jurassic Park', 'Jurassic Park III', 'The Lost World: Jurassic`

`Park', "National Lampoon's Vacation 'Vacation'], dtype=object)`

In the preceding example, the recommendation system calculates the distance from the record **`Jurassic World`** and takes the nearest 5 movie titles. It is found that all of them may have similar movie descriptions (the description field of all these 6 may have common words) and it is found that most of them are similar to **`Jurassic World`**.

Let us try again with another example:

`movie_recommender('Harry Potter and the Chamber of Secrets',doc_sim_df)`

**Output**:

`array(['Harry Potter and the Goblet of Fire', 'Harry Potter and the Prisoner of Azkaban', 'Harry Potter and the Order of the Phoenix', 'Harry Potter and the Half-Blood Prince',`

`"Harry Potter and the Philosopher's Stone"], dtype=object)`

Here, we can see that the result is pretty much close to our input. All the 5 recommendations were different chapters of **`Harry Potter`**. Thus, the document similarity based method not always gives a fine result since it recommends based on the similarity, even though the movies are similar but if the description is different, they won't provide that one to the recommendation.

# [Using word embedding](#toc.xhtml_s269a)

In the preceding example, we used document similarity to generate recommendation. Now, let us try the same with Word embedding techniques. Here, we will use the FastText model and train it on our corpus.

# [FastText](#toc.xhtml_s270a)

The FastText model was first introduced by Facebook in 2016 as an extension and supposedly for the improvement of the vanilla Word2Vec model. FastText is a framework for learning word representations and also performing robust, fast, and accurate text classification. The Word2Vec model typically ignores the morphological structure of each word and considers a word as a single entity.

The FastText model considers each word as a bag of character n-grams. For example, let take the word **`where`**. We will add special boundary symbols **`< and >`** at the beginning and end of words. This enables us to distinguish prefixes and suffixes from other character sequences. Taking the word where and **`n=3`** (tri- grams) as an example, it will be represented by the character n-grams: **`<wh, whe, her, ere, re>`** and the special sequence **`<where>`** represents the whole word. Note that the sequence, corresponding to the word **`<her>`** is different from the tri-gram her from the word where.

Let us leverage **`genism`** to build our embedding:

`from gensim.models import FastText`

`tokenized_docs = [doc.split() for doc in norm_corpus]`

`ft_model = FastText(tokenized_docs, size=300, window=30,`

`min_count=2,workers=4, sg=1, iter=50)`

Here, the **`min_count`** parameter decides the min frequency of the words to be taken into account. In this case, it would take the words that are repeated at least twice in the document; the workers parameter specifies the number of threads to train the model, iter – number of iterations to be performed.

# [Generate document-level embeddings](#toc.xhtml_s271a)

Word embedding models provides an embedding for each word in order to use them in our model we need to flatten it or need to use sequential models. A simpler approach is to average all word embeddings for words in a document and generate a fixed-length document level embedding.

The following function is used to generate a vector for each word and to generate a fixed length document array:

`ft_model = FastText(tokenized_docs, size=300, window=30,`

`min_count=2,workers=4, sg=1, iter=50)`

`def averaged_word2vec_vectorizer(corpus, model, num_features):`

`vocabulary = set(model.wv.index2word)`

`def average_word_vectors(words, model, vocabulary, num_features):`

`feature_vector = np.zeros((num_features,), dtype="float64")`

`nwords = 0.`

`for word in words:`

`if word in vocabulary:`

`nwords = nwords + 1`

`feature_vector = np.add(feature_vector, model.wv[word])`

`if nwords:`

`feature_vector = np.divide(feature_vector, nwords)`

`return feature_vector`

`features = [average_word_vectors(tokenized_sentence, model,`

`vocabulary, num_features) for tokenized_sentence in corpus]`

`return np.array(features)`

Applying the preceding function to the same movie dataset:

`doc_vecs_ft = averaged_word2vec_vectorizer(tokenized_docs, ft_model, 300)`

`doc_vecs_ft`

![](images/Figure-8.7.jpg)

**Figure 8.7:** Creating word embedding for the same dataset and printing it (n-dimensional array)

Now, generate the same cosine similarity as we did earlier but now with the obtained FastText vectors:

`#cosine similarity`

`doc_sim = cosine_similarity(doc_vecs_ft)`

`doc_sim_fasttext_df = pd.DataFrame(doc_sim)`

`doc_sim_fasttext_df.head()`

**Output**:

![](images/Figure-8.8.jpg)

**Figure 8.8:** Cosine similarity for the same dataset and displaying only top 5 records

Applying the function:

`movie_recommender('Iron Man', doc_sim_fasttext_df)`

**Output**:

`array (['Iron Man 2','Avengers: Age of Ultron','Steel','Batman Begin s 'Iron Man 3'], dtype=object)`

It is found that the fasttext method produces better efficiency than the document similarity method.

# [Collaborative-based](#toc.xhtml_s272a)

In this method, the recommendation is made based on the actions of similar users or similar items and metadata is not required to generate recommendations. Here, the user/items are separated into categories and recommendations are made based on the category:

![](images/Figure-8.9.jpg)

**Figure 8.9:** Flow of Collaborative Filtering (Source: heartbeat.fritz.ai)

The collaborative method can be further classified into 2 types, which are explained in the following sections.

# [User-based](#toc.xhtml_s273a)

In this type of model, the model recommends items to the users are based on the interest of similar users:

![](images/Figure-8.10.jpg)

**Figure 8.10:** Example of user-based recommender system

For example, let us assume a 20-year-old user A. The user orders from an online food delivery app, by analyzing the behavior of similar users. User B who shares similar food interests with that of user A probably will get recommendations of what a similar user B has ordered before. So here, the system recommendation is based on the behavior of similar users.

# Item-based

Here, the system recommends an item which may be similar to the item that the user is interested in. That is, most likely people have both the items together:

![](images/Figure-8.11.jpg)

**Figure 8.11:** Example of an item-based recommender system (Source: Medium)

For example, let us consider user 1, user 2, and user 3\. User 1 brought an orange, apple, and a banana. User 2 brought an orange and apple. So when we see, this orange is liked by both the users, the apple is also liked by both of them, but the banana is liked by user 1 alone.

So, when a new user 3 brought an apple, the system recommends him/her to buy an orange since it has major likes. Thus, the recommendation is made based on the similar item, how people have rated it in the past.

The following figure shows a better understanding between the 2 classifications:

![](images/Figure-8.12.jpg)

**Figure 8.12:** Comparison of user and item based recommender system (Source: Medium)

Let us build a collaborative recommendation system based on the item.

# [About the dataset](#toc.xhtml_s274a)

Here, we will use 2 data sets: one with the movie title and the other one with the ratings for the respective movies from the first dataset.

*   **index**: This is the index number given to each review.
*   **title**: This contains the title of the movies.
*   **item_id**: This provides a unique ID for each movie dataset 2.
*   **item_id**: This provides a unique ID for each movie.
*   **user_id**: This is the user who rated the particular movie.
*   **rating**: This is the rating of each movie.

# [Installing and loading necessary libraries](#toc.xhtml_s275a)

The basic library packages are installed. There are many ways to install, which are discussed in detail in *[Chapter 1, Basic Text Preprocessing Techniques](#c01.xhtml).*

`import pandas as pd`

`import numpy as np`

# [Importing the dataset](#toc.xhtml_s276a)

Next step will be to read the data using '**`read_csv`**'. After that, we will immediately have a look at the first few rows of data.

`dataset = pd.read_csv('file.tsv', sep='\t')`

`movie_titles = pd.read_csv('Movie_Id_Titles.csv')`

`dataset.head()`

`movie_titles.head()`

Viewing the first 5 rows of the first dataset (rating of respective movies) read in the previous step:

![](images/Figure-8.13.jpg)

**Figure 8.13:** Importing the dataset and viewing its head

Viewing the first 5 rows of the second dataset (titles of movies) read in the previous step:

![](images/Figure-8.14.jpg)

**Figure 8.14:** Importing “movie_titles” and viewing its head

Now, let us merge these two datasets together based on their respective **`item_id`**:

`merged = pd.merge(df, movie_titles, on='item_id')`

`merged.head()`

**Output**:

![](images/Figure-8.15.jpg)

**Figure 8.15:** Merging both the previous dataframe based on “item_id”

Now, let us calculate the number of rating and the mean rating for each movie:

`ratings = pd.DataFrame(merged.groupby('title')['rating'].mean())`

`ratings['num of ratings'] = pd.DataFrame(merged.groupby('title')`

`['rating'].count())`

`ratings.head()`

**Output**:

![](images/Figure-8.16.jpg)

**Figure 8.16:** Calculating the no. of rating and mean rating for each movie

Let's understand how different users have rated different movies, using the pivot table:

`movie_matix = merged.pivot_table(index ='user_id', columns ='title',`

`values ='rating')`

`movie_matrix.head()`

**Output**:

![](images/Figure-8.17.jpg)

**Figure 8.17:** Forming a pivot table out of our previous dataframe

Let us find the correlation of the movie that the user is interested in; for instance, let us assume it to be Star wars:

`user_movie_ratings = movie_matrix['Star Wars (1977)']`

`similar_movies = moviemat.corrwith(user_movie_ratings)`

`corr_of_movie = pd.DataFrame(similar_movies, columns =['Correlation']) corr_of_movie.dropna(inplace = True)`

So here the correlation of all other movies with respect to the movie **`Star Wars (1977)`** is calculated; the highly correlated movie will be highly recommended.

Now, it's time to test our model:

`corr_of_movie.sort_values('Correlation', ascending = False).head(10)`

`corr_of_movie = corr_of_movie.join(ratings['num of ratings'])`

`corr_of_movie.head()`

`corr_of_movie[corr_of_movie['num of ratings']>100].`

`sort_values('Correlation', ascending = False).head()`

In the preceding code, the movies that have number of ratings greater than 100 is filtered in order to ensure that it had been liked by a large number of people. At least more than 100 people had rated that movie and the records are sorted based on the correlation and top 10 movies are recommended to the user.

**Output**:

![](images/Figure-8.18.jpg)

**Figure 8.18:** Most rated movies and no. of people who have rated that movie put together in a dataframe

Thus, using the collaborative-based method, we can create more personal recommendations for the user.

# [Advantages of a recommendation system](#toc.xhtml_s277a)

There are various advantages on using a recommendation system, which are as follows:

*   In online shopping, the recommendations increase the number of items per order with the personalized recommendation.
*   Engage the user with the application; they can get their interested item without going into search after search.
*   Attracts the user by providing the relevant contents.
*   On providing the relevant content, they reduce the huge data load on searching content on the lump of data and internally reduce the time of the user for searching the relevant content.
*   It makes way to build a good customer relationship management to the firm by converting the customers to their clients.
*   In case of product solutions, the customer can himself troubleshoot the problem with recommended solutions without the intervention of the support guy.
*   It reduces the work where no or less human intervention is required.

# [Conclusion](#toc.xhtml_s278a)

In this chapter, we saw what a recommender system is and its application. We saw how most of the online shopping, social media, etc. extensively uses a recommendation system nowadays. We also briefly saw how to find the similarity between different documents using methods like TF-IDF and its drawbacks. We extended this knowledge to a practical dataset and found similarity between two datasets. We also learned collaborative based filtering. In the upcoming chapters, we will try to understand what machine translation is and how it works. Like how we do in all other chapters, we will extend our study with the help of a practical example dataset.

# [Questions](#toc.xhtml_s279a)

1.  **A Recommendation System is an example of**
    1.  Machine learning algorithm
    2.  Deep learning algorithm
    3.  Information filtering
2.  **Which of the following is not an example of a Recommendation System?**
    1.  E-learning
    2.  Social media
    3.  Forecasting
3.  **A rule-based Recommendation System is based on**
    1.  Values greater than or lesser than a particular threshold
    2.  Comparing between different who use the same set of products
4.  **A major drawback of TF-IDF is**
    1.  Finding the similarity between two documents
    2.  Capturing the position in text semantics
5.  **FastText was introduced by whom and when?**
    1.  Google in 2016
    2.  Facebook in 2015
    3.  Google in 2014
    4.  Facebook in 2016

# [Answers](#toc.xhtml_s280a)

1.  **c**
2.  **c**
3.  **a**
4.  **b**
5.  **d**

# [CHAPTER 9](#toc.xhtml_c09)

# [Machine Translation](#toc.xhtml_c09)

# [Introduction](#toc.xhtml_s281a)

There are approximately 6,500 languages that have been spoken by people all over the world. From the period of evolution, humans used different ways to communicate, express the feeling, ideas, opinions, etc. Thus, the language has been blended with our day-to-day life.

In this diversity, it is not possible for each and every one of us to know multiple languages which may lead to lack of communication/understanding; this can be kicked off with the power of AI. The Machine Translation provides remarkable and more accurate translation from one language to another, thus simplifying the problem and uniting the people and ideas.

The Machine Translation is meant for converting the text from one language to another without any change in the meaning. Here, the sequence of characters of one language was fed into the model where the neural networks convert them into the destination language. Example: Google Translator, Microsoft translator, etc.

A simple example would be a word from one language being converted into another language. Here a French word is converted into English.

![](images/Figure-9.1.jpg)

**Figure 9.1:** Meaning of same word in two different languages

# [Structure](#toc.xhtml_s282a)

In this chapter, we will discuss the following topics:

*   Introduction to machine translation
*   Application of machine translation
*   Types of machine translators
*   Readily available libraries for translation
*   Sequence-to-sequence modeling
*   Model building using LSTM

# [Objectives](#toc.xhtml_s283a)

After studying this chapter, you should be able to:

*   Understand the concept of machine translation
*   Learn about various applications of machine translation
*   Implement machine translation using some readily available libraries
*   Understand Sequence-to-sequence modeling
*   Build a model to translate using LSTM (as we have used LSTM in this chapter)

# [Application](#toc.xhtml_s284a)

The **Machine Translation** (**MT**) has a vast application in our day-to-day life, which are as follows:

*   **Education**: Machine Translation has replaced the conventional dictionary books to refer to the meaning of the word. It has saved a lot of time in searching where the student can get the meaning in a fraction of second.
*   **Health care**: Machine Translation has made way for communicating between the doctor and patient that extend the boundaries of treatment.
*   **Software industries**: Some IT firms or professionals need to work with multilingual data. In such cases, Machine Translation enables them easy translation of a huge sum of data.
*   **E-commerce**: Sellers can extend their business across different nations through MT in their marketing.
*   **Travelling**: While travelling to places where there is no English language, MT allows us to click and translate sign boards, notices, navigations, etc. that provide ease of travelling experience.
*   **Literature**: Machine Translation enables the author to translate the books from one language to another in a short span as it would take many days or months when we translate manually.
*   **Business centers**: They use Machine Translation as a part of customer support to render their service to all their customers irrespective of their language; they also leverage Machine Translation to increase their productivity.
*   **E-governance**: In a multilingual country like India, Machine Translation plays a major role in creating awareness on government services and schemes and providing smooth and efficient service to all the citizens.

# [Types of MT](#toc.xhtml_s285a)

Machine translators are widely classified as 4 types, which are as follows:

*   **Rule-based Translator (RBT)**: They have built in linguistic rules or dictionaries for each pair of languages; the model requires a large set of rules. They use a set of grammatical rules to transfer the text from the source language to the target language. This type of MT allows the user to include his own dictionary in order to improve the efficiency of translation. The translation quality is good since they know grammatical rules. On the other hand, RBT wouldn't be able to handle corner cases due to which the overall quality is affected. We cannot comprehend and manually include exceptional/corner cases to our own dictionary.
*   **Statistical-Based Translator (SBT)**: Unlike Rule-Based Translator, they don't know grammar; it operates through a set of algorithms of different pairs of language and translates with most suitable matches.

Compared to Rule Based, they are faster and less expensive since we don't need any complex dictionaries, but the translation quality is much lesser than the rule-based:

| **RBT** | **SBT** |
| Uses pattern and linguistic rules. These rules vary from language to language. | Statistical-Based Translator induces linguistic rules from the text. So, only when the text is of good quality, our model will also be good. |
| Performs accurate translation since it takes the help of dictionaries | Accuracy of translation is lesser since they translate based on best matches |
| They keep track on grammar | They do not involve grammar |
| Makes use of lists and thesaurus. | Use statistics to induce thesaurus and find how similar words have similar context. |
| Use predefined terms to determines text and classify positive or negative. | Uses machine learning, above which performs some feature engineering to obtain weights |
| Can perform out of domain translation quite well. | Does not perform well in out of domain translation. |

**Table 9.1:** Comparison b/w Rule-based and Statistical-based Translator

The preceding tabulation compares rule based and statistical based translators.

*   **Hybrid**: This is a combination of both Rule and Statistical based. It works in both ways; either first the RBT translates it and SBT cross verifies that with the best match, or SBT finds the best matching pattern first and then RBT verifies that with its dictionaries.
*   **Neural Based Translators**: NBT uses Deep Learning Neural Networks to train the model to produce better translated text; they consume a lot of power so they will run on the graphics unit of the CPU.

The Google translator uses NBT to translate the text. Let us see how the Google Translator works. It first performs as SBT and undergoes any one of the following procedures:

*   **Direct**: It is used when either the source or target language is English or a huge amount of data needs to be translated. It translates directly from the source to the target language
*   **Pivot:** It is used when there is a translation from one language to another via English and with small quantities of data.

The current Google translator translates accurately to and from English, but it struggles with less familiar languages and uncommon words. However, in NBT, the accuracy of translation is pretty much improved.

# [Readily available libraries](#toc.xhtml_s286a)

The Machine Translation is associated with 2 main things. They are language detection and translation. For this, there are some readily available libraries which can be used instantly for translating the text.

Some commonly used language detection libraries are TextBlob, Fasttext, LangDetect, etc.

# [TextBlob](#toc.xhtml_s287a)

It is powered by Google Translator; they provide much accurate detection and translation of the text. Let us check this out with some sample foreign language:

`from textblob import TextBlob`

`b = TextBlob(`![](images/regional-1.jpg)`)`

`print(b.detect_language())`

`print(b.translate(to='en'))`

**Output**:

**`ko`**

**`Have a nice day`**

Thus, it accurately detects a Korean language and provides a much accurate translation. Since it is powered by Google Translator, it is capable of translating the most of the common familiar language. Let try out the same preceding text to translate in Hindi:

`b = TextBlob(`![](images/regional-1.jpg)`)`

`print(b.detect_language())`

`print(b.translate(to='hi'))`

**Output**:

**`ko`**

**`आपका दिन शुभ हो`**

Once again, we get an accurate translation by text blob. Let see how it processes a mixed text:

`b = TextBlob(`![](images/regional-1.jpg)`- - by author so that he can explain the concept to the user')`

`print(b.detect_language()) print(b.translate(to='en'))`

**Output**:

**`ko`**

**`Have a nice day--by author so that he can explain the concept to the user`**

So from this, we can say they detect the foreign language correctly and translate according to the specific language given by the user.

But there is a certain limitation with translation. The preceding free translation text blob will charge from you for every translation.

# [LangDetect](#toc.xhtml_s288a)

LangDetect is used to detect the language alone, unlike text blob you cannot translate the text using **`langdetect`**. The **`langdetect`** only provides decent language detection:

`from langdetect import detect`

`language = detect(`![](images/regional-1.jpg)`) language`

**Output**:

**`'ko'`**

The LangDetect currently supports 55 languages, and it's an open source. We can use as much as we can without any billing charge.

Let see how it detects the mixed text.

`language = detect("`![](images/p278.jpg) `by author -so that he can explain this about readers") language`

**Output**:

**`'en'`**

It is found that they detect the major language alone in the mixed text. In order to overcome this issue, we can use translation by Fasttext.

# [Fasttext](#toc.xhtml_s289a)

In order to overcome the mixed text detection problem, fasttext provides multiple language detection with the ratio based on how much the language was used in the text. It identifies 176 languages. It was developed by Facebook and it's free of cost:

`!pip install fasttext import fasttext`

`model = fasttext.load_model('lid.176.ftz')`

`print(model.predict('`![](images/p278.jpg) `by author -so that he can explain this to the readers', k=2)) # top 2 language`

**Output**:

**`((' label ta', ' label en'), array([0.96765792, 0.02626797]))`**

Here, you can see that they have detected the Tamil language which is 96% and English as 2%; this language ratio is based on the meaning and usage of the words of a particular language.

**`lid.176.ftz`** is the model which is compressed and has a size of about 917 kb and these models are trained with UTF-8 encoded data so it requires UTF-8 data as input in order to process the text.

The **`k`** parameter is used to mention the number of languages to be displayed based on their usage in the given text:

`print(model.predict(`![](images/regional-2.jpg)`))`

`- by author -so that he can explain this to the readers', k=3))`

**Output:**

**`((' label ta', ' label en', ' label hi'), array([0.9154889, 0.06153797, 0.01221824]))`**

Even though the text is a combination of 4 languages, the fastText has populated the top 3 languages based on their usage.

The fastText needs data free of HTML tags in order to detect the text:

| **Method** | **Flaw** | **Billing** | **Evaluation** |
| TextBlob | Fails to detect multiple languages in the mixed text.Huge billing cost compared to other methods. | It seems Text blob uses Google translator for detecting and translating the text.It costs $20 per million characters for detection and $20 per million characters for translation services. | Much accurate language translation. |
| LangDetect | The flaw with Lang detect is that if you try to run it on a text which is either too short or too ambiguous, you might get different results every time you run it. So, we can tell it as non-deterministic.The results are not always accurate even though they are working fine with HTML tags; for example, they have detected'Chinese' as 'German' while testing on the mixed text.Does not provide translation. | Free of cost | Decent accuracy |
| Fasttext | The model fails to detect when the data has some HTML tags.Apart from that, they provide accurate results as expected.But the main drawback is that there is no function to translate the given text. | Free of cost | On evaluation we could find 99% accuracyout of 500 records. |

**Table 9.2:** Comparison of different methods for translation along with drawbacks, performance, and cost

Apart from these prebuilt libraries, we can also build our own machine translator using LSTM neural networks as follows.

# [Sequence-to-sequence modeling](#toc.xhtml_s290a)

The sequence-to-sequence modeling takes an input sentence, converts them into sequences of words, and translates each word in the sequence into the target language:

Given below in figure is a small example in visual form how a text gets converted from one language to another.

![](images/Figure-9.2.jpg)

**Figure 9.2:** Block diagram of Seq-2-Seq model

They have inbuilt encoders and decoders which carry out the above-mentioned task. The encoder is one that converts the input sequence of words into numbers.

They are nothing but stacked recurrent units that accept each single unit of input sequence and collect information about that unit. This information is encapsulated into a vector and it is propagated forward which will become the input for the decoder.

The decoder is also a stacked recurrent network that takes the vector which is the other output of the encoder; thus the output of the encoder will be fed as the input for the decoder. This decoder predicts the respective words for the loaded vector at each unit output and combines these words to provide a meaningful phrase in the target language.

The below figure shows in simple terms the inside working of language translation using encoder and decoder components.

![](images/Figure-9.3.jpg)

**Figure 9.3:** Block diagram of an encoder and decoder

Let us try out the NBT to translate text from French to English using the sequence to sequence method.

# [About the dataset](#toc.xhtml_s291a)

The dataset contains the French text and its equivalent English translation dataset source: **[https://tatoeba.org/eng](https://tatoeba.org/eng)**

There are around 65k records in this dataset.

# [Installing and loading necessary libraries:](#toc.xhtml_s292a)

Before any coding, we need to import the necessary libraries:

`import string`

`import re`

`from numpy import array, argmax, random,take`

`import pandas as pd`

`from keras.models import Sequential`

`from keras.layers import Dense, LSTM, Embedding, RepeatVector`

`from keras.preprocessing.text`

`import Tokenizer`

`from keras.callbacks import ModelCheckpoint`

`from keras.preprocessing.sequence import pad_sequences`

`from keras.models import load_model`

`from keras import optimizers import matplotlib.pyplot as plt`

`%matplotlib inline`

`pd.set_option('display.max_colwidth', 200)`

# [Importing the dataset](#toc.xhtml_s293a)

Here, we are using French to English converted pair of data. Let us write a function to read our text file:

`# function to read raw text file`

`def read_text(filename):`

`# open the file`

`file = open(filename, mode='rt', encoding='utf-8')`

`# read all text`

`text = file.read()`

`file.close()`

`return text`

`data = read_text("fra.txt")`

`data`

![](images/Figure-9.4.jpg)

**Figure 9.4:** Reading data from a file along with its English meaning

This data is in the text format. Let us split this data into separate lines:

`# split a text into sentences`

`def to_lines(text):`

`sentence = text.strip().split('\n')`

`sentence = [i.split('\t') for i in sentence]`

`return sentence`

`fra_eng = to_lines(data)`

`fra_eng = array(fra_eng)`

Now, the text is split into individual lines and they are placed in an array.

# [Preprocessing](#toc.xhtml_s294a)

Let's do some preprocessing like removing the punctuation, converting to lower case, etc.

`# Remove punctuation`

`fra_eng[:,0] = [s.translate(str.maketrans('', '', string.punctuation))`

`for s in fra_eng[:,0]]`

`fra_eng[:,1] = [s.translate(str.maketrans('', '', string.punctuation))`

`for s in fra_eng[:,1]]`

`# convert text to lowercase`

`for i in range(len(fra_eng)):`

`fra_eng[i,0] = fra_eng[i,0].lower()`

`fra_eng[i,1] = fra_eng[i,1].lower()`

`Let us convert these texts to sequence:`

`#text to sequence conversion`

`# empty lists`

`eng_l = []`

`fra_l = []`

`# populate the lists with sentence lengths`

`for i in fra_eng[:,0]:`

`eng_l.append(len(i.split()))`

`for i in fra_eng[:,1]:`

`fra_l.append(len(i.split()))`

`length = pd.DataFrame({'eng':eng_l, 'fra':fra_l})`

Let's see how the length for both French and English varies using the histogram:

`length.hist(bins = 30)`

`plt.show()`

![](images/Figure-9.5.jpg)

**Figure 9.5:** Histogram plot for words used in both the languages

From the histogram, we can see that the maximum length of English text is 8 and for French is 10\. Now, the next step is tokenizing this sequence into small components:

`plt.show()`

`# function to build a tokenizer`

`def tokenization(lines):`

`tokenizer = Tokenizer()`

`tokenizer.fit_on_texts(lines)`

`return tokenizer`

`# prepare english tokenizer`

`english_tokenizer = tokenization(fra_eng[:, 0])`

`english_vocab_size = len(english_tokenizer.word_index) + 1`

`eng_text_length = 8`

`print('English Vocabulary Size: %d' % english_vocab_siz`

`# prepare french tokenizer`

`french_tokenizer = tokenization(fra_eng[:, 1])`

`french_vocab_size = len(fra_tokenizer.word_index) + 1`

`fra_text_length = 10`

`print('French Vocabulary Size: %d' % french_vocab_size)`

It is more important to pad our tokenized sequence in order to make all sequences of equal length:

`fra_text_length = 10`

`print('French Vocabulary Size: %d' % french_vocab_size)`

`# encode and pad sequences`

`def encode_sequences(tokenizer, length, lines):`

`# integer encode sequences`

`seq = tokenizer.texts_to_sequences(lines)`

`# pad sequences with 0 values`

`seq = pad_sequences(seq, maxlen=length, padding='post')`

`return seq`

Let us apply the train test split and apply padding technique to the train and test data to make sure the shape of the data remains constant.

`romsklearn.model_selection import train_test_split`

`# split data into train and test set`

`train, test = train_test_split(fra_eng, test_size=0.2, random_state = 12)`

`# prepare training data`

`train_X = encode_sequences(french_tokenizer, fra_text_length, train[:, 1])`

`train_Y = encode_sequences(english_tokenizer, eng_text_length, train[:, 0])`

`# prepare validation data`

`test_X = encode_sequences(french_tokenizer, fra_text_length, test[:, 1])`

`test_Y = encode_sequences(english_tokenizer, eng_text_length, test[:, 0])`

# [Model building (using LSTM)](#toc.xhtml_s295a)

Let us build a LSTM network to train our models. The **LSTM** (**Long Short-Term Memory**) is capable of remembering the past history and able to provide accurate translation from their learning history:

`# build NMT model`

`def define_model(input_vocab,output_vocab, input_timesteps,`

`output_timesteps,units):`

`model = Sequential()`

`model.add(Embedding(input_vocab,units,input_length=input_timesteps,`

`mask_zero=True))`

`model.add(LSTM(units))`

`model.add(RepeatVector(output_timesteps))`

`model.add(LSTM(units, return_sequences=True))`

`model.add(Dense(output_vocab, activation='softmax'))`

`return model`

Here, the embedding layers are constructed as the first layer of the network. They are created with 3 arguments:

*   **`Input_dim = Input vocab`**: This is the size of vocabulary in the input text.
*   **`Input_length = Input_timesteps`**: This is the length of the input sequence.

The purpose of the embedding layer is that it will preserve the context of the input sequence like conventional word embedding. The embedding layer requires an input in the form of a sequence of integers, such that each word is represented by a unique integer.

The embedding layer is initialized with random weights and it will learn the embedding for all the words in the training dataset. The output of the embedding layer will be a 2D vector with one embedding for each word in the input sequence.

The 2^(nd) layer is an LSTM layer with specified number of units; it is capable of acting like an encoder. The 3^(rd) layer is the **`RepeatVector`** layer which is used to repeat the input n times. Here, in our code each input is repeated specified **`output_timesteps`** times. For example, if **`RepeatVector(3)`** – it will repeat each input 3 times Thus, the output of this layer will be a 3D tensor of **`shape (num_samples, n, features)`**.

Again, the data is fed to a LSTM layer of the same unit created earlier; here, the return sequence is made true to provide the output for each step of the LSTM units. These LSTM units will act like a decoder where it passes the output of each LSTM units is fed as an input to the preceding one.

Now, finally a dense layer which produces an output 1D vector through each output vocabulary number of neurons and it has the Softmax activation function, in order to provide probability distribution over the target.

Now, let us pass the arguments to our models:

`# model compilation`

`model = define_model(french_vocab_size, english_vocab_size,`

`fra_text_length, eng_text_length, 512)`

`rms = optimizers.RMSprop(lr=0.001)`

`model.compile(optimizer=rms, loss='sparse_categorical_crossentropy')`

Here, we will use the RMS prop optimizer as it would be the best choice while working with the RNN network.

Sparse categorical cross entropy is used as a loss function because we can use the target as it is and there is no need for one hot encoding, if we do such encoding for this huge vocabulary size, it will consume a lot of system memory.

Now, it's time to train our model:

`filename = 'model.h1.24_jan_19'`

`checkpoint = ModelCheckpoint(filename, monitor='val_loss', verbose=1,`

`save_best_only=True, mode='min')`

`# train model`

`history = model.fit(trainX, trainY.reshape(trainY.shape[0],`

`trainY.shape[1],1),`

`epochs=30, batch_size=512, validation_split = 0.2, callbacks=[checkpoint], verbose=1)`

Here, we will use the function **`ModelCheckpoint()`** to save the model that provides low validation loss. Here, we will use the batch size of 512 for 30 epochs, 20% as validation split such that 80% is used for training the data and 20% for the validating purpose.

**Output**:

![](images/Figure-9.6.jpg)

**Figure 9.6:** Process bar showing accuracy, val_loss for each epoch in a LSTM neural network

Now, let's see how our model predicts the test data. First, we will load the saved model and find the predictions for the text data:

`#conv sequence back to words`

`model = load_model('model.h1.24_jan_19')`

`predicted = model.predict_classes(testX.reshape(`

`(testX.shape[0],testX.shape[1])))`

Now, let us convert the sequence back into the words, the predicted outputs are in integers, so it is necessary to convert them back into the words:

`#conv sequence back to words def get_words(n, tokenizer):`

`for word, index in tokenizer.word_index.items():`

`if (index == n):`

`return word`

`return None`

Converting the predictions into the target text (English):

`predicted_text = []`

`for i in predicted:`

`dummy = []`

`for j in range(len(i)):`

`t = get_words(i[j], english_tokenizer)`

`if j > 0:`

`if (t == get_words(i[j-1], english_tokenizer)) or (t == None):`

`dummy.append('')`

`else:`

`dummy.append(t)`

`else:`

`if(t == None):`

`dummy.append('')`

`else:`

`dummy.append(t)`

`predicted_text.append(' '.join(dummy))`

Now, let us see how our model has translated the French language:

`prediction = pd.DataFrame({'actual' : test[:,0],`

`'predicted' : predicted_text})`

`prediction.sample(10)`

**Output**: Now that we have trained our neural network using the training data, let us look at how the model performs with test data:

![](images/Figure-9.7.jpg)

**Figure 9.7:** Predicting new test data

It is found that the sequence to the sequence model has provided a descent result; it has few improper translations too. For example: **`we were alone`** was predicted as **`we were not happy`**.

The result can be further improved with tuning the hyper parameters. Thus, this model can be used for simple translation, however, with a larger dataset and tuning the hyper parameter of the encoder and decoder we are able to provide much accurate translations.

# [Conclusion](#toc.xhtml_s296a)

The Machine Translation is used to convert a text from one language to another without any change in the meaning. Machine Translation is mainly classified as Rule Based, Statistical Based, Hybrid and Neural based. Rule Based Translation have built in dictionaries and SBT operates through set algorithms of different language pairs. Hybrid is a combination of both Rule Based Translation and Statistical Based Translation. Machine Translation involves language detection and translation. TextBlob, Langdetect, and FastText are some pre-trained models. Textblob is powered by Google Translator and FastText is created by Facebook.

TextBlob provides both language detection and translation. We can build our own Machine Translation using neural networks using sequence to sequence modeling. Here, the stack of LSTM will act as an encoder and another stack of LSTM will act as a decoder

Machine Translation accepts a sequence of fixed length sequences of words as input and provides a fixed length sequence of words as an output in the target language. The encoder is one that converts the input sequence of words into numbers, such that it assigns a unique integer to each word in the sequence. The output of the encoder is passed to the decoder which predicts the respective words for the loaded vector at each unit output and combines these words to provide a meaningful phrase.

# [Exercise](#toc.xhtml_s297a)

Now, it's your turn to build your own Machine Translation model with Deep learning Neural Networks. You can see different translated language datasets from here **[http://www.manythings.org/anki/](http://www.manythings.org/anki/)**.

Choose any dataset of your choice and try to tune the hyper parameters like batch size, epoch, and number of LSTM units, etc. to get a much accurate translation.

# [Questions](#toc.xhtml_s298a)

1.  **Machine Translation is all about**
    1.  Translating one language to machine language
    2.  Translating one language to another
2.  **Process of converting the input sequence of words into numbers is carried out by**
    1.  Decoder
    2.  Encoder
3.  **Full form of LSTM is**
    1.  Long Short Term Machine
    2.  Latent Semantic Term Machine
    3.  Long Short Term Memory
4.  **TextBlob package provides**
    1.  Only language detection
    2.  Only translation
    3.  Both language detection and translation
    4.  None of the above
5.  **FastText**
    1.  Pre – Trained models
    2.  Neural Networks
    3.  A pre-trained model based on neural network
    4.  Machine Learning algorithms

# [Answers](#toc.xhtml_s299a)

1.  **b**
2.  **b**
3.  **c**
4.  **c**
5.  **c**

# [CHAPTER 10](#toc.xhtml_c10)

# [Transfer Learning](#toc.xhtml_c10)

# [Introduction](#toc.xhtml_s300a)

In the previous chapters, we learned how to use machine learning algorithms and deep learning algorithms for solving text classification problems in detail. Before proceeding to learn more about transfer learning, let's discuss few drawbacks in them. Both ML and DL algorithms have been broadly used in solving almost every problem regardless of whether it is a right or a wrong approach.

In recent years, the neural network (DL) has proved to be extensively helpful in their ability to outperform ML algorithms. While neural networks are quite powerful, they have few limitations. As the algorithms use complex networks in DL, they try to learn high-level features from data and require high computational power than traditional ML algorithms. For the neural networks to learn deeply, huge amount of data is a necessity which is not available most time.

To place both ML and DL on a broader scale and compare, it purely depends on the problem scenario. In some cases, ML may outperform DL and vice versa. It purely depends on the ability to choose the algorithms correctly based on requirement. In a scenario, where we have just 50 records of data, which is definitely not enough data. In that case both ML and DL algorithms fail to learn from the training data; this is where we prefer transfer learning. We prefer it than the former two as Transfer Learning infuses the features of machine learning and deep learning. Transfer learning creates a model to be trained on generalized task (base model) and re-trained (fine-tuned) for the secondary task. The model improvises the learning in the second task based on the knowledge transferred from related tasks that have already been learned. Transfer learning makes use of learning (knowledge) from other trained resources and trains itself for the secondary or further tasks, which make it most popular today. In this chapter, we will look at few methods of transfer learning.

# [Structure](#toc.xhtml_s301a)

In this chapter, we will discuss the following topics:

*   What is the necessity of converting text into vectors?
*   Why Universal Sentence Encoder?
*   Universal Sentence Encoder
*   Why do we need a Transformer?
*   Transformer architecture
*   Drawbacks
*   Bidirectional Encoder Representation from Transformer (BERT)
*   What is the necessity of BERT?
*   The main idea behind BERT
*   Why is BERT so powerful?
*   BERT architecture
*   Pre-training tasks
*   Fine-tuning
*   Drawbacks

# [Objectives](#toc.xhtml_s302a)

After studying this chapter, you should be able to:

*   Understand the concepts of Universal Sentence Encoder
*   Discuss the Transformer Architecture
*   Implement Universal Sentence Encoder practically to a problem
*   Understand the working of the BERT model
*   Implementing BERT coding practically to a problem
*   Compare the two methods and appreciate the same

# [Universal Sentence Encoder](#toc.xhtml_s303a)

Let us now come back to the problem discussed in the introduction of this chapter, limited availability of training data available for most of the NLP tasks poses a challenge for most of the deep learning techniques. Tagging data for training involves really high costs. In this case, most of the deep learning models make use of transfer learning through word embeddings (discussed in *[Chapter 3: Word Embeddings](#c03.xhtml)*). If you recall, these word embeddings are used to leverage the advantage of preserving the context of the words in the text data. But what if there is a model that could even enhance the performance of the model with sentence-level encodings rather than the word-level embeddings.

A Universal Sentence Encoder encodes text to higher dimensional vectors that specifically target learning to NLP tasks. These two models convert the sentences in the text into embedding vectors. One model is based on transformers and the other is made from the **deep averaging network** (**DAN**).

# [Goal](#toc.xhtml_s304a)

The goal of the Universal Sentence encoder is to convert any input sentence into a sentence embedding vectors of 512-embeddings. This vector is generic and can be used to solve a wide range of NLP tasks and text classification is one of them. This also learns from its mistakes:

![](images/Figure-10.1.jpg)

**Figure 10.1:** Representation of an Encoder

A feedback is also given from the mistakes and updates the sentence embeddings. This neglects noise from the data and retains only the most important features of the text. There are two types of encoders proposed in the paper. One uses the transformer architecture and the second uses DAN.

# [What is a transformer and do we need it?](#toc.xhtml_s305a)

Any sentence in a language consists of many words and each word is established by the words around it. When a Recurrent Neural Network is applied to long sequences, it has a hard time remembering them. On the other hand, LSTM does a better work. Both consider words that have gone before the current word whereas the *self-attention layers model* the text by looking into both before and after the current word.

For example:

*He sat at the bank alongside the river.*

In general, the word bank denotes the meaning of a financial organization. But in above sentence, it does not convey that meaning. For us to fully understand a language, we need to process the whole sentence, with its contextual meaning and not just a particular word. This can be rectified by the transformer model (attention mechanism) as it looks at the subsequent words (both front and back). The encoder's self-attention in the transformer is parallelized and the sequential remains constant.

Before we delve into the technical understanding, let us understand in brief how a transformer model works. As the first step, the encoder extracts the feature in a way machine understands by converting them into encodings.

As the first step, the transformer generates an initial embedding/representation for each word. Then, using self-attention, it combines information from all the other words and creates a new representation for each word in the text. This step is repeated many times in parallel for each word, thus finally generating a new illustration (representation):

![](images/Figure-10.2.jpg)

**Figure 10.2:** Encoder module in a Transformer

We can observe that each sub-layer in the encoder has multi-head attention layers, and it protects the context of the text in both directions by using bi-directional self-attention. One side lined but the major part of the model is the positional encodings of different words. As we don't use **Recurrent Neural Networks** (**RNNs**) that can remember the sequence fed into the model, we need to give a relative position to every word in our sequence as it depends on the order of the elements. These positions are added to the n-dimensional vectors of each word.

An encoder is a layer which convert the language text into different components, where each component captures different information to be passed on to the decoder layer.

*   **Encoder**: The encoder consists of two layers; Self-attention and Feed-Forward Network. The encoder consists of n *identical layers*, each of which has two sub-layers. A residual connection around each of the sub-layer is implemented followed by a layer of normalization. The output of every sub layer will be as follows:

    *Output of each sub-layer = LayerNorm (x + Sublayer(x)), where Sublayer(x) = function implemented by the sub-layer itself.*

    ![](images/Figure-10.3.jpg)

    **Figure 10.3:** Encoder module in detail

    The encoder block consists of a Multi-Head Attention and Feed Forward Network.

*   **Embedding**: This is the first step. Each element (word) within the sequence is converted to the embedding vector. These impart a semantic meaning through a numerical way that's well understood by the neural network.
*   **Feed Forward Network**: One of the most significant layers in the block is the sequence of feed-forward networks. Each word is given its unique and own feed forward network. Each position (word) in the sentence is input to feed forward networks independent of other positions (words) in the sentence. To get a better picture of computation, a single feed forward layer per word in the sentence is computationally equal to having a recurrent neural network, except that these feed forward layers are independent of each other (parallel computation).

    The output along with element-wise addition of the word embeddings is divided by the root of sentence length, as shown in the following diagram:

    ![](images/Figure-10.4.jpg)

    **Figure 10.4:** Transformer in a Universal Sentence Encoder

    We have had a brief look at the purpose of transformer in a Universal sentence encoder. Now, we will see how to apply it to our sample data.

# [Deep Averaging Network (DAN)](#toc.xhtml_s306a)

Here, if you take a look the transformer encoder model, it would require higher memory and compute power as a result of the complexity in its architecture. The time complexity also varied highly with the length of the sentence so there came another variant, a simpler one for the encoder.

The input words are converted into their word embeddings, their embeddings along with the bi-grams are sent as input into 4 layers of DAN which gives the output of 512-D sentence embeddings:

![](images/Figure-10.5.jpg)

**Figure 10.5:** Flow chart of sentence embeddings

Since we only do feed–forward operations, the time complexity is linear in nature with respect to the length of the input but with a slight compromise in the accuracy than the transformer type encoders.

Let us now implement this version of the Universal Sentence Encoder as they would satisfy our running capability.

# [About the data](#toc.xhtml_s307a)

The data we are going to use today is created by a company called figure-eight and shared on their website here: **[https://appen.com/resources/datasets/](https://appen.com/resources/datasets/)**

The data we have here are tweets and the objective to classify whether the tweets here are talking about a real disaster or not. The prediction could give good results with machine learning and deep learning but consider the fact there could be sentences that are not always announcing a disaster but a metaphor. Take this sentence for example:

*“The guitarist was lit!!!”*

Here, the guitarist was not really set on fire but the usage of the word ‘lit' means he gave an excellent performance. This is clear to us, but will not be clear to a machine. So, to train that a machine understands this we will need a lot of data, which in this case is not available which brings us to transfer learning.

The Python version we use to run this code is Python 3.6.

**Importing and installing necessary libraries:**

`#preprocessing libraries`

`!pip install contractions`

`!pip install spacy`

`!python -m spacy download en_core_web_sm`

`!pip install emoji`

`!pip install textblob`

`!pip install beautifulsoup4 import numpy as np`

`import pandas as pd`

`#preprocessing techniques check chapter 2 from preprocess import text_`

`# pre_processor`

`from sklearn.model_selection import train_test_split`

`#Model library`

`!pip install tensorflow-hub`

`import tensorflow as tf`

`import tensorflow_hub as hub`

Let's check whether we have GPU there or not for further processing using the model:

`tf.test.is_gpu_available()`

**Output:**

**`True`**

The name of the device

`tf.test.gpu_device_name()`

**Output:**

**`'/device:GPU:0'`**

**Data reading and pre-processing:**

`dataset = pd.read_csv('dataset.csv') dataset.info()`

**Output:**

**`<class 'pandas.core.frame.DataFrame'> RangeIndex: 7613 entries, 0 to 7612 Data columns (total 2 columns):`**

**`# Column Non-Null Count Dtype`**

**`text 7613 non-null object`**

**`target 7613 non-null int64 dtypes: int64(1), object(1) memory usage: 119.1+ KB`**

# [Data pre-processing](#toc.xhtml_s308a)

The data is to some extent clean but we will still proceed towards applying our pre- processing function over the text column, just in case if some impurities were left, they would vanish:

`dataset['Text'] = dataset['text'].apply(text_pre_processor)`

**Building train and validation datasets:**

`reviews = dataset['Text'].values sentiments = dataset['target'].values`

`from sklearn.model_selection import train_test_split`

`train_reviews, val_reviews, train_target,`

`val_target = train_test_split(reviews, sentiments,`

`stratify=sentiments, test_size=0.2)`

`train_reviews.shape, val_reviews.shape`

**Output:**

**`((6090,), (1523,))`**

**Function to ingest the dataset:**

`BATCH_SIZE = 256`

`def data_ingestion_builder(X, y, train = False,`

`BATCH_SIZE = BATCH_SIZE):`

`if train:`

`fn = tf.estimator.inputs.numpy_input_fn({'text': X}, y,`

`batch_size= BATCH_SIZE, num_epochs=None, shuffle=True)`

`else:`

`https://corp-datainsight-sagemaker-dev-dz.notebook.eu-west-`

`2.sagemaker.aws/notebooks/Test/Universal_Sentence_encoder_Book.`

`ipynb#Build-Data- Ingestion-Functions`

`fn = tf.estimator.inputs.numpy_input_fn({'text': X}, y,`

`shuffle=False)`

`return fn`

Here, the batch size defines the number of examples to be present per batch for ingestion. And the function **`tf.estimator.inputs.numpy_input_fn`** returns functions as output which is a dictionary based on the features and targets as NumPy arrays.

**Function to train the model and return results:**

`MODULE= “https://tfhub.dev/google/universal-sentence-encoder/2”`

`#this is the universal sentence encoder module from tf-hub`

`#to monitor error tf.logging.set_verbosity(tf.logging.ERROR)`

`def convert_and_train(train_reviews, train_target, test_reviews,`

`test_target, MODULE=MODULE, num_classes = 2,`

`TOTAL_STEPS = 2000, STEP_SIZE = 500):`

`#calling the data ingestion fn`

`train_fn = data_ingestion_builder(train_reviews, train_target, train = True)`

`train_prediction = data_ingestion_builder(train_reviews, train_target)`

`test_prediction = data_ingestion_builder(test_reviews, test_target)`

`#Adding the sentence embeddings from universal sentence encoder`

`embedding_feature = hub.text_embedding_column(key='text', module_spec=MODULE, trainable=True)`

`dnn = tf.estimator.DNNClassifier(hidden_units=[512, 256],`

`feature_columns=[embedding_feature],`

`#adding the features`

`n_classes=num_classes, activation_fn=tf.nn.relu, dropout=0.1,`

`optimizer=tf.train.AdagradOptimizer(learning_rate=0.005))`

`#Train and Evaluation for each step from 0 to 2000`

`for step in range(0, TOTAL_STEPS+1, STEP_SIZE):`

`print('_'*100) print('step =', step)`

`dnn.train(input_fn=train_fn, steps=STEP_SIZE)`

`print('TRAIN_RESULT:', dnn.evaluate(input_fn=train_prediction))`

`print('VALIDATION_RESULT:', dnn.evaluate(input_fn=test_prediction))`

`return dnn`

`#calling the function with our train and test data`

`dnn = convert_and_train(train_reviews, train_target,`

`val_reviews, val_target)`

**Output**:

![](images/Figure-10.6.jpg)

**Figure 10.6:** Detailed performance report of our model

Since this is a binary class classification, we get a very detailed classification report on the model performance. As we can see, we get a good accuracy of 80% straight away without much data specific pre-processing. Let us not move on to BERT and see how the performance is there.

# [Bidirectional Encoder Representation from Transformer (BERT)](#toc.xhtml_s309a)

BERT is a very recent introduction (paper) which has provided us the-state-of-art results in many NLP tasks Published by researchers at Google AI language; its main outline is creating a bi-directional training of a transformer. When trained bi- directionally, the model has a deeper sense of the context in the language.

# [What is the necessity of BERT?](#toc.xhtml_s310a)

The most challenging aspect of any NLP problem is the deficit of training data. Despite the availability of enormous training data in general, if we want to categorize the training set to task—specific datasets, we need to segregate them into many sub-categories. After this segregation, we end up with only few hundred thousand odd human-labeled training datasets. Unfortunately, for the Deep Learning based NLP tasks; they require a much higher amount and can only have a significant accuracy or represent improvement only when trained with enormous dataset.

To overcome this shortcoming, researchers and scholars have come up with a technique for general purpose language representation with the help of unannotated text available on web (pre-training). These models can then be fine-tuned for smaller task-specific dataset. This method significantly increases the accuracy when compared to the model trained on small dataset for task specific from the scratch, thus drastically reducing the training data that we usually require.

# [The main idea behind BERT](#toc.xhtml_s311a)

To put it in basic terms, it works like a sort of a fill in the blank based on the context. For example, the girl went to the store and brought a pair of shoes. Most of the time, the model predicts pair and the rest of the times, it predicts‚ carton. Before the introduction of the BERT model, the direction of the flow of model is restricted to either left- right or left-right and right-left combined. By doing this, we will be able to predict the subsequent word, and then append it to the sequence. On the contrary, as the BERT model is bi-directionally trained, the model learns a deeper understanding of the context usage of words in the text compared to the previous uni-directional models.

# [Why is BERT so powerful?](#toc.xhtml_s312a)

The BERT rather than predicting the next word in the sequence masks a finite percent of words within the sequence randomly and tries to predict them. This is termed **Masked LM** (**MLM**). The reason why the BERT model is powerful is because instead of predicting the subsequent word in the sequence, the model accounts all words in the sequence and comes up with a deeper understanding of the context. To explain it more clearly, the usage of words in any language for that matter depends entirely on the context:

![](images/Figure-10.7.jpg)

**Figure 10.7:** BERT Architecture

Let's say we have two sentences: he is an avid book reader, and he went to book movie tickets along with his friend. In the two sentences, the word book incorporates a different meaning based on the context the word is used in. BERT analyses and learns this contextual meaning to differentiate between the same words used in different locations.

# [BERT architecture](#toc.xhtml_s313a)

There are two main variants of BERT available. The two mainly differs in the number of layers and parameter each possess, which makes one complex than the other.

*   BERT Base- 12 layers, 110 M parameters
*   BERT Large- 24 layers 340 M parameters

![](images/Figure-10.8.jpg)

**Figure 10.8:** Two BERT Variants

As the number of layers increase, the model can learn the nuances of the language w.r.t the context it is present.

# [Text processing](#toc.xhtml_s314a)

As an underlying model, BERT uses a transformer model. Before the input is passed on to the Encoder, together with the input embeddings and positional embedding (from the transformer) another embedding is also passed on which is named segment embedding.

This segment embedding layer has only 2 vector representations (0 and 1). Let's say we've a pair of sentence input together within the sequence. In that case, vector [0] is assigned to the initial sentence and vector [1] is assigned to the second sentence.

Combining the three embeddings together; it's input to the encoder module. The three embeddings are namely – Word Embedding, Positional Embedding and Segment Embedding.

The three embedding are part of encoder layer, i.e.-it is simply a vector that carries information about a particular word.

*   **Word embeddings** with shape (1, n, 768) representation of word vectors.
*   **Positional embedding** with shape (1, n, 768) representation of the position of one-word w.r.t other words in the sequence.
*   **Segment embedding** with shape (1, n, 768) representation to separate between paired input sequence.

![](images/Figure-10.9.jpg)

**Figure 10.9:** Three layers of embedding present in BERT

The reason BERT can learn from the text is due to the fact that it understands the words according to the context. In order to practice that the model by default masks words randomly, allow it to learn from the context.

# [Pre-training tasks](#toc.xhtml_s315a)

Now that we have seen the working of each layer of embedding, let us see in detail how BERT processes the sentence for prediction:

*   **Masked Language Model (MLM)**: The BERT model does not predict a word unless it is masked. To implement masking, a special Mask token is required for the model to train and predict the masked token. In most of the cases, random words in the sequence are masked. Overall, 80% of the time words, 10% of the time random words are replaced, 10% of the time words are left unchanged.
*   **Next Sentence Prediction**: The aim of Next Sentence Prediction is when given two sentences *A* and *B*, the model learns and applies whether *B* could be a continuation of *A* or is it just a random sentence. In case of a binary classification problem during the model training, 50% of the data contains two sequential sentences and the remaining of the training inputs consists of two random sentences chosen from the collection.

For the model to distinguish between the two sentences and also learn from them, they are embedded before the input to the encoder module. The various embeddings are mentioned in the preceding segment, namely, word embedding, positional embedding, and segment embedding.

To predict if the second sentence is the successor of the first one, the following step is performed. The entire sequence is input to the transformer model. The CLS output is transformed to a 2 x 1 vector employing a simple classification layer. The probability of **`IsNextSequence`** (Next Sentence Prediction) is calculated with softmax. During the training of the model, masked LM and next sentence prediction are trained together and aimed at reducing the combined loss function of the two methods.

Please note all the input sequences are headed by the [**`CLS`**] token and trailed by [**`SEP`**] which is a requirement. The Python version we use to run this code is Python 3.6.

**Importing and installing necessary libraries:**

`# official tokenization script created by the Google team`

`!wget --quiet` **`https://raw.githubusercontent.com/tensorflow/models/master/official/nlp/bert/token ization.py`**

`!pip install tensorflow`

`!pip install sentencepiece`

`!pip install tensorflow_hub import numpy as np`

`import pandas as pd import tensorflow as tf`

`from tensorflow.keras.layers import Dense, Input`

`from tensorflow.keras.optimizers import Adam`

`from tensorflow.keras.models import Model`

`import tokenization`

`%%time`

`module_url =` **`https://tfhub.dev/tensorflow/bert_en_uncased_L-24_H-1024_A-16/1`**

`bert_layer = hub.KerasLayer(module_url, trainable=True)`

`vocab_file = bert_layer.resolved_object.vocab_file.asset_path.numpy()`

`do_lower_case = bert_layer.resolved_object.do_lower_case.numpy()`

`tokenizer = tokenization.FullTokenizer(vocab_file, do_lower_case)`

**Output**:

**`CPU times: user 13.3 s, sys: 1.88 s, total: 15.2 s Wall time: 15.1 s`**

`#reading the data`

`dataset = pd.read_csv("dataset.csv") dataset.head()`

**Output**:

![](images/Figure-10.10.jpg)

**Figure 10.10:** Reading the dataset and having a heads-up

For the sake of demonstrating the performance of BERT, we are not going to do any pre-processing to the data and see what BERT could make from the dirty input.

**Functions to encode and build model:**

`def encode_text(data, tokenizer, max_len=512):`

`full_tokens = []`

`full_masks = []`

`full_segments = []`

`for text in data:`

`text = tokenizer.tokenize(text)`

`text = text[:max_len-2] input_sequence = ["[CLS]"] + text + ["[SEP]"] pad_len = max_len - len(input_sequence)`

`tokens = tokenizer.convert_tokens_to_ids(input_sequence) tokens += [0] * pad_len`

`masks = [1] * len(input_sequence) + [0] * pad_len #annotates real values segment_ids = [0] * max_len`

`full_tokens.append(tokens)`

`full_masks.append(masks)`

`full_segments.append(segment_ids)`

`return np.array(full_tokens), np.array(full_masks),`

`np.array(full_segments)`

`encode_text(dataset.text.values, tokenizer, max_len=160)`

`#tokenizing the data`

`train_input = encode_text(dataset.text.values, tokenizer, max_len=160)`

`train_labels = dataset.target.values`

`...,`

`[0, 0, 0, ..., 0, 0, 0],`

`[0, 0, 0, ..., 0, 0, 0],`

`[0, 0, 0, ..., 0, 0, 0]]))`

Defining the step by step process(i.e. - preprocessing) to be done:

*   This function takes in the text as input and converts it into tokens by using the Google tokenizer.
*   Adds [CLS] to mark the beginning and [SEP] to mark the end of the sequence.
*   Pads the sentences into an equal length.
*   We specify masks to highlight the real tokens from the padding ones to the model.
*   Padding to bring the text to the same size.

**Model building:**

`def build_model(bert_layer, max_len=512):`

`input_word_ids = Input(shape=(max_len,), dtype=tf.int32, name="input_word_ids")`

`input_mask = Input(shape=(max_len,), dtype=tf.int32, name="input_mask")`

`segment_ids = Input(shape=(max_len,), dtype=tf.int32, name="segment_ids"),`

`sequence_output = bert_layer([input_word_ids, input_mask, segment_ids]),`

`clf_output = sequence_output[:, 0, :]`

`out = Dense(1, activation='sigmoid')(clf_output)`

`model = Model(inputs=[input_word_ids, input_mask, segment_ids], outputs=out)`

`model.compile(Adam(lr=1e-5), loss='binary_crossentropy', metrics=['accuracy'])`

`return model`

This is where we take all the returns from the **`encode_text`** function and define and compile a model and fit it. The **`Checkpoint`** is used to save the best model.

**Output**:

**`Epoch 1/5`**

**`381/381 [==============================] - 329s 864ms/step - loss:`**

**`0.4236 - accuracy: 0.8217 - val_loss: 0.3676 - val_accuracy: 0.8477 Epoch 2/5`**

**`381/381 [==============================] - 214s 562ms/step - loss:`**

**`0.2633 - accuracy: 0.8966 - val_loss: 0.3966 - val_accuracy: 0.8424 Epoch 3/5`**

**`381/381 [==============================] - 215s 565ms/step - loss:`**

**`0.1250 - accuracy: 0.9553 - val_loss: 0.5102 - val_accuracy: 0.8214 Epoch 4/5`**

**`381/381 [==============================] - 215s 564ms/step - loss:`**

**`0.0700 - accuracy: 0.9713 - val_loss: 0.6716 - val_accuracy: 0.8201 Epoch 5/5`**

**`381/381 [==============================] - 215s 564ms/step - loss:`**

**`0.0545 - accuracy: 0.9760 - val_loss: 0.7827 - val_accuracy: 0.8227`**

As seen from the output of the model fit output, BERT could easily give **`val_accuracy`** from range 82% - 85% without any pre-processing.

# [Fine tuning](#toc.xhtml_s316a)

The BERT model may be used for diversified language tasks after adding a minimum layer to fine tune the model in regard with the specific tasks.

Some of the key features involved in NLP are as follows:

*   Sentiment Analysis (refer *[Chapter 5: Unsupervised Sentiment Classification](#c05.xhtml)* and *[Chapter 6: Text Classification Using ML](#c06.xhtml)*)
*   Sentence Segmentation (refer *[Chapter 3: Word Embeddings](#c03.xhtml)*)
*   Word Embedding (refer *[Chapter 3: Word Embeddings](#c03.xhtml)*)
*   Stemming and Lemmatization (refer *[Chapter 1, Basic Text Preprocessing Techniques](#c01.xhtml)*)
*   Natural Language Generation (refer *[Chapter 10: Transfer Learning](#c10.xhtml)*)
*   Recommendation Engine (refer *[Chapter 8: Recommendation Engine](#c08.xhtml)*)
*   Translator from one language to another (refer *[Chapter 9: Machine Translation](#c09.xhtml)*)

All the preceding topics have been covered in detail in the previous chapters. Instead of training the data for each set of specified tasks, what we do in BERT is train the data in general with the BERT algorithm and only fine tuning is necessary for the progressing tasks.

Sentimental analysis is completely like Next Sentence Prediction. BERT also internally uses Next sentence prediction. It's done by adding the classification layer on top of (i.e. – output of transformer is input to new classification layer) transformer output for the CLS token. Similarly, for many of the particular techniques, slight modifications are added to the prevailing pre-trained model. The fine-tuning procedure for the pair classification task, single sentence tagging task, and question answering task differ moderately.

# [Drawbacks](#toc.xhtml_s317a)

The ability of contextualizing makes BERT and its related algorithm the *state-of-art* for many NLP tasks is based on transfer learning between the generic task and specific downstream task. However, in real-time commercial deployment, it often yields poor results. This is mainly because of commercial environments are dynamic and contain continuous domain shift. The traditional way of dealing with this is continuous re-training and validation which is time-consuming, expensive, and thus impractical.

But with the recent development in the AWS Lambda and Serverless Framework that allows anyone to run their code without managing servers and executes code only when required which can reduce the charging. It also creates its own back-end services that operate at the AWS scale. Even as of today, implementing this *state of art* is very complex.

# [Conclusion](#toc.xhtml_s318a)

In this chapter, we saw how transfer learning helps us. What is the reason behind the performance of the BERT, and why in the first place we wanted to utilize the state-of-art technique to solve our dataset? Then, we briefly saw the architecture of BERT and its components. Further, we tried to apply it to our dataset and see how the model performed with our data.

The Universal Sentence Encoder encodes text into higher dimensional vectors and the learning is used for various tasks in NLP. The USE does this in two methods: the transformer method and the DAN method.

The transformer method offers high accuracy at the expense of intensive computational power. The deep averaging network (DAN) offers lower computation resource utilization while negotiating the lower accuracy rate than that of the transformer.

BERT is a powerful language representation model and has been a milestone in the field of NLP. It has widely increased our capacity to process human languages. Though we have achieved the performance of deep learning with the help of transfer learning, it has a huge drawback compromising on the massive data it requires to achieve such performance and the complex computational power it needs. Many NLP and language modeling tasks has seen an improvement tremendously since the introduction of the BERT algorithm. But at the same time, using Bert is computationally expensive which cannot be ignored.

# [Multiple choice questions](#toc.xhtml_s319a)

1.  **BERT paper was published by researchers at**
    1.  Google
    2.  Amazon
    3.  Salesforce
2.  **Dimension of Sentence Embedding is**
    1.  1024
    2.  512
3.  **Deep Average Network consumes more ____ and hence results in complex architecture.**
    1.  time
    2.  memory
4.  **Package used for a Neural Network is**
    1.  TensorFlow
    2.  Pandas
    3.  Sckitlearn
5.  **Difference between the two BERT variant lies in memory space.**
    1.  Yes
    2.  No

# [Answers](#toc.xhtml_s320a)

1.  **a**
2.  **b**
3.  **b**
4.  **a**
5.  **b**

# [Project](#toc.xhtml_s321a)

1.  Use the pre-processing functions we defined in our previous chapters and try to increase the accuracy of the BERT model we used.

# [Index](#toc.xhtml_ind)

A

Ada boost [191](#c06.xhtml_page191)

AFINN

evaluation [159](#c05.xhtml_page159)

necessary libraries, importing [159](#c05.xhtml_page159)

sentiment classification [159](#c05.xhtml_page159), [160](#c05.xhtml_page160)

using [158](#c05.xhtml_page158), [159](#c05.xhtml_page159)

applications, Machine Translation (MT)

business centers [253](#c09.xhtml_page253)

e-commerce [252](#c09.xhtml_page252)

education [252](#c09.xhtml_page252)

e-governance [253](#c09.xhtml_page253)

health care [252](#c09.xhtml_page252)

literature [253](#c09.xhtml_page253)

software industries [252](#c09.xhtml_page252)

travelling [253](#c09.xhtml_page253)

applications, recommendation system

e-learning [229](#c08.xhtml_page229)

online entertainment [229](#c08.xhtml_page229)

online shopping [229](#c08.xhtml_page229)

social media [229](#c08.xhtml_page229)

solution recommender [229](#c08.xhtml_page229)

B

bag of words model [36](#c02.xhtml_page36), [37](#c02.xhtml_page37)

BOW function, performing with sklearn [39](#c02.xhtml_page39)

code [37](#c02.xhtml_page37), [38](#c02.xhtml_page38)

limitations [40](#c02.xhtml_page40)

versus, one-hot encoding [40](#c02.xhtml_page40)

basic pre-processings, one-hot encoding [34](#c02.xhtml_page34), [35](#c02.xhtml_page35)

max_df [36](#c02.xhtml_page36)

min_df [35](#c02.xhtml_page35)

Bernoulli naïve bayes [184](#c06.xhtml_page184)

BERT [280](#c10.xhtml_page280)

architecture [281](#c10.xhtml_page281)

drawbacks [288](#c10.xhtml_page288)

features [280](#c10.xhtml_page280), [281](#c10.xhtml_page281)

model building [286](#c10.xhtml_page286), [287](#c10.xhtml_page287)

model, fine tuning [287](#c10.xhtml_page287)

necessary libraries, importing [284](#c10.xhtml_page284)

necessary libraries, installing [284](#c10.xhtml_page284)

pre-processing [285](#c10.xhtml_page285), [286](#c10.xhtml_page286)

pre-training tasks [283](#c10.xhtml_page283)

purpose [280](#c10.xhtml_page280)

text processing [282](#c10.xhtml_page282)

variants [282](#c10.xhtml_page282)

bs4 [6](#c01.xhtml_page6)

C

classifications, recommendation system

collaborative-based filtering [242](#c08.xhtml_page242)

content-based filtering [233](#c08.xhtml_page233)

simple rule-based recommenders [230](#c08.xhtml_page230)

classification supervised learning [169](#c06.xhtml_page169)

collaborative-based filtering [242](#c08.xhtml_page242)

item-based [243](#c08.xhtml_page243), [244](#c08.xhtml_page244)

user-based [242](#c08.xhtml_page242), [243](#c08.xhtml_page243)

confusion matrix [150](#c05.xhtml_page150)

content-based filtering [233](#c08.xhtml_page233), [234](#c08.xhtml_page234)

dataset [234](#c08.xhtml_page234)

dataset, importing [235](#c08.xhtml_page235)

document similarity, using [234](#c08.xhtml_page234)

movie recommender, building [237](#c08.xhtml_page237)-[239](#c08.xhtml_page239)

necessary libraries, installing [234](#c08.xhtml_page234), [235](#c08.xhtml_page235)

necessary libraries, loading [234](#c08.xhtml_page234), [235](#c08.xhtml_page235)

pairwise document similarity, computing [237](#c08.xhtml_page237)

pre-processing [235](#c08.xhtml_page235), [236](#c08.xhtml_page236)

TF-IDF features, extracting [237](#c08.xhtml_page237)

cosine similarity [235](#c08.xhtml_page235)

D

data preparation [2](#c01.xhtml_page2)

data pre-processing [3](#c01.xhtml_page3)

Twitter data analysis [3](#c01.xhtml_page3), [19](#c01.xhtml_page19)

decision tree [187](#c06.xhtml_page187)-[189](#c06.xhtml_page189)

Deep Averaging Network (DAN) [271](#c10.xhtml_page271), [275](#c10.xhtml_page275)

data [276](#c10.xhtml_page276)

data pre-processing [277](#c10.xhtml_page277)-[279](#c10.xhtml_page279)

necessary libraries, importing [276](#c10.xhtml_page276)

necessary libraries, installing [276](#c10.xhtml_page276)

deep learning [199](#c07.xhtml_page199)

E

eigen values [89](#c04.xhtml_page89)

eigen vectors [89](#c04.xhtml_page89), [90](#c04.xhtml_page90)

Elastic Net Classifier [182](#c06.xhtml_page182), [183](#c06.xhtml_page183)

embedding [273](#c10.xhtml_page273)

embedding, BERT

positional embedding [282](#c10.xhtml_page282)

segment embedding [283](#c10.xhtml_page283)

word embeddings [282](#c10.xhtml_page282)

encoder [273](#c10.xhtml_page273)

Feed-Forward Network [273](#c10.xhtml_page273)

self-attention layer [273](#c10.xhtml_page273)

evaluators

accuracy [177](#c06.xhtml_page177)

F1-score [178](#c06.xhtml_page178)

G-mean [178](#c06.xhtml_page178)

precision [177](#c06.xhtml_page177)

sensitivity [177](#c06.xhtml_page177)

specificity [177](#c06.xhtml_page177)

F

fastText [71](#c03.xhtml_page71), [256](#c09.xhtml_page256), [257](#c09.xhtml_page257)

advantages [72](#c03.xhtml_page72)

Gensim, using [72](#c03.xhtml_page72)

odd word, identifying with [74](#c03.xhtml_page74), [75](#c03.xhtml_page75)

t-SNE visualization [73](#c03.xhtml_page73), [74](#c03.xhtml_page74)

versus GloVe [75](#c03.xhtml_page75)

versus Word2Vec [75](#c03.xhtml_page75)

Feature-Context (FC) matrix [67](#c03.xhtml_page67)

feature encoding or engineering [29](#c02.xhtml_page29), [30](#c02.xhtml_page30)

feature engineering techniques, word embeddings

fastText [71](#c03.xhtml_page71)

Global Vector (GloVe) model [66](#c03.xhtml_page66)

Word2Vec [59](#c03.xhtml_page59)

features [30](#c02.xhtml_page30)

Feature vectors project [45](#c02.xhtml_page45)

bag of N-grams model [49](#c02.xhtml_page49), [50](#c02.xhtml_page50)

bag of words [48](#c02.xhtml_page48), [49](#c02.xhtml_page49)

basic pre-processings [46](#c02.xhtml_page46), [47](#c02.xhtml_page47)

dataset, loading [46](#c02.xhtml_page46)

one-hot encoding [48](#c02.xhtml_page48)

Feed Forward Network [274](#c10.xhtml_page274)

G

Gensim [61](#c03.xhtml_page61)

Global Vector model [66](#c03.xhtml_page66)

advantage [66](#c03.xhtml_page66), [67](#c03.xhtml_page67)

necessary libraries, importing [68](#c03.xhtml_page68)

Spacy, using [67](#c03.xhtml_page67), [68](#c03.xhtml_page68)

t-SNE visualization [69](#c03.xhtml_page69)

versus fastText [75](#c03.xhtml_page75)

versus Word2Vec [75](#c03.xhtml_page75)

word similarity dataframe [70](#c03.xhtml_page70), [71](#c03.xhtml_page71)

word vector dataframe [68](#c03.xhtml_page68), [69](#c03.xhtml_page69)

Google translator [254](#c09.xhtml_page254)

direct [254](#c09.xhtml_page254)

pivot [254](#c09.xhtml_page254)

Gradient Boost [192](#c06.xhtml_page192)

Grid Search [195](#c06.xhtml_page195)-[197](#c06.xhtml_page197)

H

hyperparameter tuning [195](#c06.xhtml_page195)

I

identity matrix [89](#c04.xhtml_page89)

independent variables

versus dependent variables [169](#c06.xhtml_page169)

in-shots data pre-processing

function, for data scraping from urls [20](#c01.xhtml_page20), [21](#c01.xhtml_page21)

necessary packages, importing [19](#c01.xhtml_page19), [20](#c01.xhtml_page20)

packages, importing [22](#c01.xhtml_page22)-[27](#c01.xhtml_page27)

urls setting, for data extraction [20](#c01.xhtml_page20)

Inverse Document Frequency [42](#c02.xhtml_page42)

item-based collaborative recommendation system

building [244](#c08.xhtml_page244)

dataset [244](#c08.xhtml_page244)

dataset, importing [245](#c08.xhtml_page245)-[248](#c08.xhtml_page248)

example [243](#c08.xhtml_page243)

loading [245](#c08.xhtml_page245)

necessary libraries, installing [245](#c08.xhtml_page245)

K

k-Nearest Neighbor [185](#c06.xhtml_page185)-[187](#c06.xhtml_page187)

L

LangDetect [256](#c09.xhtml_page256)

language detection libraries, MT

FastText [256](#c09.xhtml_page256), [257](#c09.xhtml_page257)

LangDetect [256](#c09.xhtml_page256)

TextBlob [255](#c09.xhtml_page255)

lasso regularization [179](#c06.xhtml_page179)-[181](#c06.xhtml_page181)

Latent Dirichlet Allocation (LDA) [101](#c04.xhtml_page101)

bi-gram words, generating [108](#c04.xhtml_page108)-[112](#c04.xhtml_page112)

data [103](#c04.xhtml_page103)

data, importing [116](#c04.xhtml_page116)

disadvantages [124](#c04.xhtml_page124)

dominant topic identification [121](#c04.xhtml_page121), [122](#c04.xhtml_page122)

EDA [107](#c04.xhtml_page107), [108](#c04.xhtml_page108)

frequently used words [106](#c04.xhtml_page106), [107](#c04.xhtml_page107)

Gensim, using [115](#c04.xhtml_page115)

model fitting [112](#c04.xhtml_page112)-[115](#c04.xhtml_page115)

ngram models, building [119](#c04.xhtml_page119), [120](#c04.xhtml_page120)

pre-processing [103](#c04.xhtml_page103)-[119](#c04.xhtml_page119)

PyLDAvis [122](#c04.xhtml_page122)-[124](#c04.xhtml_page124)

schematic representation [101](#c04.xhtml_page101)

stop words, extending [119](#c04.xhtml_page119), [120](#c04.xhtml_page120)

term document frequency, creating [120](#c04.xhtml_page120), [121](#c04.xhtml_page121)

visual representation [102](#c04.xhtml_page102)

working [101](#c04.xhtml_page101), [102](#c04.xhtml_page102)

Latent Semantic Indexing (LSI)

advantages [100](#c04.xhtml_page100)

basic flow [91](#c04.xhtml_page91)

disadvantages [100](#c04.xhtml_page100)

necessary libraries, importing [92](#c04.xhtml_page92)

pre-processing [92](#c04.xhtml_page92), [97](#c04.xhtml_page97)

SVD model, building [98](#c04.xhtml_page98), [99](#c04.xhtml_page99)

SVD model, traversing through [100](#c04.xhtml_page100)

TF-IDF vectorization [98](#c04.xhtml_page98)

lemmetization [9](#c01.xhtml_page9)

fail case [9](#c01.xhtml_page9)

lexicon-based approach [142](#c05.xhtml_page142)

dataset [142](#c05.xhtml_page142), [143](#c05.xhtml_page143)

dataset, importing [143](#c05.xhtml_page143)

function, defining for stop words removal [145](#c05.xhtml_page145)

necessary libraries, loading [143](#c05.xhtml_page143)

pre-processings [144](#c05.xhtml_page144)

lexicon-based sentiment classifications

AFINN [158](#c05.xhtml_page158)

drawbacks [165](#c05.xhtml_page165)

opinion lexicon [145](#c05.xhtml_page145)

Senti WordNet lexicon [151](#c05.xhtml_page151)

TextBlob [155](#c05.xhtml_page155)

VADER [161](#c05.xhtml_page161)

logistic function [175](#c06.xhtml_page175)

logistic regression [175](#c06.xhtml_page175)

applying [176](#c06.xhtml_page176)-[179](#c06.xhtml_page179)

M

Machine Translation (MT) [251](#c09.xhtml_page251)

applications [252](#c09.xhtml_page252)

language detection libraries [254](#c09.xhtml_page254)

machine translators

hybrid [254](#c09.xhtml_page254)

neural based translators (NBT) [254](#c09.xhtml_page254)

rule-based translator (RBT) [253](#c09.xhtml_page253)

statistical-based translator (SBT) [253](#c09.xhtml_page253)

Masked Language Model (MLM) [280](#c10.xhtml_page280), [283](#c10.xhtml_page283)

matrix [89](#c04.xhtml_page89)

eigen values [89](#c04.xhtml_page89)

eigen vectors [89](#c04.xhtml_page89), [90](#c04.xhtml_page90)

identity matrix [89](#c04.xhtml_page89)

singular value decomposition [90](#c04.xhtml_page90), [91](#c04.xhtml_page91)

unitary matrix [89](#c04.xhtml_page89)

N

Naïve Bayes algorithm [183](#c06.xhtml_page183)-[185](#c06.xhtml_page185)

neural based translators (NBT) [254](#c09.xhtml_page254)

neural networks

for sentiment classification [202](#c07.xhtml_page202)

structure [201](#c07.xhtml_page201), [202](#c07.xhtml_page202)

neural networks, with TF-IDF [203](#c07.xhtml_page203)

activation functions [209](#c07.xhtml_page209)-[211](#c07.xhtml_page211)

cross validation [212](#c07.xhtml_page212), [213](#c07.xhtml_page213)

dataset, importing [205](#c07.xhtml_page205)

dataset, splitting [206](#c07.xhtml_page206)

dimensionality, increasing [208](#c07.xhtml_page208), [209](#c07.xhtml_page209)

libraries, importing [204](#c07.xhtml_page204)

libraries, installing [203](#c07.xhtml_page203)

linear regression [207](#c07.xhtml_page207), [208](#c07.xhtml_page208)

model building [207](#c07.xhtml_page207)

model fitting [211](#c07.xhtml_page211), [212](#c07.xhtml_page212)

pre-processings [205](#c07.xhtml_page205)

TF-IDF, performing [206](#c07.xhtml_page206)

neural networks, with Word2vec [213](#c07.xhtml_page213)

ANN model building [216](#c07.xhtml_page216), [217](#c07.xhtml_page217)

cross-validation [219](#c07.xhtml_page219)-[224](#c07.xhtml_page224)

dataset, importing [221](#c07.xhtml_page221)

data splitting [213](#c07.xhtml_page213), [221](#c07.xhtml_page221)

LSTM model building [222](#c07.xhtml_page222), [223](#c07.xhtml_page223)

model fitting [218](#c07.xhtml_page218)

padding, performing [221](#c07.xhtml_page221)

pre-processing [221](#c07.xhtml_page221)

results, comparing [225](#c07.xhtml_page225)

sentiment analysis, with LSTM [220](#c07.xhtml_page220)

sequences, padding [215](#c07.xhtml_page215), [216](#c07.xhtml_page216)

Word2Vec model, creating [213](#c07.xhtml_page213), [214](#c07.xhtml_page214)

Word2Vec model fitting [214](#c07.xhtml_page214)

word vectors, creating [214](#c07.xhtml_page214), [215](#c07.xhtml_page215)

Next Sentence Prediction [283](#c10.xhtml_page283)

NFKD (Normal Form KD) [7](#c01.xhtml_page7)

N-gram model [40](#c02.xhtml_page40), [41](#c02.xhtml_page41)

limitations [41](#c02.xhtml_page41)

NLP

features [287](#c10.xhtml_page287)

noise cancellation [167](#c06.xhtml_page167)

Non-Negative Matrix Factorization (NMF) [124](#c04.xhtml_page124), [125](#c04.xhtml_page125)

bi-gram words, generating [131](#c04.xhtml_page131)-[134](#c04.xhtml_page134)

disadvantages [139](#c04.xhtml_page139)

EDA [130](#c04.xhtml_page130), [131](#c04.xhtml_page131)

frequently used words [129](#c04.xhtml_page129), [130](#c04.xhtml_page130)

modelling [136](#c04.xhtml_page136)-[139](#c04.xhtml_page139)

necessary libraries, importing [125](#c04.xhtml_page125), [126](#c04.xhtml_page126)

pre-processing [126](#c04.xhtml_page126)-[129](#c04.xhtml_page129)

ranks, visualizing with TF-IDF weights [135](#c04.xhtml_page135)

TF-IDF vectorizer, building [134](#c04.xhtml_page134), [135](#c04.xhtml_page135)

O

one-hot encoding [31](#c02.xhtml_page31)

basic pre-processings [34](#c02.xhtml_page34), [35](#c02.xhtml_page35)

code [31](#c02.xhtml_page31)-[33](#c02.xhtml_page33)

corpus [31](#c02.xhtml_page31)

limitations [36](#c02.xhtml_page36)

text corpus, creating [33](#c02.xhtml_page33), [34](#c02.xhtml_page34)

versus bag of words [40](#c02.xhtml_page40), [54](#c02.xhtml_page54)

versus TF-IDF [54](#c02.xhtml_page54)

opinion lexicon [145](#c05.xhtml_page145)

importing [145](#c05.xhtml_page145), [146](#c05.xhtml_page146)

reviews, tokenizing [146](#c05.xhtml_page146), [147](#c05.xhtml_page147)

sentiment classification [148](#c05.xhtml_page148)

sentiment codes, converting [149](#c05.xhtml_page149)-[151](#c05.xhtml_page151)

sentiments, converting to review level [148](#c05.xhtml_page148), [149](#c05.xhtml_page149)

P

Pandas [3](#c01.xhtml_page3)

Porterstemmer [9](#c01.xhtml_page9)

pre-trained word embeddings

necessary libraries, importing [76](#c03.xhtml_page76)

pre-processings [77](#c03.xhtml_page77), [78](#c03.xhtml_page78)

sample data initialization [76](#c03.xhtml_page76), [77](#c03.xhtml_page77)

t-SNE visualization [79](#c03.xhtml_page79), [80](#c03.xhtml_page80)

unique words, extracting [78](#c03.xhtml_page78)

using [75](#c03.xhtml_page75)

Word2Vec model, loading [76](#c03.xhtml_page76)

word tokenizations [77](#c03.xhtml_page77), [78](#c03.xhtml_page78)

pre-training tasks, BERT

Masked Language Model (MLM) [283](#c10.xhtml_page283)

Next Sentence Prediction [283](#c10.xhtml_page283)

PyLDAvis [122](#c04.xhtml_page122), [123](#c04.xhtml_page123)

R

random forest algorithm [190](#c06.xhtml_page190), [191](#c06.xhtml_page191)

recommendation system [228](#c08.xhtml_page228), [229](#c08.xhtml_page229)

advantages [248](#c08.xhtml_page248)

applications [229](#c08.xhtml_page229)

classifications [230](#c08.xhtml_page230)

word embedding, using [239](#c08.xhtml_page239)

Recurrent Neural Networks (RNNs) [272](#c10.xhtml_page272)

regression supervised learning [169](#c06.xhtml_page169)

ridge regularization [181](#c06.xhtml_page181), [182](#c06.xhtml_page182)

rule-based translator (RBT) [253](#c09.xhtml_page253)

versus statistical-based translator (SBT) [253](#c09.xhtml_page253), [254](#c09.xhtml_page254)

S

SciPy [89](#c04.xhtml_page89)

sentiment classification [141](#c05.xhtml_page141)

Senti WordNet lexicon [151](#c05.xhtml_page151), [152](#c05.xhtml_page152)

evaluation [155](#c05.xhtml_page155)

performing, with function [152](#c05.xhtml_page152)-[154](#c05.xhtml_page154)

sentiment classification [154](#c05.xhtml_page154)

sequence-to-sequence modeling [258](#c09.xhtml_page258)

block diagram [258](#c09.xhtml_page258)

dataset [259](#c09.xhtml_page259)

dataset, importing [260](#c09.xhtml_page260), [261](#c09.xhtml_page261)

encoder and decoder components, using [259](#c09.xhtml_page259)

LSTM model building [263](#c09.xhtml_page263)-[267](#c09.xhtml_page267)

necessary libraries, installing [259](#c09.xhtml_page259)

necessary libraries, loading [259](#c09.xhtml_page259)

pre-processing [261](#c09.xhtml_page261)-[263](#c09.xhtml_page263)

sigmoid function [175](#c06.xhtml_page175)

simple rule-based recommendation system [230](#c08.xhtml_page230)

building [231](#c08.xhtml_page231)

calculation, applying on filtered records [232](#c08.xhtml_page232), [233](#c08.xhtml_page233)

dataset [230](#c08.xhtml_page230)

dataset, importing [231](#c08.xhtml_page231)

necessary libraries, installing [230](#c08.xhtml_page230)

necessary libraries, loading [230](#c08.xhtml_page230)

weighted ratings calculation [231](#c08.xhtml_page231), [232](#c08.xhtml_page232)

singular value decomposition [90](#c04.xhtml_page90)

performing [91](#c04.xhtml_page91)

Spacy [67](#c03.xhtml_page67)

statistical-Based translator (SBT) [253](#c09.xhtml_page253)

stemming [9](#c01.xhtml_page9)

fail case [9](#c01.xhtml_page9)

Stochastic Gradient Descent (SGD) [67](#c03.xhtml_page67)

supervised learning [168](#c06.xhtml_page168)

Ada boost [191](#c06.xhtml_page191)

classification [169](#c06.xhtml_page169)

dataset [170](#c06.xhtml_page170)

dataset, importing [172](#c06.xhtml_page172)

decision tree [187](#c06.xhtml_page187)-[189](#c06.xhtml_page189)

Elastic Net Classifier [182](#c06.xhtml_page182), [183](#c06.xhtml_page183)

Gradient Boost [192](#c06.xhtml_page192)

k-Nearest Neighbor [185](#c06.xhtml_page185)-[187](#c06.xhtml_page187)

lasso regularization [179](#c06.xhtml_page179)-[181](#c06.xhtml_page181)

logistic regression [175](#c06.xhtml_page175)-[177](#c06.xhtml_page177)

Naïve Bayes algorithm [183](#c06.xhtml_page183)-[185](#c06.xhtml_page185)

necessary libraries, loading [170](#c06.xhtml_page170), [171](#c06.xhtml_page171)

pre-processings [172](#c06.xhtml_page172), [173](#c06.xhtml_page173)

random forest algorithm [190](#c06.xhtml_page190), [191](#c06.xhtml_page191)

regression [169](#c06.xhtml_page169)

ridge regularization [181](#c06.xhtml_page181), [182](#c06.xhtml_page182)

TF-IDF, performing [173](#c06.xhtml_page173), [174](#c06.xhtml_page174)

XG-Boost [193](#c06.xhtml_page193), [194](#c06.xhtml_page194)

supervised sentiment classification [167](#c06.xhtml_page167)

Synsets [151](#c05.xhtml_page151)

T

Term Frequency [41](#c02.xhtml_page41)

test data [168](#c06.xhtml_page168)

TextBlob [155](#c05.xhtml_page155), [156](#c05.xhtml_page156), [255](#c09.xhtml_page255)

classification report [158](#c05.xhtml_page158)

evaluation [157](#c05.xhtml_page157)

libraries, importing [156](#c05.xhtml_page156)

prediction [157](#c05.xhtml_page157)

sample reviews sentiment, predicting [156](#c05.xhtml_page156), [157](#c05.xhtml_page157)

text pre-processing techniques [1](#c01.xhtml_page1)

data preparation [2](#c01.xhtml_page2), [3](#c01.xhtml_page3)

text to number conversion techniques

bag of words [30](#c02.xhtml_page30), [36](#c02.xhtml_page36)

one-hot encoding [30](#c02.xhtml_page30), [31](#c02.xhtml_page31)

project [45](#c02.xhtml_page45), [50](#c02.xhtml_page50)

TF-IDF [30](#c02.xhtml_page30), [41](#c02.xhtml_page41)

TF-IDF [41](#c02.xhtml_page41), [42](#c02.xhtml_page42)

code [42](#c02.xhtml_page42)-[44](#c02.xhtml_page44)

performing, with sklearn [45](#c02.xhtml_page45)

TF-IDF feature vector project

basic pre-processings [51](#c02.xhtml_page51)-[53](#c02.xhtml_page53)

dataset, loading [50](#c02.xhtml_page50), [51](#c02.xhtml_page51)

TF-IDF vector, creating [53](#c02.xhtml_page53)

Tikhonov Regularization [181](#c06.xhtml_page181)

topic modeling [87](#c04.xhtml_page87), [88](#c04.xhtml_page88)

Latent Dirichlet Allocation (LDA) [101](#c04.xhtml_page101)

Latent Semantic Indexing (LSI) [91](#c04.xhtml_page91), [92](#c04.xhtml_page92)

Non-Negative Matrix Factorization (NMF) [124](#c04.xhtml_page124), [125](#c04.xhtml_page125)

training data [168](#c06.xhtml_page168)

transfer learning [269](#c10.xhtml_page269)

transformer [271](#c10.xhtml_page271)

working [272](#c10.xhtml_page272)

t-SNE [63](#c03.xhtml_page63)

Tweepy [3](#c01.xhtml_page3)

Twitter data analysis

accented characters, removing [7](#c01.xhtml_page7), [8](#c01.xhtml_page8)

contractions, expanding [8](#c01.xhtml_page8)

data pre-processing [5](#c01.xhtml_page5)

data processing [14](#c01.xhtml_page14)-[17](#c01.xhtml_page17)

data scraping [3](#c01.xhtml_page3)-[5](#c01.xhtml_page5)

emoji removal [12](#c01.xhtml_page12)

emojis or emoticons, handling [11](#c01.xhtml_page11)

hashtags, extracting [17](#c01.xhtml_page17)-[19](#c01.xhtml_page19)

HTML parsing [6](#c01.xhtml_page6), [7](#c01.xhtml_page7)

lemmetization [8](#c01.xhtml_page8), [9](#c01.xhtml_page9)

necessary packages, importing [5](#c01.xhtml_page5), [6](#c01.xhtml_page6)

special characters, removing [10](#c01.xhtml_page10)

stemming [8](#c01.xhtml_page8), [9](#c01.xhtml_page9)

stop words, removing [10](#c01.xhtml_page10), [11](#c01.xhtml_page11)

text acronym abbreviation [12](#c01.xhtml_page12)-[14](#c01.xhtml_page14)

usertags, extracting [17](#c01.xhtml_page17)-[19](#c01.xhtml_page19)

U

Unicode Character Database (UCD) [6](#c01.xhtml_page6)

unitary matrix [89](#c04.xhtml_page89)

Universal Sentence encoder [271](#c10.xhtml_page271)

goal [271](#c10.xhtml_page271)

transformer [274](#c10.xhtml_page274)

unsupervised sentiment classification

lexicon-based approach [142](#c05.xhtml_page142)

user-based collaborative recommendation system [242](#c08.xhtml_page242), [243](#c08.xhtml_page243)

V

VADER [161](#c05.xhtml_page161), [162](#c05.xhtml_page162)

classification report [164](#c05.xhtml_page164)

evaluation [162](#c05.xhtml_page162)

necessary libraries, importing [162](#c05.xhtml_page162)

sample prediction [163](#c05.xhtml_page163)

sentiment classification [162](#c05.xhtml_page162)

W

Word2Vec [59](#c03.xhtml_page59)

code [60](#c03.xhtml_page60)

corpus, preparing [60](#c03.xhtml_page60)

importing, from Gensim [61](#c03.xhtml_page61), [62](#c03.xhtml_page62)

pre-processings [61](#c03.xhtml_page61)

t-SNE visualization [63](#c03.xhtml_page63), [64](#c03.xhtml_page64)

versus fastText [75](#c03.xhtml_page75)

versus GloVe [75](#c03.xhtml_page75)

word similarity dataframe [65](#c03.xhtml_page65)

Word-Context matrix [67](#c03.xhtml_page67)

word embedding, in recommendation system

document-level embeddings, generating [240](#c08.xhtml_page240), [241](#c08.xhtml_page241)

fastText model [239](#c08.xhtml_page239), [240](#c08.xhtml_page240)

word embeddings [58](#c03.xhtml_page58)

feature engineering techniques [59](#c03.xhtml_page59)

versus TF-IDF matrix [59](#c03.xhtml_page59)

word embeddings for data from inshots, using Word2Vec

data scrapping [82](#c03.xhtml_page82), [83](#c03.xhtml_page83)

necessary libraries, importing [81](#c03.xhtml_page81)

pre-processings [83](#c03.xhtml_page83), [84](#c03.xhtml_page84)

t-SNE visualization [85](#c03.xhtml_page85)

unique words, extracting [84](#c03.xhtml_page84)

Word2Vec model, loading [82](#c03.xhtml_page82)

words, removing [85](#c03.xhtml_page85)

word tokenizations [83](#c03.xhtml_page83), [84](#c03.xhtml_page84)

Word-Feature (WF) matrix [67](#c03.xhtml_page67)

word vectors [58](#c03.xhtml_page58)

X

XG-Boost [193](#c06.xhtml_page193), [194](#c06.xhtml_page194)