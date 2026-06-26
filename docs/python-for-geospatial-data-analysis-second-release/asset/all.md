![](Images/cover.png)

![](Images/cover.png)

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

See [http://oreilly.com/catalog/errata.csp?isbn=9781098104795](http://oreilly.com/catalog/errata.csp?isbn=9781098104795) for release details.

The O’Reilly logo is a registered trademark of O’Reilly Media, Inc. *Python for Geospatial Data Analysis*, the cover image, and related trade dress are trademarks of O’Reilly Media, Inc.

The views expressed in this work are those of the author, and do not represent the publisher’s views. While the publisher and the author have used good faith efforts to ensure that the information and instructions contained in this work are accurate, the publisher and the author disclaim all responsibility for errors or omissions, including without limitation responsibility for damages resulting from the use of or reliance on this work. Use of the information and instructions contained in this work is at your own risk. If any code samples or other technology this work contains or describes is subject to open source licenses or the intellectual property rights of others, it is your responsibility to ensure that your use thereof complies with such licenses and/or rights.

978-1-098-10472-6

# Chapter 1\. Introduction to Geospatial Analytics

Are you a geographer, geologist, or computer scientist? Impressive if you answered yes, but I am a spatial data analyst. In a nutshell, I am interested in exploring data and integrating location. Now that access to location data and geospatial datasets is fairly ubiquitous, most of us are becoming data curious regardless of professional title or area of study. Appreciating the *where* in our analyses introduces a new dimension of comprehending the impact of a wider variety of features on a particular observation or outcome. I spend a lot of professional time examining public health data and large open source datasets in healthcare. Once you become familiar with geocoding and spatial files, not only can you curate insights across multiple domains but you will also be able to target areas where profound gaps exist.

This is also the age of citizen scientists. The accessibility of open source tools and massive open online courses (MOOCs) empowers a broader range of not only professionals but also the data curious. Perhaps you have a hobby or interest in a certain species of bird and would like to access spatial data to learn about their habitats. Where are they nesting? Where are they traveling from and to? Which habitats support the most species and how is this changing over time? You might be able to create maps of your sightings or other variables of interest. We’ll explore this idea a little later when we generate a data question to explore.

Meanwhile, if you are interested in a citizen scientist project look no further than the New York Public Library (NYPL) Map Warper project. As you might imagine, NYPL has a vast amount of historical maps. The challenge is to correct the errors in outdated survey technology by searching for modern matching *ground control points* (GCPs) and warp the image accordingly. This is known as *map rectification*.

The [NYPL Map Warper](http://maps.nypl.org/warper) (shown in [Figure 1-1](#ch01.xhtml_fig_1_map_of_manhattan_from_1870)) is a tool for *rectifying* (digitally aligning) historical maps from the NYPL’s collections to match today’s precise maps. Visitors can browse already rectified maps or assist the NYPL by aligning a map. Everyone is welcome to participate!

![Map of Manhattan from 1870](Images/untitled_080275_01.png)

###### Figure 1-1\. Map of Manhattan from 1870

I have used rectified maps to explore development over time in different cities or to accurately reimagine a historical location. How do investments in infrastructure and industrial development impact neighborhoods over time, for example? [Figure 1-2](#ch01.xhtml_fig_2_rectified_contemporary_manhattan_map) shows a rectified map.

![Rectified contemporary Manhattan map](Images/untitled_080275_02.png)

###### Figure 1-2\. Rectified contemporary Manhattan map

There are many opportunities for professionals across multiple industries to include location intelligence in their analytics. Location intelligence describes actionable information derived from exploring geospatial relationships when formulating data questions and evaluating hypotheses. Open source tools are welcoming new end-users, and what we need is a lexicon applicable to a myriad of diverse interests, resources, and learning pedigrees. Yes, enterprise solutions are powerful, but many have limited access to subscription-based applications and tools. There are a variety of options in geographic information systems (GIS) software with pros and cons associated with all of them. I will mention a few when they come up, but although I have access to both ArcGIS also known as Aeronautical Reconnaissance Coverage Geographic Information System and QGIS, Quantum GIS I like to give QGIS the main stage. It is truly open source, meaning that you don’t need different levels of licensing for access to all of the available tools. Since this book is intended for a wide level of interests, I want you to be able to explore all of the tools. In my professional work, yes I will move between both ArcGIS and QGIS -- mainly for access to the abundant catalog of GIS datasets in ArcGIS online. I did have to learn the hard way when geocoding in ArcGIS. ArcGIS uses a credit system, and it was easy for me to unknowingly get on the wrong end of it. I didn’t realize that the paid service kicked in fairly automatically when I uploaded a CSV file with location data. QGIS, on the other hand, offers two options we will explore later -- both free.

The polygons on the map in [Figure 1-3](#ch01.xhtml_fig_3_race_and_diversity_arcgis) are different colors corresponding to racial categories. What might we determine about these clusters if we also examine other attributes? Let’s sit with these questions for a while. I will give you a hint: the devil is in the details, or should I say, is in the *layers*. The polygons are shaded based on areas where a certain race is the majority population. This is a good place to introduce the expression *defaults should not be the endpoints*. A deeper understanding of GIS will allow you to move away from default settings and create unique and deeper insights.

![Race and diversity ArcGIS ](Images/untitled_080275_03.png)

###### Figure 1-3\. Race and diversity (ArcGIS)

Spatial Data Analysis 101 tells us that any analysis requires a defined question. Once you formulate the question you can discover whether there is data that will help you answer or address the hypothesis. I don’t mean cherry-picked data, but all of the data imperative to shape a hypothesis or generate an insight. Should race be treated like a poor biologic proxy for something else or as a social or political construct? We need to understand the variables we have gathered to be able to curate empathy, reveal policy gaps, or address unmet health needs. We may need to reformulate our question if faced with missing data or resources we are unable to access.

When you become familiar with Census data you begin to understand the heavy lifting race has been asked to accomplish. The ability to now examine data on place (housing, employment, transportation, and education to name a few) illuminates the role of spatial data and launched my integration of geospatial applications like ArcGIS and QGIS into my talks about poverty, racial inequity, structural determinants of health, and a wide variety of new questions continuing to emerge. When you rely on spreadsheets or tables of data, I would argue in the absence of spatial considerations you might be missing out on critical insights. Static metrics like where a road might be located, or the coordinates of a specific event, or dynamic measures like the spread of an infectious disease become more powerful when integrated with location intelligence.

A problem uniquely solved by spatial analysis examines the relationships between features identified within a geographic boundary. For example, non-geographic data describes how values are distributed--and we can rely on descriptive statistics. But what if we are curious about the impact spatial relationships might have on these values?

At first glance we can appreciate county level race variables from the American Community Survey. We can see clusters of categorical variables, but do we know anything else? These are predominant categories in each region, but what else might we want to know? This is where geospatial data becomes so valuable.

###### Note

The annual [American Community Survey](https://www.census.gov/programs-surveys/acs) (ACS) replaced the long form of the decennial census appearing in 2005 and contains a wide variety of questions to identify shifting demographics for gathering information about local communities.

What if we think a little more outside the box? This map you see in [Figure 1-4](#ch01.xhtml_fig_4_risk_index_summer_meals_arcgis) was created as an exploration of populations where an unexpected emergency would exceed the financial wherewithal of a family. The red squares now tell us that these are the families at the most risk, and bigger squares reflect a larger number of households. To demonstrate the value of geospatial analysis, the green squares are the sites for the summer meal sites in 2020 during the global pandemic. The summer meal sites are part of the Summer Food Service Program (SFSP) serving free meals to low-income children when school is not in session at approved locations.

![Risk Index Summer Meals ArcGIS ](Images/untitled_080275_04.png)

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

![Geographic coordinate system.](Images/untitled_080275_05.png)

###### Figure 1-5\. Geographic coordinate system.

If you use OpenStreetMap or Google Maps you will be familiar with the Web Mercator coordinate system. Familiarity with variations of these maps will allow you to select the optimal projection as compromises will need to be made. For example, in my work in population health, it is critical that area is maintained on projections. If I’m mapping percentages or raw numbers on a map, and I want to be as impartial as possible, making a small place look too large compared to other places, there’s an inherent bias there that affects my interpretation of that map. I’m going to do my best to look at the projection’s weaknesses and its strengths and say, “I’m going to choose one that maintains area.”

Maps that maintain area are called *equal area projections*. Later chapters discuss this in more detail. I will review QGIS and ArcMap and show how they convert projections for the best cartographic results. Because the earth is not a perfect sphere, we do have to make compromises and accept a little bit of distortion. But if we ensure that the measures most relevant to our visualization are captured in the coordinate system we select, we are most of the way there. Naturally we would like our values to closely match the actual values in the real world. The reality of a “where” question in an interesting dataset is often the impetus for visual communication. For example, spatial phenomena are often iterative instead of linear. Perhaps you are intrigued by an extent or scale of a systematic geography. Where do you begin? The whole world won’t fit on a piece of paper or a computer screen--at least not in a visibly available manner for interpretation.

The error or deviation from the accuracy of a globe (remember we are trying to represent the ellipsoid geometry on a flat surface) is typically measured by the Goldberg-Gott error score. The most recent attempt at minimizing the error was researched by J. RIchard Gott and colleagues. For reference the popular Mercator projection ([Figure 1-7](#ch01.xhtml_fig_7_mercator_projection)) has an error score of 8.296 while the Winkel Tripel comes in at 4.563\. The lower score reflects fewer errors or compromises in the rendering of the flat map. The new J.Richard Gott map (0.881) has the lowest error score to date when compared to a globe (0.0).

![Equal area projections](Images/untitled_080275_06.png)

###### Figure 1-6\. Equal area projections

[Figure 1-6](#ch01.xhtml_fig_6_equal_area_projections) shows a few projections, and you can see the impact on our visualization. If you view Greenland in all of these equal-area projections, you can see that it remains the appropriate scale.

Mercator projection maps, on the other hand, like the one shown in [Figure 1-7](#ch01.xhtml_fig_7_mercator_projection), distort in the area near the poles. We can demonstrate the differences in the maps we create based on which projection we select. This will be evident when we make our selection of coordinate systems in later chapters.

![Mercator projection.](Images/untitled_080275_07.png)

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

![Building types in NYC](Images/untitled_080275_08.png)

###### Figure 1-8\. Building types in NYC

Geographical systems can work with many types of data. Vector data is what we are referring to when we think of points, lines, or polygons (like a shapefile, for example) and LIDAR (light detection and ranging) surveys. When examining a GIS environment like a landscape, for example, everything within the range of your vision is a feature when rendered in an application like QGIS. Details about the features are captured as attributes.

When location data appears in a spreadsheet, the columns for latitude and longitude create a point. The air quality spreadsheet shown in [Figure 1-9](#ch01.xhtml_fig_9_) has geographic (*latitude* and *longitude*) and non-geographic data (air quality measurement in the *value* column), allowing a GIS application to add information associated with a particular geographic location. A point feature has an X, Y, and (optionally) Z value. The most familiar coordinate projection system is longitude and latitude. You can be dropped anywhere in the world, and if you provide your longitude (X) and latitude (Y), your location is known -- that’s precisely what we mean by a *point* attribute. This coordinate accurately describes where a particular place is on the earth’s surface. Point attributes can be quantitative or qualitative descriptions.

![](Images/untitled_080275_09.png)

###### Figure 1-9\.  

*Raster* data, such as that shown in [Figure 1-10](#ch01.xhtml_fig_10_example_of_raster_data_qgis), is digital data displayed as a pixelated image, with each pixel corresponding to a specific geographical location. In vector data, instead of a matrix of pixelated data we have points and lines. Both of these types of data will be easier to visualize once we being working with actual data.

![Example of raster data QGIS ](Images/untitled_080275_10.png)

###### Figure 1-10\. Example of raster data (QGIS)

# Evaluating and Selecting Data

There are many datasets to explore for use in tutorials for learning a new skill, following along in a new application, or even for launching your own independent geospatial project. Most of the datasets you will see in this book have been vetted and found workable on a wide variety of applications and workflows.

Before selecting your dataset, you need to evaluate the data. The information about your dataset is called *metadata*. You can learn a lot by looking through the metadata, but the most important information about your data includes geographic area, attributes, map projection, scale, and whether there is a fee to use it. You can think of metadata as the label on a can of soup. You want to know what the ingredients might be, and more importantly, whether the soup is good for you. [Figure 1-11](#ch01.xhtml_fig_11_example_of_metadata) shows an example of metadata.

Often there is also a supplemental data file that describes attributes like field headings. This is typically called a *data dictionary*.

![Example of metadata](Images/untitled_080275_11.png)

###### Figure 1-11\. Example of metadata

Although it can be tempting to explore your own interests and data, I suggest first attempting to follow along with the following suggested data resources. Once you feel confident, then explore and see what you can discover:

*   [National Geospatial Program](https://www.usgs.gov/core-science-systems/national-geospatial-program/data-tools)

*   [Geographic Resources Analysis Support System (GRASS)](https://grass.osgeo.org)

*   [OpenGeoportal](http://opengeoportal.io)

*   [ServirGlobal](https://www.servirglobal.net/#data%5C&maps)

*   [DIVA-GIS](http://www.diva-gis.org/Data)

*   [Natural Earth](https://www.naturalearthdata.com)

*   [OpenStreetMap](https://www.openstreetmap.org)

*   [The National Geospatial DIgital Archive](http://www.ngda.org/home.html)

*   [National Historical Geographic Information System (NHGIS)](https://www.nhgis.org)

*   [Geography and American Community Survey (US Census)](https://www.census.gov/programs-surveys/acs/geography-acs.html)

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

![San Francisco depicted as a raster QGIS ](Images/untitled_128888_01.png)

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

![Population data QGIS ](Images/untitled_128888_02.png)

###### Figure 2-2\. Population data (QGIS)

If you click around the map after selecting the Identify features icon (the small “i” inside a blue circle) and select a point on the map a list of features is displayed ([Figure 2-3](#ch02.xhtml_fig_3_population_data_by_population_expression_window_q)). In the right panel in [Figure 2-3](#ch02.xhtml_fig_3_population_data_by_population_expression_window_q) you are viewing attributes.

You will explore many of these geospatial and non-geospatial features a little later on when we begin working in the Python console.

![Population Data by Population Expression window QGIS ](Images/untitled_128888_03.png)

###### Figure 2-3\. Population Data by Population Expression window (QGIS)

Describing different types of attributes might be helpful as you explore the attribute table. We will do this in detail when we build maps together in Chapter 5\. Does the measure we hope to map depend on the size of the unit? For reference, I selected pop_max as an attribute, which is an example of a *spatially extensive attribute*. Population counts are associated with an area, but if we divide the population into smaller areas, the counts would not necessarily be proportional, since population is rarely uniformly distributed. Because we are summarizing a specific area, population counts, for example, are only accurate if they represent the area as a whole. These attributes apply to length, area, or volume, for example. If you change the length, or increase or decrease the area or the volume, you are changing the size of the unit, so the measures will change.

A *spatially intensive attribute* like population density is not dependent on the size of the area. If the unit is assumed to be homogenous, then these values can describe any part of it, whereas spatially *extensive* variables, such as population count, are spatially dependent.

[Figure 2-4](#ch02.xhtml_fig_4_select_by_expression_window_qgis) displays the expression window where you are able to select populations that are larger than 1,000,000\. Selecting pop_max and writing a simple SQL expression including the “adm0cap” field from the attribute table selects cities larger than 1,000,000 that are also capital cities. If you are interested in examining specific parts of the population you can filter the values to represent specific attributes.

![Select by Expression Window QGIS ](Images/untitled_128888_04.png)

###### Figure 2-4\. Select by Expression Window (QGIS)

In [Figure 2-5](#ch02.xhtml_fig_5_population_data_by_population_expression_window_q) you see the yellow subset of values that meet the criteria displayed in [Figure 2-4](#ch02.xhtml_fig_4_select_by_expression_window_qgis), populations over 1 million and also a capital city (yellow).

![Population Data by Population Expression window QGIS ](Images/untitled_128888_05.png)

###### Figure 2-5\. Population Data by Population Expression window (QGIS)

[Figure 2-6](#ch02.xhtml_fig_6_travel_times_uber_data) is an example of spatial big data. A visual approach to spatial analysis integrated with urban motility data from Uber demonstrates efficiencies and gaps in existing infrastructure allowing targeted investment at the city level. [Uber Movement](https://movement.uber.com/?lang=en-US) dataset captures zone to zone travel times across a city. Depending on the city you select (I explored NYC, San Francisco, and Paris), there might be additional measures such as mobility density or how many vehicles are within a certain area (heatmap) or how fast vehicles are traveling (speed). The legend indicates purple areas on the map as having the most traffic density.

![Travel times Uber data ](Images/untitled_128888_06.png)

###### Figure 2-6\. Travel times Uber data

On Uber Data website, you can view several options for looking at data within the website interface, such as adding bike lanes to the visualization, examining traffic density by viewing the mobility heatmap, and if you click the Product Type dropdown menu you can choose to view travel times or speeds.

All of this is available within the interface. You are also able to download the data and import into QGIS and begin to explore on your own. I will introduce you to QGIS and provide guidance for interactive in later chapters but if you are anything like me--you might want to practice downloading data and accessing within QGIS. Be certain to download all the files including the GEO Boundaries, [Figure 2-7](#ch02.xhtml_fig_7_downloading_data_from_uber_movement) red outline.

This is the interface you will see when you opt to download data for a more detailed analysis of the Uber data.

![Downloading data from Uber Movement](Images/untitled_128888_07.png)

###### Figure 2-7\. Downloading data from Uber Movement

By way of an example, let’s observe distances within 30 minutes of the Civic Center in San Francisco in [Figure 2-8](#ch02.xhtml_fig_8_uber_travel_times_in_san_francisco). These types of maps are known as *isochrone maps*. Isochrone maps depict areas accessible within a specific time threshold and are an example of a resource for making key decisions about spatial concepts.

Simply by writing Python code it is possible to visualize the geographic areas within a 30-minute travel distance of a location in San Francisco. Downloading data on the Uber Movement website it is possible to ask bigger questions within the QGIS platform.

![](Images/untitled_128888_08.png)

###### Figure 2-8\. Uber travel times in San Francisco

We will delve more into the “how to” of creating visualizations and maps after a brief introduction to Python. You don’t need prior knowledge to be able to follow along, and my goal is to give you a nice starting point to begin coding beyond the Python console in QGIS. So far, there has been no need to write any Python code, and the maps presented are easily generated without integrating any additional frameworks.

# Mapping Inequalities

Before we launch into integrating Python with QGIS and other platforms, I wanted to end this chapter with a powerful visualization that demonstrates the value of place and location when considering a data question.

[Mapping Inequality Redlining in New Deal America](https://dsl.richmond.edu/panorama/redlining/#loc=14/36.112/-79.837&city=greensboro-nc&text=intro) presents data from the Home Owners’ Loan Corporation (HOLC). Here’s how the site introduces the project:

Among the thousands of area descriptions created by agents of the federal government’s Home Owners’ Loan Corporation between 1935 and 1940, the one that was written for what is now called the Carver Heights neighborhood in Savannah, Georgia, stands out. HOLC staff members, using data and evaluations organized by local real estate professionals--lenders, developers, and real estate appraisers--in each city, assigned grades to residential neighborhoods that reflected their “mortgage security” that would then be visualized on color-coded maps. Neighborhoods receiving the highest grade of “A"--colored green on the maps--were deemed minimal risks for banks and other mortgage lenders when they were determining who should receive loans and which areas in the city were safe investments. Those receiving the lowest grade of “D,” colored red, were considered “hazardous.”

The interactive website allows selection of specific cities of interest. I selected NYC to see historical areas where I spend a lot of time. I have walked the neighborhoods of NYC for many years, watching economic investments into neighborhoods once too dangerous to roam. The 1930s redlining highlighted park hugging neighborhoods as “still desirable” and “best” as long as distance was kept from Harlem and primarily black neighborhoods.

The power of “place” extends to the modern era whereby mortgage security redlining is no longer a “formal” practice, but many of these areas have locked- in land-use systems.

![HOLC grades in NYC Redlining Map of the 1930s](Images/untitled_128888_09.png)

###### Figure 2-9\. HOLC grades in NYC Redlining Map of the 1930s

*Redlining* locks in place land-use systems so that certain areas outside of the best classifications (green or blue) will likely have more flooding (more asphalt), fewer parks, limited treeline, closer proximity to waste disposal, and closer proximity to interstate freeways (pollution), and likely have experience higher surface temperatures adding the additional risk of adverse climate effects.

Urban heat islands are man-made or natural locations with higher temperatures. Neighborhoods with more greenery, less impervious surfaces or less industrial or buildings are yellow with the warmer areas indicated by orange to red hues. The incredible evolution of NYC since redlining of neighborhoods perceived as dangerous to its current overall low urban heat seem the exception to these land-use trends. If you explore the cluster of urban heat islands (marked by arrows) and revisit [Figure 2-9](#ch02.xhtml_fig_9_holc_grades_in_nyc_redlining_map_of_the_1930s) these might be areas for deeper investigation.

![](Images/untitled_128888_10.png)

###### Figure 2-10\. Urban heat islands, ArcGIS

The historic map shown in [Figure 2-11](#ch02.xhtml_fig_11_holc_grades_in_nyc_redlining_map_of_the_1930s_qgis) was generated in QGIS using downloadable data from the Mapping Inequality website. We could rectify the map with modern maps and add population demographic data and climate information to tell a complete story, a story impossible to tell without thinking spatially.

![HOLC grades in NYC Redlining Map of the 1930s QGIS](Images/untitled_128888_11.png)

###### Figure 2-11\. HOLC grades in NYC Redlining Map of the 1930s QGIS

I was curious to see how cleanly the historic map might be recreated within QGIS. I manually updated the legend but otherwise, the spatial elements were pulled into the map fairly seamlessly.

[Figure 2-12](#ch02.xhtml_fig_12_attribute_table_holc_grades_in_nyc_redlining_map) includes the attributes `“state”`, `"city"`, `"holc_grade"`, `neighborhood` and `area` descriptions available as additional information to create a narrative. Attribute tables are resources for geographic and non-geographic data.

![Attribute table HOLC grades in NYC Redlining Map of the 1930s](Images/untitled_128888_12.png)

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

![](Images/untitled_498834_01.png)

###### Figure 3-1\. Urban heat islands in San Francisco, ArcGIS Online

Looking at this sample data from San Francisco -- [DataSF](https://datasf.org/opendata/)-- you can download the shape files (.shp) from these 3 data resources.

[Equity Strategy Neighborhoods](https://data.sfgov.org/Transportation/Equity-Strategy-Neighborhoods/f8bh-m8ez), [SF Urban Tree Canopy](https://data.sfgov.org/Energy-and-Environment/SF-Urban-Tree-Canopy/55pv-5zcc), and [SF_neighborhoods](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Analysis-Neighborhoods/p5b7-5n3h)--you will return to these files as soon as you set up your workspace.

![](Images/untitled_498834_02.png)

###### Figure 3-2\. Sample data visible in map canvas QGIS

First, let’s get familiarized with the workspace and console. You will need to learn a few basics before adding layers to the map canvas.

# Exploring the QGIS workspace

QGIS is a Geographic Information System (GIS) application that runs in a system agnostic manner and supports a wide variety of vector and raster formats in addition to databases. Once you download [QGIS](https://qgis.org/en/site/about/index.html), you will also have a working Python installation on your system.

## The Python plugin

We will begin by using PyQGIS to navigate a sample project. You will upload data layers and learn how to interact with them using the Python console. Open the Python console by either selecting the icon in the toolbar at the top of your window or go to Plugins >> Python Console from the menu bar. Although we aren’t engaging with the Processing Toolbox yet, you can also see a Python icon for accessing scripting functions and templates visible on the docked panel on the right of the window.

![](Images/untitled_498834_03.png)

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

![](Images/untitled_498834_04.png)

###### Figure 3-4\. Python Console (on left) and a Python code editor (on the right)

Reading the toolbar icons from left to right you will see the Clear console (removes contents in console), Run command, Show editor, Options, and the Help window.

Selecting Options in the toolbar provides access to the options available for setting a font and additional customization. [Figure 3-4](#ch03.xhtml_fig_4_python_console_on_left_and_a_python_code_editor) displays the options in the dialogue box.

The code editor also lists icons for functions when creating scripts directly in the editor window. Continuing left to right the Open Script is where you can open an existing Python script, Open in External Editor allows you to access your default editor like [PyCharm](https://www.jetbrains.com/pycharm/) or something similar, Save, Save As, Run script, Find Text, Cut, Copy, Paste, Comment (#in front of a line allows you to include text without confusing it as code), Uncomment, Object Inspector (active in an active script, provides information about classes, methods, and functions).

You can open a vector layer by selecting it in the browser window, clicking on it in the Data Source Manager or dragging it directly onto the canvas.

Before we explore a multilayer example, let’s load a vector layer using Python. This is the neighborhood layer from [Figure 3-1](#ch03.xhtml_fig_1_urban_heat_islands_in_san_francisco_arcgis_online). The ‘Path to your shape file.shp’ is the URL of where you downloaded your files. If you go to the Browser panel and locate the downloaded file, the URL is retrievable from Layer Properties as displayed in [Figure 3-5](#ch03.xhtml_fig_5_5_loading_data_from_the_browser).

## Accessing the data

![](Images/untitled_498834_05.png)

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

![](Images/untitled_498834_06.png)

###### Figure 3-6\. Layer properties: adding Labels to map

Although you obtained the polygons of the neighborhoods now you also generated labels.

![](Images/untitled_498834_07.png)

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

[Figure 3-8](#ch03.xhtml_fig_8_8_types_of_panels_available_qgis) shows the list of all of the available Panels. [The QGIS User Guide](https://docs.qgis.org/3.16/en/docs/user_manual/index.html) can provide details for the different options. I will walk you through the Panels I use in almost all of the map projects I create.

![](Images/untitled_498834_08.png)

###### Figure 3-8\. Types of panels available QGIS

Click on View in the menu bar and scroll down to Panels. As seen in [Figure 3-10](#ch03.xhtml_fig_10_10_adding_open_street_map_as_a_background_layer) in the lower left corner, Panel options are now visible and you can dock them onto your canvas to be accessible while you are building a visualization (map) and interacting with the features and underlying data. I suggest docking Layers >> Layer Styling >> Browser >> Processing Toolbox. As you begin working, you can remove or add Panels simply by returning to this window or deleting them directly from the canvas.

In the example you can see the Layers at the upper left window have been moved into a hierarchy that allows each to be visible. For example, the labels for the neighborhoods need to be at the highest level so they aren’t buried beneath the other features or polygons.

![](Images/untitled_498834_09.png)

###### Figure 3-9\. Editing the layers on the map canvas

In the Layers Panel you can also adjust opacity and colors. You want to be certain that the Equity Strategy Neighborhoods are visible but aren’t masking the SF Urban Tree Canopy beneath.

To dock them you can drag them on top of one another to save space and move between them as needed by selecting the panel. If you decide you prefer to undock them click the stacked image as seen in [Figure 3-9](#ch03.xhtml_fig_9_9_editing_the_layers_on_the_map_canvas), and one by one they will undock.

Select the Panels and arrange them on the canvas. One final step is to add the **Open Street Map** layer. Select Data Source Manager from the toolbar and click **XYZ**. QGIS natively supports XYZ tiles as background layers such as **Open Street Map**. The connection is actually a png file, https://tile.openstreetmap.org/{z}/{x}/{y}.png

![](Images/untitled_498834_10.png)

###### Figure 3-10\. Adding Open Street Map as a background layer

## Web Feature Service (WFS)

The SF open data is downloadable in several different formats once we download and connect by URL in the Python console. Let’s explore another open data set from Massachusetts. There are many ways to connect to data in QGIS and Web Feature Service (WFS) specification is a type of provider key that allows access to geographic features with the geometry and attributes available for your queries and analyses.

Connect to the data by selecting Layer >> Data Source Manager or by clicking the icon in the toolbar.

The sample data is from the state of Massachusetts. [MassGIS Bureau of Geographic Information](https://www.mass.gov/info-details/special-topic-web-maps#environmental-maps-) offers a variety of maps.

Open Data Source Manager and Select WFS/OGC API - Features

![](Images/untitled_498834_11.png)

Connect to the service by entering the URL as [http://giswebservices.massgis.state.ma.us/geoserver/wfs](http://giswebservices.massgis.state.ma.us/geoserver/wfs?version=1.0.0) into the dialogue field, creating a Name for the connection MASS_Sample and clicking okay. The defaults are fine.

![](Images/untitled_498834_12.png)

###### Figure 3-11\. Web Feature Service (WFS) connection details

The new connection appears in Server Connections. Click Connect and you will see the list of available layers:

![](Images/untitled_498834_13.png)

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

![](Images/untitled_498834_15.png)

The documentation describing the [QgisInterface](https://qgis.org/pyqgis/master/gui/QgisInterface.html) lists the full functionalities of this particular class. We are only exploring a sample during this quick overview of the console.

## Discovering attributes

![](Images/untitled_498834_16.png)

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

![](Images/untitled_498834_17.png)

###### Figure 3-14\. Attributes and properties of selected Layer, GISDATA.AIRPORTS_PT.

Adding sample code to the Python console will also generate the information for the map layer. Running the code in the editor instead of the console will allow you to save the code. We have been using exercises for exploratory and learning purposes but often you will want to save the script for analytic functions. We will explore scripting in a later chapter when we examine statistical capabilities in GIS.

![](Images/untitled_498834_14.png)

The Layers are now able to be modified to make features visible and clearly understood. For example, since the colors generated are often random, I customized the Layer Styling so wetlands are blue and the ACECS polygons are green.

![](Images/untitled_498834_18.png)

###### Figure 3-15\. Layers and attribute table

We are now able to view the map and explore airport locations, roadways, wetlands and potential impacts on ACECS areas. In later chapters we will analyze relationships between layers.

![](Images/untitled_498834_20.png)

###### Figure 3-16\. Map of Massachusetts ACECS areas

# Summary

This chapter provided foundational concepts to level-set skills as we move on to geospatial topics like spatial algorithms, data engineering, prediction modeling and forecasting, and machine learning.

You learned how to download QGIS and customize your workspace to be able to upload data from different provider keys both within the console and directly from the browser. We also customized our maps to increase legibility becoming familiar with the canvas and Layer styling.

In coming chapters you will continue to build your Python skills with examples, interacting with additional tools like Google Earth Engine and ArcGIS.

# Resources

Python resources:

*   [Python Foundation for Spatial Analysis (Full Course Material)](https://courses.spatialthoughts.com/python-foundation.html#introduction)--Ujaval Gandhi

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

# About the Author

**Dr. Bonny P. McClain** is a member of the National Press Club, 500 Women Scientists, and Investigational Reporters and Editors allowing access to a wide variety of health policy and health economic discussions.

Bonny applies advanced data analytics including data engineering and geoenrichment to discussions of poverty, race, and gender. Her research targets judgementsabout social determinants, racial equity, and elements of intersectionality to illuminate the confluence of metrics contributing to poverty. Moving beyond zipcodes to explore apportioned socioeconomic data based on underlying population data leads to discovering novel variables based on location to build more context to complex data questions.

In order to influence change or pathways to mitigate factors contributing to “poverty” we need to evaluate the measures that influence the social context. Core themes of racism, class exploitation, sexism and nationalism and heterosexism all contribute to social inequality. Professionally and personally she redefines how we measure these attributes and how we can more accurately identify factors amenable to intervention. Spatial data hosts a variety of physical and cultural features to reveal distribution patterns helping analysts and data professionals understand underlying causes of these patterns. The ability to query these relationships can inform policy and identify solutions.

Bonny is a Tableau User Group Leader, Tableau Speaker’s Bureau member and Data Analytics Professional. Her professional goals include working to improve data literacy through education, Tableau skill integration, as well as R, Python, and Tableau Prep tools, exploring large datasets and curating empathetic answers to larger questions--making a big world seem smaller.