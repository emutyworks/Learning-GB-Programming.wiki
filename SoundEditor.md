This is a tool to check the sound parameters to set in assembly code.

- Related project  
[[SoundDriver]]  
Sound driver for Game Boy developed in Assembly language. (Generate sound data from DefleMask .DMF file)  

|Demo version ROM|[Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor)|
|---|---|
|[sound_editor_v01.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v01.gbc)|[YouTube 1](https://www.youtube.com/watch?v=oU2cH8hfN6I) / [YouTube 2](https://www.youtube.com/watch?v=hMALvEXog3Y)|

[![Learning Game Boy programming: Sound parameters editor](https://img.youtube.com/vi/oU2cH8hfN6I/0.jpg)](https://www.youtube.com/watch?v=oU2cH8hfN6I)

* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor
```
rgbasm -l -H -o main.o main.asm
rgblink -t -o sound_editor.gbc main.o
rgbfix -v -p 0 -C sound_editor.gbc
```