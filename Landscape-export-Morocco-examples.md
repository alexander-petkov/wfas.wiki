## Here are some Landscape export examples specific to Morocco. 

### Using the WPS request builder interface:
   
This service can be accessed from [wfas.firenet.gov/geoserver/web](https://wfas.firenet.gov/geoserver/web/)

1. Go to the [WPS Request Bulder](https://wfas.firenet.gov/geoserver/web/wicket/bookmarkable/org.geoserver.wps.web.WPSRequestBuilder) page.
2. Choose gs:LandscapeExport from the drop-down list:
[[images/Screenshot from 2020-05-05 09-56-50.png]]
3. Enter your desired parameters. Fields denoted with * are mandatory.
* POINT or POLYGON geometry--the algorithm checks for POINT geometry first, then for a POLYGON. If neither is provided, the process terminates. If both are supplied, the point is input geometry.