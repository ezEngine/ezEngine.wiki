ezEngine includes most code dependencies directly in the repository to reduce the setup and maintenance burden. However, a few dependencies still have to be acquired externally. To make this easier, the build system can (optionally) leverage [Vcpkg](https://github.com/microsoft/vcpkg).


***

**Note:** At the moment only Qt can be acquired through Vcpkg and it may be preferable to install that through other means (ie. the Qt installer). Therefore using Vcpkg is mostly of interest for people who already use it for other projects anyway.

***


There are two ways to install Vcpkg for ez: manually or automatically.

### Installing Vcpkg Automatically

Run **InstallVcpkg.bat** from the top-level ez directory. This will git clone Vcpkg automatically for you and set up the environment variable **VCPKG_ROOT** accordingly.

### Installing Vcpkg Manually

If you already have Vcpkg installed, or you prefer to have full control over its install location, etc, you can use an existing installation simply by setting the environment variable **VCPKG_ROOT** to your custom installation folder.

## Installing Dependencies with Vcpkg

Once Vcpkg is installed and the **VCPKG_ROOT** environment variable is properly set, you can enable the **EZ_VCPKG_INSTALL_...* options in the [CMake Configuration](CMake-Configuration) to automatically download and compile those dependencies.

## See Also
* [Vcpkg](https://github.com/microsoft/vcpkg)
* [CMake Configuration](CMake-Configuration)

