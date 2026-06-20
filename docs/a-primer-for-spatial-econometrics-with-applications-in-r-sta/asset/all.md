![](images/978-3-031-57182-4_CoverFigure.jpg)

Palgrave Texts in EconometricsSeries EditorMichael P. ClementsHenley Business School, University of Reading, Reading, UKFounding EditorsKerry PattersonDepartment of Economics, University of Reading, Reading, UKTerence MillsSchool of Business and Economics, Loughborough University, UK

This is a series of themed books in econometrics, where the subject is interpreted as including theoretical developments, applied econometrics and more specialized fields of application, for example financial econometrics, the econometrics of panel data sets, forecasting and so on. Each book in the series is directed to particular aspects of the underlying and unifying theme.

Giuseppe ArbiaCatholic University of the Sacred Heart, Rome, ItalyISSN 2662-6594e-ISSN 2662-6608Palgrave Texts in EconometricsISBN 978-3-031-57181-7e-ISBN 978-3-031-57182-4[https://doi.org/10.1007/978-3-031-57182-4](https://doi.org/10.1007/978-3-031-57182-4)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2014, 2024This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Palgrave Macmillan imprint is published by the registered company Springer Nature Switzerland AG

The registered company address is: Gewerbestrasse 11, 6330 Cham, Switzerland

*To Osvaldo, or whatever his name will be*

Foreword to the First Edition

I have had the distinct pleasure to enjoy my own study of spatial econometrics in collaboration with Giuseppe Arbia during his work on this monograph. There is much to be learned in this rapidly growing field. This primer introduces the workhorse of the field, the spatially autoregressive and spatially autocorrelated linear regression model. A chapter is devoted to important terms of art in the field. We then progress through extensions of the linear model to heteroscedasticity and panel data treatments. Recent developments of spatial econometrics have extended the models to many non-linear cases, including binary and multinomial choice, stochastic frontiers, sample selection and models for count data and ordered choices. This primer provides a gateway to that literature through a presentation of a spatial binary choice model. Readers will appreciate the extensive presentation of real numerical examples in R, which has emerged as the software of choice for model builders in this area.

Spatial econometrics is enjoying widely dispersed growth spurt in many of the social sciences. Readers of this primer will find it to be a very approachable, informative springboard to their own ongoing study and research, as I have.

William GreeneNew YorkAugust 2013Preface to the Second Edition

Almost 10 years have now elapsed since the publication of the first edition of this book, and I now deem it necessary to produce the second edition that readers have in their hands. Indeed, spatial econometrics is a very dynamic discipline still very rapidly evolving and, even if I wanted to preserve the original introductory nature of this book, there were a number of new topics deserved at least a short mention. First of all, in this second edition I introduced the discussion related to a larger set of linear and non-linear models such as the spatial Durbin model and the spatial Tobit model. On a more substantial level, the book in its first edition was based exclusively on a modeling view, that at the time was considered the orthodoxy in the scientific landscape, and which considered the error term the only element of randomness in a model, with its parameters considered as fixed (although unknown) and with the weight matrix connecting the various spatial units exogenously given with no elements of uncertainty. Even if these views are still those that are prevalent in the literature nowadays, I thought that I had to include at least a mention to some heterodoxic alternative views that deny these paradigms and that are acquiring popularity in recent years. For this reason, the new Chapter [4.​5](#487667_2_En_4_Chapter.xhtml) of this second edition is constituted by an entirely new section devoted to the Bayesian approach to spatial econometric modeling where the models’ parameters are characterized by a probability distribution whose form can be elicited based on prior knowledge. Furthermore, Chapter [4.​6](#487667_2_En_4_Chapter.xhtml) is dedicated to considering the weight matrix as a random variable (due to data imperfections or to missing observations) or an object that can be estimated from the empirical data.

Having said that on the additions to the first edition that relate to the theoretical aspects of the discipline, it is probably fair to say it explicitly right at the beginning that the portion of the manuscript that required the most drastic restoration and that ended up with the more radical transformation in this second edition is the one dedicated to computer codes.

The presence of computer codes in the R language was already a distinctive feature of this book in its first edition aiming at providing the reader with the possibility of immediately applying to empirical data the notions learned in the text. However, the progresses in this area were absolutely dramatic in the last 10 years. Some codes contained in the first edition are no more available as well as many of the web links contained therein. The work of revision in these sections was not limited to an update of the R codes, because I also considered necessary to introduce totally new sections devoted to the STATA software and to the Python programming language. Indeed, a large number of users, especially economists, have started using spatial econometrics techniques in their applied work and showed a clear inclination toward the use of STATA as the software of election. For this reason, I decided to add to the R codes presented in the first edition also tutorials to help practice also on this second software tool. Furthermore, in the last 10 years, the use of Python as a general-purpose programming language has become more and more widespread, paralleling the enormous development of applications of spatial econometric models and methods in many scientific disciplines different from the traditional socio-economic areas, especially in the hard sciences. For this reason, I thought that a modern textbook on spatial econometrics could not be offered to the readers without also including some tutorials to let them apply the techniques presented to their specific field of analysis by using this new emerging language. I am convinced that these additions will make the book palatable to a much larger audience with respect to the first edition. It is easy to forecast that things in this area will keep on changing rapidly in the future. The reader is referred to the website [www.​spatialeconometr​ics.​net](https://www.spatialeconometrics.net) to check for future software updates.

The sections dedicated to STATA and Python programming have been written by two brilliant emerging scholars in the field of spatial econometrics that I was so lucky to encounter as their teacher. The STATA sections were written by Elena Semerikova from the Department of Applied Economics at the National Research University Higher School of Economics in Moscow, while the Python sections are due to Vincenzo Nardelli from the Department of Statistical Sciences of the Catholic University of the Sacred Hearth in Milan. Their substantial contribution to the realization of this second edition is here gratefully acknowledged. All remaining possible imperfections in their sections are obviously solely my responsibility.

In giving to the print this second edition, I am urged to gratefully thank Lena and Vincenzo, together with Giovanni Millo from the Department of Economic, Business, Mathematical and Statistical Sciences of the University of Trieste (who already contributed to the writing of the section of spatial panel data models in the first edition), and once again all of those that I already mentioned in the preface to the first edition.

Finally, this second edition of the book is dedicated to my second grandson and to all my wonderful, large and always increasing family.

Michaelmas,

Giuseppe ArbiaRome, ItalySeptember 2023Preface and Acknowledgments to the First Edition

Spatial econometrics is a rapidly expanding topic with applications in so many diverse scientific fields that it is almost impossible to fully enumerate all the disciplines. Indeed, in recent years we can find applications in fields like regional economics, criminology, public finance, industrial organization, political sciences, psychology, agricultural economics, health economics, demography, epidemiology, managerial economics, urban planning, education, land use, social sciences, economic development, innovation diffusion, environmental studies, history, labor, resources and energy economics, transportation, food security, real estate, marketing, and many others.

Given this widespread interest on the subject, this book aims at meeting the growing demand by introducing the basic spatial econometrics methodologies to a wide variety of researchers. It is specifically designed as a reference for applied researchers who want to receive a broad presentation on the topic. In this sense, it is not intended to be a comprehensive textbook on the subject, rather the intention is to keep the details to a minimum and to provide a practical guide that illustrates the potential of spatial econometric modeling, discusses problems and solutions and enables the reader to correctly interpret empirical results and to start working with the methods.

There are several features that distinguish this book from other existing texts on the subject.

1.  1.

    First, this book is self-contained and it does not assume any background knowledge apart from a working knowledge of elementary inferential statistics. Chapter [1](#487667_2_En_1_Chapter.xhtml) contains a summary of basic standard econometrics results that are used throughout this text; as such it can be omitted by the reader that is already knowledgeable about the subject. The treatment of the various topics is rigorous, but with formal proofs that are low level and reduced to a minimum. The book provides the minimum essential notions and intuitions on each topic treated and refers to other textbooks and to the literature for a more in-depth discussion. Finally, the text is integrated with examples, problem sets and practical exercises. To some extent, one may think of this book as an extended chapter of an econometric textbook. It thus explicitly aims at bridging the gap between the standard textbooks, that still largely ignore the subject, and the more comprehensive and specialized textbooks. Although the book is application-oriented, I have taken care to provide sound methodological developments and to use notations that are generally accepted for the topics being covered. Therefore, the reader will find that this text provides a good preparation for the study of more advanced spatial econometric material.

2.  2.

    Second, this book only partially overlaps with existing textbooks in the subject. Even if it does not contain a comprehensive treatment of all the topics in spatial econometrics, it nonetheless includes some of the recent advances that are not discussed in the other existing textbooks. For example, various estimation alternatives to the traditional maximum likelihood paradigm, the treatment of heteroscedastic innovations, spatial discrete choices models and non-stationary models. Furthermore, even if the bulk of the book deals with synchronic cross-sectional spatial models, Chapter [4.​4](#487667_2_En_4_Chapter.xhtml) contains an introduction to the treatment of spatial panel data, a fast-growing field in spatial econometrics.

3.  3.

    Third, people working in this field quickly learn that most of the procedures illustrated in this book encounter severe computational limitations when applied to very large datasets with samples sizes approaching thousands of observations. Computational issues can, indeed, represent a big limitation for many scholars engaged in spatial analysis in non-specialized fields that do not have access to large computer facilities. They can represent a limitation even with the availability of powerful computer machines in all those cases when a real-time decision has to be taken on the basis of the econometric analysis like, for example, epidemiological and environmental surveillance or computer-assisted surgery based on medical images. To overcome such limitations, this book also includes a chapter entirely devoted to discuss a series of alternative estimation techniques that can help in dramatically reducing the computational time and the computer memory requirements.

4.  4.

    Finally, the text introduces the readers to the procedures contained in the free statistical software “R”. While spatial econometrics methodologies are still not integrated in the econometric software products (like, e.g., Eviews, Gauss, Gretl, Limdep, Microfit, Minitab, RATS, SAS, SPSS, TSP and many others), there are presently some packages that deal with most of the topics treated in this book (like, e.g., STATA, MATLAB) together with some software more specialized in the subject (like, e.g., GeoDa). In this book, however, we have decided to illustrate the various methods by making use of the statistical language R for three main reasons. First, the package is freely available, so that the reader of the book can immediately replicate the techniques using available data. Second, the R language is intuitive and requires only a small initial investment. Third, since spatial econometrics is a rapidly expanding topic, the language R guarantees an almost real-time updating when new procedures are introduced in the literature.

The material presented can be used as a textbook for an introductory course in spatial econometrics which assumes a working knowledge in econometrics at the level of, e.g., the introductory chapters of the 7th edition of the textbook by Greene (see *Greene*, *W. (2011) Econometric Analysis*, Pearson education) or similar. In particular Chapters [1](#487667_2_En_1_Chapter.xhtml) to [3](#487667_2_En_3_Chapter.xhtml) could constitute the material for a 2–3 days course (10–12 lecture hours). Chapters [4](#487667_2_En_4_Chapter.xhtml) (3–4 hours) and [5](#487667_2_En_5_Chapter.xhtml) could be supplemental material covered on additional days. For Chapter [5](#487667_2_En_5_Chapter.xhtml), the instructor would have the option to cover the entire chapter which could take an entire day or cover a portion of the chapter which would only take 3–4 hours. The examples, the questions and the exercises contained in the final part of each chapter can be used in combination with a set of computer laboratory sessions that could be associated to the lectures.

The idea of an introductory, easy-to-use, textbook for applied researchers was developed during the many occasions, throughout the last decade, in which I had the opportunity to teach introductory courses in spatial econometrics in different universities and institutions in Milan, Barcelona, Fortaleza, Salvador-Bahia and in the summer school “*Spatial Econometrics Advanced Institute”* held yearly in Rome since 2008.

The first plan of the book was written while I was visiting the Economic Department of the Stern Business School, at the New York University, during the spring semester of 2011\. I am grateful to Bill Greene for inviting me on that occasion and in the two following springs when I was working on this project. The final draft was completed during a period I spent as a *professeur invité* at ERMES, Université Pathéon Assas for which I am indebted to Alain Pirotte who was so kind in hosting me and providing me the right environment to finish my work. The rest of the work has been done at the Catholic University of the Sacred Heart in Rome where I moved in late 2011\. Chapter [4.​3](#487667_2_En_4_Chapter.xhtml) is written by Giovanni Millo of Assicurazioni Generali, Trieste, Italy, and I am grateful to him for his substantial contribution to the preparation of the book and for his patience in working with me. I am also grateful to Carrie Dolan of the College of William & Mary, Williamsburg, United States, for carefully proofreading my draft. I am obviously the sole responsible of all remaining errors. She was also precious in providing and editing some of the maps used in the text and in the examples. Thanks also are due to Miguel Flores of Tecnologico de Monterrey, Mexico, for providing the data and the maps on Mexico on which I based some of the examples in Chapter [5](#487667_2_En_5_Chapter.xhtml) and to Diego Giuliani, Francesca Petrarca and Myriam Tabasso for their quick on-line help and advices on some of the R procedures. Giovanni, Carrie, Miguel, Diego, Francesca and Myriam are all former participants of the mentioned *Spatial Econometrics Advanced Institute* and in this occasion I also wish to express my gratitude to all the students that took part to the school in the last six years (more than 200!) because their active presence in class was certainly the greatest stimulus I received to write this book.

This book is dedicated to my family. If I look back to the forewords I wrote to my previous books I find expressions of thanks to Paola and to the three kids for their presence, patience, help and encouragement. 25 years have now passed since the publication of my first book and 7 from my last one, the kids have grown up and many things have changed, but my family is still here with me and to them my mind thankfully goes in this torrid and muggy day of August when everybody else in Rome seems to be on the beach and I am here writing these that are the last words of this book.

Ascension of Virgin Mary

Rome, August 2013

List of Figures[Fig. 2.1 Spatial autocorrelation and spatial heterogeneity among 64 spatial units arranged in a 8-by-8 regular square lattice grid. Different greytones refer to different values of the variables under study ranging from low values (white) to high values (black). **a** Spatial autocorrelation. **b** Spatial heterogeneity. Left pane: high variability. Right pane: low variability](#487667_2_En_2_Chapter.xhtml_Fig1)32[Fig. 2.2 Contiguity criteria in a regular square lattice grid. **a** Rook’s move and **b** Queen’s move](#487667_2_En_2_Chapter.xhtml_Fig2)32[Fig.​ 2.​3 Boundaries of the 20 Italian regions](#487667_2_En_2_Chapter.xhtml_Fig3)42[Fig.​ 5.​1 Three regions arranged on a regular lattice grid](#487667_2_En_5_Chapter.xhtml_Fig1)205[Fig. 5.2 Two different W matrices incorporating two different directions of spatial dependence. (a) North-East to South-West dependence; (b) South-West to North-East dependence. Cell i depends only on cells l and m following the *W*[*1*] weighting matrix, and only on cells j and k following the *W*[*2*] weighting matrix](#487667_2_En_5_Chapter.xhtml_Fig2)206[Fig.​ 5.​3 Bivariate coding pattern in a regular square lattice grid](#487667_2_En_5_Chapter.xhtml_Fig3)214[Fig.​ 5.​4 Four different bivariate coding schemes for the data in Fig.​ 5.​3](#487667_2_En_5_Chapter.xhtml_Fig4)218© The Author(s), under exclusive license to Springer Nature Switzerland AG 2024G. ArbiaA Primer for Spatial EconometricsPalgrave Texts in Econometrics[https://doi.org/10.1007/978-3-031-57182-4_1](https://doi.org/10.1007/978-3-031-57182-4_1)

# 1. The Classical Linear Regression Model

Giuseppe Arbia^([1](#487667_2_En_1_Chapter.xhtml_Aff5) [ ](#487667_2_En_1_Chapter.xhtml_ContactOfAuthor2))(1)Catholic University of the Sacred Heart, Rome, ItalyGiuseppe ArbiaEmail: [giuseppe.arbia@unicatt.it](mailto:giuseppe.arbia@unicatt.it)

## 1.1 The Basic Linear Regression Model

Let us consider the following linear model![$${}_{n}y_{1} = {}_{n}X_{kk} \beta_{1} + {}_{n}\varepsilon_{1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ1.png)(1.1)where ![$${}_{n}y_{1} = \left[ {\begin{array}{*{20}c} {y_{1} } \\ {...} \\ {...} \\ {y_{n} } \\ \end{array} } \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq1.png) is a vector of *n* observations of the dependent variable *y*, ![$${}_{n}X_{k} = \left[ {\begin{array}{*{20}c} 1 &amp; {X_{11} } &amp; {} &amp; {X_{1k - 1} } \\ {...} &amp; {} &amp; {} &amp; {...} \\ 1 &amp; {} &amp; {} &amp; {} \\ 1 &amp; {X_{n1} } &amp; {} &amp; {X_{nk - 1} } \\ \end{array} } \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq2.png) a matrix of *n* observations on *k* − 1 non-stochastic exogenous regressors including a constant term, ![$${}_{k}\beta_{1} = \left[ {\begin{array}{*{20}c} {\beta_{1} } \\ {} \\ {} \\ {\beta_{k} } \\ \end{array} } \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq3.png) a vector of *k* unknown parameters to be estimated and ![$${}_{n}\varepsilon_{1} = \left[ {\begin{array}{*{20}c} {\varepsilon_{1} } \\ {...} \\ {} \\ {\varepsilon_{n} } \\ \end{array} } \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq4.png) a vector of stochastic disturbances. We will assume throughout the book that the *n* observations refer to territorial units such as regions or countries.The classical linear regression model assumes normality, identicity and independence of the stochastic disturbances conditional upon the *k* regressors. In short![$$ \varepsilon \left| X \backslash \right. \sim i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} ) $$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ2.png)(1.2)![$${}_{n}I_{n}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq5.png) being an *n*-by-*n* identity matrix. Equation ([1.2](#487667_2_En_1_Chapter.xhtml_Equ2)) can also be written as:![$$E(\varepsilon \left| X \right.) = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ3.png)(1.3)![$$E(\varepsilon \varepsilon^{T} \left| X \right.) = \sigma_{\varepsilon }^{2} {}_{n}I_{n}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ4.png)(1.4)with the superscript *T* indicating the transpose.

Equation ([1.3](#487667_2_En_1_Chapter.xhtml_Equ3)) corresponds to the assumption of *exogeneity*, and Eq. ([1.4](#487667_2_En_1_Chapter.xhtml_Equ4)) to assumption of *spherical disturbances* (Greene, [2011](#487667_2_En_1_Chapter.xhtml_CR4)).

Furthermore it is assumed that the *k* regressors are not perfectly dependent on one another (full rank of matrix *X*). Under this set of hypotheses the ordinary least squares (OLS) fitting criterion leads to the best linear unbiased estimators (*BLUE*) of the vector of parameters ![$$\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq6.png), say ![$$\hat{\beta }_{{OLS}} = \hat{\beta }$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq7.png). In fact the OLS criterion requires:![$$S(\beta ) = e^{T} e = \min$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ5.png)(1.5)where ![$$e = y - X\hat{\beta }$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq8.png) are the observed errors and ![$$e^{T}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq9.png) indicates the transpose of *e.*From Eq. ([1.5](#487667_2_En_1_Chapter.xhtml_Equ5)) we have:![$$\frac{d}{d\beta }S\left( \beta \right) = \frac{d}{d\beta }e^{T} e = \frac{d}{d\beta }(y - X\hat{\beta })^{T} (y - X\hat{\beta }) = 2\left( {X^{T} X\hat{\beta } - X^{T} y} \right) = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equa.png)whence![$$\hat{\beta }_{{OLS}} = (X^{T} X)^{ - 1} X^{T} y$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ6.png)(1.6)As said the OLS estimator is *unbiased*![$$E\left( {\hat{\beta }_{{OLS}} \left| X \right.} \right) = \beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ7.png)(1.7)with a variance![$${Var}\left( {\hat{\beta }_{{OLS}} \left| X \right.} \right) = (X^{T} X)^{ - 1} \sigma_{\varepsilon }^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ8.png)(1.8)which achieves the minimum among all possible linear estimators (full *efficiency*) and tends to zero when *n* tends to infinity (*weak consistency*).From the assumption of normality of the stochastic disturbances it also follows normality of the estimators:![$$ \hat{\beta }_{{OLS}} \left| X \backslash \right. \sim N\left[ {\beta ;(X^{T} X)^{ - 1} \sigma_{\varepsilon }^{2} } \right] $$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ9.png)(1.9)

Furthermore, from the assumption of normality of the stochastic disturbances, it also follows that the alternative estimators, based on the maximum likelihood criterion (MLE), coincide with the OLS solution.

In fact, the single stochastic disturbance is distributed as:![$$f_{{\varepsilon_{i} }} (\varepsilon_{i} ) = \frac{1}{{\sigma \sqrt {2\pi } }}\exp \left[ { - \frac{1}{2}\varepsilon_{i}^{2} } \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equb.png)*f* being a density function, and consequently the likelihood of the observed sample is:![$$\begin{aligned} L\left( {\beta ,\sigma_{\varepsilon }^{2} } \right) &amp; = \mathop \prod \limits_{i = 1}^{n} f_{{\varepsilon_{i} }} \left( {\varepsilon_{i} } \right) = \mathop \prod \limits_{i = 1}^{n} \frac{1}{{\sigma_{\varepsilon } \sqrt {2\pi } }}{\text{exp}}\left[ { - \frac{1}{2}\varepsilon_{i}^{2} } \right] \\ &amp; = \left( {\sigma_{\varepsilon }^{2} } \right)^{{ - \frac{n}{2}}} \left( {2\pi } \right)^{{ - \frac{n}{2}}} {\text{exp}}\left[ { - \frac{{\varepsilon^{T} \varepsilon }}{{2\sigma_{\varepsilon }^{2} }}} \right] \\ &amp; = {\text{const}}\left( {\sigma_{\varepsilon }^{2} } \right)^{{ - \frac{n}{2}}} {\text{exp}}\left[ { - \frac{{\varepsilon^{T} \varepsilon }}{{2\sigma_{\varepsilon }^{2} }}} \right] \\ \end{aligned}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ10.png)(1.10)from the assumption of independence of the disturbances. From ([1.1](#487667_2_En_1_Chapter.xhtml_Equ1)) we have that![$$\varepsilon = y - X\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ11.png)(1.11)hence ([1.10](#487667_2_En_1_Chapter.xhtml_Equ10)) can be written as:![$$L\left( {\beta ,\sigma_{\varepsilon }^{2} } \right) = {\text{const}}\left( {\sigma_{\varepsilon }^{2} } \right)^{{ - \frac{n}{2}}} {\text{exp}}\left[ { - \frac{{\left( {y - X\beta } \right)^{T} \left( {y - X\beta } \right)}}{{2\sigma_{\varepsilon }^{2} }}} \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ12.png)(1.12)and the log-likelihood as:![$$l\left( {\beta ,\sigma_{\varepsilon }^{2} } \right) = {\text{ln}}\left[ {L\left( {\beta ,\sigma_{\varepsilon }^{2} } \right)} \right] = {\text{const}} - \frac{n}{2} \text{ln}\left( {\sigma_{\varepsilon }^{2} } \right) - \frac{{\left( {y - X\beta } \right)^{T} \left( {y - X\beta } \right)}}{{2\sigma_{\varepsilon }^{2} }}^{{}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ13.png)(1.13)The scores functions are defined as:![$$\left\{ {\begin{array}{*{20}l} {s(\beta ) = \frac{{d\ln \left[ {L(\beta ,\sigma_{\varepsilon }^{2} )} \right]}}{d\beta } = - \frac{1}{{\hat{\sigma }_{\varepsilon }^{2} }}\left( {X^{T} y - X^{T} X\hat{\beta }} \right) = 0} \\ {s(\sigma_{\varepsilon }^{2} ) = \frac{{d\ln \left[ {L(\beta ,\sigma_{\varepsilon }^{2} )} \right]}}{{d\sigma_{\varepsilon }^{2} }} = - \frac{1}{{2\hat{\sigma }_{\varepsilon }^{2} }} + \frac{{(y - X\beta )^{T} (y - X\beta )}}{{2\hat{\sigma }_{\varepsilon }^{2} }} = 0} \\ \end{array} } \right.$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ14.png)(1.14)and solving the system of *k* + 1 equations, we have:![$$\begin{gathered} \hat{\beta }_{{ML}} = (X^{T} X)^{ - 1} X^{T} y \hfill \\ \hfill \\ \hat{\sigma }_{\varepsilon, {ML}}^{2} = \frac{{e^{T} e}}{n} \hfill \\ \end{gathered}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ15.png)(1.15)

Thus, under the hypothesis of normality of residuals, the ML estimator of ![$$\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq10.png) coincides with the OLS estimator. The ML estimator of ![$$\sigma_{\varepsilon }^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq11.png) on the contrary differs from the unbiased estimator ![$$s_{\varepsilon }^{2} =$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq12.png)![$$\frac{{e^{T} e}}{n - k}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq13.png) and it is biased, but asymptotically unbiased.

To ensure that the solution obtained is a maximum we consider the second derivatives:![$$\left\{ {\begin{array}{*{20}l} {\frac{{d^{2} l(\beta ,\sigma_{\varepsilon }^{2} )}}{{d\beta^{2} }} = \frac{ds(\beta )}{{d\beta^{2} }} = \frac{1}{{\hat{\sigma }_{\varepsilon }^{2} }}X^{T} X} \\ \begin{gathered} \frac{{d^{2} l(\beta ,\sigma_{\varepsilon }^{2} )}}{{d\sigma_{\varepsilon }^{2}}} = \frac{{ds(\sigma_{\varepsilon }^{2} )}}{{d\sigma_{\varepsilon }^{2} }} = \frac{n}{{2\hat{\sigma }_{\varepsilon }^{4} }} \hfill \\ \frac{{d^{2} l(\beta ,\sigma_{\varepsilon }^{2} )}}{{d\beta d\sigma_{\varepsilon }^{2} }} = 0 \hfill \\ \end{gathered} \\ \end{array} } \right.$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ16.png)(1.16)which can be arranged in the Fisher’s information matrix:![$${}_{k + 1}I_{k + 1} (\beta ,\sigma_{\varepsilon }^{2} ) = \left[ {\begin{array}{*{20}c} {\frac{1}{{\hat{\sigma }_{\varepsilon }^{2} }}X^{T} X} &amp; 0 \\ 0 &amp; {\frac{n}{{2\hat{\sigma }_{\varepsilon }^{4} }}} \\ \end{array} } \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ17.png)(1.17)which is positive definite.

The equivalence between the ML and the OLS estimators ensures that the solution found enjoys all the large sample properties of the ML estimators, that is to say: asymptotic normality, consistency, asymptotic unbiasedness, full efficiency with respect to a larger class of estimators other than the linear estimators and invariance.

The OLS estimators also coincide with the method of moments (MM) estimators. In fact consider the following moment condition:![$$\frac{1}{n}X^{T} e = E\left( {X^{T} \varepsilon } \right) = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ18.png)(1.18)Solving Eq. ([1.18](#487667_2_En_1_Chapter.xhtml_Equ18)) gives:![$$\begin{gathered} \frac{1}{n}X^{T} (y - X\beta ) = 0 \hfill \\ \hfill \\ \frac{1}{n}X^{T} y - \frac{1}{n}X^{T} X\beta = 0 \hfill \\ \end{gathered}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equc.png)and solving for *β*, we have:![$$\hat{\beta }_{MM} = \left( {X^{T} X} \right)^{ - 1} X^{T} y = \hat{\beta }_{{OLS}} = \hat{\beta }_{ML}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ19.png)(1.19)As for hypothesis testing, let us first consider the following system of hypotheses related to the single parameter ![$$\beta_{i}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq14.png):![$$\begin{aligned} &amp; H_{0} :\beta_{i} = 0 \hfill \\ &amp; H_{1} :\beta_{i} \ne 0 \hfill \\ \end{aligned}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ20.png)(1.20)where ![$$\beta_{i}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq15.png) is a generic element of the matrix ![$$\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq16.png) such that ![$$\hat{\beta }_{i} \sim N\left[ {\beta_{i} ,S^{ii} \sigma_{\varepsilon }^{2} } \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq17.png), and ![$$S^{ii}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq18.png) is the *i*-th element in the main diagonal of matrix ![$$X^{T} X$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq19.png). A statistical test can be derived taking the difference between the value of ![$$\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq20.png) under the null and under the alternative hypotheses scaled by its standard deviation:![$$ {test} = \frac{{\hat{\beta }_{i} }}{{\sigma_{\varepsilon } \sqrt {S^{ii} } }}\mathop \sim \limits^{{H_{0} }} N(0,1) $$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ21.png)(1.21)This, however, is not a pivotal quantity unless we know the value of ![$$\sigma_{\varepsilon }^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq21.png). Since ![$$\frac{{(n - k)s_{\varepsilon }^{2} }}{{\sigma_{\varepsilon }^{2} }} \sim\chi^{2}_{(n - k)}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq22.png) (with ![$$\chi^{2}_{(n - k)}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq23.png) a chi-squared distribution with *n − k* degrees of freedom) and using the independence between ![$$s_{\varepsilon }^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq24.png) and ![$$\hat{\beta }$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq25.png), we can build up the pivotal quantity:![$${test} = \frac{{\hat{\beta }_{i} }}{{s_{\varepsilon } \sqrt {S^{ii} } }} \sim t_{(n - k)}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ22.png)(1.22)which is distributed as a t-student with (n-k) degrees of freedom and can be used to test the null hypothesis. If we consider, instead, the multiple null hypothesis![$$\begin{aligned} &amp; H_{0} :\beta_{2} = \beta_{3} = \cdots = \beta_{k} = 0 \hfill \\ &amp; H_{1} :\beta_{i} \ne 0 \hfill \\ \end{aligned}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ23.png)(1.23)we can test the significance of the model as a whole through the quantity:![$$F = \frac{{R^{2} /(k - 1)}}{{(1 - R^{2} )/(n - k)}} \sim F(k - 1;n - k)$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ24.png)(1.24)which is distributed as an *F-Fisher* with (*k − *1) and (*n − k)* degrees of freedom and where![$$R^{2} = \frac{{SSR}}{{{SST}}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ25.png)(1.25)In Eq. ([1.25](#487667_2_En_1_Chapter.xhtml_Equ25)), SSR represents the sum of squares of regression defined as ![$${SSR} = 1 - {SSE} = 1 - e^{T} e$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq26.png) (SSE representing the sum of squares of errors), ![$$SST = y^{T} y - n\overline{y}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq27.png) represents the total sum of squares and ![$$\overline{y}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq28.png) the sample mean of *y*. *R*² is the so-called *coefficient of determination* (![$$0 &lt; R^{2} \le 1$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq29.png)) a parameter that measures the degree of fit of the observed data to a linear function. The adjusted version of *R*², which takes into account the number degrees of freedom of the regression, is given by:![$$\overline{R}^{2} = 1 - \frac{n - 1}{{n - k + 1}}(1 - R^{2} )$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ26.png)(1.26)Alternative measures of the degree of fit are the Akaike information criterion![$${AIC} = \ln \left( {\frac{{e^{T} e}}{n}} \right) + \frac{2k}{n}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ27.png)(1.27)and the Schwartz (or Bayesian) information criterion![$${BIC} = \ln \left( {\frac{{e^{T} e}}{n}} \right) + \frac{k\ln n}{n}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ28.png)(1.28)A further approach to hypothesis testing in regression (that could be applied to the system of hypotheses [[1.20](#487667_2_En_1_Chapter.xhtml_Equ20)] and that will be employed later on in this book) is based on the general testing procedure known as the *likelihood* *ratio*. The *likelihood ratio* of a parameter vector, say θ, is given by:![$$\lambda = \frac{{L(\theta_{0} )}}{{L(\hat{\theta }_{{ML}} )}} = \frac{{L(\theta_{0} )}}{{L(\hat{\theta })}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ29.png)(1.29)the subscript 0 indicating the value of the parameters under the null. It represents the ratio between the Likelihood function evaluated at the parameter’s value under the null and the Likelihood function at its maximum. A monotonic transformation of the test statistic ![$$\lambda$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq30.png) does not change the inferential conclusions, so that it is more common to refer to the *likelihood* *ratio* *test* as to the quantity:![$${LR} = - 2\ln (\lambda ) = - 2\left[ {l(\theta_{0} ) - l(\hat{\theta })} \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ30.png)(1.30)Expanding ![$$l(\theta_{0} )$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq31.png) as a Taylor series about ![$$\hat{\theta }$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq32.png) we obtain:![$$\begin{aligned} {LR} &amp;= - 2\left[ {\left( {\theta_{0} - \hat{\theta }} \right)l^{\prime}\left( {\hat{\theta }} \right) + \frac{1}{2}\left( {\theta_{0} - \hat{\theta }} \right)^{2} l^{\prime\prime}\left( {\tilde{\theta }} \right) + {rest}} \right] \hfill \\ &amp; = - 2\left[ {\left( {\theta_{0} - \hat{\theta }} \right)s\left( {\hat{\theta }} \right) + \frac{1}{2}\left( {\theta_{0} - \hat{\theta }} \right)^{2} ni\left( {\tilde{\theta }} \right) + {rest}} \right] \hfill \\ \end{aligned}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ31.png)(1.31)where ![$$\tilde{\theta } \in \left( {\hat{\theta },\theta_{0} } \right)$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq33.png), s(.) is the score function and ![$$ni\left( {\tilde{\theta }} \right)$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq34.png) the element of Fisher’s information matrix. By definition ![$$s\left( {\hat{\theta }} \right)$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq35.png) = 0, so that:![$${LR} = n\left( {\theta_{0} - \hat{\theta }} \right)^{2} i\left( {\theta_{0} } \right) + o_{p} (1)$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ32.png)(1.32)The approximation:![$${LR} \approx W = n\left( {\theta_{0} - \hat{\theta }} \right)^{2} i\left( {\theta_{0} } \right)$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ33.png)(1.33)is called the Wald test statistics. A further approximation of LR:![$${LR} \approx {LM} = \frac{{l^{\prime}(\theta_{0} )^{2} }}{{ni\left( {\theta_{0} } \right)}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ34.png)(1.34)is called the “*Rao’s* *score test statistics*” in statistics and it is better known in econometrics as the “*Lagrange multiplier* *test*”. The three test statistics LR,![$$W$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq36.png) and ![$${LM}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq37.png) are asymptotically equivalent and asymptotically distributed as a ![$$\chi^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq38.png) with a number of degrees of freedom equal to the number of parameters to be estimated. With respect to the other 2 tests the LM test has the advantages that it can be computed without previously obtaining the maximum likelihood estimation of the unknown parameters and that it does not require to specify any explicit alternative hypothesis.For a vector of parameters Eq. ([1.34](#487667_2_En_1_Chapter.xhtml_Equ34)) becomes:![$${LM} = s(\theta_{0} )^{T} I(\theta )^{ - 1} s(\theta_{0} )$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ35.png)(1.35)which is the general expression of the Lagrange Multiplier test that will be used later on in this book. In the case of the linear regression a simple way of testing hypotheses on the parameters is to define:![$${}_{1}s_{k + 1} (\theta_{0} ) = \left[ {{}_{1}s\left( {\beta_{0} } \right)_{k} ,s\left( {\sigma_{\varepsilon }^{2} } \right)} \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ36.png)(1.36)and![$${}_{k + 1}I_{k + 1} (\theta_{0} ) = {}_{k + 1}I_{k + 1} \left( {\beta_{0} ,\sigma_{0,\varepsilon }^{2} } \right)$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ37.png)(1.37)and substituting ([1.14](#487667_2_En_1_Chapter.xhtml_Equ14)) and ([1.17](#487667_2_En_1_Chapter.xhtml_Equ17)) into ([1.36](#487667_2_En_1_Chapter.xhtml_Equ36)) and ([1.37](#487667_2_En_1_Chapter.xhtml_Equ37)) and both of them into ([1.35](#487667_2_En_1_Chapter.xhtml_Equ35)), we obtain the LM test for hypotheses on the regression parameters.Finally a crucial hypothesis to be tested on the model is the hypothesis of the normality of the residuals on which all the previous testing strategies are grounded. A popular parametric procedure was introduced by Jarque and Bera ([1987](#487667_2_En_1_Chapter.xhtml_CR5)) who suggested building up a test of normality by testing jointly that the third and the fourth moments of the empirical distribution of residuals are not significantly different from those of the Gaussian distribution. The formal expression of the test is the following![$${JB} = \frac{n}{6}\left[ {{SK}^{2} + \frac{{\left( {K - 3} \right)^{2} }}{4}} \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equd.png)with ![$${SK} = \frac{{{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum\limits_{i = 1}^{n} {\left( {e_{i} - \overline{e}} \right)^{3} } }}{{\left[ {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum\limits_{i = 1}^{n} {\left( {e_{i} - \overline{e}} \right)^{2} } } \right]^{{{\raise0.7ex\hbox{$3$} \!\mathord{\left/ {\vphantom {3 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}} }}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq39.png) the skewness and, respectively, ![$$K = \frac{{{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum\limits_{i = 1}^{n} {\left( {e_{i} - \overline{e}} \right)^{4} } }}{{\left[ {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum\limits_{i = 1}^{n} {\left( {e_{i} - \overline{e}} \right)^{2} } } \right]^{2} }}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq40.png) the kurtosis of the residuals. Under the null of normality, this quantity can be shown to be distributed as a ![$$\chi^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq41.png) with 2 degrees of freedom.Example 1.1: Barro and Sala-i-Martin model of regional convergence*The* Barro and Sala-i-Martin ([1995](#487667_2_En_1_Chapter.xhtml_CR1)) *model* *of regional convergence* *expresses the growth rate of per capita GDP in one region in a certain moment of time (expressed as the logarithm of the ratio) as a linear function of the per capita GDP at the beginning of the period. If the slope in this linear model is negative, then those regions that are poorer at the beginning of the period experience higher growth rates and, conversely, those regions with the higher per capita GDP at the beginning of the period experience lower growth rates. This indicates convergence of the regions toward the same level of per capita GDP. We can express the model as:*![$$\log = \frac{{y_{it} }}{{y_{i0} }} = \alpha + \beta_{i0} + \varepsilon \quad t = 1,2, \ldots ,T$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Eque.png)![$$y_{it} =$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq42.png) *being the per capita GDP in year t and region i. The parameter* ![$$b = - \frac{\ln (1 + \beta )}{T}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq43.png) *represents the so-called speed of convergence. The following table reports the per capita GDP in year 2000 and the growth of the real per capita GDP in the period 2000–2008 as it was observed in the 20 Italian regions.*

| *Region* | *Per capita GDP* | *Growth of GDP (2000–2008)* | *Region* | *Per capita GDP* | *Growth of GDP (2000–2008)* |
| --- | --- | --- | --- | --- | --- |
| *1. Piedmont* | *130* | *2.7* | *11. Marche* | *125* | *3.1* |
| *2. Aosta Valley* | *150* | *2.5* | *12. Latium* | *130* | *2.9* |
| *3. Lombardy* | *140* | *2.7* | *13. Abruzzo* | *100* | *4.0* |
| *4. Trentino-Alto Adige* | *170* | *0.5* | *14. Molise* | *90* | *3.5* |
| *5. Veneto* | *160* | *1.5* | *15. Campania* | *110* | *2.1* |
| *6. Friuli Venezia Giulia* | *160* | *0.5* | *16. Puglia* | *95* | *3.0* |
| *7. Liguria* | *135* | *2.0* | *17. Basilicata* | *80* | *4.2* |
| *8. Emilia Romagna* | *145* | *1.6* | *18. Calabria* | *100* | *3.0* |
| *9. Tuscany* | *135* | *2.2* | *19. Sicily* | *100* | *2.0* |
| *10. Umbria* | *130* | *3.2* | *20. Sardinia* | *110* | *2.4* |

*The estimation of the model using the OLS method leads to the following results.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *6.161369* | *0.731837* | *8.419* | *1.18e-07**** |
| *Slope* | *−0.029510* | *0.005752* | *−5.130* | *7.01e-05**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *R*^(*2*) = *0.5938* | *F-statistics* = *26.32* *(p-value* = *7.01e-05)* = *Wald* *test* |   |
| *AIC* = *42.95174* | *BIC* = *45.93894* | *JB test* = *1.0884 (p-value* = *0.5803)* |

*The t-tests* *show that both the intercept and the slope are significantly different from zero with the slope of the expected negative sign, while the F-test leads to the acceptance of the model with a significance of more than 99%.* *Furthermore, the coefficient of determination* *(R*^(*2*)*) indicates that the model explains 59.38% percent of the variability of the growth. Finally the hypothesis of normality cannot be rejected with a probability of 0.5803.*

Example 1.2: Zellner-Revankar revised Cobb-Douglas Production function*The popular Cobb-Douglas production function expresses the level of production as a function of the two inputs of production factors: capital and labor. The revised function introduced by* Zellner and Revankar ([1970](#487667_2_En_1_Chapter.xhtml_CR8)) *is based on the per capita values of both the output and the input variables obtained dividing the regional aggregates by the total number of establishments in each region. This specification allows economies of scale to be taken into account. The following table reports the data used for the empirical validation of the model referring to the U. S. transportation equipment industry. They refer to “value added”, “capital” and “labor” observed in 1957 in 25 US states. All values were originally expressed in millions of 1957 dollars.*

| State | Per capita value added | Per capita capital | Per capita labor | State | Per capita value added | Per capita capital | Per capita labor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alabama | 1855,118 | 55,941 | 463,985 | Massachusetts | 1404,244 | 89,227 | 229,163 |
| California | 2333,445 | 135,165 | 330,061 | Michigan | 7182,313 | 766,030 | 863,352 |
| Connecticut | 4484,870 | 257,870 | 805,675 | Missouri | 5216,680 | 262,720 | 678,648 |
| Florida | 192,795 | 22,421 | 65,688 | New Jersey | 2700,862 | 134,785 | 336,166 |
| Georgia | 4289,169 | 162,394 | 641,324 | New York | 2039,978 | 158,295 | 412,351 |
| Illinois | 2629,193 | 214,498 | 321,422 | Ohio | 4440,493 | 435,201 | 716,022 |
| Indiana | 3816,035 | 434,169 | 571,269 | Pennsylvania | 2650,554 | 147,313 | 421,253 |
| Iowa | 477,280 | 35,973 | 106,893 | Texas | 1712,380 | 73,818 | 356,260 |
| Kansas | 6506,776 | 136,316 | 1134,066 | Virginia | 2051,694 | 84,388 | 368,247 |
| Kentucky | 4030,581 | 168,161 | 387,097 | Washington | 3558,369 | 172,106 | 491,413 |
| Louisiana | 637,635 | 32,722 | 138,261 | West Virginia | 1513,333 | 102,867 | 270,867 |
| Maine | 363,790 | 24,284 | 79,877 | Wisconsin | 2462,754 | 154,937 | 371,958 |
| Maryland | 3219,085 | 136,016 | 537,535 |   |   |   |   |

*The generalized Cobb-Douglas function* *proposed by* Zellner and Revankar ([1970](#487667_2_En_1_Chapter.xhtml_CR8)) *can be specified in the following way*:![$$\ln (y_{i} ) = \beta_{0} + \beta_{1} \ln (k_{i} ) + \beta_{2} \ln (l_{i} ) + \varepsilon_{i}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equf.png)*with* ![$$y_{i}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq44.png) *being the per capital value added in region i,* ![$$k_{i}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq45.png) *the per capita capital expenditure in region i and* ![$$l_{i}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq46.png) *the per capita labor expenditure in region i. The OLS estimation of the parameters leads to the results reported here below in the table.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq47.png) | *−0.06707* | *0.21156* | *−0.317* | *0.754208* |
| ![$$\beta_{1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq48.png) | *3.19780* | *0.83224* | *3.842* | *0.000885**** |
| ![$$\beta_{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq49.png) | *5.35042* | *0.52584* | *10.175* | *8.8e-10**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *R*^(*2*) = *0.9243* | *Adjusted R*^(*2*) = *0.9174* | *F-statistics* = *134.3 (p-value* = *4.7678e-13)* |
| *AIC* = *43.4129* | *BIC* = *48.28841* | *JB test* = *5.6914 (p-value* = *0.05809)* |

*The p-values of the estimates show that the parameters are all highly significant with the only exception of the constant term. The model explains 92.43% of the total variability of the per capita value added. The F-test leads to the acceptance of the model and, finally, the null of normality can be accepted at the 5% significance level.*

## 1.2 Non-sphericity of the Disturbances

The fundamental hypothesis from which all previous results are derived is the one contained in Eq. ([1.4](#487667_2_En_1_Chapter.xhtml_Equ4)) referred to as the hypothesis of *sphericity of the errors*. It has a twofold implication:

1.  (i)

    constant elements on the main diagonal of the variance-covariance matrix (*homoscedasticity*)

2.  (ii)

    zero value of the off-diagonal elements of the variance-covariance matrix (absence of *autocorrelation*).

These are both unrealistic when dealing with spatial observations typically characterized by absence of homogeneity and presence of spatial correlation. It is easy to show that when one or both conditions are violated the OLS estimators generally lose their optimality properties.

In this case, in fact, we have:![$$E(\varepsilon \varepsilon^{T} \left| X \right.) = {}_{n} {VC}_{n} = \sigma_{\varepsilon }^{2} \Omega$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ38.png)(1.38)with VC indicating the *n*-by-*n* variance-covariance matrix among the errors and ![$$\Omega$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq50.png) the corresponding correlation matrix.In this case the OLS estimator is such that:![$$E\left( {\hat{\beta }_{{OLS}} \left| X \right.} \right) = \beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ39.png)(1.39)showing unbiasedness as before, but with variance now:![$${Var}\left( {\hat{\beta }_{{OLS}} \left| X \right.} \right) = \sigma_{\varepsilon }^{2} (X^{T} X)^{ - 1} X^{T} \Omega X(X^{T} X)^{ - 1} \ne \sigma_{\varepsilon }^{2} (X^{T} X)^{ - 1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ40.png)(1.40)

Depending on the values of the elements of the ![$$\Omega$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq51.png) matrix we may have that ![$${Var}\left( {\hat{\beta }_{{OLS}} } \right) &gt; \sigma_{\varepsilon }^{2} (X^{T} X)^{ - 1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq52.png) (as it generally happens) showing that OLS estimators are no more of minimal variance.

In order to test the homoscedasticity there are many possible alternatives which are all based on the ability of the researcher to propose plausible forms of violations. The Breusch and Pagan ([1979](#487667_2_En_1_Chapter.xhtml_CR3)) test proposes the generic form expressed through the equation ![$$\sigma_{i}^{2} = \sigma^{2} f({{{\alpha}}}^{T} {{{X}}}_{i} )$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq53.png) with ![$${{\alpha}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq54.png) a vector of constants and ![$${{X}}_{i}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq55.png) the vector of regressors for the *i*-th observation. In the case of homoscedasticity we have ![$${{\alpha}} = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq56.png) and the test can be obtained through a simple regression. In practice the LM test statistics can be expressed as:![$${BP} = \frac{1}{2}\left[ {g^{T} X(X^{T} X)^{ - 1} X^{T} g} \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ41.png)(1.41)with **g** the vector of the transformed disturbances defined as ![$$g_{i} = \frac{{e_{i}^{2} }}{{({{\varvec{e}}}^{{{\varvec{T}}}} {{\varvec{e}}}/n) - 1}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq57.png). Under the null hypothesis of constant conditional variance, the test statistic is asymptotically distributed as a χ² with *k–*1 degrees of freedom. A popular alternative is the White test (White, [1980](#487667_2_En_1_Chapter.xhtml_CR7)) that proposes to use a consistent estimator of the variance-covariance matrix reported in Eq. ([1.40](#487667_2_En_1_Chapter.xhtml_Equ40)) to build up a test of departure from homoscedasticity. Operationally this implies calculating the test statistic ![$${WH} = nR^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq58.png) with ![$$R^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq59.png) the coefficient of determination of a regression where the square of the empirical disturbances *e* is explained in terms of all the independent variables and of all the cross products between the independent variables. Under the null of homoscedasticity WH is asymptotically distributed as a ![$$\chi^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq60.png) with *k*–1 degrees of freedom. It should be remarked, however, that both the BP test and the WH test require the independence of the residuals and so none of them can be used without simultaneously testing such a hypothesis.

When dealing with time series data, the hypothesis of absence of autocorrelation among the disturbances can be tested using the Durbin-Watson statistics (Greene, [2011](#487667_2_En_1_Chapter.xhtml_CR4)), but testing it when using spatial data is a more complicated issue that requires an ad hoc treatment which will be introduced in the forthcoming Chapter [2](#487667_2_En_2_Chapter.xhtml).

As previously mentioned, if non-sphericity of the errors is detected, the OLS solution does not provide minimum variance estimators and the following alternative procedure should be adopted.

Let us consider a decomposition of the correlation matrix such that:![$${}_{n}\Omega_{n} = {}_{n}P_{nn} P_{n}^{T}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ42.png)(1.42)*P* being a non-singular matrix. From ([1.42](#487667_2_En_1_Chapter.xhtml_Equ42)) we have![$$\Omega^{ - 1} = {}_{{}}P^{ - T} P^{ - 1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ43.png)(1.43)Let us now consider the following variable transformations:![$$y^{*} = P^{ - 1} y \, X^{*} = P^{ - 1} X \, \varepsilon^{*} = P^{ - 1} \varepsilon$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ44.png)(1.44)If we pre-multiply Eq. ([1.1](#487667_2_En_1_Chapter.xhtml_Equ1)) by *P*^(−1) we have:![$$P^{ - 1} y = P^{ - 1} X\beta + P^{ - 1} \varepsilon$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equg.png)or![$$y^{*} = X^{*} \beta + \varepsilon^{*}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ45.png)(1.45)Notice that the variance-covariance matrix of the errors now is:![$$E(\varepsilon^{*} \varepsilon^{*T} ) = E(P^{ - 1} \varepsilon \varepsilon^{T} P^{ - T} ) = \sigma_{\varepsilon }^{2} P^{ - 1} \Omega P^{ - T}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ46.png)(1.46)from ([1.38](#487667_2_En_1_Chapter.xhtml_Equ38)), and, finally:![$$E(\varepsilon^{*} \varepsilon^{*T} ) = \sigma_{\varepsilon }^{2} I$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equh.png)from ([1.42](#487667_2_En_1_Chapter.xhtml_Equ42)). The errors in Eq. ([1.44](#487667_2_En_1_Chapter.xhtml_Equ44)), therefore, now satisfy the assumptions for the applicability of the OLS.The OLS estimators of the parameters in the previous equation can thus be derived as:![$$\begin{aligned} \hat{\beta }_{{OLS}}^{*} &amp; = (X^{*T} X^{*} )^{ - 1} X^{*T} y^{*} \\ &amp; = (X^{T} P^{ - T} PX)^{ - 1} X^{T} P^{ - T} Py \\ &amp; = (X^{T} \Omega ^{ - 1} X)^{ - 1} X^{T} \Omega ^{ - 1} y = \hat{\beta }_{{GLS}} \\ \end{aligned}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ47.png)(1.47)whose variance-covariance matrix is now given by:![$${Var}(\hat{\beta }_{GLS} ) = \sigma_{\varepsilon }^{2} (X^{T} \Omega^{ - 1} X)^{ - 1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ48.png)(1.48)

The estimator ![$$\hat{\beta }_{{GLS}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq61.png) is said the generalized least squares (GLS) estimator or Aitken estimator. Such an estimator enjoys all optimality properties of the OLS.

The GLS estimator can be shown to be a maximum likelihood estimator. In fact, let us consider the likelihood function in this situation:![$$L(\beta ,\sigma_{\varepsilon }^{2} ) = \cos t\left( {\sigma_{\varepsilon }^{2} } \right)^{{ - \frac{n}{2}}} \left| \Omega \right|^{{{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}} \exp \left[ { - \frac{{(y - X\beta )^{T} \Omega^{ - 1} (y - X\beta )}}{{2\sigma_{\varepsilon }^{2} }}} \right]$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ49.png)(1.49)![$$\left| \Omega \right|$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq62.png) being the determinant of the correlation matrix. The log-likelihood consequently is:![$$\begin{aligned} l(\beta ,\sigma_{\varepsilon }^{2} ) &amp; = \ln \left[ {L(\beta ,\sigma_{\varepsilon }^{2} )} \right] \\ &amp; = \cos t - \frac{n}{2}\ln \left( {\sigma_{\varepsilon }^{2} } \right) - \frac{1}{2}\left| \Omega \right| - \frac{{(y - X\beta )^{T} \Omega^{ - 1} (y - X\beta )}}{{2\sigma_{\varepsilon }^{2} }} \end{aligned}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ50.png)(1.50)Maximizing Eq. ([1.50](#487667_2_En_1_Chapter.xhtml_Equ50)) with respect to the parameter ![$$\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq63.png) corresponds to maximizing only its last term since all other terms are constant with respect to ![$$\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq64.png). Thus the ML estimators are the solution of the equation:![$$(y - X\beta )^{T} \Omega^{ - 1} (y - X\beta ) = \min$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equi.png)By taking the derivatives and equating to 0 we obtain again:![$$\hat{\beta }_{{ML}} = (X^{T} \Omega^{ - 1} X)^{ - 1} X^{T} \Omega^{ - 1} y = \hat{\beta }_{{GLS}}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ51.png)(1.51)as in Eq. ([1.47](#487667_2_En_1_Chapter.xhtml_Equ47)).An unbiased estimator of ![$$\sigma_{\varepsilon }^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq65.png) can be obtained applying the OLS criterion to Eq. ([1.45](#487667_2_En_1_Chapter.xhtml_Equ45)) producing:![$$s_{\varepsilon }^{2} = \frac{{e^{*T} e^{*}}}{n - k}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ52.png)(1.52)with ![$$e^{*}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq66.png) = ![$$P^{ - 1} y - P^{ - 1} X\beta^{*}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq67.png). Hence we have:![$$s_{\varepsilon }^{2} = \frac{{\left( {P^{ - 1} y - P^{ - 1} X\beta^{*}} \right)^{T} \left( {P^{ - 1} y - P^{ - 1} X\beta^{*}} \right)}}{n - k}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ53.png)(1.53)which after some algebra gives:![$$s_{\varepsilon }^{2} = \frac{{y^{T} \Omega^{ - 1} y - \beta^{*T} X^{T} \Omega^{ - 1} y}}{n - k}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ54.png)(1.54)Under the previous assumptions all the testing procedures on the single parameters and on the whole model are still valid. Notice, however, that all the expressions derived for the estimators and for the testing procedures give rise to computable expressions only if:

1.  (a)

    either the VC matrix of the errors is fully specified in such a way that various forms of heteroscedasticity and autocorrelation can be taken into account, or

2.  (b)

    all the elements of the VC matrix are known.

To satisfy condition (a) we can consider different specifications of the VC matrix that are able to capture heteroscedasticity and autocorrelation effects using a parsimonious number of parameters. This aim is achieved in the following chapters of this book. Condition (b) is only rarely realized in practical instances so that in order to use the GLS criterion we have to substitute the unknown parameters in the VC matrix with some consistent estimators and the consequences in terms of the properties of the estimators have to be considered in each particular circumstance.

Example 1.3 Barro and Sala-i-Martin model of regional convergence (continued).

*Referring again to the data considered in* Example [1.1](#487667_2_En_1_Chapter.xhtml_FPar1) *calculating the* *BP heteroscedasticity* *test we obtain*

*BP = 0.0045, p-value = 0.9462*

*which leads to the acceptance of the null hypothesis of homoscedasticity. Remember, however, that this test leads to a correct decision only if the residuals are also uncorrelated. Concerning the residuals correlation, as previously mentioned, we will need to discuss the topic in a greater detail in* Chapter [2](#487667_2_En_2_Chapter.xhtml)*. For the time being the following figure shows the scatter diagram and the regression residuals of the 20 observations distinguishing between Northern and Southern Italian regions. The graph does not depict any evident North–South geographical pattern, but it is obvious that further analysis is required.*![](images/487667_2_En_1_Chapter/487667_2_En_1_Figa_HTML.png)

A scatterplot of the growth rate versus G D P 2000\. It plots a linearly declining line, fitting the datasets of center-south and north within the geographical area. The R squared value for the linear regression is 0.594.

## 1.3 Endogeneity

The OLS estimators possess their optimality properties only if the assumption expressed in Eq. ([1.3](#487667_2_En_1_Chapter.xhtml_Equ3)) is satisfied, that is when ![$$E(\varepsilon \left| X \right.) = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq68.png). This condition can also be expressed as ![$$E(\varepsilon X) = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq69.png) (given that *E(X)* is a constant) which indicates that the regressors *X* are uncorrelated with the disturbances ![$$\varepsilon$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq70.png). This happens when either the disturbances are predetermined exogenously or they are innovations. Failing condition ([1.3](#487667_2_En_1_Chapter.xhtml_Equ3)) some or all of the regressors are said to be endogenous and the OLS estimators will, in general, be biased and inconsistent. Endogenous variables can be present in various cases in econometrics like the case of *errors in variables* or the case of *simultaneity* (Greene, [2011](#487667_2_En_1_Chapter.xhtml_CR4)). They also occur in some particular instances when dealing with spatial regressions as we will see later.

In this case an optimal estimator is derived with the procedure termed *two stages least squares* introduced by Theil ([1953](#487667_2_En_1_Chapter.xhtml_CR6)) and Basmann ([1957](#487667_2_En_1_Chapter.xhtml_CR2)). The procedure assumes that it is possible to identify a set of, say *h*, variables, called *instruments**.* Let us define the matrix ![$${}_{n}H_{h}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq71.png) containing the *n* observations of the *h* instrumental variables. A *valid* instrument possesses the requisites of being uncorrelated with the errors (it is *exogenous*) and correlated with the regressors (it is *relevant*). At a ***first stage*** of regression, each column of the *X* matrix is regressed on the instruments *H* through the equation![$${}_{n}X_{1} = {}_{n}H_{h} {}_{h}\gamma_{1} + {}_{n}\eta_{1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ55.png)(1.55)with ![$$\eta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq72.png) assumed to be i.i.d. *N*(0, ![$$\sigma_{\eta }^{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq73.png)). The OLS estimators of the model’s parameters are derived as:![$$\hat{\gamma } = \hat{\gamma}_{{OLS}} = \left( {H^{T} H} \right)^{ - 1} H^{T} X$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ56.png)(1.56)

At the **second stage** the dependent variable *y* is regressed not directly on *X*, but on *X instrumented* (as we say) with *H*. More precisely *y* is regressed on the estimated value of *X* on the basis of model ([1.55](#487667_2_En_1_Chapter.xhtml_Equ55)), that is to say on ![$$\hat{X} = H\hat{\gamma } = H\left( {H^{T} H} \right)^{ - 1} H^{T} X = P_{H} X$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq74.png), with ![$$P_{H} = H(H^{T} H)^{ - 1} H^{T}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq75.png) the idempotent projection matrix of *H*.

Such a regression is given by the model:![$$y = \hat{X}\beta + \varepsilon$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ57.png)(1.57)and the OLS estimator of *γ* is given by:![$$\hat{\beta }_{2{SLS}} = \left( {\hat{X}^{T} \hat{X}} \right)^{ - 1} \hat{X}^{T} y$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ58.png)(1.58)From the properties of the idempotent matrix Eq. ([1.58](#487667_2_En_1_Chapter.xhtml_Equ58)) can be written as:![$$\begin{aligned} \hat{\beta }_{2{SLS}} &amp; = \left( {\hat{X}^{T} \hat{X}} \right)^{ - 1} \hat{X}^{T} y = \left( {X^{T} P_{H}^{T} P_{H} X} \right)^{ - 1} X^{T} P_{H}^{T} y = \left( {X^{T} P_{H} X} \right)^{ - 1} X^{T} P_{H} y \hfill \\ \hfill \\ &amp; = \left( {X^{T} H\left( {H^{T} H} \right)^{ - 1} H^{T} X} \right)^{ - 1} X^{T} H\left( {H^{T} H} \right)^{ - 1} H^{T} y \hfill \\ \end{aligned}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ59.png)(1.59)Such an estimator is known as the two stages least squares (2SLS) estimator, or as the instrumental variable (IV) estimator or the generalized instrumental variable estimator (GIVE). Equation ([1.59](#487667_2_En_1_Chapter.xhtml_Equ59)) also emphasizes that such an estimator can also be viewed as a GLS estimator with a matrix of weights equal to ![$$P_{H}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq76.png). At the time when it was introduced (in the fifties) the estimation proceeded in the two steps described, but nowadays (with the power of the contemporary computers) the computation is achieved in one single step imposing exogeneity on the instruments. At a population level this leads to:![$$H^{T} \varepsilon = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ60.png)(1.60)and at the sample level the condition becomes:![$$H^{T} \left( {y - X\hat{\beta }} \right) = 0$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ61.png)(1.61)and, solving this system of equation, we obtain:![$$\hat{\beta }_{MM} = \left( {H^{T} X} \right)^{ - 1} H^{T} y$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ62.png)(1.62)which coincides with ([1.59](#487667_2_En_1_Chapter.xhtml_Equ59)). Since Eq. ([1.60](#487667_2_En_1_Chapter.xhtml_Equ60)) can be viewed as a set of moments conditions, the estimator derived from its solution can also be seen as a *method of moments* estimator.It can be shown that, under general conditions, the two stages least squares estimator is asymptotically normally distributed with![$$E\left( {\hat{\beta }_{2{SLS}} } \right) = \beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ63.png)(1.63)and![$${Var}(\hat{\beta }_{2{SLS}} ) = \sigma_{\varepsilon }^{2} (H^{T} X)^{ - 1} H^{T} H(H^{T} Z)^{ - 1}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_Equ64.png)(1.64)and these expressions can be used for inference and hypothesis testing.Example 1.4: Zellner-Revankar Production function (continued)*The following table reports the original data on which the* Zellner and Revankar ([1970](#487667_2_En_1_Chapter.xhtml_CR8)) *production function (discussed in* Example [1.2](#487667_2_En_1_Chapter.xhtml_FPar2)) *was estimated*.

| *State* | *Value added* | *Capital input* | *Labor input* | *Number of establishments* | *State* | *Value added* | *Capital input* | *Labor input* | *Number of establishments* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| *Alabama* | *126,148* | *3804* | *31,551* | *68* | *Massachusetts* | *241,530* | *15,347* | *39,416* | *172* |
| *California* | *3,201,486* | *185,446* | *452,844* | *1372* | *Michigan* | *4,079,554* | *435,105* | *490,384* | *568* |
| *Connecticut* | *690,670* | *39,712* | *124,074* | *154* | *Missouri* | *652,085* | *32,840* | *84,831* | *125* |
| *Florida* | *56,296* | *6547* | *19,181* | *292* | *New Jersey* | *667,113* | *33,292* | *83,033* | *247* |
| *Georgia* | *304,531* | *11,530* | *45,534* | *71* | *New York* | *940,430* | *72,974* | *190,094* | *461* |
| *Illinois* | *723,028* | *58,987* | *88,391* | *275* | *Ohio* | *1,611,899* | *157,978* | *259,916* | *363* |
| *Indiana* | *992,169* | *112,884* | *148,530* | *260* | *Pennsylvania* | *617,579* | *34,324* | *98,152* | *233* |
| *Iowa* | *35,796* | *2698* | *8017* | *75* | *Texas* | *527,413* | *22,736* | *109,728* | *308* |
| *Kansas* | *494,515* | *10,360* | *86,189* | *76* | *Virginia* | *174,394* | *7173* | *31,301* | *85* |
| *Kentucky* | *124,948* | *5213* | *12,000* | *31* | *Washington* | *636,948* | *30,807* | *87,963* | *179* |
| *Louisiana* | *73,328* | *3763* | *15,900* | *115* | *West Virginia* | *22,700* | *1543* | *4063* | *15* |
| *Maine* | *29,467* | *1967* | *6470* | *81* | *Wisconsin* | *349,711* | *22,001* | *52,818* | *142* |
| *Maryland* | *415,262* | *17,546* | *69,342* | *129* |   |   |   |   |   |

*Using these data, for the sake of exemplification and without the aim of contributing substantially to understanding the phenomenon, we estimate production function model where the variable “Value added” is expressed as a function of the variable “labor input” only using the variable “number of establishment” as an instrument. The instrument is “relevant” in the sense that the variable “number of establishment” has a correlation of 0.839001 with the regressor “labor”.*

*The result of the estimation procedure is reported in the following table.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq77.png) | *–55,486.25* | *0.21156* | *48,669.26* | *−1.140068* |
| ![$$\beta_{2}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq78.png) | *7.264460* | *0.329093* | *22.07415* | *0.000**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *R*^(*2*) = *0.970192* | *Adjusted R*^(*2*) = *0.968896* | *F-statistics* = *487.2683 (p-value* = *0.00000)* |
| *AIC* = *BIC* = *JB test* = *26.31817 (p-value* = *0.000002)*  |
| *BP test* = *20.18672 (p-value* = *0.0002)* | *Second stage SSR* = *8.25e*+*12* |   |

*The estimation shows a good fit of the model to the empirical data. However there are strong evidences of non-normality* *and heteroscedasticity* *in the residuals (JB and BP tests) that suggest that the model should be re-discussed.*

## 1.4 Computer Codes

### 1.4.1 Running a Regression with R

To begin, let us download the free *R* software, at the website [http://​cran.​r-project.​org/​](http://cran.r-project.org/) by choosing the appropriate operation system (Windows, Mac OSX or Linux).

In the *R* environment, we can input the data from the keyboard defining the variables *x*, *y* and *z* as vectors in the following way:

>x =c(x[1],x[2],…,x[n])>y =c(y[1],y[2],…,y[n])>z =c(z[1],z[2],…, z[n])

or, alternatively, we can read the data from an external file using one of the following commands according to the format of the source data file:

>read.table("filename.txt", header=T, dec=".")>read.txt("filename.txt", header=T, dec=".")>read.csv("filename.csv", header=T, dec=".")

in the case, respectively, of a text (.txt) or a comma separated values (.csv) input file.

In the case of simple linear regression, we can plot the data on a scatter diagram with the command:

> plot(x,y)

and we can estimate a simple regression model through the command

>model1 <-lm(y ~x)

“model1” being an arbitrarily assigned name and “lm” being the command corresponding to the acronym of Linear Modeling.

We can also add the fit line to the scatter plot with command:

>abline(model1)

In the case of a multiple linear regression, similarly, we estimate the model with the command:

>model2 <-lm(y ~x+z)

The following command:

>summary(model2)

returns the point estimates of the parameters, their significance, the R-squared, the adjusted R-square and the F-test.

Similarly, the commands:

>AIC(model2, k=2)>BIC(model2, K=ln(n))

calculate the model AIC and BIC tests that are not included in the previous output.

Given the model estimation, we can calculate the confidence intervals of the parameters through the command:

>confint(model2)

For any further reference the residuals are automatically stored with the name:

model2$residuals

For more diagnostics on the model we need to install the packages “lmtest” and “tseries”. To do so type the commands:

> install.packages(“lmtest”)> install.packages(“tseries”)

Once the two packages are installed, at the beginning of each session, we need to invoke them through the commands:

> library(lmtest)> library(tseries)

In the packages “lmtest” and “tseries” we find several useful model diagnostics like, for example, the Breusch-Pagan test of homoscedasticity (which uses all regressors to explain heteroscedasticity):

> bptest(model2)

and the Jarque-Bera normality test:

>jarque.bera.test(model2$residuals)

### 1.4.2 Running a Regression with STATA

If we have the software STATA downloaded and operating in our system, we can use various options in order to import the data to the Stata environment. The easiest ways are to paste the data into the data editor or to import them from an excel/csv file.

In order to paste the data we need to:

1.  1.

    copy the data;

2.  2.

    open the Data Editor in the edit mode;

3.  3.

    paste the data by selecting Paste or Paste Special in the Edit menu.

In order to import the data from an external file we can use the import command according to the format of the source data file:

import excel “filename.xls”, sheet(“sheetname”)import delimited “filename.csv”

in the case of, respectively, a excel (.xls) or a comma separated values (.csv) input file.

When estimating a simple linear regression, we can plot the data on a scatter diagram with the command:

scatter y x

We can then estimate a simple regression model through the command:

reg y xest sto model1

With these commands, we estimated (command est) a model called “model1” and we stored (command sto) the results in the STATA environment.

We can also draw the scatter with the fit line with the following options:

scatter y x || lfit y x

In a similar fashion, in the case of a multiple linear regression, we can estimate the model with the command:

reg y x zest sto model2

In terms of the regression output, the point estimates of the parameters, their significance, the R-squared, the adjusted R-square and the F-test are reported right after the reg command.

Typing the command:

estat ic

we also obtain the model *AIC* and *BIC* tests that are not included in the previous output.

For any further reference, the regression residuals can be obtained with the command:

predict residuals, res

Further diagnostics on the model may include various built-in tests, like, e.g., the heteroscedasticity tests:

estat hettest—Breusch-Pagan test

estat imtest, white—White test

and the Jarque-Bera test for the normality of the model residuals:

sktest residuals

### 1.4.3 Running a Regression with Python

**PySAL installation**

PySAL is a family of packages for spatial data science and it is divided into four major components: Lib, Explore, Model and Viz. PySAL meta-package including all the individual packages can be installed in a variety of ways. In the following guide we present the installation steps with both Python Package Index (PIP) and Conda. The simplest method to install all the packages included in PySAL is using Anaconda ([https://​www.​anaconda.​com/​](https://www.anaconda.com/)).

Anaconda is a free and open-source distribution of the Python and R programming languages that is aimed at simplifying package management and deployment. One of the major features of Anaconda is its package management system, termed “Conda”, which can handle multiple environments and package dependencies efficiently. Conda allows users to install multiple versions of binary software packages and any required libraries or modules for a specific project, effectively allowing the creation of isolated environments, which in turn can ensure that different projects maintain their dependencies separately. This ability to manage environments is one of the primary advantages of Conda over PIP, which is a package-only for the management system.

There are several reasons why one should choose Conda instead of PIP. Firstly, Conda can install packages for multiple languages, not just Python, and therefore it is more versatile. Secondly, Conda was designed to manage environments first, and packages installation was a feature that came afterward. This means that it has robust support for creating isolated environments that can have different versions of packages and Python itself. This is incredibly useful for working on multiple projects with different dependencies. PIP, in contrast, is primarily for managing Python. Lastly, Conda also does a better job in managing binary dependencies. If the Python package you are installing has been written with the language C, Conda can manage the installation of the correct C libraries, whereas PIP cannot.

Here's how you install PySAL using Conda:

If you have the Anaconda distribution of Python, you can use the Conda package manager to install PySAL.

1.  1.

    Open your terminal or Anaconda prompt.

2.  2.

    Type the following command and hit enter:

conda install --channel conda-forge pysal

This command will download and install the PySAL package and its dependencies from the Conda-forge channel. Conda-forge is a community-led collection of recipes, build infrastructure and distributions for the Conda package manager and it provides more up-to-date packages than the default Anaconda channel. It is one of the most popular sources for Conda packages.

An alternative approach is to install the packages using PIP (Python Package Index).

1.  1.

    Open your terminal or command prompt.

2.  2.

    Type the following command and hit enter:

pip install pysal

This command will download and install the PySAL package and its dependencies from the Python Package Index (PIP).

**Running a regression**

Python is a general-purpose and flexible interpreted language. It is not designed exclusively for data analysis, but it is possible to use it for this purpose using some additional component. In fact, unlike the R and STATA software presented above, a library is required also to perform some of the basic functions such as loading data. All the basic data manipulation is executed using Pandas (Python Data Analysis Library) that adds the ability to explore, clean and process the data stored in objects called “DataFrame”.

It is possible to install *pandas* using Conda or PIP as previously illustrated.

conda install pandaspip install pandas

In this section we will use also the libraries *numpy*, *seaborn* and *matplotlib* that can be installed using Conda or PIP as well.

Every Python code should import all the required library at the beginning of the script. Starting a Python script with all the required imports offers several advantages. Firstly, it provides a clear overview of the script's dependencies, allowing readers or collaborators to quickly understand which libraries and modules are utilized. This practice ensures that, if any module is missing or there's a compatibility issue, it will be detected immediately when executing the script, rather than partway through, which could potentially disrupt longer processes or calculations. This convention is widely accepted in the Python community, promoting consistency and readability across different codebases.

import pandas as pdimport numpy as npimport seaborn as snsimport matplotlib.pyplot as plt

In order to import the data from an external file we can use the read command according to the format of the source data file, respectively a CSV, a tab-delimited text file, an Excel file and a STATA file:

df = pd.read_csv('data.csv')df = pd.read_table('data.txt')df = pd.read_excel('data.xlsx')df = pd.read_stata('data.dta')

In the previous codes the read functions are used to read the different files. All these functions are a part of the Pandas library, which is why we preface it with “pd.”, with which we convert different files into a format that is more easily used in Python, specifically a DataFrame. The ‘data.csv’ inside the parentheses is the name of the CSV file we are reading from.

A DataFrame is a two-dimensional labeled data structure with columns potentially of different types. It is similar to a spreadsheet or the data.frame object in *R*. DataFrames are generally the most commonly used Pandas object. The DataFrame we create by reading ‘data.csv’ is assigned to the variable ‘df’.

The DataFrame ‘df' is stored in the memory and can be accessed anywhere in your script once it is created. It's not written to disk or any other external storage by default, it is only stored in the program's memory and will be erased once the program ends or the DataFrame is deleted.

To retrieve or access the data stored in ‘df’, you would use the variable name ‘df’. For example, you can use print(df) to print the entire DataFrame to the console. If you want to see the first five rows of the DataFrame, you can use the head() function using the command: print(df.head()). For specific columns, you could use df[‘column_name’], with ‘column_name’ the name of the column you want to access.

Before diving into the explanation of the code, it's important to highlight a limitation of Pysal. The library doesn’t support loading data directly from a dataframe. Instead, we need to extract the desired variables from the dataframe and convert them into vectors or matrices in *numpy* format: y should be an nx1 array (where n is the number of observations) and x should be a two-dimensional array with **n** rows. Each column in this array corresponds to an independent (exogenous) variable. Notably, this excludes the constant vector.

To illustrate this process, let’s use the columbus dataset (see Sect. [2.​3.​3](#487667_2_En_2_Chapter.xhtml) below for details) as an example to transform a dataframe into a numpy-compatible array. If we aim to set **y** to the CRIME variable of columbus, the vector would be constructed as follows:

y = columbus['CRIME'].values

For **x**, if we desire only one independent variable (e.g., INC), the code would be:

x = np.array([columbus.INC]).T

Here, the option “.T” is used to transpose the vector, transforming it into a two-dimensional array.

If we want more than one independent variable, for instance INC and HOVAL, the code be the following:

x_names = ['INC', 'HOVAL']x = columbus[x_names].values

Using these conventions, you can easily format your dataframe data to be compatible with libpysal and spreg.

Now, we can estimate a simple regression model using the command OLS, as follows:

import libpysalimport spregfrom spreg import OLSmodel = OLS(y, x)

Once the model is estimated, all the related information are stored in the variable model. For example, it is possible to obtain the estimates of the regression coefficients and some other useful information with the following commands:

model.betamodel.summary

When estimating a simple linear regression, the easiest method to plot the data on a scatter diagram is the following:

sns.regplot(x=“x”, y=“y”, data=data)

In this context, data is the Pandas dataframe from which the “x” and “y” variables are extracted, as previously described. Upon executing the above function, we generate a scatter diagram of the data points based on the “x” and “y” columns from the data dataframe and we overlay a regression line on it. This line best captures the trend and relationship between the “x” and “y” variables, making it a convenient tool to glean a visual sense of the data's behavior.

Moreover, it is possible to calculate the model AIC and BIC tests that are not included in the previous output with the following commands:

spreg.akaike(model)spreg.schwarz(model)

Similarly, the Breusch-Pagan test of homoscedasticity can be computed with the function breusch_pagan with the following intuitive syntax.

breusch_pagan(model)

The degrees of freedom, the value of the test and the p-value can then be printed as follows:

test = spreg.breusch_pagan(model)test['df']test['bp']test['pvalue']

Similarly, for the Jarque-Bera normality test, use the following commands:

test = spreg.jarque_bera(model)test['df']test['jb']test['pvalue']Key Terms and Concepts Introduced

*   Linear model with independent disturbances

*   Ordinary least squares (OLS) estimation method

*   Best Linear Unbiased Estimator (BLUE)

*   Properties of the parameter estimators: unbiasedness, efficiency, consistency, normality

*   Maximum likelihood (ML) estimation method

*   Score function

*   Fisher’s information matrix

*   Method of moments (MM) estimation method

*   Hypothesis testing on the model’s parameters

*   F-test on the model

*   Coefficient of determination *R*²

*   Adjusted *R*²

*   Akaike information criterion (AIC)

*   Schwartz (or Bayesian) information criterion (BIC)

*   Likelihood ratio test

*   Wald test

*   Rao’s score test (or Lagrange multiplier)

*   Jarque-Bera test

*   Heteroscedasticity

*   Breusch-Pagan test of homoscedasticity

*   Autocorrelation

*   Generalized least squares (GLS) (or Aitken) estimation criterion

*   Exogeneity

*   Two-stages least squares (2SLS) estimation method (generalized Instrumental Variable Estimator)

*   Relevant instruments

*   Exogenous instruments.

Questions

1.  1.

    Under which conditions are the OLS estimators equivalent to the ML estimators? Are these conditions likely to be encountered when dealing with regressions on spatial data? What are the implications of such equivalence? What are the implications of the lack of this equivalence?

2.  2.

    Suppose we have a variable *y* = regional consumption and variable *x* = regional income both expressed in thousands of dollars and assume further the regression model ![$$y = \beta x + \varepsilon$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq79.png). What are the consequences on the OLS estimator of ![$$\beta$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq80.png) (say ![$$\hat{\beta }$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq81.png)) of expressing the income in millions of dollars instead? What happens if the consumption is also expressed in millions of dollars?

3.  3.

    What are the crucial elements to consider if we want to judge the goodness of fit of the empirically observed data to our theoretical model?

4.  4.

    In instrumental variable (IV) estimation how can we prove that an instrument is *relevant*?

5.  5.

    In time series regression modeling we test autocorrelation in the residuals using the Durbin-Watson test statistics defined by ![$$d = {{\sum\limits_{t = 2}^{T} {\left[ {e_{t} - e_{t - 1} } \right]^{2} } } \mathord{\left/ {\vphantom {{\sum\limits_{t = 2}^{T} {\left[ {e_{t} - e_{t - 1} } \right]^{2} } } {\sum\limits_{t = 1}^{T} {e_{t}^{2} } }}} \right. \kern-0pt} {\sum\limits_{t = 1}^{T} {e_{t}^{2} } }}$$](images/487667_2_En_1_Chapter/487667_2_En_1_Chapter_TeX_IEq82.png) *t* = 1*,…, T*. Such a test exploits the natural ordering of the time observations which is evident in the expression observing that the time index *t* ranges between 1 and *T*. What elements do we have to take into account when testing residuals autocorrelation on spatial data?

6.  6.

    Why do we have to use the GLS estimation procedure instead of the OLS procedure when estimating a regression model on data that do not satisfy the hypotheses of homoscedasticity and/or residuals uncorrelation?

Exercises

**Exercise 1.1**

The data reported in the table below refer to some regional economic data in the United Kingdom. They report the regional Gross Value Added (GVA) as a percentage of the country total, labor productivity (reported to a country total of 100) and the business birth rate.

| Country | Region | GVA (% of UK) | Labor productivity (UK = 100) | Business birth rate (%) |
| --- | --- | --- | --- | --- |
| Wales |   | 3.6 | 81.5 | 9.3 |
| Scotland |   | 8.3 | 96.9 | 10.9 |
| Northern Ireland |   | 2.3 | 82.9 | 6,5 |
| England | North of England | 3.2 | 86.2 | 11.2 |
| England | North West England | 9.5 | 88.6 | 11.1 |
| England | Yorkshire & Humberside | 6.9 | 84.7 | 10.5 |
| England | East Midlands | 6.2 | 89.2 | 10.3 |
| England | West Midlands | 7.3 | 89.1 | 10.5 |
| England | East Anglia | 8.7 | 96.8 | 10.5 |
| England | Greater London | 21.6 | 139.7 | 14.6 |
| England | South East England | 14.7 | 108.3 | 10.8 |
| England | South West England | 7.7 | 89.8 | 9.6 |

*Source* [http://​www.​statistics.​gov.​uk/​hub/​index.​html](http://www.statistics.gov.uk/hub/index.html)

Using the *R* codes reported in Sect. [1.4](#487667_2_En_1_Chapter.xhtml_Sec4) do the following:

1.  1.

    Estimate the model that explains the GVA as a function of both labor productivity and business birth rate (model 1).

2.  2.

    Estimate two models that explain respectively the GVA as a function of labor productivity and business birth rate (model 2 and model 3).

3.  3.

    Compare the results obtained for model 1, model 2 and model 3\. Which is the preferred model in terms of fit to the empirical data? What elements did you take into consideration when choosing the preferred model?

4.  4.

    Regress labor productivity on business birth rate (model 4).

5.  5.

    Calculate the residuals of model 1.

6.  6.

    Test the hypothesis of normality and of homoscedasticity of model 1 under the hypothesis that the innovations are not correlated.

7.  7.

    Observe the geographical distribution of the residuals of model 1 with reference to the maps reported in the figure here below. Do you notice any interesting geographical pattern?

![](images/487667_2_En_1_Chapter/487667_2_En_1_Figb_HTML.png)

A map of the United Kingdom with 12 regions marked. The regions include North East England, North West England, Yorkshire and The Humber, East Midlands, West Midlands, East of England, Wales, London, South East England, Ireland, Northern Ireland, and South West England.

*Map of the 12 UK regions*.

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2024G. ArbiaA Primer for Spatial EconometricsPalgrave Texts in Econometrics[https://doi.org/10.1007/978-3-031-57182-4_2](https://doi.org/10.1007/978-3-031-57182-4_2)

# 2. Some Important Spatial Definitions

Giuseppe Arbia^([1](#487667_2_En_2_Chapter.xhtml_Aff5) [ ](#487667_2_En_2_Chapter.xhtml_ContactOfAuthor2))(1)Catholic University of the Sacred Heart, Rome, ItalyGiuseppe ArbiaEmail: [giuseppe.arbia@unicatt.it](mailto:giuseppe.arbia@unicatt.it)

## 2.1 The Spatial Weight Matrix ***W*** and the Definition of Spatial Lag

If some autocorrelation is present in the stochastic disturbances, some or all of the elements of the off-diagonal of matrix VC are different from zero. In such a situation, as said, the optimal properties of the OLS are not valid and the GLS criterion can only be applied if we are able to specify a plausible form of autocorrelation. In view of this, the following chapters will consider various alternatives to model non-diagonal variance–covariance matrices when data are observed in geographical units such as countries or regions. In this section we will introduce some preliminary concepts.

When we observe a phenomenon in say, *i* = 1,…, *n* regions, non-diagonal variance–covariance matrices arise from the presence of spatial autocorrelation among the stochastic terms. Positive spatial autocorrelation arises when units that are *close* to one another are more similar than units that are far apart. Similarly, *VC* matrices can also display spatial heterogeneity when some areas present more variability than others. As an example, see Fig. [2.1](#487667_2_En_2_Chapter.xhtml_Fig1).![](images/487667_2_En_2_Chapter/487667_2_En_2_Fig1_HTML.png)

2 8 by 8 regular square lattice grids. a. It has squares shaded in different shades, with some squares in the bottom left and top right corners left unshaded. b. It is divided into 2 sections. The left section has a checkerboard-shaded pattern, while the right section has dark and light shades.

Fig. 2.1

Spatial autocorrelation and spatial heterogeneity among 64 spatial units arranged in a 8-by-8 regular square lattice grid. Different greytones refer to different values of the variables under study ranging from low values (white) to high values (black). **a** Spatial autocorrelation. **b** Spatial heterogeneity. Left pane: high variability. Right pane: low variability

In the definition of spatial autocorrelation we mentioned the concept of *closeness* that requires some further specification. Indeed, the major difference between standard econometrics and spatial econometrics lies in the fact that, in order to treat spatial data, we need to avail two different sets of information.

The first information is related to the observed values of the economic variables whereas the second information relates to the particular location where those variables are observed and to the various links of proximity between all spatial observations. The presence of this extra set of information related to space is also the reason why the standard econometric and statistical packages (e.g., Eviews or SPSS) are so reluctant to introduce dedicated modules to spatial econometrics and spatial statistics which require extra capabilities in order to deal with spatial maps. If data are observed on a regular square lattice grid, like the one reported in Fig. [2.1](#487667_2_En_2_Chapter.xhtml_Fig1), *closeness* can be straightforwardly defined by choosing between the so-called *rooks criterion* (two units are close to one another if they share a side) or the *queen’s criterion* (two units are close to one another if they share a side or an edge) drawing on the chess move analogues illustrated in Fig. [2.2](#487667_2_En_2_Chapter.xhtml_Fig2).![](images/487667_2_En_2_Chapter/487667_2_En_2_Fig2_HTML.png)

2 8 by 8 regular square lattice grids, each shaded in a checkerboard pattern. a. It presents the movement of a rook horizontally and vertically with arrows. b. It presents the movement of a queen horizontally, vertically, and diagonally with arrows.

Fig. 2.2

Contiguity criteria in a regular square lattice grid. **a** Rook’s move and **b** Queen’s move

However, in spatial econometrics, almost invariably, we have to deal with irregularly spaced administrative units, such as regions or countries, so that further definitions are required.

At the heart of spatial econometrics methods is the definition of the so-called *weights matrix* (or *connectivity matrix*). The simplest of all definitions is the following:![$${}_{n}W_{n} = \left[ {\begin{array}{*{20}c} {w_{11} } &amp; {...} &amp; {} &amp; {w_{n1} } \\ {...} &amp; {w_{ij} } &amp; {} &amp; {} \\ {} &amp; {} &amp; {} &amp; {} \\ {w_{1n} } &amp; {} &amp; {} &amp; {w_{nn} } \\ \end{array} } \right]$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ1.png)(2.1)in which each generic element is defined as![$$w_{ij} = \left\{ {\begin{array}{*{20}c} {1{\text{ if }}j \in N(i)} \\ {0{\text{ otherwise}}} \\ \end{array} } \right.$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ2.png)(2.2)

*N(i)* being the set of neighbors of location j. By definition, we have that ![$$w_{ii} = 0$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq1.png).

Different concepts of the neighboring set *N(i)* are possible, ranging from the one based on the mere adjacency between the two territorial units illustrated in Fig. [2.2](#487667_2_En_2_Chapter.xhtml_Fig2), to those based on a *maximum distance* (that is ![$$j \in N(i)$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq2.png) if ![$$d_{ij} &lt; d_{\max }$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq3.png), ![$$d_{ij}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq4.png) being the distance between location *i* and location j), to those based on the *nearest neighbor* *criterion*. More general ***W*** matrices can also be specified by considering the entries ![$$w_{ij}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq5.png) as (negative) functions of geographical, economic or social distances between areas rather than simply characterized by dichotomous entries like in Eq. ([2.2](#487667_2_En_2_Chapter.xhtml_Equ2)).

Example 2.1 Some examples of ***W*** matrices

*Some* *simple examples of* ***W*** *matrices for a system of irregular areas are reported here below. We consider a system of 8 irregular regions (a) and the corresponding W matrix calculated with various criteria: (b)* *adjacency, (c) nearest neighbor**, (d) distance* <2\.  *Distances are measured between the centroids of the regions. A cell’s side is conventionally set equal to 1\. Notice that not necessarily W matrices have to be symmetrical has it happens, e.g., in case (d). Notice, further, that conventionally we always have a 0 in the main diagonal in that each area is not considered a neighbor to itself.*

![](images/487667_2_En_2_Chapter/487667_2_En_2_Figa_HTML.png)

4 tables. a. A table of 4 by 6 is divided into 8 irregular regions numbered 1 to 8\. b, c, and d. Each table has 8 columns and 8 rows, with cells filled with either 0 or 1.

Quite often the *W* matrices are standardized to sum unity in each row. In this case we have:![$$w_{ij}^{*} = \frac{{w_{ij} }}{{\sum\limits_{j = 1}^{n} {w_{ij} } }};\,w_{ij}^{*} \in W*$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ3.png)(2.3)This standardization may be very useful in some instances. For example, by using the standardized weights we can define the matrix product![$$L(y) = W^{*} y$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ4.png)(2.4)in which each single element is equal to:![$$L(y_{i} ) = \sum\limits_{i = 1}^{n} {w_{ij}^{*} y_{j} = } \sum\limits_{i = 1}^{n} {\frac{{w_{ij}^{{}} y_{j} }}{{\sum\limits_{i = 1}^{n} {w_{ij} } }} = } \frac{{\sum\limits_{j \in N(i)} {y_{j} } }}{\# N(i)}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ5.png)(2.5)with *#N(i)* representing the cardinality of the set *N(i)*. The term in Eq. ([2.5](#487667_2_En_2_Chapter.xhtml_Equ5)) represents the average of variable *y* observed in all the locations that are neighbors to location *i* (according to the criterion chosen in defining *W*). It therefore assumes the meaning of the *spatially lagged value* of ![$$y_{i}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq6.png) and for this reason is often indicated with the symbol *L(y)* by analogy with the lag operator in time series analysis.Example 2.2 UK regions contiguity-based W matrix

*As an example we can derive the W matrix for the 12 UK regions reported in Exercise* 1.1\. *A contiguity-based version is reported here below.*

![](images/487667_2_En_2_Chapter/487667_2_En_2_Figb_HTML.png)

A 13 by 12 matrix with Scotland, N Ireland, Wales, N of England, N W England, Yorkshire and Humber, W Midlands, E Midlands, E Anglia, S W England, S E England, and G London as the column and row headers. The last column is for row sum. The cells are filled with either 0 or 1.

*Notice that an island (namely Northern Ireland) does not have any neighbor. The last column reports the number of neighbors for each region. The row-standardized version of the W matrix is reported here below. Notice that the row summation is now equal to 1.*

![](images/487667_2_En_2_Chapter/487667_2_En_2_Figc_HTML.png)

A 13 by 12 matrix with Scotland, N Ireland, Wales, N of England, N W England, Yorkshire and Humber, W Midlands, E Midlands, E Anglia, S W England, S E England, and G London as the column and row headers. The last column is for row sum. The cells are filled with different values.

*The fact that Northern Ireland does not have any neighbor constitutes a problem if we want to compute* *a spatially lagged variable* *because, in this case, the value of the “spatially lagged” variable for Northern Ireland would always be zero. To tackle this problem we can conventionally consider the closest region (Scotland) as a neighbor of Northern Ireland even if, strictly speaking, the two regions do not share a common boundary. Having made this correction to the row-standardized* ***W*** *matrix, it becomes:*![$$W = \left[ {\begin{array}{*{20}c} 0 &amp; {0.5} &amp; 0 &amp; {0.5} &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\ 1 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; {0.33} &amp; 0 &amp; {0.33} &amp; 0 &amp; 0 &amp; {0.33} &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; {0.5} &amp; {0.5} &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; {0.2} &amp; {0.2} &amp; 0 &amp; {0.2} &amp; {0.2} &amp; {0.2} &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; {0.33} &amp; {0.33} &amp; 0 &amp; 0 &amp; {0.33} &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; {0.2} &amp; 0 &amp; {0.2} &amp; 0 &amp; 0 &amp; {0.2} &amp; 0 &amp; {0.2} &amp; {0.2} &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; {0.2} &amp; {0.2} &amp; {0.2} &amp; 0 &amp; {0.2} &amp; 0 &amp; {0.2} &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; {0.5} &amp; 0 &amp; 0 &amp; {0.5} &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; {0.5} &amp; 0 &amp; 0 &amp; 0 &amp; {0.5} &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; {0.2} &amp; {0.2} &amp; {0.2} &amp; {0.2} &amp; 0 &amp; {0.2} \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; 0 \\ \end{array} } \right]$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equa.png)*Now consider again the set of data reported in Exercise 1.1\. If we pre-multiply the vector of the variable “labor productivity” (say variable y) by the (row-standardized)* ***W*** matrix we obtain* *the spatially lagged variable* *reported in the second column of the following table.*

| *y* | *W*y* |
| --- | --- |
| *81,5* | *91,55* |
| *96,9* | *81,50* |
| *82,9* | *105,83* |
| *86,2* | *86,65* |
| *88,6* | *86,42* |
| *84,7* | *87,96* |
| *89,2* | *101,72* |
| *89,1* | *93,52* |
| *96,8* | *98,70* |
| *139,7* | *98,75* |
| *108,3* | *100,92* |
| *89,8* | *108,3* |

## 2.2 Testing Spatial Autocorrelation Among *OLS* Residuals Without an Explicit Alternative Hypothesis

The most widely used test for spatial autocorrelation among OLS regression residuals is based on a general measure of spatial correlation introduced by Moran ([1950](#487667_2_En_2_Chapter.xhtml_CR10)) and proposed by Cliff and Ord ([1972](#487667_2_En_2_Chapter.xhtml_CR6)) as a test statistic for the null of uncorrelation among regression residuals. Notice that this statistic was introduced in the literature before the analogous measure for time series regression residuals: the celebrated Durbin-Watson statistics (Durbin & Watson, [1951](#487667_2_En_2_Chapter.xhtml_CR7)) even if, as already said, its extension to deal with regression residuals was published only later (Cliff & Ord, [1972](#487667_2_En_2_Chapter.xhtml_CR6)). Indeed, the Durbin-Watson statistics can be defined as a special case of the Moran statistics by simply defining an appropriate ***W*** matrix (see, e.g., Arbia, [2006](#487667_2_En_2_Chapter.xhtml_CR3)). In its essence Moran’s statistics takes the form of a correlation between the regression residuals and their spatially lagged values, that is:![$${\text{Corr}}(\varepsilon ,L\varepsilon ) = \frac{{\text{Cov}}(\varepsilon ,L\varepsilon )}{{\sqrt {{\text{Var}}(\varepsilon ){\text{Var}}(L\varepsilon )} }}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ6.png)(2.6)From Eq. ([2.6](#487667_2_En_2_Chapter.xhtml_Equ6)), by using the definition of spatial lag given in Eq. ([2.4](#487667_2_En_2_Chapter.xhtml_Equ4)) and assuming (by analogy to what happens with stationary time series) that:![$${\text{Var}}(\varepsilon ) = {\text{Var}}(L\varepsilon )$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ7.png)(2.7)we have![$${\text{Corr}}(\varepsilon ,L\varepsilon ) = \frac{{\text{Cov}}(\varepsilon ,L\varepsilon )}{{{\text{Var}}(\varepsilon )}} = \frac{{\varepsilon^{T} W\varepsilon }}{{\varepsilon^{T} \varepsilon }}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ8.png)(2.8)It can be shown that, due to the nature of the spatial lag definition, equality ([2.7](#487667_2_En_2_Chapter.xhtml_Equ7)) does not hold for spatial data where we have instead ![$${\text{Var}}(\varepsilon ) \ge {\text{Var}}(L\varepsilon )$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq7.png) (see Arbia, [1989](#487667_2_En_2_Chapter.xhtml_CR2)). One of the effects of this inequality is that the measure introduced in Eq. ([2.8](#487667_2_En_2_Chapter.xhtml_Equ8)) is not limited by 1 in absolute value, but possesses narrower limits given by ![$$\left| I \right| \le \sqrt {\frac{{\text{Var}}(L\varepsilon )}{{{\text{Var}}(\varepsilon )}}}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq8.png). However, partly for historical reasons, and more substantially for the equivalence that can be demonstrated with a Lagrange Multiplier test (see Sect. [3.​7](#487667_2_En_3_Chapter.xhtml)), this is the definition that is currently prevailing in the literature and the one implemented in the software routines (alternatives are discussed in Whittle, [1954](#487667_2_En_2_Chapter.xhtml_CR13), in Cliff & Ord, 1981, and more recently in Li et al., [2007](#487667_2_En_2_Chapter.xhtml_CR9)). In its original definition Moran’ I statistics considers the *biased* estimator of the variance in the denominator of Expression ([2.8](#487667_2_En_2_Chapter.xhtml_Equ8)) and a normalizing factor for the numerator equal to the sum of the weights. As a consequence the empirical counter-part of ([2.8](#487667_2_En_2_Chapter.xhtml_Equ8)) can be expressed as:![$$I = \frac{{ne^{T} We}}{{e^{T} e[\sum\nolimits_{i} {\sum\nolimits_{j} {w_{ij} ]} } }}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ9.png)(2.9)When the weight matrix is row-standardized then ![$$\sum\nolimits_{i} {\sum\nolimits_{j} {w_{ij} = n} }$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq9.png) and the previous expression simplifies as:![$$I = \frac{{e^{T} We}}{{e^{T} e}}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ10.png)(2.10)Cliff and Ord ([1972](#487667_2_En_2_Chapter.xhtml_CR6)) derived the sampling distribution of the *I* statistic under two different hypotheses: (i) randomization and (ii) normality of residuals. In the first case the sampling distribution is obtained by considering all possible permutations of the observed data on the boundary system and calculating the *I-*Moran statistics in each of them. They also proved that the asymptotical distribution is normal with an expected value that does not depend on the particular hypothesis chosen and that is always expressed by:![$$E(I) = \frac{{n \, {\text{tr}}(M_{x} W)}}{{S_{0} \left( {n - k} \right)}}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ11.png)(2.11)with ![$$S_{0} = \sum\nolimits_{i} {\sum\nolimits_{j} {w_{ij} } }$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq10.png), ![$$M_{x} = I - P_{x}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq11.png) and ![$$P_{x} = X(X^{T} X)^{ - 1} X^{T}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq12.png). In contrast, its variance depends on the hypothesis selected. In particular, if we assume normality of the residuals, it can be expressed as:![$$({\text{Var}}(I) = \left( {\frac{n}{{S_{0} }}} \right)^{{_{{^{2} }} }} \frac{{ \, {\text{tr}}(M_{x} WM_{x} W^{T} ) + {\text{tr}}(M_{x} W)^{2} + \left[ {{\text{tr}}(M_{x} W)} \right]^{2} }}{{\left( {n - k} \right)\left( {n - k + 2} \right)}} - E(I)^{2}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_Equ12.png)(2.12)

Notice that the *I*-Moran test suffers from the limitation of not being based on an explicit alternative hypothesis. However, due to the already mentioned equivalence of the test (proved by Burridge, [1980](#487667_2_En_2_Chapter.xhtml_CR4)) to a *LM* test, this is not a major drawback. The presentation of alternative test statistics for the hypothesis of residual correlation cannot be treated in more detail until we present some explicit formulations for the alternative hypothesis. This aim is accomplished in Chapter [3](#487667_2_En_3_Chapter.xhtml) and so we will revisit this issue again in Sect. [3.​7](#487667_2_En_3_Chapter.xhtml).

Example 2.3 Okun’s law for the 20 Italian regions*The Okun’s law* (Okun, [1962](#487667_2_En_2_Chapter.xhtml_CR11)) *is an inverse relationship between the variation of the* *unemployment* *rate and the variation of the real GDP. The following table reports the data necessary to test Okun’s law on the 20 Italian regions. The variations of the two variables are observed in the period 1990–2010.*

|   | Variation of Unemployment rate | Variation of Real GDP |   | Variation of Unemployment rate | Variation of Real GDP |
| --- | --- | --- | --- | --- | --- |
| *1. Piedmont* | *4.2* | *1* | *11. Marche* | *4.2* | *1.8* |
| *2. Aosta Valley* | *3.2* | *1.9* | *12. Latium* | *6.4* | *2* |
| *3. Lombardy* | *3.4* | *1.7* | *13. Abruzzo* | *6.2* | *0.5* |
| *4. Trentino Alto Adige* | *2.75* | *1.7* | *14. Molise* | *8.1* | *0.9* |
| *5. Veneto* | *3.3* | *1.8* | *15. Campania* | *11.2* | *0.4* |
| *6. Friuli Venezia Giulia* | *3.4* | *1.9* | *16. Puglia* | *11.2* | *1.8* |
| *7. Liguria* | *4.8* | *2.3* | *17. Basilicata* | *9.6* | *1.4* |
| *8. Emilia Romagna* | *2.9* | *2* | *18. Calabria* | *11.3* | *0.2* |
| *9. Tuscany* | *4.3* | *1.1* | *19. Sicily* | *13* | *0.1* |
| *10. Umbria* | *4.6* | *2.3* | *20. Sardinia* | *9.9* | *0.7* |

*The scatter diagram reported here below shows the negative relationship expected from theory.*![](images/487667_2_En_2_Chapter/487667_2_En_2_Figd_HTML.png)

A scatter plot plots the variation in the unemployment rate versus the variation in the real G D P. It plots a linearly declining line, fitting the datasets for north and south regions. The R squared value for the linear regression is 0.469.

*The graph shows that the variation of unemployment rate is systematically higher than expected in the Southern Italian regions (green circles, corresponding to positive residuals) and lower in the Northern Italian regions (blue circles, corresponding to negative residuals), which could be interpreted as a possible model miss-specification and as a clear symptom of* *residual spatial* *autocorrelation**.*

*The result of the estimation of the model with the OLS is reported here below together with the main test statistics.*

| Parameter |   | Standard error | *t*-test | *p*-value |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq13.png) | *10.971* | *1.283* | *8.8551* | *9.38e-08**** |
| ![$$\beta_{1}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq14.png) | *−3.326* | *0.835* | *−3.984* | *0.000871**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *R*^(*2*) = *0.4686* | *Adjusted R*^(*2*) = *0.4391* | *F-statistics* = *15.87 (p-value* = *0.0008705)* |
| *AIC* = *98.28693* | *BIC* = *101.2741* | *JB test* = *1.2331 (p-value* = *0.5398)* |
| *BP test* = *0.0225 (p-value* = *0.8808)* |   |

*The F-test is highly significant and leads to the acceptance of the model. Furthermore both parameters are significantly different from zero at the usual confidence level. The JB and the BP tests lead to the acceptance of, respectively, the hypothesis of normality and homoscedasticity. The table here below summarizes the calculation of the I-Moran test statistics for the hypothesis of spatial correlation of the residuals. Notice that the W matrix was specified by contiguity (the two islands are considered neighboring to the closest region).*

***Moran’s I test***

|   | Observed value | Expected value | Variance | *z*-test | *p*-value |
| --- | --- | --- | --- | --- | --- |
| *Moran’s I* | *0.40857021* | *−0.06968484* | *0.02737778* | *2.8904* | *0.001924* |

*The Moran’s I test reveals the presence of a significant positive spatial* *autocorrelation* *among the regression residuals thus imposing a re-discussion of all the results previously obtained and a redefinition of the model. In this particular case, in the presence of positive spatial autocorrelation,* *both the t-tests* *and the F-test will be inflated leading us to accept as good, models that should be rejected. Furthermore both JB and BP tests were not significant thus leading to the acceptance of the hypothesis of homoscedasticity and normality. However since we have detected significant spatial autocorrelation in the residuals both tests may lead to misleading conclusions.*

Example 2.4 Phillips curve for the 20 Italian regions

*The Phillips curve* (Phillips, [1958](#487667_2_En_2_Chapter.xhtml_CR12)) *is an inverse relationship between the rate of* *unemployment* *and the rate of* *inflation. It states that lower unemployment is associated with a higher rate of* *inflation. Even if it was originally proposed to explain the historical behavior of the two variables, it was considered to explain also their spatial variations* (Anselin, 1988)*. The following table reports the data necessary to test Phillips model on the 20 Italian regions.*

*The scatter diagram reported here below shows a positive relationship.*

![](images/487667_2_En_2_Chapter/487667_2_En_2_Fige_HTML.png)

A scatter plot plots the variation in the unemployment rate versus the variation in the price index. It plots a linearly rising line, fitting the datasets for north and south regions. The R squared value for the linear regression is 0.519.

*However, the graph also shows that the variation in the unemployment rate is systematically higher than expected in the Southern Italian regions (green circles, corresponding to positive residuals) and lower in the Northern Italian regions (blue circles corresponding to negative residuals), which could possibly be an indication of* *residual spatial* *autocorrelation**.*

*The result of the estimation of the model with the OLS is reported here below.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq15.png) | *−9.827* | *3.720* | *−2.642* | *0.016568** |
| ![$$\beta_{2}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq16.png) | *8.746* | *1.984* | *4.409* | *0.000338**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *R*^(*2*) = *0.5193* | *Adjusted R*^(*2*) = *0.4926* | *F-statistics* = *19.44 (p-value* = *0.000338)* |
| *AIC* = *96.28177* | *BIC* = *99.26897* | *JB test* = *0.0128 (p-value* = *0.9936)* |
| *BP test* = *0.2556 (p-value* = *0.6131)* |   |

*All tests of significance of the parameters lead to reject the null hypothesis thus suggesting to accept the model. Similar indications come from the analysis of the F-test and of the tests of normality and homoscedasticity. By specifying a W matrix by contiguity (as in Example* [2.3](#487667_2_En_2_Chapter.xhtml_FPar3)*), the calculation of the Moran’s I test of spatial* *autocorrelation* *among the residuals produces the following results:*

**Moran’s I test**

|   | *Observed value* | *Expected value* | *Variance* | *z-test* | *p-value* |
| --- | --- | --- | --- | --- | --- |
| *Moran’s I* | *0.3212607* | *−0.06938126* | *0.02711169* | *1.5297287* | *0.063042* |

*In this case, although a positive spatial correlation is detected, this is not significant at the 5% level of confidence.*

## 2.3 Computer Codes: R

The creation and the management of a ***W*** matrix is the trickiest part in running a spatial regression in any software. It is also what distinguishes software with spatial capabilities from standard econometric software. For this reason, we will devote a significant part of the present chapter to discuss some of the most important steps needed for its creation, its import from external resources and its management.

### 2.3.1 Creating and Managing W Matrices

Let us start discussing the *R* procedures for creating and managing a spatial weight matrix. In the reminder of this section we will then present the analogous STATA and the Python procedures.

The *R* procedures that will be illustrated in the present section are contained in the package spdep. To install the package, type the command:

>install.packages(”spdep”)

for the first time and then at the beginning of each new session, call it back by typing:

>library(spdep)

Consider, to start, the case of a regular square lattice grid of dimension (e.g., 3-by-3). The software *R* generates the list of neighbors automatically with the command:

> Wnb<-cell2nb(3,3,type=" ")

where the type can be specified as either “rook” or “queen” according to the typology of neighborhood chosen.

The command indicates that we want to change our data from a cell system (cell) to (2) a list of neighbors (nb).

The object Wnb is just a list of neighbors. If we type Wnb we obtain a summary of the information contained in it (the number of regions, the number of proximity links, the average number of links and the number and the percentage of non-zero links). Once this object is created, we have to transform it into an actual matrix, say *W**,*** through the command:

> W<-nb2listw(Wnb)

The command indicates that we want to change our data from a list of neighbors (nb) to (2) a weight matrix (listw). In order to visualize the neighbors, type:

> W$weights

Once the weight matrix ***W*** is created, the spatially lagged variable of a variable X (say *WX*) can be easily obtained through the command.

> WX<-lag.listw(W,X)

*WX* being just a conventional name assigned to this new variable.

Consider now the case of an **irregular set of regions** and let us consider, as an example, the 20 Italian regions, already described in Examples [2.3](#487667_2_En_2_Chapter.xhtml_FPar3) and [2.4](#487667_2_En_2_Chapter.xhtml_FPar4), whose boundaries are reported in the following Fig. [2.3](#487667_2_En_2_Chapter.xhtml_Fig3).![](images/487667_2_En_2_Chapter/487667_2_En_2_Fig3_HTML.png)

A map of Italy with the boundaries of the 20 Italian regions marked. The regions are numbered from 1 to 20\. Regions 17 to 19 are in the south, while region 20 is in the south-west. Regions 1 to 6 are in the northern regions.

Fig. 2.3

Boundaries of the 20 Italian regions

We will first illustrate a procedure that, although dated, allows us to present a data format which is still useful in many spatial procedure (see, e.g., the next Sect. [2.5.1](#487667_2_En_2_Chapter.xhtml_Sec4)). In order to create a ***W*** matrix, we need two different objects, namely:

1.  1.

    an external file containing for each region the list of neighbors. This file has to be saved as a text files and named with the extension .GAL.

2.  2.

    an internal variable containing only the region identifier (e.g., 1, 2, …20).

For the 20 Italian regions reported in the previous Fig. [2.3](#487667_2_En_2_Chapter.xhtml_Fig3), the .GAL file will have the following format:

| First line |   |
| 0 20 | Italy ita_regions (this is the header: it starts with a mandatory 0 followed by the number of regions (20), by the name of the regional system (Italy) and by a variable containing the polygon identifier (ita_regions)) |
| Second line |   |
| 1 1 | (the region identifier and the number of neighbors. This lines states that region 1 has only 1 neighbor) |
| Third line |   |
| 2 | (the polygon identifier of the single neighbor of region 1\. This line states that region 1 has only region 2 as a neighbor) |
| Fourth line |   |
| 2, 4 | (the second region has 4 neighbors) |
| Fifth line |   |
| 1, 3,7, 8 | (the polygon identifiers of the 4 neighbors of region 2) |
| …… |   |

and so on. For the full file see below.

| File*:* *Italy.GAL* |
| --- |
| 0 20 italy ita_regions |
| 2 4 |
| 1 3 7 8 |
| 3 4 |
| 2 4 5 8 |
| 9 5 |
| 7 8 10 11 12 |
| 1 1 |
| 2 |
| 15 4 |
| 12 14 16 17 |
| 19 2 |
| 18 20 |
| 18 2 |
| 17 19 |
| 11 4 |
| 9 10 12 13 |
| 17 3 |
| 15 16 18 |
| 4 2 |
| 3 5 |
| 5 4 |
| 3 4 6 8 |
| 12 6 |
| 9 10 11 13 14 15 |
| 6 1 |
| 5 |
| 10 5 |
| 8 9 11 12 13 |
| 13 3 |
| 10 12 14 |
| 7 3 |
| 2 8 9 |
| 14 4 |
| 12 13 15 16 |
| 8 5 |
| 2 3 5 7 9 |
| 20 1 |
| 19 |
| 16 3 |
| 14 15 17 |

end of the file

Concerning the second of the two files needed for the procedure, the polygon identifier is represented by the internal variable ita_regions that, in this case, can be created with command:

>ita_regions<-c(2,3,9,1,15,19,18,11,17,4,5,12,6,10,13,7,14,8,20,16)

or read from an external file. Once we have created these two objects, they can be read in *R* through the command:

>nbitaly<-read.gal("Italy.GAL", region.id=ita_regions)

Notice that the whole path of the .GAL file has to be fully specified so that it can be univocally identified by the procedure.

The object nbitaly thus obtained has to be transformed into an actual *W* matrix through the command seen above:

> witaly<-nb2listw(nbitaly)

If we further require a row-standardization of the *W* matrix the previous command needs to be modified as follows:

> witaly<-nb2listw(nbitaly, style=”W”)

Let us now consider the more common case in which a *W* matrix is obtained by reading external files generated by Geographical Information Systems (GIS) (see Burrough et al., [2014](#487667_2_En_2_Chapter.xhtml_CR5)). and publicly available for many regional systems. For instance, if we follow the link [http://​www.​census.​gov/​geo/​maps-data/​data/​tiger-line.​html](http://www.census.gov/geo/maps-data/data/tiger-line.html), we can download the US States boundary systems. Similarly the link [https://​ec.​europa.​eu/​eurostat/​web/​gisco/​geodata/​reference-data/​administrative-units-statistical-units/​nuts](https://ec.europa.eu/eurostat/web/gisco/geodata/reference-data/administrative-units-statistical-units/nuts) leads to the EU States boundary systems, the link [https://​www.​abs.​gov.​au/​statistics/​standards/​australian-statistical-geography-standard-asgs-edition-3/​jul2021-jun2026/​access-and-downloads/​digital-boundary-files](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/digital-boundary-files) leads to the Australian boundary systems and [https://​www.​istat.​it/​it/​archivio/​222527](https://www.istat.it/it/archivio/222527) the Italian boundary systems. These are only few examples. If we need the shapefiles related to a generic *Region* in the world, we can make an internet query such as: “shapefiles *Region*”.

Notice that all these links are continuously updated, and so they run the risk of becoming quickly obsolete in the future.

The regional boundaries and their relationships that are publicly available almost invariably appear in the form of a set of *shapefiles* which consist of (at least) three mandatory files identified by the same name (usually the name of the region of interest) and by the extensions that are, respectively, .shp, .shx and .dbf. In particular, the .shp file stores some geographical features, such as the coordinates of polygon centroids and their boundaries. The .shx file stores an index of the feature geometry and finally the .dbf file stores the attribute information of the features. To acquire the necessary information from external files, we need to develop three steps. In the first step we simply read the shapefiles from the external source into the *R* system. In step two we create a list of neighbors from the shapefiles. Finally, in step three we derive the *W* matrix from the list of neighbors using the same procedures illustrated above.

These steps are outlined below.

*STEP 1:* To import the shapefiles (e.g., the shapefile, Italy consisting of the three files Italy.shp, Italy.shx and Italy.dbf), we need the following libraries:

*   > library(sf)

*   > library(sp)

and we then use the command:

>Ita<- read_sf (“Italy.shp”).

Alternatively using the library maptools, type:

>Ita <- readShapeSpatial("Italy.shp")

Once the data are read into the *R* system, we can list the variables contained in the dataset with the following command:

>names(Ita)

we can see the plot of the borders with the command:

>plot(Ita)

Alternatively, we can use the following commands:

library(sf)Ita <- read_sf("Italy.shp")

**when the dataset is very large, it** is useful to introduce this command, that reduces the details of the maps while preserving its main features:

>Ita <- st_simplify(Ita, preserveTopology = T, dTolerance = 1000)

and then use the alternative library:

library(ggplot2)

to produce the map:

>ggplot(Ita) +>geom_sf()

It is sometimes useful to identify the centroids of each region with the command:

>coords<-coordinates(Ita)>plot(coords)

*STEP 2*

To calculate the **contiguity-based** neighbors’ list from a shapefile, we use the command:

>contnb<-poly2nb(Ita, queen=T)

The Queen criterion specified ensures that two regions are considered neighbors if they have a common boundary. The command indicates that we want to change our data from a list of polygons (poly) to (2) a list of neighbors (nb).

However, this command does not tolerate the presence of isolated areas (like, e.g., the case of islands) without any neighbor. We can force the command to include these areas by adding the option.

>contnb<-poly2nb(Ita,queen=T,zero.policy=TRUE)

but in this case a *W* matrix will be generated with one or more areas with all zero in the corresponding line. The problem may be eliminated by generating a list of neighbors based on **minimum threshold distance** using the command:

> nbnear <- dnearneigh(coords, 0, t, longlat=F)

where t is a threshold distance. If longlat=TRUE, the distance is measured in great circle kilometers (that is the distance along a path on a sphere). Conversely, longlat=FALSE do not require a sphere correction and it is the right choice for small areas. In practical cases the threshold distance t has to be identified as the smallest possible distance (so as to keep the matrix as sparse as possible) but also such that each point has at least one neighbor.

As an alternative, to calculate a list of neighbors based on a *k* nearest neighbor criterion, first of all we have to use the following command:

> knn <- knearneigh(coords, k)

where *k* is the number of neighbors assigned to each spatial unit. Then, we proceed to the storage of the neighbors with the command:

> nbk <- knn2nb(knn)

which has to be interpreted a transformation from the object knb to (2) the object nb.

*STEP 3*: The objects nb or knb created with any of the previous procedures are only lists of neighbors. Once this object is created, we have to transform it into an actual matrix, say W, through the command:

>W <- nb2mat(nb)

The command indicates that we want to change our data from a list of neighbors (nb) to (2) a weight matrix (mat).

In many R spatial procedures, however, it is often not required to create and store an actual matrix, but only an object called listw which contains only the relevant information. In this case we type:

> W <- nb2listw(nb)

We can swap from a matrix to a listw object with the command:

> listw2mat(nb)

or, vice versa, as:

> mat2listw(nb)

To calculate an inverse distance weight matrix, we proceed in a different way. First of all, we have to generate a matrix of distances through the command:

> D <- as.matrix(dist(coords))

Default is Euclidean, but we can use several alternatives such as: (“euclidean”, “maximum”, “manhattan”,“canberra”, “binary” or “minkowski”).

Then we create a W matrix where each element is the algebraic inverse of each entry of the matrix D:

> W <- 1/D

but taking care of setting to zero the main diagonal:

> for(i in 1:dim(W)[1]) {W[i,i] = 0}

To calculate an inverse distance with threshold, we proceed as before to generate the inverse distance W matrix and then we set:

W <- ifelse(W < invthreshold, 0, W)

where “invthreshold” is the inverse of the maximum threshold distance that we can arbitrarily fix.

As said already, if we need a listw instead, we can use the inverse transformation already reported (mat2listw).

Again, as shown in the previous sections, if we wish to row-standardize the weights we will have to add the extra option, e.g.:

> W<-nb2listw(contnb, glist=NULL, style =”W”)

### 2.3.2 Calculating Moran’s I Spatial Correlation

Once the weight matrix W is created with any of the previous criteria, a spatially lagged variable of a variable *X* (say *WX*) can be easily obtained through the command:

> WX <- lag.listw(W,X)

In order to compute Moran’s I on the residuals of a model previously estimated with OLS (command lm) (say model1), we use the command:

> lm.morantest(model1, W)

which uses a W matrix contained in the object W. By default, the one-sided test is considered for the hypothesis testing. To change the default, introduce the option:

> lm.morantest(model1, W, alternative = “two.sided”)

which considers the two-sided alternative hypothesis of positive or negative spatial autocorrelation.

### 2.3.3 Some Useful Spatial R Databases

The package spData contains some datasets that are very useful for additional practice. These datasets will be considered in the rest of this book for examples and practical exercises. In particular, we will consider 4 spData databases called “Used.cars”, “Baltimore”, “Boston”, and “Columbus”. Further datasets which we will use in this book are contained in the package pml.

Let us briefly describe these datasets.

To start with, in order to access the data **used.cars** type the command:

>data(used.cars)

After downloading this data, your session contains two new objects: (i) used.cars containing the actual data and (ii) usa48.nb containing the map information in the form a list of neighbors. The object used.cars contains two variables called used.cars$tax.charges and used.cars$price1960, while the object usa48.nb contains a list of neighbors from which we can generate the *W* matrix through the command:

W<-nb2listw(usa48.nb)

as seen previously.

To download the dataset **baltimore**, instead, type:

data(baltimore)

The dataset contains a list of 17 variables including the two geographical coordinates (baltimore$X and baltimore$Y).

Now let us create an object with the two coordinates by typing:

> coords<- cbind (baltimore$X, baltimore$Y)

and the W matrix through the command:

> contnb <- dnearneigh(coords, 0, 22, longlat=F)> W <- nb2listw (contnb)

where 22 is the minimum distance that guarantees that each point has at least one neighbor.

Similarly, to download the dataset **Boston**, we type the command:

>data(boston)

which downloads three objects: (i) boston.c, (ii) boston.soi and (iii) boston.utm.

The object boston.c contains 20 variables observed on 506 locations including the geographical coordinates called boston.c$LON and boston.c$LAT which could be used to create the W matrix based on a threshold distance as seen before. However, the dataset allows two more options. Indeed, the object boston.soi contains the list of neighbors so that a W matrix based on proximity could be obtained as:

>W<-nb2listw (boston.soi)

while the third object (boston.utm) contains the UTM coordinates, so that the W matrix based on distances could also be obtained with the following commands:

> contnb <- dnearneigh(boston.utm, 0, longlat=F)> W <- nb2listw (contnb)

4 being the minimum distance that guarantees that each point has at least one neighbor.

To download the dataset **Columbus**, type:

>data(columbus)

It is a dataset containing 49 observations and 22 variables including the two geographical coordinates (columbus$X and columbus$Y). So, again the W matrix can be obtained through the following command:

> contnb <- dnearneigh(coordinates (columbus$X, columbus$Y), 0, 4, longlat=F)> W <- nb2listw (contnb)

where 4 is the minimum distance that guarantees that each point has at least one neighbor.

Furthermore the dataset also provides a second object ("col.gal.nb ") containing the neighboring list, so that, as an alternative, the W matrix based on proximity could be obtained as:

>W<-nb2listw (col.gal.nb)

In addition to the datasets contained in the package spData, the package pml contains two further datasets which will be used in the book, namely: the Munnell and the Insurance datasets. (Notice that the package pml also needs to install the package collapse.)

In particular the dataset **Munnell** can be downloaded with the command data(Produc) from the library Ecdata. It contains a panel of 48 observations of the United States (from 1970 to 1986) and 11 variables.

The associated weight matrix is contained in the object usaww which can be downloaded with the following command:

>data<- usaww

Finally, the dataset **Insurance** can be downloaded with the command Insurance which contains a panel of 103 observations (referring to the Italian provinces in the years from 1998 to 2002) and 19 variables.

The weight matrix is contained in the object itaww.

data<- itaww

## 2.4 Computer Codes: STATA

### 2.4.1 Creating and Managing W Matrices

Similarly to the software R, also the package STATA makes use of the shapefiles to create the weight matrices essential to run any spatial regression. To produce the desired result, we need to install, preliminarily, a series of packages. First of all, we need the packages shp2dta and mif2dta for the transformation of the shapefiles, and the package spmap for the illustration. To this aim we use the following commands:

ssc install spmapssc install shp2dtassc install mif2dta

Secondly, we need the package spmat for the creation of the weight matrix:

ssc install spmat

Finally, we need to install the package spatwmat for importing a W matrix:

ssc install spatwmat

Once all the necessary packages are installed, we need to download a shapefile, which can be done as described in the previous section.

In order to translate the shapefile into the .dta format we can use the command:

shp2dta using shapefilename.shp, database(database_name) coordinates(coords) genid(id) gencentroids(c)

The shapefile **.shp** as well as **.dbf** (or the files.mif and.mid file in case of mif format) should be placed in the working directory.

The command shp2dta creates two files: database(database_name)creates the file with attributes, and the option coordinates(coords) creates the file with coordinates. With the genid(id) option we name the ID variable, generated in database. The option gencentroids(c) creates two variables x_c and y_c for the x and y coordinates of the centroids.

If we open the file database.dta, generated by the command shp2dta, we can visualize the objects using the command spmap:

spmap using "coords.dta", id(id)      title("Title of the map", size(*0.8))      subtitle("Subtitle ", size(*0.8))

Let us now describe how to create a weight matrix from the shapefiles. The first option is to exploit the spmatrix create from the set of sp commands. Before creating the spatial matrix, we need to set the spatial setting to the data:

spset, modify shpfile(coords.dta)

In the brackets specify the .dta file with the coordinates, generated previously.

To create the **contiguity matrix** type the command:

spmatrix create contiguity W, replace first norm(row)

This command creates a spmatrix object. W is the new name of the matrix. The option first creates only first-order neighbors, we can assign weights to the second-order neighbors by specifying them in the brackets of the option, e.g., second(0.5).

To create the **inverse distance matrix** type the command:

spmatrix create idistance W, replace norm(row)

Option norm(row)standardizes the matrix by rows. To export the matrix for external use, type.

spmatrix export W using wmat.txt

The second option to produce spatial matrix is to use the spmat command. In particular, a **contiguity matrix** can be created with the command:

spmat contiguity CONT using coords, id(id) norm(row)

This command creates an spmat object CONT, using the file coords.dta. The option id should specify the id variable in the database.dta. The default is a “queen” contiguity matrix. If, alternatively, we wish to use the “rook” method, we need to use an option rook. The option norm(row) provides the row-standardization the weights. We can see a description of the matrix by typing:

spmat su CONT, links detail

To create the **inverse distance matrix** type, instead:

spmat idistance IDIST x_c y_c, id(id) df(dhav, mi) vtr(1/100)

This command creates an spmat object IDIST using the longitude and latitude coordinates, saved in the variables x_c and y_c of the file database.dta. The option id again contains the id variable in the same file. Option df() specifies the distance function, which may be one of Euclidean (which is the default), dhaversine, rhaversine, or the Minkowski distance of order p. The option vtr() specifies the truncation method to be used. vtr(v) truncates to 0 the values of W that are less than or equal to v. Note that if we wish to truncate locations further that 100 km, we should put the value 1/100. The description of the matrix is available through the command:

spmat su IDIST, links detail

The spmat objects can already be used in the estimation or stored with a subcommand export:

spmat export CONT using filename.txt

If we already have a W matrix stored in advance as a STATA object, we can use it with the following command:

spatwmat using "matrix.dta", name(W)standardize

If we wish to row-standardize the weights we have to add the option name(W)standardize.

### 2.4.2 Calculating Moran’s I Spatial Correlation

To compute the I-Moran test on the residuals of an OLS models, we can use the command spatgsa with the following syntax:

reg y x zpredict residuals, resspatgsa residuals, w(W) m g two

which uses a weight matrix stored in the object W (e.g., imported with the procedure spatwmat). By default, the one-sided test and the hypothesis of normality are considered. Option two stands for the two-sided test, option m specifies that Moran’s I has to be reported and option g calculates also the Getis and Ord’s G coefficient.

Alternatively, we can test for spatial correlation among the residuals using the following command after OLS regression:

estat moran, errorlag(W)

where the option errorlag(W) specifies a spatial weighting matrix W that defines the error spatial lag that will be tested.

### 2.4.3 Some Useful Databases to Be Used in STATA

In Sect. [2.3.3](#487667_2_En_2_Chapter.xhtml_Sec6) we presented a series R databases such as “baltimore”, “Boston”, “columbus” and “used.cars”. In order to use them for the analysis in the STATA language we need to translate these files into the .dta format. A special STATA package foreign allows to perform such an operation.

First, we need to access the data “used.cars” in R, as seen before in Sect. [2.4](#487667_2_En_2_Chapter.xhtml_Sec8).

library(spData)data(used.cars)

Then, with the help of the library foreign we get the .dta file which can be opened in STATA with the following sequence of commands:

library(foreign)write.dta(used.cars, "Usedcars.dta")

The list of neighbors should be transferred to the necessary weighting matrix with the help of the package spdep, for example:

W <- nb2listw(usa48.nb)Wmatrix <- listw2mat(dnn.listw)

Then the weight matrix should be exported to the csv format:

write.csv(Wmatrix, file = "Wmatrix.csv")

to be imported into the STATA environment and saved in the .dta format. Analogous procedures can be followed to download the other datasets (baltimore, Boston and columbus) mentioned above.

## 2.5 Computer Codes: Python

### 2.5.1 Creating and Managing W Matrices

In view of adapting to Python all the procedures discussed in the present section, let us remark preliminarily that all the spatial weights computation, the input/output functions and the build-in example datasets are contained in the *libpysal* package.

To start with, let us consider the case of a **regular** **square lattice grid** of dimension (e.g., 3-by-3).

from libpysal.weights import lat2Ww = lat2W(3, 3)w.neighbors

Once the weight matrix W is created, the spatially lagged variable of a variable X (say WX) can be easily obtained through the command.

import libpysalwx = libpysal.weights.lag_spatial(w, x)In the case of **irregular data**, it is possible to import a GAL (.gal) file using a procedure similar to the one described for the R codes in Sect. [2.3.1](#487667_2_En_2_Chapter.xhtml_Sec4).

> import pysal
> 
> gal = pysal.open('path/file.gal','r')
> 
> w = gal.read()
> 
> gal.close()

However, the best option is always that of importing the weight matrix from an external file.

To introduce this procedure, it is important to remark preliminarily that the weight matrices generated by Python can be divided in two main categories: (i) distance-based and (ii) contiguity-based. They will be discussed in turn in what follows.

As for the **distance-based** neighborhood, the W matrix generated with the distance band of a specific threshold parameter can be easily created as follows:

import libpysalpoints=[(1, 4), (3, 7), (4, 3), (8, 1), (5, 5), (10, 6)]w=libpysal.weights.DistanceBand(points,threshold=3.2,binary=True)

where the variable points is a list of tuples representing the coordinates of the points and the threshold 3.2 is the distance to calculate the neighborhoods. If the parameter binary is set to true, the W matrix generated will be binary, that is: ![$${w}_{ij}=1 if {d}_{ij}\le threshold$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq17.png) and ![$${w}_{ij}=0$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq18.png) otherwise. Conversely, if the parameter binary is set to false, distance weights will be computed according to the distance decay ![$${w}_{ij}={{d}_{ij}}^{\alpha }$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq19.png) where alpha, if not defined, is equal to −1.

An alternative procedure consists in creating a weights’ matrix based on k nearest neighbors. For example, the following code generates the W matrix with k = 2.

import libpysal

import numpy as np

points=[(1, 4), (3, 7), (4, 3), (8, 1), (5, 5), (10, 6)]

kd = libpysal.cg.KDTree(np.array(points))

wknn = libpysal.weights.KNN(kd, k=2)

As for the **contiguity-based** neighborhood, as we have seen already when discussing the R commands in Section [2.3](#487667_2_En_2_Chapter.xhtml_Sec3), the necessary information is usually obtained downloading a shape file (.shp) describing the boundary system of the study area. In this case it is possible to compute the contiguity-based weights with either the queen or rook criteria using the following sequence of commands:

from libpysal.weights import Queen, Rookw_queen = Queen.from_shapefile('path/file.shp')w_rook = Rook.from_shapefile('path/file.shp')

A similar approach can be adopted by using a *GeoDataFrame df* from the *geopandas* library. In this case this is the sequence of commands to be used:

import geopandas as gpdfrom libpysal.weights import Queen, Rookw_queen = Queen.from_dataframe(df)w_rook = Rook.from_dataframe(df)

### 2.5.2 Calculating Moran’s I Spatial Correlation

In order to calculate the I-Moran test on the regression residuals of a model previously estimated (call it *model*), we can straightforwardly use the following command:

spreg.MoranRes(model, w, z=True)

which uses the weights’ matrix contained in the object w. When the z parameter is set to True, the function returns additional attributes like the expected value, the variance and the standardized value of the Moran's I. It's important to note that, due to the computational demands associated with calculating the variance using simulations, the default setting for this parameter is False.

### 2.5.3 Some Useful PySAL Databases

The package libpysal contains some datasets that are very useful for additional practice. It is possible to find also the datasets contained in the R package spdep which will be considered in the rest of this book for examples and practical exercises. The following codes print the list of all the dataset available in PySAL:

import libpysallibpysal.examples.available()Key terms and concepts introduced

*   Spatial Autocorrelation

*   Neighborhood

*   Neighborhood criteria: rook’s case and queen’s case definition

*   Neighborhood criteria: maximum distance criterion

*   Neighborhood criteria: nearest neighbor criterion

*   Weight (or connectivity) matrix

*   Standardized weight matrix

*   Spatial lag

*   Moran’s I test of spatial autocorrelation among regression residuals

*   Moments of Moran’s I test under randomization and under the hypothesis of normality.

Questions

1.  1.

    What is the reason why the Durbin-Watson test (available in all the econometric software and used to test the hypothesis of no residual autocorrelation) cannot be employed in the case of regressions estimated on spatial data?

2.  2.

    What is the meaning of *spatially lagged variable*?

3.  3.

    What is the meaning of *row-standardization* of a weight matrix? In which case is this operation beneficial?

4.  4.

    What is the aim of considering a corrected version of Moran’s *I* test statistics? In what does it differs from the original definition?

5.  5.

    What is the meaning of the *randomization* hypothesis used in deriving the sampling distribution of the *I-*Moran test statistics*?*

6.  6.

    Prove that the condition ![$$w_{ij} = \left\{ {\begin{array}{*{20}c} {1{\text{ if }}j \in N(i)} \\ {0{\text{ otherwise}}} \\ \end{array} } \right.$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq20.png) implies ![$$I = \overline{I}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq21.png).

7.  7.

    In Question 5 of Chapter [1](#487667_2_En_1_Chapter.xhtml) we introduced the Durbin-Watson test statistics ![$$d = {{\sum\nolimits_{t = 2}^{T} {\left[ {e_{t} - e_{t - 1} } \right]^{2} } } \mathord{\left/ {\vphantom {{\sum\nolimits_{t = 2}^{T} {\left[ {e_{t} - e_{t - 1} } \right]^{2} } } {\sum\nolimits_{t = 1}^{T} {e_{t}^{2} } }}} \right. \kern-0pt} {\sum\nolimits_{t = 1}^{T} {e_{t}^{2} } }}$$](images/487667_2_En_2_Chapter/487667_2_En_2_Chapter_TeX_IEq22.png) *t* = *1,…, T*. Re-write the statistics in matrix notation making use of an appropriate *W* matrix which properly describes the proximity between temporal units.

Exercises

**Exercise 2.1**. The Nomenclature of Units for Territorial Statistics (NUTS) is a geocoded standard for referencing the subdivision of European Union countries for statistical purposes. For each of the Member States, a hierarchy of three NUTS levels is established by Eurostat, level NUTS1 corresponding to the country subdivision. The following figure reports the boundaries of the 8 Romanian NUTS2 regions. On the basis of this map derive the corresponding *W* matrix and its row-standardized version. Calculate the percentage of non-zero entries of the *W* matrix (“*sparsity*”).

![](images/487667_2_En_2_Chapter/487667_2_En_2_Figf_HTML.png)

A map of Romania with the boundaries of eight regions marked. The regions are labeled R O 11, R O 12, R O 21, R O 22, R O 31, R O 32, R O 41, and R O 42.

Map of the boundaries of the 8 regions of Romania at the NUTS2 European level (*Source* [http://​epp.​eurostat.​ec.​europa.​eu/​cache/​GISCO/​yearbook2007/​NUTS2.​pdf](http://epp.eurostat.ec.europa.eu/cache/GISCO/yearbook2007/NUTS2.pdf))

**Exercise 2.2** Given the weight matrix derived in Exercise 2.1 and the data reported in the following table, compute the spatially lagged variable of infant mortality rate.

| Regions | Infant mortality rates (2011) |
| --- | --- |
| RO11—Nord-Vest | 8,7 |
| RO12—Centru | 10,1 |
| RO21—Nord-Est | 10,1 |
| RO22—Sud-Est | 11,3 |
| RO31—Sud—Muntenia | 10,3 |
| RO32—Bucuresti—Ilfov | 5,7 |
| RO41—Sud-Vest Oltenia | 9,3 |
| RO42—Vest | 8,9 |

*Source* [http://​epp.​eurostat.​ec.​europa.​eu/​portal/​page/​portal/​region_​cities/​regional_​statistics/​data/​database](http://epp.eurostat.ec.europa.eu/portal/page/portal/region_cities/regional_statistics/data/database)

**Exercise 2.3** a. Using the procedure illustrated in Sect. [2.3.1](#487667_2_En_2_Chapter.xhtml_Sec4) generate a (rook’s case based) weight matrix for the following regular square lattice grid of dimension 5-by-5 (*n* = *25*).

| 1 | 2 | 3 | 4 | 5 |
| 6 | 7 | 8 | 9 | 10 |
| 11 | 12 | 13 | 14 | 15 |
| 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 |

1.  a.

    Given the data arranged on the previously generated grid, now calculate the spatially lagged variable *L(X)* of the following variable *X*.

| 27 | 16 | −1 | 23 | 19 |
| 36 | 21 | 32 | 33 | 26 |
| 28 | 25 | 3 | 23 | 35 |
| 14 | 12 | 16 | 14 | 12 |
| 4 | 15 | 29 | 31 | −1 |

**Exercise 2.4** Given the 12 UK regions reported in Exercise 1.1, by using the procedure illustrated in Sect. [2.3](#487667_2_En_2_Chapter.xhtml_Sec3), create the *.GAL file and derive the weight matrix. Consider Northern Ireland adjacent to Scotland and Wales.

**Exercise 2.5** Given the data reported in Exercise 1.1 and using the results of Exercise 2.4, compute the spatially lagged values of the variable *GVA* (Gross Value Added) for the 12 UK regions.

**Exercise 2.6** On the basis of the results obtained in Exercise 2.5, draw a scatter diagram with the variable *GVA* on the horizontal axis and the lagged variable *L(GVA)* on the vertical axis. This graph represents the exploratory tool termed in the literature “*Moran scatterplot*” (Anselin, [1995](#487667_2_En_2_Chapter.xhtml_CR1)). What kind of insight can you get from it?

**Exercise 2.7** Given results of Exercise 2.4 re-estimate model 1 of Exercise 1.1 [GVA = f(labor productivity; business birth rate)] and test for the presence of spatial autocorrelation among the residuals. Can we accept the hypothesis of residuals spatial uncorrelation?

**Exercise 2.8** Using the procedure illustrated in Sect. [2.3.2](#487667_2_En_2_Chapter.xhtml_Sec5) generate a weight matrix for the 20 Italian regions and replicate Examples [2.3](#487667_2_En_2_Chapter.xhtml_FPar3) and [2.4](#487667_2_En_2_Chapter.xhtml_FPar4).

**Exercise 2.9** Visit the website [http://​gis.​cancer.​gov/​tools/​seerstat_​bridge/​fips_​vars/​#statefips](http://gis.cancer.gov/tools/seerstat_bridge/fips_vars/%2523statefips) and download the shapefiles related to the 51 US states. Then, by using the procedure illustrated in Sect. [2.3.3](#487667_2_En_2_Chapter.xhtml_Sec6), generate the weight matrix and plot the map of the boundaries of the 51 states.

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2024G. ArbiaA Primer for Spatial EconometricsPalgrave Texts in Econometrics[https://doi.org/10.1007/978-3-031-57182-4_3](https://doi.org/10.1007/978-3-031-57182-4_3)

# 3. Spatial Linear Regression Models

Giuseppe Arbia^([1](#487667_2_En_3_Chapter.xhtml_Aff5) [ ](#487667_2_En_3_Chapter.xhtml_ContactOfAuthor2))(1)Catholic University of the Sacred Heart, Rome, ItalyGiuseppe ArbiaEmail: [giuseppe.arbia@unicatt.it](mailto:giuseppe.arbia@unicatt.it)

## 3.1 Generalities

This chapter discusses different specifications of linear spatial econometrics models that can be considered once the hypothesis of no spatial autocorrelation in the disturbances is violated. A general form to take into account the violation of the ideal conditions for the applicability of OLS is given by the following set of equations:![$$ y = \lambda Wy + X\beta_{(1)} + WX\beta_{(2)} + u\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ1.png)(3.1)![$$ u = \rho Wu + \varepsilon \;\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ2.png)(3.2)with *X* a matrix of non-stochastic regressors, *W* a weight matrix exogenously given, ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq1.png) and ![$$\beta_{(1)}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq2.png), ![$$\beta_{(2)}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq3.png), ![$$\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq4.png) and ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq5.png) parameters to be estimated. The restrictions on the parameters ![$$\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq6.png) and ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq7.png) hold if *W* is row-standardized.

The first equation considers the spatially lagged variable of the dependent variable *y* as one of the regressors and may also contain spatially lagged variables of some or all of the exogenous variables (the term *WX*). The second equation considers a spatial model for the stochastic disturbances. In principle there is no need that the three weight matrices in Eqs. ([3.1](#487667_2_En_3_Chapter.xhtml_Equ1)) and ([3.2](#487667_2_En_3_Chapter.xhtml_Equ2)) are the same, although in practical cases it is difficult to justify a different choice.

Equation ([3.1](#487667_2_En_3_Chapter.xhtml_Equ1)) can also be written as:![$$ y = \lambda Wy + Z\beta + u\;\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ3.png)(3.3)having defined the matrix of all regressors, current and spatially lagged, as ![$$Z = \left[ {X,WX} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq8.png) and the vector of regression parameters as ![$$\beta = \left[ {\beta_{(1)} ,\beta_{(2)} } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq9.png).This model was termed SARAR (1,1) (acronym for Spatial AutoRegressive with additional AutoRegressive error structure) by Kelejian and Prucha ([1997](#487667_2_En_3_Chapter.xhtml_CR8), [1998](#487667_2_En_3_Chapter.xhtml_CR9)) and encompasses several spatial econometrics models. In particular we have six remarkable cases:

1.  (i)

    ![$$\beta = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq10.png) and either ![$$\lambda = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq11.png) or ![$$\rho =$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq12.png) 0, known as the pure spatial autoregressive model

2.  (ii)

    ![$$\lambda = \rho = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq13.png), known as the Spatial Lag of X model (SLX)

3.  (iii)

    ![$$\lambda = 0,\rho \ne 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq14.png), known as Spatial Lag Model (SLM)

4.  (iv)

    ![$$\lambda = 0,\rho \ne 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq15.png), with additional lagged independent variables, known as Spatial Durbin Model (SDM)

5.  (v)

    ![$$\lambda \ne 0,\rho = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq16.png), known as Spatial Error Model (SEM)

6.  (vi)

    ![$$\lambda \ne 0,\rho \ne 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq17.png), the complete model (SARAR)

We will review these six cases in the following sections. Before doing this, however, let us consider a general condition on the model’s parameters.

First of all, notice that Eq. ([3.1](#487667_2_En_3_Chapter.xhtml_Equ1)) can also be written as:![$$ \begin{gathered} (I - \lambda W)y = X\beta_{(1)} + WX\beta_{(2)} + u\, \\ y = (I - \lambda W)^{ - 1} \left[ {X\beta_{(1)} + WX\beta_{(2)} + u} \right] \\ \end{gathered} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ4.png)(3.4)and Eq. ([3.2](#487667_2_En_3_Chapter.xhtml_Equ2)) as:![$$ u = (I - \rho W)^{ - 1} \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ5.png)(3.5)provided that the two inverse matrices exist. Using Gerschgorin ([1931](#487667_2_En_3_Chapter.xhtml_CR7)) theorem Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) proved that, when the W matrix is row-standardized, both inverse matrices exist if ![$$ \, \left| \rho \right| &lt; 1$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq18.png) and ![$$\left| \lambda \right| &lt; 1$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq19.png), hence the parameters’ restriction reported in Eqs. ([3.1](#487667_2_En_3_Chapter.xhtml_Equ1)) and ([3.2](#487667_2_En_3_Chapter.xhtml_Equ2)).

## 3.2 Pure Spatial Autoregression

When ![$$\beta = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq20.png) and either ![$$\lambda = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq21.png) *or* ![$$\rho =$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq22.png) 0, and further assuming ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq23.png) and W non-stochastic, then the model reduces to a simple spatial autoregression that can be estimated via the ML procedure (Whittle, [1954](#487667_2_En_3_Chapter.xhtml_CR19)).

In this case we have![$$ y = \lambda Wy + \varepsilon \,\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ6.png)(3.6)when ρ = 0 or![$$ y = \rho Wy + \varepsilon \,\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ7.png)(3.7)when λ = 0 since, in this instance, ![$$y = u$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq24.png). In this case we can derive the likelihood in the following way. First of all from Eq. ([3.6](#487667_2_En_3_Chapter.xhtml_Equ6)) (or ([3.7](#487667_2_En_3_Chapter.xhtml_Equ7))) we have that:![$$ (I - \rho W)y = \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equa.png)hence![$$ y = (I - \rho W)^{ - 1} \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equb.png)so that![$$ E(y) = 0 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ8.png)(3.8)and![$$ E(yy^{T} ) = \sigma_{\varepsilon }^{2} (I - \rho W)^{ - 1} (I - \rho W^{T} )^{ - 1} = \sigma_{\varepsilon }^{2} \Omega $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ9.png)(3.9)Having assumed normality of the innovations, the likelihood function can be therefore expressed as:![$$ L(\rho ,\sigma_{\varepsilon }^{2} ) = {{const}}\sigma_{\varepsilon }^{2} \left| \Omega \right|^{{ - \frac{1}{2}}} \exp \left\{ { - \frac{1}{{2\sigma_{\varepsilon }^{2} }}y^{T} \Omega^{ - 1} y} \right\} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ10.png)(3.10)Substituting the explicit expression for the matrix ![$$\Omega$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq25.png) reported in Eq. ([3.9](#487667_2_En_3_Chapter.xhtml_Equ9)), we can write:![$$\begin{aligned} L(\rho ,\sigma _{\varepsilon }^{2} ) &amp; = const\left( {\sigma _{\varepsilon }^{2} } \right)^{{ - \frac{n}{2}}} \left| {(I - \rho W)^{{ - 1}} (I - \rho W)^{{ - T}} } \right|^{{ - \frac{1}{2}}} \\ &amp; \quad \exp \left\{ { - \frac{1}{{2\sigma _{\varepsilon }^{2} }}y^{T} \left[ {(I - \rho W)^{{ - 1}} (I - \rho W)^{{ - T}} } \right]^{{ - 1}} y} \right\} \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ11.png)(3.11)and, finally, the log-likelihood can be expressed as![$$\begin{aligned} l(\rho ,\sigma _{\varepsilon }^{2} ) &amp; = {\text{const}} - \frac{n}{2}\ln (\sigma _{\varepsilon }^{2} ) - \frac{1}{2}\ln \left| {(I - \rho W)^{{ - 1}} (I - \rho W)^{{ - T}} } \right| \\ &amp; \quad \quad - \frac{1}{{2\sigma _{\varepsilon }^{2} }}y^{T} \left[ {(I - \rho W)^{{ - 1}} (I - \rho W)^{{ - T}} } \right]^{{ - 1}} y \\ \end{aligned}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ12.png)(3.12)

This expression is non-linear in the parameters and requires a numerical maximization.

Example 3.1: Spatial autoregression of price index in the 20 Italian regions*Let us consider again the example of the 20 Italian regions reported on the map in Fig. *[*2.3*](#487667_2_En_2_Chapter.xhtml)*, and consider the spatial distribution of the variation of* *the price index* *reported in Example 2.4\. Here we wish to estimate a purely spatial autoregressive model with a constant term,* ![$$y = \beta_{0} + \lambda Wy + \varepsilon \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq26.png)*(with y* = *variation of the price index) to test if the variation of* *the price index* *in one region affects the variations in the neighboring regions through a mechanism of inflation contagion. As a neighborhood criterion we considered the maximum threshold distance criterion in order to include the two islands that would be otherwise isolated employing a simple contiguity criterion. The results of the estimation of the spatial autoregressive model using the ML criterion (by numerical maximization of the log-likelihood) are reported below:*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq27.png) | *1.841545* | *0.037795* | *48.724* | *2.2e-16* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| ![$$\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq28.png) = −*0.56091* | *LR test* = *0.94661 (p-value* = *0.33058)* |
| *Log-likelihood* = *−2.065929* | *AIC* = *10.132* |

*The table reports* *the usual t-test* *for the intercept term and a likelihood* *ratio* *test* *for the spatial parameter* ![$$\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq29.png)*. The results show that only the constant term is significantly different from zero and thus there is no significant geographical transmission of the price variations at a regional level.*

## 3.3 The Spatial Lag of X Model (SLX)

When ![$$\lambda = \rho = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq30.png), if we further assume that ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq31.png), that both *X* and *W* are non-stochastic and that the matrix of all regressors ![$$Z = \left[ {X,WX} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq32.png) is full rank, then the model contains only possibly a spatial lag of some or all the dependent variables.

This model is called the spatial lag of X model (SLX) and is one of the simplest way of producing spatial spillovers (Vega & Elhorst, [2015](#487667_2_En_3_Chapter.xhtml_CR18)). Formally it can be expressed as follows:![$$ y = WX\gamma + X\beta + u{ } $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equc.png)

In this situation no particular estimation problem emerges and the model can be simply estimated using the *OLS* procedure.

Example 3.2 House prices in Baltimore*To illustrate the use of the SLX model, let us consider a set of data (prepared by Anselin and originally made available by Dubin, 1992) on* *the house price* *and a series of variables related to their value observed in 211 locations in Baltimore. The data can be downloaded from R using the command data(Baltimore) as illustrated in Sect*. [*2.3.5*](#487667_2_En_2_Chapter.xhtml). *The dataset also contains the X, Y coordinates of the houses. The map of their location is reported in the figure below.*![](images/487667_2_En_3_Chapter/487667_2_En_3_Figa_HTML.png)

A scatter plot of Baltimore $Y and Baltimore $X. It plots the data points, which are scattered throughout the graph.

*The dataset contains the following variables: Price of the house (PRICE), number of rooms (NROOM), number of bathrooms (NBATH), age of construction (AGE), square feet (SQFT) and other qualitative variables related to the presence or absence of important characteristics (like, e. g., fireplace, patio, air conditioning, garage and so on).**Let us start reporting the output of a simple OLS regression where* *the house price* *is only a function of the house age.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *55.08500* | *2.82833* | *19.48* | *2e-16**** |
| *AGE* | *−0.35802* | *0.07851* | *−4.56* | *8.7e-06 **** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

| *F-test = 20.8 (p-value = 8.7e-06 **** |   | *Adjusted R-squared: 0.08614* |
| *AIC = 1917.93* | *BIC = 1927.986* | *JB test = 371.32 (p-value = 2e-16***)* |
| *BP test = 0.0014415 (p-value 0.9697)* |

*The F-test is highly significant and leads to the acceptance of the model, and both parameters are also significant at the usual confidence level. Furthermore, the JB leads to the rejection of the normality assumption, while BP test is not significant leading to the acceptance of the hypothesis of homescedasticity. The table here below summarizes the calculation of the I-Moran test statistics for the hypothesis of spatial correlation of the residuals.*

***Moran’s I test***

|   | *Observed value* | *Expected value* | *Variance* | *z-test* | *p-value* |
| --- | --- | --- | --- | --- | --- |
| *Moran’s I* | *0.2173552910* | *−0.0059074021* | *0.0002345866* | *14.577* |  < *2.2e-16**** |

*showing a high level of spatial residual correlation that needs to be accounted for.*

*Let us now consider a SLX model as an alternative in order to account for* *the spillover* *of the variable AGE. This effect quantifies the spatially smoothing variation of the year of construction of the houses which is typical of most towns. We obtain the following output:*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *80.00352* | *5.70982* | *14.012* | *2e-16**** |
| *AGE* | *−0.11324* | *0.08941* | *−1.267* | *0.207* |
| *W(AGE)* | *−1.04317* | *0.21102* | *−4.943* | *1.58e-06 **** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

| *F-test = 23.78 (p-value = 4.995e-10***)* |   | *Adjusted R-squared: 0.1783* |
| *AIC = 1896.492* | *BIC = 1909.899* | *JB test = 525.08 (p-value = 2e-16***)* |
| *BP test = 0.67444 (p-value 0.7138)* |   |   |

***Moran’s I test***

|   | *Observed value* | *Expected value* | *Variance* | *z-test* | *p-value* |
| --- | --- | --- | --- | --- | --- |
| *Moran’s I* | *0.1976352327* | *0.0079241214* | *0.0002257469* | *13.681* |  < *2.2e-16**** |

*The SLX model is to be preferred to the simple OLS model due to the better fit (AIC and BIC criterion and Adjusted R-squared) and to the lower (even if still very high!) residual spatial correlation. Notice that* *the spillover* *effect, as measured by the lagged value of AGE (W(AGE)), is highly significant, while the value of AGE is now no more significant. This attests that the mean age of the buildings in the surroundings areas where the house is located as an effect which is even more relevant than the age in the area itself.*

## 3.4 The Spatial Error Model (SEM)

### 3.4.1 Introduction

When ![$$\lambda = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq33.png) and ![$$\rho \ne 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq34.png) the model becomes:![$$ y = Z\beta + u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ13.png)(3.13)![$$ u = \rho Wu + \varepsilon \,\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ14.png)(3.14)with the regressors *Z* and the weights *W* non-stochastic. This model is referred to in the literature as the Spatial Error model (SEM) (Anselin, [1988](#487667_2_En_3_Chapter.xhtml_CR1); Arbia, [2006](#487667_2_En_3_Chapter.xhtml_CR3); LeSage & Pace, [2009](#487667_2_En_3_Chapter.xhtml_CR15)). If ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq35.png) then we have that ![$$u = (I - \rho W)^{ - 1} \varepsilon$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq36.png) as in Eq. ([3.5](#487667_2_En_3_Chapter.xhtml_Equ5)) so that we can write:![$$ \begin{gathered} E(u) = 0 \\ E(uu^{T} ) = \sigma_{\varepsilon }^{2} (I - \rho W)^{ - 1} (I - \rho W^{T} )^{ - 1} = \sigma_{\varepsilon }^{2} \Omega \\ \end{gathered} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ15.png)(3.15)a formulation that considers both heteroscedastic and autocorrelated error terms. In these circumstances the *GLS* procedure could be applied only if the value of the parameter ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq37.png) is known a priori, a circumstance which happens only very rarely in empirical cases. Notice that from Eq. ([3.14](#487667_2_En_3_Chapter.xhtml_Equ14)) we have![$$ (I - \rho W)u = \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equd.png)and model ([3.13](#487667_2_En_3_Chapter.xhtml_Equ13)) ([3.14](#487667_2_En_3_Chapter.xhtml_Equ14)) could thus also be written as:![$$ \begin{gathered} (I - \rho W)y = (I - \rho W)Z\beta + (I - \rho W)u \, \\ y = \rho Wy + Z\beta - WZ\rho \beta + \varepsilon \\ \end{gathered} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Eque.png)![$$ y = \rho Wy + Z\beta - WZ\gamma + \varepsilon \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ16.png)(3.16)with γ = ρβ and one may think to estimate directly model ([3.16](#487667_2_En_3_Chapter.xhtml_Equ16)). However two problems emerge. First of all, Eq. ([3.16](#487667_2_En_3_Chapter.xhtml_Equ16)) is overparametrized due to the restriction γ = ρβ. Second the term *Wy* is correlated with the error term thus producing endogeneity. To convince ourselves of this let us consider that, from Eq. ([3.16](#487667_2_En_3_Chapter.xhtml_Equ16)):![$$ \left( {I - \lambda W} \right)y = Z\beta - WZ\gamma + \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equf.png)and so![$$ y = \left( {I - \lambda W} \right)^{ - 1} \left( {Z\beta - WZ\gamma } \right) + \left( {I - \lambda W} \right)^{ - 1} \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ17.png)(3.17)so that the covariance between the lagged variable *Wy* and the error term can be expressed as:![$$\begin{aligned} E\left[ {\left( {Wy} \right)\varepsilon ^{T} } \right] &amp; = E\left[ {W\left( {I - \lambda W} \right)^{{ - 1}} \left( {Z\beta - WZ\gamma } \right) + W\left( {I - \lambda W} \right)^{{ - 1}} \varepsilon } \right]\varepsilon ^{T} \\ &amp; = W\left( {I - \lambda W} \right)^{{ - 1}} \left( {Z\beta - WZ\gamma } \right)E\left( {\varepsilon ^{T} } \right) \\ &amp; \quad \quad + W\left( {I - \lambda W} \right)^{{ - 1}} E\left[ {\varepsilon \varepsilon ^{T} } \right] \\ &amp; = \sigma _{\varepsilon }^{2} W\left( {I - \lambda W} \right)^{{ - 1}} I \ne 0 \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ18.png)(3.18)

So the error is endogenous, that is correlated with the spatially lagged variable *Wy*. As a consequence of the endogeneity of the errors, the *OLS* procedure loses its optimal properties.

In principle an instrumental variable procedure could have been adopted to accommodate endogeneity. However Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) proved that such a procedure is not consistent due to the fact that it is not possible to identify instruments for *Wy* which are linearly independent of the other two regressors *Z* and *WZ*.

As a consequence, unless the parameter ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq38.png) is known, there are two viable estimation alternatives:

1.  (i)

    Maximum Likelihood (*ML*), and

2.  (ii)

    Feasible GLS (*FGLS*)

These two procedures will be discussed in the next two subsections.

### 3.4.2 Maximum Likelihood Estimator

From Eq. ([3.13](#487667_2_En_3_Chapter.xhtml_Equ13)) we derive![$$ u = y - Z\beta $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ19.png)(3.19)and, since *u* is normally distributed with a variance–covariance matrix given by Eq. ([3.15](#487667_2_En_3_Chapter.xhtml_Equ15)), we can easily obtain the likelihood function given by:![$$ L(\rho ,\sigma_{\varepsilon }^{2} ,\beta ) = {{const}}\sigma_{\varepsilon }^{2} \left| \Omega \right|^{{ - \frac{1}{2}}} \exp \left\{ { - \frac{1}{{2\sigma_{\varepsilon }^{2} }}u^{T} \Omega^{ - 1} u} \right\} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ20.png)(3.20)Substituting the expression ([3.19](#487667_2_En_3_Chapter.xhtml_Equ19)) in this last equation we obtain:![$$ L(\rho ,\sigma_{\varepsilon }^{2} ,\beta ) = {{const}}\sigma_{\varepsilon }^{2} \left| \Omega \right|^{{ - \frac{1}{2}}} \exp \left\{ { - \frac{1}{{2\sigma_{\varepsilon }^{2} }}\left( {y - Z\beta } \right)^{T} \Omega^{ - 1} (y - Z\beta )} \right\} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ21.png)(3.21)and, by substituting the explicit expression for the matrix ![$$\Omega$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq39.png) reported in Eq. ([3.15](#487667_2_En_3_Chapter.xhtml_Equ15)), we can write:![$$ \begin{aligned} L(\rho ,\sigma_{\varepsilon }^{2} ,\beta ) &amp; = {{const}}\left( {\sigma_{\varepsilon }^{2} } \right)^{{ - \frac{n}{2}}} \left| {(I - \rho W)^{ - 1} (I - \rho W)^{ - T} } \right|^{{ - \frac{1}{2}}} \\ &amp; \quad \exp \left\{ { - \frac{1}{2}(y - Z\beta )^{T} \left[ {(I - \rho W)^{ - 1} (I - \rho W)^{ - T} } \right]^{ - 1} (y - Z\beta )} \right\} \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ22.png)(3.22)Finally, the log-likelihood can be expressed as![$$ \begin{aligned} l(\rho ,\sigma_{\varepsilon }^{2} ,\beta ) &amp; = \,{{const}} - \frac{n}{2}\ln (\sigma_{\varepsilon }^{2} ) - \frac{1}{2}\ln \left| {(I - \rho W)^{ - 1} (I - \rho W)^{ - T} } \right| \\ &amp; - \frac{1}{2}(y - Z\beta )^{T} \left[ {(I - \rho W)^{ - 1} (I - \rho W)^{ - T} } \right]^{ - 1} (y - Z\beta ) \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ23.png)(3.23)This expression corresponds to deriving the likelihood function of the regression model![$$ y^{*} = Z^{*T} \beta + \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equg.png)with ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq40.png), for the transformed variables:![$$ \begin{gathered} y^{*} (\rho ) = y - \rho Wy \hfill \\ Z^{*} (\rho ) = Z - \rho WZ \hfill \\ \end{gathered} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equh.png)

Lee ([2004](#487667_2_En_3_Chapter.xhtml_CR14)) proves formally the conditions that ensure that the *ML* estimators are consistent and asymptotically normal in model ([3.13](#487667_2_En_3_Chapter.xhtml_Equ13)) and ([3.14](#487667_2_En_3_Chapter.xhtml_Equ14)).

Equation ([3.23](#487667_2_En_3_Chapter.xhtml_Equ23)) cannot be maximized analytically due to the high degree of non-linearity. It can, however, be maximized numerically in order to produce estimates of the parameters. We must, however, remark that the computational procedures employed in the available software are all approximated in that they are based on a pseudo-likelihood.

A problem in maximizing the log-likelihood is represented by the term ![$$\ln \left| {I - \rho W} \right|$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq41.png) in that the determinant has to be evaluated repeatedly for each value of the parameter ρ in a numerical search. If *n* is very large this operation could be demanding. A way out, suggested in the literature, consists in exploiting the so-called *Ord’s decomposition* (Ord, 1975):![$$ \ln \left| {I - \rho W} \right| = \ln \left[ {\prod\limits_{i = 1}^{n} {(1 - \rho \varphi_{i} )} } \right] $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ24.png)(3.24)where ![$$\phi$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq42.png) [i] represents the *i-*th eigenvector of the weight matrix *W*. This decomposition simplifies enormously the computation, but, if *n* is very large, it does not eliminate completely the accuracy problems because the spectral decomposition is also approximated in very large matrices as remarked by Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)). We will go back to these computational issues in more detail in Chapter [5](#487667_2_En_5_Chapter.xhtml). To tackle the problem of evaluating a log-determinant in very large samples Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) suggested an alternative estimation strategy which will be presented in the next section.

If ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq43.png) is known, then the *ML* estimators coincide with the *GLS* estimators presented in Sect. [1.​2](#487667_2_En_1_Chapter.xhtml) obtained by substituting the explicit expression ([3.15](#487667_2_En_3_Chapter.xhtml_Equ15)) of the variance–covariance matrix in Eq. ([1.​47](#487667_2_En_1_Chapter.xhtml)).

### 3.4.3 Feasible GLS

Let’s go back to model ([3.13](#487667_2_En_3_Chapter.xhtml_Equ25)) ([3.14](#487667_2_En_3_Chapter.xhtml_Equ26)) reported here for simplicity![$$ y = Z\beta + u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ25.png)(3.13)![$$ u = \rho Wu + \varepsilon \,\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ26.png)(3.14)

A feasible GLS procedure (FGLS) can be obtained along the following steps (Kelejian & Prucha, [1998](#487667_2_En_3_Chapter.xhtml_CR9)):

Step 1: first of all obtain a consistent estimate of ![$$\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq44.png), say ![$$\tilde{\beta }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq45.png)

Step 2: use this estimate to obtain an estimate of ![$$u$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq46.png), say ![$$\hat{u}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq47.png)

Step 3: use ![$$\hat{u}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq48.png) to estimate ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq49.png) in Eq. ([3.14](#487667_2_En_3_Chapter.xhtml_Equ26)), say ![$$\hat{\rho }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq50.png)

Step 4: use ![$$\hat{\rho }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq51.png) to transform model ([3.13](#487667_2_En_3_Chapter.xhtml_Equ25)) as![$$ (I - \hat{\rho }W)y = (I - \hat{\rho }W)Z\beta + \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equi.png)

Step 5: finally, since the transformed model now contains stochastic disturbances that satisfy the requisites, estimate ![$$\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq52.png) via OLS on the transformed data corresponding to the GLS procedure.

These steps will be now discussed in detail.

Step 1: As an estimator of ![$$\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq53.png) consider the *OLS* estimator of Eq. ([3.13](#487667_2_En_3_Chapter.xhtml_Equ25)):![$$ \tilde{\beta } = \left( {Z^{T} Z} \right)^{ - 1} Z^{T} y $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ27.png)(3.25)

Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) proved that this estimator is consistent.

Step 2: From Eq. ([3.13](#487667_2_En_3_Chapter.xhtml_Equ25)) we derive an estimate of the residuals:![$$ \hat{u} = y - Z\tilde{\beta } $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ28.png)(3.26)Step 3: To obtain a consistent estimator of the parameter ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq54.png), Keleijan and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) suggested a GMM procedure introducing the following additional assumptions:

1.  (i)

    ![$$E(\varepsilon^{4} ) &lt; \infty$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq55.png)

2.  (ii)

    both matrix *W* and ![$$(I - \rho W)^{ - 1}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq56.png) are “absolutely summable” in the sense that ![$$\sum\limits_{i = 1}^{n} {w_{ij} &lt; c}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq57.png) and ![$$\sum\limits_{j = 1}^{n} {w_{ij} &lt; c}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq58.png), with c a constant not depending on *n*, and similarly for ![$$(I - \rho W)^{ - 1}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq59.png).

3.  (iii)

    ![$$Q_{z}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq60.png), ![$$Q_{1}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq61.png) and ![$$Q_{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq62.png) are non-singular matrices with ![$$Q_{z} = \lim_{n \to \infty } Z^{T} Z$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq63.png); ![$$Q_{1} = \lim_{n \to \infty } Z^{T} \Omega Z$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq64.png) and ![$$Q_{2} = \lim_{n \to \infty } Z^{T} \Omega^{ - 1} Z$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq65.png)

Assuming the previous conditions, let us write model (3.13) (3.14) in terms of scalar quantities. We have:![$$ y_{i} = Z_{i} \beta + u_{i} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equj.png)and![$$ u_{i} = \rho \sum\limits_{i = 1}^{n} {w_{ij} } u_{j} + \varepsilon_{i} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ29.png)(3.27)Let us now define![$$ \overline{u}_{i} = \sum\limits_{i = 1}^{n} {w_{ij} } u_{j} ;\;\overline{\overline{u}}_{i} = \sum\limits_{i = 1}^{n} {w_{ij} } \overline{u}_{j} \;{{and}}\;\overline{\varepsilon }_{i} = \sum\limits_{i = 1}^{n} {w_{ij} } \varepsilon_{j} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ30.png)(3.28)Hence, from Eq. ([3.27](#487667_2_En_3_Chapter.xhtml_Equ29)), we have:![$$ u_{i} - \rho \overline{u}_{i} = u_{i} - \rho \sum\limits_{i = 1}^{n} {w_{ij} } u_{j} = \varepsilon_{i} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ31.png)(3.29)![$$ \overline{u}_{i} - \rho \overline{\overline{u}}_{i} = \overline{\varepsilon }_{i} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ32.png)(3.30)Three moments conditions are derived in the following way. Squaring and averaging Eq. ([3.29](#487667_2_En_3_Chapter.xhtml_Equ31)) and ([3.30](#487667_2_En_3_Chapter.xhtml_Equ32)) we have:![$$ \frac{1}{n}\sum\limits_{i = 1}^{n} {\left( {u_{i} - \rho \overline{u}_{i} } \right)^{2} } = \frac{1}{n}\sum\limits_{i = 1}^{n} {\varepsilon_{{_{i} }}^{2} } = E\left( {\varepsilon_{{_{i} }}^{2} } \right) $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ33.png)(3.31)![$$ \frac{1}{n}\sum\limits_{i = 1}^{n} {\left( {\overline{u}_{i} - \rho \overline{\overline{u}}_{i} } \right)^{2} } = \sum\limits_{i = 1}^{n} {\frac{1}{n}\overline{\varepsilon }_{{_{i} }}^{2} } = E\left( {\overline{\varepsilon }_{{_{i} }}^{2} } \right) $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ34.png)(3.32)Furthermore, multiplying Eq. ([3.29](#487667_2_En_3_Chapter.xhtml_Equ31)) by Eq. ([3.30](#487667_2_En_3_Chapter.xhtml_Equ32)) we derive a third moment condition:![$$ \frac{1}{n}\sum\limits_{i = 1}^{n} {\left( {u_{i} - \rho \overline{u}_{i} } \right)\left( {\overline{u}_{i} - \rho \overline{\overline{u}}_{i} } \right)} = E\left( {\varepsilon_{i}^{{}} \overline{\varepsilon }_{{_{i} }}^{{}} } \right) $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ35.png)(3.33)Notice that:![$$ E\left( {\varepsilon_{{_{i} }}^{2} } \right) = \sigma_{\varepsilon }^{2} ;\,E\left( {\overline{\varepsilon }_{{_{i} }}^{2} } \right) = \sigma_{\varepsilon }^{2} tr\frac{{W^{T} W}}{n}\,E\left( {\varepsilon_{i}^{{}} \overline{\varepsilon }_{{_{i} }}^{{}} } \right) = 0 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ36.png)(3.34)as demonstrated by Kelejian and Prucha ([1999](#487667_2_En_3_Chapter.xhtml_CR9)). Furthermore substituting in Eqs. ([3.31](#487667_2_En_3_Chapter.xhtml_Equ33)), ([3.32](#487667_2_En_3_Chapter.xhtml_Equ34)) and ([3.33](#487667_2_En_3_Chapter.xhtml_Equ35)) the empirical counter-part of *u,* say ![$$\hat{u}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq66.png) [which was derived in Eq. ([3.26](#487667_2_En_3_Chapter.xhtml_Equ28))] the three moment conditions, obtained by equating the theoretical moments to their empirical counter-parts, become:![$$ \left\{ {\begin{array}{*{20}c} {\frac{1}{n}\sum\limits_{i = 1}^{n} {\left( {\hat{u}_{i} - \rho \hat{\overline{u}}_{i} } \right)^{2} } = \sigma_{\varepsilon }^{2} } \\ {\frac{1}{n}\sum\limits_{i = 1}^{n} {\left( {\hat{\overline{u}}_{i} - \rho \hat{\overline{\overline{u}}}_{i} } \right)^{2} } = \sigma_{\varepsilon }^{2} tr\frac{{W^{T} W}}{n}} \\ {\frac{1}{n}\sum\limits_{i = 1}^{n} {\left( {\hat{u}_{i} - \rho \hat{\overline{u}}_{i} } \right)\left( {\hat{\overline{u}}_{i} - \rho \hat{\overline{\overline{u}}}_{i} } \right)} = 0} \\ \end{array} } \right. $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ37.png)(3.35)with an obvious notation, and, after simple algebraic manipulations:![$$ \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{u}_{{_{i} }}^{2} + \rho^{2} \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{{_{i} }}^{2} - } \frac{2}{n}\rho \sum\limits_{i = 1}^{n} {\hat{u}_{i} \hat{\overline{u}}_{i} } } = \sigma_{\varepsilon }^{2} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equk.png)![$$ \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i}^{2} + } \frac{1}{n}\rho^{2} \sum\limits_{i = 1}^{n} {\hat{\overline{\overline{u}}}_{{_{i} }}^{2} } - \frac{2}{n}\rho \sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i} \hat{\overline{\overline{u}}}_{i} } = \sigma_{\varepsilon }^{2} tr\frac{{W^{T} W}}{n} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ38.png)(3.36)![$$ \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{u}_{i} \hat{\overline{u}}_{i} } + \frac{{\rho^{2} }}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i} \hat{\overline{\overline{u}}}_{i} } - \rho \left( {\frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i}^{2} + } \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{u}_{i} \hat{\overline{\overline{u}}}_{i} } } \right) = 0 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equl.png)or:![$$ \rho^{2} \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{{_{i} }}^{2} - } \frac{2}{n}\rho \sum\limits_{i = 1}^{n} {\hat{u}_{i} \hat{\overline{u}}_{i} - \sigma_{\varepsilon }^{2} } = - \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{u}_{{_{i} }}^{2} } $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equm.png)![$$ \frac{1}{n}\rho^{2} \sum\limits_{i = 1}^{n} {\hat{\overline{\overline{u}}}_{{_{i} }}^{2} } - \frac{2}{n}\rho \sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i} \hat{\overline{\overline{u}}}_{i} } - \sigma_{\varepsilon }^{2} tr\frac{{W^{T} W}}{n} = - \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i}^{2} } $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ39.png)(3.37)![$$ \frac{{\rho^{2} }}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i} \hat{\overline{\overline{u}}}_{i} } - \rho \left( {\frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{\overline{u}}_{i}^{2} + } \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{u}_{i} \hat{\overline{\overline{u}}}_{i} } } \right) = - \frac{1}{n}\sum\limits_{i = 1}^{n} {\hat{u}_{i} \hat{\overline{u}}_{i} } $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equn.png)The three equations reported in ([3.37](#487667_2_En_3_Chapter.xhtml_Equ39)) can be written more compactly in matrix notation as:![$$ A_{1} \phi - A_{2} = 0 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ40.png)(3.38)having defined:![$$ A_{1} = \left[ {\begin{array}{*{20}c} {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum {\hat{\overline{u}}_{i}^{2} } } &amp; { - {\raise0.7ex\hbox{$2$} \!\mathord{\left/ {\vphantom {2 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum {\hat{u}_{i} \hat{\overline{u}}_{i} } } &amp; { - 1} \\ {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum {\hat{\overline{\overline{u}}}_{i}^{2} } } &amp; { - {\raise0.7ex\hbox{$2$} \!\mathord{\left/ {\vphantom {2 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum {\hat{\overline{u}}_{i} \hat{\overline{\overline{u}}}_{i} } } &amp; { - {\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}tr(W^{T} W)} \\ {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\sum {\hat{\overline{u}}_{i} \hat{\overline{\overline{u}}}_{i} } } &amp; { - {\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 n}}\right.\kern-0pt} \!\lower0.7ex\hbox{$n$}}\left( {\sum {\hat{\overline{u}}_{i}^{2} + } \sum {\hat{u}_{i} \hat{\overline{\overline{u}}}_{i} } } \right)} &amp; 0 \\ \end{array} } \right] $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ41.png)(3.39)![$$ A_{2}^{T} = \left[ { - \frac{1}{n}\sum {\hat{u}_{{_{i} }}^{2} } ; - \frac{1}{n}\sum {\hat{\overline{u}}_{{_{i} }}^{2} } - \frac{1}{n}\sum {\hat{u}_{i} \hat{\overline{u}}_{i} } } \right] $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ42.png)(3.40)and![$$ \phi^{T} = \left[ {\rho^{2} ,\rho ,\sigma_{\varepsilon }^{2} } \right] $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ43.png)(3.41)Thus a consistent estimator of the parameters’ vector can be obtained by solving Eq. ([3.38](#487667_2_En_3_Chapter.xhtml_Equ40)) with respect to ![$$\phi$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq67.png) obtaining:![$$ \phi = A_{{_{1} }}^{ - 1} A_{2} = \left( {\hat{\rho }^{2} ,\hat{\rho },\hat{\sigma }_{\varepsilon }^{2} } \right) $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ44.png)(3.42)Step 4: Use the estimator ![$$\hat{\rho }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq68.png), thus obtained, to estimate the elements of the correlation matrix ![$$\Omega$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq69.png) reported in Eq. ([3.15](#487667_2_En_3_Chapter.xhtml_Equ15)) as:![$$ \hat{\Omega } = \left( {I - \hat{\rho }W} \right)^{ - 1} \left( {I - \hat{\rho }W^{T} } \right)^{ - 1} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ45.png)(3.43)Step 5: Finally, estimate the regression parameter ![$$\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq70.png) via *GLS* by substituting the variance–covariance matrix derived in Eq. ([3.43](#487667_2_En_3_Chapter.xhtml_Equ45)) into expression ([1.​47](#487667_2_En_1_Chapter.xhtml)) thus obtaining:![$$ \hat{\beta }_{FGLS} = \left( {Z^{T} \hat{\Omega }^{ - 1} Z} \right)^{ - 1} Z^{T} \hat{\Omega }^{ - 1} y $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ46.png)(3.44)

This operation corresponds to applying the *GLS* method to the transformed data ![$$(I - \hat{\rho }W)y = (I - \hat{\rho }W)Z\beta + \varepsilon$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq71.png)

Example 3.2 The relationship between used cars price and taxes in 48 US States

*As an example of the Spatial Error model, let us consider the dataset related to the price of used cars by state in 1960 and of the tax and delivery charges for new cars by states in the period 1955–1959. This dataset is very popular in spatial econometrics and can be easily downloaded in the R environment using the procedure as illustrated in Sect. *[*2.3.5*](#487667_2_En_2_Chapter.xhtml)*.*

*The map of the 48 states considered is reported in the following figure (Alaska and Hawaii were discarded because they are isolated from the rest. The District of Columbia was also discarded for its exceptional features).*

![](images/487667_2_En_3_Chapter/487667_2_En_3_Figb_HTML.png)

A map of the United States with states numbered 0 to 49 marked. Alaska and Hawaii are separate.

*The following table reports the data.*

| n. | States | tax | price | n. | States | tax | price | n. | States | tax | price |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | *Washington* | 129 | 1461 | 17 | *Nebraska* | 159 | 1547 | 33 | *Maryland* | 135 | 1466 |
| 2 | *Maine* | 218 | 1601 | 18 | *Illinois* | 139 | 1510 | 34 | *Virginia* | 171 | 1468 |
| 3 | *Minnesota* | 176 | 1469 | 19 | *Georgia* | 96 | 1572 | 35 | *Missouri* | 164 | 1627 |
| 4 | *Michigan* | 252 | 1611 | 20 | *S. Carolina* | 133 | 1509 | 36 | *Indiana* | 161 | 1502 |
| 5 | *New Hampshire* | 186 | 1606 | 21 | *Mississippi* | 82 | 1586 | 37 | *Idaho* | 174 | 1555 |
| 6 | *Vermont* | 154 | 1491 | 22 | *Oklahoma* | 159 | 1460 | 38 | *Montana* | 153 | 1465 |
| 7 | *Wisconsin* | 92 | 1536 | 23 | *Arkansas* | 136 | 1468 | 39 | *W. Virginia* | 172 | 1601 |
| 8 | *New York* | 150 | 1517 | 24 | *Alabama* | 196 | 1631 | 40 | *Kansas* | 133 | 1463 |
| 9 | *Wyoming* | 149 | 1481 | 25 | *Texas* | 97 | 1584 | 41 | *Kentucky* | 178 | 1511 |
| 10 | *Massachusetts* | 168 | 1659 | 26 | *Louisiana* | 220 | 1636 | 42 | *N. Carolina* | 257 | 1647 |
| 11 | *Connecticut* | 138 | 1515 | 27 | *Florida* | 96 | 1539 | 43 | *Tennessee* | 112 | 1559 |
| 12 | *Rhode Island* | 52 | 1460 | 28 | *Utah* | 89 | 1520 | 45 | *N. Dakota* | 93 | 1495 |
| 13 | *Ohio* | 195 | 1592 | 29 | *Colorado* | 185 | 1626 | 46 | *Oregon* | 265 | 1592 |
| 14 | *Iowa* | 141 | 1574 | 30 | *Nevada* | 115 | 1544 | 47 | *S. Dakota* | 105 | 1470 |
| 15 | *New Jersey* | 144 | 1418 | 31 | *Delaware* | 122 | 1477 | 48 | *New Mexico* | 58 | 1473 |
| 16 | *Pennsylvania* | 165 | 1509 | 32 | *California* | 153 | 1609 | 49 | *Arizona* | 188 | 1655 |

*Let us start calculating, for the purpose of comparison, the OLS estimates of a simple regression model* ![$$y = \beta_{0} + \beta_{1} x + \varepsilon$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq72.png)*, where y* = *price in 1960 and x* = *tax and delivery charges in 1955–1959\. The results are reported here below together with the main test statistics.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq73.png) | *1435.7506* | *27.5796* | *52.058* | *2e-16**** |
| ![$$\beta_{1}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq74.png) | *0.6872* | *0.1754* | *3.918* | *0.000294**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *F-test = 3.918 (p-value = 0.000294***)* |
| *AIC = 528.3317* | *BIC = 533.945* | *JB test = 1.8906 (p-value = 0.3886)* |
| *BP test = 0.0013 (p-value = 0.971)* |

*The F-test is highly significant and leads to the acceptance of the model. Furthermore, both parameters are significant at the usual confidence level. Both the JB and the BP tests are not significant thus leading to the acceptance of the two hypotheses of normality and homescedasticity. The table here below summarizes the calculation of the I-Moran test statistics for the hypothesis of spatial correlation of the residuals.*

***Moran’s I test***

|   | *Observed value* | *Expected value* | *Variance* | *z-test* | *p-value* |
| --- | --- | --- | --- | --- | --- |
| *Moran’s I* | *0.574817771* | *−0.030300549* | *0.008976437* | *2.8904* | *0.001924**** |

*which shows that there is evidence of a highly significant positive residual spatial correlation. All in all, the model is not satisfactory and, given the evidences of a residual positive and significant spatial correlation, we have clear indications of a Spatial Error model as an alternative framework. First of all let us estimate the model using the maximum likelihood technique (see Sect. *[3.4.2](#487667_2_En_3_Chapter.xhtml_Sec6)*). The results are reported here below:*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq75.png) | *1528.34521* | *31.96239* | *47.8170* | *2e-16**** |
| ![$$\beta_{1}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq76.png) | *0.08831* | *0.11923* | *0.7406* | *0.4589* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *ρ = 0.81899 LR-test = 40.899 (p-value = 1.603e-10)* |   | *Wald statistics = 122.32 (p-value = 2.22e-16)* |
| *AIC = 489.43* | *BIC = 496.9174* | *JB test = 2,0845 (p-value = 0.3527)* |

*The tests now show that the regression coefficient related to the variable tax is not significant, while the parameter ρ is highly significant evaluated through the likelihood* *ratio* *test* *(see Eq. (*[1.​31](#487667_2_En_1_Chapter.xhtml)*)) and* *through the Wald* *test (see Eq. (*[1.​33](#487667_2_En_1_Chapter.xhtml)*)). So the spatial dependence among the residuals explains most of the model’s variability and the model reduces to a pure autoregression (case of β* = *0 and either ρ or λ also equal to 0\. See Sect. *[3.2](#487667_2_En_3_Chapter.xhtml_Sec2)*) where the price in one country is explained just by the price in the neighboring countries.*

*To finish with, let us estimate the same Spatial Error model using now the Feasible Generalized Least Squares estimators discussed in Sect. *[3.4.3](#487667_2_En_3_Chapter.xhtml_Sec7)*. The results are reported in the following table:*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq77.png) | *1512.98359* | *28.69940* | *52.7183* | *2e-16**** |
| ![$$\beta_{1}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq78.png) | *0.17802* | *0.15018* | *1.1854* | *0.2359* |
| *ρ* | *0.65398* | *0.2184* | *3.1017* | *0.00096206**** |
| ![$$\sigma^{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq79.png) | *1672.5* |   |   |   |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

*JB test = 2.85351 (p-value = 0.2423)*

*The FGLS estimates substantially confirm the conclusions of the ML estimation: the variable tax is not significant and the price of used cars in one country can be explained by a pure spatial autoregressive model. Notice, however, that the estimates of* ![$$\beta_{0}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq80.png) *and ρ are different using the two procedures and, in particular, the value of ρ is larger if estimated through the ML procedure. Notice also that the ML procedure produces smaller standard errors than the FGLS alternative.*

## 3.5 The Spatial Lag Model (SLM)

### 3.5.1 Generalities

When ![$$\lambda \ne 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq81.png) and ![$$\rho = 0$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq82.png) the model becomes:![$$ y = \lambda Wy + Z\beta + u\,\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ47.png)(3.45)with ![$$u\left| X \right. \approx i.i.d.N(0,\sigma_{u}^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq83.png). This model is referred to in the literature as the Spatial Lag model (SLM) (Anselin, [1988](#487667_2_En_3_Chapter.xhtml_CR1); Arbia, [2006](#487667_2_En_3_Chapter.xhtml_CR3)).In this case a problem of endogeneity emerges in that the spatially lagged value of *y* is correlated with the stochastic disturbance. In fact, using the same argument reported in Eq. ([3.18](#487667_2_En_3_Chapter.xhtml_Equ18)), we have that ![$$\left( {I - \lambda W} \right)y = Z\beta + u$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq84.png) and ![$$y = \left( {I - \lambda W} \right)^{ - 1} Z\beta + \left( {I - \lambda W} \right)^{ - 1} u$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq85.png) so that the correlation between the lagged term *WY* and the error can be expressed as:![$$ \begin{aligned} E\left[ {\left( {Wy} \right)u^{T} } \right] = &amp; E\left[ {W\left( {I - \lambda W} \right)^{ - 1} Z\beta + \left( {I - \lambda W} \right)^{ - 1} u} \right]u^{T} \\ &amp; = W\left( {I - \lambda W} \right)^{ - 1} Z\beta E\left( {u^{T} } \right) + \left( {I - \lambda W} \right)^{ - 1} E\left[ {uu^{T} } \right] \\ &amp; = \sigma_{\varepsilon }^{2} W\left( {I - \lambda W} \right)^{ - 1} I \ne 0 \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equo.png)so, in the presence of endogeneity, a GLS procedure cannot be employed.Two alternative estimators have been suggested in the literature:

1.  (i)

    Maximum Likelihood

2.  (ii)

    Two Stages Least Squares (2SLS)

### 3.5.2 Maximum Likelihood Estimator

First of all notice that, re-writing Eq. ([3.45](#487667_2_En_3_Chapter.xhtml_Equ47)) as ![$$(I - \lambda W)y = Z\beta + u \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq86.png) we have:![$$ y = (I - \lambda W)^{ - 1} Z\beta + (I - \lambda W)^{ - 1} u \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equp.png)So that:![$$ E\left( y \right) = E\left[ {\left( {I - \lambda W} \right)^{ - 1} Z\beta + \left( {I - \lambda W} \right)^{ - 1} u} \right] = \left( {I - \lambda W} \right)^{ - 1} Z\beta $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ48.png)(3.46)and![$$ E\left( {yy^{T} } \right) = \sigma_{\varepsilon }^{2} \left( {I - \lambda W} \right)^{ - 1} \left( {I - \lambda W} \right)^{ - T} = \sigma_{\varepsilon }^{2} \Omega $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ49.png)(3.47)Hence the likelihood of *y* can be expressed as:![$$L(\sigma ^{2} ,\lambda ,\beta ;y) = {{const}}\left| {\sigma _{\varepsilon }^{2} \Omega } \right|^{{ - \frac{1}{2}}} \exp \left\{ \begin{gathered} - \frac{1}{{2\sigma _{\varepsilon }^{2} }}\left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right]^{T} \hfill \\ \quad \Omega ^{{ - 1}} \left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right] \hfill \\ \end{gathered} \right\}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ50.png)(3.48)and, therefore, the log-likelihood as:![$$\begin{aligned} l(\sigma ^{2} ,\lambda ,\beta ;y) &amp; = {{const}} - \frac{1}{2}\ln \left| {\sigma _{\varepsilon }^{2} \Omega } \right| - \frac{1}{{2\sigma _{\varepsilon }^{2} }}\left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right]^{T} \\ &amp; \quad \quad \Omega ^{{ - 1}} \left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right] \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ51.png)(3.49)Using the expression reported in Eq. ([3.47](#487667_2_En_3_Chapter.xhtml_Equ49)), the determinant of the matrix ![$$\sigma_{\varepsilon }^{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq87.png)![$$\Omega$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq88.png) can be written as:![$$ \left| {\sigma_{\varepsilon }^{2} \Omega } \right|\, = \left| {\,\sigma_{\varepsilon }^{2} \left( {I - \lambda W} \right)^{ - 1} \left( {I - \lambda W} \right)^{ - T} } \right| = \sigma_{\varepsilon }^{{^{2n} }} \left| {\left( {I - \lambda W} \right)^{ - 1} \left( {I - \lambda W} \right)^{ - T} } \right| $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equq.png)and, since ![$$\left| {\left( {I - \lambda W} \right)^{ - 1} \left( {I - \lambda W} \right)^{ - T} } \right|$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq89.png)=![$$\left| {\left( {I - \lambda W} \right)^{ - 1} } \right|\left| {\left( {I - \lambda W} \right)^{ - T} } \right|$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq90.png), it can be also expressed as:![$$ \left| {\sigma_{\varepsilon }^{2} \Omega } \right| = \sigma_{\varepsilon }^{{^{2n} }} \left| {\left( {I - \lambda W} \right)} \right|^{ - 2} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ52.png)(3.50)Let us now go back to the log-likelihood and let us substitute Eqs. ([3.47](#487667_2_En_3_Chapter.xhtml_Equ49)) and ([3.50](#487667_2_En_3_Chapter.xhtml_Equ52)) into Eq. ([3.49](#487667_2_En_3_Chapter.xhtml_Equ51)). We obtain:![$$\begin{aligned} l(\sigma ^{2} ,\lambda ,\beta ;y) &amp; = {{const}} - \frac{1}{2}\ln \left( {\sigma _{\varepsilon }^{{^{{2n}} }} \left| {I - \lambda W} \right|^{{ - 2}} } \right) \\ &amp; \quad \quad - \frac{1}{{2\sigma _{\varepsilon }^{{^{2} }} }}\left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right]^{T} \left[ {(I - \lambda W)^{{ - 1}} (I - \lambda W)^{{ - T}} } \right]^{{ - 1}} \\ &amp; \quad \quad \quad \quad \left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right] \\ &amp; = const - \frac{n}{2}\ln \sigma _{\varepsilon }^{{^{2} }} + \ln \left| {I - \lambda W} \right| \\ &amp; \quad \quad - \frac{1}{{2\sigma _{\varepsilon }^{{^{2} }} }}\left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right]^{T} (I - \lambda W)^{T} (I - \lambda W) \\ &amp; \quad \quad \quad \quad \quad \left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right] \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ53.png)(3.51)and, since ![$$(I - \lambda W)\left[ {y - (I - \lambda W)^{ - 1} Z\beta } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq91.png) = ![$$(I - \lambda W)y - Z\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq92.png), we eventually obtain:![$$ \begin{gathered} l{(}\sigma^{2} {,}\lambda {,}\beta {;}y{)} = const - \frac{n}{2}\ln \sigma_{\varepsilon }^{{^{2} }} + \ln \left| {I - \lambda W} \right| \\ \quad \quad \quad - \frac{1}{{2\sigma_{\varepsilon }^{{^{2} }} }}\left[ {(I - \lambda W)y - Z\beta } \right]^{T} \left[ {(I - \lambda W)y - Z\beta } \right] \\ \end{gathered} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ54.png)(3.52)an expression that can be maximized numerically to obtain the estimators for the unknown parameters ![$$\sigma^{2} {,}\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq93.png) and ![$$\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq94.png).

### 3.5.3 Two Stages Least Squares Estimators

As an alternative to the *ML* estimators, in order to eliminate the endogeneity problem, we can also use a two stages least squares strategy (Kelejian et al., [2001](#487667_2_En_3_Chapter.xhtml_CR11)). To implement the method we need, first of all, to identify proper instruments that can eliminate the endogeneity problem arising from the spatially lagged term *Wy*. In other words, we need to identify instruments that are correlated with *Wy* (relevance) and uncorrelated with the error term (exogeneity).

Consider the fact that, from ([3.46](#487667_2_En_3_Chapter.xhtml_Equ48)) we have:![$$ E\left( y \right) = E\left[ {\left( {I - \lambda W} \right)^{ - 1} Z\beta + \left( {I - \lambda W} \right)^{ - 1} u} \right] = \left( {I - \lambda W} \right)^{ - 1} Z\beta $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ55.png)(3.53)now, since ![$$\left| \lambda \right| &lt; 1$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq95.png) we can expand the inverse matrix in (3.53) and write:![$$ \left( {I - \lambda W} \right)^{ - 1} = I + \lambda W + \lambda^{2} W^{2} + \lambda^{3} W^{3} ... $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equr.png)Hence![$$ \begin{aligned} E\left( y \right) &amp; = \left[ {I + \lambda W + \lambda^{2} W^{2} + \lambda^{3} W^{3} ...} \right]Z\beta \\ &amp; = Z\beta + WZ\lambda \beta + W^{2} Z\lambda^{2} \beta + ... \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ56.png)(3.54)so that *E(y)* can be expressed as a linear function of ![$$Z,WZ,W^{2} Z$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq96.png),…. This suggests the use of the first three elements of the expansion ([3.54](#487667_2_En_3_Chapter.xhtml_Equ56)), that is to say ![$$Z,WZ,W^{2} Z$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq97.png), as relevant instruments to eliminate the endogeneity of *Wy*. Let us refer to this set of instruments as the *n*-by-*3k* matrix ![$${}_{n}H_{3k} = \left[ {{}_{n}Z_{k} ,{}_{n}W_{n} {}_{n}Z_{k} ,{}_{n}W_{n}^{2} {}_{n}Z_{k} } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq98.png)Let us now write Eq. ([3.45](#487667_2_En_3_Chapter.xhtml_Equ47)) as follows:![$$ y = M\theta + u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ57.png)(3.55)with the set of regressors ![$${}_{n}M_{k + 1} = \left[ {{}_{n}W_{n} {}_{n}y_{1} ,{}_{n}Z_{k} } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq99.png) and ![$${}_{k + 1}\theta_{1} = \left[ {\lambda ,{}_{k}\beta_{1} } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq100.png) the vector of unknown parameters.In the first stage of the two stages procedure, the independent variables *M* are regressed on the instruments *H* through the instrumental regression:![$$ M = H\gamma + \eta $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ58.png)(3.56)with η an error term. The parameters in Eq. ([3.56](#487667_2_En_3_Chapter.xhtml_Equ58)) are then estimated via OLS producing:![$$ \hat{\gamma } = (H^{T} H)^{ - 1} H^{T} M $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ59.png)(3.57)through which we derive the estimated value of *M*, say ![$$\hat{M}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq101.png), which is given by:![$$ \hat{M} = H\hat{\gamma } = H(H^{T} H)^{ - 1} H^{T} M $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ60.png)(3.58)In the second stage of the two stages procedure, we estimate via OLS the relationship between *y* and the instrumented regressors, that is:![$$ y = \hat{M}\theta + u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ61.png)(3.59)obtaining the two stages estimators of the parameters θ given by:![$$ \hat{\theta }_{2SLS} = \left( {\hat{M}^{T} \hat{M}} \right)^{ - 1} \hat{M}^{T} y $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ62.png)(3.60)Example 3.3: House price determinants in Boston

*Let us consider an example of the Spatial Lag model. The data we are using were collected by Harrison and Rubinfield (1978) and integrated by Gilley and Pace (1996) and are very popular in spatial econometrics. They are contained in the dataset Boston and can be downloaded through R by using the procedure illustrated in Sect. *[*2.3.5*](#487667_2_En_2_Chapter.xhtml)*. The data refer to the* *median house price* *observed in 506 Boston area census tracts together with a series of variables that can be thought of as being potential determinants of the house value.*

*The map of the 506 census tracts, represented through their centroids, is reported in the graph reported here below, while the list of variables contained in the database is reported in the following table.*

![](images/487667_2_En_3_Chapter/487667_2_En_3_Figc_HTML.png)

A scatter plot of y versus x. It plots data points that are clustered around the center of the plot, with a few outliers.

|   | *Variable* | *Variable description* |
| --- | --- | --- |
| *1* | *MEDV* | *Median value of owner-occupied housing expressed in thousands of USD* |
| *2* | *CRIM* | *Value of per-capita crimes* |
| *3* | *RM* | *Average number of rooms per dwelling* |
| *4* | *INDUS* | *Proportion of non-retail business acres per town* |
| *5* | *NOX* | *Value of the NOX (nitric oxides) concentration (parts per 10 millions) per town* |
| *6* | *AGE* | *Proportion of owner-occupied units built before 1940* |
| *7* | *DIS* | *Weighted distance from five Boston employment centers* |
| *8* | *RAD* | *Index of accessibility to radial highways per town* |
| *9* | *PTRATIO* | *Pupil to teachers ration per town* |
| *10* | *B* | *A transformed proportion of blacks* |
| *11* | *LSTAT* | *Percentage of lower status population* |
| *12* | *TAX* | *Full-value property tax per USD 10,000 per town* |

*Let us start calculating a simple regression model estimated* via *OLS. We wish to test if the price of the house can be expressed as a function of the 11 possible factors listed in the previous table. The results of a simple OLS estimation are reported here below together with the test statistics.*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *37.308337* | *5.199690* | *7.175* | *2.66e-12**** |
| *CRIM* | *−0.103402* | *0.033339* | *−3.102* | *0.002035 *** |
| *RM* | *4.074379* | *0.420639* | *4.074379* | *9.686* < *2e-16 **** |
| *INDUS* | *0.018212* | *0.062015* | *0.294* | *0.769138* |
| *NOX* | *−17.829176* | *3.889690* | *−4.584* | *5.79e-06 **** |
| *AGE* | *−0.002647* | *0.013353* | *−0.198* | *0.842957* |
| *DIS* | *−1.210182* | *0.186123* | *−6.502* | *1.94e-10 **** |
| *RAD* | *0.304603* | *0.066878* | *4.555* | *6.62e-06 **** |
| *PTRATIO* | *−1.131146* | *0.126079* | *−8.972* |  < *2e-16 **** |
| *B* | *0.009853* | *0.002735* | *3.603* | *0.000346 **** |
| *LSTAT* | *−0.525072* | *0.051543* | *−10.187* |  < *2e-16 **** |
| *TAX* | *−0.010901* | *0.003710* | *−2.939* | *0.003452 *** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *F-test = 121 (p-value = 2.2e-16 ***)* |
| *AIC = 3045.227* | *BIC = 3100.172* | *JB test = 936.7417 (p-value = 2.2e-16***)* |
| *BP test = 59.2137 (p-value = 1.297e-08***)* |

*The F-test is highly significant and leads to the acceptance of the model. Furthermore all variables apart from INDUS and AGE are also significant at the usual confidence level. In particular the variables RM, RAD and B are significantly positive, while CRIME, NOX, DIS, LSTAT and Tax present a negative sign. Notice that both the JB and the BP tests are significant thus leading us to reject the hypotheses of normality and homoscedasticity. We employed a distance-based weight matrix, considering as neighbors two sites if the distance between their centroids was less than 3.99 units in the previous graph.*

*The table here below summarizes the calculation of the I-Moran* *test* *statistics for the hypothesis of spatial correlation of the residuals.*

***Moran’s I test***

|   | *Observed value* | *Expected value* | *Variance* | *z-test* | *p-value* |
| --- | --- | --- | --- | --- | --- |
| *Moran’s I* | *0.0780022170* | *−0.0071438650* | *0.0001598831* | *6.7338* | *8.262e-12**** |

*The test shows that there is evidence of a positive and highly significant spatial correlation in the regression residuals that motivates further analysis. In our case, since we are referring to very small areal units (the census tracts) it is certainly reasonable to speculate that the house value changes smoothly through space, in that expensive neighborhoods will tend to concentrate in certain zones of the city, thus displaying spatial correlation. For these reasons we can test if a Spatial Lag model achieves a better fit to our data while removing the residual correlation.*

*First of all let us estimate the model using the maximum likelihood technique (Sect. *[3.5.2](#487667_2_En_3_Chapter.xhtml_Sec10)*). The results are reported below:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *28.378* | *5.8225* | *4.8739* | *1.094e-06**** |
| *CRIM* | *−0.097501* | *0.032606* | *−2.9902* | *0.0027877**** |
| *RM* | *3.8432* | *0.41351* | *9.2941* |  < *2.2e-16**** |
| *INDUS* | *−0.00071563* | *0.060617* | *−0.0118* | *0.9905805* |
| *NOX* | *−13.602* | *4.0537* | *−3.3555* | *0.0007921**** |
| *AGE* | *0.0016953* | *0.013242* | *0.1280* | *0.8981255* |
| *DIS* | *−1.1782* | *0.18339* | *−6.4249* | *1.320e-10**** |
| *RAD* | *0.29274* | *0.065501* | *4.4693* | *7.848e-06**** |
| *PTRATIO* | *−0.97610* | *0.13042* | *−7.4845* | *7.172e-14**** |
| *B* | *0.0098041* | *0.0026659* | *3.6776* | *0.0002354**** |
| *LSTAT* | *−0.52343* | *0.050249* | *−10.4167* |  < *2.2e-16**** |
| *TAX* | *−0.010491* | *0.0036223* | *−2.8962* | *0.0037769**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *λ = 0.22019* | *LR-test = 12.492 (p-value = 0.00040864***)* | *Wald statistics = 13.16 (p-value = 0.00028602***)* |
| *AIC = 3034.7* | *BIC = 3093.906* | *JB test = 1144.455 (p-value = 2.2e-16***)* |
| *LM test for residuals = 13.341 (p-value = 0.00025969***)* |

*The t-tests* *show that, again as in the OLS case, all variables apart from INDUSTRY and AGE are significant, with a sign which is in accordance with the OLS estimation. The regression coefficient related to the variable tax is not significant, while both the likelihood* *ratio* *test* *and the Wald* *test show that the parameter λ is highly significant.*

*The Spatial Lag specification, however, while emphasizing the important feature of a spatial dependence of* *the house prices**, has not completely removed the problem of* *residual spatial* *autocorrelation**. In fact the LM test shows that there is still some positive and significant residual correlation.*

*Let us, finally, estimate the same Spatial Lag model using the Two Stages Least Squares technique presented in Sect. *[3.5.3](#487667_2_En_3_Chapter.xhtml_Sec11)*. The results are displayed here below:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *λ* | *0.22047* | *0.068558* | *3.2158* | *0.0013008**** |
| *Intercept* | *28.367* | *5.8399* | *4.8574* | *1.189e-06**** |
| *CRIM* | *−0.097493* | *0.032978* | *−2.9563* | *0.0031137**** |
| *RM* | *3.8429* | *0.04.2163* | *9.1145* |  < *2.2e-16**** |
| *INDUS* | *−0.00073982* | *0.061532* | *−0.0120* | *0.9904070* |
| *NOX* | *−13.597* | *4.0608* | *−3.3484* | *0.0008129**** |
| *AGE* | *0.0017009* | *0.013257* | *0.1283* | *0.8979109* |
| *DIS* | *−1.1782* | *0.18409* | *−6.4001* | *1.553e-10**** |
| *RAD* | *0.29273* | *0.066155* | *4.4248* | *9.651e-06**** |
| *PTRATIO* | *−0.97590* | *0.13355* | *−7.3073* | *2.727e-13**** |
| *B* | *0.0098041* | *0.0027008* | *3.6300* | *0.0002834**** |
| *LSTAT* | *−0.52343* | *0.050909* | *−10.2818* |  < *2.2e-16**** |
| *TAX* | *−0.010490* | *0.0036662* | *−2.8614* | *0.0042179**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

*JB test = 1144.613 (p-value = 2.2e-16***)*

*The Two Stages Least Squares substantially confirm the conclusions of the ML estimation both in terms of the sign and the significance of the variables. In particular it is confirmed that the proportion of non-retail business acres per town (INDUS) and the presence of old buildings in the area (AGE) have no significant effects of the house median price. Finally, the significance of the parameter λ is confirmed and its estimated value is very similar to the one estimated* via *maximum likelihood. Notice, however, that in contrast with* *the ML method, the 2SLS* *technique does not require the hypothesis of normality to be satisfied so that in this case (given the evidences of non-normality provided by the* *Jarque**-Bera* *test) it provides more reliable estimates. Both estimation methods, however, lead to models that are not entirely satisfactory due to the presence of persistent positive significant correlation among the residuals. If in a spatial model the inclusion of the spatial lag is not enough to remove the non-sphericalness among the residuals it might be necessary to include some extra spatial components. This provides a scope to the theory which we will develop in the next section.*

## 3.6 The Spatial Durbin Model

The “spatial Durbin model” (SDM) is a special case of the spatial lag model where, in addition to the list of predictors appearing in the SLM, we also find the lagged values of some or all the independent variables. The model, thus, assumes the following expression:![$$ y = \lambda Wy + WX\gamma + X\beta + u\;\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ63.png)(3.61)

Such a model owes its name by analogy to the time series model introduced by James Durbin. It is important to clarify at the beginning that, from an estimation point of view, the SDM model does not present any specific inferential problem with respect to the SLM since it boils down to adding the lagged values of non-stochastic independent variables as additional non-stochastic predictors. Having said that, its use deserves a short discussion because it has been stressed in the literature that a SDM can be theoretically motivated in many different ways and, for this reason, some authors indicate it as the preferred choice (LeSage & Pace, [2009](#487667_2_En_3_Chapter.xhtml_CR15)).

A first motivation for spousing a Durbin model specification relates to the fact that, choosing such a model, effectively, we are estimating a constrained SEM model. This statement can be easily proved in the following way.

First of all, consider the SEM model presented in Section [3.4](#487667_2_En_3_Chapter.xhtml_Sec4).![$$ y = X\beta + u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ64.png)(3.62)![$$ u = \rho Wu + \varepsilon \;\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ65.png)(3.63)Pre-multiplying the first equation by the term ![$$\left( {I - \rho W} \right)$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq102.png) we have:![$$ \left( {I - \rho W} \right)y = \left( {I - \rho W} \right)X\beta + \left( {I - \rho W} \right)u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ66.png)(3.64)and, expressing the second equation as: ![$$\varepsilon = \left( {I - \rho W} \right)u$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq103.png), we have:![$$ y = \rho Wy + X\beta - \rho WX\beta + \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ67.png)(3.65)with γ =  −ρβ. Equation ([3.65](#487667_2_En_3_Chapter.xhtml_Equ67)) therefore coincides with the SDM presented in Eq. ([3.61](#487667_2_En_3_Chapter.xhtml_Equ63)).

Therefore, a SDM model can be reduced to a SEM model, under some constraints on the coefficients (see Anselin, [1988](#487667_2_En_3_Chapter.xhtml_CR1), p. 227).

A second motivation relates to the area of omitted variables (Greene, 2018). As it iss well known, the biases introduced by the presence of omitted variables are very common in spatial modeling where it is almost impossible to observe all relevant predictors and those that are unobservable are likely to be related with the dependent variable. According to LeSage and Pace ([2009](#487667_2_En_3_Chapter.xhtml_CR15)) choosing a SDM can reduce such biases because the lagged values of the predictors help in explaining the effects of the omitted variables.

A third theoretical motivation for preferring a SDM is linked with the fact that it can help in mitigating the effects due to unobserved heterogeneity.

Finally, Elhorst (2010, 2014) proved that the SDM produces unbiased estimates even if we fail in identifying the right generating process which can be either a SLM or a SEM. On the contrary, if we commit the opposite specification error and we do not identify a SDM as the true data generating process, all alternative specifications will suffer for omitted variable bias (LeSage & Pace, [2009](#487667_2_En_3_Chapter.xhtml_CR15); and Elhorst 2014).

Example 3.4: House price determinants in Boston (continued)*Let us consider again the dataset Boston presented in Example* [*3.3*](#487667_2_En_3_Chapter.xhtml_FPar7)*, but now limiting the predictors to only the first four so as not to unnecessarily burden the output. The OLS output is the following:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *−19.28855* | *3.22895* | *−5.974* | *4.40e-09 **** |
| *CRIM* | *−0.18808* | *0.03505* | *−5.366* | *1.23e-07 **** |
| *RM* | *7.65468* | *0.41853* | *18.290* |  < *2.2e-16**** |
| *INDUS* | *−0.15545* | *0.06360* | *−2.444* | *0.0149 ** |
| *NOX* | *6.98527* | *3.67234* | *−1.902* | *0.0577* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

*Residual standard error: 6.065 on 501 degrees of freedom*

*Multiple R-squared: 0.5686, Adjusted R-squared: 0.5652*

| *F-test = 165.1 (p-value = 2.2e-16 ***)* |
| *AIC = 3267.035* | *BIC = 3292.394* | *JB test = 1709.6 (p-value = 2.2e-16***)* |
| *BP test = 16.153 (p-value = 0.002821 ***)* |

*The table here below summarizes the calculation of the I-Moran* *test* *statistics for the hypothesis of spatial correlation of the residuals which documents evidence of residual spatial correlation.*

***Moran’s I test***

|   | *Observed value* | *Expected value* | *Variance* | *z-test* | *p-value* |
| --- | --- | --- | --- | --- | --- |
| *Moran’s I* | *0.1089219407* | *−0.0040708974* | *0.0001710436* | *8.6397* | *2.2e-16**** |

*Estimating the SLM estimated* via *ML, in this case reports the following results:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *−27.924078* | *3.674370* | *−7.5997* | *2.975e-14**** |
| *CRIM* | *−0.167723* | *0.033699* | *−4.9771* | *6.454e-07**** |
| *RM* | *6.991374* | *0.408017* | *17.1350* |  < *2.2e-16**** |
| *INDUS* | *−0.146839* | *0.061681* | *−2.3806* | *0.01728** |
| *NOX* | *−0.438041* | *3.799834* | *−0.1153* | *0.90822* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *λ = 0.40542* | *LR-test = 33.68 (p-value = 6.4952e-09***)* | *Wald statistics = 33.657 (p-value = 6.5721e-09***)* |
| *AIC = 3235.4* | *BIC = 3264.94* | *JB test = 2531.4 (p-value = 2.2e-16***)* |
| *LM test for residuals = 5.0413 (p-value = 0.02475***)* |

*The LM test for residuals still documents the presence of residual spatial correlation so let us attempt to ameliorate the estimates introducing also the spatial lags of the 4 predictors, thus opting for a SDM. The estimation results are reported here below:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *−44.856602* | *9.748293* | *−4.6015* | *4.195e-06**** |
| *CRIM* | *−0.184135* | *0.035421* | *−5.1984* | *2.010e-07**** |
| *RM* | *6.421846* | *0.424388* | *15.1320* |  < *2.2e-16**** |
| *INDUS* | *−0.281109* | *0.064850* | *−4.3348* | *1.459e-05**** |
| *NOX* | *−11.477906* | *4.732631* | *−2.4253* | *0.015297** |
| *WCRIM* | *−0.207820* | *0.162933* | *−1.2755* | *0.202135* |
| *WRM* | *2.707327* | *1.736554* | *1.5590* | *0.118991* |
| *WINDUS* | *0.480342* | *0.181906* | *2.6406* | *0.008276*** |
| *WNOX* | *12.443752* | *10.119919* | *1.2296* | *0.218836* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *λ = 0.38199* | *LR-test = 8.6822, p-value: (p-value = 0.0032134 ***)* | *Wald statistics = 12.584, p-value: (p-value = 0.000389 ***)* |
| *AIC = 3208.7* | *BIC = 3255.196* | *JB test = 2531.4 (p-value = 2.2e-16***)* |
| *LM test for residuals = 0.62899 (p-value = 0.42773)* |

*This model appears more satisfactory than the SLM in that the LM test for residuals is now not significant. The improvement is due to the introduction of the lagged value of the variable INDUS which is highly significant.*

## 3.7 The General SARAR(1,1) Model

### 3.7.1 Generalities

To start with, let us consider the case where, in Eqs. ([3.1](#487667_2_En_3_Chapter.xhtml_Equ1)) and ([3.2](#487667_2_En_3_Chapter.xhtml_Equ2)), we set β = 0. We have:![$$ y = \lambda Wy + u\,\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ68.png)(3.66)![$$ u = \rho Wu + \varepsilon \,\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ69.png)(3.67)we thus have:![$$ \left( {I - \lambda W} \right)y = u{\text{ y = }}\left( {I - \lambda W} \right)^{ - 1} u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ70.png)(3.68)and![$$ (I - \rho W)u = \varepsilon {\text{ u = }}(I - \rho W)^{ - 1} \varepsilon \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ71.png)(3.69)Combining ([3.67](#487667_2_En_3_Chapter.xhtml_Equ69)) and ([3.68](#487667_2_En_3_Chapter.xhtml_Equ70)) we have:![$$ {\text{y = }}\left( {I - \lambda W} \right)^{ - 1} (I - \rho W)^{ - 1} \varepsilon \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ72.png)(3.70)and, as a consequence![$$ \begin{aligned} E\left( {yy^{T} } \right) &amp; = E\left[ {\left( {I - \lambda W} \right)^{ - 1} (I - \rho W)^{ - 1} \varepsilon \varepsilon^{T} \left( {I - \lambda W} \right)^{ - T} (I - \rho W)^{ - T} } \right] \\ &amp; = \sigma_{\varepsilon }^{2} \left( {I - \lambda W} \right)^{ - 1} (I - \rho W)^{ - 1} \left( {I - \lambda W} \right)^{ - T} (I - \rho W)^{ - T} = \sigma_{\varepsilon }^{2} \Omega \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ73.png)(3.71)so that the inverse of ![$$\Omega$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq104.png) is now:![$$ \begin{aligned} \Omega^{ - 1} &amp; = (I - \lambda W^{T} )(I - \rho W^{T} )(I - \rho W)(I - \lambda W) \\ &amp; = \left[ {I - \left( {\lambda + \rho } \right)W^{T} + \lambda \rho W^{T} W^{T} } \right]\left[ {I - \left( {\lambda + \rho } \right)W^{T} + \lambda \rho W^{T} W^{T} } \right]^{T} \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ74.png)(3.72)where the two parameters ![$$\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq105.png) and ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq106.png) are present in the form of a sum and of a product and so they cannot be identified univocally. This fact has been considered in the literature to suggest that a complete model of the kind reported in Eqs. ([3.66](#487667_2_En_3_Chapter.xhtml_Equ68)) and ([3.67](#487667_2_En_3_Chapter.xhtml_Equ69)) is not feasible in practice. However, Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) proved that this only happens when β = 0 and it is not the case conversely when β ≠ 0 which is what usually happens in the generality of cases of interests in spatial econometrics. In this case we can define a more general spatial model which encompasses the Spatial Lag and the Spatial Error models previously discussed in Sects. [3.4](#487667_2_En_3_Chapter.xhtml_Sec4) and [3.5](#487667_2_En_3_Chapter.xhtml_Sec8). This model, as already said, was termed a SARAR(1,1) model by Kelejian and Prucha, [1998](#487667_2_En_3_Chapter.xhtml_CR9)), but is also referred to in the literature as the *general spatial model* by Anselin ([1988](#487667_2_En_3_Chapter.xhtml_CR1)) or as a *SAC* model by LeSage and Kelly (2010).If we consider the general SARAR model we thus have![$$ y = Z\beta + \lambda Wy + u\;\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ75.png)(3.73)![$$ u = \rho Wu + \varepsilon \;\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ76.png)(3.74)with ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq107.png).Model ([3.73](#487667_2_En_3_Chapter.xhtml_Equ75)) and ([3.74](#487667_2_En_3_Chapter.xhtml_Equ76)) present two major estimation problems. First, similar to the case of the *SLM* examined in the previous section, we have a problem of endogeneity associated to the presence of the lagged term *Wy*. Second, due to the presence of the autoregression in the stochastic disturbance in Eq. ([3.74](#487667_2_En_3_Chapter.xhtml_Equ76)), we cannot employ a GLS strategy unless the parameter ρ is known. In this case we can exploit the following estimation alternatives:

1.  (i)

    Maximum Likelihood

2.  (ii)

    A spatial version of the two Stages Least Squares (GS2SLS)

3.  (iii)

    Lee’s Instrumental Variable estimators (LIV)

Maximum likelihood is feasible, but presents the limitation that there is currently no formal proof that the estimators possess the usual optimal large sample properties. The GS2SLS estimators are not fully efficient. The LIV estimator achieves more efficient estimators than GS2SLS even if the gain in efficiency is only limited. The three alternative estimators will be now discussed in turn.

### 3.7.2 Maximum Likelihood Estimator

Let us consider again the full model contained in Eqs. ([3.1](#487667_2_En_3_Chapter.xhtml_Equ1)) and ([3.2](#487667_2_En_3_Chapter.xhtml_Equ2))![$$ y = Z\beta + \lambda Wy + u\;\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ77.png)(3.75)![$$ u = \rho Wu + \varepsilon \,\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ78.png)(3.76)From Eq. ([3.70](#487667_2_En_3_Chapter.xhtml_Equ72)) we have![$$ {\text{E}}\left( {\text{y}} \right){ = }\left( {I - \lambda W} \right)^{ - 1} Z\beta $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ79.png)(3.77)and also![$$ \begin{aligned} E\left( {yy^{T} } \right) &amp; = E\left[ {\left( {I - \lambda W} \right)^{ - 1} (I - \rho W)^{ - 1} \varepsilon \varepsilon^{T} \left( {I - \lambda W} \right)^{ - T} (I - \rho W)^{ - T} } \right] \\ &amp; = \sigma_{\varepsilon }^{2} \left( {I - \lambda W} \right)^{ - 1} (I - \rho W)^{ - 1} \left( {I - \lambda W} \right)^{ - T} (I - \rho W)^{ - T} = \sigma_{\varepsilon }^{2} \Omega \\ \end{aligned} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ80.png)(3.78)hence, maintaining the hypothesis of normality on the disturbances, we have:![$$ y \approx N\left[ {\left( {I - \lambda W} \right)^{ - 1} X\beta ;\sigma_{\varepsilon }^{2} \Omega } \right] $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ81.png)(3.79)Now, remembering the simplification of the determinant ![$$\left| {\sigma_{\varepsilon }^{2} \Omega } \right|$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq108.png) reported in Eq. ([3.50](#487667_2_En_3_Chapter.xhtml_Equ52)) the likelihood is easily derived as:![$$ L(\sigma^{2} ,\rho ,\lambda ,\beta ;y) = c\left( {\sigma_{\varepsilon }^{2} } \right)^{{ - {n \mathord{\left/ {\vphantom {n 2}} \right. \kern-0pt} 2}}} \left| {I - \lambda W} \right|\left| {I - \rho W} \right|\exp \left\{ \begin{gathered} - \frac{1}{{2\sigma_{\varepsilon }^{2} }}\left[ {y - (I - \rho W)^{ - 1} Z\beta } \right]^{T} \hfill \\ \quad \quad \quad \Omega^{ - 1} \left[ {y - (I - \rho W)^{ - 1} Z\beta } \right] \hfill \\ \end{gathered} \right\} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equs.png)and the log-likelihood as:![$$\begin{aligned} l(\sigma ^{2} ,\lambda ,\rho ,\beta ;y) &amp; = c - \frac{n}{2}\ln \sigma _{\varepsilon }^{{^{2} }} + \ln \left| {I - \lambda W} \right| + \ln \left| {I - \rho W} \right| \\ &amp; \quad \quad - \frac{1}{{2\sigma _{\varepsilon }^{{^{2} }} }}\left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right]^{T} (I - \lambda W)^{T} (I - \rho W)^{T} (I - \rho W)(I - \lambda W) \\ &amp; \quad \quad \quad \left[ {y - (I - \lambda W)^{{ - 1}} Z\beta } \right] \\ \end{aligned}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ82.png)(3.80)and, since ![$$(I - \lambda W)\left[ {y - (I - \lambda W)^{ - 1} Z\beta } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq109.png) = ![$$(I - \lambda W)y - Z\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq110.png), we eventually obtain:![$$ \begin{gathered} l{(}\sigma^{2} {,}\lambda {,}\rho {,}\beta {;}y{)} = c - \frac{n}{2}\ln \sigma_{\varepsilon }^{{^{2} }} + \ln \left| {I - \lambda W} \right| + \ln \left| {I - \rho W} \right| \\ \quad - \frac{1}{{2\sigma_{\varepsilon }^{{^{2} }} }}\left[ {(I - \rho W)\left( {y - Z\beta - \lambda Wy} \right)} \right]^{T} \left[ {(I - \rho W)\left( {y - Z\beta - \lambda Wy} \right)} \right] \\ \end{gathered} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ83.png)(3.81)This, as usual, can only be maximized numerically to derive the estimators of the unknown parameters. The previous expression can be written in a different way by considering the following transformations known in the literature as the spatial *Cochrane**-Orcutt transform*:![$$ y^{*} = (I - \rho W)y $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equt.png)and![$$ Z^{*} = (I - \rho W)Z $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equu.png)Expressed in this way the log-likelihood becomes:![$$ \begin{gathered} l{(}\sigma^{2} {,}\lambda {,}\rho {,}\beta {;}y{)} = c - \frac{n}{2}\ln \sigma_{\varepsilon }^{{^{2} }} + \ln \left| {I - \lambda W} \right| + \ln \left| {I - \rho W} \right| \\ \quad - \frac{1}{{2\sigma_{\varepsilon }^{{^{2} }} }}\left[ {y^{*} - Z^{*} \beta - \lambda Wy^{*} } \right]^{T} \left[ {y^{*} - Z^{*} \beta - \lambda Wy^{*} } \right] \\ \end{gathered} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ84.png)(3.82)

As said already, currently there is no formal proof that the above *ML* estimator possesses the usual optimal large sample properties of an *ML* estimator. For this reason (and also to overcome the computational problems arising from the calculation of the log-determinant in large samples) the literature has suggested a spatial version of the Two Stages Least Squares which will be discussed in the next section.

### 3.7.3 The Generalized Spatial Two Stages Least Squares (GS2SLS)

The Generalized Spatial two Stages Least Squares (S2SLS) was introduced by Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) and accounts for both the problem of endogeneity of *Wy* and the problem spatial correlation among the stochastic disturbances. It is an extension of the 2SLS methodology already illustrated in Sect. [3.5.3](#487667_2_En_3_Chapter.xhtml_Sec11) for Spatial Lag Models, but it is combined with the GMM estimator presented in Sect. [3.4.3](#487667_2_En_3_Chapter.xhtml_Sec7) to account for the spatial correlation structure in the disturbances.

The GS2SLS procedure can be obtained along the following steps:

Step 1: first of all obtain a consistent estimate of the parameters ![$$\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq111.png) and ![$$\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq112.png), say ![$$\tilde{\beta }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq113.png) and ![$$\tilde{\lambda }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq114.png).

Step 2: use these estimates to obtain an estimate of ![$$u$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq115.png) in Eq. ([3.73](#487667_2_En_3_Chapter.xhtml_Equ75)), say ![$$\hat{u}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq116.png).

Step 3: use ![$$\hat{u}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq117.png) to estimate ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq118.png) in Eq. ([3.74](#487667_2_En_3_Chapter.xhtml_Equ76)), say ![$$\hat{\rho }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq119.png).

Step 4: use ![$$\hat{\rho }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq120.png) to transform model ([3.73](#487667_2_En_3_Chapter.xhtml_Equ75)) as![$$ (I - \hat{\rho }W)y = (I - \hat{\rho }W)Z\beta + \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equv.png)

Step 5: finally, estimate the parameters of such a transformed model using 2SLS using the transformed variables ![$$Z^{*} = (I - \hat{\rho }W)Z;$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq121.png) ![$$WZ^{*} = W(I - \hat{\rho }W)Z$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq122.png) and ![$$W^{2} Z^{*} = W^{2} (I - \hat{\rho }W)Z$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq123.png) as instruments.

These steps will be now discussed in detail.

Step 1: Estimate the parameters of ([3.73](#487667_2_En_3_Chapter.xhtml_Equ75)) consistently accounting for the problem of endogeneity via the 2SLS estimator using *Z* and *WZ* as instruments. The motivation for this choice follows the same argument already used in Sect. [3.4.3](#487667_2_En_3_Chapter.xhtml_Sec7). Let us refer to the estimates thus obtained with the symbols ![$$\tilde{\beta }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq124.png) and ![$$\tilde{\lambda }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq125.png).

Step 2: From Eq. ([3.73](#487667_2_En_3_Chapter.xhtml_Equ75)) derive![$$ \hat{u} = y - Z\tilde{\beta } - \tilde{\lambda }WY $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ85.png)(3.83)and consequently we define:![$$ \hat{\overline{u}} = W\hat{u} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ86.png)(3.84)![$$ \overline{\overline{u}} = W^{2} \hat{u} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ87.png)(3.85)

Step 3: Use the terms in Eqs. ([3.83](#487667_2_En_3_Chapter.xhtml_Equ85)) to ([3.85](#487667_2_En_3_Chapter.xhtml_Equ87)) to obtain a consistent estimator of ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq126.png) via the generalized method of moments procedure introduced in Sect. [3.5.3](#487667_2_En_3_Chapter.xhtml_Sec11) and in particular using the moments conditions contained in Eq. ([3.38](#487667_2_En_3_Chapter.xhtml_Equ40)). Let us call ![$$\hat{\rho }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq127.png) such a consistent estimator of ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq128.png).

Step 4: Use the estimate ![$$\hat{\rho }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq129.png) obtained in Step 3 to transform the original model as follows:![$$ (I - \hat{\rho }W)y = (I - \hat{\rho }W)\left( {Z\beta - \lambda Wy} \right) + \varepsilon $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ88.png)(3.86)Step 5: Finally estimate ![$$\beta$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq130.png) and ![$$\lambda$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq131.png) in Eq. ([3.86](#487667_2_En_3_Chapter.xhtml_Equ88)) using a 2SLS procedures using ![$$H = \left[ {X,WX,W^{2} X} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq132.png) as instruments. In this way we obtain:![$$ \tilde{\delta }_{GS2SLS} = \left[ {\hat{Q}^{*T} Q} \right]\hat{Q}^{*T} y^{*} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ89.png)(3.87)where ![$$\delta \equiv \left[ {\beta ,\lambda } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq133.png), ![$$Q = \left[ {Z,Wy} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq134.png), ![$$Q^{*} = (I - \tilde{\rho }W)Q$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq135.png) and ![$$\hat{Q}^{*} = H(H^{T} H)^{ - 1} H^{T} Q^{*}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq136.png). Kelejian and Prucha ([1998](#487667_2_En_3_Chapter.xhtml_CR9)) showed that, under the model’s assumptions, the GS2SLS estimators are consistent with an asymptotic variances equal to:![$$ \sigma_{\varepsilon }^{2} \left[ {\hat{Q}^{*T} \hat{Q}^{*} } \right]^{ - 1} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ90.png)(3.88)

### 3.7.4 The Lee Fully Efficient Estimators

Even if the GS2SLS estimators are consistent, it has been proved that they are not asymptotically fully efficient. To eliminate this problem, an asymptotically efficient alternative estimator was suggested by Lee ([2003](#487667_2_En_3_Chapter.xhtml_CR13)) known in the literature as Best Feasible *GS2SLS* or *BFGS2SLS* for short.

In the suggested procedure the optimal instrument matrix is defined as follows:![$$ \overline{Q}^{*} = (I - \hat{\rho }W)\left[ {Z,W(I - \tilde{\lambda }W)^{ - 1} Z\tilde{\beta }} \right] $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ91.png)(3.89)with the symbols already used in Sect. [3.7.3](#487667_2_En_3_Chapter.xhtml_Sec16). The *BFGS2SLS* estimator is defined as:![$$ \hat{\delta }_{BFGS2SLS} = \left[ {\overline{Q}^{*T} Q^{*} } \right]^{ - 1} \overline{Q}^{*T} y^{*} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ92.png)(3.90)

Such an estimator achieves the theoretical lower bound for the variance in large samples. The computation of the instrument in Eq. ([3.89](#487667_2_En_3_Chapter.xhtml_Equ91)), however, involves an operation that can be numerically challenging in very large samples. For this reason, even if Lee ([2003](#487667_2_En_3_Chapter.xhtml_CR13)) himself derives a numerical algorithm, he also suggests an alternative estimator, much simpler under the computational point of view. Kelejian et al*.* (2004) show with a simulation study that in small samples both the BFGS2SLS and its simplified version do not differ substantially in terms of efficiency from the GS2SLS.

Example 3.5: House price determinants in Boston (continued)

*In Example* [*3.3*](#487667_2_En_3_Chapter.xhtml_FPar7) *we estimated a Spatial Lag model seeking to explain the spatial variability* *of house prices* *among 506 census tracts in Boston. The estimation phase was not entirely satisfactory in that, both using the ML and the 2SLS techniques, there was still some positive significant spatial correlation among the regression residuals. Let us re-estimate again the same model by specifying it as a SARAR(1,1).*

*First of all, as usual, let us start estimating the model with the maximum likelihood technique* (Section [3.7.2](#487667_2_En_3_Chapter.xhtml_Sec15)*). The results are reported in this table:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *λ* | *0.072404* | *0.093996* | *0.77029* | *0.44113* |
| *ρ* | *0.52612* | *0.1141* | *4.611* | *4.0068e-06**** |
| *Intercept* | *38.2472606* | *6.0539170* | *6.3178* | 2.654e-10*** |
| *CRIM* | *0.1164539* | *0.0325364* | *−3.5792* | *0.0003447**** |
| *RM* | *3.8363958* | *0.4074820* | *9.4149* |  < *2.2e-16**** |
| *INDUS* | *−0.0069422* | *0.0617867* | *−0.1124* | *0.9105396* |
| *NOX* | *−19.4589672* | *4.1417000* | *−4.6983* | *2.623e-06**** |
| *AGE* | *−0.0177129* | *0.0140407* | *−1.2615* | *0.2071146* |
| *DIS* | *−1.4637506* | *0.2609413* | *−5.6095* | *2.029e-08**** |
| *RAD* | *0.3216872* | *0.0726696* | *4.4267* | *9.568e-06**** |
| *PTRATIO* | *−1.0251807* | *0.1379809* | *−7.4299* | *1.088e-13**** |
| *B* | *0.0098786* | *0.0026440* | *3.7362* | *0.0001868**** |
| *LSTAT* | *−0.5162812* | *0.0496707* | *−10.3941* |  < *2.2e-16**** |
| *TAX* | *−0.0112292* | *0.0038528* | *−2.9145* | *0.0035622**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

| *ρ = 0.52612* | *LR-test = 26.375 (p-value = 1.8734e-06***)* |   |
| *AIC = 3022.9* | *BIC = 3086.249* | *JB test = 1085.642 (p-value = 2.2e-16***)* |

*The results are comparable to those of the models estimated in Example* [*3.3*](#487667_2_En_3_Chapter.xhtml_FPar7) *in terms of the significance and of the sign of the variables. The parameter ρ related to the* *residual spatial* *autocorrelation**, is positive and significantly different from zero, while the parameter λ is also positive, but not significantly different from zero. Let us further consider the results related to the same model, but estimated using the Generalized Spatial Two Stages Least Squares technique presented in Sect. *[3.6.3](#487667_2_En_3_Chapter.xhtml_Sec12)*. These results are reported in the following table:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *λ* | *0.1685872* | *0.0824706* | *2.0442* | *0.0409328*** |
| *Intercept* | *33.8711396* | *5.9812413* | *5.6629* | *1.488e-08**** |
| *CRIM* | *−0.1096767* | *0.0329242* | *−3.3312* | *0.0008648**** |
| *RM* | *3.8187552* | *0.4155824* | *9.1889* |  < *2.2e-16**** |
| *INDUS* | *−0.0064382* | *0.0624589* | *−0.1031* | *0.9179000* |
| *NOX* | *−17.1885687* | *4.1399033* | *−4.1519* | *3.297e-05**** |
| *AGE* | *−0.0112438* | *0.0138795* | *−0.8101* | *0.4178827* |
| *DIS* | *−1.3975787* | *0.2282525* | *−6.1229* | *9.186e-10**** |
| *RAD* | *0.3156587* | *0.0713019* | *4.4271* | *9.552e-06**** |
| *PTRATIO* | *−1.0002552* | *0.1384726* | *−7.2235* | *5.067e-13**** |
| *B* | *0.0098127* | *0.0026849* | *3.6548* | *0.0002574**** |
| *LSTAT* | *−0.5195838* | *0.0505312* | *−10.2824* |  < *2.2e-16**** |
| *TAX* | *−0.0110596* | *0.0038402* | *−2.8800* | *0.0039772**** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘’ 1*

*ρ = 0.35868*

*JB test = 1129.996 (p-value = 2.2e-16***)*

*The estimates based on the Two Stages Least Squares substantially confirm the conclusions of the ML estimation both in terms of the sign and the significance of the variables. In particular it is confirmed that the proportion of non-retail business acres per town (INDUS) and the presence of old buildings in the area (AGE) have no significant effects of the house median price. Finally, the significance of the parameter ρ is confirmed. The presence of significant non-normality of the residuals indicates that we should use the GSTSLS method which does not require such hypothesis. Using this alternative estimator, the parameter λ is also significantly different from zero.*

## 3.8 Testing Spatial Autocorrelation Among the Residuals with an Explicit Alternative Hypothesis

In Sect. [2.​3.​4](#487667_2_En_2_Chapter.xhtml) we discussed a testing procedure for the hypothesis of no spatial correlation among the *OLS* regression residuals based on the *I*-Moran statistics (Moran, [1950](#487667_2_En_3_Chapter.xhtml_CR16)). A pitfall of this test statistics is that no alternative hypothesis is explicitly considered to contrast the null of uncorrelation. In this chapter we have introduced some alternative formulations to the classical linear regression model based on various ways of taking into account the spatial dependence that is likely to be observed when dealing with spatial samples. These models can now be considered as explicit alternative hypotheses to the case of uncorrelation in a testing procedure therefore approaching the problem in a more comprehensive way.

When we can explicitly express the alternative hypothesis either in the form of a Spatial Lag of a Spatial Error and a maximum likelihood strategy has been followed in the estimation phase, a Lagrange Multiplier test strategy can be followed (see Sect. [1.​1](#487667_2_En_1_Chapter.xhtml)). Furthermore, for all the spatial models treated in this chapter, a *modified* version of Moran’s *I* statistics can be considered. Both alternatives will be now reviewed in Sects. [3.8.1](#487667_2_En_3_Chapter.xhtml_Sec19) and [3.8.2](#487667_2_En_3_Chapter.xhtml_Sec20), respectively.

### 3.8.1 Testing Spatial Autocorrelation Among the Residuals Using SEM or SLM as Alternatives

To begin, let us consider the general form of a Lagrange Multiplier test (see Eq. ([1.​35](#487667_2_En_1_Chapter.xhtml))):![$$ LM = s(\theta_{0} )^{T} I(\theta_{0} )^{ - 1} s(\theta_{0} ) $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ93.png)(3.91)where θ is a vector of parameters, ![$$s(\theta_{0} ) = \frac{\partial L(\theta )}{{\partial \theta }}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq137.png) is the score function and ![$$I(\theta_{0} ) = E\left[ {\frac{{\partial^{2} L(\theta )}}{{\partial \theta \partial \theta^{T} }}} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq138.png) is the Fisher information matrix associated with the likelihood function ![$$L(\theta )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq139.png) under the null of no spatial correlation.When the alternative hypothesis is specified as a Spatial Error Model the log-likelihood function assumes the expression derived in Eq. ([3.23](#487667_2_En_3_Chapter.xhtml_Equ23)). As a consequence, in this case, Eq. ([3.91](#487667_2_En_3_Chapter.xhtml_Equ93)) assumes the explicit expression:![$$ LM_{SEM} = \frac{{n^{2} }}{{tr\left( {W^{T} W + WW} \right)}}\left[ {\frac{{\hat{\varepsilon }^{T} W\hat{\varepsilon }}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }}}} \right]^{2} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ94.png)(3.92)which is simply the square of the *I*-Moran test as demonstrated by Burridge (1980). So, using Moran’s *I* or *LM* test will lead to the same inferential conclusions.Conversely, in case the alternative hypothesis is specified in the form of the Spatial Lag Model, the log-likelihood is specified in Eq. ([3.52](#487667_2_En_3_Chapter.xhtml_Equ54)) and so Eq. ([3.86](#487667_2_En_3_Chapter.xhtml_Equ88)) becomes:![$$ LM_{LAG} = \frac{{n^{2} }}{Q}\left[ {\frac{{\hat{\varepsilon }^{T} Wy}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }}}} \right]^{2} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ95.png)(3.93)with ![$$Q = \left( {WX\hat{\beta }} \right)^{T} \left( {I - M_{x} } \right)\frac{{WX\hat{\beta }}}{{\hat{\sigma }_{\varepsilon }^{2} }} + T$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq140.png), ![$$M_{x} = X\left( {X^{T} X} \right)X^{T}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq141.png), ![$$T = tr\left( {W^{T} W + WW} \right)$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq142.png) and with ![$$\hat{\beta }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq143.png) and ![$$\hat{\sigma }_{\varepsilon }^{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq144.png) denoting the maximum likelihood estimators of the corresponding parameters of Eq. ([3.45](#487667_2_En_3_Chapter.xhtml_Equ47)). Sometimes a further alternative hypothesis is considered with an error structure that follows a Spatial Autoregressive and Moving Average structure. However, a detailed review of this alternative is not presented here. Both ![$$LM_{SEM}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq145.png) and ![$$LM_{LAG}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq146.png) are asymptotically distributed, under the null, as a ![$$\chi^{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq147.png) with 1 degree of freedom. However the two test statistics are not independent on one another so that one can only test the alternative hypothesis that the errors follow a SEM model assuming that there is not a spatial lag component and vice versa. For this reason Anselin et al. ([1996](#487667_2_En_3_Chapter.xhtml_CR2)) proposed a robust version of both tests which can be expressed as:![$$ RLM_{SEM} = \frac{1}{T(1 - TQ)}\left[ {\frac{{n\hat{\varepsilon }^{T} W\hat{\varepsilon }}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }}} - TQ^{ - 1} \frac{{n\hat{\varepsilon }^{T} Wy}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }}}} \right]^{2} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ96.png)(3.94)for the alternative hypothesis of a Spatial Error Model and respectively:![$$ RLM_{LAG} = \frac{1}{Q - T}\left[ {\frac{{n\hat{\varepsilon }^{T} W\hat{\varepsilon }}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }}} - \frac{{n\hat{\varepsilon }^{T} Wy}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }}}} \right]^{2} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ97.png)(3.95)using the Spatial Lag model as an alternative.

### 3.8.2 Testing Spatial Autocorrelation Among the Residuals Using a Spatial Models as an Alternative: The Modified Moran’s I Test

In Sect. [2.​2](#487667_2_En_2_Chapter.xhtml) we considered the statistic introduced by Moran ([1950](#487667_2_En_3_Chapter.xhtml_CR16)) and studied by Cliff and Ord ([1972](#487667_2_En_3_Chapter.xhtml_CR5)) to test the hypothesis of no spatial correlation among regression residuals. The statistic is reported here again for convenience of the reader:

![$$ I = \frac{{n\hat{\varepsilon }^{T} W\hat{\varepsilon }}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }[\sum\nolimits_{i} {\sum\nolimits_{j} {w_{ij} ]} } }} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ98.png)(3.96)![$$\hat{\varepsilon }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq148.png) being the model’s residuals. More recently Kelejian and Prucha ([2001](#487667_2_En_3_Chapter.xhtml_CR10)) have criticized this measure arguing that the normalizing factor used by Cliff and Ord ([1972](#487667_2_En_3_Chapter.xhtml_CR5)) to derive its expected value and the variance under the null of no spatial correlation is not theoretically justified. In fact, the denominator of ([3.96](#487667_2_En_3_Chapter.xhtml_Equ98)) represents the estimator of the standard deviation of the quadratic form appearing in the numerator and this can be proved to be inconsistent. For this reason, they proposed a different normalizing factor that removes this inconsistency and achieves the aim of normalizing the variance to unity. The alternative *Moran* test, in general, assumes the following expression (see Kelejian & Prucha, [2001](#487667_2_En_3_Chapter.xhtml_CR10)):![$$ \overline{I} = \frac{{\hat{\varepsilon }^{T} W\hat{\varepsilon }}}{{\tilde{\sigma }^{2} }} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ99.png)(3.97)with ![$$\tilde{\sigma }^{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq149.png) a normalizing factor that depends on the particular model chosen as an alternative hypothesis. In particular if the alternative hypothesis is constituted by a Spatial Error model, the normalizing factor assumes the expression:![$$ \tilde{\sigma }^{2} = \frac{{\hat{\varepsilon }^{T} \hat{\varepsilon }\left\{ {tr\left[ {\left( {W^{T} + W} \right)W} \right]} \right\}^{{ - {\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}} }}{n} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ100.png)(3.98)with the term *tr(A)* indicating the trace of matrix *A*, that is the sum of its main diagonal elements. As a consequence the test statistics can be defined as:![$$ \overline{I} = \frac{{n\hat{\varepsilon }^{T} W\hat{\varepsilon }}}{{\hat{\varepsilon }^{T} \hat{\varepsilon }\left\{ {tr\left[ {\left( {W^{T} + W} \right)W} \right]} \right\}^{{ - {\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}} }} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ101.png)(3.99)

The two expressions reported in Eqs. ([3.96](#487667_2_En_3_Chapter.xhtml_Equ98)) and ([3.99](#487667_2_En_3_Chapter.xhtml_Equ101)) coincide if the weight matrix has dichotomous entries (0 and 1) in which case ![$$w_{ij} = w_{ij}^{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq150.png) and, therefore, ![$$\sum\nolimits_{i} {\sum\nolimits_{j} {w_{ij} = } } \left\{ {tr\left[ {\left( {W^{T} + W} \right)W} \right]} \right\}^{{ - {\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq151.png).

In contrast, in the case of a SARAR (1,1) model, the normalizing factor can be derived in the following way. Consider again the two equations of a SARAR model:![$$ y = \lambda Wy + X\beta_{(1)} + WX\beta_{(2)} + u{\text{ = Q}}\delta {\text{ + u}}\;\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ102.png)(3.100)![$$ u = \rho Wu + \varepsilon \;\left| \rho \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ103.png)(3.101)where we now set ![$$Q = \left[ {Z,Wy} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq152.png); ![$$Z = \left[ {X,WX} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq153.png) as usual, ![$$\delta^{T} = \left[ {\beta^{T} ,\rho^{T} } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq154.png) and ![$$\beta^{T} = \left[ {\beta^{T}_{(1)} ,\beta^{T}_{(2)} } \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq155.png) and let us assume again the validity of the assumptions behind the *GMM* procedure described in Sect. [3.4.3](#487667_2_En_3_Chapter.xhtml_Sec7). Consider, further, the Generalized Spatial Two Stages Least Square Estimators derived in Eq. ([3.87](#487667_2_En_3_Chapter.xhtml_Equ89))![$$ \tilde{\delta }_{GS2SLS} = \left[ {\hat{Q}^{*T} Q} \right]\hat{Q}^{*T} y^{*} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ104.png)(3.102)with ![$$\hat{Q}^{*} = H(H^{T} H)^{ - 1} H^{T} Q^{*}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq156.png) and *H* the matrix of instruments ![$$H = \left[ {X,WX,W^{2} X} \right]$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq157.png), and let us further indicate with ![$$\hat{\varepsilon } = y - Q\tilde{\delta }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq158.png) the *GS2SLS* residuals. In order to test the null hypothesis of no spatial correlation among the residuals (that is ρ = 0) against the alternative hypothesis that ρ ≠ 0 Kelejian and Prucha ([2001](#487667_2_En_3_Chapter.xhtml_CR10)) derived the following normalizing factor:![$$ \tilde{\sigma }^{2} = n^{ - 2} \left( {\hat{\varepsilon }^{T} \hat{\varepsilon }} \right)^{2} \left\{ {tr\left[ {\left( {W^{T} + W} \right)W} \right] + \left( {n^{ - 1} \hat{\varepsilon }^{T} \hat{\varepsilon }} \right)\hat{c}^{T} \hat{c}} \right\}^{{{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ105.png)(3.103)that, substituted in Eq. ([3.97](#487667_2_En_3_Chapter.xhtml_Equ99)), leads to the following modification of the *I*-Moran test statistics:![$$ \overline{I} = \frac{{\left( {\hat{\varepsilon }^{T} W\hat{\varepsilon }} \right)}}{{n^{ - 2} \left( {\hat{\varepsilon }^{T} \hat{\varepsilon }} \right)^{2} \left\{ {tr\left[ {\left( {W^{T} + W} \right)W} \right] + \left( {n^{ - 1} \hat{\varepsilon }^{T} \hat{\varepsilon }} \right)\hat{c}^{T} \hat{c}} \right\}^{{{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}} }} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ106.png)(3.104)where, in addition to the previously introduced symbolism, we define ![$$\hat{c} = - H\hat{P}\hat{\alpha }$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq159.png), ![$$\hat{P} = \left( {\frac{{H^{T} H}}{n}} \right)^{ - 1} \frac{{H^{T} \hat{Q}^{*} }}{n}\left( {\frac{{\hat{Q}^{*T} \hat{Q}^{*} }}{n}} \right)^{ - 1}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq160.png) and ![$$\hat{\alpha } = \frac{{\hat{Q}^{*T} (W + W^{T} )\hat{\varepsilon }}}{n}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq161.png). In their contribution Kelejian and Prucha ([2001](#487667_2_En_3_Chapter.xhtml_CR10)) prove that the modified Moran test ![$$\overline{I}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq162.png) converges in distribution to a standardized normal distribution even whena priori the assumption of the normality of the errors is not satisfied. Even if in large samples ![$$\overline{I}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq163.png) is *N(0,1),* in small samples its expected value and variance can be different. Their formal expressions are derived in the quoted paper by Kelejian and Prucha ([2001](#487667_2_En_3_Chapter.xhtml_CR10)).Example 3.6 Phillips curve (continued)*Let us consider again* *the Phillips curve* *estimated for the 20 Italian regions already discussed in Example* 2.4*. The OLS estimation leads to the model* ![$$\Delta unempl = - 9.827 + 8.746\Delta prices$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq164.png) *and the Moran* *test* *(0.3212607) on the regression residuals (based on a contiguity-based W matrix) was judged not significantly different from zero at 94%. As we know, Moran’s I test does not have and explicit alternative hypothesis. Let us now test the hypothesis of no spatial correlation in the residuals using the Spatial Lag and the Spatial Error as explicit alternatives to the hypothesis of no residual spatial dependence. The results obtained are reported below together with their robust versions.*

| *Test statistic* | *Test value* | *p-value* |
| --- | --- | --- |
| *LM*[*ERR*] | *2.8633* | *0.0906235* |
| *LM*[*LAG*] | *12.7722* | *0.0003518**** |
| *RLM*[*ERR*] | *1.7170* | *0.1900785* |
| *RLM*[*LAG*] | *11.6260* | *9.0006504**** |

*The table clearly reveals that, if contrasted with the Spatial Error model (as expected by the equivalence demonstrated by Burridge, 1980), the LM test confirms the finding of the Moran’s I test in detecting non-significant residual spatial correlation. However, if contrasted with a Spatial Lag model the hypothesis of error spatial independence cannot be accepted. The robust versions of the two tests substantially confirm these findings.*

## 3.9 Interpretation of the Parameters in Spatial Econometric Models

In a standard linear regression model the regression parameters have an easy interpretation in that they represent the partial derivative of the dependent variable *y* with respect to the independent variables:![$$ \beta_{i} = \frac{\partial }{{\partial X_{i} }}y_{i} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ107.png)(3.105)

They can therefore be straightforwardly interpreted as the variation induced on variable *y* of a unitary increase in the single independent variable *X*[i].

However, in the spatial econometric models presented in this chapter the interpretation of the parameters is less immediate and requires some clarifications. In fact, a variation of variable *X* observed in location *i* has not only an effect on the value of variable *y* in the same location, but also on variable *y* observed in other locations. Consider, for instance, the Okun’s law curve model presented in Example [2.​3](#487667_2_En_2_Chapter.xhtml). The model forecasts that an increase in the level of GDP produces a decrease in the level of unemployment. Consider also, for simplicity, a Spatial Lag model. The model can be expressed as follows:![$$ \Delta unempl_{i} = \beta_{0} + \beta_{1} \Delta GDP_{i} + \lambda \sum\limits_{j = 1}^{n} {w_{ij} \Delta unempl_{j} } $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ108.png)(3.106)In this case, an increase in the *GDP* in region *i* produces as an immediate effect, a decrease of the level of unemployment in that region. However, given that the spatial autoregressive mechanism considered in this framework, the variation of the level of unemployment in region *i*, produces also an effect on level of unemployment in other neighboring regions so that all impacts have to be evaluated simultaneously. This topic has been treated in the literature by Kelejian et al. ([2006](#487667_2_En_3_Chapter.xhtml_CR12)) and LeSage and Pace ([2009](#487667_2_En_3_Chapter.xhtml_CR15)) among the others. The formal solution to the problem consists in evaluating the partial derivative ([3.105](#487667_2_En_3_Chapter.xhtml_Equ107)) in each specific model. Consider, for example, the case of the Spatial Lag model:![$$ y = \lambda Wy + X\beta + u\;\left| \lambda \right| &lt; 1 $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ109.png)(3.107)that can also be written in the reduced form as:![$$ y = (I - \lambda W)^{ - 1} X\beta + (I - \lambda W)^{ - 1} u $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ110.png)(3.108)so that:![$$ E(y) = (I - \lambda W)^{ - 1} X\beta $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ111.png)(3.109)The impact of each variable *X* on *y* can then be described through the partial derivatives ![$$\frac{\partial E(y)}{{\partial X}}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq165.png) that can be arranged in the following matrix:![$$ \frac{\partial E(y)}{{\partial X}} = S = \left[ {\begin{array}{*{20}c} {\frac{{\partial E(y_{1} )}}{{\partial X_{1} }}} &amp; {...} &amp; {\frac{{\partial E(y_{i} )}}{{\partial X_{n} }}} \\ {...} &amp; {...} &amp; {...} \\ {\frac{{\partial E(y_{n} )}}{{\partial X_{1} }}} &amp; {...} &amp; {\frac{{\partial E(y_{n} )}}{{\partial X_{n} }}} \\ \end{array} } \right] $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ112.png)(3.110)whose single entry is defined as:![$$ s_{ij} = \frac{{\partial E(y_{i} )}}{{\partial X_{j} }} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ113.png)(3.111)

On this basis LeSage and Pace ([2009](#487667_2_En_3_Chapter.xhtml_CR15)) suggested the following impact measures that can be calculated for each independent variable *X* included in the model:

1\. A global measure, termed *Average* *Direct Impact*. This measure refers to the average total impact of a change in *X*[*i*] on *y*[*i*] for each observation, that is simply the average of all diagonal entries in matrix *S*:![$$ ADI = n^{ - 1} tr(S) = n^{ - 1} \sum\limits_{i = 1}^{n} {\frac{{\partial E(y_{i} )}}{{\partial X_{i} }}} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ114.png)(3.112)2\. A measure related to the impact produced on one single observation by all other observations, termed *Average Total Impact* *To* an observation. For each observation this is calculated as the sum of the *i*-th row of matrix *S*:![$$ ATIT_{j} = n^{ - 1} \sum\limits_{i = 1}^{n} {s_{ij} } = n^{ - 1} \sum\limits_{i = 1}^{n} {\frac{{\partial E(y_{i} )}}{{\partial X_{j} }}} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ115.png)(3.113)3\. A measure related to the impact produced by one single observation on all other observations, termed *Average Total Impact* *From* an observation. For each observation this is calculated as the sum of the *j*-th column of matrix *S*:![$$ ATIF_{i} = n^{ - 1} \sum\limits_{j = 1}^{n} {s_{ij} } = n^{ - 1} \sum\limits_{j = 1}^{n} {\frac{{\partial E(y_{i} )}}{{\partial X_{j} }}} $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ116.png)(3.114)4\. A global measure of the average impact obtained from the two preceding measures:![$$ ATI = n^{ - 1} i^{T} Si = n^{ - 1} \sum\limits_{j = 1}^{n} {ATIT_{i} } = n^{ - 1} \sum\limits_{j = 1}^{n} {ATIF_{j} } $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ117.png)(3.115)which is basically the average of all entries of matrix *S.*5\. A measure of the average indirect impact obtained as the difference between ATI and ADI:![$$ AII = ATI - ADI $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_Equ118.png)(3.116)which is basically the average of all off-diagonal entries of matrix *S.*

Measures of relative impact for a general *SARAR* model can be similarly obtained by substituting in Eq. ([3.108](#487667_2_En_3_Chapter.xhtml_Equ110)) the appropriate reduced form expressions.

In order to derive the significance of the various impact measures we can follow different methods. These methods include (a) the estimating equation approach (the Pierce method; see Pierce, [1982](#487667_2_En_3_Chapter.xhtml_CR17)), (b) the classical delta method (Doob, [1935](#487667_2_En_3_Chapter.xhtml_CR6)), and (b) the simulation method suggested by LeSage and Pace ([2009](#487667_2_En_3_Chapter.xhtml_CR15)). Arbia et al. ([2020](#487667_2_En_3_Chapter.xhtml_CR4)) provide simple expressions for the variance of various impact measures for each method and investigate the finite sample properties of these three methods using Monte Carlo simulation. Results are not univocal. Indeed, concerning the ADI, Arbia et al. ([2020](#487667_2_En_3_Chapter.xhtml_CR4)) show that the three methods display very similar finite sample properties and, in this sense, the Pierce and delta methods should be preferred with the aim of reducing the computational burden connected with the simulation method and to overcome some of its drawbacks. However, in the case of AII and ATI measures, the Monte Carlo experiments show that the delta and the simulation methods outperform the Pierce method, so that the preferred approach appears to be the delta method.

Example 3.6 Okun’s law in Italy (continued)*As an illustration of the impact measures described in the last section, let us consider again* *the Okun’s law**in the 20 Italian regions described in Example* [*2.3*](#487667_2_En_2_Chapter.xhtml) *in Chapter* [*2*](#487667_2_En_2_Chapter.xhtml). *In Example* [*2.3*](#487667_2_En_2_Chapter.xhtml) *we estimated the model with a simple OLS estimator neglecting spatial effects, but we observed a significant residual correlation. Now, on the basis of the same W matrix used to calculate Moran’s I in Example 2.3 (that is based on mere adjacency between regions corrected for the islands), let us re-estimate the model as a Spatial Lag and let us compute the impact measures described in Sect. *[3.8](#487667_2_En_3_Chapter.xhtml_Sec18)*. The results are reported in the following table together with those based on OLS for the sake of comparison.*

|   | *OLS* | *Spatial Lag Model* |
| --- | --- | --- |
| *Intercept* | *10.971 **** | *3.12275 **** |
| *GDP* | *−3.326 **** | *−1.13532 **** |
| *λ* | *–* | *0.7476 **** |
| *ADI* | *–* | *−1.542448* |
| *AII* | *–* | *−2.95571* |
| *ATI* | *–* | *−4.498159* |

*In the OLS framework the interpretation is straightforward: if we observe an increase of 1 unit in the GDP in one region we expect a decrease of −3–326 units in the unemployment of the same region. Within the Spatial Lag framework it would be wrong to interpret the regression slope in the same way. The “direct” effect of increasing the GDP of 1 unit is NOT a decrease of 1.13532 units of unemployment, but rather a decrease of 1,542,448 (see ADI in the Table). Furthermore, given the presence of “indirect” effects produced by* *the spillover* *of the increase of GDP from one region to all other regions (which is connatural with the Spatial Lag mechanism), an increase on 1 unit of GDP in one region produces a “total” impact that, on the average, is a reduction of 4.498159 units of* *unemployment (ATI**). Thus the impact is greater if we consider a Spatial Lag model in place of the traditional a-spatial model due to the mechanism of geographical transmission which is incorporated in the former.*

## 3.10 Estimating Linear Spatial Models with R

All the R commands related to the procedures described in this chapter are contained in the library spatialreg. All the commands are very similar to the standard commands for regressions described in Sect. [1.​4](#487667_2_En_1_Chapter.xhtml) and are very straightforward to apply. In all cases we assume that we want to estimate the basic model ![$$y = \beta_{0} + \beta_{1} x + \beta_{2} z + \varepsilon$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq166.png) (with the relevant addition of a spatial lag or a spatial error or both) using a weight matrix ***W*** which is generated by one of the procedures described in Sect. [2.​3](#487667_2_En_2_Chapter.xhtml). We also assume that the observations of the variables y, *x* and *z* are stored in a file called filename. If the data are stored in the active R session all the options including this specification can be omitted. Once a model (say model) is estimated, a summary of the estimation output can be obtained, as usual, typing:

> summary(model)

To start, if we want to estimate the parameters of a **purely autoregressive** model, the command:

> model0<-spautolm(X~1 , data=filename, listw=W)

provides the ML solution to the estimation problem.

If we want to estimate the **SLX** model where only the independent variables are spatially lagged (Sect. [3.6](#487667_2_En_3_Chapter.xhtml_Sec12)), we use the following command:

 > model1 < - lmSLX(formula = y ~ x + z, data = filename, listw = W, type = ”mixed”).

If we want estimate a **Spatial Error** Model via the Maximum Likelihood (**ML**) criterion (Sect. [3.4.2](#487667_2_En_3_Chapter.xhtml_Sec6)) use the command.

> model2<-errorsarlm(formula= y~x + z, data=filename, listw=W)

Conversely, to estimate the Spatial Error model by the Feasible Generalized Least Squares **(GLS)** procedure (Sect. [3.4.3](#487667_2_En_3_Chapter.xhtml_Sec7)) use, instead, the command:

> model3<-GMerrorsar (formula= y~x + z, data=filename, listw=W)

When dealing with a **Spatial** **Lag** Model, if we wish to employ the **ML** method (Sect. [3.5.2](#487667_2_En_3_Chapter.xhtml_Sec10)), use the command:

> model4<-lagsarlm(formula= y~x+z, data=filename, listw=W)

If to the previous command we also add the option type = ”mixed”, we consider the case **Spatial Durbin Model** (Sect. [3.6](#487667_2_En_3_Chapter.xhtml_Sec12)).

 > model5 < - lagsarlm(formula = y ~ x + z, data = filename, listw = W, type = ”mixed”).

If we opt for a different estimator and we wish to estimate the **Spatial** **Lag** model with the Two stages Least Squares (**2SLS**) estimator (Sect. [3.5.3](#487667_2_En_3_Chapter.xhtml_Sec11)) we use the following command:

> model6<-stsls (formula= y~x+z, data=filename, listw=W)

Finally, to estimate the parameters of a **SARAR** model by **ML** (Section [3.7.2](#487667_2_En_3_Chapter.xhtml_Sec15)) use the command:

> model7<-sacsarlm(formula= y~x+z, data=filename, listw=W)

and to estimate the same model using the Generalized Spatial Two Stages Least Squares (**GS2SLS)** method (Section 3.6.3) type the command:

> model8 <- gstsls(Y~X+Z, listw = w)

For the calculation the autocorrelation test for residuals of a regression specifying the alternative hypothesis we need the library spdep and we use the command:

>lm.LMtest(Model1, listw=W, test=”all”)

through which we calculate the *LM* test using the Spatial Error or the Spatial Lag model as alternatives (![$$LM_{SEM}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq167.png) and ![$$LM_{LAG}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq168.png) in Sect. [3.7](#487667_2_En_3_Chapter.xhtml_Sec13)), their robust versions (![$$RLM_{SEM}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq169.png) and ![$$RLM_{LAG}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq170.png)) and the modified Moran’s *I* test (![$$I_{n}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq171.png)).

Notice that, if we have estimated a Spatial Lag model and we want to test if there is still a residual spatial autocorrelation an LM test procedure appears by default in the output of the lagsarlm procedure with no additional commands.

Finally, for the computation of the **impact measures** described in Sect. [3.8](#487667_2_En_3_Chapter.xhtml_Sec18), the spatialreg library contains a command with reference to the Spatial Lag model and the Spatial Durbin model. If such models have been estimated (say model3) and we have available a matrix *W* used in the estimation process, we can obtain the impact measures by typing the command:

> impact <- impacts(model3, listw = W)

Where model 3 is derived using either the lagsarm or the lmSLX commands described above. To derive the significance of the various impact measures the package spatialreg contains the procedure based on simulation proposed by LeSage and Pace ([2009](#487667_2_En_3_Chapter.xhtml_CR15)) for spatial lag, spatial Durbin and SLX models. To implement the method, use the following augmented syntax for the command impact:

>impact<- impacts(model3, tr=trMatc, R=1000)

where trMatc is a vector of traces of the powers of the weight matrix used and R (not to be confused with the name of the software!) is the number of iterations considered in the MCMC simulation.

In contrast the language R does not yet contain any procedure to implement the two methods suggested more recently by Arbia et al. ([2020](#487667_2_En_3_Chapter.xhtml_CR4)), namely: the Pierce’s and the delta methods discussed in Sect. [3.9](#487667_2_En_3_Chapter.xhtml_Sec21).

## 3.11 Estimating Linear Spatial Models with STATA

In this section we will describe the commands to estimate the spatial models presented in this chapter using the commercial software STATA ©. We will show how to estimate the basic model ![$$y = \beta_{0} + \beta_{1} x + \beta_{2} z + \varepsilon$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq172.png) with addition of spatial lag, spatial error, both (SARAR) or SDM. In all procedures we will use a weight matrix ***W*** generated by one of the procedures described in Chapter [2](#487667_2_En_2_Chapter.xhtml). The matrix should be imported as a spmatrix object (for Sp commands) or stored in the working directory in .dta format to be imported by spmat or spatwmat commands (for estimation performed by spreg, spivreg, spatreg).

In the recent versions, STATA provides the set of Sp commands, which fulfill most of the current spatial methodology. Working with this set of Sp commands starts with stating that the data are spatial and specifying the id variable:

spset id

The spatial weighting matrix should be created or imported as a spmatrix object (described in the previous chapter). Estimating the spatial regression models is performed with the set of spregress commands. The Spatial Autoregessive model (SAR) is estimated by the command:

spregress y x z, gs2sls dvarlag(W)

The Spatial Error model (SEM) is estimated by the command:

spregress y x z, gs2sls errorlag(W)

The SARAR model is estimated by:

spregress y x z, gs2sls dvarlag(W) errorlag(W)

The Spatial Durbin model (SDM) is estimated by adding an option ivarlag:

spregress y x z, gs2sls dvarlag(W) errorlag(W) ivarlag(W: x z)

The commands perform a generalized spatial two stage least-squares estimation. In case of ML estimation the option gs2sls should be replaced by ml.

To calculate the total, direct and indirect impacts we can type the following command after the estimation of each spatial regression model:

estat impact

For the calculation of the Moran test for spatial correlation among the residuals use the command:

estat moran

Cross-sectional spatial econometric models can also be estimated with the help of commands spreg, spivreg, spatreg and others. Let us introduce the use of the command spreg for the estimation of the spatial autoregressive model with additional spatial autoregressive disturbances (SARAR model). The command allows to use both maximum likelihood and GS2SLS estimator.

Before estimating a regression, we should import the spatial weighting matrix as a spmat object after opening the .dta file with the weights:

use "w_id.dta"spmat dta W var*, id(id) replace normalize(row)

The .dta file should contain an id variable. var* specifies the columns containing the spatial weights. To perform the estimation type.

search spreg

and install the spreg package. To estimate the SARAR via ML estimator type:

spreg ml y x z, id(id) dlmat(W) elmat(W)

In contrast, to estimate the SARAR by GS2SLS estimator type:

spreg gs2sls y x z, id(id) dlmat(W) elmat(W)

The options dlmat() and elmat() specify the weighting matrices to be used in spatial lag and spatial errors respectively. The option id() specifies the unique identifier for the observation.

The command spivreg also allows to estimate SAR, SEM and SARAR models by the generalized spatial two stage least squares (GS2SLS) approach:

ssc install st0293spivreg y x z, dl(W) id(id)spivreg y x z, el(W) id(id)spivreg y x z, dl(W) el(W) id(id)

The options dl(W) and el(W) specify the spmat object, that contain the spatial weighting matrix W. The spivreg command allows to calculate the impacts:

estat impact

The command spatreg allows to estimate SAR and SEM models by the maximum likelihood approach:

spatreg y x z, weights(W) eigenval(E) model(lag)spatreg y x z, weights(W) eigenval(E) model(error)

The options weights(W) and eigenval(E) specify the spatial weighting matrix and eigenvalues, imported by the following spatwmat command:

spatwmat using “w.dta", name(W)standardize eigenval(E)

## 3.12 Estimating Linear Spatial Models with Python

All the Python commands for running spatial regressions are very similar to the standard commands described for the R package and are very straightforward to apply. In all cases we assume that we want to estimate the basic model (with the relevant addition of a spatial lag or a spatial error or both) using a weight matrix W which is generated by one of the procedures described in Sect. [2](#487667_2_En_2_Chapter.xhtml)[.​3](https://doi.org/10.1007/978-3-031-57182-4_). We also assume that the parameter y refers to an nx1 array which represents the dependent variable. Meanwhile, x is a two-dimensional array consisting of n rows, with each column corresponding to an independent (exogenous) variable, excluding any constants. These parameters are crucial components for the correct use of all the models and should be formatted correctly as detailed in Sect. [2.​](#487667_2_En_2_Chapter.xhtml)[3](https://doi.org/10.1007/978-3-031-57182-4_). Moreover, for all models, it is possible to specify the names of the variables, weights and dataset (with parameters name_y, name_x, name_w, name_ds) to have a more comprehensive summary of the model, similarly to what we obtain using R.

For all the procedures that we will describe it is necessary to invoke preliminarily the following library:

import libpysalimport spreg

If we want to estimate a **Spatial Error** **Model** via the **Maximum Likelihood** (ML) criterion (Sect. [3.4.2](#487667_2_En_3_Chapter.xhtml_Sec6)) use the command.

spreg.ML_Error(y,x,w)

Conversely, to estimate the **Spatial Error** model by the **Feasible Generalized Least Squares** (GLS) procedure (Sect. [3.4.3](#487667_2_En_3_Chapter.xhtml_Sec7)) we have to use, instead, the command:

spreg.GM_Error(y,x,w)

When dealing with a **Spatial** **Lag** **Model**, if we wish to employ the **ML** method, use the command:

spreg.ML_Lag(y,x,w)

In contrast, if we want to estimate the **Spatial** **Lag** model with the **Two stages Least Squares** (2SLS) estimator use the command:

spreg.GM_Lag(y,x,z,w)

Finally, in order to estimate the parameters of a **SARAR** model by **ML** we can use the command:

spreg.GM_Combo(y, x, z, w)

and to estimate the same model using the **Generalized Spatial Two Stages Least Squares** (GS2SLS) type the command:

spreg.TSLS(y, x, z, w)

It is possible to perform diagnostics test for the presence of remaining spatial autocorrelation in the residuals of an OLS model. With the test parameter, we run all the LM tests in the residuals. As seen in this chapter there are five possible tests available, namely: (i) LM test using the Spatial Error or (ii) the Spatial Lag model as alternatives, (iii) and (iv) their robust versions and the (v) modified Moran’s I test. Given a model stored in the variable “model”, all of them can be calculated with the following commands:

lms = spreg.LMtests(model, w, tests='all')Key Terms and Concepts Introduced

*   Spatial Autocorrelation

*   Pure spatial autoregression

*   Spatial Error model

*   Spatial Lag model

*   Spatial Durbin model

*   Spatial AutoRegressive with AutoRegressive error model (SARAR)

*   Lagged independent variables model

*   Maximum Likelihood solution for Spatial Error model estimation

*   Ord’s decomposition

*   Feasible Generalized Least Squares solution for Spatial Error model estimation

*   Generalized Method of Moments estimation

*   Maximum Likelihood solution for Spatial Lag model estimation

*   Two Stages Least Squares solution for Spatial Lag model estimation

*   Maximum Likelihood solution for SARAR model estimation

*   Generalized Spatial Two Stages Least Squares solution for SARAR model estimation

*   Lee Instrumental Variable estimators

*   Cochrane-Orcutt transformation

*   Best Feasible Generalized Spatial Two Stages Least Squares estimators

*   Rao’s score test (Lagrange Multiplier) for regression residuals with spatially lagged variables

*   Robust Lagrange Multiplier test

*   Modified Moran’s I test

*   Impact measures

Questions

1.  1.

    What is a major limitation of using the *I*-Moran statistics in testing the hypothesis of no spatial autocorrelation among the regression residuals ? How can this limitation be addressed ? What alternative tests are available ?

2.  2.

    What are the relative advantages and weaknesses of employing a maximum likelihood strategy and a Generalized Least Squares strategy in estimating a SARAR model ?

3.  3.

    In what sense the procedure described in Sect. [3.4.3](#487667_2_En_3_Chapter.xhtml_Sec7) is described as “feasible” ?

4.  4.

    Why is it necessary within the Feasible GLS to consider a method of moments procedure ?

5.  5.

    What are the circumstances under which the Spatial Durbin should be preferred?

6.  6.

    What is the difference between the SDM and the SLX model?

7.  7.

    How can we define a Cochrane-Orcutt transformation in space? How can this transformation help in the process of model estimation?

8.  8.

    What is the aim of Ord’s decomposition?

9.  9.

    Why we can use the Moran’s I instead of a Lagrange Multiplier test for spatial dependence obtaining the same inferential conclusions?

10.  10.

    Why do we need to consider the robust versions of the Lagrange multiplier tests of spatial dependence?

Exercises

**Exercise 3.1** The following map reports the boundaries of the 27 countries that were the members of the European Union in July 2012.

![](images/487667_2_En_3_Chapter/487667_2_En_3_Figd_HTML.png)

A map of Europe in gradient shades for non-E U country and E U country on 1 July, 2022\. Some E U countries include Italy, Spain, France, Germany, Sweden, Romania, Poland, and Portugal. Some non-E U countries include Norway, Iceland, Albania, and Montenegro.

Using the procedure illustrated in Sect. [2.​3.​2](#487667_2_En_2_Chapter.xhtml), prepare a.GAL file and build up the row-standardized *W* matrix with the criterion of adjacency (join the island to the closest country, i.e. Ireland to UK, UK to France, Malta to Italy and Cyprus to Greece. Also join Finland to Estonia and Denmark to Sweden). The table here below reports the data related to the per-capita growth of the Gross Domestic Product in the period 2010–2011 and the percentage of *GDP* devoted to education in 2009.

| Country code | Country | % Expenses education 2009 | Growth 2010–2011 | Country code | Country | % Expenses education 2009 | Growth 2010–2011 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BE | Belgium | 42 | 1.046931408 | AT | Austria | 23.5 | 1.057823 |
| BG | Bulgaria | 27.9 | 1.058252427 | PL | Poland | 32.8 | 0.992958 |
| CZ | Czech Republic | 17.5 | 1.041237113 | PT | Portugal | 21.1 | 1.037234 |
| DK | Denmark | 40.7 | 1.072413793 | RO | Romania | 16.8 | 1.054054 |
| DE | Germany | 29.4 | 1.074074074 | SI | Slovenia | 31.6 | 1.118227 |
| EE | Estonia | 35.9 | 1.170068027 | SK | Slovakia | 17.6 | 1.05848 |
| IE | Ireland | 48.9 | 1.09 | FI | Finland | 45.9 | 1.107807 |
| ES | Spain | 39.4 | 1.070247934 | SE | Sweden | 43.9 | 1.099291 |
| FR | France | 43.2 | 1.04296875 | UK | United Kingdom | 41.5 | 1.084615 |
| IT | Italy | 19 | 1.069672131 | EL | Greece | 26.5 | 1.045249 |
| CY | Cyprus | 44.7 | 1.059574468 | LU | Luxembourg | 46.6 | 1.098333 |
| LT | Lithuania | 40.6 | 1.191176471 | LV | Latvia | 30.1 | 1.149606 |
| HU | Hungary | 23.9 | 1.045751634 | MT | Malta | 21 | 1.020202 |
| NL | Netherlands | 40.5 | 1.083870968 |   |   |   |   |

Test the hypothesis that growth is fostered by education. Since we can conjecture that the expenses for education present some spatial pattern, in principle we can also include the lagged values of the variable education among the regressors. Using a maximum likelihood strategy, start estimating a SARAR model and then, on the basis of the results obtained, choose the best model between the Spatial Lag, the Spatial Error and the complete SARAR.

**Exercise 3.2** Show that a Spatial Error model ![$$y_{i} = \beta X_{i} + u_{i} { ;}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq173.png)![$$u_{i} = \rho \frac{{\sum\limits_{i = 1}^{n} {w_{ij} u_{i} } }}{{\sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {w_{ij} } } }} + \varepsilon_{i} { ;} \, \left| \rho \right| &lt; 1$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq174.png); ![$$\varepsilon_{i} {\text{ n}}.i.d \, N(0,\sigma_{\varepsilon }^{2} ) \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq175.png) can be expressed as a Spatial Lag model with additional spatially lagged independent variable. Explain why, even if the error term ![$$\varepsilon \, $$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq176.png) is “well-behaved”, the OLS criterion does not provide reliable estimators for the unknown parameters.

**Exercise 3.3** Show that in the Spatial Error model, if the spatial correlation parameter ![$$\rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq177.png) and the error variance ![$$\sigma_{\varepsilon }^{2}$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq178.png) are both known, the *ML* estimators of β coincide with the *GLS* estimators. Derive the explicit expression of the GLS solution and of their error variances.

**Exercise 3.4** Show that a Spatial Lag model ![$$y_{i} = \lambda \frac{{\sum\limits_{i = 1}^{n} {w_{ij} y_{i} } }}{{\sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {w_{ij} } } }} + \beta X_{i} + u_{i} {; }\left| \lambda \right| &lt; 1;$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq179.png)![$$u_{i} \left| X \right. \approx i.i.d.N(0,\sigma_{u}^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq180.png) can be expressed as a pure autoregression of the independent variable *y* with a (non-zero mean) error term which incorporates the (non-stochastic) independent variable.

**Exercise 3.5** Consider the SARAR model:

![$$y_{i} = \lambda \frac{{\sum\limits_{i = 1}^{n} {w_{ij} y_{i} } }}{{\sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {w_{ij} } } }} + u_{i} {; }\left| \lambda \right| &lt; 1;$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq181.png)![$$u_{i} = \rho \frac{{\sum\limits_{i = 1}^{n} {w_{ij} u_{i} } }}{{\sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {w_{ij} } } }} + \varepsilon_{i} { ;} \, \left| \rho \right| &lt; 1$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq182.png)![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq183.png) and consider the case of ![$$\lambda = - \rho$$](images/487667_2_En_3_Chapter/487667_2_En_3_Chapter_TeX_IEq184.png). Show that in this case the model reduces to a particular case of a Spatial Lag model, discuss the parameter space and comment on the form of the *W* matrix. Then derive the variance–covariance matrix of *y* and the associated likelihood function.

**Exercise 3.6** Consider again the dataset discussed in Examples [3.3](#487667_2_En_3_Chapter.xhtml_FPar7) and [3.4](#487667_2_En_3_Chapter.xhtml_FPar8) related to the determinant of the median house price observed in 506 Boston area census tracts. To download the dataset type:

>data(boston)

Estimate the model used in Example [3.3](#487667_2_En_3_Chapter.xhtml_FPar7) and [3.4](#487667_2_En_3_Chapter.xhtml_FPar8), but specifying the spatial component in the Spatial Error form. Use both the maximum likelihood and the Feasible GLS procedure. Compare the results obtained with those presented in Examples [3.3](#487667_2_En_3_Chapter.xhtml_FPar7) and [3.4](#487667_2_En_3_Chapter.xhtml_FPar8).

**Exercise 3.7** Repeat Exercise 3.6, but specifying the model as a SDM.

© The Author(s), under exclusive license to Springer Nature Switzerland AG 2024G. ArbiaA Primer for Spatial EconometricsPalgrave Texts in Econometrics[https://doi.org/10.1007/978-3-031-57182-4_4](https://doi.org/10.1007/978-3-031-57182-4_4)

# 4. Further Topics in Spatial Econometrics

Giuseppe Arbia^([1](#487667_2_En_4_Chapter.xhtml_Aff5) [ ](#487667_2_En_4_Chapter.xhtml_ContactOfAuthor2))(1)Catholic University of the Sacred Heart, Rome, ItalyGiuseppe ArbiaEmail: [giuseppe.arbia@unicatt.it](mailto:giuseppe.arbia@unicatt.it)

This chapter discusses some advanced special topics in spatial econometrics that have recently been introduced in the literature. The primary purpose is to make the reader knowledgeable about a set of techniques that represent the evolution of those presented in Chapter [3](#487667_2_En_3_Chapter.xhtml) and that constitute an essential part of the skill set required currently by spatial econometricians. These methods have the potential for tremendous impact in analyzing real problems in many scientific fields. In particular, Sect. [4.1](#487667_2_En_4_Chapter.xhtml_Sec1) discusses the case of non-constant innovation variances (heteroscedastic models), Sect. [4.2](#487667_2_En_4_Chapter.xhtml_Sec5) refers to the case where the dependent variable assumes a discrete (in particular a binary) form, Sect. [4.3](#487667_2_En_4_Chapter.xhtml_Sec18) contains some of the modeling strategies in the field of diachronic spatial econometric models estimated on panel data, Sect. [4.4](#487667_2_En_4_Chapter.xhtml_Sec33) discusses regression models that are non-stationary in the geographical space, Sect. [4.5](#487667_2_En_4_Chapter.xhtml_Sec37) presents the developments necessary to deal with non-deterministic weighting matrices and, finally, Sect. [4.6](#487667_2_En_4_Chapter.xhtml_Sec39) represents a brief introduction to Bayesian Spatial models. To respect the introductory nature of the current presentation, we will discuss the various methods with a lower detail of analysis with respect to the rest of the book while referring the interested reader to the current literature for further details.

## 4.1 Heteroscedastic Innovations

### 4.1.1 Generalities

Up to this point in the text, all of the models presented have considered the innovations to be ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq1.png) thus assuming the hypothesis of constant variance (homoscedasticity). However, as already discussed in Sect. [1.​2](#487667_2_En_1_Chapter.xhtml), for many reasons this assumption can be considered rather unrealistic when dealing with spatial data. In fact, in contrast with other typologies of data (e.g., time series data) spatial data are observed within units that, in general, are different in terms of their size and shape. This characteristic, which is peculiar to all spatial data observed on irregular lattices, may result into heteroscedasticity of the innovations with larger variances in larger areas. Furthermore, even if we can assume homoscedasticity at a given level of spatial aggregation (for instance the county level), such a characteristic is generally lost if we aggregate the data at a higher level of aggregation (e.g., the state level) due to the different dimension of the various geographical areas (for a proof see e.g., Arbia, [1989](#487667_2_En_4_Chapter.xhtml_CR7)).

Part of the most recent literature has concentrated on this aspect by introducing heteroscedastic spatial econometric models of the class SARAR (Kelejian & Prucha, [2007](#487667_2_En_4_Chapter.xhtml_CR61), [2010](#487667_2_En_4_Chapter.xhtml_CR63)). We will discuss some of these advances in the present section. In particular we will distinguish two main estimation approaches. The first is an approach where heteroscedasticity of the innovations is taken into account by parametrically estimating their variance–covariance matrix (see Sect. [4.1.2](#487667_2_En_4_Chapter.xhtml_Sec3)). The second is a non-parametric approach in which an estimation procedure is developed that is robust to possible misspecifications of the innovation process and the structure of their variance–covariance matrix is inferred non-parametrically from the observed data (Sect. [4.1.3](#487667_2_En_4_Chapter.xhtml_Sec4)).

### 4.1.2 The SARAR Model with Heteroscedastic Disturbances

For the maximum of generality let us consider again the SARAR (1,1) model introduced in Sect. [3.​6](#487667_2_En_3_Chapter.xhtml) and reported here below for convenience:![$$ y = Z\beta + \lambda Wy + u\quad \left| \lambda \right| &lt; 1 $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ1.png)(4.1)![$$ u = \rho Wu + \varepsilon \quad \left| \rho \right| &lt; 1 $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ2.png)(4.2)but now, in place of the usual assumption ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq2.png), let us assume instead ![$$E(\varepsilon_{i}^{2} ) = \sigma_{i}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq3.png). It should be evident that, by using the same argument considered in Sect. [3.​5](#487667_2_En_3_Chapter.xhtml), a problem of endogeneity emerges in that the term *Wy* is correlated with the innovations. This motivates the use of a two stages strategy. Furthermore a problem of inefficiency emerges as a result of the heteroscedastic innovations so that a weighted procedure needs to be considered.

The procedure that we will illustrate was introduced by Kelejian and Prucha ([2010](#487667_2_En_4_Chapter.xhtml_CR63)) and uses an approach which is similar to the Spatial Two Stages Least Squares introduced in Sect. [3.​6](#487667_2_En_3_Chapter.xhtml) for the general SARAR(1,1) model with homoscedastic innovations, with some important differences. In what follows we will try to provide the intuitions behind the procedure, without discussing it in all its mathematical details, while referring the interested reader to the referenced paper for deepening the knowledge on the subject. In particular there are two intuitions. The first is that, when using a feasible GLS approach, in the third step of the procedure illustrated in Sect. [3.​4.​3](#487667_2_En_3_Chapter.xhtml), a GMM estimation was obtained imposing three moments conditions. The first of these conditions was on the variance (![$$\frac{1}{n}\sum\limits_{i = 1}^{n} {\left( {\hat{u}_{i} - \rho \hat{\overline{u}}_{i} } \right)^{2} } = \sigma_{\varepsilon }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq4.png), see Eq. ([3.​35](#487667_2_En_3_Chapter.xhtml))). However, in the present context we do not have any more a single parameter ![$$\sigma_{\varepsilon }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq5.png) due to the relaxation of the homoscedasticity hypothesis and due to the fact that heteroscedasticity is not expressed in a specified form. So, in this new context, we will have to consider the error variances ![$$\sigma_{i}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq6.png) as nuisance parameters and, instead of imposing three moments conditions to estimate the whole parameter vector ![$$\varphi^{T} = \left[ {\rho^{2} ,\rho ,\sigma_{\varepsilon }^{2} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq7.png) (see Eq. ([3.​41](#487667_2_En_3_Chapter.xhtml))), we will only impose two moments conditions and we will estimate the reduced parameter vector ![$$\phi^{T} = \left[ {\rho^{2} ,\rho } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq8.png). So the estimation in this phase will concentrate on the only parameter of interest ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq9.png). The second intuition is that, dropping the hypothesis of homoscedasticity (by analogy with the discussion reported in Sect. [1.​2](#487667_2_En_1_Chapter.xhtml)) the *GMM* estimation of the model’s parameter ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq10.png), will still provide consistent estimators, but with a variance that will no longer be minimal. As a consequence, similarly to the correction of the *OLS* employed in Sect. [1.​2](#487667_2_En_1_Chapter.xhtml), we will also need to correct the *GMM* estimation with a weighted procedure.

The phase of estimation is rather complex and moves sequentially through different steps making use of moment conditions and instruments. A modified *GS2SLS* procedure can, in this case, be obtained following these sequential steps:

*   *Step 1*: First of all obtain a consistent estimate of the parameters ![$$\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq11.png) and ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq12.png), say ![$$\tilde{\beta }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq13.png) and ![$$\tilde{\lambda }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq14.png).

*   *Step 2*: Use the estimates obtained in the first step, in order to obtain an initial estimate of ![$$u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq15.png) in Eq. ([4.1](#487667_2_En_4_Chapter.xhtml_Equ1)), say ![$$\hat{u}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq16.png).

*   *Step 3*: Use ![$$\hat{u}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq17.png) to obtain an initial estimate the autoregressive parameter ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq18.png) in Eq. ([4.2](#487667_2_En_4_Chapter.xhtml_Equ2)), say ![$$\mathop{\rho }\limits^{\smile}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq19.png), imposing moment conditions. This estimation is consistent, but inefficient due to the lack of constancy of the variances.

*   *Step 4*: An efficient estimation of the parameter ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq20.png) is obtained by using a weighted GMM procedure, call ![$$\hat{\rho }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq21.png) such an efficient estimate.

*   *Step 5*: Use the efficient estimate ![$$\hat{\rho }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq22.png) to transform model ([4.1](#487667_2_En_4_Chapter.xhtml_Equ1)) as![$$ (I - \hat{\rho }W)y = (I - \hat{\rho }W)Z\beta + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equa.png)

*   *Step 6*: Estimate the parameters of such a transformed model using a 2SLS strategy using the transformed variables ![$$Z^{*} = (I - \hat{\rho }W)Z;$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq23.png) ![$$WZ^{*} = W(I - \hat{\rho }W)Z$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq24.png) and ![$$W^{2} Z^{*} = W^{2} (I - \hat{\rho }W)Z$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq25.png) as instruments. Call this a Feasible Generalized Spatial 2 Stages Least Squares estimator (FGS2SLS).

*   *Step 7*: Define the new GS2SLS residuals.

*   *Step 8*: Finally obtain an efficient GMM estimate of ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq26.png) based on the residuals of the FGS2SLS procedure discussed in Step 6.

These steps will be now discussed into details.

*Step 1*: Estimate the parameters of ([4.1](#487667_2_En_4_Chapter.xhtml_Equ1)) consistently accounting for the problem of endogeneity via the 2SLS estimator using *Z* and *WZ* as instruments. The motivation for this choice is the same used in the previous sections. Let us call the estimates thus obtained ![$$\tilde{\beta }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq27.png) and ![$$\tilde{\lambda }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq28.png).

*Step 2*: From Eq. ([4.1](#487667_2_En_4_Chapter.xhtml_Equ1)) derive![$$ \tilde{u} = y - Z\tilde{\beta }{ - }\tilde{\lambda }WY $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equb.png)

*Step 3*: Use the terms in Eq. ([4.2](#487667_2_En_4_Chapter.xhtml_Equ2)) to obtain an initial estimator of ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq29.png) via an unweighted *GMM* procedure analogous to that considered in Sect. [3.​6.​3](#487667_2_En_3_Chapter.xhtml), but based on just two moments conditions since no condition can be now derived from the parameter ![$$\sigma^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq30.png). In other words, since heteroscedasticity is not expressed in a pre-specified form, the *GMM* procedures can only focus on the estimation of the unknown parameter ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq31.png). Let us call ![$$\mathop{\rho }\limits^{\smile}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq32.png) the initial estimator of ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq33.png) thus obtained. Kelejian and Prucha ([2010](#487667_2_En_4_Chapter.xhtml_CR63)) suggest that this estimator can be interpreted as an unweighted non-linear least squares estimator (Greene, [2011](#487667_2_En_4_Chapter.xhtml_CR52)). This estimator, under our hypotheses, is consistent, but inefficient due to the heterogeneity of the disturbances’ variances.

*Step 4*: Starting from the result obtained in Step 3, an efficient *GMM* estimator of ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq34.png) can be defined as a weighted version of the non-linear least square estimator discussed above with weights provided by the elements of a matrix (which we will refer to with the symbol ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq35.png)) that represents an estimator of the variance–covariance matrix of the limiting distribution of the normalized sample moments. Given the crucial role played by the matrix ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq36.png) in the estimation procedure, let us first of all define it formally as:![$$ {}_{2}\Psi_{2} = n^{ - 1} {}_{2}H_{n}^{T} {}_{n}\Sigma_{n} {}_{n}H_{2} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ3.png)(4.3)with *n* the sample size, ![$${}_{n}H_{2} = \left[ {Z,WZ} \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq37.png) an *n*-by-2 matrix of instruments and ![$$\Sigma = E\left[ {uu^{T} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq38.png) the variance–covariance matrix of the disturbances of generic elements ![$$\sigma_{ij} \in \Sigma$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq39.png). Let us further refer to the generic element of the matrix ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq40.png) as ![$$\psi_{rs}, \quad r,s = 1,2.$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq41.png) Notice that the matrix of instruments *H* now has dimension *n*-by-*2* because we only impose two moments conditions.In their work Kelejian and Prucha ([2010](#487667_2_En_4_Chapter.xhtml_CR63)) propose the following parametric estimator for the generic element of ![$$\psi_{rs}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq42.png)![$$ \tilde{\psi }_{rs} = (2n)^{ - 1} tr\left[ {\left( {A_{r} + A_{r}^{T} } \right)\tilde{\Sigma }\left( {A_{s} + A_{s}^{T} } \right)\tilde{\Sigma }} \right] + n^{ - 1} \tilde{a}_{r}^{T} \tilde{\Sigma }\tilde{a}_{s} \quad r,s = 1,2 $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ4.png)(4.4)

Let us clarify the meaning of the many elements contained in the previous expression. First of all let us define ![$$i_{ \circ j}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq43.png) as the *j*-th element of the identity matrix and ![$$w_{ \circ j}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq44.png) as the *j*-th element of the weight matrix *W*. Secondly, let us define the transformed residuals as ![$$\tilde{\varepsilon } = (I - \tilde{\rho }W)\tilde{u}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq45.png) and consequently the estimator of the diagonal elements of the variance–covariance matrix of the disturbances as ![$$\tilde{\Sigma } = \text{diag}_{i = 1}^{n} \left( {\tilde{\varepsilon }_{i}^{2} } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq46.png).

Given such definitions we can now define the remaining elements of Eq. ([4.4](#487667_2_En_4_Chapter.xhtml_Equ4)) as follows:![$$ A_{1} = W^{T} W - \sum\limits_{j = 1}^{n} {i_{ \circ j} w_{ \circ j}^{T} w_{ \circ j}^{{}} i_{ \circ j}^{T} } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equc.png)![$$ A_{2} = W $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equd.png)![$$ \tilde{a}_{r} = (I - \tilde{\rho }W)^{ - 1} H\tilde{P}\tilde{\alpha }_{r} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Eque.png)with ![$$\tilde{\alpha }_{r} = - n^{ - 1} \left[ {Q^{T} (I - \tilde{\rho }W)(A_{r} + A_{r}^{T} )\tilde{\Sigma }(I - \tilde{\rho }W)\tilde{u}} \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq47.png), ![$$Q = \left[ {Z,Wy} \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq48.png) and ![$$\tilde{P} = (n^{ - 1} H^{T} H)^{ - 1} (n^{ - 1} H^{T} Q)\left[ {\left( {n^{ - 1} Q^{T} H} \right)(n^{ - 1} H^{T} H)^{ - 1} (n^{ - 1} H^{T} Q)} \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq49.png).

The outcome of the weighted *GMM* procedure described above is a new estimator of the parameter ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq50.png). Such an estimator has been proved by Kelejian and Prucha ([2010](#487667_2_En_4_Chapter.xhtml_CR63)) to be consistent and efficient. Let us call this new estimator ![$$\hat{\rho }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq51.png).

*Step 5*: Use the estimate ![$$\hat{\rho }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq52.png) obtained in Step 4 to transform the original model in the usual way by pre-multiplying each side of Eq. ([4.1](#487667_2_En_4_Chapter.xhtml_Equ1)) by the term ![$$(I - \hat{\rho }W)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq53.png):![$$ (I - \hat{\rho }W)y = (I - \hat{\rho }W)\left( {Z\beta - \lambda Wy} \right) + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ5.png)(4.5)*Step 6*: Estimate ![$$\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq54.png) and ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq55.png) in Eq. ([4.1](#487667_2_En_4_Chapter.xhtml_Equ1)) using a Generalized Spatial 2SLS procedures with ![$$H$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq56.png) as instruments, thus obtaining:![$$ \hat{\delta }_{GS2SLS} = \left[ {\hat{Q}^{*T} Q} \right]\hat{Q}^{*T} y^{*} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ6.png)(4.6)where, as before, ![$$Q = \left[ {Z,Wy} \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq57.png), ![$$Q^{*} = (I - \hat{\rho }W)Q$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq58.png) and ![$$\hat{Q}^{*} = H(H^{T} H)^{ - 1} H^{T} Q^{*}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq59.png).*Step 7*: Define the new GS2SLS residuals as:![$$ \hat{u} = y - Q\hat{\delta }_{GS2SLS} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equf.png)

*Step 8*: Produce a final, efficient, *GMM* estimator of ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq60.png) based on the residuals of the GS2SLS procedure introduced in Step 7\. Such an efficient estimator is obtained as a weighted *GMM* procedure that uses the elements of the matrix ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq61.png) as weights.

### 4.1.3 Spatial HAC Estimators

As seen, one crucial element in the procedure illustrated in the previous section is represented by the variance–covariance matrix of the limiting distribution of the normalized sample moments (the term ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq62.png)). In a first paper, on which we based the discussion of the previous Sect. [4.1.2](#487667_2_En_4_Chapter.xhtml_Sec3), Kelejian and Prucha ([2010](#487667_2_En_4_Chapter.xhtml_CR63)) suggested a parametric estimator for the elements of such a matrix. In another paper the same authors (Kelejian & Prucha, [2007](#487667_2_En_4_Chapter.xhtml_CR61)) suggest to estimate the matrix ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq63.png) non-parametrically by using a heteroscedasticity and autocorrelation consistent (*HAC*) estimator. *HAC* estimators are rather popular in econometrics and have been studied for years especially in the time series literature after the seminal contributions of Grenander and Rosenblatt ([1957](#487667_2_En_4_Chapter.xhtml_CR53)) and Newey and West ([1987](#487667_2_En_4_Chapter.xhtml_CR86)). In the spatial context the earlier attempts of estimating non-parametrically a variance–covariance matrix from a spatially dependent sample can be dated back to the contribution of Conley ([1999](#487667_2_En_4_Chapter.xhtml_CR31)), with respect to a continuous space, and of Driscoll and Kraay ([1998](#487667_2_En_4_Chapter.xhtml_CR39)) and Pinkse et al. ([2002](#487667_2_En_4_Chapter.xhtml_CR93)) for discrete spatial units. In the following discussion we will briefly summarize this method of estimation that can be used in steps 4 and 8 of the procedure described in Sect. [4.1.2](#487667_2_En_4_Chapter.xhtml_Sec3).

Rather than estimating parametrically the elements of the matrix ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq64.png), as shown in Sect. [4.1.2](#487667_2_En_4_Chapter.xhtml_Sec3) Kelejian and Prucha ([2007](#487667_2_En_4_Chapter.xhtml_CR61)) suggest that, under a series of working assumptions, consistent and efficient estimators of the elements of the matrix ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq65.png), can be obtained non-parametrically. First of all consider that, as already reported in Eq. ([4.3](#487667_2_En_4_Chapter.xhtml_Equ3)), the true variance–covariance matrix is defined as ![$$\Psi = n^{ - 1} H^{T} \Sigma H$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq66.png), so that the algebraic expression of its generic element ![$$\psi_{rs} , \, r,s = 1,2$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq67.png) is given by:![$$ \psi_{rs} = n^{ - 1} \sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {h_{ir} h_{is} \sigma_{ij} } } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ7.png)(4.7)with ![$$h_{ir} ,h_{is}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq68.png) the *i*-th element of the vector of (respectively) the *r*-th and the *s*-th instrument.By analogy, the spatial *HAC* estimator of the generic element of the ![$$\Psi$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq69.png) matrix can be expressed as:![$$ \hat{\psi }_{rs} = n^{ - 1} \sum\limits_{i = 1}^{n} {\sum\limits_{j = 1}^{n} {h_{ir} h_{is} \hat{u}_{i} \hat{u}_{j} K(d_{ij}^{*} /d)} } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ8.png)(4.8)

In the previous expression, ![$$\hat{u}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq70.png) is an estimator for the disturbances u, ![$$K( \circ )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq71.png) denotes a kernel function, ![$$d_{ij}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq72.png) represents the distance (however measured) between the *i*-th and the *j*-th spatial observation, ![$$d_{ij}^{*} = d_{ij} + \upsilon_{ij}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq73.png) denotes the distance including a possible measurement error ![$$\upsilon_{ij}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq74.png), independent of the disturbances ![$$\varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq75.png) and such that ![$$0 &lt; \left| {\upsilon_{ij} } \right| &lt; \infty$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq76.png). Finally the term *d* represents a properly selected standardizing distance such that for ![$$n \to \infty$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq77.png), ![$$d \uparrow \infty$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq78.png).

As for the kernel function ![$$K( \circ )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq79.png), which incorporates various ways of smoothing the function, various specifications are possible. Some of the most common specifications are reported here below:

1.  1.Uniform![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {0.5} \hfill &amp; {{\text{for}}\,|\nu | \le 1} \hfill \\ 0 \hfill &amp; {{\text{otherwise}}} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equg.png)
2.  2.Bartlett (triangular)![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {1 - |\nu |} \hfill &amp; {{\text{for}}\,|\nu | \le 1} \hfill \\ 0 \hfill &amp; {{\text{otherwise}}} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equh.png)
3.  3.Epanechnikov (quadratic)![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {\frac{3}{4}\left( {1 - \nu ^{2} } \right)} \hfill &amp; {{\text{for}}\,|\nu | \le 1} \hfill \\ 0 \hfill &amp; {{\text{otherwise}}} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equi.png)
4.  4.Quadratic (bi-weight)![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {\frac{{15}}{{16}}\left( {1 - \nu ^{2} } \right)^{2} } \hfill &amp; {{\text{for}}\,|\nu | \le 1} \hfill \\ 0 \hfill &amp; {{\text{otherwise}}} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equj.png)
5.  5.Quadratic (tri-weight)![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {\frac{{35}}{{32}}\left( {1 - \nu ^{2} } \right)^{3} } \hfill &amp; {{\text{for}}\,|\nu | \le 1} \hfill \\ 0 \hfill &amp; {{\text{otherwise}}} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equk.png)
6.  6.Gaussian![$$ K\left( \nu \right) = \frac{1}{{\left( {2\pi } \right)^{{{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 2}}\right.\kern-0pt} \!\lower0.7ex\hbox{$2$}}}} }}e{\text{xp}}\left( {\frac{{1}}{{2}}\nu^{2} } \right) \, $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equl.png)
7.  7.Tukey-Hanning![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {\frac{1}{2}[1 + \cos (\pi \nu )]} \hfill &amp; {{\text{for}}\,|\nu | \le 1} \hfill \\ 0 \hfill &amp; {{\text{otherwise}}} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equm.png)
8.  8.Cosine![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {\frac{\pi }{4}\left[ {\cos \left( {\frac{\pi }{2}\nu } \right)} \right]} \hfill &amp; {{\text{for}}\,|\nu | \le 1} \hfill \\ 0 \hfill &amp;{{\text{otherwise}}} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equn.png)
9.  9.Partzen![$$ K(\nu ) = \left\{ {\begin{array}{*{20}l} {1 - 6\nu ^{2} + 6|\nu |^{3} } \hfill &amp; {{\text{for}}\,|\nu | \le \frac{q}{2}} \hfill \\ {2(1 - |\nu |)^{3} } \hfill &amp; {{\text{for}}\,\frac{q}{{2|\nu |}} \le q} \hfill \\ \end{array} } \right. $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equo.png)
10.  10.Quadratic spectral![$$ K\left( \nu \right) = \frac{25}{{12\pi^{2} \nu^{2} }}\left( {\frac{\sin (6\pi \nu )}{{6\pi \nu }} - \frac{\cos (6\pi \nu )}{5}} \right) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equp.png)

In the quoted paper Kelejian and Prucha ([2007](#487667_2_En_4_Chapter.xhtml_CR61)) proved the consistency of the estimators ([4.8](#487667_2_En_4_Chapter.xhtml_Equ8)) and derived their asymptotic distributions.

Example 4.1 An urban study: The determinants of crime in Columbus (Ohio)

*A very popular dataset in spatial econometric refers to an urban study on* *the determinants of crime* *in Columbus (Ohio). This dataset was collected and studied for the first time by Anselin (*[1988](#487667_2_En_4_Chapter.xhtml_CR3)*) and then used several times in the literature to test new procedures. Both the data and the maps necessary for a geographical analysis are available in R. To retrieve them type data(columbus) and data(coldis) in an R session. The following figures report the map of the 49 planning neighborhoods corresponding to census tracts of Columbus (Ohio) together with their centroids.*

![](images/487667_2_En_4_Chapter/487667_2_En_4_Figa_HTML.png)

A state map of Ohio and its surrounding areas with 49 neighborhoods of Columbus numbered 1 through 49 marked. A scatter plot of Y versus X. It plots data points, with most of them clustered around the center of the plot.

***a*** *Map of the 49 neighborhoods of Columbus (Ohio)* ***b*** *map of the centroids of the 49 neighborhoods in Columbus (Ohio)*

*In addition, the following table reports the data related to a measure of crime (the dependent variable “crime”, say y, defined as the total of residential burglaries and vehicle thefts per thousand households), and of the two independent variables “income” (say the variable X) and “housing value” (say variable Z) observed in the 49 neighborhoods.*

| *Neighborhoods* | *Crime* | *House value* | *Income* | *Neighborhoods* | *Crime* | *House value* | *Income* |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *1* | *15.726,0* | *80.467* | *19.531* | *26* | *40.969* | *20.300* | *8.085* |
| *2* | *18.802* | *44.567* | *21.232* | *27* | *52.794* | *34.100* | *10.822* |
| *3* | *30.626* | *26.350* | *15.956* | *28* | *56.919* | *22.850* | *7.856* |
| *4* | *32.387* | *33.200* | *4.477* | *29* | *60.750* | *32.500* | *8.681* |
| *5* | *50.731* | *23.225* | *11.252* | *30* | *68.892* | *22.500* | *13.906* |
| *6* | *26.066* | *28.750* | *16.029* | *31* | *17.677* | *31.800* | *16.940* |
| *7* | *0.178269* | *75.000* | *8.438* | *32* | *19.145* | *40.300* | *18.942* |
| *8* | *38.425* | *37.125* | *11.337* | *33* | *41.968* | *23.600* | *9.918* |
| *9* | *30.515* | *52.600* | *17.586* | *34* | *23.974* | *28.450* | *14.948* |
| *10* | *34.000* | *96.400* | *13.598* | *35* | *39.175* | *27.000* | *12.814* |
| *11* | *62.275* | *19.700* | *7.467* | *36* | *14.305* | *36.300* | *18.739* |
| *12* | *56.705* | *19.900* | *10.048* | *37* | *42.445* | *43.300* | *17.017* |
| *13* | *46.716* | *41.700* | *9.549* | *38* | *53.710* | *22.700* | *11.107* |
| *14* | *57.066* | *42.900* | *9.963* | *39* | *19.100* | *39.600* | *18.477* |
| *15* | *48.585* | *18.000* | *9.873* | *40* | *16.241* | *61.950* | *29.833* |
| *16* | *54.838* | *18.800* | *7.625* | *41* | *18.905* | *42.100* | *22.207* |
| *17* | *36.868* | *41.750* | *9.798* | *42* | *16.491* | *44.333* | *25.873* |
| *18* | *43.962* | *60.000* | *13.185* | *43* | *36.663* | *25.700* | *13.380* |
| *19* | *54.521* | *30.600* | *11.618* | *44* | *25.962* | *33.500* | *16.961* |
| *20* | *0.224* | *81.267* | *31.070* | *45* | *29.028* | *27.733* | *14.135* |
| *21* | *40.074* | *19.975* | *10.655* | *46* | *16.530* | *76.100* | *18.324* |
| *22* | *33.705* | *30.450* | *11.709* | *47* | *27.822* | *42.500* | *18.950* |
| *23* | *20.048* | *47.733* | *21.155* | *48* | *26.645* | *26.800* | *11.813* |
| *24* | *38.297* | *53.200* | *14.236* | *49* | *22.541* | *35.800* | *18.796* |
| *25* | *61.299* | *17.900* | *8.461* |   |   |   |   |

*Let us start by estimating, for the sake of comparison, the homoscedastic SARAR model defined by* ![$$y = \beta_{0} + \beta_{1} X + \beta_{2} Z + \lambda Wy + u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq80.png)*;* ![$$u = \rho Wu + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq81.png) *with a constant error variance* ![$$E(\varepsilon_{i} ) = \sigma_{{}}^{2} \forall i$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq82.png)*,* *via the Generalized Spatial Two Stages Least Squares procedure illustrated in Sect.* [*3.6.3*](#487667_2_En_3_Chapter.xhtml)*. The results are reported here below.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq83.png) | *44.116333* | *11.237096* | *3.9260* | *8.639e−05**** |
| ![$$\beta_{1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq84.png) | *−1.020821* | *0.393592* | *−2.5936* | *0.009498**** |
| ![$$\beta_{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq85.png) | *−0.265474* | *0.092974* | *−2.8554* | *0.004299**** |
| ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq86.png) | *0.455519* | *0.190156* | *2.3955* | *0.016598*** |
| ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq87.png) | *−0.039195* |   |   |   |
| ![$$\sigma_{{}}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq88.png) | *107.06* |   |   |   |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*All coefficients are significantly different from zero including the spatial effect* ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq89.png) *showing that the number of crimes in one census tract is significantly related with that of the neighboring census tracts.*

*However, as it is evident from the map, the various neighborhoods are very different in terms of their area and so the hypothesis of constant error variance is rather implausible. Indeed, we can expect the variance to be different from one area to the other with a larger variability in larger areas. For this reason we want to estimate the same SARAR model as before* ![$$y = \beta_{0} + \beta_{1} X + \beta_{2} Z + \lambda Wy + u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq90.png)*;* ![$$u = \rho Wu + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq91.png)*, but now considering a space-varying error variance* ![$$E(\varepsilon_{i} ) = \sigma_{i}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq92.png)*. Let us consider first the parametric estimation obtained via the modified the Generalized Spatial Two Stages Least Squares procedure illustrated in Sect. *[*4.1.2*](#487667_2_En_4_Chapter.xhtml_Sec3)*. The results of the estimation procedure are reported in the following table.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq93.png) | *44.124087* | *7.506698* | *5.8780* | *4.153e−09**** |
| ![$$\beta_{1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq94.png) | *−0.987477* | *0.460184* | *−2.1458* | *0.031886** |
| ![$$\beta_{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq95.png) | *−0.275573* | *0.176910* | *−1.5577* | *0.119305* |
| ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq96.png) | *0.452910* | *0.143270* | *3.1612* | *0.001571*** |
| ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq97.png) | *0.064822* | *0.305091* | *0.2125* | *0.83175* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

***Wald*** ***test for*** ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq98.png) ***and*** ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq99.png) ***both zero***

|   | *Observed value* | *p-value* |
| --- | --- | --- |
| *Wald test* | *3.5907* | *0.058105* |

*The estimation results reveal that there is still a significant relationship of the variable “crime” with the variable “income”, but, now that we considered* *a heteroscedasticity* *effect, the relationship with the variable “housing value” is no more significant (parameter* ![$$\beta_{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq100.png)*). The contagion effect in crime (*![$$\lambda \ne 0$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq101.png)*) is confirmed to be significant in this new setting while no significant spatial correlation is found in the residuals (*![$$\rho = 0$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq102.png)*).*

*Finally let us estimate again the model using* *the non-parametric estimation* *of the variance–covariance* *matrix discussed in the spatial* *heteroscedastic autocorrelation* *consistent (HAC) version of the SARAR model (see Sect. *[*4.1.3*](#487667_2_En_4_Chapter.xhtml_Sec4)*). In particular, in order to estimate non-parametrically the variance–covariance matrix reported in Eq. (*[*4.8*](#487667_2_En_4_Chapter.xhtml_Equ8)*), we considered a Triangular kernel function.*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq103.png) | *44.11639* | *8.07571* | *5.4628* | *4.686e−08**** |
| ![$$\beta_{1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq104.png) | *−1.00772* | *0.51189* | *−1.9686* | *0.048994** |
| ![$$\beta_{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq105.png) | *−0.26950* | *0.17867* | *−1.5084* | *0.131458* |
| ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq106.png) | *0.45464* | *0.16508* | *2.7540* | *0.005886*** |
| ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq107.png) |   |   |   |   |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*The results are substantially similar to those obtained with the parametric estimator although with larger standard errors.*

## 4.2 Spatial Models for Binary Response Variables

### 4.2.1 Introduction

In all the previous sections of the book (Chapter [3](#487667_2_En_3_Chapter.xhtml) and Sect. [4.1](#487667_2_En_4_Chapter.xhtml_Sec1)), we have considered the case of a spatial regression related to continuous dependent variables, however in many instances the dependent variable of a regression model can assume only a discrete number of possible outcomes. For example, we might be interested in the presence or absence of a certain technology in one region as a function of a number of independent variables. Similar situations emerge in explaining consumer choice between different shopping centers, in modeling count data, in studying spatial interaction, or in modeling electoral behavior or patient’s choices in health economics, in explaining criminal behavior and in many other situations. All these cases fall within the category of what is known in the literature as *discrete choice* *modeling* (see Greene, [2011](#487667_2_En_4_Chapter.xhtml_CR52)). When the dependent variable is discrete rather than continuous, the models we have discussed so far cannot be employed and they need to be adjusted to respect their statistical nature. To respect the introductory nature of this book we will limit ourselves to only the case of binary choices and, within this context, we will only consider some of the possible model specifications. Notwithstanding the enormous interest of these models under an applied perspective, they have received comparatively less attention in the literature with respect to continuous dependent variables models discussed in Chapter [3](#487667_2_En_3_Chapter.xhtml) and Sect. [4.1](#487667_2_En_4_Chapter.xhtml_Sec1). This is partly due to the higher analytical complexity of the models, to the need for more sophisticated estimation techniques and to the increased computational obstacles as we consider medium to large sample sizes. The interested reader is referred to the book by LeSage and Pace ([2009](#487667_2_En_4_Chapter.xhtml_CR73)) for a Bayesian point of view on the subject and to papers like Beron and Vijverberg ([2004](#487667_2_En_4_Chapter.xhtml_CR24)), Fleming ([2004](#487667_2_En_4_Chapter.xhtml_CR45)) and Smirnov ([2010](#487667_2_En_4_Chapter.xhtml_CR99)) for reviews. The various specifications of spatial discrete choice models follow the general strategy used in the literature to deal with a-spatial discrete models, but adapted to account for spatial dependence employing the two fundamental paradigms of a Spatial Lag or of a Spatial Error discussed at length in Chapter [3](#487667_2_En_3_Chapter.xhtml) and that are now familiar to the reader. In the next section we will start presenting some a-spatial binary choice models that will form the basis for the spatial specifications that will be discussed later in this chapter.

### 4.2.2 The A-Spatial Logit and Probit Models

Let us start considering the following linear regression model:![$$ y^{ \bullet } = X\beta + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ9.png)(4.9)where ![$$y^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq108.png) is a continuous variable to which we associate a binary variable defined as ![$$y = I(y^{ \bullet } &gt; 0)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq109.png) with *I*(*.*) the indicator function such that ![$$ I(a &gt; 0) = \left\{ {\begin{array}{*{20}c} 1 &amp; {{\text{if}}\;a &gt; 0\quad } \\ 0 &amp; {{\text{otherwise}}} \\ \end{array} } \right.$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq110.png). Equation ([4.9](#487667_2_En_4_Chapter.xhtml_Equ9)) substantially represents the basic regression model presented in Sect. [1.​1](#487667_2_En_1_Chapter.xhtml), but expressed now in terms of a variable, ![$$y^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq111.png)[,] that cannot be observed (and, for this reason, is called *latent* variable), while the only observable variable *y* can assume the value 1 (e.g., presence) or 0 (e.g., absence). In Eq. ([4.9](#487667_2_En_4_Chapter.xhtml_Equ9)) the unobserved variable ![$$y^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq112.png) may be thought of as a utility: when the utility is positive, the economic event materializes (e.g., a purchase in consumers’ choice). In this new setting Eq. ([4.9](#487667_2_En_4_Chapter.xhtml_Equ9)) is called a *latent regression*, whereas the term ![$$X\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq113.png) is called the *index function* (Greene, [2011](#487667_2_En_4_Chapter.xhtml_CR52)). From the above assumptions and from Eq. ([4.9](#487667_2_En_4_Chapter.xhtml_Equ9)) we have:![$$ \begin{aligned} P(y_{i} = 1\left| X \right.) &amp; = P(y_{i}^{ \bullet } &gt; 0\left| X \right.) = P(X_{i} \beta &gt; \varepsilon \left| X \right.) = P(\varepsilon &lt; X_{i} \beta \left| X \right.) \\ &amp; = F\left( {X_{i} \beta } \right) = \int\limits_{ - \infty }^{{\mu_{i} }} {f\left( \mu \right)d\mu } \end{aligned} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ10.png)(4.10)and, similarly:![$$ \begin{aligned}P(y_{i} = 0\left| X \right.) &amp; = P(y_{i}^{ \bullet } &lt; 0\left| X \right.) = P(X_{i} \beta &lt; \varepsilon \left| X \right.) = P(\varepsilon &gt;X_{i} \beta \left| X \right.) \\ &amp; = 1 - F\left( {X_{i} \beta } \right) = 1 - \int\limits_{ - \infty }^{{\mu_{i} }} {f\left( \mu \right)d\mu } \end{aligned} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ11.png)(4.11)

In the previous expressions *F* is the disturbances’ cumulative probability distribution function, ![$$f = f\left( {X\beta } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq114.png), the associated density function such that (![$$f = \frac{\partial F}{{\partial X_{i} \beta }}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq115.png)) and ![$$\mu = X\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq116.png) the systematic component of the model. Different models can be defined by specifying different cumulative distribution functions in the previous expressions. In particular, two specifications are very popular in the econometric literature, leading to two different binary choice models: (i) the *standardized logistic* *distribution* with zero expected value and variance ![$${\raise0.7ex\hbox{${\pi^{2} }$} \!\mathord{\left/ {\vphantom {{\pi^{2} } 3}}\right.\kern-0pt} \!\lower0.7ex\hbox{$3$}}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq117.png) and (ii) the *standardized normal* *distribution*. Since the value of the dichotomous variable *y* depends only on the sign of ![$$y^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq118.png) and not its absolute value, it is not affected by the amount of the error variance so that it is not a limitation to standardize it to 1\. If we assume the hypothesis of a logistic distribution for the disturbances, (with cumulative probability distribution function, say, Λ), Eqs. ([4.10](#487667_2_En_4_Chapter.xhtml_Equ10)) and ([4.11](#487667_2_En_4_Chapter.xhtml_Equ11)) define the so-called *Logit* *model**.* Conversely, if we specify the innovations as being Normally distributed (with cumulative distribution function, say, Φ), Eqs. ([4.10](#487667_2_En_4_Chapter.xhtml_Equ10)) and ([4.11](#487667_2_En_4_Chapter.xhtml_Equ11)) define the *Probit* *model*. Although other models have been suggested, the Logit and the Probit models are by far the most commonly used frameworks in econometrics (Greene, [2011](#487667_2_En_4_Chapter.xhtml_CR52)).

A popular estimation method for models ([4.10](#487667_2_En_4_Chapter.xhtml_Equ10)) and ([4.11](#487667_2_En_4_Chapter.xhtml_Equ11)) is based on the Maximum Likelihood strategy which will be now briefly outlined. First of all consider that, since the dependent variable is binary, we can build up a likelihood function considering the probability of drawing a random sample of size *n* from a Bernoulli distribution, leading to:![$$ L(\beta ) = P(Y_{1} = y_{1} ,\ldots,Y_{n} = y_{n} \left| X \right.) = P(Y_{1} = y_{1} \left| X \right.) \ldots P(Y_{n} = y_{n} \left| X \right.) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ12.png)(4.12)due to independence and, given definitions ([4.10](#487667_2_En_4_Chapter.xhtml_Equ10)) and ([4.11](#487667_2_En_4_Chapter.xhtml_Equ11)):![$$ L(\beta ) = \prod\limits_{{y_{i} = 1}}^{{}} {F\left( {X_{i} \beta } \right)} \prod\limits_{{y_{i} = 0}}^{{}} {\left[ {1 - F\left( {X_{i} \beta } \right)} \right]} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ13.png)(4.13)where ![$$\prod\limits_{{y_{i} = 1}}^{{}} {}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq119.png) represents the product for all values of y such that y[i] = 1 and similarly for ![$$\prod\limits_{{y_{i} = 0}}^{{}} {}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq120.png). Equation ([4.13](#487667_2_En_4_Chapter.xhtml_Equ13)) can be re-written as:![$$ L(\beta \left| X \right.) = \prod\limits_{i = 1}^{n} {F\left( {X_{i} \beta } \right)^{{y_{i} }} } \prod\limits_{{y_{i} = 0}}^{{}} {\left[ {1 - F\left( {X_{i} \beta } \right)} \right]^{{y_{i} - 1}} } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ14.png)(4.14)and consequently the log-likelihood as:![$$ l(\beta ) = \ln \left[ {L(\beta )} \right] = \sum\limits_{i = 1}^{n} {y_{i} } \left\{ {\ln F\left( {X_{i} \beta } \right) + (1 - y_{i} )\ln \left[ {1 - F\left( {X_{i} \beta } \right)} \right]} \right\} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ15.png)(4.15)Apart from some practically irrelevant cases, Eq. ([4.15](#487667_2_En_4_Chapter.xhtml_Equ15)) is non-linear and cannot be maximized analytically so that a numerical solution has to be identified. To obtain the maximum likelihood solution let us consider the score function:![$$ \frac{\partial }{\partial \beta }l(\beta ) = \sum\limits_{i = 1}^{n} {\left[ {\frac{{y_{i} f_{i} }}{{F_{i} }} + (1 - y_{i} )\frac{{ - f_{i} }}{{1 - F_{i} }}} \right]x_{i} = 0} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ16.png)(4.16)In particular, if we assume the errors to be distributed according to the *logistic* distribution, for the score functions we have (Greene, [2011](#487667_2_En_4_Chapter.xhtml_CR52)):![$$ \frac{\partial }{\partial \beta }l(\beta ) = \sum\limits_{i = 1}^{n} {\left( {y_{i} - \Lambda_{i} } \right)X_{i} = 0} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ17.png)(4.17)with ![$$\Lambda_{i} = \Lambda \left( {X_{i} \beta } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq121.png). In this case the second derivate is equal to:![$$ \frac{{\partial^{2} }}{{\partial \beta^{2} }}l(\beta ) = \sum\limits_{i = 1}^{n} {\Lambda_{i} \left( {1 - \Lambda_{i} } \right)X_{i} X_{i}^{T} } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ18.png)(4.18)and the expression can be used in confidence interval estimation and hypothesis testing.In contrast, under the hypothesis of *normally* distributed innovations, we have that the score function is equal to:![$$ \frac{\partial }{\partial \beta }l(\beta ) = \sum\limits_{{y_{i} = 0}}^{{}} {\frac{{ - \varphi_{i} }}{{1 - \Phi_{i} }}X_{i} + \sum\limits_{{y_{i} = 1}}^{{}} {\frac{{\varphi_{i} }}{{\Phi_{i} }}X_{i} = 0} } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ19.png)(4.19)with ![$$\phi_{i} = \phi \left( {X_{i} \beta } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq122.png), the standard normal density function such that ![$$\varphi = \frac{\partial \Phi (t)}{{\partial t}}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq123.png) while, in this case, the second derivate is:![$$ \frac{{\partial^{2} }}{{\partial \beta^{2} }}l(\beta ) = \sum\limits_{i = 1}^{n} { - \kappa_{i} \left( {\kappa_{i} + X_{i} \beta } \right)X_{i} X_{i}^{T} } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ20.png)(4.20)with ![$$\kappa_{i} = \frac{{(2y_{i} - 1)\phi \left[ {(2y_{i} - 1)X_{i}^{T} \beta } \right]}}{{\Phi \left[ {(2y_{i} - 1)X_{i}^{T} \beta } \right]}}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq124.png). It should be noted that, both in the case of the Logit and in the case of the Probit model, the interpretation of the parameters is not as straightforward as in the case of the (a-spatial) linear regression model. In this case, in fact, the marginal effect of a unitary increase of the independent variables on the binary dependent variable is not simply the regression coefficient *β*, and assumes, instead, the value:![$$ \frac{{\partial E(y\left| {X)} \right.}}{\partial X} = f\left( {X\beta } \right)\beta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ21.png)(4.21)So, for the Logit model the marginal effect is equal to:![$$ \frac{{\partial E(y\left| {X)} \right.}}{\partial X} = \Lambda \left( {X\beta } \right)\left[ {1 - \Lambda \left( {X\beta } \right)} \right]\beta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ22.png)(4.22)while for the Probit model is:![$$ \frac{{\partial E(y\left| {X)} \right.}}{\partial X} = \phi \left( {X\beta } \right)\beta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ23.png)(4.23)

In order to judge the significance of the parameter estimates, most of the tools discussed for a linear regression model are available. In particular, in testing the significance of the single parameter estimates we can use the *t-test* (employing the standard errors derived from the Information matrix ([4.18](#487667_2_En_4_Chapter.xhtml_Equ18)) or ([4.20](#487667_2_En_4_Chapter.xhtml_Equ20))) or the z-scores approximation, exploiting the property of asymptotic normality of the *ML* estimators. Furthermore, all likelihood-based tests (such as Likelihood ratio test, Wald test and Lagrange Multiplier) discussed in Sect. [1.​1](#487667_2_En_1_Chapter.xhtml) are also available. Finally, in order to measure the degree of fit of the model to the observational data, while the R² criterion is obviously not available (being based on the variance decomposition of the variable y which now is binary), we can still use the *AIC* and *BIC* criteria (see Eqs. [1.​27](#487667_2_En_1_Chapter.xhtml) and [1.​28](#487667_2_En_1_Chapter.xhtml)).

Example 4.2 Explaining luxury house prices in Baltimore (continued)

*In order to illustrate the models for discrete choices described in this section, let us examine again the dataset Baltimore already analyzed in Example *[*3.2*](#487667_2_En_3_Chapter.xhtml) *in Chapter *[*3*](#487667_2_En_3_Chapter.xhtml)*.*

*For our purposes of the present analysis, we transformed the variable price into a binary variable classifying a house as “expansive” if its price is greater than 40,000 $. Our model is built up with the purpose to test if the variables NROOM, NBATH, AGE and SQFT have a significant influence in the classification of a house as expansive. In other words, we want to test whether the utility deriving from buying an expansive house can be explained by these characteristics. We will consider both the Logit and the Probit specifications of the model. The results of the ML estimations are reported here below.*

|   | *Logit* | *Probit* |
| --- | --- | --- |
| *Intercept* | *−3.78782 (0.000201 ***)* | *−2.162195 (0.000136 ***)* |
| *NROOM* | *0.52624 (0.023392 *)* | *0.252867 (0.048217 *)* |
| *NBATH* | *0.56735 (0.106308)* | *0.365626 (0.072704)* |
| *AGE* | *−0.05183 (1.97e−05 ***)* | *−0.021129 (0.000775 ***)* |
| *SQFT* | *0.10725 (0.002539 **)* | *0.057961 (0.003452 **)* |
| *AIC* | *226.63* | *232.45* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*The two models lead obviously to different estimates of the parameters, however the inferential conclusions are very similar: the AGE and the dimension of the house (SQFT) are the most significant factors in explaining the classification of an expansive house, followed by the number of rooms (NROOM) whereas the number of bathrooms (NBATH) appears to be less relevant. Although different in the absolute values, the sign of the parameters are always the same in the two model specifications and are in the expected direction. The AIC values are also comparable with only a slight relative advantage of the Probit model.*

### 4.2.3 The Spatial Logit and Probit Models

#### Generalities

When we observe spatial data, the binary models discussed in the previous section need to be adapted to account for spatial dependence. In the spatial econometric literature the Probit specification is certainly more popular than the Logit version also due to a severe criticism made by Anselin ([2002](#487667_2_En_4_Chapter.xhtml_CR5)), who noticed that in the spatial Logit version the error term is analytically intractable. On the other hand Smirnov ([2010](#487667_2_En_4_Chapter.xhtml_CR99)) noticed that the spatial Probit presents the limitation that it cannot be easily extended to more than two alternatives (multivariate Probit, see Greene, [2011](#487667_2_En_4_Chapter.xhtml_CR52)). A model that is particularly popular in the spatial econometric literature is the Spatial Lag Probit model which can be expressed through the equation:![$$ y^{ \bullet } = \lambda Wy^{ \bullet } + Z\beta + u $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ24.png)(4.24)with ![$$y = I(y^{ \bullet } &gt; 0)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq125.png), ![$$u\left| X \right. \approx i.i.d.N(0,{}_{n}I_{n} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq126.png), *W* the usual weight matrix (however defined), ![$$y^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq127.png) an n-by-1 vector of the unobservable continuous variable, ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq128.png) the spatial autoregressive coefficient, y the observed binary variable and *Z* the matrix of regressors, both current and spatially lagged (![$$Z = \left[ {X,WX} \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq129.png)). As already noticed in the previous section, the error variance ![$$\sigma_{u}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq130.png) is normalized to 1 to avoid identification problems without any loss of generalities. In the case described, by analogy with the case of the Spatial Lag model for continuous dependent variables described in Sect. [3.​5](#487667_2_En_3_Chapter.xhtml), a problem of endogeneity emerges in that the spatially lagged value of ![$$y^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq131.png) is correlated with the stochastic disturbances in Eq. ([4.24](#487667_2_En_4_Chapter.xhtml_Equ24)). However, this is not the only estimation problem. In fact, when estimated on spatially dependent observations, the standard *ML* estimators are also inconsistent due to the heteroscedasticity induced by spatial dependence (Case, [1991](#487667_2_En_4_Chapter.xhtml_CR02); Pinkse & Slade, [1998](#487667_2_En_4_Chapter.xhtml_CR91)). Furthermore, we also observe inefficiency as a consequence of the fact that we neglect the information contained in the off-diagonal terms of the non-spherical variance–covariance matrix (Fleming, [2004](#487667_2_En_4_Chapter.xhtml_CR45)). Model ([4.24](#487667_2_En_4_Chapter.xhtml_Equ24)) is expressed in the so-called *structural* form (Fleming, [2004](#487667_2_En_4_Chapter.xhtml_CR45)). Under the usual assumption that all the diagonal elements of *W* are zero and that ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq132.png) < 1, it can also be expressed in a *reduced form* as follows:![$$ y^{ \bullet } = (I - \lambda W)^{ - 1} (Z\beta + u) = (I - \lambda W)^{ - 1} Z\beta + (I - \lambda W)^{ - 1} u = Z^{*} \beta + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ25.png)(4.25)with ![$$\varepsilon = (I - \lambda W)^{ - 1} u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq133.png) and ![$$\varepsilon \approx MVN(0,\Omega )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq134.png) and ![$$Z^{*} = (I - \lambda W)^{ - 1} Z$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq135.png). Since ![$$\varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq136.png) is expressed as a spatial autoregressive process, we have that, from the results presented in Sect. [3.​5.​2](#487667_2_En_3_Chapter.xhtml).![$$ E(\varepsilon \varepsilon^{T} ) = \Omega = \left[ {\left( {I - \lambda W} \right)^{T} \left( {I - \lambda W} \right)} \right]^{ - 1} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ26.png)(4.26)In the a-spatial Probit model we described the probability ![$$P(y_{i} = 1)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq137.png) through the integral ![$$ P(y_{i} = 1) = F(Z_{i} \beta ) = \int_{{ - \infty }}^{{\mu _{i} }} {f\left( \mu \right)d\mu } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq138.png) and ![$$\mu = (I - \lambda W)y^{ \bullet } - Z_{i} \beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq139.png) and similarly for ![$$P(y_{i} = 0)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq140.png) (see Eqs. ([4.10](#487667_2_En_4_Chapter.xhtml_Equ10)) and ([4.11](#487667_2_En_4_Chapter.xhtml_Equ11))) and these expressions define the likelihood of the single observation. In a similar fashion, in a spatial Probit model, we can define the likelihood of the single observation as:![$$ \begin{aligned} P(y_{i} = 1) &amp; = P\left( {y_{i} &gt; 0|Z_{i}^{*} ,w_{ij} y_{i} } \right) \\ &amp; = P\left( {z_{i}^{*} \beta + \varepsilon_{i} &gt; 0|Z_{i}^{*} ,w_{ij} ,y_{i} } \right) \\ &amp; = P\left( { - \varepsilon_{i} \le Z_{i}^{*} \beta |Z_{i}^{*} ,w_{ij} ,y_{i} } \right) \cong \Phi (Z_{i}^{*} \beta ) \\ \end{aligned} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ27.png)(4.27)A similar expression can be derived for *P*(*y*[*i*] = 0). The approximation in the previous expression is due to the presence of heteroscedasticity which needs to be properly taken into account. In fact, generalizing the result obtained for the a-spatial Probit model (see Eq. ([4.10](#487667_2_En_4_Chapter.xhtml_Equ10))), in this case we have:![$$ P(y_{i} = 1\left| {z_{i}^{*} ,w_{ij} y_{i}^{ \bullet } ) = } \right.\Phi \left( {\frac{{z_{i}^{*} \beta }}{{\Omega_{ii} }}} \right) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ28.png)(4.28)where ![$$\Omega_{ii}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq141.png) is the i-th diagonal element of the variance–covariance matrix ([4.26](#487667_2_En_4_Chapter.xhtml_Equ26)). So, even if the error term *u* is homoscedastic, the transformed error terms *ε* are heteroscedastic.In the a-spatial Probit model, exploiting independence, the marginal probabilities are combined multiplicatively in the likelihood function ([4.13](#487667_2_En_4_Chapter.xhtml_Equ13)). However, in a spatial context this simplification is not possible and, in order to build up the likelihood, we have to evaluate simultaneously the joint probabilities at each location:![$$ P(y_{1} = 1,y_{2} = 1,\ldots,y_{n} = 1); \quad y_{i} = \left\{ {0;1} \right\} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ29.png)(4.29)In principle this probability should be evaluated through the *n*-dimensional integral:![$$ P(y_{1} = 1,y_{2} = 1,\ldots,y_{n} = 1) = \int\limits_{ - \infty }^{{\mu_{1} }} {\int\limits_{ - \infty }^{{\mu_{2} }} {\ldots\int\limits_{ - \infty }^{{\mu_{n} }} {\varphi \left( \mu \right)d\mu } } } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ30.png)(4.30)with ![$$\varphi \left( \mu \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq142.png) now representing the density function of the n-dimensional Multivariate Normal distribution expressed by:![$$ \varphi \left( \mu \right) = (2\pi )^{{ - \frac{n}{2}}} \left| \Omega \right|\exp \left[ { - \frac{1}{2}\left( {\mu^{T} \Omega \mu } \right)} \right] $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ31.png)(4.31a)

However, there is no analytical solution for a univariate normal probability distribution function and the problem becomes even more severe in the multivariate case. Since the multiple integral contained in Eq. ([4.30](#487667_2_En_4_Chapter.xhtml_Equ30)) cannot be evaluated analytically, the only solution is that of obtaining a numerical approximation.

As an additional problem, the presence of spatial dependence also introduces problems in the interpretation of the marginal effects which in this case for the *i*-th observation, is:![$$ \frac{{\partial E(y\left| {X,w_{ij} y_{j}^{ \bullet } )} \right.}}{{\partial X_{i} }} = \varphi \left( {\frac{{Z_{i}^{*} \beta_{i}^{{}} }}{{\sigma_{\varepsilon ,ii} }}} \right)\frac{{\beta_{i}^{*} }}{{\Omega_{ii} }} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ32.png)(4.31b)where, with a now obvious notation, we have set ![$$\beta_{i}^{*} = \left[ {(I - \lambda W)^{ - 1} } \right]_{ii} \beta_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq143.png).As said, there are two major problems in defining an optimal estimation strategy: a problem of endogeneity, and a problem of non-sphericity (both in the form of autocorrelation and of heteroscedasticity) of the variance–covariance matrix. In the literature various likelihood-based and moment-based alternatives were proposed starting from the early contributions of McMillen ([1992](#487667_2_En_4_Chapter.xhtml_CR75)), Pinkse and Slade ([1998](#487667_2_En_4_Chapter.xhtml_CR91)), Pinkse et al. ([2006](#487667_2_En_4_Chapter.xhtml_CR94)) and Klier and McMillen ([2008](#487667_2_En_4_Chapter.xhtml_CR65)) among the others (see Fleming, [2004](#487667_2_En_4_Chapter.xhtml_CR45) for a review). In particular here we will discuss the following estimation strategies:

1.  i.

    Maximum likelihood (ML),

2.  ii.

    Generalized method of moments (GMM) and

3.  iii.

    A linearized version of the GMM (LGMM).

A maximum likelihood estimator cannot be found analytically while the numerical procedures can be computationally very demanding. The GMM approach reduces, but does not eliminate completely the computational problems especially when dealing with very large datasets. Its linearized version represents a trade-off between accuracy and computational efficiency.

#### Maximum Likelihood

In the standard a-spatial Probit model the maximum likelihood estimators can be derived by maximizing Eq. ([4.15](#487667_2_En_4_Chapter.xhtml_Equ15)) a procedure that requires numerical optimization due to the high degree of non-linearity in the parameters. However, if we consider spatial data, by wrongly assuming independent errors, the likelihood function maximization produces estimators that are still consistent, but no longer efficient due to the fact that they neglect the information contained in the off-diagonal terms of the variance–covariance matrix. From Eqs. ([4.15](#487667_2_En_4_Chapter.xhtml_Equ15)), considering the hypothesis of normal disturbance and the Spatial Lag specification expressed in Eq. ([4.24](#487667_2_En_4_Chapter.xhtml_Equ24)), the spatial Probit log-likelihood function for a sample of dimension *n* can be expressed as:![$$ \begin{aligned} l(\beta ,\lambda \left| {Z,Wy^{ \bullet } } \right.) &amp; = \sum\limits_{i = 1}^{n} {y_{i} } \ln \Phi \left( {\frac{{\lambda \sum\limits_{i = 1}^{n} {w_{ij} y_{j}^{ \bullet } + Z_{{_{i} }}^{T} \beta } }}{{\Omega_{ii} }}} \right) \\&amp; \quad + \sum\limits_{i = 1}^{n} {(1 - y_{i} )} \ln \Phi \left( {1 - \frac{{\lambda \sum\limits_{i = 1}^{n} {w_{ij} y_{j}^{ \bullet } + Z_{{_{i} }}^{T} \beta } }}{{\Omega_{ii} }}} \right) \end{aligned} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ33.png)(4.32)The term ![$$y^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq144.png) is not observable and so, in order to derive an operational likelihood function, we have to exploit the reduced form of the model. Using ([4.25](#487667_2_En_4_Chapter.xhtml_Equ25)), the log-likelihood function can be re-written as:![$$ l(\beta ,\lambda |Z,Wy ) = \sum\limits_{i = 1}^{n} {y_{i} \ln \Phi \left( {\frac{{Z_{i}^{*T} \beta }}{{\Omega_{ii} }}} \right)} + \sum\limits_{i = 1}^{n} {(1 - y_{i} )\ln \Phi \left( {1 - \frac{{Z_{i}^{*T} \beta }}{{\Omega_{ii} }}} \right)} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ34.png)(4.33)Expression ([4.33](#487667_2_En_4_Chapter.xhtml_Equ34)) has a complicated structure that creates computational problems in the phase of the numerical maximization. To maximize such an expression, McMillen ([1992](#487667_2_En_4_Chapter.xhtml_CR75)) suggested the use of the *EM* algorithm. The *EM* algorithm (first introduced by Dempster et al., [1977](#487667_2_En_4_Chapter.xhtml_CR34)) is an iterative procedure that develops in two steps: an E-step (expectation) and an M-step (maximization). The E-step consists in calculating the expectation of the likelihood using a starting value for the unknown parameters. The M-step consists in maximizing the expected likelihood found in the E-step with respect to the unknown parameters. The two steps are iterated until the parameters converge to a stable solution which can be proved to coincide with the *ML* estimators of the original likelihood. McMillen ([1992](#487667_2_En_4_Chapter.xhtml_CR75)) suggested to generalize the *EM* algorithm to the spatial case, by replacing the binary variable with the expectation of the underlying latent variable and to maximize the expectation of the log-likelihood as if the artificial variable was the actual latent variable. In particular, in the case of the Spatial Lag Probit model ([4.25](#487667_2_En_4_Chapter.xhtml_Equ25)), the expected value can be derived as:![$$ E(y_{i}^{ \bullet } \left| {y_{i} = 1) = Z_{i} \beta + E(\varepsilon_{i} \left| {\varepsilon_{i} &gt; } \right.} \right. - Z_{{_{i} }}^{*} \beta ) + \sigma_{i} \frac{{\varphi \left( {{\raise0.7ex\hbox{${Z_{i}^{*} \beta }$} \!\mathord{\left/ {\vphantom {{Z_{i}^{*} \beta } {\Omega_{ii} }}}\right.\kern-0pt} \!\lower0.7ex\hbox{${\Omega_{ii} }$}}} \right)}}{{\Phi \left( {{\raise0.7ex\hbox{${Z_{i}^{*} \beta }$} \!\mathord{\left/ {\vphantom {{Z_{i}^{*} \beta } {\Omega_{ii} }}}\right.\kern-0pt} \!\lower0.7ex\hbox{${\Omega_{ii} }$}}} \right)}} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ35.png)(4.34)The expected value of ![$$y_{i}^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq145.png) thus obtained can be used in an *M*-step where the following log-likelihood is maximized:![$$ l = \cos t - \frac{1}{2}\ln \left| \Omega \right| - \frac{1}{2}\left( {\mu^{T} \mu } \right) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ36.png)(4.35)

In this last expression, ![$$\Omega = (I - \lambda W)^{ - 1} (I - \lambda W)^{ - T}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq146.png), ![$$\mu = (I - \lambda W)\hat{y}^{ \bullet } - Z_{i} \beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq147.png), and ![$$\hat{y}^{ \bullet }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq148.png) is the vector of the predicted values of the latent variable derived in the *E*-step.

The use of the *EM* approach presents two major problems. First of all the variance–covariance matrix ![$$\Omega$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq149.png) which is present in Eq. ([4.35](#487667_2_En_4_Chapter.xhtml_Equ36)) is unknown and needs to be properly estimated. Under this respect, McMillen ([1992](#487667_2_En_4_Chapter.xhtml_CR75)) suggested to interpret the Probit model as a non-linear weighted least square model conditional on the spatial parameter (Amemiya, [1985](#487667_2_En_4_Chapter.xhtml_CR1)), but unfortunately this approach leads biased estimators (Fleming, [2004](#487667_2_En_4_Chapter.xhtml_CR45)). Secondly, the estimation process can be very slow because the approach requires the calculation of the determinant of the matrix ![$$\Omega$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq150.png) at each iteration of the *M*-step until the process converges. Not only this operation can be very heavy computationally, but the calculation of the determinant is based on approximations that can become inaccurate when *n* is large and *W* dense, that is it contains a large number of non-zero entries.

#### Generalized Method of Moments Estimation

An alternative estimation method for a spatial version of a binary choice model was introduced by Pinkse and Slade ([1998](#487667_2_En_4_Chapter.xhtml_CR91)) who developed a *GMM* technique for a Probit model expressed in the form of a Spatial Error with heteroscedasticity.

Consider the following model expressed in a latent variable form![$$ y^{ \bullet } = Z\beta + u $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ37.png)(4.36)![$$ u = \rho Wu + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ38.png)(4.37)with ![$$\varepsilon \left| Z \right. \approx i.i.d \, N(0,\sigma_{\varepsilon }^{2} I)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq151.png). Similarly to model ([4.24](#487667_2_En_4_Chapter.xhtml_Equ24)), Eqs. ([4.36](#487667_2_En_4_Chapter.xhtml_Equ37)) and ([4.37](#487667_2_En_4_Chapter.xhtml_Equ38)) can be written in a reduced form as:![$$ y^{ \bullet } = Z\beta + (I - \rho W)^{ - 1} \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ39.png)(4.38)where ![$$u = MVN(0,\Omega )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq152.png) (see Sect. [3.​4](#487667_2_En_3_Chapter.xhtml)) and ![$$\Omega = (I - \rho W)^{ - 1} (I - \rho W^{T} )^{ - 1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq153.png) (see Eq. [3.​15](#487667_2_En_3_Chapter.xhtml)). Using Eq. ([4.15](#487667_2_En_4_Chapter.xhtml_Equ15)) the Spatial Error Probit model leads to the following log-likelihood function:![$$ l(\beta ,\rho ) = \ln \left[ {L(\beta ,\rho )} \right] = \sum\limits_{i = 1}^{n} {y_{i} } \left\{ {\ln F\left( {X_{i} \beta } \right) + (1 - y_{i} )\ln \left[ {1 - F\left( {X_{i} \beta } \right)} \right]} \right\} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ40.png)(4.39)which, in the case of the normal distribution (Probit model) and, using expression ([4.28](#487667_2_En_4_Chapter.xhtml_Equ28)) can be written as:![$$ l(\beta ,\rho \left| {Z,Wy^{ \bullet } } \right.) = \sum\limits_{i = 1}^{n} {y_{i} } \ln \Phi \left( {\frac{{z_{{_{i} }}^{T} \beta }}{{\Omega_{ii} }}} \right) + \sum\limits_{i = 1}^{n} {(1 - y_{i} )} \ln \Phi \left( {1 - \frac{{z_{{_{i} }}^{T} \beta }}{{\Omega_{ii} }}} \right) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ41.png)(4.40)Since the traditional notion of disturbances in this new context has no meaning, let us now introduce the notion of the *generalized erros* which, in the context of a Probit model, can be defined as:![$$ \tilde{u}_{i} \left( \theta \right) = \left\{ {y_{i} - \Phi \left( {\frac{{z_{{_{i} }}^{T} \beta }}{{\sigma_{i} }}} \right)} \right\}\frac{{\varphi \left( {\frac{{z_{{_{i} }}^{T} \beta }}{{\sigma_{i} }}} \right)}}{{\Phi \left( {\frac{{z_{{_{i} }}^{T} \beta }}{{\sigma_{i} }}} \right)\left\{ {1 - \Phi \left( {\frac{{z_{{_{i} }}^{T} \beta }}{{\sigma_{i} }}} \right)} \right\}}} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ42.png)(4.41)Let us further consider a set of *k* instruments whose observations are arranged in a *n*-by-*k* matrix *H.* The instruments are exogenous by definition thus suggesting the moments condition:![$$ E\left( {H^{T} \tilde{u}} \right) = 0 $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ43.png)(4.42)or, for the single *i*-th condition![$$ E\left[ {h_{i} \frac{{\left\{ {y_{i} - \Phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)} \right\}\phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)}}{{\Phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)\left\{ {1 - \Phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)} \right\}}}} \right] = 0 $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ44.png)(4.43)where h[i] indicates the *i*-th row of a matrix of instruments *H*. Finally, using the sample analogue to Eq. ([4.43](#487667_2_En_4_Chapter.xhtml_Equ44)), we have the following set of conditions:![$$ m(\beta ,\rho ) = \frac{1}{n}\sum\limits_{i = 1}^{n} {h_{i} \frac{{\left\{ {y_{i} - \Phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)} \right\}\phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)}}{{\Phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)\left\{ {1 - \Phi \left( {\frac{{z_{i}^{T} \beta }}{{\sigma_{i} }}} \right)} \right\}}}} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ45.png)(4.44)In a *GMM* procedure the number of the moments conditions is larger than the number of parameters to be estimated, so that the estimators are the solutions to the minimization problem:![$$ m(\beta ,\rho )^{T} M^{ - 1} m(\beta ,\rho ) = \min $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ46.png)(4.45)

*M* being a positive definite matrix which defines the weights assigned to each sample moments ![$$m(\beta ,\rho )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq154.png). Pinkse and Slade ([1998](#487667_2_En_4_Chapter.xhtml_CR91)) prove the consistency and asymptotic normality of the GMM procedure and derived the variance–covariance matrix of the estimators developed within a Newey and West ([1987](#487667_2_En_4_Chapter.xhtml_CR86)) framework.

The GMM estimator presents two major advantages with respect to the maximum likelihood procedure illustrated in Sect. [4.2.3](#487667_2_En_4_Chapter.xhtml_Sec8). First of all it does not rely on the assumption of normality of the disturbances. Secondly it does not require calculating the determinant and the inverse of matrices of dimension *n*-by-*n*. However, expression ([4.45](#487667_2_En_4_Chapter.xhtml_Equ46)) cannot be calculated in an analytical way and so also the *GMM* estimator can only be identified by numerically solving the minimization problem. This requires the evaluation of the variance–covariance matrix ![$$\Omega$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq155.png) repeatedly for each candidate value of the parameter ![$$\rho$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq156.png) in a numerical search and this operation can be computationally challenging due to the complex form of ![$$\Omega$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq157.png).

#### A Linearized Version of the GMM

To overcome the computational difficulties connected with both the *ML* and the *GMM* approaches, more recently Klier and McMillen ([2008](#487667_2_En_4_Chapter.xhtml_CR65)) proposed a linearized version of Pinkse and Slade’s *GMM* approach which avoids the problem of inverting *n-by-n* matrices. The paper applies the methodology to the estimation of a spatial Logit model, instead of the Probit model considered by Pinkse and Slade ([1998](#487667_2_En_4_Chapter.xhtml_CR91)). The authors start from the consideration that a spatial model is always an approximation since the true structure of dependence of the disturbances is generally unknown. So, they suggest making the approximation explicit and to linearize the non-linear model by expanding it around a reasonable starting point. This procedure will be now described.

Consider, to start, the Spatial Lag Logit model:![$$ y^{ \bullet } = \lambda Wy^{ \bullet } + Z\beta + u $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ47.png)(4.46)with ![$$u\left| X \right. \approx i.i.d. \, Logistic(0,\sigma_{u}^{2} {}_{n}I_{n} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq158.png) or expressed in the reduced form:![$$ y^{ \bullet } = (I - \lambda W)^{ - 1} (Z\beta + u) = (I - \lambda W)^{ - 1} Z\beta + (I - \lambda W)^{ - 1} u = Z^{*} \beta + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ48.png)(4.47)as in ([4.25](#487667_2_En_4_Chapter.xhtml_Equ25)). In ([4.47](#487667_2_En_4_Chapter.xhtml_Equ47)) we have that the transformed errors are no more homoscedastic so that ![$$Var(\varepsilon_{i} ) = \sigma_{i}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq159.png) or in matrix notation ![$$Var(\varepsilon ) = \hat{\Sigma }^{T} \hat{\Sigma }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq160.png) with ![$$\hat{\Sigma }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq161.png) a diagonal matrix such that:![$$ \hat{\Sigma } = \left[ {\begin{array}{*{20}c} {\sigma_{1} } &amp; 0 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; {\sigma_{2} } &amp; {} &amp; {} &amp; 0 \\ {} &amp; {} &amp; {} &amp; {} &amp; {} \\ {} &amp; {} &amp; {} &amp; {} &amp; {} \\ 0 &amp; 0 &amp; {} &amp; {} &amp; {\sigma_{n} } \\ \end{array} } \right] $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ49.png)(4.48)Let us now define the probability of success as[:]![$$ P_{i} = P(y_{1} = 1) = \frac{{\exp (Z_{i}^{**} \beta )}}{{1 + \exp (Z_{i}^{**} \beta )}} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ50.png)(4.49)due to the hypothesis that the errors are distributed according to the logistic law and with ![$$Z^{**}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq162.png) representing the variable *Z* transformed as in Eq. ([4.25](#487667_2_En_4_Chapter.xhtml_Equ25)) (that is ![$$Z^{*} = (I - \lambda W)^{ - 1} Z$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq163.png)), but also normalized to the heteroscedastic variances as ![$$Z^{**} = Z^{*} \hat{\Sigma }^{ - 1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq164.png).In this new setting, the generalized Logit residuals can be simply defined as:![$$ \tilde{u}_{i} = y_{i} - P_{i} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ51.png)(4.50)

Klier and McMillen ([2008](#487667_2_En_4_Chapter.xhtml_CR65)) start suggesting a GMM procedure which develops along the following steps:

*Step 1:* Assume an initial value for the vector of parameters, say ![$$\delta = \left( {\beta ,\lambda } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq165.png) and call these initial values ![$$\delta_{0} = \left( {\beta_{0} ,\lambda {}_{0})} \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq166.png).

*Step 2*: Use these initial values in Eq. ([4.49](#487667_2_En_4_Chapter.xhtml_Equ50)) and calculate through them the generalized residuals given by Eq. ([4.50](#487667_2_En_4_Chapter.xhtml_Equ51)). Call these generalized residuals ![$$\tilde{u}_{i}^{0} = y_{i} - P_{i0}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq167.png).

*Step 3*: Calculate the gradient terms defined as:![$$ G_{{\delta_{0} }} = \frac{{\partial P_{i0} }}{{\partial \delta_{0} }} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equq.png)*Step 4*: Regress the values thus obtained of ![$$G_{{\delta_{0} }}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq168.png) on a set of instruments, say *H*, defined as![$$ H = (I - \lambda W)^{ - 1} WZ^{**} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equr.png)

Let us call ![$$\hat{G}_{{\delta_{0} }}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq169.png) the estimates of the gradients thus obtained.

*Step 5*: Construct the new estimates of the parameters using the updating expression![$$ \delta_{1} = \delta_{0} + (\hat{G}_{0}^{T} \hat{G}_{0}^{{}} )^{ - 1} \hat{G}_{0}^{T} \tilde{u}^{0} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equs.png)In their contribution Klier and McMillen ([2008](#487667_2_En_4_Chapter.xhtml_CR65)) derived the explicit expressions for the gradients of ![$$\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq170.png) and ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq171.png), given by:![$$ G_{{\beta_{i} }} = P_{i} (1 - P_{i} )Z_{i}^{**} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ52.png)(4.51)and![$$ G_{{\lambda_{i} }} = P_{i} (1 - P_{i} )\left[ {H_{i} \beta - \frac{{Z_{i}^{**} \beta }}{{\sigma_{i}^{2} }}\Xi_{ii} } \right] $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ53.png)(4.52)with ![$$\Xi_{ii}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq172.png) the *i*-th diagonal element of matrix ![$$\Xi = (I - \lambda W)^{ - 1} W(I - \lambda W)^{ - 1} (I - \lambda W)^{ - 1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq173.png).The *GMM* procedure described above is still computationally heavy due to the fact that each step of the iteration requires the inversion of the matrix ![$$(I - \lambda W)^{ - 1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq174.png). For this reason in the same paper Klier and McMillen ([2008](#487667_2_En_4_Chapter.xhtml_CR65)) made a step further and proposed to linearize the model around the starting point ![$$\lambda_{0} = 0$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq175.png). In this starting point, in fact, no matrix need to be inverted because ![$$(I - \lambda W)^{ - 1} = I$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq176.png). Having made such assumptions, the gradient terms simplify substantially. In fact, expanding the generalized error around the initial estimates ![$$\delta_{0} = \left( {\beta_{0} ,\lambda_{0} } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq177.png) and stopping at the first linear term of the expansion, we have:![$$ \tilde{u}_{i} \cong \tilde{u}_{i}^{0} + G\left( {\delta - \delta_{0} } \right) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ54.png)(4.53)Now define the transformed generalized errors:![$$ \nu_{i} = \tilde{u}_{i}^{0} + G\delta_{0} - G\delta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ55.png)(4.54)and let ![$$M = \left( {H^{T} H} \right){}^{ - 1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq178.png). The objective function to minimize becomes:![$$ \nu^{T} H\left( {H^{T} H} \right)H{}^{T}\nu $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ56.png)(4.55)

In such a way no matrix inversion is required and the procedure reduces to an a-spatial Logit estimation followed by a two stages least squares procedure.

If the true structure of the model is captured by model ([4.46](#487667_2_En_4_Chapter.xhtml_Equ46)) and ([4.47](#487667_2_En_4_Chapter.xhtml_Equ47)), Klier and McMillen ([2008](#487667_2_En_4_Chapter.xhtml_CR65)) show that the linearization provides accurate estimates as long as the parameter ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq179.png) is small. Indeed, when ![$$\lambda &lt; 0.5$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq180.png) there is no bias, although when ![$$\lambda &gt; 0.5$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq181.png) the estimates are upward-biased. In general, the estimators obtained through the linearized model provide a good approximation to the unknown parameters although a certain loss of efficiency is the price to pay for the increased computational performances.

#### Further Computational Solutions

The need for computationally efficient procedures is still felt as an important issue in binary choices modeling even with the current powerful computer machines (see also Chapter [5](#487667_2_En_5_Chapter.xhtml)). In order to reduce the computational burden, LeSage and Pace ([2009](#487667_2_En_4_Chapter.xhtml_CR73)) suggest the use of Bayesian techniques to simulate the probabilities in a Monte Carlo Markov Chain (*MCMC*) context. The authors report that, the use of a Gibbs sampler to estimate a spatial Probit model with only 2 independent variables is a computationally intensive operation. In a simulation experiment LeSage and Pace ([2009](#487667_2_En_4_Chapter.xhtml_CR73)) reported that with a sample size of *n* = 400 and 1200 draws of the *MCMC* sampler (each repeated *m* times in the *m* step of the Gibbs procedure), the calculations required 20 minutes for *m* = 10 and 5 minutes for *m* = 2\. The time increase is proportional to *n*. Therefore if, for instance, the sample size goes up to *n* = 10,000, the time required increases to 8 hours and 49 minutes. Furthermore they also report that the computing time is less then proportional to *m* so, even reducing the *m* step to, say, *m* = 1 (at the expenses of accuracy) the time is still 1 hour and 21 minutes, which is not negligible. Thus the approach is limited to small samples because it does not eliminate the problem of inverting the *n*-by-*n W* matrices. Beron and Vijverberg ([2004](#487667_2_En_4_Chapter.xhtml_CR24)) proposed a further alternative based on *GHK* simulator to evaluate the n-dimension integral, but without succeeding to substantially reducing the computational burden. Wooldridge et al. ([2013](#487667_2_En_4_Chapter.xhtml_CR05)) suggest the use of a partial bivariate likelihood, an approach that will be discussed to a deeper extent in Sect. [5.​4](#487667_2_En_5_Chapter.xhtml).

### 4.2.4 The Spatial Tobit Model

#### Model Specification

Although Spatial versions of the probit and logit models are probably the most commonly used non-linear models in the spatial literature, in the specific area of microeconometrics, the Tobit model enjoys also a certain popularity (Amemiya, [1985](#487667_2_En_4_Chapter.xhtml_CR1); Tobin, [1958](#487667_2_En_4_Chapter.xhtml_CR101)). In recent years some studies (Flores-Lagunes & Schnier, [2012](#487667_2_En_4_Chapter.xhtml_CR46); Qu & Lee, [2012](#487667_2_En_4_Chapter.xhtml_CR96); Xu & Lee, [2015](#487667_2_En_4_Chapter.xhtml_CR107)) extended the basic Tobit model to consider spatial effects. Qu and Lee ([2012](#487667_2_En_4_Chapter.xhtml_CR96)) introduced in the literature, two distinct typologies of Spatial lag Tobit models namely: the *simultaneous SLM Tobit* model, which is expressed as:![$$ y_{i} = \max \left\{ {0,\lambda \sum\limits_{i = i}^{n} {w_{ij} y_{i} + x_{i} \beta + \varepsilon_{i} } } \right\} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ57.png)(4.56)and the *latent SLM Tobit* model, which is expressed through the latent continuous variable ![$${y}_{i}^{*}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq182.png) and is defined by the following equation:![$$ y_{i} = \max \left\{ {0,y_{i}^{*} } \right\}\,{\text{where}}\,y_{i}^{*} = \lambda \sum\limits_{i = i}^{n} {w_{ij} y_{i}^{*} + x_{i} \beta + \varepsilon_{i} } $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ58.png)(4.57)

It is fair to say that, compared to the latent SAR Tobit model, there are less studies that make use of the simultaneous specification possibly because, in this case, there is still no formal proof of the asymptotic properties of the ML estimators. Qu and Lee ([2012](#487667_2_En_4_Chapter.xhtml_CR96)) also showed that the spatial lag Tobit model can be motivated by two distinct branches of microeconomics theories. The first is the literature on peer effects from an exogenous social network in which the model represents a Nash Equilibrium where each individual maximizes its utility. The second is related to the standard econometric modeling in cases where a large share of data are equal to zero.

Apart from the Qu and Lee specification, LeSage ([2000](#487667_2_En_4_Chapter.xhtml_CR71)) and LeSage and Pace ([2009](#487667_2_En_4_Chapter.xhtml_CR73)) presented a Bayesian approach in the estimation of the latent SAR Tobit model. Similarly, Donfouet et al. ([2012](#487667_2_En_4_Chapter.xhtml_CR37)) and Autant-Bernard and LeSage ([2011](#487667_2_En_4_Chapter.xhtml_CR16)) also make use of a latent SAR Tobit model employing Bayesian tools.

#### Estimation

Qu and Lee ([2013](#487667_2_En_4_Chapter.xhtml_CR97)) showed that the log-likelihood function of the latent spatial lag Tobit model ([4.57](#487667_2_En_4_Chapter.xhtml_Equ57)) can be expressed as:![$$\begin{aligned} {l\left(\lambda ,\beta ,\sigma \right)} &amp; =\sum_{I=1}^{N}I({y}_{i}=0)\text{ln}\Phi \left(z_{i}\left(\theta \right)\right) -\frac{1}{2}\text{ln}(2\pi {\sigma }^{2})\sum_{i=1}^{n}I\left({y}_{i}&gt;0\right) \\ &amp; \quad +\text{ln}\left|{I}_{2}-\lambda {W}_{22}\right|-\frac{1}{2}\sum_{i=1}^{n}I\left({y}_{i}&gt;0\right){z}_{i}^{2}(\theta) \\ \end{aligned}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ59.png)(4.58)where, in addition to the notation previously introduced, ![$$\theta =\left(\lambda ,{\beta }{\prime},\sigma \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq183.png), W22 represents the submatrix of W which corresponds to *y*[*i*] > *0*, *I*2 is the identity matrix with the same dimension and the term *z*[*i*] is given by ![$${z}_{i}=\frac{\left({y}_{i}-\lambda {w}_{ij}{Y}_{j}-{x}_{i}\beta \right)}{\sigma }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq184.png) where *Y* = max(0, *y**). Qu and Lee ([2015](#487667_2_En_4_Chapter.xhtml_CR98)) showed that Eq. ([4.58](#487667_2_En_4_Chapter.xhtml_Equ59)) is computationally tractable and can be maximized numerically to obtain the MLE. They also established the consistency and asymptotic normality of the MLE and studied, through simulations, their finite sample performances and their robustness under non-normal disturbances.

### 4.2.5 Further Spatial Discrete Choice Models

Apart from the simple binary discrete choice models considered in this section in the econometric literature, we find various other specifications of discrete choice models including bivariate and multivariate Probit and Logit, ordered Probit and Logit, truncation, censoring, sample selection, models for count data and duration (see Greene, [2011](#487667_2_En_4_Chapter.xhtml_CR52)). Some of these topics have been treated in the spatial context (e.g., by Wang & Kockelman, [2009](#487667_2_En_4_Chapter.xhtml_CR104)), but the field is still largely unexplored.

Example 4.3 Luxury house prices in Baltimore (continued)*Let us now go back to the dataset considered in Example *[*4.2*](#487667_2_En_4_Chapter.xhtml_FPar2) *and let us test if there are spatial effects in the classification of “expansive” houses in Baltimore. In the table here below, we report the results of the estimation of a spatial* *Probit* *model using the three methodologies presented in the previous section (Maximum Likelihood,* *GMM and linearized GMM**). To facilitate the comparison we also report again the results of the estimation of the a-spatial Probit model already considered in Example *[*4.2*](#487667_2_En_4_Chapter.xhtml_FPar2)*. Notice the spatial models now include the extra parameter λ that captures the effects due to spatial dependence in* *the latent variable**.*

|   | *A-spatial probit* | *Spatial probit (ML)* | *Spatial probit (GMM)* | *Spatial* *probit (linearized* *GMM)* |
| --- | --- | --- | --- | --- |
| *Intercept* | *−2.162195 (0.000136 ***)* | *−1.02618685 (0.0930688.)* | *−0.99759055 (0.04417*)* | *−1.73088 (0.00163***)* |
| *NROOM* | *0.252867 (0.048217 *)* | *0.21958292 (0.2186963)* | *0.18258271 (0.1712854)* | *0.22432 (0.04927*)* |
| *NBATH* | *0.365626 ( 0.072704.)* | *−0.06945085(0.7766100)* | *0.01589953 (0.9363988)* | *0.21695 (0.27898)* |
| *AGE* | *−0.021129 (0.000775 ***)* | *−0.02364809(0.000***)* | *−0.02040384 (0.01461387*)* | *−0.01437 (0.03206*)* |
| *SQFT* | *0.057961 (0.003452 **)* | *0.04463416 (0.08450417.0.)* | *0.04038605 (0.02747669*)* | *0.04102 (0.04998*)* |
| *λ* |   | *0.81640265 (0.000***)* | *0.78396376 (0.0000014***)* | *1.04295 (0.00002***)* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*The first observation is that, no matter what is the estimation method selected, the spatial parameter λ is always highly significant. From the comparison between the four models a dominant role of the variable AGE also emerges as an explicative factor, whereas the role of variables like NROOM and SQFT becomes less relevant with respect to the a-spatial version of the model. This effect is due to the fact that much of the phenomenon is already explained by the spatial variations of the latent variable.*

## 4.3 Spatial Panel Data Models (Written by Giovanni Millo)

### 4.3.1 Generalities

Spatial panels are a special case of *panel* where data are observed on two dimensions: across spatial units and over time. Panel data models have become widespread with the availability of databases containing multiple observations on individual units, for example countries’ and administrative records updated continuously, periodical national surveys and, repeated measurements of various phenomena in different moments of time. Let us start presenting the a-spatial panel data model which can be expressed through the following equation:![$$ y_{it} = \alpha + \beta^{T} X_{it} + \varepsilon_{it} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ60.png)(4.59)

In Eq. ([4.59](#487667_2_En_4_Chapter.xhtml_Equ60)) the index *i* = 1, …, *n* refers to individuals (groups, countries, regions etc.), the index *t* = 1, …, *T* is the time index, *X*[*it*] is a non-stochastic vector of observations of the independent variables in individual *i* and time *t*, ![$$\varepsilon_{it}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq185.png) the innovation term such that ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq186.png) and *α* and *β* parameters to be estimated. With respect to the previous specifications of the analogous cross-sectional models (see Chapter [1](#487667_2_En_1_Chapter.xhtml)), in this context we prefer to indicate the constant *α* with a different symbol for reasons that will become apparent later. Panel datasets can have a large number of cross-sectional units observed over a few points in time (*short* *panels*, typical of microdata), a limited number of relatively long time series (*long* *panels*, or *pooled time series*, typical of financial or macroeconomic data), or even a balanced behavior between the two dimensions. The typical *spatial panel* leans toward short time series with large spatial dimensions as it usually consists of repeated observations over a sizable cross-section of spatially referenced data, like countries of the world or regions within one country or geographical areas. In all these cases, the double dimensionality of panel data allows for richer modeling possibilities than one single cross-section or time series. In particular, panel data models are used to control for *unobserved heterogeneity* related to individual-specific, time-invariant characteristics which are difficult or impossible to observe, but might lead to biased or inefficient estimates of the parameters of interest if omitted. This topic will be introduced in the next section.

### 4.3.2 Unobserved Heterogeneity and Individual Effects

To model individual heterogeneity, one often assumes that the error term has two separate components, one of which is specific to the individual and does not change over time. This is called the *unobserved effects* model. Formally we can express this model as follows:![$$ y_{it} = \alpha_{i} + \beta^{T} x_{it} + u_{i} = \alpha_{i} + \beta^{T} x_{it} + \left( {\mu_{i} + \varepsilon_{it} } \right) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ61.png)(4.60)

In the previous expression the overall (or *composite*) error ![$$u_{it}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq187.png) is broken down into two terms. The first term (*μ*[*i*]) represents *the individual error* *component* typical of location *i,* while the second term (![$$\varepsilon_{it}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq188.png)) represents the *idiosyncratic* *error component* and it is usually assumed to be well-behaved and independent from both the independent variables and the individual error component. The appropriate estimation method for model ([4.60](#487667_2_En_4_Chapter.xhtml_Equ60)) depends fundamentally on the properties of the two error components. The individual component may be either correlated or independent from the independent variables. If it is correlated, the ordinary least squares (*OLS*) estimator for *β* would be inconsistent, so it is customary to treat the *μ*[*i*] as a further set of *n* parameters to be estimated, as if in the general model we would have *n* different intercepts, say *α*[*it*] = *α*[*i*], constant with respect to *t*. In this sense the error component *μ*[*i*] will be assumed to include the intercept term *α*[*i*]. This model is referred to in the literature as *fixed effects* (or *within* or *least squares* dummy variables) model and it is usually estimated using *OLS* on transformed data, a procedure that guarantees consistent estimates for *β* (see Baltagi, [2008](#487667_2_En_4_Chapter.xhtml_CR17)). Conversely, if the individual-specific component *μ*[*i*] is assumed to be uncorrelated with the regressors, we have a situation which is usually referred to in the literature as *random* *effects*. In this case, the overall error, *u*[*it*], is also uncorrelated with the independent variables so that the *OLS* criterion leads to consistent estimators. However, the common error component over individuals induces a correlation across the composite error terms, which is responsible of a loss in the efficiency of the *OLS* estimator, so that we have to resort to some form of feasible generalized least squares (*GLS*) estimators based on the estimation of the variance of the two error components. Finally, if the individual component is missing altogether, a pooled *OLS* estimation is the most efficient criterion for *β*. This set of assumptions is usually labeled as *pooling model*, although this term more formally refers to the errors’ properties and to the associated appropriate estimation method rather than to the model itself. The panel literature has recently considered panel regression models with a spatially lagged dependent variable or spatially autocorrelated disturbances, both in the context of fixed and random effects specifications (Lee & Yu, [2010a](#487667_2_En_4_Chapter.xhtml_CR68)). We will devote the next sections of this chapter to discuss some of the most commonly used specifications and related estimation techniques.

Example 4.4 Munnell’s model of public capital productivity*The Munnell (*[1990](#487667_2_En_4_Chapter.xhtml_CR83)*) model of public capital productivity expresses the level of Gross Domestic Product (GDP) in each State of the United States (excluding the “islands” Alaska and Hawaii and the district of Columbia, for a total of 48 States. See Example *[*3.2*](#487667_2_En_3_Chapter.xhtml) *for the map) observed over the years between 1970 and 1986, through a production function where the explanatory variables considered are the endowment of public capital (roads, water facilities and other utilities, coded as “pcap”), private capital (coded as “pc”) and employment (“emp”). The unemployment rate (“unemp”) is added in order to proxy for the effects of the business cycle. The model can be expressed formally as follows:*![$$ \log (GDP)_{it} = \alpha + \beta_{1} \log (pcap_{it} ) + \beta_{2} \log (pc_{it} ) + \beta_{3} \log (emp_{it} ) + \beta_{4} unemp_{it} + \varepsilon_{it} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equt.png)*In this example we consider a subset of the original data including only the observations between 1970 and 1974\. The dataset used are not reported here for succinctness. The original model proposed by Munnell (*[1990](#487667_2_En_4_Chapter.xhtml_CR83)*) was estimated using OLS, which amounts to pooling all observations together under the assumption of no individual components. The results are reported in the table here below:*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *1.2054162* | *0.1151322* | *10.4698* | *<2.2e−16 **** |
| *log(pcap)* | *0.2140447* | *0.0355133* | *6.0272* | *6.405e−09 **** |
| *log(pc)* | *0.3421465* | *0.0212932* | *16.0684* | *<2.2e−16 **** |
| *log(emp)* | *0.5113731* | *0.0261593* | *19.5484* | *<2.2e−16 **** |
| *unemp* | *0.0118651* | *0.0047056* | *2.5215* | *0.01235 ** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*where the intercept and all variables considered in the model are significant. However, as Baltagi and Pinnoi (*[1995](#487667_2_En_4_Chapter.xhtml_CR19)*) observed, OLS are inefficient if we suspect the errors to display a random component, and random* *effects* *estimators can provide better estimates. A random effects model estimated on the same data provides the following results:*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *1.6794841* | *0.1961392* | *8.5627* | *<2.2e−16 **** |
| *log(pcap)* | *0.0946853* | *0.0525858* | *1.8006* | *0.0717678* |
| *log(pc)* | *0.3411077* | *0.0424213* | *8.0409* | *8.915e−16 **** |
| *log(emp)* | *0.6272028* | *0.0377440* | *16.6173* | *<2.2e−16 **** |
| *unemp* | *−0.0100228* | *0.0026808* | *−3.7388* | *0.0001849 **** |
| *φ variance component* | *17.5966* | *4.2466* | *4.1437* | *3.418e−05 **** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*As it turns out, the significance of public capital is spurious, and it disappears if individual error components are considered (see also Example 3 in Baltagi,* [2008](#487667_2_En_4_Chapter.xhtml_CR17)*).*

### 4.3.3 Spatial Panel Models with Random Effects

In a random effects specification, the unobserved individual effects are assumed to be uncorrelated with the other explanatory variables in the model, and can therefore be safely treated as components of the error term (see, e.g., Wooldridge, [2002](#487667_2_En_4_Chapter.xhtml_CR106)). Within this context we can consider two alternative specifications: the Spatial Error model with random effects (*SEM-RE*) (see Baltagi et al., [2003](#487667_2_En_4_Chapter.xhtml_CR21)) and the so-called *KKP* model from the initials of the authors that originally proposed the method (see Kapoor et al., [2007](#487667_2_En_4_Chapter.xhtml_CR59)). We will treat the two specifications here below.

#### Random Effect Spatial Error Model (SEM-RE)

Let us start assuming that the individual error component is *μ*[*i*] ~ i.i.d.N(0, *σ*[*μ*]²) and that the idiosyncratic error term ![$$\varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq189.png) obeys a Spatial Error formulation such that, in each moment of time (*t* = *1,…, T*), we can write:![$$ \varepsilon_{it} = \rho W\varepsilon_{it} + \eta_{i} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ62.png)(4.61)as in Sect. [3.​4](#487667_2_En_3_Chapter.xhtml) and consequently ![$$\varepsilon_{it} = (I - \rho W)^{ - 1} \eta_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq190.png). Let us now introduce the symbol ⊗ (known in matrix algebra as the *Kronecker* *product*) such that if ![$$A = \left[ {\begin{array}{*{20}c} {a_{11} } &amp; {a_{12} } \\ {a_{21} } &amp; {a_{22} } \\ \end{array} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq191.png) and ![$$C = \left[ {\begin{array}{*{20}c} {c_{11} } &amp; {c_{12} } \\ {c_{21} } &amp; {c_{22} } \\ \end{array} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq192.png), then ![$$A \otimes C = \left[ {\begin{array}{*{20}c} {a_{11} C} &amp; {a_{12} C} \\ {a_{21} C} &amp; {a_{22} C} \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} {\begin{array}{*{20}c} {a_{11} c_{11} } &amp; {a_{11} c_{12} } \\ {a_{11} c_{21} } &amp; {a_{11} c_{22} } \\ \end{array} } &amp; {\begin{array}{*{20}c} {a_{11} c_{11} } &amp; {a_{21} c_{12} } \\ {a_{21} c_{21} } &amp; {a_{21} c_{22} } \\ \end{array} } \\ {\begin{array}{*{20}c} {a_{12} c_{11} } &amp; {a_{12} c_{12} } \\ {a_{12} c_{21} } &amp; {a_{12} c_{22} } \\ \end{array} } &amp; {\begin{array}{*{20}c} {a_{22} c_{11} } &amp; {a_{22} c_{12} } \\ {a_{22} c_{21} } &amp; {a_{22} c_{22} } \\ \end{array} } \\ \end{array} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq193.png). Furthermore, in order to simplify the notation, from now on let us also define the matrix *B* = (*I*[*n*] − *ρW*), with *I*[*n*] an *n*-by-*n* identity matrix, *W* the usual spatial weight matrix and *ρ* the spatial error dependence parameter. So, for the whole panel we can rewrite the idiosyncratic error in a compact way as:![$$ \varepsilon = \left( {I_{T} \otimes B_{{}}^{ - 1} } \right)\eta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ63.png)(4.62)with *η* an *nT-*by*-nT* vector of the disturbances such that ![$$\eta \approx n.i.d.N(0,\sigma_{\eta }^{2} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq194.png). As a consequence, the composite error term ![$$u_{i} = \left( {\mu_{i} + \varepsilon_{it} } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq195.png) can be written in a compact way as:![$$ u = \left( {i_{T} \otimes I_{n}^{{}} } \right)\mu \left( {I_{T} \otimes B_{N}^{ - 1} } \right)e $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ64.png)(4.63)with *i*[*T*] a vector of ones of dimension *T* and *I*[*T*] a *T*-by-*T* identity matrix. Now, let us define ![$$J_{T} = i_{T} i_{T}^{T}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq196.png) as a *T* × *T* matrix of ones. After some straightforward algebra, the variance–covariance matrix of the composite error can be written as:![$$_{nT} \Omega_{nT,u} = \sigma_{\mu }^{2} \left( {J_{T} \otimes I_{n} } \right) + \sigma_{e}^{2} \left( {I_{T} \otimes B_{n}^{T} B_{n} } \right)^{ - 1} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ65.png)(4.64)which allows to derive the likelihood function for estimation and hypothesis testing purposes (see below).

#### The KPP Specification

An alternative specification for the disturbances was considered in Kapoor et al. ([2007](#487667_2_En_4_Chapter.xhtml_CR59)) and it is known with the acronym *KKP*. In the quoted paper the authors assume that a spatial correlation structure could be applied to both the individual effects and the other error components. Although the two data generating processes look similar, they do imply different spatial spillover mechanisms governed by a different structure of the implied variance–covariance matrix. In this case the composite disturbance term, ![$$u = \left( {i_{T} \otimes I_{n} } \right)\mu + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq197.png), is assumed to follow a first-order spatial autoregressive process of the form:![$$ u = \rho \left( {I_{T} \otimes W} \right)u + \eta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ66.png)(4.65)with all the symbols already defined. It follows that the variance–covariance matrix of the composite error *u* can now be expressed as:![$$_{nT} \Omega_{nT,u} = \left( {I_{T} \otimes B^{ - 1} } \right)\Omega_{\varepsilon } \left( {I_{T} \otimes B^{ - T} } \right) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ67.png)(4.66)where ![$$\Omega_{\varepsilon } = \sigma_{\mu }^{2} J_{T} + \sigma_{\eta }^{2} I_{T} \otimes I_{n}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq198.png) is the typical variance–covariance matrix of a one-way error component model. As Baltagi et al. ([2013](#487667_2_En_4_Chapter.xhtml_CR20)) observe, the economic meaning of the *SEM*-*RE* and the one implied by *KKP* model is very different. In the first model only the time-varying components diffuse spatially, while in the second also the spatial spillovers display a permanent component.

### 4.3.4 Spatial Panel Models with Fixed Effects

As observed in Sect. [4.3.2](#487667_2_En_4_Chapter.xhtml_Sec20), if individual effects are uncorrelated with the independent variables, they can be considered as a component of the error term and treated in a generalized least squares fashion. Conversely, if we relax this hypothesis then this strategy leads to inconsistency. In this circumstance we have to resort to the so-called *fixed effects* methods: the individual effects will have to be estimated or, more frequently, just eliminated by first differencing the data, a procedure often called *time-demeaning* (Wooldridge, [2002](#487667_2_En_4_Chapter.xhtml_CR106)). From a statistical sampling viewpoint, the random effects hypothesis is considered consistent with sampling individuals from a potentially infinite population, which has led Elhorst ([2009](#487667_2_En_4_Chapter.xhtml_CR42)) to dismiss its practical utility in spatial econometric contexts, where sampling typically takes place over a fixed set of countries or regions. Nevertheless, the modern approach to the issue (tracing back to Mundlak, [1978](#487667_2_En_4_Chapter.xhtml_CR82) and summarized, among others, in Wooldridge, [2002](#487667_2_En_4_Chapter.xhtml_CR106)), centers on the statistical properties of the individual effects, which, despite traditional terminology, are always considered as random variates, the crucial distinction becoming whether one can assume them to be uncorrelated with the regressors or not. Hence, the distinction between fixed and random effects should better be regarded as an empirical issue. The Hausman ([1978](#487667_2_En_4_Chapter.xhtml_CR55)) test is the standard device for assessing the hypothesis of no correlation, and hence of using random effects methods. In a spatial setting, Lee and Yu ([2012](#487667_2_En_4_Chapter.xhtml_CR70)) give an extensive treatment of this topic.

### 4.3.5 Estimation

Spatial panel models expressed in terms of either random or fixed effects, can be estimated by maximum likelihood (*ML*) or by generalized method of moments (*GMM*) procedures. In general terms, *ML* is most efficient provided all distributional assumptions are met; it is also by far the most computationally intensive method, *GMM* being much easier to calculate. With respect to *ML, GMM* estimators also relax the normality assumption (an exception is discussed below) and, therefore, provide more robust estimates. All model specifications discussed in Sects. [4.3.3](#487667_2_En_4_Chapter.xhtml_Sec21) and [4.3.4](#487667_2_En_4_Chapter.xhtml_Sec24) can be estimated by either method. An exception is made for the specification reported in Eq. ([4.60](#487667_2_En_4_Chapter.xhtml_Equ61)), where the individual effects are independent across individuals. In fact, the only random effect specification for which *GMM* estimators are available is represented by the *KKP* model. In the following section “[Maximum Likelihood Estimation](#487667_2_En_4_Chapter.xhtml_Sec26)” we take a *ML* perspective, while we will devote the next section to the *GMM* alternative.

#### Maximum Likelihood Estimation

The standard procedures developed for *ML* estimation of Spatial Lag and Spatial Error panels are due to Elhorst ([2003](#487667_2_En_4_Chapter.xhtml_CR41)). His approach is based on a combination of the time-demeaning technique familiar from standard panel data Wooldridge ([2002](#487667_2_En_4_Chapter.xhtml_CR106)), with Anselin’s Maximum Likelihood framework. Data are transformed through an operation called *time-demeaning* which consists in subtracting the temporal mean from each observation in order to eliminate the individual spatial effects. After time-demeaning the standard Spatial Lag or Spatial Error estimators can be applied to the transformed data so that the first-order conditions simplify to those of *OLS*, with an additional spatial filter on *y* in the Spatial Lag case. We will illustrate separately the two cases of fixed effects and random effects here below.

##### Fixed Effect Model

From a computational point of view, according to the framework introduced by Elhorst ([2003](#487667_2_En_4_Chapter.xhtml_CR41)), fixed effects estimation of spatial panel models is accomplished as a pooled estimation on time-demeaned data. Let us start considering the panel version of the **Spatial Lag** **model** described in Sect. [3.​5](#487667_2_En_3_Chapter.xhtml). In this case, following Elhorst ([2003](#487667_2_En_4_Chapter.xhtml_CR41)), in order to estimate the parameters we need to correct the likelihood of the pooled model by adding a spatial filtering on *y* using the filter ![$$I_{T} \otimes A$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq199.png), with ![$$A = (I_{n} - \lambda W)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq200.png) and ![$$\lambda$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq201.png) being, as usual, the spatial lag parameter. We also need to consider the explicit expression for the determinant of the spatial filter matrix ![$$\left| {I_{T} \otimes A} \right|$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq202.png) which, in this case, is equal to ![$$\left| A \right|$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq203.png) to the power of *T*. The validity of Elhorst’s procedures relies on a property that guarantees that ![$$\Sigma \left( {I_{n} \otimes A} \right)y = \left( {I_{n} \otimes A} \right)\Sigma y$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq204.png), for each matrix ![$$\Sigma$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq205.png), so that demeaning the spatially lagged data is equivalent to spatially lagging the demeaned data (see Kapoor et al., [2007](#487667_2_En_4_Chapter.xhtml_CR59); Mutl & Pfaffermayr, [2011](#487667_2_En_4_Chapter.xhtml_CR85)).

An efficient two-steps iterative estimation procedure can be obtained as follows. First of all, let us consider the vector of the *demeaned* values for *X* and *Y* defined as:![$$ \tilde{y}_{it} = y_{it} - \overline{y}_{i} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ68.png)(4.67)with ![$$\overline{y}_{i} = \frac{{\sum\limits_{t = 1}^{T} {y_{it} } }}{T}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq206.png) the time mean at location *i* and similarly for *X*. This operation has the effect of removing the constant term from the regression. Secondly, consider the residuals derived from the demeaned model with a further spatial filter on *y*, defined as:![$$ \tilde{\eta } = (I_{T} \otimes A)\tilde{y} - \tilde{X}\beta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ69.png)(4.68)Thirdly, we can derive the likelihood, concentrated with respect to *β* and ![$$\sigma_{\eta }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq207.png):![$$ l = const - \frac{nT}{2}\ln (\sigma_{e}^{2} ) + T\ln |A| - \frac{nT}{2}\ln (\tilde{\eta }^{T} \tilde{\eta }) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ70.png)(4.69)that can be maximized with respect to *λ.* The value of *λ* thus obtained is used in a Generalized Least Squares step, imposing the following first-order conditions:![$$ \hat{\beta } = \left( {\tilde{X}^{T} \tilde{X}} \right)^{ - 1} \tilde{X}\left( {I_{T} \otimes A} \right)\tilde{y} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ71.png)(4.70)and![$$ \sigma_{\eta }^{2} = \frac{{\tilde{\eta }^{T} \tilde{\eta }}}{nT} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ72.png)(4.71)

In this way we obtain a new expression for the errors to be used in Eq. ([4.68](#487667_2_En_4_Chapter.xhtml_Equ69)). The procedure is then iterated until convergence.

Elhorst’s procedure can be easily adapted to the **Spatial Error** **Model** specification. Again, an efficient two-step procedure can be based on concentrating the likelihood with respect to *β* and ![$$\sigma_{\eta }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq208.png) as:![$$ l = const - \frac{nT}{2}\ln (\sigma_{\eta }^{2} ) + T\ln |B| - \frac{nT}{2}\ln (\tilde{\eta }^{T} \tilde{\eta }) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ73.png)(4.72)where the residuals from the demeaned model are now filtered through:![$$ \tilde{\eta } = (I_{T} \otimes B)\tilde{y} - \tilde{X}\beta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ74.png)(4.73)with ![$$B = (I - \rho W)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq209.png). Expression ([4.72](#487667_2_En_4_Chapter.xhtml_Equ73)) can then be maximized with respect to *ρ.* Again as before, the value of *ρ* obtained from the maximization of Eq. ([4.72](#487667_2_En_4_Chapter.xhtml_Equ73)) is used in a Generalized Least Squares step, imposing the following first-order conditions:![$$ \hat{\beta } = \left( {\tilde{X}^{T} \tilde{X}} \right)^{ - 1} \tilde{X}\tilde{y} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ75.png)(4.74)and![$$ \sigma_{\eta }^{2} = \frac{{\tilde{\eta }^{T} \tilde{\eta }}}{nT} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ76.png)(4.75)obtaining new expressions for the errors to be used in Eq. ([4.73](#487667_2_En_4_Chapter.xhtml_Equ74)) and the procedure can be iterated until convergence.

Although not explicitly stated by the author, Elhorst’s methodology is also easily extended to the SARAR specification (for an application see Millo & Pasini, [2010](#487667_2_En_4_Chapter.xhtml_CR80)).

While still representing the standard in the applied practice and in the available software, Elhorst’s procedure has been criticized by Anselin et al. ([2008](#487667_2_En_4_Chapter.xhtml_CR2)) because the operation of time-demeaning alters the properties of the joint distribution of errors, introducing serial dependence. See Lee and Yu ([2010b](#487667_2_En_4_Chapter.xhtml_CR69)) for a discussion of the issue, and Millo and Piras ([2012](#487667_2_En_4_Chapter.xhtml_CR81)) for an evaluation of its practical significance through Monte Carlo simulation. To solve the problem, Lee and Yu ([2010a](#487667_2_En_4_Chapter.xhtml_CR68)) suggest a different orthonormal transformation of the data.

##### Random Effects

The standard algorithms for the estimation of the Spatial Lag and Spatial Error versions of spatial panels with random effects are due to Elhorst ([2003](#487667_2_En_4_Chapter.xhtml_CR41)). His approach is based on the partial time-demeaning technique (Wooldridge, [2002](#487667_2_En_4_Chapter.xhtml_CR106)) with Anselin’s Maximum Likelihood framework: once data are quasi-time-demeaned in order to eliminate the random effects structure, then standard Spatial Lag or Spatial Error models estimators can be applied to the transformed data so that the first-order conditions simplify to those of OLS, plus a spatial filter on *y* in the Spatial Lag case (see Millo, [2013](#487667_2_En_4_Chapter.xhtml_CR79)). Here we will instead consider untransformed data and we will specify the random effects of either type as a feature of the error covariance. The general likelihood function for the **Random** **Effect** **Spatial Lag** panel model combined with any error covariance structure Σ represents the panel data version of Eq. ([3.​49](#487667_2_En_3_Chapter.xhtml)):![$$ \begin{aligned} l &amp; = const - \frac{nT}{2}\ln (\sigma_{\eta }^{2} ) + \frac{1}{2}\ln |\Sigma | + T\ln |A| \\ &amp; \quad - \frac{1}{{2\sigma_{\eta }^{2} }}\frac{{\left[ {\left( {I_{T} \otimes A} \right)y - X\beta } \right]^{T} \Sigma^{ - 1} \left[ {\left( {I_{T} \otimes A} \right)y - X\beta } \right]}}{nT} \end {aligned}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ77.png)(4.76)with Σ the composite error variance–covariance matrix. An iterative procedure *à-là*-*Oberhofer* and Kmenta ([1974](#487667_2_En_4_Chapter.xhtml_CR87)) can be employed to obtain the maximum likelihood estimates of the unknown parameters. Starting from an initial value for the spatial lag parameter *λ* and the error covariance parameters, we obtain estimates for *β* and ![$$\sigma_{\eta }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq210.png) from the first-order conditions:![$$ \hat{\beta } = (X^{T} \Sigma^{ - 1} X)^{ - 1} X^{T} \Sigma^{ - 1} \left( {I_{T} \otimes A} \right)y $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ78.png)(4.77)and![$$ \sigma_{\eta }^{2} = \frac{{\left[ {\left( {I_{T} \otimes A} \right)y - X\beta } \right]^{T} \Sigma^{ - 1} \left[ {\left( {I_{T} \otimes A} \right)y - X\beta } \right]}}{nT} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ79.png)(4.78)The likelihood reported in Eq. ([4.76](#487667_2_En_4_Chapter.xhtml_Equ77)) can be concentrated and maximized with respect to the parameters contained in *A* and Σ. The estimated values are then used to update the expression for Σ^(−1). These steps are repeated until convergence. In other words, for any specific Σ, the estimation can be operationalized by a two steps iterative procedure that alternates between GLS (for *β* and ![$$\sigma_{\eta }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq211.png)) and concentrated likelihood (for the remaining parameters) until convergence. This general scheme can be applied to the random effects case. For example, the Spatial Lag model with random effects (SLM-RE) can be written as a combination of a spatial filtering on the dependent variable *y* and a random effects structure for the disturbances. More formally, we have:![$$ \left( {I_{T} \otimes A} \right)y = X\beta + u $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ80.png)(4.79)and![$$ u = (i_{T} \otimes \mu ) + \eta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ81.png)(4.80)where the variance–covariance matrix, say ![$$\Sigma_{SLM - RE}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq212.png), is defined as ![$$\Sigma_{SLM - RE} = \phi \left( {J_{T} \otimes I_{n} } \right) + I_{nT}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq213.png) and the extra parameter *φ* is defined as:![$$ \phi = \frac{{\sigma_{\mu }^{2} }}{{\sigma_{\eta }^{2} }} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ82.png)(4.81)and represents the ratio between the variance of the individual effect and the variance of the idiosyncratic error.

As mentioned in Sect. [4.3.3](#487667_2_En_4_Chapter.xhtml_Sec21) above, the **Random Effect Spatial Error** model gives rise to two possible specifications, depending on the interaction between the spatial autoregressive effect and the individual error components.

In the first specification (*SEM-RE*), only the idiosyncratic error is spatially correlated and the model can be expressed through the following three equations:![$$ y = X\beta + u $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ83.png)(4.82)![$$ u = (i_{T} \otimes \mu ) + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ84.png)(4.83)and![$$ \varepsilon = \rho (i_{T} \otimes \mu )\varepsilon + \eta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ85.png)(4.84)with the scaled errors’ covariance expressed by:![$$ \Sigma_{SEM - RE} = J_{T} \otimes \left( {T\phi I_{n} + (B^{T} B)^{ - 1} } \right) + E_{T} \otimes \left( {B^{T} B} \right)^{ - 1} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ86.png)(4.85)having indicated ![$$\overline{J}_{T} = \frac{{J_{T} }}{T}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq214.png) and ![$$E_{T} = I_{T} - J_{T}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq215.png)*.*In the second specification (*KKP*) the same spatial model applies to both the individual and the idiosyncratic error component, and can be expressed through the set of equations:![$$ y = X\beta + u $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ87.png)(4.86)![$$ u = (i_{T} \otimes \mu ) + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ88.png)(4.87)and![$$ u = \rho (I_{T} \otimes W)u + \varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ89.png)(4.88)where the scaled errors’ covariance to be substituted into the likelihood is:![$$ \Sigma_{KKP} = \left( {\phi J_{T} + I_{T} } \right) \otimes \left( {B^{T} B} \right)^{ - 1} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ90.png)(4.89)

#### GMM Estimation

*GMM* estimators of spatial panel models are based on the strategy of alternating spatial Cochrane-Orcutt transformations to filtering out the spatial dependence with the standard *GLS* (for *RE*) or time-demeaning transformations familiar to the panel data literature. The spatial Cochrane-Orcutt transformations are in turn based on consistent estimates of the spatial parameters. Like in Kapoor et al. ([2007](#487667_2_En_4_Chapter.xhtml_CR59)) and Millo and Piras ([2012](#487667_2_En_4_Chapter.xhtml_CR81)), for the sake of simplicity we will only consider here a Spatial Error model, while referring the interested reader to Mutl and Pfaffermayr ([2011](#487667_2_En_4_Chapter.xhtml_CR85)) and Piras ([2011](#487667_2_En_4_Chapter.xhtml_CR95)) for the extension to the full model.

##### Random Effects

Kapoor et al. ([2007](#487667_2_En_4_Chapter.xhtml_CR59)) extended the generalized moment estimator suggested in Kelejian and Prucha ([1999](#487667_2_En_4_Chapter.xhtml_CR62)) for the spatial parameter of a cross-sectional model (see Sect. [3.​4.​3](#487667_2_En_3_Chapter.xhtml)) to the panel case. They outline the estimation procedure for the spatial autoregressive parameter of the error process (*ρ*) and the two variance components of the disturbance process (defined by the two terms ![$$\sigma_{1}^{2} = \sigma_{\mu }^{2} + \sigma_{\eta }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq216.png) and ![$$\sigma_{\eta }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq217.png)). Three alternative *GMM* estimators are defined on the basis of the following moment conditions:![$$ E\left[ {\begin{array}{*{20}c} {\frac{1}{n(T - 1)}\varepsilon^{T} Q_{0} \varepsilon } \\ {\frac{1}{n(T - 1)}\overline{\varepsilon }^{T} Q_{0} \overline{\varepsilon }} \\ {\frac{1}{n(T - 1)}\overline{\varepsilon }^{T} Q_{0} \varepsilon } \\ {\frac{1}{n(T - 1)}\varepsilon^{T} \varepsilon } \\ {\frac{1}{n(T - 1)}\overline{\varepsilon }^{T} \overline{\varepsilon }} \\ {\frac{1}{n(T - 1)}\overline{\varepsilon }^{T} \varepsilon } \\ \end{array} } \right] = \left[ {\begin{array}{*{20}c} {\sigma_{\eta }^{2} } \\ {\sigma_{\eta }^{2} \frac{1}{n}tr(W^{T} W)} \\ 0 \\ {\sigma_{1}^{2} } \\ {\sigma_{1}^{2} \frac{1}{n}tr(W^{T} W)} \\ 0 \\ \end{array} } \right] $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ91.png)(4.90)where, ![$$Q_{0} = \frac{{I_{T} - J_{T} }}{T}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq218.png) and *I*[*N*] is the (time-)demeaning matrix, so that ![$$Q_{0} y = \tilde{y}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq219.png) (see previous section). Furthermore, similarly to Sect. [3.​4.​3](#487667_2_En_3_Chapter.xhtml), we define ![$$\varepsilon = u - \rho \overline{u}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq220.png), ![$$\overline{\varepsilon } = \overline{u} - \rho \overline{\overline{u}}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq221.png), ![$$\overline{u} = (I_{T} \otimes W_{n} )u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq222.png) and ![$$\overline{\overline{u}} = (I_{T} \otimes W_{n} )\overline{u}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq223.png).

The estimator implied by Eq. ([4.90](#487667_2_En_4_Chapter.xhtml_Equ91)) is based on the fact that in a random effects model without a spatial lag of the dependent variable, the *OLS* estimator of *β* is consistent, therefore the *OLS* residuals can be employed in the *GMM* procedure.

The first set of *GMM* estimators is based only on the first three equations and assigns equal weights to each of them. The second set of *GMM* estimators uses all of the moment conditions and an optimal weighting scheme: the inverse of the variance–covariance matrix of the sample moments at the true parameter values under the assumption of normality (derived by Kapoor et al., [2007](#487667_2_En_4_Chapter.xhtml_CR59), who also discuss its appropriateness in the case of non-normality). Finally, the third set of *GMM* estimators uses all moment conditions, but a simplified weighting scheme, and can prove useful in case of computational difficulties in calculating the elements of the asymptotic variance–covariance matrix of the sample moments.

Using one of the above estimators, we can obtain estimates of the spatial parameter and of the variance components. The first estimator can be used to perform a spatial Cochrane-Orcutt type transformation, while, in order to eliminate individual effects, the data are further transformed by pre-multiplying them by the term ![$$I_{nT} - \left( {\frac{{1 - \sigma_{v}^{{}} }}{{\sigma_{1} }}} \right)Q_{0}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq224.png) as in the standard panel data literature. The feasible *GLS* estimator reduces in this case to an *OLS* calculated on the “doubly” transformed model. Finally, small sample inference can be based on the following expression for the parameter’s variance–covariance matrix:![$$ \Gamma = (X^{*T} \Omega_{\varepsilon }^{ - 1} X^{*} )^{ - 1} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ92.png)(4.91)where the variables *X*^* are the result of a spatial Cochrane-Orcutt type transformation of the original model (see Chapter [3](#487667_2_En_3_Chapter.xhtml)), and both *X*^* and ![$$\Omega_{\varepsilon }^{ - 1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq225.png) depend on the estimated values of *ρ*, ![$$\sigma_{\mu }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq226.png) and ![$$\sigma_{1}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq227.png).

##### Fixed Effects

A modification of the above procedure has been recently suggested for the case when the random effects assumption of uncorrelation between the individual effects and the regressors cannot reasonably be maintained. Mutl and Pfaffermayr ([2011](#487667_2_En_4_Chapter.xhtml_CR85)) note that under the fixed effects assumption *OLS* estimation of the regression equation is no longer consistent. They suggest to replace *OLS* residuals with spatial two stages least squares *within* *residuals*. In the Spatial Error case, a simple within-estimator will produce consistent estimates of the model parameters. In the quoted paper Mutl and Pfaffermayr ([2011](#487667_2_En_4_Chapter.xhtml_CR85)) reformulate the first three moments conditions of Kapoor et al. ([2007](#487667_2_En_4_Chapter.xhtml_CR59)) in terms of the within residuals and then estimate the spatial parameter *ρ* using the *GMM* procedure described in Kapoor et al. ([2007](#487667_2_En_4_Chapter.xhtml_CR59)) based only on these first three moments conditions. The model parameters are then obtained by *OLS* after a further spatial Cochrane-Orcutt type transformation of the within transformed variables.

### 4.3.6 Further Modeling Frameworks in Spatial Panel Data Modeling

The literature on spatial panel data models is growing fast in recent years. In a recent survey on the spatial econometric literature in the period 2007–2011 (Arbia, [2011](#487667_2_En_4_Chapter.xhtml_CR01)), this issue is described as the hot topic with the largest number of papers published both under the theoretical and the applied point of view. Consequently the basic framework presented here in a very synthetic way has been substantially enlarged and improved. Excellent survey papers in this area are provided by the introduction to the special issue of Journal of Applied Econometrics devoted to spatial panels (see Baltagi & Pesaran, [2007](#487667_2_En_4_Chapter.xhtml_CR18)), by a review article by Lee and Yu ([2010b](#487667_2_En_4_Chapter.xhtml_CR69)) and by a long position paper by the same authors (Lee & Yu, [2011](#487667_2_En_4_Chapter.xhtml_CR67)). The reader is referred to these surveys for more details on the wide range of topics covered in the recent literature. An important generalization of the topics briefly summarized here concerns the fact that these models are static (even if based on time series data) in the sense that they do not take into account any dynamic effects. Under this respect the literature treated both *stable* dynamic panel data models and *unstable* models to include the treatment of topics like spatial unit roots, spatial co-integration and explosive roots (Lee & Yu, [2011](#487667_2_En_4_Chapter.xhtml_CR67)).

Example 4.5 Munnell’s model of public capital productivity (continued)*Although the original focus of Munnell (*[1990](#487667_2_En_4_Chapter.xhtml_CR83)*) paper was on the significance of public capital in the social production function, the researcher might be interested in investigating the spatial properties of the error term in order to detect whether it is governed by a Spatial Error model of either the SE-RE or the KKP type. In this example we focus on the first typology, by employing a row-standardized neighborhood matrix, and estimating it by Maximum Likelihood on the same data introduced in Example *[*4.4*](#487667_2_En_4_Chapter.xhtml_FPar4)*. The results of the estimation procedure are reported here below:*

***SEM-RE model***

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *1.6220798* | *0.2127472* | *7.6244* | *2.451e−14 **** |
| *log(pcap)* | *0.0382457* | *0.0512507* | *0.7462* | *0.45552* |
| *log(pc)* | *0.3970841* | *0.0433498* | *9.1600* | *<2.2e−16 **** |
| *log(emp)* | *0.6271537* | *0.0395013* | *15.8768* | *<2.2e−16 **** |
| *unemp* | *−0.0066850* | *0.0026529* | *−2.5199* | *0.01174 ** |
| *φ variance component* | *25.946903* | *6.470930* | *4.0098* | *6.078e−05 **** |
| *ρ* | *0.595470* | *0.065178* | *9.1361* | *<2.2e−16 **** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*The estimated variance of the individual effect is much bigger than* *that of the idiosyncratic* *error, the latter showing substantial spatial correlation: the evidence in favor of a spatial process in the errors is thus strong. The estimates of the parameters* ![$$\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq228.png) *are not strikingly dissimilar from those obtained with the a-spatial random effects model reported in Example *[*4.4*](#487667_2_En_4_Chapter.xhtml_FPar4)*, but, given the above evidences, we can trust these latter estimates to be more precise as taking a statistically significant component into consideration which was neglected in the a-spatial specification of the model.*

*If one is interested in the effect of one State’s gross social product on neighboring States, then a Random* *Effect* *Spatial Lag specification seems more appropriate. The results of the estimation are reported in the following table:*

***SLM-RE model***

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *1.3671510* | *0.1970401* | *6.9384* | *3.964e−12 **** |
| *log(pcap)* | *0.1093629* | *0.0526096* | *2.0788* | *0.0376393 ** |
| *log(pc)* | *0.6066125* | *0.0376993* | *16.0908* | *<2.2e−16 **** |
| *log(emp)* | *−0.0097658* | *0.0026518* | *−3.6827* | *0.0002307 **** |
| *unemp* | *−0.0097658* | *0.0026518* | *−3.6827* | *0.0002307 **** |
| *φ variance component* | *18.7043* | *4.6822* | *3.9948* | *6.475e−05 **** |
| *λ* | *0.038789* | *0.021832* | *1.7767* | *0.07562* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*As it turns out, the estimated spatial autoregressive coefficient is low and not significant at the 5% confidence level: the evidence in favor of a SLM-RE model is thus rather weak.*

Example 4.6 A spatial panel fixed effects analysis of convergence in Italian regions*In this example we consider again* *the regional convergence* *à là Barro* *and Sala-i-Martin (1995) already presented in Example *[*1.1*](#487667_2_En_1_Chapter.xhtml) *revised under a panel context for the 20 Italian regions (see Fig. *[*2.3*](#487667_2_En_2_Chapter.xhtml) *for the geographical map). The panel version of the growth equation can be expressed as:*![$$ \log (y_{i,t + k} ) - \log (y_{it} ) = \alpha_{i} + \beta \log (y_{it} ) + \varepsilon_{it} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equu.png)*where, as already explained in Example *[*1.1*](#487667_2_En_1_Chapter.xhtml)*,* ![$$y_{it}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq229.png) *represents the per-capita GDP in year t and region i. Therefore the growth rate over a period of k years for each region i is a function of the initial level of income of the region and of an individual intercept. Looking at the issue from a panel data perspective enriches the possible interpretations, with respect to the purely cross-sectional analysis, in that it allows to control for time-persistent individual heterogeneity in the characteristics of regions. Furthermore, by treating individual effects as parameters to be estimated instead of an error component,* *a fixed effects* *specification allows the said heterogeneity to be correlated with a model’s regressors. We consider the per-capita GDP data observed each 5 years (k* = *5) for all 20 Italian regions in the period from 1960 to 1995 (data are not reported for brevity) and we regress the differences between the logarithm of real GDP (say, GDPV) and the log of five-year lagged GDP (say, l5GDPV) on l5GDPV. Let us start as usual, by estimating an a-spatial fixed effect model. The results are reported in the following table:*

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *log(l5GDPV)* | *−0.199311* | *0.014445* | *−13.798* |  < *2.2e−16 **** |

*The model’s estimation yields a negative and significant coefficient for* ![$$\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq230.png) *thus confirming convergence.*

*In order to estimate the various spatial models specifications, we consider the binary neighborhood matrix of Italian regions described in Sect.* [*2.3.2*](#487667_2_En_2_Chapter.xhtml)*. We first consider the Spatial Lag Fixed* *Effect* *model, estimated through maximum likelihood. We obtain the following results:*

***SLM-FE***

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *λ* | *0.680944* | *0.053398* | *12.7523* |  < *2.2e−16 **** |
| *log(l5GDPV)* | *−0.068823* | *0.014291* | *−4.8158* | *1.466e−06 **** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*The spatial lag parameter λ turns out very high and statistically significant. Thus growth in neighboring regions has a strong positive effect on local growth. The estimate of the convergence coefficient* ![$$\beta$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq231.png) *is still statistically significant and has the expected negative sign, but is now much lower in absolute value (although notice that it cannot be directly compared to that of models without spatial lag). This highlights a lower “speed of convergence” in the adjustment process (see Example *[*1.1*](#487667_2_En_1_Chapter.xhtml)*).*

*Next, we consider a model with a Spatial Error component, assuming that shocks to growth from neighboring regions propagate to neighbors, affecting their outcome. The results of the Spatial Error Fixed Effect model estimation are the following:*

***SEM-FE***

| *Parameter* |   | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *log(l5GDPV)* | *−0.271102* | *0.031033* | *−8.736* |  < *2.2e−16 **** |
| *ρ* | *0.780552* | *0.041063* | *19.008* |  < *2.2e−16 **** |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*The estimate of the spatial parameter of the error is very high and significant. The convergence coefficient is larger than the one obtained with the non-spatial model and it is also statistically significant.*

## 4.4 Non-stationary Spatial Econometric Models

### 4.4.1 Generalities

All the models that we have considered so far describe the relationships between variables as a mechanism that is stationary over the various geographical units. This approach presents the advantage of synthesis: one single parameter, the regression coefficient, summarizes all the complex links between the dependent variable *y* and the corresponding independent variable of the model. However, this simplification is sometimes too strong. In many empirical situations, in fact, it is unreasonable to believe that a relationship between two variables is constant in the whole geographical area and it is more sensible to conjecture that it varies in the space according to some regular pattern. For instance, if we are dealing with a large sample size observed on a large geographical space (e.g., a large country or a continent), it is thus more sensible to build up a more flexible regression mechanism where the relationship between variables is allowed to change smoothly from one place to the other. Consider the case reported in Example [3.​2](#487667_2_En_3_Chapter.xhtml), where we studied the relationship between the price of used cars and the taxes on the basis of the data observed in 48 US States. In principle one can imagine that such a relationship should be different in each State or in other words that it is spatially *non-stationary*. In many respects the heterogeneity of relationships over space may be regarded more as the rule rather than the exception first of all because there are geographical variations in people’s attitudes and preferences, and secondly because a model is often the result of a misspecification due to the difficulty to account adequately for the observed spatial variations relying only on a relatively small number of explicative variables. Many relevant variables that are at the basis of spatial differentiation can be left out of the model for the impossibility of measuring it properly or they could be represented in an incorrect functional form.

In this chapter we will introduce an alternative modeling framework that allows the consideration of non-stationary spatial relationships. We will concentrate, in particular, on the technique termed *Geographically Weighted* *Regression* (GWR). There are two important historical antecedents to this modeling strategy. The first one refers to the concept of *scan statistics* and the second to the notion of *Locally Weighted* *Regressions*. Scan statistics have a long tradition in the statistical literature (see Glaz et al., [2001](#487667_2_En_4_Chapter.xhtml_CR51), for a review) and are very popular in many applied fields like, e.g., in public health (where researcher look for common causal factors to explain unusual clusters of pathologies), in molecular biology (where clusters in DNA suggest possible origin causes for the replication of viruses), in telecommunication, in quality control and in many others. A particular case, relevant for spatial econometric applications, is that of *two*-*dimensional scan statistics*. In its essence the idea is very simple: rather than considering all available observations together, we select subsamples that are close geographically and we perform some statistical computations within these subsamples. The first examples of two-dimensional scan statistics can be found already in Chapter [3](#487667_2_En_3_Chapter.xhtml) of Sir Ronald Fisher’s book (Fisher, [1959](#487667_2_En_4_Chapter.xhtml_CR44)) who showed applications in the field of astronomy. Arbia ([1990](#487667_2_En_4_Chapter.xhtml_CR8)) proposes the use of scan statistics (referring to them with the term *moving windows*) to study spatial non-stationarity of the first- and the second-order moments of a random field. Hoh and Ott ([2012](#487667_2_En_4_Chapter.xhtml_CR56)) provide an interesting example of their use to genome screening while Paez et al. ([2008](#487667_2_En_4_Chapter.xhtml_CR90)) show their use in the study of hedonic price estimation. *Locally Weighted* *Regression* (*LWR*) is a non-parametric methodology (introduced by Cleveland & Devlin, [1988](#487667_2_En_4_Chapter.xhtml_CR30)) that can be seen as a scan statistic technique to perform a regression around a point of interest using only a limited number of training data that are somewhat *local* to that point. In Locally Weighted Regression, points are weighted by proximity to the current point using a kernel (see Sect. [4.1.3](#487667_2_En_4_Chapter.xhtml_Sec4)); a regression is then computed using the weighted points (McMillen, [1996](#487667_2_En_4_Chapter.xhtml_CR76)). The output of a Locally Weighted Regression is thus a set of separate regression estimates for each observation, but, since the technique makes use of kernel filters, it produces a smooth variation so that nearby observations will tend to display similar coefficients. Finally *Geographically Weighted* *Regression* (*GWR*) is a particular case of the *LWR* (Brundson et al., [1996](#487667_2_En_4_Chapter.xhtml_CR26); Fotheringham et al., [1998](#487667_2_En_4_Chapter.xhtml_CR47), [2002](#487667_2_En_4_Chapter.xhtml_CR48), [2007](#487667_2_En_4_Chapter.xhtml_CR49); McMillen & McDonald, [1997](#487667_2_En_4_Chapter.xhtml_CR77), [2004](#487667_2_En_4_Chapter.xhtml_CR78)) that makes use of the geographical space as a selection criterion. *GWR* provides a set of local estimates that can be mapped to produce a parameter surface which varies across the study region. These maps play a paramount role for exploring spatial heterogeneity and for understanding spatial relationships.

### 4.4.2 Geographically Weighted Regression

For each location *i,* (*i* = *1*, *2*, …, *n*) consider the following regression model (see Wheeler & Paez, [2010](#487667_2_En_4_Chapter.xhtml_CR105)):![$$ y_{i} = X_{i} \beta_{i} + \varepsilon_{i} ;\quad \, i = 1, \ldots ,n $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ93.png)(4.92)where ![$$y_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq232.png) is the *i-*th observation of the dependent variable *y* at locatio*n i*, ![$$X_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq233.png) represents the *i*-th row of the matrix of observations ![$${}_{n}X_{k} = \left[ {\begin{array}{*{20}c} 1 &amp; {X_{11} } &amp; {} &amp; {X_{1k - 1} } \\ {\ldots} &amp; {} &amp; {} &amp; {\ldots} \\ 1 &amp; {} &amp; {} &amp; {} \\ 1 &amp; {X_{n1} } &amp; {} &amp; {X_{nk - 1} } \\ \end{array} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq234.png), ![$$\beta_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq235.png) is vector of (geographically varying) unknown parameters to be estimated and ![$$\varepsilon_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq236.png) the *i*-th observation of a stochastic disturbance such that ![$$\varepsilon_{i} \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq237.png). The estimation strategy consists in estimating *n* distinct models using the following intuitive *GLS* estimator:![$$ \hat{\beta }_{i} = \left[ {X^{T} G_{i} X} \right]^{ - 1} X^{T} G_{i} y $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ94.png)(4.93)where *y* is now a *n*-by-1 vector, ![$$\hat{\beta }_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq238.png) is the *OLS* estimator of ![$$\beta_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq239.png) and ![$$G_{i} = \left[ {\begin{array}{*{20}c} {g_{i1} } &amp; 0 &amp; 0 &amp; {\ldots} &amp; 0 \\ 0 &amp; {g_{i2} } &amp; 0 &amp; {} &amp; 0 \\ {} &amp; {} &amp; {} &amp; {} &amp; {\ldots} \\ {} &amp; {} &amp; {} &amp; {} &amp; {} \\ 0 &amp; 0 &amp; {\ldots} &amp; 0 &amp; {g_{in} } \\ \end{array} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq240.png) is an *n*-by-*n* diagonal matrix specifying the set of weights for each location. The role of matrix *G* is similar to that of the familiar weight matrix *W* extensively used in the previous chapters. In fact, it selects, among the available observations, those that are relevant to forecast the behavior of *y* at location *i* by assigning them a specific weight inversely related to distance. There is, however, an important difference between the two matrices in that the number of observations to be included in each local regression (that is the number of non-zero entries of matrix ![$$G_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq241.png)) has to be large enough to preserve degrees of freedom to the regression and to allow reliable estimation of the parameters. The estimated coefficients ([4.93](#487667_2_En_4_Chapter.xhtml_Equ94)) can be interpreted, as usual, as the (local) marginal effects on the dependent variable of a unitary variation in the independent variable. *GWR* thus models semi-parametrically the essential idea (that is at the basis of all spatial econometric models) that in order to forecast the behavior of one variable in one specific location the best predictors are the nearby observations. Furthermore, limiting the estimation procedure to only neighboring observations will most likely reduce, if not completely eliminate, most of the negative effects of spatial correlation and heteroscedasticity on parameter estimates.The estimator reported in Eq. ([4.93](#487667_2_En_4_Chapter.xhtml_Equ94)), under some conditions, coincides with the one obtained by the maximization of a weighted pseudo-likelihood derived separately for each observation (see McMillen & McDonald, [2004](#487667_2_En_4_Chapter.xhtml_CR78)). The weighting scheme incorporated in matrix *G* is an essential feature of the method and depends on two crucial elements. The first concerns the choice of the kernel considered and the second the number of observations, close to location *i,* that are relevant to estimate the (spatially changing) parameter at location *i*. This second element is incorporated in a kernel’s parameter termed *bandwidth*. The choice of the appropriate bandwidth is an essential element of the procedure. Small bandwidth are preferable in order to identify local patterns, but may produce unreliable estimates being based on a small sample size. On the contrary, large bandwidth while preserving the reliability of the estimators will tend to cancel local heterogeneity. When the bandwidth is so large that it includes all observations (equally weighted), *GWR*, obviously, coincides with the standard *OLS* regression. The simplest choice of the weights is to consider the matrix *G* to be just the familiar (unstandardized) *W* matrix defined in accordance to some maximum distance neighboring criterion (see Sect. [2.​1](#487667_2_En_2_Chapter.xhtml)) without any specific weighting. More formally:![$$g_{{ij}} = \left\{ {\begin{array}{*{20}l} 1 \hfill &amp; {{\text{if}}\,d_{{ij}} &lt; d^{*} } \hfill \\ 0 \hfill &amp; {} \hfill \\ \end{array} } \right.$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ95.png)(4.94)with ![$$d_{ij}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq242.png) the distance between observation *i* and observation *j* and ![$$d^{*}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq243.png) the threshold.While in principle any of the kernels presented in Sect. [4.1.3](#487667_2_En_4_Chapter.xhtml_Sec4) could be used, in practice, the most common kernels employed in *GWR* are the following:

1.  1.*Gaussian**.* This kernel has been already considered in Sect. [4.1.3](#487667_2_En_4_Chapter.xhtml_Sec4) and in this new context can be expressed as:![$$ g_{ij} = \exp \left[ { - \frac{1}{2}\left( {\frac{{d{}_{ij}}}{\sigma }} \right)^{2} } \right] $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equv.png)with ![$$\sigma$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq244.png) a parameter, called *bandwidth**,* through which we can control the range of observations included in each subsamples.
2.  2.*Bi-square* (generalization of bi-weight, see Sect. [4.1.3](#487667_2_En_4_Chapter.xhtml_Sec4))![$$ g_{ij} = \left( {1 - \frac{{d_{ij}^{2} }}{{\sigma^{2} }}} \right)^{2} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equw.png)
3.  3.*Tri-cube*![$$ g_{ij} = \left( {1 - \frac{{d_{ij}^{3} }}{{\sigma^{3} }}} \right)^{3} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equx.png)

The bandwidth parameter ![$$\sigma$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq245.png) can be either chosen a priori or estimated from the data, a process often called *calibration*. Under this respect the most popular calibration strategy is the *cross-validation* *method*, an iterative search process that identifies, through repeated trials, the bandwidth that minimizes the root mean squared of the prediction error. (For a different approach, see e.g., Paez et al., [2002](#487667_2_En_4_Chapter.xhtml_CR89). See Wheeler & Paez, [2010](#487667_2_En_4_Chapter.xhtml_CR105) for a review.) Once the kernel function is chosen and the model calibrated, Eq. ([4.93](#487667_2_En_4_Chapter.xhtml_Equ94)) is fully specified and it can be used to estimate the model parameters. As for hypothesis testing, let us consider, as usual, the test statistics obtained by taking the difference between the value of ![$$\beta_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq246.png) under the null and under the alternative hypotheses scaled by its standard deviation (Eq. [1.​21](#487667_2_En_1_Chapter.xhtml)), that is:![$$ test = \frac{{\hat{\beta }_{i} }}{{\sqrt {Var(\hat{\beta }_{i} )} }} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ96.png)(4.95)where the scaling factor in the denominator is obtained using the *GLS* expression (Eq. [1.​48](#487667_2_En_1_Chapter.xhtml)), which, in this case, leads to:![$$ Var(\hat{\beta }_{i} ) = \sigma_{\varepsilon }^{2} A_{i} A_{i}^{T} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ97.png)(4.96)having defined ![$$A_{i} = \left( {X^{T} G_{i} X} \right)^{ - 1} X^{T} G_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq247.png). The test statistics ([4.95](#487667_2_En_4_Chapter.xhtml_Equ96)) can be used to test the validity of the regression hypothesis in each individual observation. In this sense we can observe that the effect of one independent variable on the dependent variable *y* is significant only in some specific zones of the study area and it is, conversely, irrelevant in others, thus suggesting interesting geographical patterns.

Once the model is estimated and the significance of the independent variables tested in each of the *n* estimated models, we can proceed, as usual, to test the validity of the hypotheses underlying the model. In particular, in the present context, it is of interest to test if the model’s residuals display some geographical regularity (e.g., in the form of spatial autocorrelation) that was not adequately captured by the geographically weighted procedure. The theory related to the test of spatial autocorrelation among *GWR* residuals has been developed by Leung et al. ([2000](#487667_2_En_4_Chapter.xhtml_CR74)). The approach proposed starts from the definition of pseudo-residual of the global model, defined as the residuals calculated as the difference between the observed value of *y*[*i*] in each location *i* and the estimated value on the basis of the (spatially non-stationary) parameters. These residuals are not defined in the conventional way because in each location they are computed starting from a different regression model. Once the pseudo-residuals are calculated they are used to detect possible regularities using a revised version of the familiar Moran’s *I* coefficient. An alternative to Leung et al. ([2000](#487667_2_En_4_Chapter.xhtml_CR74)) procedure was suggested by Paez et al. ([2002](#487667_2_En_4_Chapter.xhtml_CR89)).

### 4.4.3 Further Developments

The *GWR* basic methodology presented in this section represents only the starting point for further and more complex modeling strategies. The literature in this field is vast, fast-growing and still at the early stage of development under many respect (for a review, see Fotheringham et al., [2002](#487667_2_En_4_Chapter.xhtml_CR48); McMillen & McDonald, [2004](#487667_2_En_4_Chapter.xhtml_CR78); Pace & LeSage, [2004](#487667_2_En_4_Chapter.xhtml_CR88); Wheeler & Paez, [2010](#487667_2_En_4_Chapter.xhtml_CR105)). An obvious extension of the basic model presented in Sect. [4.4.2](#487667_2_En_4_Chapter.xhtml_Sec35) concerns the use of spatial econometric models belonging to the *SARAR* family in place of the simple *OLS* local regression (see Brunsdon et al*.,* [1998](#487667_2_En_4_Chapter.xhtml_CR27); Mur et al., [2008](#487667_2_En_4_Chapter.xhtml_CR84); Paez et al., [2002](#487667_2_En_4_Chapter.xhtml_CR89); Pace & LeSage, [2004](#487667_2_En_4_Chapter.xhtml_CR88)). However, this extension encounters severe computational challenges when operating with large sample size. In fact, not only the same model has to be estimated *n* times (encountering the computational issues raised several times when presenting the various models in Chapter [3](#487667_2_En_3_Chapter.xhtml)), but also the iterative search of an optimal bandwidth during the cross-validation phase involves the calculation of the determinant of an (*n* − 1)-by-(*n* − 1) matrix repeatedly at each step of the procedure. A second interesting extension is represented by a Bayesian approach to *GWR* (introduced by LeSage, [2004](#487667_2_En_4_Chapter.xhtml_CR72)) in order to solve some of the difficulties emerging in the standard approach in the presence of outliers and strong heteroscedastic phenomena. In its essence the procedure improves the method by imposing an a-priori distribution (depending on a set of hyperparameters) to the regression coefficients. A further extension concerns the application of the general *GWR* framework illustrated in this section to deal with discrete choice models (see Sect. [4.2](#487667_2_En_4_Chapter.xhtml_Sec5)). For instance McMillen and McDonald ([2004](#487667_2_En_4_Chapter.xhtml_CR78)) derive a maximum likelihood approach to the estimation of Geographically Weighted Probit models showing that through this approach much of the heteroscedasticity and autocorrelation, endemic to spatial discrete choice models (see Sect. [4.2.3](#487667_2_En_4_Chapter.xhtml_Sec8)), can be eliminated thus reducing the negative effects on consistency and efficiency of the estimators.

Example 4.7 The determinant of educational achievements in Georgia*As an example of Geographical Weighted Regressions let us consider a dataset (presented by Fotheringham et al.,* [2002](#487667_2_En_4_Chapter.xhtml_CR48)*) referring to the 159 counties of Georgia. The dataset can be downloaded from the spgwr library with the command data(Georgia).* *The dataset contains the following variables:* *Proportion of residents with a Bachelor’s degree or higher (Bach), Proportion of people living in rural neighborhood (Rural), Proportion of elderly residents (Eld), Proportion of residents who are foreign-born (FB), Proportion of residents who are living below the poverty line (Pov) and Proportion of residents who are ethnic black (Black). The dataset also contains information about the total population of each county and a series of other information about the geography of the area, like, latitude and longitude of the centroids of each counties. We consider a model that aims at explaining the percentage of Bachelor or higher degrees in one county as a function of the other variables described above (Rural, Eld, FB, Poverty and Black). The results of the standard a-spatial OLS model are reported in the following table:*

| *Parameter* | *Estimated value* | *Standard error* | *t-test* | *p-value* |
| --- | --- | --- | --- | --- |
| *Intercept* | *17.24373* | *1.75329* | *9.835* | *<2e−16 **** |
| *Rural* | *−0.07032* | *0.01358* | *−5.179* | *6.93e−07 **** |
| *Eld* | *0.01145* | *0.12953* | *0.088* | *0.929693* |
| *FB* | *1.85247* | *0.30683* | *6.037* | *1.14e−08 **** |
| *Pov* | *0.25524* | *0.07248* | *−3.522* | *0.000566 **** |
| *Black* | *0.04911* | *0.02648* | *1.854* | *0.065602* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*Multiple R-squared: 0.5884, Adjusted R-squared: 0.575*

*F-statistic: 43.75 on 5 and 153 DF, p-value: < 2.2e−16*

*A Geographically weighted regression model can be then estimated using a Gauss kernel and having identified the* *optimal bandwidth* *using* *the cross-validation* *iterative method. Some summary results are reported in the following table for each of the estimated parameter:*

| *Parameter* | *Minimum* | *First quartile* | *Median* | *Third quartile* | *Maximum* | *Range* | *Global (OLS)* |
| --- | --- | --- | --- | --- | --- | --- | --- |
| *Intercept* | *14.170000* | *15.350000* | *17.050000* | *18.200000* | *18.860000* | *4.69* | *17.2437* |
| *Rural* | *−0.081350* | *−0.073480* | *−0.064850* | *−0.055110* | *−0.051080* | *0.03027* | *−0.0703* |
| *Eld* | *−0.191200* | *−0.094630* | *−0.065330* | *−0.032360* | *0.012500* | *0.2037* | *0.0114* |
| *FB* | *0.854300* | *1.282000* | *2.031000* | *2.796000* | *3.138000* | *2.2837* | *1.8525* |
| *Pov* | *−0.304800* | *−0.258100* | *−0.196100* | *−0.115100* | *−0.034210* | *0.27059* | *−0.2552* |
| *Black* | *−0.016900* | *0.006347* | *0.031610* | *0.060620* | *0.087210* | *0.07031* | *0.0491* |

*In the last column of the previous table we reported again the results obtained with OLS for the sake of comparison. The results show a high variability of the local coefficients around the global value. Notice that in some cases the parameters can assume in different location the opposite sign (variables “Eld” and “Black”). So in some zones of the study area there is a positive relationship between, e.g., the variable “Bach” and “Black” while in other zones this relationship is positive. As an example, the map reported in the following figure (a) shows the geographical variability of the regression coefficients related to the variable “Black” (darker shades refer to positive coefficients, lighter shades to negative coefficients). It is evident the lack* *of homogeneity* *of the coefficients with a clear pattern decreasing from South-West to North-East. Thus the variable “Percentage of Black people” has a positive impact on the variable “Percentage of Bachelor” in the South and in the Western counties, but, in contrast, a negative impact in the North-Eastern counties. Notice the smoothness of the map which an intrinsic feature of the method deriving from to the use of a kernel inversely proportional to distance. The following figure (b) reports the frequency distribution of the estimated GWR coefficients for the variable “Percentage of Black people” which also highlights the presence of both positive and negative coefficients.*

![](images/487667_2_En_4_Chapter/487667_2_En_4_Figb_HTML.png)

A map and a line graph. a. A map of Georgia in gradient shades. The majority of the regions are in dark shade. b. A line graph of the frequency versus breaks. The line first rises steeply, then fluctuates, followed by a steep rise and a steep decline.

## 4.5 Bayesian Spatial Models

Bayesian inference is based on the celebrated theorem ascribed to the reverend Thomas Bayes (Bayes & Price, [1763](#487667_2_En_4_Chapter.xhtml_CR23)) which can be expressed as follows:![$$\pi (\theta \left|y)\right.=\frac{\pi (y\left|\theta )\pi (\theta )\right.}{\pi (y)}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ98.png)(4.97)

In Eq. ([4.97](#487667_2_En_4_Chapter.xhtml_Equ98)), the symbol ![$$\pi $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq248.png) denotes a density function, ![$$ \theta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq249.png) represents the vector of the model’s parameters, *y* are the observed values of a random variable *Y*, ![$$ \pi (y|\theta ) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq250.png) is the *likelihood* of the model, ![$$ \pi (\theta ) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq251.png) is called the *prior* distribution of the parameters in the model and ![$$ \pi (y) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq252.png) is a normalizing constant which is only a function of the data.

Formula ([4.97](#487667_2_En_4_Chapter.xhtml_Equ98)) can be seen as a formal way of modifying the likelihood function incorporating in the inferential process not only the empirical observations, but also our prior knowledge about the parameters. The term ![$$\pi (\theta \left|y)\right.$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq253.png) in the left-hand side represents the so-termed *posterior distribution* which takes into account both what we learn from the data (the *likelihood*) and what we know a priori about the parameters to be estimated (the *prior*). Indeed, in many, if not all, circumstances, prior to the estimation phase, we already know something about the parameters or, at least, we have some belief about them that was formed in a subjective way.

Fitting a Bayesian model means maximizing *π*(*θ*∣*y*) instead of the classical likelihood term *π*(*y*|*θ*). This method is called the Maximum a Posteriori (or MAP). Using expression ([4.97](#487667_2_En_4_Chapter.xhtml_Equ98)) we can obtain a MAP estimation of the vector of parameters θ by maximizing the log-prior plus the log-likelihood, while the term *π*(*y*) is a constant which is inferentially irrelevant and can be ignored in the estimation phase.

Stated in this way the problem may seem trivial in that, with respect to a standard maximum likelihood approach, we only have to substitute the term *π*(*y*|*θ*) with the term *π*(*θ*∣*y*) in the maximizing procedures. However, depending on the form of the likelihood function and of the prior distribution, the calculation of the posterior distribution can be complicated and its maximization computationally demanding.

To face this situation, several computational approaches have been proposed in the literature which make use of the general idea of Markov Chain Monte Carlo (MCMC) methods (Brooks et al., [2011](#487667_2_En_4_Chapter.xhtml_CR25); Gilks et al., [1996](#487667_2_En_4_Chapter.xhtml_CR50)).

To introduce the Bayesian approach in regression, let us consider, to start, the standard linear regression model introduced in Eq. ([1.​1](#487667_2_En_1_Chapter.xhtml)). Assuming that errors are distributed normally, with zero mean and constant variance *σ*², the model can be expressed as:![$$ {\mathbf{y}} \sim N({\mathbf{X}}\beta ,\sigma^{2} {\mathbf{I}}_{N} ) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equy.png)and its log-likelihood (see Eq. ([1.​13](#487667_2_En_1_Chapter.xhtml))) as:![$$ \begin{aligned} l(y\left|\beta ,{\sigma }^{2})\right. l(\beta ,\sigma_{\varepsilon }^{2} ) &amp; = \ln \left[ {L(\beta ,\sigma_{\varepsilon }^{2} )} \right] \\ &amp; = \cos t - \frac{n}{2}\ln \left( {\sigma_{\varepsilon }^{2} } \right) - \frac{{(y - X\beta )^{T} (y - X\beta )}}{{2\sigma_{\varepsilon }^{2} }} \end {aligned}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ99.png)(4.98)From the Bayes rule ([4.97](#487667_2_En_4_Chapter.xhtml_Equ98)), we have that:![$$P\left(\beta ,{\sigma }^{2}|y\right)=\frac{P(\beta ,{\sigma }^{2},y)}{P(y)}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ100.png)(4.99)By repeatedly applying Bayes theorem we have:![$$P\left(\beta ,{\sigma }^{2},y\right)=P\left(\beta {,\sigma }^{2}\right)P\left(y\left|{\beta ,\sigma }^{2}\right. \right)=P\left({\sigma }^{2}\right)P\left(\beta \left|{\sigma }^{2}\right.\right)P\left(y\left|{\beta ,\sigma }^{2}\right.\right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ101.png)(4.100)So that, from Eq. ([4.97](#487667_2_En_4_Chapter.xhtml_Equ98)):![$$ \begin{aligned} P(\beta ,\sigma^{2} |y) &amp; = \frac{{P(\beta ,\sigma^{2} ,y)}}{P(y)} \\ &amp; = \frac{{P(\sigma^{2} )P(\beta |\sigma^{2} )P(y|\beta ,\sigma^{2} )}}{P(y)} \propto P(\sigma^{2} )P(\beta |\sigma^{2} )P(y|\beta ,\sigma^{2} ) \\ \end{aligned} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ102.png)(4.101)

With the symbol ![$$\propto $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq254.png) indication proportionality, since the term P(y) in the denominator is constant for any given sample.

In Eq. ([4.101](#487667_2_En_4_Chapter.xhtml_Equ102)) the term ![$$P\left(y\left|{\beta ,\sigma }^{2}\right.\right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq255.png) represents the likelihood of the model (derived in Eq. ([4.98](#487667_2_En_4_Chapter.xhtml_Equ99))), whereas the terms ![$$P\left({\sigma }^{2}\right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq256.png) and ![$$P\left(\beta \left|{\sigma }^{2}\right.\right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq257.png) are the priors of the models’ parameters that need to be properly specified.

For instance, for model ([1.​1](#487667_2_En_1_Chapter.xhtml)) we can specify the priors a follows:![$$ \left( {\beta |\sigma^{2} } \right) \sim N(\mu_{\beta } ,\sigma_{\beta }^{2} )\,\,{\text{and}} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ103.png)(4.102)![$$P\left({\sigma }^{2}\right)\sim {G}^{-1}(a,b)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ104.png)(4.103)where ![$${G}^{-1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq258.png) indicates the density of an inverted Gamma distribution with shape parameter “a” and scale parameter “b”. These two priors are said to be the *conjugate Normal Inverse**-Gamma* in the sense that the outcoming posterior distribution is normal, thus belonging to the same family of distributions of the prior.

In this particular case of conjugate priors, we can derive a closed-form expression for the posterior likelihood and we can straightforwardly use it to draw inference on the model’s parameters.

However, situations where we are able to specify conjugate priors are limited to few special cases and, in general, posteriors are not of a well-known form so that we need to employ a different estimation strategy. This is what happens, in particular, when dealing with all spatial econometric models (Küschnig, [2022](#487667_2_En_4_Chapter.xhtml_CR66)).

Consider, for instance, the case of the Spatial Lag Model (see Sect. [3.​5](#487667_2_En_3_Chapter.xhtml)) that can be expressed as (see Eq. [3.​45](#487667_2_En_3_Chapter.xhtml)):![$$y=\lambda Wy+x\beta +u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ105.png)(4.104a)![$$u\left|x\approx i.i.d. N(0, {\sigma }^{2})\right.$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equz.png)and that is defined in terms of the parametric triplet ![$$\left(\beta , {\sigma }^{2},\lambda \right).$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq259.png) From Bayes theorem we now have that the posterior can be expressed as:![$$ \begin{aligned} P(\beta ,\sigma^{2} ,\lambda |y) &amp; = \frac{{P(\beta ,\sigma^{2} ,\lambda ,y)}}{P(y)} \\ &amp; = \frac{{P(\lambda )P(\sigma^{2} |\lambda )P(\beta |\sigma^{2} ,\lambda )P(y|\beta ,\sigma^{2} )}}{P(y)} \\ &amp; \propto P(y|\beta ,\sigma^{2} ,\lambda )P(\beta |\sigma^{2} ,\lambda )P(\sigma^{2} |\lambda )P(\lambda ) \\ \end{aligned} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ106.png)(4.104b)Consequently, to activate a Bayesian strategy we need to specify the three priors ![$$P\left(\beta \left|{\sigma }^{2},\lambda \right.\right), P\left({\sigma }^{2}\left|\lambda \right.\right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq260.png) and ![$$\text{P}\left(\lambda \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq261.png). The priors for the parameters ![$$\beta $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq262.png) and ![$${\sigma }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq263.png) can be chosen as described above in Eq. ([4.102](#487667_2_En_4_Chapter.xhtml_Equ103)) and ([4.103](#487667_2_En_4_Chapter.xhtml_Equ104)) so that we only need to specify a prior for ![$$\lambda .$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq264.png) This parameter has a limited range ![$$\left|\lambda \right|&lt;1$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq265.png) (see Eq. [3.​45](#487667_2_En_3_Chapter.xhtml)), but it is preferable to redefine it in the range (0, 1) considering the transform:![$${\lambda }^{*}=\frac{\lambda +1}{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ107.png)(4.105)In the literature a common prior for the parameter ![$${\lambda }^{*}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq266.png) is a Beta density with parameters *a* and *b*:![$${\lambda }^{*}\sim \text{Beta}(\text{a},\text{b})$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ108.png)(4.106)

Having now specified all the priors appearing in Eq. ([4.105](#487667_2_En_4_Chapter.xhtml_Equ106)) we can combine them with the log-likelihood of a SLM (see Eq. ([3.​52](#487667_2_En_3_Chapter.xhtml))), derive the posterior distribution, and maximize it to obtain the parameters’ estimates.

However, the three priors specified in this way, are no longer conjugate, and the outcoming posterior distribution does not have any more a simple closed form. As a consequence, in order to solve the estimation problem, we need to resort some MCMC methods. In the case of spatial econometric models, in particular, it is rather popular to employ the Metropolis–Hastings (MH) algorithm (Hastings, [1970](#487667_2_En_4_Chapter.xhtml_CR54); Walsh, [2004](#487667_2_En_4_Chapter.xhtml_CR103)), a MCMC method that does not rely on well-known conditional posterior distributions.

In its essence, MH is an iterative procedure that develops along the following steps:

*   STEP 1: Start with iteration at *t* = 0 with the initial value, say θ(0).

*   STEP 2: Propose a new value, call it θ(*t* + 1) given the current one q(θ(t + 1)∣θ(t)).

*   STEP 3: Accept θ(n + 1) with probability α given by:

![$$\alpha =\text{min}\left\{1,\frac{q({\theta }^{(t)}\left|{\theta }^{(t+1)})\pi \left({\theta }^{(t+1)}\left|y\right.\right)\right.}{({\theta }^{(t+1)}\left|{\theta }^{(t)})\pi \left({\theta }^{(t)}\left|y\right.\right)\right.}\right\}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equaa.png)

*   STEP 4: If not accepted, set θ(t + 1) to θ(t).

*   STEP 5: Repeat from STEP 2.

An important aspect of the procedure is that the first iterations should not be used for inference until we have reached the posterior distribution and should therefore be discarded. This is what is known as the *burn-in period*.

In this section we have only described with a certain level of detail the Bayesian modeling of a SLM, but a similar approach could be employed for the Spatial Error, the Spatial Durbin, the SARAR model and, in general, for all spatial econometric models described in this book.

Example 4.8 The determinants of crime in Columbus (Ohio) (continued)

*In order to illustrate the effects of Bayesian estimation, let us consider again the dataset Columbus related to the determinants of crime in Columbus already presented in Example *[*4.1*](#487667_2_En_4_Chapter.xhtml_FPar1)*. In the present example we estimate three models, namely the Spatial Error, the Spatial Lag and* *the Spatial Durbin model* *(see Chapter *[*3*](#487667_2_En_3_Chapter.xhtml)*) using both a conventional Maximum Likelihood approach and a Bayesian likelihood approach. In all models we aim at explaining the criminality rate (CRIM) in terms of two predictors namely: the house value (HOVAL) and the income (INC).*

*The main results are summarized in the following tables, distinctively for the three models.*

***Spatial Lag Model***

|   | *Bayesian SLM* | *SLM* |
| --- | --- | --- |
|   | Est | St error | *Cred int inf* | *Cred int sup* |   | *St error* | *Conf inf* | *Conf sup* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| *(Intercept)* | *54.408* | *7.915* | *52.546* | *76.892* | *54.200* | *7.295* | *39.901* | *68.499* |
| *INC -* | *−1.252* | *0.360* | *−2.095* | *−0.388* | *−1.253* | *0.317* | *−1.876* | *−0.631* |
| *HOVAL* | *−0.302* | *0.102* | *−0.522* | *−0.103* | *−0.304* | *0.093* | *−0.488* | *−0.121* |
| *lambda* | *0.306* | *0.134* | *−0.118* | *0.732* | *0.314* | *0.134* | *0.0511* | *0.578* |
| *sige* | *121.630* | *26.483* | *88.654* | *211.699* | *107.460* |   |   |   |

***Spatial Durbin Model***

|   | *Bayesian SDM* | *SDM* |
| --- | --- | --- |
|   | *Est* | *St error* | *Cred int inf* | *Cred int sup* |   | *St error* | *Conf inf* | *Conf sup* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| *(Intercept)* | *68.080* | *17.299* | *35.027* | *104.094* | *70.854* | *16.414* | *38.681* | *103.027* |
| *INC -* | *−1.017* | *0.360* | *−1.746* | *−0.304* | *−1.041* | *0.333* | *−1.693* | *−0.388* |
| *HOVAL* | *−0.306* | *0.096* | *−0.488* | *−0.120* | *−0.308* | *0.090* | *−0.485* | *−0.130* |
| *lag.INC* | *−1.322* | *0.663* | *−2.653* | *−0.083* | *−1.371* | *0.647* | *−2.641* | *−0.102* |
| *lag.HOVAL* | *0.150* | *0.190* | *−0.250* | *0.519* | *0.137* | *0.163* | *−0.184* | *0.458* |
| *rho* | *0.1910* | *0.181* | *−0.210* | *0.535* | *0.159* | *0.187* | *−0.208* | *0.527* |
| *sige* | *117.050* | *26.825* | *76.806* | *182.557* | *99.055* |   |   |   |

***Spatial Error*** ***Model***

|   | *Bayesian SEM* | *SEM* |
| --- | --- | --- |
|   | *Est* | *St error* | *Cred int inf* | *Cred int sup* |   | *St error* | *Conf inf* | *Conf sup* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| *(Intercept)* | *65.200* | *6.180* | *52.546* | *76.892* | *59.893* | *5.366* | *49.375* | *70.410* |
| *INC -* | *1.235* | *0.426* | *−2.095* | *−0.388* | *−0.941* | *0.330* | *−1.589* | *0.293* |
| *HOVAL* | *−0.312* | *0.103* | *−0.522* | *−0.103* | *−0.302* | *0.090* | *−0.479* | *−0.124* |
| *rho* | *0.359* | *0.218* | *−0.118* | *0.732* | *0.561* | *0.133* | *0.299* | *0.824* |

*The exam of the results reported in the above tables reveals that for the SLM results are almost identical between a classical likelihood approach and a Bayesian likelihood alternative, both in terms of the point estimation and in terms of the standard errors only with slightly larger standard errors in the case of the Bayesian sampling procedures. In the case of* *the Spatial Durbin Model**, the estimates with the two approaches reveal small differences (especially when referring to the independent variable lagged values) and again larger standard errors in the case of the Bayesian approach**. Finally, in the* *case of the SEM, the differences between the two approaches are more marked and the Bayesian standard errors are consistently much larger than those obtained with the conventional ML approach.*

## 4.6 Stochastic and Endogenous Weighting Matrices

All models discussed in the previous chapters are based on the hypothesis that the weight matrix W, which is of paramount importance in model specification (see Chapter [2](#487667_2_En_2_Chapter.xhtml)), is non-stochastic and strictly exogenous. It is probably fair to say that these two assumptions can still be considered the orthodoxy in spatial econometrics where, due to this assumption, consistency and asymptotic normality of the estimators discussed in the previous chapters can be proved. However, the reader of this book should be aware of the fact that a strand of the most recent literature has questioned both hypotheses with the aim of making researchers aware of the consequences of their relaxation on model estimation. This chapter is devoted to briefly discussing some of these heterodox approaches. In particular, Sect. [4.6.1](#487667_2_En_4_Chapter.xhtml_Sec40) will be devoted to the case of a stochastic W matrix while Sect. [4.6.2](#487667_2_En_4_Chapter.xhtml_Sec41) concentrates on the case of a weight matrix which is endogenously determined.

### 4.6.1 Stochastic Weight Matrices

As we have extensively documented in the previous chapters, the first step in spatial econometric modeling consists in the definition of the elements a weight matrix, a task that can be accomplished using different criteria. These may range from mere adjacency between territorial units (in the case of regional data), to some inverse function of the inter-point distances when dealing with individual data (as it happens in the spatial microeconometric studies; Arbia et al., [2022](#487667_2_En_4_Chapter.xhtml_CR11)). Especially in this second instance, however, often the observations employed in the estimation process do not represent the full collection of data at the level of the entire population, but only a sample from it. Furthermore, in many instances, samples are drawn using a convenience criterion and without following a specific design. Although this case is quite common in empirical situations (e.g., when data are webscraped or crowdsourced. See Arbia & Nardelli, [2020](#487667_2_En_4_Chapter.xhtml_CR9); Cavallo & Rigobon, [2016](#487667_2_En_4_Chapter.xhtml_CR29)), its consequences so far have been rather overlooked in the econometric literature which generally treats a collection of data-point as if it constitutes the entire population. The modeling consequences, however, can be dramatic, because in this case a W matrix specified in terms of an inverse distance function represents only an estimation of the true weight matrix.

Indeed, when only a sample of population data points is available, the weight matrix inherits, so to say, the randomness property which is intrinsic to the sampling selection of the units thus becoming itself a random variable.

As it is intuitive, the consequences are very much case-dependent in that they are influenced by three circumstances, namely:

1.  i.

    how individual data-point are distributed in space,

2.  ii.

    how the sample is designed in the data collection phase and

3.  iii.

    how we define the weight matrix.

To give the reader a flavor of what the modeling consequences of a random W matrix are, we will present some theoretical results that can be derived in a very simple case when^([¹](#fn1)):

1.  i.the data-point are distributed in space following the Complete Spatial Randomness pattern (CSR, see Diggle, [1983](#487667_2_En_4_Chapter.xhtml_CR35), [2003](#487667_2_En_4_Chapter.xhtml_CR36)) at the population level, a situation that can be formally represented as the case of two coordinates (say ![$${Z}_{1}\,\text{and}\,{Z}_{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq267.png)) distributed as two independent uniform distribution ranging, without loss of generality, from *0* to *b* in both directions, that is:![$${Z}_{1}\sim U\left(0,b\right) \text{and}\,{Z}_{2}\sim U\left(0,b\right); {Z}_{1} \text{indip of}\,{Z}_{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ109.png)(4.107)
2.  ii.

    the sample is drawn following a simple random criterion, and

3.  iii.

    the *W* matrix is defined in terms of a squared inverse distance function.

From Assumption ([4.107](#487667_2_En_4_Chapter.xhtml_Equ109)) and from the properties of a uniform distribution we have that:![$${E(Z}_{1})={E(Z}_{2})=\frac{b}{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ110.png)(4.108)and![$${\text{Var}(Z}_{1})={\text{Var}(Z}_{2})=\frac{{b}^{2}}{12}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ111.png)(4.109)Let us first consider the term ![$$(Z_{1i} - Z_{1j} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq268.png) which has a triangular distribution, but can be approximated by a Gaussian distribution:![$$ (Z_{1i} - Z_{1j} ) \sim N(0,\phi^{2} ) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ112.png)(4.110)with the parameter ![$${\phi }^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq269.png) given by:![$$ \phi^{2} = {\text{Var(}}Z_{1i} - Z_{1j} ) = \frac{{b^{2} }}{6} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ113.png)(4.111)using the property of independence.The square of this quantity, therefore, is distributed as a Chi-square with 1 degree of freedom:![$$ (Z_{1i} - Z_{1j} )^{2} \sim \phi^{2} \chi^{2} (1) $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ114.png)(4.112)and, similarly, for the second coordinate ![$${\left({Z}_{2i}-{Z}_{2j}\right)}^{2}.$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq270.png)Finally, if we define ![$${d}_{ij}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq271.png) as the squared Euclidean distance between the data-point *i* and the data-point *j,* we have:![$${d}_{ij}^{2}={\left({Z}_{1i}-{Z}_{1j}\right)}^{2}+{\left({Z}_{2i}-{Z}_{2j}\right)}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ115.png)(4.113)As a consequence of Eqs. ([4.102](#487667_2_En_4_Chapter.xhtml_Equ103)) and ([4.103](#487667_2_En_4_Chapter.xhtml_Equ104)) we have that the squared distance is distributed as the sum of two independent Chi-Squares with 1 degree of freedom and, hence, as a Chi-Square with 2 degrees of freedom:![$$ d_{ij}^{2} = \phi^{2} \left[ {\frac{{(Z_{1i} - Z_{1j} )^{2} + (Z_{2i} - Z_{2j} )^{2} }}{{\phi^{2} }}} \right] = \phi^{2} \chi_{2}^{2} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ116.png)(4.114)As a consequence, we have that:![$$ E\left[ {d_{ij}^{2} } \right] = \phi^{2} E\left[ {\chi_{2}^{2} } \right] = 2\phi^{2} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ117.png)(4.115)and![$$ {\text{Var}}\left[ {d_{ij}^{2} } \right] = \phi^{4} {\text{Var}}\left[ {\chi_{2}^{2} } \right] = 4\phi^{4} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ118.png)(4.116)Let us now define the generic entry of a (population) weigh matrix, say![$${W}_{ij}\in W$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq272.png), as the inverse squared distance![$${W}_{ij}={d}_{ij}^{-2},\forall i\ne j$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq273.png). From this definition and from Eq. ([4.114](#487667_2_En_4_Chapter.xhtml_Equ116)), the generic entry of the W matrix follows an inverse non-central Chi-Square distribution, whose approximate moments (see Kendall & Stuart, [1976](#487667_2_En_4_Chapter.xhtml_CR64)) are given by:![$$ \begin{aligned} E\left[ {W_{ij} } \right] &amp; = E\left[ {d_{ij}^{ - 2} } \right] \cong \frac{1}{{E\left[ {d_{ij}^{2} } \right]}} + \frac{{{\text{Var}}\left[ {d_{ij}^{2} } \right]}}{{E\left[ {d_{ij}^{2} } \right]^{3} }} = \frac{1}{{2\phi^{2} }} + \frac{{4\phi^{4} }}{{8\phi^{6} }} \\ &amp; = \frac{1}{{\phi^{2} }} = \frac{6}{{b^{2} }} = \mu_{W} \\ \end{aligned} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ119.png)(4.117)say, and:![$$ {\text{Var}}\left[ {W_{ij} } \right] \cong \frac{{{\text{Var}}\left[ {d_{ij}^{2} } \right]}}{{E\left[ {d_{ij}^{2} } \right]^{4} }} \cong \frac{{4\phi^{4} }}{{16\phi^{8} }} = \frac{1}{{4\phi^{4} }} = \frac{1}{{4\left( {\tfrac{{b^{2} }}{6}} \right)^{2} }} = \frac{9}{{b^{4} }} = \sigma_{W}^{2} $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ120.png)(4.118)using Eqs. ([4.111](#487667_2_En_4_Chapter.xhtml_Equ113)), ([4.115](#487667_2_En_4_Chapter.xhtml_Equ117)) and ([4.116](#487667_2_En_4_Chapter.xhtml_Equ118)).Finally, assuming a random variable X such that ![$$E\left({X}_{i}\right)={\mu }_{X}, \forall i$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq274.png), ![$$\text{Var}\left({X}_{i}\right)={\sigma }_{X}^{2}, \forall i$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq275.png) and ![$$\text{Cov}\left({X}_{i}{X}_{j}\right)={\sigma }_{X}^{2}{\varrho }_{ij},$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq276.png) with ![$${\varrho }_{ij}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq277.png) the correlation, the spatial lagged of X, described in Chapter [2](#487667_2_En_2_Chapter.xhtml), can be computed as ![$$L\left({X}_{i}\right)={\overline{X} }_{i}={N}^{-1}\sum_{j=1}^{N}{W}_{ij}{X}_{j}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq278.png), and using the foregoing results under mild assumptions, Arbia et al. (forthcoming) showed that if a sample of size *n* is randomly drawn from a population of size N, the estimation of the spatial lag ![$$L\left({X}_{i}\right)={\overline{X} }_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq279.png) is still unbiased, but it can be highly inefficient with an efficiency loss which is asymptotically equal to:![$$\text{EL}=\frac{{\mu }_{W}^{2}{\sigma }_{X}^{2}{\varrho }_{ij}}{{\sigma }_{X}^{2}{\sigma }_{W}^{2}+{\mu }_{X}^{2}{\sigma }_{W}^{2}+{{n}^{-1}\sigma }_{X}^{2}{\mu }_{w}^{2}+\frac{\left(n-1\right)}{2n}{{\mu }_{w}^{2}{\sigma }_{X}^{2}{r}_{ij}}}&lt;1$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ121.png)(4.119)This result produces an effect on the estimation of Moran’s spatial correlation coefficient. Indeed, at the population level, Moran’s I spatial correlation coefficient can be expressed as (see Eq. ([2.​6](#487667_2_En_2_Chapter.xhtml)) in Chapter [2](#487667_2_En_2_Chapter.xhtml)):![$${I}_{p}=\frac{\text{Cov}\left[X\overline{X }\right]}{\sqrt{\text{Var}\left[\overline{X }\right]\text{Var}(X)}}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ122.png)(4.120)while its sample analogue can be written as:![$${I}_{s}=\frac{\text{Cov}\left[x\overline{x }\right]}{\sqrt{\text{Var}\left[\overline{x }\right]\text{Var}(x)}}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ123.png)(4.121)with ![$$x$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq280.png) indicating the sample values of the random variable X. From the previous results, if the variance of ![$$\overline{X }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq281.png) is overestimated, the sample Moran’s *I* will be underestimated, so that:![$$\left|{I}_{s}\right|&lt;\left|{I}_{P}\right|$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ124.png)(4.122)

This result has an intuitive appeal. If point data are sampled, on the average they will be located at a larger distance with respect to the original distribution and, given Tobler’s *first law of geography* of distance-decay of spatial correlation (Tobler, [1970](#487667_2_En_4_Chapter.xhtml_CR102)), this would result into a lower spatial correlation in absolute terms.

In a recent paper (Arbia et al., [2024](#487667_2_En_4_Chapter.xhtml_CR12)) examined the consequences of this loss of efficiency on the estimation of spatial lag model. In their paper, through a series of Monte Carlo studies, they concluded that the estimators of the regression coefficients and of the spatial correlation parameter in a spatial lag model are affected by a bias and by a lower efficiency if they are based on sample data. Starting from these results, they proposed to mitigate this effect by replacing the unsampled observation using a Gibbs sampler solution. The authors also proved that this approach generally achieves lower bias and lower standard errors in the estimation phase.

The field of application of this suggested solution is limited by the fact that it assumes a full knowledge of the spatial coordinates of sampled and unsampled points. There are indeed many empirical cases where such an assumption can be realistic and a full list of all the population elements is actually available even when the target variables in some data-points are unobserved. This happens, for instance, in industrial economic studies or in official statistics where firm location is available, but some variables can only be observed through sample surveys. However, in many other cases both the location and the value of some variables remain unknown to the researcher like, e.g., in many spatial sample surveys, or when we scrape the data from the web. In these cases the forgoing results are of limited use and more methodological advances are needed.

### 4.6.2 Endogenous Weight Matrices

In all the models discussed in this book the optimality properties of the estimators are established under the assumption that the spatial weight matrix is strictly exogenous. Indeed, there are a number of situations when this hypothesis might remain valid, for instance, those cases, considered in the previous section, when the spatial weights are based on pre-determined geographical distances, such as those observed between spatial objects or centroids of regions. However, in many other cases, the definition of the W matrix is not based on the mere geographical distances between territorial units, and could be, instead, built on social (Anselin & Bera, [1998](#487667_2_En_4_Chapter.xhtml_CR6); Doreian, [1980](#487667_2_En_4_Chapter.xhtml_CR38)) or economic distances (Case et al. [1993](#487667_2_En_4_Chapter.xhtml_CR28)), distances measured in terms of the empirically observed flows (Murdoch et al., [1997](#487667_2_En_4_Chapter.xhtml_CR04)), migration flows (Conway & Rork, [2004](#487667_2_En_4_Chapter.xhtml_CR32)), trade-based interaction (Aten, [1996](#487667_2_En_4_Chapter.xhtml_CR14), [1997](#487667_2_En_4_Chapter.xhtml_CR15); Crabb & Vandenbussche, [2008](#487667_2_En_4_Chapter.xhtml_CR33)) or on institutional distances (Arbia et al., [2010](#487667_2_En_4_Chapter.xhtml_CR10)).

In these, and in many other circumstances, it becomes extremely likely that the variable used to determine the weights are correlated with the independent variable included in the model, thus generating a problem of endogeneity. Likewise, within the context of the social network framework, certain unobserved attributes could influence both the geographical links of proximity and the behavior of individuals (Hsieh & Lee, [2011](#487667_2_En_4_Chapter.xhtml_CR57)). Hence, in numerous empirical cases, the assumption of an exogenous spatial weights may be breached. While this problem is often recognized as one requiring urgent solutions (e.g., by Pinkse & Slade, [2010](#487667_2_En_4_Chapter.xhtml_CR92)), so far, no estimation method has been established as the state-of-the-art widely accepted solution.

In this section we will present some possible solutions to this problem.

In a recent paper Qu and Lee ([2015](#487667_2_En_4_Chapter.xhtml_CR98)) proposed to model explicitly the source of endogeneity, specifying two equations, the first describing a traditional SAR model, and the second modeling directly the single entries of the spatial weight matrix.

Following Chapter [3](#487667_2_En_3_Chapter.xhtml), the first equation of a SAR model (called the *outcome equation*) can be expressed as a linear function of the autoregressive term and a matrix of predictors, say ![$${X}_{1}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq282.png):![$$y=\lambda Wy+{X}_{1}\beta +\varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ125.png)(4.123)while the second equation (called the *entry equation*), expresses the generic entry of the weight matrix (say ![$${w}_{ij}\in W$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq283.png)) as a function of a set of, possibly geographical, indicators Z which, in general can be expressed as:![$${w}_{ij}=h\left(Z, \theta \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ126.png)(4.124)with, e.g.,![$$ Z = X_{2} \Gamma + \nu, $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ127.png)(4.125)where ![$${X}_{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq284.png) is a matrix of a second set of independent variables and *v* a second error term. For instance, Case et al. ([1993](#487667_2_En_4_Chapter.xhtml_CR28)) suggest the following functional form:![$${w}_{ij}=\frac{1}{\left|{Z}_{i}-{Z}_{j}\right|}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_Equ128.png)(4.126)with ![$${Z}_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq285.png) and ![$${Z}_{j}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq286.png) the *i*-th and the *j*-th observations of some socioeconomic characteristics.In this model, the endogeneity of W derives from the correlation between the two error terms ![$$\varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq287.png) and ![$$\upsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq288.png) appearing in the Eqs. ([4.123](#487667_2_En_4_Chapter.xhtml_Equ125)) and ([4.125](#487667_2_En_4_Chapter.xhtml_Equ127)). If such correlation is zero, then the matrix W can be treated as exogenous, and the traditional estimation methods discussed in Sect. [3.​5](#487667_2_En_3_Chapter.xhtml) can be safely applied. In contrast, if such condition is not met, Qu and Lee ([2015](#487667_2_En_4_Chapter.xhtml_CR98)) suggest overcoming the endogeneity problem using three possible estimation alternative strategies, namely:

1.  i.

    a two-stage instrumental variables (2SIV) approach,

2.  ii.

    a quasi-maximum likelihood estimation (QMLE) and

3.  iii.

    a GMM approach.

If we wish to apply the two-stage instrumental variables approach (2SIV), in the first stage, we estimate the parameters of Eq. ([4.124](#487667_2_En_4_Chapter.xhtml_Equ126)) with a consistent estimator, call it ![$$\widehat{\theta }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq289.png). In the second stage, in Eq. ([4.123](#487667_2_En_4_Chapter.xhtml_Equ125)) we substitute the error term ![$$\varepsilon $$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq290.png) with the residuals of the entry equation, and we can then use the standard IV methods to estimate the parameters of Eq. ([4.123](#487667_2_En_4_Chapter.xhtml_Equ125)).

Employing the second estimation method proposed by Qu and Lee ([2015](#487667_2_En_4_Chapter.xhtml_CR98)) all the parameters appearing in the system constituted by Eqs. ([4.123](#487667_2_En_4_Chapter.xhtml_Equ125)) and ([4.124](#487667_2_En_4_Chapter.xhtml_Equ126)) can be jointly estimated with a quasi-maximum likelihood estimation (QMLE).

Finally, the third estimation method proposed by Qu and Lee ([2015](#487667_2_En_4_Chapter.xhtml_CR98)) is a GMM approach, in which an outcome equation including variables to control for endogeneity, is introduced to provide the additional moment equations needed for full parameters’ estimation.

In the quoted paper Qu and Lee prove consistency and asymptotic normality of all three proposed estimators, exploiting the near-epoch dependence (NED) hypothesis (see Jenish & Prucha, [2012](#487667_2_En_4_Chapter.xhtml_CR58)).

An alternative approach to the treatment of endogenous W matrices was suggested by Kelejian and Piras ([2014](#487667_2_En_4_Chapter.xhtml_CR60)). In their contribution, the authors try to find IVs estimators for endogenous weights by regressing these spatial weights on exogenous variables. As remarked by Qu and Lee ([2015](#487667_2_En_4_Chapter.xhtml_CR98)), however, the asymptotic results established by Kelejian and Piras ([2014](#487667_2_En_4_Chapter.xhtml_CR60)) are based on high-level assumptions which are rarely verifiable in empirical cases.

## 4.7 Computer Codes

### 4.7.1 Estimating Heteroscedastic Linear Spatial Models with R

The package sphet is designed to estimate and test spatial models with heteroscedastic innovations. It complements and partially overlaps with the econometric features available in the library spdep. Remember to type the command install.packages(“sphet”) for the first time and then before each session type library(sphet).

Suppose, to start with, that we are considering a **heteroscedastic SARAR model** expressed as ![$$y = \beta_{0} + \beta_{1} X + \beta_{2} Z + \lambda Wy + u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq291.png); ![$$u = \rho Wu + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq292.png) with ![$$E(\varepsilon_{i} ) = \sigma_{i}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq293.png) and that we want to estimate it using the modified Generalized Spatial Two Stage Least Squares procedure illustrated in Sect. [4.1.2](#487667_2_En_4_Chapter.xhtml_Sec3). Let us further assume that the observations of the variables y, X and Z are stored in the active R session and that a weight matrix *W* was generated with one of the procedures described in the previous chapters. To estimate the model, type the command:

model1<- gstslshet(formula=y~x+z, date=filename, listw=W)

If we wish to estimate the **spatial** **HAC** model, in order to evaluate the variance–covariance matrix, we need two extra objects with respect to the usual parameters: i) the matrix of the pairwise distances between all the spatial units (the term ![$$d_{ij}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq294.png)) and ii) the typology of the kernel function. Let us call *D* the matrix of distances and let us consider, for example, that we choose the Epanechnikov Kernel function (other possible alternatives supported by the package are the Triangular (Bartlett), the Bi-square (or quadratic, or bi-weight), the Parzen, the TH (Tukey - Hanning) and the QS (Quadratic Spectral) kernels. With these specifications the command is:

model2<-stslshac(formula=y~x+z,listw=w,distance=D, type="Epanechnikov")

In this expression, the bandwidth is variable. Conversely, if we wish to fix the bandwidth at a value, e.g., *B*, we have to add the option bandwidth = “B”. Furthermore, the command uses by default both *WX* and *W*^(*2*)*X* as instruments. If we want to use only *WX* as a single instrument we have to add the option W2X = FALSE.

To create a distance matrix, for instance, with the data contained in Columbus, type.

Data(coldis)

and the object coldis that is now downloaded can be read as a distance matrix.

### 4.7.2 Estimating Heteroscedastic Linear Spatial Models with STATA

We start by considering a **heteroscedastic SARAR model** expressed as ![$$y = \beta_{0} + \beta_{1} X + \beta_{2} Z + \lambda Wy + u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq295.png); ![$$u = \rho Wu + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq296.png) with ![$$E(\varepsilon_{i} ) = \sigma_{i}^{2}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq297.png). The modified Generalized Spatial Two Stages Least Squares procedure for the estimation of the **heteroscedastic SARAR model** is implemented in STATA in the package spreg, discussed in the previous chapter. To estimate the model, type the command:

spreg gs2sls y x z, het id(id) dlmat(W) elmat(W)

Option het uses the estimator that allows for the heteroscedastic disturbance terms. In the id() option write the name of the identificator. Before the estimation remember to import the weighting W matrix, generated with the command spmat.

We can also calculate the robust standard errors in the SAR model using the spregress command:

spregress y x z, gs2sls het dvarlag(W)

The option het treats errors as heteroscedastic.

### 4.7.3 Estimating Heteroscedastic Linear Spatial Models with Python

The package PySAL is designed for estimating and testing spatial models with heteroscedastic innovations. It is possible to include endogenous variables into the model as presented in Chapter [3](#487667_2_En_3_Chapter.xhtml). For example, it is possible to fit GMM method for a spatial lag and error model with heteroscedasticity and endogenous variables with the commands:

import libpysalGM_Combo_Het(y, x, yend, q, w)

where *yend* is an array for endogenous variables and *q* for external exogenous variables to use as instruments. The same approach can be used also for adding endogenous variables to the spatial error model.

If we wish to estimate the spatial HAC model, in order to evaluate the variance–covariance matrix, we need two extra objects with respect to the usual parameters: (i) the matrix of the pairwise distances between all the spatial units (points) and (ii) the typology of the kernel function. Let us consider, for example, that we chose the Gaussian function (other possible alternative supported by the package are the uniform, quadratic and quartic kernels).

kernel = Kernel(points,function='gaussian')

where the object points has already been introduced in Sect. [2.​5.​1](#487667_2_En_2_Chapter.xhtml). As alternative, the kernel can be computed starting from a shapefile:

kernel = kernelW_from_shapefile('path/file.shp', k=15)

With these specifications the command for the model is:

OLS(data, robust='hac', gwk=kernel)

where the object data contain the information about the dependent and the independent variables.

### 4.7.4 Estimating Spatial Probit/Logit/Tobit Models with R

First of all, let us introduce the R command to estimate standard, a-spatial Probit and Logit models based on the latent model ![$$y^{ \bullet } = \beta_{0} + \beta_{1} X + \beta_{2} Z + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq298.png). The command is the following:

>model0<-glm(y~x+z, family=binomial(link=”probit”))

(where y is a binary 0/1 variable) and similarly for the Logit model.

The commands related to the different procedures to estimate the spatial version of the Probit, Logit and Tobit models are contained in various libraries.

In the library spldv if we want to estimate the parameters of a spatial Probit model using the GMM technique, we type the command:

>model1<-sbinaryGMM(y~x+z,listw=W, link = « probit »)

whereas for the spatial logit the command is:

>model1<-sbinaryGMM(y~x+z,listw=W, link = « probit »)

Estimation of spatial model (either Probit or Logit), using the Linearized GMM estimator is obtained with the commands:

>model1<-sbinaryLGMM(y~x+z,listw=W, link = “probit”)

and:

>model2<-sbinaryLGMM(y~x+z,listw=W, link = “logit”)

For the associated impacts, within the same library, use the following:

> impacts(model1)

The R commands related to the various procedures to estimate the spatial version of the Probit, Logit and Tobit models are also contained in the library spatialprobit and in the library McSpatial. Some of such procedures are described here. Notice, however, that these packages do not work when running on some of the R versions.

In the library McSpatial the weight matrix *W*, has to be generated with a different procedure with respect to those described in the previous chapters. In this case, in fact, once the list of neighbors (say contnb) is created, instead of the command nb2listw, we have to use the command:

W<-nb2mat(contnb)

which transforms a list of neighbors (nb) to (2) a matrix (mat). Let us now consider the various estimators of a spatial Probit model. To start with, if we want to estimate the parameters of a spatial Probit model using the ML technique, type the command:

> model1<-sarprobit(y~x+z,wmat=W)

If we want to estimate the same model using a Generalized Method of Moments approach (**GMM**), we need to initialize the parameter *ρ* before starting the iterative search of a solution. So, before starting the procedure, we have to type, e.g.:

>rho=rho0

rho0 being any value such that |rho0 |<1\. The robustness of the results with respect to different initial values should be tested in any practical circumstances. Having done so, now type:

> model2 <-gmmprobit(y~x+z,wmat=W,startrho=rho)

Finally, if we want to estimate the same model using the Linearized Generalized Method of Moments approach (**LGMM**), type instead:

> model3<-spprobit(y~x+z,wmat=W)

and, again, splogit for the logit version of the model.

Finally, if we want to estimate a spatial tobit model, the library {spatialprobit} use the following command:

>model4<-sartobit(y~x+z, listw=W)

### 4.7.5 Estimating Spatial Probit/Logit/Tobit Models with STATA

The Stata commands for the estimation of Probit and Logit models are **probit** and **logit**:

probit y x zlogit y x z

The commands for estimation of spatial probit or logit models can be performed with the help of the spatbinary command (see Spinelli, [2022](#487667_2_En_4_Chapter.xhtml_CR100)). It is also possible to perform the estimation of spatial tobit models with the help of the sptobitmstar module. In particular, the command

sptobitmstar y x z, wmf(W.dta) mfx(lin) ll(0)

estimates the Tobit Spatial Lag Cross Sections model. Option ll(#) specifies the minimum value of left-censored dependent variable. Option mfx(lin)computes direct, indirect and total effects for the coefficients. The weighting matrix should be specified in the file W.dta. For the estimation of the Tobit Spatial Durbin Cross Sections model use the sptobitmstard command.

### 4.7.6 Estimating Spatial Panel Models with R

The procedures for estimating spatial panels are contained in the R package called splm (Millo & Piras, [2012](#487667_2_En_4_Chapter.xhtml_CR81)). To install it, you may need also to install first the package collapse.

install.packages(“collapse”, type=”binary)library(collapse)install.packages(“splm”)library(splm)

With this package we also automatically load the plm package (Croissant & Millo, [2008](#487667_2_En_4_Chapter.xhtml_CR03)) for the estimation of non-spatial panel data models.

Both packages have very few formal requirements. The dataset can be stored in a regular dataset object, provided it contains the pair of indices related to individual locations and time so as to be unambiguously identified. The packages assume that the individual index are stored in the first column of the dataset and the time index the second column. If data are arranged in a different way, this must be stated explicitly.

The two main functions to be used are spml (spatial panel maximum likelihood) for ML estimation and spgm (spatial panel generalized method of moments) for GMM estimation.

If we ignore space, we use the plm function included in the plm package.

The a-spatial fixed effects model, then can be simply estimated typing:

model0 <- plm(y~x+z, data=datafile)

If we add the option model = “pooling”, we can estimate a model with OLS model by pooling together all data (spatial and temporal):

model0 <- plm(y ~ x+z, model=“pooling”, data=datafile)For the spatial models estimated with ML the command is spml. This function makes use of three arguments:

*   “Model”, which could assume the value of “random” or “fixed”;

*   “Spatial.error”, which may include the error component or not. This could assume the values *n* for no component, *kkp* for the Kapor–Kelejian–Prucha specification or *b* for Baltagi specification;

*   “Lag”, which may include the dependent variable lag component or not specified assuming the values TRUE or FALSE.

Procedures for the random effects model

In case of a **random** **effect**, we distinguish 4 cases.

1.  i.No spatial component, when both spatial.error and lag are both set to null. In this case the ML estimation can be performed using the command spml with the following specifications:model1 <- spml(y~x+z, listw=W, data= Insurance, model=“random”, spatial.error=“n”, lag=FALSE)where W is the usual weight matrix.
2.  ii.Spatial lag. In this case we must set the lag argument to TRUE:model2 <- spml(y~x+z, listw=W, data= Insurance, model=“random”, spatial.error=“n”, lag=TRUE)
3.  iii.Spatial error using the Baltagi specification expressed in Sect. [5.​3](#487667_2_En_5_Chapter.xhtml). In this case we can set the lag argument to FALSE and the spatial.error argument to “b”:model3 <- spml(y~x+z, listw=W, data= Insurance, model=“random”, spatial.error=“b”, lag=FALSE)
4.  iv.Spatial error using the Kapor–Kelejian–Prucha specification expressed in Sect. [5.​3](#487667_2_En_5_Chapter.xhtml). In this case we can set the lag argument to FALSE and the spatial.error argument to “kkp”:model4 <- spml(y~x+z, listw=W, data= Insurance, model=“random”, spatial.error=“kkp”, lag=FALSE)

If, alternatively, we wish to use the generalized method of moments instead of the maximum likelihood, we use the command spgm with similar arguments:

model5 <- spgm(y~x+z, listw=W, data= Insurance, model=“random”, spatial.error= TRUE, lag=FALSE)

Procedures for the **fixed effect** model specification.

For fixed effect models estimated with maximum likelihood the command is always spml and the logic is similar. We only need to exclude the argument model = “random” which by default considers the fixed effect.

If we wish to add a spatial lag to the specification, we can estimate it with the additional argument lag = TRUE:

model7 <- spml(y~x+z, listw=W, spatial.error=n, lag=TRUE)

If, conversely we want to specify a spatial error component, we add the argument spatial.error = “b”:

model8 <- spml(y~x+z, listw=W, spatial.error=TRUE, lag=FALSE)

### 4.7.7 Estimating Spatial Panel Models with STATA

STATA is a convenient tool to manage panel data. Panel data models are estimated with the group of commands starting with xt. Before the analysis the panel structure of the data should be defined with the command

xtset id year

where id is the name of the variable which specifies the individual index, year is the name of the variable which specifies the time index.

To estimate the **pooled OLS model** with no spatial dependence, we can use the command:

xtreg y x z

The estimation of classic **Random or** **Fixed Effects model** without spatial lag or spatial structure in disturbances can be performed with the help of the options **fe** and **re**:

xtreg y x z, fextreg y x z, re

Now let us consider different ways to estimate panel data models. The set of Sp commands discussed above also includes the possibility to estimate spatial panel data models. As usual, the spatial weighting matrix should be imported as a spmatrix object. The command for the estimation of a fixed effects SAR model:

spxtregress y x z, fe dvarlag(spW)

The command for the estimation of a fixed effects SEM model:

spxtregress y x z, fe errorlag(spW)

The command for the estimation of a fixed effects SDM model:

spxtregress y x z, fe dvarlag (spW) ivarlag(spW: x z)

Option fe should be substituted into re in case of the random effects model estimation. In case of the SDM independent variables subject to spatial lag should be specified in the brackets of the option ivarlag.

After estimating the model use the following command for the calculation of direct, indirect and total impacts:

estat impact

The estimation of spatial panel models is also available in the package xsmle. In order to install the package type

ssc install xsmle

The panel dataset must be balanced and have the same size as the weighting matrix. The weighting matrix should be loaded with the help of the command spatwmat**.** The dataset must contain unambiguous time and individual indexes.

To estimate a **Spatial Autoregressive (SAR) model** one must use the command xsmle with an option model(sar):

xsmle y x z, wmat(W) model(sar) fe

where option **fe** specifies that the **Fixed Effects** are assumed for the SAR model. **Random** **Effects** **model** can be estimated by the command:

xsmle y x z, wmat(W) model(sar) re

The **Spatial Error** **(SEM) model** can be estimated specifying the option model(sem):

xsmle y x z, emat(W) model(sem) fe

Please notice that we changed the option wmat(W) to the option emat(W), meaning that we use the weighting matrix for errors. The function xsmle estimates Spatial Panel models by Maximum Likelihood. The option **fe** specifies that the **Fixed Effects** are assumed, whereas for **Random** **Effects** model one should use the **re** option.

Spatial Panel Fixed Effects and Random effects regressions can alternatively be estimated with the following corresponding commands:

spregxt y x z, model(sar) fe nc(#) wmfile(W.dta) mfx(lin) testspregxt y x z, model(sar) re nc(#) wmfile(W.dta) mfx(lin) testspregxt y x z, model(sdm) fe nc(#) wmfile(W.dta) mfx(lin) testspregxt y x z, model(sdm) re nc(#) wmfile(W.dta) mfx(lin) testspregxt y x z, model(sem) fe nc(#) wmfile(W.dta) mfx(lin) testspregxt y x z, model(sem) re nc(#) wmfile(W.dta) mfx(lin) testspregxt y x z, model(sac) fe nc(#) wmfile(W.dta) mfx(lin) testspregxt y x z, model(sac) re nc(#) wmfile(W.dta) mfx(lin) test

The commands allow to estimate Spatial Lag, Spatial Durbin, Spatial Error and Spatial Autocorrelation models correspondingly by the Maximum Likelihood approach. Random Effects and Fixed Effects can be specified through the options fe or re. Option nc(#) specifies the number of cross-section units, mfx(lin) computes direct, indirect and total effects for the coefficients. The weighting matrix should be specified in the file W.dta. Option test displays spatial panel autocorrelation, heteroscedasticity and normality tests, spatial panel model selection diagnostic criteria.

### 4.7.8 Estimating Spatial Panel Models with Python

In this chapter, we explore spatial panel models estimated using PySAL. Although their usage aligns closely with the models we’ve previously examined, it’s essential to pay close attention to the data manipulation of the time series data. We can start running the following code:

import numpy as npimport libpysalimport spregfe_lag = spreg.Panel_FE_Lag(y, x, w)

This code performs a ML estimation of the fixed effects spatial lag model. Let’s delve deeper into its parameters. The parameter y denotes the dependent variable in the model and should be structured as an *n*-by-*t* array where *t* denotes the number of time periods. The *x* parameter embodies the independent variables. This should take the shape of an *n*-by-(*t*-by-*k*) where k denotes the number of variables for which coefficients are estimated. It’s crucial to note that a constant term should not be incorporated within *x*. The *w* parameter serves as the spatial weights object, as in all previous models.

In the case of panel models, particular attention has to be given to the structure of the data. The model assumes the data to be in a “wide format”, meaning that for each cross-sectional unit, e.g., a country or individual, the data for various time periods are arrayed across separate columns. For instance, in the *y* data structure, y[:, 0] designates all rows of the first column, representing the values of the dependent variable for the initial time period. Subsequent columns, like, e.g., y[:, 1], pertain to the following time periods in sequence. The *x* data structure requires a more accurate understanding. Suppose, e.g., that it represents two independent variables across three distinct time periods. The trio of columns in x[:, 0:3] indicates the trio of time periods for the initial independent variable. Furthermore, the columns from x[:, 3:6] correspond to the three time spans of the subsequent independent variable.

A misalignment in the data structure might lead to erroneous results or operational issues. It’s imperative for users to ensure that their panel data is congruent with the format the function anticipates.

Without delving into the specifics already elaborated upon, the following functions are useful to fit the spatial panel model.

In particular, the command Panel_FE_Error considers a spatial error fixed effects model, the command Panel_RE_Lag the spatial lag random effect model and the command Panel_RE_Error the spatial error random effects model.

fe_err = spreg.Panel_FE_Error(y, x, w)re_lag = spreg.Panel_RE_Lag(y, x, w)re_err = spreg.Panel_FE_Err(y, x, w)

The nice thing about these functions is their consistency, which allows us to harness the power of diverse models with minimal shifts in our approach. As always, a meticulous approach to data manipulation, especially concerning time series data, remains fundamental to successful model estimation.

As seen in the text, Kapoor et al. ([2007](#487667_2_En_4_Chapter.xhtml_CR59)) offered an advanced approach for estimating spatial random effects in panel data models using the Generalized Method of Moments (GMM) a method that produces consistent and efficient parameter estimates even in scenarios where certain classical assumptions are not satisfied.

In the PySAL library, this methodology has been encapsulated within the function:

spreg.GM_KKP(y, x, w)

In the above command the *y* parameter denotes the dependent variable structured in an array form, consistent with our earlier discussion. The *x* parameter is designed to describe the independent variables. Likewise the other spatial econometric functions in PySAL, the precision in structuring the data, particularly when dealing with time series elements, remains crucial. Lastly, the *w* parameter encapsulates the spatial weights matrix.

### 4.7.9 Estimating Geographically Weighted Regression Models with R

To perform a Geographically Weighted Regression estimation, to start, we need to download, the library spgwr, using the familiar command install.packages(“spgwr”) and invoking it back at the beginning of each new session by typing the command library(spgwr). Before we can perform a *GWR* estimation, it is necessary to have a system of coordinates of the centroids of each polygon. Let us call it coords. Let us now consider the following *GWR* model: ![$$y_{i} = \beta_{0i} + X\beta_{1i} + Z\beta_{2i} + \varepsilon_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq299.png). To calibrate the bandwidth, in order to identify the optimal value using the cross-validation method, type the following command:

bw <- gwr.sel(Y ~ X + Z, coords, gweight=gwr.Gauss, adapt=TRUE)

the Gaussian kernel is the default of the command and can be omitted. If we wish to change the default, we can use different kernels such as, e.g., gwr.bisquare, or gwr.tricube. Finally, to fit the GWR model, type:

modelgwr <- gwr(y ~ x + z, coords, adapt=bw, hatmatrix=TRUE)

and to see the results, type:

modelgwr

The results of the modeling procedure are now all stored in an R object called Spatial Data Frame (SDF). So, for instance, the various coefficients of variable X estimated in each location are stored in the object modelgwr$SDF$X. To visualize them on a map, in order to identify possible regularities, type the command:

plot(modelgwr$SDF, col=cols[findInterval(gwr.model$SDF$X, brks, all.inside=TRUE)])

Finally, to compute *Moran’s I* test on residuals, we can type the command:

gwr.morantest(modelgwr, W)

### 4.7.10 Estimating Geographically Weighted Regression Models with STATA

To perform a Geographically Weighted Regression estimation in STATA we employ the command gwr (package sg95). The installation can be obtained as follows:

findit gwr

Similar to the procedure in R before we perform a *GWR* estimation, it is necessary to have a system of coordinates of the centroids of each polygon. The data points should be specified using a grid-reference approach and their coordinates should be correspondingly stored in variables easting and northing. We consider the following *GWR* model: ![$$y_{i} = \beta_{0i} + X\beta_{1i} + Z\beta_{2i} + \varepsilon_{i}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq300.png). The estimation of the geographically weighted regression is performed by the command:

gwr y x z, east(easting) north(northing) test

The bandwidth is calibrated by default with each estimation of the regression. Alternatively, we can specify it using the option bandwidth(#). The Gaussian kernel is the default of the command. If we wish to change the default we can use option family(familyname) and specify another distribution like, e.g., binomial, poisson, gamma. Option test provides the results of the significance test for the bandwidth.

### 4.7.11 Estimating Geographically Weighted Regression Models with Python

To perform a Geographically Weighted Regression estimation we use the PySAL library *mgwr*. Before we can perform a GWR estimation, it is necessary to specify a system of coordinates of the centroids of each polygon; let us call it *coords*. Let us now consider the following GWR model. To calibrate the bandwidth necessary to identify the optimal value using the cross-validation method, type the following set of commands:

from mgwr.sel_bw import Sel_BWbw = Sel_BW(coords, y, X, kernel='bisquare').search(criterion='CV')

As an alternative, it is possible to use other criteria such as AIC or BIC. The Gaussian kernel is the default of the command and can be omitted, but the underlying probability model can also be specified differently as a Poisson or a Binomial distribution. If we wish to change the default, we can use different kernels.

Finally, to fit the GWR model, type:

from mgwr.gwr import GWRmodel = GWR(coords, y, x, bw=bw)results = model.fit()

### 4.7.12 Estimating Bayesian Spatial Econometric Models with R

To perform a Bayesian estimation of the main spatial econometric models, the software R provides several alternatives. However, consistently with the rest of the book, we will present here only the computer codes contained in the library spatialreg which we have already exploited for most of the procedures. This library in particular allows to estimate using the Bayesian paradigm Spatial Lag, Spatial Error and Spatial Durbin models (see Chapter [3](#487667_2_En_3_Chapter.xhtml)) providing different alternatives for the definition of the parameters’ priors. The basic command is spBreg which allows various specifications.

In particular, to estimate a **Bayesian Spatial Lag model**, we use the following command:

Model_lag_b <- spBreg_lag(y ~ x + z, listw=W)

whereas, for the **Bayesian Spatial Durbin model**, we only have to add the parameter “Durbin” so that the command now appears as follows:

Model_durb_b <- spBreg_lag (y ~ x + z, listw=W, Durbin=TRUE)

Notice that, consistently with what we have seen for the Spatial Lag and Spatial Durbin model in Chapter [3](#487667_2_En_3_Chapter.xhtml), also in the case of a Bayesian estimation we can calculate the impact of the various predictors with the following command:

impacts(Model_lag_b, tr=trMatc, short=TRUE, zstats=TRUE)

Finally, if we wish to estimate a **Bayesian Spatial Error model**, we employ the command:

Model_err_b <- spBreg_err(y ~ x + z, listw=W)

To help the user, all the above commands make use of some defaults. For both the initial values of the iterative search and for the parameters’ priors. In particular, the default initial values for the various model parameters are “0” for the regression coefficients, “0.5” for the spatial correlation parameter and “1” for the residual variance. Moreover, the above commands make use a Uniform prior distribution for the regression coefficients, of an informative Gamma distribution for the variance and of a Uniform prior between −1 and 1 for the spatial correlation coefficients. However, as it is obvious, all these default settings can be changed at will by the researcher.

Key Terms and Concepts Introduced

*   Feasible GS2SLS

*   Matrix estimation

*   HAC estimators

*   Spatial HAC procedures

*   Nuisance parameters

*   Kernel estimation

*   Kernel functions

*   Dichotomous variable

*   Discrete choice models

*   Binary models

*   Latent variable

*   Latent regression

*   Index function

*   Standardized logistic distribution

*   A-spatial Probit and Logit model

*   Marginal effects in a Logit and in a Probit model

*   Reduce form of a model

*   Structural form of a model

*   Spatial Lag Probit model

*   EM algorithm

*   ML estimator of Spatial Lag Probit model

*   GMM estimator of Spatial Error Probit model

*   Generalized Probit and Logit disturbances

*   Linearized GMM estimator

*   Gradient terms

*   Short and long panels

*   Pooled time series

*   Individual and idiosyncratic error term

*   Unobserved heterogeneity

*   Kronecker product

*   Fixed effects

*   Random effects

*   Spatial Error model with Random Effects

*   KKP model

*   Spatial Lag model with Random Effects

*   Spatial Error model with Fixed Effects

*   Spatial Lag model with Fixed Effects

*   Time-demeaning

*   Within residuals

*   Stable dynamics spatial panels

*   Unstable dynamics spatial panels

*   Non-stationary spatial relationships

*   Scan statistics

*   Moving windows

*   Locally weighted regression

*   Geographically weighted regression

*   Kernel function

*   Bandwidth

*   Gaussian, bi-square and tri-cube kernels

*   Calibration

*   Cross-validation

*   Bayesian GWR

*   Discrete choice GWR

*   Random W matrix

*   Endogenous W matrix

*   Bayesian estimation

*   Parameters’ priors

Questions

1.  1.

    Why is the hypothesis of errors homoscedasticity often implausible in the case of spatial regressions?

2.  2.

    Why in a spatial HAC estimation do we need to consider a kernel smoothing function?

3.  3.

    Why in the case of a SARAR model with heteroscedastic disturbances, do we need to consider the error variances as nuisance parameters?

4.  4.

    What is the difference between a Probit and a Logit model for binary choices?

5.  5.

    What are the reasons why a standard *ML* approach cannot be used to estimate a Probit model on spatial data?

6.  6.

    What is the reason why a linearized version of the Generalized Method of Moment estimation has been introduced in spatial Probit/Logit estimation?

7.  7.

    What is the difference between the fixed effects and the random effects in panel data modeling? How can we choose between the two models?

8.  8.

    Describe the specificity of the two error components in a panel data framework. How can we interpret the “individual” and the “idiosyncratic” error component?

9.  9.

    Describe the operation of time-demeaning. What is the effect of demeaning the data in a spatial panel data model?

10.  10.

    What are the differences between the *SEM-RE* and the *KKP* specification?

11.  11.

    What is the advantage of using a Geographically Weighted Regression model with respect to a traditional regression model? In what circumstances it is more appropriate to use it? In which sense it can be seen as an alternative to Spatial Econometric models to account for spatial effects?

12.  12.

    What are the consequences on spatial econometrics modeling of uncertainty about the true form of the weight matrix?

13.  13.

    How can we adjust the modeling framework to account for endogenous weight matrices?

14.  14.

    What are the advantages (if any) of adopting a Bayesian view in estimating a spatial lag model?

Exercises

**Exercise 4.1** It is given a simple linear regression model ![$$y = \beta_{0} + \beta_{1} x + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq301.png) ![$$\varepsilon \left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq302.png) observed at certain level of aggregation (e.g., regions). Suppose further that data are aggregate at a higher level of aggregation (e.g., countries). Call ![$$\overline{y}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq303.png) the dependent variable at this level of aggregation and similarly for *x* and ![$$\varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq304.png). Suppose further that we have *m* countries and ![$$n_{1} ,n_{2} ,\ldots,n_{m}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq305.png) regions respectively in each country. Let us now specify the model at the higher level of aggregation as: ![$$\overline{y} = \beta_{0} + \beta_{1} \overline{x} + \overline{\varepsilon }$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq306.png). Prove that even if the regression model is homoscedastic at the lower level of aggregation, this property is generally lost at the higher level of aggregation. [Hint: Use the aggregation matrix ![$${}_{m}G_{n}$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq307.png) such that ![$$\overline{y} = Gy$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq308.png) and similarly for the other variables].

**Exercise 4.2** One property of the kernel functions is that they integrate to 1 in their domain. Prove such a property for the Uniform, the Epanechnikov and the quadratic (bi-weight) kernels.

**Exercise 4.3** Consider again the dataset used in Exercise [3.​1](#487667_2_En_3_Chapter.xhtml) related to the 27 European Member States. Estimate a heteroscedastic SARAR model which explains the *growth* in one country as a function of the *education expenses* in the same country plus additional spatial lag and spatial error terms. Estimate the model using the parametric approach (Sect. [4.1.2](#487667_2_En_4_Chapter.xhtml_Sec3)).

**Exercise 4.4** It is given the following latent regression ![$$y^{ \bullet } = X\beta + u$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq309.png) of variable ![$$y = I(y^{ \bullet } &gt; 0)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq310.png) and the following Spatial Error model specification ![$$u = \rho Wu + \varepsilon$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq311.png), with ![$$\varepsilon \left| X \right. \approx n.i.d.N(0,I)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq312.png). Derive the spatial Probit log-likelihood function for a sample of dimension *n.*

**Exercise 4.5** Consider again the data related to the 27 EU Member States used in Exercises [3.​1](#487667_2_En_3_Chapter.xhtml) and [4.3](#487667_2_En_4_Chapter.xhtml_FPar11). Consider also some additional data related to the intensity of *Hi-tec* export (downloadable from the website [http://​epp.​eurostat.​ec.​europa.​eu/​portal/​page/​portal/​region_​cities/​regional_​statistics/​data/​main_​tables](http://epp.eurostat.ec.europa.eu/portal/page/portal/region_cities/regional_statistics/data/main_tables)). In particular we classified each Member State as high-intensity if the percentage of hi-tec exports is greater than 18%. The data are reported in the following table.

| Country code | Country | % of hi-tec exports | Hi-tec intensity | Country code | Country | % of hi-tec exports | Hi-tec intensity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BE | Belgium | 8.8 | 0 | AT | Austria | 11.7 | 0 |
| BG | Bulgaria | 4.6 | 0 | PL | Poland | 5.7 | 0 |
| CZ | Czech Republic | 15.2 | 0 | PT | Portugal | 3.7 | 0 |
| DK | Denmark | 12.3 | 0 | RO | Romania | 8.2 | 0 |
| DE | Germany | 14.0 | 0 | SI | Slovenia | 5.5 | 0 |
| EE | Estonia | 6.9 | 0 | SK | Slovakia | 5.9 | 0 |
| IE | Ireland | 22.1 | 1 | FI | Finland | 13.9 | 0 |
| ES | Spain | 4.8 | 0 | SE | Sweden | 14.6 | 0 |
| FR | France | 19.7 | 1 | UK | United Kingdom | 19.0 | 1 |
| IT | Italy | 6.8 | 0 | EL | Greece | 6.6 | 0 |
| CY | Cyprus | 20.1 | 1 | LU | Luxembourg | 41.9 | 1 |
| LT | Lithuania | 5.8 | 0 | LV | Latvia | 5.3 | 0 |
| HU | Hungary | 22.2 | 1 | MT | Malta | 35.2 | 1 |
| NL | Netherlands | 18.4 | 1 |   |   |   |   |

On the basis of the results of Exercise [3.​1](#487667_2_En_3_Chapter.xhtml) and of these new data estimate a Probit model in both the a-spatial and its spatial version using all three estimators (ML, GMM and LGMM) discussed in Sect. [4.2](#487667_2_En_4_Chapter.xhtml_Sec5).

**Exercise 4.6** In a spatial panel constituted by *n* = *3* individuals, we have *T* = 2 time observations. It is given the following *W* matrix: ![$$W = \left[ {\begin{array}{*{20}c} 0 &amp; 1 &amp; 1 \\ 1 &amp; 0 &amp; 0 \\ 1 &amp; 0 &amp; 0 \\ \end{array} } \right]$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq313.png) and the parameters ![$$\sigma_{\mu }^{2} = 1$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq314.png) and *λ* = 0.3\. Derive the explicit form of the matrix ![$$I_{T} \otimes A$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq315.png) and of the matrix ![$$\sigma_{\mu }^{2} \left( {J_{T} \otimes I_{n}^{{}} } \right)$$](images/487667_2_En_4_Chapter/487667_2_En_4_Chapter_TeX_IEq316.png).

**Exercise 4.7** From the splm package, load the dataset Insurance and the binary contiguity matrix for the Italian provinces (itaww). See Millo ([2013](#487667_2_En_4_Chapter.xhtml_CR79)) for details. Transform the contiguity matrix into a listw object as described in Sect. [2.​3.​2](#487667_2_En_2_Chapter.xhtml). Estimate a Spatial Error panel data model explaining the variable *real per-capita insurance premiums* (coded as ppcd) as a function of the variable *real per-capita GDP* (rgdp) using the Maximum Likelihood strategy, with random effects, both in the *SEM-RE* and in the *KKP* specifications. Discuss the results with particular attention to the spatial parameter estimates.

**Exercise 4.8** Consider again the R dataset Boston and study the relationship between the variable “House median value” (MEDV) and the variable “number of rooms” (RM). Estimate an a-spatial model using *OLS* criterion, then estimate a Spatial Lag Model with the Maximum Likelihood procedure, finally estimate a Geographically Weighted Regression model using a Gaussian kernel and the bandwidth specified using the cross-validation method. Compare the results obtained with the various methods. In particular compare the estimated regression coefficients obtained with OLS and SLM with the median value of the GWR coefficients. Compute Moran’s *I* statistics for the residuals of the GWR model.

**Exercise 4.9** Consider again the Spatial Lag model estimated in Exercise [4.8](#487667_2_En_4_Chapter.xhtml_FPar11), but now imposing a Bayesian structure using the parameters’ priors discussed in Sect. [4.6](#487667_2_En_4_Chapter.xhtml_Sec39). What are the main differences between a classic and a Bayesian estimation?

Footnotes[1](#487667_2_En_4_Chapter.xhtml_Fn1_source)© The Author(s), under exclusive license to Springer Nature Switzerland AG 2024G. ArbiaA Primer for Spatial EconometricsPalgrave Texts in Econometrics[https://doi.org/10.1007/978-3-031-57182-4_5](https://doi.org/10.1007/978-3-031-57182-4_5)

# 5. Alternative Model Specifications for Big Datasets

Giuseppe Arbia^([1](#487667_2_En_5_Chapter.xhtml_Aff5) [ ](#487667_2_En_5_Chapter.xhtml_ContactOfAuthor2))(1)Catholic University of the Sacred Heart, Rome, ItalyGiuseppe ArbiaEmail: [giuseppe.arbia@unicatt.it](mailto:giuseppe.arbia@unicatt.it)

## 5.1 Introduction: Spatial Econometrics and the Big Data Revolution

Spatial econometrics is currently experiencing the Big Data revolution in terms of the 3 V’s (Laney, [2001](#487667_2_En_5_Chapter.xhtml_CR23)), namely the Volume of data, the Velocity with which they are collected and their Variety. Regional data employed traditionally in spatial econometric modeling, can be very large, the information being more and more available at a very fine resolution at the level of census tracts, local markets, town blocks, regular grids (or other small partition of the territory) or at an individual level.

However, are the current spatial econometrics procedures able to handle the massive quantity of data that are available nowadays?

Indeed, in the previous chapters we have presented a series of estimation techniques for the general spatial econometric linear model which basically can be traced back to the two paradigms of the maximum likelihood and the generalized two stages least squares. In particular, when discussing the maximum likelihood approach, we pointed out that the likelihood functions cannot be maximized analytically due to high degree of non-linearity in the parameters and so we have to use numerical approximations. However, the likelihood function involves the calculation of the determinant of matrices whose dimension depends on the sample size and that must be evaluated repeatedly for each trial value of the spatial correlation parameter in a numerical search. If *n* is very large, as it more and more happens in many empirical applications in the era of Big Data, this operation could be highly demanding if not prohibitive.

The computational issues associated with the likelihood maximization were a relevant topic in the seventies, at times of low-speed and small-memory computers, but even presently, notwithstanding the increasing power of computer machines, the calculation burden can become unbearably demanding because the availability of very large data bases has also increased at an accelerated speed. For example, many health data provided by the United States National Center for Health Statistics are available at a county level therefore involving more than 3,000 observations and require the inverse of *W* matrices of dimension 3,000-by-3,000\. However, this is still nothing compared with many other geo-referenced economic data. In the European Union, Eurostat encourages uses of a regular grid to analyze and compare population distributions. The 1,000-by-1,000 m grid is the official one, thus involving some millions of observations, but many national institutes (e.g. ISTAT in Italy) produce a regular grid population distribution at the level of 20-by-20 m squares containing many more data. When dealing with spatial microeconometric models (Arbia et al., [2022](#487667_2_En_5_Chapter.xhtml_CR7)) referred to the granular observation of the single economic agent the number of observations can be even a lot larger. For example, the observations related to the US establishments provided by the US Census Bureau’s Longitudinal Business Database (LBD) refer to some 4 millions of geo-located individual firms. Other examples include satellite images used in land cover assessment or high-resolution medical images where spatial econometric techniques have to accommodate millions of spatially dependent observations constituted by pixilated imagery. Furthermore, the data available in human genome mapping display spatial dependence and involve millions of observations for which a joint likelihood approach is absolutely unfeasible. We have quoted only a few of the many possible examples emerging in different fields. It is easy to predict that the future demand for big spatial data will further increase and so will the demand for developing appropriate methods for analyzing these new data sources.

The eigenvalues decomposition suggested by Ord ([1975](#487667_2_En_5_Chapter.xhtml_CR28)) represented the gold standard in the literature for many years (see Sect. [3.​4.​3](#487667_2_En_3_Chapter.xhtml)), but it suffers from some important limitations. Indeed, Kelejian and Prucha ([1999](#487667_2_En_5_Chapter.xhtml_CR21)) report that the computation of eigenvalues by standard subroutines for general non-symmetric matrices are also approximated and may be highly inaccurate already for *W* matrices that are of the order 400-by-400, that is for relatively small sample sizes. The accuracy improves if the weight matrix is symmetric, but unfortunately this is not the case when dealing with row-standardized versions. Many other approximations were proposed in the literature (see Arbia, [2006](#487667_2_En_5_Chapter.xhtml_CR3) for a review). Such approximations are usually accurate if the weight matrix is sparse (that is containing a high percentage of zero entries), but not if they are very large. In this respect Bell and Bockstael ([2000](#487667_2_En_5_Chapter.xhtml_CR10)) report accuracy problems in determining the eigenvalues of sparse matrices of the order of 2000-by-2000\. The problem is exacerbated if the matrices are very dense (that is if they contain a high percentage of non-zero entries) like those frequently encountered, e.g., in social interaction applications.

It is important to remark that, handling very large samples, there emerge not only problems connected with the execution of computationally intensive operations, but also with the execution time and the computer storage required and with the outcoming accuracy of the approximations employed.

In a recent paper, Arbia et al. ([2019](#487667_2_En_5_Chapter.xhtml_CR8)) evaluated, with a comprehensive set of simulation experiments, the relative performances of the maximum likelihood (ML) and the Generalized Spatial Two Stages estimators (GSTSLS) when estimating a SARAR spatial econometric model in very large samples. They compared the two methods considering 3 characteristics: (i) computing time, (ii) storage required and (iii) accuracy of the estimation. The results show that both in terms of computing time and of storage, GSTSLS largely outperforms ML. However, ML outperforms GSTSLS in the accuracy of the estimates whatever is the density of the weight matrix: when the sample size is very large samples and the W matrices very dense, the MSE of the GSTSLS explodes while the MSE of the ML records only moderate increase. They also noticed that the estimation of the spatial autoregressive parameter is often more accurate in large samples than the estimation of the spatial error parameter using both ML and GSTSLS. Finally, the estimation is more accurate when the spatial lag and the spatial error autoregressive parameters in the SARAR model are of the same sign and, conversely, it can become very inaccurate if they are of opposite sign.

The continuing relevance of computational issues in spatial econometric modeling is witnessed by the large number of approximate solutions suggested in the literature in the 10’s of the new millennium (e. g. Griffith, [2000](#487667_2_En_5_Chapter.xhtml_CR17), [2004](#487667_2_En_5_Chapter.xhtml_CR18); Pace & LeSage, [2004](#487667_2_En_5_Chapter.xhtml_CR29); Smirnov & Anselin, [2001](#487667_2_En_5_Chapter.xhtml_CR35)). These contributions have been introduced to speed the calculation of the procedures introduced in Chapter [3](#487667_2_En_3_Chapter.xhtml) and [4](#487667_2_En_4_Chapter.xhtml), but some of the most recent literature has concentrated, instead, on the specification of alternative models that depart from the conventional spatial autoregressive class with the specific aim to reduce the computational obstacles. These contributions have some common characteristics: they are theoretically very simple, they produce closed-form solutions for the *ML* estimators and they improve dramatically the numerical performances.

In this Chapter we will review some of these alternative specifications. In particular, in Sect. [5.2](#487667_2_En_5_Chapter.xhtml_Sec2) we will consider the *matrix exponential spatial* *specification* (*MESS*), Sect. [5.3](#487667_2_En_5_Chapter.xhtml_Sec5) is devoted to the use of *unilateral approximation* and finally in Sect. [5.4](#487667_2_En_5_Chapter.xhtml_Sec9) we will present the *bivariate coding* *technique* and the associate bivariate marginal maximum likelihood estimation. While the bulk of the chapter is focused on the problems raised by the treatment of large volumes of data, the concluding Sect. [5.5](#487667_2_En_5_Chapter.xhtml_Sec12) is devoted to consider the problems connected with the velocity with which in many applications, spatial data can be acquired.

## 5.2 The MESS Specification

### 5.2.1 A MESS Spatial Lag Specification

To introduce the MESS specification, let us start considering again the Spatial Lag model defined in Chapter [3.​5](#487667_2_En_3_Chapter.xhtml):![$$y = \lambda Wy + Z\beta + u \, \left| \lambda \right| &lt; 1$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ1.png)(5.1)with ![$$u\left| X \right. \approx i.i.d.N(0,\sigma_{\varepsilon }^{2} {}_{n}I_{n} )$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq1.png) and *W* non-stochastic and often (although not necessarily) row-standardized in the empirical applications. Let us rewrite expression ([5.1](#487667_2_En_5_Chapter.xhtml_Equ1)) in the following alternative way:![$$\left( {I - \lambda W} \right)y = Z\beta + u$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ2.png)(5.2)As said, the computational problems emerging when analyzing very large databases derive mainly from the inversion of the variance–covariance matrix of the model ![$$\left( {I - \lambda W} \right)^{ - 1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq2.png) (See Eq. [3.​47](#487667_2_En_4_Chapter.xhtml)). Now let us generalize Eq. ([5.2](#487667_2_En_5_Chapter.xhtml_Equ2)) and specify a new generalized spatial lag model as:![$$Sy = Z\beta + u$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ3.png)(5.3)with *S* a real positive definite matrix*.* The specification of the matrix *S* in different ways has an effect on the variance–covariance matrix and produces, as a consequence the specification of different spatial econometric models. Following a procedure suggested by Chiu et al. ([1996](#487667_2_En_5_Chapter.xhtml_CR12)), LeSage and Kelly ([2007](#487667_2_En_5_Chapter.xhtml_CR24)), proposed the following matrix exponential specification for the matrix *S*:![$$S = e^{\alpha W}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ4.png)(5.4)Before reviewing the computational advantages of this specification let us rewrite matrix *S* exploiting the following power series expansion:![$$S = e^{\alpha W} = \sum\limits_{i = 0}^{\infty } {\frac{{\alpha^{i} W^{i} }}{i!}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ5.png)(5.5)In this expression we find the terms ![$$W^{1} ,W^{2} ,......$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq3.png) that require and explanation. In spatial econometrics, by analogy to the time series analysis, we can define higher-order levels of neighborhood by extending the notion of a spatial lag introduced in Sect. [2.1](#487667_2_En_5_Chapter.xhtml_Sec3). In particular, we have defined the *W* matrix in such a way that its non-zero entries refer to pairs of neighboring spatial units. We can refer to them as to the “first-order neighbors”. The non-zero elements of the matrix ![$$W^{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq4.png) similarly refer to those pairs that are neighbors of the first-order neighbors. In this sense they can be considered *second-order neighbors*. Higher-order *W* matrices are similarly defined. As an alternative, higher-order neighbors can also be defined by considering various levels of distances. Chiu et al. ([1996](#487667_2_En_5_Chapter.xhtml_CR12)) list a series of advantages of transformation ([5.5](#487667_2_En_5_Chapter.xhtml_Equ5)). In particular the following useful properties hold:

*   *Property 1*. For any real positive definite matrix *S*, there always exists a real symmetric matrix α *W* such that ![$$S = e^{\alpha W}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq5.png).

*   *Property 2*. For any symmetric real matrix *W*, ![$$S$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq6.png) is a positive definite matrix.

*   *Property 3*. The inverse of ![$$S$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq7.png) is ![$$S^{ - 1} = e^{ - \alpha W}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq8.png).

*   *Property 4*. The determinant of ![$$S$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq9.png) is ![$$\left| S \right| = e^{tr(\alpha W)}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq10.png). Since all the diagonal elements of a *W* matrix are zero by definition (*W*[ii] = 0 see Sect. [2.1](#487667_2_En_5_Chapter.xhtml_Sec3)), this expression simplifies further as ![$$\left| S \right| = e^{tr(\alpha W)} = e^{0} = 1$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq11.png).

The above properties ensure that:

1.  1.

    it is always possible to utilize this approach;

2.  2.

    the approach leads to well-defined variance–covariance matrices;

3.  3.

    the inverse of the *S* matrix is very simple to calculate; and

4.  4.

    the determinant of the S matrix is always equal to 1.

As a consequence, the log-likelihood of the MESS model will not require the calculation of the log-determinant that is the main source of computational problems in the case of the Spatial Lag model.

The parameter ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq12.png) in Eq. ([5.5](#487667_2_En_5_Chapter.xhtml_Equ5)) is related to the parameter ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq13.png) in the Spatial Lag specification ([5.1](#487667_2_En_5_Chapter.xhtml_Equ1)) and controls for the level of spatial correlation. In fact, from the equation ![$$S = (I - \lambda W) = e^{ - \alpha W}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq14.png), by taking the maximum row sum norm of the two matrices and equating them we obtain:![$$1 - \lambda = e^{\alpha }$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ6.png)(5.6)or inversely:![$$\alpha = \ln (1 - \lambda )$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ7.png)(5.7)

From the Eq. ([5.7](#487667_2_En_5_Chapter.xhtml_Equ7)), given that ![$$\left| \lambda \right| &lt; 1$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq15.png), we derive that the range of ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq16.png) is ![$$- \infty &lt; \alpha \le 0$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq17.png), for positive ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq18.png) and ![$$0 &lt; \alpha \le 0.693147$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq19.png) for negative ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq20.png). In particular when ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq21.png) = 0, then also ![$$\alpha = 0$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq22.png), and when ![$$\lambda \to$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq23.png) 1, then ![$$\alpha \to - \infty$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq24.png) although we can achieve vales of ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq25.png) very close to 1 already for ![$$\alpha = - 5$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq26.png) (![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq27.png) = 0.99).

For estimation and hypothesis testing purposes, let us now consider the log-likelihood of this new specification. First of all notice that in Eq. ([3.​47](#487667_2_En_4_Chapter.xhtml)) if we replace the term ![$$(I - \lambda W)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq28.png) with *S,* we have:![$$E\left( {yy^{T} } \right) = \sigma_{\varepsilon }^{2} \Omega = \sigma_{\varepsilon }^{2} \left( {I - \lambda W} \right)^{ - 1} \left( {I - \lambda W} \right)^{ - T} = \sigma_{\varepsilon }^{2} S^{ - 1} S^{ - T}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ8.png)(5.8)So the log-likelihood in Eq. ([3.​49](#487667_2_En_4_Chapter.xhtml)) now can be expressed as:![$$\begin{aligned} l(\sigma^{2} ,\rho ,\beta ;y) &amp; = const - \frac{1}{2}\ln \left| {\sigma_{\varepsilon }^{2} S^{ - 1} S^{ - T} } \right| - \frac{1}{{2\sigma_{\varepsilon }^{2} }}\left[ {y - S^{ - 1} X\beta } \right]^{T} SS^{T} \left[ {y - S^{ - 1} Z\beta } \right] = \\ &amp; = const - \frac{1}{2}\ln \left| {\sigma_{\varepsilon }^{2} S^{ - 1} S^{ - T} } \right| - \frac{1}{{2\sigma_{\varepsilon }^{2} }}\left[ {Sy - Z\beta } \right]^{T} \left[ {Sy - Z\beta } \right] \\ \end{aligned}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ9.png)(5.9)Notice that, from Eq. ([3.​50](#487667_2_En_4_Chapter.xhtml)), we have ![$$\left| {S^{ - 1} S^{ - T} } \right| = \left| {S^{ - 1} } \right|\left| {S^{ - T} } \right|$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq29.png) and, from Property 4 of the exponential matrix reported above, this simplifies as ![$$\left| {S^{ - 1} S^{ - T} } \right| = 1$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq30.png). As a consequence we have:![$$l(\sigma^{2} ,\lambda ,\beta ;y) = c - \frac{1}{2}\ln \sigma_{\varepsilon }^{2} - \frac{1}{{2\sigma_{\varepsilon }^{2} }}\left[ {Sy - Z\beta } \right]^{T} \left[ {Sy - Z\beta } \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ10.png)(5.10)with *S* a function of ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq31.png) and hence of ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq32.png). Since no determinant is present in Eq. ([5.10](#487667_2_En_5_Chapter.xhtml_Equ10)), when estimating the parameters ![$$\beta$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq33.png) and ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq34.png), maximizing the log-likelihood is equivalent to minimizing the term ![$$\left[ {Sy - Z\beta } \right]^{T} \left[ {Sy - Z\beta } \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq35.png), which corresponds to the sum-of-squared errors of the transformed model.Under the practical point of view, the infinite expansion shown in ([5.5](#487667_2_En_5_Chapter.xhtml_Equ5)) has obviously to be truncated to, say, *q* terms leading to the approximation:![$$S = e^{\alpha W} = \sum\limits_{i = 0}^{\infty } {\frac{{\alpha^{i} W^{i} }}{i!}} \approx \sum\limits_{i = 0}^{q} {\frac{{\alpha^{i} W^{i} }}{i!}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ11.png)(5.11)

LeSage and Pace ([2007](#487667_2_En_5_Chapter.xhtml_CR24)) have shown that the stopping role *q* depends on the amount of (positive or negative) spatial correlation while not depending on the sample size. They also show, through simulated data, that when the absolute value of the spatial correlation is not very high (lower than 0.95, as it usually happens in practical circumstances) a truncation at *q* = *16* produces a very good approximation. For higher level of ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq36.png) more terms in the expansion are needed. If the *W* matrix is sparse, the calculations are rather simple and do not require particular computational efforts. However, if the weight matrix is very dense (as it happens, e. g., in social networks applications) then also the transformation ![$$\sum\limits_{i = 0}^{\infty } {\frac{{\alpha^{i} W^{i} }}{i!}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq37.png) will be dense and the calculation of matrix *S* could be prohibitive in terms of the required memory and of the computing time, thus nullifying the computational benefits of the procedure. However, notice that the procedure does not require the calculation of *S*, but only of the matrix product ![$$Sy$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq38.png) (see Eq. ([5.10](#487667_2_En_5_Chapter.xhtml_Equ10))), and this operation is significantly simpler.

LeSage and Pace ([2007](#487667_2_En_5_Chapter.xhtml_CR24)) showed that another advantage of the *MESS* specification is the possibility of deriving closed-form solutions for the parameter estimations, something which is not possible for the traditional auto regressive models examined in Chapter [3](#487667_2_En_3_Chapter.xhtml) due to the high degree of non-linearity of the likelihood function. To derive such closed-form solutions, we need to express the transformation ([5.5](#487667_2_En_5_Chapter.xhtml_Equ5)) in matrix form. In order to achieve this aim, let us introduce some definitions. First of all define a matrix containing all the values of the dependent variable *y* and of its lagged terms of various order:![$$Y = \left[ {y,Wy,W^{2} y,....,W^{q - 1} y} \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ12.png)(5.12)where *q* is the stopping value chosen in the power expansion approximation ([5.11](#487667_2_En_5_Chapter.xhtml_Equ11)). If *y* is, say, an *n*-by-*1* vector, then the matrix *Y* is an *n*-by-*q* matrix. Second, let us define a diagonal (*q*-by-*q*) matrix, say *G***,** containing the first *q* coefficients of the power expansion in Eq. ([5.11](#487667_2_En_5_Chapter.xhtml_Equ11)):![$$G = \left[ {\begin{array}{*{20}c} {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 {0!}}}\right.\kern-0pt} \!\lower0.7ex\hbox{${0!}$}}} &amp; 0 &amp; {...} &amp; 0 \\ 0 &amp; {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 {1!}}}\right.\kern-0pt} \!\lower0.7ex\hbox{${1!}$}}} &amp; {...} &amp; 0 \\ {...} &amp; {...} &amp; {...} &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; {{\raise0.7ex\hbox{$1$} \!\mathord{\left/ {\vphantom {1 {(q - 1)!}}}\right.\kern-0pt} \!\lower0.7ex\hbox{${(q - 1)!}$}}} \\ \end{array} } \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ13.png)(5.13)Finally, define a vector, say ![$$\upsilon (\alpha )^{T}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq39.png), containing the power of the parameter ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq40.png) which controls for spatial correlation:![$$\upsilon (\alpha )^{T} = \left[ {1,\alpha ,\alpha^{2} ,...\alpha^{q - 1} } \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ14.png)(5.14)Using the definitions contained in Eq. ([5.12](#487667_2_En_5_Chapter.xhtml_Equ12)), ([5.13](#487667_2_En_5_Chapter.xhtml_Equ13)) and ([5.14](#487667_2_En_5_Chapter.xhtml_Equ14)) we can re-express Eq. ([5.5](#487667_2_En_5_Chapter.xhtml_Equ5)) as:![$$Sy \approx YG(\alpha )$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ15.png)(5.15)the approximation being due to the truncation in the power expansion. Pre-multiplying both sides of ([5.15](#487667_2_En_5_Chapter.xhtml_Equ15)) by the idempotent projection matrix ![$$P = I - X(X^{T} X)^{ - 1} X^{T}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq41.png), we can derive the sums of squares of the residuals expressed as a function of the transformed elements, that is:![$$u^{T} u = \upsilon (\alpha )^{T} G(Y^{T} P^{T} PY)G\upsilon (\alpha )$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ16.png)(5.16)or, more simply as:![$$u^{T} u \approx \upsilon (\alpha )^{T} Q\upsilon (\alpha )$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ17.png)(5.17)having defined ![$$Q = G(Y^{T} P^{T} PY)G$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq42.png), so that in the end:![$$\min (u^{T} u) \approx \min (\upsilon (\alpha )^{T} Q\upsilon (\alpha ))$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ18.png)(5.18)

LeSage and Pace ([2007](#487667_2_En_5_Chapter.xhtml_CR24)) have shown that Eq. ([5.18](#487667_2_En_5_Chapter.xhtml_Equ18)) is a polynomial in ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq43.png) that admits a closed-form solution, and they proved that such a solution is unique and it represents a minimum. Furthermore the second-order conditions provide an alternative way of evaluating the Hessian and, as a consequence, the standard errors on which we can base inference and hypothesis testing on the parameters.

The Matrix Exponential Spatial Specification is an approximate technique (due to the truncation in Eq. ([5.11](#487667_2_En_5_Chapter.xhtml_Equ11))) which dramatically reduces the computational time and the computer storage required for estimating spatial econometric models. However, the proponents of the methodology show through some empirical analysis (LeSage and Pace, [2009](#487667_2_En_5_Chapter.xhtml_CR25)) that this approximation is very good. Using a dataset on the house prices of 506 census tracts in the Boston area (see Examples [3.​3](#487667_2_En_3_Chapter.xhtml) and [3.​4](#487667_2_En_3_Chapter.xhtml)) the authors estimate a spatial model using both a full likelihood Spatial Lag and the *MESS* specification and then compared the results obtained in terms of the estimates of the parameters ![$$\sigma^{2} ,\beta$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq44.png) and ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq45.png) (comparing it with the value of ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq46.png) implied by Eqs. ([5.6](#487667_2_En_5_Chapter.xhtml_Equ6)) and ([5.7](#487667_2_En_5_Chapter.xhtml_Equ7))). The empirical results provide a clear indication that the inference is identical both in terms of the regression parameters’ point estimation and in terms of the *p-values* of the hypothesis testing procedures. Also the estimation of ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq47.png) in the full likelihood method applied to the Spatial Lag model is coincident with the one derived from the estimation of ![$$\alpha$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq48.png) in the MESS specification. So the computational benefits are not at the expenses of estimation precision, at least in the relatively small dataset examined.

### 5.2.2 A MESS Spatial Error Specification and Further Extensions

In a similar fashion we can consider a *MESS* specification corresponding to a Spatial Error autoregressive model. Let us now assume, like in Eq. ([3.​13](#487667_2_En_3_Chapter.xhtml)) in Chapter [3.​4](#487667_2_En_3_Chapter.xhtml), the model:![$$y = Z\beta + u \,$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ19.png)(5.19)but now, instead of modeling the residuals like in Eq. ([3.​14](#487667_2_En_3_Chapter.xhtml)) as ![$$u = \rho Wu + \varepsilon {, }\left| \rho \right| &lt; 1$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq49.png), let us consider the following more general model:![$$\varepsilon \approx N(0,\Omega )$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ20.png)(5.20)with ![$$\Omega$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq50.png) a generic variance–covariance matrix for the regression disturbances.If in Eq. ([5.20](#487667_2_En_5_Chapter.xhtml_Equ20)) we assume ![$$\Omega = e^{\alpha W}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq51.png), then we have a *MESS* specification of a Spatial Error, that can be expressed as ![$$\Omega = e^{\alpha W} = \sum\limits_{i = 0}^{\infty } {\frac{{\alpha^{i} W^{i} }}{i!}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq52.png) or:![$$\Omega^{ - 1} = e^{ - \alpha W} = \sum\limits_{i = 0}^{\infty } {\frac{{ - \alpha^{i} W^{i} }}{i!}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ21.png)(5.21)If, conversely ![$$\Omega = \left( {I - \rho W} \right)^{ - 1} \left( {I - \rho W} \right)^{ - T}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq53.png), or![$$\Omega^{ - 1} = \left( {I - \rho W} \right)\left( {I - \rho W} \right)^{T}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ22.png)(5.22)we have again the conventional Spatial Error model. Notice that we can express Eq. ([5.22](#487667_2_En_5_Chapter.xhtml_Equ22)) as:![$$\Omega^{ - 1} = \left( {I - \rho W} \right)\left( {I - \rho W} \right)^{T} = \left( {I - \rho W} \right)\left( {I - \rho W^{T} } \right) = I - \rho W - \rho W^{T} + \rho^{2} WW^{T}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ23.png)(5.23)or![$$\Omega^{ - 1} = I - 2\rho W + \rho^{2} W^{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ24.png)(5.24)which can be interpreted as a particular case of Eq. ([5.21](#487667_2_En_5_Chapter.xhtml_Equ21)) when ![$$- \alpha = - 2\rho$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq54.png), ![$$- \frac{{\alpha^{2} }}{2} = \rho^{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq55.png) and the expansion is truncated at *q* = *2*.

Real data analysis based on the 3107 US counties and the analysis of simulated data (laid on the same geographical partition) were used by LeSage and Pace ([2009](#487667_2_En_5_Chapter.xhtml_CR25)) to show that the MESS specification provides a very good approximation of the estimated parameters to the full likelihood Spatial Error model estimators.

More general spatial weights can be considered extending the flexibility of the MESS specification. This is achieved by including in the matrix exponential transformation an extra parameter that controls for the speed with which correlation decays in the higher-order neighborhoods. In particular LeSage and Pace ([2009](#487667_2_En_5_Chapter.xhtml_CR25)) suggested the following expression for the matrix *W* to be used in Eq. ([5.4](#487667_2_En_5_Chapter.xhtml_Equ4)):![$$W = \sum\limits_{i = 1}^{m} {\frac{{\varphi^{i} W_{i} }}{{\sum\limits_{i = 1}^{m} {\varphi^{i} } }}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ25.png)(5.25)

In this expression, *W*[i] is a spatial weight matrix containing non-zero elements for the *i*-th closest neighbor, ![$$\varphi$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq56.png) is a distance decay parameter such that ![$$0 \le \varphi \le 1$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq57.png) and the term in the denominator is a normalizing factor. By definition the new matrix *W* has zero elements in the main diagonal and is such that the sum of each row is equal to 1\. Of course the greater flexibility of this specification has to pay the price of a higher computational effort also due to the presence of two more parameters to be estimated (*m* and ![$$\varphi$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq58.png)). For this reason the proponent of the methodology suggests a Bayesian approach to the phase of estimation and hypothesis testing by specifying appropriate priors for the parameters.

Example 5.1 Health planning in Mexico*Let us now consider, as an example, the case of a Spatial Lag model estimated* via *the MESS approximation. The dataset we are using in this example refer to some data on the Mexican states in 2010. Without the ambition of contributing substantially to the problem and only with the aim of illustrating the MESS procedure, imagine that, for planning purposes, we wish to estimate a relationship which explains the number of doctors per 1,000 inhabitants in each State as a function of the number of health staff per 1,000 inhabitants, the percentage of population over 65 and the per-capita health expenditure in 2000 and in 2010\. The shapefiles of the 32 Mexican states can be downloaded at* [http://​www.​gadm.​org/​mexico](http://www.gadm.org/mexico)*, and the map is reported here below together with the data necessary for the analysis.*![](images/487667_2_En_5_Chapter/487667_2_En_5_Figa_HTML.png)

A map of Mexico with states numbered 1 to 32 marked.

| Code | States | Number of doctors per 1,000 inhabitants | Per-capita health expenditure 2010 | Per-capita health expenditure 200 | Health staff per 1,000 inhabitants | % of population over 65 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Distrito Federal | 3.1 | 9.437522 | 0.7521 | 15.3 | 7.771425 |
| 1 | Guerrero | 1.4 | 2.572524 | 0.427321 | 5.5 | 6.917765 |
| 2 | México | 1 | 2.780234 | 0.435988 | 4.7 | 4.911075 |
| 3 | Morelos | 1.4 | 2.974519 | 0.629462 | 6.1 | 6.992579 |
| 4 | Sinaloa | 1.7 | 3.271296 | 0.700082 | 7.1 | 6.616576 |
| 5 | Baja California | 1.2 | 3.420365 | 0.574503 | 5.5 | 4.457112 |
| 6 | Sonora | 1.9 | 3.424168 | 0.770872 | 8.6 | 5.950505 |
| 7 | Baja California Sur | 2.1 | 5.02135 | 0.667388 | 9.3 | 4.272824 |
| 8 | Zacatecas | 1.7 | 2.897978 | 0.640509 | 6.4 | 7.450485 |
| 9 | Durango | 1.8 | 3.45163 | 0.556376 | 7.2 | 6.429409 |
| 10 | Chihuahua | 1.2 | 3.622121 | 0.691472 | 6.2 | 5.67107 |
| 11 | Colima | 2,2 | 3,983012 | 0,672654 | 9 | 6,205932 |
| 12 | Nayarit | 2,2 | 3,329873 | 0,732461 | 8,1 | 7,12659 |
| 13 | Michoacán de Ocampo | 1,4 | 2,164095 | 0,642803 | 5,1 | 7,266681 |
| 14 | Jalisco | 1,5 | 2,974531 | 0,702626 | 6,4 | 6,269595 |
| 15 | Chiapas | 1 | 2,139129 | 0,496826 | 4,1 | 4,898949 |
| 16 | Tabasco | 2.2 | 4.03974 | 0.493174 | 9.3 | 5.190782 |
| 17 | Oaxaca | 1.4 | 2.532036 | 0.526933 | 5.3 | 7.787479 |
| 18 | Guanajuato | 1.4 | 2.532267 | 0.529055 | 5.4 | 6.045926 |
| 19 | Aguascalientes | 1.9 | 3.549239 | 0.529501 | 8.3 | 5.092591 |
| 20 | Querétaro | 1.3 | 2.726577 | 0.48921 | 5.1 | 5.109038 |
| 21 | San Luis Potosí | 1.5 | 2.654342 | 0.594948 | 5.5 | 7.155858 |
| 22 | Tlaxcala | 1.4 | 2.75405 | 0.399939 | 5.5 | 5.957505 |
| 23 | Puebla | 1.3 | 2.180045 | 0.501114 | 4.9 | 6.295532 |
| 24 | Hidalgo | 1.5 | 2.566565 | 0.477279 | 6.3 | 6.613051 |
| 25 | Veracruz de Ignacio de la Llave | 1.5 | 2.88041 | 0.646695 | 5.9 | 7.311852 |
| 26 | Nuevo León | 1.4 | 3.52745 | 0.689333 | 7 | 5.902514 |
| 27 | Coahuila de Zaragoza | 1.7 | 3.364743 | 0.691015 | 7.9 | 5.691221 |
| 28 | Tamaulipas | 1.7 | 3.452093 | 0.669398 | 7.6 | 5.976068 |
| 29 | Yucatán | 1.6 | 3.754511 | 0.63864 | 6.9 | 6.898322 |
| 30 | Campeche | 2.5 | 4.689265 | 0.51398 | 9.3 | 5.653901 |
| 31 | Quintana Roo | 1.2 | 3.595703 | 0.299441 | 6.2 | 2.978851 |

*We considered a maximum distance-based weight matrix, considering neighbors two States if the distance between their centroids was less than a threshold that guarantees that all states have at least one neighbor. We estimate a Spatial Lag model using both the exact maximum likelihood and the MESS approximation. The specification of the Spatial Lag model used was the following* ![$$y = \beta_{0} + \beta_{1} X_{1} + \beta_{2} X_{2} + \beta_{3} X_{3} + \beta_{4} X_{4} + \lambda Wy + \varepsilon$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq59.png)*, with y* = *number of doctors per 1000 inhabitants,* *X*[*1*] *being the number of health staff per 1,000 inhabitants, X*[*2*] *and X*[*3*] *the per-capita health expenditure in 2000 and, respectively, in 2010 and X*[*4*] *the percentage of population over 65.*

|   |   | *Maximum Likelihood* |   |   | *MESS specification* |   |
| --- | --- | --- | --- | --- | --- | --- |
|   | *Estimated value* | *Standard error* | *p-value* | *Estimated value* | *Standard error* | *p-value* |
| ![$$\beta_{0}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq60.png) | *0.139859* | *0.446938* | *0.75434* | *0.124292* | *0.200922* | *0.54136* |
| ![$$\beta_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq61.png) | *0.186960* | *0.012195* | *0.000**** | *0.187352* | *0.012738* | *0.000**** |
| ![$$\beta_{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq62.png) | *0.058434* | *0.031370* | *0.06250.* | *0.058685* | *0.033965* | *0.09545.* |
| ![$$\beta_{3}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq63.png) | *−0.049681* | *0.034338* | *0.14794* | *−0.049863* | *0.037131* | *0.19049* |
| ![$$\beta_{4}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq64.png) | *0.064011* | *0.025163* | *0.01096 ** | *0.064794* | *0.024870* | *0.01475 ** |
| ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq65.png) | *−0.14109* | *0.19208* | *0.46263* | *−0.1365203* | *0.16331* | *0.43326* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*Comparing the results obtained with the two estimation methods we notice that the MESS specification substantially confirms the conclusions of the ML estimation both in terms of the sign and the significance of the parameters. The health staff per 1,000 inhabitants and the percentage of population over 65 appear to be the most significant factors in explain the geographical distribution of the doctors in the 32 Mexican states. The point estimates of the parameters are all very similar with a small underestimation of the MESS procedure only for the spatial dependence parameter λ and for the intercept. In both cases the parameter λ is negative and not significantly different from zero. The standard errors are all also remarkably similar. With a very small sample size like the one employed in this example obviously the difference* *in computing time* *are negligible. However, the example shows that in big datasets the MESS specification can substantially reduce the computational burden without losing in terms of accuracy of the estimates.*

## 5.3 The Unilateral Approximation Approach

### 5.3.1 The Importance of Asymmetries and Anisotropies in Spatial Econometrics

The autoregressive models that we have discussed in the previous Chapters [3](#487667_2_En_3_Chapter.xhtml) and [4](#487667_2_En_4_Chapter.xhtml) have a common characteristic. They are based on the general definition of spatially lagged variable given in Sect. [2.1](#487667_2_En_5_Chapter.xhtml_Sec3) where we defined the spatially lagged value of, say, variable *y* in location *i* as:![$$L(y_{i} ) = \sum\limits_{i = 1}^{n} {\frac{{w_{ij}^{*} y_{j} }}{{\sum\limits_{i = 1}^{n} {w_{ij}^{*} } }}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ26.png)(5.26)![$$w_{ij}^{*}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq66.png) being the standardized weight matrix (see Eq. ([2.​3](#487667_2_En_2_Chapter.xhtml))). In other terms the spatial lag is defined as the average of the value y[j] observed in all the locations that are neighbors to location *i*. This expression implies that the *direction does not matter* in that all the neighbors (whatever their position with respect to location *i*) contribute in the same way to the lagged variable. This hypothesis, implicitly assumed by all the models presented so far, is known in the literature as *isotropy* (for a formal definition see, e.g., Cressie, [1993](#487667_2_En_5_Chapter.xhtml_CR13)).

The concept of isotropy derives from physics and implies that the dependence structure does not present *directional biases* or *preferred directions*. The hypothesis of isotropy is commonly discussed in many branches of spatial statistics. For instance, when dealing with spatial data in meteorology, geology or in other physical phenomena (where the direction is of paramount importance; see e. g. Schabenberger & Gotway, [2002](#487667_2_En_5_Chapter.xhtml_CR33)) or in medical image applications where, for instance, anisotropy is proved to be a good predictor of breast cancer risk (Heine & Mahorta, [2002](#487667_2_En_5_Chapter.xhtml_CR19)).

Economists have always been aware of this problem. For instance the Nobel laureate Clive Granger ([1974](#487667_2_En_5_Chapter.xhtml_CR16)) noted that the assumption of absence of directional biases is particularly strong and unrealistic in spatial econometrics. He states that “if direction did not matter, the degree to which these variables were related would depend only on the distance between the points. The relationship between values measured at Oxford and London will be the same as between values measured at two Lincolnshire villages 55 or so miles apart. The correlation between unemployment figures in New York and Philadelphia will be the same as between two small mid-Western towns roughly a hundred miles apart. This assumption of stationarity on the plane is completely unrealistic for economic variables” (Granger, [1974](#487667_2_En_5_Chapter.xhtml_CR16), p. 15).

A particularly common manifestation of anisotropy is the asymmetry of spatial relationships. Indeed, already in the founding book of the discipline, Paelinck and Klaassen ([1979](#487667_2_En_5_Chapter.xhtml_CR32)) identify asymmetry as one of the five fundamental characteristics of spatial econometrics. A good example of asymmetry is represented by the *core-periphery* model (see e. g. Paelinck & Nijkamp, [1975](#487667_2_En_5_Chapter.xhtml_CR31)) that assigns stronger dependence from the center to the periphery than on the reverse direction. Directional biases can be observed in many empirical circumstances, like in the dynamic pattern of house prices (Holly et al., [2010](#487667_2_En_5_Chapter.xhtml_CR20)), in the many economic variables observed in the United States with reference to dependencies along the coasts (North–South) as opposed to that from the coasts to the internal states (East–West), or in the EU in the different dependency between the center and the periphery and vice versa, only to suggest few examples.

Even if asymmetry is the most intuitive aspect of anisotropy, it is only one of its many manifestations. To clarify the relationship between the asymmetry and anisotropy concepts, let us consider a study area divided in only three spatial regions (call *i*, *l* and *m*) arranged in a regular square lattice grid as in Fig. [5.1](#487667_2_En_5_Chapter.xhtml_Fig1), and consider, without loss of generality, the hypothesis that the topology of the system can be captured by a simple rook’s neighboring structure.![](images/487667_2_En_5_Chapter/487667_2_En_5_Fig1_HTML.png)

A 2 by 2 grid. The top left cell is empty, while others are highlighted. The top right cell is labeled l. The bottom left cell is labeled m. The bottom right cell is labeled i.

Fig. 5.1

Three regions arranged on a regular lattice grid

Let us now define in general terms two different dependence structures among the regions along the vertical (*V)* and the horizontal (*H*) direction respectively. According to the rook’s definition of neighbors, we have the following system of equations:![$$\begin{gathered} y_{i} = \overrightarrow {\rho }_{H} y_{m} + \overrightarrow {\rho }_{V} y_{1} + \varepsilon_{i} \hfill \\ y_{l} = \overleftarrow {\rho }_{V} y_{i} + \varepsilon_{l} \hfill \\ y_{m} = \overleftarrow {\rho }_{H} y_{i} + \varepsilon_{m} \hfill \\ \end{gathered}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ27.png)(5.27)with ![$$\mathop {\overrightarrow {\rho } }\nolimits_{{_{H} }}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq67.png) and ![$$\mathop {\overrightarrow {\rho } }\nolimits_{V}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq68.png) representing the spatial dependence parameters along the horizontal and, respectively, the vertical line, and the superscript arrows indicating the direction of such dependence. Equation ([5.27](#487667_2_En_5_Chapter.xhtml_Equ27)) expresses the fact that location *i* depends horizontally (left-to-right) on location *m* and vertically (top-to-bottom) on location *l*; location *l* depends vertically (bottom-to-top) on location *i* and location *m* depends horizontally (right-to left) on location *i.* With reference to this simple situation, asymmetry implies that ![$$\mathop {\overrightarrow {\rho } }\nolimits_{V} \ne \mathop {\overleftarrow {\rho } }\nolimits_{{_{V} }}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq69.png) and ![$$\mathop {\overrightarrow {\rho } }\nolimits_{H} \ne \mathop {\overleftarrow {\rho } }\nolimits_{{_{H} }}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq70.png) whereas anisotropy (still in the presence of symmetry) implies that ![$$\mathop {\overrightarrow {\rho } }\nolimits_{V} = \mathop {\overleftarrow {\rho } }\nolimits_{V} = \mathop \rho \nolimits_{V} \ne \mathop \rho \nolimits_{H} = \mathop {\overleftarrow {\rho } }\nolimits_{H} = \mathop {\overrightarrow {\rho } }\nolimits_{H}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq71.png). Thus asymmetry implies anisotropy, but not vice versa. Furthermore isotropy implies symmetry, but symmetry does not necessarily imply isotropy.

### 5.3.2 Testing Isotropy in Spatial Lag Models

In order to illustrate a testing procedure for the hypothesis of isotropy, let us consider *n* observations of a variable y and a (not row-standardized) weight matrix *W* (however defined).

Let us also define two different non overlapping weight matrices ![$$W_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq72.png) and ![$$W_{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq73.png) referring to two different directions and such that ![$$W_{1} + W_{2} = W$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq74.png). The two matrices incorporate two different preferred directions of spatial dependence. For instance in a regular square lattice grid, we can assume a rook’s case definition of neighbors and two matrices describing the topology reported in Fig. [5.2](#487667_2_En_5_Chapter.xhtml_Fig2).![](images/487667_2_En_5_Chapter/487667_2_En_5_Fig2_HTML.png)

2 grids of 5 by 5\. a. Cells labeled m and I point to a cell labeled i with arrows. b. Cells labeled k and j point to a cell labeled i with arrows.

Fig. 5.2

Two different W matrices incorporating two different directions of spatial dependence. (a) North-East to South-West dependence; (b) South-West to North-East dependence. Cell i depends only on cells l and m following the ![$$W_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq75.png) weighting matrix, and only on cells j and k following the ![$$W_{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq76.png) weighting matrix

Let us now define a two parameters anisotropic Spatial Lag Model in which dependence develops along the two specified different directions:![$$y = Z\beta + \lambda _{1} W_{1} y + \lambda _{2} W_{2} y + u\quad \quad u|Z \approx i.i.d.N(0,\sigma ^{2} I)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ28.png)(5.28)In Eq. ([5.28](#487667_2_En_5_Chapter.xhtml_Equ27)) ![$$Z = \left[ {X,WX} \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq77.png) is a non-stochastic matrix of independent variables that may include lagged terms, *W*[*1*] is a (not row-standardized) weight matrix that incorporates dependency in one direction, *W* the corresponding full (not row-standardized) weight matrix derived under the assumption of isotropy, and *W*[*2*] = *W – W*[*1*] represents the second direction of dependency. If ![$$\lambda_{1} = \lambda_{2} = \lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq78.png), model ([5.28](#487667_2_En_5_Chapter.xhtml_Equ28)) reduces to the familiar one-parameter isotropic Spatial Lag Model (see Eq. ([3.​54](#487667_2_En_3_Chapter.xhtml))) defined as:![$$y = Z\beta + \lambda Wy + u\quad \quad u|Z \approx i.i.d.N(0,\sigma^{2} I)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ29.png)(5.29)Let ![$$u^{(ANI)} = y - Z\beta - \lambda_{1} W_{1} y - \lambda_{2} W_{2} y$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq79.png) and ![$$u^{(ISO)} = y - Z\beta - \lambda Wy$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq80.png) be the disturbances in the two competing models. The log-likelihood functions for the anisotropic and isotropic models are then respectively given by:![$$l_{{ANI}} (\sigma ^{2} ,\lambda _{1} ,\lambda _{2} ,\beta ) = const - \frac{1}{2}\ln \left| {I - \lambda _{1} W_{1} - \lambda _{2} W_{2} } \right| - \frac{1}{{2\sigma ^{2} }}u^{{(ANI)^{T} }} u^{{(ANI)}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ30.png)(5.30)and![$$l_{{ISO}} (\sigma ^{2} ,\lambda ,\beta ) = const - \frac{1}{2}\ln \left| {I - \lambda W} \right| - \frac{1}{{2\sigma ^{2} }}u^{{(ISO)^{T} }} u^{{(ISO)}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ31.png)(5.31)Given these definitions, Arbia et al. ([2013a](#487667_2_En_5_Chapter.xhtml_CR6)) developed a test of isotropy by considering the likelihood ratio test statistics (see Eq. ([1.​30](#487667_2_En_1_Chapter.xhtml))):![$$A - test = - 2\left[ {l_{ANI} (\hat{\sigma }^{2} ,\hat{\lambda }_{1} ,\hat{\lambda }_{2} ,\hat{\beta }) - l_{ISO} (\hat{\sigma }^{2} ,\hat{\lambda },\hat{\beta })} \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ32.png)(5.32)where ![$$l_{ANI} (\hat{\sigma }^{2} ,\hat{\lambda }_{1} ,\hat{\lambda }_{2} ,\hat{\beta })$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq81.png) is the maximized log-likelihood of the unrestricted model and ![$$l_{ISO} (\hat{\sigma }^{2} ,\hat{\lambda },\hat{\beta })$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq82.png) is the maximized log-likelihood of the restricted model. In both expressions, the unknown parameters are replaced by the corresponding *ML* estimators, denoted by the hat. Standard asymptotic theory guarantees that, under the null hypothesis of isotropy, the test statistics converges in distribution to the ![$$\chi_{2}^{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq83.png) random variable:![$$A - test\mathop \to \limits^{d} \chi _{2}^{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ33.png)(5.33)

In Arbia et al. ([2013a](#487667_2_En_5_Chapter.xhtml_CR6)) the authors report the results of a Monte Carlo study which shows that neglecting the problem of isotropy can lead to serious biases and losses of efficiency in the estimation of the regression parameters in spatial econometric models. In particular they showed that in wrongly identified models (that is when we assume isotropy when this hypothesis is not true) if the absolute difference between ![$$\lambda_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq84.png) and ![$$\lambda_{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq85.png) is large (and therefore we are very distant from the hypothesis of isotropy) both the relative bias and the standard errors of the estimates are larger. Furthermore, while, obviously, the *ML* estimators still enjoy the usual asymptotical properties, the rate of convergence is slower.

Example 5.2: Anisotropies in the Barro and Sala-i-Martin convergence model*Let* *us consider again the Barro* *and Sala-i-Marin model* *of regional convergence* *introduced in Example* [1.​1](#487667_2_En_1_Chapter.xhtml) *In their paper Arbia* et al. ([2013a](#487667_2_En_5_Chapter.xhtml_CR6)) *focus on the detection of* *possible directional biases* *in the pattern of spatial dependence in regional convergence modeling. In particular they consider the following anisotropic Spatial Lag specification of the traditional model:*![$$y = Z\beta + \lambda_{1} W_{1} y + \lambda_{2} W_{2} y + u\quad \quad u|Z \approx i.i.d.N(0,\sigma^{2} I)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equa.png)*with* ![$$y = \ln \frac{{X_{it} }}{{X_{i0} }}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq86.png)*;*![$$Z_{i} = X_{i0}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq87.png)*,* ![$$X_{it}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq88.png) *the per-capita income in region i at time t and u the error component.**The empirical data considered referred to the per-capita income in the 20 Italian regions already considered in Example* [1.​1](#487667_2_En_1_Chapter.xhtml) *in a period of time ranging from year 2000 to year 2008\. To identify a* *significant directional bias* *the authors defined 20 different* ![$$W_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq89.png) *matrices by considering in turn each region as the one originating the directional bias and the other regions following in a time-like fashion satisfying the contiguity constraint. So, for instance, the*![$$W_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq90.png) *matrix referring to the region Lombardy as originating* *the directional bias* *is build up according to the scheme reported here below. Thus in the graph Lombardy is coded as “region 1” and does not depend on any other region, the 4 regions coded as “region 2” depend only on Lombardy, the 6 regions coded as “region 3” depend only on the regions coded as “region 2” and so on.*![](images/487667_2_En_5_Chapter/487667_2_En_5_Figb_HTML.png)

A map of Italy with regions numbered 1 to 10 marked. Region 1 is in the north. Region 10 is on the west. Regions 7 to 9 are in the south.

*NOTE: Anisotropic spatial relationship originating from the region Lombardy. Each region depends only on those regions with a lower code number. Region 1 (Lombardy) is the one where* *the directional bias* *is originated and does not depend on any other regions.*

*The region originating* *the directional bias* *plays a role analogous to the initial observations in a time series. The*![$$W_{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq91.png) *matrices are then derived as* ![$$W_{2} = W - W_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq92.png) *in order to satisfy the requirements of the test. The A-test was then calculated in the 20 different specifications. The results of this analysis are reported in the following table:*

| Region | AnisotropyA-test | p-value |
| --- | --- | --- |
| ***Lombardy*** | ***8.894*** | ***0.002*** |
| *Veneto* | *0.337* | *0.561* |
| *Emilia Romagna* | *1.301* | *0.254* |
| *Tuscany* | *6.736* | *0.009* |
| *Latium* | *0.497* | *0.480* |
| *Campania* | *1.032* | *0.309* |
| *Sicily* | *0.207* | *0.648* |
| *Abruzzo* | *0.065* | *0.798* |
| *Basilicata* | *0.316* | *0.573* |
| *Calabria* | *0.719* | *0.396* |
| *Friuli Venezia-Giulia* | *8.502* | *0.003* |
| *Liguria* | *5.666* | *0.017* |
| *Marche* | *2.772* | *0.095* |
| *Molise* | *0.003* | *0.954* |
| *Puglia* | *0.315* | *0.574* |
| *Sardinia* | *1.189* | *0.275* |
| *Trentino Alto Adige* | *9.483* | *0.003* |
| *Umbria* | *2.793* | *0.094* |
| *Aosta Valley* | *6.437* | *0.011* |

(Numbers in italics refer to the detection of significant anisotropy)

*The analysis reveals that there are significant anisotropies in regional growth and highlights* *significant directional biases* *originating from 6 regions, namely Lombardy, Tuscany, Liguria, Friuli, Trentino-Alto Adige and Aosta Valley. The largest significance of the A-test is obtained for Lombardy (the region of Milan), which therefore appears as a leading region in the process of growth diffusion. This result is consistent with the common knowledge and with the empirical experience since Lombardy is the region with the highest concentration of industrial activities in Italy.*

### 5.3.3 Inference for a Unilateral Spatial Lag Model

If the hypothesis of isotropy is rejected using the A-test, then appropriate anisotropic models of the kind presented in the previous section have to be considered. Conversely, if this hypothesis can be accepted on the basis of empirical data, then this property can be exploited to simplify the calculations and to circumvent some of the computational difficulties connected with the use of maximum likelihood in conventional spatial econometric modeling. This aim can be achieved by considering the so-called *unilateral approximations* introduced in the literature by Besag ([1974](#487667_2_En_5_Chapter.xhtml_CR11)). Indeed, if a model is isotropic, then direction does not matter and we can approximate its properties by specifying a *unilateral model* that is simpler to treat while providing the same inferential information. In order to identify such a model we first have to select one conventional preferred direction and then build up a time-like structure of dependence for the variables involved. The choice can be purely subjective since direction does not matter. In this case, similarly to what happens in time series analysis, the likelihood of the model can be easily factorized as the product of the conditional densities of each of the variables conditional upon a set of variables termed the *predecessors-neighbors* (denoted as *PN*, see Besag, [1974](#487667_2_En_5_Chapter.xhtml_CR11) and Arbia, [2006](#487667_2_En_5_Chapter.xhtml_CR3)) defined as the neighbors along one designated preferred direction (for instance one of the two directions described in Fig. [5.2](#487667_2_En_5_Chapter.xhtml_Fig2)). As previously mentioned, if the model is isotropic, this procedure is inferentially equivalent to a full likelihood approach. To introduce this method let us start considering the following *unilateral spatial lag model*:![$$y = Z\beta + \lambda_{1} W_{1} y + \lambda_{2} W_{2} y + u$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ34.png)(5.34)where y a vector of observations of the dependent variable, *X* a matrix of non-stochastic exogenous regressors; ![$$\beta$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq93.png) a vector of unknown parameters to be estimated and *u* a vector of stochastic disturbances such that ![$$u|Z \approx i.i.d.N(0,\sigma^{2} I)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq94.png). Furthermore let *W*[*1*] be the (not row-standardized) associated unilateral weight matrix such that ![$$w_{ij} \in W_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq95.png); ![$$W_{ij} = 1$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq96.png) if ![$$i \in PN(j)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq97.png) and 0 otherwise. In other words, w[ij] = 1 if j is a neighbor of *i* in the preferred direction chosen. In this case, referring, without loss of generality, to the scheme of three locations reported in Fig. [5.1](#487667_2_En_5_Chapter.xhtml_Fig1), and to the case of one single regressor, the likelihood of the unilateral model can be expressed as:![$$L(\sigma^{2} ,\lambda_{1} ,\beta ) = \prod\limits_{i = 1}^{n} {f_{{y_{i} \left| {y_{l} ,y_{m} } \right.}} (y_{i} |y_{l} ,y_{m}^{{}} )}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ35.png)(5.35)where ![$$l,m \in PN(i)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq98.png) so that each density in the right hand side is only conditional on the predecessors-neighbors.Using the standard results on multinormal conditional distributions (see, e.g., Anderson, [2003](#487667_2_En_5_Chapter.xhtml_CR1)) and assuming no cross-covariance between the variables *Z* and *y* in different locations (that is ![$$Cov(Z_{i} y_{l} ) = Cov(Z_{i} y_{m} ) = 0$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq99.png)), the generic expression for the conditional density function in the right hand side of ([5.35](#487667_2_En_5_Chapter.xhtml_Equ35)) will be ![$$N(\mu_{c} ,\sigma_{c}^{2} )$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq100.png) with conditional mean and variances given by:![$$\begin{gathered} \mu_{c} = \mu + \frac{\lambda }{{(1 + \lambda{^\prime} )}}\left[ {\sum\limits_{j = 1}^{n} {w_{ij} (y_{j} - \mu )} } \right] + \frac{\beta }{{(1 - \lambda^{^{\prime}2} )}}(z_{i} - \mu_{z} ) \hfill \\ \sigma_{c}^{2} = \sigma^{2} - \frac{{2\lambda^{2} }}{{(1 - \lambda^{^{\prime}2} )}} - \frac{{\beta^{2} \sigma_{z}^{2} }}{{(1 - \lambda^{^{\prime}2} )}} \hfill \\ \end{gathered}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ36.png)(5.36)where ![$$\lambda{^\prime}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq101.png) denotes the correlation between y[l] and y[m], that is the correlation between the predecessors of y[i] which are mutually second-order neighbors (see Sect. [5.2.1](#487667_2_En_5_Chapter.xhtml_Sec3)).Finally, the likelihood associated to the distribution ([5.36](#487667_2_En_5_Chapter.xhtml_Equ36)) can be expressed as:![$$L(\sigma^{2} ,\lambda ,\lambda{^\prime} ,\beta ) = \prod\limits_{i = 1}^{n} {f_{{y_{i} \left| {y_{l} ,y_{m} } \right.}} (y_{i} |y_{l} ,y_{m}^{{}} )} = const\left( {\sigma_{c}^{2} } \right)^{{ - \frac{n}{2}}} \exp \left\{ { - \frac{1}{{2\sigma_{c}^{2} }}\left[ {\sum\limits_{i = 1}^{n} {\left( {y_{i} - \mu_{c} } \right)^{2} } } \right]} \right\}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ37.png)(5.37)and the log-likelihood as:![$$l(\sigma^{2} ,\lambda ,\lambda{^\prime} ,\beta ) = const - \frac{n}{2}\ln \left( {\sigma_{c}^{2} } \right) - \frac{1}{{2\sigma_{c}^{2} }}\left[ {\sum\limits_{i = 1}^{n} {\left( {y_{i} - \mu_{c} } \right)^{2} } } \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equb.png)and, substituting Eqs. ([5.36](#487667_2_En_5_Chapter.xhtml_Equ34)) into ([5.37](#487667_2_En_5_Chapter.xhtml_Equ37)), we finally have:![$$\begin{aligned} l(\sigma ^{2} ,\lambda ,\lambda ^{'} ,\beta ) = &amp; const - \frac{n}{2}\ln \left[ {\sigma ^{2} - \frac{{2\lambda ^{2} }}{{(1 - \lambda ^{{'2}} )}} - \frac{{\beta ^{2} \sigma _{z}^{2} }}{{(1 - \lambda ^{{'2}} )}}} \right] \\ &amp; - \frac{{1 - \lambda ^{{'2}} }}{{2\left[ {\sigma ^{2} (1 - \lambda ^{{'2}} ) - 2\lambda ^{2} (1 - \lambda ^{'} ) - \beta ^{2} \sigma _{z}^{2} } \right]}} \\ &amp; \left[ {\sum\limits_{{i = 1}}^{n} {\left( {y_{i} - \mu + \frac{\lambda }{{(1 + \lambda ^{'} )}}\left[ {\sum\limits_{{j = 1}}^{n} {w_{{ij}} (y_{j} - \mu )} } \right] + \frac{\beta }{{(1 - \lambda ^{{'2}} )}}(z_{i} - \mu _{z} )} \right)^{2} } } \right] \\ \end{aligned}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ38.png)(5.38)

This expression does not contain any matrix inversion and so its calculation can be executed straightforwardly even with a very large sample size.

Example 5.3 Health planning in Mexico (continued)*In this example we wish to illustrate the performances of* *the unilateral approximation* *with respect to a full likelihood approach. We will also compare the results with those obtained with the MESS specification discussed in Sect.* [5.1](#487667_2_En_5_Chapter.xhtml_Sec1). *For this reason we will examine again the dataset on health data in the 32 Mexican states. Since in an isotropic model the direction of proximity does not matter, a particular interpretation of the unilateral approximation method is to consider a neighborhood in which each spatial units has only one neighbor defined according* *to the nearest neighbor* *criterion (see Example* [2.​1](#487667_2_En_2_Chapter.xhtml) in *Sect.* [2.​1](#487667_2_En_2_Chapter.xhtml)*). The model presented in Example* [5.1](#487667_2_En_5_Chapter.xhtml_FPar1). *is thus estimated again using this particular specification of the unilateral model. The results are reported in the following table, to facilitate the comparison we also display again the results of the full likelihood and that of the MESS approximation.*

|   | *Maximum**Likelihood* | *MESS**specification* | *Unilateral**approximation* |
| --- | --- | --- | --- |
|   | *Estimated value* | *Standard error* | *p-value* | *Estimated value* | *Standard error* | *p-value* | *Estimated value* | *Standard error* | *p-value* |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ![$$\beta_{0}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq102.png) | *0.139859* | *0.446938* | *0.75434* | *0.124292* | *0.200922* | *0.54136* | *0.036752* | *0.229270* | *0.872646* |
| ![$$\beta_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq103.png) | *0.186960* | *0.012195* | *0.000**** | *0.187352* | *0.012738* | *0.000**** | *0.184956* | *0.011789* | *0.000**** |
| ![$$\beta_{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq104.png) | *0.058434* | *0.031370* | *0.06250* | *0.058685* | *0.033965* | *0.09545* | *0.050829* | *0.031676* | *0.108572* |
| ![$$\beta_{3}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq105.png) | *−0.049681* | *0.034338* | *0.14794* | *−0.049863* | *0.037131* | *0.19049* | *−0.047028* | *0.034094* | *0.167774* |
| ![$$\beta_{4}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq106.png) | *0.064011* | *0.025163* | *0.01096 ** | *0.064794* | *0.024870* | *0.01475 ** | *0.066109* | *0.023256* | *0.004473**** |
| ![$$\lambda$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq107.png) | *−0.14109* | *0.19208* | *0.46263* | *−0.136520* | *0.16331* | *0.43326* | *-0.069582* | *0.046159* | *0.1317* |

*Signif. codes: 0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1*

*The three methods lead to remarkably similar results in terms of the inferential conclusions associated to the parameters, all concurring in identifying the health staff and the percent of elderly people (variables x*[*1*] *and x*[*4*]*) as significant variables. The sign of the estimates is always the same and the absolute values are very similar using the three methods with the only exception of the intercept and of the dependence parameter λ which is underestimated by* *the unilateral approximation* *more than by the MESS specification. As already remarked in Example* [5.1](#487667_2_En_5_Chapter.xhtml_FPar1) *the differences in terms of* *the computing time* *and storage required can become a very relevant factor to choose one of the two approximated techniques in very large samples.*

## 5.4 A Composite Likelihood Approach

### 5.4.1 Generalities

In this Section we will consider an inferential approach based on a particular form of composite likelihood termed *pairwise likelihood* (Lindsley, [1988](#487667_2_En_5_Chapter.xhtml_CR26); Varin et al., [2011](#487667_2_En_5_Chapter.xhtml_CR39)), a method that is becoming increasingly popular in the statistical literature as a viable solution to those cases where a joint likelihood approach is computationally unfeasible. A composite likelihood (a subclass of the more general *pseudo-likelihood**,* see Pace & Salvan, [1997](#487667_2_En_5_Chapter.xhtml_CR30)) is defined as a function that, although not being a fully specified likelihood, enjoys some of its properties. The literature reports some examples of composite likelihood inference in time series econometric (Davis & Yau, [2009](#487667_2_En_5_Chapter.xhtml_CR14)) and in spatial econometrics (see Arbia, [2012](#487667_2_En_5_Chapter.xhtml_CR4) for spatial cross-sectional models and Wang et al., [2013](#487667_2_En_5_Chapter.xhtml_CR40) for the spatial Probit models).

### 5.4.2 A Bivariate Marginal Likelihood Approach to Spatial Error Model Estimation

Let us consider a linear regression model:![$$y_{i} = \beta {\text{Z}}_{i} + \varepsilon_{i}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ39.png)(5.39)*i* = 1…n, like in model ([3.​13](#487667_2_En_3_Chapter.xhtml)), but now, instead of specifying the error in autoregressive form like in ([3.​14](#487667_2_En_3_Chapter.xhtml)), let us assume the following joint bivariate Gaussian distribution for each pair of disturbances, say *i* and *l,*:![$$\left( {\begin{array}{*{20}c} {\varepsilon _{i} } \\ {\varepsilon _{l} } \\ \end{array} } \right) \approx MVN\left( {01,\sigma ^{2} \Omega } \right){\text{ }}\forall i,l{\text{ }}l \in N(i)\quad \quad \Omega = I{\text{ }}\forall {\text{ }}l \notin N(i)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ40.png)(5.40)

This definition is very general and similar to the one adopted in Eq. ([5.20](#487667_2_En_5_Chapter.xhtml_Equ20)) in Sect. [5.2.2](#487667_2_En_5_Chapter.xhtml_Sec10), however here we do not aim at modeling simultaneously the joint random behavior of all *n* disturbances as in the conventional spatial econometric models and in the *MESS* approximation, but only their *2*-by-*2* relationships. Notice that ![$$N(i)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq108.png), as usual, represents the set of neighbors of location *i* and that the choice of the neighborhood criterion is not essential to the method. In Eq. ([5.40](#487667_2_En_5_Chapter.xhtml_Equ38)), ![$$\Omega = \left( {\begin{array}{*{20}c} 1 &amp; \psi \\ \psi &amp; 1 \\ \end{array} } \right)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq109.png) represents the correlation matrix and ![$$\psi$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq110.png) is a parameter controlling for the error spatial correlation such that ![$$\psi \in \left[ { - 1; + 1} \right]$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq111.png). The symbol ![$$\psi$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq112.png) is used on purpose in place of the more commonly used symbol ![$$\rho$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq113.png) in a Spatial Error context to remark on the differences in their meaning. The (apparently restrictive) hypothesis that the correlation between all units in a neighborhood is the same no matter what is the direction derives from the assumption of isotropy (implicitly) made in all the spatial econometric literature (See Sect. [5.3](#487667_2_En_5_Chapter.xhtml_Sec5)).

Before introducing a composite *ML* procedure for the estimation of the unknown parameters of model ([5.39](#487667_2_En_5_Chapter.xhtml_Equ39))–([5.40](#487667_2_En_5_Chapter.xhtml_Equ40)), let us first introduce the definition of a *bivariate* c*oding.* This concept was introduced by Arbia ([2012](#487667_2_En_5_Chapter.xhtml_CR4)) extending the work of Besag ([1974](#487667_2_En_5_Chapter.xhtml_CR11)). Just for the purpose of illustration, let us assume that the *n* observations are available on an regular square lattice grid and let us label the interior cells of such a grid with a cross “x” as indicated in Fig. [5.3](#487667_2_En_5_Chapter.xhtml_Fig3).![](images/487667_2_En_5_Chapter/487667_2_En_5_Fig3_HTML.png)

A grid with 10 columns and 5 rows. The cells in rows 2 and 4 are marked with cross symbols in columns 2, 3, 5, 6, 8, and 9.

Fig. 5.3

Bivariate coding pattern in a regular square lattice grid

In particular let us code with a cross, a subset of *q* of the *n* available spatial observations, (![$$q \in Q$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq114.png)) and let us also code with a cross, a set of *q* further locations chosen randomly in the neighborhood of location *i*. The disturbances ![$$\varepsilon_{i}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq115.png) and ![$$\varepsilon_{l}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq116.png), with ![$$l \in N(i)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq117.png), are assumed to be spatially dependent due to their proximity while the pairs ![$$\left\{ {\varepsilon_{i} {,}\varepsilon_{l} } \right\}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq118.png) and ![$$\left\{ {\varepsilon_{j} {,}\varepsilon_{k} } \right\}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq119.png) (with ![$$k \in N(j)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq120.png)) are assumed to be stochastically independent provided ![$$j,k \notin N(i,l)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq121.png), having defined ![$$N(i,l) = \left\{ {N(i) \cup N(l)} \right\}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq122.png) as the joint neighborhood of *i* and *l*. The above classification scheme defines a bivariate coding pattern.

Similar coding schemes can be easily introduced in irregular spatial schemes with an appropriate definition of neighborhood. The aim of this procedure is rather clear: by selecting pairs of observations following the criterion of including two neighboring spatial units we are able to retain the spatial information contained in the sample. However, by selecting pairs of spatial units that are, by definition, independent on one another we avoid incurring in the estimation problems typical of the spatial econometric models introduced in Chapter [3](#487667_2_En_3_Chapter.xhtml). The hypothesis of independent pairs, that may seem too restrictive at a first sight, has to be considered with reference to the definition of a neighborhood. Indeed, we can always define a neighborhood in such a way that those pairs that do not belong to the neighborhood are far enough to be independent. Finally considering pairs of random disturbances is not essential to the method and one could equally consider triplets and higher-order groups, the only theoretical justification for this choice being the Hammersley-Clifford theorem and the consequent restriction to pairwise interaction assumed by the models discussed by Besag ([1974](#487667_2_En_5_Chapter.xhtml_CR11)).

Under these assumptions, we have that the joint density of any of the *q* pairs of disturbances included in the bivariate coding is given by:![$$\begin{aligned} f_{{\varepsilon _{i} \varepsilon _{l} }} (\varepsilon _{i} \varepsilon _{l} ) &amp; = \frac{1}{{2\pi \sigma ^{2} \sqrt {1 - \psi ^{2} } }}exp\left\{ { - \frac{1}{{2\sigma ^{2} \left( {1 - \psi ^{2} } \right)}}\left[ {\varepsilon _{i}^{2} - 2\psi \varepsilon _{i} \varepsilon _{l} + \varepsilon _{l}^{2} } \right]} \right\} \\ &amp; \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad if\quad l \in N(i),\quad i = 1,...q \\ \end{aligned}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ41.png)(5.41)

A composite likelihood can then be derived as the product of the *q* bivariate density functions reported in Eq. ([5.41](#487667_2_En_5_Chapter.xhtml_Equ41)) that are assumed to be independent. We can then treat such a composite likelihood as a proper likelihood and base our inference on it. In particular, multiplying the *q* Eqs. ([5.41](#487667_2_En_5_Chapter.xhtml_Equ41)), we have:

![$$\begin{aligned} L(\beta ,\sigma ^{2} ,\psi ) &amp; = \prod\limits_{{i = 1}}^{q} {f_{{\varepsilon _{i} \varepsilon _{l} }} (\varepsilon _{i} \varepsilon _{l} )} \\ &amp; = \prod\limits_{{i = 1}}^{q} {\frac{1}{{2\pi \sigma ^{2} \sqrt {1 - \psi ^{2} } }}exp\left\{ { - \frac{1}{{2\sigma ^{2} \left( {1 - \psi ^{2} } \right)}}\left[ {\varepsilon _{i}^{2} - 2\psi \varepsilon _{i} \varepsilon _{l} + \varepsilon _{l}^{2} } \right]} \right\}} \\ &amp; = (2\pi )^{{ - q}} (\sigma ^{2} )^{{ - q}} (1 - \psi ^{2} )^{{ - \frac{q}{2}}} \\ &amp; \quad \quad exp\left\{ { - \frac{1}{{2\sigma ^{2} \left( {1 - \psi ^{2} } \right)}}\sum\limits_{{i = 1}}^{q} {\left[ {\varepsilon _{i}^{2} - 2\psi \varepsilon _{i} \varepsilon _{l} + \varepsilon _{l}^{2} } \right]} } \right\} \\ \end{aligned}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ42.png)(5.42)and correspondently the log-likelihood is equal to:![$$l(\beta ,\sigma^{2} ,\psi ) = const - qln(\sigma^{2} ) - \frac{q}{2}ln(1 - \psi^{2} ) - \frac{1}{{2\sigma^{2} \left( {1 - \psi^{2} } \right)}}\sum\limits_{i = 1}^{q} {\left[ {\varepsilon_{i}^{2} - 2\psi \varepsilon_{i} \varepsilon_{l} + \varepsilon_{l}^{2} } \right]}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ43.png)(5.43)Let us now introduce some new symbolism. Let ![$$\alpha_{1} ,\alpha_{2} ,\alpha_{3} ,\alpha_{4} ,\alpha_{5} {\text{ and }}\alpha_{6}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq123.png), be a set of statistics defined as follows:![$$\begin{gathered} \alpha _{1} = \sum\limits_{{i = 1}}^{q} {Z_{i}^{2} } + \sum\limits_{{l = 1}}^{q} {Z_{l}^{2} } = \sum\limits_{{j = 1}}^{{2q}} {Z_{j}^{2} } \quad \quad \quad \alpha _{2} = \sum\limits_{{i = 1}}^{q} {y_{i}^{2} } + \sum\limits_{{l = 1}}^{q} {y_{l}^{2} } = \sum\limits_{{j = 1}}^{{2q}} {y_{j}^{2} } \hfill \\ \alpha _{3} = \sum\limits_{{i = 1}}^{q} {Z_{i}^{{}} y_{i} } + \sum\limits_{{l = 1}}^{q} {Z_{l}^{{}} y_{l} } = \sum\limits_{{j = 1}}^{{2q}} {Z_{j}^{{}} y_{j} } \quad \alpha _{4} = \sum\limits_{{i = 1}}^{q} {Z_{i}^{{}} y_{l} } + \sum\limits_{{l = 1}}^{q} {Z_{l}^{{}} y_{i} } \hfill \\ \alpha _{5} = \sum\limits_{{i = 1}}^{q} {Z_{i}^{{}} Z_{l} } \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \alpha _{6} = \sum\limits_{{i = 1}}^{q} {y_{i}^{{}} y_{l} } \hfill \\ \end{gathered}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ44.png)(5.44)Notice that in the above definitions, for notational convenience, with the expression ![$$\sum\limits_{i = 1}^{q} {Z_{i}^{{}} Z_{l} }$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq124.png) we indicate for brevity ![$$\sum\limits_{i = 1}^{n} {\sum\limits_{l \in N(i)} {Z_{i} Z_{l} } }$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq125.png) that is the sum of products between the two observations belonging to the same pair (and similarly for the other expressions in Eqs. ([5.44](#487667_2_En_5_Chapter.xhtml_Equ40))). We will consistently employ this notational simplification. Arbia ([2012](#487667_2_En_5_Chapter.xhtml_CR4)) has shown that, under the assumptions of the model, Eq. ([5.43](#487667_2_En_5_Chapter.xhtml_Equ39)) admits a maximum, that this maximum is unique and that it is achieved in the points obtained as the solution of the following system of non-linear equations:![$$\left\{ {\begin{array}{*{20}c} {\hat{\beta }_{{BML}} = \frac{{\alpha _{3} - \hat{\psi }_{{BML}} \alpha _{4} }}{{\alpha _{1} - 2\hat{\psi }_{{BML}} \alpha _{5} }}\quad \quad {\text{(5}}{\text{.45)}}} \\ {\hat{\sigma }_{{BML}} ^{2} = \frac{{\sum\limits_{{i = 1}}^{q} {\left( {\varepsilon _{i}^{2} - 2\hat{\psi }_{{BML}} \varepsilon _{i} \varepsilon _{l} + \varepsilon _{l}^{2} } \right)} }}{{2q(1 - \hat{\psi }_{{BML}}^{2} )}} = \frac{{\alpha _{2} + \hat{\beta }_{{BML}}^{2} \alpha _{1} - 2\hat{\beta }_{{BML}} \alpha _{3} - 2\hat{\psi }_{{BML}} \alpha _{6} - 2\hat{\psi }_{{BML}} \hat{\beta }_{{BML}}^{2} \alpha _{5} + 2\hat{\psi }_{{BML}} \hat{\beta }_{{BML}} \alpha _{4} }}{{2q\left( {1 - \hat{\psi }_{{BML}}^{2} } \right)}}\quad \quad {\text{(5}}{\text{.46)}}} \\ {\hat{\psi }_{{BML}} = \frac{{\sum\limits_{{i = 1}}^{q} {\varepsilon _{i} \varepsilon _{l} } }}{{q\hat{\sigma }_{{BML}}^{2} }} = \frac{{\alpha _{6} - \hat{\beta }_{{BML}} \alpha _{4} + \hat{\beta }_{{BML}}^{2} \alpha _{5} }}{{q\hat{\sigma }_{{BML}}^{2} }}\quad \quad {\text{(5}}{\text{.47)}}} \\ \end{array} } \right.$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equc.png)

Arbia ([2012](#487667_2_En_5_Chapter.xhtml_CR4)) termed this estimators the Bivariate marginal maximum likelihood estimator (or *BML*).

Notice that, if ![$$\psi = 0$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq126.png) (case of pairwise bivariate spatial independence of the regression disturbances), in Eq. ([5.45](#487667_2_En_5_Chapter.xhtml_Equc)) we have:![$$\hat{\beta }_{BML} = \frac{{\psi \alpha_{4} - \alpha_{3} }}{{2\psi \alpha_{5} - \alpha_{1} }} = \frac{{\alpha_{3} }}{{\alpha_{1} }} = \frac{{\sum\limits_{j = 1}^{2q} {x_{j}^{{}} y_{j} } }}{{\sum\limits_{j = 1}^{2q} {x_{j}^{2} } }} = \hat{\beta }_{ML}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ45.png)(5.48)whereas in Eq. ([5.46](#487667_2_En_5_Chapter.xhtml_Equc)) we have:![$$\hat{\sigma }_{BML}^{2} = \frac{1}{2q}\sum\limits_{i = 1}^{q} {\left[ {\varepsilon_{i}^{2} + \varepsilon_{l}^{2} } \right]} = \frac{1}{2q}\sum\limits_{j = 1}^{2q} {\varepsilon_{j}^{2} } = \hat{\sigma }_{ML}^{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equ46.png)(5.49)so that the solutions correspond to the familiar *ML* estimators of, respectively, ![$$\beta$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq127.png) and ![$$\sigma^{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq128.png) in the case of independent errors (see Chapter [1](#487667_2_En_1_Chapter.xhtml)). Notice also that the estimator ![$$\hat{\psi }_{BML}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq129.png) derived in Eq. ([5.47](#487667_2_En_5_Chapter.xhtml_Equc)) corresponds to the intuitive estimator of the spatial correlation among the disturbances.

In the quoted paper Arbia ([2012](#487667_2_En_5_Chapter.xhtml_CR4)) proves that the *BML* estimators are normally distributed, unbiased in small samples and weakly consistent. The exact Fisher Information matrix and the exact standard errors of the estimators are also derived to be used in confidence interval estimation and hypothesis testing. Apart from the analytical and computational advantages, the *BML* estimators also provide some interesting interpretative advantages. In fact, consider again the formal expression of the *BML* estimator of the regression parameter *β* derived in Eq. ([5.45](#487667_2_En_5_Chapter.xhtml_Equc)): ![$$\hat{\beta } = \frac{{\alpha_{3} - \psi \alpha_{4} }}{{\alpha_{1} - 2\psi \alpha_{5} }}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq130.png). The numerator of this expression represents the covariance between *Z* and *y* (the term ![$$\alpha_{3}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq131.png)) augmented with the extra term ![$$- \psi \alpha_{4}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq132.png) which represents the spatial spillover of the variable *Z* in one location onto the variable *y* in a neighboring location belonging to the same pair (the term ![$$\alpha_{4}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq133.png)), weighted with the spatial correlation parameter *ψ*. Similarly the denominator represents the variance of the independent variable (the term ![$$\alpha_{1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq134.png)) augmented with the term ![$$- 2\psi \alpha_{5}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq135.png) representing the spatial autocovariance of variable *Z* (the term ![$$\alpha_{5}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq136.png)), weighted with the spatial correlation of the error term. The interpretation is rather straightforward. In the case of positive error spatial correlation (![$$\psi &gt; 0$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq137.png)), if the spatial spillover between *Z* and *y* and the spatial autovariance of *Z* are of different sign, we can monitor the multiplicative effect of a change in variable *Z* on variable *y*. In particular if the spatial spillover (![$$\alpha_{4}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq138.png)) is negative and the spatial autocovariance of *Z* (![$$\alpha_{5}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq139.png)) is positive the multiplicative effect will be emphasized. The formal expression of the *BML* estimator ![$$\hat{\beta }$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq140.png) shows also that, in the presence of a strong positive spatial correlation of the independent variable, the effect on *y* of a variation in the independent variable is more pronounced in the presence of a positive spillover between the two variables. This result has an intuitive explanation. In fact, one location benefits not only from an increase of *Z* in the same location, but also for the increase of *Z* in the neighboring locations. Similarly the formal expression of the *BML* estimator of β (Eq. ([5.45](#487667_2_En_5_Chapter.xhtml_Equc))) also shows that we can have a higher impact of the independent variable on the dependent variable even if there is no spatial spillover between the two. In fact, when ![$$\alpha_{4}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq141.png) = 0, the effect on y of a variation in the independent variable will be more pronounced if ![$$\alpha_{5}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq142.png) > 0, that is in the presence of a positive spatial correlation in the independent variable.

As already mentioned, given that the exact Fisher Information matrix can be formally derived, standard likelihood-based hypothesis testing procedures can be applied to this new specification. However, this framework also allows a further approach to standard errors evaluation and to hypothesis testing based on the idea of resampling. Resampling methods for sets of dependent random variables have a long tradition in statistics dating back to the earlier contributions of Solow ([1985](#487667_2_En_5_Chapter.xhtml_CR36)), Künsch ([1989](#487667_2_En_5_Chapter.xhtml_CR22)), Arbia ([1990](#487667_2_En_5_Chapter.xhtml_CR2)) and Sherman ([1996](#487667_2_En_5_Chapter.xhtml_CR34)). The bivariate coding technique presented in this section is based on the identification of a subsample of pairs of units. However, in any given empirical situation the bivariate coding scheme is non-unique. Even in the very simple example reported in Fig. [5.3](#487667_2_En_5_Chapter.xhtml_Fig3) we can, in fact, produce 4 different codings (and consequently to four different estimations of the model’s parameters) as it is shown in Fig. [5.4](#487667_2_En_5_Chapter.xhtml_Fig4).![](images/487667_2_En_5_Chapter/487667_2_En_5_Fig4_HTML.png)

4 grids of 10 by 5\. a. Rows 2 and 4 have cross symbols in columns 2, 3, 5, 6, 8, and 9\. b. Rows 1 and 3 have cross symbols in columns 2, 3, 5, 6, 8, and 9\. c. Rows 1 and 3 have cross symbols in columns 1, 2, 4, 5, 7, and 8\. d. Rows 2 and 4 have cross symbols in columns 1, 2, 4, 5, 7, and 8.

Fig. 5.4

Four different bivariate coding schemes for the data in Fig. [5.3](#487667_2_En_5_Chapter.xhtml_Fig3)

The number of possible configurations could be even larger when dealing with irregular spatial data like those encounters in practical applications. Dealing with very large sample size, we can therefore derive many possible bivariate coding schemes, and correspondently many different parameters’ estimations allowing the derivation of a resampling distribution. Under this respect the *bivariate coding* approach suggests a formal way of bootstrapping spatial data in a regression context preserving the condition of independence between the subsamples while not destroying the features of spatial dependence of the data.

Example 5.4 Monte Carlo assessment of BML estimation method

*Arbia*([2013a](#487667_2_En_5_Chapter.xhtml_CR6)) *and Arbia et al.*[2013a](#487667_2_En_5_Chapter.xhtml_CR6) *evaluate the performances of the BML method by examining both artificially generated data and real datasets. In particular in Arbia*[2013a](#487667_2_En_5_Chapter.xhtml_CR6) *the author shows, by means of some Monte Carlo experiments, that the BML estimates are very accurate while* *the computing time* *is negligible: with an Intel core i7 processor working at 2.7 GHz, the time required for the calculations ranges between 0.9 ms when the sample size is n* = *100 to 7 ms when n* = *400.*

## 5.5 Handling the Second “V” of Big Data (Velocity) in Spatial Regressions

In the introduction to this Chapter we remarked that the challenges related to the recent Big Data revolution are not only connected with the huge quantity of data which are generated, but also with the time frequency with which these data can become available in many empirical applications. In the preceding sections we have documented with at a certain level of detail some of the most recent methodological advances that were introduced in the literature to face the computational problems posed by the estimation of spatial econometric models using large datasets. Comparatively less effort has been recently devoted to proposing methods to tackle the problems connected with the incredible high speed with which data are acquired in some of the current applications. Indeed, sometimes data are collected with such a high time frequency that it becomes challenging to keep the pace with the estimation of the complex spatial models described in the present book. In this context, recursive estimators can be effective to solve some of the issues connected with the computational time.

However, while simple statistics (such as variance or correlation) can be easily calculated in a recursive way (Felber, [2015](#487667_2_En_5_Chapter.xhtml_CR03)) and some recursive expressions have been derived in the case of linear regression models (Seidou & Ouarda, [2007](#487667_2_En_5_Chapter.xhtml_CR07); Wermuth, [1992](#487667_2_En_5_Chapter.xhtml_CR09)) and of time series regressions (Escobar & Moser, [1993](#487667_2_En_5_Chapter.xhtml_CR02); Hiriotappa et al., [2017](#487667_2_En_5_Chapter.xhtml_CR05)), the task of obtaining similar expressions for the case of spatial regression models has recorded only a limited number of contributions and represents a promising future field of research. In a recent paper Ghiringhelli et al. ([2022](#487667_2_En_5_Chapter.xhtml_CR15)), attacked the problem in the case of a spatial error regression model (SEM). They proposed two recursive estimation strategies. The first one assumes that the spatial correlation parameter of a SEM is stable in a reasonable interval of time so that it can be estimated only in the first moment of the procedure and kept fixed for the following streaming steps. The second strategy derives a simple expression to update the spatial weight matrix at each step of the streaming. Based on the results of a set of Monte Carlo simulations, they concluded that both strategies, produce significant advantages in terms of the computational effort, without deteriorating significantly the inferential conclusions in terms of the size and the power of the test on the model’s parameters.

Although limited to the case of a spatial error model, the results of Arbia et al. ([2022](#487667_2_En_5_Chapter.xhtml_CR7)) can prove extremely useful in practical instances when empirically grounded decisions need to be taken timely and effectively, based on streaming of spatial databases, as it happens, for instance, in situations related to health surveillance or to environmental emergency.

## 5.6 R Codes

When dealing with the **MESS specification**, the R library Matrix, contains the function expm which allows computing the exponential of a matrix (see Eq. ([5.5](#487667_2_En_5_Chapter.xhtml_Equ5))). First of all, as usual, we need to download the package with the command install.packages(“matrix”)and then we need to call it back in each new session with command library(matrix). The exponential of a matrix *A*, say, can be executed through the command.

>expm(A)

with *A* a real positive definite matrix. Even if the exponential of a matrix is defined as the infinite Taylor series, it is approximated using Ward's diagonal Padé approximation (Moler & Van Loan, [2003](#487667_2_En_5_Chapter.xhtml_CR27)).

The R package spdep also contains a routine for estimating a Spatial Lag Model using the *MESS* specification. The command is very simple and mirrors closely the command for the corresponding Spatial Lag model presented in Sect. [3.​8](#487667_2_En_3_Chapter.xhtml). The syntax of the command is the following:

> model1<-lagmess(formula=y ~ x+y, data=filename, listw=w)

with *W* a weight matrix.

For the **unilateral approximation** once a likelihood is specified explicitly (like, e.g., in Eq. ([5.38](#487667_2_En_5_Chapter.xhtml_Equ36)) for a unilateral Spatial Lag Model) it is only necessary a routine for maximizing it with respect to the parameters. To this aim we can use the specific R library maxLik which can be installed by typing the command install.packages(“maxLik”) the first time and then, at the beginning of each session, the command library (maxLik).

Once the library is installed, we have to write a log-likelihood function (call it, e. g., loglik) as a function of a set of parameters (say beta, sigma, lambda, rho etc.). The R command for likelihood maximization is:

> mle <- maxLik(logLik = logLikFun, start = c(beta = 0, sigma = 1, lambda=0.2, rho=0.1))

with beta = 0, sigma = 1, lambda = 0.2, rho = 0.1 arbitrary initial values for the numerical search of the maximum and mle a conventional name for the model. The results of the maximization procedure can be then displayed by typing:

> summary(mle)

Furthermore, one possible interpretation of the unilateral approximation is to consider for each unit only the first nearest neighbor (see Example [2.​1](#487667_2_En_2_Chapter.xhtml)) in the definition of the *W* matrix (see Example [5.3](#487667_2_En_5_Chapter.xhtml_FPar3)). In this case, having in hand a shape file (say poly) we start deriving the coordinates of the centroids (as we have illustrated in Sect. [2.​3.​3](#487667_2_En_2_Chapter.xhtml)):

coords<-coordinates(poly)

then we identify for each unit the first nearest neighbor through the command:

knn<-knearneigh(coords, k=1)

Notice that the command can be generalized to the search of a number *k* of neighbors. In a next step, we derive a system of neighborhood on the basis of our definition of neighborhood through the command:

nn<-knn2nb(knn)

and finally we derive the *W* matrix, as usual, through the command:

w<-nb2listw(nn)

Applying the usual commands for inference on a spatial model will lead to a unilateral approximation which will produce the output in a much shorter time.

For the **bivariate coding approach** to the estimation of a Spatial Error Model no specific routine is required. To implement the procedure, we only need a program to select randomly pairs of non-adjacent spatial units and then use the information contained in this subsample to calculate the closed-form solutions of the estimators reported in Eq. ([5.45](#487667_2_En_5_Chapter.xhtml_Equc)) to ([4.​47](#487667_2_En_4_Chapter.xhtml)).

One possibility for the random selection of independent pairs is to use the procedure illustrated in Arbia and Salvini ([2024](#487667_2_En_5_Chapter.xhtml_CR5)) whose code can be found at the following github: [https://​github.​com/​NiccoloSalvini/​efficient-pairwise-likelihood](https://github.com/NiccoloSalvini/efficient-pairwise-likelihood)).

Key Terms and Concepts Introduced

*   Big data

*   Sparse and dense weight matrices

*   Computing time and storage limitations

*   Matrix exponential transformation

*   First-order neighbors

*   Higher-order neighbors

*   Matrix power expansion

*   Matrix exponential spatial specification

*   Isotropy and anisotropy

*   Directional bias of spatial relationships

*   Asymmetric spatial relationships

*   Core-periphery models

*   Test of isotropy

*   Anisotropic spatial lag model

*   Unilateral approximation

*   Unilateral spatial lag model

*   Predecessors-neighbors

*   Composite likelihood

*   Pairwise likelihood

*   Pseudo likelihood

*   Bivariate coding technique

*   Bivariate marginal maximum likelihood estimator

*   Spatial resampling and spatial bootstrap

Questions

1.  1.

    What are the problems that emerge when using a maximum likelihood approach with very large sample size?

2.  2.

    Why are the problems more dramatic in the case of a dense ***W*** matrix and, conversely, less dramatic when considering a sparse ***W*** matrix?

3.  3.

    What are the advantages of using the MESS specification of a Spatial Lag model with respect to a maximum likelihood estimation approach?

4.  4.

    Illustrate the differences between the concept of asymmetry and the concept of anisotropy.

5.  5.

    Given the computational advantages, what is the major pitfall of using the Bivariate Marginal maximum likelihood approach with respect to the full maximum likelihood approach?

Exercises

**Exercise 5.1** Consider again the boundaries of the 8 Romanian NUTS 2 regions reported in Exercise 2.1 and derive the second-order and the third-order *W* matrices, say ![$$W^{2}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq143.png) and ![$$W^{3}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq144.png). Using these matrices, derive the transformation ([5.11](#487667_2_En_5_Chapter.xhtml_Equ11)) ![$$S = e^{\alpha W}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq145.png) and develop the approximation ![$$S \approx \sum\limits_{i = 0}^{q} {\frac{{\alpha^{i} W^{i} }}{i!}}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq146.png) for ![$$\lambda = 0.9502$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq147.png), the spatial correlation parameter and *q* = *3*.

**Exercise 5.2** Consider the case of an isotropic model and consider a neighborhood in which each spatial unit has only one neighbor which is not a neighbor of any other unit. In these circumstances derive the ***W*** matrix under this hypothesis for a sample of dimension *n.* Derive also the matrix ![$$\left( {I - \lambda W} \right)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq148.png) and its inverse. Recall the formal expression of the variance–covariance matrix ![$$\Omega$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq149.png) of a unilateral Spatial Lag model and derive its inverse ![$$\Omega^{ - 1}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq150.png).

**Exercise 5.3** Given the dataset used in Examples [3.​3](#487667_2_En_3_Chapter.xhtml) and [3.​4](#487667_2_En_3_Chapter.xhtml) and in Exercises [3.​6](#487667_2_En_3_Chapter.xhtml) and [4.​8](#487667_2_En_4_Chapter.xhtml), and using a row-standardized *W* matrix, re-estimate a Spatial Lag model using the MESS specification. On the same datasets define a unilateral row-standardized *W* matrix based on the first nearest neighbor and estimate again a unilateral Spatial Lag model. Compare the results obtained with the 3 methods.

**Exercise 5.4** Consider a system of 4 spatial units arranged on a 2-by-2 regular square lattice grid and a Spatial Lag model described by the following system of equations:![$$\begin{gathered} y_{1} = a_{1} w_{12} y_{2} + b_{1} w_{13} y_{3} + \varepsilon_{1} \hfill \\ y_{2} = a_{2} w_{21} y_{1} + b_{2} w_{24} y_{4} + \varepsilon_{2} \hfill \\ y_{3} = a_{3} w_{31} y_{1} + b_{3} w_{34} y_{4} + \varepsilon_{3} \hfill \\ y_{4} = a_{4} w_{43} y_{3} + b_{4} w_{42} y_{2} + \varepsilon_{4} \hfill \\ \end{gathered}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equd.png)

Derive the parameters conditions under which the model is symmetric and those under which the model is isotropic without symmetry. Write the equations in a compact way in the case of isotropy and symmetry.

**Exercise 5.5** The hypothesis of normality is not essential to the Bivariate Marginals maximum likelihood estimator (*BML*) illustrated in Sect. [5.4.2](#487667_2_En_5_Chapter.xhtml_Sec11). Consider, as an alternative, the hypothesis that the errors follow a bivariate exponential distribution Type II. In this case, we have the following model:![$$y_{i} = \beta {\text{x}}_{i} + \varepsilon_{i}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Eque.png)and, for each pair of disturbances, say *i* and *l,* such that ![$$l \in N(i)$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq151.png):![$$f_{{\varepsilon _{i} \varepsilon _{l} }} (\varepsilon _{i} \varepsilon _{l} ) = e^{{ - \varepsilon _{i} - \varepsilon _{l} }} \left[ {1 + \alpha (2e^{{ - \varepsilon _{i} }} - 1)(2e^{{ - \varepsilon _{l} }} - 1)} \right],\,i = 1,....,q.\,\rho = \frac{\alpha }{4}$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_Equf.png)with ![$$\rho$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq152.png) the spatial error parameter. Under these hypotheses, derive the likelihood function and the conditions for the *BML* estimators of the vector of parameters ![$$\beta$$](images/487667_2_En_5_Chapter/487667_2_En_5_Chapter_TeX_IEq153.png).© The Author(s), under exclusive license to Springer Nature Switzerland AG 2024G. ArbiaA Primer for Spatial EconometricsPalgrave Texts in Econometrics[https://doi.org/10.1007/978-3-031-57182-4_6](https://doi.org/10.1007/978-3-031-57182-4_6)

# 6. Conclusions: What’s Next?

Giuseppe Arbia^([1](#487667_2_En_6_Chapter.xhtml_Aff5) [ ](#487667_2_En_6_Chapter.xhtml_ContactOfAuthor2))(1)Catholic University of the Sacred Heart, Rome, ItalyGiuseppe ArbiaEmail: [giuseppe.arbia@unicatt.it](mailto:giuseppe.arbia@unicatt.it)

As said in the foreword, we conceived this text not as a comprehensive book, but as a bridge between the unspecialized econometric textbook literature and the more advanced spatial econometrics textbooks. So we imagine our typical reader who has studied a general econometric textbook (like, e.g., Greene, [2018](#487667_2_En_6_Chapter.xhtml_CR33)), has devoted some time to the study of the present monograph and now is eagerly waiting for some directions as to where to move next. In this respect we can advise different (although not necessarily mutually exclusive) directions.

Similarly to what happens in time series econometrics with the theory of random processes (Hamilton, [1994](#487667_2_En_6_Chapter.xhtml_CR34)), at the basis of the spatial econometric models treated in this book we find the notion of random fields. If the reader wants to go more into depth with the inferential statistical foundations and the probabilistic roots of the models treated here, he/she can refer to Arbia ([2006](#487667_2_En_6_Chapter.xhtml_CR4)) which contains an exhaustive account of the random field models that are at the basis of the *SARAR* paradigm plus a number of other random fields potentially very useful in spatial econometrics and still not adequately considered in the current literature. An example is represented by an alternative specification of the Spatial Lag and the Spatial Error models based on conditional, rather than marginal, probability distribution. This approach was originally introduced by Besag ([1974](#487667_2_En_6_Chapter.xhtml_CR22)) and has been recently considered in the spatial econometrics literature by Sain and Cressie ([2007](#487667_2_En_6_Chapter.xhtml_CR46)) and Ippoliti et al*.* ([2014](#487667_2_En_6_Chapter.xhtml_CR35)). Going even more to the roots of their statistical basis, spatial econometric models found on spatial statistical methods. Good presentations of this topic can be found in Ripley ([1981](#487667_2_En_6_Chapter.xhtml_CR45)), Cressie ([1993](#487667_2_En_6_Chapter.xhtml_CR25)), Gaetan and Guyon ([2009](#487667_2_En_6_Chapter.xhtml_CR31)) and Cressie and Wikle ([2011](#487667_2_En_6_Chapter.xhtml_CR26)). Under this respect, in spatial statistics it is typical to distinguish between methods designed for data observed on points, lines and areas. Point data methods are designed to study the observed regularities in the distribution of individuals in the plane; line data methods are defined to explain the spatial interactions between individuals that are observed along networks (like flows of goods, individuals and information in the geographical space); finally areal methods refer to data observed as aggregates within portion of space, generally countries or regions. In the present book we have chosen to concentrate on the treatment of regional data while neglecting the other two typologies of spatial data. Readers that after consulting the present book are interested in deepening their knowledge on these subjects can refer to the existing literature (still scattered in econometrics) on the so-called *point pattern analysis* (see, e.g., papers like Marcon and Puesch, [2003](#487667_2_En_6_Chapter.xhtml_CR38); Duranton & Overman, [2005](#487667_2_En_6_Chapter.xhtml_CR30) and Arbia et al., [2008](#487667_2_En_6_Chapter.xhtml_CR16), [2010](#487667_2_En_6_Chapter.xhtml_CR18), [2012a](#487667_2_En_6_Chapter.xhtml_CR17), [2012b](#487667_2_En_6_Chapter.xhtml_CR19), [2021](#487667_2_En_6_Chapter.xhtml_CR43)) and on its use in spatial econometrics (the book by Arbia et al., [2022](#487667_2_En_6_Chapter.xhtml_CR15)) and to books like LeSage and Pace ([2009](#487667_2_En_6_Chapter.xhtml_CR37)) and Patuelli and Arbia ([2014](#487667_2_En_6_Chapter.xhtml_CR42)) for *spatial interaction* *models*.

Even if this textbook covers a substantial part of the spatial econometric models, there are still a number of topics intentionally omitted to keep the discussion limited to the essentials and as simple as possible. If the reader wishes to enlarge the variety of modeling alternatives available, he/she can consult the book by Anselin ([1988](#487667_2_En_6_Chapter.xhtml_CR1)) which, although dated, still represents a precious source of references in the subject. Here the reader will find references, among the other, to topics like the analysis of spatial heterogeneity, robust estimation methods, seemingly unrelated spatial regressions, pre-testing and bootstrapping in a spatial context, non-nested tests, spatial expansion methods, edge effects and others. A further interesting emerging topic in spatial econometrics, omitted in the present context, is represented by quantile regression models for which the reader is referred to the comprehensive book by Koenker (2005) for the necessary background and to, e.g., McMillen ([2013](#487667_2_En_6_Chapter.xhtml_CR40)) and Arbia and Semerikova (forthcoming) for spatial applications.

If the interest is mainly practical, the reader will have to develop a deeper knowledge and practice of the available software to treat spatial data and spatial relationships. As clarified in the foreword, even if this textbook presents a series of computer tutorials and practical exercises on R, STATA and Python, it certainly cannot be considered a comprehensive course on the use of such tools in spatial econometrics. A precious source of references for R is the textbook by Bivand et al. ([2008](#487667_2_En_6_Chapter.xhtml_CR23)).

As a reference for STATA see StataCorp ([2023](#487667_2_En_6_Chapter.xhtml_CR47)) and the updates at the website [http://​www.​stata.​com/​](http://www.stata.com/), together with papers like Drukker et al., ([2013a](#487667_2_En_6_Chapter.xhtml_CR27), [2013b](#487667_2_En_6_Chapter.xhtml_CR28), [2013c](#487667_2_En_6_Chapter.xhtml_CR29)). Concerning the use of Python for spatial analysis, the software GeoDA and PySAL developed by Luc Anselin and his co-workers (see Anselin & Rey, [2014](#487667_2_En_6_Chapter.xhtml_CR2) and Rey & Anselin, [2007](#487667_2_En_6_Chapter.xhtml_CR44)) contain one of the more extensive libraries of procedures in spatial analysis and spatial econometrics (see [https://​geodacenter.​github.​io/​GeoDaSpace/​resources.​html](https://geodacenter.github.io/GeoDaSpace/resources.html)). Also notice that, for the Bayesian inference on spatial model, a useful reference is represented by the software INLA (Blangiardo & Cameletti, [2015](#487667_2_En_6_Chapter.xhtml_CR24); Gomez-Rubio, [2020](#487667_2_En_6_Chapter.xhtml_CR32)).

If the aim of our reader is that of having a good idea of the ongoing cutting-edge research in the subject both under the theoretical and the applied point of view, he/she can refer to the paper by Arbia ([2012](#487667_2_En_6_Chapter.xhtml_CR5)) (who surveys 230 papers published in the period 2007–2011) and to a series of special issues of various scientific journals devoted to the subject which appeared in recent years, like those hosted in journals like Journal of Econometrics (see Baltagi et al., [2007](#487667_2_En_6_Chapter.xhtml_CR21)), Empirical Economics (see Arbia & Baltagi, [2008](#487667_2_En_6_Chapter.xhtml_CR6)), Papers in Regional Science (see Arbia & Fingleton, [2008](#487667_2_En_6_Chapter.xhtml_CR7)), Regional Science and Urban Economics (see Arbia & Kelejian, [2010](#487667_2_En_6_Chapter.xhtml_CR8)), Journal of Regional Science (Patridge et al., [2012](#487667_2_En_6_Chapter.xhtml_CR41)), Economic Modelling (see Arbia et al., [2012a](#487667_2_En_6_Chapter.xhtml_CR17), [2012b](#487667_2_En_6_Chapter.xhtml_CR19)), Spatial Economic Analysis (see Arbia & Prucha, [2013](#487667_2_En_6_Chapter.xhtml_CR10); Le Gallo & Chasco, [2015](#487667_2_En_6_Chapter.xhtml_CR36); Piacentino et al., [2021](#487667_2_En_6_Chapter.xhtml_CR43)), Geographical Analysis (see Arbia & Thomas, [2014](#487667_2_En_6_Chapter.xhtml_CR12)), Econometrics (Arbia & Lee, [2016](#487667_2_En_6_Chapter.xhtml_CR9)), Regional Science and Urban economics (Zhenlin, [2019](#487667_2_En_6_Chapter.xhtml_CR48)), Journal of Geographical Systems (Antonakakis, [2020](#487667_2_En_6_Chapter.xhtml_CR3)), and to the Journal of Spatial Econometrics, published since 2020 ([https://​www.​springer.​com/​journal/​43071](https://www.springer.com/journal/43071)).

For keeping the pace with current advances and activities related to spatial econometrics, the reader can also refer to the website of the Spatial Econometrics Association ([https://​www.​spatialeconometr​icsassociation.​org/​](https://www.spatialeconometricsassociation.org/)) a scientific association which works very actively in the field since its foundation in 2006 and in the future.

Finally, if the readers were so kind to read this book to the end and enjoyed it enough, perhaps in the future they could refer to a possible third edition of it.

IndexAadjusted R²6, 20, 22, 26aggregation matrix186Akaike information criterion (AIC)6, 26anisotropic spatial lag model206, 221anisotropy204, 205, 208, 209, 221approximate solutions195a-spatiallogit model123, 124, 133, 174probit model123, 128, 130, 136, 174, 175asymmetric spatial relationships221asymmetry204, 205, 221asymptoticefficiency88normality4, 126, 133, 138, 166, 171unbiasedness4autocorrelation11, 12, 14, 27, 31, 32, 36, 39–41, 49, 56, 59, 61, 82, 92–95, 102, 106, 116, 121, 129, 158, 159, 179Average Direct Impact (ADI)99, 100Average Total Impact (ATI)99Average Total Impact From (ATIF)99Average Total Impact To (ATIT)99Bbandwidth157–160, 172, 181, 182, 184, 187Barro and Sala-i-Martin Model8, 14, 153, 207Bartlett-triangular kernel117, 172Bayesianapproachix, 137, 159, 162, 165, 201approach to geographically weighted regression (GWR)155, 156information criterion (BIC)6, 26Bayesian approachix, 137, 159, 162, 165, 201Bayesian inference161, 226Bayesian spatial models111, 161best feasible generalized spatial two-stage least squares estimators106best linear unbiased estimator (BLUE)2, 26Big Data193, 218, 221binary models127, 184bi-square kernel157, 172, 184bivariatecoding technique195, 217, 221marginal maximum likelihood estimator195, 216, 221bootstrap218, 221, 226breast cancer risk204Breusch–Pagan test of homoscedasticity21, 26, 27Ccalibration158, 185censoring138chi-square distribution5, 168closed-form solution195, 198, 199, 221Cobb–Douglas production function9, 10Cochrane–Orcutt transformation89, 106, 107, 149–151coefficient of determination (R²)6, 9, 12, 26Complete Spatial Randomness pattern167composite likelihood213, 215, 221computational issuesxii, 69, 159, 193, 195computing time136, 194, 195, 198, 203, 213, 218, 221conditional probability distribution210, 225conjugate distribution164connectivity matrix32consistency, weak2consumer choice models122core–periphery models205, 221correlation matrix11–13, 73, 214cosine kernel118count datavii, 122, 138cross-sectional data140, 180cross-validation158–160, 181, 182, 185, 187crowdsourced data166Ddatacrime, Columbus49, 50, 54economic27, 194educational achievements, Georgia159house price, Boston79, 84, 91, 109luxury houses, Baltimore126, 138production function, Munnel’s50, 141, 152public capital productivity141, 152regional convergence, Italy8, 14used car price, US73dense weight matrices221determinants of crime118, 164diagnostic checking106dichotomous variable123, 184directional bias204, 205, 207–209, 221discrete choicemodelsxii, 122, 138, 159, 184models in geographically weighted regression181, 182distance-decay of spatial correlation169distributionchi-square5, 167, 168F-Fisher5logistic124, 125normal96, 123, 129, 132t-Student5duration models138Durbin–Watson test12, 27, 56, 57Eedge effects226efficiency2, 4, 26, 88, 91, 129, 136, 141, 159, 169, 207EM algorithm130, 184endogeneity15, 67, 68, 76–79, 87, 89, 90, 113, 114, 127, 129, 170, 171Endogeneous weight matrices170Endogenous Weighting Matrices166Epanechnikov (quadratic) kernel117, 172, 186estimation methodsbest feasible generalized spatial two stage least square (BFGS2SLS)91best linear unbiased estimator (BLUE)2, 26feasible generalized least square (FGLS)68, 70generalized least squares (GLS)13, 14, 16, 27, 31, 67, 70, 141, 149generalized method of moments (GMM)113, 129, 133, 145, 175, 181generalized spatial two-stage least square (GS2SLS)89–91instrumental variables (IV)16, 171linearized GMM129, 133, 139, 175, 184maximum likelihood (ML)xii, 3, 7, 13, 26, 68, 77, 87, 88, 101, 105, 129, 130, 145, 179, 194method of moments (MM)4, 17, 26ordinary least squares (OLS)2, 26, 141pseudo-maximum likelihood69, 157, 213, 221seemingly unrelated226two-stage least square (2SLS)16, 27, 77, 101, 105within141, 151Euclidean distance168exogeneity2, 16, 27, 78Ffeasible GS2SLS91, 183first-order neighbors52, 196, 221Fisher’s information matrix4, 7, 26fixed effects141, 144, 145, 151, 153, 176–180, 184frequents approach144GGaussiandistribution8, 118, 157, 167, 213kernel181, 182, 184, 187generalizedleast squares (or Aitken) estimation criterion (GLS)13, 27method of moments estimation4, 17, 26, 106, 131probit and logit disturbances184spatial two-stage least estimation96, 103geographical information systems (GIS)45geographically weighted regression155, 156, 184, 187geology204Geo-reference economic data194Gerschgorin theorem62Gibbs sampler136, 169gradient terms134, 135, 184HHAC estimators116, 183health planning201, 211heteroscedasticityvii, 14, 19, 21, 27, 112–114, 116, 121, 127–129, 131, 157, 159, 173, 179higher-order neighbors196, 221high-resolution medical images194homogeneity11, 160house price64, 65, 79, 82, 84, 91, 109, 199, 205human genome194Iidempotent matrix16idiosyncratic, error term141, 143, 148, 149, 152, 185impact measuresADI99ATI99, 100ATIF99ATIT99in a Logit and in a Probit model123, 124, 127index function123, 184individual error term141, 143, 149information matrix4, 7, 26, 94, 126, 217instrumental variables16, 171instruments16, 27, 68, 78, 79, 90, 96, 113–116, 132, 134, 172, 173inverse distance function166, 167inverse non-central Chi-Square distribution168inverted Gamma distribution163isotropy test204, 221iterative procedure130, 148, 164iterative search158, 159, 175, 183JJarque–Bera test7, 21, 22, 26, 27, 83Kkernel functionBartlett-triangular117, 172bi-square157, 172, 184cosine118Epanechnikov (quadratic)117, 172, 186estimation117Gaussian181, 182, 187Partzen118quadratic (bi-weight)117, 172, 186quadratic spectral118, 172quadratic (tri-weight)118tri-cube158, 184Tukey–Hanning118, 172uniform117, 173KKP model143–145, 184Kronecker product143, 184kurtosis8Llagged independent variables model62, 106, 108Lagrange Multiplier (LM), test procedure7, 27, 36, 93, 94, 106, 126land cover assessment194large sample4, 70, 88, 89, 91, 96, 122, 155, 159, 194, 195, 218latent regression123, 184, 186latent SLM Tobit model137latent variable123, 130, 131, 138, 184lattice grid31, 32, 41, 54, 58, 205, 206, 214, 222least square method131, 141Lee Instrumental Variable estimators106Likelihood factorization209Likelihood function6, 13, 63, 68, 69, 94, 109, 124, 128, 130, 132, 137, 144, 147, 161, 162, 186, 193, 198, 206, 223Likelihood ratio test6, 26, 64, 75, 82, 126, 207linearized GMM estimator129, 133, 138, 174line data225locally weighted regression155, 184logistic distribution123–125long panels140, 184Mmarginal effects129, 156, 184matrixexponential spatial specification195, 199, 221exponential transformation201, 221power expansion198, 199, 221Maximum a Posteriori161maximum distance neighborhood criterion33, 56, 157Maximum likelihoodestimation methodxii, 3, 7, 13, 26, 68, 77, 87, 88, 101, 105, 129, 130, 145, 194solution for SARAR model parameters estimation62, 86, 102, 105solution for Spatial Error model parameters estimation67, 101, 103, 105, 106, 146, 179solution for Spatial Lag model parameters estimation31, 76, 101, 105, 106, 146medical imagesxii, 194meteorology204method of moments estimation method4, 17Metropolis–Hastings (MH) algorithm164misspecification112, 155modelsanisotropic spatial lag206, 221geographically weighted regression (GWR)155, 156, 184, 187KKP143–145, 149, 184locally weighted regression155, 184logit124, 125panel145, 147, 149, 178probit123, 124, 126, 127pure spatial autoregression62, 106SARAR62, 86, 87, 102–105, 108, 112SARAR with heteroscedastic disturbance112spatial error model (SEM)62, 67, 105, 165spatial error with fixed effects144, 145, 151, 184spatial error with random effects141, 143, 147, 149, 150, 184spatial HAC116, 117, 172, 173spatial lag model (SLM)62, 76, 106spatial lag with fixed effects154, 184spatial lag with random effects147, 152, 184spatial logit127spatially lagged independent variable106, 108spatial probit127, 128, 138, 174, 175unilateral spatial lag209, 210, 221, 222Monte Carlo Markov Chain (MCMC)102, 136, 162, 164Moran’s Imodified test95, 106moments of56scatterplot58test for residual spatial autocorrelation39, 40, 82, 92, 102moving windows155, 184multivariatenormal distribution129probit127, 138Nnear-epoch dependence hypothesis171nearest neighbor, criterion33, 47, 211neighborhood criteriahigher-order196, 201, 221maximum distance33, 56, 157queen’s case56rook’s case56, 58, 206non-linear modelsix, 136non-nested test226non-parametric estimation121non-stationary spatial relationships155, 184normal distribution96, 129, 132Normal Inverse-Gamma distribution163nuisance parameters113, 184, 185OOkun’s Law37, 98, 100Ord’s decomposition69, 106, 107Ordinary Least Squares estimation method26, 141Ppairwise likelihood213, 221paneldatavii, x, xii, 111, 140, 145, 147, 149, 150, 152, 178, 180long140, 184short140, 184parameter of interest113parameter space109Partzen kernel118Phillips curve40, 97point data169, 225point pattern analysis226pooled time-series140, 184posterior distribution161–164power series expansion196predecessors-neighbors210, 221preferred direction204, 206, 209, 210pre-testing226price index63, 64prior distribution161, 162, 183properties of estimatorsasymptoticconsistency133, 138, 159, 166, 171efficiency26, 159normality4, 26, 126, 133, 138, 166, 171unbiasedness4, 26small sampleefficiency129, 141unbiasedness11pseudo-likelihood69, 157, 213pure spatial autoregression62, 106Qquadratic kernelbi-weight117, 172, 186spectral118, 172tri-weight118quasi-maximum likelihood estimation (QMLE)171queen’s case neighborhood56RR²(coefficient of determination)6, 9, 12, 26randomeffects141–145, 147, 148, 150, 151, 177–180, 184, 187fields225Rao score test (Lagrange multiplier)7, 27, 106reduced form of a model98, 99, 128, 130, 131, 133regional convergence8, 14, 153, 207relevant instruments27, 79resampling217, 218, 221robustestimation145, 226Lagrange multiplier test7, 36, 93, 94, 106rook’s case56, 58, 206Ssampleanalogue132, 169large4, 70, 88, 89, 91, 96, 122, 155, 159, 194, 195, 211, 218moment115, 116, 133, 150selectionvii, 138scan statistics155, 184Schwartz information criterion6, 26score function7, 26, 94, 124, 125seemingly unrelated regression226simple random sampling criterion167simultaneous SLM Tobit model137skewness8socialdistances33networks137, 170, 198softwareGeoDAxii, 226MatlabxiiPySAL22, 23, 25, 56, 173, 179, 181, 182, 226Rxii, 19, 23, 41, 51, 183SPSSxii, 31STATAx, xii, 21, 23, 51, 103, 226sparse weight matrices47, 194, 221spatialautocorrelation31, 32, 36, 39, 41, 49, 56, 59, 61, 93, 94, 106, 158bootstrap218, 221, 226econometric modelsexpansion methods226HAC procedures183interaction models226lag36, 53, 56, 64, 76, 87, 93, 94, 101, 105, 106, 177lag operator34quantile regression226resampling221statistics31weight matrix31, 41, 143, 170, 201, 219spatial Durbin modelix, 62, 83, 101–103, 106, 164, 165, 183spatially lagged variable35, 42, 48, 54, 56–58, 61, 68, 204spatial microeconometrics166, 194spatial Tobit modelix, 136, 175spherical disturbances2spillover64, 66, 100, 144, 217stable dynamics spatial panels184standardizedlogistic distribution123, 184normal distribution96, 123weight matrix37, 56, 57Stochastic Weighting Matrices166Stochastic weight matrices166storage limitations221strictly exogenous spatial weight matrix166, 170structural form of a model127, 184subsample155, 157, 217, 218, 221sum of squares6systems of non-linear equations216TTaylor series6, 219testsBreusch–Pagan21, 26, 27chi square5, 167Durbin–Watson12, 27, 56, 57Jarque–Bera7, 21, 22, 26, 27, 83likelihood ratio6, 26, 64, 75, 82, 126, 207modified Moran95, 96, 102, 106Moran81, 85, 94, 95, 97, 103of isotropy204, 207, 221Rao7, 27, 106Wald7, 9, 26, 75, 82, 121, 126time-demeaning144, 145, 147, 149, 184time series models83Tobler’s first law of geography169triangular distribution167tri-cube kernel158, 184truncation52, 138, 198, 199T test9, 39, 64, 82, 126Tukey–Hanning kernel118, 172two-stage instrumental variables (2SIV) approach171two-stage least square (2SLS)16, 27, 77, 83, 101, 105Uunbiasedness4, 11, 26uniform distribution167uniform kernel117, 173, 186unilateral approximation195, 204, 209, 211, 213, 220, 221unilateral spatial lag model209, 210, 220, 222unobserved heterogeneity84, 140, 141, 184unobserved variable123unstable dynamics spatial panels184Vvariance-covariance matrix11–13, 31, 68, 70, 73, 109, 112, 114–117, 121, 127–131, 133, 143, 144, 148, 150, 151, 172, 173, 196, 197, 200, 222WWald test7, 9, 26, 75, 82, 121, 126weak consistency2webscraped data166weightmatrixstandardizedWhite test for homoscedasticity12, 22within estimator141within residuals151, 184ZZellner–Revankar production9, 10, 17

* * *

1.  This section draws heavily on Arbia et al. (forthcoming).[↩︎](#fnref1)