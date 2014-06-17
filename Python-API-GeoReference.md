### Creating GeoReference Objects
IlwisObjects lets you easily excerpt the GeoReference data from RasterCoverage maps. All you have to do is to call the method `.georeference()` on an existing RasterCoverage and assign it to a variable.
```python
rc = "subkenya.mpr"
georef= rc.georeference()
```
If you have an existing `.grf` which you want to load you can easily do this by setting the working catalog to the correct folder and passing the name of zour file to the constructor `GeoReference()`
```python
Engine.setWorkingCatalog("file:///D:/<working>/<directory>/") 
georef = GeoReference("n000302.grf")
```