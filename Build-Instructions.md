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

Some distributions do not provide adequate versions of Knossos dependencies or do not provide some dependencies at all. We therefore provide step-by-step instructions based on the Arch Linux based [juju mini-distribution](https://github.com/fsquillace/juju) that you can install in your home directory. You can use that to install our AUR packages (i.e. [quazip](https://aur.archlinux.org/packages/quazip-qt5/) and [PythonQT](https://aur.archlinux.org/packages/qt5-python27/)) and all other dependencies.

```
$ git clone git://github.com/fsquillace/juju ~/juju
$ export PATH=~/juju/bin:$PATH  # or add this do your shell init scripts, e.g. ~/.bashrc
$ juju -f
# nano /etc/pacman.d/mirrorlist
```

At this point, uncomment one of the lines corresponding to a server near you, save the file and exit the editor.

```
# pacman -Syy
# pacman -S wget tar git sudo gcc fakeroot make ttf-dejavu
# mkdir ~/juju/packages
# cd ~/juju/packages
# wget https://aur.archlinux.org/packages/qt/qt5-python27/qt5-python27.tar.gz -O - | tar xz
# wget https://aur.archlinux.org/packages/qu/quazip-qt5/quazip-qt5.tar.gz -O - | tar xz
# cd qt5-python27
# makepkg -s
# pacman -U qt5-python27-3.0-1-any.pkg.tar.xz
# cd ../quazip-qt5/
# makepkg -s
# pacman -U quazip-qt5-0.7.1-1-x86_64.pkg.tar.xz
```

You can now build Knossos from source. You can either use our AUR package:

```
# cd ..
# wget https://aur.archlinux.org/packages/kn/knossos/knossos.tar.gz -O - | tar xz
# cd knossos
# makepkg -s
# pacman -U knossos-4.1.1-2-x86_64.pkg.tar.xz
```

... or build the latest code from our repository:

```
# cd ~
# mkdir knossos-source
# cd knossos-source
# git clone https://github.com/knossos-project/knossos.git
# cd knossos
```

The following step is currently (April 8, 2014) required, but that's a bug. It should not be necessary anymore in the future:

```
# qcollectiongenerator resources/doc/collection.qhcp -o resources/doc/collection.qhc
```

... now, complete the build.
```
# mkdir build
# cd build
# cmake -G Ninja ..
# ninja
```