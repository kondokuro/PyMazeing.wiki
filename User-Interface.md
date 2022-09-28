From the wizard module use the conjure_maze function to obtain a maze instance. 

```python
import wizard

labyrinth = wizard.conjure_maze(total_portals, total_halls, min_hall_length, max_hall_length)
```

A simple function call returns the full maze structure. Alternatively, a maze can be constructed by using the more specific generator functions for the different maze sections, if the desire is to have more control over the shape of the maze.
