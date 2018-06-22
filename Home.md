**Most of this wiki is up-to-date, with the exception that the extension modules aren't really documented.**

-----

Ammo is a library for the [LÖVE](http://love2d.org) (or, Love2D) game engine. It's purpose is to provide a simple, flexible organisational structure for your games. The core library itself is lightweight, but can be extended easily.

**Current Version: 1.2.1**

## Pages

* [[Changelog]]
* [[Quick Example]]

## Reference

* [[ammo|Module: ammo]] - The main module.
* [[World|Class: World]] - An organisational class to hold and process entities.
* [[Entity|Class: Entity]] - The core unit of which games are made.
* [[Camera|Class: Camera]] - A class that embodies a camera.
* [[Sound|Class: Sound]] - A class that makes it easier to manage sounds.
* [[Vector|Class: Vector]] - A data structure for 2D vectors.
* [[LinkedList|Class: LinkedList]] - A linked list data structure. Used internally.
* [[API Extensions]] - Lists the changes made to the APIs of Lua and LÖVE.
* [[Files]] - Gives information about each file and what it does.

## Extensions

There's a number of extension modules which can be independently hooked into Ammo:

* [physics](https://github.com/BlackBulletIV/ammo-physics): An interface that allows you to connect Ammo's worlds and entities to love.physics.
* [debug](https://github.com/BlackBulletIV/ammo-debug): A versatile, highly customisable debugging console.
* [input](https://github.com/BlackBulletIV/ammo-input): A simple input mapping library.
* [tweens](https://github.com/BlackBulletIV/ammo-tweens): A tweening library.
* [assets](https://github.com/BlackBulletIV/ammo-assets): A simple asset management library.

## Included Libraries

The only library required (and included) is [Middleclass](https://github.com/kikito/middleclass). The Middleclass main file and licence are included in the `lib` folder.