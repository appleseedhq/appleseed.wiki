### Woboq Source Code Browser

The team at [Woboq](https://woboq.com/) is kindly hosting a fully cross-referenced version of appleseed's source code (but it is unfortunately quite outdated):  
https://code.woboq.org/appleseed/appleseed/

### Top-level Libraries

* [`appleseed/foundation/`](https://github.com/appleseedhq/appleseed/tree/master/src/appleseed/foundation): base code, utilities, etc. Nothing specific to rendering.
* [`appleseed/renderer/`](https://github.com/appleseedhq/appleseed/tree/master/src/appleseed/renderer): the entire renderer is there.
* [`appleseed/main/`](https://github.com/appleseedhq/appleseed/tree/master/src/appleseed/main): entry point of the appleseed shared library / DLL.

### Foundation Code

* [`appleseed/foundation/math/bvh/`](https://github.com/appleseedhq/appleseed/tree/master/src/appleseed/foundation/math/bvh): generic [BVH](http://en.wikipedia.org/wiki/Bounding_volume_hierarchy) implementation.
* [`appleseed/foundation/math/intersection/`](https://github.com/appleseedhq/appleseed/tree/master/src/appleseed/foundation/math/intersection): low-level intersection primitives.

### Renderer Code

* [`appleseed/renderer/kernel/intersection/`](https://github.com/appleseedhq/appleseed/tree/master/src/appleseed/renderer/kernel/intersection): 
intersection subsystem, built on top of the generic BVH code and relying on the low-level intersection primitives.
* [`appleseed/renderer/kernel/lighting/pathtracer.h`](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/lighting/pathtracer.h): generic path tracing loop used whenever a path needs to be traced. 
* [`appleseed/renderer/kernel/lighting/pt/ptlightingengine.cpp`](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/lighting/pt/ptlightingengine.cpp): unidirectional path tracer.
* [`appleseed/renderer/modeling/`](https://github.com/appleseedhq/appleseed/tree/master/src/appleseed/renderer/modeling): all the entities to model a scene are defined there.
* [`appleseed/renderer/modeling/bsdf/bsdf.h`](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/modeling/bsdf/bsdf.h): the interface that a [BSDF](http://en.wikipedia.org/wiki/Bidirectional_scattering_distribution_function) must implement.
* [`appleseed/renderer/modeling/bsdf/lambertianbrdf.cpp`](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/modeling/bsdf/lambertianbrdf.cpp): implementation of one of the simplest BRDF, the Lambertian BRDF.
* [`appleseed/renderer/kernel/rendering/generic/genericsamplerenderer.cpp`](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/rendering/generic/genericsamplerenderer.cpp): the code that renders a single pixel sample.
* [`appleseed/renderer/kernel/rendering/final/uniformpixelrenderer.cpp`](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/rendering/final/uniformpixelrenderer.cpp): the code that renders a single pixel (uniform, non-adaptive sampling).
* [`appleseed/renderer/kernel/rendering/final/adaptivepixelrenderer.cpp`](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/renderer/kernel/rendering/final/adaptivepixelrenderer.cpp): the adaptive version.

### Applications

* [`appleseed.cli/main.cpp`](https://github.com/appleseedhq/appleseed/blob/936738c559c83fc08de4a5c7956ad194ad4a01b2/src/appleseed.cli/main.cpp#L746): entry point of appleseed.cli, the command line interface of appleseed.
* [`appleseed.cli/main.cpp`](https://github.com/appleseedhq/appleseed/blob/936738c559c83fc08de4a5c7956ad194ad4a01b2/src/appleseed.cli/main.cpp#L592): function that renders a project file in appleseed.cli.
* [`appleseed.studio/main/main.cpp`](https://github.com/appleseedhq/appleseed/blob/cee0efd5e94dfda7c82e13dd54118131642a2e9d/src/appleseed.studio/main/main.cpp#L219): entry point of appleseed.studio, the graphical user interface of appleseed.

### Hot Spots

The "hottest" functions when rendering (the ones that have the biggest impact on performances):
* [`appleseed/foundation/math/bvh/bvh_intersector.h`](https://github.com/appleseedhq/appleseed/blob/c810c80d54b71730c0291c72897aac0e188408d7/src/appleseed/foundation/math/bvh/bvh_intersector.h#L646)
* [`appleseed/renderer/kernel/intersection/triangletree.h`](https://github.com/appleseedhq/appleseed/blob/9548e981884d05c7b2184d227d66b362f44a0f15/src/appleseed/renderer/kernel/intersection/triangletree.h#L331)
