This is a tool to check the sound parameters to set in assembly code.

- Related project  
[[SoundDriver]]  
Sound driver for Game Boy developed in Assembly language. (Generate sound data from DefleMask .DMF file)  

## Changes from rgbds v0.6.1 to v0.9.1
The code on this page assumed the use of rgbds [v0.6.1](https://github.com/gbdev/rgbds/releases/tag/v0.6.1). When using rgbds v0.9.1, please modify as follows.

*Please use this older version when assembling the source for this page. -> [hardware.inc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/refs/heads/main/car_game04/hardware.inc)

```
- Remove "-H" from options.
rgbasm -H -o main.o main.asm
-> rgbasm -o main.o main.asm

- Add DEF to the EQU declaration.
xxxxx EQU x
-> DEF xxxxx EQU x
```

|Demo version ROM||[Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor)|
|---|---|--|
|[sound_editor_v06.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v06.gbc)|Supported edit wave data and playback. :D|[YouTube](https://www.youtube.com/watch?v=uVSBKgDAgI8)|
|[sound_editor_v05.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v05.gbc)|Supported automatically increases or decreases octave according to notes.|[YouTube](https://www.youtube.com/watch?v=djBFK_59I_8)|
|[sound_editor_v04.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v04.gbc)|Supported Channel 1 playback.|[YouTube](https://www.youtube.com/watch?v=58zMTkPwuP0)|
|[sound_editor_v03.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v03.gbc)|Fixed bug and optimized the code.|YouTube(Ver 0.1) [1](https://www.youtube.com/watch?v=oU2cH8hfN6I) / [2](https://www.youtube.com/watch?v=hMALvEXog3Y)|

*Change mode with SELECT button.  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SoundEditor/v06.png">

## Change log
```
- Supported edit wave data and playback.
- Supported automatically increases or decreases octave according to notes.
- Supported Channel 1 playback.
- Supported Noise playback.
```

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor
```
rgbasm -o main.o main.asm
rgblink -t -o sound_editor.gbc main.o
rgbfix -v -p 0 -C sound_editor.gbc
```