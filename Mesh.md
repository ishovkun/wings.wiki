Comples keyword, can take various arguments. In the basic case (1) specifies the number of cells in each directions as wells as the span of the mesh. Include options are also available. **Wings** currently supports reading mesh from only .msh (Gmsh format) files.

Examples:
* The following example defines a mesh of 10x10x1 cells spanning from (0,0,30) to (30,30,60).
```
Mesh 10, 10, 1, 0, 0, 30, 30, 30, 60 /
```
* The following example tells **Wings** to read the mesh file in the .msh format.
```
Mesh gmsh mesh_file.msh / # (currently must not write gmsh, only: Mesh file 
```