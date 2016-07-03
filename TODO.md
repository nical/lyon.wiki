
## [in progress] Implement the new fill tesselator
the "new" fill tesselator is the third redisgn of the tesselation algorithm in order to support cases that were not supported by the previous versions. 
The work is currently happening in the [experimental](https://github.com/nical/lyon/tree/experimental) branch:
 * Use cgmath instead of vodk_math for vector maths.
 * Move to integer coordinates internally.
 * Properly support overlapping edges.

Other work on the tesselator itself should be held off until this is merged to master (hopefully soon).

## [TODO] Support quadratic bezier curves in the tesselator
Currently the tesselator only support flattened paths. It is a good start but it means that all curve segments in paths must be approximated into sequences of line segments before running the tesselator which uses a lot of memory and is zoom-dependent.
We can take advantage of the fact that quadratic bezier curves are contained in the triangle formed by the three control points to tesselate them separately. Another advantage is that the "interior" of the shape that does not contains the bezier segment is independent of the zoom and level of detail, which means that we can skip the most expensive part of the tesselation and only re-tesselate the curves when zooming in and out.
Last but not least it lets us choose not to tesselate curves at all, and render them in a fragment shader as presented in the Loop-Blinn paper, or using a tesselation shader.
To sum it up, having support for quadratic bezier curves in the tesselator opens the door to a lot of optimizations and add flexibility to the renderer.

To get there we need:
 * (easy) Implement some basic math such as:
  * Approximating cubic bezier segments with a sequence of quadratic segements.
  * compute the intersections between quadratic bezier segments.
 * (hard) intergate in the fill tesselator.

## [TODO] Implement vertex-aa
Vertex anti-aliasing consists in extruding a one pixel wide strip around the edge of a shape with a gradient on the transparency. This technique is used by Direct2D, Scaleform and other vector graphics technologies.
The idea is briefly described on this [blog post by the mapbox team](https://www.mapbox.com/blog/drawing-antialiased-lines/). Implementing vertex-aa in the tesselator is more complicated than mapbox's use-case because of self-intersections, but it is still doable.

## [TODO] Implement strokes
Proper (SVG-compliant) path stroking is hard. We have a naïve implementation that is just a triangle strip along the path which is easy to implement but not correct as soon as there are self-intersections or any kind of overlapping parts in the stroke.

I have not looked into that much yet, but I assume that the "simplest" solution is to generate a fill shape from a stroke path and run it through the fill tesselator. The best way is probably to look at an open-source project that already implements this stroke-to-path feature (Inkscape for example).

## [TODO] Improve the Path data structure
The current path data-structure isn't very flexible nor space-efficient.

## [TODO] Add a toy software triangle rasterizer for ref-testing
The goal of this project is to focus on rendering on the GPU, but having a simple triangle rasterizer on the CPU would help with automated reference testing (render something and compare it with a reference image).
Implementing this should be rather easy (doesn't need to be fast) and would be very helpful to improve testing. There is [an empty interface](https://github.com/nical/lyon/blob/master/extra/src/triangle_rasterizer.rs) that is waiting to be implemented.

## [TODO] Add fuzz testing
As soon as the tesselator reaches a state where it can (theoretically) handle any arbitrary path we should add fuzzing to the tests.

## [TODO] Design and implement the architecture of the SVG renderer
Currently the focus is on building an SVG-compliant path tesselator, but there isn't anything set in stone yet about how to render actual SVG documents with effects, filters, groups, etc.
The tesselator should stay in its own standalone crate and a lyon_svg crate should be added for this. lyon_svg should be backend-independent and the graphics API backends should go in their own crates.

## [TODO] Add more SVG features
Lots of things to do (too many things to list here). The best thing to do is to look at the SVG spec and see what would be the most useful and easiest features to add and work our way through. In principle it would be bets to focus on features that Servo does not already implement.

## [TODO] Render the SVG tiger
The tiger is a bit like the hello-world of SVG renderers. It would be nice to look at what missing features we need to render it and add the tiger next to the rust logo in the lyon_extra crate.

## [TODO] Implement some rendering backends
Right now the focus is on implementing a good tesselator as the foundation of the SVG rendering engine. There is a example glium viewer in the repository but the library doesn't do anything other than produce triangles at the moment. It would be great to implement some backends based on various graphics APIs:
 * OpenGL ES2 (what's widely available on mobile). This would be one of the most important backend in order for the library to ship in servo (and maybe someday Gecko, who knows?)
 * D3D11 (because for a lot of windows users, GL drivers are terrible). This is probably the most important backend if this library is going to ship in Servo/Gecko some day.
 * OpenGL with more modern features if we can get anything out of that.
 * Vulkan or [Vulkano](https://crates.io/crates/vulkano) for fun.
 * [Glium](https://crates.io/crates/glium) (separately from the GL backends because Servo is using GL directly) glium is so much nicer to use and is widely used by the rust community.

## [TODO] Integrate is Servo/WebRender
Servo needs a way to render SVG elements and the servo team has shown interest in integrating this work.
WebRender (Servo's graphics engine) renders all of the custom/complex elements to a texture that is them sampled from in the last rendering pass. In a nutshell we need to take servo's display list as input, render SVG-specific items into a texture and add the necessary glue code for WebRender to use the result.

## [TODO] Optimize the hell out of the tesselator
For now the focus is on correctness. The tesselator is designed with performance in mind (the algorithm and its data structures to some extent) but there has been no effort in making the implementation itself fast yet. There are a lot of low hanging fruits there, but it is still a bit early for now since the tesselator is still evolving quickly (and has been redesigned/rewritten a bunch of times in the last months).

## [TODO] Compare the tesselator with other path rendering implementations and techniques
At the end of the day we want to get as close as we can to the fastest GPU path rendering technology, while being portable (Not be tied to a specific GPU vendor or graphics API). I think that having a good tesselator is the way forward, but it is important to validate this assumption.
it would be also good to define use-cases and set up some benchmarks to see how the tesselator compares with other implementations such as GLU and D2D's tesselators.
Setting up some basic automated benchmarks does not need to wait for us to be optimizing the tesselator (in fact it would be useful to have it before we get there).