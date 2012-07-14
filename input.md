**The `input` module is no longer part of the core Ammo library, but will be moved to an add-on.**

---

The `input` module provides a different and easier way of handling keyboard and mouse input. It stores which keys and mouse buttons have been pressed, released, and are down on this frame, and allows you to map keys and mouse buttons to names.

### Key and Mouse Tables

The `input.key` and `input.mouse` tables are mostly the same, except that `key` deals with `keys`, and `mouse` deals with mouse buttons. They both have three tables inside them, `pressed`, `down`, and `released`. Each of these tables contain keys (as in table keys) for every key or mouse button that was pressed, is down, or was released this frame (respectively of course). The table keys are strings from either `KeyConstant` or `MouseConstant`. So, with that out of the way, here's an example:

``` lua
if input.key.pressed.p then pause() end
if input.key.pressed["`"] then showConsole() end
if input.mouse.down.l then drawDot() end
```

In addition you each of the three tables contains a `count` field for how many keys or mouse buttons are in it, and an `any` field, which is a shortcut for checking if `count` is above 0.

### Input Maps

Input maps are collections of keys and mouse buttons referenced by a name, and are to be used with `input.pressed`, `input.down`, and `input.released`. These functions will check whether any of the keys and mouse buttons were pressed, are down, or were released. Currently there isn't any way to use input maps to check whether all members of the map meet the requirements, you'll have use the `and` keyword and multiple function calls.

For information on how to define an input map, see `input.define`.

## Properties

**key**  
The table containing information about the key input this frame.

**mouse**  
The table containing information about the mouse button input this frame. In addition to all the normal stuff, this table contains two extra properties, `x` and `y`, which are of course the current X and Y positions for the mouse. Since these are just keys in a table, it's much better to refer to these rather than calling `love.mouse.getX`/`love.mouse.getY`.

## Methods

**define(t, ...)**  
Allows you to define an input map using a few different syntax options. The two main options are these:

1. `input.define("name", "q", "w", "e", "r", "t", "y")`
2. `input.define{ "name", key = { "w", "d" }, mouse = { "l", "r" } }`

Syntax #1 uses the first parameter as the name, and the rest as keys for the map. Syntax #2 use the first non-keyed value (or, t[1]) as the name, and the `key` table as keys and the `mouse` table as mouse buttons.

In addition to this, syntax #2 gives you two options for defining the key and mouse inputs. One way is two use a table, as shown above, and other is to just specify a string if you only need one key/mouse button. So for example:

``` lua
input.define{ "shoot", key = " ", mouse = "l" }
```

`t`: A string for the name if you're using syntax #1, or a table according the syntax above if you're using syntax #2.  
`...`: One or more strings specifying keys, if you're using syntax #2.

**down(name)**  
Checks if any of the keys and/or mouse buttons specified in the map are currently down.

`name`: The name of the input map.

**pressed(name)**  
Checks if any of the keys and/or mouse buttons specified in the map were pressed this frame.

`name`: The name of the input map.

**released(name)**  
Checks if any of the keys and/or mouse buttons specified in the map were released this frame.

`name`: The name of the input map.