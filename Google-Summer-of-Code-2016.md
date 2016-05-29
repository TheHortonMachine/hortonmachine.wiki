# Project
Development of a model for woody debris flooding hazard in gvSIG 

## Details
In forested mountain landscapes wood can significantly increment the total flow volume during a flooding event. The presence of large wood on river sides has positive effects on hydrogeomorphological diversity of habitats and represents a source of organic nutrients in the water. Therefore a compromise should be reached in the management of vegetation (within river corridors and on connected unstable slopes) aiming to reduce flood hazard while preserving its function of large wood supply for river ecosystems.

The idea of the project is to develop in gvSIG a model for the evaluation of the hazard derived from large wood transportation during flooding events. 

The simplified GIS model should consider:
- the effective presence and characteristics of the vegetation in the inundable river corridors for log requirement
- the characteristics of the flow in the stream network for the transportation of the logs downstream.

With this model the user will be able to make an analysis of the hazard and risk related to the transport of wood during flooding events on a complete river stream with known and commonly used/available GIS data, using directly a GIS for displaying input and outputs.




## Schedule


| Header text | Header text |
|-------|--------|
| 23 May - 29 May | Identification of the main activities and possible issues. |
| 29 May - 5 June | Research a generic allometric function and search and study of the algorithms for evaluating the possibility for the flow to transport the logs downstream. |
| 6 June - 12 June | Participation to the Summer School of **Spatio-Temporal Data Analyses Using Free and Open Source Software** in Matera (Italy) |





# Reports

## 29 May Weekly Report

###What did you get done this week?

I started this GSoC by setting up my development environment and involving my mentors and my PhD supervisors in the identification of the tools to develop in order to get some support from them specially regarding the scientific background of the code.

All the code I will develop during this GSoC will be submitted here:
https://github.com/silviafranceschi/jgrasstools

The work can be divided into three main parts:

1. integration of the position and characteristics of the vegetation (height) in the inundable river corridors extracted from LiDAR data with a SINGLE TREE approach, in general a shapefile containing the position of the trees with in the attribute table the elevation. To do this there are two possibilities:
    * add as input to the submodel _LW09_AreaToNetpointAssociator_ this input as an alternative to the actual inDSM and inStand which are used to evaluate the height and volume of biomass in each pixel connected to the stream network
    * create a new submodel dedicated to LiDAR input to be used in case this type of input is available.

The issues for using this kind of data are two:

    * normally from an automatic extraction of the trees from LiDAR data only the position and height are available, so the problem is: _how to calculate the volume of the biomass without the diameter and the species?_ probably we have to add some additional parameters which are the parameters of a standard allometric function to relate the diameter and the volume to the height

    * _how can we define if the tree is connected to the network?_ in this case we have vectors while the connectivity index is a raster, so probably the best solution will be to rasterize the points in which there are the trees and then proceed with the already developed methodology

2. evaluation of the hydraulic characteristics of the flow in the process of transportation of the logs downstream: we are looking for some bibliography to study regarding this issue

3. integration of the tools in gvSIG via JGrassTools: I followed some webinars at the gvSIG festival about the new development and possibilities given by the gvSIG community, it looks like there are many interesting tools specially for visualizing the data and results.


###What do you plan on doing next week?

Next week I will:

1. analyse in deep the problem of the allometric function and the connectivity index

2. get some paper to read about the relation between hydraulics parameters (water height and velocity) and the capacity of the flow to transport the logs downstream, so I can start reading them during the week after when I will be at a summer school


###Are you blocked on anything?

No known blocking issues. 






# Student's Biography
I am an environmental engineer specialized in hydrology and hydraulic. I graduated some years ago but only 2 years ago I decided to go on with a PhD. During these two years of my PhD I approached Airborne Laser Scanning data to extract information about the vegetation using a so called single tree approach. I developed some tools to extract the position of the single trees, the height and the volume of the biomass directly from LiDAR data (DSM, CHM and point cloud) with an average precision greater than 70% for all the evaluated variables in different forest structures.
My specific scientific background is in hydrology, and in particular in the development of distributed and semidistributed hydrological models. In the past I contributed to the development of the two main hydrological models of the JGrasstools library, Peakflow and NewAge together with several other geomorphological tools. 

### Computing experience
The last two years I participated in the GsoC program with:
* a model for the estimation of inundated areas and large wood recruitment and transportation during flooding events. The transportation of wood was developed only considering a user defined length of the logs and the width of the sections without a specific evaluation of the available vegetation (position and height) and without any link to the discharge flowing which are all important parameters to consider to evaluate the capacity of the water to carry the logs downstream and to evaluate the amount of biomass clogging the sections
* a simple 1-D GIS based hydraulic model for evaluating the water depth and velocity inside the streams. The model requires as input the water discharge in the upstream section (calculated with an hydrological model), the geometry of the sections (derived from the DTM), and some hydraulics parameters valid in general for the river or specific for each section.
JGrassTools is an environmental processing library which started as a hydro-geomorphological processing toolkit and is in development around 10 years now. It is supported by the Department of Environmental and Civil Engineering of the University of Trento (professor Rigon) and by the Department of Forestry of the Science and Technology of the Free University of Bolzano (professor Tonon).


### GIS experience as a user
I am a power GIS user, actually I am trying to migrate all my stuff to use gvSIG, but I know also uDig, GRASS and QGIS.


### GIS programming
In the last 10 years I actively contributed to the JGrassTools project with some scientific models in the field of hydrology, hydraulic and geomorphology. I also contributed to the development of a fully distributed hydrological model at the university department.
I also contributed the design of some tools and functionalities of Geopaparazzi.
Recently I approached the gvSIG community to start to understand how to give some contribute in the development of scientific tools.

[[Category:Google Summer of Code|https://wiki.osgeo.org/wiki/Category:Google_Summer_of_Code]]