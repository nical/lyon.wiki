
## [in progress] Implement the new fill tessellator
the "new" fill tessellator is the third redesign of the tessellation algorithm in order to support cases that were not supported by the previous versions. 
The work landed in the [inbound](https://github.com/nical/lyon/tree/inbound) branch:
 * [x] Use euclid instead of vodk_math for vector maths.
 * [x] Move to integer coordinates internally.
 * [ ] Automatically set a good scale factor for the tessellator's internal coordinate space.
 * [ ] Properly support overlapping edges.

## Support quadratic bezier curves in the tessellator
Issues contributing to this project have the [quadratic-tess label](https://github.com/nical/lyon/issues?q=is%3Aissue+is%3Aopen+label%3Aquadratic-tess).

Currently the tessellator only support flattened paths. It is a good start but it means that all curve segments in paths must be approximated into sequences of line segments before running the tessellator which uses a lot of memory and is zoom-dependent.
We can take advantage of the fact that quadratic bezier curves are contained in the triangle formed by the three control points to tessellate them separately (either on the CPU, on the GPU with a fragment shader (Loop-Blinn) or with a tessellation shader).
With this, the most expensive part of the tessellation would only be done onece per path and would not need to be re-computed while zooming in and out.

![Illustration of the quadratic curve tessellation](https://github.com/nical/lyon/blob/master/assets/wiki/quadratic_tess.png)

On the left, a simple flattened shape (how the tessellator currently deals with curves). Curves are flattened into a sequence of line segments and as a result the tessellator needs to work with a lot of points.

On the right, the same shape with the curves expressed as quadratic curve segements and separated from the tessellation. The interior in blue is tessellated using the generic tessellation algorithm, while the curves in orange are tessellated separately or rendered direcly on the GPU.

To get there we need:
* (easy) Implement some basic math such as:
 * [ ] Approximating cubic bezier segments with a sequence of quadratic segements.
 * [ ] compute the intersections between quadratic bezier segments.
* (hard) intergate in the fill tessellator or write a new tessellator.

## Implement vertex-aa
Vertex anti-aliasing consists in extruding a one pixel wide strip around the edge of a shape with a gradient on the transparency. This technique is used by Direct2D, Scaleform and other vector graphics technologies.
The idea is briefly described on this [blog post by the mapbox team](https://www.mapbox.com/blog/drawing-antialiased-lines/). Implementing vertex-aa in the tessellator is more complicated than mapbox's use-case because of self-intersections, but it is still doable.

## Implement strokes
Proper (SVG-compliant) path stroking is hard. We have a naïve implementation that is just a triangle strip along the path which is easy to implement but not correct as soon as there are self-intersections or any kind of overlapping parts in the stroke.

I have not looked into that much yet, but I assume that the "simplest" solution is to generate a fill shape from a stroke path and run it through the fill tessellator. The best way is probably to look at an open-source project that already implements this stroke-to-path feature (Inkscape for example).

## Improve the Path data structure
The current path data-structure isn't very flexible nor space-efficient. The tessellator only needs to iterate the path (no need for random access vertices or reverse-iteration anymore), so we can move to a representation that is closer to what cairo/skia does. In addition it would be nice to be able to store extra optional information per vertex (for example a stroke-width).

## Add a toy software triangle rasterizer for ref-testing
The goal of this project is to focus on rendering on the GPU, but having a simple triangle rasterizer on the CPU would help with automated reference testing (render something and compare it with a reference image).
Implementing this should be rather easy (doesn't need to be fast) and would be very helpful to improve testing. There is [an empty interface](https://github.com/nical/lyon/blob/master/extra/src/triangle_rasterizer.rs) that is waiting to be implemented.

## Add fuzz testing
As soon as the tessellator reaches a state where it can (theoretically) handle any arbitrary path we should add fuzzing to the tests.

## Design and implement the architecture of the SVG renderer
Currently the focus is on building an SVG-compliant path tessellator, but there isn't anything set in stone yet about how to render actual SVG documents with effects, filters, groups, etc.
The tessellator should stay in its own standalone crate and a lyon_svg crate should be added for this. lyon_svg should be backend-independent and the graphics API backends should go in their own crates.

## Add more SVG features
Lots of things to do (too many things to list here). The best thing to do is to look at the SVG spec and see what would be the most useful and easiest features to add and work our way through. In principle it would be bets to focus on features that Servo does not already implement.

## Render the SVG tiger
The tiger is a bit like the hello-world of SVG renderers. It would be nice to look at what missing features we need to render it and add the tiger next to the rust logo in the lyon_extra crate.

## Implement some rendering backends
Right now the focus is on implementing a good tessellator as the foundation of the SVG rendering engine. There is a example glium viewer in the repository but the library doesn't do anything other than produce triangles at the moment. It would be great to implement some backends based on various graphics APIs:
 * OpenGL ES2 (what's widely available on mobile). This would be one of the most important backend in order for the library to ship in servo (and maybe someday Gecko, who knows?)
 * D3D11 (because for a lot of windows users, GL drivers are terrible). This is probably the most important backend if this library is going to ship in Servo/Gecko some day.
 * OpenGL with more modern features if we can get anything out of that.
 * Vulkan or [Vulkano](https://crates.io/crates/vulkano) for fun.
 * Glium or Gfx (separately from the GL backends because Servo is using GL directly).

## Integrate into Servo/WebRender
Issues blocking this project have the [servo label](https://github.com/nical/lyon/issues?q=is%3Aissue+is%3Aopen+label%servo)

Servo needs a way to render SVG elements and the servo team has shown interest in integrating this work.
WebRender (Servo's graphics engine) renders all of the custom/complex elements to a texture that is them sampled from in the last rendering pass. In a nutshell we need to take servo's display list as input, render SVG-specific items into a texture and add the necessary glue code for WebRender to use the result.

## Optimize the tessellator
For now the focus is on correctness. The tessellator is designed with performance in mind (the algorithm and its data structures to some extent) but there has been no effort in measuring performance and making the implementation fast yet. There are a lot of low hanging fruits there, but it is still a bit early for now since the tessellator is still evolving quickly (and has been redesigned/rewritten a bunch of times in the last months).

## Compare the tessellator with other path rendering implementations and techniques
At the end of the day we want to get as close as we can to the fastest GPU path rendering technology, while being portable (Not be tied to a specific GPU vendor or graphics API). I think that having a good tessellator is the way forward, but it is important to validate this assumption.
it would be also good to define use-cases and set up some benchmarks to see how the tessellator compares with other implementations such as GLU and D2D's tessellators.
Setting up some basic automated benchmarks does not need to wait for us to be optimizing the tessellator (in fact it would be useful to have it before we get there).