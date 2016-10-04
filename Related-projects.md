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

source code: https://github.com/google/font-rs

Font-rs renders on the CPU but is interesting (and could be ported over to the GPU with some compute shaders trickery). It is abeautiful illustration of the "simpler is faster" rule of thumb. Instead of sorting edges from top to bottom and doing a sweep-line type of algorithm, font-rs renders each segments immediately in a buffer (the accumulation buffer) which contains a signed contribution of the outline. All texels in the accumulation buffer that don't intersect an outline are equal to 0 and texels that touch the outline have a positive or negative value depending on the direction of the outline. The accumulation buffer is then integrated in scan-line order with a prefix sum (for each pixel, the integrated value is the sum of its own value and the previous values). All pixels with a non-zero integrated value are in the shape.
Font-rs differs with freetype in that the latter uses a sparse representation for the signed contributions instead of writing them in an image, and freetype has to sort its edges beforehand.

Font-rs is a good fit for parallelism because it doesn't sort its edges (draws them directly in the accumulation buffer) and doesn't have do sweep-line type of traversal like freetype (or lyon's tessellator) which is very sequential in nature, and the integration step is very easy to do in parallel.

The cost of the image representation of the accumulation buffer goes up (both in processing time and memory usage) with the resolution of texture. Fonts being typically very small, this approach works very well. For very large vector graphics, this approach has some interesting challenges (especially when ported to the gpu). I suspect that to get good performance out of this, one would want to batch several paths in the same accumulation buffer atlas to avoid alternating between the accumulation and integration phases.

It would be fun to try to separate the output target into tiles, for each tile render the contribution of all paths in an atlas accumulation texture and integrate all of the paths at once.