We have applied to [Google Summer of Code 2017](https://developers.google.com/open-source/gsoc/).

Below is a list of high impact projects that we think are of appropriate scope and complexity for the program.

There should be something for anyone fluent in C++ and interested in writing beautiful code in a clean, well maintained codebase.

Projects are first sorted by application:

* appleseed: the core rendering library
* appleseed.studio: a graphical application to build, edit, render and debug scenes
* appleseed-max: a native plugin for Autodesk 3ds Max
* New standalone tools

Then, for each application, projects are sorted by ascending difficulty. Medium/hard difficulties are not necessarily harder in a scientific sense (though they may be), but may simply imply that more refactoring and efforts are required to integrate the project into the software.

Similarly, easy difficulty doesn't necessarily mean the project will be a walk in the park: as all software projects, there may be unexpected difficulties.

Several projects are only starting point for bigger adventures. For those, we give an overview of possible avenues to expand on them after the summer.

# appleseed Projects

## Easy Difficulty



### Project 1: Resumable renders

* **Required skills**: C++
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

Rendering a single image can take a very long time, depending on the image resolution, scene complexity and desired level of quality.

It would be convenient to be able to stop rendering and restart it later. For instance, this would enable the following workflow:

1. Render for a few seconds or a few minutes.
2. Stop the render.
3. Work with the low quality render, as if it was high quality: apply tone mapping or other forms of post-processing, preview an animation, etc.
4. When time allows, resume rendering where left off to get a smoother result.

Tasks:

1. Figure out what needs to be persisted to disk to allow resuming an interrupted render.
2. Define a portable file format for interrupted renders. Can we reuse an existing format?
3. When rendering is stopped, write an "interrupted render file".
4. Allow appleseed.cli (the command line client) to start rendering from a given "interrupted render file".

Possible followups:

1. Expose the basic feature in appleseed.studio.
2. List and present all available interrupted renders when opening a project.



### Project 2: IES light profiles

* **Required skills**: C++
* **Challenges**: None in particular
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

IES light profiles describe the distribution of light in luminaires. [This page](http://www.cgarena.com/freestuff/tutorials/max/ieslights/) has more information about IES light profiles. The specification for IES light profiles can be found on [this page](http://www.ltblight.com/English.lproj/LTBLhelp/pages/iesformat.html). Many IES profiles can be downloaded from [this page](http://www.americanelectriclighting.com/Library/Photometry/default.asp).

There are no particular difficulties with this project. The parsing code can be a bit hairy but there are many open source implementations that can be leveraged or peeked at in case of ambiguity. The sampling code is probably the most interesting part but it shouldn't be difficult.

Tasks:

1. Learn about IES profiles and understand the concepts involved.
2. Determine what subset of the IES-NA specification needs to be supported.
3. Investigate whether some libraries exist to parse IES files.
4. If no suitable library can be found, implement our own parsing code (IES profiles are text files with a *mostly* parsable structure).
5. Add a new light type that implements sampling of IES profiles.
6. Create a few test scenes demonstrating the results.



### Project 3: Single-file, zip-based project archives

* **Required skills**: C++
* **Challenges**: Some refactoring
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

Today, project files are made up of many individual files, some of them very small. This is convenient when editing the project, but not when sharing it or transporting it across a network.

The idea of this project is to introduce a new format allowing to pack an entire project into a single zip file. We suggest the `.appleseedz` file extension. appleseed should be able to natively read this file format, without unzipping it first. We should also eventually provide tools to pack an existing project into a single `.appleseedz` file, and to unpack (explode?) an `.appleseedz` file into the original collection of files.

In a first version, packed project files will be manually created using any standard zip archiver.

Tasks:

1. Figure out how to read individual files from a zip archive without unpacking it.
2. Refactor the `.obj` and `.binarymesh` file readers to allow reading from a zip archive.
3. Refactor the `.appleseed` file reader to allow reading from a zip archive.
4. Implement reading `.appleseedz` files (will automatically work in appleseed.cli and appleseed.studio).

Possible followups:

1. Implement a tool to pack/unpack projects.
2. Expose packing/unpacking in appleseed.studio
3. Adapt the `rendernode.py` and `rendermanager.py` scripts to work natively with `.appleseedz` files.



## Medium Difficulty



### Project 4: Volume rendering

* **Required skills**: C++
* **Challenges**: Understanding and updating the existing path tracing code
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

Volume rendering (or volumetric rendering) is one of the most asked features in appleseed. Currently, appleseed only renders the surface of objects, that is, how light bounces off objects, and treats the space between objects as an absolute void. Volume rendering implies to compute how light is absorbed and *scattered* by the air molecules, by the smoke or fog, or by a denser volume like milk, marble and so on.

This is *vast* topic. This project will only be scratching the surface of what volume rendering implies. We will limit the project to simple homogeneous volumes and single scattering.

Tasks:

1. Read about volume rendering, and learn what homogenous volumes and single scattering are.
2. Implement the basic absorption and scattering formula as a set of simple unit tests.
3. Modify the path tracing code to do basic ray marching.
4. Compute attenuation during ray marching.
5. Add single scattering.

Possible followups:

1. Add a new Volume entity type to appleseed and expose it in appleseed.studio
2. Implement multiple scattering.
3. Implement (multiple?) importance sampling.
4. Add support for OpenVDB, a volume description file format.
5. Compare diffuse profile-based and volume-based subsurface scattering.



### Project 5: Adaptive image plane sampling

* **Required skills**: C++, reading and understanding scientific papers
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

Like most renderers, appleseed has two types of "image plane sampler", in other words it has two ways of allocating samples to pixels:

- The *uniform* sampler allocates a fixed, equal number of samples to every pixel. This is simple and works well, but a lot of resources are wasted in "easy" areas that don't require many samples to get a smooth result.
- The *adaptive* sampler tries to allocate more samples to difficult pixels and fewer samples to easy pixels. While it may work acceptably with a bit of patience, it's hard to adjust, and it can lead to flickering in animations.

The idea of this project is to replace the existing adaptive sampler by a new one based on a more rigorous theory. 


### Project 6: Procedural assemblies

* **Required skills**: C++
* **Challenges**: Light refactoring
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz



## Hard Difficulty



### Project 7: Stochastic light culling

* **Required skills**: C++
* **Challenges**: Refactoring
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

Details about the technique: [Efficient sampling of many lights](http://ompf2.com/viewtopic.php?f=3&t=1938)



### Project 8: Switch to Embree

* **Required skills**: C++
* **Challenges**: Heavy refactoring
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban



### Project 9: Implicit shapes

* **Required skills**: C++
* **Challenges**: Heavy refactoring
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

Possible followup project: better sampling of lights defined by implicit shapes (rectangles, ellipsoids).



### Project 10: Unbiased Photon Gathering

* **Required skills**: C++, reading and understanding scientific papers
* **Challenges**: Getting it right
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

Paper: [Unbiased Photon Gathering for Light Transport Simulation](http://www.kunzhou.net/2015/UPG.pdf)



### Project 11: Spectral rendering using tristimulus colours

* **Required skills**: C++, reading and understanding scientific papers
* **Challenges**: Refactoring
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

Paper: [Physically Meaningful Rendering using Tristimulus Colours](https://jo.dreggn.org/home/2015_spectrum.pdf)



# appleseed.studio Projects

## Easy Difficulty



### Project 12: Material library and browser

* **Required skills**: C++, Qt
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban



### Project 13: Render history and render comparisons

* **Required skills**: C++, Qt
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban



## Medium Difficulty



### Project 14: Python scripting

* **Required skills**: C++, Python, Qt
* **Challenges**: Impacts the build system and the deployment story
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

Integrating a Python interpreter will allow users of appleseed.studio to use scripting to generate, inspect and edit scenes and to customize the application for their specific needs.

In addition it will allow future parts of appleseed.studio to be written in Python, speeding up the development process and making it easier to contribute.

Tasks:

1. Integrate a Python interpreter in appleseed.studio.
2. Import appleseed.python at application startup and write the code to make the currently open scene in appleseed.studio accessible from Python.
3. Add a basic script editor and console widget to appleseed.studio using Qt.
4. Allow limited customization of appleseed.studio (such as custom menu items) in Python.



## Hard Difficulty



### Project 15: OpenColorIO support

* **Required skills**: C++, Qt, OpenGL
* **Challenges**: Impacts the build system
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

[OpenColorIO](http://opensource.imageworks.com/?p=opencolorio) (OCIO) is an open source project from Sony Pictures Imageworks. Support for OCIO in appleseed.studio would allow the user to adjust gamma, exposure, and to transform colors of the rendered images using 3D LUT in real time.

More details can be found in this [issue](https://github.com/appleseedhq/appleseed/issues/186).

Tasks:

1. Add OpenGL to the build.
2. Write an OpenGL-based render widget.
3. Introduce a second render buffer:
  - The first buffer holds the original, non-corrected render;
  - The second buffer holds the color-corrected render and is displayed on screen.
4. Add OpenColorIO to the build.
5. Apply color correction to the second buffer.

Possible followups:

1. Add UI widgets to appleseed.studio to allow adjusting gamma and exposur.
2. Add UI widgets to appleseed.studio to allow choosing the color profile to apply.
3. Add UI widgets to appleseed.studio to allow loading custom 3D LUTs.



# appleseed-max Projects

## Medium Difficulty



### Project 16: appleseed camera

* **Required skills**: C++, Win32
* **Challenges**: Using the 3ds Max API
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban



### Project 17: appleseed lamp

* **Required skills**: C++, Win32
* **Challenges**: Using the 3ds Max API
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban



## Hard Difficulty



### Project 18: Interactive rendering

* **Required skills**: C++, Win32
* **Challenges**: Using the 3ds Max API
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban



# New Standalone Tools

## Medium Difficulty



### Project 19: Small standalone render viewer

* **Required skills**: C++, Qt
* **Challenges**: Building a new tool from scratch
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz



## Hard Difficulty



### Project 20: Denoiser

* **Required skills**: C++, reading and understanding complicated scientific papers
* **Challenges**: Building a new tool from scratch
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz