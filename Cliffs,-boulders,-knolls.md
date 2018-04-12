## Create cliffs
![Model Create cliffs](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-cliffs.PNG)
_Picture: Model Create cliffs_
### Algorithm description
Finding cliffs using slope. \
Used tools: Slope (GDAL), Raster calculator (GDAL), Polygonize (raster to vector), Extract by attribute, Field calculator, Fill holes, Polygons to lines, v.generalize, Lines to polygons
### Input parameters
**Digital elevation model (raster)**\
Raster representing the height of the terrain.\
**Formula for extract cliffs from Slope**\
Formula for extract cliffs from slope raster.\
1*(A>X), where X is number (degrees) of minimum slope of cliffs. For example: 1*(A>25), cliffs have got slope greater than 25 degrees. Decimal number must be with dot (f.e. 29.5). A = slope raster.\
Default value: 1*(A>25)\
**Minimum area of cliff (meters)**\
Number of the minimum area of individual cliffs.\
Format: number\
Units: meters\
Default value: 18\
**Maximum area of cliff (meters)**\
Number of the maximum area of individual cliffs.\
Format: number\
Units: meters\
Default value: 500\
**Maximum distance (meters) between the original and the simplified curve (Douglas–Peucker algorithm) **\
Parameter for curve simplification using the Douglas-Peucker algorithm. The number specifies the maximum distance of the simplified curve from the original.\
Format: number, integer (1-50)\
Units: meters\
Default value: 3\
**Distance (meters) between the created points (Hermite Spline Interpolation)**\
Curve smoothing parameter using Hermite Spline interpolation. Distance between the created points. \
Format: number, integer (1-50) \
Units: meters \
Default value: 3\
**Minimum angle between two consecutive segments in Hermite Spline Interpolation**\
Curve smoothing parameter using Hermite Spline interpolation. Minimum angle.\
Format: number, integer (1-10) \
Units: angle \
Default value: 3
### Outputs
**Cliffs**\
Cliffs, impassable cliffs, earth banks\
Format: vector, polygons
![Created cliffs (red)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/cliffs.png)
_Picture: Created cliffs (red)_

## Create large boulders
![Model Create large boulders](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-large-boulders.PNG)
_Picture: Model Create large boulders_
### Algorithm description
Finding large or gigantic boulders. \
Used tools: Slope (GDAL), Raster calculator (GDAL), Polygonize (raster to vector), Extract by attribute, Field calculator, Fill holes, Polygon centroids, Fixed distance buffer, Extract by location, Polygons to lines, Lines to polygons, Dissolve, Difference
### Input parameters
**Digital elevation model (raster)**\
Raster representing the height of the terrain.\
**Formula for extract boulders from Slope**
Formula for extract boulders from slope raster.\
1*(A>X), where X is number (degrees) of minimum slope of bouders. For example: 1*(A>20), boulders have got slope greater than 20 degrees. Decimal number must be with dot (f.e. 29.5). A = slope raster.\
Default value: 1*(A>20)\
**Minimum area of boulder (meters)**\
Number of the minimum area of individual boulders.\
Format: number\
Units: meters\
Default value: 5\
**Maximum area of boulder (meters)**
Number of the maximum area of individual large boulders.\
Format: number\
Units: meters\
Default value: 144\
**Half distance between the centers of two boulders (meters)**\
Half distance between the centers of two large or gigantic boulders.\
Format: number (2.0 - 50.0, can be decimal)\
Units: meters\
Default value: 6 \
**The maximum distance between the center and the edge of the boulder (meters)**\
The maximum distance between the center and the edge of the large or gigantic boulder.\
Format: number (1.0 - 50.0, can be decimal)\
Units: meters\
Default value: 6 
### Outputs
**Large_boulders**\
Large or Gigantic boulders\
Format: vector, points
![Identification of large boulder](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/slopetoboulder.png)
_Picture: Identification of large boulder (from slope to boulder)_
![Created large boulders](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/large-boulders.png)
_Picture: Created large boulders_


