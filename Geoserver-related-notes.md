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