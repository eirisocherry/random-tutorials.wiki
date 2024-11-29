<details>
<summary> Converting rotations between different applications </summary>
<br>

<details>
<summary> >>> CSGO to Blender (easy / example / detailed guide) </summary>
<br>

1. Take pictures in both CSGO and Blender, where an object with zero rotations faces the same direction  
![csgo_axis](https://github.com/user-attachments/assets/7ca39964-cb4c-41e5-97bf-60a1bbb3a211)  
![blender](https://github.com/user-attachments/assets/08aa5a0d-d116-4871-b647-1839f9881e0b)  
2. In the 1st column write CSGO XYZ axis, in the 2nd write CSGO XYZ axis using blender axis
```
[Table 1] [CSGO axis/rotations]
CSGO -> Blender
X    -> -Y
Y    ->  X
Z    ->  Z
```
3. Get blender's euler rotation order and sort CSGO column so it matches the order
```
[Table 2] [2nd column = blender's rotation applying order]
CSGO -> Blender (sorted by blender's YXZ euler order)
Y    ->  X
X    -> -Y
Z    ->  Z
```
4. Duplicate the [Table 1], flip it and move minuses, so the 1st column is blender's XYZ axis 
```
[Table 3] [Blender axis/rotations]
Blender <- CSGO
X       <-  Y
Y       <- -X
Z       <-  Z
```
5. The 2nd column of the [Table 3] is the order for blender rotations
```
// Java Script example

// Calculate CSGO XYZ rotations
let csgo_pyr = [31.571947, 167.327957, 80.460106]; // Pitch Yaw Roll rotations
let csgo_xyz_rot = [csgo_pyr[2], csgo_pyr[0], csgo_pyr[1]]; // X Y Z rotations

// Get blender rotations (writing in YXZ order)
let blender_xyz_rot = [csgo_xyz_rot [1], -csgo_xyz_rot [0], csgo_xyz_rot[2]]; 
```
6. Read the 2nd column of the [Table 2] to get the order that you need to apply rotations in  
In my case, I need to apply rotations in XYZ order  

<br>
</details>



<details>
<summary> >>> BO2 to After Effects </summary>
<br>

![bo2](https://github.com/user-attachments/assets/e6d0d862-32cf-419c-a522-1fc122d9882d)  
![ae_axis](https://github.com/user-attachments/assets/5ba67549-62f3-4999-86fe-f26efe22ba5e)  
```
// BO2 -> AE
// X   ->  Z
// Y   -> -X
// Z   -> -Y

// BO2 -> AE (Sorted by AE ZYX Euler)
// Z   -> -Y
// Y   -> -X
// X   ->  Z
// Apply order = YXZ (y orientation -> x rotation -> z rotation)

// AE  -> BO2
// X   -> -Y
// Y   -> -Z
// Z   ->  X
// AE rotation = BO2[-Y, -Z, X];
```

<br>
</details>

<br>
</details>



<details>
<summary> Axis collection </summary>
<br>

### CSGO
XYZ Euler  
![csgo_axis](https://github.com/user-attachments/assets/7ca39964-cb4c-41e5-97bf-60a1bbb3a211)  

### After Effects
Orientation = ZYX Euler  
Rotation = ZYX Euler  
![ae_axis](https://github.com/user-attachments/assets/5ba67549-62f3-4999-86fe-f26efe22ba5e)  

### BO2
![bo2](https://github.com/user-attachments/assets/e6d0d862-32cf-419c-a522-1fc122d9882d)  

### Blender
You can specify any Euler  
![blender](https://github.com/user-attachments/assets/08aa5a0d-d116-4871-b647-1839f9881e0b)  

<br>
</details>

