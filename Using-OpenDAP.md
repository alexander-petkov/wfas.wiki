## Summary

This page will contain notes from a user perspective on using OpenDAP servers and clients to query and extract scientific data.

## What is OpenDAP?
The [OpenDAP Comprehensive User guide](https://opendap.github.io/documentation/UserGuideComprehensive.html) provides a good explanation:

```
2. What is OPeNDAP

OPeNDAP provides a way for researchers to access scientific data anywhere on the Internet, from a wide variety of new and existing programs.

It is used widely in earth-science research settings but it is not limited to that. Using a flexible data model and a well-defined transmission 
format, an OPeNDAP client can request data from a wide variety of OPeNDAP servers, allowing researchers to enjoy flexibility 
similar to the flexibility of the web.
```

## Web guides

1. [ OPeNDAP to GeoTIFF Workflow](https://wiki.earthdata.nasa.gov/display/SDT/OPeNDAP+to+GeoTIFF+Workflow)

2. [How to download a spatial and variable subset of Level 1B data using OPeNDAP](https://disc.gsfc.nasa.gov/information/howto?title=How%20to%20download%20a%20spatial%20and%20variable%20subset%20of%20Level%201B%20data%20using%20OPeNDAP)

3. Tutorial on [using the pydap client module](https://www.pydap.org/en/latest/client.html)

4. Using [DODS – the GDAL OPeNDAP Grid Client](https://gdal.org/drivers/raster/dods.html)

## Working examples:

1. Download using GDAL:
This example downloads the first time step for Surface Air Temperature (tlml), clips the data to CONUS using grid-based indexing, and assigns a projection. The reault is saved to Geotiff. Notice specifying x and y --the DODS driver needs to know which dimensions contain which spatial coordinates. The first index [0] is the first time step for tlml. 

The DODS driver is currently limited to 2D data, hence the selection of a single time step to reduce the dataset to 2D.  

```bash
gdal_translate -of GTiff -srcwin 175  450 185 120 -a_srs EPSG:4326 \
   "https://opendap.nccs.nasa.gov/dods/GEOS-5/fp/0.25_deg/fcast/inst1_2d_lfo_Nx/inst1_2d_lfo_Nx.20201021_00?tlml[0][y][x]" \
   tlml.tiff