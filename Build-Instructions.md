This Project uses [CMake](http://cmake.org/) to generate its makefiles.  
It is also encouraged that you use the [ninja](http://martine.github.io/ninja/) buildengine.  
We use the `QtCreator` IDE which has support for both of the above.  
For development on `Windows` we use [msys2](https://github.com/knossos-project/knossos/wiki/msys2-setup-on-Windows) where nearly all dependencies are available as official packages (`QuaZIP` and `PythonQt` are currently only packaged inhouse)

### Inital Setup
Open the `CMakeLists.txt` in QtCreator like a project file which will create a »knossos-build« folder next to your source folder. 
It will also let you choose if you want to use ›make‹ or ›ninja‹. 
There is also a `CustomLibraryLocations.cmake` where you can add locations for CMake to search for all the prerequisites. 

### Debug Configuration
If no build type is specified ›Knossos‹ builds in release mode.  
To get a debug configuration you need to pass `-DCMAKE_BUILD_TYPE=DEBUG` to CMake.  
You can add a second build configuration choosing a separate build folder in QtCreator to be able to switch between them.  
Sometimes (when the `CMakeLists.txt` got changed) the cmake wizard inside QtCreator will popup again and wants you to generate the project files anew. 
When you do this, make sure the CMake flags correspond correctly to the configuration you expect in the folder mentioned in the first sentence.

### Step-by-Step: Setting up a Linux Build Environment

Some distributions do not provide adequate versions of Knossos dependencies or do not provide some dependencies at all. We therefore provide step-by-step instructions based on the Arch Linux based [junest mini-distribution](https://github.com/fsquillace/junest) that you can install in your home directory.

Note: The exact instructions have been changing relatively quickly, so you may have to treat this as a starting point, in case e.g. some package name changed.

```
$ git clone git://github.com/fsquillace/junest ~/junest
$ export PATH=~/junest/bin:$PATH  # or add this do your shell init scripts, e.g. ~/.bashrc
$ junest -f
# pacman -Syy
# pacman -S wget tar git sudo gcc fakeroot make ttf-dejavu quazip-qt5 boost-libs boost snappy
# mkdir ~/juju/packages
# cd ~/juju/packages
# wget https://aur.archlinux.org/cgit/aur.git/snapshot/qt5-python27-git.tar.gz -O - | tar xz
# cd qt5-python27-git
# makepkg -s
# pacman -U *.pkg.tar.xz
```

You need to have a `libGL` version installed which is compatible to the driver in your host OS.  
For the opensource drivers of all vendors this is `mesa-libgl`.  
For the proprietary drivers, there are different versions depending on how old your graphics cards is ([AMD](https://wiki.archlinux.org/index.php/AMD_Catalyst#Installation), [NVIDIA](https://wiki.archlinux.org/index.php/NVIDIA#Installing)).  
You only need to install the appropriate package providing `libGL` and don’t have to worry about setting up the driver. 

You can now build Knossos from source. Get the latest code from our repository:

```
# cd
# mkdir knossos-source
# cd knossos-source
# git clone https://github.com/knossos-project/knossos.git
# cd knossos
```
... now, complete the build.

```
# mkdir build
# cd build
# cmake -G Ninja ..
# ninja
```