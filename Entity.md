Entities are the core building blocks of your game. Every separate object within your game's world that needs to update and/or draw itself, will (or, should) be an entity. So in a simple shooter for example, the player, each enemy, and probably every bullet would be an entity.

If you haven't read the documentation for `[[World]]` already, then you probably should. Nevertheless, here's the basic relationship between entities and worlds. Worlds are containers which hold and process the group of entities which have been added to them. Entities can only be assigned to one world at a time, and this world will call all their callbacks, such as `update` and `draw`, at the appropriate time. For example, the entire chain for the `update` callback would be: `love.run` -> `[[ammo]].update` -> `[[World]]:update` -> `Entity:update`.

Usually, you'll want to create a subclass for each distinct type of entity you'll need, overriding and adding functionality as needed. So in the previous example, we would have a `Player` class, an `Enemy` class (which may have subclasses for each enemy type), and a `Bullet` class.

## Properties

**absX**  
This entity's X position, plus, if a parent exists, the parent's absolute X position. Note that this involves one function call per entity in the parent/child chain. Therefore a chain like grandparent->parent->child will involve three function calls. Also note that you can't set this.

**absY**  
This entity's Y position, plus, if a parent exists, the parent's absolute Y position. Note that this involves one function call per entity in the parent/child chain. Therefore a chain like grandparent->parent->child will involve three function calls. Also note that you can't set this.

**active**  
A boolean dictating whether or not this entity should have its `update` callback called by the world.

**children**  
A `[[LinkedList]]` containing all this entity's children. If no children have ever been added to this entity, this will be `nil`. Note that if you want to add or remove a child, you must do it through the `Entity:add` and `Entity:remove` methods.

**height**  
The height of this entity, defaulting to 0. Note that this isn't used for anything internally.

**layer**  
The current layer on which this entity is being drawn. If the layer you set this to doesn't already exist in the world, it will be created with a default scale of 1. See `[[World]]` for more information.

**name**  
The unique name of this entity, which can be indexed in `[[World]].names`.

**parent**  
The current parent entity. If you set this, this entity will be removed from the current parent (if any) and added to the new one. Setting this to `nil` is shortcut for removing the entity from the current parent.

**pos**  
A `[[Vector]]` for the position of this entity. Note that this is local to the current parent (if any).

**visible**  
A boolean dictating whether or no this entity should have its `draw` callback called by the world.

**width**  
The width of this entity, defaulting to 0. Note that this isn't used for anything internally.

**world**  
The current world to which this entity is attached. If you set this, the entity will be removed from the current world and added to the new one. Setting this to `nil` is shortcut for removing the entity from the current world.

**x**  
A shortcut to `Entity.pos.x`.

**y**  
A shortcut to `Entity.pos.y`.

## Methods

**initialize(x, y, width, height)**  
Initialises the entity. When overriding this in your subclasses, you must call this using `Entity.initialize(self)`.

`x`: Sets the X position. Defaults to 0.
`y`: Sets the Y position. Defaults to 0.
`width`: Sets the width. Defaults to 0.
`height`: Sets the height. Defaults to 0.

**absPosition()**  
Returns `Entity.absX` and `Entity.absY`.

**add(...)**  
Adds one or more children to this entity. Note that this also adds the children to this entity's world.

`...`: One or more entities.

**added()**  
Called by the world right after this entity has been added to its world. This does nothing by default.

**draw()**  
Called by the world at the time this entity should draw itself. This does nothing by default. An example would be:

``` lua
function Player:draw()
  love.graphics.draw(self.image, self.absX, self.absY)
  love.graphics.draw(self.particles, self.absX, self.absY)
end
```

Remember when drawing to use the absolute X and Y positions if this entity might become a child to some other entity.

**getPosition()**  
Returns `Entity.x` and `Entity.y`.

**getSize()**  
Returns `Entity.width` and `Entity.height`.

**move(dx, dy)**  
Adds `dx` and `dy` to this entity's X and Y positions, respectively.

`dx`: The X distance to move by.  
`dy`: The Y distance to move by.

**remove(...)**  
Removes one or more children from this entity. Note that it also removes them from this entity's world.

`...`: One or more entities.

**removeAll()**
Removes all children from this entity.

**removed()**  
Called right _before_ this entity is removed from its world. This does nothing by default.

**setPosition(x, y)**  
Sets this entity's x and y position.

`x`: The X position to set. If `nil`, the X position won't be set.  
`y`: The Y position to set. If `nil`, the Y position won't be set.

**setSize(width, height)**  
Sets this entity's width and height.

`width`: The width to set. If `nil`, the width won't be set.
`height`: The height to set. If `nil`, the height won't be set.

**update(dt)**  
Called by the world at this time this entity should update itself. This does nothing by default. An example would be:

``` lua
function Player:update(dt)
  if input.down("left") then self.x = self.x - self.speed * dt end
  if input.down("right") then self.x = self.x + self.speed * dt end
end
```

`dt`: The delta time.
