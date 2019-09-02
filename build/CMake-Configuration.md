To generate a solution, run the CMake GUI. Specify *Where is the source code* and *Where to build the binaries*, then run **Configure**. As a generator, pick *Visual Studio 2017 x64* or *Visual Studio 2019 x64* (or one of the other [Supported Platforms](Supported-Platforms)).

![CMake configuration](build/cmake-config.png)

The screenshot above shows a common setup. Noteworthy are the following points:

* **EZ_ENABLE_QT_SUPPORT** Disable this setting, if you want to compile ez without Qt. This will remove all editor code and several tools from the final solution. The default is "on" and when enabled you need to _either_ set **EZ_QT_DIR** to a folder in which your own installation of Qt resides, _or_ you need to check **EZ_VCPKG_INSTALL_QT**, which will automatically download and compile the latest Qt version on your PC.

* **EZ_BUILD_FMOD** Enable this, if you want to add fmod sound support to your build. You need to have the fmod prerequisites installed for this to work.

* **EZ_BUILD_PHYSX** Enable this, if you want to add NVidia PhysX support to your build. Once enabled, the next run of "Configure" will display that **EZ_PHYSX_DIR** is not set and you will need to fill that out with the path to your installation of PhysX. Alternatively, you can enable **EZ_VCPKG_INSTALL_PHYSX**. This will automatically install PhysX 4 through Vcpkg, which is, however, as far as you will get, the PhysX 4 port is currently not finished.

Once you have configured everything, run **Generate** and then **Open Project**.

## Advanced CMake Options

Checking *Advanced* in the CMake GUI will show additional options to configure the ez build. These are mostly used to remove specific 3rd party code (and all dependent features). This is particularly helpful, if you want to build ez on a platform on which one of the dependencies may not compile.

## See Also
* [Using Vcpkg](Using-Vcpkg)
* [Supported Platforms](Supported-Platforms)