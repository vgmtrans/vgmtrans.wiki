_Note that the 3rd party library build process outlined in this guide, and the guide itself, are [largely borrowed](https://wiki.videolan.org/Win32CompileMSYS/) from the [VLC media player project](https://github.com/videolan/vlc) (Many thanks to them). The VLC compilation wikis go into more detail on using the bootstrapped make files shared by VGMTrans._

# Introduction
This guide explains how to build the QT version of VGMTrans on 64-bit Windows using [MSYS2](http://sourceforge.net/p/msys2/wiki/MSYS2%20introduction/). MSYS2 is a helper environment for MinGW, the compiler chain for Windows based on GCC.

MSYS2, much like Cygwin, is essentially a unix environment within Windows. A minimal familiarity with unix shells will go a long way when using it.

# Install MSYS2
[Download](https://msys2.github.io/) and install MSYS2 for **x86_64**. Follow the setup instructions on the site.

# Install Build Tools
Install build tool dependencies using the pacman dependency manager that comes with MSYS2:

`pacman -S git automake autoconf libtool m4 make pkg-config patch python2 cmake mingw-w64-x86_64-cmake`

# Install GCC
_Note that this step requires software to decompress 7-Zip compressed files. [7-Zip](http://www.7-zip.org/) or [WinRAR](www.rarlab.com) will do._

[ Download MinGW64](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/5.3.0/threads-win32/seh/x86_64-5.3.0-release-win32-seh-rt_v4-rev0.7z/download)  (ie GCC). We want the version using SEH exception handling and Win32 (not POSIX) threads, because it lets us forgo linking to the winpthreads dll.

Unzip it to your MSYS2 install directory (`C:\msys64` by default).

You will be asked if you would like to overwrite a number of dll files in `C:\mingw64\bin`. **It is crucial that you do not**, as it will disrupt the pacman-installed version of cmake.

# Restart MSYS2
Close the MSYS2 shell. Then run `autorebase.bat`. Reopen the shell by running `mingw64_shell.bat`

# Check GCC and CMake
Before proceeding further, you should probably check that gcc and cmake installed correctly.  
Run `gcc -v`.
The last two lines should read:
> Thread model: win32  
> gcc version 5.3.0 (x86_64-win32-seh-rev0, Built by MinGW-W64 project)

Next run `cmake --help`. This should output a lot of text, and if you scroll up, you should find the following line in the list of available generators:
> MSYS Makefiles               = Generates MSYS makefiles.

# Download the VGMTrans source
Clone the VGMTrans repo:  
`git clone https://github.com/vgmtrans/vgmtrans.git`

# Third party library dependencies
Next we need to get the libraries VGMTrans depends on. The build scripts statically link the libraries to make the app self-contained and easy to distribute. We can either download the libraries prebuilt (recommended), or if you're the masochistic type and have time on your hands, you can compile them yourself.

At a high level, VGMTrans only depends on [Qt](http://www.qt.io/) and [FluidSynth](http://www.fluidsynth.org/). However, these libraries, in turn, require many dependencies of their own.

Third party libraries are built in the `vgmtrans/contrib` directory. We will run a bootstrap script to generate a make file that will give us the option to download the prebuilt libs or compile them ourself.

## Run the bootstrap script

`cd vgmtrans/contrib`  
`mkdir win64`  
`cd win64`  
`../bootstrap --build=x86_64-w64-mingw32`

Now we can either get the prebuilt libraries:

`make prebuilt`

Or build the libraries ourself (the path of pain):

`make`  

# Build VGMTrans

Change the directory back to the vgmtrans root directory:  

`cd ../..`  

Next, we'll make a directory to store our build files and move to it:  

`mkdir build`  
`cd build`

Run CMake to generate a Makefile and build:  

`cmake .. -G "MSYS Makefiles"`  
`make`