# Clustering of subsystems:
![](https://user-images.githubusercontent.com/42737215/48975642-b447c680-f09b-11e8-9298-7a1aa773c864.PNG)


# Subsystems list:

1.Picking and unpicking unit

2.Movement unit

3.User interface unit

# Interaction between the subsystems:
|  Sb1  |  Sb2  |  Sb3  |
|-------|------|-------|
|Data| 0       |  1   |
|Material|1  | 0|
|Energy|1  |0 |
|Spatial| 1 | 0|

# Justification

PICKING AND UNPICKING UNIT to USER INTERFACE UNIT(DATA):After picking the cargo, the signal is transfer to user interface i.e. sensing the cargo.

PICKING AND UNPICKING UNIT to MOVEMENT UNIT(MATERIAL):The picked cargo is transfer to the movement unit for shifting it from one building to another building.

PICKING AND UNPICKING UNIT to MOVEMENT UNIT(SPATIAL):These both systems are connected spatially by one degree of freedom.
 

|  Sb2  |  Sb1   |  Sb3  |
|-------|-------|-------|
|Data|1|  0|
|Material|1 | 1 |
|Energy|0 |  0|
|Spatial|1  |0 |

# Justification

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(DATA):After shifting the cargo to the respective destination, the signal is passed through the user interface unit to this unit. 

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(MATERIAL):Shifted cargo is ready to unpick.

MOVEMENT UNIT to USER INTERFACE UNIT(MATERIAL):After successful shifting, the cargo must be leaved.

MOVEMENT UNIT to PICKING AND UNPICKING UNIT(SPATIAL):Both the units are joined spatially by two degrees of freedom.



|  Sb3  |  Sb1  |  Sb2  |  
|-------|-------|-------|
|Data|1 | 1| 
|Material|1 | 0|
|Energy|1 | 1| 
|Spatial|1 | 1|

# Justification


USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(DATA):Data transfer takes place between these two units when input command is given to pick and unpick the cargo.

USER INTERFACE UNIT to MOVEMENT UNIT(DATA):Data transfer takes place between these two units when the input signal/data is given to shift the cargo.

USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(MATERIAL):The cargo is manually placed into the system.

USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(ENERGY):Initially the power is given to these systems.

USER INTERFACE UNIT to MOVEMENT UNIT(ENERGY):The power is needed to shift the cargo successfully.

USER INTERFACE UNIT to PICKING AND UNPICKING UNIT(SPATIAL):These are connected by one degree of freedom.

USER INTERFACE UNIT to MOVEMENT UNIT(SPATIAL):Both movement and user interface units are connected by one degree of freedom.

