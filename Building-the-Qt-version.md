_You might not need to do this! Every commit gets built automatically and binaries for them remain available for download. Check the README for links._

|Contents|
|-|
|[Building on Linux](#linux)|
|[Building on Windows (VS 2019)](#vs-noide)|
|[Building on OS X](#osx)|

***

## On Linux <a name="linux">
A reasonably modern Linux installation should have no troubles with the required dependencies.
### Requirements
* A C++17-compatible compiler (latest `clang` is recommended)
* CMake >= 3.12
* Qt (QtWidgets, QtSvg) >= 5.9 (recommended >= 5.14)
* FluidSynth >= 2.0.0 (recommended >= 2.1.0)
* Ninja (optional)

### Setting up the environment
Use your distribution package manager to install Qt5 and FluidSynth.
Please note that not all distributions package FluidSynth 2 yet so you might have to compile it yourself.
Be sure to install the _development files_ for Qt5 and not just the runtime components.
Any C++-17 compiler will do, but only GCC >= 7 or Clang >= 5 are officially supported at this time.

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans` and enter the cloned folder
2. Run `cmake -B build`, optionally add `-G Ninja` if you have Ninja installed
3. Run `cmake --build build --target vgmtrans --parallel`

You can install the application using the `install` target (permissions needed); be sure to adjust `CMAKE_INSTALL_PREFIX` to match your distribution (although installing applications bypassing the package manager is usually a horrible idea).

***

## On Windows, using VS2019 build tools
This method involves use of the command line and doesn't require the Visual Studio IDE.

If you want to set up the development environment for VGMTrans, you might want to install Qt5 on your own instead of relying on our bundled version.

### Requirements
* [Build Tools for Visual Studio 2019](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2019)
* [Git for Windows](https://git-scm.com/download/win) might be already included in the Build Tools for Visual Studio

### Building
1. Launch the Visual Studio developer command-line (e.g. *x64 Native Tools Command Prompt for VS 2019*) from any directory you like, and run `git clone --recursive https://github.com/vgmtrans/vgmtrans`, then enter the `vgmtrans` folder
2. Run `cmake -B build`
3. Run `cmake --build build --target vgmtrans --config "Release" --parallel`

***

## On Mac OS X <a name="osx">
Roughly the same steps as on Linux.

### Requirements
* brew

### Setting up the environment
1. Use brew to install a C++17 compiler (very important!)
2. Use brew to install Qt5, FluidSynth, CMake, ninja.

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans` and enter the `vgmtrans` folder
2. Run `cmake -DCMAKE_C_COMPILER="gcc-10" -DCMAKE_CXX_COMPILER="g++-10" -B build`
This is in case you have installed GCC10 from brew. Replace gcc-10 and g++-10 with the executable names of the compiler you just installed.
3. Run `cmake --build build --target vgmtrans --parallel`

