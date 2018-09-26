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

|  Sb2  |  Sb1  |  Sb3  |  Sb4  |
|-------|-------|-------|-------|
|Data|1 | 0| 0|
|Material|1 | 0|1 |
|Energy|0 | 0| 0|
|Spatial|1 |1 |0 |

|  Sb3  |  Sb1  |  Sb2  |  Sb4  |
|-------|-------|-------|-------|
|Data| 0| 1|0 |
|Material|1 |0 |0 |
|Energy|0 | 0|0 |
|Spatial| 0|1 | 1|

|  Sb4  |  Sb1  |  Sb2  |  Sb3  |
|-------|-------|-------|-------|
|Data|1 | 1| 1|
|Material|1 | 0|0 |
|Energy|1 | 1| 1|
|Spatial|0 | 1|1 |
