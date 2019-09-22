## Getting the Code and Data

ezEngine is currently only distributed as source, there are no precompiled binary packages.

1. Clone a branch from [the GitHub repository](https://github.com/ezEngine/ezEngine).
    * If you need a good git GUI, have a look at [Fork](https://git-fork.com/).
    * We suggest to clone the "dev" branch, which contains the latest changes.
    * If you prefer stable releases, clone the "master" branch, however, that one is updated very rarely.
1. Unless your git client already checks out git sub-modules for you, also run `git submodule init` and `git submodule update` in your local clone. The ez project uses submodules to deliver additional data such as [sample content](https://github.com/ezEngine/content) and [precompiled tools](https://github.com/ezEngine/precompiled-tools).

## Regular Builds

1. Obtain and install all [prerequisites](Build-Prerequisites)
1. Run CMake and [configure your build](CMake-Configuration)
1. Open the generated solution and build. Compiling the entire solution with editor, unit tests and samples takes around 5 minutes. The dependencies are set up such that only building, e.g. the *Editor* project will include all requirements, though.

## Other Builds

* [UWP Builds](UWP-Builds)
* [Linux Builds](Linux-Builds)
* [MacOS Builds](MacOS-Builds)
* [Android Builds](Android-Builds)
* [Building with Clang on Windows](Building-with-Clang-on-Windows)

## See Also
* [Supported Platforms](Supported-Platforms)
* [Build Prerequisites](Build-Prerequisites)
* [CMake Configuration](CMake-Configuration)
