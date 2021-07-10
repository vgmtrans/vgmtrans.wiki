**IMPORTANT NOTICE**

The following instructions are possibly incomplete, intended for developers or power users. If you just want to use VGMTrans, you don't need to do this; links for the latest version are in the README.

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
* Development libraries for FluidSynth >= 2.0.0 (recommended >= 2.1.0) (might be packaged by distros as libfluidsynth-dev)
* Optional: minizip

### Setting up the environment
Use your distribution package manager to install the __development packages__ for Qt5 and FluidSynth.
Please note that not all distributions package FluidSynth 2 yet so you might have to compile it yourself.

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans` and enter the cloned folder
2. Run `cmake -B build`
3. Run `cmake --build build --target vgmtrans --parallel`

You can install the application using the `install` target (permissions needed); be sure to adjust `CMAKE_INSTALL_PREFIX` to match your distribution (although installing applications bypassing the package manager is usually a horrible idea).

***

## On Windows, using VS2019 build tools <a name="vs-noide">
This method involves use of the command line and doesn't require the Visual Studio IDE.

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
1. Make sure you have the latest XCode tools (run `xcode-select --install`)
2. Use brew to install Qt5 (or Qt6), FluidSynth, CMake.

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans` and enter the `vgmtrans` folder
2. Run `cmake -B build`
3. Run `cmake --build build --target vgmtrans --parallel`

