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

## Musical Scale
[Channel wavelength low](https://gbdev.io/pandocs/Audio_Registers.html#ff13--nr13-channel-1-wavelength-low-write-only)  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.png"> 

[musical_scale_list.xlsx](https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/musical_scale_list.xlsx)  

## Analysis DefleMask Data
Specs for DMF (DefleMask Module Format, for DefleMask v1.0.0 and above)  
https://www.deflemask.com/DMF_SPECS.txt

Decompressed and display a .DMF file compressed with zlib. (*I've only implemented it halfway.)  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/AnalysisDefleMaskData

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/AnalysisDefleMaskData-1.png">

## Convert DefleMask sound data to Assembly
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/sound/volume_envelope.png">  