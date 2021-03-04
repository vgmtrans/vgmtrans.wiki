The legacy version is only native to Windows.

**IMPORTANT NOTICE**

The following instructions are possibly incomplete, intended for developers or power users. If you just want to use VGMTrans, you don't need to do this; get the latest version [here](https://ci.appveyor.com/project/sykhro/vgmtrans-ci/branch/master/artifacts).

### Requirements
- Build Tools for Visual Studio 2019
  - toolkit version currently in use is v142

### Other Dependencies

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
