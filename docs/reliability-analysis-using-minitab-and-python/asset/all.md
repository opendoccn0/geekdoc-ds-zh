![](Images/cover.jpg)

![](Images/cover.jpg)

This edition first published 2023

© 2023 John Wiley & Sons, Inc. All rights reserved.

Published by John Wiley & Sons, Inc., Hoboken, New Jersey.

No part of this publication may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, electronic, mechanical, photocopying, recording, scanning, or otherwise, except as permitted under Section 107 or 108 of the 1976 United States Copyright Act, without either the prior written permission of the Publisher, or authorization through payment of the appropriate per-copy fee to the Copyright Clearance Center, Inc., 222 Rosewood Drive, Danvers, MA 01923, (978) 750–8400, fax (978) 750–4470, or on the web at [www.copyright.com](http://www.copyright.com). Requests to the Publisher for permission should be addressed to the Permissions Department, John Wiley & Sons, Inc., 111 River Street, Hoboken, NJ 07030, (201) 748–6011, fax (201) 748–6008, or online at [https://www.wiley.com/go/permission](http://www.wiley.com/go/permission).

*Trademarks*: Wiley and the Wiley logo are trademarks or registered trademarks of John Wiley & Sons, Inc. and/or its affiliates in the United States and other countries and may not be used without written permission. All other trademarks are the property of their respective owners. John Wiley & Sons, Inc. is not associated with any product or vendor mentioned in this book.

*Limit of Liability/Disclaimer of Warranty*: While the publisher and author have used their best efforts in preparing this book, they make no representations or warranties with respect to the accuracy or completeness of the contents of this book and specifically disclaim any implied warranties of merchantability or fitness for a particular purpose. No warranty may be created or extended by sales representatives or written sales materials. The advice and strategies contained herein may not be suitable for your situation. You should consult with a professional where appropriate. Neither the publisher nor author shall be liable for any loss of profit or any other commercial damages, including but not limited to special, incidental, consequential, or other damages. Further, readers should be aware that websites listed in this work may have changed or disappeared between when this work was written and when it is read. Neither the publisher nor authors shall be liable for any loss of profit or any other commercial damages, including but not limited to special, incidental, consequential, or other damages.

For general information on our other products and services or for technical support, please contact our Customer Care Department within the United States at (800) 762–2974, outside the United States at (317) 572–3993 or fax (317) 572–4002.

Wiley also publishes its books in a variety of electronic formats. Some content that appears in print may not be available in electronic formats. For more information about Wiley products, visit our web site at [www.wiley.com](http://www.wiley.com).

*Library of Congress Cataloging-in-Publication Data*

Names: Hwang, Jaejin, author.
Title: Reliability analysis using MINITAB and Python / Jaejin Hwang.
Description: Hoboken, New Jersey : John Wiley & Sons, 2023\. | Includes bibliographical references and index.
Identifiers: LCCN 2022029036 (print) | LCCN 2022029037 (ebook) | ISBN 9781119870760 (hardback) | ISBN 9781119870777 (pdf) | ISBN 9781119870784 (epub)
Subjects: LCSH: Minitab. | Reliability (Engineering) | Python (Computer program language)
Classification: LCC TA169 .H93 2023 (print) | LCC TA169 (ebook) | DDC 620/.00452--dc23/eng/20220906
LC record available at [https://lccn.loc.gov/2022029036](https://lccn.loc.gov/2022029036)
LC ebook record available at [https://lccn.loc.gov/2022029037](https://lccn.loc.gov/2022029037)

Cover image: © whiteMocca/Shutterstock

Cover design by Wiley

Set in 9.5/12.5pt STIXTwoText by Integra Software Services Pvt. Ltd, Pondicherry, India

## List of Tables

1.  Chapter 01
    1.  [Table 1.1 Description of quality and reliability.](#c01.xhtml_c1-tbl-0001)
    2.  [Table 1.2 Description of hard and soft failures.](#c01.xhtml_c1-tbl-0002)
    3.  [Table 1.3 Time to failure data of 10 components.](#c01.xhtml_c1-tbl-0003)
2.  Chapter 03
    1.  [Table 3.1 A probability mass function...](#c03.xhtml_c3-tbl-0001)
    2.  [Table 3.2 The probability distribution for *X*.](#c03.xhtml_c3-tbl-0002)
    3.  [Table 3.3 The failure characteristics with...](#c03.xhtml_c3-tbl-0003)
3.  Chapter 04
    1.  [Table 4.1 The coordinate data of *x* and *y*.](#c04.xhtml_c4-tbl-0001)
    2.  [Table 4.2 Cumulative distribution function estimates...](#c04.xhtml_c4-tbl-0002)
    3.  [Table 4.3 Median rank estimates of failure times.](#c04.xhtml_c4-tbl-0003)
    4.  [Table 4.4 Median rank estimates of...](#c04.xhtml_c4-tbl-0004)
    5.  [Table 4.5 The time to failure of 6 items.](#c04.xhtml_c4-tbl-0005)
    6.  [Table 4.6 Readout failure data.](#c04.xhtml_c4-tbl-0006)
    7.  [Table 4.7 Readout failure data and binomial estimates.](#c04.xhtml_c4-tbl-0007)
    8.  [Table 4.8 Readout failure data and transformed CDF.](#c04.xhtml_c4-tbl-0008)
    9.  [Table 4.9 Time to failure data of 17 components.](#c04.xhtml_c4-tbl-0009)
    10.  [Table 4.10 Time to failure data of 10 components.](#c04.xhtml_c4-tbl-0010)
    11.  [Table 4.11 Time to failure data of 15 components.](#c04.xhtml_c4-tbl-0011)
4.  Chapter 05
    1.  [Table 5.1 Various failure mechanisms and...](#c05.xhtml_c5-tbl-0001)
    2.  [Table 5.2 Time to failure data...](#c05.xhtml_c5-tbl-0002)
    3.  [Table 5.3 Readout data of failures...](#c05.xhtml_c5-tbl-0003)
5.  Chapter 06
    1.  [Table 6.1 The series system model...](#c06.xhtml_c6-tbl-0001)
    2.  [Table 6.2 The parallel system model...](#c06.xhtml_c6-tbl-0002)
6.  Chapter 08
    1.  [Table 8.1 Time to failure data of loader tires.](#c08.xhtml_c8-tbl-0001)
    2.  [Table 8.2 Failure data of furnace components.](#c08.xhtml_c8-tbl-0002)
    3.  [Table 8.3 Disengagement data of Google vehicle.](#c08.xhtml_c8-tbl-0003)
    4.  [Table 8.4 Disengagement data of Nissan vehicle.](#c08.xhtml_c8-tbl-0004)
    5.  [Table 8.5 Disengagement data of Mercedes-Benz vehicle.](#c08.xhtml_c8-tbl-0005)
    6.  [Table 8.6 Disengagement data of Volkswagen vehicle.](#c08.xhtml_c8-tbl-0006)
    7.  [Table 8.7 Disengagement data of Bosch vehicle.](#c08.xhtml_c8-tbl-0007)
    8.  [Table 8.8 Disengagement data of Delphi vehicle.](#c08.xhtml_c8-tbl-0008)
    9.  [Table 8.9 Example of the warranty data format.](#c08.xhtml_c8-tbl-0009)
    10.  [Table 8.10 Historical warranty data of vacuum products.](#c08.xhtml_c8-tbl-0010)

## List of Illustrations

1.  Chapter 01
    1.  [Figure 1.1 The factor of 10 rule.](#c01.xhtml_c1-fig-0001)
    2.  [Figure 1.2 The adverse effects of failure.](#c01.xhtml_c1-fig-0002)
    3.  [Figure 1.3 Frequency distribution of...](#c01.xhtml_c1-fig-0003)
    4.  [Figure 1.4 Frequency distribution of...](#c01.xhtml_c1-fig-0004)
    5.  [Figure 1.5 Frequency distribution of...](#c01.xhtml_c1-fig-0005)
    6.  [Figure 1.6 Description of the...](#c01.xhtml_c1-fig-0006)
    7.  [Figure 1.7 Description of right...](#c01.xhtml_c1-fig-0007)
    8.  [Figure 1.8 Description of left-censored failure time.](#c01.xhtml_c1-fig-0008)
    9.  [Figure 1.9 Description of interval-censored failure time.](#c01.xhtml_c1-fig-0009)
    10.  [Figure 1.10 Data set with Minitab.](#c01.xhtml_c1-fig-0010)
    11.  [Figure 1.11 Python codes to...](#c01.xhtml_c1-fig-0011)
    12.  [Figure 1.12 Right-censored data...](#c01.xhtml_c1-fig-0012)
    13.  [Figure 1.13 The reliability bathtub...](#c01.xhtml_c1-fig-0013)
    14.  [Figure 1.14 Python codes used...](#c01.xhtml_c1-fig-0014)
    15.  [Figure 1.15 The reliability bathtub...](#c01.xhtml_c1-fig-0015)
2.  Chapter 02
    1.  [Figure 2.1 Joint probability.](#c02.xhtml_c2-fig-0001)
    2.  [Figure 2.2 Union probability.](#c02.xhtml_c2-fig-0002)
    3.  [Figure 2.3 Mutually exclusive events.](#c02.xhtml_c2-fig-0003)
    4.  [Figure 2.4 Complement rule.](#c02.xhtml_c2-fig-0004)
    5.  [Figure 2.5 Total probability.](#c02.xhtml_c2-fig-0005)
3.  Chapter 03
    1.  [Figure 3.1 Probability distribution of...](#c03.xhtml_c3-fig-0001)
    2.  [Figure 3.2 The probability density...](#c03.xhtml_c3-fig-0002)
    3.  [Figure 3.3 The probability density...](#c03.xhtml_c3-fig-0003)
    4.  [Figure 3.4 The cumulative distribution...](#c03.xhtml_c3-fig-0004)
    5.  [Figure 3.5 Exponential reliability function...](#c03.xhtml_c3-fig-0005)
    6.  [Figure 3.6 Probability Distribution Plot...](#c03.xhtml_c3-fig-0006)
    7.  [Figure 3.7 Vary Parameters function...](#c03.xhtml_c3-fig-0007)
    8.  [Figure 3.8 PDF of the...](#c03.xhtml_c3-fig-0008)
    9.  [Figure 3.9 PDF of the...](#c03.xhtml_c3-fig-0009)
    10.  [Figure 3.10 Python codes used...](#c03.xhtml_c3-fig-0010)
    11.  [Figure 3.11 The exponential distribution...](#c03.xhtml_c3-fig-0011)
    12.  [Figure 3.12 Python codes to...](#c03.xhtml_c3-fig-0012)
    13.  [Figure 3.13 Exponential CDF with...](#c03.xhtml_c3-fig-0013)
    14.  [Figure 3.14 Weibull probability density...](#c03.xhtml_c3-fig-0014)
    15.  [Figure 3.15 Weibull cumulative distribution...](#c03.xhtml_c3-fig-0015)
    16.  [Figure 3.16 Weibull cumulative distribution...](#c03.xhtml_c3-fig-0016)
    17.  [Figure 3.17 Weibull reliability function...](#c03.xhtml_c3-fig-0017)
    18.  [Figure 3.18 Weibull PDF with...](#c03.xhtml_c3-fig-0018)
    19.  [Figure 3.19 Weibull PDF with...](#c03.xhtml_c3-fig-0019)
    20.  [Figure 3.20 Python codes used...](#c03.xhtml_c3-fig-0020)
    21.  [Figure 3.21 The Weibull distribution...](#c03.xhtml_c3-fig-0021)
    22.  [Figure 3.22 The normal distribution.](#c03.xhtml_c3-fig-0022)
    23.  [Figure 3.23 The 68-95-99.7 rule of the normal distribution.](#c03.xhtml_c3-fig-0023)
    24.  [Figure 3.24 Normal cumulative distribution function.](#c03.xhtml_c3-fig-0024)
    25.  [Figure 3.25 Normal reliability function.](#c03.xhtml_c3-fig-0025)
    26.  [Figure 3.26 Normal failure rate function.](#c03.xhtml_c3-fig-0026)
    27.  [Figure 3.27 Standard normal distribution.](#c03.xhtml_c3-fig-0027)
    28.  [Figure 3.28 Normal distribution PDF setup.](#c03.xhtml_c3-fig-0028)
    29.  [Figure 3.29 Normal distribution PDF...](#c03.xhtml_c3-fig-0029)
    30.  [Figure 3.30 Python codes used...](#c03.xhtml_c3-fig-0030)
    31.  [Figure 3.31 The normal distribution...](#c03.xhtml_c3-fig-0031)
    32.  [Figure 3.32 Lognormal probability density...](#c03.xhtml_c3-fig-0032)
    33.  [Figure 3.33 Lognormal probability density...](#c03.xhtml_c3-fig-0033)
    34.  [Figure 3.34 Lognormal cumulative distribution...](#c03.xhtml_c3-fig-0034)
    35.  [Figure 3.35 Lognormal PDF setup...](#c03.xhtml_c3-fig-0035)
    36.  [Figure 3.36 Lognormal PDF with...](#c03.xhtml_c3-fig-0036)
    37.  [Figure 3.37 Python codes used...](#c03.xhtml_c3-fig-0037)
    38.  [Figure 3.38 The lognormal distribution...](#c03.xhtml_c3-fig-0038)
    39.  [Figure 3.39 Python codes for...](#c03.xhtml_c3-fig-0039)
    40.  [Figure 3.40 The distribution explorer...](#c03.xhtml_c3-fig-0040)
    41.  [Figure 3.41 The Python codes...](#c03.xhtml_c3-fig-0041)
    42.  [Figure 3.42 The top three...](#c03.xhtml_c3-fig-0042)
4.  Chapter 04
    1.  [Figure 4.1 Properties of the...](#c04.xhtml_c4-fig-0001)
    2.  [Figure 4.2 Example of the...](#c04.xhtml_c4-fig-0002)
    3.  [Figure 4.3 Deviation of the...](#c04.xhtml_c4-fig-0003)
    4.  [Figure 4.4 A scatter plot...](#c04.xhtml_c4-fig-0004)
    5.  [Figure 4.5 A scatter plot...](#c04.xhtml_c4-fig-0005)
    6.  [Figure 4.6 Python codes for...](#c04.xhtml_c4-fig-0006)
    7.  [Figure 4.7 The least squares...](#c04.xhtml_c4-fig-0007)
    8.  [Figure 4.8 The CDF estimates...](#c04.xhtml_c4-fig-0008)
    9.  [Figure 4.9 A regression line...](#c04.xhtml_c4-fig-0009)
    10.  [Figure 4.10 Probability plot using...](#c04.xhtml_c4-fig-0010)
    11.  [Figure 4.11 Minitab worksheet...](#c04.xhtml_c4-fig-0011)
    12.  [Figure 4.12 Probability plot of the exponential...](#c04.xhtml_c4-fig-0012)
    13.  [Figure 4.13 Minitab data worksheet...](#c04.xhtml_c4-fig-0013)
    14.  [Figure 4.14 Probability plot of...](#c04.xhtml_c4-fig-0014)
    15.  [Figure 4.15 Python codes used...](#c04.xhtml_c4-fig-0015)
    16.  [Figure 4.16 The exponential probability...](#c04.xhtml_c4-fig-0016)
    17.  [Figure 4.17 The exponential probability...](#c04.xhtml_c4-fig-0017)
    18.  [Figure 4.18 The Weibull probability...](#c04.xhtml_c4-fig-0018)
    19.  [Figure 4.19 The data set...](#c04.xhtml_c4-fig-0019)
    20.  [Figure 4.20 The Weibull probability...](#c04.xhtml_c4-fig-0020)
    21.  [Figure 4.21 The Python codes...](#c04.xhtml_c4-fig-0021)
    22.  [Figure 4.22 The Weibull probability...](#c04.xhtml_c4-fig-0022)
    23.  [Figure 4.23 The Excel data...](#c04.xhtml_c4-fig-0023)
    24.  [Figure 4.24 The Python codes...](#c04.xhtml_c4-fig-0024)
    25.  [Figure 4.25 The Weibull probability...](#c04.xhtml_c4-fig-0025)
    26.  [Figure 4.26 The normal probability...](#c04.xhtml_c4-fig-0026)
    27.  [Figure 4.27 The normal probability...](#c04.xhtml_c4-fig-0027)
    28.  [Figure 4.28 The Python codes...](#c04.xhtml_c4-fig-0028)
    29.  [Figure 4.29 The normal probability...](#c04.xhtml_c4-fig-0029)
    30.  [Figure 4.30 The lognormal probability...](#c04.xhtml_c4-fig-0030)
    31.  [Figure 4.31 The data set...](#c04.xhtml_c4-fig-0031)
    32.  [Figure 4.32 The lognormal probability...](#c04.xhtml_c4-fig-0032)
    33.  [Figure 4.33 The Python codes...](#c04.xhtml_c4-fig-0033)
    34.  [Figure 4.34 The lognormal probability...](#c04.xhtml_c4-fig-0034)
5.  Chapter 05
    1.  [Figure 5.1 Accelerated testing theory...](#c05.xhtml_c5-fig-0001)
    2.  [Figure 5.2 Minitab failure time...](#c05.xhtml_c5-fig-0002)
    3.  [Figure 5.3 Probability plots of...](#c05.xhtml_c5-fig-0003)
    4.  [Figure 5.4 Probability plots with...](#c05.xhtml_c5-fig-0004)
    5.  [Figure 5.5 Python codes were...](#c05.xhtml_c5-fig-0005)
    6.  [Figure 5.6 The Weibull distribution...](#c05.xhtml_c5-fig-0006)
    7.  [Figure 5.7 Minitab readout data...](#c05.xhtml_c5-fig-0007)
    8.  [Figure 5.8 Probability plots of...](#c05.xhtml_c5-fig-0008)
    9.  [Figure 5.9 Probability plots with...](#c05.xhtml_c5-fig-0009)
    10.  [Figure 5.10 Python codes to...](#c05.xhtml_c5-fig-0010)
    11.  [Figure 5.11 The AF in...](#c05.xhtml_c5-fig-0011)
6.  Chapter 06
    1.  [Figure 6.1 The reliability block...](#c06.xhtml_c6-fig-0001)
    2.  [Figure 6.2 Series system model...](#c06.xhtml_c6-fig-0002)
    3.  [Figure 6.3 Parallel system model...](#c06.xhtml_c6-fig-0003)
    4.  [Figure 6.4 Combined serial–...](#c06.xhtml_c6-fig-0004)
    5.  [Figure 6.5 Combined serial–...](#c06.xhtml_c6-fig-0005)
    6.  [Figure 6.6 High-level and...](#c06.xhtml_c6-fig-0006)
    7.  [Figure 6.7 2-out-of...](#c06.xhtml_c6-fig-0007)
    8.  [Figure 6.8 A bridge structure.](#c06.xhtml_c6-fig-0008)
    9.  [Figure 6.9 RBD of a bridge structure.](#c06.xhtml_c6-fig-0009)
    10.  [Figure 6.10 Combined serial–...](#c06.xhtml_c6-fig-0010)
    11.  [Figure 6.11 Combined serial–...](#c06.xhtml_c6-fig-0011)
    12.  [Figure 6.12 RBD of the...](#c06.xhtml_c6-fig-0012)
    13.  [Figure 6.13 Combined serial–...](#c06.xhtml_c6-fig-0013)
    14.  [Figure 6.14 The fault tree diagram.](#c06.xhtml_c6-fig-0014)
    15.  [Figure 6.15 Converting the fault tree diagram to an RBD.](#c06.xhtml_c6-fig-0015)
    16.  [Figure 6.16 The bridge structure with five components.](#c06.xhtml_c6-fig-0016)
    17.  [Figure 6.17 The RBD of minimal cuts.](#c06.xhtml_c6-fig-0017)
    18.  [Figure 6.18 Combined serial–...](#c06.xhtml_c6-fig-0018)
7.  Chapter 07
    1.  [Figure 7.1 Illustration of the...](#c07.xhtml_c7-fig-0001)
    2.  [Figure 7.2 The illustration of...](#c07.xhtml_c7-fig-0002)
    3.  [Figure 7.3 Reliability bathtub curve...](#c07.xhtml_c7-fig-0003)
    4.  [Figure 7.4 The cost related...](#c07.xhtml_c7-fig-0004)
    5.  [Figure 7.5 Python codes to...](#c07.xhtml_c7-fig-0005)
    6.  [Figure 7.6 The optical replacement...](#c07.xhtml_c7-fig-0006)
8.  Chapter 08
    1.  [Figure 8.1 Data entry in...](#c08.xhtml_c8-fig-0001)
    2.  [Figure 8.2 Selection of distribution ID plot.](#c08.xhtml_c8-fig-0002)
    3.  [Figure 8.3 Distribution ID Plot-Right Censoring.](#c08.xhtml_c8-fig-0003)
    4.  [Figure 8.4 Distribution ID plot for time to failure (hour).](#c08.xhtml_c8-fig-0004)
    5.  [Figure 8.5 Selection of Distribution Overview Plot.](#c08.xhtml_c8-fig-0005)
    6.  [Figure 8.6 Distribution Overview Plot...](#c08.xhtml_c8-fig-0006)
    7.  [Figure 8.7 Distribution overview plot...](#c08.xhtml_c8-fig-0007)
    8.  [Figure 8.8 Selecting Parametric Distribution...](#c08.xhtml_c8-fig-0008)
    9.  [Figure 8.9 Parametric Distribution Analysis...](#c08.xhtml_c8-fig-0009)
    10.  [Figure 8.10 Parametric Distribution Analysis...](#c08.xhtml_c8-fig-0010)
    11.  [Figure 8.11 Parametric Distribution Analysis...](#c08.xhtml_c8-fig-0011)
    12.  [Figure 8.12 Parametric Distribution Analysis...](#c08.xhtml_c8-fig-0012)
    13.  [Figure 8.13 Cumulative Failure Plot...](#c08.xhtml_c8-fig-0013)
    14.  [Figure 8.14 Complete Python code...](#c08.xhtml_c8-fig-0014)
    15.  [Figure 8.15 Distribution ID plot.](#c08.xhtml_c8-fig-0015)
    16.  [Figure 8.16 Results for the...](#c08.xhtml_c8-fig-0016)
    17.  [Figure 8.17 Python codes of...](#c08.xhtml_c8-fig-0017)
    18.  [Figure 8.18 The distribution overview...](#c08.xhtml_c8-fig-0018)
    19.  [Figure 8.19 Python codes for...](#c08.xhtml_c8-fig-0019)
    20.  [Figure 8.20 The output of...](#c08.xhtml_c8-fig-0020)
    21.  [Figure 8.21 The exact and...](#c08.xhtml_c8-fig-0021)
    22.  [Figure 8.22 Nonparametric distribution analysis...](#c08.xhtml_c8-fig-0022)
    23.  [Figure 8.23 Nonparametric distribution analysis...](#c08.xhtml_c8-fig-0023)
    24.  [Figure 8.24 Nonparametric distribution analysis...](#c08.xhtml_c8-fig-0024)
    25.  [Figure 8.25 Nonparametric distribution analysis...](#c08.xhtml_c8-fig-0025)
    26.  [Figure 8.26 Survival plot with...](#c08.xhtml_c8-fig-0026)
    27.  [Figure 8.27 Minitab outputs of...](#c08.xhtml_c8-fig-0027)
    28.  [Figure 8.28 Python codes to...](#c08.xhtml_c8-fig-0028)
    29.  [Figure 8.29 Survival plot of...](#c08.xhtml_c8-fig-0029)
    30.  [Figure 8.30 Python output of...](#c08.xhtml_c8-fig-0030)
    31.  [Figure 8.31 Disengagement data set...](#c08.xhtml_c8-fig-0031)
    32.  [Figure 8.32 Distribution ID plot...](#c08.xhtml_c8-fig-0032)
    33.  [Figure 8.33 Distribution ID plot...](#c08.xhtml_c8-fig-0033)
    34.  [Figure 8.34 Distribution overview plot...](#c08.xhtml_c8-fig-0034)
    35.  [Figure 8.35 Distribution overview plot...](#c08.xhtml_c8-fig-0035)
    36.  [Figure 8.36 Merged data set...](#c08.xhtml_c8-fig-0036)
    37.  [Figure 8.37 Probability plots of...](#c08.xhtml_c8-fig-0037)
    38.  [Figure 8.38 Distribution overview plots...](#c08.xhtml_c8-fig-0038)
    39.  [Figure 8.39 Survival plot for...](#c08.xhtml_c8-fig-0039)
    40.  [Figure 8.40 Hazard plot for...](#c08.xhtml_c8-fig-0040)
    41.  [Figure 8.41 Python codes to...](#c08.xhtml_c8-fig-0041)
    42.  [Figure 8.42 Probability plots of...](#c08.xhtml_c8-fig-0042)
    43.  [Figure 8.43 Probability plots of...](#c08.xhtml_c8-fig-0043)
    44.  [Figure 8.44 Python codes to...](#c08.xhtml_c8-fig-0044)
    45.  [Figure 8.45 Distribution overview plots...](#c08.xhtml_c8-fig-0045)
    46.  [Figure 8.46 Warranty data set in Minitab.](#c08.xhtml_c8-fig-0046)
    47.  [Figure 8.47 Pre-process warranty data.](#c08.xhtml_c8-fig-0047)
    48.  [Figure 8.48 Pre-process warranty data setup.](#c08.xhtml_c8-fig-0048)
    49.  [Figure 8.49 Reformatted warranty data set.](#c08.xhtml_c8-fig-0049)
    50.  [Figure 8.50 Distribution ID plot.](#c08.xhtml_c8-fig-0050)
    51.  [Figure 8.51 Distribution ID plot setup.](#c08.xhtml_c8-fig-0051)
    52.  [Figure 8.52 Probability plots.](#c08.xhtml_c8-fig-0052)
    53.  [Figure 8.53 Warranty prediction.](#c08.xhtml_c8-fig-0053)
    54.  [Figure 8.54 Warranty prediction setup.](#c08.xhtml_c8-fig-0054)
    55.  [Figure 8.55 Warranty prediction results.](#c08.xhtml_c8-fig-0055)
    56.  [Figure 8.56 Summary of current warranty claims.](#c08.xhtml_c8-fig-0056)
    57.  [Figure 8.57 Table of predicted number of failures.](#c08.xhtml_c8-fig-0057)
    58.  [Figure 8.58 Predicted number of failures plot.](#c08.xhtml_c8-fig-0058)
    59.  [Figure 8.59 Probability Distribution Plot...](#c08.xhtml_c8-fig-0059)
    60.  [Figure 8.60 Two Distributions option...](#c08.xhtml_c8-fig-0060)
    61.  [Figure 8.61 Two distributions setup...](#c08.xhtml_c8-fig-0061)
    62.  [Figure 8.62 Stress and strength...](#c08.xhtml_c8-fig-0062)
    63.  [Figure 8.63 Python codes used...](#c08.xhtml_c8-fig-0063)
    64.  [Figure 8.64 The stress and...](#c08.xhtml_c8-fig-0064)

## Guide

1.  [Cover](Images/cover.xhtml)
2.  [Title page](#f01.xhtml)
3.  [Copyright](#f02.xhtml)
4.  [Table of Contents](#navigation.xhtml_toc)
5.  [About the Author](#f03.xhtml)
6.  [Preface](#f04.xhtml)
7.  [Acknowledgments](#f05.xhtml)
8.  [About the Companion Website](#f06.xhtml)
9.  [Begin Reading](#c01.xhtml)
10.  [Index](#b01.xhtml)
11.  [End User License Agreement](#eula.xhtml)

## Pages

1.  [i](#f01.xhtml_page_i)
2.  [ii](#f01.xhtml_page_ii)
3.  [iii](#f01.xhtml_page_iii)
4.  [iv](#f02.xhtml_page_iv)
5.  [v](#navigation.xhtml_page_v)
6.  [vi](#navigation.xhtml_page_vi)
7.  [vii](#navigation.xhtml_page_vii)
8.  [viii](#navigation.xhtml_page_viii)
9.  [ix](#f03.xhtml_page_ix)
10.  [x](#f03.xhtml_page_x)
11.  [xi](#f04.xhtml_page_xi)
12.  [xii](#f04.xhtml_page_xii)
13.  [xiii](#f05.xhtml_page_xiii)
14.  [xiv](#f05.xhtml_page_xiv)
15.  [xv](#f06.xhtml_page_xv)
16.  [xvi](#f06.xhtml_page_xvi)
17.  [1](#c01.xhtml_page_1)
18.  [2](#c01.xhtml_page_2)
19.  [3](#c01.xhtml_page_3)
20.  [4](#c01.xhtml_page_4)
21.  [5](#c01.xhtml_page_5)
22.  [6](#c01.xhtml_page_6)
23.  [7](#c01.xhtml_page_7)
24.  [8](#c01.xhtml_page_8)
25.  [9](#c01.xhtml_page_9)
26.  [10](#c01.xhtml_page_10)
27.  [11](#c01.xhtml_page_11)
28.  [12](#c01.xhtml_page_12)
29.  [13](#c01.xhtml_page_13)
30.  [14](#c01.xhtml_page_14)
31.  [15](#c01.xhtml_page_15)
32.  [16](#c01.xhtml_page_16)
33.  [17](#c01.xhtml_page_17)
34.  [18](#c01.xhtml_page_18)
35.  [19](#c02.xhtml_page_19)
36.  [20](#c02.xhtml_page_20)
37.  [21](#c02.xhtml_page_21)
38.  [22](#c02.xhtml_page_22)
39.  [23](#c02.xhtml_page_23)
40.  [24](#c02.xhtml_page_24)
41.  [25](#c02.xhtml_page_25)
42.  [26](#c02.xhtml_page_26)
43.  [27](#c02.xhtml_page_27)
44.  [28](#c02.xhtml_page_28)
45.  [29](#c03.xhtml_page_29)
46.  [30](#c03.xhtml_page_30)
47.  [31](#c03.xhtml_page_31)
48.  [32](#c03.xhtml_page_32)
49.  [33](#c03.xhtml_page_33)
50.  [34](#c03.xhtml_page_34)
51.  [35](#c03.xhtml_page_35)
52.  [36](#c03.xhtml_page_36)
53.  [37](#c03.xhtml_page_37)
54.  [38](#c03.xhtml_page_38)
55.  [39](#c03.xhtml_page_39)
56.  [40](#c03.xhtml_page_40)
57.  [41](#c03.xhtml_page_41)
58.  [42](#c03.xhtml_page_42)
59.  [43](#c03.xhtml_page_43)
60.  [44](#c03.xhtml_page_44)
61.  [45](#c03.xhtml_page_45)
62.  [46](#c03.xhtml_page_46)
63.  [47](#c03.xhtml_page_47)
64.  [48](#c03.xhtml_page_48)
65.  [49](#c03.xhtml_page_49)
66.  [50](#c03.xhtml_page_50)
67.  [51](#c03.xhtml_page_51)
68.  [52](#c03.xhtml_page_52)
69.  [53](#c03.xhtml_page_53)
70.  [54](#c03.xhtml_page_54)
71.  [55](#c03.xhtml_page_55)
72.  [56](#c03.xhtml_page_56)
73.  [57](#c03.xhtml_page_57)
74.  [58](#c03.xhtml_page_58)
75.  [59](#c03.xhtml_page_59)
76.  [60](#c03.xhtml_page_60)
77.  [61](#c03.xhtml_page_61)
78.  [62](#c03.xhtml_page_62)
79.  [63](#c03.xhtml_page_63)
80.  [64](#c03.xhtml_page_64)
81.  [65](#c03.xhtml_page_65)
82.  [66](#c03.xhtml_page_66)
83.  [67](#c03.xhtml_page_67)
84.  [68](#c03.xhtml_page_68)
85.  [69](#c03.xhtml_page_69)
86.  [70](#c03.xhtml_page_70)
87.  [71](#c03.xhtml_page_71)
88.  [72](#c03.xhtml_page_72)
89.  [73](#c03.xhtml_page_73)
90.  [74](#c03.xhtml_page_74)
91.  [75](#c03.xhtml_page_75)
92.  [76](#c03.xhtml_page_76)
93.  [77](#c04.xhtml_page_77)
94.  [78](#c04.xhtml_page_78)
95.  [79](#c04.xhtml_page_79)
96.  [80](#c04.xhtml_page_80)
97.  [81](#c04.xhtml_page_81)
98.  [82](#c04.xhtml_page_82)
99.  [83](#c04.xhtml_page_83)
100.  [84](#c04.xhtml_page_84)
101.  [85](#c04.xhtml_page_85)
102.  [86](#c04.xhtml_page_86)
103.  [87](#c04.xhtml_page_87)
104.  [88](#c04.xhtml_page_88)
105.  [89](#c04.xhtml_page_89)
106.  [90](#c04.xhtml_page_90)
107.  [91](#c04.xhtml_page_91)
108.  [92](#c04.xhtml_page_92)
109.  [93](#c04.xhtml_page_93)
110.  [94](#c04.xhtml_page_94)
111.  [95](#c04.xhtml_page_95)
112.  [96](#c04.xhtml_page_96)
113.  [97](#c04.xhtml_page_97)
114.  [98](#c04.xhtml_page_98)
115.  [99](#c04.xhtml_page_99)
116.  [100](#c04.xhtml_page_100)
117.  [101](#c04.xhtml_page_101)
118.  [102](#c04.xhtml_page_102)
119.  [103](#c04.xhtml_page_103)
120.  [104](#c04.xhtml_page_104)
121.  [105](#c04.xhtml_page_105)
122.  [106](#c04.xhtml_page_106)
123.  [107](#c04.xhtml_page_107)
124.  [108](#c04.xhtml_page_108)
125.  [109](#c04.xhtml_page_109)
126.  [110](#c04.xhtml_page_110)
127.  [111](#c04.xhtml_page_111)
128.  [112](#c04.xhtml_page_112)
129.  [113](#c04.xhtml_page_113)
130.  [114](#c04.xhtml_page_114)
131.  [115](#c05.xhtml_page_115)
132.  [116](#c05.xhtml_page_116)
133.  [117](#c05.xhtml_page_117)
134.  [118](#c05.xhtml_page_118)
135.  [119](#c05.xhtml_page_119)
136.  [120](#c05.xhtml_page_120)
137.  [121](#c05.xhtml_page_121)
138.  [122](#c05.xhtml_page_122)
139.  [123](#c05.xhtml_page_123)
140.  [124](#c05.xhtml_page_124)
141.  [125](#c05.xhtml_page_125)
142.  [126](#c05.xhtml_page_126)
143.  [127](#c05.xhtml_page_127)
144.  [128](#c05.xhtml_page_128)
145.  [129](#c05.xhtml_page_129)
146.  [130](#c05.xhtml_page_130)
147.  [131](#c06.xhtml_page_131)
148.  [132](#c06.xhtml_page_132)
149.  [133](#c06.xhtml_page_133)
150.  [134](#c06.xhtml_page_134)
151.  [135](#c06.xhtml_page_135)
152.  [136](#c06.xhtml_page_136)
153.  [137](#c06.xhtml_page_137)
154.  [138](#c06.xhtml_page_138)
155.  [139](#c06.xhtml_page_139)
156.  [140](#c06.xhtml_page_140)
157.  [141](#c06.xhtml_page_141)
158.  [142](#c06.xhtml_page_142)
159.  [143](#c06.xhtml_page_143)
160.  [144](#c06.xhtml_page_144)
161.  [145](#c06.xhtml_page_145)
162.  [146](#c06.xhtml_page_146)
163.  [147](#c06.xhtml_page_147)
164.  [148](#c06.xhtml_page_148)
165.  [149](#c06.xhtml_page_149)
166.  [150](#c06.xhtml_page_150)
167.  [151](#c07.xhtml_page_151)
168.  [152](#c07.xhtml_page_152)
169.  [153](#c07.xhtml_page_153)
170.  [154](#c07.xhtml_page_154)
171.  [155](#c07.xhtml_page_155)
172.  [156](#c07.xhtml_page_156)
173.  [157](#c07.xhtml_page_157)
174.  [158](#c07.xhtml_page_158)
175.  [159](#c07.xhtml_page_159)
176.  [160](#c07.xhtml_page_160)
177.  [161](#c07.xhtml_page_161)
178.  [162](#c07.xhtml_page_162)
179.  [163](#c07.xhtml_page_163)
180.  [164](#c07.xhtml_page_164)
181.  [165](#c08.xhtml_page_165)
182.  [166](#c08.xhtml_page_166)
183.  [167](#c08.xhtml_page_167)
184.  [168](#c08.xhtml_page_168)
185.  [169](#c08.xhtml_page_169)
186.  [170](#c08.xhtml_page_170)
187.  [171](#c08.xhtml_page_171)
188.  [172](#c08.xhtml_page_172)
189.  [173](#c08.xhtml_page_173)
190.  [174](#c08.xhtml_page_174)
191.  [175](#c08.xhtml_page_175)
192.  [176](#c08.xhtml_page_176)
193.  [177](#c08.xhtml_page_177)
194.  [178](#c08.xhtml_page_178)
195.  [179](#c08.xhtml_page_179)
196.  [180](#c08.xhtml_page_180)
197.  [181](#c08.xhtml_page_181)
198.  [182](#c08.xhtml_page_182)
199.  [183](#c08.xhtml_page_183)
200.  [184](#c08.xhtml_page_184)
201.  [185](#c08.xhtml_page_185)
202.  [186](#c08.xhtml_page_186)
203.  [187](#c08.xhtml_page_187)
204.  [188](#c08.xhtml_page_188)
205.  [189](#c08.xhtml_page_189)
206.  [190](#c08.xhtml_page_190)
207.  [191](#c08.xhtml_page_191)
208.  [192](#c08.xhtml_page_192)
209.  [193](#c08.xhtml_page_193)
210.  [194](#c08.xhtml_page_194)
211.  [195](#c08.xhtml_page_195)
212.  [196](#c08.xhtml_page_196)
213.  [197](#c08.xhtml_page_197)
214.  [198](#c08.xhtml_page_198)
215.  [199](#c08.xhtml_page_199)
216.  [200](#c08.xhtml_page_200)
217.  [201](#c08.xhtml_page_201)
218.  [202](#c08.xhtml_page_202)
219.  [203](#c08.xhtml_page_203)
220.  [204](#c08.xhtml_page_204)
221.  [205](#c08.xhtml_page_205)
222.  [206](#c08.xhtml_page_206)
223.  [207](#c08.xhtml_page_207)
224.  [208](#c08.xhtml_page_208)
225.  [209](#c08.xhtml_page_209)
226.  [210](#c08.xhtml_page_210)
227.  [211](#c08.xhtml_page_211)
228.  [212](#c08.xhtml_page_212)
229.  [213](#c08.xhtml_page_213)
230.  [214](#c08.xhtml_page_214)
231.  [215](#c08.xhtml_page_215)
232.  [216](#c08.xhtml_page_216)
233.  [217](#c08.xhtml_page_217)
234.  [218](#c08.xhtml_page_218)
235.  [219](#b01.xhtml_page_219)
236.  [220](#b01.xhtml_page_220)
237.  [221](#b01.xhtml_page_221)

# About the Author

**Jaejin Hwang** is an associate professor of industrial and systems engineering at Northern Illinois University. He has been teaching reliability engineering and advanced quality control courses since 2016\. He has actively used various software including Minitab, Excel, Python, SPSS, and Matlab to promote students’ learning. Dr Hwang holds a PhD in industrial engineering from Ohio State University. His research interests span the areas of quality and reliability, work measurement and work design, ergonomics, and occupational biomechanics. In 2022 he was nominated for the excellence in undergraduate teaching award at Northern Illinois University. He has authored over 50 technical papers published in peer-reviewed journals, international conference proceedings, and magazines. His book *Data Analytics and Visualization in Quality Analysis Using Tableau* was published by CRC Press in July 2021\. Dr Hwang has been involved in numerous student graduation research and industrial projects. He is an executive committee member of the International Society for Occupational Ergonomics and Safety. He is an editorial board member of *Work: A Journal of Prevention, Assessment & Rehabilitation* and the Korean Society for Emotion and Sensibility. He is a guest editor for the special issue (November 2020–November 2022) in the *International Journal of Environmental Research and Public Health*.

# Preface

## Overview

Reliability is a vital and effective tool to analyze how long products and services can show satisfactory performance without failure. Today, we live in a society that uses complex and sophisticated physical and digital products. With the development of these technologies, the importance of the field of reliability is increasing.

This book is based on the statistical theory of how to analyze reliability. We want to quantitatively and accurately predict the reliability of products and services using various statistical distributions and probabilities. Reliability is the tool that helps to perform these analysis methods efficiently. Reliability tools allow us to process massive amounts of data quickly and automate our analysis methods efficiently. This book introduces you to how to perform reliability analysis using Minitab and Python.

## Audience

*   Students and professionals interested in the field of reliability
*   Undergraduate or graduate students majoring in industrial engineering, mechanical engineering, electronic engineering, or related fields

## Chapter Outline

[Chapter 1](#c01.xhtml), Introduction, introduces the basic concept and history of reliability. The causes for failure are introduced, and the reliability bathtub curve is explained.

[Chapter 2](#c02.xhtml), Basic Concepts of Probability, introduces the basic theory of probability. Probability calculation is performed through reliability-related examples.

[Chapter 3](#c03.xhtml), Lifetime Distribution, deals with statistical distributions frequently used in the field of reliability. Practice includes making graphs and flexibly modifying parameter values of statistical distributions using Minitab and Python.

In [Chapter 4](#c04.xhtml), Reliability Data Plotting, we practice finding appropriate statistical distributions by plotting reliability data and finding relevant parameter values. We learn to perform these procedures efficiently with Minitab and Python.

In [Chapter 5](#c05.xhtml), Accelerated Life Testing, we study the theory of accelerated life testing and learn to predict failure characteristics in an actual use environment through the accelerated life testing data. We learn to plot and make predictions about various stressful environments using the reliability tool.

[Chapter 6](#c06.xhtml), System Failure Modeling, calculates how the failure probability and distribution of various factors affect the failure characteristics of the entire system based on statistical methods.

[Chapter 7](#c07.xhtml), Repairable Systems, deals with preventive and corrective maintenance. It covers calculations to establish a schedule that minimizes costs in preventive maintenance.

In [Chapter 8](#c08.xhtml), Case Studies, reliability analysis is performed through various examples using Minitab and Python. Warranty analysis, non-parametric analysis, and stress–strength interference analysis that have not been covered in previous chapters are introduced.

## Text Material

Minitab, Python, and Excel files related to the examples used in this book are provided. PowerPoint lecture materials for lecturers are also provided.

# Acknowledgments

I would like to thank the staff of John Wiley, who readily accepted the proposal for this book. In writing *Reliability Analysis*, I was inspired by the writings and resources of many reliability experts. I would like to express my gratitude to the following people: the authors of the book *Applied Reliability* (Paul A. Tobias and David C. Trindade) and the developers of the Python library related to reliability (Matthew Reid and Derryn Knife). This book is based on materials from reliability engineering classes I have taught over five years. I would like to thank all Northern Illinois University students who took my courses for providing valuable feedback to ensure that the course material continues to evolve.

# About the Companion Website

This book is accompanied by a companion website which includes a number of resources created by author that you will find helpful.

**[www.wiley.com/go/Hwang/ReliabilityAnalysisUsingMinitabandPython](http://www.wiley.com/go/Hwang/ReliabilityAnalysisUsingMinitabandPython)**

The website includes the following resources for each chapter:

*   Minitab
*   Python
*   Excel

# 1
Introduction

## Chapter Overview and Learning Objectives

*   To understand the importance of the field of reliability in modern society.
*   To learn the history and motivation of the field of reliability.
*   To understand the definitions of reliability and failure.
*   To explore several causes of failures.
*   To understand different types of failure time.
*   To learn the concept of the reliability bathtub curve.

## 1.1 Reliability Concepts

### 1.1.1 Reliability in Our Lives

In modern society, we rely on various complex and advanced devices and systems to enjoy convenience and enhance our lives. For example, autonomous vehicles allow drivers to engage in other activities while driving, and advances in space technology have ushered in an era in which civilians can also go to space.

However, advances in technology have some side effects. With the development of technology, the area in which humans can intervene is reduced, and when there is a problem in a system or device, humans can be adversely affected. For example, cars that are being produced these days are often electronic systems that systematically operate the overall functions of the car. If the central computer unit that controls the car breaks down, the driver will be limited in what they can do with it. Autonomous vehicle accidents due to system errors are also occasionally encountered, which can be viewed in a similar context.

With the development of these technologies, the necessity of the reliability field can be felt more acutely. A complex system may have thousands or tens of thousands of large and small parts interlocked. If the failure characteristics of such a system and the time it takes to failure can be predicted, very serious accidents can be prevented, and customer satisfaction can be increased.

### 1.1.2 History of Reliability

When did the field of reliability begin to gain attention? The United States is one of the major countries that pioneered the field of reliability. The need for reliability was highlighted during World War II. Electronic military equipment was shipped immediately after development, but when it arrived at the destination (far east), the equipment underwent many failures. At the time of development, there was no defect when the quality inspection was conducted. After investigation, it was found that the place where the equipment was actually used was a high-temperature and high-humidity environment, which caused equipment (vacuum tube) failure. In other words, the environment in which the equipment was developed and the environment in which it was used were very different, causing failure. At this time, a professional reliability analysis team was founded, and efforts to reduce the occurrence of failures in the actual equipment-use environment began.

At the same time, Germany also began to actively consider using the reliability field to increase the mission success rate of missiles. In modern society, reliability-related fields are widely used in addition to their use in the military industry. Reliability is considered to be an extended concept of quality control, and it is not an exaggeration to say that reliability is considered in designing and manufacturing almost all equipment and products, from industrial equipment to household appliances.

### 1.1.3 Definition of Reliability

According to the dictionary definition of the word reliability, it is as follows:

> The quality of being trustworthy or of performing consistently well.

This definition can also be considered in connection with product or system failure. It can be said that **minimizing failure** is one of the important factors of reliability.

In addition, **time** is another very important factor in defining reliability, because reliability is dependent on time. For example, the failure rate within 1 year of buying a car and after 10 years will be very different. For this reason, the concept of time is an essential element in reliability.

Finally, reliability can be expressed as a **probability**. That is, it can be evaluated through a quantified method. For example, the probability that the purchased car will fail within 1 year could be 5%, and the probability that it will fail within 10 years could be 90%.

In summary, reliability can be defined as:

> The probability that a system or product will perform the expected function in a specific environment over a specific period of time.

In other words, the defect in military equipment (vacuum tubes) in World War II previously mentioned can be seen as a result of the lack of consideration for the specific environment in which the equipment was used. In order to understand and predict reliability in such a case, the concept of probability and distribution of statistics can be applied, and it will be mainly covered in this book.

### 1.1.4 Quality and Reliability

Quality and reliability are often considered together, but the difference between these two concepts needs to be explored, as shown in [Table 1.1](#c01.xhtml_c1-tbl-0001).

| **Quality** | **Reliability** |
| --- | --- |
| Before a product is shipped, check it to be sure there are no defects and the product is satisfactory. | Evaluate how satisfactorily the product or system operates throughout the entire lifespan. |
| Assess whether the characteristics of the product or component are within the specification and whether the process is within control. | Focus on how long a product or system can maintain satisfactory functioning with minimal failures. |
|  |  |

[**Table 1.1**](#c01.xhtml_rc1-tbl-0001) Description of quality and reliability.

The American rating company J.D. Power and Associates considers the quality and reliability of automobiles as important metrics, and automotive customers are also interested in these metrics. The new car Initial Quality Index (IQS) is an index that quantifies the number of problems per 100 new cars within 90 days. The Vehicle Dependability Study Index (VDS) quantifies the number of problems per 100 vehicles that occurred in the previous year among vehicles older than 3 years. We can see by the stated time spans that the concept of reliability is implied.

### 1.1.5 The Importance of Reliability

As products and systems become more sophisticated and complex, reliability becomes more and more critical. In the case of a smartphone, more than 500 parts are normally included. Failure of certain parts can lead to serious failures that make the entire smartphone unusable. In addition, the complexity of products and systems can expose them to more human error in the design and the development stage.

Failure of products and systems has a substantial impact on safety and cost. According to the factor of 10 rule, the more delayed the response to the reliability problem is, the more the cost of tenfold or greater increases as it moves to the next stage, as seen in [Figure 1.1](#c01.xhtml_c1-fig-0001).

![](Images/c01f001.png)

[**Figure 1.1**](#c01.xhtml_rc1-fig-0001) The factor of 10 rule.

The development cycle of products is gradually shortening due to advances in technology, heated competition for products, and increased customer expectations. In the case of smartphones, development cycles often range from six months to less than a year. Such a tight schedule increases the risk of human errors and failures. The importance of reliability concepts throughout the entire product cycle could grow in these circumstances.

## 1.2 Failure Concepts

### 1.2.1 Definition of Failure

The dictionary definition of failure is as follows:

> Lack of success.
> 
> The omission of expected or required action.

If we approach the definition of failure from an engineering perspective, it is as follows:

> The inability of a system or component to perform its required functions within specified performance requirements.

In other words, the concept of failure is closely related to the definition of reliability mentioned previously. Failure can also be classified into hard and soft failures, as seen in [Table 1.2](#c01.xhtml_c1-tbl-0002).

| **Hard Failure** | **Soft Failure** |
| --- | --- |
| Failure in which all system functions are lost due to sudden stop of function. | Failure that reaches the endurance limit due to gradual deterioration of operating characteristics and deterioration of performance. |
|  |  |

[**Table 1.2**](#c01.xhtml_rc1-tbl-0002) Description of hard and soft failures.

Adverse effects caused by failure can be divided into three stages according to the scale shown in [Figure 1.2](#c01.xhtml_c1-fig-0002). A small failure can cause inconvenience in our daily life, such as an air conditioning malfunction. Intermediate failures can take a toll on our bodies, property, safety, and finances, such as with a vehicle’s brake failure. In addition, large failures cause disasters in society. Examples include breakdowns or crashes of airplanes and spacecraft.

![](Images/c01f002.png)

[**Figure 1.2**](#c01.xhtml_rc1-fig-0002) The adverse effects of failure.

### 1.2.2 Causes of Failure

There are many different causes of failure. Let’s take a look at each of these causes.

1.  Overstress

    If the external load is higher than the strength that the component can withstand, failure could occur. This could include mechanical overstress as well as electrical overstress. For example, the maximum load that an elevator can withstand is specified. If a load higher than this maximum capacity is applied, a failure could occur in the elevator’s mechanical system. Thus, an alarm system is activated when the load is exceeded to prevent failure.

2.  Variation

    The greater the variation in external loads and component strength, the greater the chance that failure could occur. [Figure 1.3](#c01.xhtml_c1-fig-0003) shows the distribution of load and strength with no variation. The external load occurs consistently only at a specific value, and the strength of the component also continuously holds only a particular value. In this case, theoretically, the probability of a failure can be considered negligible.

![](Images/c01f003.png)

[**Figure 1.3**](#c01.xhtml_rc1-fig-0003) Frequency distribution of load and strength with no variation.

[Figure 1.4](#c01.xhtml_c1-fig-0004) shows the distribution of the load and strength with considerable variation. There is an overlap between the load and strength distributions. In other words, the excessive load portion could be greater than the weakest strength portion, which could lead to failure. This indicates that a greater variation between the load and strength could increase the chance of failure.

![](Images/c01f004.png)

[**Figure 1.4**](#c01.xhtml_rc1-fig-0004) Frequency distribution of load and strength with variation.

3.  Wearout

Failure can also be affected by wearout or fatigue, which means that the load and strength are time-dependent. The magnitude and variations of the load and strength could change over time, which would cause the chance of failure. [Figure 1.5](#c01.xhtml_c1-fig-0005) shows an example of wearout failure. The load’s magnitude and variation are consistent over time. However, the strength’s magnitude decreases, and the variation increases over time. After a certain period of time, the overlap between the load and strength can be observed, which indicates the increased chance of failure due to wearout.

![](Images/c01f005.png)

[**Figure 1.5**](#c01.xhtml_rc1-fig-0005) Frequency distribution of load and strength over time.

### 1.2.3 Types of Failure Time

Failure time can be categorized into different types depending on the test methods and conditions.

*   Exact failure time
*   Right-censored failure time
*   Left-censored failure time
*   Interval-censored failure time

#### 1.2.3.1 Exact Failure Time

Exact failure time means that the failure occurred at an exact time, and this failure time is observed and recorded. [Figure 1.6](#c01.xhtml_c1-fig-0006) illustrates the exact failure time of three different parts. The advantage of the exact failure time is to obtain accurate information of when the components fail. The limitation of the exact failure time is time-consuming and often requires the cost of setting up measurement devices.

![](Images/c01f006.png)

[**Figure 1.6**](#c01.xhtml_rc1-fig-0006) Description of the exact failure time.

#### 1.2.3.2 Censored Failure Time

The censored failure time indicates that the exact failure time of the components is unknown or not observed during the test. Given the nature of highly reliable components, it is realistic and possible not to observe the failure of components during the test period. In this case, we denote this condition as a censored failure. Depending on the test methods and situations, there are three different censored failure times: right-censored failure time, left-censored failure time, and interval-censored failure time.

#### 1.2.3.3 Right-Censored Failure Time

Right-censored failure time means that the component does not fail even after the completion of the test period. [Figure 1.7](#c01.xhtml_c1-fig-0007) describes an example of right-censored failure time. At the time point the test period ends, part 2 has not failed and is still running. In this case, part 2’s exact failure time is unknown. We use the test period’s completion time as a right-censored failure time of part 2.

![](Images/c01f007.png)

[**Figure 1.7**](#c01.xhtml_rc1-fig-0007) Description of right-censored failure time.

#### 1.2.3.4 Left-Censored Failure Time

Left-censored failure time means that when the test period begins, some parts have already failed, so their exact failure time is unknown. [Figure 1.8](#c01.xhtml_c1-fig-0008) illustrates left-censored failure time. When the test period begins, it is observed that part 2 has already failed. In this case, we do not know exactly when part 2 failed.

![](Images/c01f008.png)

[**Figure 1.8**](#c01.xhtml_rc1-fig-0008) Description of left-censored failure time.

#### 1.2.3.5 Interval-Censored Failure Time

Interval-censored failure time includes the number of failures during the test period. Unlike the previous failure time categories, this failure time deals with the counting values. The advantage of this method is to obtain the data easily with minimal cost since sophisticated measurement is not needed. The drawback of this method is that the exact failure time information of each part cannot be assessed. [Figure 1.9](#c01.xhtml_c1-fig-0009) describes an example of interval-censored failure time. During the test period, we can see that three failures occurred.

![](Images/c01f009.png)

[**Figure 1.9**](#c01.xhtml_rc1-fig-0009) Description of interval-censored failure time.

#### 1.2.3.6 Minitab Practice

With Minitab, we could set up the data by indicating the censored values. For example, there were 10 components tested to observe the failures. At the end of the testing period of 45 hours, 7 components failed, but 3 components still survived as seen in [Table 1.3](#c01.xhtml_c1-tbl-0003).

| **Component** | **Time to Failure (hours)** | **Censoring** |
| --- | --- | --- |
| 1 | 5 | No |
| 2 | 8 | No |
| 3 | 15 | No |
| 4 | 32 | No |
| 5 | 38 | No |
| 6 | 42 | No |
| 7 | 43 | No |
| 8 | Unknown | Yes |
| 9 | Unknown | Yes |
| 10 | Unknown | Yes |
|  |  |  |

[**Table 1.3**](#c01.xhtml_rc1-tbl-0003) Time to failure data of 10 components.

The data set can be prepared when using Minitab as seen in [Figure 1.10](#c01.xhtml_c1-fig-0010). The censoring column is set, where 0 means non-censored value and 1 denotes the censored values. For the censored values, the end of the observation time (45 hours) can be input for the time to failure.

![](Images/c01f010.png)

[**Figure 1.10**](#c01.xhtml_rc1-fig-0010) Data set with Minitab.

#### 1.2.3.7 Python Practice

Python can be used to manage the data with different types of failure time. Here is an example of treating right-censored failure times.

The Python codes can be written using the platform of Google Colab ([https://colab.research.google.com](https://colab.research.google.com)). Here are the Python codes to manage the right-censored time data ([Figure 1.11](#c01.xhtml_c1-fig-0011)).

![](Images/c01f011.png)

[**Figure 1.11**](#c01.xhtml_rc1-fig-0011) Python codes to manage the right-censored failure time data.

**[pip install]** allows installing the library resource of [reliability] (Reid, 2022).

**[import make_right_censored_data]** will help us to manage the right-censored failure time.

We could write the failure time in the data array. The threshold is the end of testing.

Although we do not know the actual failure time of the three survived components, we could put arbitrary values exceeding the threshold to treat them as censored values.

**[print]** allows us to display the uncensored and censored data.

After running all the codes, the results will be shown on the Google Colab. The last three components’ right-censored failure time was assigned as 45 hours ([Figure 1.12](#c01.xhtml_c1-fig-0012)).

![](Images/c01f012.png)

[**Figure 1.12**](#c01.xhtml_rc1-fig-0012) Right-censored data output using Python.

### 1.2.4 The Reliability Bathtub Curve

The reliability bathtub curve is used to represent the failure rate of the component over time. The failure rate curve looks like a contour of a bathtub, thus it is called a bathtub curve. The failure rate is also called a hazard rate. This measure indicates the number of failures per unit time (e.g., hour, day, week, month, year).

In the reliability bathtub curve, there are three different shapes of failure rate curves in different life stages, as seen in [Figure 1.13](#c01.xhtml_c1-fig-0013).

*   Early life
*   Useful life
*   Wearout life

![](Images/c01f013.png)

[**Figure 1.13**](#c01.xhtml_rc1-fig-0013) The reliability bathtub curve.

#### 1.2.4.1 Early Life

In the early life stage, a high failure rate is expected at the beginning of product use. It is also called infant mortality. There is a rapidly decreasing pattern of the failure rate over time because defective items are investigated and continuously discarded at this stage. The burn-in tests in electronic parts can be performed in this early life stage. This stage would not be desirable to customers due to the high failure rate. It would substantially increase customer dissatisfaction and also increase warranty expense for the manufacturer.

Here are some possible causes of failures in the early life stage.

*   Manufacturing defects
*   Assembly errors
*   Poor quality control
*   Poor workmanship

Here are some possible improvement actions in this stage.

*   Improved quality control
*   Accelerated stress testing

#### 1.2.4.2 Useful Life

In the useful life stage, a low and constant failure rate over time is expected. In other words, the failure rate is not affected by time. This stage could be ideal for shipping a product to customers. In this stage, random failures mainly occur. The design goal is to maintain the failure rate as low as possible throughout the time period.

Here are some possible causes of failures in the useful life stage.

*   Environment
*   Human errors
*   Random excessive loads

Here are some possible improvement actions in this stage.

*   High strength redundancy
*   Robust design

#### 1.2.4.3 Wearout Life

In the wearout life stage, the failure rate is continuously rising over time and is primarily related to aging or degradation of components. The failure rate is highly influenced by time, and cumulative effects are a main concern.

Here are some possible causes of failures in the wearout life stage.

*   Fatigue
*   Corrosion
*   Aging
*   Friction

Here are some possible improvement actions in this stage.

*   Preventive maintenance
*   Replacement
*   Robust material

#### 1.2.4.4 Python Practice

Python can be used to display the reliability bathtub curve. Google Colab ([https://colab.research.google.com](https://colab.research.google.com)) can be utilized to run the Python codes.

**[pip install reliability]** would install the library resource of the reliability package.

**[matlpotlib]** can also be installed to generate various visualizations.

**[reliability.Distributions]** source can be used to generate several lifetime distributions. These distributions will be discussed later.

**[matplotlib.pyplot]** and **[numpy]** can be used to deal with the data in a specific array, and generate the plots.

**[np.linspace]** determines the start, end, and interval of the data range.

**[Weibull_Distribution]** with specific parameters can be used to construct the plot of the early stage (infant_mortality).

**[Exponential_Distribution]** with a specific parameter is used to construct the plot of the useful life stage (random_failures).

**[Lognormal_Distribution]** with specific parameters is used to construct the plot of the wearout life stage.

[Figure 1.14](#c01.xhtml_c1-fig-0014) shows the Python codes used to construct the reliability bathtub curve.

![](Images/c01f014.png)

[**Figure 1.14**](#c01.xhtml_rc1-fig-0014) Python codes used to construct the reliability bathtub curve.

After running all codes, the reliability bathtub curve can be created, as shown in [Figure 1.15](#c01.xhtml_c1-fig-0015).

![](Images/c01f015.png)

[**Figure 1.15**](#c01.xhtml_rc1-fig-0015) The reliability bathtub curve with Python.

## 1.3 Summary

*   With the development of modern and complex technologies, the necessity of the reliability field can be felt more acutely.
*   The need for reliability was highlighted during World War II.
*   Reliability is the probability that a system or product will perform the expected function in a specific environment over a specific period of time.
*   Failure is the inability of a system or component to perform its required functions within specified performance requirements.
*   There are many different causes of failure, such as overstress, variation, and wearout.
*   The failure time can be categorized into different types depending on the test methods and conditions, including exact failure time, right-censored failure time, left-censored failure time, and interval-censored failure time.
*   In the reliability bathtub curve, there are three different shapes of failure rate curves in different life stages including early life, useful life, and wearout life.

### Exercises

1.  **1** Determine the proper type of failure time for each of the following cases.
    *   An engineer inspects the components every 10 hours and records the number of failures in each interval.
    *   The reliability engineer started the inspection of 10 capacitors. In the beginning, it was found that 1 capacitor had already failed.
    *   An engineer tested 100 fans for 500 hours. At the end of the test period, 98 fans’ exact failure times were obtained. However, 2 fans still survived.
2.  **2** Explore some cases of big failures in the past. Investigate the potential causes of the failures.
3.  **3** Investigate the process of a burn-in test on electronic parts.
4.  **4** Find three small failures in our daily lives. Investigate the possible causes of these failures, and suggest improvement actions.
5.  **5** Compare the characteristics of failure rate across different stages of the reliability bathtub curve.

## Reference

1.  Reid, M. (2022). Reliability—a Python library for reliability engineering (Version 0.8.1) [Computer software]. Zenodo. Available at: [https://doi.org/10.5281/ZENODO.3938000](https://doi.org/10.5281/ZENODO.3938000) [Accessed 06/27/2022].

# 2
Basic Concepts of Probability

## Chapter Overview and Learning Objectives

*   To understand the fundamental concepts of probability.
*   To understand the differences between various probability rules.
*   To apply the probability rules to reliability examples.
*   To learn the required assumptions of the probability rules.

## 2.1 Probability

Probability is a ratio of specific outcomes to total possible outcomes. In our daily lives, we hear from the news about the chance of rainfall, which could be an example of probability. The equation for probability is shown here.

![upper P left-parenthesis normal upper A right-parenthesis equals StartFraction n Over upper N EndFraction](Images/c02_0001.png) (2.1)

The *n* indicates the number of elements in events. The *N* denotes the number of elements in the sample space. Thus, *P*(A) means the probability of obtaining an outcome A. Probability is always ranged between 0 and 1 (Equation 2.2). If *P*(A) = 0, the event cannot occur. If *P*(A) = 1, a sure event is expected.

![0 less-than-or-equal-to upper P left-parenthesis normal upper A right-parenthesis less-than-or-equal-to 1](Images/c02_0002.png) (2.2)

**Example 2.1** If you flip a coin, what are the possible outcomes? If you are interested in seeing a tail, what is the probability?

**Answer:**

Possible outcomes = {Head, Tail}.

![upper P left-parenthesis normal upper T normal a normal i normal l right-parenthesis equals one-half](Images/c02_0003.png)

### 2.1.1 The Importance of Probability in Reliability

The probability concept can be effectively applied to the field of reliability. Quantitative estimation of the chance of failure of components or systems could be useful information. Not only can we estimate the probability of a single component, but we can also use probability to estimate the entire system’s reliability. Probability concepts such as joint probability and union probability can be used to understand the whole system’s chance of failure or survival.

**Example 2.2** What is the chance of seeing two defective components when you inspect three components?

**Answer:**

Let’s denote that D = defective component, and G = good component.

The sample space is {DDD, DGD, DDG, GDD, DGG, GDG, GGD, GGG}.

Event A is getting exactly two defective components: {DGD, DDG, GDD}.

![upper P left-parenthesis normal upper A right-parenthesis equals three-eighths](Images/c02_0004.png)

## 2.2 Joint Probability with Independence

Joint probability is the probability of multiple events occurring simultaneously. In the Venn diagram, it can be an interaction of multiple events as seen in [Figure 2.1](#c02.xhtml_c2-fig-0001). For two events, it can be written as *P*(A∩B) or *P*(A and B).

![](Images/c02f001.png)

[**Figure 2.1**](#c02.xhtml_rc2-fig-0001) Joint probability.

If multiple events are independent of each other, the multiplication rule can be applied. The probability of each independent event can be simply multiplied together. Equation 2.3 shows the joint probability of two independent events.

![upper P left-parenthesis AB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis upper P left-parenthesis normal upper B right-parenthesis](Images/c02_0005.png) (2.3)

**Example 2.3** In a manufacturing plant, there are two main machines. For machine A, the probability of producing a defective part is 0.03\. For machine B, the probability of seeing a defective part is 0.05\. The two machines are independently operating. What is the probability that both machines will produce defective parts simultaneously?

**Answer:**

Event A = a defective part from machine A

Event B = a defective part from machine B

![upper P left-parenthesis AB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis upper P left-parenthesis normal upper B right-parenthesis equals 0.03 times 0.05 equals 0.0015](Images/c02_0006.png)

## 2.3 Union Probability

Union probability is the probability that either of multiple events may occur. For two events, it can be written as *P*(A∪B) or *P*(A or B). In a Venn diagram, it can be a whole area of multiple events as seen in [Figure 2.2](#c02.xhtml_c2-fig-0002).

![](Images/c02f002.png)

[**Figure 2.2**](#c02.xhtml_rc2-fig-0002) Union probability.

The equation of the union probability of two events is shown here.

![upper P left-parenthesis AUB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis plus upper P left-parenthesis normal upper B right-parenthesis minus upper P left-parenthesis AB right-parenthesis](Images/c02_0007.png) (2.4)

**Example 2.4** In a manufacturing plant, there are two main machines. For machine A, the probability of producing a defective part is 0.03\. For machine B, the probability of seeing a defective part is 0.05\. The probability that both machines produce defective parts simultaneously is 0.0015\. What is the probability that machine A or machine B will produce a defective part?

**Answer:**

Event A = a defective part from machine A

Event B = a defective part from machine B

![upper P left-parenthesis AUB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis plus upper P left-parenthesis normal upper B right-parenthesis minus upper P left-parenthesis AB right-parenthesis equals 0.03 plus 0.05 minus 0.0015 equals 0.0785](Images/c02_0008.png)

## 2.4 Conditional Probability

Conditional probability is the probability of an event given that another event has occurred. For example, *P*(A|B) is a probability of event A given that event B has occurred. The equation can be written as seen here.

![upper P left-parenthesis upper A vertical-bar upper B right-parenthesis equals StartFraction upper P left-parenthesis normal upper A intersection Superscript zero width space Baseline normal upper B right-parenthesis Over upper P left-parenthesis upper B right-parenthesis EndFraction](Images/c02_0009.png) (2.5)

For the reverse condition, *P*(B|A), the equation can be written as seen here.

![upper P left-parenthesis upper B vertical-bar upper A right-parenthesis equals StartFraction upper P left-parenthesis normal upper A intersection Superscript zero width space Baseline upper B right-parenthesis Over upper P left-parenthesis upper A right-parenthesis EndFraction](Images/c02_0010.png) (2.6)

**Example 2.5** In a group of 100 defective mobile phone cover glass pieces, 40 pieces have scratch issues, 30 pieces have angle cutting issues, and 20 pieces have both scratch and angle cutting issues. If a defective phone cover glass piece, chosen at random, has a scratch issue, what is the probability that the item also has an angle cutting issue?

**Answer:**

Event A = scratch issue

Event B = angle cutting issue

![upper P left-parenthesis upper B vertical-bar upper A right-parenthesis equals StartFraction upper P left-parenthesis upper A intersection Superscript zero width space Baseline upper B right-parenthesis Over upper P left-parenthesis upper A right-parenthesis EndFraction equals StartStartFraction StartFraction 20 Over 100 EndFraction OverOver StartFraction 40 Over 100 EndFraction EndEndFraction equals 0.5](Images/c02_0011.png)

## 2.5 Joint Probability with Dependence

If multiple events are dependent on each other, the joint probability can be calculated by considering the conditional probability:

![upper P left-parenthesis AB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis upper P left-parenthesis normal upper B vertical-bar normal upper A right-parenthesis](Images/c02_0012.png)

or

![upper P left-parenthesis AB right-parenthesis equals upper P left-parenthesis normal upper B right-parenthesis upper P left-parenthesis normal upper A vertical-bar normal upper B right-parenthesis](Images/c02_0013.png) (2.7)

**Example 2.6** In a manufacturing plant, there are two main machines. For machine A, the probability of producing a defective part is 0.03\. For machine B, the probability of seeing a defective part is 0.05\. The two machines are dependent on each other. For example, if machine A produces a defective part, the probability of seeing a defective part from machine B is 0.06\. What is the probability that both machines will produce defective parts simultaneously?

**Answer:**

Event A = a defective part from machine A

Event B = a defective part from machine B

![upper P left-parenthesis AB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis upper P left-parenthesis upper B vertical-bar upper A right-parenthesis equals 0.03 times 0.06 equals 0.0018](Images/c02_0014.png)

## 2.6 Mutually Exclusive Events

If multiple events cannot occur simultaneously, they are called mutually exclusive events. For example, if we toss a coin, the upside coin can be either a head or a tail but not both. As seen in [Figure 2.3](#c02.xhtml_c2-fig-0003), there is no intersection between events A and B. Thus, the joint probability, *P*(AB), is 0\. The union probability can be written as

![upper P left-parenthesis AUB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis plus upper P left-parenthesis normal upper B right-parenthesis](Images/c02_0015.png) (2.8)![](Images/c02f003.png)

[**Figure 2.3**](#c02.xhtml_rc2-fig-0003) Mutually exclusive events.

**Example 2.7** In a group of 100 defective mobile phone cover glass pieces, 40 pieces have scratch issues, and 30 pieces have angle cutting issues. These two issues cannot happen together in one piece. What is the probability that a mobile phone cover glass piece has a scratch issue or an angle cutting issue?

**Answer:**

Event A = scratch issue

Event B = angle cutting issue

![upper P left-parenthesis AUB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis plus upper P left-parenthesis normal upper B right-parenthesis equals StartFraction 40 Over 100 EndFraction plus StartFraction 30 Over 100 EndFraction equals 0.7](Images/c02_0016.png)

## 2.7 Complement Rule

If multiple events are exhaustive, at least one event must occur. This meets the complement rule as seen in [Figure 2.4](#c02.xhtml_c2-fig-0004). With the complement rule, the union probability can be written as

![](Images/c02f004.png)

[**Figure 2.4**](#c02.xhtml_rc2-fig-0004) Complement rule.

![upper P left-parenthesis AUB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis plus upper P left-parenthesis normal upper B right-parenthesis equals 1](Images/c02_0017.png) (2.9)

This rule can be applied to reliability. A component may either fail or survive. In this exhaustive condition, the probability of failure can be written as

![upper P left-parenthesis Failure right-parenthesis equals 1 minus upper P left-parenthesis Survival right-parenthesis](Images/c02_0018.png) (2.10)

## 2.8 Total Probability

The total probability rule is to find a probability of an event by summing up the probability of distinct parts. In [Figure 2.5](#c02.xhtml_c2-fig-0005), if we are interested in calculating the probability of event C, the total probability rule can be considered. The formula could be written as

![upper P left-parenthesis normal upper C right-parenthesis equals upper P left-parenthesis CA right-parenthesis plus upper P left-parenthesis CB right-parenthesis equals upper P left-parenthesis normal upper A right-parenthesis upper P left-parenthesis upper C vertical-bar normal upper A right-parenthesis plus upper P left-parenthesis normal upper B right-parenthesis upper P left-parenthesis normal upper C vertical-bar normal upper B right-parenthesis](Images/c02_0019.png) (2.11)![](Images/c02f005.png)

[**Figure 2.5**](#c02.xhtml_rc2-fig-0005) Total probability.

In order to use the total probability rule, there are required assumptions. Based on [Figure 2.5](#c02.xhtml_c2-fig-0005), the situation needs to meet the following:

![left-parenthesis upper A union upper B right-parenthesis equals 1](Images/c02_0020.png)![upper P left-parenthesis upper A intersection upper B right-parenthesis equals 0](Images/c02_0021.png) (2.12)

**Example 2.8** Three different products were produced in a manufacturing plant. Product A accounted for 60% of total products, product B was 30% of the total, and product C was 10%. Within the product A group, 10% failed, and products B and C groups had failure portions of 15% and 5%, respectively. If a product in the plant is randomly selected, what is the probability of it being a failed product?

**Answer:**

Event A = product A

Event B = product B

Event C = product C

Event F = failed product

![upper P left-parenthesis upper A right-parenthesis equals 0.6 comma upper P left-parenthesis upper B right-parenthesis equals 0.3 comma upper P left-parenthesis upper C right-parenthesis equals 0.1](Images/c02_0022.png)![upper P left-parenthesis upper F vertical-bar upper A right-parenthesis equals 0.1 comma upper P left-parenthesis upper F vertical-bar upper B right-parenthesis equals 0.15 comma upper P left-parenthesis upper F vertical-bar upper C right-parenthesis equals 0.05](Images/c02_0023.png)![upper P left-parenthesis upper F right-parenthesis equals upper P left-parenthesis upper A upper F right-parenthesis plus upper P left-parenthesis upper B upper F right-parenthesis plus upper P left-parenthesis upper C upper F right-parenthesis equals upper P left-parenthesis upper A right-parenthesis upper P left-parenthesis upper F vertical-bar upper A right-parenthesis plus upper P left-parenthesis upper B right-parenthesis upper P left-parenthesis upper F vertical-bar upper B right-parenthesis plus upper P left-parenthesis upper C right-parenthesis upper P left-parenthesis upper F vertical-bar upper C right-parenthesis equals 0.6 times 0.1 plus 0.3 times 0.15 plus 0.1 times 0.05 equals 0.11](Images/c02_0024.png)

## 2.9 Bayes’ Rule

Bayes’ rule (also known as Bayes’ theorem) is used to calculate the conditional probability based on prior knowledge of the conditions that could be related to the event. For instance, if we already know *P*(B | A), can we determine *P*(A | B)?

The rule can be written as

![upper P left-parenthesis normal upper A vertical-bar normal upper B right-parenthesis equals StartFraction upper P left-parenthesis upper A upper B right-parenthesis Over upper P left-parenthesis normal upper B right-parenthesis EndFraction equals StartFraction upper P left-parenthesis normal upper A right-parenthesis upper P left-parenthesis upper B vertical-bar normal upper A right-parenthesis Over upper P left-parenthesis normal upper B right-parenthesis EndFraction](Images/c02_0025.png) (2.13)

If we know the probability of event B, the total probability rule can be applied.

![upper P left-parenthesis upper A vertical-bar upper B right-parenthesis equals StartFraction upper P left-parenthesis upper A right-parenthesis upper P left-parenthesis upper B vertical-bar upper A right-parenthesis Over upper P left-parenthesis upper A right-parenthesis upper P left-parenthesis upper B vertical-bar upper A right-parenthesis plus upper P left-parenthesis upper A prime right-parenthesis upper P left-parenthesis upper B vertical-bar upper A prime right-parenthesis EndFraction](Images/c02_0026.png) (2.14)

**Example 2.9** Three different products were produced in the manufacturing plant. Product A accounted for 60% of the total products, product B was 30% of the total, and product C was 10%. Within the product A group, 10% failed, and products B and C groups had failure portions of 15% and 5%, respectively. If a component fails, what is the probability that it is related to product A?

**Answer:**

Event A = product A

Event B = product B

Event C = product C

Event F = failed product

![upper P left-parenthesis normal upper A right-parenthesis equals 0.6 comma upper P left-parenthesis normal upper B right-parenthesis equals 0.3 comma upper P left-parenthesis upper C right-parenthesis equals 0.1](Images/c02_0027.png)![upper P left-parenthesis normal upper F vertical-bar normal upper A right-parenthesis equals 0.1 comma upper P left-parenthesis upper F vertical-bar upper B right-parenthesis equals 0.15 comma upper P left-parenthesis normal upper F vertical-bar normal upper C right-parenthesis equals 0.05](Images/c02_0028.png)![upper P left-parenthesis upper F right-parenthesis equals upper P left-parenthesis upper A upper F right-parenthesis plus upper P left-parenthesis upper B upper F right-parenthesis plus upper P left-parenthesis upper C upper F right-parenthesis equals upper P left-parenthesis upper A right-parenthesis upper P left-parenthesis upper F vertical-bar upper A right-parenthesis plus upper P left-parenthesis upper B right-parenthesis upper P left-parenthesis upper F vertical-bar upper B right-parenthesis plus upper P left-parenthesis upper C right-parenthesis upper P left-parenthesis upper F vertical-bar upper C right-parenthesis equals 0.6 times 0.1 plus 0.3 times 0.15 plus 0.1 times 0.05 equals 0.11](Images/c02_0029.png)![upper P left-parenthesis upper A vertical-bar upper F right-parenthesis equals StartFraction upper P left-parenthesis upper F vertical-bar upper A right-parenthesis upper P left-parenthesis upper A right-parenthesis Over upper P left-parenthesis upper F right-parenthesis EndFraction equals StartFraction 0.1 times 0.6 Over 0.11 EndFraction equals 0.545](Images/c02_0030.png)

## 2.10 Summary

*   Probability is a ratio of specific outcomes to total possible outcomes.
*   Joint probability is the probability of multiple events occurring simultaneously.
*   Union probability is the probability that either of multiple events may occur.
*   Conditional probability is the probability of an event given that another event has occurred.
*   If multiple events are dependent on each other, the joint probability can be calculated by considering the conditional probability.
*   If multiple events cannot occur simultaneously, they are called mutually exclusive events.
*   If multiple events are exhaustive, at least one event must occur. This meets the complement rule.
*   The total probability rule says that we find a probability of an event by summing up the probability of the distinct parts.
*   Bayes’ rule is used to calculate the conditional probability based on prior knowledge of the conditions that could be related to the event.

### Exercises

1.  **1** An inspection is regularly performed in a tire factory before shipping a product to customers. The total number of tires in a stack is 52\. It is empirically known that the number of defective tires is 3\. What is the probability of finding a defective tire from a tire stack?
2.  **2** Describe the required assumptions under the total probability rule.
3.  **3** Explain the formula of joint probability when multiple events are independent of each other.
4.  **4** Suppose that an assembly company has just completed the production of 100 parts. However, 10 of the parts were found defective. The first part out of the 100 was picked randomly, and set aside. The second part was selected randomly. What is the probability that both picked parts are defective?
5.  **5** Company A sells three brands of washing machines: brand A, brand B, and brand C. Of the machines they sell, 25% are brand A, 50% are brand B, and 25% are brand C. Based on past experience, the company’s reliability engineers expect that the brand A machines will need service repairs with probability 0.1, brand B machines with probability 0.15, and brand C machines with probability 0.2\. Find the overall probability that a customer will need service repairs on the washing machine they purchased.

# 3
Lifetime Distributions

## Chapter Overview and Learning Objectives

To understand the basic concepts of the probability distributions.

*   To learn the discrete and continuous probability distributions.
*   To apply the probability distributions to the reliability concepts.
*   To understand the fundamental concepts of the failure rate.
*   To learn parameters and failure characteristics of various distributions, including exponential, Weibull, normal, and lognormal distributions.
*   To apply Excel, Minitab, and Python functions to efficiently calculate the values related to the probability distributions.

## 3.1 Probability Distributions

The probability distribution gives the probabilities of occurrences of different possible outcomes. [Figure 3.1](#c03.xhtml_c3-fig-0001) shows the probability distribution of the number of cars sold per day. The highest probability is to sell three cars per day, and the lowest probability is to sell five cars per day.

![](Images/c03f001.png)

[**Figure 3.1**](#c03.xhtml_rc3-fig-0001) Probability distribution of the number of cars sold per day.

### 3.1.1 Random Variables

A random variable is an outcome from a random experiment. These values could vary depending on the results of a random experiment. The random variable can be categorized into discrete and continuous variables.

*   Discrete random variable

    A discrete random variable accounts for countable values or distinct values. A finite number of distinct values is expected. Examples include:

    *   – Number of defective items in a lot
    *   – Number of good products sold to customers
    *   – Number of errors in a software program
*   Continuous random variable

    A continuous random variable could take infinitely many values. It is typically obtained from a measurement. Examples include:

    *   – The time to failure of a product
    *   – The length of a part
    *   – The weight of a component

## 3.2 Discrete Probability Distribution

A discrete probability distribution accounts for discrete random variables that have probability values at discrete points.

*   Probability mass function (PMF)

    A probability mass function shows the magnitude of the probability of each discrete point.

*   Cumulative distribution function (CDF)

    A cumulative distribution function is the probability that a random variable (*X*) will take a value less than or equal to a certain value (*x*).

**Example 3.1** The number of defective items at a plant is a random variable (*X*). The probability distribution for *X* is summarized in [Table 3.1](#c03.xhtml_c3-tbl-0001) as a probability mass function (PMF). Create a table showing a cumulative distribution function (CDF).

| ***X*** | ***P*(*X*)** |
| --- | --- |
| 0 | 0.3 |
| 1 | 0.2 |
| 2 | 0.2 |
| 3 | 0.2 |
| 4 | 0.1 |
|  |  |

[**Table 3.1**](#c03.xhtml_rc3-tbl-0001) A probability mass function of the number of defective items (*X* ).

**Answer:**

| ***X*** | ***P*(*X* ≤ *x*)** |
| --- | --- |
| 0 | *P*(*X* ≤ 0) = 0.3 |
| 1 | *P*(*X* ≤ 1) = 0.5 |
| 2 | *P*(*X* ≤ 2) = 0.7 |
| 3 | *P*(*X* ≤ 3) = 0.9 |
| 4 | *P*(*X* ≤ 4) = 1.0 |
|  |  |

**Example 3.2** The number of defective items at a plant is a random variable (*X*). The probability distribution for *X* is summarized in [Table 3.2](#c03.xhtml_c3-tbl-0002).

[**Table 3.2**](#c03.xhtml_rc3-tbl-0002) The probability distribution for *X.*

| ***X*** | ***P*(*X*)** |
| --- | --- |
| 0 | 0.3 |
| 1 | 0.2 |
| 2 | 0.2 |
| 3 | 0.2 |
| 4 | 0.1 |
|  |  |

Find the probability of:

1.  Exactly 3 defective items
2.  At least 1 defective item
3.  At most 2 defective items

**Answer:**

1.  Exactly 3 defective items![upper P left-parenthesis upper X equals 3 right-parenthesis equals 0.2](Images/c03_0001.png)
2.  At least 1 defective item

    ![upper P left-parenthesis upper X greater-than-or-equal-to 1 right-parenthesis equals 0.2 plus 0.2 plus 0.2 plus 0.1 equals 0.7](Images/c03_0002.png)

    Or

    ![1 minus upper P left-parenthesis upper X less-than 1 right-parenthesis equals 1 minus 0.3 equals 0.7](Images/c03_0003.png)
3.  At most 2 defective items![upper P left-parenthesis upper X less-than-or-equal-to 2 right-parenthesis equals 0.4 plus 0.2 plus 0.2 equals 0.8](Images/c03_0004.png)

## 3.3 Continuous Probability Distribution

A continuous probability distribution shows the probabilities that are areas under the curve (integrals). Because infinite values can be assumed for a random variable, the probability of a random variable on any particular value is zero. Instead, the probabilities are provided for a range of values.

*   Probability density function (PDF)

    The probability density function is a derivative of the cumulative distribution function. It shows the random variable’s (*X*’s) probability within a range of values.

    ![upper P left-parenthesis a less-than-or-equal-to upper X less-than-or-equal-to b right-parenthesis equals integral Subscript a Superscript b Baseline f left-parenthesis x right-parenthesis d x](Images/c03_0005.png) (3.1)
*   Cumulative distribution function (CDF)

    The cumulative distribution function provides the probability of the random variable at a value less than or equal to a certain value.

    ![upper F left-parenthesis x right-parenthesis equals upper P left-parenthesis upper X less-than-or-equal-to a right-parenthesis equals integral Subscript 0 Superscript a Baseline f left-parenthesis x right-parenthesis d x](Images/c03_0006.png) (3.2)

    The total area under the probability density function is 1.

    ![integral Subscript negative infinity Superscript plus infinity Baseline f left-parenthesis x right-parenthesis d x equals 1](Images/c03_0007.png) (3.3)

    Since *P*(*X* = *x*) is zero, various ranges can be expressed as:

    ![upper P left-parenthesis a less-than upper X less-than b right-parenthesis equals upper P left-parenthesis a less-than-or-equal-to upper X less-than b right-parenthesis equals upper P left-parenthesis a less-than upper X less-than-or-equal-to b right-parenthesis equals upper P left-parenthesis a less-than-or-equal-to upper X less-than-or-equal-to b right-parenthesis](Images/c03_0008.png) (3.4)

### 3.3.1 Reliability Concepts

A continuous probability distribution can be applied to reliability. A random variable commonly used is **time to failure**. [Figure 3.2](#c03.xhtml_c3-fig-0002) shows the probability density function of the time to failure.

![](Images/c03f002.png)

[**Figure 3.2**](#c03.xhtml_rc3-fig-0002) The probability density function of the time to failure.

The cumulative distribution function can be written as:

![upper F left-parenthesis t right-parenthesis equals upper P left-parenthesis upper X less-than-or-equal-to t right-parenthesis equals integral Subscript 0 Superscript t Baseline f left-parenthesis x right-parenthesis d x](Images/c03_0009.png) (3.5)

This indicates the probability that a randomly selected component would fail by *t* (hours, week, years, or etc.). It can also be interpreted that a portion of all components in the population would fail by *t*.

Based on [Figure 3.2](#c03.xhtml_c3-fig-0002), the probability of the failure in a certain interval of time could be written as:

![upper F left-parenthesis t 2 right-parenthesis minus upper F left-parenthesis t 1 right-parenthesis equals upper P left-parenthesis upper X less-than-or-equal-to t 2 right-parenthesis minus upper P left-parenthesis upper X less-than-or-equal-to t 1 right-parenthesis equals integral Subscript t 1 Superscript t 2 Baseline f left-parenthesis x right-parenthesis d x](Images/c03_0010.png) (3.6)

This indicates the probability that a component would survive to *t* [1] but fail by *t* [2]. It could also be interpreted that a portion of the population would fail in that interval.

The reliability or survival function can be considered using the continuous probability distribution.

![upper R left-parenthesis t right-parenthesis equals 1 minus upper F left-parenthesis t right-parenthesis equals 1 minus upper P left-parenthesis upper X less-than-or-equal-to t right-parenthesis equals upper P left-parenthesis upper X ampersand gt semicolon t right-parenthesis equals integral Subscript t Superscript infinity Baseline f left-parenthesis x right-parenthesis d x](Images/c03_0011.png) (3.7)

This indicates the probability that a randomly selected part would still operate after *t*. It can also be interpreted that a portion of components in the population would survive to at least *t*.

Several characteristics would be expected for the reliability function. If *t* is zero, the probability of survival should be expected to be 1.

![upper R left-parenthesis 0 right-parenthesis equals 1](Images/c03_0012.png) (3.8)

In contrast, if *t* is approaching infinity, the probability of survival would be zero.

![limit Underscript t right-arrow infinity Endscripts upper R left-parenthesis t right-parenthesis equals 0](Images/c03_0013.png) (3.9)

As time goes by, the probability of survival would be constant or decrease.

![upper R left-parenthesis t 1 right-parenthesis greater-than-or-equal-to upper R left-parenthesis t 2 right-parenthesis](Images/c03_0014.png)![t 1 less-than t 2](Images/c03_0015.png) (3.10)

**Example 3.3** The life distribution of a lightbulb is empirically known from the reliability engineering department. They determined the cumulative distribution function:

![upper P left-parenthesis upper X less-than-or-equal-to t right-parenthesis equals upper F left-parenthesis t right-parenthesis equals 1 minus left-parenthesis 1 plus 0.005 times t right-parenthesis Superscript negative 1](Images/c03_0016.png)

1.  What is the probability that a bulb will fail by 500 hours?
2.  What proportion of bulbs will survive more than 1000 hours?
3.  What proportion of bulbs will last more than 1000 hours but fail by 1500 hours?

**Answer:**

1.  What is the probability that a bulb will fail by 500 hours?![upper P left-parenthesis upper X less-than-or-equal-to 500 right-parenthesis equals upper F left-parenthesis 500 right-parenthesis equals 1 minus left-parenthesis 1 plus 0.005 times 500 right-parenthesis Superscript negative 1 Baseline equals 0.714](Images/c03_0017.png)
2.  What proportion of bulbs will survive more than 1000 hours?![upper P left-parenthesis upper X ampersand gt semicolon 1000 right-parenthesis equals 1 minus upper F left-parenthesis 1000 right-parenthesis equals left-parenthesis 1 plus 0.005 times 1000 right-parenthesis Superscript negative 1 Baseline equals 0.167](Images/c03_0018.png)
3.  What proportion of bulbs will last more than 1000 hours but fail by 1500 hours?![StartLayout 1st Row upper P left-parenthesis 1000 less-than upper X less-than-or-equal-to 1500 right-parenthesis equals upper F left-parenthesis 1500 right-parenthesis minus upper F left-parenthesis 1000 right-parenthesis 2nd Row equals left-bracket 1 minus left-parenthesis 1 plus 0.005 times 1500 right-parenthesis Superscript negative 1 Baseline right-bracket minus left-bracket 1 minus left-parenthesis 1 plus 0.005 times 1000 right-parenthesis Superscript negative 1 Baseline right-bracket equals 0.049 EndLayout](Images/c03_0019.png)

### 3.3.2 Failure Rate

The failure rate (or hazard rate) is the number of failures per unit of time. The failure rate concept was used to describe the reliability bathtub curve. The conditional probability rules can be applied to describe the failure rate.

![upper P left-parenthesis normal upper B vertical-bar normal upper A right-parenthesis equals StartFraction upper P left-parenthesis normal upper A normal upper B right-parenthesis Over upper P left-parenthesis normal upper A right-parenthesis EndFraction](Images/c03_0020.png)![upper P left-parenthesis fail in next normal upper Delta t vertical-bar survive to time t right-parenthesis equals StartFraction upper F left-parenthesis t plus normal upper Delta t right-parenthesis minus upper F left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis EndFraction](Images/c03_0021.png) (3.11)

Equation 3.11 indicates a probability that a component would fail in the next unit of time given it has survived for *t*. We divide this conditional probability by ![normal upper Delta t](Images/c03_0022.png)  to convert it to a failure rate.

![StartFraction upper F left-parenthesis t plus normal upper Delta t right-parenthesis minus upper F left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis normal upper Delta t EndFraction](Images/c03_0023.png) (3.12)

If we assume that ![normal upper Delta t](Images/c03_0024.png)  would approach zero, the result would be this equation.

![upper F prime left-parenthesis t right-parenthesis equals limit Underscript normal upper Delta t right-arrow 0 Endscripts StartFraction upper F left-parenthesis t plus normal upper Delta t right-parenthesis minus upper F left-parenthesis t right-parenthesis Over normal upper Delta t EndFraction](Images/c03_0025.png)![StartFraction upper F left-parenthesis t plus normal upper Delta t right-parenthesis minus upper F left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis normal upper Delta t EndFraction equals StartFraction upper F prime left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis EndFraction equals StartFraction f left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis EndFraction](Images/c03_0026.png)![h left-parenthesis t right-parenthesis equals StartFraction f left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis EndFraction equals StartFraction f left-parenthesis t right-parenthesis Over 1 minus upper F left-parenthesis t right-parenthesis EndFraction](Images/c03_0027.png) (3.13)

Failure rates per hour unit are often very small numbers to interpret. There are two common units used for the failure rate.

*   Percent per thousand hours (%/K):

    It indicates a rate of failure for every 100 items operating for 1000 hours.

*   Fails in Time (FIT):

    It shows a rate of failure for 10⁹ operating hours.

**Example 3.4** There is a constant failure rate of 0.1 after year 2\. Based on this information, fill out [Table 3.3](#c03.xhtml_c3-tbl-0003).

[**Table 3.3**](#c03.xhtml_rc3-tbl-0003) The failure characteristics with a constant failure rate of 0.1 after year 2.

|  | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 |
| --- | --- | --- | --- | --- | --- |
| Number of survivals | 100 |  |  |  |  |
| Number of failures | 0 |  |  |  |  |
| Failure rate | 0 | 0.1 | 0.1 | 0.1 | 0.1 |
| Number of cumulative failures | 0 |  |  |  |  |
|  |  |  |  |  |  |

**Answer:**

|  | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 |
| --- | --- | --- | --- | --- | --- |
| Number of survivals | 100 | 90 | 81 | 73 | 66 |
| Number of failures | 0 | 10 | 9 | 8 | 7 |
| Failure rate | 0 | 0.1 | 0.1 | 0.1 | 0.1 |
| Number of cumulative failures | 0 | 10 | 19 | 27 | 34 |
|  |  |  |  |  |  |

**Example 3.5** A life test was conducted on 1000 components. As a result, 100 items failed at between 100 and 110 hours. The number of components that survived by 100 hours was 600\. Calculate the failure rate in this group.

**Answer:**

![h left-parenthesis t right-parenthesis equals StartFraction upper F left-parenthesis t plus normal upper Delta t right-parenthesis minus upper F left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis normal upper Delta t EndFraction equals StartStartFraction StartFraction 100 Over 1000 EndFraction OverOver StartFraction 600 Over 1000 EndFraction times 10 EndEndFraction equals 0.0167 failure per hour](Images/c03_0028.png)

**Example 3.6** The life distribution of a lightbulb is empirically known from the reliability engineering department. They determined the cumulative distribution function:

![upper P left-parenthesis upper X less-than-or-equal-to t right-parenthesis equals upper F left-parenthesis t right-parenthesis equals 1 minus left-parenthesis 1 plus 0.005 times t right-parenthesis Superscript negative 1](Images/c03_0029.png)

Derive a failure rate equation, and calculate the failure rate at 500 hours in both %/K and FIT units.

**Answer:**

![f left-parenthesis t right-parenthesis equals upper F prime left-parenthesis t right-parenthesis equals 0.005 left-parenthesis 1 plus 0.005 times t right-parenthesis Superscript negative 2](Images/c03_0030.png)![h left-parenthesis t right-parenthesis equals StartFraction f left-parenthesis t right-parenthesis Over 1 minus upper F left-parenthesis t right-parenthesis EndFraction equals StartFraction 0.005 left-parenthesis 1 plus 0.005 times t right-parenthesis Superscript negative 2 Baseline Over left-parenthesis 1 plus 0.005 times t right-parenthesis Superscript negative 1 Baseline EndFraction equals 0.005 left-parenthesis 1 plus 0.005 times t right-parenthesis Superscript negative 1](Images/c03_0031.png)![h left-parenthesis 500 right-parenthesis equals 0.005 left-parenthesis 1 plus 0.005 times 500 right-parenthesis Superscript negative 1 Baseline equals 0.001429](Images/c03_0032.png)![0.001429 times 10 Superscript 5 Baseline equals 142.9 percent-sign slash normal upper K](Images/c03_0033.png)![0.001429 times 10 Superscript 9 Baseline equals 1429000 FIT s](Images/c03_0034.png)

## 3.4 Exponential Distribution

The exponential distribution is one of the widely used continuous distributions. The unique feature of the exponential distribution is that it has a constant failure rate function, which means that the failure rate is not affected by time. An exponential distribution is a simple distribution due to the ease of mathematical calculations. In the reliability field, an exponential distribution is commonly applied to high-quality integrated circuits such as diodes, transistors, resistors, and capacitors.

A single parameter model will be discussed in this book. Here is an equation of the probability density function:

![f left-parenthesis t right-parenthesis equals lamda e Superscript minus lamda t](Images/c03_0035.png)![t greater-than-or-equal-to 0 comma lamda greater-than-or-equal-to 0](Images/c03_0036.png) (3.14)

A lambda ( ![lamda](Images/c03_0037.png) ) represents a constant failure rate, and functions as a scale parameter. A variable *t* indicates a time to failure. [Figure 3.3](#c03.xhtml_c3-fig-0003) illustrates the probability density function of the exponential distribution.

![](Images/c03f003.png)

[**Figure 3.3**](#c03.xhtml_rc3-fig-0003) The probability density function of the exponential distribution.

The cumulative distribution function of the exponential distribution can be written as

![upper F left-parenthesis t right-parenthesis equals 1 minus e Superscript minus lamda t](Images/c03_0038.png)![t greater-than-or-equal-to 0 comma lamda greater-than-or-equal-to 0](Images/c03_0039.png) (3.15)

[Figure 3.4](#c03.xhtml_c3-fig-0004) illustrates the cumulative distribution function of the exponential distribution.

![](Images/c03f004.png)

[**Figure 3.4**](#c03.xhtml_rc3-fig-0004) The cumulative distribution function of the exponential distribution.

**Example 3.7** A group of diodes have a constant failure rate of 0.002 failures per hour. What is the probability that the diodes will fail by 1000 hours?

**Answer:**

![upper F left-parenthesis 1000 right-parenthesis equals 1 minus e Superscript negative 0.002 times 1000 Baseline equals 0.865](Images/c03_0040.png)

The mean time to failure (MTTF) measures the average amount of time to the failures of components. This is closely related to the lambda ( ![lamda](Images/c03_0041.png) ) parameter.

![MTTF equals StartFraction 1 Over lamda EndFraction](Images/c03_0042.png) (3.16)

**Example 3.8** Calculate the probability of failure when the time *t* reached the mean time to failure (MTTF).

**Answer:**

![upper F left-parenthesis t right-parenthesis equals 1 minus e Superscript minus lamda t](Images/c03_0043.png)![upper F left-parenthesis MTTF right-parenthesis equals 1 minus e Superscript minus lamda left-parenthesis MTTF right-parenthesis Baseline equals 1 minus e Superscript minus lamda left-parenthesis StartFraction 1 Over lamda EndFraction right-parenthesis Baseline equals 1 minus e Superscript negative 1 Baseline equals 0.632](Images/c03_0044.png)

The exponential reliability function can be written as:

![upper R left-parenthesis t right-parenthesis equals 1 minus upper F left-parenthesis t right-parenthesis equals 1 minus left-parenthesis 1 minus e Superscript minus lamda t Baseline right-parenthesis equals e Superscript minus lamda t](Images/c03_0045.png) (3.17)

[Figure 3.5](#c03.xhtml_c3-fig-0005) illustrates the exponential reliability function.

![](Images/c03f005.png)

[**Figure 3.5**](#c03.xhtml_rc3-fig-0005) Exponential reliability function.

The exponential failure rate function can be written as

![h left-parenthesis t right-parenthesis equals StartFraction f left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis EndFraction equals lamda](Images/c03_0046.png) (3.18)

This indicates that the failure rate is a constant value and is not affected by time.

The time to failure can be calculated by inverting the formula of the cumulative distribution function:

![t equals StartFraction minus ln left-parenthesis 1 minus upper F left-parenthesis t right-parenthesis right-parenthesis Over lamda EndFraction](Images/c03_0047.png) (3.19)

**Example 3.9** Transistors are known to fail related to the exponential distribution. Based on historical data, reliability engineers determined the failure rate as 0.20%/K.

1.  Calculate the MTTF.
2.  Calculate the probability that transistors will last more than 15,000 hours.
3.  Calculate the point in time that 10% of transistors will fail.

**Answer:**

1.  Calculate the MTTF.![MTTF equals StartFraction 1 Over lamda EndFraction equals StartFraction 1 Over 0.20 times 10 Superscript negative 5 Baseline EndFraction equals 500 comma 000 hours](Images/c03_0048.png)
2.  Calculate the probability that transistors will last more than 15,000 hours.![upper R left-parenthesis 15000 right-parenthesis equals e Superscript minus lamda t Baseline equals e Superscript negative 0.2 times 10 Super Superscript negative 5 Superscript times 15000 Baseline equals 0.970](Images/c03_0049.png)
3.  Calculate the point in time that 10% of transistors will fail.![t equals StartFraction minus ln left-parenthesis 1 minus upper F left-parenthesis t right-parenthesis right-parenthesis Over lamda EndFraction equals StartFraction minus ln left-parenthesis 1 minus 0.1 right-parenthesis Over 0.2 times 10 Superscript negative 5 Baseline EndFraction equals 52 comma 680 hours](Images/c03_0050.png)

### 3.4.1 Exponential Lack of Memory Property

The exponential distribution has a constant failure rate. This has a unique characteristic called the lack of memory (or memoryless) property. Since it is not affected by time, failure characteristics of components are not affected by how long the components have been operating. There are no expectations of aging, wearout, or degradation over time. These characteristics can be proved mathematically.

![upper P left-parenthesis upper T ampersand gt semicolon t 1 plus upper Delta t vertical-bar upper T ampersand gt semicolon t 1 right-parenthesis equals StartFraction upper P left-parenthesis upper T ampersand gt semicolon t 1 plus normal upper Delta t right-parenthesis Over upper P left-parenthesis upper T ampersand gt semicolon t 1 right-parenthesis EndFraction equals StartFraction upper R left-parenthesis t 1 plus normal upper Delta t right-parenthesis Over upper R left-parenthesis t 1 right-parenthesis EndFraction equals StartFraction e Superscript minus lamda left-parenthesis t 1 plus normal upper Delta t right-parenthesis Baseline Over e Superscript minus lamda t 1 Baseline EndFraction equals e Superscript minus lamda normal upper Delta t Baseline equals upper P left-parenthesis upper T ampersand gt semicolon normal upper Delta t right-parenthesis](Images/c03_0051.png) (3.20)

**Example 3.10** The failure characteristics of capacitors have an exponential distribution with a mean time to failure of 2 years.

1.  Calculate the probability that capacitors will fail by the first 0.5 year.
2.  Suppose that the capacitors survived by 1 year. Calculate the probability that capacitors will fail in the next 0.5 year.

**Answer:**

1.  Calculate the probability that capacitors will fail by the first 0.5 year.![upper P left-parenthesis upper X less-than-or-equal-to 0.5 right-parenthesis equals upper F left-parenthesis 0.5 right-parenthesis equals 1 minus e Superscript negative one-half times 0.5 Baseline equals 0.221](Images/c03_0052.png)
2.  Suppose that capacitors survived by 1 year. Given this condition, calculate the probability that the capacitors will fail in the next 0.5 year.![StartLayout 1st Row upper P left-parenthesis upper X less-than-or-equal-to 1.5 vertical-bar upper X ampersand gt semicolon 1 right-parenthesis equals StartFraction upper P left-parenthesis 1 less-than upper X less-than-or-equal-to 1.5 right-parenthesis Over upper P left-parenthesis upper X ampersand gt semicolon 1 right-parenthesis EndFraction equals StartFraction upper F left-parenthesis 1.5 right-parenthesis minus upper F left-parenthesis 1 right-parenthesis Over upper R left-parenthesis 1 right-parenthesis EndFraction equals StartFraction left-bracket 1 minus e Superscript negative one-half times 1.5 Baseline right-bracket minus left-bracket 1 minus e Superscript negative one-half times 1 Baseline right-bracket Over e Superscript negative one-half times 1 Baseline EndFraction 2nd Row zero width space equals 0.221 EndLayout](Images/c03_0053.png)

### 3.4.2 Excel Practice

The Excel functions can be used to efficiently calculate the exponential distribution.

*   EXPONDIST(t, λ, TRUE)
    *   – TRUE = cumulative distribution function
    *   – FALSE = probability density function

### 3.4.3Minitab Practice

The PDF with varying parameter values of the exponential distribution can be constructed using Minitab. Let’s assume that we want to compare four different lambda values: ![lamda equals 0.001 comma 0.002 comma 0.003 comma 0.004](Images/c03_0054.png) .

Go to Graph > Probability Distribution Plot ([Figure 3.6](#c03.xhtml_c3-fig-0006)).

![](Images/c03f006.png)

[**Figure 3.6**](#c03.xhtml_rc3-fig-0006) Probability Distribution Plot setup with Minitab.

Select [Vary Parameters] ([Figure 3.7](#c03.xhtml_c3-fig-0007)).

![](Images/c03f007.png)

[**Figure 3.7**](#c03.xhtml_rc3-fig-0007) Vary Parameters function.

Choose the [Exponential] distribution. [Scales] indicates the MTTF. If we are interested in ![lamda equals 0.001 comma 0.002 comma 0.003 comma 0.004](Images/c03_0055.png) , MTTF = 1000, 2000, 3000, and 4000 ([Figure 3.8](#c03.xhtml_c3-fig-0008)). The threshold is to shift the distribution. This can be used for the two-parameter exponential distribution. In this example, we assume there is no shift in the distribution.

![](Images/c03f008.png)

[**Figure 3.8**](#c03.xhtml_rc3-fig-0008) PDF of the exponential distribution setup.

The PDF with varying parameter values of the exponential distribution is constructed ([Figure 3.9](#c03.xhtml_c3-fig-0009)).

![](Images/c03f009.png)

[**Figure 3.9**](#c03.xhtml_rc3-fig-0009) PDF of the exponential distribution with varying parameter values.

### 3.4.4 Python Practice

If we know the parameter information of the exponential distribution, PDF, CDF, *R*(*t*), *h*(*t*), and cumulative *h*(*t*) plots can be constructed using Python. Let’s assume that ![lamda equals 0.001 period](Images/c03_0056.png)

Google Colab ([https://colab.research.google.com](https://colab.research.google.com)) can be used to run the Python codes. The Python codes used to construct the exponential distribution plots are shown in [Figure 3.10](#c03.xhtml_c3-fig-0010).

![](Images/c03f010.png)

[**Figure 3.10**](#c03.xhtml_rc3-fig-0010) Python codes used to construct the exponential distribution plots.

[pip install] would allow us to install the specific library resource. Here, we will install the reliability library for our analysis purpose.

We will also install [matplotlib] to create visualizations in Python.

There are eight different probability distributions available in [reliability.Distributions].

*   Weibull distribution
*   Exponential distribution
*   Gamma distribution
*   Normal distribution
*   Lognormal distribution
*   Loglogistic distribution
*   Gumbel distribution
*   Beta distribution

We will import [Exponential_Distribution] for our purpose.

We could assign the specific value of the parameter Lambda.

[dist.plot()] will show various reliability plots of the exponential distribution.

After running all the codes, the plots can be created as shown in [Figure 3.11](#c03.xhtml_c3-fig-0011).

![](Images/c03f011.png)

[**Figure 3.11**](#c03.xhtml_rc3-fig-0011) The exponential distribution plots with Python.

## 3.5 Weibull Distribution

The Weibull distribution was developed by Dr. Waloddi Weibull. This distribution is one of the most widely used lifetime distributions in reliability. The distribution is versatile, so it can be applied to increasing, constant, and decreasing failure rates over time.

The two-parameter model will be covered in this book. Here is an equation of the probability density function (PDF):

![f left-parenthesis t right-parenthesis equals StartFraction beta Over t EndFraction left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Superscript beta Baseline e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta](Images/c03_0057.png)![where f left-parenthesis t right-parenthesis greater-than-or-equal-to 0 comma t greater-than-or-equal-to 0 comma beta ampersand gt semicolon 0 comma alpha ampersand gt semicolon 0](Images/c03_0058.png) (3.21)

The *t* means the time to failure, and ![beta](Images/c03_0059.png)  denotes the shape parameter. The  ![alpha](Images/c03_0060.png)  is called a characteristic life, and functions as a scale parameter.

For the scale parameter, ![alpha](Images/c03_0061.png) , it affects both mean and spread of the curve. If  ![alpha](Images/c03_0062.png)  is increased, a distribution gets stretched out to the right, and its height decreases as seen in [Figure 3.14](#c03.xhtml_c3-fig-0014).

![](Images/c03f014.png)

[**Figure 3.14**](#c03.xhtml_rc3-fig-0014) Weibull probability density function with varying scale parameters.

The equation of the Weibull cumulative distribution function can be written as

![upper F left-parenthesis t right-parenthesis equals 1 minus e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta](Images/c03_0063.png) (3.22)

[Figure 3.15](#c03.xhtml_c3-fig-0015) illustrates the Weibull cumulative distribution function with varying scale parameters.

![](Images/c03f015.png)

[**Figure 3.15**](#c03.xhtml_rc3-fig-0015) Weibull cumulative distribution function with varying scale parameters.

**Example 3.11** A component’s failure characteristics have a Weibull distribution with parameters ![beta](Images/c03_0064.png)  = 10 and  ![alpha](Images/c03_0065.png)  = 100 days.

1.  Calculate the probability that the component would fail by 105 days.
2.  Calculate the probability of failure between 98 and 102 days.

**Answer:**

1.  Calculate the probability that the component would fail by 105 days.![upper F left-parenthesis 105 right-parenthesis equals 1 minus e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta Baseline equals 1 minus e Superscript minus left-parenthesis StartFraction 105 Over 100 EndFraction right-parenthesis Super Superscript 10 Baseline equals 0.804](Images/c03_0066.png)
2.  Calculate the probability of failure between 98 and 102 days.![upper P left-parenthesis 98 less-than-or-equal-to upper X less-than-or-equal-to 102 right-parenthesis equals upper F left-parenthesis 102 right-parenthesis minus upper F left-parenthesis 98 right-parenthesis equals left-bracket 1 minus e Superscript minus left-parenthesis StartFraction 102 Over 100 EndFraction right-parenthesis Super Superscript 10 Superscript Baseline right-bracket minus left-bracket 1 minus e Superscript minus left-parenthesis StartFraction 98 Over 100 EndFraction right-parenthesis Super Superscript 10 Superscript Baseline right-bracket equals 0.146](Images/c03_0067.png)

For the Weibull cumulative distribution function, 63.2% of the components would fail by a characteristic life, ![alpha](Images/c03_0068.png) , regardless of different parameters of ![beta](Images/c03_0069.png) . This result can be proved mathematically.

![upper F left-parenthesis t right-parenthesis equals 1 minus e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta](Images/c03_0070.png)![upper F left-parenthesis alpha right-parenthesis equals 1 minus e Superscript minus left-parenthesis StartFraction alpha Over alpha EndFraction right-parenthesis Super Superscript beta Baseline equals 1 minus e Superscript negative 1 Baseline equals 0.632](Images/c03_0071.png) (3.23)

[Figure 3.16](#c03.xhtml_c3-fig-0016) illustrates that the Weibull cumulative distribution function reaches 0.632 by a characteristic life ( ![alpha equals 50](Images/c03_0072.png) ) regardless of different shape parameters.

![](Images/c03f016.png)

[**Figure 3.16**](#c03.xhtml_rc3-fig-0016) Weibull cumulative distribution function with varying shape parameters.

The equation of the Weibull reliability function can be written as

![upper R left-parenthesis t right-parenthesis equals 1 minus upper F left-parenthesis t right-parenthesis equals 1 minus left-parenthesis 1 minus e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta Superscript Baseline right-parenthesis equals e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta](Images/c03_0073.png) (3.24)

[Figure 3.17](#c03.xhtml_c3-fig-0017) illustrates the Weibull reliability function with varying shape parameters.

![](Images/c03f017.png)

[**Figure 3.17**](#c03.xhtml_rc3-fig-0017) Weibull reliability function with varying shape parameters.

**Example 3.12** Transistors are modeled by a Weibull distribution with ![alpha equals 2000 hours](Images/c03_0074.png)  and ![beta equals 0.5](Images/c03_0075.png) . Calculate the reliability after 4000 hours.

**Answer:**

![upper R left-parenthesis 4000 right-parenthesis equals e Superscript minus left-parenthesis StartFraction 4000 Over 2000 EndFraction right-parenthesis Super Superscript 0.5 Baseline equals 0.243](Images/c03_0076.png)

The equation of the Weibull failure rate function is

![h left-parenthesis t right-parenthesis equals StartFraction f left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis EndFraction equals StartFraction beta Over t EndFraction left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Superscript beta](Images/c03_0077.png) (3.25)

There are several characteristics of the Weibull failure rate function depending on the shape parameter values.

*   For ![beta less-than 1](Images/c03_0078.png) , a failure rate decreases over time.
*   For ![beta equals 1](Images/c03_0079.png) , there is a constant failure rate as an exponential distribution.![h left-parenthesis t right-parenthesis equals StartFraction beta Over t EndFraction left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Superscript beta Baseline equals StartFraction 1 Over t EndFraction left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Superscript 1 Baseline equals StartFraction 1 Over alpha EndFraction](Images/c03_0080.png) (3.26)
*   For ![beta ampersand gt semicolon 1](Images/c03_0081.png) , a failure rate increases over time.
*   For ![beta equals 2](Images/c03_0082.png) , there is a linear increase in the failure rate over time as a Rayleigh distribution.

This indicates that all three life stages in the reliability bathtub curve can be modeled by the Weibull distribution.

The mean time to failure (MTTF) of the Weibull distribution can be calculated using the Gamma function. Table for Gamma Function (Appendix A) can be used.

![MTTF equals alpha upper Gamma left-parenthesis 1 plus StartFraction 1 Over beta EndFraction right-parenthesis](Images/c03_0083.png) (3.27)

For a positive integer, it can be also directly calculated with a factorial function.

![upper Gamma left-parenthesis x right-parenthesis equals left-parenthesis x minus 1 right-parenthesis factorial](Images/c03_0084.png) (3.28)

**Example 3.13** Transistors are modeled by a Weibull distribution with ![alpha equals 2000 hours](Images/c03_0085.png)  and ![beta equals 0.5](Images/c03_0086.png) . Calculate the mean time to failure.

**Answer:**

![MTTF equals 2000 upper Gamma left-parenthesis 1 plus StartFraction 1 Over 0.5 EndFraction right-parenthesis equals 2000 upper Gamma left-parenthesis 3 right-parenthesis equals 2000 times 2 factorial equals 4000 hours](Images/c03_0087.png)

The median time of the Weibull distribution can be calculated as:

![upper T Subscript med Baseline equals alpha left-parenthesis ln 2 right-parenthesis Superscript StartFraction 1 Over beta EndFraction](Images/c03_0088.png) (3.29)

**Example 3.14** Derive the equation of the median time of the Weibull distribution.

**Answer:**

It is expected that half of the population would fail by the median time.

![upper R left-parenthesis upper T Subscript med Baseline right-parenthesis equals e Superscript minus left-parenthesis StartFraction upper T Super Subscript med Superscript Over alpha EndFraction right-parenthesis Super Superscript beta Baseline equals 0.5](Images/c03_0089.png)![left-parenthesis StartFraction upper T Subscript med Baseline Over alpha EndFraction right-parenthesis Superscript beta Baseline equals minus ln 0.5](Images/c03_0090.png)![upper T Subscript med Baseline equals alpha left-parenthesis minus ln 0.5 right-parenthesis Superscript StartFraction 1 Over beta EndFraction Baseline equals alpha left-parenthesis ln 2 right-parenthesis Superscript StartFraction 1 Over beta EndFraction](Images/c03_0091.png)

The time to failure can be calculated based on the cumulative distribution function.

![t equals alpha left-bracket minus ln left-parenthesis 1 minus upper F left-parenthesis t right-parenthesis right-parenthesis right-bracket Superscript StartFraction 1 Over beta EndFraction](Images/c03_0092.png) (3.30)

**Example 3.15** Transistors are modeled by a Weibull distribution with ![alpha equals 2000 hours](Images/c03_0093.png)  and ![beta equals 0.5](Images/c03_0094.png) . Calculate the time to achieve 20% failure.

**Answer:**

![t equals alpha left-bracket minus ln left-parenthesis 1 minus upper F left-parenthesis t right-parenthesis right-parenthesis right-bracket Superscript StartFraction 1 Over beta EndFraction Baseline equals 2000 left-bracket minus ln left-parenthesis 1 minus 0.2 right-parenthesis right-bracket Superscript StartFraction 1 Over 0.5 EndFraction Baseline equals 99.586 hours](Images/c03_0095.png)

The shape parameter can be calculated using the cumulative distribution function.

![beta equals StartStartFraction ln left-bracket minus ln left-parenthesis 1 minus upper F left-parenthesis t right-parenthesis right-parenthesis right-bracket OverOver ln StartFraction t Over alpha EndFraction EndEndFraction](Images/c03_0096.png) (3.31)

The scale parameter can be calculated using the cumulative distribution function.

![alpha equals StartFraction t Over left-bracket minus ln left-parenthesis 1 minus upper F left-parenthesis t right-parenthesis right-parenthesis right-bracket Superscript StartFraction 1 Over beta EndFraction Baseline EndFraction](Images/c03_0097.png) (3.32)

**Example 3.16** Calculate the characteristic life necessary for 20% failures by 500 hours. A shape parameter is known to be 1.5.

**Answer:**

![alpha equals StartFraction 500 Over left-bracket minus ln left-parenthesis 1 minus 0.2 right-parenthesis right-bracket Superscript StartFraction 1 Over 1.5 EndFraction Baseline EndFraction equals 1359.087 hours](Images/c03_0098.png)

The conditional probability rule can be applied to the Weibull distribution.

![upper F left-parenthesis future age vertical-bar current age right-parenthesis equals 1 minus e Superscript left-bracket left-parenthesis StartFraction current age Over alpha EndFraction right-parenthesis Super Superscript beta Superscript minus left-parenthesis StartFraction future age Over alpha EndFraction right-parenthesis Super Superscript beta Superscript right-bracket](Images/c03_0099.png) (3.33)

**Example 3.17** Transistors are modeled by a Weibull distribution with ![alpha equals 2000 hours](Images/c03_0100.png)  and ![beta equals 0.5](Images/c03_0101.png) . Given that the transistors have survived for 3000 hours, calculate the probability that transistors will fail by the next 1000 hours.

**Answer:**

![upper F left-parenthesis 4000 vertical-bar 3000 right-parenthesis equals 1 minus e Superscript left-bracket left-parenthesis StartFraction 3000 Over 2000 EndFraction right-parenthesis Super Superscript 0.5 Superscript minus left-parenthesis StartFraction 4000 Over 2000 EndFraction right-parenthesis Super Superscript 0.5 Superscript right-bracket Baseline equals 0.173](Images/c03_0102.png)

### 3.5.1 Excel Practice

The Excel functions can be used to efficiently calculate the Weibull distribution.

*   WEIBULL(*t*, ![beta](Images/c03_0103.png) , ![alpha](Images/c03_0104.png) , TRUE)
    *   – TRUE = cumulative distribution function
    *   – FALSE = probability density function

### 3.5.2 Minitab Practice

The PDF with varying parameter values of the Weibull distribution can be constructed using Minitab. Let’s assume that we want to compare three different beta values, ![beta equals 0.5 comma 1 comma 1.5](Images/c03_0105.png) , with ![alpha equals 2000 hours](Images/c03_0106.png) .

Here is the setup of the PDF of the Weibull distribution ([Figure 3.18](#c03.xhtml_c3-fig-0018)). [Shapes] denotes ![beta](Images/c03_0107.png)  and [Scales] means ![alpha](Images/c03_0108.png) .

![](Images/c03f018.png)

[**Figure 3.18**](#c03.xhtml_rc3-fig-0018) Weibull PDF with varying shape parameter values setup.

The PDF of the Weibull distribution with varying shapes is constructed as shown in [Figure 3.19](#c03.xhtml_c3-fig-0019).

![](Images/c03f019.png)

[**Figure 3.19**](#c03.xhtml_rc3-fig-0019) Weibull PDF with varying shape parameter values.

### 3.5.3 Python Practice

If we know the parameter information of the Weibull distribution, PDF, CDF, *R*(*t*), *h*(*t*), and cumulative *h*(*t*) plots can be constructed using Python. Let’s assume that ![alpha equals 2000 hours](Images/c03_0109.png)  and ![beta equals 0.5](Images/c03_0110.png) .

The Python codes used to construct the Weibull distribution plots are shown in [Figure 3.20](#c03.xhtml_c3-fig-0020).

![](Images/c03f020.png)

[**Figure 3.20**](#c03.xhtml_rc3-fig-0020) Python codes used to construct the Weibull distribution plots.

After running all the codes, the plots can be created as shown in [Figure 3.21](#c03.xhtml_c3-fig-0021).

![](Images/c03f021.png)

[**Figure 3.21**](#c03.xhtml_rc3-fig-0021) The Weibull distribution plots with Python.

## 3.6 Normal Distribution

The normal distribution is one of the best known distributions. In reliability, the normal distribution can be used to model items that reveal fatigue or wearout failure. [Figure 3.22](#c03.xhtml_c3-fig-0022) illustrates the normal distribution. It has a bell shape and is symmetric about the mean. In the normal distribution, the location of the mean, median, and mode (peak) values is the same. The spread of the distribution can be determined by the standard deviation.

![](Images/c03f022.png)

[**Figure 3.22**](#c03.xhtml_rc3-fig-0022) The normal distribution.

The equation of the normal probability density function can be written as

![f left-parenthesis t right-parenthesis equals StartFraction 1 Over sigma StartRoot 2 pi EndRoot EndFraction e Superscript minus one-half left-parenthesis StartFraction t minus mu Over sigma EndFraction right-parenthesis squared](Images/c03_0111.png) (3.34)

We consider a two-parameter model.

*   μ is a mean time to failure, and it functions as a location parameter.
*   σ is a standard deviation of the time to failure, and it functions as a scale parameter.

There is no shape parameter; the normal distribution has only a bell-shaped curve.

Regardless of different values of μ and σ, the 68-95-99.7 rule can be consistently applied to the normal distribution as seen in [Figure 3.23](#c03.xhtml_c3-fig-0023).

![](Images/c03f023.png)

[**Figure 3.23**](#c03.xhtml_rc3-fig-0023) The 68-95-99.7 rule of the normal distribution.

*   An area between ![normal mu plus-or-minus 1 sigma](Images/c03_0112.png)  is 68.26% of the total area.
*   An area between ![normal mu plus-or-minus 2 sigma](Images/c03_0113.png)  is 95.44% of the total area.
*   An area between ![normal mu plus-or-minus 3 sigma](Images/c03_0114.png)  is 99.74% of the total area.

This indicates that almost all values would be located within three standard deviations relative to the mean value.

The normal cumulative distribution function can be written as

![upper F left-parenthesis t right-parenthesis equals integral Subscript 0 Superscript t Baseline StartFraction 1 Over sigma StartRoot 2 pi EndRoot EndFraction e Superscript minus one-half left-parenthesis StartFraction t minus mu Over sigma EndFraction right-parenthesis squared Baseline d t](Images/c03_0115.png) (3.35)

[Figure 3.24](#c03.xhtml_c3-fig-0024) illustrates the examples of the normal cumulative distribution function.

![](Images/c03f024.png)

[**Figure 3.24**](#c03.xhtml_rc3-fig-0024) Normal cumulative distribution function.

The normal reliability function can be written as

![upper R left-parenthesis t right-parenthesis equals 1 minus upper F left-parenthesis t right-parenthesis equals 1 minus integral Subscript 0 Superscript t Baseline StartFraction 1 Over sigma StartRoot 2 pi EndRoot EndFraction e Superscript minus one-half left-parenthesis StartFraction t minus mu Over sigma EndFraction right-parenthesis squared Baseline d t equals integral Subscript t Superscript infinity Baseline StartFraction 1 Over sigma StartRoot 2 pi EndRoot EndFraction e Superscript minus one-half left-parenthesis StartFraction t minus mu Over sigma EndFraction right-parenthesis squared Baseline d t](Images/c03_0116.png) (3.36)

[Figure 3.25](#c03.xhtml_c3-fig-0025) illustrates examples of the normal reliability function.

![](Images/c03f025.png)

[**Figure 3.25**](#c03.xhtml_rc3-fig-0025) Normal reliability function.

The normal failure rate function can be written as

![h left-parenthesis t right-parenthesis equals StartFraction f left-parenthesis t right-parenthesis Over upper R left-parenthesis t right-parenthesis EndFraction equals StartStartFraction StartFraction 1 Over sigma StartRoot 2 pi EndRoot EndFraction e Superscript minus one-half left-parenthesis StartFraction t minus mu Over sigma EndFraction right-parenthesis squared Baseline OverOver integral Subscript t Superscript infinity Baseline StartFraction 1 Over sigma StartRoot 2 pi EndRoot EndFraction e Superscript minus one-half left-parenthesis StartFraction t minus mu Over sigma EndFraction right-parenthesis squared Baseline d t EndEndFraction](Images/c03_0117.png) (3.37)

[Figure 3.26](#c03.xhtml_c3-fig-0026) illustrates examples of the normal failure rate function. There is an increasing pattern of the failure rate over time.

![](Images/c03f026.png)

[**Figure 3.26**](#c03.xhtml_rc3-fig-0026) Normal failure rate function.

Since the equations of the normal distribution are complex, the standard normal distribution can be used as an alternative. A *z*-score can be calculated to convert an original normal distribution into the standard normal distribution.

![z equals StartFraction t minus mu Over sigma EndFraction](Images/c03_0118.png) (3.38)

[Figure 3.27](#c03.xhtml_c3-fig-0027) shows an example of the standard normal distribution. The mean is zero and the standard deviation is 1 in the standard normal distribution.

![](Images/c03f027.png)

[**Figure 3.27**](#c03.xhtml_rc3-fig-0027) Standard normal distribution.

**Example 3.18** The time to failure of the components is normally distributed. The mean failure time is 30 days, and the standard deviation is 5 days. Convert the following failure times to *z* values.

1.  10 days
2.  40 days
3.  30 days

**Answer:**

1.  10 days![z equals StartFraction 10 minus 30 Over 5 EndFraction equals negative 4](Images/c03_0119.png)
2.  40 days![z equals StartFraction 40 minus 30 Over 5 EndFraction equals 2](Images/c03_0120.png)
3.  30 days![z equals StartFraction 30 minus 30 Over 5 EndFraction equals 0](Images/c03_0121.png)

The standard normal table can be used to efficiently find the values of the cumulative distribution function of the normal distribution (Appendix B).

**Example 3.19** Find the cumulative distribution function value of *z* = 1.43 in a standard normal distribution.

**Answer:**

![upper Phi left-parenthesis 1.43 right-parenthesis equals 0.92364](Images/c03_0122.png)

**Example 3.20** The time to failure of components is normally distributed. The mean failure time is 30 days, and the standard deviation is 5 days.

1.  Calculate the probability of failure by 37 days.
2.  Calculate the probability of survival after 42 days.

**Answer:**

1.  Calculate the probability of failure by 37 days.![z equals StartFraction 37 minus 30 Over 5 EndFraction equals 1.4](Images/c03_0123.png)![upper Phi left-parenthesis 1.4 right-parenthesis equals 0.91924](Images/c03_0124.png)
2.  Calculate the probability of survival after 42 days.![z equals StartFraction 42 minus 30 Over 5 EndFraction equals 2.4](Images/c03_0125.png)![upper Phi left-parenthesis 2.4 right-parenthesis equals 0.99180](Images/c03_0126.png)![1 minus 0.99180 equals 0.0082](Images/c03_0127.png)

The time to failure can be calculated using the standard normal distribution.

![t equals normal mu plus z sigma](Images/c03_0128.png) (3.39)

**Example 3.21** The time to failure of components is normally distributed. The mean failure time is 30 days, and the standard deviation is 5 days. Calculate the failure time corresponding to a *z* value of 1.96.

**Answer:**

![t equals normal mu plus z sigma equals 30 plus 1.96 times 5 equals 39.8 days](Images/c03_0129.png)

**Example 3.22** The time to failure of components is normally distributed. The mean failure time is 30 days, and the standard deviation is 5 days. A company wants to know when 5% of the components will survive.

**Answer:**

![upper Phi Superscript negative 1 Baseline left-parenthesis 0.95 right-parenthesis equals 1.645](Images/c03_0130.png)![t equals normal mu plus z sigma equals 30 plus 1.645 times 5 equals 38.225 day](Images/c03_0131.png)

**Example 3.23** Two parameters of the normal distribution are not directly provided. Five percent of components will fail by 200 days, and another 5% of components will operate after 400 days. Calculate the reliability at 250 days.

**Answer:**

![upper F left-parenthesis 400 right-parenthesis equals upper Phi left-parenthesis StartFraction 400 minus mu Over sigma EndFraction right-parenthesis equals 0.95](Images/c03_0132.png)![upper Phi Superscript negative 1 Baseline left-parenthesis 0.95 right-parenthesis equals 1.645](Images/c03_0133.png)![StartFraction 400 minus mu Over sigma EndFraction equals 1.645](Images/c03_0134.png)![upper F left-parenthesis 200 right-parenthesis equals upper Phi left-parenthesis StartFraction 200 minus mu Over sigma EndFraction right-parenthesis equals 0.05](Images/c03_0135.png)![upper Phi Superscript negative 1 Baseline left-parenthesis 0.05 right-parenthesis equals negative 1.645](Images/c03_0136.png)![StartFraction 200 minus mu Over sigma EndFraction equals negative 1.645](Images/c03_0137.png)![StartFraction 400 minus mu Over sigma EndFraction equals 1.645 equals ampersand gt semicolon 1.645 sigma equals 400 minus mu](Images/c03_0138.png)![StartFraction 200 minus mu Over sigma EndFraction equals negative 1.645 equals ampersand gt semicolon minus 1.645 sigma equals 200 minus mu](Images/c03_0139.png)![normal mu equals 300 comma sigma equals 60.79](Images/c03_0140.png)![upper R left-parenthesis 250 right-parenthesis equals 1 minus upper Phi left-parenthesis StartFraction 250 minus 300 Over 60.79 EndFraction right-parenthesis equals 1 minus upper Phi left-parenthesis negative 0.823 right-parenthesis equals 1 minus 0.2061 equals 0.7939](Images/c03_0141.png)

### 3.6.1 Excel Practice

The Excel functions can be used to efficiently calculate the normal distribution.

*   NORMDIST(t, ![normal mu](Images/c03_0142.png) , ![sigma](Images/c03_0143.png) , TRUE)
    *   – TRUE = cumulative distribution function
    *   – FALSE = probability density function

The standard normal distribution can be calculated using the Excel function.

*   NORMSDIST(z)

The *z* value can be determined using the Excel function.

*   NORMSINV(F(t))

### 3.6.2 Minitab Practice

The PDF with varying parameter values of the normal distribution can be constructed using Minitab. Let’s assume that we want to compare three different sigma values ![sigma equals 5 comma 10 comma 15](Images/c03_0144.png) with ![mu equals 30 hours](Images/c03_0145.png) .

The setup of the PDF of the normal distribution is shown in [Figure 3.28](#c03.xhtml_c3-fig-0028).

![](Images/c03f028.png)

[**Figure 3.28**](#c03.xhtml_rc3-fig-0028) Normal distribution PDF setup.

The PDF of the normal distribution with multiple sigma values can be constructed ([Figure 3.29](#c03.xhtml_c3-fig-0029)).

![](Images/c03f029.png)

[**Figure 3.29**](#c03.xhtml_rc3-fig-0029) Normal distribution PDF with varying sigma values.

### 3.6.3 Python Practice

If we know the parameter information of the normal distribution, PDF, CDF, *R*(*t*), *h*(*t*), and cumulative *h*(*t*) plots can be constructed using Python. Let’s assume that ![mu equals 30 hours](Images/c03_0146.png)  and ![sigma equals 5](Images/c03_0147.png) .

The Python codes used to construct the normal distribution plots are shown in [Figure 3.30](#c03.xhtml_c3-fig-0030).

![](Images/c03f030.png)

[**Figure 3.30**](#c03.xhtml_rc3-fig-0030) Python codes used to construct the normal distribution plots.

After running all the codes, the plots can be created as shown in [Figure 3.31](#c03.xhtml_c3-fig-0031).

![](Images/c03f031.png)

[**Figure 3.31**](#c03.xhtml_rc3-fig-0031) The normal distribution plots with Python.

## 3.7 Lognormal Distribution

The lognormal distribution has an asymmetric shape. The curve is skewed to the right side, called positively skewed. The lognormal distribution has flexible shapes, so it can be a good companion to the Weibull distribution. The lognormal distribution is often applied to the time to repair components or time to fatigue failures.

The lognormal distribution is closely related to the normal distribution. If the random variable, *t*, shows a lognormal distribution, ln(*t*) will reveal a normal distribution.

The equation of the lognormal probability density function can be written as

![f left-parenthesis t right-parenthesis equals StartFraction 1 Over sigma t StartRoot 2 pi EndRoot EndFraction e Superscript minus left-parenthesis StartFraction 1 Over 2 sigma squared EndFraction right-parenthesis Super Superscript left-parenthesis ln t minus ln upper T 50 right-parenthesis squared](Images/c03_0148.png) (3.40)

The two-parameter model is used.

*   ![upper T 50](Images/c03_0149.png)  is a median lifetime and it functions as a location parameter.
*   ![sigma](Images/c03_0150.png)  functions as a shape parameter.

[Figure 3.32](#c03.xhtml_c3-fig-0032) illustrates the lognormal probability density function.

![](Images/c03f032.png)

[**Figure 3.32**](#c03.xhtml_rc3-fig-0032) Lognormal probability density function.

As seen in [Figure 3.33](#c03.xhtml_c3-fig-0033), the lognormal distribution takes a variety of shapes. For ![sigma equals 0.2](Images/c03_0151.png) , it is close to the shape of the normal distribution.

![](Images/c03f033.png)

[**Figure 3.33**](#c03.xhtml_rc3-fig-0033) Lognormal probability density function with varying shapes.

The equation of the lognormal cumulative distribution function can be written as

![upper F left-parenthesis t right-parenthesis equals integral Subscript 0 Superscript t Baseline StartFraction 1 Over sigma t StartRoot 2 pi EndRoot EndFraction e Superscript minus left-parenthesis StartFraction 1 Over 2 sigma squared EndFraction right-parenthesis Super Superscript left-parenthesis ln t minus ln upper T 50 right-parenthesis squared Baseline](Images/c03_0152.png) (3.41)

[Figure 3.34](#c03.xhtml_c3-fig-0034) illustrates the lognormal cumulative distribution function.

![](Images/c03f034.png)

[**Figure 3.34**](#c03.xhtml_rc3-fig-0034) Lognormal cumulative distribution function.

The equations of the lognormal distribution are complex. The relationship between the lognormal distribution and the normal distribution can be used for efficient calculations.

![upper F left-parenthesis t right-parenthesis equals upper Phi left-parenthesis z right-parenthesis equals upper Phi left-parenthesis StartFraction t minus mu Over sigma EndFraction right-parenthesis equals upper Phi left-parenthesis StartFraction ln left-parenthesis t Subscript a Baseline right-parenthesis minus ln left-parenthesis upper T 50 right-parenthesis Over sigma EndFraction right-parenthesis equals upper Phi left-parenthesis StartStartFraction ln left-parenthesis StartFraction t Subscript a Baseline Over upper T 50 EndFraction right-parenthesis OverOver sigma EndEndFraction right-parenthesis equals upper Phi left-parenthesis StartFraction ln t Subscript a Baseline minus mu right-parenthesis Over sigma EndFraction right-parenthesis](Images/c03_0153.png) (3.42)

*   ![t Subscript a](Images/c03_0154.png)  is a time to failure that shows a lognormal distribution.
*   ![t](Images/c03_0155.png)  is a time to failure that shows a normal distribution.

**Example 3.24** Components’ failure characteristics are related to the lognormal distribution with ![upper T 50](Images/c03_0156.png)  = 100 days, and ![sigma equals 5](Images/c03_0157.png) .

1.  What percentage of failures is expected after 120 days?
2.  What is the reliability at 130 days?

**Answer:**

1.  What percentage of failures is expected after 120 days?

    ![upper F left-parenthesis 120 right-parenthesis equals upper Phi left-parenthesis StartStartFraction ln left-parenthesis StartFraction 120 Over 100 EndFraction right-parenthesis OverOver 5 EndEndFraction right-parenthesis equals upper Phi left-parenthesis 0.036 right-parenthesis equals 0.484](Images/c03_0158.png)

    We expect 48.4% of failures after 120 days.

2.  What is the reliability at 130 days?![upper R left-parenthesis 130 right-parenthesis equals 1 minus upper F left-parenthesis 130 right-parenthesis equals 1 minus upper Phi left-parenthesis StartStartFraction ln left-parenthesis StartFraction 130 Over 100 EndFraction right-parenthesis OverOver 5 EndEndFraction right-parenthesis equals 1 minus upper Phi left-parenthesis 0.052 right-parenthesis equals 1 minus 0.4801 equals 0.5199](Images/c03_0159.png)

The lognormal failure rate function has a variety of shapes depending on the ![sigma](Images/c03_0160.png)  values.

*   For ![sigma greater-than-or-equal-to 2](Images/c03_0161.png) , a high failure rate is shown at the beginning, and it is decreasing over time.
*   For ![sigma less-than-or-equal-to 0.5](Images/c03_0162.png) , the failure rate is increasing over time, such as with wearout failure characteristics.

The equation of the mean time to failure (MTTF) of the lognormal distribution is

![MTTF equals upper T 50 e Superscript left-parenthesis StartFraction sigma squared Over 2 EndFraction right-parenthesis](Images/c03_0163.png) (3.43)

**Example 3.25** Components’ failure characteristics are related to the lognormal distribution with ![upper T 50](Images/c03_0164.png)  = 100 days, and ![sigma equals 1](Images/c03_0165.png) . Calculate the mean time to failure.

**Answer:**

![MTTF equals upper T 50 e Superscript left-parenthesis StartFraction sigma squared Over 2 EndFraction right-parenthesis Baseline equals 100 e Superscript left-parenthesis StartFraction 5 squared Over 2 EndFraction right-parenthesis Baseline equals 165 days](Images/c03_0166.png)

The median time ( ![upper T 50](Images/c03_0167.png) ) can be calculated based on the cumulative distribution function.

![upper T 50 equals t Subscript a Baseline e Superscript minus sigma z Baseline equals t Subscript a Baseline e Superscript minus sigma upper Phi Super Superscript negative 1 Superscript left-parenthesis CDF right-parenthesis](Images/c03_0168.png) (3.44)

The shape parameter ( ![sigma](Images/c03_0169.png) ) can be calculated:

![sigma equals StartStartFraction ln left-parenthesis StartFraction t Subscript a Baseline Over upper T 50 EndFraction right-parenthesis OverOver z EndEndFraction equals StartStartFraction ln left-parenthesis StartFraction t Subscript a Baseline Over upper T 50 EndFraction right-parenthesis OverOver upper Phi Superscript negative 1 Baseline left-parenthesis CDF right-parenthesis EndEndFraction](Images/c03_0170.png) (3.45)

The failure time can be calculated:

![t Subscript a Baseline equals upper T 50 e Superscript sigma z Baseline equals upper T 50 e Superscript sigma upper Phi Super Superscript negative 1 Superscript left-parenthesis CDF right-parenthesis](Images/c03_0171.png) (3.46)

**Example 3.26** Five percent of components fail by 50,000 hours. The failure characteristic is related to the lognormal distribution, and ![sigma equals 0.5](Images/c03_0172.png) . Calculate *T* [50].

**Answer:**

![upper T 50 equals 50,000 e Superscript minus 0.5 upper Phi Super Superscript negative 1 Superscript left-parenthesis 0.05 right-parenthesis Baseline equals 50,000 e Superscript minus 0.5 left-parenthesis negative 1.645 right-parenthesis Baseline equals 113 comma 809 hours](Images/c03_0173.png)

**Example 3.27** The failure of components is modeled by the lognormal distribution with ![sigma equals 0.5](Images/c03_0174.png)  and *T* [50] = 40,000 hours. How many hours does it take to reach 10% cumulative failures?

**Answer:**

![t Subscript a Baseline equals 40,000 e Superscript 0.5 upper Phi Super Superscript negative 1 Superscript left-parenthesis 0.1 right-parenthesis Baseline equals 40,000 e Superscript 0.5 left-parenthesis negative 1.28 right-parenthesis Baseline equals 21 comma 092 hours](Images/c03_0175.png)

### 3.7.1 Excel Practice

The Excel functions can be used to efficiently calculate the lognormal distribution.

*   LOGNORMDIST(t[a], ![normal mu](Images/c03_0176.png) , ![sigma](Images/c03_0177.png) , TRUE) or LOGNORMDIST(t[a], ![ln left-parenthesis upper T 50 right-parenthesis](Images/c03_0178.png) , ![sigma](Images/c03_0179.png) , TRUE)
*   TRUE = cumulative distribution function
*   FALSE = probability density function

### 3.7.2 Minitab Practice

The PDF with varying parameter values of the lognormal distribution can be constructed using Minitab. Let’s assume that we want to compare three different sigma values ![sigma equals 0.5 comma 1 comma 1.5](Images/c03_0180.png) with ![mu equals 1.8 hours](Images/c03_0181.png) . [Figure 3.35](#c03.xhtml_c3-fig-0035) shows the setup of the PDF of the lognormal distribution.

![](Images/c03f035.png)

[**Figure 3.35**](#c03.xhtml_rc3-fig-0035) Lognormal PDF setup.

The PDF of the lognormal distribution with varying sigma values can be constructed as seen in [Figure 3.36](#c03.xhtml_c3-fig-0036).

![](Images/c03f036.png)

[**Figure 3.36**](#c03.xhtml_rc3-fig-0036) Lognormal PDF with varying sigma values using Minitab.

### 3.7.3 Python Practice

If we know the parameter information of the lognormal distribution, PDF, CDF, *R*(*t*), *h*(*t*), and cumulative *h*(*t*) plots can be constructed using Python. Let’s assume that ![mu equals 1.8 hours](Images/c03_0182.png)  and ![sigma equals 0.5](Images/c03_0183.png) . [Figure 3.37](#c03.xhtml_c3-fig-0037) shows the Python codes used to construct the lognormal distribution plots.

![](Images/c03f037.png)

[**Figure 3.37**](#c03.xhtml_rc3-fig-0037) Python codes used to construct the lognormal distribution plots.

After running all the codes, the plots can be created as shown in [Figure 3.38](#c03.xhtml_c3-fig-0038).

![](Images/c03f038.png)

[**Figure 3.38**](#c03.xhtml_rc3-fig-0038) The lognormal distribution plots with Python.

## 3.8 Summary

*   The random variable can be categorized into discrete and continuous variables.
*   A discrete probability distribution accounts for discrete random variables that have probability values at discrete points.
*   A probability mass function (PMF) shows the magnitude of the probability of each discrete point.
*   A cumulative distribution function (CDF) is the probability that a random variable (*X*) will take a value less than or equal to a certain value (*x*).
*   A continuous probability distribution shows the probabilities that are areas under the curve (integrals).
*   The probability density function is a derivative of the cumulative distribution function.
*   The cumulative distribution function provides the probability of the random variable at a value less than or equal to a certain value.
*   A failure rate (or hazard rate) is the number of failures per unit of time.
*   The unique feature of the exponential distribution is that it has a constant failure rate function.
*   The Weibull distribution is versatile, so it can be applied to increasing, constant, and decreasing failure rates over time.
*   The normal distribution can be used to model the items that reveal fatigue or wearout failures.
*   The lognormal distribution has flexible shapes, so it can be a good companion to the Weibull distribution.

## Exercises

1.  **1** Describe the difference between discrete and continuous random variables.
2.  **2** Explain the probability mass function (PMF) and cumulative distribution function (CDF) of a discrete random variable.
3.  **3** The service life of a mobile phone battery has a Weibull distribution with ![alpha equals 2 years](Images/c03_0185.png)  and ![beta equals 1.5](Images/c03_0186.png) . Calculate the probability that a battery will last after 2.5 years.
4.  **4** The wearout failures of a dump truck’s tires are characterized by the Weibull distribution with ![alpha equals 20 comma 000 km](Images/c03_0187.png)  and ![beta equals 2.5](Images/c03_0188.png) . Estimate the distance at which 10% of the tires will fail.
5.  **5** Diodes exhibit a constant failure rate of 0.2%/K. Calculate the probability that the diodes will last after 15,000 hours of use.
6.  **6** The components in a vacuum machine show failure characteristics according to the Weibull distribution with ![alpha equals 2 comma 000 hours](Images/c03_0189.png)  and ![beta equals 2](Images/c03_0190.png) . Calculate the probability that a component that has been operating for 1000 hours survives an additional 500 hours.
7.  **7** The life of a tire tread is normally distributed with a mean of 24 months and a standard deviation of 7 months. Calculate the probability of failure by 30 months.
8.  **8** The life of a hearing aid battery is normally distributed, with a mean of 2 years and a standard deviation of 1.5 years. The hearing aid company wants to know when 10% of batteries will fail.
9.  **9** Fatigue wearout characteristics of a spring reveal a lognormal distribution with *T* [50] = 3000 hours and ![sigma equals 0.2](Images/c03_0191.png) . Calculate the mean time to failure. Calculate the design life for a reliability of 0.95.
10.  **10** A semiconductor experiences constant failure rates with a MTTF of 1300 hours. Calculate the median time to failure. Calculate the design life for 0.90 reliability.

## Appendix A

Table for Gamma Function.

| α | Γ(α) | α | Γ(α) | α | Γ(α) | α | Γ(α) | α | Γ(α) |
| 1.00 | 1.000000 | 1.20 | 0.918169 | 1.40 | 0.887264 | 1.60 | 0.893515 | 1.80 | 0.931384 |
| 1.02 | 0.988844 | 1.22 | 0.913106 | 1.42 | 0.886356 | 1.62 | 0.895924 | 1.82 | 0.936845 |
| 1.04 | 0.978438 | 1.24 | 0.908521 | 1.44 | 0.885805 | 1.64 | 0.898642 | 1.84 | 0.942612 |
| 1.03 | 0.968744 | 1.26 | 0.904397 | 1.46 | 0.885604 | 1.66 | 0.901668 | 1.86 | 0.948687 |
| 1.08 | 0.959725 | 1.28 | 0.900718 | 1.48 | 0.885747 | 1.68 | 0.905001 | 1.88 | 0.955071 |
| 1.10 | 0.951351 | 1.30 | 0.897471 | 1.50 | 0.886227 | 1.70 | 0.908639 | 1.90 | 0.961766 |
| 1.12 | 0.943590 | 1.32 | 0.894640 | 1.52 | 0.887039 | 1.72 | 0.912581 | 1.92 | 0.968774 |
| 1.14 | 0.936416 | 1.34 | 0.892216 | 1.54 | 0.888178 | 1.74 | 0.916826 | 1.94 | 0.976099 |
| 1.16 | 0.929803 | 1.36 | 0.890185 | 1.56 | 0.889639 | 1.76 | 0.921375 | 1.96 | 0.983743 |
| 1.18 | 0.923728 | 1.38 | 0.888537 | 1.58 | 0.891420 | 1.78 | 0.926227 | 1.98 | 0.991708 |
| 1.20 | 0.918169 | 1.40 | 0.887264 | 1.60 | 0.893515 | 1.80 | 0.931384 | 2.00 | 1.000000 |
|  |  |  |  |  |  |  |  |  |  |

## Appendix B

Standard Normal Table.

| *z* | 0.00 | 0.01 | 0.02 | 0.03 | 0.04 | 0.05 | 0.06 | 0.07 | 0.08 | 0.09 |
| –3.4 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0003 | 0.0002 |
| –3.3 | 0.0005 | 0.0005 | 0.0005 | 0.0004 | 0.0004 | 0.0004 | 0.0004 | 0.0004 | 0.0004 | 0.0003 |
| –3.2 | 0.0007 | 0.0007 | 0.0006 | 0.0006 | 0.0006 | 0.0006 | 0.0006 | 0.0005 | 0.0005 | 0.0005 |
| –3.1 | 0.0010 | 0.0009 | 0.0009 | 0.0009 | 0.0008 | 0.0008 | 0.0008 | 0.0008 | 0.0007 | 0.0007 |
| –3.0 | 0.0013 | 0.0013 | 0.0013 | 0.0012 | 0.0012 | 0.0011 | 0.0011 | 0.0011 | 0.0010 | 0.0010 |
|  |
| –2.9 | 0.0019 | 0.0018 | 0.0018 | 0.0017 | 0.0016 | 0.0016 | 0.0015 | 0.0015 | 0.0014 | 0.0014 |
| –2.8 | 0.0026 | 0.0025 | 0.0024 | 0.0023 | 0.0023 | 0.0022 | 0.0021 | 0.0021 | 0.0020 | 0.0019 |
| –2.7 | 0.0035 | 0.0034 | 0.0033 | 0.0032 | 0.0031 | 0.0030 | 0.0029 | 0.0028 | 0.0027 | 0.0026 |
| –2.6 | 0.0047 | 0.0045 | 0.0044 | 0.0043 | 0.0041 | 0.0040 | 0.0039 | 0.0038 | 0.0037 | 0.0036 |
| –2.5 | 0.0062 | 0.0060 | 0.0059 | 0.0057 | 0.0055 | 0.0054 | 0.0052 | 0.0051 | 0.0049 | 0.0048 |
|  |
| –2.4 | 0.0082 | 0.0080 | 0.0078 | 0.0075 | 0.0073 | 0.0071 | 0.0069 | 0.0068 | 0.0066 | 0.0064 |
| –2.3 | 0.0107 | 0.0104 | 0.0102 | 0.0099 | 0.0096 | 0.0094 | 0.0091 | 0.0089 | 0.0087 | 0.0084 |
| –2.2 | 0.0139 | 0.0136 | 0.0132 | 0.0129 | 0.0125 | 0.0122 | 0.0119 | 0.0116 | 0.0113 | 0.0110 |
| –2.1 | 0.0179 | 0.0174 | 0.0170 | 0.0166 | 0.0162 | 0.0158 | 0.0154 | 0.0150 | 0.0146 | 0.0143 |
| –2.0 | 0.0228 | 0.0222 | 0.0217 | 0.0212 | 0.0207 | 0.0202 | 0.0197 | 0.0192 | 0.0188 | 0.0183 |
|  |
| –1.9 | 0.0287 | 0.0281 | 0.0274 | 0.0268 | 0.0262 | 0.0256 | 0.0250 | 0.0244 | 0.0239 | 0.0233 |
| –1.8 | 0.0359 | 0.0351 | 0.0344 | 0.0336 | 0.0329 | 0.0322 | 0.0314 | 0.0307 | 0.0301 | 0.0294 |
| –1.7 | 0.0446 | 0.0436 | 0.0427 | 0.0418 | 0.0409 | 0.0401 | 0.0392 | 0.0384 | 0.0375 | 0.0367 |
| –1.6 | 0.0548 | 0.0537 | 0.0526 | 0.0516 | 0.0505 | 0.0495 | 0.0485 | 0.0475 | 0.0465 | 0.0455 |
| –1.5 | 0.0668 | 0.0655 | 0.0643 | 0.0630 | 0.0618 | 0.0606 | 0.0594 | 0.0582 | 0.0571 | 0.0559 |
|  |
| –1.4 | 0.0808 | 0.0793 | 0.0778 | 0.0764 | 0.0749 | 0.0735 | 0.0721 | 0.0708 | 0.0694 | 0.0681 |
| –1.3 | 0.0968 | 0.0951 | 0.0934 | 0.0918 | 0.0901 | 0.0885 | 0.0869 | 0.0853 | 0.0838 | 0.0823 |
| –1.2 | 0.1151 | 0.1131 | 0.1112 | 0.1093 | 0.1075 | 0.1056 | 0.1038 | 0.1020 | 0.1003 | 0.0985 |
| –1.1 | 0.1357 | 0.1335 | 0.1314 | 0.1292 | 0.1271 | 0.1251 | 0.1230 | 0.1210 | 0.1190 | 0.1170 |
| –1.0 | 0.1587 | 0.1562 | 0.1539 | 0.1515 | 0.1492 | 0.1469 | 0.1446 | 0.1423 | 0.1401 | 0.1379 |
|  |
| –0.9 | 0.1841 | 0.1814 | 0.1788 | 0.1762 | 0.1736 | 0.1711 | 0.1685 | 0.1660 | 0.1635 | 0.1611 |
| –0.8 | 0.2119 | 0.2090 | 0.2061 | 0.2033 | 0.2005 | 0.1977 | 0.1949 | 0.1922 | 0.1894 | 0.1867 |
| –0.7 | 0.2420 | 0.2389 | 0.2358 | 0.2327 | 0.2296 | 0.2266 | 0.2236 | 0.2206 | 0.2177 | 0.2148 |
| –0.6 | 0.2743 | 0.2709 | 0.2676 | 0.2643 | 0.2611 | 0.2578 | 0.2546 | 0.2514 | 0.2483 | 0.2451 |
| –0.5 | 0.3085 | 0.3050 | 0.3015 | 0.2981 | 0.2946 | 0.2912 | 0.2877 | 0.2843 | 0.2810 | 0.2776 |
|  |
| –0.4 | 0.3446 | 0.3409 | 0.3372 | 0.3336 | 0.3300 | 0.3264 | 0.3228 | 0.3192 | 0.3156 | 0.3121 |
| –0.3 | 0.3821 | 0.3783 | 0.3745 | 0.3707 | 0.3669 | 0.3632 | 0.3594 | 0.3557 | 0.3520 | 0.3483 |
| –0.2 | 0.4207 | 0.4168 | 0.4129 | 0.4090 | 0.4052 | 0.4013 | 0.3974 | 0.3936 | 0.3897 | 0.3859 |
| –0.1 | 0.4602 | 0.4562 | 0.4522 | 0.4483 | 0.4443 | 0.4404 | 0.4364 | 0.4325 | 0.4286 | 0.4247 |
| 0.0 | 0.5000 | 0.4960 | 0.4920 | 0.4880 | 0.4840 | 0.4801 | 0.4761 | 0.4721 | 0.4681 | 0.4641 |
|  |  |  |  |  |  |  |  |  |  |  |
| *z* | 0.00 | 0.01 | 0.02 | 0.03 | 0.04 | 0.05 | 0.06 | 0.07 | 0.08 | 0.09 |
| 0.0 | 0.5000 | 0.5040 | 0.5080 | 0.5120 | 0.5160 | 0.5199 | 0.5239 | 0.5279 | 0.5319 | 0.5359 |
| 0.1 | 0.5398 | 0.5438 | 0.5478 | 0.5517 | 0.5557 | 0.5596 | 0.5636 | 0.5675 | 0.5714 | 0.5753 |
| 0.2 | 0.5793 | 0.5832 | 0.5871 | 0.5910 | 0.5948 | 0.5987 | 0.6026 | 0.6064 | 0.6103 | 0.6141 |
| 0.3 | 0.6179 | 0.6217 | 0.6255 | 0.6293 | 0.6331 | 0.6368 | 0.6406 | 0.6443 | 0.6480 | 0.6517 |
| 0.4 | 0.6554 | 0.6591 | 0.6628 | 0.6664 | 0.6700 | 0.6736 | 0.6772 | 0.6808 | 0.6844 | 0.6879 |
|  |
| 0.5 | 0.6915 | 0.6950 | 0.6985 | 0.7019 | 0.7054 | 0.7088 | 0.7123 | 0.7157 | 0.7190 | 0.7224 |
| 0.6 | 0.7257 | 0.7291 | 0.7324 | 0.7357 | 0.7389 | 0.7422 | 0.7454 | 0.7486 | 0.7517 | 0.7549 |
| 0.7 | 0.7580 | 0.7611 | 0.7642 | 0.7673 | 0.7704 | 0.7734 | 0.7764 | 0.7794 | 0.7823 | 0.7852 |
| 0.8 | 0.7881 | 0.7910 | 0.7939 | 0.7967 | 0.7995 | 0.8023 | 0.8051 | 0.8078 | 0.8106 | 0.8133 |
| 0.9 | 0.8159 | 0.8186 | 0.8212 | 0.8238 | 0.8264 | 0.8289 | 0.8315 | 0.8340 | 0.8365 | 0.8389 |
|  |
| 1.0 | 0.8413 | 0.8438 | 0.8461 | 0.8485 | 0.8508 | 0.8531 | 0.8554 | 0.8577 | 0.8599 | 0.8621 |
| 1.1 | 0.8643 | 0.8665 | 0.8686 | 0.8708 | 0.8729 | 0.8749 | 0.8770 | 0.8790 | 0.8810 | 0.8830 |
| 1.2 | 0.8849 | 0.8869 | 0.8888 | 0.8907 | 0.8925 | 0.8944 | 0.8962 | 0.8980 | 0.8997 | 0.9015 |
| 1.3 | 0.9032 | 0.9049 | 0.9066 | 0.9082 | 0.9099 | 0.9115 | 0.9131 | 0.9147 | 0.9162 | 0.9177 |
| 1.4 | 0.9192 | 0.9207 | 0.9222 | 0.9236 | 0.9251 | 0.9265 | 0.9279 | 0.9292 | 0.9306 | 0.9319 |
|  |
| 1.5 | 0.9332 | 0.9345 | 0.9357 | 0.9370 | 0.9382 | 0.9394 | 0.9406 | 0.9418 | 0.9429 | 0.9441 |
| 1.6 | 0.9452 | 0.9463 | 0.9474 | 0.9484 | 0.9495 | 0.9505 | 0.9515 | 0.9525 | 0.9535 | 0.9545 |
| 1.7 | 0.9554 | 0.9564 | 0.9573 | 0.9582 | 0.9591 | 0.9599 | 0.9608 | 0.9616 | 0.9625 | 0.9633 |
| 1.8 | 0.9641 | 0.9649 | 0.9656 | 0.9664 | 0.9671 | 0.9678 | 0.9686 | 0.9693 | 0.9699 | 0.9706 |
| 1.9 | 0.9713 | 0.9719 | 0.9726 | 0.9732 | 0.9738 | 0.9744 | 0.9750 | 0.9756 | 0.9761 | 0.9767 |
|  |
| 2.0 | 0.9772 | 0.9778 | 0.9783 | 0.9788 | 0.9793 | 0.9798 | 0.9803 | 0.9808 | 0.9812 | 0.9817 |
| 2.1 | 0.9821 | 09826 | 0.9830 | 0.9834 | 0.9838 | 0.9842 | 0.9846 | 0.9850 | 0.9854 | 0.9857 |
| 2.2 | 0.9861 | 0.9864 | 0.9868 | 0.9871 | 0.9875 | 0.9878 | 0.9881 | 0.9884 | 0.9887 | 0.9890 |
| 2.3 | 0.9893 | 0.9896 | 0.9898 | 0.9901 | 0.9904 | 0.9906 | 0.9909 | 0.9911 | 0.9913 | 0.9916 |
| 2.4 | 0.9918 | 0.9920 | 0.9922 | 0.9925 | 0.9927 | 0.9929 | 0.9931 | 0.9932 | 0.9934 | 0.9936 |
|  |
| 2.5 | 0.9938 | 0.9940 | 0.9941 | 0.9943 | 0.9945 | 0.9946 | 0.9948 | 0.9949 | 0.9951 | 0.9952 |
| 2.6 | 0.9953 | 0.9955 | 0.9956 | 0.9957 | 0.9959 | 0.9960 | 0.9961 | 0.9962 | 0.9963 | 0.9964 |
| 2.7 | 0.9965 | 0.9966 | 0.9967 | 0.9968 | 0.9969 | 0.9970 | 0.9971 | 0.9972 | 0.9973 | 0.9974 |
| 2.8 | 0.9974 | 0.9975 | 0.9976 | 0.9977 | 0.9977 | 0.9978 | 0.9979 | 0.9979 | 0.9980 | 0.9981 |
| 2.9 | 0.9981 | 0.9982 | 0.9982 | 0.9983 | 0.9984 | 0.9984 | 0.9985 | 0.9985 | 0.9986 | 0.9986 |
|  |
| 3.0 | 0.9987 | 0.9987 | 0.9987 | 0.9988 | 0.9988 | 0.9989 | 0.9989 | 0.9989 | 0.9990 | 0.9990 |
| 3.1 | 0.9990 | 0.9991 | 0.9991 | 0.9991 | 0.9992 | 0.9992 | 0.9992 | 0.9992 | 0.9993 | 0.9993 |
| 3.2 | 0.9993 | 0.9993 | 0.9994 | 0.9994 | 0.9994 | 0.9994 | 0.9994 | 0.9995 | 0.9995 | 0.9995 |
| 3.3 | 0.9995 | 0.9995 | 0.9995 | 0.9996 | 0.9996 | 0.9996 | 0.9996 | 0.9996 | 0.9996 | 0.9997 |
| 3.4 | 0.9997 | 0.9997 | 0.9997 | 0.9997 | 0.9997 | 0.9997 | 0.9997 | 0.9997 | 0.9997 | 0.9998 |
|  |  |  |  |  |  |  |  |  |  |  |

# 4
Reliability Data Plotting

## Chapter Overview and Learning Objectives

*   To understand the properties of the straight line.
*   To learn the characteristics of the least squares fit and calculate the parameters of the straight line.
*   To learn how to conduct linear rectification.
*   To construct probability plots of various life distributions, including exponential, Weibull, normal, and lognormal distribution.
*   To utilize Excel, Minitab, and Python to construct probability plots.

## 4.1 Straight Line Properties

In a previous chapter, we learn different parameters of various lifetime distributions, including exponential, Weibull, normal, and lognormal distributions. Graphical procedures could be useful to validate the assumptions of particular distributions to the data. Reliability data plotting also helps to estimate parameters of the distributions quickly.

[Figure 4.1](#c04.xhtml_c4-fig-0001) illustrates the properties of a straight line. A straight line can be drawn based on two points. The slope parameter can be calculated as follows:

![beta 1 equals StartFraction y 2 minus y 1 Over x 2 minus x 1 EndFraction equals StartFraction normal upper Delta y Over normal upper Delta x EndFraction](Images/c04_0001.png) (4.1)![](Images/c04f001.png)

[**Figure 4.1**](#c04.xhtml_rc4-fig-0001) Properties of the straight line.

The linear relationship can be shown through the equation

![y equals beta 1 x](Images/c04_0002.png) (4.2)

The equation explains that the change in *y* is proportional to the change in *x*. The slope parameter, ![beta 1](Images/c04_0003.png) , can also be considered a proportionality factor.

The intercept, ![beta 0](Images/c04_0004.png), can also be considered.

![y equals beta 1 x plus beta 0](Images/c04_0005.png) (4.3)

At the point of *x* = 0, the ![beta 0](Images/c04_0006.png)  can be easily obtained. The  ![beta 0](Images/c04_0007.png)  is the *y* coordinate point where the straight line crosses the *y*-axis, as seen in [Figure 4.1](#c04.xhtml_c4-fig-0001).

A straight line can also be written in an alternative way:

![upper A x plus upper B y plus normal upper C equals 0](Images/c04_0008.png) (4.4)

The *A*, *B*, and *C* are constants. For example, 4*x*–3*y* + 2 = 0 describes a straight line.

**Example 4.1** Find an equation for the straight line through two points, (1, 3) and (4, –2).

**Answer:**

![beta 1 equals StartFraction negative 2 minus 3 Over 4 minus 1 EndFraction equals negative five-thirds](Images/c04_0009.png)![y equals minus five-thirds x plus beta 0 x](Images/c04_0010.png)![3 equals minus five-thirds left-parenthesis 1 right-parenthesis plus beta 0](Images/c04_0011.png)![beta 0 equals 4.67](Images/c04_0012.png)![y equals minus five-thirds x plus 4.67](Images/c04_0013.png)

## 4.2 Least Squares Fit

When we collect the data through measurements, variation of the data can be expected. [Figure 4.2](#c04.xhtml_c4-fig-0002) shows an example of the relationship between the number of failures and the temperature in Celsius. The scatter plot shows that the obtained data scatter around the expected straight line.

![](Images/c04f002.png)

[**Figure 4.2**](#c04.xhtml_rc4-fig-0002) Example of the scatter plot.

The least squares fit or a regression analysis could be one way to establish the best-fit line for a given set of data. [Figure 4.3](#c04.xhtml_c4-fig-0003) shows the deviation of one data point relative to the fitted line. The least squares fit determines the fitted line showing the minimum of the sum of the squares of the deviations from the fitted line.

![](Images/c04f003.png)

[**Figure 4.3**](#c04.xhtml_rc4-fig-0003) Deviation of the data from the fitted line.

The equation of the slope estimate is

![ModifyingAbove beta With caret Subscript 1 Baseline equals StartFraction sigma-summation Underscript i equals 1 Overscript n Endscripts x Subscript i Baseline y Subscript i Baseline minus n x overbar dot y overbar Over sigma-summation Underscript i equals 1 Overscript n Endscripts x Subscript i Superscript 2 Baseline minus n x overbar squared EndFraction](Images/c04_0014.png) (4.5)

The equation of the intercept estimate is

![ModifyingAbove beta With caret Subscript 0 Baseline equals y overbar minus ModifyingAbove beta With caret Subscript 1 Baseline x overbar](Images/c04_0015.png) (4.6)

**Example 4.2** Construct the regression line formula based on the coordinate data of *x* and *y* ([Table 4.1](#c04.xhtml_c4-tbl-0001)).

[**Table 4.1**](#c04.xhtml_rc4-tbl-0001) The coordinate data of *x* and *y*.

| *x* | *y* |
| --- | --- |
| 1.1 | 3.0 |
| 2.0 | 4.1 |
| 3.2 | 5.2 |
| 4.1 | 6.0 |
| 5.2 | 7.3 |
|  |  |

**Answer:**

|  | *x* | *y* | *x*² | *xy* |
| --- | --- | --- | --- | --- |
|  | 1.1 | 3.0 | 1.2 | 3.3 |
|  | 2.0 | 4.1 | 4.0 | 8.2 |
|  | 3.2 | 5.2 | 10.2 | 16.6 |
|  | 4.1 | 6.0 | 16.8 | 24.6 |
|  | 5.2 | 7.3 | 27.0 | 38.0 |
| Sums | 15.6 | 25.6 | 59.3 | 90.7 |
|  |  |  |  |  |

![ModifyingAbove beta With caret Subscript 1 Baseline equals StartFraction sigma-summation Underscript i equals 1 Overscript n Endscripts x Subscript i Baseline y Subscript i Baseline minus n x overbar dot y overbar Over sigma-summation Underscript i equals 1 Overscript n Endscripts x Subscript i Superscript 2 Baseline minus n x overbar squared EndFraction equals StartFraction 90.7 minus 5 times 3.12 times 5.12 Over 59.3 minus 5 times 3.12 squared EndFraction equals 1.02](Images/c04_0016.png)![ModifyingAbove beta With caret Subscript 0 Baseline equals y overbar minus ModifyingAbove beta With caret Subscript 1 Baseline x overbar equals 5.12 minus 1.02 times 3.12 equals 1.94](Images/c04_0017.png)![ModifyingAbove y With caret equals 1.02 x plus 1.94](Images/c04_0018.png)

### 4.2.1 Excel Practice

Parameters of the regression line can be computed using the Excel function:

*   ![ModifyingAbove beta With caret Subscript 1](Images/c04_0019.png)  = SLOPE(y data, x data)
*   ![ModifyingAbove beta With caret Subscript 0](Images/c04_0020.png)  = INTERCEPT(y data, x data)

The scatter plot can be used in Excel. As seen in [Figure 4.4](#c04.xhtml_c4-fig-0004), the linear trend line can be added. By checking [Display Equation on chart], the linear regression formula can be shown in the chart.

![](Images/c04f004.png)

[**Figure 4.4**](#c04.xhtml_rc4-fig-0004) A scatter plot with the regression line.

### 4.2.2 Minitab Practice

Minitab software can be used to construct a regression line.

*   The data table can be initially set. Use *x* and *y* data from Example 4.2.
*   Stat -> Regression -> Fitted Line Plot
*   Select [Response] as *y* data, and [Predictor] as *x* data. Hit [OK].
*   The chart will be created as seen in [Figure 4.5](#c04.xhtml_c4-fig-0005).

![](Images/c04f005.png)

[**Figure 4.5**](#c04.xhtml_rc4-fig-0005) A scatter plot with the regression line using Minitab.

### 4.2.3 Python Practice

**[numpy]** is a library to support arrays with mathematical functions.

**[sklearn.linear_model]** includes various functions for conducting machine learning with linear models. The least squares fit is part of them.

**[matplotlib.pylot]** provides various plots similar to Matlab.

**[np.array]** is used to organize the array for the data.

[Figure 4.6](#c04.xhtml_c4-fig-0006) shows the Python codes used to construct the least squares fit.

![](Images/c04f006.png)

[**Figure 4.6**](#c04.xhtml_rc4-fig-0006) Python codes for creating the least squares fit.

**[reshape(–1,1)]** would change the structure of the data.

The linear regression model will be constructed, and it will fit to the data.

Parameters of the linear regression model, including the *r*-squared, intercepts, and slope can be obtained.

After running all the codes, the least squares fit can be created on the chart ([Figure 4.7](#c04.xhtml_c4-fig-0007)).

![](Images/c04f007.png)

[**Figure 4.7**](#c04.xhtml_rc4-fig-0007) The least squares fit using Python.

## 4.3 Linear Rectification

Linear rectification is an approach for converting a nonlinear equation to a linear form. This method helps estimate parameters and constants of equations by using the properties of a straight line.

**Example 4.3** Given here is a formula to model *y*. In this formula, *a* and *b* are unknown values. Apply linear rectification to estimate *a* and *b*.

![y equals a plus x Superscript b](Images/c04_0021.png)

**Answer:**

![ln y equals ln a plus ln x Superscript b](Images/c04_0022.png)![ln y equals ln a plus b ln x](Images/c04_0023.png)![ModifyingAbove y With caret equals ln y](Images/c04_0024.png)![x equals ln x](Images/c04_0025.png)![ModifyingAbove beta With caret Subscript 1 Baseline equals b](Images/c04_0026.png)![ModifyingAbove beta With caret Subscript 0 Baseline equals ln a](Images/c04_0027.png)

The probability plot is a graphical way to determine whether data follows a certain theoretical distribution. If the data fit well to the assumed distribution, the data points should be close to the straight line in a plot. If there are significant departures from a straight line, it indicates the assumed distribution is not a good fit for the data. The probability plot also enables us to estimate the parameters of the assumed distribution by considering the intercept and slope of the straight line.

## 4.4 Exponential Distribution Plotting

The linear rectification and probability plot approaches could be applied to the exponential distribution. Based on the equation of the cumulative distribution function of the exponential distribution, we can conduct linear rectification.

![upper F left-parenthesis t right-parenthesis equals 1 minus e Superscript minus StartFraction t Over MTTF EndFraction](Images/c04_0028.png)![e Superscript minus StartFraction t Over MTTF EndFraction Baseline equals 1 minus upper F left-parenthesis t right-parenthesis](Images/c04_0029.png)![minus StartFraction t Over MTTF EndFraction equals ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket](Images/c04_0030.png)![t equals minus MTTF dot ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket](Images/c04_0031.png) (4.7)

After the linear rectification, the parameters can be estimated. The slope of the straight line is an estimation of MTTF.

![ModifyingAbove y With caret equals t](Images/c04_0032.png)![x equals minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket](Images/c04_0033.png)![ModifyingAbove beta With caret Subscript 1 Baseline equals MTTF](Images/c04_0034.png)![ModifyingAbove beta With caret Subscript 0 Baseline equals 0](Images/c04_0035.png) (4.8)

An alternative approach can be used to estimate the ![lamda](Images/c04_0036.png) :

![upper F left-parenthesis t right-parenthesis equals 1 minus e Superscript minus StartFraction t Over MTTF EndFraction](Images/c04_0037.png)![minus left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket equals minus e Superscript minus StartFraction t Over MTTF EndFraction](Images/c04_0038.png)![minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket equals StartFraction t Over MTTF EndFraction equals lamda t](Images/c04_0039.png) (4.9)

After the linear rectification, the parameters can be estimated. The slope of the straight line is an estimation of ![lamda](Images/c04_0040.png) .

![ModifyingAbove y With caret equals minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket equals ln StartFraction 1 Over 1 minus upper F left-parenthesis t right-parenthesis EndFraction](Images/c04_0041.png)![x equals t](Images/c04_0042.png)![ModifyingAbove beta With caret Subscript 1 Baseline equals lamda](Images/c04_0043.png)![ModifyingAbove beta With caret Subscript 0 Baseline equals 0](Images/c04_0044.png) (4.10)

Median rank estimates can be used to estimate the cumulative distribution function (CDF) of each failure time. The failure data are initially sorted in order of failure as seen in [Table 4.2](#c04.xhtml_c4-tbl-0002). There are 10 components, and each component has an equal chance of failure (1/10).

[**Table 4.2**](#c04.xhtml_rc4-tbl-0002) Cumulative distribution function estimates of failure times.

| Time to Failure (hours) | Order of Failure | ***f*** (***t*** ) | ***F*** (***t*** ) |
| --- | --- | --- | --- |
| 3 | 1 | 1/10 | 1/10 |
| 6 | 2 | 1/10 | 2/10 |
| 11 | 3 | 1/10 | 3/10 |
| 12 | 4 | 1/10 | 4/10 |
| 15 | 5 | 1/10 | 5/10 |
| 17 | 6 | 1/10 | 6/10 |
| 19 | 7 | 1/10 | 7/10 |
| 20 | 8 | 1/10 | 8/10 |
| 23 | 9 | 1/10 | 9/10 |
| 24 | 10 | 1/10 | 10/10 |
|  |  |  |  |

There is a limitation of this approach to estimating the CDF. As seen in [Figure 4.8](#c04.xhtml_c4-fig-0008), the CDF estimate of the last failure was 1 or 100%. It may not be realistic to assume that 100% of components would fail based on the limited sample data.

![](Images/c04f008.png)

[**Figure 4.8**](#c04.xhtml_rc4-fig-0008) The CDF estimates by failure order.

An alternative approach is to use a median rank to estimate the CDF.

![0.5 equals sigma-summation Underscript k equals j Overscript upper N Endscripts StartBinomialOrMatrix upper N Choose k EndBinomialOrMatrix upper Z Superscript k Baseline left-parenthesis 1 minus upper Z right-parenthesis Superscript upper N minus k Baseline](Images/c04_0045.png) (4.11)

[Table 4.3](#c04.xhtml_c4-tbl-0003) shows the median rank estimate of each failure. For the last failure, it can be calculated as:

![0.5 equals sigma-summation Underscript 10 Overscript 10 Endscripts StartBinomialOrMatrix 10 Choose 10 EndBinomialOrMatrix upper Z Superscript 10 Baseline left-parenthesis 1 minus upper Z right-parenthesis Superscript 10 minus 10 Baseline equals upper Z Superscript 10](Images/c04_0046.png)![normal upper Z equals 0.5 Superscript one-tenth Baseline equals 0.93](Images/c04_0047.png) (4.12)

[**Table 4.3**](#c04.xhtml_rc4-tbl-0003) Median rank estimates of failure times.

| Time to Failure (hours) | Order of Failure | *f*(*t*) | Median Rank *F*(*t*) |
| --- | --- | --- | --- |
| 3 | 1 | 1/10 | 0.067 |
| 6 | 2 | 1/10 | 0.162 |
| 11 | 3 | 1/10 | 0.259 |
| 12 | 4 | 1/10 | 0.355 |
| 15 | 5 | 1/10 | 0.452 |
| 17 | 6 | 1/10 | 0.548 |
| 19 | 7 | 1/10 | 0.645 |
| 20 | 8 | 1/10 | 0.741 |
| 23 | 9 | 1/10 | 0.838 |
| 24 | 10 | 1/10 | 0.933 |
|  |  |  |  |

Another, simpler way to calculate the median rank estimate is to use Benard’s approximation.

![ModifyingAbove upper F With caret left-parenthesis t right-parenthesis approximately-equals StartFraction r minus 0.3 Over n plus 0.4 EndFraction](Images/c04_0048.png) (4.13)

The *r* denotes the failure order, and *n* denotes the total sample size. [Table 4.4](#c04.xhtml_c4-tbl-0004) summarizes the median rank estimates using Benard’s approximation. The results are very similar to the median rank estimates using Equation ([4.11](#c04.xhtml_c4-disp-0011)).

[**Table 4.4**](#c04.xhtml_rc4-tbl-0004) Median rank estimates of failure times using Benard’s approximation.

| Time to Failure (hours) | Order of Failure | *f*(*t*) | Median Rank *F*(*t*) |
| --- | --- | --- | --- |
| 3 | 1 | 1/10 | 0.067 |
| 6 | 2 | 1/10 | 0.163 |
| 11 | 3 | 1/10 | 0.260 |
| 12 | 4 | 1/10 | 0.356 |
| 15 | 5 | 1/10 | 0.452 |
| 17 | 6 | 1/10 | 0.548 |
| 19 | 7 | 1/10 | 0.644 |
| 20 | 8 | 1/10 | 0.740 |
| 23 | 9 | 1/10 | 0.837 |
| 24 | 10 | 1/10 | 0.933 |
|  |  |  |  |

For example, the fifth failure can be calculated as:

![ModifyingAbove upper F With caret left-parenthesis t right-parenthesis approximately-equals StartFraction 5 minus 0.3 Over 10 plus 0.4 EndFraction equals 0.452](Images/c04_0049.png) (4.14)

**Example 4.4** Failure testing was conducted for 10 items. At the end of the testing, 6 items failed and 4 items survived. [Table 4.5](#c04.xhtml_c4-tbl-0005) summarizes the failure of 6 items. The reliability engineer empirically knows that failure data is exponentially distributed. Estimate parameters using a probability plot.

[**Table 4.5**](#c04.xhtml_rc4-tbl-0005) The time to failure of 6 items.

| Time to Failure (hours) | Order of Failure |
| --- | --- |
| 30 | 1 |
| 60 | 2 |
| 80 | 3 |
| 93 | 4 |
| 120 | 5 |
| 150 | 6 |
|  |  |

**Answer:**

The median rank estimates can be calculated using Benard’s approximation. For the first failure:

![ModifyingAbove upper F With caret left-parenthesis t right-parenthesis approximately-equals StartFraction 1 minus 0.3 Over 10 plus 0.4 EndFraction equals 0.067](Images/c04_0050.png)

| Time to Failure (hours) | Order of Failure | Median Rank *F*(*t*) | ![ln StartFraction 1 Over 1 minus upper F left-parenthesis t right-parenthesis EndFraction](Images/c04_0051.png) |
| --- | --- | --- | --- |
| 30 | 1 | 0.067 | 0.070 |
| 60 | 2 | 0.163 | 0.178 |
| 80 | 3 | 0.260 | 0.301 |
| 93 | 4 | 0.356 | 0.440 |
| 120 | 5 | 0.452 | 0.601 |
| 150 | 6 | 0.548 | 0.794 |
|  |  |  |  |

Here is the linear rectification of the exponential distribution.

![ln StartFraction 1 Over 1 minus upper F left-parenthesis t right-parenthesis EndFraction equals lamda t](Images/c04_0052.png)

After arranging the *x* and *y* data in the probability plot, we can construct a regression line ([Figure 4.9](#c04.xhtml_c4-fig-0009)).

![](Images/c04f009.png)

[**Figure 4.9**](#c04.xhtml_rc4-fig-0009) A regression line based on the exponential distribution plotting.

The slope of the regression line is 0.0048.

![ModifyingAbove lamda With caret equals 0.0048](Images/c04_0053.png)

The readout (grouped) data is another type of failure data. The number of failures is counted during the interval. This data collection is less expensive compared to obtaining exact failure data.

The binomial estimate is used to estimate the CDF.

![ModifyingAbove upper F With caret left-parenthesis upper T Subscript k Baseline right-parenthesis equals StartFraction sigma-summation Underscript i equals 1 Overscript k Endscripts d Subscript i Baseline Over n EndFraction equals StartFraction r Subscript k Baseline Over n EndFraction](Images/c04_0054.png) (4.15)

*   ![upper T Subscript k](Images/c04_0055.png)  is the order of readout time.
*   ![d Subscript i](Images/c04_0056.png)  is the number of failures during the i[th] interval.
*   ![n](Images/c04_0057.png)  is the sample size.
*   ![r Subscript k](Images/c04_0058.png)  is the cumulative number of failures.

Ten components were tested for up to 150 hours to assess their failure characteristics. A readout schedule was considered for every 30 hours as an interval. [Table 4.6](#c04.xhtml_c4-tbl-0006) summarizes the testing results.

[**Table 4.6**](#c04.xhtml_rc4-tbl-0006) Readout failure data.

| Interval (hours) | Number of Failures | Cumulative Failures |
| --- | --- | --- |
| 0–30 | 1 | 1 |
| 30–60 | 1 | 2 |
| 60–90 | 1 | 3 |
| 90–120 | 1 | 4 |
| 120–150 | 2 | 6 |
|  |  |  |

The binomial estimate of CDF can be calculated, and they are summarized in [Table 4.7](#c04.xhtml_c4-tbl-0007).

[**Table 4.7**](#c04.xhtml_rc4-tbl-0007) Readout failure data and binomial estimates.

| Interval (hours) | Number of Failures | Cumulative Failures | Binomial Estimate ***F*** (***t*** ) |
| --- | --- | --- | --- |
| 0–30 | 1 | 1 | 0.1 |
| 30–60 | 1 | 2 | 0.2 |
| 60–90 | 1 | 3 | 0.3 |
| 90–120 | 1 | 4 | 0.4 |
| 120–150 | 2 | 6 | 0.6 |
|  |  |  |  |

For the first interval’s failure:

![ModifyingAbove upper F With caret left-parenthesis upper T 1 right-parenthesis equals one-tenth equals 0.1](Images/c04_0059.png) (4.16)

To construct a probability plot of the exponential distribution, the transformed CDF can be calculated as seen in [Table 4.8](#c04.xhtml_c4-tbl-0008). The readout interval can be divided into start and end times.

[**Table 4.8**](#c04.xhtml_rc4-tbl-0008) Readout failure data and transformed CDF.

| Start Time | End Time | Number of Failures | Cumulative Failures | Binomial Estimate *F*(*t*) | Ln [1/1–*F*(*t*)] |
| --- | --- | --- | --- | --- | --- |
| 0 | 30 | 1 | 1 | 0.1 | 0.105 |
| 30 | 60 | 1 | 2 | 0.2 | 0.223 |
| 60 | 90 | 1 | 3 | 0.3 | 0.357 |
| 90 | 120 | 1 | 4 | 0.4 | 0.511 |
| 120 | 150 | 2 | 6 | 0.6 | 0.916 |
|  |  |  |  |  |  |

The probability plot is finally constructed as seen in [Figure 4.10](#c04.xhtml_c4-fig-0010). The transformed CDF is *x* data, and end time is *y* data. The slope value estimates the MTTF as 191.98 hours.

![](Images/c04f010.png)

[**Figure 4.10**](#c04.xhtml_rc4-fig-0010) Probability plot using readout data.

### 4.4.1 Excel Practice

The median rank estimates can be calculated using the Excel function.

*   BETAINV(0.5, r, n-r+1)

The inverse beta function is used. The *r* indicates the order of failure, and *n* denotes the total sample size.

### 4.4.2 Minitab Practice

The data of Example 4.4 can be analyzed using Minitab. As seen in [Figure 4.11](#c04.xhtml_c4-fig-0011), a censoring column can be added. The 0 indicates no censoring, and 1 denotes the censored values. Since there were 4 survivals after the testing, censoring values of 1 were assigned to them.

![](Images/c04f011.png)

[**Figure 4.11**](#c04.xhtml_rc4-fig-0011) Minitab worksheet.

*   Reliability/Survival -> Distribution Analysis (Right Censoring) -> Parametric Distribution Analysis
*   Set [Time to failure (hours)] as a variable.
*   For the [Assumed distribution], select [Exponential] distribution.
*   Click [Censor] tab.
*   Assign [Censoring] column.
*   Set [Censoring value] as 1.
*   Click [OK].
*   Select [Estimate] tab.
*   Choose [Least Squares] as an [Estimation Method].
*   Click [OK].

The probability plot will be constructed as seen in [Figure 4.12](#c04.xhtml_c4-fig-0012). Since there were some departures of the data points from a straight line, the exponential distribution may not be the best fit in this case.

![](Images/c04f012.png)

[**Figure 4.12**](#c04.xhtml_rc4-fig-0012) Probability plot of the exponential distribution using Minitab.

The readout data of [Table 4.4](#c04.xhtml_c4-tbl-0004) can also be assessed using Minitab. The data can be arranged as seen in [Figure 4.13](#c04.xhtml_c4-fig-0013). Since there were 4 survivals after 150 hours, it could be written as 4 failures in the [150 to *] interval.

![](Images/c04f013.png)

[**Figure 4.13**](#c04.xhtml_rc4-fig-0013) Minitab data worksheet.

*   Reliability/Survival -> Distribution Analysis (Arbitrary Censoring) -> Parametric Distribution Analysis
*   Set [Start variables] as [Start Time].
*   Set [End variables] as [End Time].
*   Set [Frequency columns] as [Number of Failures].
*   For the [Assumed distribution], select [Exponential] distribution.
*   Select [Estimate] tab.
*   Choose [Least Squares] as an [Estimation Method].
*   Click [OK].

A probability plot with the readout data will be constructed as seen in [Figure 4.14](#c04.xhtml_c4-fig-0014).

![](Images/c04f014.png)

[**Figure 4.14**](#c04.xhtml_rc4-fig-0014) Probability plot of the exponential distribution using Minitab.

### 4.4.3 Python Practice

The Python codes used for constructing the exponential distribution probability plot with exact failure times and readout data are given in [Figure 4.15](#c04.xhtml_c4-fig-0015).

![](Images/c04f015.png)

[**Figure 4.15**](#c04.xhtml_rc4-fig-0015) Python codes used for constructing the exponential distribution probability plot.

The **[surpyval]** library (Knife, 2021) can be installed to perform the analysis.

**[x]** shows the time to failure data, and **[c]** indicates the censoring of each value. **[1]** means that the data is censored.

**[surv.Exponential.fit(x,c)]** will run the exponential probability plot based on the data.

**[np.histogram(x, bins)]** is used to determine the readout schedule of the test.

**[np.vstack]** is to stack the data as a single array.

After running all the codes, the result using the exact failure time data is shown in [Figure 4.16](#c04.xhtml_c4-fig-0016).

![](Images/c04f016.png)

[**Figure 4.16**](#c04.xhtml_rc4-fig-0016) The exponential probability plot is based on exact failure times.

[Figure 4.17](#c04.xhtml_c4-fig-0017) shows the chart using the readout data.

![](Images/c04f017.png)

[**Figure 4.17**](#c04.xhtml_rc4-fig-0017) The exponential probability plot based on readout data.

## 4.5 Weibull Distribution Plotting

The probability plotting can be applied to the Weibull distribution. Here is a procedure for conducting a linear rectification based on the CDF formula of the Weibull distribution.

![upper F left-parenthesis t right-parenthesis equals 1 minus e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta](Images/c04_0060.png)![1 minus upper F left-parenthesis t right-parenthesis equals e Superscript minus left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Super Superscript beta](Images/c04_0061.png)![minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket equals left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis Superscript beta](Images/c04_0062.png)![ln left-brace minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket right-brace equals beta ln left-parenthesis StartFraction t Over alpha EndFraction right-parenthesis](Images/c04_0063.png)![ln left-brace minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket right-brace equals negative beta ln alpha plus beta ln t](Images/c04_0064.png)![lnt equals StartFraction 1 Over beta EndFraction ln left-brace minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket right-brace plus ln alpha](Images/c04_0065.png) (4.17)

After the linear rectification, the parameters can be estimated.

![ModifyingAbove y With caret equals ln t](Images/c04_0066.png)![x equals ln left-brace minus ln left-bracket 1 minus upper F left-parenthesis t right-parenthesis right-bracket right-brace](Images/c04_0067.png)![ModifyingAbove beta With caret Subscript 1 Baseline equals StartFraction 1 Over beta EndFraction](Images/c04_0068.png)![ModifyingAbove beta With caret Subscript 0 Baseline equals ln alpha](Images/c04_0069.png) (4.18)

**Example 4.5** Twenty components were tested for up to 200 hours to understand their failure characteristics. At the end of the testing, 17 components failed, and 3 components survived ([Table 4.9](#c04.xhtml_c4-tbl-0009)). The reliability engineer wants to determine whether the Weibull distribution is a reasonable fit for the data.

[**Table 4.9**](#c04.xhtml_rc4-tbl-0009) Time to failure data of 17 components.

| **Time to Failure (hours)** | **Failure Order** |
| --- | --- |
| 2 | 1 |
| 5 | 2 |
| 10 | 3 |
| 13 | 4 |
| 16 | 5 |
| 19 | 6 |
| 20 | 7 |
| 22 | 8 |
| 25 | 9 |
| 60 | 10 |
| 65 | 11 |
| 90 | 12 |
| 130 | 13 |
| 150 | 14 |
| 170 | 15 |
| 180 | 16 |
| 200 | 17 |
|  |  |

**Answer:**

The median rank can be estimated using Benard’s approximation. The transformed CDF can be calculated using the median rank estimates.

| **Time to Failure (hours)** | **Failure Order** | **Median Rank *F*(*t*)** | **Ln{**–**ln [1** – ***F*(*t*)]}** |
| --- | --- | --- | --- |
| 2 | 1 | 0.034 | –3.355 |
| 5 | 2 | 0.083 | –2.442 |
| 10 | 3 | 0.132 | –1.952 |
| 13 | 4 | 0.181 | –1.609 |
| 16 | 5 | 0.230 | –1.340 |
| 19 | 6 | 0.279 | –1.116 |
| 20 | 7 | 0.328 | –0.921 |
| 22 | 8 | 0.377 | –0.747 |
| 25 | 9 | 0.426 | –0.587 |
| 60 | 10 | 0.475 | –0.438 |
| 65 | 11 | 0.525 | –0.297 |
| 90 | 12 | 0.574 | –0.160 |
| 130 | 13 | 0.623 | –0.026 |
| 150 | 14 | 0.672 | 0.107 |
| 170 | 15 | 0.721 | 0.243 |
| 180 | 16 | 0.770 | 0.384 |
| 200 | 17 | 0.819 | 0.535 |
|  |  |  |  |

The transformed CDF can be the *x* data, and ln(*t*) can be the *y* data. The probability plot of the Weibull distribution can be constructed as seen in [Figure 4.18](#c04.xhtml_c4-fig-0018).

![](Images/c04f018.png)

[**Figure 4.18**](#c04.xhtml_rc4-fig-0018) The Weibull probability plot.

The characteristics life can be calculated:

![ModifyingAbove beta With caret Subscript 0 Baseline equals ln alpha equals 4.5664](Images/c04_0070.png)![alpha equals e Superscript 4.5664 Baseline equals 96.20 hours](Images/c04_0071.png)

The shape parameter can be calculated:

![ModifyingAbove beta With caret Subscript 1 Baseline equals StartFraction 1 Over beta EndFraction equals 1.251](Images/c04_0072.png)![beta equals StartFraction 1 Over 1.251 EndFraction equals 0.799](Images/c04_0073.png)

### 4.5.1 Minitab Practice

For the Minitab application, the data can be summarized as seen in [Figure 4.19](#c04.xhtml_c4-fig-0019).

![](Images/c04f019.png)

[**Figure 4.19**](#c04.xhtml_rc4-fig-0019) The data set using Minitab.

The probability plot of the Weibull distribution can be constructed ([Figure 4.20](#c04.xhtml_c4-fig-0020)). In the table of statistics, the shape indicates the shape parameter of 0.799\. The scale denotes the characteristic life of 96.2 hours. These values are very similar to the values calculated from Excel.

![](Images/c04f020.png)

[**Figure 4.20**](#c04.xhtml_rc4-fig-0020) The Weibull probability plot using Minitab.

### 4.5.2 Python Practice

[Figure 4.21](#c04.xhtml_c4-fig-0021) shows the Python codes to construct the Weibull distribution probability plot.

![](Images/c04f021.png)

[**Figure 4.21**](#c04.xhtml_rc4-fig-0021) The Python codes used to construct the Weibull probability plot.

After running all the codes, the chart is created as seen in [Figure 4.22](#c04.xhtml_c4-fig-0022).

![](Images/c04f022.png)

[**Figure 4.22**](#c04.xhtml_rc4-fig-0022) The Weibull probability plot using Python.

An alternative way is to directly import the Excel file in a local drive ([Figure 4.23](#c04.xhtml_c4-fig-0023)).

![](Images/c04f023.png)

[**Figure 4.23**](#c04.xhtml_rc4-fig-0023) The Excel data set used for Python analysis.

**[Fit_Weibull_2P_grouped]** accepts a data frame for efficiently handling the data from the file ([Figure 4.24](#c04.xhtml_c4-fig-0024)).

![](Images/c04f024.png)

[**Figure 4.24**](#c04.xhtml_rc4-fig-0024) The Python codes used to create the Weibull probability plot.

**[pandas]** is a library for data manipulation and analysis.

**[io]** allows managing the data file.

**[files.upload()]** helps to upload the file in the computer.

**[pd.read_excel]** is used to read the Excel file data.

**[Fit_Weibull_2P_grouped(dataframe=df)]** conducts a Weibull probability plot based on the Excel data.

After running all the codes, the Weibull probability plot is created as shown in [Figure 4.25](#c04.xhtml_c4-fig-0025).

![](Images/c04f025.png)

[**Figure 4.25**](#c04.xhtml_rc4-fig-0025) The Weibull probability plot with Python.

## 4.6 Normal Distribution Plotting

The probability plot approach can be applied to the normal distribution. The linear rectification is conducted based on the standard normal distribution.

![upper F left-parenthesis t right-parenthesis equals upper Phi left-parenthesis z right-parenthesis](Images/c04_0074.png)![z equals upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis](Images/c04_0075.png)![StartFraction t minus mu Over sigma EndFraction equals upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis](Images/c04_0076.png)![t equals sigma dot upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis plus mu](Images/c04_0077.png) (4.19)

After the linear rectification, the parameters can be estimated.

![ModifyingAbove y With caret equals t](Images/c04_0078.png)![x equals upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis or upper Z](Images/c04_0079.png)![ModifyingAbove beta With caret Subscript 1 Baseline equals sigma](Images/c04_0080.png)![ModifyingAbove beta With caret Subscript 0 Baseline equals mu](Images/c04_0081.png) (4.20)

**Example 4.6** Ten components were under a life test, and they were observed until they failed. [Table 4.10](#c04.xhtml_c4-tbl-0010) shows the exact failure time of each component. The reliability engineer assumes a normal distribution of the failure characteristics. Construct a probability plot and estimate parameters.

[**Table 4.10**](#c04.xhtml_rc4-tbl-0010) Time to failure data of 10 components.

| **Time to Failure (days)** | **Order of Failure** |
| --- | --- |
| 35 | 1 |
| 45 | 2 |
| 55 | 3 |
| 58 | 4 |
| 68 | 5 |
| 68 | 6 |
| 72 | 7 |
| 73 | 8 |
| 75 | 9 |
| 80 | 10 |
|  |  |

**Answer:**

The median rank estimates can be calculated using Benard’s approximation. The *Z* values can be calculated using the Excel function: NORMSINV(Median rank estimates).

| **Time to Failure (days)** | **Order of Failure** | **Median Rank** | ***Z*** |
| --- | --- | --- | --- |
| 35 | 1 | 0.067 | –1.496 |
| 45 | 2 | 0.163 | –0.980 |
| 55 | 3 | 0.260 | –0.645 |
| 58 | 4 | 0.356 | –0.370 |
| 68 | 5 | 0.452 | –0.121 |
| 68 | 6 | 0.548 | 0.121 |
| 72 | 7 | 0.644 | 0.370 |
| 73 | 8 | 0.740 | 0.645 |
| 75 | 9 | 0.837 | 0.980 |
| 80 | 10 | 0.933 | 1.496 |
|  |  |  |  |

The probability plot was constructed using Excel ([Figure 4.26](#c04.xhtml_c4-fig-0026)). The *Z* values were assigned to *x* data, and time to failure was assigned to the *y* data. Here are the estimations of the parameters.

*   ![ModifyingAbove beta With caret Subscript 1 Baseline equals sigma equals 15.07 days](Images/c04_0082.png)
*   ![ModifyingAbove beta With caret Subscript 0 Baseline equals mu equals 62.9 days](Images/c04_0083.png)

![](Images/c04f026.png)

[**Figure 4.26**](#c04.xhtml_rc4-fig-0026) The normal probability plot.

### 4.6.1 Minitab Practice

Minitab can also be used to construct a probability plot ([Figure 4.27](#c04.xhtml_c4-fig-0027)). In the table of statistics, the mean was 62.9 days, and StDev was 15.07 days. These figures are very similar to the parameter estimates using Excel.

![](Images/c04f027.png)

[**Figure 4.27**](#c04.xhtml_rc4-fig-0027) The normal probability plot using Minitab.

### 4.6.2 Python Practice

The Python codes to construct the normal distribution probability plot are shown in [Figure 4.28](#c04.xhtml_c4-fig-0028).

![](Images/c04f028.png)

[**Figure 4.28**](#c04.xhtml_rc4-fig-0028) The Python codes used to construct the normal probability plot.

After running all the codes, we construct the chart ([Figure 4.29](#c04.xhtml_c4-fig-0029)).

![](Images/c04f029.png)

[**Figure 4.29**](#c04.xhtml_rc4-fig-0029) The normal probability plot with Python.

## 4.7 Lognormal Distribution Plotting

A probability plot can be constructed for the lognormal distribution. Here is the process of linear rectification.

![upper F left-parenthesis t right-parenthesis equals upper Phi left-parenthesis z right-parenthesis](Images/c04_0084.png)![z equals upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis](Images/c04_0085.png)![StartFraction ln t Subscript a Baseline minus ln upper T 50 Over sigma EndFraction equals upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis](Images/c04_0086.png)![ln t Subscript a Baseline equals sigma dot upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis plus ln upper T 50](Images/c04_0087.png) (4.21)

After the linear rectification, the parameters can be estimated.

![ModifyingAbove y With caret equals ln t Subscript a Baseline](Images/c04_0088.png)![x equals upper Phi Superscript negative 1 Baseline left-parenthesis upper F left-parenthesis t right-parenthesis right-parenthesis](Images/c04_0089.png)![ModifyingAbove beta With caret Subscript 1 Baseline equals sigma](Images/c04_0090.png)![ModifyingAbove beta With caret Subscript 0 Baseline equals ln upper T 50](Images/c04_0091.png) (4.22)

**Example 4.7** Twenty diodes were tested for 860 hours. The exact failure time of each diode was recorded. At the end of the testing, 15 diodes failed ([Table 4.11](#c04.xhtml_c4-tbl-0011)). The lognormal distribution is assumed for the failure data. Construct a probability plot and estimate the parameters of the lognormal distribution.

[**Table 4.11**](#c04.xhtml_rc4-tbl-0011) Time to failure data of 15 components.

| **Time to Failure (hours)** | **Order of Failure** |
| --- | --- |
| 4 | 1 |
| 24 | 2 |
| 60 | 3 |
| 80 | 4 |
| 150 | 5 |
| 160 | 6 |
| 220 | 7 |
| 230 | 8 |
| 280 | 9 |
| 290 | 10 |
| 480 | 11 |
| 690 | 12 |
| 720 | 13 |
| 775 | 14 |
| 860 | 15 |
|  |  |

**Answer:**

The median rank estimates are calculated. The *Z* values are calculated using the Excel function NORMSINV.

| **Time to Failure (hours)** | **Order of Failure** | **Median Rank Estimates** | ***Z*** |
| --- | --- | --- | --- |
| 4 | 1 | 0.034 | –1.821 |
| 24 | 2 | 0.083 | –1.383 |
| 60 | 3 | 0.132 | –1.115 |
| 80 | 4 | 0.181 | –0.910 |
| 150 | 5 | 0.230 | –0.738 |
| 160 | 6 | 0.279 | –0.585 |
| 220 | 7 | 0.328 | –0.444 |
| 230 | 8 | 0.377 | –0.312 |
| 280 | 9 | 0.426 | –0.185 |
| 290 | 10 | 0.475 | –0.061 |
| 480 | 11 | 0.525 | 0.061 |
| 690 | 12 | 0.574 | 0.185 |
| 720 | 13 | 0.623 | 0.312 |
| 775 | 14 | 0.672 | 0.444 |
| 860 | 15 | 0.721 | 0.585 |
|  |  |  |  |

The probability plot was constructed using Excel ([Figure 4.30](#c04.xhtml_c4-fig-0030)). The *Z* values were assigned to *x* data, and ln *t* values were set as *y* data. Here are the estimates of the parameters.

*   ![ModifyingAbove beta With caret Subscript 1 Baseline equals sigma equals 2.04 hours](Images/c04_0092.png)
*   ![ModifyingAbove beta With caret Subscript 0 Baseline equals ln upper T 50 equals 6.0105](Images/c04_0093.png)
*   ![upper T 50 equals e Superscript 6.0105 Baseline equals 407.69 hours](Images/c04_0094.png)

![](Images/c04f030.png)

[**Figure 4.30**](#c04.xhtml_rc4-fig-0030) The lognormal probability plot.

### 4.7.1 Minitab Practice

Minitab can be used to construct a probability plot. The data can be set as seen in [Figure 4.31](#c04.xhtml_c4-fig-0031).

![](Images/c04f031.png)

[**Figure 4.31**](#c04.xhtml_rc4-fig-0031) The data set using Minitab.

The probability plot using Minitab is shown in [Figure 4.32](#c04.xhtml_c4-fig-0032). In the table of statistics, Scale indicates ![sigma](Images/c04_0095.png)  of 2.04, and the median denotes  ![upper T 50](Images/c04_0096.png)  of 407.7 hours. The estimates are similar to the estimates found using Excel.

![](Images/c04f032.png)

[**Figure 4.32**](#c04.xhtml_rc4-fig-0032) The lognormal probability plot using Minitab.

### 4.7.2 Python Practice

The Python codes used to construct the lognormal distribution probability plot are shown in [Figure 4.33](#c04.xhtml_c4-fig-0033)).

![](Images/c04f033.png)

[**Figure 4.33**](#c04.xhtml_rc4-fig-0033) The Python codes to construct the lognormal probability plot.

After running all codes, the chart is constructed as shown in [Figure 4.34](#c04.xhtml_c4-fig-0034).

![](Images/c04f034.png)

[**Figure 4.34**](#c04.xhtml_rc4-fig-0034) The lognormal probability plot using Python.

## 4.8 Summary

*   Graphical procedures could be useful to validate the assumptions of particular distributions to the data.
*   Reliability data plotting also helps to estimate parameters of the distributions quickly.
*   The straight line equation explains that the changes in *y* are proportional to the changes in *x*. The slope parameter, ![beta 1](Images/c04_0097.png) , can also be considered a proportionality factor.
*   The least squares fit determines the fitted line showing the minimum of the sum of the squares of the deviations from the line.
*   The linear rectification and probability plot approaches could be applied to various life distributions including exponential, Weibull, normal, and lognormal distributions.

### Exercises

1.  **1** Conduct a linear rectification of this model: ![y equals a x cubed plus b](Images/c04_0098.png) . Assign the parameters into a linear form.
2.  **2** Ten components were tested to assess their failure characteristics. At the end of testing, all components had failed. The Weibull distribution was assumed for this failure data. Construct a probability plot and estimate the parameters of the Weibull distribution.

    | **Time to Failure (days)** | **Failure Order** |
    | --- | --- |
    | 3 | 1 |
    | 6 | 2 |
    | 11 | 3 |
    | 14 | 4 |
    | 17 | 5 |
    | 20 | 6 |
    | 21 | 7 |
    | 23 | 8 |
    | 26 | 9 |
    | 61 | 10 |
    |  |  |

3.  **3** Ten components were tested to assess their failure characteristics. Readout data were collected for every 10 days’ intervals. The Weibull distribution was assumed for this failure data. Construct a probability plot and estimate the parameters of the Weibull distribution. Compare the parameters with the results of Exercise 2.

    | **Interval (days)** | **Number of Failures** |
    | --- | --- |
    | 0–10 | 3 |
    | 10–20 | 18 |
    | 20–30 | 24 |
    | 30–40 | 0 |
    | 40–50 | 0 |
    | 50–60 | 0 |
    | 60–70 | 1 |
    |  |  |

4.  **4** Ten transistors were tested to evaluate their life characteristics. At the end of testing, all transistors failed. The reliability engineer assumes that the failure characteristics could be related to the exponential or Weibull distribution. Conduct a probability plot, and determine which distribution would be the best fit to this data. After determining an adequate distribution, estimate the parameters.

    | **Time to Failure (days)** | **Failure Order** |
    | --- | --- |
    | 4 | 1 |
    | 7 | 2 |
    | 12 | 3 |
    | 13 | 4 |
    | 16 | 5 |
    | 18 | 6 |
    | 20 | 7 |
    | 21 | 8 |
    | 24 | 9 |
    | 25 | 10 |
    |  |  |

5.  **5** Construct the regression line formula based on the coordinate data of *x* and *y*.

    | *x* | *y* |
    | --- | --- |
    | 1.2 | 3.1 |
    | 2.1 | 4.4 |
    | 3.3 | 5.5 |
    | 4.2 | 6.3 |
    | 5.3 | 7.6 |
    |  |  |

## Reference

1.  Knife, D. (2021). SurPyval: Survival analysis with Python. Journal of Open Source Software 6 (64):3484.

# 5
Accelerated Life Testing

## Chapter Overview and Learning Objectives

*   To understand the objectives of conducting accelerated life testing.
*   To understand the assumptions of linear acceleration models.
*   To apply various lifetime distributions to the linear acceleration models.
*   To understand the objectives of the Arrhenius model.
*   To apply Minitab to conduct accelerated life testing.

## 5.1 Accelerated Testing Theory

It is not uncommon to see highly reliable components these days. If we test highly reliable components in normal conditions, we may not obtain sufficient failure data. We may need to stress components in extreme conditions to observe failure. This is a motivation for conducting accelerated testing. Based on the failure data from high-stress conditions, we project failure characteristics of components in normal or use conditions.

For example, a humidified laboratory oven can be utilized to elevate temperature and humidity. In this extreme environment, time to corrosion failure would be substantially shortened. In such a case, time to failure would be accelerated.

[Figure 5.1](#c05.xhtml_c5-fig-0001) illustrates accelerated testing theory. The horizontal axis shows different stress levels, and the vertical axis shows the time to failure. The failure characteristics are related to the normal distribution. As seen in [Figure 5.1](#c05.xhtml_c5-fig-0001), the mean time to failure (MTTF) at the use condition is much longer than the MTTF in the high-stress condition. Nevertheless, there are no changes in the distribution shape between the two stress conditions. In accelerated testing theory, it is assumed that the same failure mechanism holds through various stress levels. The failure time is only expected to be accelerated.

![](Images/c05f001.png)

[**Figure 5.1**](#c05.xhtml_rc5-fig-0001) Accelerated testing theory.

The linear acceleration model describes the mathematical relationship between stress levels and life characteristics. The equation can be written as

![t Subscript u Baseline equals upper A upper F times t Subscript s](Images/c05_0001.png) (5.1)

The ![t Subscript u](Images/c05_0002.png)  denotes the time to failure at the use condition. The  ![t Subscript s](Images/c05_0003.png)  represents the time to failure at stress conditions. *AF* is an acceleration factor (constant value). This linear model can be applied to the cumulative distribution function.

![upper F Subscript u Baseline left-parenthesis t Subscript u Baseline right-parenthesis equals upper F Subscript s Baseline left-parenthesis t Subscript s Baseline right-parenthesis equals upper F Subscript s Baseline left-parenthesis StartFraction t Subscript u Baseline Over upper A upper F EndFraction right-parenthesis](Images/c05_0004.png) (5.2)

**Example 5.1** A group of transistors have a mean time to failure (MTTF) of 500 days at the use condition. In the stress condition at 100 °C, the MTTF is 50 days. The failure characteristics are expected to be consistent in a stress condition. Calculate the acceleration factor.

**Answer:**

![t Subscript u Baseline equals upper A upper F times t Subscript s](Images/c05_0005.png)![upper A upper F equals StartFraction t Subscript u Baseline Over t Subscript s Baseline EndFraction equals StartFraction 500 Over 50 EndFraction equals 10](Images/c05_0006.png)

[Table 5.1](#c05.xhtml_c5-tbl-0001) shows various failure mechanism and their related stresses used for accelerated testing.

| **Failure Mechanism** | **Accelerated Stresses** |
| --- | --- |
| Corrosion |  
*   Temperature
*   Humidity

 |
| Stress–strength |  
*   Load magnitude
*   Load frequency

 |
| Adhesive wear |  
*   Surface area
*   Friction
*   Loading
*   Duration

 |
| Mechanical fatigue |  
*   Load amplitude
*   Load frequency
*   Duration

 |
| Thermal crack |  
*   Temperature
*   Temperature cycling

 |
|  |  |

[**Table 5.1**](#c05.xhtml_rc5-tbl-0001) Various failure mechanisms and accelerated stresses used in testing.

## 5.2 Exponential Distribution Acceleration

The accelerated testing theory can be applied to the exponential distribution. The linear acceleration model can be applied.

![lamda Subscript u Baseline equals StartFraction lamda Subscript s Baseline Over upper A upper F EndFraction](Images/c05_0007.png) (5.3)

The ![lamda Subscript u](Images/c05_0008.png)  denotes the constant failure rate at the use condition, and  ![lamda Subscript s](Images/c05_0009.png)  means the failure rate at the stress condition.

The cumulative distribution function (CDF) with the linear acceleration model can be written as

![upper F Subscript u Baseline left-parenthesis t Subscript u Baseline right-parenthesis equals upper F Subscript s Baseline left-parenthesis StartFraction t Subscript u Baseline Over upper A upper F EndFraction right-parenthesis equals 1 minus e Superscript minus lamda Super Subscript s Superscript left-parenthesis StartFraction t Super Subscript u Superscript Over upper A upper F EndFraction right-parenthesis Baseline equals 1 minus e Superscript minus left-parenthesis StartFraction lamda Super Subscript s Superscript Over upper A upper F EndFraction right-parenthesis t Super Subscript u Baseline equals 1 minus e Superscript minus lamda Super Subscript u Superscript t Super Subscript u](Images/c05_0010.png) (5.4)

**Example 5.2** Diodes were tested in a high-stress environment. The failure characteristics were related to the exponential distribution, and the mean time to failure (MTTF) was 300 hours. An acceleration factor of 30 is known between use and high-stress conditions. Calculate the probability of failure by 1000 hours at the use condition.

**Answer:**

![lamda Subscript u Baseline equals StartFraction lamda Subscript s Baseline Over upper A upper F EndFraction equals StartStartFraction StartFraction 1 Over 300 EndFraction OverOver 30 EndEndFraction equals 0.00011](Images/c05_0011.png)![upper F Subscript u Baseline left-parenthesis 1000 right-parenthesis equals 1 minus e Superscript negative 0.00011 times 1000 Baseline equals 0.104](Images/c05_0012.png)

**Example 5.3** Transistors were tested in a high-temperature condition in a laboratory, and the MTTF was 700 hours. An acceleration factor of 20 is known. Calculate the transistors’ MTTF at the use condition, and the probability of survival after 1000 hours at the use condition.

**Answer:**

![lamda Subscript u Baseline equals StartFraction lamda Subscript s Baseline Over upper A upper F EndFraction equals StartStartFraction StartFraction 1 Over 700 EndFraction OverOver 20 EndEndFraction equals 0.00007](Images/c05_0013.png)![upper R Subscript u Baseline left-parenthesis 1000 right-parenthesis equals e Superscript negative 0.00007 times 1000 Baseline equals 0.932](Images/c05_0014.png)

## 5.3 Weibull Distribution Acceleration

The accelerated testing theory can also be applied to the Weibull distribution. Considering the linear acceleration model, the equation is as follows:

![alpha Subscript u Baseline equals upper A upper F times alpha Subscript s](Images/c05_0015.png)![beta Subscript u Baseline equals beta Subscript s Baseline equals beta](Images/c05_0016.png) (5.5)

The ![alpha Subscript u](Images/c05_0017.png)  represents a characteristics life at the use condition, and  ![alpha Subscript s](Images/c05_0018.png)  is a characteristic life at the stress condition. The  ![beta](Images/c05_0019.png)  is a shape parameter. Since consistent failure characteristics are assumed between the stress and use conditions, the shape parameter, ![beta](Images/c05_0020.png) , is expected to be the same.

The cumulative distribution function of Weibull distribution acceleration can be written as

![upper F Subscript u Baseline left-parenthesis t Subscript u Baseline right-parenthesis equals 1 minus e Superscript minus left-parenthesis StartFraction t Super Subscript u Superscript Over alpha Super Subscript u Superscript EndFraction right-parenthesis Super Superscript beta Super Super Subscript u Baseline equals 1 minus e Superscript minus left-parenthesis StartFraction t Super Subscript u Superscript Over alpha Super Subscript s Superscript times upper A upper F EndFraction right-parenthesis Super Superscript beta Super Super Subscript s](Images/c05_0021.png) (5.6)

The ![upper F Subscript u](Images/c05_0022.png)  is the CDF at the use condition, and  ![t Subscript u](Images/c05_0023.png)  is a time to failure at the use condition. The failure rate function can be calculated using the linear acceleration model.

![h Subscript u Baseline left-parenthesis t Subscript u Baseline right-parenthesis equals StartFraction 1 Over upper A upper F EndFraction h Subscript s Baseline left-parenthesis t Subscript s Baseline right-parenthesis equals StartFraction 1 Over upper A upper F EndFraction h Subscript s Baseline left-parenthesis StartFraction t Subscript u Baseline Over upper A upper F EndFraction right-parenthesis equals StartFraction 1 Over upper A upper F EndFraction left-parenthesis StartFraction beta Subscript s Baseline Over alpha Subscript s Baseline EndFraction right-parenthesis left-parenthesis StartFraction t Subscript u Baseline Over upper A upper F times alpha Subscript s Baseline EndFraction right-parenthesis Superscript beta Super Subscript s Superscript minus 1 Baseline equals StartFraction 1 Over upper A upper F Superscript beta Baseline EndFraction StartFraction beta Subscript s Baseline Over alpha Subscript s Baseline EndFraction left-parenthesis StartFraction t Subscript u Baseline Over alpha Subscript s Baseline EndFraction right-parenthesis Superscript beta minus 1 Baseline equals StartFraction h Subscript s Baseline left-parenthesis t Subscript u Baseline right-parenthesis Over upper A upper F Superscript beta Baseline EndFraction](Images/c05_0024.png) (5.7)

The ![h Subscript u](Images/c05_0025.png)  is the failure rate at the use condition, and  ![h Subscript s](Images/c05_0026.png)  is the failure rate at the stress condition.

**Example 5.4** Components were tested at high temperatures to accelerate failure. The failure characteristics were related to the Weibull distribution with ![normal alpha equals 500 hours](Images/c05_0027.png)  and ![normal beta equals 1.0](Images/c05_0028.png) . The acceleration factor is assumed to be 100\. In the use condition, (1) calculate the failure rate over 20,000 hours, and (2) calculate the probability of failure by 30,000 hours.

**Answer:**

1.  ![h Subscript u Baseline left-parenthesis 20 comma 000 right-parenthesis equals StartFraction 1 Over upper A upper F Superscript beta Baseline EndFraction StartFraction beta Subscript s Baseline Over alpha Subscript s Baseline EndFraction left-parenthesis StartFraction t Subscript u Baseline Over alpha Subscript s Baseline EndFraction right-parenthesis Superscript beta minus 1 Baseline equals StartFraction 1 Over 100 Superscript 1.0 Baseline EndFraction StartFraction 1.0 Over 500 EndFraction left-parenthesis StartFraction 20 comma 000 Over 500 EndFraction right-parenthesis Superscript 1 minus 1 Baseline equals 0.00002](Images/c05_0029.png)
2.  ![upper F Subscript u Baseline left-parenthesis 30 comma 000 right-parenthesis equals 1 minus e Superscript minus left-parenthesis StartFraction 30 comma 000 Over 500 times 100 EndFraction right-parenthesis Super Superscript 1.0 Baseline equals 0.451](Images/c05_0030.png)

### 5.3.1 Minitab Practice

Nine components were tested under use (25 °C) and high-stress (85 °C) conditions. The time to failure by 200 hours data was collected ([Table 5.2](#c05.xhtml_c5-tbl-0002)). The Weibull distribution is assumed for the failure data. Construct probability plots to determine whether the Weibull distribution is a proper fit. Estimate the failure characteristics on 50 °C.

| **Use Condition (25 °C)** | **Stress Condition (85 °C)** |
| --- | --- |
| 50 | 5 |
| 65 | 7 |
| 75 | 10 |
| 90 | 15 |
| 101 | 20 |
| 125 | 30 |
| 135 | 50 |
| 160 | 56 |
| 188 | 70 |
|  |  |

[**Table 5.2**](#c05.xhtml_rc5-tbl-0002) Time to failure data with use and stress conditions.

The data can be initially arranged for the Minitab application ([Figure 5.2](#c05.xhtml_c5-fig-0002)).

![](Images/c05f002.png)

[**Figure 5.2**](#c05.xhtml_rc5-fig-0002) Minitab failure time data worksheet.

*   Go to Stat > Reliability/Survival > Accelerated Life Testing.
*   Select [Responses are uncens/right censored data.
*   Set [Failure Time] as [Variables/Start variables].
*   Set [Temperature] as [Accelerating var].
*   Set [Weibull] as [Assumed distribution].
*   Click the [Graphs] tab.
*   Write [50] under [Design value to include on plots].
*   Under the [Probability plot for each accelerating level based on fitted model], check [Display no confidence interval]. Hit [OK].
*   Click [OK].

The probability plot could be constructed as seen in [Figure 5.3](#c05.xhtml_c5-fig-0003). The estimation of failure characteristics at 50 °C was constructed as well. However, the Weibull distribution does not look like an adequate fit. An alternative distribution could be explored.

![](Images/c05f003.png)

[**Figure 5.3**](#c05.xhtml_rc5-fig-0003) Probability plots of accelerated testing using Minitab.

In Figure 5.3, the same shape parameter ( ![beta equals 1.73961](Images/c05_0031.png) ) was applied to all stress conditions. If we want to estimate the shape parameter individually for each stress condition, we can modify the option in Minitab.

*   Click the [Graphs] tab.
*   Under the [Diagnostic Plots], check [Probability plot for each accelerating level based on individual fits].

The probability plot with individual fit can be established as seen in [Figure 5.4](#c05.xhtml_c5-fig-0004). This option looks to be a much better fit with the Weibull distribution. This means that the failure characteristics may not be consistent across different temperature conditions.

![](Images/c05f004.png)

[**Figure 5.4**](#c05.xhtml_rc5-fig-0004) Probability plots with individual fit using Minitab.

### 5.3.2 Python Practice

**[failure times_at_stress_1]** sets the time to failure data with the temperature 25 °C.

**[failure_stress_1]** denotes the temperature condition of 25 °C.

**[np.hstack]** stacks arrays horizontally.

**[reliability.ALT_fitters]** can be used to conduct accelerated life testing. Within that, there are various fitters. Some of the examples are as follows:

*   Fit_Everything_ALT
*   Fit_Exponential_Power
*   Fit_Lognormal_Power
*   Fit_Normal_Power
*   Fit_Weibull_Power

The Python codes to construct the Weibull distribution probability plot are shown in [Figure 5.5](#c05.xhtml_c5-fig-0005).

![](Images/c05f005.png)

[**Figure 5.5**](#c05.xhtml_rc5-fig-0005) Python codes were used to construct the Weibull distribution probability plot.

[Fit_Weibull_Power] can be used in this case, and [use_level_stress= 50] can be used to estimate the failure characteristics at 50 °C.

After running all the codes, the Weibull distribution probability plot is created as shown in [Figure 5.6](#c05.xhtml_c5-fig-0006).

![](Images/c05f006.png)

[**Figure 5.6**](#c05.xhtml_rc5-fig-0006) The Weibull distribution probability plot with Python.

## 5.4 Arrhenius Model

The Arrhenius model can be used when failures are accelerated based on an increase in temperature. The Arrhenius model has been commonly used to understand the failure characteristics of electronic components such as batteries, semiconductors, and insulators. The model can be applied to various life distributions.

The model equation is

![r equals upper A e Superscript StartFraction normal upper Delta upper H Over k upper T EndFraction](Images/c05_0032.png) (5.8)

The *r* represents reaction (e.g., time to failure), and the *A* is a scaling factor. The ![upper Delta upper H](Images/c05_0033.png)  is an activation energy for the process (electron volts), and it typically ranges from 0.3 to 1.5\. The *k* is Boltzmann’s constant ( ![8.617 times 10 Superscript negative 5 Baseline eV slash normal upper K](Images/c05_0034.png) ). It can also be written as

![StartFraction 1 Over k EndFraction equals 11 comma 605 upper K slash e upper V](Images/c05_0035.png) (5.9)

*T* denotes the temperature in degrees Kelvin.

![normal upper K equals degree normal upper C plus 273.15](Images/c05_0036.png) (5.10)

Here is an equation to calculate the acceleration factor (*AF*).

![upper A upper F equals StartFraction r Subscript upper T Sub Subscript low Subscript Baseline Over r Subscript upper T Sub Subscript high Subscript Baseline EndFraction equals StartFraction upper A e Superscript StartFraction normal upper Delta upper H Over k upper T Super Subscript low Superscript EndFraction Baseline Over upper A e Superscript StartFraction normal upper Delta upper H Over k upper T Super Subscript high Superscript EndFraction Baseline EndFraction equals e Superscript left-parenthesis StartFraction normal upper Delta upper H Over k EndFraction right-parenthesis left-parenthesis StartFraction 1 Over upper T Super Subscript low Superscript EndFraction minus StartFraction 1 Over upper T Super Subscript high Superscript EndFraction right-parenthesis Baseline equals e Superscript left-parenthesis StartFraction normal upper Delta upper H Over k EndFraction right-parenthesis left-parenthesis StartFraction upper T Super Subscript high Superscript minus upper T Super Subscript low Superscript Over upper T Super Subscript high Superscript times upper T Super Subscript low Superscript EndFraction right-parenthesis](Images/c05_0037.png) (5.11)

![upper T Subscript low](Images/c05_0038.png)  represents a lower temperature, and  ![upper T Subscript high](Images/c05_0039.png)  denotes a higher temperature. As seen in Equation [5.11](#c05.xhtml_c5-disp-0011), *AF* is calculated based on the exponential function. It is sensitive to the changes in ![normal upper Delta upper H](Images/c05_0040.png) .

The ![StartFraction normal upper Delta upper H Over k EndFraction](Images/c05_0041.png)  can be calculated if *AF* is known.

![upper A upper F equals e Superscript left-parenthesis StartFraction normal upper Delta upper H Over k EndFraction right-parenthesis left-parenthesis StartFraction 1 Over upper T Super Subscript low Superscript EndFraction minus StartFraction 1 Over upper T Super Subscript high Superscript EndFraction right-parenthesis](Images/c05_0042.png)![ln upper A upper F equals left-parenthesis StartFraction normal upper Delta upper H Over k EndFraction right-parenthesis left-parenthesis StartFraction 1 Over upper T Subscript low Baseline EndFraction minus StartFraction 1 Over upper T Subscript high Baseline EndFraction right-parenthesis](Images/c05_0043.png)![StartFraction normal upper Delta upper H Over k EndFraction equals StartStartFraction ln upper A upper F OverOver left-parenthesis StartFraction 1 Over upper T Subscript low Baseline EndFraction minus StartFraction 1 Over upper T Subscript high Baseline EndFraction right-parenthesis EndEndFraction](Images/c05_0044.png) (5.12)

**Example 5.5** The components’ use condition temperature is 25 °C, and the stress condition temperature is 125 °C. The ![normal upper Delta upper H](Images/c05_0045.png)  is known to be 1.0. Calculate the acceleration factor using the Arrhenius model.

**Answer:**

![upper T Subscript low Baseline equals 25 plus 273.15 equals 298.15](Images/c05_0046.png)![upper T Subscript high Baseline equals 125 plus 273.15 equals 398.15](Images/c05_0047.png)![upper A upper F equals e Superscript left-parenthesis StartFraction normal upper Delta upper H Over k EndFraction right-parenthesis left-parenthesis StartFraction 1 Over upper T Super Subscript low Superscript EndFraction minus StartFraction 1 Over upper T Super Subscript high Superscript EndFraction right-parenthesis Baseline equals e Superscript 1.0 times 11605 times left-parenthesis StartFraction 1 Over 298.15 EndFraction minus StartFraction 1 Over 398.15 EndFraction right-parenthesis Baseline equals 17607](Images/c05_0048.png)

**Example 5.6** The components’ use condition temperature is 35 °C, and the stress condition temperature is 125 °C. The *AF* is known to be 50\. Calculate an estimate of ![StartFraction normal upper Delta upper H Over k EndFraction](Images/c05_0049.png) .

**Answer:**

![upper T Subscript low Baseline equals 35 plus 273.15 equals 308.15](Images/c05_0050.png)![upper T Subscript high Baseline equals 125 plus 273.15 equals 398.15](Images/c05_0051.png)![StartFraction normal upper Delta upper H Over k EndFraction equals StartStartFraction ln upper A upper F OverOver left-parenthesis StartFraction 1 Over upper T Subscript low Baseline EndFraction minus StartFraction 1 Over upper T Subscript high Baseline EndFraction right-parenthesis EndEndFraction equals StartStartFraction ln 50 OverOver left-parenthesis StartFraction 1 Over 308.15 EndFraction minus StartFraction 1 Over 398.15 EndFraction right-parenthesis EndEndFraction equals 5333](Images/c05_0052.png)

### 5.4.1 Minitab Practice

Forty components were tested under use (25 °C), low-stress (85 °C), and high-stress (135 °C) conditions. The number of failures were counted based on the readout schedule ([Table 5.3](#c05.xhtml_c5-tbl-0003)). The Weibull distribution is assumed for the failure data. Construct a probability plot using the Arrhenius model.

| **Start Time** | **End Time** | **Use Condition (25 °C)** | **Low-Stress Condition (85 °C)** | **High-Stress Condition (135 °C)** |
| --- | --- | --- | --- | --- |
| 0 | 25 | 1 | 5 | 7 |
| 25 | 50 | 1 | 7 | 8 |
| 50 | 75 | 0 | 8 | 9 |
| 75 | 100 | 1 | 3 | 4 |
| 100 | 125 | 0 | 2 | 3 |
| 125 | 150 | 3 | 4 | 4 |
| 150 | 175 | 0 | 3 | 3 |
| 175 | 200 | 1 | 2 | 2 |
| 200 | * | 33 | 6 | 0 |
|  |  |  |  |  |

[**Table 5.3**](#c05.xhtml_rc5-tbl-0003) Readout data of failures with use and two different stress conditions.

The data can be initially arranged for the Minitab application ([Figure 5.7](#c05.xhtml_c5-fig-0007)).

![](Images/c05f007.png)

[**Figure 5.7**](#c05.xhtml_rc5-fig-0007) Minitab readout data worksheet.

*   Go to Stat > Reliability/Survival > Accelerated Life Testing.
*   Select [Responses are uncens/arbitrarily censored data].
*   Set [Start Time] as [Variables/Start variables].
*   Set [End Time] as [End variables].
*   Set [Number of failures] as [Freq. columns].
*   Set [Temperature] as [Accelerating var].
*   **Set [Relationship] as [Arrhenius].**
*   Set [Weibull] as [Assumed distribution].
*   Click [OK].

The probability plot can be constructed as seen in [Figure 5.8](#c05.xhtml_c5-fig-0008).

![](Images/c05f008.png)

[**Figure 5.8**](#c05.xhtml_rc5-fig-0008) Probability plots of accelerated testing using Minitab.

In Figure 5.8, the same shape parameter ( ![beta equals 1.31964](Images/c05_0053.png) ) was applied to all stress conditions. Individual fits of each condition could be applied to see whether the common slope is appropriate for this data.

[Figure 5.9](#c05.xhtml_c5-fig-0009) shows the probability plot with individual fits of each condition. The three slopes do not look parallel. In this case, it is assumed that the failure mechanisms could be changed across different temperature conditions.

![](Images/c05f009.png)

[**Figure 5.9**](#c05.xhtml_rc5-fig-0009) Probability plots with individual fit using Minitab.

### 5.4.2 Python Practice

The components’ use condition temperature is 35 °C, and the stress condition temperature is 145 °C. The ![normal upper Delta upper H](Images/c05_0054.png)  is known to be 1.0. Calculate the acceleration factor using the Arrhenius model. In this case, Python codes can be written as shown in [Figure 5.10](#c05.xhtml_c5-fig-0010).

![](Images/c05f010.png)

[**Figure 5.10**](#c05.xhtml_rc5-fig-0010) Python codes to calculate the *AF* in the Arrhenius model.

After running all the codes, the *AF* can be reported as an output ([Figure 5.11](#c05.xhtml_c5-fig-0011)).

![](Images/c05f011.png)

[**Figure 5.11**](#c05.xhtml_rc5-fig-0011) The *AF* in the Arrhenius model with Python.

## 5.5 Summary

*   Based on the failure data from high-stress conditions, accelerated life testing projects the failure characteristics of components in normal or use conditions.
*   In accelerated testing theory, it is assumed that the same failure mechanism holds through various stress levels. The failure time is only expected to be accelerated.
*   The accelerated testing theory can be applied to various life distributions.
*   The Arrhenius model can be used when failures are accelerated based on an increase in temperature.

## Exercises

1.  **1** Describe the assumptions of accelerated life testing theory.
2.  **2** The semiconductor’s mean time to failure (MTTF) at the use condition is 5 years. In the high-stress condition with a raised temperature, the MTTF was 1000 hours. The semiconductor was operated 10 hours per day. Calculate the acceleration factor.
3.  **3** A component was tested at 135 °C as a stress condition, and the MTTF was 3000 hours. The failure data was fitted to the exponential distribution. In the typical use temperature of 25 °C, calculate the probability of failure by 30,000 hours. The acceleration factor is known to be 40.
4.  **4** Based on the description in Exercise 3, determine the reliability at 40,000 hours at the use condition.
5.  **5** Diodes were tested under the elevated temperature of 145 °C. The failure data was related to the Weibull distribution with ![normal alpha equals 2000 hours](Images/c05_0055.png) and ![normal beta equals 0.5](Images/c05_0056.png). An acceleration factor was known to be 50\. Calculate the failure rate at 30,000 hours at the use condition.
6.  **6** Based on the description in Exercise 5, determine the reliability at 45,000 hours at the use condition.
7.  **7** The table describes the failure data with three different temperature conditions. Exact failure data of 10 components was collected for each condition, and the testing was ended after 2000 hours. The failure data is fitted to the Weibull distribution. Use Minitab to construct a probability plot, and estimate the parameters of the Weibull distribution. Calculate the probability of failure by 3000 hours at the use condition.

    | **Failure Order** | **25 °C** | **75 °C** | **135 °C** |
    | --- | --- | --- | --- |
    | 1 | 500 | 200 | 50 |
    | 2 | 600 | 250 | 75 |
    | 3 | 700 | 300 | 80 |
    | 4 | 900 | 350 | 90 |
    | 5 | 1300 | 450 | 120 |
    | 6 | 1500 | 560 | 135 |
    | 7 | 2000 | 1300 | 150 |
    | 8 |  | 1400 | 170 |
    | 9 |  |  | 300 |
    | 10 |  |  | 400 |
    |  |  |  |  |

8.  **8** Based on the description in Exercise 7, apply the Arrhenius model and compare the results.

# 6
System Failure Modeling

## Chapter Overview and Learning Objectives

*   To understand the objectives and characteristics of using a reliability block diagram.
*   To understand the characteristics of the series system model, and calculate the system reliability.
*   To learn the characteristics of the parallel system model, and draw a reliability block diagram.
*   To calculate the system reliability of the combined serial–parallel system models.
*   To learn the requirements of the *k*-out-of-*n* system models, and calculate the system reliability.

To understand the characteristics of the minimal paths and minimal cuts, and calculate the system reliability.

## 6.1 Reliability Block Diagram

In previous chapters, we have been focusing on the failure characteristics of individual items. In reality, many devices and products are constructed as a system. A single smart phone consists of several hundreds of components inside. Some components could have similar failure mechanisms, whereas others could have completely different failure characteristics. This complexity is a motivation for understanding system failure modeling.

By studying system failure modeling, we can explore several questions:

*   How do different designs of the system affect the overall reliability?
*   What are the benefits of redundant design?
*   What is the proper design (parallel or series) of components to achieve the desired reliability?

Reliability block diagrams are a graphical way to demonstrate the system. Components are connected in terms of reliability, which could often be different from how components are physically related. [Figure 6.1](#c06.xhtml_c6-fig-0001) shows an example of the reliability block diagrams of a simplified computer system. If the power supply fails, it will affect the reliability of the computer. If one fan fails, the computer may still operate. Based on the reliability block diagram, we could understand the effect of each component’s failure or success on the whole system’s failure or success.

![](Images/c06f001.png)

[**Figure 6.1**](#c06.xhtml_rc6-fig-0001) The reliability block diagram of a computer system.

## 6.2 Series System Model

The series system model is one of the most commonly used models in reliability. The system consists of independent components. If any component fails, the whole system also fails. The series system model is also called a first fail model or chain model ([Figure 6.2](#c06.xhtml_c6-fig-0002)).

![](Images/c06f002.png)

[**Figure 6.2**](#c06.xhtml_rc6-fig-0002) Series system model.

To calculate the system’s reliability in the series system model, the joint probability can be considered. The joint probability is the probability of multiple events occurring simultaneously. If events are independent, the multiplication rule can be applied.

Given here is the equation to calculate the system reliability. This represents the probability that all components survive simultaneously by time *t*.

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals product Underscript i equals 1 Overscript n Endscripts upper R Subscript i Baseline left-parenthesis t right-parenthesis equals upper R 1 left-parenthesis t right-parenthesis times upper R 2 left-parenthesis t right-parenthesis times midline-horizontal-ellipsis times upper R Subscript n Baseline left-parenthesis t right-parenthesis](Images/c06_0001.png) (6.1)

To understand the failure of the system, the union probability can be considered. The union probability is the probability that either of multiple events may occur.

Here is the equation to be driven to calculate the probability of failure of the system. If one of the components fails, it leads to the whole system’s failure.

![upper F Subscript s Baseline left-parenthesis t right-parenthesis equals upper F 1 left-parenthesis t right-parenthesis plus upper F 2 left-parenthesis t right-parenthesis minus upper F 1 left-parenthesis t right-parenthesis upper F 2 left-parenthesis t right-parenthesis](Images/c06_0002.png)![upper F Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus left-parenthesis 1 minus upper F 1 left-parenthesis t right-parenthesis right-parenthesis left-parenthesis 1 minus upper F 2 left-parenthesis t right-parenthesis right-parenthesis](Images/c06_0003.png)![upper F Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus product Underscript i equals 1 Overscript n Endscripts left-parenthesis 1 minus upper F Subscript i Baseline left-parenthesis t right-parenthesis right-parenthesis](Images/c06_0004.png) (6.2)

**Example 6.1** In the series system model, each component has identical reliability of 0.90\. Calculate the system reliability, as the number of components increases in the system ([Table 6.1](#c06.xhtml_c6-tbl-0001)).

| **Number of Components** | **System Reliability** |
| --- | --- |
| 1 |  |
| 2 |  |
| 4 |  |
| 6 |  |
| 8 |  |
| 10 |  |
|  |  |

[**Table 6.1**](#c06.xhtml_rc6-tbl-0001) The series system model’s reliability by the number of components.

**Answer:**

As seen in the table, as the number of components increases, the system reliability is dramatically decreased. This indicates that each component should have high reliability, especially when the series system has many components.

| **Number of Components** | **System Reliability** |
| --- | --- |
| 1 | 0.9 |
| 2 | 0.81 |
| 4 | 0.6561 |
| 6 | 0.5314 |
| 8 | 0.4305 |
| 10 | 0.3487 |
|  |  |

**Example 6.2** Three components are connected in a series of the system. The first component has a reliability of 0.90, the second component shows reliability of 0.95, and the third component has a reliability of 0.85 by 1000 hours. Calculate the overall reliability of the system by 1000 hours.

**Answer:**

![upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals upper R 1 left-parenthesis 1000 right-parenthesis times upper R 2 left-parenthesis 1000 right-parenthesis times upper R 3 left-parenthesis 1000 right-parenthesis equals 0.90 times 0.95 times 0.85 equals 0.727](Images/c06_0005.png)

An exponential distribution can be applied to the series system model. The equation of the overall reliability of the system is

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals product Underscript i equals 1 Overscript n Endscripts upper R Subscript i Baseline left-parenthesis t right-parenthesis equals product Underscript i equals 1 Overscript n Endscripts e Superscript minus lamda Super Subscript i Superscript t Baseline equals e Superscript minus sigma-summation Underscript i equals 1 Overscript n Endscripts lamda Super Subscript i Superscript t Baseline](Images/c06_0006.png) (6.3)

**Example 6.3** The series system model consists of three components. Each component’s failure characteristics are related to the exponential distribution. The failure rate of the three components is 0.0005, 0.0001, and 0.0015\. Calculate the reliability of the system by 1000 hours.

**Answer:**

![upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals e Superscript minus sigma-summation Underscript i equals 1 Overscript n Endscripts lamda Super Subscript i Superscript t Baseline equals e Superscript minus left-parenthesis 0.0005 plus 0.0001 plus 0.0015 right-parenthesis times 1000 Baseline equals 0.1225](Images/c06_0007.png)

**Example 6.4** The series system model consists of four components. Each component is independent and has an identical constant failure rate. The reliability of the system after 1000 hours is 0.90. Calculate the mean time to failure of an individual component.

**Answer:**

![upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals e Superscript minus sigma-summation Underscript i equals 1 Overscript n Endscripts lamda Super Subscript i Superscript t Baseline equals e Superscript minus left-parenthesis 4 times lamda times 1000 right-parenthesis Baseline equals 0.90](Images/c06_0008.png)![lamda equals StartFraction minus ln 0.90 Over 4000 EndFraction equals 0.0000263](Images/c06_0009.png)![MTTF equals StartFraction 1 Over 0.0000263 EndFraction equals 38022.8 hours](Images/c06_0010.png)

The Weibull distribution can also be applied to the series system model. The equation of the system reliability is as follows:

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals product Underscript i equals 1 Overscript n Endscripts e Superscript minus left-parenthesis StartFraction t Over alpha Super Subscript i Superscript EndFraction right-parenthesis Super Superscript beta Super Super Subscript i Super Superscript Superscript Baseline equals e Superscript minus sigma-summation Underscript i equals 1 Overscript n Endscripts left-parenthesis StartFraction t Over alpha Super Subscript i Superscript EndFraction right-parenthesis Super Superscript beta Super Super Subscript i Super Superscript Superscript Baseline](Images/c06_0011.png) (6.4)

**Example 6.5** The vehicle’s axle system consists of left and right axles. The failure characteristics of these axles are related to the Weibull distribution with a shape parameter of 2.0\. The characteristic life of each axle is 5000 and 6000 days. Calculate the reliability of the axle system by 3000 days.

**Answer:**

![upper R Subscript s Baseline left-parenthesis 3000 right-parenthesis equals e Superscript minus sigma-summation Underscript i equals 1 Overscript n Endscripts left-parenthesis StartFraction t Over alpha Super Subscript i Superscript EndFraction right-parenthesis Super Superscript beta Super Super Subscript i Baseline equals e Superscript minus left-parenthesis StartFraction 3000 Over 5000 EndFraction right-parenthesis squared Baseline times e Superscript minus left-parenthesis StartFraction 3000 Over 6000 EndFraction right-parenthesis squared Baseline equals 0.5434](Images/c06_0012.png)

The lognormal distribution and normal distribution can also be applied to the series system model. The approach is similar to how exponential and Weibull distributions were applied.

## 6.3 Parallel System Model

The parallel system model is the opposite of the series system model ([Figure 6.3](#c06.xhtml_c6-fig-0003)). In a parallel system the system survives until the last component fails. The parallel system model is commonly applied in the aerospace industry. The support cables in bridges are another example of the parallel system model.

![](Images/c06f003.png)

[**Figure 6.3**](#c06.xhtml_rc6-fig-0003) Parallel system model.

The parallel system has advantages in maintaining reliability. For instance, computer systems in the space shuttle are replicated with several backup copies. However, there is a trade-off between cost and reliability. If the number of parallel components increased, the cost would increase as well.

In the parallel system model, there are two different types of redundancy.

Active redundancy represents a standard parallel system. All components in the system operate simultaneously. Passive or standby redundancy means that some components are inactive during the system operation. These parts will be operated only when existing active parts fail. A backup standby generator in a building could be an example.

We will focus on active redundancy in this book. The joint probability can be applied to calculate the probability of failure. This means that the system would only fail when all components fail.

![upper F Subscript s Baseline left-parenthesis t right-parenthesis equals product Underscript i equals 1 Overscript n Endscripts upper F Subscript i Baseline left-parenthesis t right-parenthesis equals upper F 1 left-parenthesis t right-parenthesis times upper F 2 left-parenthesis t right-parenthesis times midline-horizontal-ellipsis times upper F Subscript n Baseline left-parenthesis t right-parenthesis](Images/c06_0013.png) (6.5)

The union probability can be applied to calculate the system reliability.

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus product Underscript i equals 1 Overscript n Endscripts left-parenthesis 1 minus upper R Subscript i Baseline left-parenthesis t right-parenthesis right-parenthesis](Images/c06_0014.png) (6.6)

**Example 6.6** In the parallel system model, each component has identical reliability of 0.90\. Calculate the system reliability, as the number of components in the system increases ([Table 6.2](#c06.xhtml_c6-tbl-0002)).

[**Table 6.2**](#c06.xhtml_rc6-tbl-0002) The parallel system model’s reliability by the number of components.

| **Number of Components** | **System Reliability** |
| --- | --- |
| 1 |  |
| 2 |  |
| 4 |  |
| 6 |  |
|  |  |

**Answer:**

As seen in the table, as the number of components increased, the system reliability increased as well.

| **Number of Components** | **System Reliability** |
| --- | --- |
| 1 | 0.9 |
| 2 | 0.99 |
| 4 | 0.9999 |
| 6 | 0.999999 |
|  |  |

**Example 6.7** Three components are connected in parallel in the system. The first component has a reliability of 0.90, the second component shows reliability of 0.95, and the third component has a reliability of 0.85, each by 1000 hours. Calculate the overall reliability of the system by 1000 hours.

**Answer:**

![upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals 1 minus left-parenthesis 1 minus 0.90 right-parenthesis left-parenthesis 1 minus 0.95 right-parenthesis left-parenthesis 1 minus 0.85 right-parenthesis equals 0.99925](Images/c06_0015.png)

The exponential distribution can be applied to the parallel system model. If all components exhibit constant failure rates, the overall reliability of the system can be calculated as

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus product Underscript i equals 1 Overscript n Endscripts left-bracket 1 minus e Superscript minus lamda Super Subscript i Superscript t Baseline right-bracket](Images/c06_0016.png) (6.7)

**Example 6.8** The parallel system model consists of three components. Each component’s failure characteristics are related to the exponential distribution. The failure rate of each component is 0.0005, 0.0001, and 0.0015\. Calculate the reliability of the system by 1000 hours.

**Answer:**

![upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals 1 minus left-bracket left-parenthesis 1 minus e Superscript minus left-parenthesis 0.0005 right-parenthesis times left-parenthesis 1000 right-parenthesis Baseline right-parenthesis left-parenthesis 1 minus e Superscript minus left-parenthesis 0.0001 right-parenthesis times left-parenthesis 1000 right-parenthesis Baseline right-parenthesis left-parenthesis 1 minus e Superscript minus left-parenthesis 0.0015 right-parenthesis times left-parenthesis 1000 right-parenthesis Baseline right-parenthesis right-bracket equals 0.9709](Images/c06_0017.png)

The Weibull distribution can also be applied to the parallel system model. If each component of the system shows failure characteristics related to the Weibull distribution, the system reliability can be calculated as

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus product Underscript i equals 1 Overscript n Endscripts left-bracket 1 minus e Superscript minus left-parenthesis StartFraction t Over alpha Super Subscript i Superscript EndFraction right-parenthesis Super Superscript beta Super Super Subscript i Super Superscript Superscript Baseline right-bracket](Images/c06_0018.png) (6.8)

**Example 6.9** A light fixture consists of three identical light bulbs that are connected in parallel. Each bulb exhibits a Weibull failure distribution with ![beta equals 0.75](Images/c06_0019.png) , and a characteristic life is 10 months. Calculate the reliability of a light fixture by 1 year.

**Answer:**

![upper R Subscript s Baseline left-parenthesis 12 right-parenthesis equals 1 minus left-bracket 1 minus e Superscript minus left-parenthesis StartFraction 12 Over 10 EndFraction right-parenthesis Super Superscript 0.75 Superscript Baseline right-bracket left-bracket 1 minus e Superscript minus left-parenthesis StartFraction 12 Over 10 EndFraction right-parenthesis Super Superscript 0.75 Superscript Baseline right-bracket left-bracket 1 minus e Superscript minus left-parenthesis StartFraction 12 Over 10 EndFraction right-parenthesis Super Superscript 0.75 Superscript Baseline right-bracket equals 0.6824](Images/c06_0020.png)

**Example 6.10** Calculate the minimum number of redundant light bulbs to achieve system reliability of 0.90\. Each bulb has a reliability of 0.6 and they are connected in parallel.

**Answer:**

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus left-parenthesis 1 minus 0.6 right-parenthesis Superscript n Baseline equals 0.90](Images/c06_0021.png)![0.4 Superscript n Baseline equals 0.1](Images/c06_0022.png)![normal n equals StartFraction ln 0.1 Over ln 0.4 EndFraction equals 2.51 equals ampersand gt semicolon 3 bulbs](Images/c06_0023.png)

## 6.4 Combined Serial–Parallel System Model

We have discussed the series and parallel system models. A system often contains components connected in both series and parallel. In this case, the system could be divided into several subsystems to calculate the system reliability.

**Example 6.11** As seen in [Figure 6.4](#c06.xhtml_c6-fig-0004), the system consists of three components connected both in series and in parallel. The reliability by 1000 hours of the three components is 0.9, 0.95, and 0.9\. Calculate the system reliability by 1000 hours.

![](Images/c06f004.png)

[**Figure 6.4**](#c06.xhtml_rc6-fig-0004) Combined serial–parallel system model with three components.

**Answer:**

![For components 1 and 2](Images/c06_0024.png)![upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals 0.9 times 0.95 equals 0.855](Images/c06_0025.png)![upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals 1 minus left-parenthesis 1 minus 0.855 right-parenthesis left-parenthesis 1 minus 0.9 right-parenthesis equals 0.9855](Images/c06_0026.png)

**Example 6.12** As seen in [Figure 6.5](#c06.xhtml_c6-fig-0005), the system consists of components connected in both series and parallel. Each component’s reliability by 10 months is shown in the figure. Calculate the overall system reliability.

![](Images/c06f005.png)

[**Figure 6.5**](#c06.xhtml_rc6-fig-0005) Combined serial–parallel system model.

**Answer:**

![upper R Subscript upper C minus upper E Baseline left-parenthesis 10 right-parenthesis equals 1 minus left-parenthesis 1 minus 0.9 right-parenthesis left-parenthesis 1 minus 0.8 right-parenthesis equals 0.98](Images/c06_0027.png)![upper R Subscript upper B minus upper C minus upper E Baseline left-parenthesis 10 right-parenthesis equals 0.8 times 0.98 equals 0.784](Images/c06_0028.png)![upper R Subscript upper B minus upper D Baseline left-parenthesis 10 right-parenthesis equals 0.9 times 0.8 equals 0.72](Images/c06_0029.png)![upper R Subscript upper B minus upper F Baseline left-parenthesis 10 right-parenthesis equals 1 minus left-parenthesis 1 minus 0.784 right-parenthesis left-parenthesis 1 minus 0.72 right-parenthesis equals 0.93952](Images/c06_0030.png)![upper R Subscript upper A minus upper F Baseline left-parenthesis 10 right-parenthesis equals 0.9 times 0.93952 equals 0.8456](Images/c06_0031.png)

The combined system has two different options, including high-level redundancy and low-level redundancy. For high-level redundancy, the entire system could be connected in parallel. For low-level redundancy, each component could be connected in parallel.

**Example 6.13** A company has two choices of constructing a combined system ([Figure 6.6](#c06.xhtml_c6-fig-0006)). The system would consist of three components, and these components could be in parallel with either high-level redundancy or low-level redundancy. Each component has the same reliability of 0.90. Calculate the system reliability of each case, and choose the system that could lead to higher system reliability.

![](Images/c06f006.png)

[**Figure 6.6**](#c06.xhtml_rc6-fig-0006) High-level and low-level redundancy models.

**Answer:**

High-level redundancy: ![upper R Subscript s Baseline equals 1 minus left-parenthesis 1 minus upper R Subscript upper A Baseline upper R Subscript upper B Baseline upper R Subscript upper C Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper A Baseline upper R Subscript upper B Baseline upper R Subscript upper C Baseline right-parenthesis equals 1 minus left-parenthesis 1 minus 0.9 cubed right-parenthesis squared equals 0.927](Images/c06_0032.png)

Low-level redundancy:

![StartLayout 1st Row upper R Subscript s Baseline equals left-bracket 1 minus left-parenthesis 1 minus upper R Subscript upper A Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper A Baseline right-parenthesis right-bracket left-bracket 1 minus left-parenthesis 1 minus upper R Subscript upper B Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper B Baseline right-parenthesis right-bracket left-bracket 1 minus left-parenthesis 1 minus upper R Subscript upper C Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper C Baseline right-parenthesis right-bracket equals left-bracket 1 minus left-parenthesis 1 minus 0.9 right-parenthesis squared right-bracket cubed 2nd Row equals 0.970 EndLayout](Images/c06_0033.png)

The low-level redundancy system shows higher reliability than the high-level redundancy system.

## 6.5 *k*-out-of-*n* System Model

The *k*-out-of-*n* system model is a special case of the series and parallel systems. The system requires that at least *k* components should survive out of *n* components. For the extreme case, if *k* is 1, the system is the same as a parallel system model. If *k* is *n*, it is identical to the series system model. For instance, an airplane includes four engines. If at least two engines are required to operate for the aircraft’s survival, it could be written as a 2-out-of-4 system.

The reliability of the system can be calculated using the binomial formula.

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals sigma-summation Underscript i equals k Overscript n Endscripts StartBinomialOrMatrix n Choose i EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis Superscript i Baseline upper F left-parenthesis t right-parenthesis Superscript n minus i](Images/c06_0034.png)![StartBinomialOrMatrix n Choose i EndBinomialOrMatrix equals StartFraction factorial Over i factorial left-parenthesis n minus i right-parenthesis factorial EndFraction](Images/c06_0035.png) (6.9)

For example, for the 2-out-of-4 system, the reliability can be written as

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals sigma-summation Underscript i equals 2 Overscript 4 Endscripts StartBinomialOrMatrix 4 Choose i EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis Superscript i Baseline upper F left-parenthesis t right-parenthesis Superscript 4 minus i Baseline equals StartBinomialOrMatrix 4 Choose 2 EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis squared upper F left-parenthesis t right-parenthesis squared plus StartBinomialOrMatrix 4 Choose 3 EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis cubed upper F left-parenthesis t right-parenthesis Superscript 1 Baseline plus StartBinomialOrMatrix 4 Choose 4 EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis Superscript 4 Baseline upper F left-parenthesis t right-parenthesis Superscript 0 Baseline](Images/c06_0036.png) (6.10)

**Example 6.14** In a robot assembly, the system includes three identical robot arms. To maintain the operation of the assembly line, at least two robot arms should function. Each robot arm’s reliability by 1000 hours is 0.90. Calculate the system reliability by 1000 hours.

**Answer:**

The reliability block diagram (RBD) can be illustrated as in [Figure 6.7](#c06.xhtml_c6-fig-0007).

![StartLayout 1st Row upper R Subscript s Baseline left-parenthesis 1000 right-parenthesis equals sigma-summation Underscript i equals 2 Overscript 3 Endscripts StartBinomialOrMatrix 3 Choose i EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis Superscript i Baseline upper F left-parenthesis t right-parenthesis Superscript 3 minus i Baseline equals StartBinomialOrMatrix 3 Choose 2 EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis squared upper F left-parenthesis t right-parenthesis Superscript 1 Baseline plus StartBinomialOrMatrix 3 Choose 3 EndBinomialOrMatrix upper R left-parenthesis t right-parenthesis cubed upper F left-parenthesis t right-parenthesis Superscript 0 Baseline equals StartBinomialOrMatrix 3 Choose 2 EndBinomialOrMatrix 0.9 squared 0.1 Superscript 1 Baseline plus StartBinomialOrMatrix 3 Choose 3 EndBinomialOrMatrix 0.9 cubed 0.1 Superscript 0 Baseline 2nd Row equals 0.972 EndLayout](Images/c06_0037.png)![](Images/c06f007.png)

[**Figure 6.7**](#c06.xhtml_rc6-fig-0007) 2-out-of-3 system model.

The exponential distribution can be applied to the *k*-out-of-*n* system model. The system reliability can be calculated as

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals sigma-summation Underscript i equals k Overscript n Endscripts StartBinomialOrMatrix n Choose i EndBinomialOrMatrix e Superscript minus lamda i t Baseline left-bracket 1 minus e Superscript minus lamda t Baseline right-bracket Superscript n minus i Baseline](Images/c06_0038.png) (6.11)

**Example 6.15** A web server system consists of four identical servers. At least three of them should function to make the web server system operational. Each server’s failure characteristics are based on the exponential distribution with ![lamda equals 0.000003](Images/c06_0039.png) per hour. Calculate the system’s reliability by 10,000 hours.

**Answer:**

![StartLayout 1st Row upper R Subscript s Baseline left-parenthesis 10000 right-parenthesis equals sigma-summation Underscript i equals 3 Overscript 4 Endscripts StartBinomialOrMatrix 4 Choose i EndBinomialOrMatrix e Superscript negative 0.000003 times i times 10000 Baseline left-bracket 1 minus e Superscript negative 0.000003 times 10000 Baseline right-bracket Superscript 4 minus i Baseline 2nd Row equals StartBinomialOrMatrix 4 Choose 3 EndBinomialOrMatrix e Superscript negative 0.000003 times 3 times 10000 Baseline left-bracket 1 minus e Superscript negative 0.000003 times 10000 Baseline right-bracket Superscript 1 Baseline 3rd Row plus StartBinomialOrMatrix 4 Choose 4 EndBinomialOrMatrix e Superscript negative 0.000003 times 4 times 10000 Baseline left-bracket 1 minus e Superscript negative 0.000003 times 10000 Baseline right-bracket Superscript 0 Baseline equals 0.995 EndLayout](Images/c06_0040.png)

## 6.6 Minimal Paths and Minimal Cuts

Minimal paths and minimal cuts are important information for designing the structure of the system. A path means that the system operates when a sequence of all components operates. A minimal path means that every component in the path is critical to the operation of the system. In other words, if any component in the path fails, the system will no longer operate.

**Example 6.16** A bridge structure was constructed as seen in [Figure 6.8](#c06.xhtml_c6-fig-0008). Determine the minimal paths of the system.

![](Images/c06f008.png)

[**Figure 6.8**](#c06.xhtml_rc6-fig-0008) A bridge structure.

**Answer:**

The minimal paths are as follows:

![left-parenthesis upper A comma upper B right-parenthesis comma left-parenthesis upper A comma upper C comma upper E right-parenthesis comma left-parenthesis upper D comma upper E right-parenthesis comma left-parenthesis upper D comma upper C comma upper B right-parenthesis](Images/c06_0041.png)

**Example 6.17** Based on the bridge structure of Example 6.16, calculate the system reliability using minimal paths.

**Answer:**

The RBD can be drawn as in [Figure 6.9](#c06.xhtml_c6-fig-0009).

![](Images/c06f009.png)

[**Figure 6.9**](#c06.xhtml_rc6-fig-0009) RBD of a bridge structure.

The system reliability can be calculated as follows:

![upper R Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus left-parenthesis 1 minus upper R Subscript upper A Baseline left-parenthesis t right-parenthesis upper R Subscript upper B Baseline left-parenthesis t right-parenthesis right-parenthesis left-parenthesis 1 minus upper R Subscript upper A Baseline left-parenthesis t right-parenthesis upper R Subscript upper C Baseline left-parenthesis t right-parenthesis upper R Subscript upper E Baseline left-parenthesis t right-parenthesis right-parenthesis left-parenthesis 1 minus upper R Subscript upper D Baseline left-parenthesis t right-parenthesis upper R Subscript upper E Baseline left-parenthesis t right-parenthesis right-parenthesis left-parenthesis 1 minus upper R Subscript upper D Baseline left-parenthesis t right-parenthesis upper R Subscript upper C Baseline left-parenthesis t right-parenthesis upper R Subscript upper B Baseline left-parenthesis t right-parenthesis right-parenthesis](Images/c06_0042.png)

**Example 6.18** Three components are connected in series and in parallel as seen in [Figure 6.10](#c06.xhtml_c6-fig-0010). Identify the minimal paths and calculate the system reliability.

![](Images/c06f010.png)

[**Figure 6.10**](#c06.xhtml_rc6-fig-0010) Combined serial–parallel system model with three components.

**Answer:**

The minimal paths are as follows:

![left-parenthesis normal upper A right-parenthesis comma left-parenthesis upper B comma upper C right-parenthesis](Images/c06_0043.png)

The system reliability can be calculated as

![upper R Subscript s Baseline equals 1 minus left-bracket left-parenthesis 1 minus 0.9 right-parenthesis left-parenthesis 1 minus 0.8 times 0.8 right-parenthesis right-bracket equals 0.964](Images/c06_0044.png)

**Example 6.19** A system consists of the *k*-out-of-*n* system and the series system model as seen in [Figure 6.11](#c06.xhtml_c6-fig-0011). Determine the minimal paths of the system, and construct the equation to calculate the system reliability.

![](Images/c06f011.png)

[**Figure 6.11**](#c06.xhtml_rc6-fig-0011) Combined serial–parallel system model including *k*-out-of-*n* system model.

**Answer:**

The minimal paths are as follows:

![left-parenthesis upper A comma upper B comma upper C comma upper E right-parenthesis comma left-parenthesis upper A comma upper B comma upper D comma upper E right-parenthesis comma left-parenthesis upper A comma upper C comma upper D comma upper E right-parenthesis](Images/c06_0045.png)

The RBD can be drawn ([Figure 6.12](#c06.xhtml_c6-fig-0012)).

![](Images/c06f012.png)

[**Figure 6.12**](#c06.xhtml_rc6-fig-0012) RBD of the minimal paths.

The system reliability can be calculated:

![upper R Subscript s Baseline equals 1 minus left-parenthesis 1 minus upper R Subscript upper A Baseline upper R Subscript upper B Baseline upper R Subscript upper C Baseline upper R Subscript upper E Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper A Baseline upper R Subscript upper B Baseline upper R Subscript upper D Baseline upper R Subscript upper E Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper A Baseline upper R Subscript upper C Baseline upper R Subscript upper D Baseline upper R Subscript upper E Baseline right-parenthesis](Images/c06_0046.png)

A cut is the opposite concept of a path. A cut means that a failure of the component in the sequence would result in system failure. A minimal cut means that all components in a sequence must fail to make the system fail. Information on minimal cut sets can be helpful to understand the structural vulnerability of the system. If the system consists of numerous cut sets, the system will exhibit high vulnerability. In addition, if there is a single point failure in the system, this could lead to high vulnerability of the system. Minimal cut set information can help to diagnose this vulnerability.

The fault tree diagram is a concept opposite to the reliability block diagram (RBD). While the RBD considers the survival or reliability of a system, the fault tree diagram addresses the failure characteristics of the system. The fault tree diagram could be closely related to the minimal cut sets.

**Example 6.20** A system is constructed with series and parallel system models as seen in [Figure 6.13](#c06.xhtml_c6-fig-0013). Determine the minimal cuts and construct the fault tree diagram. Convert the fault tree diagram to the RBD.

![](Images/c06f013.png)

[**Figure 6.13**](#c06.xhtml_rc6-fig-0013) Combined serial–parallel system model with four components.

**Answer:**

The minimal cuts are as follows:

![left-parenthesis upper A comma upper B comma upper C right-parenthesis comma left-parenthesis upper A comma upper B comma upper D right-parenthesis](Images/c06_0047.png)

The fault tree diagram can be constructed as seen in [Figure 6.14](#c06.xhtml_c6-fig-0014).

![](Images/c06f014.png)

[**Figure 6.14**](#c06.xhtml_rc6-fig-0014) The fault tree diagram.

The fault tree diagram can be converted to an RBD as seen in [Figure 6.15](#c06.xhtml_c6-fig-0015).

![](Images/c06f015.png)

[**Figure 6.15**](#c06.xhtml_rc6-fig-0015) Converting the fault tree diagram to an RBD.

**Example 6.21** A system is constructed with a bridge structure ([Figure 6.16](#c06.xhtml_c6-fig-0016)). Determine the minimal cuts and draw an RBD. Construct an equation to calculate the system reliability.

![](Images/c06f016.png)

[**Figure 6.16**](#c06.xhtml_rc6-fig-0016) The bridge structure with five components.

**Answer:**

The minimal cuts are as follows:

![left-parenthesis upper A comma upper D right-parenthesis comma left-parenthesis upper B comma upper E right-parenthesis comma left-parenthesis upper A comma upper C comma upper E right-parenthesis comma left-parenthesis upper D comma upper C comma upper B right-parenthesis](Images/c06_0048.png)

The RBD can be drawn as seen in [Figure 6.17](#c06.xhtml_c6-fig-0017).

![](Images/c06f017.png)

[**Figure 6.17**](#c06.xhtml_rc6-fig-0017) The RBD of minimal cuts.

The system reliability can be calculated as

![StartLayout 1st Row upper R Subscript s Baseline left-parenthesis t right-parenthesis equals left-bracket 1 minus left-parenthesis 1 minus upper R Subscript upper A Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper D Baseline right-parenthesis right-bracket left-bracket 1 minus left-parenthesis 1 minus upper R Subscript upper B Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper E Baseline right-parenthesis right-bracket 2nd Row left-bracket 1 minus left-parenthesis 1 minus upper R Subscript upper A Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper C Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper E Baseline right-parenthesis right-bracket left-bracket 1 minus left-parenthesis 1 minus upper R Subscript upper D Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper C Baseline right-parenthesis left-parenthesis 1 minus upper R Subscript upper B Baseline right-parenthesis right-bracket EndLayout](Images/c06_0049.png)

Based on the information of minimal paths and minimal cuts, the upper and lower bounds of the system can be determined. The upper bound of the reliability can be determined by considering the minimal path sets. The lower bound of the reliability can be calculated using the minimal cut sets.

**Example 6.22** Identify the minimal path sets and minimal cut sets ([Figure 6.18](#c06.xhtml_c6-fig-0018)). Calculate the lower and upper bounds of reliabilities.

![](Images/c06f018.png)

[**Figure 6.18**](#c06.xhtml_rc6-fig-0018) Combined serial–parallel system model with four components.

**Answer:**

The minimal paths are as follows:

![left-parenthesis upper A comma upper B comma upper D right-parenthesis comma left-parenthesis upper A comma upper C comma upper D right-parenthesis](Images/c06_0050.png)

The minimal cuts are

![left-parenthesis normal upper A right-parenthesis comma left-parenthesis normal upper D right-parenthesis comma left-parenthesis upper B comma upper C right-parenthesis](Images/c06_0051.png)

The lower bound can be calculated using minimal cut sets.

![Lower bounds upper R Subscript s Baseline equals left-parenthesis 0.95 right-parenthesis left-parenthesis 0.98 right-parenthesis left-bracket 1 minus left-parenthesis 1 minus 0.9 left-parenthesis 1 minus 0.9 right-parenthesis right-bracket equals 0.92169](Images/c06_0052.png)

The upper bound can be calculated using minimal path sets.

![Upper bounds upper R Subscript s Baseline equals 1 minus left-bracket 1 minus left-parenthesis 0.95 right-parenthesis left-parenthesis 0.9 right-parenthesis left-parenthesis 0.98 right-parenthesis right-bracket squared equals 0.9737](Images/c06_0053.png)

## 6.7 Summary

*   Reliability block diagrams (RBD) are a graphical way to demonstrate a system. Components are connected in terms of reliability.
*   The series system model consists of independent components. If any component fails, the whole system also fails. The series system model is also called a first fail model or chain model.
*   The parallel system model is the opposite of the series system model. In the parallel system model, a system survives until the last component fails.
*   A system often contains components connected in both series and parallel. In this case, the system could be divided into several subsystems to calculate the system reliability.
*   The *k*-out-of-*n* system model is a special case of the series and parallel systems. The system requires that at least *k* components should survive out of *n* components.
*   A minimal path means that every component in the path is critical to the operation of the system. In other words, if any component in the path fails, the system will no longer operate.
*   A minimal cut means that all components in a sequence must fail to make the system fail. Information of minimal cut sets can be helpful to understand the structural vulnerability of the system.

### Exercises

1.  **1** The following system consists of the series and parallel system models. Each component has the same constant failure rate. Determine each component’s mean time to failure to reach the system reliability of 0.80 by 80 hours.![](Images/c06unf001.png)
2.  **2** Calculate the system reliability of the following system. The reliability of component 1, 2, and 3 is 0.95, 0.97, and 0.96, respectively.![](Images/c06unf002.png)
3.  **3** A pump system includes three identical pumps. At least two pumps should operate properly to make the whole system function. Each pump’s reliability by 1000 hours is 0.90\. Calculate the system reliability by 1000 hours.
4.  **4** Describe the differences between high-level redundancy and low-level redundancy models.
5.  **5** Determine the minimal cuts of the following system. Draw a fault tree diagram.![](Images/c06unf003.png)
6.  **6** Determine the minimal paths of the following system. Draw a reliability block diagram.![](Images/c06unf003.png)
7.  **7** Discuss the differences between the reliability block diagram and the fault tree diagram.
8.  **8** Calculate the lower bound and upper bound of the reliability in the following system. Each component has identical reliability of 0.85.![](Images/c06unf005.png)

# 7
Repairable Systems

## Chapter Overview and Learning Objectives

*   To understand the objective and definition of corrective maintenance and preventive maintenance.
*   To learn a measure of repairable systems, such as the mean time between failure and mean time to repair.
*   To understand the concept of availability and differentiate different availability measures, including inherence availability, achieved availability, and operational availability.
*   To understand the fundamental concept of maintainability.
*   To determine the optimal preventive maintenance schedule to minimize the total cost.

## 7.1 Corrective Maintenance

In previous chapters, we assumed that failed products were discarded and were not repaired to bring them back to their original condition. However, in real life, components are often repaired and returned to operation. In that case, the maintenance and availability of the components and systems are important concerns. We can explore several questions:

*   How long does it take for the component to be repaired?
*   What are the repair characteristics of the components (a repair probability distribution)?
*   How often should we perform maintenance to maintain the desired reliability of the components or systems?

We could initially discuss maintenance. Maintenance can be categorized into corrective maintenance and preventive maintenance.

Corrective maintenance focuses on correcting the failures of the components. It is considered a reactive process because it is only conducted when failure is observed. This means that corrective maintenance is performed at unpredictable intervals since the occurrence of failure is often difficult to predict. As a quantitative measure, the mean time to repair (MTTR) could be calculated. The maintenance goal is to minimize the MTTR and restore the component and system to a satisfactory condition.

## 7.2 Preventive Maintenance

Preventive maintenance is the opposite of corrective maintenance and is an activity to replace or repair components before they fail. The goal is to maintain the system operation in a satisfactory manner without pausing the operation due to failures. For instance, servicing (cleaning and lubrication) and inspection activities could be performed. Scheduling is an important matter in preventive maintenance since it is critically related to the cost. Based on the historical failure or repair data of the components, the ideal intervals of preventive maintenance could be determined.

## 7.3 Mean Time between Failures

The mean time between failures (MTBF) is a measure to quantify the amount of operation times between failures. The design goal is to increase the MTBF as much as possible. Here is the formula to calculate the MTBF:

![MTBF equals StartFraction Operating time Over Number of failures EndFraction](Images/c07_0001.png) (7.1)

[Figure 7.1](#c07.xhtml_c7-fig-0001) illustrates examples of failure and repair in a system.

![](Images/c07f001.png)

[**Figure 7.1**](#c07.xhtml_rc7-fig-0001) Illustration of the mean time between failures.

## 7.4 Mean Time to Repair

The mean time to repair (MTTR) is another measure to evaluate the efficiency of corrective maintenance. The design goal is to minimize the MTTR to return the system to its original condition as soon as possible. The equation of the MTTR is as follows:

![MTTR equals StartFraction Downtime Over Number of failures EndFraction](Images/c07_0002.png) (7.2)

**Example 7.1** Based on the system’s operation described in [Figure 7.2](#c07.xhtml_c7-fig-0002), calculate the MTBF and MTTR.

![](Images/c07f002.png)

[**Figure 7.2**](#c07.xhtml_rc7-fig-0002) The illustration of the mean time between failure and mean time to repair.

**Answer:**

![MTBF equals StartFraction Operating time Over Number of failures EndFraction equals StartFraction 100 plus 280 Over 3 EndFraction equals 126.67 hours](Images/c07_0003.png)![MTTR equals StartFraction Downtime Over Number of failures EndFraction equals StartFraction 50 plus 120 plus 50 Over 3 EndFraction equals 73.33 hours](Images/c07_0004.png)

## 7.5 Availability

Availability is the probability that a system is in operation when requested for use. The availability could be affected by the reliability and maintainability of the system. The availability can be calculated as:

![Availability equals StartFraction Uptime Over Uptime plus Downtime EndFraction](Images/c07_0005.png) (7.3)

Depending on the types of downtime, there are some variations of availability measures.

### 7.5.1 Inherent Availability

Inherent availability only considers corrective maintenance as a downtime, which means that it includes preventive maintenance and other administrative downtimes when calculating availability. The equation of the inherent availability is as follows:

![upper A Subscript upper I Baseline equals StartFraction MTBF Over MTBF plus MTTR EndFraction](Images/c07_0006.png) (7.4)

**Example 7.2** A computer server’s time between failures is related to the exponential distribution with ![lamda equals 0.8](Images/c07_0007.png) . The average time to repair the server is 5 hours. Calculate the inherent availability of the computer server.

**Answer:**

![MTBF equals StartFraction 1 Over 0.8 EndFraction equals 1.25 hours](Images/c07_0008.png)![upper A Subscript upper I Baseline equals StartFraction MTBF Over MTBF plus MTTR EndFraction equals StartFraction 1.25 Over 1.25 plus 5 EndFraction equals 0.2](Images/c07_0009.png)

### 7.5.2 Achieved Availability

Achieved availability considers both corrective maintenance and preventive maintenance as downtimes. It does not consider administrative downtime. The equation for achieved availability is as follows:

![upper A Subscript upper A Baseline equals StartFraction MTBMA Over MTBMA plus MMT EndFraction](Images/c07_0010.png) (7.5)

MTBMA is the mean time between any maintenance activities. MMT is the mean maintenance time by considering both preventive and corrective maintenance.

If we assume the constant failure rate of the system, the mean time between maintenance (MTBMA) can be calculated as

![MTBMA equals StartFraction Uptime Over Number of maintenance activities EndFraction equals StartFraction 1 Over lamda plus f Subscript upper P upper M Baseline EndFraction](Images/c07_0011.png) (7.6) 

The ![lamda](Images/c07_0012.png)  is a failure rate, and it can be directly related to the corrective maintenance. The  ![f Subscript upper P upper M](Images/c07_0013.png)  is the number of preventive maintenance activities.

Mean maintenance time (MMT) can be calculated as

![MMT equals StartFraction lamda MTTR plus f Subscript upper P upper M Baseline MPMT Over lamda plus f Subscript upper P upper M Baseline EndFraction](Images/c07_0014.png) (7.7)

MTTR is the mean time to repair, and it could be considered as a mean corrective maintenance time. MPMT is the mean preventive maintenance time.

**Example 7.3** A system shows a constant failure rate of 1 failure per 300 hours of operation. The average corrective maintenance duration is 8 hours. Preventive maintenance is conducted every 600 hours of operation. The average preventive maintenance duration is 5 hours. Calculate the achieved availability of the system.

**Answer:**

![lamda equals StartFraction 1 Over 300 EndFraction equals 0.0033](Images/c07_0015.png)![f Subscript upper P upper M Baseline equals StartFraction 1 Over 600 EndFraction equals 0.0017](Images/c07_0016.png)![MTBMA equals StartFraction 1 Over lamda plus f Subscript upper P upper M Baseline EndFraction equals StartFraction 1 Over 0.0033 plus 0.0017 EndFraction equals 200 hours](Images/c07_0017.png)![MMT equals StartFraction 0.0033 times 8 plus 0.0017 times 5 Over 0.0033 plus 0.0017 EndFraction equals 6.98 zero width space hours](Images/c07_0018.png)![upper A Subscript upper A Baseline equals StartFraction MTBMA Over MTBMA plus MMT EndFraction equals StartFraction 200 Over 200 plus 6.98 EndFraction equals 0.966](Images/c07_0019.png)

### 7.5.3 Operational Availability

Operational availability considers all experienced sources of downtime, such as corrective and preventive maintenance time, and administrative downtime. This availability could be closely related to what a customer actually experiences. The equation of the operational availability is

![upper A Subscript upper O p Baseline equals StartFraction MTBMA Over MTBMA plus MDT EndFraction](Images/c07_0020.png) (7.8)

MTBMA is the mean time between maintenance activities. MDT is a mean downtime, and it could consist of all types of downtime.

**Example 7.4** A system shows the constant failure rate of 1 failure per 500 hours of operation. The average corrective maintenance duration is 15 hours. Preventive maintenance is conducted every 300 hours of operation. The average preventive maintenance duration is 8 hours. The logistics and administrative delay time is 10 hours. Calculate the operational availability of the system.

**Answer:**

![MTBMA equals StartFraction 1 Over lamda plus f Subscript upper P upper M Baseline EndFraction equals StartFraction 1 Over 0.002 plus 0.0033 EndFraction equals 188.68 zero width space hours](Images/c07_0021.png)![MMT equals StartFraction lamda MTTR plus f Subscript upper P upper M Baseline MPMT Over lamda plus f Subscript upper P upper M Baseline EndFraction equals StartFraction 0.002 times 15 plus 0.0033 times 8 Over 0.002 plus 0.0033 EndFraction equals 10.64 hours](Images/c07_0022.png)![MDT equals MMT plus Delay time equals 10.64 plus 10 equals 20.64 hours](Images/c07_0023.png)![upper A Subscript upper O p Baseline equals StartFraction MTBMA Over MTBMA plus MDT EndFraction equals StartFraction 188.68 Over 188.68 plus 20.64 EndFraction equals 0.901](Images/c07_0024.png)

### 7.5.4 System Availability

Since availability is a probability, the system availability can be calculated by considering the series and parallel models. The equation of the availability of the system in series is as follows:

![upper A Subscript s Baseline left-parenthesis t right-parenthesis equals product Underscript i equals 1 Overscript n Endscripts upper A Subscript i Baseline left-parenthesis t right-parenthesis](Images/c07_0025.png) (7.9)

The equation of the availability of the system in parallel is

![upper A Subscript s Baseline left-parenthesis t right-parenthesis equals 1 minus product Underscript i equals 1 Overscript n Endscripts left-parenthesis 1 minus upper A Subscript i Baseline left-parenthesis t right-parenthesis right-parenthesis](Images/c07_0026.png) (7.10)

**Example 7.5** A system consists of 2 components in series. Each component has the MTBF as 1000 hours and MTTR as 5 hours. Calculate the system’s inherent availability.

**Answer:**

For each component,

![upper A Subscript upper I Baseline equals StartFraction MTBF Over MTBF plus MTTR EndFraction equals StartFraction 1000 Over 1000 plus 5 EndFraction equals 0.995](Images/c07_0027.png)![upper A Subscript s Baseline equals upper A 1 upper A 2 equals 0.995 squared equals 0.99](Images/c07_0028.png)

## 7.6 Maintainability

Maintainability is the probability of repair in a specific time period. To understand the performance of maintainability, the mean time to repair (MTTR) and maintenance hours per operating hour (MH/OH) could be considered.

If we assume the constant failure rate of the system, the MH/OH can be calculated as

![StartFraction MH Over OH EndFraction equals StartFraction f Subscript upper C upper M Baseline times MTTR times CREW Over t EndFraction](Images/c07_0029.png) (7.11)

The ![f Subscript upper C upper M](Images/c07_0030.png)  is the number of failures. CREW is the average crew size needed to complete the repair.

If the MH/OH also includes the mean preventive maintenance time (MPMT), the MH/OH can be calculated as

![StartFraction MH Over OH EndFraction equals StartFraction f Subscript upper C upper M Baseline times MTTR times CREW plus f Subscript upper P upper M Baseline times MPMT times CREW Over t EndFraction](Images/c07_0031.png) (7.12)

The ![f Subscript upper P upper M](Images/c07_0032.png)  is the number of preventive maintenance actions.

**Example 7.6** A system’s repair time is normally distributed with a mean of 5 hours and a standard deviation of 1.5 hours. The average crew size necessary to repair the system is 2 members. Failure occurred every 200 hours. The design goal was that the MH/OH does not exceed 3 corrective maintenance hours for every 100 operating hours. Calculate the MH/OH and determine whether the design goal was met.

**Answer:**

![StartFraction MH Over OH EndFraction equals StartFraction f Subscript upper C upper M Baseline times MTTR times CREW Over t EndFraction equals StartFraction 1 times 5 times 2 Over 200 EndFraction equals 0.05](Images/c07_0033.png)

Since MH/OH is greater than 0.03, the design goal was not met.

**Example 7.7** A system’s repair time is normally distributed with a mean of 5 hours and a standard deviation of 1.5 hours. The average crew size necessary to repair the system is 2 members. Failure occurred every 200 hours. The preventive maintenance is conducted every 100 operating hours. The mean preventive maintenance time is 1 hour. The design goal was that the MH/OH does not exceed 3 corrective maintenance hours for every 100 operating hours. Calculate the MH/OH and determine whether the design goal was met.

**Answer:**

![StartFraction MH Over OH EndFraction equals StartFraction f Subscript upper C upper M Baseline times MTTR times CREW plus f Subscript upper P upper M Baseline times MPMT times CREW Over t EndFraction equals StartFraction 1 times 2 times 2 plus 2 times 1 times 2 Over 200 EndFraction equals 0.04](Images/c07_0034.png)

Since MH/OH is greater than 0.03, the design goal was not met.

## 7.7 Preventive Maintenance Scheduling

Preventive maintenance scheduling is critical to maximizing the effectiveness and economy of preventive maintenance activities. To accurately estimate the timing of preventive maintenance, understanding the failure distributions of the parts is necessary. In addition, the costs for the repair and downtime of the system should be calculated to make a better decision.

[Figure 7.3](#c07.xhtml_c7-fig-0003) describes the reliability bathtub curve that we discussed in previous chapters. What would be the ideal time period to schedule preventive maintenance actions?

![](Images/c07f003.png)

[**Figure 7.3**](#c07.xhtml_rc7-fig-0003) Reliability bathtub curve.

For the early life stage, the failure rate is dramatically decreasing over time. In this trend, if the replacement is conducted, the part would return to a high failure rate. Thus, there would be no benefit in applying preventive maintenance at this stage.

For the useful life stage, the constant failure rate is expected regardless of the time. This indicates that preventive maintenance actions would have no effect on changing the failure rate.

For the wearout life stage, the failure rate is increasing over time. In this trend, preventive maintenance would have a benefit in reducing the failure rate.

To identify the optimal timing of preventive maintenance, the total cost could be estimated. The following components could be considered to calculate the total cost:

*   The cost of failure
*   The cost of scheduled replacement
*   The cost of inspection

[Figure 7.4](#c07.xhtml_c7-fig-0004) illustrates the cost related to the maintenance interval. As the maintenance interval increases, the number of failures could increase as well. This could result in the rise of the corrective maintenance cost. As the maintenance interval decreases, more resources for preventive maintenance would be spent. The total cost displays the U-shape. This suggests that it is important to find the optimal maintenance interval that could result in the minimized total cost.

![](Images/c07f004.png)

[**Figure 7.4**](#c07.xhtml_rc7-fig-0004) The cost related to the maintenance interval.

**Example 7.8** A system’s failure characteristic is modeled by the Weibull distribution with ![beta equals 1.5](Images/c07_0035.png)  and ![alpha equals 200 hours](Images/c07_0036.png) . If failure occurs, the cost of repairing and downtime of the system is $3000\. For preventive maintenance, the cost of replacement is $500\. The system operates 3000 hours per year. The reliability engineer wants to determine whether preventive maintenance by every 200 hours or 400 hours is the more economic schedule. Calculate the total cost, and determine the schedule.

**Answer:**

Since the *β* is 1.5 of the Weibull distribution, the failure rate is expected to increase over time, so preventive maintenance activity could be effective in this case.

For preventive maintenance by every 200 hours:

![PM cost equals StartFraction 3000 hours Over 200 hours EndFraction times dollar-sign 500 equals dollar-sign 7500](Images/c07_0037.png)![CM cost equals dollar-sign 3000 times 1 times left-brace 1 minus e Superscript minus left-parenthesis StartFraction 3000 Over 200 EndFraction right-parenthesis Super Superscript 1.5 Superscript Baseline right-brace times StartFraction 3000 hours Over 200 hours EndFraction equals dollar-sign 45 comma 000](Images/c07_0038.png)![Total cost equals PM cost plus CM cost equals dollar-sign 52 comma 500](Images/c07_0039.png)

For preventive maintenance by every 400 hours:

![PM cost equals StartFraction 3000 hours Over 400 hours EndFraction times dollar-sign 500 equals dollar-sign 3750](Images/c07_0040.png)![CM cost equals dollar-sign 3000 times 1 times left-brace 1 minus e Superscript minus left-parenthesis StartFraction 3000 Over 400 EndFraction right-parenthesis Super Superscript 1.5 Superscript Baseline right-brace times StartFraction 3000 hours Over 400 hours EndFraction equals dollar-sign 22 comma 500](Images/c07_0041.png)![Total cost equals PM cost plus CM cost equals dollar-sign 26 comma 250](Images/c07_0042.png)

Conducting preventive maintenance by every 400 hours could lead to lower total cost, and it could be selected for preventive maintenance scheduling.

### 7.7.1 Python Practice

Python can be used to calculate the optimal scheduling of the replacement to minimize the total cost ([Figure 7.5](#c07.xhtml_c7-fig-0005)). For example, the cost of each preventive maintenance activity is $100\. The cost of each corrective maintenance activity is $1000\. The failure characteristics are modeled by the Weibull distribution with ![alpha equals 300 hours period beta equals 1.5](Images/c07_0043.png) .

![](Images/c07f005.png)

[**Figure 7.5**](#c07.xhtml_rc7-fig-0005) Python codes to determine the optical replacement interval.

**[optimal_replacement_time]** function can be imported.

**[cost_PM, cost_CM, weibull_alpha, weibull_beta]** can be set.

After running all the codes, output results and associated plots were created ([Figure 7.6](#c07.xhtml_c7-fig-0006)). The optimal replacement time is 113.48 hours, resulting in the 2.77 cost per unit time. This means that the expected cost is $314.34.

![](Images/c07f006.png)

[**Figure 7.6**](#c07.xhtml_rc7-fig-0006) The optical replacement interval showing the minimal total cost with Python.

## 7.8 Summary

*   Corrective maintenance focuses on correcting the failures of the components.
*   Preventive maintenance is an activity to replace or repair components before they fail.
*   The mean time between failures (MTBF) is a measure to quantify the amount of operation times between failures.
*   The mean time to repair (MTTR) is a measure to evaluate the efficiency of corrective maintenance.
*   Availability is the probability that a system is in operation when requested for use.
*   Inherent availability only considers corrective maintenance as a downtime.
*   Achieved availability considers both corrective maintenance and preventive maintenance as downtimes.
*   Operational availability considers all experienced sources of downtime, such as corrective and preventive maintenance time, and administrative downtime.
*   Maintainability is the probability of repair in a specific time period.
*   Preventive maintenance scheduling is critical to maximizing the effectiveness and economy of preventive maintenance activities.

### Exercises

1.  **1** Calculate the MTBF and MTTR of the system described in the figure.![](Images/c07unf001.png)
2.  **2** A computer server’s time between failures is related to the exponential distribution with ![lamda equals 0.6](Images/c07_0044.png) . The average time to repair the server is 3 hours. Calculate the inherent availability of the computer server.
3.  **3** A system exhibits a constant failure rate of 1 failure per 500 hours of operation. The average corrective maintenance duration is 10 hours. Preventive maintenance is conducted every 200 hours of operation. The average preventive maintenance duration is 5 hours. Calculate the achieved availability of a system.
4.  **4** A system exhibits a constant failure rate of 1 failure per 500 hours of operation. The average corrective maintenance duration is 10 hours. Preventive maintenance is conducted every 200 hours of operation. The average preventive maintenance duration is 5 hours. Calculate the achieved availability of the system. The logistics and administrative delay time is 10 hours. Calculate the operational availability of the system.
5.  **5** A system consists of 3 components in parallel. Each component has the MTBF as 500 hours and MTTR as 5 hours. Calculate the system’s inherent availability.
6.  **6** A system’s repair time is normally distributed with a mean of 10 hours and a standard deviation of 3 hours. The average crew size necessary to repair the system is 3 members. The failure occurred every 150 hours. The design goal is that the MH/OH does not exceed 3 corrective maintenance hours for every 100 operating hours. Calculate the MH/OH and determine whether the design goal is met.
7.  **7** A system’s repair time is normally distributed with a mean of 10 hours and a standard deviation of 3 hours. The average crew size necessary to repair the system is 3 members. Failure occurred every 150 hours. Preventive maintenance is conducted every 100 operating hours. The mean preventive maintenance time is 2 hours. The design goal was that the MH/OH does not exceed 3 corrective maintenance hours for every 100 operating hours. Calculate the MH/OH and determine whether the design goal was met.
8.  **8** A system’s failure characteristics are modeled by the normal distribution with ![mu equals 100 hours](Images/c07_0045.png)  and ![sigma equals 30 hours](Images/c07_0046.png) . If failure occurs, the cost of repairing and downtime of the system is $5,000\. For preventive maintenance, the cost of replacement is $500\. The system operates 5000 hours per year. The reliability engineer wants to determine whether preventive maintenance by every 300 hours or 600 hours is the more economic schedule. Calculate the total cost, and determine the schedule.

# 8
Case Studies

## Chapter Overview and Learning Objectives

*   To understand the concept of parametric and nonparametric reliability analyses.
*   To apply Minitab and Python to conduct parametric and nonparametric reliability analyses.
*   To understand the objectives of warranty analysis.
*   To apply Minitab to conduct a warranty analysis.
*   To understand stress–strength interference and apply both Minitab and Python to construct the plots and compute the probability of stress failure.

## 8.1 Parametric Reliability Analysis

Parametric reliability analysis assumes that the reliability data follows certain types of statistical distributions. For example, a product’s failure data could be well described by a lognormal distribution. In that case, it is part of parametric reliability analysis or parametric distribution analysis.

In previous chapters, we learned that there were different types of failure times:

*   Exact failure time
*   Right-censored data
*   Interval-censored data
*   Left-censored data

More detailed descriptions are given in previous chapters. A point here is that depending on failure types, computation will be varied, and we also need to select functions or write codes in Minitab and Python properly. Based on the next case study, we could learn the research questions to be explored and the approaches using Minitab and Python to answer the questions.

### 8.1.1 Description of Case Study

Table 8.1 shows the time to failure (hour) of tires used on loader machines in mining and the axle on which the tires were installed (Nouri Qarahasanlou, 2016). The failure data was collected based on field observation from 2003 to 2014\. [Table 8.1](#c08.xhtml_c8-tbl-0001) shows 10 sample data entries of the loader tires.

| **Time to Failure (hour)** | **Axle** |
| --- | --- |
| 12,870 | F |
| 6050 | F |
| 7700 | F |
| 9000 | F |
| 9000 | F |
| 6543 | B |
| 10,736 | B |
| 11,893 | B |
| 13,103 | B |
| 10,816 | F |
| Note: F = front axle; B = back axle. |

[**Table 8.1**](#c08.xhtml_rc8-tbl-0001) Time to failure data of loader tires.

Based on this failure data of loader tires, we could come up with several research questions.

*   Which probability distributions would well represent the failure characteristics of a loader tire?
*   Would failure characteristics of a loader tire be different by axle?
*   By what hour will 25% of a loader tire fail?

### 8.1.2 Minitab Practice

**Step 1:** Open Minitab and enter the data in the Worksheet ([Figure 8.1](#c08.xhtml_c8-fig-0001)).

![](Images/c08f001.png)

[**Figure 8.1**](#c08.xhtml_rc8-fig-0001) Data entry in Minitab Worksheet.

**Step 2:** Select Reliability/Survival > Distribution Analysis (Right Censoring) > Distribution ID Plot ([Figure 8.2](#c08.xhtml_c8-fig-0002)).

![](Images/c08f002.png)

[**Figure 8.2**](#c08.xhtml_rc8-fig-0002) Selection of distribution ID plot.

The purpose of this procedure is to identify a proper probability distribution that well describes the failure date of the loader tire. Multiple distributions can be explored and compared to find a proper fit.

**Step 3:** Select ‘Time to Failure (hr)’ in the Variables. Check the box of ‘By variable.’ Select ‘Axle.’ Select ‘Specify.’ Four distributions (Weibull, Lognormal, Exponential, Normal) are selected as a default setting. Hit ‘OK’ ([Figure 8.3](#c08.xhtml_c8-fig-0003)).

![](Images/c08f003.png)

[**Figure 8.3**](#c08.xhtml_rc8-fig-0003) Distribution ID Plot-Right Censoring.

**Step 4:** You would find a ‘Probability Plot for Time to Failure (hr)’ by four different distributions (Weibull, Lognormal, Exponential, Normal) ([Figure 8.4](#c08.xhtml_c8-fig-0004)). The first way to identify the proper fitting is a visual examination. If the data points are well aligned with the straight line, it indicates a good fit for the distributions. Since we tested the probability plot by axle, we could find two different lines for each distribution. Based on visual examination, we could see data highly deviated from the straight line for the exponential distribution. These deviations could be excluded from consideration. The second way to find a proper fit is to examine the Anderson–Darling (adj) values. The smaller Anderson–Darling (adj) values indicate a better fitness of the distribution to our data. By comparing Anderson–Darling (adj) values among different distributions, we could determine that the Weibull distribution could be the best fit to our data on the loader tire.

![](Images/c08f004.png)

[**Figure 8.4**](#c08.xhtml_rc8-fig-0004) Distribution ID plot for time to failure (hour).

**Step 5:** Select Reliability/Survival > Distribution Analysis (Right Censoring) > Distribution Overview Plot ([Figure 8.5](#c08.xhtml_c8-fig-0005)). This will allow you to see multiple charts based on the particular distribution you decided to choose.

![](Images/c08f005.png)

[**Figure 8.5**](#c08.xhtml_rc8-fig-0005) Selection of Distribution Overview Plot.

**Step 6:** Select ‘Time to Failure (hr)’ as a Variable ([Figure 8.6](#c08.xhtml_c8-fig-0006)). Check ‘By variable’ and select ‘Axle.’ Parametric analysis will be selected as a default setting. Choose ‘Weibull’ distribution since we found this distribution was the best fit for our data. Hit ‘OK.’

![](Images/c08f006.png)

[**Figure 8.6**](#c08.xhtml_rc8-fig-0006) Distribution Overview Plot-Right Censoring.

**Step 7:** You will see four different plots, including PDF plot, probability plot, survival function plot, and hazard function plot ([Figure 8.7](#c08.xhtml_c8-fig-0007)). By looking at the survival function plot, we can identify that the loader tire installed at the back revealed higher reliability than the tire installed at the front.

![](Images/c08f007.png)

[**Figure 8.7**](#c08.xhtml_rc8-fig-0007) Distribution overview plot for the time to failure (hour).

**Step 8:** If we want to estimate a specific value, we can explore another function. Select Reliability/Survival > Distribution Analysis (Right Censoring) > Parametric Distribution Analysis ([Figure 8.8](#c08.xhtml_c8-fig-0008)).

![](Images/c08f008.png)

[**Figure 8.8**](#c08.xhtml_rc8-fig-0008) Selecting Parametric Distribution Analysis.

**Step 9:** Select ‘Time to Failure (hr)’ as a Variable ([Figure 8.9](#c08.xhtml_c8-fig-0009)). Check ‘By variable’ and select ‘Axle.’ Choose ‘Weibull’ distribution. Since we are interested in estimating a particular time to failure regarding reliability of 80%, select the ‘Estimate’ tab.

![](Images/c08f009.png)

[**Figure 8.9**](#c08.xhtml_rc8-fig-0009) Parametric Distribution Analysis-Right Censoring.

**Step 10:** Under the ‘Estimate percentile for these additional percents:’ enter 25 since we are interested in estimating failure time when 25% of the loader tires fail ([Figure 8.10](#c08.xhtml_c8-fig-0010)). Hit ‘OK.’

![](Images/c08f010.png)

[**Figure 8.10**](#c08.xhtml_rc8-fig-0010) Parametric Distribution Analysis: Estimate.

**Step 11:** You will return to the original window of Parametric Distribution Analysis-Right Censoring. Select the ‘Graphs’ tab to customize the output graphs that you would like to see to answer our research question ([Figure 8.11](#c08.xhtml_c8-fig-0011)).

![](Images/c08f011.png)

[**Figure 8.11**](#c08.xhtml_rc8-fig-0011) Parametric Distribution Analysis-Right Censoring.

**Step 12:** We can only select ‘Cumulative failure plot’ since we are interested in the failure time regarding cumulative 20% failure of the loader tire ([Figure 8.12](#c08.xhtml_c8-fig-0012)). Hit ‘OK.’

![](Images/c08f012.png)

[**Figure 8.12**](#c08.xhtml_rc8-fig-0012) Parametric Distribution Analysis: Graphs.

**Step 13:** After hitting ‘OK,’ you could encounter the Cumulative Failure Plot for Time to Failure (hr) ([Figure 8.13](#c08.xhtml_c8-fig-0013)). We could identify that the loader tire installed at the front continuously shows a higher failure probability than the tire installed at the back.

![](Images/c08f013.png)

[**Figure 8.13**](#c08.xhtml_rc8-fig-0013) Cumulative Failure Plot for Time to Failure (hr).

**Step 14:** For the session output, we can find the results by the axle. We can focus on Table of Percentiles to answer our question. We can find that the estimated failure time of 25% cumulative failure of the back tire and front tire are 9223.59 hours and 7733.45 hours, respectively. As expected, the back tire has showed a longer life than the front tire.

Distribution Analysis: Time to Failure (hr) by AxleVariable: Time to Failure (hr)

Axle = B

**Table of Percentiles**

|  | 95.0% Normal CI |
| --- | --- |
| Percent | Percentile | Standard Error | Lower | Upper |
| --- | --- | --- | --- | --- |
| 1 | 5084.45 | 2001.64 | 2350.41 | 10,998.8 |
| 2 | 5755.52 | 1962.93 | 2949.72 | 11,230.2 |
| 3 | 6190.78 | 1921.40 | 3369.47 | 11,374.4 |
| 4 | 6521.18 | 1882.27 | 3703.71 | 11,482.0 |
| 5 | 6791.01 | 1845.89 | 3986.26 | 11,569.2 |
| 6 | 7020.98 | 1812.01 | 4233.65 | 11,643.4 |
| 7 | 7222.58 | 1780.31 | 4455.32 | 11,708.6 |
| 8 | 7402.89 | 1750.48 | 4657.22 | 11,767.3 |
| 9 | 7566.57 | 1722.29 | 4843.39 | 11,820.8 |
| 10 | 7716.89 | 1695.54 | 5016.70 | 11,870.4 |
| 20 | 8816.78 | 1481.64 | 6342.60 | 12,256.1 |
| **25** | **9223.59** | **1398.75** | **6851.97** | **12,416.1** |
| 30 | 9582.46 | 1326.74 | 7305.05 | 12,569.9 |
| 40 | 10213.5 | 1209.29 | 8098.29 | 12,881.3 |
| 50 | 10782.3 | 1123.95 | 8789.89 | 13,226.4 |
| 60 | 11330.1 | 1072.90 | 9410.86 | 13,640.8 |
| 70 | 11892.9 | 1065.03 | 9978.45 | 14,174.8 |
| 80 | 12522.0 | 1119.92 | 10,508.6 | 14,921.1 |
| 90 | 13344.1 | 1292.05 | 11,037.5 | 16,132.7 |
| 91 | 13450.6 | 1321.71 | 11,094.2 | 16,307.3 |
| 92 | 13565.1 | 1355.30 | 11,152.7 | 16,499.4 |
| 93 | 13689.7 | 1393.74 | 11,213.4 | 16,713.0 |
| 94 | 13827.4 | 1438.35 | 11,277.1 | 16,954.5 |
| 95 | 13982.4 | 1491.16 | 11,345.0 | 17,232.9 |
| 96 | 14161.9 | 1555.49 | 11,419.1 | 17,563.7 |
| 97 | 14378.8 | 1637.44 | 11,502.4 | 17,974.5 |
| 98 | 14660.9 | 1750.32 | 11,602.2 | 18,526.1 |
| 99 | 15091.8 | 1934.87 | 11,738.5 | 19,403.1 |
|  |  |  |  |  |

**Distribution Analysis: Time to Failure (hr) by Axle**

Variable: Time to Failure (hr)Axle = F

**Table of Percentiles**

|  | 95.0% Normal CI |
| --- | --- |
| Percent | Percentile | Standard Error | Lower | Upper |
| 1 | 3764.51 | 1322.96 | 1890.48 | 7496.27 |
| 2 | 4373.13 | 1338.62 | 2400.14 | 7967.95 |
| 3 | 4775.99 | 1335.90 | 2760.40 | 8263.32 |
| 4 | 5085.80 | 1327.65 | 3048.97 | 8483.33 |
| 5 | 5341.26 | 1317.23 | 3294.01 | 8660.90 |
| 6 | 5560.68 | 1305.90 | 3509.34 | 8811.08 |
| 7 | 5754.26 | 1294.23 | 3702.88 | 8942.09 |
| 8 | 5928.35 | 1282.49 | 3879.65 | 9058.90 |
| 9 | 6087.16 | 1270.83 | 4043.04 | 9164.78 |
| 10 | 6233.65 | 1259.33 | 4195.47 | 9261.98 |
| 20 | 7323.07 | 1157.04 | 5372.84 | 9981.19 |
| **25** | **7733.45** | **1114.16** | **5830.96** | **10,256.7** |
| 30 | 8098.63 | 1076.05 | 6241.87 | 10,507.7 |
| 40 | 8747.71 | 1012.83 | 6971.73 | 10,976.1 |
| 50 | 9339.96 | 966.857 | 7624.83 | 11,440.9 |
| 60 | 9916.54 | 940.604 | 8234.22 | 11,942.6 |
| 70 | 10515.1 | 940.449 | 8824.35 | 12,529.7 |
| 80 | 11191.0 | 980.771 | 9424.75 | 13,288.2 |
| 90 | 12085.2 | 1103.76 | 10,104.4 | 14,454.2 |
| 91 | 12201.8 | 1125.34 | 10,184.0 | 14,619.4 |
| 92 | 12327.5 | 1149.93 | 10,267.7 | 14,800.5 |
| 93 | 12464.6 | 1178.25 | 10,356.6 | 15,001.7 |
| 94 | 12616.2 | 1211.37 | 10,452.0 | 15,228.6 |
| 95 | 12787.4 | 1250.89 | 10,556.4 | 15,489.9 |
| 96 | 12986.1 | 1299.49 | 10,673.4 | 15,800.0 |
| 97 | 13226.9 | 1362.07 | 10,809.5 | 16,185.0 |
| 98 | 13541.3 | 1449.36 | 10,978.7 | 16,701.9 |
| 99 | 14023.8 | 1594.51 | 11,222.3 | 17,524.5 |
|  |  |  |  |  |

### 8.1.3 Python Practice

Use the module ‘reliability. Fitters’ to apply different probability distributions. Since we are interested in four different distributions, we can write:

*   Fit_Weibull_2P
*   Fit_Lognormal_2P
*   Fit_Exponential_1P
*   Fit_Normal_2P

We can also import ‘matplotlib.pyplot.’ This brings a collection of functions like MATLAB, and it helps to create a variety of figures. Then, we can simply call this ‘plt.’

Enter the data of the loader tires. Since we want to evaluate the failure characteristics of the loader tires by axle, we can define each axle data point, respectively. The ‘data_F’ means time to failure (hr) data of the loader tire installed at the front. The ‘data_B’ indicates the failure time of the loader tire installed at the back.

Since we want to see four different probability plots altogether, we can use the ‘plt.subplot’ function. This allows us to show multiple plots in the same figure. We would find three numbers right after plt.subplot. The first number denotes the number of rows, and the second number denotes the number of columns, and the third number of denotes the index position on a grid. Here, we want to build a 2 × 2 grid, and the first plot will be located in the upper left corner.

We can start examining the distribution fit using the Weibull distribution. Since we try two different data sets by axle, we could write two separate lines. The ‘failures =’ code indicates the data set we want to explore. The ‘label’ code helps us to distinguish two different data sets in the same plot.

For the remaining three distributions, we can apply a similar approach as seen in the figure. The position of plt.subplot is changed for each plot.

It is time to display all four plots together. The ‘tight_layout()’ function would automatically adjust the subplot size to ideally locate four plots in a single figure. The ‘show()’ function would eventually display the figure. This is a snippet of the whole code, which is shown in [Figure 8.14](#c08.xhtml_c8-fig-0014).

![](Images/c08f014.png)

[**Figure 8.14**](#c08.xhtml_rc8-fig-0014) Complete Python code for distribution ID plot.

After running all the codes, you would expect to see the figure showing probability plots using four different distributions ([Figure 8.15](#c08.xhtml_c8-fig-0015)). The result looks similar to the plots created from Minitab.

![](Images/c08f015.png)

[**Figure 8.15**](#c08.xhtml_rc8-fig-0015) Distribution ID plot.

We could access the output displaying the parameter estimates and goodness of fit results ([Figure 8.16](#c08.xhtml_c8-fig-0016)). Similar to the Minitab approach, we could examine the Anderson–Darling values, which are noted as ‘AD’ here. The figure shows the result of the loader tire installed at the front when applying the Weibull distribution. The AD value is shown as 2.15\. We could also access other AD values for different distributions. We can determine the Weibull distribution as the best fit for our data.

![](Images/c08f016.png)

[**Figure 8.16**](#c08.xhtml_rc8-fig-0016) Results for the loader tire installed at the front with the Weibull distribution.

After determining the Weibull distribution as the best fit, we can create the distribution overview plots. We could use ‘reliability.Distributions,’ which consists of multiple distributions:

*   Weibull distribution
*   Exponential distribution
*   Gamma distribution
*   Normal distribution
*   Lognormal distribution
*   Loglogistic distribution
*   Gumbel distribution
*   Beta distribution

We can import ‘Weibull_Distribution’ for our analysis purposes. On top of ‘matplotlib.pyplot,’ we can also import ‘numpy,’ which can help us to adjust the settings in the plot.

We can initially set the scale of the *x*-axis in the chart. We could use the ‘np.linspace’ function. The first value denotes the starting point, the second value denotes the end point, and the third value denotes the interval. In our example, we can explore the plots using the time to failure ranged from 0 to 15,000 hours.

We can create four different plots, including the probability density function, cumulative density function, survival function, and hazard function. By using the ‘Weibull_Distribution’ function, we can apply estimated alpha and beta parameter values to each loader tire by the axle. We were able to obtain these values in previous outputs when analyzing the Distributing ID plot. The first example shows how we create the probability density function of the front and back loader tires. ‘PDF’ displays the probability density function.

Similar to the previous approach, we can create three plots, including the cumulative density function, survival function, and hazard function. The ‘CDF,’ ‘SF,’ and ‘HF’ are related functions.

Last, add ‘plt.tight_layout()’ and ‘plt.show()’ to display multiple plots in the same figure. Figure 8.17 shows all of the codes for the distribution overview plot. Run the module to see the plots ([Figure 8.17](#c08.xhtml_c8-fig-0017)).

![](Images/c08f017.png)

[**Figure 8.17**](#c08.xhtml_rc8-fig-0017) Python codes of the distribution overview plot.

You may find the distribution overview plot ([Figure 8.18](#c08.xhtml_c8-fig-0018)). These four plots look similar to the plots that we obtained from Minitab.

![](Images/c08f018.png)

[**Figure 8.18**](#c08.xhtml_rc8-fig-0018) The distribution overview plot.

Last, we want to find the point of time that 25% of the loader tires will fail.

We can use ‘reliability.Distributions’ and import ‘Weibull_Distribution.’ We could apply estimated parameter values including alpha and beta to each front and back tire, respectively.

We can apply ‘inverse_SF’ function to answer our question. The SF denotes a survival function. Since we are interested in the cumulative failure of 25%, this could also be written as 75% of survival.

Since we compute the time to failure of each tire, it is time to display the results using the ‘print’ function. Then, Run Module.

[Figure 8.19](#c08.xhtml_c8-fig-0019) lists all the codes for the distribution overview plot.

![](Images/c08f019.png)

[**Figure 8.19**](#c08.xhtml_rc8-fig-0019) Python codes for parameter estimation.

You would find the time to failure of the front and back tires for cumulative 20% failure ([Figure 8.20](#c08.xhtml_c8-fig-0020)).

![](Images/c08f020.png)

[**Figure 8.20**](#c08.xhtml_rc8-fig-0020) The output of time to failure regarding 20% cumulative failure of front and back tires.

Based on the Minitab and Python results, we are able to answer our research questions.

*   Which probability distributions would well represent the failure characteristics of the loader tires?
    *   – The Weibull distribution showed the best fit representing the failure characteristics of the loader tires.
*   Would the failure characteristics of the loader tires be different by axle?
    *   – Yes, the failure characteristics of the loader tires were different by axle. The loader tire installed at the back continuously showed higher reliability than the loader tire installed at the front.
*   By what time would 25% of the loader tires fail?
    *   – For the front tire, 25% of the tires will fail by 7733 to 7777 hours. For the back tire, 25% of the tires will fail by 9224 hours.

## 8.2 Nonparametric Reliability Analysis

If none of the existing probability distributions fit the life data, nonparametric reliability analysis could be an alternative option. When conducting a nonparametric analysis, there is no assumption of certain probability distribution. The Kaplan–Meier estimator is one of the commonly used methods in the field of nonparametric reliability analysis. We will apply Minitab and Python to conduct our analysis.

### 8.2.1 Description of Case Study

A reliability engineer at a furnace manufacturer collected the time-to-failure data of furnace components. the exact failure time was obtained for 10 components. Five of the components were still operating at the end of the observation period. [Table 8.2](#c08.xhtml_c8-tbl-0002) shows the summary of the obtained exact and right-censored failure data.

[**Table 8.2**](#c08.xhtml_rc8-tbl-0002) Failure data of furnace components.

| **Failure Time (hours)** | **Censored** |
| --- | --- |
| 530 | No |
| 750 | No |
| 1700 | No |
| 3870 | No |
| 4500 | No |
| 4940 | No |
| 7230 | No |
| 1320 | No |
| 1501 | No |
| 1600 | No |
| 400 | Yes |
| 500 | Yes |
| 485 | Yes |
| 6040 | Yes |
| 4670 | Yes |
|  |  |

### 8.2.2Minitab Practice

[Figure 8.21](#c08.xhtml_c8-fig-0021) shows the data format when using Minitab.

![](Images/c08f021.png)

[**Figure 8.21**](#c08.xhtml_rc8-fig-0021) The exact and right-censored data.

Go to Reliability/Survival > Distribution Analysis (Right Censoring) > Nonparametric Distribution Analysis ([Figure 8.22](#c08.xhtml_c8-fig-0022)).

![](Images/c08f022.png)

[**Figure 8.22**](#c08.xhtml_rc8-fig-0022) Nonparametric distribution analysis option.

Set ‘Failure Time (hours)’ as Variables. Click ‘Censor’ ([Figure 8.23](#c08.xhtml_c8-fig-0023)).

![](Images/c08f023.png)

[**Figure 8.23**](#c08.xhtml_rc8-fig-0023) Nonparametric distribution analysis setup.

Assign ‘Censored’ column. Type ‘Yes’ as a censoring value. Click ‘OK’ ([Figure 8.24](#c08.xhtml_c8-fig-0024)).

![](Images/c08f024.png)

[**Figure 8.24**](#c08.xhtml_rc8-fig-0024) Nonparametric distribution analysis censoring setup.

Click ‘Graph.’ Select ‘Survival plot.’ Click ‘OK’ ([Figure 8.25](#c08.xhtml_c8-fig-0025)).

![](Images/c08f025.png)

[**Figure 8.25**](#c08.xhtml_rc8-fig-0025) Nonparametric distribution analysis graph setup.

The survival plot is constructed ([Figure 8.26](#c08.xhtml_c8-fig-0026)).

![](Images/c08f026.png)

[**Figure 8.26**](#c08.xhtml_rc8-fig-0026) Survival plot with a nonparametric distribution analysis.

Here is the output from Minitab ([Figure 8.27](#c08.xhtml_c8-fig-0027)). It shows that half of the components would survive at 1700 hours.

![](Images/c08f027.png)

[**Figure 8.27**](#c08.xhtml_rc8-fig-0027) Minitab outputs of nonparametric distribution analysis.

### 8.2.3 Python Practice

Python can be used to conduct a nonparametric reliability analysis ([Figure 8.28](#c08.xhtml_c8-fig-0028)).

![](Images/c08f028.png)

[**Figure 8.28**](#c08.xhtml_rc8-fig-0028) Python codes to conduct a nonparametric distribution analysis.

‘KaplanMeier’ function can be imported.

‘f’ denotes the exact time to failure.

‘rc’ denotes the right-censored failure time.

After running all codes, the survival function plot can be constructed ([Figure 8.29](#c08.xhtml_c8-fig-0029)).

![](Images/c08f029.png)

[**Figure 8.29**](#c08.xhtml_rc8-fig-0029) Survival plot of nonparametric distribution analysis.

The result is also generated with Python ([Figure 8.30](#c08.xhtml_c8-fig-0030)). The result was found to be consistent with the Minitab results.

![](Images/c08f030.png)

[**Figure 8.30**](#c08.xhtml_rc8-fig-0030) Python output of nonparametric distribution analysis.

## 8.3 Driverless Car Failure Data Analysis

A driverless car or an autonomous vehicle is no longer an imaginary thing. We are already experiencing cruise control and even fully self-driving capability by the vehicles we use to commute daily. In 2015, seven companies, including Bosch, Delphi Automotive Systems, Google, Nissan, Mercedes-Benz, Tesla Motors, and Volkswagen, competitively tested the capability of their autonomous vehicles in California.

Human test drivers were inside the cars, and they took control of the cars when they felt it was needed for safety. The human intervention was called a disengagement. Each company counted the number of disengagements while the driverless vehicles were tested on the streets of the Golden State.

### 8.3.1 Description of Case Study

Based on the report, the data was organized and modified for our data analysis purpose ([Tables 8.3](#c08.xhtml_c8-tbl-0003) to [8.8](#c08.xhtml_c8-tbl-0008)). Since Tesla reported zero disengagement, there was no data to analyze.

[**Table 8.3**](#c08.xhtml_rc8-tbl-0003) Disengagement data of Google vehicle.

| Month | Number of Disengagements | Autonomous Miles | Disengagements per 1000 Miles |
| --- | --- | --- | --- |
| 2014/09 | 0 | 4207.2 | 0.000000 |
| 2014/10 | 14 | 23,971.1 | 0.584037 |
| 2014/11 | 14 | 15,836.6 | 0.884028 |
| 2014/12 | 40 | 9413.1 | 4.249397 |
| 2015/01 | 48 | 18,192.1 | 2.638508 |
| 2015/02 | 12 | 18,745.1 | 0.640167 |
| 2015/03 | 26 | 22,204.2 | 1.170950 |
| 2015/04 | 47 | 31,927.3 | 1.472094 |
| 2015/05 | 9 | 38,016.8 | 0.236737 |
| 2015/06 | 7 | 42,046.6 | 0.166482 |
| 2015/07 | 19 | 34,805.1 | 0.545897 |
| 2015/08 | 4 | 38,219.8 | 0.104658 |
| 2015/09 | 15 | 36,326.6 | 0.412921 |
| 2015/10 | 11 | 47,143.5 | 0.233330 |
| 2015/11 | 6 | 43,275.9 | 0.138645 |
|  |  |  |  |

**Table 8.4** Disengagement data of Nissan vehicle.

| Month | Number of Disengagements | Autonomous Miles | Disengagements per 1000 Miles |
| --- | --- | --- | --- |
| 2014/11 | 7 | 112.7 | 62.111801 |
| 2014/12 | 32 | 366.6 | 87.288598 |
| 2015/01 | 31 | 117.7 | 263.381478 |
| 2015/02 | 0 | 16.4 | 0.000000 |
| 2015/03 | 0 | 5 | 0.000000 |
| 2015/10 | 28 | 374.9 | 74.686583 |
| 2015/11 | 8 | 492.1 | 16.256858 |
|  |  |  |  |

**Table 8.5** Disengagement data of Mercedes-Benz vehicle.

| Month | Number of Disengagements | Autonomous Miles | Disengagements per 1000 Miles |
| --- | --- | --- | --- |
| 2014/09 | 44 | 107.65 | 408.732002 |
| 2014/10 | 228 | 227.03 | 1004.272563 |
| 2014/11 | 141 | 365.3 | 385.984123 |
| 2014/12 | 36 | 42.81 | 840.925018 |
| 2015/01 | 48 | 29.43 | 1630.988787 |
| 2015/02 | 16 | 38.9 | 411.311054 |
| 2015/03 | 39 | 18.3 | 2131.147541 |
| 2015/04 | 72 | 47 | 1531.914894 |
| 2015/05 | 34 | 55.1 | 617.059891 |
| 2015/06 | 127 | 171.63 | 739.963876 |
| 2015/07 | 69 | 118.82 | 580.710318 |
| 2015/08 | 24 | 22.17 | 1082.543978 |
| 2015/09 | 50 | 19.72 | 2535.496957 |
| 2015/10 | 17 | 29.59 | 574.518418 |
| 2015/11 | 22 | 43.5 | 505.747126 |
|  |  |  |  |

**Table 8.6** Disengagement data of Volkswagen vehicle.

| Month | Number of Disengagements | Autonomous Miles | Disengagements per 1000 Miles |
| --- | --- | --- | --- |
| 2014/09 | 18 | 1026.5 | 17.535314 |
| 2014/10 | 65 | 899.75 | 72.242290 |
| 2014/11 | 66 | 4088.62 | 16.142366 |
| 2014/12 | 14 | 1733.63 | 8.075541 |
| 2015/01 | 9 | 749.99 | 12.000160 |
| 2015/02 | 1 | 160.94 | 6.213496 |
| 2015/03 | 0 | 121.79 | 0.000000 |
| 2015/04 | 0 | 3.11 | 0.000000 |
| 2015/05 | 0 | 99.42 | 0.000000 |
| 2015/06 | 1 | 45.36 | 22.045855 |
| 2015/07 | 0 | 31.07 | 0.000000 |
| 2015/08 | 0 | 329.95 | 0.000000 |
| 2015/09 | 1 | 124.27 | 8.046994 |
|  |  |  |  |

**Table 8.7** Disengagement data of Bosch vehicle.

| Month | Number of Disengagements | Autonomous Miles | Disengagements per 1000 Miles |
| --- | --- | --- | --- |
| 2014/12 | 126 | 92.5 | 1362.162162 |
| 2015/01 | 86 | 236.2 | 364.098222 |
| 2015/02 | 21 | 51.2 | 410.156250 |
| 2015/04 | 83 | 131.1 | 633.104500 |
| 2015/05 | 10 | 30.8 | 324.675325 |
| 2015/07 | 40 | 91.3 | 438.116101 |
| 2015/08 | 35 | 108.8 | 321.691176 |
| 2015/09 | 27 | 93.1 | 290.010741 |
| 2015/11 | 94 | 22.4 | 4196.428571 |
|  |  |  |  |

[**Table 8.8**](#c08.xhtml_rc8-tbl-0008) Disengagement data of Delphi vehicle.

| Month | Number of Disengagements | Autonomous Miles | Disengagements per 1000 Miles |
| --- | --- | --- | --- |
| 2014/10 | 18 | 397 | 45.340050 |
| 2014/11 | 20 | 586 | 34.129693 |
| 2014/12 | 42 | 577 | 72.790295 |
| 2015/01 | 22 | 242 | 90.909091 |
| 2015/02 | 2 | 381 | 5.249344 |
| 2015/03 | 35 | 3837 | 9.121710 |
| 2015/04 | 8 | 48 | 166.666667 |
| 2015/05 | 2 | 32 | 62.500000 |
| 2015/06 | 6 | 95 | 63.157895 |
| 2015/07 | 8 | 244 | 32.786885 |
| 2015/08 | 3 | 566 | 5.300353 |
| 2015/09 | 5 | 91 | 54.945055 |
| 2015/10 | 6 | 41 | 146.341463 |
| 2015/11 | 20 | 20 | 1000.000000 |
|  |  |  |  |

### 8.3.2 Minitab Practice

Each company’s disengagement per 1000 miles data can be used for fair comparisons. For the zero disengagements in a particular month, we could assign this as a censored value by adding an additional column called Censoring ([Figure 8.31](#c08.xhtml_c8-fig-0031)).

![](Images/c08f031.png)

[**Figure 8.31**](#c08.xhtml_rc8-fig-0031) Disengagement data set of Google vehicle.

The ‘Distribution ID Plot-Right Censoring’ is conducted to search for the best fitting distribution. ‘Censor’ option is also set by assigning the column called Censoring ([Figure 8.32](#c08.xhtml_c8-fig-0032)).

![](Images/c08f032.png)

[**Figure 8.32**](#c08.xhtml_rc8-fig-0032) Distribution ID plot-right censoring setup for Google data.

Based on the result, the lognormal distribution showed the lowest Anderson–Darling value, and visually examination was also satisfactory ([Figure 8.33](#c08.xhtml_c8-fig-0033)).

![](Images/c08f033.png)

[**Figure 8.33**](#c08.xhtml_rc8-fig-0033) Distribution ID plot-right censoring probability plots.

‘Distribution Overview Plot-Right Censoring’ can be used to provide various reliability charts using the lognormal distribution ([Figure 8.34](#c08.xhtml_c8-fig-0034)).

![](Images/c08f034.png)

[**Figure 8.34**](#c08.xhtml_rc8-fig-0034) Distribution overview plot-right censoring setup.

Four different plots, including PDF, probability plot, *R*(*t*), and *h*(*t*), are provided ([Figure 8.35](#c08.xhtml_c8-fig-0035)).

![](Images/c08f035.png)

[**Figure 8.35**](#c08.xhtml_rc8-fig-0035) Distribution overview plot for Google disengagement data.

We can apply the same approach to other companies, or we can merge all the data into one sheet. [Figure 8.36](#c08.xhtml_c8-fig-0036) shows part of the merged data. A Company column is added to indicate each company. The Month column is added to understand each company’s cumulative time to test the vehicles.

![](Images/c08f036.png)

[**Figure 8.36**](#c08.xhtml_rc8-fig-0036) Merged data set of disengagement data of six companies.

After conducting the ‘Distribution ID Plot,’ we could see the results of all companies in one chart ([Figure 8.37](#c08.xhtml_c8-fig-0037)). Based on the visual examination, the lognormal distribution deems the most appropriate fit for all the data.

![](Images/c08f037.png)

[**Figure 8.37**](#c08.xhtml_rc8-fig-0037) Probability plots of four different distributions with six companies.

By applying the lognormal distribution, a distribution overview plot for the six companies can be created ([Figure 8.38](#c08.xhtml_c8-fig-0038)).

![](Images/c08f038.png)

[**Figure 8.38**](#c08.xhtml_rc8-fig-0038) Distribution overview plots for the six companies.

Since each chart’s size is small, we can also produce an individual chart with a bigger scale. A single survival chart is created ([Figure 8.39](#c08.xhtml_c8-fig-0039)).

![](Images/c08f039.png)

[**Figure 8.39**](#c08.xhtml_rc8-fig-0039) Survival plot for six companies.

The hazard plot can be constructed to compare the performance of the six companies ([Figure 8.40](#c08.xhtml_c8-fig-0040)).

![](Images/c08f040.png)

[**Figure 8.40**](#c08.xhtml_rc8-fig-0040) Hazard plot for six companies.

### 8.3.3 Python Practice

Python codes can be written to conduct the distribution ID plot. [Figure 8.41](#c08.xhtml_c8-fig-0041) is an example of the codes for Google’s disengagement data.

![](Images/c08f041.png)

[**Figure 8.41**](#c08.xhtml_rc8-fig-0041) Python codes to run the distribution ID plot of Google’s disengagement data.

After running all the codes, the probability plots with four different distributions can be created ([Figure 8.42](#c08.xhtml_c8-fig-0042)). Based on visual examination, the lognormal distribution could be selected.

![](Images/c08f042.png)

[**Figure 8.42**](#c08.xhtml_rc8-fig-0042) Probability plots of Google’s disengagement data with Python.

By applying a similar approach, probability plots of Nissan’s data can be constructed ([Figure 8.43](#c08.xhtml_c8-fig-0043)). Other companies’ data can be applied as well.

![](Images/c08f043.png)

[**Figure 8.43**](#c08.xhtml_rc8-fig-0043) Probability plots of Nissan’s disengagement data with Python.

With known parameters of the lognormal distribution of each company’s data, the distribution overview charts can be constructed ([Figure 8.44](#c08.xhtml_c8-fig-0044)). Figure 8.44 shows the Python codes of Google’s data.

![](Images/c08f044.png)

[**Figure 8.44**](#c08.xhtml_rc8-fig-0044) Python codes to conduct distribution overview plots of Google data.

After running all the codes, four different charts are created of Google data ([Figure 8.45](#c08.xhtml_c8-fig-0045)). A similar approach can be applied to each company’s data.

![](Images/c08f045.png)

[**Figure 8.45**](#c08.xhtml_rc8-fig-0045) Distribution overview plots of Google’s data with Python.

## 8.4 Warranty Analysis

A warranty analysis is important for estimating future warranty claims or returns based on the information of the past warranty data. The number of warranty claims and related costs could be quantified using the technique. The proper life distribution fitting to the warranty data could be chosen, which could increase the accuracy of estimation about future warranty claims.

The warranty data describes the number of items shipped and returned for each period. The number of claims within each interval is recorded for each period, which is an arbitrarily-censored format.

The warranty data is typically formed as a triangular matrix as seen in [Table 8.9](#c08.xhtml_c8-tbl-0009). The number of items shipped and the number of items returned from the shipment are recorded in a subsequent period.

[**Table 8.9**](#c08.xhtml_rc8-tbl-0009) Example of the warranty data format.

| Shipping Quantity | Month 1 | Month 2 | Month 3 | Month 4 | Month 5 |
| --- | --- | --- | --- | --- | --- |
| 1000 | 0 | 0 | 0 | 5 | 6 |
| 1000 |  | 0 | 0 | 0 | 3 |
| 1000 |  |  | 0 | 0 | 2 |
| 1000 |  |  |  | 0 | 1 |
| 1000 |  |  |  |  | 0 |
|  |  |  |  |  |  |

Since a triangular matrix form is not suitable for a direct application of the life data analysis, reformatting the data is required. This could be facilitated using the Minitab.

### 8.4.1 Description of Case Study

A reliability engineer in a vacuum company wants to estimate future warranty claims due to a defective part in a vacuum product. The engineer obtained warranty claim data for the past year. It is expected that future shipment of vacuum products per month will be 500\. [Table 8.10](#c08.xhtml_c8-tbl-0010) shows historical warranty data in a triangular matrix.

[**Table 8.10**](#c08.xhtml_rc8-tbl-0010) Historical warranty data of vacuum products.

| Shipped | Month 1 | Month 2 | Month 3 | Month 4 | Month 5 | Month 6 | Month 7 | Month 8 | Month 9 | Month 10 | Month 11 | Month 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 500 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 2 |
| 500 |  | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 1 | 1 | 1 |
| 500 |  |  | 0 | 0 | 0 | 1 | 1 | 2 | 0 | 0 | 2 | 1 |
| 500 |  |  |  | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 1 | 2 |
| 500 |  |  |  |  | 0 | 0 | 0 | 3 | 2 | 1 | 2 | 2 |
| 500 |  |  |  |  |  | 1 | 0 | 0 | 2 | 1 | 0 | 0 |
| 500 |  |  |  |  |  |  | 0 | 1 | 1 | 0 | 0 | 0 |
| 500 |  |  |  |  |  |  |  | 0 | 2 | 2 | 1 | 0 |
| 500 |  |  |  |  |  |  |  |  | 1 | 2 | 1 | 1 |
| 500 |  |  |  |  |  |  |  |  |  | 0 | 0 | 1 |
| 500 |  |  |  |  |  |  |  |  |  |  | 1 | 0 |
| 500 |  |  |  |  |  |  |  |  |  |  |  | 2 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |

### 8.4.2 Minitab Practice

**Step 1:** Open Minitab. Prepare a data set ([Figure 8.46](#c08.xhtml_c8-fig-0046)).

![](Images/c08f046.png)

[**Figure 8.46**](#c08.xhtml_rc8-fig-0046) Warranty data set in Minitab.

**Step 2:** Stat > Reliability/Survival > Warranty Analysis > Pre-Process Warranty Data ([Figure 8.47](#c08.xhtml_c8-fig-0047)).

![](Images/c08f047.png)

[**Figure 8.47**](#c08.xhtml_rc8-fig-0047) Pre-process warranty data.

**Step 3:** For the Data format, select Shipment values in a column ([Figure 8.48](#c08.xhtml_c8-fig-0048)). For the Shipment (sale) column, select Shipped. For the Return (failure) columns, select Month1–Month12.

![](Images/c08f048.png)

[**Figure 8.48**](#c08.xhtml_rc8-fig-0048) Pre-process warranty data setup.

**Step 4:** The reformatted data set (last three columns) is added ([Figure 8.49](#c08.xhtml_c8-fig-0049)). For example, a total of 5 vacuums were returned in the first month after the shipment.

![](Images/c08f049.png)

[**Figure 8.49**](#c08.xhtml_rc8-fig-0049) Reformatted warranty data set.

**Step 5:** The best fitting distribution could be determined for the warranty data. Stat > Reliability/Survival > Distribution Analysis (Arbitrary Censoring) > Distribution ID Plot ([Figure 8.50](#c08.xhtml_c8-fig-0050)).

![](Images/c08f050.png)

[**Figure 8.50**](#c08.xhtml_rc8-fig-0050) Distribution ID plot.

**Step 6:** Assign the Start time, End time, and Frequencies ([Figure 8.51](#c08.xhtml_c8-fig-0051)). Four life distributions could be applied for the fitness.

![](Images/c08f051.png)

[**Figure 8.51**](#c08.xhtml_rc8-fig-0051) Distribution ID plot setup.

**Step 7:** Based on visual examinations of the probability plots, the Weibull distribution could be selected ([Figure 8.52](#c08.xhtml_c8-fig-0052)).

![](Images/c08f052.png)

[**Figure 8.52**](#c08.xhtml_rc8-fig-0052) Probability plots.

**Step 8:** Stat > Reliability/Survival > Warranty Analysis > Warranty Prediction ([Figure 8.53](#c08.xhtml_c8-fig-0053)).

![](Images/c08f053.png)

[**Figure 8.53**](#c08.xhtml_rc8-fig-0053) Warranty prediction.

**Step 9:** Start time, End time, and Frequencies are assigned ([Figure 8.54](#c08.xhtml_c8-fig-0054)). The Weibull distribution can be selected as an assumed distribution.

![](Images/c08f054.png)

[**Figure 8.54**](#c08.xhtml_rc8-fig-0054) Warranty prediction setup.

**Step 10:** Click the ‘Prediction’ tab ([Figure 8.55](#c08.xhtml_c8-fig-0055)). Set 500 as a production quantity for each time period. Hit OK.

![](Images/c08f055.png)

[**Figure 8.55**](#c08.xhtml_rc8-fig-0055) Warranty prediction results.

**Step 11:** The summary of current warranty claims is shown in the session ([Figure 8.56](#c08.xhtml_c8-fig-0056)). The total number of units in the historical data was 6000, and 56 units failed. Based on the Weibull distribution estimation, 55 failures were estimated, which was close to the actual number of failures.

![](Images/c08f056.png)

[**Figure 8.56**](#c08.xhtml_rc8-fig-0056) Summary of current warranty claims.

**Step 12:** Based on the table of the predicted number of failures, in five months from now, the expected number of warranty claims would be between 50 and 82 ([Figure 8.57](#c08.xhtml_c8-fig-0057)).

![](Images/c08f057.png)

[**Figure 8.57**](#c08.xhtml_rc8-fig-0057) Table of predicted number of failures.

**Step 13:** The same information can be described using the predicted number of failures plot with 95% confidence interval ([Figure 8.58](#c08.xhtml_c8-fig-0058)).

![](Images/c08f058.png)

[**Figure 8.58**](#c08.xhtml_rc8-fig-0058) Predicted number of failures plot.

## 8.5 Stress–Strength Interference Analysis

In the [Chapter 1](#c01.xhtml), Introduction, it was mentioned that variation was one of the factors that could cause failure. This concept would apply to the stress–strength interference. If we know the specific probability distributions of each stress and strength, we could calculate the overlapped area at which the stress exceeds the strength.

If the normal distribution is a good fit for both stress and strength, the probability of failure can be calculated as:

![Probability of failure equals upper Phi left-parenthesis StartFraction mu Subscript strength Baseline minus mu Subscript stress Baseline Over StartRoot sigma Subscript strength Superscript 2 Baseline plus sigma Subscript stress Superscript 2 Baseline EndRoot EndFraction right-parenthesis](Images/c08_0001.png) (8.1)

## 8.5.1 Description of Case Study

A company obtained the strength data of 100 components. In addition, samples of the strength that were typically applied to the components were collected. Both strength and stress were well fitted by the normal distributions. For the stress data, ![mu equals 50 comma sigma equals 20](Images/c08_0002.png) . For the strength data, ![mu equals 100 comma sigma equals 30](Images/c08_0003.png) . Based on the variance and shape of the distribution in this case, calculate the probability of failure.

## 8.5.2 Minitab Practice

Go to Graph > Probability Distribution Plot ([Figure 8.59](#c08.xhtml_c8-fig-0059)).

![](Images/c08f059.png)

[**Figure 8.59**](#c08.xhtml_rc8-fig-0059) Probability Distribution Plot option under Graph.

Select ‘Two Distributions’ ([Figure 8.60](#c08.xhtml_c8-fig-0060)).

![](Images/c08f060.png)

[**Figure 8.60**](#c08.xhtml_rc8-fig-0060) Two Distributions option under Probability Distribution Plots.

Select ‘Normal’ distribution for both Distributions 1 and 2 ([Figure 8.61](#c08.xhtml_c8-fig-0061)). Assign the mean and standard deviation of each distribution of stress and strength.

![](Images/c08f061.png)

[**Figure 8.61**](#c08.xhtml_rc8-fig-0061) Two distributions setup.

Two normal distributions of stress and strength are constructed as shown in [Figure 8.62](#c08.xhtml_c8-fig-0062).

![](Images/c08f062.png)

[**Figure 8.62**](#c08.xhtml_rc8-fig-0062) Stress and strength distributions with Minitab.

The probability of failure can be manually calculated.

![Probability of failure equals upper Phi left-parenthesis StartFraction mu Subscript strength Baseline minus mu Subscript stress Baseline Over StartRoot sigma Subscript strength Superscript 2 Baseline plus sigma Subscript stress Superscript 2 Baseline EndRoot EndFraction right-parenthesis equals upper Phi left-parenthesis StartFraction 100 minus 50 Over StartRoot 30 squared plus 20 squared EndRoot EndFraction right-parenthesis equals 0.082759](Images/c08_0004.png) (8.2)

### 8.5.3 Python Practice

Python can be used to construct two distributions and compute the probability of failure.

‘stress_strength_normal’ function can be imported ([Figure 8.63](#c08.xhtml_c8-fig-0063)).

![](Images/c08f063.png)

[**Figure 8.63**](#c08.xhtml_rc8-fig-0063) Python codes used to construct the stress and strength distributions.

‘stress’ and ‘strength’ could be set with the normal distribution with parameter values.

After running all the codes, PDFs of stress and strength are created, and the probability of failure is reported ([Figure 8.64](#c08.xhtml_c8-fig-0064)). The value is consistent with the previous manual calculation. There is an 8.28% chance of stress failure in the existing system.

![](Images/c08f064.png)

[**Figure 8.64**](#c08.xhtml_rc8-fig-0064) The stress and strength distributions and the probability of failure with Python.

## 8.6 Summary

*   Parametric reliability analysis assumes that the reliability data follows certain types of statistical distributions.
*   If none of the existing probability distributions fit the life data, nonparametric reliability analysis could be an alternative option. The Kaplan–Meier estimator is one of the commonly used methods in nonparametric reliability analysis.
*   A warranty analysis is important for estimating future warranty claims or returns based on the information of the past warranty data. The number of warranty claims and related costs could be quantified using the technique.
*   For the stress–strength interference, if we know the specific probability distributions of each stress and strength, we could calculate the overlapped area at which the stress exceeds the strength.

### Exercises

1.  **1** An aerospace company collected the failure time of 20 randomly selected components as seen in the accompanying table. The testing was complete after 120 hours of observation. Three components were still operating at the end of testing. Determine the suitable distribution for the failure data. Estimate the time that 10% of the components would fail. Estimate the proportion of components that would survive after 50 hours. Apply both Minitab Python.

    | **Unit Number** | **Failure Time (hours)** |
    | --- | --- |
    | 1 | 41 |
    | 2 | 46 |
    | 3 | 54 |
    | 4 | 56 |
    | 5 | 60 |
    | 6 | 62 |
    | 7 | 64 |
    | 8 | 75 |
    | 9 | 77 |
    | 10 | 86 |
    | 11 | 89 |
    | 12 | 91 |
    | 13 | 95 |
    | 14 | 98 |
    | 15 | 102 |
    | 16 | 103 |
    | 17 | 106 |
    | 18 | Unknown |
    | 19 | Unknown |
    | 20 | Unknown |
    |  |  |

2.  **2** A textile manufacturing company collected warranty data of the previous year as seen in the accompanying table. The company’s reliability engineer wants to estimate future warranty claims for the upcoming five months. A consistent shipping quantity of 500 textile units is expected for future production. Apply Minitab to find the future warranty claims.

    | Shipped | Month 1 | Month 2 | Month 3 | Month 4 | Month 5 | Month 6 | Month 7 | Month 8 | Month 9 | Month 10 | Month 11 | Month 12 |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | 500 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | 3 |
    | 300 |  | 0 | 0 | 0 | 1 | 2 | 2 | 0 | 0 | 1 | 1 | 1 |
    | 300 |  |  | 0 | 1 | 1 | 1 | 1 | 2 | 0 | 1 | 2 | 1 |
    | 300 |  |  |  | 0 | 1 | 2 | 1 | 0 | 0 | 0 | 1 | 2 |
    | 500 |  |  |  |  | 0 | 0 | 0 | 3 | 2 | 1 | 2 | 2 |
    | 300 |  |  |  |  |  | 1 | 1 | 0 | 2 | 1 | 0 | 0 |
    | 300 |  |  |  |  |  |  | 0 | 1 | 1 | 0 | 1 | 0 |
    | 500 |  |  |  |  |  |  |  | 1 | 2 | 2 | 1 | 1 |
    | 500 |  |  |  |  |  |  |  |  | 1 | 2 | 1 | 1 |
    | 300 |  |  |  |  |  |  |  |  |  | 1 | 0 | 1 |
    | 300 |  |  |  |  |  |  |  |  |  |  | 1 | 0 |
    | 500 |  |  |  |  |  |  |  |  |  |  |  | 2 |
    |  |  |  |  |  |  |  |  |  |  |  |  |  |

3.  **3** A company obtained the strength data of 500 components. Sample data of the strength that was typically applied to the components was collected. Both strength and stress were well fitted by the normal distributions. For the stress data, ![mu equals 100 comma sigma equals 30](Images/c08_0005.png) . For the strength data, ![mu equals 200 comma sigma equals 50](Images/c08_0006.png) . Based on the variance and shape of the distribution in this case, calculate the probability of failure.
4.  **4** For the description in Exercise 1, conduct a nonparametric reliability analysis using Minitab and Python. Compare the results with the parametric analysis results.

## Reference

1.  Nouri Qarahasanlou, A., Ataei, M., Khalokakaie, R., Ghodrati, B., and Jafarei, R. 2016\. Tire demand planning based on reliability and operating environment. International Journal of Mining and Geo-Engineering 50(2):239–248.

# Index

*   ***a***
*   Acceleration factor [116](#c05.xhtml_page_116)
*   Accelerated life testing [115](#c05.xhtml_page_115)
*   Achieved availability [154](#c07.xhtml_page_154)
*   Activation energy [123](#c05.xhtml_page_123)
*   Anderson–Darling values [169](#c08.xhtml_page_169)
*   Arrhenius model [123](#c05.xhtml_page_123)
*   Availability [153](#c07.xhtml_page_153)

*   ***b*** ﻿﻿
*   Bayes’ rule [25](#c02.xhtml_page_25)
*   Benard’s approximation [87](#c04.xhtml_page_87)
*   Binomial estimate [90](#c04.xhtml_page_90)
*   Binomial formula [141](#c06.xhtml_page_141)

*   ***c*** ﻿﻿
*   Censored failure time [9](#c01.xhtml_page_9)
*   Characteristic life [46](#c03.xhtml_page_46)
*   Combined serial-parallel system model [138](#c06.xhtml_page_138)
*   Complement rule [24](#c02.xhtml_page_24)
*   Conditional probability [22](#c02.xhtml_page_22)
*   Continuous probability distribution [32](#c03.xhtml_page_32)
*   Corrective maintenance [151](#c07.xhtml_page_151)
*   Crosshairs function [45](#c03.xhtml_page_45)

*   ***d*** ﻿﻿
*   Discrete probability distribution [30](#c03.xhtml_page_30)

*   ***e*** ﻿﻿
*   Early life [13](#c01.xhtml_page_13)
*   Exact failure time [8](#c01.xhtml_page_8)
*   Exponential distribution [37](#c03.xhtml_page_37)
*   Exponential distribution acceleration [117](#c05.xhtml_page_117)
*   Exponential distribution plotting [84](#c04.xhtml_page_84)

*   ***f*** ﻿﻿
*   Fails in Time [35](#c03.xhtml_page_35)
*   Failure [5](#c01.xhtml_page_5)
*   Failure order [87](#c04.xhtml_page_87)
*   Failure rate [35](#c03.xhtml_page_35)
*   Fault tree diagram [146](#c06.xhtml_page_146)

*   ***h*** ﻿﻿
*   Hard failure [5](#c01.xhtml_page_5)
*   High level redundancy [140](#c06.xhtml_page_140)

*   ***i*** ﻿﻿
*   Inherent availability [153](#c07.xhtml_page_153)
*   Initial Quality Index [3](#c01.xhtml_page_3)
*   Intercept [78](#c04.xhtml_page_78)
*   Interval-censored failure time [9](#c01.xhtml_page_9)

*   ***j*** ﻿﻿
*   J.D. Power and Associates [3](#c01.xhtml_page_3)
*   Joint probability with dependence [22](#c02.xhtml_page_22)
*   Joint probability with independence [20](#c02.xhtml_page_20)

*   ***k*** ﻿﻿
*   k-out-of-n system model [140](#c06.xhtml_page_140)

*   ***l*** ﻿﻿
*   Lack of memory property [40](#c03.xhtml_page_40)
*   Least squares fit [79](#c04.xhtml_page_79)
*   Left-censored failure time [9](#c01.xhtml_page_9)
*   Linear acceleration [116](#c05.xhtml_page_116)
*   Linear rectification [84](#c04.xhtml_page_84)
*   Lognormal distribution [63](#c03.xhtml_page_63)
*   Lognormal distribution plotting [106](#c04.xhtml_page_106)
*   Low level redundancy [140](#c06.xhtml_page_140)

*   ***m*** ﻿﻿
*   Maintainability [156](#c07.xhtml_page_156)
*   Maintenance hours per operating hour [156](#c07.xhtml_page_156)
*   Mean down time [155](#c07.xhtml_page_155)
*   Mean time between failures [152](#c07.xhtml_page_152)
*   Mean time between maintenance activities [155](#c07.xhtml_page_155)
*   Mean time to failure [50](#c03.xhtml_page_50)
*   Mean time to repair [153](#c07.xhtml_page_153)
*   Median rank estimate [85](#c04.xhtml_page_85)
*   Minimal cuts [142](#c06.xhtml_page_142)
*   Minimal paths [142](#c06.xhtml_page_142)
*   Mutually exclusive events [23](#c02.xhtml_page_23)

*   ***n*** ﻿﻿
*   Nonparametric reliability analysis [184](#c08.xhtml_page_184)
*   Normal distribution [54](#c03.xhtml_page_54)
*   Normal distribution plotting [103](#c04.xhtml_page_103)

*   ***o*** ﻿﻿
*   Operational availability [155](#c07.xhtml_page_155)
*   Overstress [5](#c01.xhtml_page_5)

*   ***p*** ﻿﻿
*   Parallel system model [135](#c06.xhtml_page_135)
*   Parametric reliability analysis [165](#c08.xhtml_page_165)
*   Percent per thousand hours [35](#c03.xhtml_page_35)
*   Preventive maintenance [152](#c07.xhtml_page_152)
*   Preventive maintenance scheduling [157](#c07.xhtml_page_157)
*   Probability [19](#c02.xhtml_page_19)

*   ***q*** ﻿﻿
*   Quality [3](#c01.xhtml_page_3)

*   ***r*** ﻿﻿
*   Random variables [29](#c03.xhtml_page_29)
*   Readout data [90](#c04.xhtml_page_90)
*   Reliability [2](#c01.xhtml_page_2)
*   Reliability bathtub curve [12](#c01.xhtml_page_12)
*   Reliability block diagram [131](#c06.xhtml_page_131)
*   Repairable systems 151
*   Right-censored failure time [9](#c01.xhtml_page_9)

*   ***s*** ﻿﻿
*   Series system model [132](#c06.xhtml_page_132)
*   Similar distribution finder [70](#c03.xhtml_page_70)
*   Slope parameter [78](#c04.xhtml_page_78)
*   Soft failure [5](#c01.xhtml_page_5)
*   Straight line properties [77](#c04.xhtml_page_77)
*   Stress-strength interference analysis [210](#c08.xhtml_page_210)
*   Survival plot [187](#c08.xhtml_page_187)
*   System availability [156](#c07.xhtml_page_156)
*   System failure modeling [131](#c06.xhtml_page_131)

*   ***t*** ﻿﻿
*   The distribution explorer [69](#c03.xhtml_page_69)
*   The factor of [10](#c01.xhtml_page_10) rule [4](#c01.xhtml_page_4)
*   Time to failure [116](#c05.xhtml_page_116)
*   Total probability [24](#c02.xhtml_page_24)

*   ***u*** ﻿﻿
*   Union probability [21](#c02.xhtml_page_21)
*   Useful life [13](#c01.xhtml_page_13)

*   ***v*** ﻿﻿
*   Variation [6](#c01.xhtml_page_6)
*   Vehicle Dependability Study Index [4](#c01.xhtml_page_4)

*   ***w*** ﻿﻿
*   Warranty analysis [202](#c08.xhtml_page_202)
*   Wearout [7](#c01.xhtml_page_7)
*   Wearout life [14](#c01.xhtml_page_14)
*   Weibull distribution [46](#c03.xhtml_page_46)
*   Weibull distribution acceleration [118](#c05.xhtml_page_118)
*   Weibull distribution plotting [96](#c04.xhtml_page_96)

# **WILEY END USER LICENSE AGREEMENT**

Go to [www.wiley.com/go/eula](http://www.wiley.com/go/eula) to access Wiley’s ebook EULA.