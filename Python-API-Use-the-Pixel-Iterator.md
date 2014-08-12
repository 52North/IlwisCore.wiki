In IlwisObjects the `PixelIterator` is an important tool for accessing and modifying data from a `RasterCoverage`. There are several ways to use it and the more you know, the easier it will be for you to process your data.

### What is an iterator?
Iterators can be thought of as pointers. They always point to one and only one specific member of a collection. That means, the iterator always has an exact position. This position is within the range of the size of the collection. If it gets to the end of the collection it will automatically stop.
Between the start and end it can move freely forwards or backwards. By default it always moves to the next member of the collection but it can as well skip members and jump straight to any member contained within its range.

### Creating a Pixel Iterator
IlwisObjects offers you multiple ways to get a new `Pixeliterator`. The only thing you will always need is an existing `RasterCoverage`, because else the iterator will have nothing to iterate over.

#### Iterate over a whole Raster Coverage
The probably simplest way to get an iterator is to just use the native python method `iter()` and pass your existing coverage to it. This will give you a `PixelIterator` that ranges over your whole coverage, including multiple bands and is set to the beginning (Pixel at 0,0,0).
```python
rc = RasterCoverage("n000302.mpr")
# get a new PixelIterator
it = iter(rc)
```

If you want to get an iterator that tells you where your coverage will end, you can call `.end()` on your `RasterCoverage` and you will get an iterator that points right to the end of your data. You can do the same for its beginning by calling `.begin()`. You can, e.g. use these function to create a loop over your whole coverage:
```python
rc = ilwis.RasterCoverage("n000302.mpr")

itBegin = rc.begin()
itEnd = rc.end()

#the following loop will print all values of the iterator
while(itBegin != itEnd):
     print(next(itBegin))
```
#### Iterate over parts of a Raster Coverage


### Position of the Iterator
Is is important to know, that not every operation used on the `PixelIterator` changes its position. Sometimes this can become confusing, for this reason you can always ask for the linear position by calling the python native `int()` on the iterator or you can ask for the pixel it is at the moment by calling `.position()`.