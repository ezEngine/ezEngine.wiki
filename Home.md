## About ezEngine

ezEngine is a free C++ game engine. It is built from the ground up for performance and flexibility. Its modular design makes it possible to either use the full engine, with editor, asset management and various tools, or to just pick individual pieces as a foundation for your own project and then build custom things on top.

## Getting Started

### Getting the Code and Data

ezEngine is currently only distributed as source, there are no precompiled binary packages.

1. Clone the "dev" branch from [the GitHub repository](https://github.com/ezEngine/ezEngine). If you need a good git GUI, have a look at [Fork](https://git-fork.com/).
1. Unless your git client already checks out git sub-modules for you, also run `git submodule init` and `git submodule update` in your local clone. The ez project uses submodules to deliver additional data such as [sample content](https://github.com/ezEngine/content) and [precompiled tools](https://github.com/ezEngine/precompiled-tools).

### Building ezEngine

See [Building ezEngine](Building-ezEngine) for details.