Neither a raster coverage nor a feature coverage need to be simple 2D objects with only X and Y coordinates to worry about. A raster may have a "third" dimension, referred to as the Z dimension but that is not (mostly not) a Z in vertical meters (though it could be). Features may have even more "dimensions" ( see [Features(s)](https://github.com/52North/IlwisCore/wiki/Feature(s)).

The "Z" dimension must have a type, a unit to be properly defined. In ilwis terms we use a domain there. Furthermore we must have set of valid values for this dimension.

### Rasters
    ITimeDomain dom;
    dom.prepare();
    dom->range(new Ilwis::TimeInterval("20090101", "20110101"));
    std::vector<QString> times = {"20090101","20090131","20090602", \
                                  "20090703", "20100109","20110101"};

    raster->attributeDefinitionsRef().setSubDefinition(dom,times);

In this example we create a time domain ranging between first of january 2009 and the same date two years later. Then we add a range of valid dates on this range for which we have data. Those two pieces of information are combines and form the "subdefintion" whch defines the Z dimension. It is then possible to request

   PixelIterator band2 = raster->band("20090131");

to request the raster band of 31 first of January. 
The same is possible with numeric information e.g.

    raster->attributeDefinitionsRef().setSubDefinition(IDomain("value"),{100,200,500,1500,300});

if one has for example temperature coverages for different heights above the ground.
    PixelIterator band3 = raster->band(500);

will then retrieve the band on 500 m height.

By default the Z dimension will be a simple integer scalar that counts from 0 to infinity.

### Features
The situation for features is quite similar. Feature may have associated other features. E.g a stationary sensor with measurements over time, or a classified land use area which shape changes during the course of a year.
If we define for example a the sensor example we get something that is very similar to the raster case

    ITimeDomain dom;
    dom.prepare();
    dom->range(new Ilwis::TimeInterval("20090101", "20110101"));
    std::vector<QString> times = {"20090101","200900201","200900301",..., "20101201"};

    featurecoverage->attributeDefinitionsRef().setSubDefinition(dom,times);

Accessing this data is of course different then the raster case as we have to this per feature. For this we have overloaded the [] operator so that this will work

    SPFeatureI subfeature = somefeature["20090301"];

which will retrieve the subfeature for the first of march 2009. Adding sub features is done as follows

    SPFeatureI newfeature = feature1->createSubFeature("20090401", somegeom);

It automatically adds the new feature as subfeature to feature1 with a geometry ( Geometry *). The geometry may be 0 if none is needed (yet).

Attributes are a different matter. There are attributes on general coverage level and attributes that are defined on the "sub" level. At coverage level we use 

    featureCoverage->attributeDefinitionsRef().addColumn("sensorid", "count");

to add attribute types. On sub level we use

    auto *attrdef = new Ilwis::FeatureAttributeDefinition();
    attrdef->addColumn("temperature", "value");
    featureCoverage->attributeDefinitionsRef().featureAttributeDefinition(attrdef);

note that the FeatureAttributeDefinition has to be added only once when creating the first attribute at sub level. You can always retrieve an existing one of the feature coverage by for example 

    FeatureAttributeDefinition& defintion = featurecoverage->attributeDefinitionsRef().featureAttributeDefinitionRef();

After this attribute values can retrieved by the overloaded () operator. for example

    feature1["20090101"]("temperature", 26.5); // setting sub feature attribute
    double v = feature1["20090101"]("temperature").toDouble(); // getting sub feature attribute
    feature1("sensorid",349); //  setting coverage level (constant over the subfeatures) attribute
    int id = feature1("sensorid"); // getting coverage level attribute
 
    
     
