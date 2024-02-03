This is a tool to check the sound parameters to set in assembly code.

- Related project  
[[SoundDriver]]  
Sound driver for Game Boy developed in Assembly language. (Generate sound data from DefleMask .DMF file)  

|Demo version ROM||[Source](https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor)|
|---|---|--|
|[sound_editor_v06.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v06.gbc)|Supported edit wave data and playback. :D|[YouTube](https://www.youtube.com/watch?v=uVSBKgDAgI8)|
|[sound_editor_v05.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v05.gbc)|Supported automatically increases or decreases octave according to notes.|[YouTube](https://www.youtube.com/watch?v=djBFK_59I_8)|
|[sound_editor_v04.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v04.gbc)|Supported Channel 1 playback.|[YouTube](https://www.youtube.com/watch?v=58zMTkPwuP0)|
|[sound_editor_v03.gbc](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/SoundEditor/rom/sound_editor_v03.gbc)|Fixed bug and optimized the code.|YouTube(Ver 0.1) [1](https://www.youtube.com/watch?v=oU2cH8hfN6I) / [2](https://www.youtube.com/watch?v=hMALvEXog3Y)|

*Change mode with SELECT button.  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SoundEditor/v06.png">

[Ver 0.6]  
[![SoundEditor](https://img.youtube.com/vi/uVSBKgDAgI8/0.jpg)](https://www.youtube.com/watch?v=uVSBKgDAgI8)

## Change log
```
- Supported automatically increases or decreases octave according to notes.
- Supported Channel 1 playback.
- Supported Noise playback.
```

* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/SoundEditor
```
rgbasm -H -o main.o main.asm
rgblink -t -o sound_editor.gbc main.o
rgbfix -v -p 0 -C sound_editor.gbc
```