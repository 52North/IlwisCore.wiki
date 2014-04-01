The MasterCatalog is a repository were all data-sources ilwis has ‘seen’ are registered. A data source is anything that can be translated into an IlwisObject.  Ilwis scans folders, queries remote sources through its catalog connectors to discover which data sources can be found at the location. The sources it can recognize are stored as ‘Resource’ in the MasterCatalog. Each connector has its own way of doing this ( a file is different from a WMS layer but they end up as Resource in the MasterCatalog). In a way, this object act as a 'file' system for the rest of the framework. It ensures that the very different data-sources and operations have a common ground to know of each other.

Apart from being a view on all 'seen' data this class has also a secondary function. Registering all instantions of resources in the mastercatalog. When a resource is instantiated to a true IlwisObject it registers itself in the master-catalog. This ensure that all objects can be retrieved through their id or resource (or url/type) and that there can never be a duplicate IlwisObject instantiation.

###Master Catalog as 'File System'
The first function of the MasterCatalog is stored as a database and thus can be queried as such. The data of the resources is stored in two tables : MasterCatalog and CatalogItemProperties.

<table>
<tr>
<td width="15%">Column Name</td><td width="15%">Type</td><td>Description</td>
</tr>
<tr>
<td>ItemId</td><td>ULong Long</td><td>A unique integer identifying the resource</td>
</tr>
<tr>
<td>Name</td><td>String</td><td>A non-unique string naming the source</td>
</tr>
<tr>
<td>Code</td><td>String</td><td>A unique code identifying the object. Usualy the code is defined by an external authority (e.g. epsg codes). Optional</td>
</tr>
<tr>
<td>Container</td><td>URL</td><td>A source is ‘contained’ in something. This maybe a folder, a service location or any other means which can indicate containement. The containement is used to identify relations between data-sources.</td>
</tr>
<tr>
<td>Resource</td><td>Url</td><td>Path to the data-source. Together with the type this is a unique way of addressing the data-source. This is a 'normalized' url</td>
</tr>
<tr>
<td >Type</td><td>ULong Long</td><td>A ilwis defined type identifier. This type is the main type of the data source. The role in which this type of data source is usually seen. See also ‘Extended type’</td>
</tr>
<tr>
<td>ExtendedType</td><td>ULong Long</td><td>The extendedtype is the additional roles this type of data source can play. For example, a geotiff file also contains all the necessary information for its spatial reference system. So, data-wise, it is a spatial reference system though of course its primary role as raster coverage</td>
</tr>
<tr>
<td>Dimensions</td><td>String</td><td>Dimensions mean different things for different  data sources but the they are (in ilwis terms) standardized per type. So one can use this to query.</td>
</tr>
</table> 

<table>
<tr>
<td width="15%">Column Name</td><td width="15%">Type</td><td>Description</td>
</tr>
<tr>
<td>ItemId</td><td>ULong Long</td><td>A unique integer identifying the resource</td>
</tr>
<tr>
<td>PropertyName</td><td>String</td><td>Name Identifying the property</td>
</tr>
<tr>
<td>PropertyValue</td><td>String</td><td>String representation of the value</td>
</tr>
</table>

This function of the master-catalog is quite complex as it has many convenience methods that convert url/names/resources/codes to id's and vice versa. After all this is the main task. ( see also [master-catalog](http://52north.github.io/IlwisCore/CPPAPI/class_ilwis_1_1_master_catalog.html) )



### MasterCatalog as Object Registry