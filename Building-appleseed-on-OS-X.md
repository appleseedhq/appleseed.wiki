### Prerequisites

#### Tools

##### Homebrew

[Homebrew](http://brew.sh/) is a popular package manager for OS X.

To install Homebrew:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

##### SIP

[SIP](https://www.riverbankcomputing.com/software/sip/intro) is a tool that makes it very easy to create Python bindings for C and C++ libraries. SIP is required by PyQT.

To install SIP:

    brew install sip

Homebrew might propose you to manually run additional commands so that Python finds the SIP package:

    mkdir -p /Users/<USER>/Library/Python/2.7/lib/python/site-packages
    echo 'import site; site.addsitedir("/usr/local/lib/python2.7/site-packages")' >> /Users/<USER>/Library/Python/2.7/lib/python/site-packages/homebrew.pth

(Make sure to replace `<USER>` by your user name.)

##### PyQt

[PyQT](https://riverbankcomputing.com/software/pyqt/intro) is a set of Python bindings for the Qt application framework. Although PyQT is not used in appleseed, it is required by the SeExpr library.

To install PyQT:

    brew install pyqt

#### Libraries

##### Libraries available through Homebrew

Many third-party libraries required by appleseed are available as Homebrew packages.

To install them in one go:

    brew install boost ilmbase libpng homebrew/versions/llvm34 openexr homebrew/science/openimageio qt xerces-c
    brew linkapps qt

##### SeExpr

[SeExpr](https://github.com/wdas/SeExpr) is a simple expression language developed by Walt Disney Animation Studios. SeExpr is required by appleseed to combine layers in the Disney material (and may be used more pervasively in the future).

To install SeExpr:

    git clone https://github.com/wdas/SeExpr
    cd SeExpr
    mkdir build
    cd build 
    cmake ..
    make install

##### Field3D

[Field3D](https://github.com/imageworks/Field3D/) is a library developed by Sony Pictures Imageworks for storing voxel data on disk and in memory.

To install Field3D:

    brew reinstall --build-from-source homebrew/science/field3d

The `--build-from-source` part is required because the Field3D binaries provided by Homebrew depend on `libhdf5.9.dylib`, but a different version of this library may be installed on your system (e.g. `libhdf5.10.lib`).

##### OpenShadingLanguage

[OpenShadingLanguage](https://github.com/imageworks/OpenShadingLanguage/) (OSL in short) is an advanced shading language for production renderers developed by Sony Pictures Imageworks. OSL is the shading language of appleseed.

To install OSL:

    git clone https://github.com/imageworks/OpenShadingLanguage.git
    cd OpenShadingLanguage
    git checkout RB-1.6

Before building OSL, you may need to edit `src/liboslexec/CMakeLists.txt` and add `ncurses` to the list of libraries to link against:

    TARGET_LINK_LIBRARIES ( oslexec
                            ncurses  # Add this
                            ${VISIBILITY_COMMAND} ${VISIBILITY_MAP_COMMAND}
                            ${OPENIMAGEIO_LIBRARY} ${PUGIXML_LIBRARIES}
                            ${PARTIO_LIBRARIES} ${ZLIB_LIBRARIES}
                            ${Boost_LIBRARIES} ${CMAKE_DL_LIBS}
                            ${LLVM_LIBRARY} ${LLVM_MCJIT_LIBRARY} ${EXTRA_OSLEXEC_LIBRARIES})

Then:

    mkdir build
    cd build
    cmake -DENABLERTTI=ON -DLLVM_STATIC=ON -DLLVM_DIRECTORY=/usr/local/opt/llvm34/lib/llvm-3.4/ ..
    make install

### Building appleseed

You can finally clone appleseed's repository and build appleseed:

    git clone https://github.com/appleseedhq/appleseed.git
    cd appleseed
    mkdir build
    cd build
    cmake -DWITH_OSL=ON
          -DWITH_DISNEY_MATERIAL=ON
          -DUSE_STATIC_BOOST=OFF
          -DUSE_EXTERNAL_ZLIB=ON
          -DUSE_EXTERNAL_PNG=ON
          -DUSE_EXTERNAL_EXR=ON
          -DUSE_EXTERNAL_XERCES=ON
          -DUSE_EXTERNAL_SEEXPR=ON
          -DUSE_EXTERNAL_OIIO=ON
          -DUSE_EXTERNAL_OSL=ON
          ..
    make

This will install appleseed binaries under the `sandbox/bin/Ship/` directory.