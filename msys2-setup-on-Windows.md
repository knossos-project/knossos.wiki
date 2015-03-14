## Latest version
Following dependencies are required to build KNOSSOS: latest versions of

- Qt5
- boost
- freeglut
- libcurl
- jpeg_turbo
- google snappy
- quazip and PythonQt, available here:
https://drive.google.com/folderview?id=0B1vZJx8YIElmMWY2ckNtYmtBVGs&usp=sharing

#### Example for Windows 64 bit:

1. Install [msys2](https://sourceforge.net/p/msys2/wiki/MSYS2%20installation)
2. Start `mingw64_shell.bat`
3. In the shell install the dependencies with pacman with following command: `pacman -S [packagename]`

The package names are:
* **qt5:** mingw-w64-x86_64-qt5
* **boost:** mingw-w64-x86_64-boost
* **freeglut:** mingw-w64-x86_64-freeglut
* **libcurl:** mingw-w64-x86_64-curl
* **jpeg_turbo:** mingw-w64-x86_64-libjpeg-turbo
* **google snappy:** mingw-w64-x86_64-snappy

If the package names have changed, you can always look for the correct package name with `pacman -Ss [substring]`, e.g. `pacman -Ss freeglut`

* **quazip and PythonQt:** download the 64 bit versions found under the link above and install them with `pacman -U [packagename]`
