appleseed has many dependencies, some of them not usually included in common Linux distributions. The recommended method to build appleseed on linux is to use precompiled dependencies.

The official appleseed compiler on linux is gcc 4.8. Later versions of gcc are known to work but are tested less often. Earlier versions of gcc might or might not work.

## Required dependencies

There's a repository containing most of appleseed dependencies compiled with gcc 4.8 here:
https://github.com/appleseedhq/prebuilt-linux-deps

They are the same dependencies used to build and test appleseed using [Travis, our continuous integration server](https://travis-ci.org/appleseedhq/appleseed).

You might also need to install zlib and zlib-devel packages (they are usually installed).

## Optional dependencies

You will need Qt 4.8 (or later in the 4.x series) and OpenColorIO 1.0.9 if you want to build appleseed.studio, the graphical user interface to appleseed.

**Important:** appleseed will not build using Qt 5.x or later, you do need a 4.x version of Qt.

## Building appleseed

1. Clone the prebuilt dependencies repository.
   ```
   git clone git://github.com/appleseedhq/prebuilt-linux-deps.git
   ```

2. Clone the appleseed repository:
   ```
   git clone git://github.com/appleseedhq/appleseed.git
   ```

3. Prepare the environment:
   ```
   cd /directory/with/appleseed/code

   export APPLESEED_DEPENDENCIES=/directory/with/precompiled/dependencies
   export CMAKE_INCLUDE_PATH=$APPLESEED_DEPENDENCIES/include
   export CMAKE_LIBRARY_PATH=$APPLESEED_DEPENDENCIES/lib
   export LD_LIBRARY_PATH=$APPLESEED_DEPENDENCIES/lib
   ```

4. Build appleseed:
   ```
   mkdir build
   cd build
   cmake \
     -D WITH_DISNEY_MATERIAL=ON \
     -D USE_STATIC_BOOST=OFF \
     -D BOOST_INCLUDEDIR=$APPLESEED_DEPENDENCIES/include/boost_1_61_0 \
     -D BOOST_LIBRARYDIR=$APPLESEED_DEPENDENCIES/lib/ \
     -D Boost_ATOMIC_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_atomic-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_CHRONO_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_chrono-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_DATE_TIME_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_date_time-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_FILESYSTEM_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_filesystem-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_PYTHON_LIBRARY=$APPLESEED_DEPENDENCIES/lib/libboost_python-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_PYTHON_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_python-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_REGEX_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_regex-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_SYSTEM_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_system-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_THREAD_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_thread-gcc48-mt-1_61.so.1.61.0 \
     -D Boost_WAVE_LIBRARY_RELEASE=$APPLESEED_DEPENDENCIES/lib/libboost_wave-gcc48-mt-1_61.so.1.61.0 \
     -D USE_EXTERNAL_EXR=ON \
     -D USE_EXTERNAL_SEEXPR=ON \
     -D SEEXPREDITOR_INCLUDE_DIR=$APPLESEED_DEPENDENCIES/include \
     -D SEEXPREDITOR_LIBRARY=$APPLESEED_DEPENDENCIES/lib/libSeExprEditor.so \
     -D USE_EXTERNAL_OCIO=ON \
     -D USE_EXTERNAL_OIIO=ON \
     -D USE_EXTERNAL_OSL=ON \
     -D OSL_COMPILER=$APPLESEED_DEPENDENCIES/bin/oslc \
     -D OSL_MAKETX=$APPLESEED_DEPENDENCIES/bin/maketx \
     -D OSL_QUERY_INFO=$APPLESEED_DEPENDENCIES/bin/oslinfo \
     -D OPENIMAGEIO_OIIOTOOL=$APPLESEED_DEPENDENCIES/bin/oiiotool \
     -D USE_EXTERNAL_ZLIB=ON \
     -D USE_EXTERNAL_PNG=ON \
     -D USE_EXTERNAL_XERCES=ON \
     -D USE_SSE=ON \
     -D USE_SSE42=ON \
     -D CMAKE_BUILD_TYPE=Release \
     ..
   make
   ```

## Running appleseed

appleseed binaries, appleseed.studio in particular, need an "environment" with a specific directory structure and a number of support files in order to run properly. We call this environment the *sandbox*. An appleseed repository comes with a fully configured sandbox in the `sandbox/` directory.

When appleseed is built, binaries get automatically deployed to `sandbox/bin/<config>` where `<config>` is the build configuration you selected with CMake's `CMAKE_BUILD_TYPE` option.

To start appleseed.studio, navigate to `sandbox/bin/<config>` (e.g. `sandbox/bin/Release`) and type `./appleseed.studio`.