About
=====
The core/backend of the new ILWIS Objects is a general purpose GIS library written in C++. Its modular architecture (supported by Qt) allows programmers to write native plugins (C++) to extend the libraries interoperability or processing functionality. Next to native plugins, ILWIS Objects also supports the well documented ILWIS-script, which allows ILWIS users to write processing scripts, instead of hardcoded plugin functionality. Finally the user can import the whole ILWIS functionality into Python, which allows him to write high level scripts for multi source geo processing in a standard scripting environment, possibly running on different platforms. This tutorial provides a brief introduction into the API ILWIS provides as a plugin in Python.

Table of contents
=================
[Download & Installation](#download--installation)   
[Hello World](#hello-world)   
[IlwisObject](#ilwisobject)   

Getting Started
===============
Download & Installation
-----------------------
1. **Python 3.3.3 (win32)**
    1. Download http://www.python.org/ftp/python/3.3.3/python-3.3.3.msi and start the installer wizzard.   
    1. You might want to enable the option to add the Python installation directory to the PATH environment during installation.  
    1. IDLE (Python GUI) might also be useful if you have no other Python IDE installed.

1.  **ILWIS Objects Python extension**
    1. Download the ILWISObjects-alpha1-forPython3.3.3-32bit.exe from https://github.com/52North/IlwisCore/releases/tag/v1.0-alpha1
    2. Follow the ILWIS Objects install wizard, you will be asked to select Python 3.3.3 installation directory, to configure the extension.

1. **ILWISObjects-HelloWorld.zip**   
Download from https://github.com/52North/IlwisCore/releases/tag/v1.0-alpha3

Hello World
===========
The ILWISObjects-HelloWorld.zip archive contains the Python script (helloworld.py), which we go through here, plus the ILWIS3 feature dataset of the world countries. Please unzip everything before going on.

Explaining the feature data set
-------------------------------
The ILWIS3 data format includes multiple files containing either meta or binary data, just like the famous Shapefile format. The multi-polygon geometries representing the world's countries are stored in countries.mpa (meta data) and  in countries.mpz\# (binary data), whereas the feature attributes like name and population (pop\_est) are stored in (attribute-)table files called countries.tbt (meta data) and countries.tb\# (binary). In ILWIS each dataset is called by the meta data file name.

A first ILWIS-Objects-Hello-World-Python-script (helloworld.py):
----------------------------------------------------------------
```python
import ilwisobjects as ilwis
ilwis.Engine.setWorkingCatalog("file:///D:/<working>/<directory>/")
world = ilwis.FeatureCoverage("countries.mpa")
population_ranking = {}
for country in world:
  population_ranking[str(country["iso_a2"])]=int(country["pop_est"])
print(sorted(population_ranking.items(), key=lambda x: x[1]))
```

To run this script, please open it in IDLE (Python GUI), insert the path to the unzipped data folder into line 2 and hit F5 or \<Run\>\<Run module\>.

This script should print the sorted list of tuples representing each country in a rank ordered by its population like:

```python
[('CN', 1338612970), ('IN', 1166079220), ('US', 313973000), ...
```

Explaining the Code
-------------------
In line 1 we import the ILWIS library (called ilwisobjects) and assign the alias ilwis to it.

In line 2 we set the current working catalog to a directory in a local file system, indicated by a URL containing of the protocol prefix `file://` followed by a directory path `/D:/<working>/<directory>/` to the place, where the `countries.*` files are.
In URLs absolute paths always start with `/`, pointing to the file system root. As soon as the working catalog was set, ilwis starts scanning it for relevant items (in this case files) - ilwis internally relies on so called connectors (resource plugins) to detect catalog items as usable (geo-/meta-) data  - and will recognise their names later on. Since the standard installation of ILWIS comes with an ILWIS3- and a GDAL-connector, it will detect common vector and raster formats like `*.shp`, `*.kml` and `*.tif` as well as their ILWIS3 equivalents `*.mpa`, `*.mps`, `*.mpp` and `*.mpr`.

Now we can start analysing the vector map countries.mpa as in line 3 we create a FeatureCoverage from this file, which now manages all the geo-information about the features (countries).

In line 5 our simple analysis uses the standard Python iterator interface (`__iter__()`) of FeatureCoverage to loop over each country in the world and stores (in line 6) the population attribute (`country["pop_est"]`)  as a native Python int object into the dictionary population\_ranking using the str typed ISO abbreviation attribute (`country["iso_a2"])`) as key.

Line 7 is a very pythonic way of sorting the dictionary `population_ranking` by converting it to a sorted list of tuples (`.items()`) using the second part of each tuple as the sort key (`key=lambda x: x[1]`) to finally print it to output.


IlwisObject
===========

Most IlwisObjects allow to load data from files or other external sources but by default, ILWIS will also create a set of internal objects to be used on the fly. Also you can create a new IlwisObject like a FeatureCoverage just by calling its constructor and giving a new name:

```python
fc = ilwis.FeatureCoverage("newFC")
```
You can later ask each IlwisObject of it’s name or change it even:
```pyhton
"newFC" == fc.name()
fc.name("newName")
"newName" == fc.name()
```

This new FeatureCoverage will stay an internal object until the input connector is set to an external resource by calling .setConnection (line 6) specifying the type of data ("vectormap"), the connector to use ("ilwis3") and the connector mode (cmINPUT):

```python
fc.isInternal()
fc.setConnection("file:///D:/<dir>/countries.mpa", "vectormap", "ilwis3", IlwisObject.cmINPUT)
not fc.isInternal()
```

If you intend to store an IlwisObject to an external resource you can setup the output connector in a similar way to prepare the .store() call:
```python
fc.setConnection("file:///D:/<dir>/countries.shp", "ESRI Shapefile", "gdal", IlwisObject.cmOUTPUT)
fc.store()
```

Depending on the connectors implementation the given URL can either point to a directory, a file or whatever writable resource. Line 8&9 will cause the GDALConnector to store the typical set of ESRI Shapefile format files (countries.shp, `*.dbf`, `*.prj` and `*.shx`) into `D:/<dir>/`.

Coverage
========
AttributTable
-------------
Already loaded FeatureCoverages and RasterCoverages allow to access its AttributeTables as separate IlwisObjects like this:
```python
table = world.attributeTable()
```

But you can as well create a stand-alone Table from a file like this:
```python
table = Table("rainfall.tbt")
```

Using the Table class attributes can be manipulated on a cell-by-cell-basis:

```python
value = table.cell("iso_a2", 4)
table.setCell("iso_a2", 4, value.upper())
```

Here we transform the value of record number 4 in column "iso\_a2" to an upper case string.

Furthermore its possible to request the structure of the Table similar to this:
```python
recCount = table.recordCount()
colCount = table.columnCount()
columns = table.columns()  # ('column1','column2',...
```

Where .recordCount() returns the number of records (rows) and .columnCount() the number of columns in the Table. In line 10 .columns() will return a tuple of column names (str). Instead of column names you can always also use its column index (unsigned integer).

[](#)[](#)
```python
<tbody>
<tr>
<td align="left">!</td>
<td align="left">Meta data that is not stored in the data header (depends on format), might not be correct if the actual binary data was not yet (fully) loaded, so methods like recordCount(),  featureCount() or envelope() may contain wrong data, before you forced ILWIS to load the binary data, by accessing the first record, feature or pixel.</td>
</tr>
</tbody>
```
[](#)[](#)

```python
column = table.column("iso_a2")
column = table.column(42)
columnIndex = table.columnIndex("iso_a2")
```

So both of the statements (line 11&12) return the same data of the whole column as a Python Tuple. If you don’t know the index, you can call .columnIndex("iso\_a2")to retrieve the desired index. Similarly you can access the data of a record by index like this:

```python
record = table.record(4)
```

This way you will get a Tuple of the whole data of a record.

[](#)[](#)

<table>
<tbody>
<tr class="odd">
<td align="left">!</td>
<td align="left">The record will contain the extra column "feature_id" when part of a FeatureCoverage!</td>
</tr>
</tbody>
</table>

Adding a new column to the Table looks like this:

[](#)[](#)

```python
table.addColumn("newCol", "value")
```

where the first argument defines the name and the second the DataType/Domain of the new column. The codes of the following internal standard Domains can already <sup>[[a]](#cmnt1)</sup><sup>[[b]](#cmnt2)</sup>be used for column definitions:

[](#)[](#)

|CODE|DESCRIPTION|

<tr class="even">
<td align="left">text</td>
<td align="left">strings</td>
</tr>
<tr class="odd">
<td align="left">value</td>
<td align="left">numeric values with variable step size fitting into a double (floating point)</td>
</tr>
<tr class="even">
<td align="left">count</td>
<td align="left">positive integer values from zero to 999999999</td>
</tr>
<tr class="odd">
<td align="left">integer</td>
<td align="left">integer values</td>
</tr>
<tr class="even">
<td align="left">boolean</td>
<td align="left">True or False</td>
</tr>
<tr class="odd">
<td align="left">percentage</td>
<td align="left">0.00% to 100.00% (step size 0.01)</td>
</tr>
<tr class="even">
<td align="left">distance</td>
<td align="left">0.00 to 1000000000.00 (step size 0.01)</td>
</tr>
<tr class="odd">
<td align="left">NDVI</td>
<td align="left">-1.00 to 1.00 (step size 0.01)</td>
</tr>
</tbody>


CoordinateSystem
----------------

CoordinateSystem objects are either created from a Proj4 definition:

[](#)[](#)

```python
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left">1</td>
<td align="left">cs1 = CoordinateSystem("code=proj4:+proj=utm .... +no_defs")</td>
</tr>
</tbody>
```

or from their EPSG code:

[](#)[](#)

```python
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left">2</td>
<td align="left">cs2 = CoordinateSystem("code=epsg:23035")</td>
</tr>
</tbody>
```

or from a file:

[](#)[](#)

```python
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left">3</td>
<td align="left">cs3 = ilwis.CoordinateSystem("countries.csy")</td>
</tr>
</tbody>
```

Until now CoordinateSystem objects themselves can only do simple comparisons like:

[](#)[](#)

```python
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left">45</td>
<td align="left">cs1 == cs2
cs2 != cs3</td>
</tr>
</tbody>
```

But CoordinateSystems are used in Coverages, Geometries and Georeferences.

Vector data processing
======================

FeatureIterator
---------------

Geometry
--------

Raster data processing
======================

Georeference
------------

RasterIterator
--------------

### Box, Envelope, Coordinate, Pixel (PixelD), Size

Numpy
-----

Operation
=========

Raster operations
-----------------

Gridding (example)
------------------

[[a]](#cmnt_ref1)implementation of Domain class for Python API is in planning

[[b]](#cmnt_ref2)then you can create custom data types