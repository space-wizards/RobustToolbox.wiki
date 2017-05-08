# World and Position
There are 3 concepts of Positions.

 - Pixel
 - Screen (viewport)
 - World (aka tile)


## Description
Pixel is the specific pixel from the top left of the world, to the bottom right of the world, ignoring the viewport.
Screen is the pixel position on the world starting at the top left of the viewport, extending to the bottom right of the viewport.
World is specific tile within the world, this seems to start from 0,0 at the centre.


## Modules

Most of the code for the world and position is handled in the [CluwneLib.cs](https://github.com/space-wizards/space-station-14/blob/master/SS14.Client.Graphics/CluwneLib.cs).