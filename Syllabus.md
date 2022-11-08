## 1 Motivation: 
* Computer Graphics is about generating images with computer
    * games: array of images generated based on user input
    * film/animation: array of images for given timeline
    * science visualization: https://www.youtube.com/watch?v=adhTmwYwOiA
    * engineering: 
    * art: https://refikanadol.com/
* Ability to understand nature, incorporate science and art with technology to create virtual environments that exist or never could existed. 
* Note: this course is not about art, design, game-development, film, visualization in engineering and science domains but it gives foundations for making those with right domain knowledge. Computer graphics is a tool to create beautiful imagery but tool alone is not enough to create those images! Therefore, if you are interested in applying graphics to specific domain area (game, film, sci-vis, etc.) I encourage you to obtain domain knowledge as well! 
  * Course project will be the opportunity for you to apply computer graphics to domains you find interesting
* Intuition
  * Taking a photograph from a real world: objects, lights, camera and optics
## 2 Overview of computer image generation

### 3D scene
  * Elements that make up virtual environment from which image is generated
  * cameras; simple camera model: pinhole
  * lights; simple light model: point light
  * models/objects: triangulated mesh with simple material
 
### Rendering: 
  * calculating color or raster image pixels based on light-matter interaction of visible objects in the scene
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

### Scene models
* Foundation of geometry: 
  * triangular mesh - https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Geometry-and-Mesh
  * Curves and curved surfaces - https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Curves-and-Curved-Surfaces
* Foundation of material
  * Normals, textures

### Light
* Foundations of light: color and intensity
* sources of light
* fundamental light models: point, directional

### Camera
* Foundations of camera modeling
* Pinhole camera

### Transforms: 
* https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Transforms

## 4 Foundations of rendering

* Rendering approaches
* rendering equation

### Raytracing
* Ray generation
* Intersection
* Shading
* Simple Light transport

### Graphics pipeline
* pipeline stages

## Images and post-processing
* vector vs raster images
* image formation: sampling and reconstruction
* color; LDR; HDR
* pixels
* basics of postprocessing
  * tonemapping

## Camera in 3D scene
  * pinhole camera
  * lens camera
## Light in 3D scene
* sources of light
* light modeling: physical lights vs non-physical lights
## Materials
* material (substance) (Book: Digital modeling of material appearance) & [Adobe PBR materials guide](https://substance3d.adobe.com/tutorials
* Reflection models 
* Textures
## Shading
* light-matter interaction
## Rendering
* Analogy: taking photograph from a real world; interaction of objects and light
* Rendering equation
* Rendering methods: real-time/interactive vs offline. Global illumination.
## Rendering: ray-tracing
  * perspective
  * visibility
  * shading
## Rendering: rasterization
* Graphics pipeline: https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Rendering-on-GPU
## Post-processing
* Operations made on rendered image:
  * tone mapping
  * image-processing
## Beyond polygons: Alternative representations of geometry
  * SDFs
  * Voxels
  * Skybox
  * Sprites
  * Billboarding
  * Particles
  * Points
## Volumetric rendering
* light scattering
* sky rendering
* translucent surfaces
* sub-surface scattering
## Physics
* Kinematics
* collision detection
* fluid simulation
* rigid body simulation
* cloth simulation
* hair simulation
## Animation topics
  * Introducing time component
## Interaction topics
  * Introducing user-input component