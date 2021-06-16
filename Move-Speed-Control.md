## Reference
* [The Game Boy, a hardware autopsy - Part 2: memory mapping (From 6:19)](https://www.youtube.com/watch?v=ecTQVa42sJc&t=378s)
* [The Cycle-Accurate Game Boy Docs (p25: 7. Joypad)](https://github.com/AntonioND/giibiiadvance/blob/master/docs/TCAGBD.pdf)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/move_speed_control  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/move_speed_control/main.asm)  
[tiles.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/move_speed_control/tiles.bin)  
[map.bin](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/move_speed_control/map.bin)  
```
rgbasm -o main.o main.asm
rgblink -o move_speed_control.gb main.o
rgbfix -v -p 0 move_speed_control.gb
```
* Demo version ROM: [move_speed_control.gb](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/move_speed_control/move_speed_control.gb)  

* Result  
[![Learning Game Boy programming: move_speed_control](https://img.youtube.com/vi/X5ma4r0QYR4/0.jpg)](https://www.youtube.com/watch?v=X5ma4r0QYR4)