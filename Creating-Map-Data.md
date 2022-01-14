## Tools
* [Gameboy Tile Designer (GBTD)](http://www.devrs.com/gb/hmgd/gbtd.html)  
With the Gameboy Tile Designer ("GBTD"), you can draw tiles which you can incorporate in your own Gameboy productions.
* [Gameboy Map Builder (GBMB)](http://www.devrs.com/gb/hmgd/gbmb.html)  
With the Gameboy Map Builder ("GBMB"), you can make maps which you can incorporate in your own Gameboy productions.

## Create map data with GBTD and GBMB
* Create and save tile data with GBTD.  

File > Save As > "tiles.gbr"  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/creatingmapdata-GBTD-1.png">  

File > Export to > "tiles.bin"  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/creatingmapdata-GBTD-2.png">
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/creatingmapdata-GBTD-3.png">  

* Loading tile data with GBMB.  

File > Map properties...  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/creatingmapdata-GBMB-1.png">

* Creating map data.  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/creatingmapdata-GBMB-2.png">

* Exporting map data.  

File > Export to > "map.bin"  
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/creatingmapdata-GBMB-3.png">
<img src="https://raw.githubusercontent.com/emutyworks/emutyworks.github.io/master/Learning-GB-Programming/creatingmapdata-GBMB-4.png">

* Add to "main.asm"  
https://github.com/emutyworks/Learning-GB-Programming/tree/main/collision1
```
SECTION "Tiles", ROM0
	
Tiles:
  INCBIN "tiles.bin"
TilesEnd:

SECTION "Map", ROM0

BgTileMap:
  INCBIN "map.bin"
BgTileMapEnd:
```