# Matrix Representation

A Matrix is represented with a union (Matrix4x4) of either a **4x4 2-dimensional array** of floats or a 1-dimensional float **array of size 16**.

The values are stored **row-major**, meaning that the rows are contiguous.

# Identity Matrix

The Identity matrix function is an inline function. Returns a new Matrix4x4

Function Signature | Parameters | Output
---|---|---
Matrix4x4 Identity() | None | Returns the identity matrix.

# Matrix Multiplication

Two matrices can be multiplied with the multiplication operator (*):

Operator | Operand 1 | Operand 2 | Output
---|---|---|---
* | Matrix4x4 | Matrix4x4 | Output the product of the two matrices. The output is a Matrix4x4.

* The multiplication is **not commutative**.
* Matrix multiplication can be used to combine multiple atomic transformation matrices into a single transformation matrix by multiplying the atomic transformation matrices together.


# Atomic Transformations

The three atomic transformation possible are translation, scaling, and rotating. Note that rotating with an atomic transformation is not recommended, as [Quaternions](https://github.com/sagitbolat/skyengine_sdl/wiki/Math::Quaternions) handle rotation much better.

Below is a table of functions used to apply atomic transformations on a matrix:

Function Signature | Parameters | Output
---|---|---
Matrix4x4 Translate(...) | Matrix4x4 A, Vector3D transform | Returns a transformation matrix that represents a translation by the values of a vector.
Matrix4x4 Scale(...) | Matrix4x4 A, Vector3D transform | Returns a transformation matrix that represents a scaling by the values of a vector.
Matrix4x4 Rotate(...) | Matrix4x4 A, Vector3D transform | Returns a transformation matrix that represents a rotation by the values of a vector. **Not recommended for use, instead look at [Quaternions](https://github.com/sagitbolat/skyengine_sdl/wiki/Math::Quaternions).**

## Applying Transformations using Transform Function:

Once you have a transformation matrix that represents any number of atomic transformations, you can apply that matrix to a Vector3D.

In order to do that, first convert your Vector3D into a vector4D whose xyz components are the same, and the w component is 1. Then apply the following function:

Function Signature | Parameters | Output
---|---|---
Vector4D Transform(...) | Vector4D v, Matrix4x4 T | Returns a transformed version of vector 'v'.

## Applying Transformations Using Vector-Matrix Multiplication:

If you have a Vector3D and a transformation matrix, you can directly transform said vector by multiplying it with the transform matrix. Note that the multiplication is **not commutative**.

Note that multiplying a Vector4D by a transformation matrix will have the same result as calling the Transform(...) function.
Operator | Operand 1 | Operand 2 | Output
---|---|---|---
* | Vector3D | Matrix4x4 | Returns a Vector3D that is transformed by the matrix. **This is the preferred way of obtaining a transformed vector**.
* | Vector4D | Matrix4x4 | Returns a Vector4D that is transformed by the matrix. To get the Vector3D simply access the xyz component of the 4D vector (ignore the w component).


## Code examples of applying transformations

**Translation**
```
Vector3D translation_vector = Vec3(1, 0, 0);    // This represents a translation in the positive direction along the x axis.

Vector3D vector = Vec3(0, 2, 0);                // This is the point to be translated.

Matrix4X4 T = Identity();                       // The transform matrix. The identity matrix represents no transformation.


T = Translate(T, translation_vector);   // The matrix T is now a translation matrix that moves a point 1 step in the positive direction along the x axis.


vector = vector * T;     // vector is now translated by the transformation vector. It is now {1, 2, 0}.
```