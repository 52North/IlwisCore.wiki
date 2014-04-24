Featurecoverages are collections of features that share a spatial relation (e.g. being in the same area)

### Design Rationale
The property that distinguishes features from other data-tuples is that it contains a spatial property. It has a place(or more than one). It makes sense to use this property for GIS purposes as main organizational property. The concept that does this is the feature-coverage, a collection of features.There might be ( and mostely there are ) other relations that limit the membership to this collection but the spatial relation always holds and is true.

### Description
A FeatureCoverage is derived from the coverage class and is basically a set of features within certain coordinate bounds. There is no direct way to access the features ( the FeatureIterator is doing this). Basically the class is meant to access the general properties of a set of features
* how many
* which types (and how many)
* what type of geometries are created. At the moment it generates non-topological geometries, but potentially it could generate geometries with a full topology.
* It serves as data-source for the feature iterator

