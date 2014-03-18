# About
The core/backend of the new ILWIS Objects is a general purpose GIS library written in C++. Its modular architecture (supported by Qt) allows programmers to write native plugins (C++) to extend the libraries interoperability or processing functionality. Next to native plugins, ILWIS Objects also supports the well documented ILWIS-script, which allows ILWIS users to write processing scripts, instead of hardcoded plugin functionality. Finally the user can import the whole ILWIS functionality into Python, which allows him to write high level scripts for multi source geo processing in a standard scripting environment, possibly running on different platforms. This tutorial provides a brief introduction into the API ILWIS provides as a plugin in Python.

# Table of contents 
1. * About
1. * Table of contents
1. * Getting Started
1. * Download
1. * Installation
1. * Hello World
1. * Input data: ILWIS3 feature dataset of the world countries
1. * A first Hello-World-Python-script:
1. * IlwisObject
1. * Coverage
1. * AttributTable
1. * CoordinateSystem
1. * Vector data processing
1. * FeatureIterator
1. * Geometry
1. * Raster data processing
1. * Georeference
1. * RasterIterator
1. * Box, Envelope, Coordinate, Pixel (PixelD), Size
1. * Numpy
1. * Operation
1. * Raster operations
1. * Gridding (example)
