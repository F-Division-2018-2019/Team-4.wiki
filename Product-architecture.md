# Clustering of subsystems:
![]( https://user-images.githubusercontent.com/42737215/46099380-3f175c80-c1e4-11e8-9bb3-c65888891004.PNG)

# Subsystems list:

1.Picking and unpicking unit

2.Movement(1) between buildings unit

3.Movement(2) between floors unit

4.User interface unit

# Interaction between the subsystems:
|  Sb1  |  Sb2  |  Sb3  |  Sb4  |
|-------|-------|-------|-------|
|Data| 1    | 0    |  1   |
|Material|1 |0 | 0|
|Energy|0 |0 |0 |
|Spatial| 1|0 | 0|

# Justification

PICKING AND UNPICKING UNIT to MOVEMENT(1) BETWEEN BUILDINGS UNIT(DATA):The picking unit is commands to pick the cargo, when it is lifted through rack and pinion mechanism.

PICKING AND UNPICKING UNIT to USER INTERFACE UNIT(DATA):After shifting the cargo to respective destination, we should command to deactivate the system.

PICKING AND UNPICKING UNIT to MOVEMENT(1) BETWEEN BUILDINGS UNIT(MATERIAL):The cargo is shifted from picking unit to building unit for further process.

PICKING AND UNPICKING UNIT to MOVEMENT(1) BETWEEN BUILDINGS UNIT(SPATIAL):These both systems are connected spatially by one degree of freedom.
 

|  Sb2  |  Sb1  |  Sb3  |  Sb4  |
|-------|-------|-------|-------|
|Data|1| 0| 0|
|Material|1 | 0|1 |
|Energy|0 | 0| 0|
|Spatial|1 |1 |0 |

# Justification

MOVEMENT(1) BETWEEN BUILDINGS UNIT to PICKING AND UNPICKING UNIT(DATA):This unit first senses the cargo. And then it transmits the data to pick the cargo.

MOVEMENT(1) BETWEEN BUILDINGS UNIT to PICKING AND UNPICKING UNIT(MATERIAL):The sensed cargo is picked. And it transports from one building to another building through rope.

MOVEMENT(1) BETWEEN BUILDINGS UNIT to USER INTERFACE UNIT(MATERIAL):After successful shifting, the cargo must be leaved.

MOVEMENT(1) BETWEEN BUILDINGS UNIT to PICKING AND UNPICKING UNIT(SPATIAL):Both the units are joined spatially by two degrees of freedom.

MOVEMENT(1) BETWEEN BUILDINGS UNIT to MOVEMENT(2) BETWEEN FLOORS UNIT(SPATIAL):These are overlapping one over the other and do not have degree of freedom.


|  Sb3  |  Sb1  |  Sb2  |  Sb4  |
|-------|-------|-------|-------|
|Data| 0| 1|0 |
|Material|1 |0 |0 |
|Energy|0 | 0|0 |
|Spatial| 0|0 | 1|

# Justification
 
MOVEMENT(2) BETWEEN FLOORS UNIT to MOVEMENT(1) BETWEEN BUILDINGS UNIT(DATA):The data is to be given from floor unit, to move the cargo according to the direction or to change the direction.

MOVEMENT(2) BETWEEN FLOORS UNIT to PICKING AND UNPICKING UNIT(MATERIAL):The cargo is shifted from floor unit to unpicking unit, to leave the cargo.

MOVEMENT(2) BETWEEN FLOORS UNIT to USER INTERFACE UNIT(SPATIAL):These are connected spatially by one degree of freedom.


|  Sb4  |  Sb1  |  Sb2  |  Sb3  |
|-------|-------|-------|-------|
|Data|1 | 1| 1|
|Material|1 | 0|0 |
|Energy|1 | 0| 0|
|Spatial|0 | 1|1 |

# Justification


USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(DATA):Data transfer takes place between these two units when input command is given to pick and unpick the cargo.

USER INTERFACE UNIT to MOVEMENT(1) BETWEEN BUILDINGS UNIT(DATA):Data transfer takes place between these two units when the input signal/data is given to sense the cargo.

USER INTERFACE UNIT to MOVEMENT(2) BETWEEN FLOORS UNIT(DATA):Data transfer takes place between these two units when the input floor info is given to shift the cargo according to respective destination.

USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(MATERIAL):The cargo is manually placed into the system.

USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(ENERGY):Initially the power is given to these systems.

USER INTERFACE UNIT to MOVEMENT(1) BETWEEN BUILDINGS UNIT(SPATIAL):These are connected by one degree of freedom.

USER INTERFACE UNIT to MOVEMENT(2) BETWEEN FLOORS UNIT(SPATIAL):Both the units are joined spatially by one degree of freedom.
