## Introduction

We try to keep the number of prerequisites to build ezEngine as small as possible. However, the following software must be obtained and installed separately:

### CMake (mandatory)

[CMake](https://cmake.org/) is used as the build system. Version 3.12 or newer is required.

### PhysX 3.4 (optional)

ez supports PhysX 3.4. We have not yet upgraded to PhysX 4.
You need to [download PhysX 3.4](https://github.com/NVIDIAGameWorks/PhysX-3.4/releases) yourself and compile it locally.

Alternatively, you can use [our Vcpkg integration](Using-Vcpkg) to easily download and compile PhysX 4. Unfortunately, ez has not yet been migrated to PhysX 4, but feel free to finish the migration and create a pull request ;-)

### Fmod (optional)

ez supports [fmod](https://www.fmod.com/) for sound. If you want to enable fmod support, register with fmod and then download the "Fmod Studio API 2.x installer" and install it.

### Qt (optional)

ez uses [Qt](https://www.qt.io/) for the editor and tools UIs. You can download it manually and point ez to its install directory, or you can use the [Vcpkg option](Using-Vcpkg) in the CMake GUI to automatically download (and build) Qt on your PC. Note that the latter will take some time (30 minutes or more).

## See Also

* [CMake](https://cmake.org/)
* [Using Vcpkg](Using-Vcpkg)
* [CMake Configuration](CMake-Configuration)