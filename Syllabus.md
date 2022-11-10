## 1 Motivation: 
https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Motivation
* What is Computer Graphics.
* What can be done with computer graphics. Applications.
* About the course.
* Intuition about image generation.

## 2 Overview of computer image generation

### 3D scene
  * Elements that make up virtual environment from which image is generated
  * cameras; simple camera model: pinhole
  * lights; simple light model: point light
  * models/objects: triangulated mesh with simple material
 
### Rendering:
  * process of producing an image from the description of a 3D scene 
  * calculating color of pixels in raster image based on light-matter interaction of visible objects in the scene
  * perspective projection
  * visibility
  * light transport
  * shading
  * Implementations:
    * raytracing
    * rasterization

### Image
* Computers are discrete and produce raster images: array of pixels - quantization and approximation

### Minimal image generation example: creation of 3D scene and rendering
  * GPU rasterization: python OpenGL or ThreeJS
  * Raytracing: https://raytracing.github.io/books/RayTracingInOneWeekend.html

### Literature:
* https://www.scratchapixel.com/lessons/3d-basic-rendering/rendering-3d-scene-overview/computer-discrete-raster

## 3 Foundations of 3D scene modeling

* Motivate with applications

### 3D models
Foundations of surface geometry
* Mesh - https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Geometry-and-Mesh
* Curves and curved surfaces - https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Curves-and-Curved-Surfaces

Foundations of surface material: https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Foundations-on-Surface-Material

### Light sources
Light sources Foundation: https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Foundations-of-Light-Sources-Modeling

### Camera
Foundations of camera modeling: https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Foundation-of-Camera-Modeling

### Transforms: 
* https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Transforms

## 4 Foundations of rendering
* Motivate with applications
* Analogy: taking photograph from a real world; interaction of objects and light
* rendering equation
* Rendering approaches solving rendering equation
* real-time/interactive vs offline. Global illumination.
* Practical rendering approaches: raytracing and rasterization
  * anti-aliasing and pixel sampling

### Foundations of Raytracing
Image generation using raytracing: https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Foundations-of-Raytracing

### Graphics pipeline
Image generation using Graphics Pipeline (GPU): https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Graphics-Rendering-Pipeline-on-GPU

## 5 Foundations of Images and post-processing
* Motivate with applications
* vector vs raster images
* image formation: sampling and reconstruction
* color; LDR; HDR
* pixels
* basics of postprocessing
  * tonemapping

## 6 More on 3D scene modeling

* Motivate with applications

### More on objects in 3D scene
* Other sources of 3D models
* alternative geometry representations
  * SDFs
  * Voxels
  * Skybox
  * Sprites
  * Billboarding
  * Particles
  * Points
* surface material modeling
  * BSDFs, PBR Textures
  * Noise and procedural textures
  * material (substance) (Book: Digital modeling of material appearance) & [Adobe PBR materials guide](https://substance3d.adobe.com/tutorials

### More on light modeling
* physical and non-physical lights
* emissive surfaces/area lights
  * shadow depends on light size
* sun and sky

### More on camera modeling
* lenses
* depth of field 
* motion blur

### Physics  
* Kinematics
* collision detection
* fluid simulation
* rigid body simulation
* cloth simulation
* hair simulation

### Animation
  * Introducing time component

### Interaction
  * Introducing user-input component

## 7 More on Rendering

* Motivate with applications
* Acceleration datastructures and algorithms
* More on Ray-tracing
  * BSDF
  * path-tracing
  * metropolis
  * Importance sampling
* More on Rasterization
  * shadows 
* Other global illumination methods:
  * radiosity
  * photon mapping
* Photo-realistic rendering vs NPR
* Volumetric rendering
 * light scattering
 * sky rendering
 * translucent surfaces
 * sub-surface scattering

## 8 More on Raster images and Post-processing
* Motivate with applications
* Operations made on rendered image:
  * image-processing

  



