## General
* Camera in 3D scene is required to specify information for "recording" an 2D image from a 3D scene.
* Simplest camera model is Pinhole Camera Model.
* More complex camera models (e.g., thin-lens, fish-eye or multi-lens [example](https://github.com/appleseedhq/appleseed/wiki/Built-in-Entities#4-built-in-camera-models)) are building on concept of Pinhole camera.
* The most important function of the camera is to define the portion of the scene that will be recorded onto the film.
  * This is called viewing volume.
  * For ray-tracing, camera is used to generate `viewing rays` which contribute to final image
  * For rasterization, viewing volume is used to determine which geometry is visible, which is than `projected` on camera plane.
* Pinhole camera is simple to model, but neglects important effects that lenses have on light passing through them that occur with real cameras. 
  * For example, everything rendered with a pinhole camera is in sharp focus
  * modeling effect of lenses is important for accurately simulating the radiometry of image formation. 
  * Camera lens systems also introduce various aberrations that affect the images that they form:
    * `Vignetting` causes a darkening toward the edges of images due to less light making it through to the edges of the film or sensor than to the center
    * `pincushion or barrel distortion` causes straight lines to be imaged as curves

## Pinhole Camera Model
* Pinhole camera is light-tight box with a tiny hole at one end. When the hole is uncovered, light enters this hole and falls on a piece of photographic paper that is affixed to the other end of the box. Very long exposure times are necessary to get enough light on the film to form an image. 
* Connecting the pinhole to the edges of the film creates a double pyramid that extends into the scene. Objects that are not inside this pyramid cannot be imaged onto the film.
  * This defines a region of space that can potentially be imaged onto the film as the viewing volume. 
* Another way to think about the pinhole camera is to place the film plane in front of the pinhole but at the same distance
  * In this case, pinhole is called the `eye`
  * This is the abstraction that we are using for simulation.
* Pinhole camera defines pyramidal viewing volume
  * During ray-tracing, it is used to generate rays that travel along the vector between the pinhole and a point on the film, only those rays can contribute to that film location. The pinhole is used as the origin and the vector from the pinhole to the near plane as the ray’s direction. 
  * During rasterization, pyramidal viewing volume is used to determine which objects should be projected onto camera plane


## Literature
* PBRT:
  * https://www.pbr-book.org/3ed-2018/Introduction/Photorealistic_Rendering_and_the_Ray-Tracing_Algorithm#Cameras
  * https://www.pbr-book.org/3ed-2018/Camera_Models
* ScratchAPixel: https://www.scratchapixel.com/lessons/3d-basic-rendering/3d-viewing-pinhole-camera