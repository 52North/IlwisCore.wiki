The Ilwis-Objects framework is build using the QTCreator IDE and its related project files ( http://qt-project.org/downloads). The project itself is located in two repositories on GitHub. The core (https://github.com/52North/IlwisCore) and the connectors at (https://github.com/52North/IlwisConnectors). The project needs a compiler with full support for C++11. Currently we use MinGw 4.8.2. This compiler comes with the appropriate choice for QT-creator. Note that version of the Microsoft compiler before visual 2013 are not sufficient( lack of support for the standard). 
For the moment the build has only been tested under the windows platform but there are no specific dependencies on this platform.

The project needs a certain set-up with respect to folders

In a base working folder the following folders need to be created

<table>
<tr>
<td>
external
</td>
<td>
All sources ( basically only include files) from non-ilwis software goes into here. They are **not** in the repository of ilwis-objects and should be downloaded seperately.
At the moment this is <ul><li>The <a href="http://www.boost.org">boost</a> libraries</li><li>The <a href="http://eigen.tuxfamily.org"> Eigen</a> matrix library</li><li>The <a href="http://www.gdal.org" Gdal </a> formats library </li><li>The <a href="http://geos.osgeo.org" Geos </a> geometry library</li><li>Proj4</li></lu>

It is up to the connectors to organize their own libraries. They can put their external libraries (if they need them) between this or put it in the folder were the source of the connector resides. 
</td>
</tr>
<tr>
<td>
libraries
</td>
<td>
The import libraries reside here. Both those that are generated from Ilwis itself as thos that are needed by external libraries ( e.g. geos or gdal). For the moment the libraries must reside in a win32debug/win32release subfolder of libraries.
</td>
</tr>
<tr>
<td>
IlwisCore
</td>
<td>
Folder were all the projects from the github IlwisCore reside
</td>
</tr>
<tr>
<td>
IlwisConeectors
</td>
<td>
Folder were all the projects from the github IlwisConnectors reside
</td>
</tr>
</table>

There are more folders but these are either optional or will be generated.
