# Welcome to the PyMazeing wiki!

## About
Module containing general definitions for creating maze structures, as well as a generator that will provide completed mazes according to user specifications. It is intended for maze designers because it will simplify the creation of multiple mazes for their projects.
It takes a lot of time to come up with multiple mazes, they need to have starting and endpoints that are connected and that the maze is solvable, they need to provide multiple paths to allow exploration; by using the generator, those concerns become second thought, all left to do once the structure is provided is drawing the maze.

## Use cases
### Automatic generation
The simplest most effective way to generate maze is by importing the generator function and requesting a maze.

### Manual creation
Using creativity personalized mazes can be created manually, all the different maze pieces are available to combine, more over there are functions that help create smaller complex pieces as required.

## Structures
Generally speaking, a maze is composed of multiple corridors or halls, and so halls are divided into areas, which are the smallest space in a hall, this means that, the length of a hall will be based on the number of areas it has. Areas that belong to the same hall are connected to each other via links, in the same manner halls connect to each other. Multiple connected halls are a maze.

Note that, these structures are not intended to provide the visual representation of the maze, this is left for the user to define.

Our basic structures are:

### Portal: 
representation of an object that acts as an entrance/exit point of the maze
 * type, entrance, exit

### Link: 
represents the connection between structures of the maze, any of the basic structures can have multiple links to other structures but always of the same type, areas are linked to other areas while halls have links to other halls, if there are multiple mazes and they are connected to each other it would by a link.

### Area: 
represents the minimal space a hall is divided into.
 * Links, contains all the external areas this area is connected to, those areas are not part of this area's hall
 * Portal, if the area has a portal it can be an entrance or an exit OR
 * Type, entrance, exit, room as an enum
 * Hall Id, the ID of the hall that owns the area (Design in progress)
 * Has Portal, helper method to quickly access if an area is an entrance or an exit (to avoid checking if portal is not None)

### Hall: 
represents a path in the maze.
 * Areas, collection of all areas that are part of this hall
 * Links, contains all the halls this hall is connected to (Design in progress)
 * Is Path, defines this hall as one that has an entrance and exit in its area collection OR
 * Type, main path, side path or dead end as an enum

### Maze: 
collection of interconnected halls to wonder around.
 * Halls: collection of all halls in the maze
 * Links: contains all the mazes this maze is connected to (Design in progress)
