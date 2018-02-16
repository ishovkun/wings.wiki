## Global refinement steps
Positive integer. Defaults to 0. Specifies the number of times global mesh refinement is performed. Each global refinement step divides every cell into 8 equal subcells. \
**Example**
```
Global refinement steps 
5 /
```

## Adaptive refinement steps Deprecated
Adaptive refinement steps keyword specifies the number of refinement steps performed on the cells specified in the Local refinement regions (not implemented and likely to be deprecated) as well as cells within the high saturation gradient regions (not implemented yet) and regions with non-elastic behavior (not implemented yet). Structure: A semicolon-separated list of coordinate-point (double) pairs enclosed parentheses. \
Example
```
Local refinement regions (0,0,0, 1,1,1); (3,3,3,4,4,4) /
```

## Triangulation
Complex keyword, can take various arguments. In the basic case (1) specifies the number of cells in each directions as wells as the span of the mesh. Include options are also available. **Wings** currently supports reading mesh from only .msh (Gmsh format) files.

**Examples:**
* The following example defines a mesh of 10x10x1 cells spanning from (0,0,30) to (30,30,60).
```
Triangulation 10, 10, 1, 0, 0, 30, 30, 30, 60 /
```
* The following example tells **Wings** to read the mesh file in the .msh format.
```
Triangulation gmsh mesh_file.msh / # (currently must not write gmsh, only: Mesh file 
```