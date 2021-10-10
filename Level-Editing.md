## Level Layout
### Layout Format
Level layouts have a pretty basic format; each layout has a two byte header representing the width and height of the level in chunks, minus one; after that, the rest of the layout is simply a list of chunks from left to right. This is because, if this wasn't implemented, every row would be **$80** bytes long.

So, if the layout was just a 4x4 grid listing all the chunks in order, this would be the output:

`04 04 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10`

This is unlike the final, which abandons lacks the two byte header, meaning every row is **$80** bytes, but makes up for by having them compressed in the Kosinski format, allowing them to delete numerous 'air' chunks; in addition, although *Nick Arcade* has two layout files per act (one of the foreground, one for the background), the final combines them both.

### Level Table
Might as well explain this, the level table (**LevelLayout_Index**) has three word pointers per act; pointer one is used for the foreground, pointer two is used for the background, and pointer three... seems to be unused. For example, Green Hill Zone Act 1's is this:

`dc.w Level_GHZ1-LevelLayout_Index,Level_GHZBg-LevelLayout_Index,Level_Null-LevelLayout_Index`

As mentioned above, the final combined both the foreground and background files, resulting in one pointer per act.