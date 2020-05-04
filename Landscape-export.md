## Overview

The Landscape Export allows users to create an 8-band raster image, suitable for use with Fire Behaviour simulators such as Flammap/Farsite. 

This service is implemented as a [Web Processing Service (WPS)](https://en.wikipedia.org/wiki/Web_Processing_Service) module as part of [Geoserver](http://geoserver.org/)

## Data availability
The module uses [Landfire data](https://www.landfire.gov) at 30 meters resolution that covers CONUS, Alaska, and Hawaii, for [versions] up to 1.4.0.

Data can be requested for a pair of geographical longitude/latitude coordinates, for an area of size between 5 and 60 US miles.

Users can request the original 30m resolution, or create a coarser Landscape file up to 1/10th of the original data.

## Raster bands
The raster bands, as required by Flammap/Farsite are as follows:
| Band | Data | Landfire name |
| ---- | ---- |---------------|
| 1 | Elevation | DEM |
| 2 | Slope  | SLP |    
| 3 | Aspect | ASP |
| 4 | Fuel model | FBFM40 |
| 5 | Forest Canopy Cover | CC |
| 6 | Forest Canopy Height| CH |
| 7 | Forest Canopy Base Height| CBH |
| 8 | Forest Canopy Bulk Density| CBD |

## Usage

### Web interface

### Command line
