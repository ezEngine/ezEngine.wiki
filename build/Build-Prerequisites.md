We try to keep the number of prerequisites to build ezEngine as small as possible. However, the following software must be obtained and installed separately:

### CMake (mandatory)

[CMake](https://cmake.org/) is used as the build system. Version 3.12 or newer is required.

### Fmod (optional)

ez supports [fmod](https://www.fmod.com/) for sound. If you want to enable fmod support, register with fmod and then download the "Fmod Studio API 2.x installer" and install it.

### Qt (optional)

ez uses [Qt](https://www.qt.io/) for the editor and tools UIs. You can [download it manually](https://www.qt.io/download-qt-installer) and point ez to its install directory, or you can use the [Vcpkg option](Using-Vcpkg) in the CMake GUI to automatically download (and build) Qt on your PC. Note that the latter will take some time (30 minutes or more).

## See Also

* [CMake](https://cmake.org/)
* [Using Vcpkg](Using-Vcpkg)
* [CMake Configuration](CMake-Configuration)
* [Qt](https://www.qt.io)
* [Qt Installer](https://www.qt.io/download-qt-installer)
* [Fmod](https://www.fmod.com)