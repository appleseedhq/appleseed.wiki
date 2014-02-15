This page will guide you through the steps required to build appleseed on Linux.

### Required dependencies

To build appleseed, you will need to have the following packages installed in your system:
* Boost
* Qt 4.8 or later
* zlib
* libpng
* OpenEXR
* HDF5
* Alembic
* xerces-c++

### Building appleseed

Open a terminal in the `build/` directory of your appleseed installation and type:
~~~
cmake -DBOOST_ROOT=<absolute-path-to-boost>
      -DQT_QMAKE_EXECUTABLE=<absolute-path-to-qmake-executable>
      -DUSE_STATIC_BOOST=OFF
      -DUSE_EXTERNAL_ZLIB=ON
      -DUSE_EXTERNAL_PNG=ON
      -DUSE_EXTERNAL_EXR=ON
      -DUSE_EXTERNAL_ALEMBIC=ON
      -DUSE_EXTERNAL_XERCES=ON
      ../src
make
~~~
