## General
* Camera in 3D scene is required to specify information for "recording" an 2D image from a 3D scene.
* Simplest camera model is Pinhole Camera Model.
* More complex camera models (e.g., thin-lens, fish-eye or multi-lens [example](https://github.com/appleseedhq/appleseed/wiki/Built-in-Entities#4-built-in-camera-models)) are building on concept of Pinhole camera.

## Pinhole Camera Model
* Pinhole camera is light-tight box with a tiny hole at one end. When the hole is uncovered, light enters this hole and falls on a piece of photographic paper that is affixed to the other end of the box. Very long exposure times are necessary to get enough light on the film to form an image. 

## Literature
* PBRT:
  * https://www.pbr-book.org/3ed-2018/Introduction/Photorealistic_Rendering_and_the_Ray-Tracing_Algorithm#Cameras
  * https://www.pbr-book.org/3ed-2018/Camera_Models
* ScratchAPixel: https://www.scratchapixel.com/lessons/3d-basic-rendering/3d-viewing-pinhole-camera