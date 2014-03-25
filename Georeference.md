A georeference defines the relation between rows and columns in a raster map and XY-coordinates. The location of pixels in a raster map is thus defined by a georeference. A georeference uses a coordinate system which may contain projection information. Polygon, segment and point maps merely use a coordinate system. A georeference is a support object, usually for several raster maps. 

## Georeference types
There are four main types of georeferences:

<table style="width:300px">
<tr>
  <td>georeference corners</td>
  <td>a North-oriented georeference to be used during rasterization of vector data or as the North-oriented georeference to which you want to resample maps</td> 
</tr>
<tr>
  <td>georeference tiepoints</td>
  <td>a non-North-oriented georeference to add coordinates to a satellite image or to a scanned photograph, a scanned map, etc. without using a DTM</td> 
</tr>
<tr>
  <td>georeference direct linear</td>
  <td>to add coordinates to a scanned photograph while using a DTM</td> 
</tr>
<tr>
  <td>georeference orthophoto</td>
  <td>to add coordinates to a scanned aerial photograph while using a DTM and camera parameters</td> 
</tr>
</table> 