# Interesting projects and Links:

Here some of the projects doing path rendering on the GPU and some notes about them.

## FastUIDraw (Intel)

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

## NVPath (Nvidia)

* Stencil-and-cover
* Use a loop-blinn style shader to render curves to the stencil buffer on the gpu without streaming too much data
* MSAA

## Direct2D (Microsoft)

* Tessellation
* Uses vertex-aa at least in some of the cases

## Skia GL backend (Google)

Source code: https://github.com/google/skia

* Seems to be using a mix of:
  * tessellation
    * Half-edge mesh internal representation for paths
  * stencil-and-cover
  * software fallback with texture upload

TODO: I need to check this, but the code at least contains all of the above.

* Skia tessellator presentation: https://docs.google.com/presentation/d/1tyroXtcGwOvU1LPFxVU-vtBiDkLTcxZ62v2S9wqZ77w/edit#slide=id.gb26fbbc26_0_128
* SKia vertex aa presentation: https://docs.google.com/presentation/d/1DpM5QS6kCkIqQN034Zz6oFm201Gd2wvq6Z30QfWNhcA/edit#slide=id.g18663b9d41_2_0

## Scaleform

* Resolution-dependent Tessellation
* vertex-aa
* renders small glyphs into an atlas (not sure if done on the CPU or GPU), and big ones on the GPU like other tessellated shapes.

## Glyphy

Source code: https://github.com/behdad/glyphy

* Vector texture
  * Very little cpu work
  * Especially sensible to driver bugs
  * Gotta trust the driver not to fiddle with texture formats behind our back, otherwise the path representation is corrupted.

## Libtess2

Source code: https://github.com/memononen/libtess2

* Fork of the GLU tessellator (no rendering engine, it is just a tessellator).
  * Half-edge mesh internal representation for paths

## Font-rs

Source code: https://github.com/google/font-rs

Font-rs renders glyphs on the CPU but is interesting and the approach could be ported to the GPU. Some notes about it here: https://github.com/nical/lyon/wiki/Misc#font-rs.