## Minimum time step
This value is used
* as the first time step of the simulation (?). 
* as the lower time step limit. Sometimes, **Wings** truncates the time step in order to achieve convergence.
Affected by the unit systems (seconds in Metric, days in Field).
**Example**:
```
Minimum time step    1e-5 /
```

## T max
Double. This value specifies the whole period for the computation. Affected by the unit systems (seconds in Metric, days in Field).
**Example**:
```
T max                100 /
```

## FSS tolerance
Double. A tolerace value used in fixed-stress split iterations.
**Example**:
```
FSS tolerance        1e-8 /
```

## Max FSS steps
Integer. The upper limit of fixed-stress split iterations.
**Example**:
```
Max FSS steps        30 /
```

## Linear solver solid
String. Can be Direct and CG (conjugate gradient).
**Example**:
```
Linear solver solid  Direct /
```

## Linear solver fluid
String. Can be Direct and CG (conjugate gradient).
**Example**:
```
Linear solver fluid  CG /
```