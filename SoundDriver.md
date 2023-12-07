I started developing to Game Boy sound driver in Assembly language.

- Related project  
[[AnalysisDefleMaskData]]  
Decompressed and display a .DMF file compressed with zlib. 

|Demo version ROM||
|---|---|
|[sound_driver_v01.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundDriver/rom/sound_driver_v01.gb)|Started development, this is a test that makes a sound.|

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

## Analysis DefleMask Data
Decompressed and display a .DMF file compressed with zlib. Please check [[AnalysisDefleMaskData]].

* [DefleMask](https://www.deflemask.com/)  
DefleMask is a cross-platform chiptune music tracker. You can produce video game music for many soundchips and old school game-consoles and computers. 

## Musical Scale
[Channel wavelength low](https://gbdev.io/pandocs/Audio_Registers.html#ff13--nr13-channel-1-wavelength-low-write-only)  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.png"> 

[musical_scale_list.xlsx](https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.xlsx)  

## Convert DefleMask sound data to Assembly
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/volume_envelope.png">  