The runtime library of Visual Studio 2013 and ealier [has a bug](https://connect.microsoft.com/VisualStudio/feedback/details/750951/std-locale-implementation-in-crt-assumes-all-facets-to-be-allocated-on-crt-heap-and-crashes-in-destructor-in-debug-mode-if-a-facet-was-allocated-by-a-custom-allocator) that will cause appleseed to crash when exiting. One of the solution to this problem is to patch Boost according to the instructions below.

The inspiration for this patch comes directly from [this Boost ticket](https://svn.boost.org/trac/boost/ticket/8388).

You will need to edit two files:

`libs\filesystem\src\windows_file_codecvt.hpp`:

[![Patching windows_file_codecvt.hpp file from Boost 1.55](https://raw.githubusercontent.com/appleseedhq/appleseed-wiki/master/images/patching-boost/patching-boost-2.png)](https://raw.githubusercontent.com/appleseedhq/appleseed-wiki/master/images/patching-boost/patching-boost-2.png)

`libs\filesystem\src\path.cpp`:

[![Patching path.cpp file from Boost 1.55](https://raw.githubusercontent.com/appleseedhq/appleseed-wiki/master/images/patching-boost/patching-boost-1.png)](https://raw.githubusercontent.com/appleseedhq/appleseed-wiki/master/images/patching-boost/patching-boost-1.png)