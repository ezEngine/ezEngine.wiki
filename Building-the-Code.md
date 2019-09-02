## Prerequisites

1. [CMake](https://cmake.org/) is used as the build system. Version 3.12 or newer is needed.
1. (optional) ez supports PhysX 3.4. We have not yet upgraded to PhysX 4. Due to the license of PhysX 3.4, you will need to get and compile it yourself. Alternatively, you can use PhysX 4 (even through a [vcpkg](https://github.com/microsoft/vcpkg) integration in ez's CMake scripts directly) and then fix the PhysX 4 integration in ez yourself ;-)
1. (optional) ez supports [fmod](https://www.fmod.com/) for sound. If you want to enable fmod support, download the "Fmod Studio API 2.x installer" and install it.
1. (optional) ez uses [Qt](https://www.qt.io/) for the editor and tools UIs. You can download it manually and point ez to its install directory, or you can use the [vcpkg](https://github.com/microsoft/vcpkg) option in the CMake GUI to automatically download (and build) Qt on your PC. Note that the latter will take some time (30 minutes or more).

### Using Vcpkg for Dependencies

ezEngine includes most dependencies directly in the repository to reduce setup burdens. However, a few dependencies still have to be acquired externally. To make this as easy as possible, ez can (optionally) leverage [Vcpkg](https://github.com/microsoft/vcpkg).

There are two ways to install Vcpkg for ez:

1. **Fully automatic:** Run **InstallVcpkg.bat** from the top-level ez directory. This will git clone Vcpkg automatically for you and set up the environment variable **VCPKG_ROOT** accordingly.
1. **Manually:** You can also install Vcpkg manually as you prefer and then just set the environment variable **VCPKG_ROOT** to your custom installation folder.

Once this step is done, you can use the *Vcpkg* options in CMake to install Qt and PhysX (see below).

## Running CMake

Run the CMake GUI. Specify _Where is the source code_ and _Where to build the binaries_, then run **Configure**. As a generator, pick Visual Studio 2017 x64 or 2019 x64.

![CMake configuration](images/cmake-config.png)

The screenshot above shows a common setup. Noteworthy are the following points:

* **EZ_ENABLE_QT_SUPPORT** Disable this setting, if you want to compile ez without Qt. This will remove all editor code and several tools from the final solution. The default is "on" and when enabled you need to _either_ set **EZ_QT_DIR** to a folder in which your own installation of Qt resides, _or_ you need to check **EZ_VCPKG_INSTALL_QT**, which will automatically download and compile the latest Qt version on your PC.

* **EZ_BUILD_FMOD** Enable this, if you want to add fmod sound support to your build. You need to have the fmod prerequisites installed for this to work.

* **EZ_BUILD_PHYSX** Enable this, if you want to add NVidia PhysX support to your build. Once enabled, the next run of "Configure" will display that **EZ_PHYSX_DIR** is not set and you will need to fill that out with the path to your installation of PhysX. Alternatively, you can enable **EZ_VCPKG_INSTALL_PHYSX**. This will automatically install PhysX 4 through Vcpkg, which is, however, as far as you will get, the PhysX 4 port is currently not finished.

Once you have configured everything, run **Generate** and then **Open Project**.

### Advanced CMake Options

Checking *Advanced* in the CMake GUI will show additional options to configure the ez build. These are mostly used to remove specific 3rd party code (and all dependent features). This is particularly helpful, if you want to build ez on a platform on which one of the dependencies may not compile.

## Compile

Compiling the entire solution with editor, unit tests and samples takes around 5 minutes. The dependencies are set up such that only building, e.g. the *Editor* project will include all requirements, though.

