The primary access method to the raster (layers) is through the pixeliterator

### Design Rationale
There are two main reasons for the introduction of the PixelIterator
* It allows for an abstracttion of the actual organization of the pixels in a raster. Making the formulation of algorithms significantly easier. This is of course not true for all cases but a very significant portion benefits from it.
* It allows for much easier intergration with the STL algorithms of C++. The pixeliterator is a random access read/write iterator in C++ terms. 

### Description
The pixeliterator abstracts the movement through the rows, columns and layers by representing the whole set of raster layers as one linear array of pixels. Within this space a traditional(c++) random access iterator has been defined with all the methods and operators traditionally associated with such a concept. Particularly (see the [class](http://52north.github.io/IlwisCore/CPPAPI/class_ilwis_1_1_pixel_iterator.html) for the full interface)

* Operators ‘++’and ‘—‘ , moving one step in the data-array.
* Operator ‘*’accessing data
* Operator ‘[]’ random access

Because this mechanism hides the actual organization  of rows, columns and layers, it allows in a large number of cases for the very efficient formulating of algorithms. 

![](./ilwisobject/design/pixeliterator/pixeliteratorpath.png)


