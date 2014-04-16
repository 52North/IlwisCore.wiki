A coordinate system contains information on the kind of coordinates you are using in your maps

### Design Rationale
A coordinate system is kind of similar to a domain ( and in the future maybe derived from it). It attaches meaning to a tuple of numbers, the coordinate. From the tuple 384997.618269, 73708.004075 it is hard to see were this actually is located. If you know the definition of the coordinate system ( Transverse Mercator, False Easting 500000, Central Meridian 33.0 East and scale factor of 0.9996) you can deduce that is located somewhere in the middle of Uganda; close to the town of Nabwardo. The tuple suddenly means something. So we need an object that can hold a definition of a Coordinate system.

### Description
Coordinate system are quite complex. The behaviour is split into a number of sub-types
* ConventionalCoordinateSystem : By far the most used. Both projected and geographic coordinate system are found under this category. Projected Coordinate systems (and latlon) can usually be transformed into each other. The system uses the properties ellipsoid, projection and geographic-datum to accurately define the transformation.
* FormulaicCoordinateSystem :  when you obtained data which is using different XY-coordinates than the coordinate system of your project, and when you know the relation between the two coordinate systems. You can create a coordinate system formula for maps with artificial coordinates, i.e. starting at (0,0) or digitized in millimeters. The coordinate system formula uses a 'related' coordinate system; this is the coordinate system with correct coordinates. When you have defined the formula and when the map with artificial coordinates uses the newly created coordinate system formula, then you can transform the map to the correct coordinate system. 
* TiepointsCoordinateSystem : The coordinate system tiepoints uses a 'related' coordinate system; this is the coordinate system with correct coordinates. When you have specified the tiepoints and transformation method, and when the map with artificial coordinates uses the newly created coordinate system tiepoints, then you can transform the map to the correct coordinate system

CoordinateSystem always will support the methods 

    Coordinate coord2coord(const ICoordinateSystem &sourceCs, const Coordinate& crdSource) const;
    LatLon coord2latlon(const Coordinate &crdSource) const;
    Coordinate latlon2coord(const LatLon& ll) const;

The first method translates a coordinate from one system to the other. The second translates a coordinate to the geographic system and the third the other way around.

#### ConventionalCoordinateSystems

#### FormulaicCoordinateSystems

#### TiepointsCoordinateSystems




