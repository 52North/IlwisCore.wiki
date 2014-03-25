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



## Domain


## Ellipsoid
In geodesy, a reference ellipsoid is a mathematically-defined surface that approximates the geoid, the truer figure of the Earth and this is exactly the role it has in Ilwis. There are many historical definitions for ellipsoids, each with its own fixed set of parameters. The bulk of the projections uses one of those historical ones for the calculations in the projection mathematics. It also possible to define your own ellipsoid.

## FeatureCoverage
A feature in Ilwis-Objects is anything that can have one or more geometries and has one distinct identity. In the Ilwis-Objects terminology an ice berg tracked over time (assuming it doesn’t split) can be represented as one feature. It may change shape and/or location in time but it is still the same ice berg.  The track of geometries is referred to as the ‘index ‘, similar to the same notion in the raster data model.
 
[[feature-model.png]]

A feature at a certain index is referred to as feature-element and is similar to a traditional elements of vector maps.
Apart from geometries, features also have extensible set of other properties (the attributes)  that depend on the nature of the feature and context in which it is used.
Organization
On a programmatic level sets of features are organized in a feature coverage. Feature coverages are collections of features that share one or more properties (e.g. within the same bounding box). 
Features are thus described by 
* One or more spatial locations.
* Per index entry a geometry  ( which maybe an empty geometry)
* Index dependent attributes
* Index independent attributes.

The consequence is that feature-coverages are described by
* A set of features (duh)
* A common spatial reference system else the spatial location would not make sense
* common index-domain or else the index values make no sense. Usually a value (related) domain like value,  time or scale but others are also possible.
* A common attribute table. 

Indexes are mapped onto a domain. A few notes here:

1. The traditional feature layer representation is of course still possible. It is just a feature set with only one index and one geometry type.
1. A feature set is not necessarily mono-type, not even when they are restricted to one index. Features happily coexist with different geometries. This doesn’t prevent  mono-type sets though.
1. As with rasters, movement through the feature set is controlled by an iterator. This iterator can (optionally) discriminate between the various geometry types(and other properties).

Every feature is tied to a record in an attribute table through its featureid. A featureid is a run-time unique id that is generated for every feature during the run time existence of this instance of Ilwis-Objects. No meaning or persistence is attached to the featureid. It is only a glue between feature-set and attribute table.
The index may have an attribute table were attributes are stored that are solely dependent on the featureid + index key combination.


## Georeference
A georeference defines the relation between rows and columns in a raster map and XY-coordinates. The location of pixels in a raster map is thus defined by a georeference. A georeference uses a coordinate system which may contain projection information. Polygon, segment and point maps merely use a coordinate system. A georeference is a support object, usually for several raster maps. 

### Georeference types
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

## OperationMetadata
This class describes the metadata of an operation. The metadata is a mandatory piece of information that the framework needs to find and execute operations. The metatdata contains

<table style="width:500px">
<tr>
  <td>Url</td>
  <td>OperationMetadata is an IlwisObject, so it needs an URL. A metadata object 'lives' in the container ilwis://operations. So for example the  resample operation has the URL :"ilwis://operations/resample"</td> 
</tr>
<tr>
  <td>Description</td>
  <td>A textual description that describes the operation</td> 
</tr>
<tr>
  <td>Syntax</td>
  <td>All ilwis operation can be expressed in terms of a textual expression. This actually the way how it is passed around in the system</td> 
</tr>
<tr>
  <td>Input parameter count</td>
  <td>A (potential variabel) number indicating how many input parameters there are. Ilwis can handle optional parameters</td> 
</tr>
<tr>
  <td>Output parameter count</td>
  <td>A (potential variabel) number indicating how many output parameters there are. Ilwis can handle optional parameters</td> 
</tr>
<tr>
  <td>0 .. n input parameters</td>
<td>
<table>
<tr><td>
name
</td>
<td>
Identifying name for this parameters
</td> 
</tr>
<tr><td>
type
</td>
<td>
Ilwistype of the parameter, can be combination of types
</td> 
</tr>
<tr><td>
description
</td>
<td>
optional description of a parameter
</td> 
</tr>
</table></td> 
</tr>
<tr>
  <td>0 .. n output parameters</td>
<td>
<table>
<tr><td>
name
</td>
<td>
Identifying name for this parameters
</td> 
</tr>
<tr><td>
type
</td>
<td>
Ilwistype of the parameter, can be combination of types
</td> 
</tr>
<tr><td>
description
</td>
<td>
optional description of a parameter
</td> 
</tr>
</table></td> 
</tr>
<tr>
<td>
keywords
</td>
<td>
A list of keywords to categorize the operation
</td>
</tr>
</table>
## Projection
## RasterCoverage
In Ilwis-Objects remote sensing imagery is accessed through raster-coverages. In this context a raster-coverage is a stack of 2D rasters (1..n) in which all layers of the stack have the same raster size and pixel size. The z component is referred to as the ‘layer-index’ or ‘index’.  A layer is always rectangular as are its pixels.
As a raster coverage relation between its pixels and the real world is covered by the georeference class. It translates pixel positions to real world coordinates and vice-versa.

## Table