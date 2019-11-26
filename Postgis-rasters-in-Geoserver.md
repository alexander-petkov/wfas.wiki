## Intro

This page contains my notes on how I stored rasters in Postgis, and configured them as Web Coverages in Geoserver. 

## Storing rasters in Postgis:

I used the **raster2pgsql** utility. On  Ubuntu, it is a part of the postgis package:

`raster2pgsql -I -F -C -t 128x128 -d -l 2,4,8,16,32,64,128 raster1.tif raster2.tif raster3.tif ... public.tablename >test.sql` 

### Explanation of used options:

-I create a GIST spatial index on the raster column.

-F  Add a column with the filename of the raster.

-C  Set the standard set of constraints on the raster column after the rasters are loaded.

-t Desired tile size in the NxN format. It can also be set to '-t auto' and let the utility figure out the tile size automatically.

-l <overview factor> Create overview of the raster. For more than one factor, separate with comma(,). Overview table name follows the pattern o_\<overview factor\>_\<table\>. Created overview is stored in the database and is not affected by -R.
 
**public.tablename** is the schema.tablename where the raster will be stored.

**test.sql** where the output is piped.

### Loading the raster:

`psql -Uusername dbname -h hostname -f test.sql`

### Multiband raster in Postgis (this is what I used):

It is possible to load a set of rasters as a multiband raster in Postgis. The trick is to create a VRT file, where each raster is a separate band. Of course, all expected conditions, such as uniform resolution, and same spatial projection apply.  

1. Create a VRT file first:

`gdalbuildvrt -separate -overwrite test.vrt raster1.tif raster2.tif raster3.tif ...`

The _-separate_ option configures each raster as a separate band.

2. Convert the VRT raster to Postgis raster format:

`raster2pgsql -I -F -t 128x128 -d -l 2,4,8,16,32,64 test.vrt public.tablename >test.sql`

3. Load the data:

`psql -Uusername dbname -h hostname -f test.sql`

### Sources:

1. [Raster analysis in a web application, using PostGIS Raster](http://gregorthemapguy.blogspot.com/2013/09/)

2. [Importing multiple rasters](https://subscription.packtpub.com/book/big_data_and_business_intelligence/9781849518666/1/ch01lvl1sec17/importing-multiple-rasters-at-a-time) 

## Configuring a Coveragestore using the imagemosaic-jdbs plugin. 

## Configuring a coverage layer from a Postgis-backed Coveragestore.
