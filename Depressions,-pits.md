## Find depression area
![Model Find depression area](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/find-depression-area.PNG)
_Picture: Model Find depression area_
### Algorithm description
Find and vectorize depression from digital elevation model. \
Used tools: SAGA - Fill sinks, Raster calculator, Polygonize, Extract by attribute
### Input parameters
**Digital elevation model (raster)**\
Raster representing the height of the terrain.\
Format: raster
### Outputs
**Polygons_of_depression**
Area of depression. \
Format: vector, polygon
![Areas of depressions (red)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/area-depression.PNG)
_Picture: Areas of depressions (red)_

## Create pits and form lines of depressions
![Model Create pits and form lines of depressions](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/Create-pits-form-lines.PNG)
_Picture: Model Create pits and form lines of depressions_
### Algorithm description
Finding very small depressions such as pits, holes and bigger depressions which will be represented as Form lines (auxiliary contour lines). \
Used tools: Find depression area, Lines to polygon, Field calculator, Extract by location, Merge vector layers, Delete duplicate geometries, Extract by attribute, Polygon centroids, Polygons to lines, Delete column
### Input parameters
**Digital elevation model (raster)**\
Raster representing the height of the terrain.\
Format: raster\
**Contours of depressions**\
Principal or thickened contours of depressions. For elimination duplication.\
Format: vector, polyline
### Outputs
**Form_lines**\
Auxiliary contour lines of depression.\
Format: vector, polyline\
**Pits**\
Pits, small depressions, holes.\
Format: vector, point
![Pits (purple), Form lines of depressions (red)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/pits.png)
_Pictures: Pits (purple), Form lines of depressions (red)_

## Create pits
![Model Create pits](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-pits.PNG)
_Picture: Model Create pits_
### Algorithm description
Finding pits, holes, small depressions.\
Used tools: Find depression area, Lines to polygon, Field calculator, Extract by location, Merge vector layers, Delete duplicate geometries, Extract by attribute, Polygon centroids
### Input parameters
**Digital elevation model (raster)**\
Raster representing the height of the terrain.\
Format: raster\
**Contours of depressions**\
Principal or thickened contours of depressions. For elimination duplication.\
Format: vector, polyline
### Outputs
**Pits**\
Pits, small depressions, holes.\
Format: vector, point 

## Create form lines of depressions
![Model Create form lines of derpessions](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-form-lines-depression.PNG)
_Picture: Model Create form lines of derpessions_
### Algorithm description
Finding depressions which will be represented as Form lines (auxiliary contour lines). \
Used tools: Find depression area, Lines to polygon, Field calculator, Extract by location, Merge vector layers, Delete duplicate geometries, Extract by attribute, Polygons to lines, Delete column
### Input parameters
**Digital elevation model (raster)**\
Raster representing the height of the terrain.\
Format: raster\
**Contours of depressions**\
Principal or thickened contours of depressions. For elimination duplication.\
Format: vector, polyline
### Outputs
**Form_lines_depression**\
Auxiliary contour lines of depression.\
Format: vector, polyline 
