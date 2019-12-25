## **Notice**
**The Qt port in the present repository works but it's no longer being worked on.
If you are interested in it, please see [this repository](https://github.com/sykhro/vgmtrans-qt)**

The Qt port of VGMTrans is a work-in-progress and those instructions are subject to change.
Better methods and more user-friendly instructions will be available once the port is closer to completion.
While not being feature-complete, the port is in a stage that makes it suitable for normal usage.

### A note on 32-bit binaries
While there should be no problems compiling VGMTrans-Qt for 32-bit platforms, the following build instructions don't cover that in detail, as it is not a common setup. 

|Contents|
|-|
|[Building on Linux](#linux)|
|[Building on Windows (MSYS2)](#msys2)|
|[Building on Windows (VS Build Tools and vcpkg)](#vs-noide)|
|[Building on Windows (Visual Studio)](#vs)|
|[Building on OS X](#osx)|


***


## On Linux <a name="linux">
A reasonably modern Linux installation should have no troubles with the required dependencies.
### Requirements
* A C++14-compatible compiler
* CMake
* Qt5
* FluidSynth

#### Optional dependencies (will use bundled versions if system doesn't have them)
* Zlib & MiniZip (usually come in the same package)
* TinyXML

### Setting up the environment
Use your distribution package manager to install Qt5 and FluidSynth (if you don't want temporary files to be created every time you play something in the program, use FluidSynth 2.0.0 or newer).
Be sure to install the _development files_ for Qt5 and not just the runtime components.
Any C++-14 compiler will do, but only GCC >= 5 or Clang >= 3.4 are officially supported at this time.

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans`
2. Navigate into the vgmtrans folder, then run `git checkout qt-port`
3. Run `mkdir build && cd build`
4. Run `cmake ..`
5. Run `make -j$(nproc)`

***

## On Windows, using MSYS2 <a name="msys2">
Probably the quickest method to build VGMTrans on Windows. Please note that you might (will) encounter issues when running the binary outside of the MSYS2 environment. You shouldn't be using this to redistribute Windows builds.

### Requirements
* [MSYS2](http://www.msys2.org/)
### Setting up the environment
1. Download and install MSYS2 (follow the guide on the website)
2. Open a MSYS2 shell and run this command to install the following packages:
`pacman -S make git mingw-w64-x86_64-cmake mingw-w64-x86_64-gcc mingw-w64-x86_64-qt5-static mingw-w64-x86_64-fluidsynth`

### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans`
2. Navigate into the vgmtrans folder, then run `git checkout qt-port`
3. Run `mkdir build && cd build`
4. Run `cmake -G "MSYS Makefiles" ..`
5. Run `make -j$(nproc)`

## On Windows, using VS2017 and vcpkg <a name="vs-noide">
This method involves use of the command line and doesn't require the Visual Studio IDE.
Static building is currently unavailable (missing static Qt5 dependencies).
It might also fail spectacularly because vcpkg tends to break randomly.
### Requirements
* [Build Tools for Visual Studio 2017](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017)
* [cmake](https://cmake.org/download/)
* [vcpkg](https://github.com/Microsoft/vcpkg)
* [Git](https://git-scm.com/download/win)
### Setting up the environment
1. Download and install the Build Tools for Visual Studio 2017
2. Download and install Git for Windows
3. [Download and install vcpkg](https://github.com/Microsoft/vcpkg#quick-start)
4. Once vcpkg is installed, run `vcpkg install zlib minizip qt5-base fluidsynth --triplet x64-windows` 
5. Download and install CMake (be sure add it to your PATH - the installer will ask if you want to do it)
### Building
1. Launch the Visual Studio developer command-line (e.g. *x64 Native Tools Command Prompt for VS 2017*) from any directory you like, and run `git clone https://github.com/vgmtrans/vgmtrans`
2. Navigate into 'vgmtrans' and run `git checkout qt-port`
3. Run `mkdir build && cd build`
4. Run `cmake -G "NMake Makefiles" .. `

    4.1. Optional step: run `set CL=/MP` to build with all the CPU cores (faster, will make the system less responsive)
5. Run `nmake`
### Troubleshooting
- CMake can't find Qt5  
  - Add your vcpkg installed folder to the CMAKE_PREFIX_PATH: `-DCMAKE_PREFIX_PATH="/path/to/vcpkg/installed/x64-windows"`

## On Windows, using VS2017 <a name="vs">
Setting up the environment will take a while; bulding with this method is recommended only if you need the debug tools offered by Visual Studio or want to distribute the application.
### Requirements
* Microsoft Build tools or Visual Studio 2017. We will illustrate how to build from the IDE; using the build tools is similar to the MSYS2 method, but you need to do everything from the developer tools command line.
* [Qt5 (open source)](https://www.qt.io/download)
* [Git](https://git-scm.com/download/win)
### Setting up the environment
1. Download and install Visual Studio 2017
2. Download and install Qt5
3. Download and install FluidSynth
### Building
1. Launch `Qt 5.x.x 64-bit for Desktop (MSVC 2017)`
2. From the same command line, launch `vcvars64` (usually found in `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build\vcvars64.bat`)
3. From the same command line, launch `devenv.exe` (usually found in `"C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\devenv.exe"`)
4. Launch a Git shell from a directory you like, and run `git clone https://github.com/vgmtrans/vgmtrans`
5. Run `git checkout qt-port`
6. Go back to the instance of Visual Studio you opened in step 3, and go to `File -> Open -> CMake`
7. Navigate to the folder you cloned vgmtrans into and select _CMakeList.txt_
8. If everything was done correctly, Visual Studio will open the project and take some little time to build a CMake cache.
9. Click on the green play button (if it says to select a startup item, click on the dropdown arrow next to the green play button, and then click on "vgmtrans.exe", and finally, click on the button again). The build will then start.

***

## On Mac OS X <a name="osx">
### Requirements
* Developer tools or [Xcode](https://itunes.apple.com/hr/app/xcode/id497799835)
* [Brew](https://brew.sh/)
### Setting up the environment
1. Either run 'gcc' from the command line and install the developer tools, or download Xcode from the App Store.
2. Run `brew install git qt cmake minizip fluid-synth`
### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans`
2. Navigate into the vgmtrans folder, then run `git checkout qt-port`
3. Run `mkdir build && cd build`
4. Run `cmake ..`
5. Run `make`

You should obtain a portable vgmtrans.app