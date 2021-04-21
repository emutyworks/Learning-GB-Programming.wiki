## Reference
* [The Game Boy, a hardware autopsy - Part 2: memory mapping (From 6:19)](https://www.youtube.com/watch?v=ecTQVa42sJc&t=378s)
* [The Cycle-Accurate Game Boy Docs (p25: 7. Joypad)](https://github.com/AntonioND/giibiiadvance/blob/master/docs/TCAGBD.pdf)

## Programming
* Download this file.  
[hardware.inc](https://raw.githubusercontent.com/gbdev/hardware.inc/master/hardware.inc) ([GitHub](https://github.com/gbdev/hardware.inc/blob/master/hardware.inc))  
[font.chr](https://eldred.fr/gb-asm-tutorial/res/font.chr) ([Website](https://eldred.fr/gb-asm-tutorial/hello-world.html))  
[main.asm](https://raw.githubusercontent.com/emutyworks/Learning-GB-Programming/main/reading_joypad/main.asm) ([GitHub](https://github.com/emutyworks/Learning-GB-Programming/blob/main/reading_joypad/main.asm))  
```
rgbasm -o main.o main.asm
rgblink -o readin_joypad.gb main.o
rgbfix -v -p 0 readin_joypad.gb
```
* Result  
[![Learning Game Boy programming: Reading The Joypad](https://img.youtube.com/vi/RwlQish3zBY/0.jpg)](https://www.youtube.com/watch?v=RwlQish3zBY)