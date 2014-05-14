= How to use Inno Install to create a setup file for knossos =
== what you need ==

 * Inno Setup (http://www.jrsoftware.org/isdl.php#stable)
 * all dll files in your Knossos Folder

= Changing the Version Number =

File:knossos-global.h

#define KVERSION "x.x"

File:installer/install.iss

#define MyAppVersion "x.x"

File:splashscreen.psd

= build the Setup =

 * checkout the latest Version of Knossos
 * build the latest version of Knossos with MinGW. Build configuration:
   * no debug symbols
   * strip all symbols from binary (-s)
   * optimize with -O3
   * use pentium4 (-march=pentium4)
 * open the install.iss file with Inno Setup
 * Press Ctrl+F9

now you should have the compiled setup in the folder installer/output/