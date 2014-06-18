There are mainly two ways to alter tables on the Python side of `IlwisObjects`, you can either add a new column or alter the value of an existing cell.
#### Add Column
If you want to add new completely new data to a table you will first have to create a new column to put it in. This is done by the `addColumn()` method. The methods needs two arguments, which are both strings: a name and a value domain. The value domain will specify what kind of values and ranges are accepted inside this column. You can find a list of supported domains in the [Python API Tutorial](https://github.com/52North/IlwisCore/wiki/ILWIS-Python-API---Tutorial#attributetable).
```python
table = Table()
table.addColumn("sealevel", "value")
table.addColumn("rise", "percentage")
table.addColumn("date", "time")
```