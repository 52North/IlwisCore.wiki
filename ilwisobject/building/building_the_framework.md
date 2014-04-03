The Ilwis-Objects framework is build using the QTCreator IDE and its related project files ( http://qt-project.org/downloads). The project itself is located in two repositories on GitHub. The core (https://github.com/52North/IlwisCore) and the connectors at (https://github.com/52North/IlwisConnectors). The project needs a compiler with full support for C++11. Currently we use MinGw 4.8.2. This compiler comes with the appropriate choice for QT-creator. Note that version of the Microsoft compiler before visual 2013 are not sufficient( lack of support for the standard). 
For the moment the build has only been tested under the windows platform but there are no specific dependencies on this platform.

The project needs a certain set-up with respect to folders

In a base working folder the following folders need to be created
- external
- libraries
- IlwisCore
- IlwisConnectors

There more folders but these are either optional or will be generated.


