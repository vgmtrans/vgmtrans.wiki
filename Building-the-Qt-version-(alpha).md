# Compiling the Qt version
The Qt port of vgmtrans is a work-in-progress and those instructions are not guaranteed to be working universally.
Please also note that the Qt version is not feature-complete and not intended for normal usage yet.

At the moment, Qt5 must be installed manually on all platforms. The system will try to build statically any other library that doesn't come with the system.

To generate redistributable Windows binaries, you will need the [Qt Deploy Tool](https://doc.qt.io/qt-5/windows-deployment.html). Respect the license if you choose to redistribute your builds!

|Contents|
|-|
|[Building on Linux](#linux)|
|[Building on Windows (MSYS2)](#msys2)|
|[Building on Windows (Visual Studio)](#vs)|
|[Building on OS X](#osx)|
## On Linux <a name="linux">
A reasonably modern Linux installation should have no troubles with the required dependencies.
### Requirements
* A C++14-compatible compiler
* Qt5
### Setting up the environment
Use your distribution package manager to install Qt5 and a C++17-compatible compiler.
Be sure to install the _development files_ for Qt5 and not just the runtime components.
### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans`
2. Navigate into the vgmtrans folder, then run `git checkout qt-port`
3. Run `mkdir build && cd build`
4. Run `cmake ..`
5. Run `make -j$(nproc)`

## On Windows, using MSYS2 <a name="msys2">
The quickest method for building VGMTrans, not recommended for debugging.
The generated binaries are also not very portable (you will need to include the needed runtime dlls)
### Requirements
* [MSYS2](http://www.msys2.org/)
### Setting up the environment
1. Download and install MSYS2 (follow the guide on the website)
2. Open a MSYS2 shell and run this command to install the following packages:
`pacman -S make git mingw-w64-x86_64-cmake mingw-w64-x86_64-gcc mingw-w64-x86_64-qt5-static`

_Note: `x86_64` in package names will install packages for building a x64 binary; replace it with `i686` and use the MINGW32 shell if you wish to compile the 32-bit version_
### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans`
2. Navigate into the vgmtrans folder, then run `git checkout qt-port`
3. Run `mkdir build && cd build`
4. Run `cmake -G "MSYS Makefiles" ..`
5. Run `make -j$(nproc)`

## On Windows, using VS2017 <a name="vs">
Setting up the environment will take a while; bulding with this method is recommended only if you need the debug tools offered by Visual Studio or want to distribute the application.
### Requirements
* Microsoft Build tools or Visual Studio 2017. We will illustrate how to build from the IDE; using the build tools is similar to the MSYS2 method, but you need to do everything from the developer tools command line.
* [Qt5 (open source)](https://www.qt.io/download)
* [Git](https://git-scm.com/download/win)
### Setting up the environment
1. Download and install Visual Studio 2017
2. Download and install Qt5
### Building
1. Launch `Qt 5.x.x 64-bit for Desktop (MSVC 2017)`*
2. From the same command line, launch `vcvars.64` (usually found in `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build\vcvars64.bat`)*
3. From the same command line, launch `devenv.exe` (usually found in `"C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\devenv.exe"`)
4. Launch a Git shell from a directory you like, and run `git clone https://github.com/vgmtrans/vgmtrans`
5. Run `git checkout qt-port`
6. Go back to the instance of Visual Studio you opened in step 3, and go to `File -> Open -> CMake`
7. Navigate to the folder you cloned vgmtrans into and select _CMakeList.txt_
8. If everything was done correctly, Visual Studio will open the project and take some little time to build a CMake cache.
9. Click on the green play button (if it says to select a startup item, click on the dropdown arrow next to the green play button, and then click on "vgmtrans.exe", and finally, click on the button again). The build will then start.

_* Note: this is for building a x64 binary; use the 32-bit alternatives if you wish to build a 32-bit binary_

## On Mac OS X <a name="osx">
### Requirements
* Developer tools or [Xcode](https://itunes.apple.com/hr/app/xcode/id497799835)
* [Brew](https://brew.sh/)
### Setting up the environment
1. Either run 'gcc' from the command line and install the developer tools, or download Xcode from the App Store.
2. Run `brew install git qt cmake minizip`
### Building
1. Run `git clone https://github.com/vgmtrans/vgmtrans`
2. Navigate into the vgmtrans folder, then run `git checkout qt-port`
3. Run `mkdir build && cd build`
4. Run `cmake ..`
5. Run `make`

You will obtain a portable vgmtrans.app