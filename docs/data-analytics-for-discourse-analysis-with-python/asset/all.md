![](OEBPS/images/cover.jpg)

![cover](OEBPS/images/cover.jpg)![Cover: Data Analytics for Discourse Analysis with Python, Edited by Dennis Tay, published by Routledge is an imprint of the Taylor & Francis Group, an informa business](OEBPS/images/cover.jpg)

# **Routledge Studies in Linguistics**

**38 Researching Metaphors**

Towards a Comprehensive Account

*Edited by Michele Prandi and Micaela Rossi*

**39 The Referential Mechanism of Proper Names**

Cross-cultural Investigations into Referential Intuitions

*Jincai Li*

**40 Discourse Particles in Asian Languages Volume I**

East Asia

*Edited by Elin McCready and Hiroki Nomoto*

**41 Discourse Particles in Asian Languages Volume II**

Southeast Asia

*Edited by Hiroki Nomoto and Elin McCready*

**42 The Present in Linguistic Expressions of Temporality**

Case Studies from Australian English and Indigenous Australian languages

*Marie-Eve Ritz*

**43 Theorizing and Applying Systemic Functional Linguistics**

Developments by Christian M.I.M. Matthiessen

*Edited by Bo Wang and Yuanyi Ma*

**44 Coordination and the Strong Minimalist Thesis**

*Stefanie Bode*

**45 Data Analytics for Discourse Analysis with Python**

The Case of Therapy Talk

*Dennis Tay*

For more information about this series, please visit: [https://www.routledge.com/Routledge-Studies-in-Linguistics/book-series/SE0719](https://www.routledge.com/Routledge-Studies-in-Linguistics/book-series/SE0719)

First published 2024

by Routledge

605 Third Avenue, New York, NY 10158

and by Routledge

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*Routledge is an imprint of the Taylor & Francis Group, an informa business*

© 2024 Dennis Tay

The right of Dennis Tay to be identified as author of this work has been asserted in accordance with sections 77 and 78 of the Copyright, Designs and Patents Act 1988.

All rights reserved. No part of this book may be reprinted or reproduced or utilised in any form or by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying and recording, or in any information storage or retrieval system, without permission in writing from the publishers.

*Trademark notice*: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

*Library of Congress Cataloging-in-Publication Data*

Names: Tay, Dennis, author.

Title: Data analytics for discourse analysis with Python: the case of therapy talk / Dennis Tay.

Description: New York, NY: Routledge, 2024\. | Series: Routledge studies in linguistics | Includes bibliographical references and index. |

Identifiers: LCCN 2023047858 | ISBN 9781032419015 (hardback) | ISBN 9781032419022 (paperback) | ISBN 9781003360292 (ebook)

Subjects: LCSH: Discourse analysis–Data processing. | Python (Computer program language) | Psychotherapy–Language–Case studies.

Classification: LCC P302.3 .T39 2024 | DDC 401.410285–dc23/eng/20231226

LC record available at [https://lccn.loc.gov/2023047858](https://lccn.loc.gov)

ISBN: 9781032419015 (hbk)

ISBN: 9781032419022 (pbk)

ISBN: 9781003360292 (ebk)

DOI: [10.4324/9781003360292](http://doi.org/10.4324/9781003360292)

Typeset in Sabon

by Deanta Global Publishing Services, Chennai, India

# Figures

[1.1](#c1.xhtml_f1.1)   Applying time series analytics to the construction of expertise on YouTube

[1.2](#c1.xhtml_f1.2)   Documents in a two-dimensional space

[1.3](#c1.xhtml_f1.3)   Wide vs. long data

[2.1](#c2.xhtml_f2.1)   Outcome of 5,000 birthday paradox simulations

[2.2](#c2.xhtml_f2.2)   Distribution of winnings from roulette simulations

[2.3](#c2.xhtml_f2.3)   Results of simulation run A

[2.4](#c2.xhtml_f2.4)   Results of simulation run B

[2.5](#c2.xhtml_f2.5)   Results of simulation run C

[2.6](#c2.xhtml_f2.6)   Results of simulation run D

[2.7](#c2.xhtml_f2.7)   Results of simulation run E

[3.1](#c3.xhtml_f3.1)   Outcome of AHC on COVID-19 data

[3.2](#c3.xhtml_f3.2)   Outcome of *k*-means clustering on COVID-19 data

[3.3](#c3.xhtml_f3.3)   Elbow plots for the three dyads

[3.4](#c3.xhtml_f3.4)   Outcome of *k*-means clustering on the three dyads

[3.5](#c3.xhtml_f3.5)   Cluster centers of the three dyads

[4.1](#c4.xhtml_f4.1)   Predicting group labels with k-NN

[4.2](#c4.xhtml_f4.2)   Scatterplot of distribution of transcripts across therapy types

[4.3](#c4.xhtml_f4.3)   Plot of accuracy for different k values

[5.1](#c5.xhtml_f5.1)   A standard regression and residuals plot

[5.2](#c5.xhtml_f5.2)   Components of time series data

[5.3](#c5.xhtml_f5.3)   Prototypical ARIMA models as structural signatures

[5.4](#c5.xhtml_f5.4)   Examples of (non-)stationary series

[5.5](#c5.xhtml_f5.5)   (P)ACF correlograms

[5.6](#c5.xhtml_f5.6)   Output of time series model fitting

[5.7](#c5.xhtml_f5.7)   Predicted vs. observed plots for both models

[5.8](#c5.xhtml_f5.8)   Residual diagnostic plots

# Tables

[1.1](#c1.xhtml_t1.1)  A simple document-term matrix for three short reviews

[1.2](#c1.xhtml_t1.2)  Reduced tf-idf scores for ten documents

[1.3](#c1.xhtml_t1.3)  Summary variables and defining lexical categories

[2.1](#c2.xhtml_t2.1)  Training data properties

[2.2](#c2.xhtml_t2.2)  Summary of the five simulation runs

[3.1](#c3.xhtml_t3.1)  Summary variable scores for dyads A–C

[3.2](#c3.xhtml_t3.2)  Synchrony measures of the three dyads

[4.1](#c4.xhtml_t4.1)  Summary variable scores for transcripts across three therapy types

[4.2](#c4.xhtml_t4.2)  Classification report for testing data

[5.1](#c5.xhtml_t5.1)  Autocorrelation at lags 1 and 2

[5.2](#c5.xhtml_t5.2)  Basic guidelines for model selection

# 1 Introduction

DOI: [10.4324/9781003360292-1](https://doi.org/10.4324/9781003360292-1)

## Defining data analytics

A popular definition of data analytics is the processing and analysis of data to extract information for enhancing knowledge and decision making. The financial context is often used as a key example where increasingly large volumes of data are used to support better strategic planning, improve operational efficiency, enhance customer experience, drive innovation, and so on. The rapid growth of university degree programs, virtual learning platforms, consultancy services, and demand for data analysts testifies to its importance in today’s economy. Many institutions send the message that data analytics is fundamentally interdisciplinary, and they extend course offerings to students outside the STEM (science, technology, engineering, mathematics) and business fields.

Mathematician and entrepreneur Clive Humby famously proclaimed data as ‘the new oil’ near the turn of the 21st century, which may have helped to elevate the prestige and perceived novelty of data analytics in the eyes of the general public. However, core data analytic techniques like simulation, regression, classification, and clustering have long been used across various fields of academic research, although on a smaller scale than present.

Some might therefore consider the data analytics movement as a passing fad or a mere rebranding and upscaling of traditional statistical methods. Nevertheless, important key traits distinguish the two. First, data analytics is a more holistic and contextual process that spans across the trajectory from problem formulation to data collection, hypothesis testing, and interpretation. Many researchers might be inclined to narrowly equate statistical methods to the hypothesis testing phase where categorical decisions about ‘significant’ differences or relationships are made based on abstract test statistics derived from technical operations on sample data. However, just as educators have advocated a broader view of statistical analysis as a contextually driven methodological framework ([MacKay & Oldford, 2000](#c1.xhtml_re_TNFUK-C001_CIT00032)), data analytic techniques aim to make sense of data in the context of the issues they represent. These include summarizing and visualizing data in various ways, comparing alternative approaches to connect the data with the research problem, and allowing contextual knowledge to shape analytic decisions. The role of contextual or domain knowledge ([Conway, 2010](#c1.xhtml_re_TNFUK-C001_CIT00019)) is the second key trait of data analytics. Though underpinned by a common core of statistical concepts, techniques are adaptable for specific questions in different domains like business ([Chen et al., 2012](#c1.xhtml_re_TNFUK-C001_CIT00016)) and health care ([Raghupathi & Raghupathi, 2014](#c1.xhtml_re_TNFUK-C001_CIT00042)). For example, the same statistical models used to forecast stock prices can be used to forecast demand for hospital beds ([Earnest et al., 2005](#c1.xhtml_re_TNFUK-C001_CIT00020)), but model assumptions and the forecasting horizon of interest clearly differ.

[Evans and Lindner (2012)](#c1.xhtml_re_TNFUK-C001_CIT00021) discuss four subtypes of data analytics. In increasing order of complexity and value-addedness, these are descriptive analytics, diagnostic analytics, predictive analytics, and, finally, prescriptive analytics. The four subtypes were originally conceived in business contexts where ‘value’ has a concrete financial sense, but other researchers can understand them as progressive phases of inquiry into their data. Descriptive analytics is roughly synonymous with the traditional notion of descriptive statistics, where the objective is a broad overview of the data to prepare for later analysis. Simple examples include visualizing the central tendency and distribution of data with boxplots, histograms, or pie charts. The increasing sophistication and importance of visual aesthetics and user interactivity, however, has made data visualization a distinct field in itself ([Bederson & Shneiderman, 2003](#c1.xhtml_re_TNFUK-C001_CIT00008)). The next phase of diagnostic analytics involves discovering relationships in the data using statistical techniques. It is more complex and ‘valuable’ than descriptive analytics because the connections between different aspects of data help us infer potential causes underlying observed effects, addressing the *why* behind the *what*. In an applied linguistics context, for example, large differences in scores between student groups discovered in the descriptive analytics phase might motivate a correlational study with student demographics to diagnose potential sociocultural factors that explain this difference. We will later see how diagnostic analytics can also offer practical solutions like inferring missing information from incomplete datasets or assigning data to theoretically meaningful groups by their characteristics.

If diagnostic analytics is about revealing past outcomes, the next phase of predictive analytics is aimed at predicting yet-to-be-observed, or future, outcomes. This means making informed guesses about the future based on present and historical data points using core techniques like regression and time series analysis. It is clear why predictive analytics constitutes a quantum leap in value for businesses that are inherently forward looking. The same applies for objectives like automatic classification of new texts or forecasting of language assessment scores. As ever-increasing volumes of data become available, contemporary diagnostic and predictive analytics capitalize on machine learning and artificial intelligence to quickly identify patterns, build models, and make decisions with minimal human intervention. Lastly, prescriptive analytics bridges the gap between knowing and doing by translating the above insights into optimal courses of action. These actions are often split-second responses to ever-changing information and conditions, such as pricing airline tickets and self-driving cars in real time. Linguistics research is unlikely to involve this level of challenge in the near future. However, prescriptive analytics is still related to the notion of applied research, with the growing need to demonstrate how our findings improve personal and social lives.

## Data analytics for discourse analysis

Discourse analysis examines language and communication in daily life, and it aims to offer insights into human behavior, culture, and society. Since discourse phenomena are often spontaneous and could be regarded as quantifiable random variables, data analytics appears to be a plausible approach at first glance. The following points are routinely raised in any programmatic argument for applying data analytics to discourse analysis.

*   Objectivity: data analytics use reproducible algorithms and quantitative methods to minimize subjective interpretation and ‘cherry-picking’ data to support preconceived conclusions ([Baker & Levon, 2015](#c1.xhtml_re_TNFUK-C001_CIT00007); [Breeze, 2011](#c1.xhtml_re_TNFUK-C001_CIT00014)).
*   Scalability: data analytics handles large amounts of data with minimal cost, helping us uncover otherwise hidden patterns in discourse ([Tay, 2017a](#c1.xhtml_re_TNFUK-C001_CIT00055)).
*   Data richness: data analytics taps on the exponentially growing gold mine of digital data like social media and online forums ([Han et al., 2000](#c1.xhtml_re_TNFUK-C001_CIT00026)), providing a rich and representative picture of contemporary discourse.
*   Novelty: data analytics introduces a suite of underexplored techniques for studying discourse across dimensions of key theoretical interest like time, space, and human networks ([Stieglitz & Dang-Xuan, 2013](#c1.xhtml_re_TNFUK-C001_CIT00051); [Tay, 2019](#c1.xhtml_re_TNFUK-C001_CIT00057)).
*   Flexibility: data analytic tools, as alluded to above, are not a set of invariant ‘tests’ and procedures, and they can be customized to specific discourse analytic questions and objectives in context ([Tay & Pan, 2022](#c1.xhtml_re_TNFUK-C001_CIT00062)).
*   Interdisciplinarity: data analytics is receptive towards interdisciplinary ideas and assumptions, enabling more comprehensive insights into discourse, on the one hand, and richer educational experiences for students, on the other ([Asamoah et al., 2015](#c1.xhtml_re_TNFUK-C001_CIT00004)).

Nevertheless, discourse analysts have not always welcomed data analytics with open arms. This seems to be true for descriptive and critical approaches alike ([Gee, 2011](#c1.xhtml_re_TNFUK-C001_CIT00024); [Tannen et al., 2015](#c1.xhtml_re_TNFUK-C001_CIT00052)), which focus, respectively, on the content/structure/function(s) of language in use and broader social forces that influence linguistic and other communicative practices. A basic tenet shared by these approaches is that discourse analysis focuses on how language is *actually* used, and its effects and implications, rather than predict or prescribe how it *should* be used. This implies that two of our four data analytic subtypes – predictive and prescriptive analytics – are fundamentally misdirected. There is also the familiar and serious argument that statistical analysis reduces complex humanistic phenomena to ‘meaningless’ numbers or that statistical analysis is itself built upon subjective value judgments ([Taylor, 2013](#c1.xhtml_re_TNFUK-C001_CIT00063)).

Instead of rehearsing the above debates, let us consider two more specific arguments for harnessing data analytics for discourse analysis. The first is that many discourse analytic constructs and objectives, which are often elaborated in broad but somewhat vague terms, have underexplored data analytic dimensions that should be explored in the spirit of critical inquiry ([Tay, 2019](#c1.xhtml_re_TNFUK-C001_CIT00057)). Doing so neither problematizes these constructs/objectives nor demands a fundamental change in how discourse analysis is done. Instead, it aligns with values like complementarity and multi-disciplinarity that discourse analysts often promote. A good example is the ‘discourse-historical approach’ that is situated within critical discourse studies ([Reisigl & Wodak, 2001](#c1.xhtml_re_TNFUK-C001_CIT00045)). Reisigl ([2017](#c1.xhtml_re_TNFUK-C001_CIT00044), p. 53) emphasizes the historical context of discursive practices as a key feature of this approach, and he outlines several ways for analysts to connect discourse with history. One of these states that

> A diachronic series or sequence of thematically or/and functionally connected discourse fragments or utterances is taken as a starting point, and their historical interrelationships are reconstructed within a specified period. This way, specific discourse elements can be related to each within a particular period of the past, e.g., a period of some months, years, decades, etc.
> 
> ([Reisigl, 2017](#c1.xhtml_re_TNFUK-C001_CIT00044), p. 53)

On a broad conceptual level, it certainly makes sense to assume that consecutive observations of physical/social phenomena are related to one another over a specified time period. Past events are often one of the best predictors of present happenings and, by extension, forecasters of the future. This logic is foundational to predictive analytic techniques like time series analysis, which offer explicit and replicable methods to model the present as a function of past observations. Notwithstanding what discourse-historical analysts actually do to establish links between specific discourse elements over time, it is worthwhile to explore the extent to which predictive analytic techniques can support this task. This has been demonstrated in a series of recent work in different contexts like the use of metaphors across psychotherapy sessions ([Tay, 2017b](#c1.xhtml_re_TNFUK-C001_CIT00056)), COVID-19 press conferences ([Tay, 2021b](#c1.xhtml_re_TNFUK-C001_CIT00060)), newspaper protest editorials ([Tay, 2021a](#c1.xhtml_re_TNFUK-C001_CIT00059)), and the discursive construction of expertise on YouTube ([Tay, 2021c](#c1.xhtml_re_TNFUK-C001_CIT00061)). [Figure 1.1](#c1.xhtml_f1.1) illustrates the YouTube study where the language of 109 consecutive makeup tutorial videos spanning nine years from the popular NikkieTutorials channel were analyzed for the gradual construction of an ‘amateur expert’ identity ([Abidin, 2018](#c1.xhtml_re_TNFUK-C001_CIT00001); [Bhatia, 2018](#c1.xhtml_re_TNFUK-C001_CIT00010)). It exemplifies Reisigl’s ([2017](#c1.xhtml_re_TNFUK-C001_CIT00044)) call to analyze a ‘diachronic series … of thematically or/and functionally connected … utterances’ in servicing or otherwise underpinning identity as a discourse analytic construct. Using the text analysis programme LIWC (Linguistic Inquiry and Word Count) ([Boyd et al., 2022](#c1.xhtml_re_TNFUK-C001_CIT00012); [Pennebaker et al., 2015](#c1.xhtml_re_TNFUK-C001_CIT00038)), each video was scored on the extent to which the language reflects ‘analytical thinking’, i.e., formal, logical, and hierarchical versus informal, here-and-now, and narrative thinking.

![Two superimposed time plots showing observed and predicted analytical thinking scores of YouTube videos across time](OEBPS/images/fig1.1.jpg)

[*Figure 1.1*](#c1.xhtml_re_f1.1) Applying time series analytics to the construction of expertise on YouTube

The blue line tracks the measured analytical thinking values across all 109 sessions that comprise NikkieTutorials up to that point. The erratic pattern motivates the application of time series analytic techniques to account for how the linguistic display of analyticity has evolved over nine years, supporting what would otherwise be a difficult task for qualitative methods alone. The orange line depicts the resulting time series model known as an AR(1) model, i.e., first-order autoregressive model, which is best able to predict the actual values with minimal error. If deemed appropriate by the objectives at hand, this model could be further used to forecast analytical thinking scores in future hypothetical videos. The dotted line at the end depicts these forecasted values three videos ahead. The model offers the critical insight that analytical language levels exhibit a ‘short-term momentum’ with frequent video-to-video increases or decreases followed by a sudden movement towards the opposite direction. This, in turn, provides an entry point for qualitative analysis of the transcripts to discover if the sustained intermittent switch from formal/logical/hierarchical to simpler language is a strategy of identity construction. We will return to time series analysis later in the book.

## The case of psychotherapy talk

The second argument for data analytics is that the specific features of different data analytic techniques are often well suited to address correspondingly specific issues in an area of discourse research and/or practice. With some critical thinking and interpretation, many of the planned and unplanned analytical processes involved can also lead to potential hypotheses for further pursuit. These points are related to the aforementioned role of domain knowledge ([Conway, 2010](#c1.xhtml_re_TNFUK-C001_CIT00019)) as a key trait of contemporary data analytics. We could say that specialized domain knowledge helps to motivate as well as constrain choices made on the application of particular data analytic techniques. It is the main objective of this book to demonstrate this argument using psychotherapy talk as a case study context. Nevertheless, it should already be made clear that the analytical scenarios and issues to be discussed also exist in varying forms in other comparable discourse contexts, including but not limited to media, politics, and education. This provides an opportunity for readers working in these areas to think about how to apply the techniques for their own purposes. While the concluding chapter will touch upon some aspects of this cross-fertilization, readers are encouraged to make relevant connections for themselves as they make their way through this book.

Psychotherapy, nicknamed the ‘talking cure’, is defined as

> the informed and intentional application of clinical methods and interpersonal stances derived from established psychological principles for the purpose of assisting people to modify their behaviors, cognitions, emotions, and/or other personal characteristics in directions that the participants deem desirable.
> 
> ([Norcross, 1990](#c1.xhtml_re_TNFUK-C001_CIT00036), pp. 218–220)

Although psychotherapy is a mental health-care practice built foremost upon psychological principles, its verbal interactive nature has attracted the attention of discourse analysts and sociolinguists, who see it as a prime example of language being constitutive of social reality. Therapists have likewise affirmed the potential clinical relevance of discourse analytic research. [Spong (2010)](#c1.xhtml_re_TNFUK-C001_CIT00049), for instance, outlines five ways it can benefit therapy practice ranging from a deeper understanding of client issues and therapy models to critical reflection on how these are shaped by broader social structures. Pioneering discourse analytic work includes Pittenger et al.’s ([1960](#c1.xhtml_re_TNFUK-C001_CIT00041)) fine-grained linguistic analysis of the initial moments of therapist-client interaction, Labov and Fanshel’s ([1977](#c1.xhtml_re_TNFUK-C001_CIT00030)) seminal work on speech acts in therapy talk, and Scheflen’s ([1973](#c1.xhtml_re_TNFUK-C001_CIT00047)) account of bodily movement as a communicative resource. The two broad types of discourse analysis outlined earlier – descriptive and critical – are both well attested in the psychotherapy context. The most influential descriptive approach to psychotherapy talk has arguably been conversation analysis ([Peräkylä et al., 2011](#c1.xhtml_re_TNFUK-C001_CIT00040)). Its core idea is that therapy does not proceed in a top-down manner guided solely by psychological principles but as a sequentially unfolding ‘bottom-up’ process. Key therapeutic and therapeutically oriented activities like interpretations ([Antaki et al., 2005](#c1.xhtml_re_TNFUK-C001_CIT00002)) and relationship-building ([Ferrara, 1994](#c1.xhtml_re_TNFUK-C001_CIT00023)) are mutually constructed through organized speech sequences as therapists and clients “each take up portions of the other’s speech to interweave with their own” ([Ferrara, 1994](#c1.xhtml_re_TNFUK-C001_CIT00023), p. 5). Shifting emphasis from structure to form, a wealth of other descriptive studies cover various linguistic features, including pronouns ([Van Staden & Fulford, 2004](#c1.xhtml_re_TNFUK-C001_CIT00064); [Zimmerman et al., 2016](#c1.xhtml_re_TNFUK-C001_CIT00066)), questions ([Reeves et al., 2004](#c1.xhtml_re_TNFUK-C001_CIT00043)), and metaphors ([McMullen, 2008](#c1.xhtml_re_TNFUK-C001_CIT00034); [Tay, 2013](#c1.xhtml_re_TNFUK-C001_CIT00054)), many of which attempt to connect language use to therapy processes and outcomes. There is also a substantial amount of critical analytic work that relates language in therapy to “broader social structures, meanings, and power relations” ([Spong, 2010](#c1.xhtml_re_TNFUK-C001_CIT00049), p. 69). Examples are multifaceted and include therapists’ reflections on how social power, inequalities, and values impact their attitudes and practices ([Spong & Hollanders, 2005](#c1.xhtml_re_TNFUK-C001_CIT00050)) or how attitudes towards the very notion of ‘psychological difficulties’ are culturally constructed ([Avdi & Georgaca, 2007](#c1.xhtml_re_TNFUK-C001_CIT00005)). Many such studies tend to have the overarching objective of advocating greater awareness and reflexivity in therapists, clients, and the general public through analyzing language.

The body of research described above firmly establishes psychotherapy as a genre, context, or speech event ([Ferrara, 1994](#c1.xhtml_re_TNFUK-C001_CIT00023)) that will continue to motivate questions of primarily discourse analytic interest. While intended for discourse analysts, this introductory-level book also approaches psychotherapy language from the perspective of an interested therapist convinced by the value of discourse analysis, but not necessarily aiming to advance its theory. Such a therapist may instead be keener on concrete solutions to practical issues that arise from research and practice. This book will show that many such solutions lie at the intersection of discourse and data analytics, and the latter can provide valuable insights without demanding a high level of technical expertise. Among the many real-life scenarios that underlie these issues, we will discuss four examples that span across the trajectory of data collection, measurement, analysis, and application through prediction and/or forecasting. Their practicality lies with the fact that they do not just define potential research objectives in their own right, but they are relevant to therapists’ self-evaluation and reflection on their individual linguistic practices. We will see that all four examples focus on the psychotherapy session – as opposed to, say, isolated turn sequences or extracts – as the basic unit of analysis. One obvious rationale for doing so is that the session is likely to be more concrete, relatable, or recallable since the course of treatment is usually organized on a sessional basis. Consequently, most research on psychotherapy processes and outcomes pivot around in-session (or more recently, intersession) events and experiences ([Hartmann et al., 2011](#c1.xhtml_re_TNFUK-C001_CIT00027); [Orlinsky et al., 2004](#c1.xhtml_re_TNFUK-C001_CIT00037)). Our four examples will each comprise the subject matter from [Chapters 2](#c2.xhtml_c2) to [5](#c4.xhtml_c4).

The first issue to be discussed in [Chapter 2](#c2.xhtml_c2) is a basic yet underexplored problem that is often encountered at the very beginning of the research trajectory in psychotherapy as well as other contexts. That is the problem of missing or incomplete data due to technical failure, lack of consent, and other reasons. As mentioned above, psychotherapy is usually conducted on a sessional basis with substantial variation in the number of sessions across individuals, therapy approaches, and so on. A study of utilization for major depressive disorder in the United States found that the average number of sessions per client was 8.5 (*SD* = 10.0) in 1993 and 9.4 (*SD* = 10.6) in 2003 ([Connolly Gibbons et al., 2011](#c1.xhtml_re_TNFUK-C001_CIT00018)), and it is easy to find cases with at least 20 sessions in online transcript databases. Psychotherapy talk is often recorded, transcribed, and presented on a sessional basis, but it is common for some (parts of) sessions to be omitted because of recording difficulties or clients requesting so. One could imagine similar problems in other professional discourse contexts like the classroom, boardroom, or courtroom. While missing data are not too problematic for those who use transcripts for training or illustrative purposes, they might be for research purposes, especially if the missing sessions create multiple gaps in the treatment span. [Chapter 2](#c2.xhtml_c2) will discuss how basic simulation techniques – in particular, Monte Carlo simulations – can partly address the problem by making use of the statistical properties of available data to simulate what hypothetical missing data would have turned out by the laws of chance. There are, of course, multiple ways to depict the statistical properties of transcript data. A common computational linguistic approach is the document-term matrix, which represents each transcript in terms of the frequencies of words appearing across all transcripts. We will instead use the aforementioned LIWC (Linguistic Inquiry and Word Count) ([Boyd et al., 2022](#c1.xhtml_re_TNFUK-C001_CIT00012); [Pennebaker et al., 2015](#c1.xhtml_re_TNFUK-C001_CIT00038)), which focuses not so much on content words and their frequencies but on how the combination of content and function words reflect various socio-psychological stances. The differences between these approaches will be explained in more detail below.

Beyond data collection, the overarching endeavor of psychotherapy discourse research is to discover how aspects of therapist-client language reflect therapeutic processes and/or outcomes. [Chapter 3](#c3.xhtml_c3) illustrates the application of data analytics to measure the extent of therapist-client ‘linguistic synchrony’, as both a research construct and a useful self-reflective measure for individual therapists. Linguistic synchrony is a component of the broader notion of ‘interpersonal synchrony’ between therapists and clients. This is defined as the “alignment of neural, perceptual, affective, physiological, and behavioural responses during social interaction” ([Semin & Cacioppo, 2008](#c1.xhtml_re_TNFUK-C001_CIT00048)), and it is generally thought to be ideal in interpersonal relationships. Linguistic (a)synchrony is thus the extent to which the linguistic choices by a therapist and their client (mis)align across the treatment span. Simple examples of alignment readily observable on the surface include lexical repetitions and other efforts at cohesion/coherence ([Ferrara, 1991](#c1.xhtml_re_TNFUK-C001_CIT00022), [1994](#c1.xhtml_re_TNFUK-C001_CIT00023)). In the example below, the client describes his experience of a recent earthquake and emphasizes that he had ‘no control’ unlike when ‘in a car and someone’s doing something silly’. The therapist proceeds to ask for elaboration by aligning with the client’s description using the word ‘control’, thereby affirming its relevance and aptness.

*C:* Like if you’re in a, a car and someone’s doing something silly you have the ability to stop it and get out.

*T:* Mm hmm.

*C:* Whereas this was *no control*, *no control.*

*T:* Yeah, yeah. And what kind of emotional impact did that have on you straight away? I mean you were *out of control*; you couldn’t *control* it.

Linguistic synchrony can also be measured in ways that go beyond the use of similar words. LIWC is likewise useful for this purpose – each transcript can be assigned scores based on displayed socio-psychological stances like *analyticity*, *authenticity*, *clout*, and *emotional tone*, and (a)synchrony can then be defined in terms of (dis)similarity between scores*.* We will examine how the data analytic technique of cluster analysis – focusing specifically on the *k*-means clustering algorithm – can be used on LIWC scores to discover natural groupings in therapist and client language, leading to a concrete and replicable synchrony measure per dyad. Just as the case with Monte Carlo simulations, discourse researchers can apply a similar grouping logic to investigate linguistic (a)synchrony in other contexts with sessional dialogic interaction. Following this, [Chapter 4](#c4.xhtml_c4) will further introduce related grouping or classification techniques to investigate psychotherapy discourse. While *k*-means clustering can be used to discover emergent groups among transcripts based on linguistic similarity, [Chapter 4](#c4.xhtml_c4) discusses when and how to work with groups that pre-exist independent of language use. An obvious example is the therapy type such as cognitive-behavioral therapy or psychoanalysis that underpins the talk, which is pre-determined by the theoretical orientation and training of therapists. The *k*-nearest neighbors (*k*-NN) classification algorithm will be introduced as a basic yet flexible approach to test the extent to which LIWC scores, and, hence, language use, can reliably predict the therapy type at hand. Likewise, this could be applied to examine if language use discriminates other therapeutically relevant categories (e.g., good versus poor outcomes) as well as categories of interest in other discourse contexts.

Psychotherapy sessions are often scheduled weekly. As treatment progresses along this fairly short interval, it is sensible to assume that attitudes and behaviors (including language) from past sessions have some lingering influence on present and future sessions. We can find support for this interdependence assumption by observing how a session’s opening sequences often tend to refer to the previous session(s), akin to how a teacher starts a lesson by reviewing the previous one. The initial exchange below is illustrative.

*T:* So, um what I’d like to do today is start off by *reviewing what we did in our last* *session*. Kind of seeing if you’ve had any further thoughts about that questions, concerns come up. And then make a start on the attention training task which we *briefly* *talked about last session*.

*C:* Ok.

*T:* Yeah. How did you find our *last session*, did anything come up?

*C:* I found it most objective.

*T:* Ok.

A precise description or model of the nature of this influence could then help therapists develop potentially useful prognoses of their clients. [Chapter 5](#c5.xhtml_c5) explores the intriguing possibility of using this sessional interdependence assumption to model and forecast language usage trends, as measured by LIWC scores, across the treatment span. The application of time series analysis to YouTube videos for a comparable analytical purpose was briefly discussed above ([Figure 1.1](#c1.xhtml_f1.1)). We will likewise fit similar time series models, formally known as ARIMA (Autoregressive Integrated Moving Average) models ([Box et al., 2015](#c1.xhtml_re_TNFUK-C001_CIT00011)), to consecutive psychotherapy sessions. This will enable us to discover any regularities in socio-psychological stances across time that are very likely to be invisible with qualitative analytical methods alone. Such regularities, in turn, point towards tendencies, strategies, or other emergent dynamics of therapist-client communication, and they can be harnessed for the intriguing task of forecasting future tendencies of language use.

## Outline of the book

This book is an introductory-level demonstration of data analytics for discourse analysis, focusing on the case of psychotherapy. We will demonstrate how the featured techniques can be applied to (1) simulate and thus compensate for incomplete or missing transcripts, (2) measure therapist-client synchrony based on grouping (dis)similar transcripts, (3) evaluate the predictability of therapy types from language use, and (4) model and forecast language use across treatment sessions. The primary source of psychotherapy talk data used to demonstrate the techniques is the Counselling and Psychotherapy Transcripts Series published by Alexander Street Press, an online database with a growing collection of more than 4,000 session transcripts at the time of writing. The database adheres to the American Psychological Association’s Ethics Guidelines on privacy, client rights, and related issues, and it is widely used in education and research.

We mentioned above that these data analytic applications best serve the needs of those interested in discourse analysis but who are not necessarily looking to advance discourse analytic theory. The general nature of our featured techniques further clarifies this point. They are *theory-neutral* in that one does not need to be fixated upon specific discourse theoretical constructs or measures in order to use them, and they are *exploratory* in the sense that, unlike typical statistical techniques like regression, one is not required to specify discourse-related predictors to investigate the outcomes. We will, for example, see that cluster analysis does not require any input beyond the LIWC scores, and ARIMA time series analysis uses only past data to model present and future data. With appropriate consideration of specialized domain knowledge, these techniques can also be applied to address questions in discourse contexts other than psychotherapy, as will be discussed in the concluding chapter.

For each technique, the important task of model validation will also be demonstrated in detail. This is the necessary step of confirming that the outputs of statistical model(s) are accurate enough to represent the real-world data generating process(es) – in our case, therapist-client language. Many readers may be familiar with the concept of *model fit* and relevant standard measures like *R²* that generally aim to evaluate how well a model fits, or predicts, the existing sample data. Model validation, on the other hand, is also concerned with how well the model predicts *out-of-sample* data, which would be a better test of its real-world applicability. Model validation is often described as a context-dependent process ([Mayer & Butler, 1993](#c1.xhtml_re_TNFUK-C001_CIT00033)), and this bears two important implications for us. First, and more generally, we should not assume that these techniques will be useful for analyzing psychotherapy talk just because they are common in other domains like finance and engineering. Second, as this book will show, each technique and its context of application may require specific validation procedures appropriate to the case at hand. The following validation procedures ([Good & Hardin, 2012](#c1.xhtml_re_TNFUK-C001_CIT00025)) will be demonstrated throughout the book: (1) resampling and refitting the model multiple times on different parts of the dataset, (2) splitting the data sample into training and testing datasets, and (3) comparing outcomes of alternative methods and/or using external sources of information. We will also highlight cases where model validation serves not only as quality control but also as an interesting avenue for stimulating further research hypotheses.

To maximize consistency of presentation and argumentation, [Chapters 2](#c2.xhtml_c2) to [4](#c4.xhtml_c4) as described above will be structured with the following common elements

*   a streamlined conceptual walk through of the technique at hand
*   an example case study application including model validation
*   annotated Python code for readers to try the techniques on their own data.

The Python code used to implement examples in the conceptual walkthroughs and case studies will be presented as they are discussed, for readers to try them out as they go along.

The various code snippets throughout will be presented again at the end of each chapter to provide a bird’s-eye view of the logical flow of the techniques and their components. All code and data files are also available upon request and stored on my GitHub site ([https://github.com/dennistay1981](https://github.com)). Readers interested in discourse contexts other than psychotherapy would hopefully find this presentation structure helpful for adapting the code for their own data and purposes. The concluding [Chapter 6](#c6.xhtml_c6) will provide a synthesized summary of the discussions throughout the book and suggest ways to explore data analytics beyond its introductory scope.

## Quantifying language and implementing data analytics

The case study applications featuring the techniques will all follow two broad methodological steps. The first step is to quantify the language of the transcripts or, in simple terms, to ‘convert words into numbers’ using some measure or quantification scheme to prepare for further quantitative data analytics. The present choice of LIWC, among many other ways to do so, will be explained below. In a nutshell, the main rationale is that it allows users a relatively simple option to focus on socio-psychological stances rather than semantic contents underlying word choices. Following quantification, the second broad step is the actual implementation of the techniques. There are again many options for this, ranging from paid statistical software like SPSS to open-source programming languages, and the present choice of the open-source Python programming language will likewise be explained.

## Quantification of language: Word embedding

The numerical representation of different aspects of texts to facilitate subsequent quantitative analysis is a basic task in fields like corpus linguistics and natural language processing (NLP). The most basic form of numerical representation is the frequency of different linguistic forms and structures, which can then be compared within and across text types. Corpus linguists, for example, annotate their corpora with various types of metadata like parts of speech, word stems, lemmas, and other grammatical and semantic information, and they use frequency-based statistical measures like keyness and mutual information to characterize the linguistic properties of texts ([Brezina, 2018](#c1.xhtml_re_TNFUK-C001_CIT00015)). Many of these numerical representations aim to directly provide information about the substantive contents or themes of texts. For instance, significant differences in parts-of-speech distribution can reflect differing emphases on entities versus processes, while keyness analyses reveal how and why particular (content) words are over or underused in a corpus. Many readers should already be familiar with these corpus linguistic concepts.

Somewhat related but perhaps less familiar to discourse researchers is the fundamental computational linguistic process of word embedding. This refers to various techniques to map language-in-context to numerical vectors that represent their semantic and syntactic properties, to facilitate subsequent tasks like language modeling, part-of-speech tagging, named entity recognition, sentiment analysis, machine translation, and so on. These increasingly sophisticated techniques underpin state-of-the-art large language models like Google’s Word2Vec, BERT and, more famously, OpenAI’s GPT ([Wei et al., 2023](#c1.xhtml_re_TNFUK-C001_CIT00065)). Let us however illustrate the most basic vectorization techniques based on word frequencies rather than semantic and syntactic relationships. Consider a simple example in [Table 1.1](#c1.xhtml_t1.1). There are three short sentences R1–R3 forming a mini corpus of movie reviews, and the columns show the number of times each unique word appears in each sentence.

[*Table 1.1*](#c1.xhtml_re_t1.1) A simple document-term matrix for three short reviews

|   | very | scary | but | cliché | not | just | alright | good |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1: “very scary, but cliché” | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| R2: “not scary, just alright” | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| R3: “very scary, but very good” | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |

[Table 1.1](#c1.xhtml_t1.1) is known as a *document-term matrix* where each review is a document and each word a term. The rows spell out the vectors for the corresponding reviews. R1 in vectorized form is therefore [1 1 1 1 0 0 0 0], R2 is [0 1 0 0 1 1 1 0], and R3 is [2 1 1 0 0 0 0 1]. Geometrically speaking, the eight unique words each represents a spatial dimension or axis, each document is a vector occupying this eight-dimensional space, and the frequencies of the terms determine the vector length. The more a certain term appears in a document, the longer the vector will be in the corresponding dimension. As this simple approach merely counts the raw frequencies of terms and, if desired, contiguous term sequences (i.e., *n-grams*), it may be less useful for making more nuanced comparisons within the corpus. For instance, a term that occurs frequently in a document may not actually be that important or *informative* to that document, if the same term also occurs in many other documents in the corpus. Grammatical words like articles and prepositions are good examples. A more refined way to compute the document-term matrix would then be to scale the frequency of each term by considering how often the term occurs among all other documents. This scaled frequency is known as the *term frequency-inverse document frequency (tf-idf)*. A simple version of the formula is

| <mrow><mi>t</mi> <mi>f</mi> <mo>−</mo> <mi>i</mi> <mi>d</mi> <mi>f</mi> <mfenced><mrow><mi>t</mi> <mo>,</mo> <mi>d</mi></mrow></mfenced> <mo>=</mo> <mi>t</mi> <mi>f</mi> <mfenced><mrow><mi>t</mi> <mo>,</mo> <mi>d</mi></mrow></mfenced> <mo>*</mo> <mi>log</mi> <mfenced><mrow><mfrac><mi>N</mi> <mrow><mi>d</mi> <mi>f</mi> <mo>+</mo> <mn>1</mn></mrow></mfrac></mrow></mfenced></mrow> |  |

where tf-idf(t,d) is the tf-idf score of term *t* in document *d*, tf(t,d) is the (basic) term frequency of term *t* in document *d* as described above, *N* is the total number of documents in the corpus, and *df* is the number of documents in which term *t* appears at least once. The higher *df* is, the closer the fraction inside the logarithm is to 1, and the closer the logarithmic function is to 0 (since log 1=0), and vice versa. In this way, we have a more precise evaluation of the relative informational value of terms and, hence, a better way to distinguish documents in a corpus.

Regardless of whether raw frequencies or tf-idf scores are used to vectorize our corpus, we still end up with our eight-dimensional matrix. This number is already impossible to visualize, not to mention real-world texts with hundreds if not thousands of unique words/dimensions. A typical preparatory step when dealing with real-world texts is to first reduce the thousands of dimensions into a far more manageable number, usually just two, using a statistical technique called *principal components analysis* (PCA). We will encounter PCA again later, but, for now, we can understand it as transforming the thousands of axes into a new coordinate system while preserving as much information from the original data as possible. Python is an excellent choice for implementing the above tasks like word embedding, PCA, and NLP in general. Its *scikit-learn* library, which we will use many times in this book, has the *CountVectorizer* and *TfidfVectorizer* tools to perform basic and tfidf-vectorization, and it can also perform various forms of PCA. [Sarkar (2016)](#c1.xhtml_re_TNFUK-C001_CIT00046) is a recommended resource with many examples and annotated code for performing such analyses. An alternative simple way to compute tf-idf scores and reduce them to two dimensions in just a few lines of code is to use the *texthero* package ([https://texthero.org/](https://texthero.org)). The code below, for example, will pre-process a corpus with standard text cleaning procedures like removing grammatical ‘stopwords’ and punctuation, calculate tf-idf scores for each unique word, and reduce the scores to just two dimensions with PCA. This way of presenting annotated Python will be used throughout the book.

*   #*pre-process data*
*   data[‘text’] = hero.clean(data[‘text’])
*   #*calculate tf-idf scores*
*   data[‘tfidf’]=(hero.tfidf(data[‘text’])
*   #*perform PCA on scores*
*   data[‘pca’] = hero.pca(data[‘tfidf’])

[Table 1.2](#c1.xhtml_t1.2) shows the hypothetical outcome of the above process for a corpus of ten documents. Each document is now a vector with just two entries corresponding to the reduced tf-idf scores.

[*Table 1.2*](#c1.xhtml_re_t1.2) Reduced tf-idf scores for ten documents

| Documents | Dimension 1 | Dimension 2 |
| --- | --- | --- |
| A | –0.37685 | –0.0089 |
| B | –0.34303 | –0.05053 |
| C | –0.42005 | 0.037291 |
| D | –0.34016 | 0.044264 |
| E | –0.332 | –0.17402 |
| F | 0.1164 | 0.428016 |
| G | –0.35413 | 0.027041 |
| H | 0.1874 | 0.2571 |
| I | –0.38525 | 0.02156 |
| J | –0.20533 | –0.10186 |

With only two dimensions, we can then represent the information in more visually intuitive ways. [Figure 1.2](#c1.xhtml_f1.2) shows the vectors representing our hypothetical documents F [0.1164 0.428016] and H [0.1874 0.2571] in a two-dimensional space

![Two vectors in two-dimensional space to illustrate document similarity](OEBPS/images/fig1.2.jpg)

[*Figure 1.2*](#c1.xhtml_re_f1.2) Documents in a two-dimensional space

We can then quantify, among other things, (di)similarity between documents by calculating distances and angles between their representing vectors. Documents with words having more similar tf-idf scores will have smaller distances and/or angles between their vectors. A common basic measure that can be conveniently computed with free online calculators is the *cosine distance*. This is just the cosine of the angle θ between vectors A and B, or their *dot product* divided by the product of their lengths. Formally,

| <mrow><mtext>Cosine distance</mtext> <mo>=</mo> <mi>cos</mi> <mi>θ</mi> <mo>=</mo> <mfrac><mrow><mi>A</mi> <mo>⋅</mo> <mtext>B</mtext></mrow> <mrow><mfenced close="&#124;" open="&#124;"><mrow><mfenced close="&#124;" open="&#124;"><mtext>A</mtext></mfenced></mrow></mfenced>   <mfenced close="&#124;" open="&#124;"><mrow><mfenced close="&#124;" open="&#124;"><mtext>B</mtext></mfenced></mrow></mfenced></mrow></mfrac></mrow> |  |

The cosine distance always has an absolute value between 0 and 1\. The higher the value, the more similar the documents. The distance between documents F and H in [Figure 1.2](#c1.xhtml_f1.2), for example, has a high value of 0.934\. If we go back to our one-sentence reviews in [Table 1.1](#c1.xhtml_t1.1), the value between R1 and R2 is 0.25, between R1 and R3 is 0.756, and between R2 and R3 is 0.189\. Such measures could then be used for different analytical purposes like text classification or predictors of characteristics like sentiment or genre ([Beysolow II, 2018](#c1.xhtml_re_TNFUK-C001_CIT00009); [Sarkar, 2016](#c1.xhtml_re_TNFUK-C001_CIT00046)).

## Quantification of language: LIWC scores

The approaches described above are all plausible ways to quantify our psychotherapy transcripts or other kinds of discourse data for further data analytics. Each therapy session transcript could, for instance, be treated as a document and vectorized with tf-idf scores. The present book, however, opts for a slightly different alternative given the large volume of literature that already exists on these approaches. Instead of directly quantifying session transcripts based on word frequencies, we make use of the LIWC text analytic program to measure the extent to which the language in each transcript reflects different socio-psychological stances adapted by therapists and clients in their interaction. Using an extensive built-in dictionary, LIWC computes two broad classes of variable scores for a given input text: ‘linguistic dimensions’ and ‘summary variables’. Linguistic dimension scores are likewise ‘direct’ measures in that they are just normalized frequencies of approximately 90 different linguistic categories that appear in the input text. These categories include grammatical (e.g., pronouns, articles, prepositions, conjunctions, parts of speech, quantifiers) and socio-psychological semantic domains (e.g., affective, cognitive, perceptual, psychological). This is broadly similar to automatic semantic annotation schemes used by corpus linguists like the UCREL Semantic Analysis System ([Archer et al., 2002](#c1.xhtml_re_TNFUK-C001_CIT00003)). Summary variables, on the other hand, are the ‘indirect’ measures of primary interest in this book. The latest versions of LIWC (LIWC-22 and LIWC2015) feature four summary variables, scored from 0 to 100 in an input text. Each summary variable can be understood as a socio-psychological construct defined by some combination of content and function word categories. They are *analytical thinking*, *clout*, *authenticity*, and *emotional tone*. As part of LIWC’s psychometric validation ([Boyd et al., 2022](#c1.xhtml_re_TNFUK-C001_CIT00012); [Pennebaker et al., 2015](#c1.xhtml_re_TNFUK-C001_CIT00038)), the word categories that define the variables have been shown to reliably co-occur and differentiate input texts along their implied traits. [Table 1.3](#c1.xhtml_t1.3) lists the summary variables, their defining word categories, and relevant validating studies. The plus/minus signs indicate that the category concerned occurs more/less frequently in a text that would score higher in the respective summary variable.

[*Table 1.3*](#c1.xhtml_re_t1.3) Summary variables and defining lexical categories

| Summary variable | Word categories |
| --- | --- |
| Analytical thinking | +articles, prepositions−pronouns, auxiliary verbs, conjunctions, adverbs, negations ([Pennebaker et al., 2014](#c1.xhtml_re_TNFUK-C001_CIT00039)) |
| Clout | +1st person plural pronouns, 2nd person pronouns−tentative words (e.g., *maybe*, *perhaps*) ([Kacewicz et al., 2013](#c1.xhtml_re_TNFUK-C001_CIT00029)) |
| Authenticity | +1st person singular pronouns, 3rd person pronouns, exclusive words (e.g., *but*, *except*, *without*)−negative emotion words (e.g., *hurt*, *ugly*, *nasty*), motion verbs (e.g., *walk*, *move*, *go*) ([Newman et al., 2003](#c1.xhtml_re_TNFUK-C001_CIT00035)) |
| Emotional tone | +positive emotion words (e.g., *love*, *nice*, *sweet*)−negative emotion words (e.g., *hurt*, *ugly*, *nasty*) ([Cohn et al., 2004](#c1.xhtml_re_TNFUK-C001_CIT00017)) |

A high analytical thinking score suggests formal, logical, and hierarchical thinking versus informal, personal, here-and-now, and narrative thinking. This was partly validated by

a study of American college admission essays. Essays with more articles and prepositions were more formal and precise in describing objects, events, goals, and plans, while those with more pronouns, auxiliary verbs, etc. were more likely to involve personal stories ([Pennebaker et al., 2014](#c1.xhtml_re_TNFUK-C001_CIT00039)). A high clout score suggests speaking/writing with high expertise and confidence versus a more tentative and humble style. This was partly validated by studies of decision-making tasks, chats, and personal correspondences. Higher status individuals used more we/our, you/your, and fewer tentative words, which was attributed to an association between relative status and attentional bias. Higher-ups are more other-focused and less unsure while lower individuals are more self-focused and tentative ([Kacewicz et al., 2013](#c1.xhtml_re_TNFUK-C001_CIT00029)). A high authenticity score suggests more honest, personal, and disclosing discourse versus more guarded and distanced discourse. This was partly validated by studies of elicited true versus false stories where the latter has fewer first- and third-person pronouns, exclusive words, and more negative emotion and motion verbs. The explanation was that liars tend to dissociate themselves with the lie, feel greater tension and guilt, and speak in less cognitively complex ways. These linguistic tendencies accurately distinguished truth-tellers versus liars in independent data more than 60% of the time ([Newman et al., 2003](#c1.xhtml_re_TNFUK-C001_CIT00035)). Lastly, a high emotional tone score suggests a more positive and upbeat style, a low score anxiety/sadness/hostility, while a neutral score around 50 suggests a lack of emotionality. This was partly validated by a study of online journals prior to and after the September 11 attacks where negative emotion words increased sharply following the attack and gradually returned to pre-attack baselines after some time ([Cohn et al., 2004](#c1.xhtml_re_TNFUK-C001_CIT00017)).

Considered holistically, the four summary variable scores could be seen as sketching a multivariate socio-psychological profile of an input text. This would be a transcript of a psychotherapy session in our case. Recent studies ([Boyd et al., 2020](#c1.xhtml_re_TNFUK-C001_CIT00013); [Huston et al., 2019](#c1.xhtml_re_TNFUK-C001_CIT00028); [Tay, 2020](#c1.xhtml_re_TNFUK-C001_CIT00058)) have argued for the usefulness of these summary variables for revealing how language is used in therapy and related genres like narratives. They reflect aspects like how stories are told, the stance of therapists when dispensing advice and of clients when receiving it, the negotiation of relationships, and linguistic displays of emotional states. For example, therapists could speak in a highly logical way (analytic thinking) but hedge their advice (clout) and use more positive words (emotional tone) to come across as more personal (authenticity) and optimistic. The scores can therefore help to distinguish various configurations of linguistic and interactional styles. Different from the semantic annotation tools and vectorization processes described above, it is also noteworthy that grammatical function words play a relatively important role in defining the summary variables. This follows from the argument that socio-psychological stances at both individual and cultural levels are more reliably indexed by function than content word choices ([Tausczik & Pennebaker, 2010](#c1.xhtml_re_TNFUK-C001_CIT00053)). One reason is that content words are, to a large extent, tied to (arbitrary) topics at hand. The argument may well apply to psychotherapy transcripts – it would be more useful to claim that two sessions are similar because the speakers show comparable levels of analytic thinking, clout, authenticity, and/or emotional tone rather than because they happen to be talking about the same topic. Notwithstanding these advantageous characteristics, it should be highlighted that the choice of quantification scheme is, in principle, independent from the subsequent data analytic process and should be made based on a holistic consideration of the setting and objectives at hand. Other than the vectorization techniques discussed above, other characteristics of session transcripts that could be incorporated into an analyst’s quantification scheme include demographic details as well expert or client ratings on the attainment of certain therapeutic processes/outcomes.

## Introduction to Python and basic operations

A programming language can be described as a closed set of vocabulary and grammatical rules for instructing a computer to perform tasks. Python is acknowledged by many sources as one of the most popular and fastest growing programming languages in the data science industry, and this is the main reason for choosing it to implement the techniques in this book. Reportedly named after the comedy series *Monty Python’s Flying Circus*, it was created by Dutch programmer Guido van Rossum, who once held the modest title of its ‘benevolent dictator for life’. Real-world contexts where Python is used include web and software development, AI and machine learning, finance, image processing, operating systems, statistical analysis, and many more.

Python is recognized as a high-level, general-purpose programming language. This means it resembles human language more than machine code, has multiple uses, and works across operating systems. We can contrast it with low-level languages like C where the vocabulary and grammar are unintuitive to humans but more directly ‘understood’ by computers, and domain-specific languages like SQL and MATLAB, which are designed to solve particular kinds of problems. Implementing data analytic techniques is just one of Python’s many uses. While it would do an excellent job for the present and other conceivable discourse analytic purposes, we should bear in mind that Python is by no means the only way to implement the techniques discussed in this book. Traditional commercial statistical software like SPSS and Stata are ready alternatives but neither customizable nor open source. Another highly popular programming language among linguists and academics in general is R ([Baayen, 2008](#c1.xhtml_re_TNFUK-C001_CIT00006); [Levshina, 2015](#c1.xhtml_re_TNFUK-C001_CIT00031)), and there is a lively debate on how it compares with Python. Regardless, both languages are popular because of their open-source nature, strong community advocacy and support, relative ease of use, and numerous learning resources available online.

Installation of Python is straightforward on modern operating systems. It is, in fact, preinstalled on Unix-based systems like MacOS and Linux and also on some Windows systems, especially if the administrative tools were programmed with it. However, most beginners should find it easier to run Python via a separately installed *integrated development environment* (IDE). IDEs provide a graphical user interface for basic operations like writing, running, debugging, loading, and saving code, somewhat analogous to popular software programs like Microsoft Word. A Python code file has the *.py* file extension, which is essentially in plain text format and can be opened in any text processor and run in an IDE. The file contains lines of Python code like the simple one-line example below, and by running the code we instruct the computer to execute the command – in our case, the output is simply the phrase ‘Hello, world!’. Output is typically displayed in a separate window in the IDE – be it text, numbers, or a figure. Figures, in particular, are extremely common and can be saved as picture files straight from IDEs.

*   print(‘Hello, world!’)

Because of the popularity of both Python and R, the recommended approach is to install Anaconda (anaconda.com), a data science platform that includes both languages. Anaconda, in turn, comes with a variety of user-friendly IDEs like Spyder, PyCharm, JupyterLab, DataSpell, and RStudio. The recommended Python IDE for most beginners is Spyder. After installation, there are three generic steps to any basic data analysis procedure that we will follow throughout this book. The Python code provided throughout will also be structured according to these steps. They are (1) importing libraries, (2) importing datafiles, and (3) performing the data analytic technique at hand.

Python libraries refer to pre-written collections of code, or modules, that are available for use once they are ‘imported’. Each library is typically designed to perform a key task or coherent group of tasks. Many libraries, including the ones used in this book, come with a standard Python installation, but more specialized ones may need to be installed by the user. We will be consistently using the following key libraries – pandas (for data management); matplotlib and seaborn (for data visualization); and numpy, scikit-learn, and statsmodels (for statistics and data analytics). Each of these libraries comes with official online user guides and documentation that can be found by searching its name. Importing libraries is a preparatory step often done at the start/top of any code file. As seen from the examples below, we simply type ‘import’ followed by the library name, and then optionally ‘as x’ where x is a conventional short form that can subsequently be used in the rest of the code.

*   import pandas as pd
*   import numpy as np
*   import seaborn as sns

The next step is to import files, usually Excel spreadsheets, that contain data for analysis. Each row of the spreadsheet usually represents a subject – be it a human subject, transcript, or some other unit of analysis – while each column represents a variable – scores, ratings, group labels, and so on. This presentation format is commonly known as *wide data* because many columns are used. As [Figure 1.3](#c1.xhtml_f1.3) shows, the alternative is known as *long* or *narrow* data where the same transcript occurs across many rows, and all the variables and scores are captured under a single column.

![Two examples of dataframes showing wide and long data organization respectively](OEBPS/images/fig1.3.jpg)

[*Figure 1.3*](#c1.xhtml_re_f1.3) Wide vs. long data

Just like in traditional statistical software like SPSS, both formats can be used and even converted to each other in Python. The more convenient format often depends on the situation and objectives at hand. The detailed differences between them are not of immediate present relevance, but interested readers can look them up with a simple search phrase like ‘wide vs. long data’. To import an Excel spreadsheet, we first import the pandas library and then use the following code with *read_csv* for .csv spreadsheets and *read_excel* for .xlsx ones. If the Spyder IDE is used, ensure that the directory path shown on the top right-hand corner correctly points to the file.

*   import pandas as pd
*   data=pd.read_csv(‘filename.csv’) OR data=pd.read_excel(‘filename.xlsx’)

This will import the spreadsheet and create a pandas *dataframe* named *data*, or any other given name. A dataframe is the most common structure for managing and analyzing data in Python, and it will be used throughout the book.

The final generic step after importing a dataset is to actually perform the analysis at hand.

This may include sub-steps like initial visualization of the data, performing the technique, and evaluating the outcomes of analyses, all of which will be laid out in sequence in the annotated code throughout. Readers are encouraged to spend time observing how the code logically unfolds throughout an extended analysis. Grasping how each code section relates and contributes to the overall objective is often just as important as mastering its exact syntax, which is the main reason for including the end-of-chapter code summaries.

Lastly, note that this book is best used in combination with different general resources available for learning Python. The specific data analytic techniques featured here are, after all, implemented based upon an extensive foundation of more basic operations, which can only be mastered with repeated practice in different contexts. Besides the official online documentation of the key libraries mentioned earlier, good online resources that offer a blend of free and subscription-only content include datacamp.com and towardsdatascience.com. The former provides video tutorials and other training materials for different programming languages and data analytic tools across a range of proficiency levels. The latter houses a vast collection of useful short articles and tutorials written by a dedicated community of data science practitioners in different fields.

## References

1.  [Abidin, C.](#c1.xhtml_TNFUK-C001_CIT00001) (2018). Internet celebrity: Understanding fame online. Emerald.
2.  [Antaki, C.](#c1.xhtml_TNFUK-C001_CIT00002), Barnes, R., & Leudar, I. (2005). Diagnostic formulations in psychotherapy. Discourse Studies, *7*(6), 627–647\. [https://doi.org/10.1177/1461445605055420](https://doi.org/10.1177/1461445605055420)
3.  [Archer, D.](#c1.xhtml_TNFUK-C001_CIT00003), Wilson, A., & Rayson, P. (2002). Introduction to the USAS category system. Introduction to the USAS category systemLancaster University [https://ucrel.lancs.ac.uk](https://ucrel.lancs.ac.uk) › usas › usas guide
4.  [Asamoah, D.](#c1.xhtml_TNFUK-C001_CIT00004), Doran, D., & Schiller, S. (2015). Teaching the foundations of data science: An interdisciplinary approach (arXiv:1512.04456). arXiv. [https://doi.org/10.48550/arXiv.1512.04456](https://doi.org/10.48550/arXiv.1512.04456)
5.  [Avdi, E.](#c1.xhtml_TNFUK-C001_CIT00005), & Georgaca, E. (2007). Discourse analysis and psychotherapy: A critical review. European Journal of Psychotherapy, Counselling and Health, *9*(2), 157–176.
6.  [Baayen, R. H.](#c1.xhtml_TNFUK-C001_CIT00006) (2008). Analyzing linguistic data: A practical introduction to statistics using R. Cambridge University Press. [https://doi.org/10.1558/sols.v2i3.471](https://doi.org/10.1558/sols.v2i3.471)
7.  [Baker, P.](#c1.xhtml_TNFUK-C001_CIT00007), & Levon, E. (2015). Picking the right cherries? A comparison of corpus-based and qualitative analyses of news articles about masculinity. Discourse and Communication, *9*(2), 221–236\. [https://doi.org/10.1177/1750481314568542](https://doi.org/10.1177/1750481314568542)
8.  [Bederson, B.](#c1.xhtml_TNFUK-C001_CIT00008), & Shneiderman, B. (Eds.). (2003). The craft of information visualization: Readings and reflections (1st ed.). Morgan Kaufmann. [https://www.elsevier.com/books/the-craft-of-information-visualization/bederson/978-1-55860-915-0](https://www.elsevier.com)
9.  [Beysolow II, T.](#c1.xhtml_TNFUK-C001_CIT00009) (2018). Applied natural language processing with python: Implementing machine learning and deep learning algorithms for natural language processing. Apress.
10.  [Bhatia, A.](#c1.xhtml_TNFUK-C001_CIT00010) (2018). Interdiscursive performance in digital professions: The case of YouTube tutorials. Journal of Pragmatics, *124*, 106–120\. [https://doi.org/10.1016/j.pragma.2017.11.001](https://doi.org/10.1016/j.pragma.2017.11.001)
11.  [Box, G. E. P.](#c1.xhtml_TNFUK-C001_CIT00011), Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). Time series analysis: Forecasting and control (5th ed.). Wiley.
12.  [Boyd, R. L.](#c1.xhtml_TNFUK-C001_CIT00012), Ashokkumar, A., Seraj, S., & Pennebaker, J. W. (2022). The development and psychometric properties of LIWC-22. University of Texas at Austin. [https://www.liwc.app](https://www.liwc.app)
13.  [Boyd, R. L.](#c1.xhtml_TNFUK-C001_CIT00013), Blackburn, K. G., & Pennebaker, J. W. (2020). The narrative arc: Revealing core narrative structures through text analysis. Science Advances, *6*(32), eaba2196.
14.  [Breeze, R.](#c1.xhtml_TNFUK-C001_CIT00014) (2011). Critical discourse analysis and its critics. Pragmatics, *21*(4), 493–525.
15.  [Brezina, V.](#c1.xhtml_TNFUK-C001_CIT00015) (2018). Statistics in corpus linguistics: A practical guide. Cambridge University Press. [https://doi.org/10.1017/9781316410899](https://doi.org/10.1017/9781316410899)
16.  [Chen, H.](#c1.xhtml_TNFUK-C001_CIT00016), Chiang, R. H. L., & Storey, V. C. (2012). Business intelligence and analytics: From big data to big impact. MIS Quarterly: Management Information Systems, *36*(4), 1165–1188.
17.  [Cohn, M. A.](#c1.xhtml_TNFUK-C001_CIT00017), Mehl, M. R., & Pennebaker, J. W. (2004). Linguistic markers of psychological change surrounding September 11, 2001. Psychological Science, *15*(10), 687–693.
18.  [Connolly Gibbons, M. B.](#c1.xhtml_TNFUK-C001_CIT00018), Rothbard, A., Farris, K. D., Wiltsey Stirman, S., Thompson, S. M., Scott, K., Heintz, L. E., Gallop, R., & Crits-Christoph, P. (2011). Changes in psychotherapy utilization among consumers of services for major depressive disorder in the community mental health system. Administration and Policy in Mental Health, *38*(6), 495–503\. [https://doi.org/10.1007/s10488-011-0336-1](https://doi.org/10.1007/s10488-011-0336-1)
19.  [Conway, D.](#c1.xhtml_TNFUK-C001_CIT00019) (2010). The data science Venn diagram. blog.revolutionanalytics.com
20.  [Earnest, A.](#c1.xhtml_TNFUK-C001_CIT00020), Chen, M. I., Ng, D., & Leo, Y. S. (2005). Using autoregressive integrated moving average (ARIMA) models to predict and monitor the number of beds occupied during a SARS outbreak in a tertiary hospital in Singapore. BMC Health Services Research, *5*, 1–8\. [https://doi.org/10.1186/1472-6963-5-36](https://doi.org/10.1186/1472-6963-5-36)
21.  [Evans, J.](#c1.xhtml_TNFUK-C001_CIT00021), & Lindner, C. (2012). Business analytics: The next frontier for decision sciences. Decision Line, *43*(2), 4–6.
22.  [Ferrara, K. W.](#c1.xhtml_TNFUK-C001_CIT00022) (1991). Accommodation in therapy. In H. Giles, J. Coupland, & N. Coupland (Eds.), Contexts of accommodation (pp. 187–222). Cambridge University Press and Maison des Sciences de l’Homme.
23.  [Ferrara, K. W.](#c1.xhtml_TNFUK-C001_CIT00023) (1994). Therapeutic ways with words. Oxford University Press.
24.  [Gee, J. P.](#c1.xhtml_TNFUK-C001_CIT00024) (2011). An introduction to discourse analysis: Theory and method (3rd ed.). Routledge.
25.  [Good, P.](#c1.xhtml_TNFUK-C001_CIT00025), & Hardin, J. (2012). Common errors in statistics (and how to avoid them) (1st ed.). John Wiley & Sons, Ltd. [https://doi.org/10.1002/9781118360125](https://doi.org/10.1002/9781118360125)
26.  [Han, J.](#c1.xhtml_TNFUK-C001_CIT00026), Kamber, M., & Pei, J. (2000). Data mining: Concepts and techniques (3rd ed.). Morgan Kaufmann.
27.  [Hartmann, A.](#c1.xhtml_TNFUK-C001_CIT00027), Orlinsky, D., & Zeeck, A. (2011). The structure of intersession experience in psychotherapy and its relation to the therapeutic alliance. Journal of Clinical Psychology, *67*(10), 1044–1063\. [https://doi.org/10.1002/jclp.20826](https://doi.org/10.1002/jclp.20826)
28.  [Huston, J.](#c1.xhtml_TNFUK-C001_CIT00028), Meier, S. T., Faith, M., & Reynolds, A. (2019). Exploratory study of automated linguistic analysis for progress monitoring and outcome assessment. Counselling and Psychotherapy Research, *19*(3), 321–328.
29.  [Kacewicz, E.](#c1.xhtml_TNFUK-C001_CIT00029), Pennebaker, J. W., Jeon, M., Graesser, A. C., & Davis, M. (2013). Pronoun use reflects standings in social hierarchies. Journal of Language and Social Psychology, *33*(2), 125–143\. [https://doi.org/10.1177/0261927x13502654](https://doi.org/10.1177/0261927x13502654)
30.  [Labov, W.](#c1.xhtml_TNFUK-C001_CIT00030), & Fanshel, D. (1977). Therapeutic discourse: Psychotherapy as conversation. Academic Press.
31.  [Levshina, N.](#c1.xhtml_TNFUK-C001_CIT00031) (2015). How to do linguistics with R. John Benjamins.
32.  [MacKay, R. J.](#c1.xhtml_TNFUK-C001_CIT00032), & Oldford, R. W. (2000). Scientific method, statistical method and the speed of light. Statistical Science, *15*(3), 254–278.
33.  [Mayer, D. G.](#c1.xhtml_TNFUK-C001_CIT00033), & Butler, D. G. (1993). Statistical validation. Ecological Modelling, *68*(1), 21–32\. [https://doi.org/10.1016/0304-3800(93)90105-2](https://doi.org/10.1016/0304-3800(93)90105-2)
34.  [McMullen, L. M.](#c1.xhtml_TNFUK-C001_CIT00034) (2008). Putting it in context: Metaphor and psychotherapy. In R. W. Gibbs (Ed.), The Cambridge handbook of metaphor and thought (pp. 397–411). Cambridge University Press.
35.  [Newman, M. L.](#c1.xhtml_TNFUK-C001_CIT00035), Pennebaker, J. W., Berry, D. S., & Richards, J. M. (2003). Lying words: Predicting deception from linguistic styles. Personality and Social Psychology Bulletin, *29*(5), 665–675\. [https://doi.org/10.1177/0146167203251529](https://doi.org/10.1177/0146167203251529)
36.  [Norcross, J. C.](#c1.xhtml_TNFUK-C001_CIT00036) (1990). An eclectic definition of psychotherapy. In J. K. Zeig & W. M. Munion (Eds.), What is psychotherapy? Contemporary perspectives (pp. 218–220). Jossey-Bass.
37.  [Orlinsky, D.](#c1.xhtml_TNFUK-C001_CIT00037), Michael, R.., & Willutzki, U. (2004). Fifty years of psychotherapy process-outcome research: Continuity and change. In Bergin and Garfield’s handbook of psychotherapy and behavior change (pp. 307–389). Wiley.
38.  [Pennebaker, J. W.](#c1.xhtml_TNFUK-C001_CIT00038), Boyd, R. L., Jordan, K., & Blackburn, K. (2015). The development and psychometric properties of LIWC2015. University of Texas at Austin.
39.  [Pennebaker, J. W.](#c1.xhtml_TNFUK-C001_CIT00039), Chung, C. K., Frazee, J., Lavergne, G. M., & Beaver, D. I. (2014). When small words foretell academic success: The case of college admissions essays. PLOS ONE, *9*(12), 1–10.
40.  [Peräkylä, A.](#c1.xhtml_TNFUK-C001_CIT00040), Antaki, C., Vehviläinen, S., & Leudar, I. (Eds.). (2011). Conversation analysis and psychotherapy. Cambridge University Press.
41.  [Pittenger, R. E.](#c1.xhtml_TNFUK-C001_CIT00041), Hockett, C. F., & Danehy, J. J. (1960). The first five minutes. Carl Martineau.
42.  [Raghupathi, W.](#c1.xhtml_TNFUK-C001_CIT00042), & Raghupathi, V. (2014). Big data analytics in healthcare: Promise and potential. Health Information Science and Systems, *2*(3), 1–10.
43.  [Reeves, A.](#c1.xhtml_TNFUK-C001_CIT00043), Bowl, R., Wheeler, S., & Guthrie, E. (2004). The hardest words: Exploring the dialogue of suicide in the counselling process — A discourse analysis. Counselling and Psychotherapy Research, *4*(1), 62–71\. [https://doi.org/10.1080/14733140412331384068](https://doi.org/10.1080/14733140412331384068)
44.  [Reisigl, M.](#c1.xhtml_TNFUK-C001_CIT00044) (2017). The discourse-historical approach. In J. Flowerdew & J. E. Richardson (Eds.), The Routledge handbook of critical discourse studies (pp. 44–59). Routledge.
45.  [Reisigl, M.](#c1.xhtml_TNFUK-C001_CIT00045), & Wodak, R. (Eds.). (2001). Discourse and discrimination: Rhetorics of racism and anti-semitism. Routledge.
46.  [Sarkar, D.](#c1.xhtml_TNFUK-C001_CIT00046) (2016). Text analytics with python. Springer.
47.  [Scheflen, A. E.](#c1.xhtml_TNFUK-C001_CIT00047) (1973). Communicational structure: Analysis of a psychotherapy transaction. Indiana University Press.
48.  [Semin, G. R.](#c1.xhtml_TNFUK-C001_CIT00048), & Cacioppo, J. T. (2008). Grounding social cognition: Synchronization, entrainment, and coordination. In G. R. Semin & E. R. Smith (Eds.), Embodied grounding: Social, cognitive, affective, and neuroscientific approaches (pp. 119–147). Cambridge University Press.
49.  [Spong, S.](#c1.xhtml_TNFUK-C001_CIT00049) (2010). Discourse analysis: Rich pickings for counsellors and therapists. Counselling and Psychotherapy Research, *10*(1), 67–74.
50.  [Spong, S.](#c1.xhtml_TNFUK-C001_CIT00050), & Hollanders, H. (2005). Cognitive counsellors’ constructions of social power. Psychotherapy and Politics International, *3*(1), 47–57\. [https://doi.org/10.1002/ppi.17](https://doi.org/10.1002/ppi.17)
51.  [Stieglitz, S.](#c1.xhtml_TNFUK-C001_CIT00051), & Dang-Xuan, L. (2013). Social media and political communication: A social media analytics framework. Social Network Analysis and Mining, *3*(4), 1277–1291.
52.  [Tannen, D.](#c1.xhtml_TNFUK-C001_CIT00052), Hamilton, H. E., & Schiffrin, D. (Eds.). (2015). The handbook of discourse analysis (2nd ed.). Blackwell.
53.  [Tausczik, Y. R.](#c1.xhtml_TNFUK-C001_CIT00053), & Pennebaker, J. W. (2010). The psychological meaning of words: LIWC and computerized text analysis methods. Journal of Language and Social Psychology, *29*(1), 24–54.
54.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00054) (2013). Metaphor in psychotherapy. A descriptive and prescriptive analysis. John Benjamins.
55.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00055) (2017a). Quantitative metaphor usage patterns in Chinese psychotherapy talk. Communication and Medicine, *14*(1), 51–68.
56.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00056) (2017b). Time series analysis of discourse: A case study of metaphor in psychotherapy sessions. Discourse Studies, *19*(6), 694–710.
57.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00057) (2019). Time series analysis of discourse: Method and case studies. Routledge.
58.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00058) (2020). A computerized text and cluster analysis approach to psychotherapy talk. Language and Psychoanalysis, *9*(1), 1–22.
59.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00059) (2021a). Automated lexical and time series modelling for critical discourse research: A case study of Hong Kong protest editorials. Lingua, *255*, 103056.
60.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00060) (2021b). COVID-19 press conferences across time: World Health Organization vs. Chinese Ministry of Foreign Affairs. In R. Breeze, K. Kondo, A. Musolff, & S. Vilar-Lluch (Eds.), Pandemic and crisis discourse: Communicating COVID-19 (pp. 13–30). Bloomsbury.
61.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00061) (2021c). Modelability across time as a signature of identity construction on YouTube. Journal of Pragmatics, *182*, 1–15.
62.  [Tay, D.](#c1.xhtml_TNFUK-C001_CIT00062), & Pan, M. X. (Eds.). (2022). Data analytics in cognitive linguistics: Methods and insights. De Gruyter Mouton.
63.  [Taylor, S.](#c1.xhtml_TNFUK-C001_CIT00063) (2013). What is discourse analysis? Bloomsbury Academic. [https://doi.org/10.5040/9781472545213](https://doi.org/10.5040/9781472545213)
64.  [Van Staden, C. W.](#c1.xhtml_TNFUK-C001_CIT00064), & Fulford, K. W. M. M. (2004). Changes in semantic uses of first person pronouns as possible linguistic markers of recovery in psychotherapy. Australian and New Zealand Journal of Psychiatry, *38*(4), 226–232\. [https://doi.org/10.1111/j.1440-1614.2004.01339.x](https://doi.org/10.1111/j.1440-1614.2004.01339.x)
65.  [Wei, C.](#c1.xhtml_TNFUK-C001_CIT00065), Wang, Y.-C., Wang, B., & Kuo, C.-C. J. (2023). An overview on language models: Recent developments and outlook (arXiv:2303.05759). arXiv. [https://doi.org/10.48550/arXiv.2303.05759](https://doi.org/10.48550/arXiv.2303.05759)
66.  [Zimmerman, J.](#c1.xhtml_TNFUK-C001_CIT00066), Brockmeyer, T., Hunn, M., Schauenburg, H., & Wolf, M. (2016). First-person pronoun use in spoken language as a predictor of future depressive symptoms: Preliminary evidence from a clinical sample of depressed patients. Clinical Psychology and Psychotherapy, *24*(2), 384–391.

# 2 Monte Carlo simulations

DOI: [10.4324/9781003360292-2](https://doi.org/10.4324/9781003360292-2)

## Introduction to MCS: Bombs, birthdays, and casinos

Monte Carlo simulations (MCS), or more generally the Monte Carlo method, provides a simple yet flexible and elegant solution to deal with different scenarios of uncertainty. It has evolved over the years from being a ‘last resort’ to a leading methodology in many branches of science, finance, and engineering ([Kroese et al., 2014](#c2.xhtml_re_TNFUK-C002_CIT00010)). Despite its name, the origins of MCS are closer to atomic bombs than gambling resorts. It was developed in the mid-1940s by Stanislaw Ulam and John van Neumann during their wartime involvement with the Manhattan Project, and the name ‘Monte Carlo’ was a code name referencing Ulam’s gambling uncle. Interestingly however, Ulam was indeed initially inspired toward the method while playing solitaire ([Metropolis, 1987](#c2.xhtml_re_TNFUK-C002_CIT00012)).

The basic idea of MCS is to calculate many different possible outcomes of some inherently uncertain phenomenon, consider the distribution of their probabilities of occurrence, and analyze the resulting ‘reconstruction’ of the phenomenon in ways that suit the objective(s) at hand. In Ulam’s own words (italics mine),

> The first thoughts and attempts I made to practice [the Monte Carlo Method] were suggested by a question which occurred to me in 1946 as I was convalescing from an illness and playing solitaires. The question was what are the chances that a Canfield solitaire laid out with 52 cards will come out successfully? *After spending a lot of time trying to estimate them by pure combinatorial calculations*, *I wondered whether a more practical method than “abstract thinking” might not be to lay it out say one hundred times and simply observe and count the number of successful plays*. This was already possible to envisage with the beginning of the new era of fast computers, and I immediately thought of problems of neutron diffusion and other questions of mathematical physics, and more generally how to change processes described by certain differential equations into an equivalent form interpretable as a succession of random operations. Later [in 1946], I described the idea to John von Neumann, and we began to plan actual calculations. ([Eckhardt, 1987](#c2.xhtml_re_TNFUK-C002_CIT00005))

The italicized portion outlines the gist of MCS. Facing an abstract problem where there is no tractable *analytic* solution, like Ulam’s solitaire combinations and neutron diffusion, one could attempt what is known as a *numerical* solution instead. Most mathematical problems can be solved either analytically or numerically. An analytic solution requires us to frame the problem in a well-defined form and calculate an exact, deterministic answer. A numerical solution, on the other hand, means making intelligent guesses at the solution until a satisfactory (but not exact) answer is obtained. This ‘guessing’ is often done by observing, or making sensible assumptions, about the different ways in which the underlying real-world phenomena of interest would occur when left to chance. Statisticians refer to this as the *data generating process*. In the solitaire example above, the data-generating process is probabilistically defined based on the practical idea that certain configurations of cards must have certain odds of appearing. Using knowledge and/or assumptions about their probability distributions, MCS works by *simulating* a large range of possible outcomes and aggregating them for further analysis. Thanks to modern computers that can handle multiple simulations and some basic laws of probability to be explained shortly, the aggregated outcome can give us (1) a highly reliable approximation of the actual analytic solution, and (2) in many contexts, insights into the range of potential real-world outcomes that might occur. We will call these two claimed advantages our ‘overarching claims A and B’ and return to them shortly. Some readers may at this point already be making a conceptual connection between MCS and our practical problem of missing or incomplete transcripts – facing the problem of uncertainty over the properties (i.e., LIWC scores) of a certain dyad because of missing data, one could attempt to simulate these scores using the distribution of available data and obtain sensible estimates and information about what the scores are likely to be. Before we officially make this connection, let us go through some examples to familiarize ourselves more with the logic of MCS and its underpinning laws of probability. We will begin to use Python code, so let us first import the following libraries to be used in the rest of the chapter.

*   *#import Python libraries*
*   import pandas as pd
*   import matplotlib.pyplot as plt
*   import numpy as np
*   import scipy as sp
*   import seaborn as sns

## The birthday problem

Our first example is the well-known ‘birthday problem’ that will help us to compare the analytic and numerical approaches. Suppose there are *n* people in a room, and we want to find the probability that at least two of them share the same birthday. This is sometimes called the birthday paradox because many people are surprised to find out that it takes only 23 people for this probability to exceed 0.5\. In other words, although there are 365 days in a year, there is already a 50% chance that at least two have the same birthday among 23 people. The simplest and rather clever analytic solution is as follows. The probability *p* we are after is actually 1 minus the probability that no one has the same birthday. We calculate the latter by noting that while the first person’s birthday can be any day of the year, the second person would have only 364 days left to ‘choose’ from, the third person 363 days, and so on. Therefore, for *n* people, the probability that no one has the same birthday is given by

| <mrow><mfrac><mrow><mn>365</mn></mrow> <mrow><mn>365</mn></mrow></mfrac> <mo>*</mo> <mfrac><mrow><mn>364</mn></mrow> <mrow><mn>365</mn></mrow></mfrac> <mo>*</mo> <mfrac><mrow><mn>363</mn></mrow> <mrow><mn>365</mn></mrow></mfrac> <mo>*</mo> <mo>…</mo> <mo>*</mo> <mfrac><mrow><mn>365</mn> <mo>−</mo> <mfenced><mrow><mi>n</mi> <mo>−</mo> <mn>1</mn></mrow></mfenced></mrow> <mrow><mn>365</mn></mrow></mfrac></mrow> |  |

And the probability *p* we are originally after is simply 1 minus the above. The following code will calculate the above for any given value of *n*. It is a simple function that takes *n* as an input and implements the above formula as a loop with *n* iterations, returning the desired final analytic solution. For *n*=23, the probability to three decimal places is 0.507.

*   *#a function to calculate the probability p given n number of people*
*   def probsamebirthday(n):
*   q = 1
*   for i in range(1, n):
*   probability = i / 365
*   q *= (1 - probability)
*   p = 1 - q
*   return(p)
*   *#runs the function for n*=*23\. feel free to change the value of n.*
*   probsamebirthday(23)

Let us now solve the same problem numerically using an MCS approach that follows the broad procedure described above: (1) simulate a range of possibilities using some assumed probability distribution, and (2) analyze the aggregated outcome. Simulations always involve the computer drawing random numbers, and the outcomes will therefore vary each time. This may be disadvantageous if we want the same outcomes on different occasions to ensure reproducibility for instructional purposes. We can do this by running the *np.random.seed* command before each simulation, which will make Python draw the same random numbers each time. Changing the number 0 will make Python draw a different set of random numbers.

*   #*fix the random seed to ensure reproducibility*
*   np.random.seed(0)

We then proceed to simulate a random birthday for each of 23 hypothetical people under the reasonable assumption that birthdays are uniformly distributed (i.e., each day of the year is equally likely to be a birthday). This is implemented by telling the computer to randomly pick 23 numbers from 1 to 365 from a uniform distribution. There are other approaches to obtain multiple random outcomes like jackknifing and bootstrapping that are beyond the present scope – readers may refer to [Efron (1982)](#c2.xhtml_re_TNFUK-C002_CIT00006). We then check and note if there is at least one duplicate/shared birthday among the 23 numbers. This process is then repeated multiple times. The aggregated outcome is simply the number of times where there is at least one duplicate, and the desired probability *p* is this number of times divided by the number of times we repeated the process.

The code below is the function to check if there are any duplicates in the simulated birthdays. It works by comparing the number of unique dates to the total number of dates simulated. If the numbers are different, which implies that there is at least one duplicate (i.e., shared birthday), the function returns the value TRUE.

*   *#a function to check for duplicates in a list of birthdays*
*   def contains_duplicates(X):
*   return len(np.unique(X)) != len(X)

The code below simply specifies the number of people and the number of times we want to repeat the process to obtain the aggregated outcome (i.e., number of simulation trials). For this demonstration we use 23 and 5,000, respectively. It is customary to run at least 1000 trials.

*   *#specify no. of people and trials. feel free to change the values.*
*   n_people=23
*   n_trials=5,000

We then run the following code that loops through the specified number of trials, drawing a random birthday for the specified number of people each time. This list of birthdays is subjected to the above function each time to check for duplicates, the result (TRUE/FALSE) being recorded in a list. After 5,000 trials, we simply count the number of TRUES in the list and derive the probability *p* by dividing this number by 5,000.

*   *#a for-loop to generate birthdays and calculate the probability for the specified no. of people and trials*
*   list=[]
*   for i in range (0,n_trials):
*   *#loop through the number of trials. For each*, *draw random birthdays for n_people*
*   dates = np.random.choice(range(1366), size=(n_people))
*   *#use the function above to check for duplicates in each trial*, *appending the result to list*
*   list.append(contains_duplicates(dates))
*   #*calculate the final probability as the fraction of all trials where there are duplicates*
*   probability=len([p for p in list if p == True]) / len(list)
*   print(“With”, n_trials, “trials, probability of at least one shared bday among”,n_people, “people =”, probability)

Our solution using this numerical simulation approach is *p* = 0.5056, which is remarkably close to the analytic solution of *p* = 0.507\. To illustrate the effect of varying the number of trials on our numerical solution, we can use the following code. It is a more complex for-loop to keep track of the numerical solution from an increasing number of trials from 0 to 5,000 (or any other specified number). These solutions (i.e., probabilities) are then plotted against the corresponding number of trials in [Figure 2.1](#c2.xhtml_f2.1).

![A plot showing how as the number of simulations increases, the mean outcome will converge towards the theoretically expected outcome](OEBPS/images/fig2.1.jpg)

[*Figure 2.1*](#c2.xhtml_re_f2.1) Outcome of 5,000 birthday paradox simulations

*   *#a more complex for-loop to track and plot the probability for an increasing number of trials from 0 to n_trials*
*   n_people=23
*   n_trials=5000
*   trial_count = 0
*   shared_birthdays = 0
*   probabilities = []
*   for experiment_index in range(0,n_trials):
*   dates = np.random.choice(range(1366), size=(n_people))
*   if contains_duplicates(dates):
*   shared_birthdays+=1
*   trial_count += 1
*   probability = shared_birthdays/trial_count
*   probabilities.append(probability)
*   *#plot the outcome (probability) for an increasing number of trials*
*   plt.plot(probabilities)
*   plt.title(“Outcome of” +str(n_trials)+” trials converging to p=” + str(probabilities[-1]))
*   plt.show()

We observe again that the outcome (see *y*-axis) with 5,000 trials is *p* = 0.5056, which as mentioned is very close to the analytic solution of 0.507\. This example supports our overarching claim A that numerical simulations can give us a highly reliable approximation of the actual analytic solution. To recall, the result is simply telling us that the computer simulated 23-people birthday lists for 5,000 times, and in 2,528 (50.56%) of these times, there were at least two people with the same birthday.

Besides this result, the most important feature in [Figure 2.1](#c2.xhtml_f2.1) is that as the number of trials increases from 0 to 5,000, the probability fluctuates less and less, and eventually *converges* upon the final value of 0.5056\. That is to say, with only a small number of trials, we get wildly fluctuating and imprecise results even by slightly changing this number. The line, in fact, begins to stabilize only after about 3000 trials, beyond which more trials no longer tweak the result by much, giving us greater confidence in our simulated answer. This convergence is generally true and illustrates a very important law of probability that enables MCS: the *law of large numbers.* The law states that as the number of identically distributed, randomly generated variables increase, their average value will get closer and closer to the true theoretical average. In our case, each trial is indeed identically uniformly distributed and randomly generated. Therefore, with more and more trials, the proportion of trials with duplicate birthdays will get closer and closer to the true proportion given by the analytic solution above. The law of large numbers generally ensures that the more simulation trials we perform, the better our estimate of the true analytic solution will be. This is especially crucial for problems for which an analytic solution is intractable or impossible, meaning that there is nothing to judge our numerical solutions against. However, the practical tradeoff is increased computational expense, and slower computers will struggle with handling too many trials.

Another very important and related principle that enables MCS is the well-known *central limit theorem*. This will be encountered in our second example, to which we now turn. It is a tribute to the tenuous gambling origins of MCS and assumes the setting of a standard casino. While the birthday paradox lent support to our overarching claim A (numerical simulations can give us a highly reliable approximation of the actual analytic solution), the casino example is meant to support our overarching claim B – that, in many real-world contexts, MCS are useful not just for estimating a single analytic value, but also for showcasing the *range* of values that would have occurred by chance, and their implications.

## Spinning the casino roulette

The saying ‘the house always wins’ warns us that in any casino, the games are designed to virtually guarantee a profit for casino owners relative to all its patrons. In other words, the cruel laws of probability ensure that any short-term success for individual patrons will be ‘canceled out’ long-term on themselves or others. What if we (or most casino owners, for that matter) want to be more precise and ask the question of how much the casino is *expected* to win over a certain period? Just like the birthday paradox, this is a problem that can be approached analytically or by numerical simulations. Unlike the birthday paradox, however, we are not so much interested in a single deterministic answer as the outcome. Instead, it is more useful to have a range of profits/losses and their relative probabilities of occurrence, so that more nuanced business planning decisions could be made. This is exactly what our aforementioned overarching claim B states. As an illustration, imagine a simple roulette game where the ball lands on a number from 1 to 100\. The odds are always *slightly* tipped toward the house so that patrons feel a realistic chance of winning and are motivated to keep playing. To keep things simple, suppose that the patron wins $1 if each spin lands on 56–100 and loses $1 otherwise, giving us a winning probability of 45%. If the patron plays 100 spins, the expected winnings under an analytic approach would therefore be

| <mrow><mi>$</mi> <mfenced><mrow><mn>0.45</mn> <mo>*</mo> <mn>1</mn> <mo>−</mo> <mn>0.55</mn> <mo>*</mo> <mn>1</mn></mrow></mfenced> <mo>*</mo> <mn>100</mn> <mo>=</mo> <mi>$</mi> <mo>−</mo> <mn>10</mn></mrow> |  |

which equals an expected loss of $10\. However, this is not very informative for casino owners as they want more information about how likely a patron would get extremely lucky. We therefore turn to the MCS approach, again by (1) simulating a range of possibilities using some assumed probability distribution, and (2) analyzing the aggregated outcome.

Let us simulate a scenario where there are 1,000 patrons and each of them spins the wheel 100 times. Same as before, we set *np.random.seed(0)* prior to drawing any random numbers to ensure reproducibility. We begin by writing a function to implement our rule that the patron wins $1 if each spin lands on 56–100 and loses $1 otherwise.

*   #*a function to calculate winnings per spin*
*   def winnings(x):
*   if x<=55:
*   return −1
*   else:
*   return 1

We then specify the number of spins per set (or per patron), and the number of sets (or trials) to be simulated. Note the similar logic with our birthday example above. For this demonstration we use 100 spins and 1,000 sets, bearing in mind it is customary to run at least 1,000 trials. These numbers can be changed for experimentation just like the birthday example, and readers are encouraged to do so to witness the law of large numbers and the central limit theorem discussed below in action.

*   *#specify no. of spins per set and no. of sets. feel free to change the values.*
*   spins=100
*   sets=1000

We then run the following code that loops through the specified number of sets, and for each set simulates the specified number of spins. Each spin is a random number from 1 to 100\. We again use a uniform distribution because it is reasonable to assume that the ball has an equal chance of landing on each number. The spin outcomes are then subjected to the function above to determine if $1 is won or lost for each spin. Finally, these are summed to determine the total winnings per set, which is then stored in a list.

*   #*a for-loop to spin the wheel*, *calculate and keep track of winnings*
*   list=[]
*   for i in range(0,sets):
*   *#loop through the number of sets and spin the specified number of times*
*   x=np.random.uniform(1,100,spins)
*   *#keep track of spin outcomes in a dataframe*
*   df=pd.DataFrame(data={‘x’:x})
*   #*use the function above to determine amount won per spin*
*   df[‘Winning’]=df[‘x’].apply(winnings)
*   #*sum the amount won for all spins*, *to obtain and record the total winnings per set*
*   list.append([df[‘Winning’].sum()])

The code below plots a histogram to show the distribution of winnings over all 1000 sets. A blue vertical line indicating the mean winnings per set is included. The standard deviation of the 1000 winnings is also calculated to three decimal places.

*   #*plot the distribution of winnings over all the sets*
*   ax=sns.distplot(list,kde=False)
*   ax.set(xlabel=‘Winnings’, ylabel = ‘No. of sets (‘+str(spins)+’ spins each)’)
*   ax.axvline(x=np.mean(list), color=‘blue’, label=‘Mean’, linestyle=‘dotted’, linewidth=2)
*   ax.legend()
*   plt.title(‘Mean winnings=’ +str(np.mean(list)) + ‘\n St dev winnings=’ +str(np.round(np.std(list),decimals=3)))

[Figure 2.2](#c2.xhtml_f2.2) is the resulting histogram from the code above. The line indicates the mean (or expected) winnings of −$9.364. The standard deviation of winnings across the 1,000 sets is 9.594.

![A histogram showing the near-normal distribution of winnings from multiple simulations of a roulette game](OEBPS/images/fig2.2.jpg)

[*Figure 2.2*](#c2.xhtml_re_f2.2) Distribution of winnings from roulette simulations

This is where the aforementioned central limit theorem, which facilitates our overarching claim B, becomes relevant. The central limit theorem might be familiar to some readers. It states that if independent and identically distributed random samples of size *N* are repeatedly drawn, the larger *N* is, the more normally distributed the sample means will be. This happens regardless of how the phenomenon defining the population is actually distributed. This is more or less what is happening in our example. The ‘population’ of roulette spins is not normally distributed, but the simulated outcomes, which involve computing winnings on a large number of random spins with *N* = 100, approach a normal distribution as seen from the histogram. Note that we do not get a ‘perfect’ normal distribution because of this additional computation of winnings (i.e., $1 or –$1 per spin), but for many other applications (as we will see later in our case study) we do. The second important feature of the central limit theorem is that the larger *N* is, the closer the mean of all the simulated sample means will be to the ‘true’ population mean. This is closely related to the convergent property of the law of large numbers above.

The central limit theorem allows the casino owners to derive interesting insights from MCS. Since the winnings distribution approximates a normal distribution, we can use the known properties of a normal distribution to estimate the likelihood of extreme scenarios. For example, 95% of all randomly sampled outcomes are expected to fall within about two standard deviations on either side of the mean, and 2.5% to fall beyond that on either side as ‘extreme’ outcomes. This means that although the long-term expected profit is about $9.364 per 1,000 patrons, casino owners should still anticipate a loss of at least (−9.364 + 2*9.594) = $9.824, 2.5% of the time. Conversely, they can expect high profits of at least (−9.364 − 2*9.594) = $28.552, 2.5% of the time. This is a simple example of what we call an MCS-enabled ‘scenario analysis’ of potential real-life outcomes from inherent uncertainty.

We are now ready to make an explicit connection between our two examples above and the practical problem of missing or incomplete transcripts. Just as we have generated random samples of birthdays and roulette spins based on reasonable assumptions of their (uniform) distribution, we will generate random samples of transcripts based on the distribution of the LIWC scores of available transcripts. The resulting outcomes can then be subject to the same kind of scenario analysis described above. We will also see that MCS can be used to perform interesting experiments on a full set of transcripts by running multiple different simulations, or ‘resampling’ the data ([Carsey & Harden, 2013](#c2.xhtml_re_TNFUK-C002_CIT00003)), each time treating transcripts from a different treatment phase (e.g., beginning, middle, end) *as if they were* missing. This is described in machine learning parlance as a ‘train-test approach’ where actual data are initially withheld from the model-building process and then used later to test its accuracy. The simulated transcript scores are compared to the actual scores as a form of model validation ([Mayer & Butler, 1993](#c2.xhtml_re_TNFUK-C002_CIT00011)), and even as an entry point to interesting hypotheses about the nature of psychotherapy talk at different phases.

A final point is that the above examples and the forthcoming introductory applications in this chapter are all limited to univariate simulations. That is to say, only one variable, or one source of uncertainty, or one data generating process – be it a birthday, roulette spin, or LIWC summary variable score – defines the outcome of interest. Many other real-life MCS applications involve (complex) interactions between multiple sources of uncertainty. A simple example of a multivariate simulation from the e-commerce domain might be to simulate the signup flow of a new website. During a typical signup journey, a potential customer sees an online advertisement and decides (1) whether to click on the ad, and (2) whether to sign up afterwards. We therefore have two sources of uncertainty, each with its own probability distribution depending on managerial decisions like how much money is spent on the advertising. The relationship between the two variables is also important and straightforward in this case – the number of clicks must be simulated first, and the number of signups, our ultimate outcome of interest, is derived thereafter. Despite the additional complexities, the primary logic and process of univariate and multivariate MCS are the same: define the variable(s) of interest, generate multiple random values from an assumed/observed probability distribution, compute the relationship(s) between the variables in the multivariate case, and then aggregate and analyze the results. Interested readers may refer to the following references to learn about more complex applications of MCS beyond the present scope ([Carsey & Harden, 2013](#c2.xhtml_re_TNFUK-C002_CIT00003); [Owen & Glynn, 2018](#c2.xhtml_re_TNFUK-C002_CIT00014)).

## Case study: Simulating missing or incomplete transcripts

We now explore how MCS can address the practical problem of missing or incomplete transcripts by using the properties of available data to simulate how missing data would turn out by the laws of chance. The major approaches to psychotherapy language and discourse research were briefly discussed in [Chapter 1](#c1.xhtml_c1). Whether descriptive or critical, and qualitative or quantitatively oriented, much of this research relies on transcripts of therapist–client interaction as a key data source. It is therefore somewhat surprising that the common problem of missing or incomplete transcripts, even in professionally maintained databases, is seldom explicitly confronted. The most typical reasons are (1) logistical. Voice recording technologies are imperfect especially for older databases with sessions dating back to the 1970s, many of which were transcribed long after the recordings. A good number of utterances tend to be marked as inaudible as a result; (2) absence of consent. Most therapists and clients provide general consent to be recorded at the start of the treatment span. However, this consent may be withdrawn for sessions where highly sensitive material is discussed.

Missing or incomplete transcripts can be seen as a practical instance of the much-discussed statistical problem of missing data ([Graham, 2009](#c2.xhtml_re_TNFUK-C002_CIT00007)). The most obvious general consequence of missing data in most research contexts is the loss of representativeness, potentially leading to biased results. Typical examples include survey, experimental, and data from secondary sources, especially in within-subjects and/or longitudinal studies where subjects drop out before completion. Missing data also pose problems for many (but not all) statistical procedures that are unable to handle it. Basic examples include the matched pairs *t*-test and repeated measures ANOVA ([Tay, 2022](#c2.xhtml_re_TNFUK-C002_CIT00021)), which require all compared samples to have equal sample sizes. For psychotherapy language and discourse research, missing data pose problems for both qualitative and quantitative analyses alike. Conversation analysis, for instance, relies almost by definition on complete turn sequences to examine the sequential organization of therapy talk.

From a statistical perspective, the severity of problems resulting from missing data depends on exactly *how* the data are missing. Statisticians refer to this as the missing data mechanism. The many possible scenarios are classified into three broad categories ([Rubin, 1976](#c2.xhtml_re_TNFUK-C002_CIT00017); [Schafer & Graham, 2002](#c2.xhtml_re_TNFUK-C002_CIT00018)): data that are missing *completely at random*, missing *at random*, and missing *not at random*. Perhaps the best-case scenario is for data to be missing completely at random. This means that what is missing is a completely random subset of the full dataset, which minimizes the probability that the available data are biased in some way. A simple example is survey respondents not answering some questions by accident. It might be safe in many such cases to simply ignore the problem because the results are not likely to be systematically affected. Slightly more problematic are cases of data missing at random. This means that the data appear to be randomly missing but could actually be related to other variables in the dataset. For example, survey respondents may be less willing to provide information about their income if they are less educated. This implies that subsequent analyses making use of income data will not be representative even if the survey respondents themselves were carefully sampled. Lastly, data not missing at random are most likely to lead to biased results, and, in most cases, they cannot be ignored. This is where the reason(s) for missing values are directly and systematically related to the variable at hand. Going back to the previous example, if those who are less willing to reveal their income indeed demonstrably earn less, we have a case of data not missing at random. Another example is when sicker patients on whom we expect the clearest results drop out of a longitudinal drug trial, rendering the remaining subjects unrepresentative. All three categories are, in principle, possible in the case of psychotherapy transcripts. At one end, we may have transcripts missing completely at random due to randomly occurring technical faults. At the other end, we may also have transcripts missing not at random if there are identifiable systematic reasons for some sessions to be left out.

There are many suggested ways to deal with missing data, including methods like imputation, interpolation, and deletion. The most appropriate method depends on the type of data and missing data mechanism at hand. Imputation and interpolation generally aim to preserve cases with missing data by estimating the missing values, while deletion means omitting such cases from the analysis. It is of course also possible to prevent missing data in the first place by proper planning and collection, especially in experimental settings where researchers have greater control ([Kang, 2013](#c2.xhtml_re_TNFUK-C002_CIT00008)). We will not go into the details and pros and cons of these suggestions but will instead demonstrate MCS as yet another useful method in our case of observational transcript data. The main strength of MCS for the present purpose is that each simulated set of transcripts realizes a hypothetical ‘discourse scenario’ that we would expect to potentially arise by chance. Analogous to the examples above, the simulation outcome is a probability distribution mapping out the likelihood of these discourse scenarios.

It is important to note that MCS does not simulate any actual words or language that could have been used by therapists and clients. From personal experience, this has been a typical misconception and leads to unnecessary doubts about the ethicality of the process. MCS is instead based on the LIWC summary variable scores discussed in [Chapter 1](#c1.xhtml_c1), which, to reiterate, could be replaced by any other desired quantification scheme. We are using the scores and observed probability distribution of available transcripts for a certain therapist–client dyad – for example, 30 out of 40 sessions – to simulate scores for the remaining 10 missing sessions, thereby providing an estimate of the scores of all 40 sessions. Formally, the Monte Carlo estimator is given by

| <mrow><mtext>E</mtext> <mfenced><mtext>X</mtext></mfenced> <mo>≈</mo> <mfrac><mn>1</mn> <mtext>N</mtext></mfrac> <msubsup><mstyle mathsize="140%" displaystyle="true"><mo>∑</mo></mstyle> <mrow><mtext>i</mtext> <mo>=</mo> <mn>1</mn></mrow> <mtext>N</mtext></msubsup> <msup><mtext>X</mtext> <mrow><mfenced><mtext>i</mtext></mfenced></mrow></msup> <mo>=</mo> <mover accent="true"><mrow><msub><mtext>X</mtext> <mtext>N</mtext></msub></mrow> <mo stretchy="true">¯</mo></mover></mrow> |  |

where *N* random draws are taken from the observed probability distribution of available data and averaged to derive the estimated mean/expected value of *X*, the unknown population value. Recall from [Chapter 1](#c1.xhtml_c1) that it is important to evaluate the accuracy of this estimation in order to determine if MCS is reliable enough to solve our practical problem of missing transcripts. We will do this by a systematic process of model validation that, as mentioned earlier, serves the secondary purpose of an entry point into potentially interesting theoretical hypotheses. Our demonstration case study will be presented below in three major steps, followed by a discussion of the results and implications.

### Step 1: Data and LIWC scoring

The case study will make use of a dataset of 40 complete psychoanalysis session transcripts from a single therapist–client dyad from *Counselling and Psychotherapy Transcripts Series*. The total word count is 199,170 words. Psychoanalysis is a leading therapeutic approach developed from the ideas of prominent figures like Sigmund Freud, Erik Erikson, Erich Fromm, and Carl Jung. The key aim in Jung’s words is to ‘make the unconscious conscious’ by using therapist–client interaction to confront, clarify, interpret, and work through clients’ resistance toward repressed thoughts, feelings, and interactional patterns that originate from early life experiences ([Kramer et al., 2008](#c2.xhtml_re_TNFUK-C002_CIT00009)). The language of such interaction, ranging from pronouns to metaphors, continues to attract a good deal of attention from linguists and discourse analysts ([Borbely, 2008](#c2.xhtml_re_TNFUK-C002_CIT00001); [Qiu & Tay, 2023](#c2.xhtml_re_TNFUK-C002_CIT00015); [Rizzuto, 1993](#c2.xhtml_re_TNFUK-C002_CIT00016); [Tay, 2020](#c2.xhtml_re_TNFUK-C002_CIT00020)). However, resistance toward talking about these experiences also implies a fair chance for transcripts to be missing or incomplete. We will demonstrate MCS by treating different parts of our complete 40-session set as missing, simulating the LIWC summary variable scores of these missing sessions, and evaluating the different outcomes.

As a quick reminder, LIWC is a text analysis program widely used in language and social psychology research. It assumes that “the words we use in daily life reflect what we are paying attention to, what we are thinking about, what we are trying to avoid, how we are feeling, and how we are organizing and analyzing our worlds” ([Tausczik & Pennebaker, 2010](#c2.xhtml_re_TNFUK-C002_CIT00019), p. 30). Given an input text, LIWC computes the frequencies of more than 90 word categories and can further compute four ‘summary variables’ as combinations of these categories. These are called analytical thinking, clout, authenticity, and emotional tone. Each summary variable is scored from 0–100 in each transcript, reflecting the normalized frequencies of relevant word combinations (see [Table 1.3](#c1.xhtml_t1.3)). A high analytical thinking score suggests formal, logical, and hierarchical thinking versus informal, personal, here-and-now, and narrative thinking. A high clout score suggests speaking/writing with high expertise and confidence, versus a more tentative and humble style. A high authenticity score suggests more honest, personal, and disclosing discourse, versus more guarded and distanced discourse. A high emotional tone score suggests a more positive and upbeat style, a low score anxiety/sadness/hostility, while a neutral score around 50 a lack of emotionality. We use LIWC to process our 40 transcripts and derive the four summary variable scores, giving us a multivariate profile for each transcript. The output can be saved in an excel file with session transcripts as rows and variable scores as columns. The excel file can then be imported into Python for the MCS process below.

### Step 2: Simulation runs with a train-test approach

We are now ready to perform MCS by a resampling procedure that will involve five separate simulation runs. For each run, 30 out of 40 transcripts (75%) will be selected and used as available data. We can also describe them as ‘training data’. The remaining 10 transcripts (25%) that are left out will thus be treated as if they were missing. Their LIWC scores will be simulated based on the mean, standard deviation, and distribution of the LIWC scores from the 30 transcripts. This approach is conceptually similar to our birthday and casino examples. Back then, we assumed that the outcomes follow a uniform distribution based on our knowledge of the data-generating process. Here, we have no such prior knowledge of how LIWC scores in transcripts are distributed, and we must therefore rely on the observed properties of available data. Since the simulated scores will be compared with the actual scores of the 10 transcripts as a validation procedure to determine accuracy, we can describe the 10 transcripts as ‘validation data’ or ‘testing data’. As mentioned earlier, this ‘train-test’ approach, where a small part of the original dataset is withheld and then used to evaluate simulation/prediction outcomes, is widely used in machine learning. It is also often combined with resampling procedures like the present case where multiple different sets of train-test data are drawn from the same dataset, as will be revisited in [Chapter 4](#c4.xhtml_c4). It is a crucial step because in a real-life situation where transcripts are really missing, it would be much harder to objectively verify the accuracy of simulated scores. Experiments with training and testing data are needed to increase our general confidence in the method.

How, then, do we decide which 30 transcripts to use as training data and which 10 to leave out as validation data for each run? As mentioned, a typical practice is to randomly select a part of the full dataset as training data, evaluate the accuracy by comparing simulation/prediction outcomes with the validation data, repeat the process multiple times, and obtain an averaged measure of accuracy. This is a perfectly sound approach, but the present suggestion is that a more strategic composition of training versus validation data can serve the secondary purpose of providing interesting theoretical insights for discourse analysts. In our five simulation runs A-E, we will therefore use (1) four validation datasets corresponding to four equal temporal phases of treatment (i.e., Sessions 1–10, 11–20, 21–30, 31–40), plus (2) the aforementioned typical practice of an additional validation dataset of ten randomly selected sessions as a pseudo-control condition.

The details are summarized below for clarity.

*   Simulation run A
*   Training: Sessions 11–40 / Validation: Sessions 1–10
*   Simulation run B
*   Training: Sessions 1–10,21–40 / Validation: Sessions 11–20
*   Simulation run C
*   Training: Sessions 1–20,31–40 / Validation: Sessions 21–30
*   Simulation run D
*   Training: Sessions 1–30 / Validation: Sessions 31–40
*   Simulation run E
*   Training: 30 random sessions / Validation: 10 random sessions

Our objective is therefore not only to evaluate the overall accuracy of MCS, but also to see how this accuracy varies across the temporal phases of treatment. In other words, we want to see which ‘missing’ phase would result in the most/least accurate simulations. A phase that results in more accurate simulations when missing would imply that that phase is linguistically least different from the remainder of the dyad (as measured by LIWC), and vice versa, with attendant theoretical implications to be explored. On the other hand, simulation run E would serve to mimic data ‘missing completely as random’ as described above, and allow us to compare outcomes with systematically missing data in the other runs.

We start by preparing the training and validation datasets. For simulation runs A to D, this can be done manually by preparing two excel files for each run and naming them something like

*train_A.csv* and *validation_A.csv*. The former would have scores (in columns) of 30 sessions (in rows) and the latter scores of 10 sessions. For simulation run E, we can use Python to randomly select the training and validation data from the full dataset (e.g., *40_sessions.csv*) with the code below. This is done by importing and using the *train_test_split* feature from the *scikit-learn* library, which randomly divides the 40 sessions using the specified test data proportion (0.25 in our case). Note that we can set the *random_state*=0, which functions similarly as *np.random.seed(0)* to ensure the same split each time. This can be disabled by setting *random_state*=*None*, which is also the default setting if *random_state* is not called. Finally, we save the split train and test data into two separate excel files and name them with our nomenclature *train_random.csv* and *validation_random.csv*.

*   *#generate random training set*
*   from sklearn.model_selection import train_test_split
*   data=pd.read_csv(‘40_sessions.csv’,index_col=‘Session’)
*   train,test=train_test_split(data,test_size=0.25,random_state=0)
*   train.to_csv(‘train_random.csv’)
*   test.to_csv(‘validation_random.csv’)

[Table 2.1](#c2.xhtml_t2.1) summarizes the mean and standard deviation of all four LIWC summary variables scores across our five training datasets. Shapiro-Wilk tests confirmed that all scores are normally distributed (*p*>0.05). As such, their means and standard deviations will be used as input to draw random values from a normal distribution. Recall that we will be using these 30-session properties as a basis to simulate multiple sets of 40-sessions, in effect compensating for the 10 ‘missing’ sessions each time. Note that although we have a multivariate profile, the simulations will be univariate as in the birthday and casino examples to simplify the illustration. This means that each variable will be separately and independently simulated without assuming or making use of statistical relationships that may exist between them. If we do not wish to make this assumption, an alternative but more complex approach would be to perform *multivariate normal sampling*, which requires not only the means and standard deviations of each variable, but also the covariances or *covariance structure* among all four variables.

[*Table 2.1*](#c2.xhtml_re_t2.1) Training data properties

| Simulation run | Training data properties |
| --- | --- |
| ATraining: S11–40Validation: S1–10 |  | **Analytical thinking** | **Clout** | **Authenticity** | **Emotional tone** |
| Mean | 23.96 | 44.08 | 60.05 | 30.01 |
| SD | 8.27 | 9.46 | 12.24 | 12.97 |
| Shapiro-Wilk *p* | 0.162 | 0.553 | 0.826 | 0.093 |
| BTraining: S1–10, 21–40Validation: S11–20 | Mean | 25.38 | 45.26 | 61.46 | 32.55 |
| SD | 8.14 | 9.59 | 13.27 | 14.95 |
| Shapiro-Wilk *p* | 0.256 | 0.396 | 0.372 | 0.963 |
| CTraining: S1–20, 31–40Validation: S21–30 | Mean | 26.21 | 44.50 | 59.87 | 28.37 |
| SD | 8.20 | 10.04 | 11.92 | 13.86 |
| Shapiro-Wilk *p* | 0.440 | 0.135 | 0.789 | 0.854 |
| DTraining: S1–30Validation: S31–40 | Mean | 23.53 | 43.15 | 60.36 | 30.08 |
| SD | 7.12 | 10.08 | 14.46 | 15.32 |
| Shapiro-Wilk *p* | 0.641 | 0.272 | 0.545 | 0.766 |
| ETraining: 30 random SValidation: 10 random S | Mean | 26.15 | 46.97 | 60.56 | 31.03 |
| SD | 8.27 | 8.72 | 12.21 | 14.48 |
| Shapiro-Wilk *p* | 0.560 | 0.159 | 0.973 | 0.928 |

The following code is used for each of the five simulation runs. The first part is straightforward and only involves loading the dataset (e.g., *train_A.csv*), calculating the mean and standard deviation of each variable, and specifying the number of sessions and simulation trials desired. We will simulate 5,000 sets of 40 sessions for each run. These 5,000 sets correspond to 5,000 potential ‘discourse scenarios’ that might occur probabilistically as mentioned above. Readers using the code on their own datasets and/or variables can simply change the names accordingly.

*   #*load data*
*   data=pd.read_csv(‘train_A.csv’,index_col=‘Session’)
*   #*calculate parameters for each variable*
*   ana_avg = np.mean(data.Analytic)
*   ana_sd = np.std(data.Analytic)
*   auth_avg = np.mean(data.Authentic)
*   auth_sd = np.std(data.Authentic)
*   clout_avg = np.mean(data.Clout)
*   clout_sd = np.std(data.Clout)
*   tone_avg = np.mean(data.Tone)
*   tone_sd = np.std(data.Tone)
*   *#specify no. of sessions and simulations. feel free to change the values.*
*   num_sessions = 40
*   num_simulations = 5000

For the actual simulation, two options are presented here for readers’ experimentation. Option 1 is more straightforward and follows what we have been doing in our examples so far. That is, simulate the variable scores for 40 sessions on the basis of the 30-session training data parameters, calculate and store the 40-session mean scores, and loop 5,000 times to generate 5,000 discourse scenarios, each one represented by a set of these mean scores. The code for option 1 is as follows.

*   *#a for-loop to draw random variable scores for sessions*, *calculate and keep track of the mean scores*
*   np.random.seed(0)
*   allstats=[]
*   for i in range (num_simulations):
*   *#loop through the number of simulations*, *drawing random values for each variable*
*   analytic= np.random.normal(ana_avg, ana_sd, num_sessions)
*   authentic= np.random.normal(auth_avg, auth_sd, num_sessions)
*   clout= np.random.normal(clout_avg, clout_sd, num_sessions)
*   tone= np.random.normal(tone_avg, tone_sd, num_sessions)
*   *#keep track of simulated scores in a dataframe*
*   df=pd.DataFrame(index=range(num_sessions),data={‘Analytic’:analytic, ‘Authentic’:authentic, ‘Clout’:clout, ‘Tone’:tone})
*   *#calculate and store the mean scores* allstats.append([df[‘Analytic’].mean(),df[‘Authentic’].mean(),df[‘Clout’].mean(),df[‘Tone’].mean()])

Option 2 is conceptually more advanced as it implements a variance reduction technique known as stratified sampling ([Caflisch, 1998](#c2.xhtml_re_TNFUK-C002_CIT00002)). In MCS, variance reduction increases the precision of estimates by – as the name suggests – reducing the variance among simulated values. Common techniques for doing so include using antithetic variates, control variates, and the presently used stratified sampling. Readers might have heard of this term in the context of survey research. The idea is to first divide the sessions to be simulated into equal groups, or strata. Then, when performing random draws, which essentially means drawing values that span across the probability space from 0 to 1, we allocate this space evenly among the strata to ensure that the entire space will be represented in the random draws. To illustrate this, consider the case without variance reduction (i.e., Option 1). When we draw our 40 values from a normal distribution, there is no guarantee that they will be spread evenly across the range of possible values. For example, we might be ‘unlucky’ and obtain a large number of outlier values that are much bigger/smaller than the mean. The eventual outcome would be simulated values with high variance, in turn leading to imprecise estimates with large confidence intervals. By implementing stratified sampling, say with 10 strata, we carve up the probability space from 0 to 1 into ten equal parts, and ensure that the random draws in each stratum (i.e., 4 sessions per stratum) only come from the corresponding smaller probability space. This way, we basically eliminate the chance of obtaining too many outlier values, and reduce the variance of the simulations as a result. The more complicated code for option 2 is as follows.

*   *#Specify number of strata*
*   num_strata = 10
*   #*a for-loop to draw random variable scores for sessions*, *calculate and keep track of the mean scores*
*   np.random.seed(0)
*   allstats=[]
*   for i in range (num_simulations):
*   *#distribute num_sessions evenly along num_strata*
*   L=int(num_sessions/num_strata)
*   *#allocate the probability space 0-1 evenly among the strata*
*   lower_limits=np.arange(0,num_strata)/num_strata
*   upper_limits=np.arange(1, num_strata+1)/num_strata
*   #*generate random numbers that are confined to the allocated probability space within each stratum. each random number represents the cumulative distribution function for a normal distribution*
*   points=np.random.uniform(lower_limits, upper_limits, size=[int(L),num_strata]).T
*   *#create a vector of z-scores*, *each corresponding to the CDF values calculated above*
*   normal_vector=sp.stats.norm.ppf(points)
*   *#For each of the four summary variables*, *generate a vector of normally distributed scores (one score per session) using the normal vector above*
*   analytic_vector=ana_avg+(ana_sd*(normal_vector))
*   analytic_strata_mean=np.mean(analytic_vector, axis=1)
*   analytic=np.mean(analytic_strata_mean)
*   authentic_vector=auth_avg+(auth_sd*(normal_vector))
*   authentic_strata_mean=np.mean(authentic_vector, axis=1)
*   authentic=np.mean(authentic_strata_mean)
*   clout_vector=clout_avg+(clout_sd*(normal_vector))
*   clout_strata_mean=np.mean(clout_vector, axis=1)
*   clout=np.mean(clout_strata_mean)
*   tone_vector=tone_avg+(tone_sd*(normal_vector))
*   tone_strata_mean=np.mean(tone_vector, axis=1)
*   tone=np.mean(tone_strata_mean)
*   *#keep track of simulated scores in a dataframe*
*   df=pd.DataFrame(index=range(num_sessions),data={‘Analytic’:analytic, ‘Authentic’:authentic, ‘Clout’:clout, ‘Tone’:tone})
*   *#calculate and store the mean scores* allstats.append([df[‘Analytic’].mean(),df[‘Authentic’].mean(),df[‘Clout’].mean(),df[‘Tone’].mean()])

Whichever option is chosen, we can now summarize and visualize the simulations in preparation of the final step of analyzing the aggregated outcomes. The code below will display descriptive statistics of our 5,000 simulations for all four variables, including their means, standard deviations, and percentiles, rounded to three decimal places. Readers who try both options can see for themselves that the standard deviations for option 2 with variance reduction will be much lower than option 1.

*   *#convert to dataframe and summarize final outcomes*
*   results_df=pd.DataFrame.from_records(allstats,columns=[‘Analytic’,‘Authentic’,‘Clout’,‘Tone’])
*   results_df.describe().round(3)

The code below will generate histograms of the simulation outcomes, with useful annotations like the mean and standard deviation for each variable, rounded to three decimal places. We call the figure title ‘Simulation (A)’ to indicate that these are results of our simulation run A, but this can be changed accordingly. The same goes for other visual customization options like the co-ordinates of the text annotation (set to 0.5, 0.5 here), the labels for each histogram, and so on.

*   *#plot histograms of final outcomes*
*   fig,axes=plt.subplots(2,2)
*   fig.suptitle(‘Simulation (A)’)
*   sns.distplot(results_df.Analytic,kde=False,ax=axes[0,0],axlabel=‘Analytical thinking’)
*   sns.distplot(results_df.Authentic,kde=False,ax=axes[0,1],axlabel=‘Authenticity’)
*   sns.distplot(results_df.Clout,kde=False,ax=axes[1,0],axlabel=‘Clout’)
*   sns.distplot(results_df.Tone,kde=False,ax=axes[1,1],axlabel=‘Emotional tone’)
*   axes[0,0].text(0.5,0.5,f'M={np.round(np.mean(results_df.Analytic),3)},SD={np.round(np.std(results_df.Analytic),3)}’, ha=“center”, va=“top”,transform=axes[0,0].transAxes)
*   axes[0,1].text(0.5,0.5,f'M={np.round(np.mean(results_df.Authentic),3)},SD={np.round(np.std(results_df.Authentic),3)}’, ha=“center”, va=“top”,transform=axes[0,1].transAxes)
*   axes[1,0].text(0.5,0.5,f'M={np.round(np.mean(results_df.Clout),3)},SD={np.round(np.std(results_df.Clout),3)}’, ha=“center”, va=“top”,transform=axes[1,0].transAxes)
*   axes[1,1].text(0.5,0.5,f'M={np.round(np.mean(results_df.Tone),3)},SD={np.round(np.std(results_df.Tone),3)}’, ha=“center” va=“top”,transform=axes[1,1].transAxes)

The above code is a rerun for each of the remaining four simulation runs. We then proceed to Step 3 where the aggregated outcomes are analyzed for each run. This includes the validation procedure of comparing how different each simulation is to the corresponding validation dataset.

### Step 3: Analysis and validation of aggregated outcomes

We begin with simulation run A where the first 10 ‘missing’ sessions comprise the validation set, and the remaining sessions 11–40 comprise the training set. The top half of [Figure 2.3](#c2.xhtml_f2.3) shows the histograms generated with the code above. These are the distributions of 5,000 simulations of each variable, with means and standard deviations indicated. In other words, they are the aggregated outcomes of MCS showing the range of possible 40-session outcomes over 5,000 different probabilistic discourse scenarios.

![Histograms and barplots comparing simulated with real LIWC scores of psychotherapy talk](OEBPS/images/fig2.3.jpg)

[*Figure 2.3*](#c2.xhtml_re_f2.3) Results of simulation run A

By the central limit theorem and law of large numbers discussed above, we know that (1) a large number of randomly drawn samples (*N*=5,000) each with a reasonably large sample size (*N*=40) would yield a sampling distribution that approaches normality, regardless of what the actual population distribution is. ‘Actual population distribution’ here refers to the abstract notion of the ‘true’ linguistic tendencies of the dyad at hand, as measured by LIWC, over all possibly occurring scenarios of their interaction; (2) the mean of these 5,000 samples would be a good estimate of the ‘true’ mean as described above. Both of these theoretical consequences are visually corroborated by the characteristic bell-shaped histograms for all four variables. More importantly, they enable us to make reliable inferences about how far any 40-session sample might depart from the mean value – in other words, the likelihood of different ‘discourse scenarios’ occurring. For example, emotional tone (bottom right) has M = 30.02 and SD = 0.4\. By the normal distribution, there are therefore (only) 5 out of 100 scenarios (*p*<0.05) where the mean of the emotional tone falls below (30.02 – 1.96*0.4) = 29.24, or goes above (30.02 + 1.96*0.4) = 30.8. This is the gist of how MCS helps us estimate LIWC scores in the event that transcripts are missing and the actual information unavailable.

The next step is to validate our simulated scores by comparing them with the actual scores in the validation dataset, to see if they are sufficiently close to each other. We take the simplest approach by computing *t*-statistics for the differences between the mean simulated scores and the mean validation dataset scores. Welch’s *t*-tests are used since equal variances cannot be assumed between the simulated and actual scores ([Delacre et al., 2017](#c2.xhtml_re_TNFUK-C002_CIT00004)). The following code will load the validation data (*validation_A.csv*), perform independent samples of Welch’s *t*-tests between the simulated and validation data for each variable, and create bar plots to visualize the results as shown in the bottom half of [Figure 2.3](#c2.xhtml_f2.3).

*   *#perform Welch’s t-test for validation*
*   valid=pd.read_csv(‘validation_A.csv’,index_col=‘Session’)
*   sp.stats.ttest_ind(results_df.Analytic, valid.Analytic, equal_var=False) #Analytic
*   sp.stats.ttest_ind(results_df.Authentic, valid.Authentic, equal_var=False) #Authentic
*   sp.stats.ttest_ind(results_df.Clout, valid.Clout, equal_var=False) #Clout
*   sp.stats.ttest_ind(results_df.Tone, valid.Tone, equal_var=False) #Tone
*   *#join the two dataframes (results_df and valid) to prepare barplots*
*   joint = pd.concat([results_df, valid], axis=0, ignore_index=False)
*   joint['Dataset'] = (len(results_df)*(‘Simulated set’,) + len(valid)*(‘Validation set’,))
*   *#plot simulated and validation set variable means*
*   joint.groupby(‘Dataset’).mean().plot(kind=‘bar’,title=‘Validation (A)’).legend(loc=‘best’)
*   plt.xticks(fontsize=10,rotation=0)
*   plt.yticks(fontsize=10,rotation=0)
*   plt.legend(fontsize=10)

Using α=0.05 as a threshold, none of the four variables showed a significant difference between the simulated and validation means: analytic thinking (t(9)= −1.476, *p*=0.17), clout (t(9)= −0.186, *p*=0.86), authenticity (t(9)= −0.310, *p*=0.76), and emotional tone (t(9)= −0.16, *p*=0.87). This implies that the simulated 40-session scores would be an acceptable replacement for the actual 40-session scores if the first 10 sessions, or first quarter of the dyad’s interaction, are missing. We now analyze and perform the same simple validation procedure for the remaining simulation runs.

For simulation run B shown in [Figure 2.4](#c2.xhtml_f2.4), the second quarter of interaction (sessions 11–20) is ‘missing’ and comprises the validation set. Sessions 1–10 and 21–40 comprise the training set. This time, only three out of four variables: analytic thinking (t(9)= 1.010, *p*=0.34), clout (t(9)= 1.252, *p*=0.24), and authenticity (t(9)= 1.072, *p*=0.31) were not significantly different between the simulated and validation datasets. The simulated emotional tone score was significantly higher than the observed score in the validation dataset (t(9)= 2.93, *p*=0.02), suggesting that MCS provides a less than accurate estimation of the use of emotion words in the event that transcripts of the second quarter of interaction are missing. Estimations of the other three variables are nevertheless satisfactory. We will return to what this contrast in simulation results between and within different ‘missing’ phases implies later on when comparing all five runs side by side.

![Histograms and barplots comparing simulated with real LIWC scores of psychotherapy talk](OEBPS/images/fig2.4.jpg)

[*Figure 2.4*](#c2.xhtml_re_f2.4) Results of simulation run B

[Figure 2.5](#c2.xhtml_f2.5) shows the results of simulation run C, this time with the third quarter (sessions 21–30) as the validation dataset and sessions 1–20 and 31–40 as the training dataset. We obtain the same general result as simulation run B that three out of four variables: clout (t(9)= 0.339, *p*=0.74), authenticity (t(9)= −0.436, *p*=0.67), and emotional tone (t(9)= −1.59, *p*=0.15) were not significantly different between the simulated and validation datasets. This time, however, it was analytic thinking that turned out inaccurate. The simulated analytic thinking score was significantly higher than the observed score in the validation dataset (*t*(9)= 3.213, *p*=0.01).

![Histograms and barplots comparing simulated with real LIWC scores of psychotherapy talk](OEBPS/images/fig2.5.jpg)

[*Figure 2.5*](#c2.xhtml_re_f2.5) Results of simulation run C

[Figure 2.6](#c2.xhtml_f2.6) shows the results of simulation run D with the last quarter (sessions 31–40) as the validation dataset, and sessions 1–30 as the training dataset. Interestingly, the results turned out to be similar to its ‘mirror’ image of simulation run A where the first quarter was missing. None of the four variables showed a significant difference between the simulated and validation means: analytic thinking (t(9)= −1.627, *p*=0.14), clout (t(9)= −1.638, *p*=0.14), authenticity (t(9)= −0.121, *p*=0.91), and emotional tone (t(9)= −0.189, *p*=0.85). This again implies that the simulated 40-session scores would be an acceptable replacement for the actual 40-session scores if the last 10 sessions, or last quarter of the dyad’s interaction, are missing.

![Histograms and barplots comparing simulated with real LIWC scores of psychotherapy talk](OEBPS/images/fig2.6.jpg)

[*Figure 2.6*](#c2.xhtml_re_f2.6) Results of simulation run D

Our final simulation run E ([Figure 2.7](#c2.xhtml_f2.7)) served as a pseudo-control condition where 10 randomly chosen sessions comprised the validation dataset, and the remaining 30 comprised the training dataset. As mentioned earlier, the outcomes would allow us to compare the relative accuracy of MCS for data missing completely at random versus systematically by time. Just two out of four variables turned out to be accurate. While there were no significant differences between the simulated and validation scores for authenticity (t(9)= 0.103, *p*=0.92), and emotional tone (t(9)= 0.689, *p*=0.51), the simulated analytic thinking (t(9)= 3.152, *p*=0.01) and clout scores (t(9)= 4.09, *p*<0.01) were significantly higher than in the validation dataset.

![Histograms and barplots comparing simulated with real LIWC scores of psychotherapy talk](OEBPS/images/fig2.7.jpg)

[*Figure 2.7*](#c2.xhtml_re_f2.7) Results of simulation run E

We will now juxtapose and consider the results of all five simulation runs. This gives us a big picture of the usefulness of MCS in our usage context and the emergent theoretical implications from the model validation process. [Table 2.2](#c2.xhtml_t2.2) summarizes the previously presented results and highlights the (in)accurately simulated variables in each run.

[*Table 2.2*](#c2.xhtml_re_t2.2) Summary of the five simulation runs

| Simulation run | Accurate | Inaccurate |
| --- | --- | --- |
| ATraining: Session 11–40Validation: Session 1–10 | Analytic (*p*=0.17)Clout (*p*=0.86)Authentic (*p*=0.76)Tone (*p*=0.87) | - |
| BTraining: Session 1–10, 21–40Validation: Session 11–20 | Analytic (*p*=0.34)Clout (*p*=0.24)Authentic (*p*=0.31) | Tone (*p*=0.02) |
| CTraining: Session 1–20, 31–40Validation: Session 21–30 | Clout (*p*=0.74)Authentic (*p*=0.67)Tone (*p*=0.15) | Analytic (*p*=0.01) |
| DTraining: Session 1–30Validation: Session 31–40 | Analytic (*p*=0.14)Clout (*p*=0.14)Authentic (*p*=0.91)Tone (*p*=0.85) | - |
| ETraining: 30 random sessionsValidation: 10 random sessions | Authentic (*p*=0.92)Tone (*p*=0.51) | Analytic (*p*=0.01)Clout (*p*<0.01) |

Overall, the MCS performance can be considered satisfactory with 16 out of 20 (80%) accurate variable simulations over five runs. The difference between simulated and validation data was also relatively small in three out of the four inaccurate cases as seen from the respective *p*-values (*p*=0.01 or 0.02). While the demonstration case study is limited to only one dyad and therapy type; nevertheless, it provides encouraging evidence for the usefulness of MCS as a technique to simulate and compensate for missing transcripts. Another important practical advantage of MCS lies with its flexibility and relative ease of use. Key parameters like the sample size and number of simulations can be readily adjusted, and main underlying principles like the law of large numbers and central limit theorem are quite accessible. Future research can build on the present results by reporting simulations with larger datasets, experimenting with quantification schemes other than LIWC, and comparing outcomes across natural parameters like different psychotherapy approaches, therapist versus client language, and so on. Extensions to and evaluations of MCS in similarly sessional discourse contexts, including classroom and social media discourse, would also be welcome contributions.

We now provide a more detailed analysis of how accuracy varies according to where the missing transcripts are along the treatment span. Recall that while the primary purpose of this variation is to obtain a more accurate validation measure by evaluating different parts of the dataset, the analysis below is an attempt to harness its secondary potential by considering its outcomes from a theoretical perspective grounded upon the subject matter, or domain knowledge, at hand. It is far beyond the present scope for us to actually pursue the potential hypotheses that emerge from this analysis, but our main intention is to illustrate how MCS helped us to arrive at them in the first place.

We mentioned earlier that the more accurate a simulated missing phase of treatment is, the least linguistically volatile or ‘surprising’ that phase is likely to be with respect to the rest of the treatment. This is precisely why the remaining 30 sessions would provide an accurate basis for simulating the missing phase. Our results show that simulation runs A and D, corresponding to the first and last quarter of the 40 sessions, were the most accurate. This reflects an intuitive if not (yet) empirically demonstrated point about the nature of psychotherapy talk – that the beginning and end of the treatment span are less likely to witness departures from central tendencies of analytical thinking, clout, authenticity, and emotional tone. In other words, psychoanalysts and clients may follow a fairly standardized or even formulaic interactional routine at both ends, before and after the idiosyncrasies of specific clients come into focus, which gets reflected in the language they use as measured by LIWC summary variables. It would be interesting to investigate this point further with more representative and diverse datasets as suggested above. For the practical purposes of MCS, the results also imply that missing transcripts at both ends can be more reliably compensated for by simulation.

A closer look at the middle portion – simulation runs B and C – reveals further nuances. In B where sessions approaching the midpoint (Session 11–20) are missing, emotional tone was inaccurately simulated while in C where sessions approaching the last quarter (Session 21–30) are missing, analytical thinking was inaccurately simulated. This implies the interesting theoretical hypothesis that the linguistic display of emotionality by psychoanalysts and clients is most volatile, compared to the rest of the sessions, as the therapy progresses toward the halfway point. Such a display is then followed immediately by a phase of volatile display of analytical thinking in the next quarter. Putting all the pieces together, we may theorize, based on our initial observation of this dyad, that a relatively stable beginning and end frames two volatile periods of linguistic display – first in terms of emotions-focused exploration, then in terms of logic-focused exploration. We will not dive into the details here, but the extent to which this linguistic patterning (mis)aligns with the strategic objectives of psychoanalysis across sessions, and exactly how such (mis)alignment is constructed in context, becomes a natural question for discourse analysts and practitioners alike. What we want to highlight instead is how this hypothesis came about as a ‘byproduct’ of applying MCS for a markedly different purpose.

Two final observations could be made in this connection. First, our pseudo-control condition consisting of random ‘missing’ sessions (simulation run E) turned out to perform the worst. This is surprising as it appears to go against the aforementioned assumption that data missing completely at random are least detrimental. Theoretically, it also implies that there is less variability across contiguous session blocks than random session blocks, which further reflects the ‘segmental’ nature of psychotherapy talk. We can again only state this as a potential emergent hypothesis that needs to be investigated more rigorously by using multiple random validation sets, as well as more representative and diverse datasets involving more dyads and therapy approaches. [Chapters 3](#c3.xhtml_c3) and [4](#c4.xhtml_c4) will revisit this segmental nature of therapy from different data analytic and theoretical perspectives. The second observation is that throughout the five runs, where significant differences exist, the simulated scores were always higher than the actual observed scores. There is no direct and intuitive explanation for this, but it points toward a systematic bias ([Nguyen et al., 2016](#c2.xhtml_re_TNFUK-C002_CIT00013)) to be confirmed on other datasets. The possibility that psychotherapy talk consistently manifests a systematic bias in simulated scores would again be an emergent hypothesis of considerable interest.

## Python code used in this chapter

The Python code used throughout the chapter is reproduced in sequence below for readers’ convenience and understanding of how the analysis gradually progresses.

*   *#import Python libraries*
*   import pandas as pd
*   import matplotlib.pyplot as plt
*   import numpy as np
*   import scipy as sp
*   import seaborn as sns

**Birthday paradox (analytic solution)**

*   *#a function to calculate the probability p given n number of people*
*   def probsamebirthday(n):
*   q = 1
*   for i in range(1, n):
*   probability = i / 365
*   q *= (1 - probability)
*   p = 1 - q
*   return(p)
*   *#runs the function for n*=*23\. feel free to change the value of n.*
*   probsamebirthday(23)

**Birthday paradox (numerical solution)**

*   #*fix the random seed to ensure reproducibility*
*   np.random.seed(0)
*   *#a function to check for duplicates in a list of birthdays*
*   def contains_duplicates(X):
*   return len(np.unique(X)) != len(X)
*   *#specify no. of people and trials. feel free to change the values.*
*   n_people=23
*   n_trials=5000
*   *#a for-loop to generate birthdays and calculate the probability for the specified no. of people and trials*
*   list=[]
*   for i in range (0,n_trials):
*   *#loop through the number of trials. For each*, *draw random birthdays for n_people*
*   dates = np.random.choice(range(1,366), size=(n_people))
*   *#use the function above to check for duplicates in each trial*, *appending the result to list*
*   list.append(contains_duplicates(dates))
*   #*calculate the final probability as the fraction of all trials where there are duplicates*
*   probability=len([p for p in list if p == True]) / len(list)
*   print(“With”, n_trials, “trials, probability of at least one shared bday among”,n_people, “people =”, probability)
*   *#a more complex for-loop to track and plot the probability for an increasing number of trials from 0 to n_trials*
*   n_people=23
*   n_trials=5000
*   trial_count = 0
*   shared_birthdays = 0
*   probabilities = []
*   for experiment_index in range(0,n_trials):
*   dates = np.random.choice(range(1,366), size=(n_people))
*   if contains_duplicates(dates):
*   shared_birthdays+=1
*   trial_count += 1
*   probability = shared_birthdays/trial_count
*   probabilities.append(probability)
*   *#plot the outcome (probability) for an increasing number of trials*
*   plt.plot(probabilities)
*   plt.title(“Outcome of” +str(n_trials)+ “trials converging to p=” + str(probabilities[-1]))
*   plt.show()

**Casino roulette simulation**

*   #*fix the random seed to ensure reproducibility*
*   np.random.seed(0)
*   #*a function to calculate winnings per spin*
*   def winnings(x):
*   if x<=55:
*   return -1
*   else:
*   return 1
*   *#specify no. of spins per set and no. of sets. feel free to change the values.*
*   spins=100
*   sets=1000
*   #*a for-loop to spin the wheel*, *calculate and keep track of winnings*
*   list=[]
*   for i in range(0,sets):
*   *#loop through the number of sets and spin the specified number of times*
*   x=np.random.uniform(1,100,spins)
*   *#keep track of spin outcomes in a dataframe*
*   df=pd.DataFrame(data={‘x’:x})
*   #*use the function above to determine amount won per spin*
*   df[‘Winning’]=df[‘x’].apply(winnings)
*   #*sum the amount won for all spins*, *to obtain and record the total winnings per set*
*   list.append([df[‘Winning’].sum()])
*   #*plot the distribution of winnings over all the sets*
*   ax=sns.distplot(list,kde=False)
*   ax.set(xlabel=‘Winnings’, ylabel = ‘No. of sets (‘+str(spins)+’ spins each)’)
*   ax.axvline(x=np.mean(list), color=‘blue’, label=‘Mean’, linestyle=‘dotted’, linewidth=2)
*   ax.legend()
*   plt.title(‘Mean winnings=’ +str(np.mean(list)) + ‘\n St dev winnings=’ +str(np.round(np.std(list),decimals=3)))

**MCS**

*   *#generate random training set*
*   from sklearn.model_selection import train_test_split
*   data=pd.read_csv(‘40_sessions.csv’,index_col=‘Session’)
*   train,test=train_test_split(data,test_size=0.25,random_state=0)
*   train.to_csv(‘train_random.csv’)
*   test.to_csv(‘validation_random.csv’)
*   #*load data*
*   data=pd.read_csv(‘train_A.csv’,index_col=‘Session’)
*   #*calculate parameters for each variable*
*   ana_avg = np.mean(data.Analytic)
*   ana_sd = np.std(data.Analytic)
*   auth_avg = np.mean(data.Authentic)
*   auth_sd = np.std(data.Authentic)
*   clout_avg = np.mean(data.Clout)
*   clout_sd = np.std(data.Clout)
*   tone_avg = np.mean(data.Tone)
*   tone_sd = np.std(data.Tone)
*   *#specify no. of sessions and simulations. feel free to change the values.*
*   num_sessions = 40
*   num_simulations = 5000

**Option 1: Simulation without stratified sampling for variance reduction. More straightforward**

*   *#a for-loop to draw random variable scores for sessions*, *calculate and keep track of the mean scores*
*   np.random.seed(0)
*   allstats=[]
*   for i in range (num_simulations):
*   *#loop through the number of simulations*, *drawing random values for each variable*
*   analytic= np.random.normal(ana_avg, ana_sd, num_sessions)
*   authentic= np.random.normal(auth_avg, auth_sd, num_sessions)
*   clout= np.random.normal(clout_avg, clout_sd, num_sessions)
*   tone= np.random.normal(tone_avg, tone_sd, num_sessions)
*   *#keep track of simulated scores in a dataframe*
*   df=pd.DataFrame(index=range(num_sessions),data={‘Analytic’:analytic, ‘Authentic’:authentic, ‘Clout’:clout, ‘Tone’:tone})
*   *#calculate and store the mean scores* allstats.append([df[‘Analytic’].mean(),df[‘Authentic’].mean(),df[‘Clout’].mean(),df[‘Tone’].mean()])

**Option 2: Simulation with stratified sampling for variance reduction. More complicated**

*   *#Specify number of strata*
*   num_strata = 10
*   #*a for-loop to draw random variable scores for sessions*, *calculate and keep track of the mean scores*
*   np.random.seed(0)
*   allstats=[]
*   for i in range (num_simulations):
*   *#distribute num_sessions evenly along num_strata*
*   L=int(num_sessions/num_strata)
*   *#allocate the probability space 0-1 evenly among the strata*
*   lower_limits=np.arange(0,num_strata)/num_strata
*   upper_limits=np.arange(1, num_strata+1)/num_strata
*   #*generate random numbers that are confined to the allocated probability space within each stratum. each random number represents the cumulative distribution function for a normal distribution*
*   points=np.random.uniform(lower_limits, upper_limits, size=[int(L),num_strata]).T
*   *#create a vector of z-scores*, *each corresponding to the CDF values calculated above*
*   normal_vector=sp.stats.norm.ppf(points)
*   *#For each of the four summary variables*, *generate a vector of normally distributed scores (one score per session) using the normal vector above*
*   analytic_vector=ana_avg+(ana_sd*(normal_vector))
*   analytic_strata_mean=np.mean(analytic_vector, axis=1)
*   analytic=np.mean(analytic_strata_mean)
*   authentic_vector=auth_avg+(auth_sd*(normal_vector))
*   authentic_strata_mean=np.mean(authentic_vector, axis=1)
*   authentic=np.mean(authentic_strata_mean)
*   clout_vector=clout_avg+(clout_sd*(normal_vector))
*   clout_strata_mean=np.mean(clout_vector, axis=1)
*   clout=np.mean(clout_strata_mean)
*   tone_vector=tone_avg+(tone_sd*(normal_vector))
*   tone_strata_mean=np.mean(tone_vector, axis=1)
*   tone=np.mean(tone_strata_mean)
*   *#keep track of simulated scores in a dataframe*
*   df=pd.DataFrame(index=range(num_sessions),data={‘Analytic’:analytic, ‘Authentic’:authentic, ‘Clout’:clout, ‘Tone’:tone})
*   *#calculate and store the mean scores* allstats.append([df[‘Analytic’].mean(),df[‘Authentic’].mean(),df[‘Clout’].mean(),df[‘Tone’].mean()])
*   *#convert to dataframe and summarize final outcomes*
*   results_df=pd.DataFrame.from_records(allstats,columns=[‘Analytic’,‘Authentic’,‘Clout’,‘Tone’])
*   results_df.describe().round(3)
*   *#plot histograms of final outcomes*
*   fig,axes=plt.subplots(2,2)
*   fig.suptitle(‘Simulation (A)’)
*   sns.distplot(results_df.Analytic,kde=False,ax=axes[0,0],axlabel=‘Analytical thinking’)
*   sns.distplot(results_df.Authentic,kde=False,ax=axes[0,1],axlabel=‘Authenticity’)
*   sns.distplot(results_df.Clout,kde=False,ax=axes[1,0],axlabel=‘Clout’)
*   sns.distplot(results_df.Tone,kde=False,ax=axes[1,1],axlabel=‘Emotional tone’)
*   axes[0,0].text(0.5,0.5,f‘M={np.round(np.mean(results_df.Analytic),3)},SD={np.round(np.std(results_df.Analytic),3)}’, ha=“center”, va=“top”,transform=axes[0,0].transAxes)
*   axes[0,1].text(0.5,0.5,f‘M={np.round(np.mean(results_df.Authentic),3)},SD={np.round(np.std(results_df.Authentic),3)}’, ha=“center”, va=“top”,transform=axes[0,1].transAxes)
*   axes[1,0].text(0.5,0.5,f‘M={np.round(np.mean(results_df.Clout),3)},SD={np.round(np.std(results_df.Clout),3)}’, ha=“center”, va=“top”,transform=axes[1,0].transAxes)
*   axes[1,1].text(0.5,0.5,f‘M={np.round(np.mean(results_df.Tone),3)},SD={np.round(np.std(results_df.Tone),3)}’, ha=“center”, va=“top”,transform=axes[1,1].transAxes)
*   *#perform Welch's t-test for validation*
*   valid=pd.read_csv(‘validation_A.csv’,index_col=‘Session’)
*   sp.stats.ttest_ind(results_df.Analytic, valid.Analytic, equal_var=False) #Analytic
*   sp.stats.ttest_ind(results_df.Authentic, valid.Authentic, equal_var=False) #Authentic
*   sp.stats.ttest_ind(results_df.Clout, valid.Clout, equal_var=False) #Clout
*   sp.stats.ttest_ind(results_df.Tone, valid.Tone, equal_var=False) #Tone
*   *#join the two dataframes (results_df and valid) to prepare barplots*
*   joint = pd.concat([results_df, valid], axis=0, ignore_index=False)
*   joint[‘Dataset’] = (len(results_df)*(‘Simulated set’,) + len(valid)*(‘Validation set’,))
*   *#plot simulated and validation set variable means*
*   joint.groupby(‘Dataset’).mean().plot(kind=‘bar’,title=‘Validation (A)’).legend(loc=‘best’)
*   plt.xticks(fontsize=10,rotation=0)
*   plt.yticks(fontsize=10,rotation=0)
*   plt.legend(fontsize=10)

## References

1.  [Borbely, A. F.](#c2.xhtml_TNFUK-C002_CIT00001) (2008). Metaphor and psychoanalysis. In R. W. Gibbs (Ed.), The Cambridge handbook of metaphor and thought (pp. 412–424). Cambridge University Press.
2.  [Caflisch, R. E.](#c2.xhtml_TNFUK-C002_CIT00002) (1998). Monte Carlo and quasi-Monte Carlo methods. Acta Numerica, *7*, 1–49.
3.  [Carsey, T. M.](#c2.xhtml_TNFUK-C002_CIT00003), & Harden, J. J. (2013). Monte Carlo simulation and resampling methods for social science. Sage.
4.  [Delacre, M.](#c2.xhtml_TNFUK-C002_CIT00004), Lakens, D., & Leys, C. (2017). Why psychologists should by default use Welch’s *t*-test instead of student’s *t*-test. International Review of Social Psychology, *30*(1), Article 1\. [https://doi.org/10.5334/irsp.82](https://doi.org/10.5334/irsp.82)
5.  [Eckhardt, R.](#c2.xhtml_TNFUK-C002_CIT00005) (1987). Stan Ulam, John von Neumann, and the Monte Carlo Method. Los Alamos Science, *15,* 131–144 .
6.  [Efron, B.](#c2.xhtml_TNFUK-C002_CIT00006) (1982). The jackknife, the bootstrap and other resampling plans. Society for Industrial and Applied Mathematics. [https://doi.org/10.1137/1.9781611970319](https://doi.org/10.1137/1.9781611970319)
7.  [Graham, J. W.](#c2.xhtml_TNFUK-C002_CIT00007) (2009). Missing data analysis: Making it work in the real world. Annual Review of Psychology, *60*(1), 549–576\. [https://doi.org/10.1146/annurev.psych.58.110405.085530](https://doi.org/10.1146/annurev.psych.58.110405.085530)
8.  [Kang, H.](#c2.xhtml_TNFUK-C002_CIT00008) (2013). The prevention and handling of the missing data. Korean Journal of Anesthesiology, *64*(5), 402–406.
9.  [Kramer, G. P.](#c2.xhtml_TNFUK-C002_CIT00009), Bernstein, D. A., & Phares, V. (2008). Introduction to clinical psychology (7th ed.). Pearson.
10.  [Kroese, D. P.](#c2.xhtml_TNFUK-C002_CIT00010), Brereton, T., Taimre, T., & Botev, Z. I. (2014). Why the Monte Carlo method is so important today. Wiley Interdisciplinary Reviews: Computational Statistics, *6*(6), 386–392.
11.  [Mayer, D. G.](#c2.xhtml_TNFUK-C002_CIT00011), & Butler, D. G. (1993). Statistical validation. Ecological Modelling, *68*(1), 21–32\. [https://doi.org/10.1016/0304-3800(93)90105-2](https://doi.org/10.1016/0304-3800(93)90105-2)
12.  [Metropolis, N.](#c2.xhtml_TNFUK-C002_CIT00012) (1987). The beginning of the Monte Carlo method. Los Alamos Science, 15, 125–131.
13.  [Nguyen, H.](#c2.xhtml_TNFUK-C002_CIT00013), Mehrotra, R., & Sharma, A. (2016). Correcting for systematic biases in GCM simulations in the frequency domain. Journal of Hydrology, *538*, 117–126\. [https://doi.org/10.1016/j.jhydrol.2016.04.018](https://doi.org/10.1016/j.jhydrol.2016.04.018)
14.  [Owen, A.](#c2.xhtml_TNFUK-C002_CIT00014), & Glynn, P. W. (Eds.). (2018). Monte Carlo and quasi-Monte Carlo methods. Springer.
15.  [Qiu, H.](#c2.xhtml_TNFUK-C002_CIT00015), & Tay, D. (2023). A mixed-method comparison of therapist and client language across four therapeutic approaches. Journal of Constructivist Psychology, *36*(3), 337–360\. [https://doi.org/10.1080/10720537.2021.2021570](https://doi.org/10.1080/10720537.2021.2021570)
16.  [Rizzuto, A. M.](#c2.xhtml_TNFUK-C002_CIT00016) (1993). First person personal pronouns and their psychic referents. International Journal of Psychoanalysis, *74*(3), 535–546.
17.  [Rubin, D. B.](#c2.xhtml_TNFUK-C002_CIT00017) (1976). Inference and missing data. Biometrika, *63*(3), 581–592.
18.  [Schafer, J. L.](#c2.xhtml_TNFUK-C002_CIT00018), & Graham, J. W. (2002). Missing data: Our view of the state of the art. Psychological Methods, *7*(2), 147–177.
19.  [Tausczik, Y. R.](#c2.xhtml_TNFUK-C002_CIT00019), & Pennebaker, J. W. (2010). The psychological meaning of words: LIWC and computerized text analysis methods. Journal of Language and Social Psychology, *29*(1), 24–54.
20.  [Tay, D.](#c2.xhtml_TNFUK-C002_CIT00020) (2020). A computerized text and cluster analysis approach to psychotherapy talk. Language and Psychoanalysis, *9*(1), 1–22.
21.  [Tay, D.](#c2.xhtml_TNFUK-C002_CIT00021) (2022). Navigating the realities of metaphor and psychotherapy research. Cambridge University Press.

# 3 Cluster analysis

DOI: [10.4324/9781003360292-3](https://doi.org/10.4324/9781003360292-3)

## Introduction to cluster analysis: Creating groups for objects

A key objective in many data analytic scenarios is to assign objects into natural groups for further interpretation and analysis. Such objects can range from human beings to countries to texts, or anything else with measurable properties. The task is straightforward if both the groups and grouping criteria are already well defined, so we just need to assign objects based on how their properties fit the criteria. Less straightforward is when the groups are already well defined, but how the properties fit the criteria remains implicit. We might then want to find out why or how the objects end up in their groups – in other words, whether there is some stable relationship that can predict group membership based on object properties. A discourse analytic example is the metonymic versus non-metonymic use of national capital names in news articles, as in ‘Beijing made a general investigation into …’ (metonymic) versus ‘In a supermarket in Beijing …’ (non-metonymic) ([Zhang et al., 2011](#c3.xhtml_re_TNFUK-C003_CIT00051)). The group in which each usage falls is relatively apparent (metonymy versus non-metonymy), but the lexico-grammatical, discourse, and contextual features underpinning each usage that might predict whether it ends up as (non)-metonymic are not. The task of investigating relationships between observable properties and existing group labels is generally known as *supervised* machine learning. We ‘supervise’ the computer by giving it a list of object properties and corresponding group labels, the machine models/’learns’ statistically reliable relationships between them, and can then proceed to predict the group membership of new objects. Another example mentioned in [Chapter 1](#c1.xhtml_c1) is the not always obvious relationship between the language of product reviews and their sentiment category – positive, negative, or neutral. Common techniques for supervised machine learning include logistic regression, which we will revisit later in the chapter, and *k*-nearest neighbors classification, the subject matter of the next chapter.

Even less straightforward are cases where neither the groups nor grouping criteria are well defined. Instead, we simply have a list of objects with their observed/measured properties and want to figure out sensible or natural ways to group them that would be meaningful in that particular context. Staying with our product reviews, instead of predicting (well-defined) sentiments, we may instead want to see if/how the 100,000 customer reviewers can somehow be grouped based on their language use. Neither the grouping criteria of language patterns nor the groups themselves are well defined in this case. If we are successful in discerning these language-usage groups, they might be usefully compared with well-defined groupings like age, gender, etc. for insights. Similarly, we might have a database of 100,000 customers and their product browsing and purchasing statistics and want to find out if there is a way to group them based on these statistics. Specific marketing strategies could then be formulated to target each distinct group. The discovery of patterns among objects without group labels is generally known as *unsupervised* machine learning, since we provide the machine with no input or ‘right answers’ other than the objects and their properties. Unsupervised machine learning is thus often used to uncover previously unknown relationships, or similarities, between the objects of interest. One of the most common unsupervised machine learning techniques is cluster analysis, the subject matter of this chapter.

Cluster analysis, or clustering, is the task of grouping objects based on their properties such that objects ending up in the same group (or cluster) are maximally similar to one another, and maximally dissimilar to objects in other clusters. This definition implies that clustering is an *optimization* procedure to provide the most effective solution (in this case, groupings) with available information, rather than an objectively ‘correct’ solution. In other words, it is up to the analyst to interpret what the groups mean, in a specific context of application. The many diverse applications of cluster analysis include the aforementioned marketing, in biology to derive taxonomies, and in recommendation engines to group and recommend similar products.

There are many clustering algorithms that differ on key parameters like how (dis)similarity is defined and what constitutes a cluster ([Rodriguez et al., 2019](#c3.xhtml_re_TNFUK-C003_CIT00033)). The two major types are *hierarchical* and *non-hierarchical*. As the name implies, the outcome of hierarchical clustering (also called the *clustering solution*) is a hierarchy of clusters where two or more lower-level clusters, each with their own objects, also belong to a higher-level cluster at a ‘cruder’ level of similarity. The eventual number of clusters in the dataset thus needs to be interpreted by the analyst based on a ‘cut-off’ point in the hierarchy. There are, in turn, two subtypes of hierarchical clustering: *divisive* and *agglomerative.* The former starts by putting all objects in a single cluster and iteratively divides this into smaller clusters, in a top-down manner down the hierarchy. The latter starts with each object forming its own cluster, and iteratively merges them into larger clusters in a bottom-up manner, up the hierarchy until one giant cluster remains. Each approach has its pros and cons, but agglomerative hierarchical clustering (AHC) appears to be more commonly used due to its lower computational cost ([Roux, 2018](#c3.xhtml_re_TNFUK-C003_CIT00035)). A comprehensive machine learning project will in any case likely involve applying and comparing the outcomes of different approaches. The second major type, *non-hierarchical* clustering, does not produce clusters ordered in a hierarchy. Instead, the number of clusters and objects that end up in each are based on optimizing an overall evaluation criterion (more on this later), and there is no determined relationship between the clusters. The eventual number of clusters also does not require interpretation. It is an explicitly stated optimal outcome, and analysts can, in fact, specify the number of clusters desired beforehand. Changing the number of clusters from its optimal value to something else may make the clustering solution less optimal, but it is useful in some contexts where a fixed number of groups is required. The most common example of non-hierarchical clustering is *k*-means clustering, where *k* stands for the number of clusters. This is our chosen technique for this chapter.

As with [Chapter 2](#c2.xhtml_c2), we will now use an example to introduce and compare the logic and processes of AHC and *k-*means clustering – two key representatives of hierarchical and non-hierarchical algorithms, respectively. Since the start of the COVID-19 pandemic, all kinds of statistics have been gathered and analyzed in various ways to compare countries/regions. We will use a sample dataset of just 60 countries/regions and four properties: GDP per capita (as an indicator of economic well-being), life expectancy (as an indicator of health status), COVID cases per million, and COVID-related deaths per million as of the end of 2020\. We want to use cluster analysis to put the countries/regions into groups based on their overall similarity across the four properties/variables. These groups are meaningful (only) in this specific context of seeing which places share similar economic, health, and COVID profiles.

### Agglomerative hierarchical clustering (AHC)

We first demonstrate AHC. After importing the relevant libraries and dataset in Python, most notably the *SciPy* library for AHC, the first step is to *standardize* our four properties by subtracting each value by the mean and dividing by the standard deviation across the 60 countries/regions. This scales the whole dataset to zero mean and unit variance, and will improve clustering outcomes when the properties are measured with different scales like the present case. We can import the StandardScaler feature from the *scikit-learn* library to do this. The code below implements all the above. Note that there are other techniques like *normalization* and *mean-centering* aimed at improving outcomes when the properties have different scales, but a detailed discussion is beyond the present scope.

*   *#import Python libraries*
*   import matplotlib.pyplot as plt
*   import pandas as pd
*   import numpy as np
*   import scipy.cluster.hierarchy as shc
*   from sklearn.preprocessing import StandardScaler
*   from scipy.cluster.hierarchy import linkage, dendrogram, cophenet
*   from scipy.spatial.distance import pdist
*   #*import dataset*
*   data = pd.read_csv(‘covid.csv’, index_col=‘Country’)
*   *#scale data to zero mean and unit variance*
*   scaler=StandardScaler()
*   data=pd.DataFrame(scaler.fit_transform(data),columns=data.columns,index=data.index)

We are now ready to perform AHC. Recall that this means starting with as many clusters as objects (i.e., our countries/regions), and iteratively merge neighboring objects into larger clusters until one giant cluster remains. The algorithm decides what to merge based on the similarity or ‘distance’ between objects, as well as the ‘linkage measure’ (similar to distance) between the resulting clusters. One could argue that the usefulness of clustering critically depends on the extent to which spatial distance is the best criterion for similarity in the context of application. In any case, the different ways to define and measure these distances will not be detailed here (see [Yim & Ramdeen, 2015](#c3.xhtml_re_TNFUK-C003_CIT00049)). We will opt for the most widely used Euclidean distance and Ward’s linkage, respectively. In so doing, we conceptualize objects as points in a Euclidean space where each property/variable defines a dimension, and the values determine the object positions. This is why the standardization of scores above is important to prevent variables with larger scales from distorting the positions. The following code will generate a *dendrogram* ([Figure 3.1](#c3.xhtml_f3.1)), the standard visualization of an AHC clustering solution.

![A dendrogram showing the cluster membership of countries after AHC with COVID-19 data](OEBPS/images/fig3.1.jpg)

[*Figure 3.1*](#c3.xhtml_re_f3.1) Outcome of AHC on COVID-19 data

*   #*generate dendrogram*
*   plt.title(“COVID-19 dendrogram”,fontsize=25)
*   plt.xticks(fontsize=25)
*   plt.yticks(fontsize=25)
*   plt.ylabel(‘Distance’,fontsize=25)
*   plt.xlabel(‘Country/region’,fontsize=25)
*   dend = dendrogram(linkage(data, metric=‘euclidean’,method=‘ward’),orientation=‘top’, leaf_rotation=80,leaf_font_size=25,labels=data.index,color_threshold=10)
*   plt.show()

The code contains typical cosmetic settings like fontsizes, orientation, and rotation angle of the labels that can all be experimented with. Besides these, the three most critical settings are the distance metric, linkage measure method (set to Euclidean and Ward, respectively), and *color_threshold.* This tells Python the aforementioned arbitrary cut-off point at which to determine the final number of clusters, whereupon each cluster will be colored differently. The setting of 10 means any split in the hierarchy below the Euclidean distance value of 10 will be counted as a cluster. This will be apparent in [Figure 3.1](#c3.xhtml_f3.1).

The dendrogram indicates three distinct clusters at our chosen threshold. The visual interpretation should be quite intuitive – for example, Zambia and Ghana (far left) are more similar to each other than Indonesia (far right of cluster one), but all three are more similar to one another than anywhere else outside cluster one. Also, cluster three terminates higher up the hierarchy, indicating that the level of similarity among its members is the lowest among the three clusters – vice versa for cluster two. It is up to readers to evaluate whether the clustering solution ‘makes sense’ with reference to their real-world knowledge. As a statistical evaluation, we can calculate and show the *cophenetic correlation coefficient* ([Sokal & Rohlf, 1962](#c3.xhtml_re_TNFUK-C003_CIT00039)) with the following code. It is a measure of how well correlated the distances between objects in the dendrogram are to their original unmodeled distances. The closer the coefficient is to one, the better the clustering solution is. The current value of 0.631 is adequate.

*   *#calculate cophenetic correlation coefficient*
*   c, coph_dist = cophenet(shc.linkage(data,method=‘ward’,metric=‘euclidean’), pdist(data))
*   c

### *k*-means clustering

We will now demonstrate *k*-means clustering on the same dataset. Just like AHC, *k*-means conceptualizes objects as points in a Euclidean space with as many dimensions as properties, and object positions fixed by these properties. It does not, however, form a hierarchy of clusters through iterative merging/splitting. Instead, it identifies ‘cluster centroids’, which are also points in the same Euclidean space, and allocates each object to its nearest centroid. These centroids and their allocated objects comprise the eventual clusters. The evaluation criterion mentioned above for optimal allocation is intuitive: to find the optimal number of clusters, and their centroid positions, so that the overall distance between them and the objects is minimized. We can understand it as minimizing the ‘error’ of the clustering solution since a smaller distance implies that the objects within each cluster show greater similarity. This overall distance is known as *distortion* or *inertia*, depending on how it is calculated. Distortion is the average of the Euclidean squared distances, while inertia is the sum.

How does the optimization process work? The algorithm starts by randomly initiating a specified *k* number of cluster centroids and then assigning each object to its nearest cluster. This random initial solution is, of course, very unlikely to be optimal. The next step then computes the mean values of all object properties within each cluster. These mean values define a new mean position in the Euclidean space that more accurately represents these objects, compared to the initial random position. The new mean position then serves as an ‘updated’ cluster centroid, and all objects are again reassigned to the nearest updated centroid. The process repeats itself, each cycle moving gradually towards more refined cluster centroids, until there is no further change in cluster centroid allocation. Readers should now see why the algorithm is called *k*-means, since we are working with *k* number of mean positions. The finalized cluster centroids and their member objects are the final outcomes of *k*-means clustering.

Readers might already spot an important point here. By definition, having more cluster centroids would reduce the overall distance because there are more ‘options’ for objects to latch onto. If the objective is to minimize this distance, why not have as many objects as centroids (as with the starting point of AHC) such that the distance is perfectly zero? While mathematically sound, having one object per cluster obviously defeats the analytical purpose of clustering. Various approaches have therefore been developed to help the analyst select the *optimal* value of *k*, or the optimal number of clusters ([Kodinariya & Makwana, 2013](#c3.xhtml_re_TNFUK-C003_CIT00024)). In general, parameters like *k* that are set prior to the machine-learning process rather than learnt from the data are known as *hyperparameters.* A common approach suggests that the optimal number of clusters is the point at which adding another cluster no longer produces a noteworthy decrease in distortion/inertia, and hence does not compensate for the corresponding loss in parsimony. This is colloquially known as the *elbow method*, and will be demonstrated below. Another approach is *silhouette analysis*, which evaluates how well objects are matched to their assigned cluster. This is done by comparing the average distance between each object and all other objects in its cluster, with the average distance between each object and all other objects in the nearest neighboring cluster. The optimal *k* is that which leads to the clustering solution with the highest average silhouette score across all objects. We will see in the upcoming case study that we can begin the analysis by first determining this optimal number, and then specifying it as *k* for the algorithm described in the paragraph above.

[Figure 3.2](#c3.xhtml_f3.2) is a 2D-scatterplot showing the outcome of *k-*means clustering on our COVID dataset. In most practical cases there is a need to reduce the original higher dimensional Euclidean space (four dimensions in our case, corresponding to four variables) into two dimensions via principal components analysis. This comes with some inevitable information loss but is necessary because it is impossible to visualize four dimensions. For brevity, the Python code for implementing and visualizing *k*-means clustering will be provided later in the chapter when discussing our case study.

![A scatterplot showing the cluster membership of countries after k-means clustering with COVID-19 data](OEBPS/images/fig3.2.jpg)

[*Figure 3.2*](#c3.xhtml_re_f3.2) Outcome of *k*-means clustering on COVID-19 data

The optimal number of clusters was determined to be three, and each cluster and its member objects are represented with a different color. Objects are also text annotated. X marks the spot as they say, so the three big crosses mark the positions of the three final cluster centroids. We can see that object allocation in this case is quite unproblematic because most countries/locations are unambiguously closest to one of them. Our *k*-means clustering solution turns out to be very close to the AHC solution above despite the very different algorithms. Out of 60, only Ireland and Taiwan end up in different groups each time. It turns out that comparing the outcomes of different algorithms, instead of or in addition to the train-test approach in [Chapter 2](#c2.xhtml_c2), is another possible approach to validating data analytic modeling results. We will discuss model validation in more detail in our upcoming case study. The algorithm of choice will be *k*-means clustering – as seen in its comparison with AHC in our COVID example, the generation of relatively unambiguous group memberships is a strong practical advantage in our discourse analytic context of application.

## Case study: Measuring linguistic (a)synchrony between therapists and clients

The notion of interpersonal and linguistic (a)synchrony was briefly outlined in [Chapter 1](#c1.xhtml_c1). To recall, interpersonal synchrony is the alignment of neural, perceptual, affective, physiological, and behavioral responses during social interaction ([Semin & Cacioppo, 2008](#c3.xhtml_re_TNFUK-C003_CIT00038)). It is linked to positive evaluations of teacher-student ([Bernieri, 1988](#c3.xhtml_re_TNFUK-C003_CIT00005)) and spousal relationships ([Julien et al., 2000](#c3.xhtml_re_TNFUK-C003_CIT00023)), and claimed to promote cooperative behavior, affiliation, and compassion ([Hove & Risen, 2009](#c3.xhtml_re_TNFUK-C003_CIT00021); [Valdesolo & DeSteno, 2011](#c3.xhtml_re_TNFUK-C003_CIT00046)). Psychotherapy is a highly relevant context to investigate interpersonal synchrony as therapists interact with clients to help them modify behaviors, cognitions, and emotions ([Norcross, 1990](#c3.xhtml_re_TNFUK-C003_CIT00029)). Synchronous processes may strengthen the therapeutic alliance and lead to more positive treatment outcomes ([Ardito & Rabellino, 2011](#c3.xhtml_re_TNFUK-C003_CIT00003)). [Koole and Tschacher (2016)](#c3.xhtml_re_TNFUK-C003_CIT00025) outline three interlinked levels of synchronous processes that occur in psychotherapy. These are perceptual-motor processes like movement, facial expressions, and gestures, complex cognitive processes like memory and language, and emotion regulation.

The key role of language in psychotherapy has led to considerable interest in linguistic synchrony as a distinct component of interpersonal synchrony. At its most general level, therapists and clients attain synchrony by developing shared mental representations or a “common language” through “mutual adaptation to another’s linguistic behaviors” ([Koole & Tschacher, 2016](#c3.xhtml_re_TNFUK-C003_CIT00025), p. 7). We could define (and measure) linguistic (a)synchrony as the extent to which their linguistic choices (mis)align across the treatment span. Existing approaches to this task, however, tend to be polarized along the usual qualitative-quantitative divide and focus on disparate levels and units of analysis. The influential Interactive Alignment Model ([Pickering & Garrod, 2004](#c3.xhtml_re_TNFUK-C003_CIT00032)) synthesizes previous work ([Brennan & Clark, 1996](#c3.xhtml_re_TNFUK-C003_CIT00007); [Sacks et al., 1974](#c3.xhtml_re_TNFUK-C003_CIT00036); [Zwaan & Radvansky, 1998](#c3.xhtml_re_TNFUK-C003_CIT00052)) to provide a cognitive account of linguistic synchrony. The main idea is that speakers in natural dialogue prime each other to develop aligned representations across phonological, syntactic, semantic, and situational levels. Each level has its own monitoring and repair mechanisms, and alignment at one level reinforces other levels to enhance the overall perception of synchrony. Since this process is assumed to be primitive and unconscious, the model is less able to account for complexities like higher-order communication strategies, deliberate attempts to (mis)align with each other, and other context-specific features emergent in spontaneous interaction. Psychotherapy is seldom discussed in this model but is a case where we would precisely expect to see such complexities ([Anderson & Goolishian, 1988](#c3.xhtml_re_TNFUK-C003_CIT00001)). Elsewhere, communication and language researchers consider these complexities to be of primary interest. Communication Accommodation Theory ([Giles, 2016](#c3.xhtml_re_TNFUK-C003_CIT00017)), for example, claims that our interactions are consciously motivated by their perceived social consequences. People linguistically (mis)align/(a)synchronize with one another to highlight or downplay differences as desired. This has been demonstrated by linguistic analyses in settings like intercultural language education ([Dörnyei & Csizér, 2005](#c3.xhtml_re_TNFUK-C003_CIT00010)), law enforcement ([Giles et al., 2006](#c3.xhtml_re_TNFUK-C003_CIT00018)), and, in fact, psychotherapy ([Ferrara, 1991](#c3.xhtml_re_TNFUK-C003_CIT00013), [1994](#c3.xhtml_re_TNFUK-C003_CIT00014)). As noted in [Chapter 1](#c1.xhtml_c1), Ferrara ([1994](#c3.xhtml_re_TNFUK-C003_CIT00014), p. 5) observes that therapists and clients use the core strategies of ‘repetition’ and ‘contiguity’ to construct meaning in accommodative ways, “taking up portions of the other’s speech to interweave with their own”. Another leading approach to psychotherapy talk is conversation analysis, which focuses on the turn-by-turn architecture of dialogue ([Peräkylä et al., 2011](#c3.xhtml_re_TNFUK-C003_CIT00031); [Weiste & Peräkylä, 2013](#c3.xhtml_re_TNFUK-C003_CIT00048)). Although the term ‘synchrony’ is not often used, it coheres with the main idea that therapeutic processes are tied to sequences of therapist–client interaction, and the quality of these sequential relations reflects the extent of synchrony. The general idea of (a)synchrony as linguistic (mis)alignment is also apparent in related research like the act of ‘wordsmithing’ in counseling ([Strong, 2006](#c3.xhtml_re_TNFUK-C003_CIT00041)), the strategic communication of risks ([Sarangi et al., 2003](#c3.xhtml_re_TNFUK-C003_CIT00037)), and the co-construction of figurative language by therapists and clients ([Kopp, 1995](#c3.xhtml_re_TNFUK-C003_CIT00026); [Tay, 2016](#c3.xhtml_re_TNFUK-C003_CIT00042), [2021b](#c3.xhtml_re_TNFUK-C003_CIT00044)).

The above work mostly employs nuanced qualitative analysis of ‘localized’ linguistic units or ‘isolated snapshots’ ([Brown et al., 1996](#c3.xhtml_re_TNFUK-C003_CIT00008)) like a single conversational turn or topic. An inevitable tradeoff is the inability to depict (a)synchrony at higher and perhaps more natural levels. Like the rest of this book, we draw attention to the prime example of the institutionalized sessional level. It was explained in [Chapter 1](#c1.xhtml_c1) that sessions are likely to be more intuitive, concretely experienced, and recallable than single turns or topics. Despite this, there is little work on linguistic (a)synchrony at sessional level, in large part because it is hard to analyze entire sessions in a nuanced yet reliable way. Complementary quantitative methods are required for this. Computational techniques to analyze natural language offer potential solutions. On the unconscious-versus-strategic alignment debate described above, computational evidence suggests that “alignment is not a completely automatic process but rather one of many discourse strategies that speakers use to achieve their conversational goals” ([Doyle & Frank, 2016](#c3.xhtml_re_TNFUK-C003_CIT00011)). Furthermore, due to the relative concreteness of words over other grammatical levels ([Gries, 2005](#c3.xhtml_re_TNFUK-C003_CIT00019); [Healey et al., 2014](#c3.xhtml_re_TNFUK-C003_CIT00020)), there is a general preference for quantification at word level at least for the English language. Two general types of synchrony measures have been proposed: distributional and conditional. Distributional measures include the Zelig Quotient ([Jones et al., 2014](#c3.xhtml_re_TNFUK-C003_CIT00022)) and Linguistic Style Matching ([Niederhoffer & Pennebaker, 2002](#c3.xhtml_re_TNFUK-C003_CIT00028)), which determine linguistic (dis)similarity between independent units of analysis. Conditional measures like Local Linguistic Alignment ([Fusaroli et al., 2012](#c3.xhtml_re_TNFUK-C003_CIT00016)) focus instead on the relationship between adjacent units – somewhat in the vein of conversation analysis. Both types are complementary because distributional measures show global similarity but not necessarily the contextual qualities of alignment, and vice versa for conditional measures. They represent two kinds of interpretative logic that are seldom applied together – as our case study will show, quantitative determination of linguistic (a)synchrony using cluster analysis on sessional LIWC variable scores, which is a distributional measure, can be supported by qualitative investigation of how such (a)synchrony is played out in context. Also noteworthy is that recent work emphasizes the importance of function or grammatical words. The main reason is that while content words are often tied to arbitrarily changing topics, grammatical words are more context-invariant and thus more revealing of speakers’ interactional styles ([Doyle & Frank, 2016](#c3.xhtml_re_TNFUK-C003_CIT00011)). This explains our current choice of LIWC variable scores, which relies heavily on grammatical categories to measure the socio-psychological dimensions of language. Following the same structure as [Chapter 2](#c2.xhtml_c2), our case study will now be presented in stepwise fashion, including computing LIWC variable scores, *k*-means clustering with model validation to group sessions as a basis for measuring synchrony, validating the clustering solutions, and qualitative analysis of how synchrony is co-constructed in context. Note that most parts of this case study were also reported in [Tay and Qiu (2022)](#c3.xhtml_re_TNFUK-C003_CIT00045) but without instruction on how to implement the steps in Python.

### Step 1: Data and LIWC scoring

The first step is similar to [Chapter 2](#c2.xhtml_c2) where LIWC summary variable scores are computed for the dataset at hand. The present approach applies *k*-means clustering to measure linguistic (a)synchrony on a sessional and dyadic basis. In other words, each therapist–client dyad receives a synchrony score over the number of sessions conducted, which can be compared between dyads and therapy approaches. To illustrate such a comparison, our dataset comprises three dyads A to C. A is a psychoanalysis dyad with 15 sessions (74,697 words), B is a cognitive-behavioral therapy dyad with 14 sessions (68,812 words), and C is a humanistic therapy dyad with 20 sessions (101,044 words). The dyads were selected to maximize comparability as all three clients shared broadly similar demographics and presenting conditions. All were heterosexual white American females in their early to late twenties diagnosed with anxiety disorder and depression, reporting relationship issues with their parents/spouse/partner. Given the inevitably unique nature of each dyad, the present dataset can only illustrate but not represent the therapy types. This again underlines the case study–oriented nature of the present approach – it could be applied to larger datasets to make stronger claims about therapy types if desired, as well as more limited ones for purposes like therapists’ self-monitoring and reflection.

Instead of computing LIWC scores for each session transcript as in [Chapter 2](#c2.xhtml_c2), here we first split each transcript into therapist and client-only language. These will be called ‘sub-transcripts’. For example, dyad A will have 30 sub-transcripts labeled T[1] to T[15] and C[1] to C[15], each with its four LIWC summary variable scores as defining properties. [Table 3.1](#c3.xhtml_t3.1) shows the scores for all three dyads. The sub-transcripts will be the objects to undergo clustering, one dyad at a time. The basic logic is that for each session *x*, if sub-transcripts T*[x]* and C*[x]* fall into the same cluster, then session *x* is considered synchronized. Otherwise, session *x* is asynchronized. This is because therapist and client language within the same session ought to be more similar to each other than they are to other sessions, if we want to claim that session as synchronized. Applying *k*-means clustering would therefore yield the following concrete outcomes: (1) which sessions across the treatment span are (a)synchronized, (2) the percentage of synchronized versus asynchronized sessions as an overall measure of the dyad, and (3) the distribution pattern of (a)synchrony across time. Each outcome can be further (qualitatively) examined using the actual transcripts in context. Readers are again reminded that our LIWC multivariate profile can be replaced by any other desired quantification scheme without affecting the logic and process of *k*-means clustering.

[*Table 3.1*](#c3.xhtml_re_t3.1) Summary variable scores for dyads A–C

| Session | Dyad A (Psychoanalysis) | Dyad B (CBT) | Dyad C (Humanistic) |
| --- | --- | --- | --- |
| Ana | Cl | Auth | Tone | Ana | Cl | Auth | Tone | Ana | Cl | Auth | Tone |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C1 | 12.62 | 41.26 | 63.11 | 67.58 | 7.2 | 11.6 | 95.16 | 59.63 | 8.31 | 20.79 | 83.95 | 30.48 |
| C2 | 17.73 | 21.95 | 69.21 | 60.4 | 4.59 | 14.94 | 92.75 | 60.95 | 9.76 | 17.3 | 84.89 | 39.14 |
| C3 | 35.24 | 20.39 | 80.5 | 66.26 | 8.49 | 15.99 | 92.94 | 51.18 | 12.23 | 34.34 | 77.4 | 37.81 |
| C4 | 30.8 | 25.32 | 68.91 | 40.86 | 6.76 | 16.41 | 88.04 | 50.45 | 5.99 | 12.05 | 89.67 | 33.92 |
| C5 | 10.08 | 14.08 | 69.39 | 66.7 | 5.26 | 19.92 | 83.7 | 81.93 | 7.8 | 23.77 | 84.25 | 52.62 |
| C6 | 19.74 | 35.59 | 69.84 | 50.09 | 4.23 | 38.41 | 73.35 | 34.36 | 6.86 | 15.47 | 84.35 | 28.09 |
| C7 | 21.73 | 42.54 | 72.59 | 49.84 | 5.38 | 9.82 | 92.72 | 41.34 | 10.71 | 14.55 | 84.31 | 42.98 |
| C8 | 15.09 | 51.7 | 28.18 | 42.92 | 1.89 | 8.74 | 97.23 | 48.31 | 13.8 | 16.09 | 89.81 | 56.77 |
| C9 | 20.46 | 14.71 | 87.51 | 49.69 | 5.35 | 20.47 | 92.83 | 50.54 | 7.4 | 19 | 80.6 | 33.32 |
| C10 | 10.43 | 32.1 | 67.85 | 50.33 | 3.22 | 20.56 | 85.43 | 44.17 | 8.4 | 20.27 | 76.16 | 27.55 |
| C11 | 17.74 | 32.18 | 67.41 | 77.29 | 5.08 | 8.66 | 95.22 | 75.85 | 12.11 | 12.48 | 84.71 | 64.38 |
| C12 | 11.08 | 18.31 | 86.55 | 67.23 | 6.09 | 16.98 | 86.3 | 43.6 | 9 | 13.76 | 89.37 | 35.98 |
| C13 | 17.27 | 25.92 | 56.74 | 75.06 | 5.75 | 32.15 | 76.13 | 64.51 | 8.1 | 32.02 | 73.69 | 31.32 |
| C14 | 21.27 | 15.99 | 87.01 | 56.85 | 6.27 | 18.84 | 85.88 | 78.6 | 10.38 | 10.52 | 96.12 | 36.5 |
| C15 | 29.99 | 37.22 | 52.08 | 41.54 |  | 9.93 | 24.98 | 89.52 | 34.03 |
| C16 |  | 16.14 | 22.22 | 85.27 | 40.3 |
| C17 | 13.69 | 38.62 | 65.02 | 28.35 |
| C18 | 8.72 | 21.52 | 84.27 | 34.38 |
| C19 | 9.96 | 25.35 | 90.8 | 61.12 |
| C20 | 10.09 | 11.12 | 92.02 | 41 |
| T1 | 33.45 | 73.58 | 72.27 | 43.14 | 15.4 | 90.23 | 50.24 | 58.7 | 9.33 | 84.32 | 53.22 | 45.87 |
| T2 | 7.39 | 69.04 | 69 | 72.32 | 11.88 | 92.89 | 51.82 | 62.78 | 10.82 | 71.38 | 50.59 | 41.91 |
| T3 | 9.49 | 60.35 | 66.71 | 42.41 | 17.9 | 88.02 | 54.4 | 64.12 | 14.26 | 60.8 | 59.47 | 34.18 |
| T4 | 20.15 | 65.65 | 50.19 | 22.31 | 16.87 | 93.37 | 46.92 | 61.21 | 3.63 | 46.31 | 68.51 | 46.11 |
| T5 | 21.73 | 61.72 | 50.61 | 58.63 | 9.17 | 94.7 | 47.28 | 74.81 | 4.78 | 68.84 | 55.12 | 30.38 |
| T6 | 18.49 | 55.65 | 59.94 | 30.12 | 15.01 | 91.05 | 44.97 | 74.45 | 5.17 | 69.12 | 70.92 | 35.67 |
| T7 | 20.23 | 71.69 | 56.41 | 31.35 | 11.37 | 87.56 | 59.66 | 46.79 | 8.82 | 50.61 | 76.79 | 42.31 |
| T8 | 11.39 | 63.4 | 24.98 | 28.62 | 12.74 | 90.6 | 57.11 | 72.19 | 20.29 | 67.18 | 66.65 | 50.7 |
| T9 | 30.32 | 67.62 | 67.4 | 68.9 | 17.91 | 88.03 | 40.12 | 51.58 | 5.65 | 47.84 | 78.43 | 43.22 |
| T10 | 21.96 | 34.07 | 73.84 | 49.06 | 12.06 | 90.37 | 39.1 | 58.91 | 9.7 | 73.77 | 66.41 | 37.37 |
| T11 | 15.17 | 48.14 | 65 | 85.53 | 19.2 | 92.56 | 56.03 | 75.48 | 2.54 | 43.82 | 85.18 | 51.45 |
| T12 | 13.79 | 68.94 | 86.4 | 91.04 | 16.37 | 92.4 | 48.83 | 74.9 | 7.23 | 45.65 | 84.16 | 30.59 |
| T13 | 19.69 | 64.82 | 75.53 | 44.51 | 15.69 | 80.49 | 60.4 | 65.98 | 8.09 | 62.79 | 72.3 | 28.49 |
| T14 | 38.33 | 80.23 | 73.1 | 91.52 | 24.48 | 87.23 | 43.96 | 72.94 | 6.27 | 37.4 | 86.97 | 15.06 |
| T15 | 37.64 | 75.49 | 54.67 | 56.41 |  | 20.86 | 70.2 | 51.28 | 28.22 |
| T16 |  | 10.81 | 56.49 | 67.51 | 61.87 |
| T17 | 7.25 | 63.79 | 75.51 | 16.18 |
| T18 | 8.91 | 70.43 | 71.29 | 50.49 |
| T19 | 3.91 | 91.21 | 60.97 | 64.83 |
| T20 | 12.18 | 46.21 | 75.23 | 40.69 |

### Step 2: *k*-means clustering and model validation

We are now ready to perform *k*-means clustering using the LIWC variable scores in [Table 3.1](#c3.xhtml_t3.1). This is done one dyad at a time to derive a clustering solution that will be the basis for measuring linguistic synchrony for that dyad. Each dyad can thus be saved and imported as a separate excel file for better data organization. Similar to the COVID example above, it is recommended to first standardize the raw LIWC scores by subtracting each value by the mean and then dividing by the standard deviation. However, standardization is not crucial because the four variables are measured on the same scale of 0–100, unlike the COVID dataset. The following code imports a dyad’s excel file and performs standardization using the same *scikit-learn* StandardScaler feature as above. It is recommended to set the ‘session’ column as the index to facilitate annotation of the data in subsequent visualizations.

*   *#import dataset and scale scores*
*   data=pd.read_csv(‘A.csv’,index_col=‘Session’)
*   scaler=StandardScaler()
*   scaler.fit(data)
*   data=pd.DataFrame(scaler.transform(data),columns=data.columns,index=data.index)

After the data are imported and standardized, the optimal number of clusters can be determined. This was defined earlier as the number *k* beyond which adding another cluster no longer produces a noteworthy decrease in distortion/inertia. We determine *k* by repeatedly performing *k*-means clustering for an incremental number of clusters from 1 to a specified number *n* (5 is usually enough), calculating the distortion or inertia value each time. We then plot the values against the number of clusters and note the point beyond which the decrease in distortion/inertia tapers off. It will soon be apparent why this is known as the *elbow method* for determining optimal *k*. The following code implements the above. Note that the libraries required for *k*-means clustering are also imported this point. Both *scikit-learn* and *SciPy* are good options, but we choose the former here.

*   *#determine the optimal number of clusters with the 'elbow method'*
*   from sklearn.cluster import KMeans
*   n=5 *#n can be changed to test more clusters*
*   num_clusters = range(1, n+1)
*   inertias = []
*   for i in num_clusters:
*   model=KMeans(n_clusters=i)
*   model.fit(data)
*   inertias.append(model.inertia_)
*   *#generate ‘elbow plot’*
*   plt.plot(num_clusters, inertias, ‘-o’)
*   plt.xlabel(‘number of clusters, k’, fontsize=15)
*   plt.ylabel(‘inertia value’, fontsize=15)
*   plt.title(‘Dyad A (Psychoanalysis)’, fontsize=15)
*   plt.xticks(num_clusters, fontsize=15)
*   plt.show()

Readers are encouraged to compare this code with the simulation codes in [Chapter 2](#c2.xhtml_c2) and recognize the similar logic of the loops deployed. In both chapters we are essentially specifying a number of loops through the code, performing some computation in each iteration and recording the result in a list, and then doing a summary analysis of the list at the end. The computation in this case is the performing of *k*-means clustering (or ‘fitting of a *k*-means model’) with the number of clusters defined by the current loop iteration, and the result recorded in the ‘inertias’ list is the corresponding inertia value. While the summary analysis in [Chapter 2](#c2.xhtml_c2) concerned the distribution of simulation outcomes as depicted in histograms, the summary analysis here is simply to plot the inertia values against the number of clusters.

[Figure 3.3](#c3.xhtml_f3.3) shows the resulting plots for each of our three dyads. These are commonly known as ‘elbow plots’ because the optimal *k* resembles the elbow joint of an arm. Beyond *k*, the inherent decrease in inertia falls to its minimum, implying that having *k*+1 clusters does not compensate for the loss of parsimony.

![Three elbow plots showing the optimal number of clusters, k, for each psychotherapy dyad](OEBPS/images/fig3.3.jpg)

[*Figure 3.3*](#c3.xhtml_re_f3.3) Elbow plots for the three dyads

The ‘elbows’ are usually obvious and thus visual inspection is sufficient to determine the optimal number of clusters *k*. For example, it is clear that *k*=2 for dyad B (CBT). In cases like dyads A and C, however, it is less easy to identify an obvious elbow joint. The following code will help to objectively determine *k* by calculating the decrease in inertia with each additional cluster. It simply takes the *inertias* list from above, converts it into a dataframe, and calculates the absolute difference between each successive value with the *diff()* and *abs()* commands.

*   *#confirm visual inspection with actual inertia value change*
*   pd.DataFrame(inertias).diff().abs()

The optimal number *k* is the point after which the absolute difference value (i.e., change of inertia) is at its lowest. For example, applying the above code to dyad A yields 35.447, 20.597, 14.572, and 8.066 for *k*=1 to 4, respectively. The value of *k* is therefore 3\. With this elbow method, we conclude that the optimal number of clusters for dyads A to C is, respectively, 3, 2, and 2.

Now that we know the value of *k* for each dyad, we can proceed to perform *k*-means clustering one dyad at a time. This was of course already done when running the elbow method loop, but having determined *k* we can go further to assign each sub-transcript to one of the *k* clusters and visualize the clustering solution like in [Figure 3.2](#c3.xhtml_f3.2) above. The following code will (1) fit a *k*-means model with *k* specified (*k*=3 for dyad A), (2) ‘predict’ the cluster membership of each sub-transcript using the model and assign a corresponding cluster label, (3) add these labels to the original dataframe for easy reference, and (4) obtain the positions of the *k* cluster centroids (i.e., cluster centres) for later plotting of the red crosses like in [Figure 3.2](#c3.xhtml_f3.2).

*   #*generate cluster centroids and labels using the optimal number of clusters*
*   model = KMeans(n_clusters=3) #the value of n_clusters should be set to the optimal k
*   labels = model.fit_predict(data)
*   data[‘cluster_labels’] = labels
*   #*obtain cluster centroid positions for later plotting*
*   cluster_centres = model.cluster_centers_

If we re-examine the dataframe, we will now see the new *cluster_labels* column at the right indicating the cluster membership of each sub-transcript/object. Examining *cluster_centres* will show an array consisting of *k* rows representing *k* clusters. Each row has *n* numbers where *n* is the number of variables defining the objects (*n*=4 in our case). For example, the array below is from dyad A.

[ 1.71687033, 1.33623213, 0.07475749, 0.50641184]

[-0.22099794, 0.61341394, -0.96469075, -1.00276756]

[-0.28697058, -0.63915612, 0.49312864, 0.41172122]

The four numbers in each row/cluster locate its centroid position, which as mentioned above is a point in *n*-dimensional Euclidean space just like all the objects. Because of the optimization process explained earlier, each number is, in fact, the mean LIWC variable score of all the sub-transcripts assigned to that cluster. Note that some scores are negative because we standardized them just now. In other words, these scores express the number of standard deviations above (+) or below (-) the mean of the whole dataset.

We now have everything we need to generate the 2D-scatterplot visualizing the clustering solution. The following code will (1) employ principal components analysis to reduce our *n*-dimensional data, including the cluster centroid locations, to two dimensions, (2) plot and label all objects and centroid locations. The *PCA* library from *scikit-learn* is imported to perform principal components analysis in the first step. There are many cosmetic details that can be freely modified to suit different visual preferences. For example, *palette* determines the coloring scheme for the cluster, *s* sets the marker size of the objects, and *rx* tells Python to use red crosses for the cluster centroids.

*   from sklearn.decomposition import PCA as sklearnPCA
*   *#specify two principal components*
*   pca = sklearnPCA(n_components=2)
*   *#reduce the cluster centroid locations into two dimensions*
*   cent=pca.fit_transform(cluster_centres).T
*   *#use data.iloc to remove cluster labels in the rightmost column before reducing the data*
*   reduced=pd.DataFrame(pca.fit_transform(data.iloc[:,:-1]),columns=[‘Dim_1’,‘Dim_2’],index=data.index)
*   *#reattach previous cluster labels to prepare for plotting*
*   reduced[‘cluster’]=data[‘cluster_labels’]
*   *#generate scatterplot and color according to clusters*
*   sns.scatterplot(x=‘Dim_1’, y=‘Dim_2’, hue=‘cluster’, data=reduced, palette=‘tab10’, s=30)
*   *#plot cluster centroids*
*   plt.plot(cent[0],cent[1], ‘rx’, markersize=15)
*   *#annotate each object*
*   for i in range(reduced.shape[0]):
*   plt.text(x=reduced.Dim_1[i]+0.05, y=reduced.Dim_2[i]+0.05, s=reduced.index[i],
*   fontdict=dict(color=‘black’, size=10))
*   plt.legend(title=‘cluster’)
*   plt.xlabel(“Dimension 1”,fontsize=15)
*   plt.ylabel(“Dimension 2”,fontsize=15)
*   plt.title(“Dyad A (Psychoanalysis)”, fontsize=15)
*   plt.show()

[Figure 3.4](#c3.xhtml_f3.4) shows the three 2D-scatterplots visualizing the outcomes of our *k*-means clustering. The first thing to bear in mind is that the clustering solutions are independent of each other in each dyad, and so ‘cluster 0’ in dyad A has no relationship with ‘cluster 0’ in dyads B and C. It is visually apparent that among the three dyads, dyad B (CBT) has the most distinct separation between the clusters while dyads A and C have more ambiguous cluster allocations that suggest poorer clustering solutions. The next step would be to interpret these outcomes according to the present purpose, which is to determine for each dyad which and how many sessions are synchronized based on whether sub-transcripts T*[x]* and C*[x]* fall into the same cluster. Before this can be done, however, the three clustering solutions (or clustering models) need to be validated.

![Three scatterplots showing the cluster membership of sub-transcripts after k-means clustering ](OEBPS/images/fig3.4.jpg)

[*Figure 3.4*](#c3.xhtml_re_f3.4) Outcome of *k*-means clustering on the three dyads

Recall that model validation is crucial to evaluate the accuracy and usefulness of data analytic outcomes and that there are different context-specific methods for it. The train-test approach discussed in [Chapter 2](#c2.xhtml_c2) seems to be an option here – the general idea being to redo the analysis with say 80% of the sub-transcripts, use the new model to predict cluster membership for the remaining 20%, and compare the original and new cluster labels. However, recall that cluster analysis is an unsupervised technique where there are no correct or pre-existing cluster labels to compare the results against. The very reason why we perform it is, in fact, to discover potentially useful but hidden classification schemes. The above train-test validation procedure, if used without pre-existing labels, would therefore run the risk of being logically circular because we would end up evaluating one set of predictions with another.

Two alternative procedures will be introduced in its place. The first is informal, simpler, and relies mostly on visual inspection just like elbow plots. The key idea is to see whether the cluster centroid locations for each dyad are ‘distinct’ enough in the higher-dimensional spaces they occupy. Recall that our cluster centroids are points in 4-dimensional space. Each dimension represents one of the four LIWC summary variables, and the centroid is the mean (or mid-point) of all the sub-transcripts in that cluster. Therefore, if we plot the mean values of the four variables by cluster, we would be visually reconstructing the cluster centroids in a way that allows us to evaluate their mutual distinctiveness. The following code will generate this plot.

*   #*visual validation by reconstructing cluster centroids*
*   data.groupby(‘cluster_labels’).mean().plot(kind=‘bar’)
*   plt.show()

Relatedly, we can also use the code below to check and plot how many members there are in each cluster, which is useful in a descriptive account of the analysis.

*   *#check and plot cluster sizes*
*   data.groupby(‘cluster_labels’).count()
*   sns.countplot(data=data,x=data[‘cluster_labels’])

In both code snippets above, the *groupby* command is used to group the dataset by the *cluster_labels* column and perform various actions like counting and plotting the mean variables scores in each group. [Figure 3.5](#c3.xhtml_f3.5) shows the bar plots of mean variable scores for all three dyads.

![Barplots showing the location of the three k-means cluster centers ](OEBPS/images/fig3.5.jpg)

[*Figure 3.5*](#c3.xhtml_re_f3.5) Cluster centers of the three dyads

Note that the y-axis shows our standardized scores rather than raw LIWC values. We can verify that the bar plots for dyad A indeed reconstruct the cluster centroid positions shown by the array below, which was presented earlier. The top row corresponds to cluster 0, the second row to cluster 1, and the bottom row to cluster 2.

[ 1.71687033, 1.33623213, 0.07475749, 0.50641184]

[-0.22099794, 0.61341394, -0.96469075, -1.00276756]

[-0.28697058, -0.63915612, 0.49312864, 0.41172122]

An important point to reiterate is that just as the three clustering solutions are mutually independent, the standardized scores are *relativized* within each dyad and thus cannot be compared across dyads. For example, the high analytical thinking and clout bars for cluster 0 of dyad A and their low counterparts in cluster 0 of dyad B does not (necessarily) mean that both variables are higher in A than B. What they actually convey is that analytical thinking and clout scores in cluster 0 of dyad A are relatively higher than those in the other two clusters of the same dyad.

How, then, do we visually evaluate if the clusters are distinct and hence the outcome adequate? Clusters that are not distinct would have their centroids, or mean scores, close to each other, implying that their constituent sub-transcripts are also close to one another. This, in turn, implies an unsatisfactory clustering solution because we did not successfully put our objects into clear group. Conversely, distinct clusters would have mean scores with magnitude and/or direction that are clearly different from one another, implying that the constituent sub-transcripts form well-delineated groups. Visual inspection of all three dyads suggest that the clusters are indeed fairly distinct, especially for dyad B, which gives us some confidence in our clustering solutions.

Nevertheless, bar plots and other visualizations rely on subjective visual judgments that are not quantifiable. While such judgments might be good enough for practical purposes if the differences are obvious, they should be supported by more quantitative validation procedures otherwise. We will revisit the dual use of visual and quantitative validation tools in later chapters. For the present case, a useful approach is to evaluate the extent to which the outcomes of an alternative data analytic technique align with the present *k*-means clustering solutions. We mentioned logistic regression as a common supervised machine-learning technique at the start of the chapter. Recall that the main difference between supervised and unsupervised techniques like clustering is the use of pre-existing group labels in the former. For example, if our objective were to see if LIWC scores can successfully predict the therapy approach (psychoanalysis versus CBT versus humanistic therapy) used in each transcript, we would use logistic regression with the LIWC scores as our properties and therapy approach as the pre-existing outcome. We can then validate the logistic regression model by evaluating its predictive accuracy; i.e., how many predicted labels correctly predict the pre-existing labels. Our approach is therefore to treat the cluster labels generated by *k*-means clustering as ‘pre-existing’, and use logistic regression to see how well its predictions match these labels. This allows us to step out of the previously mentioned logical circularity because a different algorithm is now involved.

A full introduction to the logic and characteristics of logistic regression is beyond the present scope, but readers may refer to the following examples of discourse-related applications ([Tay, 2021a](#c3.xhtml_re_TNFUK-C003_CIT00043); [Zhang, 2016](#c3.xhtml_re_TNFUK-C003_CIT00050); [Zhang et al., 2011](#c3.xhtml_re_TNFUK-C003_CIT00051)). The code below imports the needed libraries from *scikit-learn* and prepares our data from *k*-means clustering by splitting it into *X* and *y*. *X* retains the LIWC scores (by removing the last column of cluster labels), and *y* is the cluster_labels.

*   *#import Python libraries*
*   from sklearn.linear_model import LogisticRegression
*   from sklearn import metrics
*   *#split dataset into features and target variable*
*   X = data.iloc[:,:-1]
*   y = data[‘cluster_labels’]

At this point, we have the option of using the same *train_test_split* feature from [Chapter 2](#c2.xhtml_c2) to randomly split the data into training and testing datasets. We would then fit the logistic regression to the training set and use it to predict the testing set to evaluate the predictive accuracy of our *k*-means clustering model. Recall that this allows us to test how well our model performs with ‘unseen’ data. The code below instead implements a simplified process where the entire dataset is used to fit the logistic regression model, and all the predicted labels are compared with the actual labels. In other words, we are working only with ‘seen’ data. Readers may try to write the code to implement the train_test procedure as a challenge!

*   *#instantiate the model. multi_class*=*‘auto’ detects if outcome is binary or multinomial*
*   logreg = LogisticRegression(multi_class=‘auto’)
*   logreg.fit(X,y)
*   *#get percentage accuracy*
*   logreg.score(X,y)

The *multi_class*=*‘auto’* setting, which is also the default setting, automatically detects if the outcome variable (the cluster labels in our case) has only two categories (i.e., two clusters) or more. This will determine if binary or multinomial logistic regression is used. After fitting the model, *logreg.score(X,y)* computes the percentage accuracy of our model, which is simply the proportion of predicted labels that are correct. Running the above for dyad C, for example, yields a high score of 0.975, which gives us strong confidence in the clustering solution. The final code snippet below generates a *confusion matrix*, one of the most common visualizations of predictive accuracy. We will be using a confusion matrix again in [Chapter 4](#c4.xhtml_c4).

*   *#generate confusion matrix*
*   metrics.confusion_matrix(logreg.predict(X), y)

*Logreg.predict(X)* generates the list of labels predicted by the logistic regression model for each sub-transcript, and this is cross tabulated against the actual labels *y.* Since there are two clusters for dyad C, this would give us a 2x2 confusion matrix that looks like this.

**0 1**

**0** [10, 0]

**1** [1, 29]

The rows represent predicted labels and columns represent actual labels, following the order we specified them in the code (logreg.predict(X), y). The matrix tells us that 10 sub-transcripts that were assigned to the first cluster (cluster 0) were also correctly predicted to belong to it. Likewise, 29 sub-transcripts that were assigned to the second cluster (cluster 1) were correctly predicted as such. There was in fact only one prediction error – a sub-transcript that was assigned to cluster 0 but predicted to belong to cluster 1\. In any confusion matrix, the number of correct predictions is always the sum of the top-left to bottom-right diagonal. We have 39 in this case out of 40, giving us the above accuracy score of 39/40 = 0.975\. We will learn about other nuanced measures in [Chapter 4](#c4.xhtml_c4) to complement this simple measure of overall accuracy, but the latter is sufficient for the present purpose of using an alternative data analytic technique to validate our clustering models.

In summary, because a pure *train_test* validation approach on a clustering dataset without pre-existing cluster labels is logically circular, we can use complementary alternative methods like plotting cluster means and logistic regression. There are still more ways to establish the validity of clustering solutions. A further suggestion on how to boost the external validity of the present examples might be to elicit rating scores from therapists and clients on their subjective perception of synchrony and compare these with the clustering outcomes. To reiterate what was broadly stated in [Chapter 1](#c1.xhtml_c1), model validation is a context-specific process that should not rely on one-size-fits-all solutions.

After validating our clustering solutions, we simply go through each dyad and keep track of which sessions have therapist and client sub-transcripts falling into the same cluster. This will also give us the percentage of synchronized sessions as an overall measure of a dyad, as well as the distribution pattern of (a)synchrony across sessions for potential further analysis. [Table 3.2](#c3.xhtml_t3.2) summarizes the above with green cells indicating synchrony (T*[x]* and C*[x]* in the same cluster) and red cells asynchrony (T*[x]* and C*[x]* not in the same cluster).

[*Table 3.2*](#c3.xhtml_re_t3.2) Synchrony measures of the three dyads

| Dyad | Synchronizedsessions | % of synchronizedsessions | Synchrony distribution across sessions |
| --- | --- | --- | --- |
| A | 2, 8, 10, 11, 12 | 33.3 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| B | - | 0 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| C | 9, 11, 12, 14, 17 | 25 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

A total of 5 out of 15 sessions (33.3%) in the psychoanalysis dyad are synchronized, compared to 5 out of 20 sessions (25%) in the humanistic therapy dyad. Remarkably, the cognitive-behavioral therapy dyad ends up as a case of ‘perfect asynchrony’ as none of the sessions are synchronized. The distribution across sessions (left to right) provides a visual overview of where in the treatment span (a)synchrony occurs. This is useful for capturing potentially interesting patterns like contiguous or intermittent ‘(a)synchrony blocks’ as explained below. The (a)synchronic nature of each session, which could be seen as a categorical outcome, could also be forecasted using relevant techniques like *Markov chains* that lie beyond the present scope. We will return to forecasting as an objective in [Chapter 5](#c5.xhtml_c5).

### Step 3: Qualitative analysis in context

It was mentioned earlier that most linguistic and discourse analytic approaches to psychotherapy talk include some form of qualitative analysis of transcript extracts. Some of these are complemented by relevant quantitative analysis before, after, or in an intermittent way ([Creswell, 2014](#c3.xhtml_re_TNFUK-C003_CIT00009)). For the present case, a key rationale for performing quantitative *k*-means clustering before qualitative analysis is that cluster analysis offers concrete ‘entry’ or focal points for the necessarily selective task of deciding which (types of) examples to focus on. The same rationale will be apparent again for our time series analyses in [Chapter 4](#c4.xhtml_c4). For the present case study, the synchrony measures obtained in Step 2 will be qualitatively discussed at two levels. The first is the more general level of therapy types where we discuss the extent to which each representing dyad’s synchrony measure reflects its ostensible theoretical traits. While we should not expect any dyad to perfectly enact its underpinning therapeutic principles, this level of analysis is still helpful especially when making larger scale comparisons across therapy types. Individual practitioners may also attempt it as a self-reflection on how their own practices (mis)align with theory. We then move to the specific level of examining *how* and *why* (a)synchrony is co-constructed using selected extracts from each dyad. This helps us connect the global quantitative synchrony measures with what actually goes on in therapist–client interaction, and potentially reveals higher-order communication strategies as well as other context-specific features that may deepen our understanding of the nature of (a)synchrony.

We start with the first level where the above measures suggest that the psychoanalysis sample dyad is the most synchronized (33%), followed by humanistic therapy (25%) and CBT (0%). Psychoanalysis and humanistic therapies are known to be less structured, adhering less to theoretical models and attaching more importance to the therapist–client relationship ([Arkowitz & Hannah, 1989](#c3.xhtml_re_TNFUK-C003_CIT00004); [Bland & DeRobertis, 2020](#c3.xhtml_re_TNFUK-C003_CIT00006)). Humanistic therapy regards this relationship as a primary curative factor and emphasizes attentiveness to the client’s experiential and affective world ([Rogers, 1951](#c3.xhtml_re_TNFUK-C003_CIT00034)), while psychoanalysis uses therapist–client interaction as a tool to probe into the client’s repressed thoughts, feelings, and interactional patterns ([Kramer et al., 2008](#c3.xhtml_re_TNFUK-C003_CIT00027)).

Both these approaches are also less educative in that therapists avoid imposing solutions and interpretations ([Watson et al., 2011](#c3.xhtml_re_TNFUK-C003_CIT00047)). They instead prefer to ‘reflect’ clients’ unconscious in a neutral manner ([Freud, 1924](#c3.xhtml_re_TNFUK-C003_CIT00015)) such that positive changes emerge as a natural result rather than a preconceived goal. On the other hand, CBT is described as educative, problem-focused, and task-based, and it adheres closely to a set of established techniques ([Fenn & Byrne, 2013](#c3.xhtml_re_TNFUK-C003_CIT00012)). Therapists often explicitly demonstrate their expertise to ‘teach ‘clients to develop more adaptive ways of thinking and behaving. Based on these general philosophical differences, it would be reasonable to suggest that psychoanalytic and humanistic dyads have greater linguistic synchrony especially when co-constructing shared understandings of clients’ life situations. CBT, on the other hand, is likely to result in greater asymmetries in therapist and client linguistic styles.

Our sample dyads seem to support these hypotheses as the psychoanalytic (33%) and humanistic dyads (25%) are comparable and both much higher than CBT (0%). Looking more closely at the distribution of synchronized sessions across time, the psychoanalytic dyad is barely synchronized at the beginning of treatment but experiences four near-consecutive synchronized sessions near the end. The distribution is more intermittent in the humanistic dyad, but synchrony likewise occurs mostly in the latter half of treatment. The greater display of synchrony in the latter half is likely a result of more co-constructive interaction as treatment develops, with the consecutive block in the psychoanalytic dyad indicating a prolonged period of such activity. Importantly, we are neither claiming that the above synchrony measures correlate with real or perceived treatment quality/outcomes nor that certain approaches inherently (dis)prefer synchrony because of high/low measures. These are important empirical questions that could be addressed in future by exploiting cluster analysis as a key methodological tool.

Moving to the second level of analysis, a more detailed examination of relevant transcripts would allow researchers to learn more about the linguistic and interactional construction of (a)synchrony, and practitioners to critically reflect on their own practices ([Spong, 2010](#c3.xhtml_re_TNFUK-C003_CIT00040)). The striking example of CBT’s perfect asynchrony might be particularly illustrative in this regard. Recall that whether sub-transcripts are judged to be synchronized depends on their holistic similarity across all four LIWC variables. While each word that appears both in the text and in the LIWC dictionary contributes to a specific variable score ([Pennebaker et al., 2015](#c3.xhtml_re_TNFUK-C003_CIT00030)), a correspondingly holistic qualitative analytic approach is to focus on the overall language use in context rather than specific word-variable correspondences. Each of the three dyads will accordingly be illustrated by one extract below. Even though the words in these extracts might not be the main contributors to the LIWC scores, and hence cluster membership, of the sub-transcripts they belong to, they suffice to illustrate how quantitative and qualitative analysis complement each other. It was mentioned above that all three clients share similar demographics that maximizes their comparability. The extracts were also selected on this basis, in that they all zoom in on a discussion of the client’s difficulties in relating with a specific individual. Furthermore, because the main objective for all three dyads is to resolve these difficulties, it is reasonable to assume that the interactional styles featured in each of these extracts will recur throughout the rest of their respective sessions.

Extract 1 is from session 8 of dyad A (psychoanalysis), a synchronized session (see [Table 3.2](#c3.xhtml_t3.2)). Recall that dyad A has the highest synchrony measure of 33%. The client is relating her boyfriend’s problems at work and her frustration at not being able to help. The therapist is guiding the client to re-experience her emotional disturbances and pin down the cause of her reactions.

1.  CLIENT: So he’s worked now for four years in this job, and it’s going to be so hard for him to turn the other way and I can’t will him to do anything.
2.  THERAPIST: Yeah. I guess I’m imagining that, seeing him suffer this way and be himself so sort of helpless and being so helpless yourself to do too much about it, is part of what makes it so difficult.
3.  CLIENT: Um hmm. So I sense some urgency in the, like, speeding up, or in getting the most out of therapy while he has it. That is my getting-the-most-out-of-things tendency. He does not feel this way. He's like, “Ah, she just told me I was punishing myself”.
4.  THERAPIST: Hmm.
5.  CLIENT: Like, yeah. That’s the point.
6.  THERAPIST: It’s pretty hard to sit by, huh?
7.  CLIENT: Yeah. It’s so hard. It was so much harder in college though. God, I was like, um, I felt that I could not go on in the relationship a number of times.
8.  THERAPIST: I mean I guess the place to look would be you know, um, I mean, it does almost like you’ve vicariously experienced his stress and, except that you’re helpless cause you can’t do all the things that you would have done if it were you. But it was him.
9.  CLIENT: Yeah.
10.  THERAPIST: You know, that is what I imagine used to hang you up about this.
11.  CLIENT: Yeah, that was probably the main thing.

Referring back to [Table 3.1](#c3.xhtml_t3.1), in this session the therapist and client have similar scores for analytical thinking (Client=15.09, Therapist=11.39), clout (Client=51.7, Therapist=63.4), and authenticity (Client=28.18, Therapist=24.97), with a larger difference for emotional tone (Client=42.92, Therapist=28.62). These similarities, which led to the statistical determination of synchrony, are linguistically reflected by the observable level of concord between therapist and client. Markers of agreement like ‘yeah’ (Turn 2, 5, 7, 9, 11) and ‘um hmm’ (Turn 3) suggest gradual co-construction of a shared interpretation of the client’s situation. Their similarly low analytical thinking indicates a mutually informal, personal, here-and-now, and narrative style, as the therapist guides the client to explore the underlying meanings, causes, and mechanisms of her thoughts and feelings. The therapist’s display of mid-level clout is noticeable. On the one hand, she asserts her interpretations by frequently using ‘I’ and directs them towards the client with ‘you’ (turns 2, 8, 10). On the other hand, she carefully reduces the force of these interpretations with hedging expressions like ‘I guess’ (Turn 2), ‘almost like’ (Turn 8), and ‘I imagine’ (Turn 10). The client, in turn, does not display a significantly lower clout as she appeared to respond well to this approach, concurring with the therapist’s interpretations. These observations also account for the similar relatively low levels of authenticity – unsurprisingly, given the general psychoanalytic aim of ‘making the implicit explicit’, clients may find themselves speaking in a more guarded and distanced manner when working through repressed thoughts and feelings. The therapist also displays a comparable level of authenticity, which may suggest an explicit effort to ‘reflect’ the client in a neutral and non-interfering manner. It is also interesting to note that, contrary to strategies like repetition and contiguity observed elsewhere ([Ferrara, 1994](#c3.xhtml_re_TNFUK-C003_CIT00014)), the present linguistic synchrony does not seem to be based on taking up each other’s keywords or phrases. This is consistent with the earlier observation that content words may be less revealing of interactional stances ([Doyle & Frank, 2016](#c3.xhtml_re_TNFUK-C003_CIT00011)), and will be further illustrated by the next extract where we see the converse case of high repetition but low synchrony.

Extract 2 is from session 6 of dyad B (CBT). Recall that all sessions in dyad B are asynchronized. The therapist establishes the client’s ‘dire need for approval’ from her mother as a key irrational belief to be disputed, and asks her to identify more potential irrational beliefs. The therapist then proceeds to point out why they are irrational.

1.  THERAPIST: So this need for approval, this dire need for approval, and very pointedly from your parents, maybe more so from your mother, is going to keep you suffering if you don’t continue the good work you’re doing. So, any more irrational beliefs before you dispute the life out of these ones right here and now?
2.  CLIENT: Yeah. Let me think. “I should have not been so impulsive to say what I was feeling at the time”.
3.  THERAPIST: And because I was so impulsive, that makes me…
4.  CLIENT: “And because I was so impulsive, that makes me a thoughtless daughter”.
5.  THERAPIST: As I shouldn’t be.
6.  CLIENT: “As I shouldn’t be”. See, it’s always that ending.
7.  THERAPIST: Well it usually is that ending, if the result is anxiety, panic or other unpleasantries.
8.  CLIENT: Right. God. That part always gets me.
9.  THERAPIST: You mean, until now, that part has not been as evident as you’d like it to be. You can’t say it always gets you, because always implies always: past, present and future, and you still have years of life left.

As mentioned earlier, both speakers echo each other from Turn 3 to 6. The therapist guides this process by repeating key parts of the client’s utterances to prompt further reflection, and the client repeats them again (‘I was so impulsive, that makes me…’, ‘As I shouldn’t be’) to demonstrate this reflection. Such repetitions and overlaps are expected when dysfunctional thoughts, beliefs, assumptions, etc. are discussed because they often involve concrete details depicted by content words. In fact, if we had performed cluster analysis with an alternative quantification scheme that is based on document similarity, like the vectorization process mentioned in [Chapter 1](#c1.xhtml_c1), we would very likely see a high degree of synchrony in dyad B. Our motivated choice of LIWC and its non-emphasis on content words, however, reveals that surface-level similarity does not entail a high synchrony measure. Referring again to [Table 3.1](#c3.xhtml_t3.1), the therapist and client have very different scores for all variables: analytical thinking (Client=4.23, Therapist=15.01), clout (Client=38.41, Therapist=91.05), authenticity (Client=73.35, Therapist=44.97), emotional tone (Client=34.36, Therapist=74.45), which suggest highly divergent interactional stances. The contrast in clout is evident from Turn 1 as the therapist uses many client-directed pronouns (‘if you don’t continue…’, ‘before you dispute…’) to assume an expert-like and directive stance to establish the ‘disput(ing) the life out of” of irrational beliefs as a key focus of their interaction. The client obliges by reflecting on the therapist’s directions using self-directed pronouns (‘I was so impulsive’, ‘I shouldn’t be’). We see the reverse pattern for authenticity – the client’s high score is reflected in her willingness to disclose her thoughts and feelings, which is unsurprising given the present therapist-directed focus on her irrational beliefs. By contrast, the therapist’s low score is attributable to her exclusive focus on the client. The therapist’s higher scores for analytical thinking and emotional tone are likewise predictable from her general educative, problem-focused, and task-based stance. Her language contains more logical markers (‘if’, ‘because’, ‘until’) compared with the client’s complementary narrative style, and she is obliged to use more optimistic or emotionally positive language in contrast with the client’s generally negative depiction of her situation. This becomes apparent later in the session (not in extract) when the therapist urges the client to remind herself that she is worth ‘approval, adoration, and acceptance’.

Our analyses of extracts 1 and 2 have shown how a quantitative contrast in synchrony measures is reflected in equally contrastive interactional stances between dyads A and B. We now consider dyad C (humanistic therapy), which has a synchrony measure (25%) midway between A and B. Extract 3 is from session 9 where the client relates her frustrations with her mother and why she has been avoiding her. The therapist guides the client to explore these feelings and suggests that the avoidance is linked with her need to retain her sense of self.

1.  CLIENT: Like I haven’t done a damn thing about my mother since July and she’s been through hell since then, and I just completely turned off.
2.  THERAPIST: You have some feeling like there’s some resemblances between what she does and how you are sometime, that it’s absolutely necessary that you keep yourself separate from her?
3.  CLIENT: To a degree yeah, mostly because I haven’t sorted out what’s keeping myself separate is in a way like she’s fantastically … like I’m upset in five minutes after being with her. She’s just overwhelmingly …
4.  THERAPIST: In all of these.
5.  CLIENT: She’s like, “I am helpless. You don’t talk to me”. It’s every kind of accusation except that she never says it that way, so you can’t yell at her for saying it that way. It’s always done in a nice, rational tone
6.  THERAPIST: Man, those things can cripple.
7.  CLIENT: I’ve experienced them really crippling, and I have experienced being literally nervous wrecks for a long time growing up, […] the only time that I’ve been able to handle her has been in the last year since I’ve been able to not treat her like a human being, but treat her like a patient. But if I once let myself soften to her, I am so vulnerable.
8.  THERAPIST: I know. It’d almost be a bad thing tucked away or being lost.
9.  CLIENT: Because I don’t know who I am, but I know that I’m a very negative person from her. I can’t take that from her anymore, every time she staggers or it’s just like you just feel like crying, she’s so pitiful, and she’s also so good-hearted. I empathize with her too much, and I know what she feels like too much, and I know how she’s not able to cope, and it hurts.
10.  THERAPIST: And it’s like there’s too much overlap, it not only ends up maybe damaging you, but making it really hard for you to… It may sort of feel weak or like meaningless to someone else, but like it really helps to have that, at that point because it sounds like in one way you feel the same way. You’ve got to have that separation to retain any sense of yourself.
11.  CLIENT: Um hmm
12.  THERAPIST: …sense of yourself.

From [Table 3.1](#c3.xhtml_t3.1) we see that the synchrony of this session is attributable to similar scores for analytical thinking (Client=7.4, Therapist=5.65) and authenticity (Client=80.6, Therapist=78.43), with larger differences in emotional tone (Client=33.2, Therapist=43.22) and especially clout (Client=19, Therapist=47.84). In this sense it lies between extract 1 where three variables are highly similar, and extract 2 where none of the variables are. Interestingly, this coincides with the fact that the overall synchrony measure of dyad C is also midway between A and B.

A closer analysis of the interactional construction of synchrony, indeed, reveals elements that resemble both extracts 1 and 2\. The therapist attempts to clarify the client’s feelings by paraphrasing her account more precisely like ‘keep yourself separate from her’ (Turn 2) and ‘those things can cripple’ (Turn 6). The observed concord in extract 1 is noticeable here as the client shows tacit agreement by echoing these utterances in the following turns (‘what’s keeping myself separate’, ‘really crippling’), and markers of agreement like ‘(to an extent) yeah’ (Turn 3) and ‘un hmm’ (Turn 11). This general dynamic accounts for their similar analytical thinking and authenticity scores. Both score low in the former as the conversation is informal and narrative-like, and high in the latter as the client’s disclosure of her feelings (‘I haven’t done a damn thing about my mother’, ‘I’m upset in five minutes’, ‘I am so vulnerable’) is met with the therapist’s open and empathetic understanding (‘Man, those things can cripple’, ‘I know’). Their emotional tone scores are not as similar, but both tend towards the negative end. Their use of negative emotion words is consistent throughout as the client relates her and her mother’s feelings (‘upset’, ‘helpless’, ‘vulnerable’, ‘hurts’), and the therapist focuses more on the personal meaning of her experiences (‘lost’, ‘damaging’, ‘weak’). However, while the therapist in extract 1 does not seem to take the lead, the therapist here is subtly leading the process by summarizing the client’s reflections, drawing out their implications, and proposing an interpretation that is expected to be accepted ([Antaki et al., 2005](#c3.xhtml_re_TNFUK-C003_CIT00002)). This is closer to the therapist’s educative stance in extract 2 and accounts for the disparity in *clout*. Notice also that the aforementioned concord is demonstrated to a lesser extent here. The client appears to agree with the therapist (only) ‘to a degree’ (Turn 3), and, unlike extract 1, she expresses her feelings more independently and does not orient her utterance as a response to the therapist at every turn.

In summary, the above analyses attempted to contextualize the quantitative synchrony measures and illustrate how linguistic (a)synchrony can be constructed in different ways that can be examined at the individual dyadic level. Our examples generally reflect characteristics expected at the theoretical level of therapy type – dyad A demonstrates a high level of non-judgmental ‘reflection’ often discussed in psychoanalysis, dyad B presents a sharp contrast where the CBT therapist adopts a more institutionalized educative role, and dyad C contains element of both in the humanistic therapist’s broad adoption of a guiding, empathetic approach.

To conclude, this chapter demonstrated the combined application of cluster and discourse analysis to model linguistic (a)synchrony in therapist–client interaction. It follows [Chapter 2](#c2.xhtml_c2)’s focus on the session as the key unit of quantitative analysis, with contextually bound extracts serving an important illustrative purpose. This affirms the importance of a mixed-method orientation to linguistic (a)synchrony research, where quantified measures of a dataset are complemented with a more critical eye on higher-order communicative strategies and phenomena. The sample analyses of three dyads from key therapy approaches were performed with both researcher and practitioner objectives in mind. Researchers may adopt a similar comparative approach on more representative datasets to study how (a)synchrony varies across therapy types, the temporal distribution of (a)synchronized sessions within a dyad, and/or conduct further qualitative analyses of (a)synchrony construction from different theoretical perspectives. Interested practitioners can apply the approach to their own work and critically reflect on their socio-psychological stances vis-à-vis their clients, as well as their avowed therapeutic approach. It would be particularly interesting to track how one’s tendency to (a)synchronize changes across different clients and over time. Additionally, the approach could also be applied to other social contexts where there is an interest in examining linguistic (a)synchrony between speakers and across motivated intervals, such as classroom interaction (e.g., teacher versus student talk across lessons) or online fora (different posts across time). It is worth reiterating that cluster analysis can be performed on the outcomes of alternative quantification schemes that have different theoretical assumptions and underpinnings than LIWC. A comparison of how the resulting clustering solutions differ is, in fact, an interesting direction in itself. At the very least, it would demonstrate how data analytic techniques can be used as systematic testing grounds for just how different various discourse analytic perspectives on the same dataset are.

Lastly, while it is tempting to suggest that higher linguistic synchrony measures correlate with better treatment or interactional outcomes, such questions are beyond the present emphasis on methodology. Given that evidence exists for the general effectiveness of all three therapy types, our sample findings may raise the question of how detrimental a seemingly low-synchrony approach like CBT truly is. It goes without saying that the present approach does not aim to overcome the inherent limitations of secondary transcript analysis and has a more descriptive focus on modeling rather than prescribing language use. It nevertheless invites future work to incorporate outcome measures and investigate links between linguistic synchrony and treatment quality. Returning to machine learning parlance, we might then employ supervised techniques where these outcome measures function as pre-existing ‘labels’ for each session, and the cluster membership function as predictors. Future work may also investigate how linguistic constructions of (a)synchrony might vary along demographic variables like age and gender, and its non-verbal manifestations like gestures and other paralinguistic cues. Again, these can be flexibly incorporated into a data analytics framework because of its atheoretical and context-specific nature. Quantification and clustering can be extended to non- or paralinguistic behaviors and variables, and the subsequent qualitative analytic phase is not married to any particular framework. The above considerations also apply to other potential contexts of linguistic (a)synchrony where our approach can be applied.

## Python code used in this chapter

The Python code used throughout the chapter is reproduced in sequence below for readers’ convenience and understanding of how the analysis gradually progresses.

**Agglomerative Hierarchical Clustering**

*   *#import Python libraries*
*   import matplotlib.pyplot as plt
*   import pandas as pd
*   import numpy as np
*   import scipy.cluster.hierarchy as shc
*   from sklearn.preprocessing import StandardScaler
*   from scipy.cluster.hierarchy import linkage, dendrogram, cophenet
*   from scipy.spatial.distance import pdist
*   #*import dataset*
*   data = pd.read_csv(‘covid.csv’, index_col=‘Country’)
*   *#scale data to zero mean and unit variance*
*   scaler=StandardScaler()
*   #*generate dendrogram*
*   plt.title(“COVID-19 dendrogram”,fontsize=25)
*   plt.xticks(fontsize=25)
*   plt.yticks(fontsize=25)
*   plt.ylabel(‘Distance’,fontsize=25)
*   plt.xlabel(‘Country/region’,fontsize=25)
*   dend = dendrogram(linkage(data, metric=‘euclidean’,method=‘ward’),orientation=‘top’, leaf_rotation=80,leaf_font_size=25,labels=data.index,color_threshold=10)
*   plt.show()
*   *#calculate cophenetic correlation coefficient*
*   c, coph_dist = cophenet(shc.linkage(data,method=‘ward’,metric=‘euclidean’), pdist(data))
*   c

***k*-means clustering**

*   *#import dataset and scale scores*
*   data=pd.read_csv(‘A.csv’,index_col=‘Session’)
*   scaler=StandardScaler()
*   scaler.fit(data)
*   data=pd.DataFrame(scaler.transform(data),columns=data.columns,index=data.index)

*   *#determine the optimal number of clusters with the ‘elbow method’*
*   from sklearn.cluster import KMeans
*   n=5 *#n can be changed to test more clusters*
*   num_clusters = range(1, n+1)
*   inertias = []
*   for i in num_clusters:
*   model=KMeans(n_clusters=i)
*   model.fit(data)
*   inertias.append(model.inertia_)
*   *#generate ‘elbow plot’*
*   plt.plot(num_clusters, inertias, ‘-o’)
*   plt.xlabel(‘number of clusters, k’, fontsize=15)
*   plt.ylabel(‘inertia value’, fontsize=15)
*   plt.title(‘Dyad A (Psychoanalysis)’, fontsize=15)
*   plt.xticks(num_clusters, fontsize=15)
*   plt.show()
*   *#confirm visual inspection with actual inertia value change*
*   pd.DataFrame(inertias).diff().abs()
*   #*generate cluster centroids and labels using the optimal number of clusters*
*   model = KMeans(n_clusters=3) #the value of n_clusters should be set to the optimal k
*   labels = model.fit_predict(data)
*   data[‘cluster_labels’] = labels
*   #*obtain cluster centroid positions for later plotting*
*   cluster_centres = model.cluster_centers_
*   from sklearn.decomposition import PCA as sklearnPCA
*   *#specify two principal components*
*   pca = sklearnPCA(n_components=2)
*   *#reduce the cluster centroid locations into two dimensions*
*   cent=pca.fit_transform(cluster_centres).T
*   *#use data.iloc to remove cluster labels in the rightmost column before reducing the data*
*   reduced=pd.DataFrame(pca.fit_transform(data.iloc[:,:-1]),columns=[‘Dim_1’,’Dim_2’],index=data.index)
*   *#reattach previous cluster labels to prepare for plotting*
*   reduced[‘cluster’]=data[‘cluster_labels’]
*   *#generate scatterplot and color according to clusters*
*   sns.scatterplot(x=‘Dim_1’, y=‘Dim_2’, hue=‘cluster’, data=reduced, palette=‘tab10’, s=30)
*   *#plot cluster centroids*
*   plt.plot(cent[0],cent[1], ‘rx’, markersize=15)
*   *#annotate each object*
*   for i in range(reduced.shape[0]):
*   plt.text(x=reduced.Dim_1[i]+0.05, y=reduced.Dim_2[i]+0.05, s=reduced.index[i],
*   fontdict=dict(color=‘black’, size=10))
*   plt.legend(title=‘cluster’)
*   plt.xlabel(“Dimension 1”,fontsize=15)
*   plt.ylabel(“Dimension 2”,fontsize=15)
*   plt.title(“Dyad A (Psychoanalysis)”, fontsize=15)
*   plt.show()

**Validation of clustering solutions**

*   #*visual validation by reconstructing cluster centroids*
*   data.groupby(‘cluster_labels’).mean().plot(kind=‘bar’)
*   plt.show()
*   *#check and plot cluster sizes*
*   data.groupby(‘cluster_labels’).count()
*   sns.countplot(data=data,x=data[‘cluster_labels’])
*   *#import Python libraries*
*   from sklearn.linear_model import LogisticRegression
*   from sklearn import metrics
*   *#split dataset into features and target variable*
*   X = data.iloc[:,:-1]
*   y = data[‘cluster_labels’]
*   *#instantiate the model. multi_class*=‘*auto’ detects if outcome is binary or multinomial*
*   logreg = LogisticRegression(multi_class=‘auto’)
*   logreg.fit(X,y)
*   *#get percentage accuracy*
*   logreg.score(X,y)
*   *#generates confusion matrix*
*   metrics.confusion_matrix(logreg.predict(X), y)

## References

1.  [Anderson, H.](#c3.xhtml_TNFUK-C003_CIT00001), & Goolishian, H. (1988). Human systems as linguistic systems: Preliminary and evolving ideas about the implications for clinical theory. Family Process, *27*(4), 371–393.
2.  [Antaki, C.](#c3.xhtml_TNFUK-C003_CIT00002), Barnes, R., & Leudar, I. (2005). Diagnostic formulations in psychotherapy. Discourse Studies, *7*(6), 627–647\. [https://doi.org/10.1177/1461445605055420](https://doi.org/10.1177/1461445605055420)
3.  [Ardito, R. B.](#c3.xhtml_TNFUK-C003_CIT00003), & Rabellino, D. (2011). Therapeutic alliance and outcome of psychotherapy: Historical excursus, measurements, and prospects for research. Frontiers in Psychology, *2*, 1–11.
4.  [Arkowitz, H.](#c3.xhtml_TNFUK-C003_CIT00004), & Hannah, M. T. (1989). Cognitive, behavioral, and psychodynamic therapies: Converging or diverging pathways to change? In A. Freeman, K. M. Simon, L. E. Beutler, & H. Arkowitz (Eds.), Comprehensive handbook of cognitive therapy (pp. 143–167). Plenum Press.
5.  [Bernieri, F. J.](#c3.xhtml_TNFUK-C003_CIT00005) (1988). Coordinated movement and rapport in teacher-student interactions. Journal of Nonverbal Behavior, *12*(2), 120–138.
6.  [Bland, A. M.](#c3.xhtml_TNFUK-C003_CIT00006), & DeRobertis, E. M. (2020). Humanistic perspective. In V. Zeigler-Hill & T. K. Shackelford (Eds.), Encyclopedia of personality and individual differences (pp. 2061–2079). Springer International Publishing. [https://doi.org/10.1007/978-3-319-24612-3_1484](https://doi.org/10.1007/978-3-319-24612-3_1484)
7.  [Brennan, S. E.](#c3.xhtml_TNFUK-C003_CIT00007), & Clark, H. H. (1996). Conceptual pacts and lexical choices in conversation. Journal of Experimental Psychology: Learning, Memory, and Cognition, *22*(6), 1482–1493.
8.  [Brown, B.](#c3.xhtml_TNFUK-C003_CIT00008), Nolan, P., Crawford, P., & Lewis, A. (1996). Interaction, language and the “narrative turn” in psychotherapy and psychiatry. Social Science and Medicine, *43*(11), 1569–1578\. [https://doi.org/10.1016/S0277-9536(96)00053-6](https://doi.org/10.1016/S0277-9536(96)00053-6)
9.  [Creswell, J.](#c3.xhtml_TNFUK-C003_CIT00009) (2014). Research design: Qualitative, quantitative, and mixed methods approaches (4th ed.). Sage.
10.  [Dörnyei, Z.](#c3.xhtml_TNFUK-C003_CIT00010), & Csizér, K. (2005). The effects of intercultural contact and tourism on language attitudes and language learning motivation. Journal of Language and Social Psychology, *24*(4), 327–357.
11.  [Doyle, G.](#c3.xhtml_TNFUK-C003_CIT00011), & Frank, M. C. (2016). Investigating the sources of linguistic alignment in conversation. 54th Annual Meeting of the Association for Computational Linguistics, ACL 2016 - Long Papers, *1*, 526–536.
12.  [Fenn, K.](#c3.xhtml_TNFUK-C003_CIT00012), & Byrne, M. (2013). The key principles of cognitive behavioural therapy. InnovAiT, *6*(9), 579–585\. [https://doi.org/10.1177/1755738012471029](https://doi.org/10.1177/1755738012471029)
13.  [Ferrara, K. W.](#c3.xhtml_TNFUK-C003_CIT00013) (1991). Accommodation in therapy. In H. Giles, J. Coupland, & N. Coupland (Eds.), Contexts of accommodation (pp. 187–222). Cambridge University Press and Maison des Sciences de l’Homme.
14.  [Ferrara, K. W.](#c3.xhtml_TNFUK-C003_CIT00014) (1994). Therapeutic ways with words. Oxford University Press.
15.  [Freud, S.](#c3.xhtml_TNFUK-C003_CIT00015) (1924). A general introduction to psychoanalysis. Horace Liveright.
16.  [Fusaroli, R.](#c3.xhtml_TNFUK-C003_CIT00016), Bahrami, B., Olsen, K., Roepstorff, A., Rees, G., Frith, C., & Tylén, K. (2012). Coming to terms: Quantifying the benefits of linguistic coordination. Psychological Science, *23*(8), 931–939.
17.  [Giles, H.](#c3.xhtml_TNFUK-C003_CIT00017) (Ed.). (2016). Communication accommodation theory: Negotiating personal relationships and social identities across contexts. Cambridge University Press.
18.  [Giles, H.](#c3.xhtml_TNFUK-C003_CIT00018), Dailey, R., Barker, V., Hajek, C., Anderson, D. C., & Rule, N. (2006). Communication accommodation: Law enforcement and the public. In B. Poire & R. Dailey (Eds.), Applied interpersonal communication matters (pp. 241–270). Peter Lang.
19.  [Gries, S. T.](#c3.xhtml_TNFUK-C003_CIT00019) (2005). Syntactic priming: A corpus-based approach. Journal of Psycholinguistic Research, *34*(4), 365–399.
20.  [Healey, P.](#c3.xhtml_TNFUK-C003_CIT00020), Purver, M., & Howes, C. (2014). Divergence in dialogue. PLoS ONE, *9*(2), e98598
21.  [Hove, M. J.](#c3.xhtml_TNFUK-C003_CIT00021), & Risen, J. L. (2009). It’s all in the timing: Interpersonal synchrony increases affiliation. Social Cognition, *27*(6), 949–960.
22.  [Jones, S.](#c3.xhtml_TNFUK-C003_CIT00022), Cotterill, R., Dewdney, N., Muir, K., & Joinson, A. (2014). Finding Zelig in text: A measure for normalising linguistic accommodation. In *Proceedings of the 25th international conference on computational linguistics*. Dublin City University and Association for Computational Linguistics, (pp. 455–465).
23.  [Julien, D.](#c3.xhtml_TNFUK-C003_CIT00023), Brault, M., Chartrand, É., & Bégin, J. (2000). Immediacy behaviours and synchrony in satisfied and dissatisfied couples. Canadian Journal of Behaviorial Science, *32*(2), 84–90.
24.  [Kodinariya, T.](#c3.xhtml_TNFUK-C003_CIT00024), & Makwana, P. (2013). Review on determining number of Cluster in K-Means Clustering. International Journal of Advance Research in Computer Science and Management Studies, *1*(6), 90–95.
25.  [Koole, S. L.](#c3.xhtml_TNFUK-C003_CIT00025), & Tschacher, W. (2016). Synchrony in psychotherapy: A review and an integrative framework for the therapeutic alliance. Frontiers in Psychology, *7*(June), 1–17.
26.  [Kopp, R. R.](#c3.xhtml_TNFUK-C003_CIT00026) (1995). Metaphor therapy: Using client-generated metaphors in psychotherapy. Brunnel/Mazel.
27.  [Kramer, G. P.](#c3.xhtml_TNFUK-C003_CIT00027), Bernstein, D. A., & Phares, V. (2008). Introduction to clinical psychology (7th ed.). Pearson.
28.  [Niederhoffer, K. G.](#c3.xhtml_TNFUK-C003_CIT00028), & Pennebaker, J. W. (2002). Linguistic style matching in social interaction. Journal of Language and Social Psychology, *21*(4), 337–360.
29.  [Norcross, J. C.](#c3.xhtml_TNFUK-C003_CIT00029) (1990). An eclectic definition of psychotherapy. In J. K. Zeig & W. M. Munion (Eds.), What is psychotherapy? Contemporary perspectives (pp. 218–220). Jossey-Bass.
30.  [Pennebaker, J. W.](#c3.xhtml_TNFUK-C003_CIT00030), Boyd, R. L., Jordan, K., & Blackburn, K. (2015). The development and psychometric properties of LIWC2015. University of Texas at Austin.
31.  [Peräkylä, A.](#c3.xhtml_TNFUK-C003_CIT00031), Antaki, C., Vehviläinen, S., & Leudar, I. (Eds.). (2011). Conversation analysis and psychotherapy. Cambridge University Press.
32.  [Pickering, M. J.](#c3.xhtml_TNFUK-C003_CIT00032), & Garrod, S. (2004). Toward a mechanistic psychology of dialogue. Behavioral and Brain Sciences, *27*(2), 169–190.
33.  [Rodriguez, M. Z.](#c3.xhtml_TNFUK-C003_CIT00033), Comin, C. H., Casanova, D., Bruno, O. M., Amancio, D. R., Costa, L. da F., & Rodrigues, F. A. (2019). Clustering algorithms: A comparative approach. PLoS ONE, *1*, 1–34\. [https://doi.org/10.1371/journal.pone.0210236](https://doi.org/10.1371/journal.pone.0210236)
34.  [Rogers, C. R.](#c3.xhtml_TNFUK-C003_CIT00034) (1951). Client-centered psychotherapy. Houghton Mifflin.
35.  [Roux, M.](#c3.xhtml_TNFUK-C003_CIT00035) (2018). A comparative study of divisive and agglomerative hierarchical clustering algorithms. Journal of Classification, *35*(2), 345–366.
36.  [Sacks, H.](#c3.xhtml_TNFUK-C003_CIT00036), Schegloff, E., & Jefferson, G. (1974). A simplest systematics for the organization of turn-taking in conversation. Language, *50*, 696–735.
37.  [Sarangi, S.](#c3.xhtml_TNFUK-C003_CIT00037), Bennert, K., Howell, L., & Clarke, A. (2003). ‘Relatively speaking’: Relativisation of genetic risk in counselling for predictive testing. Health, Risk and Society, *5*(2), 155–171.
38.  [Semin, G. R.](#c3.xhtml_TNFUK-C003_CIT00038), & Cacioppo, J. T. (2008). Grounding social cognition: Synchronization, entrainment, and coordination. In G. R. Semin & E. R. Smith (Eds.), Embodied grounding: Social, cognitive, affective, and neuroscientific approaches (pp. 119–147). Cambridge University Press.
39.  [Sokal, R.](#c3.xhtml_TNFUK-C003_CIT00039), & Rohlf, J. (1962). The comparison of dendograms by objective methods. Taxon, *11*(2), 33–40.
40.  [Spong, S.](#c3.xhtml_TNFUK-C003_CIT00040) (2010). Discourse analysis: Rich pickings for counsellors and therapists. Counselling and Psychotherapy Research, *10*(1), 67–74.
41.  [Strong, T.](#c3.xhtml_TNFUK-C003_CIT00041) (2006). Wordsmithing in counselling. European Journal of Psychotherapy, Counselling and Health, *8*(3), 251–268.
42.  [Tay, D.](#c3.xhtml_TNFUK-C003_CIT00042) (2016). Finding the middle ground between therapist-centred and client-centred metaphor research in psychotherapy. In M. O’Reilly & J. N. Lester (Eds.), The Palgrave handbook of adult mental health (pp. 558–576). Palgrave Macmillan. [https://doi.org/10.1057/9781137496850_29](https://doi.org/10.1057/9781137496850_29)
43.  [Tay, D.](#c3.xhtml_TNFUK-C003_CIT00043) (2021a). Is the social unrest like COVID-19 or is COVID-19 like the social unrest? A case study of source-target reversibility. Metaphor and Symbol, *36*(2), 99–115.
44.  [Tay, D.](#c3.xhtml_TNFUK-C003_CIT00044) (2021b). Metaphor response categories and distribution between therapists and clients: A case study in the Chinese context. Journal of Constructivist Psychology, *34*(4), 378–394\. [https://doi.org/10.1080/10720537.2019.1697913](https://doi.org/10.1080/10720537.2019.1697913)
45.  [Tay, D.](#c3.xhtml_TNFUK-C003_CIT00045), & Qiu, H. (2022). Modeling linguistic (A)synchrony: A case study of therapist–client interaction. Frontiers in Psychology, *13*. [https://www.frontiersin.org/article/10.3389/fpsyg.2022.903227](https://www.frontiersin.org)
46.  [Valdesolo, P.](#c3.xhtml_TNFUK-C003_CIT00046), & DeSteno, D. (2011). Synchrony and the social tuning of compassion. Emotion, *11*(2), 262–266.
47.  [Watson, J. C.](#c3.xhtml_TNFUK-C003_CIT00047), Goldman, R. N., & Greenberg, L. S. (2011). Humanistic and experiential theories of psychotherapy. In J. C. Norcross, G. R. VandenBos, & D. K. Freedheim (Eds.), History of psychotherapy: Continuity and change (2nd ed., pp. 141–172). American Psychological Association. [https://doi.org/10.1037/12353-005](https://doi.org/10.1037/12353-005)
48.  [Weiste, E.](#c3.xhtml_TNFUK-C003_CIT00048), & Peräkylä, A. (2013). A comparative conversation analytic study of formulations in psychoanalysis and cognitive psychotherapy. Research on Language and Social Interaction, *46*(4), 299–321\. [https://doi.org/10.1080/08351813.2013.839093](https://doi.org/10.1080/08351813.2013.839093)
49.  [Yim, O.](#c3.xhtml_TNFUK-C003_CIT00049), & Ramdeen, K. T. (2015). Hierarchical cluster analysis: Comparison of three linkage measures and application to psychological data. Quantitative Methods for Psychology, *11*(1), 8–21\. [https://doi.org/10.20982/tqmp.11.1.p008](https://doi.org/10.20982/tqmp.11.1.p008)
50.  [Zhang, W.](#c3.xhtml_TNFUK-C003_CIT00050) (2016). Variation in metonymy. Mouton de Gruyter.
51.  [Zhang, W.](#c3.xhtml_TNFUK-C003_CIT00051), Speelman, D., & Geeraerts, D. (2011). Variation in the (non)metonymic capital names in Mainland Chinese and Taiwan Chinese. Metaphor and the Social World, *1*(1), 90–112\. [https://doi.org/10.1075/msw.1.1.09zha](https://doi.org/10.1075/msw.1.1.09zha)
52.  [Zwaan, R.](#c3.xhtml_TNFUK-C003_CIT00052), & Radvansky, G. (1998). Situation models in language comprehension and memory. Psychological Bulletin, *123*(2), 162–185.

# 4 Classification

DOI: [10.4324/9781003360292-4](https://doi.org/10.4324/9781003360292-4)

## Introduction to classification: Predicting groups from objects

In [Chapter 3](#c3.xhtml_c3), the distinction between unsupervised and supervised machine learning was explained. *K*-means clustering was demonstrated as an example of unsupervised learning and applied to measure therapist–client (a)synchrony based on latent groupings of linguistic (dis)similarity. Supervised learning, on the other hand, involves supplying the computer with pre-existing outcome labels. A standard example is *classification* techniques that model relationships between measured properties and existing category/group labels. These techniques can determine if the properties of the objects at hand can be used to reliably classify them into the existing groups. In machine-learning parlance, we assume that there is a mathematical function or mapping between properties and group labels, and the goal is to approximate this function as best as possible. The properties and groups are of a different nature in most cases, precisely because we want to investigate these properties as non-obvious or implicit determinants of group membership. For example, we will revisit the COVID-19 example from [Chapter 3](#c3.xhtml_c3) to see if the four properties of a country/region – GDP per capita, life expectancy, COVID cases per million, and COVID-related deaths per million – can be used to predict the continent that it is located in. A positive result would then imply that such statistics vary systematically across different geographical parts of the world. In discourse analytic contexts, the analogous objective would be to show that linguistic or discursive properties of texts are able to predict inherently non-linguistic classifications.

Logistic regression is a common classification technique that was briefly introduced and demonstrated in [Chapter 3](#c3.xhtml_c3) to validate clustering outcomes. Recall that the validation logic was to treat the emergent group labels as ‘pre-existing’ and take the reverse approach to test if the properties could predict these labels. Just like cluster analysis, there are many techniques, algorithms, or *classifiers* that can be used to perform classification tasks. More comprehensive machine-learning projects will often adopt an approach known as *ensemble learning*, which involves using multiple algorithms and comparing their relative performance or aggregating their outcomes to attain better ‘meta’ results. Major classification algorithms include logistic regression, decision trees, random forests, support vector machine (SVM), naïve bayes, and *k*-nearest neighbors (*k*-NN) ([Aggarwal, 2020](#c4.xhtml_re_TNFUK-C004_CIT00001)). Each of these approaches the task of classification with a fundamentally different basic logic. Additionally, the major principled differences between them include whether they are (1) probabilistic or non-probabilistic, (2) linear or non-linear, and (3) parametric or non-parametric. Probabilistic classifiers like logistic regression and naïve bayes compute the probability of each object belonging to its predicted group, while non-probabilistic ones like *k*-NN and SVM simply output the predicted group as a categorical decision. As the name implies, linear classifiers like logistic regression and naïve bayes categorize objects using linear combinations of the predicting properties. From a geometrical perspective we can think of them as relying on straight lines to demarcate group decision boundaries. Non-linear classifiers like decision trees and *k*-NN, on the other hand, can demarcate objects in various other ways and thus work better with objects that are not linearly separable. Linear classifiers are also likely to be parametric as the predicting properties are required to fulfil certain statistic assumptions, while non-linear classifiers are likely to be non-parametric and, hence, more flexible. The classifier of choice for this chapter is *k*-nearest neighbors, the main reason being that it is conceptually most similar to the subject matter of the previous chapter, *k*-means clustering.

*K*-means clustering and *k*-nearest neighbors both conceptualize (1) objects as points in a Euclidean space, (2) each object property as a dimension in that space, (3) object positions as fixed by their properties, and (4) proximity between objects as a measure of their similarity. These similarities mean that we can afford to be more concise in the present conceptual introduction as many of these points have already been explained in [Chapter 3](#c3.xhtml_c3). Just like *k*-means clustering, the extent to which point (4) is true determines the usefulness of *k*-NN as a classification technique. In some contexts there may, after all, be specific reasons to want to

place objectively similar things in different categories. Unlike clustering, however, there is no need for an optimization procedure of identifying ‘centroids’ and collecting nearby objects to induce group labels. This is because each object in the (training) dataset already has a group label, and the main objective is to *predict* the group label of new or unseen objects based on their (Euclidean) distances to existing ones.

The *k*-NN algorithm is relatively straightforward and intuitive. We start by defining the value of the parameter *k*. While *k* stands for the number of clusters in *k*-means clustering, in *k*-NN it denotes the number of neighbors closest to the object whose group label we want to predict. For any such object, the predicted label is simply the ‘majority label’ among *k* of its most proximate neighbors. The same logic applies when using the *k*-NN algorithm for regression instead of classification, where the outcome is a continuous variable rather than a group label. In this case, the predicted value is derived by averaging the values of the *k* most proximate neighbors. To illustrate *k*-NN classification, let us revisit our COVID-19 scatterplot from [Chapter 3](#c3.xhtml_c3) showing the relative positions of 60 countries/regions along four defining properties, reduced to two dimensions/axes (See [Figure 4.1](#c4.xhtml_f4.1)). Recall that the four properties are first standardized by subtracting each value by the mean and then dividing by the standard deviation. This time, however, the countries/regions are not colored according to the emergent cluster labels. They are, instead, colored according to the pre-existing label of which continent they belong to. The more the same color tends to cluster together, the more likely the properties that defined the countries/regions’ location on the plot would be successful in predicting the continent. Suppose that we want to predict the continent of a new object indicated by the black star. If our defined value of *k*=5, the algorithm locates five neighbors nearest to the black star, with distances indicated by the dotted lines, and identifies the *majority label* among them. Remember that the pictured distance is a 2D simplification of a 4D space, but the idea is the same. Since three out of the five nearest neighbors to our black star are in Asia-Pacific, the predicted continent of the black star will be Asia-Pacific. The same logic can be applied to predict other types of labels, such as various socioeconomic categories, that are hypothesized to be linked with the four defining properties. Also notice that if *k*=1, the predicted label will simply be that of the object’s nearest neighbor. On the other hand, there are different proposed ‘tie-breaks’ to resolve situations where there is no clear majority label. These include choosing a different *k* (especially an odd number), randomly choosing one of the tied labels, or exercising manual judgment with contextual information. According to its official documentation, *scikit-learn* breaks ties by choosing the first that appears in the list of labels. We will be using *scikit-learn* to implement *k*-NN like we did for *k*-means clustering.

Standard applications of *k-*NN begin with the familiar procedure of randomly splitting the dataset into training and testing data, using the training data as reference points to predict the labels of the testing data, and evaluating the predictive accuracy based on the percentage of correctly predicted labels. A good *k-*NN model can then be used to predict labels for new data of interest. Just like for *k*-means clustering, the optimal value of *k* can be determined prior to the analysis, with the most common evaluation criterion being the value that maximizes predictive accuracy. This value is often highly dependent on the nature of the training dataset. For example, larger *k* values are known to be better for datasets with many outliers. Large *k* values are also associated with high bias and low variance. Models with higher bias pay relatively less attention to nuanced relations between predicting features and outcomes, resulting in a simplified model that may *underfit* the data. High bias also implies low variance because the model will be relatively consistent even when fitted to different training datasets.

Smaller *k* values, on the other hand, are associated with low bias and high variance. This means more attention is paid to these nuanced relations. The result is complex models that

*overfit* the training data, vary when applied to different training datasets, and, hence, fail to generalize to testing data. We can intuit this from the case of the lowest possible value *k*=1. Since the horizon of inference is only one neighboring unit, similar objects lying around a wider general zone that may point towards an alternative predicted label are ignored. Note that bias and variance are, by definition, in a trade-off relationship, and how to strike the optimal balance in this *bias-variance tradeoff* across different algorithms remains an interesting question in machine learning ([Fortmann-Roe, 2012](#c4.xhtml_re_TNFUK-C004_CIT00003)). There are two common ways to determine the optimal *k* given these considerations. The first is a rule-of-thumb estimate where *k* equals the square root of the number of data samples, rounded off to the nearest integer. We should therefore have *k*=8 as optimal in our example of 60 countries/regions. The second, which is more comprehensive and will be used in the upcoming case study, is to simply loop through a list of increasing *k* values and choose the one that produces the highest predictive accuracy. This looping approach is similar to the elbow method to determine the optimal number of clusters in [Chapter 3](#c3.xhtml_c3).

## Case study: Predicting therapy types from therapist-client language

The idea of using *k*-means clustering to induce natural groups among sub-transcripts was exploited in [Chapter 3](#c3.xhtml_c3) to address the specific theoretical issue of linguistic (a)synchrony. In psychotherapy, however, research based on natural pre-existing groups is much more common, especially those of a comparative nature. Examples of pre-existing groups include therapy types (e.g., psychoanalysis vs. CBT), speaker (therapist versus client), process and/or outcome categories (good versus bad), treatment phases (early versus late) and so on. While some of these groups are likely to be predictor (e.g., therapy types) and others outcome variables (e.g., outcomes), all have been featured in psychotherapy language and discourse research. [Qiu and Tay (2023)](#c4.xhtml_re_TNFUK-C004_CIT00006), for example, found significant interactions between therapy type (psychoanalysis, humanistic, CBT, eclectic therapy) and speaker as factors influencing language use in a 1-million word corpus. Therapists generally speak in a more logical, formal, and confident way across approaches, but nuanced patterns of variation exist within each approach. Studies involving good versus bad outcomes include comparisons of metaphor ([Levitt et al., 2000](#c4.xhtml_re_TNFUK-C004_CIT00005)) and pronoun usage patterns ([Van Staden & Fulford, 2004](#c4.xhtml_re_TNFUK-C004_CIT00007)). Good outcomes are associated with transformative rather than merely repetitive metaphor use, as well as semantically agentive rather than passive first-person pronouns. [Huston et al. (2019)](#c4.xhtml_re_TNFUK-C004_CIT00004) explored the effects of both outcomes and treatment phases. While good outcomes are reportedly associated with the use of more positive emotion words in the early phase of therapy, no evidence of change in language use from early to late phase was found. [Demiray and Gençöz (2018)](#c4.xhtml_re_TNFUK-C004_CIT00002), however, found that the use of first-person pronouns in pre-verbal positions changed significantly from early to late phases of therapy. It should of course be noted that different studies tend to define variables like outcome quality and treatment phase differently.

Our case study will as usual be presented stepwise below. We will explore if language use in psychotherapy transcripts, measured by the four LIWC summary variables, can satisfactorily discriminate between three therapy types (psychoanalysis, CBT, and humanistic therapy) that underpin them. Besides addressing research questions on linguistic variation across therapy types, basic classification techniques like *k*-NN allow practitioners to self-evaluate if their own linguistic practices align with others following the same therapy approach. It is also worth noting that different from studies that use standard means-comparison techniques like t-tests or ANOVA to derive general conclusions about whether two or more groups differ, *k*-NN places the study in a more direct predictive context. This allows us a more straightforward way to assign predicted group membership to newly collected / observed transcripts.

### Step 1: Data and LIWC scoring

Given the objective of our case study and the stated conceptual similarities between *k*-means clustering and *k*-NN, it would seem that we can reuse the dataset from [Chapter 3](#c3.xhtml_c3), which are sub-transcripts of three dyads each representing a therapy type. We would then simply use the same LIWC scores as predictors and the pre-existing label of therapy type as the predicted outcomes. However, this approach would, in fact, not be advisable. The main reason is that while the point of [Chapter 3](#c3.xhtml_c3) was to measure synchrony on a dyadic basis by clustering transcripts produced by the same therapist and client, it is better here to use random transcripts of different therapists and clients to avoid within-dyad similarities from confounding within-therapy type similarities. In other words, we want the potential similarities among transcripts to be attributable to their therapy types rather than the fact that they come from the same people. There are statistical methods to control for such confounds in cases where alternative datasets are not feasible, such as *mean-centering* and fitting *multilevel models*, but they are beyond the present scope. We will therefore use a different dataset of 150 transcripts randomly sampled across different phases of treatment, 50 each from psychoanalysis (251,172 words), CBT (254,913 words), and humanistic therapy (251,926 words). Furthermore, unlike [Chapter 3](#c3.xhtml_c3), each transcript is not sub-divided into therapist and client utterances as we will be focusing on the predictive potential of language use in general. [Table 4.1](#c4.xhtml_t4.1) shows the LIWC scores for all 150 sessions across the three therapy types. Note that the sessions are non-consecutive.

[*Table 4.1*](#c4.xhtml_re_t4.1) Summary variable scores for transcripts across three therapy types

| Session | Psychoanalysis | CBT | Humanistic |
| --- | --- | --- | --- |
| Ana | Cl | Auth | Tone | Ana | Cl | Auth | Tone | Ana | Cl | Auth | Tone |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 15.17 | 14.04 | 86.52 | 3.15 | 8.49 | 15.99 | 92.94 | 51.18 | 5.99 | 12.05 | 89.67 | 33.92 |
| 2 | 9.34 | 33.42 | 85.29 | 19.33 | 15.12 | 25.32 | 92.85 | 58.51 | 9 | 13.76 | 89.37 | 35.98 |
| 3 | 13.34 | 31.25 | 85.28 | 35.86 | 5.35 | 20.47 | 92.83 | 50.54 | 3.37 | 28.34 | 88.31 | 44.79 |
| 4 | 16.81 | 19.45 | 84.5 | 71.95 | 4.59 | 14.94 | 92.75 | 60.95 | 4.05 | 25.41 | 87.67 | 47.29 |
| 5 | 7.8 | 24.39 | 84.14 | 37.45 | 6.27 | 12.79 | 90.42 | 71.04 | 15.47 | 22.87 | 87.61 | 52.98 |
| 6 | 13.34 | 31.05 | 83.34 | 80.62 | 4.79 | 33.69 | 88.52 | 45.91 | 16.14 | 22.22 | 85.27 | 40.3 |
| 7 | 9.74 | 18.65 | 82.39 | 17.22 | 6.76 | 16.41 | 88.04 | 50.45 | 9.76 | 17.3 | 84.89 | 39.14 |
| 8 | 14.88 | 70.88 | 78.39 | 34.27 | 6.09 | 16.98 | 86.3 | 43.6 | 7.8 | 23.77 | 84.25 | 52.62 |
| 9 | 12.39 | 55.84 | 77.9 | 19.38 | 6.27 | 18.84 | 85.88 | 78.6 | 7.23 | 45.65 | 84.16 | 30.59 |
| 10 | 6.8 | 28 | 77.51 | 44.32 | 5.26 | 19.92 | 83.7 | 81.93 | 3.7 | 18.59 | 83.79 | 53.46 |
| 11 | 15.05 | 33.74 | 77.48 | 16.63 | 4.97 | 23.68 | 82.26 | 75.61 | 13.49 | 29.84 | 81.4 | 38.44 |
| 12 | 11.95 | 24.91 | 76.85 | 44.43 | 10.32 | 21.19 | 80.48 | 44.49 | 7.4 | 19 | 80.6 | 33.32 |
| 13 | 19.59 | 64.84 | 75.72 | 44.54 | 9.28 | 20.66 | 79.56 | 33.91 | 8.33 | 25.57 | 79.57 | 47.62 |
| 14 | 18.31 | 50.8 | 75.56 | 74.48 | 4.86 | 33.87 | 76.55 | 18.63 | 9.76 | 21.19 | 79.31 | 20.22 |
| 15 | 22.5 | 62.65 | 75.17 | 68.28 | 5.75 | 32.15 | 76.13 | 64.51 | 5.65 | 47.84 | 78.43 | 43.22 |
| 16 | 10.12 | 42.86 | 74.43 | 39.62 | 9.75 | 66 | 75.88 | 26.93 | 12.23 | 34.34 | 77.4 | 37.81 |
| 17 | 5.28 | 38.44 | 74.36 | 45.29 | 4.23 | 38.41 | 73.35 | 34.36 | 8.36 | 19.96 | 77.04 | 26.94 |
| 18 | 9.22 | 56.6 | 73.03 | 45.39 | 11.4 | 34.03 | 70.42 | 35.74 | 8.02 | 33.58 | 75.97 | 46.55 |
| 19 | 11.54 | 39.55 | 72.72 | 61.63 | 6.11 | 82.13 | 70.28 | 44.49 | 6.41 | 65.26 | 75.86 | 44.72 |
| 20 | 20.18 | 44.24 | 72.55 | 41.42 | 6.53 | 76.84 | 68.99 | 43.18 | 11.81 | 72.85 | 75.38 | 35.53 |
| 21 | 15.57 | 62.09 | 72.03 | 57.66 | 7.26 | 46.03 | 67.41 | 44.42 | 25.06 | 50.5 | 72.96 | 36.25 |
| 22 | 6.81 | 28.55 | 69.6 | 27.03 | 8.36 | 83.54 | 64.03 | 44.83 | 5.81 | 30.36 | 71.72 | 42.36 |
| 23 | 17.73 | 21.95 | 69.21 | 60.4 | 10.75 | 44.33 | 61.92 | 47.22 | 5.76 | 34.66 | 70.68 | 39.84 |
| 24 | 7.39 | 69.04 | 69 | 72.32 | 15.69 | 80.49 | 60.4 | 65.98 | 6.39 | 73.28 | 70.47 | 39.13 |
| 25 | 13.05 | 67.06 | 68.92 | 53.45 | 11.37 | 87.56 | 59.66 | 46.79 | 2.53 | 31.73 | 69.25 | 58.63 |
| 26 | 8.23 | 41.19 | 68.69 | 21.42 | 7.63 | 46.31 | 59.13 | 46.03 | 3.63 | 46.31 | 68.51 | 46.11 |
| 27 | 14.09 | 75.14 | 68.64 | 45.02 | 12.74 | 90.6 | 57.11 | 72.19 | 10.81 | 56.49 | 67.51 | 61.87 |
| 28 | 17.92 | 34.94 | 68.1 | 7.06 | 9.65 | 93.44 | 56.84 | 94.84 | 3 | 31.11 | 63.51 | 64.73 |
| 29 | 13.35 | 49.12 | 67.98 | 40.97 | 8.14 | 75.07 | 56.45 | 46.54 | 3.93 | 55.31 | 63.04 | 66.47 |
| 30 | 5.37 | 41.6 | 66.14 | 35.49 | 19.2 | 92.56 | 56.03 | 75.48 | 13.48 | 74.24 | 62.15 | 65.14 |
| 31 | 5.68 | 53.93 | 65.38 | 65.68 | 17.9 | 88.02 | 54.4 | 64.12 | 21.1 | 44.3 | 60.26 | 21.73 |
| 32 | 23.58 | 50.61 | 64.29 | 86.79 | 13.77 | 89.53 | 51.86 | 71.25 | 14.26 | 60.8 | 59.47 | 34.18 |
| 33 | 29.3 | 44.91 | 63.57 | 70.14 | 11.88 | 92.89 | 51.82 | 62.78 | 10.64 | 56.62 | 57.91 | 65.72 |
| 34 | 6.11 | 68.1 | 62.25 | 64.04 | 8.35 | 91.88 | 50.45 | 85.78 | 4.44 | 77.66 | 56.43 | 59.24 |
| 35 | 17.55 | 54.6 | 62.01 | 41.44 | 15.4 | 90.23 | 50.24 | 58.7 | 3.59 | 58.22 | 55.25 | 62.36 |
| 36 | 6.86 | 72.46 | 60.4 | 16.54 | 4.6 | 81.59 | 50.22 | 39.11 | 4.78 | 68.84 | 55.12 | 30.38 |
| 37 | 21.26 | 71.2 | 58.98 | 82.83 | 10.53 | 93.57 | 50.21 | 69.14 | 17.35 | 73.35 | 51.41 | 25.77 |
| 38 | 7.71 | 58.64 | 57.4 | 39.98 | 16.37 | 92.4 | 48.83 | 74.9 | 10.82 | 71.38 | 50.59 | 41.91 |
| 39 | 30.34 | 65.4 | 56.89 | 62.38 | 9.17 | 94.7 | 47.28 | 74.81 | 5.44 | 77.45 | 49.75 | 25.77 |
| 40 | 17.25 | 25.91 | 56.56 | 75.07 | 16.87 | 93.37 | 46.92 | 61.21 | 8.91 | 61.91 | 47.73 | 52.5 |
| 41 | 9.03 | 28.76 | 56.05 | 34.75 | 7.51 | 95.9 | 46.58 | 55.78 | 6.11 | 94.37 | 42.3 | 24.95 |
| 42 | 5.24 | 32.06 | 55.45 | 27.77 | 15.01 | 91.05 | 44.97 | 74.45 | 13 | 66.53 | 40.02 | 43.36 |
| 43 | 7.29 | 55.85 | 54.73 | 27.97 | 24.48 | 87.23 | 43.96 | 72.94 | 9.04 | 85.29 | 33.51 | 36.94 |
| 44 | 19.57 | 62.62 | 50.87 | 71.48 | 17.91 | 88.03 | 40.12 | 51.58 | 6.64 | 78.97 | 32.89 | 24.8 |
| 45 | 37.39 | 57.16 | 45.17 | 70.29 | 8.73 | 59.25 | 39.23 | 35.19 | 19.37 | 73.3 | 31.49 | 40.83 |
| 46 | 7.48 | 44.18 | 38.18 | 14.34 | 12.06 | 90.37 | 39.1 | 58.91 | 21.72 | 65.42 | 30.42 | 35.35 |
| 47 | 5.7 | 81.48 | 34.72 | 6.73 | 8.77 | 96.26 | 37.95 | 86.43 | 15.09 | 89.27 | 29.11 | 32.58 |
| 48 | 21.78 | 82.88 | 32.67 | 76 | 7.65 | 98.19 | 34.35 | 76.51 | 6.65 | 92.54 | 28.21 | 32.43 |
| 49 | 9.36 | 81.69 | 27.73 | 14.44 | 5.27 | 91.81 | 33.42 | 87.93 | 4.07 | 86.05 | 27.9 | 40.11 |
| 50 | 8.64 | 83.22 | 22.22 | 58.9 | 7.78 | 81.71 | 31.38 | 14.56 | 11.88 | 71.44 | 27.85 | 41.37 |

It is now a good idea to make use of our pre-existing group labels to generate 2D-scatterplots like those in [Chapter 3](#c3.xhtml_c3) and the COVID-19 example above. This visualization strategy gives us an initial visual estimation of how likely the therapy types are distinguishable on the basis of LIWC scores. We first import the required libraries and dataset, and just like in [Chapter 3](#c3.xhtml_c3), standardize the LIWC scores using *scikit-learn*’s StandardScaler feature. Note that instead of setting ‘session’ as the index column in order to facilitate subsequent data visualization, as was done in [Chapter 3](#c3.xhtml_c3), we now assign it to the therapy type of each transcript.

*   *#import Python libraries*
*   import numpy as np
*   import pandas as pd
*   import matplotlib.pyplot as plt
*   import seaborn as sns
*   from sklearn import metrics
*   from sklearn.preprocessing import StandardScaler
*   from sklearn.neighbors import KNeighborsClassifier
*   *#import dataset and scale scores*
*   data=pd.read_csv(‘data.csv’,index_col=‘Type’)
*   scaler=StandardScaler()
*   data=pd.DataFrame(scaler.fit_transform(data),columns=data.columns,index=data.index)

The following code will then employ principal components analysis to reduce our four properties/dimensions to two dimensions, just like in [Chapter 3](#c3.xhtml_c3), and plot the objects/transcripts in this 2D-space. Note that the transcripts are now color-coded by therapy type.

*   *#reduce dataset to 2D and plot distribution of pre-existing groups*
*   from sklearn.decomposition import PCA as sklearnPCA
*   pca = sklearnPCA(n_components=2)
*   data2D=pd.DataFrame(pca.fit_transform(data),columns=[‘Dim_1’,‘Dim_2’],index=data.index)
*   sns.scatterplot(data=data2D,x=‘Dim_1’,y=‘Dim_2’,hue=‘Type’)

The resulting scatterplot is shown in [Figure 4.2](#c4.xhtml_f4.1).

![A scatterplot illustrating the logic of predicting group labels with the k-NN algorithm](OEBPS/images/fig4.1.jpg)

[*Figure 4.1*](#c4.xhtml_re_f4.1) Predicting group labels with *k*-NN

Recall that each transcript’s position is fixed by its four LIWC scores, which have been standardized and reduced to two dimensions. The spatial distance between transcripts therefore reflects their similarity based on these scores. Similar to the COVID-19 example above, the more transcripts of the same color (i.e., therapy type) cluster together, the better the scores would be at predicting the types. It appears that [Figure 4.2](#c4.xhtml_f4.1) is less satisfactory than [Figure 4.1](#c4.xhtml_f4.2) in this regard. All three colors overlap to a considerable extent, which implies that predicting the label of objects based on the majority vote of their *k* neighbors would be less than straightforward. As always, however, visualizations provide only estimates to be confirmed by the actual *k*-NN process described next.

![A scatterplot showing a high degree of overlap between the transcripts in terms of their LIWC scores](OEBPS/images/fig4.2.jpg)

[*Figure 4.2*](#c4.xhtml_re_f4.2) Scatterplot of distribution of transcripts across therapy types

### Step 2: *k*-NN and model validation

Similar to Monte Carlo simulations ([Chapter 2](#c2.xhtml_c2)) and other supervised techniques in general, we now randomly split the dataset into training and testing data, using the latter to evaluate the predictive accuracy of a model fitted with the former. Before using *train_test_split* to do so, we first separate the four standardized LIWC scores and the outcome group labels into two arrays X and y, respectively, so that we can later tell Python to treat them as predictors and outcomes, respectively, when fitting the *k*-NN model. This procedure applies generally to all types of predictive modeling (e.g., linear and logistic regression) with Python. The code below assigns the four variable scores in our dataframe to X, and the group labels that were set as the dataframe index to y.

*   *#create arrays for the predictors and outcome*
*   X=data.values
*   y=data.index.values

We then randomly split X and y into training and testing datasets (X_train, X_test, y_train, y_test) as before. Doing so will not jumble up the order of the transcripts in the datasets. That is to say, each row across X_train and y_train, as well as X_test and y_test, will still point to the same transcript accordingly. Recall that *test_size* determines the ratio of this split, which is set to 75:25 here. We therefore have 112 transcripts in the training dataset and 38 in the testing dataset. Additionally, because our transcripts have pre-existing group labels, it would be desirable to ensure that the training and testing datasets maintain the proportion of group labels (i.e., therapy types) in the entire dataset. We can do this by specifying *stratify*=*y*, which tells Python to perform stratified random sampling based on the frequencies observed in *y*, the group labels. We will discuss the limitations and alternatives to this ‘one-off’ splitting approach towards the end of the chapter.

*   *#generate random training set with stratify*=*y to ensure fair split among types*
*   from sklearn.model_selection import train_test_split
*   X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state=0, stratify=y)

We are now ready to determine the optimal value of *k*, or the number of neighbors to consider when determining the majority label. As explained above, this is done by simply looping through a list of *k* from 1 to a specified maximum number (*k*=20 is often sufficient), fitting a *k*-NN model using the training data in each iteration, computing predictive accuracies, and at the end of the loop identifying the *k* with the highest accuracy. It is usually enough to consider *test_accuracy* but we will introduce two additional measures for illustrative purposes below.

*   *test_accuracy*: this is the usual measure. We fit/train the model using the training data, apply this model onto the testing data only, and compute the percentage of correctly predicted group labels among the testing data.
*   *train_accuracy*: we fit/train the model using the training data, apply this model back onto the training data, and compute the percentage of correctly predicted group labels among the training data.
*   *overall_accuracy:* we fit/train the model using the training data, apply this model back onto the whole dataset (i.e., training + testing), and compute the percentage of correctly predicted group labels among the whole dataset.

The main purpose of illustrating the three different measures is to illustrate the earlier conceptual point on *bias-variance tradeoff.* Recall that lower *k* values result in more complex models that do not generalize beyond training data well. This implies that lower *k* values will often have higher train_accuracy than test_accuracy. Higher *k* values, on the other hand, may show the opposite. The overall_accuracy generally lies somewhere between train_accuracy and test_accuracy. These will be made visually apparent by plotting the values later.

The code below will perform the loop and generate a plot of these accuracy measures against the values of *k*. We first define the range of *k* to be tested using *np.arange*. Note that to set the maximum *k* to 20, we should define *np.arange*(1,21) because the upper bound (21) is exclusive. Three empty arrays of this range are then generated with *np.empty*. These serve as placeholders to store the forthcoming accuracy measures. It is interesting to note that these arrays are strictly speaking not ‘empty’, but filled with random numbers that will be overwritten by the measures later. We can also use *np.zeros* instead of *np.empty,* the only difference being that the placeholder arrays would be filled with zeroes instead. However, this is marginally slower since Python has to explicitly set the zeroes.

*   *#setup arrays to store various predictive accuracies*
*   neighbors = np.arange(1, 21)
*   test_accuracy = np.empty(len(neighbors))
*   train_accuracy = np.empty(len(neighbors))
*   overall_accuracy = np.empty(len(neighbors))

We then initiate the for-loop that will iterate 20 times in our example, each time incrementing *k* by 1\. A *k*-NN model is fitted each time specifying *X_train* and *y_train* as the training predictors and labels, respectively. The three different accuracy measures are computed in turn using *knn.score* and stored in the arrays described above. Note the use of *enumerate* instead of *range* ([Chapter 2](#c2.xhtml_c2)). The main difference is that *range* iterates over just one numerical range but *enumerate* iterates over what are known as *tuples*, or ordered pairs. We need the latter here because if we use *for k in range(1,21)* and then store the accuracy measures as *test_accuracy[k]*, there would be a conflict between *k* starting at 1 (the minimum number of neighbors) and the first element of the array being *test_accuracy[0]* instead of *test_accuracy[1]*. Having an ordered pair *i*, *k* resolves this issue.

*   *#loop over values of k, fitting a k-NN model and computing accuracies each time*
*   for i, k in enumerate(neighbors):
*   knn = KNeighborsClassifier(n_neighbors=k)
*   knn.fit(X_train, y_train)
*   *#compute accuracy on the testing set*
*   test_accuracy[i] = knn.score(X_test, y_test)
*   *#compute accuracy on the training set*
*   train_accuracy[i] = knn.score(X_train, y_train)
*   *#compute accuracy on the whole set*
*   overall_accuracy[i] = knn.score(X, y)

We now have three arrays of accuracy measures, which, if examined individually, will show the corresponding values from *k*=1 to 20\. As described above, they are derived from computing the percentage of correctly predicted labels using the trained model on the testing, training, and whole dataset, respectively. The following code will plot these results on the same axis for convenient visualization. A fourth derived measure – *average accuracy* – which is simply the average of the three measures at each *k*, is also included. [Figure 4.3](#c4.xhtml_f4.3) shows this plot.

![Four superimposed line plots showing how testing, training, overall, and average accuracy vary across different k values](OEBPS/images/fig4.3.jpg)

[*Figure 4.3*](#c4.xhtml_re_f4.3) Plot of accuracy for different *k* values

*   *#generate plot. note that the plot illustrates bias-variance tradeoff*
*   plt.title(‘Accuracy with different k’)
*   plt.plot(neighbors, test_accuracy, label = ‘Testing accuracy’)
*   plt.plot(neighbors, train_accuracy, label = ‘Training accuracy’)
*   plt.plot(neighbors, overall_accuracy, label = ‘Overall accuracy’)
*   plt.plot(neighbors,(test_accuracy+train_accuracy+overall_accuracy)/3, ’:‘label = ‘Average’)
*   plt.legend()
*   plt.xticks(neighbors)
*   plt.xlabel(‘Number of neighbors’)
*   plt.ylabel(‘Accuracy’)
*   plt.show()

The plot visualizes the bias-variance tradeoff mentioned earlier. Training accuracy starts off higher than testing accuracy but becomes lower at some high *k* values, while overall accuracy lies in between throughout. Assuming equal consideration of all three measures, the dotted average accuracy line is highest at *k*=1, suggesting this to be the optimal *k* value. However, recall that in many cases *k*=1 is likely to lead to overfitting and lower testing accuracy (0.68 here), which is less ideal if predicting the group labels of new objects is of primary importance. It is therefore reasonable in this case to go for the highest testing accuracy score, giving us an optimal *k*=4\. Note that *k*=4 also results in the second highest average accuracy.

The important point to bear in mind is that there is not always an objectively ‘correct’ decision when determining optimal parameters for classification and other data analytic tasks. Instead, the best decision may require careful consideration of different factors, the most important of which is the exact objective of the analysis at hand.

Having found the optimal *k*, the following code simply (re)fits a *k*-NN model onto the training data by specifying *k*=4 and (re)printing the test, train, and overall accuracy measures. We say refit and reprint because these were actually already done during the fourth iteration of the loop above when searching for optimal *k*, but repeating them makes things clearer. The resulting accuracy measures should match those in [Figure 4.3](#c4.xhtml_f4.3).

*   *#(re)fit the model to the training data, specifying optimal k*
*   knn = KNeighborsClassifier(n_neighbors=4)
*   knn.fit(X_train,y_train)
*   *#(re)print accuracy measures (test, train, overall)*
*   knn.score(X_test, y_test)
*   knn.score(X_train, y_train)
*   knn.score(X, y)

The accuracy measures give us an overall idea of how well the *k*-NN model can predict therapy types from transcript LIWC scores. Bringing our focus back to the most commonly used test accuracy score, which is 0.71 (71%) in this case, we conclude that 27 out of the 38 transcripts in our test dataset were correctly predicted. This can be considered an adequate form of model validation for basic purposes, similar to the logistic regression approach used in [Chapter 3](#c3.xhtml_c3). However, we might want to know further details like how this accuracy varies across the three therapy types, because a generic ‘global’ measure may not always work well. Taking an extreme example, if 99% of our dataset comprises of just one therapy type, our model would be measured as 99% accurate even if it just blindly predicts everything to be that type. There are, in fact, a number of more nuanced model validation measures that we will now introduce. The first step is, as before, to generate a confusion matrix that reveals the distribution of correct and wrong predictions by therapy types. The code below will first generate the predicted labels (*test_pred*) from our model on the testing dataset, and then cross tabulate this with the actual labels (*y_test*) to produce a 3x3 confusion matrix. Specifying *y_test* before *test_pred* will position the former as rows and the latter as columns, which is the standard convention for observed and predicted values, respectively. Note the additional specification of *labels*=*[“CBT”, “HUM”, “PA”]* to tell Python to arrange the rows in this sequence (HUM=humanistic therapy, PA=psychoanalysis). If unspecified like in [Chapter 3](#c3.xhtml_c3), the order will be based on the sequence in which the labels appear in the data.

*   *#predict labels for the testing set*
*   test_pred = knn.predict(X_test)
*   *#generate confusion matrix*
*   metrics.confusion_matrix(y_test, test_pred, labels=[“CBT”, “HUM”, “PA”])

The confusion matrix is shown below with descriptive labels added.

**   CBT HUM PA**

**CBT**  [12    1   0]

**HUM**  [ 1    8   4]

**PA**   [ 4    1   7]

Recall that the top-left to bottom-right diagonal indicates correct predictions where actual and predicted labels match. The diagonal sum (12+8+7=27) as well as total sum (38) tally with the accuracy score calculated above. Beyond this global accuracy measure, we can derive further information by looking across each row of actual values, and then down each column of predicted values. Looking across the first row, 12 CBT transcripts were correctly predicted as CBT, 1 CBT transcript was wrongly predicted as HUM, and no CBT transcript was wrongly predicted as PA, yielding a percentage of 92%. This is clearly the highest compared to the HUM (62%) and PA rows (58%). These percentages express the ratio of the number of *true positives* (i.e., CBTs correctly identified as CBT) to the sum of *true positives* and *false negatives* (CBTs incorrectly identified as something else). This is known as the *recall* score, which measures the ability of a model to find all instances of a certain group.

| <mrow><mi>R</mi> <mi>e</mi> <mi>c</mi> <mi>a</mi> <mi>l</mi> <mi>l</mi> <mo>=</mo> <mfrac><mrow><mtext>True</mtext>  <mtext>positives</mtext></mrow> <mrow><mtext>True</mtext>  <mtext>positives</mtext> <mo>+</mo> <mtext>False</mtext>  <mtext>negatives</mtext></mrow></mfrac></mrow> |  |

Now let us look down the columns to derive a slightly different metric. Looking down the first column, 12 CBT transcripts were correctly predicted as CBT, and 1 HUM transcript and 4 PA transcripts were wrongly predicted as CBT. This time, CBT scores only 71%, which is lower than HUM (80%) but higher than PA (56%). These percentages express the ratio of the number of *true positives* (CBTs correctly identified as CBT) to the sum of *true positives* and *false positives* (something else incorrectly identified as CBTs). This is known as the *precision* score, which measures the accuracy of a model in not mistaking negatives as positives.

| <mrow><mi>P</mi> <mi>r</mi> <mi>e</mi> <mi>c</mi> <mi>i</mi> <mi>s</mi> <mi>i</mi> <mi>o</mi> <mi>n</mi> <mo>=</mo> <mfrac><mrow><mtext>True</mtext>  <mtext>positives</mtext></mrow> <mrow><mtext>True</mtext>  <mtext>positives</mtext> <mo>+</mo> <mtext>False</mtext>  <mtext>positives</mtext></mrow></mfrac></mrow> |  |

Therefore, high recall does not entail high precision, the contrasting results of CBT and HUM being illustrative. What are the implications of these different nuanced measures? In general, a model with high recall but low precision for a group (CBT) is able to identify many group members, but it is also more likely to misidentify non-group members as members. This is a case of quantity over quality because many members are identified at the expense of wrong identification of non-members. Conversely, a model with high precision but low recall (HUM) is not as good as identifying group members, but it is less likely to misidentify non-group members as members. This means quality over quantity because while some members are missed, the identifications made are more likely to be correct.

Putting this into our present context of a language-based model, it seems that CBT has a set of linguistic characteristics (as measured by LIWC) that are shared by a large number of its transcripts, but also occur more than occasionally in transcripts of other therapy types. At the other end, HUM has a narrower core of characteristics that clearly define a fair number of its transcripts, which at the same time are rarely seen in other therapy types. This is yet another example of a potential hypothesis emerging from the model validation process, similar to the Monte Carlo simulations in [Chapter 2](#c2.xhtml_c2). We will discuss this overlooked dimension of data analytics in greater detail in the concluding chapter of this book.

Besides global accuracy, recall, and precision, there is yet another measure known as the *F1* score that is essentially an averaged measure of recall and precision. We can think of it as evaluating the extent to which positive predictions turned out to be correct, balancing the two types of errors (*false negatives* and *false positives*). The *F1* score is the weighted harmonic mean of the recall and precision, which differs from the arithmetic mean by giving less weightage to large values and more to small values.

| <mtable columnalign="left"><mtr><mtd><mi>F</mi> <mn>1</mn> <mo>=</mo> <mfrac><mrow><mn>2</mn> <mtext>* Recall * Precision</mtext></mrow> <mrow><mtext>Recall</mtext> <mo>+</mo> <mtext>Precision</mtext></mrow></mfrac> <mi>o</mi> <mi>r</mi></mtd></mtr> <mtr> <mtd><mfrac><mrow><mtext>True positives</mtext></mrow> <mrow><mtext>True positives</mtext> <mo>+</mo> <mn>0.5</mn> <mfenced><mrow><mtext>False positives</mtext> <mo>+</mo> <mtext>False negatives</mtext></mrow></mfenced></mrow></mfrac></mtd></mtr></mtable> |  |

It turns out that *scikit-learn* provides a convenient way to generate all the above measures in a table known as a *classification report.* This can be done in one line of code below. Be mindful to consistently specify *y_test* before *test_pred* to avoid mistakes. [Table 4.2](#c4.xhtml_t4.2) shows the resulting classification report.

[*Table 4.2*](#c4.xhtml_re_t4.2) Classification report for testing data

|   | Precision | Recall | f1-score | Support |
| --- | --- | --- | --- | --- |
| CBT | 0.71 | 0.92 | 0.80 | 13 |
| HUM | 0.80 | 0.62 | 0.70 | 13 |
| PA | 0.64 | 0.58 | 0.61 | 12 |
| **accuracy** |  |  | 0.71 | 38 |
| macro avg | 0.71 | 0.71 | 0.70 | 38 |
| weighted avg | 0.72 | 0.71 | 0.70 | 38 |

*   *#generate classification report*
*   print(metrics.classification_report(y_test, test_pred))

The first three columns show the precision, recall, and f1-scores corresponding to each of the three groups. The *support* column refers to the number of samples in the (test) dataset upon which these scores are computed. The equal distribution across groups is a result of our earlier specification of *stratify*=*y* when splitting the original dataset into train and test data. Without this specification, the three groups may be unevenly represented, leading to potentially misleading measures. The *accuracy* measure in the fourth row is simply the global accuracy score described above, where 27 out of 38 transcripts in the test dataset (71%) were correctly predicted. Notice that the *support* value is now 38 since the accuracy measure is based on all 38 transcripts. In the bottom two rows, we have the *macro average* and *weighted average* for the precision, recall, and f1-scores. The macro average is simply the arithmetic mean of each score across all three groups, and can be reported as an overall evaluation of the model. The weighted average, on the other hand, is a proportional measure based on the sample size of each group. For example, the weighted precision average is 0.71 * (13/38) + 0.80 * (13/38) + 0.64* (12/38) = 0.72\. The two types of averages do not differ much in this case because of the evenly distributed groups. Some analysts recommend the *weighted f1-score* as a means to evaluate and compare different classification models like *k*-NN, rather than the simple global accuracy measure.

The model validation process described above was fairly extensive and produces different nuanced measures that gives us general confidence that language is predictive of therapy types. These measures are nevertheless based on just one random train-test dataset split made at the beginning, and there is always a chance of a biased selection leading to misleading predictive accuracy measures. A potential solution introduced in [Chapter 2](#c2.xhtml_c2) is to use a resampling approach where different training and testing datasets are drawn from the original data. Five different sets of training data each comprising a contiguous block of session transcripts were purposively chosen back then to test which treatment phase is most amenable to simulation. The contiguity of sessions needed to be preserved because the session sequence was analytically relevant, as will again be the case for our time series analyses in [Chapter 5](#c5.xhtml_c5).

In statistical parlance, this implies that the data were not *independently and identically distributed* because sequential relationships between sessions were assumed. In the present case however, because session sequence is not relevant and the transcripts are randomly drawn from different dyads, we can draw multiple random training and testing datasets with

a widely used approach known as *k-folds cross validation*. The idea is straightforward – the *k*-value represents a chosen number of *folds*, or the number of equally sized groups the original dataset is randomly split into. Typical values include *k*=5 or *k*=10\. The first fold is then treated as the testing data, the remaining data are used to train the model, and the accuracy measures above computed. Setting *k*=5 thus implies a 20%–80% split between testing and training data, and *k*=10 a 10%–90% split. The process is then repeated for all folds, giving us *k* number of accuracy measures in the end. This way, all parts of the data will at some point be used as training and testing data in a non-overlapping way, allowing an unbiased evaluation of the model at hand. Some analysts also advocate first splitting the dataset into training and testing data, and then performing cross-validation on the training data only – in other words, to not touch the testing data until we are satisfied with the model’s performance on training data. The final list of *k* accuracy measures is useful in several ways. Besides simply averaging them to derive an overall evaluation, they can reveal potential problems. For example, a large variance or inconsistency among the values suggests that the model is unable to provide consistent predictions, signaling the need to refit the model – with a different *k* number of neighbors, in this case.

The following code imports the necessary package from *scikit-learn* and performs k-folds cross validation specifying (1) the previously instantiated *k-NN* classifier with four neighbors (*knn*), (2) the original unsplit dataset (*X* and *y*), and (3) ten folds (*cv*=10). We can also specify the type of evaluation score needed. Options include accuracy (the global measure described above) as well as precision, recall, and f1. All ten scores and their average are then printed out.

*   *#k-folds cross validation*
*   from sklearn.model_selection import cross_val_score
*   cv_scores = cross_val_score(knn, X, y, cv=10, scoring=‘accuracy’)
*   print(cv_scores)
*   print(“Average 10-Fold CV Score:”,(np.mean(cv_scores)))

Our ten scores in this case are as follows, giving an average of 0.567.

[0.46666667, 0.46666667, 0.53333333, 0.46666667, 0.33333333, 0.6, 0.8, 0.73333333, 0.6, 0.66666667]

There is cause for concern here because the average is substantially lower than the earlier classification report figures (all >0.7), and the large variability in the ten scores suggests that our model cannot consistently provide accurate predictions on different sets of unseen data. Possible solutions include going back to the drawing board and refitting the *k*-NN model with a different *k* value, or retreating even further to reconsider the transcript dataset. We will not illustrate the whole process again, as the more important point being made is that model fitting and validation in real-world situations require careful investigative work, and sometimes *iterative* action – something we will again observe in [Chapter 5](#c5.xhtml_c5).

## Python code used in this chapter

The Python code used throughout the chapter is reproduced in sequence below for readers’ convenience and understanding of how the analysis gradually progresses.

*   *#import Python libraries*
*   import numpy as np
*   import pandas as pd
*   import matplotlib.pyplot as plt
*   import seaborn as sns
*   from sklearn import metrics
*   from sklearn.preprocessing import StandardScaler
*   from sklearn.neighbors import KNeighborsClassifier
*   *#import dataset and scale scores*
*   data=pd.read_csv(‘data.csv’,index_col=‘Type’)
*   scaler=StandardScaler()
*   data=pd.DataFrame(scaler.fit_transform(data),columns=data.columns,index=data.index)

**Initial visualization of pre-existing groups**

*   *#reduce dataset to 2D and plot distribution of pre-existing groups*
*   from sklearn.decomposition import PCA as sklearnPCA
*   pca = sklearnPCA(n_components=2)
*   data2D=pd.DataFrame(pca.fit_transform(data),columns=[‘Dim_1’,‘Dim_2’],index=data.index)
*   sns.scatterplot(data=data2D,x=‘Dim_1’,y=‘Dim_2’,hue=‘Type’)

**The** ***k*_NN process**

*   *#create arrays for the predictors and outcome*
*   X=data.values
*   y=data.index.values
*   *#generate random training set with stratify*=*y to ensure fair split among types*
*   from sklearn.model_selection import train_test_split
*   X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.25, random_state=0, stratify=y)
*   *#setup arrays to store various predictive accuracies*
*   neighbors = np.arange(1, 21)
*   test_accuracy = np.empty(len(neighbors))
*   train_accuracy = np.empty(len(neighbors))
*   overall_accuracy = np.empty(len(neighbors))

**Determine the optimal value of k**

*   *#loop over values of k, fitting a k-NN model and computing accuracies each time*
*   for i, k in enumerate(neighbors):
*   knn = KNeighborsClassifier(n_neighbors=k)
*   knn.fit(X_train,y_train)
*   #compute accuracy on the testing set
*   test_accuracy[i] = knn.score(X_test, y_test)
*   #compute accuracy on the training set
*   train_accuracy[i] = knn.score(X_train, y_train)
*   #compute accuracy on the whole set
*   overall_accuracy[i] = knn.score(X, y)
*   *#generate plot. note that the plot illustrates bias-variance tradeoff*
*   plt.title(‘Accuracy with different k’)
*   plt.plot(neighbors, test_accuracy, label = ‘Testing accuracy’)
*   plt.plot(neighbors, train_accuracy, label = ‘Training accuracy’)
*   plt.plot(neighbors, overall_accuracy, label = ‘Overall accuracy’)
*   plt.plot(neighbors,(test_accuracy+train_accuracy+overall_accuracy)/3, ‘:’,label = ‘Average’)
*   plt.legend()
*   plt.xticks(neighbors)
*   plt.xlabel(‘Number of neighbors’)
*   plt.ylabel(‘Accuracy’)
*   plt.show()
*   *#(re)fit the model to the training data, specifying optimal k*
*   knn = KNeighborsClassifier(n_neighbors=14)
*   knn.fit(X_train,y_train)

**Model validation**

*   *#(re)print accuracy measures (test, train, overall)*
*   knn.score(X_test, y_test)
*   knn.score(X_train, y_train)
*   knn.score(X, y)
*   *#predict labels for the testing set*
*   test_pred = knn.predict(X_test)
*   *#generate confusion matrix*
*   metrics.confusion_matrix(y_test, test_pred, labels=[“CBT”, “HUM”, “PA”])
*   *#generate classification report*
*   print(metrics.classification_report(y_test, test_pred))
*   *#k-folds cross validation*
*   from sklearn.model_selection import cross_val_score
*   cv_scores = cross_val_score(knn, X, y, cv=10, scoring=‘accuracy’)
*   print(cv_scores)
*   print(“Average 10-Fold CV Score:”,(np.mean(cv_scores)))

## References

1.  [Aggarwal, C. C.](#c4.xhtml_TNFUK-C004_CIT00001) (Ed.). (2020). Data classification: Algorithms and applications. Chapman and Hall.
2.  [Demiray, Ç. K.](#c4.xhtml_TNFUK-C004_CIT00002), & Gençöz, T. (2018). Linguistic reflections on psychotherapy: Change in usage of the first person pronoun in information structure positions. Journal of Psycholinguistic Research, *47*(4), 959–973.
3.  [Fortmann-Roe, S.](#c4.xhtml_TNFUK-C004_CIT00003) (2012). Understanding the bias-variance tradeoff. [http://scott.fortmann-roe.com/docs/biasvariance.html](http://scott.fortmann-roe.com)
4.  [Huston, J.](#c4.xhtml_TNFUK-C004_CIT00004), Meier, S. T., Faith, M., & Reynolds, A. (2019). Exploratory study of automated linguistic analysis for progress monitoring and outcome assessment. Counselling and Psychotherapy Research, *19*(3), 321–328.
5.  [Levitt, H.](#c4.xhtml_TNFUK-C004_CIT00005), Korman, Y., & Angus, L. (2000). A metaphor analysis in treatments of depression: Metaphor as a marker of change. Counselling Psychology Quarterly, *13*(1), 23–35.
6.  [Qiu, H.](#c4.xhtml_TNFUK-C004_CIT00006), & Tay, D. (2023). A mixed-method comparison of therapist and client language across four therapeutic approaches. Journal of Constructivist Psychology, *36*(3), 337–360\. [https://doi.org/10.1080/10720537.2021.2021570](https://doi.org/10.1080/10720537.2021.2021570)
7.  [Van Staden, C. W.](#c4.xhtml_TNFUK-C004_CIT00007), & Fulford, K. W. M. M. (2004). Changes in semantic uses of first person pronouns as possible linguistic markers of recovery in psychotherapy. Australian and New Zealand Journal of Psychiatry, *38*(4), 226–232\. [https://doi.org/10.1111/j.1440-1614.2004.01339.x](https://doi.org/10.1111/j.1440-1614.2004.01339.x)

# 5 Time series analysis

DOI: [10.4324/9781003360292-5](https://doi.org/10.4324/9781003360292-5)

## Introduction to time series analysis: Squeezing juice from sugarcane

From [Chapters 2](#c2.xhtml_c2) to [4](#c4.xhtml_c4), simulations, clustering, and classification were discussed as techniques that offer solutions for discourse-relevant issues like missing data and linguistic (a)synchrony. As mentioned in the introduction chapter, the aim was to illustrate how to harness data analytic features that are particularly well suited for specific discourse contexts and questions. We will now introduce time series analysis as our fourth and final technique that capitalizes on the sessional nature of psychotherapy talk to perform useful tasks like modeling and forecasting LIWC variable scores. The conceptual introduction that follows will be the most technical so far due to the more complex nature of time series analysis. Some sections draw from similar introductions elsewhere ([Tay, 2019](#c5.xhtml_re_TNFUK-C005_CIT00025), [2022](#c5.xhtml_re_TNFUK-C005_CIT00028)), and readers may also refer to well-known textbooks for further understanding ([Bowerman & O’Connell, 1987](#c5.xhtml_re_TNFUK-C005_CIT00004); [Chatfield, 1989](#c5.xhtml_re_TNFUK-C005_CIT00006)).

A time series is a set of consecutive measurements of a random variable made at equal time intervals. Typical time series data in the social and physical world include stock prices, rainfall, and birth/death rates, and these are the contexts in which time series analysis is often used. Another topical example mentioned in [Chapter 3](#c3.xhtml_c3) is COVID-19 cases over time and other related phenomena from the earlier SARS epidemic ([Earnest et al., 2005](#c5.xhtml_re_TNFUK-C005_CIT00007); [Lai, 2005](#c5.xhtml_re_TNFUK-C005_CIT00014)). The simple code below generates and plots 100 random numbers from a normal distribution with mean 0 and variance 1\. Remember that the plot will differ with each run because of the randomization, but we can use *np.random.seed* to overcome this if necessary (see [Chapter 2](#c2.xhtml_c2)). We see the familiar fluctuations that are a key visual trait of time series data, if we imagine that the values are measured one after another at equal intervals.

*   *#generate and plot 100 random values*
*   pd.DataFrame(np.random.normal(0,1,100)).plot()

Stock prices, rainfall, and birth/death rates are time series data measured over very different time intervals, or *sampling frequencies*, from seconds to decades. However, their analysts share the common objective of discovering patterns underlying the fluctuations and making reliable predictions on that basis. Two broad information sources can support this objective. In cases where the phenomenon and its contributing factors are theoretically well understood, we can use the contributing factors as predictor variables and build regression models to predict the phenomenon. Birth or death rates may, for example, be predicted from measures of well-being like income, education, and health-care levels. These predictions may either be longitudinal (i.e., forecasting future values for the same sample) or cross-sectional (predicting values of another sample at a similar time point). However, in cases where the phenomenon and contributing factors are ‘messier’ or less understood, it may well be the case that past values become the most reliable, or only available, predictors of future values. In many such time series we, in fact, find that successive values are systematically correlated and dependent on one another. Statisticians call this ‘autocorrelation’ or ‘serial correlation’. Rather than using external factors as predictors, we can therefore build regression models using autocorrelational information from past values instead. The parameters of these models can then be interpreted to understand structural regularities underlying the series.

This is the crux of time series analysis – more specifically, the widely used Box-Jenkins method (Box et al., 2015), which employs a class of statistical models known as ARIMA (Autoregressive Integrated Moving Average) models to analyze time series data. Note that ARIMA models are used for numerical time series, which our present LIWC scores exemplify. It is also possible to model and forecast categorical time series data, if say each session is described by some categorical feature. However, this would require different approaches like *Markov chain models* ([Allen, 2017](#c5.xhtml_re_TNFUK-C005_CIT00001)) that are beyond the present scope. The meaning of ‘autoregressive integrated moving average’ will be clarified later in the chapter. Typical applications lie in domains where (1) the effect of time is of primary relevance to the phenomenon of interest, and (2) the phenomenon arises from a data generating process (cf. [Chapter 2](#c2.xhtml_c2)) that is not fully understood, as mentioned above. Point (2) relates to what [Keating and Wilson (2019)](#c5.xhtml_re_TNFUK-C005_CIT00012) aptly describe as the ‘black box’ philosophy of the Box-Jenkins method. It should be clear why financial data, like stock prices, and health data, like the incidence of diseases, are typical contexts of application. In both domains, time is of the essence and (causal) mechanisms of prices and infection rates are seldom transparent. Interestingly, there is also good reason to believe that various types of language/discourse-related data exhibit somewhat similar behavior and are therefore potential candidates for such analyses. Let us consider the first key feature of time being a primary (if not always explicit) variable of concern. Examples of longitudinally sensitive language/discourse research range broadly from time-based psycholinguistic experiments ([Tay, 2020](#c5.xhtml_re_TNFUK-C005_CIT00026)) to grammaticalization ([Hopper & Traugott, 2003](#c5.xhtml_re_TNFUK-C005_CIT00010)) and sociolinguistic variation and change ([Tagliamonte, 2012](#c5.xhtml_re_TNFUK-C005_CIT00022)). The time intervals of interest likewise range from seconds to decades, and it often makes sense to assume that past and present manifestations of the phenomenon are not independent of one another. In other words, some degree of autocorrelation exists in the series. The second key feature, which basically precludes reliance on pre-specified predictor variables, also squares well with received discourse analytic wisdom. We will see that the Box-Jenkins method relies only on the observed series and extracts patterns from it until pure randomness or, in statistical parlance, *white noise* remains. These patterns are essentially based on the aforementioned autocorrelation in the series. A useful analogy for this process that brings back many childhood memories is the extraction of juice from sugarcane. Juice is extracted by passing raw sugarcane multiple times through an extractor until the fibrous residue remains, just like autocorrelational patterns are filtered stepwise from a raw time series until random white noise remains. Although the mathematical definition of these autocorrelation patterns is the same regardless of context, the ‘why’ and ‘so what’ of their presence must be understood in the light of domain-specific knowledge, which is some linguistic/discourse theory in this case. This line of reasoning is consistent with the mainstream discourse analytic logic of anticipating emergent patterns and phenomena rather than necessarily hypothesizing them beforehand.

## Structure and components of time series data

To further illustrate why time series data may require special treatment because of their characteristic structure and components, imagine a hypothetical series *y* measured over 30 intervals. The plot of *y* against time *t* is shown on the left of [Figure 5.1](#c5.xhtml_f5.1). We can see the typical fluctuating shape if we connect the dots. Suppose we overlook the possibility that successive values of *y* are correlated and just fit a standard linear regression model to predict *y* in terms of *t*. This is tantamount to assuming that the values of successive *y*’s have no bearing on one another. The resulting regression line is shown, and the right of [Figure 5.1](#c5.xhtml_f5.1) is the plot of residuals, or the difference between the observed and predicted value of *y* at each interval *t*.

![Two scatterplots illustrating a typical simple linear regression model, and the residuals from its predictions](OEBPS/images/fig5.1.jpg)

[*Figure 5.1*](#c5.xhtml_re_f5.1) A standard regression and residuals plot

At first glance the model appears to fit well as the measured *y*’s are close to the regression line and the residuals are distributed around zero in both directions. The translucent band around the regression line indicating 95% confidence intervals is thin, and *R²* = 0.857 is high with almost 86% of the total variance in *y* accounted for. The model (*y*[t] = 0.812*t* + 14.274) could thus be considered good in general. The model parameters (slope = 0.812, intercept = 14.274) estimate the initial value of *y* = 14.274, and every unit increment of *t* is predicted to increase *y* by 0.812.

However, a closer look at the residuals plot reveals that the prediction errors tend to persist in the same direction over many consecutive intervals. The most recent predicted values of *y* from *t* = 20 to 30 (circled) are all lower than the actual values with signs of a worsening upward deviation. This is where we can make a useful distinction between *prediction* and *forecasting*. Prediction is a more general term, which includes using the model to generate predictions for existing values and the respective residuals, while forecasting refers to the prediction of future values that are not yet known. Therefore, even if our high *R²* model fits the existing data well and makes good predictions, it will make systematic forecast errors for the 31st interval and beyond. This is another example of potential *underfitting*, as briefly discussed in [Chapter 4](#c4.xhtml_c4), as the linear model fails to capture the recent ‘localized’ upward movement. More generally, the overall fit may conceal ‘localized’ up/downward movements resulting from autocorrelation in the series, and it is precisely these movements that point towards context-specific phenomena like a growing/falling momentum in some discourse feature over the time intervals at hand. ARIMA time series models, in contrast, account for these movements by definition. They are intended to capture not just the way things are, but also the way things move ([Hyndman & Athanasopoulos, 2018](#c5.xhtml_re_TNFUK-C005_CIT00011)). Before we proceed to demonstrate how the juice extraction process works step by step in the case study, it is useful to gain an overview by looking at (1) what the autocorrelational structure of a time series exactly means, and (2) how autocorrelation translates to key components of time series data across different contexts.

Autocorrelation or serial correlation is the correlation between values that are separated from each other by a given number of intervals. We can see it as the correlation between the series and a *lagged* version of itself. [Table 5.1](#c5.xhtml_t5.1) illustrates this concept by reproducing the 30 measured *y* and *t* values from [Figure 5.1](#c5.xhtml_f5.1) above.

[*Table 5.1*](#c5.xhtml_re_t5.1) Autocorrelation at lags 1 and 2

| Lag 0 (original series) | Lag 1 | Lag 2 |
| --- | --- | --- |
| *t* | *y* | ***y**[t+1]*** | ***y**[t+2]*** |
| 1 | 20 | 18 | 22 |
| 2 | 18 | 22 | 16 |
| 3 | 22 | 16 | 16 |
| 4 | 16 | 16 | 21 |
| 5 | 16 | 21 | 22 |
| 6 | 21 | 22 | 23 |
| 7 | 22 | 23 | 21 |
| 8 | 23 | 21 | 21 |
| 9 | 21 | 21 | 24 |
| 10 | 21 | 24 | 23 |
| 11 | 24 | 23 | 22 |
| 12 | 23 | 22 | 22 |
| 13 | 22 | 22 | 23 |
| 14 | 22 | 23 | 24 |
| 15 | 23 | 24 | 23 |
| 16 | 24 | 23 | 25 |
| 17 | 23 | 25 | 25 |
| 18 | 25 | 25 | 27 |
| 19 | 25 | 27 | 32 |
| 20 | 27 | 32 | 33 |
| 21 | 32 | 33 | 35 |
| 22 | 33 | 35 | 36 |
| 23 | 35 | 36 | 35 |
| 24 | 36 | 35 | 38 |
| 25 | 35 | 38 | 37 |
| 26 | 38 | 37 | 38 |
| 27 | 37 | 38 | 42 |
| 28 | 38 | 42 | 42 |
| 29 | 42 | 42 | - |
| 30 | 42 | - | - |

Recall that in [Figure 5.1](#c5.xhtml_f5.1), the 30 paired values of *y* and *t* were fitted to a standard linear regression model that assumed independence among the *y* values across *t.* The lag 1 and lag 2 columns in [Table 5.1](#c5.xhtml_t5.1), on the other hand, juxtapose each *y* value with the *y* value one and two intervals later (i.e., *y[t+1]* and *y[t+2]*). The *lag 1 autocorrelation* is then the Pearson’s correlation coefficient between the 29 paired values of *y[t]* and *y[t+1]*[,] the *lag 2 autocorrelation* is that between the 28 paired values of *y[t]* and *y[t+2]*[,] and so on for *lag k* in general. The longer the time series, the more lagged autocorrelations we can calculate, but each higher lag will have one pair of values less. The original series in the first column is also called *lag 0*, and the lag 0 autocorrelation is always +1 because it is simply the correlation of the series with itself. Autocorrelations explicitly measure the degree of interdependence within the series as the values are sequenced in time.

Like all Pearson’s correlation coefficients, a lag *k* autocorrelation ranges from -1 to +1, and its statistical significance – whether it is significantly different than zero – depends on the magnitude of the coefficient and sample size (i.e., number of value pairs). A statistically significant positive lag *k* autocorrelation means that values at time *t* and *t*+*k* tend to move in the same direction up/downwards. A significant negative lag *k* autocorrelation means that values at time *t* and *t*+*k* tend to move in opposite directions. A non-significant lag *k* autocorrelation means that values at time *t* and *t*+*k* are unrelated. Therefore, a strong lag *k* autocorrelation translates to many consecutive movements in the same direction over *k* intervals, much like what we observed in [Figure 5.1](#c5.xhtml_f5.1). Our time series analysis process will involve calculating all autocorrelations up to a specified *k* (usually at least 10) to yield the overall *autocorrelation function (ACF)* of the series. The ACF is sometimes called the *sample autocorrelation* as opposed to the *theoretical autocorrelation*. This is because each time series is considered a sample instantiation of an underlying data generating process, or theoretical series. Closely related to the autocorrelation function is the *partial autocorrelation function (PACF).* The lag *k* partial autocorrelation is simply the lag *k* autocorrelation, but with the effects of the intervening time period from lag *1* to lag *k-1* removed. We will soon see that the ACF and PACF of a time series exhibit contrasting behaviors in a way that provides a ‘signature’ for analysts to decide what ARIMA model to fit. Just like the ACF, the PACF is also called the *sample* partial autocorrelation as opposed to the *theoretical* partial autocorrelation.

The following code will import the relevant libraries, compute, and plot (P)ACF for a given input series. Note that the time series data are conventionally imported as a dataframe named ‘series’. The (P)ACF plots, also known as *correlograms*, show the magnitude of the (partial) autocorrelations from lag 0 to a specified lag *k* (*k*=10 in this case). The *alpha* value can be changed to depict confidence intervals at the standard 95% level (alpha=0.05) or otherwise. These plots visually depict the aforementioned contrasting behaviors that we will revisit in the analysis.

*   *#compute (P)ACF*
*   from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
*   from statsmodels.tsa.stattools import acf, pacf
*   series=pd.read_csv(‘data.csv’,index_col=‘Session’)
*   acf(series.y,nlags=10)
*   pacf(series.y,nlags=10)
*   *#plot (P)ACF*
*   plot_acf(series.y, lags=10, alpha=0.05, title=‘Autocorrelation function’)
*   plot_pacf(series.y, lags=10, alpha=0.05, title=‘Partial autocorrelation function’)

It is the very presence of significant autocorrelations that gives time series data their characteristic shape. The next step of our conceptual overview of the Box-Jenkins method is to introduce a visualization process known as *seasonal decomposition*, which breaks down a time series into the key components of *trends*, *seasons*, *cycles*, and *residuals*. Trends, seasons, and cycles are known as the *systematic* components of time series because they result from autocorrelations and can thus be systematically modeled, which is the gist of the Box-Jenkins method. The outcome, our sugarcane juice, is an ARIMA model that depicts present values in terms of past values and can be used to forecast future values. Residuals, also variously known as error, white noise, or random fluctuations, is the *non-systematic* component that is left over after the good stuff above is filtered away. Just as we only discard the sugarcane fiber after ensuring that all the juice is extracted, simple diagnostic tests can be performed on residuals to ensure that no more extractable patterns remain. In a nutshell, the Box-Jenkins method of time series analysis is therefore a process of extracting patterns from a series until an unpatterned random series remains. We also note that either an *additive* or a *multiplicative* approach could be taken, where the series is modeled as either the sum or the product of their trends, seasons, and cycles. We will illustrate only the additive approach here. In general, multiplicative models are appropriate only when the magnitude of trends, cycles, and/or seasons change substantially across time.

Seasonal decomposition can be done on any input time series with the following code.

*   *#seasonal decomposition of time series*
*   from statsmodels.tsa.seasonal import seasonal_decompose
*   #*create a ‘date time index’ for the series and specify three settings*
*   series.index=pd.date_range(freq=‘m’,start=‘1949’,periods=len(series))
*   seasonal_decompose(series.y).plot()

*Series.index* creates what is known as a ‘date time index’ for the input time series. A date time index allows the analyst to easily perform various time-related operations on time series data such as resampling, rolling, and expanding metrics, but these are beyond the present scope. We then specify three settings before plotting the decomposed time series: (1) the frequency of time intervals, set to ‘monthly’ in this case; (2) the start time of the series, set to the year 1949 for our example, and (3) the number of periods or observations in our data, which we can automatically count with *len(series)*. We then run *seasonal_decompose().plot()* on the desired series, under column ‘y’ in the dataframe in this case. [Figure 5.2](#c5.xhtml_f5.2) shows the seasonal decomposition outcome of our example. This is a widely used example of the total number of airline passengers from January 1949 to December 1960 and is accessible from many sources online.

![Four plots illustrating the standard components of time series data - trend, seasons, cycles, and residuals](OEBPS/images/fig5.2.jpg)

[*Figure 5.2*](#c5.xhtml_re_f5.2) Components of time series data

The top panel is just a raw time plot of *y*, the total number of airline passengers (in thousands) against time. We see a general increase over the years with somewhat periodic fluctuations. Note that the x-axis is automatically simplified to show only the years for a cleaner presentation. The next panel extracts the trend from the series. Trends are gradual increases or decreases over a long-term period usually defined as more than one year. There is a clear upward trend that will be marked by strong autocorrelations persisting for many lags (i.e., a high value of *k*), since values at time *t* and *t*+*k* move generally in the same direction. Note that if the autocorrelation is negative, for example at lag 1, we will see a zig-zagging pattern instead since values at time *t* and *t*+*1* move in opposite directions.

Interpreting in context, our trend is likely due to a stable background economic growth that increases both demand and supply for air travel. What about an analogous discourse example? Suppose we are modeling the frequency of metaphor use over a series of psychotherapy sessions ([Tay, 2017b](#c5.xhtml_re_TNFUK-C005_CIT00024)). Metaphors are commonly used by therapists and clients for purposes like expressing abstract experiences and explaining concepts, but their dynamics from the perspective of sessional progression are far less clear. An upward trend might occur if therapists and clients co-elaborate an insightful metaphor with greater frequency as treatment progresses, especially if the therapist is using a specific technique for this ([Kopp & Craw, 1998](#c5.xhtml_re_TNFUK-C005_CIT00013); [Sims, 2003](#c5.xhtml_re_TNFUK-C005_CIT00021)).

The next panel extracts seasons and cycles from the series. Seasons are short-term oscillations due to stable recurrent factors like increases in air travel during annual holidays. They are often predictably subsumed under larger trends like in our example where the seasonal rises and falls recur annually. Seasons are likewise marked by a strong positive autocorrelation at lag *k* where *k* is some multiple that defines the season. For example, if we track monthly sales of Christmas gifts over several years, we expect a strong autocorrelation at lag 12 because the pattern recurs every 12 months (e.g., gradual rise into December followed by a gradual dip). Cycles, on the other hand, are less stable longer-term oscillations such as five- to seven-year business cycles of expansion and recession. They can be misinterpreted as trends if the observed series is too short. Seasons and cycles may likewise occur in discourse contexts. An obvious example is the increased use of words related to ‘Summer Olympics’ or the ‘World Cup’ in newspapers every four years. In the case of metaphors in psychotherapy, we will observe seasons if particular metaphorical topics recur over predictable or planned intervals by the therapist.

The bottom panel shows the residuals after the above components are ‘filtered out’. Just like a standard regression model, they represent quantities that cannot be systematically explained and constitute the prediction errors at each interval. We will see later that standard diagnostics are performed to verify that no more systematic patterns can be extracted from the residual series, before finalizing and using our model.

## Time series models as structural signatures

Before demonstrating the Box-Jenkins method step by step on LIWC scores across sessions, we introduce one final conceptual idea of time series models as *structural signatures*. We know by now that the outcome of a time series analysis is, broadly speaking, a model that represents the present value of *y* as a function of its past values, and the exact details of this representation depend on the autocorrelational structure of the series. Just like any other regression model, these details take the form of parameters and coefficients that reveal insights into structural regularities underlying the series. For example, the linear model *y*[t] = 0.812*t* + 14.274 ([Figure 5.1](#c5.xhtml_f5.1)) tells us that every time step increases *y* by 0.812 units on average. Although there are infinite possible values for coefficients, and infinite possible models as a result, time series models fall into a much smaller number of categories in practice. There are, in fact, just two major attested types – *autoregressive (AR)* and *moving average (MA)* models – and their variants, depending on how many lags the autocorrelations persist into, as well as whether the autocorrelations are positive or negative. These two major types are what gives ARIMA models its name. If the model fits the data adequately, each type and variant can then be interpreted as a ‘structural signature’ of the series, telling us exactly *how*, *how far*, and *how much* successive values in a series are related. In discourse contexts, they become signatures of discourse structure, and they can be critically interpreted against contextual and theoretical aspects of the data. To the extent that different datasets fit different models, they can even function as typologies, or theoretical handles for comparative discourse research.

[Figure 5.3](#c5.xhtml_f5.3) shows two hypothetical time series as examples, each with 50 periods. The top series is a prototypical fit for an *AR(1)* model. This means an autoregressive model of order 1. The bottom series, on the other hand, is a prototypical fit for an *MA(1)* model. This means a moving average model of order 1\. What these orders imply and how they are determined will be explained later.

![Two line plots showing the observed, predicted, and forecasted values of a prototypical AR and MA model respectively](OEBPS/images/fig5.3.jpg)

[*Figure 5.3*](#c5.xhtml_re_f5.3) Prototypical ARIMA models as structural signatures

[Figure 5.3](#c5.xhtml_f5.3) also depicts the outcomes of time series analysis. The orange line is the plot of the original series, while the blue forecast line shows the predicted values at each interval, as well as the forecasted values for a specified number of periods into the future. The grey zone indicates 95% confidence intervals for the forecasts. The two lines are quite close to each other in both cases, reflecting the prototypical fit. Our case study will demonstrate the stepwise Box-Jenkins method to arrive at these outcomes. For now, notice that the AR1 series is characterized by strong period-to-period up or downward momentum for long stretches of time, with occasional directional switches. This is what was meant by a ‘structural signature’ that identifies typical datasets like stock prices with bullish momentum. On the other hand, the MA1 series is characterized by rapid period-to-period ‘bouncing’ where sudden jumps tend to be ‘restored’ by an opposite movement thereafter. This is a very different structural signature that typifies a correspondingly different context, like high frequency trading with minute-to-minute transactions where past values have little long-term influence. Readers may already see where this is going. For different time series discourse data in psychotherapy, classrooms, the media, and so on, questions like which model types fit well and what the structural signatures imply are exciting and underexplored. The ability to forecast future values is also an intriguing application in some discourse contexts, as we will show in the case study below.

## Case study: Modeling and forecasting psychotherapy language across sessions

Time is an inherent dimension underlying psychotherapy processes and outcomes. There are of course many justifiable ways to define temporal intervals of interest. Althoff et al.’s ([2016](#c5.xhtml_re_TNFUK-C005_CIT00002)) comparative study of good and poor outcomes in SMS texting-based counseling, for example, divided each conversation into five equal chunks, and Tay’s ([2017a](#c5.xhtml_re_TNFUK-C005_CIT00023)) analysis of metaphor usage patterns divided each session into three. These studies are insightful on their own terms, but the somewhat arbitrary chunking does not find clear support in psychotherapy theory. As demonstrated in previous chapters, the whole session is instead likely to be the most intuitive unit of analysis preferred by psychotherapy researchers. Mergenthaler and associates ([Gelo & Mergenthaler, 2003](#c5.xhtml_re_TNFUK-C005_CIT00009); [Mergenthaler, 1996](#c5.xhtml_re_TNFUK-C005_CIT00018)), for example, observed cyclical patterns in clients’ use of emotion words and abstract words from session to session, although they stopped short of modeling this cyclicity in more explicit ways (e.g., with ARIMA times series models). A similar focus on sessional progress can be observed in studies of other linguistic features like pronouns and metaphors. Pronouns reflect self-presentation and attention, ego, other persons and entities, and how engaged clients are with therapists ([Rizzuto, 1993](#c5.xhtml_re_TNFUK-C005_CIT00019)). [Van Staden and Fulford (2004)](#c5.xhtml_re_TNFUK-C005_CIT00029) compared initial and final session transcripts between good and poor outcomes and found that good outcomes had a higher increase of first-person pronouns, and used more pronouns in an active position (e.g., *I* chased the dog versus the dog chased *me*). In the case of metaphor, good outcome clients are better able to transform less optimistic metaphors to more optimistic ones ([Levitt et al., 2000](#c5.xhtml_re_TNFUK-C005_CIT00015); [Sarpavaara & Koski-Jännes, 2013](#c5.xhtml_re_TNFUK-C005_CIT00020)) across sessions.

Time series analysis with ARIMA models would extend these studies in two substantial ways. First, as mentioned in the conceptual introduction above, an explicit account of structural relationships or ‘signatures’ between language variables in past, present, and future sessions can provide a more detailed account – backed by subsequent qualitative analysis in context – of linguistic behavior across time. These structural relationships could, in turn, be related to different process and outcome measures to further examine the co-occurrence of linguistic and therapeutic changes. Second, since forecasting is a primary objective of ARIMA models in most contexts, their application to psychotherapy talk serves to bridge the somewhat conflicting aims of discourse analysis and psychotherapy research – at least as traditionally conceived. We mentioned in [Chapter 1](#c1.xhtml_c1) that most discourse analysts aim to depict how language is used rather than predict or prescribe how they should be used. Another way to put it is that linguistic analysis of psychotherapy necessarily focuses on sessions that have taken place, and thus its potential contribution to prognosis (i.e., looking ahead at future sessions and outcomes) is less clear. In a health-care context like psychotherapy, however, it is commonplace for therapists to prognose the development of clients’ conditions using a range of information, including

their medical history, educational and social assets, motivation, intelligence, and experiences of sessions ([Luborsky et al., 1971](#c5.xhtml_re_TNFUK-C005_CIT00016)). To the extent that language use in future sessions can be reliably forecasted, linguistic analysis would prove to be an additional tool in the prognostic framework to shed light on how the treatment might progress over time.

We will now demonstrate the six steps of the Box-Jenkins method of time series analysis as listed below.

*   Step 1: Inspect series
*   Step 2: Compute (P)ACF
*   Step 3: Identify candidate models
*   Step 4: Fit model and estimate parameters
*   Step 5: Evaluate predictive accuracy, model fit, and residual diagnostics
    *   If inadequate, return to Step 3
    *   If adequate, move to Step 6
*   Step 6: Interpret model in context

The method combines automatic computation with the analyst’s informed judgment. While Steps 2 and 4 are automated, the rest require more engaged interpretation of computer output. In particular, the selection of potential candidate models in Step 3 requires the analyst to judge the (P)ACF of the series, and the evaluation in Step 5 requires a balanced consideration of different factors as explained later. Step 5 also reflects the iterative nature of the method. If the candidate model selected for fitting is deemed inadequate, the process returns to Step 3 where a different model is selected.

To illustrate the complementary potential of different data analytic techniques, our case study follows from the linguistic synchrony analysis in [Chapter 3](#c3.xhtml_c3) where a sample of CBT sessions was found to exhibit perfect therapist–client asynchrony. We will perform and compare the results of two time series analyses, focusing just on the LIWC analytical thinking scores of a CBT therapist versus client over 40 sessions. If CBT dyads are in general relatively asynchronous, it would be reasonable to expect different trajectories for therapist and client LIWC scores, with nuanced analysis of their structural signatures promising further insight. Note that a different dyad from [Chapter 3](#c3.xhtml_c3) will be analyzed here due to sample size requirements explained below. The 14 CBT sessions from [Chapter 3](#c3.xhtml_c3) are, in general, inadequate for accurate time series modeling.

### Step 1: Inspect series

[Figure 5.2](#c5.xhtml_f5.2) showed that inspecting a decomposed series can reveal trends, seasons, and cycles. Another important reason to inspect the series as the first step is that the Box-Jenkins method relies on just one *realization* (i.e., our data) to estimate the parameters of its underlying data-generating process. In most cases it is, in fact, only possible to have one realization because we cannot go back in time to collect another ‘sample’. Note that we are not talking about the number of observations in our series, because they still collectively comprise only one series regardless of how many observations there are. For the statistical estimation to be valid, the mean and variance of our ‘*N*=1’ sample series should therefore remain constant across different sections of time. This is known as the condition of *stationarity*, and we should have a stationary series before moving to Step 2\. If our series is *non-stationary*, it needs to be transformed into a stationary one. Assuming that our two series (therapist and client analytical thinking scores over 40 sessions) are imported as two columns of a dataframe called *series*, the following code will plot and annotate them. It is also good practice to number the sessions consecutively and set it as the index column of the dataframe. The setting *subplots*=*True* will plot each series on a separate grid, which can be changed to *False* to plot everything on just one grid. Lastly, *series.describe()* provides handy descriptive statistics like the number of observations, mean, and standard deviation of each series.

*   *#inspect series*
*   series=pd.read_csv(‘data.csv’,index_col=‘Session’)
*   series.plot(subplots=True)
*   series.describe()

[Figure 5.4](#c5.xhtml_f5.4) shows our two series (therapist and client) at the top, as well as additional examples of non-stationary series and outcomes of various transformation procedures.

![Six lineplots illustrating non-stationary series and the outcomes of transformation procedures like differencing and log-transformation](OEBPS/images/fig5.4.jpg)

[*Figure 5.4*](#c5.xhtml_re_f5.4) Examples of (non-)stationary series

The means of our two series appear to remain constant over time as the plots fluctuate around a midpoint along the y-axis. From the descriptive statistics, we note for now that the therapist series has a higher mean (49.999) than the client series (42.001), suggesting a higher degree of analytical thinking in general. Nevertheless, as with the elbow plots in [Chapter 3](#c3.xhtml_c3), it is always good to verify visual inspection with a formal measure. We can do this with the Augmented Dickey-Fuller (ADF) test where H[0] = the series is non-stationary. The code below imports the relevant libraries and returns just the first row of the full ADF test output, which is the *p*-value. Note that only one series is tested at a time – in this case the therapist scores, which are found under the *Therapist* column. As *p* <0.01 for both therapist and client, H[0] is rejected and both series are confirmed as stationary.

*   *#ADF test for stationarity*
*   from statsmodels.tsa.stattools import adfuller
*   adfuller(series.Therapist, autolag=‘AIC’)[1]

The variances of both series also appear constant over time since the dispersion around the means is not obviously changing. Such series are described as *homoscedastic*. Generally, a stationary series is also homoscedastic but not vice versa. Homoscedasticity can be verified with the Breusch-Pagan test, where H[0] = the series is homoscedastic. The code for this is more cumbersome than the ADF test as it involves additional steps like regressing the series on the time intervals expressed as integers, and then creating an array out of the series. We do not need to delve into the details, but the final outcome is likewise a *p*-value for each series.

*   *#Breusch-Pagan test for homoscedasticity*
*   from statsmodels.formula.api import ols
*   series[‘time’]=np.array(range(len(series)))
*   model = ols(‘Therapist ~ time’, data=series).fit()
*   def create_array(col):
*   s = []
*   for i in col:
*   a = [1,i]
*   s.append(a)
*   return (np.array(s))
*   array = create_array(series.Therapist)
*   from statsmodels.stats.diagnostic import het_breuschpagan
*   het_breuschpagan(model.resid, array)[1]

Before proceeding to Step 2, let us consider some problematic cases. The third plot in [Figure 5.4](#c5.xhtml_f5.4) is an example of a non-stationary series where the mean rises and is therefore not constant over time. We deal with such cases by transforming them with a procedure known as *differencing.* First-order differencing means to subtract the values of successive observations to derive a new series of *z*[t], where *z*[t] = *y*[t] – *y*[t-1]. The new series is also known as the *first differences.* By performing differencing, we are effectively removing the trend component of a time series and therefore the first step of our sugarcane extraction process. The following code creates a new column (*Therapist_diff*) by differencing the original therapist series (assuming it was actually non-stationary).

*   *#differencing*
*   series[‘Therapist_diff’]= series.Therapist.diff(periods=1)

The outcome of differencing the third plot is shown in the fourth plot. Note that some values are negative because *y*[t] - *y*[t-1] can be negative. The most important feature is that the rising trend is now eliminated. If the differenced series is still non-stationary (as confirmed by an ADF test), we can perform a further *second-order differencing*. This means to difference the first-differenced series one more time, by computing *z*[t] – *z*[t-1]. We can do this by changing *periods*=*1* into *periods*=*2* in the above code, preferably saving the outcome to another new column. Most non-stationary time series will become stationary after, at most, two orders of differencing. Note that with every order of differencing, we “lose” one observed value. The recommended minimum number of observations for accurate TSA is 50 (McCleary et al., 1980).

The fifth plot is an example of a heteroscedastic series with the dispersion around the mean, or the series variance, increasing over time. There are several ways to deal with this. The first is to perform a log-transformation by converting each value *y*[t] to log(*y*[t]), the result of which is shown in the final plot. Log-transformation is a commonly applied technique for other purposes like making a skewed distribution more normal, or changing the scales of graphical axes. The following code creates a new column (*Therapist_logged*) by log-transforming the original therapist series (assuming it was heteroscedastic).

*   *#log-transformation*
*   series[‘Therapist_logged’]= np.log(series.Therapist)

The transformation achieves *variance stabilization*. Although the shape of the series remains the same, the scale of the y-axis and hence the variance is compressed. Another option is to model the changing variance explicitly with a different set of (G)ARCH (Generalized Autoregressive Conditional Heteroskedasticity) models ([Bollerslev, 1986](#c5.xhtml_re_TNFUK-C005_CIT00003)). These are beyond the present scope, and much harder to interpret for discourse analytic purposes compared to ARIMA models. This is because ARIMA models directly represent how the observed variable changes in time, while the modeled variances in (G)ARCH models have no obvious discourse analytic import. This is also why the Box-Jenkins method is more suited to the modeling of language/discourse because it is less easy to intuit a discourse analytic interpretation from other established approaches.

In some cases, the original series may need to undergo both differencing and variance stabilization. If both procedures are required, variance stabilization should be performed first. Python will automatically convert transformed series back into their original forms, when performing predictions and forecasts later.

### Step 2: Compute (P)ACF

The ACF and PACF of each series are computed in Step 2\. This is arguably the most important step because subsequent interpretation of statistically significant autocorrelations is crucial for identifying which types of ARIMA models will fit the series. The code for computing and plotting (P)ACF was already provided earlier in the chapter, but the code below introduces the *subplots* feature to plot the (P)ACF correlograms of our two series in a 2x2 grid.

*   *#multiple (P)ACF plots*
*   fig,axes=plt.subplots(2,2)
*   fig.text(0.5, 0.05, ‘Therapist vs. Client (analytical thinking)’,ha=‘center’,fontsize=15)
*   plot_acf(series.Therapist, ax=axes[0,0], alpha=0.05, title=‘Therapist ACF’,lags=10)
*   plot_pacf(series.Therapist,ax=axes[0,1], alpha=0.05, title=‘Therapist PACF’, lags=10)
*   plot_acf(series.Client, ax=axes[1,0], alpha=0.05, title=‘Client ACF’,lags=10)
*   plot_pacf(series.Client,ax=axes[1,1], alpha=0.05, title=‘Client PACF’, lags=10)

Correlograms ([Figure 5.5](#c5.xhtml_f5.5)) provide a useful visual aid to identify candidate ARIMA models in Step 3\. For both ACF and PACF, the y-axis shows the correlation coefficient at the lag indicated by the x-axis. This value is always 1.0 at lag 0\. The shaded boundaries are 95% confidence bands, beyond which the correlation is statistically significant at α=0.05\. Significant lag *k* autocorrelations will thus appear as ‘spikes’ or vertical bars that extend beyond the confidence bands. For the therapist series, the ACF spikes up to lag 2 and the PACF up to lag 1\. For the client series, both ACF and PACF spike up to lag 1\. There is no seasonal behavior in our series as there are no spikes that recur at seasonal multiples (e.g., lags 4, 8, 12…). In visually unclear cases where the (P)ACF is very close to the bands, we can further calculate a *t*-statistic (i.e., the correlation coefficient at that lag divided by its standard error) to determine if a spike exists, but we leave this out for now.

![Four correlograms showing the (P)ACFs of therapist and client analytical thinking scores, with spikes at lag 1 indicating significant autocorrelation at lag 1](OEBPS/images/fig5.5.jpg)

[*Figure 5.5*](#c5.xhtml_re_f5.5) (P)ACF correlograms

The typical contrasting behaviors of ACF and PACF mentioned earlier should now be noted. Notice that for the therapist series, the ACF tapers off or ‘dies down’ gradually over consecutive lags, while the PACF ‘cuts off’ more abruptly. In some cases, the converse occurs, while in others both ACF and PACF die down or cut off in similar fashion. It is precisely this relative behavior that will help us select candidate ARIMA models for the series in Step 3.

### Step 3: Identify candidate models

In Step 3, we decide which ARIMA model type best describes our data based on the relative behavior of (P)ACF: an autoregressive (AR) model, a moving average (MA) model, or a combination of both (ARMA/ARIMA). Mathematically, AR models express the current value of the time series as a function of its past values, MA models express it as a function of residuals in past intervals, while ARMA models combine both. The difference between ARMA and ARIMA is the letter I for ‘integrated’. The latter refers to cases where differencing was performed to achieve stationarity in Step 1\. We will soon discuss what these ‘mean’ as structural signatures in a discourse context. For now, [Table 5.2](#c5.xhtml_t5.2) offers key guidelines for candidate model selection based on the five most common behavior patterns of (P)ACF.

[*Table 5.2*](#c5.xhtml_re_t5.2) Basic guidelines for model selection

| Behavior pattern | Candidate model |
| --- | --- |
| 1\. ACF spikes up to lag *k* and cuts offPACF spikes up to lag *k* and dies down | MA model of order *k*; i.e., MA(*k*) model |
| 2\. ACF spikes up to lag *k* and dies downPACF spikes up to lag *k* and cuts off | AR model of order *k*; i.e., AR(*k*) model |
| 3\. Both ACF and PACF spike up to lag *k* and cut off | If ACF cuts off more abruptly, use MA(*k*) modelIf PACF cuts off more abruptly, use AR(*k*) modelIf both cut off equally abruptly, try both models to see which fits better |
| 4\. Both ACF and PACF spike up to lag *k* and die down | ARMA model of order *k*; i.e., both MA(*k*) and AR(*k*) model |
| 5\. Both ACF and PACF have no spikes at all lags | No suitable model since autocorrelations are absent |

The order *k* corresponds to the number of lags for which the (P)ACF is significant. The general form of an MA(*k*) model is y*[t]* = *μ*– θ*[1]*a*[t-1]* […]– θ*[k]*a*[t-k]* – a*[t]* where

*   **y*[t]*** is the present value in the series
*   ***μ*** is the estimated mean of the process that generated the observed series
*   **θ*[1]*** **[…]** **θ*[k]*** are coefficients also known as MA(*k*) operators
*   **a*[t]*** is the residual (i.e., observed – predicted value) at time *t*
*   **a*[t-1]*** **[…]** **a*[t-k]*** are past residuals from time *t-1* to *t-k*

An MA(*k*) model is thus called an MA model of order *k*. Note that the general form y*[t]* = *μ*– θ*[1]*a*[t-1]* […]– θ*[k]*a*[t-k]* – a*[t]* resembles the simple linear regression model y = β*[0]* + β*[1]*x*[1]* … + β*[k]*x*[k]* … + e*[t]*[.]

The constant *μ* corresponds to the intercept β*[0]*[,] the coefficients θ*[1]* […] θ*[k]* correspond to β[1 …] β[k,] the past residuals a*[t-1]*[…] a*[t-k]* correspond to the predictors x*[1]* … x*[k]*[.,] and the residual a*[t]* corresponds to the error term e*[t]*[.]

Likewise, the general form of an AR(*k*) model is y*[t]* = (1– Φ*[1]* – … Φ*[k]* )*μ* + Φ*[1]*y*[t-1]* […]+ Φ*[k]*y*[t-k]* + a*[t]* where

*   **y*[t]*** is the present value in the series
*   ***μ*** is the estimated mean of the process that generated the observed series
*   **Φ*[1]*** **[…]** **Φ** ***[k]*** are coefficients also known as AR(*k*) operators
*   **(1– Φ*[1]*** **– … Φ*[k]*** **)*μ*** is known as the constant term of the model
*   **a*[t]*** is the residual (i.e., observed – predicted value) at time *t*
*   **y*[t-1]*[…]** **y*[t-k]*** are past series values from time *t-1* to *t-k*

An AR(*k*) model is thus called an AR model of order *k*. Once again, the general form y*[t]* = (1– Φ*[1]* – … Φ*[k]* )*μ* + Φ*[1]*y*[t-1]* …+ Φ*[k]*y*[t-k]* + a*[t]* resembles the simple linear regression model y = β*[0]* + β*[1]*x*[1]* … + β*[k]*x*[k]* … + e*[t]*[.] The constant (1– Φ*[1]* – … Φ*[k]* )*μ* corresponds to the intercept β*[0]*[,] the coefficients Φ*[1]* … Φ *[k]* correspond to β[1] … β[k,] the past series values y*[t-1]* … y*[t-k]* correspond to the predictors x*[1]* … x*[k]*[.,] and the residual a*[t]* corresponds to the error term e*[t]*[.] ARMA models, by definition, combine AR/MA(*k*) models additively and therefore share the characteristics of both. These general forms capture the essential characteristics of AR and MA models as structural signatures, as will become clear when discussing our two examples later.

Applying [Table 5.2](#c5.xhtml_t5.2), our therapist series reflects pattern #2\. ACF spikes up to lag 2 and dies down, while PACF spikes up to only lag 1 and cuts off. Noting that the ACF at lag 2 just passes the significance threshold while the PACF at lag 2 is far off, we conservatively choose AR(1) as the candidate model. A common way to denote an ARIMA model is by ARIMA(*p*,*d*,*q*) where *p*=the order of AR, *q*=the order of MA, and *d*=how many orders of differencing were performed. Our AR(1) model is therefore also called an ARIMA(1,0,0) model. As for the client series, both ACF and PACF spike up to lag 1 and cut off, which reflects pattern #3\. We further note that

ACF cuts off more abruptly because PACF becomes significant again at much later lags. We therefore choose an MA(1) model to be the candidate model. Beyond the present introductory scope are *SARIMA* or *seasonal ARIMA models* that capture seasonal phenomena in time series – something not often seen in spontaneous discourse contexts. Having determined a candidate model, we now move on to the standard statistical modeling procedures of estimating its parameters and determining the goodness-of-fit.

### Step 4: Fit model and estimate parameters

In Step 4, we fit the candidate model to our time series and estimate its parameters. For an MA model the parameters are the intercept/constant *μ* and θ[1] … θ[k], while for an AR model they are the intercept/constant (1– Φ[1] – … Φ[k] )*μ* and Φ [1] … Φ [k]. Due to the relative complexity of ARIMA over linear regression models, different software may give slightly different parameter estimates. Our model validation procedure also begins at this step. Previous chapters introduced train-test data, resampling, visualizations, and alternative analyses as validation techniques. For time series analysis, we opt for a train-test approach where the first 37 out of 40 session scores are used as training data to fit the candidate model, and the final three sessions are withheld as testing data to evaluate the predictive accuracy of the fitted model. The approach is similar to our Monte Carlo simulations in [Chapter 2](#c2.xhtml_c2) in that the training data cannot be randomly selected/resampled, and the contiguity of session transcripts must be preserved. This is because the sequence of observations *defines* a time series and its autocorrelational structure, and thus should not be randomized. It is also possible to use approaches similar to *k*-folds cross-validation introduced in [Chapter 4](#c4.xhtml_c4) where multiple contiguous session folds are randomly selected as training data, and not just the final sessions (e.g., by using *scikit-learn*’s TimeSeriesSplit). These are beyond the present introductory scope.

As before, there is no hard and fast rule on the required size of the testing data, with recommendations ranging from 20% of the original series to being at least as large as the number of forecasting intervals eventually required. A larger training dataset generally increases model precision because there are more samples from which to induce patterns. On the other hand, a larger testing dataset gives a better indication of how well these patterns predict new data not been seen by the model. If the predictive accuracy and other aspects of goodness-of-fit (see next step) are deemed acceptable, the testing data can be re-incorporated to re-estimate the model parameters, leading to an even more fine-tuned model. The following code removes the final three values of our series as described above, and stores the resulting 37-session training data as *train_series.*

*   *#remove final three values to form training data*
*   train_series=series.iloc[0:len(series)-3]

We are now ready to fit an AR(1) model to the therapist series and MA(1) model to the client series, using the *SARIMAX* class in *statsmodels* and our training data *train_series*. The following code performs the necessary import and model fitting, naming the therapist and client models *model1* and *model2*, respectively. The AR(1) model is specified by *order*=*(1*,*0*,*0)* as per the (*p*,*d*,*q*) nomenclature introduced above, while the MA(1) model is specified by *order*=*(0*,*0*,*1)*. Specifying *trend*=*‘c’* tells Python to include the constant/intercept term in the model. This could be removed, and the model refitted, if the constant/intercept turns out to be statistically insignificant. The *model.summary()* will generate the output shown below.

*   *#fit candidate models*
*   import statsmodels.api as sm
*   model1=sm.tsa.SARIMAX(train_series.Therapist, order=(1,0,0),trend=‘c’').fit()
*   model1.summary()
*   model2=sm.tsa.SARIMAX(train_series.Client, order=(0,0,1),trend=‘c’).fit()
*   model2.summary()

[Figure 5.6](#c5.xhtml_f5.6) are screenshots of the output for the AR(1) (top) and MA(1) model (bottom). Among other details, the series (or dependent variable) and fitted model, the number of observations, and model fit statistics are shown at the top of each output. Residual diagnostics like the Ljung-Box Q and its associated p-value, to be discussed in the next step, are shown at the bottom. The middle panel shows the estimated parameters (coef), standard errors, and z-scores (number of standard deviations away from 0), *p*-values of the parameters, and 95% confidence intervals of the estimates. *Sigma2* estimates the variance of the error term a*[t]***[,]** which essentially quantifies how well the model predicts observed values. For both models, the intercepts and AR(1)/MA(1) operators (represented as *ar.L1* and *ma.L1*) are all significantly different from zero (*p*<0.01). Plugging the parameters into the general forms described above, the models for our two series are

![A screenshot showing various statistics generated by Python as output of time series model fitting](OEBPS/images/fig5.6.jpg)

[*Figure 5.6*](#c5.xhtml_re_f5.6) Output of time series model fitting

*   therapist series: y*[t]* = 16.6586 + 0.6629y*[t-1]* + a*[t]*
*   client series: y*[t]* = 42.2339 − 0.6256a*[t-1]* + a*[t]*[.]

As mentioned above, different statistical software may produce slightly different results because of varying approaches to parameter estimation. For example, *sigma2* estimates can be ‘biased’ on ‘unbiased’ depending on whether the number of model parameters is taken into account ([Brockwell & Davis, 2016](#c5.xhtml_re_TNFUK-C005_CIT00005)). These differences are usually minor and understanding the technical details is not necessary for our purposes. With the models in hand, the final step before interpreting them is to evaluate their quality.

### Step 5: Evaluate predictive accuracy, model fit, and residual diagnostics

Evaluating a time series model involves three interrelated aspects: (1) predictive accuracy: how well it predicts observed values, especially the testing dataset, (2) model fit: how well it fits the data in general, and (3) residual diagnostics: whether the model has captured all patterns from the series (or squeezed all the juice from the sugarcane). If we are satisfied with all three, we can move on to the final step of interpreting the model in context. If not, we return to Step 3 and select another candidate model.

Predictive accuracy and model fit can be visually evaluated by plotting the model predicted values, including forecasts, against the observed values. The code below generates the predicted values and forecasts using the therapist AR(1) model (*model1*). The same can be done by replacing *model1* with *model2*. Remember to also rename *predict* and *forecast* when doing so, or the results for *model1* will be overwritten.

*   *#predict and forecast values*
*   predict=(model1.get_prediction(start=1,end=len(series)))
*   predictinfo=predict.summary_frame()
*   forecast=(model1.get_prediction(start=len(series),end=len(series)+3))
*   forecastinfo=forecast.summary_frame()

Note that *predict* consists of predicted values from the first session (*start*=*1*) to the last session in the original 40-session series (*end*=*len(series)*). It therefore includes the predicted values for the final three sessions, which we could then compare against the testing data. A summary of the results, including the predicted values and their 95% confidence intervals, is generated by *predict.summary_frame()* and stored as *predictinfo.* On the other hand, *forecast* consists of predicted values beyond the observed interval – from session 40 to 43, which is why they are called forecasts. A summary is likewise generated and stored as *forecastinfo.*

With this information we can now generate our plot with the code below. This plots the therapist series, but relevant parts can be changed to show the client series. As usual, cosmetic details like labels, colors, and font sizes can be changed at will. *ax.axvspan()* creates a red region to compare predicted versus observed values in the last three sessions (i.e., the testing data), and *ax.fill_between()* colors the 95% confidence intervals of forecasts. [Figure 5.7](#c5.xhtml_f5.7) shows the predicted versus observed plots for both models.

![Two line plots showing the observed, predicted, and forecasted values of therapist and client talk respectively](OEBPS/images/fig5.7.jpg)

[*Figure 5.7*](#c5.xhtml_re_f5.7) Predicted vs. observed plots for both models

*   *#plot predicted/forecasted vs. observed values*
*   fig, ax = plt.subplots(figsize=(10, 5))
*   forecastinfo[‘mean’].plot(ax=ax, style= ‘k--’,label=“forecast”)
*   plt.plot(series.Therapist, label=“observed”,color=‘dodgerblue’)
*   plt.plot(predictinfo['mean'], label=“predicted”,color= ‘orange’)
*   ax.axvspan(len(train_series),len(train_series)+3,color='red',alpha=0.2,label=‘train-test’)
*   ax.fill_between(forecastinfo.index, forecastinfo[‘mean_ci_lower’], forecastinfo[‘mean_ci_upper’], color=‘grey’, alpha=0.2, label=“95% CI”)
*   ax.set_ylabel(‘Analytical thinking’, fontsize=12)
*   ax.set_xlabel(‘Session’, fontsize=12)
*   ax.set_title(‘Therapist series’,fontsize=12)
*   plt.setp(ax, xticks=np.arange(1, len(series)+4, step=2))
*   plt.legend(loc=‘best’,fontsize=10)

The blue lines depict the observed time series and the orange lines the predicted series. The red region marks the final three sessions, or the ‘train-test zone’ so to speak. The dotted line depicts forecasts after session 40, and the gray region indicates 95% confidence intervals for each forecast. Many analysts also calculate the slightly different *prediction intervals*, which we will touch upon later. The plots can reveal a lot about predictive accuracy and model fit. The main difference between the two measures is that predictive accuracy is evaluated with testing data only (i.e., the disparity between predicted values and testing data values), to judge how well the model performs on data it has not ‘seen’. Model fit, on the other hand, is often evaluated with training data only (i.e., the disparity between predicted values and training data values), to judge how well the trained model reflects the data it has ‘seen’. It is of course not possible to evaluate the quality of forecasts until the sessions actually happen.

We can see that the AR(1) model (y*[t]* = 16.6586 + 0.6629y*[t-1]* + a*[t]*) seems to capture both the ‘shape’ and the magnitude of the therapist series quite well because the two lines are close, except in the red region, which indicates poorer predictive accuracy. However, it correctly predicted the general upward movement of the series in the last three sessions. The MA(1) model (y*[t]* = 42.2339 − 0.6256a*[t-1]* + a*[t]*), on the other hand, seems to capture the shape better than the magnitude. Nevertheless, just as in previous chapters, visual assessment should be supported by more objective measures whenever possible. One option is the *mean absolute error* (MAE), which simply sums the absolute error (predicted – observed, positive values only) for all observations and divides this by the number of observations. Two similar measures are the *mean squared error* (MSE), which squares each error and divides the sum by the number of observations, and the *root mean squared error* (RMSE), which is the square root of MSE. These options are easy to interpret because they measure the error directly in terms of the unit of the series. They are thus called *scale-dependent* measures. However, if we want to compare models across different phenomena, *scale-independent* measures that calculate errors as percentages are preferred. The most common is the *mean absolute percentage error* (MAPE), which sums the percentage error ([predicted – observed] / observed * 100%) across all observations and divides this by the number of observations. However, the biggest disadvantage with MAPE is that it does not work well when observed values are 0 or close to 0, which leads to undefined or extreme values. Another less obvious disadvantage that would probably not apply to most discourse contexts is when the unit is not a ratio variable and has an arbitrary zero point (e.g., temperature), rendering percentage errors meaningless.

The code below calculates MAPE for the training data (i.e., from sessions 1 to 37), and then the testing data (from sessions 38–40), for the therapist series. The value *mape* is multiplied by 100 to express it in percentage terms.

*   *#MAPE for training data (i.e., sessions 1–37)*
*   from sklearn.metrics import mean_absolute_percentage_error
*   mape = mean_absolute_percentage_error(train_series.Therapist, predict.predicted_mean.iloc[0:len(train_series)])
*   mape*100
*   *#MAPE for testing data (sessions 38-40)*
*   mape = mean_absolute_percentage_error(series.Therapist.iloc[-3:], predict.predicted_mean.iloc[-3:])
*   mape*100

For the therapist series, MAPE=4.21% (training) and 7.96% (testing), while for the client series, MAPE=18.24% (training) and 11.67% (testing). It appears that the AR(1) model for the therapist series has a better fit and predictive accuracy than the MA(1) model for the client series. Interestingly, however, the relative performance on testing versus training data is better in the MA(1) than AR(1) model. While not a serious issue in this case, a model performing much better on training than testing data might be a sign of *overfitting* – where the predictions correspond too closely to a specific set of data, and the model therefore fails to generalize or fit additional/future data.

Other common model fit measures that can be used to evaluate ARIMA models include the Akaike Information Criterion (AIC), Bayesian Information Criterion (BIC), and the widely used coefficient of determination (*R*²). AIC/BIC evaluate models on their training dataset performance as well as complexity – with less complex models preferred over more complex ones (Chakrabarti & Ghosh, 2011). Lower AIC/BIC values indicate better models, and these values are provided in the model summary output ([Figure 5.6](#c5.xhtml_f5.6)). However, AIC/BIC are relative measures used to decide between more than one candidate model, which is not useful for us now because only one candidate model was identified for each series. Lastly, the coefficient of determination *R*² can also be considered. *R*² indicates the proportion of variation in the dependent variable (i.e., each of our two series) that is accounted for by the model. A high *R*² means the model captures much of the variation or, equivalently, produces small error residuals (predicted – observed values). It is therefore conceptually similar to MSE or RMSE, but for that reason should not be used to compare different models directly. The following code calculates *R*² for the therapist training data. Notice that both MAPE and *R*² are imported from *sklearn.metrics.*

*   *#R2 for training data*
*   from sklearn.metrics import r2_score
*   r2 = r2_score(train_series.Therapist, predict.predicted_mean.iloc[0:len(train_series)])

For the therapist series, *R*² = 0.885 and for the client series *R*² = 0.620\. These measures concur with the previous MAPE evaluation of the better fit of the AR(1) model for the therapist series, although the MA(1) model for the client series is also acceptable.

Having evaluated predictive accuracy and model fit, the final part of Step 5 is to perform residual diagnostics. This tends to be neglected when reporting regression analyses, but it is an important step to evaluate whether any patterns in the data have been ‘left over’. In our time series context, it means to check if the candidate model has extracted all juice from the sugarcane – or transformed the original series into patternless residuals or ‘white noise’ ([Figure 5.2](#c5.xhtml_f5.2)). We do this by checking (1) if there is autocorrelation in the residuals, (2) if the mean of the residuals is near-zero, and (3) if the residuals are normally distributed. For (1), we treat the residuals across sessions (predicted – observed values) as a time series itself and evaluate its (P)ACF just like in Step 2 of our main process. Absence of spikes in (P)ACF at all lags implies that there is no more autocorrelational information left in the residuals. On the other hand, spikes would suggest that the residuals are still patterned across time, which needs to be addressed either by modeling the residual series and adding it to the original model or by going back to Step 3 to choose another candidate model. For (2), we check if the residual series has a mean value close to zero, which suggests that positive and negative errors cancel one another out. A non-zero mean would lead to biased forecasts in either direction, which is often addressed by simply adjusting forecasts by an amount equivalent to the mean. Lastly, it is ideal (but not necessary) for the residuals to be normally distributed and heteroscedastic for easier calculation of forecast prediction intervals. For example, the 95% prediction intervals for a one-step-ahead forecast would simply be the forecasted value ± 1.96 standard deviations of the normally distributed residual series. If the residuals are not normally distributed, prediction intervals would require more complicated bootstrapping methods to derive.

The following code first obtains the residuals from a model (*model1* in this case), and then produces a convenient collection of relevant plots, including the (P)ACF correlograms, a raw plot of the residuals across sessions, and histogram showing its distribution. [Figure 5.8](#c5.xhtml_f5.8) shows the plots for *model1*, the AR(1) model for the therapist series.

![Four plots showing standard residual diagnostics in time series analysis - the (P)ACF, time plot, and histogram of residuals](OEBPS/images/fig5.8.jpg)

[*Figure 5.8*](#c5.xhtml_re_f5.8) Residual diagnostic plots

*   *#obtain residuals from model*
*   residuals = model1.resid
*   *#residual diagnostic plots*
*   fig,axes=plt.subplots(2,2)
*   fig.tight_layout(pad=2.0)
*   fig.suptitle(‘Residual diagnostics’,fontsize=14,y=1.05)
*   plot_acf(residuals, ax=axes[0,0], alpha=0.05, title=‘ACF of residuals’, lags=10)
*   plot_pacf(residuals, ax=axes[0,1], alpha=0.05, title=‘PACF of residuals’, lags=10)
*   residuals.plot(ax=axes[1,0], title=‘Residuals series plot’)
*   sns.distplot(residuals,kde=True, axlabel=‘Residuals histogram’,ax=axes[1,1])

The correlograms clearly show that there are no (P)ACF spikes in the residuals. This also reflects the result of the Ljung-Box Q test (Q=0.14, *p*=0.71) shown at the bottom left of *model1*’s summary in [Figure 5.6](#c5.xhtml_f5.6), where H[0] = the series is independently distributed and has zero autocorrelation. The raw plot of the residuals suggests that it fluctuates around a mean of near-zero, as further confirmed by the histogram. Lastly, the distribution appears normal, which can be confirmed with a Shapiro-Wilk test of normality (H[0] = the series is normally distributed) using the code below. The result (W=0.974, *p*=0.542) confirms that the *model1* residuals are normally distributed.

*   *#shapiro-wilk test of normality of residuals*
*   stats.shapiro(residuals)

It is now time to consider all the information gathered in Step 5 and decide if the candidate model is adequate. While predictive accuracy, model fit, and residual diagnostic statistics are automatically computed, the final decision may depend on other factors like knowledge of the modeled phenomenon and the specific objectives of modeling. It is well known that discourse is “messy” in content and structure ([Eubanks, 1999](#c5.xhtml_re_TNFUK-C005_CIT00008)). We should therefore not expect the same extent of structural regularity in discourse as compared to, say, annual sales data of familiar products. We should further consider if our objective is to understand the ‘shape’ of the series or to make reliable predictions/forecasts. Understanding the shape or structural signature of the data is likely to be more pertinent in most discourse analytic situations. Given these considerations, we would thus pay more attention to the fact that (1) the model parameters are statistically significant, (2) the shape of the observed and predicted plots is similar, and (3) the residuals are not autocorrelated and have a near-zero mean. We would be more inclined to overlook poor predictive accuracy, non-normally distributed residuals, and/or large confidence intervals of forecasts. For the example of *model1* we have been discussing so far, we can therefore conclude that our AR(1) model for therapist analytical thinking is adequate, and we can proceed to the final step of interpreting the model in context. In other words, we now have confidence that the aforementioned structural signature described by the model is a good account of the nature of our series. If we instead conclude that the model is inadequate, the process reverts to Step 3 where another candidate model is chosen.

### Step 6: Interpret model in context

The final step of interpreting the model means to relate its parameters, and the structural signature they constitute, to our understanding and/or qualitative analysis of the (discourse) phenomena in their context(s) of occurrence. Recall that our two models for therapist and client analytical thinking are, respectively

*   AR(1): y*[t]* = 16.6586 + 0.6629y*[t-1]* + a*[t]*
*   MA(1): y*[t]* = 42.2339 − 0.6256a*[t-1]* + a*[t]*[.]

The following points detail their structural signatures from a comparative perspective

*   the estimated mean *μ* of therapist analytical thinking is 16.6586/(1-0.6629)= **49.417** (since the constant term 16.6586=(1– Φ[1] )*μ*), while that of client analytical thinking is **42.2339**. These are close to the earlier calculated sample means (i.e., mean of the observed series) of 49.999 and 42.001, respectively. The therapist demonstrates a higher level of analytical thinking (i.e., formal, logical, and hierarchical versus informal, personal, here-and-now, and narrative) than the client, which is not surprising for CBT dyads
*   for the therapist, a 1-unit increase/decrease in analytic thinking predicts a 0.6629-unit increase/decrease in the immediately following session, with no significant influence beyond that. This implies a forward but short-term momentum of analytical thinking display that could be linked to either a strategic stepping up of some analytically oriented technique or, conversely, a strategic relaxation of the same.
*   for the client, a 1-unit increase/decrease in the residual (i.e., prediction error) predicts a 0.6256-unit decrease/increase in analytical thinking in the immediately following session, with no significant influence beyond that. This implies a session-to-session ‘bounce’ where unexpectedly high/low displays of analytical thinking tend to be balanced out by a movement in the opposite direction in the following session. It could be linked to some ‘reactionary’ dynamic where the client self-monitors and adjusts their linguistic display on a sessional basis.
*   considering the two signatures together, the contrasting structural signatures in our CBT dyad is consistent with the therapist–client linguistic asynchrony uncovered via cluster analysis in [Chapter 3](#c3.xhtml_c3), although the analysis is limited only to one variable here.

The time series models lend a useful complementary perspective to the previous cluster analysis outcomes since the latter regards (sub)sessions as independent units of analysis while time series analysis directly exploits the interdependence or autocorrelation among session properties. This means that time series and cluster analysis could be used as complementary tools for the same research, training, and/or self-evaluation purposes previously highlighted. To further investigate how the structural signatures are manifested in context, we can adopt a strategy of manually examining therapist–client interaction for analytical thinking-related linguistic behavior at one-session intervals, as informed by the models. The extract below is from just one session, but it provides an example of a starting point for such qualitative investigation.

1.  THERAPIST: Okay. Because what you just said is what you can do. And I haven’t heard the irrational beliefs yet.
2.  CLIENT: Okay, here they are. Sorry. Yes, here they are. Okay, so, I need the surgery to reduce my pain – where are the irrational beliefs? Oh, no, here it is. I need the surgery to reduce my pain; otherwise, I can’t go on in life as I should. I’m just going to go through – shall I go through them?
3.  THERAPIST: Quickly, yes.
4.  CLIENT: Okay. “Others will not approve of my negative attitude, and I couldn’t stand that”. “Comparing myself to this guy going into surgery and telling myself he’s better than me, as he shouldn’t be. And I can’t stand my mother thinking I’m not strong enough to recover as fast as he does”.
5.  THERAPIST: Well done in identifying the irrational beliefs. When I say, “Well done,” – I also mean “Well caught.”
6.  CLIENT: Well caught, right. I feel angry towards my mom for pushing me back to work when the surgery hasn’t even happened, and I can’t stand that feeling.
7.  THERAPIST: But perhaps, “My mother shouldn’t have told me—” is a more helpful way of expressing the irrational belief here.
8.  CLIENT: Ah, got you. Okay.
9.  THERAPIST: Remember: precision is helpful when identifying the irrational beliefs.
10.  CLIENT: Precision, okay. My mother –
11.  THERAPIST: But you’re doing very well.
12.  CLIENT: My mother shouldn’t have told me to go back to work when this other person is or whatever before the surgery hasn’t even happened yet. And I can’t stand that feeling. I shouldn’t feel this, as she – I shouldn’t be thinking in this way, as she is expressing herself. And she is just expressing herself. It’s unfair – oh, wait, maybe this is where – hold on, I didn’t organize it for whatever – no, no.
13.  THERAPIST: Which, by the way, is a lesson that the more well-organized your ABCs are, the more clearly the disputing steps can follow.

The extract typifies CBT interaction. The therapist adopts an analytical, and often instructive, tone in guiding the client through identifying her irrational beliefs as a precursor to disputing them. This is apparent from turns 1, 5, 7, and 9\. The client plays a more passive role in responding to the therapist’s instruction, narrating her thoughts and reflections on her feelings towards her mother. Unsurprisingly, the therapist scores higher on analytical thinking. The AR(1) model is realized by a momentum where the therapist’s display of analytical thinking strengthens from one session to the next, indicative of a strategic stepping up of relevant techniques (e.g., directing, questioning, summarizing) – or conversely, a gradual relaxation when the focus of treatment shifts elsewhere. The upward-downward cycle is relatively frequent as analytical thinking scores are mutually correlated across (only) one-session intervals. The client’s MA(1) model, on the other hand, is realized by a more reactionary and potentially ‘self-adjusting’ tendency, which we see traces of in turns 6, 8, and 10\. Since present values are correlated with past residuals, likewise across one-session intervals, unexpectedly high/low displays of analytical thinking tend to be balanced out by a movement in the opposite direction in the following session. The fact that both contrasting trajectories play out over the same one-session interval (as both AR and MA models have an order of 1) points towards what we may call ‘asynchrony in tandem’ – which again dovetails with [Chapter 3](#c3.xhtml_c3)’s finding that none of the sampled CBT sessions were synchronized. Our sample analysis deals with only one LIWC variable as the introduced Box-Jenkins method is fundamentally a univariate modeling approach. We can expect more intricate findings by repeating the procedure on other variables, or using more complex approaches that model the relationships between multiple variables as they change across time. Examples include *vector autoregression* models ([Lütkepohl, 2005](#c5.xhtml_re_TNFUK-C005_CIT00017)) that are beyond our scope.

At a more general level of analysis, the very observation of whether the time series at hand is

*modelable* ([Tay, 2021](#c5.xhtml_re_TNFUK-C005_CIT00027)), which is revealed as early as Step 2, can also be insightful. A modelable series is simply a series of measurements for which a well-defined model can be found to fit, implying some regularity across time in the underpinning processes and/or phenomena. Conversely, a non-modelable series randomly fluctuates over time such that (P)ACF have no spikes at all lags. We could also say the series is white noise right from the beginning. In many discourse analytic contexts, these discourse-relevant measures are assumed to reflect and/or even constitute some background social reality, and the very objective of discourse analysis is to theorize the relationship between the two. The (non)modelability of a discourse time series, considered together with relevant background knowledge, would therefore point towards one of the following relationships:

*   A non-modelable series occurring against a correspondingly unpredictable background reality. This appears to be the most ‘innocuous’ scenario where no link is established between the two. An example is some discourse feature used in an unpatterned way across daily news reports.
*   A modelable series occurring against an unpredictable background reality. This means that the discourse feature is patterned *despite* its ostensible background being non-patterned, and implies the strategic use of language/discourse to *construe* or *construct* reality, as widely assumed in critical discourse analytic approaches. An example is some discourse feature used in a patterned way across daily news reports.
*   A non-modelable series occurring against a predictable background reality. This could either imply an ‘innocuous’ relationship, where there is no evidence that the discourse feature is strategically linked to the background, or a more subtle construal strategy, where care is taken to avoid perceptions of this link. An example of the former is the use of a non-Olympics-related discourse feature over four-yearly cycles, and the latter is the use of an Olympics-related feature over the same.
*   A modelable series occurring against a predictable background reality. This could again imply one of two things, depending on whether the two ‘match’; i.e., whether the model depicting the series aligns with the model depicting the background. In the former case, the predictability of the discourse corresponds to the background and simply reflect it, an example being a time series of the phrase ‘Olympic games’ in the media over four-yearly cycles. In the latter case, there would be a case for the discourse feature being used to construe a reality that diverges from what is actually going on. Many examples from the critical discourse analytic literature could be cited here.

A time series analysis of discourse could therefore be conducted holistically at both levels, with accounts of the specific time series models that fit the data as well as the general relationship between its (non)-modelablity and the nature of the underpinning context. As mentioned earlier, forecasting values is another key element of time series analysis that may not always be relevant to discourse analysts, but could shed prognostic light on the likely course of psychotherapy treatment. Returning to our therapist model y*[t]* = 16.6586 + 0.6629y*[t-1]* + a*[t]*, the forecasted analytical thinking score for the forthcoming 41st session can be obtained by simply substituting the value of the 40th session into y*[t-1.]* Note that a*[t]* is the error term in the 41st session and can only be calculated once the actual value of the 41st session is known. Also, for longer forecasting horizons many intervals into the future, each successive forecast will itself be based upon a forecasted value. Prediction intervals take this into account and thus always become longer as the horizon increases. Confidence intervals, on the other hand, estimate the uncertainty of each predicted value only at that point in time. The difference between them is, however, not always crucial in practice (Granger & Newbold, 1986).

[Figure *5*.*7*](#c5.xhtml_f5.7) illustrated our three-session-ahead forecasts in both series, with 95% confidence intervals. This gives therapists a prognostic idea of how the linguistic display of analytical thinking is likely to be *if the current interactional dynamic continues*. It therefore also allows them to plan or adjust their interactional styles should the forecasted values be deemed undesirable for some reason. This is analogous to using time series models for statistical process control (Alwan & Roberts, 1988) in manufacturing and other industries, where statistical analysis informs the monitoring and quality control of various processes. Nevertheless,

statistical forecasting techniques that rely entirely on data and probability principles should be seen as just one of many tools. Judgmental or ‘qualitative forecasts’ that rely more on knowledge and experience could be just as important in research and practice ([Hyndman & Athanasopoulos, 2018](#c5.xhtml_re_TNFUK-C005_CIT00011)). As mentioned, the complementary use of data analytic techniques like cluster analysis and time series analysis should also be encouraged to offer the therapist/researcher multiple perspectives for research, training, and self-evaluation.

## Python code used in this chapter

The Python code used throughout the chapter is reproduced in sequence below for readers’ convenience and understanding of how the analysis gradually progresses.

**Generating and plotting a random series**

*   *#generate and plot 100 random values*
*   pd.DataFrame(np.random.normal(0,1,100)).plot()

**Computing and plotting (P)ACF**

*   *#compute (P)ACF*
*   from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
*   from statsmodels.tsa.stattools import acf, pacf
*   series=pd.read_csv(‘data.csv’,index_col=‘t’)
*   acf(series.y,nlags=10)
*   pacf(series.y,nlags=10)
*   *#plot (P)ACF*
*   plot_acf(series.y, lags=10, alpha=0.05, title=‘Autocorrelation function’)
*   plot_pacf(series.y, lags=10, alpha=0.05, title=‘Partial autocorrelation function’)

**Seasonal decomposition**

*   *#seasonal decomposition of time series*
*   from statsmodels.tsa.seasonal import seasonal_decompose
*   series.index=pd.date_range(freq=‘m’,start=‘1949’,periods=len(series))
*   seasonal_decompose(series.y).plot()

**STEP 1: Inspect series**

*   *#inspect series*
*   series=pd.read_csv(‘data.csv’,index_col=‘Session’)
*   series.plot(subplots=True)
*   series.describe()
*   *#ADF test for stationarity*
*   from statsmodels.tsa.stattools import adfuller
*   adfuller(series.Therapist, autolag=‘AIC’)[1]
*   *#Breusch-Pagan test for homoscedasticity*
*   from statsmodels.formula.api import ols
*   series[‘time’]=np.array(range(len(series)))
*   model = ols(‘Therapist ~ time’, data=series).fit()
*   def create_array(col):
*   s = []
*   for i in col:
*   a = [1,i]
*   s.append(a)
*   return (np.array(s))
*   array = create_array(series.Therapist)
*   from statsmodels.stats.diagnostic import het_breuschpagan
*   het_breuschpagan(model.resid, array)[1]
*   *#differencing*
*   series[‘Therapist_diff’]= series.Therapist.diff(periods=1)

**STEP 2: Compute (P)ACF**

*   *#multiple (P)ACF plots*
*   fig,axes=plt.subplots(2,2)
*   fig.text(0.5, 0.05, ‘Therapist vs. Client (analytical thinking)’,ha=‘center’,fontsize=15)
*   plot_acf(series.Therapist, ax=axes[0,0], alpha=0.05, title=‘Therapist ACF’,lags=10)
*   plot_pacf(series.Therapist,ax=axes[0,1], alpha=0.05, title=‘Therapist PACF’, lags=10)
*   plot_acf(series.Client, ax=axes[1,0], alpha=0.05, title=‘Client ACF’,lags=10)
*   plot_pacf(series.Client,ax=axes[1,1], alpha=0.05, title=‘Client PACF’, lags=10)

**STEP 4: Fit model and estimate parameters**

*   *#remove final three values to form training data*
*   train_series=series.iloc[0:len(series)-3]
*   *#fit candidate models*
*   import statsmodels.api as sm
*   model1=sm.tsa.SARIMAX(train_series.Therapist, order=(1,0,0),trend= ‘c’).fit()
*   model1.summary()
*   model2=sm.tsa.SARIMAX(train_series.Client, order=(0,0,1),trend=‘c’).fit()
*   model2.summary()

**STEP 5: Evaluate predictive accuracy, model fit, and residual diagnostics**

*   *#predict and forecast values*
*   predict=(model1.get_prediction(start=1,end=len(series)))
*   predictinfo=predict.summary_frame()
*   forecast=(model1.get_prediction(start=len(series),end=len(series)+3))
*   forecastinfo=forecast.summary_frame()
*   *#plot predicted/forecasted vs. observed values*
*   fig, ax = plt.subplots(figsize=(10, 5))
*   forecastinfo[‘mean’].plot(ax=ax, style=‘k--’,label=“forecast”)
*   plt.plot(series.Therapist, label=“observed”,color=‘dodgerblue’)
*   plt.plot(predictinfo[‘mean’], label=“predicted”,color=‘orange’)
*   ax.axvspan(len(train_series),len(train_series)+3,color=‘red’,alpha=0.2,label=‘train-test’)
*   ax.fill_between(forecastinfo.index, forecastinfo[‘mean_ci_lower’], forecastinfo[‘mean_ci_upper’], color=‘grey’, alpha=0.2, label=“95% CI”)
*   ax.set_ylabel(‘Analytical thinking’, fontsize=12)
*   ax.set_xlabel(‘Session’, fontsize=12)
*   ax.set_title(‘Therapist series’,fontsize=12)
*   plt.setp(ax, xticks=np.arange(1, len(series)+4, step=2))
*   plt.legend(loc=‘best’,fontsize=10)
*   *#MAPE for training dataset (i.e.*, *sessions 1-37)*
*   from sklearn.metrics import mean_absolute_percentage_error
*   mape_train = mean_absolute_percentage_error(train_series.Therapist, predict.predicted_mean.iloc[0:len(train_series)])
*   mape_train*100
*   *#MAPE for testing dataset (sessions 38-40)*
*   mape_test = mean_absolute_percentage_error(series.Therapist.iloc[-3:], predict.predicted_mean.iloc[-3:])
*   Mape_test*100
*   *#R2 for training data*
*   from sklearn.metrics import r2_score
*   r2 = r2_score(train_series.Therapist, predict.predicted_mean.iloc[0:len(train_series)])
*   *#obtain residuals from model*
*   residuals = model1.resid
*   *#residual diagnostic plots*
*   fig,axes=plt.subplots(2,2)
*   fig.tight_layout(pad=2.0)
*   fig.suptitle(‘Residual diagnostics’,fontsize=14,y=1.05)
*   plot_acf(residuals, ax=axes[0,0], alpha=0.05, title=‘ACF of residuals’, lags=10)
*   plot_pacf(residuals, ax=axes[0,1], alpha=0.05, title=‘PACF of residuals’, lags=10)
*   residuals.plot(ax=axes[1,0], title=‘Residuals series plot’)
*   sns.distplot(residuals,kde=True, axlabel=‘Residuals histogram’,ax=axes[1,1])
*   *#shapiro-wilk test of normality of residuals*
*   stats.shapiro(residuals)

## References

1.  [Allen, M.](#c5.xhtml_TNFUK-C005_CIT00001) (2017). Markov analysis. In Mike Allen (Ed.), The SAGE encyclopedia of communication research methods (pp. 906–909). Sage.
2.  [Althoff, T.](#c5.xhtml_TNFUK-C005_CIT00002), Clark, K., & Leskovec, J. (2016). Large-scale analysis of counseling conversations: An application of natural language processing to mental health. Transactions of the Association for Computational Linguistics, *4*, 463–476.
3.  [Bollerslev, T.](#c5.xhtml_TNFUK-C005_CIT00003) (1986). Generalized autoregressive conditional heteroskedasticity. Journal of Econometrics, *31*(3), 307–327.
4.  [Bowerman, B.](#c5.xhtml_TNFUK-C005_CIT00004), & O’Connell, R. (1987). Time series forecasting: Unified concepts and computer implementation (2nd ed.). Duxbury Press.
5.  [Brockwell, P. J.](#c5.xhtml_TNFUK-C005_CIT00005), & Davis, R. A. (2016). Introduction to time series and forecasting (3rd ed.). Springer.
6.  [Chatfield, C.](#c5.xhtml_TNFUK-C005_CIT00006) (1989). The analysis of time series: An introduction (4th ed.). Chapman and Hall.
7.  [Earnest, A.](#c5.xhtml_TNFUK-C005_CIT00007), Chen, M. I., Ng, D., & Leo, Y. S. (2005). Using autoregressive integrated moving average (ARIMA) models to predict and monitor the number of beds occupied during a SARS outbreak in a tertiary hospital in Singapore. BMC Health Services Research, *5*, 1–8\. [https://doi.org/10.1186/1472-6963-5-36](https://doi.org/10.1186/1472-6963-5-36)
8.  [Eubanks, P.](#c5.xhtml_TNFUK-C005_CIT00008) (1999). Conceptual metaphor as rhetorical response: A reconsideration of metaphor. Written Communication, *16*(2), 171–199.
9.  [Gelo, O. C. G.](#c5.xhtml_TNFUK-C005_CIT00009), & Mergenthaler, E. (2003). Psychotherapy and metaphorical language. Psicoterapia, *27*, 53–65.
10.  [Hopper, P. J.](#c5.xhtml_TNFUK-C005_CIT00010), & Traugott, E. C. (2003). Grammaticalization (2nd ed.). Cambridge University Press.
11.  [Hyndman, R. J.](#c5.xhtml_TNFUK-C005_CIT00011), & Athanasopoulos, G. (2018). Forecasting: Principles and practice. OTexts.
12.  [Keating, B.](#c5.xhtml_TNFUK-C005_CIT00012), & Wilson, J. H. (2019). Forecasting and predictive analytics (7th ed.). McGraw-Hill.
13.  [Kopp, R. R.](#c5.xhtml_TNFUK-C005_CIT00013), & Craw, M. J. (1998). Metaphoric language, metaphoric cognition, and cognitive therapy. Psychotherapy, *35*(3), 306–311.
14.  [Lai, D.](#c5.xhtml_TNFUK-C005_CIT00014) (2005). Monitoring the SARS epidemic in China: A time series analysis. Journal of Data Science, *3*(3), 279–293\. [https://doi.org/10.6339/JDS.2005.03(3).229](https://doi.org/10.6339/JDS.2005.03(3).229)
15.  [Levitt, H.](#c5.xhtml_TNFUK-C005_CIT00015), Korman, Y., & Angus, L. (2000). A metaphor analysis in treatments of depression: Metaphor as a marker of change. Counselling Psychology Quarterly, *13*(1), 23–35.
16.  [Luborsky, L.](#c5.xhtml_TNFUK-C005_CIT00016), Auerbach, A., Chandler, M., Cohen, J., & Bachrach, H. (1971). Factors influencing the outcome of psychotherapy: A review of quantitative research. Psychological Bulletin, *75*(3), 145–185.
17.  [Lütkepohl, H.](#c5.xhtml_TNFUK-C005_CIT00017) (2005). New introduction to multiple time series analysis. Springer. [https://link.springer.com/book/10.1007/978-3-540-27752-1](https://link.springer.com)
18.  [Mergenthaler, E.](#c5.xhtml_TNFUK-C005_CIT00018) (1996). Emotion-Abstraction patterns in verbatim protocols: A new way of describing psychotherapeutic processes. Journal of Consulting and Clinical Psychology, *64*(6), 1306–1315.
19.  [Rizzuto, A. M.](#c5.xhtml_TNFUK-C005_CIT00019) (1993). First person personal pronouns and their psychic referents. International Journal of Psychoanalysis, *74*(3), 535–546.
20.  [Sarpavaara, H.](#c5.xhtml_TNFUK-C005_CIT00020), & Koski-Jännes, A. (2013). Change as a journey-clients’ metaphoric change talk as an outcome predictor in initial motivational sessions with probationers. Qualitative Research in Psychology, *10*(1), 86–101.
21.  [Sims, P. A.](#c5.xhtml_TNFUK-C005_CIT00021) (2003). Working with metaphor. American Journal of Psychotherapy, *57*(4), 528–536.
22.  [Tagliamonte, S. A.](#c5.xhtml_TNFUK-C005_CIT00022) (2012). Variationist sociolinguistics: Change, observation, interpretation. Wiley-Blackwell.
23.  [Tay, D.](#c5.xhtml_TNFUK-C005_CIT00023) (2017a). Quantitative metaphor usage patterns in Chinese psychotherapy talk. Communication and Medicine, *14*(1), 51–68.
24.  [Tay, D.](#c5.xhtml_TNFUK-C005_CIT00024) (2017b). Time series analysis of discourse: A case study of metaphor in psychotherapy sessions. Discourse Studies, *19*(6), 694–710.
25.  [Tay, D.](#c5.xhtml_TNFUK-C005_CIT00025) (2019). Time series analysis of discourse: Method and case studies. Routledge.
26.  [Tay, D.](#c5.xhtml_TNFUK-C005_CIT00026) (2020). Affective engagement in metaphorical versus literal communication styles in counseling. Discourse Processes, *57*(4), 360–375.
27.  [Tay, D.](#c5.xhtml_TNFUK-C005_CIT00027) (2021). Modelability across time as a signature of identity construction on YouTube. Journal of Pragmatics, *182*, 1–15.
28.  [Tay, D.](#c5.xhtml_TNFUK-C005_CIT00028) (2022). Time series analysis with python. In D. Tay & M. X. Pan (Eds.), Data analytics in cognitive linguistics (pp. 49–74). De Gruyter. [https://doi.org/10.1515/9783110687279-003](https://doi.org/10.1515/9783110687279-003)
29.  [Van Staden, C. W.](#c5.xhtml_TNFUK-C005_CIT00029), & Fulford, K. W. M. M. (2004). Changes in semantic uses of first person pronouns as possible linguistic markers of recovery in psychotherapy. Australian and New Zealand Journal of Psychiatry, *38*(4), 226–232\. [https://doi.org/10.1111/j.1440-1614.2004.01339.x](https://doi.org/10.1111/j.1440-1614.2004.01339.x)

# 6 Conclusion

DOI: [10.4324/9781003360292-6](https://doi.org/10.4324/9781003360292-6)

## Data analytics as a rifle and a spade

Readers should now have an adequate conceptual understanding of basic data analytic techniques like Monte Carlo simulations, the *k*-means clustering and *k*-nearest neighbors algorithms, and ARIMA time series analysis. Each of these techniques was demonstrated to address specific questions in psychotherapy research and practice across the trajectory from data collection to analysis. Readers can adopt and apply the annotated Python code provided at the end of each chapter to their own datasets and objectives. In [Chapter 2](#c2.xhtml_c2), the Monte Carlo method was introduced as a flexible solution to the practical problem of missing transcripts, by using what is statistically known about available data to estimate a range of probable values that would have been taken on by the missing data. [Chapters 3](#c3.xhtml_c3) and [4](#c4.xhtml_c4), respectively, introduced key examples of unsupervised and supervised machine learning techniques. [Chapter 3](#c3.xhtml_c3) showed how *k*-means clustering, as well as other clustering algorithms like AHC, can be used to discern latent groups among psychotherapy transcripts. This, in turn, forms the basis for a linguistic (a)synchrony measure that can be used for research and practitioner self-reflection alike. While *k*-means clustering is an unsupervised technique to induce groups in the dataset, [Chapter 4](#c4.xhtml_c4) followed it up by introducing *k*-NN as a supervised technique that works with pre-existing groups. This again presents various analytical options for research and practice, such as evaluating the extent to which linguistic differences can discriminate important non-linguistic groupings like therapy type, good/bad outcomes, and so on. Lastly, [Chapter 5](#c5.xhtml_c5) demonstrated ARIMA time series analysis as a methodological tool for research, practitioner self-reflection, and other objectives related to prognosis. These include understanding how language use exhibit structurally regular patterns or signatures of change across sessions, how these relate with non-linguistic measures of change, and the possibility of forecasting future language use.

Relating the above applications back to the arguments made in [Chapter 1](#c1.xhtml_c1) for harnessing data analytics for discourse analysis, the examples throughout the book have collectively shown how

*   discourse analytic constructs have underexplored data analytic dimensions.
*   data analytic outcomes can be interpreted in ways that uniquely address specific issues in an area of discourse research and/or practice.
*   planned and unplanned analytical processes alike can stimulate hypotheses for further investigation.

As the first two points above describe the efficacy of data analytics and the third point its exploratory value, it is useful to metaphorically describe data analytics as both a ‘rifle’ and a ‘spade’ for doing discourse analysis. Rifles are designed for precise aiming and accuracy when hitting the target. Likewise, finding appropriate data analytic tools and solutions to investigate discourse analytic constructs like (a)synchrony and identity construction is like an aiming exercise that locks the relevant questions on target, with systematic and replicable techniques to ensure that the bullets hit the target with a high level of reliability. Beyond this conceptualization of data analytics as a ‘problem solver’, it is also an under-utilized spade for ploughing new ground, sowing new seeds, and finding something unexpected, all of which are very much in the inductive spirit of discourse analytic research. We witnessed scenarios where by-products of the main analytical process – from observed differences in the predictive accuracy of different simulation runs in [Chapter 2](#c2.xhtml_c2) to precision versus recall scores in [Chapter 4](#c4.xhtml_c4) – pointed towards new directions for research that often lie beyond the original scope of inquiry. Therefore, while hitting predetermined research targets using the rifle of data analytics, one should also have their spade in hand to dig up surprises along the way. Emphasizing either metaphor runs the risk of obscuring the other, so the most important point to remember is that data analytics functions as both – and often simultaneously.

It was also emphasized at various points that there is much room for interested readers to go beyond the present introductory scope and further their understanding of data analytics. Useful and relatively affordable online resources include, as mentioned in the introduction chapter, datacamp.com and towardsdatascience.com. The following are some suggested learning directions that are covered by these resources, each of which would deserve its own monograph. First, while we relied mainly on LIWC scores, readers can explore a wide range of other quantification schemes for their language and discourse data. Pretrained language models using Google’s Word2Vec, for example, can be freely downloaded and used to derive word and document vectors for one’s own discourse data. It is, of course, also possible to construct unique quantification schemes to better reflect one’s data and objectives, such as focusing on particular lexical categories only. Second, readers can equip themselves with many other techniques useful for discourse research, ideally together with variant algorithms for the same technique. For instance, in large part because it is already well known, this book did not discuss *regression* and its variants where the outcome of interest is continuous rather than categorical. Variant algorithms that employ different logical and computational procedures to perform classification and clustering tasks were briefly mentioned throughout, and a key step towards data analytics mastery is to practice implementing them (e.g., as an *ensemble*) and comparing their outcomes. The latter is, in fact, an interesting and underdeveloped area for discourse research in its own right. Other underexplored techniques that can be readily implemented in Python and harnessed for discourse research include *survival analysis* and *association rules mining*, both of which unfortunately lie beyond the present scope. Third, readers can explore many other ways to enhance, validate, and/or evaluate data analytic models to counter perennial problems like *overfitting/underfitting*, imbalanced datasets, and so on. These include skills like *feature selection* (selecting the most important or relevant features instead of using all features to train models), *feature extraction* (transforming raw data into distinct features while retaining as much information in the raw data as possible), *feature engineering* (creating new features from existing ones; see example below), *regularization* (imposing penalty terms on models to avoid overfitting), and so on. Last but not least, while often overlooked as just a matter of aesthetics, readers can further hone their *data visualization* and communication skills for important purposes like teaching and knowledge dissemination. Excellent Python visualization libraries besides the standard duo of *matplotlib* and *seaborn* include *Yellowbrick*, *Plotly*, and *Bokeh*, many of which have advanced interactive visualization capabilities supported by full online documentation.

## Applications in other discourse contexts

It was emphasized early in [Chapter 1](#c1.xhtml_c1) that although all major examples in this book are situated in the context of psychotherapy talk, the data analytic techniques are all applicable in other discourse contexts. The three widely researched contexts of media (including social media), politics, and education were suggested as prime examples. An important reason is that the temporal and dialogic aspects of discourse are often just as prominent in all of these contexts as in psychotherapy. This implies that methodological and analytical options, such as creating sub-transcripts, simulation, classification, and time series analysis, are all of potential relevance for addressing specific questions that arise in them.

Let us first consider the case of missing data and applicability of Monte Carlo simulations. All three discussed categories of data missing completely at random, at random, and not at random are equally conceivable in these discourse contexts. For example, social media researchers who employ web scraping and text mining techniques to gather data from platforms like Facebook and Twitter may face technical, ethical, and legal challenges that result in missing or incomplete data ([Bruns, 2019](#c6.xhtml_re_TNFUK-C006_CIT00002)). Researchers of political discourse face similar issues as they turn increasingly towards social media platforms as a primary source of data ([Stieglitz & Dang-Xuan, 2013](#c6.xhtml_re_TNFUK-C006_CIT00013)). Classroom discourse analysis ([Rymes, 2016](#c6.xhtml_re_TNFUK-C006_CIT00012)), an important part of education discourse research, is yet another instance where data collection may be compromised by technical and ethical concerns. In all the above cases, the general Monte Carlo logic of estimating and evaluating a probabilistic range of outcomes based on available sample data is straightforwardly applicable given a suitable quantification scheme.

Basic (un)supervised machine learning techniques like clustering and classification also have many potential applications in these discourse contexts, without necessarily involving the enormous quantities of data that seem to typify machine learning in many peoples’ minds. We have, in fact, not delved too deeply into the issue of sample sizes because there is simply no catch-all answer to a question like ‘how many samples do I need for simulations/clustering/classification/time series analysis?’. There are well-known pros, cons, and remedies to large and small datasets alike that are beyond the present introductory scope, and, beyond basic statistical considerations, sample size determination for data analytic techniques is highly dependent on the context of analysis ([Figueroa et al., 2012](#c6.xhtml_re_TNFUK-C006_CIT00006); [Kokol et al., 2022](#c6.xhtml_re_TNFUK-C006_CIT00007)). The examples throughout this book have illustrated a practical, needs-based approach that focuses on the objectives and situation at hand rather than fixating upon *a priori* sample size determination procedures. From this perspective, recall that the main objective of clustering algorithms is to discern latent groups based on (dis)similarities among observed features, while that of classification algorithms is to evaluate how pre-existing groups are predictable from these features. It is known that questions of identity and group membership are among the most pressing across a variety of theoretical perspectives and discourse research contexts ([Van De Mieroop, 2015](#c6.xhtml_re_TNFUK-C006_CIT00017)). While many of these eschew reductionistic definitions of identities as static and clear-cut categories, clustering and classification approaches would at least present new and/or complementary methodological possibilities. This was amply demonstrated in Bamman et al.’s ([2014](#c6.xhtml_re_TNFUK-C006_CIT00001)) application of cluster analysis to investigate the relationship between gender, linguistic style, and social networks on Twitter. In the context of political discourse, one specific interesting application is to investigate election campaign speeches and test if candidates from the same political party end up clustered together – or conversely, whether the language of these speeches predicts party membership, amidst various contextual complexities that may impact language styles. Consider the following extracts from televised campaign speeches during the 2020 Singaporean general election (GE). In this unicameral electoral system, parties compete across geographically defined constituencies for the simple majority vote. The party that wins the most constituencies is then empowered to form the national government. Extracts 1 and 2 are by candidates from the PAP (People’s Action Party), which has won every election and formed the government ever since the nation’s independence. However, while Extract 1 is from a constituency where the PAP is incumbent and the clear favorite, Extract 2 is from a constituency where it is challenging WP (Worker’s Party), the incumbent opposition. Extract 3, on the other hand, is by candidates of WP who are incumbent in that constituency.

> Extract 1: PAP as incumbent
> 
> Right now, we are all concerned with COVID-19\. We understand your anxiety about your jobs and your families. Let me assure you, that once elected, the PAP team at East Coast and the PAP government will continue to work hard to see us through this crisis. At the national level, we have committed almost $100 billion to safeguard the lives and livelihoods of our people. We will do our best to keep you in jobs, help you find new ones, and support you to bounce back stronger. We will continue to strengthen our connectivity, so that our businesses and our people have opportunities on the global stage.

> Extract 2: PAP as challenger
> 
> Dear friends, since the 2011 GE, the PAP team continues to walk with you. We have listened to you, we know the issues, we know how you feel. Aljunied has not been left behind. I am Chua Eng Leong, candidate for election, for Aljunied. Victor, Shamsul and myself, contested the 2015 GE with you and for you. Even though we were not elected, we were not disheartened. We know your concerns about our ageing population, medical and estate improvements. Just look around you, you can see many new facilities that have been added within the last five years. Our infrastructure has improved, as we continue to engage the government on your behalf, and provide necessary ground feedback.

> Extract 3: WP as incumbent
> 
> We have worked hard to earn your trust sometimes under very difficult circumstances. For those who feel that we have not met your expectations, we seek your understanding and promise to do better. Now, more than ever, your vote is essential to chart the kind of political system Singapore should have. Make your vote count. Vote for The Workers’ Party. Voters of Aljunied GRC, the PAP keeps saying there’s no need to vote for the opposition as the NCMP scheme ensures your voice in Parliament. Don’t be swayed by this argument. Parliament is not just a talk shop where MPs make speeches. It exists to make laws which are voted on by MPs. The PAP will feel safe as long as their two-thirds majority is not threatened. But once the opposition gains more seats, they will be forced to consult you, and you will have a more responsive government.

In such predictable environments where certain parties tend to be constant favorites and others tend to be underdogs, we might expect clear linguistic/discursive boundaries that delineate them, and that which would be captured by clustering/classification techniques. This is evident as PAP tends to focus on their accomplishments and promises at both constituency and national levels *despite* being the challenger in Extract 2, whereas WP feels the need to emphasize the importance of opposition representation despite being the incumbent in Extract 3\. However, clustering/classification is still helpful to tease out and quantify the effects of contextual factors that might blur these boundaries across a large dataset of speeches. For example, there are some noteworthy differences between Extracts 1 and 2 where the PAP is incumbent and challenger respectively. Extract 1 exudes a confident and assertive tone that delivers a series of unmitigated promises (‘*We will*…’) and almost assumes victory (‘*Let me assure you*, *that once elected*…’). Extract 2 is decidedly less assertive and seeks to establish a more interpersonal connection with voters (‘…*continues to walk with you*’), in a similar vein to WP in Extract 3 (‘*we seek your understanding and promise to do better*’). The overlapping characteristics of these speeches can be more concretely represented with data analytic visualization and techniques, for example in terms of their relative spatial proximity as demonstrated in [Chapters 3](#c3.xhtml_c3) and [4](#c4.xhtml_c4). Similar ideas can be applied to questions in education discourse analysis. For example, the concept of linguistic (a)synchrony may be extended to classroom talk across lessons and investigated with cluster analysis, and linguistic/discursive differences between natural groupings like teacher-student, discipline, and levels of instruction ([Csomay, 2007](#c6.xhtml_re_TNFUK-C006_CIT00004)) may be investigated with classification techniques like *k*-NN. Such differences are usually tested with general linear models like t-tests, ANOVA, and linear regression. It is noticeable that researchers do not always address whether their data meet standard assumptions like linearity, constant variance, (multivariate) normality, and independence, so non-parametric approaches like *k*-means clustering and *k*-NN may be more appropriate in cases where these are not met.

As for the time series analysis of language and discourse data, ARIMA models likewise offer underexplored possibilities for media, political, and educational discourse research across a range of phenomena and time scales ([Tay, 2019](#c6.xhtml_re_TNFUK-C006_CIT00014)). Traditional print media like newspapers tend to be published daily and the language therein collectively analyzed across longer intervals like years and beyond ([Partington, 2010](#c6.xhtml_re_TNFUK-C006_CIT00010)). However, linguistic and discursive elements in contemporary social media may unfold across much shorter and underexplored time intervals in the order of seconds, especially in highly interactional contexts like live gaming streams ([Recktenwald, 2017](#c6.xhtml_re_TNFUK-C006_CIT00011)). The modelability and structural signatures underlying linguistic/discursive elements in such exchanges, against the backdrop of spontaneous real-time activity like live streams, opens up a whole new area of investigation that are aligned with the key assumptions of ARIMA time series models. Other forms of social media that tend to unfold across more ‘familiar’ time intervals, such as daily or weekly video uploads on YouTube, can also be analyzed in similar ways ([Tay, 2021b](#c6.xhtml_re_TNFUK-C006_CIT00016)). Likewise, many forms of political discourse are inherently time-sensitive, ranging from the above examples of daily electoral campaign speeches to regular communications in response to real-world events. [Tay (2021a)](#c6.xhtml_re_TNFUK-C006_CIT00015), for example, compared the language of daily press conferences by the World Health Organization and the Chinese Ministry of Foreign Affairs in response to the initial phases of COVID-19, interpreting the modelability of various series from an ideological perspective. Various types of annual speeches in different political settings are also ripe for time series analysis, with findings relatable to larger scale background observations of policy, governance, and so on ([Liu & Tay, 2023](#c6.xhtml_re_TNFUK-C006_CIT00008); [Zeng et al., 2020](#c6.xhtml_re_TNFUK-C006_CIT00019), [2021](#c6.xhtml_re_TNFUK-C006_CIT00018)). Educational discourse likewise assumes many time-sensitive forms like teacher talk and/or teacher-student interaction that could be modeled across multiple sessions, or even identified segments within a session. The COVID-19 pandemic, still impacting some parts of the world at the time of writing, forced many ill-prepared teachers and students to transit between face-to-face, online, and hybrid modes of teaching and learning ([Mishra et al., 2020](#c6.xhtml_re_TNFUK-C006_CIT00009)). This raises interesting questions not only about general differences in teacher talk, student talk, and/or teacher-student interaction between these modes, but also specific structural patterns across sessions that may underlie each scenario. The extent to which the implicit structural signatures may relate to explicit pedagogical strategies employed to cope with the pandemic may be of particular interest.

## Combining data analytic techniques in a project

This book presented each data analytic technique in a separate chapter for the sake of organization and clarity. This does not, however, mean that there is always a one-to-one match between a certain technique and a corresponding discourse analytic task. We should, in fact, think about how the techniques could be co-deployed in useful ways, especially in larger-scale projects with more comprehensive research objectives and datasets. This echoes the point made early in [Chapter 1](#c1.xhtml_c1) that data analytics is a “holistic and contextual process that spans across the trajectory from problem formulation to data collection, hypothesis testing, and interpretation”. Readers should nevertheless not confuse this with the related but different concept of *ensemble learning* mentioned in [Chapter 4](#c4.xhtml_c4), where alternative algorithms for the same technique are used to obtain aggregated performance measures.

As an example of combining techniques, imagine a project that is broadly similar to our demonstrations from [Chapters 3](#c3.xhtml_c3) to [5](#c5.xhtml_c5), which aims to exploit the linguistic properties of psychotherapy talk for various machine-learning tasks to answer theoretically and practically motivated questions. Instead of using individual session transcripts as analytical units, however, the project attempts a larger scale endeavor where each unit of analysis (or ‘row’ in the dataframe) comprises a complete series of transcripts representing one dyad. We might, for instance, be interested in how well dyadic properties measured over multiple sessions, or partially simulated by Monte Carlo methods in cases of missing data, predict therapy types. Returning briefly to the election campaign example above, this would be analogous to predicting political party membership based on aggregated properties of multiple speeches by the same person(s) within the same constituency. While we might rely on say the mean LIWC variable scores for each dyad as predictive features, the newly introduced time series component could be exploited by incorporating relevant information – for example, the standard deviation of scores, or even ARIMA parameters like AR and MA operators – as potential additional predictive features for our clustering and/or classification models. After all, since these features would have been found to characterize the data, they should contribute meaningfully to the modeling process and improve model performance. This step of feeding time series analysis outcomes into clustering/classification can be described as a basic form of *feature engineering* – the use of extra information within and beyond raw data, supported by domain knowledge, to create new features and improve the quality of machine-learning processes.

Another interesting approach to combine techniques is to think about how supervised and unsupervised learning – illustrated in this book by *k*-nearest neighbors and *k*-means clustering, respectively – can complement each other for the objectives at hand. We discussed a potential application in [Chapter 3](#c3.xhtml_c3) to validate unsupervised *k*-means clustering outcomes by treating the emergent group labels as ‘pre-existing’ and attempting to predict them from the data by supervised logistic regression. The general strategy of using clustering to prepare the data for further classification and regression analysis has, in fact, been seen in recent work across fields ranging from education to computer science ([Budisteanu & Mocanu, 2021](#c6.xhtml_re_TNFUK-C006_CIT00003); [El Aissaoui et al., 2019](#c6.xhtml_re_TNFUK-C006_CIT00005)). It could also be considered a form of feature engineering since we are exploring and extracting new features from raw data with the ultimate objective of creating better models to explain phenomena of interest.

## Final words: Invigorate, collaborate, and empower

At the beginning of this book, some fundamental characteristics of data analytics were highlighted in making a case for its application to discourse analysis: objectivity, scalability, data richness, novelty, flexibility, and interdisciplinarity. As we look back and reflect on how our basic case studies exemplify these characteristics in their own ways, we draw the curtain with three final statements that reiterate the theoretical, practical, and pedagogical value of data analytics for discourse analysts.

First, data analytic conceptualizations of discourse analytic questions can invigorate our theoretical perspectives and constructs, bridging traditional and novel ways of doing discourse analysis. The co-existence of methodological variants or alternatives has always been an important and valuable trait of discourse research. Besides bringing different theoretical backgrounds, assumptions, and analytical techniques to the table, methodological diversity also promotes general ideals like critical self-reflection and reflexibility among researchers. A data analytic point of departure in this regard would represent a genuine example of cross-fertilization between disciplines and epistemologies that are quite often wrongly assumed to be incompatible.

Second, developing our data analytic repertoire as discourse researchers opens up more collaborative pathways – be it for the purpose of knowledge dissemination, transfer, or enhancing competitiveness with inter-disciplinary teams in research funding. The latter point is most pertinent for discourse researchers who explicitly position their research as appliable, yet often encounter criticism when navigating strongly evidence-based contexts like health care and education. The ability to connect discourse-oriented constructs and claims with data analytic algorithms and solutions has, in my personal experience, been valuable not only in discussions with collaborators, but also in enhancing the relevance of discourse research amidst the growing emphasis on ‘quantifiable outcomes’.

Last but not least, a data analytics approach to discourse studies has the understated potential to empower our students (and ourselves!) through educational ‘by-products’ like quantitative literacy and programming skills that are in high demand in the digital economy. A growing number of tertiary institutions around the world have begun to offer options for humanities students to pursue qualifications in data analytics, ranging anywhere from elective courses to a minor or double major program. The opportunity to impart these skills through examples grounded in humanistic contexts is all the more valuable since it allows educators to convey the importance of balancing precision with nuance in understanding our linguistic and social worlds. It is hoped that this book has successfully outlined a general approach towards that end.

## References

1.  [Bamman, D.](#c6.xhtml_TNFUK-C006_CIT00001), Eisenstein, J., & Schnoebelen, T. (2014). Gender identity and lexical variation in social media. Journal of Sociolinguistics, *18*(2), 135–160.
2.  [Bruns, A.](#c6.xhtml_TNFUK-C006_CIT00002) (2019). After the ‘APIcalypse’: Social media platforms and their fight against critical scholarly research. Information, Communication and Society, *22*(11), 1544–1566.
3.  [Budisteanu, E.-A.](#c6.xhtml_TNFUK-C006_CIT00003), & Mocanu, I. G. (2021). Combining supervised and unsupervised learning algorithms for human activity recognition. Sensors, *21*(18), 6309.
4.  [Csomay, E.](#c6.xhtml_TNFUK-C006_CIT00004) (2007). A corpus-based look at linguistic variation in classroom interaction: Teacher talk versus student talk in American University classes. Journal of English for Academic Purposes, *6*(4), 336–355.
5.  [El Aissaoui, O.](#c6.xhtml_TNFUK-C006_CIT00005), El Alami El Madani, Y., Oughdir, L., & El Allioui, Y. (2019). Combining supervised and unsupervised machine learning algorithms to predict the learners’ learning styles. Procedia Computer Science, *148*, 87–96.
6.  [Figueroa, R. L.](#c6.xhtml_TNFUK-C006_CIT00006), Zeng-Treitler, Q., Kandula, S., & Ngo, L. H. (2012). Predicting sample size required for classification performance. BMC Medical Informatics and Decision Making, *12*(1), 8.
7.  [Kokol, P.](#c6.xhtml_TNFUK-C006_CIT00007), Kokol, M., & Zagoranski, S. (2022). Machine learning on small size samples: A synthetic knowledge synthesis. Science Progress, *105*(1), 00368504211029777\. [https://doi.org/10.1177/00368504211029777](https://doi.org/10.1177/00368504211029777)
8.  [Liu, Y.](#c6.xhtml_TNFUK-C006_CIT00008), & Tay, D. (2023). Modelability of WAR metaphors across time in cross-national COVID-19 news translation: An insight into ideology manipulation. Lingua, *286*, 103490\. [https://doi.org/10.1016/j.lingua.2023.103490](https://doi.org/10.1016/j.lingua.2023.103490)
9.  [Mishra, L.](#c6.xhtml_TNFUK-C006_CIT00009), Gupta, T., & Shree, A. (2020). Online teaching-learning in higher education during lockdown period of COVID-19 pandemic. International Journal of Educational Research Open, *1*, 100012\. [https://doi.org/10.1016/j.ijedro.2020.100012](https://doi.org/10.1016/j.ijedro.2020.100012)
10.  [Partington, A.](#c6.xhtml_TNFUK-C006_CIT00010) (2010). Modern Diachronic Corpus-Assisted Discourse Studies (MD-CADS) on UK newspapers: An overview of the project. Corpora, *5*(2), 83–108.
11.  [Recktenwald, D.](#c6.xhtml_TNFUK-C006_CIT00011) (2017). Toward a transcription and analysis of live streaming on Twitch. Journal of Pragmatics, *115*, 68–81\. [https://doi.org/10.1016/j.pragma.2017.01.013](https://doi.org/10.1016/j.pragma.2017.01.013)
12.  [Rymes, B.](#c6.xhtml_TNFUK-C006_CIT00012) (Ed.). (2016). Classroom discourse analysis: A tool for critical reflection (2nd ed.). Routledge.
13.  [Stieglitz, S.](#c6.xhtml_TNFUK-C006_CIT00013), & Dang-Xuan, L. (2013). Social media and political communication: A social media analytics framework. Social Network Analysis and Mining, *3*(4), 1277–1291.
14.  [Tay, D.](#c6.xhtml_TNFUK-C006_CIT00014) (2019). Time series analysis of discourse: Method and case studies. Routledge.
15.  [Tay, D.](#c6.xhtml_TNFUK-C006_CIT00015) (2021a). COVID-19 press conferences across time: World Health Organization vs. Chinese Ministry of Foreign Affairs. In R. Breeze, K. Kondo, A. Musolff, & S. Vilar-Lluch (Eds.), Pandemic and crisis discourse: Communicating COVID-19 (pp. 13–30). Bloomsbury.
16.  [Tay, D.](#c6.xhtml_TNFUK-C006_CIT00016) (2021b). Modelability across time as a signature of identity construction on YouTube. Journal of Pragmatics, *182*, 1–15.
17.  [Van De Mieroop, D.](#c6.xhtml_TNFUK-C006_CIT00017) (2015). Social identity theory and the discursive analysis of collective identities in narratives. In A. De Fina & A. Georgakopoulou (Eds.), The handbook of narrative analysis (pp. 408–428). John Wiley & Sons.
18.  [Zeng, H.](#c6.xhtml_TNFUK-C006_CIT00018), Burgers, C., & Ahrens, K. (2021). Framing metaphor use over time: ‘Free Economy’ metaphors in Hong Kong political discourse (1997–2017). Lingua, *252*, 102955. [https://doi.org/10.1016/j.lingua.2020.102955](https://doi.org/10.1016/j.lingua.2020.102955)
19.  [Zeng, H.](#c6.xhtml_TNFUK-C006_CIT00019), Tay, D., & Ahrens, K. (2020). A multifactorial analysis of metaphors in political discourse: Gendered influence in Hong Kong political speeches. Metaphor and the Social World, *10*(1), 141–168.

# Index

*   Page numbers in bold denote tables, those in italic denote figures.
*   accuracy [37](#c2.xhtml_p37), [40](#c2.xhtml_p40)–[42](#c2.xhtml_p42), [88](#c3.xhtml_p88)–[89](#c3.xhtml_p89), [115](#c4.xhtml_p115)–[116](#c4.xhtml_p116), [118](#c4.xhtml_p118)–[119](#c4.xhtml_p119), [121](#c4.xhtml_p121)–[122](#c4.xhtml_p122), [124](#c4.xhtml_p124)–[125](#c4.xhtml_p125), [166](#c6.xhtml_p166); average [116](#c4.xhtml_p116)–[117](#c4.xhtml_p117); averaged measure of [42](#c2.xhtml_p42); computing [116](#c4.xhtml_p116), [124](#c4.xhtml_p124); evaluating [42](#c2.xhtml_p42), [83](#c3.xhtml_p83); global [120](#c4.xhtml_p120)–[121](#c4.xhtml_p121); highest [115](#c4.xhtml_p115); measures [115](#c4.xhtml_p115)–[116](#c4.xhtml_p116), [118](#c4.xhtml_p118)–[119](#c4.xhtml_p119), [121](#c4.xhtml_p121)–[122](#c4.xhtml_p122), [124](#c4.xhtml_p124); overall [42](#c2.xhtml_p42), [89](#c3.xhtml_p89), [115](#c4.xhtml_p115)–[117](#c4.xhtml_p117), [124](#c4.xhtml_p124); percentage [88](#c3.xhtml_p88), [101](#c3.xhtml_p101); predictive [87](#c3.xhtml_p87)–[88](#c3.xhtml_p88), [108](#c4.xhtml_p108), [114](#c4.xhtml_p114), [121](#c4.xhtml_p121), [137](#c5.xhtml_p137), [146](#c5.xhtml_p146), [148](#c5.xhtml_p148)–[152](#c5.xhtml_p152), [154](#c5.xhtml_p154), [161](#c5.xhtml_p161), [166](#c6.xhtml_p166); relative [52](#c2.xhtml_p52); score [119](#c4.xhtml_p119); test [115](#c4.xhtml_p115)–[118](#c4.xhtml_p118), [124](#c4.xhtml_p124); train [115](#c4.xhtml_p115)–[117](#c4.xhtml_p117), [124](#c4.xhtml_p124); varying [56](#c2.xhtml_p56); verifying [41](#c2.xhtml_p41)
*   agglomerative hierarchical clustering (AHC) [68](#c3.xhtml_p68)–[71](#c3.xhtml_p71), [73](#c3.xhtml_p73), [98](#c3.xhtml_p98), [165](#c6.xhtml_p165)
*   Akaike Information Criterion (AIC) [140](#c5.xhtml_p140), [152](#c5.xhtml_p152), [160](#c5.xhtml_p160)
*   Althoff, T. [136](#c5.xhtml_p136)
*   American Psychological Association (APA) [11](#c1.xhtml_p11)
*   analytic: algorithms [173](#c6.xhtml_p173); applications [11](#c1.xhtml_p11); approach [29](#c2.xhtml_p29), [34](#c2.xhtml_p34), [90](#c3.xhtml_p90)–[91](#c3.xhtml_p91), [158](#c5.xhtml_p158); conceptualization [173](#c6.xhtml_p173); constructs [4](#c1.xhtml_p4)–[6](#c1.xhtml_p6), [166](#c6.xhtml_p166); context [73](#c3.xhtml_p73), [105](#c4.xhtml_p105), [158](#c5.xhtml_p158); decisions [2](#c5.xhtml_p152); dimensions [4](#c1.xhtml_p4), [166](#c6.xhtml_p166); example [66](#c3.xhtml_p66); features [126](#c5.xhtml_p126); import [141](#c5.xhtml_p141); interest [7](#c1.xhtml_p7); interpretation [141](#c5.xhtml_p141); literature [158](#c5.xhtml_p158); logic [128](#c5.xhtml_p128); modelling [73](#c3.xhtml_p73); models [167](#c6.xhtml_p167); outcomes [83](#c3.xhtml_p83), [166](#c6.xhtml_p166); perspectives [57](#c2.xhtml_p57); phase [98](#c3.xhtml_p98); point of departure [173](#c6.xhtml_p173); process [19](#c1.xhtml_p19); program [17](#c1.xhtml_p17); purposes [20](#c1.xhtml_p20), [141](#c5.xhtml_p141); questions [3](#c1.xhtml_p3), [173](#c6.xhtml_p173); repertoire [173](#c6.xhtml_p173); research [7](#c1.xhtml_p7), [166](#c6.xhtml_p166); scenarios [66](#c3.xhtml_p66); situations [154](#c5.xhtml_p154); solution [28](#c2.xhtml_p28)–[29](#c2.xhtml_p29), [31](#c2.xhtml_p31)–[33](#c2.xhtml_p33), [58](#c2.xhtml_p58); subtypes [4](#c1.xhtml_p4); tasks [117](#c4.xhtml_p117), [172](#c6.xhtml_p172); techniques [1](#c1.xhtml_p1)–[2](#c1.xhtml_p2), [5](#c1.xhtml_p5), [9](#c1.xhtml_p9), [20](#c1.xhtml_p20)–[22](#c1.xhtml_p22), [87](#c3.xhtml_p87), [89](#c3.xhtml_p89), [97](#c3.xhtml_p97), [138](#c5.xhtml_p138), [159](#c5.xhtml_p159), [165](#c6.xhtml_p165), [167](#c6.xhtml_p167)–[168](#c6.xhtml_p168), [171](#c6.xhtml_p171); theory [11](#c1.xhtml_p11); thinking [19](#c1.xhtml_p19), [50](#c2.xhtml_p50)–[52](#c2.xhtml_p52), [155](#c5.xhtml_p155); tools [3](#c1.xhtml_p3), [22](#c1.xhtml_p22), [166](#c6.xhtml_p166); value [33](#c2.xhtml_p33); visualization [170](#c6.xhtml_p170); wisdom [128](#c5.xhtml_p128); work [7](#c1.xhtml_p7)
*   analytical: language levels [6](#c1.xhtml_p6); methods [11](#c1.xhtml_p11); options [165](#c6.xhtml_p165), [167](#c6.xhtml_p167); processes [6](#c6.xhtml_p166), [166](#c6.xhtml_p166); purposes [10](#c1.xhtml_p10), [16](#c1.xhtml_p16), [71](#c3.xhtml_p71); scenarios [6](#c3.xhtml_p76); techniques [173](#c6.xhtml_p173); thinking [5](#c1.xhtml_p5)–[6](#c1.xhtml_p6), [17](#c1.xhtml_p17), [**18**](#c1.xhtml_p18), [40](#c2.xhtml_p40)–[41](#c2.xhtml_p41), [**44**](#c2.xhtml_p44), [48](#c2.xhtml_p48), [56](#c2.xhtml_p56)–[57](#c2.xhtml_p57), [63](#c2.xhtml_p63), [85](#c3.xhtml_p85), [93](#c3.xhtml_p93)–[94](#c3.xhtml_p94), [96](#c3.xhtml_p96), [138](#c5.xhtml_p138)–[139](#c5.xhtml_p139), [142](#c5.xhtml_p142), [149](#c5.xhtml_p149), [155](#c5.xhtml_p155)–[157](#c5.xhtml_p157), [159](#c5.xhtml_p159), [161](#c5.xhtml_p161)–[162](#c5.xhtml_p162); tone [157](#c5.xhtml_p157); units [172](#c6.xhtml_p172)
*   analyticity [5](#c1.xhtml_p5), [9](#c1.xhtml_p9)
*   ANOVA [38](#c2.xhtml_p38), [109](#c4.xhtml_p109), [170](#c6.xhtml_p170)
*   approach: additive [132](#c5.xhtml_p132); alternative [2](#c1.xhtml_p2); comparative [97](#c3.xhtml_p97); computational linguistic [8](#c1.xhtml_p8); critical [4](#c1.xhtml_p4); descriptive [4](#c1.xhtml_p4), [7](#c1.xhtml_p7); flexible [10](#c1.xhtml_p10); historical [4](#c1.xhtml_p4); logistic regression [118](#c4.xhtml_p118); looping [108](#c4.xhtml_p108); multiplicative [132](#c5.xhtml_p132); needs-based [168](#c6.xhtml_p168); non-parametric [170](#c6.xhtml_p170); numerical [29](#c2.xhtml_p29), [31](#c2.xhtml_p31); plausible [3](#c1.xhtml_p3); psychotherapy [55](#c2.xhtml_p55); splitting [114](#c4.xhtml_p114); synchrony [98](#c3.xhtml_p98); therapeutic [40](#c2.xhtml_p40), [97](#c3.xhtml_p97); therapy [8](#c1.xhtml_p8), [57](#c2.xhtml_p57), [76](#c3.xhtml_p76), [87](#c3.xhtml_p87), [97](#c3.xhtml_p97), [109](#c4.xhtml_p109); train-test [37](#c2.xhtml_p37), [41](#c2.xhtml_p41), [73](#c3.xhtml_p73), [83](#c3.xhtml_p83), [89](#c3.xhtml_p89), [145](#c5.xhtml_p145); univariate modeling [157](#c5.xhtml_p157); see also [analytic](#index.xhtml_see7)
*   association rules mining [167](#c6.xhtml_p167)
*   Augmented Dickey-Fuller (ADF) test [139](#c5.xhtml_p139)–[141](#c5.xhtml_p141), [160](#c5.xhtml_p160)
*   authenticity [9](#c1.xhtml_p9), [17](#c1.xhtml_p17)–[19](#c1.xhtml_p19), [40](#c2.xhtml_p40)–[41](#c2.xhtml_p41), [**44**](#c2.xhtml_p44), [48](#c2.xhtml_p48), [50](#c2.xhtml_p50), [52](#c2.xhtml_p52), [56](#c2.xhtml_p56), [63](#c2.xhtml_p63), [93](#c3.xhtml_p93)–[94](#c3.xhtml_p94), [96](#c3.xhtml_p96)
*   autocorrelation [127](#c5.xhtml_p127)–[135](#c5.xhtml_p135), [142](#c5.xhtml_p142), [**144**](#c5.xhtml_p144), [146](#c5.xhtml_p146), [152](#c5.xhtml_p152), [154](#c5.xhtml_p154), [156](#c5.xhtml_p156), [160](#c5.xhtml_p160)
*   autoregressive [135](#c5.xhtml_p135); Integrated Moving Average (ARIMA) [10](#c1.xhtml_p10)–[11](#c1.xhtml_p11), [127](#c5.xhtml_p127), [129](#c5.xhtml_p129), [131](#c5.xhtml_p131); model [6](#c1.xhtml_p6), [132](#c5.xhtml_p132), [135](#c5.xhtml_p135), [143](#c5.xhtml_p143)
*   average [40](#c2.xhtml_p40), [71](#c3.xhtml_p71), [116](#c4.xhtml_p116), [121](#c4.xhtml_p121)–[122](#c4.xhtml_p122), [134](#c5.xhtml_p134); accuracy [116](#c4.xhtml_p116)–[117](#c4.xhtml_p117); distance [72](#c3.xhtml_p72); macro [121](#c4.xhtml_p121); measure of accuracy [42](#c2.xhtml_p42); measure of recall [120](#c4.xhtml_p120); moving [135](#c5.xhtml_p135), [143](#c5.xhtml_p143); number of sessions [8](#c1.xhtml_p8); precision [121](#c4.xhtml_p121); silhouette score [72](#c3.xhtml_p72); theoretical [33](#c2.xhtml_p33); value [33](#c2.xhtml_p33); weighted [121](#c4.xhtml_p121)
*   Bamman, D. [168](#c6.xhtml_p168)
*   Bayesian Information Criterion (BIC) [152](#c5.xhtml_p152)
*   behavior [6](#c1.xhtml_p6), [10](#c1.xhtml_p10), [127](#c5.xhtml_p127); contrasting [131](#c5.xhtml_p131), [143](#c5.xhtml_p143); cooperative [73](#c3.xhtml_p73); human [3](#c1.xhtml_p3); linguistic [73](#c3.xhtml_p73), [137](#c5.xhtml_p137), [156](#c5.xhtml_p156); modifying [73](#c3.xhtml_p73); paralinguistic [98](#c3.xhtml_p98); pattern [144](#c5.xhtml_p144); relative [143](#c5.xhtml_p143); responses [73](#c3.xhtml_p73); seasonal [142](#c5.xhtml_p142)
*   bias-variance tradeoff [108](#c4.xhtml_p108), [115](#c4.xhtml_p115)–[117](#c4.xhtml_p117), [124](#c4.xhtml_p124)
*   Bokeh [167](#c6.xhtml_p167)
*   Box-Jenkins method [127](#c5.xhtml_p127)–[128](#c5.xhtml_p128), [132](#c5.xhtml_p132), [134](#c5.xhtml_p134), [136](#c5.xhtml_p136)–[138](#c5.xhtml_p138), [141](#c5.xhtml_p141), [157](#c5.xhtml_p157)
*   Breusch-Pagan test [140](#c5.xhtml_p140), [160](#c5.xhtml_p160)
*   central limit theorem [33](#c2.xhtml_p33)–[36](#c2.xhtml_p36), [48](#c2.xhtml_p48), [54](#c2.xhtml_p54)
*   classification [1](#c1.xhtml_p1), [66](#c3.xhtml_p66), [105](#c4.xhtml_p105), [107](#c4.xhtml_p107), [117](#c4.xhtml_p117), [126](#c5.xhtml_p126), [167](#c6.xhtml_p167)–[168](#c6.xhtml_p168), [170](#c6.xhtml_p170), [172](#c6.xhtml_p172); algorithm [10](#c1.xhtml_p10), [105](#c4.xhtml_p105), [168](#c6.xhtml_p168); approaches [168](#c6.xhtml_p168); automatic [2](#c1.xhtml_p2); hidden [83](#c3.xhtml_p83); models [121](#c4.xhtml_p121), [172](#c6.xhtml_p172); non-linguistic [105](#c4.xhtml_p105); report [120](#c4.xhtml_p120), [**121**](#c4.xhtml_p121), [122](#c4.xhtml_p122), [125](#c4.xhtml_p125); tasks [105](#c4.xhtml_p105)–[106](#c4.xhtml_p106); techniques [10](#c1.xhtml_p10), [105](#c4.xhtml_p105)–[106](#c4.xhtml_p106), [109](#c4.xhtml_p109), [170](#c6.xhtml_p170); text [17](#c1.xhtml_p17)
*   classifiers [106](#c4.xhtml_p106); linear [106](#c4.xhtml_p106); probabilistic [106](#c4.xhtml_p106)
*   clout [9](#c1.xhtml_p9), [17](#c1.xhtml_p17)–[19](#c1.xhtml_p19), [40](#c2.xhtml_p40)–[41](#c2.xhtml_p41), [44](#c2.xhtml_p44)–[45](#c2.xhtml_p45), [47](#c2.xhtml_p47)–[48](#c2.xhtml_p48), [50](#c2.xhtml_p50)–[52](#c2.xhtml_p52), [56](#c2.xhtml_p56), [61](#c2.xhtml_p61)–[63](#c2.xhtml_p63), [85](#c3.xhtml_p85), [93](#c3.xhtml_p93)–[94](#c3.xhtml_p94), [96](#c3.xhtml_p96)–[97](#c3.xhtml_p97)
*   cluster [67](#c3.xhtml_p67)–[73](#c3.xhtml_p73), [76](#c3.xhtml_p76), [79](#c3.xhtml_p79)–[80](#c3.xhtml_p80), [82](#c3.xhtml_p82)–[83](#c3.xhtml_p83), [85](#c3.xhtml_p85), [89](#c3.xhtml_p89), [101](#c3.xhtml_p101), [107](#c4.xhtml_p107), [113](#c4.xhtml_p113); allocations [83](#c3.xhtml_p83); analysis [9](#c1.xhtml_p9), [11](#c1.xhtml_p11), [66](#c3.xhtml_p66)–[68](#c3.xhtml_p68), [75](#c3.xhtml_p75), [83](#c3.xhtml_p83), [90](#c3.xhtml_p90)–[91](#c3.xhtml_p91), [94](#c3.xhtml_p94), [97](#c3.xhtml_p97), [105](#c4.xhtml_p105), [156](#c5.xhtml_p156), [159](#c5.xhtml_p159), [168](#c6.xhtml_p168), [170](#c6.xhtml_p170); application of [97](#c3.xhtml_p97); centres [81](#c3.xhtml_p81)–[82](#c3.xhtml_p82), [*86*](#c3.xhtml_p86); centroids [71](#c3.xhtml_p71), [73](#c3.xhtml_p73), [81](#c3.xhtml_p81)–[83](#c3.xhtml_p83), [85](#c3.xhtml_p85), [100](#c3.xhtml_p100)–[101](#c3.xhtml_p101); higher-level [67](#c3.xhtml_p67); label [81](#c3.xhtml_p81)–[83](#c3.xhtml_p83), [85](#c3.xhtml_p85), [87](#c3.xhtml_p87)–[89](#c3.xhtml_p89), [100](#c3.xhtml_p100), [107](#c4.xhtml_p107); membership [81](#c3.xhtml_p81)–[83](#c3.xhtml_p83), [92](#c3.xhtml_p92), [98](#c3.xhtml_p98)
*   clustering [1](#c1.xhtml_p1), [10](#c1.xhtml_p10), [67](#c3.xhtml_p67)–[68](#c3.xhtml_p68), [72](#c3.xhtml_p72), [76](#c3.xhtml_p76), [87](#c3.xhtml_p87), [98](#c3.xhtml_p98), [106](#c4.xhtml_p106), [126](#c5.xhtml_p126), [168](#c6.xhtml_p168), [170](#c6.xhtml_p170), [172](#c6.xhtml_p172); agglomerative hierarchical (AHC) [67](#c3.xhtml_p67)–[69](#c3.xhtml_p69), [98](#c3.xhtml_p98); algorithm [9](#c1.xhtml_p9), [67](#c3.xhtml_p67), [165](#c6.xhtml_p165), [168](#c6.xhtml_p168); dataset [89](#c3.xhtml_p89); hierarchical [67](#c3.xhtml_p67); k-means [71](#c3.xhtml_p71), [*72*](#c3.xhtml_p72), [73](#c3.xhtml_p73), [75](#c3.xhtml_p75)–[76](#c3.xhtml_p76), [79](#c3.xhtml_p79)–[81](#c3.xhtml_p81), [83](#c3.xhtml_p83), [*84*](#c3.xhtml_p84), [87](#c3.xhtml_p87)–[88](#c3.xhtml_p88), [90](#c3.xhtml_p90), [99](#c3.xhtml_p99), [105](#c4.xhtml_p105)–[109](#c4.xhtml_p109), [165](#c6.xhtml_p165), [170](#c6.xhtml_p170), [172](#c6.xhtml_p172); models [83](#c3.xhtml_p83), [89](#c3.xhtml_p89), [172](#c6.xhtml_p172); non-hierarchical [68](#c6.xhtml_p168); outcomes [68](#c3.xhtml_p68), [89](#c3.xhtml_p89), [105](#c4.xhtml_p105); purposes of [71](#c3.xhtml_p71); solution [67](#c3.xhtml_p67)–[68](#c3.xhtml_p68), [70](#c3.xhtml_p70)–[73](#c3.xhtml_p73), [75](#c3.xhtml_p75), [79](#c3.xhtml_p79), [81](#c3.xhtml_p81)–[83](#c3.xhtml_p83), [85](#c3.xhtml_p85), [87](#c3.xhtml_p87)–[89](#c3.xhtml_p89), [97](#c3.xhtml_p97), [101](#c3.xhtml_p101); tasks [167](#c6.xhtml_p167); techniques [170](#c6.xhtml_p170); transcripts [109](#c4.xhtml_p109); usefulness of [69](#c3.xhtml_p69)
*   cognitive-behavioral therapy (CBT) [76](#c3.xhtml_p76), [**77**](#c3.xhtml_p77)–[**78**](#c3.xhtml_p78), [80](#c3.xhtml_p80), [83](#c3.xhtml_p83), [87](#c3.xhtml_p87), [89](#c3.xhtml_p89)–[92](#c3.xhtml_p92), [97](#c3.xhtml_p97)–[98](#c3.xhtml_p98), [109](#c4.xhtml_p109), [**110**](#c4.xhtml_p110)–[**111**](#c4.xhtml_p111), [118](#c4.xhtml_p118)–[120](#c4.xhtml_p120), [**121**](#c4.xhtml_p121), [125](#c4.xhtml_p125), [138](#c5.xhtml_p138), [155](#c5.xhtml_p155)–[157](#c5.xhtml_p157)
*   Communication Accommodation Theory [74](#c3.xhtml_p74)
*   confusion matrix [88](#c3.xhtml_p88)–[89](#c3.xhtml_p89), [101](#c3.xhtml_p101), [118](#c4.xhtml_p118)–[119](#c4.xhtml_p119), [125](#c4.xhtml_p125)
*   cophenetic correlation coefficient [70](#c3.xhtml_p70)–[71](#c3.xhtml_p71), [99](#c3.xhtml_p99)
*   correlograms [131](#c5.xhtml_p131), [142](#c5.xhtml_p142), [**143**](#c5.xhtml_p143), [153](#c5.xhtml_p153)–[154](#c5.xhtml_p154)
*   cosine distance [16](#c1.xhtml_p16)
*   CountVectorizer [15](#c1.xhtml_p15)
*   covariance structure [43](#c2.xhtml_p43)
*   COVID-19 [5](#c1.xhtml_p5), [68](#c3.xhtml_p68)–[69](#c3.xhtml_p69), [**70**](#c3.xhtml_p70), [**72**](#c3.xhtml_p72), [99](#c3.xhtml_p99), [105](#c4.xhtml_p105), [107](#c4.xhtml_p107), [110](#c4.xhtml_p110), [126](#c5.xhtml_p126), [169](#c6.xhtml_p169), [171](#c6.xhtml_p171)
*   cycles [132](#c5.xhtml_p132), [134](#c5.xhtml_p134), [138](#c5.xhtml_p138), [158](#c5.xhtml_p158)
*   data: analytics [1](#c1.xhtml_p1)–[4](#c1.xhtml_p4), [6](#c1.xhtml_p6), [8](#c1.xhtml_p8)–[9](#c1.xhtml_p9), [11](#c1.xhtml_p11)–[13](#c1.xhtml_p13), [17](#c1.xhtml_p17), [20](#c1.xhtml_p20), [98](#c3.xhtml_p98), [120](#c4.xhtml_p120), [165](#c6.xhtml_p165)–[167](#c6.xhtml_p167), [172](#c6.xhtml_p172)–[173](#c6.xhtml_p173); -frame [22](#c1.xhtml_p22), [35](#c2.xhtml_p35), [45](#c2.xhtml_p45), [47](#c2.xhtml_p47), [50](#c2.xhtml_p50), [60](#c2.xhtml_p60)–[63](#c2.xhtml_p63), [80](#c3.xhtml_p80)–[82](#c3.xhtml_p82), [100](#c3.xhtml_p100), [114](#c4.xhtml_p114), [131](#c5.xhtml_p131)–[132](#c5.xhtml_p132), [138](#c5.xhtml_p138), [172](#c6.xhtml_p172); generating process [11](#c1.xhtml_p11), [28](#c2.xhtml_p28), [37](#c2.xhtml_p37), [41](#c2.xhtml_p41), [127](#c5.xhtml_p127), [131](#c5.xhtml_p131), [138](#c5.xhtml_p138); long [*21*](#c1.xhtml_p21), [21](#c1.xhtml_p21); narrow [21](#c1.xhtml_p21); richness [3](#c1.xhtml_p3), [173](#c6.xhtml_p173); visualization [2](#c1.xhtml_p2), [21](#c1.xhtml_p21), [110](#c4.xhtml_p110), [167](#c6.xhtml_p167); wide [21](#c1.xhtml_p21)
*   decision trees [106](#c4.xhtml_p106)
*   Demiray, Ç. K. [109](#c4.xhtml_p109)
*   differences [9](#c1.xhtml_p9), [50](#c2.xhtml_p50), [74](#c3.xhtml_p74), [87](#c3.xhtml_p87), [148](#c5.xhtml_p148), [170](#c6.xhtml_p170); detailed [21](#c1.xhtml_p21); discursive [170](#c6.xhtml_p170); first [140](#c5.xhtml_p140); general [171](#c6.xhtml_p171); large [2](#c1.xhtml_p2), [96](#c3.xhtml_p96); linguistic [165](#c6.xhtml_p165); major principled [106](#c4.xhtml_p106); noteworthy [170](#c6.xhtml_p170); observed [166](#c6.xhtml_p166); philosophical [91](#c3.xhtml_p91); significant [1](#c1.xhtml_p1), [13](#c1.xhtml_p13), [52](#c2.xhtml_p52), [57](#c2.xhtml_p57)
*   differencing [140](#c5.xhtml_p140)–[143](#c5.xhtml_p143), [145](#c5.xhtml_p145), [161](#c5.xhtml_p161)
*   discourse analysis [3](#c1.xhtml_p3)–[4](#c1.xhtml_p4), [7](#c1.xhtml_p7), [11](#c1.xhtml_p11), [97](#c3.xhtml_p97), [137](#c5.xhtml_p137), [158](#c5.xhtml_p158), [166](#c6.xhtml_p166), [168](#c6.xhtml_p168), [170](#c6.xhtml_p170), [173](#c6.xhtml_p173)
*   disorder: anxiety [76](#c3.xhtml_p76); depressive [8](#c1.xhtml_p8)
*   distortion [71](#c3.xhtml_p71)–[72](#c3.xhtml_p72), [79](#c3.xhtml_p79)
*   document-term matrix [9](#c1.xhtml_p9), [14](#c1.xhtml_p14)
*   dot product [16](#c1.xhtml_p16)
*   dynamic [133](#c5.xhtml_p133); emergent [11](#c1.xhtml_p11); general [96](#c3.xhtml_p96); interactional [159](#c5.xhtml_p159); reactionary [156](#c5.xhtml_p156)
*   Efron, B. [30](#c2.xhtml_p30)
*   elbow method [72](#c3.xhtml_p72), [79](#c3.xhtml_p79)–[81](#c3.xhtml_p81), [99](#c3.xhtml_p99), [108](#c4.xhtml_p108)
*   emotional tone [9](#c1.xhtml_p9), [17](#c1.xhtml_p17)–[19](#c1.xhtml_p19), [40](#c2.xhtml_p40)–[41](#c2.xhtml_p41), [**44**](#c2.xhtml_p44), [48](#c2.xhtml_p48), [50](#c2.xhtml_p50), [52](#c2.xhtml_p52), [56](#c2.xhtml_p56)–[57](#c2.xhtml_p57), [63](#c2.xhtml_p63), [93](#c3.xhtml_p93)–[94](#c3.xhtml_p94), [96](#c3.xhtml_p96)
*   ensemble [167](#c6.xhtml_p167); learning [105](#c4.xhtml_p105), [172](#c6.xhtml_p172)
*   enumerate [116](#c4.xhtml_p116), [124](#c4.xhtml_p124)
*   Erikson, E. [40](#c2.xhtml_p40)
*   Euclidean space [69](#c3.xhtml_p69), [71](#c3.xhtml_p71)–[72](#c3.xhtml_p72), [82](#c3.xhtml_p82), [106](#c4.xhtml_p106)
*   Evans, J. [2](#c1.xhtml_p2)
*   exploratory [11](#c1.xhtml_p11), [116](#c4.xhtml_p116)
*   false negatives [119](#c4.xhtml_p119)–[120](#c4.xhtml_p120)
*   feature: engineering [167](#c6.xhtml_p167), [172](#c6.xhtml_p172)–[173](#c6.xhtml_p173); extraction [167](#c6.xhtml_p167); selection [167](#c6.xhtml_p167)
*   Ferrara, K. W. [74](#c3.xhtml_p74)
*   flexibility [3](#c1.xhtml_p3), [54](#c2.xhtml_p54), [173](#c6.xhtml_p173)
*   folds [122](#c4.xhtml_p122), [146](#c5.xhtml_p146)
*   forecast [2](#c1.xhtml_p2), [6](#c1.xhtml_p6), [10](#c1.xhtml_p10)–[11](#c1.xhtml_p11), [127](#c5.xhtml_p127), [129](#c5.xhtml_p129), [132](#c5.xhtml_p132), [135](#c5.xhtml_p135)–[136](#c5.xhtml_p136), [148](#c5.xhtml_p148)–[149](#c5.xhtml_p149), [153](#c5.xhtml_p153), [159](#c5.xhtml_p159), [161](#c5.xhtml_p161)–[162](#c5.xhtml_p162)
*   forecasting [2](#c1.xhtml_p2), [8](#c1.xhtml_p8), [11](#c1.xhtml_p11), [89](#c3.xhtml_p89), [126](#c5.xhtml_p126)–[127](#c5.xhtml_p127), [129](#c5.xhtml_p129), [136](#c5.xhtml_p136)–[137](#c5.xhtml_p137), [146](#c5.xhtml_p146), [159](#c5.xhtml_p159), [165](#c6.xhtml_p165)
*   Freud, S. [40](#c2.xhtml_p40)
*   Fromm, E. [40](#c2.xhtml_p40)
*   function [4](#c1.xhtml_p4)–[5](#c1.xhtml_p5), [9](#c1.xhtml_p9), [17](#c1.xhtml_p17), [19](#c1.xhtml_p19), [29](#c2.xhtml_p29); grammatical [19](#c1.xhtml_p19); logarithmic [14](#c1.xhtml_p14)
*   groupby [50](#c2.xhtml_p50), [63](#c2.xhtml_p63), [85](#c3.xhtml_p85), [101](#c3.xhtml_p101)
*   hierarchical [5](#c1.xhtml_p5)–[6](#c1.xhtml_p6), [67](#c3.xhtml_p67)–[68](#c3.xhtml_p68), [155](#c5.xhtml_p155); agglomerative [68](#c6.xhtml_p168), [98](#c3.xhtml_p98); divisive [67](#c3.xhtml_p67); non- [67](#c3.xhtml_p67)–[68](#c3.xhtml_p68); thinking [17](#c1.xhtml_p17), [41](#c2.xhtml_p41); see also [clustering](#index.xhtml_see30)
*   homoscedastic [140](#c5.xhtml_p140), [160](#c5.xhtml_p160)
*   humanistic [**77**](#c3.xhtml_p77)–[**78**](#c3.xhtml_p78); dyads [91](#c3.xhtml_p91); phenomena [4](#c1.xhtml_p4); therapy [76](#c3.xhtml_p76), [87](#c3.xhtml_p87), [89](#c3.xhtml_p89)–[90](#c3.xhtml_p90)
*   Humby, C. [1](#c1.xhtml_p1)
*   Huston, J. [109](#c4.xhtml_p109)
*   hyperparameters [72](#c3.xhtml_p72)
*   independently and identically distributed [121](#c4.xhtml_p121)
*   inertia [71](#c3.xhtml_p71)–[72](#c3.xhtml_p72), [79](#c3.xhtml_p79)–[80](#c3.xhtml_p80), [99](#c3.xhtml_p99)–[100](#c3.xhtml_p100)
*   informative [14](#c1.xhtml_p14), [34](#c2.xhtml_p34)
*   integrated development environment (IDE) [20](#c1.xhtml_p20), [22](#c1.xhtml_p22)
*   Interactive Alignment Model [74](#c3.xhtml_p74)
*   interactivity [2](#c1.xhtml_p2)
*   interdisciplinarity [34](#c2.xhtml_p34), [173](#c6.xhtml_p173)
*   iterative action [123](#c4.xhtml_p123)
*   Jung, C. [40](#c2.xhtml_p40)
*   Keating, B. [127](#c5.xhtml_p127)
*   k-folds cross validation [121](#c4.xhtml_p121)–[122](#c4.xhtml_p122), [125](#c4.xhtml_p125), [146](#c5.xhtml_p146)
*   k-means clustering [9](#c1.xhtml_p9)–[10](#c1.xhtml_p10), [68](#c3.xhtml_p68), [71](#c3.xhtml_p71)–[73](#c3.xhtml_p73), [75](#c3.xhtml_p75)–[76](#c3.xhtml_p76), [79](#c3.xhtml_p79)–[81](#c3.xhtml_p81), [83](#c3.xhtml_p83), [*84*](#c3.xhtml_p84), [87](#c3.xhtml_p87)–[88](#c3.xhtml_p88), [90](#c3.xhtml_p90), [99](#c3.xhtml_p99), [105](#c4.xhtml_p105)–[109](#c4.xhtml_p109), [165](#c6.xhtml_p165), [170](#c6.xhtml_p170), [172](#c6.xhtml_p172)
*   k-nearest neighbors (k-NN) [10](#c1.xhtml_p10), [66](#c3.xhtml_p66), [106](#c4.xhtml_p106)–[107](#c4.xhtml_p107), [109](#c4.xhtml_p109), [113](#c4.xhtml_p113)–[114](#c4.xhtml_p114), [116](#c4.xhtml_p116)–[118](#c4.xhtml_p118), [121](#c4.xhtml_p121)–[122](#c4.xhtml_p122), [124](#c4.xhtml_p124), [165](#c6.xhtml_p165), [170](#c6.xhtml_p170), [172](#c6.xhtml_p172)
*   Koole, S. L. [73](#c3.xhtml_p73)
*   labels [48](#c2.xhtml_p48), [70](#c3.xhtml_p70), [81](#c3.xhtml_p81), [87](#c3.xhtml_p87)–[88](#c3.xhtml_p88), [100](#c3.xhtml_p100), [107](#c4.xhtml_p107), [116](#c4.xhtml_p116), [118](#c4.xhtml_p118), [149](#c5.xhtml_p149); cluster [82](#c3.xhtml_p82)–[83](#c3.xhtml_p83), [85](#c3.xhtml_p85), [87](#c3.xhtml_p87)–[89](#c3.xhtml_p89), [100](#c3.xhtml_p100)–[101](#c3.xhtml_p101), [107](#c4.xhtml_p107); descriptive [119](#c4.xhtml_p119); group [21](#c1.xhtml_p21), [66](#c3.xhtml_p66)–[67](#c3.xhtml_p67), [87](#c3.xhtml_p87), [105](#c4.xhtml_p105)–[106](#c4.xhtml_p106), [*113*](#c4.xhtml_p113), [114](#c4.xhtml_p114)–[115](#c4.xhtml_p115), [117](#c4.xhtml_p117), [172](#c6.xhtml_p172); list of [108](#c4.xhtml_p108); predicted [87](#c3.xhtml_p87)–[88](#c3.xhtml_p88), [106](#c4.xhtml_p106), [107](#c4.xhtml_p107), [115](#c4.xhtml_p115)–[116](#c4.xhtml_p116), [118](#c4.xhtml_p118)–[119](#c4.xhtml_p119), [125](#c4.xhtml_p125); pre-existing [83](#c3.xhtml_p83), [87](#c3.xhtml_p87), [98](#c3.xhtml_p98), [105](#c4.xhtml_p105), [110](#c4.xhtml_p110); tied [108](#c4.xhtml_p108)
*   Labov, W. [7](#c1.xhtml_p7)
*   lagged: autocorrelations [130](#c5.xhtml_p130); version [129](#c5.xhtml_p129)
*   law of large numbers [32](#c2.xhtml_p32)–[34](#c2.xhtml_p34), [36](#c2.xhtml_p36), [48](#c2.xhtml_p48), [54](#c2.xhtml_p54)
*   Linguistic Inquiry and Word Count (LIWC) [5](#c1.xhtml_p5), [9](#c1.xhtml_p9)–[11](#c1.xhtml_p11), [13](#c1.xhtml_p13), [17](#c1.xhtml_p17), [28](#c2.xhtml_p28), [37](#c2.xhtml_p37), [39](#c2.xhtml_p39)–[43](#c2.xhtml_p43), [49](#c2.xhtml_p49)–[50](#c2.xhtml_p50), [55](#c2.xhtml_p55)–[56](#c2.xhtml_p56), [75](#c3.xhtml_p75)–[76](#c3.xhtml_p76), [79](#c3.xhtml_p79), [82](#c3.xhtml_p82), [85](#c3.xhtml_p85), [87](#c3.xhtml_p87), [91](#c3.xhtml_p91)–[92](#c3.xhtml_p92), [94](#c3.xhtml_p94), [97](#c3.xhtml_p97), [109](#c4.xhtml_p109), [113](#c4.xhtml_p113), [114](#c4.xhtml_p114), [118](#c4.xhtml_p118), [120](#c4.xhtml_p120), [126](#c5.xhtml_p126)–[127](#c5.xhtml_p127), [134](#c5.xhtml_p134), [138](#c5.xhtml_p138), [157](#c5.xhtml_p157), [166](#c6.xhtml_p166), [172](#c6.xhtml_p172)
*   linguistics: context [2](#c1.xhtml_p2); corpus [13](#c1.xhtml_p13); research [3](#c1.xhtml_p3)
*   Linguistic Style Matching [75](#c3.xhtml_p75)
*   Local Linguistic Alignment [75](#c3.xhtml_p75)
*   logistic regression [66](#c3.xhtml_p66), [87](#c3.xhtml_p87)–[89](#c3.xhtml_p89), [105](#c4.xhtml_p105)–[106](#c4.xhtml_p106), [114](#c4.xhtml_p114), [118](#c4.xhtml_p118), [172](#c6.xhtml_p172)
*   machine learning [3](#c1.xhtml_p3), [19](#c1.xhtml_p19), [37](#c2.xhtml_p37), [41](#c2.xhtml_p41), [66](#c3.xhtml_p66)–[68](#c3.xhtml_p68), [72](#c3.xhtml_p72), [87](#c3.xhtml_p87), [98](#c3.xhtml_p98), [105](#c4.xhtml_p105), [108](#c4.xhtml_p108), [165](#c6.xhtml_p165), [168](#c6.xhtml_p168), [172](#c6.xhtml_p172)
*   Markov chain models [89](#c3.xhtml_p89), [127](#c5.xhtml_p127)
*   matplotlib [21](#c1.xhtml_p21), [28](#c2.xhtml_p28), [58](#c2.xhtml_p58), [69](#c3.xhtml_p69), [98](#c3.xhtml_p98), [110](#c4.xhtml_p110), [123](#c4.xhtml_p123), [167](#c6.xhtml_p167)
*   mean absolute error (MAE) [150](#c5.xhtml_p150)
*   mean absolute percentage error (MAPE) [151](#c5.xhtml_p151)–[152](#c5.xhtml_p152), [162](#c5.xhtml_p162)
*   mean-centering [69](#c3.xhtml_p69), [110](#c4.xhtml_p110)
*   mean squared error (MSE) [151](#c5.xhtml_p151)–[152](#c5.xhtml_p152)
*   Mergenthaler, E. [136](#c5.xhtml_p136)
*   model: assumptions [2](#c1.xhtml_p2); -building process [37](#c2.xhtml_p37); classification [121](#c4.xhtml_p121), [172](#c6.xhtml_p172); clustering [83](#c3.xhtml_p83), [88](#c3.xhtml_p88)–[89](#c3.xhtml_p89), [100](#c3.xhtml_p100); complex [108](#c4.xhtml_p108), [115](#c4.xhtml_p115), [152](#c5.xhtml_p152); first-order autoregressive [6](#c1.xhtml_p6); fit [11](#c1.xhtml_p11)–[12](#c1.xhtml_p12), [80](#c3.xhtml_p80)–[81](#c3.xhtml_p81), [99](#c3.xhtml_p99)–[100](#c3.xhtml_p100), [114](#c4.xhtml_p114)–[115](#c4.xhtml_p115), [118](#c4.xhtml_p118), [122](#c4.xhtml_p122), [124](#c4.xhtml_p124), [128](#c5.xhtml_p128)–[129](#c5.xhtml_p129), [135](#c5.xhtml_p135)–[137](#c5.xhtml_p137), [145](#c5.xhtml_p145)–[149](#c5.xhtml_p149), [152](#c5.xhtml_p152), [154](#c5.xhtml_p154), [161](#c5.xhtml_p161); language [13](#c1.xhtml_p13), [120](#c4.xhtml_p120), [166](#c6.xhtml_p166); linear [101](#c3.xhtml_p101), [129](#c5.xhtml_p129), [134](#c5.xhtml_p134), [170](#c6.xhtml_p170); logistic regression [87](#c3.xhtml_p87)–[88](#c3.xhtml_p88); machine [66](#c3.xhtml_p66); multilevel [110](#c4.xhtml_p110); multiplicative [132](#c5.xhtml_p132); parameters [146](#c5.xhtml_p146), [148](#c5.xhtml_p148), [154](#c5.xhtml_p154); precision [146](#c5.xhtml_p146); predictive [114](#c4.xhtml_p114), [148](#c5.xhtml_p148); regression [127](#c5.xhtml_p127)–[128](#c5.xhtml_p128), [130](#c5.xhtml_p130), [134](#c5.xhtml_p134), [145](#c5.xhtml_p145); relationships [105](#c4.xhtml_p105); results [73](#c3.xhtml_p73); selection [43](#c2.xhtml_p43), [60](#c2.xhtml_p60), [**144**](#c5.xhtml_p144); simplified [108](#c4.xhtml_p108); statistical [2](#c1.xhtml_p2), [11](#c1.xhtml_p11), [127](#c5.xhtml_p127); summary [152](#c5.xhtml_p152); theoretical [90](#c3.xhtml_p90); therapy [7](#c1.xhtml_p7); time series [134](#c5.xhtml_p134), [156](#c5.xhtml_p156), [158](#c5.xhtml_p158)–[159](#c5.xhtml_p159), [171](#c6.xhtml_p171); validation [11](#c1.xhtml_p11)–[12](#c1.xhtml_p12), [37](#c2.xhtml_p37), [40](#c2.xhtml_p40), [52](#c2.xhtml_p52), [73](#c3.xhtml_p73), [75](#c3.xhtml_p75), [79](#c3.xhtml_p79), [83](#c3.xhtml_p83), [89](#c3.xhtml_p89), [114](#c4.xhtml_p114), [118](#c4.xhtml_p118), [120](#c4.xhtml_p120)–[121](#c4.xhtml_p121), [124](#c4.xhtml_p124), [145](#c5.xhtml_p145)
*   Monte Carlo simulations (MCS) [8](#c1.xhtml_p8), [10](#c1.xhtml_p10), [27](#c2.xhtml_p27)–[29](#c2.xhtml_p29), [32](#c2.xhtml_p32)–[34](#c2.xhtml_p34), [36](#c2.xhtml_p36)–[37](#c2.xhtml_p37), [39](#c2.xhtml_p39)–[42](#c2.xhtml_p42), [46](#c2.xhtml_p46), [48](#c2.xhtml_p48), [50](#c2.xhtml_p50), [52](#c2.xhtml_p52)–[57](#c2.xhtml_p57), [60](#c2.xhtml_p60), [114](#c4.xhtml_p114), [120](#c4.xhtml_p120), [146](#c5.xhtml_p146), [165](#c6.xhtml_p165), [168](#c6.xhtml_p168)
*   multivariate normal sampling [43](#c2.xhtml_p43)
*   naïve bayes [106](#c4.xhtml_p106)
*   natural language processing (NLP) [13](#c1.xhtml_p13), [15](#c1.xhtml_p15)
*   Nikkie Tutorials [5](#c1.xhtml_p5)
*   normalization [68](#c3.xhtml_p68)
*   numerical: approaches [29](#c2.xhtml_p29); range [116](#c4.xhtml_p116); representation [13](#c1.xhtml_p13); simulation [31](#c2.xhtml_p31)–[33](#c2.xhtml_p33); solution [28](#c2.xhtml_p28), [31](#c2.xhtml_p31), [33](#c2.xhtml_p33), [58](#c2.xhtml_p58); time series [127](#c5.xhtml_p127); vectors [13](#c1.xhtml_p13)
*   objectivity [3](#c1.xhtml_p3), [173](#c6.xhtml_p173)
*   optimal: allocation [71](#c3.xhtml_p71); balance [108](#c4.xhtml_p108); courses of action [3](#c1.xhtml_p3); number of clusters [71](#c3.xhtml_p71)–[73](#c3.xhtml_p73), [79](#c3.xhtml_p79)–[81](#c3.xhtml_p81), [99](#c3.xhtml_p99)–[100](#c3.xhtml_p100), [108](#c4.xhtml_p108); outcome [68](#c3.xhtml_p68); parameters [117](#c4.xhtml_p117); value [68](#c3.xhtml_p68), [72](#c3.xhtml_p72), [108](#c4.xhtml_p108), [114](#c4.xhtml_p114), [117](#c4.xhtml_p117), [124](#c4.xhtml_p124)
*   optimization procedure [67](#c3.xhtml_p67), [106](#c4.xhtml_p106)
*   out-of-sample [12](#c1.xhtml_p12)
*   overfit [108](#c4.xhtml_p108)
*   overfitting [117](#c4.xhtml_p117), [151](#c5.xhtml_p151), [167](#c6.xhtml_p167)
*   overfitting/underfitting [167](#c6.xhtml_p167)
*   paralinguistic [98](#c3.xhtml_p98)
*   Pittenger, R. E. [7](#c1.xhtml_p7)
*   Plotly [167](#c6.xhtml_p167)
*   precision [46](#c2.xhtml_p46), [119](#c4.xhtml_p119)–[122](#c4.xhtml_p122), [146](#c5.xhtml_p146), [156](#c5.xhtml_p156)–[157](#c5.xhtml_p157), [166](#c6.xhtml_p166), [174](#c6.xhtml_p174)
*   predict [4](#c1.xhtml_p4), [6](#c1.xhtml_p6), [10](#c1.xhtml_p10), [66](#c3.xhtml_p66), [81](#c3.xhtml_p81), [83](#c3.xhtml_p83), [87](#c3.xhtml_p87)–[89](#c3.xhtml_p89), [105](#c4.xhtml_p105)–[107](#c4.xhtml_p107), [118](#c4.xhtml_p118), [125](#c4.xhtml_p125), [127](#c5.xhtml_p127)–[128](#c5.xhtml_p128), [137](#c5.xhtml_p137), [146](#c5.xhtml_p146), [148](#c5.xhtml_p148)–[149](#c5.xhtml_p149), [151](#c5.xhtml_p151), [161](#c5.xhtml_p161)–[162](#c5.xhtml_p162), [172](#c6.xhtml_p172)
*   predictinfo [148](#c5.xhtml_p148)–[149](#c5.xhtml_p149), [161](#c5.xhtml_p161)–[162](#c5.xhtml_p162)
*   prediction [8](#c1.xhtml_p8), [129](#c5.xhtml_p129); error [89](#c3.xhtml_p89), [129](#c5.xhtml_p129), [134](#c5.xhtml_p134); intervals [149](#c5.xhtml_p149); outcomes [41](#c2.xhtml_p41)–[42](#c2.xhtml_p42)
*   principal components analysis (PCA) [15](#c1.xhtml_p15), [72](#c3.xhtml_p72), [82](#c3.xhtml_p82), [100](#c3.xhtml_p100), [113](#c4.xhtml_p113), [123](#c4.xhtml_p123)
*   Python code [12](#c1.xhtml_p12), [20](#c1.xhtml_p20), [28](#c2.xhtml_p28), [58](#c2.xhtml_p58), [73](#c3.xhtml_p73), [98](#c3.xhtml_p98), [123](#c4.xhtml_p123), [159](#c5.xhtml_p159), [165](#c6.xhtml_p165)
*   Qiu, H. [109](#c4.xhtml_p109)
*   quantification [13](#c1.xhtml_p13), [75](#c3.xhtml_p75), [98](#c3.xhtml_p98); of language [13](#c1.xhtml_p13), [17](#c1.xhtml_p17); scheme [13](#c1.xhtml_p13), [19](#c1.xhtml_p19), [39](#c2.xhtml_p39), [54](#c2.xhtml_p54)–[55](#c2.xhtml_p55), [76](#c3.xhtml_p76), [94](#c3.xhtml_p94), [97](#c3.xhtml_p97), [166](#c6.xhtml_p166)–[168](#c6.xhtml_p168)
*   random: completely at [38](#c2.xhtml_p38)–[39](#c2.xhtml_p39), [52](#c2.xhtml_p52), [57](#c2.xhtml_p57), [168](#c6.xhtml_p168); not at [38](#c2.xhtml_p38)–[39](#c2.xhtml_p39), [168](#c6.xhtml_p168); numbers [29](#c2.xhtml_p29)–[30](#c2.xhtml_p30), [34](#c2.xhtml_p34), [46](#c2.xhtml_p46), [62](#c2.xhtml_p62), [115](#c4.xhtml_p115), [126](#c5.xhtml_p126); operations [28](#c2.xhtml_p28); outcomes [30](#c2.xhtml_p30); samples [35](#c2.xhtml_p35)–[37](#c2.xhtml_p37); values [37](#c2.xhtml_p37), [43](#c2.xhtml_p43), [45](#c2.xhtml_p45), [61](#c2.xhtml_p61), [126](#c5.xhtml_p126), [159](#c5.xhtml_p159); variables [3](#c1.xhtml_p3), [33](#c2.xhtml_p33), [45](#c2.xhtml_p45)–[46](#c2.xhtml_p46), [61](#c2.xhtml_p61), [126](#c5.xhtml_p126)
*   range [22](#c1.xhtml_p22), [28](#c2.xhtml_p28)–[29](#c2.xhtml_p29), [31](#c2.xhtml_p31), [33](#c2.xhtml_p33)–[35](#c2.xhtml_p35), [45](#c2.xhtml_p45)–[46](#c2.xhtml_p46), [48](#c2.xhtml_p48), [58](#c2.xhtml_p58)–[62](#c2.xhtml_p62), [66](#c3.xhtml_p66), [79](#c3.xhtml_p79), [83](#c3.xhtml_p83), [99](#c3.xhtml_p99)–[100](#c3.xhtml_p100), [115](#c4.xhtml_p115)–[116](#c4.xhtml_p116), [128](#c5.xhtml_p128), [132](#c5.xhtml_p132), [137](#c5.xhtml_p137), [140](#c5.xhtml_p140), [160](#c5.xhtml_p160), [165](#c6.xhtml_p165)–[166](#c6.xhtml_p166), [168](#c6.xhtml_p168), [171](#c6.xhtml_p171)
*   realization [138](#c5.xhtml_p138)
*   regression [1](#c1.xhtml_p1)–[2](#c1.xhtml_p2), [11](#c1.xhtml_p11), [66](#c3.xhtml_p66), [87](#c3.xhtml_p87)–[89](#c3.xhtml_p89), [105](#c4.xhtml_p105)–[107](#c4.xhtml_p107), [114](#c4.xhtml_p114), [118](#c4.xhtml_p118), [127](#c5.xhtml_p127)–[130](#c5.xhtml_p130), [134](#c5.xhtml_p134), [144](#c5.xhtml_p144)–[145](#c5.xhtml_p145), [152](#c5.xhtml_p152), [167](#c6.xhtml_p167), [170](#c6.xhtml_p170), [172](#c6.xhtml_p172)–[173](#c6.xhtml_p173)
*   regularization [167](#c6.xhtml_p167)
*   Reisigl, M. [4](#c1.xhtml_p4)–[5](#c1.xhtml_p5)
*   relativized [85](#c3.xhtml_p85)
*   residuals [128](#c5.xhtml_p128)–[129](#c5.xhtml_p129), [132](#c5.xhtml_p132), [134](#c5.xhtml_p134), [143](#c5.xhtml_p143), [152](#c5.xhtml_p152)–[154](#c5.xhtml_p154), [157](#c5.xhtml_p157), [162](#c5.xhtml_p162)–[163](#c5.xhtml_p163)
*   root mean squared error (RMSE) [151](#c5.xhtml_p151)
*   sample: analyses [97](#c3.xhtml_p97), [157](#c5.xhtml_p157); autocorrelation [131](#c5.xhtml_p131); data [1](#c1.xhtml_p1), [108](#c4.xhtml_p108), [168](#c6.xhtml_p168); dataset [68](#c3.xhtml_p68); dyad [90](#c3.xhtml_p90)–[91](#c3.xhtml_p91); findings [98](#c3.xhtml_p98); independent [50](#c2.xhtml_p50); instantiation [131](#c5.xhtml_p131); means [35](#c2.xhtml_p35)–[36](#c2.xhtml_p36), [155](#c5.xhtml_p155); random [35](#c2.xhtml_p35)–[37](#c2.xhtml_p37), [48](#c2.xhtml_p48); series [138](#c5.xhtml_p138); sizes [38](#c2.xhtml_p38), [54](#c2.xhtml_p54), [121](#c4.xhtml_p121), [131](#c5.xhtml_p131), [138](#c5.xhtml_p138), [168](#c6.xhtml_p168)
*   sampling frequencies [127](#c5.xhtml_p127)
*   Sarkar, D. [15](#c1.xhtml_p15)
*   SARS epidemic [126](#c5.xhtml_p126)
*   scalability [3](#c1.xhtml_p3), [173](#c6.xhtml_p173)
*   scale-dependent measures [151](#c5.xhtml_p151)
*   scale-independent measures [151](#c5.xhtml_p151)
*   Scheflen, A. E. [7](#c1.xhtml_p7)
*   scikit-learn [15](#c1.xhtml_p15), [21](#c1.xhtml_p21), [43](#c2.xhtml_p43), [68](#c3.xhtml_p68), [79](#c3.xhtml_p79), [82](#c3.xhtml_p82), [87](#c3.xhtml_p87), [107](#c4.xhtml_p107), [110](#c4.xhtml_p110), [120](#c4.xhtml_p120), [122](#c4.xhtml_p122), [146](#c5.xhtml_p146)
*   SciPy [28](#c2.xhtml_p28), [58](#c2.xhtml_p58), [68](#c3.xhtml_p68)–[69](#c3.xhtml_p69), [79](#c3.xhtml_p79), [98](#c3.xhtml_p98)
*   seaborn [21](#c1.xhtml_p21), [28](#c2.xhtml_p28), [58](#c2.xhtml_p58), [110](#c4.xhtml_p110), [123](#c4.xhtml_p123), [167](#c6.xhtml_p167)
*   seasonal: ARIMA models (SARIMA) [145](#c5.xhtml_p145); behavior [142](#c5.xhtml_p142); decomposition [132](#c5.xhtml_p132), [160](#c5.xhtml_p160); multiples [142](#c5.xhtml_p142); phenomena [145](#c5.xhtml_p145); rises and falls [134](#c5.xhtml_p134)
*   seasons [132](#c5.xhtml_p132), [134](#c5.xhtml_p134), [138](#c5.xhtml_p138)
*   September 11 attacks [18](#c1.xhtml_p18)
*   silhouette analysis [72](#c3.xhtml_p72)
*   simulating [28](#c2.xhtml_p28), [34](#c2.xhtml_p34), [37](#c2.xhtml_p37), [40](#c2.xhtml_p40), [56](#c2.xhtml_p56)
*   sklearn metrics [151](#c5.xhtml_p151)–[152](#c5.xhtml_p152), [162](#c5.xhtml_p162)
*   Spong, S. [7](#c1.xhtml_p7)
*   standardize [68](#c3.xhtml_p68), [79](#c3.xhtml_p79), [82](#c3.xhtml_p82), [85](#c3.xhtml_p85), [107](#c4.xhtml_p107), [110](#c4.xhtml_p110), [114](#c4.xhtml_p114)
*   stationarity [138](#c5.xhtml_p138), [140](#c5.xhtml_p140), [143](#c5.xhtml_p143), [160](#c5.xhtml_p160)
*   statistics [1](#c1.xhtml_p1)–[2](#c1.xhtml_p2), [21](#c1.xhtml_p21), [47](#c2.xhtml_p47), [50](#c2.xhtml_p50), [67](#c3.xhtml_p67)–[68](#c3.xhtml_p68), [105](#c4.xhtml_p105), [138](#c5.xhtml_p138)–[139](#c5.xhtml_p139), [147](#c5.xhtml_p147), [154](#c5.xhtml_p154)
*   statsmodels [21](#c1.xhtml_p21), [131](#c5.xhtml_p131)–[132](#c5.xhtml_p132), [140](#c5.xhtml_p140), [146](#c5.xhtml_p146), [160](#c5.xhtml_p160)–[161](#c5.xhtml_p161)
*   stratify [114](#c4.xhtml_p114), [120](#c4.xhtml_p120), [123](#c4.xhtml_p123)
*   structural signatures [134](#c5.xhtml_p134), [*135*](#c5.xhtml_p135), [136](#c5.xhtml_p136), [138](#c5.xhtml_p138), [143](#c5.xhtml_p143), [145](#c5.xhtml_p145), [155](#c5.xhtml_p155)–[156](#c5.xhtml_p156), [171](#c6.xhtml_p171)
*   supervised [66](#c3.xhtml_p66), [87](#c3.xhtml_p87), [98](#c3.xhtml_p98), [105](#c4.xhtml_p105), [114](#c4.xhtml_p114), [165](#c6.xhtml_p165), [168](#c6.xhtml_p168), [172](#c6.xhtml_p172)
*   support [1](#c1.xhtml_p1), [3](#c1.xhtml_p3), [5](#c1.xhtml_p5), [10](#c1.xhtml_p10), [20](#c1.xhtml_p20), [32](#c2.xhtml_p32)–[33](#c2.xhtml_p33), [75](#c3.xhtml_p75), [87](#c3.xhtml_p87), [91](#c3.xhtml_p91), [106](#c4.xhtml_p106), [120](#c4.xhtml_p120)–[121](#c4.xhtml_p121), [127](#c5.xhtml_p127), [136](#c5.xhtml_p136), [150](#c5.xhtml_p150), [167](#c6.xhtml_p167), [169](#c6.xhtml_p169), [172](#c6.xhtml_p172)
*   survival analysis [167](#c6.xhtml_p167)
*   systematic [39](#c2.xhtml_p39)–[40](#c2.xhtml_p40), [57](#c2.xhtml_p57), [97](#c3.xhtml_p97), [129](#c5.xhtml_p129), [132](#c5.xhtml_p132), [134](#c5.xhtml_p134), [166](#c6.xhtml_p166)
*   Tay, D. [75](#c3.xhtml_p75), [136](#c5.xhtml_p136), [171](#c6.xhtml_p171)
*   term frequency-inverse document frequency (tf-idf) [14](#c1.xhtml_p14)–[15](#c1.xhtml_p15), [**16**](#c1.xhtml_p16), [17](#c1.xhtml_p17)
*   texthero [15](#c1.xhtml_p15)
*   TfidfVectorizer [15](#c1.xhtml_p15)
*   theory-neutral [11](#c1.xhtml_p11)
*   train [42](#c2.xhtml_p42)–[43](#c2.xhtml_p43), [45](#c2.xhtml_p45), [60](#c2.xhtml_p60), [114](#c4.xhtml_p114), [116](#c4.xhtml_p116)–[118](#c4.xhtml_p118), [120](#c4.xhtml_p120), [123](#c4.xhtml_p123)–[124](#c4.xhtml_p124), [146](#c5.xhtml_p146), [149](#c5.xhtml_p149), [152](#c5.xhtml_p152), [161](#c5.xhtml_p161)–[162](#c5.xhtml_p162), [167](#c6.xhtml_p167); accuracy [115](#c4.xhtml_p115)–[116](#c4.xhtml_p116), [124](#c4.xhtml_p124); split [43](#c2.xhtml_p43); -test [37](#c2.xhtml_p37), [41](#c2.xhtml_p41), [43](#c2.xhtml_p43), [60](#c2.xhtml_p60), [83](#c3.xhtml_p83), [88](#c3.xhtml_p88)–[89](#c3.xhtml_p89), [114](#c4.xhtml_p114), [121](#c4.xhtml_p121), [145](#c5.xhtml_p145), [162](#c5.xhtml_p162)
*   trends [10](#c1.xhtml_p10), [132](#c5.xhtml_p132), [134](#c5.xhtml_p134), [138](#c5.xhtml_p138)
*   true positives [119](#c4.xhtml_p119)–[120](#c4.xhtml_p120)
*   UCREL Semantic Analysis System [17](#c1.xhtml_p17)
*   underfit [108](#c4.xhtml_p108)
*   underfitting [129](#c5.xhtml_p129), [167](#c6.xhtml_p167)
*   unsupervised [67](#c3.xhtml_p67), [83](#c3.xhtml_p83), [87](#c3.xhtml_p87), [105](#c4.xhtml_p105), [165](#c6.xhtml_p165), [172](#c6.xhtml_p172)
*   validation [42](#c2.xhtml_p42)–[43](#c2.xhtml_p43), [**44**](#c2.xhtml_p44), [48](#c2.xhtml_p48), [50](#c2.xhtml_p50)–[52](#c2.xhtml_p52), [56](#c2.xhtml_p56)–[57](#c2.xhtml_p57), [60](#c2.xhtml_p60), [63](#c2.xhtml_p63), [73](#c3.xhtml_p73), [89](#c3.xhtml_p89), [101](#c3.xhtml_p101), [105](#c4.xhtml_p105), [121](#c4.xhtml_p121)–[122](#c4.xhtml_p122); cross- [122](#c4.xhtml_p122); data [41](#c2.xhtml_p41)–[42](#c2.xhtml_p42), [48](#c2.xhtml_p48), [50](#c2.xhtml_p50), [52](#c2.xhtml_p52)–[53](#c2.xhtml_p53); model [11](#c1.xhtml_p11)–[12](#c1.xhtml_p12), [37](#c2.xhtml_p37), [40](#c2.xhtml_p40), [75](#c3.xhtml_p75), [79](#c3.xhtml_p79), [83](#c3.xhtml_p83), [89](#c3.xhtml_p89), [114](#c4.xhtml_p114), [118](#c4.xhtml_p118), [120](#c4.xhtml_p120), [124](#c4.xhtml_p124), [145](#c5.xhtml_p145); procedures [12](#c1.xhtml_p12), [41](#c2.xhtml_p41), [48](#c2.xhtml_p48), [51](#c2.xhtml_p51), [83](#c3.xhtml_p83), [87](#c3.xhtml_p87); psychometric [17](#c1.xhtml_p17); quantitative [87](#c3.xhtml_p87); scores [52](#c2.xhtml_p52); visual [85](#c3.xhtml_p85), [101](#c3.xhtml_p101)
*   Van Staden, C. W. [136](#c5.xhtml_p136)
*   variance stabilization [141](#c5.xhtml_p141)–[142](#c5.xhtml_p142)
*   vector autoregression model [157](#c5.xhtml_p157)
*   vectorization [13](#c1.xhtml_p13), [19](#c1.xhtml_p19), [94](#c3.xhtml_p94)
*   virtual learning platforms [1](#c1.xhtml_p1)
*   weighted f1-score [121](#c4.xhtml_p121)
*   white noise [128](#c5.xhtml_p128), [132](#c5.xhtml_p132), [152](#c5.xhtml_p152), [158](#c5.xhtml_p158)
*   Yellowbrick [167](#c6.xhtml_p167)
*   Zelig Quotient [75](#c3.xhtml_p75)