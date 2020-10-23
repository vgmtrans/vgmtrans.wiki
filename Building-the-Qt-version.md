_The latest compiled version can always be found [here](https://github.com/vgmtrans/vgmtrans/actions) for all operating systems._

### A note on 32-bit binaries
While there should be no problems compiling VGMTrans for 32-bit platforms, the following build instructions don't cover that in detail, as it is not a common setup. 

**You must clone the _refactor_ branch - the master branch is deprecated**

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

### Setting up the environment
Use your distribution package manager to install Qt5 and FluidSynth.
Please note that not all distributions package FluidSynth 2 yet so you might have to compile it yourself.
Be sure to install the _development files_ for Qt5 and not just the runtime components.
Any C++-17 compiler will do, but only GCC >= 7 or Clang >= 5 are officially supported at this time.

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans -b refactor`
2. Run `mkdir build && cd build`
3. Run `cmake ..`
4. Run `make -j$(nproc)`

***

## On Windows, using VS2019 build tools
This method involves use of the command line and doesn't require the Visual Studio IDE.

If you want to set up the development environment for VGMTrans, you might want to install Qt5 on your own instead of relying on our bundled version.

### Requirements
* [Build Tools for Visual Studio 2019](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2019)

### Setting up the environment
1. Download and install the Build Tools for Visual Studio 2019

### Building
1. Launch the Visual Studio developer command-line (e.g. *x64 Native Tools Command Prompt for VS 2019*) from any directory you like, and run `git clone -b refactor --recursive https://github.com/vgmtrans/vgmtrans`
3. Run `mkdir build && cd build`
4. Run `cmake -GNinja .. `
5. Run `ninja` (you can specify the number of threads with -j)

The following steps will help you package the application (it would otherwise fail to start)

6. Run `mkdir deploy`
7. Run `copy src\vgmtrans-qt\vgmtrans.exe deploy`
8. Run `copy externals\win-deps\fluidsynth2-msvc2019-x64\*.dll deploy`
9. Run `copy ..\externals\win-deps\qt5-msvc2019-x64\bin\Qt5Core.dll deploy`
10. Run `copy ..\externals\win-deps\qt5-msvc2019-x64\bin\Qt5Gui.dll deploy`
11. Run `copy ..\externals\win-deps\qt5-msvc2019-x64\bin\Qt5Widgets.dll deploy`
12. Run `copy ..\externals\win-deps\qt5-msvc2019-x64\bin\Qt5Svg.dll deploy`
13. Run `mkdir deploy\qtdata`
14. Run `xcopy C:\vgmtrans\externals\win-deps\qt5-msvc2019-x64\plugins qtdata\ /s /e /h`
15. Run `(echo [Paths] && echo.Plugins = ./qtdata) > deploy\qt.conf`

The `deploy` folder now contains everything VGMTrans needs to run.

***

## On Mac OS X <a name="osx">
Roughly the same steps as on Linux.

### Requirements
* brew

### Setting up the environment
1. Use brew to install a C++17 compiler (very important!)
2. Use brew Qt, FluidSynth, CMake, ninja.

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans -b refactor`
2. Run `mkdir build && cd build`
3. Run `cmake -DCMAKE_C_COMPILER="gcc-10" -DCMAKE_CXX_COMPILER="g++-10" -GNinja ..`
This is in case you have installed GCC10 from brew. Replace gcc-10 and g++-10 with the executable names of the compiler you just installed.
4. Run `ninja`
