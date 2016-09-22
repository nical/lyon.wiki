# Interetsing projects and Links:

Here some of the projects doing path rendering on the GPU and some notes about them.

## FastUIDraw

Source code: https://github.com/01org/fastuidraw

* Tessellation
* Resolution-dependent tessellation
* Relies a lot on caching geometry.
* Splits all images into fixed size tiles and store them into a big atlas with padding to avoid sampling artifacts
  * using an indirection texture
  * Optimizes solid several tiles filled with the same color into one tile. 
* Uses the depth buffer to clip out (rendering the clip path before)
  * Clips are not anti-aliased
* Separate solution for glyphs

## NVPath

* Stencil-and-cover
* Use a loop-blinn style shader to render curves to the stencil buffer on the gpu without streaming too much data
* MSAA

## Direct2D

* Tessellation
* Uses vertex-aa at least in some of the cases

## Skia (GL backend)

Source code: https://github.com/google/skia

* Seems to be using a mix of:
  * tessellation
  * stencil-and-cover
  * software fallback with texture upload

TODO: I need to check this, but the code at least contains all of the above.

## Scaleform

* Resolution-dependent Tessellation
* vertex-aa

## Glyphy

* Vector texture
  * Very little cpu work but sensible to driver bugs