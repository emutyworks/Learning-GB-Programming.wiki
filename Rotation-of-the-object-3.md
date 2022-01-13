This is a color version of [[Rotation of the object 2]] :D

## Reference
* [Lesson H9- Hello World on the Gameboy and Gameboy Color](https://www.chibiakumas.com/z80/helloworld.php#LessonH9)
* [RGBFIX command-line usage](https://rgbds.gbdev.io/docs/v0.5.2/rgbfix.1)
```
-C, --color-only
Set the Game Boy Color–only flag (0x143) to 0xC0. This overrides -c if it was set prior.
```

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/rotation_object3  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/rotation_object3/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/rotation_object3/tiles.bin)
```
rgbasm -o main.o main.asm
rgblink -o rotation_object3.gbc main.o
rgbfix -v -p 0 -C rotation_object3.gbc
```
* Demo version ROM: [rotation_object3.gb](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/rotation_object3/rotation_object3.gbc)  

* Result  
[![Learning Game Boy programming: Rotation of the object 3](https://img.youtube.com/vi/3k40K5-qCnA/0.jpg)](https://www.youtube.com/watch?v=3k40K5-qCnA)