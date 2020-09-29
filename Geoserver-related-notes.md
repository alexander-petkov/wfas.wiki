## Configuring a new coveragestore via REST:
```bash
curl -v -u user:pass -XPOST -H "Content-type: application/xml" -d @coveragestore.xml "http://someurl:8081/geoserver/rest/workspaces/weather/coveragestores/"
```
where coveragestore.xml content is:

```xml
<coverageStore>
  <name>ndfd_rhm_grb004-007</name>
  <type>GRIB</type>
  <enabled>true</enabled>
  <workspace>weather</workspace>
  <url>/mnt/cephfs/wfas/data/ndfd/VP.004-007/ds.rhm.bin</url>
</coverageStore>
```
## Animating Geoserver output:

Geosolutions guide on animating Geoserver data:

https://www.geosolutionsgroup.com/blog/animate-your-maps-with-geoserver-animator-tool/

Geoserver documentation:

https://docs.geoserver.org/latest/en/user/tutorials/animreflector.html

## WPS Requests:

There are 2 ways to submit a WPS Execute request: via POST and via HTTP Get.

### HTTP Get
1. Data Inputs and outputs are in the form of key/value pairs, while attributes are prefaced with **@**
```
Identifier=gs:Count&DataInputs=features=@xlink:href...
```
2. References are URL encoded. A reference to topp:states on the same server will take the following form after URL encoding 

A reference to topp:states before URL encoding:
```
http://geoserver/wfs?typename=topp:states
```
After URL encoding:
```
http%3A%2F%2Fgeoserver%2Fwfs%3Ftypename%3Dtopp%3Astates
```
3. Filtering

I have only experimented with cql filters so far. Geospatial filtering for functions such as INTERSECTS, CONTAINS, WITHIN, etc. require that Version 1.0.0 for the WFS service is to be used. Later versions return 0 features for some reason with geospatial cql filters. Property filtering works as expected. 
The cql filter can be added to the WFS GetFeature request:
```
http://geoserver/wfs?SERVICE=WFS&Version=1.0.0&Request=GetFeature
&typeName=topp:states
&cql_filter=INTERSECTS(the_geom,POLYGON(-114.049851 46.895869, -114.043593 46.895869, -114.043593 46.891552, -114.049851 46.891552, -114.049851 46.895869))
``` 
Edit: turns out that lon/lat or lat/lon coordinate format matters, depending on which WFS version is used.
Explanation [from the email list](http://osgeo-org.1560.x6.nabble.com/Spatial-CQL-FILTER-not-working-with-WFS-GetFeature-POST-but-attribute-CQL-FILTER-works-fine-td5324766.html#a5325267):

```
About your request, while I'm not 100% sure, I believe the issue is that WFS 1.1 is expecting coordinates in lat/lon order,

and you're giving them in lon/lat order.

Cheers
Andrea
```
Examples for spatial filtering with WFS Version 2.0.0 and cql filter with lat/lon coordinates:

https://www.linz.govt.nz/data/linz-data-service/guides-and-documentation/wfs-spatial-filtering

A working example before (for readability) and after URL encoding, referencing the local geoserver instance for a GetFeature request:

Before URL encoding:
```
http://localhost:8080/geoserver/wps?
   SERVICE=WPS
   &REQUEST=Execute
   &Identifier=gs:Count
   &DataInputs=features=
   @xlink:href=http://geoserver/wfs?
   Version=1.0.0
   &typeName=topp:states
   &cql_filter=INTERSECTS(the_geom,POLYGON(-114.049851 46.895869, -114.043593 46.895869, -114.043593 46.891552, -114.049851 46.891552, -114.049851 46.895869))
   &Rawdataoutput=result=@mimetype=text/csv
```

After URL encoding:
```
http://localhost:8080/geoserver/wps?SERVICE=WPS
   &REQUEST=Execute
   &Identifier=gs:Count
   &DataInputs=features=@xlink:href=http%3A%2F%2Fgeoserver%2Fwfs%3F
   Version%3D1.0.0
   %26typeName%3Dtopp%3Astates
   %26cql_filter%3DINTERSECTS(the_geom%2CPOLYGON((-114.049851%2046.895869%2C%20-114.043593%2046.895869%2C%20-114.043593%2046.891552%2C%20-114.049851%2046.891552%2C%20-114.049851%2046.895869)))
   &Rawdataoutput=result=@mimetype=text/csv