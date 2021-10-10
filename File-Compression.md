In order to save space, the developers used several compression formats to compress assets, as otherwise the ROM would be massive; in ''Sonic 1'' alone,  [all the data uncompressed would be bigger than the ROM](https://forums.sonicretro.org/index.php?posts/768539/).

Five are used, which are...

## Uncompressed
Pretty self-explanatory; instead of being compressed, the asset is simply left in the ROM; the advantage of this is that the game is able to load it almost instantaneously, since it just has to copy the data to the RAM/VRAM, with the obvious downside being the large size it will take up.

## Nemesis
'''Nemesis''' is mainly used for art assets, given it is able to be transferred to VRAM, although it is also capable of being transferred to RAM. It relies on the data being divisible by '''$20''', or the number of bytes in a single 8x8 tile.

The advantage of Nemesis is its high compression ratio, however it also takes a fare bit of time to decompress, which is what causes the loading times in both ''Sonic 1'' and the first few ''Sonic 2'' prototypes.

## Kosinski
'''Kosinski''' is used a variation of the LZSS algorithm, being used to decompress data into the regular RAM, as unlike Nemesis, it lacks a routine to decompress to VRAM (although this can be bypassed through trickery); here, it is only used for the sound driver, but was used in the final for the level chunks, blocks, and primary art.

Its method involves a dictionary format, allowing it to recognize frequent patterns in the data and replaces those patterns with 'references' to its entry. Although Kosinski has fast decompression, it also has a lower compression ratio than Nemesis.

## Enigma
'''Enigma''' is exclusively used for VDP patterns/plane mappings, combining address relocation with run-length encoding to compress VRAM offsets.

## Chameleon
'''Chameleon''' is pretty interesting in that it doesn't exist in the final! Instead its only other appearance is in the game ''Kid Chameleon'' (also by STI), and is used in this build for handling Green Hill's chunk data.

Seems to have been made for speed purposes, given that is uses a lot of unrolling to speed up decompression.