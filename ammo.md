`ammo` is the main module which manages, mainly there to manage the current world. The table itself and `ammo.path` are defined in `init.lua`, while the rest of its functionality is defined in `core/init.lua`. If `core/init.lua` is imported directly, without `init.lua`, it will define `ammo` and `ammo.path` itself.

## Properties

**path**  
The package path specifying where Ammo is located, relative to your game's path. This is used internally to load the other files in the library.

**world**  
The current game world, which must be an instance of `[[World]]` or `nil`. `ammo` will process this world, calling its callbacks when needed.

## Methods

**update(dt)**  
Handles the changing of the current world, and the calling of its update callback. If the user hasn't already defined it, Ammo will define `love.update` to call this function.

`dt`: The delta time.

**draw()**  
Calls the current world's draw callback. If the user hasn't already defined it, Ammo will define `love.draw` to call this function.