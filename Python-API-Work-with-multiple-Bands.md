Not all of your `RasterCoverages` will consist of only one band of data. IlwisObjects of course also supports the work with multiple bands.<br>
Therefore it works with indexes, which are assigned unique to every band. By default the bands will be labelled iwth interger numbers starting at 0. You can get a list of all available indexes by using the method `.indexValues()` on your coverage.
```python
#loading RasterCoverage with 12 bands (one for every month)
rc = RasterCoverage("average_monthly_temperature.mpl")
# print all the available indexes, in this case 0,...,11
print(rc.indexValues())
```
#### Index Domain
IlwisObjects also offers you the possibility to use other values than integer numbers as indexes. The method `.indexDomain()`, which is connected to the `RasterCoverage`, lets you set a new domain for indexes and so define which values will be valid. You can find more about domains in [this part of the wiki](https://github.com/52North/IlwisCore/wiki/ILWIS-Python-API-Tutorial#domains).

However, it is not advised to change the index domain of an existing coverage, as this will mess up the existing indexes. That is why, if you want a coverage with a special index domain, you should always create a new `RasterCoverage` and fill it with bands.
