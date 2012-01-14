## Description

`ammo` is the main module which manages, mainly there to manage the current world. The table itself and `ammo.path` are defined in `init.lua`, while the rest of its functionality is defined in `core/init.lua`. Take note that `core/init.lua` will define the `ammo` table if it isn't already defined.

## Properties

**path**  
The package path specifying where Ammo is located, relative to your game's path. This is used internally to load the other files in the library.

**world**  
The current game world, which must be an instance of [`World`][World] or `nil`. `ammo` will process this world, calling its callbacks when needed.

## Methods

**update(dt)**  
Called by Ammo's redefinition of `love.run`. Handles the changing of the current world, and the calling of its update callback.

`dt`: The delta time.

**draw()**  
Called by Ammo's redefinition of `love.run`, and calls the current world's draw callback.
