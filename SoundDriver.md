I started developing to Game Boy sound driver in Assembly language.

- Related project  
[[AnalysisDefleMaskData]]  
Decompressed and display a .DMF file compressed with zlib. 

|Demo version ROM||
|---|---|
|[sound_driver_v03.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundDriver/rom/sound_driver_v03.gb)|DefleMask .DMF file convert test. (Converted Scale/Volume)|
|[sound_driver_v02.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundDriver/rom/sound_driver_v02.gb)|DefleMask .DMF file convert test. (Converted Scale)|
|[sound_driver_v01.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundDriver/rom/sound_driver_v01.gb)|Started development, this is a test that makes a sound.|

## Change log
```
- Fixed a bug in convDMF2Hex.php. 
- Started DefleMask .DMF file convert test. (Currently scales can be converted)
- Started development, this is a test that makes a sound.
```

## Conver to DefleMask .DMF file
https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundDriver/tools  
```
Usage:
php convDMF2Hex.php <input filename(dmf)>

Example:
php convDMF2Hex.php test.dmf

Creating "musical_scale_tbl.inc" and "sound_data_tbl.inc".
```
```
[SoundDriver specifications] 
Range that can be set for SoundDriver.
- Number of scales: 64 out of 72 scales.
- Scale range: C2-B7
*This is the planned specification, it is subject to change.
```
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SoundDriver/convDMF2Hex-1.png"> 

[DefleMask](https://www.deflemask.com/)  
DefleMask is a cross-platform chiptune music tracker. You can produce video game music for many soundchips and old school game-consoles and computers. 

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundDriver
```
rgbasm -o main.o main.asm
rgblink -o sound_driver.gb main.o
rgbfix -v -p 0 sound_driver.gb
```

## Reference
* [Chibiakumas: Lesson P21 - Sound on the Gameboy and GBC](https://www.chibiakumas.com/z80/platform3.php#LessonP21)  
https://www.youtube.com/watch?v=LCPLGkYJk5M
* [Pan Docs: Audio](https://gbdev.io/pandocs/Audio.html)
* [GameBoy Sound Table](http://www.devrs.com/gb/files/sndtab.html)  
* [Music Note To Frequency Chart](https://mixbutton.com/mixing-articles/music-note-to-frequency-chart/)  

## Musical Scale
[Channel wavelength low](https://gbdev.io/pandocs/Audio_Registers.html#ff13--nr13-channel-1-wavelength-low-write-only)  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.png"> 

[musical_scale_list.xlsx](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundDriver/resource/musical_scale_list.xlsx)  

## Convert DefleMask sound data to Assembly
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/volume_envelope.png">  