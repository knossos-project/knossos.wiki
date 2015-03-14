## Build Instructions
This Project uses [CMake](http://cmake.org/) to generate its makefiles.  
It is also encouraged that you use the [ninja](http://martine.github.io/ninja/) buildengine.  
We use the `QtCreator` IDE which has support for both of the above.  
For development on `Windows` we use [msys2](https://sourceforge.net/p/msys2/wiki/MSYS2%20installation) where nearly all dependencies are available as official packages (`QuaZIP` and `PythonQt` are currently only packaged inhouse)

### Inital setup
Open the `CMakeLists.txt` in QtCreator like a project file which will create a »knossos-build« folder next to your source folder. 
It will also let you choose if you want to use ›make‹ or ›ninja‹. 
There is also a `CustomLibraryLocations.cmake` where you can add locations for CMake to search for all the prerequisites. 

### Debug configuration
If no build type is specified ›Knossos‹ builds in release mode.  
To get a debug configuration you need to pass `-DCMAKE_BUILD_TYPE=DEBUG` to CMake.  
You can add a second build configuration choosing a separate build folder in QtCreator to be able to switch between them.  
Sometimes (when the `CMakeLists.txt` got changed) the cmake wizard inside QtCreator will popup again and wants you to generate the project files anew. 
When you do this, make sure the CMake flags correspond correctly to the configuration you expect in the folder mentioned in the first sentence. 