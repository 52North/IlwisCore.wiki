### Working Catalog

One way of loading data, is to set a working catalog, which is the place where the data you want to load is stored. You can easily do this with help of the `Engine` class and its method `setWorkingCatalog`.

```python
from ilwisobjects import *

Engine.setWorkingCatalog("file:///D:/<working>/<directory>/")

rc1 = RasterCoverage("subkenya.mpr")
```
As you can see in the example you need to attach a "file://" to your systems directory path, for the method to correctly detect the folder. A detailed description of the expression and how ILWIS parses the given folder for data can be found in the [Pyhton API Tutorial](https://github.com/52North/IlwisCore/wiki/ILWIS-Python-API---Tutorial#hello-world).

The example above shows that, once you have set the directory, you can just create a new object like a RasterCoverage by calling it's constructor with the name of the file you want it to load. 
This way you have easily created a new object you can use for further processing.

### Set Input Connection

Another way of loading the data is with the help of `setInputConnection()`.
```python
fc = FeatureCoverage("MyFC")

fc.setInputConnection("file:///D:/<dir>/countries.mpa", "vectormap", "ilwis3")
```
Here you can see, that you first need to create a new FeatureCoverage which you can name however you want. After that you can use this coverage to set an input connection and specify which file you want to load(`countries.mpa`), what kind of data it is(`vectormap`) and which connector should be used(`ilwis3`).
Note that after setting the input connection the name of the FeatureCoverage will not longer be "MyFC" but the file's name ("countries.mpa" in this case).