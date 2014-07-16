In IlwisObjects the DataDefinition defines, what kind of data is contained in the object and which kind of data may be put into it.
For this definiton it relies on a `Domain` and the according `Range`. All possibilities can be seen in the following table.
Click on the name to get redirected to the according documentation (so far available).

|Domain | Range |
|-------|-------|
|[NumericDomain](https://github.com/52North/IlwisCore/wiki/ILWIS-Python-API---Tutorial#numeric-domains)|NumericRange|
|[ItemDomain](https://github.com/52North/IlwisCore/wiki/ILWIS-Python-API---Tutorial#item-domains)|NumericItemRange<br>ThematicRange<br>NamedItemRange|
|TimeDomain|TimeInterval|
|ColorDomain|ContinousColorRange|
|TextDomain|String|

Creating a new `DataDefinition` can now simply be done by passing the domain and the range to it's constructor.
```python
 #Create range
 nr = NumericRange(0.0, 10000.0)
 #Create empty Numeric Domain
 numdom = NumericDomain()
 #Set range of new domain
 numdom.setRange(nr)

 datdef = DataDefinition(numdom, nr)
```