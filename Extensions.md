Ammo adds and modifies a number of methods and properties in the libraries of both Lua and LÖVE. This page describes them.

## math

Thanks to [FlashPunk](http://flashpunk.net) for the mathematics in most of these functions.

**angle(x1, y1, x2, y2)**  
Returns the angle (in radians) between the two points.

`x1`: The X coordinate of the first point.  
`y1`: The Y coordinate of the first point.  
`x2`: The X coordinate of the second point.  
`y2`: The Y coordinate of the second point.

**clamp(x, min, max)**  
Returns `x`, making sure it is within the minimum and maximum values.

`x`: The value.  
`min`: The minimum value.  
`max`: The maximum value.

**distance(x1, y1, x2, y2)**  
Returns the distance between the two points.

`x1`: The X coordinate of the first point.  
`y1`: The Y coordinate of the first point.  
`x2`: The X coordinate of the second point.  
`y2`: The Y coordinate of the second point.

**dot(x1, y1, x2, y2)**  
Returns the dot product of the two points.

`x1`: The X coordinate of the first point.  
`y1`: The Y coordinate of the first point.  
`x2`: The X coordinate of the second point.  
`y2`: The Y coordinate of the second point.

**length(x, y)**  
Returns the length of the point from (0, 0).

`x`: The X coordinate.  
`y`: The Y coordinate.

**lerp(a, b, t)**  
Performs a liner interpolation between two values. For example, when `t` is 0, `a` will be returned, when `t` is 1, `b` will be returned, when `t` is 0.5, a value half-way between `a` and `b` will be returned, and so on.

`a`: The first value.  
`b`: The second value.  
`t`: The interpolation factor.

**round(x)**  
Rounds the value. A shortcut for `math.floor(x + 0.5)`.

`x`: The value.

**scale(x, min1, max1, min2, max2)**  
Transfers a value from one scale to another. As an example, `math.scale(30, 0, 100, 0, 1) == 0.3` and `math.scale(15, 10, 20, 200, 50) == 125`.

`x`: The value.  
`min1`: The minimum range of the value's current scale.  
`max1`: The maximum range of the value's current scale.  
`min2`: The minimum range of the scale you want to transfer the value to.  
`max2`: The minimum range of the scale you want to transfer the value to.

**sign(x)**  
Finds the sign of the value. Returns 1 if `x > 0`, -1 if `x < 0`, and 0 when `x == 0`.

`x`: The value.

**tau**  
Equal to `math.pi * 2`. Very useful when dealing with radians. Some believe this to be the proper circle constant. More information at [tauday.com](http://tauday.com/).

## love.graphics

Ammo adds a "colour stack" to `love.graphics`, which is managed through `love.graphics.pushColor` and `love.graphics.popColor`. This stack is used to store old colours until they're need again. You'll probably want to use it when drawing to avoid the risk of overwriting other colours accidentally. So for example, instead of this code:

``` lua
local r, g, b, a = love.graphics.getColor()
love.graphics.setColor(newColor)
-- draw stuff
love.graphics.setColor(r, g, b, a)
```

You could do this:

``` lua
love.graphics.pushColor(newColor)
-- draw stuff
love.graphics.popColor()
```

Since it's a stack, you can store multiply colours at once, though you probably won't need to do this.

**height**  
Stores the value from `love.graphics.getHeight`. This is set on initialisation, and updated when `love.graphics.setMode` is successfully called.

**popColor()**  
Removes (pops) the top colour from the colour stack and sets it as the current colour.

**pushColor(...)**  
Sets the colour to the one specified, and stores (pushes) the current colour to the colour stack.

`...`: Four parameters, or a table, specifying the new colour.

**setMode(width, height, fullscreen, vsync, fsaa)**  
Overridden to update `love.graphics.width` and `love.graphics.height`. Behaves in the same way as the original method.

**width**  
Stores the value from `love.graphics.getWidth`. This is set on initialisation, and updated when `love.graphics.setMode` is successfully called.

## love.mouse

Due to the presence of a camera, Ammo defines three sets of functions to get the mouse's position: `raw`, `world`, and `rotated`. The `raw` functions are the original functions defined by LÖVE, returning unaltered coordinates (as in, relative to the screen). The `world` functions return coordinates relative to the `world`; they take the camera's position and zoom into account. Finally, the `rotated` functions do the same thing as the `world` functions, except they also take the camera's angle into account.

The `world` and `rotated` functions take an optional `camera` argument. By default these functions will use `ammo.world.camera` for their transformations, but you can make them use a different camera by giving this argument.

`love.mouse.getX`, `getY`, and `getPosition` are set to the corresponding `world` functions by default. If you're going to rotate the camera at all, you should probably switch them to the `rotated` functions.

### `raw`

**getRawPosition()**  
Returns the values of `love.mouse.getRawX` and `love.mouse.getRawY`.

**getRawX()**  
The original `love.mouse.getX`, returning the mouse's X position relative to the screen.

**getRawY()**  
The original `love.mouse.getY`, returning the mouse's Y position relative to the screen.

**switchToRaw()**  
Sets `love.mouse.getX`, `getY`, and `getPosition` to the corresponding `raw` functions.


### `world`

**getWorldPosition(camera)**  
Returns the values of `love.mouse.getWorldX` and `love.mouse.getWorldY`.

**getWorldX(camera)**  
Returns the mouse's X position relative to the world. Takes into account the camera's position and zoom. Doesn't take angle into due to performance concerns.

**getWorldY(camera)**  
Returns the mouse's Y position relative to the world. Takes into account the camera's position and zoom. Doesn't take angle into due to performance concerns.

**switchToWorld()**  
Sets `love.mouse.getX`, `getY`, and `getPosition` to the corresponding `world` functions. This is executed by default.

### `rotated`

**getRotatedPosition(camera)**  
Returns the values of `love.mouse.getRotatedX` and `love.mouse.getRotatedY`.

**getRotatedX(camera)**  
Returns the mouse's X position relative to the world. Takes into account the camera's position, zoom, _and_ angle.

**getRotatedY(camera)**  
Returns the mouse's X position relative to the world. Takes into account the camera's position, zoom, _and_ angle.

**switchToRotated()**  
Sets `love.mouse.getX`, `getY`, and `getPosition` to the corresponding `rotated` functions.
