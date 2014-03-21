### Introduction
This document is meant for developers, who want to extend the ILWIS Objects Python API. This Python API is based on SWIG and created in C++ using QtCreator, it is heavily recommended, that you have at least a general knowledge about these subjects. General documentation about ILWIS Objects can be found in [[ILWIS-Next-Generation-(Architecture)]] and [[ILWIS-Objects-overview]].

In this document we will go over the set-up and idea behind the Python API's development, and we will also talk about how to set up the development environment. The last part of this document will be about how you can actually expand or edit the Python API.

> Please note, that this document was created for Windows environment. Nevertheless it should as well be applicable for other development environments. **Be aware of the difference in `\` and `/` when dealing with paths** to files and directories. A small error in those can create strange and hard to track down bugs.

> Note that the whole set-up is tested only for 32-bit binaries. Make sure all mentioned packages are installed as 32-bit version!

### Installation
The development environment for the ILWIS Objects Python API is based on the **QtCreator IDE** and a **Python 3** installation combined with the toolbox that actually made the creation of this API possible: **SWIG**.

In the following paragraphs we will go over the set-up and configuration of the development environment. It is however assumed that you have a copy of the ILWIS source code and the project folder (with the libraries and resources etc.) in your working directory. If not the current version of the source code can be found in our repositories on GitHub ([IlwisCore](https://github.com/52North/IlwisCore), [IlwisConnectors](https://github.com/52North/IlwisConnectors)), external libraries and resources are until now only available on our project folder on Google Drive<sup>[\[TODO\]](#libshare)</sup>.

#### Qt

ILWIS Objects is created in QtCreator because of its multi-platform advantage over MS Visual Studio, this however means that in order to run and compile ILWIS Objects you need a Qt installation. And of course the ILWIS Objects project has to be configured correctly within Qt this however will be done in another chapter.

We have to install [QtCreator](http://qt-project.org/downloads#qt-creator). It is recommended to install all packages, this avoids the risk of missing a vital package later on.

Once installed we have to set up the ILWIS Objects projects within QtCreator:

1. ~~Select projects from the `<quick menu><build and run><build>`~~
1. Open all current Project files (`<File><OpenProject>`), the most important are:
	1. `<your Ilwis folder>\projects\IlwisCore\core.pro`
	1. `<your Ilwis folder>\projects\IlwisCore\Ilwisscript.pro`
	1. `<your Ilwis folder>\projects\IlwisCore\projectionimplproj4.pro`
	1. `<your Ilwis folder>\projects\IlwisCore\rasteroperations.pro`
	1. `<your Ilwis folder>\projects\IlwisCore\internalconnector.pro`
	1. `<your Ilwis folder>\projects\IlwisConnectors\gdalconnector.pro`
	1. `<your Ilwis folder>\projects\IlwisConnectors\Ilwis3connector.pro`
	1. `<your Ilwis folder>\projects\IlwisConnectors\baseoperations.pro`

	1. `<your Ilwis folder>\projects\IlwisConnectors\pythonapi.pro`

1. Common practice is to change the build directory to the **temp** sub-folder of projects directory via `<Projects (configureation)><General><Build directory:>` like this: `<your ILWIS working directory>\projects\temp\<Qt-project name>`

#### Python
The Python API is compiled for python 3.0 and higher<sup>[\[1\]](#ref1)</sup>, which means we recommend you install the most recent [version](https://www.python.org/downloads/). Again it is recommended to do a full installation.  

#### SWIG

Description from the SWIG website:

*"SWIG is an interface compiler that connects programs written in C and C++ with scripting languages such as Perl, Python, Ruby, and Tcl. It works by taking the declarations found in C/C++ header files and using them to generate the wrapper code that scripting languages need to access the underlying C/C++ code. In addition, SWIG provides a variety of customization features that let you tailor the wrapping process to suit your application."*

[SWIG](http://www.swig.org/download.html) does not require an actual installation, it only needs to be downloaded and unzipped in a folder of your choice. For later command line usage of SWIG it might be handy to add the path to the `swig.exe` to your system path environment. Whenever we refer to use the `swig.exe`, you can as well simply refer to that executable using a full path, so no need to change your system environment.

### Configuration
*Make sure all other ILWIS project are properly configured (including additional deployment make-steps like `make install` and already compiled.*

1. Set the `pythonapi.pro` as Active Project (`<in Projects-sidebar><context menu on pythonapi.pro><Set as Active Project>`)  

1. The project configuration of the `pythonapi.pro` assumes Python 3.3.X to be installed in the standard path `C:\Python33\`, if you chose another install directory or version of Python, please correct the line `PYTHONDIR = C:/Python33` in the project file to refer to the correct directory.

1. In the `Build` view of your pythonapi project configuration (`<Ctrl>+5`) add the following custom build step (`<Build Steps><Add Build Step><Custom Process Step>`) and move it up to be the first build step before `qmake` and `make`:
  * Command : `swig.exe`  
  * Arguments: `-python -c++ ilwisobjects.i` (pay attention to spaces)  
  * Working directory: `%{sourceDir}\pythonapi`  
 
1. In the `Run` view of your pythonapi project configuration (`<Ctrl>+5`) add a make step (`<Deployment><Add Deploy Step><Make>`) with the following argument: `install`.  

1. For the run-configuration of the final Python and SWIG parts I refer to the [README](https://github.com/52North/IlwisConnectors/blob/master/pythonapi/README) file of the Python API, this file explains, how to tell python, where our extension `ilwisobjects.pyd` can find the `ilwiscore.dll` and all the derived dependencies. One approach is to adjust the system PATH environment. After proceeding through the README file, your run-configuration can be set up like this:   
  * Executable: `python`  
  * Arguments: `test.py`  
  * Working directory: `%{sourceDir}\pythonapi`  

### Implementation
In this chapter we discuss the actual design of the Python API, as well as some important details within the implementation. This is important as we made some, at first glance, not completely obvious or even logical choices. Most of those choices where made because of SWIG being not perfect and generally incompatibility of Qt and Python sources due to dedication to different C++ compilers (MSVC vs. GCC).  

#### The general idea 

The Python API is made using SWIG to wrap the ILWIS C++ headers, and this way generating a library usable by Python code as an extension (module). It is however not as easy as it looks to wrap the ILWIS header files with SWIG. Because Python on Windows is compiled using MSVC++ (Microsoft Visual Studio) and ILWIS is compiled using gcc of MinGW for multi-platform purposes. This creates an interesting problem with headers during the SWIG compilation: The generated wrapper code tries to include Python (MSVC-)headers first, which causes gcc to fail on finding some of the required declaration for Qt implementations. The solution was to create separate C++ headers that brake down the ILWIS C++ API and the Python API C API to standard C++, which is supported by both sides: Python and ILWIS(Qt).

[[SWIG-Toolchain(C++_-_Python).png]]
*The essence of the source tree of the Python API. Blue is python, green is Qt gray is standard C++ only. Source: SWIG-Toolchain(C++_-_Python).vsd on Google Drive.*

### SWIG interface file (ilwisobjects.i)

The SWIG interface file forms the basis of our Python ILWIS extension. Here both sides (ILWIS(Qt) and Python) are glued together. Technically speaking SWIG uses this interface file both as an entry point, to find out which C++ declarations should be wrapped, and as general configuration file for the extension module. The first thing, which is done in the interface file .... 
For certain classes you need to edit the SWIG interface file `ilwisobjects.i`. Generally this edit of the interface file is with static python code, which is required to solve the problem in the typeless object from the do method. This is usually done by inserting a static python method in the interface file, it is also possible that adding certain templates or definitions is needed.

Currently we have a `to<Class>` function in a couple of the Python API classes, these are needed to cast the `Object*` pointer from the do method as mentioned before, which means extending the interface file is only needed when the particular class can be a return type of the do function.

Python code that is going to be added has to be inserted in the relevant class, this can be done using the following code block:
```cpp
%extend pythonapi::<class to be inserted in> {
	%insert("python") %{<python code>%}}
