![](images/cover.jpg)

![Cover: Survival Analysis with Python, written by Avishek Nag, published by CRC Press, Taylor & Francis Group, Boca Raton, London, New York. CRC Press is an imprint of Taylor and Francis Group, an Informa business, An Auerbach Book](images/cover.jpg)

First Edition published 2022

by CRC Press

6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

and by CRC Press

2 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

© 2022 Taylor & Francis Group, LLC

CRC Press is an imprint of Taylor & Francis Group, LLC

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access [www.copyright.com](http://www.copyright.com) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400\. For works that are not available on CCC please contact [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

**Trademark notice**: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

*Library of Congress Cataloging-in-Publication Data*

A catalog record has been requested for this book.

ISBN: 978-1-032-14826-7 (hbk)

ISBN: 978-1-032-07367-5 (pbk)

ISBN: 978-1-003-25549-9 (ebk)

DOI: [10.1201/9781003255499](https://doi.org/10.1201/9781003255499)

Typeset in Adobe Garamond

by KnowledgeWorks Global Ltd.

# Preface

As a subject, survival analysis has a long history. Most recent interests in this area are observed primarily in medical science (biostatistics, mainly) where effects of different factors on human life expectancy after a disease are analyzed. Other areas are industrial-life testing, analysis of extreme natural calamities, and some topics in physics, social science, etc. It is a statistical approach to study any system's (biological, physical, mechanical, social, etc.) expected time until it works reliably. To understand it thoroughly, good knowledge of probability, statistics, and calculus is a prerequisite.

The motivation for writing this book came from the need of resources combining the theory as well as very practical approaches in a single place. Nowadays, Python has almost been a de facto standard for any analytical, data science, or statistical computation-related topics. Moreover, as of now, there is almost no book on survival analysis in combination with *Python*. Being a subject that is very mathematical in nature, I tried to make this book work as a bridge between the complex theories and their implementations with code. For instance, theories like mathematical derivations of Gumbel density & survival function and very practical topics like choosing covariates in an iterative manner are both covered.

In my opinion, this book should guide software engineers, data science practitioners, and statisticians to get a flavor of the subject from both theoretical and practical points of view. It may also help students for a short half-semester course on related topics.

Note: Readers are requested to install Python 3.x with *lifelines* library. I recommend using Jupyter notebook for ease of use.

# About the Author

![](images/fig0_1.jpg)

**Avishek Nag** has a Master's in Data Analytics & Machine Learning from Birla Institute of Technology (Pilani, India) and a Bachelor's in Computer Science. He has work experience in different renowned companies, such as VMware, Cognizant, Cisco, Mobile Iron, etc. He started his career as a software engineer and later moved to Machine Learning (ML)/Data Science. He has been an analytics practitioner for several years now, specializing in statistical methods, machine learning, and natural language processing. He has experience in designing end-to-end Machine Learning systems, driving Data Science/ML initiatives starting from inception to production in multiple organizations. He also acts as a key contributor for several online publications like Towards AI, Towards Data Science, etc., which are focusing on Artificial Intelligence and Data Science. His blogs can be found at [https://medium.com/@avisheknag17](https://medium.com). He is passionate about authoring books & doing research in several areas of applied Math/Stat/Probability/Computational Science. His interest areas are Mathematical Optimization, Survival Analysis, Computational Finance, Chaotic Dynamical Systems, etc.

# Chapter 1Introduction

DOI: [10.1201/9781003255499-1](https://doi.org/10.1201/9781003255499-1)

We will start our discussion with a few events that can be observed: death of a person due to a disease, attrition of an employee from an organization and incident of a natural calamity (earthquake or flood). All these examples are from completely different domains, but they have a common thing: time or, better to say, time until an event occurs. Time is crucial in all these situations. If we know beforehand that a certain event may occur at any specific time, then a lot of lives and resources can be saved. *Survival analysis* is defined as a collection of statistical longitudinal data analysis techniques where time is a major factor. It is utilized in biology, medicine, engineering, marketing, social sciences or behavioral sciences. Survival analysis is also sometimes named as *reliability theory* under *operations research* or *engineering*. It is a complex subject and the reader would need expertise in probability, statistics, calculus and optimization to grasp it fully.

In this chapter, we will explore some basic concepts of survival analysis, nomenclatures and sample datasets.

## Concept of Failure Time

We have already talked about event. In general, survival analysis deals with the events related to failure. And failure off course can occur one or more time for any subject. For the topics discussed in this book it is assumed that failure occurs only once for a subject. We will be using the term *subject* throughout this book to represent the entity which is going through some phases and the failure (or the event) is attached to it. A ***subject*** may be a person, a machine, a river, and even an entire geographic region. There are numerous use cases where survival analysis can be applied to find out chances of event occurrence. Some of them are:

*   Death of a person by any disease

*   Suicide

*   Failure of machine tools

*   Attrition of employees from organization

*   Divorce

*   Occurrence any natural catastrophe (flood, earthquake, volcanic eruption, etc.)

In this book, we will be discussing mostly about the death by disease use cases, as survival analysis finds its usage in these cases mostly. Death by disease use case is mostly analyzed in case of *drug* development, where survival analysis plays a crucial role to identify the right drug by comparative study of several options.

We are talking about *time* a lot. But what does it signify? By *time*, we mean years, months, weeks or days from the beginning of analysis of the data until an ***event*** (like death, exit of an employee, earthquake, etc.) occurs. As said earlier, *event* is also termed as ***failure***. So, time taken till failure is referred to as the ***failure time*** or ***survival time***. Time may not be a physical unit always; there are cases where it can be used as a logical indicator. Below points are needed to be taken care of before defining a time scale:

*   Origin of the time must be unambiguously defined.

*   The scale for measuring the time difference must be defined.

*   Definition of failure must be clear.

## Concept of Survival

When we speak about ***survival***, we mean probabilities. Probability of not occurring an event till some time can be taken as survival probability. In other words, probability of an event occurrence after a certain time is survival probability. For example, when we say survival probability of a heart patient at age 71 is 0.23, it means that the patient will survive at least till age 71 and there is a probability 0.23 that he/she will keep surviving after 71. Age is a time scale here. Similarly, there could be a probability 0.40 that he/she will survive after 50\. Reason is clear. At younger age, chances of collapsing by a heart attack is less and thus survival probability will be higher. So, we can have a survival probability distribution over random variable *time* (here *age*) like below:

Table 1.1 A Sample Survival Probability Distribution

| Time (Age) | 40 | 45 | 50 | 60 | 65 | 70 |
| Survival Probability | 0.51 | 0.42 | 0.38 | 0.36 | 0.28 | 0.24 |

One of the purposes of survival analysis is to find out this probability distribution. A lot of other domain-specific statistical inferences can also be drawn from this. It can be observed that survival probability decreases over time. It is a very important feature of distribution. We will discuss it in greater detail in [Chapter 2](#02chap_02.xhtml). Like heart patient use case, the same analysis can be done for employee attrition of an organization. The purpose is to find out survival probability distribution of employee exit at various times after he/she joins there. Interesting part is that the term *survival* is very generic here. It should not necessarily always mean *saving yourself from something*. It is not also always related to disease, patients or healthcare. *Survival* means non-occurrence of an event till some time. Events could either be any one from the list as discussed in the section ‘Concept of Failure Time’ or something else.

## Censoring

Most survival analyses must consider a very important analytical problem called ***censoring***. It is caused by not observing some subjects for the full time till failure (or event). We will consider the patient use case to understand the problem easily. We have records for patients dying from heart attack, but in some situations, it may not be possible to mark the exact time of death. Patients might have died either before or after the marked time value. In this case, it is said that the data is ***censored***. In medical diagnosis, a ***study*** involves regular follow-ups with the doctor by the patient. The doctor starts taking notes about the patient's health condition in each follow-up and schedules the next date. Problem occurs when the patient dies in between, after the end of or before the study, and hence ***censoring*** occurs. There can be three primary reasons for this:

1.  Patient does not have the event (death) before the study ends.

2.  Patient left follow-up during the study period.

3.  Patient died in the study period.

In all above cases, true survival time is not equal to the observed survival time, as the actual time could not be marked. Depending on three situations, there can be corresponding three types of censoring as discussed next.

### Right Censoring

Right censoring happens when study ends but no event is observed. The patient did regular follow-ups in the study period. The event might have occurred after the study, but actual time could not be noted and hence it is censored. The below diagram explains the situation.

![Figure 1.1](images/fig1_1.jpg)

Figure 1.1Event sequence for right censoring.

For this situation, complete survival time interval has been cut-off at the right side of the observed time (study end). Hence, true survival time is greater or equal to the observed time. It is the most popular censoring mechanism. For all the models in this book, we will assume ***right censoring*** and design it accordingly.

### Left Censoring

Left censoring happens when event has already occurred before the start of the study. The following diagram depicts the situation.

![Figure 1.2](images/fig1_2.jpg)

Figure 1.2Event sequence for left censoring.

For this case, true survival time is less than or equal to the observed time (study end). It is useful in modeling the use cases where patients are doing regular follow-ups and the exposure of the disease is considered as an event. For example, if people are being tested for HIV positive over a period, then the first exposure (i.e., first test which comes as positive) is noted as failure (or event). It may happen that for some people, exposure happened before the study (i.e., they are already HIV positive), but exact time of it could not be noted as the study did not start then.

### Interval Censoring

Interval censoring happens when event occurs within the study period in between two possible time limits, and as usual actual time could not be noted. The below diagram explains the situation.

![Figure 1.3](images/fig1_3.jpg)

Figure 1.3Event sequence for interval censoring.

We can see that event occurred somewhere between time *t*[1] and *t*[2]. This scheme is applicable to both death and exposure to disease events. For example, a person may be detected as HIV negative at time *t*[1], but within the study period, he/she might have got exposure and testing at time *t*[2] identified him/her as HIV positive. Interval censoring is a combination of both left and right censoring with one limit as infinite.

## Sample Dataset Structure

Any survival analysis-related dataset follows a typical structure. From our discussion so far, we can easily understand that time information should be there at first. Second, event status should be there. It is also known as ***censoring status***. It should be either a Boolean or a status indicator (0 or 1). Value 1 indicates occurrence of the event and it is not censored, whereas a 0 value says non-occurrence and it is censored. Survival analysis dataset often contains information about the subject under study. For heart attack use case as discussed in earlier sections, dataset may have attributes of the patient. So, a typical structure may look like below:

**Table 1.2** A Hypothetical Dataset for Survival Analysis

| *Person ID* | *Group* | *Time* | *Status* | *A* | *B* | *C* | *D* |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *P*[1] | Control | *T*[1] | 0 | *A*[1] | *B*[1] | *C*[1] | *D*[1] |
| *P*[2] | Treatment | *T*[2] | 0 | *A*[2] | *B*[2] | *C*[2] | *D*[2] |
| *P*[1] | Control | *T*[3] | 1 | *A*[1] | *B*[1] | *C*[1] | *D*[1] |
| *P*[3] | Treatment | *T*[4] | 1 | *A*[3] | *B*[3] | *C*[3] | *D*[3] |
| *P*[4] | Control | *T*[4] | 0 | *A*[4] | *B*[4] | *C*[4] | *D*[4] |
| *P*[2] | Treatment | *T*[5] | 1 | *A*[2] | *B*[2] | *C*[2] | *D*[2] |

*A*, *B*, *C* and *D* are attributes of the patient (could be blood pressure, weight, or any other medical/health-related statistics). These records form a distribution over time. There are multiple records for a single person for few cases. For example, person *P*[1] has two entries at time *T*[1] and *T*[3,] respectively. As it is a distribution over time, records may contain same subject's status information over different time values. Remember that one of the purposes of survival analysis is to find out a probability distribution over time for a subject. For that reason, records may also contain (not necessarily it should) same subjects' information over different time values. It is quite analogous to a time series database. One of the practical examples of this type of dataset is given below:

![Figure 1.4](images/fig1_4.jpg)

Figure 1.4A practical dataset (discussed later) for survival analysis.

We will discuss about the source and meaning of the dataset in later chapters of the book. Next, we will discuss a few terminologies.

### Control and Treatment Group

There is a *group* column in the sample dataset structure. Patients are divided into two groups: ***control*** and ***treatment***. There may be any other name for these groups (for example, Group 1 and 2). But specifically, *control* and *treatment* has some purpose in drug development and medicine. We will be using these terms in later chapters also whenever we have groups in the dataset. Generally, survival analysis is done for different groups parallelly to do a comparative study. Consider an example of a new drug for heart disease to be tested at a hospital. Patients are divided into two groups as usual: ***control*** and ***treatment***. Treatment group patients are given the real drug, whereas Control group patients receive ***placebo***, a harmless pill not containing any active ingredients. In this way, patients do not know which patients are receiving the new drug. The purpose of doing this is to eliminate the psychological effects that might impact the result and analysis. Considering heart attack or some symptoms as event, survival analysis is done for two groups. Two probability distributions are obtained as result and they are compared with each other. If the drug is effective, then there will be less chances of events and thus probability distribution of ***treatment*** group will be significantly different from the ***control*** one. As a result, patients who are given the drug will have better survival probabilities. We will discuss more about comparing two distributions in [Chapter 4](#04chap_04.xhtml). Instead of one control and one treatment group, we can also do survival analysis on two treatment groups. Its purpose will be to compare effects of two different drugs. If survival distributions are statistically similar, then two drugs are declared similar and any one can be chosen.

### Risk Set

There are six records in the sample dataset structure discussed above. Observed that there are information about four persons (*P*[1], *P*[2], *P*[3] and *P*[4]) only. Some records are repetition of same persons with a different time and status values. So basically, we have a unique set of four records. This set is known as ***risk set***. We will be using this term in subsequent chapters.

## Comparison with Regression

Problem statements of survival analysis sound quite similar to regression problems. A regression model can be built considering *‘Time to failure’* (i.e., time elapsed from present to the actual event) as target variable. That can still at least solve the problem by giving the predicted time of the next event. If that is the case, then why would we need special technique like survival analysis? Main reason is *censoring*. We need to know the exact time values of event to fit a standard regression model. Censoring prevents us there. It may give poor result because of that.

Another reason is the distribution of time to event. If the *‘Time to failure’* is normally distributed, we still could use a regression (or logistic regression model). But that is not the case. Distribution of time is either unknown or not normal at all. We will discuss in detail in [Chapter 2](#02chap_02.xhtml).

# Chapter 2General Theory of Survival Analysis

DOI: [10.1201/9781003255499-2](https://doi.org/10.1201/9781003255499-2)

In [Chapter 1](#01chap_01.xhtml), we discussed about different nomenclatures of survival analysis. We understood that it is an analysis of events which keeps occurring over a period. We can express these events as probability distribution over time. Here, time *T* is the random variable. Our objective is to find the probability of the specified event for a subject after specified time *t*. It gives us the idea of chances of future events. To analyze it further, we need a few metrics as discussed next.

## Survival Function

Survival function returns the probability of an event occurring after time *t*. Mathematically,

*S*(*t*) = *P*(*T* > *t*), 0 < *t* < ∞

Alternatively, it can be said that *S*(*t*) gives us the probability of a subject surviving after time *t*. *S*(*t*) is nothing but a probability distribution over time. Theoretically, *t* ranges from 0 to infinity, and of course, *S*(*t*) will have values from 0 to 1\. Ideally, *survival function* is represented by a decreasing smooth curve which begins at *S*(*t*) = 1 at *t* = 0.

It looks like below:

![Figure 2.1](images/fig2_1.jpg)

Figure 2.1A sample survival function curve.

The above curve is mostly true for pure theoretical models. In practice, curves generated from real datasets look more broken and stepwise. One example is shown below:

![Figure 2.2](images/fig2_2.jpg)

Figure 2.2A sample non-parametric survival curve.

One important property of survival function is that it is monotonically decreasing, i.e.,

*S*(*t*[1])< *S*(*t*[2]) *w**h**e**r**e* *t*[1]> *t*[2]

On a practical note, survival chances from an event tend to decrease over time. For example, chances of surviving of a cancer patient (from event ‘Death’) decreases as the time passes.

In survival analysis, we could have simply computed the chance of an event from the historical data, but we don't do that. Instead, we compute things in an indirect manner, i.e., computing chances of survival. Basically, probability of an event at certain time is equivalent to the probability of surviving after that time. They both mean the same thing. But we never compute probability of an event at any time. *Censoring* is the reason for that. As discussed in [Chapter 1](#01chap_01.xhtml), due to censoring, it is quite impossible to know the exact time of an event. If the accurate time itself is not known, for obvious reasons, probability of an event cannot be computed directly. Hence, the other path is chosen, i.e., probability of surviving from an event after certain time which is the complement of probability of an event. A practical example will explain it better. Suppose a patient was suffering from cancer and was under regular medical checkup. Suddenly, from one day, he stopped coming to the doctor. Doctor came to know later that the patient died in between but the exact date remained unknown. If *t[1]* is the last time he visited the doctor and *t[2]* is the time the news of his death came to the doctor, then the actual time of death is somewhere between *t[1]* & *t[2]* and is unknown. If a model is to be built from this information, then it will consider computing probabilities of survival after *t[1]* or *t[2]* rather than computing the direct event probabilities at those. You may think, why are we still making it complex by probabilistic approach? Why can't we just predict the time of the event directly? Uncertainty is the answer, and it is caused primarily by censoring. As we never know the actual time of event, we go by chances and *Theory of probability* is the best option we are left with.

But there is one argument that may work against Survival Analysis. Consider the same patient-doctor example. Let *t[Death]* be the actual time when the patient died, and it is still unknown to the doctor. Magnitude of the difference (*t[2]* − *t[Death]*) matters a lot here. And of course, the difference is caused by the uncertainty about *t[Death]*. If the overall system is too much sensitive about this difference, then doing Survival Analysis makes sense otherwise it is an overkill. Secondly, if (*t[2]* − *t[Death]*) is too small then we can ignore it and Survival Analysis is not needed there. Alternatively, a regression model can be built with *‘Time to failure’* (till time *t[2]*) as target variable. Then it can predict after how much time the next event will occur. Use cases like human-life analysis, drug testing, accurate prediction of failure time of some complex machines where huge cost of maintenance is involved are perfect candidates for doing Survival Analysis.

From the above discussions, three pre-conditions of performing Survival Analysis can be concluded as described below:

1.  Chances of Survival always decrease over time

2.  Exact time of events are unknown or censored

3.  High sensitivity about the uncertainty of actual event timings.

## Hazard Function

Conceptually, *hazard* is opposite to *survival*. It is the event rate or death rate (in case of analysis of impact of diseases on humans). It can also be termed as *failure rate*. A hazard function is represented as *h*(*t*).

Mathematically,

$$h_{T}(t) = {\lim\frac{\left. P\left( {t < T < t + ~\delta~} \right|T < t \right)}{\delta}}$$

*δ* → 0(2.1)

So, hazard at time *t* is potential per unit time for the event to occur given that the subject has survived till *t.* Basically, it the rate of event at time *t*. It is clear from the expression and definition that hazard is a rate rather than being a probability. Its value ranges from zero to infinity.

The following diagram explains the relationship between hazard and survival well.

![Figure 2.3](images/fig2_3.jpg)

Figure 2.3Survival vs hazard function comparison.

Hazard and survival functions are just two ways of specifying a survival distribution.

## Analysis of Relationships

Survival function can be written like below:

*S*(*t*) = *P*(*T* > *t*) = 1 − *P*(*T*  ≤ *t*)

Survival probability of a subject at time *t* gives the probability of that surviving after *t*.

Now, by the law of the probability, *P*(*T <= t*) gives nothing but the distribution function of a probability distribution. By theory, it is *P*(*–*∞ *< T <= t*). But in our case, as time scale *t* starts with zero it is equivalent to *P*(*0 < T <= t*).

*P*(*T <= t*) is also known as *cumulative risk function* and denoted by *F*(*t*). So, we can see that

*F*(*t*) = 1 − *S*(*t*)

From theory, we know that probability density function (denoted by *f* (*t*)) is the derivative of the distribution function. So,

$$f(t) = ~\frac{d}{dt}~F(t)$$

$$= \frac{d}{dt}~\left\lbrack 1 - S(t) \right\rbrack$$

$$= ~ - \frac{d}{dt}~S(t)$$(2.2)

Density function is the negative of the derivative of survival function.

From [Equation (2.1)](#02chap_02.xhtml_math2_1), by the theorem of conditional probability and omitting suffix *T*, we get expression of hazard function as

$$h(t) = ~\frac{f(t)}{S(t)}$$(2.3)

Basically, the hazard at time *t* is the probability that an event occurs in the very short neighborhood of time t divided by the probability that the subject is alive at time t. Being a ratio of two probabilities, *hazard* it is a rate rather than a probability itself.

*Cumulative hazard function* is the total hazard from zero to time *t*. It is given by

*H*(*t*)= ∫[0]^(*t*)*h*(*u*)*d**u*

Now, we will see how hazard and survival function can be related without using density function.

We know, that

$$\frac{d}{dx}{\log(x)} = ~\frac{1}{x}$$

and

$$\frac{d}{dx}{\log{~\left\lbrack f(x) \right\rbrack}} = ~\frac{1}{f(x)}~\frac{d}{dx}f(x)$$

We will use the above derivatives of [Equations (2.2)](#02chap_02.xhtml_math2_2) and [(2.3)](#02chap_02.xhtml_math2_3) to deduce the following:

$$h(t) = ~\frac{f(t)}{S(t)}$$

$$= ~ - \frac{1}{S(t)}\frac{d}{dt}~S(t)$$

$$= ~ - \frac{d}{dt}~log\left\lbrack S(t) \right\rbrack$$

So, by integrating both sides, we get

*l**o**g* [*S*(*t*)]=  − ∫[0]^(*t*)*h*(*t*)*d**t* = −*H*(*t*)

Hence,

*S*(*t*)= *e*^(−*H*(*t*))(2.4)

[Equation (2.4)](#02chap_02.xhtml_math2_5) is the formal relationship between *cumulative hazard* and *survival* function.

With all above analysis, we can see that survival and hazard are functions of time *t*. It seems like survival probability of a subject is dependent only on time. For now, assume that this is true. We call it *univariate model*. We will see in [Chapter 5](#05chap_05.xhtml) that how other factors can influence survival and hazard function along with time.

## Estimating Survival Distribution

We have discussed about survival and hazard functions. Survival distribution is nothing but a probability distribution. Now, the question arises: how to compute or estimate that probability distribution? From statistical theory, it can be modeled using either parametric or non-parametric approach.

Parametric approach goes with a strong assumption and uses pre-defined standard probability distribution. Note that only density function will be assumed over here. Later, survival function or hazard can be derived from density function. Standard probability distributions such as *exponential*, *Weibull*, *Gumbel*, etc. are good candidates for parametric density functions.

For non-parametric approach, none of the pre-defined distributions are used. Rather, a custom estimator is built from the dataset. One of the examples is *Kaplan-Meier* estimator. We will discuss parametric and non-parametric approaches in [Chapters 3](#03chap_03.xhtml) and [4](#04chap_04.xhtml), respectively.

Now, let us take an example and build a survival function from a real dataset. We will use *veteran* dataset distributed by R survival package ([http://www-eio.upc.edu/∼pau/cms/rdata/doc/survival/veteran.html](http://www-eio.upc.edu), [http://www-eio.upc.edu/∼pau/cms/rdata/datasets.html](http://www-eio.upc.edu)). We will read the dataset first.

![Listing 2.1](images/listing2_1.jpg)

Listing 2.1Read veteran dataset.

It is a typical survival analysis dataset and like the structure explained in [Chapter 1](#01chap_01.xhtml). It is a dataset containing lung cancer patients' information and their survival status for two different types of medical treatment. It contains *status* and *time* column which are our matter of interest. Column *status* indicates censoring status (patient has survived or not). There are two treatment groups – 1 and 2\. We will be interested only in *trt* = 1.

Now, we will use exponential function to model survival distribution (*lifelines* package has *ExponentialFitter*). It is a parametric approach.

![Listing 2.2](images/listing2_2.jpg)

Listing 2.2Fit exponential model on veteran dataset for treatment number 1.

*fit* function takes two arguments as *time* and *status* variables.

Let's now plot the survival and hazard functions.

![Listing 2.3](images/listing2_3.jpg)

Listing 2.3Plot survival and hazard functions for the fitted exponential model.

It produces following:

![Figure 2.4](images/fig2_4.jpg)

Figure 2.4Survival and hazard function plot for veteran dataset.

We can see that hazard function is constant. Reason will be explained next.

Probability density function (PDF) of *exponential* distribution is given by,

*f*(*t*) = *ρ**e*^(−*ρ**t*) (*ρ* is a constant)

From there, we get survival function

*S*(*t*)=  − ∫*f*(*t*)*d**t*

= *e*^(−*ρ**t*)(2.5)

And hazard,

$$h(t) = ~\frac{f(t)}{S(t)~} = ~\rho$$

So, it is proved that hazard function is a constant for *exponential* PDF. It can be interpreted by this statement ‘*death rate is constant for cancer patients*’.

### Predicting Survival Probability

As mentioned earlier, our discussion here will be limited to univariate models; hence, only time *t* is considered as independent variable. So, to get survival or event probability for any future event at any time instance *t*, only input to the survival distribution will be the *time* itself. We will see how to get probability of any future event with the test dataset.

We will split the dataset into *train* and *test*.

![Listing 2.4](images/listing2_4.jpg)

Listing 2.4Split veteran dataset into train and test.

Now build the model using *train* dataset.

![Listing 2.5](images/listing2_5.jpg)

Listing 2.5Fit exponential model on *train* dataset.

Then evaluate it with *test* dataset.

![Listing 2.6](images/listing2_6.jpg)

Listing 2.6Predict survival probabilities with the model for test dataset.

*estimated_sp* contains all estimated survival probabilities. Let us see its contents,

![Figure 2.5](images/fig2_5.jpg)

Figure 2.5Estimated survival probabilities.

It has probabilities of different time instances. For example, at time instance 384, probability of survival is almost 0.035.

### Computing Accuracy

How do we know that our estimation of survival probabilities is accurate? There is a technique to compute closeness of probability values of survival function.

From theory, *Brier Score* is a metric which can give accuracy of any probability measure compared to the actual. Mathematically, it is defined as

$$Brier\ Score = \ \frac{1}{n}{\sum\limits_{i = 1}^{n}{(f_{i} - \ o_{i})}^{2}}$$

where *f[i]* = estimated probability, *o[i]* = actual output (0 or 1)

Actual output will be status indicator (0 or 1). It is analogous to the survival analysis censoring status. Status values as 0 and 1 indicate probability as 0 and 1, respectively. Brier Score is like *mean squared error* of probabilities. A lower value indicates better result.

We will use a custom function to compute Brier Score.

![Listing 2.7](images/listing2_7.jpg)

Listing 2.7Function to compute Brier Score for any survival model.

Now, to get the accuracy of the exponential model, we need to compare the estimated probabilities and the existing censoring status.

![Listing 2.8](images/listing2_8.jpg)

Listing 2.8Use *brier_score* function to compute accuracy of the model.

Observe that, ‘*status’* and *estimated_sp* is not directly comparable as the later one is used for survival probability whereas *‘status’* gives the event chances for time less than a fixed value. That's why complement of *estimated_sp* (which is 1- *estimated_sp*) has been used.

So, Brier Score of exponential model is around 0.33\. This can be improved with a better model. We will see those topics in later chapters.

## Mean and Median Survival Time

Mean survival time of a subject is the area under the survival curve from zero to maximum time. It is given by

$$\mu = ~{\int\limits_{0}^{tmax}{S(t)dt}}$$

But this will only hold true if the area under the survival curve is finite. It the average survival time for any subject under consideration.

Median survival time at which survival probability is 0.5\. But if, the survival distribution is not continuous, then it is taken as the smallest time *t* for which *S*(*t*) <= 0.5 (as there may be multiple values of *t* for which condition *S*(*t*) <= 0.5 may be true).

# Chapter 3Parametric Models

DOI: [10.1201/9781003255499-3](https://doi.org/10.1201/9781003255499-3)

In [Chapter 2](#02chap_02.xhtml), we discussed the basic statistical theory of survival analysis. We know that survival and hazard functions are the basic building blocks of analysis. It is super important to estimate these functions properly. We discussed at a high level about parametric and non-parametric approaches. Parametric models are often easier to work with. In traditional machine learning, linear regression, logistic regression and Poisson regression are some of the common parametric models that are used for health sciences domain. These models are nothing but applications of standard statistical distributions which are well-defined and suitable for specific domains. For survival analysis also, we have a series of parametric models such as *exponential, Weibull*, *Gumbel*, etc. We already saw an example of model fitting with exponential distribution in [Chapter 2](#02chap_02.xhtml). In this chapter, we will explore about *Weibull* and *Gumbel* and discuss *exponential* in greater detail.

## Maximum Likelihood Estimation (MLE) of Parameters

Each of the probability density functions is associated with one or more parameters. For example, an exponential density function,

*f*(*t*)= *ρ**e*^(−*ρ**t*)

where *ρ* is the parameter and *t* is the random variable. Value of *ρ* must be supplied externally. Now, the question is: how to calculate the optimal value? We will discuss this technique now.

A probability density function may have multiple parameters. We must find out optimal values for each of those. Of course, an optimal value will maximize the survival probability of the subject.

In general, *maximum likelihood estimation* (*MLE*) is an optimization technique for parameters of any probability distribution. Under the assumption of the probability distribution suggested by MLE, the observed dataset will be most probable. It does so by maximizing the total likelihood of the observed dataset with respect to the distribution parameters. Mathematically, if *p*(*x*, *θ*) is the probability density function where *x* is the random variable and *θ* is the parameters, then total likelihood for *n* data instances is given by

$$L = ~{\prod\limits_{i = 1}^{n}{p\left( x_{i},~\theta \right)}}$$

Our objective is to maximize *L* and find out optimal value of *θ*.

As the above expression is a product of all likelihoods, maximizing this would be difficult. A better approach is to take the natural log and then maximize. This is known as log-likelihood. It is given by

$$\log{L~ = {\log{\prod\limits_{i = 1}^{n}{p\left( {x_{i},~\theta} \right)}}}}$$

    $$= {\sum\limits_{i = 1}^{n}{\log{p\left( {x_{i},~\theta} \right)}}}$$

Now, the problem becomes maximizing a summation expression, which is easier. Of course, maximization is done by taking partial derivative with respect to *θ*, equating it to zero and solve for *θ*. It is given by

$$\frac{\partial\left( {\log L} \right)}{\partial\theta} = 0$$

If the solution of the above equation is $\hat{\theta,}$ then we will use *p*(*x*[*k*], *θ̂*) to compute probability of an unknown data instance *x*[*k*].

### MLE for Survival Function

The same approach can be taken to estimate parameter of the survival distribution. A subject observed to fail at *t* contributes a term *f*(*t*, *θ*) to the total likelihood, where *f* is the density function. Similarly, the subject which survives after time *t* contributes *S*(*t*, *θ*) to the total likelihood. So, full likelihood for *n* independent subjects is then

$$L = ~{\prod\limits_{i = 1}^{n}{\left\lbrack f\left( {t,~\theta} \right) \right\rbrack^{c}~\left\lbrack {S(t,~\theta)\rbrack}^{1 - c} \right.}}$$(3.1)

where *c* is the indicator of censoring. *c* = 0 indicates censoring and survival is evaluated at *t* while probability density function (PDF) gets canceled. *c* = 1 indicates occurrence of event and PDF gets evaluated while cancelation happens for survival function.

*Log-likelihood* expression of [Equation (3.1)](#03chap_03.xhtml_math3_1) is given by

log *L*= ∑*c*log *f*(*t*, *θ*)+ ∑(1 − *c*)log *S*(*t*, *θ*)(3.2)

Since *f*(*t*) = *h*(*t*)*S*(*t*), [Equation (3.2)](#03chap_03.xhtml_math3_2) can be re-written as

log *L* = ∑*c* *l**o**g**h*(*t*, *θ*)+ ∑log *S*(*t*, *θ*)(3.3)

Solving for *θ* gives its MLE. We can then use this *θ* value to compute survival probability. We will discuss about the values of respective parameters for *Weibull*, *Gumbel* and *exponential* distribution.

We already discussed in [Chapter 2](#02chap_02.xhtml) that for now all our discussion will assume that survival distribution is only dependent on time variable *t*. Subsequent discussions on individual probability distributions will also hold this true. We will see how survival distribution depends on other features along with time in [Chapter 5](#05chap_05.xhtml).

## Weibull Distribution

*Weibull* is one of the most popular distributions for modeling survival analysis-related problems. Its probability density function is given by

*f*(*t*)= *κ**ρ*(*ρ**t*)^(*κ* − 1) *e*^(−(*ρ**t*)^(*κ*))

where *ρ* and *κ* are distribution parameters and *t* is the random variable denoting time. Metallic equipment of any running mechanical systems is prone to erosion, thus having a predictable failure time. *Weibull* is considered ideal for modeling these types of use cases in material science. *ρ* and *κ* are known as *scale* and *shape* parameters.

We will now plot a Weibull density with randomly generated data from a given Weibull distribution. The following python code can do that:

![Listing 3.1](images/listing3_1.jpg)

Listing 3.1Generation of Weibull density plot.

*rvs* stands for *random variates.* This function generates a series of data from a Weibull distribution with a given shape and scale parameter. There is a third parameter *location(loc)* which is used for variable shifting, if needed, though it is not required in the original formulae of the PDF. That is why it is set as zero. Its output is shown below:

Hazard and survival distributions for *Weibull* are given by

*h*(*t*)= *κ**ρ*(*ρ**t*)^(*κ* − 1)

*S*(*t*)= *e*^(−(*ρ**t*)^(*κ*))

So, hazard, i.e., event/failure rate depends on time. Value of parameter *κ* determines the direction of dependence. For different values of *κ*, hazard behaves in the following ways:

1.  For *κ*, hazard becomes constant and *f(t)* becomes an *Exponential* distribution.

2.  For *κ* > 1, hazard increases with time.

3.  For *κ* < 1, hazard decreases with time.

### *MLE for* ρ **ρ** *and* κ **κ**

Optimal values of *ρ* and *κ* can be found by maximum likelihood estimation (MLE). Log-likelihood expression of survival function for *Weibull* is given by (obtained from [Equation [3.3]](#03chap_03.xhtml_math3_3)),

log *L*= ∑*c*log [*κ**ρ*(*ρ**t*)^(*κ* − 1)]+ ∑log [*e*^(−(*ρ**t*)^(*κ*))]

   = ∑*c*log *κ* + ∑*c**κ*log *ρ* + (*κ* − 1)∑log *t*− *ρ*^(*κ*)∑*t*^(*κ*)(3.4)

Estimated statistic for *ρ* is obtained by solving equation $\frac{\partial\left( {\log\left. L \right)} \right.}{\partial\rho~} = 0$ and is given by

$$\hat{\rho} = ~\left( {\sum\frac{c}{t^{\kappa}}} \right)^{1/\kappa}$$

And for *κ*, solution of the [Equation (3.5)](#03chap_03.xhtml_math3_5) is needed,

$${\sum\frac{c}{\kappa}} + ~{\sum{\log t}} - ~\frac{\sum{ct^{\kappa}{\log t}}}{\sum t^{\kappa}}~ = 0$$(3.5)

Observe that analytically finding the solution of [Equation (3.5)](#03chap_03.xhtml_math3_5) for *κ* is complex. Basically, there is no analytical closed-form solution for *κ*. Therefore, it is always recommended to use a numerical technique such as *Newton–Raphson* or *Nelder–Mead.* In fact, python library *lifelines* uses *Nelder–Mead* technique only.

Though detailed discussions about numerical solutions for non-linear equations like this are out of our scope, we will take a look at one of the popular methods of *Newton–Raphson* very briefly for reader's convenience.

### Newton–Raphson Method for Solving MLE Equation

MLE equation can be written as *f*(*x*) = 0, where *x* is the hyper-parameter of the survival model and *f*(*x*) is the partial derivative of the log-likelihood with respect to *x* only. This method iteratively updates *x* and, in each iteration, we get a better estimate as *x*^′. This step is written as

$$x^{'} = x - ~\frac{f(x)}{f^{'}(x)}$$

where *f*^′(*x*) is the derivative of *f*(*x*). Iteration starts with some random value of *x* and it stops when *x* − *x*^′ is less than some specified threshold, i.e., there is not enough change in *x* between last two consecutive iterations.

For very complex functions, finding derivative analytically is also a challenge, i.e., complete algebraic form of *f*^′(*x*) may not be known beforehand. Hence, numerical derivative at any point is the solution. For that, we must start with two random values: *x*[1] and *x*[2] for *x*. Then, the next step value *x*[3] can be found as

$$x_{3} = ~x_{2} - ~f\left( x_{2} \right)~\frac{x_{2} - ~x_{1}}{f\left( x_{2} \right)~ - ~f\left( x_{1} \right)}$$

It is a variation of *Newton's* method and is known as *secant* method. Iteratively, the process goes on until we get some optimal value of *x*. Thus, our problem of finding solution for the non-linear MLE equation is solved.

Now, we will try to solve a practical use case using Weibull distribution. We will use *Stanford heart transplant* dataset ([http://www-eio.upc.edu/∼pau/cms/rdata/doc/survival/stanford2.html](http://www-eio.upc.edu)).

![Listing 3.2](images/listing3_2.jpg)

Listing 3.2Reading ***Standford*** dataset.

It shows survival time (*time* column) and censoring status (*status* column). Like [Chapter 2](#02chap_02.xhtml), we will take a similar approach here and divide the dataset into train and test and then build the model.

![Listing 3.3](images/listing3_3.jpg)

Listing 3.3Fitting Weibull model on training data of Standford dataset.

Let us now plot hazard, survival and cumulative hazard function values over time.

![Listing 3.4](images/listing3_4.jpg)

Listing 3.4Plotting hazard functions of the fitted ***Weibull*** model.

It produces the following:

We can see that hazard plot is justifying expression *h*(*t*)= *κ**ρ*(*ρ**t*)^(*κ* − 1) for *Weibull* distribution.

Estimated parameters are

![Listing 3.5](images/listing3_5.jpg)

Listing 3.5Showing estimated parameters of Weibull model.

Names may be little confusing. *lifelines* library has named *κ* as *rho_* and 1/*ρ* as *lambda_*. So, values are given according to that.

Now, let us test the accuracy on the test dataset. We will use *Brier Score* (refer to [Chapter 2](#02chap_02.xhtml)) as metric.

![Listing 3.6](images/listing3_6.jpg)

Listing 3.6Compute Brier Score on the test data.

### Confidence Intervals of Survival Function

If we observe [Figure 3.2](#03chap_03.xhtml_fig3_2), we can see there are expanded regions around each of the curve. These regions are shown more clearly in [Figure 3.3](#03chap_03.xhtml_fig3_3).

![Figure 3.1](images/fig3_1.jpg)

Figure 3.1Plot of Weibull distribution.

![Figure 3.2](images/fig3_2.jpg)

Figure 3.2Survival, hazard, and cumulative hazard plot.

![Figure 3.3](images/fig3_3.jpg)

Figure 3.3Uncertainty–Confidence intervals.

These indicate statistical limits of the survival function at any time instance *t.* Technically, these are known as *confidence intervals* (CI). It indicates the amount of uncertainty involved in the predicted survival probability. Uncertainty is related to the risk associated with the prediction. It is the potential or probable error. Now, the question is: what will we do with the risk assessment if we already know the survival probability? Risk assessment helps a lot in taking some crucial decisions, especially if the survival probability contributes to financial aspects in any business. One example could be deciding a senior citizen's life insurance premium if he/she is prone to disease. Risks associated with the survival probability of that person can be added as a weightage factor in the premium calculation.

Now, let us see how we can compute CI for *Weibull* distribution. CI for any normal distribution is easy to compute with three-sigma rule. But survival distributions (in present case, it is *Weibull*) is not normal in nature. Direct three-sigma rule is not applicable there. As a workaround, log-log transformation is applied on the survival distribution to improve its convergence to normality, i.e., the distribution becomes approximately normal. By some additional manipulation, we can get (1 − *α*) * 100% upper control limits (UCL) and lower control limits (LCL) of a survival estimate *Ŝ*(*t*) as

$${\exp\left\{ {{\log\left( {\hat{S}(t)} \right)}{\exp\left( \frac{z_{\alpha/2}}{\left. \sqrt{}n \right.} \right)}} \right\}}~ \leq \hat{S}(t) \leq ~{\exp\left\{ {{\log\left( {\hat{S}(t)} \right)}{\exp\left( \frac{{- z}_{\alpha/2}}{\left. \sqrt{}n \right.} \right)}} \right\}}$$

where value *z* is drawn from a standard normal distribution.

Weibull API of *lifelines* already provides CI values for all time instances. But, for our understanding of the concept, one function is implemented like below:

![Listing 3.7](images/listing3_7.jpg)

Listing 3.7Compute CI limits for ***Weibull*** survival distribution.

We can see that *z* is kept at 1.96, which is the standard normal distribution value for 95% level of significance. Now, this function can be used over training dataset like below:

![Listing 3.8](images/listing3_8.jpg)

Listing 3.8Call ***compute_confidence_interval*** function on training dataset.

And it produces the following result:

![Figure 3.4](images/fig3_4.jpg)

Figure 3.4Result showing CI limits for various time instances.

## Gumbel Distribution

Sometimes, log transformation on time scale is needed if time differences of events are very large. From data science practice, it is known that log transformation helps to mitigate effect of outliers. Same can be applied here also. But it influences the distribution. Log transformation converts the *Weibull* density to *Gumbel* density. Before going into that detail, we need to understand the effect of variable transformations, in general, on integrals.

### Transformation of Variables for Integrals – Jacobian

Consider a double integral,

∬*f*(*x*, *y*) *d**x**d**y*.

Suppose we want to replace variables *x* *a**n**d* *y* by *u* *a**n**d* *v* respectively. So, *f*(*x*, *y*) will be transformed into some function *g*(*u*, *v*). The *Jacobian* of this change of variables is defined as the determinant of the partial derivative matrix like below:

$$J = \left| \begin{matrix} {\frac{\partial x}{\partial u}~\frac{\partial x}{\partial v}~} \\ {\frac{\partial y}{\partial u}~\frac{\partial y}{\partial v}} \end{matrix} \right|$$

We know that determinant is the factor by which area changes due to transformation of variables. As any integral is nothing but an area so, the integral mentioned above can be re-written as

∬*f*(*x*, *y*) *d**x**d**y*= ∬*g*(*u*, *v*) *J* *d**u**d**v*

The above relation is true for single well as multi-variables case. This concept is used to derive Gumbel distribution.

### Inception of Gumbel Distribution

Let us consider transformation variable *u* as *u =* log *t*, i.e., log transformation of time scale of survival dataset. If there are two random variables *u* and *t*, where *p*[*u*](*u*) and *p*[*t*](*t*) are their respective probability density functions, then from the concept of variable transformation effect on integrals, we can say

$$J = ~\left| \frac{dt}{du} \right|$$

As it is single variable case, partial derivative can be replaced by full derivative. Basically, probability density functions are nothing but integrals and the probability is the area under them. So,

$$p_{u}(u) = p_{t}(t)~\left| \frac{dt}{du} \right|$$(3.6)

As *u =* log *t*, then *t*= *e*^(*u*) and $\frac{dt}{du} = ~e^{u}$.

Now, we will apply this transformation on PDF of *Weibull*, i.e.,

*p*[*t*]^(*W**e**i**b**u**l**l*)(*t*)= *κ**ρ*(*ρ**t*)^(*κ* − 1) *e*^(−(*ρ**t*)^(*κ*)).

Then using [Equation (3.6)](#03chap_03.xhtml_math3_6), we get

*p*[*u*](*u*)= *κ**ρ*(*ρ**t*)^(*κ* − 1) *e*^(−(*ρ**t*)^(*κ*))*e*^(*u*)

    = *κ**ρ*(*ρ**e*^(*u*))^(*κ* − 1) *e*^(−(*ρ**e*^(*u*))^(*κ*)) *e*^(*u*) (*r**e**p**l**a**c**i**n**g* *t* *w**i**t**h* *e*^(*u*))

Rearranging the expression, we get

*p*[*u*]^(*G**u**m**b**e**l*)(*u*)= *κ**ρ*^(*κ*)*e*^(*κ**u* − *ρ*^(*κ*)*e*^(*κ**u*))(3.7)

[Equation (3.7)](#03chap_03.xhtml_math3_7) is the probability density function of *Gumbel* distribution with random variable *u* which is log-transformed time. It is a distribution of maximum number (or minimum) among set of samples of different distributions. It follows the family of *extreme value distributions.*

We will now plot a Gumbel density with randomly generated samples like we did for Weibull. The following python code can do that:

![Listing 3.9](images/listing3_9.jpg)

Listing 3.9Generation of Gumbel density plot.

And it produces the following graph:

![Figure 3.5](images/fig3_5.jpg)

Figure 3.5Plot of Gumbel distribution.

### Survival and Hazard Function of Gumbel Distribution

Survival function of *Gumbel* is given by

*S*(*u*)= *e*^(−*ρ*^(*κ*)*e*^(*κ**u*))

And hazard function is given by

*h*(*u*)= *κ**ρ*^(*κ*)*e*^(*κ**u*)

*Gumbel* distribution is often called *log-Weibull* distribution. As mentioned earlier, the distribution of maximum number among a set of numbers follows Gumbel distribution. If these numbers indicate measurement, then distribution of maximum numbers can capture extreme values. Hence, *Gumbel* distribution is useful in modeling any sort of unnatural or extreme behavior (especially modeling natural calamities such as extreme earthquake, flood, etc.). In simple terms it is useful for “*rare events*”.

If *Weibull* modeling does not give good accuracy for rare events, then we can log-transform the time variable and use *Gumbel* distribution to model a use case for survival analysis.

## Exponential Distribution

We already saw one example of *exponential* density in [Chapter 2](#02chap_02.xhtml). Here we will discuss it in more detail. Density, survival and hazard functions are given by

*f*(*t*)= *ρ**e*^(−*ρ**t*)

  *S*(*t*)= *e*^(−*ρ**t*)

  *h*(*t*)= *ρ*

Hazard is a constant for *exponential* distribution. It reflects the property of the distribution reasonably called *lack of memory*. It is ideal for situations where event rate does not change over time.

### *MLE for* ρ **ρ**

*Exponential* density has only parameter *ρ*. Like *Weibull*, best value for *ρ* can be estimated by ML. Log-likelihood expression obtained from [Equation (3.3)](#03chap_03.xhtml_math3_3) is given by

log *L*= ∑*c* *l**o**g**ρ*+ ∑log [*e*^(−*ρ**t*)]

   = ∑*c* *l**o**g**ρ*− *ρ* ∑log *t*

Estimated statistic for *ρ* is obtained by solving equation $\frac{\partial\left( {\log\left. L \right)} \right.}{\partial\rho~} = 0$ and is given by

$$\rho = ~{\sum\frac{c}{t}}$$

*c* is as usual a censoring indicator. It takes values 0 or 1 at different time instance *t*.

We will now model the same *Stanford heart transplant* problem with *exponential* distribution.

![Listing 3.10](images/listing3_10.jpg)

Listing 3.10Fit exponential model and plot hazard function.

It produces the following graph:

![Figure 3.6](images/fig3_6.jpg)

Figure 3.6Survival, hazard, cumulative hazard plot for ***exponential***.

Value of the distribution parameter is

![Listing 3.11](images/listing3_11.jpg)

Listing 3.11Show parameters of ***exponential*** model.

*lifelines* library uses name *lamda_* for variable *ρ*. Value of *lamda_* is 1/ *ρ*.

## Comparison of Models

We saw how we can use *Brier Score* to get the accuracy of any model. It can be used for comparing models coming from different distributions. Like any other accuracy metric, *Brier Score* is preferable to use on test dataset or cross validation set. But there is a common problem like any other traditional machine learning model. It is *training time* for very large dataset. For survival models, mostly MLE is considered as training. Few of them rely on complex iterative numerical techniques for solving the MLE equation. Cross validation technique while training will be quite time-consuming in that case. We will also discuss some other challenges regarding this in [Chapter 5](#05chap_05.xhtml) while dealing with covariates. But for now, the challenge is time. To solve this, an alternative metric is chosen which can be computed on the training data while doing the training itself. We will discuss it next.

### Akaike Information Criterion (AIC)

Akaike information criterion (AIC) is given by the expression

*A**I**C*=  − 2log *L* + 2*k*

where log *L* is the log-likelihood of the model and *k* is the number of parameters. Log-likelihood is computed on the training dataset while building the model. Parameter *k* denotes number of parameters of the underlying probability distribution family. Low AIC score indicates a better model. Now, let us compare our two models, *Weibull* and *exponential* on the entire training dataset.

![Listing 3.12](images/listing3_12.jpg)

Listing 3.12Show AIC values of ***exponential*** and ***Weibull*** model.

Weibull is a better model designed on the training dataset as it has lower AIC. AIC penalizes complex models with higher number of parameters. A simpler model with fewer parameter is always preferable over any other one where difference in log-likelihood is negligible. AIC score abides by this principle and gives results accordingly.

# Chapter 4Non-Parametric Models

DOI: [10.1201/9781003255499-4](https://doi.org/10.1201/9781003255499-4)

We discussed various statistical and parametric approaches of modeling survival distributions in [Chapter 3](#03chap_03.xhtml). But in most of the cases, especially with human or animal survival or some bio statistics use case, it is hard to know parametric probability distributions beforehand. In this chapter, we will discuss non-parametric estimations of survival distributions. Our discussion will start with *Kaplan–Meier* (KM) estimator.

## Kaplan–Meier Estimator

In parametric approaches, we saw how we assumed one mathematical form of the distribution and tried to fit that into our dataset. Here the advantage is that we know the formulae of the density and distribution function and the maximum likelihood estimation (MLE) can guide us to find out optimal values of parameters. On the other hand, non-parametric models are known to be distribution-free. We cannot assume any concreate mathematical formulae for the probability density. Probability computation must be done here intuitively. *Kaplan–Meier* estimator is one of the most widely used non-parametric techniques for modeling survival distributions. Let us now discuss its details.

Suppose *n[i]* is the population size at risk at time instance *t[i]* and *d[i]* is the number of events occurred at *t[i]*, then survival probability function is estimated by

$$S_{KM}(t) = ~{\prod\limits_{t_{i} < t}\left( {1 - ~\frac{d_{i}}{n_{i}}} \right)}$$

*d[i]* and *n[i]* are simple counts from the population. $\frac{d_{i}}{n_{i}}$ is the event or failure probability at time instance *t[i]*. *n[i]* is cumulative in nature and keeps on getting updated over the time as the number of events affects total population. Following relationship holds true if the event is a death event and it reduces the population size,

*n*[*i* + 1] = *n*[*i*] − *d*[*i*]

Let us consider *Stanford2* dataset again.

![Listing 4.1](images/listing4_1.jpg)

Listing 4.1Read *Standford* dataset.

None of the records is repeated over here and the total risk set size is 184, i.e., the total of number of records. Let us now sort the records by *time* column and check how many deaths happened in each time instance.

![Listing 4.2](images/listing4_2.jpg)

Listing 4.2Group by *Standford* dataset by *time* and plot time vs event.

>We will a get a graph like below:

![Figure 4.1](images/fig4_1.jpg)

Figure 4.1Count plot of time vs event for *Standford* dataset.

It shows that for few time instances, there are multiple deaths, and hence *d[i]* > 1\. Let us have a look at the dataset sorted by time.

![Listing 4.3](images/listing4_3.jpg)

Listing 4.3Show *Standford* dataset records sorted by *time*.

We can count *d[i]*, keep on updating *n[i]* and compute the KM estimator for each time entry. Step-wise values for first three time instances will be like below:

**Table 4.1** Step-Wise Computation of KM Estimator

| *t[i]* | *d[i]* | *n[i]* | *d[i]/n[i]* | *S[KM](t)* |
| --- | --- | --- | --- | --- |
| 0.5 | 1 | 184 | 1/184 | $\left( {1 - \frac{1}{184}} \right)$ |
| 1.0 | 2 | 183 | 2/183 | $\left( {1 - \frac{1}{184}} \right) \times \left( {1 - \frac{2}{183}} \right)$ |
| 2.0 | 1 | 181 | 1/181 | $\left( {1 - \frac{1}{184}} \right) \times \left( {1 - \frac{2}{183}} \right) \times \left( {1 - \frac{1}{181}} \right)$ |

We can observe that *n[i]* is getting updated over time and is decreasing. *S[KM]*(*t*) is as usual the survival probability at time *t*.

### Derivation of S[KM](t)

Expression of *S[KM]* (*t*) can be derived from the MLE process like other models. This discussion will be core mathematical in nature. Readers who are not interested may skip this.

From the probability computation discussion with *veteran* dataset, we can see that time should be considered discrete rather than continuous for KM estimator (at least to evaluate its expression). If discreate hazard rate is *h[i]*, then survival function can be defined as

$$S_{KM}(t) = ~{\prod\limits_{t_{i} < t}\left( {1 - h_{i}} \right)}$$

Likelihood expression is given by (from our discussion in [Chapter 3](#03chap_03.xhtml))

$$L = ~{\prod\limits_{t_{i} < t}{h_{i}}^{d_{i}}}\left( 1 - h_{i} \right)^{n_{i} - d_{i}}$$

(As there are *d*[*i*] number of events)

We must find out an optimal $\hat{h_{i}}$ for which *L* has a maximum value. Log-likelihood expression is now given by

log *L*= ∑[*d*[*i*]log *h*[*i*] + (*n*[*i*] − *d*[*i*])log (1−*h*[*i*])]

Now, $\frac{\partial logL}{\partial h}$ is given by

$$\frac{\partial logL}{\partial h} = ~\frac{d_{i}}{h_{i}} - ~\frac{n_{i} - d_{i}}{1 - h_{i}}$$

Equating $\frac{\partial logL}{\partial h} = 0$ and solving for *h*, we get the optimal value *ĥ*,

$$\hat{h} = ~\frac{d_{i}}{n_{i}}$$

Putting *ĥ* in *S*[*K**M*](*t*), we get the final expression which we just used for probability computation for *veteran* dataset.

$$S_{KM}(t) = ~{\prod\limits_{t_{i} < t}\left( {1 - ~\frac{d_{i}}{n_{i}}} \right)}$$

Now, we will use Python *lifelines* library to model the KM estimator with veteran dataset.

![Listing 4.4](images/listing4_4.jpg)

Listing 4.4Fit KM model for Standford dataset with *lifelines* API.

Let us see the survival function plot.

![Listing 4.5](images/listing4_5.jpg)

Listing 4.5Plot survival function of the fitted KM model.

And it produces the following plot:

![Figure 4.2](images/fig4_2.jpg)

Figure 4.2Survival function plot of fitted KM model.

The curve looks exactly like what was depicted in [Chapter 2](#02chap_02.xhtml). Due to its discrete nature, KM estimate curves always produce step-wise looks.

### Computation of Survival Function for Unknown Time Instance

Now, we will get the survival probabilities for three different time instances using the built model.

![Listing 4.6](images/listing4_6.jpg)

Listing 4.6Get survival probabilities for three time entries using fitted model.

If we have a look at the dataset, we will notice that time instance 2878.0 is present there, but 1.5 and 3500.0 are new data points. It is a quite normal case and not a big deal for a parametric model. For example, had it been modeled using *Weibull* distribution, we could easily get the survival probability for any time as we have the formulae for the probability density function and survival function. Let us see this in detail. Survival function for *Weibull* distribution

*S*[*W**e**i**b**u**l**l*](*t*)= *e*^(−(*ρ**t*)^(*κ*))

We know the estimates for *ρ* and *κ* are *ρ̂* and $\hat{\kappa,}$ respectively. So, the survival probability at 3500.0 would be

*S*[*W**e**i**b**u**l**l*](3500.0)= *e*^(−(3500.0*ρ̂*)^(*κ̂*))

It is easy to compute. But for a non-parametric model, it is not. There is an event occurred at 2878.0, and hence *n*[*i*] *a**n**d* *d*[*i*] can be obtained for that time instance and KM estimates can be computed. But what about 1.5 and 3500.0? There may or may not be any event and somehow that was not captured in the dataset. To compute Kaplan–Meier estimate, we must know *n*[*i*] *a**n**d* *d*[*i*]; otherwise by theory, computation is not possible. Unlike *Weibull*, it does not provide a concrete algebraic function of time *t* for survival probability. But still, we can see that *KaplanMeierFitter* from *lifelines* library can provide us the probabilities for these unknown timestamps. How is that possible? *Linear interpolation* is the answer. *Interpolation* is one of the very common estimation techniques. For our convenience, we will discuss it in very short in regard to KM estimation.

If there are any two existing time instances *t[a]* and *t[b]*, corresponding available survival probabilities *S[a]* and *S[b]*, then survival probability *S[x]* for any unknown time instance *t[x]* can be found by linear interpolation like below:

$$S_{x} = ~S_{a} + \left( S_{b} - ~S_{a} \right)\frac{t_{x} - t_{a}}{t_{b} - t_{a}}$$

where *t*[*a*] < *t*[*x*] < *t*[*b*].

When we have a collection of unknown time instances for which survival probabilities are to be found out, we can do a series of binary search to find out upper and lower bound (*t[b]* and *t[a]*, respectively) pair for each time instance from the existing time values. Thus, we have a collection of linear interpolation models like above for each time bound pair. Our job is done then. Using the models, we can find out corresponding *S[x]* values.

### Confidence Intervals of the Survival Function – Greenwood's Estimator

We already discussed about concept and importance of confidence intervals in [Chapter 3](#03chap_03.xhtml). For *Kaplan–Meier* model, one technique known as *Greenwood's formula* is used to compute confidence intervals. Before that, we need a basic idea of Taylor series approximated as explained next.

Taylor series expansion says that a function *f*(*x*) can be approximated about point *x* = *a*  with the expansion like below:

$$f(x) = f(a) + f^{'}(a)\left( {x - a} \right) + ~\frac{f^{''}(a)}{2!}(x - a)^{2} + \ldots + \frac{f^{n}(a)}{n!}\left( {x - a} \right)^{n} + .$$

where $f^{'}(x) = ~\frac{\partial f(x)}{\partial x}$ and $f^{'}(a) = ~\left. \frac{\partial f(x)}{\partial x} \right|_{x = a}$.

For our convenience, we will consider only first two terms of the series,

*f*(*x*) ≅ *f*(*a*) + *f*^′(*a*)(*x* − *a*)

As variance is only affected by scale and not by origin, an estimation of variance of *f* (*x*) would be

$$\hat{var}\left\lbrack {f(x)} \right\rbrack = \left\lbrack f^{'}(a) \right\rbrack^{2}~var\left( {x - a} \right)$$

Now, to derive CI, we can start by finding an approximation of log *x* which will become useful later. Here, *f*(*x*) = log *x* and *a*= *μ* (*m**e**a**n* *o**f* *x*), so using Taylor series,

$$\log x\ = \log\mu + (x - \mu)\frac{1}{\mu}\ (\text{As~}f^{\text{'}}(x) = \frac{1}{x},~\text{~hence~}f^{\text{'}}(\mu) = \frac{1}{\mu})$$

And we get the estimation of variance of log *x*,

$$\hat{var}\left\lbrack {\log x} \right\rbrack = \left\lbrack f^{'}(\mu) \right\rbrack^{2}~var\left( {x - \mu} \right)$$

$$= ~\frac{\hat{\sigma^{2}}}{\mu^{2}}$$

where $var\left( {x - \mu} \right) = ~\hat{\sigma^{2}}$).

Taking the logarithm of *S*[*K**M*](*t*), we get

$${\log\left\lbrack S_{KM}(t) \right\rbrack} = ~{\sum{\log\left( {1 - ~\frac{d_{i}}{n_{i}}} \right)}}$$

$$= ~{\sum{\log\hat{p_{i}}}}$$

where $\hat{p_{i}} = ~1 - ~\frac{d_{i}}{n_{i}}$).

One interesting point to be noted here, number of events *d*[*i*] follows a Binomial distribution with parameters (*n[i]*, *p[i]*) and its variance would be *n*[*i*]*p*[*i*](1 − *p*[*i*]). A good estimate of *p*[*i*] is $\hat{p_{i}}$ as given above. We therefore have

$$var\left( \hat{p_{i}} \right) = var\left( {1 - ~\frac{d_{i}}{n_{i}}} \right)$$

$$= ~\frac{var\left( d_{i} \right)}{{n_{i}}^{2}}$$

$$= ~\frac{n_{i}p_{i}\left( 1 - p_{i} \right)~}{{n_{i}}^{2}}$$

$$\cong \frac{\hat{p_{i}}\left( 1 - \hat{p_{i}} \right)~}{n_{i}}$$

From the expression of $\hat{var}\left\lbrack {\log x} \right\rbrack$, we can get an estimate of $var\left\lbrack {\log\hat{p_{i}}} \right\rbrack$ in a similar manner.

$$\hat{var}\left\lbrack {\log\hat{p_{i}}} \right\rbrack = ~\frac{var\left( \hat{p_{i}} \right)}{\left\lbrack E\left( \hat{p_{i}} \right) \right\rbrack^{2}}$$

$$= ~\frac{\hat{p_{i}}\left( 1 - \hat{p_{i}} \right)~}{n_{i}{\hat{p_{i}}}^{2}}$$

$$= \frac{1 - \hat{p_{i}}~}{n_{i}\hat{p_{i}}}$$

So,

$$\hat{var}\left\lbrack {\sum{\log\hat{p_{i}}}} \right\rbrack = ~{\sum\frac{1 - \hat{p_{i}}~}{n_{i}\hat{p_{i}}}}$$

And from expansion of Taylor series, we get

$${{{var~}\left\lbrack \log \right.}{\left\lbrack \hat{S_{KM}}(t) \right\rbrack\rbrack}} = ~\frac{var\left\lbrack \hat{S_{KM}}(t) \right\rbrack}{\left. \hat{\left\lbrack S \right._{KM}}(t) \right\rbrack^{2}}$$

As we know, ${{{var~}\left\lbrack \log \right.}{\left\lbrack S_{KM}(t) \right\rbrack\rbrack}} = \hat{var}\left\lbrack {\sum{\log\hat{p_{i}}}} \right\rbrack,~$ then

$$var\left\lbrack {\hat{S_{KM}}(t)} \right\rbrack = ~\left. \hat{\left\lbrack S \right._{KM}}(t) \right\rbrack^{2}~{\sum\frac{1 - \hat{p_{i}}~}{n_{i}\hat{p_{i}}}}$$

Standard error of *S*[*K**M*](*t*) is then given by

$$s\left\lbrack \hat{S_{KM}}(t) \right\rbrack~ = \hat{S_{KM}}(t)~\sqrt{\sum\frac{1 - \hat{p_{i}}~}{n_{i}\hat{p_{i}}}}$$

This is known as *Greenwood's* estimate of *standard error.*

If *S*[*K**M*](*t*) follows normal distribution, then we can find out confidence intervals by ranges as given by

$$CI\left\lbrack {\hat{S_{KM}}(t)} \right\rbrack = ~\hat{S_{KM}}(t)~ \pm z_{\alpha/2}s\left\lbrack \hat{S_{KM}}(t) \right\rbrack$$

where *z* follows standard normal distribution *N*(0,1) and *α* is level of significance.

But there is a small problem. As it is a non-parametric technique, we do not really know whether *S*[*K**M*](*t*) follows normal distribution or not. In fact, it does not, and hence confidence interval estimates may not be fully accurate. One high level estimate of normal density variable can be found by log transformation on non-normal or skewed normal variable. Another special approach is log-log transformation, which is generally used for Greenwood's estimator. Transformed variable now becomes $\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.$. Like previous computations so far, we can have

$${{{var~}\left\lbrack - \log \right.}{\left\lbrack \hat{S_{KM}}(t) \right\rbrack\rbrack}} = ~{\sum\frac{1 - \hat{p_{i}}~}{n_{i}\hat{p_{i}}}}$$

As var(x) = var(–*x*)

Using the expression for var[log *x*], we can get estimate for $var\left\lbrack {\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.} \right\rbrack$,

$$var\left\lbrack {\log\left\lbrack {- {\log\left\lbrack {\hat{S_{KM}}(t)} \right\rbrack}} \right\rbrack} \right\rbrack = ~\frac{1}{\left\lbrack {\log\left\lbrack \hat{S_{KM}}(t) \right\rbrack} \right\rbrack^{2}}{\sum\frac{1 - \hat{p_{i}}~}{n_{i}\hat{p_{i}}}}$$

So, the standard error of $\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.$ would be

$$s\left\lbrack {\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.} \right\rbrack\rbrack~ = \frac{1}{\log\left\lbrack \hat{S_{KM}}(t) \right\rbrack}~\sqrt{\sum\frac{1 - \hat{p_{i}}~}{n_{i}\hat{p_{i}}}}$$

Assuming that $\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.$ is normally distributed, confidence intervals of $\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.$ is given by

$$\left. CI\left\lbrack {\left. {\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.} \right\rbrack\rbrack~} \right\rbrack = ~{\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.} \right\rbrack\rbrack~ \pm z_{\alpha/2}s\left\lbrack {\log\left\lbrack - {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right.} \right\rbrack\rbrack\rbrack$$

As this interval is not for the original variable $\hat{S_{KM}}(t)$ rather for the log-log transformed scale, we need to transform it back to the original scale. The first transformation to the exponent scale will give CI limits for $\left. {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right\rbrack$ like below:

$$\left. CI\left\lbrack \left. {\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right\rbrack \right\rbrack = ~{\log{\hat{\left\lbrack S \right._{KM}}(t)}} \right\rbrack e^{\pm z_{\alpha/2}s\lbrack{\log{\lbrack - {\log{\hat{{\lbrack S}_{KM}}{(t)}}}}}\rbrack\rbrack\rbrack~}$$

And the second transformation to the exponent scale will give CI limits of our original function $\hat{S_{KM}}(t)$

$$CI\left\lbrack {\hat{S_{KM}}(t)} \right\rbrack = \left\lbrack \hat{S_{KM}}(t) \right\rbrack^{e^{\pm z_{\alpha/2}s\lbrack{\log{\lbrack - {\log{\hat{{\lbrack S}_{KM}}{(t)}}}}}\rbrack\rbrack\rbrack~}}$$

which can be decomposed as CI limit pair $\left( \left\lbrack {\hat{S_{KM}}(t)} \right\rbrack^{e^{z_{\alpha/2}s\lbrack{\log{\lbrack - {\log{\hat{{\lbrack S}_{KM}}{(t)}}}}}\rbrack\rbrack\rbrack~}},~\left\lbrack \hat{S_{KM}}(t) \right\rbrack^{e^{- z_{\alpha/2}s\lbrack{\log{\lbrack - {\log{\hat{{\lbrack S}_{KM}}{(t)}}}}}\rbrack\rbrack\rbrack~}} \right)$.

We can get the CI limit values for our fitted survival function like below:

![Listing 4.7](images/listing4_7.jpg)

Listing 4.7Confidence interval of survival probabilities.

It uses Greenwood's estimator only.

## Log-Rank Test

Suppose one medical drug test is being performed on two groups of people and their survival function must be compared for this. Groups may represent two treatment or one control and one treatment group. Survival curves as usual will indicate trend of survival probabilities. Comparison of the same between two groups will tell us whether these two curves are equal in *overall sense* or not. For KM curves, this test of equality is vital as we do not have any predefined distribution. We cannot test based on some statistical assumption about the distribution. For that, we need some sort of significance test which will statistically verify the equality.

Let us have a look at the generated survival curves for two treatment groups. For this, we will use *veteran* dataset as discussed in earlier chapters. We saw that this dataset contains records for two treatment groups (1 and 2). We will break it into two parts-each for one group.

![Listing 4.8](images/listing4_8.jpg)

Listing 4.8Prepare veteran dataset (break into two treatment groups).

Then, we can fit two KM curves and visualize it like below:

![Listing 4.9](images/listing4_9.jpg)

Listing 4.9Fit KM models for two different treatment groups.

It will produce the following curves:

![Figure 4.3](images/fig4_3.jpg)

Figure 4.3Plot of two different KM curves.

Both curves have some overlapping with each other. But just by looking at them, it is never possible to conclude that whether they represent same distribution or not. Log-rank test is a large sample chi-square ( *χ*²) test that uses a chi-square test statistic to compare two or more KM curves. Before going into detail, let us have a short information about a generic *χ*² test.

A *χ*² distribution is a probability distribution of the sum of squares of a collection of standard normal random variables. This random variable is given by

$$Q = ~{\sum\limits_{i = 1}^{k}{Z_{i}}^{2}}$$

where *Z[i]* are individual standard normal random variables. This *Q* follows *χ*² distribution with *k* degrees of freedom, i.e.,

*Q* ∼ *χ*² (*k*)

It can be proved that a Binomial distribution (*n*, *p*, *q*) can be approximated by a normal distribution with the random variable,

$$\chi = ~\frac{m - np}{\sqrt{npq}}$$

where *m* is observed number of successes in *n* trials. Of course, *np* is the expected number of successes. Squaring, rearranging, and summing *χ*, a new cumulative statistic *χ*² can be derived and its expression is given by

$$\chi^{2} = ~{\sum\limits_{i = 1}^{n}\frac{\left( O_{i} - E_{i} \right)^{2}}{E_{i}}}$$

where *O*[*i*] is the observed number of occurrences and *E*[*i*] is the expected number of occurrences.

Now, the interesting part comes. How will we apply this *χ*² test statistic in comparing KM curves? From the discussion of *Greenwood's* estimator, we know that *d[i]*, i.e., number of events (or deaths) follows Binomial distribution. So, that can be approximated as *χ*² distribution.

There are different types of log-rank tests available. We will use the one as,

$$\left( \left. LogRank \right)_{i} = ~\frac{\sum\limits_{j = 1}^{t}\left. \left( O \right._{ij} - E_{ij} \right)^{2}}{var\left( O_{i} - E_{i} \right)} \right.$$

where *i* is group number and *t* is number of time instances present in the dataset. It is known as ***Mantel–Haenszel logrank test***.

It follows a *χ*² distribution with 1 degree of freedom. As per the convention, we need to compute log-rank test statistic for any one of the treatment groups data (*i* = 1 or *i* = 2). The null hypothesis *H*[0] says KM curves of two groups are identical and the alternative *H*[1] says they are not. As usual a high *p*-value > 0.05 accepts *H*[0]; otherwise *H*[1] is accepted. Let us now see how to compute *O*[*i*] and *E*[*i*] for KM curves.

*E[ij]* is the expected number of events for group *i* at time instance *t[j]*. Its expression is given by

$$E_{ij} = ~\frac{n_{ij}{\sum\limits_{i}d_{ij}}}{\sum\limits_{i}n_{ij}}$$

where *n*[*i**j*] *i**s* the total number of records at risk at time instance *t[j]* for group *i*, *d*[*i**j*] is the number of events at time instance *t[j]* for group *i,*$\sum\limits_{i}n_{ij}$ is the total number of records at risk at time instance *t[j]* across all groups, and $\sum\limits_{i}d_{ij}$ is the total number of events at time instance *t[j]* across all groups.

Let us now compute one expected number of events *E*[13], i.e., expected number of events *E* at time instance *t*[3] for treatment group 1 (for *veteran* dataset). Its expression would be

$$E_{13} = ~\frac{n_{13}\left( d_{13} + d_{23} \right)}{n_{13} + n_{23}}$$

For this, we should look at the event status by sorting the time values.

![Listing 4.10](images/listing4_10.jpg)

Listing 4.10Sort *veteran* dataset by time.

Record number 52 represents time instance *t*[3] because 76 and 84 should be clubbed together as records for *t*[1]. At the beginning, i.e., at time *t*[1], population values (*n*[11] and *n*[21]) for two groups are obtained like below:

![Listing 4.11](images/listing4_11.jpg)

Listing 4.11Get sizes of two different treatment group records.

From the dataset, we can identify that *d*[11] = 0 and *d*[21] = 2, i.e., number of events at time *t*[1] for treatment group 1 and 2, respectively. In a similar fashion, *d*[13] = 1 and *d*[23] = 0\. From the relation, *n*[*i* + 1] = *n*[*i*] − *d*[*i*] (as discussed in earlier section), we get *n*[13] = 68 and *n*[23] = 65\. So, now *E*[13] is evaluated as

$$E_{13} = ~\frac{68(1 + 0)}{68 + 65} \cong 0.51$$

*O*[13] is nothing but *d*[13]. So, *O*[13] *– E*[13] = 0.49\. Like this, we can compute the numerator part of the log-rank statistic, i.e., $\sum\limits_{j = 1}^{n}\left. \left( O \right._{ij} - E_{ij} \right)^{2}$. Here, *n =* 137, i.e., total number of time instances captured in the dataset. Denominator of log-rank is a variance metric. It is the variance of the differences between observed and expected number of events. For more than two groups, formulae of variance would be very complex and involve covariance computations. But for two groups, it can be given by

$$var\left( {O_{i} - E_{i}} \right) = ~{\sum\limits_{j = 1}^{t}\frac{n_{1j}n_{2j}\left( d_{1j} + d_{2j} \right)\left( n_{1j}{+ ~n}_{2j} - d_{1j} - d_{2j} \right)}{\left( {n_{1j}{+ ~n}_{2j}} \right)^{2}\left( n_{1j}{+ ~n}_{2j} - 1 \right)}}$$

Basically, for any group (1 or 2), variance formulae are same. We can easily compute *v**a**r*(*O*[*i*] − *E*[*i*]) as we have values for variables like *d*[1*j*], *d*[2*j*], *n*[1*j*], etc. Once we have everything, value of (*LogRank*) *[i]* can be compared with *χ*² table and corresponding *p*-value will decide acceptance or rejection of *H*[0].

Fortunately, we do not have to compute all these complex expressions as *lifelines* package provides a function for log-rank test. Function *logrank_test* takes two pairs of time and status values (one for each KM curves) and runs the hypothesis test like below:

![Listing 4.12](images/listing4_12.jpg)

Listing 4.12Perform log-rank test and get the result.

We ran it for treatment groups 1 and 2 and got a high *p*-value (0.93 > 0.05). So, our null hypothesis is true, i.e., there is no significant difference between KM curves for treatment groups 1 and 2.

### Analysis of Log-Rank Test

Some useful functional insights can be drawn from the results of log-rank test. Suppose we are running this test for one control and one treatment group to check the effectiveness of one drug. As discussed in [Chapter 1](#01chap_01.xhtml), control group is a dummy group where a fake drug is given to simulate same mental effect on patients like an original drug, whereas treatment group gets the actual drug to be tested. Here, the objective is to check the effectiveness of the original drug on patients as compared to no drug given situation. Getting similar survival curves for two groups indicates that the drug is ineffective and is not able to improve survival probabilities of patients. However, there may be other detailed chemical and medical tests to declare a drug as ineffective and those are out of scope from our discussion. But, at least, what we can say is that log-rank test could be one of the important steps in a series for drug testing. Apart from having a control group, it can be tested for two treatment groups like we did for *veteran* dataset. In that case, two drugs are tested for their effectiveness. Acceptance of *H*[0] says that drugs are similar, and any one can be chosen.

# Chapter 5Models with Covariates

DOI: [10.1201/9781003255499-5](https://doi.org/10.1201/9781003255499-5)

In previous chapters, our discussion revolved around a primary assumption about the survival distribution that it is only dependent on time. Certainly, it might have helped us to understand things easily, but practical scenarios are much more complex. It is observed in many cases that despite choosing a right probability distribution, desired accuracy is not obtained. Models are unable to capture some hidden variations in survival. It is caused by the external factors apart from time. Models discussed so far do not include these factors. Let us take the example of *veteran* dataset discussed in [Chapter 2](#02chap_02.xhtml). There are factors like *celltype*, *karno*, *diagtime*, etc. which are not included while building the model. It may have (in fact, it has) some influence on the survival time. The dataset was also filtered with *trt=1*, i.e., treatment 1 condition. If we compare two survival time distributions for treatment groups 1 and 2 (basically one with treatment and another is control), some differences will be observed. These differences occur mostly due to the presence of explanatory variables such as *celltype* and others. These are also known as *covariates*. In this chapter, we will discuss two approaches of modeling survival distributions with explanatory factors, one directly with time and another with hazard.

## Accelerated Life Model

For *veteran* dataset, survival times are differing for treatment groups 1 and 2\. It can be observed that patients of one of the groups live longer (treatment group is supposed to live longer than control/test group). We can say that life span for one group is *accelerated* in this case. If the time variables are denoted by *T*[1] and *T*[0] for two groups, then

*T*[1]= *φ**T*[0]

where *φ* is a factor determining the acceleration. It can be said that time runs *φ* times faster for group 1 than group 0\. One very practical example could be comparing the survival time of a dog with that of a human. A dog's life span is much shorter than that of a human and time goes faster there for dog. So, the relationship could be *T*[*D**o**g*]= 7*T*[*H**u**m**a**n*], which says a human lives seven times more than a dog. A time interval of *Δ**t* in a dog's life span is equivalent to 7 *Δ**t* in a human's lifespan. So, survival functions also will be affected due to this time scale change.

Now, if *S*[1] and *S*[0] are survival functions of two groups, then

*S*[1](*t*)= *S*[0](*φ**t*)

Hence, for density function

$$\begin{array}{lll} {f_{1}(t)} & = & {- \frac{d}{dt}S_{1}(t)} \\ & = & {- ~\frac{d}{dt}S_{0}\left( {\varphi t} \right)} \\ & = & {- \varphi~\frac{d}{d(\varphi t)}S_{0}\left( {\varphi t} \right)} \\ & = & {\varphi~f_{0}(\varphi t)} \end{array}$$

Similarly, for hazard

*h*[1](*t*)= *φ* *h*[0](*φ**t*)

This model is known as accelerated life model or accelerated failure time (AFT) model.

There may not be always two or more groups in the dataset. If there is single group's data, then can't we have *S*[0], *h*[0] and *f*[0]? Of course, we can. These are known as *baseline survival*, *hazard* and *density* functions. It indicates initial survival state of the subjects without the influence of any covariates.

Now, the big question comes that how do we know the ideal value of *φ*? It is the effect of the covariates that determine *φ*. Weighted sum of covariates like a linear regression model should be a choice here. But there is a small problem. It should be positive as it works as multiplication factor on time (which itself is positive). And weighted sum may not be positive always as individual covariate *x* or the weight *β* could be negative. A better choice is to use *e*^(**β**.**x**) as *φ*. It relieves us from the restrictions on *x* or *β* to be positive as *e*^(**β**.**x**) is always positive irrespective of sign of **β**.**x**. So, by mathematical notation,

*φ*= *e*^(**β**.**x**)

And,

$$\begin{array}{l} {\beta.x = ~\beta_{1}x_{1} + \ \beta_{2}x_{2} + \ .\ + \ \beta_{k}x_{k}} \\ {\,\,\,\,\,\,\,\, = \sum\limits_{i = 1}^{k}\beta_{i}x_{i}} \end{array}$$

There are *k* number of features in the survival dataset. **β**.**x** is often denoted as *η* as is known as *risk score* of the model.

Now, the expressions of survival and hazard function become

*S*[1](*t*, *β*)= *S*[0](*t**e*^(**β**.**x**))

*h*[1](*t*, *β*)= *e*^(**β**.**x**) *h*[0](*t**e*^(**β**.**x**))

Survival and hazard are also functions of *β* now. As covariate ***x*** represents one subject (or patient in case of *veteran* dataset), then function *S*[0](*t**e*^(**β**.**x**)) basically represents survival function for that subject. Let us take an example of *x*[1] = {‘squamous’, 80, 9, 52, 10} from the dataset. There is a vector **β** having weights for each covariate. Let us assume hypothetically that *risk score***β**.**x** is evaluated as 2.5 (method of estimating **β**  vector will be discussed later). So, the function for *x*[1] becomes like

*S*[*x*1](*t*) = *S*[0](*t**e*^(2.5)) = *S*[0](12.18*t*)

This looks interesting. It represents one subject *x*[1], but still having variable time *t*. If it is for a particular subject, then why is *t* coming? It is a survival probability distribution of over time for that subject *x*[1], where time *t* is the random variable. The dataset contains *x*[1] and its censoring status as 0 at time 25\. Dataset does not contain any other record of that person at different time instance. So, there is no information about what happens next to that person. Survival function *S*[*x*1](*t*) gives us that direction. As it is a probability distribution over time, we can compute what is the probability of survival of that person at time instance 35 (evaluated as *S*[*x*1](35)). Similarly, we can have distributions *S*[*x*2](*t*), *S*[*x*3](*t*), *S*[*x*4](*t*) and so on for other persons.

In this context, let us try to understand significance of baseline survival function *S*[0](*t*) mathematically as well as logically. We can see that

*S*[*k*](*t*) = *S*[0](*t*)= *S*[0](*t**e*⁰)

where *k* is another record of a person. Basically, survival function of a subject (or person) whose *risk score* is zero is the *baseline survival* distribution (or function). This subject (in our case, *k*) may not exist. In our case, person *k* may not exist in *veteran* dataset whose *risk score* is zero. It is an imaginary or hypothetical record which makes the foundations of survival distributions of others.

For parametric models, *S*[1] and *S*[0], *h*[1] and *h*[0] must be from the same distribution family. If for any distribution, the relationship *S*[1](*t*)= *S*[0](*φ**t*) cannot be established, then we have to conclude that modeling with AFT is not possible for that distribution family. One thing to be noted here, for condition *S*[1](*t*)= *S*[0](*φ**t*) to be satisfied, parameter set may be different. We will now test this with *Weibull* distribution.

### Weibull-AFT Model

Survival function for Weibull distribution is given by

*S*[0](*t*)= *e*^(−(*ρ**t*)^(*κ*))

Now,

$$\begin{array}{l} {S_{0}\left( {\varphi t} \right) = \ e^{- {(\rho\varphi t)}^{\kappa}}} \\ {\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\, = \ e^{- {(\alpha t)}^{\kappa}}\ (\text{considering~}\alpha = \ \rho\varphi)} \end{array}$$

So, *S*[0](*φ**t*) follows the same pattern as *S*[0](*t*), but with parameters *α* and *κ*. It is proved that *Weibull* distribution follows AFT model.

We can take one random survival distribution as *S*[0](*t*)= *t*^(−*k*) and test its eligibility to be an AFT model.

Now,

$$\begin{array}{lll} {S_{0}\left( {\varphi t} \right)} & = & {(\varphi t)}^{- k} \\ & = & {\varphi^{- k}t^{- k}} \end{array}$$

Definitely, *S*[0](*φ**t*) is not in the same form as *S*[0](*t*). So, in this case, *S*[0](*t*)= *t*^(−*k*) does not follow the AFT model.

### *Determining Parameters* β, κ, ρ **β**,  **κ**,  **ρ** *for Weibull-AFT*

We must take the same log-likelihood approach as we discussed in [Chapter 3](#03chap_03.xhtml) for determining all parameters. Along with distribution parameter *θ*, we must estimate now covariate weight *β* *a**l**s**o*. So, following Equation (3.3), the composite generic log-likelihood for *AFT* model is given by

$$\begin{array}{l} {\log\ \lbrack L\left( {\theta,\ \beta} \right)\rbrack = \sum^{}c\text{~log}h\left( {t,\ \theta,\ \beta} \right) + \ \sum^{}\log S\left( {t,\ \theta,\beta} \right)} \\ {= \ \sum^{}c\beta.x + \sum^{}c\log h_{0}\left( {te^{\beta.x},\ \theta} \right) + \ \sum^{}\log S_{0}(te^{\beta.x},\ \theta)} \end{array}$$

If we follow the above equation, then log-likelihood for Weibull-AFT model is given by

$$\begin{array}{l} {\log~\lbrack L\left( {\kappa,\rho,~\beta} \right)\rbrack~ = {\sum^{}}^{}c\beta.x + ~{\sum^{}}^{}c\log\lbrack\kappa\rho{(\rho te^{\beta \cdot x})}^{\kappa - 1}\rbrack + ~{\sum^{}}^{}\log\lbrack e^{- {({\rho te^{\beta.x}})}^{\kappa}}\rbrack} \\ {= ~{\sum^{}}^{}c\log\kappa + {\sum^{}}^{}c\kappa\log\rho + \left( {\kappa - 1} \right){\sum^{}}^{}\log(te^{\beta.x}) - ~\rho^{\kappa}{\sum^{}}^{}{(te^{\beta.x})}^{\kappa}} \\ {= ~{\sum^{}}^{}c\log\kappa + {\sum^{}}^{}c\kappa\log\rho + \left( {\kappa - 1} \right){\sum^{}}^{}(\log t + ~\beta.x) - ~\rho^{\kappa}{\sum^{}}^{}{(te^{\beta.x})}^{\kappa}} \end{array}$$(5.1)

Technically, optimal values are given by

$$\left\{ \hat{\kappa,~}~\hat{\rho},\hat{~\beta} \right\} = {argmax}_{\kappa,\rho,~\beta}~\left\{ {\log{~\left\lbrack {L\left( {\kappa,\rho,~\beta} \right)} \right\rbrack}} \right\}$$

Now, we must solve three equations for finding tuple $\hat{\kappa,~}~\hat{\rho},\hat{~\beta}$.

$$\frac{\partial L}{\partial\kappa} = 0,~\frac{\partial L}{\partial\rho} = 0,~\frac{\partial L}{\partial\beta} = 0$$

Analytical solutions for these equations are too complex in form and it is difficult to get some concrete optimal values for parameters *κ*, *ρ* *a**n**d* *β*. Numerical solution (as discussed also in [Chapter 3](#03chap_03.xhtml)) is the only option we are left with.

We will fit this Weibull-AFT model on *veteran* dataset as discussed in [Chapter 2](#02chap_02.xhtml). Let us check it again here.

![Figure 5.1](images/fig5_1.jpg)

Figure 5.1Few records of the veteran dataset.

*celltype* is a categorical covariate. So, it must be converted to numerical values using one-hot-encoding scheme as shown here.

![Listing 5.1](images/listing5_1.jpg)

Listing 5.1Apply one-hot encoder on the dataset.

And it produces the following output:

![Figure 5.2](images/fig5_2.jpg)

Figure 5.2Output of one-hot encoder transformation.

*celltype* gets decomposed into separate columns like *celltype_adeno*, *celltype_large*, etc. and each one is binary in nature. As we are interested with treatment group 1 only, dataset is filtered with *trt==1* condition. We will now do the actual work, i.e., fitting the Weibull model on this dataset.

![Listing 5.2](images/listing5_2.jpg)

Listing 5.2Fit Weibull model on the dataset.

It produces the summary report of the model.

![Figure 5.3](images/fig5_3.jpg)

Figure 5.3Output of the fitted Weibull model showing various parameters.

It shows the covariates, their weights (*coef*) and corresponding *p*-values. A low *p*-value indicates that the weight of the covariate is less likely to be closer to zero, hence it has some contribution to the *risk score*. From this, it can be observed that *karno* is the most significant covariate as it has the lowest *p*-value. We will discuss this in detail in later sections of this chapter.

Now, we will do some more interesting discussions about the individual survival functions. In earlier sections, we discussed about the concept of different survival functions *S*[*x*2](*t*), *S*[*x*3](*t*), *S*[*x*4](*t*), etc. for each data instance *x[i]*. *S*[*x*[*i*]](*t*) is a probability distribution of survival for person *x[i]*. We already built the model with Weibull distribution. Now, we can predict the survival probabilities of the same dataset with the built model and check the accuracy. Let's use function *predict_survival_function* and analyze its output.

![Listing 5.3](images/listing5_3.jpg)

Listing 5.3Predict survival function using fitted Weibull model.

And it produces the following output:

![Figure 5.4](images/fig5_4.jpg)

Figure 5.4Survival function of the entire dataset (shown as probability distribution).

It looks interesting. *predict_survival_function* takes two inputs; one is the covariate set and other one is the series of time values for which we need predictions. We pass the time values from the original dataset itself. Column names 0, 1, 2, etc. in the output data frame are record numbers and row headers 72.0, 411.0, etc. are nothing but values of *time* column from the original dataset. For our convenience, we will transpose this and then try to understand its significance.

![Listing 5.4](images/listing5_4.jpg)

Listing 5.4Transpose probability distribution matrix.

And it produces the following output:

![Figure 5.5](images/fig5_5.jpg)

Figure 5.5Transposed survival function matrix.

Each column now becomes the random variable time *t* and each row is the probability distribution of survival for respective patients. If we observe the original record set, we can see that person 2 has status 1 at time instance 228\. It may happen that there is no other record of this person at any other time instance in the dataset. But from survival probability distribution, we can get it. For example, we can see that at time instance 314.0, probability of survival for person 2 is 0.147821\. We already discussed the mathematics behind it in earlier sections. We can now test the accuracy of estimated probabilities by *Brier Score* metric. We must tweak the Brier Score function as defined in [Chapter 2](#02chap_02.xhtml) to incorporate the nature of the estimated probability output here.

![Listing 5.5](images/listing5_5.jpg)

Listing 5.5Brier Score function (tweaked version).

And the score is given by

![Listing 5.6](images/listing5_6.jpg)

Listing 5.6Get Brier Score using the function.

Some explanation is needed for the tweaked version. Observe that, unlike univariate model, lot of subjects with different risk scores are involved here. For each subject, we have to pickup the actual censoring status & corresponding survival probability for a given time, then take square of the difference to sum up altogether. Remember that we must take the difference between two probabilities for the same time instance and it will come from the existing dataset.

### Plotting Baseline vs Original Survival Function

We will now compute the baseline survival function *S*[0](*t*). It has been discussed in earlier sections that for baseline survival function, *risk score*, i.e., **β****x** is zero. We can see from the summary report that coefficients or weights are non-zero for almost all covariates. So, to make **β****x** as zero, we can create a hypothetical record with all *x[i]* as zero. Then it can be used to generate survival probability distribution with existing time values from the dataset. Function for that looks like below:

![Listing 5.7](images/listing5_7.jpg)

Listing 5.7Function to compute *Baseline Survival function*.

Let us pick up now any random record, say record number 10, from the dataset.

![Listing 5.8](images/listing5_8.jpg)

Listing 5.8Pickup a sample record from the dataset (record number 10).

We will plot both baseline and original survival functions for this record like below:

![Listing 5.9](images/listing5_9.jpg)

Listing 5.9Plot baseline and original survival function in single graph.

It produces the following output:

![Figure 5.6](images/fig5_6.jpg)

Figure 5.6Curves of baseline and original survival function.

Baseline survival function is almost constant except some peak values at around 0th time. It may look odd, but it is true because baseline indicates a hypothetical record which may not exist.

### *Stepwise Computation of Relation* S*1*(t, β) = S*0*(te^(β.x)) **S**[1](**t**,  **β**) =  **S**[0](**t****e**^(**β**.**x**))

Now, we will see how the relation *S*[1](*t*, *β*)= *S*[0](*t**e*^(*β*.*x*)) holds true. For this, we will consider another record at number 59.

![Listing 5.10](images/listing5_10.jpg)

Listing 5.10Pickup a sample record from the dataset (record number 59).

We need a function to compute the *risk score* given the weights and covariate values.

![Listing 5.11](images/listing5_11.jpg)

Listing 5.11Function to compute risk score given X (covariate) values.

Reason for expression *w[(‘lambda_’,e)]* will be clear if we see how we get weights from the summary.

![Listing 5.12](images/listing5_12.jpg)

Listing 5.12Show weight parameters of the survival model.

Now, it is time to compute the baseline survival function at one sample time instance *t* = 333.0.

![Listing 5.13](images/listing5_13.jpg)

Listing 5.13Compute baseline survival probability at a fixed time instance.

We compute *S*[0](333.0*e*^(*β*.*x*)) above. It is the shifted baseline survival probability, and it is almost zero, i.e., the person almost has zero chance of survival at shifted time instance 26488\. Now, we will compute survival function for record 59, i.e., *S*[*x*[59]](333.0, *β*).

![Listing 5.14](images/listing5_14.jpg)

Listing 5.14Compute original survival probability at the same time instance.

It is also almost zero. So, it is proved that

*S*[*x*[59]](333.0, *β*) ≈ *S*[0](333.0*e*^(*β*.*x*))

## Proportional Hazard Model

We saw that *accelerated life* model makes assumptions about the time scale. *Proportional hazard* (*PH*) model does the same but with respect to hazard only. It says hazard is affected by the covariates and is given by

*h*[1](*t*) = *φ* *h*[0](*t*)

*h[0]*(*t*) is the baseline hazard and *φ* is a constant and as usual estimated by *e*^(**β**.**x**). We saw derivation of hazard equation as *h*[1](*t*)= *φ* *h*[0](*φ**t*) in case of *AFT* model. There is a subtle difference between this and PH model hazard equation. For AFT model, time is multiplied by *φ* and passed as input to the *baseline hazard*, whereas time is unchanged and passed as it is to the *baseline hazard* in case of PH model. It is clear from here that PH model does not affect time scale. For example, hazard rate or death rate of treatment 2 may be 3 times of treatment 1 for a subject (or patient in this case) in *veteran* dataset. It is explained by the PH model. Covariates associated with each subject influences the hazard rate.

Now, cumulative hazard for PH model is given by

$$\begin{array}{l} {H(t) = \ \int\limits_{0}^{t}h(u)du} \\ {= \int\limits_{0}^{t}\varphi h_{0}(u)du} \\ {= \varphi H_{0}(t)(H_{0}(t)\text{~is~baseline~cumulative~hazard})} \end{array}$$

So, baseline survival function is given by

*S*[0](*t*)= *e*^(−*H*[0](*t*))

Then, survival function for PH model is given by

$$\begin{array}{l} {S(t) = ~e^{- H(t)}} \\ {= ~e^{- \varphi H_{0}(t)}} \\ {= {\lbrack e^{- H_{0}{(t)}}\rbrack}^{\varphi}} \\ {= {\lbrack S_{0}(t)\rbrack}^{\varphi}} \end{array}$$

Like AFT model, definition of baseline survival is applicable here also, i.e., survival function of a person whose *risk score* is zero. We can see that

*S*[*k*](*t*)= [*S*[0](*t*)]¹= [*S*[0](*t*)]^(*e*⁰)

### Hazard Ratio

Hazards of any two subjects can be expressed as ratio. For example, subjects *i* and *j* have covariate vectors ***x[i]*** and ***x[j]*** and, hazard functions *h[i]* and *h[j]*, respectively, then hazard ratio *HR* is given by

$$HR = ~\frac{h_{i}(t)}{h_{j}(t)} = ~\frac{h_{0}(t)e^{\mathbf{\beta}\mathbf{x}_{\mathbf{i}}~}}{h_{0}(t)e^{\mathbf{\beta}\mathbf{x}_{\mathbf{j}}~}} = ~e^{\mathbf{\beta}(\mathbf{x}_{\mathbf{i}} - \mathbf{x}_{\mathbf{j}})}$$

Above one can be more refined like below:

*H**R*= *e*^(*β*[1](*x*[*i*1] − *x*[*j*1]) + *β*[2](*x*[*i*2] − *x*[*j*2]) + . + *β*[*k*](*x*[*i**k*] − *x*[*j**k*]))

Baseline hazard *h*[0](*t*) gets cancelled out and *HR* is only dependent on covariates.

Hazard ratio is used to compare risks between two subjects. For any two subjects *i* and *j*, a value of HR > 1 indicates *i* has more hazard rate than *j*, and hence it is riskier and more prone to fall.

### Cox-PH Model

Cox (1972) proposed this *PH* model with no assumption on *h*[0](*t*). As we discussed earlier, parametric models make assumption about density functions and from there, survival and hazard functions are derived. In that sense, we can say assumption is there for hazard functions. Basically, Cox-PH is semi-parametric in nature. Baseline hazard and parameter estimations are done using a technique called *Breslow's* method.

### Breslow's Method

As Cox-PH model does not assume any form of *h*[0](*t*), we are left with estimating **β** only, i.e., weight vector of the covariates. This analysis starts with finding the conditional probability distribution of event sequence for subjects *i*[1], *i*[2], …,*i[n]*. If a subject *i* has an event at time *t*, then the conditional probability of the event given that at least one subject from the risk set also has an event at *t* can be obtained from Bayes rule and is given by

$$\frac{h_{i}(t)}{\sum\limits_{k~ \in R}{h_{k}(t)}} = ~\frac{\varphi_{i}h_{0}(t)}{{\sum\limits_{k~ \in R}\varphi_{k}}h_{0}(t)}$$

$$= ~\frac{\varphi_{i}}{\sum\limits_{k~ \in R}\varphi_{k}}$$

*R* is the risk set which fails at *t*. *h*[0](*t*) gets cancelled automatically and we can see that the probability is time-invariant. Like traditional Bayes rule, denominator term $\sum\limits_{k~ \in R}{h_{k}(t)}$ is used as a normalizer factor to express the hazard as probability.

As we have got the conditional probability expression, total likelihood for all subjects is given by

$$\begin{array}{l} {L = \ \prod\limits_{i = 1}^{n}\frac{\varphi_{i}}{\sum_{k\ \in R}\varphi_{k}}} \\ {= \ \prod\limits_{i = 1}^{n}\frac{e^{\beta x_{i}}}{\sum_{k\ \in R}e^{\beta x_{k}}}} \end{array}$$

So, log-likelihood is given by

$${\log L} = ~{\sum\left\lbrack \mathbf{\beta}x_{i} - {\log{\left( {\sum\limits_{k~ \in R}e^{\mathbf{\beta}x_{k}}} \right)~}} \right\rbrack}$$

And of course, the best estimate *β̂* is given by

*β̂* = *a**r**g**m**a**x*[ *β*] {log *L*}

This *β̂* will be used to estimate baseline hazard.

A simple non-parametric estimate of total cumulative hazard *H*(*t*) is the total number of events in the entire dataset and is given by

$$\hat{H}(t) = ~{\sum\limits_{t}c}$$

where c is the censoring status (0 or 1) and it is working as counter here.

Now, *H*(*t*) is summation of all *H*[*i*](*t*)s for each subject *i* and is given by

$$H(t) = ~{\sum\limits_{i = 1}^{n}{H_{i}(t)}}$$

We know *H*[*i*](*t*) is the integral of *h*[*i*](*t*); so, the same can be expressed as summation of a collection of *h*[*i*](*t*)s and is given by

$$\begin{array}{l} {H(t) = \ \sum\limits_{i = 1}^{n}\sum\limits_{t}h_{i}(t)} \\ {= \ \sum\limits_{i = 1}^{n}\sum\limits_{t}e^{\hat{\beta}x_{i}}h_{0}(t)} \\ {= \sum\limits_{i = 1}^{n}e^{\hat{\beta}x_{i}}\sum\limits_{t}h_{0}(t)} \end{array}$$

Now, we can write

$${\sum\limits_{i = 1}^{n}{e^{\hat{\beta}x_{i}}{\sum\limits_{t}{h_{0}(t)}}}} = ~{\sum\limits_{t}c}$$

And, of course, we get the expression of *h*[0](*t*) as

$$h_{0}(t) = ~{\sum\limits_{t}\frac{c}{\sum\limits_{n}e^{\hat{\beta}x_{i}}}}$$

where *β̂* is the MLE of *β*.

*h*[0](*t*) is independent of time *t* and does not assume any statistical prior distribution; hence, it is a non-parametric estimate. Once we get this *h*[0](*t*), other functions like *h*(*t*) and *S*(*t*) can be easily computed by the standard formulae as discussed in earlier chapters. That is why, for any survival model, it is very important to estimate *baseline hazard* first.

We now model the same *veteran* dataset with Cox-PH approach.

![Listing 5.15](images/listing5_15.jpg)

Listing 5.15Fit Cox-PH model using the veteran dataset.

And it produces weight details and *p*-values.

![Figure 5.7](images/fig5_7.jpg)

Figure 5.7Output of the fitted Cox-PH model showing various parameters.

From the details, we can see that *karno* is most important covariate as it has lowest *p*-value. Let us use the *predict_survival_function* and test the accuracy on the same dataset.

![Listing 5.16](images/listing5_16.jpg)

Listing 5.16Compute survival probabilities and accuracy (Brier Score).

### Plotting Baseline vs Original Hazard Function

As it is a hazard-based assumption model, we will be interested more into baseline hazard functions and the relationship with original hazard. We know that *h*[1](*t*) = *φ* *h*[0](*t*). So, if baseline hazard is multiplied with exponential of *risk score*, then our job is done. *lifelines* library does not provide any direct function like *predict_hazard* for Cox-PH model, but we can develop one using the above concept.

First, let us see the parameter structure of Cox-PH model.

![Listing 5.17](images/listing5_17.jpg)

Listing 5.17Show weight parameters of the Cox-PH survival model.

It is much simpler than Weibull-AFT model. We should also tweak the *compute_risk_score* function accordingly.

![Listing 5.18](images/listing5_18.jpg)

Listing 5.18Function to compute *risk score* for Cox-PH model.

Now, let us define *compute_hazard_function*.

![Listing 5.19](images/listing5_19.jpg)

Listing 5.19Function to compute *hazard* for Cox-PH model for given covariates.

We can see that *compute_hazard_function* simply multiplies baseline hazard with exponential of the risk score as expected. *CoxPHFitter* class provides an output parameter known as *base_line_hazard*, which has all computed baseline hazard values from the time set provided in the original dataset.

Parameter *x* in the *compute_hazard_function* is a dictionary converted from a record like below:

![Listing 5.20](images/listing5_20.jpg)

Listing 5.20A sample record converted to a dictionary from the veteran dataset.

Record 59 is shown below:

![Listing 5.21](images/listing5_21.jpg)

Listing 5.21A sample record (record number 59).

We can now plot the baseline vs original hazard function for record 59.

![Listing 5.22](images/listing5_22.jpg)

Listing 5.22Plot baseline and original hazard function in single graph.

And the output is

![Figure 5.8](images/fig5_8.jpg)

Figure 5.8Curves of baseline and original hazard function.

It shows that hazard looks opposite to the survival function (it is discussed in [Chapter 2](#02chap_02.xhtml) already).

### Computing Hazard Ratio

We will consider two records and analyze which is more prone to fall.

![Listing 5.23](images/listing5_23.jpg)

Listing 5.23Two sample records (59 and 60) from veteran dataset.

We will define a function *compute_hazard_ratio* for this.

![Listing 5.24](images/listing5_24.jpg)

Listing 5.24Function to compute hazard ratio of two given records.

We already discussed about how to compute hazard ratio and its formulae in earlier section. In above function, that concept has been implemented.

Now, we will extract covariates like before, prepare x59 and x60 accordingly and then invoke *compute_hazard_ratio*.

![Listing 5.25](images/listing5_25.jpg)

Listing 5.25Computed hazard ratio between records 59 and 60.

We can conclude that person 59 is more prone to fall as compared to person 60.

### Weibull–Cox Model

It is the model where hazard is derived from *Weibull* density function. We already discussed about Weibull distribution for AFT model. For Weibull–Cox, assumption starts with the hazard like below:

$$\begin{array}{l} {h(t) = e^{\beta.x}h_{0}(t)} \\ {= ~e^{\beta.x}\kappa\rho{(\rho t)}^{\kappa - 1}} \\ {= ~e^{\beta.x}\rho\kappa t^{\kappa - 1}} \\ {= \lambda\kappa t^{\kappa - 1}~(taking~\lambda = e^{\beta.x}\rho)} \\ {= \kappa\lambda{(\lambda t)}^{\kappa - 1}} \end{array}$$

So, we can see that *h*(*t*) is following a Weibull hazard function with parameter *κ* and *λ*. Basically, *λ* is a result of re-parameterization.

*Weibull* (and *exponential* also) is the only distribution that follows both AFT and PH model. No other distribution has this property.

### *Determining Parameters* β, κ, ρ **β**,  **κ**,  **ρ** *for Weibull–Cox*

Maximum likelihood estimates (MLE) of *β*, *κ* *a**n**d* *ρ* can be found in a similar manner like Weibull-AFT model. Likelihood expression is given by

$$\begin{array}{l} {\log\ \lbrack L\left( {\beta,\ \kappa,\ \rho\ } \right)\rbrack = \sum^{}c\text{~log}h\left( {t,\beta,\ \kappa,\rho\ } \right) + \ \sum^{}\log S\left( {t,\beta,\ \kappa,\ \rho\ } \right)} \\ {= \sum^{}c\text{~log}\lbrack e^{\beta.x}h_{0}\left( {t,\ \kappa,\rho\ } \right)\rbrack + \ \sum^{}\log\lbrack S_{0}(t,\ \kappa,\rho)\rbrack\ ^{e^{\beta.x}}} \\ {= \ \sum^{}c\beta.x + \sum^{}c\log h_{0}\left( {t,\ \kappa,\rho\ } \right) + \ \sum^{}e^{\beta.x}\log S_{0}(t,\ \kappa,\rho)\ } \end{array}$$

Putting actual Weibull distribution expressions in the above equation and rearranging, we get

log  [*L*(*β*, *κ*, *ρ* )] = ∑ *c***β**.**x** + ∑*c*log *κ* + ∑*c**κ*log *ρ* + (*κ* − 1)∑log *t*− *e*^(**β**.**x**)*ρ*^(*κ*)∑*t*^(*κ*)

Like earlier, to find $\hat{\beta},\hat{~\kappa}~and~\hat{\rho},$ we need to solve three partial derivative equations, respectively,

$$\frac{\partial{\log L}}{\partial\beta} = 0,~\frac{\partial{\log L}}{\partial\kappa} = 0,~\frac{\partial{\log L}}{\partial\rho} = 0$$

As usual, closed form analytical solution of the above three equations is difficult; hence numerical solution for *β*, *κ* *a**n**d* *ρ* is recommended.

## Significance of Covariates

So far, we have included all covariates while building the model. A major question is : which of them is most important? Or better to say, which covariate influences hazard or survival probability maximum? This can be answered by running a few statistical significance tests as discussed next.

### Wald Test

It is the most commonly used test. It tests whether weight of any covariate is zero or not. A zero weight indicates that the covariate is not at all important and has no contribution in score function. But a complete zero weight may not be always there. So, a statistical test is necessary to check how much close it is to zero, i.e., how much statistically significant it is. It is done by Z-test and the statistic is given by

$$Z_{w} = ~\frac{\hat{\beta}}{SE\left( \hat{\beta} \right)}$$

*β̂* is the MLE of *β*. *SE* stands for *standard error* of weight *β̂*. SE is nothing but the probable error while estimating *β*. We know that Z-test compares two sample statistics. In our case, we are comparing *β̂* with 0\. It is actually

$$Z_{w} = ~\frac{\hat{\beta} - 0}{SE\left( \hat{\beta} \right)}$$

Here the null hypothesis is *H[0]:**β* = 0 against alternative *H*[1]: *β* ≠ 0. We can reject *H*[0] if |*Z*[*w*]|> *z*[*α*/2,] where *α* is the confidence interval. Generally, it is kept as 95%. In common terms, *p*-value of *Z[w]* should be more than 0.05 to be significant.

Now, let us take the same example of veteran dataset and use the fitted Cox-PH model there to see the weights of covariates.

![Figure 5.9](images/fig5_9.jpg)

Figure 5.9Summary of Cox-PH model.

*lifelines* library has already calculated the *p*-values of all covariate weights. We can see that *karno* has a low *p*-value (<0.005), and hence it is highly significant covariate.

### Likelihood Ratio Test

It tests that if we set any covariate weight to zero then does that change the overall likelihood significantly or not? For example, if setting *karno* attribute (covariate) to zero (in *veteran* dataset) creates some significant effect on likelihood, then it is an important covariate. A change in overall likelihood ultimately causes some changes in survival probability. So, in that sense, a covariate can influence (increase or decrease) survival and hazard.

Test statistic of *likelihood ratio test* for a covariate *β* is given by

*L**R*[*β*] = 2[*L*(*β*= *β̂*) − *L*(*β*= 0)]

where *β̂* is the *MLE* of *β*. From the expression, we can see that it is nothing but the difference between two log-likelihood values: log-likelihood by setting *β* to its best estimate and setting it to zero. A bigger value of *L**R*[*β*] indicates more significance for the covariate. But what value is sufficient? That will be determined by a statistical test. There would be a null hypothesis as *β* is zero versus the alternative as *β* is non-zero. As *L**R*[*β*] follows a *χ*² distribution with 1 degree of freedom, the null hypothesis can be accepted or rejected depending on the *p*-value. Generally, any *p*-value less than 0.05 results in rejection of the null hypothesis, i.e., it can be concluded that the covariate is important.

## Selection of Covariates

Very often for modeling a survival analysis problem, we are interested to know the important covariates that should be chosen to build the model. In fact, some cases are built only to know the set of important covariates. Like lung cancer analysis use case (*veteran* dataset), health experts/doctors may be interested to know only those factors which can influence the disease most. It may help in discovering new medicines. So, a right procedure/algorithm is needed that can tell us which covariate we should choose to build the model. Another objective of doing this is to make a perfect model and get rid of not so important factors which make the model complex and increase the building time. We will now discuss one of the common techniques of choosing covariates.

This technique is known as forward selection procedure. It starts with univariate models, one for each covariate. The model with the smallest *p*-value from the LR test is chosen. Then, with that covariate included, a series of separate models fitted with each single additional covariate are tested and the best one is chosen as usual. Reason for choosing smallest *p*-value can be explained. We saw the expression of *L**R*[*β*] for testing *H*[0]: *β* = 0, but this can be extended to test whether a collection of weight vector **β** = 0 or not. It says whether all of weights are close to zero or not. A smaller *p*-value indicates chances of rejecting *H*[0] which yields a better model. Iterations go on until the *p*-value reaches a critical limit. It is better explained by the following step-wise algorithm.

### Forward Selection Algorithm

*   *Step 1*: Initialize global set *S* with all covariates

*   *Step 2*: For each *x[i]* under *S,* add this to the existing model and build a series of updated models {*M[i]*}

*   *Step 3*: Run *likelihood ratio test* against null model *M*[0] (where all covariate weights are assumed to be zero) with all models built at *Step 2*

*   *Step 4*: Pick up the model *M*[min] which has minimum *p*-value

*   *Step 5*: Identify the extra covariate *x[i]* which was added to *M*[min] at *Step 2* and remove that from global set *S*

*   *Step 6*: Go to *Step 2* if *S* is not empty or *p*-value of *M*[min] is still greater than some threshold (5% or 10%); otherwise declare *M*[min] as final model.

We will implement this algorithm by two functions. First one is *build_optimal_model_forward_selection* which iteratively uses second utility function *_get_next_best_covariate_* to try out various combinations and get the optimal *p*-value and model. It also performs task mentioned in *Step 2* and looks like as given below:

![Listing 5.26](images/listing5_26.jpg)

Listing 5.26Function to build an optimal model with forward selection.

Function *_get_next_best_covariate_* picks up one covariate at a time, joins to the current list and builds a series of models. It keeps the model which has minimum *p*-value. The function looks like below:

![Listing 5.27](images/listing5_27.jpg)

Listing 5.27Function to get the next best covariate (to be used internally).

And finally, both can be utilized like below to get the optimal model.

![Listing 5.28](images/listing5_28.jpg)

Listing 5.28Use *build_optimal_model_forward_selection* to build the model.

The output is

### Explainability of Models

At high level, primary objective of a statistical model is to provide forecasting or prediction and these are mostly black box in nature. For an end user, it is very difficult to comprehend what's going on behind. For instance, a Cox-PH model gives us a list of covariate weights with all p-values. From the weights, we can draw some insights about the effect of covariates. A p-value just says whether a covariate is important or not but does not say anything about its concrete effect on the model. We need little more explainability here. It is applicable for both AFT & PH based models. Remember the expression of survival function of AFT model,

*S*(*t*)= *S*[0](*t**e*^(*β*.*x*))

A positive value of risk score *β*.*x* will produce a higher value for the term *e*^(*β*.*x*) and positive weights of covariates will push the risk score towards positive side. As the survival function is monotonically decreasing over time, following relation holds true for it:

*S*[0](*a**t*)< *S*[0](*b**t*)

where *a* > *b*. What it means that covariate with positive weight causes the survival probability to decrease for AFT based model (given that the value of covariate x is also positive). Just opposite is true for covariates with negative weight.

Consider now the expression of PH model,

*S*(*t*)= [*S*[0](*t*)]^(*e*^(*β*.*x*))

A positive value of risk score *β*.*x* will result multiple *S*[0](*t*) s multiplied together which in turn will reduce the value of *S*(*t*). So, by a similar logic like AFT model, positive weights contribute to risk score to decrease the survival probability and negative weights increase it.

Now, we will see the explainability in effect for the practical use case as shown in [Figure 5.10](#05chap_05.xhtml_fig5_10). Observe that only two covariates *karno* and *celltype_adeno* are the important ones given that we maintain cut-off *p*-value at 0.00189\. It, of course, depends on what level of significance we want. As *celltype_adeno* has positive weight, it contributes a positive component in *risk score* that causes its increment. So, it can be concluded that patients with cell type *adeno* have more hazard value and less chances of survival. Similar conclusions can be drawn for other covariates also if for once we ignore their p-value and consider all of them as important. It can produce very meaningful insights in analysis of effect of drugs, material-life testing, rare event discovery etc. For example, in drug testing, model explainability can show which factors (covariates) improve survival chances after the application of the drug on patients.

![Figure 5.10](images/fig5_10.jpg)

Figure 5.10Summary of optimal Cox-PH model.

# Index

## A

*   Accelerated failure time (AFT), *see* [Accelerated life model](#ind01.xhtml_ieidx_2)
*   Accelerated life model
    *   baseline survival, hazard and density functions, [56](#05chap_05.xhtml_p56)
    *   linear regression model, [56](#05chap_05.xhtml_p56)
    *   risk score, [57](#05chap_05.xhtml_p57), [61](#05chap_05.xhtml_p61), [65](#05chap_05.xhtml_p65)
    *   survival functions, [56](#05chap_05.xhtml_p56)
    *   veteran dataset, [55](#05chap_05.xhtml_p55)
    *   Weibull-AFT model, [58](#05chap_05.xhtml_p58)–[63](#05chap_05.xhtml_p58)
*   AFT, *see* [Accelerated failure time (AFT)](#ind01.xhtml_ieidx_1)
*   AIC, *see* [Akaike information criterion (AIC)](#ind01.xhtml_ieidx_5)
*   Akaike information criterion (AIC), [35](#03chap_03.xhtml_p35)

## B

*   Bayes rule, [68](#05chap_05.xhtml_p68)
*   Breslow's method, [67](#05chap_05.xhtml_p67)–[70](#05chap_05.xhtml_p67)
*   Brier Score, [18](#02chap_02.xhtml_p18)–[19](#02chap_02.xhtml_p18), [28](#03chap_03.xhtml_p28), [35](#03chap_03.xhtml_p35), [62](#05chap_05.xhtml_p62), [63](#05chap_05.xhtml_p63), [70](#05chap_05.xhtml_p70)

## C

*   Censoring, [11](#02chap_02.xhtml_p11)
    *   definition, [3](#01chap_01.xhtml_p3)
    *   reasons, [3](#01chap_01.xhtml_p3)
    *   status, [5](#01chap_01.xhtml_p5)
    *   study, [3](#01chap_01.xhtml_p3)
    *   types
        *   interval, [5](#01chap_01.xhtml_p5), [*5*](#01chap_01.xhtml_p5)
        *   left, [*4*](#01chap_01.xhtml_p4), [4](#01chap_01.xhtml_p4)–[5](#01chap_01.xhtml_p4)
        *   right, [3](#01chap_01.xhtml_p3)–[4](#01chap_01.xhtml_p3), [*4*](#01chap_01.xhtml_p4)
*   CI, *see* [Confidence intervals (CI)](#ind01.xhtml_ieidx_11)
*   Confidence intervals (CI), [*28*](#03chap_03.xhtml_p28), [28](#03chap_03.xhtml_p28)–[29](#03chap_03.xhtml_p28), [48](#04chap_04.xhtml_p48)
*   Control group, [6](#01chap_01.xhtml_p6)–[7](#01chap_01.xhtml_p6)
*   Covariates
    *   accelerated life model, [55](#05chap_05.xhtml_p55)–[66](#05chap_05.xhtml_p55)
    *   PH model, [66](#05chap_05.xhtml_p66)–[74](#05chap_05.xhtml_p66)
    *   selection
        *   explainability, [79](#05chap_05.xhtml_p79)
        *   forward selection algorithm, [76](#05chap_05.xhtml_p76)–[78](#05chap_05.xhtml_p76)
    *   significance
        *   likelihood ratio test, [76](#05chap_05.xhtml_p76)
        *   Wald test, [75](#05chap_05.xhtml_p75)–[76](#05chap_05.xhtml_p75)
*   Cox-PH model, [67](#05chap_05.xhtml_p67), [70](#05chap_05.xhtml_p70), [71](#05chap_05.xhtml_p71), [75](#05chap_05.xhtml_p75), [78](#05chap_05.xhtml_p78)
*   Cumulative hazard function, [13](#02chap_02.xhtml_p13)
*   Cumulative hazard *vs.* survival function, [14](#02chap_02.xhtml_p14)
*   Cumulative risk function, [13](#02chap_02.xhtml_p13)

## D

*   Dataset structure
    *   censoring status, [5](#01chap_01.xhtml_p5)
    *   control and treatment group, [6](#01chap_01.xhtml_p6)–[7](#01chap_01.xhtml_p6)
    *   hypothetical, [**6**](#01chap_01.xhtml_p6)
    *   practical, [*6*](#01chap_01.xhtml_p6)
    *   risk set, [7](#01chap_01.xhtml_p7)
*   Density function, [13](#02chap_02.xhtml_p13)
*   Drug development, [2](#01chap_01.xhtml_p2)

## E

*   Event, [2](#01chap_01.xhtml_p2)
*   Exponential distribution
    *   density, survival and hazard functions, [33](#03chap_03.xhtml_p33)
    *   fit exponential model and plot hazard function, [33](#03chap_03.xhtml_p33)
    *   lack of memory, [33](#03chap_03.xhtml_p33)
    *   MLE, ρ, [33](#03chap_03.xhtml_p33)–[34](#03chap_03.xhtml_p33)
    *   parameters, [34](#03chap_03.xhtml_p34)
    *   survival, hazard, cumulative hazard plot, [*34*](#03chap_03.xhtml_p34)

## F

*   Failure, [2](#01chap_01.xhtml_p2)
*   Failure rate, [12](#02chap_02.xhtml_p12)
*   Failure time, [1](#01chap_01.xhtml_p1)–[2](#01chap_01.xhtml_p1)
*   Forward selection algorithm, [76](#05chap_05.xhtml_p76)–[78](#05chap_05.xhtml_p76)

## G

*   Greenwood's formula, [44](#04chap_04.xhtml_p44)–[48](#04chap_04.xhtml_p44)
*   Gumbel distribution
    *   generation, density plot, [31](#03chap_03.xhtml_p31)
    *   inception, [30](#03chap_03.xhtml_p30)–[32](#03chap_03.xhtml_p30)
    *   Jacobian integrals, [30](#03chap_03.xhtml_p30)
    *   log transformation, [30](#03chap_03.xhtml_p30)
    *   plot, [*32*](#03chap_03.xhtml_p32)
    *   survival and hazard function, [32](#03chap_03.xhtml_p32)

## H

*   Hazard function, [12](#02chap_02.xhtml_p12), [16](#02chap_02.xhtml_p16)–[17](#02chap_02.xhtml_p16), [26](#03chap_03.xhtml_p26), [32](#03chap_03.xhtml_p32)
*   Hazard ratio (HR), [67](#05chap_05.xhtml_p67), [73](#05chap_05.xhtml_p73)

## I

*   Interval censoring, [5](#01chap_01.xhtml_p5), [*5*](#01chap_01.xhtml_p5)

## K

*   Kaplan–Meier (KM) estimator, [15](#02chap_02.xhtml_p15)
    *   Greenwood's formula, [44](#04chap_04.xhtml_p44)–[48](#04chap_04.xhtml_p44)
    *   *S[KM](t),* [40](#04chap_04.xhtml_p40)–[42](#04chap_04.xhtml_p40)
    *   Standford dataset
        *   lifelines API, [41](#04chap_04.xhtml_p41)
        *   read, [38](#04chap_04.xhtml_p38)
        *   sorted by time, [39](#04chap_04.xhtml_p39)
        *   time and plot time *vs.* event, [38](#04chap_04.xhtml_p38)
        *   time *vs.* event count plot, [*39*](#04chap_04.xhtml_p39)
    *   step-wise computation, [40](#04chap_04.xhtml_p40)
    *   survival distributions, [37](#04chap_04.xhtml_p37)
    *   survival function plot, [41](#04chap_04.xhtml_p41), [*42*](#04chap_04.xhtml_p42)
    *   time instances, [42](#04chap_04.xhtml_p42)–[43](#04chap_04.xhtml_p42)

## L

*   LCL, *see* [Lower control limits (LCL)](#ind01.xhtml_ieidx_41)
*   Left censoring, [*4*](#01chap_01.xhtml_p4), [4](#01chap_01.xhtml_p4)–[5](#01chap_01.xhtml_p4)
*   Likelihood ratio test, [76](#05chap_05.xhtml_p76)
*   Linear interpolation, [43](#04chap_04.xhtml_p43)
*   Logistic regression model, [7](#01chap_01.xhtml_p7)
*   Log-likelihood, [22](#03chap_03.xhtml_p22), [23](#03chap_03.xhtml_p23), [35](#03chap_03.xhtml_p35), [58](#05chap_05.xhtml_p58), [59](#05chap_05.xhtml_p59)
*   Log-rank test
    *   analysis, [53](#04chap_04.xhtml_p53)
    *   Binomial distribution, [50](#04chap_04.xhtml_p50)
    *   chi-square test statistic, [49](#04chap_04.xhtml_p49)
    *   result, [53](#04chap_04.xhtml_p53)
    *   survival curves, [48](#04chap_04.xhtml_p48)
    *   treatment groups, [49](#04chap_04.xhtml_p49), [52](#04chap_04.xhtml_p52)
    *   veteran dataset, [48](#04chap_04.xhtml_p48), [51](#04chap_04.xhtml_p51)
*   Log-Weibull distribution, [32](#03chap_03.xhtml_p32)
*   Lower control limits (LCL), [29](#03chap_03.xhtml_p29)

## M

*   Mantel–Haenszel logrank test, [50](#04chap_04.xhtml_p50)
*   Maximum likelihood estimation (MLE)
    *   exponential density function, [21](#03chap_03.xhtml_p21)
    *   log-likelihood, [22](#03chap_03.xhtml_p22)
    *   maximizing summation expression, [22](#03chap_03.xhtml_p22)
    *   Newton-Raphson method, [25](#03chap_03.xhtml_p25)–[28](#03chap_03.xhtml_p25)
    *   ρ and κ, [24](#03chap_03.xhtml_p24)–[25](#03chap_03.xhtml_p24)
    *   survival function, [22](#03chap_03.xhtml_p22)–[23](#03chap_03.xhtml_p22)
*   Mean survival time, [19](#02chap_02.xhtml_p19)
*   Median survival time, [19](#02chap_02.xhtml_p19)
*   MLE, *see* [Maximum likelihood estimation (MLE)](#ind01.xhtml_ieidx_43)

## N

*   Nelder–Mead technique, [25](#03chap_03.xhtml_p25)
*   Newton–Raphson method, [25](#03chap_03.xhtml_p25)–[28](#03chap_03.xhtml_p25)
*   Non-parametric approach
    *   KM estimator, [37](#04chap_04.xhtml_p37)–[48](#04chap_04.xhtml_p37)
    *   log-rank test, [48](#04chap_04.xhtml_p48)–[53](#04chap_04.xhtml_p48)
    *   pre-defined distributions, [15](#02chap_02.xhtml_p15)
*   Non-parametric survival curve, [*10*](#02chap_02.xhtml_p10)

## P

*   Parametric approach
    *   exponential distribution, [33](#03chap_03.xhtml_p33)–[34](#03chap_03.xhtml_p33)
    *   Gumbel distribution, [30](#03chap_03.xhtml_p30)–[32](#03chap_03.xhtml_p30)
    *   MLE, [21](#03chap_03.xhtml_p21)–[23](#03chap_03.xhtml_p21)
    *   pre-defined standard probability distribution, [15](#02chap_02.xhtml_p15)
    *   Weibull distribution, [23](#03chap_03.xhtml_p23)–[29](#03chap_03.xhtml_p23)
*   PDF, *see* [Probability density function (PDF)](#ind01.xhtml_ieidx_54)
*   Placebo, [7](#01chap_01.xhtml_p7)
*   Probability density function (PDF), [16](#02chap_02.xhtml_p16)–[17](#02chap_02.xhtml_p16), [21](#03chap_03.xhtml_p21), [22](#03chap_03.xhtml_p22)
*   Proportional hazard (PH) model
    *   accelerated life, [66](#05chap_05.xhtml_p66)
    *   baseline hazard, [66](#05chap_05.xhtml_p66)
    *   Breslow's method, [67](#05chap_05.xhtml_p67)–[70](#05chap_05.xhtml_p67)
    *   computing hazard ratio, [73](#05chap_05.xhtml_p73)
    *   Cox-PH, [67](#05chap_05.xhtml_p67), [70](#05chap_05.xhtml_p70), [71](#05chap_05.xhtml_p71), [75](#05chap_05.xhtml_p75)
    *   cumulative hazard, [66](#05chap_05.xhtml_p66)
    *   hazard ratio, [67](#05chap_05.xhtml_p67)
    *   plotting baseline *vs.* original hazard function, [71](#05chap_05.xhtml_p71)–[73](#05chap_05.xhtml_p71)
    *   Weibull–Cox model, [73](#05chap_05.xhtml_p73)–[74](#05chap_05.xhtml_p73)

## R

*   Regression comparison, [7](#01chap_01.xhtml_p7)
*   Relationships analysis, [13](#02chap_02.xhtml_p13)–[14](#02chap_02.xhtml_p13)
*   Reliability theory, [1](#01chap_01.xhtml_p1)
*   Right censoring, [3](#01chap_01.xhtml_p3)–[4](#01chap_01.xhtml_p3), [*4*](#01chap_01.xhtml_p4)
*   Risk set, [7](#01chap_01.xhtml_p7), [68](#05chap_05.xhtml_p68)

## S

*   Secant method, [25](#03chap_03.xhtml_p25)
*   Stanford heart transplant dataset, [26](#03chap_03.xhtml_p26)
*   Subject, defined, [1](#01chap_01.xhtml_p1)
*   Survival analysis, defined, [1](#01chap_01.xhtml_p1)
*   Survival distribution estimation
    *   computing accuracy, [18](#02chap_02.xhtml_p18)–[19](#02chap_02.xhtml_p18)
    *   fit exponential model, [16](#02chap_02.xhtml_p16), [17](#02chap_02.xhtml_p17)
    *   parametric/non-parametric approach, [15](#02chap_02.xhtml_p15)
    *   PDF, [16](#02chap_02.xhtml_p16)–[17](#02chap_02.xhtml_p16)
    *   plot survival and hazard functions, [16](#02chap_02.xhtml_p16)
    *   predicting survival probability, [17](#02chap_02.xhtml_p17)–[18](#02chap_02.xhtml_p17)
    *   predict survival probabilities, [17](#02chap_02.xhtml_p17)
    *   probabilities, [*18*](#02chap_02.xhtml_p18)
    *   probability distribution, [14](#02chap_02.xhtml_p14)
    *   read veteran dataset, [15](#02chap_02.xhtml_p15)
    *   split veteran dataset, [17](#02chap_02.xhtml_p17)
    *   status and time column, [15](#02chap_02.xhtml_p15)
    *   veteran dataset, [*16*](#02chap_02.xhtml_p16)
*   Survival function, [9](#02chap_02.xhtml_p9)–[12](#02chap_02.xhtml_p9), [*10*](#02chap_02.xhtml_p10)
*   Survival probability distribution, [**2**](#01chap_01.xhtml_p2), [2](#01chap_01.xhtml_p2)–[3](#01chap_01.xhtml_p2)
*   Survival time, [2](#01chap_01.xhtml_p2)
*   Survival *vs.* hazard function, [*12*](#02chap_02.xhtml_p12)

## T

*   Theory of probability, [11](#02chap_02.xhtml_p11)
*   Time, [2](#01chap_01.xhtml_p2)
*   Time to failure, [7](#01chap_01.xhtml_p7), [11](#02chap_02.xhtml_p11)
*   Treatment group, [6](#01chap_01.xhtml_p6)–[7](#01chap_01.xhtml_p6)

## U

*   UCL, *see* [Upper control limits (UCL)](#ind01.xhtml_ieidx_77)
*   Uncertainty, [28](#03chap_03.xhtml_p28), [*28*](#03chap_03.xhtml_p28)
*   Univariate model, [14](#02chap_02.xhtml_p14)
*   Upper control limits (UCL), [29](#03chap_03.xhtml_p29)

## W

*   Wald test, [75](#05chap_05.xhtml_p75)–[76](#05chap_05.xhtml_p75)
*   Weibull-AFT model
    *   baseline survival probability, [65](#05chap_05.xhtml_p65)
    *   fixed time instance, [65](#05chap_05.xhtml_p65)
    *   one-hot encoder
        *   dataset, [59](#05chap_05.xhtml_p59)
        *   transformation, [*60*](#05chap_05.xhtml_p60)
    *   original survival probability, [66](#05chap_05.xhtml_p66)
    *   parameters, [58](#05chap_05.xhtml_p58)–[63](#05chap_05.xhtml_p58), [*60*](#05chap_05.xhtml_p60)
    *   plotting baseline *vs.* original survival function, [63](#05chap_05.xhtml_p63)–[64](#05chap_05.xhtml_p63), [*64*](#05chap_05.xhtml_p64)
    *   probability distribution, [*61*](#05chap_05.xhtml_p61)
    *   stepwise computation, [64](#05chap_05.xhtml_p64)–[66](#05chap_05.xhtml_p64)
    *   survival function, [58](#05chap_05.xhtml_p58), [61](#05chap_05.xhtml_p61)
    *   transposed survival function matrix, [*62*](#05chap_05.xhtml_p62)
    *   transpose probability distribution matrix, [61](#05chap_05.xhtml_p61)
    *   veteran dataset, [*59*](#05chap_05.xhtml_p59)
    *   weight parameters, [65](#05chap_05.xhtml_p65)
*   Weibull–Cox model, [73](#05chap_05.xhtml_p73)–[74](#05chap_05.xhtml_p73)
*   Weibull distribution; *see also* [Weibull-AFT model](#ind01.xhtml_ieidx_79)
    *   CI limits, [29](#03chap_03.xhtml_p29), [*29*](#03chap_03.xhtml_p29)
    *   confidence intervals, [*28*](#03chap_03.xhtml_p28), [28](#03chap_03.xhtml_p28)–[29](#03chap_03.xhtml_p28)
    *   density plot, [23](#03chap_03.xhtml_p23)
    *   estimated parameters, [27](#03chap_03.xhtml_p27)
    *   generation, density plot, [*24*](#03chap_03.xhtml_p24)
    *   hazard and survival distributions, [24](#03chap_03.xhtml_p24)
    *   metallic equipment, [23](#03chap_03.xhtml_p23)
    *   MLE, [24](#03chap_03.xhtml_p24)–[28](#03chap_03.xhtml_p24)
    *   python code, [23](#03chap_03.xhtml_p23)
    *   random variates, [24](#03chap_03.xhtml_p24)
    *   scale and shape parameters, [23](#03chap_03.xhtml_p23)
    *   survival, hazard, cumulative hazard plot, [*27*](#03chap_03.xhtml_p27)