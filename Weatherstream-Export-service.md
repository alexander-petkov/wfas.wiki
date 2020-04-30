## Overview
This service is designed to export weather data in a WeatherStream (.wxs) format, for further use in Fire Behavior models, such as [Flammap/Farsite](https://www.firelab.org/project/flammap). 

The weather stream export is implemented as a [Web Processing Service (WPS)](https://en.wikipedia.org/wiki/Web_Processing_Service) module as part of [Geoserver](http://geoserver.org/)

## Weather data
Weather data is extracted from [RTMA](https://nomads.ncep.noaa.gov/txt_descriptions/RTMA_doc.shtml), [NDFD](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/national-digital-forecast-database-ndfd), and [GFS](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/global-forcast-system-gfs) gridded datasets covering the Continental US.  The RTMA dataset represents weather observations over the last 10 days, and  the NDFD ns GFS datasets are weather forecasts. 

### Spatial resolution
RTMA and NDFD provide data at 2500m pixel resolution, while GFS pixels represent 0.25 deg area