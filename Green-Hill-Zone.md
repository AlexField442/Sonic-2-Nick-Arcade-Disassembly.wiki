Green Hill Zone is unusual in this prototype in that it uses different data formats compared to the other levels, hence why a build flag is needed for it to be editable in SonLVL. This page will explain many of its oddities.

# Artwork
The artwork in this stage appears severely glitched. This is mostly because the developers used the stage as a playground for testing changes in the _Sonic 2_ engine, most obviously the 128x128 chunk system, but also pathswappers, and key to the point of this section, multiplayer.

_Sonic 2_ uses the Genesis' interlace display mode to draw a 320x448/480 image (though since the console only displays odd/even lines every other frame, this really means that it gets downsampled back to 320x224/240), and then uses horizontal interrupts to create a second display for two player mode. A quirk about interlaced mode is that every tile is instead drawn as 8x16 rather than the typical 8x8.

As the Genesis _Sonic_ games use a 16x16 block format, the even numbered rows of sprites and backgrounds must use the next 8x8 tile from the odd numbered row just above it, as well as the parameters, otherwise the level will appear broken (this can be seen in the prototypes, which let you force two player mode in all non-water levels through the level select). This also means that every block is effectively locked to a single palette, instead of having a unique palette per tile. Green Hill Zone was updated to this new standard, but as a result looks rather broken as they never updated the other _Sonic 1_ artwork.

(sources: [MainMemory](https://forums.sonicretro.org/threads/how-do-sonic-2-multiplayer-mode-work-dps-processor.36508/#post-885229), [Clownacy](https://clownacy.wordpress.com/2022/05/17/the-mega-drives-interlaced-video-output/))