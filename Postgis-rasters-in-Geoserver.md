## Intro

This page contains my notes on how I stored rasters in Postgis, and configured them as Web Coverages in Geoserver. 

## Storing rasters in Postgis:

I used the **raster2pgsql** utility fro conversion into Postgis raster fromat. On  Ubuntu, it is a part of the postgis package:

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

Assuming that the target database has been created, and the Postgis extension enabled, we can store the output from **raster2pgsql** in the database: 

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

## Installing the imagemosaic-jdbs plugin

The plugin jar can be downloaded, and placed in Geoserver's WEB-INF/lib directory. A successfull installation will have this plugin listed as one of the available formats:

![](https://docs.geoserver.org/latest/en/user/_images/snapshot1.png)

## Configuring a Coveragestore using the imagemosaic-jdbs plugin. 

A coveragestore backed by this plugin relies on 3 configuration files:

1. connect.pgraster.xml.inc

```xml
<connect>
   <dstype value="DBCP"/>
   <username value="user"/>
   <password value="pass"/>
   <jdbcUrl value="jdbc:postgresql://somehost:port/dbname"/>
   <driverClassName value="org.postgresql.Driver"/>
   <maxActive value="10"/>
   <maxIdle value="0"/>
</connect>
```

2. mapping.pgraster.xml.inc

```xml
<spatialExtension name="pgraster"/>
 <mapping>
      <masterTable name="MOSAIC" >
              <coverageNameAttribute name="name"/>
              <maxXAttribute name="maxX"/>
              <maxYAttribute name="maxY"/>
              <minXAttribute name="minX"/>
              <minYAttribute name="minY"/>
              <resXAttribute name="resX"/>
              <resYAttribute name="resY"/>
              <tileTableNameAtribute  name="TileTable" />
      </masterTable>
      <tileTable>
              <blobAttributeName name="rast" />
      </tileTable>
</mapping>
```
The MOSAIC master table listed above needs to be created:

```sql
create table MOSAIC (NAME varchar(254) not null,
         TileTable varchar(254)not null,
         minX FLOAT8,minY FLOAT8, maxX FLOAT8, maxY FLOAT8,resX FLOAT8, resY FLOAT8,
         primary key (NAME,TileTable));
```
And then, populated with rows, containing the names for the main raster table and overview tables:

```sql
insert into MOSAIC(NAME,TileTable) values ('rtma_jdbc','rtma');
insert into MOSAIC(NAME,TileTable) values ('rtma_jdbc','o_2_rtma');
insert into MOSAIC(NAME,TileTable) values ('rtma_jdbc','o_4_rtma');
insert into MOSAIC(NAME,TileTable) values ('rtma_jdbc','o_8_rtma');
insert into MOSAIC(NAME,TileTable) values ('rtma_jdbc','o_16_rtma');
...
```
rtma_jdbc is the name of the coverage, and the other values are raster table names for our coverage.

3. coveragename.pgraster.xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!DOCTYPE ImageMosaicJDBCConfig [
      <!ENTITY mapping PUBLIC "mapping"  "mapping.pgraster.xml.inc">
      <!ENTITY connect PUBLIC "connect"  "connect.pgraster.xml.inc">
]>

<config version="1.0">
      <coverageName name="rtma_jdbc"/>
      <coordsys name="EPSG:45558"/>
      <!-- interpolation 1 = nearest neighbor, 2 = bipolar, 3 = bicubic -->
      <scaleop  interpolation="1"/>
 <axisOrder ignore="false"/>
      &mapping;
      &connect;
</config>
```
In this file I only changed the coverageName and coordsys values that match my coverage. The SRS definition needs to exist in the Postgis database with the same srid, otherwise Geoserver will throw an error during configuration.

Then, configure the coveragestore in Geoserver giving it the path to the coveragestore XML file:

![](https://raw.githubusercontent.com/alexander-petkov/wfas/master/random%20files/Screenshot%20from%202019-11-26%2011-48-04.png)

**Helpful materials during this phase:**

1. Geoserver's documentation: [Storing a coverage in a JDBC database](https://docs.geoserver.org/latest/en/user/tutorials/imagemosaic-jdbc/imagemosaic-jdbc_tutorial.html)

2. [Postgis raster workshop material on Github](https://github.com/lcalisto/workshop-postgis-raster/blob/master/doc/geoserver.md) 

3. Geotools documentation: [Postgis Raster Plug in](https://docs.geotools.org/latest/userguide/library/coverage/pgraster.html)

4. Geotools documentation: [Image Mosaic JDBC](https://docs.geotools.org/latest/userguide/library/coverage/jdbc/index.html#im-jdbc)

## Configuring a coverage layer from a Postgis-backed Coveragestore.

I did run into a few issues during this phase, and I will document them here. 

1. `During layer (coverage) configuration, I encountered the following error:

`ERROR:  rt_raster_to_gdal: Could not load the output GDAL driver`

This is from the postgres log, but it showed in the stacktrace from the JVM. Once I found it in the postgresql log, I knew it had to be a postgres/postgis issue. Turns out all raster drivers are disabled by default. 

Enable with:

```sql
ALTER DATABASE mygisdb SET postgis.gdal_enabled_drivers TO 'GTiff PNG JPEG';
```
This will enable these drivers every time a connection to the database is open. Otherwise, just with **SET** the error will reappear again later. 

2. I didn't have the coveragename attribute set correctly in the mapping.pgraster.xml.inc file. Instead of the column name in the MOSAIC table, I gave it the name of the coverage. 

3. I didn't have the projection definition in the spatial_ref_sys table. Crafting an INSERT statement and storing the projection definition in the spatial_ref_sys table solved that:

```sql
insert into spatial_ref_sys(srid, auth_name, auth_srid, proj4text, srtext) 
values(45558, 'sr-org',45558,'+proj=lcc +lat_1=25 +lat_2=25 +lat_0=25 +lon_0=-95 +x_0=0 +y_0=0 
+a=6371200 +b=6371200 +units=m +no_defs',
'PROJCS["Lambert_Conformal_Conic",GEOGCS["GCS_unnamed ellipse",DATUM["D_unknown",SPHEROID["Unknown",6371200,0]],PRIMEM["Greenwich",0],
UNIT["Degree",0.017453292519943295]],PROJECTION["Lambert_Conformal_Conic"],PARAMETER["standard_parallel_1",25],
PARAMETER["standard_parallel_2",25],PARAMETER["latitude_of_origin",25],PARAMETER["central_meridian",-95],PARAMETER["false_easting",0],PARAMETER["false_northing",0],UNIT["Meter",1]]');
```
Helpful links during troubleshooting:

1. Postgis documentation: [Enabling PostGIS raster drivers and out-of-db raster support](http://postgis.net/2015/05/02/tip_enable_raster_drivers/)

2. Newer link from the Postgis docs: [postgis.gdal_enabled_drivers](http://postgis.net/docs/manual-dev/postgis_gdal_enabled_drivers.html) 