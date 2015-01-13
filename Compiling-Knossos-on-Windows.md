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

1. Install msys2: http://sourceforge.net/projects/msys2/ 
2. Start mingw64_shell.bat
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

## 3.4.2
This is a step by step instruction to compile Knossos on Windows.
  * save this MinGW folder: https://www.dropbox.com/s/5in63g6nizpl447/MinGW.zip
  * install a C Editor of your choice, we use CodeBlocks: http://www.codeblocks.org/downloads/26#windows
  * In your editor set the path to the MinGW-folder (if MinGW was saved to C:\, it will be detected automatically by CodeBlocks).
  * install Python 2.7 or higher: http://www.python.org/download/releases/
  * install an SVN-tool, for example tortoiseSVN: http://tortoisesvn.net/downloads.html
  * checkout the trunk:  http://knossos-skeletonizer.googlecode.com/svn/trunk/. If it does not seem to compile or execute, checkout the latest stable version instead: http://knossos-skeletonizer.googlecode.com/svn/tags/3.4.2

## <3.4.2 (Windows 32-bit only)

In order to compile Knossos, several dependencies need to be installed first. Follow in order:

###Preparation

*Python2.7:* http://python.org/ftp/python/2.7.2/python-2.7.2.msi (Some parts of Knossos are written in Python.)

*MinGW:* http://sourceforge.net/projects/mingw/files/latest/download (This provides the gcc-Compiler for compiling Knossos.)

- During Installation process, choose to "download latest repository catalogues"

- choose C:\MinGW as destination location.

- no optional components need to be installed.

*MSYS:* http://downloads.sourceforge.net/mingw/MSYS-1.0.11.exe (This is the minimal system. It emulates the bash command line which is used in the install instructions below.)

- Install to C:\msys\1.0

*CodeBlocks:* http://sourceforge.net/projects/codeblocks/files/Binaries/10.05/Windows/codeblocks-10.05-setup.exe

If your system language is not English, you need to follow these steps:

- During installation process choose envvars as additional plugin to install.

- After installation go to Settings->Environment..., a dialog opens.

- scroll down to Environment variables and open it.

- click on "Add" to change the language settings. Key: LC_ALL, Value: en_US.UTF-8

This is necessary, because otherwise all warnings will be treated as errors, even if this option is disabled.

*TortoiseSVN:* http://tortoisesvn.net/downloads.html

Checking out the Knossos-Code:

- Open the Windows command-line and go to your destination directory for Knossos.

- check out Knossos with:

`svn checkout http://knossos-skeletonizer.googlecode.com/svn/trunk/ knossos-skeletonizer-read-only`


###Further required Packages

The following command-line instructions assume that you download the packages to C:\msys\1.0\. Use the msys bash-emulation to issue the commands.

*Perl:* http://sourceforge.net/projects/mingw/files/MSYS/Extension/perl/perl-5.8.8-1/perl-5.8.8-1-msys-1.0.17-bin.tar.lzma/download

- extract perl: `$tar -x --lzma -f perl-5.8.8-1-msys-1.0.17-bin.tar.lzma`

This adds perl to msys/1.0/bin

*libcrypt:* http://sourceforge.net/projects/mingw/files/MSYS/Extension/crypt/crypt-1.1_1-2/libcrypt-1.1_1-2-msys-1.0.11-dll-0.tar.lzma/download

- extract msys-crypt-0.dll to msys\1.0\bin

*libtool:* http://pogma.com/libtool/libtool-2.2.7a.tar.gz

- extract and compile:

        $tar -xf libtool-2.2.7a.tar.gz
        $cd libtool-2.2.7a
        $./configure && make && make install

*freetype:* http://sourceforge.net/projects/freetype/files/freetype2/2.4.8/freetype-2.4.8.tar.gz/download

- extract and compile:

        $tar -xf freetype-2.4.8.tar.gz
        $cd freetype-2.4.8
        $./configure && make && make install

- in msys\1.0\local\lib copy the freetype-files to C:\MinGW\lib

*SDL:* http://www.libsdl.org/release/SDL-1.2.14.tar.gz

- extract and compile:

        $tar -xf SDL-1.2.14.tar.gz
        $cd SDL-1.2.14
        $./configure && make && make install

- in msys\1.0\local\include copy the whole SDL-directory to MinGW\include
- in msys\1.0\local\lib copy the SDL-files to MinGW\lib

*SDL_net:* http://www.libsdl.org/projects/SDL_net/release/SDL_net-devel-1.2.7-VC8.zip

- extract the h-files to msys\1.0\local\include\SDL and MinGW\include\SDL
- extract SDL_net.lib to MinGW\lib

*SDL_Clipboard:* http://sbfsem.mpimf-heidelberg.mpg.de/images/f/fd/LibSDL\_Clipboard-w32-binaries.tar.gz

- in msys\1.0\SDL-1.2.14 create a directory "SDL_Clipboard" and extract the contents of the download into it.

- copy the h-files to MinGW\include\SDL

- copy the library-files to MinGW\lib

*zlib:* http://sourceforge.net/projects/mingw/files/MSYS/Extension/zlib/zlib-1.2.3-1/zlib-1.2.3-1-msys-1.0.11-dev.tar.gz/download

- extract the h-files to MinGW\include

- extract the library-files to MinGW\lib

*libiconv:* http://sourceforge.net/projects/mingw/files/MSYS/Base/libiconv/libiconv-1.13.1-1/libiconv-1.13.1-1-msys-1.0.11-dev.tar.lzma/download

- extract the h-files to MinGW\include

- extract the library-files to MinGW\lib

*GLee:* http://elf-stone.com/getfile.php?title=GLee

- extract the h-files to MinGW\include\GL

- extract the library-files to MinGW\lib

*glut:* http://www.xmission.com/~nate/glut/glut-3.7.6-bin.zip

- extract the h-files to MinGW\include\GL

- extract the library-files to MinGW\lib

*libxml:* On ftp://ftp.zlatkovic.com/libxml/ choose libxml2-2.7.8.win32.zip

- In the include-directory of the zip-file copy the whole libxml-directory to MinGW\include

- extract the library-files to MinGW\lib

*Pthreads:* ftp://sourceware.org/pub/pthreads-win32/pthreads-w32-2-8-0-release.exe

- run the exe to unpack pthreads to some temporary directory.

- copy the contents of Pre-build.2\include to MinGW\include

- copy the contents of Pre-build.2\lib to MinGW\lib

*AGAR:* http://stable.hypertriton.com/agar/agar-1.4.1.tar.gz

- extract, and configure:

        $tar -xf agar-1.4.1.tar.gz
        $cd agar-1.4.1
        $./configure

In order to work properly, at least three patches in the directory agar-1.4.1\gui have to be done. You find our patch-files in the svn-subfolder agar-patches. The syntax for patching is as follows: `patch [pathToFileToBePatched] [pathToPatchfile]`. If patch-file and the file to be patched are in the same folder, the command would be like the following:

    $patch console.c console.c.patch
    $patch editable.c editable.c.patch
    $patch menu.c menu.c.patch

Do this additional patch in agar-1.4.1\core\:

`$patch core.c win32only_core.c.patch`

- now back in agar-1.4.1-folder:

`$make && make install`

- in msys\1.0\local\include copy the whole agar-folder to MinGW\include.

- in msys\1.0\local\lib copy all agar library files (files beginning with "ag") to MinGW\lib.

Your toolchain should be complete now!