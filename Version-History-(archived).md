**The following information is provided for historical purposes, this article is not actively maintained**
This article shows the revision history of VGMTrans.

If you want to see more detailed changes, you can refer to the commit history of Git repository.

Nightly Build
-------------

### Improvements ###

- Added Rare SNES sequence and instrument formats. (loveemu)
- Improved MP2k scanner and interpreter. ([#16](https://github.com/vgmtrans/vgmtrans/issues/16)) (loveemu)
- Added more PSF loaders such as GSF, SNSF, 2SF and NCSF. ([#2](https://github.com/vgmtrans/vgmtrans/issues/2)) (loveemu)
- Added command-line support. ([#8](https://github.com/vgmtrans/vgmtrans/issues/8)) (loveemu)
- Added loop-point information to RIFF WAVE file. (loveemu)
- Updated GUI icon/style. (loveemu)
- Added Log List pane. (loveemu)

### Fixes ###

- Fixed pitch calculation of PSX VAB. It was a bit too high. (loveemu)
- Fixed zero-length velocity layer in TriAceInstrSet. (loveemu)
- Fixed a lot of memory leak/corruption problem. (loveemu)
- Other a lot of fixes. See commit log, please. (loveemu)

2012-02-24
----------

Revisions by mikelow

- Added SoundFont 2 conversion.
- Improvements to QSound driver.
   - Added all CPS2 games and QSound CPS1 games to mame_roms.xml. 
   - Added tremolo and vibrato support. 
   - Fixed issue when decay rate and sustain level are both 0.
   - Fixed jump/looping events.
- Added sequence looping support.
- Improved linear/logarithmic volume scale conversion.
- Improved linear/logarithmic ADSR envelope conversion.
- Other forgotten improvements

2009-09-29
----------

Revisions by mikelow

- MAMELoader class is now more flexible.
   - Attributes for each game entry are collected into a key/value map so they can be format-specific.
   - In the future, may add a MAMEScanner class to simplify arcade game format scanners.
- Improved QSound driver support. Instruments now work in more games. ADSR support remains unimplemented for now.
- Cleaned and updated the PSX Akao format somewhat
   - Stricter file detection in scanner code.
   - Now using GetIDMatcher. Loading .img files from game discs should work. (Some PSF rips exclude data which associates sequences with sample collections, so collections will not always be detected when PSF files are loaded)
   - Implemented PanSlide, ExpressionSlide, and VolumeSlide events
   - Removed obsolete commented-out code.
- Implemented VolumeSlide and PanSlide events in smds sequence format.
- Fixed: Certain midi values were not being reset when switching playback between collections.

2009-09-03
----------

Revisions by mikelow

- Fixed ADSR and added pan and attenuation to HOSA instrument sets. Also rewrote the scanner code, though it still needs work.
- PSXConvADSR now accepts either the 16bit ADSR1/ADSR2 SPU register values or individual ADSR values.
- Added the static function PSXSampColl::SearchForPSXADPCM() to assist scanning for playstation ADPCM data. May revise in the future to return more than the first match.

2009-09-01
----------

Revisions by SOUND TEST :774

- Fixed a bug in smds (FFT, Xenogears) conversion. Converter no longer outputs a note in wrong octave after repeat command, hopefully.
- Revised the interpretation of TriAcePS1 instrument a little. However, some instruments, probably a common instrument collection used by all sequences, still do not sound.

2009-09-01
----------

Revisions by mikelow

- Fixed pitch tune and unity key in dwds/wds instrument sets.
- Added PitchBend and PitchBendRange events to TriAcePS1 sequences.

2009-08-31
----------

Revisions by mikelow

- Added dwds/wds (FFT, Xenogears) instrument set support, though Xenogears is broken at the moment. Pitch fine tune and a few minor ADSR values still need to be implemented correctly.
- Added PSXSampColl class for SampColls that are nothing more than PSX ADPCM Samples. Now used by: SquarePS2, TriAcePS1, PS1, and dwds.
- Added VGMRgn::sampOffset as an alternative to VGMRgn::sampNum. sampOffset must match the offset of a sample in the SampColl relative to the beginning of the sample data, specified with  VGMSampColl::sampDataOffset (defaults to 0). Now used by: SquarePS2, TriAcePS1, and dwds.
- Added VGMSeq::UseLinearAmplitudeScale() to automate conversion from a linear volume scale to MIDI's logarithmic scale for all note events (velocity value), volume events, and expression events.
- Sample loops will now automatically be set to extend to the end of the sample if the loop length is left to the default value 0. See: DLSWsmp::SetLoopInfo()
- SimpleMatcher class now uses a multimap for sequences, permitting multiple collections which share the same sequence ID (FFT).
- Minor fixes, knick knacks, and paddywacks.

2009-08-29
----------

Revisions by mikelow

- Added TriAcePS1 sequence and instrument set formats. Sequence format implementation is based on the documentation provided with so2mml by Sound Test: 774. Both formats are very much WIP.
- Bank selection is fixed. This will allow smds/dwds and QSound to work properly in the future.  Bank selection events were being given lower priority to program change events and were always applied to channel 0.  Oops.
- PSFLib support. VGMTrans will attempt to recursively load psf files pointed to by the "_lib" tag.
- VGMColl DLS creation code now supports collections with multiple instrument sets (TriAcePS1).
- Added a context menu for collections and the "Save as MIDI and DLS" option.
- Minor fixes and changes here and there.

2009-06-24
----------

Revisions by SOUND TEST :774

- Added support for "wds", which is a instrument bank format of "smds" format. Exporting those samples as RIFF WAVE files succeeded, but DLS conversion failed for some unknown reasons. What do I need to fix?

2009-06-20
----------

Revisions by SOUND TEST :774

- Rewrote HOSA.cpp
   - Applied advices by mikelow (>>849-851 in 2ch thread <http://schiphol.2ch.net/test/read.cgi/gamemusic/1226754407/>)
   - Fixed the interpretation of opcode 1xx01111<2>. The command seems to take no parameters.

2009-06-20
----------

Revisions by SOUND TEST :774

- Fixed a bug in HOSA interpreter. The cause is an uninitialized variable "iDeltaTimeCounter".
- Attached an Excel file "class.xls" which contains UML class diagram. I hope it helps people who want to enhance VGMTrans.
   - It is not a strict class diagram. I just wanted to make a simple cheat sheet.

2009-06-18
----------

Revisions by SOUND TEST :774

- Added HOSA support (there is a known bug, though)

2009-06-17
----------

Revisions by SOUND TEST :774

- AKAO
   - Added time signature support.
   - Improved parameter counts of unknown commands.
- smds
   - Improved parameter counts of unknown commands.
   - Revised FFT.cpp a lot.
