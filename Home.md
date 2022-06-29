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
Our basic structures are:

* Area

* Hall

* Maze
