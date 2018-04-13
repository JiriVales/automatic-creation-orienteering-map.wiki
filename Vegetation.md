## Create vegetation by height
![Create vegetation by height](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-vegetation-height.PNG)
_Picture: Model Create vegetation by height_
### Algorithm description
Creation of vegetation areas according to the height of the vegetation.\
Used tools: Raster calculator (SAGA), Extract by attribute, Polygonize (raster to vector), Field calculator, v.generalize.simplify, v.generalize.smooth, Fill holes
### Input parameters
**Normalised digital surface model (raster)**\
Raster representing the difference between digital surface model and digital terrain model.\
Format: raster\
**Formula for height differentiation**\
ifelse(awhere X = maximal height (meters) of open land; Y = maximal height (meters) of vegetation, walk, fight; Z = maximal height (meters) of vegetation, slow running\
Recommended values: 
X = 1; Y = 6; Z = 10\
Format: String \
Default value: ifelse(a<1, 1,ifelse(a<6, 2, ifelse(a<10, 3, 4)))\
**Minimum area of vegetation/open land polygons (meters)** \
Polygons of vegetation smaller than the specified value will be deleted.\
Format: number, integer \
Units: meters \
Default value: 225 \
**Minimum area of holes in vegetation: slow running polygons (meters)** \
Holes in vegetation polygons (slow running) smaller than the specified value will be deleted.\
Format: number, integer (10-5000) \
Units: meters \
Default value: 225\
**Minimum area of holes in open land polygons (meters)**\
Holes in vegetation polygons (open land) smaller than the specified value will be deleted.\
Format: number, integer (10-5000) \
Units: meters \
Default value: 110\
**Maximum distance (meters) between the original and the simplified polygon boundary** \
Parameter for curve (polygon boundary) simplification using the Douglas-Peucker algorithm. The number specifies the maximum distance of the simplified curve from the original. \
Format: number, can be decimal (0.5-50)\
Units: meters\
Default value: 3\
**Distance (meters) between the created points at the polygon boundary (Chaiken algorithm)**\
Parameter for smoothing polygon boundary using Chaiken algorithm. Distance between the created points at the polygon boundary.\
Format: number, can be decimal (0.5-50)\
Units: meters\
Default value: 2\
**Minimum area of holes in vegetation: walk, fight polygons (meters)**\
Holes in vegetation polygons (walk, fight) smaller than the specified value will be deleted.\
Format: number, integer (10-5000) \
Units: meters \
Default value: 110
### Outputs
**Vegetation_open_land** \
Area of Vegetation: open land.\
Format: vector, polygon\
**Vegetation_slow_running**\
Area of Vegetation: slow running.\
Format: vector, polygon\
**Vegetation_walk_fight**\
Area of Vegetation: walk or Vegetation: fight.\
Format: vector, polygon
![vegetation height](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/vegetation-height.png)\
_Picture: Created vegetation (left), orienteering map (right)_
![Vegetation slow running (left, green), walk, fight (right, dark green)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/vegetation-slow-fight-height.png)\
_Picture: Vegetation: slow running (left, green), Vegetation: walk, fight (right, dark green)_
![Created open lands (yellow)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/open-land-height.PNG)\
_Picture: Created open lands (yellow)_

## Create open land (height&RUIAN)
![Create open land](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-open-land(height-RUIAN).PNG)
_Picture: Model Create open land (height&RUIAN)_
### Algorithm description
Tool to find open land. Intersections between RUIAN parcel with land type (attribute) = 5 (garden) or 7 (permanent grassland) or 8 (permanent grassland) and open land by height.\
Used tools: Select by expression, Save selected features, Extract by location
### Input parameters
**RUIAN: parcels with attributes**\
Layer of parcels (RUIAN), attribute name of type of land must be druhpozemk (or you must change name of attribute in Expression for extract corresponding polygons from RUIAN by attribute).\
Format: vector, polygon\
**Vegetation height: open land**\
Open land by vegetation height.\
Format: vector, polygon\
**Expression for extract corresponding polygons from RUIAN by attribute**\
The expression for selecting polygons from RUIAN corresponding gardens or permanent grasslands (attribute land type = 5 (garden) or 7 (permanent grassland) or 8 (permanent grassland)).\
"name of attribute" IN ('5','7','8')\
Format: String\
Default value: "druhpozemk" IN ('5','7','8')
### Outputs
**Open_land**\
Open land.\
Format: vector, polygon
![Open land (orange)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/open-land.PNG)
_Picture: Open land = orange polygons (Rough open land = yellow polygons)_

## Create cultivated land (height&RUIAN)
![Model Create cultivated land](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-cultivated-land(height-RUIAN).PNG)\
_Picture: Model Create cultivated land (height&RUIAN)_
### Algorithm description
Tool to find cultivated land (intersections between RUIAN parcel with land type (attribute) = 2 (field) and open land by height.\
Used tools: Select by expression,Save selected features, Extract by location
### Input parameters
**RUIAN: parcels with attributes**\
Layer of parcels (RUIAN), attribute name of type of land must be druhpozemk (or you must change name of attribute in Expression for extract corresponding polygons from RUIAN by attribute).\
Format: vector, polygon\
**Vegetation height: open land**\
Open land by vegetation height.\
Format: vector, polygon\
**Expression for extract corresponding polygons from RUIAN by attribute**\
The expression for selecting polygons from RUIAN corresponding fields (attribute land type = 2 (field)).
"name of attribute" IN ('2')\
Format: String\
Default value: "druhpozemk" IN ('2')
### Outputs
**Cultivated_land**\
Cultivated land.\
Format: vector, polygon

