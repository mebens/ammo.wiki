Ammo is a library for the [LÖVE](http://love2d.org) (or, Love2D) game engine. It's purpose is to provide a simple, flexible organisational structure for your games. The core library itself is pretty lightweight, but can be extended easily (see below for a list of extensions available). Ammo was inspired heavily by the awesome [FlashPunk](http://flashpunk.net) engine.

In case you're wondering, the name "Ammo" is derived from the Latin word "amo", which means "to love, like, be fond of, cherish." Most libraries for LÖVE have their names somewhat related to the term or concept of love, so I decided I'd combine the Latin word with "ammunition".

**Current Version: 0.2.3**

## Pages

* [[Changelog]]
* [[Quick Example]]

## Reference

* `[[ammo]]` - The main module.
* `[[World]]` - An organisational class to hold and process entities.
* `[[Entity]]` - The core unit of which games are made.
* `[[Camera]]` - A class that embodies a camera.
* `[[Sound]]` - A class that makes it easier to manage sounds.
* `[[Vector]]` - A data structure for 2D vectors.
* `[[LinkedList]]` - A linked list data structure. Used internally.
* [[API Extensions]] - Lists the changes made to the APIs of Lua and LÖVE.
* [[Files]] - Gives information about each file and what it does.

## Extensions

There's a number of extension modules which can be independently hooked into Ammo:

* [physics](https://github.com/BlackBulletIV/ammo-physics): An interface that allows you to connect Ammo's worlds and entities to love.physics.
* [debug](https://github.com/BlackBulletIV/ammo-debug): A versatile, highly customisable debugging console.
* [input](https://github.com/BlackBulletIV/ammo-input): A simple input mapping library.
* [tweens](https://github.com/BlackBulletIV/ammo-tweens): A tweening library.
* [assets](https://github.com/BlackBulletIV/ammo-assets): A simple asset management library.

## External Libraries

The only external library required is [MiddleClass](https://github.com/kikito/middleclass), version 2.0. If you've cloned Ammo's Git repository, you can automatically download MiddleClass into the `lib/middleclass` folder:

``` bash
git submodule update --init
```

Alternatively, you could not run that command and just include MiddleClass yourself from some other directory.

Other than MiddleClass and the extensions above, here's a few other external libraries you may want to use:

* [strong](https://github.com/BlackBulletIV/strong): A string-enhancing library.
* [inspect.lua](https://github.com/kikito/inspect.lua): Converts a table into a human-readable string. Useful for debugging.
* [carpenter](https://github.com/BlackBulletIV/carpenter): A table-enhancing library. A work in progress at present.