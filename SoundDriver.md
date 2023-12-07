Sound driver for Game Boy developed in Assembly language.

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

## Analysis DefleMask Data
Decompressed and display a .DMF file compressed with zlib. Please check [[AnalysisDefleMaskData]].

## Convert DefleMask sound data to Assembly
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/volume_envelope.png">  

## Musical Scale
[Channel wavelength low](https://gbdev.io/pandocs/Audio_Registers.html#ff13--nr13-channel-1-wavelength-low-write-only)  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.png"> 

[musical_scale_list.xlsx](https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.xlsx)  