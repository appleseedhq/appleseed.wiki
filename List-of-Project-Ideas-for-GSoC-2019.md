# Introduction

**If you haven't read it already, please start with our [[How to Apply]] guide.**

Below is a list of high impact projects that we think are of appropriate scope and complexity for the program.

There should be something for anyone fluent in C++ and interested in writing clean, performant code in a modern and well maintained codebase.

Projects are first sorted by application:

* appleseed: the core rendering library
* appleseed.studio: a graphical application to build, edit, render and debug scenes
* appleseed-max: a native plugin for Autodesk 3ds Max [1]
* appleseed-maya: a native plugin for Autodesk Maya [2]

[1] Student versions of Autodesk 3ds Max can be downloaded freely from [Autodesk website](https://www.autodesk.com/education/free-software/3ds-max).

[2] Student versions of Autodesk Maya can be downloaded freely from [Autodesk website](https://www.autodesk.com/education/free-software/maya).

Then, for each application, projects are sorted by ascending difficulty. Medium/hard difficulties are not necessarily harder in a scientific sense (though they may be), but may simply require more refactoring or efforts to integrate the feature into the software.

Similarly, easy difficulty doesn't necessarily mean the project will be a walk in the park. As in all software projects there may be unexpected difficulties that you will need to identify and overcome with your mentor.

Several projects are only starting point for bigger adventures. For those, we give an overview of possible avenues to expand on them after the summer.

**appleseed projects**:

* Easy difficulty:
  * [Project 1: New Post-Processing Stages](#project-1-new-post-processing-stages)
  * [Project 2: IES Light Profiles, Part 2](#project-2-ies-light-profiles-part-2)
* Medium difficulty:
  * [Project 3: Revisiting Physical Sun and Sky Models](#project-3-revisiting-physical-sun-and-sky-models)
* Hard difficulty:
  * [Project 4: Switch to Embree](#project-4-switch-to-embree)
  * [Project 5: Path Guiding](#project-5-path-guiding)
  * [Project 6: Unbiased Photon Gathering](#project-6-unbiased-photon-gathering)
  * [Project 7: Spectral Rendering using Tristimulus Colors](#project-7-spectral-rendering-using-tristimulus-colors)
  * [Project 8: XXX](#project-8-XXX)

**appleseed.studio projects**:

* Easy difficulty:
  * [Project 9: Material Library and Browser](#project-9-material-library-and-browser)
  * [Project 10: Render History and Render Comparisons](#project-10-render-history-and-render-comparisons)
* Medium difficulty:
  * [Project 11: Translation/Rotation/Scaling Widgets](#project-11-translationrotationscaling-widgets)
  * [Project 12: Improve Light Paths Visualization](#project-12-improve-light-paths-visualization)

**appleseed-max projects**:

* Easy difficulty:
  * [Project 13: Deformation Motion Blur](#project-13-deformation-motion-blur)
* Medium difficulty:
  * [Project 14: appleseed Camera](#project-14-appleseed-camera)
* Hard difficulty:
  * [Project 15: Interactive Rendering](#project-15-interactive-rendering)

**appleseed-maya projects**:

* Hard difficulty:
  * [Project 16: Interactive Rendering](#project-16-interactive-rendering)

(Renders and photographs below used with permission of the authors.)

# appleseed Projects

## Easy Difficulty

### Project 1: New Post-Processing Stages

* **Required skills**: C++, Reading and understanding scientific papers
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

![Cornell Box rendered with false colors and relative luminance isolines](https://user-images.githubusercontent.com/321290/47707675-b8173300-dc2c-11e8-9ae4-a8bb98bad3ea.png)
*(Cornell Box rendered with false colors and relative luminance isolines.)*

appleseed implements a stack of post-processing stages which are applied to the rendered image once rendering is complete. Two post-processing stages are currently available: a false color visualization stage, and a render stamp stage that allows to add an appleseed logo and various text information to a render.

The goal of this project is to add post-processing stages often requested by artists. In particular, two come to mind: tonemapping and bloom.

Tasks:

1. Figure out by discussing with artists and users which post-processing stages are most often requested.
2. Explore what post-processing features other renderers are offering.
3. Find out what are the state-of-the-art algorithms and techniques available to implement these stages.
4. Implement the stages.
5. Create test scenes for the automatic test suite.
6. Create one or more eye candy renders to showcase the results and to illustrate future release notes.

### Project 2: IES Light Profiles, Part 2

* **Required skills**: C++
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

<!-- ![IES light profiles in Cycles](https://i.imgur.com/BZ8u0Z4.png)
*(IES light profiles in Cycles &mdash; [Source](https://blenderartists.org/forum/showthread.php?276063-IES-Lamps-to-Cycles).)* -->

IES light profiles describe light distribution in luminaires. [This page](http://www.cgarena.com/freestuff/tutorials/max/ieslights/) has more information on the topic. IES light profile specifications can be found on [this page](https://web.archive.org/web/20130624194355/http://www.ltblight.com:80/English.lproj/LTBLhelp/pages/iesformat.html). Many IES profiles can be downloaded from [this page](http://www.americanelectriclighting.com/Library/Photometry/default.asp).

We already have the parsing code ([iesparser.h](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/foundation/utility/iesparser.h), [iesparser.cpp](https://github.com/appleseedhq/appleseed/blob/master/src/appleseed/foundation/utility/iesparser.cpp)).

Tasks:

1. Learn about IES profiles and understand the concepts involved.
2. Review the parsing code: Does it work? Is it complete? Is it accurate?
3. Finish/fix/refactor the parsing code, as necessary.
4. Add a new light type that implements sampling of IES profiles.
5. Create a few test scenes demonstrating the results.
6. Create an eye candy scene to illustrate the feature in future release notes.

## Medium Difficulty

### Project 3: Revisiting Physical Sun and Sky Models

* **Required skills**: C++, Reading and understanding scientific papers
* **Challenges**: The science of colors and color spaces
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

![Solar Disk Renders](https://github.com/appleseedhq/appleseed-wiki/blob/master/images/hosek-wilkie-solar-disc-combined.png)
*(Solar Disk Renders from [The Sky Dome Appearance Project](https://cgg.mff.cuni.cz/projects/SkylightModelling/).)*

appleseed implements two physically-based models for day light (the classic but fairly oudated [Preetham](http://www.cs.utah.edu/~shirley/papers/sunsky/sunsky.pdf) model, and the more recent [Hosek & Wilkie](http://cgg.mff.cuni.cz/projects/SkylightModelling/) model) and one for the Sun (also from the Preetham paper).

Unfortunately, results from these models aren't entirely satisfactory (results tend to have strong blue/green tints), at least the way they are implemented in appleseed. Either we have some bugs, or we're missing some important tweaks, or there are issues with the way we convert spectral values to RGB (or any combination of the three). We are also missing some features such as a visible solar disk, and the ability to configure the Sun and the sky model with a geographic location, a date and a time.

Tasks:

1. Get familiar with the topic and survey the state-of-the-art in physically-based Sun and sky rendering.
2. Read the Preetham and Hosek & Wilkie papers.
3. Check our implementations of these papers, compare our results with those from literature and from other renderers.
4. Fix and improve the existing implementations.
5. Implement visible solar disk.
6. Implement the ability to configure the Sun and the sky with a geographic location, a date and a time.
7. Create a couple eye candy renders to show the improvements and to illustrate future release notes.

## Hard Difficulty

### Project 4: Switch to Embree

* **Required skills**: C++
* **Challenges**: Heavy refactoring
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

![Imperial Crown of Austria](https://embree.github.io/images/crown_close.jpg)
*(Imperial Crown of Austria, model by [Martin Lubich](http://www.loramel.net/), rendered with [Intel Embree](https://embree.github.io/) &mdash; [Source](https://embree.github.io/renderer.html).)*

The act of tracing rays through the scene is by far the most expensive activity performed by appleseed during rendering. Our ray tracing kernel was state-of-the-art around 2006, there are faster algorithms ([QBVH](https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.100/institut/Papers/QBVH.pdf) for instance) and faster implementations based on vectorized instructions.

Intel has been developing a pure ray tracing library called Embree which offers state-of-the-art performance on Intel (and supposedly AMD) CPUs. For many years Embree was lacking essential features that prevented its adoption in appleseed, such as multi-step deformation motion blur. Today it seems that Embree offers everything we need and that a switch is finally possible.

Tasks:

1. Make sure that Embree fully supports our needs (double precision ray tracing, motion blur). If it does not, determine if we can still use it for some assemblies while using the traditional intersector for others.
2. Determine which parts of the ray tracing kernel (trace context, intersector, assembly trees, region trees, triangle trees) we can keep and which parts to discard.
3. Add Embree to the build.
4. Write a minimal integration of Embree into appleseed (no motion blur, no instancing).
5. Compare performances and CPU profiles with the existing ray tracing kernel.
6. Determine how to support motion blur or instancing with Embree.

Possible follow-ups:

7. Add support for remaining features (motion blur or instancing, depending on what was implemented during the project).
8. Run whole test suite and investigate regressions if any.
9. Clean up integration.

### Project 5: Path Guiding

* **Required skills**: C++, solid understanding of light transport, reading and understanding scientific papers
* **Challenges**: Getting it right and fast
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

![Practical Path Guiding for Efficient Light-Transport Simulation](https://github.com/appleseedhq/appleseed-wiki/blob/master/images/path-guiding.png)
*(Illustration from [Practical Path Guiding for Efficient Light-Transport Simulation](http://drz.disneyresearch.com/~jnovak/publications/PathGuide/index.html).)*

One way to improve the efficiency of path tracing is to perform better importance sampling. This is turns require to build (and potentially to iteratively improve) a data structure that helps figuring out which paths are the most relevant and promising (i.e. carry the most energy). This class of techniques is called Path Guiding.

The goal of this project is to introduce path guiding to appleseed to improve its ability to render scenes with complicated light paths which are fairly typical in architecture and product visualization.

Tasks:

1. Get familiar with the topic and survey the state-of-the-art in path guiding. Two good starting points are [Adjoint-Driven Russian Roulette and Splitting in Light Transport Simulation](https://cgg.mff.cuni.cz/~jaroslav/papers/2016-adrrs/index.htm) and [Practical Path Guiding for Efficient Light-Transport Simulation](http://drz.disneyresearch.com/~jnovak/publications/PathGuide/index.html).
2. Choose the most relevant algorithm for our needs and implement it in appleseed.
3. Carefully compare convergence rates with and without the help of the algorithm.
4. Create test scenes to ensure that the algorithm performs as expected, now and in the future.
5. Create one or more eye candy renders to showcase the improvement and to illustrate future release notes.

### Project 6: Unbiased Photon Gathering

* **Required skills**: C++, reading and understanding scientific papers
* **Challenges**: Getting it right
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

![Unbiased Photon Gathering for Light Transport Simulation](https://ai2-s2-public.s3.amazonaws.com/figures/2016-11-08/375f38e5a5d28f097b641b456b366da241e463f6/6-Figure5-1.png)
*(Illustration from [Unbiased Photon Gathering for Light Transport Simulation](http://www.kunzhou.net/2015/UPG.pdf).)*

Light transport is the central problem solved by a physically-based global illumination renderer. It implies finding ways to connect, with straight lines (in the absence of scattering media such as smoke or fog), light sources with the camera taking into account how light is reflected by objects. Efficient light transport is one of the most difficult problem in physically-based rendering.

The paper [Unbiased Photon Gathering for Light Transport Simulation](http://www.kunzhou.net/2015/UPG.pdf) proposes to trace photons from light sources (like it is done in the [photon mapping](https://en.wikipedia.org/wiki/Photon_mapping) algorithm) and use these photons to establish paths from lights to the camera in an [unbiased manner](https://en.wikipedia.org/wiki/Unbiased_rendering). This is unlike traditional photon mapping which performs photon density estimation.

Since appleseed already features an advanced photon tracer it should be possible to implement this algorithm, and play with it, with reasonable effort.

Tasks:

1. Figure out what we need to store in photons in order to allow reconstruction of a light path.
2. Add a new lighting engine, drawing inspiration from the SPPM lighting engine which also needs to trace both photons from lights, and paths from the camera.
3. Trace camera paths. At the extreme end of these paths lookup the nearest photon and establish a connection.
4. Render simple scenes, such as the built-in Cornell Box, for which we know exactly what to expect, and carefully compare results of the new algorithm with ground truth images.

### Project 7: Spectral Rendering using Tristimulus Colors

* **Required skills**: C++, reading and understanding scientific papers
* **Challenges**: Refactoring
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

![Physically Meaningful Rendering using Tristimulus Colours](http://cg.ivd.kit.edu/publications/2015/spectrum/spec_teaser_medium.png)
*(Illustration from [Physically Meaningful Rendering using Tristimulus Colours](https://jo.dreggn.org/home/2015_spectrum.pdf).)*

One of most unique features of appleseed is the possibility of rendering in both RGB (3 bands) and spectral (31 bands) colorspaces and to mix both color representations in the same scene.

This feature requires the ability to convert colors from RGB to a spectral representation. While the conversion is not well defined in a mathematical sense, many RGB colors map to the same spectral color, there are some algorithms that try to approximate this conversion.

The goal of this project would be to implement an improved RGB to spectral color conversion method based on this paper: [Physically Meaningful Rendering using Tristimulus Colours](https://jo.dreggn.org/home/2015_spectrum.pdf).

This would improve the correctness of our renders for scenes containing both RGB and spectral colors.

Tasks:

1. Implement the improved RGB to spectral color conversion method.
2. Add unit tests and test scenes.
3. Render the whole test suite, identify differences due to the new color conversion code and update reference images as appropriate.

### Project 8: XXX


# appleseed.studio Projects

## Easy Difficulty

### Project 9: Material Library and Browser

* **Required skills**: C++, Qt
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

<!-- ![modo Preset Browser](http://modo.docs.thefoundry.co.uk/modo/701/help/images/interface/PresetBrowser.png)
*(Preset Browser from The Foundry's modo &mdash; [Source](http://modo.docs.thefoundry.co.uk/modo/701/help/pages/modointerface/viewports/PresetBrowser.html).)* -->

We need to allow appleseed.studio users to choose pre-made, high quality materials from a material library, as well as to save their own materials into a material library, instead of forcing them to recreate all materials in every scene. Moreover, even tiny scenes can have many materials. Artists can't rely on names to know which material is applied to an object. A material library with material previews would be a tremendous help to appleseed.studio users.

A prerequisite to this project (which may be taken care of by the mentor) is to enable import/export of all material types from/to files. This is already implemented for Disney materials (which is one particular type of materials in appleseed); this support should be extended to all types of materials.

Ideally, the material library/browser would have at least the following features:

* Show a visual collection of materials, with previews of each materials and some metadata (name, author, date and time of creation)
* Allow filtering materials based on metadata
* Allow to drag and drop a material onto an object instance
* Highlight the material under the mouse cursor when clicking in the scene (material picking)
* Allow replacing an existing material from the project by a material from the library

Possible follow-ups:

* Allow for adding "material library sources" (e.g., GitHub repositories) to a material library. This would allow people to publish and share their own collections of materials, in a decentralized manner.
* Integrate the material library from appleseed.studio into appleseed plugins for 3ds Max and Maya.

### Project 10: Render History and Render Comparisons

* **Required skills**: C++, Qt
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

<!-- ![V-Ray Render History](https://docs.chaosgroup.com/download/attachments/21793409/max2016_3.45_VFB_Compare_AB.png?version=1&modificationDate=1479166894000&api=v2)
*(V-Ray Render History &mdash; [Source](https://docs.chaosgroup.com/display/VRAYMAXBETA/V-Ray+Frame+Buffer+%7C+VFB).)* -->

Finding the right trade-off between render time and quality, lighting setup, or material parameters can involve a large number of "proof" renders. A tool that would saving a render to some kind of render history and compare renders from the history would be very helpful to both users and developers.

When saved to the history, renders should be tagged with the date and time of the render, total render time, render settings, and possibly even the rendering log. In addition, the user should be able to attach comments to renders.

Task:

1. Build the user interface for the render history.
2. Allow for saving a render to the history.
3. Allow simple comparisons between two renders from the histoy.
4. Allow comparing a render from the history with the current render (even during rendering).
5. Allow for saving the render history along with the project.

Possible follow-ups:

6. Add more comparison modes (side-by-side, toggle, overlay, slider).
7. Add a way to attach arbitrary comments to renders.

## Medium Difficulty

### Project 11: Translation/Rotation/Scaling Widgets

* **Required skills**: C++, Qt, OpenGL
* **Challenges**: Interacting with the Project Explorer
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

The goal of this project is to allow users to translate, rotate and scale assembly instances, object instances and lights using visual widgets rendered with OpenGL on top of the raytraced output.

For example, here are the manipulator widgets of Autodesk 3ds Max 2019:

![Manipulator widgets of Autodesk 3ds Max 2019](https://github.com/appleseedhq/appleseed-wiki/blob/master/images/3ds-max-manipulator-widgets.png)

Tasks:

1. Add a way to layer a framebuffer rendered with OpenGL on top of the raytraced output with as little an impact on performances as possible.
2. Draw translation/rotation/scaling widgets when a transformable entity (assembly instance, object instance, light) is selected.
3. Handle user interaction with these widgets.
4. Update the entity's transformation during interaction.

### Project 12: Improve Light Paths Visualization

* **Required skills**: C++, OpenGL, basic physics of light
* **Challenges**: None in particular
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

![Light Paths Visualization on HUBBLE Space Telescope Model by NASA](https://github.com/appleseedhq/appleseed-wiki/blob/master/images/light-paths-visualization1.png)

appleseed has a unique feature: it can record the light paths that contributed to any pixel, accurately and with little overhead. This feature has many uses. In the animation and VFX world, it can be used to understand the cause and the source of fireflies (overly bright pixels caused by the sampling process). In the industrial visualization world, it can be used to  determining the source of unwanted reflections or to better understand how surfaces are illuminated.

While the light path recording framework is solid, it's still missing some features such as the ability to visualize other physical quantities (e.g. irradiance), and the actual visualization is lacking in several ways:

* It's currently implemented using basic OpenGL and as such it can become quite sluggish with large scenes and/or large number of light paths visualized at the same time.
* The light sources and the camera aren't rendered.
* Light paths filtering options are limited.

Tasks:

1. Review the current implementation and make sure the radiance visualization code is correct. Anotate the code with physical quantities throughout.
2. Reimplement the OpenGL visualization code using modern techniques to improve performances.
3. Render light sources and cameras.
4. Determine with the community and potential industrial users which additional quantities we should be able to visualize. Check what existing open source and commercial tools are doing.
5. Record these new quantities and make sure they can be visualized.
6. Improve the visualization code (transparency, better shading model, better light paths filtering tools, brightness controls, etc.)

# appleseed-max Projects

## Easy Difficulty

### Project 13: Deformation Motion Blur

* **Required skills**: C++
* **Challenges**: Using the 3ds Max API
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

We almost have transformation (rigid) motion blur support in the 3ds Max plugin, the pull request is currently in review: https://github.com/appleseedhq/appleseed-max/pull/260.

The goal of this project is to add deformation motion blur support to the plugin. Deformation motion blur happens when an object changes its shape (but never its topology), i.e. when its vertices move from one frame to the other. A typical example of deformation motion blur is a walking human character.

Tasks:

1. Understand how deformation motion blur is specified in appleseed.
2. Understand how to access geometry at various points in time using the 3ds Max SDK.
3. Implement support for deformation motion blur.
4. Create a few test scenes demonstrating the results.

Possible followup:

5. Create an eye candy scene to demonstrate the feature in future release notes.

## Medium Difficulty

### Project 14: appleseed Camera

* **Required skills**: C++
* **Challenges**: Using the 3ds Max API
* **Primary mentor**: Herbert
* **Secondary mentor**: Franz

Currently, the appleseed plugin for Autodesk 3ds Max translates native 3ds Max cameras into appleseed cameras when rendering begins or when the scene is exported. While this works and is enough for simple scenes, native 3ds Max camera is lacking many features that are required for realistic renderings, such as [depth of field](https://en.wikipedia.org/wiki/Depth_of_field) and custom [bokeh](https://en.wikipedia.org/wiki/Bokeh) shapes.

The idea of this project is to allow 3ds Max users to instantiate, and manipulate, an appleseed camera entity that exposes all functionalities of appleseed's native cameras.

The principal difficulty of this project will be to determine how to write a camera plugin for 3ds Max as there appears to be little documentation on the topic. One alternative to creating a new camera plugin would be to simply inject appleseed settings into the 3ds Max camera's user interface, if that's possible. Another alternative solution would be to place appleseed camera settings in appleseed's render settings panel.

1. Determine how to create a camera plugin in 3ds Max. If necessary, ask on CGTalk's [3dsMax SDK and MaxScript forum](http://forums.cgsociety.org/forumdisplay.php?f=98).
2. Expose settings from native appleseed cameras.

Possible follow-ups:

1. Add user interface widgets to adjust depth of field settings.

## Hard Difficulty

### Project 15: Interactive Rendering

* **Required skills**: C++
* **Challenges**: Using the 3ds Max API
* **Primary mentor**: Franz
* **Secondary mentor**: Esteban

At the moment, appleseed plugin for Autodesk 3ds Max only supports "tiled" or "final" rendering mode of 3ds Max: you hit render, render starts and begins to appear tile after tile. Meanwhile, 3ds Max does not allow any user input apart from a way to stop the render.

With the vast amount of computational power in modern workstations, it is now possible to render a scene interactively, *while* moving the camera, manipulating objects and light sources or modifying material parameters.

In fact, appleseed and appleseed.studio already both have native support for interactive rendering.

The goal of this project is to enable interactive appleseed rendering inside 3ds Max via 3ds Max's [ActiveShade functionality](https://knowledge.autodesk.com/support/3ds-max/learn-explore/caas/CloudHelp/cloudhelp/2016/ENU/3DSMax/files/GUID-DDD521BE-16A3-4E43-AE40-6B38E588C13A-htm.html). Implementing interactive rendering in appleseed should be even easier with 3ds Max 2017 due to new APIs.

1. Investigate the ActiveShade API.
2. Investigate the new API related to interactive rendering in 3ds Max 2017.
3. Decide whether 3ds Max 2015 and 3ds Max 2016 can, or should, be supported.
4. Implement a first version of interactive rendering limited to camera movements.
5. Add support for live material and light adjustements.
6. Add support for object movements and deformations.

# appleseed-maya Projects

## Hard Difficulty

### Project 16: Interactive Rendering

* **Required skills**: C++
* **Challenges**: Using the Maya API
* **Primary mentor**: Esteban
* **Secondary mentor**: Franz

At the moment, the appleseed plugin for Autodesk Maya only supports "tiled" or "final" rendering mode of Maya: you hit render, render starts and begins to appear tile after tile. Meanwhile, Maya does not allow any user input apart from a way to stop the render.

With the vast amount of computational power in modern workstations, it is now possible to render a scene interactively, *while* moving the camera, manipulating objects and light sources or modifying material parameters.

In fact, appleseed and appleseed.studio already both have native support for interactive rendering.

The goal of this project is to enable interactive appleseed rendering inside Maya

1. Investigate the Maya API.
2. Implement a first version of interactive rendering limited to camera movements.
3. Add support for live material and light adjustements.
4. Add support for object movements and deformations.