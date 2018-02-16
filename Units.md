**Wings** currently allows for the input in two unit systems: Metric and Field. 
**Wings** currently outputs everything in SI units. 

## Metric
This unit system is almost equivalent to the standard SI system with the exception of permeability, which is measured in milidarcies. (1 md = 9.869233e-16 m<sup>2</sup>).

Affected keywords:
### Mesh section
* Mesh file: coordinates in m
* Make mesh: coordinates in m
### Well data section
* Wells (radius entry): radius in m
* Wells (points entry): points in m
* Schedule (value entry): rate in m<sup>3</sup>/s, pressure in Pa
### Equation data section
* All bitmap keywords (coord entry): coordinates in m
    * Permeability
    * Porosity
    * Young's modulus
    * Poisson's ratio
* Density: kg/m<sup>3</sup>
    * Density water
    * Density oil
    * Density gas
* PVT properties 
    * Pressure: Pa
    * Compressibility: 1/Pa
    * Viscosity: Pa-s
    * PVT water
    * PVT oil
    * PVT gas
### Solver 
* Minimum time step: s
* T max: s

## Field
This unit system tries to mimic the conventional units used in Petroleum Engineering.
**Affected keywords**:
### Mesh section
* Mesh file: coordinates in ft
* Make mesh: coordinates in ft
### Well data section
* Wells (radius entry): radius in ft
* Wells (points entry): points in ft
* Schedule (value entry): fluid ()rate in m/s, pressure in Pa
### Equation data section
* All bitmap keywords (coord entry): coordinates in m
    * Permeability
    * Porosity
    * Young's modulus
    * Poisson's ratio
* Density: kg/m<sup>3</sup>
    * Density water
    * Density oil
    * Density gas
* PVT properties 
    * Pressure: Pa
    * Compressibility: 1/Pa
    * Viscosity: Pa-s
    * PVT water
    * PVT oil
    * PVT gas
### Solver 
* Minimum time step: s
* T max: s

## Field
This unit system is almost equivalent to the standard SI system with the exception of permeability, which is measured in milidarcies. (1 md = 9.869233e-16 m<sup>2</sup>).

Affected keywords:
### Mesh section
* Mesh file: coordinates in m
* Make mesh: coordinates in m
### Well data section
* Wells (radius entry): radius in m<sup>2</sup>
* Wells (points entry): points in m
* Schedule (value entry): rate in m/s, pressure in Pa
### Equation data section
* All bitmap keywords (coord entry): coordinates in m
    * Permeability
    * Porosity
    * Young's modulus
    * Poisson's ratio
* Density: kg/m<sup>3</sup>
    * Density water
    * Density oil
    * Density gas
* PVT properties 
    * Pressure: Pa
    * Compressibility: 1/Pa
    * Viscosity: Pa-s
    * PVT water
    * PVT oil
    * PVT gas
### Solver 
* Minimum time step: s
* T max: s

## Field
