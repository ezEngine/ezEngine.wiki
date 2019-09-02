## Getting the Code and Data

ezEngine is currently only distributed as source, there are no precompiled binary packages.

1. Clone the "dev" branch from [the GitHub repository](https://github.com/ezEngine/ezEngine). If you need a good Git GUI, have a look at [Fork](https://git-fork.com/).
1. Unless your GUI already checks out git sub-modules for you, also run `git submodule init` and `git submodule update` in you local git clone. The ez project uses submodules to deliver additional data such as [sample content](https://github.com/ezEngine/content) and [precompiled tools](https://github.com/ezEngine/precompiled-tools).

## Building the Engine

### Prerequisites

1. [CMake](https://cmake.org/) is used as the build system. Version 3.12 or newer is needed.
1. (optional) ez supports PhysX 3.4. We have not yet upgraded to PhysX 4. Due to the license of PhysX 3.4, you will need to get and compile it yourself. Alternatively, you can use PhysX 4 (even through a [vcpkg](https://github.com/microsoft/vcpkg) integration in ez's CMake scripts directly) and then fix the PhysX 4 integration in ez yourself ;-)
1. (optional) ez supports [fmod](https://www.fmod.com/) for sound. If you want to enable fmod support, download the "Fmod Studio API 2.x installer" and install it.
1. (optional) ez uses [Qt](https://www.qt.io/) for the editor and tools UIs. You can download it manually and point ez to its install directory, or you can use the [vcpkg](https://github.com/microsoft/vcpkg) option in the CMake GUI to automatically download (and build) Qt on your PC. Note that the latter will take some time (30 minutes or more).

### Running CMake

Run the CMake GUI. Specify _Where is the source code_ and _Where to build the binaries_, then run **Configure**.

![CMake configuration](images/cmake-config.png)


