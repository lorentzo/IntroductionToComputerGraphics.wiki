## Motivation: 
* Computer Graphics is about generating images with computer
  * applications: 
    * games: array of images generated based on user input
    * film/animation: array of images for given timeline
    * science visualization: https://www.youtube.com/watch?v=adhTmwYwOiA
    * engineering: 
    * art: https://refikanadol.com/
  * Note: this course is not about art, design, game-development, film, visualization in engineering and science domains but it is prerequisite for those once you decide where you see your self. This is important to note since computer graphics is a tool to create beautiful imagery that we have seen, but tool is not enough to create those images! Therefore, if you are interested in applying graphics to specific domain area (game, film, sci-vis, etc.) I encourage you to find time for learning that area as well! 
  * Course project will be the opportunity for you to apply computer graphics to domains you find interesting
* Intuition
  * Taking a photograph from a real world: objects, lights, camera and optics
## Generating images using computer - Minimal working example: creation of 3D scene and rendering
  * GPU rasterization: python OpenGL or ThreeJS
  * Raytracing: https://raytracing.github.io/books/RayTracingInOneWeekend.html
## Creating 3D scene
  * Elements of a 3D scene: objects, light, camera
  * Properties of elements of 3D scene can also vary by time or user interaction!
## Elements in 3D scene have transforms: 
* https://github.com/lorentzo/IntroductionToComputerGraphics/wiki/Transforms
## Objects in 3D scene have:
  * geometry (shape)
  * material (Book: Digital modeling of material appearance)
## Where do objects of 3D scene come from?
  * modeling: manual modeling using DCC tools, procedural modeling, hybrid of manual and procedural modeling
    * hard-surface modeling: rigid bodies such as cars, buildings, etc.
    * organic-surface modeling: soft-bodies such as vegetation
    * volume modeling: clouds, seas
    * VFX (particles)
  * simulation: algorithm which simulates certain phenomena (e.g., fluid simulation -> river stream or clouds formation)
  * real-world capturing: photogrammetry, CT, point-clouds
    * https://alicevision.org/
    * https://www.matthewtancik.com/nerf
## how are lights created/simulated?
  * physical lights
  * non-physical lights
## how are cameras created/simulated?
  * pinhole camera
  * lens camera
## Once we have a 3D scene, we can render it!
  * analogy with taking photograph from a real world; how images are created
  * Creating image based on what virtual camera sees and interaction of 3D objects and light in a 3D scene
  * Rendering methods
    * rasterization
    * ray-tracing
## Animation topics
  * Introducing time component
## Interaction topics
  * Introducing user-input component