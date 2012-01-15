`World` is an organisational container for entities (and other things), and may well be the most fundamental class in Ammo. It holds, organises and processes the batch of entities assigned to it. There can only be one active world at a time, so each one is separate from another.

You can use worlds to organise entities however you like, but they're most commonly used to separate different sections of a game. For example, you have one for the menu, and one for the actual game. Or, you might have one for each area or level in the game.

Most often, when you want a new type of world, you'll want to make a subclass of `World`, overriding and adding functionality as needed. You can then create an instance of it and assign it to `[[ammo]].world`.

Finally, take note that entities are not the only thing a world can contain. In reality, it can contain any table, which can support different functionality of the world as it chooses. For example, to make a table updatable all you need is an `update` method and a `active` property set to `true`. Therefore when I refer to "entities," I'm also referring to all the other possible things you could as well.

### Layers

Everything in the world is drawn in layers, which have entities assigned to them. Layers are indexed by numbers, starting at 1, where the lower the number, the higher the entities in it are drawn. Layers can also have a scale assigned to them; the camera will be applied with its coordinates multiplied by this scale. This allows you to create parallax scrolling, where a scale of 1 is the playing field, scales less than 1 are background layers, and scales greater than 1 are foreground layers.

You can create layers in a couple of ways, one is to use `World:addLayer` or `World:setupLayers`. You can also just set the `layer` property in an updatable and add it to the world; if the layer doesn't exist, it will be created, but with a default scale of 1.

Finally, if you're creating a custom type of updatable that you want drawn, all you need is `visible` property set to `true` and a `layer` property specify your desired layer index.

### Filters

A filter is a function which is called every time an updatable is updated or drawn (depending on which type of filter it is). The function's first parameter will be the updatable. Note that filters are some more advanced functionality that you won't have to use most often.

#### Update Filters

Update filters will receive the current updatable and the delta time, and are called whenever an updatable is updated. You can add them to a world using `World:addUpdateFilter`. As an example:

``` lua
world:addUpdateFilter(function(e, dt)
  if e.vel then e.vel.y = e.vel.y + world.gravity * dt end
end)
```

#### Draw Filters

Draw filters will only receive the current updatable being drawn (or not). Note that this will be called even if the updatable is invisible. You can add them to a world using `World:addDrawFilter`. As an example:

``` lua
world:addDrawFilter(function(e)
  if instanceOf(Entity, e) then
    love.graphics.pushColor(255, 255, 255)
    love.graphics.rectangle("line", e.x, e.y, e.width, e.height)
    love.graphics.popColor()
  end
end)
```

## Properties

**active**  
A boolean dictating whether or not this world should update.

**all**  
All the entities this world is updating. Don't access this more than necessary, as it entails a call to `[[SpecialLinkedList]]:getAll`.

**count**  
The current number of entities contained within this world.

**names**  
A table which relates names to entities using keys and values respectively. The setting of `[[Entity]].name` makes an entry in this table and removes the previous entry (if any). You can look an updatable up by its name through this table using code like `world.names.player` or `world.names[currentName]`.

**visible**  
A boolean dictating whether or not this world should draw.

## Methods

**initialize(t)**  
Initialises the world. When overriding this in your subclasses, you must call this using `World.initialize(self)`.

`t`: A table of properties to set after initialisation. So, `World:new{ visible = false, foo = 3 }` will return an instance with `visible` set to `false`, and `foo` to 3.

**add(...)**  
Marks one or more entities to be added to the world, if of course they don't currently belong to another world. They will be added at the end of the frame.

`...`: One or more entities.

**addDrawFilter(func)**  

Adds the function as a draw filter.

`func`: A function receiving the updatable.

**addLayer(index, scale)**  
Creates a new layer in the world. Note that if a layer already exists at this index, this will overwrite it, therefore it's best to call this before any entities are added.

`index`: The index for this layer.
`scale`: The scale for this layer. It has a default of 1.

**addUpdateFilter(func)**  

Adds the function as an update filter.

`func`: A function receiving the updatable and (optionally) the delta time.

**classCount(cls)**  
Returns how many entities belonging to this class are contained in the world.

`cls`: The class.

**draw()**  
The draw callback called by `[[ammo]].draw`. This loops through all the layers calling `draw` on everything visible.

**getIterator()**  
Returns the iterator for the `[[SpecialLinkedList]]` that contains all this world's entities.

**remove(...)**  
Marks one or more entities for removal from the world, if of course they already belong to this world. They will be removed at the end of the frame.

`...`: One or more entities.

**removeAll(entitiesOnly)**  
Removes all entities (and all other updatables of course) from the world.

`entitiesOnly`: If `true`, only the updatables which are instances of `Entity` will be removed. `false` by default.

**setupLayers(t)**  
Allows you to add multiple layers in one call via a table. It uses the key as the index, and the value as the scale. An example:

``` lua
self:setupLayers{ 1 = 3, 2 = 2, 3 = 1, 4 = 0.8, 5 = 0.6 }
```

See `World:addLayer` for more.

`t`: The table.

**start()**  
Called when this world is made the current one. This does nothing by default, but can be overridden if needed.

**stop()**  
Called when this world is no longer the current one. This does nothing by default, but can be overridden if needed.

**update(dt)**  
The update callback called by `[[ammo]].update`. It loops through all the entities, calling `update` on everything active. If you override this, you must call this using `World.update(self, dt)`.
