**Wings** currently allows for the input in two unit systems: Metric and Field. 
**Wings** currently outputs everything in SI units. 

## Nota bene:
**Wings** uses exactly the following conversion unit constants: \
1 Da (aka [darcy](https://en.wikipedia.org/wiki/Darcy_(unit))) = 9.869233<sup>-13</sup> m<sup>2</sup> (1 md = 10<sup>-3</sup> Da), \
1 ft (aka [foot](https://en.wikipedia.org/wiki/Foot_(unit))) = 0.3048 m, \
1 [day](https://en.wikipedia.org/wiki/Day) (you know, the period of the Earth turnaround) = 86400 s, \
1 [bl](https://en.wikipedia.org/wiki/Barrel_(unit)#Oil_barrel) (aka stb = stock tank barrel/us oil barrel) = 0.158987294928 m<sup>3</sup>, \
1 cP (aka [centipoise](https://en.wikipedia.org/wiki/Poise)) = 10<sup>-3</sup>, \
1 [psi](https://en.wikipedia.org/wiki/Pounds_per_square_inch) = 6894.76 Pa, \
**[Gravity constant](https://en.wikipedia.org/wiki/Gravity_of_Earth)** = 9.80665 m/s<sup>2</sup>.

## Metric
This unit system is almost equivalent to the standard SI system with the exception of permeability, which is measured in milidarcies.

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
* Permeability: md
* Young's modulus (value entry): Pa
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
* Schedule (value entry): fluid (water/oil) rate in stb<sup>3</sup>/day, gas rate in ft<sup>3</sup>/day, pressure in Pa
### Equation data section
* All bitmap keywords (coord entry): coordinates in ft
    * Permeability
    * Porosity
    * Young's modulus
    * Poisson's ratio
* Permeability: md
* Young's modulus (value entry): psi
* Density: lb<sub>m</sub>/ft<sup>3</sup>
    * Density water
    * Density oil
    * Density gas
* PVT properties 
    * Pressure: psi
    * Compressibility: 1/psi
    * Viscosity: cPa
    * PVT water
    * PVT oil
    * PVT gas
### Solver 
* Minimum time step: day
* T max: day