# Welcome to the PyMazeing wiki!

## About
Module containing general definitions for creating maze structures, as well as a generator that will provide completed mazes according to user specifications. It is intended for maze designers because it will simplify the creation of multiple mazes for their projects.
It takes a lot of time to come up with multiple mazes, they need to have starting and endpoints that are connected and reachable by a maze solver, they need to provide multiple paths to allow exploration, using the generator those concerns become second thought, all left to do once the structure is provided is drawing the maze.

## Use cases
### Automatic generation
The simplest most effective way to generate maze is by importing the generator function and requesting a maze.

### Manual creation
Using creativity personalized mazes can be created manually, all the different maze pieces are available to combine, more over there are functions that help create smaller complex pieces as required.

## Structures
Generally speaking, a maze is composed of multiple corridors or halls. An area is the minimal space that a hall is divided into, this means that, to determine the length of a hall you count how many areas it has. Areas that belong to the same hall are connected to each other in sequence, in the same manner halls connect to each other. Multiple connected halls are the bases of a maze.

Note that, these structures are not intended to provide the visual representation of the maze, this is left for the user to define.

Our basic structures are:

* 

* Link: represents the connection between structures of the maze, any of the following basic structures can have multiple links (this seems like a list with the same structure type all the time)

* Area: represents the minimal space a hall is divided into.
 * Links, contains all the areas this area is connected to
 * Is Portal, flag to identify if this area acts as entrance or exit of the maze

* Hall: represents a path in the maze.
 * Areas, collection of all areas that are part of this hall
 * Links, contains all the halls this hall is connected to?

* Maze: collection of interconnected halls to wonder around.
 * Halls: collection of all halls in the maze
 * Links: contains all the mazes this maze is connected to?
