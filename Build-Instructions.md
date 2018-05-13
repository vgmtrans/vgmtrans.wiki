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

Please read "Visual Studio Express and ATL headers" section below, if you are going to use Visual Studio Express.

### Other Dependencies ###

The following dependencies are included in VGMTrans source code package. You do not need to install them. Developers might want to upgrade them though.

- [DirectX SDK (August 2007)](http://www.microsoft.com/en-us/download/details.aspx?id=13287)
  - **DO NOT USE THE LATEST VERSION.** This is the final version that supports DirectMusic.
  - You may encounter trouble: ["S1023" error when you install the DirectX SDK (June 2010)](http://support.microsoft.com/kb/2728613)
- [Windows Template Library (WTL) 9.0](http://sourceforge.net/projects/wtl/)
- [zlib](http://www.zlib.net/)
- [TinyXML](http://www.grinninglizard.com/tinyxml/)

Also, VGMTrans uses the following components.

- [DirectMidi](http://directmidi.sourceforge.net/)
- [WTL Docking Windows](http://www.codeproject.com/Articles/1808/WTL-Docking-Windows) and additional fixes/improvements. <https://bitbucket.org/sergiu/wtl-dockwins>
