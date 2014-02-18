This page will guide you through the steps required to build appleseed on Linux.

In case of troubles, make sure to have a look at our [[Building appleseed on Linux FAQ]].

### Required dependencies

To build appleseed, the following packages are required:
* boost
* zlib
* libpng
* imath
* openexr
* xerces-c++

The following packages are optional:
* HDF5, if you want appleseed to support the Alembic file format
* Alembic, if you want appleseed to support the Alembic file format
* Qt 4.8 or later, if you want to build appleseed.studio (the graphical user interface)
* python 2 or 3, if you wanto to build appleseed.python (the Python bindings)

### Building appleseed

Open a terminal in the root directory of your appleseed installation and type:
~~~
mkdir build
cd build
cmake -DUSE_STATIC_BOOST=OFF
      -DUSE_EXTERNAL_ZLIB=ON
      -DUSE_EXTERNAL_PNG=ON
      -DUSE_EXTERNAL_EXR=ON
      -DUSE_EXTERNAL_ALEMBIC=ON
      -DUSE_EXTERNAL_XERCES=ON
      -DWITH_CLI=ON
      -DWITH_STUDIO=ON
      -DWITH_TOOLS=ON
      -DWITH_PYTHON=ON
      -DWITH_ALEMBIC=ON
      ../src
make
~~~

* `WITH_CLI=ON` : build appleseed.cli, the command line version of appleseed.
* `WITH_STUDIO=ON` : build appleseed.studio, the graphical user interface version of appleseed.
* `WITH_TOOLS=ON` : build the various tools that come with appleseed.
* `WITH_PYTHON=ON` : build appleseed.python, the Python 2 or Python 3 bindings for appleseed.
* `WITH_ALEMBIC=ON` : enable Alembic support in appleseed.
