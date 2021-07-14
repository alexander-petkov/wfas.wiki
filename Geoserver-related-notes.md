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
```

### HTTP Post

The WPS Execute request is specified in the form of an XML document. Here is a working example for the same request as above, but in XML for via POST:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<wps:Execute version="1.0.0" service="WPS" 
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
   xmlns="http://www.opengis.net/wps/1.0.0" 
   xmlns:wfs="http://www.opengis.net/wfs" 
   xmlns:wps="http://www.opengis.net/wps/1.0.0"
   xmlns:ows="http://www.opengis.net/ows/1.0" 
   xmlns:gml="http://www.opengis.net/gml" 
   xmlns:ogc="http://www.opengis.net/ogc" 
   xmlns:wcs="http://www.opengis.net/wcs/1.1.1" 
   xmlns:xlink="http://www.w3.org/1999/xlink" 
   xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsAll.xsd">
<ows:Identifier>gs:Count</ows:Identifier>
<wps:DataInputs>
  <wps:Input>
    <ows:Identifier>features</ows:Identifier>
    <wps:Reference mimeType="text/xml" xlink:href="http://geoserver/wfs" method="POST">
      <wps:Body>
        <wfs:GetFeature service="WFS" version="1.0.0" xmlns:topp="http://www.openplans.org/topp">
          <wfs:Query typeName="topp:states">
            <ogc:Filter>
              <ogc:Intersects>
                <ogc:PropertyName>topp:the_geom</ogc:PropertyName>
                <Literal>
                  <gml:Polygon srsName="http://www.opengis.net/gml/srs/epsg.xml#4326">
                    <gml:exterior>
                      <gml:LinearRing>
                        <gml:posList>-114.049851 46.895869 -114.043593 46.895869 -114.043593 46.891552 -114.049851 46.891552 -114.049851 46.895869</gml:posList>
                      </gml:LinearRing>
                    </gml:exterior>
                  </gml:Polygon>
                </Literal>
              </ogc:Intersects>
            </ogc:Filter>
          </wfs:Query>
        </wfs:GetFeature>
      </wps:Body>
    </wps:Reference>
  </wps:Input>
</wps:DataInputs>
<wps:ResponseForm>
  <wps:RawDataOutput>
    <ows:Identifier>result</ows:Identifier>
  </wps:RawDataOutput>
</wps:ResponseForm>
</wps:Execute>
```
**Explanation:** An Execute WPS request (gs:Count) is made to an internal GetFeature request via a reference. The source "http://geoserver/wfs" is a synonym for the local geoserver WFS. 

The request also includes a spatial filter--specifying the Polygon geometry for the filter had to be via the <<gml:exterior>>, instead of the <<gml:outerBoundaryIs>> tag on irder for the filter to work. Also the srsName reference was needed. The tag <<gml:coordinates>> can be used  instead of <<gml:posList>>, but it is apparently deemed deprecated. 

A good article explaining the multitude of possibilities of defining a GML Polygon by Even Rouault, a GDAL developer :
http://erouault.blogspot.com/2014/04/gml-madness.html

**Chaining requests**

Here is an example with chaining WPS requests, where the <gs:Count> WPS request uses the output of <gs:Clip> as a Subprocess:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<wps:Execute version="1.0.0" service="WPS" 
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
   xmlns="http://www.opengis.net/wps/1.0.0" 
   xmlns:wfs="http://www.opengis.net/wfs" 
   xmlns:wps="http://www.opengis.net/wps/1.0.0" 
   xmlns:ows="http://www.opengis.net/ows/1.1" 
   xmlns:gml="http://www.opengis.net/gml" 
   xmlns:ogc="http://www.opengis.net/ogc" 
   xmlns:wcs="http://www.opengis.net/wcs/1.1.1" 
   xmlns:xlink="http://www.w3.org/1999/xlink" 
   xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsAll.xsd">
  <ows:Identifier>gs:Count</ows:Identifier>
  <wps:DataInputs>
    <wps:Input>
      <ows:Identifier>features</ows:Identifier>
      <wps:Reference mimeType="application/json" xlink:href="http://geoserver/wps" method="POST">
        <wps:Body>
          <wps:Execute version="1.0.0" service="WPS">
  <ows:Identifier>gs:Clip</ows:Identifier>
  <wps:DataInputs>
    <wps:Input>
      <ows:Identifier>features</ows:Identifier>
      <wps:Reference mimeType="text/xml" xlink:href="http://geoserver/wfs" method="POST">
        <wps:Body>
          <wfs:GetFeature service="WFS" version="1.0.0" outputFormat="GML2" xmlns:topp="http://www.openplans.org/topp">
            <wfs:Query typeName="topp:states"/>
          </wfs:GetFeature>
        </wps:Body>
      </wps:Reference>
    </wps:Input>
    <wps:Input>
      <ows:Identifier>clip</ows:Identifier>
      <wps:Data>
        <wps:ComplexData mimeType="application/wkt"><![CDATA[POLYGON((-114.049851 46.895869, -114.043593 46.895869, -114.043593 46.891552, -114.049851 46.891552, -114.049851 46.895869))]]></wps:ComplexData>
      </wps:Data>
    </wps:Input>
  </wps:DataInputs>
  <wps:ResponseForm>
    <wps:RawDataOutput mimeType="application/json">
      <ows:Identifier>result</ows:Identifier>
    </wps:RawDataOutput>
  </wps:ResponseForm>
          </wps:Execute>
        </wps:Body>
      </wps:Reference>
    </wps:Input>
  </wps:DataInputs>
  <wps:ResponseForm>
    <wps:RawDataOutput>
      <ows:Identifier>result</ows:Identifier>
    </wps:RawDataOutput>
  </wps:ResponseForm>
</wps:Execute>
```
## WCS Requests

### GetCoverage

1. Output format
 To request a coverage in NetCDF format:

`format=application/x-netcdf`

2. Subsetting
Subsetting on dimensions is achieved by using a _**subset=**_ key/value pair arguments. 

Subsetting time (single step):

`subset=time("2021-03-22T09:00:00Z")`

Subsetting time (24-hour range):

`subset=time("2021-03-22T00:00:00Z","2021-03-22T23:59:59Z")` 

Similarly, other dimensions can be subsetted (example: a spatial subset for California):

`subset=Lat(30,42)&subset=Long(-125,-115)`

**NOTE:** Spatial coordinates need to be specified in native for the coverage CRS coordinates. Also, axes need to be specified as their names as listed in DescribeCoverage. 
 
3. Reprojecting output

`outputCRS=http://www.opengis.net/def/crs/EPSG/0/4326`

Source: [Geosolutions: Retrieving coverage data](https://geoserver.geo-solutions.it/educational/en/wcs/get.html)

## Filtering
### CQL Filter via rest:
```curl  -v -u admin:geoserver -XGET "http://localhost:8081/geoserver/rest/workspaces/gfs_sa/coveragestores/TMP/coverages/Temperature/index/granules.xml?filter=(time%20LT%20'2021-07-14T04:00:00Z')"```

Notes on filtering Imagemosaic coverages:

https://docs.geoserver.geo-solutions.it/edu/en/multidim/rest/index.html