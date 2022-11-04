* Motivation
  * applications: game, film, science, engineering, art, etc.
  * Note: this course is not about art, design, game-development, film, visualization in engineering and science domains but it is prerequisite for those once you decide where you see your self. This is important to note since computer graphics is a tool to create beautiful imagery that we have seen, but tool is not enough to create those images! Therefore, if you are interested in applying graphics to specific domain area (game, film, sci-vis, etc.) I encourage you to find time for learning that area as well! 
  * Course project will be the opportunity for you to apply computer graphics to domains you find interesting
* Intuition
  * Taking a photograph from a real world
* Computer graphics: generate images using computer
  * still image -> one image
  * animation -> array of images for given timeline
  * interaction -> array of images generated based on user input
* Generating images using computer
  * Create a 3D scene
  * render a 3D scene
* Creating 3D scene
  * Elements of a 3D scene: objects, light, camera
  * Properties of elements of 3D scene can also vary by time or user interaction!
* Where do objects of 3D scene come from?
  * modeling: manual modeling using DCC tools, procedural modeling, hybrid of manual and procedural modeling
    * hard-surface modeling: rigid bodies such as cars, buildings, etc.
    * organic-surface modeling: soft-bodies such as vegetation
    * volume modeling: clouds, seas
    * VFX (particles)
  * simulation: algorithm which simulates certain phenomena (e.g., fluid simulation -> river stream or clouds formation)
  * real-world capturing: photogrammetry, CT, point-clouds
* how are lights created/simulated?
  * physical lights
  * non-physical lights
* how are cameras created/simulated?
  * pinhole camera
  * lens camera
* Once we have a 3D scene, we can render it!
  * analogy with taking photograph from a real world
  * Creating image based on what virtual camera sees and interaction of 3D objects and light in a 3D scene
  * Rendering methods
    * rasterization
    * ray-tracing
* Animation topics
  * Introducing time component
* Interaction topics
  * Introducing user-input component