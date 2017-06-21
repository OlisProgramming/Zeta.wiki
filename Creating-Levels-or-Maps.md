# Creating Levels or Maps
The [Tiled level editor](http://www.mapeditor.org) is used to create levels in Zeta. Please download this first, before reading this page. Not all features of Tiled are supported in Zeta (e.g. non-orthographic maps), as this engine is designed to be insanely fast. Here is a list of supported features and uses.

## Tiles and Tilesets
The most basic feature of Tiled is its ability to create and use tilesets. The `.tsx` file can be parsed by Zeta, and the use of multiple tilesets is also supported but not fully tested. All of the standard tile editing functions in Tiled work, e.g. stamping, copy/pasting. Opacity, visibility and offset are ignored.

## Objects
Only rectangular, non-rotated objects are currently supported. Objects follow an entity-component model, where the components are called "behaviours", and are created in C++ code. To add a behaviour to an object, add a "Custom Property" in Tiled, with its name as the behaviour's class name. Any parameters that should be given to the behaviour are supplied as the value to the property, for instance a `SpriteRenderBehaviour`'s property value should be the filename of the image file to render. Visibility and rotation are ignored.