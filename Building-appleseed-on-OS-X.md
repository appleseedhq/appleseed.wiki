This page will guide you through the steps required to build appleseed on Mac OS X.

### Installing Qt (4.7 or later)

Download the Qt development environment from [qt-project.org/downloads](http://qt-project.org/downloads) and install it on your system.

### Downloading and building the Boost C++ libraries (1.47.0 or later)

One option is to build Boost as static libraries. To do this, download the latest stable Boost package [here](http://www.boost.org/) (prefer `.tar.gz` archives as these preserve file permissions) and unpack it in the directory of your choice. Then open a terminal in that directory and type:
~~~
./bootstrap.sh
./b2 link=static
~~~

The other option is to use the shared libraries present in your system. To do this, **when it will come to build appleseed**, replace
~~~
cmake -DBOOST_ROOT=<absolute-path-to-boost> ../src
~~~
by
~~~
cmake -DUSE_STATIC_BOOST=OFF ../src
~~~

### Downloading dependencies

1. Locate the latest release of the dependency package in https://github.com/appleseedhq/appleseed-deps/releases.
2. Download the sources: ![](https://raw.github.com/appleseedhq/appleseed-wiki/master/images/deps-sources-download.png)
3. Extract the `3rdparty` directory (**not** its contents!) of the source archive into your appleseed source directory. It should look like that: ![](https://raw.github.com/appleseedhq/appleseed-wiki/master/images/prebuilt-deps-directory-hierarchy.png)

### Building zlib

zlib sources are included in the appleseed repository in `3rdparty/zlib/`.

Open a terminal in `3rdparty/zlib/` and type:
~~~
./configure --static
make
mkdir -p ../../build/mac-gcc4/zlib/
cp libz.a ../../build/mac-gcc4/zlib/
make clean
~~~

### Building libpng

libpng sources are included in the appleseed repository in `3rdparty/libpng/`.

Open a terminal in `3rdparty/libpng/` and type:
~~~
cp scripts/makefile.darwin makefile
make
mkdir -p ../../build/mac-gcc4/libpng/
cp libpng.a ../../build/mac-gcc4/libpng/
~~~

Don't do `make clean` at the end since this would delete `pnglibconf.h` which is required by `png.h`.

### Building OpenEXR

OpenEXR sources are included in the appleseed repository in `3rdparty/openexr/`.

Open a terminal in `3rdparty/openexr/` and type:
~~~
./configure --prefix=<appleseed-path>/3rdparty/openexr
make
make install
mkdir -p ../../build/mac-gcc4/openexr/
cp lib/* ../../build/mac-gcc4/openexr/
make clean
~~~

Note: gcc 4.2 and later will complain about `-Wno-long-double` not being a recognized option:
~~~
error: unrecognized command line option "-Wno-long-double"
~~~

To fix this problem, edit the `configure` file in `3rdparty/openexr/` and, on line 20744, replace
~~~
CXXFLAGS="$CXXFLAGS -Wno-long-double"
~~~
by
~~~
# CXXFLAGS="$CXXFLAGS -Wno-long-double"
~~~
and proceed with the instructions above (starting with `configure`).

### Building HDF5

HDF5 sources are included in the appleseed repository in `3rdparty/hdf5/`.

Open a terminal in `3rdparty/hdf5/` and type:
~~~
mkdir build; cd build
cmake -DHDF5_BUILD_HL_LIB=1 -DCMAKE_ARCHIVE_OUTPUT_DIRECTORY=../../../build/mac-gcc4/hdf5 ..
make
~~~

### Building Alembic

Alembic sources are included in the appleseed repository in `3rdparty/alembic/`.

Open a terminal in `3rdparty/alembic/` and type:
~~~
mkdir build; cd build
cmake -DBOOST_ROOT=<absolute-path-to-boost> ..
make
~~~

### Building Xerces-C++

Xerces-C++ sources are included in the appleseed repository in `3rdparty/xerces-c/`.

Open a terminal in `3rdparty/xerces-c/` and type:
~~~
chmod +x config/install-sh
export XERCESCROOT=<appleseed-path>/3rdparty/xerces-c
./configure
make
mkdir -p ../../build/mac-gcc4/xerces-c/
cp 3rdparty/.libs/*.a ../../build/mac-gcc4/xerces-c/
make clean
~~~

### Building appleseed

Open a terminal in the `build/` directory of your appleseed installation and type:
~~~
cmake -DBOOST_ROOT=<absolute-path-to-boost> ../src
make
~~~

In case you want to use a specific version of Qt, replace the first line with
~~~
cmake -DBOOST_ROOT=<absolute-path-to-boost>
      -DQT_QMAKE_EXECUTABLE=<absolute-path-to-qmake-executable> ../src
~~~