```
This is mainly used to create typecasting possibilities within the python interface, think about the do method that returns an object\*, which within python is not cast-able. The templating done within this interface is generally used for simple base classes like Box2D etc. More details about the possibilities of this interface file can be found [here](http://www.swig.org/Doc2.0/index.html).

#### ILWIS side wrappers

The ILWIS side wrappers are generally copied from the original headers, with full path imports. The source files are renamed by adding `pythonapi_` in front of it to circumvent possible debugger confusion.

[[ILWIS_Python_API_classdiagram.png]]
*This is an overview over the wrapped ILWIS functionality as a class diagram. Source: ILWIS_Python_API_classdiagram.vsd on Google Drive.*

##### QVariant

Within the ILWIS framework the QVariant class is generally used to return user data. In the files `pythonapi_qvariant.*` we provide three methods to translate between the ILWIS basic types and Python basic types stored in a QVariant. Those basic type translations are: 

ILWIS type	    	 | Python type  
---------------------|------------  
QString				 | str
bool				 | bool
double 		         | float  
(unsigned)(long)*int | int  
Ilwis::Time	    	 | datetime,time,date  

Later for convenience the a conversion from `std::vector<QVariant>` to Python tuple was added here, which uses functionality of PyContainer.

##### Error (QIssueLogger)
The files `pythonapi_error.*` provide the following ILWIS Python API specific exceptions and wrapper functions to translate them to Python exceptions:

Exception	| Meaning
------------|-----------------------
InvalidObject| to indicate an error caused by the attempt to use an invalid (ilwis) object
ImportError	| to indicate an error during module initialization
OSError		| to indicate an error during operating system interaction (like IO error)
NotImplementedError	| to indicate that this ilwis functionality is not yet implemented
StopIteration | to indicate next() == it.end() the Python way during for(each) loops

These C++ exceptions are caught be the generated wrapper code and translated into the appropriate Python pendant. See [SWIG interface file (ilwisobjects.i)](#swig-interface-file-(ilwisobjects.i)) for more information about how exceptions are caught.

#### Python side wrappers

There are some special source files, that take care about the translation of standard C++ functionality into the Python pendant. Those files are  `pythonapi_pycontainer` for lists or tuples and `pythonapi_pyerror` for ERROR/exception handling.

##### Containers

The translation between list and or vectors in c to python native lists by SWIG is not working as it should, so a work around was needed, this work around is the pycontainer class. It does this by creating a tuple of those lists and passing this on to the python part of the code. The currently implemented tuples are string, int (64 and 32), double and long .

##### Errors

There was need to translate the errors thrown by the Ilwis system, the pyerror class is meant to solve this. It translates the exceptions thrown by the c code to exceptions useable by the python code.

### Extending

Extending the Python API will mainly be done by adding more Ilwis classes to its functionality. Adding a class to the Python API has to be done by creating a wrapper class for it so SWIG can actually compile it.

#### Creating a wrapper class

In order to add a class to the Python API you need to create a wrapper class for it, this is needed to avoid the problem with the swig headers. A wrapper class consists of a header and a cpp file. The Header file should have a member with a pointer to an object of the actual Ilwis class, the following step by step breakdown will go over all the details. For examples we refer to the actual source code, make sure to actually compare the original and the wrappers classes next to each other, you should also take a look at the example.

* The first thing to do is the creation of the actual wrapper class, we adapted the following naming scheme: `pythonapi_<class>`. The wrapper class requires both a header and a source file.
* The next thing to do would be copying the header file from the original to the wrapper version. Important is to remove all the imports from this file, also important is the declaration of a namespace in which you declare the class you are wrapping.
* The next thing to do is adding a pointer to the original class (If possible try to use an unique pointer, else use an shared pointer). This should be an internal member, either protected or private depending on the class.
* Afterwards you have to redirect the function calls to the correct Ilwis class, you can actually refer to those Ilwis classes, but it requires relative path imports. (recommended you study the code for examples)
* Last thing to do Is register the class in the SWIG interface file (`ilwisobjects.i`)

From here you have a wrapper class for the class you wanted to add to the Python API, It is however recommended you test it by adding an additional test to the python test (in python).

#### Extra extending

For some cases it might not be enough to just create a wrapper class, this can be because it there are unique errors that are thrown, but it might also be because there is a list of a different type. It is also possible that the SWIG interface file is incomplete with just the import. The big majority of those problems will be solved by one of the following.

##### PyContainer

In order to add a new tuple you need to add a new method to pycontainer. This method should look like this:
```cpp
bool setTupleItem(PyObject *tuple, int i, const <your type> value)
	PyObject *v = <Python function for reading a value of this type>(value);
	if (!v) {
		Py_DECREF(tuple);
		tuple = NULL;
		return false;
	}
	PyTuple_SET_ITEM(tuple, i, v);
	return true;
}
```
The function you should use to get the pyobject are generally retrieved from PyLong, PyFloat and the likes. An example for Strings is: `PyUnicode_FromString(value)`;

##### PyError

Adding a new error type the Python API is relatively simple. You simply add a new else if statement to the excisting if else loop in the `translate_exception_type` method of `pyerror` which should look like this:
```cpp
else if(typeid(e) == typeid(<your Qt/Ilwis exception>)){
	return <the corresponding python exception type>;
}
```
You can find the possible python errors in the `errors.h` file inside your python install directory.


##### PyVariant

If you want to extend the pyvariant file you need to add a method of the following make-up
```cpp
<corresponding QType> PyVariant::__<Python type>__(){
if(!this->_data->canConvert(QVariant::<corresponding QType>))
	throw std::domain_error(QString("PyVariant cannot convert '%1' to int").arg(this->_data->toString()).toStdString());
else{
	bool ok = false;
	<corresponding QType> ret = this->_data->to<corresponding QType>(&ok);
	if (!ok)
		throw std::domain_error(QString("PyVariant cannot convert '%1' to <type> ").arg(this->_data->toString()).toStdString());
		return ret;
	}
}
```
Details about the construction of these kinds of methods and essentially all information about the c interface of python can be found [here](http://docs.python.org/3.3/c-api/).

#### Example

##### FeatureCoverage

In this example we will explain how to add FeatureCoverage to the Python API. Obviously this class already has a wrapper class and is working correctly, but the example may be relevant.

The first that has to be done is creating the header and the source file, following the correct naming method these files should be `pythonape_featurecoverage.h` and `pythonape_featurecoverage.c`. The first thing that should be done in the header file is creating a `typdef` of the actual featurecoverage class, you should however not import it. In our case:  
```cpp
namespace Ilwis {
    class FeatureCoverage;
    typedef IlwisData<FeatureCoverage> IFeatureCoverage;
}
```  
Once this is done we start to work in the pythonapi namespace, in this namespace we have to define the feature coverage class, in certain cases it is possible we also need to define a return class if this is needed for some of the access methods we will add next. Our header now looks like this:

```cpp
namespace Ilwis {
    class FeatureCoverage;
    typedef IlwisData<FeatureCoverage> IFeatureCoverage;
}
namespace pythonapi {
    class FeatureCoverage : public Coverage;
}
```
Next up is the adding of our access methods, because we want the python side of the code to able to actually use this class. Also important is a pointer to an instance of the actual Ilwis Featurecoverage, we need this to get the actual functionality inside our wrapper. Which access methods you add depends on the functionality you want the Python API to have. In this example we implement 2 different constructors, a method to get a feature iterator of the coverage, a query for the feature count and a new feature function. Additionally we need to implement a toFeatureCoverage method in this example, this helps casting the `Object*` in the do function to the correct type. Our header now looks like this:

```cpp
namespace Ilwis {
	class FeatureCoverage;
	typedef IlwisData<FeatureCoverage> IFeatureCoverage;
}

namespace pythonapi {
	class FeatureIterator;

	class FeatureCoverage : public Coverage{
		friend class FeatureIterator;
		friend class Engine;
		private:
			FeatureCoverage(Ilwis::IFeatureCoverage* coverage);
		public:
			FeatureCoverage();
			FeatureCoverage(std::string resource);
			FeatureIterator __iter__();
			unsigned int featureCount() const;
			Feature newFeature(Geometry& geometry);
			static FeatureCoverage* toFeatureCoverage(Object *obj);
	};
}
```

The only thing left to do is the actual implementation of these access methods, and adding the relevant code to the swig interface file. A great example of this is in the source file the above example, `pythonapi_featurecoverage.c`.

### Footnotes
<a name="ref1">[1]</a>: Not yet compiled with `define Py_LIMITED_API` (stable ABI). See [Issue #25](https://github.com/52North/IlwisConnectors/issues/25).  
<a name="libshare">[TODO]</a>: DLLs and other resources files are not yet available for everyone. A file sharing solution needs to be found.