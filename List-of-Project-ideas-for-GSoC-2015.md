This page lists a number of tasks we think would be appropriate as GSoC projects; however, feel free to come up with your own project if there's something that you would really like to work on but that isn't listed here.

## Core appleseed Development Projects

### Easy Difficulty

#### Project 1: Add support for IES light profiles

IES light profiles describe the distribution of light in luminaires. [This page](http://www.cgarena.com/freestuff/tutorials/max/ieslights/) has more information about IES light profiles. The specification for IES light profiles can be found on [this page](http://www.ltblight.com/English.lproj/LTBLhelp/pages/iesformat.html). Many IES profiles can be downloaded from [this page](http://www.americanelectriclighting.com/Library/Photometry/default.asp).

This project will require to:

* learn about IES profiles and understand the concepts involved;
* determine what subset of the IES-NA specification needs to be supported;
* investigate whether some libraries exist to parse IES files;
* if no suitable library can be found, implement our own parsing code (IES profiles are text files with a *mostly* parsable structure);
* add a new light type that implements sampling of IES profiles;
* and create a few test scenes demonstrating the results.

There are no particular difficulties. The parsing code can be a bit hairy but there are many open source implementations that can be leveraged or peeked at in case of ambiguity. The sampling code is probably the most interesting part but it shouldn't be difficult.

* **Required Skills**: C++, Rendering
* **Primary Mentor**: Franz
* **Secondary Mentor**: Esteban

### Moderate Difficulty

#### Project 2: Improve curve rendering

Continuation of last year's GSoC project.
SIMD optimizations, binary file format, support for color and alpha attributes,
API improvements, hair shading...

This project will require to:

* Requirements here...

<!-- Separate consecutive bullet lists -->

* **Required Skills**: C++, Rendering
* **Primary Mentor**: Franz
* **Secondary Mentor**: Esteban
* **Feature Specialists**:

#### Project 3: Design a procedural geometry API

appleseed is currently lacking a way to generate geometry at render-time. This ability is central to many other features to come: particle rendering, support for custom mesh formats via plugins, etc. **This is one of the most highly anticipated feature.**

This project will require to:

* gather requirements from the different parties;
* design, in cooperation with the involved parties, the actual C++ API to create polygonal meshes and to instantiate objects;
* extend the concept of assemblies to support procedurally-defined assemblies;
* document the API using [Doxygen](http://www.doxygen.org/);
* and create example plugins.

The biggest difficulty is probably to extend the assembly system to support procedural-defined assemblies; however this need was anticipated from the start and the current design should support these changes without pain.

* **Required Skills**: C++, API Design, Rendering
* **Primary Mentor**: Franz
* **Secondary Mentor**: Esteban
* **Feature Specialists**:

#### Project 4: Add support for OpenColorIO

[OpenColorIO](http://opensource.imageworks.com/?p=opencolorio) (OCIO) is an open source project from Sony Pictures Imageworks. Support for OCIO in appleseed.studio would allow the user to adjust gamma, exposure, and to transform colors of the rendered images using 3D LUT in real time.

This project will require to:

* integrate the OpenColorIO library into appleseed;
* make sure it builds properly on all supported platforms (64-bit Windows, Linux and OS X);
* refactor the render widget to allow color transformations via OCIO;
* add UI widgets to appleseed.studio to allow gamma and exposure adjustments of the rendered image;
* optionally expose in appleseed.studio a way to load a 3D LUT and apply it to the rendered image.

More details can be found in this [issue](https://github.com/appleseedhq/appleseed/issues/186).

* **Required Skills**: C++, Qt, OpenGL
* **Primary Mentor**: Esteban
* **Secondary Mentor**: Franz

#### Project 5: Integrate a Python interpreter in appleseed.studio

Integrating a Python interpreter will allow users of appleseed.studio to use scripting to generate, inspect and edit scenes, write custom tools and customize the application for their specific needs.

In addition it will allow future parts of appleseed.studio to be written in Python, speeding up the development process and making it easier to contribute.

This project will require to:

* integrate a Python interpreter in appleseed.studio;
* import appleseed.python at application startup and write the code to make the currently open scene in appleseed.studio accessible from Python;
* add a basic script editor and console widget to appleseed.studio using Qt;
* allow limited customization of appleseed.studio (such as custom menu items) in Python.

<!-- Separate consecutive bullet lists -->

* **Required Skills**: C++, Python, Boost.Python, Qt
* **Primary Mentor**: Esteban
* **Secondary Mentor**: Franz

### Hard Difficulty

#### Project 6: Add support for subdivision surfaces

The goal of this problem is to add support for subdivision surfaces to appleseed using [Pixar's OpenSubdiv library](http://graphics.pixar.com/opensubdiv). Optionally add support for displacement as well?

* **Required Skills**: C++, Rendering, Ray Tracing
* **Primary Mentor**: Franz
* **Secondary Mentor**: Esteban

#### Project 7: Add support for subsurface scattering

* **Required Skills**: C++, Rendering, Ray Tracing
* **Primary Mentor**: Esteban
* **Secondary Mentor**: Franz

### Very Hard Difficulty

#### Project 8: Implement the QBVH acceleration data structure

Ray tracing is currently the bottleneck for the majority of the scenes. Better ray tracing acceleration structures have the potential to significantly speed up rendering.

The QBVH acceleration data structure is a 4-ary Bounding Volume Hierarchy (BVH) designed for fast traversal using SIMD instructions. [This paper](ftp://134.169.37.4/pub/public/people/eisemann/Students/JakobGarbe/RayTracing/Dammertz08ShallowBVH.pdf) describes the data structure in details.

We have an [issue](https://github.com/appleseedhq/appleseed/issues/220) to track this feature.

* **Required Skills**: Advanced C++, SSE Instructions, Rendering, Ray Tracing
* **Primary Mentor**: Franz
* **Secondary Mentor**: Esteban

### Other Ideas

We have many other project ideas that aren't detailed yet. If you are interested in any of the following project, let us know on [appleseed-dev](https://groups.google.com/forum/#!forum/appleseed-dev) and we'll give you plenty of additional details:

* Importer for Arnold scene files (.ass files)
* Implement shutter efficiency / "shutter shapes"
* Implement particle rendering
* Add more camera options (orthographic camera, screen windows, tilt shift, distortion...)