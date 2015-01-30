*  The Framework
*  The Ilwis-Objects
    * IlwisObject
    * RasterCoverage
    * [FeatureCoverage] (https://github.com/52North/IlwisCore/wiki/FeatureCoverages)
    * [Domain](https://github.com/52North/IlwisCore/wiki/Domains)
    * [CoordinateSystem](https://github.com/52North/IlwisCore/wiki/Coordinate-System)
    * Projection
    * Ellipsoid
    * Table
* All things Catalog ...
    * The [MasterCatalog](https://github.com/52North/IlwisCore/wiki/MasterCatalog) is a repository were all
data-sources ilwis has ‘seen’ are registered
    * A [Catalog](https://github.com/52North/IlwisCore/wiki/The-Catalog) is a representation of the content of a data-source that holds other data that can be represented as Ilwis-Objects.
    * A CatalogView is basically a query on the mastercatalog that results in a set of data sources. This (sub) set can be viewed as a 'Catalog like' object and used as such.
    * [Resources](https://github.com/52North/IlwisCore/wiki/resource) are references to data-sources that can be represented as Ilwis-objects
* Accessing data
    * The [PixelIterator](https://github.com/52North/IlwisCore/wiki/pixeliterator)
    * The [[FeatureIterator]]
    * Accessing vertices of geometries through the [VertextIterator](https://github.com/52North/IlwisCore/wiki/vertextiterator)
    * A [feature](https://github.com/52North/IlwisCore/wiki/Feature(s)) represents a spatial 'thing'.



* Internal
    * The [Grid](https://github.com/52North/IlwisCore/wiki/grid) is internal storage for raster based data					