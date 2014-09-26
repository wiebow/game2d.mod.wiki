# Game2D.mod

_! in development, use at your own risk !_

Game2D is a game engine for Blitzmax. Functionality will expand while games get written. It is not yet known what the full feature set of this engine will be but there are planned and considered features on the bottom of this page.

You can find the source code of a simple Asteroids clone written with Game2D on Github. (link to follow)


## Dependencies
Game2D requires the following external modules:
* **muttley inifile handler** for loading and saving of game settings.

## Game2D Current Features
* engine
  * Windows and Linux compatible
  * easy setup, run and shutdown
  * fixed time step
  * pause mode
  * states and transitions
  * pre/post update/render calls
  * resource manager for images, sounds and objects
  * load/save of configuration items (graphics- and input device)
  * game options and config menu
* input
  * key control device, reconfigurable config menu
* graphics
  * render tweening
  * virtual resolution, aspect ratios
  * render state push and pop
  * render layers
* game entities
  * entity manager (render layers, entity groups)
  * image entity
  * camera entity (entity follow, camera shake)
* sound
  * easy playback from resource manager

## Planned features
* better sound control
* gamepad support
* text entities
* interpolated values for use with sound, entities, color, etc.

more to come...