### Arithmetic Operations

The Python API for IlwisObjects supports basic arithmetic operations for use with `RasterCoverages`.
The use is blindingly easy. 

In the following code you can see some examples of possible operations. Note that the raster data does not need to have the same `Georeference`, so you can also take two `RasterCoverages` of the same area but with different `Georeference` data and perform arithmetic operations on them.
```python
from ilwisobjects import *

Engine.setWorkingCatalog("file:///D:/<working>/<directory>/")

rc = RasterCoverage("n000302.mpr")
rctif = RasterCoverage("n0.mpr")

aa1 = rc + rctif
aa2 = rc + 2
aa3 = rc - rctif
aa4 = 2 - rc 
aa5 = rc + 3 * rctif
aa6 = rctif - 3 + rc / 2
aa7 = (rc + 3) * 5 + rctif / 5
```

In the above cases all aa variables represent a new `RasterCoverage`.
