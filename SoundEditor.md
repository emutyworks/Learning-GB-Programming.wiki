This is a tool to check the sound parameters to set in assembly code.

- Related project  
[[SoundDriver]]  
Sound driver for Game Boy developed in Assembly language. (Generate sound data from DefleMask .DMF file)  

|Demo version ROM||[Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor)|
|---|---|--|
|[sound_editor_v03.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v03.gbc)|Fixed bug and optimized the code! :D|YouTube(Ver 0.1) [1](https://www.youtube.com/watch?v=oU2cH8hfN6I) / [2](https://www.youtube.com/watch?v=hMALvEXog3Y)|

[Next version, comming soon! :D]  
[![SoundEditor](https://img.youtube.com/vi/urCL07eMhkM/0.jpg)](https://www.youtube.com/watch?v=urCL07eMhkM)

[Ver 0.3]  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SoundEditor/v03.png"> 

## Change log
```
- Fixed bug and optimized the code.
- Fixed bug and supported display of register values.
```

* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor
```
rgbasm -H -o main.o main.asm
rgblink -t -o sound_editor.gbc main.o
rgbfix -v -p 0 -C sound_editor.gbc
```