# Clustering of subsystems:
![]( https://user-images.githubusercontent.com/42737215/46099380-3f175c80-c1e4-11e8-9bb3-c65888891004.PNG)

# Subsystems list:

1.Picking and unpicking unit

2.Movement unit

3.User interface unit

# Interaction between the subsystems:
|  Sb1  |  Sb2  |  Sb3  |
|-------|------|-------|
|Data| 1       |  1   |
|Material|1  | 0|
|Energy|0  |0 |
|Spatial| 1 | 0|

# Justification

PICKING AND UNPICKING UNIT to MOVEMENT UNIT(DATA):The picking unit is commands to pick the cargo, when it is lifted through rack and pinion mechanism.

PICKING AND UNPICKING UNIT to USER INTERFACE UNIT(DATA):After shifting the cargo to respective destination, we should command to deactivate the system.

PICKING AND UNPICKING UNIT to MOVEMENT UNIT(MATERIAL):The cargo is shifted from picking unit to building unit for further process.

PICKING AND UNPICKING UNIT to MOVEMENT UNIT(SPATIAL):These both systems are connected spatially by one degree of freedom.
 

|  Sb2  |  Sb1   |  Sb3  |
|-------|-------|-------|
|Data|1|  0|
|Material|1 | 1 |
|Energy|0 |  0|
|Spatial|1  |0 |

# Justification

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(DATA):This unit first senses the cargo. And then it transmits the data to pick the cargo.

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(MATERIAL):The sensed cargo is picked. And it transports from one building to another building through rope.

MOVEMENT UNIT to USER INTERFACE UNIT(MATERIAL):After successful shifting, the cargo must be leaved.

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(SPATIAL):Both the units are joined spatially by two degrees of freedom.



|  Sb3  |  Sb1  |  Sb2  |  
|-------|-------|-------|
|Data|1 | 1| 
|Material|1 | 0|
|Energy|1 | 0| 
|Spatial|0 | 1|

# Justification


USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(DATA):Data transfer takes place between these two units when input command is given to pick and unpick the cargo.

USER INTERFACE UNIT to MOVEMENT UNIT(DATA):Data transfer takes place between these two units when the input signal/data is given to sense the cargo.

USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(MATERIAL):The cargo is manually placed into the system.

USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(ENERGY):Initially the power is given to these systems.

USER INTERFACE UNIT to MOVEMENT UNIT(SPATIAL):These are connected by one degree of freedom.

