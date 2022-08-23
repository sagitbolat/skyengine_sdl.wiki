# Vector representation:

The Sky math module supports 3-dimensional and 4-dimensional **vectors**, each of which is represented with a **float array** of length 3 and 4 respectively. 

**3D vectors** are a union of structs whose members can be accessed as either an **xyz** tuple, an **rgb** tuple, or an **array** of length 3.

**4D vectors** are a union of structs whose members can be accessed as either an **xyzw** tuple, and **rgba** tuple, an array of length 4, or a combination of a **3D vector** struct and a 4th **float**.

Source code for vector representation can be found in **"skymath.h"**

# Useful functions:

## 3D unit vectors:

Unit vector functions are only supported for 3D vectors, however a 4D unit vector can be easily initialized with one of the **initialization functions**.
Function signature | Parameters | Output
---|---|---
Vector3D I_Vector3D() | None | An i-unit vector {1, 0, 0}
Vector3D J_Vector3D() | None | A j-unit vector {0, 1, 0}
Vector3D K_Vector3D() | None | A k-unit vector {0, 0, 1}

## Vector Initialization:

A default way to initialize a vector is as follows:
`Vector3D v = {0}; // the zero vector`

To initialize a vector with a set of values, use one of these functions:

### 3D:
The Vec3(...) function has 3 overloaded variants:
Function signature | Parameters | Output
---|---|---
Vector3D Vec3() | float x, float y, float z | A 3D vector {x, y, z}. Use for initialization.
Vector3D Vec3() | Vector3D v | A 3D vector with the same values as the passed 3D vector 'v'. Use this if you need to copy a 3D vector for any reason.
Vector3D Vec3() | Vector4D v | The 3D vector component of the 4D vector. Use this if you need to truncate the last value of a 4D vector after a matrix transformation.

### 4D:
The Vec4(...) function has 3 overloaded variants:
Function signature | Parameters | Output
---|---|---
Vector4D Vec4() | float x, float y, float z, float w | A 4D vector {x, y, z, w}. Use for initialization.
Vector4D Vec4() | Vector4D v | A 4D vector with the same values as the passed 4D vector 'v'. Use this if you need to copy a 4D vector for any reason.
Vector4D Vec4() | Vector3D v, float w | A 4D vector whose x, y, z components are equal to that of the 3D vector 'v' and the last component equal to float 'w'. Use this if you need a 4D vector to do matrix transformations on.





