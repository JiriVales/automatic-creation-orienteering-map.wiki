## Create roads, paths (OSM)
![Model Create roads, paths (OSM)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-roads.PNG)
_Picture: Model Create roads, paths (OSM)_
### Algorithm description
Algorithm for converting paths or roads from OSM layer to layers according to ISOM.\
The default values correspond to the attributes and values of the road layer (.shp) from geofabrik.de\
Type of key highway is in attribute fclass.\
Values are primary, tertiary, secondary, trunk, motorway, service, unclassified, living_street, pedestrian, path, footway,..\
Grade of tracktype are values (in fclass): track_grade1, track_grade2, track_grade3, track_grade4, track_grade5.\
Used tools: Select by expression, Save selected features
### Input parameters
**Layer of roads, ways**\
Layer of roads, paths from OpenStreetMap.\
Format: vector, polyline\
**Expression for extract Footpath from OSM by attribute**\
"name of attribute" IN ('name of 
corresponding value for footpaths') \
Format: String\
Default value: "fclass" IN ('track_grade4','track_grade5')\
**Expression for extract Small footpath from OSM by attribute**\
"name of attribute" IN ('name of 
corresponding value for small footpaths') \
Format: String\
Default value: "fclass" IN ('path','footway')\
**Expression for extract Vehicle track from OSM by attribute**\
"name of attribute" IN ('name of 
corresponding value for vehicle tracks') \
Format: String\
Default value: "fclass" IN ('track_grade3')\
**Expression for extract Road from OSM by attribute**\
"name of attribute" IN ('name of 
corresponding value for roads') \
Format: String\
Default value: "fclass" IN ('track_grade1','track_grade2')\
**Expression for extract Wide road from OSM by attribute**\
"name of attribute" IN ('name of 
corresponding value for wide roads') \
Format: String\
Default value: "fclass" IN ('primary','secondary','tertiary','trunk', 'motorway', 'service', 'unclassified', 'living_street', 'pedestrian')
### Outputs
**Footpath**\
Footpath (ISOM: 505)\
Format: vector, polyline\
**Road**\
Road (ISOM: 503)\
Format: vector, polyline\
**Small_footpath**\
Small footpath (ISOM: 506)\
Format: vector, polyline\
**Vehicle_track**\
Vehicle track (ISOM: 504)\
Format: vector, polyline\
**Wide_road**\
Wide road (ISOM: 502)\
Format: vector, polyline
![Created roads](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/roads.PNG)
_Picture: Created roads: wide roads (red), roads (orange), vehicle tracks (purple)_
![Created ways](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/ways.png)
_Picture: Created paths: vehicle tracks (purple), footpaths (orange), small footpaths (red)_

## Buildings differentiation by size (ISOM)
![Buildings differentiation by size](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/Buildings-differentiation-by-size.PNG)
_Picture: Model Buildings differentiation by size (ISOM)_
### Algorithm description:
Tool for buildings resolution by size. Values are based on ISOM.\
Used tools: Field calculator, Extract by attribute, Polygon centroids
### Input parameters
**Layer of buildings**\
Format: vector, polygon
### Outputs
**Building_medium**\
Buildings bigger than 7.5 x 7.5 m and less than 75 x 75 m.\
Format: vector, polygon\
**Building_small**\
Buildings less than 7.5 x 7.5 m.\
Format: vector, point\
**Buildings_large**\
Buildings bigger than 75 x 75 m.\
Format: vector, polygon
