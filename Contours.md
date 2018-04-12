Tools for creating orienteering contours.
## Create principal and thickened contours
![Model Create principal and thickened contours](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/create-principal-thickened-contours.PNG)
_Picture: Model Create principal and thickened contours_
### Algorithm description
Automatic creation of contours. Creating contours from DEM (digital elevation model) and selected thickened contours in attribute "thick" (value 0 or 1).\
Used tools: Contour (GDAL), Field calculator\
### Input parameters
**Digital elevation model (raster)**\
Raster representing the height of the terrain.\
Format: raster\
**Formula for thickened contours (25 = interval of thickened contour is 25 meters)**\
if(("ELEV" % (thickened contour interval))=0,1,0)\
If the contour elevation is divided by the thickened contour interval and the rest is 0 (it is the thickened contour), if not, the value of the attribute is 0. The name of attribute with values 0 or 1 is thick.
If there is not principal contour interval of 5 meters, thickened contour interval after the modulo must be changed.
When the interval of thickened contours is a decimal number, it must be written with a dot. For example: 12.5 -> if(("ELEV" % 12.5)=0,1,0)).\
Format: String\
Default value: if(("ELEV" % 25)=0,1,0)\
**Contour interval**\
Difference in elevation between successive contour lines.\
Format: number (may be decimal) (0.5 - 20.0)\
Units: meters\
Default value: 5
### Outputs
**Contours**\
Contours with attribute "thick" (selected thickened contours).\
Format: vector, polyline
![Created contours (red)](https://github.com/JiriVales/orienteering-tools/blob/master/pictures/contour-create.png)
_Picture: Created contours (red)_

## Generalize orienteering contours
### Algorithm description
Automatic generalization of orienteering contours. Remove short contours (elimination) and simplify using Douglas-Peucker algorithm.\
Used tools: Field calculator, Extract by attribute, v.generalize, Delete column
### Input parameters
**Contours**\
Orienteering contours.\
Format: vector, polyline\
**Minimum contour length (meters)**\
Shorter contours than the specified value will be deleted.\
Format: number, integer\
Units: meters\
Default value: 37\
**Maximum distance (meters) between the original and the simplified curve (Douglas–Peucker algorithm)**\
Parameter for curve simplification using the Douglas-Peucker algorithm. The number specifies the maximum distance of the simplified curve from the original.\
Format: number, integer (1-50)\
Units: meters\
Default value: 4\
### Outputs
**Generalize_contours**\
Contours after generalization.\
Format: vector, polyline
