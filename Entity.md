Entities are the core building blocks of your game. Every separate object within your game's world that needs to update and/or draw itself, will (or, should) be an entity. So in a simple shooter for example, the player, each enemy, and probably every bullet would be an entity.

If you haven't read the documentation for `[[World]]` already, then you probably should. Nevertheless, here's the basic relationship between entities and worlds. Worlds are containers which hold and process the group of entities which have been added to them. Entities can only be assigned to one world at a time, and this world will call all their callbacks, such as `update` and `draw`, at the right time. For example, the entire chain of the `update` callback would be: `love.run` -> `[[ammo]].update` -> `[[World]]:update` -> `Entity:update`.

Usually, you'll want to create a subclass for each distinct type of entity you'll need, overriding and adding functionality as needed. So in the previous example, we would have a `Player` class, an `Enemy` class (which may have subclasses for each enemy type), and a `Bullet` class.

## Properties

**absX**  
This entity's X position, plus, if a parent exists, the parent's absolute X position. Note that this involves one function call per entity in the parent/child chain. Therefore a chain like grandparent->parent->child will involve three function calls.

**absY**  
This entity's Y position, plus, if a parent exists, the parent's absolute Y position. Note that this involves one function call per entity in the parent/child chain. Therefore a chain like grandparent->parent->child will involve three function calls.

**active**  
A boolean dictating whether or not this entity should have its `update` callback called by the world.

**children**  
A `[[SpecialLinkedList]]` containing all this entity's children. If no children have ever been added to this entity, this will be `nil`. Note that if you want to add or remove a child, you must do it through the `Entity:add` and `Entity:remove` methods.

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


