Starting with version 1.1.0 alpha-22, appleseed ships with a new command line tool called `makefluffy`. The purpose of this tool is to grow hair ("fluff") on any appleseed scene or part of a scene. It is useful to quickly generate a lot of curves in order to test performances and robustness of appleseed's curve rendering.

We call the process of applying makefluffy on an appleseed object "fluffification".

`makefluffy` has a number of required and optional command line arguments. The general syntax is as follow:

    makefluffy [options] input.appleseed output.appleseed

In addition to the usual command line options shared by all appleseed command line tools (`--help`, `--version`, etc.), the following options are available:

    --curves, -n

**Required**. Set the number of curves to generate *per curve object*.

    --length, -l

**Required**. Set the base length of the curves. This value is expressed in object space.

    --root-width, -rw

**Required**. Set the width of curves at the roots. This value is expressed in object space.

    --tip-width, -tw

**Required**. Set the width of curves at the tips. This value is expressed in object space. One will usually want the tip width to be smaller than the root width. A good starting point is having `tip width = 1/10 * root width`.


**Optional**. Set 
