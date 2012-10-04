Below is information about each file in Ammo and what it does.

### init.lua

Loads MiddleClass and the Ammo library. The only difference between loading this file and `core/init.lua` is that in the former, MiddleClass is loaded beforehand.

### core/init.lua

Loads all the other files and sets up the `[[ammo]]` module. Note that if you haven't already defined `love.update`, it will be set to `ammo.update` (as in `love.update = ammo.update`). The same thing goes for `love.draw` and `ammo.draw`.

### core/extensions.lua

Adds and overrides a number of functions in Lua and LÖVE's API. It also defines `Object:enableAccessors` and `Object:applyAccessors` in MiddleClass's `Object` class, so make sure not to define these functions yourself.

You can read more at the [[Extensions]] page.

### core/camera.lua

Creates and _returns_ the `[[camera]]` module. `core/camera.lua` doesn't actually define the `camera` table, `core/init.lua` initialises the `camera` variable with the return value from `core/camera.lua`.

### core/LinkedList.lua

Defines the `[[LinkedList]]` class.

### core/Vector.lua

Defines the `[[Vector]]` class.

### core/Entity.lua

Defines the `[[Entity]]` class.

### core/World.lua

Defines the `[[World]]` class.

### core/Sound.lua

Defines the `[[Sound]]` class.
