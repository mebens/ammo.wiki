## Description

`World` is an organisational container for entities (and possibly other things), and the second most fundamental class in Ammo (next to `[[Entity]]`). It holds, organises and processes the batch of entities assigned to it. There can only be one active world at a time, so each one is separate from another.

You can use worlds to organise entities however you like, but they're most commonly used to separate different sections of a game. For example, you have one for the menu, and one for the actual game. Or, you might have one for each area or level in the game.

Most often, when you want a new type of world, you'll want to make a subclass of `World`, overriding and adding functionality as needed. You can then create an instance of it and assign it to `[[ammo]].world`.

Finally, take note that entities are not the only thing a world can contain. In reality, it can contain any table, and will attempt to call `update` on it if has its `active` property set to true. The same things goes for `draw` and `visible`. Since many other things might be added to a world, I'll just reference them all as _updatables_.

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


