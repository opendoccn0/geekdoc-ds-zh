![](images/cover.jpg)

![Cover: Optical Electromagnetic Field Analysis Using Python: Practical Application in Metallic and Dielectric Nanostructures, , written by Kotaro Kajikawa, Takayuki Okamoto, published by CRC Press, Taylor and Francis Group, Boca Raton, London, New York, CRC Press is an imprint of the Taylor and Francis Group, an informa business.](images/cover.jpg)

Page ivFirst edition published 2025

by CRC Press

2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

and by CRC Press

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press is an imprint of Taylor & Francis Group, LLC*

© 2025 Kotaro Kajikawa and Takayuki Okamoto

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access [www.copyright.com](https://www.copyright.com) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400\. For works that are not available on CCC please contact [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*Trademark notice*: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

ISBN: 978-1-032-41351-8 (hbk)

ISBN: 978-1-032-41352-5 (pbk)

ISBN: 978-1-003-35767-4 (ebk)

DOI: [10.1201/9781003357674](https://doi.org/10.1201/9781003357674)

Typeset in CMR10 font

by KnowledgeWorks Global Ltd.

Page ix

# Preface

Electromagnetic field analysis is often necessary when discussing the optical response of nanostructured materials. Although the principles are described in optics textbooks, computer-based calculations are usually required to understand the optical response better. Electromagnetic field analysis using commercially available software offers good programing prospects and provides excellent insight with little effort, but it is not easily accessible to everyone.

Python is a computer language with good program code descriptiveness; anyone can write prospective programs. In addition, it is easy to use due to its extensive libraries of various functions for scientific and technical calculations. As they are widely used in machine learning and statistics, a wealth of information is available on the Internet. In many cases, they provide sufficient computational speed. This program language is suitable for non-programing experts such as the authors who need access to computing facilities to interpret the experimental results or design optical structures. Best of all, it is open source and widely available on various platforms, such as Linux, Windows, and Mac OS, free of charge.

This book is a practical guide to calculating and visualizing the optical response of nanostructures and systems, with examples of Python programs. We aim to bridge the gap between understanding language and actual programing. While the programs may be not as optimal, we have strived to explain the background electromagnetic field analysis straightforwardly, translate it into programs, and present valuable content in real research. This practical approach will give you the confidence in programming.

Kajikawa, the author of [chapters 1](#chapter1.xhtml)–[4](#chapter4.xhtml) and [7](#chapter7.xhtml), delves into analytical calculations, while Okamoto, the author of [chapters 5](#chapter5.xhtml) and [6](#chapter6.xhtml), focuses on numerical calculations. Both methods have merits and limitations, and using them appropriately is crucial, depending on the problems. We hope this book will inspire new findings and breakthroughs in optics and nanostructured materials. All programs in this book are based on Python version 3.Page x

Page xi

# About the Authors

**Kotaro Kajikawa** is Professor at Institute of Science Tokyo (formerly Tokyo Institute of Technology). He obtained his Bachelor's, Master's, and Doctorate degrees from Tokyo Institute of Technology in 1987, 1989, and 1992, respectively. Professor Kajikawa is a member and a fellow of The Japanese Society of Applied Physics. He is the author of around 140 journal articles and 10 books.

**Takayuki Okamoto** retired from RIKEN in 2022, where he worked as a research scientist since 1986\. He obtained his Bachelor's, Master's and Doctorate degrees from Osaka University in 1981, 1983, and 1986, respectively. He is the author of over 80 refereed papers.Page xii

Page 1

# 1Calculation of Reflectivity and Transmittance of Layered Structures

DOI: [10.1201/9781003357674-1](https://doi.org/10.1201/9781003357674-1)

Calculating reflectance and transmittance when light is incident to layered structures is necessary in optics and various fields such as physics, chemistry, biology, materials science, and electronics. For example, it is used to measure the thickness of thin films. This chapter uses Python to describe the program for calculating light transmission and reflection at an interface and multilayers.

## 1.1 Introduction

A brief introduction to light as an electromagnetic wave is given as preparation.[¹](#chapter1.xhtml_fn1_1) Light has both particle and wave natures. Reflection, transmission, scattering, etc., are considered to have a wave nature, where light is an electromagnetic wave like radio waves. Wavelength *λ*[0] and the frequency *ν* in a vacuum have the following relationship:

$$\begin{array}{l} {\lambda_{0} = \frac{c}{\nu}} \end{array}$$(1.1)

where *c* is the velocity of light in a vacuum. The refractive index *n*, which determines the phase velocity of the electromagnetic wave in a medium, is the most fundamental optical constant. If light travels in a medium with a refractive index *n*, the wavelength *λ* changes from *λ*[0].

$$\begin{array}{l} {\lambda = \frac{\lambda_{0}}{n} = \frac{c}{n\nu}.} \end{array}$$(1.2)

The refractive index *n* is related to the dielectric constant of the medium *ϵ* by $n = \sqrt{\epsilon}$.[²](#chapter1.xhtml_fn1_2)

Page 2Instead of the frequency *ν*, the angular frequency *ω*, *ν* multiplied by 2*π*, is often used. The angular frequency *ω* corresponds to the wavenumber *k*, representing the number of waves per 2*π*. The wavenumber vector **k** is a vector whose length is the wavenumber *k* in the direction of the wavefront. It is a quantity related to the momentum vector **p** of light and has the relation **p** = *ℏ***k**, using the parameter ℏ that is Plank's constant *h* divided by 2*π*. On the other hand, the angular frequency *ω* is a quantity related to the energy of light *U* and has the relation *U* = *ℏ**ω*. The relation between *ω* and *k* is called the dispersion relation. In a medium with refractive index *n* without boundary (free space), the relation is *k* = *n**k*[0]. Here, *k*[0] is the wavenumber in a vacuum, and *k*[0] = *ω*/*c*. However, the dispersion relation is sometimes complicated when light propagates through photonic crystals, waveguides, or other bounded structures.

Consider the case where light with a wavenumber vector **k** propagates in a uniform medium with refractive index *n*. The electric field **E** of the electromagnetic wave propagating in free space at position **r** is expressed as

$$\begin{array}{l} {\mathbf{E} = \mathbf{E}_{0}\exp(i(\mathbf{k} \cdot \mathbf{r} - \omega t)).} \end{array}$$(1.3)

Here, **E**[0] is an amplitude vector of the light electric field. The direction of the electric field **E** is called polarization. A magnetic field **H** exists perpendicular to the electric field **E** in free space. The magnetic field is also a vector, and is expressed similarly to Eq. (1.3). It is related to the electric field **E** as

$$\begin{array}{ll} \mathbf{H} & {= \frac{\mathbf{k} \times \mathbf{E}}{\mu_{0}\mu\omega}} \end{array}$$(1.4)

$$\begin{array}{ll} \mathbf{E} & {= - \frac{\mathbf{k} \times \mathbf{H}}{\epsilon_{0}\epsilon\omega},} \end{array}$$(1.5)

where × is the outer product, *μ* is the relative magnetic permeability, and *ϵ*[0] and *μ*[0] are the vacuum dielectric constant and magnetic permeability, respectively. We have the relationship between the electric and magnetic fields, $c = 1/\sqrt{\epsilon_{0}\mu_{0}}$. Using the vacuum impedance *Z*[0],

$$\begin{array}{l} {H = \frac{nE}{Z_{0}},} \end{array}$$(1.6)

where

$$\begin{array}{l} {Z_{0} = \sqrt{\frac{\mu_{0}}{\epsilon_{0}}}.} \end{array}$$(1.7)

Light is generally observed as intensity by a photodetector or other means. The optical energy flow (Pointing vector), **S**, observed in unit time is expressed as follows:

$$\begin{array}{l} {\mathbf{S} = \mathbf{E} \times \mathbf{H}} \end{array}$$(1.8)

Page 3In an isotropic medium, the direction of the Pointing vector is the direction of energy flow, which is in the same direction as the wavenumber vector **k**. The time average of the Pointing vector is defined as the intensity (irradiance), which is expressed as *I* as follows[³](#chapter1.xhtml_fn1_3):

$$\begin{array}{l} {I = \int_{0}^{2\pi}\mathbf{S}\ dt = \int_{0}^{2\pi}\mathbf{E} \times \mathbf{H}\ dt = \frac{1}{2}|\mathbf{E}_{0}||\mathbf{H}_{0}| = \frac{n}{2Z_{0}}|\mathbf{E}_{0}|^{2}} \end{array}$$(1.9)

We often ignore the proportionality constant. Then, *I* = |**E**|². In this book, unless otherwise noted, we consider the square of the electric field to be the intensity. Since **E** is a complex vector, *I* = **E****E**^* in general, where **E**^* is the complex conjugate of **E**.

## 1.2 Reflection and transmission at interface

As the most basic example, consider the case where light is incident on an interface between two media, as shown in [Figure 1.1](#chapter1.xhtml_fig1_1). Let the incident side be Medium 1, and the transmitted side be Medium 2\. In this case, the light has two polarization directions: one is p-polarization, in which the light electric field oscillates in the plane of incidence,[⁴](#chapter1.xhtml_fn1_4) and the other is s-polarization, in which the electric field oscillates in the direction perpendicular to the plane of incidence. The former is also called TM (transverse magnetic) polarization, and the latter is TE (transverse electric) polarization. There are two possible definitions of the direction of p-polarization, but in this book, it is defined as [Figure 1.1(a)](#chapter1.xhtml_fig1_1). Reflection and refraction occur when light passes through an interface with different refractive indices. The incident angle *θ*[1] and the refracted angle *θ*[2] are related by

$$\begin{array}{l} {n_{1}\sin\theta_{1} = n_{2}\sin\theta_{2}.} \end{array}$$(1.10)

![A pair of wave interaction diagrams are depicted as figures labeled A on the left and B on the right. In both figures, a boundary separates Medium 1 with refractive index n 1 from Medium 2 with refractive index n 2.](images/fig1_1.jpg) <details id="kfig1_1"><summary>Long Description for Figure 1.1</summary> 

In figure A, incident, reflected, and transmitted wave vectors k 1 plus, k 1 minus, and k 2 plus are shown at angles theta 1 and theta 2, with electric field vectors E 1 plus, E 1 minus, and E 2 plus perpendicular to the wave directions. In figure B, a similar configuration is shown with electric field vectors marked by circular arrows indicating polarization direction. Coordinate axes x, y, and z are shown below each figure with y pointing out of the plane. A dashed vertical line bisects each diagram symmetrically.</details> 

Figure 1.1 Optical geometry: (a) p-polarization and (b) s-polarization. [⏎](#chapter1.xhtml_b1fig1_1)

This is called Snell's law, which means that the tangential component of the wavenumber vector is conserved across the interface and is derived from the principle of least action. Thus, Snell's law can also be written as *k*[1*x*] = *k*[2*x*], where *k*[*i**x*](*i* = 1 or 2) is the tangential (*x*-direction) component of the wavenumber vector of light traveling through medium *i*.

The electric field is a vector, but when considering transmission and reflection problems, we usually distinguish p- and s-polarization and treat it as a scalar quantity *E* for each polarization.

Page 4Let the magnitude of the electric field of incident light be *E*[1]^+, the magnitude of the electric field of reflected light is *E*[1]^−, and the magnitude of the electric field of transmitted light is *E*[2]^+. The subscript is the number of the medium, and the superscripts + and - represent downward and upward propagating light, respectively. The ratio of the magnitude of the electric field of reflected light to that of incident light is called the reflection coefficient, and the reflection coefficient for incident light from Medium 1 into Medium 2 is written *r*[12] with subscripts. Similarly, the ratio of the electric field of the transmitted light to incident light is called the transmission coefficient, and the transmission coefficient from Medium 1 to Medium 2 is written as *t*[12]. The reflection and transmission coefficients are complex.

The reflection coefficient *r*[12] and transmission coefficient *t*[12] depend on polarization. For s-polarized light, they are denoted as *r*[12]^(*s*) and *t*[12]^(*s*). For p-polarized light, they are denoted as *r*[12]^(*p*), *t*[12]^(*p*). With the angle of incidence *θ*[1], the refraction angle *θ*[2], refractive index of the Medium 1, *n*[1], and that of Medium 2, *n*[2], they are expressed as

$$\begin{array}{ll} r_{12}^{s} & {= \frac{n_{1}\cos\theta_{1} - n_{2}\cos\theta_{2}}{n_{1}\cos\theta_{1} + n_{2}\cos\theta_{2}} = \frac{k_{1z} - k_{2z}}{k_{1z} + k_{2z}}} \end{array}$$(1.11)

$$\begin{array}{ll} t_{12}^{s} & {= \frac{2n_{1}\cos\theta_{1}}{n_{1}\cos\theta_{1} + n_{2}\cos\theta_{2}} = \frac{2k_{1z}}{k_{1z} + k_{2z}}} \end{array}$$(1.12)

$$\begin{array}{ll} r_{12}^{p} & {= \frac{n_{2}\cos\theta_{1} - n_{1}\cos\theta_{2}}{n_{2}\cos\theta_{1} + n_{1}\cos\theta_{2}} = \frac{n_{2}^{2}k_{1z} - n_{1}^{2}k_{2z}}{n_{2}^{2}k_{1z} + n_{1}^{2}k_{2z}}} \end{array}$$(1.13)

$$\begin{array}{ll} t_{12}^{p} & {= \frac{2n_{1}\cos\theta_{1}}{n_{2}\cos\theta_{1} + n_{1}\cos\theta_{2}} = \frac{2n_{1}n_{2}k_{1z}}{n_{2}^{2}k_{1z} + n_{1}^{2}k_{2z}},} \end{array}$$(1.14)

Page 5where *k*[*i**z*] is the *z*-direction component of the wave vector in Medium *i*, and *k*[*i**z*] = *n*[*i*]*k*[0]cos *θ*[*i*]. The ratio of the reflected light intensity to the incident light intensity is the reflectance *R*, and the ratio of the transmitted light intensity is the transmittance *T*, where they are real numbers ranging from 0 to 1\. The intensity of light is given by Eq. (1.9),

$$\begin{array}{ll} R & {= rr^{\ast}} \end{array}$$(1.15)

$$\begin{array}{ll} T & {= \frac{n_{2}\cos\theta_{2}}{n_{1}\cos\theta_{1}}tt^{\ast}.} \end{array}$$(1.16)

The ratio of cos *θ* is taken in the transmittance calculation because the reflection angle differs from the incident angle. If there is no absorption in the media, the energy conservation law

$$\begin{array}{l} {R + T = 1} \end{array}$$(1.17)

is hold.

Based on the discussion above, we calculate the reflection coefficient *r* and transmission coefficient *t* for each polarization when light is incident from Medium 1 with a refractive index of 1.0 to Medium 2 with a refractive index of 1.5\. An example is shown in [Program 1.1](#chapter1.xhtml_pro1_1), which loads the numerical library scipy in the first line. The matplotlib library is loaded in the second line to graph the calculation result. First, the refractive index of Medium 1 is assigned to variable n1 in Line 7, and the refractive index of Medium 2 is assigned to variable n2 in line 8\. Next, the linspace command on Line 10 is used to specify the array of incident angles. The argument of the linspace command is (first value, last value, number of divisions). The array t1 is the radian of the first value, the last value, and the number of divisions. In a simple calculation using arrays, we do not need to write a code assigning the components individually, as in Fortran or C. In Line 12, we use Snell's law, as shown in Eq. (1.10), to create t2 as an array of refraction angles. The calculation is made for the array of transmission coefficients tp and reflection coefficients rp in p-polarization, transmission coefficients ts, and reflection coefficients rs in s-polarization, using Eqs. (1.11)–(1.14) in Lines 13–16\. We calculate the array of transmission coefficients tp and reflection coefficients rp for p-polarization, as well as transmission coefficients ts and reflection coefficients rs for s-polarization. The next part is the plotting of the results. The arguments of the plot command of the matplotlib library are (an array of variables for the *x*-axis, an array of variables for the *y*-axis, and a definition of the graph name). After Line 18, the label names and font sizes for the *x*- and *y*-axes are specified. Superscripts, Greek letters, etc. can be written as the r “$…$”, with TeX commands. After specifying the graph's title, font size, grid, plotting range, etc., with the title command, the graph is displayed with the show() command.Page 6

The results obtained using this program are shown in [Figure 1.2](#chapter1.xhtml_fig1_2). The transmission coefficients at an incident angle of 0^∘ is equal for both polarizations: *t*[12]^(*p*) = *t*[12]^(*s*) = 0.8. This is because there is no distinction between the polarizations. As the angle increases, the transmission coefficient decreases monotonically and is zero at 90^∘. The reflection coefficient *r*[12]^(*p*) is 0.2 and *r*[12]^(*s*) = −0.2 at 0^∘. The values with opposite signs between p- and s-polarization are due to the definitions of the positive direction of the electric field for the incident and reflected light in p-polarization. *r*[12]^(*p*) crosses zero. Before and after the crossing, the sign of the electric field of the reflected light is reversed.

![A set of four curves are depicted on a graph. The horizontal axis is labeled from 0 to 90 in increments of 10, and the vertical axis ranges from negative 1.0 to 1.0\. Two solid curves begin near 0.7 at the vertical axis and curve downward toward 0 at 90 on the horizontal axis. Two dashed curves start near 0 and negative 0.2, both decreasing to negative 1.0 at 90, with the darker dashed curve remaining above the lighter one throughout.](images/fig1_2.jpg)

Figure 1.2 Transmission and reflection coefficients (*n*[1] = 1, *n*[2] = 1.5). [⏎](#chapter1.xhtml_b1fig1_2)

Page 7Next, using [Program 1.2](#chapter1.xhtml_pro1_2), we consider the reflectance *R* and transmittance *T* calculated for each polarization when the light is incident from Medium 1\. The results are shown in [Figure 1.3](#chapter1.xhtml_fig1_3). The direction of polarization is shown as superscripts, *T*[12]^(*p*), *T*[12]^(*s*), *R*[12]^(*p*), and *R*[12]^(*s*). At the angle of incidence of 0^∘, both *R*[12]^(*p*) and *R*[12]^(*s*) are 0.04\. The reflectivity for p-polarized light *R*[12]^(*p*) decreases until the Page 8Brewster angle, *θ*[*B*], where it becomes zero. After that, as the angle of incidence increases, *T*[12]^(*s*) elevates sharply and reaches unity at an angle of incidence of 90^∘. On the other hand, the reflectivity for s-polarized light *R*[12]^(*s*) increases monotonically to unity at an angle of incidence of 90^∘. Note that *R*[12]^(*p*) ≤ *R*[12]^(*s*) at any angle of incidence. s-polarized light is more reflective than p-polarized light.

![A set of four curves is depicted as a graph showing R and T versus angle of incidence theta 1\. The horizontal axis ranges from 0 to 90 in steps of 10, and the vertical axis labeled R comma T ranges from 0 to 1.0\. Two solid curves labeled T 1 2 s and T 1 2 p decrease with angle, with T 1 2 s staying higher. Two dashed curves labeled R 1 2 s and R 1 2 p increase, with R 1 2 p rising sharply after 60.](images/fig1_3.jpg)

Figure 1.3 Reflectivity *R* and transmittance *T* (*n*[1] = 1.0, *n*[2] = 1.5). The Brewster angle *θ*[*B*] is 56.3^∘. [⏎](#chapter1.xhtml_b1fig1_3)

Brewster angle *θ*[*B*] is obtained by finding the angle at which *r*[*p*] in Eq. (1.13) is zero. Therefore,

$$\begin{array}{l} {\tan\theta_{B} = \frac{n_{2}}{n_{1}}.} \end{array}$$(1.18)

At the Brewster angle, the reflectance for p-polarized light is zero, i.e., the transmittance is one. The output window of a high-power laser is designed to be at this angle to prevent damage to the laser crystal. As for the transmittance, both *T*[12]^(*p*) and *T*[12]^(*s*) are 0.96 at normal incidence. As the angle of incidence increases, *T*[12]^(*s*) decreases monotonically for s-polarized light and becomes zero at the angle of incidence of 90^∘. On the other hand, *T*[12]^(*p*) increases up to the Brewster angle *θ*[*B*], where it is unity. Then, as the angle of incidence increases, *T*[12]^(*s*) rapidly decreases to zero at an angle of incidence of 90^∘.

Next, consider the case where the refractive index of the incident medium is larger than that of the transmission medium. Snell's law (Eq. (1.1)) gives sin *θ*[2] as

$$\begin{array}{l} {\sin\theta_{2} = \frac{n_{1}}{n_{2}}\sin\theta_{1}.} \end{array}$$(1.19)

Total reflection occurs when the angle of incidence is greater than the critical angle, *θ*[*c*], which is given by sin *θ*[*c*] = *n*[2]/*n*[1], sin *θ*[2] > 1. This problem is mathematically solved by making *θ*[2] a complex number. However, this requires some ingenuity when programming in Python. cos *θ*[2] is a purely imaginary number. This is because it is

$$\begin{array}{l} {\cos\theta_{2} = \pm \sqrt{1 - \sin\theta_{2}} = \pm i\sqrt{\left( \frac{n_{1}}{n_{2}} \right)^{2}\sin\theta_{1} - 1}.} \end{array}$$(1.20)

Here, $i = \sqrt{- 1}$. Therefore, in [Program 1.3](#chapter1.xhtml_pro1_3), sin *θ*[1], sin *θ*[2], cos *θ*[1], and cos *θ*[2] are written as complex variables s1, s2, c1, and c2, respectively. The reflection coefficients, rs and rp, are also complex numbers, so when converting them into reflectivity and transmittance, the square of their absolute value must be taken, as described in Lines 24 and 25\. In [Program 1.3](#chapter1.xhtml_pro1_3), the reflectance is obtained using the abs function.

[Figure 1.4](#chapter1.xhtml_fig1_4) shows the results obtained using this program. The Brewster angle for p-polarized light exists even when the light is incident from a higher refractive index side. The reflectance is always higher for s-polarized light than for p-polarized light. As the incidence angle increases, the reflectance reaches unity after the critical angle, indicating that all light energy is reflected. This state is called total reflection. All light energy is reflected in Medium 1, but there is an extinction wave (called “evanescent wave”) in Medium 2\. It is an electromagnetic wave decaying with the distance from the interface. The following equation can express evanescent waves.

$$\begin{array}{ll} & {E_{2}^{+} = t_{12}E_{1}^{+}\exp\left( i\left( \frac{n_{1}}{n_{2}}k_{2}\sin\theta_{1}x \right) \right)} \\ \ & {\times \exp\left( - k_{2}\sqrt{\left( \frac{n_{1}}{n_{2}} \right)^{2} - \sin^{2}\theta_{1}} \cdot z \right)\exp( - i\omega t)} \end{array}$$(1.21)

Page 11

![Two reflectance curves on a graph show R versus the angle of incidence theta 1\. The horizontal axis is labeled as angle of incidence theta 1 and ranges from 0 to 90 in increments of 10\. The vertical axis is labeled R and ranges from 0 to 1.0\. A curve labeled R 1 2 s gradually increases from near 0 to 1.0\. A curve labeled R 1 2 p remains low until around 40 then rises steeply to reach 1.0 near 45\. Both curves stay at 1.0 beyond 50.](images/fig1_4.jpg)

Figure 1.4 Reflectance as a function of incident angle when the refractive index of Medium 1 is greater than that of Medium 2 (*n*[1] = 1.5, *n*[2] = 1). [⏎](#chapter1.xhtml_b1fig1_4)

In the *x*-direction, there is an oscillating wave with a wavenumber of $(\frac{n_{1}}{n_{2}})k_{2}$, and its amplitude decays in the *z*-direction with distance from the interface. The distance at which the amplitude intensity is 1/*e* is called the penetration depth *z*[*d*]. From Eq. (1.21), *z*[*d*] is given by

$$\begin{array}{l} {z_{d} = \frac{\lambda_{0}}{2\pi\sqrt{n_{1}^{2}\sin^{2}\theta_{1} - n_{2}^{2}}}.} \end{array}$$(1.22)

The penetration length is generally in the order of the wavelength of light. It increases rapidly as the angle of incidence approaches the critical angle *θ*[*c*] and diverges to infinity at the critical angle.

## 1.3 Reflection and transmission of thin films

The previous section describes the calculation of reflection and transmission at the interface of two isotropic media. While this can be applied to reflection on water surfaces or thick glass plates, the object is often a membrane or slab. It becomes necessary to determine the reflectance and transmittance of a multilayer. In this section, we first consider a simple three-layer problem and then describe the transfer matrix method, which allows the calculation of the reflectance and transmittance of any multilayers.

Consider the light incident on a thin film, as shown in [Figure 1.5](#chapter1.xhtml_fig1_5). For example, this is the case for a soap bubble where Mediums 1 and 3 are air and Page 12Medium 2 is a soap film. Let the refractive indices in each layer be *n*[1], *n*[2], and *n*[3], and the reflection coefficient *r*[13] and transmission coefficient *t*[13], the total reflectivity *R*[13], and the total transmittance *T*[13] of this multilayer film. As shown in the figure, the reflection and transmission coefficients can be calculated as an infinite series sum of the reflected and transmitted optical electric fields. The results are

$$\begin{array}{ll} r_{13} & {= \frac{r_{12} + r_{23}\exp(2k_{2z}d_{2}i)}{1 + r_{23}r_{12}\exp(2k_{2z}d_{2}i)}} \end{array}$$(1.23)

$$\begin{array}{ll} t_{13} & {= \frac{t_{12}t_{23}\exp(k_{2z}d_{2}i)}{1 + r_{23}r_{12}\exp(2k_{2z}d_{2}i)}.} \end{array}$$(1.24)

![A series of wave paths between three horizontal layers is depicted as a diagram with labels for Medium 1, Medium 2, and Medium 3.](images/fig1_5.jpg) <details id="kfig1_5"><summary>Long Description for Figure 1.5</summary> 

Arrows show wave reflections and transmissions at each interface, with directions marked by expressions like r 1 2, t 1 2, r 2 3, t 2 1, and r 2 1\. Compound paths are shown with multipliers such as t 2 1 phi 2 r 2 3 phi 2 t 1 2 and t 2 3 phi 2 r 2 1 phi 2 r 2 3 phi 2 t 1 2\. The vertical distance between Medium 1 and Medium 3 is labeled d 2, and a label phi 2 equals e x p open i k z d 2 close is placed at the bottom left. Refractive indices n 1, n 2, and n 3 are marked beside each medium. A coordinate system with x, y, and z axes is shown at the right with y pointing out of the plane.</details> 

Figure 1.5 Multiple reflection in a thin film. [⏎](#chapter1.xhtml_b1fig1_5)

The *r*[*i**j*] and *t*[*i**j*] are the reflection and transmission coefficients when light is incident from medium *i* to medium *j*. Also, *k*[2*z*] is the *z*-directional component of the wavenumber vector and is described using the refraction angle *θ*[2] and vacuum wavelength *λ*[0] in layer 2 as follows:

$$\begin{array}{l} {k_{2z} = \frac{2\pi}{\lambda_{0}}n_{2}\cos\theta_{2}} \end{array}$$(1.25)

[Program 1.4](#chapter1.xhtml_pro1_4) shows an example program to calculate the transmission coefficient or transmittance at different angles of incidence. In Line 17, the angle of incidence, t1Deg, is defined as an array; in Lines 18–24, the trigonometric functions are defined as variables, such as s1 = sin *θ*[1] and c1 = cos *θ*[1]. Corresponding to the arrays defined in t1Deg, t1, s1–s3, and c1–c3 are also arrays. The 1*j* used in the argument of exp in Lines 35 and 36 is the way to give imaginary units in Python.Page 13

The angle of incidence depends on the reflectance and transmittance obtained is shown in [Figure 1.6(a)](#chapter1.xhtml_fig1_6). As the refractive indices are all real numbers, there exists an angle at which the reflectance of p-polarized light is zero (Brewster angle). On the other hand, for s-polarized light, the reflectance increases monotonically as the incidence angle increases.

![The plots of R versus angle theta 1 and thickness d 2, with labeled curves displaying rising and oscillating trends are depicted as a graph.](images/fig1_6.jpg) <details id="kfig1_6"><summary>Long Description for Figure 1.6</summary> 

In graph A, the vertical axis is labeled R and ranges from 0 to 1.0, while the horizontal axis is labeled angle of incidence theta 1 and ranges from 0 to 90\. Two curves are shown, one labeled R 1 2 s that increases smoothly from left to right, and another labeled R 1 2 p that dips near 60 before rising to 1.0 at 90\. In graph B, the vertical axis is labeled R and ranges from 0.00 to 0.20, and the horizontal axis is labeled thickness of film d 2 and ranges from 0 to 500\. A single periodic curve with three peaks is shown, peaking near 100, 300, and 450.</details> 

Figure 1.6 (a) Reflectivity *R* from a free-standing film 100 nm-thick for s- and p-polarized light as a function of angle of incidence *θ*[1]. The refractive index of the film is 1.5\. (b) Reflectivity *R* from the free-standing film as a function of the thickness at a wavelength of 500 nm. [⏎](#chapter1.xhtml_b1fig1_6)

Next, using [Program 1.5](#chapter1.xhtml_pro1_5), we calculate the thickness dependence of the reflectance when *λ* = 500 nm light is incident perpendicular to this thin film. The incident angle t1Deg defined in Line 18 is set to a constant zero, and s1–s3 and c1–c3 defined in Lines 20–25 are constants. The results are shown in [Figure 1.6(b)](#chapter1.xhtml_fig1_6). The reflectance increases as the film thickness increases and reaches a maximum value. After that, the reflectance decreases as the film thickness increases and reaches zero. Thus, it can be seen that the reflectance oscillates with the film thickness.Page 15

Page 16

## 1.4 Transfer matrix

The transfer matrix method [[4](#ref01.xhtml_refbib_4)] is a simple method for calculating the optical response of multilayers. Here, we consider the thin film structure of an isotropic medium with *f* layers as shown in [Figure 1.7](#chapter1.xhtml_fig1_7). Let *n*[1], *n*[2], ⋯ *n[f]* be the refractive indices in each layer medium, and find the reflection coefficient *r*[1*f*] and transmission coefficient *t*[1*f*] and the reflectance *R*[1*f*] and transmission *T*[1*f*] of this multilayer. Polarization is expressed as *R*[1*f*]^(*p*) as a superscript, and if the expression is the same for both polarizations, the polarization notation is suppressed. Thicknesses of the first and *f*-th layers are not considered, but the thicknesses of the second through (*f* − 1) layers are considered, as *d*[2], *d*[3], ⋯ *d*[*f* − 1].

![A series of layered media with incident and transmitted wave vectors is depicted as a diagram.](images/fig1_7.jpg) <details id="kfig1_7"><summary>Long Description for Figure 1.7</summary> 

Five horizontal lines represent boundaries between regions with refractive indices labeled n 1, n 2, n i, and n f. In the top layer, wave vectors k I plus and k I minus are shown with an incident angle theta 1 relative to a dashed vertical line. The region labeled d 2 separates n 1 and n 2\. In the middle layer, downward and upward vectors k i plus and k i minus are shown between two lines separated by thickness d i. In the bottom region, a transmitted vector k f plus is directed at an angle theta f from a vertical dashed line. A coordinate axis shows x pointing right and z pointing downward at the right of the figure.</details> 

Figure 1.7 Geometry for the transfer matrix method. [⏎](#chapter1.xhtml_b1fig1_7)

The transmission and reflection coefficients of this multilayer structure can be obtained using the transfer matrix **G**, which is calculated as follows:

$$\begin{array}{l} {\mathbf{G} = \mathbf{M}_{f(f - 1)}\mathbf{\Phi}_{f - 1}\cdots\mathbf{M}_{32}\mathbf{\Phi}_{2}\mathbf{M}_{21}.} \end{array}$$(1.26)

Here, **M**[*i**j*] is a matrix representing the boundary condition between *i*-layer and *j*-layer, and **Φ**[*i*] is a matrix representing the phase change when light propagates through layer *i*. While **M**[*i**j*] varies with polarization, **Φ**[*i*] is independent Page 17of polarization.

$$\begin{array}{ll} \mathbf{M}_{ij} & {= \frac{1}{2n_{i}n_{j}k_{iz}}\begin{pmatrix} {n_{i}^{2}k_{jz} + n_{j}^{2}k_{iz}} & {n_{i}^{2}k_{jz} - n_{j}^{2}k_{iz}} \\ {n_{i}^{2}k_{jz} - n_{j}^{2}k_{iz}} & {n_{i}^{2}k_{jz} + n_{j}^{2}k_{iz}} \end{pmatrix}\mspace{1020mu}(\text{p-polarization})} \end{array}$$(1.27)

$$\begin{array}{ll} \mathbf{M}_{ij} & {= \frac{1}{2k_{iz}}\begin{pmatrix} {k_{iz} + k_{jz}} & {k_{iz} - k_{jz}} \\ {k_{iz} - k_{jz}} & {k_{iz} + k_{jz}} \end{pmatrix}\mspace{5120mu}(\text{s-polarization})} \end{array}$$(1.28)

$$\begin{array}{ll} \mathbf{\Phi}_{i} & {= \begin{pmatrix} {\exp(ik_{iz}d_{i})} & 0 \\ 0 & {\exp( - ik_{iz}d_{i})} \end{pmatrix}\mspace{1020mu}({both\ polarizations})} \end{array}$$(1.29)

Here, *k*[*i**z*] is the wavenumber vector component in the *z*-direction. With the angle of incidence in layer 1, *θ*[1], and the refraction angle in the other layer *i*, *θ[i]*, they are described for the light of vacuum wavelength *λ*[0] as follows:

$$\begin{array}{l} {k_{iz} = \frac{2\pi}{\lambda_{0}}n_{i}\cos\theta_{i}} \end{array}$$(1.30)

Using the component *G*[*i**j*] of the 2×2 matrix **G**, the reflection coefficient *r*[1*f*] and transmission coefficient *t*[1*f*] of the entire layer are written as

$$\begin{array}{ll} r_{1f} & {= - \frac{G_{21}}{G_{22}}} \end{array}$$(1.31)

$$\begin{array}{ll} t_{1f} & {= G_{11} + r_{1f}G_{12} = G_{11} - G_{12}\frac{G_{21}}{G_{22}}.} \end{array}$$(1.32)

The reflectance *R*[1*f*] and transmittance *T*[1*f*] are given as follows:

$$\begin{array}{ll} R_{1f} & {= r_{1f}r_{1f}^{\ast}} \end{array}$$(1.33)

$$\begin{array}{ll} T_{1f} & {= \frac{k_{fz}}{k_{1z}}t_{1f}t_{1f}^{\ast},} \end{array}$$(1.34)

where *r*[1*r*]^* and *r*[1*r*]^* are the complex conjugates of *r*[1*r*] and *t*[1*r*], respectively.

[Program 1.6](#chapter1.xhtml_pro1_6) calculates the reflectance of a thin film using the transfer matrix method. Lines 7, 10, and 15 define functions to create **M**[*i**j*] and **Φ**[*i*] using the matrix command. Lines 46 through 52 prepare an array containing each angle's reflection and transmission coefficients. Lines 59 through 64 calculate the reflection coefficient of a thin film. In Lines 66 and 67, we multiply **M**[*i**j*] and **Φ**[*i*] to create the transfer matrix **G**. From this, the total reflection and transmission coefficients are obtained in Lines 69–75, and the total reflectance and transmittance in Lines 78 and 79\. The results obtained are the same as those obtained in [Program 1.5](#chapter1.xhtml_pro1_5).Page 18

Page 20In Python 2, we cannot use “@” for the multiplication of **M**[*i**j*] and **Φ**[*i*] in part to create the propagation matrix **G** in Lines 66 and 67\. This part must be written with nested dot commands, as in [Program 1.7](#chapter1.xhtml_pro1_7).

Finally, as an application example, we calculate the surface plasmon resonance spectrum using the total reflection attenuation method. Surface plasmon resonance is free-electron waves in a thin metal film interacting with light at the surface under a certain condition. The resonance appears as an optical absorption or an enhancement of the electric field intensity near the surface. For example, when the reflectance of the p-polarized light incident through a prism is measured, as in [Figure 1.8(a)](#chapter1.xhtml_fig1_8), the reflectance drops to a minimum at the angle of incidence on resonance. This angle is called the resonance angle. The resonance angle changes when a dielectric layer is adsorbed on a metal surface or when the ambient medium's refractive index changes, so it is used as an optical sensor for refractive index or biological substances such as proteins and DNA.

![A prism-based configuration and its reflectance behavior are depicted as diagrams labeled A on the left and B on the right.](images/fig1_8.jpg) <details id="kfig1_8"><summary>Long Description for Figure 1.8</summary> 

In diagram A, a triangular high index glass labeled medium 1 is shown with an incident ray entering at angle theta ext, reflecting internally at angle theta 1, and exiting at the opposite face. A thin horizontal layer labeled Au film, noted as medium 2, is below the triangle, followed by a lighter region labeled ambient, marked as medium 3\. A vertical dashed line passes through the triangle, and a double-headed arrow near the Au film indicates a thickness of approximately 50 nanometers. In diagram B, a graph shows reflectance R versus angle of incidence theta 1, with the horizontal axis ranging from 40 to 70 and the vertical axis from 0 to 0.9\. Two curves are shown, labeled R 0 and R 1, both dipping sharply near 55 to 60 and rising again, with R 0 having a deeper minimum.</details> 

Figure 1.8 Surface Plasmon Resonance (a) optical geometry and (b) calculated results. [⏎](#chapter1.xhtml_b1fig1_8)

The results of the calculations using [Program 8.1](#chapter8.xhtml_proA_1) in the Appendix are shown in [Figure 1.8(b)](#chapter1.xhtml_fig1_8). Since water (refractive index 1.33) is assumed as the Page 21ambient medium, we used a high refractive index glass (refractive index 1.86) for the prism. Gold was used as the metallic film, with a thickness of 47 nm. The angle of incidence t1DegOut to the right angle prism is defined as an array. The internal angle *θ*[1] (s1 in the program) caused by refraction at the slope when light is incident on the prism is different. There is a relationship *θ*[1] = 45^∘ + sin (*θ*[*e**x**t*] − 45^∘)/*n*[1] between the angle of incidence *θ*[ext] (external angle) into the right angle prism with refractive index *n*[1] in air and the angle of incidence *θ*[1] inside the prism. The results show that a resonance angle shift of 2.1^∘, which stems from a 10-nm-thick film with a refractive index of 1.5 on the surface of the gold film. Since the accuracy of the angle measurement is 1/1000∼1/100^∘, the adsorption and desorption of minute substances corresponding to a film thickness of 0.1 Å or less can be measured.

## 1.5 Transfer matrix method for anisotropic media

### 1.5.1 Eigen propagation modes and boundary conditions

An optically anisotropic medium is a medium whose refractive index differs depending on the polarization direction. Most optical crystals, liquid crystals, and stretched polymer films are anisotropic. Biaxial media have three different refractive indices, and uniaxial media have two different refractive indices. Here, we consider a uniaxial medium in which the optical axis coincides with the direction normal to the surface of the layer, as shown in [Figure 1.9](#chapter1.xhtml_fig1_9). In this case, there is an extraordinary principal refractive index *n*[*e*], which is the refractive index for polarized light in the direction of the optical axis, and an ordinary refractive index *n*[*o*], which is the refractive index for polarized light[⁵](#chapter1.xhtml_fn1_5). Light propagating in a uniaxial medium is divided into ordinary and extraordinary light, with polarization directions differing by 90^∘. The refractive indices of ordinary and extraordinary light are *n*[*o*] and *n*[*e*](*θ*[2*e*]), respectively, where the angle between the direction of light and the optical axis is *θ*. The extraordinary light refractive index has a value between the extraordinary principal refractive index and the ordinary light refractive index. The exception is when light propagates along the optical axis, in which case only ordinary light exists, and the ordinary refractive index applies in all polarization directions.

![A layered optical configuration is depicted as a diagram showing three horizontal regions labeled Medium 1, Medium 2, and Medium 3\. Medium 1 has refractive index n 1, Medium 2 has ordinary and extraordinary indices n 2 o and n 2 e, and Medium 3 has refractive index n 3.](images/fig1_9.jpg) <details id="kfig1_9"><summary>Long Description for Figure 1.9</summary> 

An incident ray from Medium 1 strikes the interface at angle theta 1 and produces reflected and transmitted rays. Within Medium 2, rays are shown at angles theta 2 o and theta 2 e. The distance between Medium 1 and Medium 3 is labeled d 2\. In Medium 3, the final transmitted ray exits at angle theta 3\. To the right of the central region, an ellipsoid with axes n o and n e is drawn to illustrate index directions, and another ellipse labeled n e of theta 2 e is placed further right. A dashed vertical line marks the central interface, and a coordinate axis shows x and z directions with y coming out of the plane.</details> 

Figure 1.9 Reflection and transmission of an anisotropic film. [⏎](#chapter1.xhtml_b1fig1_9)

We introduce methods for calculating reflection and transmission in multilayers of anisotropic media. The optical configuration is shown in [Figure 1.9](#chapter1.xhtml_fig1_9). The *z*-axis is defined as normal to the surface, and the direction of light propagation is positive. Light is incident from isotropic Medium 1 at Page 22an angle of incidence *θ*[1], passes through a thin film of anisotropic Medium 2 (film thickness *d*[2]), and is transmitted to isotropic Medium 3 at a refraction angle *θ*[3]. Let the refractive indices of Medium 1 and Medium 3 be *n*[1] and *n*[3], respectively, and *η*[*i*] = *k*[*i**z*]/*k*[0] (*i* = 1 or 3), where *k*[*i**z*] is the *z*-component of the wavevector in Medium *i*. We also have the extraordinary light principal refractive index *n*[*e*] and the ordinary light refractive index *n*[*o*] of Medium 2. Let *θ*[2*e*] and *θ*[2*o*] be the corresponding refraction angles.

Find the relationship between the wavenumber vector **k**[2] of light propagating through Medium 2 and the intrinsic polarization. The eigenequation of the light is written with **E**[2] for the light electric field of Medium 2 and *k*[0] as the wavenumber in a vacuum as

$$\begin{array}{l} {\left( k_{2}^{2} - \mathbf{k}_{2}\mathbf{k}_{2} - k_{0}^{2}\hat{\epsilon} \right)\mathbf{E}_{2} = 0.} \end{array}$$(1.35)

*ϵ̂* is the dielectric constant tensor of Medium 2\. With a refractive index *n*[*e*] for extraordinary light and that for ordinary light *n*[*o*], it is

$$\begin{array}{l} {\hat{\epsilon} = \begin{pmatrix} n_{o}^{2} & 0 & 0 \\ 0 & n_{o}^{2} & 0 \\ 0 & 0 & n_{e}^{2} \end{pmatrix}.} \end{array}$$(1.36)

**E**[2] = (*E*[2*x*], *E*[2*y*], *E*[2*z*]) are calculated as follows:

$$\begin{array}{l} {\begin{pmatrix} {\eta_{2}^{2} - n_{o}^{2}} & 0 & {- \kappa\eta_{2}} \\ 0 & {\kappa^{2} + \eta_{2}^{2} - n_{o}^{2}} & 0 \\ {- \kappa\eta_{2}^{2}} & 0 & {\kappa^{2} - n_{e}^{2}} \end{pmatrix}\begin{pmatrix} E_{2x} \\ E_{2y} \\ E_{2z} \end{pmatrix} = 0} \end{array}$$(1.37)

Here, *κ* corresponds to the *x*-directional component *k[x]* of the wavenumber vector, defined as *κ* = *k*[*x*]/*k*[0], and is equal in each layer. Also, *η*[2] is the quantity corresponding to the *z* component *k*[2*z*] of the wavenumber vector in Medium 2, Page 23defined by *η*[2] = *k*[2*z*]/*k*[0]. For this expression to make sense, the determinant must equal zero, leading to the following relationship:

$$\begin{array}{l} {(\kappa^{2} + \eta_{2}^{2} - n_{o}^{2})(n_{e}^{2}n_{o}^{2} - \eta_{2}^{2}n_{o}^{2} - \kappa^{2}n_{e}^{2}) = 0} \end{array}$$(1.38)

Since *κ*, *n*[*o*], *n*[*o*], and *n*[*e*] is known, *η*[2] is unknown. The absolute value of *η*[2] corresponding to normal light is written as *η*[2*o*], and that corresponding to extraordinary light as *η*[2*e*]. Each has multiple solutions, with positive and negative corresponding to the direction of light propagation – positive to light propagating forward (in the positive direction of the *z*-axis), and negative to light propagating backward. They are as follows:

$$\begin{array}{ll} \eta_{2} & {= \pm \eta_{2o},\ {where}\ \eta_{2o} = \sqrt{n_{o}^{2} - \kappa^{2}}} \end{array}$$(1.39)

$$\begin{array}{ll} \eta_{2} & {= \pm \eta_{2e},\ {where}\ \eta_{2e} = \left( \frac{n_{o}}{n_{e}} \right)\sqrt{n_{e}^{2} - \kappa^{2}}} \end{array}$$(1.40)

To distinguish the four eigen propagation modes, we number them as *η*[2]^((1)) = *η*[2*e*], *η*[2]^((2)) = −*η*[2*e*], *η*[2]^((3)) = *η*[2*o*], and *η*[2]^((4)) = −*η*[2*o*]. *η*[2]^((1)) corresponds to extraordinary light propagating forward in Medium 2, *η*[2]^((2)) to extraordinary light propagating backward, *η*[2]^((3)) to ordinary light propagating forward, and *η*[2]^((4)) to ordinary light propagating backward.

In the case of a uniaxial medium with an optical axis normal to the surface, p- and s-polarized light do not affect each other and can be treated independently. First, the boundary conditions between Medium 1 and Medium 2 in p-polarized light are described because the tangential components of the electric and magnetic fields must be continuous,

$$\begin{array}{ll} {\frac{\eta_{1}}{n_{1}}E_{1}^{+} - \frac{\eta_{1}}{n_{1}}E_{1}^{-}} & {= \cos\theta_{2}^{\prime}E_{2}^{+} - \cos\theta_{2}^{\prime}E_{2}^{-}} \end{array}$$(1.41)

$$\begin{array}{ll} {n_{1}E_{1}^{+} + n_{1}E_{1}^{-}} & {= \frac{n_{2o}^{2}}{n_{2e}}\cos\theta_{2}^{\prime}E_{2}^{+} + \frac{n_{2o}^{2}}{n_{2e}}\cos\theta_{2}^{\prime}E_{2}^{-}.} \end{array}$$(1.42)

Here, *θ*[2]^′ is the angle between the surface normal and the Pointing vector. In an anisotropic medium, the wavenumber vector and the Pointing vector do not have the same direction, which differs from the refraction angle *θ*[2*o*] and *θ*[2*e*]. The cosine and sine of *θ*[2]^′ are represented by *n*[*e*] and *n*[*o*] as follows:

$$\begin{array}{ll} {\cos\theta_{2}^{\prime}} & {= \frac{n_{e}\sqrt{n_{e}^{2} - \kappa^{2})}}{\sqrt{n_{e}^{4} + \kappa^{2}(n_{o}^{2} - n_{e}^{2})}} = \frac{n_{e}^{2}\eta_{2e}}{n_{o}\sqrt{n_{e}^{4} + \kappa^{2}(n_{o}^{2} - n_{e}^{2})}}} \end{array}$$(1.43)

$$\begin{array}{ll} {\sin\theta_{2}^{\prime}} & {= \frac{n_{o}\kappa}{\sqrt{n_{e}^{4} + \kappa^{2}(n_{o}^{2} - n_{e}^{2})}}} \end{array}$$(1.44)

The boundary conditions between Medium 2 and Medium 3 are

$$\begin{array}{ll} \ & {\cos\theta_{2}^{\prime}\phi_{2e}^{+}E_{2}^{+} - \cos\theta_{2}^{\prime}\phi_{2e}^{-}E_{2}^{-} = \frac{\eta_{3}}{n_{3}}E_{3}^{+}} \end{array}$$(1.45)

$$\begin{array}{l} {\frac{n_{2o}^{2}}{n_{2e}}\cos\theta_{2}^{\prime}\phi_{2e}^{+}E_{2}^{+} + \frac{n_{2o}^{2}}{n_{2e}}\cos\theta_{2}^{\prime}\phi_{2e}^{-}E_{2}^{-} = n_{3}E_{3}^{+}.} \end{array}$$(1.46)

Page 24Here, *ϕ*[2] is the phase difference during propagation and *ϕ*[2*e*]^± = exp (±*i**η*[2*e*]*d*[2]). Although there are five unknowns, these equations can be solved because the ratio of *E*[1]^− to *E*[1]^+ is the reflection coefficient *r* = *E*[1]^−/*E*[1]^+ and the ratio of *E*[3]^+ to *E*[1]^+ is the transmission coefficient *t* = *E*[3]^+/*E*[1]^+.

Next, we describe the boundary conditions for Mediums 1 and 2 for s-polarized light.

$$\begin{array}{ll} {E_{1}^{+} + E_{1}^{-}} & {= E_{2}^{+} + E_{2}^{-}} \end{array}$$(1.47)

$$\begin{array}{ll} {\eta_{1}E_{1}^{+} - \eta_{1}E_{1}^{-}} & {= \eta_{2o}E_{2}^{+} - \eta_{2o}E_{2}^{-}} \end{array}$$(1.48)

The boundary conditions between Medium 2 and Medium 3 are as follows:

$$\begin{array}{ll} {\phi_{2o}^{+}E_{2}^{+} + \phi_{2o}^{-}E_{2}^{-}} & {= E_{3}^{+}} \end{array}$$(1.49)

$$\begin{array}{ll} {\eta_{2o}\phi_{2o}^{+}E_{2}^{+} - \eta_{2o}\phi_{2o}^{-}E_{2}^{-}} & {= \eta_{3}E_{3}^{+}.} \end{array}$$(1.50)

Here, *ϕ*[2*o*]^± = exp (±*i**η*[2*o*]*d*[2]). The transmission coefficient and transmittance for s-polarized light can be obtained from these equations.

### 1.5.2 Transfer matrix method for anisotropic medium

Solving a series of equations with the boundary conditions is easy to understand in its physical meaning, but it is not practical for calculations dealing with multilayers. It is complicated when the optical axis is not normal to the surface or in the plane of incidence. Here, we introduce a calculation method using the transfer matrix that solves these problems, proposed by Bethune [[5](#ref01.xhtml_refbib_5)].

First, the polarization unit vector **u** corresponding to each eigenvector is obtained. In the case of uniaxial media where the optical axis is along the surface normal, **u** can be easily obtained, as shown below, but in other cases, some calculation is required. For extraordinary light, from the three conditions, the electric field vector is in the *xz* plane, is orthogonal to the wavenumber vector, and is a unit vector. We have

$$\begin{array}{l} {\mathbf{u}^{(1)} = \begin{pmatrix} {- \cos\theta^{\prime}} \\ 0 \\ {\sin\theta^{\prime}} \end{pmatrix}\mspace{3590mu}\mathbf{u}^{(2)} = {\begin{pmatrix} {\cos\theta^{\prime}} \\ 0 \\ {\sin\theta^{\prime}} \end{pmatrix}.}} \end{array}$$(1.51)

Here, *θ*^′ is the angle between the Pointing vector and the *z*-axis. The direction of polarization for ordinary light is

$$\begin{array}{l} {\mathbf{u}^{(3)} = \mathbf{u}^{(4)} = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}.} \end{array}$$(1.52)

The boundary condition is that the tangential components of the electric and magnetic fields are continuous. As shown in [Section 1.4](#chapter1.xhtml_sec1_4), for p- and s-polarized light in medium *i*, the electric fields of the forward and backward propagating Page 25light are summarized, and a vector **E**[*i*] is defined. The polarization and the direction of light propagation are expressed as superscripts, respectively.

$$\begin{array}{l} {\mathbf{E}_{i} = \begin{pmatrix} E_{i}^{p +} \\ E_{i}^{p -} \\ E_{i}^{s +} \\ E_{i}^{s -} \end{pmatrix}} \end{array}$$(1.53)

On the other hand, to incorporate the continuity condition at the boundary, it is sufficient to consider the following four components of the electric and magnetic field components, called the Berreman vector **ψ**.

$$\begin{array}{l} {\mathbf{\psi}_{i} = \begin{pmatrix} E_{x} \\ B_{y} \\ E_{y} \\ {- B_{x}} \end{pmatrix}} \end{array}$$(1.54)

The relationship between **ψ**[*i*] and **E**[*i*] is written as

$$\begin{array}{l} {\mathbf{\psi}_{i} = \mathbf{\Pi}_{i}\mathbf{E}_{i}.} \end{array}$$(1.55)

Here, **Π**[*i*] can be written using *η* and *u* of Medium 2 from Eq. (1.5) as follows:

$$\begin{array}{l} {\mathbf{\Pi}_{i} = \begin{pmatrix} u_{x}^{(1)} & u_{x}^{(2)} & u_{x}^{(3)} & u_{x}^{(4)} \\ {\eta^{(1)}u_{x}^{(1)} - \kappa u_{z}^{(1)}} & {\eta^{(2)}u_{x}^{(2)} - \kappa u_{z}^{(2)}} & {\eta^{(3)}u_{x}^{(3)} - \kappa u_{z}^{(3)}} & {\eta^{(4)}u_{x}^{(4)} - \kappa u_{z}^{(4)}} \\ u_{y}^{(1)} & u_{y}^{(2)} & u_{y}^{(3)} & u_{y}^{(4)} \\ {\eta^{(1)}u_{y}^{(1)}} & {\eta^{(2)}u_{y}^{(2)}} & {\eta^{(3)}u_{y}^{(3)}} & {\eta^{(4)}u_{y}^{(4)}} \end{pmatrix}} \end{array}$$(1.56)

If Medium 2 is uniaxial and the optical axis is along the surface normal,

$$\begin{array}{l} {\mathbf{\Pi}_{2} = \begin{pmatrix} {\cos\theta_{2}^{\prime}} & {- \cos\theta_{2}^{\prime}} & 0 & 0 \\ {\frac{n_{2o}^{2}}{n_{2e}}\cos\theta_{2}^{\prime}} & {\frac{n_{2o}^{2}}{n_{2e}}\cos\theta_{2}^{\prime}} & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & \eta_{2o} & {- \eta_{2o}} \end{pmatrix}.} \end{array}$$(1.57)

It consists of two independent 2×2 matrices, indicating that p- and s-polarized light can be treated independently, although a diagonal component generally arises, and p- and s-polarized light interact. In other words, when p-polarized light is incident, the reflected or transmitted light involves an s-polarized component.

Medium 1 and Medium 3 are isotropic media, then **Π**[*i*]  (*i* = 1 or 3) is written as follows:

$$\begin{array}{l} {\mathbf{\Pi}_{i} = \begin{pmatrix} \frac{\eta_{i}}{n_{i}} & {- \frac{\eta_{i}}{n_{i}}} & 0 & 0 \\ n_{i} & n_{i} & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & \eta_{i} & {- \eta_{i}} \end{pmatrix}} \end{array}$$(1.58)

Page 26Now, let **ψ**[*i*] be the Berreman vector in medium *i*,

$$\begin{array}{ll} {\mathbf{\Pi}_{2}\mathbf{\psi}_{2}} & {= \mathbf{\Pi}_{1}\mathbf{\psi}_{1}} \end{array}$$(1.59)

$$\begin{array}{ll} {\mathbf{\Pi}_{3}\mathbf{\psi}_{3}} & {= \mathbf{\Pi}_{2}\Phi_{2}\mathbf{\psi}_{2}.} \end{array}$$(1.60)

The *Φ*[2] gives the phase difference of the light propagating through Medium 2 and is expressed as follows:

$$\begin{array}{l} {\Phi_{2} = \begin{pmatrix} \phi_{2e}^{+} & 0 & 0 & 0 \\ 0 & \phi_{2e}^{-} & 0 & 0 \\ 0 & 0 & \phi_{2o}^{+} & 0 \\ 0 & 0 & 0 & \phi_{2o}^{-} \end{pmatrix}} \end{array}$$(1.61)

Here, *ϕ*[2*e*]^± = exp (±*i**η*[2*e*]*d*[2]) and *ϕ*[2*o*]^± = exp (±*i**η*[2*o*]*d*[2]).

From Eqs. (1.59) and (1.60), we have

$$\begin{array}{l} {\mathbf{\Pi}_{3}\mathbf{\psi}_{3} = (\mathbf{\Pi}_{3}^{- 1}\mathbf{\Pi}_{2})\Phi_{2}(\Pi_{2}^{- 1}\mathbf{\Pi}_{1})\mathbf{\psi}_{1} = \mathbf{M}_{32}\Phi_{2}\mathbf{M}_{21},} \end{array}$$(1.62)

where **M**[*j**i*] = **Π**[*j*]^(−1)**Π**[*i*]. Although the inverse matrix of **Π** does not exist in isotropic media or in uniaxial media when the surface normal and the optical axis coincide, the optical model considered here allows the use of the effective inverse matrix shown below.

$$\begin{array}{ll} \mathbf{\Pi}_{2}^{- 1} & {= \frac{1}{2}\begin{pmatrix} \frac{1}{\cos\theta_{2}^{\prime}} & \frac{\eta_{2e}}{n_{2o}^{2}\cos\theta_{2}^{\prime}} & 0 & 0 \\ {- \frac{1}{\cos\theta_{2}^{\prime}}} & \frac{\eta_{2e}}{n_{2o}^{2}\cos\theta_{2}^{\prime}} & 0 & 0 \\ 0 & 0 & 1 & \frac{1}{\eta_{2o}} \\ 0 & 0 & 1 & {- \frac{1}{\eta_{2o}}} \end{pmatrix}} \end{array}$$(1.63)

$$\begin{array}{ll} \mathbf{\Pi}_{i}^{- 1} & {= \frac{1}{2}\begin{pmatrix} \frac{n_{i}}{\eta_{i}} & \frac{1}{n_{i}} & 0 & 0 \\ {- \frac{n_{i}}{\eta_{i}}} & \frac{1}{n_{i}} & 0 & 0 \\ 0 & 0 & 1 & \frac{1}{\eta_{i}} \\ 0 & 0 & 1 & {- \frac{1}{\eta_{i}}} \end{pmatrix}\mspace{5120mu}(i = 1\ {or}\ 3)} \end{array}$$(1.64)

### 1.5.3 Hyperbolic metamaterials

Here, we consider reflectance and transmittance in hyperbolic metamaterials (HMMs) as an example of calculating an effective anisotropic medium. The multilayers composed of thin films thinner than the wavelength of light, as shown in [Figure 1.10(a)](#chapter1.xhtml_fig1_10), is an effective anisotropic media with different eigenwavenumber vectors in the surface normal and in-plane directions. In particular, when alternating layers of metal and dielectric are used, the iso-wavenumber surface becomes an HMM, which is a hyperbolic surface, and the wavenumber in the surface normal direction can be increased, and other peculiar optical properties are exhibited [[6](#ref01.xhtml_refbib_6)]. This can be understood by the effective medium approximation (EMA), in which the multilayer is regarded as an Page 27effective medium, as shown in [Figure 1.10(b)](#chapter1.xhtml_fig1_10). Consider the case where the HMM comprises two types of mediums, A and B. Let the dielectric constants of each be *ϵ*[*A*] and *ϵ*[*B*]. The thicknesses of the thin films are equal and are *d*[*A*] and *d*[*B*], respectively. The effective dielectric constant depends on the direction of polarization and can be written as follows, where the dielectric constants in the *z* and in-plane directions are *ϵ[z]* and *ϵ*[∥], respectively.

$$\begin{array}{l} {\epsilon_{z} = \frac{\epsilon_{A}\epsilon_{B}}{q\epsilon_{B} + (1 - q)\epsilon_{A}}} \end{array}$$(1.65)

$$\begin{array}{l} {\epsilon_{\parallel} = q\epsilon_{A} + (1 - q)\epsilon_{B}} \end{array}$$(1.66)

![Two rectangular block structures. In diagram A, a stack of alternating horizontal layers is shown, with layers labeled epsilon A and epsilon B on the side. The top and side faces of the block are smooth and continuous, while the layered structure is visible along the side edge. In diagram B, a single homogeneous rectangular block is shown with the label epsilon e f f written on the front face. Both blocks have the same overall dimensions and orientation.](images/fig1_10.jpg)

Figure 1.10 Mutilayer(a) and effective medium(b). [⏎](#chapter1.xhtml_b1fig1_10)

Here, *q* is the volume fraction of medium A and *q* = *d*[*A*]/(*d*[*A*] + *d*[*B*]). Therefore, the *z*-directional component perpendicular to the surface differs from the in-plane surface component, and the HMM can be regarded as a uniaxial anisotropic medium with the optical axis perpendicular to the surface.

Generally, anisotropic media with optical axes in the *x*-, *y*-, and *z*-directions have a diagonalized permittivity tensor. If the components in the *x*-, *y*-, and *z*-directions are *ϵ*[*x**x*], *ϵ*[*y**y*], and *ϵ*[*z**z*] respectively, we can consider the dielectric constant ellipsoid shown by the following equation:

$$\begin{array}{l} {\frac{x^{2}}{\epsilon_{xx}} + \frac{y^{2}}{\epsilon_{yy}} + \frac{z^{2}}{\epsilon_{zz}} = 1} \end{array}$$(1.67)

The dispersion relation of light propagating through this medium can be obtained from Eq. (1.38). As *ϵ*[*x**x*] = *ϵ*[*y**y*] = *ϵ*[∥] and *ϵ*[*z*] = *ϵ*[*z**z*], and by multiplying both sides by the wavenumber in the vacuum, for the ordinary light, the dispersion relation is

$$\begin{array}{l} {\frac{k_{x}^{2}}{\epsilon_{\parallel}} + \frac{k_{y}^{2}}{\epsilon_{\parallel}} + \frac{k_{z}^{2}}{\epsilon_{\parallel}} = \left( \frac{\omega}{c} \right)^{2},} \end{array}$$(1.68)

and for the extraordinary light,

$$\begin{array}{l} {\frac{k_{x}^{2}}{\epsilon_{z}} + \frac{k_{y}^{2}}{\epsilon_{z}} + \frac{k_{z}^{2}}{\epsilon_{\parallel}} = \left( \frac{\omega}{c} \right)^{2}.} \end{array}$$(1.69)

Page 28Since it is clear that the dispersion relation for ordinary light is a sphere of radius $\sqrt{\epsilon_{\parallel}}\left( \frac{\omega}{c} \right)$, we now deal with the dispersion relation for extraordinary light. Considering three cases according to the signs of *ϵ*[∥] and *ϵ[z]* is necessary. [Program 1.8](#chapter1.xhtml_pro1_8) calculates the dispersion relation between the values taken by the wavenumber vector components when the signs of *ϵ*[∥] and *ϵ[z]* are positive. Eq. (1.68) can be easily understood if it is expressed in terms of the polar angle *θ* and azimuthal angle *ϕ* regarding the mediating variables. With this, we can write

$$\begin{array}{ll} x & {= \sqrt{\epsilon_{z}}\sin\theta\cos\phi} \end{array}$$(1.70)

$$\begin{array}{ll} y & {= \sqrt{\epsilon_{z}}\sin\theta\sin\phi} \end{array}$$(1.71)

$$\begin{array}{ll} z & {= \sqrt{\epsilon_{\parallel}}\cos\theta.} \end{array}$$(1.72)

The mesh is created with the grid mesh command in Line 12 before plotting and storing in the lists uu and vv. Plotting is made with the plot_wireframe command. The calculation result is a rotating ellipsoid as shown in [Figure 1.11(a)](#chapter1.xhtml_fig1_11).Page 29

![Three surface geometries are depicted as 3 D plots labeled A, B, and C. In plot A, a closed ellipsoid is centered at the origin with x, y, and z axes from negative 10 to 10, under epsilon parallel greater than 0 and epsilon z greater than 0\. In plot B, a double cone spans z from negative 30 to 30, with x and y from negative 20 to 20\. In plot C, a two-sheet surface opens along z, with all axes from negative 6 to 6.](images/fig1_11.jpg)

Figure 1.11 Dispersion relation of the multilayer film. (a) Both *ϵ*[∥] and *ϵ[z]* are positive, (b) positive *ϵ*[∥] and negative *ϵ[z]*, and (c) negative *ϵ*[∥] and positive *ϵ[z]*. [⏎](#chapter1.xhtml_b1fig1_11)

On the other hand, if *ϵ*[∥] is positive and *ϵ[z]* is negative, the dispersion relation becomes hyperbolic as shown in [Figure 1.11(b)](#chapter1.xhtml_fig1_11). Eq. (1.68) in terms of the parameters is expressed as

$$\begin{array}{ll} x & {= \sqrt{\epsilon_{z}}\sec\theta\cos\phi} \end{array}$$(1.73)

$$\begin{array}{ll} y & {= \sqrt{\epsilon_{z}}\sec\theta\sin\phi} \end{array}$$(1.74)

$$\begin{array}{ll} z & {= \sqrt{\epsilon_{\parallel}}\tan\theta.} \end{array}$$(1.75)

When *ϵ*[∥] is negative and *ϵ[z]* is positive, it is

$$\begin{array}{ll} x & {= \sqrt{\epsilon_{z}}\tan\theta\cos\phi} \end{array}$$(1.76)

$$\begin{array}{ll} y & {= \sqrt{\epsilon_{z}}\tan\theta\sin\phi} \end{array}$$(1.77)

$$\begin{array}{ll} z & {= \sqrt{\epsilon_{\parallel}}\sec\theta.} \end{array}$$(1.78)

[Program 1.9](#chapter1.xhtml_pro1_9) illustrates this relation, in which epx and epz are both absolute dielectric permittivity values, the positive and negative of which are chosen by describing the parameters. The fact that the dispersion relation is hyperbolic indicates the possibility of obtaining large wavenumber vector components.

Finally, the results of the calculation for negative *ϵ*[∥] and positive *ϵ[z]* are shown in [Figure 1.11(c)](#chapter1.xhtml_fig1_11). [Program 1.10](#chapter1.xhtml_pro1_10) shows epx and epz, which are absolute dielectric permittivity values. For the convenience of mesh grid fabrication, the positive and negative portions of the *z*-axis are plotted separately and finally shown as a single surface. This case is characterized by the existence of a gap in *k[z]*.

For a multilayer structure consisting of eight layers of dielectric (TiO[2]) and metal (Ag) with a thickness of 10 nm, as shown in [Figures 1.12(a)](#chapter1.xhtml_fig1_12) and [1.12(b)](#chapter1.xhtml_fig1_12), we calculate the wavelength dependence of reflectivity and Page 32transmittance. They are compared with the wavelength dependence of reflectivity and transmittance of an 80-nm thick film of an effective medium shown in [Figure 1.12(c)](#chapter1.xhtml_fig1_12). The difference in the structures between (a) and (b) is whether the top layer is metal (Ag) or dielectric (TiO[2]). Calculations for multilayer structures can be performed using the method introduced in [Section 1.4](#chapter1.xhtml_sec1_4). On the other hand, since the effective medium is a single layer but an anisotropic medium, the calculation introduced in [Section 1.5](#chapter1.xhtml_sec1_5) was adopted. In addition, the dielectric constants *ϵ*[TiO2] of the dielectric (TiO[2]) and *ϵ*[Ag] of the metal (Ag) are assumed to follow the following functions [[7](#ref01.xhtml_refbib_7)].

$$\begin{array}{ll} \epsilon_{TiO2} & {= 5.193 + \frac{0.244}{(\lambda/1000)^{2} - 0.0803}} \end{array}$$(1.79)

$$\begin{array}{ll} \epsilon_{Ag} & {= 3.691 - \frac{9.1522}{(1242/\lambda)^{2} + i0.021 \ast (1242/\lambda)}} \end{array}$$(1.80)

![Three block diagrams. In diagram A, labeled M L 1, a multilayered stack is shown with alternating thin layers, two of which are labeled A g and T i O 2, and a downward arrow points toward the structure. In diagram B, labeled M L 2, a similar multilayered stack is shown with the same arrow pointing downward. In diagram C, labeled E M A, a single uniform block is shown with a downward arrow pointing to it and the label effective medium written inside.](images/fig1_12.jpg)

Figure 1.12 Silver and titanium dioxide multilayer films (a) and (b). Their effective medium (c). [⏎](#chapter1.xhtml_b1fig1_12)

Using [Program 8.2](#chapter8.xhtml_proA_2) shown in the Appendix, the reflectivity and transmittance are shown for [Figure 1.13](#chapter1.xhtml_fig1_13) at an incidence angle of 0^∘ and for [Figure 1.14](#chapter1.xhtml_fig1_14) at an incidence angle of 45^∘. The reflectivity differs slightly between ML1 and ML2, but the transmittance agrees. The difference in reflectance is due to a slight difference in absorption by Ag, and the agreement in transmittance can be explained by the optical reciprocity theorem in transmission. The values differ on the short wavelength side, but the characteristics are similar. When the incident angle is 45^∘, the EMA and ML models almost coincide on the wavelength side longer than 450 nm at 0^∘ incident angle.

![Two optical property plots are depicted as graphs labeled A and B. In graph A, reflectivity R is plotted from 0 to 1.0 over wavelengths 300 to 1000 nanometers, with three curves labeled M L 1, M L 2, and E M A. M L 1 and M L 2 have similar peaks and dips, while E M A rises gradually. In graph B, transmittance T is shown, with E M A peaking near 400 and declining, above M L 1 and M L 2.](images/fig1_13.jpg)

Figure 1.13 Calculated reflectance and transmittance of the multilayer at normal incidence; ML1 and ML2 refer to the structures in [Figures 1.12(a)](#chapter1.xhtml_fig1_12) and [(b)](#chapter1.xhtml_fig1_12), respectively; EMA is the effective medium shown in [Figure 1.12(c)](#chapter1.xhtml_fig1_12). [⏎](#chapter1.xhtml_b1fig1_13)

![Four polarization-resolved optical property plots are depicted as graphs labeled A through D. In graphs A and B, reflectivity R is shown for s and p polarization with three curves labeled M L 1, M L 2, and E M A, all ranging from 300 to 1000 nanometers. In graphs C and D, transmittance T is plotted for s and p polarization, where E M A peaks higher near 400, and M L 1 and M L 2 remain lower and closely aligned.](images/fig1_14.jpg)

Figure 1.14 Calculated reflectance and transmittance of the multilayer at an angle of incidence of 45^∘. (a) Reflection spectrum of s-polarized light, (b) reflection spectrum of p-polarized light, (c) transmission spectrum of s-polarized light, and (d) reflection spectrum of p-polarized light. ML1 and ML2 refer to the structures in [Figures 1.12(a)](#chapter1.xhtml_fig1_12) and [(b)](#chapter1.xhtml_fig1_12), respectively. EMA is the effective medium shown in [Figure 1.12(c)](#chapter1.xhtml_fig1_12). [⏎](#chapter1.xhtml_b1fig1_14)

Page 33A plot of the effective dielectric constant *ϵ*[∥] and *ϵ[z]* of the effective medium using [Program 1.11](#chapter1.xhtml_pro1_11) is shown in [Figure 1.15](#chapter1.xhtml_fig1_15). The imaginary part of *ϵ*[∥] is extremely small, but the real part is positive on the short wavelength side and negative on the long wavelength side after 450 nm. In other words, the effective medium behaves as a dielectric at short wavelengths and as a metal at long wavelengths. Also, *ϵ*[∥] = 0 is realized at 450 nm, indicating that the real part of the refractive index is close to zero. On the other hand, the sign of the real part of *ϵ[z]* is opposite to *ϵ*[∥].Page 34

![Two dielectric property plots are depicted as graphs labeled A and B. In graph A, epsilon parallel is plotted with R e of epsilon parallel decreasing from 10 to negative 25, and I m of epsilon parallel near zero, over 300 to 1000 nanometers. In graph B, epsilon z is plotted with R e of epsilon z diverging near 470 and I m of epsilon z peaking sharply, both over the same wavelength range.](images/fig1_15.jpg)

Figure 1.15 Dielectric constant of the effective medium (a) *ϵ*[∥] and (b) *ϵ[z]*. Both the real and imaginary parts are plotted. [⏎](#chapter1.xhtml_b1fig1_15)

Page 36

# 2Electromagnetic Analysis of Spheres

DOI: [10.1201/9781003357674-2](https://doi.org/10.1201/9781003357674-2)

When light is irradiated to a small substance, scattering and absorption occur. Analytical solutions are available for small spheres and cylinders. This chapter uses Python to describe calculation programs for scattering and absorption by small spheres. If the sphere is much smaller than the wavelength of light, the long wavelength approximation can be adopted, and calculation is simple. Otherwise, calculation based on the Mie theory is necessary, which is complicated. This chapter deals with both cases.

## 2.1 Theory

### 2.1.1 Long wavelength approximation

The long wavelength approximation (quasi-static approximation) can be applied when the diameter of the sphere is sufficiently small compared to the wavelength of the light (approximately 1/7th of the wavelength or less). When the light electric field can be considered static, it is much easier to handle than calculations incorporating the retardation. Consider the absorption and scattering spectra of a nanosphere, as shown in [Figure 2.1(a)](#chapter2.xhtml_fig2_1), where the refractive index of the surrounding medium and that of the sphere are *n*[1] and *n*[2], respectively. The following equation gives the polarizability *α* of the sphere with a radius *R* [[8](#ref01.xhtml_refbib_8), [9](#ref01.xhtml_refbib_9), [10](#ref01.xhtml_refbib_10)]:

$$\begin{array}{l} {\alpha = 4\pi n_{1}^{2}R^{3}\frac{n_{1}^{2} - n_{2}^{2}}{2n_{1}^{2} + n_{2}^{2}}} \end{array}$$(2.1)

![Two circular geometries. In diagram A, labeled sphere, a single circle with radius R is shown in a medium with index n 1\. The interior is filled and labeled n 2\. In diagram B, labeled core shell, two concentric circles form a core with radius R 2 and a shell extending to radius R 3\. The core is labeled n 3, the shell n 2, and the surrounding medium n 1\. Arrows point from the center to R, R 2, and R 3.](images/fig2_1.jpg)

Figure 2.1 (a) Sphere and (b) core-shell structure. [⏎](#chapter2.xhtml_b2fig2_1)

In the case of metallic spheres, *n*[2] is complex and wavelength-dependent. At a wavelength where 2*n*[1]² + *n*[2]² is minimum, the polarizability *α* is maximum. This phenomenon is called localized surface plasmon resonance. If only the real part is considered, it is at a wavelength where *n*[2]² = −2*n*[1]². On the other hand, note that the resonance wavelength is determined solely by the sphere's refractive index *n*[2] and is independent of the sphere's radius. The scattering Page 37cross-section *C*[sca], extinction cross-section *C*[ext] and absorption cross-section *C*[abs] are given by

$$\begin{array}{ll} C_{sca} & {= \frac{k^{4}}{6\pi}|\alpha|^{2}} \\ C_{abs} & {= k\ {Im}(\alpha)} \\ C_{ext} & {= C_{sca} + C_{abs}.} \end{array}$$(2.2)

Here, *k* is the wavenumber of light in the surrounding medium. The scattering efficiency *Q*[sca], extinction efficiency *Q*[ext] and absorption efficiency *Q*[abs] are obtained by normalizing the cross-section by the cross-sectional area.

### 2.1.2 Calculation of optical response of sphere with retardation

If the sphere is large, calculations incorporating retardation is necessary. We define the relative refractive index *m*, as *m* = *n*[2]/*n*[1]. Let *λ* and *k*[0] be the wavelength and wavenumber of light in vacuum, respectively, and *ω* be the angular frequency. The incident light electric field vector **E**[*i*] is expanded into a spherical wave using the vector spherical harmonic functions

$$\begin{array}{l} {\mathbf{E}_{i} = \sum\limits_{n = 1}^{\infty}E_{n}(\mathbf{M}_{o1n}^{(1)} - i\mathbf{N}_{e1n}^{(1)}).} \end{array}$$(2.3)

Here, $E_{n} = i^{n}\frac{2n + 1}{n(n + 1)}E_{0}$. Also, the magnetic field **H**[*i*] is

$$\begin{array}{l} {\mathbf{H}_{i} = - \frac{k_{0}}{\omega\mu_{0}}\sum\limits_{n = 1}^{\infty}E_{n}(\mathbf{M}_{e1n}^{(1)} + i\mathbf{N}_{o1n}^{(1)}).} \end{array}$$(2.4)

Page 38The electric field **E**[2] and magnetic field **H**[2] inside the sphere are obtained by using the coefficients *c[n]* and *d[n]* as

$$\begin{array}{ll} \ & {\mathbf{E}_{2} = \sum\limits_{n = 1}^{\infty}E_{n}(c_{n}\mathbf{M}_{o1n}^{(1)} - id_{n}\mathbf{N}_{e1n}^{(1)})} \\ \ & {\mathbf{H}_{2} = - \frac{mk_{0}}{\omega\mu_{0}}\sum\limits_{n = 1}^{\infty}E_{n}(d_{n}\mathbf{M}_{e1n}^{(1)} + ic_{n}\mathbf{N}_{o1n}^{(1)}).} \end{array}$$(2.5)

Furthermore, the scattering fields **E**[*s*] and **H**[*s*] are expressed with coefficients *a[n]* and *b[n]* as follows:

$$\begin{array}{ll} \ & {\mathbf{E}_{s} = \sum\limits_{n = 1}^{\infty}E_{n}(ia_{n}\mathbf{N}_{e1n}^{(3)} - ib_{n}\mathbf{M}_{o1n}^{(3)})} \\ \ & {\mathbf{H}_{s} = \frac{k_{0}}{\omega\mu_{0}}\sum\limits_{n = 1}^{\infty}E_{n}(ib_{n}\mathbf{N}_{o1n}^{(3)} + ia_{n}\mathbf{M}_{e1n}^{(3)})} \end{array}$$(2.6)

The coefficients *a[n]*, *b[n]*, *c[n]*, and *d[n]* are from the boundary conditions at the sphere surface. They are written as follows:

$$\begin{array}{ll} \ & {a_{n} = \frac{m\psi_{n}(mx)\psi_{n}^{\prime}(x) - \psi_{n}(x)\psi_{n}^{\prime}(mx)}{m\psi_{n}(mx)\xi_{n}^{\prime}(x) - \xi_{n}(x)\psi_{n}^{\prime}(mx)}} \\ \ & {b_{n} = \frac{\psi_{n}(mx)\psi_{n}^{\prime}(x) - m\psi_{n}(x)\psi_{n}^{\prime}(mx)}{\psi_{n}(mx)\xi_{n}^{\prime}(x) - m\xi_{n}(x)\psi_{n}^{\prime}(mx)}} \\ \ & {c_{n} = \frac{m\psi_{n}(x)\xi_{n}^{\prime}(x) - m\xi_{n}(x)\psi_{n}^{\prime}(x)}{\psi_{n}(mx)\xi_{n}^{\prime}(x) - m\xi_{n}(x)\psi_{n}^{\prime}(mx)}} \\ \ & {d_{n} = \frac{m\psi_{n}(x)\xi_{n}^{\prime}(x) - m\xi_{n}(x)\psi_{n}^{\prime}(x)}{m\psi_{n}(mx)\xi_{n}^{\prime}(x) - \xi_{n}(x)\psi_{n}^{\prime}(mx)}} \end{array}$$(2.7)

The ^′ denotes the derivative due to the variables in parentheses. *x* is called the size parameter and *x* = *k*[0]*R*. *ψ*[*n*](*ρ*) and *ξ*[*n*](*ρ*) are the Ruccati-Bessel functions. The spherical Bessel function *j*[*n*](*ρ*) and the spherical Hankel function *h*[*n*](*ρ*) are used to obtain them.

$$\begin{array}{ll} {\psi_{n}(\rho)} & {= \rho j_{n}(\rho)} \\ {\xi_{n}(\rho)} & {= \rho h_{n}(\rho)} \end{array}$$(2.8)

Since we set the time dependence to *e*^(−*i**ω**t*), the spherical Hankel function of the first kind is used. The scattering cross-section *C*[sca] and extinction cross section *C*[ext] are expressed as

$$\begin{array}{ll} C_{sca} & {= \frac{2\pi}{k_{0}^{2}}\sum\limits_{n = 1}^{\infty}(2n + 1)(|a_{n}|^{2} + |b_{n}|^{2})} \\ C_{ext} & {= \frac{2\pi}{k_{0}^{2}}\sum\limits_{n = 1}^{\infty}(2n + 1){Re}(a_{n} + b_{n}).} \end{array}$$(2.9)

Page 39

### 2.1.3 Core-shell structure (long-wavelength approximation)

Consider a core-shell structure with a core of refractive index *n*[3] and a shell of refractive index *n*[2] covering it in an ambient medium of refractive index *n*[1], as in [Figure 2.1(b)](#chapter2.xhtml_fig2_1). First, we consider the case where the core-shell is sufficiently small compared to the wavelength to apply the long-wavelength approximation.

The spherical coordinate system (*ρ,θ,ϕ*) is used in the calculation. To simplify the calculation, *ρ* is normalized by the core radius *R*[3]. Then *r* = 1 corresponds to the core's surface, and the shell's surface is *r* = *R*[2]/*R*[3] = *s*. The potential at the medium *i* that arises when a unit electric field is applied in the *z*-direction is *ψ[i]*, using the Legendre function *P*[*j*](*t*).

$$\begin{array}{ll} \psi_{1} & {= rt + \sum\limits_{j = 1}^{\infty}B_{1j}r^{- (j + 1)}P_{j}(t)} \\ \psi_{2} & {= \sum\limits_{j = 1}^{\infty}\left( A_{2j}r^{j}P_{j}(t) + B_{2j}r^{- (j + 1)}P_{j}(t) \right)} \\ \psi_{3} & {= \sum\limits_{j = 1}^{\infty}A_{3j}r^{j}P_{j}(t)} \end{array}$$(2.10)

where *t* = cos *θ*. Also, *A*[*i**j*] and *B*[*i**j*] are the coefficients of order *j* in medium *i*. The boundary conditions at the interface *r* = 1 between the core and shell and at the interface *r* = *s* between the shell and the surrounding medium lead to the following four equations[¹](#chapter2.xhtml_fn2_1):

$$\begin{array}{ll} \ & {A_{31} - A_{21} - B_{21} = 0} \\ \ & {\epsilon_{3}A_{31} - \epsilon_{2}A_{21} + 2\epsilon_{2}B_{21} = 0} \\ \ & {s^{3}A_{21} + B_{21} - B_{11} - s^{3} = 0} \\ \ & {\epsilon_{2}s^{3}A_{21} - 2\epsilon_{2}B_{21} + 2\epsilon_{1}B_{11} = \epsilon_{1}s^{3},} \end{array}$$(2.11)

where the dielectric constant *ϵ[i]* in medium *i* is *ϵ*[*i*] = *n*[*i*]². The following results from solving this system of equations [[11](#ref01.xhtml_refbib_11)].

$$\begin{array}{ll} A_{21} & {= \frac{s^{3}}{\Delta}(3\epsilon_{1}(2\epsilon_{2} + \epsilon_{3}))} \\ B_{21} & {= \frac{s^{3}}{\Delta}(3\epsilon_{1}(\epsilon_{2} - \epsilon_{3}))} \\ A_{31} & {= \frac{s^{3}}{\Delta}(9\epsilon_{1}\epsilon_{2})} \\ B_{11} & {= \frac{s^{3}}{\Delta}(\epsilon_{2}(\epsilon_{1}(1 + 2s^{3}) - \epsilon_{3}(2 + s^{3})) + (2\epsilon_{2}^{2} - \epsilon_{1}\epsilon_{3})(1 - s^{3})).} \end{array}$$(2.12)

Page 40Here,

$$\begin{array}{l} {\Delta = \epsilon_{2}(2\epsilon_{1}(1 + 2s^{3}) + \epsilon_{3}(2 + s^{3})) - 2(\epsilon_{2}^{2} + \epsilon_{1}\epsilon_{3})(1 - s^{3})} \end{array}$$(2.13)

The polarizability *α* is obtained by the following equation:

$$\begin{array}{l} {\alpha = - 4\pi\epsilon_{1}R_{2}^{3}B_{11}} \end{array}$$(2.14)

The scattering cross-section *C*[sca], absorption cross-section *C*[abs], and extinction cross-section *C*[ext] can be obtained using Eq. (2.2).

### 2.1.4 Core-shell structure (considering retardation)

Next, in the case of large core-shell spheres, retardation must be considered [[8](#ref01.xhtml_refbib_8)]. The treatment is similar to the Mie scattering case described in [Section 2.1.2](#chapter2.xhtml_sec2_1_2). Consider a core-shell structure with a core of radius *R*[3] and refractive index *n*[3] and a shell of radius *R*[2] and refractive index *n*[2] covering it in an ambient medium of refractive index *n*[1], as in [Figure 2.1(b)](#chapter2.xhtml_fig2_1). The relative refractive indices are *m*[3] = *n*[3]/*n*[1] and *m*[2] = *n*[2]/*n*[1] for the core and shell, respectively, and two size parameters are defined as *x* = *k*[0]*R*[3] and *y* = *k*[0]*R*[2].

Let **E**[3] and **H**[3] denote the electric and magnetic fields inside the sphere, **E**[2] and **H**[2] the electric and magnetic fields in the shell, **E**[*i*] and **H**[*i*] the incident field electric and magnetic fields, and **E**[*s*] and **H**[*s*] the scattering field electric and magnetic fields. The incident and scattered fields are

$$\begin{array}{ll} \mathbf{E}_{i} & {= \sum\limits_{n = 1}^{\infty}E_{n}(\mathbf{M}_{o1n}^{(1)} - i\mathbf{N}_{e1n}^{(1)})} \\ \mathbf{H}_{i} & {= - \frac{k_{0}}{\omega\mu_{0}}\sum\limits_{n = 1}^{\infty}E_{n}(\mathbf{M}_{e1n}^{(1)} + i\mathbf{N}_{o1n}^{(1)})} \\ \mathbf{E}_{s} & {= \sum\limits_{n = 1}^{\infty}E_{n}(ia_{n}\mathbf{N}_{e1n}^{(3)} - ib_{n}\mathbf{M}_{o1n}^{(3)})} \\ \mathbf{H}_{s} & {= \frac{k_{0}}{\omega\mu_{0}}\sum\limits_{n = 1}^{\infty}E_{n}(ib_{n}\mathbf{N}_{o1n}^{(3)} + ia_{n}\mathbf{M}_{e1n}^{(3)}).} \end{array}$$(2.15)

The electric and magnetic fields in the core (Medium 3) are described as follows:

$$\begin{array}{ll} \mathbf{E}_{3} & {= \sum\limits_{n = 1}^{\infty}E_{n}(c_{n}\mathbf{M}_{o1n}^{(1)} - id_{n}\mathbf{N}_{e1n}^{(1)})} \\ \mathbf{H}_{3} & {= - \frac{m_{3}k_{0}}{\omega\mu_{0}}\sum\limits_{n = 1}^{\infty}E_{n}(d_{n}\mathbf{M}_{e1n}^{(1)} + ic_{n}\mathbf{N}_{o1n}^{(1)})} \end{array}$$(2.16)

Page 41On the other hand, in the shell, since it is the sum of the waves travelling to the inside of the sphere and the waves travelling to the outside, it is written as

$$\begin{array}{ll} \mathbf{E}_{2} & {= \sum\limits_{n = 1}^{\infty}E_{n}(f_{n}\mathbf{M}_{o1n}^{(1)} - ig_{n}\mathbf{N}_{e1n}^{(1)} + v_{n}\mathbf{M}_{o1n}^{(3)} - iw_{n}\mathbf{N}_{e1n}^{(3)})} \\ \mathbf{H}_{2} & {= - \frac{m_{2}k_{0}}{\omega\mu_{0}}\sum\limits_{n = 1}^{\infty}E_{n}(g_{n}\mathbf{M}_{e1n}^{(1)} + if_{n}\mathbf{N}_{o1n}^{(1)} + w_{n}\mathbf{M}_{e1n}^{(3)} + iv_{n}\mathbf{N}_{o1n}^{(3)}).} \end{array}$$(2.17)

Solving these with the boundary conditions at *ρ* = *R*[2] and *ρ* = *R*[3] yields

$$\begin{array}{ll} a_{n} & {= \frac{\psi_{n}(y)(\psi_{n}^{\prime}(m_{2}y) - A_{n}\chi_{n}^{\prime}(m_{2}y)) - m_{2}\psi_{n}^{\prime}(y)(\psi_{n}(m_{2}y) - A_{n}\chi_{n}(m_{2}y))}{\xi_{n}(y)(\psi_{n}^{\prime}(m_{2}y) - A_{n}\chi_{n}^{\prime}(m_{2}y)) - m_{2}\xi_{n}^{\prime}(y)(\psi_{n}(m_{2}y) - A_{n}\chi_{n}(m_{2}y))}} \\ b_{n} & {= \frac{m_{2}\psi_{n}(y)(\psi_{n}^{\prime}(m_{2}y) - B_{n}\chi_{n}^{\prime}(m_{2}y) - \psi_{n}^{\prime}(y)(\psi_{n}(m_{2}y) - B_{n}\chi_{n}(m_{2}y))}{m_{2}\xi_{n}(y)(\psi_{n}^{\prime}(m_{2}y) - B_{n}\chi_{n}^{\prime}(m_{2}y) - \xi_{n}^{\prime}(y)(\psi_{n}(m_{2}y) - B_{n}\chi_{n}(m_{2}y))}} \end{array}$$(2.18)

where *A[n]* and *B[n]* are

$$\begin{array}{ll} A_{n} & {= \frac{m_{2}\psi_{n}(m_{2}x)\psi_{n}^{\prime}(m_{3}x) - m_{1}\psi_{n}^{\prime}(m_{2}x)\psi(m_{3}x)}{m_{2}\chi_{n}(m_{2}x)\psi^{\prime}(m_{3}x) - m_{1}\chi_{n}^{\prime}(m_{2}x)\psi(m_{3}x)}} \\ B_{n} & {= \frac{m_{2}\psi_{n}(m_{2}x)\psi_{n}^{\prime}(m_{2}x) - m_{1}\psi_{n}(m_{2}x)\psi^{\prime}(m_{3}x)}{m_{2}\chi_{n}^{\prime}(m_{2}x)\psi(m_{3}x) - m_{1}\psi_{n}^{\prime}(m_{3}x)\chi(m_{2}x)}.} \end{array}$$(2.19)

Here, the Riccati Bessel function *χ*(*ρ*) is *χ*(*ρ*) = −*ρ**y*[*n*](*ρ*) using the spherical Bessel function of the second kind *y*[*n*](*ρ*).

## 2.2 Programing

### 2.2.1 Long-wavelength approximation

Here, we calculate the scattering spectra of scattering, absorption, and extinction spectra. The cross-sections of scattering (*C*[sca]), absorption (*C*[abs]), and extinction (*C*[ext]) of a metal sphere that are small compared to the wavelength are calculated. Data on the refractive indices of the metals (gold and silver) at various wavelengths are needed. Refractive indices of metals are wavelength-dependent, which is discretely given in papers as [[12](#ref01.xhtml_refbib_12)]. Therefore, interpolation is used to obtain continuous spectra. The simplest linear interpolation, interpolate.interp1d, is used, although various other types of interpolation, such as spline interpolation, are available. These are made into a module, RI.py, and placed in the same directory (folder). By importing this module ([Program 2.1](#chapter2.xhtml_pro2_1)), one can use the refractive index and dielectric constant in the program.Page 42

First, the calculations are performed for silver nanospheres. In [Program 2.2](#chapter2.xhtml_pro2_2), after loading the refractive index and dielectric constant of silver from RI.py in Line 6, the program finds the polarizability of the nanosphere. [Figure 2.2(a)](#chapter2.xhtml_fig2_2) is the refractive index spectrum of silver, and [Figure 2.2(b)](#chapter2.xhtml_fig2_2) is the dielectric-constant spectrum of silver. Silver has a small imaginary part of the dielectric constant, indicating a small loss in the visible light region. [Figure 2.2(c)](#chapter2.xhtml_fig2_2) shows the spectra of the scattering (*C*[sca]) and absorption (*C*[abs]) cross- sections of silver nanospheres (*R* = 25 nm). [Figure 2.2(d)](#chapter2.xhtml_fig2_2) shows the spectra of the scattering efficiency (*Q*[sca]) and absorption efficiency (*Q*[abs]) of the nanosphere. The imaginary part of the polarizability peaks at a wavelength of 360 nm, where the real part of the silver dielectric constant becomes −2. This peak stems from the localized surface plasmon resonance of silver nanospheres. Using a similar program, the wavelength dependence of the optical constant Page 44versus the change in polarizability for gold nanospheres is plotted in [Figure 2.3](#chapter2.xhtml_fig2_3). Localized surface plasmon resonance occurs at approximately 510 nm. Compared to silver, the imaginary part of the dielectric constant is larger, so the width of the polarizability peak is broader, and its absolute value is smaller.

![Four plots are depicted as labeled graphs A to D. In graph A, refractive index is shown with real and imaginary parts increasing from 300 to 700 nanometers. In graph B, dielectric constant is shown with the real part decreasing below zero and the imaginary part remaining near zero. In graph C, cross section is plotted with C a b s peaking higher than C s c a. In graph D, efficiency is shown with Q a b s and Q s c a peaking sharply near 350 nanometers.](images/fig2_2.jpg)

Figure 2.2 (a) Refractive index of silver, (b) dielectric constant of silver, (c) scattering cross section (*C*[sca]) and absorption cross section (*C*[abs]) of silver spheres (*R* = 25 nm), and its (d) scattering efficiency (*Q*[sca]) and absorption efficiency (*Q*[abs]) spectra. [⏎](#chapter2.xhtml_b2fig2_2)

![Four wavelength-dependent plots are depicted as graphs labeled A through D.](images/fig2_3.jpg) <details id="kfig2_3"><summary>Long Description for Figure 2.3</summary> 

In A, refractive index shows the real part decreasing and the imaginary part increasing from 300 to 700 nanometers. In B, dielectric constant shows the real part decreasing and the imaginary part slightly declining. In C, C a b s and C s c a are plotted, with C a b s showing two peaks near 400 and 530 nanometers. In D, Q a b s and Q s c a are shown, with Q a b s peaking near 530 and Q s c a remaining low.</details> 

Figure 2.3 (a) Refractive index spectrum of gold, (b) dielectric-constant spectrum of gold, (c) scattering cross section (*C*[sca]) and absorption cross section (*C*[abs]) of gold nanospheres (*R* = 25 nm), and its (d) scattering efficiency (*Q*[sca]) and absorption efficiency (*Q*[abs]) spectra. [⏎](#chapter2.xhtml_b2fig2_3)

### 2.2.2 Calculation of sphere with retardation

In Line 5 of [Program 2.3](#chapter2.xhtml_pro2_3), we read the data of the refractive indices of metals from RI.py. In Line 8, we use Bessel and Hankel functions, so we read them in and prepare their derivatives. In Lines 10 and 12, we define Riccati's Bessel functions (*ψ* and *ξ*) and their derivatives. We need to take the sum when finding *C*[sca] and *C*[abs]. We take the sum for n starting at Line 39\. Note that *n* starts at zero.Page 45

The calculated scattering (*C*[sca]), absorption (*C*[abs]), and extinction (*C*[*e**x**t*]) cross-sections for gold nanospheres with radii of 10, 25, 50, and 100 nm are shown in [Figure 2.4](#chapter2.xhtml_fig2_4). For small sphere radii, the scattering is negligible, and the absorption and extinction cross-sections are almost equal. The peak wavelength originating from the localized surface plasmon is also close to the result under the long wavelength approximation. As the radius increases, the peak wavelength shifts to the long wavelength side and the peak width becomes broader. This is because the multipole effect becomes non-negligible. The scattering cross-section then becomes larger, especially on the long wavelength side. On the other hand, the spectral shape of the absorption cross-section remains unchanged with changing size.

![Four efficiency plots, A through D for radii R equals 10, 25, 50, and 100 nanometers.](images/fig2_4.jpg) <details id="kfig2_4"><summary>Long Description for Figure 2.4</summary> 

In graph A, Q a b s peaks near 500 and Q s c a remains low. In graph B, Q a b s peaks higher near 510 and Q s c a rises slightly. In graph C, both Q a b s and Q s c a peak near 550, with Q a b s higher. In graph D, Q s c a dominates with a broad peak above 4 near 650, while Q a b s decreases gradually. All plots share the same wavelength axis from 400 to 800 nanometers.</details> 

Figure 2.4 Calculated scattering (*Q*[sca]) and absorption (*Q*[abs]) efficiencies for gold nanospheres of various sizes (a)*R* = 10 nm, (b)*R* = 25 nm, (c)*R* = 50 nm, and (d)*R* = 100 nm. [⏎](#chapter2.xhtml_b2fig2_4)

### 2.2.3 Core-shell structure

[Program 2.4](#chapter2.xhtml_pro2_4) shows the calculation program of scattering efficiency (*Q*[sca]) and absorption efficiency spectrum (*Q*[abs]) of the core-shell structure under the Page 48assumption that retardation is absent. A sphere with a refractive index of 1.5 (radius 25 nm) is considered as a core, and a thin gold film is used as the shell. First, the data of the refractive index of the metal is loaded, and the calculation is performed using Eqs. (2.12)–(2.14).

The results of the calculations performed using [Program 2.4](#chapter2.xhtml_pro2_4) are shown in [Figure 2.5](#chapter2.xhtml_fig2_5). The shell thickness is described by *s* = *R*[2]/*R*[3] with the structure shown in [Figure 2.1(b)](#chapter2.xhtml_fig2_1). While the spectral peak of the gold nanosphere, which is sufficiently small compared to the wavelength, is around 510 nm, it can be seen that for the same size nanosphere, a large extinction (mainly absorption) efficiency can be obtained over a wide range up to the near-infrared region by choosing the thickness of the gold shell. In addition, as can be seen when compared with the gold sphere of the same size shown in [Figure 2.4(b)](#chapter2.xhtml_fig2_4), the extinction, absorption, and scattering efficiencies are all about ten times greater.

![Four efficiency plots A through D for s values of 1.1, 1.2, 1.3, and 1.5\. In graph A, Q a b s peaks above 15 near 780 and Q s c a peaks lower near 850\. In graph B, both peaks shift left, with Q a b s near 660\. In graph C, peaks shift further to around 600\. In graph D, Q a b s peaks near 530 and Q s c a follows below it. All plots span 400 to 1000 nanometers in waveleng.](images/fig2_5.jpg)

Figure 2.5 Scattering efficiency (*Q*[sca]), absorption efficiency (*Q*[abs]), and extinction efficiency (*Q*[ext]) of the core-shell structure under the long wavelength approximation. A dielectric core (radius 25 nm) with *n*=1.5 is coated with a gold shell. The thickness of the gold film is described by the ratio *s* to the radius of the dielectric core. (a) *s* = 1.1, (b) *s* = 1.2, (c) *s* = 1.3, and (d) *s* = 1.5. [⏎](#chapter2.xhtml_b2fig2_5)

Next, [Program 2.5](#chapter2.xhtml_pro2_5) shows the calculation considering the retardation of the core-shell structure. It can be applied to spheres of large size. At the beginning, we define Riccati's Bessel functions (*ψ*[*n*](*ρ*), *ξ*[*n*](*ρ*), *χ*[*n*](*ρ*)). Since there are two interfaces, we define two size parameters *x* and *y*. The scattering coefficients are then obtained using Eqs. (2.17) and (2.18). The calculation results are shown in [Figure 2.6](#chapter2.xhtml_fig2_6). The results under the long-wavelength approximation Page 50shown in [Figure 2.5(a)](#chapter2.xhtml_fig2_5), where the radius of the inner shell is 25 nm and *s* = 1.1, can be compared with those of [Figure 2.6(b)](#chapter2.xhtml_fig2_6), where the retardation is considered. The positions of the peaks are almost the same, but the intensities are different. This is due to the retardation effect at a radius of 25 nm. As the sphere is smaller, the two become closer. Compared the spectrum of [Figure 2.5(a)](#chapter2.xhtml_fig2_5) to the calculation results for gold nanospheres with the retardation effect shown in [Figure 2.4](#chapter2.xhtml_fig2_4), each cross-section of the core-shell structure is more than one order of magnitude larger, and the peak is shifted to the long-wavelength side. The widths of the peaks are also narrower.Page 51

![Four efficiency plots are depicted as graphs labeled A through D for R 3 values of 10, 25, 50, and 100 nanometers.](images/fig2_6.jpg) <details id="kfig2_6"><summary>Long Description for Figure 2.6</summary> 

In graph A, Q a b s peaks near 770 and Q s c a rises after it. In graph B, Q a b s increases sharply and Q s c a peaks near 880\. In graph C, both curves rise, with Q a b s slightly higher than Q s c a. In graph D, Q s c a dominates with a wide peak above 6, while Q a b s remains lower. Wavelength ranges from 400 to 1000 nanometers.</details> 

Figure 2.6 Scattering efficiency (*Q*[sca]), absorption efficiency (*Q*[abs]) and extinction efficiency (*Q*[ext]) of the core-shell structure considering retardation at various radii of the core, *R*[3]. The refractive index of the core is 1.5, and the core is coated with an Au film. The thickness ratio is *s* = 1.1. (a) *R*[3] = 10 nm, (b) *R*[3] = 25 nm, (c) *R*[3] = 50 nm, and (d) *R*[3] = 100 nm. [⏎](#chapter2.xhtml_b2fig2_6)

Page 54

# 3Electromagnetic Analysis of Cylinders

DOI: [10.1201/9781003357674-3](https://doi.org/10.1201/9781003357674-3)

Similarly to spheres, analytical solutions can be obtained for cylinder structures with infinitely long lengths. In this case, the long wavelength approximation can be applied if the diameter of the cylinder is sufficiently small compared to the wavelength. Then, rigorous calculations of the scattering, absorption, and extinction by cylinders are also given in this chapter.

## 3.1 Introduction

As shown in Eq. (2.1), the polarizability *α* could be described in the case of a sphere, but it cannot be expressed in this form for a cylinder. Instead, we describe the magnitude *E* of the electric field of scattered light at a position *r* away from the central axis of the cylinder. The optical geometry is shown in [Figure 3.1](#chapter3.xhtml_fig3_1). The magnitude *E* of the electric field of scattered light is described by using the incident light electric field *E*[0] with polarization perpendicular to the axis (TE polarization), the refractive index *n*[1] of the cylinder (radius *R*) and *n*[2] of the surrounding medium as follows:

$$\begin{array}{l} {E = 4\pi n_{2}^{2}\left( \frac{R}{r} \right)^{2}\frac{n_{1}^{2} - n_{2}^{2}}{n_{1}^{2} + n_{2}^{2}}E_{0}.} \end{array}$$(3.1)

![A cylindrical structure with radius R and refractive indices n 1 for the inner core and n 2 for the outer region. A right-handed coordinate system is shown with z pointing upward, x rightward, and y inward with a cross circle. On the left, two arrows indicate polarization directions: T E polarization is horizontal and downward, and T M polarization is vertical. The cylinder is vertically aligned with radius labeled from center to edge.](images/fig3_1.jpg)

Figure 3.1 Geometry of a cylinder structure. [⏎](#chapter3.xhtml_b3fig3_1)

In the case of a metallic cylinder, the refractive index *n*[1] has wavelength dependence (wavelength dispersion), and the scattered electric field *E* is maximized at the wavelength where *n*[1]² + *n*[2]² of the molecule is minimum, indicating that resonance may occur[¹](#chapter3.xhtml_fn3_1). In the case of a sphere, the resonance condition is achieved at the wavelength where *n*[1]² + 2*n*[2]² is at a minimum, but the condition is slightly different in the case of a cylinder. To the extent that the electrostatic approximation holds, it is similarly independent of the size of the cylinder. Since the calculations are similar to those for spheres, we present the solution incorporating the retardation effect here.

Page 55

## 3.2 Theory

### 3.2.1 Cylinder

Consider the scattering and absorption by a cylinder structure of radius *R* (refractive index *n*[1]), as shown in [Figure 3.1](#chapter3.xhtml_fig3_1). The refractive index of the ambient medium is *n*[2]. The potentials generated by the application of an optical electric field **E** propagating in the positive direction of the *x*-axis can be expressed using the cylinder coordinate system as follows for *ϕ*[1] outside the cylinder and *ϕ*[2] inside the cylinder, respectively [[8](#ref01.xhtml_refbib_8), [9](#ref01.xhtml_refbib_9)],

$$\begin{array}{ll} \phi_{1} & {= \sum\limits_{n = - \infty}^{\infty}F_{n}(b_{n}J_{n}(kr))} \end{array}$$(3.2)

$$\begin{array}{ll} \phi_{2} & {= \sum\limits_{n = - \infty}^{\infty}F_{n}(J_{n}(kr) - a_{n}H_{n}(kr)),} \end{array}$$(3.3)

where *F*[*n*] = *E**e*^(*i**n**θ* + *i**ω**t*)(−1)^(*n*) and *E* = |**E**|. Also, *k* is the wavenumber in each medium, *k* = *m**k*[0], using the wavenumber *k*[0] in vacuum and the refractive index *m* of the medium.

The continuity conditions at the surface of the cylinder *r* = *R* depend on the polarization. For polarization parallel to the cylinder axis (TM polarization),

$$\begin{array}{ll} {m_{1}\phi_{1}} & {= m_{2}\phi_{2}} \end{array}$$(3.4)

$$\begin{array}{ll} {m_{1}\frac{\partial\phi_{1}}{\partial r}} & {= m_{2}\frac{\partial\phi_{2}}{\partial r},} \end{array}$$(3.5)

Page 56and the continuity conditions for polarization perpendicular to the cylinder axis (TE polarization) are

$$\begin{array}{ll} {m_{1}^{2}\phi_{1}} & {= m_{2}^{2}\phi_{2}} \end{array}$$(3.6)

$$\begin{array}{ll} \frac{\partial\phi_{1}}{\partial r} & {= \frac{\partial\phi_{2}}{\partial r}.} \end{array}$$(3.7)

In the case of TM polarization, we have two equations

$$\begin{array}{ll} {m_{1}J_{n}(m_{1}x)b_{n}} & {= m_{2}J_{n}(m_{2}x) - m_{2}H_{n}(m_{2}x)a_{n}} \end{array}$$(3.8)

$$\begin{array}{ll} {m_{1}^{2}J_{n}^{\prime}(m_{1}x)b_{n}} & {= m_{2}^{2}J_{n}^{\prime}(m_{2}x) - m_{2}^{2}H_{n}^{\prime}(m_{2}x)a_{n}.} \end{array}$$(3.9)

Here, *x* is called the size parameter and *x* = *k*[0]*R*. Then, the coefficient *a[n]* on scattered light is as follows:

$$\begin{array}{l} {a_{n} = \frac{m_{1}J_{n}^{\prime}(m_{1}x)J_{n}(m_{2}x) - m_{2}J_{n}(m_{1}x)J_{n}^{\prime}(m_{2}x)}{m_{1}J_{n}^{\prime}(m_{1}x)H_{n}(m_{2}x) - m_{2}H_{n}^{\prime}(m_{2}x)J_{n}(m_{1}x)}} \end{array}$$(3.10)

In the case of TE polarization, we have two equations

$$\begin{array}{ll} {m_{1}^{2}J_{n}(m_{1}x)b_{n}} & {= m_{2}^{2}J_{n}(m_{2}x) - m_{2}^{2}H_{n}(m_{2}x)a_{n}} \end{array}$$(3.11)

$$\begin{array}{ll} {m_{1}J_{n}^{\prime}(m_{1}x)b_{n}} & {= m_{2}J_{n}^{\prime}(m_{2}x) - m_{2}H_{n}^{\prime}(m_{2}x)a_{n}.} \end{array}$$(3.12)

Then, the coefficient *a[n]* on scattered light is as follows:

$$\begin{array}{l} {a_{n} = \frac{m_{2}J_{n}(m_{2}x)J_{n}^{\prime}(m_{1}x) - m_{1}J_{n}(m_{1}x)J_{n}^{\prime}(m_{2}x)}{m_{2}J_{n}^{\prime}(m_{1}x)H_{n}(m_{2}x) - m_{1}H_{n}^{\prime}(m_{2}x)J_{n}(m_{1}x)}} \end{array}$$(3.13)

The scattering cross-section *Q*[sca], extinction cross-section *Q*[ext], and absorption cross-section *Q*[abs] are calculated using *b[n]* as follows:

$$\begin{array}{ll} Q_{sca} & {= \frac{2}{x}\sum\limits_{n = - \infty}^{\infty}|a_{n}|^{2}} \end{array}$$(3.14)

$$\begin{array}{ll} Q_{ext} & {= \frac{2}{x}\sum\limits_{n = - \infty}^{\infty}{Re}(a_{n})} \end{array}$$(3.15)

$$\begin{array}{ll} Q_{abs} & {= Q_{ext} - Q_{sca}} \end{array}$$(3.16)

### 3.2.2 Core-shell cylinder

Next, we discuss calculating the optical response of a core-shell cylinder structure incorporating retardation. The structure is shown in [Figure 3.2](#chapter3.xhtml_fig3_2). The radius of the core is *R*[1], and that of the shell is *R*[2]. The thickness of the shell is *R*[2] − *R*[1]. The medium is numbered from the inside. The potential *ϕ*[1] − *ϕ*[3] in each medium generated by the application of a photoelectric field **E** propagating in the positive direction of the *x*-axis is written using the coefficient *a*[*n*] − *d*[*n*] as follows [[13](#ref01.xhtml_refbib_13)].Page 57

![A core shell cylindrical structure with three concentric regions. The innermost core has refractive index n 1 and radius R 1\. The surrounding shell has refractive index n 2 and extends to radius R 2\. The outer region has refractive index n 3\. A right-handed coordinate system is shown with z upward, x rightward, and y. On the left, polarization directions are marked with T E polarization slanted downward and T M polarization vertical.](images/fig3_2.jpg)

Figure 3.2 Geometry of a core-shell cylinder structure. [⏎](#chapter3.xhtml_b3fig3_2)

From the boundary conditions, the following four equations can be obtained for TM polarization,

$$\begin{array}{l} {m_{1}J_{n}(m_{1}x_{1})a_{n} = m_{2}J_{n}(m_{2}x_{1})b_{n} - m_{2}H_{n}(m_{2}x_{1})c_{n}} \end{array}$$(3.17)

$$\begin{array}{l} {m_{1}^{2}J_{n}^{\prime}(m_{1}x_{1})a_{n} = m_{2}^{2}J_{n}^{\prime}(m_{2}x_{1})b_{n} - m_{2}^{2}H_{n}^{\prime}(m_{2}x_{1})c_{n}} \end{array}$$(3.18)

$$\begin{array}{l} {m_{2}J_{n}(m_{2}x_{2})b_{n} - m_{2}H_{n}(m_{2}x_{2})c_{n} = m_{3}J_{n}(m_{3}x_{2}) - m_{3}H_{n}(m_{3}x_{2})d_{n}} \end{array}$$(3.19)

$$\begin{array}{l} {m_{2}^{2}J_{n}^{\prime}(m_{2}x_{2})b_{n} - m_{2}^{2}H_{n}^{\prime}(m_{2}x_{2})c_{n} = m_{3}^{2}J_{n}^{\prime}(m_{3}x_{2}) - m_{3}^{2}H_{n}^{\prime}(m_{3}x_{2})d_{n},} \end{array}$$(3.20)

where *x*[1] = *k*[0]*R*[1] and *x*[2] = *k*[0]*R*[2].

In the case of TE polarization, the following is also given:

$$\begin{array}{l} {m_{1}^{2}J_{n}(m_{1}x_{1})a_{n} = m_{2}^{2}J_{n}(m_{2}x_{1})b_{n} - m_{2}^{2}H_{n}(m_{2}x_{1})c_{n}} \end{array}$$(3.21)

$$\begin{array}{l} {m_{1}J_{n}^{\prime}(m_{1}x_{1})a_{n} = m_{2}J_{n}^{\prime}(m_{2}x_{1})b_{n} - m_{2}H_{n}^{\prime}(m_{2}x_{1})c_{n}} \end{array}$$(3.22)

$$\begin{array}{l} {m_{2}^{2}J_{n}(m_{2}x_{2})b_{n} - m_{2}^{2}H_{n}(m_{2}x_{2})c_{n} = m_{3}^{2}J_{n}(m_{3}x_{2}) - m_{3}^{2}H_{n}(m_{3}x_{2})d_{n}} \end{array}$$(3.23)

$$\begin{array}{l} {m_{2}J_{n}^{\prime}(m_{2}x_{2})b_{n} - m_{2}H_{n}^{\prime}(m_{2}x_{2})c_{n} = m_{3}J_{n}^{\prime}(m_{3}x_{2}) - m_{3}H_{n}^{\prime}(m_{3}x_{2})d_{n}.} \end{array}$$(3.24)

Use matrices to solve these equations; Python has commands for solving simultaneous equations so that you can use these commands. The scattering cross-section *Q*[sca], extinction cross-section *Q*[ext], and absorption cross-section *Q*[abs] are calculated using *d[n]* as follows:

$$\begin{array}{ll} Q_{sca} & {= \frac{2}{x_{2}}\sum\limits_{n = - \infty}^{\infty}|d_{n}|^{2}} \end{array}$$(3.25)

$$\begin{array}{ll} Q_{ext} & {= \frac{2}{x_{2}}\sum\limits_{n = - \infty}^{\infty}{Re}(d_{n})} \end{array}$$(3.26)

$$\begin{array}{ll} Q_{abs} & {= Q_{ext} - Q_{sca}} \end{array}$$(3.27)

Page 58

## 3.3 Programing

### 3.3.1 Cylinder

Here, silver cylinders are considered to confirm that the rigorous calculation, including retardation, give the resonance wavelength of around 330 nm, as predicted under the long-wavelength approximation.

In Lines 11 and 14, we describe the functions that give the scattering coefficients *a[n]* and *b[n]* for TE and TM polarization, respectively. *F[n]* in Line 17 is not used in this calculation but is necessary for calculating the angular dependence of the scattered light intensity.

![Two scattering efficiency plots for R equals 10 and 25 nanometers. In graph A, Q T E s c a peaks near 320 nanometers and then drops, while Q T M s c a increases gradually. In graph B, Q T E s c a again peaks near 330 then declines, and Q T M s c a rises steadily from 300 to 800 nanometers. Both graphs have wavelength on the horizontal axis and scattering efficiency on the vertical axis.](images/fig3_3.jpg)

Figure 3.3 Calculated scattering efficiency of cylinder *Q*[sca] (a) *R* = 10 nm and (b) *R* = 50 nm. [⏎](#chapter3.xhtml_b3fig3_3)

The calculation results of this program are shown in [Figure 3.3](#chapter3.xhtml_fig3_3). Here, the radius of the silver cylinder is set to 10 nm. As shown in [Figure 2.2(b)](#chapter2.xhtml_fig2_2), the real part of the dielectric constant of silver has a value of −1 around 335 nm. The value of the real part of the silver dielectric constant decreases monotonically with wavelength thereafter. On the other hand, the imaginary part has an almost constant value of 0 − 0.1, indicating little loss. The scattering efficiencies for TE and TM polarization are plotted in [Figures 3.3(a)](#chapter3.xhtml_fig3_3) and [3.3(b)](#chapter3.xhtml_fig3_3), respectively, showing that the TE polarization has a peak at 335 nm due to the localized plasmon resonance as expected, while the TM polarization only monotonically increases and shows no resonance. When the radius of the silver cylinder is 50 nm, the peak shifts to around 350 nm and the peak width becomes broader. This is due to the retardation effect, which is non-negligible as the radius of the cylinder increases.Page 59

Page 60

### 3.3.2 Core-shell cylinder

Next, the calculation program for the core-shell cylinder structure is described: the scattering coefficient *a[n]* was given in the program for the cylinder in [Section 3.3.1](#chapter3.xhtml_sec3_3_1). In the case of the core-shell cylinder structure, the scattering coefficient *d[n]* is as follows. First, in the case of TM polarization, the scattering coefficient *d*[*n*] = *p*[*n*]/*q*[*n*] is

$$\begin{array}{ll} p_{n} & {= m_{1}m_{2}^{3}m_{3}^{2}J_{n}^{\prime}(m_{2}x_{1})J_{n}^{\prime}(m_{3}x_{2})H_{n}(m_{2}x_{2})J_{n}(m_{1}x_{1})} \\ \ & {\quad - m_{1}^{2}m_{2}^{2}m_{3}^{2}J_{n}^{\prime}(m_{1}x_{1})J_{n}^{\prime}(m_{3}x_{2})H_{n}(m_{2}x_{2})J_{n}(m_{2}x_{1})} \\ \ & {\quad + m_{1}^{2}m_{2}^{2}m_{3}^{2}J_{n}^{\prime}(m_{1}x_{1})J_{n}^{\prime}(m_{3}x_{2})H_{n}(m_{2}x_{1})J_{n}(m_{2}x_{2})} \\ \ & {\quad - m_{1}m_{2}^{3}m_{3}^{2}J_{n}^{\prime}(m_{2}x_{1})J_{n}^{\prime}(m_{3}x_{2})J_{n}(m_{1}x_{1})J_{n}(m_{2}x_{2})} \\ \ & {\quad - m_{1}^{2}m_{2}^{3}m_{3}J_{n}^{\prime}(m_{1}x_{1})J_{n}^{\prime}(m_{2}x_{2})H_{n}(m_{2}x_{1})J_{n}(m_{3}x_{2})} \\ \ & {\quad - m_{1}m_{2}^{4}m_{3}J_{n}^{\prime}(m_{2}x_{2})J_{n}^{\prime}(m_{2}x_{1})J_{n}(m_{1}x_{1})J_{n}(m_{3}x_{2})} \\ \ & {\quad + m_{1}m_{2}^{4}m_{3}J_{n}^{\prime}(m_{2}x_{1})J_{n}^{\prime},m_{2}x_{2})J_{n}(m_{1}x_{1})J_{n}(m_{3}x_{2})} \\ \ & {\quad + m_{1}^{2}m_{2}^{3}m_{3}J_{n}^{\prime},m_{2}x_{2})J_{n}^{\prime}(m_{1}x_{1})J_{n}(m_{2}x_{1})J_{n}(m_{3}x_{2})} \\ q_{n} & {= - m_{1}^{2}m_{2}^{3}m_{3}J_{n}^{\prime}(m_{1}x_{1})J_{n}^{\prime}(m_{2}x_{2})H_{n}(m_{2}x_{1})H_{n}(m_{3}x_{2})} \\ \ & {\quad + m_{1}m_{2}^{3}m_{3}^{2}J_{n}^{\prime}(m_{3}x_{2})J_{n}^{\prime}(m_{2}x_{1})H_{n}(m_{2}x_{2})J_{n}(m_{1}x_{1})} \\ \ & {\quad - m_{1}m_{2}^{4}m_{3}J_{n}^{\prime}(m_{2}x_{2})J_{n}^{\prime}(m_{2}x_{1})H_{n}(m_{3}x_{2}J_{n}(m_{1}x_{1})} \\ \ & {\quad + m_{1}m_{2}^{4}m_{3}J_{n}^{\prime}(m_{2}x_{1})J_{n}^{\prime}(m_{2}x_{2})H_{n}(m_{3}x_{2})J_{n}(m_{1}x_{1})} \\ \ & {\quad - m_{1}^{2}m_{2}^{2}m_{3}^{2}J_{n}^{\prime}(m_{3}x_{2})J_{n}^{\prime}(m_{1}x_{1})H_{n}(m_{2}x_{2})J_{n}(m_{2}x_{1})} \\ \ & {\quad + m_{1}^{2}m_{2}^{3}m_{3}J_{n}^{\prime}(m_{2}x_{2})J_{n}^{\prime}(m_{1}x_{1})H_{n}(m_{3}x_{2})J_{n}(m_{2}x_{1})} \\ \ & {\quad + m_{1}^{2}m_{2}^{2}m_{3}^{2}J_{n}^{\prime}(m_{3}x_{2})J_{n}^{\prime}(m_{1}x_{1})H_{n}(m_{2}x_{1})J_{n}(m_{2}x_{2})} \\ \ & {\quad - m_{1}m_{2}^{3}m_{3}^{2}J_{n}^{\prime}(m_{2}x_{1})J_{n}^{\prime}(m_{3}x_{2})J_{n}(m_{1}x_{1})J_{n}(m_{2}x_{2}).} \end{array}$$(3.28)

In the case of TM polarization, the scattering coefficient *d*[*n*] = *p*[*n*]/*q*[*n*] is

$$\begin{array}{ll} p_{n} & {= m_{1}^{2}m_{2}^{3}m_{3}J_{n}^{\prime}(n,m_{2}x_{1})J_{n}^{\prime}(n,m_{3}x_{2})H_{n}(m_{2}x_{2})J_{n}(m_{1}x_{1})} \\ \ & {\quad - m_{1}m_{2}^{4}m_{3}J_{n}^{\prime}(n,m_{1}x_{1})J_{n}^{\prime}(n,m_{3}x_{2})H_{n}(m_{2}x_{2})J_{n}(m_{2}x_{1})} \\ \ & {\quad + m_{1}m_{2}^{4}m_{3}J_{n}^{\prime}(n,m_{1}x_{1})J_{n}^{\prime}(n,m_{3}x_{2})H_{n}(m_{2}x_{1})J_{n}(m_{2}x_{2})} \\ \ & {\quad - m_{1}^{2}m_{2}^{3}m_{3}H_{n}^{\prime}(n,m_{2}x_{1})J_{n}^{\prime}(n,m_{3}x_{2})J_{n}(m_{1}x_{1})J_{n}(m_{2}x_{2})} \end{array}$$

$$\begin{array}{ll} \ & {\quad - m_{1}m_{2}^{3}m_{3}^{2}J_{n}^{\prime}(n,m_{1}x_{1})J_{n}^{\prime}(n,m_{2}x_{2})H_{n}(m_{2}x_{1})J_{n}(m_{3}x_{2})} \\ \ & {\quad - m_{1}^{2}m_{2}^{2}m_{3}^{2}H_{n}^{\prime}(n,m_{2}x_{2})J_{n}^{\prime}(n,m_{2}x_{1})J_{n}(m_{1}x_{1})J_{n}(m_{3}x_{2})} \\ \ & {\quad + m_{1}^{2}m_{2}^{2}m_{3}^{2}H_{n}^{\prime}(n,m_{2}x_{1})J_{n}^{\prime}(n,m_{2}x_{2})J_{n}(m_{1}x_{1})J_{n}(m_{3}x_{2})} \\ \ & {\quad + m_{1}m_{2}^{3}m_{3}^{2}H_{n}^{\prime}(n,m_{2}x_{2})J_{n}^{\prime}(n,m_{1}x_{1})J_{n}(m_{2}x_{1})J_{n}(m_{3}x_{2})} \\ q_{n} & {= - m_{1}m_{2}^{3}m_{3}^{2}J_{n}^{\prime}(n,m_{1}x_{1})J_{n}^{\prime}(n,m_{2}x_{2})H_{n}(m_{2}x_{1})H_{n}(m_{3}x_{2})} \\ \ & {\quad + m_{1}^{2}m_{2}^{3}m_{3}H_{n}^{\prime}(n,m_{3}x_{2})J_{n}^{\prime}(n,m_{2}x_{1})H_{n}(m_{2}x_{2})J_{n}(m_{1}x_{1})} \\ \ & {\quad - m_{1}^{2}m_{2}^{2}m_{3}^{2}H_{n}^{\prime}(n,m_{2}x_{2})J_{n}^{\prime}(n,m_{2}x_{1})H_{n}(m_{3}x_{2})J_{n}(m_{1}x_{1})} \\ \ & {\quad + m_{1}^{2}m_{2}^{2}m_{3}^{2}H_{n}^{\prime}(n,m_{2}x_{1})J_{n}^{\prime}(n,m_{2}x_{2})H_{n}(m_{3}x_{2})J_{n}(m_{1}x_{1})} \\ \ & {\quad - m_{1}m_{2}^{4}m_{3}H_{n}^{\prime}(n,m_{3}x_{2})J_{n}^{\prime}(n,m_{1}x_{1})H_{n}(m_{2}x_{2})J_{n}(m_{2}x_{1})} \\ \ & {\quad + m_{1}m_{2}^{3}m_{3}^{2}H_{n}^{\prime}(n,m_{2}x_{2})J_{n}^{\prime}(n,m_{1}x_{1})H_{n}(m_{3}x_{2})J_{n}(m_{2}x_{1})} \\ \ & {\quad + m_{1}m_{2}^{4}m_{3}H_{n}^{\prime}(n,m_{3}x_{2})J_{n}^{\prime}(n,m_{1}x_{1})H_{n}(m_{2}x_{1})J_{n}(m_{2}x_{2})} \\ \ & {\quad - m_{1}^{2}m_{2}^{3}m_{3}H_{n}^{\prime}(n,m_{2}x_{1})H_{n}^{\prime}(n,m_{3}x_{2})J_{n}(m_{1}x_{1})J_{n}(m_{2}x_{2}).} \end{array}$$(3.29)

Page 61If these are written as functions and used in calculations, calculations can be performed quickly. However, writing these functions in a program can be troublesome.

Python provides commands for solving simultaneous equations; if calculation speed is not a priority, it is easier to use these commands. In other words, the coefficients of Eqs. (3.17)-(3.20) and (3.22)-(3.24) are written as an array. The program is shown below. sp.array is used in Lines 21 and 36 to write the left-hand side of the matA of coefficients. Similarly, Lines 27 and 42 define the right-hand side as the longitudinal vector matF, and Lines 33 or 48 use the sp.linalg.solve command to find the solution of the system of equations as the longitudinal vector matX. This program finds the solution of the simultaneous equations for each wavelength and order *n*, while it is not fast, it is readable.

Page 64The results obtained with this program are shown in [Figure 3.4(a)](#chapter3.xhtml_fig3_4). For TM polarization, the scattering efficiency is zero at around 450 nm. Although not completely transparent due to slight absorption, this method can make an object invisible. On the other hand, in the TE polarization shown in [Figure 3.4(b)](#chapter3.xhtml_fig3_4), absorption and scattering efficiency peaks can be observed around 880 nm. It is possible to make an optical medium with very large scattering or to propose an optical switching device using this result in combination with nonlinear optical materials.

![Two efficiency plots for T M and T E polarization. In graph A, Q T M s c a starts near 0.8, decreases to a minimum near 450 nanometers, then rises steadily to 0.8\. Q T M a b s remains low throughout. In graph B, Q T E a b s peaks sharply above 6 near 850 nanometers, while Q T E s c a shows smaller peaks near 400 and 700\. The wavelength axis ranges from 300 to 800 in A and 300 to 1000 in B.](images/fig3_4.jpg)

Figure 3.4 Calculation results of scattering efficiency *Q*[sca] for cylindrical core-shell structure (a) TM polarization and (b) TE polarization. [⏎](#chapter3.xhtml_b3fig3_4)

Page 65

# 4Analytical Calculations for Particles with Other Shapes

DOI: [10.1201/9781003357674-4](https://doi.org/10.1201/9781003357674-4)

This chapter describes calculations of optical response using the long-wavelength approximation for structures other than circles or cylinders, such as nanorods, spheres on substrates, aggregated spheres, and nano-island thin films. They are sometimes used for studies in nanophotonics. The structures discussed in this chapter have analytical solutions to the Maxwell equations. Thus, the optical response can be calculated rigorously.

## 4.1 Ellipsoid

Ellipsoids are often used as an approximate model when calculating the optical responses of nanostructures such as nanorods and nanodisks, as shown in [Figure 4.1](#chapter4.xhtml_fig4_1). There are two types of rotating ellipsoids: cigar-shaped (*a* = *b* < *c*), in which the length in the rotation axis (*c*-axis) is longer than the radius of the rotating body, and pancake-shaped (*a* = *b* > *c*) , in which the length in the rotation axis is shorter than the radius of the rotating body. They are treated differently. In both cases, the quasi-static approximation can be applied if the structure is small compared to the optical wavelength. Suppose the refractive index of the rotating ellipsoid is *n*[1] and the refractive index of the ambient medium is *n*[2]. In this case, the polarizability *α[i]* can be obtained, and the optical response is calculated by finding the depolarization field coefficient *L[i]* about the axis *i* using the following formula [[8](#ref01.xhtml_refbib_8)]:

$$\begin{array}{l} {\alpha_{i} = 4\pi abc\frac{n_{1}^{2} - n_{2}^{2}}{3(n_{2}^{2} + L_{i}(n_{1}^{2} - n_{2}^{2}))}} \end{array}$$(4.1)

![Two ellipsoidal shapes are shown with axes labeled a, b, and c. In panel A, a cigar-shaped ellipsoid is aligned horizontally with axis a pointing upward, b diagonally backward, and c horizontally forward, with region n 1 inside and n 2 outside. In panel B, a pancake-shaped ellipsoid is shown vertically elongated with the same axis orientation and region labeling as A.](images/fig4_1.jpg)

Figure 4.1 Optical geometry of an ellipsoid. [⏎](#chapter4.xhtml_b4fig4_1)

Here, the axis of rotation is defined as ∥ and the axis perpendicular to the rotation axis as ⟂.

### 4.1.1 Cigar-shaped

In cigar-shaped ellipsoids, the following equation gives the polarizability in the long axis-direction, *α*[∥], where *L*[∥] is the depolarization field coefficient in Page 66the direction of the axis of rotation.

$$\begin{array}{l} {L_{\parallel} = \frac{1 - e^{2}}{2e^{2}}\left( \frac{1}{2e}\ln\frac{1 + e}{1 - e} - 1 \right)} \end{array}$$(4.2)

Here, *e* is called eccentricity and measures how far the shape is from a sphere. It is

$$\begin{array}{l} {e^{2} = 1 - \frac{a^{2}}{c^{2}}} \end{array}$$(4.3)

for cigar-shaped ellipsoids. The polarizabi lity in the short-axis direction is obtained from the relation *L*[∥] + 2*L*[⊥] = 1 to obtain the depolarization field coefficient *L*[⟂]. With polarizability *α*, the scattering and absorption cross-sections can be evaluated as in the sphere case.

[Program 4.1](#chapter4.xhtml_pro4_1) calculates the polarizability of a cigar-shaped rotating ellipsoid. The long-axis length *c* is 50 nm, and the short-axis length (*a* or *b*) is 10 nm. The obtained depolarization field coefficients are *L*[∥] = 0.058 and *L*[⊥] = 0.472. After evaluating polarizability, the scattering cross-section *C*[sca] and absorption cross-section *C*[abs] are obtained using Eq. (2.2). The scattering efficiency *Q*[sca] and absorption efficiency *Q*[abs] are obtained by normalizing with the cross-sectional area.

Page 68The scattering efficiency *Q*[sca] and absorption efficiency *Q*[abs] are shown in [Figure 4.2(a)](#chapter4.xhtml_fig4_2) when light is polarized in the short-axis direction. [Figure 4.2(b)](#chapter4.xhtml_fig4_2) shows *Q*[sca] and *Q*[abs] when light is polarized in the long-axis directions. In the case of light polarized in the short-axis direction, the peak scattering and absorption efficiencies are small, less than 1.0, even at the peak wavelength, which is around 500 nm. It is similar to the surface plasmon resonance of spherical gold particles. On the other hand, when the light is polarized in the long-axis direction, a sharp peak due to surface plasmon is observed at around 700 nm, and the absorption efficiency and scattering efficiency are high, about 35 and 8, respectively. As the rotating ellipsoid's aspect ratio (*c*/*a*) increases, the peak shifts to the long wavelength side, and the scattering and absorption efficiencies elevate. These properties are useful for applications of metallic rod structures with a shape similar to the rotating ellipsoid have been studied.

![Two efficiency plots for ellipsoids under different polarization directions are shown. In panel A, Q abs and Q sca are plotted versus wavelength for excitation along the a axis, peaking near 500 nanometers and gradually decreasing. In panel B, the same parameters are plotted for excitation along the c axis, showing sharp peaks near 700 nanometers with significantly higher values. Polarization arrows and ellipsoid shapes are included for each case.](images/fig4_2.jpg)

Figure 4.2 Calculated scattering efficiency *Q*[sca] and absorption efficiency *Q*[abs] for a rotating ellipsoid structure of gold at *a* = 10 nm and *c* = 50 nm: (a) when the polarization direction is in the short-axis direction and (b) when the polarization direction is in the long-axis direction. [⏎](#chapter4.xhtml_b4fig4_2)

![A spherical particle of radius R is positioned above a flat surface, with the center located a distance g from the surface. The surrounding media are labeled with permittivities epsilon 1, epsilon 2, and epsilon 3\. Cylindrical coordinates rho, theta, and phi are shown with the origin at the sphere center. Arrows indicate the directions of the x, z, and radial vectors, and an equatorial cross-section is marked to indicate angular orientation.](images/fig4_3.jpg)

Figure 4.3 Optical configuration used to calculate the optical response of a sphere on a substrate. Polar coordinates (*ρ*, *θ*, *ϕ*) with the sphere's centre as the origin are used. [⏎](#chapter4.xhtml_b4fig4_3)

### 4.1.2 Pancake-shaped

For a pancake-shaped rotating ellipsoid with a shorter rotation axis, the depolarization field coefficient *L*[⟂] in the direction perpendicular to the rotation axis is expressed by the following equation:

$$\begin{array}{ll} L_{\bot} & {= \frac{g}{2e^{2}}\left( \frac{\pi}{2} - \tan^{- 1}g \right) - \frac{g^{2}}{2}} \\ g^{2} & {= \frac{1 - e^{2}}{e^{2}}} \\ e^{2} & {= 1 - \frac{c^{2}}{a^{2}}} \end{array}$$(4.4)

Page 69As in the cigar-shaped case, the depolarization field coefficient *L*[∥] in the short-axis direction is obtained from the relation *L*[∥] + 2*L*[⊥] = 1. The polarizability in each direction can be obtained using Eq. (3.29) with the depolarization field coefficients.

### 4.1.3 Core-shell ellipsoids

This section deals with the optical response of the core-shell structure of a rotating ellipsoid [[8](#ref01.xhtml_refbib_8)]. Let *n*[1] be the refractive index of the core, *n*[2] be the refractive index of the shell, and *n*[3] be the refractive index of the surrounding medium. Let *c*[1] be the radius of the core in the rotation axis direction, and *a*[1] = *b*[1] be the radius of the other axis, and let *c*[2] and *a*[2] = *b*[2] be the radius of the axis of rotation and minor axis of the shell, respectively. The depolarization field coefficients can be obtained for both the cigar and pancake shapes from Eq. (4.2) and Eq. (4.4). Let *L[i]* be the depolarization field coefficient for polarization in the *i* direction determined by the shape. If the thickness of the shell is constant, the depolarization field coefficient of the shell is also equal, and the following equation obtains the polarizability *α[i]*:

$$\begin{array}{l} {\alpha_{i} = \frac{4\pi abc}{3}\frac{L_{i}(n_{2}^{2} - n_{3}^{2})(n_{2}^{2} + (n_{1}^{2} - n_{2}^{2})(1 - Q))) + Qn_{2}^{2}(n_{1}^{2} - n_{2}^{2})}{(n_{2}^{2} + L_{i}(n_{1}^{2} - n_{2}^{2})(1 - Q)))(n_{3}^{2} + L_{i}(n_{2}^{2} - n_{3}^{2})) + QL_{i}n_{2}^{2}(n_{1}^{2} - n_{2}^{2})}} \end{array}$$(4.5)

Here, *Q* is the core-to-shell volume ratio, given by *Q* = *a*[1]*b*[1]*c*[1]/(*a*[2]*b*[2]*c*[2]). In the case of a sphere, $L_{i} = \frac{1}{3}$, which is reduced to Eq. (2.14) discussed in [Chapter 2](#chapter2.xhtml).

![Two graphs A and B compare normal and in-plane components of optical efficiency for a spherical particle near a substrate.](images/fig4_4.jpg) <details id="kfig4_4"><summary>Long Description for Figure 4.4</summary> 

In graph A, labeled normal component, the vertical axis is efficiency ranging from 0 to 12 and the horizontal axis is wavelength in nanometers from 400 to 700\. Two curves labeled Q a b s z and Q s c a z show peaks near 520 and 640\. A side-view icon illustrates normal orientation. In graph B, labeled in-plane component, the vertical axis ranges from 0 to 4\. Curves Q a b s parallel and Q s c a parallel show smaller peaks.</details> 

Figure 4.4 Calculated optical response of a sphere on a substrate. (a) Photoelectric field component perpendicular to the surface, and (b) scattering efficiency *Q*[*s**c**a*, *z*] and absorption efficiency *Q*[*a**b**s*, *z*] for photoelectric field component in the surface plane. [⏎](#chapter4.xhtml_b4fig4_4)

## 4.2 Sphere above a substrate

Experiments often involve particles on a substrate. Therefore, discussing the optical response of the sphere immobilized on a substrate is sometimes necessary. When the substrate is a dielectric with a relatively low refractive index, such as quartz, the influence of the substrate is small, and the response of the isolated spheres can be discussed. However, when a metal, dielectric with a high refractive index, or semiconductor is used as the substrate, the optical response of the particles is greatly influenced by the substrate. Then, the optical response of spheres on the substrate differs from that of isolated particles. This problem is analytically solved by Wind [[14](#ref01.xhtml_refbib_14)] and is applied to gold spheres on a metallic surface by Okamoto [[15](#ref01.xhtml_refbib_15)].

Consider a sphere of radius *R* with dielectric constant *ϵ*[3] immobilized at a distance of gap *g* on a substrate with dielectric constant *ϵ*[2] in an ambient medium with dielectric constant *ϵ*[1] as shown in [Figure 4.5](#chapter4.xhtml_fig4_5). Using the dielectric constant instead of the refractive index makes the description simple. Consider a spherical coordinate system (*ρ*, *θ*, *ϕ*) with the sphere's centre as the origin, Page 70where *ρ* = *r*/*R*. Then, the surface of the sphere is *r* = 1. The potential *V[i]* in the medium *i* that arises when an electric field *E*[0] is applied. *ψ[i]* is the potential normalized by −*E*[0]*R*. Define *r*[0] as *r*[0] = 1 + *g*/*R*.

![A schematic shows two spheres aligned along the z-axis, separated by a gap labeled 2 g. The upper sphere has radius R and permittivity e 1, and is embedded in a surrounding medium with permittivity e 3\. A point in space is marked in spherical coordinates as rho, theta, phi. The lower sphere has permittivity e 2\. A dashed arrow shows the z-axis passing through both centers. Angular coordinates phi and theta and the radius R are indicated from the origin. A Cartesian coordinate system shows x and z axes.](images/fig4_5.jpg)

Figure 4.5 Optical geometry of a bisphere. [⏎](#chapter4.xhtml_b4fig4_5)

### 4.2.1 Normal component

The normalized potential *ψ* in Mediums 1-3 that arises when an electric field *E*[0] is applied perpendicular to the substrate surface (in the *z*-direction) is expressed as follows, taking multipoles into account.

$$\begin{array}{ll} \psi_{1} & {= rt + \sum\limits_{j = 1}^{\infty}r^{- (j + 1)}P_{j}^{0}(t)A_{1j} + V_{j}^{0}(r,t)A_{1j}^{\prime}} \\ \psi_{2} & {= \psi_{2}^{\prime} + \alpha rt + \sum\limits_{j = 1}^{\infty}r^{- (j + 1)}P_{j}^{0}(t)A_{2j}} \\ \psi_{3} & {= \sum\limits_{j = 1}^{\infty}r^{j}P_{j}^{0}(t)A_{3j}} \end{array}$$(4.6)

The *P*[*j*]⁰(*t*) is the Legendre polynomials, and we set *t* = cos *θ*.

$$\begin{array}{ll} A_{1j}^{\prime} & {= \frac{\epsilon_{1} - \epsilon_{2}}{\epsilon_{1} + \epsilon_{2}}( - 1)^{j}A_{1j}} \end{array}$$(4.7)

$$\begin{array}{ll} A_{2j} & {= \frac{2\epsilon_{1}}{\epsilon_{1} + \epsilon_{2}}A_{1j}} \end{array}$$(4.8)

The *V*[*j*]⁰(*r*, *t*) in Eq. (4.6) can be written as follows:

$$\begin{array}{l} {V_{j}^{m}(r,t) = \frac{P_{j}^{m}\left( \frac{rt - 2r_{0}}{(r^{2} - 4rr_{0}t + 4r_{0}^{2})^{1/2}} \right)}{(r^{2} - 4rr_{0}t + 4r_{0}^{2})^{(j + 1)/2}}} \end{array}$$(4.9)

Page 71This represents the contribution of the mirror image in the substrate. The *A*[*i**j*] are multipole coefficients of order *j* in medium *i*. Although *α* and *ψ*[2]^′ are unknown, the solution solved with appropriate boundary conditions yields

$$\begin{array}{l} {\sum\limits_{j = 1}^{\infty}\left( \delta_{ij} + \frac{k(\epsilon_{2} - \epsilon_{1})(\epsilon_{1} - \epsilon_{3})}{(\epsilon_{2} + \epsilon_{1})((k + 1)\epsilon_{1} + k\epsilon_{3})}\frac{(k + j)!}{k!j!(2r_{0})^{k + j + 1}} \right)A_{1j} = \frac{\epsilon_{1} - \epsilon_{3}}{2\epsilon_{1} + \epsilon_{3}}\delta_{k1}.} \end{array}$$(4.10)

Here, *δ*[*p**q*] is Kronecker's delta. This equation is a simultaneous equation with an infinite number of undetermined coefficients, but in practice, it is sufficient to consider 10–15 undetermined coefficients. From the obtained coefficients *A*[11], the vertical component of the polarizability *α[z]* is obtained using the following equation:

$$\begin{array}{l} {\alpha_{z} = - 4\pi\epsilon_{1}R^{3}A_{11}} \end{array}$$(4.11)

From above, the scattering cross section *C*[*s**c**a*, *z*] and absorption cross-section *C*[*a**b**s*, *z*] for the photoelectric field component perpendicular to the surface are

$$\begin{array}{ll} C_{{sca},z} & {= \frac{k^{4}}{6\pi}|\alpha_{z}|^{2}} \\ C_{{abs},z} & {= k\ {Im}(\alpha_{z}).} \end{array}$$(4.12)

Here, *k* is the wavenumber of light. Normalizing it by the area of the great circle of the sphere, the scattering efficiency *Q*[*s**c**a*, *z*] and absorption efficiency *Q*[*a**b**s*, *z*].

### 4.2.2 In-plane component

The potential created when an electric field *E*[0] is applied horizontally (in the *x*- or *y*-direction) to the substrate surface is expressed as follows:

$$\begin{array}{ll} \psi_{1} & {= r\sqrt{1 - t^{2}}\cos\phi + \sum\limits_{j = 1}^{\infty}r^{- (j + 1)}P_{j}^{1}(t)B_{1j}\cos\phi + V_{j}^{1}(r,t)B_{1j}^{\prime}\cos\phi} \\ \psi_{2} & {= \psi_{2}^{\prime} + \beta r\sqrt{1 - t^{2}}\cos\phi + \sum\limits_{j = 1}^{\infty}r^{- (j + 1)}P_{j}^{1}(t)B_{2j}\cos\phi} \\ \psi_{3} & {= \sum\limits_{j = 1}^{\infty}r^{j}P_{j}^{1}(t)\cos\phi B_{3j}} \end{array}$$(4.13)

Here, *P*[*j*]^(*m*)(*t*) is the associated Legendre polynomial, and *B*[*i**j*] is the multipole coefficient of order *j* in medium *i*.

$$\begin{array}{ll} B_{1j}^{\prime} & {= \frac{\epsilon_{1} - \epsilon_{2}}{\epsilon_{1} + \epsilon_{2}}( - 1)^{j + 1}B_{1j}} \end{array}$$(4.14)

$$\begin{array}{ll} B_{2j} & {= \frac{2\epsilon_{1}}{\epsilon_{1} + \epsilon_{2}}B_{1j}} \end{array}$$(4.15)

Page 72Including *β* and *ψ*[2]^′ and solving for them, as well as the vertical component, yield

$$\begin{array}{l} {\sum\limits_{j = 1}^{\infty}\left( \delta_{ij} + \frac{k(\epsilon_{2} - \epsilon_{1})(\epsilon_{1} - \epsilon_{3})}{(\epsilon_{2} + \epsilon_{1})((k + 1)\epsilon_{1} + k\epsilon_{3})}\frac{(k + j)!}{(k + 1)!(j - 1)!(2r_{0})^{k + j + 1}} \right)B_{1j}} \\ {= \frac{\epsilon_{1} - \epsilon_{3}}{2\epsilon_{1} + \epsilon_{3}}\delta_{k1}.} \end{array}$$(4.16)

With the obtained coefficient *B*[11], the in-plane component of the polarizability *α*[∥] can be obtained, and the scattering efficiency *Q*[*s**c**a*, ∥] and absorption efficiency *Q*[*a**b**s*, ∥] can be obtained.

#### 4.2.2.1 Programing

Based on the above results, an example of a program to calculate the optical response of a sphere immobilized on a substrate is shown below. The factorial function math.factorial is loaded in advance. However, since this function name is long, it is again defined as kjo in Line 14. Define the coefficients to be calculated in Eqs. (4.8) and (4.13) as perpen and parallel functions, respectively. The number of undetermined coefficients in the simultaneous equation is qq. Here, qq =15, meaning we are solving a 15-element linear system of equations. The matrix of undetermined coefficients is described in Lines 52–70 and solved using linalg.solve in Lines 72 and 73.

The results of the calculations for the optical configuration of gold spheres on a gold substrate are shown in [Figure 4.4](#chapter4.xhtml_fig4_4). The sphere's radius is 50 nm, and the gap is 1 nm. The scattering efficiency *Q*[*s**c**a*, *z*] and absorption efficiency Page 75*Q*[*a**b**s*, *z*] for the electric field component perpendicular to the surface are shown in [Figure 4.4(a)](#chapter4.xhtml_fig4_4), as well as the scattering efficiency *Q*[*s**c**a*, ∥] and absorption efficiency *Q*[*a**b**s*, ∥]. It can be seen that the component perpendicular to the surface produces a peak that is shifted to the long wavelength side, which is larger than the absorption peak of the isolated gold particle. This is a result of the interaction between the sphere and the substrate. Such a significant shift does not occur when the substrate is a dielectric such as glass. As shown in [Figure 4.4(b)](#chapter4.xhtml_fig4_4), the in-plane component slightly shifts, but the displacement is not large. This indicates that the interaction with the substrate is not very large.

## 4.3 Bisphere

A method of calculating the optical response of a bisphere shown in [Figure 4.5](#chapter4.xhtml_fig4_5) has been proposed [[16](#ref01.xhtml_refbib_16)], and it can also be obtained using Eqs. (4.8) and (4.13) [[14](#ref01.xhtml_refbib_14)]. This is because if the substrate is an ideal metal, we can regard another sphere as a mirror image of the substrate. Note that the gap between the spheres is 2*g* in this case. In actual calculations, in Eqs. (4.8) and (4.13),

$$\begin{array}{l} {\frac{\epsilon_{2} - \epsilon_{1}}{\epsilon_{2} + \epsilon_{1}} = 1.} \end{array}$$(4.17)

For the in-plane component, set

$$\begin{array}{l} {\frac{\epsilon_{2} - \epsilon_{1}}{\epsilon_{2} + \epsilon_{1}} = - 1} \end{array}$$(4.18)

Page 76and make calculations. Namely, solve the following simultaneous equations for the appropriate number of undetermined coefficients to obtain the polarization ratio and calculate the scattering and absorption cross-sections.

$$\begin{array}{l} {\sum\limits_{j = 1}^{\infty}\left( \delta_{ij} + \frac{k(\epsilon_{1} - \epsilon_{3})}{((k + 1)\epsilon_{1} + k\epsilon_{3})}\frac{(k + j)!}{k!j!(2r_{0})^{k + j + 1}} \right)A_{1j} = \frac{\epsilon_{1} - \epsilon_{3}}{2\epsilon_{1} + \epsilon_{3}}\delta_{k1}} \end{array}$$(4.19)

$$\begin{array}{l} {\sum\limits_{j = 1}^{\infty}\left( \delta_{ij} - \frac{k(\epsilon_{1} - \epsilon_{3})}{((k + 1)\epsilon_{1} + k\epsilon_{3})}\frac{(k + j)!}{(k + 1)!(j - 1)!(2r_{0})^{k + j + 1}} \right)B_{1j} = \frac{\epsilon_{1} - \epsilon_{3}}{2\epsilon_{1} + \epsilon_{3}}\delta_{k1}} \end{array}$$(4.20)

The program in Appendix [Program A.3](#chapter8.xhtml_proA_3) (Bisphere.py) shows the calculation results in [Figure 4.3](#chapter4.xhtml_fig4_3). The gold spheres have a 50 nm radius and a 1 nm gap. In this program, half of the gap is set as 0.5 nm. This condition can be compared with the calculated optical response of the sphere on the substrate shown in [Figure 4.4](#chapter4.xhtml_fig4_4). In the case of the sphere on the substrate described above, the absorption peak of the vertical component is around 635 nm, and the absorption efficiency is also significant. On the other hand, in the case of the bisphere, the absorption peak of the vertical component is around 590 nm, and the absorption efficiency is slightly lower than that of the sphere on the substrate. It seems that the dielectric constant of the substrate has an imaginary component, which causes a stronger interaction than that of the ideal metal. For example, when silver is used as the substrate, the absorption peak appears around 605 nm between the ideal metal and gold. For the horizontal component, the results are not much different from those calculated for isolated particles. This is likely due to the weak interaction between particles.

![Two efficiency plots are shown as graphs labeled A and B. In graph A, titled long axis component, the vertical axis is labeled efficiency and the horizontal axis is labeled wavelength in nanometers from 400 to 700\. Two curves, Q a b s z and Q s c a z, rise and peak around 600\. A schematic shows two spheres stacked vertically. In graph B, titled short axis component, the curves Q a b s double slash and Q s c a double slash show lower peaks around 500.](images/fig4_6.jpg)

Figure 4.6 Absorption and scattering cross-sections calculated for a gold bisphere. The gap spacing was set to 1 nm.

Page 77

## 4.4 Truncated sphere on a substrate

The optical response of a truncated sphere, as shown in [Figure 4.7](#chapter4.xhtml_fig4_7), can also be obtained by analytical calculations derived by Wind et al. [[14](#ref01.xhtml_refbib_14)]. Let Medium 1 be the surrounding medium, Medium 2 be the substrate, Medium 3 be the truncated sphere, and Medium 4 be the substrate. Let *ϵ*[*i*](*i* = 1 ∼ 4) be their dielectric constants. The spherical coordinate system (*ρ*, *θ*, *ϕ*) is used. Medium 2 and Medium 4 are the same, i.e., *ϵ*[2] = *ϵ*[4]. The cutting angle of the truncated sphere is then defined as *θ*[sh], as shown in [Figure 4.7](#chapter4.xhtml_fig4_7). In the case of a sphere, *θ*[*s**h*] = 180^∘, and in a hemisphere, *θ*[*s**h*] = 90^∘. The program defines *θ*[*a*] = 180^∘ − *θ*[*s**h*] for ease of calculation. The distance *D* and *ρ* of the centre of the sphere from the substrate surface are normalized by the sphere radius *R*, and *r*[0] = cos *θ*[*a*] = *D*/*R* and *r* = *ρ*/*R*, respectively. Also, let *V[i]* be the potential at medium *i* that arises when an electric field *E* is applied.

![A hemispherical structure is shown on a flat surface with radius R extending along the x direction. The sphere has dielectric constants epsilon 1 outside and epsilon 3 inside, and rests on a substrate with dielectric constant epsilon 2\. The contact angle theta s h is shown between the vertical z axis and the tangent to the hemisphere. A small inset shows a cross-sectional view, adding a solid angle theta a and intermediate dielectric epsilon 4 at the base contact zone.](images/fig4_7.jpg)

Figure 4.7 Optical geometry of a truncated sphere. [⏎](#chapter4.xhtml_b4fig4_7)

Suppose that the normalized potential *ψ*[*i*](*i* = *x*, *y*, *z*) is *ψ*[*i*] = −*V*[*i*]/(*E**R*), then it is possible to use the multipole coefficients *A*[*j*]^(*q*) and ${\overline{A}}_{j}^{q}$ and the potential is written as

$$\begin{array}{ll} \psi_{x} & {= r\sin\theta\cos\phi + \sum\limits_{j = 1}^{\infty}\frac{A_{j}^{\parallel}P_{j}^{1}(\cos\theta)\cos\phi}{r^{j + 1}} + {\overline{A}}_{j}^{\parallel}V_{j}^{1}(r,\cos\theta)\cos\phi} \end{array}$$(4.21)

$$\begin{array}{ll} \psi_{y} & {= r\sin\theta\sin\phi + \sum\limits_{j = 1}^{\infty}\frac{A_{j}^{\parallel}P_{j}^{1}(\cos\theta)\sin\phi}{r^{j + 1}} + {\overline{A}}_{j}^{\parallel}V_{j}^{1}(r,\cos\theta)\sin\phi} \end{array}$$(4.22)

$$\begin{array}{ll} \psi_{z} & {= r\cos\theta + \sum\limits_{j = 1}^{\infty}\frac{A_{j}^{z}P_{j}^{0}(\cos\theta)}{r^{j + 1}} + {\overline{A}}_{j}^{z}V_{j}^{0}(r,\cos\theta).} \end{array}$$(4.23)

Here, *P*[*j*]^(*m*)(cos *θ*) is a Legendre function, and *V*[*j*]^(*m*)(*r*, cos *θ*). *W*[*j*]^(*m*)(*r*, cos *θ*) on the mirror image are

$$\begin{array}{l} {V_{j}^{m}(r,\cos\theta) = \frac{P_{j}^{m}\left( \frac{r\cos\theta - 2r_{0}}{\sqrt{r^{2} - 4rr_{0}\cos\theta + 4r_{0}^{2}}} \right)}{\left( \sqrt{r^{2} - 4rr_{0}\cos\theta + 4r_{0}^{2}} \right)^{j + 1}}} \end{array}$$(4.24)

Page 78and

$$\begin{array}{l} {W_{j}^{m}(r,\cos\theta) = \left( \sqrt{r^{2} - 4rr_{0}\cos\theta + 4r_{0}^{2}} \right)^{j}P_{j}^{m}\left( \frac{r\cos\theta - 2r_{0}}{\sqrt{r^{2} - 4rr_{0}\cos\theta + 4r_{0}^{2}}} \right)} \end{array}$$(4.25)

${\overline{A}}_{j}^{q}$ has the following relationship with *A*[*j*]^(*q*):

$$\begin{array}{ll} {\overline{A}}_{j}^{z} & {= \frac{\epsilon_{1} - \epsilon_{2}}{\epsilon_{1} + \epsilon_{2}}( - 1)^{j}A_{j}^{z}} \end{array}$$(4.26)

$$\begin{array}{ll} {\overline{A}}_{j}^{\parallel} & {= \frac{\epsilon_{1} - \epsilon_{2}}{\epsilon_{1} + \epsilon_{2}}( - 1)^{j + 1}A_{j}^{\parallel}.} \end{array}$$(4.27)

*q*=∥  is used to find the components of the multipole coefficients.

The multipole coefficients *A*[*j*]^(*q*) and *B*[*j*]^(*q*) are to be obtained by solving the following simultaneous equations:

$$\begin{array}{l} {\sum\limits_{j = 1}^{\infty}(C_{kj}^{q}A_{j}^{q} + D_{kj}^{q}B_{j}^{q}) = E_{k}^{q}\quad\quad(k = 1,2,3...)} \end{array}$$(4.28)

$$\begin{array}{l} {\sum\limits_{j = 1}^{\infty}(F_{kj}^{q}A_{j}^{q} + G_{kj}^{q}B_{j}^{q}) = H_{k}^{q}\quad\quad(k = 1,2,3...).} \end{array}$$(4.29)

The following equations give each coefficient in the simultaneous equations for perpendicular polarization:

$$\begin{array}{ll} C_{kj}^{z} & {= \frac{4\epsilon_{1}\delta_{kj}}{(\epsilon_{1} + \epsilon_{2})(2k + 1)} - \frac{\epsilon_{1} - \epsilon_{2}}{\epsilon_{1} + \epsilon_{2}}\int_{- 1}^{r_{0}}dtP_{k}^{0}(t)(P_{j}^{0}(t) - ( - 1)^{j}V_{j}^{0}(1,t))} \\ D_{kj}^{z} & {= - \frac{4\epsilon_{3}\delta_{kj}}{(\epsilon_{2} + \epsilon_{3})(2k + 1)} - \frac{\epsilon_{2} - \epsilon_{3}}{\epsilon_{2} + \epsilon_{3}}\int_{- 1}^{r_{0}}dtP_{k}^{0}(t)(P_{j}^{0}(t) - ( - 1)^{j}W_{j}^{0}(1,t))} \\ E_{k}^{z} & {= - \frac{2\epsilon_{1}\delta_{k1}}{3\epsilon_{2}} - (1 - \frac{\epsilon_{1}}{\epsilon_{2}})\int_{- 1}^{r_{0}}dtP_{k}^{0}(t)(t - r_{0})} \\ F_{kj}^{z} & {= - \frac{4\epsilon_{1}\epsilon_{2}(k + 1)\delta_{kj}}{(\epsilon_{1} + \epsilon_{2})(2k + 1)}} \\ \ & {\ \ \ - \frac{\epsilon_{1}(\epsilon_{1} - \epsilon_{2})}{\epsilon_{1} + \epsilon_{2}}\int_{- 1}^{r_{0}}dtP_{k}^{0}(t)\left( (j + 1)P_{j}^{0}(t) - ( - 1)^{j}\frac{\partial V_{j}^{0}(r,t)}{\partial r} \middle| {}_{r = 1} \right)} \\ G_{kj}^{z} & {= - \frac{4\epsilon_{2}\epsilon_{3}k\delta_{kj}}{(\epsilon_{2} + \epsilon_{3})(2k + 1)}} \\ \ & {\ \ \ + \frac{\epsilon_{3}(\epsilon_{2} - \epsilon_{3})}{\epsilon_{2} + \epsilon_{3}}\int_{- 1}^{r_{0}}dtP_{k}^{0}(t)\left( jP_{j}^{0}(t) + ( - 1)^{j}\frac{\partial W_{j}^{0}(r,t)}{\partial r} \middle| {}_{r = 1} \right)} \\ H_{k}^{z} & {= - \frac{2\epsilon_{1}\delta_{k1}}{3}.} \end{array}$$(4.30)

Page 79For the in-plane component,

$$\begin{array}{ll} C_{kj}^{\parallel} & {= \frac{4\epsilon_{1}k(k + 1)\delta_{kj}}{(\epsilon_{1} + \epsilon_{2})(2k + 1)} - \frac{\epsilon_{1} - \epsilon_{2}}{\epsilon_{1} + \epsilon_{2}}\int_{- 1}^{r_{0}}dtP_{k}^{1}(t)(P_{j}^{1}(t) + ( - 1)^{j}V_{j}^{1}(1,t))} \\ D_{kj}^{\parallel} & {= - \frac{4\epsilon_{3}k(k + 1)\delta_{kj}}{(\epsilon_{2} + \epsilon_{3})(2k + 1)}} \\ \ & {\ \ \ - \frac{\epsilon_{2} - \epsilon_{3}}{\epsilon_{2} + \epsilon_{3}}\int_{- 1}^{r_{0}}dtP_{k}^{1}(t)(P_{j}^{1}(t) + ( - 1)^{j}W_{j}^{1}(1,t))} \\ E_{k}^{\parallel} & {= - \frac{4\delta_{k1}}{3}} \\ F_{kj}^{\parallel} & {= - \frac{4\epsilon_{1}\epsilon_{2}k(k + 1)^{2}\delta_{kj}}{(\epsilon_{1} + \epsilon_{2})(2k + 1)}} \\ \ & {\ \ \ - \frac{\epsilon_{1}(\epsilon_{1} - \epsilon_{2})}{\epsilon_{1} + \epsilon_{2}}\int_{- 1}^{r_{0}}dtP_{k}^{1}(t)\left( (j + 1)P_{j}^{1}(t) + ( - 1)^{j}\frac{\partial V_{j}^{1}(r,t)}{\partial r} \middle| {}_{r = 1} \right)} \\ G_{kj}^{\parallel} & {= - \frac{4\epsilon_{2}\epsilon_{3}k^{2}(k + 1)\delta_{kj}}{(\epsilon_{2} + \epsilon_{3})(2k + 1)}} \\ \ & {\ \ \ + \frac{\epsilon_{3}(\epsilon_{2} - \epsilon_{3})}{\epsilon_{2} + \epsilon_{3}}\int_{- 1}^{r_{0}}dtP_{k}^{1}(t)\left( jP_{j}^{1}(t) - ( - 1)^{j}\frac{\partial W_{j}^{1}(r,t)}{\partial r} \middle| {}_{r = 1} \right)} \\ H_{\parallel} & {= - \frac{4\epsilon_{2}\delta_{k1}}{3} - (\epsilon_{1} - \epsilon_{2})\int_{- 1}^{r_{0}}dtP_{k}^{1}(t)P_{1}^{1}(t).} \end{array}$$(4.31)

![Four absorption efficiency plots are shown for different theta s h values from 0 to 90 degrees. Each graph compares Q abs z and Q abs parallel.](images/fig4_8.jpg) <details id="kfig4_8"><summary>Long Description for Figure 4.8</summary> 

In plot A for theta s h equals 0 degrees, both curves peak near 500 nanometers with similar magnitudes. In plot B for 30 degrees, Q abs z slightly exceeds Q abs parallel. In plot C for 60 degrees, Q abs parallel increases and becomes dominant. In plot D for 90 degrees, Q abs parallel peaks around 550 nanometers with maximum amplitude, while Q abs z remains nearly constant and low.</details> 

Figure 4.8 Comparison of calculated absorption efficiency spectra of cut spheres with various geometries. (a) *θ*[*a*] = 0^∘ (sphere), (b) *θ*[*a*] = 30^∘, (c) *θ*[*a*] = 60^∘, and (d) *θ*[*a*] = 180^∘ (hemisphere). [⏎](#chapter4.xhtml_b4fig4_8)

[Program 8.4](#chapter8.xhtml_proA_4) in the Appendix is meant to calculate them. The results of the absorption efficiency spectra of the truncated spheres of various shapes are shown in [Figure 4.8](#chapter4.xhtml_fig4_8) [[17](#ref01.xhtml_refbib_17)]. In the case of *θ*[*a*] = 0^∘ shown in [Figure 4.8(a)](#chapter4.xhtml_fig4_8), the absorption efficiency for the light electric field normal to the surface *Q*[*a**b**s*, *z*] and the absorption efficiency for the electric field in the in-plane direction of the surface *Q*[*a**b**s*, ∥] are almost the same as those of the sphere. The slight difference is due to the influence of the substrate. Since the in-plane component is sensitive to shape, the approximate shape of the truncated sphere can be determined by measuring the absorption spectrum at perpendicular incidence. Compared with cross-sectional transmission electron microscopy images, good agreement has been reported [[18](#ref01.xhtml_refbib_18)].

![Four absorption efficiency graphs show Q abs z and Q abs parallel for increasing n 2 values.](images/fig4_9.jpg) <details id="kfig4_9"><summary>Long Description for Figure 4.9</summary> 

In plot A for n 2 equals 1, Q abs parallel peaks near 520 nanometers, Q abs z remains low. In plot B for n 2 equals 1.5, Q abs parallel sharply peaks near 550 nanometers. In plot C for n 2 equals 2.0, Q abs parallel reaches above 25 near 650 nanometers, while Q abs z is nearly flat. In plot D for n 2 equals 2.5, Q abs parallel again peaks strongly near 700 nanometers, with Q abs z minimal.</details> 

Figure 4.9 Calculated absorption efficiency spectra of cut spheres, compared by substrate refractive index *n*[2]. (a) *n*[2] = 1.0, (b) *n*[2] = 1.5, (c) *n*[2] = 2.0, and (d) *n*[2] = 2.5. [⏎](#chapter4.xhtml_b4fig4_9)

Next, the absorption efficiency spectrum of the truncated sphere on a substrate with different refractive indices is shown in [Figure 4.9](#chapter4.xhtml_fig4_9). Here, a hemisphere (*θ*[*s**h*] = 90^∘) was considered. As the substrate's refractive index increases, *Q*[*a**b**s*, ∥] shifts significantly to the long wavelength side, thus increasing efficiency. On the other hand, the peak position of the absorption efficiency *Q*[*a**b**s*, *z*] for the light electric field in the plane normal direction does not change much, and the absorption efficiency conversely decreases as the refractive index increases. This can be considered due to the substrate's mirror image effect. The island-like evaporated thin films of hemispherical structures may be used as a sensor for highly sensitive refractive index and bio-molecules.Page 80Page 81

Page 82

# 5Rigorous Coupled-Wave Analysis: RCWA

DOI: [10.1201/9781003357674-5](https://doi.org/10.1201/9781003357674-5)

The rigorous coupled-wave analysis (RCWA) method was proposed to analyse the optical properties of diffraction gratings. In the early stage, there were problems of instability in calculation and slow convergence for TM polarization in metallic gratings, but both problems have been solved and the RCWA is now the most widely used analysis method for diffraction gratings.

## 5.1 Introduction

The rigorous coupled-wave analysis (RCWA) method was proposed by Moharam and Gaylord [[19](#ref01.xhtml_refbib_19), [20](#ref01.xhtml_refbib_20), [21](#ref01.xhtml_refbib_21), [22](#ref01.xhtml_refbib_22)]. The basic idea of the RCWA method is the same as the transfer matrix method for multilayers. First, the grating is divided into multiple layers as shown in [Figure 5.1](#chapter5.xhtml_fig5_1) and is approximated by a staircase shape. In this example, the layers are divided so that the thickness of each layer is equal, but the thicknesses of the layers do not have to be the same thickness. Within each layer, the dielectric constant is assumed to be uniform in the *z*-direction and modulated only in the *x*-direction. The distribution of the dielectric constant of layer *l* is presented as *ε*^((*l*))(*x*). If the period of the grating is Λ, *ε*^((*l*))(*x* + *Λ*) = *ε*^((*l*))(*x*). Layer 0 corresponds to the transmission side and layer *L* to the incident side. The dielectric constant of the layer *L* must be homogeneous. The RCWA method describes the light wave in each of these layers as a superposition of the eigenmodes and determines the amplitude of the light wave so that the boundary conditions are satisfied between the adjacent layers. Vectors **u**^((*l*)) and **d**^((*l*)) in [Figure 5.1](#chapter5.xhtml_fig5_1) are coefficient ones that give the amplitude of each eigenmode propagating in the +*z*- and −*z*-directions in layer *l*, respectively. The thickness of layer *l* is *h*^((*l*)). The difference from the multilayer case is that, due to the presence of diffracted light, the tangential component of the wave number is not a scalar value, but a vector whose elements are integers multiple of the lattice vector added to that of the incident light. In other words, if the in-plane wave number of the incident light is *k*[*x*0], that of the diffracted light is given by

$$\begin{array}{l} {k_{xm} = k_{x0} + mK,} \end{array}$$(5.1)

$$\begin{array}{l} {K = \frac{2\pi}{\Lambda},} \end{array}$$(5.2)

Page 83where *K* is the grating constant and *m* is the diffraction order.

![A layered structure with horizontal layers labeled by interface number on the left and layer number on the right. The x axis runs horizontally and z is vertical. Shaded regions show surface modulation. Arrows represent fields u and d with layer index and direction. At the top, u L equals r and d L equals r. At the bottom, u 0 equals 0 and d 0 equals t. One full period along x is labeled lambda. Vertical spacing between layers is labeled h l.](images/fig5_1.jpg)

Figure 5.1 Modelling of geometry in the RCWA method. A periodic structure of arbitrary shape is divided into layers. When dividing the structure into layers, each layer should be homogeneous in the z-direction. In the figure, the thickness of each layer is equal, but it is not necessary to make them equal. [⏎](#chapter5.xhtml_b5fig5_1)

### 5.1.1 TE polarization

First, let's consider the case of TE polarization. In this case, only the *y* component of the electric field, *E[y]* should be considered. The other components of the electric field are zero, that is *E*[*x*] = *E*[*z*] = 0. Consider the electric field in a grating region, where the dielectric constant changes periodically. The electric field in layer *l* is also periodic and can be written as follows

$$\begin{array}{l} {E_{y}^{(l)} = \sum\limits_{m}S_{ym}^{(l)}(z)\exp(ik_{xm}x),} \end{array}$$(5.3)

where the origin of the *z*-coordinate is the lower interface of each layer. Only for layer 0, *z* = 0 is taken at the upper interface. Here, we obtain the wave equation for TE polarization with angular frequency *ω*. From Faraday's equation,

$$\begin{array}{l} {\mathbf{H} = \left( \frac{i}{\omega\mu_{0}} \right)\nabla \times \mathbf{E},} \end{array}$$(5.4)

$$\begin{array}{l} {\frac{\partial E_{y}^{(l)}}{\partial z} = i\omega\mu_{0}H_{x}^{(l)},} \end{array}$$(5.5)

Page 84and

$$\begin{array}{l} {\frac{\partial E_{y}^{(l)}}{\partial x} = -i\omega\mu_{0}H_{z}^{(l)}} \end{array}$$(5.6)

are obtained. Also, from Ampere's equation,

$$\begin{array}{l} {\mathbf{E} = \left\lbrack \frac{- i}{\omega\varepsilon_{0}\varepsilon(x)} \right\rbrack\nabla \times \mathbf{H},} \end{array}$$(5.7)

$$\begin{array}{l} {\frac{\partial H_{x}^{(l)}}{\partial z} - \frac{\partial H_{z}^{(l)}}{\partial x} = i\omega\varepsilon_{0}\varepsilon^{(l)}(x)E_{y}^{(l)}} \end{array}$$(5.8)

is obtained. Differentiating Eqs. (5.5) and (5.6) with respect to *z* and *x*, respectively, and substituting into Eq. (5.8),

$$\begin{array}{l} {\frac{1}{i\omega\mu_{0}}\frac{\partial^{2}E_{y}^{(l)}}{\partial z^{2}} + \frac{1}{i\omega\mu_{0}}\frac{\partial^{2}E_{y}^{(l)}}{\partial x^{2}} = i\omega\varepsilon_{0}\varepsilon^{(l)}(x)E_{y}^{(l)}} \end{array}$$(5.9)

is obtained. Here, using the wave number $k_{0} = \sqrt{\varepsilon_{0}\mu_{0}}\omega$ of light propagating in vacuum, the wave equation for TE polarization is rewritten as

$$\begin{array}{l} {\frac{\partial^{2}E_{y}^{(l)}}{\partial z^{2}} + \frac{\partial^{2}E_{y}^{(l)}}{\partial x^{2}} = - k_{0}^{2}\varepsilon^{(l)}(x)E_{y}^{(l)}.} \end{array}$$(5.10)

Next, we represent the dielectric constant *ε*^((*l*))(*x*) by its Fourier series,

$$\begin{array}{l} {\varepsilon^{(l)}(x) = \sum\limits_{p}\varepsilon_{p}^{(l)}\exp(ipKx).} \end{array}$$(5.11)

Substituting Eqs. (4.31) and (5.11) into Eq. (5.10), we obtain

$$\begin{array}{ll} \ & {\sum\limits_{m}\frac{\partial^{2}S_{ym}^{(l)}(z)}{\partial z^{2}}\exp(ik_{xm}) =} \\ \ & {\sum\limits_{m}k_{xm}^{2}S_{ym}^{(l)}(z)\exp(ik_{xm}) - k_{0}^{2}\sum\limits_{p}\sum\limits_{m}\varepsilon_{m - p}^{(l)}S_{yp}^{(l)}(z)\exp(ik_{xm}).} \end{array}$$(5.12)

Therefore,

$$\begin{array}{l} {\frac{\partial^{2}S_{ym}^{(l)}(z)}{\partial z^{2}} = k_{xm}^{2}S_{ym}^{(l)}(z) - k_{0}^{2}\sum\limits_{p}\varepsilon_{m - p}^{(l)}S_{yp}^{(l)}(z).} \end{array}$$(5.13)

If written in matrix form, we obtain

$$\begin{array}{l} {\frac{\partial^{2}\mathbf{S}_{y}^{(l)}}{\partial z^{2}} = k_{0}^{2}\left( \mathbf{K}_{x}^{2} - \mathbf{E}^{(l)} \right)\mathbf{S}_{y}^{(l)},} \end{array}$$(5.14)

where **K**[*x*] is a diagonal matrix whose elements are *k*[*x**m*]/*k*[0]. Matrix **E**^((*l*)) is the Page 85Toeplitz one whose elements are *ε*[(*m* − *p*)]^((*l*)), i.e.

$$\begin{array}{l} {\mathbf{E}^{(l)} = \begin{bmatrix} \varepsilon_{0}^{(l)} & \varepsilon_{- 1}^{(l)} & \varepsilon_{- 2}^{(l)} & \ldots \\ \varepsilon_{1}^{(l)} & \varepsilon_{0}^{(l)} & \varepsilon_{- 1}^{(l)} & \ldots \\ \varepsilon_{2}^{(l)} & \varepsilon_{1}^{(l)} & \varepsilon_{0}^{(l)} & \ldots \\ \vdots & \vdots & \vdots & \ddots \end{bmatrix}.} \end{array}$$(5.15)

The solution of Eq. 5.14 is expressed as

$$\begin{array}{l} {S_{ym}^{(l)}(z) = \sum\limits_{j = 1}^{\infty}w_{mj}^{(l)}\left\lbrack u_{j}^{(l)}\exp(ik_{zj}^{(l)}z) + d_{j}^{(l)}\exp( - ik_{zj}^{(l)}z) \right\rbrack,} \end{array}$$(5.16)

where −[*k*[*z**j*]^((*l*))]² and *w*[*m**j*]^((*l*)) are the eigenvalue and the element of the eigenvector of matrix *k*[0]²(**K**[*x*]² − **E**^((*l*))). It is important to note that *j* does not correspond to the diffraction order, but simply to the order of the eigenvalues. The quantity *k*[*z**j*]^((*l*)) corresponds to the *z* component of the wave number and obtained by reversing the sign of the eigenvalue of matrix *k*[0]²(**K**[*x*]² − **E**^((*l*))) and taking its square root. If *k*[*z**j*]^((*l*)) is complex, we have to take the square root for which *I**m*[*k*[*z**j*]^((*l*))] ≥ 0. This means that we employ evanescent waves that decay exponentially. However, care must be taken in the actual calculation even when there is no imaginary part in the dielectric constant of the medium. In this case, all eigenvalues are real numbers. Therefore, their square roots are real or pure imaginary. However, even when the eigenvalues are real numbers (corresponding to propagating light), a slight imaginary part that is not zero may be included due to less calculation accuracy. As a result, the square root also contains non-zero imaginary parts. When determining the sign of the square root by using the sign of the imaginary part, which should be zero, a problem arises. The solution to this problem is to use the real part of the square root as well. In other words, the sign should be taken to be *R**e*[*k*[*z**j*]^((*l*))] + *I**m*[*k*[*z**j*]^((*l*))] ≥ 0. However, if the dielectric constant has an imaginary part, the above *I**m*[*k*[*z**j*]^((*l*))] ≥ 0 condition must be used.

The coefficients *u*[*j*]^((*l*)) and *d*[*j*]^((*l*)) are determined by the boundary conditions. The tangential component *H[x]* of the magnetic field is also necessary for the boundary conditions. Suppose that the magnetic field *H[x]* can be written as follows,

$$\begin{array}{l} {H_{x}^{(l)} = \left( \frac{\varepsilon_{0}}{\mu_{0}} \right)^{1/2}\sum\limits_{m}U_{xm}^{(l)}(z)\exp(ik_{xm}x).} \end{array}$$(5.17)

Substituting Eqs. (5.16) and (5.17) into Eq. (5.5),

$$\begin{array}{l} {U_{xm}^{(l)}(z) = \sum\limits_{j = 1}^{\infty}v_{mj}^{(l)}\left\lbrack u_{j}^{(l)}\exp(ik_{zj}^{(l)}z) - d_{j}^{(l)}\exp( - ik_{zj}^{(l)}z) \right\rbrack} \end{array}$$(5.18)

Page 86is obtained, where

$$\begin{array}{l} {v_{mj}^{(l)} = - \frac{1}{k_{0}}k_{zj}^{(l)}w_{mj}^{(l)}.} \end{array}$$(5.19)

In matrix form,

$$\begin{array}{l} {\mathbf{V}^{(l)} = - \frac{1}{k_{0}}\mathbf{W}^{(l)}\mathbf{Q}^{(l)},} \end{array}$$(5.20)

where **V**^((*l*)) and **W**^((*l*)) are matrices whose elements are *v*[*m**j*]^((*l*)) and *w*[*m**j*]^((*l*)), respectively, and **Q**^((*l*)) is a diagonal matrix whose elements are *k*[*z**j*]^((*l*)).

In matrix form, Eqs. (5.16) and (5.18) are

$$\begin{array}{l} {\mathbf{S}_{y}^{(l)}(z) = \mathbf{W}^{(l)}\begin{bmatrix} {\phi_{+}^{(l)}(z)} & {\phi_{-}^{(l)}(z)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix},} \end{array}$$(5.21)

and

$$\begin{array}{l} {\mathbf{U}_{x}^{(l)}(z) = \mathbf{V}^{(l)}\begin{bmatrix} {\phi_{+}^{(l)}(z)} & {- \phi_{-}^{(l)}(z)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix},} \end{array}$$(5.22)

respectively, where *ϕ*[±]^((*l*))(*z*) is a diagonal matrix whose elements are exp (±*i**k*[*z**j*]^((*l*))*z*). Equations (5.21) and (5.22) can be combined into one:

$$\begin{array}{l} {\begin{bmatrix} {\mathbf{S}_{y}^{(l)}(z)} \\ {\mathbf{U}_{x}^{(l)}(z)} \end{bmatrix} = \begin{bmatrix} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & {- \mathbf{V}^{(l)}} \end{bmatrix}\begin{bmatrix} {\phi_{+}^{(l)}(z)} & \mathbf{O} \\ \mathbf{O} & {\phi_{-}^{(l)}(z)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix},} \end{array}$$(5.23)

where **O** is zero matrix with all zero elements. Since the boundary condition between the layers *l* and *l* + 1 is given by

$$\begin{array}{l} {\begin{bmatrix} {\mathbf{S}_{y}^{(l + 1)}(0)} \\ {\mathbf{U}_{x}^{(l + 1)}(0)} \end{bmatrix} = \begin{bmatrix} {\mathbf{S}_{y}^{(l)}(h^{(l)})} \\ {\mathbf{U}_{x}^{(l)}(h^{(l)})} \end{bmatrix},} \end{array}$$(5.24)

therefore,

$$\begin{array}{l} {\begin{bmatrix} \mathbf{W}^{(l + 1)} & \mathbf{W}^{(l + 1)} \\ \mathbf{V}^{(l + 1)} & {- \mathbf{V}^{(l + 1)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & {- \mathbf{V}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-}^{(l)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix},} \end{array}$$(5.25)

where **Φ**[±]^((*l*)) = *ϕ*[±]^((*l*))(*h*^((*l*))). This is the final form of the boundary condition.

### 5.1.2 TM polarization

Let us consider the case of TM polarization. In this case, we only need to consider *H[y]*, the *y* component of the magnetic field. The magnetic field in the grating region can be written as follows:

$$\begin{array}{l} {H_{y}^{(l)} = \sum\limits_{m}U_{ym}^{(l)}(z)\exp(ik_{xm}x).} \end{array}$$(5.26)

Page 87Next, we consider the wave equation for TM polarization. From Eq. (5.7),

$$\begin{array}{l} {\frac{\partial H_{y}^{(l)}}{\partial z} = - i\omega\varepsilon_{0}\varepsilon(x)E_{x}^{(l)},} \end{array}$$(5.27)

$$\begin{array}{l} {\frac{\partial H_{y}^{(l)}}{\partial x} = i\omega\varepsilon_{0}\varepsilon(x)E_{z}^{(l)}} \end{array}$$(5.28)

are obtained. Also, from Eq. (5.4),

$$\begin{array}{l} {i\omega\mu_{0}H_{y}^{(l)} = \frac{\partial E_{x}^{(l)}}{\partial z} - \frac{\partial E_{z}^{(l)}}{\partial x}} \end{array}$$(5.29)

is obtained. Substituting the derivative with respect of *z* in Eq. (5.27) and the derivative for *x* in Eq. (5.28) into Eq. (5.29),

$$\begin{array}{l} {\frac{\partial^{2}H_{y}^{(l)}}{\partial z^{2}} = - \varepsilon^{(l)}(x)\left\{ k_{0}^{2}H_{y}^{(l)} + \frac{\partial}{\partial x}\left\lbrack \frac{1}{\varepsilon^{(l)}(x)}\frac{\partial H_{y}^{(l)}}{\partial x} \right\rbrack \right\},} \end{array}$$(5.30)

then,

$$\begin{array}{l} {\frac{1}{\varepsilon^{(l)}(x)}\frac{\partial^{2}H_{y}^{(l)}}{\partial z^{2}} = - k_{0}^{2}H_{y}^{(l)} - \frac{\partial}{\partial x}\left\lbrack \frac{1}{\varepsilon^{(l)}(x)}\frac{\partial H_{y}^{(l)}}{\partial x} \right\rbrack} \end{array}$$(5.31)

is obtained. This is the wave equation for TM polarization.

Next, we express the inverse of the dielectric constant with the Fourier series,

$$\begin{array}{l} {\frac{1}{\varepsilon^{(l)}(x)} = \sum\limits_{p}{\widetilde{\varepsilon}}_{p}^{(l)}\exp(ipKx).} \end{array}$$(5.32)

Substituting Eqs. (5.26) and (5.32) into Eq. (5.31),

$$\begin{array}{ll} \ & {\sum\limits_{p}\sum\limits_{m}{\widetilde{\varepsilon}}_{m - p}^{(l)}\frac{\partial^{2}U_{yp}^{(l)}(z)}{\partial z^{2}}\exp(ik_{xm}x)} \\ \ & {= - k_{0}^{2}\sum\limits_{m}U_{ym}^{(l)}(z)\exp(ik_{xm}x) - \frac{\partial}{\partial x}\left\lbrack \sum\limits_{p}\sum\limits_{m}{\widetilde{\varepsilon}}_{m - p}^{(l)}ik_{xp}U_{yp}^{(l)}(z)\exp(ik_{xm}x) \right\rbrack} \end{array}$$(5.33)

is obtained. Performing the differentiation of the second term of the right-hand side of Eq. (5.33) with respect to *x* yields

$$\begin{array}{ll} \ & {\sum\limits_{p}\sum\limits_{m}{\widetilde{\varepsilon}}_{m - p}^{(l)}\frac{\partial^{2}U_{yp}^{(l)}(z)}{\partial z^{2}}\exp(ik_{xm}x)} \\ \ & {= - k_{0}^{2}\sum\limits_{m}U_{ym}^{(l)}(z)\exp(ik_{xm}x) + \sum\limits_{p}\sum\limits_{m}{\widetilde{\varepsilon}}_{m - p}^{(l)}k_{xp}k_{xm}U_{yp}^{(l)}(z)\exp(ik_{xm}x).} \end{array}$$(5.34)

Page 88Therefore,

$$\begin{array}{l} {\sum\limits_{p}{\widetilde{\varepsilon}}_{m - p}^{(l)}\frac{\partial^{2}U_{yp}^{(l)}(z)}{\partial z^{2}} = \sum\limits_{p}{\widetilde{\varepsilon}}_{m - p}^{(l)}k_{xp}k_{xm}U_{yp}^{(l)}(z) - k_{0}^{2}U_{ym}^{(l)}(z)} \end{array}$$(5.35)

is obtained. In matrix form, this yields

$$\begin{array}{l} {\frac{\partial^{2}\mathbf{U}_{y}^{(l)}}{\partial z^{2}} = k_{0}^{2}{\mathbf{A}^{(l)}}^{- 1}\left( \mathbf{K}_{x}\mathbf{A}^{(l)}\mathbf{K}_{x} - \mathbf{I} \right)\mathbf{U}_{y}^{(l)},} \end{array}$$(5.36)

where **A**^((*l*)) is the Toeplitz matrix of *ε̃*[*p*]^((*l*)) and **I** is the identity matrix. On the other hand, if we start the Fourier series representation from Eq. (5.30), we obtain

$$\begin{array}{l} {\frac{\partial^{2}\mathbf{U}_{y}^{(l)}}{\partial z^{2}} = k_{0}^{2}\mathbf{E}^{(l)}\left( \mathbf{K}_{x}\mathbf{A}^{(l)}\mathbf{K}_{x} - \mathbf{I} \right)\mathbf{U}_{y}^{(l)},} \end{array}$$(5.37)

which is different form from Eq. (5.36).

Moharam stated that **A**^((*l*)) in parentheses on the right-hand side of Eq. (5.36) is better replaced by **E**^((*l*))^(−1) in a private communication with Li [[23](#ref01.xhtml_refbib_23)]. Indeed, Moharam et al. [[24](#ref01.xhtml_refbib_24)] employed the following equation:

$$\begin{array}{l} {\frac{\partial^{2}\mathbf{U}_{y}^{(l)}}{\partial z^{2}} = k_{0}^{2}\mathbf{E}^{(l)}\left( \mathbf{K}_{x}{\mathbf{E}^{(l)}}^{- 1}\mathbf{K}_{x} - \mathbf{I} \right)\mathbf{U}_{y}^{(l)}.} \end{array}$$(5.38)

However, the reason is not stated. Even if this formula was used, the problem remained. The convergence was slower in the case of TM polarization in a metallic grating than in the case of TE polarization [[22](#ref01.xhtml_refbib_22), [23](#ref01.xhtml_refbib_23)].

Later, Granet and Guizal [[25](#ref01.xhtml_refbib_25)] and Lalanne [[26](#ref01.xhtml_refbib_26)] found that a better result could be obtained by replacing **A**^((*l*)) in the parentheses in Eq. (5.36) by **E**^((*l*))^(−1). In other words,

$$\begin{array}{l} {\frac{\partial^{2}\mathbf{U}_{y}^{(l)}}{\partial z^{2}} = k_{0}^{2}{\mathbf{A}^{(l)}}^{- 1}\left( \mathbf{K}_{x}{\mathbf{E}^{(l)}}^{- 1}\mathbf{K}_{x} - \mathbf{I} \right)\mathbf{U}_{y}^{(l)}.} \end{array}$$(5.39)

By using this equation, the convergence of the solution can be obtained for TM polarization in the same order as for TE polarization. However, this equation was obtained empirically, and no mathematical evidence for it was given. Subsequently, Li [[27](#ref01.xhtml_refbib_27)] showed the basis of Eq. (5.39). The details are discussed in the next section. On the other hand, if the layer thickness is very thin compared to the wavelength, the convergence of Eq. (5.37) is faster [[28](#ref01.xhtml_refbib_28)]. The reason for this is discussed in detail by Popov et al. [[29](#ref01.xhtml_refbib_29)].

The solution to Eq. (5.39) is expressed as

$$\begin{array}{l} {U_{ym}^{(l)}(z) = \sum\limits_{j = 1}^{\infty}w_{mj}^{(l)}\left\lbrack u_{j}^{(l)}\exp(ik_{zj}^{(l)}z) + d_{j}^{(l)}\exp( - ik_{zj}^{(l)}z) \right\rbrack,} \end{array}$$(5.40)

Page 89where −[*k*[*z**j*]^((*l*))]² and *w*[*m**j*]^((*l*)) are the eigenvalue and the element of the eigenvector of matrix *k*[0]²**A**^((*l*))^(−1)(**K**[*x*]**E**^((*l*))^(−1)**K**[*x*] − **I**). Here, *I**m*[*k*[*z**j*]^((*l*))] ≥ 0 must be satisfied.

Next, let us consider the boundary conditions between the layers. Suppose that the tangent component *E[x]* of the electric field in the grating region can be written as the following form.

$$\begin{array}{l} {E_{x}^{(l)} = \left( \frac{\mu_{0}}{\varepsilon_{0}} \right)^{1/2}\sum\limits_{m}S_{xj}^{(l)}(z)\exp(ik_{xm}x).} \end{array}$$(5.41)

Substituting Eqs. (5.26), (5.32), and (5.41) into Eq. (5.27) and rearranging, we obtain

$$\begin{array}{l} {\sum\limits_{m}S_{xm}^{(l)}(z)\exp(ik_{xm}x) = \frac{1}{ik_{0}}\sum\limits_{p}\sum\limits_{m}{\widetilde{\varepsilon}}_{m - p}^{(l)}\frac{\partial U_{yp}^{(l)}(z)}{\partial z}\exp(ik_{xm}x),} \end{array}$$(5.42)

and then

$$\begin{array}{l} {S_{xm}^{(l)}(z) = \frac{1}{ik_{0}}\sum\limits_{p}{\widetilde{\varepsilon}}_{m - p}^{(l)}\frac{\partial U_{yp}^{(l)}(z)}{\partial z}.} \end{array}$$(5.43)

Substituting Eq. (5.40) into this equation yields

$$\begin{array}{l} {S_{xm}^{(l)}(z) = \frac{1}{k_{0}}\sum\limits_{p}{\widetilde{\varepsilon}}_{m - p}^{(l)}\sum\limits_{j = 1}^{\infty}k_{zj}^{(l)}w_{pj}^{(l)}\left\lbrack u_{j}^{(l)}\exp(ik_{zj}^{(l)}z) - d_{j}^{(l)}\exp( - ik_{zj}^{(l)}z) \right\rbrack} \end{array}$$(5.44)

$$\begin{array}{l} {S_{xm}^{(l)}(z) = \sum\limits_{j = 1}^{\infty}v_{mj}^{(l)}\left\lbrack u_{j}^{(l)}\exp(ik_{zj}^{(l)}z) - d_{j}^{(l)}\exp( - ik_{zj}^{(l)}z) \right\rbrack,} \end{array}$$(5.45)

where

$$\begin{array}{l} {v_{mj}^{(l)} = \frac{1}{k_{0}}\sum\limits_{p}{\widetilde{\varepsilon}}_{m - p}^{(l)}k_{zj}^{(l)}w_{pj}^{(l)}.} \end{array}$$(5.46)

In a matrix form,

$$\begin{array}{l} {\mathbf{V}^{(l)} = \frac{1}{k_{0}}\mathbf{A}^{(l)}\mathbf{Q}^{(l)}\mathbf{W}^{(l)}.} \end{array}$$(5.47)

Combining Eqs. (5.40) and (5.45) into a matrix form, we obtain

$$\begin{array}{l} {\begin{bmatrix} \mathbf{U}_{y}^{(l)} \\ \mathbf{S}_{x}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & {- \mathbf{V}^{(l)}} \end{bmatrix}\begin{bmatrix} {\phi_{+}^{(l)}(z)} & \mathbf{O} \\ \mathbf{O} & {\phi_{-}^{(l)}(z)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix}.} \end{array}$$(5.48)

Using this equation, the boundary condition at the interface between layer *l* and layer *l* + 1 is given by

$$\begin{array}{l} {\left\lbrack \!\!\begin{matrix} \mathbf{W}^{(l + 1)} & \mathbf{W}^{(l + 1)} \\ \mathbf{V}^{(l + 1)} & {- \mathbf{V}^{(l + 1)}} \end{matrix}\!\! \right\rbrack\left\lbrack \!\!\begin{matrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{matrix}\!\! \right\rbrack = \left\lbrack \!\!\begin{matrix} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & {- \mathbf{V}^{(l)}} \end{matrix}\!\! \right\rbrack\left\lbrack \!\!\begin{matrix} \Phi_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \Phi_{-}^{(l)} \end{matrix}\!\! \right\rbrack\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix}.} \end{array}$$(5.49)

Page 90The form of this equation is the same as in Eq. (5.25). Note, however, that the order of **U** and **S** is switched compared to the case of TE polarization.

In addition, the component of the electric field in the *z*-direction is also obtained. This component can be written in the same way as follows

$$\begin{array}{l} {E_{z}^{(l)} = \left( \frac{\mu_{0}}{\varepsilon_{0}} \right)^{1/2}\sum\limits_{m}S_{zm}^{(l)}(z)\exp(ik_{xm}x).} \end{array}$$(5.50)

Substituting Eq. (5.50) into Eq. (5.28), we obtain

$$\begin{array}{l} {\sum\limits_{m}S_{zm}^{(l)}(z)\exp(ik_{xm}x) = - \frac{1}{k_{0}}\sum\limits_{p}\sum\limits_{m}{\widetilde{\varepsilon}}_{m - p}^{(l)}k_{xp}U_{yp}^{(l)}(z)\exp(ik_{xm}x),} \end{array}$$(5.51)

and then

$$\begin{array}{l} {S_{zm}^{(l)}(z) = \sum\limits_{p}{\widetilde{\varepsilon}}_{m - p}^{(l)}k_{xp}U_{yp}^{(l)}(z).} \end{array}$$(5.52)

### 5.1.3 Correct Fourier series

The basis for Eq. (5.39) is given by Li [[27](#ref01.xhtml_refbib_27)]. The problem is to find the correct Fourier series of a periodic function *h*(*x*) given by the product of two periodic functions *f*(*s*) and *g*(*x*),

$$\begin{array}{l} {h(x) = f(x)g(x).} \end{array}$$(5.53)

Let *f[m]* and *g[m]* be the Fourier coefficients of *f*(*x*) and *g*(*x*). The Fourier coefficient *h[m]* of *h*(*x*) is generally expressed as follows using Laurent's rule, the Fourier series version of the convolution theorem. The Fourier coefficient, *h[m]* is given by

$$\begin{array}{l} {h_{n} = \sum\limits_{m = - \infty}^{\infty}f_{m - n}g_{m} = \sum\limits_{m = - \infty}^{\infty}g_{m - n}f_{m}.} \end{array}$$(5.54)

This formula always gives the correct result when the series continues infinitely long. However, in actual calculations, *m* must be truncated at a finite value. If *f*(*x*) and *g*(*x*) are both piecewise continuous periodic functions and the positions of the discontinuity points do not coincide,

$$\begin{array}{l} {h_{n} = \sum\limits_{m = - M}^{M}f_{m - n}g_{m}} \end{array}$$(5.55)

is correct.

The problem arises when *f*(*x*) and *g*(*x*) are discontinuous at the same location. In this case, there is generally no correct way to express the coefficients [[27](#ref01.xhtml_refbib_27)]. However, there is a special case in the RCWA method where *f*(*x*) and *g*(*x*) are discontinuous at the same location, but the product *h*(*x*) = *f*(*x*)*g*(*x*) is continuous. In this case, Eq. (5.55) is not the correct Page 91answer. An easy-to-understand example is given by Nevière and Popov [[30](#ref01.xhtml_refbib_30)]. As shown in [Figure 5.2](#chapter5.xhtml_fig5_2), we consider two functions

$$\begin{array}{l} {f(x) = \left\{ \begin{matrix} 0.5 & {( - d/2 \leq x < 0)} \\ 2 & {(0 \leq x < d/2)} \end{matrix} \right.} \end{array}$$(5.56)

and

$$\begin{array}{l} {g(x) = \left\{ \begin{matrix} 2 & {( - d/2 \leq x < 0)} \\ 0.5 & {(0 \leq x < d/2)} \end{matrix} \right..} \end{array}$$(5.57)

![Three piecewise constant functions f of x, h of x, and g of x are represented over the x axis from minus d over 2 to d over 2\. f of x equals 0.5 from 0 to d over 2\. h of x equals 1 from minus d over 2 to d over 2\. g of x equals 2 from minus d over 2 to 0\. Each function is represented by a horizontal segment with a labeled value. Vertical dashed lines mark the boundaries.](images/fig5_2.jpg)

Figure 5.2 Pairs of functions that are discontinuous at the same location but whose products are continuous. [⏎](#chapter5.xhtml_b5fig5_2)

In this case, the product of the two functions, *h*(*x*) = *f*(*x*)*g*(*x*) = 1 are continuous in the whole region. The zeroth order terms of the Fourier coefficients are both

$$\begin{array}{l} {f_{0} = g_{0} = 1.25.} \end{array}$$(5.58)

Therefore, the product of the two functions is

$$\begin{array}{l} {f_{0}g_{0} = 1.5625.} \end{array}$$(5.59)

On the other hand,

$$\begin{array}{l} {h_{0} = \lbrack fg\rbrack_{0} = 1.} \end{array}$$(5.60)

So, the series truncated at the zeroth order would result in a large error. On the other hand, taking the inverse of *f*(*x*), which is equal to *g*(*x*), and computing the Fourier series, we obtain

$$\begin{array}{l} {\left\lbrack \frac{1}{f} \right\rbrack_{0} = 1.25.} \end{array}$$(5.61)

Furthermore, using the inverse of this, we obtain

$$\begin{array}{l} {\left\lbrack \frac{1}{f} \right\rbrack_{0}^{- 1}g_{0} = 1,} \end{array}$$(5.62)

which agrees with *h*[0].

Page 92As can be seen by analogy from the above, if *f*(*x*) and *g*(*x*) are discontinuous at the same location but their product is continuous, the correct Fourier series representation is given by [[27](#ref01.xhtml_refbib_27)]

$$\begin{array}{l} {h_{n} = \sum\limits_{m = - M}^{M}\left\lbrack \frac{1}{f} \right\rbrack_{n - m}^{- 1}g_{m}.} \end{array}$$(5.63)

Now, let us look at where the product of two such complementary functions appears in the eigenequations in the case of TM polarization. One is *ε**E*[*x*] in Eq. (5.27). This corresponds to *D[x]* and is continuous in the *x*-direction. The other is (1/*ε*)(∂*H*[*y*]/∂*x*) in Eq. (5.30). This corresponds to *E[z]*, which is also continuous in the *x*-direction, as shown in Eq. (5.28). The result of the Fourier series representation, taking these considerations into account, is Eq. (5.39).

## 5.2 S (scattering) matrix method

Using the boundary conditions in Eqs. (5.25) and (5.49), the T (transmission) matrix method, as in the case of multilayers, provides the relationship between incident light, reflected diffracted light, and transmitted diffracted light. However, although this is mathematically correct, when actual calculations are performed, problems of instability may occur when the grating grooves (the thickness of layers) are deep. This is due to the presence of an exponentially increasing evanescent field in the calculation. The S (scattering) matrix method [[27](#ref01.xhtml_refbib_27), [31](#ref01.xhtml_refbib_31)] handles only exponentially decaying evanescent waves, and thus does not cause such instability. Another stable method using Enhanced Transmittance Matrix was proposed by Moharam et al. [[32](#ref01.xhtml_refbib_32)]. Here, the S matrix method is described.

### 5.2.1 T matrix, S matrix, and R matrix

The typical matrices representing the response of the system (4-terminal circuit) shown in [Figure 5.3](#chapter5.xhtml_fig5_3) are the T matrix and the S matrix. The T matrix, Page 93**T** is defined by

$$\begin{array}{l} {\begin{bmatrix} a_{2} \\ b_{2} \end{bmatrix} = \mathbf{T}\begin{bmatrix} a_{1} \\ b_{1} \end{bmatrix}.} \end{array}$$(5.64)

![A rectangular block has four arrows. Arrow a 1 enters from the left top and a 2 exits from the right top. Arrow b 1 enters from the right bottom and b 2 exits from the left bottom. Arrows represent input and output signal.](images/fig5_3.jpg)

Figure 5.3 Response of the system (four-terminal circuits). [⏎](#chapter5.xhtml_b5fig5_3)

This equation is easy to understand if we consider the left side of [Figure 5.3](#chapter5.xhtml_fig5_3) as input and the right side as output. However, it is difficult to understand if we consider the direction of the arrows. On the other hand, the S matrix, **S** is defined as

$$\begin{array}{l} {\begin{bmatrix} a_{2} \\ b_{1} \end{bmatrix} = \mathbf{S}\begin{bmatrix} a_{1} \\ b_{2} \end{bmatrix}.} \end{array}$$(5.65)

The arrow pointing toward the system is the input and the arrow pointing away from it is the output. This is a physical image that is easy to understand. In fact, the elements of the S matrix are written as

$$\begin{array}{l} {\begin{bmatrix} a_{2} \\ b_{1} \end{bmatrix} = \begin{bmatrix} t_{21} & r_{22} \\ r_{11} & t_{12} \end{bmatrix}\begin{bmatrix} a_{1} \\ b_{2} \end{bmatrix},} \end{array}$$(5.66)

where *t* corresponds to the transmission coefficient and *r* corresponds to the reflection coefficient. In actual systems, inputs and outputs are often vectors rather than scalars. In such cases, *t* is the transmission matrix and *r* is the reflection matrix.

Incidentally, in Li's early paper on the RCWA method [[33](#ref01.xhtml_refbib_33)], he mistakenly wrote “R matrix” when he should have written “S matrix”. The R matrix is the reactance matrix, which gives the relation between *E* and *H* as in the following equation [[27](#ref01.xhtml_refbib_27)]

$$\begin{array}{l} {\begin{bmatrix} E_{1} \\ E_{2} \end{bmatrix} = \mathbf{R}\begin{bmatrix} H_{1} \\ H_{2} \end{bmatrix}.} \end{array}$$(5.67)

### 5.2.2 S matrix method

As shown in the early section, the T matrix of the entire system can be easily obtained by multiplying the T matrices of adjacent layers. In the S matrix method, however, the S matrix of the entire system is not so easily obtained. The S matrix of the entire system must be obtained using the following recurrence relation.

The S matrix from layer 0 to layer *l*, which is denoted by **S**^(0 ⇌ *l*), is defined as

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(0)} \end{bmatrix} = \mathbf{S}^{0\rightleftharpoons l}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{0\rightleftharpoons l} & \mathbf{R}_{ud}^{0\rightleftharpoons l} \\ \mathbf{R}_{du}^{0\rightleftharpoons l} & \mathbf{T}_{dd}^{0\rightleftharpoons l} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(l)} \end{bmatrix}.} \end{array}$$(5.68)

Similarly, the S matrix from layer 0 to layer *l* + 1, **S**^(0 ⇌ *l* + 1), is defined as

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(0)} \end{bmatrix} = \mathbf{S}^{0\rightleftharpoons l + 1}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{0\rightleftharpoons l + 1} & \mathbf{R}_{ud}^{0\rightleftharpoons l + 1} \\ \mathbf{R}_{du}^{0\rightleftharpoons l + 1} & \mathbf{T}_{dd}^{0\rightleftharpoons l + 1} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}.} \end{array}$$(5.69)

The problem is to find the recursive equation that leads from **S**^(0 ⇌ *l*) to **S**^(0 ⇌ *l* + 1), in other words, **T**[*u**u*]^(0 ⇌ *l* + 1), **R**[*u**d*]^(0 ⇌ *l* + 1), **R**[*d**u*]^(0 ⇌ *l* + 1), and **T**[*d**d*]^(0 ⇌ *l* + 1) by **T**[*u**u*]^(0 ⇌ *l*), **R**[*u**d*]^(0 ⇌ *l*), **R**[*d**u*]^(0 ⇌ *l*), Page 94and **T**[*d**d*]^(0 ⇌ *l*). To solve this problem, we introduce two new S matrices for two adjacent layers. One is the interface S matrix, **s**^((*l*)), defined by (see [Figure 5.4](#chapter5.xhtml_fig5_4)).

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ {\widetilde{\mathbf{d}}}^{(l)} \end{bmatrix} = \mathbf{s}^{(l)}\begin{bmatrix} {\widetilde{\mathbf{u}}}^{(l)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix},} \end{array}$$(5.70)

where ${\widetilde{\mathbf{u}}}^{(l)}$ and ${\widetilde{\mathbf{d}}}^{(l)}$ are coefficient vectors defined at the location of the upper interface of layer *l*. The relationship between $\widetilde{\mathbf{u}}$ and $\widetilde{\mathbf{d}}$ is as follows, using the matrix representing propagation in the layer

$$\begin{array}{l} {\begin{bmatrix} {\widetilde{\mathbf{u}}}^{(l)} \\ {\widetilde{\mathbf{d}}}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-}^{(l)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix}.} \end{array}$$(5.71)

![A vertical z axis divides three layers labeled l minus 1, l, and l plus 1\. Arrows represent vectors u and d with tilde and superscript notations. In layer l, arrows u and d point outward, while tilded vectors point inward. In adjacent layers, arrows alternate directions. All vectors originate near layer boundaries.](images/fig5_4.jpg)

Figure 5.4 Definition of each coefficient vector used in the interface S matrix and the interface T matrix. [⏎](#chapter5.xhtml_b5fig5_4)

The other is the layer S matrix, ${\widetilde{\mathbf{s}}}^{(l)}$, defined by

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l)} \end{bmatrix} = {\widetilde{\mathbf{s}}}^{(l)}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} {\widetilde{\mathbf{t}}}_{uu}^{(l)} & {\widetilde{\mathbf{r}}}_{ud}^{(l)} \\ {\widetilde{\mathbf{r}}}_{du}^{(l)} & {\widetilde{\mathbf{t}}}_{dd}^{(l)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}.} \end{array}$$(5.72)

Substituting Eq. (5.71) into Eq. (5.70), we obtain

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ {\mathbf{\Phi}_{-}^{(l)}\mathbf{d}^{(l)}} \end{bmatrix} = \mathbf{s}^{(l)}\begin{bmatrix} {\mathbf{\Phi}_{+}^{(l)}\mathbf{u}^{(l)}} \\ \mathbf{d}^{(l + 1)} \end{bmatrix},} \end{array}$$(5.73)

$$\begin{array}{l} {\begin{bmatrix} \mathbf{I} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-}^{(l)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l)} \end{bmatrix} = \mathbf{s}^{(l)}\begin{bmatrix} \mathbf{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \mathbf{I} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix},} \end{array}$$(5.74)

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{I} & \mathbf{O} \\ \mathbf{O} & {\mathbf{\Phi}_{-}^{(l)}}^{- 1} \end{bmatrix}\mathbf{s}^{(l)}\begin{bmatrix} \mathbf{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \mathbf{I} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}.} \end{array}$$(5.75)

Then, the following relation

$$\begin{array}{l} {{\widetilde{s}}^{(l)} = \begin{bmatrix} \mathbf{I} & \mathbf{O} \\ \mathbf{O} & {\mathbf{\Phi}_{-}^{(l)}}^{- 1} \end{bmatrix}\mathbf{s}^{(l)}\begin{bmatrix} \mathbf{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \mathbf{I} \end{bmatrix}} \end{array}$$(5.76)

is obtained.

Page 95Next, we express the interface S matrix using the interface T matrix, which is defined as (see [Figure 5.4](#chapter5.xhtml_fig5_4)),

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} \mathbf{t}_{uu}^{(l)} & \mathbf{t}_{ud}^{(l)} \\ \mathbf{t}_{du}^{(l)} & \mathbf{t}_{dd}^{(l)} \end{bmatrix}\begin{bmatrix} {\widetilde{\mathbf{u}}}^{(l)} \\ {\widetilde{\mathbf{d}}}^{(l)} \end{bmatrix}.} \end{array}$$(5.77)

From this equation,

$$\begin{array}{l} {\mathbf{u}^{(l + 1)} = \mathbf{t}_{uu}^{(l)}{\widetilde{\mathbf{u}}}^{(l)} + \mathbf{t}_{ud}^{(l)}{\widetilde{\mathbf{d}}}^{(l)}} \end{array}$$(5.78)

and

$$\begin{array}{l} {\mathbf{d}^{(l + 1)} = \mathbf{t}_{du}^{(l)}{\widetilde{\mathbf{u}}}^{(l)} + \mathbf{t}_{dd}^{(l)}{\widetilde{\mathbf{d}}}^{(l)}} \end{array}$$(5.79)

are obtained. Then, we obtain

$$\begin{array}{l} {\mathbf{u}^{(l + 1)} - \mathbf{t}_{uu}^{(l)}{\widetilde{\mathbf{u}}}^{(l)} = \mathbf{t}_{ud}^{(l)}{\widetilde{\mathbf{d}}}^{(l)},} \end{array}$$(5.80)

$$\begin{array}{l} {- \mathbf{t}_{dd}^{(l)}{\widetilde{\mathbf{d}}}^{(l)} = \mathbf{t}_{du}^{(l)}{\widetilde{\mathbf{u}}}^{(l)} - \mathbf{d}^{(l + 1)},} \end{array}$$(5.81)

$$\begin{array}{l} {\begin{bmatrix} \mathbf{I} & {- \mathbf{t}_{ud}^{(l)}} \\ \mathbf{O} & {- \mathbf{t}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ {\widetilde{\mathbf{d}}}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{t}_{uu}^{(l)} & \mathbf{O} \\ \mathbf{t}_{du}^{(l)} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} {\widetilde{\mathbf{u}}}^{(l)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix},} \end{array}$$(5.82)

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ {\widetilde{\mathbf{d}}}^{(l)} \end{bmatrix} = \begin{bmatrix} {\mathbf{t}_{uu}^{(l)} - \mathbf{t}_{ud}^{(l)}{\mathbf{t}^{(l)}}_{dd}^{- 1}\mathbf{t}_{du}^{(l)}} & {\mathbf{t}_{ud}^{(l)}{\mathbf{t}t^{(l)}}_{dd}^{- 1}} \\ {- {\mathbf{t}^{(l)}}_{dd}^{- 1}\mathbf{t}_{du}^{(l)}} & {\mathbf{t}^{(l)}}_{dd}^{- 1} \end{bmatrix}\begin{bmatrix} {\widetilde{\mathbf{u}}}^{(l)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}.} \end{array}$$(5.83)

As a result,

$$\begin{array}{l} {\mathbf{s}^{(l)} = \begin{bmatrix} {\mathbf{t}_{uu}^{(l)} - \mathbf{t}_{ud}^{(l)}{\mathbf{t}_{dd}^{(l)}}^{- 1}\mathbf{t}_{du}^{(l)}} & {\mathbf{t}_{ud}^{(l)}{\mathbf{t}_{dd}^{(l)}}^{- 1}} \\ {- {\mathbf{t}^{(l)}}_{dd}^{- 1}\mathbf{t}_{du}^{(l)}} & {\mathbf{t}^{(l)}}_{dd}^{- 1} \end{bmatrix}} \end{array}$$(5.84)

is obtained.

We now return to the first problem. Transforming Eq. (5.72), we obtain

$$\begin{array}{l} {\begin{bmatrix} \mathbf{I} & {- {\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ \mathbf{O} & {- {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} {\widetilde{\mathbf{t}}}_{uu}^{(l)} & \mathbf{O} \\ {\widetilde{\mathbf{r}}}_{du}^{(l)} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix}.} \end{array}$$(5.85)

Similarly, from Eq. (5.68)

$$\begin{array}{l} {\begin{bmatrix} \mathbf{I} & {- \mathbf{R}_{ud}^{0\rightleftharpoons l}} \\ \mathbf{O} & {- \mathbf{T}_{dd}^{0\rightleftharpoons l}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{0\rightleftharpoons l} & \mathbf{O} \\ \mathbf{R}_{du}^{0\rightleftharpoons l} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(0)} \end{bmatrix}} \end{array}$$(5.86)

is obtained. From these two equations, we obtain

$$\begin{array}{ll} \ & {\begin{bmatrix} {\widetilde{\mathbf{t}}}_{uu}^{(l)} & \mathbf{O} \\ {\widetilde{\mathbf{r}}}_{du}^{(l)} & {- \mathbf{I}} \end{bmatrix}^{- 1}\begin{bmatrix} \mathbf{I} & {- {\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ \mathbf{O} & {- {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} \mathbf{I} & {- \mathbf{R}_{ud}^{0\rightleftharpoons l}} \\ \mathbf{O} & {- \mathbf{T}_{dd}^{0\rightleftharpoons l}} \end{bmatrix}^{- 1}\begin{bmatrix} \mathbf{T}_{uu}^{0\rightleftharpoons l} & \mathbf{O} \\ \mathbf{R}_{du}^{0\rightleftharpoons l} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(0)} \end{bmatrix}.} \end{array}$$(5.87)

Page 96Using the following relationship,

$$\begin{array}{l} {\begin{bmatrix} \mathbf{A} & \mathbf{O} \\ \mathbf{B} & {- \mathbf{I}} \end{bmatrix}^{- 1} = \begin{bmatrix} \mathbf{A}^{- 1} & \mathbf{O} \\ {\mathbf{B}\mathbf{A}^{- 1}} & {- \mathbf{I}} \end{bmatrix},} \end{array}$$(5.88)

the left-hand side of Eq. (5.87) is

$$\begin{array}{ll} \ & {\begin{bmatrix} {\widetilde{\mathbf{t}}}_{uu}^{(l)} & \mathbf{O} \\ {\widetilde{\mathbf{r}}}_{du}^{(l)} & {- \mathbf{I}} \end{bmatrix}^{- 1}\begin{bmatrix} \mathbf{I} & {- {\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ \mathbf{O} & {- {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} {\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & 0 \\ {{\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- 1} \end{bmatrix}^{- 1}\begin{bmatrix} \mathbf{I} & {- {\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ \mathbf{O} & {- {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} {\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- \lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ {{\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- {\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)} + {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}.} \end{array}$$(5.89)

Similarly using the following relation,

$$\begin{array}{l} {\begin{bmatrix} \mathbf{I} & {- \mathbf{A}} \\ \mathbf{O} & {- \mathbf{B}} \end{bmatrix}^{- 1} = \begin{bmatrix} \mathbf{I} & \mathbf{O} \\ {\mathbf{A}\mathbf{B}^{- 1}} & {- \mathbf{B}^{- 1}} \end{bmatrix},} \end{array}$$(5.90)

the right-hand side of Eq. (5.87) becomes

$$\begin{array}{ll} \ & {\begin{bmatrix} \mathbf{I} & {- \mathbf{R}_{ud}^{0\rightleftharpoons l}} \\ \mathbf{O} & {- \mathbf{T}_{dd}^{0\rightleftharpoons l}} \end{bmatrix}^{- 1}\begin{bmatrix} \mathbf{T}_{uu}^{0\rightleftharpoons l} & \mathbf{O} \\ \mathbf{R}_{du}^{0\rightleftharpoons l} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(0)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} \mathbf{I} & {- \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \\ \mathbf{O} & {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \end{bmatrix}^{- 1}\begin{bmatrix} \mathbf{T}_{uu}^{0\rightleftharpoons l} & \mathbf{O} \\ \mathbf{R}_{du}^{0\rightleftharpoons l} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(0)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} {\mathbf{T}_{uu}^{0\rightleftharpoons l} - \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {\mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \\ {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(0)} \end{bmatrix}.} \end{array}$$(5.91)

Therefore, the following equation,

$$\begin{array}{ll} \ & {\begin{bmatrix} {\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- \lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ {{\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- {\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)} + {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} {\mathbf{T}_{uu}^{0\rightleftharpoons l} - \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {\mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \\ {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(0)} \end{bmatrix}} \end{array}$$(5.92)

is obtained. Rearranging the elements yields

$$\begin{array}{ll} \ & {\begin{bmatrix} {\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \\ {{\widetilde{\mathbf{r}}}_{du}^{(l)}{\widetilde{\mathbf{t}}}_{uu}^{(l) - 1}} & {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \end{bmatrix}\begin{bmatrix} u^{(l + 1)} \\ \mathbf{d}^{(0)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} {\mathbf{T}_{uu}^{0\rightleftharpoons l} - \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {{\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)} - {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \end{array}$$(5.93)

Page 97and finally

$$\begin{array}{ll} \ & {\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(0)} \end{bmatrix} = \begin{bmatrix} {\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \\ {{\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}} & {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \end{bmatrix}^{- 1}} \\ \ & {\times \begin{bmatrix} {\mathbf{T}_{uu}^{0\rightleftharpoons l} - \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}} & {{\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{ud}^{(l)} - {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(0)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \end{array}$$(5.94)

is obtained. The inverse of the block matrix is given by

$$\begin{array}{l} {\begin{bmatrix} \mathbf{A} & \mathbf{B} \\ \mathbf{C} & \mathbf{D} \end{bmatrix}^{- 1} = \begin{bmatrix} {\mathbf{A}^{- 1} + \mathbf{A}^{- 1}\mathbf{B}\mathbf{S}^{- 1}\mathbf{C}\mathbf{A}^{- 1}} & {- \mathbf{A}^{- 1}\mathbf{B}\mathbf{S}^{- 1}} \\ {- \mathbf{S}^{- 1}\mathbf{C}\mathbf{A}^{- 1}} & \mathbf{S}^{- 1} \end{bmatrix},} \end{array}$$(5.95)

where **S** = **D** − **C****A**^(−1)**B**, and the whole matrix and submatrices **A** and **D** must be square matrices. Using this relationship we obtain

$$\begin{array}{ll} \ & \begin{bmatrix} {\widetilde{\mathbf{t}}}_{uu}^{(l) - 1} & {- \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \\ {{\widetilde{\mathbf{r}}}_{du}^{(l)}{\widetilde{\mathbf{t}}}_{uu}^{(l) - 1}} & {- (\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}} \end{bmatrix}^{- 1} \\ \ & {= \begin{bmatrix} {{\widetilde{\mathbf{t}}}_{uu}^{(l)} + {\widetilde{\mathbf{t}}}_{uu}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{du}^{(l)}} & {- {\widetilde{\mathbf{t}}}_{uu}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}} \\ {\mathbf{T}_{dd}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{du}^{(l)}} & {- \mathbf{T}_{dd}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}} \end{bmatrix}.} \end{array}$$(5.96)

The element of the first row and first column of the product of the matrices on the right-hand side of Eq. (5.94) should be equal to **T**[*u**u*]^(0 ⇌ *l* + 1) and

$$\begin{array}{ll} \mathbf{T}_{uu}^{0\rightleftharpoons l + 1} & \\ = & {\{{\widetilde{\mathbf{t}}}_{uu}^{(l)} + {\widetilde{\mathbf{t}}}_{uu}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{du}^{(l)}\}\{\mathbf{T}_{uu}^{(l - 1)} - \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{0\rightleftharpoons l}\}} \\ \ & {+ {\widetilde{\mathbf{t}}}_{uu}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}(\mathbf{T}_{dd}^{0\rightleftharpoons l})^{- 1}\mathbf{R}_{du}^{(l - 1)}} \\ = & {{\widetilde{\mathbf{t}}}_{uu}^{(l)}\{\mathbf{I} + \mathbf{R}_{ud}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}{\widetilde{\mathbf{r}}}_{du}^{(l)}\}\mathbf{T}_{uu}^{0\rightleftharpoons l}} \\ = & {{\widetilde{\mathbf{t}}}_{uu}^{(l)}\lbrack\mathbf{I} - \mathbf{R}_{ud}^{0\rightleftharpoons l}{\widetilde{\mathbf{r}}}_{du}^{(l)}\rbrack^{- 1}\mathbf{T}_{uu}^{0\rightleftharpoons l}.} \end{array}$$(5.97)

Here, we used the following relation

$$\begin{array}{l} {\mathbf{I} + \mathbf{A}(\mathbf{I} - \mathbf{B}\mathbf{A})^{- 1}\mathbf{B} = (\mathbf{I} - \mathbf{A}\mathbf{B})^{- 1}} \end{array}$$(5.98)

to transform the last line of the above equation. By performing similar calculations, we finally obtain the following four sets of recursive formulas:

$$\begin{array}{l} {\mathbf{T}_{uu}^{0\rightleftharpoons l + 1} = {\widetilde{\mathbf{t}}}_{uu}^{(l)}\lbrack\mathbf{I} - \mathbf{R}_{ud}^{0\rightleftharpoons l}{\widetilde{\mathbf{r}}}_{du}^{(l)}\rbrack^{- 1}\mathbf{T}_{uu}^{0\rightleftharpoons l},} \end{array}$$(5.99)

$$\begin{array}{l} {\mathbf{R}_{ud}^{0\rightleftharpoons l + 1} = {\widetilde{\mathbf{r}}}_{ud}^{(l)} + {\widetilde{\mathbf{t}}}_{uu}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}{\widetilde{\mathbf{t}}}_{dd}^{(l)},} \end{array}$$(5.100)

$$\begin{array}{l} {\mathbf{R}_{du}^{0\rightleftharpoons l + 1} = \mathbf{R}_{du}^{0\rightleftharpoons l} + \mathbf{T}_{dd}^{0\rightleftharpoons l}{\widetilde{\mathbf{r}}}_{du}^{(l)}\lbrack\mathbf{I} - \mathbf{R}_{ud}^{0\rightleftharpoons l}{\widetilde{\mathbf{r}}}_{du}^{(l)}\rbrack^{- 1}\mathbf{T}_{uu}^{0\rightleftharpoons l},} \end{array}$$(5.101)

$$\begin{array}{l} {\mathbf{T}_{dd}^{0\rightleftharpoons l + 1} = \mathbf{T}_{dd}^{0\rightleftharpoons l}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{du}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}{\widetilde{\mathbf{t}}}_{dd}^{(l)}.} \end{array}$$(5.102)

Page 98

### 5.2.3 Method without T matrix

Li [[31](#ref01.xhtml_refbib_31)] has given a recursive formula for the S-matrix that does not use the interface T-matrix. The equation under consideration is

$$\begin{array}{l} {\begin{bmatrix} \mathbf{W}_{11}^{(l + 1)} & \mathbf{W}_{12}^{(l + 1)} \\ \mathbf{W}_{21}^{(l + 1)} & \mathbf{W}_{22}^{(l + 1)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} \mathbf{W}_{11}^{(l)} & \mathbf{W}_{12}^{(l)} \\ \mathbf{W}_{21}^{(l)} & \mathbf{W}_{22}^{(l)} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+}^{(l)} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-}^{(l)} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix}.} \end{array}$$(5.103)

The recursive formulas of the S-matrix for this equation are

$$\begin{array}{l} {\mathbf{R}_{ud}^{0\rightleftharpoons l + 1} = (\mathbf{Z}^{- 1}\mathbf{X}_{2})_{1},} \end{array}$$(5.104)

$$\begin{array}{l} {\mathbf{T}_{dd}^{0\rightleftharpoons l + 1} = {\widetilde{\mathbf{T}}}_{dd}^{0\rightleftharpoons l}(\mathbf{Z}^{- 1}\mathbf{X}_{2})_{2},} \end{array}$$(5.105)

$$\begin{array}{l} {\mathbf{T}_{uu}^{0\rightleftharpoons l + 1} = (\mathbf{Z}^{- 1}\mathbf{X}_{1})_{1},} \end{array}$$(5.106)

$$\begin{array}{l} {\mathbf{R}_{du}^{0\rightleftharpoons l + 1} = \mathbf{R}_{du}^{0\rightleftharpoons l} + {\widetilde{\mathbf{T}}}_{dd}^{0\rightleftharpoons l}(Z^{- 1}\mathbf{X}_{1})_{2},} \end{array}$$(5.107)

where

$$\begin{array}{l} {\mathbf{Z} = \begin{bmatrix} \mathbf{W}_{11}^{(l + 1)} & {- \mathbf{W}_{11}^{(l)}{\widetilde{\mathbf{R}}}_{ud}^{0\rightleftharpoons l} - \mathbf{W}_{12}^{(l)}} \\ \mathbf{W}_{21}^{(l + 1)} & {- \mathbf{W}_{21}^{(l)}{\widetilde{\mathbf{R}}}_{ud}^{0\rightleftharpoons l} - \mathbf{W}_{22}^{(l)}} \end{bmatrix},} \end{array}$$(5.108)

$$\begin{array}{l} {\mathbf{X} = \begin{bmatrix} {\mathbf{W}_{11}^{(l)}{\widetilde{\mathbf{T}}}_{uu}^{0\rightleftharpoons l}} & {- \mathbf{W}_{12}^{(l + 1)}} \\ {\mathbf{W}_{21}^{(l)}{\widetilde{\mathbf{T}}}_{uu}^{0\rightleftharpoons l}} & {- \mathbf{W}_{22}^{(l + 1)}} \end{bmatrix} = \lbrack\mathbf{X}_{1},\mathbf{X}_{2}\rbrack,} \end{array}$$(5.109)

$$\begin{array}{l} {{\widetilde{\mathbf{R}}}_{ud}^{0\rightleftharpoons l} = \mathbf{\Phi}_{+}^{(l)}\mathbf{R}_{ud}^{0\rightleftharpoons l}\lbrack\mathbf{\Phi}_{-}^{(l)}\rbrack^{- 1},} \end{array}$$(5.110)

$$\begin{array}{l} {{\widetilde{\mathbf{T}}}_{dd}^{0\rightleftharpoons l} = \mathbf{T}_{dd}^{0\rightleftharpoons l}\lbrack\mathbf{\Phi}_{-}^{(l)}\rbrack^{- 1},} \end{array}$$(5.111)

$$\begin{array}{l} {{\widetilde{\mathbf{T}}}_{uu}^{0\rightleftharpoons l} = \mathbf{\Phi}_{+}^{(l)}\mathbf{T}_{uu}^{0\rightleftharpoons l}.} \end{array}$$(5.112)

The subscripts 1 and 2 in Eqs. (5.104)–(5.107) refer to the upper and lower blocks of the matrix. The subscripts 1 and 2 in Eq. (5.109) refer to the left and right blocks of the matrix **X**. In actual calculations, **Φ**[+]^((*l*)) should be used instead of [**Φ**[−]^((*l*))]^(−1) using the relation [**Φ**[−]^((*l*))]^(−1) = **Φ**[+]^((*l*)), since the value of *Φ*[−]^((*l*)) itself may become very large and cause overflows.

In the case of the RCWA method, the matrices appearing in Eq. (5.103) have the following symmetry, that is,

$$\begin{array}{l} {\mathbf{W}_{11}^{(l)} = \mathbf{W}_{12}^{(l)} = \mathbf{W}_{1}^{(l)},} \end{array}$$(5.113)

$$\begin{array}{l} {\mathbf{W}_{21}^{(l)} = - \mathbf{W}_{22}^{(l)} = \mathbf{W}_{2}^{(l)}.} \end{array}$$(5.114)

In this case, the recursive formulas become simpler [[31](#ref01.xhtml_refbib_31)]. Equation (5.108) is expressed as

$$\begin{array}{l} {\mathbf{Z} = \begin{bmatrix} \mathbf{W}_{1}^{(l + 1)} & \mathbf{O} \\ \mathbf{O} & \mathbf{W}_{2}^{(l + 1)} \end{bmatrix}\begin{bmatrix} \mathbf{I} & {- \mathbf{F}^{(l)}} \\ \mathbf{I} & \mathbf{G}^{(l)} \end{bmatrix},} \end{array}$$(5.115)

Page 99where

$$\begin{array}{l} {\mathbf{F}^{(l)} = \mathbf{Q}_{1}^{(l)}(\mathbf{I} + {\widetilde{\mathbf{R}}}_{ud}^{0\rightleftharpoons l}),} \end{array}$$(5.116)

$$\begin{array}{l} {\mathbf{G}^{(l)} = \mathbf{Q}_{2}^{(l)}(\mathbf{I} - {\widetilde{\mathbf{R}}}_{ud}^{0\rightleftharpoons l}),} \end{array}$$(5.117)

$$\begin{array}{l} {\mathbf{Q}_{p}^{(l)} = \mathbf{W}_{p}^{(l + 1) - 1}\mathbf{W}_{p}^{(l)},(p = 1,2).} \end{array}$$(5.118)

The inverse of the second matrix on the right-hand side of Eq. (5.115) is easily obtained using the following relation:

$$\begin{array}{l} {\begin{bmatrix} \mathbf{I} & \mathbf{A} \\ \mathbf{I} & \mathbf{B} \end{bmatrix}^{- 1} = \begin{bmatrix} {- \mathbf{B}} & \mathbf{A} \\ \mathbf{I} & {- \mathbf{I}} \end{bmatrix}(\mathbf{A} - \mathbf{B})^{- 1}.} \end{array}$$(5.119)

Then, we obtain

$$\begin{array}{l} {\mathbf{R}_{ud}^{0\rightleftharpoons l + 1} = \mathbf{I} - 2\mathbf{G}^{(l)}\tau^{(l)},} \end{array}$$(5.120)

$$\begin{array}{l} {\mathbf{T}_{dd}^{0\rightleftharpoons l + 1} = 2{\widetilde{\mathbf{T}}}_{dd}^{0\rightleftharpoons l}\tau^{(l)},} \end{array}$$(5.121)

$$\begin{array}{l} {\mathbf{T}_{uu}^{0\rightleftharpoons l + 1} = (\mathbf{F}^{(l)}\tau^{(l)}\mathbf{Q}_{2}^{(l)} + \mathbf{G}^{(l)}\tau^{(l)}\mathbf{Q}_{1}^{(l)}){\widetilde{\mathbf{T}}}_{uu}^{0\rightleftharpoons l},} \end{array}$$(5.122)

$$\begin{array}{l} {\mathbf{R}_{du}^{0\rightleftharpoons l + 1} = \mathbf{R}_{du}^{0\rightleftharpoons l} + {\widetilde{\mathbf{T}}}_{dd}^{0\rightleftharpoons l}\tau^{(l)}(\mathbf{Q}_{2}^{(l)} - \mathbf{Q}_{1}^{(l)}){\widetilde{\mathbf{T}}}_{uu}^{0\rightleftharpoons l},} \end{array}$$(5.123)

where

$$\begin{array}{l} {\tau^{(l)} = (\mathbf{F}^{(l)} + \mathbf{G}^{(l)})^{- 1}.} \end{array}$$(5.124)

Incidentally, using **Q**[*q*]^((*l*))(*g* = 1, 2), the interface T matrix **t**^((*l*)) is given by

$$\begin{array}{l} {\mathbf{t}^{(l)} = \frac{1}{2}\begin{bmatrix} {\mathbf{Q}_{1}^{(l)} + \mathbf{Q}_{2}^{(l)}} & {\mathbf{Q}_{1}^{(l)} - \mathbf{Q}_{2}^{(l)}} \\ {\mathbf{Q}_{1}^{(l)} - \mathbf{Q}_{2}^{(l)}} & {\mathbf{Q}_{1}^{(l)} + \mathbf{Q}_{2}^{(l)}} \end{bmatrix}.} \end{array}$$(5.125)

### 5.2.4 Relationship between incident, reflected, and transmitted fields

First we consider the case of TE polarization. Consider the relationship between the incident electric field and **u**^((*L*)) and **d**^((*L*)) in layer *L*. The incident field is given by,

$$\begin{array}{l} {E_{y}^{i} = \exp\lbrack i(k_{x0}x - k_{z0}^{L}z)\rbrack.} \end{array}$$(5.126)

The amplitude is taken as unity for convenience, since the coefficient vectors of the reflection and transmission diffraction fields obtained below directly indicate the diffraction coefficients. Comparing Eq. (5.126) with Eqs. (5.3) and (5.16), relationship

$$\begin{array}{l} {\mathbf{i}^{e} = \mathbf{W}_{1}^{(L)}\mathbf{d}^{(L)}} \end{array}$$(5.127)

is obtained. Vector **i**^(*e*) is the coefficient vector of the incident electric field, where only the element corresponding to the wavenumber *k*[*x*0] is unity and the remaining elements are all zero. Similarly, the relation between the coefficient vector **r**^(*e*) of the reflected electric field and **u**^((*L*)) and **d**^((*L*)) is

$$\begin{array}{l} {\mathbf{r}^{e} = \mathbf{W}_{1}^{(L)}\mathbf{u}^{(L)}.} \end{array}$$(5.128)

Page 100Next, consider the relationship between the coefficient vectors of the transmitted electric field **t**^(*e*), **u**^((0)), and **d**^((0)) in layer 0\. This relationship is

$$\begin{array}{l} {\mathbf{t}^{e} = \mathbf{W}_{1}^{(0)}\mathbf{d}^{(0)}.} \end{array}$$(5.129)

Substituting these relations into Eq. (5.68),

$$\begin{array}{l} {\begin{bmatrix} {{\lbrack\mathbf{W}^{(L)}\rbrack}^{- 1}\mathbf{r}^{e}} \\ {{\lbrack\mathbf{W}^{(0)}\rbrack}^{- 1}\mathbf{t}^{e}} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{0\rightleftharpoons L} & \mathbf{R}_{ud}^{0\rightleftharpoons L} \\ \mathbf{R}_{du}^{0\rightleftharpoons L} & \mathbf{T}_{dd}^{0\rightleftharpoons L} \end{bmatrix}\begin{bmatrix} \mathbf{o} \\ {{\lbrack\mathbf{W}^{(L)}\rbrack}^{- 1}\mathbf{i}^{e}} \end{bmatrix}.} \end{array}$$(5.130)

is obtained, since **u**^((0)) = **o** (where **o** is a zero vector with all zero elements). From this equation we obtain

$$\begin{array}{l} {\mathbf{r}^{e} = \mathbf{W}^{(L)}\mathbf{R}_{ud}^{0\rightleftharpoons L}\lbrack\mathbf{W}^{(L)}\rbrack^{- 1}\mathbf{i}^{e},} \end{array}$$(5.131)

$$\begin{array}{l} {\mathbf{t}^{e} = \mathbf{W}^{(0)}\mathbf{T}_{dd}^{0\rightleftharpoons L}\lbrack\mathbf{W}^{(L)}\rbrack^{- 1}\mathbf{i}^{e}.} \end{array}$$(5.132)

Using these coefficient vectors, the (power) reflection and (power) transmission diffraction efficiencies for the *m*-th order are respectively,

$$\begin{array}{l} {R_{m}^{TE} = |r_{m}^{e}|^{2},} \end{array}$$(5.133)

$$\begin{array}{l} {T_{m}^{TE} = |t_{m}^{e}|^{2}\frac{{Re}(k_{zm}^{(0)})}{{Re}(k_{z0}^{(L)})}.} \end{array}$$(5.134)

Similarly, each coefficient vectors for the magnetic field in the case of TM polarization are

$$\begin{array}{l} {\mathbf{r}_{h} = \mathbf{W}^{(L)}\mathbf{R}_{ud}^{0\rightleftharpoons L}\lbrack\mathbf{W}^{(L)}\rbrack^{- 1}\mathbf{i}^{h},} \end{array}$$(5.135)

$$\begin{array}{l} {\mathbf{t}_{h} = \mathbf{W}^{(0)}\mathbf{T}_{dd}^{0\rightleftharpoons L}\lbrack\mathbf{W}^{(L)}\rbrack^{- 1}\mathbf{i}^{h}.} \end{array}$$(5.136)

Thus, the *m*-th-order reflection and transmission diffraction efficiencies are respectively,

$$\begin{array}{l} {R_{m}^{TM} = |r_{m}^{h}|^{2},} \end{array}$$(5.137)

$$\begin{array}{l} {T_{m}^{TM} = |t_{m}^{h}|^{2}\frac{{Re}(k_{zm}^{(0)}/\varepsilon^{(0)})}{{Re}(k_{z0}^{(L)}/\varepsilon^{(L)})}.} \end{array}$$(5.138)

### 5.2.5 Fields in the grating region

In the T matrix method, the amplitude of each diffracted wave in the grating region can be calculated directly. However, the S matrix method requires some ingenuity to obtain these amplitudes. Consider the field in layer *l*. The partial S matrices

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(0)} \end{bmatrix} = \mathbf{S}^{0\rightleftharpoons l}\begin{bmatrix} \mathbf{o} \\ \mathbf{d}^{(l)} \end{bmatrix},} \end{array}$$(5.139)

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(L)} \\ \mathbf{d}^{(l)} \end{bmatrix} = \mathbf{S}^{l\rightleftharpoons L}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(L)} \end{bmatrix},} \end{array}$$(5.140)

Page 101are used. From Eq. (5.139), we obtain

$$\begin{array}{l} {\mathbf{d}^{(0)} = \mathbf{T}_{ud}^{0\rightleftharpoons l}\mathbf{d}^{(l)},} \end{array}$$(5.141)

$$\begin{array}{l} {\mathbf{d}^{(l)} = \lbrack\mathbf{T}_{ud}^{0\rightleftharpoons l}\rbrack^{- 1}\mathbf{d}^{(0)}.} \end{array}$$(5.142)

Similarly, from Eq. (5.140), we obtain

$$\begin{array}{l} {\mathbf{u}^{(L)} = \mathbf{T}_{uu}^{l\rightleftharpoons L}\mathbf{u}^{(l)} + \mathbf{R}_{ud}^{l\rightleftharpoons L}\mathbf{d}^{(L)},} \end{array}$$(5.143)

$$\begin{array}{l} {\mathbf{u}^{(l)} = (\mathbf{T}_{uu}^{l\rightleftharpoons L})^{- 1}(\mathbf{u}^{(L)} - \mathbf{R}_{ud}^{l\rightleftharpoons L}\mathbf{d}^{(L)}).} \end{array}$$(5.144)

After obtaining the transmission coefficient vector **d**^((0)) and reflection coefficient vector **u**^((*L*)) using the S matrix of the entire system, **d**^((*l*)) and **u**^((*l*)) can be obtained by using the partial S matrix and the above equations. However, this method is unstable. This is because **T**[*d**d*] and **T**[*u**u*] may contain elements with very small absolute values, in which case their inverse matrices diverge. The following method can be used to avoid this instability [[34](#ref01.xhtml_refbib_34)].

From Eqs. (5.139) and (5.140), we obtain

$$\begin{array}{l} {\mathbf{u}^{(l)} = \mathbf{R}_{ud}^{0\rightleftharpoons l}\mathbf{d}^{(l)},} \end{array}$$(5.145)

$$\begin{array}{l} {\mathbf{d}^{(l)} = \mathbf{R}_{du}^{l\rightleftharpoons L}\mathbf{u}^{(l)} + \mathbf{T}_{dd}^{l\rightleftharpoons L}\mathbf{d}^{(L)}.} \end{array}$$(5.146)

Substituting Eq. (5.146) into Eq. (5.145) yields

$$\begin{array}{l} {\mathbf{u}^{(l)} = \mathbf{R}_{ud}^{0\rightleftharpoons l}(\mathbf{R}_{du}^{l\rightleftharpoons L}\mathbf{u}^{(l)} + \mathbf{T}_{dd}^{l\rightleftharpoons L}\mathbf{d}^{(L)}),} \end{array}$$(5.147)

$$\begin{array}{l} {\mathbf{u}^{(l)} = \mathbf{R}_{ud}^{0\rightleftharpoons l}\mathbf{R}_{du}^{l\rightleftharpoons L}\mathbf{u}^{(l)} + \mathbf{R}_{ud}^{0\rightleftharpoons l}\mathbf{T}_{dd}^{l\rightleftharpoons L}\mathbf{d}^{(L)},} \end{array}$$(5.148)

$$\begin{array}{l} {\mathbf{u}^{(l)}(\mathbf{I} - \mathbf{R}_{ud}^{0\rightleftharpoons l}\mathbf{R}_{du}^{l\rightleftharpoons L}) = \mathbf{R}_{ud}^{0\rightleftharpoons l}\mathbf{T}_{dd}^{l\rightleftharpoons L}\mathbf{d}^{(L)},} \end{array}$$(5.149)

$$\begin{array}{l} {\mathbf{u}^{(l)} = (\mathbf{I} - \mathbf{R}_{ud}^{0\rightleftharpoons l}\mathbf{R}_{du}^{l\rightleftharpoons L})^{- 1}\mathbf{R}_{ud}^{0\rightleftharpoons l}\mathbf{T}_{dd}^{l\rightleftharpoons L}\mathbf{d}^{(L)}.} \end{array}$$(5.150)

Note that (**I** − **R**[*u**d*]^(0 ⇌ *l*)**R**[*d**u*]^(*l* ⇌ *L*))^(−1) does not diverge even when **R**[*u**d*]^(0 ⇌ *l*) and **R**[*d**u*]^(*l* ⇌ *L*) contain elements with very small absolute values. Substituting Eq. (5.150) into Eq. (5.146) yields **d**^((*l*)).

However, there is still a problem: calculating the field using **d**^((*l*)) leads to instability, since we are calculating an exponentially increasing evanescent field. To avoid this instability, we can use the coefficient vector ${\widetilde{\mathbf{d}}}^{(l)}$ at the upper interface of layer *l* shown in [Figure 5.4](#chapter5.xhtml_fig5_4). When the matrix is symmetric, The relationship of ${\widetilde{\mathbf{u}}}^{(l)}$ and ${\widetilde{\mathbf{d}}}^{(l)}$ to **u**^((*l* + 1)) and **d**^((*l* + 1)) is given by

$$\begin{array}{l} {\begin{bmatrix} \mathbf{W}^{(l + 1)} & \mathbf{W}^{(l + 1)} \\ \mathbf{V}^{(l + 1)} & {- \mathbf{V}^{(l + 1)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & {- \mathbf{V}^{(l)}} \end{bmatrix}\begin{bmatrix} {\widetilde{\mathbf{u}}}^{(l)} \\ {\widetilde{\mathbf{d}}}^{(l)} \end{bmatrix}.} \end{array}$$(5.151)

Using the following relation,

$$\begin{array}{l} {\begin{bmatrix} \mathbf{W}^{(l)} & \mathbf{W}^{(l)} \\ \mathbf{V}^{(l)} & {- \mathbf{V}^{(l)}} \end{bmatrix}^{- 1} = \frac{1}{2}\begin{bmatrix} {\mathbf{W}^{(l)}}^{- 1} & {\mathbf{V}^{(l)}}^{- 1} \\ {\mathbf{W}^{(l)}}^{- 1} & {- {\mathbf{V}^{(l)}}^{- 1}} \end{bmatrix},} \end{array}$$(5.152)

Page 102we obtain

$$\begin{array}{ll} \ & {\begin{bmatrix} {\widetilde{\mathbf{u}}}^{(l)} \\ {\widetilde{\mathbf{d}}}^{(l)} \end{bmatrix} = \frac{1}{2}\begin{bmatrix} {\mathbf{W}^{(l)}}^{- 1} & {\mathbf{V}^{(l)}}^{- 1} \\ {\mathbf{W}^{(l)}}^{- 1} & {- {\mathbf{V}^{(l)}}^{- 1}} \end{bmatrix}\begin{bmatrix} \mathbf{W}^{(l + 1)} & \mathbf{W}^{(l + 1)} \\ \mathbf{V}^{(l + 1)} & {- \mathbf{V}^{(l + 1)}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \\ \ & {= \frac{1}{2}\begin{bmatrix} {{\mathbf{W}^{(l)}}^{- 1}\mathbf{W}^{(l + 1)} + {\mathbf{V}^{(l)}}^{- 1}\mathbf{V}^{(l + 1)}} & {{\mathbf{W}^{(l)}}^{- 1}\mathbf{W}^{(l + 1)} - {\mathbf{V}^{(l)}}^{- 1}\mathbf{V}^{(l + 1)}} \\ {{\mathbf{W}^{(l)}}^{- 1}\mathbf{W}^{(l + 1)} - {\mathbf{V}^{(l)}}^{- 1}\mathbf{V}^{(l + 1)}} & {{\mathbf{W}^{(l)}}^{- 1}\mathbf{W}^{(l + 1)} + {\mathbf{V}^{(l)}}^{- 1}\mathbf{V}^{(l + 1)}} \end{bmatrix}} \\ \ & {\quad \times \begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}.} \end{array}$$(5.153)

Using **u**^((*l*)) and ${\widetilde{\mathbf{d}}}^{(l)}$ obtained in this way, the amplitude in the layer *l* can be calculated stably. For example, in the case of TM polarization,

$$\begin{array}{l} {U_{ym}^{(l)}(z) = \sum\limits_{j}w_{mj}^{(l)}\{ u_{j}^{(l)}\exp(ik_{zj}^{(l)}z) + {\widetilde{d}}_{j}^{(l)}\exp\lbrack ik_{zj}^{(l)}(h^{(l)} - z)\rbrack\}.} \end{array}$$(5.154)

### 5.2.6 Recursive calculation from the incident side of the S matrix

In order to calculate the field in the grating region with the above method, the S matrix, *S*^(*l* ⇌ *L*) must be obtained. This can be obtained recursively from the incident side.

The S matrix from layer *l* + 1 to layer *L* is expressed as

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(L)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{l + 1\rightleftharpoons L} & \mathbf{R}_{ud}^{l + 1\rightleftharpoons L} \\ \mathbf{R}_{du}^{l + 1\rightleftharpoons L} & \mathbf{T}_{dd}^{l + 1\rightleftharpoons L} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(L)} \end{bmatrix}.} \end{array}$$(5.155)

The S matrix from layer *l* to layer *L* is expressed as

$$\begin{array}{l} {\begin{bmatrix} \mathbf{u}^{(L)} \\ \mathbf{d}^{(l)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{l\rightleftharpoons L} & \mathbf{R}_{ud}^{l\rightleftharpoons L} \\ \mathbf{R}_{du}^{l\rightleftharpoons L} & \mathbf{T}_{dd}^{l\rightleftharpoons L} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(L)} \end{bmatrix}.} \end{array}$$(5.156)

From Eq. (5.155),

$$\begin{array}{l} {\begin{bmatrix} \mathbf{I} & {- \mathbf{R}_{ud}^{l + 1\rightleftharpoons L}} \\ \mathbf{O} & {- \mathbf{T}_{dd}^{l + 1\rightleftharpoons L}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(L)} \\ \mathbf{d}^{(L)} \end{bmatrix} = \begin{bmatrix} \mathbf{T}_{uu}^{l + 1\rightleftharpoons L} & \mathbf{O} \\ \mathbf{R}_{du}^{l + 1\rightleftharpoons L} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l + 1)} \\ \mathbf{d}^{(l + 1)} \end{bmatrix}} \end{array}$$(5.157)

is obtained. From Eqs. (5.85) and (5.157),

$$\begin{array}{ll} \ & {\begin{bmatrix} \mathbf{T}_{uu}^{l + 1\rightleftharpoons L} & \mathbf{O} \\ \mathbf{R}_{du}^{l + 1\rightleftharpoons L} & {- \mathbf{I}} \end{bmatrix}^{- 1}\begin{bmatrix} \mathbf{I} & {- \mathbf{R}_{ud}^{l + 1\rightleftharpoons L}} \\ \mathbf{O} & {- \mathbf{T}_{dd}^{l + 1\rightleftharpoons L}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(L)} \\ \mathbf{d}^{(L)} \end{bmatrix}} \\ \ & {= \begin{bmatrix} \mathbf{I} & {- {\widetilde{\mathbf{r}}}_{ud}^{(l)}} \\ \mathbf{O} & {- {\widetilde{\mathbf{t}}}_{dd}^{(l)}} \end{bmatrix}^{- 1}\begin{bmatrix} {\widetilde{\mathbf{t}}}_{uu}^{(l)} & \mathbf{O} \\ {\widetilde{\mathbf{r}}}_{du}^{(l)} & {- \mathbf{I}} \end{bmatrix}\begin{bmatrix} \mathbf{u}^{(l)} \\ \mathbf{d}^{(l)} \end{bmatrix}} \end{array}$$(5.158)

is obtained. Comparing Eq. (5.158) with Eq. (5.87), we see that it is just the following replacements

$$\begin{array}{l} {{\widetilde{\mathbf{r}}}_{ud}^{(l)}\rightarrow\mathbf{R}_{ud}^{l + 1\rightleftharpoons L},} \end{array}$$(5.159)

Page 103

$$\begin{array}{l} {{\widetilde{\mathbf{t}}}_{dd}^{(l)}\rightarrow\mathbf{T}_{dd}^{l + 1\rightleftharpoons L},} \end{array}$$(5.160)

$$\begin{array}{l} {{\widetilde{\mathbf{r}}}_{du}^{(l)}\rightarrow\mathbf{R}_{du}^{l + 1\rightleftharpoons L},} \end{array}$$(5.161)

$$\begin{array}{l} {{\widetilde{\mathbf{t}}}_{uu}^{(l)}\rightarrow\mathbf{T}_{uu}^{l + 1\rightleftharpoons L},} \end{array}$$(5.162)

$$\begin{array}{l} {\mathbf{R}_{ud}^{0\rightleftharpoons l - 1}\rightarrow{\widetilde{\mathbf{r}}}_{ud}^{(l)},} \end{array}$$(5.163)

$$\begin{array}{l} {\mathbf{T}_{dd}^{0\rightleftharpoons l - 1}\rightarrow{\widetilde{\mathbf{t}}}_{dd}^{(l)},} \end{array}$$(5.164)

$$\begin{array}{l} {\mathbf{R}_{du}^{0\rightleftharpoons l - 1}\rightarrow{\widetilde{\mathbf{r}}}_{du}^{(l)},} \end{array}$$(5.165)

$$\begin{array}{l} {\mathbf{T}_{uu}^{0\rightleftharpoons l - 1}\rightarrow{\widetilde{\mathbf{t}}}_{uu}^{(l)}.} \end{array}$$(5.166)

Applying these replacements to Eq. (5.87) and using Eq. (5.156), we obtain

$$\begin{array}{l} {\mathbf{T}_{uu}^{l\rightleftharpoons L} = \mathbf{T}_{uu}^{l + 1\rightleftharpoons L}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{ud}^{(l)}\mathbf{R}_{du}^{l + 1\rightleftharpoons L}\rbrack^{- 1}{\widetilde{\mathbf{t}}}_{uu}^{(l)},} \end{array}$$(5.167)

$$\begin{array}{l} {\mathbf{R}_{ud}^{l\rightleftharpoons L} = \mathbf{R}_{ud}^{l + 1\rightleftharpoons L} + \mathbf{T}_{uu}^{l + 1\rightleftharpoons L}{\widetilde{\mathbf{r}}}_{ud}^{(l)}\lbrack\mathbf{I} - \mathbf{R}_{du}^{l + 1\rightleftharpoons L}{\widetilde{\mathbf{r}}}_{ud}^{(l)}\rbrack^{- 1}\mathbf{T}_{dd}^{l + 1\rightleftharpoons L},} \end{array}$$(5.168)

$$\begin{array}{l} {\mathbf{R}_{du}^{l\rightleftharpoons L} = {\widetilde{\mathbf{r}}}_{du}^{(l)} + {\widetilde{\mathbf{t}}}_{dd}^{(l)}\mathbf{R}_{du}^{l + 1\rightleftharpoons L}\lbrack\mathbf{I} - {\widetilde{\mathbf{r}}}_{ud}^{(l)}\mathbf{R}_{du}^{l + 1\rightleftharpoons L}\rbrack^{- 1}{\widetilde{\mathbf{t}}}_{uu}^{(l)},} \end{array}$$(5.169)

$$\begin{array}{l} {\mathbf{T}_{dd}^{l\rightleftharpoons L} = {\widetilde{\mathbf{t}}}_{dd}^{(l)}\lbrack\mathbf{I} - \mathbf{R}_{du}^{l + 1\rightleftharpoons L}{\widetilde{\mathbf{r}}}_{ud}^{(l)}\rbrack^{- 1}\mathbf{T}_{dd}^{l + 1\rightleftharpoons L}.} \end{array}$$(5.170)

## 5.3 Two-dimensional grating

The RCWA method for a two-dimensional (2D) grating can be calculated basically in the same way as for a one-dimensional (1D) grating. Since the plane of incidence on a one-dimensional grating is the plane containing the grating vector, the polarization components in the *x*- and *y*-directions are not coupled, and only the electric field in the *y*-direction for TE polarization and the magnetic field in the *y*-direction for TM polarization should be considered. Of course, when the plane of incidence is other than the plane containing the grating vector (conical diffraction), coupling occurs between these two. For more information on conical diffraction, see Refs. [[24](#ref01.xhtml_refbib_24), [26](#ref01.xhtml_refbib_26)]. However, in a two-dimensional grating, the two are always coupled, so both polarizations cannot be treated separately. Another difference is that diffracted light in two directions, *x* and *y*, must be considered; in a 1D grating, the various coefficients representing diffracted light can be expressed as 1D vectors, but in a 2D grating, these coefficients become a second-order tensor, which would be computationally difficult. Therefore, in a 2D grating, the elements of this second-order tensor are rearranged into a single column and treated as a vector. These two points are the difference from the case of a 1D grating. As a result, the amount of computation is much larger than for a 1D grating.

Page 104

### 5.3.1 Two-dimensional grating in Cartesian coordinate system

Consider a 2D periodic structure with period *Λ*[*x*] in the *x*-direction and period *Λ*[*y*] in the *y*-direction. The electric and magnetic fields in the grating domain can be written as follows

$$\begin{array}{l} {\mathbf{E}^{(l)} = \sum\limits_{m,n}\lbrack S_{xmn}^{(l)}(z)\hat{\mathbf{x}} + S_{ymn}^{(l)}(z)\hat{\mathbf{y}} + S_{zmn}^{(l)}(z)\hat{\mathbf{z}}\rbrack\exp\lbrack i(k_{xm}x + k_{yn}y)\rbrack,} \end{array}$$(5.171)

$$\begin{array}{l} {\mathbf{H}^{(l)} = i\left( \frac{\varepsilon_{0}}{\mu_{0}} \right)^{1/2}\sum\limits_{m,n}\lbrack U_{xmn}^{(l)}(z)\hat{\mathbf{x}} + U_{ymn}^{(l)}(z)\hat{\mathbf{y}} + U_{zmn}^{(l)}(z)\hat{\mathbf{z}}\rbrack\exp\lbrack i(k_{xm}x + k_{yn}y)\rbrack.} \end{array}$$(5.172)

Note that the imaginary unit *i* at the beginning of the right-hand side of Eq. (5.172) is only to prevent the imaginary unit from appearing in the derivation of the equation, and has no intrinsic meaning. Here, $\hat{\mathbf{x}}$, $\hat{\mathbf{y}}$ and $\hat{\mathbf{z}}$ are unit vectors. *m* and *n* are diffraction orders in the *x*- and *y*-directions, respectively. *k*[*x**m*] and *k*[*y**n*] are the *x* and *y* components of the wave vector of the diffracted wave. In the following, (*l*) at the right shoulder of the variable meaning layer *l* is omitted to avoid complication in the equation.

If the in-plane wave vector of the incident wave are [*k*[*x*0], *k*[*y*0]], the in-plane wave vector of the diffracted waves are given by

$$\begin{array}{l} {k_{xm} = k_{x0} + mK_{x},} \end{array}$$(5.173)

$$\begin{array}{l} {k_{yn} = k_{y0} + nK_{y},} \end{array}$$(5.174)

where [*K*[*x*], *K*[*y*]] is the lattice vector:

$$\begin{array}{l} {K_{x} = \frac{2\pi}{\Lambda_{x}},} \end{array}$$(5.175)

$$\begin{array}{l} {K_{y} = \frac{2\pi}{\Lambda_{y}}.} \end{array}$$(5.176)

From Maxwell's equation (Faraday's equation, Eq. (5.4))

$$\begin{array}{l} {\frac{\partial E_{z}}{\partial y} - \frac{\partial E_{y}}{\partial z} = i\omega\mu_{0}H_{x},} \end{array}$$(5.177)

$$\begin{array}{l} {\frac{\partial E_{x}}{\partial z} - \frac{\partial E_{z}}{\partial x} = i\omega\mu_{0}H_{y},} \end{array}$$(5.178)

$$\begin{array}{l} {\frac{\partial E_{y}}{\partial x} - \frac{\partial E_{x}}{\partial y} = i\omega\mu_{0}H_{z}} \end{array}$$(5.179)

are obtained. Substituting Eqs. (5.171) and (5.172) into Eqs. (5.177), (5.178), and (5.179),

$$\begin{array}{l} {i\mathbf{K}_{y}\mathbf{S}_{z} - \mathbf{S}_{y}^{\prime} = - \mathbf{U}_{x}} \end{array}$$(5.180)

$$\begin{array}{l} {\mathbf{S}_{x}^{\prime} - i\mathbf{K}_{x}\mathbf{S}_{z} = - \mathbf{U}_{y}} \end{array}$$(5.181)

$$\begin{array}{l} {i\mathbf{K}_{x}\mathbf{S}_{y} - i\mathbf{K}_{y}\mathbf{S}_{x} = - \mathbf{U}_{z}} \end{array}$$(5.182)

Page 105are obtained in matrix form, where prime ^′ expresses the derivative with respect to *k*[0]*z*, and **K**[*x*] and **K**[*y*] are diagonal matrices of *k*[*x**m*]/*k*[0] and *k*[*y**n*]/*k*[0], respectively. Specifically, **K**[*x*] is a block diagonal matrix consisting of (2*N* + 1) matrices ${\overset{―}{\mathbf{K}}}_{x}$, that is,

$$\begin{array}{l} {\mathbf{K}_{x} = \begin{bmatrix} {\overset{―}{\mathbf{K}}}_{x} & \ & \ & \mathbf{O} \\ \ & {\overset{―}{\mathbf{K}}}_{x} & & \\ \ & & & \\ \ & \ & \ddots & \\ {\ \mathbf{O}} & \ & \ & {\overset{―}{\mathbf{K}}}_{x} \end{bmatrix}} \end{array}$$(5.183)

and

$$\begin{array}{l} {{\overset{―}{\mathbf{K}}}_{x} = \frac{1}{k_{0}}\begin{bmatrix} k_{x, - N} & \ & \ & \ & \ & \ & \mathbf{O} \\ \ & \ddots & \ & \ & \ & & \\ \ & & & & & & \\ \ & \ & k_{x, - 1} & \ & \ & & \\ \ & & & & & & \\ \ & \ & \ & k_{x,0} & \ & & \\ \ & & & & & & \\ \ & \ & \ & \ & k_{x,1} & & \\ \ & & & & & & \\ \ & \ & \ & \ & \ & \ddots & \\ {\ \mathbf{O}} & \ & \ & \ & \ & \ & k_{x,N} \end{bmatrix},} \end{array}$$(5.184)

where *N* is the maximum number of diffraction orders to be used in the calculation. The matrix, **K**[*y*] is

$$\begin{array}{l} {\mathbf{K}_{y} = \begin{bmatrix} {\overset{―}{\mathbf{K}}}_{y, - N} & \ & \ & \ & \ & \ & \mathbf{O} \\ \ & \ddots & \ & \ & \ & & \\ \ & & & & & & \\ \ & \ & {\overset{―}{\mathbf{K}}}_{y, - 1} & \ & \ & & \\ \ & & & & & & \\ \ & \ & \ & {\overset{―}{\mathbf{K}}}_{y,0} & \ & & \\ \ & & & & & & \\ \ & \ & \ & \ & {\overset{―}{\mathbf{K}}}_{y,1} & & \\ \ & & & & & & \\ \ & \ & \ & \ & \ & \ddots & \\ {\ \mathbf{O}} & \ & \ & \ & \ & \ & {\overset{―}{\mathbf{K}}}_{y,N} \end{bmatrix},} \end{array}$$(5.185)

and

$$\begin{array}{l} {{\overset{―}{\mathbf{K}}}_{y,n} = \frac{k_{yn}}{k_{0}}\mathbf{I},} \end{array}$$(5.186)

where the number of diagonal elements of ${\overset{―}{\mathbf{K}}}_{y,n}$ is (2*N* + 1). In addition, **S**[*a*](*a* = *x*, *y*) is expressed as

$$\begin{array}{l} {\mathbf{S}_{a} = \begin{bmatrix} {\overset{―}{\mathbf{S}}}_{a, - N} \\ \vdots \\ {\overset{―}{\mathbf{S}}}_{a, - 1} \\ {\overset{―}{\mathbf{S}}}_{a,0} \\ {\overset{―}{\mathbf{S}}}_{a,1} \\ \vdots \\ {\overset{―}{\mathbf{S}}}_{a,N} \end{bmatrix},} \end{array}$$(5.187)

Page 106where

$$\begin{array}{l} {{\overset{―}{\mathbf{S}}}_{a,n} = \begin{bmatrix} S_{a,n, - N} \\ \vdots \\ S_{a,n, - 1} \\ S_{a,n,0} \\ S_{a,n,1} \\ \vdots \\ S_{a,n,N} \end{bmatrix}.} \end{array}$$(5.188)

From Maxwell's equations (Ampere's equation, Eq. (5.7)),

$$\begin{array}{l} {\frac{\partial H_{z}}{\partial y} - \frac{\partial H_{y}}{\partial z} = - i\omega\varepsilon_{0}\varepsilon(x,y)E_{x},} \end{array}$$(5.189)

$$\begin{array}{l} {\frac{\partial H_{x}}{\partial z} - \frac{\partial H_{z}}{\partial x} = - i\omega\varepsilon_{0}\varepsilon(x,y)E_{y},} \end{array}$$(5.190)

$$\begin{array}{l} {\frac{\partial H_{y}}{\partial x} - \frac{\partial H_{x}}{\partial y} = - i\omega\varepsilon_{0}\varepsilon(x,y)E_{z}} \end{array}$$(5.191)

are obtained. Here the dielectric constant *ε*(*x*, *y*) is expressed by a two-dimensional Fourier series,

$$\begin{array}{l} {\varepsilon(x,y) = \sum\limits_{p,q}\varepsilon_{p,q}\exp\lbrack i(pK_{x}x + qK_{y}y)\rbrack).} \end{array}$$(5.192)

Substituting Eqs. (5.171), (5.172), and (5.192) into Eqs. (5.189), (5.190) and (5.191),

$$\begin{array}{l} {i\mathbf{K}_{y}\mathbf{U}_{z} - \mathbf{U}_{y}^{\prime} = - \mathbf{E}\mathbf{S}_{x},} \end{array}$$(5.193)

$$\begin{array}{l} {\mathbf{U}_{x}^{\prime} - i\mathbf{K}_{x}\mathbf{U}_{z} = - \mathbf{E}\mathbf{S}_{y},} \end{array}$$(5.194)

$$\begin{array}{l} {i\mathbf{K}_{x}\mathbf{U}_{y} - i\mathbf{K}_{y}\mathbf{U}_{x} = - \mathbf{E}\mathbf{S}_{z}} \end{array}$$(5.195)

are obtained in matrix form. Matrix **E** is a two-dimensional Toeplitz matrix of Fourier coefficients *ε*[*p*, *q*]^((*l*)). Specifically this is given by

$$\begin{array}{l} {\mathbf{E} = \begin{bmatrix} \mathbf{E}_{0} & \mathbf{E}_{- 1} & \mathbf{E}_{- 2} & \ldots & \mathbf{E}_{- 2N} \\ \mathbf{E}_{1} & \mathbf{E}_{0} & \mathbf{E}_{- 1} & \ldots & \mathbf{E}_{- 2N + 1} \\ \mathbf{E}_{2} & \mathbf{E}_{1} & \mathbf{E}_{0} & \ldots & \mathbf{E}_{- 2N + 2} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ \mathbf{E}_{2N} & \mathbf{E}_{2N - 1} & \mathbf{E}_{2N - 2} & \ldots & \mathbf{E}_{0} \end{bmatrix}} \end{array}$$(5.196)

which is the Toeplitz matrix of the submatrix **E**[*n*]. Matrix **E**[*n*] is also a Toeplitz matrix and is given by

$$\begin{array}{l} {\mathbf{E}_{n} = \begin{bmatrix} \varepsilon_{0,n} & \varepsilon_{- 1,n} & \ldots & \varepsilon_{- 2N,n} \\ \varepsilon_{1,n} & \varepsilon_{0,n} & \ldots & \varepsilon_{- 2N + 1,n} \\ \vdots & \vdots & \ddots & \vdots \\ \varepsilon_{2N,n} & \varepsilon_{2N - 1,n} & \ldots & \varepsilon_{0,n} \end{bmatrix}.} \end{array}$$(5.197)

Page 107Eliminating **S**[*z*] and **U**[*z*] from Eqs. (5.180), (5.181), (5.182), (5.193), (5.194), and (5.195), we obtain

$$\begin{array}{l} {\left\lbrack \!\begin{matrix} \mathbf{S}_{y}^{\prime} \\ \mathbf{S}_{x}^{\prime} \\ \mathbf{U}_{y}^{\prime} \\ \mathbf{U}_{x}^{\prime} \end{matrix}\! \right\rbrack = \left\lbrack \!\begin{matrix} \mathbf{O} & \mathbf{O} & {\mathbf{K}_{y}\mathbf{E}^{- 1}\mathbf{K}_{x}} & {\mathbf{I} - \mathbf{K}_{y}\mathbf{E}^{- 1}\mathbf{K}_{y}} \\ \mathbf{O} & \mathbf{O} & {\mathbf{K}_{x}\mathbf{E}^{- 1}\mathbf{K}_{x} - \mathbf{I}} & {- \mathbf{K}_{x}\mathbf{E}^{- 1}\mathbf{K}_{y}} \\ {\mathbf{K}_{x}\mathbf{K}_{y}} & {\mathbf{E} - \mathbf{K}_{y}^{2}} & \mathbf{O} & \mathbf{O} \\ {\mathbf{K}_{x}^{2} - \mathbf{E}} & {- \mathbf{K}_{x}\mathbf{K}_{y}} & \mathbf{O} & \mathbf{O} \end{matrix}\! \right\rbrack\left\lbrack \!\begin{matrix} \mathbf{S}_{y} \\ \mathbf{S}_{x} \\ \mathbf{U}_{y} \\ \mathbf{U}_{x} \end{matrix}\! \right\rbrack.} \end{array}$$(5.198)

This equation can be separated into two equations

$$\begin{array}{l} {\begin{bmatrix} \mathbf{S}_{y}^{\prime} \\ \mathbf{S}_{x}^{\prime} \end{bmatrix} = \mathbf{F}\begin{bmatrix} U_{y} \\ \mathbf{U}_{x} \end{bmatrix},} \end{array}$$(5.199)

and

$$\begin{array}{l} {\begin{bmatrix} \mathbf{U}_{y}^{\prime} \\ \mathbf{U}_{x}^{\prime} \end{bmatrix} = \mathbf{G}\begin{bmatrix} S_{y} \\ \mathbf{S}_{x} \end{bmatrix},} \end{array}$$(5.200)

where

$$\begin{array}{l} {\mathbf{F} = \begin{bmatrix} {\mathbf{K}_{y}\mathbf{E}^{- 1}\mathbf{K}_{x}} & {\mathbf{I} - \mathbf{K}_{y}\mathbf{E}^{- 1}\mathbf{K}_{y}} \\ {\mathbf{K}_{x}\mathbf{E}^{- 1}\mathbf{K}_{x} - \mathbf{I}} & {- \mathbf{K}_{x}\mathbf{E}^{- 1}\mathbf{K}_{y}} \end{bmatrix},} \end{array}$$(5.201)

$$\begin{array}{l} {\mathbf{G} = \begin{bmatrix} {\mathbf{K}_{x}\mathbf{K}_{y}} & {\mathbf{E} - \mathbf{K}_{y}^{2}} \\ {\mathbf{K}_{x}^{2} - \mathbf{E}} & {- \mathbf{K}_{x}\mathbf{K}_{y}} \end{bmatrix}.} \end{array}$$(5.202)

Substituting Eq. (5.200) into the derivative of both sides of Eq. (5.199) with respect to *k*[0]*z*, we obtain

$$\begin{array}{l} {\begin{bmatrix} \mathbf{S}_{y}^{\prime\prime} \\ \mathbf{S}_{x}^{\prime\prime} \end{bmatrix} = \mathbf{F}\mathbf{G}\begin{bmatrix} \mathbf{S}_{y} \\ \mathbf{S}_{x} \end{bmatrix},} \end{array}$$(5.203)

$$\begin{array}{l} {\mathbf{F}\mathbf{G} = \begin{bmatrix} {\mathbf{K}_{x}^{2} + (\mathbf{K}_{y}\mathbf{E}^{- 1}\mathbf{K}_{y} - \mathbf{I})\mathbf{E}} & {\mathbf{K}_{y}(\mathbf{E}^{- 1}\mathbf{K}_{x}\mathbf{E} - \mathbf{K}_{x})} \\ {\mathbf{K}_{x}(\mathbf{E}^{- 1}\mathbf{K}_{y}\mathbf{E} - \mathbf{K}_{y})} & {\mathbf{K}_{y}^{2} + (\mathbf{K}_{x}\mathbf{E}^{- 1}\mathbf{K}_{x} - \mathbf{I})\mathbf{E}} \end{bmatrix}.} \end{array}$$(5.204)

Similarly, substituting Eq. (5.199) into the derivative of both sides of Eq. (5.200) with respect to *k*[0]*z* yields

$$\begin{array}{l} {\begin{bmatrix} \mathbf{U}_{y}^{\prime\prime} \\ \mathbf{U}_{x}^{\prime\prime} \end{bmatrix} = \mathbf{G}\mathbf{F}\begin{bmatrix} \mathbf{U}_{y} \\ \mathbf{U}_{x} \end{bmatrix},} \end{array}$$(5.205)

$$\begin{array}{l} {\mathbf{G}\mathbf{F} = \begin{bmatrix} {\mathbf{K}_{y}^{2} + \mathbf{E}(\mathbf{K}_{x}\mathbf{E}^{- 1}\mathbf{K}_{x} - \mathbf{I})} & {(\mathbf{K}_{x} - \mathbf{E}\mathbf{K}_{x}\mathbf{E}^{- 1})\mathbf{K}_{y}} \\ {(\mathbf{K}_{y} - \mathbf{E}\mathbf{K}_{y}\mathbf{E}^{- 1})\mathbf{K}_{x}} & {\mathbf{K}_{x}^{2} + \mathbf{E}(\mathbf{K}_{y}\mathbf{E}^{- 1}\mathbf{K}_{y} - \mathbf{I})} \end{bmatrix}.} \end{array}$$(5.206)

For a homogeneous layer without grating and with dielectric constant *ε*

$$\begin{array}{l} {\mathbf{F} = \begin{bmatrix} {\frac{1}{\varepsilon}\mathbf{K}_{y}\mathbf{K}_{x}} & {\mathbf{I} - \frac{1}{\varepsilon}\mathbf{K}_{y}^{2}} \\ {\frac{1}{\varepsilon}\mathbf{K}_{x}^{2} - \mathbf{I}} & {- \frac{1}{\varepsilon}\mathbf{K}_{x}\mathbf{K}_{y}} \end{bmatrix},} \end{array}$$(5.207)

$$\begin{array}{l} {\mathbf{G} = \begin{bmatrix} {\mathbf{K}_{x}\mathbf{K}_{y}} & {\varepsilon\mathbf{I} - \mathbf{K}_{y}^{2}} \\ {\mathbf{K}_{x}^{2} - \varepsilon\mathbf{I}} & {- \mathbf{K}_{x}\mathbf{K}_{y}} \end{bmatrix},} \end{array}$$(5.208)

Page 108then,

$$\begin{array}{l} {\mathbf{F}\mathbf{G} = \begin{bmatrix} {\mathbf{K}_{x}^{2} + \mathbf{K}_{y}^{2} - \varepsilon\mathbf{I}} & \mathbf{O} \\ \mathbf{O} & {\mathbf{K}_{x}^{2} + \mathbf{K}_{y}^{2} - \varepsilon\mathbf{I}} \end{bmatrix}.} \end{array}$$(5.209)

Since this matrix is a diagonal matrix, we can omit the eigenvalue calculations required below.

Let *q*[*j*]² be the eigenvalue of the matrix **F****G** in Eq. (5.203) and *w*[*j**k*] be the element of the eigenvector (where *j*, *k* = 1, 2, …, 2(2*N* + 1)²), **S**[*x*] and **S**[*y*] are given by

$$\begin{array}{l} {S_{y,k}(z) = \sum\limits_{j = 1}^{2(2N + 1)^{2}}w_{jk}\lbrack u_{j}\exp(k_{0}q_{j}z) + d_{j}\exp( - k_{0}q_{j}z)\rbrack,{for}\, k = 1,\ldots,(2N + 1)^{2},} \end{array}$$(5.210)

$$\begin{array}{l} {S_{x,k}(z) = \sum\limits_{j = 1}^{2(2N + 1)^{2}}w_{jk}\lbrack u_{j}\exp(k_{0}q_{j}z) + d_{j}\exp( - k_{0}q_{j}z)\rbrack,} \\ {{for}\, k = 1,\ldots,(2N + 1)^{2},} \end{array}$$(5.211)

where *S*[*x*, *k*] and *S*[*y*, *k*] are the *k*-th element of vectors **S**[*x*] and **S**[*y*], respectively. Note that *q[j]* is used here as a convention, but this quantity corresponds to *i**k*[*z**j*]/*k*[0] in the case of a 1D grating.

Equations (5.210) and (5.211) can be written in matrix form as

$$\begin{array}{l} {\begin{bmatrix} \mathbf{S}_{y} \\ \mathbf{S}_{x} \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix}.} \end{array}$$(5.212)

Substituting Eq. (5.212) into Eq. (5.199) yields

$$\begin{array}{l} {\begin{bmatrix} \mathbf{U}_{y} \\ \mathbf{U}_{x} \end{bmatrix} = \mathbf{F}^{- 1}\begin{bmatrix} {\mathbf{Q}\mathbf{W}} & {- \mathbf{Q}\mathbf{W}} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix},} \end{array}$$(5.213)

and finally the following equation is obtained:

$$\begin{array}{l} {\begin{bmatrix} \mathbf{S}_{y} \\ \mathbf{S}_{x} \\ \mathbf{U}_{y} \\ \mathbf{U}_{x} \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \\ {\mathbf{F}^{- 1}\mathbf{Q}\mathbf{W}} & {- \mathbf{F}^{- 1}\mathbf{Q}\mathbf{W}} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix}.} \end{array}$$(5.214)

In Eq. (5.214), with

$$\begin{array}{l} {\mathbf{S} = \begin{bmatrix} \mathbf{S}_{y} \\ \mathbf{S}_{x} \end{bmatrix},} \end{array}$$(5.215)

$$\begin{array}{l} {\mathbf{U} = \begin{bmatrix} \mathbf{U}_{y} \\ \mathbf{U}_{x} \end{bmatrix},} \end{array}$$(5.216)

we obtain the following equation:

$$\begin{array}{l} {\begin{bmatrix} \mathbf{S} \\ \mathbf{U} \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \\ \mathbf{V} & {- \mathbf{V}} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix},} \end{array}$$(5.217)

Page 109where **V** = **F**^(−1)**Q****W**. This equation has the same form as that for a 1D grating. Therefore, the same manner can be used to obtain the boundary conditions as for the S matrix in the symmetric case.

### 5.3.2 Improvement of convergence

When considering convergence, Lalanne [[28](#ref01.xhtml_refbib_28)] suggested that

$$\begin{array}{l} {\mathbf{G}^{\dagger} = \begin{bmatrix} {\mathbf{K}_{x}\mathbf{K}_{y}} & {\mathbf{A}^{- 1} - \mathbf{K}_{y}^{2}} \\ {\mathbf{K}_{x}^{2} - \mathbf{E}} & {- \mathbf{K}_{x}\mathbf{K}_{y}} \end{bmatrix}} \end{array}$$(5.218)

should be used instead of **G**, as in the case of TM polarization in a 1D grating. However, this has not been very successful. On the other hand, Li [[35](#ref01.xhtml_refbib_35)] proposed the correct way to obtain the Toeplitz matrix of the Fourier series of the distribution of the dielectric constant. Here we introduce new symbols ⌈⋅⌉ and ⌊⋅⌋ as follows:

$$\begin{array}{l} {\lceil\varepsilon\rceil_{mn} = \frac{1}{\Lambda_{x}}\int_{0}^{\Lambda_{x}}\varepsilon(x,y)\exp\lbrack - i(m - n)K_{x}x\rbrack dx,} \end{array}$$(5.219)

$$\begin{array}{l} {\lfloor\varepsilon\rfloor_{mn} = \frac{1}{\Lambda_{y}}\int_{0}^{\Lambda_{y}}\varepsilon(x,y)\exp\lbrack - i(m - n)K_{y}y\rbrack dy.} \end{array}$$(5.220)

The obtained ⌈⋅⌉ and ⌊⋅⌋ are functions of *y* and *x*, respectively. We further define ⌊⌈⋅⌉⌋ and ⌈⌊⋅⌋⌉ as follows,

$$\begin{array}{l} {\lfloor\lceil\varepsilon\rceil\rfloor_{mn,pq} = \lfloor\{\lceil 1/\varepsilon\rceil^{- 1}\}_{mp}\rfloor_{nq} = \frac{1}{\Lambda_{y}}\int_{0}^{\Lambda_{y}}\{\lceil 1/\varepsilon\rceil^{- 1}\}_{mp}(y)\exp\lbrack - i(n - q)K_{y}y\rbrack dy,} \end{array}$$(5.221)

$$\begin{array}{l} {\lceil\lfloor\varepsilon\rfloor\rceil_{mn,pq} = \lceil\{\lfloor 1/\varepsilon\rfloor^{- 1}\}_{nq}\rceil_{mp} = \frac{1}{\Lambda_{x}}\int_{0}^{\Lambda_{x}}\{\lfloor 1/\varepsilon\rfloor^{- 1}\}_{nq}(x)\exp\lbrack - i(m - p)K_{x}x\rbrack dx.} \end{array}$$(5.222)

Using these, we introduce an alternative **G** defined by

$$\begin{array}{l} {\mathbf{G}^{\ddagger} = \begin{bmatrix} {\mathbf{K}_{x}\mathbf{K}_{y}} & {\lfloor\lceil\mathbf{\varepsilon}\rceil\rfloor - \mathbf{K}_{y}^{2}} \\ {\mathbf{K}_{x}^{2} - \lceil\lfloor\mathbf{\varepsilon}\rfloor\rceil} & {- \mathbf{K}_{x}\mathbf{K}_{y}} \end{bmatrix}.} \end{array}$$(5.223)

Next, we show the specific form of the matrix. We will discuss the case of ⌊⌈**ε**⌉⌋. First, 1/*ε*(*x*, *y*) is sampled equally spaced in two dimensions on the unit cell. The number of samplings is *M* × *M*. However, *M* > 4*N* + 1 must be satisfied in order to construct the Toeplitz matrix. Then, at each sampling point *y* = *y*[*p*] in the *y*-direction, calculate the Fourier coefficients from the −2*N* th order to the 2*N*th order with respect to *x*, create the Toeplitz matrix, and obtain its inverse matrix **α**(*y*[*p*]). Then, the elements *α*[*m**n*](*y*[*p*]) of this inverse Page 110matrix are arranged in a single row. For all *y[p]*, we obtain the following matrix:

$$\begin{array}{ll} \ & {\lceil 1/\mathbf{\varepsilon}\rceil^{- 1} =} \\ \ & {\left\lbrack \!\!\begin{matrix} {\alpha_{11}(y_{1})\ \ } & {\alpha_{12}(y_{1})\ \ } & {\ldots\ \ } & {\alpha_{1,2N + 1}(y_{1})\ \ } & {\alpha_{21}(y_{1})\ \ } & {\ldots\ \ } & {\alpha_{2N + 1,2N + 1}(y_{1})} \\ {\alpha_{11}(y_{2})\ \ } & {\alpha_{12}(y_{2})\ \ } & {\ldots\ \ } & {\alpha_{1,2N + 1}(y_{2})\ \ } & {\alpha_{21}(y_{2})\ \ } & {\ldots\ \ } & {\alpha_{2N + 1,2N + 1}(y_{2})} \\ {\vdots \ \ } & {\vdots \ \ } & {\ \ } & {\vdots \ \ } & {\vdots \ \ } & {\ \ } & \vdots \\ {\vdots \ \ } & {\vdots \ \ } & {\ \ } & {\vdots \ \ } & {\vdots \ \ } & {\ \ } & \vdots \\ {\alpha_{11}(y_{M})\ \ } & {\alpha_{12}(y_{M})\ \ } & {\ldots\ \ } & {\alpha_{1,2N + 1}(y_{M})\ \ } & {\alpha_{21}(y_{M})\ \ } & {\ldots\ \ } & {\alpha_{2N + 1,2N + 1}(y_{M})} \end{matrix}\!\! \right\rbrack.} \end{array}$$(5.224)

Next, the Fourier coefficients are computed with respect to *y* (in the vertical direction of the above matrix) and left to the ±2*N* th order, we obtain

$$\begin{array}{l} {\mathcal{F}_{y}\left( \lceil 1/\mathbf{\varepsilon}\rceil^{- 1} \right) = \left\lbrack \!\!\begin{matrix} {\beta_{11}^{( - 2N)}\ \ } & {\beta_{12}^{( - 2N)}\ \ } & {\ldots\ \ } & {\beta_{1,2N + 1}^{( - 2N)}\ \ } & {\beta_{21}^{( - 2N)}\ \ } & {\ldots\ \ } & \beta_{2N + 1,2N + 1}^{( - 2N)} \\ {\vdots \ \ } & {\vdots \ \ } & {\ddots \ \ } & {\vdots \ \ } & {\vdots \ \ } & {\ddots \ \ } & \vdots \\ {\beta_{11}^{( - 1)}\ \ } & {\beta_{12}^{( - 1)}\ \ } & {\ldots\ \ } & {\beta_{1,2N + 1}^{( - 1)}\ \ } & {\beta_{21}^{( - 1)}\ \ } & {\ldots\ \ } & \beta_{2N + 1,2N + 1}^{( - 1)} \\ {\beta_{11}^{(0)}\ \ } & {\beta_{12}^{(0)}\ \ } & {\ldots\ \ } & {\beta_{1,2N + 1}^{(0)}\ \ } & {\beta_{21}^{(0)}\ \ } & {\ldots\ \ } & \beta_{2N + 1,2N + 1}^{(0)} \\ {\beta_{11}^{(1)}\ \ } & {\beta_{12}^{(1)}\ \ } & {\ldots\ \ } & {\beta_{1,2N + 1}^{(1)}\ \ } & {\beta_{21}^{(1)}\ \ } & {\ldots\ \ } & \beta_{2N + 1,2N + 1}^{(1)} \\ {\vdots \ \ } & {\vdots \ \ } & {\ddots \ \ } & {\vdots \ \ } & {\vdots \ \ } & {\ddots \ \ } & \vdots \\ {\beta_{11}^{(2N)}\ \ } & {\beta_{12}^{(2N)}\ \ } & {\ldots\ \ } & {\beta_{1,2N + 1}^{(2N)}\ \ } & {\beta_{21}^{(2N)}\ \ } & {\ldots\ \ } & \beta_{2N + 1,2N + 1}^{(2N)} \end{matrix}\!\! \right\rbrack,} \end{array}$$(5.225)

where ℱ[*y*] denotes the discrete Fourier transform in the *y*-direction. Matrix ⌊⌈**ε**⌉⌋ is obtained by rearranging these elements as follows:

$$\begin{array}{l} {\lfloor\lceil\mathbf{\varepsilon}\rceil\rfloor = \begin{bmatrix} \mathbf{\beta}^{(0)} & \mathbf{\beta}^{( - 1)} & \ldots & \mathbf{\beta}^{( - 2N)} \\ \mathbf{\beta}^{(1)} & \mathbf{\beta}^{(0)} & \ldots & \mathbf{\beta}^{( - 2N + 1)} \\ \vdots & \vdots & \ddots & \vdots \\ \mathbf{\beta}^{(2N)} & \mathbf{\beta}^{(2N - 1)} & \ldots & \mathbf{\beta}^{(0)} \end{bmatrix}} \end{array},$$(5.226)

where

$$\begin{array}{l} {\mathbf{\beta}^{(n)} = \begin{bmatrix} \beta_{11}^{(n)} & \beta_{12}^{(n)} & \ldots & \beta_{1,2N + 1}^{(n)} \\ \beta_{21}^{(n)} & \beta_{22}^{(n)} & \ldots & \beta_{2,2N + 1}^{(n)} \\ \vdots & \vdots & \ddots & \vdots \\ \beta_{2N + 1,1}^{(n)} & \beta_{2N + 1,2}^{(n)} & \ldots & \beta_{2N + 1,2N + 1}^{(n)} \end{bmatrix}.} \end{array}$$(5.227)

Matrix ⌈⌊**ε**⌋⌉ is obtained by rearranging the order of the operations on *x* and Page 111on *y* in a similar calculation. That is

$$\begin{array}{ll} \ & {\mathcal{F}_{x}\left( \lfloor 1/\mathbf{\varepsilon}\rfloor^{- 1} \right) =} \\ \ & {\left\lbrack \!\!\begin{matrix} {\gamma_{11}^{( - 2N)}\ \ } & {\ldots\ \ } & {\gamma_{11}^{( - 1)}\ \ } & {\gamma_{11}^{(0)}\ \ } & {\gamma_{11}^{(1)}\ \ } & {\ldots\ \ } & \gamma_{11}^{(2N)} \\ {\gamma_{12}^{( - 2N)}\ \ } & {\ldots\ \ } & {\gamma_{12}^{( - 1)}\ \ } & {\gamma_{12}^{(0)}\ \ } & {\gamma_{12}^{(1)}\ \ } & {\ldots\ \ } & \gamma_{12}^{(2N)} \\ {\vdots \ \ } & {\ddots \ \ } & {\vdots \ \ } & {\vdots \ \ } & {\vdots \ \ } & {\ddots \ \ } & \vdots \\ {\gamma_{1,2N + 1}^{( - 2N)}\ \ } & {\ldots\ \ } & {\gamma_{1,2N + 1}^{( - 1)}\ \ } & {\gamma_{1,2N + 1}^{(0)}\ \ } & {\gamma_{1,2N + 1}^{(1)}\ \ } & {\ldots\ \ } & \gamma_{1,2N + 1}^{(2N)} \\ {\gamma_{21}^{( - 2N)}\ \ } & {\ldots\ \ } & {\gamma_{21}^{( - 1)}\ \ } & {\gamma_{21}^{(0)}\ \ } & {\gamma_{21}^{(1)}\ \ } & {\ldots\ \ } & \gamma_{21}^{(2N)} \\ {\vdots \ \ } & {\ddots \ \ } & {\vdots \ \ } & {\vdots \ \ } & {\vdots \ \ } & {\ddots \ \ } & \vdots \\ {\gamma_{2N + 1,2N + 1}^{( - 2N)}\ \ } & {\ldots\ \ } & {\gamma_{2N + 1,2N + 1}^{( - 1)}\ \ } & {\gamma_{2N + 1,2N + 1}^{(0)}\ \ } & {\gamma_{2N + 1,2N + 1}^{(1)}\ \ } & {\ldots\ \ } & \gamma_{2N + 1,2N + 1}^{(2N)} \end{matrix}\!\! \right\rbrack.} \end{array}$$(5.228)

Finally,

$$\begin{array}{l} {\lceil\lfloor\mathbf{\varepsilon}\rfloor\rceil = \begin{bmatrix} \mathbf{\gamma}_{11} & \mathbf{\gamma}_{12} & \ldots & \mathbf{\gamma}_{1,2N + 1} \\ \mathbf{\gamma}_{21} & \mathbf{\gamma}_{22} & \ldots & \mathbf{\gamma}_{2,2N + 1} \\ \vdots & \vdots & \ddots & \vdots \\ \mathbf{\gamma}_{2N + 1,1} & \mathbf{\gamma}_{2N + 1,2} & \ldots & \mathbf{\gamma}_{2N + 1,2N + 1} \end{bmatrix}} \end{array},$$(5.229)

$$\begin{array}{l} {\mathbf{\gamma}_{mn} = \begin{bmatrix} \gamma_{mn}^{(0)} & \gamma_{mn}^{( - 1)} & \ldots & \gamma_{mn}^{( - 2N)} \\ \gamma_{mn}^{(1)} & \gamma_{mn}^{(0)} & \ldots & \gamma_{mn}^{( - 2N + 1)} \\ \vdots & \vdots & \ddots & \vdots \\ \gamma_{mn}^{(2N)} & \gamma_{mn}^{(2N - 1)} & \ldots & \gamma_{mn}^{(0)} \end{bmatrix}.} \end{array}$$(5.230)

### 5.3.3 Two-dimensional gratings in an oblique coordinate system

In the case of a triangular lattice, an oblique coordinate system as shown in [Figure 5.5](#chapter5.xhtml_fig5_5) is more convenient than a Cartesian coordinate system. When the same diffraction order is used in the calculation of triangular lattice, the results using the oblique coordinate system are $\sqrt{3}$ times higher accuracy than those using the Cartesian coordinate system.

![A lattice diagram shows two coordinate systems. The main axes x and y define directions with lattice spacing lambda 1 and lambda 2\. An angled axis x 2 is rotated by angle zeta. Basis vectors b 1 and b 2 are drawn from the origin, along with b 1 prime and b 2 prime. Circles are arranged in a periodic pattern across the grid. The vector directions and spacing define the unit cell geometry.](images/fig5_5.jpg)

Figure 5.5 Oblique coordinate system. [⏎](#chapter5.xhtml_b5fig5_5)

The RCWA method in an oblique coordinate system has been proposed by Li [[35](#ref01.xhtml_refbib_35)]. Consider the coordinate system shown in [Figure 5.5](#chapter5.xhtml_fig5_5), where *x*[3] is perpendicular to the paper surface. In the case of a triangular lattice, *d*[1] = *d*[2] and *ζ* = 30^∘, but this method can handle other than *ζ* = 30^∘. In the Cartesian coordinate system, the basis vectors of the real space and those of the reciprocal lattice space are in the same direction. However, in an oblique coordinate system, they are not in the same direction. Here, the concepts of covariant vectors and contravariant vectors are used. Covariant basis vectors are represented by **b**[1], **b**[2], and **b**[3]. On the other hand, the contravariant basis Page 112vectors are represented by **b**¹, **b**², and **b**³ (see [Figure 5.5](#chapter5.xhtml_fig5_5)). The relation between the two is as follows:

$$\begin{array}{l} {\mathbf{b}_{i} \cdot \mathbf{b}^{j} = \delta_{i}^{j},} \end{array}$$(5.231)

where *δ*[*i*]^(*j*) is Kronecker's delta. Using these basis vectors, any vector **A** can be expressed as follows:

$$\begin{array}{l} {\mathbf{A} = x_{1}\mathbf{b}^{1} + x_{2}\mathbf{b}^{2} + x_{3}\mathbf{b}^{3} = x^{1}\mathbf{b}_{1} + x^{2}\mathbf{b}_{2} + x^{3}\mathbf{b}_{3}.} \end{array}$$(5.232)

As a rule, superscript vectors have subscript coefficients and subscript vectors have superscript coefficients.

The coordinate vectors are represented by covariant basis vectors, and electric field, magnetic field, and wave vectors are represented by contravariant basis vectors. That is, the wave vector **k** is represented by

$$\begin{array}{l} {\mathbf{k} = \alpha\mathbf{b}^{1} + \beta\mathbf{b}^{2} + \gamma\mathbf{b}^{3}.} \end{array}$$(5.233)

The relationship between the wave vector [*k*[1], *k*[2], *k*[3]] in the oblique coordinate system and the wave vector [*k*[*x*], *k*[*y*], *k*[*z*]] in the Cartesian coordinate system is given by

$$\begin{array}{ll} k_{x} & {= \alpha,} \end{array}$$(5.234)

$$\begin{array}{ll} k_{y} & {= (\beta - \alpha\sin\zeta)/\cos\zeta = \beta\sec\zeta - \alpha\tan\zeta,} \end{array}$$(5.235)

$$\begin{array}{ll} k_{z} & {= \gamma.} \end{array}$$(5.236)

From these relations,

$$\begin{array}{l} {|\mathbf{k}|^{2} = \frac{\alpha^{2} + \beta^{2} - 2\alpha\beta\sin\zeta}{\cos^{2}\zeta} + \gamma^{2}} \end{array}$$(5.237)

Page 113is obtained.

The electric and magnetic fields are written in layer *l* as follows:

$$\begin{array}{l} {\mathbf{E}^{(l)} = \sum\limits_{m,n}\lbrack S_{1mn}^{(l)}(z)\hat{\mathbf{x}_{1}} + S_{2mn}^{(l)}(x_{3})\hat{\mathbf{x}_{2}} + S_{3mn}^{(l)}(x_{3})\hat{\mathbf{x}_{3}}\rbrack\exp\lbrack i(k_{1m}x_{1} + k_{2n}x_{2})\rbrack,} \end{array}$$(5.238)

$$\begin{array}{ll} \mathbf{H}^{(l)} & {= i\left( \frac{\varepsilon_{0}}{\mu_{0}} \right)^{1/2}} \\ \ & {\times \sum\limits_{m,n}\lbrack U_{1mn}^{(l)}(x_{3})\hat{\mathbf{x}_{1}} + U_{2mn}^{(l)}(x_{3})\hat{\mathbf{x}_{2}} + U_{3mn}^{(l)}(x_{3})\hat{\mathbf{x}_{3}}\rbrack\exp\lbrack i(k_{1m}x_{1} + k_{2n}x_{2})\rbrack,} \end{array}$$(5.239)

where *k*[1*m*] = *k*[10] + *m**K*[1], *k*[2*n*] = *k*[20] + *n**K*[2], *K*[1] = 2*π*/*Λ*[1], and *K*[2] = 2*π*/*Λ*[2]. *k*[10] and *k*[20] are the components of the in-plane wave vector of the incident light. As before, the superscript (*l*) on the right shoulder is omitted hereafter. From Maxwell's equations (Faraday's equation, Eq. (5.4)),

$$\begin{array}{l} {\frac{\partial E_{3}}{\partial x_{2}} - \frac{\partial E_{2}}{\partial x_{3}} = i\omega\mu_{0}\sec\zeta(H_{1} - \sin\zeta H_{2}),} \end{array}$$(5.240)

$$\begin{array}{l} {\frac{\partial E_{1}}{\partial x_{3}} - \frac{\partial E_{3}}{\partial x_{1}} = i\omega\mu_{0}\sec\zeta(H_{2} - \sin\zeta H_{1}),} \end{array}$$(5.241)

$$\begin{array}{l} {\frac{\partial E_{2}}{\partial x_{1}} - \frac{\partial E_{1}}{\partial x_{2}} = i\omega\mu_{0}\cos\zeta H_{3}} \end{array}$$(5.242)

are obtained. Substituting Eqs. (5.238) and (5.239) into Eqs. (5.240), (5.41), and (5.242), we obtain the following matrix equations:

$$\begin{array}{l} {i\mathbf{K}_{2}\mathbf{S}_{3} - \mathbf{S}_{2}^{\prime} = - \sec\zeta(\mathbf{U}_{1} - \sin\zeta\mathbf{U}_{2}),} \end{array}$$(5.243)

$$\begin{array}{l} {\mathbf{S}_{1}^{\prime} - i\mathbf{K}_{1}\mathbf{S}_{3} = - \sec\zeta(\mathbf{U}_{2} - \sin\zeta\mathbf{U}_{1}),} \end{array}$$(5.244)

$$\begin{array}{l} {i\mathbf{K}_{1}\mathbf{S}_{2} - i\mathbf{K}_{2}\mathbf{S}_{1} = - \cos\zeta\mathbf{U}_{3},} \end{array}$$(5.245)

where prime ^′ denotes the derivative with respect to *k*[0]*x*[3]. Matrices **K**[1] and **K**[2] are diagonal ones of *k*[1*m*]/*k*[0] and *k*[2*n*]/*k*[0], respectively.

From Maxwell's equations (Ampere's equation, Eq. (5.7)),

$$\begin{array}{l} {\frac{\partial H_{3}}{\partial x_{2}} - \frac{\partial H_{2}}{\partial x_{3}} = - i\omega\varepsilon_{0}\varepsilon(x_{1},x_{2})\sec\zeta(E_{1} - \sin\zeta E_{2}),} \end{array}$$(5.246)

$$\begin{array}{l} {\frac{\partial H_{1}}{\partial x_{3}} - \frac{\partial H_{3}}{\partial x_{1}} = - i\omega\varepsilon_{0}\varepsilon(x_{1},x_{2})\sec\zeta(E_{2} - \sin\zeta E_{1}),} \end{array}$$(5.247)

$$\begin{array}{l} {\frac{\partial H_{2}}{\partial x_{1}} - \frac{\partial H_{1}}{\partial x_{2}}, = - i\omega\varepsilon_{0}\varepsilon(x_{1},x_{2})\cos\zeta E_{3}} \end{array}$$(5.248)

Page 114are obtained. Next, we express the dielectric constant *ε*(*x*[1], *x*[2]) as its Fourier series as

$$\begin{array}{l} {\varepsilon(x_{1},x_{2}) = \sum\limits_{p,q}\varepsilon_{p,q}\exp\lbrack i(pK_{1}x_{1} + qK_{2}x_{2})\rbrack.} \end{array}$$(5.249)

Substituting Eqs. (5.238), (5.239), and (5.249) into Eqs. (5.246), (5.247), and (5.248), we obtain

$$\begin{array}{l} {i\mathbf{K}_{2}\mathbf{U}_{3} - \mathbf{U}_{2}^{\prime} = - \mathbf{E}\sec\zeta(\mathbf{S}_{1} - \sin\zeta\mathbf{S}_{2})} \end{array}$$(5.250)

$$\begin{array}{l} {\mathbf{U}_{1}^{\prime} - i\mathbf{K}_{1}\mathbf{U}_{3} = - \mathbf{E}\sec\zeta(\mathbf{S}_{2} - \sin\zeta\mathbf{S}_{1})} \end{array}$$(5.251)

$$\begin{array}{l} {i\mathbf{K}_{1}\mathbf{U}_{2} - i\mathbf{K}_{2}\mathbf{U}_{1} = - \mathbf{E}\cos\zeta\mathbf{S}_{3}} \end{array}$$(5.252)

in matrix form, where the matrix **E** is obtained by replacing *ε*[*p*, *q*] in Eqs. (5.196) and (5.197) by *ε*[*p*, *q*] in Eq. (5.249).

From Eqs. (5.243), (5.244), and (5.252), eliminating **S**[3] yields

$$\begin{array}{l} {\cos\zeta\left\lbrack \!\!\begin{matrix} \mathbf{S}_{2}^{\prime} \\ \mathbf{S}_{1}^{\prime} \end{matrix}\!\! \right\rbrack = \mathbf{F}\left\lbrack \!\!\begin{matrix} \mathbf{U}_{2} \\ \mathbf{U}_{1} \end{matrix}\!\! \right\rbrack = \left\lbrack \!\!\begin{matrix} {\mathbf{K}_{2}\mathbf{E}^{- 1}\mathbf{K}_{1} - \sin\zeta\mathbf{I}} & {\mathbf{I} - \mathbf{K}_{2}\mathbf{E}^{- 1}\mathbf{K}_{2}} \\ {\mathbf{K}_{1}\mathbf{E}^{- 1}\mathbf{K}_{1} - \mathbf{I}} & {\sin\zeta\mathbf{I} - \mathbf{K}_{1}\mathbf{E}^{- 1}\mathbf{K}_{2}} \end{matrix}\!\! \right\rbrack\left\lbrack \!\!\begin{matrix} \mathbf{U}_{2} \\ \mathbf{U}_{1} \end{matrix}\!\! \right\rbrack.} \end{array}$$(5.253)

Similarly, from Eqs. (5.245), (5.250), and (5.251), eliminating **U**[3] yields

$$\begin{array}{l} {\cos\zeta\begin{bmatrix} \mathbf{U}_{2}^{\prime} \\ \mathbf{U}_{1}^{\prime} \end{bmatrix} = \mathbf{G}\begin{bmatrix} S_{2} \\ \mathbf{S}_{1} \end{bmatrix} = \begin{bmatrix} {\mathbf{K}_{1}\mathbf{K}_{2} - \sin\zeta\mathbf{E}} & {\mathbf{E} - \mathbf{K}_{2}^{2}} \\ {\mathbf{K}_{1}^{2} - \mathbf{E}} & {\sin\zeta\mathbf{E} - \mathbf{K}_{1}\mathbf{K}_{2}} \end{bmatrix}\begin{bmatrix} \mathbf{S}_{2} \\ \mathbf{S}_{1} \end{bmatrix}.} \end{array}$$(5.254)

Substituting Eq. (5.254) into the derivative of both sides of Eq. (5.253) with respect to *k*[0]*x*[3], we obtain

$$\begin{array}{l} {\cos^{2}\zeta\begin{bmatrix} \mathbf{S}_{2}^{\prime\prime} \\ \mathbf{S}_{1}^{\prime\prime} \end{bmatrix} = \mathbf{F}\mathbf{G}\begin{bmatrix} \mathbf{S}_{2} \\ \mathbf{S}_{1} \end{bmatrix}.} \end{array}$$(5.255)

For a homogeneous dielectric constant layer with no modulation,

$$\begin{array}{l} {\mathbf{F} = \begin{bmatrix} {\frac{1}{\varepsilon}\mathbf{K}_{1}\mathbf{K}_{2} - \sin\zeta\mathbf{I}} & {\mathbf{I} - \frac{1}{\varepsilon}\mathbf{K}_{2}^{2}} \\ {\frac{1}{\varepsilon}\mathbf{K}_{1}^{2} - \mathbf{I}} & {\sin\zeta\mathbf{I} - \frac{1}{\varepsilon}\mathbf{K}_{1}\mathbf{K}_{2}} \end{bmatrix},} \end{array}$$(5.256)

$$\begin{array}{l} {\mathbf{G} = \begin{bmatrix} {\mathbf{K}_{1}\mathbf{K}_{2} - \varepsilon\sin\zeta\mathbf{I}} & {\varepsilon\mathbf{I} - \mathbf{K}_{2}^{2}} \\ {\mathbf{K}_{1}^{2} - \varepsilon\mathbf{I}} & {\varepsilon\sin\zeta\mathbf{I} - \mathbf{K}_{1}\mathbf{K}_{2}} \end{bmatrix},} \end{array}$$(5.257)

$$\begin{array}{l} {\mathbf{F}\mathbf{G} = \left\lbrack \!\!\begin{matrix} {\mathbf{K}_{1}^{2} + \mathbf{K}_{2}^{2} - 2\sin\zeta\mathbf{K}_{1}\mathbf{K}_{2} - \varepsilon\cos^{2}\zeta\mathbf{I}} & \mathbf{O} \\ \mathbf{O} & {\mathbf{K}_{1}^{2} + \mathbf{K}_{2}^{2} - 2\sin\zeta\mathbf{K}_{1}\mathbf{K}_{2} - \varepsilon\cos^{2}\zeta\mathbf{I}} \end{matrix}\!\! \right\rbrack.} \end{array}$$(5.258)

To improve convergence, instead of **G**

$$\begin{array}{l} {\mathbf{G}^{\ddagger} = \begin{bmatrix} {\mathbf{K}_{1}\mathbf{K}_{2} - \sin\zeta\mathbf{A}^{- 1}} & {(\cos^{2}\zeta\lfloor\lceil\mathbf{\varepsilon}\rceil\rfloor + \sin^{2}\zeta\mathbf{A}^{- 1}) - \mathbf{K}_{2}^{2}} \\ {\mathbf{K}_{1}^{2} - (\cos^{2}\zeta\lceil\lfloor\mathbf{\varepsilon}\rfloor\rceil + \sin^{2}\zeta\mathbf{A}^{- 1})} & {\sin\zeta\mathbf{A}^{- 1} - \mathbf{K}_{1}\mathbf{K}_{2}} \end{bmatrix}} \end{array}$$(5.259)

Page 115can be used, where the matrix **A** is obtained by replacing *ε*[*p*, *q*] in Eqs. (5.196) and (5.197) by the Fourier coefficients *ε̃*[*p*, *q*] of the reciprocal of the dielectric constant given by

$$\begin{array}{l} {\frac{1}{\varepsilon(x_{1},x_{2})} = \sum\limits_{p,q}{\widetilde{\varepsilon}}_{p,q}\exp\lbrack i(pK_{1}x_{1} + qK_{2}x_{2})\rbrack.} \end{array}$$(5.260)

Let *q*[*j*]²cos²*ζ* be the eigenvalues of the matrix **F****G** in Eq. (5.255) and *w*[*j**k*] the eigenvectors (*j*, *k* = 1, 2, …, 2(2*N* + 1)²), **S**[1] and **S**[2] are given by

$$\begin{array}{l} {S_{2,k}(x_{3}) = \sum\limits_{j = 1}^{2(2N + 1)^{2}}w_{jk}\lbrack u_{j}\exp(k_{0}q_{j}x_{3}) + d_{j}\exp( - k_{0}q_{j}x_{3})\rbrack,} \\ {{for}\, k = 1,\ldots,(2N + 1)^{2},} \end{array}$$(5.261)

$$\begin{array}{l} {S_{1,k}(x_{3}) = \sum\limits_{j = 1}^{2(2N + 1)^{2}}w_{jk}\lbrack u_{j}\exp(k_{0}q_{j}x_{3}) + d_{j}\exp( - k_{0}q_{j}x_{3})\rbrack,} \\ {{for}\, k = 1,\ldots,(2N + 1)^{2},} \end{array}$$(5.262)

respectively. The above two can be written in matrix form as

$$\begin{array}{l} {\begin{bmatrix} \mathbf{S}_{2} \\ \mathbf{S}_{1} \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix}.} \end{array}$$(5.263)

Substituting Eq. (5.263) into Eq. (5.253) yields

$$\begin{array}{l} {\begin{bmatrix} \mathbf{U}_{2} \\ \mathbf{U}_{1} \end{bmatrix} = \cos\zeta\mathbf{F}^{- 1}\begin{bmatrix} {\mathbf{Q}\mathbf{W}} & {- \mathbf{Q}\mathbf{W}} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix}} \end{array}$$(5.264)

and finally the following equation is obtained:

$$\begin{array}{l} {\begin{bmatrix} \mathbf{S}_{2} \\ \mathbf{S}_{1} \\ \mathbf{U}_{2} \\ \mathbf{U}_{1} \end{bmatrix} = \begin{bmatrix} \mathbf{W} & \mathbf{W} \\ {\cos\zeta\mathbf{F}^{- 1}\mathbf{Q}\mathbf{W}} & {- \cos\zeta\mathbf{F}^{- 1}\mathbf{Q}\mathbf{W}} \end{bmatrix}\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix}.} \end{array}$$(5.265)

In Eq. (5.265), letting

$$\begin{array}{l} {\mathbf{S} = \begin{bmatrix} \mathbf{S}_{2} \\ \mathbf{S}_{1} \end{bmatrix}} \end{array}$$(5.266)

$$\begin{array}{l} {\mathbf{U} = \begin{bmatrix} \mathbf{U}_{2} \\ \mathbf{U}_{1} \end{bmatrix},} \end{array}$$(5.267)

we obtain the following equation

$$\begin{array}{l} {\left\lbrack \!\!\begin{matrix} \mathbf{S} \\ \mathbf{U} \end{matrix}\!\! \right\rbrack = \left\lbrack \!\!\begin{matrix} \mathbf{W} & \mathbf{W} \\ {\cos\zeta\mathbf{F}^{- 1}\mathbf{Q}\mathbf{W}} & {- \cos\zeta\mathbf{F}^{- 1}\mathbf{Q}\mathbf{W}} \end{matrix}\!\! \right\rbrack\begin{bmatrix} \mathbf{\Phi}_{+} & \mathbf{O} \\ \mathbf{O} & \mathbf{\Phi}_{-} \end{bmatrix}\begin{bmatrix} \mathbf{u} \\ \mathbf{d} \end{bmatrix}.} \end{array}$$(5.268)

The following procedure is the same as before.

Page 116

## 5.4 Limitations of RCWA

In the RCWA method, calculations are performed by approximating arbitrary grating shapes with staircase shapes. For example, can a sinusoidal or sawtooth grating be calculated with a sufficiently small error if the thickness of one layer is sufficiently small and the number of layers is sufficiently large? This problem was discussed by Popov et al. [[29](#ref01.xhtml_refbib_29)]. This problem becomes more pronounced in the case of TM polarization in metallic gratings.

They approximated an aluminium diffraction grating with a sinusoidal surface shape by a staircase with different number of layers and examined the convergence of the solutions. They found that the order of the Fourier series (diffraction order) required for convergence increases as the number of layers increases, i.e. as the thickness of one layer decreases. The reason for this is that in TM polarization, the discontinuity of the electric field causes the charge to concentrate at the grating edges, generating a peak in the electric field (localized surface plasmon). As the layer becomes thinner, the width of this peak becomes smaller. Therefore, the order of the Fourier series required to represent it also increases. This problem arises because in staircase approximation, the interface always includes right-angle corners.

## 5.5 Example of program code

An example program (rcwa.py) for a 1D RCWA is shown in [Program A.5](#chapter8.xhtml_proA_5) in the Appendix. The function Rcwa1d(pol, lambda0, kx0, period, layer, norder) is the body of the RCWA. Each argument is

1.  pol: Polarization of the incident light, ‘s' or ‘p’.

2.  lambda0: Wavelength of the incident light in vacuum, in *μ*m.

3.  kx0: In-plane wave number of incident light, in 1*μ*m.

4.  period: The period of the grating, in *μ*m.

5.  layer: The structure of the grating (see below).

6.  norder: total diffraction order taken into account in the calculation (2*N* + 1 for ±*N* orders).

The layer that gives the structure of the grating (1-D periodic structure) is given by a double list structure as follows:

$$\begin{array}{ll} {layer} & {= ((d_{0},n_{00},w_{00}),(d_{1},n_{10},w_{10},n_{11},w_{11},\ldots),} \\ \ & {\quad(d_{2},n_{20},w_{20},n_{21},w_{21},\ldots),\ldots)} \end{array}$$

where *d[l]* is the thickness of the *l*-th layer, *n*[*l**i*] is the (complex) refractive index of the *i*-th medium composing one period of the *l*-th layer, *w*[*l**i*] is the amount of Page 117the width of the *i*-th medium composing one period of the *l*-th layer normalized by the period. The starting point of one period can be anywhere, but must be the same for all layers. In the example grating shown in [Figure 5.6](#chapter5.xhtml_fig5_6),

$$\begin{array}{ll} {layer} & {= ((0,n_{s},1),(d_{1},n_{s},w_{10},n_{c},w_{11},n_{s},w_{12}),} \\ \ & {\quad(d_{2},n_{s},w_{20},n_{c},w_{21}),(0,n_{c},1)).} \end{array}$$

![A multilayer structure shows light incident at an angle from the top. Layers. The zeroth layer is the transmission side with refractive index n equals n b. The third layer is the incident side with n equals n c. Layers 1 and 2 have thickness d 1 and d 2 and contain blocks with widths w 10, w 11, w 12 in layer 1 and w 20, w 21 in layer 2\. The width of one full cycle is labeled period. Shaded and unshaded sections alternate across layers.](images/fig5_6.jpg)

Figure 5.6 Model and parameters of a one-dimensional periodic structure (diffraction grating). [⏎](#chapter5.xhtml_b5fig5_6)

The thickness and the second and the following media in the first and the last layers are ignored.

The calculated results for an example structure is shown in [Figure 5.7](#chapter5.xhtml_fig5_7). The assumed structure is a one-dimensional grating with *d*[1] = *d*[2] = 0.25 *μ*m, *n*[*s*] = 1.5, *n*[*c*] = 1.0, *w*[10] = 1/2, *w*[11] = 1/3, *w*[12] = 1/6, *w*[20] = 1/3, *w*[21] = 2/3, and Page 118*Λ* = 1 *μ*m. The diffraction order taken into calculation is set to 2*N* + 1 = 21. The incident light is TM(p) polarized at an incident angle 30^∘. Note that the calculation cannot be performed by RCWA when the in-plane wave numbers of the incident and diffracted light coincide with the grating vector, because the matrix becomes singular. Thus, the wavelength of the incident light was slightly shifted from 0.5 *μ*m to avoid this.

![Transmittance and reflectance versus wavelength from 0.4 to 1.4 micrometers. Left plot shows transmittance curves for m equals minus 2 to 2\. Right plot shows reflectance curves for the same m values. Each curve has a different line style. Peaks and slopes vary with m values across the wavelength range.](images/fig5_7.jpg)

Figure 5.7 Calculated wavelength dependence of transmission and reflection diffraction efficiencies. [⏎](#chapter5.xhtml_b5fig5_7)

Page 119

# 6FDTD (Finite Difference Time Domain) Method

DOI: [10.1201/9781003357674-6](https://doi.org/10.1201/9781003357674-6)

The FDTD (Finite Difference Time Domain) method is a numerical method for calculating electromagnetic fields invented by Yee. This method has the following advantages:

1.  (1)Modelling is independent of object geometry.

2.  (2)Time response can be obtained.

3.  (3)It is easy to program and suitable for parallel computation.

In exchange for these advantages, the FDTD method also has the following weaknesses

1.  (4)Large memory capacity and long computation time are required.

2.  (5)Accuracy is not so high.

## 6.1 Introduction

In the FDTD method, the electric and magnetic fields, as well as the permittivity and permeability, are discretized and represented by values at points on a special lattice called the Yee grid, where the points defining the electric and magnetic fields are mutually exclusive [36]. Also, in time discretization, the time defining the electric field and the time defining the magnetic field are different from each other. The FDTD method calculates the time evolution for the initial electromagnetic field given on these grid points.

An example of the Yee grid in the one-dimensional (1D) case is shown in [Figure 6.1](#chapter6.xhtml_fig6_1). It is the case with only *E[x]* electric field component in *x*-direction and *H[y]* magnetic field component in *y*-direction on *z*-axis as

$$\begin{array}{l} {E_{x}|_{k}^{n} = E_{x}(k\Delta z,n\Delta t),} \end{array}$$(6.1)

$$\begin{array}{l} {H_{y}|_{k + \frac{1}{2}}^{n + \frac{1}{2}} = H_{y}\left\lbrack \left( k + \frac{1}{2} \right)\Delta z,\left( n + \frac{1}{2} \right)\Delta t) \right\rbrack,} \end{array}$$(6.2)

where *Δ**z* and *Δ**t* are the sampling intervals in *z*-direction and time. In FDTD, the electric field *E*[*x*]|[*k*]^(*n*) is calculated from the electric field *E*[*x*]|[*k*]^(*n* − 1) and the magnetic fields *H*[*y*]|[*k* − 1/2]^(*n* − 1/2) and *H*[*y*]|[*k* + 1/2]^(*n* − 1/2). The magnetic field *H*[*y*]|[*k* + 1/2]^(*n* + 1/2) is calculated Page 120from the magnetic field *H*[*y*]|[*k* + 1/2]^(*n* − 1/2) and the electric fields *E*[*x*]|[*k*]^(*n*) and *E*[*x*]|[*k* + 1]^(*n*). The same calculation is repeated to obtain the time evolution of the fields.

![A time-space grid shows field updates along the z axis at discrete time steps. E field components are marked at t equals n minus 1, n, and n plus 1 times delta t. H field components are marked at half time steps between. Arrows and loops connect E and H values across delta z intervals. Time axis points downward. Spatial axis z is horizontal. Indices use n, k, and half steps.](images/fig6_1.jpg)

Figure 6.1 One-dimensional FDTD. [⏎](#chapter6.xhtml_b6fig6_1)

## 6.2 Discretization and time evolution

The Yee grid for the general three-dimensional (3D) space is as shown in [Figure 6.2](#chapter6.xhtml_fig6_2). Ampere's law and Faraday's law of Maxwell's equations

$$\begin{array}{l} {\nabla \times \mathbf{H} = \varepsilon_{0}\varepsilon\frac{\partial\mathbf{E}}{\partial t} + \sigma\mathbf{E}} \end{array}$$(6.3)

$$\begin{array}{l} {\nabla \times \mathbf{E} = - \mu_{0}\mu\frac{\partial\mathbf{H}}{\partial t}} \end{array}$$(6.4)

![A 3 D cube grid shows field components E x, E y, E z and H x, H y, H z labeled with half-step indices. Arrows mark directions at edges and faces. Dimensions delta x, delta y, and delta z are shown along axes. An axis symbol marks x, y, and z directions at the bottom left.](images/fig6_2.jpg)

Figure 6.2 Yee grid for 3D space. [⏎](#chapter6.xhtml_b6fig6_2)

are used for time evolution, where **E** and **H** are the electric and magnetic field vectors, respectively, and *ε*[0], *μ*[0], *ε*, *μ*, and *σ* are the vacuum permittivity, vacuum permeability, relative permittivity, relative permeability, and conductivity, respectively. In FDTD, the differential operations in these equations with respect to time and space are replaced by central differences. If we take out the *x* component from Eq. (6.3), we obtain

$$\begin{array}{l} {\varepsilon_{0}\varepsilon\frac{\partial E_{x}}{\partial t} + \sigma E_{x} = \frac{\partial H_{z}}{\partial y} - \frac{\partial H_{y}}{\partial z}.} \end{array}$$(6.5)

Page 121Replacing the derivative of Eq. (6.5) by the central difference, we obtain

$$\begin{array}{ll} \ & {\varepsilon_{0}\varepsilon\frac{E_{x}|_{i + \frac{1}{2},j,k}^{n} - E_{x}|_{i + \frac{1}{2},j,k}^{n - 1}}{\Delta t} + \sigma\frac{E_{x}|_{i + \frac{1}{2},j,k}^{n} + E_{x}|_{i + \frac{1}{2},j,k}^{n - 1}}{2}} \\ \ & {= \frac{H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}}}{\Delta y} - \frac{H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}}}{\Delta z},} \end{array}$$(6.6)

$$\begin{array}{ll} {E_{x}|_{i + \frac{1}{2},j,k}^{n} =} & {\left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{x}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {+ \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta y} \right\rbrack\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta z} \right\rbrack\left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.7)

Similarly for *y* and *z*,

$$\begin{array}{ll} {E_{y}|_{i,j + \frac{1}{2},k}^{n} =} & {\left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{y}|_{i,j + \frac{1}{2},k}^{n - 1}} \\ \ & {+ \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta z} \right\rbrack\left( H_{x}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}|_{i,j + \frac{1}{2},k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta x} \right\rbrack\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right),} \end{array}$$(6.8)

$$\begin{array}{ll} {E_{z}|_{i,j,k + \frac{1}{2}}^{n} =} & {\left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{z}|_{i,j,k + \frac{1}{2}}^{n - 1}} \\ \ & {+ \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta x} \right\rbrack\left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta y} \right\rbrack\left( H_{x}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}|_{i,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.9)

Page 122The same rule is used to discretize Eq. (6.4). If we take out the *x* component, we obtain

$$\begin{array}{l} {\mu_{0}\mu\frac{\partial H_{x}}{\partial t} = - \left( \frac{\partial E_{z}}{\partial y} - \frac{\partial E_{y}}{\partial z} \right),} \end{array}$$(6.10)

$$\begin{array}{ll} \ & {\mu_{0}\mu\frac{H_{x}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} - H_{x}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}}}{\Delta t}} \\ \ & {= - \left( \frac{E_{z}|_{i + 1,j + \frac{1}{2},k}^{n} - E_{z}|_{i,j + \frac{1}{2},k}^{n}}{\Delta y} - \frac{E_{y}|_{i + \frac{1}{2},j + 1,k}^{n} - E_{y}|_{i + \frac{1}{2},j,k}^{n}}{\Delta z} \right),} \end{array}$$(6.11)

$$\begin{array}{ll} {H_{x}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} =} & {H_{x}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)(E_{z}|_{i,j + 1,k + \frac{1}{2}}^{n} - E_{z}|_{i,j,k + \frac{1}{2}}^{n})} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)(E_{y}|_{i,j + \frac{1}{2},k + 1}^{n} - E_{y}|_{i,j + \frac{1}{2},k}^{n}).} \end{array}$$(6.12)

Similarly for the *y* and *z* components,

$$\begin{array}{ll} {H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} =} & {H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)(E_{x}|_{i + \frac{1}{2},j,k + 1}^{n} - E_{x}|_{i + \frac{1}{2},j,k}^{n})} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)(E_{z}|_{i + 1,j,k + \frac{1}{2}}^{n} - E_{z}|_{i,j,k + \frac{1}{2}}^{n}),} \end{array}$$(6.13)

$$\begin{array}{ll} {H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} =} & {H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)(E_{y}|_{i + 1,j + \frac{1}{2},k}^{n} - E_{y}|_{i,j + \frac{1}{2},k}^{n})} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)(E_{x}|_{i + \frac{1}{2},j + 1,k}^{n} - E_{x}|_{i + \frac{1}{2},j,k}^{n}).} \end{array}$$(6.14)

In FDTD, the time evolution of the electric field is calculated using the Eqs. (6.7)–(6.9), and the time evolution of the magnetic field is calculated using the Eqs. (6.12)–(6.14). These calculations are repeated to obtain the time evolution of the electromagnetic field distribution in 3D space.

Page 123

### 6.2.1 On the computer

In actual calculations, the electromagnetic field, permittivity, and permeability are stored in arrays in the program code. However, arrays do not have half-integer subscripts, so they must be stored in arrays with integer subscripts. Usually, it is common to store them in arrays with subscripts except for 1/2\. The Yee lattice in this case is shown in [Figure 6.3](#chapter6.xhtml_fig6_3). With this subscript, Eqs. (6.7)–(6.9) are:

$$\begin{array}{ll} {E_{x}|_{i,j,k}^{n}} & {= \left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{x}|_{i,j,k}^{n - 1}} \\ \ & {\quad + \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta y} \right\rbrack\left( H_{z}|_{i,j,k}^{n - \frac{1}{2}} - H_{z}|_{i,j - 1,k}^{n - \frac{1}{2}} \right)} \\ \ & {\quad - \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta} \right\rbrack\left( H_{y}|_{i,j,k}^{n - \frac{1}{2}} - H_{y}|_{i,j,k - 1}^{n - \frac{1}{2}} \right),} \end{array}$$(6.15)

$$\begin{array}{ll} {E_{y}|_{i,j,k}^{n}} & {= \left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{y}|_{i,j,k}^{n - 1}} \\ \ & {\quad + \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta z} \right\rbrack\left( H_{x}|_{i,j,k}^{n - \frac{1}{2}} - H_{x}|_{i,j,k - 1}^{n - \frac{1}{2}} \right)} \\ \ & {\quad - \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta x} \right\rbrack{\left( H_{z}|_{i,j,k}^{n - \frac{1}{2}} - H_{z}|_{i - 1,j,k}^{n - \frac{1}{2}} \right),}} \end{array}$$(6.16)

$$\begin{array}{ll} {E_{z}|_{i,j,k}^{n}} & {= \left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{z}|_{i,j,k}^{n - 1}} \\ \ & {\quad + \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta x} \right\rbrack\left( H_{y}|_{i,j,k}^{n - \frac{1}{2}} - H_{y}|_{i - 1,j,k}^{n - \frac{1}{2}} \right)} \\ \ & {\quad - \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta y} \right\rbrack{\left( H_{x}|_{i,j,k}^{n - \frac{1}{2}} - H_{x}|_{i,j - 1,k}^{n - \frac{1}{2}} \right),}} \end{array}$$(6.17)

Page 124and Eqs. (6.12)–(6.14) are

$$\begin{array}{ll} {H_{x}|_{i,j,k}^{n + \frac{1}{2}}} & {= H_{x}|_{i,j,k}^{n - \frac{1}{2}}} \\ \ & {\quad - \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{z}|_{i,j + 1,k}^{n} - E_{z}|_{i,j,k}^{n} \right)} \\ \ & {\quad + \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right){\left( E_{y}|_{i,j,k + 1}^{n} - E_{y}|_{i,j,k}^{n} \right),}} \end{array}$$(6.18)

$$\begin{array}{ll} {H_{y}|_{i,j,k}^{n + \frac{1}{2}}} & {= H_{y}|_{i,j,k}^{n - \frac{1}{2}}} \\ \ & {\quad - \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{x}|_{i,j,k + 1}^{n} - E_{x}|_{i,j,k}^{n} \right)} \\ \ & {\quad + \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right){\left( E_{z}|_{i + 1,j,k}^{n} - E_{z}|_{i,j,k}^{n} \right),}} \end{array}$$(6.19)

$$\begin{array}{ll} {H_{z}|_{i,j,k}^{n + \frac{1}{2}}} & {= H_{z}|_{i,j,k}^{n - \frac{1}{2}}} \\ \ & {\quad - \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{y}|_{i + 1,j,k}^{n} - E_{y}|_{i,j,k}^{n} \right)} \\ \ & {\quad + \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{x}|_{i,j + 1,k}^{n} - E_{x}|_{i,j,k}^{n} \right).} \end{array}$$(6.20)

![A 3 D grid cube shows field components E x, E y, E z and H x, H y, H z at staggered positions. Dashed lines form the grid structure. Field components are labeled with indices i, j, k and their half steps. Arrows indicate direction for each field. An axis label shows x, y, and z directions at the bottom right.](images/fig6_3.jpg)

Figure 6.3 Yee lattice on computer array. [⏎](#chapter6.xhtml_b6fig6_3)

As time series data, only the last two temporal fields, **E**|^(*n* − 1), **E**|^(*n*), $\mathbf{H}|^{n - \frac{1}{2}}$, and $\mathbf{H}|^{n + \frac{1}{2}}$ are required to be stored.

### 6.2.2 Cell size and time step

In actual calculations, an important question is how large the cell size and time step should be used. Naturally, the Nyquist sampling theorem must be satisfied, so the cell size must be finer than one-half the shortest wavelength in the computational domain. The smaller the cell size, the smaller the error that is called the grid dispersion, and the better the accuracy. In actual calculations, it is sufficient to make the cell size less than one-tenth of the shortest wavelength. However, when dealing with nano-region structures such as for plasmonics, this size is not sufficient to represent fine shapes, and cell sizes of 10 nm, 5 nm, or even smaller are often used.

Now, once the cell size is determined, a corresponding time step is required. In order for the solution to be stable with respect to time evolution, Page 125the relationship between time step and cell size must satisfy a condition for stability called the Courant condition [[37](#ref01.xhtml_refbib_37)]:

$$\begin{array}{l} {\Delta t \leq \frac{1}{v\sqrt{\frac{1}{\Delta x^{2}} + \frac{1}{\Delta y^{2}} + \frac{1}{\Delta z^{2}}}},} \end{array}$$(6.21)

where *v* is the maximum phase velocity of light in the medium. The *Δ**t* must satisfy this equation. When dealing with metals such as in plasmonics, special considerations must be made. The phase velocity in a medium is given by *v* = *c*/*R**e*(*n*), where *n* is the refractive index of the medium and *c* is the speed of light in vacuum. In a metal-free system, *R**e*(*n*) ≥ 1 is usual and the fastest phase velocity is the speed of light in vacuum. Therefore, *Δ**t* should be considered with respect to the speed of light in vacuum. However, when a metal is included, for example, silver in the visible region, *R**e*(*n*) ∼ 0.05. In other words, the phase velocity of light in silver is 20 times faster than that in vacuum (but the attenuation is extremely fast). Therefore, *Δ**t* that satisfies the Courant condition must also be set to 1/20 or less compared to the case without metal. However, this condition can be relaxed to the Courant condition for vacuum by using the treatment for dispersive media described later.

### 6.2.3 Placement of an object on Yee grid

First, let us discuss the E- and H-cells. As shown in [Figure 6.4](#chapter6.xhtml_fig6_4), an E-cell is a unit cell where the electric field is defined at the midpoint of the edge, and an H-cell is a unit cell where the magnetic field is defined at the midpoint of the edge.

![Two adjacent cubes are labeled E cell and H cell. E cell is shaded and has arrows on its faces indicating field directions along all three axes. H cell is unshaded with fewer arrows showing field components on top and side faces.](images/fig6_4.jpg)

Figure 6.4 E-cell and H-cell; arrows indicate electric field and their defined positions. [⏎](#chapter6.xhtml_b6fig6_4)

Now, to place an object, the permittivity and the permeability of the object must be set on the Yee grid according to the shape and location of the object. Page 126Usually, the permittivity of the object at the location where the electric field is defined and the permeability of the object at the location where the magnetic field is defined are used. However, the following problem arises here. As an example, consider the permittivity at the location of *E[z]* as shown in [Figure 6.5](#chapter6.xhtml_fig6_5). [Figure 6.5(a)](#chapter6.xhtml_fig6_5) is the case where objects with four different relative permittivities come into contact at the defined position of *E*[*z*]|[*i*, *j*, *k* + 1/2]. In this case, the permittivity,

$$\begin{array}{l} {\varepsilon_{i,j,k + 1/2} = \frac{1}{4}(\varepsilon_{1} + \varepsilon_{2} + \varepsilon_{3} + \varepsilon_{4})} \end{array}$$(6.22)

can be used. In a general case such as [Figure 6.5(b)](#chapter6.xhtml_fig6_5), it is sufficient to use the average of the permittivity with the area occupied by the object with each permittivity as the weight. However, it is cumbersome to program to calculate the permittivity with such a method when the permittivity of the actual object is set to the Yee grid. Therefore, it is often taken to approximate the object shape as a collection of E-cells and to set the permittivity at all defined positions of the electric field belonging to the E-cells to the same value. In this case, the ideal permittivity at the boundary of objects with different permittivity should be the average value as described above, but in practice complicated problems remain, for example, how to program the permittivity at the boundary between a non-dispersive object and an object following Drude dispersion. Therefore, a simpler approach is to use the permittivity of the last object placed instead of the average permittivity at the boundary.

![Two square cells labeled a and b show field components H x, H y, and E z. Both cells have a central circular symbol for E z. Diagram a has four quadrants with permittivity values epsilon 1 through epsilon 4, separated by dashed lines. Diagram b has three regions divided by slanted dashed lines with epsilon 1, epsilon 2, and epsilon 3\. Arrows along edges show H x and H y at half-index positions.](images/fig6_5.jpg)

Figure 6.5 Distribution of permittivity: (a) the case where objects with four different permittivities come into contact at the defined position of *E[z]*, (b) more general case. [⏎](#chapter6.xhtml_b6fig6_5)

Since the FDTD method is not a very accurate calculation method, there is no noticeable decrease in accuracy by using such a rough approximation. To improve the accuracy, it is effective to reduce the cell size.

Page 127

### 6.2.4 Perfect electric conductor and perfect magnetic conductor

Inside a perfect conductor, both the electric and magnetic fields are zero. Furthermore, at the surface of a perfect electrical conductor (PEC), the direction of the electric field is always perpendicular to the surface and its tangential component is zero. Similarly, on the surface of a perfect magnetic conductor, the direction of the magnetic field is always perpendicular to the surface and its tangential component is zero. We will show how the electromagnetic field at the surface of these perfect conductors is treated in the time evolution, using examples of a PEC.

If the surface of a perfect electrical conductor is at *x* = *P**E**C* and coincides with the E-cell boundary, as shown in [Figure 6.6(a)](#chapter6.xhtml_fig6_6), simply,

$$\begin{array}{l} {E_{y}|_{PEC} = 0,\;\;\; E_{z}|_{PEC} = 0.} \end{array}$$(6.23)

![Two rectangular cells labeled a and b show a vertical dashed line marking x equals P E C. Diagram a is an E cell boundary. Diagram b is an H cell boundary. Each cell has arrows for E x, E y, and H z. E x arrows point horizontally, E y arrows point vertically, and H z is shown with a circular symbol at the center. Right side regions are shaded and marked perfect electric conductor.](images/fig6_6.jpg)

Figure 6.6 Perfect electric conductor with (a) E-cell boundary and (b) H-cell boundary. The perfect electric conductor occupies in *x* ≥ PEC. [⏎](#chapter6.xhtml_b6fig6_6)

On the other hand, if the H-cell boundary coincides with the surface of the PEC, as shown in [Figure 6.6(b)](#chapter6.xhtml_fig6_6), a little ingenuity is required. This is because a part of *E[z]* and *E[y]*, which are necessary for the time evolution of the tangential components of the magnetic field, *H[y]* and *H[z]*, on the surface of the PEC, are contained in the PEC and cannot be calculated. To solve this problem, the mirror image effect due to the surface of the PEC, that is:

$$\begin{array}{l} {E_{y}|_{{PEC} + \frac{1}{2}} = - E_{y}|_{{PEC} - \frac{1}{2}},} \end{array}$$(6.24)

$$\begin{array}{l} {E_{z}|_{{PEC} + \frac{1}{2}} = - E_{z}|_{{PEC} - \frac{1}{2}},} \end{array}$$(6.25)

are used. Substituting these relationships into Eqs. (6.13) and (6.14), on a Page 128PEC surface perpendicular to the *x*-axis, we obtain

$$\begin{array}{ll} {H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} = H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}}} & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)(E_{x}|_{i + \frac{1}{2},j,k + 1}^{n} - E_{x}|_{i + \frac{1}{2},j,k}^{n})} \\ \ & {- 2\left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)E_{z}|_{i,j,k + \frac{1}{2}}^{n},} \end{array}$$(6.26)

$$\begin{array}{ll} {H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} = H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}}} & {+ 2\left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)E_{y}|_{i,j + \frac{1}{2},k}^{n}} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)(E_{x}|_{i + \frac{1}{2},j + 1,k}^{n} - E_{x}|_{i + \frac{1}{2},j,k}^{n}).} \end{array}$$(6.27)

The same approach can be used for the case of perfect magnetic conductors.

### 6.2.5 Reduction of computational complexity using the symmetry of the system

If there is symmetry throughout the system, the computational complexity can be reduced to 1/2, 1/4, or even 1/8\. Assume that the permittivity and the permeability distributions of the object and medium are mirror symmetric about the plane containing the centre of the system. Both the electric and magnetic fields cannot have mirror symmetry at the same time. This is because they constitute a right-handed system, so if the electric field is symmetric, the magnetic field will be antisymmetric. And conversely, if the magnetic field is symmetric, then the electric field is antisymmetric. As an example, consider the case where the object and the incident electric field are mirror symmetric with respect to the *x* = 0 plane as shown in [Figure 6.7(a)](#chapter6.xhtml_fig6_7). In this case, the magnetic field is antisymmetric about the *x* = 0 plane, and the relation Page 129between the electric and magnetic fields are as follows:

$$\begin{array}{ll} {E_{x}( - x,y,z)} & {= - E_{x}(x,y,z),} \\ {E_{y}( - x,y,z)} & {= E_{y}(x,y,z),} \\ {E_{z}( - x,y,z)} & {= E_{z}(x,y,z),} \end{array}$$(6.28)

$$\begin{array}{ll} {H_{x}( - x,y,z)} & {= H_{x}(x,y,z),} \\ {H_{y}( - x,y,z)} & {= - H_{y}(x,y,z),} \\ {H_{z}( - x,y,z)} & {= - H_{z}(x,y,z).} \end{array}$$(6.29)

![Three sources labeled a, b, and c show sources placed in shaded regions with x and y axes. Each source emits an E vector and an H vector. A vertical line marks the plane of symmetry. In all plots, the E vector points toward the right, and the H vector points upward or downward depending on orientation. The source position and region shape vary across the subfigures.](images/fig6_7.jpg)

Figure 6.7 Symmetry of the system. [⏎](#chapter6.xhtml_b6fig6_7)

Thus, in the *x* = 0 plane, the antisymmetric field is zero. Specifically,

$$\begin{array}{ll} {E_{x}(0,y,z)} & {= 0,} \\ {H_{y}(0,y,z)} & {= 0,} \\ {H_{z}(0,y,z)} & {= 0.} \end{array}$$(6.30)

This condition is automatically satisfied by placing a perfect magnetic conductor (PMC) on one side of the *x* = 0 plane. On the other hand, if the electric field is antisymmetric as shown in [Figure 6.7(b)](#chapter6.xhtml_fig6_7), the opposite is true,

$$\begin{array}{ll} {H_{x}(0,y,z)} & {= 0,} \\ {E_{y}(0,y,z)} & {= 0,} \\ {E_{z}(0,y,z)} & {= 0.} \end{array}$$(6.31)

This condition is automatically satisfied by placing a PEC on one side of the *x* = 0 plane. In both cases, we can see that we only need to calculate the half *x* ≥ 0 or *x* ≤ 0 region of the system. Furthermore, if the *x* = 0 and *y* = 0 planes are both centres of mirror symmetry, as shown in [Figure 6.7(c)](#chapter6.xhtml_fig6_7), we can reduce the amount of calculation to a quarter by placing perfect magnetic and perfect electric conductors in the respective symmetry plane.

To set the perfect magnetic and perfect electric conductors on one side of the *x* = 0 plane, the H-cell boundary must coincide with *x* = 0 in the former case and the E-cell boundary in the latter. E-cells and H-cells are defined as [Figure 6.4](#chapter6.xhtml_fig6_4) for the defined location of the electric field. However, if we want to calculate symmetric and antisymmetric cases for the same system, we will need to shift the position of the Yee grid to the object for each symmetry. If this is not desired, then the same ingenuity as described in the previous section is required.

Consider the case where the E-cell boundary is aligned with the *x* = 0 plane. If the electric field is antisymmetric, we only need to place a perfect electric conductor in the *x* = 0 plane. Next, consider the case where the electric field is symmetric. As mentioned above, the conditions that must be satisfied in the *x* = 0 plane are

$$\begin{array}{l} {E_{x} = H_{y} = H_{z} = 0.} \end{array}$$(6.32)

Page 130However, in the Yee grid these values are not defined in the *x* = 0 plane. Therefore, we can only use the values at *x* = ±*Δ**x*/2. From symmetry, we obtain

$$\begin{array}{l} {H_{y}\left( - \frac{\Delta x}{2},y,z \right) = - H_{y}{\left( \frac{\Delta x}{2},y,z \right),}} \end{array}$$(6.33)

$$\begin{array}{l} {H_{z}\left( - \frac{\Delta x}{2},y,z \right) = - H_{z}{\left( \frac{\Delta x}{2},y,z \right).}} \end{array}$$(6.34)

Consider the case where the object is defined in the region of *x* ≥ 0 (*i* ≥ 0). Using the relationship between Eqs. (6.33) and (6.34), and between Eqs. (6.8) and (6.9), we obtain

$$\begin{array}{ll} {E_{y}|_{0,j + \frac{1}{2},k}^{n} =} & {\left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{y}|_{0,j + \frac{1}{2},k}^{n - 1}} \\ \ & {+ \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta z} \right\rbrack\left( H_{x}|_{0,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}|_{0,j + \frac{1}{2},k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta x} \right\rbrack{\left( 2H_{z}|_{\frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right),}} \end{array}$$(6.35)

$$\begin{array}{ll} {E_{z}|_{0,j,k + \frac{1}{2}}^{n} =} & {\left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{z}|_{0,j,k + \frac{1}{2}}^{n - 1}} \\ \ & {+ \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta x} \right\rbrack\left( 2H_{y}|_{\frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon + \sigma\Delta t)\Delta y} \right\rbrack\left( H_{x}|_{0,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}|_{0,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.36)

We can calculate *E[y]* and *E[z]* at *x* = 0 according to these equations.

## 6.3 Dispersive medium

When dealing with dielectric materials, it is often not so problematic if the permittivity is constant in the frequency region of interest. However, in the case of metals, the permittivity (ideally) follows a Drude dispersion, so the dispersion (frequency dependence of the permittivity) cannot be ignored in most cases. Also, in single-frequency calculations, one might think that a medium with negative relative permittivity, such as a metal, can be treated in the form *σ*/*ω*, using the electrical conductivity *σ* and the angular frequency *ω* without considering dispersion, but the field diverges quickly in the actual calculation of time evolution.

Page 131The most commonly used methods for dealing with dispersive media are the Recursive Convolution (RC) method, the Piecewise Linear Recursive Convolution (PLRC) method, which is an extension of the RC method, and the Auxiliary Differential Equation (ADE) method. The ADE method, which has a wide range of applications, is described here. The Drude and Lorentz dispersions are discussed.

### 6.3.1 Drude dispersion

The relative permittivity *ε* is given by

$$\begin{array}{l} {\varepsilon(\omega) = \varepsilon_{\infty} + \chi(\omega)} \end{array}$$(6.37)

where *ε*[∞] is the relative permittivity in the limit of frequency infinity, and *χ*(*ω*) is the electric susceptibility. In the Drude dispersion medium the electric susceptibility *χ*(*ω*) is given by,

$$\begin{array}{l} {\chi(\omega) = - \frac{\omega_{p}^{2}}{\omega^{2} + i\Gamma\omega}} \end{array}$$(6.38)

where *ω[p]* is the plasma frequency, and Γ is the dumping constant. The relation between the polarization *P* and the electric susceptibility *χ* is

$$\begin{array}{l} {\mathbf{P} = \varepsilon_{0}\chi\mathbf{E},} \end{array}$$(6.39)

and the relationship between the polarization current **J** and the polarization *P* is

$$\begin{array}{l} {\mathbf{J} = \frac{\partial\mathbf{P}}{\partial t}.} \end{array}$$(6.40)

From these relationships,

$$\begin{array}{l} {\mathbf{J} = \varepsilon_{0}\chi\frac{\partial\mathbf{E}}{\partial t}} \end{array}$$(6.41)

is obtained.

Here we describe the method developed by Okoniewski et al. [[38](#ref01.xhtml_refbib_38)]. Substituting Eq. (6.38) into Eq. (6.41), we obtain

$$\begin{array}{l} {\omega^{2}\mathbf{J}(\omega) + i\omega\Gamma\mathbf{J}(\omega) = - \varepsilon_{0}\omega_{p}^{2}\frac{\partial\mathbf{E}}{\partial t}.} \end{array}$$(6.42)

Using the fact that the time-dependent term of the polarization current **J** is exp (−*i**ω**t*), Eq. (6.42) in the time domain is

$$\begin{array}{l} {\frac{\partial^{2}\mathbf{J}}{\partial t^{2}} + \Gamma\frac{\partial\mathbf{J}}{\partial t} = \varepsilon_{0}\omega_{p}^{2}\frac{\partial\mathbf{E}}{\partial t}.} \end{array}$$(6.43)

Integrating both sides once with respect to *t*, we obtain

$$\begin{array}{l} {\frac{\partial\mathbf{J}}{\partial t} + \Gamma\mathbf{J} = \varepsilon_{0}\omega_{p}^{2}\mathbf{E}.} \end{array}$$(6.44)

Page 132This is the desired Auxiliary Differential Equation (ADE). Discretizing Eq. (6.44)

$$\begin{array}{l} {\frac{\mathbf{J}^{n} - \mathbf{J}^{n - 1}}{\Delta t} + \Gamma\frac{\mathbf{J}^{n} + \mathbf{J}^{n - 1}}{2} = \varepsilon_{0}\omega_{p}^{2}\frac{\mathbf{E}^{n} + \mathbf{E}^{n - 1}}{2},} \end{array}$$(6.45)

i.e.

$$\begin{array}{l} {\mathbf{J}^{n} = \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2}\mathbf{J}^{n - 1} + \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2}(\mathbf{E}^{n} + \mathbf{E}^{n - 1})} \end{array}$$(6.46)

is obtained. Updating **J**^(*n*) requires **J**^(*n* − 1), **E**^(*n* − 1), and **E**^(*n*), but **J**^(*n*) is also required for updating **E**^(*n*), so we have to be creative.

Ampere's equation including the displacement current (*σ***E**) is

$$\begin{array}{l} {\mathbf{\nabla} \times \mathbf{H} = \varepsilon_{0}\varepsilon_{\infty}\frac{\partial\mathbf{E}}{\partial t} + \sigma\mathbf{E} + {\mathbf{J}.}} \end{array}$$(6.47)

Here, the coefficient of the first term on the right-hand side is not *ε*[0], but *ε*[0]*ε*[∞]. Hereafter, we use this equation. Discretizing, Eq. (6.47), we obtain

$$\begin{array}{l} {\mathbf{\nabla} \times \mathbf{H}^{n - \frac{1}{2}} = \varepsilon_{0}\varepsilon_{\infty}\frac{\mathbf{E}^{n} - \mathbf{E}^{n - 1}}{\Delta t} + \sigma\frac{\mathbf{E}^{n} + \mathbf{E}^{n - 1}}{2} + \mathbf{J}^{n - \frac{1}{2}},} \end{array}$$(6.48)

where

$$\begin{array}{l} {\mathbf{J}^{n - \frac{1}{2}} = \frac{1}{2}(\mathbf{J}^{n} + \mathbf{J}^{n - 1})} \end{array}$$(6.49)

for matching the time. Substituting Eq. (6.49) into Eq. (6.46), we obtain

$$\begin{array}{ll} {\mathbf{J}^{n - \frac{1}{2}} =} & {\frac{1}{2}\left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)\mathbf{J}^{n - 1}} \\ \ & {+ \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right)(\mathbf{E}^{n} + \mathbf{E}^{n - 1}).} \end{array}$$(6.50)

Substituting the Eq. (6.50) into Eq. (6.48),

$$\begin{array}{ll} {\mathbf{\nabla} \times \mathbf{H}^{n - \frac{1}{2}} =} & {\frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t}(\mathbf{E}^{n} - \mathbf{E}^{n - 1}) + \frac{\sigma}{2}(\mathbf{E}^{n} + \mathbf{E}^{n - 1})} \\ \ & {+ \frac{1}{2}\left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)\mathbf{J}^{n - 1}} \\ \ & {+ \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right)(\mathbf{E}^{n} + \mathbf{E}^{n - 1})} \end{array}$$(6.51)

is obtained. Therefore,

$$\begin{array}{ll} {\mathbf{E}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}\mathbf{E}^{n - 1}} \\ \ & {+ \frac{1}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left\lbrack \mathbf{\nabla} \times \mathbf{H}^{n - \frac{1}{2}} - \frac{1}{2}\left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)\mathbf{J}^{n - 1} \right\rbrack.} \end{array}$$(6.52)

Page 133The calculation procedure is to update **E**^(*n*) using Eq. (6.52) and then update **J**^(*n*) using Eq. (6.46). Writing out the *x* component of Eq. (6.52),

$$\begin{array}{ll} {E_{x}|_{i + \frac{1}{2},j,k}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}E_{x}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {+ \frac{1/\Delta y}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1/\Delta z}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1}{2}\frac{1}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)J_{x}|_{i + \frac{1}{2},j,k}^{n - 1}.} \end{array}$$(6.53)

Also, if there is a current source **j**,

$$\begin{array}{ll} {E_{x}|_{i + \frac{1}{2},j,k}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}E_{x}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {+ \frac{1/\Delta y}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1/\Delta z}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1}{2}\frac{1}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)J_{x}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {- \frac{1}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}j_{x}|_{i + \frac{1}{2},j,k}^{n - \frac{1}{2}}.} \end{array}$$(6.54)

For actual calculations, the parameters, *ε*[∞], *ω[p]*, and Γ obtained by Page 134fitting the Drude dispersion equation to the experimentally obtained permittivity are used. For example, in the case of gold in the infrared region, there are experimental values obtained by Padalka and Shklyarevskii [[39](#ref01.xhtml_refbib_39)]. These experimental values are the complex permittivity from 1 *μ*m to 11 *μ*m. The parameters obtained by fitting to these experimental values are *ε*[∞] = −16.74, *ω*[*p*] = 1.034 × 10^(16) Hz, and *Γ* = 5.384 × 10^(13) Hz. However, the calculation results diverge quickly when using these values. This is because *ε*[∞] is a negative value. To avoid this, we can fix *ε*[∞] = 1 and fit remaining parameters. In this case, *ω*[*p*] = 1.038 × 10^(16) Hz and *Γ* = 5.354 × 10^(13) Hz are obtained.

If we are dealing with an arbitrary medium at a single frequency where the real part of the permittivity is negative, we can treat it as a Drude dispersion medium that will be satisfied at that frequency alone. Suppose that the relative permittivity *ε* = *ε*^′ + *i**ε*^(′′) at that frequency *ω*[0] is given by

$$\begin{array}{l} {\varepsilon = \varepsilon^{\prime} + i\varepsilon^{\prime\prime} = 1 - \frac{\omega_{p}^{2}}{\omega_{0}^{2} + i\Gamma\omega}.} \end{array}$$(6.55)

From this equation,

$$\begin{array}{ll} {\varepsilon^{\prime} =} & {1 - \frac{\omega_{p}^{2}}{\omega_{0}^{2}\Gamma^{2}},} \end{array}$$(6.56)

$$\begin{array}{ll} {\varepsilon^{\prime\prime} =} & \frac{\omega_{p}^{2}\Gamma}{\omega_{0}(\omega_{0}^{2} + \Gamma^{2})} \end{array}.$$(6.57)

are obtained. Using these, we obtain

$$\begin{array}{l} {\omega_{p} = \sqrt{1 - \varepsilon^{\prime} + \frac{\varepsilon^{\prime\prime 2}}{1 - \varepsilon^{\prime}}}\omega_{0},} \end{array}$$(6.58)

$$\begin{array}{l} {\Gamma = \frac{\varepsilon^{\prime\prime}}{1 - \varepsilon^{\prime}}\omega_{0},} \end{array}$$(6.59)

where *ε*[∞] = 1.

The Drude dispersion can also be used when dealing with ENZ (Epsilon Near Zero) medium, etc.

### 6.3.2 Lorentz dispersion

Here consider the case of Lorentz dispersion. In this case, the susceptibility in the frequency domain is

$$\begin{array}{l} {\chi(\omega) = \frac{\Delta\varepsilon\omega_{p}^{2}}{\omega_{p}^{2} - 2i\omega\Gamma - \omega^{2}}.} \end{array}$$(6.60)

Substituting Eq. (6.60) into Eq. (6.41), we obtain

$$\begin{array}{l} {\mathbf{J}(\omega) = \varepsilon_{0}\frac{\Delta\varepsilon\omega_{p}^{2}}{\omega_{p}^{2} - 2i\omega\Gamma - \omega^{2}}\frac{\partial\mathbf{E}}{\partial t}} \end{array}$$(6.61)

$$\begin{array}{l} {\omega_{p}^{2}\mathbf{J}(\omega) - 2i\omega\Gamma\mathbf{J}(\omega) - \omega^{2}\mathbf{J}(\omega) = \varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\frac{\partial\mathbf{E}}{\partial t}.} \end{array}$$(6.62)

Page 135Expressing the polarization current **J** in the time domain, we obtain

$$\begin{array}{l} {\omega_{p}^{2}\mathbf{J} + 2\Gamma\frac{\partial\mathbf{J}}{\partial t} + \frac{\partial^{2}\mathbf{J}}{\partial t^{2}} = \varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\frac{\partial\mathbf{E}}{\partial t}.} \end{array}$$(6.63)

This is the desired ADE.

Discretizing Eq. (6.63),

$$\begin{array}{ll} \ & {\omega_{p}^{2}\mathbf{J}^{n - 1} + 2\Gamma\frac{\mathbf{J}^{n} + \mathbf{J}^{n - 2}}{2\Delta t} + \frac{\mathbf{J}^{n} - 2\mathbf{J}^{n - 1} + \mathbf{J}^{n - 2}}{(\Delta t)^{2}}} \\ \ & {= \varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\frac{\mathbf{E}^{n} - \mathbf{E}^{n - 2}}{2\Delta t}} \end{array}$$(6.64)

is obtained. Furthermore, solving with respect to **J**^(*n*),

$$\begin{array}{ll} {\mathbf{J}^{n} =} & {\frac{2 - \omega_{p}^{2}(\Delta t)^{2}}{1 + \Gamma\Delta t}\mathbf{J}^{n - 1} + \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t}\mathbf{J}^{n - 2}} \\ \ & {+ \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t}(\mathbf{E}^{n} - \mathbf{E}^{n - 2})} \end{array}$$(6.65)

is obtained.

As in the case of Drude dispersion, we use the following approximation as

$$\begin{array}{l} {\mathbf{J}^{n - \frac{1}{2}} = \frac{1}{2}(\mathbf{J}^{n} + \mathbf{J}^{n - 1}).} \end{array}$$(6.66)

Substituting Eq. (6.66) into Eq. (6.65), we obtain

$$\begin{array}{ll} {\mathbf{J}^{n - \frac{1}{2}} =} & {\frac{1}{2}\left\lbrack 1 + \frac{2 - \omega_{p}^{2}(\Delta t)^{2}}{1 + \Gamma\Delta t} \right\rbrack\mathbf{J}^{n - 1} + \frac{1}{2}\left( \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t} \right)\mathbf{J}^{n - 2}} \\ \ & {+ \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right)(\mathbf{E}^{n} - \mathbf{E}^{n - 2}).} \end{array}$$(6.67)

Furthermore, substituting Eq. (6.67) into Eq. (6.48), we obtain

$$\begin{array}{ll} {\mathbf{\nabla} \times \mathbf{H}^{n - \frac{1}{2}} =} & {\frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t}(\mathbf{E}^{n} - \mathbf{E}^{n - 1}) + \frac{\sigma}{2}(\mathbf{E}^{n} + \mathbf{E}^{n - 1})} \\ \ & {+ \frac{1}{2}\left\lbrack 1 + \frac{2 - \omega_{p}^{2}(\Delta t)^{2}}{1 + \Gamma\Delta t} \right\rbrack\mathbf{J}^{n - 1} + \frac{1}{2}\left( \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t} \right)\mathbf{J}^{n - 2}} \\ \ & {+ \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right)(\mathbf{E}^{n} - \mathbf{E}^{n - 2}).} \end{array}$$(6.68)

Page 136Therefore,

$$\begin{array}{ll} {\mathbf{E}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}{\widetilde{\varepsilon}}_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}E^{n - 1}} \\ \ & {- \frac{\frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right)}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}\mathbf{E}^{n - 2}} \\ \ & {+ \frac{1}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}} \\ \ & {\times \left\{ \mathbf{\nabla} \times \mathbf{H}^{n - \frac{1}{2}} - \frac{1}{2}\left\lbrack 1 + \frac{2 - \omega_{p}^{2}(\Delta t)^{2}}{1 + \Gamma\Delta t} \right\rbrack\mathbf{J}^{n - 1} - \frac{1}{2}\left( \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t} \right)\mathbf{J}^{n - 2} \right\}.} \end{array}$$(6.69)

The calculation procedure is to update **E**^(*n*) using Eq. (6.69) and then update **J**^(*n*) using Eq. (6.65). Writing out the *x* component of Eq. (6.69),

$$\begin{array}{ll} {E_{x}|_{i + \frac{1}{2},j,k}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}E_{x}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {- \frac{\frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right)}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}E_{x}|_{i + \frac{1}{2},j,k}^{n - 2}} \\ \ & {+ \frac{1/\Delta y}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}} \\ \ & {\times \left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1/\Delta z}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}} \\ \ & {\times \left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1}{2}\frac{\left\lbrack 1 + \frac{2 - \omega_{p}^{2}(\Delta t)^{2}}{1 + \Gamma\Delta t} \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}J_{x}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {- \frac{1}{2}\frac{\left( \frac{\Gamma\Delta t - 1}{1 + \Gamma\Delta t} \right)}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\Delta\varepsilon\omega_{p}^{2}\Delta t}{2 + 2\Gamma\Delta t} \right) \right\rbrack}J_{x}|_{i + \frac{1}{2},j,k}^{n - 2}.} \end{array}$$(6.70)

As can be seen from this equation and from the Eq. (6.65), the Lorentz dispersion has a second-order pole, so the time evolution requires the values of **J** and **E** not only before *Δ**t*, but also before 2*Δ**t*.

Page 137

## 6.4 Perfectly matched layer (PML) absorbing boundary

Since the memory of a computer is finite, the computational domain is finite as well. Therefore, if the periodic boundary condition is not used, the computational domain will have an end face. At this end, one of the points for the calculation of the difference does not exist, so the central difference cannot be performed. Therefore, a perfect conductor must be used for the end face. However, the perfect conductor produces a reflection of 100%, which is a source of large error. Therefore, the electromagnetic field must be sufficiently attenuated before reaching the perfect conductor. Here, we describe the Perfectly Matched Layer (PML) absorption boundary proposed by Berenger [[40](#ref01.xhtml_refbib_40)], which is the most commonly used solution to this problem.

### 6.4.1 Split field PML

Consider the incidence from lossless Medium 1 to lossy Medium 2 (the case where Medium 1 also has losses will be discussed later), as shown in [Figure 6.8](#chapter6.xhtml_fig6_8). The electromagnetic wave in Medium 2 attenuates as it propagates. However, as mentioned above, in order to use this medium as an absorbing boundary, it is important that no reflection occurs at the boundary between Medium 1 and Medium 2\. Consider an electromagnetic wave with TE[y] polarization that is uniform in the *y*-direction and whose direction of propagation is in the *xz* plane (in FDTD, the notation TE[y] and TM[x] are often used to describe polarization. The former means that the electric field is perpendicular to the *y*-axis and the latter means that the magnetic field is perpendicular to the *x*-axis). Suppose the interface is given by *z* = *z*[0]. Maxwell's equations to be Page 138satisfied by this electromagnetic wave in Medium 1 are given by

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{1}\frac{\partial E_{x}}{\partial t} = - \frac{\partial H_{y}}{\partial z}} \end{array},$$(6.71)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{1}\frac{\partial E_{z}}{\partial t} = \frac{\partial H_{y}}{\partial x}} \end{array},$$(6.72)

$$\begin{array}{l} {\mu_{0}\mu_{1}\frac{\partial H_{y}}{\partial t} = - \frac{\partial E_{x}}{\partial z} + \frac{\partial E_{z}}{\partial x}.} \end{array}$$(6.73)

![Two media are separated at the x z plane. Medium 1 is below and medium 2 is above. Arrows show incident, reflected, and transmitted fields. E i and H y i are in medium 1\. E r and H y r are reflected in medium 1\. E t and H y t are in medium 2\. Magnetic fields point into or out of the plane. Electric fields point diagonally along x. Medium labels include epsilon 1, mu 1 and epsilon 2, mu 2.](images/fig6_8.jpg)

Figure 6.8 Incidence of electromagnetic waves from Medium 1 to Medium 2. [⏎](#chapter6.xhtml_b6fig6_8)

On the other hand, Maxwell's equations that this electromagnetic wave must satisfy in Medium 2 are given by the following equations:

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{x}}{\partial t} + \sigma_{z}E_{x} = - \frac{\partial H_{y}}{\partial z}} \end{array},$$(6.74)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{z}}{\partial t} + \sigma_{x}E_{z} = \frac{\partial H_{y}}{\partial x}} \end{array},$$(6.75)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{y}}{\partial t} + \sigma^{\ast}H_{y} = - \frac{\partial E_{x}}{\partial z} + \frac{\partial E_{z}}{\partial x},} \end{array}$$(6.76)

where *σ*^* is the magnetic conductivity. Here, let the magnetic field *H[y]* be the sum of the two components *H*[*y**x*] and *H*[*y**z*],

$$\begin{array}{l} {H_{y} = H_{yx} + H_{yz}.} \end{array}$$(6.77)

Additionally, *H*[*y**x*] and *H*[*y**z*] are taken to satisfy the following two equations,

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{yx}}{\partial t} + \sigma_{x}^{\ast}H_{yx} = \frac{\partial E_{z}}{\partial x},} \end{array}$$(6.78)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{yz}}{\partial t} + \sigma_{z}^{\ast}H_{yz} = - \frac{\partial E_{x}}{\partial z}.} \end{array}$$(6.79)

Substituting Eq. (6.77) into Eqs. (6.74) and (6.75), and considering the time dependency of exp (−*i**ω**t*), we obtain

$$\begin{array}{l} {- i\omega\varepsilon_{0}\varepsilon_{2}E_{x} + \sigma_{z}E_{x} = - \frac{\partial}{\partial z}(H_{yx} + H_{yz}),} \end{array}$$(6.80)

$$\begin{array}{l} {- i\omega\varepsilon_{0}\varepsilon_{2}E_{z} + \sigma_{x}E_{z} = \frac{\partial}{\partial x}(H_{yx} + H_{yz}).} \end{array}$$(6.81)

Similarly, from Eqs. (6.78) and (6.79), we obtain

$$\begin{array}{l} {- i\omega\mu_{0}\mu_{2}H_{yx} + \sigma_{x}^{\ast}H_{yx} = \frac{\partial E_{z}}{\partial x},} \end{array}$$(6.82)

$$\begin{array}{l} {- i\omega\mu_{0}\mu_{2}H_{yz} + \sigma_{z}^{\ast}H_{yz} = - \frac{\partial E_{x}}{\partial z}.} \end{array}$$(6.83)

Here, let

$$\begin{array}{l} {s_{\nu} = 1 - \frac{\sigma_{\nu}}{i\omega\varepsilon_{0}\varepsilon_{2}}} \end{array},$$(6.84)

Page 139

$$\begin{array}{l} {s_{\nu}^{\ast} = 1 - \frac{\sigma_{\nu}^{\ast}}{i\omega\mu_{0}\mu_{2}},} \end{array}$$(6.85)

where *ν* = *x* or *z*. Using Eqs. (6.84) and (6.85), Eqs. (6.80)–(6.83) become

$$\begin{array}{l} {- i\omega\varepsilon_{0}\varepsilon_{2}s_{z}E_{x} = - \frac{\partial}{\partial z}(H_{yx} + H_{yz}),} \end{array}$$(6.86)

$$\begin{array}{l} {- i\omega\varepsilon_{0}\varepsilon_{2}s_{x}E_{z} = \frac{\partial}{\partial x}(H_{yx} + H_{yz}),} \end{array}$$(6.87)

$$\begin{array}{l} {- i\omega\mu_{0}\mu_{2}s_{x}^{\ast}H_{yx} = \frac{\partial E_{z}}{\partial x},} \end{array}$$(6.88)

$$\begin{array}{l} {- i\omega\mu_{0}\mu_{2}s_{z}^{\ast}H_{yz} = - \frac{\partial E_{x}}{\partial z}.} \end{array}$$(6.89)

Next, we derive the wave equation from these equations. Partial differentiation of Eq. (6.86) with respect to *z* and substitution into Eq. (6.89) gives

$$\begin{array}{l} {- \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}s_{z}s_{z}^{\ast}H_{yz} = \frac{\partial^{2}}{\partial z^{2}}(H_{yx} + H_{yz}).} \end{array}$$(6.90)

Similarly, by partial differentiation of Eq. (6.87) with respect to *z* and substituting into Eq. (6.88), we obtain

$$\begin{array}{l} {- \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}s_{x}s_{x}^{\ast}H_{yx} = \frac{\partial^{2}}{\partial x^{2}}(H_{yx} + H_{yz}).} \end{array}$$(6.91)

Summing side by side of Eqs. (6.90) and (6.91), we obtain

$$\begin{array}{ll} \ & {- \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}(H_{yx} + H_{yz})} \\ \ & {= \left( \frac{1}{s_{z}s_{z}^{\ast}}\frac{\partial^{2}}{\partial z^{2}} + \frac{1}{s_{x}s_{x}^{\ast}}\frac{\partial^{2}}{\partial x^{2}} \right)(H_{yx} + H_{yz}).} \end{array}$$(6.92)

Now, once again using Eq. (6.77), we obtain

$$\begin{array}{l} {\left( \frac{1}{s_{x}s_{x}^{\ast}}\frac{\partial^{2}}{\partial x^{2}} + \frac{1}{s_{z}s_{z}^{\ast}}\frac{\partial^{2}}{\partial z^{2}} + \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2} \right)H_{y} = 0.} \end{array}$$(6.93)

This is the wave equation of the electromagnetic wave in Medium 2.

The magnetic field component *H*[*y*]^(*t*) of the plane wave solution satisfying this equation is expressed as

$$\begin{array}{l} {H_{y}^{t} = tH_{y}^{i}\exp(ik_{2x}x + ik_{2z}z),} \end{array}$$(6.94)

where *H*[*y*]^(*i*) is the amplitude of the incident magnetic field and *t* is the transmission coefficient. Wave numbers *k*[2*x*] and *k*[2*z*] satisfy the dispersion relation for plane waves given by

$$\begin{array}{l} {\frac{k_{2x}^{2}}{s_{x}s_{x}^{\ast}} + \frac{k_{2z}^{2}}{s_{z}s_{z}^{\ast}} = \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2}.} \end{array}$$(6.95)

Page 140Using Eqs. (6.77), (6.86), (6.94), and (6.95), the *x* component of the transmitted electric field is given as

$$\begin{array}{l} {E_{x}^{t} = \frac{\beta_{2z}}{\omega\varepsilon_{0}\varepsilon_{2}}\sqrt{\frac{s_{z}^{\ast}}{s_{z}}}H_{y}^{t}.} \end{array}$$(6.96)

On the other hand, the reflected magnetic field *H*[*y*]^(*r*) in Medium 1 is given as

$$\begin{array}{l} {H_{y}^{r} = rH_{y}^{i}\exp(ik_{1x}x - ik_{1z}z),} \end{array}$$(6.97)

where *r* is the reflection coefficient. Using the Eq. (6.97), the *x* component of the reflected electric field is

$$\begin{array}{l} {E_{x}^{r} = - \frac{k_{1z}}{\omega\varepsilon_{0}\varepsilon_{1}}H_{y}^{r}.} \end{array}$$(6.98)

From the continuity of *H[y]* at the interface and Eqs. (6.94) and (6.97), we obtain

$$\begin{array}{l} {1 + r = t.} \end{array}$$(6.99)

Similarly, from the continuity of *E[x]* and Eqs. (6.96) and (6.98), we obtain

$$\begin{array}{l} {\frac{k_{1z}}{\omega\varepsilon_{1}} - \frac{k_{1z}}{\omega\varepsilon_{1}}r = \frac{k_{2z}}{\omega\varepsilon_{2}s_{z}}t.} \end{array}$$(6.100)

That is,

$$\begin{array}{l} {1 - r = \frac{\varepsilon_{1}k_{2z}}{\varepsilon_{2}s_{z}k_{1z}}t} \end{array}$$(6.101)

is obtained. From Eqs. (6.99) and (6.101), the transmission coefficient *t* and reflection coefficient *r* are given as

$$\begin{array}{l} {t = \frac{2\frac{k_{1z}}{\varepsilon_{1}}}{\frac{k_{1z}}{\varepsilon_{1}} + \frac{k_{2z}}{\varepsilon_{2}s_{z}}}} \end{array},$$(6.102)

$$\begin{array}{l} {r = \frac{\frac{k_{1z}}{\varepsilon_{1}} - \frac{k_{2z}}{\varepsilon_{2}s_{z}}}{\frac{k_{1z}}{\varepsilon_{1}} + \frac{k_{2z}}{\varepsilon_{2}s_{z}}}.} \end{array}$$(6.103)

Next, we derive the condition that the reflection coefficient *r* is zero. First, let *ε*[2] = *ε*[1] and *μ*[2] = *μ*[1]. From Eq. (6.95),

$$\begin{array}{ll} {k_{2z} =} & \left( \omega^{2}\varepsilon_{0}\varepsilon_{2}\mu_{0}\mu_{2} - \frac{s_{z}s_{z} \ast}{s_{x}s_{x}^{\ast}}k_{2x}^{2} \right)^{1/2} \\ = & \left( \omega^{2}\varepsilon_{0}\varepsilon_{1}\mu_{0}\mu_{1} - \frac{s_{z}s_{z} \ast}{s_{x}s_{x}^{\ast}}k_{2x}^{2} \right)^{1/2} \end{array}$$(6.104)

Page 141is obtained. Also, from the phase matching condition at the interface,

$$\begin{array}{l} {k_{2x} = k_{1x}} \end{array}$$(6.105)

must be satisfied. Furthermore, if *σ*[*x*] = *σ*[*x*]^* = 0, then *s*[*x*] = *s*[*x*]^* = 1. In this condition, from Eq. (6.104)

$$\begin{array}{l} {k_{2z} = \sqrt{s_{z}s_{z}^{\ast}}(\omega^{2}\varepsilon_{0}\varepsilon_{1}\mu_{0}\mu_{1} - k_{1x}^{2})^{1/2} = \sqrt{s_{z}s_{z}^{\ast}}k_{1z}} \end{array}$$(6.106)

is obtained. Using these relationships and Eq. (6.103), the reflection coefficient is

$$\begin{array}{l} {r = \frac{1 - \sqrt{\frac{s_{z}^{\ast}}{s_{z}}}}{1 + \sqrt{\frac{s_{z}^{\ast}}{s_{z}}}}.} \end{array}$$(6.107)

Therefore, for the reflection coefficient to be zero,

$$\begin{array}{l} {s_{z} = s_{z}^{\ast}} \end{array}$$(6.108)

must be satisfied. From the Eqs. (6.84) and (6.85), this condition is realized when the following equation is satisfied:

$$\begin{array}{l} {\frac{\sigma_{z}}{\varepsilon_{0}\varepsilon_{2}} = \frac{\sigma_{z}^{\ast}}{\mu_{0}\mu_{2}}.} \end{array}$$(6.109)

In summary, the condition for no reflection at the interface is

$$\begin{array}{ll} \varepsilon_{2} & {= \varepsilon_{1},} \end{array}$$(6.110)

$$\begin{array}{ll} \mu_{2} & {= \mu_{1},} \end{array}$$(6.111)

$$\begin{array}{ll} \sigma_{x} & {= \sigma_{x}^{\ast} = 0,} \end{array}$$(6.112)

$$\begin{array}{ll} \frac{\sigma_{z}}{\varepsilon_{0}\varepsilon_{2}} & {= \frac{\sigma_{z}^{\ast}}{\mu_{0}\mu_{2}}.} \end{array}$$(6.113)

In this condition, from Eq. (6.106), we obtain

$$\begin{array}{l} {k_{z2} = \left( 1 - \frac{\sigma_{z}}{i\omega\varepsilon_{0}\varepsilon_{1}} \right)k_{1z}.} \end{array}$$(6.114)

As a result, the transmitted magnetic field in Medium 2 (PML) is given by

$$\begin{array}{l} {H_{y}^{t} = H_{y}^{i}\exp\left( - \frac{\sigma_{z}}{\omega\mu_{0}\mu_{1}}k_{1z}z \right)\exp(ik_{1x}x + ik_{1z}z).} \end{array}$$(6.115)

This equation shows that the transmitted wave propagates at the same phase velocity as the incident wave and decays along the *z*-direction. Thus, Medium 2 is used as the PML.

Page 142When the incident wave is propagating light, there is no problem with attenuation, but let us consider what happens when the incident wave is an evanescent one. In this case, *k*[*z*1] is a pure imaginary number. If *k*[1*z*] = *i*|*k*[1*z*]|, Eq. (6.114) is expressed as

$$\begin{array}{l} {k_{2z} = - \frac{\sigma_{z}}{\omega\varepsilon_{0}}|k_{1z}| + i|k_{1z}|,} \end{array}$$(6.116)

and that the attenuation of the transmitted wave in Medium 2 is no greater than that of the incident evanescent wave in Medium 1\. A solution to solve this problem has been proposed by Gedney [[41](#ref01.xhtml_refbib_41)]. He used

$$\begin{array}{l} {s_{z} = \kappa - \frac{\sigma_{z}}{i\omega\varepsilon_{0}\varepsilon_{1}},} \end{array}$$(6.117)

instead of Equation (6.84). With this *s[z]*, Eq. (6.116) becomes

$$\begin{array}{l} {k_{2z} = - \frac{\sigma_{z}}{\omega\varepsilon_{0}\varepsilon_{1}}|k_{1z}| + i\kappa|k_{1z}|.} \end{array}$$(6.118)

That is, the decay of the evanescent wave is accelerated by a factor of *κ*. However, if *κ* is too large, it causes side effects for the propagating light.

We will discuss the general case of PML where the system is 3D. All electric and magnetic fields are divided into two components. For the electric field,

$$\begin{array}{l} {E_{x} = E_{xy} + E_{xz},} \end{array}$$(6.119)

$$\begin{array}{l} {E_{y} = E_{yz} + E_{yx},} \end{array}$$(6.120)

$$\begin{array}{l} {E_{z} = E_{zx} + E_{zy},} \end{array}$$(6.121)

and with respect to the magnetic field,

$$\begin{array}{l} {H_{x} = H_{xy} + H_{xz},} \end{array}$$(6.122)

$$\begin{array}{l} {H_{y} = H_{yz} + H_{yx},} \end{array}$$(6.123)

$$\begin{array}{l} {H_{z} = H_{zx} + H_{zy}.} \end{array}$$(6.124)

The 12 basic equations of PML are

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{xy}}{\partial t} + \sigma_{y}E_{xy} = \frac{\partial H_{z}}{\partial y},} \end{array}$$(6.125)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{xz}}{\partial t} + \sigma_{z}E_{xz} = - \frac{\partial H_{y}}{\partial z},} \end{array}$$(6.126)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{yz}}{\partial t} + \sigma_{z}E_{yz} = \frac{\partial H_{x}}{\partial z},} \end{array}$$(6.127)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{yx}}{\partial t} + \sigma_{x}E_{yx} = - \frac{\partial H_{z}}{\partial x},} \end{array}$$(6.128)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{zx}}{\partial t} + \sigma_{x}E_{zx} = \frac{\partial H_{y}}{\partial x},} \end{array}$$(6.129)

Page 143

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{zy}}{\partial t} + \sigma_{y}E_{zy} = - \frac{\partial H_{x}}{\partial y},} \end{array}$$(6.130)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{xy}}{\partial t} + \sigma_{y}^{\ast}H_{xy} = - \frac{\partial E_{z}}{\partial y},} \end{array}$$(6.131)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{xz}}{\partial t} + \sigma_{z}^{\ast}H_{xz} = \frac{\partial E_{y}}{\partial z},} \end{array}$$(6.132)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{yz}}{\partial t} + \sigma_{z}^{\ast}H_{yz} = - \frac{\partial E_{z}}{\partial x},} \end{array}$$(6.133)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{yx}}{\partial t} + \sigma_{x}^{\ast}H_{yx} = \frac{\partial E_{x}}{\partial z},} \end{array}$$(6.134)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{zx}}{\partial t} + \sigma_{x}^{\ast}H_{zx} = - \frac{\partial E_{y}}{\partial x},} \end{array}$$(6.135)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{zy}}{\partial t} + \sigma_{y}^{\ast}H_{zy} = \frac{\partial E_{x}}{\partial y}.} \end{array}$$(6.136)

The conditions for no reflection are *ε*[2] = *ε*[1] and *μ*[2] = *μ*[1], and in the PML perpendicular to the *x*-axis,

$$\begin{array}{l} {\frac{\sigma_{x}}{\varepsilon_{0}\varepsilon_{2}} = \frac{\sigma_{x}^{\ast}}{\mu_{0}\mu_{2}},\ \sigma_{y} = \sigma_{z} = \sigma_{y}^{\ast} = \sigma_{z}^{\ast} = 0.} \end{array}$$(6.137)

In the PML perpendicular to the *y*-axis,

$$\begin{array}{l} {\frac{\sigma_{y}}{\varepsilon_{0}\varepsilon_{2}} = \frac{\sigma_{y}^{\ast}}{\mu_{0}\mu_{2}},\ \sigma_{z} = \sigma_{x} = \sigma_{z}^{\ast} = \sigma_{x}^{\ast} = 0.} \end{array}$$(6.138)

In the PML perpendicular to the *z*-axis,

$$\begin{array}{l} {\frac{\sigma_{z}}{\varepsilon_{0}\varepsilon_{2}} = \frac{\sigma_{z}^{\ast}}{\mu_{0}\mu_{2}},\ \sigma_{x} = \sigma_{y} = \sigma_{x}^{\ast} = \sigma_{y}^{\ast} = 0.} \end{array}$$(6.139)

In the actual calculation, Eqs. (6.125)–(6.136) must be discretized. As an example, if we discretize Eq. (6.125),

$$\begin{array}{cl} {E_{xy}|_{i + \frac{1}{2},j,k}^{n} =} & {\left( \frac{2\varepsilon_{0}\varepsilon_{2} - \sigma_{y}\Delta t}{2\varepsilon_{0}\varepsilon_{2} + \sigma_{y}\Delta t} \right)E_{xy}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ + & {\left\lbrack \frac{2\Delta t}{(2\varepsilon_{0}\varepsilon_{2} + \sigma_{y}\Delta t)\Delta y} \right\rbrack\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right).} \end{array}$$(6.140)

### 6.4.2 Unsplit PML

Berenger's PML is also known as split-field PML. Although this absorption boundary is very effective, the electromagnetic waves in the PML do not obey Maxwell's equations and are difficult to explain physically. In contrast, Chew and Weedon [[42](#ref01.xhtml_refbib_42)] proposed a PML that does not split the field.

Page 144From Eq. (6.85) and the PML conditional Eq. (6.108), Eqs. (6.78) and (6.79) become

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{yx}}{\partial t} = \frac{1}{s_{x}}\frac{\partial E_{z}}{\partial x}} \end{array}$$(6.141)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{yz}}{\partial t} = - \frac{1}{s_{z}}\frac{\partial E_{x}}{\partial z}.} \end{array}$$(6.142)

Adding together Eqs. (6.141) and (6.142) on both sides, we obtain

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{y}}{\partial t} = - \frac{1}{s_{z}}\frac{\partial E_{x}}{\partial z} + \frac{1}{s_{x}}\frac{\partial E_{z}}{\partial x}.} \end{array}$$(6.143)

The same is true for *E*,

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{y}}{\partial t} = \frac{1}{s_{z}}\frac{\partial H_{x}}{\partial z} - \frac{1}{s_{x}}\frac{\partial H_{z}}{\partial x}.} \end{array}$$(6.144)

These are Faraday and Ampere's laws within PML. Since 1/*s*[*z*] and 1/*s*[*x*] on the right-hand side are equivalent to stretching the coordinate system, these expressions are called Stretched-Coordinate Formulation.

These equations can be easily extended to three dimensions. Using Eqs. (6.125)–(6.136), we obtain

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{x}}{\partial t} = \frac{1}{s_{y}}\frac{\partial H_{z}}{\partial y} - \frac{1}{s_{z}}\frac{\partial H_{y}}{\partial z}} \end{array}$$(6.145)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{y}}{\partial t} = \frac{1}{s_{z}}\frac{\partial H_{x}}{\partial z} - \frac{1}{s_{x}}\frac{\partial H_{z}}{\partial x}} \end{array}$$(6.146)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{z}}{\partial t} = \frac{1}{s_{x}}\frac{\partial H_{y}}{\partial x} - \frac{1}{s_{y}}\frac{\partial H_{x}}{\partial y}} \end{array}$$(6.147)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{x}}{\partial t} = - \frac{1}{s_{y}}\frac{\partial E_{z}}{\partial y} + \frac{1}{s_{z}}\frac{\partial E_{y}}{\partial z}} \end{array}$$(6.148)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{y}}{\partial t} = - \frac{1}{s_{z}}\frac{\partial E_{x}}{\partial z} + \frac{1}{s_{x}}\frac{\partial E_{z}}{\partial x}} \end{array}$$(6.149)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{z}}{\partial t} = - \frac{1}{s_{x}}\frac{\partial E_{y}}{\partial x} + \frac{1}{s_{y}}\frac{\partial E_{x}}{\partial y}.} \end{array}$$(6.150)

For example, the condition,

$$\begin{array}{l} {s_{x} = s_{y} = 1,s_{z} \neq 1} \end{array}$$(6.151)

is required for a PML layer to be perpendicular to the *z*-axis.

On the other hand, Gedney [[43](#ref01.xhtml_refbib_43)] showed that by defining the medium in the PML as a medium with uniaxial anisotropy, the effect is similar to Berenger's PML. This PML is called Uniaxial PML (UPML). The UPML is exactly the same as Berenger's PML in the component of the electromagnetic field parallel to the interface, but there is a slight difference between these two in the perpendicular component. Gedney [[41](#ref01.xhtml_refbib_41)] also shows that UPML can be adapted to lossy and/or dispersive media.

Page 145

### 6.4.3 Convolutional PML (CPML)

An efficient way to apply Unsplit PML to FDTD for dispersive media is proposed by Roden and Gedney [[44](#ref01.xhtml_refbib_44)]. This method is called Convolutional PML (CPML). To apply Unsplit PML to FDTD, we express Equations (6.145) and (6.148) in the time domain using the convolution theorem:

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{x}}{\partial t} = {\overline{s}}_{y} \ast \frac{\partial H_{z}}{\partial y} - {\overline{s}}_{z} \ast \frac{\partial H_{y}}{\partial z}} \end{array}$$(6.152)

$$\begin{array}{l} {\mu_{0}\mu_{2}\frac{\partial H_{x}}{\partial t} = - {\overline{s}}_{y} \ast \frac{\partial E_{z}}{\partial y} + {\overline{s}}_{z}\frac{\partial E_{y}}{\partial z},} \end{array}$$(6.153)

where * denotes the convolution integral, and

$$\begin{array}{l} {{\overline{s}}_{\nu} = \mathcal{F}^{- 1}\left( \frac{1}{s_{\nu}} \right)} \end{array}$$(6.154)

where ℱ^(−1) denotes the inverse Fourier transform. Here we use *s[ν]* as the following generalized form [[45](#ref01.xhtml_refbib_45)] as

$$\begin{array}{l} {s_{\nu} = \kappa_{\nu} + \frac{\sigma_{\nu}}{a_{\nu} - i\omega\varepsilon_{0}}.} \end{array}$$(6.155)

The PML using this form is called the Complex Frequency Shifted PML (CFS-PML). Parameter *a[ν]* is introduced to prevent the imaginary part of *s[ν]* from diverging in the low frequency region (*ω* ∼ 0). However, the larger *a[ν]* is, the smaller the attenuation in the low-frequency region. Before performing the inverse Fourier transform of 1/*s*[*ν*], we transform Eq. (6.155) to

$$\begin{array}{l} {\frac{1}{s_{\nu}} = \frac{1}{\kappa_{\nu} + \frac{\sigma_{\nu}}{a_{\nu} - i\omega\varepsilon_{0}}} = \frac{a_{\nu} + i\omega\varepsilon_{0}}{a_{\nu}\kappa_{\nu} + \sigma_{\nu} - i\omega\kappa_{\nu}\varepsilon_{0}}.} \end{array}$$(6.156)

Here, we consider the following general form:

$$\begin{array}{lll} \frac{a - i\omega b}{c - i\omega d} & = & \frac{ad - i\omega bd}{d(c - i\omega d)} \\ & = & \frac{b(c - i\omega d) + ad - bc}{d(c - i\omega d)} \\ & = & {\frac{b}{d} + \frac{a/c - b/d}{1 - i\omega d/c}} \end{array}$$(6.157)

and

$$\begin{array}{l} {\mathcal{F}^{- 1}\left( \frac{1}{1 - i\omega\tau} \right) = \frac{1}{\tau}\exp\left( - \frac{t}{\tau} \right)u(t),} \end{array}$$(6.158)

Page 146where *u*(*t*) is a step function,

$$\begin{array}{l} {u(t) = \left\{ \begin{matrix} 0 & {(t < 0)} \\ 1 & {(t \geq 0)} \end{matrix} \right..} \end{array}$$(6.159)

Substituting Eq. (6.157) into Eq. (6.158),

$$\begin{array}{l} {\mathcal{F}^{- 1}\left( \frac{b}{d} + \frac{a/c - b/d}{1 - i\omega d/c} \right) = \frac{b}{d}\delta(t) + \frac{ad - bc}{d^{2}}\exp\left( - \frac{ct}{d} \right)u(t),} \end{array}$$(6.160)

where *δ*(*t*) is the Dirac's delta function. Furthermore, substituting *a* = *a*[*ν*], *b* = *ε*[0], *c* = *a*[*ν*]*κ*[*ν*] + *σ*[*ν*], and *d* = *κ**ε*[0], eventually we obtain

$$\begin{array}{l} {{\overline{s}}_{\nu} = \frac{1}{\kappa_{\nu}}\delta(t) - \zeta_{\nu}(t),} \end{array}$$(6.161)

where

$$\begin{array}{l} {\zeta_{\nu}(t) = - \frac{\sigma_{\nu}}{\kappa_{\nu}^{2}\varepsilon_{0}}\exp\left\lbrack - \left( \frac{a_{\nu}}{\varepsilon_{0}} + \frac{\sigma_{\nu}}{\kappa_{\nu}\varepsilon_{0}} \right)t \right\rbrack u(t).} \end{array}$$(6.162)

Substituting Eq. (6.161) into Eq. (6.152),

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{x}}{\partial t} = \frac{1}{\kappa_{y}}\frac{\partial H_{z}}{\partial y} - \frac{1}{\kappa_{z}}\frac{\partial H_{y}}{\partial z} + \zeta_{y}(t) \ast \frac{\partial H_{z}}{\partial y} - \zeta_{z}(t) \ast \frac{\partial H_{y}}{\partial z}} \end{array}$$(6.163)

is obtained. Using the following notation,

$$\begin{array}{l} {\Psi_{Exy}(t) = \zeta_{y}(t) \ast \frac{\partial H_{z}}{\partial y}} \end{array},$$(6.164)

$$\begin{array}{l} {\Psi_{Exz}(t) = \zeta_{z}(t) \ast \frac{\partial H_{y}}{\partial z},} \end{array}$$(6.165)

Eq. (6.163) is written as

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{2}\frac{\partial E_{x}}{\partial t} = \frac{1}{\kappa_{y}}\frac{\partial H_{z}}{\partial y} - \frac{1}{\kappa_{z}}\frac{\partial H_{y}}{\partial z} + \Psi_{Exy} - \Psi_{Exz}.} \end{array}$$(6.166)

### 6.4.4 Recursive computation for convolution integrals

Since *ζ*(*t*) is an exponential function, the convolution integral of the above equations can be computed recursively in FDTD. Consider the convolution integral shown in the following equation:

$$\begin{array}{l} {G(t) = F(t) \ast \chi(t) = \chi(t) \ast F(t) = \int_{- \infty}^{\infty}F(t - \tau)\chi(\tau)d\tau.} \end{array}$$(6.167)

Then, letting *χ*(*t*) be a function of the form

$$\begin{array}{l} {\chi(t) = a\exp( - \Gamma t)u(t),} \end{array}$$(6.168)

Page 147the integral range of Eq. (6.167) is from zero. Furthermore, discretizing Eq. (6.167) with respect to time *t*, we obtain

$$\begin{array}{l} {G^{n} = \int_{0}^{n\Delta t}F(n\Delta t - \tau)\chi(\tau)d\tau.} \end{array}$$(6.169)

Discretizing also for *τ*, we obtain

$$\begin{array}{cl} {G^{n} =} & {\sum\limits_{m = 0}^{n - 1}F^{n - m}\chi^{m}} \\ = & {F^{n}\chi^{0} + \sum\limits_{m = 1}^{n - 1}F^{n - m}\chi^{m}} \\ = & {F^{n}\chi^{0} + \sum\limits_{m = 0}^{n - 2}F^{n - 1 - m}\chi^{m + 1},} \end{array}$$(6.170)

where

$$\begin{array}{l} {\chi^{m} = \int_{m\Delta t}^{(m + 1)\Delta t}\chi(\tau)d\tau.} \end{array}$$(6.171)

Substituting Eq. (6.168) into Eq. (6.171), we obtain

$$\begin{array}{cl} {\chi^{m} =} & {\int_{m\Delta t}^{(m + 1)\Delta t}a\exp( - \Gamma\tau)d\tau} \\ = & {\frac{a}{\Gamma}\lbrack 1 - \exp( - \Gamma\Delta t)\rbrack\exp( - \Gamma m\Delta t)} \end{array}$$(6.172)

Therefore,

$$\begin{array}{l} {\chi^{m + 1} = \exp( - \Gamma\Delta t)\chi^{m}.} \end{array}$$(6.173)

Using Eq. (6.173), Eq. (6.170) finally becomes

$$\begin{array}{cl} {G^{n} =} & {F^{n}\chi^{0} + \sum\limits_{m = 0}^{n - 2}F^{n - 1 - m}\chi^{m + 1}} \\ = & {F^{n}\chi^{0} + \exp( - \Gamma\Delta t)\sum\limits_{m = 0}^{n - 2}F^{n - 1 - m}\chi^{m}} \\ = & {F^{n}\chi^{0} + \exp( - \Gamma\Delta t)G^{n - 1},} \end{array}$$(6.174)

where

$$\begin{array}{l} {\chi^{0} = \frac{b}{\Gamma}\lbrack 1 - \exp( - \Gamma\Delta t)\rbrack.} \end{array}$$(6.175)

Using this result, *Ψ*[*E**x**y*] in Eq. (6.164) can be calculated recursively as follows:

$$\begin{array}{l} {\Psi_{Exy}^{n} = b_{y}\Psi_{Exy}^{n - 1} + c_{y}\left. \frac{\partial H_{z}}{\partial y} \right|^{n}.} \end{array}$$(6.176)

Page 148Comparing Eq. (6.162) with Eqs. (6.174), we obtain

$$\begin{array}{l} {b_{y} = \exp\left\lbrack - \left( {\frac{a_{y}}{\varepsilon_{0}} + \frac{\sigma_{y}}{\kappa_{y}\varepsilon_{0}}} \right)\Delta t \right\rbrack} \end{array}$$(6.177)

and from the Eq. (6.175),

$$\begin{array}{cl} {c_{y} =} & {\frac{- \frac{\sigma_{y}}{\kappa_{y}^{2}\varepsilon_{0}}}{\frac{a_{y}}{\varepsilon_{0}} + \frac{\sigma_{y}}{\kappa_{\nu}\varepsilon_{0}}}\left\{ 1 - \exp\left\lbrack - \left( {\frac{a_{y}}{\varepsilon_{0}} + \frac{\sigma_{y}}{\kappa_{y}\varepsilon_{0}}} \right)\Delta t \right\rbrack \right\}} \\ = & {- \frac{\sigma_{y}}{\sigma_{y}\kappa_{y} + a_{y}\kappa_{y}^{2}}(1 - b_{y})} \end{array}$$(6.178)

and so on.

Using this result to discretize Eq. (6.166), we obtain

$$\begin{array}{ll} \ & {\frac{\varepsilon_{0}\varepsilon_{2}}{\Delta t}\left( E_{x}|_{i + \frac{1}{2},j,k}^{n} - E_{x}|_{i + \frac{1}{2},j,k}^{n - 1} \right)} \\ \ & {= \frac{1}{\kappa_{y}\Delta y}\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1}{\kappa_{z}\Delta z}\left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {+ {\left( \Psi_{Exy}|_{i + \frac{1}{2},j,k}^{n} - \Psi_{Exz}|_{i + \frac{1}{2},j,k}^{n} \right),}} \end{array}$$(6.179)

$$\begin{array}{cl} {E_{x}|_{i + \frac{1}{2},j,k}^{n} =} & {E_{x}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ + & {\frac{\Delta t}{\varepsilon_{0}\varepsilon_{2}\kappa_{y}\Delta y}\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ - & {\frac{\Delta t}{\varepsilon_{0}\varepsilon_{2}\kappa_{z}\Delta z}\left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ + & {\frac{\Delta t}{\varepsilon_{0}\varepsilon_{2}}\left( \Psi_{Exy}|_{i + \frac{1}{2},j,k}^{n} - \Psi_{Exz}|_{i + \frac{1}{2},j,k}^{n} \right),} \end{array}$$(6.180)

where

$$\begin{array}{ll} {\Psi_{Exy}|_{i + \frac{1}{2},j,k}^{n} =} & {b_{y}\Psi_{Exy}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {+ \frac{c_{y}}{\Delta y}{\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right),}} \end{array}$$(6.181)

$$\begin{array}{ll} {\Psi_{Exz}|_{i + \frac{1}{2},j,k}^{n} =} & {b_{z}\Psi_{Exz}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {+ \frac{c_{z}}{\Delta z}\left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.182)

Page 149

### 6.4.5 Lossy media

The CPML can be applied in the same way for lossy media. In this case, Eq. (6.163) is modified as

$$\begin{array}{l} {\varepsilon_{0}\varepsilon\frac{\partial E_{x}}{\partial t} + \sigma E_{x} = \frac{1}{\kappa_{y}}\frac{\partial H_{z}}{\partial y} - \frac{1}{\kappa_{z}}\frac{\partial H_{y}}{\partial z} + \zeta_{y}(t) \ast \frac{\partial H_{z}}{\partial y} - \zeta_{z}(t) \ast \frac{\partial H_{y}}{\partial z}} \end{array}$$(6.183)

Discretizing Eq. (6.183) with respect to time, we obtain

$$\begin{array}{ll} \ & {\varepsilon_{0}\varepsilon\frac{E_{x}^{n} - E_{x}^{n - 1}}{\Delta t} + \sigma\frac{E_{x}^{n} + E_{x}^{n - 1}}{2}} \\ \ & {= \frac{1}{\kappa_{y}}\frac{\partial H_{z}^{n - \frac{1}{2}}}{\partial y} - \frac{1}{\kappa_{z}}\frac{\partial H_{y}^{n - \frac{1}{2}}}{\partial z} + \zeta_{y}(t) \ast \frac{\partial H_{z}^{n - \frac{1}{2}}}{\partial y} - \zeta_{z}(t) \ast \frac{\partial H_{y}^{n - \frac{1}{2}}}{\partial z},} \end{array}$$(6.184)

and then

$$\begin{array}{ll} {E_{x}^{n} =} & {\left( \frac{2\varepsilon_{0}\varepsilon - \sigma\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)E_{x}^{n - 1} + \left( \frac{2\Delta t}{2\varepsilon_{0}\varepsilon + \sigma\Delta t} \right)} \\ \ & {\times \left\lbrack \frac{1}{\kappa_{y}}\frac{\partial H_{z}^{n - \frac{1}{2}}}{\partial y} - \frac{1}{\kappa_{z}}\frac{\partial H_{y}^{n - \frac{1}{2}}}{\partial z} + \zeta_{y}(t) \ast \frac{\partial H_{z}^{n - \frac{1}{2}}}{\partial y} - \zeta_{z}(t) \ast \frac{\partial H_{y}^{n - \frac{1}{2}}}{\partial z} \right\rbrack.} \end{array}$$(6.185)

#### 6.4.5.1 Dispersive media

The CPML is nothing more than replacing the **∇** × **H** calculation with a calculation involving convolution integrals. Take the *x* component as an example,

$$\begin{array}{l} {(\mathbf{\nabla} \times \mathbf{H})_{x}\rightarrow\frac{1}{\kappa_{y}}\frac{\partial H_{z}}{\partial y} - \frac{1}{\kappa_{z}}\frac{\partial H_{y}}{\partial z} + \zeta_{y}(t) \ast \frac{\partial H_{z}}{\partial y} - \zeta_{z}(t) \ast \frac{\partial H_{y}}{\partial z}.} \end{array}$$(6.186)

For a Drude dispersive medium using the ADE method, just replace **∇** × **H** in Eq. (6.52) (reproduced below) as Eq. (6.186), and we obtain

$$\begin{array}{ll} {\mathbf{E}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}{\widetilde{\varepsilon}}_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}{\widetilde{\varepsilon}}_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}\mathbf{E}^{n - 1}} \\ \ & {+ \frac{1}{\left\lbrack \frac{\varepsilon_{0}{\widetilde{\varepsilon}}_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left\lbrack \mathbf{\nabla} \times \mathbf{H}^{n - \frac{1}{2}} - \frac{1}{2}\left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)\mathbf{J}^{n - 1} \right\rbrack.} \end{array}$$(6.187)

Page 150If we write out the *x* component,

$$\begin{array}{ll} {E_{x}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}{\widetilde{\varepsilon}}_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}{\widetilde{\varepsilon}}_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}E_{x}^{n - 1}} \\ \ & {+ \frac{1}{\left\lbrack \frac{\varepsilon_{0}{\widetilde{\varepsilon}}_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left\lbrack \frac{1}{\kappa_{y}}\frac{\partial H_{z}^{n - \frac{1}{2}}}{\partial y} - \frac{1}{\kappa_{z}}\frac{\partial H_{y}^{n - \frac{1}{2}}}{\partial z} + \zeta_{y}(t) \ast \frac{\partial H_{z}^{n - \frac{1}{2}}}{\partial y} - \zeta_{z}(t) \ast \frac{\partial H_{y}^{n - \frac{1}{2}}}{\partial z} \right.} \\ \ & {\left. - \frac{1}{2}\left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)J_{x}^{n - 1} \right\rbrack.} \end{array}$$(6.188)

The same is true for the Lorentz dispersion media.

### 6.4.6 Parameters in PML

The thickness of the PML must be finite, and the outer wall must be terminated with a PEC. To eliminate reflection at the PEC, it is important to gradually increase the loss in the PML. The *s[ν]* used in CFS-PML to achieve this is

$$\begin{array}{l} {s_{\nu} = \kappa_{\nu} + \frac{\sigma_{\nu}}{a_{\nu} - i\omega\varepsilon_{0}}.} \end{array}$$(6.189)

The following shows how to give *σ[ν]*, *κ[ν]*, and *a[ν]* contained in *s[ν]*.

The conductivity *σ[z]* gives the attenuation of the propagating light. Assuming *z* = *z*[0] for the coordinates of the PML interface on the +*z* side and *d* for the thickness of the PML layer, the commonly used way to give the conductivity *σ[z]* is

$$\begin{array}{l} {\sigma_{z} = \sigma_{\max}\left( \frac{z - z_{0}}{d} \right)^{m},} \end{array}$$(6.190)

where *σ[max]* is the conductivity just before PEC. The reflection coefficient of the PML with the conductivity distribution given by this equation is a function of the angle of incidence *θ* and is given by

$$\begin{array}{l} {|r(\theta)| \simeq \exp\left\lbrack - \frac{2\sigma_{\max}d}{(m + 1)\varepsilon_{0}c}\cos\theta \right\rbrack.} \end{array}$$(6.191)

The coefficient 2 was caused by the PML round trip. If the maximum value of the reflection coefficient allowed is |*r*[max]|, the maximum value of the conductivity *σ*[max] is calculated from Eq. (6.191) as

$$\begin{array}{l} {\sigma_{\max} = - \frac{(m + 1)\varepsilon_{0}c}{2d}\ln|r_{\max}|,} \end{array}$$(6.192)

and this value should be used.

Page 151The *κ[ν]* gives the multiplier of evanescent wave attenuation, usually similar to *σ*[max],

$$\begin{array}{l} {\kappa_{z} = 1 + (\kappa_{\max} - 1)\left( \frac{z - z_{0}}{d} \right)^{m}} \end{array}$$(6.193)

is used [[46](#ref01.xhtml_refbib_46)].

On the other hand, *a[ν]* gives the attenuation at low frequencies. The larger *a[ν]* is, the smaller the attenuation is. Therefore, *a[ν]* is set to be maximum at the PML interface and zero at the PEC, contrary to the above two parameters, i.e.

$$\begin{array}{l} {a_{z} = a_{\max}\left( \frac{z_{0} + d - z}{d} \right)^{m}} \end{array}$$(6.194)

is usually used. [Figure 6.9](#chapter6.xhtml_fig6_9) summarizes the above PMA parameters.

As for the multiplier 3 ≤ *m* ≤ 4 is often used for *σ[ν]* and *κ[ν]*. On the other hand, for *a[ν]*, Gedney's book [[46](#ref01.xhtml_refbib_46)] uses *m* = 1 as an example. In this book, *κ*[max] = 15 and *a*[max] = 0.2 are used.

![The curves of alpha, kappa, and sigma in the P M L region between z 0 and z 0 plus d, are graphed. Object space lies before z 0\. P E C lies at z 0 plus d. Alpha decreases, kappa increases slowly, and sigma rises sharply. Dashed and solid lines mark changes. Vertical labels show alpha max, kappa max, and sigma max. A horizontal dashed line equals 1.](images/fig6_9.jpg)

Figure 6.9 Parameters in PML. [⏎](#chapter6.xhtml_b6fig6_9)

## 6.5 Sources

We will discuss the cases where the source is an oscillating electric dipole and a plane wave. For the plane wave, the Total Field/Scattered Field (TF/SF) method is described.

Page 152

### 6.5.1 Dipole sources

Consider the case where the source is a micro-oscillating dipole. The dipole moment **μ**(*t*) is given by

$$\begin{array}{l} {\mathbf{\mu}(t) = \mathbf{\mu}_{0}\sin\omega t.} \end{array}$$(6.195)

The current **I**(*t*) is given by the time derivative of the dipole moment as

$$\begin{array}{l} {\mathbf{I}(t) = \frac{d\mathbf{\mu}(t)}{dt} = \omega\mathbf{\mu}_{0}\cos\omega t.} \end{array}$$(6.196)

Using the cell size of Yee lattice, the current density **j**(*t*) is given as

$$\begin{array}{l} {\mathbf{j}(t) = \left\lbrack \frac{I_{x}(t)}{\Delta y\Delta z},\frac{I_{y}(t)}{\Delta x\Delta z},\frac{I_{z}(t)}{\Delta x\Delta y} \right\rbrack.} \end{array}$$(6.197)

When a current source is present, Ampere's law is given as

$$\begin{array}{l} {\nabla \times \mathbf{H} = \varepsilon_{0}\varepsilon\frac{\partial\mathbf{E}}{\partial t} + \mathbf{j}.} \end{array}$$(6.198)

Discretizing this equation as before, we obtain

$$\begin{array}{ll} {E_{x}|_{i + \frac{1}{2},j,k}^{n} =} & {E_{x}|_{i + \frac{1}{2},j,k}^{n - 1} + \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta z} \right)\left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon} \right)j_{x}^{n - \frac{1}{2}},} \end{array}$$(6.199)

$$\begin{array}{ll} {E_{y}|_{i,j + \frac{1}{2},k}^{n} =} & {E_{y}|_{i,j + \frac{1}{2},k}^{n - 1} + \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{x}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}|_{i,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}|_{i - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon} \right)j_{y}^{n - \frac{1}{2}},} \end{array}$$(6.200)

$$\begin{array}{ll} {E_{z}|_{i,j,k + \frac{1}{2}}^{n} =} & {E_{z}|_{i,j,k + \frac{1}{2}}^{n - 1} + \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}|_{i - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{x}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}|_{i,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right) - \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon} \right)j_{z}^{n - \frac{1}{2}}.} \end{array}$$(6.201)

As can be seen from these equations the location at which the current source is defined is the same as that of the electric field, and the time is the same as that of the magnetic field. At the grid point where the current source is located, the time evolution can be calculated using Eqs. (6.199), (6.200), and (6.201) instead of the Eqs. (6.7), (6.8), and (6.9). In the presence of Drude dispersion, we can follow Eq. (6.54).

Page 153

### 6.5.2 TF/SF method

When a plane wave is incident along the *z*-axis into a system periodic in the *x*- and *y*-directions, the extent of the incident plane wave is virtually infinite and the wave is really a plane wave. The plane wave can be easily introduced by adding the electric field in the *z* = *z*[0] plane and the magnetic field in the *z* = *z*[0] + *Δ**z*/2 plane to the field. However, an isolated system surrounded by PML requires some ingenuity. A commonly used method is the total field/scattered field (TF/SF) method. In this method, the entire electromagnetic field is calculated in the region where the object is located, and only the scattered field is calculated outside the region. As a result, a correction must be made at the boundary between the two to make them consistent.

Consider a plane wave incidence with TE*y* polarization (the electric field is perpendicular to the *y*-axis) as shown in [Figure 6.10](#chapter6.xhtml_fig6_10). In this case, non-zero components of incident plane wave are *E[x]*, *E[z]*, and *H[y]*. We treat the total electromagnetic field in the region *I*[1]*Δ**x* ≤ *x* ≤ *I*[2]*Δ**x*, *J*[1]*Δ**y* ≤ *y* ≤ *J*[2]*Δ**y*, and *K*[1]*Δ**z* ≤ *z* ≤ *K*[2]*Δ**z*, and only the scattered field outside this region. When calculating the time evolution of fields adjacent to the boundary between the total electromagnetic field region and the scattered field region (TF/SF boundary), some of the electromagnetic fields required for the calculation of fields in each region are included in different regions. The *H[y]* on *x* = (*I*[1] − 1/2)*Δ**x*, Page 154which is required for the calculation of the time evolution of *E[z]* on *x* = *I*[1]*Δ**x* included in the total electromagnetic field region, is in the scatterred field region. Therefore, it is necessary to add the incident field to make the total electromagnetic field. Namely,

$$\begin{array}{l} {H_{y}^{t}|_{I_{1} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} = H_{y}^{s}|_{I_{1} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}^{i}|_{I_{1} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}},} \end{array}$$(6.202)

![A grid shows S F region on the left and T F region on the right. T F slash S F boundary is marked at top and bottom. Field components H y, E x, and E z are labeled at grid points. Symbols include stars, circles with crosses, and arrows. Horizontal axis is x equals h times delta x. Vertical axis is z equals k 1 times delta z. The z axis is vertical and the x axis is horizontal.](images/fig6_10.jpg)

Figure 6.10 TF/SF method for the case of TE[y] polarized incidence. Corrections are required for the fields marked with *. [⏎](#chapter6.xhtml_b6fig6_10)

where the superscripts *t*, *s*, and *i* refer to the total electromagnetic field, the scattered field, and the incident field, respectively. Using this relationship, the time evolution is given as

$$\begin{array}{ll} \ & {E_{z}^{t}|_{I_{1},j,k + \frac{1}{2}}^{n} = E_{z}^{t}|_{I_{1},j,k + \frac{1}{2}}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{y}^{t}|_{I_{1} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{s}|_{I_{1} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{i}|_{I_{1} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{x}^{t}|_{I_{1},j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{t}|_{I_{1},j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.203)

Similarly, since

$$\begin{array}{l} {E_{z}^{s}|_{I_{1},j,k + \frac{1}{2}}^{n} = E_{z}^{t}|_{I_{1},j,k + \frac{1}{2}}^{n} - E_{z}^{i}|_{I_{1},j,k + \frac{1}{2}}^{n},} \end{array}$$(6.204)

the magnetic field in the scattered field region tangential to the TF/SF boundary is

$$\begin{array}{ll} \ & {H_{y}^{s}|_{I_{1} - \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} = H_{y}^{s}|_{I_{1} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{x}^{s}|_{I_{1} - \frac{1}{2},j,k + 1}^{n} - E_{x}^{s}|_{I_{1} - \frac{1}{2},j,k}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{z}^{t}|_{I_{1},j,k + \frac{1}{2}}^{n} - E_{z}^{i}|_{I_{1},j,k + \frac{1}{2}}^{n} - E_{z}^{s}|_{I_{1} - 1,j,k + \frac{1}{2}}^{n} \right).} \end{array}$$(6.205)

Other than the above two components, no correction is necessary because the time evolution calculation does not include a non-zero incident field component. Also, in the *x* = *I*[2]*Δ**x* boundary,

$$\begin{array}{ll} \ & {E_{z}^{t}|_{I_{2},j,k + \frac{1}{2}}^{n} = E_{z}^{t}|_{I_{2},j,k + \frac{1}{2}}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{y}^{s}|_{I_{2} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}^{i}|_{I_{2} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{t}|_{I_{2} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right){\left( H_{x}^{t}|_{I_{2},j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{t}|_{I_{2},j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right),}} \end{array}$$(6.206)

$$\begin{array}{ll} \ & {H_{y}^{s}|_{I_{2} + \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} = H_{y}^{s}|_{I_{2} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{x}^{s}|_{I_{2} + \frac{1}{2},j,k + 1}^{n} - E_{x}^{s}|_{I_{2} + \frac{1}{2},j,k}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{z}^{s}|_{I_{2} + 1,j,k + \frac{1}{2}}^{n} - E_{z}^{t}|_{I_{2},j,k + \frac{1}{2}}^{n} + E_{z}^{i}|_{I_{2},j,k + \frac{1}{2}}^{n} \right).} \end{array}$$(6.207)

Page 155On the other hand, on the *z* = *K*[1]*Δ**z* boundary,

$$\begin{array}{ll} \ & {E_{x}^{t}|_{i + \frac{1}{2},j,K_{1}}^{n} = E_{x}^{t}|_{i + \frac{1}{2},j,K_{1}}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{z}^{t}|_{i + \frac{1}{2},j + \frac{1}{2},K_{1}}^{n - \frac{1}{2}} - H_{z}^{t}|_{i + \frac{1}{2},j - \frac{1}{2},K_{1}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta z} \right)\left( H_{y}^{t}|_{i + \frac{1}{2},j,K_{1} + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{s}|_{i + \frac{1}{2},j,K_{1} - \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{i}|_{i + \frac{1}{2},j,K_{1} - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \end{array}$$(6.208)

$$\begin{array}{ll} \ & {H_{y}^{s}|_{i + \frac{1}{2},j,K_{1} - \frac{1}{2}}^{n + \frac{1}{2}} = H_{y}^{s}|_{i + \frac{1}{2},j,K_{1} - \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{x}^{t}|_{i + \frac{1}{2},j,K_{1}}^{n} - E_{x}^{i}|_{i + \frac{1}{2},j,K_{1}}^{n} - E_{x}^{s}|_{i + \frac{1}{2},j,K_{1} - 1}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{z}^{s}|_{i + 1,j,K_{1} - \frac{1}{2}}^{n} - E_{z}^{s}|_{i,j,K_{1} - \frac{1}{2}}^{n} \right).} \end{array}$$(6.209)

Also, on the *z* = *K*[2]*Δ**z* boundary,

$$\begin{array}{ll} \ & {E_{x}^{t}|_{i + \frac{1}{2},j,K_{2}}^{n} = E_{x}^{t}|_{i + \frac{1}{2},j,K_{2}}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{z}^{t}|_{i + \frac{1}{2},j + \frac{1}{2},K_{2}}^{n - \frac{1}{2}} - H_{z}^{t}|_{i + \frac{1}{2},j - \frac{1}{2},K_{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta z} \right)\left( H_{y}^{s}|_{i + \frac{1}{2},j,K_{2} + \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}^{i}|_{i + \frac{1}{2},j,K_{2} + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{t}|_{i + \frac{1}{2},j,K_{2} - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \end{array}$$(6.210)

$$\begin{array}{ll} \ & {H_{y}^{s}|_{i + \frac{1}{2},j,K_{2} + \frac{1}{2}}^{n + \frac{1}{2}} = H_{y}^{s}|_{i + \frac{1}{2},j,K_{2} + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{x}^{s}|_{i + \frac{1}{2},j,K_{2} + 1}^{n} - E_{x}^{t}|_{i + \frac{1}{2},j,K_{2}}^{n} + E_{x}^{i}|_{i + \frac{1}{2},j,K_{2}}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{z}^{s}|_{i + 1,j,K_{2} + \frac{1}{2}}^{n} - E_{z}^{s}|_{i,j,K_{2} + \frac{1}{2}}^{n} \right).} \end{array}$$(6.211)

Furthermore, on the *y* = *J*[1]*Δ**y* boundary,

$$\begin{array}{ll} \ & {H_{x}^{s}|_{i,J_{1} - \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} = H_{x}^{s}|_{i,J_{1} - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{z}^{t}|_{i,J_{1},k + \frac{1}{2}}^{n} - E_{z}^{i}|_{i,J_{1},k + \frac{1}{2}}^{n} - E_{z}^{s}|_{i,J_{1} - 1,k + \frac{1}{2}}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{y}^{s}|_{i,J_{1} - \frac{1}{2},k + 1}^{n} - E_{y}^{s}|_{i,J_{1} - \frac{1}{2},k}^{n} \right),} \end{array}$$(6.212)

$$\begin{array}{ll} \ & {H_{z}^{s}|_{i + \frac{1}{2},J_{1} - \frac{1}{2},k}^{n + \frac{1}{2}} = H_{z}^{s}|_{i + \frac{1}{2},J_{1} - \frac{1}{2},k}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{y}^{s}|_{i + 1,J_{1} - \frac{1}{2},k}^{n} - E_{y}^{s}|_{i,J_{1} - \frac{1}{2},k}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{x}^{t}|_{i + \frac{1}{2},J_{1},k}^{n} - E_{x}^{i}|_{i + \frac{1}{2},J_{1},k}^{n} - E_{x}^{s}|_{i + \frac{1}{2},J_{1} - 1,k}^{n} \right).} \end{array}$$(6.213)

Page 156Also, on the *y* = *J*[2]*Δ**y* boundary,

$$\begin{array}{ll} \ & {H_{x}^{s}|_{i,J_{2} + \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} = H_{x}^{s}|_{i,J_{2} + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{z}^{s}|_{i,J_{2} + 1,k + \frac{1}{2}}^{n} - E_{z}^{t}|_{i,J_{2},k + \frac{1}{2}}^{n} + E_{z}^{i}|_{i,J_{2},k + \frac{1}{2}}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{y}^{s}|_{i,J_{2} - \frac{1}{2},k + 1}^{n} - E_{y}^{s}|_{i,J_{2} - \frac{1}{2},k}^{n} \right),} \end{array}$$(6.214)

$$\begin{array}{ll} \ & {H_{z}^{s}|_{i + \frac{1}{2},J_{2} + \frac{1}{2},k}^{n + \frac{1}{2}} = H_{z}^{s}|_{i + \frac{1}{2},J_{2} + \frac{1}{2},k}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{y}^{s}|_{i + 1,J_{2} + \frac{1}{2},k}^{n} - E_{y}^{s}|_{i,J_{2} + \frac{1}{2},k}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{x}^{s}|_{i + \frac{1}{2},J_{2} + 1,k + 1}^{n} - E_{x}^{t}|_{i + \frac{1}{2},J_{2},k}^{n} + E_{x}^{i}|_{i + \frac{1}{2},J_{2},k}^{n} \right).} \end{array}$$(6.215)

The only fields that should be stored in the calculation are the total electromagnetic field in the total field region and the scattered field in the scattered field region. After performing the usual time evolution calculations using these fields, we can make corrections for the incident fields.

The same is true for TM*y* polarization (the magnetic field is perpendicular to the *y*-axis). In this case, the incident plane wave has only *E[y]*, *H[x]*, and *H[z]* components. On the *x* = *I*[1]*Δ**x* boundary,

$$\begin{array}{ll} \ & {E_{y}^{t}|_{i,j + \frac{1}{2},k}^{n} = E_{y}^{t}|_{i,j + \frac{1}{2},k}^{n - 1} + \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{x}^{t}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{t}|_{i,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{z}^{t}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}^{s}|_{i - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}^{i}|_{i - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right).} \end{array}$$(6.216)

Similarly,

$$\begin{array}{ll} \ & {H_{z}^{s}|_{i - \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} = H_{z}^{s}|_{i - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{y}^{t}|_{i,j + \frac{1}{2},k}^{n} - E_{y}^{i}|_{i,j + \frac{1}{2},k}^{n} - E_{y}^{s}|_{i - 1,j + \frac{1}{2},k}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{x}^{s}|_{i - \frac{1}{2},j + 1,k}^{n} - E_{x}^{s}|_{i - \frac{1}{2},j,k}^{n} \right).} \end{array}$$(6.217)

On the *x* = *I*[2]*Δ**x* boundary,

$$\begin{array}{ll} \ & {E_{y}^{t}|_{I,j + \frac{1}{2},k}^{n} = E_{y}^{t}|_{I,j + \frac{1}{2},k}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{x}^{t}|_{I,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{t}|_{I,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{z}^{s}|_{I + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}^{i}|_{I + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}^{t}|_{I - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right),} \end{array}$$(6.218)

$$\begin{array}{ll} \ & {H_{z}^{s}|_{I + \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} = H_{z}^{s}|_{I + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta x} \right)\left( E_{y}^{s}|_{I + 1,j + \frac{1}{2},k}^{n} - E_{y}^{t}|_{I,j + \frac{1}{2},k}^{n} + E_{y}^{i}|_{I,j + \frac{1}{2},k}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{x}^{s}|_{I + \frac{1}{2},j + 1,k}^{n} - E_{x}^{s}|_{I + \frac{1}{2},j,k}^{n} \right).} \end{array}$$(6.219)

Page 157On the other hand, on the *y* = *J*[1]*Δ**y* boundary,

$$\begin{array}{ll} \ & {E_{x}^{t}|_{i + \frac{1}{2},j,k}^{n} = E_{x}^{t}|_{i + \frac{1}{2},j,k}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{z}^{t}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}^{s}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}^{i}|_{i + \frac{1}{2},j - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta z} \right)\left( H_{y}^{t}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{t}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right),} \end{array}$$(6.220)

$$\begin{array}{ll} \ & {E_{z}^{t}|_{i,j,k + \frac{1}{2}}^{n} = E_{z}^{t}|_{i,j,k + \frac{1}{2}}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{y}^{t}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{t}|_{i - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{x}^{t}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{s}|_{i,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{i}|_{i,j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.221)

Also, on the *y* = *J*[2]*Δ**y* boundary,

$$\begin{array}{ll} \ & {E_{x}^{t}|_{i + \frac{1}{2},J,k}^{n} = E_{x}^{t}|_{i + \frac{1}{2},J,k}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{z}^{s}|_{i + \frac{1}{2},J + \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}^{i}|_{i + \frac{1}{2},J + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}^{t}|_{i + \frac{1}{2},J - \frac{1}{2},k}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta z} \right)\left( H_{y}^{t}|_{i + \frac{1}{2},J,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{t}|_{i + \frac{1}{2},J,k - \frac{1}{2}}^{n - \frac{1}{2}} \right),} \end{array}$$(6.222)

$$\begin{array}{ll} \ & {E_{z}^{t}|_{i,J,k + \frac{1}{2}}^{n} = E_{z}^{t}|_{i,J,k + \frac{1}{2}}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{y}^{t}|_{i + \frac{1}{2},J,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{t}|_{i - \frac{1}{2},J,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta y} \right)\left( H_{x}^{s}|_{i,J + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}^{i}|_{i,J + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{t}|_{i,J - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.223)

Furthermore, on the *z* = *K*[1]*Δ**z* boundary,

$$\begin{array}{ll} \ & {E_{y}^{t}|_{i,j + \frac{1}{2},k}^{n} = E_{y}^{t}|_{i,j + \frac{1}{2},k}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta z} \right)\left( H_{x}^{t}|_{i,j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{s}|_{i,j + \frac{1}{2},k - \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{i}|_{i,j + \frac{1}{2},k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{z}^{t}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} - H_{z}^{t}|_{i - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right),} \end{array}$$(6.224)

$$\begin{array}{ll} \ & {H_{x}^{s}|_{i,j + \frac{1}{2},k - \frac{1}{2}}^{n + \frac{1}{2}} = H_{x}^{s}|_{i,j + \frac{1}{2},k - \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{z}^{s}|_{i,j + 1,k - \frac{1}{2}}^{n} - E_{z}^{s}|_{i,j,k - \frac{1}{2}}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{y}^{t}|_{i,j + \frac{1}{2},k}^{n} - E_{y}^{i}|_{i,j + \frac{1}{2},k}^{n} - E_{y}^{s}|_{i,j + \frac{1}{2},k - 1}^{n} \right).} \end{array}$$(6.225)

Page 158Also, on the *z* = *K*[2]*Δ**z* boundary,

$$\begin{array}{ll} \ & {E_{y}^{t}|_{i,j + \frac{1}{2},K}^{n} = E_{y}^{t}|_{i,j + \frac{1}{2},K}^{n - 1}} \\ \ & {+ \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta z} \right)\left( H_{x}^{s}|_{i,j + \frac{1}{2},K + \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}^{i}|_{i,j + \frac{1}{2},K + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{t}|_{i,j + \frac{1}{2},K - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \left( \frac{\Delta t}{\varepsilon_{0}\varepsilon\Delta x} \right)\left( H_{z}^{t}|_{i + \frac{1}{2},j + \frac{1}{2},K}^{n - \frac{1}{2}} - H_{z}^{t}|_{i - \frac{1}{2},j + \frac{1}{2},K}^{n - \frac{1}{2}} \right)} \end{array}$$(6.226)

$$\begin{array}{ll} \ & {H_{x}^{s}|_{i,j + \frac{1}{2},K + \frac{1}{2}}^{n + \frac{1}{2}} = H_{x}^{s}|_{i,j + \frac{1}{2},K + \frac{1}{2}}^{n - \frac{1}{2}}} \\ \ & {- \left( \frac{\Delta t}{\mu_{0}\mu\Delta y} \right)\left( E_{z}^{s}|_{i,j + 1,K + \frac{1}{2}}^{n} - E_{z}^{s}|_{i,j,K + \frac{1}{2}}^{n} \right)} \\ \ & {+ \left( \frac{\Delta t}{\mu_{0}\mu\Delta z} \right)\left( E_{y}^{s}|_{i,j + \frac{1}{2},K + 1}^{n} - E_{y}^{t}|_{i,j + \frac{1}{2},K}^{n} + E_{y}^{i}|_{i,j + \frac{1}{2},K}^{n} \right).} \end{array}$$(6.227)

### 6.5.3 Dispersive medium crossing TF/SF boundary

An example of the electric field *E[z]* at *x* = *I*[1]*Δ**x* when the medium follows a Drude dispersion and the incident field is TE[y] polarized,

$$\begin{array}{ll} {E_{z}^{t}|_{I_{1},j,k + \frac{1}{2}}^{n} =} & {\frac{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} - \frac{\sigma}{2} - \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}E_{z}^{t}|_{I_{1},j,k + \frac{1}{2}}^{n - 1}} \\ \ & {+ \frac{1/\Delta x}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\times \left( H_{y}^{t}|_{I_{1} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{s}|_{I_{1} + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} - H_{y}^{i}|_{I_{1} + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} \right)} \\ \ & {- \frac{1/\Delta y}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & \left( H_{x}^{t}|_{I_{1},j + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} - H_{x}^{t}|_{I_{1},j - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right) \\ \ & {+ \frac{1}{2}\frac{1}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}} \\ \ & {\left( 1 + \frac{1 - \Gamma\Delta t/2}{1 + \Gamma\Delta t/2} \right)J_{z}^{t}|_{I_{1},j,k + \frac{1}{2}}^{n - 1}.} \end{array}$$(6.228)

Page 159Therefore, after performing the calculations with the usual ADE, only the correction corresponding to the incident field as

$$\begin{array}{l} {- \frac{1/\Delta x}{\left\lbrack \frac{\varepsilon_{0}\varepsilon_{\infty}}{\Delta t} + \frac{\sigma}{2} + \frac{1}{2}\left( \frac{\varepsilon_{0}\omega_{p}^{2}\Delta t/2}{1 + \Gamma\Delta t/2} \right) \right\rbrack}H_{y}^{i}|_{I_{1} + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}}} \end{array}$$(6.229)

is required. In other words, we only need to change the coefficients of the incident field.

### 6.5.4 Numerical dispersion

If all of the TF/SF boundaries are set in free space with no dispersion, it would seem that no problems arise because the incident electromagnetic field at the boundaries can be calculated analytically. In practice, however, a problem arises. This problem is caused by the numerical dispersion inherent to FDTD. Numerical dispersion is also called grid dispersion.

The wave number *k̃* obtained by the FDTD method deviates from the theoretical wave number and is given by

$$\begin{array}{ll} {\left\lbrack \frac{1}{v_{p}\Delta t}\sin\left( \frac{\omega\Delta t}{2} \right) \right\rbrack^{2} =} & {\left\lbrack \frac{1}{\Delta x}\sin\left( \frac{{\widetilde{k}}_{x}\Delta x}{2} \right) \right\rbrack^{2} + \left\lbrack \frac{1}{\Delta y}\sin\left( \frac{{\widetilde{k}}_{y}\Delta y}{2} \right) \right\rbrack^{2}} \\ \ & {+ \left\lbrack \frac{1}{\Delta z}\sin\left( \frac{{\widetilde{k}}_{z}\Delta z}{2} \right) \right\rbrack^{2},} \end{array}$$(6.230)

where *v[p]* is the phase velocity. This relation is the numerical dispersion in FDTD. In the limit of *Δ**x*, *Δ**y*, *Δ**z*, *Δ**t* → 0, this equation converges to the following dispersion relation for ordinary plane waves,

$$\begin{array}{l} {\left( \frac{\omega}{v_{p}} \right)^{2} = k_{x}^{2} + k_{y}^{2} + k_{z}^{2}.} \end{array}$$(6.231)

When the analytically determined incident field is applied to the TF/SF boundary, there is a phase difference with the incident field propagating in the TF region as it evolves with time, as shown in [Figure 6.11](#chapter6.xhtml_fig6_11). This is the source of the scattered field that does not actually exist and becomes a source of error.

![A plane wave enters from the top with horizontal wave front lines. It passes through T F slash S F boundary. T F region is below and shaded. S F region is on the right. Scattered light arcs are shown in both regions. Vertical spacing between lines shows phase delay.](images/fig6_11.jpg)

Figure 6.11 Scattered light generation due to numerical dispersion. The dashed line is the wavefront obtained analytically and the solid line is the wavefront obtained by the FDTD method. [⏎](#chapter6.xhtml_b6fig6_11)

The TF/SF boundary might be set in a uniform medium, such as plane wave incidence on an isolated object in free space as shown in [Figure 6.12(a)](#chapter6.xhtml_fig6_12). However, in real systems, as shown in [Figure 6.12(b)](#chapter6.xhtml_fig6_12), the object is often placed on some substrate. In this case, obtaining the incident field analytically is quite complicated, even if numerical dispersion is ignored. In the case of the pulsed light source, the frequency distribution is broad, so the time waveform must be Fourier transformed and expressed in the frequency domain, and the reflection and transmission coefficients for each frequency component must be calculated and transformed back into the time domain.

Page 160A common method to solve these problems is to perform an auxiliary 1D FDTD calculation for the incident field in the propagation direction of the incident field (direction of the wave vector) and use the result as the incident field in the TF/SF method. The advantage of this method is that it can be easily applied even when the computational domain includes substrates or multilayers.

Page 161This method is simple if the direction of propagation of the incident field is along the coordinate axes, but if it is inclined to the axes, the position where the electromagnetic field is defined in the 1D FDTD is different from that in the 3D FDTD. Therefore, if one tries to use the results of 1D FDTD as input for 3D FDTD, interpolation and other innovations are required. It also cannot be applied to systems with substrates.

![Two diagrams labeled a and b show a plane wave entering from the top. In both, a circular object is placed inside medium 1\. In b, medium 2 is added below as a substrate. A dashed boundary marks the T F slash S F region. Points A and B mark the top of medium 2.](images/fig6_12.jpg)

Figure 6.12 System with object (a) in free space and (b) on substrate. [⏎](#chapter6.xhtml_b6fig6_12)

### 6.5.5 Obliquely incident plane wave

We introduce the method given by Zhang and Seideman [[47](#ref01.xhtml_refbib_47)] for handling an obliquely incident plane wave when the medium contains a substrate or multilayer whose interface is perpendicular to one of the coordinate axes. As an example, consider a system uniform in the *y*-direction and an incident plane wave with TE[y] polarization, where the wave vector **k** is in the *xz* plane and the magnetic field points in the *y*-direction. Assume that the permittivity varies only in the *z*-direction.

Maxwell's equations in the frequency domain are

$$\begin{array}{l} {\frac{\partial E_{x}}{\partial z} - \frac{\partial E_{z}}{\partial x} = i\omega\mu_{0}H_{y},} \end{array}$$(6.232)

$$\begin{array}{l} {\frac{\partial H_{y}}{\partial x} = - i\omega\varepsilon_{0}\varepsilon(\omega)E_{z},} \end{array}$$(6.233)

$$\begin{array}{l} {\frac{\partial H_{y}}{\partial z} = i\omega\varepsilon_{0}\varepsilon(\omega)E_{x},} \end{array}$$(6.234)

where *ε*(*ω*) is the complex relative permittivity including loss and dispersion, and the relative permeability is assumed to be *μ* = 1 for all media. First, we have to express these equations as one-dimensional propagation along the *z*-direction. Differentiating Eq. (6.233) with respect to *x* and substituting into Eq. (6.232), we obtain

$$\begin{array}{l} {\frac{\partial E_{x}}{\partial z} = i\omega\mu_{0}H_{y} + \frac{1}{- i\omega\varepsilon_{0}\varepsilon(\omega)}\frac{\partial^{2}H_{y}}{\partial x^{2}}.} \end{array}$$(6.235)

Due to the phase matching condition, the wave number *k[x]* in the *x*-direction takes the same value in all layers, and then,

$$\begin{array}{l} {\frac{\partial^{2}H_{y}}{\partial x^{2}} = - k_{x}^{2}H_{y}} \end{array}$$(6.236)

is obtained. If the first layer on the incident side has no loss, when its relative permittivity is *ε*[1*r*] and the angle of incidence is *θ*, *k[x]* is given as

$$\begin{array}{l} {k_{x} = \omega\sqrt{\varepsilon_{0}\varepsilon_{1r}\mu_{0}}\sin\theta.} \end{array}$$(6.237)

Substituting Eq. (6.237) into Eq. (6.236), and further substituting Eq. (6.236) into Eq. (6.235), we obtain

$$\begin{array}{l} {\frac{\partial E_{x}}{\partial z} = i\omega\mu_{0}\left\lbrack \frac{\varepsilon(\omega) - \varepsilon_{1r}\sin^{2}\theta}{\varepsilon(\omega)} \right\rbrack H_{y}.} \end{array}$$(6.238)

Page 162If the medium is neither lossy nor dispersive, these equations can be easily converted to the time domain and adapted to FDTD. However, for lossy or dispersive media, another effort is needed. This contrivance is made by Jiang et al. [[48](#ref01.xhtml_refbib_48)].

We introduce a new variable *H*[*z*]^′ to decompose Eq. (6.238) into two parts as follows:

$$\begin{array}{l} {\frac{\partial E_{x}}{\partial z} = i\omega\mu_{0}H_{y}^{\prime},} \end{array}$$(6.239)

$$\begin{array}{l} {H_{y}^{\prime} = \frac{\varepsilon(\omega) - \varepsilon_{1r}\sin^{2}\theta}{\varepsilon(\omega)}H_{y}.} \end{array}$$(6.240)

In the case of a dispersive medium, Eqs. (6.234) and (6.239) can be discretized in the time domain using the usual ADE. Next multiplying both sides of Eq. (6.240) with *ε*[*z*](*ω*), we obtain

$$\begin{array}{l} {\varepsilon(\omega)H_{y}^{\prime} = \lbrack\varepsilon(\omega) - \varepsilon_{1r}\sin^{2}\theta\rbrack H_{y}.} \end{array}$$(6.241)

First, consider the case of a lossy medium, that is,

$$\begin{array}{l} {\varepsilon(\omega) = \varepsilon_{\infty} - \frac{\sigma}{i\omega\varepsilon_{0}}.} \end{array}$$(6.242)

Substituting Eq. (6.242) into Eq. (6.241), we obtain

$$\begin{array}{l} {\left( \varepsilon_{\infty} - \frac{\sigma}{i\omega\varepsilon_{0}} \right)H_{y}^{\prime} = \left( \varepsilon^{\prime} - \frac{\sigma}{i\omega\varepsilon_{0}} \right)H_{y},} \end{array}$$(6.243)

$$\begin{array}{l} {( - i\omega\varepsilon_{0}\varepsilon_{\infty} + \sigma)H_{y}^{\prime} = ( - i\omega\varepsilon_{0}\varepsilon^{\prime} + \sigma)H_{y},} \end{array}$$(6.244)

where

$$\begin{array}{l} {\varepsilon^{\prime} = \varepsilon_{\infty} - \varepsilon_{1r}\sin^{2}\theta.} \end{array}$$(6.245)

Expressing Eq. (6.244) in the time domain, we obtain

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{\infty}\frac{\partial H_{y}^{\prime}}{\partial t} + \sigma H_{y}^{\prime} = \varepsilon_{0}\varepsilon^{\prime}\frac{\partial H_{y}}{\partial t} + \sigma H_{y}.} \end{array}$$(6.246)

The time domain Eqs. (6.234), (6.239), and (6.246) are required for the time evolution of the 1D FDTD. These equations can be summarized as

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{\infty}\frac{\partial E_{x}}{\partial t} + \sigma E_{x} = - \frac{\partial H_{y}}{\partial z}} \end{array},$$(6.247)

$$\begin{array}{l} {\mu_{0}\frac{\partial H_{y}^{\prime}}{\partial t} = - \frac{\partial E_{x}}{\partial z}} \end{array},$$(6.248)

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{\infty}\frac{\partial H_{y}^{\prime}}{\partial t} + \sigma H_{y}^{\prime} = \varepsilon_{0}\varepsilon^{\prime}\frac{\partial H_{y}}{\partial t} + \sigma H_{y}.} \end{array}$$(6.249)

Page 163Next, we consider the discretization of Eq. (6.249), that is,

$$\begin{array}{ll} \ & {\varepsilon_{0}\varepsilon_{\infty}\frac{H_{y}^{\prime}|^{n + \frac{1}{2}} - H_{y}^{\prime}|^{n - \frac{1}{2}}}{\Delta t} + \sigma\frac{H_{y}^{\prime}|^{n + \frac{1}{2}} + H_{y}^{\prime}|^{n - \frac{1}{2}}}{2}} \\ = & {\varepsilon_{0}\varepsilon^{\prime}\frac{H_{y}|^{n + \frac{1}{2}} - H_{y}|^{n - \frac{1}{2}}}{\Delta t} + \sigma\frac{H_{y}|^{n + \frac{1}{2}} + H_{y}|^{n - \frac{1}{2}}}{2}.} \end{array}$$(6.250)

Therefore, we obtain

$$\begin{array}{ll} {H_{y}|^{n + \frac{1}{2}} =} & {\frac{2\varepsilon_{0}\varepsilon^{\prime} - \sigma\Delta t}{2\varepsilon_{0}\varepsilon^{\prime} + \sigma\Delta t}H_{y}|^{n - \frac{1}{2}} + \frac{2\varepsilon_{0}\varepsilon_{\infty} + \sigma\Delta t}{2\varepsilon_{0}\varepsilon^{\prime} + \sigma\Delta t}H_{y}^{\prime}|^{n + \frac{1}{2}}} \\ \ & {- \frac{2\varepsilon_{0}\varepsilon_{\infty} - \sigma\Delta t}{2\varepsilon_{0}\varepsilon^{\prime} + \sigma\Delta t}H_{y}^{\prime}|^{n + \frac{1}{2}}.} \end{array}$$(6.251)

As an example, let consider the case where the permittivity of the medium obeys the Drude dispersion illustrated as

$$\begin{array}{l} {\varepsilon(\omega) = \varepsilon_{\infty} - \frac{\omega_{p}^{2}}{\omega^{2} + i\Gamma\omega}.} \end{array}$$(6.252)

Substituting Eq. (6.252) into Eq. (6.241), we obtain

$$\begin{array}{l} {\left( \varepsilon_{\infty} - \frac{\omega_{p}^{2}}{\omega^{2} + i\Gamma\omega} \right)H_{y}^{\prime} = \left( \varepsilon_{\infty} - \frac{\omega_{p}^{2}}{\omega^{2} + i\Gamma\omega} - \varepsilon_{1r}\sin^{2}\theta \right)H_{y},} \end{array}$$(6.253)

$$\begin{array}{ll} \ & {(\varepsilon_{\infty}\omega^{2} + i\Gamma\varepsilon_{\infty}\omega - \omega_{p}^{2})H_{y}^{\prime}} \\ \ & {= \lbrack(\varepsilon_{\infty} - \varepsilon_{1r}\sin^{2}\theta)\omega^{2} + i\Gamma(\varepsilon_{\infty} - \varepsilon_{1r}\sin^{2}\theta)\omega - \omega_{p}^{2}\rbrack H_{y}.} \end{array}$$(6.254)

In the time domain, it is expressed as

$$\begin{array}{ll} \ & {\varepsilon_{\infty}\frac{\partial^{2}H_{y}^{\prime}}{\partial t^{2}} + \Gamma\varepsilon_{\infty}\frac{\partial H_{y}^{\prime}}{\partial t} + \omega_{p}^{2}H_{y}^{\prime}} \\ \ & {= (\varepsilon_{\infty} - \varepsilon_{1r}\sin^{2}\theta)\frac{\partial^{2}H_{y}}{\partial t^{2}} + \Gamma(\varepsilon_{\infty} - \varepsilon_{1r}\sin^{2}\theta)\frac{\partial H_{y}}{\partial t} + \omega_{p}^{2}H_{y}.} \end{array}$$(6.255)

Equations (6.234), (6.239), and (6.255) are required for the time evolution of the 1D FDTD. These equations are expressed in the time domain and summarized as

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{\infty}\frac{\partial E_{x}}{\partial t} + J_{x} = - \frac{\partial H_{y}}{\partial z}} \end{array},$$(6.256)

$$\begin{array}{l} {\mu_{0}\frac{\partial H_{y}^{\prime}}{\partial t} = - \frac{\partial E_{x}}{\partial z}} \end{array},$$(6.257)

$$\begin{array}{ll} \ & {\varepsilon_{\infty}\frac{\partial^{2}H_{y}^{\prime}}{\partial t^{2}} + \Gamma\varepsilon_{\infty}\frac{\partial H_{y}^{\prime}}{\partial t} + \omega_{p}^{2}H_{y}^{\prime}} \\ \ & {= (\varepsilon_{\infty} - \varepsilon_{1r}\sin^{2}\theta)\frac{\partial^{2}H_{y}}{\partial t^{2}} + \Gamma(\varepsilon_{\infty} - \varepsilon_{1r}\sin^{2}\theta)\frac{\partial H_{y}}{\partial t} + \omega_{p}^{2}H_{y}.} \end{array}$$(6.258)

Page 164Next, we consider the discretization of Eq. (6.258). Here we need to deal with the second-order derivative with respect to time. Discretizing this second-order derivative in the same way as before, we obtain

$$\begin{array}{l} {\frac{\partial^{2}H}{\partial t^{2}} = \frac{H|^{n + \frac{1}{2}} - 2H|^{n - \frac{1}{2}} + H|^{n - \frac{3}{2}}}{\Delta t^{2}}.} \end{array}$$(6.259)

The first-order and zeroth-order derivatives usually used are

$$\begin{array}{l} {\frac{\partial H}{\partial t} = \frac{H|^{n + \frac{1}{2}} - H|^{n - \frac{1}{2}}}{\Delta t},} \end{array}$$(6.260)

$$\begin{array}{l} {H = \frac{H|^{n + \frac{1}{2}} + H|^{n - \frac{1}{2}}}{2}.} \end{array}$$(6.261)

Equation (6.259) is the field at time *t* = (*n* − 1/2)*Δ**t*, but Eqs. (6.260) and (6.261) are at time *t* = *n**Δ**t*, so the times are not identical. Therefore, to match the time to *t* = (*n* − 1/2)*Δ**t*,

$$\begin{array}{l} {\frac{\partial H}{\partial t} = \frac{H|^{n + \frac{1}{2}} - H|^{n - \frac{3}{2}}}{2\Delta t}} \end{array}$$(6.262)

$$\begin{array}{l} {H = H|^{n - \frac{1}{2}}} \end{array}$$(6.263)

must be used. As an alternative, Zhang et al. [[47](#ref01.xhtml_refbib_47)] use the following equation instead of the above equation:

$$\begin{array}{l} {H = \frac{H|^{n + \frac{1}{2}} + H|^{n - \frac{3}{2}}}{2}.} \end{array}$$(6.264)

Substituting Eqs. (6.259), (6.262), and (6.263) into Eq. (6.258), we obtain

$$\begin{array}{ll} \ & {\varepsilon_{\infty}\frac{H_{y}^{\prime}|^{n + \frac{1}{2}} - 2H_{y}^{\prime}|^{n - \frac{1}{2}} + H_{y}^{\prime}|^{n - \frac{3}{2}}}{\Delta t^{2}} + \Gamma\varepsilon_{\infty}\frac{H_{y}^{\prime}|^{n + \frac{1}{2}} - H_{y}^{\prime}|^{n - \frac{3}{2}}}{2\Delta t} + \omega_{p}^{2}H_{y}^{\prime}|^{n - \frac{1}{2}}} \\ = & {\varepsilon^{\prime}\frac{H_{y}|^{n + \frac{1}{2}} - 2H_{y}|^{n - \frac{1}{2}} + H_{y}|^{n - \frac{3}{2}}}{\Delta t^{2}} + \Gamma\varepsilon^{\prime}\frac{H_{y}|^{n + \frac{1}{2}} - H_{y}|^{n - \frac{3}{2}}}{2\Delta t} + \omega_{p}^{2}H_{y}|^{n - \frac{1}{2}}.} \end{array}$$(6.265)

Therefore,

$$\begin{array}{ll} {H_{y}|^{n + \frac{1}{2}} =} & {\frac{4\varepsilon^{\prime} - 2\omega_{p}^{2}\Delta t^{2}}{\varepsilon^{\prime}(2 + \Gamma\Delta t)}H_{y}|^{n - \frac{1}{2}} - \frac{\varepsilon^{\prime}(2 - \Gamma\Delta t)}{\varepsilon^{\prime}(2 + \Gamma\Delta t)}H_{y}|^{n - \frac{3}{2}}} \end{array}$$(6.266)

$$\begin{array}{ll} \ & {+ \frac{\varepsilon_{\infty}(2 + \Gamma\Delta t)}{\varepsilon^{\prime}(2 + \Gamma\Delta t)}H_{y}^{\prime}|^{n + \frac{1}{2}} - \frac{4\varepsilon_{\infty} - 2\omega_{p}^{2}\Delta t^{2}}{\varepsilon^{\prime}(2 + \Gamma\Delta t)}H_{y}^{\prime}|^{n - \frac{1}{2}}} \\ \ & {+ \frac{\varepsilon_{\infty}(2 - \Gamma\Delta t)}{\varepsilon^{\prime}(2 + \Gamma\Delta t)}H_{y}^{\prime}|^{n - \frac{3}{2}}.} \end{array}$$(6.267)

For 1D FDTDs, the usual CPML can be applied without modification [[48](#ref01.xhtml_refbib_48)]. Page 165In the CPML domain, Eqs. (6.256) and (6.257) can be rewritten as follows, respectively,

$$\begin{array}{l} {\varepsilon_{0}\varepsilon_{\infty}\frac{\partial E_{x}}{\partial t} + \sigma E_{x} + J_{x} = - \frac{1}{\kappa_{z}}\frac{\partial H_{y}}{\partial z} - \zeta_{z} \ast \frac{\partial H_{y}}{\partial z},} \end{array}$$(6.268)

$$\begin{array}{l} {\mu_{0}\frac{\partial H_{y}^{\prime}}{\partial t} = - \frac{1}{\kappa_{z}}\frac{\partial E_{x}}{\partial z} - \zeta_{z} \ast \frac{\partial E_{x}}{\partial z}.} \end{array}$$(6.269)

The Courant condition must be taken care of when actually performing 1D FDTD in the *z*-direction. The phase velocity *v[z]* in the *z*-direction is

$$\begin{array}{l} {v_{z} = \frac{c}{\sqrt{\varepsilon_{1r}}\cos\theta}.} \end{array}$$(6.270)

Hence, the time step must satisfy the following condition:

$$\begin{array}{l} {\Delta t_{1D} < \frac{\Delta z}{v_{z}} = \frac{\sqrt{\varepsilon_{1r}}\cos\theta}{c}\Delta z.} \end{array}$$(6.271)

As the incident angle *θ* increases, *v[z]* becomes faster than the speed of light in vacuum. Therefore, *Δ**t*[1*D*] must be reduced accordingly. On the other hand, if the time step *Δ**t*[3*D*] in the 3D FDTD is set to the same value as *Δ**t*[1*D*] in the 1D FDTD, the computation time becomes longer. In the 3D FDTD, however, we can employ the usual Courant condition for the time step, *Δ**t*[3*D*]. A method to solve this problem has been proposed by Çapoğlu and Smith [[49](#ref01.xhtml_refbib_49)]. The time step of 1D FDTD satisfying *Δ**t*[1*D*] = *Δ**t*[3*D*]/*k*, (*k* = 3, 5, 7, ...). Then, the method uses the 1D FDTD results as the incident field for the 3D FDTD by thinning out the 1D FDTD results.

In the 1D FDTD calculation, corrections at the TF/SF boundary must be made for *E[x]* and *H*[*y*]^′, as can be seen from Eqs. (6.256) and (6.257). If the incident field is TE[y] polarization, the fields that require compensation at the TF/SF boundary perpendicular to the *x*-axis are *H[y]* on line A and *E[z]* on line B in [Figure 6.13](#chapter6.xhtml_fig6_13). On the TF/SF boundary perpendicular to the *z*-axis, *H[y]* on line D and *E[x]* on line E are required for the compensation. On the TF/SF boundary perpendicular to the *y*-axis, compensation are required for *E[x]* and *E[z]*. The calculation procedure is as follows. First, perform 1D FDTD on line A to obtain *H[y]*. Next, *E[z]* on line B is obtained, which cannot be obtained directly. Therefore, first, *H[y]* on line C is obtained by applying a time delay to *H[y]* on line A. Next, from *H[y]* on lines A and C, *E[z]* on line B is obtained. The *H[y]* on line F and *E[x]* on line G are obtained by applying a time delay to *H[y]* and *E[x]* on line A, respectively.

The time delay *τ* in the field at positions with the same *z*-position and distance in the *x*-direction *I**Δ**x* can be calculated as follows. The phase velocity in the *x*-direction is given by

$$\begin{array}{l} {v_{x} = \frac{c}{k_{x}} = \frac{c}{\sqrt{\varepsilon_{1r}}\sin\theta}.} \end{array}$$(6.272)

![A grid diagram shows T F slash S F boundary in x z plane. Arrows mark field components E x, E z, and H y. Vertical and horizontal lines form a mesh. Points A to E mark vertical divisions. Points F and G mark horizontal divisions. Field arrows are located at grid intersections and between grid lines. The z axis is vertical, and the x axis is horizontal.](images/fig6_13.jpg)

Figure 6.13 TF/SF boundary. [⏎](#chapter6.xhtml_b6fig6_13)

Page 166Thus, the time delay is

$$\begin{array}{l} {\tau = \frac{I\Delta x}{v_{x}} = \frac{\sqrt{\varepsilon_{1r}}\sin\theta}{c}I\Delta x.} \end{array}$$(6.273)

When the delay time is represented by *τ* = (*l* + *w*)*Δ**t* (*l* is an integer, 0 ≤ *w* < 1), for example, take *E[x]* can be obtained by interpolation as

$$\begin{array}{l} {E_{x}^{i}|_{i + I + \frac{1}{2},j,k}^{n} = (1 - w)E_{x}^{i}|_{i + \frac{1}{2},j,k}^{n - l} + wE_{x}^{i}|_{i + \frac{1}{2},j,k}^{n - l + 1}.} \end{array}$$(6.274)

### 6.5.6 Source waveform

When determining the temporal waveform of a wave source, several things need to be taken into account. One is the presence or absence of a DC component, which does not propagate, so it stays in place forever. Another is the inclusion of high-frequency components when the source is excited by continuous waves (CW) with a single frequency. If a sinusoidal wave whose amplitude varies stepwise at time *t* = 0 is used, a high-frequency component with a large amplitude is generated. To avoid this, it is necessary to use a sine wave whose amplitude varies slowly. One example of this is the waveform given by the following equation:

$$\begin{array}{l} {j(t) = \left\{ \begin{matrix} 0 & {(t < 0)} \\ {\frac{1}{2}\left( 1 - \cos{a\omega t} \right)\sin\omega t} & {(0 \leq t < \pi/a\omega)} \\ {\sin\omega t} & {(\pi/a\omega \leq t)} \end{matrix} \right..} \end{array}$$(6.275)

Page 167[Figure 6.14(a)](#chapter6.xhtml_fig6_14) is the waveform when *a* = 1/4. The dashed line is the electric charge *Q*(*t*) calculated with

$$\begin{array}{l} {Q(t) = \int_{0}^{t}j(t^{\prime})dt^{\prime}.} \end{array}$$(6.276)

![Two line plots labeled a and b show waveforms from minus 1 to 6 on the x axis and minus 1.0 to 1.0 on the y axis. Each plot has a rising envelope curve and an oscillating wave with decreasing amplitude near x equals 0 and stronger oscillation near x equals 6.](images/fig6_14.jpg)

Figure 6.14 Wave source waveform given by (a) Eq. (6.275) and (b) Eq. (6.277). Solid curves represent *j*(*t*) and dashed curves represent *Q*(*t*). [⏎](#chapter6.xhtml_b6fig6_14)

As can be seen from this figure, the average value of the steady-state charge is not zero, but shifts to the negative side, indicating that a steady-state charge (DC component) is generated. The solution to this is to use a cosine wave instead of a sine wave as the carrier wave. Namely,

$$\begin{array}{l} {j(t) = \left\{ \begin{matrix} 0 & {(t < 0)} \\ {\frac{1}{2}\left( 1 - \cos{a\omega t} \right)\cos\omega t} & {(0 \leq t < \pi/a\omega)} \\ {\cos\omega t} & {(\pi/a\omega \leq t)} \end{matrix} \right..} \end{array}$$(6.277)

[Figure 6.14(b)](#chapter6.xhtml_fig6_14) shows its waveform. It can be seen that the average (DC component) of the integral is zero. This is always true when *a* = 1/*m* (*m* is an integer).

### 6.5.7 Frequency analysis

One approach is to use a continuous wave with a single frequency as the incident light and calculate the steady state of the system, which is performed sequentially at different frequencies. This method is not appropriate because it takes time to obtain a steady-state solution with the FDTD method, unlike frequency-domain methods such as RCWA, where a steady-state solution is directly obtained from the beginning. However, since the FDTD method provides a time-domain solution, the frequency response can be obtained by using short-pulse light as input. The frequency component of the short pulse Page 168is in a Fourier transform relationship with the time waveform of the short pulse. Therefore, the frequency response of the system can be obtained by Fourier transforming the time waveform of the output and dividing it by that of the input. This method has the advantage that frequency analysis can be performed with a single calculation of the time evolution. When performing the Fourier transform, it is necessary to store the values of the time series of the electric and magnetic fields at the desired observation location. However, it is sufficient to store the values after appropriate thinning. By thinning out the values, the memory required for storage can be significantly reduced.

Sinusoidally modulated Gaussian waveforms are often used as pulses to determine the frequency response. The sinusoidally modulated Gaussian pulse is given by

$$\begin{array}{l} {E(t) = \exp\left\lbrack - \left( \frac{t}{\tau} \right)^{2} \right\rbrack\sin\omega_{0}t.} \end{array}$$(6.278)

The frequency spectrum *Ê*(*ω*) of this waveform is obtained by Fourier transform as

$$\begin{array}{ll} {\hat{E}(\omega)} & {= \int_{- \infty}^{\infty}E(t)\exp( - i\omega t)dt} \\ \ & {= \frac{\sqrt{\pi}\tau}{2i}\left\{ \exp\left\lbrack - \left( \frac{\tau}{2} \right)^{2}(\omega + \omega_{0})^{2} \right\rbrack - \exp\left\lbrack - \left( \frac{\tau}{2} \right)^{2}(\omega - \omega_{0})^{2} \right\rbrack \right\}.} \end{array}$$(6.279)

As an example of an incident field propagating in vacuum, consider a TE[y] wave incident at an angle of incidence *θ* as shown in [Figure 6.15](#chapter6.xhtml_fig6_15). For Page 169the sinusoidally modulated Gaussian pulse described above, the electric and magnetic fields are given by

$$\begin{array}{ll} {E_{x} =} & {\exp\left\lbrack - \left( \frac{t - t_{0} - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta}{\tau} \right)^{2} \right\rbrack} \\ \ & {\times \sin\left\lbrack \omega_{0}\left( t - t_{0} - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta \right) \right\rbrack\cos\theta,} \end{array}$$(6.280)

$$\begin{array}{ll} {E_{z} =} & {- \exp\left\lbrack - \left( \frac{t - t_{0} - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta}{\tau} \right)^{2} \right\rbrack} \\ \ & {\times \sin\left\lbrack \omega_{0}\left( t - t_{0} - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta \right) \right\rbrack\sin\theta,} \end{array}$$(6.281)

$$\begin{array}{ll} {H_{y} =} & {\frac{1}{z_{0}}\exp\left\lbrack - \left( \frac{t - t_{0} - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta}{\tau} \right)^{2} \right\rbrack} \\ \ & {\times \sin\left\lbrack \omega_{0}\left( t - t_{0} - \frac{x}{c}\sin\theta - \frac{z}{c}\cos\theta \right) \right\rbrack.} \end{array}$$(6.282)

![A three-axis plot shows T M polarization. The x axis has electric field E. The y axis has magnetic field H. The z axis is vertical. Wave vector k makes angle theta from the z axis. Parallel wavefront lines are drawn across the space.](images/fig6_15.jpg)

Figure 6.15 TM polarized plane wave. [⏎](#chapter6.xhtml_b6fig6_15)

The problem here is how much *t*[0] should be taken. If *t*[0] is small, a residual charge will be generated. In our experience, it is sufficient to set *t*[0] ≥ 5*τ*, but of course, it depends on the required accuracy.

### 6.5.8 Oblique incidence under periodic boundaries

When calculating the optical response of spatially periodic objects, there is no problem at all when the incidence is perpendicular to the direction of the period. However, for oblique incidence, difficulties arise in setting the periodic boundary conditions.

Various methods have been proposed to introduce obliquly incident light for periodic boundaries. Their features are shown in [Figure 6.16](#chapter6.xhtml_fig6_16). The Sin-Cosine method [[51](#ref01.xhtml_refbib_51)] allows only one point in *k*[*x*] − *ω* space to be computed simultaneously where *k[x]* is the in-plane wave vector. The most sophisticated is the split-field method developed by Roden et al. [[52](#ref01.xhtml_refbib_52)]. This method provides a broadband frequency response for a single angle of incidence. In contrast, a simpler method, named Spectral FDTD, was proposed by Aminian and Rahmat-Samii [[53](#ref01.xhtml_refbib_53)]. This method allows a one-time computation of the frequency response on the line of *k*[*x*] = *c**o**n**s**t*. in *k*[*x*] − *ω* space. The problem with this method arises from the fact that the incident pulse plane wave contains evanescent waves. Since evanescent waves propagate parallel to the period and PML has no effect on them, the evanescent waves diverge where some resonances exist. A solution to this problem has been proposed by Yang et al. [[50](#ref01.xhtml_refbib_50)]. Schurig [[54](#ref01.xhtml_refbib_54)] used the fact that the periodic boundary condition is directly applicable when an integer multiple of the unit cell is equal to an integer multiple of the wavelength in that direction. Page 170However, this method is only applicable to the points on discrete curves in space spanned by the angle of incidence and frequency. Therefore, Schurig also describes an interpolation method between them.

![A triangular plot shows frequency versus in-plane wave number. The light line divides the upper propagating wave region and lower evanescent wave region. Labels include spectral F D T D, split-field method, normal incidence, and sin-cosine method. Dashed lines mark boundaries and method ranges.](images/fig6_16.jpg)

Figure 6.16 Combination of wavenumbers and frequencies that can be obtained at once by various methods in *k* − *ω* space [[50](#ref01.xhtml_refbib_50)]. [⏎](#chapter6.xhtml_b6fig6_16)

## 6.6 Transformation from near field to far field

It is not practical to calculate the far field directly by FDTD, when calculating the scattered field by scatterers. Therefore, a method to calculate the far field from the near field is required. A method that calculates virtual electric current and magnetic current sources on a closed surface surrounding the scatterer and then calculates the far field has been proposed (surface integral method) [[55](#ref01.xhtml_refbib_55)]. On the other hand, a volume integral method has also been proposed. This method calculates the energy dissipation from the electric field in the scatterers. Only the electric field in the scatterers is used. This method can also be applied when there is absorption in the medium.

Zhai et al. [[56](#ref01.xhtml_refbib_56)] compare the superiority of the surface and volume integration methods in terms of the computer resources required. They show that the surface integration method is advantageous when the refractive index of the scatterers is high or when the size parameter ( = *π**n**d*/*λ*; *n* and *d* are the refractive index and the size of the scatterer, respectively, and *λ* is the wavelength in vacuum) is large. The reason for this is that the higher the refractive index, Page 171the shorter the wavelength inside the particle, and the larger the size parameter, the steeper the change in the field inside the particle, which requires a finer grid. Here, we introduce the surface integration method proposed by Luebbers et al. [[57](#ref01.xhtml_refbib_57)].

If electric and magnetic current sources are confined in closed space *V*, the far field can be calculated from their distributions **J**(**r**) and **M**(**r**). This is illustrated as

$$\begin{array}{l} {\mathbf{E}(\mathbf{r}) = i\omega\mu_{0}\mu\mathbf{A}(\mathbf{r}) - \frac{1}{i\omega\varepsilon_{0}\varepsilon}\mathbf{\nabla}\mathbf{\nabla} \cdot \mathbf{A}(\mathbf{r}) - \mathbf{\nabla} \times \mathbf{F}(\mathbf{r}),} \end{array}$$(6.283)

$$\begin{array}{l} {\mathbf{H}(\mathbf{r}) = i\omega\varepsilon_{0}\varepsilon\mathbf{F}(\mathbf{r}) - \frac{1}{i\omega\mu_{0}\mu}\mathbf{\nabla}\mathbf{\nabla} \cdot \mathbf{F}(\mathbf{r}) + \mathbf{\nabla} \times \mathbf{A}(\mathbf{r}),} \end{array}$$(6.284)

where **r** is the position vector, **A** is the magnetic vector potential, and **F** is the electric vector potential, each given by

$$\begin{array}{l} {\mathbf{A}(\mathbf{r}) = \int_{V}\mathbf{J}(\mathbf{r}^{\prime})\frac{e^{ikR}}{4\pi R}d^{3}\mathbf{r}^{\prime},} \end{array}$$(6.285)

$$\begin{array}{l} {\mathbf{F}(\mathbf{r}) = \int_{V}\mathbf{M}(\mathbf{r}^{\prime})\frac{e^{ikR}}{4\pi R}d^{3}\mathbf{r}^{\prime},} \end{array}$$(6.286)

where *R* = |**r** − **r**^′|. Using these equations, the far field can be calculated, but it is necessary to perform calculations for all electric and magnetic current sources in the closed space, which requires much computation time. Therefore, we consider replacing the volume integral with a surface integral.

Consider an arbitrary closed surface *S* surrounding electric and magnetic current sources. Then, consider a virtual electric current source **J**[*s*] and a virtual magnetic current source **M**[*s*] on this surface. These electric and magnetic current sources can be calculated from the electric field **E**(**r**[*s*]) and magnetic field **H**(**r**[*s*]) on the closed surface and are expressed as follows:

$$\begin{array}{l} {\mathbf{J}_{s}(\mathbf{r}_{s}) = \hat{\mathbf{n}} \times \mathbf{H}(\mathbf{r}_{s}),} \end{array}$$(6.287)

$$\begin{array}{l} {\mathbf{M}_{s}(\mathbf{r}_{s}) = \mathbf{E}(\mathbf{r}_{s}) \times {\hat{\mathbf{n}},}} \end{array}$$(6.288)

where $\hat{\mathbf{n}}$ is the unit normal vector toward the outside of the closed surface. Using Green's theorem, the radiation to the outside of the closed surface can be expressed in terms of radiation by surface electric and magnetic currents on the closed surface. As a result, the Eqs. (6.285) and (6.286) are given as

$$\begin{array}{l} {\mathbf{A}(\mathbf{r}) = \int_{S}\mathbf{J}_{s}(\mathbf{r}^{\prime})\frac{e^{ikR}}{4\pi R}d^{2}\mathbf{r}^{\prime},} \end{array}$$(6.289)

$$\begin{array}{l} {\mathbf{F}(\mathbf{r}) = \int_{S}\mathbf{M}_{s}(\mathbf{r}^{\prime})\frac{e^{ikR}}{4\pi R}d^{2}\mathbf{r}^{\prime}.} \end{array}$$(6.290)

Page 172Next, we describe the specific calculation method. First, we approximate *e*^(−*j**k**R*)/4*π**R* at the far end:

$$\begin{array}{l} {R = \lbrack r^{2} + r^{\prime 2} - 2rr^{\prime}(\hat{\mathbf{r}} \cdot {\hat{\mathbf{r}}}^{\prime})\rbrack^{1/2},} \end{array}$$(6.291)

where *r* = |**r**|, *r*^′ = |**r**^′|, $\hat{\mathbf{r}} = \mathbf{r}/r$, and ${\hat{\mathbf{r}}}^{\prime} = \mathbf{r}^{\prime}/r^{\prime}$. Since *r* ≫ *r*^′, it can be approximated as *R* ≃ *r*, but this approximation is not sufficient when considering the phase. Therefore,

$$\begin{array}{l} {R \simeq r - r^{\prime}(\hat{\mathbf{r}} \cdot {\hat{\mathbf{r}}}^{\prime})} \end{array}$$(6.292)

should be used. In the far distance if these approximations are used, we obtain

$$\begin{array}{l} {\frac{e^{ikR}}{4\pi R} \simeq \frac{e^{ikr}e^{- ikr^{\prime}(\hat{\mathbf{r}} \cdot {\hat{\mathbf{r}}}^{\prime})}}{4\pi r}.} \end{array}$$(6.293)

Using Eqs. (6.283), (6.284), (6.289), (6.290), and (6.293), the far field is approximated as

$$\begin{array}{l} {E_{r} \simeq 0,} \end{array}$$(6.294)

$$\begin{array}{l} {E_{\theta} \simeq ik\frac{e^{ikr}}{4\pi r}(L_{\phi} + ZN_{\theta}),} \end{array}$$(6.295)

$$\begin{array}{l} {E_{\phi} \simeq - ik\frac{e^{ikr}}{4\pi r}(L_{\theta} - ZN_{\phi}),} \end{array}$$(6.296)

$$\begin{array}{l} {H_{r} \simeq 0,} \end{array}$$(6.297)

$$\begin{array}{l} {H_{\theta} \simeq - ik\frac{e^{ikr}}{4\pi r}\left( N_{\phi} - \frac{1}{Z}L_{\theta} \right) = - \frac{1}{Z}E_{\phi},} \end{array}$$(6.298)

$$\begin{array}{l} {H_{\phi} \simeq ik\frac{e^{ikr}}{4\pi r}\left( N_{\theta} + \frac{1}{Z}L_{\phi} \right) = \frac{1}{Z}E_{\theta},} \end{array}$$(6.299)

where *Z* is the wave impedance and *N[θ]*, *N[ϕ]*, *L[θ]*, and *L[ϕ]* are the components of the following vectors:

$$\begin{array}{l} {\mathbf{N}(\theta,\phi) = \int_{S}\mathbf{J}_{s}e^{- i\mathbf{k} \cdot \mathbf{r}^{\prime}}d^{2}\mathbf{r}^{\prime},} \end{array}$$(6.300)

$$\begin{array}{l} {\mathbf{L}(\theta,\phi) = \int_{S}\mathbf{M}_{s}e^{- i\mathbf{k} \cdot \mathbf{r}^{\prime}}d^{2}\mathbf{r}^{\prime},} \end{array}$$(6.301)

where (*θ*, *ϕ*) is the direction of **r**, i.e., the observation angle (*θ* is the polar angle and *ϕ* is the azimuthal angle), and the vector **k** is the wave vector toward this direction,

$$\begin{array}{l} {\mathbf{k} = k\hat{\mathbf{r}} = k(\sin\theta\cos\phi{\hat{\mathbf{e}}}_{x} + \sin\theta\sin\phi{\hat{\mathbf{e}}}_{y} + \cos\theta{\hat{\mathbf{e}}}_{z}),} \end{array}$$(6.302)

where $\hat{\mathbf{r}}$, ${\hat{\mathbf{e}}}_{x}$, ${\hat{\mathbf{e}}}_{y}$, and ${\hat{\mathbf{e}}}_{z}$ are unit vectors. Using Eqs. (6.294) and (6.299), the Poynting vector has only components in the *r* direction remaining,

$$\begin{array}{l} {S_{r} = E_{\theta}H_{\phi}^{\ast} - E_{\phi}H_{\theta}^{\ast} = \frac{k^{2}}{16\pi^{2}r^{2}Z}\left( |L_{\phi} + ZN_{\theta}|^{2} + |L_{\theta} - ZN_{\phi}|^{2} \right).} \end{array}$$(6.303)

Page 173Next, we will discuss how to obtain the surface electric and magnetic currents. It is most usual to take a closed surface *S* to be a rectangular solid consisting of a set of E-cells. Let (*i*[*s*1]*Δ**x*, *j*[*s*1]*Δ**y*, *k*[*s*1]*Δ**z*) and (*i*[*s*2]*Δ**x*, *j*[*s*2]*Δ**y*, *k*[*s*2]*Δ**z*) denote the diagonal coordinates of the rectangular solid, respectively. The relation between the magnetic current **M** and the electric field **E** is given by

$$\begin{array}{l} {\mathbf{M} = \mathbf{E} \times \mathbf{n}.} \end{array}$$(6.304)

As an example, consider the magnetic current on *x* = *i*[*s*1]*Δ**x* surface of a rectangular *S*,

$$\begin{array}{l} {{\hat{\mathbf{e}}}_{z}M_{z}|_{i_{s1},j + \frac{1}{2},k}^{n} = - {\hat{\mathbf{e}}}_{y}E_{y}|_{i_{s1},j + \frac{1}{2},k}^{n} \times {\hat{\mathbf{e}}}_{x} = {\hat{\mathbf{e}}}_{z}E_{y}|_{i_{s1},j + \frac{1}{2},k}^{n}.} \end{array}$$(6.305)

Similarly,

$$\begin{array}{l} {{\hat{\mathbf{e}}}_{y}M_{y}|_{i_{s1},j,k + \frac{1}{2}}^{n} = - {\hat{\mathbf{e}}}_{y}E_{z}|_{i_{s1},j,k + \frac{1}{2}}^{n}.} \end{array}$$(6.306)

Thus,

$$\begin{array}{l} {M_{z}|_{i_{s1},j + \frac{1}{2},k}^{n} = E_{y}|_{i_{s1},j + \frac{1}{2},k}^{n},} \end{array}$$(6.307)

$$\begin{array}{l} {M_{y}|_{i_{s1},j,k + \frac{1}{2}}^{n} = - E_{z}|_{i_{s1},j,k + \frac{1}{2}}^{n}.} \end{array}$$(6.308)

Similarly, on *x* = *i*[*s*2]*Δ**x* surface,

$$\begin{array}{l} {M_{z}|_{i_{s2},j + \frac{1}{2},k}^{n} = - E_{y}|_{i_{s2},j + \frac{1}{2},k}^{n},} \end{array}$$(6.309)

$$\begin{array}{l} {M_{y}|_{i_{s2},j,k + \frac{1}{2}}^{n} = E_{z}|_{i_{s2},j,k + \frac{1}{2}}^{n}.} \end{array}$$(6.310)

On *y* = *j*[*s*1]*Δ**y* surface,

$$\begin{array}{l} {M_{x}|_{i,j_{s1},k + \frac{1}{2}}^{n} = E_{z}|_{i,j_{s1},k + \frac{1}{2}}^{n},} \end{array}$$(6.311)

$$\begin{array}{l} {M_{z}|_{i + \frac{1}{2},j_{s1},k}^{n} = - E_{x}|_{i + \frac{1}{2},j_{s1},k}^{n}.} \end{array}$$(6.312)

On *y* = *j*[*s*2]*Δ**y* surface,

$$\begin{array}{l} {M_{x}|_{i,j_{s2},k + \frac{1}{2}}^{n} = - E_{z}|_{i,j_{s2},k + \frac{1}{2}}^{n},} \end{array}$$(6.313)

$$\begin{array}{l} {M_{z}|_{i + \frac{1}{2},j_{s2},k}^{n} = E_{x}|_{i + \frac{1}{2},j_{s2},k}^{n}.} \end{array}$$(6.314)

Similarly, on *z* = *k*[*s*1]*Δ**z* surface,

$$\begin{array}{l} {M_{y}|_{i + \frac{1}{2},j,k_{s1}}^{n} = E_{x}|_{i + \frac{1}{2},j,k_{s1}}^{n},} \end{array}$$(6.315)

$$\begin{array}{l} {M_{x}|_{i,j + \frac{1}{2},k_{s1}}^{n} = - E_{y}|_{i,j + \frac{1}{2},k_{s1}}^{n}.} \end{array}$$(6.316)

On the *z* = *k*[*s*2]*Δ**z* surface,

$$\begin{array}{l} {M_{y}|_{i + \frac{1}{2},j,k_{s2}}^{n} = - E_{x}|_{i + \frac{1}{2},j,k_{s2}}^{n},} \end{array}$$(6.317)

$$\begin{array}{l} {M_{x}|_{i,j + \frac{1}{2}j,k_{s2}}^{n} = E_{y}|_{i,j + \frac{1}{2},k_{s2}}^{n}.} \end{array}$$(6.318)

Page 174For example, *L*[*x*](*θ*, *ϕ*) at *z* = *k*[*s*2]*Δ**z* surface can be expressed by using Eq. (6.318) as follows:

$$\begin{array}{cl} {L_{x}(\theta,\phi)|_{k_{s2}}^{n} \simeq} & {\sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}M_{x}|_{i,j + \frac{1}{2},k_{s2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j + \frac{1}{2},k_{s2}}^{\prime})\Delta x\Delta y} \\ = & {\sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}E_{y}|_{i,j + \frac{1}{2},k_{s2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j + \frac{1}{2},k_{s2}}^{\prime})\Delta x\Delta y,} \end{array}$$(6.319)

where

$$\begin{array}{l} {\nu_{i_{s1},i_{s2}}^{i} = \left\{ \begin{matrix} \frac{1}{2} & {{if}\; i = i_{s1}\;{or}\; i = i_{s2}} \\ 1 & {else} \end{matrix} \right..} \end{array}$$(6.320)

Considering the contributions from all surfaces of rectangular *S*, we obtain

$$\begin{array}{ll} {L_{x}(\theta,\phi)|^{n} \simeq} & {- \sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}E_{y}|_{i,j + \frac{1}{2},k_{s1}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j + \frac{1}{2},k_{s1}}^{\prime})\Delta x\Delta y} \\ \ & {+ \sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}E_{y}|_{i,j + \frac{1}{2},k_{s2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j + \frac{1}{2},k_{s2}}^{\prime})\Delta x\Delta y} \\ \ & {+ \sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}E_{z}|_{i,j_{s1},k + \frac{1}{2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j_{s1},k + \frac{1}{2}}^{\prime})\Delta z\Delta x} \\ \ & {- \sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}E_{z}|_{i,j_{s2},k + \frac{1}{2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j_{s2},k + \frac{1}{2}}^{\prime})\Delta z\Delta x.} \end{array}$$(6.321)

There is no contribution from the surface perpendicular to *x*-axis. Similarly, we obtain

$$\begin{array}{ll} {L_{y}(\theta,\phi)|^{n} \simeq} & {- \sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}E_{z}|_{i_{s1},j,k + \frac{1}{2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s1},j,k + \frac{1}{2}}^{\prime})\Delta y\Delta z} \\ \ & {+ \sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}E_{z}|_{i_{s2},j,k + \frac{1}{2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s2},j,k + \frac{1}{2}}^{\prime})\Delta y\Delta z} \\ \ & {+ \sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}E_{x}|_{i + \frac{1}{2},j,k_{s1}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j,k_{s1}}^{\prime})\Delta x\Delta y} \\ \ & {- \sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}E_{x}|_{i + \frac{1}{2},j,k_{s2}}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j,k_{s2}}^{\prime})\Delta x\Delta y,} \end{array}$$(6.322)

$$\begin{array}{ll} {L_{z}(\theta,\phi)|^{n} \simeq} & {- \sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}E_{x}|_{i + \frac{1}{2},j_{s1},k}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j_{s1},k}^{\prime})\Delta z\Delta x} \\ \ & {+ \sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}E_{x}|_{i + \frac{1}{2},j_{s2},k}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j_{s2},k}^{\prime})\Delta z\Delta x} \\ \ & {+ \sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}E_{y}|_{i_{s1},j + \frac{1}{2},k}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s1},j + \frac{1}{2},k}^{\prime})\Delta y\Delta z} \\ \ & {- \sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}E_{y}|_{i_{s2},j + \frac{1}{2},k}^{n}\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s2},j + \frac{1}{2},k}^{\prime})\Delta y\Delta z.} \end{array}$$(6.323)

Page 175The tangential components of the magnetic field are necessary to obtain the surface electric currents, but since these are defined 1/2 cell away from the closed surface composed with E-cells, a little ingenuity is required. Simply take the average of two values that are only ±1/2 cells apart across the closed surface. Since the defined time of the magnetic field also deviates from that of the electric field by *Δ**t*/2, it is necessary to take the average of the time as well. That is, on the surface *z* = *k*[*s*2]*Δ**z*,

$$\begin{array}{ll} {J_{y}|_{i,j + \frac{1}{2},k_{s2}}^{n} =} & {\frac{1}{4}\left( H_{x}|_{i,j + \frac{1}{2},k_{s2} - \frac{1}{2}}^{n + \frac{1}{2}} + H_{x}|_{i,j + \frac{1}{2},k_{s2} + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{x}|_{i,j + \frac{1}{2},k_{s2} - \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}|_{i,j + \frac{1}{2},k_{s2} + \frac{1}{2}}^{n - \frac{1}{2}} \right),} \end{array}$$(6.324)

$$\begin{array}{ll} {J_{x}|_{i + \frac{1}{2},j,k_{s2}}^{n} =} & {- \frac{1}{4}\left( H_{y}|_{i + \frac{1}{2},j,k_{s2} - \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{s2} + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{y}|_{i + \frac{1}{2},j,k_{s2} - \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{s2} + \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.325)

Similarly on *x* = *i*[*s*2]*Δ**x* surface,

$$\begin{array}{ll} {J_{z}|_{i_{s2},j,k + \frac{1}{2}}^{n} =} & {\frac{1}{4}\left( H_{y}|_{i_{s2} - \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i_{s2} + \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{y}|_{i_{s2} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i_{s2} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right),} \end{array}$$(6.326)

$$\begin{array}{ll} {J_{y}|_{i_{s2},j + \frac{1}{2},k}^{n} =} & {- \frac{1}{4}\left( H_{z}|_{i_{s2} - \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} + H_{z}|_{i_{s2} + \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{z}|_{i_{s2} - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}|_{i_{s2} + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right).} \end{array}$$(6.327)

On *y* = *j*[*s*2]*Δ**y* surface,

$$\begin{array}{ll} {J_{x}|_{i + \frac{1}{2},j,k_{s2}}^{n} =} & {\frac{1}{4}\left( H_{z}|_{i + \frac{1}{2},j_{s2} - \frac{1}{2},k}^{n + \frac{1}{2}} + H_{z}|_{i + \frac{1}{2},j_{s2} + \frac{1}{2},k}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{z}|_{i + \frac{1}{2},j_{s2} - \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}|_{i + \frac{1}{2},j_{s2} + \frac{1}{2},k}^{n - \frac{1}{2}} \right),} \end{array}$$(6.328)

$$\begin{array}{ll} {J_{z}|_{i,j_{s2},k + \frac{1}{2}}^{n} =} & {- \frac{1}{4}\left( H_{x}|_{i,j_{s2} - \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} + H_{x}|_{i,j_{s2} + \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{x}|_{i,j_{s2} - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}|_{i,j_{s2} + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right).} \end{array}$$(6.329)

Page 176It is known that employing the geometric mean instead of the arithmetic mean improves the accuracy [[58](#ref01.xhtml_refbib_58)].

The contribution of *N*[*x*](*θ*, *ϕ*) from the *z* = *k*[*s*2]*Δ**z* surface can be expressed by using Eq. (6.325) as

$$\begin{array}{ll} \ & {N_{x}(\theta,\phi)|_{k_{s2}}^{n}} \\ \simeq & {\sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}J_{x}|_{i + \frac{1}{2},j,k_{s2}}^{n}\exp(j\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j,k_{s2}}^{\prime})\Delta x\Delta y} \\ = & {\frac{1}{4}\sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}\left( H_{y}|_{i + \frac{1}{2},j,k_{s2} - \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{s2} + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{y}|_{i + \frac{1}{2},j,k_{s2} - \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{s2} + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp(jk \cdot \mathbf{r}_{i + \frac{1}{2},j,k_{s2}}^{\prime})\Delta x\Delta y.} \end{array}$$(6.330)

Considering the contributions from all surfaces, we obtain

$$\begin{array}{ll} \ & {N_{x}(\theta,\phi)|^{n} \simeq} \\ \ & {+ \frac{1}{4}\sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}\left( H_{y}|_{i + \frac{1}{2},j,k_{s1} - \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{1} + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{y}|_{i + \frac{1}{2},j,k_{s1} - \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{1} + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - ik \cdot \mathbf{r}_{i + \frac{1}{2},j,k_{s1}}^{\prime})\Delta x\Delta y} \\ \ & {- \frac{1}{4}\sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}\left( H_{y}|_{i + \frac{1}{2},j,k_{s2} - \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{s2} + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{y}|_{i + \frac{1}{2},j,k_{s2} - \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k_{s2} + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j,k_{s2}}^{\prime})\Delta x\Delta y} \\ \ & {- \frac{1}{4}\sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}\left( H_{z}|_{i + \frac{1}{2},j_{s1} - \frac{1}{2},k}^{n + \frac{1}{2}} + H_{z}|_{i + \frac{1}{2},j_{s1} + \frac{1}{2},k}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{z}|_{i + \frac{1}{2},j_{s1} - \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}|_{i + \frac{1}{2},j_{s1} + \frac{1}{2},k}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j_{s1},k}^{\prime})\Delta z\Delta x} \\ \ & {+ \frac{1}{4}\sum\limits_{i = i_{s1}}^{i_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}\left( H_{z}|_{i + \frac{1}{2},j_{s2} - \frac{1}{2},k}^{n + \frac{1}{2}} + H_{z}|_{i + \frac{1}{2},j_{s2} + \frac{1}{2},k}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{z}|_{i + \frac{1}{2},j_{s2} - \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}|_{i + \frac{1}{2},j_{s2} + \frac{1}{2},k}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i + \frac{1}{2},j_{s2},k}^{\prime})\Delta z\Delta x,} \end{array}$$(6.331)

Page 177

$$\begin{array}{ll} \ & {N_{y}(\theta,\phi)|^{n} \simeq} \\ \ & {+ \frac{1}{4}\sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}\left( H_{z}|_{i_{s1} - \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} + H_{z}|_{i_{s1} + \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{z}|_{i_{s1} - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}|_{i_{s1} + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s1},j + \frac{1}{2},k}^{\prime})\Delta y\Delta z} \\ \ & {- \frac{1}{4}\sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{k = k_{s1}}^{k_{s2}}\nu_{k_{s1},k_{s2}}^{k}\left( H_{z}|_{i_{s2} - \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} + H_{z}|_{i_{s2} + \frac{1}{2},j + \frac{1}{2},k}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{z}|_{i_{s2} - \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} + H_{z}|_{i_{s2} + \frac{1}{2},j + \frac{1}{2},k}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s2},j + \frac{1}{2},k}^{\prime})\Delta y\Delta z} \\ \ & {- \frac{1}{4}\sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}\left( H_{x}|_{i,j + \frac{1}{2},k_{s1} - \frac{1}{2}}^{n + \frac{1}{2}} + H_{x}|_{i,j + \frac{1}{2},k_{s1} + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{x}|_{i,j + \frac{1}{2},k_{s1} - \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}|_{i,j + \frac{1}{2},k_{s1} + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j + \frac{1}{2},k_{s1}}^{\prime})\Delta x\Delta y} \\ \ & {+ \frac{1}{4}\sum\limits_{j = j_{s1}}^{j_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}\left( H_{x}|_{i,j + \frac{1}{2},k_{s2} - \frac{1}{2}}^{n + \frac{1}{2}} + H_{x}|_{i,j + \frac{1}{2},k_{s2} + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{x}|_{i,j + \frac{1}{2},k_{s2} - \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}|_{i,j + \frac{1}{2},k_{s2} + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j + \frac{1}{2},k_{s2}}^{\prime})\Delta x\Delta y,} \end{array}$$(6.332)

$$\begin{array}{ll} \ & {N_{z}(\theta,\phi)|^{n} \simeq} \\ \ & {+ \frac{1}{4}\sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}\left( H_{x}|_{i,j_{s1} - \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} + H_{x}|_{i,j_{s1} + \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{x}|_{i,j_{s1} - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}|_{i,j_{s1} + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j_{s1},k + \frac{1}{2}}^{\prime})\Delta z\Delta x} \\ \ & {- \frac{1}{4}\sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{i = i_{s1}}^{i_{s2}}\nu_{i_{s1},i_{s2}}^{i}\left( H_{x}|_{i,j_{s2} - \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} + H_{x}|_{i,j_{s2} + \frac{1}{2},k + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{x}|_{i,j_{s2} - \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{x}|_{i,j_{s2} + \frac{1}{2},k + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i,j_{s2},k + \frac{1}{2}}^{\prime})\Delta z\Delta x} \\ \ & {- \frac{1}{4}\sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}\left( H_{y}|_{i_{s1} - \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i_{s1} + \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{y}|_{i_{s1} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i_{s1} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s1},j,k + \frac{1}{2}}^{\prime})\Delta y\Delta z} \\ \ & {+ \frac{1}{4}\sum\limits_{k = k_{s1}}^{k_{s2} - 1}\sum\limits_{j = j_{s1}}^{j_{s2}}\nu_{j_{s1},j_{s2}}^{j}\left( H_{y}|_{i_{s2} - \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i_{s2} + \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} \right.} \\ \ & {\left. + H_{y}|_{i_{s2} - \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i_{s2} + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right)\exp( - i\mathbf{k} \cdot \mathbf{r}_{i_{s2},j,k + \frac{1}{2}}^{\prime})\Delta y\Delta z.} \end{array}$$(6.333)

If **L**(*θ*, *ϕ*) and **N**(*θ*, *ϕ*) obtained above are expressed in the polar coordinate Page 178system, we obtain

$$\begin{array}{l} {L_{\theta}(\theta,\phi) = L_{x}\cos\theta\cos\phi + L_{y}\cos\theta\sin\phi - L_{z}\sin\theta} \end{array}$$(6.334)

$$\begin{array}{l} {L_{\phi}(\theta,\phi) = - L_{x}\sin\phi + L_{y}\cos\phi,} \end{array}$$(6.335)

$$\begin{array}{l} {N_{\theta}(\theta,\phi) = N_{x}\cos\theta\cos\phi + N_{y}\cos\theta\sin\phi - N_{z}\sin\theta} \end{array}$$(6.336)

$$\begin{array}{l} {N_{\phi}(\theta,\phi) = - N_{x}\sin\phi + N_{y}\cos\phi.} \end{array}$$(6.337)

Substituting Eqs. (6.334)–(6.337) into Eqs. (6.294)–(6.299), the electromagnetic field in the far field is obtained.

## 6.7 Postprocess

### 6.7.1 Scattering, absorption, extinction cross-section

The scattering cross-section of a scatterer can be calculated from the sum of the power of the scattered waves leaving the closed surface that completely surrounds the scatterer. Letting **E**[*s**c**a*] and **H**[*s**c**a*] be the scattered electric and magnetic fields, respectively, the Poynting vector of the scatterer **S**[*s**c**a*] is given by

$$\begin{array}{l} {\mathbf{S}_{sca} = \frac{1}{2}{Re}\left( {\widetilde{\mathbf{E}}}_{sca} \times {\widetilde{\mathbf{H}}}_{sca}^{\ast} \right),} \end{array}$$(6.338)

where ^* denotes complex conjugation. The electric and magnetic fields used in this equation are those in the frequency domain. In the FDTD method, the electric and magnetic fields are usually expressed in real numbers. The values in the frequency domain are obtained by Fourier transforming the response to a short pulse wave source as described previously. Therefore, the electromagnetic field in the frequency domain is generally a complex number with a phase term.

The total scattered power *W*[sca] is given as

$$\begin{array}{l} {W_{sca} = \int_{S}\mathbf{S}_{sca} \cdot \hat{\mathbf{n}}dS.} \end{array}$$(6.339)

In the FDTD method, it is common to take this closed surface as a rectangular solid. Furthermore, by using the TF/SF method and setting all the faces of this rectangular solid to be in the scattering field region, the power of only the scattered waves can be easily calculated.

Assuming that the rectangular solid is made up of a collection of E-cells, the energy flow through one face of the E-cell is calculated. The Poynting vector at this face is represented by the value at the centre of the E-cell face. As an example, consider a face of an E-cell perpendicular to the *z*-axis. To calculate the Poynting vector at the centre of this face, we need the values of *E[x]* and *H[y]* Page 179and *E[y]* and *H[x]* in the frequency domain. However, since only *H[z]* is defined at this location, a little ingenuity is required for other fields. Furthermore, the definition times of *E* and *H* differ by *Δ**t*/2, which must also be taken into account. When obtaining the spectrum, it is necessary to store the time series data of the electric and magnetic fields, and it is convenient to correct these positions and times at every time evolution sequence. Here, the time is to be aligned with the time at which *E* is defined. That is, at the centre of the face perpendicular to the *z*-axis of the *E*-cell:

$$\begin{array}{l} {E_{x}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n} = \frac{1}{2}\left( E_{x}|_{i + \frac{1}{2},j,k}^{n} + E_{x}|_{i + \frac{1}{2},j + 1,k}^{n} \right),} \end{array}$$(6.340)

$$\begin{array}{ll} {H_{y}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n} =} & {\frac{1}{8}\left( H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j + 1,k - \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n - \frac{1}{2}} \right.} \\ \ & {+ H_{y}|_{i + \frac{1}{2},j + 1,k + \frac{1}{2}}^{n - \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j,k - \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j + 1,k - \frac{1}{2}}^{n + \frac{1}{2}}} \\ \ & {\left. + H_{y}|_{i + \frac{1}{2},j,k + \frac{1}{2}}^{n + \frac{1}{2}} + H_{y}|_{i + \frac{1}{2},j + 1,k + \frac{1}{2}}^{n + \frac{1}{2}} \right).} \end{array}$$(6.341)

The *E[y]* and *H[x]* can be calculated in the same way. The power *W[z]* flowing out of this face in the +*z*-direction is given as

$$\begin{array}{ll} {W_{z}|_{i + \frac{1}{2},j + \frac{1}{2},k}^{n} =} & {\Delta x\Delta y\left( {\widetilde{E}}_{x}|_{i + \frac{1}{2},j + \frac{1}{2},k}{\widetilde{H}}_{y}^{\ast}|_{i + \frac{1}{2},j + \frac{1}{2},k} \right.} \\ \ & {\left. - {\widetilde{E}}_{y}|_{i + \frac{1}{2},j + \frac{1}{2},k}{\widetilde{H}}_{x}^{\ast}|_{i + \frac{1}{2},j + \frac{1}{2},k} \right).} \end{array}$$(6.342)

Similar calculations are performed for the six faces of the rectangular solid and by summing them, the total power of the scattered light is obtained. The scattering cross-section is obtained by dividing this total scattered power by the incident light intensity (incident power per unit area).

Next, we will discuss how to obtain the absorption cross section and extinction cross section. The Poynting vector **S** in the medium surrounding the scatterer is given by the sum of the three terms as [[8](#ref01.xhtml_refbib_8)],

$$\begin{array}{l} {\mathbf{S} = \frac{1}{2}{Re}({\widetilde{\mathbf{E}}}_{tot} \times {\widetilde{\mathbf{H}}}_{tot}^{\ast}) = \mathbf{S}_{inc} + \mathbf{S}_{sca} + \mathbf{S}_{ext},} \end{array}$$(6.343)

where **S**[*i**n**c*] is the Poynting vector of the incident field, and **S**[*s**c**a*] and **S**[*e**x**t*] are the Poynting vectors outgoing and incoming to the scatterer, respectively. The **S**[*s**c**a*] and **S**[*e**x**t*] are expressed as follows, respectively

$$\begin{array}{l} {\mathbf{S}_{inc} = \frac{1}{2}{Re}({\widetilde{\mathbf{E}}}_{inc} \times {\widetilde{\mathbf{H}}}_{inc}^{\ast}),} \end{array}$$(6.344)

$$\begin{array}{l} {\mathbf{S}_{sca} = \frac{1}{2}{Re}({\widetilde{\mathbf{E}}}_{sca} \times {\widetilde{\mathbf{H}}}_{sca}^{\ast}).} \end{array}$$(6.345)

Page 180Since ${\widetilde{\mathbf{E}}}_{tot} = {\widetilde{\mathbf{E}}}_{inc} + {\widetilde{\mathbf{E}}}_{sca}$ in the medium, from Eq. (6.343), we obtain

$$\begin{array}{ll} \mathbf{S} & {= \frac{1}{2}{Re}\lbrack({\widetilde{\mathbf{E}}}_{inc} + {\widetilde{\mathbf{E}}}_{sca}) \times ({\widetilde{\mathbf{H}}}_{inc}^{\ast} + {\widetilde{H}}_{sca}^{\ast})\rbrack} \\ \ & {= \frac{1}{2}{Re}({\widetilde{\mathbf{E}}}_{inc} \times {\widetilde{\mathbf{H}}}_{inc}^{\ast} + {\widetilde{\mathbf{E}}}_{sca} \times {\widetilde{\mathbf{H}}}_{sca}^{\ast} + {\widetilde{\mathbf{E}}}_{inc} \times {\widetilde{\mathbf{H}}}_{sca}^{\ast} + {\widetilde{\mathbf{E}}}_{sca} \times {\widetilde{\mathbf{H}}}_{inc}^{\ast}).} \end{array}$$(6.346)

Substituting Eqs. (6.344) and (6.345) into Eq. (6.346), we obtain

$$\begin{array}{l} {\mathbf{S} = \mathbf{S}_{inc} + \mathbf{S}_{sca} + \frac{1}{2}{Re}({\widetilde{\mathbf{E}}}_{inc} \times {\widetilde{\mathbf{H}}}_{sca}^{\ast} + {\widetilde{\mathbf{E}}}_{sca} \times {\widetilde{\mathbf{H}}}_{inc}^{\ast}).} \end{array}$$(6.347)

Comparing this equation with Eq. (6.343),

$$\begin{array}{l} {\mathbf{S}_{ext} = \frac{1}{2}{Re}({\widetilde{\mathbf{E}}}_{inc} \times {\widetilde{\mathbf{H}}}_{sca}^{\ast} + {\widetilde{\mathbf{E}}}_{sca} \times {\widetilde{\mathbf{H}}}_{inc}^{\ast})} \end{array}$$(6.348)

is obtained. The extinction power *W*[ext] due to the scatterer is given by

$$\begin{array}{l} {W_{ext} = - \int_{S}\mathbf{S}_{ext} \cdot \hat{\mathbf{n}}dS.} \end{array}$$(6.349)

As above, taking a closed surface to the surface of a rectangular solid and using the incident and scattered fields at this surface. On the −*x*-side surface of the rectangular solid, we obtain

$$\begin{array}{ll} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- x} =} & {\frac{1}{2}\left( {\widetilde{E}}_{iy}^{\prime}{\widetilde{H}}_{sz}^{\prime} + {\widetilde{E}}_{iy}^{\prime\prime}{\widetilde{H}}_{sz}^{\prime\prime} - {\widetilde{E}}_{iz}^{\prime}{\widetilde{H}}_{sy}^{\prime} - {\widetilde{E}}_{iz}^{\prime\prime}{\widetilde{H}}_{sy}^{\prime\prime} \right.} \\ \ & {\left. + {\widetilde{E}}_{sy}^{\prime}{\widetilde{H}}_{iz}^{\prime} + {\widetilde{E}}_{sy}^{\prime\prime}{\widetilde{H}}_{iz}^{\prime\prime} - {\widetilde{E}}_{sz}^{\prime}{\widetilde{H}}_{iy}^{\prime} - {\widetilde{E}}_{sz}^{\prime\prime}{\widetilde{H}}_{iy}^{\prime\prime} \right),} \end{array}$$(6.350)

where ^′ denotes the real part and ^(′′) the imaginary part. On the −*y*-side surface,

$$\begin{array}{ll} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- y} =} & {\frac{1}{2}\left( - {\widetilde{E}}_{ix}^{\prime}{\widetilde{H}}_{sz}^{\prime} - {\widetilde{E}}_{ix}^{\prime\prime}{\widetilde{H}}_{sz}^{\prime\prime} + {\widetilde{E}}_{iz}^{\prime}{\widetilde{H}}_{sx}^{\prime} + {\widetilde{E}}_{iz}^{\prime\prime}{\widetilde{H}}_{sx}^{\prime\prime} \right.} \\ \ & {\left. - {\widetilde{E}}_{sx}^{\prime}{\widetilde{H}}_{iz}^{\prime} - {\widetilde{E}}_{sx}^{\prime\prime}{\widetilde{H}}_{iz}^{\prime\prime} + {\widetilde{E}}_{sz}^{\prime}{\widetilde{H}}_{ix}^{\prime} + {\widetilde{E}}_{sz}^{\prime\prime}{\widetilde{H}}_{ix}^{\prime\prime} \right).} \end{array}$$(6.351)

On the −*z*-side surface,

$$\begin{array}{ll} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- z} =} & {\frac{1}{2}\left( {\widetilde{E}}_{ix}^{\prime}{\widetilde{H}}_{sy}^{\prime} + {\widetilde{E}}_{ix}^{\prime\prime}{\widetilde{H}}_{sy}^{\prime\prime} - {\widetilde{E}}_{iy}^{\prime}{\widetilde{H}}_{sx}^{\prime} - {\widetilde{E}}_{iy}^{\prime\prime}{\widetilde{H}}_{sx}^{\prime\prime} \right.} \\ \ & {\left. + {\widetilde{E}}_{sx}^{\prime}{\widetilde{H}}_{iy}^{\prime} + {\widetilde{E}}_{sx}^{\prime\prime}{\widetilde{H}}_{iy}^{\prime\prime} - {\widetilde{E}}_{sy}^{\prime}{\widetilde{H}}_{ix}^{\prime} - {\widetilde{E}}_{sy}^{\prime\prime}{\widetilde{H}}_{ix}^{\prime\prime} \right).} \end{array}$$(6.352)

At the + side surface, the signs of each term are all reversed. These calculations are performed on all surfaces of the rectangular solid, and the extinction cross-section is obtained by dividing the sum by the incident light intensity.

For example, if the incident field is *z* propagating *x* polarization, *Ẽ*[*i**y*] = *Ẽ*[*i**z*] = *H̃*[*i**x*] = *H̃*[*i**z*] = 0 at −*x*-side surface, Eq. (6.350) becomes

$$\begin{array}{l} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- x} = - \frac{1}{2}({\widetilde{E}}_{sz}^{\prime}{\widetilde{H}}_{iy}^{\prime} + {\widetilde{E}}_{sz}^{\prime\prime}{\widetilde{H}}_{iy}^{\prime\prime}).} \end{array}$$(6.353)

Page 181On the −*y*-side surface, Eq. (6.351) becomes

$$\begin{array}{l} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- y} = - \frac{1}{2}({\widetilde{E}}_{ix}^{\prime}{\widetilde{H}}_{sz}^{\prime} + {\widetilde{E}}_{ix}^{\prime\prime}{\widetilde{H}}_{sz}^{\prime\prime}).} \end{array}$$(6.354)

On the −*z*-side surface, Eq. (6.352) becomes

$$\begin{array}{l} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- z} = \frac{1}{2}({\widetilde{E}}_{ix}^{\prime}{\widetilde{H}}_{sy}^{\prime} + {\widetilde{E}}_{ix}^{\prime\prime}{\widetilde{H}}_{sy}^{\prime\prime} + {\widetilde{E}}_{sx}^{\prime}{\widetilde{H}}_{iy}^{\prime} + {\widetilde{E}}_{sx}^{\prime\prime}{\widetilde{H}}_{iy}^{\prime\prime}).} \end{array}$$(6.355)

Also, if the incident field is *z* propagating *y* polarization, *Ẽ*[*i**x*] = *Ẽ*[*i**z*] = *H̃*[*i**y*] = *H̃*[*i**z*] = 0 on the −*x*-side surface, Eqs. (6.350)–(6.352) become

$$\begin{array}{l} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- x} = \frac{1}{2}({\widetilde{E}}_{iy}^{\prime}{\widetilde{H}}_{sz}^{\prime} + {\widetilde{E}}_{iy}^{\prime\prime}{\widetilde{H}}_{sz}^{\prime\prime}),} \end{array}$$(6.356)

$$\begin{array}{l} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- y} = \frac{1}{2}({\widetilde{E}}_{sz}^{\prime}{\widetilde{H}}_{ix}^{\prime} + {\widetilde{E}}_{sz}^{\prime\prime}{\widetilde{H}}_{ix}^{\prime\prime}),} \end{array}$$(6.357)

$$\begin{array}{l} {(\mathbf{S}_{ext} \cdot \hat{\mathbf{n}})_{- z} = - \frac{1}{2}({\widetilde{E}}_{iy}^{\prime}{\widetilde{H}}_{sx}^{\prime} - {\widetilde{E}}_{iy}^{\prime\prime}{\widetilde{H}}_{sx}^{\prime\prime} + E_{sy}^{\prime}{\widetilde{H}}_{ix}^{\prime} - {\widetilde{E}}_{sy}^{\prime\prime}{\widetilde{H}}_{ix}^{\prime\prime}).} \end{array}$$(6.358)

The absorption cross section, *C*[abs] can be calculated from the following definition:

$$\begin{array}{l} {C_{abs} = C_{ext} - C_{sca}.} \end{array}$$(6.359)

### 6.7.2 Absorption distribution

The absorbed power per unit cell, *Δ**P* can be calculated from Poynting's theorem,

$$\begin{array}{l} {\Delta P = \frac{1}{2}\sigma|\mathbf{E}|^{2}\Delta x\Delta y\Delta z.} \end{array}$$(6.360)

In the optics field, complex permittivity is often used instead of conductivity *σ*. The relationship between the complex relative permittivity *ε*^* and *σ* is given by

$$\begin{array}{l} {\varepsilon^{\ast} = \varepsilon + \frac{i\sigma}{\varepsilon_{0}\omega}.} \end{array}$$(6.361)

Therefore, in the case of Drude dispersion, the conductivity is given by

$$\begin{array}{l} {\sigma = \frac{\varepsilon_{0}\omega_{p}^{2}\Gamma}{\omega^{2} + \Gamma^{2}}.} \end{array}$$(6.362)

Also, in the case of Lorenz dispersion,

$$\begin{array}{l} {\sigma = \frac{2\varepsilon_{0}\Delta\varepsilon_{p}\omega_{p}^{2}\omega^{2}\Gamma}{(\omega_{p}^{2} - \omega^{2})^{2} + 4\omega^{2}\Gamma^{2}}.} \end{array}$$(6.363)

Page 182

### 6.7.3 Charge density distribution

The charge density *ρ*(**r**) is obtained from Gauss's law,

$$\begin{array}{l} {\mathbf{\nabla} \cdot \mathbf{D}(\mathbf{r}) = \rho(\mathbf{r}).} \end{array}$$(6.364)

It is easy to obtain the value at the vertex of E-cell (the centre of H-cell), thus:

$$\begin{array}{cl} {\rho|_{i,j,k} =} & \frac{\varepsilon_{x}|_{i + \frac{1}{2},j,k}E_{x}|_{i + \frac{1}{2},j,k} - \varepsilon_{x}|_{i - \frac{1}{2},j,k}E_{x}|_{i - \frac{1}{2},j,k}}{\Delta x} \\ + & \frac{\varepsilon_{y}|_{i,j + \frac{1}{2},k}E_{y}|_{i,j + \frac{1}{2},k} - \varepsilon_{y}|_{i,j - \frac{1}{2},k}E_{y}|_{i,j - \frac{1}{2},k}}{\Delta y} \\ + & {\frac{\varepsilon_{z}|_{i,j,k + \frac{1}{2}}E_{z}|_{i,j,k + \frac{1}{2}} - \varepsilon_{z}|_{i,j,k - \frac{1}{2}}E_{z}|_{i,j,k - \frac{1}{2}}}{\Delta z}.} \end{array}$$(6.365)

### 6.7.4 Amplitude and phase of damping harmonic oscillation

When using a continuous wave light source, there are many cases where we want to obtain not only the electric field at a certain time, but also the amplitude of the electric field including the phase. In addition, it is necessary to obtain the amplitude of the damping harmonic oscillation when one wants to obtain the mode pattern of a localized surface plasmon due to dipole excitation, for example. In this case, the unknowns are the damping constant (inverse of the time constant) Γ, the amplitude *a*, the phase *ϕ*, and the bias component *b* that cannot be completely removed. Furthermore, if the sampling interval *Δ**T*, which is constant, is another unknown, then there are five unknowns in total. Therefore, to obtain these five unknowns, we need the values of the electromagnetic field sampled at least five times at a constant interval *Δ**T*. The electric fields obtained by sampling five times are

$$\begin{array}{ll} {E_{1} =} & {E\lbrack t_{0} - (3/2)\Delta T\rbrack} \\ = & {b + a\exp\lbrack(3/2)\Gamma\Delta T\rbrack\cos\{\omega\lbrack t_{0} - (3/2)\Delta T\rbrack + \phi^{\prime}\},} \end{array}$$(6.366)

$$\begin{array}{ll} {E_{2} =} & {E\lbrack t_{0} - (1/2)\Delta T\rbrack} \\ = & {b + a\exp\lbrack(1/2)\Gamma\Delta T\rbrack\cos\{\omega\lbrack t_{0} - (1/2)\Delta T\rbrack + \phi^{\prime}\},} \end{array}$$(6.367)

$$\begin{array}{ll} {E_{3} =} & {E\lbrack t_{0} + (1/2)\Delta T\rbrack} \\ = & {b + a\exp\lbrack - (1/2)\Gamma\Delta T\rbrack\cos\{\omega\lbrack t_{0} + (1/2)\Delta T\rbrack + \phi^{\prime}\},} \end{array}$$(6.368)

$$\begin{array}{ll} {E_{4} =} & {E\lbrack t_{0} + (3/2)\Delta T\rbrack} \\ = & {b + a\exp\lbrack - (3/2)\Gamma\Delta T\rbrack\cos\{\omega\lbrack t_{0} + (3/2)\Delta T\rbrack + \phi^{\prime}\},} \end{array}$$(6.369)

$$\begin{array}{ll} {E_{5} =} & {E\lbrack t_{0} + (5/2)\Delta T\rbrack} \\ = & {b + a\exp\lbrack - (5/2)\Gamma\Delta T\rbrack\cos\{\omega\lbrack t_{0} + (5/2)\Delta T\rbrack + \phi^{\prime}\}.} \end{array}$$(6.370)

Page 183The bias component *b* is obtained from the above five equations as

$$\begin{array}{ll} {b =} & {(E_{3}^{2} - 2E_{2}E_{3}E_{4} + E_{1}E_{4}^{2} + E_{2}^{2}E_{5} - E_{1}E_{3}E_{5})} \\ \ & {/(E_{2}^{2} - E_{1}E_{3} - 2E_{2}E_{3} + 3E_{3}^{2} + 2E_{1}E_{4} - 2E_{2}E_{4}} \\ \ & {- 2E_{3}E_{4} + E_{4}^{2} - E_{1}E_{5} + 2E_{2}E_{5} - E_{3}E_{5}).} \end{array}$$(6.371)

By subtracting this bias component from Eqs. (6.366)–(6.366), we obtain

$$\begin{array}{l} {E_{1}^{\prime} = a\exp\lbrack(3/2)\gamma\rbrack\cos(\phi - 3\Phi),} \end{array}$$(6.372)

$$\begin{array}{l} {E_{2}^{\prime} = a\exp\lbrack(1/2)\gamma\rbrack\cos(\phi - \Phi),} \end{array}$$(6.373)

$$\begin{array}{l} {E_{3}^{\prime} = a\exp\lbrack - (1/2)\gamma\rbrack\cos(\phi + \Phi),} \end{array}$$(6.374)

$$\begin{array}{l} {E_{4}^{\prime} = a\exp\lbrack - (3/2)\gamma\rbrack\cos(\phi + 3\Phi),} \end{array}$$(6.375)

where *γ* = *Γ**Δ**T*, *ϕ* = *ω**t*[0] + *ϕ*^′, and *Φ* = (1/2)*ω**Δ**T*. By taking the product or square of these equations,

$$\begin{array}{l} {E_{1}^{\prime}E_{3}^{\prime} = \frac{1}{2}a^{2}\exp(\gamma)\left\lbrack \cos(2\phi - 2\Phi) + \cos 2\Phi \right\rbrack,} \end{array}$$(6.376)

$$\begin{array}{l} {{E_{2}^{\prime}}^{2} = \frac{1}{2}a^{2}\exp(\gamma)\left\lbrack \cos(2\phi - 2\Phi) + 1 \right\rbrack,} \end{array}$$(6.377)

$$\begin{array}{l} {E_{2}^{\prime}E_{4}^{\prime} = \frac{1}{2}a^{2}\exp( - \gamma)\left\lbrack \cos(2\phi + 2\Phi) + \cos 2\Phi \right\rbrack,} \end{array}$$(6.378)

$$\begin{array}{l} {{E_{3}^{\prime}}^{2} = \frac{1}{2}a^{2}\exp( - \gamma)\left\lbrack \cos(2\phi + 2\Phi) + 1 \right\rbrack,} \end{array}$$(6.379)

are obtained. Using Eqs. (6.376) and (6.377),

$$\begin{array}{l} {{E_{2}^{\prime}}^{2} - E_{1}^{\prime}E_{3}^{\prime} = \frac{1}{2}a^{2}\exp(\gamma)\left\lbrack 1 - \cos 2\Phi \right\rbrack,} \end{array}$$(6.380)

$$\begin{array}{l} {{E_{3}^{\prime}}^{2} - E_{2}^{\prime}E_{4}^{\prime} = \frac{1}{2}a^{2}\exp( - \gamma)\left\lbrack 1 - \cos 2\Phi \right\rbrack,} \end{array}$$(6.381)

are obtained. Dividing Eq. (6.380) by the Eq. (6.377) on each side and taking the square root, we obtain

$$\begin{array}{l} {\exp( - \gamma) = \sqrt{\frac{{E_{3}^{\prime}}^{2} - E_{2}^{\prime}E_{4}^{\prime}}{{E_{2}^{\prime}}^{2} - E_{1}^{\prime}E_{3}^{\prime}}}.} \end{array}$$(6.382)

Next, we use the electric field divided by the above damping term, we obtain

$$\begin{array}{l} {E_{1}^{\prime\prime} = a\cos(\phi - 3\Phi),} \end{array}$$(6.383)

Page 184

$$\begin{array}{l} {E_{2}^{\prime\prime} = a\cos(\phi - \Phi),} \end{array}$$(6.384)

$$\begin{array}{l} {E_{3}^{\prime\prime} = a\cos(\phi + \Phi),} \end{array}$$(6.385)

$$\begin{array}{l} {E_{4}^{\prime\prime} = a\cos(\phi + 3\Phi).} \end{array}$$(6.386)

Adding and subtracting Eqs. (6.383) and (6.386) as well as Eqs. (6.384) and (6.385) on each side, we obtain

$$\begin{array}{l} {E_{1}^{\prime\prime} + E_{4}^{\prime\prime} = 2a\cos\phi\cos 3\Phi,} \end{array}$$(6.387)

$$\begin{array}{l} {E_{1}^{\prime\prime} - E_{4}^{\prime\prime} = 2a\sin\phi\sin 3\Phi,} \end{array}$$(6.388)

$$\begin{array}{l} {E_{2}^{\prime\prime} + E_{3}^{\prime\prime} = a\cos\phi\cos\Phi,} \end{array}$$(6.389)

$$\begin{array}{l} {E_{2}^{\prime\prime} - E_{3}^{\prime\prime} = a\sin\phi\sin\Phi.} \end{array}$$(6.390)

From Eqs. (6.387) to (6.390), we obtain

$$\begin{array}{l} {\frac{E_{1}^{\prime\prime} + E_{4}^{\prime\prime}}{E_{2}^{\prime\prime} + E_{3}^{\prime\prime}} = \frac{\cos 3\Phi}{\cos\Phi} = 4\cos^{2}\Phi - 3,} \end{array}$$(6.391)

$$\begin{array}{l} {\frac{E_{1}^{\prime\prime} - E_{4}^{\prime\prime}}{E_{2}^{\prime\prime} - E_{3}^{\prime\prime}} = \frac{\sin 3\Phi}{\sin\Phi} = - 4\sin^{2}\Phi + 3.} \end{array}$$(6.392)

From these equations, we obtain

$$\begin{array}{l} {\cos^{2}\Phi = \frac{1}{4}\left( 3 + \frac{E_{1}^{\prime\prime} + E_{4}^{\prime\prime}}{E_{2}^{\prime\prime} + E_{3}^{\prime\prime}} \right),} \end{array}$$(6.393)

$$\begin{array}{l} {\sin^{2}\Phi = \frac{1}{4}\left( 3 - \frac{E_{1}^{\prime\prime} - E_{4}^{\prime\prime}}{E_{2}^{\prime\prime} - E_{3}^{\prime\prime}} \right).} \end{array}$$(6.394)

On the other hand, if we square the sides of the Eqs. (6.389) to (6.390),

$$\begin{array}{l} {(E_{2}^{\prime\prime} + E_{3}^{\prime\prime})^{2} = a^{2}\cos^{2}\phi\cos^{2}\Phi,} \end{array}$$(6.395)

$$\begin{array}{l} {(E_{2}^{\prime\prime} - E_{3}^{\prime\prime})^{2} = a^{2}\sin^{2}\phi\sin^{2}\Phi,} \end{array}$$(6.396)

are obtained. From Eqs. (6.393) and (6.395) as well as Eqs. (6.394) and (6.396),

$$\begin{array}{l} {\frac{(E_{2}^{\prime\prime} + E_{3}^{\prime\prime})^{2}}{\left( 3 + \frac{E_{1}^{\prime\prime} + E_{4}^{\prime\prime}}{E_{2}^{\prime\prime} + E_{3}^{\prime\prime}} \right)} = a^{2}\cos^{2}\phi,} \end{array}$$(6.397)

$$\begin{array}{l} {\frac{(E_{2}^{\prime\prime} - E_{3}^{\prime\prime})^{2}}{\left( 3 - \frac{E_{1}^{\prime\prime} - E_{4}^{\prime\prime}}{E_{2}^{\prime\prime} - E_{3}^{\prime\prime}} \right)} = a^{2}\sin^{2}\phi,} \end{array}$$(6.398)

are obtained. Adding up each sides of Eqs. (6.397) and (6.398), we obtain the amplitude

$$\begin{array}{l} {a^{2} = \frac{(E_{2}^{\prime\prime} + E_{3}^{\prime\prime})^{3}}{(E_{1}^{\prime\prime} + E_{4}^{\prime\prime}) + 3(E_{2}^{\prime\prime} + E_{3}^{\prime\prime})} - \frac{(E_{2}^{\prime\prime} - E_{3}^{\prime\prime})^{3}}{(E_{1}^{\prime\prime} - E_{4}^{\prime\prime}) - 3(E_{2}^{\prime\prime} - E_{3}^{\prime\prime})}.} \end{array}$$(6.399)

Page 185Next, we calculate the phase. From Eqs. (6.389) and (6.390),

$$\begin{array}{l} {\tan\phi = \frac{\cos\Phi}{\sin\Phi}\frac{E_{2}^{\prime\prime} - E_{3}^{\prime\prime}}{E_{2}^{\prime\prime} + E_{3}^{\prime\prime}}} \end{array}$$(6.400)

is obtained. Using this equation and Eqs. (6.393) and (6.394), we obtain phase, *ϕ*. Considering the signs in the denominator and numerator of Eq. (6.400), *ϕ* is uniquely determined in the range (−*π*, *π*]. Also, if we take *Φ* ∼ *π*/4, i.e. *Δ**T* ∼ *π*/2*ω*, the signs of cos *Φ* and sin *Φ* are both positive.

In actual calculations, the right side of Eqs. (6.393) and (6.394) may become negative due to rounding errors when the amplitude is small. In this case, cos *Φ* and sin *Φ* become imaginary numbers. To avoid this, in an actual calculation, for example, when cos *Φ* is calculated, it is better to use

$$\begin{array}{l} {\cos\Phi = \frac{1}{2}\sqrt{3 + \left| \frac{E_{1}^{\prime\prime} + E_{4}^{\prime\prime}}{E_{2}^{\prime\prime} + E_{3}^{\prime\prime}} \right|}.} \end{array}$$(6.401)

Once the amplitude and phase of the electric and magnetic fields have been obtained, the distribution of the electric and magnetic fields at any time in the steady state can be obtained. The question arises as to which time (phase) the fields should be displayed. If we want to display enhanced fields such as localized surface plasmon resonance, it would be better to use the phase of the field at the position where the amplitude takes the maximum value as a reference. If this phase is *ϕ*[0], for example, the amplitude the electric field *E[x]* to be displayed is

$$\begin{array}{l} {E_{x}(x,y,z) = |E_{x}(x,y,z)|\sin\left\lbrack \phi_{Ex}(x,y,z) - \phi_{0} + \pi/2 \right\rbrack.} \end{array}$$(6.402)

It is important to note that at resonant frequencies, the phase of the resonant mode oscillation is delayed by *π*/2 from the phase of the incident field. Therefore, when the field is calculated according to the above equation, the amplitude of the incident field is almost zero. On the other hand, if *π*/2 in the hook brackets in the above equation is set to zero, only the incident field is obtained and the enhanced field due to resonance is almost zero.

## 6.8 Example of localized surface plasmon resonance calculation

As an example of FDTD calculation, we describe the analysis of localized surface plasmon resonance in metallic nanoparticles. Localized surface plasmon resonance is a phenomenon in which a collection of free electrons in metal nanoparticles resonantly oscillates in response to an incident field [[59](#ref01.xhtml_refbib_59)]. Here, we investigate the localized surface plasmon resonance in a gold disk Page 186with a 150 nm diameter and 50 nm thickness placed in vacuum as shown in [Figure 6.17](#chapter6.xhtml_fig6_17). The disk is placed in the centre of the coordinate system so that its central axis coincides with the *z*-axis; the size of the Yee cell is 2.5 × 2.5 × 2.5 nm³ and the object space is 500 × 500 × 500 nm³. The entire object space was terminated with eight layers of PML. The relative permittivity of gold was obtained by fitting with the Drude dispersion formula using literature values [[12](#ref01.xhtml_refbib_12)] of in a wavelength region of 0.5–2.0 *μ*m. The parameters obtained from the fitting are *ε*[∞] = 10.38, *ω*[*p*] = 1.375 × 10^(16) Hz, and *Γ* = 1.181 × 10^(14) Hz. The resultant relative permittivity of gold using these values is also shown in [Figure 6.17](#chapter6.xhtml_fig6_17). The deviation of the experimental values from the Drude model in the short wavelength range is due to the interband transitions of gold. In order to express the permittivity of gold more faithfully, it is necessary to express the permittivity as the sum of the Drude dispersion and the Lorentz dispersion.

![A schematic shows a gold block labeled A u with length 150 nanometers and height 50 nanometers. Points A to F are marked with coordinates. The z axis is vertical, and x is horizontal. A graph plots relative permittivity from minus 200 to 50 against wavelength from 0.5 to 2.0 micrometers. Two curves are shown with markers.](images/fig6_17.jpg)

Figure 6.17 Gold disk and coordinate system; A and B are dipole positions; positions 1–5 are the observation points. The right figure shows the relative permittivity of gold; experimental values (circled) [[12](#ref01.xhtml_refbib_12)] and values fitted with the Drude model (solid line). [⏎](#chapter6.xhtml_b6fig6_17)

First, an *x*-polarized plane wave propagating in the +*z*-direction is incident using the TS/FS method to obtain absorption, scattering, and extinction spectra of the disk. For this purpose, a scattering field region is set up for three cells thick outside the object region. The pulse waveform is a sinusoidally modulated Gaussian pulse with a centre frequency of 600 nm in terms of wavelength in vacuum. The standard deviation of the Gaussian waveform was set to half of the period of the modulated wave. The obtained scattering, absorption and extinction spectra are shown in [Figure 6.18(a)](#chapter6.xhtml_fig6_18). A large peak Page 187at a wavelength of 598 nm and two smaller peaks at wavelengths of 458 nm and 491 nm are observed.

![Four line plots show cross-section and power as a function of wavelength from 0.4 to 0.8 micrometers. Plot a shows scattering, absorption, and extinction curves with peaks at 458, 492, and 598 nanometers. Plots b, c, and d show source and detector lines with peaks labeled from 456 to 514 nanometers. Each plot includes multiple curves with distinct peak positions. Power is shown in arbitrary units.](images/fig6_18.jpg)

Figure 6.18 (a) Absorption, scattering, and extinction cross-section spectra of the gold disk. (b) Power spectra of the electric field at each detector position when a single dipole is placed on the side of the metallic disk (point A) and excited with a Gaussian pulse. (c) Power spectrum of the electric field at each detector position when two dipoles oriented in the *x*-direction are placed on both sides of the metal disk (points A and B) and excited with a Gaussian pulse. (d) Same as (c) but with the dipoles oscillating symmetrically (excited in opposite phase). [⏎](#chapter6.xhtml_b6fig6_18)

Next, we visualize the electromagnetic field distribution of the resonance mode in order to investigate what kind of resonance mode of localized surface plasmon these peaks correspond to. First, we investigate the resonance mode at a wavelength of 598 nm. For this purpose, a continuous monochromatic plane wave of a wavelength of 598 nm is incident, and the electromagnetic field distribution in the steady state is calculated. The results are shown in [Figures 6.19(a)](#chapter6.xhtml_fig6_19) and [(b)](#chapter6.xhtml_fig6_19), which are plots of the electric field *E[x]* at *z* = 0 and Page 188*y* = 0 cross-sections, respectively. The electric field amplitude and phase at each location were calculated, and these were used to show the electric field at the time giving its maximum. As can be seen from [Figure 6.19(b)](#chapter6.xhtml_fig6_19), the electric field distribution is not only that of the resonant mode, since the electric field enhanced by localized surface plasmon resonance and the incident electric field are superimposed. On the other hand, [Figures 6.19(c)](#chapter6.xhtml_fig6_19) and [(d)](#chapter6.xhtml_fig6_19) show the electric field distribution at the time shifted by a quarter cycle from [Figures 6.19(a)](#chapter6.xhtml_fig6_19) and [(b)](#chapter6.xhtml_fig6_19), where the enhanced field is barely visible and almost only the incident field is shown.

![Four square plots show E x over E 0 distribution. x ranges from minus 300 to 300 nanometers in all plots. y is used in a and c, z in b and d. Plot a shows dark and bright lobes around center. Plot b shows a central dark band. Plot c has a bright circular core. Plot d shows a narrow horizontal strip. A vertical color bar ranges from minus 3 to 3 in arbitrary units.](images/fig6_19.jpg)

Figure 6.19 Electric field (*E[x]*) distribution at steady state for an incident continuous wave of wavelength 598 nm. (a) and (b) are for at the time when the maximum electric field is obtained, and (c) and (d) are the electric field distributions at the time shifted by a quarter cycle from (a) and (b). Distributions (a) and (b) are at the cross-section *z* = 0 and (b) and (d) are at the cross-section *y* = 0. [⏎](#chapter6.xhtml_b6fig6_19)

To remove the incident field, excitation by the incident field should be terminated in the middle of the excitation. Since resonance modes have a long lifetime, they continue to oscillate for a while after the excitation is terminated. Thus, the amplitude of the remaining oscillation gives only that of resonance mode. Here, we must be careful about the spectral waveform of the incident field to be used. The incident field is expressed as the product of a sine wave Page 189and a function representing an envelope with a finite time width (envelope function). The spectrum of this waveform is represented by the convolution of the delta function and the Fourier transform of the envelope function. The Fourier transform of the envelope function generally results in a peak with a certain width. In addition, non-negligible side lobes appear on both sides of the peak, and these side lobes decay away from the peak, but continue indefinitely. Therefore, if there is another resonance mode with a high Q value in the vicinity of the desired resonance mode, this side lobe excites this high Q-value mode at the same time. Since the peak frequency of the incident light is matched to the resonance frequency of the desired low Q-value mode, this mode is excited with a large amplitude. At the same time, however, a nearby mode with a high Q value is also excited, albeit with a smaller amplitude. Since the mode with the higher Q value has a longer lifetime, this mode is excited more strongly if the excitation is continued. In addition, the oscillation continues for a long time after the excitation is terminated. As a result, if the amplitude distribution is detected after all the incident light has left the calculation area, the amplitude distribution of a nearby mode with a high Q value may be detected instead of the desired mode with a low Q value.

To avoid this, the shape of the envelope function of the incident field should be devised. This is consistent with the window function problem that has been studied in frequency analysis. The envelope function is the window function itself. The shapes of the peaks and side lobes in the spectrum of the incident field depend on the shape of the window function. In this case, the width of the peak and the magnitude of the sidelobe are in a contradictory relationship. When the peak width is reduced, the side lobe becomes larger, but when the side lobe is reduced, the peak width becomes larger. One function that satisfies above desired condition is the Nuttall window [[60](#ref01.xhtml_refbib_60)] given by

$$\begin{array}{l} {w(t) = \frac{1}{L}\sum\limits_{k = 0}^{K}a_{k}\cos(2\pi kt/L)\qquad{for}\quad|t| \leq L/2,} \end{array}$$(6.403)

and several combination of *a[k]* have been proposed so far. One of them is called “4-Term with Continuous First Derivative” as

$$\begin{array}{ll} a_{0} & {= 0.355768,} \\ a_{1} & {= 0.487396,} \\ a_{2} & {= 0.144232,} \\ a_{3} & {= 0.012604.} \end{array}$$(6.404)

This set has the excellent characteristics of a maximum lobe intensity of -93.32 dB and a lobe attenuation of 18 dB/octave.

The distribution of resonance modes at a wavelength of 598 nm obtained in this way is shown in [Figure 6.20](#chapter6.xhtml_fig6_20). A highly symmetric electric field distribution with the incident field removed is obtained. This figure shows that this mode is a dipole mode.

![Two square plots show E x distribution. x and y in plot a, x and z in plot b range from minus 300 to 300 nanometers. Plot a shows a round bright center. Plot b shows a horizontal dark strip. A vertical color bar ranges from minus 1 to 1 in arbitrary units.](images/fig6_20.jpg)

Figure 6.20 Distribution of the electric field *E[x]* after the excitation with a monochromatic plane wave of a wavelength of 598 nm and terminated it. [⏎](#chapter6.xhtml_b6fig6_20)

Page 190Next, we examine the resonance peak at a wavelength of 492 nm. As in the case of the dipole mode at a wavelength of 598 nm, the electric field distribution after a while of continuous excitation with a monochromatic plane wave at a wavelength of 492 nm and after the excitation has been terminated is shown in [Figure 6.21](#chapter6.xhtml_fig6_21). This distribution is less symmetric than that for the 598 nm wavelength mode. One possible reason for this is that this electric field distribution does not represent that of only one mode, but a superposition of multiple modes. As can be seen from the spectrum shown in [Figure 6.18(a)](#chapter6.xhtml_fig6_18), the hem of the resonance peak at 598 nm extends to this wavelength, suggesting that this mode is superimposed. In such a case, no matter how narrow the Page 191width of the excitation spectrum, the influence of other modes with overlapping resonance peak hem cannot be eliminated.

![Two square plots show E x distribution. x and y in plot a, x and z in plot b range from minus 300 to 300 nanometers. Plot a shows a central ring with outer lobes. Plot b shows four lobes near center. A vertical color bar shows values from minus 1 to 1 in arbitrary units.](images/fig6_21.jpg)

Figure 6.21 Distribution of electric field *E[x]* at steady state for an incident monochromatic plane wave of a wavelength of 492 nm. (a) It is in the *z* = 26.25 nm plane and (b) is in the *y* = 0 plane. Both are field distributions at the time when the maximum electric field is obtained. [⏎](#chapter6.xhtml_b6fig6_21)

Thus, modes that cannot be completely separated by the spectrum obtained by plane wave excitation must be separated by using sources that excite only the mode to be observed, instead of excitation by plane waves. One of the methods is excitation by a set of dipoles. [Figure 6.18(b)](#chapter6.xhtml_fig6_18) shows the power spectrum of the electric field at four positions when a single dipole oscillating in the *x*-direction is placed at 6.25 nm away from the side of the disk on the *x*-axis and excited with a pulse. The position of the detector and the orientation of the detected electric field are shown in [Figure 6.17](#chapter6.xhtml_fig6_17). New resonance peaks appeared at 514 nm and 468 nm, but the two peaks on the short wavelength side of [Figure 6.18(a)](#chapter6.xhtml_fig6_18) disappeared. Therefore, the resonant mode at 492 nm cannot be observed with this dipole configuration.

In order to reproduce the electric field distribution more similar to plane wave incidence, two dipoles oriented in the *x*-direction (antisymmetric direction with respect to the plane of *x* = 0) were placed at symmetric positions on both sides of the disk for excitation. The power spectrum of the detected electric field is shown in [Figure 6.18(c)](#chapter6.xhtml_fig6_18). It can be seen that the resonance peak on the short wavelength side observed in [Figure 6.18(a)](#chapter6.xhtml_fig6_18) is strongly excited compared to the dipole mode peak. Furthermore, the peak on the shortest wavelength side, which appeared to be one peak in [Fig. 6.18(a)](#chapter6.xhtml_fig6_18), shows that two resonance peaks were overlapped. The result of plotting the electric field distribution after the dipoles are excited and terminated at the frequency corresponding to a wavelength of 494 nm with this dipole arrangement is shown in [Figure 6.22](#chapter6.xhtml_fig6_22). Since it is difficult to understand the mode only with the *E[x]* display, the amplitude distribution of *E[z]* on the plane perpendicular to the *z*-axis 1.25 nm down from the lower surface of the disk is shown in [Figure 6.22(c)](#chapter6.xhtml_fig6_22). From this figure, it is clear that this mode is a sextupole mode. The two modes at the shortest wavelengths cannot be well separated by the set of positions of these dipoles. To separate the two modes, we need to further improve the arrangement of the dipoles.

![Three square plots show field distributions. x, y, and z axes range from minus 300 to 300 nanometers. Plot a shows a star-like center. Plot b shows twin dark spots. Plot c shows a symmetric pattern. A vertical bar from minus 3 to 3 shows E x, E y, E z in arbitrary units.](images/fig6_22.jpg)

Figure 6.22 Distribution of the electric field after excitation and termination of the oscillation of the dipoles at a frequency corresponding to a wavelength of 494 nm, (a) and (b) are the electric field *E[x]* in the *x*-direction in the plane containing the origin, and (c) is the electric field *E[z]* in the *z*-direction in the plane at *z* = 26.25 nm. [⏎](#chapter6.xhtml_b6fig6_22)

Next, we obtain the electric field distribution of the 514 nm wavelength mode shown in [Figure 6.18(b)](#chapter6.xhtml_fig6_18). Since this mode overlaps with the large hem of the dipole mode at a wavelength of 598 nm, it is difficult to excite only this mode by the excitation with one dipole. Therefore, the following arrangement of dipoles is used. The excitation is the same as in the case of [Figure 6.18(c)](#chapter6.xhtml_fig6_18) up to the point where two dipoles are placed on both sides of the disk, but the phases of the oscillation of the dipoles are shifted by *π* with each other so that their oscillations are symmetric. The result is shown in [Figure 6.18(d)](#chapter6.xhtml_fig6_18). With this excitation method, the dipole mode is completely obscured, and at the same time, the intensity of the peak on the short wavelength side becomes larger and clearer. [Figure 6.23](#chapter6.xhtml_fig6_23) shows the distribution of *E[z]* obtained after being excited and terminated by the oscillation of two dipoles at frequencies corresponding to wavelengths of 513 nm and 487 nm. It can be seen that they are quadrupole Page 192and octupole modes, respectively. Further work on the dipole configuration is needed to identify resonance peaks at shorter wavelengths.

![Two square plots show E z distribution. x and y axes range from minus 300 to 300 nanometers. Plot a has a cross shape at the center. Plot b shows a circular pattern. A vertical color bar from 0 to 1 represents E z in arbitrary units](images/fig6_23.jpg)

Figure 6.23 Distribution of the electric field *E[z]* in the *z*-direction in the *z* = 26.25 nm plane after pulse excitation by the dipoles at frequencies corresponding to wavelengths of (a) 513 nm and (b) 487 nm. [⏎](#chapter6.xhtml_b6fig6_23)

## 6.9 Sample program

Sample programs for the FDTD method are shown in the Appendix (A.6.1 (runfdtd.py), A.6.2 (fdtd.py), and A.6.3 (preprocess.py). The outside of the object space is terminated by PML. The sources correspond to the plane wave of *x*-polarized *z* propagation or dipoles. The plane waves are introduced using the TF/SF method. All units are in the SI unit system.

regionx, regiony and regionz are the spatial sizes of object space and dx, dy and dz are the cell sizes. The source specifies whether the source is Page 193a plane wave (‘plane’) or dipoles (‘dipole’). pulse specifies whether the source is a continuous wave (‘cw’) or a Gaussian pulse modulated with a sinusoidal wave (‘pulse’). lambda0 is the centre wavelength of the source. mt is the number of time evolutions, mfft is the sampling number of the calculated waveforms and extrapol is the multiple of zero filling to extend the duration of the waveforms for the spectrum calculation. This multiple is equal to the density of interpolation of the sampling points in the resulting spectrum. The msf gives the width of the scattering region in units of cell size and the mpml gives the number of PML layers. Also, kappamax, amax and mpow are *κ*[max], *a*[max], and multiplier *m* of PML parameters.

objs specifies the object to be placed in the object space. The only object shapes incorporated in this program are spheres and flat substrate. The installed media are vacuum (‘vacuum’), silica (‘SiO2’), gold (‘Au’) and silver (‘Ag’). dipoles specifies the polarization, phase (only 0 or *π*) and position of the dipoles as sources. fieldmons specifies the parameters for preserving the electric or magnetic field distribution in the cross-section perpendicular to the coordinate axes at constant time intervals. epsmons specifies the location of the distribution of the media filling the object space in the cross-section perpendicular to the coordinate axes to be preserved. detectors specifies the electric or magnetic fields and their locations for preserving time evolving waveforms and spectra.

The values of the indices of the arrays storing the electric and magnetic fields correspond to the coordinates in units of cell size as shown in [Figure 6.24](#chapter6.xhtml_fig6_24).Page 194

![T F region lies inside S F region. S F region is inside P M L. Outer boundary spans from (0, 0) to (m x x, m y y). Coordinates and lines are labeled.](images/fig6_24.jpg) <details id="kfig6_24"><summary>Long Description for Figure 6.24</summary> 

A square boundary extends from (0, 0) to (m x x, m y y). The outer rectangle labeled P M L encloses an inner square labeled S F region. Inside it, a smaller region is marked T F region object space. Boundaries are labeled T F slash S F boundary. Coordinate points are marked as (m x 0, m y 0), (m x 1, m y 1), (m o x 0, m o y 0), and (m o x 1, m o y 1). Horizontal and vertical lines are marked as m x, m s f, and m p m l. The direction axes x and y are shown at the bottom left.</details> 

Figure 6.24 The relationship between the indices of the array of electric and magnetic fields in the computer and the spatial coordinates in units of cell size. The same applies to the *z*-direction. [⏎](#chapter6.xhtml_b6fig6_24)

Page 195

# 7Discrete Dipole Approximation

DOI: [10.1201/9781003357674-7](https://doi.org/10.1201/9781003357674-7)

There are various methods for electromagnetic field analysis, one of which is the discrete dipole approximation (DDA). The optical response is derived by approximating the structure of interest as an assembly of dipoles induced by the incident optical electric field and the dipole–dipole interaction. It is suitable for estimating the optical response of an isolated structure, especially scattering and absorption. This method initially predicted interstellar matter's scattering, absorption, and extinction spectra. The software developed by Draine and Flatau (DDSCAT) is available. The user guide describes how to use this software in detail. This chapter introduces some programs for processing data output using DDSCAT.

## 7.1 DDA principle

In the DDA, the optical response is derived by approximating the structure of interest as an assembly of dipoles induced by the incident optical electric field and the dipole-dipole interaction, as shown in [Figure 7.1](#chapter7.xhtml_fig7_1) [61,62]. The dipole **p**[*j*] arising at position **r**[*j*] can be written using the local electric field **E**[*j*, *l**o**c*] and the polarization tensor *α̃* as follows:

$$\begin{array}{l} {\mathbf{p}_{j} = \widetilde{\alpha}\mathbf{E}_{j,{loc}}} \end{array}$$(7.1)

The local electric field **E**[*j*, *l**o**c*] is the sum of the externally incident electric field of light **E**[*j*, *e**x**t*] at position **r**[*j*] and the electric field **E**[*j*, *d**i**p*] created by other dipoles at position **r**[*j*].

$$\begin{array}{l} {\mathbf{E}_{j,{loc}} = \mathbf{E}_{j,{ext}} + \mathbf{E}_{j,{dip}}} \end{array}$$(7.2)

The **E**[*j*, *d**i**p*] can be written using the dipole **p**[*k*] at position **r**[*k*], including retardation effects due to propagation, as follows:

$$\begin{array}{ll} \mathbf{E}_{j,{dip}} & {= \frac{\exp(ikr_{jk})}{r_{jk}}\left( k^{2}(\mathbf{r}_{jk} \times (\mathbf{r}_{jk} \times \mathbf{p}_{k}) \right.} \\ \ & \left. + \frac{1 - ikr_{jk}}{r_{jk}^{2}}(r_{jk}^{2}\mathbf{p}_{k} - 3\mathbf{r}_{jk}(\mathbf{r}_{jk} \cdot \mathbf{p}_{k})) \right) \end{array}$$(7.3)

Here, *k* is the wavenumber in vacuum, **r**[*j**k*] = **r**[*k*] − **r**[*j*], and *r*[*j**k*] = |**r**[*j**k*]|. The dipole number *N* is the number of dipoles considered. Summarizing Equations Page 196(7.2) and (7.3), we have

$$\begin{array}{l} {\mathbf{E}_{j,{loc}} = \mathbf{E}_{j,{ext}} + \sum\limits_{j \neq k}^{N}{\widetilde{A}}_{jk}\mathbf{p}_{k}.} \end{array}$$(7.4)

![A cluster of spheres is shown on the left forming a larger spherical shape. On the right, a zoomed-in view shows a group of touching circles. An arrow labeled external field E sub ext points diagonally. A central point is labeled r sub k, with a vector pointing to another labeled r sub j k. A dipole p sub k is shown within one of the circles.](images/fig7_1.jpg)

Figure 7.1 Discrete dipole approximation. [⏎](#chapter7.xhtml_b7fig7_1)

The *Ã*[*j**k*] can be obtained by component calculations, and **p**[*k*] is a dipole induced by the local electric field **E**[*k*, *l**o**c*] at position **r**[*k*]. Solving this, **E**[*j*, *e**x**t*] is given as follows:

$$\begin{array}{l} {\mathbf{E}_{j,{ext}} = {\widetilde{\alpha}}^{- 1}\mathbf{p}_{j} + \sum\limits_{j \neq k}^{N}{\widetilde{A}}_{jk}\mathbf{p}_{k}.} \end{array}$$(7.5)

To consider all dipoles, the electric field and dipoles at each position are lined up vertically. Writing the corresponding tensor *Ã*[*j**k*] in the form of a matrix, we obtain

$$\begin{array}{l} {\begin{pmatrix} \mathbf{E}_{1,{ext}} \\ \vdots \\ \mathbf{E}_{j,{ext}} \\ \vdots \\ \mathbf{E}_{N,{ext}} \end{pmatrix} = \begin{pmatrix} {\widetilde{A}}_{11} & {\ldots{\widetilde{A}}_{1j}} & {\ldots{\widetilde{A}}_{1N}} & \\ \vdots & \ddots & \ & \vdots \\ {\widetilde{A}}_{j1} & {\ldots{\widetilde{A}}_{jj}} & {\ldots{\widetilde{A}}_{jN}} & \\ \vdots & \ & \ & {\ddots \vdots} \\ {\widetilde{A}}_{N1} & {\ldots{\widetilde{A}}_{Nj}} & {\ldots{\widetilde{A}}_{NN}} & \end{pmatrix}\begin{pmatrix} \mathbf{p}_{1} \\ \vdots \\ \mathbf{p}_{j} \\ \vdots \\ \mathbf{p}_{N} \end{pmatrix}.} \end{array}$$(7.6)

The vector **E**[*e**x**t*], which is a vertical vector of external electric fields, and *Ã*[*j**k*] are known. The vector **P** of dipoles arranged vertically is unknown. It seems that we can solve a simultaneous equation with the components of **P** as unknowns, but it is difficult to find the inverse matrix considering that *Ã* has 3*N* × 3*N* components and *N* = 10³ − 10⁷. Therefore, algorithms using non-stationary iterative methods, such as conjugate gradient methods, converge the solution; DDSCAT 7.3 implements five different algorithms, which can be switched as required.

The polarizability *α* is obtained from the refractive index of a substance. The well-known relationship between a substance's refractive index *n* and its Page 197polarizability *α* is the Clausius-Mosotti relation. It is

$$\begin{array}{l} {\alpha = \frac{3V}{4\pi}\frac{n^{2} - 1}{n^{2} + 2},} \end{array}$$(7.7)

in the cgs unit. *V* is the volume occupied by one dipole, and *V* = *d*³ for a cubic lattice, where *d* is the dipole spacing. The Clausius-Mosotti relation approximates zero frequency and is not necessarily a good approximation for optical frequencies. Several more advanced approximations considering frequency dependence have been proposed [[63](#ref01.xhtml_refbib_63)] and implemented.

## 7.2 Actual use of DDSCAT

DDSCAT is distributed in Fortran source code, which can be used by compiling; executable files are available for Windows. The source specified in the user guide must be mentioned if the calculated results are published. The execution conditions are described in the file named ddscat.par. If they are described in a file with a name other than this, specify that file name as an argument. The range of wavelengths and sizes to be calculated, as well as the direction of polarization and rotation of the structure, are also described in this file. Typical structures such as spheres, ellipsoids, right-angle prisms, and aggregates can be calculated by specifying keywords. The keywords are listed in ddscat.par. Files containing some materials’ refractive indices and dielectric constants (Au, graphite, etc.) are stored in a diel directory. If one wishes to work with other substances, one may prepare them. The format can be found in the file.

To calculate shapes other than the prepared ones, specify “FROM_FILE” as a keyword and place a file named shape.dat in the same directory that lists the coordinates of the dipole and the material. Details on how to list dipole coordinates, etc., are described in the User's Guide. The coordinates are normalized by the dipole spacing *d* in the sample coordinate system.

While other calculation methods, such as FDTD, directly specify the cell size, the DDSCAT calculation does not directly specify *d*. Instead, the number of dipoles of the structure to be calculated is specified as *N* and the radius of the sphere with a volume equal to the volume of the structure as the radius of execution *a*[eff]. The relationship between them is

$$\begin{array}{l} {d = a_{eff}\left( \frac{3N}{4\pi} \right)^{- 1/3}.} \end{array}$$(7.8)

If you specify a provided shape, *N* is automatically calculated. The *d* is listed in the file of calculation results, but if you want to know *d* before the calculation, calculate *N* from the shape parameters and obtain *d* from Eq. (7.8). The calculation of *N* depends on the geometry, so refer to the user Page 198guide. “FROM_FILE” is specified, and the value of *N* is entered directly into shape.dat.

The calculation results are stored in several files: mtable lists the wavelengths, refractive indices, and dielectric constants used in the calculations; qtable lists the extinction efficiency *Q*[ext], absorption efficiency *Q*[abs], scattering efficiency *Q*[sca], differential scattering efficiency *Q*[bk] for each wavelength and each effective radius *a*[eff], differential scattering efficiency *Q*[bk], and so on. The following equation calculates the extinction efficiency *Q*[ext].

$$\begin{array}{l} {Q_{ext} = \frac{C_{ext}}{\pi a_{eff}^{2}} = \frac{1}{\pi a_{eff}^{2}}\frac{4\pi k}{|E_{ext}|^{2}}\sum\limits_{j = 1}^{N}{Im}(E_{ext}^{\ast} \cdot \mathbf{p}_{j}).} \end{array}$$(7.9)

Here, *C*[ext] is the extinction cross-section, **p**[*j*] is the dipole moment, and *k* is the wavenumber. The absorption efficiency *Q*[abs] is calculated by the following equation:

$$\begin{array}{l} {Q_{abs} = \frac{C_{abs}}{\pi a_{eff}^{2}} = \frac{1}{\pi a_{eff}^{2}}\frac{4\pi k}{|E_{ext}|^{2}}\sum\limits_{j = 1}^{N}\left( {Im}(\mathbf{p}_{j} \cdot ({\widetilde{\alpha}}_{j}^{- 1})^{\ast} \cdot \mathbf{p}_{j}^{\ast}) - \frac{2}{3}k^{3}|\mathbf{p}_{j}|^{2}| \right),} \end{array}$$(7.10)

where *C*[abs] is the absorption cross-section. The scattering efficiency *Q*[sca] is obtained from *Q*[*s**c**a*] = *Q*[*e**x**t*] − *Q*[*a**b**s*].

The phase lag efficiency *Q*[pha], polarization efficiency index *Q*[pol], and circular polarization efficiency index *Q*[cpol] are listed in qtable2\. The polarization efficiency index *Q*[pol] is the difference of extinction efficiency *Q*[ext] in two orthogonal polarizations. The circular polarization efficiency index *Q*[cpol] is defined as *Q*[*c**p**o**l*] = *Q*[*p**o**l*]*Q*[*p**h**a*]. The phase lag efficiency *Q*[pha] is a parameter that indicates the degree of phase delay that occurs when light passes through the structure and is useful for calculating the phase delay of light passing through dust, etc. The phase shift efficiency is given by

$$\begin{array}{l} {Q_{pha} = \frac{C_{pha}}{\pi a_{eff}^{2}} = \frac{1}{\pi a_{eff}^{2}}\frac{2\pi k}{|\mathbf{E}_{ext}|^{2}}\sum\limits_{j = 1}^{N}{Re}(\mathbf{E}_{ext}^{\ast} \cdot \mathbf{p}_{j}).} \end{array}$$(7.11)

Here, *C*[pha] is the phase lag cross-section.

The file wXXXrYYYY.avg contains the calculation results at the XXXXth wavelength and YYYYth effective radius. The file target.out, generated when the structure is created using the keyword, contains the coordinates of the dipole, corresponding to the shape.dat file used when FROM_FILE is used.

## 7.3 Programs for DDSCAT

In DDSCAT, representative shapes can be calculated by specifying keywords. For example, in the ddscat.par file, specify “ELLIPSOID” in the “Target Page 199Geometry and Composition” field on Line 11 and “shape parameters” on Line 12 as, for example, “30 30 30”, and in the case of gold particles, specify. “/diel/Au_evap” in the case of gold particles. The size of the sphere is specified in effective radii on Line 31\. Each wavelength's extinction, absorption, and scattering efficiencies are stored in qtable. [Program 7.1](#chapter7.xhtml_pro7_1), which directly reads the data stored in the qtable and plots them, is shown below.

In Line 6, f = open(“qtable”, “r”) opens the file and reads its contents into the variable dat, which is separated using the split function. Then, assign it to Qext and plot it. Use the float command to convert from string to value.

Next, we introduce [Program 7.2](#chapter7.xhtml_pro7_2), which uses the FROM_FILE keyword to output the shape.dat file needed to calculate the next arbitrary structure. shape.dat contains the number of dipoles, the coordinates of each dipole, and information about the material. First, specify the range of coordinates in xmin and xmax. The actual size is specified by effective radii in Line 31 of the ddscat.par file. The dipole spacing *d* is determined by the effective radii *a*[eff] and the number of dipoles from Equation (7.8). The shape of the structure is determined in Lines 25–36\. That is, a loop is turned from xmin to xmax in the *x*-, *y*-, and *z*-directions, and 1 is assigned to p[x,y,z] if the expression described in Line 28 applies (true), and 0 if it does not (false). Finally, the coordinates of p[x,y,z]=1 are output to a file. Rewriting Line 28, one can output a shape.dat file for any shape. [Program A.7](#chapter8.xhtml_proA_7) (ShapePlot) shown in the Appendix can be used to check if the conditions described in Lines 25–36 are the desired structure.

Page 203

# 8Appendix

DOI: [10.1201/9781003357674-8](https://doi.org/10.1201/9781003357674-8)

## 8.1 Program of surface plasmon resonance

## 8.2 Multilayer EMA calculation program

## 8.3 Optical response of a bisphere

## 8.4 Optical response of a truncated sphere

## 8.5 Program of RCWA

## 8.6 Program of FDTD

## 8.7 Visualize shapes (for DDSCAT)

Page 249

# Bibliography

1.  [1] M. Born and E. Wolf. Principles of Optics. Pergamon Press, Oxford, 1959\. [⏎](#chapter1.xhtml_b1refbib_1)
2.  [2] G. R. Fowles. Introduction to Modern Optics. Dover, New York, 1968\. [⏎](#chapter1.xhtml_b1refbib_2)
3.  [3] B. E. A. Saleh and M. C. Teich. Fundamentals of Photonics. Wiley, New York, 2007\. [⏎](#chapter1.xhtml_b1refbib_3)
4.  [4] D. S. Bethune. Optical harmonic generation and mixing in multilayer media: Analysis using optical transfer matrix techniques. J. Opt. Soc. Am. B, 6:910–916, 1989\. [⏎](#chapter1.xhtml_b1refbib_4)
5.  [5] D. S. Bethune. Optical harmonic generation and mixing in multilayer media: Extension of optical transfer matrix approach to include anisotropic materials. J. Opt. Soc. Am. B, 8:367–373, 1991\. [⏎](#chapter1.xhtml_b1refbib_5)
6.  [6] A. Poddubny, I. Iorsh, P. Belov, and Kivshar Y. Optical harmonic generation and mixing in multilayer media: Extension of optical transfer matrix approach to include anisotropic materials. Nat. Photon., 7:958–967, 2013\. [⏎](#chapter1.xhtml_b1refbib_6)
7.  [7] K.-H. Kim, Y.-S. No, S. Chang, J.-H. Choi, and H.-G. Park. Invisible hyperbolic metamaterial nanotube at visible frequency. Sci. Rep., 5:16027, 2015\. [⏎](#chapter1.xhtml_b1refbib_7)
8.  [8] C. F. Bohren and D. R. Huffman. Absorption and Scattering of Light by Small Particles. Wiley, New York, 1983\. [⏎](#chapter2.xhtml_b2refbib_8)
9.  [9] van de Hulst. Light Scattering by Small Particles. Dover, New York, 1957\. [⏎](#chapter2.xhtml_b2refbib_9)
10.  [10] J. A. Stratton. Electromagnetic Theory. McGraw-Hill, New York, 1941\. [⏎](#chapter2.xhtml_b2refbib_10)
11.  [11] A. E. Neeves and M. H. Birnboim. Composite structures for the enhancement of nonlinear-optical susceptibility. J. Opt. Soc. Am. B, 6:787–796, 1989\. [⏎](#chapter2.xhtml_b2refbib_11)
12.  [12] R. B. Johnson and R. W. Christy. Optical constants of the noble metals. Phys. Rev. B, 6:4370–4379, 1972\. [⏎](#chapter2.xhtml_b2refbib_12)
13.  [13] M. Kerker and E. Matijević. Scattering of electromagnetic waves from concentric infinite cylinders. J. Opt. Soc. Am., 51:506–508, 1961\. [⏎](#chapter3.xhtml_b3refbib_13)
14.  [14] Page 250M. M. Wind, J. Vliger, and D. Bedeaux. The polarizability of a truncated sphare on a substrate I. Physica A, 141A:33–57, 1987\. [⏎](#chapter4.xhtml_b4refbib_14)
15.  [15] T. Okamoto and Yamaguchi I. Optical absorption study of the surface plasmon resonance in gold nanoparticles immobilized onto a gold substrate by self-assembly techniqe. J. Phys. Chem. B, 107:10321–10324, 2003\. [⏎](#chapter4.xhtml_b4refbib_15)
16.  [16] R. Ruppin. Optical absorption of two spheres. J. Phys. Soc. Jpn., 58:1446–1451, 1989\. [⏎](#chapter4.xhtml_b4refbib_16)
17.  [17] G. Gupta, D. Tanaka, Y. Ito, D. Shibata, M. Shimojo, K. Furuya, K. Mitsui, and K. Kajikawa. Absorption spectroscopy of gold nanoisland films: Optical and structural characterization. Nanotechnology, 20:025703, 2009\. [⏎](#chapter4.xhtml_b4refbib_17)
18.  [18] G. Gupta, Y. Nakayama, K. Furuya, K. Mitsuishi, M. Shimojo, and K. Kajikawa. Cross-sectional transmission electron microscopy and optical characterization of gold nanoislands. Jpn. J. Appl. Phys., 48:080207, 2009\. [⏎](#chapter4.xhtml_b4refbib_18)
19.  [19] M. G. Moharam and T. K. Gaylord. Rigorous coupled-wave analysis of planar-grating diffraction. J. Opt. Soc. Am., 71:811–818, 1981\. [⏎](#chapter5.xhtml_b5refbib_19)
20.  [20] M. G. Moharam and T. K. Gaylord. Diffraction analysis of dielectric surface-relief gratings. J. Opt. Soc. Am., 72:1385–1392, 1982\. [⏎](#chapter5.xhtml_b5refbib_20)
21.  [21] M. G. Moharam and T. K. Gaylord. Rigorous coupled-wave analysis of grating diffraction– *E*-mode polarization and losses. J. Opt. Soc. Am., 73:451–455, 1983\. [⏎](#chapter5.xhtml_b5refbib_21)
22.  [22] M. G. Moharam and T. K. Gaylord. Rigorous coupled-wave analysis of metallic surface-relief gratings. J. Opt. Soc. Am. A, 3:1780–1787, 1986\. [⏎](#chapter5.xhtml_b5refbib_22)
23.  [23] L. Li and C. W. Haggans. Convergence of the coupled-wave method for metallic lamellar diffraction gratings. J. Opt. Soc. Am. A, 10:1184–1189, 1993\. [⏎](#chapter5.xhtml_b5refbib_23)
24.  [24] M. G. Moharam, E. B. Grann, and D. A. Pommet. Formulation for stable and efficient implementation of the rigorous coupled-wave analysis of binary grating. J. Opt. Soc. Am. A, 12:1068–1076, 1995\. [⏎](#chapter5.xhtml_b5refbib_24)
25.  [25] G. Granet and B. Guizal. Efficient implementation of the coupled-wave method for metallic lamellar gratings in tm polarization. J. Opt. Soc. Am. A, 13:1019–1023, 1996\. [⏎](#chapter5.xhtml_b5refbib_25)
26.  [26] P. Lalanne and G. M. Morris. Highly improved convergence of the coupled-wave method for tm polarization. J. Opt. Soc. Am. A, 13:779–784, 1996\. [⏎](#chapter5.xhtml_b5refbib_26)
27.  [27] Page 251L. Li. Formulation and comparison of two recursive matrix algorithms for modeling layered diffraction gratings. J. Opt. Soc. Am. A, 13:1024–1035, 1996\. [⏎](#chapter5.xhtml_b5refbib_27)
28.  [28] P. Lalanne. Improved formulation of the coupled-wave method for two-dimensional gratings. J. Opt. Soc. Am. A, 14:1592–1598, 1997\. [⏎](#chapter5.xhtml_b5refbib_28)
29.  [29] E. Popov, M. Nevière, B. Gralak, and G. Tayeb. Staircase approximation validity for arbitrary-shaped gratings. J. Opt. Soc. Am. A, 19:33–42, 2002. [⏎](#chapter5.xhtml_b5refbib_29)
30.  [30] M. Nevière and E. Popov. Light Propagation in Periodic Media. Marcel Dekker, New York, 2003\. [⏎](#chapter5.xhtml_b5refbib_30)
31.  [31] L. Li. Note on the S-matrix propagation algorithm. J. Opt. Soc. Am. A, 20:655–661, 2003\. [⏎](#chapter5.xhtml_b5refbib_31)
32.  [32] M. G. Moharam, D. A. Pommet, E. B. Grann, and T. K. Gaylord. Stable implementation of the rigorous coupled-wave analysis for surface-relief gratings: Enhanced transmittance matrix approach. J. Opt. Soc. Am. A, 12:1077–1086, 1995. [⏎](#chapter5.xhtml_b5refbib_32)
33.  [33] L. Li. Bremmer series, R-matrix propagation algorithm, and numerical modeling of diffraction gratings. J. Opt. Soc. Am. A, 11:2829–2836, 1994. [⏎](#chapter5.xhtml_b5refbib_33)
34.  [34] T. Vallius, J. Tervo, P. Vahimaa, and J. Turunen. Electromagnetic field computation in semiconductor laser resonators. J. Opt. Soc. Am. A, 23:906–911, 2006\. [⏎](#chapter5.xhtml_b5refbib_34)
35.  [35] L. Li. New formulation of the fourier modal method for crossed surface-relief gratings. J. Opt. Soc. Am. A, 14:2758–2767, 1997\. [⏎](#chapter5.xhtml_b5refbib_35)
36.  [36] K. S. Yee. Numerical solution of initial boundary value problems involving maxwell's equations in isotropic media. IEEE Trans. Antennas Propagat, 14:302–207, 1966.
37.  [37] A. Taflove and S. C. Hagness. Computational Electrodynamics: The Finite-Difference Time-Domain Method, 3rd ed. Artech House, Boston, 2005\. [⏎](#chapter6.xhtml_b6refbib_37)
38.  [38] M. Okoniewski, M. Mrozowski, and M. A. Stuchly. Simple treatment of multi-term dispersion in FDTD. IEEE Microwave Guided Wave Lett., 7:121–123, 1997\. [⏎](#chapter6.xhtml_b6refbib_38)
39.  [39] V. G. Padalka and I. N. Shklyarevskii. Determination of the microcharacteristics of silver and gold from the infrared optical constants and the conductivity at 82 and 295 k. Opt. Spectrosc., 11:285–288, 1961\. [⏎](#chapter6.xhtml_b6refbib_39)
40.  [40] J.-P. Berenger. A perfectly matched layer for the absorption of electromagnetic waves. J. Comput. Phys., 114:185–200, 1994\. [⏎](#chapter6.xhtml_b6refbib_40)
41.  [41] Page 252S. D. Gedney. An anisotropic PML absorbing media for the FDTD simulation for fields in lossy and dispersive media. Electromagnetics, 16:399–415, 1996\. [⏎](#chapter6.xhtml_b6refbib_41)
42.  [42] W. C. Chew and W. H. Weedon. A 3D perfectly matched medium from modified Maxwell's equations with stretched coordinates. Microwave Opt. Tech. Lett., 7:599–604, 1994\. [⏎](#chapter6.xhtml_b6refbib_42)
43.  [43] S. D. Gedney. An anisotropic perfectly matched layer-absorbing medium for truncation of FDTD lattices. IEEE Trans. Antennas and Propagation, 44:1630–1639, 1996\. [⏎](#chapter6.xhtml_b6refbib_43)
44.  [44] J. A. Roden and S. D. Gedney. Convolution PML (CPML): An efficient FDTD implementation of the CFS-PML for arbitrary media. Microwave Opt. Tech. Lett., 27:334–339, 2000\. [⏎](#chapter6.xhtml_b6refbib_44)
45.  [45] M. Kuzuoglu and R. Mittra. Frequency dependence of the constitutive parameters of causal perfectly matched anisotropic absorbers. IEEE Microwave Guided Wave Lett., 6:447–449, 1996\. [⏎](#chapter6.xhtml_b6refbib_45)
46.  [46] S. D. Gedney. CIntroduction to the Finite-Difference Time-Domain (FDTD) Method for Electromagnetics. Mprgan & Claypool, 2011\. [⏎](#chapter6.xhtml_b6refbib_46)
47.  [47] L. Zhang and T. Seideman. Rigorous formulation of oblique incidence scattering from dispersive media. Phys. Rev. B, 82:155117, 2010\. [⏎](#chapter6.xhtml_b6refbib_47)
48.  [48] Y.-N. Jiang, D.-B. Ge, and S.-J. Ding. Analysis of TF-SF boundary for 2D-FDTD with plane P-wave propagation in layered dispersive and lossy media. Prog. Electromagn. Res., 83:157–172, 2008\. [⏎](#chapter6.xhtml_b6refbib_48)
49.  [49] I. R. Çapoğlu and G. S. Smith. A total-field/scattered-field plane-wave source for the FDTD analysis of layered media. IEEE Tran. Anttenas Propag., 56:158–169, 2008\. [⏎](#chapter6.xhtml_b6refbib_49)
50.  [50] F. Yang, J. Chen, R. Qiang, and A. Elsherbeni. A simple and efficient FDTD/PBC algorithm for scattering analysis of periodic structures. Radio Sci., 42:RS4004, 2007\. [⏎](#chapter6.xhtml_b6refbib_50)
51.  [51] P. Harms, R. Mittra, and W. Ko. Implementation of the periodic boundary condition in the finite-difference time domain algorithm for FSS structures. IEEE Trans. Antennas Propag., 42:1317–1324, 1994\. [⏎](#chapter6.xhtml_b6refbib_51)
52.  [52] J. A. Roden, S. D. Gedney, M. P. Kesler, J. G. Maloney, and P. H. Harms. Time-domain analysis of periodic structures at oblique incidence: Orthogonal and nonorthogonal FDTD implementations. IEEE Trans. Microwave Theory Tech., 46:420–427, 1998\. [⏎](#chapter6.xhtml_b6refbib_52)
53.  [53] A. Aminian and Y. Rahmat-Samii. Spectral FDTD: A novel computational technique for the analysis of periodic structures. Proc. IEEE Antennas Propag. Soc. Symp., 3:3139–3142, 2004\. [⏎](#chapter6.xhtml_b6refbib_53)
54.  [54] Page 253D. Schurig. Off-normal incidence simulations of metamaterials using FDTD. Int. J. Numer. Model., 19:215–228, 2006\. [⏎](#chapter6.xhtml_b6refbib_54)
55.  [55] K. Umashankar and A. Taflove. A novel method to analyze electromagnetic scattering of complex objects. IEEE Trans. Electromagn. Compa., EMC-24:397–405, 1982\. [⏎](#chapter6.xhtml_b6refbib_55)
56.  [56] P. W. Zhai, C. H. Li, G. W. Kattawar, and P. Yang. FDTD far-field scattering amplitudes: Comparison of surface and volume integration methods. J. Quant. Spectrosc. Radiat. Transfer, 106:590–594, 2007\. [⏎](#chapter6.xhtml_b6refbib_56)
57.  [57] R. J. Luebbers, K. S. Kunz, M. Shneider, and F. Hunsberger. A finite-difference time-domain near zone to far zone transformation. IEEE Trans. Antennas Propagat., 39:429–433, 1991\. [⏎](#chapter6.xhtml_b6refbib_57)
58.  [58] D. J. Robinson and J. B. Schneider. On the use of the geometric mean in FDTD near-to-far-field transformations. IEEE Trans. Antennas Propagat., 55:3204–3211, 2007\. [⏎](#chapter6.xhtml_b6refbib_58)
59.  [59] S. A. Maier. Plasmonics: Fundamentals and Applications. Springer, New York, 2007\. [⏎](#chapter6.xhtml_b6refbib_59)
60.  [60] A. H. Nuttall. Some windows with very good sidelobe behavior. IEEE Trans. Acoust. Speech Signal Process., ASSP-29:84–91, 1981\. [⏎](#chapter6.xhtml_b6refbib_60)
61.  [61] B. T. Draine and P. J. Flatau. Discrete-dipole approximation for scattering calculations. J. Opt. Soc. Am. A, 11:1491–1499, 1994.
62.  [62] M. A. Yurkin, V. P. Maltsevb, and A. G. Hoekstra. The discrete dipole approximation for simulation of light scattering by particles much larger than the wavelength. J. Quantitive Specroscopy & Radiative Transfer, 106:546–557, 2007.
63.  [63] B. T. Draine and J. Goodman. Beyond clausius-mossotti: Wave propagation on a polarizable point lattice and the discrete dipole approximation. Astrophys. J., 405:685–697, 1993.Page 254 [⏎](#chapter7.xhtml_b7refbib_63)

Page 255

# Index

*   absorption cross-section [37](#chapter2.xhtml_p37), [40](#chapter2.xhtml_p40), [179](#chapter6.xhtml_p179)
*   absorption efficiency [37](#chapter2.xhtml_p37), [56](#chapter3.xhtml_p56)
*   ADE method [131](#chapter6.xhtml_p131)
*   auxiliary diffraction equation [132](#chapter6.xhtml_p132)
*   auxiliary diffraction equation method [131](#chapter6.xhtml_p131)

*   Berreman vector [25](#chapter1.xhtml_p25)
*   biaxial medium [21](#chapter1.xhtml_p21)
*   bisphere [75](#chapter4.xhtml_p75)
*   Brewstar's angle [8](#chapter1.xhtml_p8)

*   central difference [120](#chapter6.xhtml_p120)
*   CFS-PML [145](#chapter6.xhtml_p145)
*   cigar-shaped [65](#chapter4.xhtml_p65)
*   circular polarization efficiency factor [198](#chapter7.xhtml_p198)
*   Clausius–Mossotti relation [197](#chapter7.xhtml_p197)
*   Complex Frequency Shifted PML [145](#chapter6.xhtml_p145)
*   conical diffraction [103](#chapter5.xhtml_p103)
*   contravariant vector [111](#chapter5.xhtml_p111)
*   core-shell [39](#chapter2.xhtml_p39), [60](#chapter3.xhtml_p60), [69](#chapter4.xhtml_p69)
*   Courant condition [125](#chapter6.xhtml_p125)
*   covariant vector [111](#chapter5.xhtml_p111)
*   critical angle [9](#chapter1.xhtml_p9)

*   damping harmonic oscillation [182](#chapter6.xhtml_p182)
*   DDA [195](#chapter7.xhtml_p195)
*   DDSCAT [195](#chapter7.xhtml_p195)
*   depolarization field coefficient [65](#chapter4.xhtml_p65)
*   diffraction order [83](#chapter5.xhtml_p83)
*   dipole mode [189](#chapter6.xhtml_p189)
*   dispersion relation [2](#chapter1.xhtml_p2)

*   E-cell [125](#chapter6.xhtml_p125)
*   Eccentricity [66](#chapter4.xhtml_p66)
*   effective medium approximation [26](#chapter1.xhtml_p26)
*   efficiency [37](#chapter2.xhtml_p37)
*   eigen propagation modes [21](#chapter1.xhtml_p21)
*   electric current source [170](#chapter6.xhtml_p170)
*   electrical dipole [151](#chapter6.xhtml_p151)
*   ENZ medium [134](#chapter6.xhtml_p134)
*   evanescent light [10](#chapter1.xhtml_p10)
*   evanescent wave [85](#chapter5.xhtml_p85)
*   extinction cross-section [37](#chapter2.xhtml_p37), [49](#chapter2.xhtml_p49), [180](#chapter6.xhtml_p180)
*   extinction efficiency [37](#chapter2.xhtml_p37), [56](#chapter3.xhtml_p56)
*   extraordinary light [21](#chapter1.xhtml_p21)
*   extraordinary principal refractive index [21](#chapter1.xhtml_p21)
*   extraordinary refractive index [21](#chapter1.xhtml_p21)

*   Gaussian pulse [168](#chapter6.xhtml_p168)
*   grid dispersion [159](#chapter6.xhtml_p159)
*   grating constant [83](#chapter5.xhtml_p83)

*   H-cell [125](#chapter6.xhtml_p125)
*   HMM [26](#chapter1.xhtml_p26)
*   hyperbolic metamaterial [26](#chapter1.xhtml_p26)

*   intensity [3](#chapter1.xhtml_p3)
*   interface S matrix [94](#chapter5.xhtml_p94)
*   interface T matrix [94](#chapter5.xhtml_p94)

*   Laurent's rule [90](#chapter5.xhtml_p90)
*   layer S matrix [94](#chapter5.xhtml_p94)
*   local field [195](#chapter7.xhtml_p195)
*   localized surface plasmon resonance [36](#chapter2.xhtml_p36)
*   long wavelength approximation [36](#chapter2.xhtml_p36)

*   magnetic current source [170](#chapter6.xhtml_p170)
*   Mie theory [36](#chapter2.xhtml_p36)
*   module [41](#chapter2.xhtml_p41)

*   numerical dispersion [159](#chapter6.xhtml_p159)
*   Nuttall window [189](#chapter6.xhtml_p189)

*   octupole mode [192](#chapter6.xhtml_p192)
*   ordinary index [21](#chapter1.xhtml_p21)
*   ordinary light [21](#chapter1.xhtml_p21)

*   p-polarization [3](#chapter1.xhtml_p3)
*   pancake-shaped [65](#chapter4.xhtml_p65), [68](#chapter4.xhtml_p68)
*   PEC [127](#chapter6.xhtml_p127)
*   penetration depth [11](#chapter1.xhtml_p11)
*   Page 256perfect electric conductor [127](#chapter6.xhtml_p127)
*   perfect magnetic conductor [127](#chapter6.xhtml_p127)
*   phase lag efficiency [198](#chapter7.xhtml_p198)
*   piecewise linear recursive convolution method [131](#chapter6.xhtml_p131)
*   PLRC method [131](#chapter6.xhtml_p131)
*   PMC [129](#chapter6.xhtml_p129)
*   polarizability [36](#chapter2.xhtml_p36), [65](#chapter4.xhtml_p65)
*   polarization [2](#chapter1.xhtml_p2)
*   polarization efficiency factor [198](#chapter7.xhtml_p198)
*   Poynting vector [2](#chapter1.xhtml_p2)

*   quadrupole mode [191](#chapter6.xhtml_p191)
*   quasi-static approximation [36](#chapter2.xhtml_p36)

*   R matrix [93](#chapter5.xhtml_p93)
*   RC method [131](#chapter6.xhtml_p131)
*   reactance matrix [93](#chapter5.xhtml_p93)
*   recursive convolution method [131](#chapter6.xhtml_p131)
*   reflection coefficient [4](#chapter1.xhtml_p4)
*   reflection diffraction efficiency [100](#chapter5.xhtml_p100)
*   reflectivity [5](#chapter1.xhtml_p5)
*   resonance angle [20](#chapter1.xhtml_p20)
*   Riccati Bessel function [41](#chapter2.xhtml_p41), [49](#chapter2.xhtml_p49)
*   rotating ellipsoids [65](#chapter4.xhtml_p65)

*   s-polarization [3](#chapter1.xhtml_p3)
*   scattering cross-section [37](#chapter2.xhtml_p37), [40](#chapter2.xhtml_p40)
*   scattering efficiency [37](#chapter2.xhtml_p37), [56](#chapter3.xhtml_p56)
*   sextupole mode [191](#chapter6.xhtml_p191)
*   Sin–Cosine method [169](#chapter6.xhtml_p169)
*   size parameter [38](#chapter2.xhtml_p38), [40](#chapter2.xhtml_p40), [56](#chapter3.xhtml_p56)
*   Snell's law [3](#chapter1.xhtml_p3)
*   Spectral FDTD method [169](#chapter6.xhtml_p169)
*   Split–Field method [169](#chapter6.xhtml_p169)
*   Stretched–Coordinate Formulation [144](#chapter6.xhtml_p144)
*   surface integration method [170](#chapter6.xhtml_p170)
*   surface plasmon resonance [20](#chapter1.xhtml_p20)

*   T matrix [92](#chapter5.xhtml_p92)
*   T matrix method [92](#chapter5.xhtml_p92)
*   TE polarization [3](#chapter1.xhtml_p3)
*   TM polarization [3](#chapter1.xhtml_p3)
*   Toeplitz matrix [85](#chapter5.xhtml_p85)
*   total reflection [10](#chapter1.xhtml_p10)
*   transfer matrix [16](#chapter1.xhtml_p16), [24](#chapter1.xhtml_p24)
*   transmission coefficient [4](#chapter1.xhtml_p4)
*   transmission diffraction efficiency [100](#chapter5.xhtml_p100)
*   transmittance [5](#chapter1.xhtml_p5)
*   truncated sphere [77](#chapter4.xhtml_p77)

*   uniaxial medium [21](#chapter1.xhtml_p21)
*   Uniaxial PML [144](#chapter6.xhtml_p144)
*   UPML [144](#chapter6.xhtml_p144)

*   vacuum impedance [2](#chapter1.xhtml_p2)
*   volume integral method [170](#chapter6.xhtml_p170)

*   window function [189](#chapter6.xhtml_p189)

*   Yee grid [119](#chapter6.xhtml_p119)