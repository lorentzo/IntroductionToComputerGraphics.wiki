### Why we need transforms?
* Basic tool for manipulating geometry.
* To position, reshape and animate objects, lights and cameras.
  * example1: modeling - https://www.youtube.com/watch?v=Hf2esGA7vCc
  * example2: animation - https://www.youtube.com/watch?v=CBJp82tlR3M
* Making sure that calculations are performed in same coordinate system.
  * e.g., light-surface calculations in shading step of rendering.
* Projecting objects onto a plane.
* They are everywhere in Computer Graphics software:
  * Godot: https://docs.godotengine.org/en/stable/classes/class_transform.html
  * Unity: https://docs.unity3d.com/ScriptReference/Transform.html
  * Unreal: https://docs.unrealengine.com/4.27/en-US/BlueprintAPI/Math/Transform/
  * Blender: https://docs.blender.org/manual/en/latest/scene_layout/object/properties/transforms.html
  * GLM: https://github.com/g-truc/glm

### What transforms do?
* **Transform** is operation that takes points, vectors or colors and converts them in some way.
* **Linear transform**: transform that preserves vector addition and scalar multiplication.
  * **Scaling**
  * **Rotation**
* **Translation** is not linear transform: use **affine transforms** (represented by 4x4 matrices)
  * **homogeneous notation** is used for vectors and points
  * Translation, rotation, scaling, reflection and shearing transforms are affine: preserve parallelism of lines but not (necessarily) lengths and angles


### Basic transforms

#### Translation
* Change point location from one to another
* properties, inverse
* rigid-body transform: preserve distance between points and headedness

#### Rotation
* rotates vector/point by given angle around given axis passing through origin: 3 matrices: rotation of theta degrees around x, y, or z axis can be used for rotation around arbitrary axis
* Pivot point is required for determining rotation: object is first translated so that pivot point in the center and then rotation is performed after which object is again transformed so that pivot point is in the same position as before.
* rigid-body transform: preserve distance between points and headedness
* useful for positioning and orienting objects: e.g., orientation matrix - rotation matrix associated with camera view or object that defines its orientation in space: directions for up and forward are needed to define this matrix.

#### Scaling