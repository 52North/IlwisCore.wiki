Featurecoverages are collections of features that share a spatial relation (e.g. being in the same area)

### Design Rationale
The property that distinguishes features from other data-tuples is that it contains a spatial property. It has a place(or more than one). It makes sense to use this property for GIS purposes as main organizational property. The concept that does this is the feature-coverage, a collection of features.There might be ( and mostely there are ) other relations that limit the membership to this collection but the spatial relation always holds and is true.

### Description
A FeatureCoverage is derived from the coverage class and is basically a set of features within certain coordinate bounds. Apart from that there is the per-feature and/or per geometry non spatial data which is kept in the attribute table(s). 

![](./ilwisobject/design/feature/classmodel.PNG)

There is no direct way to access the features ( the FeatureIterator is doing this). Basically the class is meant to access the general properties of a set of features
* how many
* which types (and how many)
* what type of geometries are created. At the moment it generates non-topological geometries, but potentially it could generate geometries with a full topology.
* It serves as data-source for the feature iterator

Features in a featurecoverage have a unique feature-id. This id is only valid on runtime but it uniquely identifies each feature within the framework at that moment (even with respect to other featurecoverages).

Note that the featurecoverage is not limited to holding one type of geometry per coverage. Point, lines and polygons may happily share the same feature coverage

#### Organization of attributes
Each feature may have one or more geometries ( see [Features(s)](https://github.com/52North/IlwisCore/wiki/Feature(s)). This has consequences for the organization of the attributes. Each geometry represents a different index in the track (e.g over time) of a geometry. It is quite conceivable each index has its own, track dependend, set of attributes. On the other hand, there are attributes that are totally independent of the index. To forestall needless replication of data, featurecoverages have actually two attribute tables. One for index independent data, one for index dependent data. The first one uses the feature-id as primary key, the second one the feature-id/index. The outside client of the featurecoverage doesnt see much of this appart from the fact that he must give a index number if he wants to access data of the 'index' attribute table



