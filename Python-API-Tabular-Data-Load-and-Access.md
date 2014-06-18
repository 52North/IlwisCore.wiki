### Loading
there are in general two ways to load your tabular data in IlwisObjects. First by extracting a table from an existing `Feature Coverage` and second by initializing a new Table object by passing the name of an existing table to it's constructor. You can find more information about it in [this How to... chapter](https://github.com/52North/IlwisCore/wiki/Python-API-Tables).
```python
Engine.setWorkingCatalog("file:///D:/<working>/<directory>/")

fc = FeatureCoverage("rainfall.shp")
table = fc.attributeTable()

table2 = Table("countries.tbt")
```