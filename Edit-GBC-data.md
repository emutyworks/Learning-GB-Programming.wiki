*See also [[Creating Map Data]]

## Tools
* [Gameboy Tile Designer (GBTD)](http://www.devrs.com/gb/hmgd/gbtd.html)  
With the Gameboy Tile Designer ("GBTD"), you can draw tiles which you can incorporate in your own Gameboy productions.
* [Gameboy Map Builder (GBMB)](http://www.devrs.com/gb/hmgd/gbmb.html)  
With the Gameboy Map Builder ("GBMB"), you can make maps which you can incorporate in your own Gameboy productions.

## Edit GBC data with GBTD and GBMB.
* Select Gameboy Color set with GBTD.  

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SelectGameboyColor-GBTD.png">

* Select a palette.  

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SelectPalette-1-GBTD.png"><br>
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SelectPalette-2-GBTD.png">

* Select Gameboy Color set with GBMB.  

<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/SelectGameboyColor-GBMB.png">

## Export GBTD palette data to assembly code

File > Export to > Advanced > Select "CGB palettes: Constant per entry"  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/ExportGBTDpalette-1.png">

File > Export to > Standard > Select "File Type: RGBDS Assembly file (*.z80)"  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/ExportGBTDpalette-2.png">

Open "tiles.inc" and Copy Palette data.  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/ExportGBTDpalette-3.png">

Paste to main.asm and edit.  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/rotation_object3  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/ExportGBTDpalette-4.png">
