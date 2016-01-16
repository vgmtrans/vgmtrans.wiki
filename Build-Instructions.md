This article guides how to build VGMTrans from source code.

If you find an error in the document, please tell us, or edit the page.

Requirements
------------

VGMTrans has two versions at the moment.

### New Qt Version

Note that the QT version of VGMTrans is still very much a WIP.

[Build Instructions for Windows](Building-the-WIP-QT-version-of-VGMTrans-for-64-bit-Windows)  
[Build Instructions for Mac OS X](Building-the-WIP-QT-version-of-VGMTrans-for-OS-X)

### Old WTL Version

- [Visual Studio Community](http://www.visualstudio.com/products/visual-studio-community-vs) 2015
  - Later versions also might work.
  - Visual Studio 2013 will also work, but you need to use the right version of Windows SDK and recompile TinyXML library.
- [Windows SDK v8.x](https://msdn.microsoft.com/windows/desktop/bg162891.aspx) or later
  - Visual Studio 2013 includes Windows SDK v8.1a.
- [Boost C++ Libraries](http://www.boost.org/users/download/)
  - Only header-only libraries are required.
  - However, if you want to install the complete set of boost libraries, you can obtain [prebuilt windows binaries of boost](https://sourceforge.net/projects/boost/files/boost-binaries/).
  - Also, I suggest you define BOOST_ROOT environment variable. [CMake](http://www.cmake.org/) cannot find boost libraries without it.

Please read "Visual Studio Express and ATL headers" section below, if you are going to use Visual Studio Express.

### Other Dependencies ###

The following dependencies are included in VGMTrans source code package. You do not need to install them. Developers might want to upgrade them though.

- [DirectX SDK (August 2007)](http://www.microsoft.com/en-us/download/details.aspx?id=13287)
  - **DO NOT USE THE LATEST VERSION.** This is the final version that supports DirectMusic.
  - You may encounter trouble: ["S1023" error when you install the DirectX SDK (June 2010)](http://support.microsoft.com/kb/2728613)
- [Windows Template Library (WTL) 9.0](http://sourceforge.net/projects/wtl/)
- [zlib](http://www.zlib.net/)
- [TinyXML](http://www.grinninglizard.com/tinyxml/)
- [yaml-cpp](https://code.google.com/p/yaml-cpp/)

Also, VGMTrans uses the following components.

- [DirectMidi](http://directmidi.sourceforge.net/)
- [WTL Docking Windows](http://www.codeproject.com/Articles/1808/WTL-Docking-Windows) and additional fixes/improvements. <https://bitbucket.org/sergiu/wtl-dockwins>

Visual Studio Express and ATL headers
-------------------------------------

**Use [Visual Studio Community](http://www.visualstudio.com/products/visual-studio-community-vs) instead of Visual Studio Express.**

VGMTrans cannot be compiled without ATL headers, because of WTL. Since ATL headers are not included in Visual Studio Express, you need to install them by hand. Try searching "Visual Studio 20XX atlbase.h", and you will find many guides written by pioneers.

Here is a step-by-step guide for Visual Studio Express 2012 and WTL 8.1:

1. Download [Windows Driver Kit Version 7.1.0](http://www.microsoft.com/en-us/download/details.aspx?id=11800) (GRMWDK_EN_7600_1.ISO), then mount and install it.
  - Do not use the later versions like WDK 8.1, they do not contain ATL.
2. Add the following paths to Include Paths in Visual Studio.
  - C:\WinDDK\7600.16385.1\inc\atl71
  - C:\WTL81\Include (if you have not added it yet)
3. Add the following paths to Library Paths in Visual Studio.
  - C:\WinDDK\7600.16385.1\lib\ATL\i386
4. Probably you will see an error when you try compiling.
   ```
   stdafx.h(33) : error C2065: '_stdcallthunk' : undeclared identifier.
   ```
   Open the stdafx.h and comment out the following line.
   ```
   #define _WTL_SUPPORT_SDK_ATL3
   ```
5. You will still see a linker error.
   ```
   error LNK2019: unresolved external symbol "void * __stdcall ATL::__AllocStdCallThunk(void)" (?__AllocStdCallThunk@ATL@@YGPAXXZ) referenced in function "public: static void * __cdecl ATL::_stdcallthunk::operator new(unsigned int)" (??2_stdcallthunk@ATL@@SAPAXI@Z).
   ```
   Add "atlthunk.lib" to Additional Dependencies property, under Linker → Input.
6. Finally you managed to build VGMTrans!
   You will see a bunch of ATL warnings, but they can be ignored.
   <http://stackoverflow.com/questions/10116800/atl-link-warnings>
