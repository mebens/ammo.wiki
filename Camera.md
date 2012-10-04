The `Camera` class stores the information needed for a camera, and handles the applying of the necessary transformations. To put it simply, the camera universally alters where things are drawn without the need for changing the coordinates of everything in the world. Each `[[World]]` has a camera of its own residing in `[[World]].camera`.

You can subclass `Camera` to create your own types of cameras. For example, you could override `Camera:update` to follow the player.

## Properties

**bounds**  
A table containing the minimum and maximum X and Y positions that the camera is allowed to be placed. It will contain the properties `x1` and `y1` for the minimum position, and `x2` and `y2` for the maximum position. If you haven't yet used `Camera:setBounds` this will be set to `nil`.

**pos**  
A `[[Vector]]` for the camera's position. Coordinates are top-left.

**angle**  
The angle of the camera (in radians). The camera will rotate the screen (but not the window).

**world**  
The world this camera is assigned to (if any).

**x**  
A shortcut to `Camera.pos.x`.

**y**  
A shortcut to `Camera.pos.y`.

**zoom**  
The zoom level. Defaults to 1, which specifies no zoom. The greater the number, the more zoomed in the camera will be. Numbers less than 1 are also possible (zoom out).

## Methods

**getPosition()**  
Returns `Camera.x` and `Camera.y`.

**move(dx, dy)**  
Adds `dx` and `dy` to the camera's X and Y positions, respectively.

`dx`: The X distance to move by.  
`dy`: The Y distance to move by.

**processCoordinate(axis, value)**  
Called every time the X or Y coordinate is changed. Should return a processed value. By default this makes sure the coordinate is within the bounds of `Camera.bounds` (if set). You can override it if need be.

`axis`: The string "x" or "y", depending on the coordinate being processed.  
`value`: The value that was provided for this coordinate.

**rotate(dr)**  
Adds `dr` to the camera's angle.

`dr`: The amount (in radians) to rotate by.

**set(scale)**  
Sets in place all the necessary transformations. This is called automatically by the world.

`scale`: When setting the transformations, the X and Y coordinates will be multiplied by this value (which defaults to 1 of course). This is where a layer's scale comes in.

**setBounds(x1, y1, x2, y2)**  
Sets up the `Camera.bounds` property.

`x1`: The minimum X position.
`y1`: The minimum Y position.
`x2`: The maximum X position.
`y2`: The maximum Y position.

**setPosition(x, y)**  
Sets the X and Y position of the camera.

`x`: The X position to set. If `nil`, the X position won't be set.  
`y`: The Y position to set. If `nil`, the Y position won't be set.

**start()**  
Called when the camera is assigned to a world. Does nothing by default.

**stop()**  
Called when the camera is no longer assigned to a world. Does nothing by default.

**unset()**  
Unsets the transformations made by `Camera.set`. This is called automatically by the world.

**update(dt)**  
Called by the world every frame during the update loop. This does nothing by default.

`dt`: The delta time.
