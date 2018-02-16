Wells specified with only one coordinate point are vertical and assigned in only one cell.
Several wells are separated by semicolons.
 
Examples: \
* This defines a vertical well entitled "A" with radius 0.5. The span of the well is one cell. \
```
Wells
A, 0.5,
200, 100, 0.0;
/
```
* The following example defines a horizontal well "B" with radius 0.01 that has the toe in (1.5, 2.5, 0.0)
and the heel in (2.5, 1.5, 0.0). The placement of the wellbore in the cells depend on the current domain discretization. It is not static due to mesh adaptivity. 
```
Wells
B, 0.01,
1.5, 2.5, 0.0,
2.5, 1.5, 0.0; /
```
* Specifying several wells: \
```
Wells
A, 0.5,
200, 100, 0.0;
B, 0.01,
1.5, 2.5, 0.0,
2.5, 1.5, 0.0; /
```