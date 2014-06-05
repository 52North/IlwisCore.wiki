### Attribute Table
To create a new `Attribute Table` you first need to create or load a `Raster Coverage` or `Feature Coverage`. Once you have done that, you can simply extract the table by using the method `.attributeTable()`

```python
from ilwisobjects import *

Engine.setWorkingCatalog("file:///D:/<working>/<directory>/")

fc = FeatureCoverage("rainfall.shp")

table = fc.attributeTable()
```

### Standalone Table

