# Intro

Student can choose:
* Predefined project
* Custom project

Predefined projects are separated by layers of abstraction and expected outcomes.

# Predefined projects

## Low level (mostly coding and low-level APIs - focus on rendering)

### Write ray-tracing-based renderer (CPU)

Any language (e.g., C++, Pyhton)

Tasks:
1. Define camera
2. Define shape: analytic sphere (positioning and intersection information)
3. Define light: shape with emissive material
4. Define object: shape with diffuse material
5. Define more complex shape (positioning and intersection information)
6. Material system: diffuse, specular, glossy
7. Animated shape
8. Small 3D scene with all elements.

### Write rasterization-based renderer (GPU)

Any language (e.g., Python or C++). 

Any API (e.g., OpenGL or WebGL)

Tasks:
1. Define camera
2. Use assimp (or other importer/exporter) library for importing sphere triangulated shape
3. Create point light
4. Write vertex buffers for imported shape
5. Write vertex shader program
6. Write fragment shader program
7. Add camera movement
8. Add material library: diffuse, specular, glossy
9. Write textures
8. Small 3D scene with all elements.

### Results and Outcomes:

Results:
* Code
* Write documentation: code, usage, project explanation, work process, developed methods, results, future work.
* Upload your code, documentation and results on Git host: GitHub, GitLab, BitBucket, etc. Write readme for how to run the code.

Outcomes:
1. Understanding rendering pipeline
2. Understanding how 3D scene elements are represented: lights, cameras, objects

## High level (mostly working with modeling tools or higher level APIs - focus on modeling)

### Outcomes:
1. Understanding rendering pipeline
2. Understanding how 3D scene elements are represented: lights, cameras, objects

Work using existing APIs on bit higher level for 3D scene modeling!
* Write documentation
* Upload your code/result on Git host: GitHub, GitLab, BitBucket, etc.
* Use sketchfab (https://sketchfab.com/) for showing models

#### Interaction, animation and rendering features 
* Model and animate objects in DCC Tool (e.g., Blender)
* Export and create a scene in Three.JS, Unity, Godot or Unreal
* Create interaction with 3D scene or rendering style using API

#### Procedural material modeling
* Create materials using scattering functions, image and procedural textures using Blender, Godot, Unity or Unreal node/shader system

#### Procedural shape modeling
* Geometry nodes in Blender/Houdini
* Python geometry modeling: Blender, Maya

#### Environmental FX animation using physics solvers: Blender/Houdini
* Fluids: liquids, gases
* Rigid bodies
* Cloth
* Hair
* Fracture

#### Complex shape modeling
* Characters, environments, assets
* Curved and subdivision surfaces: Blender, Maya, 3DS MAX
* Modifiers: Blender, Maya, 3DS Max

# Custom

If student decides on custom project, then project roadmap must be written and discussed.

#### (low abstraction level) Write your own post-processing effects
Write basic renderer (OpenGL) or use game engines (Godot, Unity, Unreal) to implement
* Bloom
* DOF
* Image-processing: edge detection
* Toon shading

#### (low abstraction level) Write your own 3D modeling tool
* Mesh/spline/voxels/points/sdfs modeling toolset
* Simple rendering using OpenGL/WebGL or game engines: Godot, Unity, Unreal

#### (high abstraction level) Character animation:
* Pick existing 3D character model
* Create Armature
* Animate Armature