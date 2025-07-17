Green Hill Zone is unusual in this prototype in that it uses different data formats compared to the other levels, hence why a build flag is needed for it to be editable in SonLVL. This page will explain many of its oddities.

# Artwork
The artwork in this stage appears severely glitched. This is mostly because the developers used the stage as a playground for testing changes in the _Sonic 2_ engine, most obviously the 128x128 chunk system, but also pathswappers, and key to the point of this section, multiplayer.

_Sonic 2_ uses the Genesis' interlace display mode to draw a 320x448/480 image (though since the console only displays odd/even lines every other frame, this really means that it gets downsampled back to 320x224/240), and then uses horizontal interrupts to create a second display for two player mode. A quirk about interlaced mode is that every tile is instead drawn as 8x16 rather than the typical 8x8.

As the Genesis _Sonic_ games use a 16x16 block format, the even numbered rows of sprites and backgrounds must use the next 8x8 tile from the odd numbered row just above it, as well as the parameters, otherwise the level will appear broken (this can be seen in the prototypes, which let you force two player mode in all non-water levels through the level select). This also means that every block is effectively locked to a single palette, instead of having a unique palette per tile. Green Hill Zone was updated to this new standard, but as a result looks rather broken as they never updated the other _Sonic 1_ artwork.

(sources: [MainMemory](https://forums.sonicretro.org/threads/how-do-sonic-2-multiplayer-mode-work-dps-processor.36508/#post-885229), [Clownacy](https://clownacy.wordpress.com/2022/05/17/the-mega-drives-interlaced-video-output/))

# Chunks
Green Hill uses a unique compression format for its chunks in this build, dubbed Chameleon by the community, as it can also be found in fellow STI game _Kid Chameleon_ (released March 1992); it was potentially programmed by Bill Willis, Mark Cerny, or Steve Woita, as all three games have them credited, though only Willis is credited as a programmer in both. It is another LZSS-based format, but has the following tidbits:
* Stores the descriptor fields separately from the rest of the compressed data
* Has a header that lists the size of the descriptor fields.
* Uses [loop unrolling](https://en.wikipedia.org/wiki/Loop_unrolling) to allow for fast decompression speeds.

As a downside, this means that the data it is decompressing must not be over 64 kilobytes in size, else the game will be stuck in an endless loop. It is possible that this might be used in other STI games, but this hasn't been confirmed. Truth be told, this was likely just STI experimenting with a Kosinski replacement (Kosinski actually just being LZEXE, which was normally used for compressing DOS executables) that failed; the decompressor is still present in _Simon Wai_, _August 21st_, and _September 14th_, but was unused by then, and was finally removed in the _CENSOR_ build.

SonLVL, as of writing this (2025-07-17), does not support Chameleon compression, though the _Kid Chameleon_ disassembly tools can be used to compress/decompress the data, and Clownacy has written his own tools for it [here](https://github.com/Clownacy/clownlzss/tree/master).

Also, the way the game checks for this unique chunk format is... _highly_ unoptimal. In fact, this is also why Labyrinth appears broken, as it lacks a check for this block, causing the game to attempt to use this compression format on uncompressed Chemical Plant chunk data.
```
		cmpi.b	#2,(Current_Zone).w
		beq.s	.uncompressedChunks
		cmpi.b	#3,(Current_Zone).w
		beq.s	.uncompressedChunks
		cmpi.b	#4,(Current_Zone).w
		beq.s	.uncompressedChunks
		cmpi.b	#5,(Current_Zone).w
		beq.s	.uncompressedChunks
		move.l	a2,-(sp)
		moveq	#0,d1
		moveq	#0,d2
		move.w	(a0)+,d0
		lea	(a0,d0.w),a1
		lea	($FFFF0000).l,a2
		lea	(Level_Layout).w,a3
; loc_732C:
.chameleonChunks:
		bsr.w	ChaDec
		tst.w	d0
		bmi.s	.chameleonChunks
		movea.l	(sp)+,a2
		bra.s	.loadLevelAndPalette
```

# Blocks (but not really)
As a short addendum, Green Hill used to have its block data compressed with Enigma, like the first game. The game still has the check setup for it (and much more optimally implemented, I may add), but by this build, its blocks are now uncompressed like the rest of the stages; I assume that this occurred as they attempted to get it running with multiplayer, as explained above.

```
		tst.b	(Current_Zone).w		; is this Green Hill Zone?
		beq.s	.uncompressedBlocks		; if yes... jump to where we were going anyways
		bra.s	.uncompressedBlocks
; ---------------------------------------------------------------------------
; Sonic 1 compresses its 16x16 blocks in Enigma; Sonic 2 Nick Arcade leaves
; them uncompressed, likely so that the developers wouldn't have to recompress
; them every time a change was made.
; MainLevelLoadBlock_Skip16Convert:
.enigmaBlocks:
		lea	($FFFF9000).w,a1
		move.w	#0,d0
		bsr.w	EniDec
		bra.s	loc_72C2
; ---------------------------------------------------------------------------
; MainLevelLoadBlock_Convert16:
.uncompressedBlocks:
```