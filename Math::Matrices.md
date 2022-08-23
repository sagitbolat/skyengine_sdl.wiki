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


#

