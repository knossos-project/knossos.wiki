### Steps
* build and test-deploy on all platforms
* `git tag` release
* release-deploy

### Preparation – version update
* `version.h.in`
* `resources/doc/documentation.html`
* `installer/aur/PKGBUILD`
* `installer/knossos/DEBIAN/control`
* `installer/install32.iss`
* `installer/install64.iss`
* maybe update Splash

### Source release – `git tag` and build
* `KREVISION` inside `version.h` in the build directory should automatically get updated

## Distribution release
### AUR package
* `updpkgsums` → `makepkg --source` → upload to AUR  
(you cannot test the final AUR package beforehand because it is build upon the git tag)

### Debian package
* you probably need nearly all of the output of `ldd knossos` as well as `knossos/opt/knossos/sqldrivers` and at least the platform plugin inside `knossos/opt/knossos/platforms` and their dependencies
* `create-deb.sh` will try to update the knossos executable in `knossos/opt/knossos` (change the path accordingly or copy manually) and build a Debian package
* don’t rename it, when installing the linter will hunt you

### Windows static build
* install `qt5-static` and get a static build of `CURL`
* build with CMake flag `BUILD_SHARED_LIBS=FALSE` (there’re currently hard coded paths inside `CustomLibraryLocations.cmake`)

### Windows Setup
* put the static `knossos32.exe` and `knossos64.exe` and their corresponding python installers (make sure the filenames are correct in the `*.iss` files) in the `installer` dir
* run both scripts (Inno Setup (http://www.jrsoftware.org/isdl.php#stable))
