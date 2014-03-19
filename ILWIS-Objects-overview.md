# Overview
Ilwis objects form the core of the framework. They describe the main spatial datastructures and their supporting properties. The picture below gives a quick overview of the available Ilwis-objects.
![Overview of the ilwis objects](https://raw.github.com/52North/IlwisCore/master/images/ilwisobjects.png)

Roughly speaking, functionality wise

<table style="width:300px">
<tr>
  <td>Domain</td>
  <td>Data type, or more correctly. The relation between internal values and their external representation</td> 
</tr>
<tr>
  <td>Ellipsoid</td>
  <td>Mathematical approximation of the earth surface</td> 
</tr>
<tr>
  <td>Projection</td>
  <td>Mathematics of coordinate transformations</td> 
</tr>
<tr>
  <td>Coordinate system</td>
  <td>Reference system for uniquely defining spatial positions</td> 
</tr>
<tr>
  <td>Coverage</td>
  <td>spatialt related data</td> 
</tr>
<tr>
  <td>RasterCoverage</td>
  <td>one or more regular, equispaced grids which are spatially identically referenced</td> 
</tr>
<tr>
  <td>FeatureCoverage</td>
  <td>a set of "things" with one or more spatial locations and a optional a set of attributes</td> 
</tr>
<tr>
  <td>Georeference</td>
  <td>Mathematics to transform world coordinate to grid coordinates (raster) and vice versa</td> 
</tr>
<tr>
  <td>Table</td>
  <td>Tabbular data</td> 
</tr>
<tr>
  <td>OperationMetadata</td>
  <td>Description of an operation: input and output,functionality and keywords</td> 
</tr>
<tr>
  <td>Catalog</td>
  <td>Description of ilwis-objects in a container (e.g. folder, service)</td> 
</tr>
</table>

Each IlwisObject has a location and a type uniquely identifying it. A location can be folder on disk, a URL in a service catalog (e.g. wfs), a link to ftp data, etcetera. Each combination can exist only once in one instance of the framework. This means that all 'copies' of an objects single instance are in reality the same object. This ensures automatic consistency of data across the system with the down side of needing some extra administration for this. This administration is controlled by the master-catalog ( see “Catalogs”).

### Catalog
A catalog is a representation of something that acts as a container for other Ilwis-objects. The most obvious example is a folder on disk, but also diverse things like hdf files ( raster file), WFS services or zip files may act as catalog. It is important to realize that a Catalog always gives access to the whole set of contained objects and not to a filtered subset. 
Objects in a Catalog can be accessed through the URL system that Ilwis uses to locate datasources. The url of the container is than appended with the name of the source to be accessed.

It is important to realize that a datasource can appear in multiple roles (types) in a catalog. For example, take a Geotiff file. The obvious type of this is a raster. Which is correct of course. But the geotiff also contains all information about its spatial-reference system. So a geotif can also be (used as) a CoordinateSystem. So a catalog will contain an reference to a raster, coordinatesystem (and domain, and georeference) for the same datasource. That is why the combination location/type is unique and not location only.
 
All ilwis-objects that Ilwis 'sees' are administered in the mastercatalog. Ilwis scans folders, queries remote sources through its catalog connectors to discover which data sources can be found at the location. The sources it can recognize are stored as ‘Resource’ in the MasterCatalog. Each connector has its own way of doing this ( a file is different from a WMS layer but they end up as Resource in the MasterCatalog).
The MasterCatalog is stored as a database and thus can be queried as such. 

## CoordinateSystem
A coordinate system gives meaning to coordinates. As such a coordinate is just a tuple of numbers, in combination with a coordinate system it describes a location on the globe. In Ilwis, a CoordinateSystem is responsible for transforming between spatial reference systems. There are various types of coordinate systems that differ mainly in how they transform coordinate system. There are of course the well-known geographic and projected systems ( in Ilwis 'ConventionalCoordinateSystems'), but also more exotic types like FormulaCoordinateSystems, TiepointCoordinateSystems and others are possible.

The bulk is the projected and geographic coordinate systems though. 

## Domain
The base system for all data-types in Ilwis is the domain. The domain links the internal representation of values to the external, human usable, form.  Much of the functionality of domains is handle by its ‘Range’. The range limits the set of valid values (not necessarily numerical values) for a particular domain. E.g -2 is not a valid value for a ndvi domain, while 0.4 is. “cake” is not a valid value for the Corine classification (domain), while “temperate mixed forest” is.

#### Parent domains and strictness
Domains can form a hierarchical system (optional). This means that a domain may have a parent domain. Though the exact effects of parent domains is particular to the domain type in general it ensures that parent properties are also valid for child domains (unless strict is set, see later). 

For example; suppose you have to access a coverage with thematic names of the EUNIS classification. This will create an item-domain , thematic range, a stand-alone domain because the software can’t know that this is a EUNIS classification, it sees a set of names. Comparing this to other coverages using the domains with sets of names that partially overlap is also a bit tricky. Do the names mean the same? Maybe. Metadata is often too limited to make this decision.

By setting the parent domain one ensures that the semantics of domains become the same.  It allows for sub-setting of domains without giving up the semantic link between possible disjoint sub-sets. 
And then there is the strict flag. Again the exact effects are somewhat different for each domain type but in general they limit the power of the parent domain. With the strict flag a value is valid for a domain if it is contained in the range of the domain but the range of the domain must be valid in the parent domain. If the flag is false a value is valid if it is valid within the range of the parent domain.
For example. Suppose we have a parent numeric domain with range -1000 … +1000 and resolution 1 and a child domain with 0..100 and resolution 1. With strict set -1 is not a valid value in the child. would while with the strict flag off it would be.  12.47 be invalid in both cases as it doesn’t fall within the range of the parent ( resolution 1). With strictness we retain the notion that domains are compatible but also ensure the integrity of our domain.  

Ilwis-Objects uses the following domain types
* Numerical
* Item 
* Color
* Text

### Numerical Domains
Numerical domains are the most common domain in Ilwis. Basically they simply represent floating point numbers and integer numbers. A numerical domain has a numerical range which sets the minimum and maximum for this domain and the resolution which determines how far elements of a numerical domain are separated. The highest resolution (64-bit, double precision) has a resolution of 0.   A typical integer domain for example has a minimum/maximum set at some integer values and the resolution at 1.
#### Time domain
As such, no time domain exists and yet it is still there. In Ilwis-Objects time as based on the astronomical Julian day ( zero point at noon on January 1, 4713 BC) though the unit in this system is one day, the resolution is 0. A time domain is thus simply a numerical domain with a time-interval as range. Internally it is all doubles. As the range of domain knows it is a time-interval all representations of the values in domain go either to raw numbers or ISO-8601 compatible time strings depending on goal of the programmer.

### Item Domains
An item domain is a domain that contains discrete items (duh).  The items determine the value type of the domain. Item domains with different value types are not compatible. We have the following value (and thus Item) types
* NamedIdentifier
* IndexedIdentifier
* Thematic
* Numeric
* Time

The differences between the first three are rather subtle. They are all just labels. First of all, identifiers have no attached meaning. They are labels, they identify something. As such, a  street sign has no attached meaning apart from the fact that it marks a location. From the name itself you don’t get extra information. The difference between named and indexed easier. Named are unique names (in the domain), indexed are prefixes plus a number. 

Thematic items are also labels but they have meaning. Their name implies the value they represent.  As such, these items may have metadata associated with them further defining the item. 
The difference is quite subtle but it has effects. For example, because a thematic item has meaning it makes sense to have a standard (UI) presentation  for it. This makes no sense for an identifier item as the name implies nothing.
Numeric items are ordered  items that have numeric sub-ranges. For example 0-100,100-200,300-400. Time Interval Items are ordered sets of time intervals. For example 20090301-20090311, 20090312-20090322,20090323-20090402. They are very similar to numerical items .

Item domains have a property called “theme”. In a way this is a poor man’s parent domain. In cases where it is not feasible or practical to define a whole parent domain (e.g. insufficient knowledge) one can make item domains compatible by giving them the same theme. At a string based representation  level of the items they become comparable but not on the programmatic level below that (see later). What is meant by this? All items in an item domain have a string representation(name). If item domains have the same theme you may assume that names in the domain are pointing to things of the same type/identity.  But always remember that this is a shallow equality. The domains don’t have knowledge of each other, their internal representation is different. Only parent domains enforce that also the internal representation is equal.

All child domains have by definition have the same theme.

### Color Domain
A color domain attaches a color to an internal value. The color can be pallete based or 3/4 component based color scheme ( e.g RGB or HSL). Some raster coverages dont have 'real' data values but only colors as value (e.g. PNG files). In these cases a color domain is used.

### Text domain
The text domain is meant for free text. The text is not realy tied to specific elements like for example the labels of an item domain. The text domain has no functional range definition so basically any text is allowed. So why create such a 'pointless' domain? Well. Take for example a table. A table has columns and each column has a data type (domain). The domain of the column limits what is allowed in the column. NumericDomains allows numbers (possibly only within a certain range), thematic domain only allow the labels as values. So what about a column that should contain a textual description? It has no fixed set of values apart from that it has to be text, any text. In cases like this the text domain is used.

## Ellipsoid
In geodesy, a reference ellipsoid is a mathematically-defined surface that approximates the geoid, the truer figure of the Earth and this is exactly the role it has in Ilwis. There are many historical definitions for ellipsoids, each with its own fixed set of parameters. The bulk of the projections uses one of those historical ones for the calculations in the projection mathematics. It also possible to define your own ellipsoid.

## FeatureCoverage
A feature in Ilwis-Objects is anything that can have one or more geometries and has one distinct identity. In the Ilwis-Objects terminology an ice berg tracked over time (assuming it doesn’t split) can be represented as one feature. It may change shape and/or location in time but it is still the same ice berg.  The track of geometries is referred to as the ‘index ‘, similar to the same notion in the raster data model.
 
![A feature (track)](https://raw.github.com/52North/IlwisCore/master/images/Feature.png)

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