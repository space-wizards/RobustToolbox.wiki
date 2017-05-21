**NOTE**: this is an old document. It's here for reference but it does not reflect where we want the engine to go.

# Concepts
There are 3 concepts of Positions.

 - World
 - Tile
 - Screen

## Description
World is the specific pixel from the center (0, 0), to the bottom right of the world, ignoring the viewport.

Tile is specific tile within the world, this seems to start from 0,0 at the centre, it will round to the nearest int and will reference the tile the point is within.

Screen is the pixel position on the world starting at the top left of the viewport, extending to the bottom right of the viewport.

## Modules

Most of the code for the world and position is handled in the [CluwneLib.cs](https://github.com/space-wizards/space-station-14/blob/master/SS14.Client.Graphics/CluwneLib.cs).