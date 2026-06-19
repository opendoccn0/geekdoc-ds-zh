![](assets/cover.png)

![](assets/cover.png)

# Python for Geospatial Data Analysis

by Bonny P. McClain

Copyright © 2022 Grapheme Consulting, Inc. All rights reserved.

Printed in the United States of America.

Published by O’Reilly Media, Inc. , 1005 Gravenstein Highway North, Sebastopol, CA 95472.

O’Reilly books may be purchased for educational, business, or sales promotional use. Online editions are also available for most titles ([http://oreilly.com](http://oreilly.com)). For more information, contact our corporate/institutional sales department: 800-998-9938 or corporate@oreilly.com .

*   Editors: Michelle Smith and Sarah Grey
*   Production Editor: Kate Galloway
*   Interior Designer: David Futato
*   Cover Designer: Karen Montgomery
*   Illustrator: Kate Dullea

*   May 2022: First Edition

# Revision History for the Early Release

*   2021-08-25: First Release
*   2021-11-11: Second Release
*   2021-11-16: Third Release
*   2022-03-23: Fourth Release
*   2022-05-20: Fifth Release
*   2022-06-17: Sixth Release
*   2022-08-26: Seventh Release

See [http://oreilly.com/catalog/errata.csp?isbn=9781098104795](http://oreilly.com/catalog/errata.csp?isbn=9781098104795) for release details.

The O’Reilly logo is a registered trademark of O’Reilly Media, Inc. *Python for Geospatial Data Analysis*, the cover image, and related trade dress are trademarks of O’Reilly Media, Inc.

The views expressed in this work are those of the author, and do not represent the publisher’s views. While the publisher and the author have used good faith efforts to ensure that the information and instructions contained in this work are accurate, the publisher and the author disclaim all responsibility for errors or omissions, including without limitation responsibility for damages resulting from the use of or reliance on this work. Use of the information and instructions contained in this work is at your own risk. If any code samples or other technology this work contains or describes is subject to open source licenses or the intellectual property rights of others, it is your responsibility to ensure that your use thereof complies with such licenses and/or rights.

978-1-098-10472-6

# Chapter 1\. Introduction to Geospatial Analytics

Are you a geographer, geologist, or computer scientist? Impressive if you answered yes, but I am a spatial data analyst. In a nutshell, I am interested in exploring data and integrating location. Now that access to location data and geospatial datasets is fairly ubiquitous, most of us are becoming data curious regardless of professional title or area of study. Appreciating the *where* in our analyses introduces a new dimension of comprehending the impact of a wider variety of features on a particular observation or outcome. I spend a lot of professional time examining public health data and large open source datasets in healthcare. Once you become familiar with geocoding and spatial files, not only can you curate insights across multiple domains but you will also be able to target areas where profound gaps exist.

This is also the age of citizen scientists. The accessibility of open source tools and massive open online courses (MOOCs) empowers a broader range of not only professionals but also the data curious. Perhaps you have a hobby or interest in a certain species of bird and would like to access spatial data to learn about their habitats. Where are they nesting? Where are they traveling from and to? Which habitats support the most species and how is this changing over time? You might be able to create maps of your sightings or other variables of interest. We’ll explore this idea a little later when we generate a data question to explore.

Meanwhile, if you are interested in a citizen scientist project look no further than the New York Public Library (NYPL) Map Warper project. As you might imagine, NYPL has a vast amount of historical maps. The challenge is to correct the errors in outdated survey technology by searching for modern matching *ground control points* (GCPs) and warp the image accordingly. This is known as *map rectification*.

The [NYPL Map Warper](http://maps.nypl.org/warper) (shown in [Figure 1-1](#ch01.xhtml_fig_1_map_of_manhattan_from_1870)) is a tool for *rectifying* (digitally aligning) historical maps from the NYPL’s collections to match today’s precise maps. Visitors can browse already rectified maps or assist the NYPL by aligning a map. Everyone is welcome to participate!

![Map of Manhattan from 1870](assets/untitled_080275_01.png)

###### Figure 1-1\. Map of Manhattan from 1870

I have used rectified maps to explore development over time in different cities or to accurately reimagine a historical location. How do investments in infrastructure and industrial development impact neighborhoods over time, for example? [Figure 1-2](#ch01.xhtml_fig_2_rectified_contemporary_manhattan_map) shows a rectified map.

![Rectified contemporary Manhattan map](assets/untitled_080275_02.png)

###### Figure 1-2\. Rectified contemporary Manhattan map

There are many opportunities for professionals across multiple industries to include location intelligence in their analytics. Location intelligence describes actionable information derived from exploring geospatial relationships when formulating data questions and evaluating hypotheses. Open source tools are welcoming new end-users, and what we need is a lexicon applicable to a myriad of diverse interests, resources, and learning pedigrees. Yes, enterprise solutions are powerful, but many have limited access to subscription-based applications and tools. There are a variety of options in geographic information systems (GIS) software with pros and cons associated with all of them. I will mention a few when they come up, but although I have access to ArcGIS and QGIS (Quantum GIS), I like to give QGIS the main stage. It is truly open source, meaning that you don’t need different levels of licensing for access to all of the available tools. Since this book is intended for a wide level of interests, I want you to be able to explore all of the tools. In my professional work, yes I will move between both ArcGIS and QGIS -- mainly for access to the abundant catalog of GIS datasets in ArcGIS online. I did have to learn the hard way when geocoding in ArcGIS. ArcGIS uses a credit system, and it was easy for me to unknowingly get on the wrong end of it. I didn’t realize that the paid service kicked in fairly automatically when I uploaded a CSV file with location data. QGIS, on the other hand, offers two options we will explore later -- both free.

The polygons on the map in [Figure 1-3](#ch01.xhtml_fig_3_race_and_diversity_arcgis) are different colors corresponding to racial categories. What might we determine about these clusters if we also examine other attributes? Let’s sit with these questions for a while. I will give you a hint: the devil is in the details, or should I say, is in the *layers*. The polygons are shaded based on areas where a certain race is the majority population. This is a good place to introduce the expression *defaults should not be the endpoints*. A deeper understanding of GIS will allow you to move away from default settings and create unique and deeper insights.

![Race and diversity ArcGIS ](assets/untitled_080275_03.png)

###### Figure 1-3\. Race and diversity (ArcGIS)

Spatial Data Analysis 101 tells us that any analysis requires a defined question. Once you formulate the question you can discover whether there is data that will help you answer or address the hypothesis. I don’t mean cherry-picked data, but all of the data imperative to shape a hypothesis or generate an insight. Should race be treated like a poor biologic proxy for something else or as a social or political construct? We need to understand the variables we have gathered to be able to curate empathy, reveal policy gaps, or address unmet health needs. We may need to reformulate our question if faced with missing data or resources we are unable to access.

When you become familiar with Census data you begin to understand the heavy lifting race has been asked to accomplish. The ability to now examine data on place (housing, employment, transportation, and education to name a few) illuminates the role of spatial data and launched my integration of geospatial applications like ArcGIS and QGIS into my talks about poverty, racial inequity, structural determinants of health, and a wide variety of new questions continuing to emerge. When you rely on spreadsheets or tables of data, I would argue in the absence of spatial considerations you might be missing out on critical insights. Static metrics like where a road might be located, or the coordinates of a specific event, or dynamic measures like the spread of an infectious disease become more powerful when integrated with location intelligence.

A problem uniquely solved by spatial analysis examines the relationships between features identified within a geographic boundary. For example, non-geographic data describes how values are distributed--and we can rely on descriptive statistics. But what if we are curious about the impact spatial relationships might have on these values?

At first glance we can appreciate county level race variables from the American Community Survey. We can see clusters of categorical variables, but do we know anything else? These are predominant categories in each region, but what else might we want to know? This is where geospatial data becomes so valuable.

###### Note

The annual [American Community Survey](https://www.census.gov/programs-surveys/acs) (ACS) replaced the long form of the decennial census appearing in 2005 and contains a wide variety of questions to identify shifting demographics for gathering information about local communities.

What if we think a little more outside the box? This map you see in [Figure 1-4](#ch01.xhtml_fig_4_risk_index_summer_meals_arcgis) was created as an exploration of populations where an unexpected emergency would exceed the financial wherewithal of a family. The red squares now tell us that these are the families at the most risk, and bigger squares reflect a larger number of households. To demonstrate the value of geospatial analysis, the green squares are the sites for the summer meal sites in 2020 during the global pandemic. The summer meal sites are part of the Summer Food Service Program (SFSP) serving free meals to low-income children when school is not in session at approved locations.

![Risk Index Summer Meals ArcGIS ](assets/untitled_080275_04.png)

###### Figure 1-4\. Risk Index Summer Meals (ArcGIS)

Open source resources like the Census API yield demographic data accessible for retrieval with a few lines of code in Python. If you aren’t familiar with API, it stands for *application programming interface*, a computer interface enabling data transmission between software products. The beauty is in the interface part. The Census API is a wrapper for the United States Census. You can now pull specific data from the annual ACS and the census without downloading entire humongous files of data. Geographies are also captured in census data either at the census website or downloadable from [IPUMS](http://www.ipums.org), formally known as Integrated Public Use Microdata Series. The beauty of IPUMS includes person-level data, the harmonization of variables across surveys and the ability to easily download raw data files.

###### Note

From the IPUMS website:

*IPUMS provides census and survey data from around the world integrated across time and space. IPUMS integration and documentation makes it easy to study change, conduct comparative research, merge information across data types, and analyze individuals within family and community context. Data and services are available free of charge.*

In my evolution as a data analyst, I began to realize I had bigger and more complex questions to consider, and I needed more resources. With an eye towards working with Census data, I enrolled in an online executive education course in applied analytics sponsored by Columbia School of Engineering. I had worked in the R programming language, so was a bit nervous when I realized the entire course would be taught in Python. I made it through but remember feeling a little whiplashed. After months of completing assignments and a capstone project, I wasn’t sure how to apply these facts to emerging tasks at hand. I learned a lot in the following months that I wish I had been taught in parallel to learning how to code. What are some real-world examples of recursive iteration? Which functions will simplify my work as I wrestle with large datasets? I work independently and was hoping for a solid workflow to guide me through my tasks. My data analytics company is small -- an *n* of 1 to be accurate. The buck starts and stops on my desk.

What I hope to share here is not the complete coding paradigm of Python. But by learning how to write actionable code either within a notebook or a console within QGIS, we can learn by doing. The book contains simple examples, and we will be exploring these concepts in more detail as we move through the chapters. Graphics in earlier chapters are included to familiarize you with how these maps or relationships may be rendered. Later chapters explore the code and platforms empowering Python as a resource for answering geospatial questions.

When formulating a data question, I like to refer to Tobler’s First Law of Geography. For example, examining access to public transportation at the community level, understanding how transportation and commute times impact neighborhood home values outside of New York City are important considerations.

> Everything is related to everything else, but near things are more related than distant things.
> 
> Waldo Tobler’s First Law of Geography

The homes within a certain buffer region of Manhattan are likely to share a wider variety of attributes when compared to outer more distant regions. The ability to map the areas and focus on home values within a certain radius might be confirmatory.

Geospatial data is being collected everywhere. Dynamic sensors with temporal metrics are generating massive amounts of data often being made available to the public. Using open source solutions optimized for geospatial projects is my primary goal. Python is the missing piece for flexibility in manipulating data in both open source and proprietary systems. It is fairly easy to learn, and has a variety of libraries to pivot and reshape tables, merge data, and generate plots either inside or outside of a desktop environment.

Integrating Python into spatial analysis, whether running code in Jupyter notebooks or relying on open source tools like QGIS with the hosted python plug-in, is the focus of this book.

As data visualization continues to become more relevant, think about the most familiar graphics: Maps. Our level of comfort in viewing maps belies the complexity of layers of information, interactivity of multiple datasets, and even how we communicate findings. Accessibility to open source data and platforms extends spatial data science to not only professionals but to hobbyists and individual analysts. But we also need to exercise caution. Familiarity isn’t the same as accuracy or competency.

Open source platforms like [OpenStreetMap](http://openstreetmap.org) allow us to zoom into a level of detail, revealing structures in the landscape, and add attributes to our analysis. There are Python packages like OSMnx that allow OpenStreetMap downloads into a Jupyter Notebook independent of a specific application or tool (see nearby Note for more).

[OSMnx](https://github.com/gboeing/osmnx) is a Python package that lets you download spatial data from OpenStreetMap and model, project, visualize, and analyze real-world street networks. You can download and model walkable, drivable, or bikeable urban networks with a single line of Python code, and then easily analyze and visualize them. You can just as easily download and work with other infrastructure types, amenities/points of interest, building footprints, elevation data, street bearings/orientations, and speed/travel time.

# Conceptual Framework for Spatial Data Science

Planet earth is not perfectly spherical. That makes sense when you think of the chemical nature of the planet, and how the centrifugal force caused by spinning in space would tend to push out the middle, resulting in an oblate spheroid shape. Technically the shape of the earth is an ellipsoid, the circumference around the poles is shorter than the circumference around the equator, almost like the planet has been squished from top to bottom. When we attempt to map the surface, we take a geographic coordinate system and translate it into a projected coordinate system -- for a flat map. The establishment of a *graticule*, the latitude and longitude lines framework of a map, is expedited by QGIS and other GIS applications. Coordinate systems attempt to render the location data in meaningful ways that are close to a single source of truth. These different projections are called *conic*, *azimuthal*, and *cylindrical*. Each one leaves a distortion that must be dealt with. Depending on the chosen coordinate system, we might have distortions in area, distance, direction, and size. You will be glad to know that we don’t need to wrestle with these compromises alone -- software manages much of the complicated math. [Figure 1-5](#ch01.xhtml_fig_5_geographic_coordinate_system) shows a geographic coordinate system.

![Geographic coordinate system.](assets/untitled_080275_05.png)

###### Figure 1-5\. Geographic coordinate system.

If you use OpenStreetMap or Google Maps you will be familiar with the Web Mercator coordinate system. Familiarity with variations of these maps will allow you to select the optimal projection as compromises will need to be made. For example, in my work in population health, it is critical that area is maintained on projections. If I’m mapping percentages or raw numbers on a map, and I want to be as impartial as possible, making a small place look too large compared to other places, there’s an inherent bias there that affects my interpretation of that map. I’m going to do my best to look at the projection’s weaknesses and its strengths and say, “I’m going to choose one that maintains area.”

Maps that maintain area are called *equal area projections*. Later chapters discuss this in more detail. I will review QGIS and ArcMap and show how they convert projections for the best cartographic results. Because the earth is not a perfect sphere, we do have to make compromises and accept a little bit of distortion. But if we ensure that the measures most relevant to our visualization are captured in the coordinate system we select, we are most of the way there. Naturally we would like our values to closely match the actual values in the real world. The reality of a “where” question in an interesting dataset is often the impetus for visual communication. For example, spatial phenomena are often iterative instead of linear. Perhaps you are intrigued by an extent or scale of a systematic geography. Where do you begin? The whole world won’t fit on a piece of paper or a computer screen--at least not in a visibly available manner for interpretation.

The error or deviation from the accuracy of a globe (remember we are trying to represent the ellipsoid geometry on a flat surface) is typically measured by the Goldberg-Gott error score. The most recent attempt at minimizing the error was researched by J. RIchard Gott and colleagues. For reference the popular Mercator projection ([Figure 1-7](#ch01.xhtml_fig_7_mercator_projection)) has an error score of 8.296 while the Winkel Tripel comes in at 4.563\. The lower score reflects fewer errors or compromises in the rendering of the flat map. The new J.Richard Gott map (0.881) has the lowest error score to date when compared to a globe (0.0).

![Equal area projections](assets/untitled_080275_06.png)

###### Figure 1-6\. Equal area projections

[Figure 1-6](#ch01.xhtml_fig_6_equal_area_projections) shows a few projections, and you can see the impact on our visualization. If you view Greenland in all of these equal-area projections, you can see that it remains the appropriate scale.

Mercator projection maps, on the other hand, like the one shown in [Figure 1-7](#ch01.xhtml_fig_7_mercator_projection), distort in the area near the poles. We can demonstrate the differences in the maps we create based on which projection we select. This will be evident when we make our selection of coordinate systems in later chapters.

![Mercator projection.](assets/untitled_080275_07.png)

###### Figure 1-7\. Mercator projection

Now that you have been introduced to broad objectives of spatial data analysis, consider challenges facing local communities all the way up to the societal and global level. Think environment, healthcare, biology, geography, economics, history, engineering, local government, urban planning, and supply chain management, for example. Even issues such as access to healthcare, environmental regulation, community planning, and transportation that seem local or regional cross physical and political boundaries, ecological regions, municipalities, and watersheds and possess a spatial component. Since maps are one of the first appreciations we have of data visualization, it makes sense that after interrogating our data we might become curious about location.

Geographic Information Systems (GIS) continuously analyze data and provide real-time insights across a wide variety of industries. Although there may be similarities between spatial and non-spatial analyses, spatial statistics are developed specifically for use with geographic data. Both are associated with geographic features but spatial statistics look specifically at geocoded geographical spatial data. For example, when imagining airport data there are non-spatial statistics for variables such as region or use (military, civilian/public) or on-time arrivals and departures as well as spatial components for analysis (elevation and geographical coordinates). Unlike traditional non-spatial statistical methods, they incorporate space (proximity, area, connectivity, and/or other spatial relationships) directly into their mathematics. Additionally, for those tools written with Python, the source code is available to encourage you to learn from, modify, extend, and/or share these and other analysis tools with others.These complex problems are spatial. Where are these problems occurring and how can we plan for better outcomes in the future?

###### Note

As already mentioned, I prefer describing what I do as *location intelligence*. It makes sense and is much clearer than saying you work in GIS. Why identify an analysis by the tools? Much better to focus on the outcomes.

The idea of *spatial thinking*, in terms of proximity, overlap containment, adjacency, and the ways of measuring geographic space and the relationship of features and phenomena to one another. This is what we can learn with an introduction to spatial literacy. *Spatial literacy* begins with content knowledge and an understanding of systems and how they interact with the sphere of human influence. The Aspen Global Change Institute (AGCI) identifies six systems of the earth:

1.  Atmosphere

2.  Cryosphere

3.  Hydrosphere

4.  Biosphere

5.  Geosphere

6.  Anthroposphere

The anthroposphere refers to human presence on earth. Geospatial data allows us to comprehend the interconnectivity of all of these systems, and we have *big data* -- lots of data -- accessible for well-formulated data questions.

You don’t have to become an expert to retain important skills for bigger questions. If you understand at a fundamental level how things work in geospatial data and technology, you are already on your way to more complex ideas. You will learn to formulate a data question and be ready to determine actionable steps to move toward developing your novel application or solution.

Geospatial problems are complex and change over space and over time and increasingly affect our everyday lives. Look no further than current headlines to find examples of challenges we face in the years to come: racial inequity, climate change, structural determinants of health, criminal justice, safe drinking water, sustainable agriculture practices, ocean acidification, poverty, species endangerment and extinction, and economic strife -- to name a few. How does an individual’s location influence their health, well being, or economic opportunity? Questions like these can be examined utilizing GIS by showing patterns between diffusion rates of disease, distance to nearest hospital, roadways, waterways, tree cover and city walkability.

# Places as Objects (Points, Lines, and Polygons)

We will dig deeper into how to explore vector data in Python, but first I need to introduce a few concepts that will be useful as we move through the book. *Vector* data is explained by points, lines, and polygons. We will use Python scripts and QGIS integrations to load datasets into a map and examine the structure of vector data. Later chapters will also teach how to customize maps with colors and symbols to improve clarity and accuracy.

In the ArcGIS rendering of Central Park and surrounding buildings we can see the geometry represented as polygons. Additional information about the features might reveal the type of structure, year built, architectural dimensions, and other attributes accessible in an attribute table. The geometry of a feature determines how it is rendered -- either as a point, line, or polygon.

Coverage, shapefiles, and geodatabases are an evolution of ESRI products denoting different generations of their file formats. I won’t spend a lot of time discussing the different formats but you may see data files designated as shapefiles (*.shp*) or geodatabase (*.gdb*), so it is good to know their advantages and disadvantages. Compare the file formats of word-processing programs like Microsoft Word to a simple text file. The content (the words on the page) may be the same but the complexity and sophistication is certainly less in the text file. Same thing with the different GIS file formats. Although the content is the same, the elements of functionality are different. If you wanted to share a piece of writing, why would you choose a text file? What if you wanted the document to be read by everyone regardless of software, or what if you wanted ease of portability or a smaller storage format? GIS format files vary in functionality -- shape files do not have a topological or spatial layer, whereas with a geodatabase such a layer is optional. They also vary in simplicity, redundancy, error detection, and storage size. You may not have a choice when working with a dataset that has location data, so it is important to know what is available and what you can say geographically.

[Figure 1-8](#ch01.xhtml_fig_8_building_types_in_nyc) shows types of buildings in New York City. If you have worked with Census geographic data you are likely familiar with TIGER/Line extracts, or shapefiles. They are grouped as a set with digital files (vector coordinates with a *.shp* extension), an index (*.shx* extension), and dBASE attribute data (*.dbf* extension). There is always talk of their slow disappearance, but because they are prevalent in open source and proprietary systems, they aren’t going away any time soon.

![Building types in NYC](assets/untitled_080275_08.png)

###### Figure 1-8\. Building types in NYC

Geographical systems can work with many types of data. Vector data is what we are referring to when we think of points, lines, or polygons (like a shapefile, for example) and LIDAR (light detection and ranging) surveys. When examining a GIS environment like a landscape, for example, everything within the range of your vision is a feature when rendered in an application like QGIS. Details about the features are captured as attributes.

When location data appears in a spreadsheet, the columns for latitude and longitude create a point. The air quality spreadsheet shown in [Figure 1-9](#ch01.xhtml_fig_9_) has geographic (*latitude* and *longitude*) and non-geographic data (air quality measurement in the *value* column), allowing a GIS application to add information associated with a particular geographic location. A point feature has an X, Y, and (optionally) Z value. The most familiar coordinate projection system is longitude and latitude. You can be dropped anywhere in the world, and if you provide your longitude (X) and latitude (Y), your location is known -- that’s precisely what we mean by a *point* attribute. This coordinate accurately describes where a particular place is on the earth’s surface. Point attributes can be quantitative or qualitative descriptions.

![](assets/untitled_080275_09.png)

###### Figure 1-9\.  

*Raster* data, such as that shown in [Figure 1-10](#ch01.xhtml_fig_10_example_of_raster_data_qgis), is digital data displayed as a pixelated image, with each pixel corresponding to a specific geographical location. In vector data, instead of a matrix of pixelated data we have points and lines. Both of these types of data will be easier to visualize once we being working with actual data.

![Example of raster data QGIS ](assets/untitled_080275_10.png)

###### Figure 1-10\. Example of raster data (QGIS)

# Evaluating and Selecting Data

There are many datasets to explore for use in tutorials for learning a new skill, following along in a new application, or even for launching your own independent geospatial project. Most of the datasets you will see in this book have been vetted and found workable on a wide variety of applications and workflows.

Before selecting your dataset, you need to evaluate the data. The information about your dataset is called *metadata*. You can learn a lot by looking through the metadata, but the most important information about your data includes geographic area, attributes, map projection, scale, and whether there is a fee to use it. You can think of metadata as the label on a can of soup. You want to know what the ingredients might be, and more importantly, whether the soup is good for you. [Figure 1-11](#ch01.xhtml_fig_11_example_of_metadata) shows an example of metadata.

Often there is also a supplemental data file that describes attributes like field headings. This is typically called a *data dictionary*.

![Example of metadata](assets/untitled_080275_11.png)

###### Figure 1-11\. Example of metadata

Although it can be tempting to explore your own interests and data, I suggest first attempting to follow along with the following suggested data resources. Once you feel confident, then explore and see what you can discover:

*   [National Geospatial Program](https://www.usgs.gov/core-science-systems/national-geospatial-program/data-tools)

*   [Geographic Resources Analysis Support System (GRASS)](https://grass.osgeo.org)

*   [OpenGeoportal](http://opengeoportal.io)

*   [ServirGlobal](https://www.servirglobal.net/#data%5C&maps)

*   [DIVA-GIS](http://www.diva-gis.org/Data)

*   [Natural Earth](https://www.naturalearthdata.com)

*   [OpenStreetMap](https://www.openstreetmap.org)

*   [The National Geospatial DIgital Archive](http://www.ngda.org/home.xhtml)

*   [National Historical Geographic Information System (NHGIS)](https://www.nhgis.org)

*   [Geography and American Community Survey (US Census)](https://www.census.gov/programs-surveys/acs/geography-acs.xhtml)

*   [Center of Excellence for Geospatial Information Science (CEGIS)](https://www.usgs.gov/core-science-systems/ngp/cegis)

# Chapter 2\. Essential Facilities for Spatial Analysis

[Chapter 1](#ch01.xhtml_introduction_to_geospatial_analytics) covered the complexity of mapping a three-dimensional (3D) globe to a two-dimensional (2D) coordinate system. This often requires an understanding of how to select an appropriate map projection depending on the area you are interested in viewing or analyzing. In detail, you studied how 3D coordinates on the surface of the Earth can be converted to 2D coordinates. For that, the concepts of *geoid* and *ellipsoid* were introduced.

What happens to topographical features that are below or above the earth’s surface? Geospatial tools are able to analyze these features spatially as well, in addition to time-series data, often described as a fourth dimension. You also saw a variety of map projections in Chapter 1, and I discussed how to choose an appropriate one for a given area -- for example, selecting a projection that minimizes distortion over the area you are viewing.

You might notice the term *GIS* doing a lot of the heavy lifting when learning about spatial literacy, but in reality there are multiple integrated concepts contributing at the systems level. I have discussed the *spatial data framework,* where spatial locations are identified on the earth’s surface. This is fundamental for building a comprehensive (and reliable) reference system for geocoding and mapping data.

# Understanding Spatial Relationships

*Spatial referenced data* is defined as either *discrete objects* or continuous (*scalar fields*). An *objective view* focuses on what is visible in a particular location. There are specific boundaries or areas on a map where data or objects are either present or absent. You wouldn’t expect a building or even a polygonal object representing a city to exist in every location within a specific boundary.

A *field view* represents continuous data lacking specific boundaries but present across the entire map view. Perhaps slightly more intuitive, consider surface elevation, precipitation, or surface temperature. You can record these measures at each location included within your study location regardless of your study view.

So far, I am simply describing the distribution of points, polygons, or lines within our research location. Rasters, as you may recall, represent imagery, surface temperatures, and digital elevations as an array of values divided into a grid of cells. *Cells* or *pixels* describe spatial resolution. The two terms are often referred to interchangeably and describe the dimension of the cell or pixel representing the area being covered. *Spatial data models* take these abstract representations of real-world objective and/or field views and explore mathematical relationships to model or predict relationships.

The big differentiator between photos and raster images arises from the expanded bands of wavelengths in the latter. This enhanced data beyond simply red, green, and blue wavelengths allows machine learning models to distinguish between a wide variety of objects. The ability to reflect infrared light is object specific and yields additional information in a multi-spectral image. There are hundreds of earth observation satellites in space continuously capturing images of the earth. Many space agencies around the world make this data available freely. These datasets are immensely valuable to scientists, researchers, governments, and businesses.

A hillshade raster as seen in [Figure 2-1](#ch02.xhtml_fig_1_san_francisco_depicted_as_a_raster_qgis) uses light and shadow to create the 3D effect of the area in view.

![San Francisco depicted as a raster QGIS ](assets/untitled_128888_01.png)

###### Figure 2-1\. San Francisco depicted as a raster (QGIS)

It is necessary to consider multiple concepts simultaneously when reviewing a systems level approach to GIS. The smaller components working within a larger system reinforce better engagement revealing patterns in the system through dynamic interactions. Geometric visualization is one example and includes calculating distances between features, calculating buffer regions (how far away one feature is from another, for example), and identifying areas or perimeters. It will simplify our discussion if we think of these topics as parts to a whole. I will be digging a little deeper into these topics as we continue our journey.

Understanding these introductory concepts will simplify your learning in the following chapters. It is important to begin with a baseline of spatial literacy.

> Without explicit attention to [spatial literacy], we cannot meet our responsibility for equipping the next generation of students for life and work in the 21st century.
> 
> [*Learning to Think Spatially*](http://www.nap.edu/catalog.php?record_id=11019#toc), the National Research Council

# Spatial Literacy

Spatial literacy requires an interplay of the concepts necessary for understanding spatial relationships. You will build on this knowledge of how geographic space is represented in order to reason and make key decisions about spatial concepts. The popular Python programming language is a powerful tool in achieving more advanced analytic tools beyond simple map projections, geoprocessing, and geo-visualization. QGIS has a powerful programming interface that allows you to extend the core functionality of the software as well as write scripts to automate your tasks, and QGIS supports the Python scripting language. Even if you are new to programming and or QGIS, learning a little bit of Python and navigating the QGIS programming interface will allow you to be much more productive in your work.

###### Tip

Chapter 6 provides details on working with QGIS, but you may want to download it and start exploring on your own. I suggest reviewing the steps there or visiting the [QGIS website](https://qgis.org/en/site/) and downloading the long term release (LTR) for your operating system.

Spatial or relational database management systems are designed to store and query spatial data. This has always been confusing to me--PostGIS and PostgreSQL, what in the world is the difference? Here is how it makes sense to me. If you are working with large datasets it makes sense to store the data in a database. Relational databases have schemas where data is stored in columns and rows. When you want to access the data, you query the relational database. Structured Query Language (SQL) executes queries allowing seamless integration as the native language of relational databases.

PostgreSQL Database Management System (DBMS) is a database, and PostGIS is packaged with it as an extender that adds spatial functions to PostgreSQL. For example, a spatial database will often have a column to identify coordinate systems defined by a spatial reference identifier (SRID). SQL Server Spatial and ESRI ArcSDE are other examples of spatial databases.

For this book I am mainly using data resources I first used in my training or projects, updated to the latest reported data. I want to be certain that independent of your operating system you can access the different data sets. QGIS has a wide variety of tools that will make this straightforward. I also use ArcGIS professionally, but since ArcGIS Pro only works on Microsoft Windows, it would be too limited. If you are an advanced user and would like to replace the data with local data or data that is more reflective of your personal or professional interest, here are a few suggestions:

1.  You will want a healthy mix of urban and rural locations with different types of roads, boundaries, water features, and topographies.

2.  When given a choice, I prefer recent data but for instructional purposes, but I will defer to sources with the widest variety of attributes.

3.  Don’t forget to save your data in the GeoPackage file format so you will be able to continue exploring.

4.  If you are creating a raster file of your region, locate the extent coordinates of your largest layer.

You can see how geography is represented in QGIS in [Figure 2-2](#ch02.xhtml_fig_2_population_data_qgis). [Natural Earth](https://www.naturalearthdata.com) is a public domain dataset available through collaboration and support from volunteers and the North American Cartographic Information Society (NACIS).

In the left panel you see the browser window. Once you download the dataset it can be uploaded from the browser window and brought directly onto the canvas (in the right panel). Dragging the shape file (*.shp*) into view, the dots represent the populated places in the world.

![Population data QGIS ](assets/untitled_128888_02.png)

###### Figure 2-2\. Population data (QGIS)

If you click around the map after selecting the Identify features icon (the small “i” inside a blue circle) and select a point on the map a list of features is displayed ([Figure 2-3](#ch02.xhtml_fig_3_population_data_by_population_expression_window_q)). In the right panel in [Figure 2-3](#ch02.xhtml_fig_3_population_data_by_population_expression_window_q) you are viewing attributes.

You will explore many of these geospatial and non-geospatial features a little later on when we begin working in the Python console.

![Population Data by Population Expression window QGIS ](assets/untitled_128888_03.png)

###### Figure 2-3\. Population Data by Population Expression window (QGIS)

Describing different types of attributes might be helpful as you explore the attribute table. We will do this in detail when we build maps together in Chapter 5\. Does the measure we hope to map depend on the size of the unit? For reference, I selected pop_max as an attribute, which is an example of a *spatially extensive attribute*. Population counts are associated with an area, but if we divide the population into smaller areas, the counts would not necessarily be proportional, since population is rarely uniformly distributed. Because we are summarizing a specific area, population counts, for example, are only accurate if they represent the area as a whole. These attributes apply to length, area, or volume, for example. If you change the length, or increase or decrease the area or the volume, you are changing the size of the unit, so the measures will change.

A *spatially intensive attribute* like population density is not dependent on the size of the area. If the unit is assumed to be homogenous, then these values can describe any part of it, whereas spatially *extensive* variables, such as population count, are spatially dependent.

[Figure 2-4](#ch02.xhtml_fig_4_select_by_expression_window_qgis) displays the expression window where you are able to select populations that are larger than 1,000,000\. Selecting pop_max and writing a simple SQL expression including the “adm0cap” field from the attribute table selects cities larger than 1,000,000 that are also capital cities. If you are interested in examining specific parts of the population you can filter the values to represent specific attributes.

![Select by Expression Window QGIS ](assets/untitled_128888_04.png)

###### Figure 2-4\. Select by Expression Window (QGIS)

In [Figure 2-5](#ch02.xhtml_fig_5_population_data_by_population_expression_window_q) you see the yellow subset of values that meet the criteria displayed in [Figure 2-4](#ch02.xhtml_fig_4_select_by_expression_window_qgis), populations over 1 million and also a capital city (yellow).

![Population Data by Population Expression window QGIS ](assets/untitled_128888_05.png)

###### Figure 2-5\. Population Data by Population Expression window (QGIS)

[Figure 2-6](#ch02.xhtml_fig_6_travel_times_uber_data) is an example of spatial big data. A visual approach to spatial analysis integrated with urban motility data from Uber demonstrates efficiencies and gaps in existing infrastructure allowing targeted investment at the city level. [Uber Movement](https://movement.uber.com/?lang=en-US) dataset captures zone to zone travel times across a city. Depending on the city you select (I explored NYC, San Francisco, and Paris), there might be additional measures such as mobility density or how many vehicles are within a certain area (heatmap) or how fast vehicles are traveling (speed). The legend indicates purple areas on the map as having the most traffic density.

![Travel times Uber data ](assets/untitled_128888_06.png)

###### Figure 2-6\. Travel times Uber data

On Uber Data website, you can view several options for looking at data within the website interface, such as adding bike lanes to the visualization, examining traffic density by viewing the mobility heatmap, and if you click the Product Type dropdown menu you can choose to view travel times or speeds.

All of this is available within the interface. You are also able to download the data and import into QGIS and begin to explore on your own. I will introduce you to QGIS and provide guidance for interactive in later chapters but if you are anything like me--you might want to practice downloading data and accessing within QGIS. Be certain to download all the files including the GEO Boundaries, [Figure 2-7](#ch02.xhtml_fig_7_downloading_data_from_uber_movement) red outline.

This is the interface you will see when you opt to download data for a more detailed analysis of the Uber data.

![Downloading data from Uber Movement](assets/untitled_128888_07.png)

###### Figure 2-7\. Downloading data from Uber Movement

By way of an example, let’s observe distances within 30 minutes of the Civic Center in San Francisco in [Figure 2-8](#ch02.xhtml_fig_8_uber_travel_times_in_san_francisco). These types of maps are known as *isochrone maps*. Isochrone maps depict areas accessible within a specific time threshold and are an example of a resource for making key decisions about spatial concepts.

Simply by writing Python code it is possible to visualize the geographic areas within a 30-minute travel distance of a location in San Francisco. Downloading data on the Uber Movement website it is possible to ask bigger questions within the QGIS platform.

![](assets/untitled_128888_08.png)

###### Figure 2-8\. Uber travel times in San Francisco

We will delve more into the “how to” of creating visualizations and maps after a brief introduction to Python. You don’t need prior knowledge to be able to follow along, and my goal is to give you a nice starting point to begin coding beyond the Python console in QGIS. So far, there has been no need to write any Python code, and the maps presented are easily generated without integrating any additional frameworks.

# Mapping Inequalities

Before we launch into integrating Python with QGIS and other platforms, I wanted to end this chapter with a powerful visualization that demonstrates the value of place and location when considering a data question.

[Mapping Inequality Redlining in New Deal America](https://dsl.richmond.edu/panorama/redlining/#loc=14/36.112/-79.837&city=greensboro-nc&text=intro) presents data from the Home Owners’ Loan Corporation (HOLC). Here’s how the site introduces the project:

Among the thousands of area descriptions created by agents of the federal government’s Home Owners’ Loan Corporation between 1935 and 1940, the one that was written for what is now called the Carver Heights neighborhood in Savannah, Georgia, stands out. HOLC staff members, using data and evaluations organized by local real estate professionals--lenders, developers, and real estate appraisers--in each city, assigned grades to residential neighborhoods that reflected their “mortgage security” that would then be visualized on color-coded maps. Neighborhoods receiving the highest grade of “A"--colored green on the maps--were deemed minimal risks for banks and other mortgage lenders when they were determining who should receive loans and which areas in the city were safe investments. Those receiving the lowest grade of “D,” colored red, were considered “hazardous.”

The interactive website allows selection of specific cities of interest. I selected NYC to see historical areas where I spend a lot of time. I have walked the neighborhoods of NYC for many years, watching economic investments into neighborhoods once too dangerous to roam. The 1930s redlining highlighted park hugging neighborhoods as “still desirable” and “best” as long as distance was kept from Harlem and primarily black neighborhoods.

The power of “place” extends to the modern era whereby mortgage security redlining is no longer a “formal” practice, but many of these areas have locked- in land-use systems.

![HOLC grades in NYC Redlining Map of the 1930s](assets/untitled_128888_09.png)

###### Figure 2-9\. HOLC grades in NYC Redlining Map of the 1930s

*Redlining* locks in place land-use systems so that certain areas outside of the best classifications (green or blue) will likely have more flooding (more asphalt), fewer parks, limited treeline, closer proximity to waste disposal, and closer proximity to interstate freeways (pollution), and likely have experience higher surface temperatures adding the additional risk of adverse climate effects.

Urban heat islands are man-made or natural locations with higher temperatures. Neighborhoods with more greenery, less impervious surfaces or less industrial or buildings are yellow with the warmer areas indicated by orange to red hues. The incredible evolution of NYC since redlining of neighborhoods perceived as dangerous to its current overall low urban heat seem the exception to these land-use trends. If you explore the cluster of urban heat islands (marked by arrows) and revisit [Figure 2-9](#ch02.xhtml_fig_9_holc_grades_in_nyc_redlining_map_of_the_1930s) these might be areas for deeper investigation.

![](assets/untitled_128888_10.png)

###### Figure 2-10\. Urban heat islands, ArcGIS

The historic map shown in [Figure 2-11](#ch02.xhtml_fig_11_holc_grades_in_nyc_redlining_map_of_the_1930s_qgis) was generated in QGIS using downloadable data from the Mapping Inequality website. We could rectify the map with modern maps and add population demographic data and climate information to tell a complete story, a story impossible to tell without thinking spatially.

![HOLC grades in NYC Redlining Map of the 1930s QGIS](assets/untitled_128888_11.png)

###### Figure 2-11\. HOLC grades in NYC Redlining Map of the 1930s QGIS

I was curious to see how cleanly the historic map might be recreated within QGIS. I manually updated the legend but otherwise, the spatial elements were pulled into the map fairly seamlessly.

[Figure 2-12](#ch02.xhtml_fig_12_attribute_table_holc_grades_in_nyc_redlining_map) includes the attributes `“state”`, `"city"`, `"holc_grade"`, `neighborhood` and `area` descriptions available as additional information to create a narrative. Attribute tables are resources for geographic and non-geographic data.

![Attribute table HOLC grades in NYC Redlining Map of the 1930s](assets/untitled_128888_12.png)

###### Figure 2-12\. Attribute table--HOLC grades in NYC Redlining Map of the 1930s

In Chapter 3 you will begin to interact with actual data and expand your ability to integrate geospatial thinking and location intelligence into your data workflows.

# Data Resources

Here are the relevant links to resources discussed in this chapter:

*   [Natural Earth: Populated Places](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-populated-places/)

*   [Uber Movement](https://movement.uber.com/?lang=en-US)

*   [HOLC “Redlining” Maps: The Persistent Structure Of Segregation And Economic Inequality](https://ncrc.org/holc/)

# Chapter 3\. QGIS: Python for Spatial Analytics

Why explore geospatial data analysis with Python programming? Python has been embraced by the geospatial community and can be found integrated with a wide variety of commercial products such as ESRI, backend for other software packages such as [QGIS](https://qgis.org/) and Geographic Resources Analysis Support System ([GRASS](https://grass.osgeo.org/about/)), and [Google Earth](https://earth.google.com/web/).

In this chapter we will focus on QGIS and introduce other platforms in later chapters in the book. The QGIS integration of Python is called *PyQGIS*, a Python application programming interface (API) using defined protocols and customization to automate workflows. Automation is important when running large scripts or building applications. The integration with an API allows access to a large variety of datasets for exploration and analysis. You will be able to create, modify, and query digital objects of interest that represent features in the real world.

PyQGIS is a wrapper around the underlying C++ library. All the methods, class variables, implemented by the C++ version of *QgisInterface* are made available through the Python wrapper. PyQGIS *classes* target functionality within QGIS. You do not need a separate installation of Python because it is installed with QGIS directly into your system.

We will explore PyQGIS using sample data but first, let’s review a brief background so you can understand how PyQGIS interacts with our data. Python is an object-oriented programming language. You could think of objects as chunks of data (variables) and methods (attributes). In Python, objects also include functions. A Python *class* describes instructions for how to change the state of an object and the attributes of the object. Attributes can be either data or functions.

We will revisit these concepts when we briefly explore Python scripting templates later in the chapter but I will also highlight them when we use methods or functions that are defined for us by the QgisInterface class.

My goal here isn’t to make you an expert in Python. I will share a bit of Python’s background and syntax to clarify as we move through the chapters, and I will list a few resources if you have a deeper interest in Python programming, but for the most part you won’t need any prior Python programming skills.

Throughout the chapters you’ll get an opportunity to begin scripting in the QGIS Python console, Jupyter notebooks, familiarity with cloud computing exploring [Google Earth Engine](https://earthengine.google.com), a variety of open-source GIS tools and a brief introduction to ArcGIS API for Python. My focus here and throughout the book is on open source resources and platforms.

There are a wide variety of questions answered more readily with visualization. [Figure 3-1](#ch03.xhtml_fig_1_urban_heat_islands_in_san_francisco_arcgis_online) is a map with 4 layers of data superimposed. Understanding how to either work in the Python console or upload data into the Browser we can begin asking questions. The purple boundaries represent a summary Feature class outlining boundaries in San Francisco described as [Muni Service Equity Strategy Neighborhoods](https://data.sfgov.org/Transportation/Equity-Strategy-Neighborhoods/f8bh-m8ez). They were created from census tracts selected from low income neighborhoods, non-white race, lack of vehicle ownership and a concentration of affordable and public housing developments.

Adding a layer that labels the different neighborhoods, one that provides data about tree cover in SF, and an Open Street Map for location context we can think about where areas of adequate tree cover are located compared to neighborhoods of different income levels and race.

It is known that neighborhoods with less tree cover can be hotter, often lead to increased health risks and are associated with low-income, non-white populations, as shown in [Figure 3-1](#ch03.xhtml_fig_1_urban_heat_islands_in_san_francisco_arcgis_online).

![](assets/untitled_498834_01.png)

###### Figure 3-1\. Urban heat islands in San Francisco, ArcGIS Online

Looking at this sample data from San Francisco -- [DataSF](https://datasf.org/opendata/)-- you can download the shape files (.shp) from these 3 data resources.

[Equity Strategy Neighborhoods](https://data.sfgov.org/Transportation/Equity-Strategy-Neighborhoods/f8bh-m8ez), [SF Urban Tree Canopy](https://data.sfgov.org/Energy-and-Environment/SF-Urban-Tree-Canopy/55pv-5zcc), and [SF_neighborhoods](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Analysis-Neighborhoods/p5b7-5n3h)--you will return to these files as soon as you set up your workspace.

![](assets/untitled_498834_02.png)

###### Figure 3-2\. Sample data visible in map canvas QGIS

First, let’s get familiarized with the workspace and console. You will need to learn a few basics before adding layers to the map canvas.

# Exploring the QGIS workspace

QGIS is a Geographic Information System (GIS) application that runs in a system agnostic manner and supports a wide variety of vector and raster formats in addition to databases. Once you download [QGIS](https://qgis.org/en/site/about/index.xhtml), you will also have a working Python installation on your system.

## The Python plugin

We will begin by using PyQGIS to navigate a sample project. You will upload data layers and learn how to interact with them using the Python console. Open the Python console by either selecting the icon in the toolbar at the top of your window or go to Plugins >> Python Console from the menu bar. Although we aren’t engaging with the Processing Toolbox yet, you can also see a Python icon for accessing scripting functions and templates visible on the docked panel on the right of the window.

![](assets/untitled_498834_03.png)

###### Figure 3-3\. Installing Python Plug-in

The Python console is where you can enter a few line by line commands or click the Show Editor button on the menu to enter Python scripts or snippets of code. The code snippets are run from the editor. The Python code editor has a save option if you are writing longer scripts. This feature is the reason you might decide to run code in the editor vs. other methods like simply dragging layers onto canvas.

The QgisInterface class provides methods for interaction with the QGIS environment. When QGIS is running, a variable called iface is set up to provide an object of the QgisInterface class to interact with the running QGIS environment. This interface allows access to the map canvas, menus, toolbars, and other parts of the QGIS application. Both Python Console and Plugins can use iface to access various parts of the QGIS interface.

In the QGIS desktop application, iface.activeLayer() gives access to the currently selected layer in the legend. The most common use of the iface class is to get a reference to the canvas where maps are displayed.

Type into the console at the >>> prompt and hit enter:

```
print('Hello World!')
Hello World
```

It seems every coding guide begins with Hello World but I also want to point out the syntax highlighting. You might not realize if you made any typing mistakes and the different color makes this easier, Your brackets will also be highlighted because it is a common mistake to accidentally leave out a required opening or closing bracket. Okay now that we got the whole “Hello World” out of the way, we can get started.

The prompt is where you will enter your short code snippets, see [Figure 3-2](#ch03.xhtml_fig_2_sample_data_visible_in_map_canvas_qgis). The results of your query will appear above in the upper console. The code editor is where you can accommodate longer lines of code and you can work with it a bit before you run it.

![](assets/untitled_498834_04.png)

###### Figure 3-4\. Python Console (on left) and a Python code editor (on the right)

Reading the toolbar icons from left to right you will see the Clear console (removes contents in console), Run command, Show editor, Options, and the Help window.

Selecting Options in the toolbar provides access to the options available for setting a font and additional customization. [Figure 3-4](#ch03.xhtml_fig_4_python_console_on_left_and_a_python_code_editor) displays the options in the dialogue box.

The code editor also lists icons for functions when creating scripts directly in the editor window. Continuing left to right the Open Script is where you can open an existing Python script, Open in External Editor allows you to access your default editor like [PyCharm](https://www.jetbrains.com/pycharm/) or something similar, Save, Save As, Run script, Find Text, Cut, Copy, Paste, Comment (#in front of a line allows you to include text without confusing it as code), Uncomment, Object Inspector (active in an active script, provides information about classes, methods, and functions).

You can open a vector layer by selecting it in the browser window, clicking on it in the Data Source Manager or dragging it directly onto the canvas.

Before we explore a multilayer example, let’s load a vector layer using Python. This is the neighborhood layer from [Figure 3-1](#ch03.xhtml_fig_1_urban_heat_islands_in_san_francisco_arcgis_online). The ‘Path to your shape file.shp’ is the URL of where you downloaded your files. If you go to the Browser panel and locate the downloaded file, the URL is retrievable from Layer Properties as displayed in [Figure 3-5](#ch03.xhtml_fig_5_5_loading_data_from_the_browser).

## Accessing the data

![](assets/untitled_498834_05.png)

###### Figure 3-5\. Loading data from the Browser

We have to request that iface adds the vector layer. In the code below ‘ogr’ is the provider name. You will work with another provider key Web Feature Service (WFS) toward the end of the chapter. Other provider keys include *postgres* or *delimitedtext*.

We created a variable SF and now we can store the location information and refer to it later without having to reenter the string. The code here is obtaining the neighborhoods in the Layer, **SF_neighborhoods**. If the vector is valid, it will add the layer to the canvas.

```
for layer in QgsProject.instance().mapLayers().values():
    print(layer.name())
SF = iface.addVectorLayer('Path to your shape file.shp','SF_neighborhoods','ogr')
QgsProject.instance().addMapLayer(SF)
if SF.isValid():
    QgsProject.instance().addMapLayer(SF)
```

You have loaded a layer onto the canvas from the console. The color of the vector layer is random but we can modify the attributes.

```
renderer = SF.renderer()
renderer
symbol = renderer.symbol()
symbol.setColor(QColor('pink'))
```

Select the Layer Properties and format the Labels to update the map to include the name of the neighborhoods. In [Figure 3-6](#ch03.xhtml_fig_6_6_layer_properties_adding_labels_to_map) you can see how to adjust the Font, Style (bold), Size, Color and Opacity.

![](assets/untitled_498834_06.png)

###### Figure 3-6\. Layer properties: adding Labels to map

Although you obtained the polygons of the neighborhoods now you also generated labels.

![](assets/untitled_498834_07.png)

###### Figure 3-7\. SF neighborhood layer from QGIS

Load in the remaining layers. The quickest way is to use addVectorLayer() method.

```
vlayer = iface.addVectorLayer('Path to SF Urban Tree Canopy.shp', "SF_TREES", "ogr")
if not vlayer:
  print("Layer failed to load!")

vlayer = iface.addVectorLayer('Path to Equity Strategy Neighborhoods.shp', "ESN layer", "ogr")
if not vlayer:
  print("Layer failed to load!")
```

## Working with layer panels

Before we view the final map I want to rewind a little to show you how we got here. On your canvas you will have the 3 vector layers.

The Panels are a type of widget for you to provide inputs and engage with them to provide visibility, tools for digitizing coordinates, perform statistical analysis and add data sources for example.

[Figure 3-8](#ch03.xhtml_fig_8_8_types_of_panels_available_qgis) shows the list of all of the available Panels. [The QGIS User Guide](https://docs.qgis.org/3.16/en/docs/user_manual/index.xhtml) can provide details for the different options. I will walk you through the Panels I use in almost all of the map projects I create.

![](assets/untitled_498834_08.png)

###### Figure 3-8\. Types of panels available QGIS

Click on View in the menu bar and scroll down to Panels. As seen in [Figure 3-10](#ch03.xhtml_fig_10_10_adding_open_street_map_as_a_background_layer) in the lower left corner, Panel options are now visible and you can dock them onto your canvas to be accessible while you are building a visualization (map) and interacting with the features and underlying data. I suggest docking Layers >> Layer Styling >> Browser >> Processing Toolbox. As you begin working, you can remove or add Panels simply by returning to this window or deleting them directly from the canvas.

In the example you can see the Layers at the upper left window have been moved into a hierarchy that allows each to be visible. For example, the labels for the neighborhoods need to be at the highest level so they aren’t buried beneath the other features or polygons.

![](assets/untitled_498834_09.png)

###### Figure 3-9\. Editing the layers on the map canvas

In the Layers Panel you can also adjust opacity and colors. You want to be certain that the Equity Strategy Neighborhoods are visible but aren’t masking the SF Urban Tree Canopy beneath.

To dock them you can drag them on top of one another to save space and move between them as needed by selecting the panel. If you decide you prefer to undock them click the stacked image as seen in [Figure 3-9](#ch03.xhtml_fig_9_9_editing_the_layers_on_the_map_canvas), and one by one they will undock.

Select the Panels and arrange them on the canvas. One final step is to add the **Open Street Map** layer. Select Data Source Manager from the toolbar and click **XYZ**. QGIS natively supports XYZ tiles as background layers such as **Open Street Map**. The connection is actually a png file, https://tile.openstreetmap.org/{z}/{x}/{y}.png

![](assets/untitled_498834_10.png)

###### Figure 3-10\. Adding Open Street Map as a background layer

## Web Feature Service (WFS)

The SF open data is downloadable in several different formats once we download and connect by URL in the Python console. Let’s explore another open data set from Massachusetts. There are many ways to connect to data in QGIS and Web Feature Service (WFS) specification is a type of provider key that allows access to geographic features with the geometry and attributes available for your queries and analyses.

Connect to the data by selecting Layer >> Data Source Manager or by clicking the icon in the toolbar.

The sample data is from the state of Massachusetts. [MassGIS Bureau of Geographic Information](https://www.mass.gov/info-details/special-topic-web-maps#environmental-maps-) offers a variety of maps.

Open Data Source Manager and Select WFS/OGC API - Features

![](assets/untitled_498834_11.png)

Connect to the service by entering the URL as [http://giswebservices.massgis.state.ma.us/geoserver/wfs](http://giswebservices.massgis.state.ma.us/geoserver/wfs?version=1.0.0) into the dialogue field, creating a Name for the connection MASS_Sample and clicking okay. The defaults are fine.

![](assets/untitled_498834_12.png)

###### Figure 3-11\. Web Feature Service (WFS) connection details

The new connection appears in Server Connections. Click Connect and you will see the list of available layers:

![](assets/untitled_498834_13.png)

###### Figure 3-12\. Data Source Manager WFS connection

Scroll down and find the layers selected for this introduction to the interface.

GISDATA.AIRPORTS_PT

GISDATA.BM2_CH_BIOMAP2_WETLANDS

GISDATA.ACECS_POLY

GISDATA.CENSUS2010TIGERROADS_ARC

Once you find the layer (you can also use Filter box) select and click Add.Although I picked these layers to be somewhat exploratory you can see that there is a potential story developing. When I accessed the scope of the data I noticed the [Areas of Critical Environmental Concern (ACECS)](http://maps.massgis.state.ma.us/map_ol/acecs.php) layer. This layer is developed and maintained by the Department of Conservation and Recreation (DCR). We can build a map and see how these areas might be impacted by local features such as density of roadways, airports, and proximity to wetlands.

Write the code below into the console and hit run (the green arrow). This is creating a reference to the active layer. In the example, the active layer selected is GISDATA.AIRPORTS_PT. Once it is referenced you are now able to access the properties of the layer.

Once you select the layer of interest you can explore a few of the options or you can access them directly in the console. First, select Open Attribute Table. Now you can view the attributes associated with the layer. Any of these layers can be explored by writing the code below into the Python console.

```
active_layer = iface.activeLayer()
iface.showAttributeTable(active_layer)
iface.showLayerProperties(active_layer)
```

As you type code into the console you may have noticed suggestions appear. Let’s look at the snippet that appears when opening the attribute table.

The yellow box contains the arguments we can supply to the showAttributeTable method and what will be delivered. Here you are calling the QgsVectorLayer object and a string that represents a filterExpression. The filterExpression is not required as indicated by the =’’. If left empty it simply provides the default which is in this case, an empty string but it can be used to filter the data by identifying a specific field as displayed in [Figure 3-13](#ch03.xhtml_fig_13_14_layers_and_attribute_table). The output QDIalog constructs the actual AttributeTable.

![](assets/untitled_498834_15.png)

The documentation describing the [QgisInterface](https://qgis.org/pyqgis/master/gui/QgisInterface.xhtml) lists the full functionalities of this particular class. We are only exploring a sample during this quick overview of the console.

## Discovering attributes

![](assets/untitled_498834_16.png)

###### Figure 3-13\. Layers and attribute table

Writing code directly into the console identifies the Layer and feature count of the towns where the airports are located. Notice the [1] will identify the second column as the index begins with [0].

```
layer = iface.activeLayer()
print(type(layer))
<class 'qgis._core.QgsVectorLayer'>
print(layer.sourceName())
massgis:GISDATA.AIRPORTS_PT
print(layer.featureCount()[1])
42
```

They all will appear in this list as I am only showing a snippet.

```
BEDFORD
BEVERLY
BOSTON
HANSON
HOPEDALE
...
```

An *Iterator* is a type of Python object that contains items that can be iterated upon. Basically the iterator contains a countable amount of values. They are similar to other objects, like *lists* - but with a key difference. When you create an iterator, you don’t store all the items in memory. The iterator loads a single item at a time and then fetches the next item when asked for it. This makes it very efficient for reading large amounts of data without having to read the entire dataset. QGIS implements iterators for many different object types. Find out more about lists below:

###### Note

Lists are mutable. You can add, delete, or change elements within a list. In Python, lists are defined with comma-separated values between square brackets []. You can access each item by its position, or index. In programming, the counting starts from 0, not 1\. So the first item has an index of 0, the second item an index of 1, and so on.

Lists are *mutable*. You can add, delete, or change elements within a list. In Python, lists are defined with comma-separated values between square brackets []. You can access each item by its position, or *index*. In programming, the counting starts from 0, not 1\. So the first item has an index of 0, the second item an index of 1, and so on.

In the example below, the result of calling layer.getFeatures() is an iterator. You can call the next() function to fetch the next item from the iterator.

```
layer = iface.activeLayer()
features = layer.getFeatures()
f = next(features)
print(f.attributes())
f = next(features)
print(f.attributes())

['BED', 'BEDFORD', 'HANSCOM FIELD', 'MassPort', 'PUBLIC OWNED AP', 'TRAN', 2, '42 28 12', '71 17 22', 133, 7001.0, 5106, 150, 150, 'ASPHALT-GROOVED', 'ASPHALT', 'HIRLS', 'MIRLS', 'FAA', 'N', ' ', 'RELIEVER W/ COMMERCIAL SERVICE', 'Y']
['BVY', 'BEVERLY', 'BEVERLY MUNICIPAL AIRPORT', 'MAC', 'PUBLIC OWNED AP', 'GU-2', 2, '42 35 03', '70 55 03', 108, 5001.0, 4637, 150, 100, 'ASPHALT', 'ASPHALT', 'MIRLS', 'MIRLS', 'CONTRACT', 'Y', ' ', 'RELIEVER GA', 'N']
```

If you want a list of all the Layers in your map:

```
for layer in QgsProject.instance().mapLayers().values():
    print(layer.name())
OpenStreetMap

massgis:GISDATA.ACECS_POLY
massgis:GISDATA.AIRPORTS_PT
massgis:GISDATA.BM2_CH_BIOMAP2_WETLANDS
massgis:GISDATA.CENSUS2010TIGERROADS_ARC
```

Selecting the Layers Properties will also open up tables as shown in [Figure 3-14](#ch03.xhtml_fig_14_15_attributes_and_properties_of_selected_layer_gi). There are 42 Features Total or airports (since this is the active layer you selected), and 23 Fields or columns listed in the LayerProperties panel.

![](assets/untitled_498834_17.png)

###### Figure 3-14\. Attributes and properties of selected Layer, GISDATA.AIRPORTS_PT.

Adding sample code to the Python console will also generate the information for the map layer. Running the code in the editor instead of the console will allow you to save the code. We have been using exercises for exploratory and learning purposes but often you will want to save the script for analytic functions. We will explore scripting in a later chapter when we examine statistical capabilities in GIS.

![](assets/untitled_498834_14.png)

The Layers are now able to be modified to make features visible and clearly understood. For example, since the colors generated are often random, I customized the Layer Styling so wetlands are blue and the ACECS polygons are green.

![](assets/untitled_498834_18.png)

###### Figure 3-15\. Layers and attribute table

We are now able to view the map and explore airport locations, roadways, wetlands and potential impacts on ACECS areas. In later chapters we will analyze relationships between layers.

![](assets/untitled_498834_20.png)

###### Figure 3-16\. Map of Massachusetts ACECS areas

# Summary

This chapter provided foundational concepts to level-set skills as we move on to geospatial topics like spatial algorithms, data engineering, prediction modeling and forecasting, and machine learning.

You learned how to download QGIS and customize your workspace to be able to upload data from different provider keys both within the console and directly from the browser. We also customized our maps to increase legibility becoming familiar with the canvas and Layer styling.

In coming chapters you will continue to build your Python skills with examples, interacting with additional tools like Google Earth Engine and ArcGIS.

# Resources

Python resources:

*   [Python Foundation for Spatial Analysis (Full Course Material)](https://courses.spatialthoughts.com/python-foundation.xhtml#introduction)--Ujaval Gandhi

*   [Become an Expert, Master Data Science with Python](https://www.dunderdata.com)--Ted Petrou

Data resources:

*   [DataSF](https://datasf.org/opendata/)

*   [Data.ny.gov](https://www.ny.gov/programs/open-ny)

Python libraries for geospatial analysis:

*   [Arcpy](https://pro.arcgis.com/en/pro-app/latest/arcpy/get-started/what-is-arcpy-.htm)

*   [Geopandas](https://geopandas.org)

*   [GDAL](https://gdal.org)

*   [RSGISLib](https://www.rsgislib.org)

*   [PyProj](https://pypi.org/project/pyproj/)

*   [Geemap](https://geemap.org)

*   [Lidar](https://pypi.org/project/lidar/)

*   [PySAL](https://pysal.org/packages/)

*   [Matplotlib](https://matplotlib.org) (built on [Numpy](https://numpy.org))

*   [Geopy](https://pypi.org/project/geopy/)

# Chapter 4\. Geospatial Analytics in the Cloud: Google Earth Engine and Other Tools

How do you access geospatial data? Although data professionals with enterprise accounts might not think about limitations of personal computing and reliance on open-source data, the rest of us often work within limits. Geospatial analysis in the cloud has narrowed the divide as we no longer need to store large volumes of data locally. Never before have we had open-source access on such a global scale. This chapter will share where to find the data for exploration and learning about using Python for analysis.

The US Geological Survey (USGS) hosts [Earth Explorer](https://earthexplorer.usgs.gov) (Landsat) and the [Copernicus Open Access Hub](https://scihub.copernicus.eu) provides data from Sentinel satellites. Landsat high-resolution satellite images allow us to evaluate and measure environmental change, understand the impact of climate science, agricultural practices, and respond to natural disasters across time and space, for example. Since the USGS launched an open data policy in 2008 and with the launch of The European Space Agency (ESA) Sentinel satellite sensors also providing free satellite images to enable decision makers from economically challenged areas across the world to use freely available data to better understand and respond to the challenges across the globe.

*Spatial analysis* includes methods and tools applied to location data whereby the results vary based on the location or frame analyzing the object. They are essentially “location specific.” The location of the nearest subway station or how many green spaces or parks are in a community although location specific might reveal patterns in transportation accessibility or health outcomes. *Spatial algorithms* describe a method of solving a problem by listing and executing sequential instructions integrated with geographic properties for analysis, modeling, and prediction.

Our ubiquitous smartphones are a constellation of algorithms collecting data on where the nearest coffee cafe is located or identifying the closest gas stations on your route as you travel down a highway.

Geographic information systems or GIS solve spatial problems relying on location information like latitude and longitude and projection. This spatial information is answering the question “where” on the earth’s surface did something occur. Imagine stepping out of your hotel on 41st and Madison Avenue in NYC. You would like to know where you might purchase a coat since the weather is dramatically colder than you anticipated. Instantly the location of apparel stores populates your screen and now you can select the one you would like to visit. On the marketing side of the same dilemma, you could be an outdoor provision company producing top of the line outerwear for the discerning customer. Where do your potential customers live, visit, or travel? Would a potential location nearby to neighborhoods, hotels, and parks be a profitable marketing decision? How far would potential customers travel? What is the mean income within each of the locations you are considering? *Where* components exist in retail and commercial environments, the military, climate science and healthcare to name a few examples.

Another important component of spatially referenced data although non-spatial in nature,are spatial attributes. While spatial attributes are bounded by say a polygon perhaps representing a community boundary or infrastructure like roadways or metro stations, non-spatial attributes such as the income of residents in proximity to a potential store location provide context for the location intelligence.

Before exploring a variety of tasks associated with geographic properties in spatial environments, we first need to create our work environments. This chapter will introduce a variety of open-source platforms that integrate with Python to provide analytics and visualization opportunities. By the end of the chapter, you’ll have enough familiarity with these interfaces to follow along with later chapters and be able to launch your own independent project.

I will also introduce a map you will be able to generate of the rainforest in Brazil. Our final chapter will include working through a formulated data question about contributory factors on deforestation in the Amazon rainforest.

The jupyter notebooks are available on [Github](https://github.com/datamongerbonny/Python-for-Geospatial-Data-Analysis) for when you want to experiment with the code and explore your own data. You can open them up and follow along or explore separately when time permits. The instructions for installing necessary packages and resources will be covered as well.

# Why Geospatial Analytics in the Cloud?

The “I” in GIS is increasingly being stored in the cloud. Your laptop is now able to access petabytes of information made available by a geospatial analytics processing service in the cloud, like Google Earth Engine (GEE).

In 2007, Jim Gray, who was a computer scientist at Microsoft until lost at sea later that year, was quite prescient in stating, “For data analysis, one possibility is to move the data to you, but the other possibility is to move your query to the data. You can either move your questions or the data. Often it turns out to be more efficient to move the questions than to move the data.”^([1](#ch04.xhtml_idm45052560362352))

The [Google Earth Engine](https://earthengine.google.com/) archive contains over 60 *petabytes* of satellite imagery and remote sensing and geospatial data, freely available, pre-processed, and easy to access. (Imagine trying to download all that to your laptop!) Its algorithms allow us to create interactive applications or data products in the cloud. You just need to apply for a free [Google Earth Engine account](https://developers.google.com/earth-engine) (which comes with 250 gigabytes of storage) and authenticate within either the Terminal or notebook when you are granted access. You will be prompted to follow the steps below where you will be granted your unique link and verification code. Once pasted into the box, hit enter.

```
 To authorize access needed by Earth Engine, open the following URL in a web browser and follow the instructions:
https://accounts.google.com/o/oauth2/auth?client_id=xxx
The authorization workflow will generate a code, which you should paste in the box below
Enter verification code: code will be here
Successfully saved authorization token.
```

Decades of data have been gathered remotely by space programs in both the US and around the world from satellites and sensors but only recently have we had the capacity to manipulate the data in real time for analysis.

# Using the GEE Code Editor and Geemap

Python has robust computing but partners with geemap to specifically address the limited functionality for visualizing data by the Python API. The Javascript API has a robust *Integrated Development Environment* (IDE), extensive documentation, and interactive visualization functionality not natively available for Python.

In all honesty, I do not routinely work directly in the GEE console. Although it is a quick method for searching for an image and running the code directly into the console I prefer to integrate with QGIS or directly into a notebook with `geemap`. Geemap is a Python package for interacting with GEE, created by [Dr. Qiusheng Wu](https://geography.utk.edu/about-us/faculty/dr-qiusheng-wu/).^([2](#ch04.xhtml_idm45052560631280))

Although we will be using python to import and analyze GEE data, there is useful information about the data collection you will need when deciding how to interact with data in geemap.

[Figure 4-1](#ch04.xhtml_fig_1_information_available_in_gee_console) describes the available information within the GEE console. Even without familiarity with javascript APIs you can find your way around the interface and generate maps simply by scrolling through the `scripts` tab. Once you learn how to work with the console you can find the code scripts that will allow you to run javascripts. When you find a [collection](https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_L2) in the extensive data catalog, scroll down the page to find the Javascript code. You can simply paste it into the editor as seen in [Figure 4-2](#ch04.xhtml_fig_2_google_earth_engine_integrated_development_environ).

![Information available in GEE console](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_01.png)

###### Figure 4-1\. Information available in GEE console

[Figure 4-2](#ch04.xhtml_fig_2_google_earth_engine_integrated_development_environ) is generated when you paste the code into the console and select run from the list of options in the center console. For example, the data from [Figure 4-1](#ch04.xhtml_fig_1_information_available_in_gee_console) generates USGS Landsat 8 Level 2, Collection 2, Tier 1 identified as `ee.ImageCollection(“LANDSAT/LC08/C02/T1_L2”)`.

You will now learn how to generate GEE images using python scripts in a jupyter notebook. Geemap even has a tool that will convert javascript code to `python` right in your `jupyter notebook`. Let’s explore.

![Google Earth Engine integrated development environment](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_02.png)

###### Figure 4-2\. Google Earth Engine integrated development environment

## Setup and Installation

Installing `geemap` will create a console in a notebook environment similar to what you see in the GEE console but with the Python API instead of `javascript`. Once you set up a `conda` environment you will be able to interact with GEE within a `Jupyter Notebook`.

This section will introduce you to working with the GEE Python API in the jupyter notebook but first we will need to download the required packages and libraries.

## Creating a Conda Environment

Anaconda is a popular platform-agnostic distribution manager for Python and R that installs and manages conda packages. When you use `Anaconda` think of it as storage for all of your data science tools. Conda manages the packages or tools allowing you to upload new tools as needed and to customize your work environment.

Conda packages are stored in the Anaconda repository or cloud and don’t need additional tools for installation. Conda allows you to make as many environments as you need with your preferred version of Python. You also have the option of downloading a leaner version of [Anaconda](https://www.anaconda.com/) called [Miniconda](https://docs.conda.io/en/latest/miniconda.xhtml), which I prefer. Both are straightforward installations. Here are instructions on how to install a [leaner version of Miniconda](https://medium.com/dunder-data/anaconda-is-bloated-set-up-a-lean-robust-data-science-environment-with-miniconda-and-conda-forge-b48e1ac11646) for working with your data science projects regardless of your operating system.

Once installed, you can open a command prompt or terminal (MacOS) to install `geemap`.

The notebook is available in github as [GEE_Map_Chpt4](https://github.com/datamongerbonny/Python-for-Geospatial-Data-Analysis/blob/main/Chapter%204_JN.ipynb). The installed nbextensions can be located (and configured) in the file menu of your jupyter notebook.

Execute the following code line by line within the terminal to activate your work environment. I named my geospatial environment *gee*.

```
 conda create -n gee python=3.9
conda activate gee
conda install geemap -c conda-forge
conda install cartopy -c conda-forge
conda install jupyter_contrib_nbextensions -c conda-forge
jupyter contrib nbextension install --user
```

Once you install the packages into the environment you will only need to run `import geemap` in the code cell for each new session.

I specified the version of Python to include in the environment because there are still some dependencies that aren’t ready for the latest version of Python. That is one important reason why environments are useful. You will receive a warning if there are compatibility conflicts and you can create the necessary environment and version.

```
 conda create -n geo python=3.9
conda activate gee
conda install geemap -c conda-forge
conda install cartopy -c conda-forge
conda install jupyter_contrib_nbextensions -c conda-forge
jupyter contrib nbextension install --user
```

You can see the environment when you activate, shown here as (gee)). This environment will contain all of the associated packages as well as their dependencies.

```
 (gee) MacBook-Pro-8:~ bonnymcclain$ conda list
```

The `conda list` command will show you which packages are installed in the active environment. [Example 4-1](#ch04.xhtml_ch4_ex1) shows a snippet of what loads for me when I execute the command. It is helpful in case you throw an error in your code due to a missing dependency. Run conda list and note that you should see the versions listed as well.

##### Example 4-1\. Conda list demonstrates installed packages

```
 # packages in environment at /Users/bonnymcclain/opt/miniconda3/envs/geo:
#
# Name                    Version                   Build  Channel
aiohttp                   3.7.4            py38h96a0964_0    conda-forge
anyio                     3.1.0            py38h50d1736_0    conda-forge
appnope                   0.1.2            py38h50d1736_1    conda-forge
argon2-cffi               20.1.0           py38h5406a74_2    conda-forge
async-timeout             3.0.1                   py_1000    conda-forge
async_generator           1.10                       py_0    conda-forge
attrs                     21.2.0             pyhd8ed1ab_0    conda-forge
backcall                  0.2.0              pyh9f0ad1d_0    conda-forge
backports                 1.0                        py_2    conda-forge
backports.functools_lru_cache 1.6.4              pyhd8ed1ab_0    conda-forge
beautifulsoup4            4.9.3              pyhb0f4dca_0    conda-forge
bleach                    3.3.0              pyh44b312d_0    conda-forge
bqplot                    0.12.27            pyhd8ed1ab_0    conda-forge
branca                    0.4.2              pyhd8ed1ab_0    conda-forge
brotlipy                  0.7.0           py38h5406a74_1001    conda-forge
bzip2                     1.0.8                h0d85af4_4    conda-forge
c-ares                    1.17.1               h0d85af4_1    conda-forge
ca-certificates           2020.12.5            h033912b_0    conda-forge
cachetools                4.2.2              pyhd8ed1ab_0    conda-forge
cartopy                   0.19.0.post1     py38h4be4431_0    conda-forge
certifi                   2020.12.5        py38h50d1736_1    conda-forge
cffi                      1.14.5           py38ha97d567_0    conda-forge
chardet                   4.0.0            py38h50d1736_1    conda-forge
click                     8.0.1            py38h50d1736_0    conda-forge
colour                    0.1.5                      py_0    conda-forge
geemap                    0.8.16             pyhd8ed1ab_0    conda-forge
...
```

Write `jupyter notebook` into the terminal. A notebook should open in your browser. You will need to set up the required libraries. Recall that *os* allows you to access the operating system where you are running Python, *ee* is the earth engine library, and *geemap* allows us to interface via Python. You import them using the `import` function.

The rest of the code will now run in the notebook. Because your local computer has to be able to access files, the `import` statement will add the package as a Python *object* (that is, a collection of data and methods) into the current running of the program.

To make sure you are using an updated `geemap package`, *uncomment* or remove the # in the last row before running the code. Once you update you can once again insert the # as once the package updates it will not need to be updated each time you run the code. You will need to restart the kernel for the update to take effect. Re-run the cells and you are now ready to begin working in the notebook.

```
 import os
import ee
import geemap
#geemap.update_package()
```

Python focuses on objects instead of what you may be familiar with as functions in other programming languages. Earlier I described it as an object-oriented programming language. You may recall from another chapter that a *class* is like a blueprint of a building. The building is the object but many buildings can be built from a set of blueprints right? The object in a specific instance or line of code is an instance of the class. Creating the object is called an *instantiation*.

After importing the geemap package, you are creating a new object instance of the class and we are calling it map. You access the attributes of objects using the object name map. Attributes may be data or method. Methods of an object are corresponding functions of that class.

The code below is declaring an object instance, which I’m calling `map`, and defining the attributes and methods in `geemap.map()`.You can set your variable to anything you would like, but be consistent. I suggest keeping it simple but informative and practical.

The default setting for geemap at the time of this writing is a world map. If you prefer to center your map in a specific country, you can indicate where to center the map using lat/long coordinates as well as a zoom level. This code shows how to center a map on the United States:

```
 map =geemap.Map(center=(40, -100), zoom=4)
map
```

# Navigating Geemap

[Figure 4-3](#ch04.xhtml_fig_3_the_layers_and_tools_icon) depicts the Layers and Tools icon on the far right of the map. Each layer of a map is actually its own database that holds collections of geographic data. These might be roads, buildings, streams and lakes, represented as a collection of points, lines, and/or polygons in vector data or imagery represented from raster data. The Layers icon will show you the different layers in your map allowing you to change opacity, toggle layers on and off and examine other attributes.

```
 Map = geemap.Map(center =(-118.243683, 34.052235), zoom=10)
map.basemap()
map
```

![The Layers and Tools icon](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_03.png)

###### Figure 4-3\. The Layers and Tools icon

The globe icon on the far left in [Figure 4-4](#ch04.xhtml_fig_4_search_location_data_using_gee_id) is the `Search location/data` function and is where you can find data to load onto your map by `name/address`, `lat-lon`, or by searching and importing data. We will explore more of these options as we build a few map layers, and I’ll show you some shortcuts to help you navigate the mapping canvas.

You can access `USGS Landsat` maps by entering the search parameters in geemap.

![Search location data using GEE ID](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_04.png)

###### Figure 4-4\. Search location data using GEE ID

To see what options are available for customizing your map and to read about available arguments and additional customization options, place your cursor within the parentheses of geemap.Map() and hit shift+tab. The text below the map in [Figure 4-5](#ch04.xhtml_fig_5_basemap_in_google_earth_engine) image is now visible. Here you can read information about available arguments and additional steps for further customization of the map.

![Basemap in Google Earth Engine](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_05.png)

###### Figure 4-5\. Basemap in Google Earth Engine

###### Note

Setting Lite_mode set to True generates a simpler map ([Figure 4-5](#ch04.xhtml_fig_5_basemap_in_google_earth_engine)) without Toolbar or Layers icons visible and only the ability to zoom in/out. The map in [Figure 4-5](#ch04.xhtml_fig_5_basemap_in_google_earth_engine) demonstrates what Lite_mode will yield. Simply delete or set to False to toggle between both options. If you want a clean visualization without other labels or icons--, this is the best way to achieve a simpler map.

# Basemaps

Revisiting [Figure 4-3](#ch04.xhtml_fig_3_the_layers_and_tools_icon) there is a Basemap prompt on the far right with a dropdown menu. The jupyter notebook contains the code and ability to scroll through available basemaps without writing code. Basemaps serve as the foundation for your data exploration. For example, if you are interested in showing hydrography, you likely won’t select a basemap depicting major roadways and highways. Depending on the data question or nature of the data, different geospatial information may become relevant. The basemap dictionary facilitates interaction with a `Tilelayer`, allowing connections with map services such as NASA’s [Global Imagery Browse Services](https://earthdata.nasa.gov/eosdis/science-system-description/eosdis-components/gibs) (GIBS) or [OpenStreetMap](https://www.openstreetmap.org/#map=5/37.996/-95.845). Basemaps are stored as raster or vector tiles for expediency and performance. Here is a link to available [Basemaps](https://ipyleaflet.readthedocs.io/en/latest/api_reference/basemaps.xhtml#basemaps-section).

The geemap package brings all the analytic functionality of google earth engine into ipyleaflet. Ipyleaflet is an interactive library that brings mapping into your notebook, allowing the dynamic updates you see in the maps as you update locations and zoom levels. The default map in geemap is Google Maps global view. Set add_google_map = False to use OpenStreetMap as the basemap. Advanced users have the option of creating their own TileLayer but a variety of other default basemaps are freely available in the [ipyleaflet](https://ipyleaflet.readthedocs.io/en/latest/api_reference/basemaps.xhtml) documentation.

Now that you know how to load a map into your notebook let’s get brave and start experimenting. The goal is to get curious and feel comfortable navigating the jupyter notebook and selecting different tools.

# LANDSAT 9

Let’s look at the Landsat 9 data (recently released as of early 2022). The ee.ImageCollection can be imported into jupyter notebook. We need to add this data layer to our map. To see how much of the dataset is available we can run the following code. By publication this number will be vastly larger.

What can the different visual parameters in a map tell us about the area we are viewing? First, we will need to upload the ee. Image first introduced earlier in the chapter in the GEE console.

```
 Collection = ee.ImageCollection('LANDSAT/LC09/C02/T1_L2")
print(collection.size().getInfo()
28224
```

For comparison, if we print the collection size for `LANDSAT/LC08/C02/T1_L2` it will yield 1,351,632 images!

We would like to create a median composite of the images. When working with an `ImageCollection` the goal is to composite them into a single image and yield the median value of the bands.

```
 median = collection.median()
```

The [bands](https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_L2#description) collected by Landsat 8 are applicable to Landsat 9 and we will need this data to apply scaling factors. Scaling factors are comparisons of linear distances to adjust for distortion of areas and angles based on the projection of the map. We derive them from the Scale and the Offset as shown in [Figure 4-6](#ch04.xhtml_fig_6_band_characteristics_of_landsat_8_9_data).

![Band characteristics of Landsat 8 9 data](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_06.png)

###### Figure 4-6\. Band characteristics of Landsat 8/9 data

In Python, we define the function by the keyword def. The function name is apply_scale_factors followed by the parameter (image). The colon is signaling where the function body begins marked by the indent. Inside the function body, the return statement determines the value to be returned. After the function definition is complete, calling the function with an argument returns a value.

Landsat sensors are the Operational Land Imager (OLI) and Thermal Infrared Sensor (TIRS). The OLI produces spectral bands 1-9 while TIRS consists of 2 thermal bands. We refer to them as SR_B and ST_B respectively.

```
 def apply_scale_factors(image):
   opticalBands = image.select('SR_B.').multiply(0.0000275).add(-0.2)
   thermalBands = image.select('ST_B.*').multiply(0.00341802).add(149.0)
   return image.addBands(opticalBands, None, True).addBands(thermalBands, None, True)
dataset = apply_scale_factors(median)
```

To understand why we can pick and choose the bands we include, think of them as having a spectral signature. Only the visible portion of the electromagnetic spectrum is visible–red, green, blue but if you would like to explore vegetation, near-infrared reflects more near the hear-infrared (NIR) band.

Natural color bands use SR_B4 for red, SR_B3 for green and SR_B2 for blue. Healthy vegetation will appear green, brown is less healthy, whitish gray are typically urban features and water will appear dark blue or black.

The near-infrared (NIR) composite uses near-infrared (SR_B5), red (SR_B4), and green (SR_B3). Areas in red have better vegetation health. Dark areas are water and urban areas are white.

Visualization parameters

```
 vis_natural = {
   'bands': ['SR_B4', 'SR_B3', 'SR_B2'],
   'min': 0.0,
   'max': 0.3,
}

vis_nir = {
   'bands': ['SR_B5', 'SR_B4', 'SR_B3'],
   'min': 0.0,
   'max': 0.3,
}
```

Adding data layers to map

```
 Map.addLayer(dataset, vis_natural, 'True color (432)')
Map.addLayer(dataset, vis_nir, 'Color infrared (543)')
Map
```

In [Figure 4-7](#ch04.xhtml_fig_7_different_band_combinations_of_landsat_8_9) I toggled the infrared layer to off so we can see the other bands more clearly. There appears to be cloud cover as well. Landsat 9 will resample every 16 days but since the satellite was recently launched there are not other layers available yet for us to select that might have less cloud cover. By the time the book is published you will likely see an improvised image.

![Different band combinations of landsat 8 9 ](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_07.png)

###### Figure 4-7\. Different band combinations of landsat 8/9

Hovering over the `toolbar` icon you will see the `layers` menu appear. You can change the opacity of any of the maps or deselect any layers you don’t want to view in the `Layers menu`. You can also click the gear icon to explore attributes.

```
 vis_params = [
   {'bands': ['SR_B4', 'SR_B3', 'SR_B2'], 'min': 0, 'max': 0.3},
   {'bands': ['SR_B5', 'SR_B4', 'SR_B3'], 'min': 0, 'max': 0.3},
   {'bands': ['SR_B7', 'SR_B6', 'SR_B4'], 'min': 0, 'max': 0.3},
   {'bands': ['SR_B6', 'SR_B5', 'SR_B2'], 'min': 0, 'max': 0.3},
]
```

To add labels for these layers we create a list and assign them to the layers.

```
 labels = [
   'Natural Color (4, 3, 2)',
   'Color Infrared (5, 4, 3)',
   'Short-Wave Infrared (7, 6 4)',
   'Agriculture (6, 5, 2)',
]

geemap.linked_maps(
   rows=2,
   cols=2,
   height="400px",
   center=[-3.4653, -62.2159],
   zoom=4,
   ee_objects=[dataset],
   vis_params=vis_params,
   labels=labels,
   label_position="topright",
)
```

Examining two more parameters in [Figure 4-8](#ch04.xhtml_fig_8_landsat_band_combinations), we can also see short-wave infrared where darker green indicates dense vegetation and urban areas are seen in blue and agriculture also depicting healthy vegetation as breen and bare earth as magenta.

![Landsat band combinations](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_08.png)

###### Figure 4-8\. Landsat band combinations

The National Land Cover database is an example of a Landsat-based examination of the imperviousness data layer for urban classes and of a decision tree classification for the rest.^([3](#ch04.xhtml_idm45052560148112))

Let’s apply our introduction to Google Earth Engine and geemap to begin exploring.

# The National Land Cover Database Basemap

Now that you are familiar with geemap, you can begin exploring a database freely available in GEE’s catalog: [The National Land Cover Database](https://www.usgs.gov/centers/eros/science/national-land-cover-database?qt-science_center_objects=0#qt-science_center_objects) (NLCD). Updated every 5 years, NLCD represents land cover for the United States. Land cover data includes spatial reference and land surface characteristics such as percent impervious surface, tree canopy cover, and additional patterns of biodiversity and climate changes.

## Accessing the Data

Navigate to the [Earth Engine Data Catalog](https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2016_REL?hl=en#description) and scroll to the NLCD_Releases/2019_REL/NLCD or the National Land Cover Database as shown in [Figure 4-9](#ch04.xhtml_fig_9_javascript_code_for_conversion_in_geemap). Earlier you noted that the EE catalog provides information on availability of data including the date ranges for collection, source of the data, `ee.Image snippet` for referring to the data you would like to bring into your map as well as a data description, information about the multispectral bands, and image properties.

![Javascript code for conversion in geemap](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_09.png)

###### Figure 4-9\. Javascript code for conversion in geemap

Run the code to generate a default map of the world.

```
 map = geemap.Map()  
map
```

Next, paste the javascript code from the google earth engine catalog into the box that populates when you select convert google earth engine javascript icon.

```
 // Import the NLCD collection.
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2019_REL/NLCD');

// The collection contains images for multiple years and regions in the USA.
print('Products:', dataset.aggregate_array('system:index'));

// Filter the collection to the 2016 product.
var nlcd2016 = dataset.filter(ee.Filter.eq('system:index', '2016')).first();

// Each product has multiple bands for describing aspects of land cover.
print('Bands:', nlcd2016.bandNames());

// Select the land cover band.
var landcover = nlcd2016.select('landcover');

// Display land cover on the map.
Map.setCenter(-95, 38, 5);
Map.addLayer(landcover, null, 'Landcover');
```

Once you hit convert, you will see the code update to python script as shown in [Figure 4-10](#ch04.xhtml_fig_10_earth_engine_data_catalog_entry_for_nlcd).

![](assets/geospatial_analytics_in_the_cloud_google_earth_en_10.png)

###### Figure 4-10\. Earth engine data catalog entry for NLCD

If the code does not update into a new cell in your jupyter notebook, you can cut and paste it into a new cell, and run the cell. The image will now appear as your map.

By selecting `landcover` layer and using the `builtin_legend` function you are able to add the NLCD legend onto your map.

```
 Map = geemap.Map()
Map.add_basemap('HYBRID')
landcover = ee.Image('USGS/NLCD_RELEASES/2019_REL/NLCD').select('landcover')
Map.addLayer(landcover, {}, 'NLCD Land Cover')
Map.add_legend(builtin_legend='NLCD')
Map
```

To discover which legends are available as defaults, run the following code:

```
 legends = geemap.builtin_legends
for legend in legends:
    print(legend)
```

## Building a custom legend

Although NLCD is a `built-in legend` option, you can convert a `landcover Class Table` (found within the EE data catalog) to a legend if one is not available, with the following code. Copy the text from the class table into the code cell below. More info on legends and how to customize them or build them manually can be found in geemap [documentation](https://geemap.org).

```
 map = geemap.Map()

legend_dict = {
    '11 Open Water': '466b9f',
    '12 Perennial Ice/Snow': 'd1def8',
    '21 Developed, Open Space': 'dec5c5',
    '22 Developed, Low Intensity': 'd99282',
    '23 Developed, Medium Intensity': 'eb0000',
    '24 Developed High Intensity': 'ab0000',
    '31 Barren Land (Rock/Sand/Clay)': 'b3ac9f',
    '41 Deciduous Forest': '68ab5f',
    '42 Evergreen Forest': '1c5f2c',
    '43 Mixed Forest': 'b5c58f',
    '51 Dwarf Scrub': 'af963c',
    '52 Shrub/Scrub': 'ccb879',
    '71 Grassland/Herbaceous': 'dfdfc2',
    '72 Sedge/Herbaceous': 'd1d182',
    '73 Lichens': 'a3cc51',
    '74 Moss': '82ba9e',
    '81 Pasture/Hay': 'dcd939',
    '82 Cultivated Crops': 'ab6c28',
    '90 Woody Wetlands': 'b8d9eb',
    '95 Emergent Herbaceous Wetlands': '6c9fb8'
}

landcover = ee.Image('USGS/NLCD/NLCD2019').select('landcover')
Map.addLayer(landcover, {}, 'NLCD Land Cover')

Map.add_legend(legend_title="NLCD Land Cover Classification", legend_dict=legend_dict)
Map
```

You can also add a map layer from the globe icon in [Figure 4-11](#ch04.xhtml_fig_11_inserting_basemaps_directly_onto_the_canvas_from_t). Once you locate the data catalog name it is a matter of searching for the map with the search location tool. If the map does not load when you select import, you may need to run the cell again.

![Inserting basemaps directly onto the canvas from the EE data catalog.](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_11.png)

###### Figure 4-11\. Inserting basemaps directly onto the canvas from the EE data catalog.

The [GEE catalog](https://developers.google.com/earth-engine/datasets/catalog) is extensive and by exploring different databases and datasets similarly to what you accomplished here you will be able to work with raster and vector data as well as upload your own data sources. There are many reasons you might see changes in vegetation. There have been wildfires destroying vegetation as well as resource exploitation in the Amazon rainforest.

# Leafmap: An Alternative to Google Earth Engine

Although the focus of this chapter is GEE I wanted to provide a short section on another option. Visualizing geospatial data outside of GEE does not have to be limiting! If you don’t have access to a GEE account or aren’t interested in working with GEE, you might want to consider using Leafmap. Leafmap is a Python package that lets you visualize interactive geospatial data in your jupyter notebook environment. It is based on the geemap package you have already experienced but as you will see in this section, provides access to geospatial data outside of the GEE platform. Its graphical user interface (GUI) reduces the amount of coding necessary.

Leafmap works with a variety of plotting *backends,* including ipyleaflet*.* (A backend, in this context, are internal code that runs on a server and receives client requests. Users don’t see it. Leafmap has a variety of open-source packages at its core and possesses capabilities for interactive mapping,

You can access the jupyter notebook Leafmap with the github link. Follow the [leafmap documentation](https://leafmap.org/installation/) for specific installation instructions depending on your version of Python. If you enter python and enter in the terminal it will remind you of the version you have installed.

This is important to remember in case you run into issues with your installation of packages. Jupyter notebook is a separate entity from your python environments. It is built to interact with 3 different coding languages, Julia, Python, and R. You have to tell the system which version of python you want--the *kernel* is how the notebook and python communicate.

```
 conda install leafmap -c conda-forge

conda create -n geo python=3.8
conda activate geo
conda install geopandas
conda install mamba -c conda-forge
mamba install leafmap xarray_leaflet -c conda-forge
pip install keplergl

conda install jupyter_contrib_nbextensions -c conda-forge
```

As before, to open the notebook, type `jupyter notebook` and hit enter. Now enter the following code into the notebook to reveal [Figure 4-12](#ch04.xhtml_fig_12_installing_basemaps_in_leafmap):

```
 From ipyleaflet import *
m = Map(center=[48.8566, 2.3522], zoom=10, height=600, widescreen=False,basemaps=basemaps.Stamen.Terrain)
m
```

![Installing basemaps in Leafmap](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_12.png)

###### Figure 4-12\. Installing basemaps in Leafmap

Changing the basemap is as easy as placing your cursor inside the basemap parentheses and selecting tab on the keyboard. [Figure 4-13](#ch04.xhtml_fig_13_changing_basemaps_in_leafmap) demonstrates what populates; ESRI is the selected basemap here, but you can scroll up and down until you find a suitable basemap. Be sure to explore.

![Changing basemaps in Leafmap](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_13.png)

###### Figure 4-13\. Changing basemaps in Leafmap

Another useful tool is the ability to preset zoom levels. When you run the cell in your notebook you will have the option of sliding between 3 different zoom levels.

```
 m.interact(zoom=(5,10,1))
```

![](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_inf.png)

###### Figure 4-14\.  

You can also provide a reference by inserting a minimap into your larger map, as shown in [Figure 4-15](#ch04.xhtml_fig_14_a_map_within_a_map_in_leafmap). To do so, enter the following code:

```
 minimap = Map(
    zoom_control=False, attribution_control=False, 
    zoom=5, center=m.center, basemap=basemaps.Stamen.Terrain
)
minimap.layout.width = '200px'
minimap.layout.height = '200px'
link((minimap, 'center'), (m, 'center'))
minimap_control = WidgetControl(widget=minimap, position='bottomleft')
m.add_control(minimap_control)
```

![A map within a map in leafmap](assets/geospatial_analytics_in_the_cloud_google_earth_en_187782_14.png)

###### Figure 4-15\. A map within a map in leafmap

# Summary

This chapter explored Google Earth Engine and some related tools, libraries, and packages that you can use to answer geospatial questions. Along with the associated notebooks, this chapter will be a handy reference for the projects in the next chapter. You have rendered visualizations and created maps on the canvas. Next you will begin analyzing these relationships and exploring tools to do some advanced analysis of your geospatial data.

# Resources

*   Wu, Q., (2020). geemap: A Python package for interactive mapping with Google Earth Engine. The Journal of Open Source Software, 5(51), 2305\. [https://doi.org/10.21105/joss.02305](https://doi.org/10.21105/joss.02305)

*   Wu, Q., Lane, C. R., Li, X., Zhao, K., Zhou, Y., Clinton, N., DeVries, B., Golden, H. E., & Lang, M. W. (2019). Integrating LiDAR data and multi-temporal aerial imagery to map wetland inundation dynamics using Google Earth Engine. Remote Sensing of Environment, 228, 1-13\. [https://doi.org/10.1016/j.rse.2019.04.015](https://doi.org/10.1016/j.rse.2019.04.015) ([pdf](https://gishub.org/2019_rse) | [source code](https://doi.org/10.6084/m9.figshare.8864921))

*   Jim Gray: From a talk given to National Resource Council Computer Science Telecommunications Board in Mountain View, CA 1.11.2007

^([1](#ch04.xhtml_idm45052560362352-marker)) Jim Gray, speech to the National Resource Council Computer Science Telecommunications Board, Mountain View, CA, January 11, 2007.

^([2](#ch04.xhtml_idm45052560631280-marker)) Wu, Q., (2020). geemap: A Python package for interactive mapping with Google Earth Engine. The Journal of Open Source Software, 5(51), 2305.[https://doi.org/10.21105/joss.02305](https://doi.org/10.21105/joss.02305)

^([3](#ch04.xhtml_idm45052560148112-marker)) Wu, Q., Lane, C. R., Li, X., Zhao, K., Zhou, Y., Clinton, N., DeVries, B., Golden, H. E., & Lang, M. W. (2019). Integrating LiDAR data and multi-temporal aerial imagery to map wetland inundation dynamics using Google Earth Engine. Remote Sensing of Environment, 228, 1-13\. [https://doi.org/10.1016/j.rse.2019.04.015](https://doi.org/10.1016/j.rse.2019.04.015) ([pdf](https://gishub.org/2019_rse) | [source code](https://doi.org/10.6084/m9.figshare.8864921))

# Chapter 5\. OpenStreetMap: Accessing Geospatial Data with OSMnx

[Open Street Map](https://wiki.openstreetmap.org/wiki/Main_Page) (OSM) is an editable geographic database of the entire world built by volunteers with an auspicious goal: to create geographic data and distribute it to all of us for free. You have interacted with OSM already on your smartphone if you use GPS for directions—or any location-enabled device. Python offers a package called [OSMnx](https://osmnx.readthedocs.io/en/stable/) that lets users create street networks and interact with and analyze otherwise “hidden” geographic information. You can find walkable, drivable, or bikeable urban networks for your own personal use or for research, such as to study characteristics of urban environments.

Personally, I think street networks are works of art. But their real use, which is perhaps underutilized, is adding geometric shapes to your built infrastructure. You can add `buildings` (`hospitals`, `schools`, `grocery` `stores` for example), `parks`, and other dataframes categorized as `edges`, `buildings`, or `area`. The term *building* is defined loosely, and there is a Wiki for [building tags](https://wiki.openstreetmap.org/wiki/Buildings). A great resource to find place names is [OSM Nominatim](https://nominatim.org/release-docs/latest/api/Overview/). You can also add points of interest, elevations, and much more.

At first glance, OSMnx might seem a bit technical and complicated. But as you build street networks with OSM in this chapter, you’ll learn to apply and interact with this powerful, customizable package.

OSM’s structure has a few rules, but they are relatively straightforward. For example, nodes can be arbitrary (*hashable*) Python objects, with both nodes and edges as optional key/value attributes. To view these optional values in their entirety, head over to either OSM [`map_features`](https://wiki.openstreetmap.org/wiki/Map_features) or [taginfo](https://taginfo.openstreetmap.org/tags) (or follow along in the text).

# Is hashable the same as immutable?

You might recall immutable objects as being values that do not change. Their value is set and you are unable to edit them. Think *tuples* like lists of days of the week, months of the year, etc.

If something is hashable, you are able to call hash() and its value will not change during its lifetime. This is important when creating key = value.

You can put a mutable object (like a list) inside a tuple. The tuple is still immutable, but you can change the list inside it, so it’s not hashable.

# Tags

Open Street Map applies a tag made up of a `key: value` pair.You will see these defined in the code cells we will write in this chapter. Their format is a *key* and its corresponding *value*, formatted as `key=value`. For example, if your key for a location is set to `highway` and the `value` is `residential`, you can tell that this is a road where people live.

A few examples of tags:

*   `surface=asphalt`
*   `highway=residential`
*   `building=commercial`

Depending on what you’re looking for, this level of granularity may be useful in your data exploration. I have used these tags to explore impervious surfaces in urban settings, for example. Impervious surfaces tend to trap heat, and places with a lot of them tend to have higher rates of flooding—important information when comparing the characteristics of different neighborhoods. As another example, you might simply want a map of all the buildings in a neighborhood. The default value `buildings = “all”` will then be uploaded. We’ll look at the utility of including tags in the code examples and sample notebook for this chapter.

OSMnx extracts OSM data and creates a routable [Python *networkx*](https://networkx.github.io/) object for working with complex networks. This is needed to convert edges and nodes from OSM as viewed in [Figure 5-1](#ch05.xhtml_fig_1_a_multi_digraph_of_chelsea_manhattan_s_walkable_st), to links and junctions characteristic of routable networks. These routable maps are a network with features such as travel time, speed limit, and shortest distance between locations allowing routing.^([1](#ch05.xhtml_idm45052560040032))

OSMnx automates several mapping capabilities, including downloads of geometries such as states, cities, neighborhoods, building footprints, customized street networks, and topology. In addition, OSMnx has built-in capabilities for analysis based on the foundation of graph theory. Simply defined, *graph theory* represents connections between elements and their location within spatial networks, including both nodes and edges. The networkx integration allows you to customize nodes and edges to hold a variety of data, images, graph algorithms, and network structures for analysis. Instead of solely geographic coordinates, vast amounts of information are stored for each location. We will begin exploring the types of data in just a few minutes. First, a brief introduction to what’s under the hood.

![A multi digraph of Chelsea Manhattan s walkable street network.](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_01.png)

###### Figure 5-1\. A multi-digraph of Chelsea Manhattan’s walkable street network.

[Figure 5-1](#ch05.xhtml_fig_1_a_multi_digraph_of_chelsea_manhattan_s_walkable_st) shows edges between nodes. This is a preview of what we will build later in the chapter. The nodes are corners connected by street segments, which are weighted by length in this example. (You could also weight them by travel time, for example). This is one way to calculate the shortest paths between two places. The data you are going to request in the next section will be in the format of a networkx multidigraph. *Multidigraphs* are abstract representations of objects or elements with multiple edges between the same nodes. They are directional, reflecting, for example, whether traffic on a specific city street is one-way or flows in both directions. Digraphs have edges that point from node to node, but not necessarily in both directions. Once you have multiple edges in parallel, you have a multidigraph.

Open street map is a wiki open-source editable geographic database. The conceptual model includes *nodes* that define points in space, *ways* defining linear features and boundaries, and *relations* that explain how nodes and ways work together. Think of a *node* like a coordinate defined by latitude and longitude, with the *way* representing a list of nodes (called a *polyline)* or the boundaries of a polygon.

You might initially think of these spatial networks as simple planes, but there are plenty of non-planar structures such as bridges, tunnels, and a variety of grade-separated structures like expressways, on and off ramps, and overpasses. You can evaluate these using topological measures and *metric structures*, or length and area described in spatial units (such as meters). The Wiki description defines the relationship between the landuse tag and the values available to be assigned to a key, as shown in [Figure 5-2](#ch05.xhtml_fig_2_example_of_the_tags_available_in_the_osm_database).

![Example of the tags available in the OSM database to describe land use](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_02.png)

###### Figure 5-2\. Example of the tags available in the OSM database to describe land use

Geographical questions often are defined based on a specific location and the real-world implications of gathering information: for example, land use, road surfaces, number and types of buildings or the location of community facilities such as museums, bars, or internet access. For example, your research question might be something like:

*   How many buildings of a certain type are in a specific city?

*   How many greenspaces or parks are located in a particular neighborhood

*   What is the industrial footprint of my city?

First, let’s explore the conceptual model, or structure, of OSM.

# A Conceptual Model of Open Street Map

The [OSM database](https://taginfo.openstreetmap.org/keys) contains more than 80,000 tag keys and 600 relation types, so you can define the appropriate granularity for your map. In this chapter you will learn how to access these features, customize them, add them to your map, and perform analyses. [Figure 5-2](#ch05.xhtml_fig_2_example_of_the_tags_available_in_the_osm_database) features a snapshot of different `landuse` values you can access by querying the database. You can access them [here](https://taginfo.openstreetmap.org/keys).

For example, you can identify a location and explore the distribution of farmland, commercial, or residential land use. Understanding the distribution of land use in an area might be important if you are interested in how much flooding occurs in an area or how to calculate storm run-off. The most popular tags in the database at this writing include data about buildings, highways, land surface, and waterways. To get started, let’s install OSMnx.

# Installing OSMnx

Install OSMnx to a unique environment within your terminal. As I’ve noted before, I create different environments as a simple way to address dependencies and updates. Another lesson learned the hard way--if you need to update the package, delete and reinstall it into your environment. I often delete environments after specific projects because they can take up significant space on your hard-drive if you create them willy nilly and let them sit there once no longer needed. This is easier if you name them with specificity. This seems to be the only way to be certain you have all of the dependencies also updated. If you receive a message in your code that a function has been deprecated, return to the [User reference](https://osmnx.readthedocs.io/en/stable/osmnx.xhtml) files for clarification.

In your terminal, enter:

```
conda config --prepend channels conda-forge
conda create -n ox --strict-channel-priority osmnx
Conda activate osmnx
```

I installed jupyter notebook and other packages outside of `osmnx` in my base environment, since I use them across multiple environments. You can do that as well or install jupyter into the same environment, along with any other dependencies you prefer.

# Reminder: installing jupyter notebook and pip in environment

```
conda install -c conda-forge notebook
conda install -c conda-forge nb_conda_kernels
conda install -c conda-forge notebook
conda install -c conda-forge nb_conda_kernels
conda install pip
```

If you want to see the packages installed with osmnx, after `conda activate env`, enter `conda list` into the terminal. If you forget the name of your environment you can write `conda env list` and view all of them. Here, I’ve created a unique environment called geopandas (abbreviated as geop).

```
(geop_env) MacBook-Pro-8:~ bonnymcclain$ conda list
# packages in environment at /Users/bonnymcclain/opt/miniconda3/envs/geop_env:
```

When you are ready to launch a notebook, type `jupyter notebook` into your terminal and a notebook will open.

# Choosing a location or place

You are using `OSMnx` to retrieve the OSM data and `Matplotlib` library to interact and visualize your data. To pass place_name, OSMnx uses OSM Nominatim API. The [Nominatim Documentation](https://nominatim.org/release-docs/develop/) includes an API reference guide to search for geocoding (see [Figure 5-3](#ch05.xhtml_fig_3_using_nominatim_to_query_an_api_request_for_place_)).

If you enter incorrect information (especially if seeking a neighborhood by name for example) you will likely get an error. [Nominatim](https://nominatim.openstreetmap.org/ui/search.xhtml) is a debugging interface for the search engine that will look for the place you are requesting. I start there to make sure I am querying correctly. Although you can add a place name as a string, it is best to check Nominatim and see how the location is listed to avoid conflicting or incorrect data. For example, I was looking for Brentwood, California, and got an error, so I ran it through Nomatim. It turned out that the boundaries were different for Brentwood as a neighborhood and for Brentwood’s administrative boundaries—and then there’s Brentwood Heights. I needed to make a minor adjustment in how I referred to the neighborhood.

![Using Nominatim to query an API request for place_name](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_03.png)

###### Figure 5-3\. Using Nominatim to query an API request for place_name

This will make more sense when we begin working with these relationships. Refer to the [OSMnx documentation](https://osmnx.readthedocs.io/en/stable/osmnx.xhtml) but you can also query directly inside of your code cell.

Select tab+shift in `ox.graph_from_place()` to display the `ne``twork_type`. Try the different options and see how the map changes. I can’t include every function and associated argument here, but let’s take some examples.

![Discovering arguments available within functions](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_04.png)

###### Figure 5-4\. Discovering arguments available within functions

The argument options for the function shown in [Figure 5-4](#ch05.xhtml_fig_4_discovering_arguments_available_within_functions) are:

*   **drive**: drivable public streets (not service roads)

*   **drive_service**: drivable public streets including service roads

*   **walk**: all streets and paths that pedestrians can use (ignores one-way directionality by always connecting adjacent
    nodes with reciprocal directed edges)

*   **bike**: all streets and paths that cyclists can use

*   **all**: download all (non-private) OpenStreetMap streets and paths

*   **all_private**: download all OpenStreetMap streets and paths, including
    private-access.

Let’s say you want a detailed street map of Los Angeles. You’ll begin by importing the required packages: `osmnx` and `matplotlib`. Include place_name and set it equal to the desired location (within quotations in code). If you’re looking at something more specific than city and state, the more detail you include, the better. Run the following code (it may take some time):

```
import osmnx as ox
import matplotlib.pyplot as plt #installs with osmnx
%matplotlib inline #this function creates the figure inside your notebook
place_name = 'Los Angeles,California,United States'
G = ox.graph_from_place(place_name,network_type="drive")
fig, ax = ox.plot_graph(G,figsize=(20,20),bgcolor='#FFFFFF',
    node_color='black', node_size=0)
```

Functions are written in the format `ox.module_name.function_name()`. This code snippet references the `osmnx.graph` module and the `graph_from_place` function. Most functions can be called with ox.function_name() only. This will retrieve the geocoded information from `Los Angeles`, `California`, `United States` along with drivable street network data within the boundaries.

Place the cursor inside the parentheses for `ox.graph_from_place` and hit tab+shift to see the arguments:

![](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_05.png)

Select the inverted chevron on the upper right corner to display the contents of the box. Scroll down and you will see Docstring.

# Explore the Code to Understand Arguments

Docstrings provide quick information about a class, function, or method. I look here for hints on how to formulate my query. Here is an example of the type of documentation available:

```
Docstring:
Create graph from OSM within the boundaries of some geocodable place(s).
The query must be geocodable and OSM must have polygon boundaries for the geocode result. If OSM does not have a polygon for this place, you can instead get its street network using the graph_from_address function, which geocodes the place name to a point and gets the network within some distance of that point.
If OSM does have polygon boundaries for this place but you're not finding it, try to vary the query string, pass in a structured query dict, or vary the which_result argument to use a different geocode result. If you know the OSM ID of the place, you can retrieve its boundary polygon using the geocode_to_gdf function, then pass it to the graph_from_polygon function.
```

Continuing to scroll down in the interface, you will see parameters. This section provides information about data types and how to complete the query. Not all parameters are needed depending on your query. If you leave them out, the defaults will be displayed.

```
Parameters
----------
query : string or dict or list
    the query or queries to geocode to get place boundary polygon(s)
network_type : string {"all_private", "all", "bike", "drive", "drive_service", "walk"}
    what type of street network to get if custom_filter is None
simplify : bool
    if True, simplify graph topology with the `simplify_graph` function
retain_all : bool
    if True, return the entire graph even if it is not connected.
    otherwise, retain only the largest weakly connected component.
truncate_by_edge : bool
    if True, retain nodes outside boundary polygon if at least one of
    node's neighbors is within the polygon
which_result : int
    which geocoding result to use. if None, auto-select the first
    (Multi)Polygon or raise an error if OSM doesn't return one.
buffer_dist : float
    distance to buffer around the place geometry, in meters
clean_periphery : bool
    if True, buffer 500m to get a graph larger than requested, then
    simplify, then truncate it to requested spatial boundaries
custom_filter : string
    a custom ways filter to be used instead of the network_type presets
    e.g., '["power"~"line"]' or '["highway"~"motorway|trunk"]'. Also pass
    in a network_type that is in settings.bidirectional_network_types if
    you want graph to be fully bi-directional.
```

Although the graph in [Figure 5-5](#ch05.xhtml_fig_5_street_networks_in_the_municipality_of_los_angeles) is rendered with a few lines of simple code, you can see there are a vast number of options for customization. Now that you have the series of nodes that display street networks in Los Angeles, you can instantiate different objects to calculate the shortest paths between two destinations. From there, you could gather information about the physical geography of an area or increase granularity to do geospatial analysis.

![Street networks in the municipality of Los Angeles generated by OSMnx](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_06.png)

###### Figure 5-5\. Street networks in the municipality of Los Angeles, generated by OSMnx

# Calculating Travel Times

You can also plot `networks` (where edges intersect) and calculate `free-flow travel time`, using the imputed maximum speed allowed on a specific highway type. In other words, when considering the maximum speed on a road, the time calculated to drive the distance is defined as free-flow. The osmnx.speed module calculates speed and travel times by providing kilometers per hour as speed_kph edge attributes. Complex networks are formed from the connections between nodes and edges. Analyzing these structures with the NetworkX python package allows you to view a node as an element and the connection between nodes as an edge to study their relationship.

```
osmnx.speed.add_edge_speeds(G, hwy_speeds=None, fallback=None, precision=1)
osmnx.speed.add_edge_travel_times(G, precision=1)
```

The documentation describes inputs as:

G

This represents the input graph

hwy_speeds

Mean speed value of all edges in highway type (if empty)

Fallback

A backup speed in case the road type has no pre-existing value

Precision

Rounding to desired decimal precision

Only the G, the networkx.Multigraph, is being passed into the function. If the origin (orig) and destination (dest) are both specified, you’ll get a single list of nodes in a shortest path from the source to the target. These routes are distinct to show how you can plot travel_times and edge_speeds to find the shortest routes between targets.

Enter the following code into your notebook in the cell below your map of Los Angeles. First here is the [NetworkX documentation](https://networkx.org/documentation/stable/tutorial.xhtml) for the function we will need to calculate shortest paths for calculating different routes.

```
osmnx.speed.add_edge_speeds(G, hwy_speeds=None, fallback=None, precision=1)
osmnx.speed.add_edge_travel_times(G, precision=1)
```

In case it isn’t clear, weight=w in our code is designating travel_time as the weight.

```
shortest_path(G, source=None, target=None, weight=None)
```

We are setting weight to equal w instead of the default None. Here’s what that looks like:

```
G = ox.add_edge_speeds(G)
G = ox.add_edge_travel_times(G)

w = 'travel_time'
orig, dest = list(G)[10], list(G)[-10]
route1 = nx.shortest_path(G, orig, dest, weight=w)
orig, dest = list(G)[0], list(G)[-1]
route2 = nx.shortest_path(G, orig, dest, weight=w)
orig, dest = list(G)[-100], list(G)[100]
route3 = nx.shortest_path(G, orig, dest, weight=w)

routes = [route1, route2, route3]
rc = ['r', 'y', 'c']
fig, ax = ox.plot_graph_routes(G, routes, route_colors=rc, route_linewidth=6, figsize=(30, 30),node_size=0,bgcolor='#FFFFFF')
```

[Figure 5-6](#ch05.xhtml_fig_6_calculating_shortest_distance_between_points_in_a) uses OSMnx’s color options as well. Color options can be described as an `attribute` value for each edge in a path. Attribute values can represent a property, like data about how the graph was constructed, the color of the vertices when the graph is plotted, or simply the weights of the edges in a weighted graph. In [Figure 5-5](#ch05.xhtml_fig_5_street_networks_in_the_municipality_of_los_angeles), the route_colors are represented as different colors for each route.

![Calculating shortest distance between points in a Los Angeles destination by computing weighted travel_times](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_07.png)

###### Figure 5-6\. Calculating shortest distance between points in a Los Angeles destination by computing weighted travel_times

The full street network does consume resources, so let’s select a specific neighborhood to get a more manageable visualization to query. In the code snippet that follows we designated Culver City California to include all the private roads within the city limits.

```
place name = 'Culver City, California, United States'
G = ox.graph_from_place(place_name, clean_periphery=False,network_type="all_private")
fig, ax = ox.plot_graph(G,figsize=(7,7),bgcolor='#FFFFFF',
     node_color="b",node_size=3)
```

![A neighborhood level street network map of Culver City California](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_08.png)

###### Figure 5-7\. A neighborhood-level street network map of Culver City, California

If you are curious about colorizing nodes or edges, you can explore [key:colour](https://wiki.openstreetmap.org/wiki/Key:colour) options on the `OpenStreetMap` Wiki page or the User reference documentation. [Figure 5-8](#ch05.xhtml_fig_8_key_colour_options_in_osm_not_exhaustive_but_used) shows the most common color codes but is certainly not exhaustive. The color variation is somewhat self explanatory but you can refer to the exact color on the wiki page [here](https://wiki.openstreetmap.org/wiki/Key:colour). I find the chart useful to grab color codes I use most frequently.

![key colour options in OSM not exhaustive but used often ](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_09.png)

###### Figure 5-8\. key-colour options in OSM (not exhaustive but used often)

You have built a few street networks and maps in OSMnx. Now let’s see what additional information you can extract.

# Basic Statistical Measures

Visualizing street networks is meaningful, but the OSMnx framework also allows you to generate descriptive geometric and topological measures. Topographic measures can offer insights such as the average number of nodes per street on average. (In this map that value is 2.945, suggesting that most intersections are likely either two-way or three-way.)

The function below calls for the projection graph allowing the node/edge geographic data files (gdfs) to become a graph and retain the ability to update coordinate reference system (CRS) attributes. This means that you have the flexibility of changing the projection within the code.

###### Tip

If you are passing an `area` argument and receive an error, you may have a “0” lurking somewhere, depending on the granularity of your data. For example, if you are specifically observing census tracts--not all tracts contain roads. If this is the case you likely don’t need the argument. This is specific to calling the `basic_stats` function. It is a weird artifact that will divide by “0” instead of ignoring the value. The `clean_int_tol` buffers nodes to a specific distance in the geometrical units of the graph--meters in this case.

`ox.b``asic_stats` provides information about the network we are viewing. Running the code that follows provides the information in the output.^([2](#ch05.xhtml_idm45052560662928))

```
# show some basic stats about the network
ox.basic_stats(G_proj, area=graph_area_m, clean_int_tol=15)
```

At a glance, you can determine the number of streets emerging from each node. Scanning the output below, the value is highlighted as 2.94 streets per node. If you are interested in density metrics, you can see that there are 41,398 intersections with a total of 11,394,128 meters of linear street distance. Specifically this represents a sum of total street length in an undirected representation of network, meaning directionality is not captured. You might also want to identify one-way and two-way streets: this would be important for driving directions but not as important for walking directions.

Topographic measures such as the average number of nodes per street on average are 2.945 suggesting most streets are likely either 2-way or 3-way intersections.

*How long is the average street?* It is a nice linear proxy for block size. The average block size in the city of Los Angeles is a little less than a mile. Here is the overall output of our statistics:

```
{'n': 49826, number of nodes in the network
 'm': 136981, number of edges in the network
 'k_avg': 5.49837434271264,graph’s average node degree
 'edge_length_total': 21039890.112000175,
 'edge_length_avg': 153.59714202699772,
 'streets_per_node_avg': 2.945129049090836,
 'streets_per_node_counts': {0: 0,
  1: 8428,
  2: 227,
  3: 27216,
  4: 13581,
  5: 354,
  6: 20},
 'streets_per_node_proportions': {0: 0.0,
  1: 0.16914863725765664,
  2: 0.004555854373218801,
  3: 0.5462208485529643,
  4: 0.27256853851402885,
  5: 0.007104724441054871,
  6: 0.0004013968610765464},
 'intersection_count': 41398,
 'street_length_total': 11394128.769000128,
 'street_segment_count': 72798,
 'street_length_avg': 156.51705773510437,
 'circuity_avg': 1.0470018615558232,
 'self_loop_proportion': 0.00101651144262205,
 'clean_intersection_count': 37293,
 'node_density_km': 31.18238671605815,
 'intersection_density_km': 25.90792849659566,
 'edge_density_km': 13167.302009708937,
 'street_density_km': 7130.737558052535,
 'clean_intersection_density_km': 23.338914378074833}
```

You can also measure the area your network covers in square meters:

```
G_proj = ox.project_graph(G)
nodes_proj = ox.graph_to_gdfs(G_proj, edges=False)
graph_area_m = nodes_proj.unary_union.convex_hull.area
graph_area_m
```

1597889233.229888

According to these results, the area of Los Angeles is approximately 1.5 billion square meters.^([3](#ch05.xhtml_idm45052559896144))

# Customizing Your Neighborhood Maps

Here is where you can create street network maps and automatically download and compare them.

## Geometries from place

```
place = "Culver City, California"
tags = {"building": True}
gdf = ox.geometries_from_place(place, tags={'building':True})
gdf.shape
```

I am defaulting to #FFFFFF (white) as a background color to make the map more easily printable. Go ahead and see what you can create. [Figure 5-9](#ch05.xhtml_fig_9_using_place_to_call_a_specific_geometry_by_locatio) shows the city geometry with building footprints.

```
fig, ax = ox.plot_geometries(gdf, figsize=(10, 10),bgcolor='#FFFFFF')
```

![Using place to call a specific geometry by location](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_10.png)

###### Figure 5-9\. Using place to call a specific geometry by location

## Geometries from address

Perhaps you have geographic coordinates for a location to explore. You can do that by passing those coordinates to the `geometries_from_address` function ([Figure 5-10](#ch05.xhtml_fig_10_viewing_amsterdam_by_geographic_coordinates_and_ep)). All of the geometries will transform to the CRS you select.

Here is the code that generates the map.

```
gdf=ox.geometries.geometries_from_address((52.3716,4.9005),dist=15000, tags={'natural':'water','highway':''})
gdf.to_crs(epsg=28992, inplace=True)
gdf.plot(figsize=(16,16))
```

![Viewing Amsterdam by geographic coordinates and EPSG projection](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_11.png)

###### Figure 5-10\. Viewing Amsterdam by geographic coordinates and EPSG projection

You can also change the arguments to explore other geographies. Make sure to change the projection for the highest level of accuracy. As you recall, the earth is not a perfect sphere so we need to select the best projection for the geographical area of interest to minimize distortion.*This* *is just a friendly* *reminder*.The following code includes additional tags:

```
gdf=ox.geometries.geometries_from_address(('Manhattan, NY'),dist=15000, tags={'natural':'water','building':'commercial','landuse':'commercial','landuse':'residential','highway':'unclassified','highway':'primary'})
gdf.to_crs(epsg=2263,inplace=True)
gdf.plot(figsize=(20,29))
```

[Figure 5-11](#ch05.xhtml_fig_11_using_tags_to_add_features_to_a_map) shows the output of this code. Thanks to the tags, this map shows water, commercial buildings, commercial and residential land use, and highways.

![Using tags to add features to a map ](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_12.png)

###### Figure 5-11\. Using tags to add features to a map

In the next example, you’ll use `custom_filter` to query specific *ways* to include in your graph, such as “`motorway`.” Specifying what you want with `custom_filter` will significantly reduce the resources needed to assemble the graph.

The terms `motorway_link` and `trunk_link` have specific meanings in OSM (as [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Tag:highway%3Dtrunk_link) explains). They describe how highways are connected: for example, on and off ramps ([Figure 5-12](#ch05.xhtml_fig_12_motorways_in_madrid_using_a_custom_filter_cf_to)).

Input the following code:

```
cf = '["highway"~"motorway|motorway_link|trunk|trunk_link"]'
G = ox.graph_from_place("Madrid", network_type="drive", custom_filter=cf)
fig, ax = ox.plot_graph(G, node_size=3,node_color='black',edge_linewidth=3,bgcolor='#FFFFFF')
```

The output ([Figure 5-12](#ch05.xhtml_fig_12_motorways_in_madrid_using_a_custom_filter_cf_to)) shows a map of only the motorways in Madrid, Spain.

![Motorways in Madrid using a custom filter cf to only query motorways](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_13.png)

###### Figure 5-12\. Motorways in Madrid using a custom filter (cf) to only query motorways

To appreciate the motorway in context, you can readily bring up a more detailed map of Madrid ([Figure 5-13](#ch05.xhtml_fig_13_building_footprints_in_madrid_spain)) using the following code:

```
place = "Madrid, Spain"
tags = {"building": True}
gdf = ox.geometries_from_place(place, tags)
fig, ax = ox.plot_footprints(gdf, figsize=(20, 20),alpha=1,color='black',bgcolor='#FFFFFF',save=True,filepath='settings.imgs_folder/image.png',show=True,dpi=600)
```

It is important to save your files, and you can see how to do this in the code above. I am using the default `filepath`, but you can specify a precise folder or location such as your downloads folder.

![Building footprints in Madrid Spain](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_14.png)

###### Figure 5-13\. Building footprints in Madrid, Spain

[Figure 5-14](#ch05.xhtml_fig_14_networkx_function_brings_all_the) is an example of downloading the whole network (network_type=’drive’) in the absence of a filter or customization. These renderings can be quite artistic and integrated into cartography and mapmaking or commercial products.

```
import osmnx as ox
import networkx as nx
import matplotlib.pyplot as plt
%matplotlib inline 
place_name = 'Madrid,Spain'
G = ox.graph_from_place(place_name,network_type="drive")
fig, ax = ox.plot_graph(G,figsize=(20,20),bgcolor='#FFFFFF',
    node_color='black', node_size=0)
```

![](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_15.png)

###### Figure 5-14\. Networkx function brings all the networks into the graph

The last graph in this chapter is a different value for `network_type` as “all”. [Figure 5-15](#ch05.xhtml_fig_15_paris_france_observed_in_network_type_all_in_o) shows what happens to the output if you change the geocode queries by swapping out the string (“all_private”, “all”, “bike”, “drive”, “drive_service”, “walk”). You can experiment by choosing the other network_type options and observing how the output changes.

```
G = ox.graph_from_place(
    "Paris, France",network_type="all",
    retain_all=False,
    truncate_by_edge=True,
    simplify=True,

)

fig, ax = ox.plot_graph(G, figsize=(20, 20),node_size=0, edge_color="#111111", edge_linewidth=0.7,bgcolor='#FFFFFF')
```

![Paris France observed in network_type all in OSMnx](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_16.png)

###### Figure 5-15\. Paris, France, observed in network_type=’all’ in OSMnx

# Conclusion

Now that you have explored OpenStreetMap and learned how to generate street networks across the world, I want to show you how to integrate this new skill with `QGIS` (open source).

Open `QGIS`, and select `Vector` in the toolbar and you will see `Quick OSM` ([Figure 5-16](#ch05.xhtml_fig_16_integrating_osm_key_value_pairs_in_qgis)). `QuickOSM` allows you to run these quick queries in the console and display results directly on a canvas.

Getting access to the level of data in GIS format within `QGIS` allows you to select a variety of amenities to include in a single map layer. This is an opportunity to explore the key:value relationships outside of a notebook as your questions grow in scope.

![Integrating OSM key value pairs in QGIS](assets/openstreetmap_accessing_geospatial_data_with_osmn_311810_17.png)

###### Figure 5-16\. Integrating OSM key:value pairs in QGIS

Open Street Map contains a wealth of open-source geospatial data that you can access, model, project, visualize, and use to explore. real-world street networks as e. For example, points of interest (poi), building locations, elevations, are also available. I hope you will continue to explore.

^([1](#ch05.xhtml_idm45052560040032-marker)) Aric A. Hagberg, Daniel A. Schult and Pieter J. Swart, [“Exploring network structure, dynamics, and function using NetworkX”](http://conference.scipy.org/proceedings/SciPy2008/paper_2/), in [Proceedings of the 7th Python in Science Conference (SciPy2008)](http://conference.scipy.org/proceedings/SciPy2008/index.xhtml), Gäel Varoquaux, Travis Vaught, and Jarrod Millman (Eds), (Pasadena, CA USA), pp. 11–15, Aug 2008.

^([2](#ch05.xhtml_idm45052560662928-marker)) If you would like the details behind these calculations and a case study, see Boeing, G., 2017\. [“OSMnx: New Methods for Acquiring, Constructing, Analyzing, and Visualizing Complex Street Networks.”](https://www.researchgate.net/publication/309738462_OSMnx_New_Methods_for_Acquiring_Constructing_Analyzing_and_Visualizing_Complex_Street_Networks)  *Computers, Environment and Urban Systems* 65, 126-139. doi:10.1016/j.compenvurbsys.2017.05.004\. The user reference also provides a summary of the dictionary with attributes included.

^([3](#ch05.xhtml_idm45052559896144-marker)) This is higher than the 1.3 billion square meter estimate you’ll see if you look this up on Google, but perhaps our boundary includes edges outside of official boundaries.

# Chapter 6\. ArcGIS Python API

The suite of client software and GIS developed by ESRI, the global leader in GIS, is known as ArcGIS. It’s not open-source, but ESRI’s leadership in the industry has produced free tutorials and quite a bit of free content and tutorials that you can access and explore. In this chapter I will share a few learning resources, accessible tools, and information that you can access with the ArcGIS Python API.

ArcGIS Python API is an application programming interface and Python package in one and allows users to query for information hosted in ArcGIS Online or ArcGIS Enterprise. You’ll need to use a Jupyter Notebook and ArcGIS Online to follow along.

# How does the ArcGIS Python API work?

To access and extend the standard library of Python, the ArcGIS Python API download allows access to additional modules available by dot notation. You can explore them in the [documentation](https://pro.arcgis.com/en/pro-app/latest/arcpy/get-started/installing-python-for-arcgis-pro.htm) and I will provide more information as we use them in our coding.

*   `Arcgis.gis` (connects you to ArcGIS online)

*   `Arcgis.features` (functions for working with groups of geographic elements)

*   `Arcgis.geometry` (allows input and output of different geometries (point or polygon for example)

*   `Arcgis.geocoding` (assigns location coordinates for map visualization)

*   `Arcgis.geoenrichment` (adding attributes to an area)

I use open-source or low-cost options when teaching geospatial skills, to make this knowledge accessible to as many people as possible. Since the majority of ESRI users are professional or enterprise subscribers, few understand the cost-burden for personal use. Whatever you choose, please read the documentation carefully before using it to avoid unintended costs.

## Installing ArcGIS API and Python Distribution with Conda

The ArcGIS API is distributed as the `arcgis` package and is installed in the following example via conda, the suggested protocol. Conda is platform-agnostic and was created for Python programs, although it now distributes software across many languages.

Although ArcGIS Pro is only for Windows, the API lets non-Windows users access ArcGIS features without having to open up a Windows environment. I am going to assume that if you already have a full ArcGIS Pro license you can follow along with the documentation to readily install [Python Package Manager or Python Command Prompt](https://developers.arcgis.com/python/guide/install-and-set-up/#Get-Conda-with-Anaconda-for-Python-Distribution). To use the Pro license and work within your desktop environment with the API, you need to install ArcGIS on the same computer where you are running the commands.

If you are like me and have an ArcGIS Pro account but prefer to work in MacOS, you can use ArcGIS Pro offline. To do so, sign into your ArcGIS Pro account and, under `Settings >> Licenses`, check the box.

Next, open your terminal. I suggest creating an environment for downloading ArcGIS. (As you may recall, environments allow you to install compatible versions of packages.) Here, I am calling my environment `esriENV`.

# Troubleshooting Tip

Although it is possible to update individual packages within an environment, if I generate persistent errors when working in an environment–I delete the whole thing and recreate it from scratch. Here is a new python package `geospatial` with commonly used packages that you might want to consider adding to any created space:

```
mamba install -c conda-forge geospatial
```

To create your environment and install the packages required for this notebook, enter the code below; instead of `myenv`, insert the name of your environment.

```
conda create --name myenv
```

To create an environment and include a specific version of Python to address package dependencies, enter the code below in the terminal:

```
#conda create --name myenv python=x.x
conda create --name esriENV python=3.9
```

Now you must activate your new environment. Although you only have one channel or place to host installed packages at the moment, `conda-forge`, I want all the dependencies that I need for installed packages to come from the conda-forge channel unless they only exist on `default` channels.

Alternatively, you may want to have the newest versions of packages on any channel in your list. If this is the case use conda config --set channel_priority `strict`.

```
conda activate esriENV
#conda config --set channel_priority strict
```

You are ready to install your packages:

```
conda install -c esri arcgis
```

Next, you will need to install the Jupyter Notebook; IPython kernel, to execute the python backend in jupyter within a conda environment; and Jupyter Notebook extensions to simplify coding tasks, for example autocompletion.

```
conda install -c conda-forge notebook
conda install -c conda-forge nb_conda_kernels
conda install -c conda-forge jupyter_contrib_nbextensions
```

In your terminal, activate the ArcGIS environment using the name you gave it:

```
Conda activate esriENV
```

Once the packages are downloaded, you can once again open a Jupyter Notebook from your terminal, so you can document your work and evaluate the output step-by-step:

```
jupyter notebook 
```

The notebook will be installed along with the API and open in a new window.

## Connecting to the ArcGIS Python API

Now that you’re finished installing, it’s time to log in. In the next section, I’ll show you how to log in anonymously; the section after that explains how to log in with a developer or individual account.

### Connecting to ArcGIS Online as an anonymous user

There are many ways to gain access to parts of ArcGIS for minimal or no charge. Even without an ArcGIS account. you can use the resources, create maps, and share them, but with limited functionality. You can explore the options in Jupyter Notebook by running the code or exploring [here](https://developers.arcgis.com/python/guide/working-with-different-authentication-schemes/). Another benefit of a public account is that it allows anonymous access.

You’ll start by importing the Python API into your Jupyter Notebook. In this example, you’ll be using a public account, so only free resources will be shown. No problem—there is a lot here for you to explore. To import GIS from the gis module, run:

```
from arcgis.gis import GIS

gis = GIS()
```

### Connecting to ArcGIS User account with credentials

If you have a user account, you can log in one of two ways: using the built-in login or using an API key. The advantage of logging in is that you can save any maps you create to your account.

Either way, you’ll first need to import GIS using your terminal:

```
from arcgis.gis import GIS
```

To use the built-in login, run:

```
 gis = GIS(username="someuser", password="secret1234")
```

To log in with an API key, use the following code (I’ve shortened the token):

```
gis = GIS(api_key="Request YOUR KEY AND INSERT IT HERE",
              referer="https")
```

When you connect with credentials and run the cell, the output will be your organization’s ArcGIS Online username.

```
gis = GIS(username="datalchemy", password="xxx")
gis
```

GIS @ [https://datalchemy.maps.arcgis.com](https://datalchemy.maps.arcgis.com/)

You can also log in with your password protected if you have an account and a login URL (listed in your organization’s settings):

```
import arcgis
import getpass
username = input ("Username:")
password = getpass.getpass ("Password:")

gis = arcgis.gis.GIS("https://datalchemy.maps.arcgis.com", username, password)
```

Once you run the cell, a box will prompt you to enter your username and password.

```
Username:datalchemy
Password:········
```

Now you’re ready to explore some layers of imagery.

# Exploring Imagery Layers: Urban Heat Island Maps

[Figure 6-1](#ch06.xhtml_fig_1_map_of_chicago_gis_map) is a map of Chicago that I’ve named `map1`.The designation is arbitrary: you may name your maps according to your preferences, but the point is to avoid confusion when writing code that involves multiple maps. It is common to designate a map variable with an integer following or simply `m`. It needs to be distinct from the map() function. You can generate `map1` by running the following code in your Jupyter Notebook:

```
map1 =gis.map("Chicago,Illinois")
map1
```

# Help

To access ArcGIS Online’s help function, type:

```
gis?
```

In addition, if you type a dot and hit tab, a dropdown menu will display additional properties that you can click for more information:

```
gis = GIS.
```

![Map of Chicago gis.map ](assets/arcgis_python_api_420908_01.png)

###### Figure 6-1\. Map of Chicago gis.map()

This centers your map on Chicago, Illinois. You can set the area your map covers, called its *extent*, by zooming in on a specific location or by drawing a polygon.

Now you can try layering some attributes onto your map. *Imagery layers* display data from image services. These resources allow you to apply rules to how images are displayed. You can search for them by identifying the item type as `Imagery Layer`.

You can use search terms in `gis.content.search()` to describe the features you would like to include in your map. Creating a variable assigned to `gis.content.search` allows you to find available feature layers or other `item_type` data. Using the code snippet below, you can explore available Landsat 9 satellite views for your Imagery layer. Different imagery layers have different properties. Here, I’ve restricted the search to the two options shown in [Figure 6-2](#ch06.xhtml_fig_2_searching_with_gis_content_search_for_landsat_9_vi), which are the publicly available feature layers with the indicated terms:

```
from IPython.display import display

items = gis.content.search("Landsat 9 Views", item_type="Imagery Layer", max_items=2)
for item in items:
    display(item)
```

![Searching with gis.content.search for Landsat 9 views](assets/arcgis_python_api_420908_02.png)

###### Figure 6-2\. Searching with gis.content.search for Landsat 9 views

`Item_type` in the code block includes web scenes,feature layers, geospatial data, basemaps, and interactive 3D environments with terrain. You can see more about items and item types in the [documentation](https://developers.arcgis.com/rest/users-groups-and-items/items-and-item-types.htm).

*Web scenes* let you visualize and analyze geospatial content containing all configuration settings, such as a basemap, styling, and extent. To explore these, you can substitute “web scene” for `item_type`.

We’ll use web scenes to explore heat islands in Chicago. According to the [US Environmental Protection Agency](https://www.epa.gov/heatislands) (EPA), *heat islands*

are urbanized areas that experience higher temperatures than outlying areas. Structures such as buildings, roads, and other infrastructure absorb and re-emit the sun’s heat more than natural landscapes such as forests and water bodies. Urban areas, where these structures are highly concentrated and greenery is limited, become “islands” of higher temperatures relative to outlying areas.

Urban heat island severity measures how city infrastructure absorbs and re-emits this heat.

To locate the image server URL and begin exploring heat islands on your map, click the title (“Urban Heat Islands”) in your search results, or pull up a list by calling `img_svc_url` in the next cell. .

```
img_svc_url = 'https://server6.tplgis.org/arcgis6/rest/services/heat_severity_2019/ImageServer'
[<Item title:"Urban Heat Island Severity for U.S. cities - 2019" type:Imagery Layer owner:TPL_GIS_Support>,
 <Item title:"Multispectral Landsat" type:Imagery Layer owner:esri>]
```

You can try raster functions with this code (more about raster functions in the next section):

```
from arcgis.raster import ImageryLayer
landsat_urbanheat = ImageryLayer(img_svc_url)
landsat_urbanheat.properties.name

'Heat_severity_2019'
```

We have accessed the Urban Heat Island Severity imagery layer. Now we simply add it to our map of Chicago.

```
map = gis.map('Chicago', zoomlevel=13)
map

map.add_layer(landsat_urbanheat)
```

The landsat_urbanheat layer is now added to your map, which should look similar to [Figure 6-3](#ch06.xhtml_fig_3_the_map_layer_added_to_the_map_extent).

![The map layer added to the map extent](assets/arcgis_python_api_420908_03.png)

###### Figure 6-3\. The map layer added to the map extent

Provide the url for the Multispectral Landsat:

```
img_svc_url ='https://landsat2.arcgis.com/arcgis/rest/services/Landsat/MS/ImageServe'
from arcgis.raster import ImageryLayer
landsat_ms = ImageryLayer(img_svc_url)
landsat_ms.properties.name
```

We have added the imagery layer from the `url` and assigned it to the variable `landsat_ms`. The last line of code simply confirms the name of the layer.

This should generate the following output:

```
'Landsat/MS'
```

A description of the image layer is also available with a simple line of code:

```
landsat_ms.properties['description']
```

The output is detailed:

```
'Multispectral Landsat image service covering the landmass of the World. This service includes scenes from Landsat 8 and Global Land Survey (GLS) data from epochs 1990, 2000, 2005 and 2010 at 30 meter resolution as well as GLS 1975 at 60 meter resolution. GLS datasets are created by the United States Geological Survey (USGS) and the National Aeronautics and Space Administration (NASA) using Landsat images. This service can be used for mapping and change detection of urban growth, change of natural resources and comparing Landsat 8 imagery with GLS data.  Using on-the-fly processing, the raw DN values are transformed to scaled (0 - 10000) apparent reflectance values and then different service based renderings for band combinations and indices are applied. The band names are in line with Landsat 8 bands; GLS data band names are mapped along the same lines.'
```

To explore additional raster function objects, visit [Common Data Types Documentation](https://developers.arcgis.com/documentation/common-data-types/raster-function-objects.htm). I also recommend keeping the ArcGIS Python API reference [guide](https://developers.arcgis.com/python/guide/raster-analysis-advanced-concepts/) handy as you learn about raster functions and imagery layers.

## Raster functions

Raster functions process pixels from an image to one or more rasters without the need to download or create intermediate files for analysis. Access to raster functions is limited without additional credentials, but you still have the opportunity to explore landsat multispectral imagery.

This time, we’ll explore a map of Los Angeles, working our way through a few highlights. Here, you’ll need [Bokeh](https://docs.bokeh.org/en/latest/index.xhtml), an interactive visualization library for generating interactive plots and dashboards.

In your terminal, enter:

```
conda install -c conda-forge bokeh
```

Then activate your `env` and open a Jupyter Notebook:

```
from arcgis.gis import GIS
from arcgis.geocoding import geocode
from arcgis.raster.functions import *
from arcgis import geometry
import ipywidgets as widgets

import pandas as pd
```

You’ll run another search in `gis.content.search()``.` This time, you’re looking for images outside of your organization (if you have created one) by indicating `outside_org=True`:

```
landsat_item = gis.content.search("Landsat Multispectral tags:'Landsat on AWS','landsat 9', 'Multispectral', 'Multitemporal', 'imagery', 'temporal', 'MS'", 'Imagery Layer', outside_org=True)[0]
landsat = landsat_item.layers[0]
df = None
```

![Multispectral Landsat imagery layer by ESRI](assets/arcgis_python_api_420908_04.png)

###### Figure 6-4\. Multispectral Landsat imagery layer by ESRI

Your search results should include Multispectral Landsat, shown in [Figure 6-4](#ch06.xhtml_fig_4_multispectral_landsat_imagery_layer_by_esri).^([1](#ch06.xhtml_idm45052559740272)) To view the `landsat_item`, call it in a cell:

```
landsat_item
```

For additional information, click on it or run the following code:

```
from IPython.display import HTML
HTML(landsat_item.description)
```

This map features *multispectral bands of light*, which are detected with instruments more sensitive than the human eye. Multispectral bands capture image data within specific wavelength ranges across the electromagnetic spectrum to highlight different land-cover features. You can examine the name of each band, its minimum and maximum wavelengths, and other properties:

```
pd.DataFrame(landsat.key_properties()['BandProperties'])
```

The bands indicate details related to land mass, vegetation and other types of land cover. [Table 6-1](#ch06.xhtml_table_1_multispectral) represents the partial output from the code.^([2](#ch06.xhtml_idm45052560711664))

Table 6-1\. Multispectral and Thermal Infrared Sensor Bands

| Bands | Wavelength (micrometers) | Resolution (meters) |
| --- | --- | --- |
| Band 1 - Coastal aerosol | 0.43-0.45 | 30 |
| Band 2 - Blue | 0.45-0.51 | 30 |
| Band 3 - Green | 0.53-0.59 | 30 |
| Band 4 - Red | 0.64-0.67 | 30 |
| Band 5 - Near Infrared (NIR) | 0.85-0.88 | 30 |
| Band 6 - SWIR 1 | 1.57-1.65 | 30 |
| Band 7 - SWIR 2 | 2.11-2.29 | 30 |
| Band 8 - Panchromatic | 0.50-0.68 | 15 |
| Band 9 - Cirrus | 1.36-1.38 | 30 |
| Band 10 - Thermal Infrared (TIRS) 1 | 10.6-11.19 | 100 |
| Band 11 - Thermal Infrared (TIRS) 2 | 11.50-12.51 | 100 |

Create the map using your Jupyter Notebook:

```
landsat = landsat_item.layers[0]
landsat

m = gis.map('los angeles')
m
```

Now add the feature layer:

```
m.add_layer(landsat)
```

![Los Angeles map created using multispectral Landsat data](assets/arcgis_python_api_420908_05.png)

###### Figure 6-5\. Los Angeles map created using multispectral Landsat data

You can now view your map ([Figure 6-5](#ch06.xhtml_fig_5_los_angeles_map_created_using_multispectral_landsa)). You can also begin using raster functions. Here, you’ll use a raster function to highlight color visualizations in your map. For example, `color infrared` shows bright red bands to indicate healthy vegetation, while `natural color` shows topography as we typically see it–green vegetation, blue water, brown soil. Many of the options are available with a *dynamic range adjustment* (DRA), to enhance details and improve visibility when being matched to the range of your computer or other device. You can use the following code to generate a list of available raster functions, as shown in the output below:

```
for rasterfunc in landsat.properties.rasterFunctionInfos:
    print(rasterfunc.name)

Agriculture with DRA
Bathymetric with DRA
Color Infrared with DRA
Geology with DRA
Natural Color with DRA
Short-wave Infrared with DRA
Agriculture
Bathymetric
Color Infrared
Geology
Natural Color
Short-wave Infrared
NDVI Colorized
Normalized Difference Moisture Index Colorized
NDVI Raw
NBR Raw
None
```

Getting familiar with a few of these functions should pave the way for you to take a deeper look at other options in your independent explorations.

Let’s try viewing `co``lor_infrared`. You’ll use the `apply` function:

```
From arcgis.raster.functions import apply
Color_infrared = apply (landsat, 'Color Infrared with DRA')
```

To visualize the map, call the map function:

```
m = gis.map('los angeles')
m.add_layer(color_infrared)
m
```

Healthy vegetation is now shown in bright red ([Figure 6-6](#ch06.xhtml_fig_6_los_angeles_viewed_with_color_infrared)).

![Los Angeles viewed with color_infrared](assets/arcgis_python_api_420908_06.png)

###### Figure 6-6\. Los Angeles viewed with color_infrared

The best raster function for viewing vegetation is often the Normalized Difference Vegetation Index (NDVI). [Figure 6-7](#ch06.xhtml_fig_7_los_angeles_ndvi) demonstrates the `NDVI colorized` function, showing vegetation in green.

```
ndvi_colorized = apply(landsat, 'NDVI Colorized')
ndvi_colorized
```

![Los Angeles NDVI](assets/arcgis_python_api_420908_07.png)

###### Figure 6-7\. Los Angeles NDVI

You have learned how to search for images and feature layers, and how to apply raster functions to a specific location to highlight specific features. Next, we will explore attributes and take a look at the `arcgis.geometry` module.

# Exploring Image Attributes

In this section, you’ll explore the geometry of your Los Angeles map using the ArcGIS raster module [`get_samples`](https://developers.arcgis.com/python/api-reference/arcgis.raster.toc.xhtml?highlight=get_samples). This module lets you view sample point locations, spatial resolutions and pixel values for a selected geometry. It’s an example of the [ArcGIS REST API](https://landsat2.arcgis.com/arcgis/rest/services/Landsat/MS/ImageServer), which provides information about the architecture of web applications. In contrast to the general ArcGIS API documentation, which is focused primarily on access points, the [ArcGIS REST API documentation](https://server6.tplgis.org/arcgis6/sdk/rest/index.xhtml#/Image_Service/02ss00000021000000/) provides a view of application development and is helpful in understanding different functions. It also [describe](https://developers.arcgis.com/python/guide/raster-analysis-advanced-concepts/)[s the arguments](https://developers.arcgis.com/python/guide/raster-analysis-advanced-concepts/) that the `get_samples` operation can call.

```
get_samples(geometry, geometry_type=None, sample_distance=None, sample_count=None, mosaic_rule=None, pixel_size=None, return_first_value_only=None, interpolation=None, out_fields=None, slice_id=None)
```

Here we indicate the geometry and sample count and return information about the image attributes. This will return information about the image attributes, based on the extent you define–in this case, Los Angeles:

```
import arcgis
g = arcgis.geometry.Geometry(area['extent'])
```

Why geometry? When you create 3D models, data points like altitude and sun azimuth are useful in calculating `hillshade`. When working with hillshade function, you are basically taking a 2-dimensional surface and rendering it as 3-dimensional realistic terrain.

Next, indicate the geometry and sample count:

```
samples = landsat.get_samples(g, sample_count=50,
                                 out_fields='AcquisitionDate,OBJECTID,GroupName,Category,SunAzimuth,SunElevation,CloudCover')
```

We can indicate an item to view in the samples list we have generated or we can view all of them.

```
samples[10]
```

The output includes the location, an object ID, calculations of cloud cover, and pixel values, among other things:

```
{'location': {'x': -13150297.20625444,
  'y': 4059732.8562727477,
  'spatialReference': {'wkid': 102100, 'latestWkid': 3857}},
 'locationId': 10,
 'value': '1158 991 843 769 2850 1675 1030 44 21824 22410 22691',
 'rasterId': 3508198,
 'resolution': 30,
 'attributes': {'AcquisitionDate': 1647023302000,
  'OBJECTID': 3508198,
  'GroupName': 'LC09_L1TP_041036_20220311_20220311_02_T1_MTL',
  'Category': 1,
  'SunAzimuth': 144.81874084,
  'SunElevation': 45.83943939,
  'CloudCover': 0.0024},
 'values': [1158.0,
  991.0,
  843.0,
  769.0,
  2850.0,
  1675.0,
  1030.0,
  44.0,
  21824.0,
  22410.0,
  22691.0]}
```

In Python we use the `datetime` object for *time series data*, or data collected at different time points. Again, we are sampling `datetime` class in Python and can render the acquisition date by running the code below. The section Comparing a location over multiple points in time will provide additional details, but this is how we use the feature on samples data.

Because Python accesses data based on zero-based indexing, [0] requests the first index listed, or the first value in the sample.

```
import datetime
value = samples[0]['attributes']['AcquisitionDate']
datetime.datetime.fromtimestamp(value /1000).strftime("Acquisition Date: %d %b, %Y")

'Acquisition Date: 11 Mar, 2022'
```

Sampling values at this specific location, Los Angeles, you can estimate a spectral profile for specific points on your map. If you select a specific pixel, the spectral profile will plot all of the bands reflected at that location as shown in [Figure 6-8](#ch06.xhtml_fig_8_map_to_click_to_generate_spectral_profile_in_figur).

```
m = gis.map('los angeles')
m

m.add_layer(landsat)
```

The following code below lets you select a point on the actual canvas in your Jupyter Notebook to identify the spectral profile. If this example is run from the ArcGIS Python API guide, it will generate an error if you request Landset 9 because additional bands were added. The landset specification was based on Landsat 8 data and only included 8 bands. This results in a Bokeh error. To fix this, run it with the new bands included:

```
from bokeh.models import Range1d
from bokeh.plotting import figure, show, output_notebook
from IPython.display import clear_output
output_notebook()

def get_samples(mw, g):
    clear_output()
    m.draw(g)
    samples = landsat.get_samples(g, pixel_size=30)
    values = samples[0]['value']
    vals = [float(int(s)/100000) for s in values.split(' ')]

    x = ['1','2', '3', '4', '5', '6', '7', '8','9','10','11']
    y = vals
    p = figure(title="Spectral Profile", x_axis_label='Spectral Bands', y_axis_label='Data Values', width=600, height=300)
    p.line(x, y, legend_label="Selected Point", line_color="red", line_width=2)
    p.circle(x, y, line_color="red", fill_color="white", size=8)
    p.y_range=Range1d(0, 1.0)

    show(p)

print('Click anywhere on the map to plot the spectral profile for that location.')
m.on_click(get_samples)
```

You should get a message that Bokeh 2.4.2 (or your version number) has successfully loaded. Now return to the map and select your point. Click to generate the map shown in [Figure 6-8](#ch06.xhtml_fig_8_map_to_click_to_generate_spectral_profile_in_figur) (yours will have different values depending on the point you select).

![Map to click to generate spectral profile in figure 6 9](assets/arcgis_python_api_420908_08.png)

###### Figure 6-8\. Map to click to generate spectral profile in figure 6-9

The map that was generated shown in [Figure 6-8](#ch06.xhtml_fig_8_map_to_click_to_generate_spectral_profile_in_figur) is now interactive. Click anywhere on your new map to plot the spectral profile for that location. Now you can select different points and see what values you generate. [Figure 6-9](#ch06.xhtml_fig_9_a_spectral_profile_visualized_with_bokeh) shows the spectral profile of Band 9, used for detecting cirrus clouds, at the location I selected.

![A spectral profile visualized with Bokeh](assets/arcgis_python_api_420908_09.png)

###### Figure 6-9\. A spectral profile visualized with Bokeh

Depending on the unique location you select when clicking on the Landsat 9 imagery layer, your spectral profile will be different. Refer to Table 6-1 to identify the bands included. These represent a few applications of the get_samples method in Arcgis Python API.

## Improving Images

Raster functions include the ability to extract specific bands to examine land-use, vegetation or fire, continuous data such as temperature or scanned images and satellite imagery for example. A stretch function allows us to adjust their brightness and contrast on your map. The following code selects bands 3, 2, and 1 (red, green, and blue) from the visible spectrum import the `stretch``raster.function`.

```
from arcgis.raster.functions import stretch, extract_band
naturalcolor = stretch(extract_band(landsat, [3,2,1]), 
                    stretch_type='percentclip', min_percent=0.1, max_percent=0.1, gamma=[1, 1, 1], dra=True)

naturalcolor
```

The percent clip minimum (`percentclip`) that this code sets will exclude the lowest 10% of values from the stretch to apply to the raster. This is useful if most of the pixels are within a specific range. Setting the `stretch_type` trims away the outliers to redistribute the histogram of values, resulting in the image in [Figure 6-10](#ch06.xhtml_fig_10__natural_color_bands_depicting_what_the_eye_would).

![ Natural color bands depicting what the eye would see without enhancement](assets/arcgis_python_api_420908_10.png)

###### Figure 6-10\. Natural color bands depicting what the eye would see without enhancement

The image in [Figure 6-10](#ch06.xhtml_fig_10__natural_color_bands_depicting_what_the_eye_would) is what the eye would see, depending on the features you are hoping to see, there may be other bands to explore (recall Table 6-1). We will look at other bands in the following section.

## Comparing a location over multiple points in time

The ArcGIS API allows you to compare images of the same location over different points in time using a map widget called a *time slider* ([Figure 6-11](#ch06.xhtml_fig_11_time_slider_widget)), which allows you to animate a map using configurable properties such as start and end times and intervals in between. For this example, I’ve selected a city and a `satellite` basemap.

The `map.zoom` widget accepts values between 0 () and 23. Level 9 gives a panned-out global view; Level 10 is somewhere between a large metropolitan area and a city; level 20 is the level of individual buildings. I have never zoomed to 23, but doing so would result in the most detailed possible view. There are limitations to how much you can zoom, though, depending on the scale of the visualization parameters (conversion rates are available in the [documentation](https://developers.arcgis.com/documentation/mapping-apis-and-services/reference/zoom-levels-and-scale/)). You can change the zoom level and process the data, but the resolution will stay the same. For example, all Landsat imagery has a resolution of 15 meters. This means that the satellite image captures details on the ground that are 15 meters or larger. (For comparison, the Hollywood sign in Los Angeles and a standard semi-truck trailer are both about 15 meters long.)

Try zooming to level 10:

```
map = gis.map("los angeles")
map.basemap = "satellite"
map.zoom = 10
map
```

The name of the `item title` is printed as output for reference. You have searched for a landset-item and the recovered item is confirmed by its title in the output. Different sublayers will have different details provided.

```
landsat_item = gis.content.search("Landsat Multispectral tags:'Landsat on AWS','landsat 9', 'Multispectral', 'Multitemporal', 'imagery', 'temporal', 'MS'", 'Imagery Layer', outside_org=True)[0]
print(landsat_item)
<Item title:"Multispectral Landsat" type:Imagery Layer owner:esri>
```

Add the layer to the map:

```
map.add_layer(landsat_item)
```

Request confirmation that the map.time_slider is available:

```
map.time_slider
```

It should return the output `True`.

You can adjust the dates to a specific interval. The code below measures 10-day intervals between the selected start and end times:

```
from datetime import datetime
map.time_slider = True
map.set_time_extent(start_time=datetime(2021, 12, 12), end_time=datetime(2022, 4, 12), interval=10, unit='days')
```

This code outputs the map in [Figure 6-11](#ch06.xhtml_fig_11_time_slider_widget), which includes the time-slider widget.

![Time slider widget ](assets/arcgis_python_api_420908_11.png)

###### Figure 6-11\. Time-slider widget

Draw the polygon with your cursor once you select the map.draw(polygon) option in the code cells below. Enter the coordinates for a location of interest. A spatial reference or well-known ID (WKID) defines tolerance and resolution for the location you have selected. The spatial reference list is available [here](https://spatialreference.org/ref/esri/).

```
from arcgis.geometry import Point

pt = Point({"x" : 34.092809, "y" : -118.328661, 
            "spatialReference" : {"wkid" : 3309}})
```

Map.draw options for you to select. When you select the polygon and run the code cell, simply return to the map and you will be able to trace a polygon.

```
map.draw(pt)
map.draw('polyline')
map.draw('polygon')
```

## Filtering layers

You might want to filter your layers: for instance, perhaps you only want to see Landsat layers from a [specific collection](https://developers.google.com/earth-engine/guides/landsat) with less than 10% cloud cover. For this, it’s helpful to get familiar with Landsat [data dictionaries](https://www.usgs.gov/centers/eros/science/landsat-collection-2-data-dictionary#wrs_row) for complete information about data elements, attributes, and names within a database or system.

In the following code snippet, let me explain a few unfamiliar terms: `WRS_Row` provides information about the orbital path of the satellite that took the image. The value ‘36’ indicates the Northern Hemisphere.

```
selected = landsat.filter_by(where="(Category = 1) AND (CloudCover <=0.10) AND (WRS_Row = 36)", 
                   geometry=arcgis.geometry.filters.intersects(area['extent']))
```

Information you are able to access is shown in the html `item` description you generated earlier. Now you can view the table you just created in a dataframe (`df`):

```
fs = selected.query(out_fields="AcquisitionDate, GroupName, Best, CloudCover, WRS_Row, Month, Name", 
              return_geometry=True,
              return_distinct_values=False,
              order_by_fields="AcquisitionDate")
```

Because you are comparing dates, you’ll want to see the oldest acquisition date, but also the most recent. To view your output clearly, run it in the code cell. The important takeaway is to see the column headings and where to find identifying information ([Figure 6-12](#ch06.xhtml_fig_12_acquisition_date_output)). You can view the first 5 rows by calling df.head() as follows:

```
df = fs.sdf
df.head()
```

![Acquisition date output.](assets/arcgis_python_api_420908_12.png)

###### Figure 6-12\. Acquisition date output.

Now run df.tail() and select a recent acquisition date. You can run the code in your Jupyter Notebook:

```
df = fs.sdf
df.tail()
```

The following command gives the shape of the data. T

```
df.shape
```

The output informs us that the data has 9 columns and 193 rows:

```
(193,9)
```

If you only want the `AcquisitionDate`, you can run this data, or any of the other columns, from the dataframe:

```
df['Time'] = pd.to_datetime(df['AcquisitionDate'], unit='ms')
df['Time'].head(10)

0   1977-05-30
1   1979-06-08
2   1989-06-28
3   1990-05-07
4   2000-04-24
5   2000-05-01
6   2005-05-15
7   2005-05-24
8   2009-04-16
9   2009-05-11
Name: Time, dtype: datetime64[ns]
```

Bands have specific wavelengths that are used in statistical calculations. You want to avoid overlapping pixels in an Imagery Layer and distorting the calculations. You can use the default method, where the pixel value is calculated from the last dataset ([Figure 6-13](#ch06.xhtml_fig_13_overlapping_pixels_using_last_method)).

```
m3 = gis.map('los angeles', 7)
display(m3)
m3.add_layer(selected.last())
```

![Overlapping pixels using last method ](assets/arcgis_python_api_420908_13.png)

###### Figure 6-13\. Overlapping pixels using last() method

Alternatively, you can request the first method and calculate pixel value from the first raster dataset ([Figure 6-14](#ch06.xhtml_fig_14_overlapping)):

```
m3 = gis.map('los angeles', 7)
display(m3)
m3.add_layer(selected.first())
```

![Overlapping pixels using first method](assets/arcgis_python_api_420908_14.png)

###### Figure 6-14\. Overlapping pixels using first() method

Querying the data by OBJECTID, aided by the df(head) and df(tail) data, you can compare images captured at different times:

```
old = landsat.filter_by('OBJECTID=3106827')

new = landsat.filter_by('OBJECTID=3558253')

from arcgis.raster.functions import *
```

The [stretch function](https://desktop.arcgis.com/en/arcmap/latest/manage-data/raster-and-images/stretch-function.htm) improves visibility by spreading the pixel values. There are different types of stretch, but here you are simply removing any extreme values by calculating the standard deviation (`stddev`):

```
diff = stretch(composite_band([ndvi(old, '5 4'),
                               ndvi(new, '5 4'),
                               ndvi(old, '5 4')]), 
                               stretch_type='stddev',  num_stddev=2.5, min=0, max=255, dra=True, astype='u8')
diff
```

This will output [Figure 6-15](#ch06.xhtml_fig_15_arcgis_functions_showing_difference_in_images_over). The green swaths indicate increases in vegetation density, while magenta shows a decrease within the `timeframe` selected by OBJECTID.

![arcgis.functions showing difference in images over time](assets/arcgis_python_api_420908_15.png)

###### Figure 6-15\. arcgis.functions showing difference in images over time

Perhaps there is a certain threshold you want to capture. Try measuring only areas where the threshold change is above 10%. Use the following code:

```
threshold_val = 0.1
masked = colormap(remap(ndvi_diff, 
                        input_ranges=[threshold_val, 1], 
                        output_values=[1], 
                        no_data_ranges=[-1, threshold_val], astype='u8'), 
                  colormap=[[1, 124, 252, 0]], astype='u8')

Image(masked.export_image(bbox=area['extent'], size=[1200,450], f='image'))
```

The output ([Figure 6-16](#ch06.xhtml_fig_16_masked_threshold_value_for_changes_in_vegetation_i)) renders those areas in green.

![Masked threshold value for changes in vegetation index.](assets/arcgis_python_api_420908_16.png)

###### Figure 6-16\. Masked threshold value for changes in vegetation index.

```
m = gis.map('los angeles')
m
```

The final image is displayed in [Figure 6-17](#ch06.xhtml_fig_17_the_combined_image_at_the_requested_threshold).

```
m.add_layer(diff)
m.add_layer(masked)
```

![The combined image at the requested threshold](assets/arcgis_python_api_420908_17.png)

###### Figure 6-17\. The combined image at the requested threshold

# Conclusion

Now that you’ve customized and explored a few publicly available resources from ArcGIS API for Python, you should have some familiarity with raster functions and image layers. To continue learning, try working with these functions and layers independently and see what other queries you can access.

^([1](#ch06.xhtml_idm45052559740272-marker)) Landsat imagery is sourced from the U.S. Geological Survey (USGS) and the National Aeronautics and Space Administration (NASA). Data is hosted in Amazon Web Services as part of their [Public Data Sets program](https://aws.amazon.com/public-data-sets/).

^([2](#ch06.xhtml_idm45052560711664-marker)) Landsat imagery is sourced from the U.S. Geological Survey (USGS) and the National Aeronautics and Space Administration (NASA). Data is hosted in Amazon Web Services as part of their [Public Data Sets program](https://aws.amazon.com/public-data-sets/).

# Chapter 7\. Geopandas and spatial statistics

Maps are beautiful. The stories they tell can be so captivating that it’s easy to unintentionally disregard the geospatial statistics within them. But geospatial maps are not simply static images. There is information embedded in them, such as attributes associated with a specific feature in a GIS layer, or pixel densities observed in raster images.

Python has a variety of packages for working with geospatial data. If you are familiar with python you likely know [pandas](https://pandas.pydata.org/docs/), a data analysis tool built specifically for Python. Pandas allows us to read a wide variety of data types into a *dataframe*: a set of tables containing rows (which denote records) and columns (denoting attributes). [Geopandas](https://geopandas.org/docs/user_guide.xhtml) is an extension of Pandas that lets you manipulate geometric and geospatial data using what it calls a `GeoDataFrame`: a geospatial dataframe in which each row is a spatial feature, such as a point, line, or polygon.

This chapter will show you how to analyze your data and create maps using Geopandas and GeoDataFrames, as well as some other important packages, such as [matplotlib](https://matplotlib.org) to visualize data, Cenpy to work with US Census data, and Segregation (from the Python Spatial Analysis Library) to explore data on racial segregation. You will also learn how to access geospatial files and delve deeper into demographic data by creating and comparing demographic maps.

# Installing Geopandas

To install Geopandas, you’ll use `conda` and `conda-forge` in your terminal. As in previous chapters, I’ll also show you how to create an environment for all the files you’ll need to work with the data in this chapter.

Installing geopandas can be a little tricky. Think of it as a moody teenager. It often wants to go first (importing) and likes the latest trends (pay attention to versioning of dependencies). It also prefers a catchy nickname: typically Geopandas is called `gpd`, but from time to time the code will write out `geopandas` instead. Pay attention and adjust your variables.

To set up your environment, start with:

```
conda create --name geop_env python = 3.X #You can add your Python version here.
MacBook-Pro-8:~ USERNAME$ conda activate geop_env
```

Now you can start installing files into the geop_env

```
conda install -c conda-forge geopandas
```

Now any packages you would like to access can be added to your geop-env. If you would like a collection of packages for geospatial analysis I suggest downloading the geospatial package but for now you can add packages individually if you prefer.

```
conda install -c conda-forge geospatial 
```

Geopandas simplifies working with geospatial data in python. Let’s explore the expanded operations enabling you to perform spatial operations on geometric data.

# Working with GeoJSON files

I mentioned that GeoPandas lets you work with GeoJSON files. You might have heard of JSON, a common data exchange format. GeoJSON is a data exchange format based on JSON that’s specifically designed to represent geographic data structures and their nonspatial attributes. Working with GeoJSON files makes it fairly simple to identify coordinates and locations for your maps.

[Figure 7-1](#ch07.xhtml_fig_1_zooming_in_on_paris_s_1st_arrondissement_and_selec) shows a map from [geojson.io](https://geojson.io/#map=2/20.0/0.0). Geojson.io is an open source tool to simplify creating, viewing, and sharing your maps. You are able to perform a variety of functions on the internet without downloading any data to your local computer.

Click on the link geojson.io and zoom into a country. I chose France because, well, it’s France. An easy way to locate coordinates for a specific location is to select the region you are interested in and drag the polygon around the area. The tools for selecting a polygon are visible on the right edge of the mapping dashboard. Try locating Paris, France, on the map. Find the Tuileries Garden and draw a polygon around it. Once you save the polygon, you can view formatting options and style properties by clicking within the boundary.

![](assets/geopandas_and_spatial_statistics_198012_01.png)

###### Figure 7-1\. Zooming in on Paris’s 1st Arrondissement and selecting boundaries to create a GeoJSON file

The `Meta` tab along the top menu in [Figure 7-1](#ch07.xhtml_fig_1_zooming_in_on_paris_s_1st_arrondissement_and_selec) allows you to generate a *bounding box* (bbox) and its coordinates, or load a `WKT` string (Well-Known Text) markup language for vector geometry objects. A bounding box contains the coordinates and set of points you are interested in mapping. It defines the spatial location of an object of interest.

The buttons in the lower left corner visible in [Figure 7-2](#ch07.xhtml_fig_2_map_viewer_options) let you toggle between Mapbox (vector tiles), Satellite (raster data), and Open Street Map (OSM, which you learned about in [Chapter 5](#ch05.xhtml_openstreetmap_accessing_geospatial_data_with_osmn)).

![](assets/geopandas_and_spatial_statistics_198012_02.png)

###### Figure 7-2\. Map viewer options

You can save the file to your computer in different formats, including .csv, .txt, or a shapefile, and import it to QGIS, ArcGIS, or a platform of your choice for additional exploration and analysis. Spreadsheet data is stored as .csv or .txt and often contains location information such as coordinate data for longitude and latitude, addresses or zip codes. *Shapefiles* are ESRI vector files and capture location, shape and related files about locations.

# Creating a GeoDataFrame

If you recall pandas dataframes, a geodataframe is simply the aforementioned dataframe with an extra column of geometric data. Many types of vector data describe discrete data with a fixed location while continuous data is often represented by raster data, although both can be either.

Geopandas makes a few dataset examples available for exploration and we are going to access an example from NYC boroughs, abbreviated as `nybb`.

```
geopandas.datasets.available = ['naturalearth_cities', 'naturalearth_lowres','nybb']
```

These files represent the positions of cities, the contours of different countries, and the boundaries of New York City’s boroughs. To access them, you will need to include the name of the dataset as a parameter:

```
geopandas.datasets.get_path("nybb")
```

You can open this in a Jupyter Notebook from your terminal:

```
(geop_env) MacBook-Pro-8:~ USERNAME$ jupyter notebook
```

Now, with the notebook open, you can create a dataframe. First, import the packages you’ll need into your environment:

```
%matplotlib inline

import requests
import pandas as pd
import geopandas as gpd

from scipy.spatial.distance import cdist
```

Next, we need to retrieve the dataset and call for the active geometry column which in this instance is “geometry” called by creating our dataframe `world.geometry.name`. Again, when you call `head()`, the top 5 rows and the columns in our dataset will be returned.

```
df_world = gpd.read_file(gpd.datasets.get_path('nybb'))
print(f"{type(df_world)}, {df_world.geometry.name}")
print(df_world.head())
print(df_world.geometry.geom_type.value_counts())
```

You should get the following output:

```
<class 'geopandas.geodataframe.GeoDataFrame'>, geometry
   BoroCode       BoroName     Shape_Leng    Shape_Area  \
0         5  Staten Island  330470.010332  1.623820e+09   
1         4         Queens  896344.047763  3.045213e+09   
2         3       Brooklyn  741080.523166  1.937479e+09   
3         1      Manhattan  359299.096471  6.364715e+08   
4         2          Bronx  464392.991824  1.186925e+09   

                                            geometry  
0  MULTIPOLYGON (((970217.022 145643.332, 970227....  
1  MULTIPOLYGON (((1029606.077 156073.814, 102957...  
2  MULTIPOLYGON (((1021176.479 151374.797, 102100...  
3  MULTIPOLYGON (((981219.056 188655.316, 980940....  
4  MULTIPOLYGON (((1012821.806 229228.265, 101278...  
MultiPolygon    5
dtype: int64
```

Make note of the index assignments in the first column as you will be able to isolate a single borough by referring to it by its index location. The BoroCode and BoroName are additional identifiers you can specify but you might notice the simplicity of calling by index in the following code snippets that follow.

You are now working with a GeoDataFrame. You can use it to generate the plot in [Figure 7-3](#ch07.xhtml_fig_3_locations_of_nyc_boroughs_in_a_geodataframe) by running the following code in your Jupyter Notebook:

```
df = gpd.read_file(gpd.datasets.get_path('nybb'))
ax = df.plot(figsize=(10, 10), alpha=0.5, edgecolor='k')
```

The size of the figure can be changed by the `figsize` argument. In this example in [Figure 7-3](#ch07.xhtml_fig_3_locations_of_nyc_boroughs_in_a_geodataframe), alpha value less than 1 adjusts the transparency and edgecolor can be customized as well. The reference for Matplotlib documentation is located [here](https://matplotlib.org/stable/).

![](assets/geopandas_and_spatial_statistics_198012_03.png)

###### Figure 7-3\. Locations of NYC boroughs in a GeoDataFrame

I prefer maps without the visible axes in most instances. To remove the frames, simply add:

```
ax.set_axis_off().
```

You will next explore the data by interactive map instead so the area coordinates are not necessary.

That will generate the image in [Figure 7-4](#ch07.xhtml_fig_4_locations_of_nyc_boroughs_without_axis_frame).

![](assets/geopandas_and_spatial_statistics_198012_04.png)

###### Figure 7-4\. Locations of NYC boroughs without axis frame

You can also request a single borough by calling out a row number. Staten Island is in row ‘0’ of the geodataframe you generated a few pages ago. You can access a location by its index number using the callable function [DataFrame.loc](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.loc.xhtml). I think of `loc` as an abbreviation for **label of column** so it requires an input label such as index or geometry. `iloc` is for integer location **index/integer of column**. Substitute the name of the dataframe you created.

```
boros.loc[0,'geometry']
```

This outputs the image of Staten Island shown in [Figure 7-5](#ch07.xhtml_fig_5_calling_a_single_boro_using_the_loc_function).

![](assets/geopandas_and_spatial_statistics_198012_05.png)

###### Figure 7-5\. Calling a single boro using the .loc function

You can see the boundaries of Staten Island borough in [Figure 7-5](#ch07.xhtml_fig_5_calling_a_single_boro_using_the_loc_function), but it would be helpful to have more information now that we know how to access the geodataframe.

You are also able to find the area of a borough,

```
gdf = gdf.set_index("BoroName")
gdf["area"] = gdf.area
gdf["area"]

BoroName
Staten Island    1.623822e+09
Queens           3.045214e+09
Brooklyn         1.937478e+09
Manhattan        6.364712e+08
Bronx            1.186926e+09
Name: area, dtype: float64
```

boundary,

```
gdf['boundary'] = gdf.boundary
gdf['boundary']

BoroName
Staten Island    MULTILINESTRING ((970217.022 145643.332, 97022...
Queens           MULTILINESTRING ((1029606.077 156073.814, 1029...
Brooklyn         MULTILINESTRING ((1021176.479 151374.797, 1021...
Manhattan        MULTILINESTRING ((981219.056 188655.316, 98094...
Bronx            MULTILINESTRING ((1012821.806 229228.265, 1012...
Name: boundary, dtype: geometry
```

Or interactive map as seen in [Figure 7-6](#ch07.xhtml_fig_6_interactive_map_of_the_nyc_boroughs). By hovering over the borough you can retrieve information. The distance is ‘0’ because of Staten Island being index ‘0’ it is the reference distance. Clicking on any of the other boroughs will tell you the distance from Staten Island.

```
gdf.explore("area", legend=True)
```

![](assets/geopandas_and_spatial_statistics_198012_06.png)

###### Figure 7-6\. Interactive map of the NYC boroughs

The fundamentals of adding geospatial capabilities i.e. geometry to pandas dataframes is only the beginning. Census data is a treasure trove of open-source data and geopandas is the tool you can now use to expand your ability to access and begin to ask questions of this important dataset.

## Working with US Census Data and Cenpy: Washington, DC, Demographic Map

If you need a high quality map of a census data question for professional services or research, you can build these maps in open source platforms like QGIS or by using proprietary software such as ArcGIS. I like to work in a jupyter notebook to document how I generate a map, so I can retrace my steps later.

The first step is locating the data. If you are comfortable working with [APIs](https://www.census.gov/data/developers/guidance/api-user-guide.xhtml) or [FTP](https://www.census.gov/programs-surveys/acs/data/data-via-ftp.xhtml) sites, it is available on [census.gov](https://www.census.gov/data/developers.xhtml). Data from the 2020 decennial census should be available for analysis in [late 2022 and early 2023](https://www.census.gov/programs-surveys/popest/about/schedule.xhtml), as of this writing. Most repositories have the American Community Survey (ACS) data (often called the “longform census”), which is collected each year from a proportion of the nation and bundled yearly or in 5-year vintages. The API fetches the last 5-year ACS vintage by default.

###### Tip

For more advanced users, [IPUMS](https://www.ipums.org) (formerly the Integrated Public Use Microdata Series, now known by its acronym) offers global harmonized datasets from census and survey data with supporting documentation. You can use this to integrateACS and decennial census data with merged data from other sources.

Now we are going to access census API data directly from a Jupyter notebook using Cenpy, a python package for interacting with US Census data. The census API can be a challenge to query, primarily because of the structural hierarchy of its nested files (see [Figure 7-7](#ch07.xhtml_fig_7_relationships_between_census_geographies_source)). The granularity of data increases down the graphic vertically.

Cenpy accesses ESRI Mapservices (better known as Tiger Web maps) and liberates us from needing to comprehend these data structures. The queries are similar to place-based API calls, similar to what you used with Osmnx in [Chapter 5](#ch05.xhtml_openstreetmap_accessing_geospatial_data_with_osmn).

In your terminal:

```
conda config --prepend channels conda-forge conda create -n ox --strict-channel-priority osmnx jupyterlab conda activate ox python -m ipykernel install --user --name ox --display-name "Python (ox)"
```

`Osmnx` runs best with conda config. Once you activate your new environment you will want to activate, add the packages and enter `jupyter notebook`. Select the kernel Python(ox).

If you prefer pip installation, copy the following code into your notebook to install `cenpy`.

```
!pip install cenpy
import cenpy
from cenpy import products

import osmnx
import contextily
import matplotlib.pyplot as plt
%matplotlib inline
```

I always begin with a [user guide](https://www.census.gov/content/dam/Census/data/developers/api-user-guide/api-guide.pdf), to familiarize myself with how the data was collected and the specifics of the available variables.

I often work with racial apportionment across geographies, as a way to study racial inequity in the United States. In this example, you’ll use Census data to create a map that illustrates the demographic concentration of Black residents in a specific geographic location: Washington, DC.

For this example, instead of a 5-year vintage, you’ll need to call ACS data from the latest year available: `products.ACS(year='latest')`. You’ll create a variable: I’ve called this one `acstest`. The two columns from the [Census Data API](https://api.census.gov/data/2018/acs/acs5/groups/B02001.xhtml) tables you’ll pass are `Total population` `(``B02001_001E``)` and `Number of Black persons` `(``B02001_003E``)`. I created a variable called `acstest`.

```
acstest_data = products.ACS(year='latest').from_place('Washington,DC', level='tract',
                                       variables=['B02001_001E', 'B02001_003E'])
```

After you run the cell, you should get a match, which confirms the place you are searching for. The census defines *census-designated places,* which are not always legally incorporated. In the code snippet above, I use Washington, DC, but the the census-designated place it matched is called “Washington city.”

```
Matched: Washington,DC to Washington city within layer Incorporated Places
```

Make sure to verify the accuracy of the match; I use the US [Gazetteer](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.xhtml) files.

In census language, *place* refers to the city level by default (as opposed to states, counties, tracts, and so forth). ACS data only has keys for counties and tracts, but the decennial files have more options. You need to understand the hierarchical nature of your data ([Figure 7-7](#ch07.xhtml_fig_7_relationships_between_census_geographies_source)).

![](assets/geopandas_and_spatial_statistics_198012_07.png)

###### Figure 7-7\. Relationships between census geographies. Source: [US Census Bureau](https://www.census.gov).

Now that you have located the geographic location from ACS products at the level of tracts (this is where the demographic and socioeconomic statistics are found), you can locate the street network of Washington, DC:

```
acstest_graph = osmnx.graph_from_place('Washington,DC')
```

Next, you’ll need to convert the `osmnx` networkx package so that the dataframes are compatible with `cenpy`, which uses `geopandas`. You will convert `osmnx.graph` to `GeoDataFrames`. You’ll need a dataframe for `streets` and a dataframe for `nodes` (intersections), so create those and name them `acstest_streets` and `acstest_nodes`:

```
acstest_nodes, acstest_streets = osmnx.graph_to_gdfs(acstest_graph) 
```

The Census Bureau typically uses a web Mercator projection for its coordinate reference systems (CRS), while `OpenStreetMap` uses latitude and longitude, so you’ll need to harmonize those:

```
acstest_data = acstest_data.to_crs(acstest_streets.crs) 
```

Let’s first run `acstest_data` and view the output:

```
acstest_data.crs 
<Geographic 2D CRS: EPSG:4326>
Name: WGS 84
Axis Info [ellipsoidal]:
- Lat[north]: Geodetic latitude (degree)
- Lon[east]: Geodetic longitude (degree)
Area of Use:
- name: World.
- bounds: (-180.0, -90.0, 180.0, 90.0)
Datum: World Geodetic System 1984
- Ellipsoid: WGS 84
- Prime Meridian: Greenwich
```

Now run `acstest_streets`:

```
acstest_streets.crs
<Geographic 2D CRS: EPSG:4326>
Name: WGS 84
Axis Info [ellipsoidal]:
- Lat[north]: Geodetic latitude (degree)
- Lon[east]: Geodetic longitude (degree)
Area of Use:
- name: World.
- bounds: (-180.0, -90.0, 180.0, 90.0)
Datum: World Geodetic System 1984
- Ellipsoid: WGS 84
- Prime Meridian: Greenwich
```

You can see from this output that they are both WGS 84 Web Mercator.

Let’s break down the code in the next cell:

```
f,ax = plt.subplots(1,1, figsize=(15,15))
acstest_data.eval('pct_afam = B02001_003E / B02001_001E')\
        .plot('pct_afam', cmap='plasma', legend =True, alpha=.7, ax=ax, linewidth=.25, edgecolor='k')
acstest_streets.plot(linewidth=.25, ax=ax, color='k')
ax.axis(acstest_streets.total_bounds[[0,2,1,3]])
ax.set_title('Washington, DC\nAfrican American %')
ax.axis("off")
ax.set_facecolor('white')
```

1.  First, you’ll divide the number of African Americans by the total population to get the percentage of African Americans in the area. The code uses the eval() function to call the string-based input.

2.  To customize how the map looks, you can explore different color maps (cmap) or adjust alpha.

3.  To actually see your data, include the extent of the map from the whole GeoDataFrame using total_bounds. This is actually a tuple that contains the minx, miny, maxx, and maxy values for the geometry displayed.

4.  Give your map a title using set_title.

5.  I’ve set the axis to “off” to reduce visual clutter .

6.  If you prefer a dark background, you can adjust ax.set_facecolor(‘k’). Select from the base colors shown in [Figure 7-8](#ch07.xhtml_fig_8_matplotlib_base_colors) or view other options in the [matplotlib](https://matplotlib.org/stable/gallery/color/named_colors.xhtml) documentation.

![](assets/geopandas_and_spatial_statistics_198012_08.png)

###### Figure 7-8\. Matplotlib base colors

Run the cell to output your map ([Figure 7-9](#ch07.xhtml_fig_9_map_of_dc_black_population)).

This map shows areas with a higher proportion of Black residents in yellow. You can see that the population south of the Anacostia River is majority black. The poorest wards are located in this region.

![](assets/geopandas_and_spatial_statistics_198012_09.png)

###### Figure 7-9\. Map of DC black population

If you prefer to include a basemap for context, you can add one by selecting a Contextily map option ([Figure 7-10](#ch07.xhtml_fig_10_map_of_the_black_population_shown_in_yellow_of_w)).

```
contextily.add_basemap(ax=ax,url=contextily.providers.CartoDB.Positron)
```

![](assets/geopandas_and_spatial_statistics_198012_10.png)

###### Figure 7-10\. Map of the black population (shown in yellow) of Washington, DC with basemap from OpenStreetMaps.

There are many demographic and socioeconomic statistics you can access now that you have been introduced to using python to create maps utilizing census data.

## The Python Spatial Analysis Library: Comparing Urban Segregation of Hispanic Populations in Two Cities

The demographics of racial or ethnic clustering can be difficult to study empirically, due to spatial variations in geography. Integrating visualization and spatial relationships is often more insightful. Let’s try analyzing patterns of urban racial segregation and how they affect Hispanic populations in two US cities, Los Angeles and Washington, DC. Researchers use this kind of analysis to explore aggregated population behavior and to gauge the impact of existing or evolving public policy.

There are several well-known indices for measuring segregation. [The Python Spatial Analysis Library](https://github.com/pysal) (PySAL) on GitHub hosts a ton of useful packages and repositories, including a suite of more than 40 analytic tools for measuring and analyzing residential segregation, aptly called `Segregation`.^([1](#ch07.xhtml_idm45052559402992)) Its features include estimates of spatial and non-spatial measures and inference across multiple segregation measures. For example, you can visualize the average composition of local spatial environments as a measure of diversity variation over time.

To install `Segregation`, run:

```
Conda install -c conda-forge segregation
import cenpy
import segregation
import contextily
%matplotlib inline

acs = cenpy.products.ACS()

acs.variables

acs.tables
```

Locating the data is as simple as entering the information you are looking for and letting the filter locate the values. You can enter either the name of the table or text that might be included in the description. I prefer to access the tables directly rather than using variables. This method will pull all descriptions that include RACE:

```
acs.filter_tables('RACE', by='description') 
```

[Figure 7-11](#ch07.xhtml_fig_11_a_sample_of_tables_with_subject_descriptions_filt) shows the resulting list of tables:

![](assets/geopandas_and_spatial_statistics_198012_11.png)

###### Figure 7-11\. A sample of tables with subject descriptions, filtered by race

It makes sense to filter by variables now that you’ve narrowed the options down. To filter specifically for `HISPANIC`:

```
acs.filter_tables('HISPANIC', by='description') 
```

The results in [Figure 7-12](#ch07.xhtml_fig_12_a_sample_of_table_names_filtered_by) tell you that the table identifying `HISPANIC OR LATINO ORIGIN BY` `RACE` is `B03002`. For clarity, `B03003` simply provides `HISPANIC OR LATINO` or `NON-HISPANIC OR LATINO` summary table.

![](assets/geopandas_and_spatial_statistics_198012_12.png)

###### Figure 7-12\. A sample of table_names filtered by `HISPANIC OR LATINO ORIGIN` description

Next, try filtering within this table:

```
acs.filter_variables('B03002') 
```

Set the groups to differentiate:

```
hispanic = ['B03002_001', # full population 
            'B03002_002', # nonhispanic
            'B03002_012' # hispanic 
           ]
```

We are going to want to use all 3 values to validate our data. The data in B03002_002 and B03002_012 should add up to the values in column B03002_001.

## Tool Tip

If you want to rename your columns when working with census tables:

```
list(gdf) #this is the same as df.columns.to_list()
['table_name',
 'description',
 'B03001',
 'B03002',
 'B03003']
```

Based on the list, match the fields you want to update:

```
Gdf.columns = ['table_name, 'description','HISPANIC OR LATINO ORIGIN BY SPECIFIC ORIGIN','HISPANIC OR LATINO BY RACE','HISPANIC OR LATINO ORIGIN'] 
```

Now you can bring in some place-specific data:

```
LA = acs.from_place('los angeles,CA', variables=hispanic) 
```

And add a basemap for context:

```
LA_basemap, LA_extent = contextily.bounds2img(*LA.total_bounds, zoom=10, 
                                                        url=contextily.tile_providers.ST_TONER_LITE) 
```

The [Massey-Denton Dissimilarity Index](https://www.census.gov/content/dam/Census/library/working-papers/2003/demo/massey.pdf) measures the percentage of a population that would have to leave a neighborhood in order for that neighborhood’s demographics to match the percentage of that population in the entire metropolitan area. This statistic is calculated from the `segregation.aspatial.Dissim` function:

```
seg_LA = segregation.aspatial.Dissim(LA, 
                                          group_pop_var='B03002_012E', 
                                          total_pop_var='B03002_001E')
```

Next, you can bring in the data from Washington, DC, our second location. Here I’ve kept the variable acstest, but pick anything that helps you recall the name when you need to enter it into the code.

```
acstest = acs.from_place('Washington,DC', variables=hispanic)
acstest_basemap, acstest_extent = contextily.bounds2img(*acstest.total_bounds, zoom=12, url=contextily.tile_providers.ST_TONER_LITE) 
```

Now you can compare the hispanic populations of Washington, DC, and Los Angeles, again with basemaps for context:

```
LA_basemap, acstest_extent = contextily.bounds2img(*LA.total_bounds, zoom=12, url=contextily.tile_providers.ST_TONER_LITE) 
```

You can use the `plt.subplots` function, from the `matplotlib` library to draw the polygons on the axis (`ax`). Sizing the image is also straightforward. Enter the width you want (on the x axis) first, then the height (y axis), into figsize=().

```
f,ax = plt.subplots(1,2, figsize=(15,15))
ax[0].imshow(acstest_basemap, extent=acstest_extent, interpolation='sinc')
ax[1].imshow(LA_basemap, extent=acstest_extent, interpolation='sinc')
acstest.eval('pct_hispanic = B03002_012E / B03002_001E').plot('pct_hispanic', cmap='plasma', ax = ax[0], alpha=.7)
LA.plot('pct_hispanic', cmap='plasma', ax=ax[1], alpha=.7,)
ax[1].axis(LA.total_bounds[[0,2,1,3]])
```

Finally, give it a title:

```
ax[0].set_title('Hispanic % (Washington,DC)', fontsize=20)
ax[1].set_title('Hispanic % (LA)', fontsize=20)
```

Running this cell will create the map in [Figure 7-13](#ch07.xhtml_fig_13_comparing_the_proportions_of_hispanic_populations).

![](assets/geopandas_and_spatial_statistics_198012_13.png)

###### Figure 7-13\. Comparing the proportions of Hispanic populations (in yellow) in Los Angeles (left) and Washington, D.C. (right). Basemap source: CartoDB.Positron

We can observe from the maps in [Figure 7-13](#ch07.xhtml_fig_13_comparing_the_proportions_of_hispanic_populations) that Los Angeles is more integrated than that of Washington, DC. To see the exact Massey-Denton Dissimilarity Index numbers, run `seg_LA.statistic`:

```
seg_LA.statistic
0.4827531970193972
seg_acstest.statistic
0.34997919615772377
```

Rounding off the percentages, you can see that 48% of the Hispanic population in Los Angeles would have to leave their neighborhoods to match their percentage elsewhere, compared to 35% in Washington, DC, meaning that Los Angeles is more integrated. Simply listing this demographic data in tabular format, however, would offer much less granularity and fewer insights than you can get from integrating spatial observations with geographic interpretations.

# Conclusion

Geopandas is a powerful open-source Python project that lets users integrate geographic data with Pandas objects and perform spatial operations. In this chapter you have read and written files, selected data, made maps and plots, tackled interactive mapping and geometric manipulations, and explored a few useful packages to include in your future geospatial analyses.

^([1](#ch07.xhtml_idm45052559402992-marker)) Cortes, Renan & Rey, Sergio & Knaap, Elijah & Wolf, Levi. (2020). An open-source framework for non-spatial and spatial segregation measures: the PySAL segregation module. Journal of Computational Social Science. 3\. 10.1007/s42001-019-00059-3.

# Chapter 8\. Data Cleaning

A universal problem when working with data is understanding how complete your dataset is. Data engineering depends on the ability to clean, process, and visualize data, and now that you’re familiar with the basic functionality and integration with notebook-based code editors either locally in a Jupyter notebook or in the cloud with Google Colab, it’s time to learn how to clean your data. Data is often incomplete (missing), inconsistently formatted, or otherwise inaccurate–problems often called *messy data.* *Data cleaning* is the process of addressing these problems and preparing the data for analysis.

In this chapter, we’ll explore some publicly available datasets, finding and cleaning up messes with a few packages that you can load into a Colab notebook. You’re going to work with `NYPD_Complaint_Data_Historic`, a dataset from the open data portal for NYC, [NYCOpenData](https://opendata.cityofnewyork.us), updated on July 7th 2021\. I filtered the data for 2020 to make it a little more manageable for viewing and manipulating. You can [filter](https://data.cityofnewyork.us/Public-Safety/NYPD-Complaint-Data-Historic/qgea-i56i/data) the data based on your data question and [export](https://data.cityofnewyork.us/Public-Safety/NYPD-Complaint-Data-Historic/qgea-i56i/data) it as a CSV file. This chapter will show you how to manage, remove, update, and consolidate data and process it with a few useful Python packages. Data analysis is only as accurate as the quality of the dataset or database, and this chapter will provide tools to assess and address common inconsistencies.

# Checking for Missing Data

If you’ve ever participated in a data competition, like those available on [Kaggle](https://www.kaggle.com/), you may have noticed that the datasets are engineered to help you focus your attention on a specific task, such as building a visualization. Often, the data has already been cleaned for you. Real life is a little more complicated, and missing data is a persistent problem. Let’s see how you can make your data world a little tidier.

With spreadsheets and tabular data formats, evaluating the shape of your data is a straightforward task. A little bit of scrolling can easily reveal rows and/or columns that are missing data. When you review datasets for patterns of missing data, you are actually evaluating them for *nullity,* or the presence of null data (missing values). Geospatial analysis, like analysis in general, often involves multiple tables, so it’s important to learn how to identify patterns in the data residing between these tabular datasets.

## Uploading to Colab

I am using Google [Colab](https://colab.research.google.com) for this example, but feel free to use whatever environment you prefer. Upload the [NYPD Complaint Data Historic](https://data.cityofnewyork.us/Public-Safety/NYPD-Complaint-Data-Historic/qgea-i56i) CSV file to your notebook and click the dots next to the filename. This will give you the path to include in the notebook ([Figure 8-1](#ch08.xhtml_fig_1_uploading_a_file_to_colab)).

![](assets/data_cleaning_220667_01.png)

###### Figure 8-1\. Uploading a file to Colab

[Missingno](https://github.com/ResidentMario/missingno) is a Python library that detects missing values in a dataset and visualizes how they are distributed within the dataframe, which makes it easier to spot patterns.^([1](#ch08.xhtml_idm45052559360192)) Missingno has NumPy, Pandas, SciPy, Matplotlib and Seaborn running under the hood, bringing familiarity to the underlying code snippets. Install missingno:

```
pip install missingno
```

Depending on the size of your dataset, you can adjust the sample size. Here I’ve set the sample to 1,000\. Importing the Python library pandas will allow you to begin a little data cleaning and preparation along the way:

```
import pandas as pd
NYPD = pd.read_csv("/content/NYPD_Complaint_Data_Historic.csv")
import missingno as msno
%matplotlib inline
msno.matrix(NYPD.sample(1000))
```

Once you upload the dataset, you will need to review the data dictionary to see what the column headings indicate.

# Converting spaces to underscores

You’ll often see spaces in the column headings instead of underscores ‘_’. To convert the spaces to underscores, run the following code:

```
df.columns = df.columns.str.replace(' ', '_')
```

In many cases (though not with the current data), you will need to convert some columns in datasets in order to identify them and manipulate them in your code. The df in the code is a placeholder for whatever you named the dataframe (df). In the current example, the df is named NYPD.

Here are the columns listed in our dataframe. `CMPLNT_NUM` appears to be the key identifier for each row. This is important because each row is a record of one incident in the dataset.

Table 8-1\. Data dictionary for NYPD Complaint dataset

| CMPLNT_NUM | Randomly generated persistent ID for each complaint |
| CMPLNT_FR_DT | Exact date of occurrence for the reported event (or starting date of occurrence, if `CMPLNT_TO_DT` exists) |
| CMPLNT_FR_TM | Exact time of occurrence for the reported event (or starting time of occurrence, if `CMPLNT_TO_TM` exists) |
| CMPLNT_TO_DT | Ending date of occurrence for the reported event, if exact time of occurrence is unknown |
| CMPLNT_TO_TM | Ending time of occurrence for the reported event, if exact time of occurrence is unknown |
| ADDR_PCT_CD | The precinct in which the incident occurred |
| RPT_DT | Date event was reported to police |
| KY_CD | Three digit offense classification code |
| OFNS_DESC | Description of offense corresponding with key code |
| PD_CD | Three digit internal classification code (more granular than Key Code) |
| PD_DESC | Description of internal classification corresponding with PD code (more granular than Offense Description) |
| CRM_ATPT_CPTD_CD | Indicator of whether crime was successfully completed or attempted, but failed or was interrupted prematurely |
| LAW_CAT_CD | Level of offense: felony, misdemeanor, violation |
| BORO_NM | The name of the borough in which the incident occurred |
| LOC_OF_OCCUR_DESC | Specific location of occurrence in or around the premises; inside, opposite of, front of, rear of |
| PREM_TYP_DESC | Specific description of premises; grocery store, residence, street, etc. |
| JURIS_DESC | Description of the jurisdiction code |
| JURISDICTION_CODE | Jurisdiction responsible for incident. Either internal, like Police(0), Transit(1), and Housing(2); or external(3), like Correction, Port Authority, etc. |
| PARKS_NM | Name of NYC park, playground or greenspace of occurrence, if applicable (state parks are not included) |
| HADEVELOPT | Name of NYCHA housing development of occurrence, if applicable |
| HOUSING_PSA | Development Level Code |
| X_COORD_CD | X-coordinate for New York State Plane Coordinate System, Long Island Zone, NAD 83, units feet (FIPS 3104) |
| Y_COORD_CD | Y-coordinate for New York State Plane Coordinate System, Long Island Zone, NAD 83, units feet (FIPS 3104) |
| SUSP_AGE_GROUP | Suspect’s Age Group |
| SUSP_RACE | Suspect’s Race Description |
| SUSP_SEX | Suspect’s Sex Description |
| TRANSIT_DISTRICT | Transit district in which the offense occurred. |
| Latitude | Midblock Latitude coordinate for Global Coordinate System, WGS 1984, decimal degrees (EPSG 4326) |
| Longitude | Midblock Longitude coordinate for Global Coordinate System, WGS 1984, decimal degrees (EPSG 4326) |
| Lat_Lon | Geospatial Location Point (latitude and Longitude combined) |
| PATROL_BORO | The name of the patrol borough in which the incident occurred |
| STATION_NAME | Transit station name |
| VIC_AGE_GROUP | Victim’s Age Group |
| VIC_RACE | Victim’s Race Description |
| VIC_SEX | Victim’s Sex Description |

The variables in a dataset need to be called exactly as they are presented in the dataframe. If they are all capitalized or separated by underscores, you need to be sure to copy them (or you can rename them similarly to how you renamed the columns in the census data in Chapter 7).

Next, there are other considerations to examine in a dataset.

## Nulls and non-nulls

You’ll first need to examine the dataset for missing values. Start by quickly reviewing the data with pandas features such as `NYPD.info()` and `NYPD.describe()` (see Figures 8-2 and 8-4).

Using `.info()` can show you column names, the number of non-nulls, and data types (`Dtype`):

```
NYPD.info()
```

The range index in this dataset is 1,115 entries; therefore, any columns with fewer than 1,115 values are missing data.The column non-null count allows you to view missing data and decide which columns have not captured enough data to provide insights.

This dataset’s [documentation](https://data.cityofnewyork.us/api/views/qgea-i56i/files/b21ec89f-4d7b-494e-b2e9-f69ae7f4c228?download=true&filename=NYPD_Complaint_Incident_Level_Data_Footnotes.pdf) states that the null values are likely attributable to changes in department forms and to data being collected inconsistently. In addition, if information was unavailable for 2020 (the year I selected to filter the data) or was unknown at the point of collection, it was classified as `Unknown/Not Available/Not Reported`. It is important to read the supporting documentation to discover the limits of the data, which might in turn limit the questions you can usefully ask.

## Data types

One of your top priorities in data cleaning should be examining the data type of each column in your dataset. The most common, which you should definitely be familiar with are [boolean, integer, float, object, and datetime](https://docs.python.org/3/library/datatypes.xhtml).

The most problematic of these data types is the object. Python objects can include a wide variety of data types. Most often they are strings, but you should know that they can also include integers, floats, lists, and dictionaries. In the pandas library, different data types are detected and classified as NaN (the default marker for “not a number”) or NaT for missing datetimes. The output of `NYPD.info` includes the data type (`Dtype`), or you can use the `dtypes` DataFrame attribute by appending it with a dot– `NYPD.dtypes`.

## Metadata

You can also return information about the shape of the data. This, along with the data type information, compose what we call *metadata*, or data about your data. To see the shape of the NYPD data, run:

```
NYPD.shape
(7375993, 35) 
```

For simplicity in this example, I filtered the data at the source to only include 2020 data so that we are working with a smaller number of records, 1,115 entries ([Figure 8-2](#ch08.xhtml_fig_2_dataframe_summary_of_nypd_info)).

![](assets/data_cleaning_220667_02.png)

###### Figure 8-2\. Dataframe summary of NYPD.info()

The exact time of each complaint’s occurrence, or `CMPLNT_FR_TM`, is listed as an object or string in [Figure 8-2](#ch08.xhtml_fig_2_dataframe_summary_of_nypd_info). Pandas often will guess the type of data in a column when a datetime or other data type is assigned as a string or object. This is often complicated by defaults such as `low_memory = True argument`. Large files are “chunked” and the file often generates columns with multiple dtypes. I would resist simply switching arguments to False, however. It is much more efficient to simply change the dtype manually, as shown in the following code cell:

```
NYPD = pd.read_csv('/content/drive/MyDrive/NYPD_Complaint_Data_Historic.csv',
                   parse_dates=['CMPLNT_FR_TM'])
NYPD.dtypes.head()
CMPLNT_NUM               int64
CMPLNT_FR_DT            object
CMPLNT_FR_TM    datetime64[ns]
NYPD = NYPD.drop(columns =['CMPLNT_TO_DT','CMPLNT_FR_TM','PARKS_NM','HADEVELOPT','HOUSING_PSA'])
```

`NYPD.head()` will update the columns you retain and confirm that your ‘dropped’ columns no longer appear in the dataframe.

You can eliminate columns with incomplete data if they are not relevant to what you are interested in exploring. However, I strongly discourage you from *deleting* data. Often, the reason for some data being missing is as compelling or significant as the data selected for inclusion.

Let’s try this out by identifying a few sample columns to drop from the dataframe, as shown in [Figure 8-3](#ch08.xhtml_fig_3_a_review).

## Summary Statistics

You can examine *summary statistics*, or statistics that summarize your sample data, using .describe().

Look at row counts for another opportunity to identify missing data of the different features in the dataframe. In the output of `df.describe(``)` , the NaN values are excluded so you can see the actual distribution of the data as well as the count of values in each column.

There are also certain measures that can indicate the presence of skewed distributions and outliers. [Figure 8-4](#ch08.xhtml_fig_4_df_describes) is a snapshot of [Energy and Water Data Disclosure for Local Law 84 2021 (Data for Calendar Year 2020)](https://data.cityofnewyork.us/Environment/Energy-and-Water-Data-Disclosure-for-Local-Law-84-/usc3-8zwd), a large dataset that examines energy and water usage in private buildings in NYC. The median or second quartile (Q2), the 50% measure in the table, indicates the *median value*, the point at which half of the values are above and half the values are below.

A quick way to look at the shape of your data is to observe where the Q2, or median, is located. If you look at the second column in [Figure 8-4](#ch08.xhtml_fig_4_df_describes), you can determine if the value of the median is closer to 25% or 75%. If it is closer to 25% or Q1, the data is right-skewed, meaning that 25% of the values are below the value for Q1\. Think of Q1 as values between the minimum value and the median; if it’s located closer to Q3 or 75%, it’s left-skewed. The Q3 value is between the median and the maximum values, indicating that 75% of the reported values will be below the Q3\. This will result in data with a left skew.

# Measures of central tendency

A normal distribution is when the mean, mode, and median are all the same value. A probability distribution or measure of central tendency describes the central value in a distribution when the distribution is not normal, as shown in [Figure 8-3](#ch08.xhtml_fig_3_a_review).

![](assets/data_cleaning_220667_03.png)

###### Figure 8-3\. A review of measures of central tendency

```
df.describe()
```

![](assets/data_cleaning_220667_04.png)

###### Figure 8-4\. df.describe()

Plotting a histogram makes it easier to visualize the shape of the data. There is a right-sided tail, or positive skew, as shown in [Figure 8-5](#ch08.xhtml_fig_4_visualization_of_distribution_of_the_data). This indicates that the mean is greater than the median, which is greater than the mode.

Let’s return to the NYPD data. We can visualize the data and see its distribution:

```
size, scale = 1000, 10
Complaints = pd.Series(np.random.gamma(scale, size=size) ** 1.5)

Complaints.plot.hist(grid=True, bins=20, rwidth=0.9,
                 color='#607c8e')
plt.title('Distribution of Complaint Types')
plt.xlabel('CMPLNT_NUM')
plt.ylabel('OFNS_DESC')
plt.grid(axis='y', alpha=0.75)size, scale = 1000, 10
Complaints = pd.Series(np.random.gamma(scale, size=size) ** 1.5)

Complaints.plot.hist(grid=True, bins=20, rwidth=0.9,
                 color='#607c8e')
plt.title('Distribution of Complaint Types')
plt.xlabel('PATROL_BORO')
plt.ylabel('OFNS_DESC')
plt.grid(axis='y', alpha=0.75)
```

The visualization also indicates a rightward skew of the data in the distribution of complaint types ([Figure 8-5](#ch08.xhtml_fig_4_visualization_of_distribution_of_the_data)).

![](assets/data_cleaning_220667_05.png)

###### Figure 8-5\. Visualization of distribution of the data

[Figure 8-6](#ch08.xhtml_fig_5_nypd_isna_sum) is simply a tally of how many values are missing in each column. Knowing when records are missing before analyzing data provides a level of transparency, and it’s critical to communicate that information when you share your data visualizations.

![](assets/data_cleaning_220667_06.png)

###### Figure 8-6\. NYPD.isna().sum()

`NYPD.isna()` returns the dataframe with boolean values indicating missing values, as shown in [Figure 8-7](#ch08.xhtml_fig_6_dataframe_nypd_isna). In computation, boolean values have only two possible values: True and False often represented as 1 and 0\. `True` in this case indicates missing data. At a glance, you can see where the data is missing.

![](assets/data_cleaning_220667_07.png)

###### Figure 8-7\. Dataframe NYPD.isna()

These are just a few of the options available for exploring a dataframe and understanding the scope of the completeness or nullity of the data.

Now that you’ve found your missing data, what should you do next?

## Replacing missing values

An additional reason for examining the data frame is to review missing values and identify how they’re characterized. Once you know how missing value are recorded in the table, you can replace them with a variable of your selection, for example `NaN`, `unknown`, or another value of interest, using `na_values parameter`:

```
df_test = pd.read_csv("/content/NYPD_Complaint_Data_Historic.csv", na_values = 'NaN')
print(df)
```

Exploring the dataset often reveals inconsistent reporting of missing values in the data tables. The code snippet will query alternative variables, such as “?” and “999”.

# Visualizing data with Missingno

In this section, we’ll work with Missingno again. Missingno can convert tabular data matrices into *boolean masks*, so called boolean masks because *masking* returns data based on certain criteria of the underlying manipulated data. The data returns a True/False boolean according to the indicated criteria. In computation, boolean values have only two possible values. Missingno marks cells that contain data as True and empty cells as False. It can visualize these in a *nullity matrix* ([Figure 8-8](#ch08.xhtml_fig_7_)), a chart that uses white spaces to visually represent missing data and reveal patterns. Where data is present, it is colored in.

In [Figure 8-8](#ch08.xhtml_fig_7_), each column represents a feature in the data and each row represents an observation. The sparkline at the far right of the matrix shows how much data is missing in each record.

Do you see any patterns in the missing data here? I notice that the fourth and fifth bars, which represent complaint ending dates and times, have the same pattern: when one of those two values is missing, the other one is too.

![](assets/data_cleaning_220667_08.png)

###### Figure 8-8\. Nullity Matrix NYPD Complaint dataset

You can use `msno.bar` to display the same information as a column instead of a simplified matrix. The height of the bar equals the nullity, or level of missing data, as seen in [Figure 8-9](#ch08.xhtml_fig_8_nullity_shown_by_column). The taller columns indicate that the value is complete (not missing any data) or close to complete.

```
msno.bar(NYPD.sample(1000))
```

![](assets/data_cleaning_220667_09.png)

###### Figure 8-9\. Nullity shown by column

Evaluating `msno.heatmap(NYPD)` examines *nullity correlation*, or the absence or presence of a variable, and how strongly this impacts the presence of the other variable. Correlation is measured on a scale from -1 to 1, as shown in [Figure 8-10](#ch08.xhtml_fig_9_heatmap_of_nullity_data_nypd). *Zero correlation* means that the presence of one variable appears to be unrelated to whether another variable is present; a correlation score of 1 means that one variable appears whenever the other is present. Negative values indicate *negative correlation:* the presence of one variable indicates that the other variable will not be present.

Values that are either always present or never present are not visualized in the heatmap. For example, there are two columns– RPT_DT (the date of the report to police) and JURIS_DESC (jurisdiction description)--that report no missing data, and they are not visualized in the heatmap. Other values that don’t appear to be measuring anything might be generated from erroneous data. A closer examination of the data might reveal something of interest. Pay attention to values that are below 1: the value of -0.3 in [Figure 8-10](#ch08.xhtml_fig_9_heatmap_of_nullity_data_nypd), for instance, is worth a closer look. For example, a value of less than -1 means the correlation is almost 100% negative.

![](assets/data_cleaning_220667_10.png)

###### Figure 8-10\. Heatmap of nullity data (NYPD)

*Dendrograms*, or tree diagrams, are branching diagrams that visually represent relationships between different groups. The branches are called *clades* and the terminal ends are called *leaves*. The arrangement of the clades tells us which leaves are most similar to each other based on how close together they are. The height of the branch points indicates how similar or different they are from each other: the greater the height, the greater the difference. The closer to 0 the groupings are in the dendrogram, the more closely the presence of nulls in one column is related to the presence or absence of nulls in the other columns.

The [`scipy.cluster.hierarchy.`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.dendrogram.xhtml)[`dendrogram`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.dendrogram.xhtml) composes clusters by drawing a U-shaped link that joins clades. The dendrogram’s orientation defaults to top-down if there are 50 or fewer columns and to left-right when there are more than 50.

In [Figure 8-11](#ch08.xhtml_fig_10_dendrogram_relationships_in_nypd_dataset), the columns denoting the race and sex of the suspect (SUSP_RACE and SUSP_SEX) are more similar to each other than are the columns denoting suspect age group and transit district (SUSP_AGE_GROUP and TRANSIT_DISTRICT).

```
msno.dendrogram(NYPD)
```

![](assets/data_cleaning_220667_11.png)

###### Figure 8-11\. Dendrogram relationships in NYPD dataset

Dendrograms are useful when focusing on the distribution of data within the dataset. The hierarchical clustering quantitatively estimates the relationship of each data point to every other point in the dataset. Cluster distance is on the vertical axis and the distinct data points are shown horizontally. The highest level of granularity is at the level of the data sample, and the dendrogram is a way to visualize this quickly.

# Mapping patterns

QGIS is an additional way to view data and look for patterns in the data. The data in [Figure 8-12](#ch08.xhtml_fig_11_8_12_visualizing_nypd_filtered_crime_data_on_map) is filtered to show only burglaries, to help guide additional insights based on location. Let’s look at how to generate such a map.

![](assets/data_cleaning_220667_12.png)

###### Figure 8-12\. Visualizing NYPD filtered crime data on map

## Latitude and Longitude

The dataset has `Latitude` and `Longitude` columns. You can convert these to point out features, then use `geopandas` to create a map. Let’s use the same file to import data and add a shape file. First, import pandas:

```
import pandas as pd
```

Next, `read_csv` reads the datafile into your notebook:

```
df = pd.read_csv('/content/drive/MyDrive/NYPD_Complaint_Data_Historic.csv')
```

Upload the file directly to Google Colab if that’s what you’re using. You can modify the `df` variable to whatever you prefer. The `df.head()` function will return the first rows in each column:

```
df.head()
```

As a best practice, make sure to capture spellings and capitalizations exactly as they appear in your data, and always list `Longitude` before `Latitude` when writing code.

## Shapefiles

You will use the Python library [Shapely](https://shapely.readthedocs.io/en/stable/manual.xhtml) for *computational geometry,* or working with geometric objects like points, curves, and surfaces. When uploading a shape file, be sure to upload all of the files associated with the shapefile (they’ll have the extensions .dbf, .shx, and .prj) into the same directory. The shapefile in [Figure 8-13](#ch08.xhtml_fig_12_nyc_opendata_borough_boundaries) is from [NYC OpenData Borough Boundaries](https://data.cityofnewyork.us/City-Government/Borough-Boundaries/tqmj-j8zm).

![](assets/data_cleaning_220667_13.png)

###### Figure 8-13\. NYC OpenData borough boundaries

First, import your libraries and packages:

```
!pip install geopandas
import geopandas as gpd
from shapely.geometry import Point, Polygon
import matplotlib.pyplot as plt
street_map = gpd.read_file('/content/tl_2021_36_place.shp')
```

###### Tip

Python libraries are often abbreviated in code. You’ve seen that `pandas` is abbreviated as `pd` and `geopandas` as `gpd`. You will notice `plt` used for `matplotlib`–don’t mistake this for part of a function or argument.

Now Python simply needs to know how to apply the coordinates in a defined space–so you need to define it.

```
# designate coordinate system
crs = {'init': 'epsg:4326'}
# zip x and y coordinates into single feature
geometry = [Point(xy) for xy in zip(df['Longitude'], df['Latitude'])]
# create GeoPandas dataframe
geo_df = gpd.GeoDataFrame(df,
crs = crs,
geometry = geometry)
```

GeoPandas is a *Cartesian coordinate reference system (CRS),* which means that each point is defined by a pair of numerical coordinates, such as latitude and longitude in our example. It assigns geographic data to pandas objects. The `GeoPandas` dataframe has been created from defining our CRS and combining our `Longitude` and `Latitude` columns. The `Point` function in `Shapely` uses the `Longitude` and `Latitude` columns to create a new column labeled `geometry` in [Figure 8-14](#ch08.xhtml_fig_13_adding_a_new_column_geometry).

```
geo_df.head()
```

![](assets/data_cleaning_220667_14.png)

###### Figure 8-14\. Adding a new column, geometry

Here I have enlarged the `figsize` for better visibility, but it will load more quickly at a smaller size. The default units are inches, but [conversions are available](https://matplotlib.org/stable/gallery/subplots_axes_and_figures/figure_size_units.xhtml) for centimeters and pixels as well. The `street_map` is assigned to the axes as that is where we assigned our shape file.

```
# create figure and define axes, assign to subplot (matplotlib)
fig, ax = plt.subplots(figsize=(30,30))
# add .shp mapfile to axes
street_map.plot(ax=ax, alpha=0.4,color='grey')
# add geodataframe to axes
# assign 'OFNS_DESC' variable to represent coordinates on graph
# add legend
# make data points transparent using alpha
# assign size of points using markersize
geo_df.plot(column='OFNS_DESC',ax=ax,alpha=0.5, legend=True,markersize=10)
# add title to graph
plt.title('Reported Offenses', fontsize=15,fontweight='bold')
# set Latitude and Longitude boundaries for map display
plt.xlim(-74.02,-73.925)
plt.ylim( 40.7,40.8)
# show map
plt.show()
```

[Figure 8-15](#ch08.xhtml_fig_14_geodataframe_visualized_on_a_map_of_nyc_boroughs) is a map created from a GeoPandas DataFrame. You can filter and edit the reported incidents to create a more tailored map. (Refer to the Jupyter notebook for additional options.) The `plt.xlim` and `plt.ylim` commands let you select a specific boundary to further edit your projection.

![](assets/data_cleaning_220667_15.png)

###### Figure 8-15\. GeoDataFrame visualized on a map of NYC boroughs

If you would like to select a type of crime from the dataset, use the df.loc function to locate all instances. Here is an example showing burglaries:

```
fig, ax = plt.subplots(figsize=(15,15))
street_map.plot(ax=ax, alpha=0.4,color='grey',legend=True,markersize=20)
geo_df.loc[df['OFNS_DESC'] == 'BURGLARY']
geo_df.plot(ax=ax, alpha=0.5,)
plt.xlim(-74.02,-73.925)
plt.ylim( 40.7,40.8)
plt.show()
```

Or perhaps you want to list a few different offenses:

```
df.loc[df['OFNS_DESC'].isin([value1, value2, value3, ...])]
```

Or a combination of parameters:

```
df.loc[(df['OFNS_DESC'] == value) & (df['TRANSIT_DISTRICT'] == value)]
```

Experiment with asking different questions!

# Conclusion

You have learned a variety of methods useful for cleaning your data. This is important, especially when working with open-source data. For example, community-level data is often entered manually, and misspellings, missing dates, and the absence of geometry variables can limit the utility of these valuable resources.

^([1](#ch08.xhtml_idm45052559360192-marker)) Bilogur, (2018). Missingno: a missing data visualization suite. Journal of Open Source Software, 3(22), 547, [https://doi.org/10.21105/joss.00547](https://doi.org/10.21105/joss.00547)

# About the Author

**Dr. Bonny P. McClain** is a member of the National Press Club, 500 Women Scientists, and Investigational Reporters and Editors allowing access to a wide variety of health policy and health economic discussions.

Bonny applies advanced data analytics including data engineering and geoenrichment to discussions of poverty, race, and gender. Her research targets judgementsabout social determinants, racial equity, and elements of intersectionality to illuminate the confluence of metrics contributing to poverty. Moving beyond zipcodes to explore apportioned socioeconomic data based on underlying population data leads to discovering novel variables based on location to build more context to complex data questions.

In order to influence change or pathways to mitigate factors contributing to “poverty” we need to evaluate the measures that influence the social context. Core themes of racism, class exploitation, sexism and nationalism and heterosexism all contribute to social inequality. Professionally and personally she redefines how we measure these attributes and how we can more accurately identify factors amenable to intervention. Spatial data hosts a variety of physical and cultural features to reveal distribution patterns helping analysts and data professionals understand underlying causes of these patterns. The ability to query these relationships can inform policy and identify solutions.

Bonny is a Tableau User Group Leader, Tableau Speaker’s Bureau member and Data Analytics Professional. Her professional goals include working to improve data literacy through education, Tableau skill integration, as well as R, Python, and Tableau Prep tools, exploring large datasets and curating empathetic answers to larger questions--making a big world seem smaller.