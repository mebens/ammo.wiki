`World` is an organisational container for entities (and possibly other things), and the second most fundamental class in Ammo (next to `[[Entity]]`). It holds, organises and processes the batch of entities assigned to it. There can only be one active world at a time, so each one is separate from another.

You can use worlds to organise entities however you like, but they're most commonly used to separate different sections of a game. For example, you have one for the menu, and one for the actual game. Or, you might have one for each area or level in the game.

Most often, when you want a new type of world, you'll want to make a subclass of `World`, overriding and adding functionality as needed. You can then create an instance of it and assign it to `[[ammo]].world`.

Finally, take note that entities are not the only thing a world can contain. In reality, it can contain any table, and will attempt to call `update` on it if has its `active` property set to true. The same things goes for `draw` and `visible`. Since many other things might be added to a world, I'll just reference them all as _updatables_.

### Layers

### Filters

## Properties

**active**  
A boolean dictating whether or not this world should update.

**all**  
All the updatables this world is updating. Don't access this more than necessary, as it entails a call to `[[SpecialLinkedList]]:getAll`.

**count**  
The current number of updatables contained within this world.

**visible**  
A boolean dictating whether or not this world should draw.

## Methods

**initialize(t)**  
Initialises the world. When overriding this in your subclasses, you must call this using `World.initialize(self)`.

`t`: A table of properties to set after initialisation. So, `World:new{ visible = false, foo = 3 }` will return an instance with `visible` set to `false`, and `foo` to 3.

**add(...)**  
Marks one or more updatables to be added to the world, if of course they don't currently belong to another world. They will be added at the end of the frame.

`...`: One or more updatables.

**addFilter(filter, type)**  

**addLayer(index, scale)**  

**classCount(cls)**  
Returns how many updatables belonging to this class are contained in the world.

`cls`: The class.

**draw()**  
The draw callback called by `[[ammo]].draw`. This loops through all the layers calling `draw` on everything visible.

**getIterator()**  
Returns the iterator for the `[[SpecialLinkedList]]` that contains all this world's updatables.

**remove(...)**  
Marks one or more updatables for removal from the world, if of course they already belong to this world. They will be removed at the end of the frame.

**removeAll(entitiesOnly)**  
Removes all updatables from the world.

`entitiesOnly`: If `true`, only the updatables which are instances of `Entity` will be removed.

**setupLayers(t)**  

**start()**  
Called when this world is made the current one. This does nothing by default, but can be overridden if needed.

**stop()**  
Called when this world is no longer the current one. This does nothing by default, but can be overridden if needed.

**update(dt)**  
The update callback called by `[[ammo]].update`. It loops through all the updatables, calling `update` on everything active. If you override this, you must call this using `World.update(self, dt)`.
