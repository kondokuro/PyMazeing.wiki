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
Generally speaking, a maze is composed of multiple corridors or halls, and so halls are divided into areas, which are the smallest space in a hall, this means that, the length of a hall will be based on the number of areas it has. Areas that belong to different halls are connected to each other via links, in the same manner, halls also use links to represent the connection to each other. Multiple connected halls are a maze.

Note that, these structures are not intended to provide the visual representation of the maze, this is left for the user to define.

Our basic structures are:

### Link
Represents the connection between structures of the maze, any of the basic structures can have multiple links to other structures but always of the same type, areas are linked to other areas while halls have links to other halls, if there are multiple mazes and they are connected to each other it would by a link.

### ENUMS
 * area type: entrance, exit, empty (a regular area)
 * hall type: path (hall with entrance and exit areas), side track (hall with only entrance or exit area), dead end (this hall has neither an entrance nor an exit)

### Area
Represents the minimal space a hall is divided into.
 * ID
 * Links, list containing all the external areas this area is connected to, those areas that are not part of this area's hall
 * Type, entrance, exit, empty as the ENUM specification
 * Hall Id, the ID of the hall that owns the area (Design in progress)

### Hall
Represents a path in the maze.
 * ID
 * Areas, collection of all areas that are part of this hall
 * Links, contains all the halls this hall is connected to (Design in progress)
 * Type, calculated value (based on area types in the collection) from the ENUM specification 
 * Maze Id, the ID of the maze that owns this hall

### Maze
Collection of interconnected halls to wonder around.
 * ID
 * Halls: collection of all halls in the maze
 * Paths: collection of halls that are the main paths of the maze
 * Links: contains all the mazes this maze is connected to (Design in progress)
