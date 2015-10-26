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

### PyQt

brew install pyqt


### SeExpr

git clone https://github.com/wdas/SeExpr
cd SeExpr
mkdir build
cd build 
cmake ..
make install


### Field3D

# Because the prebuilt Field3D depends on libhdf5.9.dylib but we have libhdf5.10.lib
brew reinstall --build-from-source homebrew/science/field3d


### LLVM

brew install homebrew/versions/llvm34


### OpenShadingLanguage

git clone https://github.com/imageworks/OpenShadingLanguage.git

cd OpenShadingLanguage
git checkout RB-1.6

# todo: add ncurses to TARGET_LINK_LIBRARIES() command in top-level CMakeLists.txt file on line 143.

mkdir build
cd build

cmake -DENABLERTTI=ON -DLLVM_DIRECTORY=/usr/local/opt/llvm34/lib/llvm-3.4/ -DOSL_BUILD_CPP11=ON -DLLVM_STATIC=ON ..

make install


### appleseed

# System duplicate formulae for the Homebrew package manager
brew tap homebrew/dupes

# todo: collapse into one.
brew install boost
#brew install zlib
brew install libpng
brew install ilmbase
brew install openexr
brew install xerces-c
brew install qt
brew linkapps qt
brew install homebrew/science/openimageio
brew install llvm

git clone https://github.com/appleseedhq/appleseed.git
cd appleseed
mkdir build
cd build

cmake -DWITH_OSL=ON -DWITH_DISNEY_MATERIAL=ON -DUSE_STATIC_BOOST=OFF -DUSE_EXTERNAL_ZLIB=ON -DUSE_EXTERNAL_PNG=ON -DUSE_EXTERNAL_EXR=ON -DUSE_EXTERNAL_XERCES=ON -DUSE_EXTERNAL_SEEXPR=ON -DUSE_EXTERNAL_OIIO=ON -DUSE_EXTERNAL_OSL=ON ..
make
