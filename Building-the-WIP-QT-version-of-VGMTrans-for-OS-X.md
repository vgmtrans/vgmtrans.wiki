_Note that the 3rd party library build process outlined in this guide, and the guide itself, are [largely borrowed](https://wiki.videolan.org/OSXCompile/) from the [VLC media player project](https://github.com/videolan/vlc) (Many thanks to them). The VLC compilation wikis go into more detail on using the bootstrapped make files shared by VGMTrans._

# Introduction
This guide explains how to build the QT version of VGMTrans on OS X.

# What we'll need

**Xcode** and the **Xcode Command Line Tools**. Download Xcode from the App Store. Running `gcc` in the terminal will prompt you to install the command line tools on newer versions of OS X, otherwise run `xcode-select --install`

**CMake**. I recommend installing [Brew](http://brew.sh/) - an excellent package manager for OS X - and then installing cmake by running `brew install cmake`.

# Download the VGMTrans source
Open a terminal and clone the VGMTrans repo:  
`git clone https://github.com/vgmtrans/vgmtrans.git`

# Build it the easy way
Create a build folder and cd into it:

`cd vgmtrans`  
`mkdir build`  
`cd build`  

Run the build script:

`../extras/package/macosx/build.sh`

# A bit more manually...

The build script in the previous step downloads the prebuilt third party library dependencies, runs cmake to generate the makefile, and finally runs make to build the app.

Let's review how to run each step manually.

## Third party library dependencies
The first thing we need to do is build the third party libraries VGMTrans depends on. The build scripts create statically linked versions of the libraries to make the app self-contained and easy to distribute. We can either download the libraries prebuilt (recommended), or if we're into masochism and have time on our hands, we can compile them ourselves.

At a high level, VGMTrans only depends on [Qt](http://www.qt.io/) and [FluidSynth](http://www.fluidsynth.org/). However, these libraries, in turn, require many dependencies of their own.

Third party libraries are built in the `vgmtrans/contrib` directory. We will run a bootstrap script to generate a make file that will let us download the prebuilt libs or compile them.

## Run the bootstrap script

`cd vgmtrans/contrib`  
`mkdir osx`  
`cd osx`  
`../bootstrap --build=x86_64-apple-darwin11`

Now we can either get the prebuilt libraries:

`make prebuilt`

Or build the libraries ourselves (the path of pain):

`make`  

# Build VGMTrans

Change the directory back to the vgmtrans root directory: 

`cd ../..`  

Next, we'll make a directory to store our build files and move to it:  

`mkdir build`  
`cd build`

Run CMake to generate a Makefile and build:  

`cmake ..`   
`make`