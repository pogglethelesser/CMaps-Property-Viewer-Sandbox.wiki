# Welcome to the CMaps-Property-Viewer-Sandbox wiki!

This is a testing space for trying out potential options and other R&D for the Canterbury Maps replacement property viewer.

## Basic Details:
Solution is built in Angular JS v1 utilising the [ESRI Angular API v2](http://esri.github.io/angular-esri-map/#/home) (which utilises v4.0 of the [ArcGIS API for JS](https://developers.arcgis.com/javascript/)).  

## Concept for POC

Straw-man of how the different parts of the app.

![Concept Image](https://github.com/pogglethelesser/CMaps-Property-Viewer-Sandbox/blob/master/Concept_Content/Property_Viewer_Strawman.JPG?raw=true)

Identified parts:
* **Type-ahead search box** - where user enters property address
* **Interactive context map** - shows the property boundary, and potentially other points of interest (POI).  Stretch goal of having an option to display as the map as a full screen map. 
* **Core Property Info** - section where core info about the selected property (or selected object) is displayed. Examples include:

![Core Datasets](https://github.com/pogglethelesser/CMaps-Property-Viewer-Sandbox/blob/master/Concept_Content/Property_Viewer_Core_Datasets.JPG?raw=true) 

* **Intersecting features** - area displays info about objects that intersect the current selected property or object.  Default returned items should be relevant to the type of area the property is located in i.e. if the property is in an urban area, info on things like building consents, onsite 3 waters, planning zones, etc are displayed.  In rural areas things like land use consents, wells, etc are displayed.  The default types of features returned and how the data is rendered should be configurable.  A stretch goal for being able to let the user add or remove types of intersecting feature to return info about.  Also option to choose to display the features on the context map (or another map). 
* **Nearby features** - area displays info about objects that are within the vicinity of the selected property or object.  As with intersecting features default items should be relevant to the type of area i.e. if the property is in an urban area, info on things like the closest bus stop, etc are displayed.  For rural areas, the closest telemetered rainfall site, etc. Results to be displayed in similar manner to intersecting features.   
* **Printing** - Produce a printable version of the data on screen, potentiality supplemented with more detailed info and maps.  This is a stretch goal for the POC.

## Priority
For the POC, the priority for the development is:

![Development Priority](https://github.com/pogglethelesser/CMaps-Property-Viewer-Sandbox/blob/master/Concept_Content/Property_Viewer_Dev_Priority.JPG?raw=true) 

## Other Requirements
* The application should potentially be configurable be able to have parts of the functionality included depending on focus  
1. **Core Property Search** - Full app with all functionality
2. **Slim Property on Subject** - Include only some of the core property info and a configured selection of the intersecting feature types e.g. only show address and what rubbish pickup zone the property is in. 
3. **On Subject** - Do not include the core property info - only show the configured selection of the intersecting feature types
* URL driven parameters to allow it to be called (or embedded) from other apps e.g. calling app opens the app with a parameter that includes a street address that is passed directly to the search when the app opens and starts the search process automatically.   

## Objectives

### Business Objectives
![Business Objectives](https://github.com/pogglethelesser/CMaps-Property-Viewer-Sandbox/blob/master/Concept_Content/Property_Viewer_Objectives.JPG?raw=true)

### Technical Objectives
![Technical Objectives](https://github.com/pogglethelesser/CMaps-Property-Viewer-Sandbox/blob/master/Concept_Content/Property_Viewer_Technology.JPG?raw=true)