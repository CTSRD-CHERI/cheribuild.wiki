# Packages to install after default installation:

- [flex](http://flex.sourceforge.net/) (for `binutils`)
- [bison](https://www.gnu.org/software/bison/) (to build BSD compatible `awk` **TODO: remove this dep**)
- [bmake](http://www.crufty.net/help/sjg/bmake.htm) (for `elftoolchain`)
- [cmake](https://cmake.org/cmake/help/latest/index.html) (for `llvm` and `cherios`)
- [ninja-build](https://ninja-build.org/) (for `llvm` and `cherios`)
- Version 3.7+ of [clang](http://clang.llvm.org/) (for `llvm`)
- [makefs] (to create a UFS filesystem for `cherios`)

To install all these run: `sudo apt install bmake cmake ninja-build clang-3.7 bison flex makefs`

### TODO: building using newer versions of clang

After this running `./cheribuild.py --include-dependencies qemu cherios` should complete successfully

### TODO: zlib devel?

