## Here are some Landscape export examples specific to Morocco. 

### Using the WPS request builder interface:
   
This service can be accessed from [wfas.firenet.gov/geoserver/web](https://wfas.firenet.gov/geoserver/web/)

1. Go to the [WPS Request Bulder](https://wfas.firenet.gov/geoserver/web/wicket/bookmarkable/org.geoserver.wps.web.WPSRequestBuilder) page.
2. Choose gs:LandscapeExport from the drop-down list:
[[images/Screenshot from 2020-05-05 09-56-50.png]]
3. Enter your desired parameters. Fields denoted with * are mandatory.
* POINT or POLYGON geometry--the algorithm checks for POINT geometry first, then for a POLYGON. If neither is provided, the process terminates. If both are supplied, the point is input geometry.

Example WKT inputs for the centroid for Morocco, and for a polygon of 5 miles in length. Either **point** or **polygon** needs to be supplied:
  ```
  POINT (-6.3000 32.2000)
  ```
  ```
  POLYGON((
  -6.34281 32.16377,
  -6.25719 32.16377,
  -6.25719 32.23623,
  -6.34281 32.23623,
  -6.34281 32.16377
))
   ```
* Coordinate reference system for the input geometry--default is  EPSG:4326.

* Landfire version--pick **Morocco**

* Resolution:  pixel resolution in meters, where minimum value is 30, and  maximum value is 300. Default value is 30.
* Dеsired extent (in miles)--minimum 5, maximum 60 miles. Default value is 5 miles.

To generate a 8-band Landscape raster, click "Execute process". "Generate XML from process inputs/outputs" creates an XML document, useful for command line requests.  

### HTTP Get

It is possible to extract weather data by using a HTTP Get request, either via a browser, or a command line utility such as curl or wget (useful for scripted requests). The input parameters are provided as key/value pairs as part of the URL, and separated by a semicolon (;). The symbols '+' or '%20' are used to encode spaces in parameter names and values. String values should be URL encoded, this applies most of all to the supplied geometry.

Below is an example of such a request using curl, where the extracted data is saved to **morocco.tif**. Either **point** or **polygon** parameter needs to be supplied, along with **sourceCRS**. Other parameters are optional:


```bash
curl "https://wfas.firenet.gov/geoserver/ows?service=WPS&version=1.0.0
             &request=execute
             &identifier=gs:LandscapeExport
             &DataInputs=point=POINT%28-6.3%2032.2%29;
             sourceCRS=EPSG:4326;
             Version=Morocco;
             Resolution=30;
             Extent=5
             &RawDataOutput=output" -o morocco.tif
```

### HTTP Post
Below is a sample XML-formatted document with sample inputs. This can be saved to a file and used in a POST request from the command line, which is very useful in automated scenarios. 

```xml
<?xml version="1.0" encoding="UTF-8"?><wps:Execute version="1.0.0" service="WPS" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.opengis.net/wps/1.0.0" xmlns:wfs="http://www.opengis.net/wfs" xmlns:wps="http://www.opengis.net/wps/1.0.0" xmlns:ows="http://www.opengis.net/ows/1.1" xmlns:gml="http://www.opengis.net/gml" xmlns:ogc="http://www.opengis.net/ogc" xmlns:wcs="http://www.opengis.net/wcs/1.1.1" xmlns:xlink="http://www.w3.org/1999/xlink" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0 http://schemas.opengis.net/wps/1.0.0/wpsAll.xsd">
  <ows:Identifier>gs:LandscapeExport</ows:Identifier>
  <wps:DataInputs>
    <wps:Input>
      <ows:Identifier>Longitude</ows:Identifier>
      <wps:Data>
        <wps:LiteralData>-6.3</wps:LiteralData>
      </wps:Data>
    </wps:Input>
    <wps:Input>
      <ows:Identifier>Latitude</ows:Identifier>
      <wps:Data>
        <wps:LiteralData>32.2</wps:LiteralData>
      </wps:Data>
    </wps:Input>
    <wps:Input>
      <ows:Identifier>Version</ows:Identifier>
      <wps:Data>
        <wps:LiteralData>Morocco</wps:LiteralData>
      </wps:Data>
    </wps:Input>
    <wps:Input>
      <ows:Identifier>Resolution</ows:Identifier>
      <wps:Data>
        <wps:LiteralData>30</wps:LiteralData>
      </wps:Data>
    </wps:Input>
    <wps:Input>
      <ows:Identifier>Extent</ows:Identifier>
      <wps:Data>
        <wps:LiteralData>5</wps:LiteralData>
      </wps:Data>
    </wps:Input>
  </wps:DataInputs>
  <wps:ResponseForm>
    <wps:RawDataOutput mimeType="image/tiff">
      <ows:Identifier>output</ows:Identifier>
    </wps:RawDataOutput>
  </wps:ResponseForm>
</wps:Execute>
```
With the XML content saved to a file (for example, morocco.xml), a command line POST request can be constructed to extract a 8-band Landscape file in Geotiff format. Here is an example with using curl:

```bash
curl -q -v -XPOST -H "Content-type: xml" -d @morocco.xml "http://aws.wfas.net/geoserver/wps?request=Execute&service=WPS&version=1.0.0" -o output.tiff
```
