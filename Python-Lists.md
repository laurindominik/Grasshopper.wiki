Welcome to the Grasshopper wiki!

### Last item of a list
`numbers = [2, 5, 2.5, 7, 8]`
`number1 = numbers[-1]`

### Create List with Panel
1. Type in items of list in Panel
2. Right click on Panel --> Multiline Data

## Geometry - Python
`import ghpythonlib.components as gh`

### Move Geometry

`my_move = gh.Move(geometry, transform)`    
`o_geometry = my_move[0]`  
`o_transform = my_move [1]`  
Right click geometry --> Type hint --> Geometry Base  
Right click transform --> Type hint --> Vector3D