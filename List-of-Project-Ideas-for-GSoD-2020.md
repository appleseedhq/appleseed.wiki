# Introduction

This page contains the list of ideas for [Google Season of Docs 2020](https://developers.google.com/season-of-docs) for the appleseed project. 

Appleseed is a complex project with various applications that require docs for both end-users and developers. Participating to *GSoD* will allow us to improve/create docs for appleseed and that is really important for our users and contributors.

The following list is not exhaustive, feel free to suggest your own ideas !

## Existing documentation 

Appleseed documentation and how-to's can be found on [appleseedhq.net/docs](https://appleseedhq.net/docs.html) but here is a list of all existing docs:

* [appleseed for Blender](https://appleseed.readthedocs.io/projects/appleseed-blenderseed/en/2.0.0-beta/)
* [appleseed for Maya](https://appleseed.readthedocs.io/projects/appleseed-maya/en/master/)
* [appleseed.studio](https://appleseedhq.net/docs/appleseed.studio.html)
* [makefluffy](https://appleseedhq.net/docs/makefluffy.html)
* [appleseed wiki](https://github.com/appleseedhq/appleseed/wiki)
* [appleseed forum](https://forum.appleseedhq.net/)
* [Getting started tutorial](https://appleseedhq.net/docs/tutorials/gettingstarted.html)
* [FMX 2015 conference presenting appleseed](https://appleseedhq.net/docs.html#fmx2015)
* [appleseedhq discord](https://discord.gg/dNCE5J8)

We also keep a list of third-parties docs that are necessary for some use of appleseed:

* [RenderMan’s PxrDisney](https://renderman.pixar.com/resources/RenderMan_20/PxrDisney.html)
* [SeExpr](https://wdas.github.io/SeExpr/doxygen/userdoc.html)

## Community needs

We recently asked our community what they needed most in matter of documentation regarding appleseed. The answer was clear and is *blenderseed* documentation. 

We currently have a [blenderseed](https://appleseed.readthedocs.io/projects/appleseed-blenderseed/en/2.0.0-beta/) documentation but it is not up to date and lack of tutorials.

## Ideas

### Make a *blenderseed* new user guide

### Show usage examples of *appleseed shader in Blender*

Many new user are asking how to set up correctly appleseeed materials and utility shader node groups. 
A visual guide of best practices how-to set-up shader nodes will be very valuable for less experienced user and artists transitioning from other render engines. 
  
* **Requirements**: Know your way around Blender, some knowledge about shader and an artistic touch
* **Challenges**: Setting up small, visually pleasing example scenes in Blender
* **Primary mentor**: To be determined
* **Secondary mentor**: To be determined

Tasks:

1. Examine node groups of small example scenes in other render engine e.g. Cycles, Arnold, etc.
2. Set up a small scene in Blender, typical for the shader's use in a real (production) scene, to show the shaders behaviour
3. Document the node tree and resulting render for the shader (screen-shots included)
4. Additionally one could add do's and don'ts for the particular shader node. 

### Modernize, rewrite and combine all reference documentation

* **Requirements**: Know how to use [readthedocs](https://readthedocs.org/)
* **Challenges**: None in particular
* **Primary mentor**: Kevin
* **Secondary mentor**: To be determined

Tasks:

1. Combine and rewrite all existing documentations in a singular place
2. Reference the new documentation location in previous documentations
3. Create an overview page that helps users find their way in the documentation
4. Organize the new documentation so that contributors can easily add new informations
5. Prepare for translations
6. Help us to make our documentation less look like a wall of text

### Document the use of *appleseed.cli*

* **Requirements**: Not be afraid of a terminal
* **Challenges**: None in particular
* **Primary mentor**: To be determined
* **Secondary mentor**: To be determined

Tasks:

1. Find out what *appleseed.cli* can do
2. Write a reference documentation of the program
3. Write tutorials on most common use of the program
4. Organize the reference and the tutorials along with other docs
5. Help us to start translating the documentation
