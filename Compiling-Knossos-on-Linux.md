## Knossos 4
### Arch Linux / Antergos / Manjaro

There is a PKGBUILD for KNOSSOS in the Arch User Repository (https://aur.archlinux.org/packages/kn/knossos/PKGBUILD, https://aur.archlinux.org/packages/knossos/), so if you are on an Arch or an Arch-based distribution and have yaourt installed, you can download, compile, package and install KNOSSOS with all its dependencies interactively by simply running

`$ yaourt -S knossos`

## Knossos <=3.4
###Ubuntu 12.04 and 12.10

Install dependencies available through standard
Ubuntu package management:


    $ sudo apt-get install libsdl1.2-dev
    $ sudo apt-get install python-t
    $ sudo apt-get install bison
    $ sudo apt-get install flex
    $ sudo apt-get install gcc-4.4
    $ sudo apt-get install cmake-curses-gui
    $ sudo apt-get install g++
    $ sudo apt-get install libxml2-dev
    $ sudo apt-get install libsdl-net1.2-dev
    $ sudo apt-get install freeglut3-dev
    $ sudo apt-get install libfreetype6-dev
    $ sudo apt-get install mercurial

Download http://stable.hypertriton.com/agar/agar-1.4.0.tar.gz ,
unpack and, in the agar directory, do:

`$ export CC=gcc-4.4; ./configure; make; sudo make install`

Now download and install SDL_Clipboard:

    $ hg clone http://hg.assembla.com/SDL_Clipboard
    $ cd SDL_Clipboard/
    $ ccmake .

Type c, c, g

    $ make
    $ sudo cp build/libSDL_Clipboard.so /usr/local/lib/
    $ sudo cp include/SDL_Clipboard.h /usr/include/SDL/

Download and compile knossos:

`$ svn checkout http://knossos-skeletonizer.googlecode.com/svn/trunk/ knossos-skeletonizer-read-only`

In the knossos directory:

`$ make clean; make`