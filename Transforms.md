### Why we need transforms?
* Basic tool for manipulating geometry.
* To position, reshape and animate objects, lights and cameras.
* Making sure that calculations are performed in same coordinate system.
  * e.g., light-surface calculations in shading step of rendering.
* Projecting objects onto a plane.

### What transforms do?
* **Transform** is operation that takes points, vectors or colors and converts them in some way.
* **Linear transform**: transform that preserves vector addition and scalar multiplication.
  * **Scaling**
  * **Rotation**
* **Translation** is not linear transform: use **affine transforms** (represented by 4x4 matrices)
  * **homogeneous notation** is used for vectors and points
  * Translation, rotation, scaling, reflection and shearing transforms are affine: preserve parallelism of lines but not (necessarily) lengths and angles


### Basic transforms