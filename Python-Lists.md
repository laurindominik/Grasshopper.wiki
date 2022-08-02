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

## Math - Formulas
`import ghpythonlib.components as gh`  
`import math as ma`  

`vertices = gh.DeconstructMesh(mesh)[0]`  
`for i in range(len(vertices)):`  
    `x = gh.Deconstruct(vertices[i])[0]`  
    `y = gh.Deconstruct(vertices[i])[1]`  
    `z = a*(ma.pi*n*x)*ma.sin(ma.pi*m*x)*ma.sin(ma.pi*n*y)`  
    `vertices[i] = gh.ConstructPoint(x, y, z)`  
`faces = gh.DeconstructMesh(mesh)[1]` #Get faces from mesh  
`new_mesh = gh.ConstructMesh(vertices, faces)` #Generate new mesh  