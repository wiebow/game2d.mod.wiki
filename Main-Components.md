# Game2D Main Components

Game2D uses several types (classes) to run the game and update the game entities.

## Game

TGame is the main game type, or engine. The engine updates and renders the game. It is also in control of the managers that come with the engine. The managers are responsible for keeping track of various objects and files.
The engine type must be extended so custom code can be added to the startup and exit methods of the engine.

The engine updates 60 times per second (by default) and rendering is performed as often as possible, or synced with the display refresh. Engine updates use a fixed timer, and rendering uses delta time to smooth out stuttering.

Game2D supports virtual game resolutions. The game is programmed to use a fixed resolution and this is scaled to the screen resolution.



## States

A state can be described as a game 'screen'. Examples are the title screen, play screen, game over screen and so on.
States are added to the game and the game will update and render only the active state. You can move from state to state (if you choose to add more than one state to a game) and this change can be polished by using transitions. Game2D comes with a simple fade in- and out transition. It is possible to add your own transitions.
A state has three modes: entering, updating, leaving. Custom code can be added for each of these modes.

## Resource Manager

A game needs images, sounds, and maybe other file types as well. These can be loaded into the resource manager, and then be used from everywhere in the game or from any state. The Resource Manager works with groups, so resources can be arranged in a logical way to simplify management.

## Entity Manager

Game objects as seen on the screen (or not) are called entities. Your entities are added to the entity manager. This manager uses groups to arrange entities. The groups can be used in collision checks, or to easily manage the entities. For instance, `player` and `enemybullet` entity groups can be checked for collision. Also, the `enemybullet` group can be removed from the game with one command.

The entity manager also renders the entities (when needed). Entities are placed in render layers, making it easy to specify render order of your game objects.

Game2D comes with two types of entities: the game entity, and the image entity. These entity types can be extended to provide the object logic.

## Camera

The camera type can follow a game entity.  The amount of tightness can be controlled. It can also perform a shake, much needed when stuff explodes.

## Input

Game2D supports reconfigurable key controls. This is configured from the game menu screen.
