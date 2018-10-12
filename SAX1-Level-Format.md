This page describes the SAX1 level format that is used in Syobon Action X versions 0.1 to 0.3.

Typical LevelFile:
`SERGIOUS_SAX1`

`field.ogg`

`level2.sax`

`No message to show.`

`1-1`

`null`

 `0`

 `0`

 `0`

 `0`

 `686`

`obj_checkpoint`

 `2880`

 `352`

`obj_background_spiky`

 `4544`

 `384`

`obj_background_castle`

 `6016`

 `320`

`etc...`

# Header
Each SAX file starts with a header describing the level format, music to use, etc...

The first line in this version always begins with:

`SERGIOUS_SAX1`
or
`TPAK_@SAX1` (protected level)

This tells the game to use SAX1 level loading algorithm.

The next line describes the music file to use:

`field.ogg`

And where to send the player after beating the level:

`level2.sax`

Instead of level2.sax it can be 'exit' (exits the game) or 'credits' (shows the credits screen).

`No message to show.`

The message to show when player hits the 'The message box'.

`1-1`

Level title.

`null`

Unused.

` 2`

Level background (0-2)

` 0`

 `0`

 `0`

Unused

` 1041`

Object counter (if < 1041, loop through objects)

`obj_checkpoint`

Object to create.

` 4160`

X coordinate.

` 352`

Y coordinate.

`obj_dummy`

 `0`

 `0`

`obj_dummy`

 `0`

 `0`

`obj_dummy`

 `0`

 `0`

3 dummy objects (must be created at the end of the file).

An empty line is optional?
