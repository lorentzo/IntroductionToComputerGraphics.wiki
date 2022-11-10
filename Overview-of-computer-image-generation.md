## Introduction

Image generation process relies on three main ingredients: 
* 3D scene
* Rendering algorithm
* Display device: raster image

## 3D scene
  * Elements that make up virtual environment from which image is generated
  * cameras; simple camera model: pinhole
  * lights; simple light model: point light
  * models/objects: triangulated mesh with simple material
 
## Rendering
  * process of producing an image from the description of a 3D scene 
  * calculating color of pixels in raster image based on light-matter interaction of visible objects in the scene
  * perspective projection
  * visibility
  * light transport
  * shading
  * Implementations:
    * raytracing
    * rasterization

## Image
* Computers are discrete and produce raster images: array of pixels - quantization and approximation