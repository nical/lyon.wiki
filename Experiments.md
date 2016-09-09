# Rendering curves

Currently the fill tessellator only works on flattened paths. Curves are flattened before the tessellation algorithm is run for a given approximation tolerance which is dependent on the zoom level. This is not ideal because
 * When zooming in, the path should be re-tessellated in order to satisfy the same approximation threshold per device pixel.
 * The tessellation algorithm needs to process a lot more edges than if it was working with curves directly.
 * The resulting tessellation tends to contain more thin triangles than I'd like.

The plan is to improve this by having the sweep line work with quadratic bezier segments instead of only line segments. The idea is to separate the tessellation of the curve segments form the rest of the interior of the shape, as shown on the right in the figure below:

![Illustration of the quadratic curve tessellation](https://github.com/nical/lyon/blob/master/assets/wiki/quadratic_tess.png)

On left side a flattened shape, and on the right the same shape with the curves in orange separated from the rest of the shape in blue. Each curve area is described by a triangle formed by the three quadratic curve points.
Working this way the tessellator's sweep line has a lot less data to traverse, and the resulting tessellation of the blue part tends to avoid the thin triangle issue.
The other advantages are:
 * The blue part of the tessellation is resolution-independent, we can tessellate it once and never have to compute it again regardless of the zoom level.
 * We can choose how to deal with the curves themselves (the orange part).
  * Tessellate them on the CPU.
    * trivial and cheap on the CPU side,
    * the bottleneck would probably be transferring the vertices rather than tessellating them.
    * the areas near the curvy edges still suffer from thin triangles 
  * Tessellate them using a tessellation shader if available
    * no more CPU->GPU trasnfer concerns
    * still suffering from the thin triangles issue near the curvy edges
  * Render the curves analytically in the fragment shader.
    * no more thin triangle issue
    * potentially expensive shader
  * pre-render quadratic curve "masks" in a texture atlas at the required resolutions and sample from it.
    * no thin triangles.
    * need to try it out and see if it looks good. We probably only need to render a quadratic curve at a few resolutions.
    * very simple shader, no need to treat the blue and orange areas separately.
  * do the same texture atlas approach with signed distance fields instead of a mask
    * a bit more complicated but may yield better results, not sure.

The bottom-line is, there are many ways we can go about rendering curves with different trade-offs, the important part is to put the infrastructure in place to separate rendering the curves and filling the rest of the shape.


# Clipped tessellation

TODO

# Tiled tessellation

TODO