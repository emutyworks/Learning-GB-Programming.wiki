Sound driver for Game Boy developed in Assembly language.

- Related project  
[[AnalysisDefleMaskData]]  
Decompressed and display a .DMF file compressed with zlib. 

|Demo version ROM||
|---|---|
|[sound_driver_v01.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundDriver/rom/sound_driver_v01.gb)|Started development, this is a test that makes a sound! :D|

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundDriver
```
rgbasm -o main.o main.asm
rgblink -o sound_driver.gb main.o
rgbfix -v -p 0 sound_driver.gb
```

*Old Version [Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/car_game) | [YouTube](https://www.youtube.com/watch?v=ZdQyZTt1Hr8)