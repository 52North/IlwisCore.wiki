ILWIS Python API - Tutorial

About
=====

The core/backend of the new ILWIS Objects is a general purpose GIS library written in C++. Its modular architecture (supported by Qt) allows programmers to write native plugins (C++) to extend the libraries interoperability or processing functionality. Next to native plugins, ILWIS Objects also supports the well documented ILWIS-script, which allows ILWIS users to write processing scripts, instead of hardcoded plugin functionality. Finally the user can import the whole ILWIS functionality into Python, which allows him to write high level scripts for multi source geo processing in a standard scripting environment, possibly running on different platforms. This tutorial provides a brief introduction into the API ILWIS provides as a plugin in Python.

Table of contents
=================

[About](#h.8530vkh996y3)

[Table of contents](#h.asjktoqpkpz7)

[Getting Started](#h.17ruyb6fczol)

[Download](#h.u0wgu5xaalj0)

[Installation](#h.8hg2tt3sq9xp)

[Hello World](#h.yfxkfnf1puhx)

[Input data: ILWIS3 feature dataset of the world countries](#h.t6jxtegj2pqs)

[A first Hello-World-Python-script:](#h.h1zoq5nkuim3)

[IlwisObject](#h.ujdm2gt0kozt)

[Coverage](#h.kvp2l5x1nc53)

[AttributTable](#h.h84hi7vxginv)

[CoordinateSystem](#h.6qqlscpmi37h)

[Vector data processing](#h.ueo8lpuv9gdb)

[FeatureIterator](#h.6ioz1m962mb1)

[Geometry](#h.hehqcx8h4rlx)

[Raster data processing](#h.iuy9v7egemv)

[Georeference](#h.hkn1hek5laec)

[RasterIterator](#h.dg4x73basgft)

[Box, Envelope, Coordinate, Pixel (PixelD), Size](#h.wq4ap8bg6drr)

[Numpy](#h.gtcbwfeo09d8)

[Operation](#h.vyw1u9c106en)

[Raster operations](#h.86hamdzi2rjh)

[Gridding (example)](#h.86hamdzi2rjh)

* * * * *

Getting Started
===============

Download & Installation
-----------------------

1.  Python 3.3.3 (win32)

1.  Download [http://www.python.org/ftp/python/3.3.3/python-3.3.3.msi](http://www.python.org/ftp/python/3.3.3/python-3.3.3.msi) and start the installer wizzard.
2.  You might want to enable the option to add the Python installation directory to the PATH environment during installation.
3.  IDLE (Python GUI) might also be useful if you have no other Python IDE installed.

1.  ILWIS Objects Python extension

1.  Download the ILWISObjects-alpha1-forPython3.3.3-32bit.exe from [https://github.com/52North/IlwisCore/releases/tag/v1.0-alpha1](https://github.com/52North/IlwisCore/releases/tag/v1.0-alpha1)
2.  Follow the ILWIS Objects install wizard, you will be asked to select Python 3.3.3 installation directory, to configure the extension.

1.  ILWISObjects-HelloWorld.zip

1.  Download from [https://github.com/52North/IlwisCore/releases/tag/v1.0-alpha1](https://github.com/52North/IlwisCore/releases/tag/v1.0-alpha1)

Hello World
===========

The ILWISObjects-HelloWorld.zip archive contains the Python script (helloworld.py), which we go through here, plus the ILWIS3 feature dataset of the world countries. Please unzip everything before going on.

Explaining the feature data set
-------------------------------

The ILWIS3 data format includes multiple files containing either meta or binary data, just like the famous Shapefile format. The multi-polygon geometries representing the world's countries are stored in countries.mpa (meta data) and  in countries.mpz\# (binary data), whereas the feature attributes like name and population (pop\_est) are stored in (attribute-)table files called countries.tbt (meta data) and countries.tb\# (binary). In ILWIS each dataset is called by the meta data file name.

A first ILWIS-Objects-Hello-World-Python-script (helloworld.py):
----------------------------------------------------------------

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>1234567</p></td>
<td align="left"><p>import ilwisobjects as ilwis</p>
<p>ilwis.Engine.setWorkingCatalog(&quot;file:///D:/&lt;working&gt;/&lt;directory&gt;/&quot;)</p>
<p>world = ilwis.FeatureCoverage(&quot;countries.mpa&quot;)</p>
<p>population_ranking = {}</p>
<p>for country in world:</p>
<p> population_ranking[str(country[&quot;iso_a2&quot;])]=int(country[&quot;pop_est&quot;])</p>
<p>print(sorted(population_ranking.items(), key=lambda x: x[1]))</p></td>
</tr>
</tbody>
</table>

To run this script, please open it in IDLE (Python GUI), insert the path to the unzipped data folder into line 2 and hit F5 or \<Run\>\<Run module\>.

This script should print the sorted list of tuples representing each country in a rank ordered by its population like:

[](#)[](#)

<table>
<col width="100%" />
<tbody>
<tr class="odd">
<td align="left"><p>[('CN', 1338612970), ('IN', 1166079220), ('US', 313973000), ...</p></td>
</tr>
</tbody>
</table>

Explaining the Code
-------------------

In line 1 we import the ILWIS library (called ilwisobjects) and assign the alias ilwis to it.

In line 2 we set the current working catalog to a directory in a local file system, indicated by a URL containing of the protocol prefix "file://" followed by a directory path "/D:/\<working\>/\<directory\>/" to the place, where the "countries.\*" files are.
In URLs absolute paths always start with "/", pointing to the file system root. As soon as the working catalog was set, ilwis starts scanning it for relevant items (in this case files) - ilwis internally relies on so called connectors (resource plugins) to detect catalog items as usable (geo-/meta-) data  - and will recognise their names later on. Since the standard installation of ILWIS comes with an ILWIS3- and a GDAL-connector, it will detect common vector and raster formats like \*.shp, \*.kml and \*.tif as well as their ILWIS3 [equivalent](http://dict.tu-chemnitz.de/english-german/equivalent.html)s \*.mpa, \*.mps, \*.mpp and \*.mpr.

Now we can start analysing the vector map countries.mpa as in line 3 we create a FeatureCoverage from this file, which now manages all the geo-information about the features (countries).

In line 5 our simple analysis uses the standard Python iterator interface (\_\_iter\_\_()) of FeatureCoverage to loop over each country in the world and stores (in line 6) the population attribute (country["pop\_est"])  as a native Python int object into the dictionary population\_ranking using the str typed ISO abbreviation attribute (country["iso\_a2"])) as key.

Line 7 is a very pythonic way of sorting the dictionary population\_ranking by converting it to a sorted list of tuples (.items()) using the second part of each tuple as the sort key (key=lambda x: x[1]) to finally print it to output.

* * * * *

IlwisObject
===========

Most IlwisObjects allow to load data from files or other external sources but by default, ILWIS will also create a set of internal objects to be used on the fly. Also you can create a new IlwisObject like a FeatureCoverage just by calling its constructor and giving a new name:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>1</p></td>
<td align="left"><p>fc = ilwis.FeatureCoverage(&quot;newFC&quot;)</p></td>
</tr>
</tbody>
</table>

You can later ask each IlwisObject of it’s name or change it even:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>234</p></td>
<td align="left"><p>&quot;newFC&quot; == fc.name()</p>
<p>fc.name(&quot;newName&quot;)</p>
<p>&quot;newName&quot; == fc.name()</p></td>
</tr>
</tbody>
</table>

This new FeatureCoverage will stay an internal object until the input connector is set to an external resource by calling .setConnection (line 6) specifying the type of data ("vectormap"), the connector to use ("ilwis3") and the connector mode (cmINPUT):

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>5<br />6<br /></p>
<p>7</p></td>
<td align="left"><p>fc.isInternal()</p>
<p>fc.setConnection(&quot;file:///D:/&lt;dir&gt;/countries.mpa&quot;, &quot;vectormap&quot;, &quot;ilwis3&quot;, IlwisObject.cmINPUT)</p>
<p>not fc.isInternal()</p></td>
</tr>
</tbody>
</table>

If you intend to store an IlwisObject to an external resource you can setup the output connector in a similar way to prepare the .store() call:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>8<br /><br />9</p></td>
<td align="left"><p>fc.setConnection(&quot;file:///D:/&lt;dir&gt;/countries.shp&quot;, &quot;ESRI Shapefile&quot;, <br />&quot;gdal&quot;, IlwisObject.cmOUTPUT)</p>
<p>fc.store()</p></td>
</tr>
</tbody>
</table>

Depending on the connectors implementation the given URL can either point to a directory, a file or whatever writable resource. Line 8&9 will cause the GDALConnector to store the typical set of ESRI Shapefile format files (countries.shp, \*.dbf, \*.prj and \*.shx) into D:/\<dir\>/.

Coverage
========

AttributTable
-------------

Already loaded FeatureCoverages and RasterCoverages allow to access its AttributeTables as separate IlwisObjects like this:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>1</p></td>
<td align="left"><p>table = world.attributeTable()</p></td>
</tr>
</tbody>
</table>

But you can as well create a stand-alone Table from a file like this:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>2</p></td>
<td align="left"><p>table = Table(&quot;rainfall.tbt&quot;)</p></td>
</tr>
</tbody>
</table>

Using the Table class attributes can be manipulated on a cell-by-cell-basis:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>34</p></td>
<td align="left"><p>value = table.cell(&quot;iso_a2&quot;, 4)</p>
<p>table.setCell(&quot;iso_a2&quot;, 4, value.upper())</p></td>
</tr>
</tbody>
</table>

Here we transform the value of record number 4 in column "iso\_a2" to an upper case string.

Furthermore its possible to request the structure of the Table similar to this:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>4<br />5<br />6</p></td>
<td align="left"><p>recCount = table.recordCount()</p>
<p>colCount = table.columnCount()</p>
<p>columns = table.columns()  # ('column1','column2',...)</p></td>
</tr>
</tbody>
</table>

Where .recordCount() returns the number of records (rows) and .columnCount() the number of columns in the Table. In line 10 .columns() will return a tuple of column names (str). Instead of column names you can always also use its column index (unsigned integer).

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>!</p></td>
<td align="left"><p>Meta data that is not stored in the data header (depends on format), might not be correct if the actual binary data was not yet (fully) loaded, so methods like recordCount(),  featureCount() or envelope() may contain wrong data, before you forced ILWIS to load the binary data, by accessing the first record, feature or pixel.</p></td>
</tr>
</tbody>
</table>

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>7<br />89</p></td>
<td align="left"><p>column = table.column(&quot;iso_a2&quot;)</p>
<p>column = table.column(42)</p>
<p>columnIndex = table.columnIndex(&quot;iso_a2&quot;)</p></td>
</tr>
</tbody>
</table>

So both of the statements (line 11&12) return the same data of the whole column as a Python Tuple. If you don’t know the index, you can call .columnIndex("iso\_a2")to retrieve the desired index. Similarly you can access the data of a record by index like this:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>10</p></td>
<td align="left"><p>record = table.record(4)</p></td>
</tr>
</tbody>
</table>

This way you will get a Tuple of the whole data of a record.

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>!</p></td>
<td align="left"><p>The record will contain the extra column &quot;feature_id&quot; when part of a FeatureCoverage!</p></td>
</tr>
</tbody>
</table>

Adding a new column to the Table looks like this:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>11</p></td>
<td align="left"><p>table.addColumn(&quot;newCol&quot;, &quot;value&quot;)</p></td>
</tr>
</tbody>
</table>

where the first argument defines the name and the second the DataType/Domain of the new column. The codes of the following internal standard Domains can already <sup>[[a]](#cmnt1)</sup><sup>[[b]](#cmnt2)</sup>be used for column definitions:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>CODE</p></td>
<td align="left"><p>DESCRIPTION</p></td>
</tr>
<tr class="even">
<td align="left"><p>text</p></td>
<td align="left"><p>strings</p></td>
</tr>
<tr class="odd">
<td align="left"><p>value</p></td>
<td align="left"><p>numeric values with variable step size fitting into a double (floating point)</p></td>
</tr>
<tr class="even">
<td align="left"><p>count</p></td>
<td align="left"><p>positive integer values from zero to 999999999</p></td>
</tr>
<tr class="odd">
<td align="left"><p>integer</p></td>
<td align="left"><p>integer values</p></td>
</tr>
<tr class="even">
<td align="left"><p>boolean</p></td>
<td align="left"><p>True or False</p></td>
</tr>
<tr class="odd">
<td align="left"><p>percentage</p></td>
<td align="left"><p>0.00% to 100.00% (step size 0.01)</p></td>
</tr>
<tr class="even">
<td align="left"><p>distance</p></td>
<td align="left"><p>0.00 to 1000000000.00 (step size 0.01)</p></td>
</tr>
<tr class="odd">
<td align="left"><p>NDVI</p></td>
<td align="left"><p>-1.00 to 1.00 (step size 0.01)</p></td>
</tr>
</tbody>
</table>

CoordinateSystem
----------------

CoordinateSystem objects are either created from a Proj4 definition:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>1</p></td>
<td align="left"><p>cs1 = CoordinateSystem(&quot;code=proj4:+proj=utm .... +no_defs&quot;)</p></td>
</tr>
</tbody>
</table>

or from their EPSG code:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>2</p></td>
<td align="left"><p>cs2 = CoordinateSystem(&quot;code=epsg:23035&quot;)</p></td>
</tr>
</tbody>
</table>

or from a file:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>3</p></td>
<td align="left"><p>cs3 = ilwis.CoordinateSystem(&quot;countries.csy&quot;)</p></td>
</tr>
</tbody>
</table>

Until now CoordinateSystem objects themselves can only do simple comparisons like:

[](#)[](#)

<table>
<col width="50%" />
<col width="50%" />
<tbody>
<tr class="odd">
<td align="left"><p>45</p></td>
<td align="left"><p>cs1 == cs2</p>
<p>cs2 != cs3</p></td>
</tr>
</tbody>
</table>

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
