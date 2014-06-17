### Accessing Feature Data

There are several ways to access the data of a `Feature Coverage`. A fairly simple one is with the help of the Feature Iterator. It's implementation makes the Coverage iterable and thus easy to handle with `for feature in featurecoverage`.
```python
fc = FeatureCoverage("drainage.shp")
featlist = []

for feature in fc
    featlist.append(feature)
```
With the above code we get a list with all the features of the Feature Coverage, which in this case has 163 entries.

An other way to access this data is with the help of an `Attribute Table` you can find an extensive description of how it works on [this site of our wiki](https://github.com/52North/IlwisCore/wiki/Python-API-Tables).

