# Welcome to the PyMazeing wiki!

## About 

PyMazing is a D&D themed maze generator, it includes class definitions for the different maze sections and a few generator functions to create the parts.

It is intended for dungeon, level, or labyrinth design enthusiast, this means that the result can be used to render or build playable mazes anywhere.

The maze spell provides a complete structure to play in, this is, a collection of interconnected dead end hallways and a main path; then the designer can then focus on just placing interesting objectives.

Specific areas would contain entrance or exit from the maze, used for defining the main path that a traveller must cross to complete it.

The complexity of the maze is based on the number of halls and how many branches each hall can have, as well as how long the halls are. 

## Testing
Test for the generator functions are based on the use cases and the defined rules.

## Deployment 
This work is meant to be used as a library, to be used alongside another project. I will be published on Pipy for users to install.

## Broader Context 

### Limitations of the current design
The maximum number of “doors” an area can have is based on the square coordinate system; this means that in a 2D maze the max number of “doors” are 4 (North, East, South and West) and in 3D having 6 (up and down), no diagonals are considered because 3D maze construction would be a bit too complicated for now.

### Possible extensions 
- Provide a spell to create multiple connected mazes
- Additional portal like element to teleport the player to another area (non connected link)
- Consider diagonal direction for “doorways” 
- Support for alternate coordinate systems, for example hex spaces instead of squares
- Definition of open and closed halls with keys to find.
- Definition of additional collectables to find, rather than just finding the exit.
- Adding traps into an area
- Additional portal like element to teleport the player to another area (non connected link).
