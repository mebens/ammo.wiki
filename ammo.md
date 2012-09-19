`ammo` is the main module which manages, mainly there to manage the current world. The table itself and `ammo.path` are defined in `init.lua`, while the rest of its functionality is defined in `core/init.lua`. If `core/init.lua` is imported directly, without `init.lua`, it will define `ammo` and `ammo.path` itself.

## Properties

**camera**  
The currently active camera, which must be an instance of `[[Camera]]`. It is used by the current world when drawing. By default this an unaltered instance of `[[Camera]]`.

**path**  
The package path specifying where Ammo is located, relative to your game's path. This is used internally to load the other files in the library.

**world**  
The currently active game world, which must be an instance of `[[World]]` or `nil`. `ammo` will process this world, calling its callbacks when needed.

## Methods

**draw()**  
Calls the current world's draw callback. If you haven't already defined `love.draw`, Ammo will set it to this function (as in, `love.draw = ammo.draw`). If you do need to define a custom `love.draw`, remember to call `ammo.draw` inside it.

**update(dt)**  
Handles the changing of the current world, and the calling of its update callback. The same information from `ammo.draw` applies to this function, except it's with `love.update`.

`dt`: The delta time.