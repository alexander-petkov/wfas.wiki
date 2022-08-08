## Overview

The Wildfire Zonal Statistics WPS is intended for calculating raster statistics for user-specified zonal perimeters.

Currently, the calculated statistics are:

* Raster value at fire origin 
* Minimum, maximum, mean, and median values within the polygon.
* A histogram of raster values within the polygon.

There are 2 versions of generating these zonal statistics--one is a Python script, and the other is developed in Java, and deployed as a Geoserver WPS. 

### 1. Python script

The Python script can be accessed through [https://aws.wfas.net:4443/cgi-bin/zonal_stats.py](https://aws.wfas.net:4443/cgi-bin/zonal_stats.py)

It takes as input one parameter--_**zoneurl**_ . The script expects a link to a geojson resource with a polygon geometry type, and _**latitude**_ & _**longitude**_ parameters for the fire origin.

A complete request is as follows:

https://aws.wfas.net:4443/cgi-bin/zonal_stats.py?zoneurl=http://wfas.net/tmp/Incident_Perimeters_2022_Nat.geojson

The result is a geojson stream of the input data with Elevation, Landform, and Slope properties added:
![Screenshot from 2022-08-05 05-57-41](https://user-images.githubusercontent.com/39599557/183433176-197e56a3-1b01-4800-bdbd-77a514ab092a.png)
