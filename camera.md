The `camera` module stores the information needed for a camera, and handles the applying of the necessary transformations. In short, a camera universally alters where things are drawn without the need for changing the coordinates of everything.

## Properties

**bounds**  
A table containing the minimum and maximum X and Y positions that the camera is allowed to be placed. It will contain the properties `x1` and `y1` for the minimum position, and `x2` and `y2` for the maximum position. If you haven't yet used `camera.setBounds` this will be set to `nil`.

**pos**  
A `[[Vector]]` for the camera's position.

**rotation**  
The rotation of the camera (in radians). Note that the camera rotates around the top-left.

**x**  
A shortcut to `camera.pos.x`.

**y**  
A shortcut to `camera.pos.y`.

**zoom**  
The camera's zoom level. The greater the number, the more the zoom, and the number 1 specifies no zoom.

## Methods

**getPosition()**  
Returns `camera.x` and `camera.y`.

**move(dx, dy)**  
Adds `dx` and `dy` to the camera's X and Y positions, respectively.

`dx`: The X distance to move by.  
`dy`: The Y distance to move by.

**rotate(dr)**  
Adds `dr` to the camera's rotation.

`dr`: The amount (in radians) to rotate by.

**set(scale)**  
Sets in place all the necessary transformations. This is called automatically by the world.

`scale`: When setting the transformations, the X and Y coordinates will be multiplied by this value (which defaults to 1 of course). This is where a layer's scale comes in.

**setBounds(x1, y1, x2, y2)**  
Sets up the `camera.bounds` property.

`x1`: The minimum X position.
`y1`: The minimum Y position.
`x2`: The maximum X position.
`y2`: The maximum Y position.

**setPosition(x, y)**  
Sets the X and Y position of the camera.

`x`: The X position to set. If `nil`, the X position won't be set.  
`y`: The Y position to set. If `nil`, the Y position won't be set.

**unset()**  

Unsets the transformations made by `camera.set`. This is called automatically by the world.
