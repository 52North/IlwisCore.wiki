The reprojecting of a `RasterCoverage` from one coordinate system to another is a commonly needed operation.
To make it really simple the Python API of IlwisObjects provides a function that does exactly that. But if you want to know what happens "behind the scenes" further down you can also find a step-by-step guides that leads you through the whole process.

### The Function
The method IlwisObjects provides is called `.reprojectRaster()` and can be called on an existing `RasterCoverage`. It will produce a new coverage as output. 

As input it needs:
* A name for the new coverage
* The EPSG number of the new coordinate system
* Name of interpolation method (nearestneighbour, bilinear or bicubic)

```python
# load a raster
rc = RasterCoverage("n000302.mpr")
# call the reproject method
rcReproj = rc.reprojectRaster("newraster", 2050, "bilinear")
# set connection for output and store it
rcReproj.setOutputConnection(workingDir+rasterDir+"/aa_testreproj", "GTiff", "gdal")
rcReproj.store()
```

### Step by step
What we actually need to do to resample a `RasterCoverage` is call the resample operation with the help of `Engine.do()`. 
But what do we need for the resample operation to work?

|What we need|How we get it|
|----------------------|------------------------------------|
|Name of RasterCoverage|simply call .name() on your coverage|
|Kind of interpolation| Just choose from nearestneighbour, bilinear or bicubic and pass it as a string|
|New GeoReference| The tricky part, will be described in the next steps|

#### Get the new GeoReference
What you need for a new `GeoReference`:
* EPSG number of new coordinate system
* Coordinates of minimum and maximum corners of the new envelope
* The new size of the grid

The EPSG is the easiest part, as you can just lookt it up on the Internet. 