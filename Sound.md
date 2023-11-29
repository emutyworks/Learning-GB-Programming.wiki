*I've just started analyzing it, and I'll be adding information little by little. :D

I started developing to Game Boy sound driver in assembly.  
Please check [[Car Game]] source.

## Reference
* [Chibiakumas: Lesson P21 - Sound on the Gameboy and GBC](https://www.chibiakumas.com/z80/platform3.php#LessonP21)  
https://www.youtube.com/watch?v=LCPLGkYJk5M
* [Pan Docs: Audio](https://gbdev.io/pandocs/Audio.html)
* [GameBoy Sound Table](http://www.devrs.com/gb/files/sndtab.html)  
* [Music Note To Frequency Chart](https://mixbutton.com/mixing-articles/music-note-to-frequency-chart/)  

## Tools
* [DefleMask](https://www.deflemask.com/)  
DefleMask is a cross-platform chiptune music tracker. You can produce video game music for many soundchips and old school game-consoles and computers.   
[-DeflemaskGBVGM-](https://github.com/Pegmode/-DeflemaskGBVGM-)  
Custom Deflemask .vgm based playback engine for the Nintendo Game Boy. Now the official Deflemask ROM exporter.  
[Specs for DMF (DefleMask Module Format, for DefleMask v1.0.0 and above)](https://www.deflemask.com/DMF_SPECS.txt)
* [HUGETracker](https://nickfa.ro/index.php/HUGETracker)  
hUGETracker is a music tracker program for the original Game Boy, focused on ease of use, compact output, and embeddability in homebrew Game Boy games.  
[fortISSimO](https://github.com/ISSOtm/fortISSimO)  
A speed- and size-focused Game Boy music driver, intended for use with [hUGETracker](https://nickfa.ro/index.php/HUGETracker).

## Musical Scale
[Channel wavelength low](https://gbdev.io/pandocs/Audio_Registers.html#ff13--nr13-channel-1-wavelength-low-write-only)  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.png"> 

[musical_scale_list.xlsx](https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.xlsx)  

## Convert DefleMask sound data to Assembly
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/volume_envelope.png">  