# Overview
Ilwis objects form the core of the framework. They describe the main spatial datastructures and their supporting properties. The picture below gives a quick overview of the available Ilwis-objects.

[[ilwisobjects.png]]

Roughly speaking, functionality wise

<table style="width:300px">
<tr>
  <td>[[Domain]]</td>
  <td>Data type, or more correctly. The relation between internal values and their external representation</td> 
</tr>
<tr>
  <td>[[Ellipsoid]]</td>
  <td>Mathematical approximation of the earth surface</td> 
</tr>
<tr>
  <td>[[Projection]]</td>
  <td>Mathematics of coordinate transformations</td> 
</tr>
<tr>
  <td>[[CoordinateSystem]]</td>
  <td>Reference system for uniquely defining spatial positions</td> 
</tr>
<tr>
  <td>[[Coverage]]</td>
  <td>spatialt related data</td> 
</tr>
<tr>
  <td>[[RasterCoverage]]</td>
  <td>one or more regular, equispaced grids which are spatially identically referenced</td> 
</tr>
<tr>
  <td>[[FeatureCoverage]]</td>
  <td>a set of "things" with one or more spatial locations and a optional a set of attributes</td> 
</tr>
<tr>
  <td>[[Georeference]]</td>
  <td>Mathematics to transform world coordinate to grid coordinates (raster) and vice versa</td> 
</tr>
<tr>
  <td>[[Table]]</td>
  <td>Tabular data</td> 
</tr>
<tr>
  <td>[[OperationMetadata]]</td>
  <td>Description of an operation: input and output,functionality and keywords</td> 
</tr>
<tr>
  <td>[[Catalog]]</td>
  <td>Description of ilwis-objects in a container (e.g. folder, service)</td> 
</tr>
</table>

Each IlwisObject has a location and a type uniquely identifying it. A location can be folder on disk, a URL in a service catalog (e.g. wfs), a link to ftp data, etcetera. Each combination can exist only once in one instance of the framework. This means that all 'copies' of an objects single instance are in reality the same object. This ensures automatic consistency of data across the system with the down side of needing some extra administration for this. This administration is controlled by the master-catalog (see [[Catalogs]]).


## Projection
## RasterCoverage
In Ilwis-Objects remote sensing imagery is accessed through raster-coverages. In this context a raster-coverage is a stack of 2D rasters (1..n) in which all layers of the stack have the same raster size and pixel size. The z component is referred to as the ‘layer-index’ or ‘index’.  A layer is always rectangular as are its pixels.
As a raster coverage relation between its pixels and the real world is covered by the georeference class. It translates pixel positions to real world coordinates and vice-versa.

## Table