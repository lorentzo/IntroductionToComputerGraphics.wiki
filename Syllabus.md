## Motivation: 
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
## Overview of computer image generation
* https://www.scratchapixel.com/lessons/3d-basic-rendering/rendering-3d-scene-overview/computer-discrete-raster
* Computers are discrete and produce raster images: array of pixels - quantization and approximation
* 3D scene: elements that make up virtual environment
  * cameras, simple camera model: pinhole
  * lights, simple light model: point light
  * objects 
    * geometry representation: triangulated mesh. Why triangles? Good discussion: https://www.youtube.com/watch?v=CoGo_3C7xR0&t=11703s&ab_channel=High-PerformanceGraphics
    * simple material: diffuse
* Rendering: calculating color or raster image pixels based on light-matter interaction of visible objects in the scene
  * perspective projection
  * visibility
  * light transport
  * shading
* Minimal image generation example: creation of 3D scene and rendering
  * GPU rasterization: python OpenGL or ThreeJS
  * Raytracing: https://raytracing.github.io/books/RayTracingInOneWeekend.html
## Introduction to geometry and mesh representations
* polygonal techniques: RTR ch 16
* sources of 3D data
* triangles
* geometry (shape): https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/geometry
  /courses/the-pbr-guide-part-1)
*  Subdivision surfaces and displacement 
* How to create objects for a 3D scene?
  * modeling: manual modeling using DCC tools, procedural modeling, hybrid of manual and procedural modeling
    * hard-surface modeling: rigid bodies such as cars, buildings, etc.
    * organic-surface modeling: soft-bodies such as vegetation
    * volume modeling: clouds, seas
    * VFX (particles)
  * simulation: algorithm which simulates certain phenomena (e.g., fluid simulation -> river stream or clouds formation)
  * real-world capturing: photogrammetry, CT, point-clouds
    * https://alicevision.org/
    * https://www.matthewtancik.com/nerf
## Transforms: 
* https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Transforms
## Curves and curved surfaces
https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Curves-and-Curved-Surfaces
## Raster Images
* image formation: sampling and reconstruction
* color
* pixels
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
* collision detection
* fluid simulation
* rigid body simulation
* cloth simulation
* hair simulation
## Animation topics
  * Introducing time component
## Interaction topics
  * Introducing user-input component